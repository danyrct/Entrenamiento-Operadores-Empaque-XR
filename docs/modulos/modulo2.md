---
title: "Módulo 2 · Solución de fallas"
parent: Módulos de entrenamiento
nav_order: 2
---

# Módulo 2 · Solución de fallas

Todo se hace con las manos: ningún paso de una falla usa botones de interfaz. En cada paso, la guía visual señala primero la herramienta y después el lugar donde se usa.

![Módulo 2]({{ "/assets/images/modulo2.gif" | relative_url }})

## Fallas

### 1. Mordazas de la VFFS (fugas y bolsas dobles)
1. Revisar SCADA → Calidad y Proceso.
2. Paro de la VFFS y retirar las bolsas rechazadas.
3. **LOTO**: interruptor en OFF, candado y válvula en EXH.
4. Ponerse guantes y limpiar las mordazas con el paño.
5. Quitar el LOTO, ajustar SP a 145 °C y liberar el paro.
6. Verificar 3 bolsas buenas.

### 2. Pesadora atascada (bolsas vacías)
1. Revisar SCADA → Calidad y detener la VFFS.
2. Revisar la HMI de la pesadora y detenerla.
3. Retirar los trozos al contenedor y liberar la pesadora.
4. Desechar las bolsas vacías, liberar la VFFS y verificar.

### 3. Banda J fuera de 45° (rechazos falsos)
1. Revisar SCADA → Calidad y Proceso.
2. Observar la entrada del Seal Checker.
3. Ajustar la palanca a 45° y verificar.

### 4. Atasco en el Seal Checker
1. Revisar SCADA → Estatus y detener el Seal Checker.
2. Retirar las bolsas trabadas al contenedor.
3. Limpiar el cepillo y ajustar la palanca a 45°.
4. Liberar el paro y verificar.

### 5. Caja atorada en la GUACP
1. Revisar SCADA → Estatus y detener la GUACP.
2. **LOTO**: válvula en EXH y candado.
3. Retirar la caja deformada.
4. Limpiar las 7 ventosas y medir con el calibrador de 4 mm.
5. Quitar el candado, poner el aire en ON y liberar el paro.

{: .nota }
Un paso hecho antes de que le toque sí cuenta, aunque resta puntos por desorden. "Verificar" siempre va al final.
