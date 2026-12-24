# Comunicaciones durante el incidente

Los textos son **ejemplos hipotéticos**. Se reemplazan los campos entre corchetes con métricas confirmadas; nunca se presentan como hechos los valores que el escenario no proporciona.

## Equipo técnico — canal de incidente

**02:50 [zona horaria] — Inicio.** `payments-processor` alcanzó el máximo configurado de 10 tareas y p99 > 4 s. Confirmando `desired/running/pending`, errores, throughput y tiempo por dependencia. [Nombre] coordina; [Nombre] revisa ECS y trazas; [Nombre] revisa Aurora/proveedor. No aplicar cambios no coordinados. Próxima actualización: [hora].

**Actualización.** Impacto confirmado: [rutas/región, volumen y tasa de error]. Evidencia: [métrica y ventana]. Hipótesis principal: [capacidad/DB/proveedor], confianza [baja/media/alta]. Acción única en curso: [cambio y responsable], criterio de éxito: [p99, errores, pagos]. Rollback: [acción]. Próxima actualización: [hora].

## Producto y soporte

**Inicio.** Estamos investigando una degradación en el procesamiento de pagos desde aproximadamente [hora]. Algunas operaciones pueden tardar más de lo habitual; el alcance exacto está en verificación. Estamos priorizando la integridad de las transacciones y confirmaremos el estado de cualquier pago de resultado incierto antes de recomendar un nuevo intento. Próxima actualización: [hora].

**Recuperación.** La latencia volvió al rango esperado a las [hora] y seguimos observando el servicio. Hay [cantidad] operaciones pendientes de conciliación / no se identificaron operaciones pendientes, según evidencia disponible. Compartiremos el cierre cuando termine esa verificación.

## Dirección / C-Level

**Resumen ejecutivo.** A las [hora] detectamos degradación de `payments-processor`: p99 > 4 s y escalamiento en el máximo configurado. Impacto confirmado: [número o porcentaje de pagos, regiones, duración]. Riesgo principal: [demora / operaciones de estado incierto], sin evidencia de [duplicados/pérdida] **solo si** la conciliación lo confirma. Mitigación actual: [acción]. Próxima actualización: [hora]. La causa permanece en investigación.

**Cierre ejecutivo.** Servicio estabilizado desde [hora]. Impacto final: [volumen, duración, clientes]. Estado de conciliación: [completo / pendiente con responsable y fecha]. Causa confirmada: [resumen respaldado por evidencia] o “pendiente de postmortem”. Acciones prioritarias: [máximo tres, con dueño y fecha].

## Reglas de comunicación

- Usar una sola fuente de estado y una hora con zona horaria explícita.
- Separar **hechos**, **hipótesis** y **acciones**; registrar quién aprobó cada cambio.
- No compartir IDs de clientes, datos de tarjetas ni secretos en canales generales.
- No prometer ETA ni ausencia de duplicados hasta contar con evidencia de recuperación y conciliación.
- Si el impacto cambia, actualizar inmediatamente a las tres audiencias; no esperar la cadencia programada.
