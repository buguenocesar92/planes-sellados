# Pendientes de la auditoría security-audit para la sesión en la nube

Base: rama `fix/auditoria-security-audit`. La sesión en la nube trabaja en su
propia rama, `fix/auditoria-pendientes-nube`, creada desde esa base, y abre un PR
contra `fix/auditoria-security-audit` (no contra `develop` ni `main`).

En paralelo, en local, siguen abiertas estas tareas del plan
`2026-09-29-correcciones-auditoria-security-audit.md`: **a** (MFA e Ingresar),
**e1** (Reverb y timeouts), **k** (vínculo de dispositivos del vecino),
**o** (GD y FotoProcesada) y **p** (transcriptor).

**Prohibido tocar** los archivos de esas tareas:
- `app/Http/Middleware/TwoFactorAuthentication.php`
- `app/Http/Middleware/CerrarSesionPendienteDeSegundoFactor.php`
- `app/Livewire/VerificarMfa.php`
- `app/Filament/Pages/Auth/Ingresar.php`
- `config/seguridad.php`
- `config/broadcasting.php`
- `config/reverb.php`
- `app/Support/GestorDeEmisionEnVivo.php`
- `app/Events/VehiculoActualizoPosicion.php`
- `app/Http/Controllers/Vecino/**`
- `app/Models/VecinoDispositivo.php`
- migraciones nuevas del vecino
- `app/Services/Terreno/**`
- `app/Http/Controllers/Api/CamaraController.php`
- `app/Http/Controllers/Api/PatrulleroController.php`
- `app/Jobs/ProcesarFotoDeTerreno.php`
- `transcriptor/**`
- `.env*` (no leer ni editar)

## Reglas

- **TDD por ítem:** el test primero, después el cambio mínimo. Un commit por ítem, en español, que explique el porqué y **sin** atribución a IA.
- **Tests sin ejecutar:** si el entorno no puede correr Pest (hace falta MariaDB y los paquetes privados muni-*), igual se escriben. Se deja `php -l` en verde y el PR lo declara con claridad: «tests escritos, no ejecutados aquí». Nunca afirmar que pasan sin haberlos corrido. La verificación se hace en local, en la revisión de rama.
- **Dependencias:** no se agregan. Tampoco se aplican migraciones.

## Ítems

| # | Qué | Archivos |
|---|---|---|
| C1 | `FiltroDeSentry::antesDeLaMiga` limpia también las otras claves de URL que emite sentry-laravel en sus migas (revisar el vendor instalado: `http.url`, `uri`, etc.). Test en `SentrySinDatosDelVecinoTest`. | `app/Support/Errores/FiltroDeSentry.php`, su test |
| C2 | Tests de que `/fotos/{ruta}` rechaza `\` y `%5C` (regex de la ruta). Solo tests. | `tests/Feature/FotoDifuminadaYOriginalTest.php` |
| C3 | Tests de revocación de tokens al cambiar la contraseña desde el perfil de Filament y con `env:provision --reset-password`. Solo tests. | `tests/Feature/Auditoria/HRotarContrasenaRevocaTokensDeTerrenoTest.php` |
| C4 | Test de la invariante «un incidente `SinConfirmar` nunca tiene `turno_id`», de la que depende el orden de bloqueo de `descartar`. Solo test. | `tests/Feature/Consola/AccionesDeSalaTest.php` o un test nuevo |
| C5 | La parte `broadcast` de `AvisoDelCad` (`BroadcastNotificationCreated`) también va a la cola `avisos`. | `app/Notifications/Avisos/AvisoDelCad.php`, `tests/Feature/Auditoria/E2ColaDeAvisosDelCadTest.php` |
| C6 | Clave `correos_al_vecino_por_dia` (5) en `config/despacho.php`, con comentario. | `config/despacho.php` |
| C7 | `docs/DESPLIEGUE.md`: quitar la mención obsoleta a `COMPOSER_GH_TOKEN` y agregar la sección «Pasos post-merge de la auditoría»: `horizon:terminate`, migración `via` del pivote del vecino (manual), rotar `CAMARAS_TOKEN` si GlitchTip lo guardó, limpiar dumps viejos, settings de GitHub. | `docs/DESPLIEGUE.md` |
| C8 | Healthcheck de Reverb: reemplazar `nc -z` por un chequeo HTTP (`/up` de Reverb o equivalente que responda solo si el event loop atiende). | `docker-compose.yml` |
| C9 | `SincronizarPersonaAlMaestro` implementa `ShouldBeEncrypted`: lleva email y nombre del funcionario. | `app/Jobs/SincronizarPersonaAlMaestro.php` + test |
| C10 | `PropagaRectificacionAlMaestro`/`SincronizarPersonaAlMaestro`: `porRectificacion` solo se salta los bloqueos creados por la misma solicitud, no los bloqueos definitivos (oposición o supresión previa). | `app/Privacidad/PropagaRectificacionAlMaestro.php`, el job, test |
| C11 | `panel:codigo-de-rescate` deja `activity()` con el usuario del sistema operativo y el id del usuario destino, nunca el código. | `app/Console/Commands/CodigoDeRescate.php` + test |
| C12 | `ViewIncidente::mount` registra el acceso a teléfono o RUT del denunciante igual que `EditIncidente::mount` (Ley 21.719, trazabilidad). | `app/Filament/Resources/Incidentes/Pages/ViewIncidente.php` + test |
| C13 | `ReporteOperacion`: validar las fechas `desde`/`hasta` y acotar el rango a 400 días, igual que la exportación. | `app/Filament/Pages/ReporteOperacion.php` + test |
| C14 | `AcreditarEdadArcop`: no pisar una `fecha_nacimiento` ya acreditada sin el permiso `resolver_solicitud_arcop`. | `app/Filament/Pages/AcreditarEdadArcop.php` + test |
| C15 | El job `transcriptor` del CI instala `av==18.1.0 numpy` (hoy solo fastapi, starlette, python-multipart, pytest y httpx), porque los tests nuevos del transcriptor (commit 9f92a14) los importan. | `.github/workflows/ci.yml` |
| C16 | `Transcriptor.php` y `TranscribirAudioDeTerreno` tratan un 422 del transcriptor como fallo definitivo: marcan la transcripción como rechazada y no reintentan (hoy `tries=3`). | `app/Services/Transcripcion/Transcriptor.php`, `app/Jobs/TranscribirAudioDeTerreno.php` + test |

Al terminar: PR contra `fix/auditoria-security-audit` con el título
«Pendientes de la auditoría (nube)». El cuerpo lleva la tabla de ítems con su
commit y el estado de los tests (ejecutados o solo escritos).
