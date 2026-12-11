# hefesto-laravel-shared: ventana-anonimizacion (4-dic)

- **PR:** #20 → develop, base 6026f8f, cabeza 9e7fe8b, 4 commits.
- **Problema:** con `desvincular()` llamado después de `anonimizar()` y de la evidencia, si la transacción cruzaba de segundo, la evidencia recibía el ref junto al instante exacto. Lo detectó el CI de MariaDB, run 47328083472. Estaba también en la v0.2.0.
- **Arreglo:**
  - la ventana se fija al entrar a la transacción y llega como `desvincular(desde:)`, con la zona normalizada;
  - `truncarAlDia()` trunca al día los instantes de la anonimización en la persona y en las filas con ref;
  - nunca toca `created_at` ni las columnas congeladas; tiene piso en `created_at` y tope en `now()`;
  - el riesgo residual quedó documentado como «César dijo, 4-dic» en el CHANGELOG, `modulo.md` y la EIPD.
- **Ronda 2:** la frontera de la persona. No se copió el filtro de las tablas: el piso es la guarda equivalente. Se corrigieron el comentario y el docblock, y se agregaron 2 tests de regresión, uno comprobado con mutación.
- **Construcción y revisión:**
  - construyó sonnet, como fallback declarado;
  - criticaron los planes Opus (4 rondas) y Gemini;
  - Opus aprobó la ronda 1 y Codex dio la aprobación final, en la ronda 2, sobre 6026f8f..9e7fe8b.
- **Evidencia:** CI estricto OK en 9e7fe8b en los tres motores. La suite local dio 742 passed, con 1 risky (correo:probar, preexistente) y 15 skipped por motor.
- **Para muni (dev-9e):** `hefesto-laravel-shared-ventana-anonimizacion.diff`, solo `src/` y `tests/`.
- **Remediación de datos de la 0.2.0:** no hace falta, porque no hay datos reales (César, 3-dic). Va una nota en UPGRADING.
