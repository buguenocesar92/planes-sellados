Repo: /home/cesar/ai-worktrees/hefesto-cierres-integracion (rama feature/cierres-aceleracion). Hay un merge en curso de feature/faker-php con conflictos en:
- packages/hefesto-php/composer.json
- packages/hefesto-php/tests/EsqueletoTest.php
- packages/hefesto-php/tests/Pest.php

Resolución exacta: conservar AMBOS prefijos PSR-4, `Hefesto\StateMachine\` (src/StateMachine/) y luego `Hefesto\Testing\` (src/Testing/), en ese orden, en los tres archivos (en composer.json con coma entre ambos y sin coma tras el último; en EsqueletoTest el array esperado con los 5 prefijos Chile, Core, Crypto, StateMachine, Testing). No cambies nada más.

Luego:
1. `git add` de esos tres archivos y `git commit --no-edit` (cierra el merge; sin atribución a IA).
2. `git merge --no-ff -m "Integra feature/faker-py en cierres de aceleración" feature/faker-py` y `git merge --no-ff -m "Integra feature/mcp-contexto en cierres de aceleración" feature/mcp-contexto`. Si hay conflicto, resuélvelo conservando ambos lados cuando sean adiciones independientes; si no es obvio, detente y explica.
3. Instala dependencias necesarias sin tocar archivos versionados: `composer install --no-interaction --no-scripts` en la raíz, `npm ci --prefix schemas/typespec`, `cd data-py && uv sync --locked`.
4. Corre y reporta la salida resumida (líneas de totales) de:
   - `./vendor/bin/pest --colors=never --test-directory=packages/hefesto-php/tests packages/hefesto-php/tests`
   - `./vendor/bin/phpstan analyse -c packages/hefesto-php/phpstan.neon --memory-limit=2G --no-progress`
   - `./vendor/bin/pint --test packages/hefesto-php`
   - `npm --prefix schemas/typespec run test:statemachine` y `npm --prefix schemas/typespec run compilar`
   - `cd core-rs && cargo fmt --all -- --check && cargo clippy --workspace --all-targets --locked -- -D warnings && cargo test --workspace --locked`
   - `cd data-py && uv run pytest -q && uv run ruff check .`
   - `node --test tools/mcp-hefesto-context/test/protocol.test.mjs tools/mcp-hefesto-context/test/cap.test.mjs tools/mcp-hefesto-context/test/schema-map.test.mjs tools/mcp-hefesto-context/test/catalog.test.mjs tools/mcp-hefesto-context/test/check-tsp.test.mjs tools/mcp-hefesto-context/test/diagnostics.test.mjs`
   - `./vendor/bin/pest --colors=never` en la raíz (suite del scaffold) si corre en el host; si exige docker o base de datos, dilo y no lo fuerces.
5. Si algo falla por la integración (no por entorno), NO lo arregles: reporta archivo, test y error exacto.

Prohibido: push, PR, cambiar de rama, git stash, git reset, tocar .githooks. Al final: lista de commits nuevos (`git log --oneline -10`) y el resultado de cada comando.
