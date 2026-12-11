# ci-tests-reales: los tests de Caddy, cloudflared, docker compose y unshare corren de verdad en el CI del PR

> Regla de César del 2-dic, 02:30: sin CI/CD en el Xeon. Local solo el test puntual por carga-segura; la suite completa
> (y los tests reales de este carril) la corre el CI del PR en GitHub. Zona sensible (firewall/CI): el APROBADO queda
> provisional hasta la confirmación de Opus.

## Diagnóstico
- 25 guardas en `tests/*.bats` hacen `skip` cuando falta docker, docker compose, una imagen o `unshare -rn`
  (`grep -rnoE 'skip "sin (docker|docker compose|la imagen|unshare)[^"]*"' tests/*.bats`), en portal-tunel-compose,
  islas-ip-cliente, islas-cloudflared, islas-admin-vpn, borde, islas, hefesto-gw-compose y vpn-acceso-caddy.
- El job `bats` de `.github/workflows/ci.yml` no descarga `caddy:2.11.4-alpine` ni
  `cloudflare/cloudflared:2025.11.1@sha256:89ee50ef…` (las guardas dicen «no se descarga»), y en ubuntu-24.04
  `kernel.apparmor_restrict_unprivileged_userns=1` impide `unshare -rn`. Resultado: esos tests (Caddy real, firewall en
  netns, compose reales) se saltan también en GitHub; nunca corrieron en ningún lado.
- Digest del índice de `caddy:2.11.4-alpine` (registro Docker Hub, consultado el 3-dic):
  `sha256:6aeddd44c3078b0f9a35206472a11420648a79c184603ef95957d0a20044cb2b`.

## Patrones de diseño (Refactoring Guru)
¿Amerita un patrón? No. Es un paso de CI y una función de guarda de pocas líneas reutilizada por 25 llamadas; la
indirección que pide es una función, no una jerarquía.

## Decisiones
1. Las imágenes se descargan SOLO por digest y luego se etiquetan con el tag que leen los tests
   (`docker tag caddy:2.11.4-alpine@sha256:6aed… caddy:2.11.4-alpine`); cloudflared ya va por digest en el test.
2. La descarga y el sysctl van en un paso con `if: runner.environment == 'github-hosted'`: nunca en un runner propio.
3. Variable `TESTS_REALES=1` solo en ese caso, en el paso de `make test`
   (`TESTS_REALES: ${{ runner.environment == 'github-hosted' && '1' || '' }}`). Con `TESTS_REALES=1` las 25 guardas
   FALLAN en vez de saltar; sin ella (Xeon, local) siguen saltando.

## Tarea 1: guarda común `saltar_o_fallar` y conversión de las 25 guardas
En `tests/ayudante.bash` agregar exactamente:
```bash
# Guarda de entorno (ci-tests-reales, 2-dic): en local salta; con TESTS_REALES=1 (CI de GitHub, que prepara docker,
# imágenes por digest y user namespaces) falla, para que un test real nunca pase por saltado.
saltar_o_fallar() {
  if [[ ${TESTS_REALES:-} == 1 ]]; then
    printf 'TESTS_REALES=1: este test no se salta en el CI: %s\n' "$*" >&2
    return 1
  fi
  skip "$*"
}
```
Reemplazar en `tests/*.bats` cada `skip "sin docker…"`, `skip "sin docker compose…"`, `skip "sin la imagen …"` y
`skip "sin unshare …"` por `saltar_o_fallar "<mismo texto>"` (mismo mensaje, sin ningún otro cambio en el test).
Ningún otro `skip` se toca (age, zstd, conntrack, IPv6, NAT del núcleo quedan fuera).

Test de aceptación nuevo `tests/ci-tests-reales.bats` (literal):
```bash
#!/usr/bin/env bats
# ci-tests-reales: los tests de entorno corren de verdad en el CI y nunca pasan por saltados.
bats_require_minimum_version 1.5.0
load ayudante

CI_YML="$RAIZ/.github/workflows/ci.yml"
CADDY_DIGEST='caddy:2.11.4-alpine@sha256:6aeddd44c3078b0f9a35206472a11420648a79c184603ef95957d0a20044cb2b'

@test "guardas: ningún test salta por docker, compose, imagen o unshare sin pasar por saltar_o_fallar" {
  run grep -rnE 'skip "sin (docker|docker compose|la imagen|unshare)' "$RAIZ"/tests/*.bats
  [ "$status" -eq 1 ] || { echo "$output"; false; }
  [ "$(grep -rhoE 'saltar_o_fallar "sin (docker|docker compose|la imagen|unshare)' "$RAIZ"/tests/*.bats | wc -l)" -eq 25 ]
}

@test "guardas: sin TESTS_REALES el test se salta; con TESTS_REALES=1 falla y dice por qué" {
  local f="$BATS_TEST_TMPDIR/guarda.bats"
  printf '%s\n' '#!/usr/bin/env bats' "load $RAIZ/tests/ayudante" \
    '@test "sonda" { false || saltar_o_fallar "sin la imagen x en este equipo"; }' >"$f"
  run env -u TESTS_REALES bats "$f"
  [ "$status" -eq 0 ]
  [[ $output == *"# skip sin la imagen x"* ]]
  run env TESTS_REALES=1 bats "$f"
  [ "$status" -ne 0 ]
  [[ $output == *"not ok 1 sonda"* ]]
  [[ $output == *"TESTS_REALES=1: este test no se salta"* ]]
}
```
Comando literal (mismo para rojo y verde):
`~/bin/carga-segura ci-tests-reales-t1 -- env PATH=/usr/bin:$PATH bats -f '^guardas: ' tests/ci-tests-reales.bats`
Rojo: crea el archivo de test antes de tocar ayudante y las guardas (`--rojo`, sale distinto de 0). Verde tras el
cambio. Commit con `git commit --only`.

## Tarea 2: el job bats prepara imágenes por digest y user namespaces, solo en GitHub
En el job `bats` de `ci.yml`, antes del paso que corre `make test`, un paso nuevo, literal:
```yaml
      # ci-tests-reales (2-dic): sin esto los tests de Caddy, cloudflared y netns se saltaban también aquí. Solo en el
      # runner efímero de GitHub: nunca toca un runner propio. Imágenes solo por digest; el tag es el que leen los tests.
      - name: Preparar imágenes y user namespaces para los tests reales
        if: runner.environment == 'github-hosted'
        run: |
          set -euo pipefail
          docker pull "caddy:2.11.4-alpine@sha256:6aeddd44c3078b0f9a35206472a11420648a79c184603ef95957d0a20044cb2b"
          docker tag "caddy:2.11.4-alpine@sha256:6aeddd44c3078b0f9a35206472a11420648a79c184603ef95957d0a20044cb2b" caddy:2.11.4-alpine
          docker pull "cloudflare/cloudflared:2025.11.1@sha256:89ee50efb1e9cb2ae30281a8a404fed95eb8f02f0a972617526f8c5b417acae2"
          sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
          unshare -rn true
```
y en el paso que corre `make test`: `env: TESTS_REALES: ${{ runner.environment == 'github-hosted' && '1' || '' }}`
(si el paso ya tiene `env:`, se agrega la clave).

Agregar a `tests/ci-tests-reales.bats` (literal):
```bash
@test "ci: el job bats descarga las imágenes por digest, habilita userns y activa TESTS_REALES solo en GitHub" {
  local j paso cf
  j=$(yq -o json '.jobs.bats' "$CI_YML")
  paso=$(jq -c '.steps[] | select(.name == "Preparar imágenes y user namespaces para los tests reales")' <<<"$j")
  [ -n "$paso" ]
  [ "$(jq -r '.if' <<<"$paso")" = "runner.environment == 'github-hosted'" ]
  run jq -r '.run' <<<"$paso"
  [[ $output == *"docker pull \"$CADDY_DIGEST\""* ]]
  [[ $output == *"docker tag \"$CADDY_DIGEST\" caddy:2.11.4-alpine"* ]]
  cf=$(sed -n "s/^IMAGEN_CF='\(.*\)'$/\1/p" "$RAIZ/tests/islas-cloudflared.bats")
  [[ $cf == *@sha256:* ]]
  [[ $output == *"docker pull \"$cf\""* ]]
  [[ $output == *"sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0"* ]]
  # Ningún pull sin digest.
  run grep -E 'docker pull' <<<"$(jq -r '.run' <<<"$paso")"
  run grep -v '@sha256:[0-9a-f]\{64\}' <<<"$output"
  [ -z "$output" ]
  # El paso va antes de make test, y make test lleva TESTS_REALES condicionado.
  [ "$(jq '[.steps[].name] | index("Preparar imágenes y user namespaces para los tests reales")' <<<"$j")" -lt \
    "$(jq '[.steps[] | (.run // "") | test("make test")] | index(true)' <<<"$j")" ]
  [ "$(jq -r '.steps[] | select((.run // "") | test("make test")) | .env.TESTS_REALES' <<<"$j")" = \
    "\${{ runner.environment == 'github-hosted' && '1' || '' }}" ]
}
```
Comando literal (mismo para rojo y verde):
`~/bin/carga-segura ci-tests-reales-t2 -- env PATH=/usr/bin:$HOME/.local/bin:$PATH bats -f '^ci: ' tests/ci-tests-reales.bats`
Rojo antes de tocar ci.yml (`--rojo`, distinto de 0); verde después (yamllint lo corre el job Lint del PR). Commit.

## Saltos esperados en local
Ninguno en `tests/ci-tests-reales.bats`. Este carril NO corre localmente los 25 tests convertidos (sin docker en el
Xeon); los corre el CI del PR con TESTS_REALES=1, donde no pueden saltarse.

## Final
1. `bash $S/verificar.sh ci-tests-reales final 'red-team-fuzzer .'`
2. `bash $S/verificar.sh ci-tests-reales final 'universal-pattern-detector --with-semgrep .'`
3. Lo corre el arquitecto, no el constructor (Actions de la cuenta personal está sin billing: espera a que vuelva):
   `bash $S/verificar.sh ci-tests-reales final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping"'`

Si al correr de verdad en el CI falla alguno de los 25 tests, es un hallazgo real: el arquitecto lo lleva a un carril
aparte; este carril no lo arregla ni lo vuelve a saltar.

## Fuera de alcance
- Los `skip` de vpn-acceso-kernel (NAT del núcleo, IPv6, conntrack), age y zstd.
- Cambios a la lógica de los tests convertidos, a roles o a scripts. Ningún archivo fuera de tests/ y ci.yml.
- Sin docker en el Xeon. No subir CARGA_MAX_*. El constructor NO corre dentro de carga-segura.
- Prohibido correr o registrar `gh pr checks` o `gh run`. Si verificacion.txt tiene un bloque VERIFICAR inicio sin su
  fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

PLAN_LISTO
