# Anexo del arquitecto 4 (10-dic): test 8, contraste del hero

Decisión: opción **b**, con un tope en el velo.

- Se autoriza bajar el alfa del centro de los dos halos de `Hero.astro` (líneas de los halos tocadas en el anexo 3, solo los
  stops de `color-mix`). No se toca ningún otro elemento del hero.
- Objetivo: el test 8 pasa, sin cambios en su forma de medir (peor caso: los dos halos superpuestos sobre el píxel más claro
  del vídeo, `rgb(1,159,190)`), con el velo `--hf-bg` en **NN ≤ 85 %**. Elige el alfa más alto que cumpla ≥ 4,5:1 con
  margen (≥ 4,6:1) y anota en el commit el contraste medido.
- Si con alfa 0 en los halos el test 8 todavía no pasa con NN ≤ 85: usa el NN mínimo que pasa con halos al 0 % y anótalo.
  En ese caso no regeneres el vídeo: es una decisión aparte.
- Las opciones a, c y d quedan descartadas: a quita el vídeo, c debilita la medición y d es una tarea de assets.
- Antes de commitear, revisa el índice: los 3 `git mv` de los logos ya están staged. Commitea solo con
  `git commit --only -- <rutas>`, incluidos esos renombres si son de la Tarea 2.
- Después sigue con la verificación completa de la Tarea 2 (script de solape, `[2a]`, `[5d]`), luego la Tarea 3 y la final.
