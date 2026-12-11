# Plan registro-panel-reader-r3: CI del PR #81 en verde (yamllint, dorados de migración y ejemplos del portal, relleno de secretos del test de etapas)

> **r3 (4-dic):** el CI del PR #81 (`feature/registro-panel-reader` → `feature/hefesto-desplegar`) falló en dos jobs.
> El CI corre sobre la referencia de fusión del PR, es decir, el carril (HEAD `8ba4124`) fusionado con la base de hoy
> (`637d5b2`, que trae `ASISTENTE_APAGADO` del portal y el dorado `esperada` de `tests/hefesto-islas.bats`).
> - **Lint (yamllint, ansible-lint, shellcheck):** `./islas/control.yml 29:121 (155 > 120)` y
>   `./roles/islas/tasks/validar.yml 657:121 (123 > 120)` (`line-length`, `.yamllint`: `max: 120`).
> - **Tests (bats):** `not ok 712 migración: islas_lista después (islas-lista y Ansible) es estructuralmente igual a la
>   de a318168` (`tests/hefesto-islas.bats:164` de la base), `not ok 884 etapas: preparación y corte pasan la
>   validación del rol con las demás islas de Contabo` (`tests/isla-portal-tunel.bats:89`), `not ok 886 etapas: la
>   entrada viva, la preparación y el corte solo difieren en los campos de la transición`
>   (`tests/isla-portal-tunel.bats:115`). El `not ok 584` es de la base y lo arregla el PR #76: fuera de alcance.
> - **Merge previo (Tarea 1):** el dorado que hay que tocar (`esperada`, `tests/hefesto-islas.bats:158-167`) solo
>   existe en la base; en HEAD esas líneas son las viejas. Editar la versión de HEAD dejaría el PR en conflicto con la
>   base en esas mismas líneas. Por eso la Tarea 1 fusiona `637d5b2` en la rama (merge `--no-ff`, sin conflictos:
>   `git merge-tree --write-tree HEAD 637d5b2` sale 0, árbol `20f8171`) y el resto se corrige sobre el árbol fusionado,
>   que es el mismo que prueba el CI. Sin red: se fusiona el sha `637d5b2`, que ya está en el repo local (es la punta
>   de `origin/feature/hefesto-desplegar` comprobada con `git ls-remote` el 4-dic). **Antes de sellar, el arquitecto
>   comprueba que la punta remota sigue en `637d5b2`** (`git ls-remote origin feature/hefesto-desplegar`); si se movió
>   (p. ej. entró #76), se rehace este plan con la punta nueva.
> - **Base de revisión: `637d5b2`** (no el `ec0d746` del `base.txt` de r2). Motivo: tras el merge, `git diff ec0d746
>   HEAD` mostraría como si fueran del carril los 9 commits de la base (incluido `group_vars/contabo/secretos.sops.yaml`
>   y `tests/multi-servidor.bats`); `git diff 637d5b2 HEAD` es exactamente el carril entero (Tareas 1 y 2 de r1/r2 más
>   este r3), porque el merge contiene a `637d5b2`. El arquitecto sella y deja `637d5b2299fb758d2dc0228ee310818e0aac0fcb`
>   en el `base.txt` de `registro-panel-reader-r3`.
> - **HEAD esperado al empezar:** `8ba41240bac2dae85fb68d45260f972dda5c51a2`, rama `feature/registro-panel-reader`.
> - **Decisiones de producto:** ninguna nueva. Las claves que entran a los dorados (`REGISTRY_PANEL_USERNAME`,
>   `REGISTRY_PANEL_PASSWORD` del portal y `REGISTRO_PORTAL_PANEL_READER_PASSWORD` de control) son las que fijó la
>   Tarea 1 de r1/r2 (secreto opcional, decisión del coordinador del 1-dic); r3 solo hace que los tests las conozcan.
> - **Constructor (opción B, 4-dic):** `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-panel-reader registro-panel-reader-r3`
>   (el script corre los bloques del «Guion del ejecutor»; no hay bloques `codigo`: todos los cambios son de texto
>   exacto y los escriben bloques shell deterministas; nunca MiniMax). Las esperas de carga-segura, los timeouts y el
>   bloqueo.md que las reglas de abajo piden «al constructor» los cumple el guion y `construir-b.py`.
> - **Commits:** `git -c core.fsmonitor=false commit --only -m "<msg>" -- <rutas>`, sin desactivar hooks. **Excepción:
>   el commit de merge de la Tarea 1** lo crea `git merge --no-ff -m …` (un merge no admite `--only`: el commit lleva
>   el árbol fusionado entero); el guion comprueba antes y después que no entra nada fuera de lo que trae la base.

> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En
> local solo los tests puntuales de cada tarea, por carga-segura; la suite completa y los linters del repo entero los
> corre el CI del PR, que es la evidencia del final.

Repo: infra-contabo (Hefesto, org `Hefesto-spa`, cuenta personal `buguenocesar92`). Worktree
`/home/cesar/ai-worktrees/infra-contabo-panel-reader`. Nada de Graneros.

## Diagnóstico

1. **yamllint, `islas/control.yml:29`** (155 caracteres): el comentario de una línea que r1 agregó sobre
   `REGISTRO_PORTAL_PANEL_READER_PASSWORD` («# Rol portal_panel_reader del registro (lo crea la migración
   0022_portal_panel_reader.sql de hefesto-registro; `init` le fija la clave; vacía = NOLOGIN).»). Se parte en dos
   líneas de comentario con la misma sangría. Ningún test busca ese texto (el `0022_portal_panel_reader.sql` que busca
   `tests/registro-panel-reader.bats:127` está en el README).
2. **yamllint, `roles/islas/tasks/validar.yml:657`** (123 caracteres): es la SEGUNDA línea del comentario de la tarea
   «Validar el login y la clave del panel del portal sobre el registro» («# El portal ya se niega a arrancar así en
   producción; aquí se corta antes de escribir el .env. Solo nombres, nunca valores.»); la 656 («# El panel del
   portal lee el registro…») mide 115 y no falla. Se parte la 657 en dos.
3. **bats 712, `tests/hefesto-islas.bats:161` (versión de la base, tras el merge):** `esperada` es el fixture de
   `a318168` más una lista cerrada de cambios posteriores (hoy solo `ASISTENTE_APAGADO` del portal). El carril sumó a
   la salida de `scripts/hefesto-islas-lista.py` tres claves que la lista no conoce: `env.REGISTRY_PANEL_USERNAME` y
   `compartidos.REGISTRY_PANEL_PASSWORD` del portal (`islas/portal.yml:33-34,40-41`) y
   `compartidos.REGISTRO_PORTAL_PANEL_READER_PASSWORD` de control (`islas/control.yml:29-30`). Arreglo: sumarlas a la
   lista cerrada de `esperada`, con su comentario. Comprobado en seco el 4-dic: con el filtro de abajo,
   `jq -cS` del fixture es idéntico a la salida de `hefesto-islas-lista.py` sobre el árbol fusionado `20f8171`.
4. **bats 886, `tests/isla-portal-tunel.bats:115`:** compara la entrada viva `portal` con la de
   `docs/islas-portal-preparacion-ejemplo.yml` y `docs/islas-portal-corte-ejemplo.yml` quitando solo los campos de la
   transición (`TRANSICION`, línea 16). La viva ahora tiene `REGISTRY_PANEL_USERNAME` y `REGISTRY_PANEL_PASSWORD`; los
   ejemplos no. Arreglo: agregar esas dos entradas a la isla `portal` de los dos ejemplos (después de
   `HEFESTO_ZONA` en `env`, y después de `ASISTENTE_ANONIMIZADOR_SECRETO` en `compartidos`; `jq -S` ordena claves, el
   lugar es solo de lectura). `REGISTRO_PORTAL_PANEL_READER_PASSWORD` NO va a los ejemplos: son solo de la isla portal
   (el test lo exige: `assert [...] == ['portal']`, línea 29).
5. **bats 884, `tests/isla-portal-tunel.bats:89`:** el ayudante `secretos()` (líneas 39-53) da el mismo relleno
   `'relleno' + 'y' * 24` a TODOS los compartidos. La regla nueva de `validar.yml` (tarea «Validar el login y la clave
   del panel…», `islas_panel_repetidas`) falla si `pg_portal_panel_reader` repite la clave de otro compartido → `Isla
   control: pg_portal_panel_reader no puede repetir la clave de hmac_portal_n8n, pg_n8n_writer, pg_portal_reader,
   token_anonimizador`. Falla con la configuración viva (`conf -`) y con los dos ejemplos. Arreglo: en `secretos()`,
   relleno propio para `pg_portal_panel_reader`: `'relleno' + 'z' * 24` (31 caracteres ≥ 24, distinto de
   `portal_panel_reader_dev`, armado en ejecución y sin forma de secreto: gitleaks no lo marca, igual que el actual).
   El cambio del test es correcto y no debilita la regla: la regla sigue probada por
   `tests/registro-panel-reader.bats` (casos «repetir la del lector», «clave de pruebas», «corto o vacío»).

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Son cortes de comentarios, dos entradas de datos en ejemplos, una lista cerrada de un dorado y
un valor de relleno en un ayudante de test.

## Reglas para el constructor

Las de `registro-panel-reader-r2` («Reglas para el constructor»), con este slug. Además:
- Ningún archivo fuera de los de cada commit; nada bajo `.superpowers/` en un commit (`.gitignore:12`;
  `tests/gitignore.bats` falla si se rastrea).
- En las Tareas 2–4: no tocar `group_vars/**`, `tests/multi-servidor.bats`, `tests/fixtures/migracion/**`, ni el resto de
  `tests/hefesto-islas.bats` fuera de las líneas 159-161 de la base. La Tarea 1 (merge de `637d5b2`) sí los trae, como copia
  exacta de la base: es lo único que entra en esos archivos y lo comprueba la lista de archivos del merge.
- Sin red, sin docker, sin `gh`, sin `make verificar|apply|check`, sin `VIA=`, sin ssh, sin push.

## Límites del constructor

- **Motor de pruebas: bats y yamllint**, cada comando envuelto UNA vez en `~/bin/carga-segura` como en cada tarea.
  Nunca `CARGA_MAX_TRABAJOS` ni `CARGA_MAX` (ni exportarlos, ni envolver al constructor).
- **Prohibido** inspeccionar contenedores o procesos ajenos (`docker *`, `nsenter`, `/proc/<pid>/{environ,cmdline}`).
  No hay `## Docker permitido`.
- **Prohibido** leer `.env`, descifrar sops, leer `~/.config/sops/age/*`, tokens de `gh` o llaves SSH.
- **Prohibido editar `verificacion.txt` a mano**; solo `verificar.sh registro-panel-reader-r3 …` lo escribe. Si tiene
  un bloque VERIFICAR inicio sin su fin: no tocarlo, `bloqueo.md` y parar.
- **Prohibido** `gh pr checks`, `gh run` y todo el final remoto (lo corre el arquitecto).
- **Salida por bloqueo:** `.superpowers/minimax/registro-panel-reader-r3/bloqueo.md` (tarea, comando, salida exacta,
  regla) sin commitearlo; con la opción B lo escribe `construir-b.py` cuando un bloque sale distinto de 0.

## Tarea 1: fusionar la base `637d5b2` en la rama (sin conflictos)

`git -c core.fsmonitor=false merge --no-ff -m "merge: trae feature/hefesto-desplegar (637d5b2) a registro-panel-reader para corregir el CI del PR #81 sobre la base actual" 637d5b2299fb758d2dc0228ee310818e0aac0fcb`.
Comprobaciones: antes, HEAD `8ba4124` y merge-base `2c24f92`; si el merge da conflicto, `git merge --abort` y bloqueo.
Después, padres `8ba4124` y `637d5b2`, y los archivos que cambia el merge respecto del primer padre son exactamente los
que cambió la base desde `2c24f92` (`docs/islas-portal-corte-ejemplo.yml`, `docs/islas-portal-preparacion-ejemplo.yml`,
`group_vars/contabo/secretos.sops.yaml`, `islas/portal.yml`, `tests/hefesto-islas.bats`, `tests/multi-servidor.bats`).
Sin rojo (no es un cambio de comportamiento); verde: el test del carril sigue pasando sobre la base nueva.

```bash
bash $S/verificar.sh registro-panel-reader-r3 1 '~/bin/carga-segura registro-panel-reader-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/registro-panel-reader.bats'
```

## Tarea 2: yamllint, comentarios de más de 120 caracteres

- `islas/control.yml:29` pasa a dos líneas:
  `  # Rol portal_panel_reader del registro (lo crea la migración 0022_portal_panel_reader.sql de hefesto-registro;`
  y `  # `init` le fija la clave; vacía = NOLOGIN).`
- `roles/islas/tasks/validar.yml:657` pasa a dos líneas:
  `# El portal ya se niega a arrancar así en producción; aquí se corta antes de escribir el .env.` y
  `# Solo nombres, nunca valores.`

Rojo (reproduce el job Lint) y verde, mismo comando:

```bash
bash $S/verificar.sh registro-panel-reader-r3 2 --rojo '~/bin/carga-segura registro-panel-reader-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s islas/control.yml roles/islas/tasks/validar.yml'
bash $S/verificar.sh registro-panel-reader-r3 2 '~/bin/carga-segura registro-panel-reader-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s islas/control.yml roles/islas/tasks/validar.yml'
```

Commit: `git -c core.fsmonitor=false commit --only -m "islas: parte los comentarios del panel del portal que pasaban de 120 caracteres (yamllint del PR #81)" -- islas/control.yml roles/islas/tasks/validar.yml`.

## Tarea 3: el dorado de la migración y los ejemplos del portal conocen el login del panel

- `tests/hefesto-islas.bats` (versión de la base, líneas 159-161) queda:

```bash
  # Cambios posteriores a a318168 (lista cerrada): ASISTENTE_APAGADO del portal (llegó por main, #68, decisión de
  # César del 1-dic) y el login del panel del portal sobre el registro (plan registro-panel-reader: usuario y clave
  # del panel en el portal, clave del rol en control). Todo lo demás debe seguir idéntico a a318168.
  esperada=$(jq -cS 'map(if .slug == "portal" then .env.ASISTENTE_APAGADO = "true"
      | .env.REGISTRY_PANEL_USERNAME = "portal_panel_reader" | .compartidos.REGISTRY_PANEL_PASSWORD = "pg_portal_panel_reader"
    elif .slug == "control" then .compartidos.REGISTRO_PORTAL_PANEL_READER_PASSWORD = "pg_portal_panel_reader"
    else . end)' "$fx")
```

- `docs/islas-portal-preparacion-ejemplo.yml` y `docs/islas-portal-corte-ejemplo.yml`, isla `portal`: después de
  `      HEFESTO_ZONA: hefesto-studio.cl` agregar
  `      # Login de la conexión registry_panel del panel (no es secreto); distinto de REGISTRY_USERNAME.` y
  `      REGISTRY_PANEL_USERNAME: portal_panel_reader`; después de
  `      ASISTENTE_ANONIMIZADOR_SECRETO: token_anonimizador` agregar
  `      # Conexión registry_panel del panel; opcional en sops (falta = aviso y panel vacío).` y
  `      REGISTRY_PANEL_PASSWORD: pg_portal_panel_reader`. Sin marca «(nuevo)»: no cambian respecto de la entrada viva.

Rojos (reproducen 712 y 886) y verdes:

```bash
bash $S/verificar.sh registro-panel-reader-r3 3 --rojo '~/bin/carga-segura registro-panel-reader-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --filter "estructuralmente igual" tests/hefesto-islas.bats'
bash $S/verificar.sh registro-panel-reader-r3 3 --rojo '~/bin/carga-segura registro-panel-reader-r3-t3b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --filter "solo difieren en los campos de la transición" tests/isla-portal-tunel.bats'
bash $S/verificar.sh registro-panel-reader-r3 3 '~/bin/carga-segura registro-panel-reader-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --filter "estructuralmente igual" tests/hefesto-islas.bats'
bash $S/verificar.sh registro-panel-reader-r3 3 '~/bin/carga-segura registro-panel-reader-r3-t3b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --filter "solo difieren en los campos de la transición" tests/isla-portal-tunel.bats'
bash $S/verificar.sh registro-panel-reader-r3 3 '~/bin/carga-segura registro-panel-reader-r3-t3c -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml'
```

Commit: `git -c core.fsmonitor=false commit --only -m "tests: el dorado de la migración y los ejemplos de etapas del portal incluyen el login del panel sobre el registro" -- tests/hefesto-islas.bats docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml`.

## Tarea 4: relleno propio para `pg_portal_panel_reader` en el test de etapas

En `tests/isla-portal-tunel.bats`, ayudante `secretos()`, la línea
`        compartidos[n] = 'relleno' + 'y' * 24` pasa a:

```python
        # Relleno propio del panel: validar.yml no deja que pg_portal_panel_reader repita la clave de otro compartido.
        compartidos[n] = 'relleno' + ('z' if n == 'pg_portal_panel_reader' else 'y') * 24
```

Rojo (reproduce 884) y verdes (el archivo entero, que también cubre 885-890):

```bash
bash $S/verificar.sh registro-panel-reader-r3 4 --rojo '~/bin/carga-segura registro-panel-reader-r3-t4 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --filter "pasan la validación del rol" tests/isla-portal-tunel.bats'
bash $S/verificar.sh registro-panel-reader-r3 4 '~/bin/carga-segura registro-panel-reader-r3-t4 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/isla-portal-tunel.bats'
```

Commit: `git -c core.fsmonitor=false commit --only -m "tests: el relleno de pg_portal_panel_reader en el test de etapas no repite la clave de otro compartido" -- tests/isla-portal-tunel.bats`.

## Final

```
bash $S/verificar.sh registro-panel-reader-r3 final '~/bin/carga-segura registro-panel-reader-r3-final -- red-team-fuzzer .'
bash $S/verificar.sh registro-panel-reader-r3 final '~/bin/carga-segura registro-panel-reader-r3-final -- universal-pattern-detector --with-semgrep .'
```

- El guion solo corre estos dos comandos locales (envueltos en carga-segura), nunca `gh`.
- La suite bats completa, `yamllint -s .`, ansible-lint, shellcheck y gitleaks del repo entero los corre el CI del PR.

### Final remoto (solo el arquitecto)

Después de empujar la rama (lo hace el arquitecto/coordinador, no el guion):

```
bash $S/verificar.sh registro-panel-reader-r3 final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
```

Los tres jobs de `ci.yml` son obligatorios y deben quedar en `pass` por nombre exacto (regla de dev-8e del 3-dic).
**Precondición del final remoto (arquitecto):** #76 fusionado en `feature/hefesto-desplegar`. Antes, «Tests (bats)» queda
en rojo por el `not ok 584` de la base y el plan NO se cierra. Tras fusionar #76, un `gh run rerun` no sirve (reusa la
referencia de fusión vieja): el arquitecto cierra y reabre el PR (o empuja), para que el CI corra contra la base nueva,
y recién entonces corre este final. El plan solo se cierra con los tres jobs en `pass`.

## Guion del ejecutor (opción B)

Lo corre `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-panel-reader registro-panel-reader-r3`.
No hay bloques `codigo`: todos los cambios son de texto exacto y los escriben bloques shell con python determinista
(cada edición comprueba que el texto viejo aparece una sola vez y es idempotente si ya está el nuevo).

```guion tarea=0 fase=shell
make hooks
test "$(git config --get core.hooksPath)" = .githooks
test "$(git rev-parse --abbrev-ref HEAD)" = feature/registro-panel-reader
if [ "$(git rev-parse HEAD)" != 8ba41240bac2dae85fb68d45260f972dda5c51a2 ]; then
  echo "HEAD no es 8ba4124 (otra sesión lo movió):"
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
# no reanudable: si el merge ya está hecho (HEAD^2 = 637d5b2), reanudar con --desde en el bloque siguiente.
if ! git -c core.fsmonitor=false merge --no-ff -m "merge: trae feature/hefesto-desplegar (637d5b2) a registro-panel-reader para corregir el CI del PR #81 sobre la base actual" 637d5b2299fb758d2dc0228ee310818e0aac0fcb; then
  git -c core.fsmonitor=false merge --abort
  echo "el merge dio conflictos (se esperaba limpio): rehacer el plan"
  exit 1
fi
test "$(git rev-parse HEAD^1)" = 8ba41240bac2dae85fb68d45260f972dda5c51a2
test "$(git rev-parse HEAD^2)" = 637d5b2299fb758d2dc0228ee310818e0aac0fcb
test "$(git diff --name-only HEAD^1 HEAD | LC_ALL=C sort)" = "$(git diff --name-only 2c24f92 637d5b2 | LC_ALL=C sort)"
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
~/bin/carga-segura registro-panel-reader-r3-espera -- true
bash $S/verificar.sh registro-panel-reader-r3 1 '~/bin/carga-segura registro-panel-reader-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/registro-panel-reader.bats'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=2 fase=shell
~/bin/carga-segura registro-panel-reader-r3-espera -- true
bash $S/verificar.sh registro-panel-reader-r3 2 --rojo '~/bin/carga-segura registro-panel-reader-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s islas/control.yml roles/islas/tasks/validar.yml'
python3 - <<'PY'
import sys


def cambiar(ruta, viejo, nuevo):
    t = open(ruta, encoding="utf-8").read()
    if nuevo in t:
        return
    if t.count(viejo) != 1:
        sys.exit(f"{ruta}: el texto viejo aparece {t.count(viejo)} veces")
    open(ruta, "w", encoding="utf-8").write(t.replace(viejo, nuevo))


cambiar(
    "islas/control.yml",
    "  # Rol portal_panel_reader del registro (lo crea la migración 0022_portal_panel_reader.sql de hefesto-registro; `init` le fija la clave; vacía = NOLOGIN).\n",
    "  # Rol portal_panel_reader del registro (lo crea la migración 0022_portal_panel_reader.sql de hefesto-registro;\n"
    "  # `init` le fija la clave; vacía = NOLOGIN).\n",
)
cambiar(
    "roles/islas/tasks/validar.yml",
    "# El portal ya se niega a arrancar así en producción; aquí se corta antes de escribir el .env. Solo nombres, nunca valores.\n",
    "# El portal ya se niega a arrancar así en producción; aquí se corta antes de escribir el .env.\n"
    "# Solo nombres, nunca valores.\n",
)
PY
test "$(git diff --name-only | LC_ALL=C sort | tr '\n' ' ')" = "islas/control.yml roles/islas/tasks/validar.yml "
git diff --stat -- islas/control.yml | grep -qF '2 insertions(+), 1 deletion(-)'
git diff --stat -- roles/islas/tasks/validar.yml | grep -qF '2 insertions(+), 1 deletion(-)'
~/bin/carga-segura registro-panel-reader-r3-espera -- true
bash $S/verificar.sh registro-panel-reader-r3 2 '~/bin/carga-segura registro-panel-reader-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s islas/control.yml roles/islas/tasks/validar.yml'
test -z "$(git status --short -- . ':!.superpowers' ':!islas/control.yml' ':!roles/islas/tasks/validar.yml')"
git -c core.fsmonitor=false commit --only -m "islas: parte los comentarios del panel del portal que pasaban de 120 caracteres (yamllint del PR #81)" -- islas/control.yml roles/islas/tasks/validar.yml
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=3 fase=shell
~/bin/carga-segura registro-panel-reader-r3-espera -- true
bash $S/verificar.sh registro-panel-reader-r3 3 --rojo '~/bin/carga-segura registro-panel-reader-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --filter "estructuralmente igual" tests/hefesto-islas.bats'
~/bin/carga-segura registro-panel-reader-r3-espera -- true
bash $S/verificar.sh registro-panel-reader-r3 3 --rojo '~/bin/carga-segura registro-panel-reader-r3-t3b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --filter "solo difieren en los campos de la transición" tests/isla-portal-tunel.bats'
python3 - <<'PY'
import sys


def cambiar(ruta, viejo, nuevo):
    t = open(ruta, encoding="utf-8").read()
    if nuevo in t:
        return
    if t.count(viejo) != 1:
        sys.exit(f"{ruta}: el texto viejo aparece {t.count(viejo)} veces")
    open(ruta, "w", encoding="utf-8").write(t.replace(viejo, nuevo))


cambiar(
    "tests/hefesto-islas.bats",
    """  # Cambios posteriores a a318168 que llegaron por main (lista cerrada): ASISTENTE_APAGADO del portal (#68, decisión de
  # César del 1-dic). Todo lo demás debe seguir idéntico a a318168.
  esperada=$(jq -cS 'map(if .slug == "portal" then .env.ASISTENTE_APAGADO = "true" else . end)' "$fx")
""",
    """  # Cambios posteriores a a318168 (lista cerrada): ASISTENTE_APAGADO del portal (llegó por main, #68, decisión de
  # César del 1-dic) y el login del panel del portal sobre el registro (plan registro-panel-reader: usuario y clave
  # del panel en el portal, clave del rol en control). Todo lo demás debe seguir idéntico a a318168.
  esperada=$(jq -cS 'map(if .slug == "portal" then .env.ASISTENTE_APAGADO = "true"
      | .env.REGISTRY_PANEL_USERNAME = "portal_panel_reader" | .compartidos.REGISTRY_PANEL_PASSWORD = "pg_portal_panel_reader"
    elif .slug == "control" then .compartidos.REGISTRO_PORTAL_PANEL_READER_PASSWORD = "pg_portal_panel_reader"
    else . end)' "$fx")
""",
)
for ruta in ("docs/islas-portal-preparacion-ejemplo.yml", "docs/islas-portal-corte-ejemplo.yml"):
    cambiar(
        ruta,
        "      HEFESTO_ZONA: hefesto-studio.cl\n",
        "      HEFESTO_ZONA: hefesto-studio.cl\n"
        "      # Login de la conexión registry_panel del panel (no es secreto); distinto de REGISTRY_USERNAME.\n"
        "      REGISTRY_PANEL_USERNAME: portal_panel_reader\n",
    )
    cambiar(
        ruta,
        "      ASISTENTE_ANONIMIZADOR_SECRETO: token_anonimizador\n",
        "      ASISTENTE_ANONIMIZADOR_SECRETO: token_anonimizador\n"
        "      # Conexión registry_panel del panel; opcional en sops (falta = aviso y panel vacío).\n"
        "      REGISTRY_PANEL_PASSWORD: pg_portal_panel_reader\n",
    )
PY
test "$(git diff --name-only | LC_ALL=C sort | tr '\n' ' ')" = "docs/islas-portal-corte-ejemplo.yml docs/islas-portal-preparacion-ejemplo.yml tests/hefesto-islas.bats "
~/bin/carga-segura registro-panel-reader-r3-espera -- true
bash $S/verificar.sh registro-panel-reader-r3 3 '~/bin/carga-segura registro-panel-reader-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --filter "estructuralmente igual" tests/hefesto-islas.bats'
~/bin/carga-segura registro-panel-reader-r3-espera -- true
bash $S/verificar.sh registro-panel-reader-r3 3 '~/bin/carga-segura registro-panel-reader-r3-t3b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --filter "solo difieren en los campos de la transición" tests/isla-portal-tunel.bats'
~/bin/carga-segura registro-panel-reader-r3-espera -- true
bash $S/verificar.sh registro-panel-reader-r3 3 '~/bin/carga-segura registro-panel-reader-r3-t3c -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml'
test -z "$(git status --short -- . ':!.superpowers' ':!tests/hefesto-islas.bats' ':!docs/islas-portal-preparacion-ejemplo.yml' ':!docs/islas-portal-corte-ejemplo.yml')"
git -c core.fsmonitor=false commit --only -m "tests: el dorado de la migración y los ejemplos de etapas del portal incluyen el login del panel sobre el registro" -- tests/hefesto-islas.bats docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=4 fase=shell
~/bin/carga-segura registro-panel-reader-r3-espera -- true
bash $S/verificar.sh registro-panel-reader-r3 4 --rojo '~/bin/carga-segura registro-panel-reader-r3-t4 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --filter "pasan la validación del rol" tests/isla-portal-tunel.bats'
python3 - <<'PY'
import sys

ruta = "tests/isla-portal-tunel.bats"
viejo = "        compartidos[n] = 'relleno' + 'y' * 24\n"
nuevo = (
    "        # Relleno propio del panel: validar.yml no deja que pg_portal_panel_reader repita la clave de otro compartido.\n"
    "        compartidos[n] = 'relleno' + ('z' if n == 'pg_portal_panel_reader' else 'y') * 24\n"
)
t = open(ruta, encoding="utf-8").read()
if nuevo not in t:
    if t.count(viejo) != 1:
        sys.exit(f"{ruta}: el texto viejo aparece {t.count(viejo)} veces")
    open(ruta, "w", encoding="utf-8").write(t.replace(viejo, nuevo))
PY
test "$(git diff --name-only)" = tests/isla-portal-tunel.bats
git diff --stat -- tests/isla-portal-tunel.bats | grep -qF '2 insertions(+), 1 deletion(-)'
~/bin/carga-segura registro-panel-reader-r3-espera -- true
bash $S/verificar.sh registro-panel-reader-r3 4 '~/bin/carga-segura registro-panel-reader-r3-t4 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/isla-portal-tunel.bats'
test -z "$(git status --short -- . ':!.superpowers' ':!tests/isla-portal-tunel.bats')"
git -c core.fsmonitor=false commit --only -m "tests: el relleno de pg_portal_panel_reader en el test de etapas no repite la clave de otro compartido" -- tests/isla-portal-tunel.bats
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=final fase=shell
~/bin/carga-segura registro-panel-reader-r3-espera -- true
bash $S/verificar.sh registro-panel-reader-r3 final '~/bin/carga-segura registro-panel-reader-r3-final -- red-team-fuzzer .'
~/bin/carga-segura registro-panel-reader-r3-espera -- true
bash $S/verificar.sh registro-panel-reader-r3 final '~/bin/carga-segura registro-panel-reader-r3-final -- universal-pattern-detector --with-semgrep .'
test "$(git rev-list --count --first-parent 8ba41240bac2dae85fb68d45260f972dda5c51a2..HEAD)" = 4
test -z "$(git status --short -- . ':!.superpowers')"
```

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Codex en solo lectura en `minimax/registro-panel-reader-r3/critica-codex-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de registro-panel-reader-r3 (2026-12-04 02:10, codex exec read-only; excepción Brain 4-dic: agy sin sesión)
>
> 1. `.superpowers/minimax/registro-panel-reader-r3/plan.md:90-91,111-113`: se prohíbe tocar `group_vars/**` y `tests/multi-servidor.bats`, pero la Tarea 1 exige fusionar cambios precisamente en esos archivos. Corrección exacta: limitar la prohibición a Tareas 2–4 y permitir explícitamente la copia exacta aportada por el merge de `637d5b2`.
>
> 2. `.superpowers/minimax/registro-panel-reader-r3/plan.md:209-212,395-396`: se exige que `Tests (bats)` quede en `pass`, pero se declara que seguirá rojo por `not ok 584` y se deja #76 fuera de alcance. Corrección exacta: hacer obligatorio fusionar #76 antes de la verificación remota y eliminar ese aviso/fuera de alcance; no cerrar el plan mientras el job siga rojo.
>
> 3. `.superpowers/minimax/registro-panel-reader-r3/plan.md:216`: `construir-b.py` no lee este plan del repositorio, sino un plan sellado en `$HOME/.local/state/...`; en el entorno actual no existe `registro-panel-reader-r3/plan.md`, por lo que aborta antes del bloque 0. Corrección exacta: sellar esta copia en `/home/cesar/.local/state/minimax-arquitecto/infra-contabo-panel-reader-e1ca71cad8d9/registro-panel-reader-r3/plan.md` antes de invocar el constructor.
>
> VEREDICTO: OBJECIONES

Respuesta del arquitecto: 1 incorporada: la prohibición de group_vars y multi-servidor.bats rige en las Tareas 2-4; la Tarea 1 los trae como copia exacta del merge. 2 incorporada: la fusión de #76 es precondición del final remoto, el plan no se cierra con bats en rojo y se reabre el PR (un rerun no sirve). 3: La objeción de «plan sin sellar» es falso positivo: el arquitecto sella después de la crítica.

## Fuera de alcance

- El arreglo del `not ok 584` (lo hace el PR #76, `feature/desplegar-smoke-argv`); su fusión es precondición del final remoto.
- Push, PR, `gh pr checks` (final remoto del arquitecto), `make apply`, producción.
- Cargar `pg_portal_panel_reader` en sops y mover `BASE_SECRETOS` de `tests/multi-servidor.bats` (César).
- Los conflictos futuros entre este carril y `registro-tls` (#80) al fusionar ambos en la base: los dos tocan
  `tests/hefesto-islas.bats:158-167` e `islas/portal.yml`; los resuelve el segundo PR que entre.
- Todo lo de hefesto-registro (migración 0022, pg_hba, init) y hefesto-portal (pedido a dev-64 y dev-cc, plan r2).

## Datos de cliente: no

Plan de infraestructura (Ansible, bats, CI): no contiene ni maneja datos de clientes; secretos solo por nombre de variable.

PLAN_LISTO
