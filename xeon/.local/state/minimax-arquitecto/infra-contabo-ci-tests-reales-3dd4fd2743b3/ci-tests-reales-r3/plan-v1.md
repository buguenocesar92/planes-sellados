# Plan ci-tests-reales-r3: re-evidencia de las Tareas 1–2 de r2 y dos tests de netns que cargan reglas con uid no mapeados

> **r3 (4-dic): re-evidencia de r2 más la Tarea 3 (dos líneas de un test y un test estático; ningún archivo de
> producción): un solo commit.** El CI de r2 (run 47278299083, PR Hefesto-spa/infra-contabo#82) corrió por fin los tests
> reales (`TESTS_REALES=1`) y dejó dos fallas del **arnés de tests** en `tests/islas.bats`, que la lista de decisiones del
> Final de r2 clasifica como «falla de entorno del runner dentro de un test que corrió (… `iptables-restore` en
> `unshare -rn` …): defecto de ESTE carril; r3 aquí»:
> - test 977 (`tests/islas.bats:891-902`): `:898` `sed -E 's/--uid-owner [0-9]+/--uid-owner 0/'` no cubre rangos. La
>   plantilla `roles/firewall/templates/islas-salida.rules.j2` genera `--uid-owner 2100-2199`, que queda `0-2199`; el uid
>   superior no está mapeado en `unshare -rn` → EINVAL en RULE_APPEND. Además `:900` `[ "$status" -eq 0 ]` no muestra la
>   salida de `iptables-restore`.
> - test 988 (`tests/islas.bats:1101-1125`): `:1108` la segunda sustitución `s/! --uid-owner 0/--uid-owner 65000/` carga
>   el uid 65000, no mapeado en el userns → `iptables-restore v1.8.10 (nf_tables): line 5: RULE_APPEND failed (Invalid
>   argument): rule in chain ufw-before-output`.
>
> **Decisión del coordinador (4-dic):** r3 rehace con `verificar.sh`, en el slug `ci-tests-reales-r3`, los rojos y verdes
> de las Tareas 1 y 2 de r2 sobre HEAD (para que la evidencia quede entera en el espejo de r3) y agrega la Tarea 3. **No**
> se borra ni se toca ningún espejo, ni el `verificacion.txt`, `reporte.md` o `revision-*.md` de r2 (ni de
> `ci-tests-reales`).
> - **HEAD esperado: `fefa78c`** (rama `bugfix/ci-tests-reales`, PR #82 con base `main`). Si al empezar HEAD no es
>   `fefa78c`: `git log --oneline -5` y salida 1 (bloqueo.md, PARA). Al cerrar, HEAD = `fefa78c` + 1 commit
>   (`git rev-list --count fefa78c..HEAD` = 1, el de la Tarea 3, que solo toca `tests/islas.bats` y
>   `tests/ci-tests-reales.bats`).
> - **Sellado antes de construir; base de la revisión = la de r2: `d21aff7c9de903ad85087d821ef9ace9a3863005`** (merge
>   #72, padre de `993da24`). El arquitecto sella antes de construir con ARQ_CRITICA_PLAN=0 y base.txt d21aff7
>   (`ARQ_CRITICA_PLAN=0 bash /home/cesar/ai-worktrees/_planes/infra-dev78/sellar-r2.sh infra-contabo-ci-tests-reales ci-tests-reales-r3 d21aff7`,
>   o a mano tras `sellar`: `git rev-parse d21aff7 > "$STATE/base.txt"`) y comprueba que el estado de
>   `ci-tests-reales-r3` tenga `plan.md` y `base.txt`. Así `revisar` ve el diff completo del carril (3 commits con el de la
>   Tarea 3). El constructor no toca `base.txt`.
> - Commits del carril sobre la base (ya hechos, ninguno se repite): `993da24` Tarea 1 · `fefa78c` Tarea 2.
> - **Rojos de re-evidencia:** con los tests de HEAD, SOLO los archivos que la tarea cambió (salvo
>   `tests/ci-tests-reales.bats`, que es el test) vuelven a la versión inmediatamente anterior a su commit
>   (`git checkout d21aff7 -- <9 archivos>` para la Tarea 1; `git checkout 993da24 -- .github/workflows/ci.yml` para la
>   Tarea 2), `verificar.sh … N --rojo`, y `git checkout HEAD -- <archivos>` en el mismo bloque, con `trap`. Árbol limpio
>   después de cada bloque. Nunca se commitea ese estado.
> - Verdes: los mismos de r2 con el slug `ci-tests-reales-r3` y los nombres de carga-segura con `-r3-`. Única
>   adaptación: las comprobaciones del diff de r2 comparaban contra `HEAD` el trabajo sin commit; con todo ya commiteado
>   ese diff es vacío y pasarían sin probar nada, así que en r3 comparan los commits (`d21aff7 993da24` y
>   `993da24 fefa78c`) y la de las guardas excluye `tests/ci-tests-reales.bats` (en r2 no tenía seguimiento; en
>   `993da24` es un archivo nuevo, todo líneas agregadas). Comprobado por el arquitecto el 4-dic sobre esos commits: las
>   tres salen 0 (25 líneas quitadas en las guardas, 0 en `ayudante.bash`, 0 en `ci.yml`, ningún archivo fuera de
>   `ci.yml` y `tests/ci-tests-reales.bats` en `993da24..fefa78c`).
> - **Docker no permitido** (no hay `## Docker permitido`). **No hay bloques `codigo`:** toda edición es un bloque
>   python o un `cat >>` determinista del guion.
> - **Constructor (opción B, 4-dic):** `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-ci-tests-reales ci-tests-reales-r3`
>   (corre los bloques de «Guion del ejecutor (opción B)»; nunca MiniMax). Con la opción B, las reglas de abajo para el
>   «constructor» (esperas de carga-segura, bloqueo.md y PARAR, bloque VERIFICAR abierto, anotar en reporte.md los rojos
>   que no salen así) las cumplen el guion y `construir-b.py`; siguen vigentes.
> - Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: bloqueo.md con la línea y PARA.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

> Regla de César del 2-dic, 02:30: sin CI/CD en el Xeon. Local solo el test puntual por carga-segura; la suite completa
> (y los tests reales de este carril) la corre el CI del PR en GitHub. Zona sensible (firewall/CI): el APROBADO queda
> provisional hasta la confirmación de Opus.

Repo: `infra-contabo` (Hefesto). Worktree: `/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales`, rama
`bugfix/ci-tests-reales` desde `main` @ d21aff7 (PR #82).

## Diagnóstico

- El Xeon no puede correr `unshare -rn` (escribir `uid_map` no está permitido): los tests 977 y 988 de `tests/islas.bats`
  se SALTAN en local (`saltar_o_fallar` sin `TESTS_REALES`). La evidencia real de rojo y verde de esos dos tests es el CI
  del PR (run 47278299083 en rojo; el del commit de la Tarea 3, en verde). En local la Tarea 3 se prueba con un test
  estático sobre el texto de `tests/islas.bats`.
- Test 977 (`tests/islas.bats:891-902`, «firewall isla→isla: iptables-restore acepta el bloque (en un netns propio, sin
  tocar el host)»): `:896` `iptables-restore --test` pasa (no carga), pero `:898` deja `--uid-owner 0-2199` en las reglas
  que vienen de rangos y `:899` falla al cargar. Arreglo: `s/--uid-owner [0-9]+(-[0-9]+)?/--uid-owner 0/` (la misma
  expresión que ya usa `:1108`) y `:900` pasa a `[ "$status" -eq 0 ] || { echo "$output"; false; }`.
- Test 988 (`tests/islas.bats:1101-1125`, «firewall islas: en un netns, el uid de isla no abre un puerto local y sí el
  resolver (iptables real)»): `:1108` hace dos sustituciones; la segunda convierte el salto
  `-m owner ! --uid-owner 0 -j ISLAS-SALIDA` en `--uid-owner 65000`, uid no mapeado → EINVAL. Arreglo: quitar la segunda
  sustitución y dejar solo `s/--uid-owner [0-9]+(-[0-9]+)?/--uid-owner 0/`. El comportamiento del test se conserva: tanto
  `! --uid-owner 0` como `--uid-owner 65000` NO calzan con el proceso de prueba (uid 0 en el netns), así que en ambos
  casos ese salto no lo lleva a ISLAS-SALIDA; lo que cierra 127.0.0.1:8000 y abre el resolver son las reglas de
  `--uid-owner` de las islas, que la primera sustitución carga con uid 0.
- `tests/islas.bats` en HEAD tiene **87** líneas `@test` (`grep -c '@test' tests/islas.bats`, contado por el arquitecto
  el 4-dic); la Tarea 3 no agrega ni quita tests ahí. `tests/ci-tests-reales.bats` tiene 4 y pasa a 5.

## Datos de cliente: no

El carril solo toca tests y el workflow de CI; no lee ni manda datos de clientes, secretos ni `.env`.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Son dos sustituciones de `sed` en un test y un test estático de pocas líneas.

## Tarea 1 (re-evidencia de r2): guarda común `saltar_o_fallar` y conversión de las 25 guardas

Sin cambios: el código está en `993da24` (`tests/ayudante.bash`, 8 `tests/*.bats` y `tests/ci-tests-reales.bats`). Solo
se rehace la evidencia.

1. Rojo: con los tests de HEAD, `git checkout d21aff7 -- tests/ayudante.bash tests/borde.bats tests/hefesto-gw-compose.bats tests/islas-admin-vpn.bats tests/islas-cloudflared.bats tests/islas-ip-cliente.bats tests/islas.bats tests/portal-tunel-compose.bats tests/vpn-acceso-caddy.bats`
   (versión anterior a `993da24`; `tests/ci-tests-reales.bats` queda en HEAD) y:
   `bash $S/verificar.sh ci-tests-reales-r3 1 --rojo '~/bin/carga-segura ci-tests-reales-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f '"'"'^guardas: '"'"' tests/ci-tests-reales.bats'`
   → el comando falla (sale 0 el verificar). Restaurar con `git checkout HEAD -- <esos 9>` en el mismo bloque (con `trap`).
   Esperado: `not ok` en los dos tests «guardas: …» (quedan los `skip "sin …"` y `saltar_o_fallar` no existe).
2. Verde, con todo en HEAD:
   `bash $S/verificar.sh ci-tests-reales-r3 1 '~/bin/carga-segura ci-tests-reales-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f '"'"'^guardas: '"'"' tests/ci-tests-reales.bats'`
3. Comprobaciones del diff de `993da24` (r3: contra los commits, ver cabecera):
   - las guardas solo cambian `skip "` por `saltar_o_fallar "` (igualdad exacta de multiconjuntos):
     `bash $S/verificar.sh ci-tests-reales-r3 1 'diff <(git diff -U0 d21aff7 993da24 -- "tests/*.bats" ":!tests/ci-tests-reales.bats" | grep -vE "^(---|\+\+\+) " | grep "^-" | sed -E "s/^-(.*)skip \"/\1saltar_o_fallar \"/" | sort) <(git diff -U0 d21aff7 993da24 -- "tests/*.bats" ":!tests/ci-tests-reales.bats" | grep -vE "^(---|\+\+\+) " | grep "^+" | sed "s/^+//" | sort) && test "$(git diff -U0 d21aff7 993da24 -- "tests/*.bats" ":!tests/ci-tests-reales.bats" | grep -vE "^(---|\+\+\+) " | grep -c "^-")" -eq 25'`
   - `ayudante.bash` solo agrega líneas:
     `bash $S/verificar.sh ci-tests-reales-r3 1 'test "$(git diff d21aff7 993da24 -- tests/ayudante.bash | grep -c '"'"'^-[^-]'"'"')" -eq 0'`
4. Commit: ya hecho en `993da24`; NO se repite.

## Tarea 2 (re-evidencia de r2): el job bats prepara imágenes por digest y user namespaces, solo en GitHub

Sin cambios: el código está en `fefa78c` (`.github/workflows/ci.yml` y los dos `@test "ci: …"`).

1. Rojo: con los tests de HEAD, `git checkout 993da24 -- .github/workflows/ci.yml` (versión anterior a `fefa78c`) y:
   `bash $S/verificar.sh ci-tests-reales-r3 2 --rojo '~/bin/carga-segura ci-tests-reales-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bash -c '"'"'bats -f "^ci: " tests/ci-tests-reales.bats && bats tests/runners-ci.bats && yamllint --version | grep -q 1.38.0 && yamllint -s .github/workflows/ci.yml'"'"''`
   → el comando falla en `[ "$(yq '.env.CI_IMAGEN_CADDY' "$CI_YML")" = "$CADDY_DIGEST" ]` (y el segundo test, porque
   `CI_IMAGEN_CLOUDFLARED` no existe). Restaurar con `git checkout HEAD -- .github/workflows/ci.yml` en el mismo bloque.
2. Verde, con todo en HEAD:
   `bash $S/verificar.sh ci-tests-reales-r3 2 '~/bin/carga-segura ci-tests-reales-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bash -c '"'"'bats -f "^ci: " tests/ci-tests-reales.bats && bats tests/runners-ci.bats && yamllint --version | grep -q 1.38.0 && yamllint -s .github/workflows/ci.yml'"'"''`
3. Comprobación del diff de `fefa78c` (`ci.yml` solo agrega líneas; el commit solo toca `ci.yml` y
   `tests/ci-tests-reales.bats`):
   `bash $S/verificar.sh ci-tests-reales-r3 2 'test "$(git diff 993da24 fefa78c -- .github/workflows/ci.yml | grep -c "^-[^-]")" -eq 0 && test -z "$(git diff --name-only 993da24 fefa78c | grep -vxE "\.github/workflows/ci\.yml|tests/ci-tests-reales\.bats")"'`
4. Commit: ya hecho en `fefa78c`; NO se repite.

## Tarea 3: las reglas cargadas en `unshare -rn` solo usan `--uid-owner 0`

Archivos: `tests/ci-tests-reales.bats` (test nuevo), `tests/islas.bats` (líneas 898, 900 y 1108). Ningún archivo de
producción.

1. Test primero. Agregar al final de `tests/ci-tests-reales.bats` (literal, precedido de una línea en blanco):

```bash
@test "netns: las reglas cargadas en unshare -rn solo usan --uid-owner 0 (ni rangos ni otros uid)" {
  # En unshare -rn solo el uid 0 está mapeado: un rango (2100-2199 queda 0-2199) o un uid como 65000 da EINVAL en
  # RULE_APPEND (CI run 47278299083, tests 977 y 988). En el Xeon esos tests se saltan: este los cuida en local.
  local f="$RAIZ/tests/islas.bats"
  [ "$(grep -cF 's/--uid-owner [0-9]+(-[0-9]+)?/--uid-owner 0/' "$f")" -eq 2 ]
  run grep -nF -- '--uid-owner 65000' "$f"
  [ "$status" -eq 1 ] || { echo "$output"; false; }
  run grep -nF 's/--uid-owner [0-9]+/--uid-owner 0/' "$f"
  [ "$status" -eq 1 ] || { echo "$output"; false; }
  # Si la carga de t0.rules falla, el test muestra la salida de iptables-restore.
  [ "$(grep -A1 -F "t0.rules' && iptables -S ISLAS-SALIDA\"" "$f" | tail -n1)" = '  [ "$status" -eq 0 ] || { echo "$output"; false; }' ]
}
```

2. Rojo (con `tests/islas.bats` en HEAD): falla la primera aserción (hay 1 aparición, en `:1108`).
   `bash $S/verificar.sh ci-tests-reales-r3 3 --rojo '~/bin/carga-segura ci-tests-reales-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f '"'"'^netns: '"'"' tests/ci-tests-reales.bats'`
3. Cambio de `tests/islas.bats`, determinista (cada texto viejo debe aparecer exactamente una vez, si no el bloque sale
   con error):

```python
p = 'tests/islas.bats'
t = open(p, encoding='utf-8').read()
CAMBIOS = [
    (r'''  sed -E 's/--uid-owner [0-9]+/--uid-owner 0/' "$BATS_TEST_TMPDIR/t.rules" > "$BATS_TEST_TMPDIR/t0.rules"
''', r'''  sed -E 's/--uid-owner [0-9]+(-[0-9]+)?/--uid-owner 0/' "$BATS_TEST_TMPDIR/t.rules" > "$BATS_TEST_TMPDIR/t0.rules"
'''),
    (r'''  run unshare -rn sh -c "iptables-restore '$BATS_TEST_TMPDIR/t0.rules' && iptables -S ISLAS-SALIDA"
  [ "$status" -eq 0 ]
''', r'''  run unshare -rn sh -c "iptables-restore '$BATS_TEST_TMPDIR/t0.rules' && iptables -S ISLAS-SALIDA"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
'''),
    (r'''    sed -E 's/--uid-owner [0-9]+(-[0-9]+)?/--uid-owner 0/; s/! --uid-owner 0/--uid-owner 65000/' <<<"$output"
''', r'''    sed -E 's/--uid-owner [0-9]+(-[0-9]+)?/--uid-owner 0/' <<<"$output"
'''),
]
for viejo, nuevo in CAMBIOS:
    assert t.count(viejo) == 1, 'texto viejo ausente o repetido: ' + viejo
    t = t.replace(viejo, nuevo)
open(p, 'w', encoding='utf-8').write(t)
```

   Después: `git diff --numstat HEAD -- tests/islas.bats` = `3	3	tests/islas.bats` (tres líneas cambiadas).
4. Verdes:
   - `bash $S/verificar.sh ci-tests-reales-r3 3 '~/bin/carga-segura ci-tests-reales-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f '"'"'^netns: '"'"' tests/ci-tests-reales.bats'` → salida 0 (mismo comando que el rojo).
   - `bash $S/verificar.sh ci-tests-reales-r3 3 '~/bin/carga-segura ci-tests-reales-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/ci-tests-reales.bats'` → salida 0 (los 5 tests del archivo).
   - `bash $S/verificar.sh ci-tests-reales-r3 3 '~/bin/carga-segura ci-tests-reales-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bash -c '"'"'test "$(bats --count tests/islas.bats)" -eq 87 && test "$(git diff --numstat HEAD -- tests/islas.bats)" = "$(printf "3\t3\ttests/islas.bats")"'"'"''` → salida 0 (`bats --count` no corre tests: el conteo sigue en 87 y el archivo sigue siendo bats válido).
   Los tests 977 y 988 se saltan en local; su verde es el CI (Final remoto, paso 4).
5. Commit: `git -c core.fsmonitor=false commit --only -m "tests: las reglas de islas.bats se cargan en unshare -rn solo con --uid-owner 0; los rangos y el uid 65000 daban EINVAL en el CI" -- tests/islas.bats tests/ci-tests-reales.bats`.
   Al cierre: `git rev-list --count fefa78c..HEAD` = 1 y ese commit solo toca esos dos archivos.

## Saltos esperados en local

Ninguno en `tests/ci-tests-reales.bats`. Los 25 tests convertidos (incluidos 977 y 988 de `tests/islas.bats`) se saltan
en el Xeon y los corre el CI del PR con `TESTS_REALES=1`, donde no pueden saltarse.

## Final

```
bash $S/verificar.sh ci-tests-reales-r3 final '~/bin/carga-segura ci-tests-reales-r3-final -- red-team-fuzzer .'
bash $S/verificar.sh ci-tests-reales-r3 final '~/bin/carga-segura ci-tests-reales-r3-final -- universal-pattern-detector --with-semgrep .'
```

- Pasos 1 y 2 (arriba): los corre el guion, envueltos en carga-segura. `universal-pattern-detector` no analiza nada en
  este repo (solo .php/.ts/.js/.py, excluye tests/): su resultado no es evidencia; queda por la regla general.
- La suite bats completa, yamllint, ansible-lint, shellcheck y gitleaks los corre el CI del PR.
- Cierre local (guion): árbol limpio, `test "$(git rev-list --count fefa78c..HEAD)" = 1`, `HEAD^` = `fefa78c` y el commit
  solo toca `tests/ci-tests-reales.bats` y `tests/islas.bats`.

Si un escáner marca algo preexistente fuera de los archivos del carril, no se corrige: se anota con archivo:línea.

### Final remoto (solo el arquitecto)

Lo corre el arquitecto después de empujar el commit de la Tarea 3 a `bugfix/ci-tests-reales` (PR #82 ya abierto; el
comando exige `headRefOid` = HEAD local). **El guion del ejecutor no lo corre** (no está en ningún bloque `guion`) y
`construir-b.py` no lo ve.

3. `bash $S/verificar.sh ci-tests-reales-r3 final 'P=82 && timeout 5400 gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'`

Si el tope de 5400 s se agota (Actions sin ejecutar), el arquitecto lo anota en bloqueo.md como «CI sin ejecutar» y no
registra verde.

4. Tras el paso 3 verde, prueba que los tests reales CORRIERON y que 977 y 988 pasaron (un verde con `TESTS_REALES`
   vacío no vale). Cada comando define su propio `R`; se registran, cada uno, con
   `verificar.sh ci-tests-reales-r3 final '<comando>'`:
   - `bash $S/verificar.sh ci-tests-reales-r3 final 'R=$(gh run list -R Hefesto-spa/infra-contabo --branch bugfix/ci-tests-reales --workflow CI --json databaseId,headSha -q "map(select(.headSha==\"$(git rev-parse HEAD)\"))[0].databaseId") && test -n "$R" && test "$(gh run view "$R" -R Hefesto-spa/infra-contabo --json jobs -q '"'"'.jobs[]|select(.name=="Tests (bats)")|.steps[]|select(.name=="Preparar imágenes y user namespaces para los tests reales")|.conclusion'"'"')" = success'`
   - `bash $S/verificar.sh ci-tests-reales-r3 final 'R=$(gh run list -R Hefesto-spa/infra-contabo --branch bugfix/ci-tests-reales --workflow CI --json databaseId,headSha -q "map(select(.headSha==\"$(git rev-parse HEAD)\"))[0].databaseId") && test -n "$R" && J=$(gh run view "$R" -R Hefesto-spa/infra-contabo --json jobs -q '"'"'.jobs[]|select(.name=="Tests (bats)")|.databaseId'"'"') && L=$(gh run view "$R" -R Hefesto-spa/infra-contabo --job "$J" --log) && grep -qE "TESTS_REALES: 1$" <<<"$L" && ! grep -qE "# skip sin (docker|docker compose|la imagen|unshare)" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ firewall isla→isla: iptables-restore acepta el bloque" <<<"$L" && ! grep -qE "not ok [0-9]+ firewall isla→isla: iptables-restore acepta el bloque" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ firewall islas: en un netns, el uid de isla no abre un puerto local" <<<"$L" && ! grep -qE "not ok [0-9]+ firewall islas: en un netns, el uid de isla no abre un puerto local" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ imagen real: lee el token del archivo" <<<"$L" && ! grep -qE "not ok [0-9]+ imagen real: lee el token del archivo" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ plantilla sitios: Caddy real valida" <<<"$L" && ! grep -qE "not ok [0-9]+ plantilla sitios: Caddy real valida" <<<"$L" && ! grep -qE "[[:space:]]not ok [0-9]+ " <<<"$L" && ! grep -q "TESTS_REALES=1: este test no se salta" <<<"$L" && ! grep -qE "# skip (unshare sin permisos|docker no está instalado|dockerd no está instalado)" <<<"$L"'`

Los tres jobs de `ci.yml` son obligatorios y deben quedar en `pass` por nombre exacto (regla de dev-8e del 3-dic):
«Tests (bats)», «Lint (yamllint, ansible-lint, shellcheck)» y «Secretos (gitleaks)»; «skipping» no vale para ninguno.

Si el paso 3 o el 4 sale rojo, el arquitecto distingue (igual que en r2, con r4 donde r2 decía r3):
- el paso «Preparar…» terminó en failure, o la salida trae `TESTS_REALES=1: este test no se salta`: defecto de la
  preparación de ESTE carril; r4 aquí. Si el log de «Preparar…» trae `falta módulo: X`, el r4 cita el módulo X y la línea
  del log;
- falla de entorno del runner dentro de un test que corrió (permiso, módulo o binario ausente en el runner, p. ej.
  `iptables-restore` en `unshare -rn` o `docker run --read-only --user`), no una aserción sobre plantilla, rol o script:
  defecto de ESTE carril; r4 aquí, con la línea del log anotada;
- el log del paso «Preparar…» trae `toomanyrequests` (límite anónimo de Docker Hub): se relanza una vez con
  `gh run rerun <R> --failed -R Hefesto-spa/infra-contabo`; si se repite, va a bloqueo.md como «límite de Docker Hub»,
  sin r4;
- el job terminó por `timeout-minutes`: defecto de ESTE carril; r4 aquí subiendo `timeout-minutes` dentro de 60–85
  (rango de `tests/runners-ci.bats:85-86`), sin tocar `runners-ci.bats`;
- solo una aserción fallida sobre el comportamiento de roles, plantillas o scripts es hallazgo real: este carril queda
  BLOQUEADO (sin merge, nunca con main en rojo) hasta que se fusione el carril de arreglo que abre el arquitecto; el test
  se anota en bloqueo.md. Este carril no lo arregla ni lo vuelve a saltar.

## Reglas para el constructor

- Trabaja solo en `/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales`. Antes de empezar: HEAD = `fefa78c` y árbol
  limpio (bloque 0 del guion).
- **Sin cambios de código de producción; un solo commit** (Tarea 3, solo `tests/islas.bats` y
  `tests/ci-tests-reales.bats`, con `git -c core.fsmonitor=false commit --only`). Los demás cambios al árbol son los
  `git checkout <sha> -- <archivos>` de cada rojo, restaurados en el mismo bloque. Nunca `git add`, `reset`, `stash`,
  cambio de rama, push, merge ni PR.
- **Prohibido** exportar, subir o tocar `CARGA_MAX_TRABAJOS` / `CARGA_MAX_HOLGADO` (ni en comandos, ni en archivos).
- Los comandos de verificación van envueltos en `~/bin/carga-segura`, uno por comando; no anidar uno dentro de otro;
  antes de cada `verificar.sh`, la espera `~/bin/carga-segura ci-tests-reales-r3-espera -- true`.
- **No editar** ningún `verificacion.txt` a mano (solo `verificar.sh` escribe ahí, de solo anexar), ni este plan, ni nada
  de r2 o de `ci-tests-reales`, ni nada en `~/.claude/skills/**`, ni `base.txt`, ni ningún espejo.
- Nada contra producción ni red: ni `make apply`, `make check`, ssh, docker (ni siquiera local), `unshare`, systemctl,
  `gh` ni `git push`.
- Sin secretos: no leer `.env`, no descifrar sops, no imprimir tokens.

## Límites del constructor

- **Motor de pruebas: bats** (envuelto en `~/bin/carga-segura`). Ningún otro motor.
- **(a) Prohibido** `docker` contra el daemon real, `nsenter`, `unshare` o leer `/proc/<pid>/{environ,cmdline}` de
  procesos ajenos. No hay `## Docker permitido`.
- **(b) Prohibido** leer variables de entorno de otros procesos, `.env`, sops, tokens de `gh` o llaves SSH.
- **(c) Prohibido editar `verificacion.txt` a mano**; solo `verificar.sh ci-tests-reales-r3 …` lo escribe.
- **(d)** Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin: no tocarlo, escribir `bloqueo.md` y parar.
- **(e)** Prohibido `gh pr checks`, `gh run`, `git push`, `gh pr create` y todo el final remoto (lo corre el arquitecto).
- **Salida por bloqueo:** si algo exige romper una de estas reglas, parar y escribir
  `.superpowers/minimax/ci-tests-reales-r3/bloqueo.md` (tarea, comando, salida exacta, regla) sin commitearlo.

## Guion del ejecutor (opción B)

Lo corre `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-ci-tests-reales ci-tests-reales-r3`
(cada bloque shell con `bash -euo pipefail`, `$S` y `$SLUG` exportados). No hay bloques `codigo`: todo es shell
determinista. Toda cadena con `&&` termina en `|| exit 1`. Cada rojo de re-evidencia lleva SOLO los archivos de su tarea a
la versión anterior a su commit, con los tests en HEAD, y los restaura en el mismo bloque (también por `trap`). Los avisos
«si un rojo no sale así, anótalo en reporte.md» se cumplen leyendo el último bloque de `verificacion.txt` (solo lectura)
y anexando a `reporte.md`.

```guion tarea=0 fase=shell
make hooks && test "$(git config --get core.hooksPath)" = .githooks || exit 1
if [ "$(git rev-parse HEAD)" != "$(git rev-parse fefa78c)" ]; then
  echo "HEAD no es fefa78c (otra sesión lo movió):"
  git log --oneline -5
  exit 1
fi
test "$(git rev-parse fefa78c^)" = "$(git rev-parse 993da24)"
test "$(git rev-parse 993da24^)" = "$(git rev-parse d21aff7)"
test -z "$(git status --short -- . ':!.superpowers')"
if [ -e ".superpowers/minimax/$SLUG/verificacion.txt" ]; then
  echo "ya existe verificacion.txt de $SLUG: no se toca (re-sellar con otro slug)"
  exit 1
fi
```

```guion tarea=1 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
trap 'git checkout HEAD -- tests/ayudante.bash tests/borde.bats tests/hefesto-gw-compose.bats tests/islas-admin-vpn.bats tests/islas-cloudflared.bats tests/islas-ip-cliente.bats tests/islas.bats tests/portal-tunel-compose.bats tests/vpn-acceso-caddy.bats' EXIT
git checkout d21aff7 -- tests/ayudante.bash tests/borde.bats tests/hefesto-gw-compose.bats tests/islas-admin-vpn.bats tests/islas-cloudflared.bats tests/islas-ip-cliente.bats tests/islas.bats tests/portal-tunel-compose.bats tests/vpn-acceso-caddy.bats
test "$(git diff --name-only HEAD | wc -l)" -eq 9
test -z "$(git diff --name-only HEAD -- tests/ci-tests-reales.bats)"
~/bin/carga-segura ci-tests-reales-r3-espera -- true
bash $S/verificar.sh ci-tests-reales-r3 1 --rojo '~/bin/carga-segura ci-tests-reales-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f '"'"'^guardas: '"'"' tests/ci-tests-reales.bats'
git checkout HEAD -- tests/ayudante.bash tests/borde.bats tests/hefesto-gw-compose.bats tests/islas-admin-vpn.bats tests/islas-cloudflared.bats tests/islas-ip-cliente.bats tests/islas.bats tests/portal-tunel-compose.bats tests/vpn-acceso-caddy.bats
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
n=$(printf '%s\n' "$b" | awk '/^not ok /{c++} END{print c+0}')
if [ "$n" != 2 ]; then
  printf '%s\n' "- Tarea 1, rojo: no fallaron exactamente los dos tests «guardas: …» (hubo $n; ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=1 fase=shell
~/bin/carga-segura ci-tests-reales-r3-espera -- true
bash $S/verificar.sh ci-tests-reales-r3 1 '~/bin/carga-segura ci-tests-reales-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f '"'"'^guardas: '"'"' tests/ci-tests-reales.bats'
~/bin/carga-segura ci-tests-reales-r3-espera -- true
bash $S/verificar.sh ci-tests-reales-r3 1 'diff <(git diff -U0 d21aff7 993da24 -- "tests/*.bats" ":!tests/ci-tests-reales.bats" | grep -vE "^(---|\+\+\+) " | grep "^-" | sed -E "s/^-(.*)skip \"/\1saltar_o_fallar \"/" | sort) <(git diff -U0 d21aff7 993da24 -- "tests/*.bats" ":!tests/ci-tests-reales.bats" | grep -vE "^(---|\+\+\+) " | grep "^+" | sed "s/^+//" | sort) && test "$(git diff -U0 d21aff7 993da24 -- "tests/*.bats" ":!tests/ci-tests-reales.bats" | grep -vE "^(---|\+\+\+) " | grep -c "^-")" -eq 25'
~/bin/carga-segura ci-tests-reales-r3-espera -- true
bash $S/verificar.sh ci-tests-reales-r3 1 'test "$(git diff d21aff7 993da24 -- tests/ayudante.bash | grep -c '"'"'^-[^-]'"'"')" -eq 0'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=2 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
trap 'git checkout HEAD -- .github/workflows/ci.yml' EXIT
git checkout 993da24 -- .github/workflows/ci.yml
test "$(git diff --name-only HEAD)" = .github/workflows/ci.yml
~/bin/carga-segura ci-tests-reales-r3-espera -- true
bash $S/verificar.sh ci-tests-reales-r3 2 --rojo '~/bin/carga-segura ci-tests-reales-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bash -c '"'"'bats -f "^ci: " tests/ci-tests-reales.bats && bats tests/runners-ci.bats && yamllint --version | grep -q 1.38.0 && yamllint -s .github/workflows/ci.yml'"'"''
git checkout HEAD -- .github/workflows/ci.yml
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
n=$(printf '%s\n' "$b" | awk '/^not ok /{c++} END{print c+0}')
if [ "$n" != 2 ]; then
  printf '%s\n' "- Tarea 2, rojo: no fallaron exactamente los dos tests «ci: …» (hubo $n; ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=2 fase=shell
~/bin/carga-segura ci-tests-reales-r3-espera -- true
bash $S/verificar.sh ci-tests-reales-r3 2 '~/bin/carga-segura ci-tests-reales-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bash -c '"'"'bats -f "^ci: " tests/ci-tests-reales.bats && bats tests/runners-ci.bats && yamllint --version | grep -q 1.38.0 && yamllint -s .github/workflows/ci.yml'"'"''
~/bin/carga-segura ci-tests-reales-r3-espera -- true
bash $S/verificar.sh ci-tests-reales-r3 2 'test "$(git diff 993da24 fefa78c -- .github/workflows/ci.yml | grep -c "^-[^-]")" -eq 0 && test -z "$(git diff --name-only 993da24 fefa78c | grep -vxE "\.github/workflows/ci\.yml|tests/ci-tests-reales\.bats")"'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=3 fase=shell
# no reanudable: si este bloque se corta después del cat, `git checkout HEAD -- tests/ci-tests-reales.bats` y relanzar --desde este bloque.
test -z "$(git status --short -- . ':!.superpowers')"
test "$(grep -c '@test' tests/islas.bats)" -eq 87
printf '\n' >> tests/ci-tests-reales.bats
cat >> tests/ci-tests-reales.bats <<'FIN_BATS'
@test "netns: las reglas cargadas en unshare -rn solo usan --uid-owner 0 (ni rangos ni otros uid)" {
  # En unshare -rn solo el uid 0 está mapeado: un rango (2100-2199 queda 0-2199) o un uid como 65000 da EINVAL en
  # RULE_APPEND (CI run 47278299083, tests 977 y 988). En el Xeon esos tests se saltan: este los cuida en local.
  local f="$RAIZ/tests/islas.bats"
  [ "$(grep -cF 's/--uid-owner [0-9]+(-[0-9]+)?/--uid-owner 0/' "$f")" -eq 2 ]
  run grep -nF -- '--uid-owner 65000' "$f"
  [ "$status" -eq 1 ] || { echo "$output"; false; }
  run grep -nF 's/--uid-owner [0-9]+/--uid-owner 0/' "$f"
  [ "$status" -eq 1 ] || { echo "$output"; false; }
  # Si la carga de t0.rules falla, el test muestra la salida de iptables-restore.
  [ "$(grep -A1 -F "t0.rules' && iptables -S ISLAS-SALIDA\"" "$f" | tail -n1)" = '  [ "$status" -eq 0 ] || { echo "$output"; false; }' ]
}
FIN_BATS
test "$(grep -c '^@test' tests/ci-tests-reales.bats)" -eq 5
test "$(git diff --name-only HEAD)" = tests/ci-tests-reales.bats
~/bin/carga-segura ci-tests-reales-r3-espera -- true
bash $S/verificar.sh ci-tests-reales-r3 3 --rojo '~/bin/carga-segura ci-tests-reales-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f '"'"'^netns: '"'"' tests/ci-tests-reales.bats'
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
if [[ $b != *"not ok 1 netns: "* ]]; then
  printf '%s\n' "- Tarea 3, rojo: el test «netns: …» no falló (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=3 fase=shell
test "$(git diff --name-only HEAD)" = tests/ci-tests-reales.bats
python3 - <<'FIN_PY'
p = 'tests/islas.bats'
t = open(p, encoding='utf-8').read()
CAMBIOS = [
    (r'''  sed -E 's/--uid-owner [0-9]+/--uid-owner 0/' "$BATS_TEST_TMPDIR/t.rules" > "$BATS_TEST_TMPDIR/t0.rules"
''', r'''  sed -E 's/--uid-owner [0-9]+(-[0-9]+)?/--uid-owner 0/' "$BATS_TEST_TMPDIR/t.rules" > "$BATS_TEST_TMPDIR/t0.rules"
'''),
    (r'''  run unshare -rn sh -c "iptables-restore '$BATS_TEST_TMPDIR/t0.rules' && iptables -S ISLAS-SALIDA"
  [ "$status" -eq 0 ]
''', r'''  run unshare -rn sh -c "iptables-restore '$BATS_TEST_TMPDIR/t0.rules' && iptables -S ISLAS-SALIDA"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
'''),
    (r'''    sed -E 's/--uid-owner [0-9]+(-[0-9]+)?/--uid-owner 0/; s/! --uid-owner 0/--uid-owner 65000/' <<<"$output"
''', r'''    sed -E 's/--uid-owner [0-9]+(-[0-9]+)?/--uid-owner 0/' <<<"$output"
'''),
]
for viejo, nuevo in CAMBIOS:
    assert t.count(viejo) == 1, 'texto viejo ausente o repetido: ' + viejo
    t = t.replace(viejo, nuevo)
open(p, 'w', encoding='utf-8').write(t)
FIN_PY
test "$(git diff --numstat HEAD -- tests/islas.bats)" = "$(printf '3\t3\ttests/islas.bats')"
test "$(git diff --name-only HEAD | LC_ALL=C sort | tr '\n' ' ')" = "tests/ci-tests-reales.bats tests/islas.bats "
```

```guion tarea=3 fase=shell
~/bin/carga-segura ci-tests-reales-r3-espera -- true
bash $S/verificar.sh ci-tests-reales-r3 3 '~/bin/carga-segura ci-tests-reales-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f '"'"'^netns: '"'"' tests/ci-tests-reales.bats'
~/bin/carga-segura ci-tests-reales-r3-espera -- true
bash $S/verificar.sh ci-tests-reales-r3 3 '~/bin/carga-segura ci-tests-reales-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/ci-tests-reales.bats'
~/bin/carga-segura ci-tests-reales-r3-espera -- true
bash $S/verificar.sh ci-tests-reales-r3 3 '~/bin/carga-segura ci-tests-reales-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bash -c '"'"'test "$(bats --count tests/islas.bats)" -eq 87 && test "$(git diff --numstat HEAD -- tests/islas.bats)" = "$(printf "3\t3\ttests/islas.bats")"'"'"''
test -z "$(git status --short -- . ':!.superpowers' ':!tests/islas.bats' ':!tests/ci-tests-reales.bats')"
git -c core.fsmonitor=false commit --only -m "tests: las reglas de islas.bats se cargan en unshare -rn solo con --uid-owner 0; los rangos y el uid 65000 daban EINVAL en el CI" -- tests/islas.bats tests/ci-tests-reales.bats
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=final fase=shell
# Final LOCAL (pasos 1 y 2). Los pasos 3 y 4 (gh pr checks, gh run) los corre el arquitecto: no van aquí.
~/bin/carga-segura ci-tests-reales-r3-espera -- true
bash $S/verificar.sh ci-tests-reales-r3 final '~/bin/carga-segura ci-tests-reales-r3-final -- red-team-fuzzer .'
~/bin/carga-segura ci-tests-reales-r3-espera -- true
bash $S/verificar.sh ci-tests-reales-r3 final '~/bin/carga-segura ci-tests-reales-r3-final -- universal-pattern-detector --with-semgrep .'
```

```guion tarea=final fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
test "$(git rev-list --count fefa78c..HEAD)" = 1
test "$(git rev-parse HEAD^)" = "$(git rev-parse fefa78c)"
test "$(git diff --name-only fefa78c HEAD | LC_ALL=C sort | tr '\n' ' ')" = "tests/ci-tests-reales.bats tests/islas.bats "
```

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Claude (opus, solo lectura; Codex sin cuota hasta 05:48) en `minimax/ci-tests-reales-r3/critica-claude-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de ci-tests-reales-r3 (2026-12-04 03:44, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)
>
> No encontré defectos reales en el plan `ci-tests-reales-r3`.
>
> - **Las tres sustituciones de la Tarea 3 coinciden con el código.** Cada texto viejo del bloque Python aparece exactamente una vez en `tests/islas.bats:898`, `:899-900` y `:1108`, así que el `--numstat` `3 3` es correcto.
> - **El rojo de la Tarea 3 falla por el motivo pedido.** En HEAD, `grep -cF 's/--uid-owner [0-9]+(-[0-9]+)?/…'` da 1 (solo la `:1108`), no 2. Con el cambio pasan las cuatro aserciones:
>   - el patrón aparece en 898 y 1108;
>   - `65000` desaparece;
>   - el patrón viejo `[0-9]+/` ya no calza, porque ahora lo sigue `(`;
>   - `grep -A1` sobre `t0.rules' && iptables -S ISLAS-SALIDA"` devuelve la nueva `:900`.
> - **El test 988 conserva su comportamiento.** El salto de la regla 9 de la plantilla (`! --uid-owner 0 -j ISLAS-SALIDA`) no calza con el proceso de uid 0, ni con `! 0` ni con `65000`. Lo que decide el resultado es la regla 28, el rango `2100-2199`, que pasa a `0`: manda el tráfico a ISLAS-EGRESO, que rechaza el destino LOCAL y deja salir el `:53` del resolver. El resultado esperado sigue siendo «cerrado abre». La explicación del plan («las reglas de `--uid-owner` de las islas») es algo vaga, pero correcta.
> - **Las restauraciones dejan el árbol limpio.** Los rojos de las Tareas 1 y 2 restauran con `trap` y comprueban el árbol limpio al final del bloque. El bloque `cat >>` de la Tarea 3 no se puede reanudar, pero el plan lo documenta.
> - **El guion coincide con el cuerpo del plan.** Los comandos de `verificar.sh` son idénticos carácter a carácter en las Tareas 1, 2 y 3 y en el Final.
> - **Los conteos cuadran.** `tests/islas.bats` tiene 87 líneas `@test`, todas al inicio de línea, así que `bats --count` debería dar 87. `tests/runners-ci.bats` existe y `make hooks` solo hace `git config core.hooksPath .githooks`.
> - **Nada toca red ni secretos.** No hay Docker, `unshare`, `gh` ni `push` en el guion. Los hooks de `.githooks` no contienen `docker`, `ssh`, `curl` ni `gh`. Todo lo remoto queda fuera de los bloques `guion`.
>
> VEREDICTO: APROBADO

Respuesta del arquitecto: Sin objeciones (crítica de Claude opus; Codex sin cuota hasta 05:48); se sella tal cual.

## Fuera de alcance

- Cualquier cambio de código de producción, de `ci.yml`, de `tests/ayudante.bash` o de otros tests: el único commit de r3
  es el de la Tarea 3 (`tests/islas.bats:898,900,1108` y el test nuevo de `tests/ci-tests-reales.bats`).
- Cambiar la lógica de los tests 977 y 988 más allá de las dos sustituciones y el mensaje de `:900`; tocar
  `roles/firewall/templates/islas-salida.rules.j2` (los rangos de uid son correctos en producción).
- Correr `unshare`, docker o los 25 tests reales en el Xeon: los corre el CI del PR.
- Guardas de entorno con otro texto (`tests/firewall.bats:26`, `tests/vpn-acceso-firewall.bats:146`,
  `tests/docker.bats:40-42,46,76,90`), los `skip` de vpn-acceso-kernel, age y zstd: como en r2, otro carril.
- Push, PR o merge desde el guion (el push del commit de la Tarea 3 lo hace el arquitecto antes del final remoto; PR #82).
- Borrar o editar la evidencia de r2 o de `ci-tests-reales` (verificacion.txt, espejos, reportes, revisiones, parches).
- No subir CARGA_MAX_*. El constructor NO corre dentro de carga-segura.

PLAN_LISTO
