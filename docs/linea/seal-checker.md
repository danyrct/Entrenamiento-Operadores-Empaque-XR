---
title: Seal Checker
parent: Línea de empaque
nav_order: 3
---

# Seal Checker · Ishida TSC-AC

Verifica el sellado de cada bolsa y rechaza las que tienen fuga. Recibe las bolsas por la **Banda J**, cuyo ángulo se ajusta con una palanca (valor correcto: 45°, palanca vertical).

![Seal Checker en el entorno virtual]({{ "/assets/images/seal-checker.png" | relative_url }})

## Qué se simula
- Pantalla HMI del Seal Checker.
- Palanca de la Banda J con sector graduado y pantalla de ángulo.
- Cepillo de limpieza y acumulación de bolsas: si hay un atasco, la VFFS se detiene a los 15 s.

## Fallas que se entrenan
- Banda J fuera de 45°: rechazos falsos.
- Atasco por cepillo sucio y Banda J a 60°.
