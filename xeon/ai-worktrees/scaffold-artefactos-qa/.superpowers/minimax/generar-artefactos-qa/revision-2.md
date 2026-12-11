El ítem 1 de la revisión anterior quedó corregido:

- **El cambio:** `tools/generar-artefactos-qa.mjs:352` ahora usa `Math.max(0, reglaMin.value - 1)`, que es exactamente la corrección pedida.
- **El commit:** está en el commit 36167195, que toca un solo archivo y trae un mensaje en español con el porqué.
- **La evidencia:** no ejecuté nada; me baso en `verificacion.txt`, producido por MiniMax.
  - La reproducción falla con `RangeError: Invalid count value: -1` y salida 1 antes del cambio, y sale con 0 después. Ese error coincide con la línea vieja del diff.
  - La suite vuelve a dar `# pass 13 / # fail 0`.
  - `--verificar` termina con 0 en la etapa final.
  - Los dos escáneres no encuentran nada: 0 ALTO y 0 MEDIO.

El diff incremental no tiene nada fuera de alcance: es una sola línea. El árbol de trabajo está limpio y no aparece ningún problema de seguridad nuevo.

VEREDICTO: APROBADO
