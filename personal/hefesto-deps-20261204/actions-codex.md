Reading additional input from stdin...
OpenAI Codex v0.173.0
--------
workdir: /home/cesar/ai-worktrees/hefesto-deps-actions
model: gpt-5.6-luna
provider: openai
approval: never
sandbox: read-only
reasoning effort: high
reasoning summaries: none
session id: 01a241b1-a6da-7f12-b206-9b3d12de7c60
--------
user
Revisa (solo lectura, no edites, no leas .env) el diff git diff origin/develop...HEAD de esta rama: bump de dependencias. ¿Cambian solo los paquetes/acciones/imágenes anunciados (y sus transitivas)? ¿Hay alguna versión mayor colada, un pin por SHA que no corresponde a la versión del comentario, un digest de imagen sospechoso o un cambio fuera de manifiestos/locks? Última línea exactamente REVISION: APROBADO o REVISION: CAMBIOS.
codex
Voy a revisar únicamente el diff y los archivos de dependencias/acciones/imágenes relacionados, omitiendo cualquier `.env`. También comprobaré versiones declaradas, transitivas relevantes, pins SHA y digests; no modificaré archivos.
exec
/bin/bash -lc "sed -n '1,240p' /home/cesar/ai-worktrees/hefesto-deps-actions/.agents/skills/laravel-best-practices/SKILL.md" in /home/cesar/ai-worktrees/hefesto-deps-actions
 succeeded in 0ms:
---
name: laravel-best-practices
description: "Apply this skill whenever writing, reviewing, or refactoring Laravel PHP code. This includes creating or modifying controllers, models, migrations, form requests, policies, jobs, scheduled commands, service classes, and Eloquent queries. Triggers for N+1 and query performance issues, caching strategies, authorization and security patterns, validation, error handling, queue and job configuration, route definitions, and architectural decisions. Also use for Laravel code reviews and refactoring existing Laravel code to follow best practices. Covers any task involving Laravel backend PHP code patterns."
license: MIT
metadata:
  author: laravel
---

# Laravel Best Practices

Best practices for Laravel, organized as an index of rule files. Each rule file teaches what to do and why. For exact API syntax, verify with `search-docs`.

## Consistency First

Before applying any rule, check what the application already does. Laravel offers multiple valid approaches, and the best choice is the one the codebase already uses, even if another pattern would be theoretically better. Inconsistency is worse than a suboptimal pattern.

Check sibling files, related controllers, models, or tests for established patterns. If one exists, follow it. Don't introduce a second way. These rules are defaults for when no pattern exists yet, not overrides.

## How to Apply

1. Check the changed files, nearby code, project configuration, and relevant tests for established patterns. Deviate only for a correctness or security defect, and call the deviation out.
2. Map every affected concern to the rule index below. Read each mapped rule file before editing. Skip unrelated rule files.
3. Make the smallest coherent change. Keep the application's architecture and naming instead of introducing a second pattern for the same job.
4. Verify version-sensitive Laravel APIs for the installed version with `search-docs`, or inspect the installed framework when it is unavailable.
5. Run the narrowest relevant tests first, then the project's formatting and static-analysis checks when the change warrants them.
6. Re-read the diff against every mapped rule before finishing.

## Rule Index

Cross-cutting changes often need more than one rule file.

| Concern | Read |
| --- | --- |
| Query count, eager loading, indexes, large datasets | [`rules/db-performance.md`](rules/db-performance.md) |
| Subqueries, aggregates, complex ordering and query plans | [`rules/advanced-queries.md`](rules/advanced-queries.md) |
| Models, relationships, scopes, casts | [`rules/eloquent.md`](rules/eloquent.md) |
| Authentication, authorization, input safety, secrets, uploads | [`rules/security.md`](rules/security.md) |
| Form Requests and validation rules | [`rules/validation.md`](rules/validation.md) |
| Controllers, route binding, resources, middleware | [`rules/routing.md`](rules/routing.md) |
| Schema changes, columns, foreign keys, indexes | [`rules/migrations.md`](rules/migrations.md) |
| Jobs, retries, uniqueness, batches, Horizon | [`rules/queue-jobs.md`](rules/queue-jobs.md) |
| Cache lifetime, invalidation, locks, memoization | [`rules/caching.md`](rules/caching.md) |
| Outbound requests, retries, timeouts, fakes | [`rules/http-client.md`](rules/http-client.md) |
| Exceptions, reporting, rendering, log context | [`rules/error-handling.md`](rules/error-handling.md) |
| Events and notifications | [`rules/events-notifications.md`](rules/events-notifications.md) |
| Mailables and mail assertions | [`rules/mail.md`](rules/mail.md) |
| Scheduled tasks and overlap protection | [`rules/scheduling.md`](rules/scheduling.md) |
| Collections, lazy iteration, bulk operations | [`rules/collections.md`](rules/collections.md) |
| Blade components, attributes, composers | [`rules/blade-views.md`](rules/blade-views.md) |
| Environment values and application configuration | [`rules/config.md`](rules/config.md) |
| Tests: coverage, factories, fakes, and assertions | the `testing-best-practices` skill |
| Naming, helpers, file boundaries, PHP style | [`rules/style.md`](rules/style.md) |
| Actions, services, dependencies, application structure | [`rules/architecture.md`](rules/architecture.md) |

## Decision Rules

- Prefer framework features and existing application abstractions over new helpers or dependencies.
- Avoid speculative abstractions. Extract code when it creates a clear domain boundary, removes meaningful duplication, or makes behavior independently testable.
- Keep database access out of Blade views and prevent hidden N+1 queries across controllers, resources, jobs, and serialization.

exec
/bin/bash -lc "git diff --name-status origin/develop...HEAD -- . ':(exclude).env' ':(exclude).env.*' && git status --short --untracked-files=no" in /home/cesar/ai-worktrees/hefesto-deps-actions
 succeeded in 0ms:
M	.github/workflows/base-images.yml
M	.github/workflows/data-py.yml
M	.github/workflows/gateway-go.yml
M	.github/workflows/gateway-imagen.yml
M	.github/workflows/integracion-nucleo.yml
M	.github/workflows/motor-declarativo.yml
M	.github/workflows/supply-chain.yml

exec
/bin/bash -lc 'git diff --no-ext-diff --unified=80 origin/develop...HEAD -- .github/workflows/base-images.yml .github/workflows/data-py.yml .github/workflows/gateway-go.yml .github/workflows/gateway-imagen.yml .github/workflows/integracion-nucleo.yml .github/workflows/motor-declarativo.yml .github/workflows/supply-chain.yml' in /home/cesar/ai-worktrees/hefesto-deps-actions
 succeeded in 0ms:
diff --git a/.github/workflows/base-images.yml b/.github/workflows/base-images.yml
index 6608057d..c8e0bacd 100644
--- a/.github/workflows/base-images.yml
+++ b/.github/workflows/base-images.yml
@@ -5,131 +5,131 @@ name: Imágenes base
 # venga de un fork, solo ejecuta el job `construir`, que no escribe nada.
 on:
   schedule:
     - cron: '17 6 1 * *'
   workflow_dispatch:
   # Solo develop, nunca main: el job `publicar` publica cuando el evento no es
   # un PR y la rama es main, así que un push a main publicaría en cada cambio.
   # En develop solo corre `construir`, que no escribe nada.
   push:
     branches: [develop]
     paths:
       - 'docker/base/**'
       - '.github/workflows/base-images.yml'
       - 'tools/dev/base-images.sh'
   pull_request:
     branches: [main, develop]
     paths:
       - 'docker/base/**'
       - '.github/workflows/base-images.yml'
       - 'tools/dev/base-images.sh'
 
 permissions:
   contents: read
 
 concurrency:
   group: base-images-${{ github.ref }}
   cancel-in-progress: true
 
 jobs:
   construir:
     name: Construir, probar y escanear
     runs-on: ubuntu-24.04
     timeout-minutes: 45
     steps:
       - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
         with:
           persist-credentials: false
 
       # El runner hospedado trae ~14 GB libres y SDK que este job no usa. Tres imágenes cargadas más la
       # exportación que hace Trivy para escanear no caben sin esto («no space left on device», PR #105).
       - name: Liberar espacio en el runner
         run: |
           set -euo pipefail
           df -h /
           sudo rm -rf /usr/share/dotnet /usr/local/lib/android /opt/ghc /opt/hostedtoolcache/CodeQL
           df -h /
 
       - name: Construir, probar y escanear las tres imágenes
         run: tools/dev/base-images.sh all
 
   publicar:
     name: Publicar ${{ matrix.imagen }}
     needs: construir
     if: github.event_name != 'pull_request' && github.ref == 'refs/heads/main'
     runs-on: ubuntu-24.04
     timeout-minutes: 45
     permissions:
       contents: read
       packages: write
       id-token: write
     strategy:
       fail-fast: false
       matrix:
         imagen: [php-runtime, kernel-build, data-runtime]
     steps:
       - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
         with:
           persist-credentials: false
 
       - name: Preparar Buildx
         uses: docker/setup-buildx-action@f87e5991a6d7451dcb8d9637bfbc97413f497069 # v4.4.1
 
       - name: Iniciar sesión en ghcr.io
         uses: docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550 # v4.8.0
         with:
           registry: ghcr.io
           username: ${{ github.actor }}
           password: ${{ secrets.GITHUB_TOKEN }}
 
       - name: Instalar Cosign
-        uses: sigstore/cosign-installer@756fe2d284c7292c4e9b62c8a28f1e5629c59532 # v4.1.3
+        uses: sigstore/cosign-installer@881c63bd87e38389154debd8331404ce7ca8a3ab # v4.1.4
         with:
           cosign-release: v3.1.3
 
       - name: Publicar la imagen
         id: publicar
         env:
           IMAGEN: ${{ matrix.imagen }}
         run: |
           set -euo pipefail
           TAG="$(date -u +%Y.%m)"
           REVISION="$GITHUB_SHA"
           CREATED="$(date -u +%Y-%m-%dT%H:%M:%SZ)"
           export TAG REVISION CREATED
           docker buildx bake -f docker/base/docker-bake.hcl --push \
             --metadata-file "$RUNNER_TEMP/metadata.json" "$IMAGEN"
           DIGEST="$(jq -r --arg i "$IMAGEN" '.[$i]["containerimage.digest"]' "$RUNNER_TEMP/metadata.json")"
           [[ "$DIGEST" =~ ^sha256:[a-f0-9]{64}$ ]]
           {
             echo "tag=$TAG"
             echo "digest=$DIGEST"
             echo "nombre=ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/hefesto-$IMAGEN"
           } >> "$GITHUB_OUTPUT"
 
       - name: Firmar por digest con Cosign sin llaves
         env:
           REFERENCIA: ${{ steps.publicar.outputs.nombre }}@${{ steps.publicar.outputs.digest }}
         run: |
           set -euo pipefail
           cosign sign --yes "$REFERENCIA"
 
       - name: Verificar la firma recién creada
         env:
           REFERENCIA: ${{ steps.publicar.outputs.nombre }}@${{ steps.publicar.outputs.digest }}
         run: |
           set -euo pipefail
           cosign verify "$REFERENCIA" \
             --certificate-identity-regexp "^https://github.com/${{ github.repository }}/.github/workflows/base-images.yml@refs/heads/main$" \
             --certificate-oidc-issuer https://token.actions.githubusercontent.com
 
       - name: Resumen con la referencia completa
         env:
           REFERENCIA: ${{ steps.publicar.outputs.nombre }}:${{ steps.publicar.outputs.tag }}@${{ steps.publicar.outputs.digest }}
         run: |
           {
             echo "### ${{ matrix.imagen }}"
             echo
             echo '```'
             echo "$REFERENCIA"
             echo '```'
           } >> "$GITHUB_STEP_SUMMARY"
diff --git a/.github/workflows/data-py.yml b/.github/workflows/data-py.yml
index f4d48352..55d97b51 100644
--- a/.github/workflows/data-py.yml
+++ b/.github/workflows/data-py.yml
@@ -1,104 +1,104 @@
 name: Data PY
 
 on:
   workflow_dispatch:
   # Semanal: pip-audit consulta avisos que aparecen sin que cambie uv.lock.
   schedule:
     - cron: '53 5 * * 1'
   push:
     branches: [main, develop]
     paths:
       - "data-py/**"
       # Paridad con el núcleo (tests/test_paridad_nucleo.py, test_readme_faker.py):
       # en el scaffold estos archivos existen y un cambio en ellos solos rompe data-py.
       - "packages/hefesto-php/resources/comunas-cut.json"
       - "packages/hefesto-php/README.md"
       - "core-rs/vectores/v1/rut.json"
       - "schemas/modulos/**"
       - "core-rs/vectores/v1/**"
       - ".github/workflows/data-py.yml"
       - "schemas/typespec/**"
   pull_request:
     branches: [main, develop]
     paths:
       - "data-py/**"
       # Paridad con el núcleo (tests/test_paridad_nucleo.py, test_readme_faker.py):
       # en el scaffold estos archivos existen y un cambio en ellos solos rompe data-py.
       - "packages/hefesto-php/resources/comunas-cut.json"
       - "packages/hefesto-php/README.md"
       - "core-rs/vectores/v1/rut.json"
       - "schemas/modulos/**"
       - "core-rs/vectores/v1/**"
       - ".github/workflows/data-py.yml"
       - "schemas/typespec/**"
 
 permissions:
   contents: read
 
 concurrency:
   group: data-py-${{ github.ref }}
   cancel-in-progress: true
 
 jobs:
   calidad:
     name: Tests, tipos y seguridad del motor de datos
     runs-on: ubuntu-24.04
     timeout-minutes: 20
 
     defaults:
       run:
         working-directory: data-py
 
     steps:
       - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
         # El job corre código de node_modules (tsp compile): sin el token en .git/config,
         # igual que contratos-node.yml.
         with:
           persist-credentials: false
 
       # Misma versión que la imagen docker/base/data-runtime: el CI prueba con
       # el uv que corre en producción. tools/security/check-toolchain-pins.sh
       # falla si las dos se separan.
       - name: Instalar uv
-        uses: astral-sh/setup-uv@68559e99cc807c1eb7e9238fd43a15bba460eec2 # v10.3.3
+        uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
         with:
           version: "0.13.8"
           enable-cache: true
 
       # uv.lock manda: si el lock y el pyproject no coinciden, el job falla acá
       # en vez de instalar otra cosa sin avisar.
       - name: Instalar dependencias (uv.lock)
         run: uv sync --locked --extra requerimientos
 
       - name: Ruff
         run: uv run --no-sync ruff check .
 
       - name: Ruff (formato)
         run: uv run --no-sync ruff format --check .
 
       - name: Mypy
         run: uv run --no-sync mypy
 
       - name: Bandit
         run: uv run --no-sync bandit -q -r src
 
       # Los tests de TypeSpec real (test_requerimientos_tsp.py) compilan con este árbol;
       # misma versión de Node que contratos-node.yml.
       - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
         with:
           node-version: '26'
 
       - name: Dependencias de TypeSpec (npm ci)
         working-directory: .
         run: npm ci --prefix schemas/typespec --ignore-scripts --no-audit --no-fund
 
       - name: Pytest
         run: uv run --no-sync pytest -rA
         env:
           # Explícito: con CI=true los tests de TypeSpec real fallan si falta el compilador
           # en vez de saltarse, aunque el runner no lo defina.
           CI: "true"
           HEFESTO_TSP_DIR: ${{ github.workspace }}/schemas/typespec
 
       - name: Auditoría de dependencias (pip-audit)
         run: uv run --no-sync pip-audit
diff --git a/.github/workflows/gateway-go.yml b/.github/workflows/gateway-go.yml
index bba22901..9a66eff3 100644
--- a/.github/workflows/gateway-go.yml
+++ b/.github/workflows/gateway-go.yml
@@ -1,61 +1,61 @@
 name: Gateway Go
 
 on:
   workflow_dispatch:
   # Semanal: un aviso de govulncheck nace sin que cambie el código.
   schedule:
     - cron: '41 5 * * 1'
   push:
     branches: [main, develop]
     paths:
       - 'gateway-go/**'
       - '.github/workflows/gateway-go.yml'
   pull_request:
     branches: [main, develop]
     paths:
       - 'gateway-go/**'
       - '.github/workflows/gateway-go.yml'
 
 permissions:
   contents: read
 
 concurrency:
   group: gateway-go-${{ github.ref }}
   cancel-in-progress: true
 
 jobs:
   test:
     name: Go Vet + Test + Build
     runs-on: ubuntu-24.04
     timeout-minutes: 10
     defaults:
       run:
         working-directory: gateway-go
 
     steps:
       - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
 
       - name: Setup Go
-        uses: actions/setup-go@b7ad1dad31e06c5925ef5d2fc7ad053ef454303e # v7.0.0
+        uses: actions/setup-go@d8cbb8045d7f43706b9177cceb36c1f91a6644d5 # v7.1.0
         with:
           go-version-file: gateway-go/go.mod
           cache-dependency-path: gateway-go/go.sum
 
       - name: Verificar formato (gofmt)
         run: test -z "$(gofmt -l .)"
 
       - name: Ejecutar go vet
         run: go vet ./...
 
       - name: Ejecutar pruebas con detector de carreras
         run: go test -race ./...
 
       - name: Compilar binario hefesto-gw
         run: go build ./cmd/hefesto-gw
 
       # Vulnerabilidades conocidas en las dependencias Y en la biblioteca
       # estándar de la versión de Go de go.mod, solo las que el código alcanza.
       # `go run paquete@versión` baja el código fuente de esa versión exacta del
       # proxy de módulos (verificado contra sum.golang.org); no hay instalador.
       - name: Vulnerabilidades (govulncheck)
         run: go run golang.org/x/vuln/cmd/govulncheck@v1.9.0 ./...
diff --git a/.github/workflows/gateway-imagen.yml b/.github/workflows/gateway-imagen.yml
index f8c3652f..2b1906a3 100644
--- a/.github/workflows/gateway-imagen.yml
+++ b/.github/workflows/gateway-imagen.yml
@@ -1,130 +1,130 @@
 name: Imagen del gateway
 
 # Construye, prueba y escanea la imagen de hefesto-gw (gateway-go/Dockerfile) y,
 # solo en develop o main (push o a mano), la publica en ghcr.io etiquetada con el
 # SHA del commit y firmada con Cosign. El despliegue la toma POR DIGEST: el
 # job `publicar` lo deja en su salida `digest` y en el resumen del run.
 # Un PR, aunque venga de un fork, solo corre `construir`, que no escribe nada.
 on:
   workflow_dispatch:
   push:
     branches: [main, develop]
     paths:
       - 'gateway-go/**'
       - '.github/workflows/gateway-imagen.yml'
       - 'tools/dev/gateway-imagen.sh'
   pull_request:
     branches: [main, develop]
     paths:
       - 'gateway-go/**'
       - '.github/workflows/gateway-imagen.yml'
       - 'tools/dev/gateway-imagen.sh'
 
 permissions:
   contents: read
 
 concurrency:
   group: gateway-imagen-${{ github.ref }}
   # Un PR nuevo cancela el anterior; una publicación nunca se corta a medias
   # (quedaría una imagen sin firma).
   cancel-in-progress: ${{ github.event_name == 'pull_request' }}
 
 jobs:
   construir:
     name: Construir, probar y escanear
     runs-on: ubuntu-24.04
     timeout-minutes: 30
     steps:
       - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
         with:
           persist-credentials: false
 
       - name: Construir, probar (usuario, sin shell, /healthz), reproducir y escanear
         run: bash tools/dev/gateway-imagen.sh all
 
   publicar:
     name: Publicar por SHA
     needs: construir
     if: github.event_name != 'pull_request' && (github.ref == 'refs/heads/develop' || github.ref == 'refs/heads/main')
     runs-on: ubuntu-24.04
     timeout-minutes: 30
     permissions:
       contents: read
       packages: write
       id-token: write
     outputs:
       digest: ${{ steps.publicar.outputs.digest }}
       referencia: ${{ steps.publicar.outputs.referencia }}
     steps:
       - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
         with:
           persist-credentials: false
 
       - name: Preparar Buildx
         uses: docker/setup-buildx-action@f87e5991a6d7451dcb8d9637bfbc97413f497069 # v4.4.1
 
       - name: Iniciar sesión en ghcr.io
         uses: docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550 # v4.8.0
         with:
           registry: ghcr.io
           username: ${{ github.actor }}
           password: ${{ secrets.GITHUB_TOKEN }}
 
       - name: Instalar Cosign
-        uses: sigstore/cosign-installer@756fe2d284c7292c4e9b62c8a28f1e5629c59532 # v4.1.3
+        uses: sigstore/cosign-installer@881c63bd87e38389154debd8331404ce7ca8a3ab # v4.1.4
         with:
           cosign-release: v3.1.3
 
       # Misma receta que tools/dev/gateway-imagen.sh (plataforma y
       # SOURCE_DATE_EPOCH del commit), con --push en vez de --load.
       - name: Publicar la imagen
         id: publicar
         run: |
           set -euo pipefail
           NOMBRE="ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/hefesto-gw"
           SOURCE_DATE_EPOCH="$(git log -1 --format=%ct)"
           export SOURCE_DATE_EPOCH
           docker buildx build --push --platform linux/amd64 \
             --build-arg SOURCE_DATE_EPOCH \
             --label "org.opencontainers.image.source=${GITHUB_SERVER_URL}/${GITHUB_REPOSITORY}" \
             --label "org.opencontainers.image.revision=${GITHUB_SHA}" \
             --tag "${NOMBRE}:${GITHUB_SHA}" \
             --metadata-file "$RUNNER_TEMP/metadata.json" \
             gateway-go
           DIGEST="$(jq -r '."containerimage.digest"' "$RUNNER_TEMP/metadata.json")"
           [[ "$DIGEST" =~ ^sha256:[a-f0-9]{64}$ ]]
           {
             echo "nombre=$NOMBRE"
             echo "digest=$DIGEST"
             echo "referencia=${NOMBRE}:${GITHUB_SHA}@${DIGEST}"
           } >> "$GITHUB_OUTPUT"
 
       - name: Firmar por digest con Cosign sin llaves
         env:
           REFERENCIA: ${{ steps.publicar.outputs.nombre }}@${{ steps.publicar.outputs.digest }}
         run: |
           set -euo pipefail
           cosign sign --yes "$REFERENCIA"
 
       - name: Verificar la firma recién creada
         env:
           REFERENCIA: ${{ steps.publicar.outputs.nombre }}@${{ steps.publicar.outputs.digest }}
         run: |
           set -euo pipefail
           cosign verify "$REFERENCIA" \
             --certificate-identity "${GITHUB_SERVER_URL}/${GITHUB_REPOSITORY}/.github/workflows/gateway-imagen.yml@${GITHUB_REF}" \
             --certificate-oidc-issuer https://token.actions.githubusercontent.com
 
       - name: Resumen con el digest para HEFESTO_GW_IMAGEN
         env:
           REFERENCIA: ${{ steps.publicar.outputs.referencia }}
         run: |
           {
             echo "### hefesto-gw"
             echo
             echo "HEFESTO_GW_IMAGEN (por digest):"
             echo
             echo '```'
             echo "$REFERENCIA"
             echo '```'
           } >> "$GITHUB_STEP_SUMMARY"
diff --git a/.github/workflows/integracion-nucleo.yml b/.github/workflows/integracion-nucleo.yml
index d5d71242..f73fdbdf 100644
--- a/.github/workflows/integracion-nucleo.yml
+++ b/.github/workflows/integracion-nucleo.yml
@@ -28,138 +28,138 @@ on:
       - 'data-py/**'
       - 'presets/**'
       - 'generador/**'
       - 'bin/**'
       - 'tools/dev/integracion-nucleo.sh'
       - 'tools/dev/integracion-nucleo/**'
       - '.github/workflows/integracion-nucleo.yml'
 
 permissions:
   contents: read
 
 concurrency:
   group: integracion-nucleo-${{ github.ref }}
   cancel-in-progress: true
 
 # Sólo lectura: ningún paso escribe en el repo con el GITHUB_TOKEN.
 
 jobs:
   integracion:
     name: Proyecto generado con los tres flags, de punta a punta
     runs-on: ubuntu-24.04
     timeout-minutes: 45
 
     steps:
       - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
         with:
           persist-credentials: false
 
       # Mismas versiones que generador.yml (el generador es PHP) y que los workflows
       # de cada pieza; tools/security/check-toolchain-pins.sh vigila las que se repiten.
       - name: Setup PHP
         uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0
         with:
           php-version: '8.5'
           extensions: pdo_mysql, pdo_pgsql, redis, gd, intl, zip, pcntl, bcmath, opcache
           coverage: none
           tools: composer:v2
           github-token: ''
 
       - name: Cache de dependencias Composer
         uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
         with:
           path: vendor
           key: composer-${{ runner.os }}-${{ hashFiles('composer.lock') }}
           restore-keys: composer-${{ runner.os }}-
 
       # Las PR ejecutan código controlado por la rama: nunca reciben el token de Composer.
       - name: Instalar dependencias (push/manual confiable)
         if: github.event_name != 'pull_request'
         env:
           COMPOSER_GH_TOKEN: ${{ secrets.COMPOSER_GH_TOKEN }}
         run: |
           if [ -n "$COMPOSER_GH_TOKEN" ]; then
               # shellcheck disable=SC2155
               export COMPOSER_AUTH="$(jq -cn --arg t "$COMPOSER_GH_TOKEN" '{"github-oauth":{"github.com":$t}}')"
           else
               echo "::notice::Sin COMPOSER_GH_TOKEN: se usarán paquetes públicos."
           fi
           composer config policy.advisories.block false
           composer install --no-interaction --prefer-dist --no-progress
           # La caché de `vendor` se guarda al terminar el job: si el token quedó dentro (p. ej. en el remoto
           # de un paquete instalado desde source), el paso falla y la caché no se guarda. -q no imprime la
           # coincidencia en el log; -F no interpreta el token como regex.
           if [ -n "$COMPOSER_GH_TOKEN" ] && grep -rqF -- "$COMPOSER_GH_TOKEN" vendor; then
               echo "::error::El token de Composer quedó dentro de vendor: no se guarda la caché."
               exit 1
           fi
 
       - name: Instalar dependencias (PR sin secretos)
         if: github.event_name == 'pull_request'
         run: |
           composer config policy.advisories.block false
           composer install --no-interaction --prefer-dist --no-progress
 
       - name: Setup Node
         uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
         with:
           node-version: '26'
 
       - name: Setup Go
-        uses: actions/setup-go@b7ad1dad31e06c5925ef5d2fc7ad053ef454303e # v7.0.0
+        uses: actions/setup-go@d8cbb8045d7f43706b9177cceb36c1f91a6644d5 # v7.1.0
         with:
           go-version-file: gateway-go/go.mod
           cache-dependency-path: gateway-go/go.sum
 
       # Misma versión que la imagen docker/base/data-runtime y que data-py.yml.
       - name: Instalar uv
-        uses: astral-sh/setup-uv@68559e99cc807c1eb7e9238fd43a15bba460eec2 # v10.3.3
+        uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
         with:
           version: "0.13.8"
           enable-cache: true
 
       # La versión del compilador la fija core-rs/rust-toolchain.toml. Sin rustup se
       # instala con tools/ci/instalar-rustup.sh: versión fija y sha256 fijado en el repo.
       - name: Toolchain de Rust y destino wasm32
         working-directory: core-rs
         run: |
           set -euo pipefail
           if ! command -v rustup >/dev/null 2>&1; then
             # Runner sin rustup (VM del Xeon): instalador fijado y verificado por sha256 en el repo.
             bash "$GITHUB_WORKSPACE/tools/ci/instalar-rustup.sh"
             export PATH="$HOME/.cargo/bin:$PATH"
           fi
           rustup toolchain install --profile minimal --component clippy,rustfmt --no-self-update
           rustup target add wasm32-unknown-unknown
           cargo --version
 
       - name: Caché del registro de cargo
         uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
         with:
           path: |
             ~/.cargo/registry/index
             ~/.cargo/registry/cache
             ~/.cargo/git/db
           key: cargo-registro-${{ runner.os }}-${{ hashFiles('core-rs/Cargo.lock') }}
           restore-keys: cargo-registro-${{ runner.os }}-
 
       # Clave EXACTA, sin restore-keys: un binario de otra versión haría fallar `cargo install`.
       - name: Caché de wasm-bindgen-cli
         id: wasm-bindgen
         uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
         with:
           path: |
             ~/.cargo/bin/wasm-bindgen
             ~/.cargo/bin/wasm-bindgen-test-runner
             ~/.cargo/bin/wasm2es6js
           key: wasm-bindgen-cli-0.2.130-${{ runner.os }}-${{ hashFiles('core-rs/rust-toolchain.toml') }}
 
       # La versión de la CLI tiene que coincidir con la del crate wasm-bindgen (=0.2.130).
       # working-directory: core-rs, para que cargo use el toolchain de rust-toolchain.toml.
       - name: wasm-bindgen-cli 0.2.130
         if: steps.wasm-bindgen.outputs.cache-hit != 'true'
         working-directory: core-rs
         run: cargo install --locked --version 0.2.130 wasm-bindgen-cli
 
       # El guion agrega ~/.cargo/bin al final del PATH y mata lo que levanta.
       - name: Prueba de punta a punta del núcleo
         run: bash tools/dev/integracion-nucleo.sh
diff --git a/.github/workflows/motor-declarativo.yml b/.github/workflows/motor-declarativo.yml
index cd1e4bb9..45865b02 100644
--- a/.github/workflows/motor-declarativo.yml
+++ b/.github/workflows/motor-declarativo.yml
@@ -68,102 +68,102 @@ jobs:
           node-version: '26'
 
       - name: Instalar dependencias (package-lock.json)
         if: steps.paquete.outputs.presente == 'true'
         working-directory: packages/${{ matrix.paquete }}
         run: npm ci
 
       - name: Tests
         if: steps.paquete.outputs.presente == 'true'
         working-directory: packages/${{ matrix.paquete }}
         run: npm test
 
       - name: Tipos
         if: steps.paquete.outputs.presente == 'true'
         working-directory: packages/${{ matrix.paquete }}
         run: npx tsc --noEmit
 
       - name: Auditoría de dependencias
         if: steps.paquete.outputs.presente == 'true'
         working-directory: packages/${{ matrix.paquete }}
         run: npm audit --audit-level=high
 
   paridad:
     name: Paridad Rust/Wasm, Python y PHP
     runs-on: ubuntu-24.04
     timeout-minutes: 40
 
     steps:
       - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
 
       # Necesita los tres runtimes del núcleo (core-rs/, data-py/, packages/hefesto-php/),
       # que no viajan al proyecto generado: se omite en vez de fallar.
       - name: ¿Hay núcleo políglota en este checkout?
         id: nucleo
         run: |
           if [ -f tools/motor-declarativo/paridad.mjs ] && [ -f core-rs/npm/validator-wasm/package.json ] \
             && [ -f data-py/pyproject.toml ] && [ -f packages/hefesto-php/composer.json ]; then
             echo "presente=true" >> "$GITHUB_OUTPUT"
           else
             echo "presente=false" >> "$GITHUB_OUTPUT"
             echo "::notice::Falta parte del núcleo políglota en este checkout: se omite la paridad."
           fi
 
       - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
         if: steps.nucleo.outputs.presente == 'true'
         with:
           node-version: '26'
 
       # La versión del compilador la fija core-rs/rust-toolchain.toml. Sin rustup se
       # instala con tools/ci/instalar-rustup.sh: versión fija y sha256 fijado en el repo.
       - name: Toolchain de Rust y destino wasm32
         if: steps.nucleo.outputs.presente == 'true'
         working-directory: core-rs
         run: |
           set -euo pipefail
           if ! command -v rustup >/dev/null 2>&1; then
             # Runner sin rustup (VM del Xeon): instalador fijado y verificado por sha256 en el repo.
             bash "$GITHUB_WORKSPACE/tools/ci/instalar-rustup.sh"
             export PATH="$HOME/.cargo/bin:$PATH"
             echo "$HOME/.cargo/bin" >> "$GITHUB_PATH"
           fi
           rustup toolchain install --profile minimal --no-self-update
           rustup target add wasm32-unknown-unknown
           cargo --version
 
       # La versión de la CLI tiene que coincidir con la del crate wasm-bindgen (=0.2.130).
       - name: wasm-bindgen-cli 0.2.130
         if: steps.nucleo.outputs.presente == 'true'
         working-directory: core-rs
         run: cargo install --locked --version 0.2.130 wasm-bindgen-cli
 
       # Desde core-rs/ para que cargo use el toolchain que fija core-rs/rust-toolchain.toml.
       - name: Build del validador Wasm
         if: steps.nucleo.outputs.presente == 'true'
         working-directory: core-rs
         run: bash "$GITHUB_WORKSPACE/core-rs/npm/validator-wasm/scripts/build.sh"
 
       # Misma versión que data-py.yml e integracion-nucleo.yml.
       - name: Instalar uv
         if: steps.nucleo.outputs.presente == 'true'
-        uses: astral-sh/setup-uv@68559e99cc807c1eb7e9238fd43a15bba460eec2 # v10.3.3
+        uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
         with:
           version: "0.13.8"
           enable-cache: true
 
       - name: Setup PHP
         if: steps.nucleo.outputs.presente == 'true'
         uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0
         with:
           php-version: '8.4'
           extensions: mbstring
           coverage: none
           tools: composer:v2
 
       - name: Dependencias de hefesto/php (composer.lock)
         if: steps.nucleo.outputs.presente == 'true'
         working-directory: packages/hefesto-php
         run: composer install --no-interaction --no-progress --prefer-dist
 
       - name: Paridad (paridad.test.mjs)
         if: steps.nucleo.outputs.presente == 'true'
         run: node --test tools/motor-declarativo/test/paridad.test.mjs
diff --git a/.github/workflows/supply-chain.yml b/.github/workflows/supply-chain.yml
index dd5294dd..ab97c19a 100644
--- a/.github/workflows/supply-chain.yml
+++ b/.github/workflows/supply-chain.yml
@@ -1,132 +1,132 @@
 name: Supply chain
 
 on:
   pull_request:
     branches: [main, develop]
   push:
     branches: [main]
   workflow_dispatch:
 
 permissions:
   contents: read
 
 concurrency:
   group: supply-chain-${{ github.ref }}
   cancel-in-progress: true
 
 jobs:
   policy:
     name: Política de workflows
     runs-on: ubuntu-24.04
     timeout-minutes: 10
     permissions:
       contents: read
     steps:
       - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
       - name: Verificar política de seguridad
         run: tools/security/check-workflow-policy.sh
 
       # Rust, Go, Python, uv y wasm-bindgen se fijan en varios archivos; si dos
       # que deben coincidir se separan, el job falla acá.
       - name: Verificar versiones fijadas del núcleo
         run: tools/security/check-toolchain-pins.sh
 
   sbom:
     name: SBOM CycloneDX
     runs-on: ubuntu-24.04
     timeout-minutes: 20
     permissions:
       contents: read
     steps:
       - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
         with:
           fetch-depth: 0
 
       - name: Crear artefacto reproducible
         run: tools/security/build-supply-chain-artifacts.sh "$RUNNER_TEMP/supply-chain"
 
       - name: Generar SBOM CycloneDX
-        uses: anchore/sbom-action@66cbf4bc1f1c0d2edc94016e65bc221b6bb0ad6c # v0.24.3
+        uses: anchore/sbom-action@dfcb83b97731532d72be422cbc51ee64adb6fd56 # v0.24.4
         with:
           path: .
           format: cyclonedx-json
           output-file: ${{ runner.temp }}/supply-chain/sbom.cdx.json
           upload-artifact: false
           upload-release-assets: false
 
       - name: Publicar artefactos de supply-chain
         uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
         with:
           name: supply-chain-${{ github.sha }}
           path: ${{ runner.temp }}/supply-chain/*
           retention-days: 30
 
   provenance:
     name: Provenance y attestation SBOM
     needs: sbom
     if: github.event_name == 'push' && github.ref == 'refs/heads/main' && github.event.repository.visibility == 'public'
     runs-on: ubuntu-24.04
     timeout-minutes: 15
     permissions:
       contents: read
       id-token: write
       actions: read
       attestations: write
     steps:
       - name: Descargar artefactos
         uses: actions/download-artifact@9000827ccba6bdab643e8b6fd33ac0654aef8333 # v8.0.2
         with:
           name: supply-chain-${{ github.sha }}
           path: ${{ runner.temp }}/supply-chain
 
       - name: Generar attestation SLSA y SBOM
         uses: actions/attest@1e69f48acb82d1966a394da916b4c1698aa569d6 # v4.2.2
         with:
           subject-path: ${{ runner.temp }}/supply-chain/*.tar.gz
           sbom-path: ${{ runner.temp }}/supply-chain/sbom.cdx.json
 
   cosign:
     name: Firma Cosign keyless
     needs: sbom
     if: github.event_name == 'push' && github.ref == 'refs/heads/main'
     runs-on: ubuntu-24.04
     timeout-minutes: 15
     permissions:
       contents: read
       id-token: write
       actions: read
     steps:
       - name: Descargar artefactos
         uses: actions/download-artifact@9000827ccba6bdab643e8b6fd33ac0654aef8333 # v8.0.2
         with:
           name: supply-chain-${{ github.sha }}
           path: ${{ runner.temp }}/supply-chain
 
       - name: Instalar Cosign
-        uses: sigstore/cosign-installer@756fe2d284c7292c4e9b62c8a28f1e5629c59532 # v4.1.3
+        uses: sigstore/cosign-installer@881c63bd87e38389154debd8331404ce7ca8a3ab # v4.1.4
         with:
           cosign-release: v3.1.3
 
       - name: Firmar artefacto con OIDC efímero
         env:
           ARTIFACT: ${{ runner.temp }}/supply-chain/${{ github.repository_owner }}-${{ github.event.repository.name }}-${{ github.sha }}.tar.gz
         run: |
           set -euo pipefail
           cosign sign-blob --yes --bundle "$ARTIFACT.sigstore.json" "$ARTIFACT"
 
       - name: Verificar firma recién creada
         env:
           ARTIFACT: ${{ runner.temp }}/supply-chain/${{ github.repository_owner }}-${{ github.event.repository.name }}-${{ github.sha }}.tar.gz
         run: |
           set -euo pipefail
           cosign verify-blob "$ARTIFACT" \
             --bundle "$ARTIFACT.sigstore.json" \
             --certificate-identity-regexp "^https://github.com/${{ github.repository }}/.github/workflows/supply-chain.yml@refs/heads/main$" \
             --certificate-oidc-issuer https://token.actions.githubusercontent.com
 
       - name: Publicar bundle Cosign
         uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
         with:
           name: cosign-bundle-${{ github.sha }}
           path: ${{ runner.temp }}/supply-chain/*.sigstore.json
           retention-days: 30

codex
El diff contiene 7 workflows modificados y ningún manifiesto o lock. Los cambios visibles son cuatro acciones fijadas por SHA (con comentarios de versión) y sus referencias repetidas; ahora voy a validar que no haya cambios ocultos en líneas no obvias y contrastar cada SHA nuevo con su tag upstream.
exec
/bin/bash -lc "git diff --stat origin/develop...HEAD -- . ':(exclude).env' ':(exclude).env.*'; git diff --numstat origin/develop...HEAD -- . ':(exclude).env' ':(exclude).env.*'; git log --oneline --decorate --no-merges origin/develop..HEAD; rg -n --glob '.github/workflows/*.yml' --glob '.github/workflows/*.yaml' 'uses:|image:|@sha256:' .github/workflows; rg -n 'check-workflow-policy|check-toolchain-pins|sbom-action|cosign-installer|setup-uv|setup-go' tools .github . 2>/dev/null" in /home/cesar/ai-worktrees/hefesto-deps-actions
 succeeded in 7ms:
 .github/workflows/base-images.yml        | 2 +-
 .github/workflows/data-py.yml            | 2 +-
 .github/workflows/gateway-go.yml         | 2 +-
 .github/workflows/gateway-imagen.yml     | 2 +-
 .github/workflows/integracion-nucleo.yml | 4 ++--
 .github/workflows/motor-declarativo.yml  | 2 +-
 .github/workflows/supply-chain.yml       | 4 ++--
 7 files changed, 9 insertions(+), 9 deletions(-)
1	1	.github/workflows/base-images.yml
1	1	.github/workflows/data-py.yml
1	1	.github/workflows/gateway-go.yml
1	1	.github/workflows/gateway-imagen.yml
2	2	.github/workflows/integracion-nucleo.yml
1	1	.github/workflows/motor-declarativo.yml
2	2	.github/workflows/supply-chain.yml
0a8cd1bb (HEAD -> chore/deps-actions-20261204, origin/chore/deps-actions-20261204) chore(deps): sube sbom-action, cosign-installer, setup-uv y setup-go
.github/workflows/base-images.yml:39:      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
.github/workflows/base-images.yml:70:      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
.github/workflows/base-images.yml:75:        uses: docker/setup-buildx-action@f87e5991a6d7451dcb8d9637bfbc97413f497069 # v4.4.1
.github/workflows/base-images.yml:78:        uses: docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550 # v4.8.0
.github/workflows/base-images.yml:85:        uses: sigstore/cosign-installer@881c63bd87e38389154debd8331404ce7ca8a3ab # v4.1.4
.github/workflows/core-rs.yml:50:      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
.github/workflows/core-rs.yml:140:        uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0
.github/workflows/core-rs.yml:159:      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
.github/workflows/core-wasm.yml:34:      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
.github/workflows/core-wasm.yml:60:      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
.github/workflows/gateway-imagen.yml:38:      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
.github/workflows/gateway-imagen.yml:59:      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
.github/workflows/gateway-imagen.yml:64:        uses: docker/setup-buildx-action@f87e5991a6d7451dcb8d9637bfbc97413f497069 # v4.4.1
.github/workflows/gateway-imagen.yml:67:        uses: docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550 # v4.8.0
.github/workflows/gateway-imagen.yml:74:        uses: sigstore/cosign-installer@881c63bd87e38389154debd8331404ce7ca8a3ab # v4.1.4
.github/workflows/motor-declarativo.yml:52:      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
.github/workflows/motor-declarativo.yml:65:      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
.github/workflows/motor-declarativo.yml:96:      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
.github/workflows/motor-declarativo.yml:111:      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
.github/workflows/motor-declarativo.yml:148:        uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
.github/workflows/motor-declarativo.yml:155:        uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0
.github/workflows/integracion-nucleo.yml:52:      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
.github/workflows/integracion-nucleo.yml:59:        uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0
.github/workflows/integracion-nucleo.yml:68:        uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
.github/workflows/integracion-nucleo.yml:103:        uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
.github/workflows/integracion-nucleo.yml:108:        uses: actions/setup-go@d8cbb8045d7f43706b9177cceb36c1f91a6644d5 # v7.1.0
.github/workflows/integracion-nucleo.yml:115:        uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
.github/workflows/integracion-nucleo.yml:136:        uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
.github/workflows/integracion-nucleo.yml:148:        uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
.github/workflows/supply-chain.yml:25:      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
.github/workflows/supply-chain.yml:41:      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
.github/workflows/supply-chain.yml:49:        uses: anchore/sbom-action@dfcb83b97731532d72be422cbc51ee64adb6fd56 # v0.24.4
.github/workflows/supply-chain.yml:58:        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
.github/workflows/supply-chain.yml:77:        uses: actions/download-artifact@9000827ccba6bdab643e8b6fd33ac0654aef8333 # v8.0.2
.github/workflows/supply-chain.yml:83:        uses: actions/attest@1e69f48acb82d1966a394da916b4c1698aa569d6 # v4.2.2
.github/workflows/supply-chain.yml:100:        uses: actions/download-artifact@9000827ccba6bdab643e8b6fd33ac0654aef8333 # v8.0.2
.github/workflows/supply-chain.yml:106:        uses: sigstore/cosign-installer@881c63bd87e38389154debd8331404ce7ca8a3ab # v4.1.4
.github/workflows/supply-chain.yml:128:        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
.github/workflows/generador.yml:56:        image: mariadb:11
.github/workflows/generador.yml:68:        image: postgres:17-alpine
.github/workflows/generador.yml:79:        image: redis:7-alpine
.github/workflows/generador.yml:102:      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
.github/workflows/generador.yml:105:        uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0
.github/workflows/generador.yml:114:        uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
.github/workflows/generador.yml:158:        uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
.github/workflows/gateway-go.yml:36:      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
.github/workflows/gateway-go.yml:39:        uses: actions/setup-go@d8cbb8045d7f43706b9177cceb36c1f91a6644d5 # v7.1.0
.github/workflows/data-py.yml:53:      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
.github/workflows/data-py.yml:63:        uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
.github/workflows/data-py.yml:87:      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
.github/workflows/preview.yml:24:      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
.github/workflows/preview.yml:35:        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
.github/workflows/contratos-node.yml:43:      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
.github/workflows/contratos-node.yml:48:      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
.github/workflows/esquemas-ui.yml:32:      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
.github/workflows/esquemas-ui.yml:34:      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
.github/workflows/ci.yml:7:  # Las apps llaman a este archivo con `uses: …/ci.yml@<sha>` y pasan
.github/workflows/ci.yml:38:      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
.github/workflows/ci.yml:43:        uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0
.github/workflows/ci.yml:52:        uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
.github/workflows/ci.yml:120:        image: mariadb:11
.github/workflows/ci.yml:132:        image: postgres:17-alpine
.github/workflows/ci.yml:143:        image: redis:7-alpine
.github/workflows/ci.yml:166:      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
.github/workflows/ci.yml:171:        uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0
.github/workflows/ci.yml:188:        uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
.github/workflows/ci.yml:193:        uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
.github/workflows/ci.yml:287:      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
.github/workflows/ci.yml:323:        image: mariadb:11
.github/workflows/ci.yml:335:        image: redis:7-alpine
.github/workflows/ci.yml:357:      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
.github/workflows/ci.yml:362:        uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0
.github/workflows/ci.yml:371:        uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
.github/workflows/ci.yml:425:        uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
.github/workflows/ci.yml:460:        uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
.github/workflows/ci.yml:514:      - uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
.github/workflows/ci.yml:536:      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
.github/workflows/base-images.yml:85:        uses: sigstore/cosign-installer@881c63bd87e38389154debd8331404ce7ca8a3ab # v4.1.4
.github/workflows/motor-declarativo.yml:148:        uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
.github/workflows/gateway-imagen.yml:74:        uses: sigstore/cosign-installer@881c63bd87e38389154debd8331404ce7ca8a3ab # v4.1.4
.github/workflows/integracion-nucleo.yml:57:      # de cada pieza; tools/security/check-toolchain-pins.sh vigila las que se repiten.
.github/workflows/integracion-nucleo.yml:108:        uses: actions/setup-go@d8cbb8045d7f43706b9177cceb36c1f91a6644d5 # v7.1.0
.github/workflows/integracion-nucleo.yml:115:        uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
.github/workflows/data-py.yml:60:      # el uv que corre en producción. tools/security/check-toolchain-pins.sh
.github/workflows/data-py.yml:63:        uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
.github/workflows/supply-chain.yml:27:        run: tools/security/check-workflow-policy.sh
.github/workflows/supply-chain.yml:32:        run: tools/security/check-toolchain-pins.sh
.github/workflows/supply-chain.yml:49:        uses: anchore/sbom-action@dfcb83b97731532d72be422cbc51ee64adb6fd56 # v0.24.4
.github/workflows/supply-chain.yml:106:        uses: sigstore/cosign-installer@881c63bd87e38389154debd8331404ce7ca8a3ab # v4.1.4
.github/workflows/gateway-go.yml:39:        uses: actions/setup-go@d8cbb8045d7f43706b9177cceb36c1f91a6644d5 # v7.1.0
.github/workflows/preview.yml:29:        run: tools/security/check-workflow-policy.sh
tools/security/check-toolchain-pins.test.sh:2:# Prueba de tools/security/check-toolchain-pins.sh: el chequeo sólo compara
tools/security/check-toolchain-pins.test.sh:8:script="$repo/tools/security/check-toolchain-pins.sh"
tools/security/check-toolchain-pins.test.sh:266:[[ -x "$script" ]] || { printf 'FALLO: check-toolchain-pins.sh no es ejecutable en el repo\n' >&2; exit 1; }
tools/security/check-toolchain-pins.test.sh:272:salida="$(cd "$tmp/repo" && tools/security/check-toolchain-pins.sh 2>&1)" || estado=$?
./tests/Generador/CiHospedadoSinXeonTest.php:38:        [base_path('.github/actionlint.yaml'), base_path('tools/security/check-toolchain-pins.test.sh')],
./tests/Generador/CiDelNucleoTest.php:180:    $uv = array_values(array_filter($pasos, fn (array $p): bool => str_starts_with((string) ($p['uses'] ?? ''), 'astral-sh/setup-uv@')));
./tests/Generador/CiDelNucleoTest.php:228:        ->toContain('actions/setup-go@')
./tests/Generador/CiDelNucleoTest.php:229:        ->toContain('astral-sh/setup-uv@');
./tests/Generador/CiDelNucleoTest.php:234:        ->and((string) $porUso('actions/setup-go@')[0]['with']['go-version-file'])->toBe('gateway-go/go.mod')
./tests/Generador/CiDelNucleoTest.php:235:        ->and((string) $porUso('astral-sh/setup-uv@')[0]['with']['version'])->toBe('0.13.8');
./tests/Generador/CheckToolchainPinsTest.php:10:    $proceso = new Process(['bash', base_path('tools/security/check-toolchain-pins.test.sh')], base_path());
./tests/Generador/CheckToolchainPinsTest.php:18:    $proceso = new Process(['bash', base_path('tools/security/check-toolchain-pins.sh'), '--scaffold', base_path()], base_path());
./tests/Generador/CheckToolchainPinsTest.php:33:    $destino = sys_get_temp_dir().'/check-toolchain-pins-'.bin2hex(random_bytes(4));
./tests/Generador/CheckToolchainPinsTest.php:79:        $proceso = new Process(['bash', $destino.'/tools/security/check-toolchain-pins.sh', $destino], $destino);
./docs/CI-CD-SUPPLY-CHAIN.md:13:  `tools/security/check-workflow-policy.sh` audita tanto `.github/workflows`
./docs/CI-CD-SUPPLY-CHAIN.md:66:tools/security/check-workflow-policy.sh
./docs/IMAGENES-BASE.md:116:`gateway-go/go.mod`, `data-py/pyproject.toml`, `setup-uv` y el `--version` de `cargo install`.
./docs/IMAGENES-BASE.md:119:`tools/security/check-toolchain-pins.sh` (corre en el job `policy` de `supply-chain.yml`, en cada PR) falla si
./docs/IMAGENES-BASE.md:121:si algún workflow hospedado vuelve a `ubuntu-latest`. Su prueba es `tools/security/check-toolchain-pins.test.sh`.
./tools/security/check-toolchain-pins.test.sh:2:# Prueba de tools/security/check-toolchain-pins.sh: el chequeo sólo compara
./tools/security/check-toolchain-pins.test.sh:8:script="$repo/tools/security/check-toolchain-pins.sh"
./tools/security/check-toolchain-pins.test.sh:266:[[ -x "$script" ]] || { printf 'FALLO: check-toolchain-pins.sh no es ejecutable en el repo\n' >&2; exit 1; }
./tools/security/check-toolchain-pins.test.sh:272:salida="$(cd "$tmp/repo" && tools/security/check-toolchain-pins.sh 2>&1)" || estado=$?

web search: 
web search: site:github.com/sigstore/cosign-installer 881c63bd87e38389154debd8331404ce7ca8a3ab v4.1.4 ...
web search: 
web search: https://github.com/sigstore/cosign-installer/commit/881c63bd87e38389154debd8331404ce7ca8a3ab
web search: 
web search: https://github.com/sigstore/cosign-installer/releases/tag/v4.1.4
exec
/bin/bash -lc "if [ -f .ai/rules/index.md ]; then sed -n '1,240p' .ai/rules/index.md; fi; if [ -d .ai/rules ]; then rg -nin 'workflow|action|dependenc|sha|digest|docker|image|lock|manifest|security' .ai/rules; fi; sed -n '1,260p' tools/security/check-workflow-policy.sh; sed -n '1,220p' tools/security/check-toolchain-pins.sh" in /home/cesar/ai-worktrees/hefesto-deps-actions
 succeeded in 0ms:
# Project Rules Index

Before planning or editing, find the row whose globs match the file's path and read that rule file.

| Applies to | Rule file |
| --- | --- |
| app/Support/Csp/**, app/Http/Middleware/CabecerasDeEndurecimiento.php, app/Http/Middleware/NoncePorPeticion.php, config/csp.php | .ai/rules/cabeceras-y-csp.md |
| composer.json | .ai/rules/composer.md |
| config/**, .env.example, app/Services/**, app/Console/Commands/** | .ai/rules/configuracion.md |
| package.json, vite.config.js, resources/js/**, app/Providers/Filament/** | .ai/rules/frontend-y-assets.md |
| app/Http/Middleware/**, app/Providers/AppServiceProvider.php, app/Providers/Filament/** | .ai/rules/middleware-del-panel.md |
| config/octane.php, app/Providers/**, app/Services/**, app/Jobs/** | .ai/rules/octane.md |
| app/Policies/**, app/Models/** | .ai/rules/policies.md |
| bootstrap/app.php, config/proxies.php, app/Providers/AppServiceProvider.php, routes/** | .ai/rules/proxies-y-limites-por-ip.md |
| .ai/rules/**, boost.json, CLAUDE.md, AGENTS.md | .ai/rules/reglas-y-boost.md |
| routes/sitio.php, app/Http/Controllers/Sitio/**, app/Support/Sitio/**, resources/views/sitio/**, resources/views/components/sitio/**, resources/css/sitio.css, tools/paletas-de-entidad.php | .ai/rules/sitio-publico.md |
| tests/**, e2e/** | .ai/rules/tests.md |
| app/Filament/Widgets/** | .ai/rules/widgets-del-panel.md |
.ai/rules/middleware-del-panel.md:46:escrito en el docblock de la clase. No la reintroduzcas. Candado: `VidaDeSesionTest`.
.ai/rules/cabeceras-y-csp.md:15:| `Spatie\Csp\AddCspHeaders` | Escribe `Content-Security-Policy` desde los presets | grupos `web` y `sitio` (`bootstrap/app.php`), panel (`AdminPanelProvider`) y ruta `/verificar-mfa` |
.ai/rules/cabeceras-y-csp.md:26:**No se vuelve al middleware artesanal.** `SecurityHeaders.php` (170 líneas) era una de
.ai/rules/cabeceras-y-csp.md:31:escribe `'Content-Security-Policy'` a mano. El panel no pasa por el grupo `web`: lo que se
.ai/rules/cabeceras-y-csp.md:41:`View::share('cspNonce')`. `@vite` y Livewire no necesitan nada: toman el nonce de
.ai/rules/cabeceras-y-csp.md:76:| `worker-src 'self' blob:` | FilePond decodifica la imagen en un Web Worker nacido de un `blob:` | recuadro **gris** para siempre |
.ai/rules/cabeceras-y-csp.md:87:`networkState 3`) e inyectar un listener de `securitypolicyviolation` en el **mundo
.ai/rules/octane.md:44:`docker-compose.prod.yml` (versionado), no solo en el `.env`. Candado:
.ai/rules/composer.md:6:# Dependencias: el caret en 0.x no cruza el minor
.ai/rules/tests.md:9:## `Livewire::test()` deshabilita TODO el middleware
.ai/rules/frontend-y-assets.md:32:## Tras `npm run build`, Octane sigue sirviendo el manifest viejo
.ai/rules/frontend-y-assets.md:34:Laravel memoiza el manifest de Vite en una estática que sobrevive entre peticiones: la
.ai/rules/frontend-y-assets.md:35:página pide un asset con el hash anterior y da 404. `docker compose restart app` (o
.ai/rules/frontend-y-assets.md:53:`Filament\Resources\Pages\Page::getDefaultActionUrl()` le asigna URL a la acción cuando
#!/usr/bin/env bash

set -euo pipefail

root="${1:-$(git rev-parse --show-toplevel)}"
workflow_dir="$root/.github/workflows"

if [[ ! -d "$workflow_dir" ]]; then
    printf 'No existe %s\n' "$workflow_dir" >&2
    exit 1
fi

failures=0
# Los workflows que el scaffold genera viven dentro de presets/*/archivos/.github
# y tienen la misma superficie que los workflows raíz. La política debe cubrir
# ambos árboles para que un proyecto nuevo no nazca con acciones mutables.
while IFS= read -r workflow; do
    if ! grep -Eq '^permissions:' "$workflow"; then
        printf 'FALLO: %s no declara permisos por defecto.\n' "${workflow#"$root/"}" >&2
        failures=$((failures + 1))
    fi

    if grep -Eq 'permissions:[[:space:]]*(read-all|write-all)|[[:space:]]+(read-all|write-all)[[:space:]]*$' "$workflow"; then
        printf 'FALLO: %s usa permisos globales read-all/write-all.\n' "${workflow#"$root/"}" >&2
        failures=$((failures + 1))
    fi

    while IFS= read -r action; do
        ref="${action##*@}"
        if [[ ! "$ref" =~ ^[0-9a-f]{40}$ ]]; then
            printf 'FALLO: %s contiene una action sin SHA inmutable: %s\n' "${workflow#"$root/"}" "$action" >&2
            failures=$((failures + 1))
        fi
    done < <(grep -Eho 'uses:[[:space:]]*[A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+@[A-Za-z0-9._/-]+' "$workflow" | sed -E 's/^[[:space:]]*uses:[[:space:]]*//')

    if grep -Eq '^on:.*pull_request_target|^[[:space:]]+pull_request_target:' "$workflow"; then
        printf 'FALLO: %s usa pull_request_target; requiere revisión manual.\n' "${workflow#"$root/"}" >&2
        failures=$((failures + 1))
    fi

    if grep -Eq 'curl[^\n|]*\|[[:space:]]*(ba)?sh|wget[^\n|]*\|[[:space:]]*(ba)?sh' "$workflow"; then
        printf 'FALLO: %s ejecuta un instalador remoto sin verificación.\n' "${workflow#"$root/"}" >&2
        failures=$((failures + 1))
    fi
done < <(
    find "$workflow_dir" "$root/presets" \
        \( -name .git -o -name node_modules \) -prune -o \
        -type f \( -name '*.yml' -o -name '*.yaml' \) \
        -path '*/.github/workflows/*' -print 2>/dev/null | sort
)

if (( failures > 0 )); then
    printf '%d incumplimiento(s) de política de workflows.\n' "$failures" >&2
    exit 1
fi

printf 'Política de workflows OK: permisos explícitos, actions fijadas y sin instaladores remotos inseguros.\n'
#!/usr/bin/env bash
# Las versiones del núcleo V6 se fijan en varios sitios (rust-toolchain.toml,
# go.mod, pyproject, workflows, imágenes base). Este script falla si dos sitios
# que deben coincidir se separan, y sólo compara componentes que están presentes.
set -euo pipefail

scaffold=0
if [[ "${1:-}" == '--scaffold' ]]; then
    scaffold=1
    shift
fi

root="${1:-$(git rev-parse --show-toplevel)}"
fallos=0
comparaciones=0
un_solo_lado=0
omitidas=0

# primera coincidencia del grupo 1 de una expresión regular extendida en un archivo
valor() {
    local archivo="$1" patron="$2" encontrado=''
    [[ -f "$root/$archivo" ]] || {
        printf '%s' ''
        return 0
    }
    encontrado="$(sed -nE "s#${patron}#\1#p" "$root/$archivo" | head -n 1)"
    printf '%s' "$encontrado"
}

presente() {
    local componente="$1"
    if [[ "$componente" == .github/workflows/* ]]; then
        [[ -f "$root/$componente" ]]
    else
        [[ -d "$root/$componente" ]]
    fi
}

igual() {
    local nombre="$1" a="$2" origen_a="$3" b="$4" origen_b="$5"
    if [[ -z "$a" || -z "$b" ]]; then
        printf 'FALLO: %s: no se pudo leer la versión (%s=«%s», %s=«%s»).\n' "$nombre" "$origen_a" "$a" "$origen_b" "$b" >&2
        fallos=$((fallos + 1))
    elif [[ "$a" != "$b" ]]; then
        printf 'FALLO: %s: %s fija %s pero %s fija %s.\n' "$nombre" "$origen_a" "$a" "$origen_b" "$b" >&2
        fallos=$((fallos + 1))
    fi
}

no_fija_version() {
    local nombre="$1" origen="$2"
    printf 'FALLO: %s: %s no fija versión (componente presente).\n' "$nombre" "$origen" >&2
    fallos=$((fallos + 1))
}

comparar() {
    local nombre="$1" izquierda="$2" origen_izquierda="$3" componente_izquierdo="$4"
    local derecha="$5" origen_derecha="$6" componente_derecho="$7"
    local izquierda_presente=0 derecha_presente=0

    presente "$componente_izquierdo" && izquierda_presente=1
    presente "$componente_derecho" && derecha_presente=1

    if (( izquierda_presente && derecha_presente )); then
        comparaciones=$((comparaciones + 1))
        igual "$nombre" "$izquierda" "$origen_izquierda" "$derecha" "$origen_derecha"
    elif (( izquierda_presente )); then
        un_solo_lado=$((un_solo_lado + 1))
        [[ -n "$izquierda" ]] || no_fija_version "$nombre" "$origen_izquierda"
    elif (( derecha_presente )); then
        un_solo_lado=$((un_solo_lado + 1))
        [[ -n "$derecha" ]] || no_fija_version "$nombre" "$origen_derecha"
    else
        omitidas=$((omitidas + 1))
    fi
}

componentes=(
    .github/workflows/core-wasm.yml
    .github/workflows/data-py.yml
    .github/workflows/integracion-nucleo.yml
    core-rs
    data-py
    docker/base/data-runtime
    docker/base/kernel-build
    gateway-go
)

marcas_scaffold=(
    generador/Operaciones/Exclusiones.php
    presets/esquema.json
    tests/Generador/ElGeneradorNoViajaNiContaminaTest.php
)
if (( ! scaffold )); then
    for marca in "${marcas_scaffold[@]}"; do
        if [[ -f "$root/$marca" ]]; then
            scaffold=1
            break
        fi
    done
fi

if (( scaffold )); then
    for componente in "${componentes[@]}"; do
        presente "$componente" || {
            printf 'FALLO: componente ausente en el scaffold: %s.\n' "$componente" >&2
            fallos=$((fallos + 1))
        }
    done
    if (( fallos > 0 )); then
        exit 1
    fi
fi

rust_toolchain="$(valor core-rs/rust-toolchain.toml '^channel = "([0-9.]+)"$')"
rust_imagen="$(valor docker/base/kernel-build/Dockerfile '^FROM rust:([0-9.]+)-bookworm@.*$')"
comparar rust "$rust_toolchain" core-rs/rust-toolchain.toml core-rs "$rust_imagen" docker/base/kernel-build/Dockerfile docker/base/kernel-build

go_mod="$(valor gateway-go/go.mod '^go ([0-9.]+)$')"
go_imagen="$(valor docker/base/kernel-build/Dockerfile '^COPY --from=golang:([0-9.]+)-bookworm@.*$')"
go_gateway="$(valor gateway-go/Dockerfile '^FROM golang:([0-9.]+)@.* AS builder$')"
comparar go "$go_mod" gateway-go/go.mod gateway-go "$go_imagen" docker/base/kernel-build/Dockerfile docker/base/kernel-build
comparar go "$go_mod" gateway-go/go.mod gateway-go "$go_gateway" gateway-go/Dockerfile gateway-go

py_proyecto="$(valor data-py/pyproject.toml '^requires-python = ">=([0-9]+\.[0-9]+),<.*"$')"
py_imagen="$(valor docker/base/data-runtime/Dockerfile '^FROM python:([0-9]+\.[0-9]+)-slim-bookworm@.*$')"
comparar python "$py_proyecto" data-py/pyproject.toml data-py "$py_imagen" docker/base/data-runtime/Dockerfile docker/base/data-runtime

uv_workflow="$(valor .github/workflows/data-py.yml '^ +version: "([0-9.]+)"$')"
uv_imagen="$(valor docker/base/data-runtime/Dockerfile '^COPY --from=ghcr\.io/astral-sh/uv:([0-9.]+)@.*$')"
comparar uv "$uv_workflow" .github/workflows/data-py.yml .github/workflows/data-py.yml "$uv_imagen" docker/base/data-runtime/Dockerfile docker/base/data-runtime

wb_crate="$(valor core-rs/crates/hefesto-wasm-bindings/Cargo.toml '^wasm-bindgen = "=([0-9.]+)"$')"
wb_workflow="$(valor .github/workflows/core-wasm.yml '^ +run: cargo install --locked --version ([0-9.]+) wasm-bindgen-cli$')"
wb_build="$(valor core-rs/npm/core-wasm/scripts/build.sh '^WASM_BINDGEN_VERSION="([0-9.]+)"$')"
comparar wasm-bindgen "$wb_crate" Cargo.toml core-rs "$wb_workflow" core-wasm.yml .github/workflows/core-wasm.yml
comparar wasm-bindgen "$wb_crate" Cargo.toml core-rs "$wb_build" build.sh core-rs

# La prueba de punta a punta repite las versiones de data-py.yml y core-wasm.yml:
# si una se mueve, el CI de la integración se separa del de la pieza.
uv_integracion="$(valor .github/workflows/integracion-nucleo.yml '^ +version: "([0-9.]+)"$')"
comparar uv "$uv_workflow" .github/workflows/data-py.yml .github/workflows/data-py.yml "$uv_integracion" .github/workflows/integracion-nucleo.yml .github/workflows/integracion-nucleo.yml

wb_integracion="$(valor .github/workflows/integracion-nucleo.yml '^ +run: cargo install --locked --version ([0-9.]+) wasm-bindgen-cli$')"
comparar wasm-bindgen "$wb_crate" Cargo.toml core-rs "$wb_integracion" integracion-nucleo.yml .github/workflows/integracion-nucleo.yml

if [[ -d "$root/.github/workflows" ]]; then
    while IFS= read -r workflow; do
        if grep -Eq 'runs-on:.*ubuntu-latest' "$workflow"; then
            printf 'FALLO: %s usa ubuntu-latest; fija una versión (ubuntu-24.04).\n' "${workflow#"$root/"}" >&2
            fallos=$((fallos + 1))
        fi
    done < <(find "$root/.github/workflows" -maxdepth 1 -type f \( -name '*.yml' -o -name '*.yaml' \) | sort)
fi

if (( fallos > 0 )); then
    printf '%d incumplimiento(s) de versiones fijadas.\n' "$fallos" >&2
    exit 1
fi

printf 'Versiones fijadas coherentes: Rust, Go, Python, uv, wasm-bindgen y runner (%d comparaciones, %d de un solo lado, %d omitidas).\n' "$comparaciones" "$un_solo_lado" "$omitidas"

ausentes=()
for componente in "${componentes[@]}"; do
    presente "$componente" || ausentes+=("$componente")
done
if (( ${#ausentes[@]} > 0 )); then
    mapfile -t ausentes_ordenados < <(printf '%s\n' "${ausentes[@]}" | LC_ALL=C sort)
    linea='Componentes ausentes:'
    for componente in "${ausentes_ordenados[@]}"; do
        linea+=" ${componente},"
    done
    printf '%s\n' "${linea%,}"
fi

exec
/bin/bash -lc "git diff --check origin/develop...HEAD -- . ':(exclude).env' ':(exclude).env.*'" in /home/cesar/ai-worktrees/hefesto-deps-actions
exec
/bin/bash -lc 'bash tools/security/check-toolchain-pins.sh' in /home/cesar/ai-worktrees/hefesto-deps-actions
exec
/bin/bash -lc 'bash tools/security/check-workflow-policy.sh' in /home/cesar/ai-worktrees/hefesto-deps-actions
 succeeded in 37ms:
 succeeded in 157ms:
Versiones fijadas coherentes: Rust, Go, Python, uv, wasm-bindgen y runner (9 comparaciones, 0 de un solo lado, 0 omitidas).

 succeeded in 269ms:
Política de workflows OK: permisos explícitos, actions fijadas y sin instaladores remotos inseguros.

codex
Las comprobaciones locales de política de workflows, coherencia de toolchains y formato del diff pasan. La validación upstream confirma que los cuatro SHA nuevos apuntan exactamente a las versiones comentadas; revisaré ahora el alcance completo del commit (incluidos nombres de `.env`, sin abrirlos) y las referencias de imágenes/digests.
exec
/bin/bash -lc "git diff --name-status origin/develop...HEAD; git diff --unified=0 origin/develop...HEAD -- .github/workflows | rg '"'^'"\\+["'^+].*(uses:|image:|sha256:|FROM |COPY --from=|version:|cosign-release:)'"' || true; git diff --unified=0 origin/develop...HEAD -- .github/workflows | rg '"'^[-+][''^-+]'"' | sed -n '1,120p'" in /home/cesar/ai-worktrees/hefesto-deps-actions
 succeeded in 0ms:
M	.github/workflows/base-images.yml
M	.github/workflows/data-py.yml
M	.github/workflows/gateway-go.yml
M	.github/workflows/gateway-imagen.yml
M	.github/workflows/integracion-nucleo.yml
M	.github/workflows/motor-declarativo.yml
M	.github/workflows/supply-chain.yml
+        uses: sigstore/cosign-installer@881c63bd87e38389154debd8331404ce7ca8a3ab # v4.1.4
+        uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
+        uses: actions/setup-go@d8cbb8045d7f43706b9177cceb36c1f91a6644d5 # v7.1.0
+        uses: sigstore/cosign-installer@881c63bd87e38389154debd8331404ce7ca8a3ab # v4.1.4
+        uses: actions/setup-go@d8cbb8045d7f43706b9177cceb36c1f91a6644d5 # v7.1.0
+        uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
+        uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
+        uses: anchore/sbom-action@dfcb83b97731532d72be422cbc51ee64adb6fd56 # v0.24.4
+        uses: sigstore/cosign-installer@881c63bd87e38389154debd8331404ce7ca8a3ab # v4.1.4
-        uses: sigstore/cosign-installer@756fe2d284c7292c4e9b62c8a28f1e5629c59532 # v4.1.3
+        uses: sigstore/cosign-installer@881c63bd87e38389154debd8331404ce7ca8a3ab # v4.1.4
-        uses: astral-sh/setup-uv@68559e99cc807c1eb7e9238fd43a15bba460eec2 # v10.3.3
+        uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
-        uses: actions/setup-go@b7ad1dad31e06c5925ef5d2fc7ad053ef454303e # v7.0.0
+        uses: actions/setup-go@d8cbb8045d7f43706b9177cceb36c1f91a6644d5 # v7.1.0
-        uses: sigstore/cosign-installer@756fe2d284c7292c4e9b62c8a28f1e5629c59532 # v4.1.3
+        uses: sigstore/cosign-installer@881c63bd87e38389154debd8331404ce7ca8a3ab # v4.1.4
-        uses: actions/setup-go@b7ad1dad31e06c5925ef5d2fc7ad053ef454303e # v7.0.0
+        uses: actions/setup-go@d8cbb8045d7f43706b9177cceb36c1f91a6644d5 # v7.1.0
-        uses: astral-sh/setup-uv@68559e99cc807c1eb7e9238fd43a15bba460eec2 # v10.3.3
+        uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
-        uses: astral-sh/setup-uv@68559e99cc807c1eb7e9238fd43a15bba460eec2 # v10.3.3
+        uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
-        uses: anchore/sbom-action@66cbf4bc1f1c0d2edc94016e65bc221b6bb0ad6c # v0.24.3
+        uses: anchore/sbom-action@dfcb83b97731532d72be422cbc51ee64adb6fd56 # v0.24.4
-        uses: sigstore/cosign-installer@756fe2d284c7292c4e9b62c8a28f1e5629c59532 # v4.1.3
+        uses: sigstore/cosign-installer@881c63bd87e38389154debd8331404ce7ca8a3ab # v4.1.4

exec
/bin/bash -lc "nl -ba .github/workflows/base-images.yml | sed -n '80,90p'; nl -ba .github/workflows/data-py.yml | sed -n '58,67p'; nl -ba .github/workflows/gateway-go.yml | sed -n '35,43p'; nl -ba .github/workflows/supply-chain.yml | sed -n '45,53p'; nl -ba .github/workflows/integracion-nucleo.yml | sed -n '103,119p'; git diff --shortstat origin/develop...HEAD -- . ':(exclude).env' ':(exclude).env.*'" in /home/cesar/ai-worktrees/hefesto-deps-actions
 succeeded in 0ms:
    80	          registry: ghcr.io
    81	          username: ${{ github.actor }}
    82	          password: ${{ secrets.GITHUB_TOKEN }}
    83	
    84	      - name: Instalar Cosign
    85	        uses: sigstore/cosign-installer@881c63bd87e38389154debd8331404ce7ca8a3ab # v4.1.4
    86	        with:
    87	          cosign-release: v3.1.3
    88	
    89	      - name: Publicar la imagen
    90	        id: publicar
    58	
    59	      # Misma versión que la imagen docker/base/data-runtime: el CI prueba con
    60	      # el uv que corre en producción. tools/security/check-toolchain-pins.sh
    61	      # falla si las dos se separan.
    62	      - name: Instalar uv
    63	        uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
    64	        with:
    65	          version: "0.13.8"
    66	          enable-cache: true
    67	
    35	    steps:
    36	      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
    37	
    38	      - name: Setup Go
    39	        uses: actions/setup-go@d8cbb8045d7f43706b9177cceb36c1f91a6644d5 # v7.1.0
    40	        with:
    41	          go-version-file: gateway-go/go.mod
    42	          cache-dependency-path: gateway-go/go.sum
    43	
    45	      - name: Crear artefacto reproducible
    46	        run: tools/security/build-supply-chain-artifacts.sh "$RUNNER_TEMP/supply-chain"
    47	
    48	      - name: Generar SBOM CycloneDX
    49	        uses: anchore/sbom-action@dfcb83b97731532d72be422cbc51ee64adb6fd56 # v0.24.4
    50	        with:
    51	          path: .
    52	          format: cyclonedx-json
    53	          output-file: ${{ runner.temp }}/supply-chain/sbom.cdx.json
   103	        uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
   104	        with:
   105	          node-version: '26'
   106	
   107	      - name: Setup Go
   108	        uses: actions/setup-go@d8cbb8045d7f43706b9177cceb36c1f91a6644d5 # v7.1.0
   109	        with:
   110	          go-version-file: gateway-go/go.mod
   111	          cache-dependency-path: gateway-go/go.sum
   112	
   113	      # Misma versión que la imagen docker/base/data-runtime y que data-py.yml.
   114	      - name: Instalar uv
   115	        uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
   116	        with:
   117	          version: "0.13.8"
   118	          enable-cache: true
   119	
 7 files changed, 9 insertions(+), 9 deletions(-)

codex
Revisión aprobada:

- Solo cambian 7 workflows: 9 líneas reemplazadas; no hay manifests, locks, código, Dockerfiles ni `.env`.
- Solo se actualizan las cuatro acciones anunciadas: `cosign-installer`, `setup-uv`, `setup-go` y `sbom-action`, con referencias repetidas coherentes ([ejemplo]( /home/cesar/ai-worktrees/hefesto-deps-actions/.github/workflows/supply-chain.yml:49)).
- Los cuatro SHA corresponden a sus tags upstream: [cosign v4.1.4](https://github.com/sigstore/cosign-installer/releases/tag/v4.1.4), [setup-uv v10.4.0](https://github.com/astral-sh/setup-uv/releases/tag/v10.4.0), [setup-go v7.1.0](https://github.com/actions/setup-go/releases/tag/v7.1.0) y [sbom-action v0.24.4](https://github.com/anchore/sbom-action/releases/tag/v0.24.4).
- No hay una versión mayor directa colada ni cambios de imágenes/digests. `sbom-action` incorpora actualizaciones transitivas upstream, dentro de lo anunciado.
- Las comprobaciones locales de política, toolchains y formato pasan.

REVISION: APROBADO
tokens used
70.558
Revisión aprobada:

- Solo cambian 7 workflows: 9 líneas reemplazadas; no hay manifests, locks, código, Dockerfiles ni `.env`.
- Solo se actualizan las cuatro acciones anunciadas: `cosign-installer`, `setup-uv`, `setup-go` y `sbom-action`, con referencias repetidas coherentes ([ejemplo]( /home/cesar/ai-worktrees/hefesto-deps-actions/.github/workflows/supply-chain.yml:49)).
- Los cuatro SHA corresponden a sus tags upstream: [cosign v4.1.4](https://github.com/sigstore/cosign-installer/releases/tag/v4.1.4), [setup-uv v10.4.0](https://github.com/astral-sh/setup-uv/releases/tag/v10.4.0), [setup-go v7.1.0](https://github.com/actions/setup-go/releases/tag/v7.1.0) y [sbom-action v0.24.4](https://github.com/anchore/sbom-action/releases/tag/v0.24.4).
- No hay una versión mayor directa colada ni cambios de imágenes/digests. `sbom-action` incorpora actualizaciones transitivas upstream, dentro de lo anunciado.
- Las comprobaciones locales de política, toolchains y formato pasan.

REVISION: APROBADO
