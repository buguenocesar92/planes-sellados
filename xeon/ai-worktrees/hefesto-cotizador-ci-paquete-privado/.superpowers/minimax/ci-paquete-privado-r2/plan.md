> **r2 de `ci-paquete-privado` (2-dic, decidido por el orquestador).** El código ya está construido y no cambia:
> `cb32a7e` (Tareas 1–3) y `986e395` (ronda 2: el token entra a grep por `-f` y el test ejecuta las ramas con composer
> y jq falsos). El r1 quedó invalidado porque el orquestador registró una comprobación de logs mal formulada: buscaba
> `hefesto/laravel-candados` en el log del job, pero composer no imprime esa línea, y `verificacion.txt` es solo de
> anexar. Los rojos TDD de cada tarea quedan como historia en `.superpowers/minimax/ci-paquete-privado/verificacion.txt`.
> Aquí se re-ejecutan los verdes y la comprobación de logs corregida.

# Plan: ci-paquete-privado (hefesto-cotizador)

Repositorio `buguenocesar92/hefesto-cotizador` (Hefesto, cuenta personal). Worktree
`~/ai-worktrees/hefesto-cotizador-ci-paquete-privado`, rama `bugfix/claude-ci-paquete-privado` desde
`origin/develop` (`c854948`). PR hacia `develop`.

> **Zona sensible** (`.github/workflows/` y manejo de un secreto): recomendado `ARQ_REPLAN_AUTO=0`;
> la aprobación de Copilot/Codex queda provisional hasta `confirmar` con otra casa.

## Objetivo

Los jobs «Pint + Pest» y «Playwright E2E» fallan en todo PR en el paso «Instalar dependencias (PR
sin secretos)»: composer no puede clonar el paquete privado `buguenocesar92/hefesto-laravel-candados`
(«Authentication failed»). Los PR cuya rama vive en este repositorio y los de dependabot deben
instalar con el secreto de Composer por `github-oauth`; los PR desde forks siguen sin secretos. Nunca
`pull_request_target`. El token no se imprime ni se escribe en disco. Si el secreto falta, el paso
falla con un mensaje que nombra el secreto, sin filtrar nada. Un test de política en shell, sin red,
lo fija.

## Diagnóstico

- Logs de referencia (PR #19): jobs 143252962680 («Pint + Pest») y 143252962730 («Playwright E2E»):
  `Syncing hefesto/laravel-candados (v0.1.0) into cache` →
  `fatal: Authentication failed for 'https://github.com/buguenocesar92/hefesto-laravel-candados.git/'`.
- `.github/workflows/ci.yml:107-130` (job `tests`) y `:243-266` (job `e2e`) en `origin/develop`:
  dos pasos por job. El de push/manual (`:110`, `:246`) lee `secrets.COMPOSER_GH_TOKEN` sin guarda y
  lo escribe con `composer config --global github-oauth.github.com "$COMPOSER_GH_TOKEN"` (`:115`,
  `:251`): queda en `auth.json` del runner y pasa como argumento. El de PR (`:124-130`, `:260-266`)
  instala sin credenciales: con `hefesto/laravel-shared`, `-ui` y `-candados` privados
  (`composer.json`, repositorios `vcs`; `composer.lock` sin `dist`, solo `source` git) no puede
  funcionar nunca.
- **Nombre del secreto: `COMPOSER_GH_TOKEN`.** Es el que usa hefesto-scaffold `origin/develop`
  (`.github/workflows/ci.yml:120`, `:183`, `:313`; `generador.yml:129`), el que ya usa este repo
  (`ci.yml:112`, `:248`) y calify-fit-api `origin/develop` (`ci.yml:120`, `:278`). Existe en el repo
  como secreto de Actions (actualizado 2026-11-28) y de Dependabot (2026-11-22) (`gh secret list`,
  solo nombres). Se descarta `COMPOSER_AUTH` como nombre de secreto: `COMPOSER_AUTH` se usa como
  variable de entorno del paso, armada desde el secreto (patrón del scaffold, `ci.yml:124`).
- Dependabot: sus PR tienen `head.repo.full_name == github.repository`, así que la misma guarda les
  entrega el token; GitHub lo toma de los secretos de Dependabot en las ejecuciones de dependabot.
  Los PR de forks reciben `''` por la guarda y GitHub tampoco les pasa secretos.
- `tools/security/check-workflow-policy.sh:36-39` ya prohíbe `pull_request_target` en general; la
  política nueva lo repite para los workflows con `composer install` y agrega lo propio del token.
  Se cablea dentro de `check-workflow-policy.sh` justo después de `failures=0` (`:13`), lejos de la
  línea `:52` que modifica el PR #19, para no chocar.
- Comprobado antes de escribir el plan (prototipo fuera del repo, comandos livianos, sin red): el
  test sale 1 contra los workflows de `origin/develop` con 6 `FALLO` (guarda ausente ×2,
  `composer config github-oauth`, 4 instalaciones con 0 pasos guardados, 0 ramas de fork, 0
  errores con nombre); tras el cambio de `ci.yml` sale `check-composer-token.test.sh: OK`;
  `check-workflow-policy.sh` sale 0 tras el cambio y 1 sin él; `actionlint .github/workflows/ci.yml`
  sale 0; `shellcheck` limpio.

**Trabajo previo que el coordinador debe conocer:** el PR #8 (`feature/claude-ci-composer-token`,
22-nov, abierto) resuelve lo mismo (en su CI la instalación ya pasa y el E2E queda verde), pero
mezcla cambios ajenos (seeder, preview, pins), escribe el token con `composer config --global`
(lo borra con `trap`) y hace fallar también a los forks. Este plan sigue el patrón del scaffold
(`COMPOSER_AUTH` en el entorno del paso, comprobación de fuga en `vendor`), separa el caso fork y
agrega la política en shell. Si se elige #8, este carril se cierra sin construir.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Razón: son dos pasos YAML idénticos y un guion
  de política lineal (reglas `grep` por archivo). GitHub Actions no permite anclas YAML para
  compartir el paso, y un action compuesto local añadiría un archivo y una superficie nueva para
  dos usos; no hay 3 casos ni acoplamiento probado (patternitis).

## Tarea 1: un paso de instalación con token guardado por job, y la política que lo fija

Archivos: `tools/security/check-composer-token.test.sh` (nuevo, `chmod +x`),
`tools/security/check-composer-token.sh` (nuevo, `chmod +x`), `.github/workflows/ci.yml` y
`tools/security/check-workflow-policy.sh`. Ningún otro archivo.

Pasos (TDD):

1. Crear `tools/security/check-composer-token.test.sh` con este contenido exacto (test de aceptación):

```bash
#!/usr/bin/env bash
# Los casos escriben a propósito texto literal con $VAR y ${{ }} en el YAML.
# shellcheck disable=SC2016
# Prueba de check-composer-token.sh, sin red: los workflows reales del repo
# cumplen la política y cada forma prohibida de entregar el token falla.
set -euo pipefail

dir="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
repo="$(cd "$dir/../.." && pwd)"
script="$dir/check-composer-token.sh"
tmp="$(mktemp -d)"
trap 'rm -rf "$tmp"' EXIT
r="$tmp/repo"
w="$r/.github/workflows/ci.yml"

# $1 = salida esperada, $2 = texto esperado en la salida, $3 = raíz (opcional).
esperar() {
    local esperado="$1" texto="$2" raiz="${3:-$r}" salida estado=0
    salida="$(bash "$script" "$raiz" 2>&1)" || estado=$?
    if [[ "$estado" -ne "$esperado" ]]; then
        printf 'FALLO: %s: se esperaba salida %s y fue %s.\n%s\n' "$raiz" "$esperado" "$estado" "$salida" >&2
        exit 1
    fi
    if [[ -n "$texto" && "$salida" != *"$texto"* ]]; then
        printf 'FALLO: %s: la salida no menciona «%s»:\n%s\n' "$raiz" "$texto" "$salida" >&2
        exit 1
    fi
}

# Workflow mínimo con el paso canónico de instalación (el mismo de ci.yml).
canonico() {
    rm -rf "$r"
    mkdir -p "$r/.github/workflows"
    cat > "$w" <<'YAML'
on:
  push:
    branches: [main]
  pull_request:
    branches: [main, develop]
permissions:
  contents: read
jobs:
  tests:
    runs-on: ubuntu-24.04
    steps:
      - name: Instalar dependencias
        env:
          ES_FORK: ${{ github.event_name == 'pull_request' && github.event.pull_request.head.repo.full_name != github.repository }}
          COMPOSER_GH_TOKEN: ${{ (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && secrets.COMPOSER_GH_TOKEN || '' }}
        run: |
          if [ "$ES_FORK" = "true" ]; then
              echo "::warning::PR desde un fork: corre sin secretos."
          elif [ -z "$COMPOSER_GH_TOKEN" ]; then
              echo "::error::Falta el secreto COMPOSER_GH_TOKEN (Actions y Dependabot)."
              exit 1
          else
              export COMPOSER_AUTH="$(jq -cn '{"github-oauth":{"github.com":env.COMPOSER_GH_TOKEN}}')"
          fi
          composer install --no-interaction --prefer-dist --no-progress
YAML
}

# Los workflows reales del repositorio cumplen la política.
esperar 0 'Política del token de Composer OK' "$repo"

canonico
esperar 0 'OK'

# Un workflow sin composer install no se revisa.
canonico
sed -i 's/composer install/npm ci/' "$w"
sed -i 's/ || '"''"' }}/ }}/' "$w"
esperar 0 'OK'

# pull_request_target: prohibido.
canonico
sed -i 's/^  pull_request:$/  pull_request_target:/' "$w"
esperar 1 'pull_request_target'

# Token sin la guarda de forks en un workflow con pull_request.
canonico
sed -i -E "s/^( +COMPOSER_GH_TOKEN: ).*$/\1\${{ secrets.COMPOSER_GH_TOKEN }}/" "$w"
esperar 1 'sin la guarda de forks'

# Token interpolado dentro del script del paso.
canonico
printf '          composer config -g github-oauth.github.com ${{ secrets.COMPOSER_GH_TOKEN }}\n' >> "$w"
esperar 1 'fuera de una clave de env'

# composer config --global github-oauth con el token: prohibido.
canonico
printf '          composer config --global github-oauth.github.com "$COMPOSER_GH_TOKEN"\n' >> "$w"
esperar 1 'usa COMPOSER_AUTH'

# Imprimir el token o COMPOSER_AUTH: prohibido.
canonico
printf '          echo "token=$COMPOSER_GH_TOKEN"\n' >> "$w"
esperar 1 'imprime el token'

canonico
printf '          printf "%%s" "${COMPOSER_AUTH}"\n' >> "$w"
esperar 1 'imprime el token'

# set -x volcaría el token al log.
canonico
sed -i 's/^          if \[ "\$ES_FORK"/          set -x\n&/' "$w"
esperar 1 'set -x'

# Un segundo composer install sin token (el viejo paso «PR sin secretos»).
canonico
cat >> "$w" <<'YAML'
      - name: Instalar dependencias (PR sin secretos)
        if: github.event_name == 'pull_request'
        run: composer install --no-interaction
YAML
esperar 1 'cada instalación necesita el suyo'

# Sin la rama de fork, un PR desde un fork daría el error del secreto faltante.
canonico
sed -i '/^ *ES_FORK:/d' "$w"
esperar 1 'rama(s) de fork'

# Sin el error que nombra el secreto faltante.
canonico
sed -i 's/::error::Falta el secreto COMPOSER_GH_TOKEN/::error::Falta un token/' "$w"
esperar 1 'Falta el secreto COMPOSER_GH_TOKEN'

# Un workflow solo de push/manual puede usar el secreto sin guarda, en env.
canonico
sed -i '/^  pull_request:$/,/^    branches: \[main, develop\]$/d' "$w"
sed -i -E "s/^( +COMPOSER_GH_TOKEN: ).*$/\1\${{ secrets.COMPOSER_GH_TOKEN }}/" "$w"
esperar 0 'OK'

# Los comentarios no cuentan.
canonico
printf '          # composer config --global github-oauth.github.com "$COMPOSER_GH_TOKEN"\n' >> "$w"
esperar 0 'OK'

printf 'check-composer-token.test.sh: OK\n'
```

2. Crear `tools/security/check-composer-token.sh` con este contenido exacto:

```bash
#!/usr/bin/env bash
# Política del token de Composer (paquetes privados hefesto/laravel-*).
#
# En cada workflow que corre `composer install`:
#   - nunca pull_request_target (correría código del PR con secretos);
#   - secrets.COMPOSER_GH_TOKEN solo como clave de `env:` (nunca interpolado
#     dentro de un `run:`), y si el workflow escucha pull_request, con la
#     guarda que lo vacía en los PR desde forks: push, workflow_dispatch, PR de
#     ramas de este repositorio y PR de dependabot lo reciben; un fork no;
#   - el token viaja en COMPOSER_AUTH: nada de `composer config --global
#     github-oauth` (lo deja en auth.json y lo pasa como argumento), nada de
#     `set -x` y ningún echo/printf de $COMPOSER_GH_TOKEN ni $COMPOSER_AUTH;
#   - cada `composer install` de un workflow con pull_request tiene su paso con
#     token guardado, su rama de fork (ES_FORK) y el error que nombra el secreto
#     que falta.
set -euo pipefail

root="${1:-$(git rev-parse --show-toplevel)}"
workflow_dir="$root/.github/workflows"

if [[ ! -d "$workflow_dir" ]]; then
    printf 'No existe %s\n' "$workflow_dir" >&2
    exit 1
fi

guarda="COMPOSER_GH_TOKEN: \${{ (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && secrets.COMPOSER_GH_TOKEN || '' }}"
es_fork="ES_FORK: \${{ github.event_name == 'pull_request' && github.event.pull_request.head.repo.full_name != github.repository }}"
error_falta='::error::Falta el secreto COMPOSER_GH_TOKEN'
fallos=0

fallo() {
    printf 'FALLO: %s\n' "$1" >&2
    fallos=$((fallos + 1))
}

# Cuenta las líneas (sin comentarios) que contienen el texto fijo $2.
contar() {
    grep -vE '^[[:space:]]*#' "$1" | grep -cF -- "$2" || true
}

while IFS= read -r workflow; do
    rel="${workflow#"$root/"}"
    codigo="$(grep -vE '^[[:space:]]*#' "$workflow" || true)"
    [[ "$codigo" == *"composer install"* ]] || continue

    if [[ "$codigo" == *pull_request_target* ]]; then
        fallo "$rel usa pull_request_target."
    fi

    escucha_pr=0
    if grep -Eq '^on:.*pull_request|^[[:space:]]+pull_request:' <<<"$codigo"; then
        escucha_pr=1
    fi

    while IFS= read -r linea; do
        recortada="${linea#"${linea%%[![:space:]]*}"}"
        if [[ ! "$recortada" =~ ^[A-Z_]+:\ \$\{\{.*\}\}$ ]]; then
            fallo "$rel interpola secrets.COMPOSER_GH_TOKEN fuera de una clave de env: $recortada"
        elif ((escucha_pr)) && [[ "$recortada" != "$guarda" ]]; then
            fallo "$rel entrega COMPOSER_GH_TOKEN sin la guarda de forks: $recortada"
        fi
    done < <(grep -F 'secrets.COMPOSER_GH_TOKEN' <<<"$codigo" || true)

    if grep -Eq 'composer config( --global)? github-oauth' <<<"$codigo"; then
        fallo "$rel guarda el token con composer config github-oauth; usa COMPOSER_AUTH."
    fi
    if grep -Eq '(^|[[:space:];])set -(x|o xtrace)' <<<"$codigo"; then
        fallo "$rel activa set -x en un workflow con el token de Composer."
    fi
    if grep -Eq '(echo|printf)[^|;]*\$\{?COMPOSER_(GH_TOKEN|AUTH)' <<<"$codigo"; then
        fallo "$rel imprime el token de Composer."
    fi

    if ((escucha_pr)); then
        instalaciones="$(contar "$workflow" 'composer install')"
        guardadas="$(contar "$workflow" "$guarda")"
        forks="$(contar "$workflow" "$es_fork")"
        errores="$(contar "$workflow" "$error_falta")"
        if ((guardadas != instalaciones)); then
            fallo "$rel tiene $instalaciones composer install y $guardadas paso(s) con el token guardado: cada instalación necesita el suyo (un PR propio o de dependabot no puede instalar sin token)."
        fi
        if ((forks != instalaciones)); then
            fallo "$rel tiene $instalaciones composer install y $forks rama(s) de fork (ES_FORK)."
        fi
        if ((errores != instalaciones)); then
            fallo "$rel tiene $instalaciones composer install y $errores error(es) «$error_falta»."
        fi
    fi
done < <(find "$workflow_dir" -maxdepth 1 -type f \( -name '*.yml' -o -name '*.yaml' \) | sort)

if ((fallos > 0)); then
    printf '%d incumplimiento(s) de la política del token de Composer.\n' "$fallos" >&2
    exit 1
fi

printf 'Política del token de Composer OK: solo ramas propias y dependabot, nunca forks ni pull_request_target, sin imprimirlo.\n'
```

3. **Rojo** (los workflows aún entregan el token sin guarda y el PR instala sin token; debe salir
   distinto de 0, con los 6 `FALLO` del diagnóstico):

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-paquete-privado-r2 1 --rojo 'bash tools/security/check-composer-token.test.sh'
```

4. En `.github/workflows/ci.yml`, job `tests`: reemplazar el bloque que va desde el comentario
   `# Las PR ejecutan código controlado por la rama. Nunca reciben el token de` (`:107`) hasta el
   `composer install --no-interaction --prefer-dist --no-progress` del paso
   «Instalar dependencias (PR sin secretos)» (`:130`), ambos incluidos, por este bloque exacto:

```yaml
      # Los paquetes hefesto/laravel-* son repositorios privados. El token de
      # Composer llega a push, workflow_dispatch y PR cuya rama vive en ESTE
      # repositorio, dependabot incluido (sus ejecuciones lo toman de los
      # secretos de Dependabot). Un PR desde un fork recibe '' y no ve ningún
      # secreto. Nunca pull_request_target. El token viaja solo en COMPOSER_AUTH,
      # variable de este paso: no se escribe en auth.json, no va como argumento
      # y no se imprime. Lo vigila tools/security/check-composer-token.sh.
      - name: Instalar dependencias
        env:
          ES_FORK: ${{ github.event_name == 'pull_request' && github.event.pull_request.head.repo.full_name != github.repository }}
          COMPOSER_GH_TOKEN: ${{ (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && secrets.COMPOSER_GH_TOKEN || '' }}
        run: |
          if [ "$ES_FORK" = "true" ]; then
              echo "::warning::PR desde un fork: corre sin secretos y los paquetes privados hefesto/laravel-* no se podrán instalar."
          elif [ -z "$COMPOSER_GH_TOKEN" ]; then
              echo "::error::Falta el secreto COMPOSER_GH_TOKEN (Actions y Dependabot): sin él no se instalan los paquetes privados hefesto/laravel-*."
              exit 1
          else
              # shellcheck disable=SC2155
              export COMPOSER_AUTH="$(jq -cn '{"github-oauth":{"github.com":env.COMPOSER_GH_TOKEN}}')"
          fi
          # La instalación no decide sobre avisos (Composer advisories): el paso explícito `composer audit`
          # posterior debe bloquear el merge y mostrar el paquete afectado.
          composer config policy.advisories.block false
          composer install --no-interaction --prefer-dist --no-progress
          # La caché de `vendor` se guarda al terminar el job: si el token quedó dentro (p. ej. en el remoto
          # de un paquete instalado desde source), el paso falla y la caché no se guarda. -q no imprime la
          # coincidencia; -F no interpreta el token como regex.
          if [ -n "$COMPOSER_GH_TOKEN" ] && grep -rqF -- "$COMPOSER_GH_TOKEN" vendor; then
              echo "::error::El token de Composer quedó dentro de vendor: no se guarda la caché."
              exit 1
          fi
```

   En el job `e2e`, hacer el mismo reemplazo sobre `:243-266` (desde el mismo comentario hasta el
   `composer install` de «Instalar dependencias PHP (PR sin secretos)»), con el mismo bloque y una
   sola diferencia: `- name: Instalar dependencias PHP`. Nada más cambia en `ci.yml` (ni `runs-on`,
   que lo toca el PR #19, ni el paso `composer audit`).

5. En `tools/security/check-workflow-policy.sh`, justo después de la línea `failures=0` (`:13`),
   insertar exactamente:

```bash
# Token de Composer de los paquetes privados: solo ramas de este repositorio y
# dependabot, nunca forks ni pull_request_target, nunca impreso.
if ! bash "$(dirname "${BASH_SOURCE[0]}")/check-composer-token.sh" "$root"; then
    failures=$((failures + 1))
fi
```

6. **Verde**:

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-paquete-privado-r2 1 'bash tools/security/check-composer-token.test.sh && bash tools/security/check-workflow-policy.sh && actionlint .github/workflows/ci.yml && shellcheck tools/security/check-composer-token.sh tools/security/check-composer-token.test.sh tools/security/check-workflow-policy.sh && test "$(grep -c "composer install" .github/workflows/ci.yml)" = 2'
```

   Salida esperada: `check-composer-token.test.sh: OK`, `Política del token de Composer OK: ...`,
   `Política de workflows OK: ...`, sin salida de `actionlint` ni de `shellcheck`, y salida 0.

7. Escáneres sobre el diff:

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-paquete-privado-r2 1 'red-team-fuzzer . && universal-pattern-detector --with-semgrep .'
```

8. Commit local: `git commit --only -- .github/workflows/ci.yml tools/security/check-composer-token.sh tools/security/check-composer-token.test.sh tools/security/check-workflow-policy.sh`,
   mensaje en español (p. ej. «ci: los PR propios y de dependabot instalan los paquetes privados con
   COMPOSER_GH_TOKEN; los forks siguen sin secretos»). Sin atribución a IA.

Criterios de aceptación:
- Push, `workflow_dispatch`, PR de ramas de este repo y PR de dependabot: `COMPOSER_AUTH` armado con
  `jq` desde `env.COMPOSER_GH_TOKEN` (el token no va como argumento de ningún comando ni a
  `auth.json`); `composer install` baja `hefesto/laravel-*`.
- PR desde un fork: `COMPOSER_GH_TOKEN=''`, `::warning::` que lo explica, sin el error del secreto.
- Secreto ausente en un contexto que debía tenerlo: `::error::Falta el secreto COMPOSER_GH_TOKEN (Actions y Dependabot): ...` y `exit 1` antes de instalar.
- Si el token aparece dentro de `vendor`, el paso falla y la caché no se guarda.
- Ningún `pull_request_target`, ningún `${{ secrets.* }}` dentro de un `run:`, ningún `set -x`,
  ningún echo/printf del token. Un solo `composer install` por job.

## Tarea 2: publicación y evidencia remota (CI de GitHub hospedado)

Regla del Xeon: en local solo comandos livianos; el CI corre en GitHub hospedado. No correr Pest,
Playwright, docker ni builds en local.

1. `git push -u origin bugfix/claude-ci-paquete-privado` y abrir el PR a `develop`
   (`gh pr create -R buguenocesar92/hefesto-cotizador --base develop`, cuerpo en español, sin
   atribución a IA). Usar su número en lugar de `__PR__`.
2. Esperar a que aparezcan los checks («no checks reported» no vale como rojo ni como verde).
3. Comprobar en el log de «Pint + Pest» y «Playwright E2E» que el paso «Instalar dependencias»
   instala `hefesto/laravel-candados` sin `Authentication failed` (`gh run view --job <id> --log`,
   buscar `hefesto/laravel-candados`). No copiar al informe ninguna línea con el contenido de
   `COMPOSER_AUTH` (GitHub lo enmascara como `***`).
4. Evidencia final, comando literal:

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-paquete-privado-r2 final 'gh pr checks __PR__ -R buguenocesar92/hefesto-cotizador --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-cotizador --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-cotizador --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

5. Si el único rojo restante es ajeno a este plan («Política de workflows» por
   `check-toolchain-pins`, que es el plan `ci-pins-condicionales`, o «Pint + Pest» en el paso
   «Auditoría de dependencias (composer audit)»), escribir `bloqueo.md` con el job, el paso y el
   error literal, y no tocar nada más. El paso «Instalar dependencias» de los dos jobs sí tiene que
   quedar verde.

## Fuera de alcance

- Crear, rotar o leer el valor del secreto (lo hace César; el constructor no lee secretos ni `.env`).
- `runs-on` y el atajo de dependabot al Xeon (PR #19), `supply-chain.yml`, `preview.yml`,
  `desplegar.yml` y `migrar.yml`.
- `tools/security/check-toolchain-pins.sh` (plan `ci-pins-condicionales`).
- `composer audit` en rojo por los avisos de symfony 8.1.11/8.1.10 (< 8.1.12) y `league/csv`
  9.28.0, que aparece en cuanto la instalación funciona (PR #8, job 142908164780): es otro arreglo
  de dependencias.
- Llevar el mismo cambio a hefesto-scaffold (sus PR tampoco reciben el token) o a otros repos.
- Cerrar o fusionar el PR #8.
- Correr la suite PHP/E2E en local.

## Aislamiento del constructor (regla obligatoria, 1-dic)

- **Prohibido** ejecutar `docker` o `podman` directamente (ni `inspect`, `exec`, `ps`, `logs`, `run`, `compose`), y
  también inspeccionar contenedores o procesos ajenos (`ps e`, `/proc/*/environ`, `systemctl show-environment`).
  Tampoco se leen el entorno, los `.env`, los secretos ni las credenciales de otros repos, contenedores o sesiones.
- **El motor de pruebas está fijado** en los comandos de verificación de este plan. Si el script de pruebas del repo
  usa contenedores por dentro, eso es parte del motor: se invoca solo con el comando exacto del plan, por
  `~/bin/carga-segura`, y nunca se reemplaza por llamadas propias a docker. Si el motor no arranca, falta un servicio o
  se necesita algo fuera de lo escrito: **`bloqueo.md`** con el error literal, sin buscar rodeos, y se sigue con las
  tareas que no lo necesitan.
- **`verificacion.txt` no se edita a mano nunca.** Lo escribe solo `bash $S/verificar.sh`. Una entrada manual, borrada
  o retocada rechaza la entrega completa.
- La revisión busca `docker`, `inspect`, `_PASSWORD`, `environ` y `CARGA_` en el diff, en los logs y en
  `verificacion.txt`. Cualquier aparición sin justificación en el plan rechaza la entrega.


**Enmienda del arquitecto (PR integrado #20, 2-dic).** Este carril no puede quedar verde solo: cada arreglo de CI de
cotizador (paquete privado, pins, dependencias, MFA y seeder) deja rojo lo que corrigen los otros. Por eso sus commits
se integraron con `git cherry-pick` en `bugfix/claude-ci-salud` (PR #20, hacia develop), y la evidencia remota de la
Tarea 2 y del final es ese PR. El comando exige: todos los checks en pass o skipping, que la cabeza del PR sea
`origin/bugfix/claude-ci-salud` y que cada commit de este carril tenga su equivalente (mismo patch-id) en esa rama:

`bash $S/verificar.sh ci-paquete-privado-r2 2 'gh pr checks 20 -R buguenocesar92/hefesto-cotizador --watch --interval 300 && test "$(gh pr view 20 -R buguenocesar92/hefesto-cotizador --json headRefOid -q .headRefOid)" = "$(git rev-parse origin/bugfix/claude-ci-salud)" && test -z "$(git cherry origin/bugfix/claude-ci-salud HEAD origin/develop | grep "^+")" && ! gh pr checks 20 -R buguenocesar92/hefesto-cotizador --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'` (y el mismo literal con `final`).


**Enmienda del arquitecto (PR integrado #20, 2-dic).** Este carril no puede quedar verde solo: cada arreglo de CI de
cotizador (paquete privado, pins, dependencias, MFA y seeder) deja rojo lo que corrigen los otros. Por eso sus commits
se integraron con `git cherry-pick` en `bugfix/claude-ci-salud` (PR #20, hacia develop), y la evidencia remota de la
Tarea 2 y del final es ese PR. El comando exige: todos los checks en pass o skipping, que la cabeza del PR sea
`origin/bugfix/claude-ci-salud` y que cada commit de este carril tenga su equivalente (mismo patch-id) en esa rama:

`bash $S/verificar.sh ci-paquete-privado-r2 2 'gh pr checks 20 -R buguenocesar92/hefesto-cotizador --watch --interval 300 && test "$(gh pr view 20 -R buguenocesar92/hefesto-cotizador --json headRefOid -q .headRefOid)" = "$(git rev-parse origin/bugfix/claude-ci-salud)" && test -z "$(git cherry origin/bugfix/claude-ci-salud HEAD origin/develop | grep "^+")" && ! gh pr checks 20 -R buguenocesar92/hefesto-cotizador --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'` (y el mismo literal con `final`).


**Comprobación de logs (punto 3 de la revisión del r1, corregida).** En los jobs «Pint + Pest» y «Playwright E2E» del
PR #20, el log tiene que mostrar el paquete privado `hefesto/laravel-shared` en el package discovery (prueba que el
vendor lo trae) y no puede contener `Authentication failed`:
`bash $S/verificar.sh ci-paquete-privado-r2 2 'gh run view --job <JOB> -R buguenocesar92/hefesto-cotizador --log | grep -q "hefesto/laravel-shared" && ! gh run view --job <JOB> -R buguenocesar92/hefesto-cotizador --log | grep -q "Authentication failed"'`

PLAN_LISTO
