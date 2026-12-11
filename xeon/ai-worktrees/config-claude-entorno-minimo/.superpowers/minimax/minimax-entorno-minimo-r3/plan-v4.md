Zona sensible: aislamiento del constructor (`entorno-minimo.sh`). Construye sonnet (cuenta nueva, 6-dic). Revisa Opus.

# minimax-entorno-minimo-r3: el entorno mínimo no arranca con el HOME real (symlink de npm sobre la instalación de node)

`K=skills/minimax-con-arquitecto-claude`, `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Base: a0f3db8.

## Datos de cliente: no

## Diagnóstico

**Bug real.** Con el `HOME` real de César, `entorno_minimo_ejecutar` falla antes de ejecutar nada. `bwrap` sale con este error:

```
bwrap: Can't make symlink at /home/cesar/.nvm/versions/node/v22.23.4/bin/npm: existing destination is ../lib/node_modules/npm/bin/npm-cli.js
```

Lo reprodujo el coordinador el 6-dic sobre a0f3db8, con `.superpowers/minimax/minimax-entorno-minimo-r3/humo.sh` 2, 3 y 4: las tres salen 1 con ese error.

**Causa.** Está en `_entorno_minimo_herramientas` (`$K/scripts/entorno-minimo.sh:222-258`).

- Para `node`, `r` es `~/.nvm/versions/node/v22.23.4/bin/node`, un archivo. Su directorio padre se llama `bin`, así que se monta toda la instalación con `--ro-bind R R` (líneas 242-246), donde `R=~/.nvm/versions/node/v22.23.4`.
- Para `npm`, `p` es `~/.nvm/versions/node/v22.23.4/bin/npm`, un symlink relativo a `../lib/node_modules/npm/bin/npm-cli.js`. Por eso se agrega `--symlink "$r" "$p"` (líneas 250-253). Pero `p` ya existe dentro del `--ro-bind` de la instalación de node, y `bwrap` no crea un symlink sobre un destino existente con otro contenido.
- Cualquier herramienta cuya ruta en el `PATH` caiga dentro de un directorio ya montado por otra herramienta provoca el mismo fallo.

**Por qué los tests no lo vieron.** `entorno-minimo.bats` corre con un `HOME` temporal sin nvm real. `em1b` (`entorno-minimo.bats:122-136`) prueba el layout tipo nvm, pero con una sola herramienta, así que nunca se cruzan dos montajes.

**Evidencia inválida en el slug original.** En `.superpowers/minimax/minimax-entorno-minimo/verificacion.txt`, los bloques de las pruebas de humo de las líneas 1158-1168 (6-dic) **no valen**, por dos motivos:

- Todos fallaron por este bug.
- La prueba 4 dio `exit=0` en falso. `bwrap` no arrancó y el comando solo buscaba la palabra `visible` en una salida vacía.

Además, los comandos literales de las pruebas 2 y 3 del plan original (`plan.md:365` y `:371`) tienen las comillas mal cerradas. El bloque de la línea 1165 registró un comando deformado. Las pruebas de humo se rehacen en este slug con `humo.sh`, que exige un centinela impreso **dentro** del entorno: si `bwrap` no arranca, la prueba falla.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de causa en una función.

## Cómo se lanza el constructor

El constructor es **sonnet por suscripción**, headless, en este worktree (`~/ai-worktrees/config-claude-entorno-minimo`): `env -u ANTHROPIC_API_KEY ARQUITECTO_ESTRICTO=0 claude -p "<prompt de la fase>" --model sonnet --permission-mode bypassPermissions`, una vez para la Tarea 1 (solo tests) y otra para la Tarea 2. **No** se usa `bash $S/minimax-construye.sh minimax-entorno-minimo-r3`: ese lanzador corre siempre dentro del entorno mínimo (`minimax-construye.sh:140` y `:382-383`) con `node` y `npm` en `ENTORNO_MINIMO_HERRAMIENTAS`, así que con el HOME real muere con este mismo `Can't make symlink`. Queda prohibido hasta que la Tarea 2 esté commiteada y aprobada.

## Tarea 1: tests en rojo (solo tests)

El constructor agrega em36 y em36b, comprueba que fallan y **se detiene**: no toca `scripts/`. El coordinador commitea los tests y registra los rojos antes de que empiece la Tarea 2.

**Tests nuevos al final de `$K/tests/entorno-minimo.bats`.** Cada `@test` empieza con su ID. Usan `arma`, `sonda` y el `setup` del archivo.

- **em36: dos herramientas de la misma instalación tipo nvm, en orden node → cli.**
  - Preparación:
    - `local v="$HOME/.nvm/versions/node/v9"`;
    - `arma "$v/bin/nodo-em36" $'#!/bin/sh\necho nodo-ok'` y `chmod +x` sobre ese archivo;
    - `arma "$v/lib/node_modules/pkg/bin/cli.js" $'#!/bin/sh\necho cli-ok'` y `chmod +x` sobre ese archivo;
    - `arma "$v/lib/node_modules/pkg/.npmrc" secreto-pkg`;
    - `ln -s ../lib/node_modules/pkg/bin/cli.js "$v/bin/cli-em36"`;
    - `export PATH="$v/bin:$PATH"`;
    - `ENTORNO_MINIMO_HERRAMIENTAS+=(nodo-em36 cli-em36)`.
  - Sonda: `sonda "nodo-em36; cli-em36; cat \"$v/lib/node_modules/pkg/.npmrc\" 2>&1 || true; echo dentro-ok"`, seguida de inmediato por `echo "$output"`.
  - Aserciones:
    - `[ "$status" -eq 0 ]`;
    - `[[ "$output" == *nodo-ok* ]]`;
    - `[[ "$output" == *cli-ok* ]]`;
    - `[[ "$output" == *dentro-ok* ]]`;
    - `[[ "$output" != *secreto-* ]]`;
    - `[[ "$output" != *"Can't make symlink"* ]]`.
- **em36b: el mismo layout en orden inverso.** La preparación de em36 con `ENTORNO_MINIMO_HERRAMIENTAS+=(cli-em36 nodo-em36)`, la misma sonda con `echo "$output"` y las mismas aserciones. Antes del arreglo, em36b debe fallar por la aserción `secreto-`, que es la máscara perdida.

**Verificación de la Tarea 1** (la registra el coordinador, con los tests commiteados y antes de tocar `entorno-minimo.sh`):

- **Rojos.** Cada uno exige su síntoma, así que un fallo por otra causa no cuenta:
  - `bash $S/verificar.sh minimax-entorno-minimo-r3 1 --rojo 'out="$(env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em36:" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats)"; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && printf "%s\n" "$out" | grep -q "make symlink"; }'`
  - `bash $S/verificar.sh minimax-entorno-minimo-r3 1 --rojo 'out="$(env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em36b:" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats)"; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && printf "%s\n" "$out" | grep -q "secreto-pkg"; }'`
  - `bash $S/verificar.sh minimax-entorno-minimo-r3 1 --rojo 'out="$(echo "606c990c8bd108cc6b70d1c9f2ed292a2a5d41e0b0f79f74d81cde3b799f9305  .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh" | sha256sum -c --strict && bash .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh 3 2>&1)" ; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && printf "%s\n" "$out" | grep -q "make symlink"; }'`.

## Tarea 2: no se monta una herramienta que ya cubre otro montaje, y las máscaras van al final

En `_entorno_minimo_herramientas` (`$K/scripts/entorno-minimo.sh:222-258`), únicos cambios:

- **Montajes registrados.** Se declara un solo arreglo, `local -a montados=()`. Hoy hay tres sitios que agregan un `--ro-bind X X` de un directorio y, justo después, llaman a `_entorno_minimo_tapar_raiz X`: las líneas 236-237, 239-240 y 245-246. En los tres sitios la llamada a `_entorno_minimo_tapar_raiz X` se reemplaza por `montados+=("X")`.
- **Máscaras después de todos los montajes.** Después del `for`, y antes del `return 0`, va `for x in "${montados[@]}"; do _entorno_minimo_tapar_raiz "$x"; done`, reutilizando `x`, que ya es `local` en la línea 223. Así ningún `--ro-bind` posterior tapa una máscara anterior. Sin este cambio pasaría lo siguiente en orden inverso: primero se monta `lib/node_modules/pkg` con su máscara de `.npmrc`; después, el `--ro-bind` de toda la instalación la oculta; y `tapar_raiz` de la instalación usa `-maxdepth 3` (`entorno-minimo.sh:214`), así que no llega a `lib/node_modules/pkg/.npmrc` (profundidad 4).
- **`p` ya cubierto.** Antes de montar `p` (el bloque de las líneas 250-256), se calcula `pr="$(readlink -f -- "$(dirname "$p")")/$(basename "$p")"` (el directorio resuelto, sin resolver el último componente, para no seguir el symlink de la propia herramienta). Si para algún `m` de `montados` se cumple `_entorno_minimo_bajo "$p" "$m" || _entorno_minimo_bajo "$pr" "$m"`, no se agrega nada para él: ya es visible a través de ese montaje, sea archivo o symlink. La comprobación cubre los montajes hechos hasta ese momento. Si una herramienta monta después un directorio que contiene un symlink ya creado, el `--ro-bind` posterior tapa el symlink sin error.

Los tests de la Tarea 1 no se modifican.

**Verificación de la Tarea 2** (la registra el coordinador):

- **Verde:** `bash $S/verificar.sh minimax-entorno-minimo-r3 2 'out="$(env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em36b?:" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats)"; rc=$?; printf "%s\n" "$out"; [ $rc -eq 0 ] && printf "%s\n" "$out" | grep -qx "1..2" && ! printf "%s\n" "$out" | grep -q "# skip"'`
- **shellcheck:** `bash $S/verificar.sh minimax-entorno-minimo-r3 2 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh'`
- **Regresión completa de las dos suites que tocan el entorno mínimo:** `bash $S/verificar.sh minimax-entorno-minimo-r3 2 'env -u ENTORNO_MINIMO_PERMITIR_SKIP bats skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats skills/minimax-con-arquitecto-claude/tests/minimax-cuentas.bats'`

## Tarea 3: pruebas de humo con el HOME real

No hay cambios de código. Las pruebas las corre el coordinador con `humo.sh`, del que verifica el hash antes de ejecutarlo. El script vive en `.superpowers/`; el constructor no lo crea, no lo modifica y no lo ejecuta. El coordinador calculó su sha256 con `sha256sum` el 6-dic:

`humo.sh sha256: 606c990c8bd108cc6b70d1c9f2ed292a2a5d41e0b0f79f74d81cde3b799f9305`

Comandos literales, uno por prueba:

- `bash $S/verificar.sh minimax-entorno-minimo-r3 3 'echo "606c990c8bd108cc6b70d1c9f2ed292a2a5d41e0b0f79f74d81cde3b799f9305  .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh" | sha256sum -c --strict && bash .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh 2'`
- `bash $S/verificar.sh minimax-entorno-minimo-r3 3 'echo "606c990c8bd108cc6b70d1c9f2ed292a2a5d41e0b0f79f74d81cde3b799f9305  .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh" | sha256sum -c --strict && bash .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh 3'`
- `bash $S/verificar.sh minimax-entorno-minimo-r3 3 'echo "606c990c8bd108cc6b70d1c9f2ed292a2a5d41e0b0f79f74d81cde3b799f9305  .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh" | sha256sum -c --strict && bash .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh 4'`
- `bash $S/verificar.sh minimax-entorno-minimo-r3 3 'echo "606c990c8bd108cc6b70d1c9f2ed292a2a5d41e0b0f79f74d81cde3b799f9305  .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh" | sha256sum -c --strict && bash .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh 1'`

En los cuatro, el hash se comprueba antes de ejecutar.

La prueba 1 llama de verdad a la API de MiniMax con la key fija `$HOME/.config/minimax/api-key` (`humo.sh:17`). La sonda usa exactamente esa ruta, sin `MINIMAX_KEY_FILE`. Si falla, el coordinador registra de inmediato la sonda de saldo del propio arnés (`sondear_cuenta`, `$K/scripts/minimax-cuentas.sh:75`) sobre esa misma key. La sonda imprime solo `ok`, `sin_saldo` o `error`, nunca la key:

`bash $S/verificar.sh minimax-entorno-minimo-r3 3 'bash -c "source skills/minimax-con-arquitecto-claude/scripts/minimax-cuentas.sh; sondear_cuenta \"\$HOME/.config/minimax/api-key\"" | tee /dev/stderr | grep -qx sin_saldo'`

La prueba 1 queda como **pendiente por saldo** solo si ese bloque sale 0, es decir, si la sonda imprimió exactamente `sin_saldo`. En ese caso el coordinador la reporta como pendiente y la vuelve a correr cuando haya saldo. Si la sonda imprime `ok` o `error`, el fallo de la prueba 1 es real y bloquea la aprobación.

## Verificación final

- `bash $S/verificar.sh minimax-entorno-minimo-r3 final 'env -u ENTORNO_MINIMO_PERMITIR_SKIP ~/bin/carga-segura entorno-minimo-r3-final -- bats skills/minimax-con-arquitecto-claude/tests/'`
- `bash $S/verificar.sh minimax-entorno-minimo-r3 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh minimax-entorno-minimo-r3 final 'universal-pattern-detector --with-semgrep .'`

El coordinador registra todas las verificaciones. El constructor no corre `verificar.sh`, `carga-segura` ni `humo.sh`. Solo corre `env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em36b?:" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats`, la regresión `env -u ENTORNO_MINIMO_PERMITIR_SKIP bats skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats skills/minimax-con-arquitecto-claude/tests/minimax-cuentas.bats` y `shellcheck -x` del script, hasta verde. En la Tarea 1 solo corre el filtro de em36 y em36b, y se detiene. Nunca exporta `ENTORNO_MINIMO_PERMITIR_SKIP`. Si `bwrap` no es usable donde corre, escribe `bloqueo.md` y se detiene.

## Fuera de alcance

- Cualquier otra función o script, y cualquier otro test.
- Corregir los comandos de `minimax-entorno-minimo/plan.md:365` y `:371`: ese plan está sellado. Las pruebas de humo válidas son las de este slug.
- Los vectores de credenciales de git pendientes (`entorno-minimo-git-credenciales`).
- El límite `-maxdepth 3` de `_entorno_minimo_tapar_raiz` (`entorno-minimo.sh:214`). Una raíz como una instalación de nvm deja visible el `.npmrc` de un paquete que no es herramienta, por ejemplo `lib/node_modules/otro/.npmrc`, a profundidad 4. Ese hueco ya existía antes de este slug y no lo introduce este cambio. Va en su propio slug, `entorno-minimo-mascaras-profundas`, con un test sobre `otro/.npmrc`.

PLAN_LISTO
