# Plan desplegar-comando-2-r2: CI del PR #75 en verde (avisos de shellcheck 0.9 en `scripts/hefesto-desplegar.sh`)

> **r2 (4-dic): arregla el CI del PR #75** (`feature/desplegar-comando-2` → `feature/hefesto-desplegar`,
> `Hefesto-spa/infra-contabo`, run 47260537006). El código del carril (`desplegar-comando-2`, commits `766a8c4` …
> `014964e`) no cambia salvo lo de abajo.
> - Job «Lint (yamllint, ansible-lint, shellcheck)», paso `make shellcheck` (`Makefile:97`, `make: *** [Makefile:97:
>   shellcheck] Error 1`), todo en `scripts/hefesto-desplegar.sh`:
>   - `line 411: SC2120 (warning): preparar_isla references arguments, but none are ever passed.`
>   - `line 471` y `line 601: SC2119 (info): Use preparar_isla "$@" if function's $1 should mean script's $1.`
>   - `line 672` y `line 796: SC2015 (info): Note that A && B || C is not if-then-else. C may run when A is true.`
>   (El diagnóstico que llegó con el brief atribuía 672 y 796 a SC2119; el log del CI dice SC2015. Este plan arregla las
>   tres reglas.)
> - Job «Tests (bats)»: los tests 795, 845, 854 y 1111 («hermes-*: shellcheck limpio (vía make shellcheck)») corren
>   `make shellcheck` sobre todo `SCRIPTS_SH` y fallan por lo mismo; se arreglan con este cambio sin tocarlos. El test
>   584 es de la base (lo arregla el PR #76): **fuera de alcance**. Mientras #76 no esté en la base y la base no esté en
>   esta rama, «Tests (bats)» sigue en rojo por 584 y el final remoto no puede pasar.
> - **Por qué no salió en local:** el runner del CI es `ubuntu-24.04` con el shellcheck de apt (0.9.x); el Xeon tiene
>   shellcheck 0.11.0, que no marca estas formas: el verde de la Tarea 5 de `desplegar-comando-2`
>   (`shellcheck -x scripts/hefesto-desplegar.sh`, `verificacion.txt:1246-1247`, exit=0) es sobre el mismo archivo que
>   HEAD (`git diff fed46b7 HEAD -- scripts/hefesto-desplegar.sh` vacío). Por eso el rojo local es un test estático
>   (`tests/hefesto-desplegar-lint.bats`, sin depender de la versión de shellcheck) que fija las tres formas; el
>   shellcheck 0.11 local queda como verde de no-regresión y **la evidencia de que 0.9 queda limpio es el job Lint del PR**.
> - **HEAD esperado al empezar: `014964e`** (`014964efef6db3a4dd0dc1cfcd0ed4df1586ec82`). Si es otro: `git log --oneline -5`
>   y salida 1 (bloqueo.md, PARA). Al cerrar: `014964e` + 1 commit (Tarea 1).
> - **Base de la revisión = la del slug anterior: `028623663c28db569228615696c99347a820a4ea`** (copiada de
>   `~/.local/state/minimax-arquitecto/infra-contabo-desplegar-comando-2-d00a42dc7169/desplegar-comando-2/base.txt`). El
>   arquitecto sella y deja ese sha en el `base.txt` del estado de `desplegar-comando-2-r2`
>   (`bash /home/cesar/ai-worktrees/_planes/infra-dev78/sellar-r2.sh infra-contabo-desplegar-comando-2 desplegar-comando-2-r2 0286236`,
>   o a mano tras `sellar`: `git rev-parse 0286236 > "$STATE/base.txt"`), para que `revisar` vea el carril entero. El
>   constructor no toca `base.txt`. (`0286236` es el commit del plan, que `014964e` quitó del índice: ese borrado bajo
>   `.superpowers/` aparece en el diff y es correcto.)
> - Sin decisiones de producto: los tres cambios son equivalentes en comportamiento (ver Diagnóstico).
> - **Constructor (opción B, 4-dic):** `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-desplegar-comando-2 desplegar-comando-2-r2`
>   (el script corre los bloques de «Guion del ejecutor (opción B)»; no hay bloques `codigo`: el test y las tres
>   ediciones tienen texto exacto y los escriben bloques shell/python deterministas; nunca MiniMax). Con la opción B, las
>   reglas para el «constructor» (esperas de carga-segura, timeouts, bloqueo.md y PARAR, bloque VERIFICAR abierto) las
>   cumplen el guion y `construir-b.py`; siguen vigentes.
> - Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: bloqueo.md con la línea y PARA.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En local solo el test puntual de cada tarea, por carga-segura; la suite completa, los linters del repo entero, Docker y los builds los corre el CI del PR, que es la evidencia del final.

Repo: `infra-contabo` (Hefesto, org `Hefesto-spa`; nunca Graneros). Worktree:
`/home/cesar/ai-worktrees/infra-contabo-desplegar-comando-2`, rama `feature/desplegar-comando-2` desde
`origin/feature/hefesto-desplegar` @ `2c24f92`. Plan del carril: `.superpowers/minimax/desplegar-comando-2/plan.md`.

## Diagnóstico

1. **SC2120/SC2119.** `scripts/hefesto-desplegar.sh:409-414`:
   ```bash
   # preparar_isla [con-retirada]: la isla existe y es de gestion: comando, main alineado con origin/main, el candado del
   # diario y el diario leído. Las acciones que operan una isla viva salen ISLA_RETIRADA si ya se retiró (o se retira).
   preparar_isla() {
     validar_isla
     diario_abrir "${1:-}"
   }
   ```
   Sus dos llamadas (`aplicar`, `:471`; `cortar`, `:601`) no pasan argumentos. `retirar` (`:746-755`), el único que
   necesita `con-retirada`, no usa `preparar_isla`: llama a `diario_abrir con-retirada` y después a `validar_isla`.
   `revertir_cortar` (`:649`) llama a `diario_abrir` directo. Con `"${1:-}"` siempre vacío, `diario_abrir ""` y
   `diario_abrir` se comportan igual (`:433`, `[[ ${1:-} != con-retirada ]]`). **Arreglo:** quitar el parámetro
   (`diario_abrir` sin argumentos) y corregir el comentario. No se pasan argumentos a las llamadas: pasar `"$@"` sería
   pasar los argumentos del script, que es justo lo que advierte SC2119.
2. **SC2015 en `:672`** (`revertir_cortar`, comprobación de que el destino previo sigue vivo):
   ```bash
       [[ -n $r ]] && [[ $(jq -r '.result.deleted_at // "vivo"' <<<"$r") == vivo ]] ||
         salir 3 REVERTIR_DESTINO_LIBERADO "…"
   ```
   **Arreglo:** una sola condición, `[[ -n $r && $(jq …) == vivo ]] || salir …`. `&&` dentro de `[[ ]]` cortocircuita:
   con `r` vacío no corre `jq`, igual que ahora. Mismo resultado en los cuatro casos.
3. **SC2015 en `:796`** (`retirar_hasta_el_tunel`):
   ```bash
     operar cortar-entrada && [[ $OPERAR_RC == 0 ]] || { deshacer_retiro; salir 4 RETIRO_FALLIDO "no se pudo cortar la entrada de la isla"; }
   ```
   **Arreglo:** la forma que el mismo archivo ya usa en `:762` (`if ! { operar bajar && [[ $OPERAR_RC == 0 ]]; }; then`):
   `if ! { operar cortar-entrada && [[ $OPERAR_RC == 0 ]]; }; then deshacer_retiro; salir …; fi`, en cuatro líneas.
   Mismo resultado: se deshace y sale si `operar` falla o si `OPERAR_RC` no es 0.
4. No hay más hallazgos de shellcheck en el log del job Lint de #75 (los demás archivos de `SCRIPTS_SH` pasan).

## Patrones de diseño (Refactoring Guru)

¿El cambio amerita un patrón? **No**: tres ediciones locales de condición y firma en un script de shell, sin cambio de
comportamiento.

## Tarea 1: `scripts/hefesto-desplegar.sh` sin SC2120/SC2119/SC2015 y test estático que lo fija

### Test (crear `tests/hefesto-desplegar-lint.bats`)

```bash
#!/usr/bin/env bats
# Carril desplegar-comando-2-r2. El CI (ubuntu-24.04, shellcheck 0.9) marcó en scripts/hefesto-desplegar.sh avisos que
# el shellcheck 0.11 del Xeon no ve: SC2120/SC2119 (preparar_isla lee $1 y nadie se lo pasa) y SC2015 («A && [[ B ]] ||
# C» en una línea); make shellcheck los trata como error. Este test fija esas formas sin depender de la versión.
bats_require_minimum_version 1.5.0
load ayudante

F="$RAIZ/scripts/hefesto-desplegar.sh"

@test "lint desplegar: preparar_isla no lee argumentos que nadie le pasa (SC2120)" {
  local cuerpo
  cuerpo=$(sed -n '/^preparar_isla() {$/,/^}$/p' "$F")
  [ -n "$cuerpo" ]
  run grep -E '[$][{]?[1-9@*#]' <<<"$cuerpo"
  [ "$status" -eq 1 ]
}

@test "lint desplegar: ningún «A && [[ B ]] || C» en una línea (SC2015)" {
  run grep -nE '&& \[\[[^]]*\]\] \|\|' "$F"
  [ "$status" -eq 1 ]
}
```

Rojo (con el script en HEAD fallan los dos tests):

```
bash $S/verificar.sh desplegar-comando-2-r2 1 --rojo '~/bin/carga-segura desplegar-comando-2-r2-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/hefesto-desplegar-lint.bats'
```

### Cambio (exacto; lo hace python en el guion; cada texto viejo tiene que aparecer exactamente una vez)

`:409-414` pasa a:

```bash
# preparar_isla: la isla existe y es de gestion: comando, main alineado con origin/main, el candado del diario y el
# diario leído. Opera una isla viva: sale ISLA_RETIRADA si ya se retiró (o se retira); --retirar, que la retoma,
# llama a validar_isla y a diario_abrir con-retirada por separado.
preparar_isla() {
  validar_isla
  diario_abrir
}
```

`:672` pasa a (la línea `:673` con `salir 3 REVERTIR_DESTINO_LIBERADO …` no cambia):

```bash
    [[ -n $r && $(jq -r '.result.deleted_at // "vivo"' <<<"$r") == vivo ]] ||
```

`:796` pasa a:

```bash
  if ! { operar cortar-entrada && [[ $OPERAR_RC == 0 ]]; }; then
    deshacer_retiro
    salir 4 RETIRO_FALLIDO "no se pudo cortar la entrada de la isla"
  fi
```

### Verdes

```
bash $S/verificar.sh desplegar-comando-2-r2 1 '~/bin/carga-segura desplegar-comando-2-r2-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/hefesto-desplegar-lint.bats'
bash $S/verificar.sh desplegar-comando-2-r2 1 '~/bin/carga-segura desplegar-comando-2-r2-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH shellcheck -x scripts/hefesto-desplegar.sh'
bash $S/verificar.sh desplegar-comando-2-r2 1 '~/bin/carga-segura desplegar-comando-2-r2-t1b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/hefesto-desplegar-aplicar.bats tests/hefesto-desplegar-cortar.bats tests/hefesto-desplegar-retirar.bats'
```

- El segundo es no-regresión con el shellcheck 0.11 local (ya pasaba antes; no prueba lo de 0.9).
- El tercero ejerce las tres funciones tocadas (`aplicar` y `cortar` por `preparar_isla`, `revertir cortar` con
  `REVERTIR_DESTINO_LIBERADO`, `retirar` con `RETIRO_FALLIDO`/`ISLA_RETIRADA`), con los stubs del carril.
- `make shellcheck` (0.9 del CI) y los bats 795/845/854/1111 los comprueba el CI del PR: esa es la evidencia del arreglo.

Commit: `git -c core.fsmonitor=false commit --only -m "desplegar: preparar_isla sin el parámetro que nadie pasa y sin «A && B || C» en revertir cortar y retirar (shellcheck 0.9 del CI del PR #75: SC2120, SC2119, SC2015); test estático que fija las tres formas" -- scripts/hefesto-desplegar.sh tests/hefesto-desplegar-lint.bats`

## Final

```
bash $S/verificar.sh desplegar-comando-2-r2 final '~/bin/carga-segura desplegar-comando-2-r2-final -- red-team-fuzzer .'
bash $S/verificar.sh desplegar-comando-2-r2 final '~/bin/carga-segura desplegar-comando-2-r2-final -- universal-pattern-detector --with-semgrep .'
```

- Los dos escáneres los exige el flujo (paso 4 del CLAUDE.md global); corren envueltos en carga-segura, uno a la vez.
  Si marcan algo preexistente fuera de los dos archivos de esta ronda (p. ej. `scripts/cf-apex/crear-hooks.sh`), no se
  corrige: se anota en `reporte.md`.
- El guion solo corre estos dos comandos locales; nunca `gh pr checks`, `gh run` ni el final remoto.
- `make shellcheck`, `yamllint -s .`, `ansible-lint`, `make secretos` y la suite bats completa los corre el CI del PR.

### Final remoto (solo el arquitecto)

Lo corre el arquitecto después de empujar la rama. **El guion del ejecutor no lo corre** (no está en ningún bloque
`guion`) y `construir-b.py` no lo ve. Precondición: el PR #76 (arreglo del test 584 de la base) mergeado en
`feature/hefesto-desplegar` y la base integrada en esta rama (lo decide y lo hace el arquitecto o el coordinador, fuera
del guion); sin eso «Tests (bats)» sigue en rojo por 584 y este comando falla por una causa ajena.

```
bash $S/verificar.sh desplegar-comando-2-r2 final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
```

Los tres jobs de `ci.yml` son obligatorios y deben quedar en `pass` por nombre exacto (regla de dev-8e del 3-dic):
«skipping» no vale para ninguno.

## Reglas para el constructor

Las de `desplegar-comando-2` («Reglas para el constructor») y su `anexo-arquitecto.md`, con este slug. Además:
- Solo se tocan `scripts/hefesto-desplegar.sh` (las tres ediciones de arriba) y el archivo nuevo
  `tests/hefesto-desplegar-lint.bats`. Ningún otro test se edita (los «hermes-*: shellcheck limpio» tampoco).
- Nada de `make shellcheck` ni shellcheck de todo el repo en local (regla del 2-dic): lo corre el CI.
- Commits con `git -c core.fsmonitor=false commit --only -m "<msg>" -- <rutas>`, sin desactivar hooks. Nunca nada bajo
  `.superpowers/`. Prohibido `CARGA_MAX*`, anidar carga-segura, editar `verificacion.txt` o `base.txt`, push, PR, gh,
  docker, ssh, `make apply|check|verificar|isla-operar`, `VIA=`.

## Guion del ejecutor (opción B)

Lo corre `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-desplegar-comando-2 desplegar-comando-2-r2`.
No hay bloques `codigo`: el test lo escribe un heredoc y las tres ediciones las hace python (falla si un texto viejo no
aparece exactamente una vez).

```guion tarea=0 fase=shell
make hooks
test "$(git config --get core.hooksPath)" = .githooks || exit 1
if [ "$(git rev-parse HEAD)" != "014964efef6db3a4dd0dc1cfcd0ed4df1586ec82" ]; then
  echo "HEAD no es 014964e (otra sesión lo movió):"
  git log --oneline -5
  exit 1
fi
test -z "$(git status --short -- . ':!.superpowers')"
test ! -e tests/hefesto-desplegar-lint.bats
```

```guion tarea=1 fase=shell
cat > tests/hefesto-desplegar-lint.bats <<'FIN'
#!/usr/bin/env bats
# Carril desplegar-comando-2-r2. El CI (ubuntu-24.04, shellcheck 0.9) marcó en scripts/hefesto-desplegar.sh avisos que
# el shellcheck 0.11 del Xeon no ve: SC2120/SC2119 (preparar_isla lee $1 y nadie se lo pasa) y SC2015 («A && [[ B ]] ||
# C» en una línea); make shellcheck los trata como error. Este test fija esas formas sin depender de la versión.
bats_require_minimum_version 1.5.0
load ayudante

F="$RAIZ/scripts/hefesto-desplegar.sh"

@test "lint desplegar: preparar_isla no lee argumentos que nadie le pasa (SC2120)" {
  local cuerpo
  cuerpo=$(sed -n '/^preparar_isla() {$/,/^}$/p' "$F")
  [ -n "$cuerpo" ]
  run grep -E '[$][{]?[1-9@*#]' <<<"$cuerpo"
  [ "$status" -eq 1 ]
}

@test "lint desplegar: ningún «A && [[ B ]] || C» en una línea (SC2015)" {
  run grep -nE '&& \[\[[^]]*\]\] \|\|' "$F"
  [ "$status" -eq 1 ]
}
FIN
test "$(git status --short -- . ':!.superpowers')" = "?? tests/hefesto-desplegar-lint.bats"
~/bin/carga-segura desplegar-comando-2-r2-espera -- true
bash $S/verificar.sh desplegar-comando-2-r2 1 --rojo '~/bin/carga-segura desplegar-comando-2-r2-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/hefesto-desplegar-lint.bats'
python3 - <<'PY'
p = "scripts/hefesto-desplegar.sh"
t = open(p, encoding="utf-8").read()
cambios = [
    (
        "# preparar_isla [con-retirada]: la isla existe y es de gestion: comando, main alineado con origin/main, el candado del\n"
        "# diario y el diario leído. Las acciones que operan una isla viva salen ISLA_RETIRADA si ya se retiró (o se retira).\n"
        "preparar_isla() {\n"
        "  validar_isla\n"
        "  diario_abrir \"${1:-}\"\n"
        "}\n",
        "# preparar_isla: la isla existe y es de gestion: comando, main alineado con origin/main, el candado del diario y el\n"
        "# diario leído. Opera una isla viva: sale ISLA_RETIRADA si ya se retiró (o se retira); --retirar, que la retoma,\n"
        "# llama a validar_isla y a diario_abrir con-retirada por separado.\n"
        "preparar_isla() {\n"
        "  validar_isla\n"
        "  diario_abrir\n"
        "}\n",
    ),
    (
        "    [[ -n $r ]] && [[ $(jq -r '.result.deleted_at // \"vivo\"' <<<\"$r\") == vivo ]] ||\n",
        "    [[ -n $r && $(jq -r '.result.deleted_at // \"vivo\"' <<<\"$r\") == vivo ]] ||\n",
    ),
    (
        "  operar cortar-entrada && [[ $OPERAR_RC == 0 ]] || { deshacer_retiro; salir 4 RETIRO_FALLIDO \"no se pudo cortar la entrada de la isla\"; }\n",
        "  if ! { operar cortar-entrada && [[ $OPERAR_RC == 0 ]]; }; then\n"
        "    deshacer_retiro\n"
        "    salir 4 RETIRO_FALLIDO \"no se pudo cortar la entrada de la isla\"\n"
        "  fi\n",
    ),
]
for viejo, nuevo in cambios:
    if t.count(viejo) != 1:
        raise SystemExit(p + ": no tiene exactamente una vez el texto esperado:\n" + viejo)
    t = t.replace(viejo, nuevo)
open(p, "w", encoding="utf-8").write(t)
PY
test "$(git diff --name-only)" = scripts/hefesto-desplegar.sh
bash -n scripts/hefesto-desplegar.sh
~/bin/carga-segura desplegar-comando-2-r2-espera -- true
bash $S/verificar.sh desplegar-comando-2-r2 1 '~/bin/carga-segura desplegar-comando-2-r2-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/hefesto-desplegar-lint.bats'
~/bin/carga-segura desplegar-comando-2-r2-espera -- true
bash $S/verificar.sh desplegar-comando-2-r2 1 '~/bin/carga-segura desplegar-comando-2-r2-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH shellcheck -x scripts/hefesto-desplegar.sh'
~/bin/carga-segura desplegar-comando-2-r2-espera -- true
bash $S/verificar.sh desplegar-comando-2-r2 1 '~/bin/carga-segura desplegar-comando-2-r2-t1b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/hefesto-desplegar-aplicar.bats tests/hefesto-desplegar-cortar.bats tests/hefesto-desplegar-retirar.bats'
test -z "$(git status --short -- . ':!.superpowers' ':!scripts/hefesto-desplegar.sh' ':!tests/hefesto-desplegar-lint.bats')"
git add -- tests/hefesto-desplegar-lint.bats
git -c core.fsmonitor=false commit --only -m "desplegar: preparar_isla sin el parámetro que nadie pasa y sin «A && B || C» en revertir cortar y retirar (shellcheck 0.9 del CI del PR #75: SC2120, SC2119, SC2015); test estático que fija las tres formas" -- scripts/hefesto-desplegar.sh tests/hefesto-desplegar-lint.bats
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=final fase=shell
~/bin/carga-segura desplegar-comando-2-r2-espera -- true
bash $S/verificar.sh desplegar-comando-2-r2 final '~/bin/carga-segura desplegar-comando-2-r2-final -- red-team-fuzzer .'
~/bin/carga-segura desplegar-comando-2-r2-espera -- true
bash $S/verificar.sh desplegar-comando-2-r2 final '~/bin/carga-segura desplegar-comando-2-r2-final -- universal-pattern-detector --with-semgrep .'
```

```guion tarea=final fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
test "$(git rev-list --count 014964efef6db3a4dd0dc1cfcd0ed4df1586ec82..HEAD)" = 1
```

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Codex en solo lectura en `minimax/desplegar-comando-2-r2/critica-codex-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de desplegar-comando-2-r2 (2026-12-04 02:13, codex exec read-only; excepción Brain 4-dic: agy sin sesión)
>
> Revisé el plan completo, `construir-b.py` y los archivos citados. Los comandos, rojos, verdes, stubs, restauraciones y verificaciones son coherentes; no detecté fugas, red real ni Docker en el guion.
>
> VEREDICTO: APROBADO

Respuesta del arquitecto: Sin objeciones; se sella tal cual.

## Fuera de alcance

- El test 584 de «Tests (bats)» (de la base `feature/hefesto-desplegar`; lo arregla el PR #76) e integrar la base en esta
  rama después de que #76 se mergee (lo hace el arquitecto o el coordinador, fuera del guion).
- Fijar la versión de shellcheck del CI o del Xeon para que coincidan (el CI usa la de apt de ubuntu-24.04 y el Xeon
  0.11.0): es otro carril; aquí solo se deja el código limpio para las dos.
- Otras formas «A && B || C» de varias líneas o con otros comandos que 0.9 no marcó en este archivo ni en otros.
- Todo lo de «Fuera de alcance» del plan `desplegar-comando-2`.
- Push, PR o merge.

## Datos de cliente: no

Plan de infraestructura (Ansible, bats, CI): no contiene ni maneja datos de clientes; secretos solo por nombre de variable.

PLAN_LISTO
