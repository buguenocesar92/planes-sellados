## Revisión de salida-consentida-r2 (ronda 1)

Lo construido cumple el plan sellado. No encontré ningún ítem que corregir. Como el carril toca datos personales y SSRF, esta aprobación es provisional: la PR queda abierta sin merge hasta que otra casa la confirme.

**Contra el contrato**
- **Tests:** los 9 archivos de test y los 4 dobles de `tests/Soporte/` son idénticos al plan. MiniMax copió dos veces la valla ```` ```php ```` del markdown dentro de los tests y eso rompió los primeros rojos de las Tareas 2, 4 y 6. Lo corrigió y los rojos válidos quedaron registrados después. Las versiones commiteadas están limpias.
- **`SalidaATerceros`:**
  - **Orden:** sigue el exacto del plan: actor → `transactionLevel` → 0b de MariaDB → fase 1 en transacción → envío fuera de la transacción → fase 3 con `update` condicionado a `estado='intentada'` e `intentos`.
  - **Asientos:** en todos los caminos el asiento va después del `update`.
  - **Excepciones:** el `catch (Throwable)` no lee el mensaje.
  - **Motivos de rechazo:** se evalúan en el orden 1 a 5 y la consulta de consentimiento solo ocurre si los cuatro primeros pasaron.
  - **Huella:** se compara con `rtrim`, que cubre el `char` de Postgres.
- **`DireccionPublica`:** copia literal de `REDES` y `enRed`.
- **`Destino`, `CatalogoDeDestinatarios` y `SolicitudDeSalida`:** validan en el orden y con los mensajes del contrato, sin repetir valores.
- **`EvaluadorDeConsentimiento`:** sigue los pasos 1 a 6 del contrato. Los dos rojos de mutación de la Tarea 1 (quitar `usort` y quitar el filtro por titular) aparecen en rojo y después vuelven a verde.
- **Mutación de la Tarea 6** (objeto sin validar): da rojo con 5 tests fallidos, se revierte y el verde se repite.

**Seguridad**
- **SSRF:** la solicitud solo trae un código y la puerta no hace `new Destino`.
- **Consultas:** todas con parámetros enlazados (query builder).
- **Datos personales:** el `actor` y el `objeto` se validan antes de asentar. No hay logger, `getMessage(` ni huella de la carga.
- **Secretos:** no hay credenciales en el código.
- **Hosts de prueba:** solo se usan los reservados (`.example`, `192.0.2.x`, `2001:db8`).

**Alcance:** el diff solo toca rutas permitidas. En `tests/Pest.php` hay una única línea nueva. No se modificaron `src/Bitacora`, `config/`, `database/roles`, `phpstan.neon`, `pint.json` ni `phpunit.xml`, y no hay `@phpstan-ignore` (lo comprueba un paso de la verificación final). Los seis commits llevan el mensaje literal del plan y `Signed-off-by`, sin atribución a IA.

**Evidencia en `verificacion.txt`**
- **Tests:** la línea base da 370 passed y 10 skipped. La suite final da 557 passed y 10 skipped. PHPStan, pint y la guardia de publicación dan 0.
- **DCO:** `comprobar-dco` sale 0.
- **Sala limpia:** `similitud.sh` da `0 bloques compartidos` con salida 0.
- **Escáneres:** red-team-fuzzer da 0 ALTO. `universal-pattern-detector` solo deja 4 avisos BAJO de estilo, como el constructor de 6 parámetros, que el plan descarta.
- **Árbol y configuración:** el árbol queda limpio y la configuración sin cambios.
- **CI:** `ci-github.sh` corrió sobre `2bd84d4`, el HEAD: 5 de 5 en verde, incluidas las matrices de MariaDB y Postgres y el DCO. Esa es la única evidencia del paso 0b, como prevé el plan.

VEREDICTO: APROBADO
