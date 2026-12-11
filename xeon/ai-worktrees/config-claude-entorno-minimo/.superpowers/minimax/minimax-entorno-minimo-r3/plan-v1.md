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

## Tarea 1: no se monta una herramienta que ya cubre otro montaje

En `_entorno_minimo_herramientas` (`$K/scripts/entorno-minimo.sh:222-258`), únicos cambios:

- **Variable nueva.** Se declara `local -a montados=()`. Cada vez que la función agrega un `--ro-bind X X` de un **directorio** (líneas 236, 239 y 245), se agrega también `X` a `montados`.
- **Montar `p` con cuidado.** Antes de montar `p` (el bloque de las líneas 250-256), se revisa si `p` cae bajo algún elemento de `montados`, con `_entorno_minimo_bajo "$p" "$m"`. Si cae, `p` ya está visible a través de ese montaje, sea archivo o symlink, y no se agrega nada para él.
- **Orden inverso.** Si se crea primero el symlink de `p` y después otra herramienta monta un directorio que lo contiene, el `--ro-bind` posterior tapa el symlink. Ese caso ya funciona y no cambia.

**Tests nuevos al final de `$K/tests/entorno-minimo.bats`.** Cada `@test` empieza con su ID; usan `arma`, `sonda` y el `setup` del archivo.

- **em36: dos herramientas de la misma instalación tipo nvm (orden node → cli).** La preparación es:
  - `local v="$HOME/.nvm/versions/node/v9"`;
  - `arma "$v/bin/nodo-em36" $'#!/bin/sh\necho nodo-ok'` y `chmod +x`;
  - `arma "$v/lib/node_modules/pkg/bin/cli.js" $'#!/bin/sh\necho cli-ok'` y `chmod +x`;
  - `ln -s ../lib/node_modules/pkg/bin/cli.js "$v/bin/cli-em36"`;
  - `export PATH="$v/bin:$PATH"`;
  - `ENTORNO_MINIMO_HERRAMIENTAS+=(nodo-em36 cli-em36)`.

  Luego `sonda 'nodo-em36; cli-em36; echo dentro-ok'`. Aserciones: `[ "$status" -eq 0 ]`, `[[ "$output" == *nodo-ok* ]]`, `[[ "$output" == *cli-ok* ]]`, `[[ "$output" == *dentro-ok* ]]` y `[[ "$output" != *"Can't make symlink"* ]]`.
- **em36b: el mismo layout en orden inverso.** La preparación de em36 con `ENTORNO_MINIMO_HERRAMIENTAS+=(cli-em36 nodo-em36)` y las mismas aserciones.

**Verificación** (la registra el coordinador):

- **Rojo.** Con los tests escritos y antes de tocar `entorno-minimo.sh`: `bash $S/verificar.sh minimax-entorno-minimo-r3 1 --rojo 'env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em36:" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats'`. em36 debe fallar.
- **Rojo del bug real.** También antes del arreglo: `bash $S/verificar.sh minimax-entorno-minimo-r3 1 --rojo 'echo "606c990c8bd108cc6b70d1c9f2ed292a2a5d41e0b0f79f74d81cde3b799f9305  .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh" | sha256sum -c --strict && bash .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh 3'`.
- **Verde:** `bash $S/verificar.sh minimax-entorno-minimo-r3 1 'out="$(env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em36b?:" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats)"; rc=$?; printf "%s\n" "$out"; [ $rc -eq 0 ] && printf "%s\n" "$out" | grep -qx "1..2" && ! printf "%s\n" "$out" | grep -q "# skip"'`
- **shellcheck:** `bash $S/verificar.sh minimax-entorno-minimo-r3 1 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh'`

## Tarea 2: pruebas de humo con el HOME real

No hay cambios de código. El coordinador corre `humo.sh` 1 a 4, con el hash verificado. El script vive en `.superpowers/`, donde el constructor podría escribir; el constructor no lo crea, no lo modifica y no lo ejecuta.

`humo.sh sha256: 606c990c8bd108cc6b70d1c9f2ed292a2a5d41e0b0f79f74d81cde3b799f9305`

Para cada `N` en 2, 3 y 4:

- `bash $S/verificar.sh minimax-entorno-minimo-r3 2 'echo "606c990c8bd108cc6b70d1c9f2ed292a2a5d41e0b0f79f74d81cde3b799f9305  .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh" | sha256sum -c --strict && bash .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh N'`

La prueba 1 hace una llamada real a la API de MiniMax y se registra igual (`… humo.sh 1`). Si falla **solo** por falta de saldo de MiniMax, y su salida lo muestra, no bloquea la aprobación: el coordinador lo reporta como pendiente y la vuelve a correr cuando haya saldo. Cualquier otro fallo de la prueba 1 sí bloquea.

## Verificación final

- `bash $S/verificar.sh minimax-entorno-minimo-r3 final 'env -u ENTORNO_MINIMO_PERMITIR_SKIP ~/bin/carga-segura entorno-minimo-r3-final -- bats skills/minimax-con-arquitecto-claude/tests/'`
- `bash $S/verificar.sh minimax-entorno-minimo-r3 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh minimax-entorno-minimo-r3 final 'universal-pattern-detector --with-semgrep .'`

El coordinador registra todas las verificaciones. El constructor no corre `verificar.sh`, `carga-segura` ni `humo.sh`. Solo corre `env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em36b?:" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats` y `shellcheck -x` del script, hasta verde. Nunca exporta `ENTORNO_MINIMO_PERMITIR_SKIP`. Si `bwrap` no es usable donde corre, escribe `bloqueo.md` y se detiene.

## Fuera de alcance

- Cualquier otra función o script, y cualquier otro test.
- Corregir los comandos de `minimax-entorno-minimo/plan.md:365` y `:371`: ese plan está sellado. Las pruebas de humo válidas son las de este slug.
- Los vectores de credenciales de git pendientes (`entorno-minimo-git-credenciales`).

PLAN_LISTO
