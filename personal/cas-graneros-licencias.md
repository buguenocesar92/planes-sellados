# /home/cesar/Dev/reports/personal/cas-graneros-licencias.md
# cas-graneros licencias (módulo Licencias de Conducir, lote 1)

Rama `feature/modulo-licencias`, 4 commits locales desde `fcffe79`. **Sin push, sin merge**: el plan
deja la publicación fuera de alcance.

Plan sellado: `.superpowers/minimax/licencias/plan.md` (4 tareas: dominio puro, esquema y modelos,
Flujo 1 y Flujo 2). Evidencia de cada verificación en
`.superpowers/minimax/licencias/verificacion.txt`, con el código de salida real.

## Qué entró

- **Dominio puro** (`app/Dominio/Licencias/`): `ClaseLicencia` (duración 4 años para A1…A5 y 6 para
  B…F), `TipoExamen` (el teórico y el práctico se rinden por clase), `TipoTramite` (el 500
  PRIMERA LICENCIA vale el 50 % de la UTM y exige el examen teórico), `FechaDeControl` (el cumpleaños
  del conductor en el año en que se cumple el plazo) y `ReglaDeLicenciaIncumplida`, que reproduce
  textual los mensajes del CAS.
- **Esquema** (`database/migrations/2026_11_23_100000_create_licencias_tables.php`):
  `licencias_correlativos`, `licencias_conductores`, `licencias_solicitudes` y
  `licencias_solicitud_tramites`. El conductor **no duplica** los datos de la persona: referencia a
  `contribuyentes` y guarda solo carpeta, profesión y escolaridad.
- **Modelos**: `Conductor`, `SolicitudLicencia` y `TramiteSolicitud`, con el código del trámite
  guardado como enum y las clases como enums dentro del JSON.
- **Flujo 1**: `AsignarNumeroDeCarpeta` saca el N° de carpeta del correlativo con bloqueo de fila
  (nunca del mayor de los ya existentes) y devuelve el texto `Número Carpeta: N.` del CAS.
- **Flujo 2**: `RegistrarSolicitud` graba la solicitud con su trámite, validando en el orden del
  CAS: UTM, comprobante de ingreso y clase.

## Estado

Suite completa: **0 failed**, 1 risky, 29 skipped, 1012 passed. Los 26 tests nuevos en verde
(10 de dominio, 6 de esquema, 4 de carpeta, 6 de solicitud). PHPStan nivel 8: `[OK] No errors`.
Pint en verde. `red-team-fuzzer`: 0 alto, 0 medio. `universal-pattern-detector`: 0 alto, 0 medio,
8 bajos (cuatro en código preexistente; dos son los `match` de los enums nuevos —la propia
herramienta concluye que ahí no conviene un patrón— y uno es la firma de 9 parámetros de
`RegistrarSolicitud`, que el plan fija de forma exacta).

## Lo que queda pendiente, y por qué

- **El correlativo de carpetas nace en 0.** Antes de producción hay que cargar el valor real de
  `Registros_Locales.Registro_Comunal` en `licencias_correlativos`: con 0 se repetirían carpetas del
  legado. Está advertido en el docblock de la migración.
- **Tres reglas provisionales**, con su test y marcadas en el docblock, que hay que confirmar contra
  el CAS real: P1 (el redondeo del valor al peso), P2 (el cumpleaños posterior al plazo) y P3 (el
  mensaje propio cuando falta la clase).
- **Flujos 3 y 4** (exámenes con dos oportunidades y emisión de la licencia) y el panel Filament
  quedan para los lotes siguientes, con su lista en el plan.

## Dos salvedades del entorno

- El hook `pre-commit` no puede correr PHPStan desde este worktree: cae a `docker compose exec app`,
  que apunta al checkout principal. Se corrió PHPStan a mano contra este checkout y se commitió con
  `PHPSTAN_HOOK_OMITIR=1`; el resultado está en `verificacion.txt`.
- La suite se corrió con `tools/dev/test-aislado.sh licencias`, que usa su propia base
  (`sistema_def_licencias_test`) y el `vendor/` del checkout principal en solo lectura.

## Commits

`cdc499d` (dominio de clases, trámite 500 y fecha de control) · `4fbf854` (esquema de conductores,
correlativo de carpetas y solicitudes) · `0f1f859` (número de carpeta con correlativo bloqueado) ·
`717bd5d` (solicitud de primera licencia sin Tesorería).
