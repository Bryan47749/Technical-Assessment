# Tarea 2 — Costeo por tipo de transacción

## 1. Objetivo y definición del resultado

Estimar el costo AWS atribuible a cada transacción de Deuna! y agregarlo por categoría **monetaria** y **no monetaria**. El resultado es un modelo de *showback*, no una factura exacta por transacción. El costo unitario se calcula como `costo atribuido del tipo / transacciones lógicas completadas del tipo` para una ventana cerrada. Se reportan por separado el costo de intentos fallidos, las transacciones en curso y el costo sin atribuir.

Una **transacción lógica** comienza en el borde de negocio (por ejemplo, pago u onboarding) y termina con éxito, fallo definitivo o expiración. Conserva un `transaction_id` estable durante reintentos, llamadas internas y pasos asíncronos. Cada intento tiene `attempt_id`; cada operación de recurso tiene `usage_event_id`. Así se puede medir el costo de reintentos sin contar varias veces la misma transacción de negocio.

El período de conciliación recomendado es diario, con vista provisional intradía y cierre mensual. El costo final cambia cuando AWS actualiza los datos de facturación, por lo que cada ejecución guarda `calculation_version` y fecha de corte.

## 2. Decisión de arquitectura

Se propone un modelo **híbrido de medición y conciliación**:

1. Los servicios emiten un evento de consumo estructurado en los logs ya ingeridos por la observabilidad externa. Un recolector de costos recibe una copia, elimina duplicados y guarda datos agregables en S3. La instrumentación se limita a los puntos de entrada y a los adaptadores que llaman recursos compartidos; no se registra información financiera sensible.
2. AWS Data Exports publica **CUR 2.0** en S3 con granularidad horaria e identificadores de recursos cuando estén disponibles. Athena consulta los cargos reales y los eventos de consumo por cuenta, región, recurso, operación y hora. Los cargos finales pueden llegar con retraso o revisión.
3. Un cálculo programado reparte cada bolsa de costo entre transacciones usando el impulsor de consumo apropiado para cada servicio. Guarda resultados por transacción y agregados diarios en S3, con versión de reglas y conciliación.
4. El equipo de producto y finanzas consulta un dashboard que muestra costo unitario, volumen, tendencia, desglose, porcentaje atribuido y diferencia contra CUR. No se necesita adoptar una herramienta de visualización concreta; se puede usar la plataforma externa si admite tablas de costos o un lector de Athena.

Las etiquetas AWS (`environment`, `application`, `owner`, `cost_center`) clasifican recursos y ayudan a filtrar CUR. `transaction_type` **no debe ser una etiqueta dinámica de recursos compartidos**: un mismo recurso atiende ambos tipos. Es un atributo del contexto de negocio que viaja en logs y mensajes.

## 3. Propagación y seguridad del contexto

En API Gateway se identifica la operación a partir de la ruta o del contrato, y el servicio de entrada asigna `transaction_type` desde un catálogo controlado. No se confía en un valor enviado libremente por el cliente. El borde genera o valida `transaction_id` y `trace_id`; los servicios internos los propagan mediante cabeceras HTTP y atributos de mensaje SQS. En SQS el consumidor mantiene el contexto, crea un nuevo `attempt_id` por reintento y registra el `message_id` para deduplicación. En Lambda y ECS se usa un middleware común para anexar los campos a cada evento de consumo. Para S3, el servicio que ejecuta PUT/GET registra operación, tamaño y clase de almacenamiento; el objeto no requiere metadatos con identificadores de clientes.

El `transaction_id` es un identificador opaco, sin PAN, nombre, número de cuenta ni monto. Se restringe el acceso a logs, CUR y resultados mediante IAM de mínimo privilegio; S3 se cifra, se bloquea acceso público y se registra acceso administrativo. Los datos detallados tienen retención limitada, mientras los agregados pueden conservarse más tiempo. Las dimensiones de alta cardinalidad se consultan en Athena/S3, no se convierten en métricas CloudWatch por transacción.

## 4. Reglas de atribución

Cada línea de CUR se asigna primero a una **bolsa** por `account_id`, `region`, `resource_id` cuando exista, servicio, operación y hora. Se evita sumar dos veces descuentos, créditos, Savings Plans o cargos de compromiso. La base de comparación para finanzas debe decidirse explícitamente: costo neto amortizado para análisis económico o costo facturado para conciliación contable. El modelo conserva ambos y muestra diferencias.

| Servicio | Impulsor medible | Regla de reparto | Límite de precisión |
|---|---|---|---|
| API Gateway | Solicitudes por API, etapa y ruta | Bolsa de solicitudes × solicitudes de la transacción / total de solicitudes de la bolsa | Cargos por transferencia, caché o WebSocket requieren bolsa distinta. |
| Lambda | Invocaciones y GB-segundos, con memoria configurada y duración facturada | Separar cargo por solicitudes y cómputo; prorratear cada bolsa por su unidad | Provisioned Concurrency e inactividad se reparten como costo fijo por uso o capacidad reservada. |
| SQS | `SendMessage`, `ReceiveMessage`, `DeleteMessage`, tamaño y lotes | Repartir operaciones facturables por mensaje/operación asociados a `transaction_id` | Polls vacíos y DLQ son sobrecarga compartida o costo de fallo. |
| S3 | Solicitudes, bytes transferidos, GB-mes y clase | Solicitudes por operación; almacenamiento por byte-día y dueño lógico; transferencia por bytes | Objetos compartidos o sin dueño pasan a bolsa compartida. |
| Aurora PostgreSQL | Trabajo estimado: consultas ponderadas por duración/CPU, I/O y almacenamiento | Cargos variables según I/O o bytes; capacidad fija por peso de trabajo de cada tipo; reserva de capacidad ociosa separada | Aurora no factura consultas individuales. La carga observada es un proxy y debe calibrarse. |
| Servicios compartidos sin señal | Volumen de transacciones o pesos acordados | Bolsa residual con regla explícita y aprobada por finanzas | Menor confianza; nunca se presenta como medición directa. |

Fórmula para una bolsa `b` y transacción `t`: `cost(t,b) = cost_CUR(b) × units(t,b) / Σ units(*,b)`. Si el denominador es cero, la bolsa permanece **sin atribuir**. La suma de costos atribuidos y sin atribuir debe reconciliar con la bolsa CUR dentro de una tolerancia definida, por ejemplo 0,1 % tras redondeo. Se usa precisión decimal y se redondea al final del agregado, no por evento.

Para Aurora se propone una fase inicial con **pesos por operación de negocio** obtenidos de una muestra instrumentada y revisados mensualmente. Una fase posterior puede usar carga de base de datos y métricas detalladas para calibrar los pesos, siempre agregadas por servicio/operación; no se promete trazabilidad exacta de una consulta a una transacción. Los costos de capacidad ociosa se reportan como `shared_idle`, y se puede optar por distribuirlos para obtener costo totalmente cargado. Ambos valores se muestran para que producto no confunda costo marginal con costo medio.

## 5. Automatización y control de calidad

El pipeline lógico está en [Pipeline_Calculo.md](Pipeline_Calculo.md). Una tarea programada procesa ventanas horarias cerradas y una segunda ejecución reabre días recientes cuando CUR se actualiza. Cada salida lleva `rule_version`, `cur_export_version`, `coverage_pct`, `unallocated_cost`, `reconciliation_delta` y `data_freshness`. El procesamiento es idempotente por período y versión; publica una nueva partición y luego cambia el puntero de lectura. Una falla deja visible la última versión correcta con indicador de antigüedad.

Controles: porcentaje de transacciones sin tipo, pérdida de eventos, duplicados, diferencias contra CUR, cambios bruscos del costo unitario, desfase de CUR y cargas sin dueño. La calidad de atribución se clasifica como medida, estimada o residual. Se prueba por separado éxito, fallo, reintento, fan-out, mensaje duplicado y una transacción que cruza dos horas.

## 6. Presentación a producto y finanzas

El dashboard debe empezar por cuatro preguntas: cuánto costó procesar cada tipo, cuánto cambió respecto al período previo, qué servicio explica el cambio y qué parte es estimación. Se muestran volumen de transacciones lógicas, costo total y unitario, percentiles de costo unitario, desglose por servicio, costo de fallos/reintentos, costo compartido/ocioso y porcentaje sin atribuir. Los filtros incluyen período, ambiente, cuenta, región, tipo, flujo y versión de reglas. La vista de finanzas muestra conciliación con CUR; la de producto prioriza tendencias y causas.

Ejemplo simulado: si una bolsa Aurora de USD 1.000 registra 70.000 unidades ponderadas monetarias y 30.000 no monetarias, se atribuyen USD 700 y USD 300. Ese reparto expresa una regla basada en trabajo observado, no un cargo de AWS por cada operación.

## 7. Costos, límites y decisión de alcance

La solución reutiliza S3 y la ingesta de logs existente. Los costos nuevos principales son almacenamiento y consultas Athena, volumen adicional de logs, y el cómputo periódico del cálculo. Se minimizan con particiones por fecha/cuenta/región, formato columnar y compresión, eventos compactos, retención y procesamiento por lotes. X-Ray o Database Insights pueden apoyar calibración, pero no son obligatorios para el primer modelo de showback. La instrumentación y sus costos también se incluirán como bolsa de observabilidad.

No hay acceso a facturación ni tráfico real de Deuna!, por lo que no se publica una cifra de costo por transacción inventada. La primera validación requiere catálogo de flujos, datos de volumen, configuración de CUR y acuerdo con finanzas sobre costo neto/amortizado y tratamiento de capacidad ociosa.

## 8. Referencias oficiales

- [AWS Data Exports: CUR 2.0](https://docs.aws.amazon.com/cur/latest/userguide/table-dictionary-cur2.html): granularidad horaria e inclusión de IDs de recursos.
- [AWS Well-Architected: recursos compartidos](https://docs.aws.amazon.com/wellarchitected/latest/framework/cost06-bp04.html): medición y reparto de costos compartidos.
- [AWS X-Ray y SQS](https://docs.aws.amazon.com/xray/latest/devguide/xray-services-sqs.html): continuidad del contexto de trazas en mensajes.
- [CloudWatch Database Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Database-Insights.html): señales de carga de Aurora para calibración, no facturación por consulta.
