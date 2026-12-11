# Plan carga-segura-sin-entorno: carga-segura nunca vuelca el entorno de la sesión

Worktree: `/home/cesar/ai-worktrees/config-claude-carga-segura`. Rama `feature/carga-segura-sin-entorno`, sacada de
`main` en `b58f9d5`.

Bug de seguridad (dev-8a, 2-dic): mal usado, `~/bin/carga-segura` imprime el entorno completo de la sesión. Un
constructor lo dejó escrito en un `verificacion.txt` versionado con `CLAUDE_CODE_MESSAGING_TOKEN` adentro
(import-fixture-veterinaria, 1-dic), y `carga-segura --help` hace lo mismo.

## Diagnóstico

`~/bin/carga-segura` no está versionado (fuera de todo repo).
- `:17`: `nombre="$1"; shift; [[ "${1:-}" == "--" ]] && shift`, sin validar nada. Con `--help` el nombre queda `--help` y
  no queda comando.
- `:186` (y `:107`, llamada anidada): `… nice -n 15 env PATH="$PATH_LLAMADOR" "$@"`. Con `"$@"` vacío, `env` sin comando
  **imprime todo el entorno**. Pasa lo mismo si el primer argumento del comando es una opción de `env` (`-0`, `-i`, `-u`)
  o una asignación `NOMBRE=valor` sin comando detrás, porque `env` la consume y vuelve a quedar sin comando.
- Con `--help` además espera la fila (`:173`) y corre un scope de systemd antes de volcar el entorno.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es validar los argumentos antes de usarlos.

## Reglas para el constructor

- Solo este worktree. Archivos: `bin/carga-segura` (nuevo), `bin/tests/test-carga-segura-uso.sh` (nuevo, contenido exacto
  de abajo, no se modifica) y `bin/instalar.sh`.
- **No instalar nada**: ni `~/bin/carga-segura` ni `/usr/local/bin`. No correr `instalar.sh` sin `DESTINO` y
  `DESTINO_CARGA` apuntando a un directorio temporal.
- Prohibido: correr `carga-segura` con un comando real (solo los casos inválidos del test), docker, `.env`,
  `~/.config-claude` (instalación viva) y sus hooks, inspeccionar procesos ajenos, editar `verificacion.txt` a mano,
  imprimir el entorno (`env`, `printenv`, `set`, `declare -x`) en cualquier comando, push, `pkill -f`.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Tarea 1: versionar la copia actual y el test (rojo)

1. `cp ~/bin/carga-segura bin/carga-segura` **sin cambios** (byte a byte; comprobar con `cmp`), modo 755.
2. Crear `bin/tests/test-carga-segura-uso.sh` con este contenido exacto, modo 755:

```bash
#!/usr/bin/env bash
# carga-segura mal usado nunca vuelca el entorno (2026-12-02: --help y «sin comando» imprimían el entorno entero,
# token de mensajería incluido). Ningún caso llega a la fila ni a systemd: todos son de uso inválido o de ayuda.
set -u
CS="${CARGA_BIN:-$(cd "$(dirname "$0")/.." && pwd)/carga-segura}"
CENTINELA="centinela-$$-$RANDOM-no-debe-salir"
fallos=0
# correr: invoca carga-segura con un tope de 5 s (si espera la fila, es un fallo) y devuelve salida + rc.
correr() { SECRETO_PRUEBA_CS="$CENTINELA" timeout 5 bash "$CS" "$@" </dev/null 2>&1; echo "rc=$?"; }
caso() {
  local nombre="$1" rc_esperado="$2"; shift 2
  local out; out="$(correr "$@")"
  if grep -qF "$CENTINELA" <<<"$out"; then echo "FALLA $nombre: volcó el entorno"; fallos=$((fallos+1)); return; fi
  if ! grep -qx "rc=$rc_esperado" <<<"$out"; then echo "FALLA $nombre: $(tail -1 <<<"$out") (se esperaba rc=$rc_esperado)"; fallos=$((fallos+1)); return; fi
  if ! grep -q 'uso: carga-segura <nombre> -- <comando' <<<"$out"; then echo "FALLA $nombre: sin mensaje de uso"; fallos=$((fallos+1)); return; fi
  echo "ok   $nombre"
}
caso "--help"                    0  --help
caso "-h"                        0  -h
caso "sin argumentos"            64
caso "solo el nombre"            64  trabajo
caso "nombre y -- sin comando"   64  trabajo --
caso "comando que es opción de env (-0)" 64 trabajo -- -0
caso "comando que es opción de env (-i)" 64 trabajo -- -i
caso "solo una asignación"       64  trabajo -- FOO=1
caso "asignación sin -- "        64  trabajo FOO=1
caso "nombre que empieza con -"  64  -x -- true
caso "nombre con espacio"        64  'a b' -- true
caso "nombre vacío"              64  '' -- true
bash -n "$CS" || { echo "FALLA bash -n"; fallos=$((fallos+1)); }
if (( fallos )); then echo "FALLAN $fallos"; exit 1; fi
echo "TEST_CARGA_SEGURA_USO_OK"
```

**Verificación:**
- Rojo: `bash $S/verificar.sh carga-segura-sin-entorno 1 --rojo 'CARGA_BIN=bin/carga-segura bash bin/tests/test-carga-segura-uso.sh'` sale ≠ 0.
- `bash $S/verificar.sh carga-segura-sin-entorno 1 'cmp bin/carga-segura /home/cesar/bin/carga-segura && test -x bin/carga-segura && test -x bin/tests/test-carga-segura-uso.sh'` sale 0.

**Ojo con el rojo:** el test corre la copia actual, que con estos argumentos vuelca el entorno. La salida que queda en
`verificacion.txt` no debe contener el entorno real: por eso el test captura la salida y solo imprime `ok`/`FALLA` con el
nombre del caso, nunca la salida cruda. No cambies eso.

## Tarea 2: validar los argumentos

**Criterios de aceptación** (en `bin/carga-segura`, antes de cualquier otra cosa salvo `set -uo pipefail` y la línea de
`PATH`):
1. Función `uso` que imprime a stderr exactamente estas dos líneas (y nada del entorno):
   `uso: carga-segura <nombre> -- <comando> [args...]` y
   `Corre un trabajo pesado con cupo, tope de memoria y freno por presión de disco/memoria. Ver el encabezado del script.`
2. `-h` o `--help` como primer argumento: `uso` y salida **0**.
3. `nombre` tiene que casar con `^[A-Za-z0-9][A-Za-z0-9._-]{0,59}$`; si no: `uso`, salida 64.
4. Tras el nombre, el `--` es opcional (como hoy). Tiene que quedar al menos un argumento de comando; el primero no puede
   empezar con `-` ni casar con `^[A-Za-z_][A-Za-z0-9_]*=`. Si no: `uso`, salida 64.
5. En las dos llamadas a `env` (`:107` y `:186`) se agrega `--` antes de `"$@"` (defensa en profundidad).
6. Nada más cambia: frenos, cupo, log, vigía y prioridad de seguridad-graneros quedan igual.

**Verificación:**
- Verde: `bash $S/verificar.sh carga-segura-sin-entorno 2 'CARGA_BIN=bin/carga-segura bash bin/tests/test-carga-segura-uso.sh && bash -n bin/carga-segura && test "$(diff /home/cesar/bin/carga-segura bin/carga-segura | grep -c "^[<>]")" -le 40'` sale 0
  (el cambio es acotado: a lo sumo 40 líneas distintas respecto de la copia instalada).

## Tarea 3: `instalar.sh` instala carga-segura en `~/bin`

1. `instalar.sh` corre también `bin/tests/test-carga-segura-uso.sh` (con `CARGA_BIN="$ORIGEN/carga-segura"`) antes de
   instalar nada; si falla, no instala nada.
2. Instala `carga-segura` en `DESTINO_CARGA` (por omisión el hogar del usuario resuelto con `getent passwd "$(id -u)"`,
   más `/bin`), de forma atómica igual que los demás (temporal en el mismo directorio + `mv -f`), modo 0755.
   `copilot-worker` sigue yendo a `DESTINO`.

**Verificación:**
- Verde: `bash $S/verificar.sh carga-segura-sin-entorno 3 't=$(mktemp -d) && DESTINO="$t/a" DESTINO_CARGA="$t/b" bash -c "mkdir -p \$DESTINO \$DESTINO_CARGA && bash bin/instalar.sh" && cmp bin/carga-segura "$t/b/carga-segura" && test -x "$t/b/carga-segura" && cmp bin/copilot-worker "$t/a/copilot-worker"; r=$?; rm -rf "$t"; exit $r'` sale 0.

## Verificación final

- `bash $S/verificar.sh carga-segura-sin-entorno final 'red-team-fuzzer .'`
- `bash $S/verificar.sh carga-segura-sin-entorno final 'universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

- Instalar en `~/bin` (lo hace el integrador tras la revisión, con `instalar.sh`).
- Limpiar el `verificacion.txt` de import-fixture-veterinaria y rotar el token expuesto (decisión de César: el token de
  mensajería de Claude Code se rota cerrando la sesión; se avisa aparte).
- Redactar valores en el log de carga-segura (ya sanea con `sanear`).

PLAN_LISTO
