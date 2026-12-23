# Pipeline automatizado de cálculo

## Entrada

1. **Catálogo versionado de flujos:** ruta/operación → tipo monetaria o no monetaria; versión efectiva y equipo dueño.
2. **Eventos de consumo:** esquema de `Modelo_Evento_Consumo.json`, correlacionados por `transaction_id`, `attempt_id`, `trace_id`, recurso y tiempo UTC.
3. **CUR 2.0:** exportación a S3 con granularidad horaria y recursos cuando AWS los provea. Se guarda el manifiesto y la fecha de actualización.
4. **Reglas de atribución:** servicio, operación, unidad, prioridad, versión, fecha de vigencia y tratamiento del costo fijo.

## Proceso por ventana horaria

```text
verificar que la ventana esté cerrada y que CUR tenga datos
leer eventos de consumo de la ventana y tolerancia para pasos tardíos
validar esquema, tipo de transacción, identificadores y unidades
deduplicar por usage_event_id; conservar intentos legítimos
agrupar CUR en bolsas de costo por cuenta, región, recurso, operación y hora
normalizar descuentos y costo amortizado según la política financiera
para cada bolsa:
    seleccionar la regla vigente
    sumar unidades de consumo elegibles
    si suma > 0: asignar costo proporcionalmente
    si suma = 0: registrar costo sin atribuir y razón
agrupar por transaction_id y transaction_type
separar éxito, fallo, reintento, capacidad ociosa y residual
conciliar suma de atribución + residual contra CUR
publicar partición versionada y actualizar puntero de lectura
emitir métricas de calidad, frescura y fallas del pipeline
```

## Frecuencia y correcciones

Una ejecución diaria es suficiente para reportes financieros; un cálculo provisional horario permite a producto ver tendencias. Se reprocesan los últimos días cuando CUR cambia y se preservan versiones para auditoría. Si el cálculo falla, no se publica una partición incompleta. El dashboard indica `provisional` o `cerrado` y la última actualización.

## Controles de aceptación

- `transaction_type` reconocido en ≥ 99 % de transacciones lógicas; el resto se muestra como `unknown`.
- Diferencia entre bolsas CUR y suma atribuida más residual ≤ 0,1 % después de redondeo.
- Eventos duplicados no cambian el resultado; reintentos reales sí suman costo.
- Ningún identificador de cliente, monto o dato de pago aparece en el evento de consumo.
- Para una transacción que cruza horas, cada operación consume el costo de su hora y el total se agrega al mismo `transaction_id`.
- Costos sin señal o sin recurso quedan visibles como residual con causa.

## Operación con Terraform

La propuesta se gestionaría con Terraform: exportación CUR, buckets y políticas, catálogo de Athena, ejecución programada, rol IAM de lectura/escritura acotada y configuración de retención/cifrado. Este entregable documenta el diseño; no crea recursos ni código Terraform.
