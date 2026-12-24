# Prueba técnica DevSu

Este repositorio reúne los entregables de las cuatro tareas.

## Estado

Las tareas 1 y 2 contienen propuestas de diseño. La tarea 3 contiene una implementación Terraform en un repositorio independiente. No se ha desplegado infraestructura AWS.

## Estructura

```text
IAC-AWS-DEVSU/
├── README.md
├── Tarea-01-Monitoreo-ECS/
│   ├── design/Pseudocodigo_Deteccion.md
│   ├── docs/diagramas/
│   ├── docs/entregables/
│   └── examples/Eventos_Alertas.json
├── Tarea-02-Costeo-Transacciones/
│   ├── Propuesta_Tecnica_Costeo_Transacciones.md
│   ├── Pipeline_Calculo.md
│   ├── Modelo_Evento_Consumo.json
│   ├── Reglas_Atribucion.xlsx
│   ├── Diagrama_Arquitectura.drawio
│   └── Dashboard_Costeo.drawio
├── Tarea-03-Terraform/
│   └── README.md                # Enlace al repositorio IaC
└── Tarea-04-Incidente-Produccion/
    ├── Respuesta_Incidente_Payments_Processor.md
    ├── Arbol_Diagnostico.drawio
    ├── Comunicaciones_Incidente.md
    └── Plantilla_Postmortem.md
```

## Tareas

| Tarea | Tema | Estado |
|---|---|---|
| 1 | Monitoreo del máximo de tareas en ECS | Propuesta de diseño |
| 2 | Costeo por tipo de transacción | Propuesta de diseño |
| 3 | Implementación IaC con Terraform | [Repositorio independiente](https://github.com/Bryan47749/Technical-Assessment-IaC) |
| 4 | Incidente de producción en payments-processor | [Runbook y anexos](Tarea-04-Incidente-Produccion/Respuesta_Incidente_Payments_Processor.md) |

La tarea 4 describe un escenario hipotético; no registra una intervención real en producción.
