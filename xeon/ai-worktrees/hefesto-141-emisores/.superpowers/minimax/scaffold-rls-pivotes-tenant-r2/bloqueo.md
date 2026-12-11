# Bloqueo de publicación (coordinador Opus, 10-dic)

revision-1.md = APROBADO (opus), pero:

1. Push rechazado por el hook pre-push (gitleaks, generic-api-key):
   `tests/Generador/Importador/Emisores/CredencialesModeloTest.php:154` (valor sintético 'clave-sintetica-123',
   commit d34ec432 de credenciales-r2). No se rodea el hook: hace falta un plan (r3) que cambie el valor de prueba
   o agregue la ruta/regla al allowlist de .gitleaks.toml.
2. Dos huecos de seguridad verificados por el coordinador en 27111a7e que la revisión no vio
   (detalle en hallazgo-constructor.md): `soloDelTenantActual()` sin agrupar los where (OR → filas de otro tenant)
   y `upsert()` con `$update` en lista fuera de `$uniqueBy`. Van en el mismo r3.
3. origin/develop avanzó (80a4e080, Laravel 13.46): el r3 debe partir de la rama actualizada.
Sin push, sin PR.
