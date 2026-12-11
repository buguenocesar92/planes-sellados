# Plan: configsync-validar-manifiesto (revisión retrospectiva de PR #5 + dos correcciones)

Repo: `buguenocesar92/configsync`, rama `feature/validar-manifiesto-y-gate-ci`, PR #5 hacia `develop`.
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
- Estado medido el 10-dic en el worktree: `bash tests/run.sh` → `Todo verde.` (rc 0); shellcheck con los flags del CI
  rc 0; `gitleaks detect --source . --no-banner --redact` → `no leaks found`.
- GitHub Actions de la cuenta `buguenocesar92` no corre por facturación: la CI del PR sale roja sin culpa del código.
  César aceptó la suite local como evidencia (10-dic).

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
`bash $S/verificar.sh configsync-validar-manifiesto 1 'LC_ALL=C.UTF-8 bash tests/test_manifest_validar.sh'` → exit 0.

## Tarea 2: la CLI corta con 7 ante un manifiesto roto (test nuevo)

Archivo: `tests/test_cli.sh`. Insertar inmediatamente antes de `tests/test_cli.sh:33` (`rm -rf "$peer"`) exactamente
este bloque. `roto` vive dentro del HOME falso, que la trampa EXIT de `fake_home` (`tests/helpers.sh:56`) ya borra.
`CONFIGSYNC_FAKE_PEER_EPOCH` evita el `ssh` real de `cs_check_clock_skew` (`lib/preflight.sh:6-12`, llamado desde
`bin/configsync:41`), así que el test es hermético y, sin la validación, `push` sí escribe en el peer local.

```bash
# Manifiesto roto: la CLI sale 7 antes de mirar el peer y no transfiere nada.
roto="$HOME/manifest-roto.conf"
printf '.bashrc\n.bashrc\n' > "$roto"
assert_exit 7 "con el manifiesto roto, status sale 7" -- \
    env CS_MANIFEST="$roto" CONFIGSYNC_FAKE_PEER_EPOCH="$(date +%s)" \
        CONFIGSYNC_HOSTNAME=xeon-x99 CONFIGSYNC_PEER_ROOT="$peer" "$CLI" status
assert_exit 7 "con el manifiesto roto, push sale 7" -- \
    env CS_MANIFEST="$roto" CONFIGSYNC_FAKE_PEER_EPOCH="$(date +%s)" \
        CONFIGSYNC_HOSTNAME=xeon-x99 CONFIGSYNC_PEER_ROOT="$peer" "$CLI" push
assert_exit 7 "con el manifiesto roto, pull sale 7" -- \
    env CS_MANIFEST="$roto" CONFIGSYNC_FAKE_PEER_EPOCH="$(date +%s)" \
        CONFIGSYNC_HOSTNAME=xeon-x99 CONFIGSYNC_PEER_ROOT="$peer" "$CLI" pull
assert_exit 7 "con el manifiesto roto, sync sale 7" -- \
    env CS_MANIFEST="$roto" CONFIGSYNC_FAKE_PEER_EPOCH="$(date +%s)" \
        CONFIGSYNC_HOSTNAME=xeon-x99 CONFIGSYNC_PEER_ROOT="$peer" "$CLI" sync
assert_exit 7 "con el manifiesto roto y el peer apagado, sync sale 7" -- \
    env CS_MANIFEST="$roto" CONFIGSYNC_HOSTNAME=xeon-x99 CONFIGSYNC_PEER_ROOT=/no/existe "$CLI" sync
assert_eq 1 "$([[ -f "$peer/.bashrc" ]]; echo $?)" \
    "con el manifiesto roto, push no escribio en el peer"
```

No hace falta código nuevo: `bin/configsync:58-65` ya lo implementa. Para dejar constancia de que cada aserción mide
esa llamada, el rojo se obtiene con una mutación temporal y debe producir las **seis** `FALLA` del bloque (status, push, pull, sync, sync con el peer apagado y el archivo en el peer).

Verificación:
1. Rojo (mutación temporal, sin commitear). Aplicar y comprobar la mutación; si el `grep` falla, no se sigue:
   `sed -i 's/^\([[:space:]]*\)cs_manifest_validar || exit 7$/\1# cs_manifest_validar || exit 7/' bin/configsync && grep -q '^[[:space:]]*# cs_manifest_validar || exit 7$' bin/configsync`
   (la cláusula del `case` queda solo con `;;`, que es bash válido). Luego correr
   `bash $S/verificar.sh configsync-validar-manifiesto 2 --rojo 'o=$(LC_ALL=C.UTF-8 bash tests/test_cli.sh 2>&1); printf "%s\n" "$o"; n=$(grep -c "FALLA con el manifiesto roto" <<<"$o"); echo "fallas_bloque=$n"; [[ $n -ne 6 ]]'`
   (el comando sale distinto de 0 solo si hay exactamente 6 fallas del bloque, así que `--rojo` exige `fallas_bloque=6`).
   Restaurar con `git checkout -- bin/configsync` y registrar la guarda:
   `bash $S/verificar.sh configsync-validar-manifiesto 2 'git diff --quiet -- bin/configsync && grep -q "cs_manifest_validar || exit 7" bin/configsync'` → exit 0.
2. Verde: `bash $S/verificar.sh configsync-validar-manifiesto 2 'LC_ALL=C.UTF-8 bash tests/test_cli.sh'` → exit 0.
3. Commit solo de `tests/test_cli.sh`.

## Tarea 3: gitleaks del CI con sha256 verificado

Archivos: `.github/workflows/ci.yml` (paso «Buscar secretos en el historico», `ci.yml:47-53`), test nuevo
`tests/test_ci_gitleaks.sh`.

Test, escrito primero (archivo completo):

```bash
#!/usr/bin/env bash
# El CI descarga gitleaks y lo instala con sudo: el tarball tiene que verificarse
# contra el sha256 oficial de la release antes de extraerlo.
set -uo pipefail
CS_ROOT="${CS_ROOT:-$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)}"
export CS_ROOT
source "$CS_ROOT/tests/helpers.sh"

CI="$CS_ROOT/.github/workflows/ci.yml"
SHA='ba6dbb656933921c775ee5a2d1c13a91046e7952e9d919f9bac4cec61d628e7d'

grep -qE "^[[:space:]]*echo \"$SHA  gitleaks\.tar\.gz\" \| sha256sum -c -$" "$CI"
assert_eq 0 $? "el CI comprueba el sha256 oficial en la misma linea que sha256sum -c"

n_sha="$(grep -n 'sha256sum -c' "$CI" | head -1 | cut -d: -f1)"
n_tar="$(grep -n 'tar xzf gitleaks.tar.gz' "$CI" | head -1 | cut -d: -f1)"
assert_eq 0 "$([[ -n "$n_sha" && -n "$n_tar" ]] && (( n_sha < n_tar )); echo $?)" \
    "la suma se comprueba antes de extraer"

grep -qE 'curl[^|]*\|[[:space:]]*tar' "$CI"
assert_eq 1 $? "el CI ya no extrae directo desde curl sin verificar"

exit "$CS_TESTS_FAILED"
```

Contrato: reemplazar el bloque `run: |` de `ci.yml:50-53` por:

```yaml
        run: |
          curl -sSfL -o gitleaks.tar.gz https://github.com/gitleaks/gitleaks/releases/download/v8.18.4/gitleaks_8.18.4_linux_x64.tar.gz
          echo "ba6dbb656933921c775ee5a2d1c13a91046e7952e9d919f9bac4cec61d628e7d  gitleaks.tar.gz" | sha256sum -c -
          tar xzf gitleaks.tar.gz gitleaks
          sudo mv gitleaks /usr/local/bin/
          rm -f gitleaks.tar.gz
          gitleaks detect --source . --no-banner --redact
```

Verificación:
0. Antes de escribir nada, el hash es el real (con red, sin sudo, en un temporal):
   `bash $S/verificar.sh configsync-validar-manifiesto 3 'd=$(mktemp -d) && curl -sSfL -o "$d/g.tgz" https://github.com/gitleaks/gitleaks/releases/download/v8.18.4/gitleaks_8.18.4_linux_x64.tar.gz && echo "ba6dbb656933921c775ee5a2d1c13a91046e7952e9d919f9bac4cec61d628e7d  $d/g.tgz" | sha256sum -c - ; rc=$?; rm -rf "$d"; exit $rc'` → exit 0.
   Si sale distinto de 0, detente y reporta en `bloqueo.md`; no cambies el hash del plan.
1. Con el test escrito y antes de tocar `ci.yml`:
   `bash $S/verificar.sh configsync-validar-manifiesto 3 --rojo 'o=$(LC_ALL=C.UTF-8 bash tests/test_ci_gitleaks.sh 2>&1); printf "%s\n" "$o"; n=$(grep -c "^  FALLA " <<<"$o"); echo "fallas=$n"; [[ $n -ne 3 ]]'`
   (`--rojo` exige `fallas=3`: las tres aserciones fallan contra el `ci.yml` actual).
2. Cambiar `ci.yml`; `bash $S/verificar.sh configsync-validar-manifiesto 3 'LC_ALL=C.UTF-8 bash tests/test_ci_gitleaks.sh'` → exit 0.
3. `bash $S/verificar.sh configsync-validar-manifiesto 3 'python3 -c "import yaml" 2>/dev/null || { echo SIN_PYYAML; exit 3; }; python3 -c "import yaml; yaml.safe_load(open(\".github/workflows/ci.yml\"))"'` → exit 0 (PyYAML está instalado en el Xeon el 10-dic; si saliera `SIN_PYYAML` (rc 3), no se reintenta ni se instala nada: se reporta como no verificado).
4. Commit de los dos archivos.

## Verificación final

- `bash $S/verificar.sh configsync-validar-manifiesto final 'LC_ALL=C.UTF-8 bash tests/run.sh'` → `Todo verde.`, exit 0.
- `bash $S/verificar.sh configsync-validar-manifiesto final 'shellcheck -S style -x -e SC2034 bin/configsync bin/claude-eficiencia bin/claude-eficiencia-instalar bin/claude-openrouter lib/*.sh hooks/*.sh systemd/install.sh && shellcheck -S warning -x tests/*.sh'` → exit 0.
- `bash $S/verificar.sh configsync-validar-manifiesto final 'gitleaks detect --source . --no-banner --redact'` → exit 0.
- `bash $S/verificar.sh configsync-validar-manifiesto final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh configsync-validar-manifiesto final 'universal-pattern-detector --with-semgrep .'` → exit 0. Exit 1 = hallazgo alto: se trata según la regla de escáneres de «Reglas de trabajo».

## Reglas de trabajo

- Antes de cualquier verificación: `export S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Escáneres finales (`red-team-fuzzer`, `universal-pattern-detector`): si el hallazgo está en una línea que agrega este plan (`tests/test_cli.sh`, `tests/test_ci_gitleaks.sh`, el paso de gitleaks de `ci.yml`), se corrige. Si no, no se toca nada: se anota en `bloqueo.md` con archivo:línea y regla, y queda para decisión del arquitecto.
- Sin Docker. No cambies `CARGA_MAX_*` ni otra variable de carga-segura.
- Commits con `git commit --only -- <rutas>`, mensajes en español, sin atribución a IA.
- No commitees nada bajo `.superpowers/` (está en `.gitignore`).

## Fuera de alcance

- Cambiar las reglas de validación, `manifest.conf` o `denylist.conf`.
- Fijar `actions/checkout` por SHA, `fetch-depth: 0` para que gitleaks vea todo el historial en CI, u otros endurecimientos del workflow.
- Hacer correr GitHub Actions (bloqueo de facturación de la cuenta).
- PR #4 (`claude-free`).
- Un test para la «excepción vacía» (`!` sola, `lib/manifest.sh:75-79`): la rama no lo trae y queda para otro plan; esta revisión no amplía `tests/test_manifest_validar.sh`.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus. La objeción de la ronda 5 (sync con el peer apagado) quedó incorporada en la Tarea 2; las notas restantes (`fetch-depth`, rama destino `develop`, verificada con `gh pr view 5`) son menores o están en «Fuera de alcance». Se sella con `ARQ_CRITICA_PLAN=0` según el brief del 10-dic.

PLAN_LISTO
