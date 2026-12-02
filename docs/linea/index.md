---
title: Línea de empaque
nav_order: 3
has_children: true
permalink: /docs/linea/
---

# Línea de empaque virtual

La línea reproduce el flujo de empaque de producto terminado. Cada equipo tiene su pantalla HMI, una torreta de estado (verde / ámbar / roja) y su paro de emergencia.

Vista abstracta de línea de empaque
![Diagrama general de línea de empaque]({{ "/assets/img/linea_general.png" | relative_url }})

Vista modelada en Unity de línea de empaque
![Línea de empaque]({{ "/assets/img/linea.png" | relative_url }})

Acercamiento línea de empaque
![Acercamiento de línea de empaque]({{ "/assets/img/linea1.png" | relative_url }})

| Torreta | Significado |
|:--|:--|
| 🟢 Verde | Operación normal |
| 🟠 Ámbar | Baja velocidad, pérdida de temperatura o equipo detenido |
| 🔴 Roja | Falla |
