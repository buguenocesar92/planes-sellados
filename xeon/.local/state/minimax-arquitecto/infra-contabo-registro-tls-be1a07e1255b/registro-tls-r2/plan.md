# Plan registro-tls-r2: merge de la base en feature/registro-tls para destrabar el PR #80 (CONFLICTING, el CI no corre)

> **r2 (4-dic):** el PR #80 (`feature/registro-tls` → `feature/hefesto-desplegar`) está `CONFLICTING`: la rama quedó
> detrás de la base (merge-base `2c24f92`; la base está en `637d5b2`), y con conflicto GitHub no arma la referencia de
> fusión, así que el CI («Tests (bats)», «Lint (yamllint, ansible-lint, shellcheck)», «Secretos (gitleaks)») no corre.
> r2 es **un merge de `637d5b2` en `feature/registro-tls`** (nunca rebase ni force push) con la resolución del único
> conflicto. Nada más cambia.
> - **Conflictos, calculados el 4-dic sin escribir en el árbol** (`git -c core.fsmonitor=false merge-tree --write-tree
>   --name-only HEAD origin/feature/hefesto-desplegar`, sale 1, árbol `942bb87`): **uno solo**,
>   `tests/hefesto-islas.bats` (dos trozos, líneas 164-184 del árbol fusionado). Se auto-fusionan sin conflicto
>   `docs/islas-portal-corte-ejemplo.yml`, `docs/islas-portal-preparacion-ejemplo.yml` e `islas/portal.yml`. La lista
>   «probable» del encargo (README, Makefile, `roles/islas/**`, `islas/control.yml`, `tests/islas.bats`,
>   `secretos-prueba.json`…) no entra en conflicto: la base no tocó esos archivos desde `2c24f92`.
> - **Sin red:** se fusiona el sha `637d5b2299fb758d2dc0228ee310818e0aac0fcb`, que ya está en el repo local y es la
>   punta de `origin/feature/hefesto-desplegar` (comprobada con `git ls-remote` el 4-dic); no hace falta `git fetch`.
>   **Antes de sellar, el arquitecto comprueba que la punta remota sigue en `637d5b2`**
>   (`git ls-remote origin feature/hefesto-desplegar`); si se movió (p. ej. entró #76), se rehace este plan con la punta
>   nueva (la lista de conflictos puede cambiar).
> - **Base de revisión: `637d5b2`** (no el `d3be221` del `base.txt` de `registro-tls`). Motivo: tras el merge,
>   `git diff d3be221 HEAD` mostraría como del carril los commits de la base (incluido
>   `group_vars/contabo/secretos.sops.yaml` y `tests/multi-servidor.bats`); `git diff 637d5b2 HEAD` es exactamente el
>   carril entero (Tareas 1-4 de `registro-tls` más esta resolución), porque el merge contiene a `637d5b2`. El
>   arquitecto sella y deja `637d5b2299fb758d2dc0228ee310818e0aac0fcb` en el `base.txt` de `registro-tls-r2`.
> - **HEAD esperado al empezar:** `d0bc7b7d85198221ee1217c6d77647514f3fb4f4`, rama `feature/registro-tls`.
> - **Decisiones de producto:** ninguna nueva. La resolución conserva las dos decisiones ya tomadas: la excepción
>   `sin_tls` del dorado (plan `registro-tls`, Tarea 4; opción a de César del 1-dic) y `ASISTENTE_APAGADO` del portal
>   (#68, decisión de César del 1-dic, que trajo la base).
> - **Constructor (opción B, 4-dic):** `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-registro-tls registro-tls-r2`.
>   No hay bloques `codigo`: la resolución es de texto exacto y la escribe un bloque shell con python determinista que
>   comprueba que cada trozo en conflicto es exactamente el esperado (si no, sale 1 y para). Las esperas de
>   carga-segura, los timeouts y el bloqueo.md que las reglas piden «al constructor» los cumple el guion.
> - **Commit: excepción a `--only`.** El commit de un merge no admite `git commit --only -- <rutas>` (git lo rechaza:
>   un merge lleva el árbol fusionado entero, no un subconjunto). Se usa
>   `git -c core.fsmonitor=false commit -m "<msg>"` sin rutas y sin desactivar hooks (el pre-commit de gitleaks corre
>   sobre todo lo staged). Para que no se cuele nada ajeno, el guion comprueba antes de commitear que: no hay
>   conflictos sin resolver, no hay cambios sin stage ni archivos sin seguimiento fuera de `.superpowers/`, y lo staged
>   respecto de HEAD es exactamente la lista de archivos que cambió la base desde `2c24f92`.

> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En
> local solo los tests puntuales del archivo en conflicto y de los que leen lo auto-fusionado, por carga-segura; la
> suite completa y los linters del repo entero los corre el CI del PR, que es la evidencia del final.

Repo: infra-contabo (Hefesto, org `Hefesto-spa`, cuenta personal `buguenocesar92`). Worktree
`/home/cesar/ai-worktrees/infra-contabo-registro-tls`. Nada de Graneros.

## Diagnóstico

1. **`tests/hefesto-islas.bats`, test «migración: islas_lista después (islas-lista y Ansible) es estructuralmente
   igual a la de a318168»** (líneas 157-201 tras el merge). Los dos lados tocaron las mismas líneas:
   - **carril** (`260440c`): define `sin_tls` (quita de la lista de hoy `env.REGISTRY_SSLMODE`,
     `env.REGISTRY_SSLROOTCERT` y `secretos_archivos.app` del portal, y `secretos_archivos.db` y `docker_pool` de
     control) y compara `"$L" | jq -cS "$sin_tls"` y `jq -cS "$sin_tls" <<<"$output"` contra el fixture;
   - **base** (`637d5b2`): define `esperada` (el fixture más `ASISTENTE_APAGADO: "true"` en el portal; esas líneas
     158-161 se auto-fusionan) y compara `"$L" | jq -cS .` y `jq -cS . <<<"$output"` contra `"$esperada"`.
   **Regla de resolución (ambos lados):** se aplica `sin_tls` a la lista de hoy y se compara contra `esperada`. Trozo 1:
   el comentario y el `local sin_tls=…` del carril, y la comparación
   `[ "$("$L" | jq -cS "$sin_tls")" = "$esperada" ] || { diff <("$L" | jq -S "$sin_tls") <(jq -S . <<<"$esperada"); false; }`.
   Trozo 2: `[ "$(jq -cS "$sin_tls" <<<"$output")" = "$esperada" ]`. El comentario del carril («Única excepción…
   con a318168») pasa a «Además… con la esperada», porque ahora hay dos excepciones.
   **Comprobado en seco el 4-dic** sobre el árbol fusionado `942bb87`: `INFRA_REPO=<árbol> scripts/hefesto-islas-lista.py
   | jq -cS "$sin_tls"` es idéntico a `esperada`.
2. **Auto-fusionados** (`islas/portal.yml`, los dos `docs/islas-portal-*-ejemplo.yml`): la base agregó
   `ASISTENTE_APAGADO` en `env` y el carril las dos variables TLS y `secretos_archivos.app`; trozos distintos, sin
   conflicto. Los tests que los leen (`tests/isla-portal-tunel.bats`, `tests/registro-tls-islas.bats`) se corren en
   verde antes del commit, y yamllint sobre los tres.
3. **Lo demás que trae la base** (`group_vars/contabo/secretos.sops.yaml`, `tests/multi-servidor.bats`) no lo toca el
   carril; entra tal cual. Lo prueba el CI.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Es la resolución de un conflicto de merge en un test.

## Reglas para el constructor

Las de `registro-tls` («Reglas del constructor» y «Límites del constructor»), con este slug, salvo los commits (ver
cabecera: el merge es la excepción a `--only`). Además:
- No editar ningún archivo fuera de `tests/hefesto-islas.bats`, y en ese solo los dos trozos en conflicto.
- Nada de `git rebase`, `git push`, `--force`, `git fetch`, `git reset`, `git checkout -- .` ni `git stash`.
- Sin red, sin docker, sin `gh`, sin `make verificar|apply|check`, sin `VIA=`, sin ssh.

## Límites del constructor

- **Motor de pruebas: bats y yamllint**, cada comando envuelto UNA vez en `~/bin/carga-segura`. Nunca
  `CARGA_MAX_TRABAJOS` ni `CARGA_MAX`.
- **Prohibido** inspeccionar contenedores o procesos ajenos; no hay `## Docker permitido`.
- **Prohibido** leer `.env`, descifrar el sops real, `~/.config/sops/age/*`, tokens o llaves.
- **Prohibido editar `verificacion.txt` a mano**; solo `verificar.sh registro-tls-r2 …` lo escribe. Con un bloque
  VERIFICAR abierto: no tocarlo, `bloqueo.md` y parar.
- **Prohibido** `gh pr checks`, `gh run` y el final remoto (lo corre el arquitecto).
- **Salida por bloqueo:** `.superpowers/minimax/registro-tls-r2/bloqueo.md` sin commitearlo; con la opción B lo
  escribe `construir-b.py` cuando un bloque sale distinto de 0. **Si un bloque falla con el merge a medias**
  (`MERGE_HEAD` presente), el arquitecto decide entre corregir y reanudar con `--desde` o `git merge --abort` y
  relanzar desde el bloque 1.

## Tarea 1: merge de `637d5b2` con la resolución de `tests/hefesto-islas.bats`

1. `git -c core.fsmonitor=false merge --no-ff --no-commit 637d5b2299fb758d2dc0228ee310818e0aac0fcb`: debe fallar
   por conflicto (si sale limpio, `git merge --abort` y bloqueo: el plan ya no describe la realidad).
2. Lista exacta de archivos en conflicto (`git diff --name-only --diff-filter=U`): `tests/hefesto-islas.bats`. Si
   difiere, `git merge --abort` y bloqueo.
3. Rojo: el archivo en conflicto no corre (marcas de conflicto = error de sintaxis de bash en bats).
4. Resolución determinista de los dos trozos (Diagnóstico 1), `git add tests/hefesto-islas.bats`, sin marcas de
   conflicto en lo staged, `git diff --cached --check` limpio en ese archivo.
5. Verdes:

```bash
bash $S/verificar.sh registro-tls-r2 1 --rojo '~/bin/carga-segura registro-tls-r2-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/hefesto-islas.bats'
bash $S/verificar.sh registro-tls-r2 1 '~/bin/carga-segura registro-tls-r2-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/hefesto-islas.bats'
bash $S/verificar.sh registro-tls-r2 1 '~/bin/carga-segura registro-tls-r2-t1b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/isla-portal-tunel.bats'
bash $S/verificar.sh registro-tls-r2 1 '~/bin/carga-segura registro-tls-r2-t1c -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/registro-tls-islas.bats'
bash $S/verificar.sh registro-tls-r2 1 '~/bin/carga-segura registro-tls-r2-t1d -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s islas/portal.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml'
bash $S/verificar.sh registro-tls-r2 1 '~/bin/carga-segura registro-tls-r2-t1e -- bash -c "test \$(grep -lF ASISTENTE_APAGADO islas/portal.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml | wc -l) -eq 3"'
```

6. Commit del merge (excepción a `--only`, ver cabecera):
   `git -c core.fsmonitor=false commit -m "merge: trae feature/hefesto-desplegar (637d5b2) a registro-tls; el dorado de la migración aplica la excepción del TLS y compara contra la esperada con ASISTENTE_APAGADO"`.
   Después: padres `d0bc7b7` y `637d5b2`, sin `MERGE_HEAD`, árbol limpio.

## Final

```
bash $S/verificar.sh registro-tls-r2 final '~/bin/carga-segura registro-tls-r2-final -- red-team-fuzzer .'
bash $S/verificar.sh registro-tls-r2 final '~/bin/carga-segura registro-tls-r2-final -- universal-pattern-detector --with-semgrep .'
```

- El guion solo corre estos dos comandos locales (envueltos en carga-segura), nunca `gh`.
- `t1e` prueba que el merge trajo el cambio de la base (`ASISTENTE_APAGADO: "true"` en el portal y en sus dos
  ejemplos: 0 coincidencias en `d0bc7b7`, 1 en cada archivo de `637d5b2`); el comando exige que los tres archivos lo contengan (`grep -lF … | wc -l` = 3).
- La suite bats completa, `yamllint -s .`, ansible-lint, shellcheck y gitleaks del repo entero los corre el CI del PR.

### Final remoto (solo el arquitecto)

Después de empujar la rama (push normal, sin force; lo hace el arquitecto/coordinador, no el guion):

```
bash $S/verificar.sh registro-tls-r2 final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
```

Los tres jobs de `ci.yml` son obligatorios y deben quedar en `pass` por nombre exacto (regla de dev-8e del 3-dic).
**Avisos:** (1) es la primera vez que el CI corre sobre este carril fusionado con la base de hoy: si aparece un
fallo propio del carril que hoy no se ve (no había CI), va a un r3. (2) Precondición: #76 fusionado en
`feature/hefesto-desplegar`. Antes, «Tests (bats)» queda en rojo por el `not ok 584` de la base y el plan NO se cierra.
Tras fusionar #76 el arquitecto cierra y reabre el PR o empuja (un `gh run rerun` reusa la referencia de fusión vieja), y
recién entonces corre este final. El plan solo se cierra con los tres jobs en `pass`.

## Guion del ejecutor (opción B)

Lo corre `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-registro-tls registro-tls-r2`.

```guion tarea=0 fase=shell
make hooks
test "$(git config --get core.hooksPath)" = .githooks
test "$(git rev-parse --abbrev-ref HEAD)" = feature/registro-tls
if [ "$(git rev-parse HEAD)" != d0bc7b7d85198221ee1217c6d77647514f3fb4f4 ]; then
  echo "HEAD no es d0bc7b7 (otra sesión lo movió):"
  git log --oneline -5
  exit 1
fi
if git rev-parse -q --verify MERGE_HEAD >/dev/null; then
  echo "hay un merge a medias"
  exit 1
fi
git cat-file -e '637d5b2299fb758d2dc0228ee310818e0aac0fcb^{commit}'
test "$(git merge-base HEAD 637d5b2299fb758d2dc0228ee310818e0aac0fcb)" = 2c24f92aabfae4f65bdb5cc7ec35673a229c5d64
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
# no reanudable: si falla después del merge, `git merge --abort` a mano y relanzar desde este bloque.
if git -c core.fsmonitor=false merge --no-ff --no-commit 637d5b2299fb758d2dc0228ee310818e0aac0fcb; then
  git -c core.fsmonitor=false merge --abort
  echo "el merge salió sin conflictos: se esperaba tests/hefesto-islas.bats; rehacer el plan"
  exit 1
fi
git rev-parse -q --verify MERGE_HEAD >/dev/null
conflictos=$(git diff --name-only --diff-filter=U | LC_ALL=C sort | tr '\n' ' ')
if [ "$conflictos" != "tests/hefesto-islas.bats " ]; then
  echo "conflictos distintos de los esperados: $conflictos"
  git -c core.fsmonitor=false merge --abort
  exit 1
fi
~/bin/carga-segura registro-tls-r2-espera -- true
bash $S/verificar.sh registro-tls-r2 1 --rojo '~/bin/carga-segura registro-tls-r2-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/hefesto-islas.bats'
```

```guion tarea=1 fase=shell
python3 - <<'PY'
import re
import sys

ruta = "tests/hefesto-islas.bats"
TROZO = re.compile(
    r"^<<<<<<< [^\n]*\n(.*?)(?:^\|\|\|\|\|\|\| [^\n]*\n.*?)?^=======\n(.*?)^>>>>>>> [^\n]*\n", re.M | re.S
)
SIN_TLS = (
    "  local sin_tls='map(if .slug == \"portal\" then del(.env.REGISTRY_SSLMODE, .env.REGISTRY_SSLROOTCERT, .secretos_archivos.app)\n"
    "    elif .slug == \"control\" then del(.secretos_archivos.db, .docker_pool) else . end\n"
    "    | if .secretos_archivos == {} then del(.secretos_archivos) else . end)'\n"
)
NUESTRO = [
    "  # Única excepción: lo que el plan registro-tls sumó a portal y control (TLS verify-full del registro, el pool de redes\n"
    "  # de control); se quita de la lista de hoy para comparar el resto campo por campo con a318168.\n"
    + SIN_TLS
    + "  [ \"$(\"$L\" | jq -cS \"$sin_tls\")\" = \"$(jq -cS . \"$fx\")\" ] || { diff <(\"$L\" | jq -S \"$sin_tls\") <(jq -S . \"$fx\"); false; }\n",
    "  [ \"$(jq -cS \"$sin_tls\" <<<\"$output\")\" = \"$(jq -cS . \"$fx\")\" ]\n",
]
DE_LA_BASE = [
    "  [ \"$(\"$L\" | jq -cS .)\" = \"$esperada\" ] || { diff <(\"$L\" | jq -S .) <(jq -S . <<<\"$esperada\"); false; }\n",
    "  [ \"$(jq -cS . <<<\"$output\")\" = \"$esperada\" ]\n",
]
RESUELTO = [
    "  # Además, lo que el plan registro-tls sumó a portal y control (TLS verify-full del registro, el pool de redes de\n"
    "  # control) se quita de la lista de hoy para comparar el resto campo por campo con la esperada.\n"
    + SIN_TLS
    + "  [ \"$(\"$L\" | jq -cS \"$sin_tls\")\" = \"$esperada\" ] || { diff <(\"$L\" | jq -S \"$sin_tls\") <(jq -S . <<<\"$esperada\"); false; }\n",
    "  [ \"$(jq -cS \"$sin_tls\" <<<\"$output\")\" = \"$esperada\" ]\n",
]
t = open(ruta, encoding="utf-8").read()
trozos = list(TROZO.finditer(t))
if not trozos and RESUELTO[0] in t and RESUELTO[1] in t:
    sys.exit(0)  # ya resuelto (reanudación)
if len(trozos) != 2:
    sys.exit(f"{ruta}: se esperaban 2 trozos en conflicto y hay {len(trozos)}")
for k, m in enumerate(trozos):
    if m.group(1) != NUESTRO[k] or m.group(2) != DE_LA_BASE[k]:
        sys.exit(f"{ruta}: el trozo {k + 1} no es el esperado:\n{m.group(0)}")
for k in (1, 0):
    m = trozos[k]
    t = t[: m.start()] + RESUELTO[k] + t[m.end():]
open(ruta, "w", encoding="utf-8").write(t)
PY
if grep -nE '^(<<<<<<<|>>>>>>>|\|\|\|\|\|\|\|)( |$)|^=======$' tests/hefesto-islas.bats; then
  echo "quedan marcas de conflicto"
  exit 1
fi
grep -qF '[ "$(jq -cS "$sin_tls" <<<"$output")" = "$esperada" ]' tests/hefesto-islas.bats
git add -- tests/hefesto-islas.bats
test -z "$(git diff --name-only --diff-filter=U)"
git diff --cached --check HEAD -- tests/hefesto-islas.bats
if git diff --cached --name-only HEAD | xargs grep -nE '^(<<<<<<<|>>>>>>>|\|\|\|\|\|\|\|)( |$)|^=======$'; then
  echo "quedan marcas de conflicto en lo staged"
  exit 1
fi
```

```guion tarea=1 fase=shell
~/bin/carga-segura registro-tls-r2-espera -- true
bash $S/verificar.sh registro-tls-r2 1 '~/bin/carga-segura registro-tls-r2-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/hefesto-islas.bats'
~/bin/carga-segura registro-tls-r2-espera -- true
bash $S/verificar.sh registro-tls-r2 1 '~/bin/carga-segura registro-tls-r2-t1b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/isla-portal-tunel.bats'
~/bin/carga-segura registro-tls-r2-espera -- true
bash $S/verificar.sh registro-tls-r2 1 '~/bin/carga-segura registro-tls-r2-t1c -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/registro-tls-islas.bats'
~/bin/carga-segura registro-tls-r2-espera -- true
bash $S/verificar.sh registro-tls-r2 1 '~/bin/carga-segura registro-tls-r2-t1d -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s islas/portal.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml'
~/bin/carga-segura registro-tls-r2-espera -- true
bash $S/verificar.sh registro-tls-r2 1 '~/bin/carga-segura registro-tls-r2-t1e -- bash -c "test \$(grep -lF ASISTENTE_APAGADO islas/portal.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml | wc -l) -eq 3"'
```

```guion tarea=1 fase=shell
# Commit del merge: excepción a --only (un merge lleva el árbol fusionado entero); estas comprobaciones lo acotan.
git rev-parse -q --verify MERGE_HEAD >/dev/null
test "$(git rev-parse MERGE_HEAD)" = 637d5b2299fb758d2dc0228ee310818e0aac0fcb
test -z "$(git diff --name-only --diff-filter=U)"
test -z "$(git diff --name-only)"
test -z "$(git ls-files --others --exclude-standard -- . ':!.superpowers')"
test "$(git diff --cached --name-only HEAD | LC_ALL=C sort)" = "$(git diff --name-only 2c24f92 637d5b2 | LC_ALL=C sort)"
git -c core.fsmonitor=false commit -m "merge: trae feature/hefesto-desplegar (637d5b2) a registro-tls; el dorado de la migración aplica la excepción del TLS y compara contra la esperada con ASISTENTE_APAGADO"
test "$(git rev-parse HEAD^1)" = d0bc7b7d85198221ee1217c6d77647514f3fb4f4
test "$(git rev-parse HEAD^2)" = 637d5b2299fb758d2dc0228ee310818e0aac0fcb
if git rev-parse -q --verify MERGE_HEAD >/dev/null; then
  echo "MERGE_HEAD sigue presente tras el commit"
  exit 1
fi
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=final fase=shell
~/bin/carga-segura registro-tls-r2-espera -- true
bash $S/verificar.sh registro-tls-r2 final '~/bin/carga-segura registro-tls-r2-final -- red-team-fuzzer .'
~/bin/carga-segura registro-tls-r2-espera -- true
bash $S/verificar.sh registro-tls-r2 final '~/bin/carga-segura registro-tls-r2-final -- universal-pattern-detector --with-semgrep .'
test "$(git rev-list --count --first-parent d0bc7b7d85198221ee1217c6d77647514f3fb4f4..HEAD)" = 1
test -z "$(git status --short -- . ':!.superpowers')"
```

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Codex en solo lectura en `minimax/registro-tls-r2/critica-codex-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de registro-tls-r2 (2026-12-04 02:12, codex exec read-only; excepción Brain 4-dic: agy sin sesión)
>
> 1. `.superpowers/minimax/registro-tls-r2/plan.md:109-111`: los verdes `isla-portal-tunel.bats`, `registro-tls-islas.bats` y `yamllint` pasan también antes del merge; no comprueban la presencia de `ASISTENTE_APAGADO`. Corrección exacta: añadir una verificación de ese campo en `islas/portal.yml` y ambos ejemplos, por ejemplo:
>
>    ```bash
>    bash $S/verificar.sh registro-tls-r2 1 '~/bin/carga-segura registro-tls-r2-t1b -- python3 -c "from pathlib import Path; fs=[\"islas/portal.yml\",\"docs/islas-portal-preparacion-ejemplo.yml\",\"docs/islas-portal-corte-ejemplo.yml\"]; assert all(\"ASISTENTE_APAGADO: \\\\\"true\\\\\"\" in Path(f).read_text() for f in fs)"'
>    ```
>
> 2. `.superpowers/minimax/registro-tls-r2/plan.md:121-122`: `universal-pattern-detector` no analiza YAML ni Bats, y excluye `tests/`; por tanto no inspecciona los archivos que cambia este merge y puede quedar verde sin la resolución. Corrección exacta: cambiarlo por `universal-pattern-detector --with-semgrep --todo .`.
>
> 3. `.superpowers/minimax/registro-tls-r2/plan.md:136-139`: se exige que los tres jobs estén en `pass`, pero el propio plan afirma que `Tests (bats)` seguirá rojo por `not ok 584` hasta que entre #76; el bloque remoto no puede completar ahora. Corrección exacta: exigir los tres `pass` solo después de que #76 entre en `feature/hefesto-desplegar`, y declarar r2 incompleto para el cierre remoto mientras tanto.
>
> VEREDICTO: OBJECIONES

Respuesta del arquitecto: 1 incorporada: verde t1e exige ASISTENTE_APAGADO en los tres archivos (grep -lF | wc -l = 3; base 0, tras el merge 3). 2 no incorporada: los escáneres estáticos del diff son el requisito transversal y no prueban corrección de YAML ni Bats; eso lo cubren yamllint, ansible-lint, shellcheck y bats en los tres jobs exigidos del final remoto. --todo analizaría el repo completo y bloquearía por hallazgos ajenos al carril. 3 incorporada: precondición #76 (cerrar y reabrir el PR, no rerun; el plan cierra solo con los 3 jobs en pass).

## Fuera de alcance

- Cualquier cambio de comportamiento del carril (TLS, `registro-tls.sh`, validaciones): r2 solo fusiona.
- `not ok 584` de «Tests (bats)»: es de la base y lo arregla el PR #76.
- Fallos de CI propios del carril que aparezcan al correr por primera vez sobre la base de hoy: van a un r3.
- Push (normal, sin force), `gh pr checks` (final remoto del arquitecto), `make apply`, producción, sops reales.
- El conflicto futuro con `registro-panel-reader` (#81) en `tests/hefesto-islas.bats:158-167` e `islas/portal.yml`
  cuando ambos PR entren a la base: lo resuelve el segundo que entre.

## Datos de cliente: no

Plan de infraestructura (Ansible, bats, CI): no contiene ni maneja datos de clientes; secretos solo por nombre de variable.

PLAN_LISTO
