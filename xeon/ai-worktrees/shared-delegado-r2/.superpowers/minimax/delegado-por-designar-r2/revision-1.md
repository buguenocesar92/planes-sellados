Revisé los cambios desde `a27c91c` contra el plan sellado `delegado-por-designar-r2`. No encontré nada que corregir.

**Por tarea:**
- **Tarea 1:** `src/Privacidad/DelegadoDeProteccion.php` y su test coinciden con el contrato y el test del plan, palabra por palabra. En `verificacion.txt` el rojo falla con `Class ... not found` (salida 2) y el verde da `10 passed`, lo que el plan esperaba. `config/privacidad.php` no cambió: la verificación final `git diff --quiet` dio salida 0.
- **Tarea 2:**
  - Los tres lugares que leen el delegado usan los fragmentos exactos del plan:
    - `ExportacionDeDatos.php:84`;
    - `ExportarRatCommand.php`, en tres puntos: el `use`, el responsable del JSON y `responsableIncompleto()` con su docblock, con 5 espacios de sangría;
    - `DiagnosticoCommand.php`, en el filtro, la consecuencia y el `arreglo`.
  - El test nuevo es el del plan, sin cambios.
  - El rojo da `10 failed, 3 passed` y los fallos son los que el plan anticipaba. El verde pasa 39 tests, incluidos los tres archivos existentes, que no se editaron.
  - Las comprobaciones de que la regla vive en un solo lugar y de que no hay otros lectores del delegado salieron 0. Lo contrasté con el diff: `'por designar'` entre comillas aparece solo en la constante, y no queda ningún `blank()` ni `trim()` sobre el delegado.
- **Tarea 3:** la entrada `## [1.28.0] - 2026-12-06` del CHANGELOG y el párrafo de `docs/privacidad/modulo.md` son el texto del plan. La entrada quedó en la línea 10 y el párrafo en la 155. No hay sección `## [Sin publicar]` y el CHANGELOG solo agrega líneas. La verificación salió 0.

**Verificación final:** Pest da `781 passed, 7 skipped`, igual que la referencia del plan. PHPStan da `[OK] No errors` y Pint, `passed`. `red-team-fuzzer` no encontró nada. `universal-pattern-detector` solo reportó 3 hallazgos BAJOS de estilo, sobre código que ya existía o sobre la refactorización que el plan descartó a propósito; ninguno bloquea.

**Seguridad y alcance:** no hay entradas que controle un usuario, consultas, URLs externas ni secretos en el código. Los 8 archivos tocados están todos en el plan, en 3 commits (uno por tarea), con mensajes en español y sin atribución a IA. `composer test:mariadb` no se corrió, como el plan preveía: hay que correrlo antes de publicar el tag.

VEREDICTO: APROBADO
