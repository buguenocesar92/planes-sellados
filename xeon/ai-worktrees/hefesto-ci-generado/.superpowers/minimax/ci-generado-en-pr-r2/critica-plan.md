Revisé el plan contra el código: `GeneradoEnPullRequestTest.php`, `Preset.php`, `EjecutarHerramienta.php`, `Operacion.php`, `Paso.php`, `Planificador.php`, `phpstan.neon`, `red-team-fuzzer` y `ci-github.sh`.

**Lo que está bien:**
- El diagnóstico del test vacío es correcto: `GeneradoEnPullRequestTest.php:192-198` solo asierta dentro del `if`, y `Preset.php:38` solo agrega la operación si `reposLocales !== null`.
- El `paquete-compartido` siempre entra en el plan (`Planificador.php:25`), así que el filtro tiene sobre qué actuar.
- Existen `EjecutarHerramienta::argumentos()` y `describir()` (`:37-45`), la descripción interpola la ruta (`Preset.php:49`), y `Paso::$operacion` es público (`Paso.php:14`).
- `--base` existe en `red-team-fuzzer` (línea 11) y `--repo` en `ci-github.sh:20`.

**Objeciones:**

1. **El caso nuevo indexa antes de contar (Tarea 2, paso 2).** `$operacion = array_values($reposLocales)[0]->operacion;` va antes de `toHaveCount(1)`. Con la guarda invertida, el array queda vacío y el test se cae con «Undefined array key 0», no con la aserción. Además, el criterio «rojo también con la invertida» no tiene ningún comando que lo registre.
   **Corrección:** asertar primero `expect($reposLocales)->toHaveCount(1);`, y recién después `$operacion = array_values($reposLocales)[0]->operacion;` y las dos aserciones `toContain`. Hay dos salidas: agregar a la Tarea 2 la misma verificación `--rojo`/verde con `--filter="activa repos locales una sola vez"` y un nombre de carga distinto (`cigen-r2-t2b`), o quitar del criterio de aceptación el texto «(rojo también con la invertida)».

2. **Dos versiones del mismo closure (Tarea 2, pasos 1 y 2).** El paso 1 trae `fn (Paso $paso): bool => $paso->operacion instanceof … && $paso->operacion->script() …`. Después pide «en ambos filtros usar la forma segura para PHPStan» con `($op = $paso->operacion) instanceof …`. Encima, la justificación no aplica: `phpstan.neon:30-37` no analiza `tests/` (lo dice la línea 29).
   **Corrección:** dejar una sola forma, la del paso 1 (`Paso` es `readonly`, así que el estrechamiento por `instanceof` sobre la propiedad es válido), y borrar la frase «En ambos filtros usar la forma segura para PHPStan…» con su snippet.

3. **«Vacío» puede ser cierto sin probar nada (Tarea 2, paso 1).** Si el `Planificador` dejara de incluir `paquete-compartido`, `toBeEmpty()` seguiría en verde.
   **Corrección:** antes del `toBeEmpty`, agregar un ancla en el primer test:
   ```php
   expect(array_filter($pasos, fn (Paso $paso): bool => $paso->operacion instanceof EjecutarHerramienta && $paso->operacion->script() === 'tools/usar-paquete-compartido.php'))->toHaveCount(1);
   ```

4. **La regla de alcance choca con la Tarea 1.** «Solo se edita `tests/Generador/GeneradoEnPullRequestTest.php` (Tarea 2)», pero la Tarea 1 commitea el borrado de `.superpowers/minimax/ci-generado-en-pr/plan.md` del índice. Un constructor que siga el texto al pie de la letra se bloquea.
   **Corrección:** cambiar la regla a «Solo se edita `tests/Generador/GeneradoEnPullRequestTest.php` (Tarea 2); la Tarea 1 solo saca rutas del índice con `git rm --cached`, sin tocar archivos en disco».

5. **No dice cómo se obtiene el `<run-id>` (Publicación, paso 3).**
   **Corrección:** agregar
   ```bash
   RUN=$(gh run list -R Hefesto-spa/hefesto-scaffold --workflow generador.yml --event pull_request --branch fix/ci-generado-en-pr --commit "$(git rev-parse HEAD)" --limit 1 --json databaseId --jq '.[0].databaseId')
   ```
   y usar `"$RUN"`. Si sale vacío: `bloqueo.md`. Pasar también `--sha "$(git rev-parse HEAD)"` a `ci-github.sh`, para que pruebe el commit del merge y no otro.

6. **El nombre del job de la matriz está supuesto (Publicación, paso 3).** El filtro `startswith("Proyecto generado")` y la distinción «job `postgres`» / «`mariadb`» dependen de cómo GitHub nombra los jobs de la matriz. El `jq` no separa por motor.
   **Corrección:** filtrar `select(.name|startswith("Proyecto generado") and contains("postgres"))` y otro igual con `"mariadb"`. Antes, comprobar en `generador.yml` el `name:` del job `generado`. Si no empieza con «Proyecto generado», usar el prefijo real.

CRITICA: OBJECIONES
