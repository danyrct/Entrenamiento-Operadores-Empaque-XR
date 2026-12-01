---
title: Inicio
layout: home
nav_order: 1
---

# Entrenamiento en realidad virtual para operadores de empaque
{: .fs-9 }

Simulador inmersivo para aprender a operar y resolver fallas en una línea de empaque de snacks, usando solo las manos, sin detener la producción real.
{: .fs-6 .fw-300 }

[Ver los módulos](docs/modulos/){: .btn .btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }
[Video demo](https://www.youtube.com/){: .btn .fs-5 .mb-4 .mb-md-0 }

---

## Video demo

<!-- Sube tu video a YouTube (puede ser "no listado") y pega aquí el ID -->
<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;">
  <iframe src="https://www.youtube.com/embed/ID_DEL_VIDEO"
          style="position:absolute;top:0;left:0;width:100%;height:100%;"
          frameborder="0" allowfullscreen></iframe>
</div>

## Estado del proyecto

- **Autor:** TU NOMBRE
- **Asesor:** NOMBRE DEL ASESOR
- **Institución:** TU UNIVERSIDAD — Tesis de licenciatura/maestría, 2026
- **Objetivo:** reducir el tiempo de capacitación y los riesgos de entrenar en la línea real, enseñando la operación y la solución de fallas de cuatro equipos de empaque en un entorno virtual seguro.
- **Tecnologías clave:** Unity, XR Interaction Toolkit, XR Hands (seguimiento de manos), Meta Quest.

## Diagrama a bloques

```mermaid
flowchart LR
    U([Operador con visor VR]) --> M[Menú de entrenamiento]
    M --> M1[Módulo 1<br/>Corrida perfecta]
    M --> M2[Módulo 2<br/>Solución de fallas]
    M --> M3[Módulo 3<br/>Evaluación]
    M1 & M2 & M3 --> L

    subgraph L[Línea virtual de empaque]
        direction LR
        P[Pesadora] --> V[VFFS] --> S[Seal Checker] --> G[GUACP]
    end

    L --> R[Resultados y puntaje]
```

El sistema se divide en tres partes:
1. **Interacción**: seguimiento de manos, menú de la palma y guía visual.
2. **Línea virtual**: los cuatro equipos con sus pantallas HMI, torretas, paros de emergencia y LOTO.
3. **Evaluación**: los pasos de cada falla, las acciones inseguras y el puntaje final.

![Vista general de la línea]({{ "/assets/images/linea-general.png" | relative_url }})
<!-- Reemplaza con una captura real de tu escena -->

## Descripción del sistema

| Categoría | Componente | Función |
|:--|:--|:--|
| Línea | Pesadora multicabezal | Dosifica el producto hacia la VFFS |
| Línea | VFFS (Inspira Series) | Forma, llena y sella las bolsas |
| Línea | Seal Checker | Verifica el sellado y rechaza bolsas con fuga |
| Línea | GUACP | Encajona las bolsas |
| Interacción | Menú de la palma | Moverse, girar, abrir SCADA e inventario |
| Interacción | Guía visual | Aro de luz, haz, letreros e indicadores fuera de vista |
| Seguridad | Paros y LOTO | Paros de emergencia, interruptor, válvula y candados |
| Evaluación | Puntaje por falla | Tiempo, seguridad y orden de los pasos (máx. 500) |
