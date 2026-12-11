La ronda 3 corrige el único ítem pendiente de la revisión anterior. No quedan ítems abiertos.

- **Ítem 1 (correo hecho solo de NUL):** corregido en `HuellaDeCuenta.php:48`. La clase de caracteres ahora incluye `\0`, así que `"\0"` y `"\0\u{00A0}"` dejan de ser utilizables. Esos dos casos entraron como `nul` y `nul-nbsp` en los datasets de `HuellaDeCuentaTest.php` y `RegistroDeAccesosTest.php`.
- **Verificación:** `verificacion.txt` muestra el rojo antes del arreglo, con 4 tests fallidos para `nul` y `nul-nbsp`, y el verde después, con 40 pasados y `EXIT=0`. También figuran Pint y PHPStan limpios, y el `docker rm -f` de los contenedores. Coincide con el diff.
- **Sin cambios fuera de alcance:** la fórmula del HMAC y `normalizar()` quedan igual. Las huellas ya guardadas siguen coincidiendo.
- **Suite completa:** la corrida anterior con MariaDB y Redis desechables (1081 pasados, 11 omitidos, `EXIT=0`) sigue siendo la referencia. Esta ronda solo añadió dos casos a los datasets y una clase de caracteres.

VEREDICTO: APROBADO
