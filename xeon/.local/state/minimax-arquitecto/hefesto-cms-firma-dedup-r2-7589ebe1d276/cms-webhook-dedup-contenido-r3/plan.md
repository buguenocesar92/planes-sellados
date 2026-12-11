# Plan cms-webhook-dedup-contenido-r3: integrar en la PR #273 el develop que ya trae la firma v2 (#272)

Entidad: **Hefesto** (`Hefesto-spa/hefesto-scaffold`). Worktree `/home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2`,
rama `feature/cms-webhook-firma-dedup-r2` (PR #273 a `develop`). HEAD de partida: `81cf327f` (r2 aprobado por Opus,
`revision-3.md` de `cms-webhook-dedup-contenido-r2`: VEREDICTO APROBADO).

Base sellada para `revisar`: `9efecb4f323f7d0e21974d9401195682e7259b66` = `origin/develop` justo después de fusionar la #272 (firma v2). Así, `revisar`
ve solo lo que la #273 agrega sobre develop: el dedup por contenido y el contrato OpenAPI.

## Datos de cliente: no

Solo fixtures de test.

## Diagnóstico (medido el 2026-12-10)

- La #273 lleva copias cherry-pick de los commits de la firma v2 (`b466e904`, `799a4a2a`, `14e71c1b`, `1db0ec2c`), y
  encima el dedup (`f30d5d2e`, `0b413729`) y el contrato (`81cf327f`). La #272 fusionó su propia versión de la firma
  v2 en develop.
- `git merge-tree --write-tree --name-only HEAD origin/feature/cms-webhook-firma-inequivoca-r2` (la cabeza de la #272)
  da tres conflictos, **todos de «agregar al lado»**: los dos lados añaden bloques en el mismo punto y ninguno borra
  ni cambia lo del otro:
  - `CHANGELOG.md`: bajo `## Sin publicar`, la #273 agrega `### Webhook CMS: deduplicación por contenido` y develop
    agrega `### Núcleo Rust: serde_json 1.0.157 …`, `### CI: el proyecto generado se prueba también en los PR`,
    `### El generador entrega un proyecto que arranca…` y otras. La sección `### Firma v2 del webhook CMS (inequívoca)`
    queda fuera del conflicto.
  - `docs/HEADLESS-API-OPENAPI.md`: la #273 agrega la sección `## Deduplicación del webhook CMS`; el lado de develop está vacío
    en ese punto.
  - `tests/Feature/HeadlessRebuildWebhookTest.php`: la #273 agrega `function webhookV2(...)` y los casos del dedup
    (200 idempotente, 409, carrera, 429, fila antigua sin hash); el lado de develop está vacío en ese punto.
- Re-medido contra lo que de verdad se fusiona (la #272 entró con merge normal, no squash, `--merge`
  `--match-head-commit 99f46c87`, merge `9efecb4f` = `origin/develop`):
  `git merge-tree --write-tree --name-only HEAD 9efecb4f323f7d0e21974d9401195682e7259b66` da exactamente los mismos tres conflictos: `CHANGELOG.md`,
  `docs/HEADLESS-API-OPENAPI.md`, `tests/Feature/HeadlessRebuildWebhookTest.php`; y `git diff --name-only 9efecb4f <árbol>`
  da los mismos 10 archivos.
- Medido con `git -c merge.conflictStyle=zdiff3 merge-tree`: la sección de ancestro (`||||||| 8b0321ca`) está
  **vacía** en los tres; en `docs/HEADLESS-API-OPENAPI.md` y en el test el lado de develop también queda vacío (lo que
  develop agregó ahí, la firma v2, es idéntico a lo que la #273 ya trae y zdiff3 lo saca del conflicto). Con el estilo
  `diff3` esas líneas comunes aparecen repetidas en los dos lados: por eso **no** se resuelve a mano.
- Resolución medida por el arquitecto con `git merge-file -p --union <HEAD> <base 8b0321ca> <develop>` por archivo:
  `CHANGELOG.md` → 450 líneas, sin `###` repetidos, orden: dedup (línea 8), `Núcleo Rust: serde_json` (13),
  `CI: el proyecto generado…` (20), `El generador entrega…` (31), `Firma v2 del webhook CMS (inequívoca)` (63), resto de
  develop; `docs/HEADLESS-API-OPENAPI.md` → idéntico al de HEAD (104 líneas, sin encabezados repetidos);
  `HeadlessRebuildWebhookTest.php` → idéntico al de HEAD (385 líneas, un solo `function webhookV2(`, sin `it(` repetidos).
- En el merge simulado, los archivos de la firma (`app/Services/HeadlessApi/CmsWebhookSignature.php`,
  `config/headless.php`, `core-rs/vectores/**`, `gateway-go/**`, `packages/hefesto-php/tests/Vectores.php`,
  `tests/Generador/Contrato/FirmaVectoresTest.php`, `docs/superpowers/arquitectura/nucleo-v6.md`, `.env.example`) quedan
  **idénticos** a la #272. El diff del merge contra la #272 toca solo estos 10 archivos: `CHANGELOG.md`,
  `CmsRebuildWebhookController.php`, `HeadlessRebuildOutbox.php`, `CloudflareGitRebuilder.php`, la migración
  `2026_12_01_000001_add_body_sha256_…`, `docs/HEADLESS-API-OPENAPI.md`, los dos `headless-v1.json`,
  `HeadlessRebuildWebhookTest.php` y `FrontendAstroReactTest.php`.
- El caso «el contrato del webhook CMS declara las respuestas que la ruta devuelve de verdad» vive en
  `tests/Generador/FrontendAstroReactTest.php:207`; la suite `Generador` está en `phpunit.xml:16-19` y el paso «Pest» de
  `ci.yml:279` corre `./vendor/bin/pest` sin filtro, así que sale en el log de «Pint + Pest». Los demás casos están en
  `tests/Feature/HeadlessRebuildWebhookTest.php` (dedup 200, 409, carrera, 429, fila sin hash).
- Pendiente de la r2 (`revision-3.md`): los tests Feature del dedup (409, 200 idempotente, carrera, fila sin hash, 429)
  nunca corrieron. Los corre el job «Pint + Pest» de `ci.yml` (MariaDB real) sobre el commit publicado; esta r3 lo
  registra.

## Patrones de diseño (Refactoring Guru)

No aplica: es integrar una rama ya aprobada sobre la base nueva, sin diseño nuevo.

## Reglas para el constructor

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`, `<wt>=/home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2`.
  Cada comando Bash empieza con `export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH";`, usa `git -C <wt>` y
  `env -C <wt>`, nunca `cd`.
- Toda verificación: `env -C <wt> bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 <N|final> [--rojo] '<cmd>'`.
- `verificacion.txt` lo escribe SOLO `verificar.sh`. Prohibido `docker`, `git stash`, resets, rebase, push, `--no-verify`,
  `*_OMITIR`, leer `.env` o tokens. Lo pesado (composer, Pest, PHPStan) va por `~/bin/carga-segura <nombre> -- <cmd>`.
- Si hace falta composer: antes, en el mismo comando,
  `export COMPOSER_AUTH="$(python3 -c 'import json,subprocess;print(json.dumps({"github-oauth":{"github.com":subprocess.check_output(["gh","auth","token","--user","buguenocesar92"],text=True).strip()}}))')"`
  (nunca impreso ni guardado).
- Los conflictos **no se resuelven a mano**: se resuelven con `git merge-file --union` sobre las etapas del índice
  (Tarea 1, paso 3), que conserva todas las líneas de los dos lados sin repetir las comunes. Si las comprobaciones del
  paso 2 fallan (otro archivo en conflicto o sección de ancestro no vacía), `bloqueo.md` con el hunk y PARAR.

## Tarea 1: merge de develop con los conflictos resueltos por unión (`git merge-file --union`)

Cada comando ya trae `S=` y se pega sin modificar.
`bloqueo.md` va siempre en `.superpowers/minimax/cms-webhook-dedup-contenido-r3/bloqueo.md` (ignorado por git; nunca se agrega a un commit).

0. Verdes (el fetch va dentro de la verificación: si falla, el verde falla):
   - `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 1 'git fetch origin develop && git cat-file -e 9efecb4f323f7d0e21974d9401195682e7259b66^{commit}'`
   - develop no avanzó desde la base sellada: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 1 'git fetch origin develop && test "$(git rev-parse origin/develop)" = 9efecb4f323f7d0e21974d9401195682e7259b66'`.
     Si sale ≠ 0: `bloqueo.md` («develop avanzó: re-plan -r4 con la nueva base») y PARAR.
1. Rojo (el commit ya existe en local por el verde del paso 0, así que la salida es 1 = «no es ancestro», no 128):
   `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 1 --rojo 'git merge-base --is-ancestor 9efecb4f323f7d0e21974d9401195682e7259b66 HEAD'`
2. Merge: `git -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 -c core.fsmonitor=false -c merge.conflictStyle=zdiff3 merge --no-ff --no-commit 9efecb4f323f7d0e21974d9401195682e7259b66`.
   **Sale con 1 por los conflictos: eso es lo esperado**, no es motivo de abortar. Comprobaciones antes de tocar nada,
   todas registradas (si alguna sale ≠ 0: `git -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 merge --abort`, `bloqueo.md` y PARAR):
   - el merge quedó en curso: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 1 'git rev-parse -q --verify MERGE_HEAD'`
   - exactamente esos tres en conflicto: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 1 'test "$(git diff --name-only --diff-filter=U | sort | tr "\n" " ")" = "CHANGELOG.md docs/HEADLESS-API-OPENAPI.md tests/Feature/HeadlessRebuildWebhookTest.php "'`
   - ancestro vacío en todos: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 1 'for f in CHANGELOG.md docs/HEADLESS-API-OPENAPI.md tests/Feature/HeadlessRebuildWebhookTest.php; do awk "/^\\|\\|\\|\\|\\|\\|\\| /{b=1;next} /^=======\$/{b=0} b{n++} END{exit n>0}" "$f" || exit 1; done'`
3. Resolución, sin editar a mano: para cada archivo en conflicto, unión de las tres etapas del índice (HEAD primero,
   develop después). Se escribe a un temporal y solo si todo salió bien se mueve al árbol, exactamente:
   `bash -c 'd=$(mktemp -d); for f in CHANGELOG.md docs/HEADLESS-API-OPENAPI.md tests/Feature/HeadlessRebuildWebhookTest.php; do git -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 show :2:$f > "$d/o" && git -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 show :1:$f > "$d/b" && git -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 show :3:$f > "$d/t" && git merge-file -p --union "$d/o" "$d/b" "$d/t" > "$d/r" && mv "$d/r" "/home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2/$f" || { rm -r "$d"; exit 1; }; done; rm -r "$d"'`
   Si sale ≠ 0: `git -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 merge --abort`, `bloqueo.md` con la salida y PARAR.
4. `git -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 add -- CHANGELOG.md docs/HEADLESS-API-OPENAPI.md tests/Feature/HeadlessRebuildWebhookTest.php && git -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 -c core.fsmonitor=false commit --no-edit -m "Merge develop (firma v2 de la #272) en el dedup del webhook CMS: CHANGELOG, docs y tests por unión"`
   Es un commit de merge: va sin `--only` (no aplica a merges) y sin saltarse hooks. Si el commit sale ≠ 0 (p. ej. lo
   rechaza el hook `pre-commit`): `git -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 merge --abort`, `bloqueo.md` con la salida del hook y PARAR.
5. Verdes, en serie, todos con salida 0:
   - Cierra el rojo con la misma cadena: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 1 'git merge-base --is-ancestor 9efecb4f323f7d0e21974d9401195682e7259b66 HEAD'`
   - Sin marcadores: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 1 '! git grep -nE "^(<<<<<<<|\|\|\|\|\|\|\||=======|>>>>>>>)( |$)" HEAD -- CHANGELOG.md docs/HEADLESS-API-OPENAPI.md tests/Feature/HeadlessRebuildWebhookTest.php'`
   - Evidencia del procedimiento (no criterio de corrección; ese lo dan los verdes de pérdidas y duplicados): cada
     archivo es la unión recalculada desde los commits:
     `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 1 'bash -c "b=\$(git merge-base HEAD^1 HEAD^2); d=\$(mktemp -d); for f in CHANGELOG.md docs/HEADLESS-API-OPENAPI.md tests/Feature/HeadlessRebuildWebhookTest.php; do git show HEAD^1:\$f > \$d/o && git show \$b:\$f > \$d/b && git show HEAD^2:\$f > \$d/t && git merge-file -p --union \$d/o \$d/b \$d/t | diff - <(git show HEAD:\$f) || { echo NO-UNION \$f; rm -r \$d; exit 1; }; done; rm -r \$d; echo UNION-OK"'`
     (con archivos temporales, no con `<(...)`: `git merge-file` lee por `stat()` y un pipe llega vacío).
   - El árbol coincide con el commit: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 1 'git diff --quiet HEAD -- CHANGELOG.md docs/HEADLESS-API-OPENAPI.md tests/Feature/HeadlessRebuildWebhookTest.php'`
   - Ninguna línea de ninguno de los dos padres se pierde en el CHANGELOG (líneas borradas por numstat; medido en la
     simulación con `git diff --no-index --numstat`: 0 y 0):
     `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 1 'test "$(git diff --numstat HEAD^1 HEAD -- CHANGELOG.md | cut -f2)" = 0 && test "$(git diff --numstat HEAD^2 HEAD -- CHANGELOG.md | cut -f2)" = 0'`
   - Develop no aportó nada a los archivos de código del dedup (medido: el merge no los cambia):
     `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 1 'git diff --quiet HEAD^1 HEAD -- app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php app/Models/HeadlessRebuildOutbox.php app/Services/HeadlessApi/CloudflareGitRebuilder.php database/migrations/2026_12_01_000001_add_body_sha256_to_headless_rebuild_outbox.php'`
   - Los dos archivos sin aporte nuevo de develop quedan iguales a los de la #273, y el CHANGELOG mide 450 líneas:
     `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 1 'git diff --quiet HEAD^1 HEAD -- docs/HEADLESS-API-OPENAPI.md tests/Feature/HeadlessRebuildWebhookTest.php && test "$(git show HEAD:CHANGELOG.md | wc -l)" = 450'`
   - Sin duplicados:
     `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 1 'test "$(git show HEAD:CHANGELOG.md | grep -cx "### Webhook CMS: deduplicación por contenido")" = 1 && test "$(git show HEAD:CHANGELOG.md | grep -cx "### Firma v2 del webhook CMS (inequívoca)")" = 1 && test -z "$(git show HEAD:CHANGELOG.md | grep "^### " | sort | uniq -d)" && test -z "$(git show HEAD:docs/HEADLESS-API-OPENAPI.md | grep "^#" | sort | uniq -d)" && test "$(git show HEAD:tests/Feature/HeadlessRebuildWebhookTest.php | grep -c "^function webhookV2(")" = 1'`
   - Sin nombres de test repetidos (Pest fallaría al cargar el archivo):
     `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 1 'bash -c "! git show HEAD:tests/Feature/HeadlessRebuildWebhookTest.php | grep -E \"^it\\(\" | sed \"s/, function.*//\" | sort | uniq -d | grep ."'`
   - La firma queda idéntica a develop:
     `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 1 'git diff --quiet 9efecb4f323f7d0e21974d9401195682e7259b66 HEAD -- app/Services/HeadlessApi/CmsWebhookSignature.php config/headless.php .env.example core-rs gateway-go packages/hefesto-php/tests/Vectores.php tests/Generador/Contrato/FirmaVectoresTest.php docs/superpowers/arquitectura/nucleo-v6.md'`
   - El diff contra develop son solo los 10 archivos del dedup:
     `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 1 'bash -c "diff <(git diff --name-only 9efecb4f323f7d0e21974d9401195682e7259b66 HEAD | sort) <(printf \"%s\n\" CHANGELOG.md app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php app/Models/HeadlessRebuildOutbox.php app/Services/HeadlessApi/CloudflareGitRebuilder.php database/migrations/2026_12_01_000001_add_body_sha256_to_headless_rebuild_outbox.php docs/HEADLESS-API-OPENAPI.md presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json schemas/openapi/headless-v1.json tests/Feature/HeadlessRebuildWebhookTest.php tests/Generador/FrontendAstroReactTest.php | sort)"'`
   - Orden del CHANGELOG bajo `## Sin publicar`: dedup primero, luego `Núcleo Rust`, y `Firma v2` después de ambos:
     `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 1 'bash -c "s=\$(awk \"/^## Sin publicar/{s=1;next} /^## /{s=0} s && /^### /\" <(git show HEAD:CHANGELOG.md)); a=\$(grep -nx \"### Webhook CMS: deduplicación por contenido\" <<<\"\$s\" | cut -d: -f1); r=\$(grep -n \"^### Núcleo Rust: serde_json 1.0.157\" <<<\"\$s\" | cut -d: -f1); v=\$(grep -nx \"### Firma v2 del webhook CMS (inequívoca)\" <<<\"\$s\" | cut -d: -f1); test \"\$a\" = 1 && test \"\$r\" -gt \"\$a\" && test \"\$v\" -gt \"\$r\""'`

## Tarea final (local)

- Sintaxis PHP de los archivos tocados:
  `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 final 'bash -c "for f in \$(git diff --name-only 9efecb4f323f7d0e21974d9401195682e7259b66 HEAD | grep \"\\.php\$\"); do php -l \$f >/dev/null || exit 1; done"'`
- Pint sobre los PHP tocados:
  `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 final '~/bin/carga-segura cfd3-pint -- vendor/bin/pint --test $(git diff --name-only 9efecb4f323f7d0e21974d9401195682e7259b66 HEAD | grep "\.php$")'`
- Tests de contrato y del generador (sin base de datos):
  `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 final '~/bin/carga-segura cfd3-contrato -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Contrato/FirmaVectoresTest.php tests/Generador/FrontendAstroReactTest.php'`
- PHPStan completo:
  `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 final 'timeout 1800 ~/bin/carga-segura cfd3-stan -- vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 final 'git diff --check 9efecb4f323f7d0e21974d9401195682e7259b66 HEAD'`
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 final 'red-team-fuzzer --base 9efecb4f323f7d0e21974d9401195682e7259b66 .'`
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 final 'universal-pattern-detector --with-semgrep --base 9efecb4f323f7d0e21974d9401195682e7259b66 .'`

Si `vendor/` falta o está desfasado: `composer install` por `carga-segura` (con `COMPOSER_AUTH` como arriba).

## Tarea CI (la hace el ARQUITECTO, no el constructor)

Tras el push, el arquitecto registra la suite de GitHub y los casos del dedup como pasados en el log de «Pint + Pest»
del run de `ci.yml` sobre el commit publicado (prefijos de 50 caracteres sin colores, como en la r2):
```
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" cms-webhook-dedup-contenido-r3 final 'sha=$(git rev-parse HEAD); r=$(gh run list -R Hefesto-spa/hefesto-scaffold --workflow ci.yml --commit "$sha" --status completed --limit 1 --json databaseId,status,conclusion -q ".[0] | \"\(.databaseId) \(.status) \(.conclusion)\""); set -- $r; id=$1; test -n "$id" || { echo SIN_RUN; exit 1; }; test "$2 $3" = "completed success" || { echo "RUN_NO_VERDE $r"; exit 1; }; log=$(gh run view "$id" --log -R Hefesto-spa/hefesto-scaffold | sed -E "s/(\x1b|\^\[)\[[0-9;]*m//g" | grep -F "Pint + Pest"); for c in "el mismo event_id con el mismo cuerpo responde 200" "el mismo event_id con otro cuerpo responde 409, no" "si otro proceso gana la carrera con otro cuerpo, t" "una fila antigua sin hash se trata como duplicado" "pasado el límite de la ruta, el webhook" "el contrato del webhook CMS declara las respuestas"; do grep -qF "✓ it $c" <<<"$log" || { echo "FALTA: $c"; exit 1; }; done; echo CASOS-OK'
```
Si alguna sale ≠ 0: `.superpowers/minimax/cms-webhook-dedup-contenido-r3/bloqueo.md` con el job y el test, y re-plan `-r4`. No se fusiona.

**Los tests Feature del webhook no corren en local**: necesitan MariaDB y el constructor no tiene Docker (el plan no lo
permite); el arquitecto tampoco los corre en local. La integración semántica del controlador (firma v2 de develop + dedup)
solo la prueba el job «Pint + Pest» de GitHub. Por eso **el push sale sin esa evidencia y la #273 no se fusiona hasta
que las dos líneas de esta sección estén registradas con salida 0** sobre el commit publicado.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus. Rondas 1-4: conflictos re-medidos contra `9efecb4f`, `zdiff3`, resolución por
`git merge-file --union` con temporales, comprobaciones de pérdidas (numstat), duplicados, orden del CHANGELOG, base
sin avanzar, hooks, CI con conclusión `success`, caso del contrato anclado a `FrontendAstroReactTest.php:207`. Ronda 5:
una sola objeción menor (`S=` no definido en cada comando), aplicada. Se sella con `ARQ_CRITICA_PLAN=0` por la regla del
brief del 10-dic.

## Fuera de alcance

- Cambiar la firma v2 (ya está en develop por la #272), los vectores, el gateway o los Cargo.lock.
- Cualquier cambio de comportamiento del dedup respecto de la r2 aprobada.
- Push, PR y merge (los hace el arquitecto).

PLAN_LISTO
