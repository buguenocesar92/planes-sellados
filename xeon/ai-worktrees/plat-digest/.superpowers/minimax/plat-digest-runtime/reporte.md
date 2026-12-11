# Reporte plat-digest-runtime

## Tarea 1
- Rojo: `verificar.sh ... 1 --rojo` -> exit 1 (digest viejo en los cinco Dockerfiles).
- Cambio: digest `91d4b747…` -> `9444ab58…` en las cinco líneas FROM (el tag no cambia); en `.github/dependabot.yml`
  (entrada docker) sumadas `/registro-accesos-graneros`, `/mensajeria-graneros`, `/escaneo-archivos-graneros`, `/firma-graneros`.
- Verde: `verificar.sh ... 1 '<comando del plan>'` -> exit 0.
- Commit: b646712 "Un solo digest de muni-php-runtime en los cinco sistemas PHP y Dependabot sobre los cinco".

## Verificación final
- `verificar.sh plat-digest-runtime final 'red-team-fuzzer .'` -> exit 0 (0 ALTO, 0 MEDIO).
- Push, PR y CI: del arquitecto (no ejecutados).

## Datos
No contrasté que el digest 9444ab58… exista/sea legítimo en el registro (sin Docker ni acceso a ghcr); lo tomé del plan/#133.
El hook de security-guidance lo marcó como MEDIUM (re-pin del mismo tag a otro digest): conviene que el arquitecto
confirme el origen del digest (pipeline de muni-php-runtime) antes del merge.

## Desvíos / pendientes para el arquitecto
- **`personas-graneros/tests/Unit/ImagenAutocontenidaTest.php:27`** fija `$baseMunicipal` con el digest VIEJO `91d4b747…`.
  Está fuera de las rutas permitidas, no lo toqué; probablemente falle en CI tras este cambio. Requiere actualizarlo
  (replan o tarea aparte).
- `VersionDeFrankenphpTest` no se corrió localmente (sin vendor, según el plan).
