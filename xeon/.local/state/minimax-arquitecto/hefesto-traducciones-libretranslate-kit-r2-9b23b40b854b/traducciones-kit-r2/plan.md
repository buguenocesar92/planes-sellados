# Plan — kit hefesto-traducciones-libretranslate, ronda r2 (`traducciones-kit-r2`)

> 10-dic-2026, carril c15. Arquitecto y crítico: Claude Opus (`ARQ_CRITICOS=opus`). Constructor: subagente `implementador-tdd`
> (Sonnet). Revisor: Claude (`ARQUITECTO_CADENA=claude`). Texto literal de la orden (brief del carril, 10-dic-2026, título):
> «Carril de cierre de planes — instrucciones (César, 10-dic: "solo Claude Opus + modelos baratos, máximos subagentes,
> planes de inicio a fin con pasos ultra detallados")» y su regla: «Crítica y revisión SOLO con Claude: exporta
> `ARQ_CRITICOS=opus` para `sellar` y `ARQUITECTO_CADENA=claude` para `revisar`/`confirmar`. Nada de MiniMax, Codex,
> Copilot, Gemini ni DeepSeek.» Manda sobre la cadena Copilot del CLAUDE.md global para esta tanda.

## Diagnóstico

Medido hoy (10-dic) en el checkout compartido `/home/cesar/Dev/personal/mvp/hefesto-traducciones-libretranslate`, rama `coolify`:

- `git log --oneline origin/main..coolify` → 17 commits del kit (de `6cf7f80` a `a5710bb`), sobre `ba98c2f`. `origin/main`
  (`561b2b0`) es el merge de la PR #1 (`ba98c2f`); `git merge-tree --write-tree origin/main coolify` → merge limpio.
  `origin/coolify` está en `6cf7f80`: 16 de los 17 commits nunca se publicaron.
- El slug anterior `traducciones-kit` (plan de 7 tareas) quedó en ronda 1 con `revision-1.md` = CAMBIOS **solo mecánico**:
  1. «Verificación en rojo (tarea final, exit 126)» del comando `bats tests/ && gitleaks dir … && python3 -m compileall -q scripts`;
  2. «Falta el escáner red-team-fuzzer con salida 0»; 3. «Falta el escáner universal-pattern-detector con salida 0».
  Después de esa revisión, `verificacion.txt:1650-2433` registra cuatro corridas de la tarea final con `bats tests/`,
  `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`, `gitleaks detect … --no-git` y `compileall` en
  `exit=0` (9-dic 17:28). El detector deja 8 hallazgos BAJO (p. ej. `scripts/restore.py:74` `main` 78 líneas/11 ramas,
  `scripts/respaldo_contrato.py:324` `opciones_restore` 11 ramas), ninguno ALTO ni MEDIO.
  **Cómo se resuelve cada objeción:** las tres se cierran volviendo a correr esos comandos en la Tarea final de este r2,
  cada escáner con su propio `verificar.sh` (no encadenado con `&&`, para que la compuerta vea su salida por separado).
- Dos commits del kit son posteriores a esa verificación: `db412c8` (10-dic 10:21, guard y verificador TLS canónicos) y
  `a5710bb` (10-dic 11:27, extracción de tar por enlace simbólico; dice «bats tests/ 131/131»). Ningún modelo revisó
  todavía el kit completo.
- **Trabajo ajeno en el checkout compartido:** 5 archivos staged desde el 9-dic 17:09–17:13 (`ops/tls_destino.sh`,
  `scripts/coolify-check.sh`, `scripts/verificar_base_de_datos.sh`, `tests/coolify_base_datos.bats`, `tests/tls_destino.bats`).
  Medido por blob: el índice y el árbol de esos 5 archivos son **idénticos a `db412c8~1`** (p. ej. `ops/tls_destino.sh`
  índice `ffe0956b` = `db412c8~1` `ffe0956b` ≠ HEAD `705372a1`). Es decir, son las copias viejas que `db412c8` reemplazó:
  un residuo, no trabajo nuevo. Por `AGENTS.md` §1 («No borres, reviertas, guardes en stash ni commitees cambios ajenos»)
  no se tocan: este r2 trabaja en un worktree propio
  (`/home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2`, rama `feature/traducciones-kit-r2` desde
  `origin/main`), como pide `AGENTS.md` §3. El residuo se reporta a César.
- **`.github/workflows/ci.yml` (rama `coolify`) es YAML inválido**: `python3 -c 'import yaml; yaml.safe_load(...)'` →
  «could not find expected ':' … line 31, column 9». En los pasos «Composicion valida» (`ci.yml:29-38`) y «Composicion de la
  receta de deploy» (`ci.yml:39-47`) el contenido de `run: |` tiene la misma sangría (8 espacios) que la clave `run:`, así que
  GitHub no correría el workflow. Lo corrige la Tarea 2 (CI: zona sensible de la skill).
- Medido el 10-dic sobre `git archive a5710bb` (copia en el scratchpad, sin tocar el repo): `bats --tap tests/` → **132** `ok`,
  0 `not ok`, 0 `# skip` (el «131/131» del mensaje de `a5710bb` quedó desactualizado); `shellcheck -S style -x` → exit 1 con
  tres avisos de nivel info, todos intencionales: `ops/gateway-start.sh:4` SC2016 (el `'\$2[aby]\$12\$…'` es una regex
  literal de bcrypt, no una expansión), `tests/ensayo-restauracion.sh:34` SC2329 (`limpiar` se invoca por `trap limpiar EXIT`,
  línea 49) y `tests/ensayo-restauracion.sh:143` SC2012 (`ls -1d …/backups/*/ | tail -1` toma el directorio de respaldo más
  reciente; los nombres los genera `backup.py`). El CI los haría fallar: los cierra la Tarea 3.
- El CI exige `shellcheck -S style -x` sobre `scripts`, `ops` y `tests` (`ci.yml:22-25`) y gitleaks sobre el historial
  (`ci.yml:52`): la Tarea final los corre igual en local.
- `AGENTS.md` del checkout compartido no está versionado (`git status --ignored` → `!! AGENTS.md`); su §5 exige Conventional
  Commits `feat|fix|chore|security|docs`. Se respeta en los mensajes de este r2.
- `.superpowers/` está ignorado por `.git/info/exclude:7` (compartido por los worktrees): no se commitea en esta rama.
- El repo en GitHub no tiene rama `develop` (solo `main` y `coolify`): la publicación (PR) la decide el coordinador.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: este r2 solo integra y verifica el kit ya construido; los 8 hallazgos
  del detector son BAJO, apenas sobre el umbral (11 ramas contra 10, 78 líneas contra 50) y no hay 3 casos concretos ni un
  acoplamiento probado que justifiquen Chain of Responsibility o Command (regla anti-patternitis de la skill).

## Reglas para el constructor

- Trabaja **solo** en `/home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2` (`git -C` / `env -C`, sin `cd`).
  Nunca toques el checkout compartido `/home/cesar/Dev/personal/mvp/hefesto-traducciones-libretranslate` ni su índice.
- TDD: el rojo de cada tarea se registra primero con `verificar.sh … --rojo`; después el cambio; después el verde.
- Commits en español, Conventional Commits (`AGENTS.md` §5), sin atribución a IA, sin `--no-verify`. Solo se editan
  `.github/workflows/ci.yml` (Tarea 2: sangría y una directiva SC2086) y tres comentarios de directiva de shellcheck (Tarea 3). Si otro comando de verificación sale rojo por un defecto del kit, **parar** y escribir `bloqueo.md` con el comando, la salida y el archivo:línea.
- Prohibido: Docker, `git reset --hard`, force-push, push, PR, merge a `main`, editar `verificacion.txt` a mano,
  variables `*_OMITIR`, `SKIP_PREPUSH`, `ARQ_CRITICA_PLAN=0`.
- Si un test de aceptación es contradictorio, parar y reportar.

## Tarea 1 — Integrar el kit (rama `coolify`, `a5710bb`) en la rama del r2

Pasos:
1. Rojo: hoy la rama está en `origin/main` y no tiene `tests/extraccion_segura.bats` (lo agrega `a5710bb`).
2. `git -C <wt> merge --no-ff -m "chore: integra el kit de la rama coolify (a5710bb) para revisarlo completo" a5710bb`
   (merge limpio medido con `merge-tree`; si hubiera conflicto, `git merge --abort` y `bloqueo.md`).
3. Verde: `a5710bb` es ancestro de HEAD y el árbol de HEAD es igual al de `a5710bb` salvo el merge (no hay más cambios).

Tests de aceptación:
- `test -f tests/extraccion_segura.bats` → rojo hoy (no existe), verde tras el merge.
- `git merge-base --is-ancestor a5710bb HEAD` → exit 0.
- `git diff --quiet a5710bb HEAD -- . ":!.superpowers"` → exit 0 (el merge no introduce nada fuera del kit).

Verificación:

```bash
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 1 --rojo 'test -f tests/extraccion_segura.bats'
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 1 'test -f tests/extraccion_segura.bats'
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 1 'git merge-base --is-ancestor a5710bb HEAD'
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 1 'git diff --quiet a5710bb HEAD -- . ":!.superpowers"'
```

Commit: el propio merge (mensaje literal del paso 2).

## Tarea 2 — `ci.yml` vuelve a ser YAML válido (sangría de los dos `run: |`)

Pasos:
1. Rojo: registrar que hoy el YAML no parsea.
2. En `.github/workflows/ci.yml`, pasos «Composicion valida» y «Composicion de la receta de deploy»: subir de 8 a 10
   espacios **todas** las líneas del contenido de cada `run: |` (desde `set -euo pipefail` hasta `docker compose …` /
   `bash scripts/coolify-check.sh`, incluidas las del heredoc `ENVEOF`, que dentro del bloque YAML quedan con 10 espacios y
   en el script resultante sin sangría).
3. En el paso «Shellcheck limpio» (`ci.yml:22-25`), dentro del `run: |`, insertar antes de la línea
   `if [ -n "$files" ]; then shellcheck -S style -x $files; fi` la línea (misma sangría, 10 espacios)
   `# shellcheck disable=SC2086 # $files se separa por palabras a propósito`. Medido el 10-dic: con la sangría ya
   corregida, `actionlint` solo reporta `ci.yml:23:9 … SC2086:info` en ese paso. No cambiar ningún otro carácter.
4. Verde: el YAML parsea, los dos scripts de composición quedan bien formados (heredoc cerrado), `actionlint` sale 0 y el
   diff, ignorando espacios, es solo la línea de directiva.

Tests de aceptación:
- `python3 -c 'import yaml; yaml.safe_load(open(".github/workflows/ci.yml"))'` → rojo hoy (ScannerError, línea 31), verde después.
- `actionlint .github/workflows/ci.yml` → exit 0.
- Los dos `run` de «Composicion…» parseados empiezan con `set -euo pipefail` y tienen una línea exactamente `ENVEOF`
  (el heredoc cierra): comando `python3 -c` de la verificación, exit 0.
- `git diff -w -U0 HEAD~1 HEAD -- .github/workflows/ci.yml | grep '^+[^+]'` tras el commit → exactamente la línea de la
  directiva SC2086.

Verificación:

```bash
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 2 --rojo 'python3 -c "import yaml; yaml.safe_load(open(\".github/workflows/ci.yml\"))"'
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 2 'python3 -c "import yaml; yaml.safe_load(open(\".github/workflows/ci.yml\"))"'
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 2 'actionlint .github/workflows/ci.yml'
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 2 'python3 -c "import yaml; d=yaml.safe_load(open(\".github/workflows/ci.yml\")); s=[x for j in d[\"jobs\"].values() for x in j[\"steps\"] if x.get(\"name\",\"\").startswith(\"Composicion\")]; assert len(s)==2; assert all(x[\"run\"].startswith(\"set -euo pipefail\") and \"ENVEOF\" in x[\"run\"].splitlines() and all(l == l.lstrip() for l in x[\"run\"].splitlines()) for x in s)"'
```

Commit: `git -C <wt> commit --only -m "fix(ci): el contenido de los run de composicion llevaba la sangria de la clave y el YAML no parseaba" -- .github/workflows/ci.yml`
y después, ya commiteado:

```bash
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 2 'test "$(git diff -w -U0 HEAD~1 HEAD -- .github/workflows/ci.yml | grep "^+[^+]" | sed "s/^+ *//")" = "# shellcheck disable=SC2086 # \$files se separa por palabras a propósito"'
```

## Tarea 3 — shellcheck limpio con las tres excepciones justificadas

Pasos (solo comentarios de directiva; ninguna línea de código cambia):
1. Rojo: registrar el `shellcheck` de hoy.
2. `ops/gateway-start.sh`: antes de la línea 4 (`printf '%s' "$BASIC_AUTH_HASH" | grep -Eq '^\$2[aby]…`), insertar
   `# shellcheck disable=SC2016 # regex literal de bcrypt: los $ no son expansiones`.
3. `tests/ensayo-restauracion.sh`: antes de `limpiar(){` (línea 34) insertar
   `# shellcheck disable=SC2317,SC2329 # se invoca por trap limpiar EXIT` (SC2317 es el código que usa el shellcheck 0.9.x del
   runner `ubuntu-latest`, `ci.yml:18`; SC2329 el de las versiones nuevas); antes de la línea `RESPALDO="$(ls -1d …` (143) insertar
   `# shellcheck disable=SC2012 # nombres generados por backup.py; se toma el más reciente`.
4. Verde: `shellcheck` sale 0 y `git diff HEAD~1 HEAD` de esos dos archivos solo agrega tres líneas que empiezan con
   `# shellcheck disable=`.

Tests de aceptación:
- `shellcheck -S style -x $(find scripts ops tests -type f \( -name "*.sh" -o -name "*.bash" \))` → rojo hoy (exit 1), verde después.
- `git diff HEAD~1 HEAD --numstat -- ops/gateway-start.sh tests/ensayo-restauracion.sh` → `1 0` y `2 0` (solo agregados).
- `git diff HEAD~1 HEAD -U0 -- ops/gateway-start.sh tests/ensayo-restauracion.sh | grep '^+[^+]' | grep -vc '^+# shellcheck disable=SC'` → `0`.

Verificación:

```bash
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 3 --rojo 'shellcheck -S style -x $(find scripts ops tests -type f \( -name "*.sh" -o -name "*.bash" \))'
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 3 'shellcheck -S style -x $(find scripts ops tests -type f \( -name "*.sh" -o -name "*.bash" \))'
```

Commit: `git -C <wt> commit --only -m "chore(shellcheck): justifica las tres excepciones intencionales que harian fallar el CI" -- ops/gateway-start.sh tests/ensayo-restauracion.sh`
y después, ya commiteado:

```bash
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 3 'test -z "$(git diff HEAD~1 HEAD -U0 -- ops/gateway-start.sh tests/ensayo-restauracion.sh | grep "^+[^+]" | grep -v "^+# shellcheck disable=SC")"'
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 3 'test "$(git diff HEAD~1 HEAD --numstat -- ops/gateway-start.sh tests/ensayo-restauracion.sh | awk "{print \$1\" \"\$2\" \"\$3}" | sort)" = "$(printf "1 0 ops/gateway-start.sh\n2 0 tests/ensayo-restauracion.sh")"'
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 3 'sed -n 4p ops/gateway-start.sh | grep -q "^# shellcheck disable=SC2016"'
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 3 'sed -n 34p tests/ensayo-restauracion.sh | grep -q "^# shellcheck disable=SC2317,SC2329"'
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 3 'grep -B1 "^RESPALDO=\"\$(ls -1d" tests/ensayo-restauracion.sh | head -1 | grep -q "disable=SC2012"'
```

## Tarea final — Suite completa local y escáneres, cada uno por separado

Tests de aceptación (todos regresión, verdes al 9-dic y 10-dic según `verificacion.txt` del slug anterior y `a5710bb`):
- `bats --tap tests/` → exactamente 132 líneas `ok `, ninguna `not ok` y ninguna `# skip` (si aparece una omisión, `bloqueo.md`).
- `python3 -m compileall -q scripts` → exit 0.
- `gitleaks detect --source . --no-git …` (árbol) y `gitleaks detect --source . …` sobre **todo** el historial (más estricto que el CI: `ci.yml:14` clona con `actions/checkout@v4` sin `fetch-depth: 0`, profundidad 1, así que el `gitleaks` de `ci.yml:52` solo ve el último commit; crítica ronda 4, objeción 3)
  (si sale rojo, `bloqueo.md` sin copiar el valor) → «no leaks found» en ambos.
- `shellcheck -S style -x` sobre los `*.sh`/`*.bash` de `scripts ops tests` (igual que `ci.yml:22-25`) → exit 0.
- `actionlint .github/workflows/ci.yml` → exit 0.
- `shellcheck --version` registrado: la versión local puede no ser la 0.9.x del runner de GitHub y el plan no comprueba en
  local qué marca esa versión (crítica ronda 5, objeción 1, opción b).
- `red-team-fuzzer .` → exit 0 (0 ALTO).
- `universal-pattern-detector --with-semgrep .` → exit 0 (0 ALTO, 0 MEDIO; los BAJO no bloquean).
- `bash -n` de cada `scripts/*.sh` y `ops/*.sh` → exit 0.

Verificación:

```bash
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 final 't="$(mktemp)"; bats --tap tests/ > "$t"; rc=$?; test "$rc" -eq 0 && test "$(grep -c "^ok " "$t")" -eq 132 && ! grep -q "^not ok" "$t" && ! grep -q "# skip" "$t"; r=$?; rm -f "$t"; exit $r'
# crítica ronda 4, objeción 2: se respeta el código de salida de `bats` y el temporal no es una ruta fija en `/tmp`.
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 final 'python3 -m compileall -q scripts'
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 final 'for f in scripts/*.sh ops/*.sh; do bash -n "$f" || exit 1; done'
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 final 'gitleaks detect --source . --no-git --no-banner --redact --exit-code 1 --config .gitleaks.toml'
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 final 'gitleaks detect --source . --no-banner --redact --exit-code 1 --config .gitleaks.toml'
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 final 'shellcheck --version'
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 final 'shellcheck -S style -x $(find scripts ops tests -type f \( -name "*.sh" -o -name "*.bash" \))'
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 final 'actionlint .github/workflows/ci.yml'
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 final 'red-team-fuzzer .'
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 final 'universal-pattern-detector --with-semgrep .'
env -C /home/cesar/ai-worktrees/hefesto-traducciones-libretranslate-kit-r2 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh traducciones-kit-r2 final 'test -z "$(git status --porcelain --untracked-files=all -- . ":!.superpowers")"'
```

Al corregir el YAML, GitHub ejecutará por primera vez «Composicion valida» y «Composicion de la receta de deploy»
(`docker compose … config -q`, `bash scripts/coolify-check.sh`) y «Buscar secretos» con la imagen de gitleaks: usan
Docker del runner de GitHub y no se ejercitan en local (Docker prohibido al constructor). Si salen rojos en GitHub, no es
un rojo de este r2: el coordinador abre un r3 con la salida literal. Las suites en GitHub (`ci.yml`) las corre el coordinador con `ci-github.sh` tras publicar la rama, antes de `revisar`.
Excepción: un rojo de «Shellcheck limpio» en GitHub sí cuenta como rojo de la Tarea 3 (directivas), no como hallazgo para
un r3 (crítica ronda 5, objeción 1).

Criterio del coordinador, no del constructor (crítica ronda 5, objeción 2): `ci-github.sh` sobre el SHA final con los
pasos *Shellcheck limpio*, *Suite bats* y *Buscar secretos* en `success`; *Composicion valida* y *Composicion de la
receta de deploy* se informan aparte. Su salida se registra en `verificacion.txt` con `verificar.sh` antes de `revisar`;
sin ese registro no se pide revisión.

## Fuera de alcance

- Pendiente para César (crítica ronda 4, objeción 3; riesgos que ya existían, no se corrigen en este r2): en
  `ci.yml:14`, `fetch-depth: 0` (para que gitleaks vea el historial) y `persist-credentials: false`; el tar de
  gitleaks se baja con `curl | sudo tar` sin verificar checksum (`ci.yml:19-20`); la imagen
  `zricethezav/gitleaks:v8.21.2` va por etiqueta y no por digest (`ci.yml:52`). Son de cadena de suministro.

- Refactorizar los 8 hallazgos BAJO del detector (deuda anotada; ver «Patrones»).
- El ensayo real con Docker (`tests/ensayo-restauracion.sh`): ya registrado en el slug anterior; este r2 no usa Docker.
- Los 5 archivos staged del checkout compartido (residuo de `db412c8~1`): no se tocan; decide César.
- Crear la rama `develop`, publicar, release a `main`, tag o despliegue en Coolify.

## Datos de cliente: no

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus (1-3 previas, 4 y 5 en esta tanda). La ronda 5 dejó dos objeciones, ambas corregidas aquí
sin otra ronda (`ARQ_CRITICA_PLAN=0`):

1. Shellcheck 0.9.x del runner no comprobable en local: se elige la opción (b); un rojo de «Shellcheck limpio» en GitHub
   cuenta como rojo de la Tarea 3, y se quitó la afirmación no comprobada. Menor: el CI lo detecta y vuelve al constructor.
2. Faltaba un criterio explícito de CI en GitHub: agregado como criterio del coordinador, registrado antes de `revisar`.
   Menor: es del paso de publicación, no de la construcción.

Ninguna queda abierta ni es de seguridad.

PLAN_LISTO
