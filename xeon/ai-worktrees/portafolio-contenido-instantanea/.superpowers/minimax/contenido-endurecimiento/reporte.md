# Reporte del constructor — contenido-endurecimiento

Todas las tareas 1-4 cumplidas con rojo y verde registrados. Desviaciones y límites:

1. **`npx astro check` no se pudo ejecutar.** `@astrojs/check` y `typescript` no son dependencias del repo; el comando
   pide instalarlas (prompt interactivo) y `verificar.sh` registró `exit=0` aunque no chequeó nada. Ese exit=0 NO es
   evidencia. `npx tsc --noEmit` tampoco existe (exit=1 registrado). `quality.yml` solo corre `npm test` y
   `npm run build`, ambos en verde. No se añadieron dependencias (regla del plan). Chequeo de tipos pendiente.
2. **Código `hash_no_coincide`:** el plan lo exige para un archivo sobre el tope, pero el código existente para un hash
   distinto es `hash_distinto` (con test existente que no se puede tocar). Se añadió `hash_no_coincide` solo para el
   exceso de tamaño; `hash_distinto` se conserva.
3. **Tarea 1:** el primer commit salió con U+2028/U+2029 literales (rompían el parseo); se corrigió en un segundo commit
   con escapes ` `/` `. En el test de la tarea 3 también se usan escapes en vez de caracteres literales.
4. `alt` de `medios` conserva su esquema anterior (el plan no pide acotarlo).
