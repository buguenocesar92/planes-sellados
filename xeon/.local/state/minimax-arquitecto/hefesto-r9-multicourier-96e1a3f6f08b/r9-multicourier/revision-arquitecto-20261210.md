# Revisión del arquitecto (Opus, carril c02) — 2026-12-10

`revisar r9-multicourier` no es usable: su base sellada (8ed17790) quedó antes de varios merges de develop y el diff
base..HEAD mide 1062 archivos / 115k líneas. Se revisó a mano, con Opus, el delta pendiente tras revision-3 (CAMBIOS):
318ac2ae, 0e08d320, f1193d8d, 82614c42, 40865d18.

1. PurgeShippingPersonalData: si `delete()` devuelve false o lanza, anula los campos personales pero conserva
   `label_path` y no marca `pii_purged_at`; el comando sale FAILURE y reintenta en el próximo ciclo. Con test. OK.
2. DownloadShipmentLabel: `stream => true`, sin redirecciones, guarda de host (LabelUrlGuard), Content-Length mayor
   al máximo → no se lee; lectura por bloques con corte por tamaño y por plazo total de 15 s. Tests con promesa. OK.
3. routes/api.php: `mfa` se conserva por el candado ApiExigeSegundoFactorTest; inerte sin sesión, documentado en la
   ruta y cubierto por test (82614c42). Aceptado.

CI de la PR #183 sobre bc163d11: todos los checks en pass/skipping (Pint+Pest, PHPStan, Playwright, proyectos
generados mariadb/postgres, gitleaks, Trivy).

Zona sensible (datos personales, rutas de api, token de webhook): queda la PR abierta, SIN merge, pendiente de
confirmación de otra casa.

VEREDICTO: APROBADO (provisional hasta confirmación de otra casa)
