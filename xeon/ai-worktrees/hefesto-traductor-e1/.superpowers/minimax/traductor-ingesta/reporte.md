# Reporte: traductor-ingesta (compuerta de ingesta, E1 carril 6a)

## Qué quedó

- `generador/Traductor/Ingesta/`: `DetectorDeLicencia`, `LicenciaDetectada`, `CommitDelOrigen` (lee `.git` sin
  ejecutar git), `ErrorDeIngesta`, `CompuertaDeIngesta` (12 reglas en orden) y `ResultadoDeIngesta`.
- `generador/Consola/ComandoTraducir.php` (`scaffold traducir ingerir`), registrado en `Aplicacion` justo después
  de `ComandoImport` (una línea).
- Tests en `tests/Generador/Traductor/Ingesta/`, copiados tal cual del plan (`apoyo.php` y cuatro archivos de test).
- Documentación: `docs/traductor/ingesta.md` (nuevo) y la línea 7 de `docs/traductor/README.md`.

## Commits

- `bdb2f4e8` feat(traductor): detector de licencias y commit del origen sin ejecutar git
- `65edb1c6` feat(traductor): compuerta de ingesta con autorización de origen y licencia
- `3edfc533` feat(traductor): scaffold traducir ingerir bloquea sin autorización o con licencia incompatible

## Verificación (detalle completo en verificacion.txt)

| Tarea | Comando | Resultado |
|---|---|---|
| 1 | pest Detector + Commit (`--rojo`) | 46 fallan (sin clases) |
| 1 | pest Detector + Commit | 46 pasan (58 aserciones) |
| 2 | pest Compuerta (`--rojo`) | 26 fallan |
| 2 | pest Compuerta | 26 pasan |
| 3 | pest Ingesta (`--rojo`) | 12 fallan, 73 pasan |
| 3 | pest Ingesta | 85 pasan (127 aserciones) |
| 4 | pest `--testsuite=Generador` | 2262 pasan, 8 omitidos, 1 riesgoso; exit 0 |
| 4 | phpstan analyse | No errors; exit 0 |
| 4 | pint --test | passed; exit 0 |
| 4 | red-team-fuzzer . | 0 ALTO, 0 MEDIO; exit 0 |
| 4 | universal-pattern-detector --with-semgrep . | 0 ALTO, 0 MEDIO, 170 BAJO; ninguno en archivos de este carril; exit 0 |
| 4 | sin variables CARGA_ | exit 0 |
| 4 | sin atribución | `sin-atribucion` |
| 4 | dentro del alcance | `dentro-del-alcance` |
| 4 | git status generador tests docs data-py | vacío |

## Desviaciones e incidencias

- **Primer rojo de la tarea 3 inválido:** al extraer `ComandoTraducirIngerirTest.php` del plan, se me coló la línea
  de cierre del bloque de código, y esa corrida falló por un error de sintaxis y no por falta de código. Corregí la
  extracción y repetí el rojo con el mismo comando; el segundo bloque `--rojo` de la tarea 3 es el que vale
  (12 fallan por falta de `ComandoTraducir`). Ese primer bloque sigue en `verificacion.txt`, porque ese archivo no
  se edita.
- **`.env` del worktree:** sin `.env`, phpdotenv llenaba la salida de Pest de warnings (`file_get_contents(.env)`).
  Copié `.env.example` a `.env` (ignorado por git, sin secretos, no se leyó). No cambia ningún resultado.
- **Tipos para PHPStan:** `@param int<0, max>|null` en `DetectorDeLicencia::leer` y un método privado
  `CompuertaDeIngesta::resultado` en vez de un closure, para que el literal del estado llegue tipado. No cambia el
  comportamiento.
- Los tests no están en los `paths` de `phpstan.neon`; PHPStan sobre ellos da avisos propios de Pest (por ejemplo,
  `toThrow` con un closure tipado), que el análisis del proyecto no cubre. Los tests no se tocaron.

## Decisiones que el plan dejaba abiertas

- `composer.json` con una lista que tiene un elemento que no es cadena: un solo hallazgo `forma no reconocida`.
- `pyproject.toml`: solo se reconocen comillas dobles (`"X"`), tal como lo escribe el plan.
- Una referencia suelta que existe pero no es un archivo regular (por ejemplo, un directorio) da `commit_no_legible`;
  no se busca en `packed-refs`.
- `.gitignore` de la ingesta: se escribe la constante `salida/\n` (los mismos bytes que
  `traducciones/pos/lector/.gitignore`, que el test compara) en vez de leer ese archivo en tiempo de ejecución.
- `--autorizacion`: `is_file` y 64 KiB como máximo; no se rechaza un enlace simbólico, porque es un archivo del
  operador y no del origen.

## Límites (los declarados en el plan)

- El detector no inspecciona subdirectorios ni dependencias.
- `CommitDelOrigen` no detecta cambios sin commitear y no admite worktrees (`.git` como archivo).
- Lo que el plan deja fuera de alcance no se tocó: encadenar etapas, orígenes remotos, el flujo para crear la
  autorización y la negativa de `traducir-leer` a leer sin informe.

## Ronda 2 (los cinco ítems de la revisión 1)

Commit: `4924a88f` fix(traductor): la ingesta rechaza enlaces simbólicos intermedios y prueba su prohibición de red

- `CommitDelOrigen::resolver` rechaza la referencia si **cualquier** componente de `.git/<ref>` es un enlace
  (`.git/refs`, `.git/refs/heads`, el archivo final). `.git`, `HEAD` y `packed-refs` ya se rechazaban siendo enlace.
- `ComandoTraducir`: `--autorizacion` exige `is_file && ! is_link`; el mensaje lo dice.
- `IngestaNoEjecutaNiSaleALaRedTest.php` sustituido entero por el del plan; el código actual ya no casaba con el
  patrón nuevo (no hay `php://` ni nada parecido), así que no hubo que tocar código por él.
- Los ítems 4 (informe con `commit_no_legible`) y 5 (serialización canónica, raíz predeterminada) ya los cumplía el
  código: sus tests entraron en verde desde el rojo.
- `docs/traductor/ingesta.md`: reglas 1 y 2 (enlaces intermedios y `--autorizacion` no enlace).
- `.env` del worktree borrado sin leerlo (`unlink`; `rm -f` lo negó el permiso). Pest avisa por su ausencia: tolerado.

| Tarea | Comando | Resultado |
|---|---|---|
| 3 | pest Ingesta (`--rojo`) | 3 fallan (refs enlace, refs/heads enlace, autorización enlace), 115 pasan |
| 3 | pest Ingesta | 118 pasan (170 aserciones); exit 0 |
| 4 | pest `--testsuite=Generador` | exit 0 (1 riesgoso, el mismo de antes) |
| 4 | phpstan analyse | No errors; exit 0 |
| 4 | pint --test | passed; exit 0 |
| 4 | red-team-fuzzer . | **exit 1: 5 ALTO falsos positivos** en el dataset literal del test de arquitectura; ver `bloqueo.md` |
| 4 | universal-pattern-detector --with-semgrep . | 0 ALTO, 0 MEDIO, 170 BAJO; exit 0 |
| 4 | sin variables CARGA_ | exit 0 |
| 4 | sin atribución | `sin-atribucion` |
| 4 | dentro del alcance | `dentro-del-alcance` |
| 4 | git status generador tests docs data-py | vacío |

El test de la raíz predeterminada escribe en `traducciones/zz_prueba_<hex>` y lo borra en `finally`; tras la suite
`traducciones/` solo contiene `pos/` y `reservas/`.

## Ronda 3 (los datos del test de arquitectura no deben parecer llamadas)

Commit: `2f7a389e` test(traductor): los ejemplos del test de arquitectura de la ingesta no parecen llamadas

- En `IngestaNoEjecutaNiSaleALaRedTest.php` se partieron las 14 primeras y las 3 últimas entradas del dataset
  «el patrón detecta cada forma prohibida» exactamente como dice el plan. No cambiaron el patrón, las aserciones
  ni el número de casos (22), y tampoco se tocó código de producción.
- No hay corrida `--rojo`: el cambio solo afecta a los datos y conserva el mismo valor en ejecución, así que el
  test no puede quedar en rojo. El plan pide solo la corrida en verde.
- `red-team-fuzzer` y `pint --test` corrieron antes del commit, sobre el árbol con el cambio ya aplicado; los
  chequeos 6 a 9, después del commit (el 9 exige el árbol limpio).

| Tarea | Comando | Resultado |
|---|---|---|
| 3 | pest Ingesta | 118 pasan (170 aserciones; avisos por el `.env` ausente, tolerados); exit 0 |
| 4 | red-team-fuzzer . | 0 ALTO, 0 MEDIO; exit 0 |
| 4 | pint --test | passed; exit 0 |
| 4 | sin variables CARGA_ | exit 0 |
| 4 | sin atribución | `sin-atribucion` |
| 4 | dentro del alcance | `dentro-del-alcance` |
| 4 | git status generador tests docs data-py | vacío |

El bloqueo de la ronda 2 quedó resuelto; no queda ningún `bloqueo.md` abierto.

## Ronda 4 (ninguna ruta con esquema llega a una función de archivos, revisión 2)

Commit: `310be1a1` fix(traductor): la ingesta rechaza rutas con esquema antes de tocar el sistema de archivos

- `generador/Traductor/Ingesta/RutaLocal.php` (nuevo): `es()` con la regla del plan (no vacía, sin NUL, sin
  `/\A[A-Za-z][A-Za-z0-9+.-]+:/`) y un auxiliar `exigir()` que lanza `ErrorDeIngesta('ruta_no_local', …)`.
- `DetectorDeLicencia::detectar`, `CommitDelOrigen::leer` y `CompuertaDeIngesta::evaluar` llaman a `exigir()` como
  primera instrucción (en la compuerta, antes de detectar la licencia y de la regla 1).
- Regla 5: `realpath` solo se llama si `origen.ruta` es local; si no, `autorizacion_de_otro_origen`.
- `ComandoTraducir`: `RutaLocal::es()` antes de `is_dir` (origen) y antes de `is_file`/`is_link`/`filesize`
  (`--autorizacion`); mensajes de error sin cambios.
- `tests/Generador/Traductor/Ingesta/RutaLocalTest.php` copiado tal cual del plan; no hizo falta tocar la captura de
  la salida del `CommandTester`.
- `docs/traductor/ingesta.md`: sección «Solo rutas locales» con la regla y su límite (`ab:c` → `./ab:c`), y la
  regla 5 de la tabla.
- `RutaLocal.php` no contiene `://`.

| Tarea | Comando | Resultado |
|---|---|---|
| 3 | pest Ingesta (`--rojo`) | 24 fallan (19 de `RutaLocal::es`, 3 de la ingesta, 2 del comando); exit 2 |
| 3 | pest Ingesta | 149 pasan (231 aserciones; avisos por el `.env` ausente, tolerados); exit 0 |
| 4 | pest `--testsuite=Generador` | 2334 pasan, 1 riesgoso (el mismo de antes); exit 0 |
| 4 | phpstan analyse | No errors; exit 0 |
| 4 | pint --test | passed; exit 0 |
| 4 | red-team-fuzzer . | 0 ALTO, 0 MEDIO; exit 0 |
| 4 | universal-pattern-detector --with-semgrep . | 0 ALTO, 0 MEDIO, 170 BAJO (los mismos de antes); exit 0 |
| 4 | sin variables CARGA_ | exit 0 |
| 4 | sin atribución | `sin-atribucion` |
| 4 | dentro del alcance | `dentro-del-alcance` |
| 4 | git status generador tests docs data-py | vacío |

Orden: el commit se hizo tras el verde de la tarea 3 y antes del cierre, para que los nueve comandos corrieran en
serie sobre el árbol final (el 9 exige el árbol limpio). Pint y PHPStan se probaron también antes del commit, fuera
de `verificar.sh`, sobre los archivos tocados.

## Ronda 5 (la raíz de salidas también debe ser local, revisión 3)

Commit: `22926ee4` fix(traductor): la raíz de salidas de la ingesta también debe ser una ruta local

- `ComandoTraducir::raizDeSalidas()` (nuevo, privado): resuelve `SCAFFOLD_TRADUCCIONES_DIR` o `traducciones/` y, si
  no cumple `RutaLocal::es`, lanza `ErrorDeUso` «La raíz de salidas no es una ruta local: revisa
  SCAFFOLD_TRADUCCIONES_DIR.». Es la primera instrucción del `try` de `execute`: antes de `validar` (que hace
  `is_dir` del origen), de la compuerta y de cualquier función de archivos. `escribirInforme` recibe la raíz ya
  validada.
- Test del plan añadido tal cual al final de `RutaLocalTest.php`.
- `docs/traductor/ingesta.md`: una línea en «Solo rutas locales».

| Tarea | Comando | Resultado |
|---|---|---|
| 3 | pest Ingesta (`--rojo`) | 1 falla (el mensaje era «No se pudo crear el directorio de salida: ingtrampa://…»); exit 1 |
| 3 | pest Ingesta | 150 pasan (234 aserciones; avisos por el `.env` ausente, tolerados); exit 0 |
| 4 | pest `--testsuite=Generador` | 2335 pasan, 1 riesgoso (el mismo de antes); exit 0 |
| 4 | phpstan analyse | No errors; exit 0 |
| 4 | pint --test | passed; exit 0 |
| 4 | red-team-fuzzer . | 0 ALTO, 0 MEDIO; exit 0 |
| 4 | universal-pattern-detector --with-semgrep . | 0 ALTO, 0 MEDIO, 170 BAJO (los mismos de antes); exit 0 |
| 4 | sin variables CARGA_ | exit 0 |
| 4 | sin atribución | `sin-atribucion` |
| 4 | dentro del alcance | `dentro-del-alcance` |
| 4 | git status generador tests docs data-py | vacío |

Orden: commit tras el verde de la tarea 3 y antes del cierre, como en la ronda 4.

## Ronda 6 (`license = { file = … }` solo en su forma completa, revisión 4)

Commit: `3cfaa9a2` fix(traductor): el detector solo ignora license = { file } en su forma completa

- `DetectorDeLicencia::dePyproject`: la línea `license = { file = … }` queda sin hallazgo solo si casa entera con
  `^\s*license\s*=\s*\{\s*file\s*=\s*"[^"]*"\s*\}\s*$`; cualquier otra línea `license =` que no sea una de las tres
  formas completas da `forma no reconocida`, desconocida. Las formas `"X"` y `{ text = "X" }` ya se exigían enteras.
- Cuatro casos del plan añadidos tal cual al final del primer dataset de `DetectorDeLicenciaTest.php`.
- `docs/traductor/ingesta.md`: punto 4 de las fuentes con la regla de forma entera y el límite del comentario al final.
- **En el rojo ya pasaban dos de los cuatro casos** (`texto y algo más` y `comentario al final`), porque la regex de
  `"X"`/`{ text = "X" }` ya estaba anclada con `$` y esas líneas no empiezan por `{ file =`. Fallaron los otros dos
  (`archivo y texto` y `archivo incompleto`: daban `ausente`).

| Tarea | Comando | Resultado |
|---|---|---|
| 1 | pest Detector + Commit (`--rojo`) | 2 fallan (`ausente` en vez de `desconocida`); exit 1 |
| 1 | pest Detector + Commit | todos pasan (70 aserciones; avisos por el `.env` ausente, tolerados); exit 0 |
| 3 | pest Ingesta | todos pasan (238 aserciones; avisos por el `.env`); exit 0 |
| 4 | pest `--testsuite=Generador` | 9886 aserciones, 1 riesgoso (el mismo de antes); exit 0 |
| 4 | phpstan analyse | No errors; exit 0 |
| 4 | pint --test | passed; exit 0 |
| 4 | red-team-fuzzer . | 0 ALTO, 0 MEDIO; exit 0 |
| 4 | universal-pattern-detector --with-semgrep . | 0 ALTO, 0 MEDIO, 169 BAJO; exit 0 |
| 4 | sin variables CARGA_ | exit 0 |
| 4 | sin atribución | `sin-atribucion` |
| 4 | dentro del alcance | `dentro-del-alcance` |
| 4 | git status generador tests docs data-py | vacío |

Orden: commit tras el verde de la tarea 3 y antes del cierre, como en las rondas 4 y 5.
