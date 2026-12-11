# seguridad-graneros: denuncia-rápida + emergencia (24-nov-2026)

- PR #329 → develop (sin merge). Rama feature/claude-denuncia-rapida-ubicacion-20261123, cabeza 48120d5c.
- Rondas: denuncia-emergencia-cierre (revisión 1 CAMBIOS con 7 ítems → constructor opus → revisión 2 APROBADO, Claude) y
  denuncia-emergencia-ajustes (cámaras fuera del redondeo, código fuera de la sesión/Sentry → APROBADO, Claude).
  Gemini vetado por repo municipal; Copilot en enfriamiento: revisó y aprobó Claude (definitivo).
- Verificación: Pest filtrado 389 tests 0 fallos; Vitest 231/231; tsc y e2e typecheck; PHPStan 8 sin errores; pint; escáneres 0 alto/medio.
- Migración aditiva 2026_11_24_100000_crear_codigos_de_consulta → release con APLICAR_MIGRACIONES=true y volver a false.
- Pendiente: config/privacidad.php (Jurídica), manuales con el mensaje viejo, CI del Xeon del PR.
- 24-nov 16:17: IDOR del código en emergencia deduplicada corregido (ronda emergencia-codigo-solo-emisor, 242ac30b, APROBADO Claude), empujado a la rama del #329 y comentado en el PR.
