# Plan cms-webhook-firma-inequivoca-r3: poner la rama de la PR #272 al día con develop (conflicto solo en CHANGELOG.md)

## Datos de cliente: no

Repo `Hefesto-spa/hefesto-scaffold`, worktree `/home/cesar/ai-worktrees/hefesto-cms-webhook-firma-inequivoca`, rama
`feature/cms-webhook-firma-inequivoca-r2` (PR #272 a `develop`). **Zona sensible** (firma HMAC de un webhook). Base de
este plan: `HEAD` = `b198c81459d402596538bd03923a7ad6361f7ea4` (r2 terminado y APROBADO por Opus, `consultas.log`
2026-12-10T17:30:40 `revision claude-opus ok`). Destino del merge, fijo: `1b1f1fea74dd4a3bcee8a2d7130da7ee5b2d8230`
(`origin/develop` medido el 10-dic, «Merge pull request #270 …»). Nunca se usa `origin/develop` por nombre: se mueve.

## Diagnóstico (medido el 10-dic)

- La rama va 28 commits detrás de develop y 4 delante (`git rev-list --left-right --count origin/develop...HEAD` →
  `28 4`). GitHub no corre la CI de la PR #272 porque no es fusionable.
- `git merge-tree --write-tree --name-only 1b1f1fea HEAD` → un único conflicto: `CHANGELOG.md`, sección
  `## Sin publicar` (línea 6 del resultado; en esa salida develop es «ours», en el `git merge` real de la Tarea 1 el
  orden de los lados se invierte, por eso la resolución NO depende del orden de los marcadores). Del lado de develop entra `### El generador entrega un proyecto que arranca,
  y ahora lo comprueba` (y lo que sigue hasta el marcador); del lado de la rama, `### Firma v2 del webhook CMS
  (inequívoca)` con sus 2 viñetas. La base común no tenía nada ahí (`|||||||` vacío, el repo usa `diff3`).
- Ambas entradas son legítimas y se conservan: primero la de develop (ya publicada en develop), después la de la firma v2.
- `composer.lock` cambió entre `8b0321ca` y `1b1f1fea` (`git diff --stat` → 478 líneas) y el merge trae 14 `.php` de
  develop (`git diff --name-only 8b0321ca 1b1f1fea -- '*.php' | wc -l`; `8b0321ca` = `git merge-base b198c814 1b1f1fea`). El hook `.githooks/pre-commit` (activo:
  `core.hooksPath=.githooks`) corre gitleaks, Pint (que reformatea y re-agrega, `:35-52`) y PHPStan sobre TODOS los
  `.php` staged del merge (contra `HEAD^1`). Por eso, antes del commit del merge, el constructor actualiza `vendor/`
  al lock de develop (sin scripts, para no republicar `public/`) y comprueba que Pint no tiene nada que cambiar.
- Ningún otro archivo choca; los 17 archivos del cambio de r2 no cambian de contenido con el merge.
- La PR #273 (`feature/cms-webhook-firma-dedup-r2`) trae los mismos commits de firma v2: se integra DESPUÉS, en su propio
  plan, sobre el develop que ya traiga esta.

## Patrones de diseño (Refactoring Guru)

No aplica: es una integración de ramas sin código nuevo.

## Reglas para el constructor

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`; `W=/home/cesar/ai-worktrees/hefesto-cms-webhook-firma-inequivoca`.
  Todo con `env -C $W …` o `git -C $W …`; nada de `cd`. Verificación: `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r3 <N|final> [--rojo] '<cmd>'`.
- Antes de empezar: `git -C $W branch --show-current` = `feature/cms-webhook-firma-inequivoca-r2`,
  `git -C $W rev-parse HEAD` = `b198c81459d402596538bd03923a7ad6361f7ea4`,
  `git -C $W cat-file -e 1b1f1fea74dd4a3bcee8a2d7130da7ee5b2d8230` sale 0 (si no, `git -C $W fetch origin` y repetir),
  y `git -C $W status --porcelain --untracked-files=no` vacío. Si algo falla: `bloqueo.md` y parar.
- Prohibido: `--no-verify`, `*_OMITIR`, `core.hooksPath`, `git stash`, `git reset --hard`, rebase, force-push, push, `gh`,
  Docker en cualquier forma, leer `.env`, editar `verificacion.txt`. El único archivo que se edita a mano es
  `CHANGELOG.md`, y solo para quitar los marcadores de conflicto como dice la Tarea 1.
- Si el merge produce un conflicto en cualquier otro archivo: `git -C $W merge --abort`, `bloqueo.md` y parar.
- Si un rojo no falla como dice el plan o un verde no pasa: `bloqueo.md` con la salida exacta y parar.

## Tarea 1: merge de develop con las dos entradas del CHANGELOG

**Pasos**
1. Rojo: correr el `--rojo` (la rama aún no contiene `1b1f1fea`).
2. `git -C $W -c core.fsmonitor=false merge --no-ff --no-commit 1b1f1fea74dd4a3bcee8a2d7130da7ee5b2d8230`. Debe
   terminar con conflicto SOLO en `CHANGELOG.md`. Si después del merge `git -C $W rev-parse -q --verify MERGE_HEAD`
   falla (git rechazó el merge sin empezarlo, o la rama ya estaba al día), `bloqueo.md` con la salida y parar, sin
   `merge --abort`. Si termina sin conflicto, `MERGE_HEAD` existe y la lista de conflictos queda vacía: se aplica la
   regla siguiente (`merge --abort`, `bloqueo.md` y parar). Si `MERGE_HEAD` existe pero la lista de conflictos no es exactamente `CHANGELOG.md`,
   `git -C $W merge --abort`, `bloqueo.md` y parar. Dejar evidencia, ANTES de reconstruir el archivo:
   `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r3 1 'test "$(git diff --name-only --diff-filter=U)" = CHANGELOG.md && git rev-parse -q --verify MERGE_HEAD'` → 0.
3. Resolver `CHANGELOG.md` conservando AMBAS entradas, en este orden: la de develop y después la de la firma v2. No se
   editan marcadores: se reconstruye el archivo de forma determinista = `CHANGELOG.md` de develop (`1b1f1fea`) con el
   bloque de la firma v2 (líneas 8-12 de `b198c814:CHANGELOG.md`: encabezado, línea en blanco y 2 viñetas) más una línea
   en blanco, insertado justo antes de la línea `### Corregido: la auditoría se leía entera…` (la primera entrada común
   que sigue al conflicto). Comando exacto:
   ```
   env -C $W python3 -c "import subprocess,pathlib; g=lambda r: subprocess.check_output(['git','show',r+':CHANGELOG.md'],encoding='utf-8'); dev=g('1b1f1fea74dd4a3bcee8a2d7130da7ee5b2d8230'); v2=''.join(g('b198c81459d402596538bd03923a7ad6361f7ea4').splitlines(True)[7:12]); assert v2.startswith('### Firma v2 del webhook CMS'), v2[:40]; ancla='### Corregido: la auditoría se leía entera'; assert dev.count(ancla)==1; i=dev.index(ancla); assert dev[:i].endswith('\n\n'); pathlib.Path('CHANGELOG.md').write_text(dev[:i]+v2+'\n'+dev[i:], encoding='utf-8')"
   ```
   (Probado por el arquitecto el 10-dic sobre una copia: `diff` contra el CHANGELOG de develop da solo `39a40,45` con
   las 6 líneas del bloque v2 y su blanco; ninguna línea de develop cambia.)
   Enseguida: `git -C $W add -- CHANGELOG.md` (marca el conflicto como resuelto antes del 3b).
3b. Antes del commit (con el merge en curso):
   - `timeout 1800 env -C $W ~/bin/carga-segura cwfi3-composer -- composer install --no-interaction --no-progress --no-scripts`
     (si se vence el `timeout`: `bloqueo.md` y parar, sin `merge --abort`)
     (actualiza `vendor/` al `composer.lock` ya fusionado; `--no-scripts` evita que `filament:upgrade` toque `public/`).
     Después, `git -C $W diff --name-only` (worktree contra índice) debe imprimir vacío; si no, `bloqueo.md` y parar.
   - `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r3 1 'git diff --cached --name-only --diff-filter=ACMR HEAD -- "*.php" | xargs -r vendor/bin/pint --test'`
     → 0. Si sale ≠ 0: `bloqueo.md` con la salida y parar, sin `merge --abort`.
4. Commit del merge (el `add` ya se hizo en el paso 3) (no se puede `--only` en un merge):
   `git -C $W -c core.fsmonitor=false commit -m "Merge develop en la firma v2 del webhook CMS: CHANGELOG con las dos entradas"`.
   Si `git commit` sale ≠ 0 (hook de gitleaks, Pint o PHPStan): `bloqueo.md` con la salida completa y parar, dejando el
   merge en curso. Nada de `merge --abort`, `--no-verify` ni `PHPSTAN_HOOK_OMITIR`.
   Justo después del commit:
   `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r3 1 'l=$(git diff --name-only "$(git merge-base b198c81459d402596538bd03923a7ad6361f7ea4 1b1f1fea74dd4a3bcee8a2d7130da7ee5b2d8230)" 1b1f1fea74dd4a3bcee8a2d7130da7ee5b2d8230 -- "*.php"); test -n "$l" && git diff --quiet 1b1f1fea74dd4a3bcee8a2d7130da7ee5b2d8230 HEAD -- $l'`
   → 0 (el hook no alteró código de develop). Si sale ≠ 0: `bloqueo.md` y parar.
5. Verdes (abajo).

**Tests de aceptación**
- ROJO antes del merge: `1b1f1fea` no es ancestro de `HEAD`.
- Verde: `1b1f1fea` es ancestro de `HEAD`, `HEAD` es un merge con dos padres (`b198c814` y `1b1f1fea`).
- Verde: `CHANGELOG.md` sin marcadores de conflicto; contiene una vez `### El generador entrega un proyecto que arranca, y
  ahora lo comprueba` y una vez `### Firma v2 del webhook CMS (inequívoca)`, en ese orden, ambas dentro de
  `## Sin publicar`, y la línea anterior a `### Firma v2 …` está en blanco.
- Verde: respecto de `1b1f1fea`, cambian exactamente los 17 archivos del cambio de r2 (la lista de la Tarea final de
  r2), y `git diff 1b1f1fea HEAD` fuera de `CHANGELOG.md` es idéntico al diff de r2 `git diff 8b0321ca b198c814` fuera
  de `CHANGELOG.md` (el merge aporta sobre develop exactamente el cambio de r2; medido el 10-dic con `merge-tree`:
  develop no tocó ninguno de los 17 archivos salvo `CHANGELOG.md`).
- Verde: el `CHANGELOG.md` es exactamente el de develop más las líneas del bloque v2 (nada de develop se quita ni
  cambia; lo agregado, sin blancos, es igual a `b198c814:CHANGELOG.md:8-12`), con línea en blanco antes y después del
  bloque y un solo `## Sin publicar`.
- Verde: los vectores Python siguen pasando.

**Verificación**
```
env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r3 1 --rojo 'git merge-base --is-ancestor 1b1f1fea74dd4a3bcee8a2d7130da7ee5b2d8230 HEAD'
env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r3 1 'git merge-base --is-ancestor 1b1f1fea74dd4a3bcee8a2d7130da7ee5b2d8230 HEAD && test "$(git rev-parse HEAD^1 HEAD^2 | tr "\n" " ")" = "b198c81459d402596538bd03923a7ad6361f7ea4 1b1f1fea74dd4a3bcee8a2d7130da7ee5b2d8230 "'
env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r3 1 'python3 -c "import re,sys; t=open(\"CHANGELOG.md\",encoding=\"utf-8\").read(); assert not re.search(r\"(?m)^(<<<<<<<|=======|>>>>>>>|\|\|\|\|\|\|\|)\", t), \"marcadores\"; a=\"### El generador entrega un proyecto que arranca, y ahora lo comprueba\"; b=\"### Firma v2 del webhook CMS (inequívoca)\"; assert t.count(a)==1 and t.count(b)==1, (t.count(a), t.count(b)); s=t.index(\"## Sin publicar\"); assert s < t.index(a) < t.index(b); nxt=t.find(\"\n## \", s+1); assert nxt==-1 or t.index(b) < nxt; assert t[:t.index(b)].endswith(\"\n\n\"), \"sin linea en blanco\"; e=t.index(\"\n### \", t.index(b)+1); assert t[:e+1].endswith(\"\n\n\"), \"sin blanco tras v2\"; assert t.count(\"## Sin publicar\")==1; print(\"ok\")"'
env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r3 1 'd="$(diff <(git show 1b1f1fea74dd4a3bcee8a2d7130da7ee5b2d8230:CHANGELOG.md) CHANGELOG.md || true)"; test -z "$(printf "%s\n" "$d" | grep "^<")" && diff <(printf "%s\n" "$d" | sed -n "s/^> //p" | sed "/^$/d") <(git show b198c81459d402596538bd03923a7ad6361f7ea4:CHANGELOG.md | sed -n "8,12p" | sed "/^$/d")'
env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r3 1 'diff <(git diff --name-only 1b1f1fea74dd4a3bcee8a2d7130da7ee5b2d8230 HEAD -- . ":(exclude).superpowers" | sort) <(printf "%s\n" .env.example CHANGELOG.md app/Services/HeadlessApi/CloudflareGitRebuilder.php app/Services/HeadlessApi/CmsWebhookSignature.php config/headless.php core-rs/vectores/README.md core-rs/vectores/v1/firma_cms_webhook.json core-rs/vectores/v1/generar.py core-rs/vectores/v1/test_generar.py docs/HEADLESS-API-OPENAPI.md docs/superpowers/arquitectura/nucleo-v6.md gateway-go/internal/server/server_test.go packages/hefesto-php/tests/Vectores.php presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json schemas/openapi/headless-v1.json tests/Feature/HeadlessRebuildWebhookTest.php tests/Generador/Contrato/FirmaVectoresTest.php | sort)'
env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r3 1 'diff <(git diff 1b1f1fea74dd4a3bcee8a2d7130da7ee5b2d8230 HEAD -- . ":(exclude)CHANGELOG.md" ":(exclude).superpowers") <(git diff 8b0321ca655caa2be13d2ec341715f1e7d660e09 b198c81459d402596538bd03923a7ad6361f7ea4 -- . ":(exclude)CHANGELOG.md" ":(exclude).superpowers")'
env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r3 1 'python3 -m unittest discover -s core-rs/vectores/v1 -p "test_*.py"'
```

**Commit**: el del paso 4 (commit de merge).

## Tarea final

- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r3 final 'test -z "$(git status --porcelain --untracked-files=no)" && ! test -e "$(git rev-parse --git-dir)/MERGE_HEAD"'` → 0.
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r3 final 'red-team-fuzzer --base 1b1f1fea74dd4a3bcee8a2d7130da7ee5b2d8230 .'` → 0.
- `env -C $W bash $S/verificar.sh cms-webhook-firma-inequivoca-r3 final 'universal-pattern-detector --with-semgrep --base 1b1f1fea74dd4a3bcee8a2d7130da7ee5b2d8230 .'` → 0.
- Evidencia de las flags: las dos invocaciones con `--base` ya corrieron en r2
  (`.superpowers/minimax/cms-webhook-firma-inequivoca-r2/verificacion.txt`: `red-team-fuzzer --base 8b0321ca .` y
  `universal-pattern-detector --with-semgrep --base 8b0321ca .`), y `--help` de ambos muestra `[--base BASE]`. Un 0 de
  los escáneres no prueba ausencia de vulnerabilidades (no miran `tests/`); solo se exige que no haya ALTO.
- Si un escáner sale ≠ 0: `bloqueo.md` con los hallazgos y parar; no se corrige código (es el de r2, ya revisado).
- Pest, PHPStan y Go los corre la CI de GitHub sobre el commit publicado (el arquitecto hace el push y espera la CI).

## Nota para el revisor

- El diff relevante de esta PR es `git diff 1b1f1fea74dd4a3bcee8a2d7130da7ee5b2d8230 HEAD` (= `git diff HEAD^2 HEAD`):
  los 17 archivos de r2 más la entrada del CHANGELOG. Lo que trae `b198c814..HEAD` desde `HEAD^2` es develop ya fusionado
  y queda fuera de la revisión. El arquitecto fija `base.txt` del slug en `1b1f1fea` después de sellar.

## Fuera de alcance

- Cualquier cambio de código o de tests: el contenido es el de r2, ya aprobado.
- La PR #273 (dedup): plan propio, después de fusionar esta.
- Retocar otras entradas del CHANGELOG.

## Crítica ronda 1 (Opus, 10-dic)

Aplicadas las 6: (1) la resolución ya no depende del orden de los marcadores: el archivo se reconstruye desde develop
+ el bloque v2 (probado); (2) sin colapso global de blancos; (3) verde de igualdad exacta contra develop + bloque v2;
(4) blanco después del bloque v2; (5) evidencia de `--base` citada de r2 y `--help`; (6) un solo `## Sin publicar`.

## Crítica ronda 2 (Opus, 10-dic)

Aplicadas: (1) nota para el revisor y `base.txt` en `1b1f1fea`; (2) qué hacer si el merge no arranca o no da conflicto;
(3) el conflicto solo en `CHANGELOG.md` queda registrado con `verificar.sh`; (4) ya cubierto por la verificación de los
dos padres.

## Crítica ronda 3 (Opus, 10-dic)

Aplicadas las 2: el caso «merge sin conflicto» (con `MERGE_HEAD`) va por `merge --abort`; la lectura de `git show` fija
UTF-8.

## Crítica ronda 4 (Opus, 10-dic)

Aplicada: el hook `pre-commit` del merge queda previsto (composer install sin scripts al lock de develop, Pint `--test`
antes del commit, qué hacer si el hook corta, y verde de que el código de develop no cambió).

## Crítica ronda 5 (Opus, 10-dic) y Sellado forzado (César, 10-dic)

Aplicadas las 3 objeciones de la ronda 5 con la corrección exacta que proponía el crítico: `add` de `CHANGELOG.md` al
final del paso 3; lista de `.php` de develop desde la base común (14 archivos, lista no vacía comprobada; probado por el
arquitecto con `merge-tree`: sale 0); `timeout 1800` para `carga-segura`. No queda objeción pendiente; tras la 5.ª ronda
se sella sin una 6.ª (`ARQ_CRITICA_PLAN=0`).

PLAN_LISTO
