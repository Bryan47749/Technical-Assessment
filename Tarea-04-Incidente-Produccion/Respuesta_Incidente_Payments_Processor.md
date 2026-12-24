# Tarea 4 — Gestión del incidente de `payments-processor`

## 1. Hechos, objetivo y prioridad

**Escenario hipotético:** a las 02:47 el sistema alerta que `payments-processor` en ECS llegó a su máximo configurado de **10 tareas** y que la latencia **p99 supera 4 s**. No conocemos aún cuántas tareas están realmente `RUNNING`, la tasa de errores, el volumen de pagos ni la causa. El objetivo inicial es proteger la integridad de las transacciones y recuperar el servicio sin introducir duplicados o pérdida de pagos.

Trataría el aviso como incidente de alta prioridad hasta medir impacto. Designaría un **incident commander** que lleve el registro y las comunicaciones, una persona para ECS/aplicación y otra para Aurora/dependencias. Si el equipo es pequeño, una persona puede cubrir más de un rol, pero solo una coordina los cambios. Abriría un canal de incidente y anotaría hora, zona horaria, observación, decisión, responsable y resultado de cada intervención.

## 2. Orden de actuación

| Ventana orientativa | Acción | Evidencia que busco | Decisión |
|---|---|---|---|
| 02:47–02:52 | Confirmar alerta y alcance | p99 por ruta y región, p50/p95, tasa de errores, throughput, pagos completados/pendientes, edad del dato | Declarar severidad y avisar a guardia, producto y soporte según impacto |
| 02:52–02:57 | Congelar cambios no urgentes y revisar cambios recientes | despliegues, configuración de autoescalamiento, feature flags, tráfico anómalo, incidentes de proveedor | Revertir un cambio reciente solo si correlación y riesgo están claros |
| 02:52–03:02 | Comparar capacidad solicitada y efectiva | `desired`, `running`, `pending`, mínimo/máximo; salud de tareas y target group; CPU, memoria, reinicios, OOM, eventos ECS | Distinguir tope de escalamiento de falla de placement o arranque |
| 02:57–03:07 | Seguir muestras de pagos lentos | trace/correlation ID, tiempo en aplicación, SQL y llamadas externas; cola y edad de mensajes si aplica | Elegir hipótesis dominante y mitigación de menor riesgo |
| Desde 03:02 | Aplicar **una** mitigación reversible y observar | p99, errores, throughput, tareas efectivas, DB load, backlog, pagos duplicados | Mantener, revertir o cambiar de rama diagnóstica |
| Durante todo el incidente | Actualizar audiencias y registro | medidas con hora, impacto confirmado, hipótesis, siguiente actualización | Evitar afirmaciones prematuras sobre causa y ETA |

Los intervalos son una guía de coordinación, no un SLA inventado. Si hay errores de autorización o riesgo de pagos duplicados, se prioriza la integridad sobre mejorar p99.

## 3. Árbol de diagnóstico: dónde se acumula el tiempo

### A. Capacidad o salud de ECS

Primero comparo `desiredCount`, `runningCount` y `pendingCount`. **10/10 debe interpretarse con cuidado:** puede significar diez deseadas de máximo diez; solo `runningCount` confirma capacidad ejecutándose. Reviso eventos del servicio (`SERVICE_TASK_PLACEMENT_FAILURE`, fallas de configuración o arranque), razón de tareas detenidas, salud del load balancer, uso de CPU/memoria, GC, conexiones y límites de concurrencia. Reviso si el aumento de tráfico precedió a p99 o si p99 subió antes y provocó más concurrencia.

- `desired=10`, `running=10`, CPU/memoria altas y DB/dependencias sanas: probable límite de capacidad de aplicación.
- `desired=10`, `running<10` o `pending>0`: investigar placement, cuotas, capacidad Fargate/EC2, subredes, imágenes, IAM o fallas de health check antes de elevar el máximo.
- CPU moderada, tareas ocupadas y p99 alta: buscar espera en DB o red; más tareas podrían amplificar el problema.

Los eventos de ECS incluyen razones de fallas de colocación; Application Auto Scaling puede estar en su máximo aunque la capacidad real aún no alcance el número deseado. [Eventos de servicio ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_service_events.html) · [Autoescalamiento ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html)

### B. Aurora PostgreSQL

Reviso `DBLoad` frente a vCPU, sesiones activas, conexiones, CPU, memoria, I/O, latencia de lectura/escritura y *wait events* por consulta. Una subida de esperas por bloqueo, CPU o I/O coincidente con p99, junto con trazas que muestran tiempo en SQL, apoya la hipótesis de base de datos. Reviso consultas de mayor carga y transacciones largas; no ejecutaría `kill` o cambios de parámetros sin identificar impacto y plan de reversión. Database Insights permite descomponer la carga por esperas y consultas. [Carga y esperas de Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_PerfInsights.Overview.ActiveSessions.html)

### C. Dependencia externa o cola

Comparo latencia, timeouts y códigos de respuesta por proveedor externo con las trazas de pagos lentos. Si hay SQS, reviso profundidad, edad del mensaje más antiguo, DLQ y tasa de procesamiento. Un proveedor lento puede mantener tareas ocupadas sin CPU alta y elevar la concurrencia hasta alcanzar 10/10. Confirmo si los reintentos son acotados y con *backoff*; una tormenta de reintentos puede agravar tanto el proveedor como Aurora.

### D. Cambios y tráfico

Correlaciono el inicio con despliegues, cambios de configuración, versión de imagen, cambios de esquema, campañas, incremento legítimo o tráfico anómalo. La correlación temporal es una pista, no prueba causal. Comparo con un período sano y con servicios vecinos para saber si el problema es local o sistémico.

## 4. Mitigación inmediata sin downtime

La acción depende de la hipótesis respaldada por datos. Mantengo tareas sanas atendiendo tráfico y hago cambios graduales, con métricas de éxito y rollback definidos antes de ejecutarlos.

| Evidencia dominante | Mitigación posible | Condición y riesgo |
|---|---|---|
| Aplicación saturada, 10 tareas sanas, DB y proveedor con margen | Elevar temporalmente `MaxCapacity` y permitir scale out; verificar cuotas, red, límites de conexiones y salud de nuevas tareas | Añadir tareas puede aumentar conexiones y costo; se observa p99, errores y DB load tras cada incremento |
| Tareas pendientes o fallidas | Corregir causa de placement/arranque; liberar capacidad o revertir configuración defectuosa | Subir `MaxCapacity` no resuelve una tarea que no puede arrancar |
| Cambio reciente coincide con degradación | Rollback gradual a versión conocida, si esquema y estado son compatibles | Evitar rollback que rompa contratos o procese pagos dos veces |
| Aurora saturada | Reducir concurrencia hacia la DB, desactivar trabajo no esencial, corregir consulta/índice solo tras revisión; considerar escalar instancia si el cuello es capacidad y el cambio es seguro | Más tareas ECS suelen aumentar la presión sobre Aurora; vigilar conexiones, locks y backlog |
| Proveedor externo lento | Aplicar timeouts, circuit breaker o límite de concurrencia ya previstos; poner transacciones en cola **solo si** el contrato permite respuesta diferida e idempotencia | Nunca afirmar éxito antes de confirmación; evitar reintentos ciegos y dobles cobros |

No detendría el servicio ni reiniciaría todas las tareas como primera respuesta. Tampoco cambiaría simultáneamente máximo ECS, tamaño Aurora y política de reintentos: impediría atribuir el efecto y podría aumentar el riesgo. Para pagos, cada solicitud y reintento debe conservar una clave de idempotencia; ante resultado incierto se consulta el estado final antes de volver a ejecutar. Si el sistema no ofrece esa garantía, se pausa el reintento automático y se escalan los casos para conciliación.

## 5. Comunicaciones y cadencia

El incident commander publica un primer estado en cuanto confirma el impacto y actualizaciones periódicas —por ejemplo, cada 15 minutos mientras sea crítico— o antes si cambia materialmente la situación. Cada mensaje lleva hora, impacto confirmado, acción en curso, incertidumbre y próxima actualización. No se publica un ETA sin fundamento. Los ejemplos por audiencia están en [Comunicaciones_Incidente.md](Comunicaciones_Incidente.md).

## 6. Verificación de recuperación y cierre

No basta con que ECS salga de 10/10: cierro cuando p99 vuelve al objetivo acordado y se mantiene estable en varias ventanas, errores y throughput se normalizan, `running=desired`, colas y DLQ están controladas, Aurora y proveedores muestran margen y no hay pagos duplicados o perdidos. Los pagos de resultado incierto se concilian con el sistema de registro y el proveedor antes de declararlos resueltos. Se documenta cualquier capacidad temporal aumentada y quién la revertirá, con criterio de reversión y fecha.

El cierre comunica hora de recuperación, alcance medido, estado de conciliación y acciones pendientes. Se conserva la línea de tiempo y evidencia de métricas/trazas para el postmortem. Una causa raíz permanece como hipótesis hasta estar respaldada por evidencia.

## 7. Postmortem y prevención

Se prepara un postmortem sin culpabilizar personas: impacto financiero y operativo, secuencia UTC, detección, decisiones, hipótesis descartadas, causa raíz, factores contribuyentes, qué funcionó, qué retrasó la recuperación y acciones con responsable/fecha/criterio de aceptación. Revisaría especialmente el límite de 10 tareas, margen antes de saturación, autoscaling basado solo en CPU/memoria, SLO de p99, límites de concurrencia hacia Aurora/proveedor, idempotencia y simulacros. La [plantilla](Plantilla_Postmortem.md) separa hechos de datos aún pendientes.
