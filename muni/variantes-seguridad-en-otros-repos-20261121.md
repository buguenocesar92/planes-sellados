# Defectos de seguridad-graneros latentes en otros sistemas municipales (21-nov)

Búsqueda de solo lectura en `~/Dev/muni` (sin seguridad-graneros). Nada corregido todavía.

## Lo más grave (purgas que pueden borrar todo)

1. **credenciales-graneros** — `app/Console/Commands/PurgarFotosPendientes.php:35-36` + `config/seguridad.php:78`: con la variable vacía (0) o `--dias` negativo borra las fotos de todos los pendientes.
2. **control-acceso-graneros** — `app/Console/Commands/PurgarDatosPersonales.php:63,77,79` + `config/privacidad.php:26,36,43,51`: plazos sin validar; vacío = 0, `true` = 1 → borra todos los comandos terminados, todas las marcaciones y todo el crudo.
3. **licencias-graneros** — `app/Console/Commands/PurgarDocumentos.php:31-33`: acepta 0 y negativos → purga documentos de todas las solicitudes terminadas.

## Otros

- **Topes de intentos con `(int) env()`** en nueve repos (control-acceso, credenciales, discapacidad, feria, licencias, paginaweb, rrhh, web, laravel-muni-acceso): falta confirmar qué hace cada limitador con 0.
- **Throttle sin prefijo compartiendo contador**: ferias-api-graneros (`routes/ferias.php:72-91`: confirmación pública e intercambio de identidad comparten cupo con el catálogo) y licencias-graneros (`routes/web.php:224`: acceso mágico 3/min en el mismo cupo que la verificación pública y el progreso OCR). Medio en credenciales, feria y discapacidad.
- **Tests con `gatherMiddleware()` sin expandir grupos**: falso verde en `dispositivos-graneros/tests/Feature/Catalogo/InstalarTest.php:95-96`; los demás dan falso rojo.
- Tokens de servicio: todos usan `hash_equals` (sin hallazgo).

El detalle completo (tablas por repo) está en la conversación del 21-nov. Corrección propuesta: el mismo patrón de seguridad-graneros (`VariableDeEntorno::entero()` que rechaza booleanos, purgas que fallan sin borrar con plazo < 1, limitadores con nombre).
