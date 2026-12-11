# Bloqueo parcial (previo a este carril): `pest tests/Generador/Importador` no puede quedar verde

No detuvo la construcción: las tareas siguieron y cada una se verificó por archivo. Lo que falla es el
comando de verificación del plan que corre el directorio entero (Tareas 1 y 3) y la suite `Generador` (Tarea 6).

## Qué pasa

`php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador` muere con un error fatal **antes de
llegar a los tests de este carril**, y ya pasaba en `949302e` (HEAD al empezar, sin ningún cambio mío):

```
Pest\Exceptions\FatalException
Cannot redeclare class App\Modulos\Veterinaria\Models\AtencionClinica
(previously declared in tests/Generador/fixtures/emisores-ui/modelos-minimos.php:32)
at /tmp/emisores-datos-<hex>/app/Modulos/Veterinaria/Models/AtencionClinica.php:19
```

Causa: dos tests de carriles distintos cargan en el mismo proceso de Pest clases con el mismo FQCN:

- `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php:43` (carril 5) hace `require_once` de
  `tests/Generador/fixtures/emisores-ui/modelos-minimos.php`, que declara `App\Modulos\Veterinaria\Models\AtencionClinica`
  (y otros modelos mínimos).
- `tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php:37-47` (carril 4) emite los modelos reales del
  módulo veterinaria a un tmp y hace `require_once` de cada uno: mismo FQCN, otro archivo ⇒ fatal.

Cada carril pasaba solo; al fusionar los dos (`8295378` y `2eeb981`) chocan. Arreglarlo es tocar tests de
los carriles 4/5, que el plan deja fuera de alcance («Cambios en parsers, sintetizador o emisores (carriles 2-5)»),
así que no lo improvisé.

## Qué hice en su lugar

- El comando del plan se corrió igual y quedó registrado en rojo en `verificacion.txt` (evidencia real).
- Además se registró, en verde, `pest $(ls tests/Generador/Importador/*.php)` (todos los tests del
  directorio salvo la subcarpeta `Emisores/`) y los archivos nuevos de cada tarea por separado.

## Qué hace falta decidir (arquitecto)

Una de dos, en otro plan o en este con re-plan:
1. Que `modelos-minimos.php` del carril 5 use otro namespace (o que `uiCargarVeterinaria()` no cargue los
   modelos mínimos si las clases ya existen), o
2. Que `emisoresInstalar()` del carril 4 no haga `require_once` de los modelos si `class_exists(..., false)`.

## Otros dos detalles del entorno (no bloquean)

- PHPStan sobre un subdirectorio (`analyse generador/Importador`) falla con «Ignored error pattern … was not
  matched» por un `ignoreErrors` de `phpstan.neon` acotado a `presets/inertia-react/archivos/app/*`. No es un
  error de código: se verificó con un neon temporal fuera del repo (`/tmp/phpstan-import-cli-e2e.neon`) que
  incluye `phpstan.neon` y solo pone `reportUnmatchedIgnoredErrors: false`. La corrida sin rutas (Tarea 6) usa
  el `phpstan.neon` del repo tal cual.
- El worktree no tiene `.env` (crearlo está denegado por permisos): cada test Pest muestra un warning de
  dotenv (`file_get_contents(.../.env): Failed to open stream`). Son warnings, no fallos.

# Tarea 4: la opción `--version=` de `import` no puede existir (decisión pendiente del arquitecto)

El plan pide `--version=` (VALUE_REQUIRED) en `scaffold import`. Symfony Console ya define `--version|-V`
como opción global de la aplicación (`vendor/symfony/console/Application.php:1201`), y:

- `addOption('version', …)` en el comando hace fallar al propio comando: `php bin/scaffold import --help`
  ⇒ «An option named "version" already exists.» (comprobado).
- Aunque se quitara de la definición global, `Application::doRun()` intercepta `--version` antes de
  correr cualquier comando (`Application.php:285`, `hasParameterOption(['--version', '-V'], true)`, que
  también calza con `--version=1.2.0`): `scaffold import x --version=1.2.0` imprimiría «scaffold 2.0.0» y
  saldría 0 sin importar nada.

Lo provisional (para no frenar la Tarea 5): la opción se llama `--module-version=` y se pasa al puente
como `--version` de `hefesto-data import-ir` (ahí no hay choque: es argparse). Ningún test del plan usa
la opción. Si el arquitecto prefiere otro nombre, es un cambio de una línea en
`generador/Consola/ComandoImport.php`.
