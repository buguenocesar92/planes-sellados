No pido cambios. Revisé lo que agrega el PR #262 sobre `develop` (`git diff f61ce626`) contra el plan r4 y contra la especificación del r3 que trae su Anexo.

**Lo que pedía el r4:**
- **Sin cambios de código:** el árbol está limpio y el HEAD es `9b3650c5`. El primer comando de la Tarea 1 y el paso 7 de la Tarea final lo comprueban, y este último confirma además que coincide con `origin/fix/esqueleto-construible` después del `fetch`.
- **Comandos:** todos los del plan están en `verificacion.txt`, copiados literalmente y en orden, y todos salieron con 0. El comando 6 de la Tarea 2 corrió dos veces seguidas, con 14 tests pasados en ambas.
- **Paso que motivó el r4:** el detector de patrones ahora corre una vez por archivo, sobre los tres archivos. Cada corrida analizó 1 archivo, con 0 hallazgos altos, 0 medios y 0 bajos.
- **Ningún rojo nuevo:** no se corrió ninguna verificación en rojo, como pedía el plan.
- **Reporte:** `reporte.md` existe y tiene la línea del r4. No hay `bloqueo.md`.

**Contra la especificación del r3, que leí en el código y no en la evidencia:**
- **`tests/Generador/Nucleo/ayudas.php:147-170`:** `versionDelPaquetePrivadoEnElLock` coincide literalmente con lo especificado. La expresión regular termina en `\z` y rechaza una versión disfrazada de opción.
- **`ayudas.php:192-222`:** la sonda usa `create-project` hacia un repositorio fijo de Hefesto-spa, nunca uno sacado del lock. Pone `--` antes de los argumentos de posición, usa una caché propia y borra sus temporales en el `finally`. Si se agota el plazo, el resultado es «omitido».
- **`ayudas.php:251`:** la salida de una instalación fallida se entrega sin credenciales. Eso cierra la observación de `ElProyectoGeneradoArrancaTest.php:94`.
- **`ayudas.php:130`:** se corrigió el error de PHPStan sin `@phpstan-ignore`.
- **`ayudas.php:302-322`:** el candado del lock informa qué versión de Composer lo juzgó, y el docblock trae el párrafo literal del plan.
- **Tests (`ElProyectoGeneradoArrancaTest.php`, casos nuevos y sondas renombradas a `create-project`):** coinciden literalmente con el plan. El test espía comprueba los argumentos, que no aparezca `evil.example` y que no queden temporales, así que prueba el comportamiento real.
- **Composer:** el lock difiere de `develop` solo en `content-hash` y `platform`, y el manifiesto solo agrega `ext-pdo_mysql`.

**Seguridad:**
- Ningún secreto en el código ni en la evidencia: `COMPOSER_AUTH` aparece solo como «presente».
- El host al que se conecta Composer está fijo, así que no hay SSRF, y la expresión regular de versión impide inyectar opciones.
- `red-team-fuzzer` dio 0 hallazgos altos y 0 medios.

**Integración continua:** `ci-github.sh` sobre `9b3650c` dio 14 checks y ninguno fallido: 12 verdes y los 2 de firma y procedencia del release omitidos. Entre los verdes están `Pint + PHPStan + audit` y `CI listo`.

Observaciones que no bloquean:
- Los 6 hallazgos de prioridad baja del detector sobre `.` vienen de archivos del slug original. El plan ya decidió que no merecen un patrón de diseño.
- `reporte.md:47` repite el conteo «5 passed» del r3. Es texto heredado y no evidencia del r4.

VEREDICTO: APROBADO
