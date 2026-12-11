# Plan n8n-paperless-ci-pin — fijar `actions/setup-node` por SHA en la CI del kit

Entidad: **Hefesto** (`Hefesto-spa/hefesto-archivo-paperless-supabase`). Worktree NUEVO
`/home/cesar/ai-worktrees/n8n-paperless-ci-pin`, rama `bugfix/n8n-paperless-ci-pin`, creada el 2026-12-10 desde
`hefesto/develop` = `0581325` (merge de la PR #10, `n8n-paperless-r7`). Base sellada: `0581325`.
Constructor: Claude Sonnet headless. Crítica y revisión: Claude Opus (`ARQ_CRITICOS=opus`, `ARQUITECTO_CADENA=claude`),
por el brief de César del 2026-12-10 para este lote. Zona sensible (CI): PR a `develop` **sin merge**.

## Datos de cliente: no

## Diagnóstico (medido el 2026-12-10)

- La PR #10 (`n8n-paperless-r7`, fusionada en `develop` el 10-dic) agregó a `.github/workflows/ci.yml:21-25`:
  ```yaml
        - uses: actions/setup-node@v4
          with:
            node-version: '22'

        - run: node --test n8n/test/workflows.test.mjs
  ```
  `actions/setup-node@v4` es una etiqueta móvil: quien controle esa etiqueta cambia el código que corre en la CI
  (riesgo de cadena de suministro). Se fija por SHA de commit, no se revierte la PR.
- SHA medido por el arquitecto con `gh api` (10-dic):
  - `gh api repos/actions/setup-node/git/ref/tags/v4.4.0 --jq .object` →
    `{"sha":"49933ea5288caeca8642d1e84afbd3f7d6820020","type":"commit"}` (tag ligero: el SHA es el commit).
  - `gh api repos/actions/setup-node/git/ref/tags/v4 --jq .object.sha` → el mismo `49933ea5…0020`: hoy `v4` apunta a
    `v4.4.0`, así que el cambio no altera la versión que corre.
  - `v4.4.0` es la release `v4.x` más nueva (`gh api repos/actions/setup-node/releases`, publicada 2025-04-14).
- El test de contrato del kit exige la etiqueta: `n8n/test/workflows.test.mjs:295`
  `const setup = i(/uses:\s*actions\/setup-node@v4\b/);` (y los mensajes de `:285`, `:300`, `:301` nombran `@v4`).
  Fijar el SHA sin cambiar el test lo deja rojo; por eso la Tarea 1 cambia primero el test para que exija el SHA.
- Ensayo del arquitecto (10-dic, copia de `n8n/` y `.github/` en el scratchpad, Node 22.23.4): con el test cambiado
  como dice la Tarea 1 y `ci.yml` en `@v4`, `node --test` da 25 pass / 1 fail (el de CI); con el SHA, 26/26; con la
  mutación `@v4.4.0`, 25 pass / 1 fail; las mutaciones de SHA (`…0021`) y de segundo paso por etiqueta (d) también dan
  25/1, y (d) y (e) (entre comillas, con el regex que admite `'`/`"`) con el mensaje «ningún setup-node por etiqueta
  móvil» (control de causa, exit 0). `red-team-fuzzer` y
  `universal-pattern-detector` están en `/usr/local/bin` y aceptan `--base` (`--help`, 10-dic).
- Ningún otro archivo nombra `setup-node` (`grep -rn setup-node` en el worktree: solo esas líneas y `ci.yml:21`).

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: es fijar una dependencia de CI y su test.

## Reglas para el constructor

- `<wt>=/home/cesar/ai-worktrees/n8n-paperless-ci-pin`. Cada verificación, desde la raíz del worktree
  (`env -C /home/cesar/ai-worktrees/n8n-paperless-ci-pin …`), llamando a `verificar.sh` por su ruta absoluta
  `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh` (cada llamada a Bash es un proceso
  nuevo: una variable `S` definida en otra llamada no sobrevive).
- TDD: primero el `--rojo`, después el cambio, después los verdes. Nunca correr un `--rojo` de mutación sin haber
  aplicado antes su edición (comentario `# aplicar (x)` de la línea anterior).
- Los números de línea del test son los de la base `0581325`: ubicar cada cambio por el texto literal citado, o
  aplicarlos de abajo hacia arriba (`:301`, `:300`, `:295`, `:285`).
- Commit en español, sin atribución a IA, con el mensaje y las rutas literales del plan.
- Prohibidos: `--no-verify`, `*_OMITIR`, `git stash`, `git reset --hard`, push, `gh`, red, Docker, editar
  `plan.md` o `verificacion.txt`, tocar archivos fuera de los dos de la Tarea 1.
- Si un test resulta contradictorio: `.superpowers/minimax/n8n-paperless-ci-pin/bloqueo.md` con la salida y PARAR.

## Tarea 1 — El test exige `setup-node` por SHA y la CI lo fija

**Archivos**: `n8n/test/workflows.test.mjs`, `.github/workflows/ci.yml`.

1. En `n8n/test/workflows.test.mjs`, cambios EXACTOS (nada más del archivo cambia):
   - `:285`, la línea
     `test('CI: setup-node@v4 con Node 22 después de checkout y antes del test', () => {`
     se reemplaza por estas dos líneas:
     ```js
     const SETUP_NODE_SHA = '49933ea5288caeca8642d1e84afbd3f7d6820020'; // actions/setup-node v4.4.0 (tag ligero, gh api 10-dic)
     test('CI: setup-node fijado por SHA (v4.4.0) con Node 22 después de checkout y antes del test', () => {
     ```
   - `:295`, la línea
     `  const setup = i(/uses:\s*actions\/setup-node@v4\b/);`
     se reemplaza por estas tres líneas:
     ```js
       const setup = i(new RegExp(`uses:\\s*actions/setup-node@${SETUP_NODE_SHA}\\s+#\\s*v4\\.4\\.0\\s*$`));
       assert.ok(setup >= 0, `actions/setup-node fijado por SHA: «uses: actions/setup-node@${SETUP_NODE_SHA} # v4.4.0»`);
       assert.ok(!l.some((x) => /uses:\s*['"]?actions\/setup-node@(?![0-9a-f]{40}\b)/.test(x)), 'ningún setup-node por etiqueta móvil');
     ```
   - `:300`: el mensaje `'setup-node@v4 lleva su bloque with'` pasa a `'setup-node lleva su bloque with'`.
   - `:301`: el mensaje `'actions/setup-node@v4 después de actions/checkout'` pasa a
     `'actions/setup-node después de actions/checkout'`.
2. Rojo (abajo): con `ci.yml` todavía en `@v4`, el test de CI falla (`setup` es -1).
3. En `.github/workflows/ci.yml:21`, la línea `      - uses: actions/setup-node@v4` pasa a ser EXACTAMENTE
   `      - uses: actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020 # v4.4.0`
   (misma sangría de 6 espacios). Nada más del archivo cambia.

**Tests de aceptación**: `node --test n8n/test/workflows.test.mjs` todo en verde; el test de CI falla si
`setup-node` vuelve a una etiqueta, si el SHA cambia, si falta el comentario `# v4.4.0` o si aparece un segundo
`setup-node` por etiqueta.

**Verificación** (desde la raíz del worktree), en este orden:
```bash
# tras el paso 1 (test cambiado, ci.yml todavía en @v4):
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin 1 --rojo 'node --test n8n/test/workflows.test.mjs'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin 1 'echo causa-rojo; out="$(node --test n8n/test/workflows.test.mjs 2>&1)"; printf "%s\n" "$out" | grep -qx "# pass 25" && printf "%s\n" "$out" | grep -qx "# fail 1" && printf "%s\n" "$out" | grep -q "not ok .*setup-node fijado por SHA" && printf "%s\n" "$out" | grep -q "actions/setup-node fijado por SHA: «uses:"'
# (cambio del paso 3)
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin 1 'node --test n8n/test/workflows.test.mjs'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin 1 'test "$(grep -c "actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020 # v4.4.0" .github/workflows/ci.yml)" = 1 && ! grep -nE "actions/setup-node@v[0-9]" .github/workflows/ci.yml'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin 1 'test "$(git diff --name-only 0581325 -- . | sort | tr "\n" " ")" = ".github/workflows/ci.yml n8n/test/workflows.test.mjs "'
```

**Commit** (antes de las mutaciones, para que `git checkout --` restaure desde HEAD con el SHA):
```bash
git -C /home/cesar/ai-worktrees/n8n-paperless-ci-pin -c core.fsmonitor=false commit --only -m "ci: fija actions/setup-node por SHA (v4.4.0) en vez de la etiqueta movil v4, y el test de contrato lo exige" -- n8n/test/workflows.test.mjs .github/workflows/ci.yml
```
Inmediatamente después del commit y antes de las mutaciones:
```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin 1 'test "$(git show --name-only --format= HEAD | sort | tr "\n" " ")" = ".github/workflows/ci.yml n8n/test/workflows.test.mjs " && test "$(git rev-list --count 0581325..HEAD)" = 1'
```

**Pruebas de mutación** (después del commit; una por vez, sin commitear, en `.github/workflows/ci.yml:21`; cada una se
deshace con `git -C /home/cesar/ai-worktrees/n8n-paperless-ci-pin checkout -- .github/workflows/ci.yml` y después se
corre el control de restauración):
- (a) etiqueta: la línea pasa a `      - uses: actions/setup-node@v4.4.0`
- (b) SHA distinto: el último carácter del SHA `…0020` pasa a `…0021`, conservando ` # v4.4.0`
- (c) sin comentario: la línea pasa a `      - uses: actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020`
- (d) segundo paso por etiqueta: `ci.yml:21` queda intacta y se inserta, justo después de `.github/workflows/ci.yml:117`
  (`      - uses: actions/checkout@v4` del job de trivy), la línea `      - uses: actions/setup-node@v4`
- (e) segundo paso por etiqueta entre comillas: igual que (d), con la línea `      - uses: "actions/setup-node@v4"`
```bash
# aplicar (a): ci.yml:21 → "      - uses: actions/setup-node@v4.4.0"
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin 1 --rojo 'echo mutacion-etiqueta; node --test n8n/test/workflows.test.mjs'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin 1 'echo causa-etiqueta; out="$(node --test n8n/test/workflows.test.mjs 2>&1)"; printf "%s\n" "$out" | grep -qx "# pass 25" && printf "%s\n" "$out" | grep -qx "# fail 1" && printf "%s\n" "$out" | grep -q "not ok .*setup-node fijado por SHA" && printf "%s\n" "$out" | grep -q "actions/setup-node fijado por SHA: «uses:"'
# git checkout -- .github/workflows/ci.yml, luego el control:
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin 1 'test "$(grep -c "actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020 # v4.4.0" .github/workflows/ci.yml)" = 1 && test -z "$(git status --porcelain -- .github n8n)"'
# aplicar (b): …0020 → …0021 en ci.yml:21, conservando " # v4.4.0"
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin 1 --rojo 'echo mutacion-sha; node --test n8n/test/workflows.test.mjs'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin 1 'echo causa-sha; out="$(node --test n8n/test/workflows.test.mjs 2>&1)"; printf "%s\n" "$out" | grep -qx "# pass 25" && printf "%s\n" "$out" | grep -qx "# fail 1" && printf "%s\n" "$out" | grep -q "not ok .*setup-node fijado por SHA" && printf "%s\n" "$out" | grep -q "actions/setup-node fijado por SHA: «uses:"'
# git checkout -- .github/workflows/ci.yml; el mismo control (mismo comando: la compuerta lo agrupa y basta con que esté verde)
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin 1 'test "$(grep -c "actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020 # v4.4.0" .github/workflows/ci.yml)" = 1 && test -z "$(git status --porcelain -- .github n8n)"'
# aplicar (c): quitar " # v4.4.0" de ci.yml:21
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin 1 --rojo 'echo mutacion-sin-comentario; node --test n8n/test/workflows.test.mjs'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin 1 'echo causa-sin-comentario; out="$(node --test n8n/test/workflows.test.mjs 2>&1)"; printf "%s\n" "$out" | grep -qx "# pass 25" && printf "%s\n" "$out" | grep -qx "# fail 1" && printf "%s\n" "$out" | grep -q "not ok .*setup-node fijado por SHA" && printf "%s\n" "$out" | grep -q "actions/setup-node fijado por SHA: «uses:"'
# git checkout -- .github/workflows/ci.yml; el control otra vez
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin 1 'test "$(grep -c "actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020 # v4.4.0" .github/workflows/ci.yml)" = 1 && test -z "$(git status --porcelain -- .github n8n)"'
# aplicar (d): insertar tras ci.yml:117 la línea "      - uses: actions/setup-node@v4"
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin 1 --rojo 'echo mutacion-segundo-paso; node --test n8n/test/workflows.test.mjs'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin 1 'echo causa-segundo-paso; out="$(node --test n8n/test/workflows.test.mjs 2>&1)"; printf "%s\n" "$out" | grep -qx "# pass 25" && printf "%s\n" "$out" | grep -qx "# fail 1" && printf "%s\n" "$out" | grep -q "not ok .*setup-node fijado por SHA" && printf "%s\n" "$out" | grep -q "ningún setup-node por etiqueta móvil"'
# git checkout -- .github/workflows/ci.yml; el control otra vez
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin 1 'test "$(grep -c "actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020 # v4.4.0" .github/workflows/ci.yml)" = 1 && test -z "$(git status --porcelain -- .github n8n)"'
# aplicar (e): insertar tras ci.yml:117 la línea "      - uses: \"actions/setup-node@v4\""
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin 1 --rojo 'echo mutacion-segundo-paso-comillas; node --test n8n/test/workflows.test.mjs'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin 1 'echo causa-segundo-paso-comillas; out="$(node --test n8n/test/workflows.test.mjs 2>&1)"; printf "%s\n" "$out" | grep -qx "# pass 25" && printf "%s\n" "$out" | grep -qx "# fail 1" && printf "%s\n" "$out" | grep -q "not ok .*setup-node fijado por SHA" && printf "%s\n" "$out" | grep -q "ningún setup-node por etiqueta móvil"'
# git checkout -- .github/workflows/ci.yml; el control otra vez
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin 1 'test "$(grep -c "actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020 # v4.4.0" .github/workflows/ci.yml)" = 1 && test -z "$(git status --porcelain -- .github n8n)"'
```

## Tarea final

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin final 'node --test n8n/test/workflows.test.mjs'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin final 'red-team-fuzzer --base 0581325 .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin final 'universal-pattern-detector --with-semgrep --base 0581325 .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin final 'bash -c "! git log 0581325..HEAD --format=%B%an%ae | grep -iE \"co-authored-by|generated with|noreply@anthropic\""'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin final 'test -z "$(git status --porcelain --untracked-files=all -- n8n .github)"'
```
Después, el ARQUITECTO empuja la rama, abre la PR a `develop` (sin merge) y registra la CI del commit publicado:
```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-ci-pin final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-archivo-paperless-supabase'
```
Criterio: el job «Compose, sintaxis, pruebas y secretos» en verde y su log con
`actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020` (el arquitecto lo revisa con `gh run view --log`; anota
si aparece un aviso de deprecación del runtime Node 20).

## Crítica Opus ronda 1 (10-dic): 3 objeciones aplicadas

(1) el commit va antes de las mutaciones y cada restauración se controla; (2) el rojo y cada mutación fijan la causa
(25 pass / 1 fail y el nombre del test de CI); (3) mutaciones de SHA distinto y sin comentario además de la etiqueta.

## Crítica Opus ronda 2 (10-dic): 2 objeciones aplicadas

(1) mutación (d), un segundo `setup-node@v4`, que ejercita la aserción «ningún setup-node por etiqueta móvil»; (2) el
ensayo del arquitecto la cubre (25/1 con ese mensaje).

## Crítica Opus ronda 3 (10-dic): 2 objeciones aplicadas

(1) el regex de «etiqueta móvil» admite `uses:` entre comillas y la mutación (e) lo prueba; (2) el contenido del commit
queda registrado con `verificar.sh`.

## Crítica Opus ronda 4 (10-dic): 5 objeciones aplicadas

(1) comentario `# aplicar (x)` antes de cada mutación y regla de no correr un `--rojo` sin su edición; (2) el control de
causa exige el mensaje de la aserción nueva, no solo el título (medido: aparece 1 vez en la salida TAP con (a));
(3) líneas de la base y orden de edición; (4) CI del commit publicado con `ci-github.sh`; (5) migración a v5/v6 fuera de
alcance.

## Fuera de alcance

- Revertir la PR #10 (no se revierte: César, 10-dic).
- Fijar por SHA las demás acciones de `ci.yml` (`actions/checkout@v4`, `actions/setup-python@v5`,
  `aquasecurity/trivy-action@v0.36.0`) y el checksum del gitleaks de la CI: pendiente ya registrado en
  `paperless-kit-r2` («Fuera de alcance»), plan propio de endurecimiento de la CI.
- Dependabot/renovate para mantener el SHA al día.
- Migrar a `setup-node` v5/v6 (runtime Node 24), junto con `checkout@v4` y `setup-python@v5`: plan de endurecimiento de
  la CI. Aquí no se cambia la versión que corre (`v4` = `v4.4.0`).
- Merge (zona CI): la PR queda abierta para César.

PLAN_LISTO
