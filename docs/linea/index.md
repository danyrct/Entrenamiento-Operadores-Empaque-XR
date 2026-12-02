---
title: Línea de empaque
nav_order: 3
has_children: true
permalink: /docs/linea/
---

# Línea de empaque virtual

La línea reproduce el flujo de empaque de producto terminado. Cada equipo tiene su pantalla HMI, una torreta de estado (verde / ámbar / roja) y su paro de emergencia.

```mermaid
flowchart LR
    P[Pesadora] -->|producto| V[VFFS]
    V -->|bolsas| J[/Banda J · 45°/]
    J --> S[Seal Checker]
    S -->|bolsas buenas| G[GUACP]
    S -->|rechazos| D[(Desperdicio)]
```
![Diagrama general de línea de empaque]({{ "/assets/img/linea_general.png" | relative_url }})


| Torreta | Significado |
|:--|:--|
| 🟢 Verde | Operación normal |
| 🟠 Ámbar | Baja velocidad, pérdida de temperatura o equipo detenido |
| 🔴 Roja | Falla |
