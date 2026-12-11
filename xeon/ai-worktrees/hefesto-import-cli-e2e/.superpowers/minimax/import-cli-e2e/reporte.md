# Reporte del constructor — import-cli-e2e

Commits locales (rama feature/import-cli-e2e, sin push):

| Tarea | Commit | Qué |
|---|---|---|
| 1 | 8115c02 | `{}` vs `[]` (`erroresDeForma`/`erroresDeJson`, `ModuloIr::desdeJson`) y regex sin ceros iniciales (PHP y Python) |
| 2 | c28d3ef | `Procesos/*`, `OrigenDeImportacion`, `PuenteDataPy` |
| 3 | 9b03674 | `Compilador` atómico, `no_determinista` en `module verify`, `moduloDePrueba()` compila el corpus |
| 4 | 96b8a0f | `ComandoImport` + registro en `Aplicacion` |
| 5 | 63a04ac | `Meta::agregarModulo` y `module add` |
| 6 | — | solo verificaciones (sin cambios de código) |

Todas las verificaciones de las Tareas 1-5 se repitieron sobre 63a04ac (bloques al final de `verificacion.txt`).

## Desvíos del plan (ver bloqueo.md)

1. `pest tests/Generador/Importador` y `pest --testsuite=Generador` quedan en rojo por un fatal PREVIO a este
   carril (choque de clases entre tests de los carriles 4 y 5). Cubierto con: suite sin `Importador/Emisores`
   (verde) + cada archivo de `Emisores/` por separado (verde).
2. `import --version=` es imposible en Symfony Console (opción global reservada e interceptada en `doRun`):
   se llama `--module-version=`. Decisión pendiente del arquitecto.
3. `ComandoImportTest`: el dataset de errores usaba `base_path()` al cargar el archivo (antes de la app); se
   cambió por `dirname(__DIR__, 3)`, como ya hace `ValidadorIrTest`. Sin otro cambio al test del plan.
4. PHPStan sobre subdirectorios: neon temporal fuera del repo que solo apaga `reportUnmatchedIgnoredErrors`.
   La corrida completa (`phpstan analyse` sin rutas, Tarea 6) usa el `phpstan.neon` del repo y da OK.
5. Pint reescribió los FQCN del nuevo `moduloDePrueba()` como `use` en `ComandoModuleTest.php`.

## Evidencia que NO vale

- Tarea 1, bloque `./vendor/bin/phpstan analyse --memory-limit=2G generador/Importador 2>&1 | tail -4` con
  exit=0: sin `pipefail` el código era el de `tail`; la salida decía «Found 1 error» (el patrón ignorado sin
  calzar). Se repitió con `pipefail` (exit=1, mismo motivo) y con el neon temporal (exit=0).
- Primeros `--rojo` de la Tarea 1 con exit=0: mismo problema de `tail`; se repitieron con `pipefail`.

## Notas

- `data-py/.venv` no existe: uv usó `UV_PROJECT_ENVIRONMENT=/home/cesar/ai-worktrees/_venvs/import-cli-e2e`.
- Warnings de Pest = `.env` ausente en el worktree (crearlo está denegado).
- Escáneres: red-team-fuzzer 0 ALTO / 0 MEDIO; universal-pattern-detector exit 0, en los archivos del carril
  solo hallazgos BAJO (tamaño de `ComandoModule::agregar` y similares).
- La suite sin `Emisores/` reporta 1 test «risky»; no se identificó cuál.

## Reanudación (2026-11-26, sobre HEAD 56d6ec3)

- Sin cambios de código ni commits nuevos: el fatal `AtencionClinica` ya lo resolvió el merge 56d6ec3.
- Se repitieron en serie TODAS las verificaciones de las Tareas 1-6 y `final` sobre 56d6ec3; todas exit=0, incluidos
  `pest tests/Generador/Importador` (Tareas 1 y 3) y `pest --testsuite=Generador` (Tarea 6: 877 warnings de dotenv,
  1 risky, 0 fallos, 110 s), PHPStan completo, `pint --test`, red-team-fuzzer y universal-pattern-detector.
- Se retiraron (`VERIFICAR-RETIRADO`, salida conservada) los dos bloques de la Tarea 1 con
  `phpstan analyse generador/Importador` sin el neon temporal: uno era evidencia inválida (exit de `tail`) y el otro
  falla siempre por el patrón ignorado sin calzar; el arquitecto aceptó el neon temporal.
- `comprobar-entrega.sh` sobre el plan y `verificacion.txt`: exit 0.
- `--module-version=` queda como está (aprobado); ya figura en el `--help` de `import`.
