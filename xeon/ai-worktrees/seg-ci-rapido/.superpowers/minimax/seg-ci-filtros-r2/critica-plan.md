No encontré objeciones que bloqueen el plan. Lo contrasté con `ci.yml`, los dos scripts de `tools/ci/`, `JobsLivianosEnGitHubTest.php`, `RunnersPropiosDelCiTest.php`, `tests/Pest.php`, `lint-workflows.sh` y la crítica r8.

**Lo que coincide con el código real:**
- **Las cuatro objeciones de r8 ya están en el plan:**
  - la regex literal de `ls-files` y el control `['git','ls-files','resources/']`;
  - R3 con `)` o `,` y los controles `SKIP_DOTS` y `File::allFiles( base_path() )`;
  - la firma `filtrosPorRutaCiDeriva(array<ruta_relativa, contenido>)` con claves sintéticas, más el control `app/Foo.php`;
  - las cuatro subcadenas literales de comentarios, exigidas con `toContain`.
- **Los `if` de los cuatro jobs pesados son literales y tienen `needs: [ya-probado, cambios]`:**
  - `tests`: `ci.yml:282-283`
  - `e2e`: `ci.yml:585-586`
  - `transcriptor`: `ci.yml:925-926`
  - `vision`: `ci.yml:962-963`
- **El job `ci-listo` (`ci.yml:1762-1774`) cumple lo pedido:**
  - `needs` lista todos los demás jobs;
  - tiene `if: ${{ always() }}`;
  - `NECESIDADES` está a nivel de job;
  - no tiene `permissions`.
- **Emulador y filtros:**
  - El `if` del emulador (`ci.yml:1185`) solo acepta `tests` saltado cuando `probado == 'true'`, como dice el diagnóstico.
  - La regex de `cambios-terreno` (`ci.yml:1169`) no calza con ningún prefijo de `EXENTOS_DE_PEST`, así que el caso de estructura que cruza los dos tiene sentido.
- **Las correcciones pendientes que el plan describe son reales y quedan cubiertas por casos:**
  - `cambios-por-ruta.sh:33` compara contra `main` en vez de `!= develop`; lo cubren b y b2.
  - `ci-listo.sh:39`, `:55` y `:72` hacen `exit 1` dentro de la pasada; lo cubren los casos de conteo de líneas.
  - `ci-listo.sh:58-67` acepta con `probado=true` el salto de cualquier job fuera de `PARES_DE_SALTO`; lo cubren los casos de `redis-reinicio`, `seguridad` y `escenarios-terreno`.
- **Tests, runners y verificación:**
  - `JobsLivianosEnGitHubTest.php:31` ya incluye `cambios` y `ci-listo`. `cambios` usa la expresión exacta de los jobs livianos y `ci-listo` también.
  - `RunnersPropiosDelCiTest.php:141-148` prohíbe `permissions` fuera de `ya-probado`, y el plan lo respeta.
  - `tests/Pest.php:46-48` aplica `TestCase` solo a `Feature`, así que la indicación de usar `dirname(__DIR__, 2)` en `tests/Unit` es correcta.
  - `lint-workflows.sh` existe y compara la base contra `$PWD` (el árbol de trabajo, sin commit), así que el comando de verificación sí mide los cambios del constructor.
- **Casos de prueba y seguridad:**
  - Revisé la tabla de casos de `cambios-por-ruta.sh` uno por uno contra las reglas 1 a 5: x, y, h, t, u, v, z, za, g2 y s dan lo que el plan dice. Las listas de «sin git» y «con `::warning`» son coherentes.
  - En seguridad no veo inyección: `BASE_REF`, `BASE_DEL_PR` y `toJSON(needs)` entran por `env:`, no interpolados en `run:`. El script no imprime rutas del diff y `ci-listo.sh` no reimprime `outputs`.

**Riesgos que el plan ya declara (no son objeciones):**
- El candado de deriva solo ve concatenaciones literales. No detectaría algo como `"{$servicio}/app"` interpolado; el plan lo asume y lo cubre con el push a develop, que corre todo.
- La prueba del salto en un PR real queda pendiente para después del merge, con el comando exacto en el informe de cierre.

CRITICA: SIN_OBJECIONES
