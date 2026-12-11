## Revisión ronda 3 — u3-primer-uso

Los cuatro ítems de la revisión 2 quedaron corregidos en el código, pero la verificación final 1 del plan ya no se cumple: hay un ítem de CAMBIOS.

**Ítems de la revisión 2**

| # | Ítem | Estado |
|---|---|---|
| 1 | Tipos de entrada | Corregido en `GuardarDatosDelNegocio.php:39-44`: `trim` solo a cadenas; hay regresiones con arreglo, entero, booleano y decimal. |
| 2 | Registro único | Corregido en `GuardarDatosDelNegocio.php:143-159`: id determinista, `lockForUpdate` y reintento ante `UniqueConstraintViolationException`. La carrera real entre procesos no se probó; se simula con una lectura obsoleta, y el reporte lo declara. |
| 3 | `Storage::put()` fallido | Corregido en `GuardarDatosDelNegocio.php:129-131`: aborta antes de persistir; el test comprueba que el logo y el nombre anteriores se conservan. |
| 4 | `PERMISO` en la policy | Corregido en `DatosDelNegocioPolicy.php:14`; `PoliciesCubrenTodoTest.php:38-45` resuelve `can(self::CONSTANTE)` por reflexión sin quitar la búsqueda de literales. |

La tercera pasada de `verificacion.txt` (desde la línea 9480) coincide con el reporte: suite completa 1528 pasan y 0 fallan, Postgres 89 pasan, PHPStan `[OK] No errors`, Pint `passed`, fuzzer 0 ALTO, detector salida 0.

**Cambios pedidos**

1. `tests/Feature/Negocio/GuardarDatosDelNegocioRevisionTest.php:1` — el archivo nuevo rompe la verificación final 1 del plan, que exige `diff -r .superpowers/minimax/u3-primer-uso/aceptacion tests/Feature/Negocio` sin salida.
   - **Qué está mal:** el único registro de ese comando está en `verificacion.txt:2637-2638` y es anterior a este archivo. La pasada posterior a la corrección no lo repite. Con el archivo dentro de `tests/Feature/Negocio`, `diff -r` imprime `Only in tests/Feature/Negocio: GuardarDatosDelNegocioRevisionTest.php` y sale con 1. La línea «`diff -r` sin salida» de `reporte.md` quedó desactualizada.
   - **Corrección esperada:**
     - Mover el archivo con `git mv` a `tests/Feature/GuardarDatosDelNegocioRevisionTest.php`, sin cambiar su contenido.
     - Registrar en serie con `verificar.sh u3-primer-uso final` el `diff -r` literal del plan (salida vacía, exit 0) y la suite completa en MariaDB.
     - Registrar también el comando de Postgres del plan, más una corrida `MOTOR=pgsql` del archivo movido, porque ya no entra en `tests/Feature/Negocio`.
     - Registrar `./vendor/bin/pint --test app database resources tests/Feature/Negocio` y Pint sobre el archivo movido.
     - Actualizar `reporte.md` con los conteos nuevos.

**Observación no bloqueante**

- `GuardarDatosDelNegocio.php:155-159`: en MariaDB, dos primeras escrituras simultáneas probablemente terminan en deadlock y no en violación de llave única (no lo ejecuté). La perdedora recibiría un error en vez de reintentar, pero nunca quedan dos filas. `DB::transaction($callback, 3)` lo cubriría fuera de una transacción externa.

No encontré cambios fuera de alcance, secretos en código ni vectores nuevos de inyección, IDOR o SSRF en lo corregido.

VEREDICTO: CAMBIOS
