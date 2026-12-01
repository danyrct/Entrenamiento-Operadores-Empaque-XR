---
title: Módulos de entrenamiento
nav_order: 4
has_children: true
permalink: /docs/modulos/
---

# Módulos de entrenamiento

El entrenamiento tiene 3 módulos:
- **Corrida perfecta:** se le enseña al usuario la línea de empaque, las HMI y el SCADA para que se familiarice con el entorno.
- **Solución de fallas:** suena una alarma para avisar al operador que algo está fallando. Indicadores visuales lo guían para encontrar la falla y resolverla con un conjunto de instrucciones, y el SCADA le da métricas rápidas del estado de la línea.
- **Evaluación:** el operador resuelve las fallas con ayudas limitadas, que restan puntos.

---

## Wireframe

![Wireframe general del proyecto]({{ "/assets/img/wireframe_completo.png" | relative_url }})

Se inicia con un menú donde el usuario escribe su nombre y elige el módulo que quiere ejecutar.

---

## Flujo de entrada

El operador escribe su nombre en el menú, elige un módulo y, la primera vez, hace un tutorial de gestos. Si su nombre ya está registrado, entra directo al módulo.

```mermaid
flowchart LR
    A[Escribir nombre] --> B{¿Ya registrado?}
    B -- No --> C[Tutorial de gestos]
    B -- Sí --> D[Módulo]
    C --> D
    D --> E[Resultados]
```

| Módulo | Propósito |
|:--|:--|
| 1 · Corrida perfecta | Conocer la línea operando normalmente |
| 2 · Solución de fallas | Resolver 5 fallas reales, con guía paso a paso |
| 3 · Evaluación | Resolver las fallas con ayudas limitadas, que restan puntos |
