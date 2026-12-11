# Reporte — `privacidad:registro` (laravel-muni-shared)

Rama `feature/privacidad-registro-20261128` en el worktree
`~/ai-worktrees/privacidad-registro/laravel-muni-shared`. Todo local: sin push,
sin tag, sin cambio de versión.

## Qué quedó implementado

Plan `.superpowers/minimax/privacidad-registro/plan.md`, tarea por tarea.

| Tarea | Commit | Verificación |
|---|---|---|
| 1 — fixtures y tests de aceptación (ROJO) | `5f9fe74` | `pest tests/Privacidad/RegistroTratamientoTest.php` → exit 2 (13 failed, «command does not exist») |
| 1 — el mismo test, ya con el código (VERDE) | — | `pest tests/Privacidad/RegistroTratamientoTest.php` → exit 0 (14 passed) — lo exige la compuerta de entrega: cada `## Tarea N` del plan necesita un bloque verde, no solo el rojo del TDD |
| 2 — implementación mínima (VERDE) | `4fba3b2` | `pest tests/Privacidad/RegistroTratamientoTest.php` → exit 0 · `pest` (suite completa) → exit 0 |
| 3 — calidad y CHANGELOG | `6e1768c` | `pint --test && phpstan && pest` → exit 0 |
| extra — bug de truncado + test | `3042f4e` | test nuevo, verificado que falla con el fix revertido |
| extra — README y `docs/privacidad/modulo.md` | `e7fc673` | — |
| final | — | `pint --test && phpstan && pest && red-team-fuzzer . && universal-pattern-detector --with-semgrep .` → exit 0 |

## Ronda de corrección — revisión 1

La revisión 1 (compuertas mecánicas) pedía **CAMBIOS** por un solo motivo:
«Tarea 1 sin verificación en verde».

**Motivo exacto**: la compuerta de entrega (`comprobar-entrega.sh`, regla 4) exige que
cada `## Tarea N` del plan tenga un bloque de verificación **verde** (`rojo=0` con
`exit=0`). La Tarea 1 solo tenía su bloque **rojo** (`rojo=1`, `exit=2`), que es
la evidencia correcta del TDD pero que la compuerta no cuenta: el rojo se
registró con `--rojo` justamente porque el test tenía que fallar antes del
código.

**Lo que se hizo**: una vez implementado el código, el mismo comando de
verificación de la Tarea 1 se volvió a correr y se registró **en verde**
(`verificar.sh privacidad-registro 1 'vendor/bin/pest tests/Privacidad/RegistroTratamientoTest.php'`
→ exit 0, 14 passed). El bloque rojo original **se conserva**: las dos marcas
quedan en `verificacion.txt`, y la evidencia del TDD sigue ahí.

No hizo falta tocar código: la implementación ya estaba conforme al plan
(comprobado archivo por archivo contra el «Diseño» del plan). Lo que sí se
volvió a correr, completo, en esta ronda: Tarea 1 (verde), Tarea 2 (test de
aceptación + suite completa), Tarea 3 (pint + phpstan + pest) y la verificación
final con los dos escáneres. `comprobar-entrega.sh` sale con **0** (sin motivos).

Además se verificó, con una prueba temporal que se borró después, que el
comando funciona con las rutas **por omisión** (`app/Models`,
`routes/console.php`, `docs/registro-tratamiento.md`): sin modelos y sin
`routes/console.php` el documento lo dice y no revienta, y ninguna ruta del
documento es absoluta.

Clases nuevas en `src/Privacidad/Registro/` (namespace `Muni\Shared\Privacidad\Registro`):
`ColumnaDescrita`, `ModeloDescrito`, `CategoriasSugeridas`, `ExploradorDeModelos`,
`GeneradorDeRegistro`. Comando en `src/Privacidad/Console/RegistroTratamientoCommand.php`,
registrado en el provider. Sin patrón de diseño introducido (el plan dijo que no
amerita uno); la separación en value objects + explorador + generador es la del plan.

## Desviación del plan, con su motivo

**El plan dice**: «El RAT se obtiene con `Artisan::call('privacidad:rat', ['--json' => true])`
+ `Artisan::output()`».

**Eso no funciona con el test del plan**, y no es una opinión: está medido.
`Illuminate\Console\Application::call()` reemplaza el búfer de salida de la consola
por el del comando anidado (`$this->lastOutput = $outputBuffer ?: new BufferedOutput`),
y `Artisan::output()` devuelve ese búfer. Con la llamada anidada, el documento que
`privacidad:registro` imprime se pierde y el helper `documento()` del test lee una
cadena vacía. Verificado en este repo antes de escribir código:

```
anidado (Artisan::call)  →  Artisan::output() = ""          ← el documento se perdió
find() + run() con búfer propio  →  Artisan::output() = "DOCUMENTO-SALIDA…"
```

**Lo que se hizo**: el comando anidado se corre con `find()` + `run()` sobre un
`BufferedOutput` propio (`RegistroTratamientoCommand::rat()`), que es lo que permite
que el búfer de afuera —el que devuelve `Artisan::output()`— siga con el documento.
Se sigue **reutilizando el comando `privacidad:rat`**: no se reimplementó la consulta
de finalidades ni se tocó `ExportarRatCommand`. El test del plan se usó tal cual.

Si el arquitecto prefiere el mecanismo literal del plan, el ajuste es de una línea
(`Artisan::call` en vez de `find()`+`run()`) **y obliga a cambiar el helper
`documento()`** del test para que lea el archivo en vez de la salida estándar.

## Un test más que el plan

`--escribir` sobre un archivo existente ilegible lo truncaba: `file_get_contents`
devuelve `false` y `(string) false` es `''`, así que el comando escribía un
documento vacío sobre el registro del sistema. Ahora sale con error 1 y no toca el
archivo. El test (`--escribir no trunca un archivo que no se puede leer`) se verificó
**revertiendo el fix**: sin el guardián falla.

## Hallazgos de los escáneres (0 ALTO, 0 MEDIO, 3 BAJO)

`red-team-fuzzer .` → 0 ALTO, 0 MEDIO, salida 0.
`universal-pattern-detector --with-semgrep .` → 3 BAJO, salida 0. Los tres:

1. **`MuniSharedServiceProvider.php`, «Clase Diosa» (351 líneas, umbral 350)** —
   preexistente: el archivo tenía 349 líneas y el plan obliga a registrar el comando
   ahí (+2). No se tocó la estructura del provider: eso es refactor de otro alcance.
2. **`RegistroTratamientoCommand.php:177`, «llamada HTTP externa (`fetch(`)»** —
   falso positivo: es `BufferedOutput::fetch()` de Symfony. El comando no hace
   ninguna llamada de red.
3. **`GeneradorDeRegistro.php`, «Clase Diosa» (568 líneas, 26 métodos)** — el
   detector cuenta líneas físicas; el código real son **319 líneas** (143 de
   docblocks y 106 en blanco, el estilo del repo: ver `ExportarRatCommand`). La clase
   tiene una sola responsabilidad —renderizar UN documento— y su reparto de clases es
   el que el plan fijó. No se dividió para no apartarse del diseño sellado; si el
   arquitecto lo quiere dividido, el corte natural es un value object `FinalidadDescrita`
   (los cuatro helpers que leen una fila de `privacidad_finalidades`).

## Fuera de alcance respetado

No se tocó: `respaldo:*`, `tools/simulacro-restauracion.sh`, la integración al
scaffold, la versión, el tag, `.githooks/`, `config/privacidad.php`, `composer.json`.
Las tres claves `privacidad.registro.*` se leen con `config(..., <defecto>)` y no se
declararon en `config/privacidad.php` (como manda el plan).

## Lo que sí se tocó fuera de lo que pedía el plan

- `README.md`: una línea en la lista de `### Comandos` (el README lista todos los
  comandos hermanos; un comando nuevo sin listar se ve como si no existiera).
- `docs/privacidad/modulo.md`: el bloque `## Comandos` y un párrafo con la explicación.
  Los dos son documentación del paquete y no cambian comportamiento.

## Notas para la revisión

- La evidencia de cada verificación está en `verificacion.txt` (códigos de salida
  reales). No hay `bloqueo.md`: el plan se cumple entero.
- Sin `bloqueo.md` no hay nada que replanificar.
- No se hizo push, merge, tag ni bump de versión (el plan no los pide y
  `CLAUDE.md` del repo los deja para César).
