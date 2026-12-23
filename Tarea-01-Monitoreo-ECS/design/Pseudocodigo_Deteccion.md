# Pseudocódigo de detección

Frecuencia: barrido total cada 5 min; eventos ECS/AAS disparan evaluación puntual; servicios activos o cercanos se reevalúan cada 1 min.
Las métricas se leen en ventanas de un minuto; usar los últimos cinco puntos completos, con margen de ingestión.

```text
for account, region in scope:
  targets = paginate(DescribeScalableTargets(namespace="ecs"))
  services = discover_with_ListClusters_ListServices_and_DescribeServices()
  for service in services:
    if service has no target: emit inventory status UNMONITORED; continue
    max,min = targets[service.resource_id]
    desired,running,pending = service.counts
    cpu,memory = GetMetricData(AWS/ECS, ClusterName,ServiceName, 1m x 5)
    if metrics absent: quality = MISSING; do not interpret as 0
    pressure = cpu > 60 OR memory > 60, for 5 complete points
    near = (desired-min)/(max-min) >= .90 if max>min else desired>=max
    at_max = desired>=max
    provisioning = desired>running AND (pending>0 OR startup failures)
    if provisioning: candidate = PROVISIONING_IMPAIRED
    else if at_max and pressure: candidate = CRITICAL
    else if at_max: candidate = MAX_REACHED
    else if near: candidate = NEAR_LIMIT
    else: candidate = NORMAL
    require candidate to persist 2 evaluations for near/max; critical needs 5m pressure
    require 5m below exit threshold (CPU and memory < 55, desired<max) for recovery
    compare candidate with prior state in DynamoDB using conditional write
    emit one JSON state-change event to CloudWatch Logs only after successful transition
    on repeated state: update last_seen; optional 60m heartbeat for dashboard freshness
```

Los eventos disparan lectura fresca de las API: su contenido no se usa como verdad actual. Un evento perdido se corrige en el barrido. Las escrituras condicionales y event_id estable controlan duplicados. Si falla la emisión tras persistir, un estado outbox=PENDING se reintenta; marcar SENT tras confirmar entrega. Para garantías más fuertes de entrega, agregar un mecanismo de cola en una fase posterior.
