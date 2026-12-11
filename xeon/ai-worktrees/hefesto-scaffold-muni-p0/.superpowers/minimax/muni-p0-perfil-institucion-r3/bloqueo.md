# Bloqueo del coordinador — muni-p0-perfil-institucion-r3 (10-dic)

Tarea 5 cumplida: el caso «en producción sin tenant…» falla en GitHub sobre 5a (TenantNoConfigurado, run 48633914713)
y pasa en la PR #267 (run 48633982044). Pero la CI de la PR #267 sale roja con 9 fallos de Pest ajenos a la Tarea 5,
que vienen de integrar el trabajo viejo (#192, Tareas 1-4) con develop. Corregirlos exige archivos y decisiones que el
plan no nombra → se necesita un r4 con diagnóstico. No se corre `revisar` con la CI en rojo.

Fallos (PR #267, `Tests: 9 failed, 1 risky, 8 skipped`):
1. PerfilDeInstitucionTest «el rol administrator (no super_admin) entra a la página y guarda»: 302 en vez de 200
   (frontera de rol / acceso al panel de develop).
2. PerfilDeInstitucionTest «guardar() sin permiso responde 403…»: ValidationException «…es la única cuenta que lo
   tiene y el panel se quedaría sin nadie…» (guardia del último super_admin de develop).
3. PerfilDeInstitucionTest «el administrador guarda el perfil de su isla»: QueryException, `zona_horaria` NOT NULL
   en `perfiles_institucion`.
4-5. PieDelSitioTest «GET / no se cae si la base no responde» y «si la base no responde…»: PDOException
   Connection refused sin atrapar (develop toca la base antes de IdentidadVisible en GET /).
6. PieDelSitioTest «el pie lleva la atribución discreta…»: el texto del pie de develop ya no es el esperado.
7-8. PortadaTest «tiene skip link, landmarks…» y «el pie muestra solo los datos de contacto…»: mismo cambio del pie.
9. SinNombresDeOtraEntidadTest «cada excepción apunta a una línea que existe…»: la excepción de develop apunta a
   `docs/superpowers/specs/2026-11-26-cierres-aceleracion-design.md:25`, la línea que 582a58ae cambia.
Además, el rojo sobre 5a mostró `composer audit` rojo (guzzle, laravel/framework <13.46.0): develop ya lo corrigió
(la PR #267 pasa «Pint + PHPStan + audit»).
