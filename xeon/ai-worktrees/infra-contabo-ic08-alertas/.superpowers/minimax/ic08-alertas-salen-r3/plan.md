# Plan ic08-alertas-salen-r3: el CI del PR #78 en verde (plan rastreado bajo `.superpowers/`)

> **r3 (4-dic):** el PR #78 (`bugfix/ic08-alertas-salen` → `main`, HEAD `ae436a1`) tiene el job «Tests (bats)» en
> `fail` (run 47260596573, paso `make test`): `not ok 576 ningún archivo rastreado calza con los patrones ignorados`
> (`tests/gitignore.bats:29-33`, la aserción `[ -z "$output" ]` de la línea 32). «Lint (yamllint, ansible-lint,
> shellcheck)» y «Secretos (gitleaks)» están en `pass`. Causa: el carril commiteó su plan bajo `.superpowers/`, que
> `.gitignore:12` ignora.
> - **Base de revisión:** `9c9906294b967822e8c31bba1b75111f44d21a56` (la del `base.txt` de `ic08-alertas-salen-r2`,
>   anterior al trabajo del carril), para que `revisar` vea el carril entero. El arquitecto sella y deja esa base en el
>   `base.txt` del estado de `ic08-alertas-salen-r3`.
> - **HEAD esperado al empezar:** `ae436a1`. Al cerrar: `ae436a1` + 1 commit (Tarea 1).
> - **Constructor (opción B, 4-dic):** `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-ic08-alertas ic08-alertas-salen-r3`
>   (Codex en sandbox escribe, el script verifica y commitea; nunca MiniMax). Sin bloques `codigo`.
> - **Con la opción B** las reglas para el «constructor» (espera de carga-segura, timeouts, bloqueo.md y PARAR, HEAD y
>   bloque VERIFICAR abierto) las cumple el guion y `construir-b.py`. Las reglas siguen vigentes.
> - Sin decisión de producto: solo saca un archivo del índice; queda en disco.

Repo `infra-contabo` (Hefesto, org `Hefesto-spa`). Worktree `/home/cesar/ai-worktrees/infra-contabo-ic08-alertas`,
rama `bugfix/ic08-alertas-salen`, PR #78 con base `main`.

## Trabajo ya implementado (no se reescribe)

Tareas 1–3 de `ic08-alertas-salen-r2` (plan en `.superpowers/minimax/ic08-alertas-salen-r2/plan.md` y en el estado
del arquitecto): `39dd986`, `2fe56e6`, `ae436a1`. Este plan no toca nada de eso.

## Diagnóstico

- `git -C /home/cesar/ai-worktrees/infra-contabo-ic08-alertas ls-files .superpowers` lista exactamente una ruta:
  `.superpowers/minimax/ic08-alertas-salen/plan.md`, que entró con los commits de plan `1a26c4d` y `9c99062` (anteriores
  a la base de revisión, pero dentro del PR porque la rama sale de `3f3bf55`).
- `.gitignore:12` ignora `.superpowers/`; `tests/gitignore.bats:30` corre
  `git -c core.excludesFile=/dev/null ls-files -ci --exclude-standard` y exige salida vacía (`:32`). Esa ruta la hace
  fallar. Lee el ÍNDICE, así que basta con sacarla del índice (no hace falta borrarla del disco).
- Precedente en el mismo repo: `54adf8c` (carril ic02) y `b5bec62` (carril ic09), «chore: retira los planes de
  .superpowers del índice (está ignorado; lo exige tests/gitignore.bats)».
- **Commit sin `--only` (excepción explicada):** `git commit --only -- <ruta>` vuelve a tomar la ruta del árbol de
  trabajo (para cada ruta del pathspec que existe en disco, `git commit --only` la agrega al índice temporal y al real),
  así que con el archivo en disco desharía el `git rm --cached` y no registraría el retiro. Por eso el commit va sin
  rutas, y justo antes el guion exige que lo staged sea **exactamente** `D	.superpowers/minimax/ic08-alertas-salen/plan.md`
  (el índice es compartido: si otra sesión dejó algo staged, el guion para en vez de commitearlo).

## Patrones de diseño (Refactoring Guru)

No amerita patrón: es un cambio del índice de git, sin código.

## Tarea 1: sacar el plan del índice (queda en disco)

1. Rojo (reproduce el fallo del CI):
   `bash $S/verificar.sh ic08-alertas-salen-r3 1 --rojo '~/bin/carga-segura ic08-alertas-salen-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/gitignore.bats'`
   Debe fallar solo la prueba 3 («ningún archivo rastreado calza con los patrones ignorados»).
2. `git rm --cached -q -- .superpowers/minimax/ic08-alertas-salen/plan.md` (el archivo sigue en disco).
3. Verde:
   `bash $S/verificar.sh ic08-alertas-salen-r3 1 '~/bin/carga-segura ic08-alertas-salen-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/gitignore.bats'`
4. Commit (sin rutas; ver Diagnóstico), con lo staged comprobado justo antes:
   `git -c core.fsmonitor=false commit -m "chore: retira el plan de .superpowers del índice (está ignorado; lo exige tests/gitignore.bats)"`
5. Después: `git ls-files .superpowers` vacío y el archivo todavía en disco.

## Final

```
bash $S/verificar.sh ic08-alertas-salen-r3 final '~/bin/carga-segura ic08-alertas-salen-r3-final -- red-team-fuzzer .'
bash $S/verificar.sh ic08-alertas-salen-r3 final '~/bin/carga-segura ic08-alertas-salen-r3-final -- universal-pattern-detector --with-semgrep .'
```

La suite bats completa, los linters y gitleaks los corre el CI del PR.

### Final remoto (solo el arquitecto)

Lo corre el arquitecto después de empujar la rama. **El guion del ejecutor no lo corre**:

```
bash $S/verificar.sh ic08-alertas-salen-r3 final 'P=78 && gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
```

Los tres jobs de `ci.yml` son obligatorios y deben quedar en `pass` por nombre exacto: «skipping» no vale.

## Límites del constructor

- Motor: bats, envuelto en `~/bin/carga-segura`. Nunca `CARGA_MAX_TRABAJOS` ni `CARGA_MAX`.
- (a) Prohibido docker y toda inspección de contenedores o procesos ajenos. No hay `## Docker permitido`.
- (b) Prohibido leer `.env`, sops, tokens o llaves; nada contra servidores.
- (c) Prohibido editar `verificacion.txt` a mano. (d) Bloque VERIFICAR abierto: bloqueo.md y parar.
- (e) Prohibido `gh`, push y el final remoto.
- Nunca `git add -f` bajo `.superpowers/` ni borrar del disco el plan que se saca del índice.

## Guion del ejecutor (opción B)

Lo corre `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-ic08-alertas ic08-alertas-salen-r3`.
Sin bloques `codigo`.

```guion tarea=0 fase=shell
make hooks && test "$(git config --get core.hooksPath)" = .githooks || exit 1
if [ "$(git rev-parse HEAD)" != "$(git rev-parse ae436a1)" ]; then
  echo "HEAD no es ae436a1 (otra sesión lo movió):"
  git log --oneline -5
  exit 1
fi
test -z "$(git status --short -- . ':!.superpowers')"
test "$(git ls-files .superpowers)" = .superpowers/minimax/ic08-alertas-salen/plan.md
test -z "$(git diff --cached --name-only)"
```

```guion tarea=1 fase=shell
~/bin/carga-segura ic08-alertas-salen-r3-espera -- true
bash $S/verificar.sh ic08-alertas-salen-r3 1 --rojo '~/bin/carga-segura ic08-alertas-salen-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/gitignore.bats'
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
otras=$(printf '%s\n' "$b" | awk '/^not ok [12] /{c++} END{print c+0}')
if [[ $b != *"not ok 3 "* || $otras != 0 ]]; then
  printf '%s\n' "- Tarea 1, rojo t1: no falló solo la prueba 3 de gitignore.bats (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
  exit 1
fi
```

```guion tarea=1 fase=shell
# no reanudable: si para después del git rm --cached, comprobar a mano `git diff --cached --name-status` y reanudar con --desde en el bloque siguiente.
git rm --cached -q -- .superpowers/minimax/ic08-alertas-salen/plan.md
test -f .superpowers/minimax/ic08-alertas-salen/plan.md
test "$(git diff --cached --name-status)" = "$(printf 'D\t.superpowers/minimax/ic08-alertas-salen/plan.md')"
~/bin/carga-segura ic08-alertas-salen-r3-espera -- true
bash $S/verificar.sh ic08-alertas-salen-r3 1 '~/bin/carga-segura ic08-alertas-salen-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/gitignore.bats'
```

```guion tarea=1 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
test "$(git diff --cached --name-status)" = "$(printf 'D\t.superpowers/minimax/ic08-alertas-salen/plan.md')"
git -c core.fsmonitor=false commit -m "chore: retira el plan de .superpowers del índice (está ignorado; lo exige tests/gitignore.bats)"
test -z "$(git ls-files .superpowers)"
test -f .superpowers/minimax/ic08-alertas-salen/plan.md
test -z "$(git diff --cached --name-only)"
```

```guion tarea=final fase=shell
~/bin/carga-segura ic08-alertas-salen-r3-espera -- true
bash $S/verificar.sh ic08-alertas-salen-r3 final '~/bin/carga-segura ic08-alertas-salen-r3-final -- red-team-fuzzer .'
~/bin/carga-segura ic08-alertas-salen-r3-espera -- true
bash $S/verificar.sh ic08-alertas-salen-r3 final '~/bin/carga-segura ic08-alertas-salen-r3-final -- universal-pattern-detector --with-semgrep .'
```

```guion tarea=final fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
test "$(git rev-list --count ae436a1..HEAD)" = 1
test -z "$(git ls-files .superpowers)"
```

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Codex en solo lectura en `minimax/ic08-alertas-salen-r3/critica-codex-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de ic08-alertas-salen-r3 (2026-12-04 02:10, codex exec read-only; excepción Brain 4-dic: agy sin sesión)
>
> 1. `.superpowers/minimax/ic08-alertas-salen-r3/plan.md:108-110`: si el rojo falla por una causa distinta, solo escribe `reporte.md` y continúa. Corrección exacta: añadir `exit 1` después del `printf`, para que `construir-b.py` bloquee y pare.
>
> 2. `.superpowers/minimax/ic08-alertas-salen-r3/plan.md:10-12`: `construir-b.py` busca un plan sellado en estado, pero no existe `ic08-alertas-salen-r3/plan.md`; la invocación termina antes de ejecutar bloques. Corrección exacta: sellar previamente el plan en `/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ic08-alertas-97715c384983/ic08-alertas-salen-r3/plan.md` y crear allí `base.txt` con `9c9906294b967822e8c31bba1b75111f44d21a56`.
>
> VEREDICTO: OBJECIONES

Respuesta del arquitecto: 1 incorporada: el rojo con otra causa ahora hace exit 1 tras anotarlo. 2: La objeción de «plan sin sellar» es falso positivo: el arquitecto sella después de la crítica.

## Fuera de alcance

- Borrar del disco el plan o cualquier archivo de `.superpowers/`.
- Cualquier cambio de código del carril IC-08 (Tareas 1–3 de r2 ya implementadas) y encender el envío real.
- Push, PR y merge.

## Datos de cliente: no

Plan de infraestructura (Ansible, bats, CI): no contiene ni maneja datos de clientes; secretos solo por nombre de variable.

PLAN_LISTO
