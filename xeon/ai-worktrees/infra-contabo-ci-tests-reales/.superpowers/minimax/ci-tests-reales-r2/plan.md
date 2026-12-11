# ci-tests-reales: los tests de Caddy, cloudflared, docker compose y unshare corren de verdad en el CI del PR

> **r2 (3-dic):** el carril `ci-tests-reales` se bloqueó en la Tarea 1 (bloqueo.md de `ci-tests-reales`): el conteo de 25 incluía la sonda
> del propio `tests/ci-tests-reales.bats`. Única corrección: el conteo excluye ese archivo (test literal de abajo). La
> evidencia se arma desde cero en este slug `ci-tests-reales-r2`.
> - El árbol trae SIN commit el trabajo de la Tarea 1 del carril anterior: `tests/ayudante.bash`, las 25 guardas en 8
>   `tests/*.bats` y `tests/ci-tests-reales.bats` (sin seguimiento). Tarea 1, en este orden exacto (sin `git stash`: la
>   pila es compartida entre sesiones; si un paso falla, bloqueo.md y PARA):
>   0. antes de cualquier otro paso (regla de dev-8e): `make hooks && test "$(git config --get core.hooksPath)" = .githooks`.
>      Si falla: bloqueo.md y PARA; nunca sigas sin hooks. El pre-commit corre `gitleaks protect --staged`: ningún commit
>      de este plan se salta el hook (comprobado por el arquitecto el 3-dic: gitleaks sale 0 sobre los 10 archivos de la
>      Tarea 1, sobre `ci.yml` y sobre los bloques literales de la Tarea 2);
>   1. reescribe `tests/ci-tests-reales.bats` con el test literal de la Tarea 1 (el conteo nuevo);
>   2. en UNA línea: `P=/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r2/tarea1.patch && git diff --no-color --no-ext-diff -- tests/ayudante.bash tests/borde.bats tests/hefesto-gw-compose.bats tests/islas-admin-vpn.bats tests/islas-cloudflared.bats tests/islas-ip-cliente.bats tests/islas.bats tests/portal-tunel-compose.bats tests/vpn-acceso-caddy.bats > "$P" && test -s "$P" && git apply -R --check "$P" && git checkout -- tests/ayudante.bash tests/borde.bats tests/hefesto-gw-compose.bats tests/islas-admin-vpn.bats tests/islas-cloudflared.bats tests/islas-ip-cliente.bats tests/islas.bats tests/portal-tunel-compose.bats tests/vpn-acceso-caddy.bats`
>      (el parche queda en esa ruta fija, fuera de /tmp; nómbrala en bloqueo.md si paras después de este paso);
>   3. el comando de rojo literal de la Tarea 1;
>   4. en UNA línea: `P=/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r2/tarea1.patch && git apply "$P" && test "$(git diff --name-only | wc -l)" -eq 9 && test "$(git status --porcelain -- tests/ci-tests-reales.bats)" = "?? tests/ci-tests-reales.bats" && ! grep -q 'ci-tests-reales.bats' "$P"`
>      (deben volver los 9 archivos; el test nuevo sigue sin seguimiento y el parche no lo trae);
>   5. el verde con el mismo comando;
>   6. las dos comprobaciones del diff de la Tarea 1;
>   7. `git add tests/ci-tests-reales.bats` y el commit literal.
> - Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
> **Constructor (opción B, 4-dic):** `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-ci-tests-reales ci-tests-reales-r2` (Codex en sandbox escribe, el script verifica y commitea; nunca MiniMax). Los «bloqueo.md y PARA» de este plan, la espera de carga-segura y el chequeo de verificacion.txt los cumple el guion de la sección «Guion del ejecutor (opción B)»; las reglas siguen vigentes.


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

- Las 25 guardas convertidas (archivo:línea) y la imagen que pide cada una:
  `borde.bats:59` docker, `:60` imagen `$IMAGEN`=caddy:2.11.4-alpine (`:11`), `:126` compose;
  `hefesto-gw-compose.bats:14` compose; `islas-admin-vpn.bats:126` docker, `:127` imagen `$CADDY_IMAGEN`=caddy:2.11.4-alpine (`:10`);
  `islas-cloudflared.bats:101,128,140` compose, `:157` docker, `:158` imagen `$IMAGEN_CF` (cloudflared por digest, `:10`);
  `islas-ip-cliente.bats:119` docker, `:121` imagen `$CADDY_PRUEBA`=`${CADDY_IMAGEN_PRUEBA:-caddy:2.11.4-alpine}` (`:15`);
  `islas.bats:894,1104` unshare, `:1244,1323` docker, `:1246,1325` imagen `$imagen`=caddy:2.11.4-alpine (`:1245,1324`);
  `portal-tunel-compose.bats:44` compose, `:203` imagen `$CADDY_PRUEBA` (`:13`);
  `vpn-acceso-caddy.bats:125,275` docker, `:127,277` imagen `$CADDY_IMAGEN`=`${VPN_CADDY_IMAGEN:-caddy:2.11.4-alpine}` (`:12`).
  Comprobado por el arquitecto (3-dic) con `grep -nE '^ *(IMAGEN|CADDY_IMAGEN|CADDY_PRUEBA|imagen|IMAGEN_CF)='` sobre
  esos 7 archivos: no hay otras asignaciones que las listadas.
  Solo dos imágenes: caddy:2.11.4-alpine (= `roles/borde/defaults/main.yml:20-21`, versión + digest) y cloudflared.

- Módulos que el paso de preparación carga a mano (en un user namespace sin privilegios el núcleo no los carga solo):
  `nft_compat` (iptables-nft de ubuntu-24.04), `xt_owner` (`--uid-owner`, `tests/islas.bats:879`), `xt_conntrack`
  (`--ctstate`/`--ctorigdst`, `roles/firewall/templates/docker-user.rules.j2:20,70,73`), `xt_addrtype` (`addrtype`,
  `tests/islas.bats:656`) `ipt_REJECT` (`-j REJECT`, `tests/islas.bats:901`), `xt_comment` (`-m comment`,
  `roles/firewall/templates/islas-salida.rules.j2:16`, `vpn-pares.rules.j2:17`), `xt_tcpudp` (`-p tcp --dport`,
  `islas-salida.rules.j2:16`) e `ip_tables` (`-m icmp`, `vpn-pares.rules.j2:29`; lo cargan `tests/firewall.bats:26-28`
  y `tests/vpn-acceso-firewall.bats:146-151`, que con userns habilitado dejan de saltarse).

- `yamllint` (comando de la Tarea 2): comprobado por el arquitecto el 3-dic, `command -v yamllint` da
  `/home/cesar/.local/bin/yamllint` y `yamllint --version` da `yamllint 1.38.0` (instalado con pipx, Python 3.14.4).
  Los comandos de la Tarea 2 ponen `$HOME/.local/bin` primero en el PATH, así que no se agrega ninguna instalación;
  si igual no aparece, bloqueo.md y PARA (no instales nada).

## Datos de cliente: no
El carril solo toca tests y el workflow de CI; no lee ni manda datos de clientes, secretos ni `.env`.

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
CADDY_DIGEST="caddy:$(yq .borde_imagen_version "$RAIZ/roles/borde/defaults/main.yml")@$(yq .borde_imagen_digest "$RAIZ/roles/borde/defaults/main.yml")"

@test "guardas: ningún test salta por docker, compose, imagen o unshare sin pasar por saltar_o_fallar" {
  run grep -rnE 'skip "sin (docker|docker compose|la imagen|unshare)' "$RAIZ"/tests/*.bats
  [ "$status" -eq 1 ] || { echo "$output"; false; }
  # El propio archivo trae una sonda de saltar_o_fallar (test 2): se cuentan solo los demás .bats.
  local otros=()
  for f in "$RAIZ"/tests/*.bats; do [[ $f == */ci-tests-reales.bats ]] || otros+=("$f"); done
  [ "$(grep -hoE 'saltar_o_fallar "sin (docker|docker compose|la imagen|unshare)' "${otros[@]}" | wc -l)" -eq 25 ]
  # Y ninguna otra guarda (age, zstd, conntrack…) pasó a saltar_o_fallar: el total, con cualquier mensaje, es 25.
  [ "$(grep -hoE 'saltar_o_fallar "' "${otros[@]}" | wc -l)" -eq 25 ]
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
Comandos literales (la compuerta indexa tarea + comando; no cambies ni un carácter):
- Rojo (crea el archivo de test antes de tocar ayudante y las guardas; sale distinto de 0):
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r2 1 --rojo '~/bin/carga-segura ci-tests-reales-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f '"'"'^guardas: '"'"' tests/ci-tests-reales.bats'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r2 1 '~/bin/carga-segura ci-tests-reales-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f '"'"'^guardas: '"'"' tests/ci-tests-reales.bats'`
- Tras el verde, dos comprobaciones del diff (si alguna sale distinto de 0: bloqueo.md y PARA):
  - las guardas solo cambian `skip "` por `saltar_o_fallar "`, como igualdad exacta de multiconjuntos (cada línea quitada,
    con su `skip "` cambiado, calza una a una con una agregada; repetidas y vacías incluidas): `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r2 1 'diff <(git diff -U0 HEAD -- tests/*.bats | grep -vE "^(---|\+\+\+) " | grep "^-" | sed -E "s/^-(.*)skip \"/\1saltar_o_fallar \"/" | sort) <(git diff -U0 HEAD -- tests/*.bats | grep -vE "^(---|\+\+\+) " | grep "^+" | sed "s/^+//" | sort)'`
    (comprobado por el arquitecto el 3-dic sobre el árbol actual, con el trabajo sin commit: sale 0 sin diferencias;
    25 líneas quitadas, ninguna con dos `skip`, y ninguna línea cambiada fuera de las guardas);
  - `ayudante.bash` solo agrega líneas: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r2 1 'test "$(git diff HEAD -- tests/ayudante.bash | grep -c '"'"'^-[^-]'"'"')" -eq 0'`
- Commit (el test nuevo no tiene seguimiento: primero `git add`):
  `git add tests/ci-tests-reales.bats && git -c core.fsmonitor=false commit --only -m "tests: las guardas de docker, compose, imagen y unshare fallan en el CI (TESTS_REALES=1) en vez de saltar" -- tests/ci-tests-reales.bats tests/ayudante.bash tests/borde.bats tests/hefesto-gw-compose.bats tests/islas-admin-vpn.bats tests/islas-cloudflared.bats tests/islas-ip-cliente.bats tests/islas.bats tests/portal-tunel-compose.bats tests/vpn-acceso-caddy.bats`

## Tarea 2: el job bats prepara imágenes por digest y user namespaces, solo en GitHub
En el bloque `env:` global de `.github/workflows/ci.yml` (junto a `YQ_SHA256`), agregar literal:
```yaml
  # Imágenes de los tests reales (ci-tests-reales): solo por digest; el job bats las etiqueta con el tag que leen.
  CI_IMAGEN_CADDY: "caddy:2.11.4-alpine@sha256:6aeddd44c3078b0f9a35206472a11420648a79c184603ef95957d0a20044cb2b"
  CI_IMAGEN_CLOUDFLARED: >-
    cloudflare/cloudflared:2025.11.1@sha256:89ee50efb1e9cb2ae30281a8a404fed95eb8f02f0a972617526f8c5b417acae2
```
(el `>-` deja la línea de cloudflared en 108 columnas sin espacios: comprobado con el `.yamllint` del repo, que fija
120. Si `yamllint -s` igual la rechaza, escribe bloqueo.md y PARA: no cambies la regla).

En el job `bats`, justo antes del paso «Correr los tests (make test)», un paso nuevo, literal:
```yaml
      # ci-tests-reales: sin esto los tests de Caddy, cloudflared y netns también se saltaban aquí.
      # Solo en el runner efímero de GitHub, nunca en uno propio. Imágenes solo por digest.
      - name: Preparar imágenes y user namespaces para los tests reales
        if: runner.environment == 'github-hosted'
        run: |
          set -euo pipefail
          docker pull "$CI_IMAGEN_CADDY"
          docker tag "$CI_IMAGEN_CADDY" caddy:2.11.4-alpine
          docker pull "$CI_IMAGEN_CLOUDFLARED"
          docker image inspect "$CI_IMAGEN_CADDY" caddy:2.11.4-alpine "$CI_IMAGEN_CLOUDFLARED" > /dev/null
          for m in nft_compat ip_tables xt_owner xt_conntrack xt_addrtype xt_comment xt_tcpudp ipt_REJECT; do
            modinfo -n "$m" > /dev/null 2>&1 || echo "falta módulo: $m"
          done
          sudo modprobe -a nft_compat ip_tables xt_owner xt_conntrack xt_addrtype xt_comment xt_tcpudp ipt_REJECT
          sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
          unshare -rn true
```
y en el paso «Correr los tests (make test)» agregar:
```yaml
        env:
          TESTS_REALES: ${{ runner.environment == 'github-hosted' && '1' || '' }}
```

Agregar a `tests/ci-tests-reales.bats` (literal):
```bash
@test "ci: el job bats descarga las imágenes por digest, habilita userns y activa TESTS_REALES solo en GitHub" {
  local j paso cf v
  [ "$(yq '.env.CI_IMAGEN_CADDY' "$CI_YML")" = "$CADDY_DIGEST" ]
  cf=$(sed -n "s/^IMAGEN_CF='\(.*\)'$/\1/p" "$RAIZ/tests/islas-cloudflared.bats")
  [[ $cf == *@sha256:* ]]
  [ "$(yq '.env.CI_IMAGEN_CLOUDFLARED' "$CI_YML")" = "$cf" ]
  grep -qx "  $cf" "$RAIZ/roles/islas/defaults/main.yml"
  j=$(yq -o json '.jobs.bats' "$CI_YML")
  paso=$(jq -c '.steps[] | select(.name == "Preparar imágenes y user namespaces para los tests reales")' <<<"$j")
  [ -n "$paso" ]
  [ "$(jq -r '.if' <<<"$paso")" = "runner.environment == 'github-hosted'" ]
  run jq -r '.run' <<<"$paso"
  [[ $output == *'docker pull "$CI_IMAGEN_CADDY"'* ]]
  [[ $output == *'docker tag "$CI_IMAGEN_CADDY" caddy:2.11.4-alpine'* ]]
  [[ $output == *'docker pull "$CI_IMAGEN_CLOUDFLARED"'* ]]
  [ "$(head -n1 <<<"$output")" = "set -euo pipefail" ]
  [ "$(tail -n1 <<<"$output")" = "unshare -rn true" ]
  [[ $output == *"sudo modprobe -a nft_compat ip_tables xt_owner xt_conntrack xt_addrtype xt_comment xt_tcpudp ipt_REJECT"* ]]
  # Justo antes del modprobe, un bucle que no corta el paso y nombra el módulo que falte en el runner.
  [[ $output == *"for m in nft_compat ip_tables xt_owner xt_conntrack xt_addrtype xt_comment xt_tcpudp ipt_REJECT; do"* ]]
  [[ $output == *$'ipt_REJECT; do\n  modinfo -n "$m" > /dev/null 2>&1 || echo "falta módulo: $m"\ndone\nsudo modprobe -a '* ]]
  [[ $output == *'docker image inspect "$CI_IMAGEN_CADDY" caddy:2.11.4-alpine "$CI_IMAGEN_CLOUDFLARED"'* ]]
  [[ $output == *"sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0"* ]]
  # Todo docker pull del paso usa una variable del env global cuyo valor va por digest.
  while read -r v; do
    [[ $(yq ".env.$v" "$CI_YML") =~ @sha256:[0-9a-f]{64}$ ]] || { echo "pull sin digest: $v"; false; }
  done < <(jq -r '.run' <<<"$paso" | sed -n 's/^ *docker pull "\$\([A-Z_]*\)"$/\1/p')
  [ "$(jq -r '.run' <<<"$paso" | grep -c 'docker pull')" -eq 2 ]
  [ "$(jq -r '.run' <<<"$paso" | grep -cE 'docker pull "\$[A-Z_]+"$')" -eq 2 ]
  # El paso va antes de make test, y make test lleva TESTS_REALES condicionado.
  [ "$(jq '[.steps[].name] | index("Preparar imágenes y user namespaces para los tests reales")' <<<"$j")" -lt \
    "$(jq '[.steps[] | (.run // "") | test("make test")] | index(true)' <<<"$j")" ]
  [ "$(jq -r '.steps[] | select((.run // "") | test("make test")) | .env.TESTS_REALES' <<<"$j")" = \
    "\${{ runner.environment == 'github-hosted' && '1' || '' }}" ]
}
```
Y un segundo test (literal) que protege la lista de imágenes. En rojo también falla, porque `CI_IMAGEN_CLOUDFLARED`
aún no existe en ci.yml; pasa con el cambio de `ci.yml`:
```bash
@test "ci: cada guarda de imagen pide caddy:2.11.4-alpine o la cloudflared del CI, nada más" {
  local f v val cf n=0
  cf=$(yq '.env.CI_IMAGEN_CLOUDFLARED' "$CI_YML")
  for f in "$RAIZ"/tests/*.bats; do
    [[ $f == */ci-tests-reales.bats ]] && continue
    while read -r v; do
      n=$((n + 1))
      # Toda asignación de la variable en el archivo, sin comillas ni la forma ${X:-defecto}.
      while read -r val; do
        val=${val#\"}; val=${val%\"}; val=${val#\'}; val=${val%\'}
        [[ $val =~ ^\$\{[A-Z_]+:-(.*)\}$ ]] && val=${BASH_REMATCH[1]}
        [[ $val == caddy:2.11.4-alpine || $val == "$cf" ]] || { echo "$f: $v=$val"; false; }
      done < <(sed -n "s/^ *$v=\(.*\)$/\1/p" "$f")
      [ -n "$(sed -n "s/^ *$v=\(.*\)$/\1/p" "$f")" ] || { echo "$f: $v sin asignación"; false; }
    done < <(grep -oE 'saltar_o_fallar "sin la imagen \$[A-Za-z_]+' "$f" | sed 's/.*\$//' | sort -u)
  done
  [ "$n" -eq 7 ]
}
```
(`n` cuenta pares archivo-variable: borde/IMAGEN, islas-admin-vpn/CADDY_IMAGEN, islas-cloudflared/IMAGEN_CF,
islas-ip-cliente/CADDY_PRUEBA, islas/imagen, portal-tunel-compose/CADDY_PRUEBA, vpn-acceso-caddy/CADDY_IMAGEN.)

Comandos literales:
- Rojo: primero agrega los dos `@test "ci: …"` literales a `tests/ci-tests-reales.bats`, sin tocar ci.yml, y luego
  corre el comando de rojo; debe fallar en `[ "$(yq '.env.CI_IMAGEN_CADDY' "$CI_YML")" = "$CADDY_DIGEST" ]`: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r2 2 --rojo '~/bin/carga-segura ci-tests-reales-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bash -c '"'"'bats -f "^ci: " tests/ci-tests-reales.bats && bats tests/runners-ci.bats && yamllint --version | grep -q 1.38.0 && yamllint -s .github/workflows/ci.yml'"'"''`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r2 2 '~/bin/carga-segura ci-tests-reales-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bash -c '"'"'bats -f "^ci: " tests/ci-tests-reales.bats && bats tests/runners-ci.bats && yamllint --version | grep -q 1.38.0 && yamllint -s .github/workflows/ci.yml'"'"''`
- Tras el verde, comprobación del diff (si sale distinto de 0: bloqueo.md y PARA): `ci.yml` solo agrega líneas y el
  diff contra HEAD solo toca `ci.yml` y `tests/ci-tests-reales.bats` (la Tarea 1 ya commiteó `ayudante.bash`, los 8
  `.bats` y la primera versión de `tests/ci-tests-reales.bats`; `.superpowers/` está en `.gitignore`, línea 12):
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r2 2 'test "$(git diff HEAD -- .github/workflows/ci.yml | grep -c "^-[^-]")" -eq 0 && test -z "$(git diff --name-only HEAD | grep -vxE "\.github/workflows/ci\.yml|tests/ci-tests-reales\.bats")"'`
- Commit: `git -c core.fsmonitor=false commit --only -m "ci: el job bats descarga Caddy y cloudflared por digest, habilita userns y activa TESTS_REALES solo en GitHub" -- .github/workflows/ci.yml tests/ci-tests-reales.bats`

## Saltos esperados en local
Ninguno en `tests/ci-tests-reales.bats`. Este carril NO corre localmente los 25 tests convertidos (sin docker en el
Xeon); los corre el CI del PR con TESTS_REALES=1, donde no pueden saltarse.

## Final
1. `bash $S/verificar.sh ci-tests-reales-r2 final 'red-team-fuzzer .'`
2. `bash $S/verificar.sh ci-tests-reales-r2 final 'universal-pattern-detector --with-semgrep .'`
3. Lo corre el arquitecto, no el constructor (Actions de la cuenta personal está sin billing: espera a que vuelva):
   `bash $S/verificar.sh ci-tests-reales-r2 final 'P=$(gh pr view --json number -q .number) && timeout 5400 gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R buguenocesar92/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'`

Si el tope de 5400 s se agota (Actions sin ejecutar por billing), el arquitecto lo anota en bloqueo.md como «CI sin
ejecutar» y no registra verde. Antes del paso 3, el arquitecto (no el constructor): `git push -u origin bugfix/ci-tests-reales` y
`gh pr create --base main --head bugfix/ci-tests-reales --body-file <archivo>`.

`universal-pattern-detector` no analiza nada en este repo (solo .php/.ts/.js/.py, excluye tests/): su resultado no es
evidencia; queda por la regla general. La evidencia de lint es el `yamllint -s` de la Tarea 2 y el job Lint del PR.

4. Lo corre el arquitecto tras el paso 3 verde y prueba que los tests reales CORRIERON (un verde con TESTS_REALES
   vacío no vale). Cada comando registrado define su propio `R` (cada `verificar.sh` corre en su shell):
   - `R=$(gh run list --branch bugfix/ci-tests-reales --workflow CI --json databaseId,headSha -q "map(select(.headSha==\"$(git rev-parse HEAD)\"))[0].databaseId") && test -n "$R" && test "$(gh run view "$R" --json jobs -q '.jobs[]|select(.name=="Tests (bats)")|.steps[]|select(.name=="Preparar imágenes y user namespaces para los tests reales")|.conclusion')" = success`
   - `R=$(gh run list --branch bugfix/ci-tests-reales --workflow CI --json databaseId,headSha -q "map(select(.headSha==\"$(git rev-parse HEAD)\"))[0].databaseId") && test -n "$R" && J=$(gh run view "$R" --json jobs -q '.jobs[]|select(.name=="Tests (bats)")|.databaseId') && L=$(gh run view "$R" --job "$J" --log) && grep -qE 'TESTS_REALES: 1$' <<<"$L" && ! grep -qE '# skip sin (docker|docker compose|la imagen|unshare)' <<<"$L" && grep -qE '(^|[[:space:]])ok [0-9]+ imagen real: lee el token del archivo' <<<"$L" && ! grep -qE 'not ok [0-9]+ imagen real: lee el token del archivo' <<<"$L" && grep -qE '(^|[[:space:]])ok [0-9]+ plantilla sitios: Caddy real valida' <<<"$L" && ! grep -qE 'not ok [0-9]+ plantilla sitios: Caddy real valida' <<<"$L" && ! grep -qE '[[:space:]]not ok [0-9]+ ' <<<"$L" && ! grep -q 'TESTS_REALES=1: este test no se salta' <<<"$L" && ! grep -qE '# skip (unshare sin permisos|docker no está instalado|dockerd no está instalado)' <<<"$L"`
   Las dos comprobaciones se registran, cada una, con `verificar.sh ci-tests-reales-r2 final '<comando>'`.

Si el paso 3 o el 4 sale rojo, el arquitecto distingue:
- el paso «Preparar…» terminó en failure, o la salida trae `TESTS_REALES=1: este test no se salta`: defecto de la
  preparación de ESTE carril; r3 aquí. Si el log de «Preparar…» trae `falta módulo: X` (el kernel del runner no trae X y
  el `modprobe -a` corta el paso), el r3 cita el módulo X y la línea del log;
- falla de entorno del runner dentro de un test que corrió (permiso, módulo o binario ausente en el runner, p. ej.
  `iptables-restore` en `unshare -rn` o `docker run --read-only --user`), no una aserción sobre plantilla, rol o
  script: defecto de ESTE carril; r3 aquí, con la línea del log anotada;
- el log del paso «Preparar…» trae `toomanyrequests` (límite anónimo de Docker Hub): se relanza una vez con
  `gh run rerun <R> --failed`; si se repite, va a bloqueo.md como «límite de Docker Hub», sin r3;
- el job terminó por `timeout-minutes`: defecto de ESTE carril; r3 aquí subiendo `timeout-minutes` dentro de 60–85
  (rango de `tests/runners-ci.bats:85-86`), sin tocar `runners-ci.bats`;
- solo una aserción fallida sobre el comportamiento de roles, plantillas o scripts es hallazgo real: este carril queda
  BLOQUEADO (sin merge, nunca con main en rojo) hasta que se fusione el carril de arreglo que abre el arquitecto; el
  test se anota en bloqueo.md. Este carril no lo arregla ni lo vuelve a saltar.


Los tres jobs de `ci.yml` son obligatorios y deben quedar en `pass` por nombre exacto (regla de dev-8e del 3-dic): «skipping» no vale para ninguno.

## Guion del ejecutor (opción B)

Lo ejecuta `construir-b.py` en orden (cada bloque shell con `bash -euo pipefail`, `$S` y `$SLUG` exportados). Ninguna tarea necesita Codex: el código de la Tarea 1 es el trabajo de r1 que vuelve con el parche, y todo lo demás es texto literal del plan. Las líneas encadenadas con `&&` llevan `|| exit 1` porque bajo `set -e` un `&&` que falla antes del último comando no corta el bloque.

```guion tarea=0 fase=shell
# Paso 0 del encabezado r2: hooks activos antes de todo (|| exit 1: bajo set -e un && que falla a medias no corta).
make hooks && test "$(git config --get core.hooksPath)" = .githooks || exit 1
```

```guion tarea=1 fase=shell
# Paso 1: reescribe el test con el bloque literal de la Tarea 1 (conteo nuevo).
cat > tests/ci-tests-reales.bats <<'FIN_BATS'
#!/usr/bin/env bats
# ci-tests-reales: los tests de entorno corren de verdad en el CI y nunca pasan por saltados.
bats_require_minimum_version 1.5.0
load ayudante

CI_YML="$RAIZ/.github/workflows/ci.yml"
CADDY_DIGEST="caddy:$(yq .borde_imagen_version "$RAIZ/roles/borde/defaults/main.yml")@$(yq .borde_imagen_digest "$RAIZ/roles/borde/defaults/main.yml")"

@test "guardas: ningún test salta por docker, compose, imagen o unshare sin pasar por saltar_o_fallar" {
  run grep -rnE 'skip "sin (docker|docker compose|la imagen|unshare)' "$RAIZ"/tests/*.bats
  [ "$status" -eq 1 ] || { echo "$output"; false; }
  # El propio archivo trae una sonda de saltar_o_fallar (test 2): se cuentan solo los demás .bats.
  local otros=()
  for f in "$RAIZ"/tests/*.bats; do [[ $f == */ci-tests-reales.bats ]] || otros+=("$f"); done
  [ "$(grep -hoE 'saltar_o_fallar "sin (docker|docker compose|la imagen|unshare)' "${otros[@]}" | wc -l)" -eq 25 ]
  # Y ninguna otra guarda (age, zstd, conntrack…) pasó a saltar_o_fallar: el total, con cualquier mensaje, es 25.
  [ "$(grep -hoE 'saltar_o_fallar "' "${otros[@]}" | wc -l)" -eq 25 ]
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
FIN_BATS
# Paso 2: guarda el trabajo de r1 en el parche fijo y deja los 9 archivos como en HEAD (sin git stash).
P=/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r2/tarea1.patch && git diff --no-color --no-ext-diff -- tests/ayudante.bash tests/borde.bats tests/hefesto-gw-compose.bats tests/islas-admin-vpn.bats tests/islas-cloudflared.bats tests/islas-ip-cliente.bats tests/islas.bats tests/portal-tunel-compose.bats tests/vpn-acceso-caddy.bats > "$P" && test -s "$P" && git apply -R --check "$P" && git checkout -- tests/ayudante.bash tests/borde.bats tests/hefesto-gw-compose.bats tests/islas-admin-vpn.bats tests/islas-cloudflared.bats tests/islas-ip-cliente.bats tests/islas.bats tests/portal-tunel-compose.bats tests/vpn-acceso-caddy.bats || exit 1
trap 's=$?; [ "$s" -eq 0 ] || echo "PARADO tras el paso 2 de la Tarea 1: el trabajo de r1 está en /home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r2/tarea1.patch" >&2' EXIT
# Paso 3: rojo literal.
~/bin/carga-segura ci-tests-reales-r2-espera -- true
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r2 1 --rojo '~/bin/carga-segura ci-tests-reales-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f '"'"'^guardas: '"'"' tests/ci-tests-reales.bats'
# Paso 4: restaura el parche (vuelven los 9 archivos; el test nuevo sigue sin seguimiento y el parche no lo trae).
P=/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r2/tarea1.patch && git apply "$P" && test "$(git diff --name-only | wc -l)" -eq 9 && test "$(git status --porcelain -- tests/ci-tests-reales.bats)" = "?? tests/ci-tests-reales.bats" && ! grep -q 'ci-tests-reales.bats' "$P" || exit 1
```

```guion tarea=1 fase=shell
# Paso 5: verde. Paso 6: las dos comprobaciones del diff. Paso 7: git add y commit literal.
~/bin/carga-segura ci-tests-reales-r2-espera -- true
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r2 1 '~/bin/carga-segura ci-tests-reales-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f '"'"'^guardas: '"'"' tests/ci-tests-reales.bats'
~/bin/carga-segura ci-tests-reales-r2-espera -- true
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r2 1 'diff <(git diff -U0 HEAD -- tests/*.bats | grep -vE "^(---|\+\+\+) " | grep "^-" | sed -E "s/^-(.*)skip \"/\1saltar_o_fallar \"/" | sort) <(git diff -U0 HEAD -- tests/*.bats | grep -vE "^(---|\+\+\+) " | grep "^+" | sed "s/^+//" | sort)'
~/bin/carga-segura ci-tests-reales-r2-espera -- true
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r2 1 'test "$(git diff HEAD -- tests/ayudante.bash | grep -c '"'"'^-[^-]'"'"')" -eq 0'
test -z "$(git status --short -- . ':!.superpowers' ':!tests/ci-tests-reales.bats' ':!tests/ayudante.bash' ':!tests/borde.bats' ':!tests/hefesto-gw-compose.bats' ':!tests/islas-admin-vpn.bats' ':!tests/islas-cloudflared.bats' ':!tests/islas-ip-cliente.bats' ':!tests/islas.bats' ':!tests/portal-tunel-compose.bats' ':!tests/vpn-acceso-caddy.bats')"
git add tests/ci-tests-reales.bats && git -c core.fsmonitor=false commit --only -m "tests: las guardas de docker, compose, imagen y unshare fallan en el CI (TESTS_REALES=1) en vez de saltar" -- tests/ci-tests-reales.bats tests/ayudante.bash tests/borde.bats tests/hefesto-gw-compose.bats tests/islas-admin-vpn.bats tests/islas-cloudflared.bats tests/islas-ip-cliente.bats tests/islas.bats tests/portal-tunel-compose.bats tests/vpn-acceso-caddy.bats || exit 1
```

```guion tarea=2 fase=shell
# Rojo de la Tarea 2: agrega los dos @test "ci: …" literales, sin tocar ci.yml.
printf '\n' >> tests/ci-tests-reales.bats
cat >> tests/ci-tests-reales.bats <<'FIN_BATS'
@test "ci: el job bats descarga las imágenes por digest, habilita userns y activa TESTS_REALES solo en GitHub" {
  local j paso cf v
  [ "$(yq '.env.CI_IMAGEN_CADDY' "$CI_YML")" = "$CADDY_DIGEST" ]
  cf=$(sed -n "s/^IMAGEN_CF='\(.*\)'$/\1/p" "$RAIZ/tests/islas-cloudflared.bats")
  [[ $cf == *@sha256:* ]]
  [ "$(yq '.env.CI_IMAGEN_CLOUDFLARED' "$CI_YML")" = "$cf" ]
  grep -qx "  $cf" "$RAIZ/roles/islas/defaults/main.yml"
  j=$(yq -o json '.jobs.bats' "$CI_YML")
  paso=$(jq -c '.steps[] | select(.name == "Preparar imágenes y user namespaces para los tests reales")' <<<"$j")
  [ -n "$paso" ]
  [ "$(jq -r '.if' <<<"$paso")" = "runner.environment == 'github-hosted'" ]
  run jq -r '.run' <<<"$paso"
  [[ $output == *'docker pull "$CI_IMAGEN_CADDY"'* ]]
  [[ $output == *'docker tag "$CI_IMAGEN_CADDY" caddy:2.11.4-alpine'* ]]
  [[ $output == *'docker pull "$CI_IMAGEN_CLOUDFLARED"'* ]]
  [ "$(head -n1 <<<"$output")" = "set -euo pipefail" ]
  [ "$(tail -n1 <<<"$output")" = "unshare -rn true" ]
  [[ $output == *"sudo modprobe -a nft_compat ip_tables xt_owner xt_conntrack xt_addrtype xt_comment xt_tcpudp ipt_REJECT"* ]]
  # Justo antes del modprobe, un bucle que no corta el paso y nombra el módulo que falte en el runner.
  [[ $output == *"for m in nft_compat ip_tables xt_owner xt_conntrack xt_addrtype xt_comment xt_tcpudp ipt_REJECT; do"* ]]
  [[ $output == *$'ipt_REJECT; do\n  modinfo -n "$m" > /dev/null 2>&1 || echo "falta módulo: $m"\ndone\nsudo modprobe -a '* ]]
  [[ $output == *'docker image inspect "$CI_IMAGEN_CADDY" caddy:2.11.4-alpine "$CI_IMAGEN_CLOUDFLARED"'* ]]
  [[ $output == *"sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0"* ]]
  # Todo docker pull del paso usa una variable del env global cuyo valor va por digest.
  while read -r v; do
    [[ $(yq ".env.$v" "$CI_YML") =~ @sha256:[0-9a-f]{64}$ ]] || { echo "pull sin digest: $v"; false; }
  done < <(jq -r '.run' <<<"$paso" | sed -n 's/^ *docker pull "\$\([A-Z_]*\)"$/\1/p')
  [ "$(jq -r '.run' <<<"$paso" | grep -c 'docker pull')" -eq 2 ]
  [ "$(jq -r '.run' <<<"$paso" | grep -cE 'docker pull "\$[A-Z_]+"$')" -eq 2 ]
  # El paso va antes de make test, y make test lleva TESTS_REALES condicionado.
  [ "$(jq '[.steps[].name] | index("Preparar imágenes y user namespaces para los tests reales")' <<<"$j")" -lt \
    "$(jq '[.steps[] | (.run // "") | test("make test")] | index(true)' <<<"$j")" ]
  [ "$(jq -r '.steps[] | select((.run // "") | test("make test")) | .env.TESTS_REALES' <<<"$j")" = \
    "\${{ runner.environment == 'github-hosted' && '1' || '' }}" ]
}

@test "ci: cada guarda de imagen pide caddy:2.11.4-alpine o la cloudflared del CI, nada más" {
  local f v val cf n=0
  cf=$(yq '.env.CI_IMAGEN_CLOUDFLARED' "$CI_YML")
  for f in "$RAIZ"/tests/*.bats; do
    [[ $f == */ci-tests-reales.bats ]] && continue
    while read -r v; do
      n=$((n + 1))
      # Toda asignación de la variable en el archivo, sin comillas ni la forma ${X:-defecto}.
      while read -r val; do
        val=${val#\"}; val=${val%\"}; val=${val#\'}; val=${val%\'}
        [[ $val =~ ^\$\{[A-Z_]+:-(.*)\}$ ]] && val=${BASH_REMATCH[1]}
        [[ $val == caddy:2.11.4-alpine || $val == "$cf" ]] || { echo "$f: $v=$val"; false; }
      done < <(sed -n "s/^ *$v=\(.*\)$/\1/p" "$f")
      [ -n "$(sed -n "s/^ *$v=\(.*\)$/\1/p" "$f")" ] || { echo "$f: $v sin asignación"; false; }
    done < <(grep -oE 'saltar_o_fallar "sin la imagen \$[A-Za-z_]+' "$f" | sed 's/.*\$//' | sort -u)
  done
  [ "$n" -eq 7 ]
}
FIN_BATS
test -z "$(git diff --name-only -- .github/workflows/ci.yml)"
~/bin/carga-segura ci-tests-reales-r2-espera -- true
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r2 2 --rojo '~/bin/carga-segura ci-tests-reales-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bash -c '"'"'bats -f "^ci: " tests/ci-tests-reales.bats && bats tests/runners-ci.bats && yamllint --version | grep -q 1.38.0 && yamllint -s .github/workflows/ci.yml'"'"''
```

```guion tarea=2 fase=shell
# ci.yml: env global tras YQ_SHA256, paso «Preparar…» justo antes de «Correr los tests (make test)» y su env
# TESTS_REALES; los tres textos son los bloques literales de la Tarea 2 (inserción determinista, falla si el ancla no es única).
python3 - <<'FIN_PY'
p = '.github/workflows/ci.yml'
t = open(p, encoding='utf-8').read()
ENV = r'''  # Imágenes de los tests reales (ci-tests-reales): solo por digest; el job bats las etiqueta con el tag que leen.
  CI_IMAGEN_CADDY: "caddy:2.11.4-alpine@sha256:6aeddd44c3078b0f9a35206472a11420648a79c184603ef95957d0a20044cb2b"
  CI_IMAGEN_CLOUDFLARED: >-
    cloudflare/cloudflared:2025.11.1@sha256:89ee50efb1e9cb2ae30281a8a404fed95eb8f02f0a972617526f8c5b417acae2
'''
PASO = r'''      # ci-tests-reales: sin esto los tests de Caddy, cloudflared y netns también se saltaban aquí.
      # Solo en el runner efímero de GitHub, nunca en uno propio. Imágenes solo por digest.
      - name: Preparar imágenes y user namespaces para los tests reales
        if: runner.environment == 'github-hosted'
        run: |
          set -euo pipefail
          docker pull "$CI_IMAGEN_CADDY"
          docker tag "$CI_IMAGEN_CADDY" caddy:2.11.4-alpine
          docker pull "$CI_IMAGEN_CLOUDFLARED"
          docker image inspect "$CI_IMAGEN_CADDY" caddy:2.11.4-alpine "$CI_IMAGEN_CLOUDFLARED" > /dev/null
          for m in nft_compat ip_tables xt_owner xt_conntrack xt_addrtype xt_comment xt_tcpudp ipt_REJECT; do
            modinfo -n "$m" > /dev/null 2>&1 || echo "falta módulo: $m"
          done
          sudo modprobe -a nft_compat ip_tables xt_owner xt_conntrack xt_addrtype xt_comment xt_tcpudp ipt_REJECT
          sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
          unshare -rn true
'''
ENVSTEP = r'''        env:
          TESTS_REALES: ${{ runner.environment == 'github-hosted' && '1' || '' }}
'''
A = '  YQ_SHA256: "129534601871538efe0ba4c5e62a34fb1d5f469bcb975c4fddeb467d82974973"\n'
B = '      - name: Correr los tests (make test)\n        run: make test\n'
assert t.count(A) == 1 and t.count(B) == 1, 'ancla de ci.yml ausente o repetida'
t = t.replace(A, A + ENV).replace(B, PASO + '\n' + B + ENVSTEP)
open(p, 'w', encoding='utf-8').write(t)
FIN_PY
~/bin/carga-segura ci-tests-reales-r2-espera -- true
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r2 2 '~/bin/carga-segura ci-tests-reales-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bash -c '"'"'bats -f "^ci: " tests/ci-tests-reales.bats && bats tests/runners-ci.bats && yamllint --version | grep -q 1.38.0 && yamllint -s .github/workflows/ci.yml'"'"''
~/bin/carga-segura ci-tests-reales-r2-espera -- true
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r2 2 'test "$(git diff HEAD -- .github/workflows/ci.yml | grep -c "^-[^-]")" -eq 0 && test -z "$(git diff --name-only HEAD | grep -vxE "\.github/workflows/ci\.yml|tests/ci-tests-reales\.bats")"'
test -z "$(git status --short -- . ':!.superpowers' ':!.github/workflows/ci.yml' ':!tests/ci-tests-reales.bats')"
git -c core.fsmonitor=false commit --only -m "ci: el job bats descarga Caddy y cloudflared por digest, habilita userns y activa TESTS_REALES solo en GitHub" -- .github/workflows/ci.yml tests/ci-tests-reales.bats
```

```guion tarea=final fase=shell
# Final LOCAL (pasos 1 y 2). Los pasos 3 y 4 (gh pr checks, gh run) los corre el arquitecto: no van aquí.
~/bin/carga-segura ci-tests-reales-r2-espera -- true
bash $S/verificar.sh ci-tests-reales-r2 final 'red-team-fuzzer .'
~/bin/carga-segura ci-tests-reales-r2-espera -- true
bash $S/verificar.sh ci-tests-reales-r2 final 'universal-pattern-detector --with-semgrep .'
```

```guion tarea=final fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
```


## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Codex en solo lectura registrada en
`.superpowers/minimax/ci-tests-reales-r2/critica-codex-1.md` y sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain.
Veredicto literal:

> Revisión completada en solo lectura. No encontré defectos reales en el plan, sus bloques del ejecutor ni las referencias de código citadas.
>
> VEREDICTO: APROBADO

## Fuera de alcance
- Guardas de entorno con otro texto, que este carril NO convierte (quedan con `skip`, pero el paso 4 del Final exige
  que no aparezcan saltadas en el log del CI): `tests/firewall.bats:26` («unshare sin permisos en este entorno»),
  `tests/vpn-acceso-firewall.bats:146` («unshare sin permisos en este entorno (lo cubre …)»), `tests/docker.bats:46`
  («dockerd no está instalado…»), `tests/docker.bats:76` y `:90` («docker no está instalado…»). Además
  `tests/docker.bats:40-42` (`if command -v dockerd …; then … fi`) se omite en silencio: pendiente de otro carril.
- Los `skip` de vpn-acceso-kernel (NAT del núcleo, IPv6, conntrack), age y zstd.
- Cambios a la lógica de los tests convertidos, a roles o a scripts. Ningún archivo fuera de tests/ y ci.yml.
- Sin docker en el Xeon. No subir CARGA_MAX_*. El constructor NO corre dentro de carga-segura.
- El constructor tiene prohibido correr o registrar `gh pr checks`, `gh run`, `git push` y `gh pr create`; los pasos
  3 y 4 del Final los corre y registra solo el arquitecto. Si verificacion.txt tiene un bloque VERIFICAR inicio sin su
  fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

PLAN_LISTO
