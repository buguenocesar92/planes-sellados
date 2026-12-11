Repo: /home/cesar/ai-worktrees/hefesto-cierres-integracion (rama feature/cierres-aceleracion). Tarea: integrar origin/develop (5549530, ya incluye el motor declarativo #142 y otros fixes) en esta rama, resolviendo conflictos SIN perder nada de ningún lado.

1. `git fetch origin && git merge --no-ff origin/develop -m "Integra develop en cierres de aceleración"`. Conflictos esperados en:
   .github/workflows/data-py.yml, core-rs/Cargo.lock, core-rs/README.md, packages/hefesto-php/composer.json,
   packages/hefesto-php/phpstan.neon, packages/hefesto-php/src/Core/NucleoServiceProvider.php,
   packages/hefesto-php/tests/EsqueletoTest.php, packages/hefesto-php/tests/Pest.php, presets/rust-wasm/preset.json,
   tests/Generador/CiDelNucleoTest.php.
2. Reglas de resolución:
   - Son adiciones independientes de dos ramas: conservar AMBAS (prefijos PSR-4 de los dos lados en orden alfabético,
     entradas de `suggest`/`require-dev` de ambos, paths de phpstan de ambos, filtros `paths:` de ambos en workflows,
     crates/miembros/features de ambos, descripciones de ambos en README/preset, ambos registros en
     `NucleoServiceProvider::register()`/`boot()`).
   - Tests candado (EsqueletoTest, CiDelNucleoTest): deben exigir la UNIÓN de lo que exigía cada lado.
   - `core-rs/Cargo.lock`: no editar a mano: tomar la versión de develop (`git checkout --theirs core-rs/Cargo.lock`) y
     regenerar con `cd core-rs && cargo generate-lockfile --offline` si hace falta, o `cargo metadata --locked` debe
     pasar; si `--locked` falla, `cargo update -w --offline` (solo miembros del workspace) y explica.
   - Si dos lados definen lo MISMO de forma distinta (no una simple adición), detente y explica en vez de elegir.
3. Instala deps ignoradas por git si faltan (`composer install --no-interaction --no-scripts`, `npm ci --prefix schemas/typespec`, `cd data-py && uv sync --locked`).
4. Verifica, en serie (una suite pesada a la vez), y reporta los totales:
   - `./vendor/bin/pest --colors=never --test-directory=packages/hefesto-php/tests packages/hefesto-php/tests`
   - `./vendor/bin/phpstan analyse -c packages/hefesto-php/phpstan.neon --memory-limit=2G --no-progress`
   - `./vendor/bin/pint --test packages/hefesto-php`
   - `npm --prefix schemas/typespec run test:statemachine`
   - `cd core-rs && cargo fmt --all -- --check && cargo clippy --workspace --all-targets --locked -- -D warnings && cargo test --workspace --locked && cargo test -p hefesto-wasm-bindings --features statemachine --locked`
   - `cd data-py && uv run pytest -q && uv run ruff check .`
   - `node --test` de los 9 archivos de `tools/mcp-hefesto-context/test/` (nómbralos explícitos)
   - `./vendor/bin/pest --colors=never tests/Generador` (sin base de datos)
   - `bash tools/security/check-workflow-policy.sh` y `bash tools/security/check-toolchain-pins.test.sh`
   - `composer audit --locked`
   Si algo falla por la integración, arréglalo con el criterio del punto 2 y commitea aparte (`git commit --only -- <rutas>`). Si falla por entorno, dilo.
5. Si quedó `data-py/.venv`, muévelo a /home/cesar/Dev/reports/personal/cierres-aceleracion/venvs/.

Prohibido: push, PR, cambiar de rama, git stash, git reset --hard, tocar .githooks, crear o leer archivos de entorno. Mensajes de commit en español, sin atribución a IA.
Al final: `git log --oneline -6`, lista de conflictos y cómo resolviste cada uno, y resultado de cada comando.
