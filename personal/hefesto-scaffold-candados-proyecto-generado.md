# hefesto-scaffold candados-proyecto-generado

Rama `fix/candados-proyecto-generado`, 5 commits locales desde la base `feb871c`. **Sin push**: el
plan deja push, PR y merge para el arquitecto tras la revisión. La rama todavía no existe en el
remoto y el worktree sigue abierto.

Plan sellado: `.superpowers/minimax/candados-proyecto-generado/plan.md` (v2, 4 tareas).
Veredicto del arquitecto (Codex): **APROBADO** en la ronda 3, zona no sensible, sin pendientes.

## Qué entró

- `tests/Feature/CiDelNucleoTest.php` → `tests/Generador/CiDelNucleoTest.php` (rename puro, 100 %).
  El candado exige workflows que el generador excluye (`core-rs`, `core-wasm`, `gateway-go`,
  `data-py`, `base-images`, `generador`), así que no podía viajar al proyecto generado:
  `generador/Operaciones/Exclusiones.php:100` excluye `tests/Generador` y `:114-126` excluye los
  workflows.
- `tests/Generador/LosCandadosDelNucleoNoViajanTest.php` (nuevo): dos candados que vigilan que
  ningún test que viaje nombre la ruta de un workflow excluido ni defina el accessor
  `workflowDeCi()`. Busca la ruta y el accessor, no el nombre suelto: `'core-rs'` como directorio
  del `.dockerignore` es legítimo y no lo marca.
- `tests/Feature/HookPrePushTest.php`: los dos tests que ejecutan el hook y no se saltaban ahora
  encadenan el mismo `->skip(herramientaQueFaltaParaElHookPrePush() !== null, …)` que sus hermanos
  (los 8 bloques del archivo quedan idénticos). Sin bash —como dentro del contenedor— se saltan
  en vez de fallar.
- `tests/Feature/HookPrePushTest.php`: los dos helpers que corrían `git` con `exec`/`shell_exec` y
  `sprintf` ahora usan `Symfony\Component\Process\Process` con argumentos en arreglo.
- `tests/Feature/InstaladorDeExtensionesPhpTest.php`: restituye el `\b` del límite de palabra en
  el regex de la etapa `vendor`. Venía un byte `0x08` (retroceso) en el commit base `feb871c`, y
  el candado moría en rojo en cada corrida.

## Verificación

Códigos de salida reales en `.superpowers/minimax/candados-proyecto-generado/verificacion.txt`.

| | |
|---|---|
| Tarea 1 (rojo → verde) | `exit=1` → `exit=0` |
| Tarea 2 (host) | `exit=0` |
| Tarea 2 (alpine sin bash) | `exit=0`: 12 saltados, 0 fallos |
| Tarea 3 (`\b` y suite) | `exit=0` |
| Tarea 4 (suite + escáner) | `exit=0` |
| Final: suite `Generador` | 484 verdes, `exit=0` |
| Final: hook + instalador | 13 verdes, `exit=0` |
| Final: suite `Feature` aislada en contenedor | 733 verdes, 24 saltados, 1 risky, `exit=0` |
| Final: PHPStan nivel 8 | `[OK] No errors`, `exit=0` |
| Final: `red-team-fuzzer` / `universal-pattern-detector` | 0 hallazgos, `exit=0` |

## Hallazgos y decisiones

- Los dos `exit` en rojo de la ronda anterior (1 y 2) no eran defectos: eran dos corridas
  aisladas **concurrentes con el mismo nombre de base** (`sistema_def_candados_test`). Una
  borró las tablas de la otra (`Table 'sistema_def_candados_test.users' doesn't exist`) y la otra
  concentró el `HeadlessRebuildOutboxSkipLockedTest`. El nombre del script **es** el nombre de la
  base: dos corridas con el mismo nombre se pisan. Reejecutado el mismo comando, sin nada en
  paralelo y con la base recién dropeada, da `exit=0`.
- `tests/Feature/HeadlessRebuildOutboxSkipLockedTest.php` tiene una aserción de tiempo
  (`toBeLessThan(0.9)`) que ya falló bajo carga. **Preexistente y ajeno a esta rama**: queda
  anotado para que no se confunda con un defecto de este plan.
- El `risky` de la suite `Feature` (un test que no hace aserciones) y los `risky`/`skipped` de la
  suite `Generador` también son preexistentes.
- El candado nuevo no relaja nada: si otro test que viaja nombrara un workflow excluido, el
  propio test lo diría por nombre y archivo.

## Fuera de alcance (según el plan)

- `git` en la imagen, `auth.json` en JSON y el `composer.lock` desincronizado del generador.
- `.githooks/*`, el escáner, su pin y cualquier workflow.
- `cas-graneros`: se actualiza en otro plan, cuando este se integre.
