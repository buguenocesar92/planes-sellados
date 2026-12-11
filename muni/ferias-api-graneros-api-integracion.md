# ferias-api-graneros — api-integracion (APROBADO, Claude opus, 6-nov-2026)

Rama `feature/claude-api-integracion-20261106`: integra `origin/develop` (228 commits: panel de inscritos, correo
institucional, limitadores con nombre, logs diarios, symfony) con Sanctum (intercambio Firebase→Sanctum con MFA,
identidad vinculada, revocación) y catálogo público `GET /api/v1/ferias`.
- Reglas: producción manda; excepción: recuperación de contraseña conserva endurecimiento anti-enumeración.
- Corrección de Claude (confirmar): defaults de producción restaurados; arranque falla cerrado si faltan
  FIREBASE_PROJECT_ID, FIREBASE_PROJECT_NUMBER o FERIAS_CORS_ORIGENES.
- Evidencia: 1997 tests verdes/51 omitidos, PHPStan 8 OK, Pint OK, red-team-fuzzer y upd 0 altos.
- Antes de desplegar: verificar esas 3 variables en el .env de producción; APLICAR_MIGRACIONES=true (tablas Sanctum);
  FERIAS_LEGACY_FIREBASE_AUTH=true temporal hasta Blaze/MFA.
