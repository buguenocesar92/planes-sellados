# Plan: cobro-flow-r4 (hefesto-bundle): la fixture se ancla con el token de lectura de la org, no con deploy key

Entidad: **Hefesto** (org `Hefesto-spa`). Zona sensible: **CI con secreto** (job «Fixture hefesto-registro igual al
origen» del PR #11). Rama `feature/cobro-flow-contrato`, worktree
`/home/cesar/ai-worktrees/hefesto-bundle-cobro-flow-contrato`. Se sella con base `d5e5ced` (origin/develop): la
revisión cubre todo el PR #11, es decir r3 ya construido más r4.

## Antecedente: r3 construido, evidencia final rehecha aquí

- cobro-flow-r3 (plan sellado `.superpowers/minimax/cobro-flow-r3/plan.md`) está construido por Codex en `a64d5fe`,
  `7c6cb34` y `4634508`, con su evidencia por tarea en `.superpowers/minimax/cobro-flow-r3/verificacion.txt`.
- Su verificación final 1 quedó con un bloque abierto (carga-segura sin cupo y el shell del orquestador la cortó;
  ver `cobro-flow-r3/bloqueo.md`), así que `verificar.sh` ya no anexa en r3. r4 rehace la verificación final completa
  desde cero, sobre el árbol con r3 y r4.
- El revisor evalúa `d5e5ced..HEAD` contra el plan r3 (Tareas 1 a 5) **más** este plan.

## Crítica del plan: Codex (agy sin sesión, 4-dic); ARQ_CRITICA_PLAN=0 por excepción de Brain. Veredicto literal en critica-codex-20261204.md.

## Datos de cliente: no

## Diagnóstico

- cobro-flow-r3 (Tarea 5) dejó en `.github/workflows/ci.yml`, job `fixture-registro-origen`, el paso «Clonar
  hefesto-registro en el commit de ORIGEN (solo lectura)» con `ssh-key: ${{ secrets.HEFESTO_REGISTRO_LECTURA }}`
  (plan r3 `:576`) y el comentario del job que habla de «deploy key» (plan r3 `:557-558`).
- Las deploy keys están **deshabilitadas por política de la enterprise de Hefesto-spa** (dev-8e/Brain, 4-dic): ese
  secreto no puede existir. Decisión de Brain: usar el secreto de org `HEFESTO_READ_TOKEN` (fine-grained, solo
  lectura) como `token:` de `actions/checkout`.
- `tests/estaticos/ci-n8n.bats` (r3) fija el secreto y el campo:
  - test «el único secreto de ci.yml es la clave de solo lectura…» (plan r3 `:489-495`): exige
    `1 secrets.HEFESTO_REGISTRO_LECTURA` y `grep -c 'token:' = 0`.
  - test «la fixture se compara con hefesto-registro en el commit de ORIGEN…» (plan r3 `:497-516`): exige
    `.["ssh-key"] = '${{ secrets.HEFESTO_REGISTRO_LECTURA }}'` (`:511`).
- Hasta que César agregue `hefesto-registro` al token fine-grained (mañana 5-dic), el job dará 404: **esperado**. El
  final remoto de r3/r4 se registra solo después.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: es cambiar un campo de un paso de CI y dos aserciones.

## Restricciones del constructor (obligatorias)

- Constructor: **Codex** (`codex exec -s workspace-write … < /dev/null`). MiniMax prohibido (zona sensible).
- Edita SOLO `tests/estaticos/ci-n8n.bats` (Tarea 1) y `.github/workflows/ci.yml` (Tarea 2).
- No crees ni leas secretos ni tokens; no corras `gh secret`, Docker, red, push, PR, merge ni tags.
  Prohibido `gh pr merge`, ni merge/push a develop o main.
- Prohibido `git stash`, `reset`, `rebase`, `commit --amend`, `pkill`, `CARGA_MAX_*`, `SKIP_PREPUSH_TESTS`,
  saltar hooks o cambiar `core.hooksPath`. Commits con `git -c core.fsmonitor=false commit --only -- <rutas>`, en
  español, sin atribución a IA.
- `verificacion.txt` solo lo anexa `verificar.sh`.

Variables: todo comando va precedido, en el mismo shell, de
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (ruta absoluta).

Guarda previa (la registra el constructor antes de editar nada):
`bash $S/verificar.sh cobro-flow-r4 1 'git merge-base --is-ancestor 4634508 HEAD && test "$(git rev-parse HEAD)" = "$(git rev-parse 4634508)" && test -z "$(git status --porcelain)"'` → código 0.
Si falla, escribe `bloqueo.md` y detente.

## Tarea 1: los tests exigen el token de lectura de la org (rojo)

Archivo: `tests/estaticos/ci-n8n.bats`. Cambios exactos:

1. Test «ci n8n: el único secreto de ci.yml es la clave de solo lectura de hefesto-registro, solo en su job»:
   - renombrar a `ci n8n: el único secreto de ci.yml es el token de lectura de la org, solo en el job de la fixture`;
   - `'1 secrets.HEFESTO_REGISTRO_LECTURA'` → `'1 secrets.HEFESTO_READ_TOKEN'`;
   - `[ "$(grep -c 'token:' "$CI")" = 0 ]` → `[ "$(grep -c 'token:' "$CI")" = 1 ]`;
   - agregar: `[ "$(grep -c 'ssh-key:' "$CI")" = 0 ]` y `! grep -q 'HEFESTO_REGISTRO_LECTURA' "$CI"`.
2. Test «ci n8n: la fixture se compara con hefesto-registro en el commit de ORIGEN, con clave de solo lectura y sin
   persistirla»:
   - renombrar a `ci n8n: la fixture se compara con hefesto-registro en el commit de ORIGEN, con el token de lectura y sin persistirlo`;
   - reemplazar la línea del `ssh-key` por estas dos:
     ```bash
     [ "$(jq -r .token <<<"$r")" = '${{ secrets.HEFESTO_READ_TOKEN }}' ]
     [ "$(jq -r '.["ssh-key"] // "ninguna"' <<<"$r")" = ninguna ]
     ```
   - todo lo demás del test queda igual (incluida la aserción `persist-credentials` = `[false]`).

Ningún otro test del archivo cambia.

Verificación:
1. Rojo exacto. El comando sale 1 SOLO si fallan exactamente los dos tests cambiados y pasan los otros seis; en
   cualquier otro caso sale 0 y el `--rojo` no se cumple:
   `bash $S/verificar.sh cobro-flow-r4 1 --rojo 'o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats)"; printf "%s\n" "$o"; n="$(printf "%s\n" "$o" | grep -c "^not ok")"; k="$(printf "%s\n" "$o" | grep -c "^ok ")"; f="$(printf "%s\n" "$o" | grep "^not ok" | sed -E "s/^not ok [0-9]+ //" | LC_ALL=C sort | tr "\n" "|")"; if [ "$n" = 2 ] && [ "$k" = 6 ] && [ "$f" = "ci n8n: el único secreto de ci.yml es el token de lectura de la org, solo en el job de la fixture|ci n8n: la fixture se compara con hefesto-registro en el commit de ORIGEN, con el token de lectura y sin persistirlo|" ]; then exit 1; else exit 0; fi'`
2. Alcance de la Tarea 1, DESPUÉS de su commit. Solo cambió `tests/estaticos/ci-n8n.bats`, con 8 líneas agregadas y
   5 quitadas; sigue habiendo 8 `@test`; y las 5 quitadas son los dos nombres viejos, la del secreto viejo, la de
   `token:` = 0 y la del `ssh-key`:
   `bash $S/verificar.sh cobro-flow-r4 1 'test "$(git diff --name-only HEAD~1 HEAD)" = tests/estaticos/ci-n8n.bats && test "$(git diff --numstat HEAD~1 HEAD | cut -f1,2)" = "$(printf "8\t5")" && test "$(grep -c "^@test" tests/estaticos/ci-n8n.bats)" = 8 && test "$(git diff -U0 HEAD~1 HEAD | grep -E "^-[^-]" | grep -cE "clave de solo lectura|HEFESTO_REGISTRO_LECTURA|token:.*= 0")" = 5'` → código 0.

Commit: `git -c core.fsmonitor=false commit --only -- tests/estaticos/ci-n8n.bats` con mensaje
`test(ci): la fixture de hefesto-registro se clona con el token de lectura de la org` y el porqué (deploy keys
deshabilitadas por la enterprise).

## Tarea 2: el job usa `token: ${{ secrets.HEFESTO_READ_TOKEN }}` (verde)

Archivo: `.github/workflows/ci.yml`, job `fixture-registro-origen`:
- En el paso «Clonar hefesto-registro en el commit de ORIGEN (solo lectura)»: la línea
  `ssh-key: ${{ secrets.HEFESTO_REGISTRO_LECTURA }}` pasa a `token: ${{ secrets.HEFESTO_READ_TOKEN }}` (misma
  indentación). `repository`, `ref`, `path` y `persist-credentials: false` quedan iguales.
- El comentario de dos líneas sobre el job pasa a:
  ```yaml
    # Ancla la fixture al repo de origen: clona hefesto-registro en el commit de ORIGEN con el token de SOLO LECTURA
    # de la org (las deploy keys están deshabilitadas en Hefesto-spa) y compara archivo por archivo. Sin persistirlo.
  ```
- Nada más cambia en `ci.yml` (ni SHAs de acciones, ni permisos, ni otros jobs).

Verificación:
1. `bash $S/verificar.sh cobro-flow-r4 2 'env LC_ALL=C bats tests/estaticos/ci-n8n.bats tests/estaticos/fixture-registro.bats'`
   → código 0, ningún `not ok`.
2. `bash $S/verificar.sh cobro-flow-r4 2 'test "$(git diff --name-only HEAD~1 HEAD)" = ".github/workflows/ci.yml" && test "$(git diff --numstat HEAD~1 HEAD | cut -f1,2)" = "$(printf "3\t3")"'`
   (se corre DESPUÉS del commit de la Tarea 2) → código 0.
3. `bash $S/verificar.sh cobro-flow-r4 2 'actionlint .github/workflows/ci.yml .github/workflows/n8n-pendientes.yml'` → código 0.

Commit: `git -c core.fsmonitor=false commit --only -- .github/workflows/ci.yml` con mensaje
`ci: la fixture de hefesto-registro se clona con HEFESTO_READ_TOKEN` y el porqué.

## Verificación final

Locales, cada una con `bash $S/verificar.sh cobro-flow-r4 final '<cmd>'`. Las que usan `carga-segura` (1, 2 y 3) no
funcionan dentro del sandbox de Codex: las registra el ARQUITECTO fuera del sandbox, sin tocar código, después de la
construcción. El constructor registra la 4, la 5 y la 6.
1. `~/bin/carga-segura r4-estaticos -- env LC_ALL=C bats tests/estaticos/fixture-registro.bats tests/estaticos/contrato-flow-pago.bats tests/estaticos/ci-n8n.bats tests/estaticos/lease-y-eventos.bats tests/estaticos/n8n.bats` → código 0, ningún `not ok`.
2. `test -x /usr/local/bin/red-team-fuzzer && ~/bin/carga-segura r4-rtf -- red-team-fuzzer .` → código 0.
3. `test -x /usr/local/bin/universal-pattern-detector && ~/bin/carga-segura r4-upd -- universal-pattern-detector --with-semgrep .` → código 0.
4. `gitleaks git --redact --log-opts="d5e5ced..HEAD" .` → código 0.
5. `test "$(git diff --name-only 4634508..HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/estaticos/ci-n8n.bats " && test "$(git rev-list --count 4634508..HEAD)" = 2` → código 0.
6. `test -z "$(git ls-files .superpowers)" && test -z "$(git status --porcelain)" && test "$(git log --format=%B d5e5ced..HEAD | grep -ciE 'co-authored|claude|anthropic')" = 0` → código 0.

Remoto (lo registra el ARQUITECTO tras el push y cuando César haya agregado hefesto-registro al token; antes el job
da 404, esperado), con `GH_TOKEN` en línea:

```
bash $S/verificar.sh cobro-flow-r4 final 'gh pr checks 11 -R Hefesto-spa/hefesto-bundle --watch --interval 300 && test "$(gh pr view 11 -R Hefesto-spa/hefesto-bundle --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 11 -R Hefesto-spa/hefesto-bundle --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pruebas y lint (sin servicios externos)" "n8n contrato Flow (contenedores)" "Fixture hefesto-registro igual al origen"; do test "$(gh pr checks 11 -R Hefesto-spa/hefesto-bundle --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
```

## Respuesta a la crítica de Codex (4-dic)

1. El rojo no probaba «exactamente esos dos»: INCORPORADA (Tarea 1, verificación 1).
2. Alcance de la Tarea 1 sin comprobar: INCORPORADA (Tarea 1, verificación 2, por diff).
3. `$S` y carga-segura en el sandbox: INCORPORADA (S absoluto en el mismo shell; finales 1–3 las registra el arquitecto).
4. Token expuesto a `pull_request`: RIESGO ACEPTADO por ahora. El repo es privado y sin forks, solo miembros de la
   org empujan ramas, el mismo riesgo existía con la deploy key de r3 y el token es de solo lectura y limitado a
   `hefesto-registro`. Moverlo a `workflow_run` o a una GitHub App lo decide César/Brain; se reporta.
5. Alcance del token no verificable: PRERREQUISITO BLOQUEANTE del final remoto, a cargo de César (fine-grained
   `Contents: read`, repos permitidos con `hefesto-registro`, con expiración). Sin eso el job da 404 (esperado).
6. Dependabot y forks: no hay forks. Dependabot: César carga `HEFESTO_READ_TOKEN` también como secreto de
   Dependabot de la org, o sus PR fallan ese job; se reporta (fuera de alcance de r4).
7. Semántica real del workflow: INCORPORADA (actionlint en la Tarea 2; yamllint no se agrega porque el repo no
   tiene configuración de yamllint y daría ruido ajeno al cambio).
8. Dependencia de r3 sin guarda: INCORPORADA (guarda previa contra `4634508` y final 5).

## Fuera de alcance

- Crear o dar alcance al token (lo hace César en el fine-grained, 5-dic).
- Secreto para Dependabot: si sus PR no ven `HEFESTO_READ_TOKEN`, el job fallará ahí; se decide aparte.
- Cualquier otro cambio de r3.

PLAN_LISTO
