# Plan — correcciones de la auditoría security-audit

Spec: `docs/superpowers/specs/2026-09-29-correcciones-auditoria-security-audit-design.md`.
Rama: `fix/auditoria-security-audit` (checkout principal `/home/cesar/Dev/seguridad-graneros`).
Detalle de cada pista (traza, evidencia, test propuesto):
`/home/cesar/Dev/auditorias/seguridad-graneros/run-1/NEEDS-VALIDATION.md`. Es solo lectura y está fuera del repo.

## Reglas comunes a toda tarea

1. **TDD:** primero el test que reproduce la pista, en rojo. Después el cambio mínimo. Después el test en verde. Luego se corren los tests vecinos del archivo tocado.
2. **Pest con BD propia** (nunca `sistema_test`), como un solo comando simple:
   `docker exec -w /app -e APP_ENV=testing -e DB_DATABASE=sistema_<ID>_test -e PRIVACIDAD_SISTEMA=seguridad seguridad-graneros-app-frankenphp php -d memory_limit=1G vendor/bin/pest -c storage/app/phpunit/<ID>.xml <archivos de test>`
3. **Pint y PHPStan** sobre los archivos tocados:
   `docker exec -w /app seguridad-graneros-app-frankenphp vendor/bin/pint <archivos>` y
   `docker exec -w /app seguridad-graneros-app-frankenphp php -d memory_limit=1G vendor/bin/phpstan analyse --no-progress <archivos>`.
4. **Solo los archivos propios de la tarea**, más tests nuevos con prefijo propio. Un archivo ajeno que sea imprescindible se reporta en vez de tocarse.
5. **Commit** con `git commit --only -- <rutas>`, mensaje en español con el porqué y sin atribución a IA. Después, `git show HEAD --stat` para confirmar que solo entraron esas rutas.
6. **Nada de** push, `migrate` sobre la BD `sistema` real, subagentes propios, archivos `.env` (tampoco el de ejemplo), ni `git stash`, `reset` o `checkout` de archivos ajenos.

## Tareas (lanzadas en paralelo, archivos disjuntos)

| ID | Pistas | Archivos propios |
|---|---|---|
| a | 1, 16, 9 (Ingresar) | `app/Http/Middleware/TwoFactorAuthentication.php`, `app/Livewire/VerificarMfa.php`, `app/Filament/Pages/Auth/Ingresar.php`, `app/Http/Middleware/CerrarSesionPendienteDeSegundoFactor.php`, `config/seguridad.php`, `tools/demo/sesiones-web.mjs` (si escribe la marca), tests nuevos `tests/Feature/Auditoria/A*` |
| b | 2 | `app/Http/Controllers/FotoPrivadaController.php`, `tests/Feature/FotoDifuminadaYOriginalTest.php` |
| c | 3 | `app/Http/Controllers/Consola/AccionesDeSalaController.php`, `tests/Feature/Consola/AccionesDeSalaTest.php` |
| d | 4, 5, 6 | `.github/workflows/imagen.yml`, `docs/DESPLIEGUE.md` (sección del deploy y del respaldo), `tests/Unit/WorkflowDeDespliegueTest.php` |
| e1 | 7, 21 | `config/broadcasting.php`, `config/reverb.php` (nuevo), `app/Support/GestorDeEmisionEnVivo.php`, `app/Events/VehiculoActualizoPosicion.php`, tests `tests/Feature/Auditoria/E1*` |
| e2 | 20, 22 | `config/horizon.php`, `app/Listeners/AvisarDelIncidente.php`, `app/Listeners/AvisarAlVecino.php`, `app/Notifications/Avisos/AvisoDelCad.php`, `tests/Feature/AvisoAlVecinoPorCorreoTest.php`, tests `tests/Feature/Auditoria/E2*` |
| g | 9 (API, web), 10 (`/consultar`) | `app/Http/Controllers/Api/TokenTerrenoController.php`, `routes/web.php` (solo las reglas de email y folio), `app/Http/Controllers/ConsultaDeFolioController.php`, `app/Http/Requests/AgregarDatoDelVecinoRequest.php`, tests `tests/Feature/Auditoria/G*` |
| h | 11 | `app/Models/User.php`, tests `tests/Feature/Auditoria/H*` |
| i | 8, 12 | `app/Support/Errores/FiltroDeSentry.php`, `tests/Feature/SentrySinDatosDelVecinoTest.php` |
| j | 17, 18, respaldo antes que las purgas | `app/Console/Commands/AnonimizarDenunciantes.php`, `app/Console/Commands/PurgarRastroVehiculos.php`, `app/Filament/Widgets/CronologiaDeAudio.php`, `app/Http/Controllers/Api/PatrulleroController.php` (solo `dictadosListos`), `routes/console.php`, `tests/Feature/AnonimizarDenunciantesTest.php`, `tests/Feature/PurgaDeAudioTest.php` |
| k | 15, 10 (`/vecino/vincular`) | `app/Http/Controllers/Vecino/AvisosController.php`, `app/Models/VecinoDispositivo.php`, controladores de enlace y denuncia de la PWA que vinculan dispositivos, una migración nueva, `tests/Feature/Vecino/DejarDeCompartirAvisoTest.php`, tests `tests/Feature/Auditoria/K*` |
| l | 14 | `app/Filament/Resources/Procedimientos/**`, `app/Policies/ProcedimientoPolicy.php`, `tests/Feature/ProcedimientoResourceTest.php` |
| n | 13, 19 | `app/Providers/AppServiceProvider.php`, tests `tests/Feature/Auditoria/N*` |
| o | 23, 25 | `app/Services/Terreno/FotoDeTerreno.php`, `app/Http/Controllers/Api/CamaraController.php`, `app/Jobs/ProcesarFotoDeTerreno.php`, `app/Http/Controllers/Api/PatrulleroController.php` (solo `resolver`), `tests/Feature/ProcesarFotoDeTerrenoTest.php`, tests `tests/Feature/Auditoria/O*` |
| p | 24 | `transcriptor/app/**`, `transcriptor/tests/**` |

Choques controlados:
- `PatrulleroController.php` lo comparten `j` (`dictadosListos`) y `o` (`resolver`). Cada uno toca solo su método y commitea con `--only`. Si al commitear ven cambios ajenos en ese archivo, esperan y reintentan; no revierten nada.

## Revisión

- Una revisión por tarea (`revisor-spec`) contra este plan y el spec, con contraprueba: se revierte el fix y el test tiene que ponerse rojo.
- Al final, `revisor-rama` en el modelo más capaz, con la suite completa en `sistema_rev_test`, PHPStan, Pint y `node --test`.
