# Plan node-red-kit-r2 — permisos explícitos en la firma del respaldo (cierre del cambio sin commitear)

## Datos de cliente: no

Repo `Hefesto-spa/hefesto-flujos-node-red`, worktree `/home/cesar/ai-worktrees/hefesto-flujos-node-red-grupo-a`,
rama `feature/kit-grupo-a-node-red`, HEAD `1b21e69` (10-dic). Arquitecto: Claude Opus. Constructor: subagente
`implementador-tdd` (Sonnet). Crítica y revisión: solo Claude (Opus).

## Diagnóstico (medido el 2026-12-10 14:45)

- `git -C <worktree> status --short` → ` M scripts/respaldo_firma.py` y `?? tests/firma_permisos.bats`, escritos hoy
  11:18-11:24 por otra sesión ya terminada (sin marcador `sesion`, sin procesos con cwd en el worktree). No están
  verificados ni commiteados; la verificación final del slug `node-red-kit` (líneas 1024-1120 de su
  `verificacion.txt`) es anterior a ese cambio.
- El cambio (`git diff`): `scripts/respaldo_firma.py:50-52` agrega `PERMISO_ENVOLTURA = 0o444` y
  `PERMISO_TEMPORAL = 0o600`; `firmar_bytes` (línea 124) y `verificar_bytes` (línea 143) hacen `os.chmod(…, 0o600)`
  sobre los temporales; `guardar_envoltura_firmada` (línea 218) agrega `os.fchmod(descriptor, PERMISO_ENVOLTURA)`
  después del `os.open(…, 0o444)`.
- Defecto real que corrige: `os.open(ruta, flags, 0o444)` aplica el umask del proceso. Con `umask 077` (habitual en
  servicios endurecidos) la envoltura firmada del almacén WORM queda en `0400`: legible para el mismo dueño, pero un
  verificador con otro usuario (grupo/otros) no la puede leer. Decisión de este plan: se fija `0444` para que el modo
  no dependa del umask; el contrato (`docs/CONTRATO-RESPALDO.md:33-35,76`) no fija modo, solo un almacén aparte.
- Defecto secundario del cambio: si `os.fchmod` lanza `OSError` después de `os.open`, el descriptor queda abierto y
  el archivo creado vacío; el `except OSError` lo reporta como «no escribible» pero deja un archivo vacío que
  bloquea (por `O_EXCL`) un segundo intento. Lo mismo si fallan `write`/`flush`/`fsync` (`scripts/respaldo_firma.py:237-240`,
  disco lleno): queda una envoltura vacía o truncada. Se corrige en la Tarea 1 con una única ruta de limpieza.
- Con umask 077 `destino.parent.mkdir(parents=True, …)` (`scripts/respaldo_firma.py:220`) crea el almacén en 0700: el
  verificador de otro usuario no lo atraviesa aunque el archivo sea 0444. Se corrige solo para los directorios que
  crea el script (los existentes son del operador).
- `tests/firma_permisos.bats` (nuevo, 3 tests): el test 1 hace `skip` (este kit no documenta `genpkey`), el 2 es un
  grep válido (el script no genera claves) y el 3 es un **grep** de `os.chmod(`/`os.fchmod(`: no prueba el
  comportamiento. Corrida hoy: `1..3`, ok, ok (skip en el 1).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de causa de dos líneas (modo explícito y limpieza
  ante error) en una función existente; no hay tres casos ni acoplamiento que lo justifique.

## Reglas para el constructor

- TDD: el rojo de cada tarea se registra con el comando exacto de su sección **Verificación** (en la Tarea 1, sin
  `--rojo`: el comando comprueba qué tests fallan y por qué). No registrar ningún otro comando con `--rojo`. Luego el
  código, luego el verde. `verificacion.txt` es de solo anexar y solo lo escribe `verificar.sh`.
- Usar siempre `git -C /home/cesar/ai-worktrees/hefesto-flujos-node-red-grupo-a` y `env -C <worktree>` (no `cd`).
- Commit por tarea: `git -C <worktree> add -- <rutas nuevas>` y luego
  `git -C <worktree> commit --only -m "<mensaje literal de la tarea>" -- <rutas>`. Mensaje en español, sin atribución
  a IA, sin `--no-verify`, sin `*_OMITIR`, sin `SKIP_PREPUSH`, sin subir `CARGA_MAX`.
- Sin Docker, sin `gh`, sin push. Nunca `git reset --hard`, `git stash`, `git checkout -- <archivo>` ni borrar ramas.
- Si un test de aceptación resulta contradictorio o imposible, **parar** y escribir el motivo en
  `.superpowers/minimax/node-red-kit-r2/bloqueo.md`; no reinterpretarlo.

## Tarea 1 — La envoltura firmada (y el almacén que se crea) quedan legibles con cualquier umask, y un fallo no deja restos

**Pasos**

1. `tests/firma_permisos.bats`: reemplazar el tercer test (`@test "el script no escribe ficheros con el modo heredado
   del umask"`, que es un grep) por los tres tests de comportamiento de abajo, literales. Conservar los tests 1 y 2 y
   el `setup`/`teardown` tal cual.
2. `scripts/respaldo_firma.py`, `guardar_envoltura_firmada` (línea 218). Reescribir el cuerpo así (conservando
   la signatura `guardar_envoltura_firmada(env: dict, firma: bytes, destino: Path) -> Path`, el docstring, el cálculo
   de `documento`/`cuerpo` de las líneas 221-223, sin cambios, y el contrato de errores). Nueva constante `PERMISO_ALMACEN = 0o711` junto a
   `PERMISO_ENVOLTURA`.
   a. **Almacén, sin carrera:** reemplazar `destino.parent.mkdir(parents=True, exist_ok=True)` por un recorrido de los
      ancestros de `destino.parent` **de arriba hacia abajo** (`reversed(list(destino.parent.parents))` seguido de
      `destino.parent`). Saltar `p` si `p.is_dir()` (sigue enlaces a propósito: los ancestros que ya existen son del
      operador); solo en la rama `FileExistsError` se exige además `not p.is_symlink()`. Esa diferencia va explicada
      en un comentario del código. Para cada `p` que no se salta: `p.mkdir()` **sin** `exist_ok` ni `parents`; si ese
      `mkdir` concreto tuvo éxito, `os.chmod(p, PERMISO_ALMACEN)`, y si ese `chmod` lanza, `os.rmdir(p)` dentro de
      `try/except OSError: pass` antes de relanzar (no queda un directorio con el modo del umask que un reintento
      saltaría para siempre); si `mkdir` lanza `FileExistsError`, exigir `p.is_dir() and not p.is_symlink()` y, si no
      se cumple, `raise _error("El almacen de envolturas firmadas
      no es un directorio: " + str(p), CODIGO_INSUMO)`. Todo el recorrido va dentro de
      `try: … except OSError as exc: raise _error("El almacen de envolturas firmadas no es escribible: " + str(exc),
      CODIGO_INSUMO) from exc` (sin capturar el `_error` propio: relanzarlo tal cual). Así solo se cambia el modo de lo
      que creó este proceso; un directorio que ya existía (del operador, o creado por otro entre medio) no se toca.
      Por qué: con umask 077 `mkdir` deja 0700 y el verificador de otro usuario no atraviesa el directorio aunque el
      archivo sea 0444. `0711` y no `0755`: el verificador abre la envoltura por nombre (`backup_id`,
      `scripts/respaldo_firma.py:214-215,274-279`) y solo necesita atravesar; nadie más lista los `backup_id`
      (minimización, Ley 21.719).
   b. `descriptor = os.open(destino, O_WRONLY|O_CREAT|O_EXCL|O_NOFOLLOW, PERMISO_ENVOLTURA)` en su `try` actual
      (`FileExistsError` → `_error(... "no se pisa", CODIGO_FIRMA)`; otro `OSError` → `_error(... "no es escribible",
      CODIGO_INSUMO)`), **sin** el `fchmod` adentro. Mover el comentario de `scripts/respaldo_firma.py:227-229` («El
      modo va explicito… `fchmod` fija el modo real») encima del `os.fchmod` del bloque c; en el `try` del `os.open` no
      queda ningún comentario sobre `fchmod`.
   c. **Una única ruta de limpieza, literal:**
      ```python
      f = None
      try:
          os.fchmod(descriptor, PERMISO_ENVOLTURA)
          f = os.fdopen(descriptor, "w", encoding="utf-8")
          f.write(cuerpo)
          f.flush()
          os.fsync(f.fileno())
          f.close()
      except OSError as exc:
          if f is not None:
              try:
                  f.close()
              except OSError:
                  pass
          else:
              try:
                  os.close(descriptor)
              except OSError:
                  pass
          mensaje = "El almacen de envolturas firmadas no es escribible: " + str(exc)
          try:
              os.unlink(destino)
          except OSError:
              mensaje += "; quedo un archivo incompleto en " + str(destino) + " que hay que retirar a mano"
          raise _error(mensaje, CODIGO_INSUMO) from exc
      return destino
      ```
      Nunca los dos cierres sobre el mismo descriptor. Por qué: con `O_EXCL` un archivo vacío o truncado bloquearía
      todo reintento con «ya tiene una envoltura firmada», y uno truncado rompería después la verificación.
3. Conservar los `os.chmod(…, PERMISO_TEMPORAL)` de `firmar_bytes` y `verificar_bytes` (los temporales viven en un
   `TemporaryDirectory` 0700; es defensa adicional y no se prueba aparte).

Nota: `_error` (`scripts/respaldo_firma.py:69`) **devuelve** la excepción (no la lanza); su código está en el atributo
`codigo` (`ErrorFirma`, línea 61, o `RespaldoError` de `scripts/respaldo_contrato.py`). Ninguna es `SystemExit`.

**Tests de aceptación** (agregar al final de `tests/firma_permisos.bats`, literales):

```bash
@test "la envoltura firmada queda 0444 y el almacen creado 0711 aunque el umask sea 077" {
  almacen="${base}/almacen/sub"
  run env RAIZ="$RAIZ" ALMACEN="$almacen" bash -c 'umask 077; python3 - <<PY
import os, sys
from pathlib import Path
sys.path.insert(0, os.path.join(os.environ["RAIZ"], "scripts"))
from respaldo_firma import guardar_envoltura_firmada
destino = Path(os.environ["ALMACEN"]) / "prueba.envol.json"
guardar_envoltura_firmada({"backup_id": "prueba"}, b"firma", destino)
print(oct(destino.parent.parent.parent.stat().st_mode & 0o777))
print(oct(destino.parent.parent.stat().st_mode & 0o777))
print(oct(destino.parent.stat().st_mode & 0o777))
print(oct(destino.stat().st_mode & 0o777))
PY'
  [ "$status" -eq 0 ] || { echo "fallo: $output"; return 1; }
  [ "${lines[-4]}" = "0o700" ] || { echo "ancestro del operador tocado: ${lines[-4]}"; return 1; }
  [ "${lines[-3]}" = "0o711" ] || { echo "almacen padre: ${lines[-3]}"; return 1; }
  [ "${lines[-2]}" = "0o711" ] || { echo "almacen: ${lines[-2]}"; return 1; }
  [ "${lines[-1]}" = "0o444" ] || { echo "envoltura: ${lines[-1]}"; return 1; }
}

@test "un directorio del operador que ya existia no cambia de modo" {
  almacen="${base}/operador"; mkdir -p "$almacen"; chmod 0750 "$almacen"
  run env RAIZ="$RAIZ" ALMACEN="$almacen" python3 - <<'PY'
import os, sys
from pathlib import Path
sys.path.insert(0, os.path.join(os.environ["RAIZ"], "scripts"))
from respaldo_firma import guardar_envoltura_firmada
destino = Path(os.environ["ALMACEN"]) / "prueba.envol.json"
guardar_envoltura_firmada({"backup_id": "prueba"}, b"firma", destino)
print(oct(destino.parent.stat().st_mode & 0o777))
PY
  [ "$status" -eq 0 ] || { echo "fallo: $output"; return 1; }
  [ "${lines[-1]}" = "0o750" ] || { echo "modo tocado: ${lines[-1]}"; return 1; }
}

@test "si fijar el modo o escribir falla no queda una envoltura que bloquee el reintento" {
  almacen="${base}/almacen"
  run env RAIZ="$RAIZ" ALMACEN="$almacen" python3 - <<'PY'
import os, sys
from pathlib import Path
sys.path.insert(0, os.path.join(os.environ["RAIZ"], "scripts"))
import respaldo_firma
destino = Path(os.environ["ALMACEN"]) / "prueba.envol.json"
destino.parent.mkdir(parents=True, exist_ok=True)
def lanza(e):
    def f(*a, **k):
        raise e
    return f
casos = (
    ("fchmod", {"fchmod": lanza(PermissionError(1, "fchmod denegado (simulado)"))}),
    ("fsync", {"fsync": lanza(OSError(28, "No space left on device (simulado)"))}),
    ("unlink", {"fsync": lanza(OSError(28, "No space left on device (simulado)")),
                "unlink": lanza(PermissionError(1, "almacen WORM (simulado)"))}),
)
for nombre, parches in casos:
    originales = {k: getattr(os, k) for k in parches}
    n0 = len(os.listdir("/proc/self/fd"))
    for k, v in parches.items():
        setattr(os, k, v)
    try:
        respaldo_firma.guardar_envoltura_firmada({"backup_id": "prueba"}, b"firma", destino)
        print(nombre, "NO-FALLO")
    except Exception as e:
        print(nombre, "excepcion", getattr(e, "codigo", "sin-codigo"))
        print(nombre, "mensaje", "aviso-incompleto" if ("quedo un archivo incompleto" in str(e) and str(destino) in str(e)) else "sin-aviso")
    finally:
        for k, v in originales.items():
            setattr(os, k, v)
    print(nombre, "fds", len(os.listdir("/proc/self/fd")) - n0)
    print(nombre, "existe" if destino.exists() else "limpio")
    if nombre == "unlink" and destino.exists():
        os.chmod(destino, 0o644)
        destino.unlink()
# el almacen no escribible tambien sale con codigo 5
otro = Path(os.environ["ALMACEN"]) / "nuevo" / "prueba.envol.json"
original = os.chmod
os.chmod = lanza(PermissionError(1, "chmod denegado (simulado)"))
try:
    respaldo_firma.guardar_envoltura_firmada({"backup_id": "prueba"}, b"firma", otro)
    print("chmod NO-FALLO")
except Exception as e:
    print("chmod excepcion", getattr(e, "codigo", "sin-codigo"))
finally:
    os.chmod = original
print("chmod", "existe" if otro.parent.exists() else "limpio")
# un archivo o un enlace colgante en la ruta del almacen: "no es un directorio", codigo 5
bloqueado = Path(os.environ["ALMACEN"]) / "es-archivo"
bloqueado.write_text("x")
colgante = Path(os.environ["ALMACEN"]) / "es-enlace"
os.symlink(str(Path(os.environ["ALMACEN"]) / "no-existe"), colgante)
for nombre, ruta in (("noesdir", bloqueado), ("enlace", colgante)):
    try:
        respaldo_firma.guardar_envoltura_firmada({"backup_id": "prueba"}, b"firma", ruta / "prueba.envol.json")
        print(nombre, "NO-FALLO")
    except Exception as e:
        print(nombre, "excepcion", getattr(e, "codigo", "sin-codigo"), "nodir" if "no es un directorio" in str(e) else "otro")
respaldo_firma.guardar_envoltura_firmada({"backup_id": "prueba"}, b"firma", destino)
print("reintento", oct(destino.stat().st_mode & 0o777))
PY
  [ "$status" -eq 0 ] || { echo "fallo: $output"; return 1; }
  for n in fchmod fsync; do
    [[ "$output" == *"$n excepcion 5"* ]] || { echo "$n: codigo inesperado: $output"; return 1; }
    [[ "$output" == *"$n fds 0"* ]] || { echo "$n: descriptor abierto: $output"; return 1; }
    [[ "$output" == *"$n limpio"* ]] || { echo "$n: quedo archivo: $output"; return 1; }
  done
  [[ "$output" == *"unlink excepcion 5"* ]] || { echo "unlink: codigo inesperado: $output"; return 1; }
  [[ "$output" == *"unlink mensaje aviso-incompleto"* ]] || { echo "unlink: sin aviso: $output"; return 1; }
  [[ "$output" == *"unlink fds 0"* ]] || { echo "unlink: descriptor abierto: $output"; return 1; }
  [[ "$output" == *"chmod excepcion 5"* ]] || { echo "chmod: codigo inesperado: $output"; return 1; }
  [[ "$output" == *"chmod limpio"* ]] || { echo "chmod: quedo el directorio: $output"; return 1; }
  [[ "$output" == *"noesdir excepcion 5 nodir"* ]] || { echo "noesdir: $output"; return 1; }
  [[ "$output" == *"enlace excepcion 5 nodir"* ]] || { echo "enlace: $output"; return 1; }
  [ "${lines[-1]}" = "reintento 0o444" ] || { echo "reintento: $output"; return 1; }
}
```

- Rojo hoy contra HEAD `1b21e69` (sin `fchmod`, sin chmod del almacén, sin limpieza): los tests 3 y 5 fallan (modo
  `0o400`/`0o700`; `fsync` deja `existe` y el reintento falla con «no se pisa»). El test 4 puede pasar ya en HEAD: es
  de regresión (protege al operador del nuevo chmod).
- Regresión: tests 1 y 2 de `tests/firma_permisos.bats` y `tests/respaldo.bats` completo.

**Verificación**

Rojo (los tests nuevos contra el script de HEAD, en una copia temporal que se borra siempre, sin tocar el worktree).
Se registra **sin** `--rojo`: el comando sale 0 solo si fallan exactamente los tests esperados, por la causa
esperada, y pasan los demás (así un test mal escrito o un import roto no cuentan como rojo):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh node-red-kit-r2 1 'bash -c "t=\$(mktemp -d); trap '"'"'rm -rf \$t'"'"' EXIT; git archive HEAD | tar -x -C \$t && cp tests/firma_permisos.bats \$t/tests/ && { bats --tap \$t/tests/firma_permisos.bats > \$t/out.tap 2>&1; true; } && cat \$t/out.tap && grep -q \"^not ok 3 \" \$t/out.tap && grep -q \"^not ok 5 \" \$t/out.tap && grep -q \"^ok 4 \" \$t/out.tap && ! grep -q \"^not ok [12] \" \$t/out.tap && grep -qE \"0o(400|700)\" \$t/out.tap && grep -qE \"NO-FALLO|fsync existe\" \$t/out.tap"'
```

Esperado: `exit=0` y en la salida TAP `not ok 3`, `not ok 5`, `ok 4`, la causa `0o400`/`0o700` y `NO-FALLO` o
`fsync existe`. Si sale ≠ 0, el test nuevo está mal escrito: corregir el test (no el código) y repetir.

Verde (en el worktree, después del código):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh node-red-kit-r2 1 'bats tests/firma_permisos.bats tests/respaldo.bats'
```

Esperado: todos `ok` (el test 1 puede seguir en `skip`), `exit=0`.

**Commit**

`git -C /home/cesar/ai-worktrees/hefesto-flujos-node-red-grupo-a add -- tests/firma_permisos.bats` y
`git -C /home/cesar/ai-worktrees/hefesto-flujos-node-red-grupo-a commit --only -m "Firma del respaldo: envoltura 0444 y almacen 0711 con cualquier umask, y un fallo al fijar el modo o escribir no deja un archivo que bloquee el reintento" -- scripts/respaldo_firma.py tests/firma_permisos.bats`

## Tarea final — Suite completa y escáneres

Cada comando por separado, desde la raíz del worktree:

```bash
V=~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh
bash $V node-red-kit-r2 final 'bats tests'
bash $V node-red-kit-r2 final 'python3 -m py_compile scripts/respaldo_firma.py'
bash $V node-red-kit-r2 final 'ruff check --isolated --select F scripts/respaldo_firma.py'
bash $V node-red-kit-r2 final 'gitleaks detect --config .gitleaks.toml --no-banner --redact . ; test $? -eq 0'
bash $V node-red-kit-r2 final 'red-team-fuzzer . ; test $? -eq 0'
bash $V node-red-kit-r2 final 'universal-pattern-detector --with-semgrep . ; test $? -eq 0'
```

Todos con `exit=0`. `ruff` 0.17.6 está en `/home/cesar/.local/bin/ruff`. Medido hoy antes de sellar:
`ruff check scripts/respaldo_firma.py` (config global del usuario) da 5 hallazgos preexistentes (EXE001 :1, BLE001
:105 y :291, PLW1510 :133 y :156) y `ruff check --isolated --select E,F` da E741 :95 y E501 :95/:225/:252, todos en
líneas que este plan no cambia o de estilo; `ruff check --isolated --select F` (errores reales de Pyflakes) sale 0.
La Tarea final usa ese último y los hallazgos de estilo quedan fuera de alcance. Si `--select F` reporta algo en
líneas que la Tarea 1 tocó, se corrige en la Tarea 1; si es preexistente, `bloqueo.md`. Si algún test de `bats tests`
necesita Docker y no hace `skip` por sí solo, **parar** y escribir `bloqueo.md` (ese archivo está fuera de alcance; Docker no está permitido en este plan). Sin
commit (no cambia archivos).

## Respuesta a la crítica (ronda 1, Opus)

Las 6 objeciones se aceptan y se incorporan: (1) chmod 0755 solo de los directorios que crea el script + test 3 y
test 4 de regresión; (2) limpieza con `close`/`unlink` en `try/except OSError` y siempre `_error(..., 5) from exc`,
con aviso si queda un archivo; (3) una única ruta de limpieza que cubre `fchmod`, `write`, `flush` y `fsync`, con test
de `fsync` → ENOSPC; (4) `codigo` en vez de `code`, sin `SystemExit`, y aserción del código 5; (5) conteo de
descriptores y reintento que debe funcionar; (6) rojo con `trap` que borra el temporal, `ruff` medido en
`~/.local/bin` y regla explícita de `bloqueo.md` para Docker o hallazgos preexistentes.

## Respuesta a la crítica (ronda 2, Opus)

Se aceptan e incorporan la 1 (rojo que comprueba exactamente qué falla y por qué, registrado sin `--rojo`), la 2
(`mkdir`/`chmod` del almacén dentro de `_error(..., 5)`, con caso `chmod` en el test 5), la 3 (`mkdir` sin
`exist_ok`, chmod solo de lo creado por este proceso, `FileExistsError` exige directorio real y no enlace), la 4
(vuelta `unlink` → `PermissionError` con aviso de archivo incompleto) y la 5 (cierre literal, nunca doble).

La 6 **no se acepta**: la regla vigente para este carril la fijó César el 10-dic («solo Claude Opus + modelos
baratos»): crítica `ARQ_CRITICOS=opus` y revisión `ARQUITECTO_CADENA=claude`. La cadena con Copilot del CLAUDE.md
global queda sustituida para esta tanda; no es una desviación por cuota.

## Respuesta a la crítica (ronda 3, Opus)

Se aceptan la 1 (una sola regla de rojo: el comando de la sección Verificación; ningún otro `--rojo`) y la 2 (ruff
medido hoy y citado arriba; la final usa `ruff check --isolated --select F`, que sale 0; el estilo preexistente queda
fuera de alcance).

## Respuesta a la crítica (ronda 4, Opus)

Se aceptan las cuatro: (1) `0444` es decisión del plan, el contrato no fija modo; (2) `PERMISO_ALMACEN = 0o711`
(solo atravesar; nadie lista los `backup_id`), test 3 y mensaje de commit ajustados; (3) `os.rmdir(p)` si falla el
`chmod` de un directorio recién creado, con `chmod limpio` en el test 5; (4) recorrido literal: salto por `is_dir()`
(sigue enlaces) y `not is_symlink()` solo en la rama `FileExistsError`, con comentario en el código.
Nota para la campaña de propagación: si otros kits usan `0755` para el almacén, conviene alinearlos a `0711`.

## Respuesta a la crítica (ronda 5, Opus)

Se aceptan las cinco: (1) test 4 con el directorio del operador en `0750` (distinto de `PERMISO_ALMACEN`), así un
`chmod` incondicional lo rompe; (2) test 3 exige que el ancestro `base` (creado por `mktemp -d`, `0700`) quede
intacto; (3) test 5 cubre la rama `FileExistsError` con un archivo y con un enlace colgante (código 5, «no es un
directorio»); en HEAD un archivo en la ruta da traceback sin código, así que el caso también es rojo; (4) el
comentario de `respaldo_firma.py:227-229` se mueve sobre el `fchmod` del bloque c; (5) «firma» pasa a «signatura» y se
conserva literal el cálculo de `documento`/`cuerpo` (líneas 221-223).

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus. Las cinco objeciones de la ronda 5 se aplicaron con la corrección literal del crítico;
no queda ninguna abierta. Riesgo residual (menor): el rojo de los tests 3 y 5 contra HEAD `1b21e69` no se volvió a
medir tras añadir los casos nuevos; no bloquea la construcción porque los casos añadidos fallan también en HEAD
(HEAD no cambia modos ni tiene la rama «no es un directorio») y el test 4 sigue verde en HEAD (no hace chmod).

## Fuera de alcance

- Cualquier otro archivo del kit, la receta, los guards, el catálogo y la documentación.
- Documentar `genpkey` en `docs/CONTRATO-RESPALDO.md` (el test 1 sigue en `skip`).
- Los hallazgos de estilo de ruff preexistentes (E741, E501, EXE001, BLE001, PLW1510).
- Push, PR y merge (los hace el arquitecto después de `revisar`).

PLAN_LISTO
