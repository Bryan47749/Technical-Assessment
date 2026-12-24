# Plantilla de postmortem — `payments-processor`

> Plantilla para completar después del incidente. Los únicos datos conocidos del escenario son la alerta a las 02:47, el máximo de 10 tareas y p99 > 4 s. Todo lo demás requiere evidencia.

## Resumen ejecutivo

- Fecha, zona horaria y duración: [pendiente]
- Severidad y responsable del incidente: [pendiente]
- Servicios y regiones afectados: [pendiente]
- Impacto en pagos: completados tarde, fallidos, pendientes y de estado incierto [pendiente]
- Estado de conciliación financiera: [pendiente]
- Causa confirmada y confianza de la conclusión: [pendiente]

## Línea de tiempo

| Hora con zona | Evento observado | Fuente de evidencia | Decisión / responsable | Resultado |
|---|---|---|---|---|
| 02:47 | Alerta: 10/10 tareas, p99 > 4 s | Sistema de alertas | Guardia recibe escalamiento | Investigación iniciada |
| [hora] | [hecho] | [dashboard, trace, evento, consulta] | [acción y aprobador] | [medida posterior] |

## Impacto medido

Definir ventana afectada y línea base comparable. Reportar volumen de pagos, p50/p95/p99, error rate, timeouts, backlog, edad de mensajes, transacciones duplicadas y transacciones sin resultado confirmado. Distinguir impacto observado de impacto estimado. Registrar si hubo efectos sobre otros flujos monetarios o no monetarios.

## Análisis causal

1. **Disparador:** [cambio o evento que inició la degradación, con evidencia].
2. **Mecanismo:** [cómo produjo latencia y/o aumentó la demanda de tareas].
3. **Factores contribuyentes:** [límite ECS, DB, proveedor, reintentos, configuración, capacidad o visibilidad].
4. **Hipótesis descartadas:** [señal revisada y motivo de descarte].
5. **Por qué la detección y respuesta ocurrieron en ese momento:** [latencia de alertas, umbrales, runbook, acceso].

No registrar “máximo de tareas” como causa raíz sin demostrar qué agotó la capacidad o mantuvo ocupadas las tareas.

## Respuesta y aprendizaje

- Acciones ejecutadas, responsable, hora, resultado medido y rollback disponible: [pendiente]
- Qué redujo el impacto: [pendiente]
- Qué aumentó el impacto o retrasó el diagnóstico: [pendiente]
- Qué información faltó durante la guardia: [pendiente]
- Cambios temporales aún activos y fecha para revertirlos: [pendiente]

## Acciones preventivas

| Acción concreta | Tipo | Prioridad | Responsable | Fecha | Criterio de aceptación |
|---|---|---|---|---|---|
| [Ej. alerta de p99 + error rate con contexto de tareas efectivas] | Detección | [P1/P2] | [nombre] | [fecha] | [prueba y umbral] |
| [Ej. revisar límite ECS frente a margen de Aurora y proveedor] | Capacidad | [P1/P2] | [nombre] | [fecha] | [simulación de carga] |
| [Ej. verificar idempotencia y conciliación de pagos inciertos] | Integridad | [P1/P2] | [nombre] | [fecha] | [prueba de reintentos/duplicados] |

## Seguimiento y cierre

- Revisión con infraestructura, pagos, producto y seguridad: [fecha]
- Evidencia de acciones completadas: [enlaces]
- Riesgo residual aceptado y aprobador: [pendiente]
- Fecha de comprobación de efectividad: [pendiente]
