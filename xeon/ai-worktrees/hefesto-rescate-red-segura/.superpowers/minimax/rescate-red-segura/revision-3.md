Los cuatro ítems de la revisión 2 están corregidos y no queda ninguno repetido. Lo comprobé contra `diff-incremental.patch`, los tests, `reporte.md`, `anexo-arquitecto.md` y `verificacion.txt`.

1. **Tope de cuerpo** (`packages/hefesto-red-segura/src/ClienteHttpSeguro.php:84-92`): el cliente ahora calcula el tope que corresponde al tipo de recurso según sus propios límites y usa el menor entre ese y el tope de la petición. Así, `conTopeDeCuerpo` ya no puede subirlo.
   - Hay un test nuevo (`tests/ClienteHttpSeguroTest.php:324-330`): con un límite de 1000 bytes y una petición de 5000, el tope que llega al transporte es 1000.
   - El test estuvo en rojo antes del cambio: falló con 5000 en vez de 1000 (`verificacion.txt:5245-5290`). Después pasó (`verificacion.txt:5338`).
2. **Borrado del secreto** (`packages/hefesto-red-segura/src/Secreto.php:46-48`): `borrar()` saca primero la entrada del mapa y después llama a `sodium_memzero` sobre la copia. Como en ese momento la copia es la única referencia a la cadena, el valor sí queda en cero.
3. **Precondición de la Tarea 1**: el cambio de comando quedó anotado en `reporte.md:26-31`, con el comando usado, el motivo y su salida (`exit=0`). La confirmación está en `anexo-arquitecto.md:53-58`. No puedo comprobar quién escribió esa entrada, pero su forma coincide con las decisiones anteriores del mismo archivo.
4. **README** (`packages/hefesto-red-segura/README.md:79`): ahora dice lo que pide la spec §9.1.9. El paquete es la primera capa y nftables de la isla `rescate` es la segunda.

Verificación posterior a las correcciones, en serie (`verificacion.txt:5291-6355`):
- **Tests:** la tarea 3 y la verificación final pasan con 267 tests en verde y 0 fallidos. Siguen los 2 avisos de `fsockopen` que ya había. La tarea 1 pasa con 119 tests.
- **Análisis estático y formato:** PHPStan y Pint pasan.
- **Escáneres:** gitleaks no encuentra secretos y red-team-fuzzer no reporta hallazgos altos ni medios. universal-pattern-detector solo reporta 33 hallazgos bajos, que son sugerencias de diseño.

Todas esas corridas salen con 0. El cambio no toca nada fuera de alcance y no deja secretos en el código.

Falta `/security-review`, que corresponde por ser zona sensible y va después de esta aprobación.

VEREDICTO: APROBADO
