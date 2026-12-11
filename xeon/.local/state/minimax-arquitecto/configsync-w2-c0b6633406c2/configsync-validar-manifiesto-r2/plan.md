# Plan: configsync-validar-manifiesto-r2 (PR #5: plan sellado r1 + corrección de la verificación final)

Repo: `buguenocesar92/configsync`, rama `feature/validar-manifiesto-y-gate-ci`, PR #5 hacia `develop` (base confirmada
con `gh pr list`: `develop`; `main` es la rama por defecto pero este PR no va a `main`).
La rama ya está construida (7 commits sobre `efbf254`, merge-base con `origin/develop`). Este plan describe lo que
la rama debe cumplir para revisarla contra un plan sellado, y añade dos tareas correctivas pequeñas.

## Diagnóstico

- `lib/manifest.sh:46-123` añade `cs_manifest_validar_un_archivo <archivo> <es_denylist>`: rechaza entrada repetida,
  ruta absoluta, ruta con segmento `..`, excepción `!x` sin prohibición previa (y toda excepción en el manifiesto),
  excepción vacía y línea de solo espacios. Un archivo ausente no es error (`:52`).
- `lib/manifest.sh:125-133` añade `cs_manifest_validar`: valida `CS_MANIFEST` y `CS_DENYLIST`, sale 7 si alguno falla.
- `bin/configsync:58-65` llama a `cs_manifest_validar || exit 7` para `status|push|pull|sync`, antes de
  `cs_peer_reachable`. **Hueco:** ningún test ejercita esa llamada desde la CLI (`tests/test_cli.sh` no tiene caso
  de manifiesto roto; `tests/test_manifest_validar.sh` solo prueba la función).
- `bin/claude-openrouter:27-30,101-104`: `# shellcheck disable=SC1090` con motivo y `export` separado de la
  asignación (SC2155).
- `.github/workflows/ci.yml`: shellcheck a `-S style` en código y `-S warning` en tests, paso `bash -n`, y paso de
  gitleaks 8.18.4 (`ci.yml:47-53`). **Hueco:** el tarball se descarga con `curl | tar xz` sin verificar su sha256; un
  artefacto alterado correría con `sudo mv` en el runner. El sha256 oficial (archivo `gitleaks_8.18.4_checksums.txt`
  de la release, comprobado contra la descarga el 10-dic) es
  `ba6dbb656933921c775ee5a2d1c13a91046e7952e9d919f9bac4cec61d628e7d`.
- `.gitleaks.toml`: allowlist por ruta (no por valor) para fixtures de prueba.
- Tests ajustados (`test_instalar.sh`, `test_install.sh`, `test_openrouter.sh`, `test_snapshot.sh`,
  `test_transfer.sh`) para que las aserciones no dependan del ambiente, y `test_restore.sh` nuevo.
- Commits `b492914`/`460ba8d`: una sonda temporal en `ci.yml` y su reversión; efecto neto nulo.
- Estado medido el 10-dic antes del r1: `bash tests/run.sh` → `Todo verde.` (rc 0); shellcheck de código rc 0;
  gitleaks `no leaks found`. Tras el r1, `shellcheck -S warning -x tests/*.sh` sale rc 1 (ver «Estado de partida»).
- GitHub Actions de la cuenta `buguenocesar92` no corre por facturación: la CI del PR sale roja sin culpa del código.
  César aceptó la suite local como evidencia (10-dic).

## Estado de partida (r2)

El r1 (`configsync-validar-manifiesto`) quedó construido: Tarea 2 en `0e39c70` y Tarea 3 en `26fcade`; sus rojos y
verdes están en `.superpowers/minimax/configsync-validar-manifiesto/verificacion.txt` (Tarea 2 `fallas_bloque=6`,
Tarea 3 `fallas=3`, hash real `OK`). La verificación final dio dos rojos (`bloqueo.md` del r1):

1. `shellcheck -S warning -x tests/*.sh` → rc 1: SC2319 en `tests/test_cli.sh:30`
   (`assert_eq 1 "$([[ -f "$peer/.bashrc" ]]; echo $?)"`). El mismo patrón está en la última aserción del bloque de
   la Tarea 2 (`tests/test_cli.sh`, «push no escribio en el peer»). shellcheck 0.11.0 lo marca desde que el patrón
   se repite; el `$?` de una condición es frágil y el aviso es legítimo.
2. `red-team-fuzzer .` → rc 1, `[ALTO] SECRETO_AWS_KEY` en `.gitleaks.toml:10`: el texto de la descripción cita
   literal la clave de acceso de ejemplo pública de AWS (`AKIA` seguido del sufijo `EXAMPLE`). Es un falso positivo, pero el literal no aporta nada en ese comentario.

En el r2, las Tareas 1-3 ya están hechas: solo se vuelven a verificar en verde con el slug r2. La Tarea 4 corrige los
dos rojos.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una validación lineal de dos archivos de texto y un paso de CI; no hay tres casos de variación ni acoplamiento probado que lo justifiquen.

## Tarea 1: validación del formato (ya construida; solo verificar)

Archivos: `lib/manifest.sh`, `bin/configsync`, `tests/test_manifest_validar.sh` (ya en la rama, no se tocan).

Criterios de aceptación (los cubre `tests/test_manifest_validar.sh`: 9 aserciones, bloques 1–8 con el 4 partido en 4a y 4b):
- un manifiesto y una lista negra válidos salen 0;
- repetida, absoluta, con `..`, excepción en el manifiesto, excepción sin prohibición previa y línea de solo
  espacios salen 7;
- el mensaje de error cita `archivo:línea`;
- `manifest.conf` y `denylist.conf` reales del repo pasan.

Verificación:
`bash $S/verificar.sh configsync-validar-manifiesto-r2 1 'LC_ALL=C.UTF-8 bash tests/test_manifest_validar.sh'` → exit 0.

## Tarea 2: la CLI corta con 7 ante un manifiesto roto (YA APLICADA en `0e39c70`)

**YA APLICADO (`tests/test_cli.sh:33-51`). No insertes, no reemplaces ni commitees nada en esta tarea: solo ejecuta el
paso de verificación.** El bloque (seis aserciones con `CS_MANIFEST` roto: status, push, pull, sync, sync con el peer
apagado y «push no escribio en el peer») ya está en el archivo; su última aserción queda con la forma de la Tarea 4.
Su rojo por mutación (`fallas_bloque=6`) quedó en el `verificacion.txt` del r1 y se repite en la Tarea 4, paso 5.

Verificación (después de la Tarea 4):
`bash $S/verificar.sh configsync-validar-manifiesto-r2 2 'LC_ALL=C.UTF-8 bash tests/test_cli.sh'` → exit 0.

## Tarea 3: gitleaks del CI con sha256 verificado (YA APLICADA en `26fcade`)

**YA APLICADO (`ci.yml:50-56` y `tests/test_ci_gitleaks.sh`). No insertes, no reemplaces ni commitees nada en esta
tarea: solo ejecuta los pasos de verificación.** `ci.yml` descarga el tarball de gitleaks 8.18.4 a un archivo,
comprueba `ba6dbb656933921c775ee5a2d1c13a91046e7952e9d919f9bac4cec61d628e7d` con `sha256sum -c -` y recién entonces
extrae. `tests/test_ci_gitleaks.sh` exige hash y comprobación en la misma línea, el orden suma-antes-de-extraer y que no
quede `curl | tar`. Rojo (`fallas=3`) y hash real (`OK`) quedaron en el `verificacion.txt` del r1.

Verificación (después de la Tarea 4):
1. `bash $S/verificar.sh configsync-validar-manifiesto-r2 3 'LC_ALL=C.UTF-8 bash tests/test_ci_gitleaks.sh'` → exit 0.
2. `bash $S/verificar.sh configsync-validar-manifiesto-r2 3 'python3 -c "import yaml; yaml.safe_load(open(\".github/workflows/ci.yml\"))"'` → exit 0 (PyYAML instalado el 10-dic).

## Tarea 4: verificación final en verde (correctiva; se hace PRIMERO)

Archivos: `tests/test_cli.sh`, `tests/test_ci_gitleaks.sh` y `.gitleaks.toml`. Nada más.

Contratos:
- `tests/test_cli.sh:30` y `tests/test_cli.sh:50`: `assert_eq 1 "$([[ -f "$peer/.bashrc" ]]; echo $?)"` pasa a
  `assert_eq 1 "$([[ -f "$peer/.bashrc" ]] && echo 0 || echo 1)"`; la línea siguiente (el mensaje) no cambia.
- `tests/test_ci_gitleaks.sh:17`: `assert_eq 0 "$([[ -n "$n_sha" && -n "$n_tar" ]] && (( n_sha < n_tar )); echo $?)" \`
  pasa a `assert_eq 0 "$([[ -n "$n_sha" && -n "$n_tar" ]] && (( n_sha < n_tar )) && echo 0 || echo 1)" \`
  (mismo significado; hoy shellcheck no la marca, se cambia por consistencia).
- `.gitleaks.toml:10-11` (las dos líneas del primer punto de la descripción) se reemplazan por exactamente estas dos
  líneas, con la sangría de dos espacios en la segunda:

```text
- La clave de acceso de ejemplo publica de la documentacion de AWS (la que
  lib/preflight.sh descarta por valor exacto).
```

  Nada más del archivo cambia (la lista `paths` sigue con sus 4 entradas).

Verificación:
1. Rojos, antes de tocar nada (dos, separados):
   `bash $S/verificar.sh configsync-validar-manifiesto-r2 4 --rojo 'shellcheck -S warning -x tests/*.sh'`
   `bash $S/verificar.sh configsync-validar-manifiesto-r2 4 --rojo 'red-team-fuzzer .'`
2. Aplicar los contratos.
3. `bash $S/verificar.sh configsync-validar-manifiesto-r2 4 'shellcheck -S warning -x tests/*.sh'` → exit 0.
4. `bash $S/verificar.sh configsync-validar-manifiesto-r2 4 'LC_ALL=C.UTF-8 bash tests/test_cli.sh && LC_ALL=C.UTF-8 bash tests/test_ci_gitleaks.sh'` → exit 0.
5. Que las aserciones de `test_cli.sh` siguen midiendo. Aplicar la mutación y comprobarla (si el `grep` falla, no se
   sigue): `sed -i 's/^\([[:space:]]*\)cs_manifest_validar || exit 7$/\1# cs_manifest_validar || exit 7/' bin/configsync && grep -q '^[[:space:]]*# cs_manifest_validar || exit 7$' bin/configsync`.
   Luego `bash $S/verificar.sh configsync-validar-manifiesto-r2 4 --rojo 'o=$(LC_ALL=C.UTF-8 bash tests/test_cli.sh 2>&1); printf "%s\n" "$o"; n=$(grep -c "FALLA con el manifiesto roto" <<<"$o"); echo "fallas_bloque=$n"; [[ $n -ne 6 ]]'`
   (`--rojo` exige `fallas_bloque=6`). Restaurar con `git checkout -- bin/configsync` y
   `bash $S/verificar.sh configsync-validar-manifiesto-r2 4 'git diff --quiet -- bin/configsync && grep -q "cs_manifest_validar || exit 7" bin/configsync'` → exit 0.
6. `bash $S/verificar.sh configsync-validar-manifiesto-r2 4 '! grep -q "AKIA" .gitleaks.toml && [[ $(sed -n "/^paths = \[/,/^\]/p" .gitleaks.toml | grep -c "(^|/)") -eq 4 ]]'` → exit 0.
7. `bash $S/verificar.sh configsync-validar-manifiesto-r2 4 'gitleaks detect --source . --no-banner --redact'` → exit 0.
8. `bash $S/verificar.sh configsync-validar-manifiesto-r2 4 'red-team-fuzzer .'` → exit 0.
9. Commit: `git commit --only -m "tests y gitleaks: sin el codigo de salida de una condicion ni la clave de ejemplo literal" -- tests/test_cli.sh tests/test_ci_gitleaks.sh .gitleaks.toml`.

## Verificación final

- `bash $S/verificar.sh configsync-validar-manifiesto-r2 final 'LC_ALL=C.UTF-8 bash tests/run.sh'` → `Todo verde.`, exit 0.
- `bash $S/verificar.sh configsync-validar-manifiesto-r2 final 'shellcheck -S style -x -e SC2034 bin/configsync bin/claude-eficiencia bin/claude-eficiencia-instalar bin/claude-openrouter lib/*.sh hooks/*.sh systemd/install.sh && shellcheck -S warning -x tests/*.sh'` → exit 0.
- `bash $S/verificar.sh configsync-validar-manifiesto-r2 final 'gitleaks detect --source . --no-banner --redact'` → exit 0.
- `bash $S/verificar.sh configsync-validar-manifiesto-r2 final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh configsync-validar-manifiesto-r2 final 'universal-pattern-detector --with-semgrep .'` → exit 0. Exit 1 = hallazgo alto: se trata según la regla de escáneres de «Reglas de trabajo».

## Reglas de trabajo

- Orden: Tarea 4, luego Tarea 1, Tarea 2, Tarea 3 y la verificación final.
- Antes de cualquier verificación: `export S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Escáneres finales (`red-team-fuzzer`, `universal-pattern-detector`): si el hallazgo está en una línea que agrega este plan (`tests/test_cli.sh`, `tests/test_ci_gitleaks.sh`, `.gitleaks.toml:7-21` o `ci.yml:47-56`), se corrige. Si no, no se toca nada: se anota en `bloqueo.md` con archivo:línea y regla, y queda para decisión del arquitecto.
- Sin Docker. No cambies `CARGA_MAX_*` ni otra variable de carga-segura.
- Commits con `git commit --only -- <rutas>`, mensajes en español, sin atribución a IA.
- No commitees nada bajo `.superpowers/` (está en `.gitignore`).

## Fuera de alcance

- Cambiar las reglas de validación, `manifest.conf` o `denylist.conf`.
- Fijar `actions/checkout` por SHA, `fetch-depth: 0` para que gitleaks vea todo el historial en CI, u otros endurecimientos del workflow.
- Hacer correr GitHub Actions (bloqueo de facturación de la cuenta).
- PR #4 (`claude-free`).
- Un test para la «excepción vacía» (`!` sola, `lib/manifest.sh:75-79`): la rama no lo trae y queda para otro plan; esta revisión no amplía `tests/test_manifest_validar.sh`.
- Cualquier hallazgo de los escáneres fuera de las líneas listadas en «Reglas de trabajo». En particular, el literal
  de ejemplo de AWS en `lib/preflight.sh` (`CS_SECRET_EXAMPLES`) es un falso positivo documentado: el 10-dic
  `red-team-fuzzer .` no lo marca; si lo marcara, no bloquea ni se toca.

PLAN_LISTO
