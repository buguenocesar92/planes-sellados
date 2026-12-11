**Revisión ronda 1: `arcop-como-se-busca` (laravel-muni-shared)**

Sin ítems de cambios: el diff coincide literalmente con el plan sellado y las verificaciones exigidas están todas en `verificacion.txt` con la salida esperada.

**Diff contra el plan**
- **Tarea 1:** `DescribeComoSeBusca.php` y `DescribeComoSeBuscaTest.php` son idénticos a los bloques 1.3 y 1.1 del plan. En `BuscaTitulares.php` solo se agregó el párrafo del docblock; las firmas no cambian.
- **Tarea 2:** `CHANGELOG.md` (bajo `## [Sin publicar]`, encabezado conservado) y `docs/privacidad/modulo.md` (en la posición indicada) llevan el texto exacto de 2.1 y 2.2.
- **Alcance:** el diff toca exactamente los 5 archivos previstos. No hay baseline nuevo ni cambios en `phpstan.neon`, `composer.json` o firmas existentes.
- **Commits:** son dos, con los mensajes del plan, en español y sin atribución a IA. No hay push, tag ni merge.

**Tests**
- Los tres tests prueban comportamiento real: un buscador sin el método sigue siendo `BuscaTitulares` válido, el contrato base sigue con solo `buscar` y `encontrar`, y la interfaz nueva no extiende nada y declara `comoSeBusca(): string`.
- El rojo de la Tarea 1 es por el motivo correcto: los dos mensajes exactos de interfaz inexistente y `2 failed, 1 passed`.
- Los dos rojos de la Tarea 2 salen con 1 antes de editar y sus verdes con 0.

**Verificación final** (contrastada con el diff)
- Pest en SQLite: 720 pasados, 7 omitidos.
- PHPStan del repo y nivel 8 acotado: sin errores.
- Pint: pasa.
- `red-team-fuzzer` y `universal-pattern-detector --with-semgrep`: 0 hallazgos.
- Comprobaciones de baseline, lista de archivos y estado inicial contra final: salida 0.

**Seguridad**
No hay superficie nueva: es una interfaz sin lógica, sin entrada de usuario, consultas, red ni secretos. El docblock exige texto plano sin datos personales; el escapado al mostrarlo corresponde al plan hermano de muni-ui.

**Observaciones (no bloquean)**
1. `verificacion.txt:1733-1743`: la primera corrida de `composer test:mariadb` salió con 1 por el timeout de 300 s de Composer, no por un test fallido (se cortó a mitad de `RectificacionTest`, sin ningún fallo). Se repitió con `COMPOSER_PROCESS_TIMEOUT=0` y pasó: 725 pasados, 2 omitidos, triggers verificados.
2. `verificacion.txt:2700-3618`: la tercera corrida, con el comando literal del plan, también pasó (mismos conteos) pero duró 339,80 s, por encima de ese timeout. Lo más probable es que la variable estuviera exportada en el shell; no puedo confirmarlo desde el archivo. Para planes futuros conviene poner `COMPOSER_PROCESS_TIMEOUT=0` en el comando de verificación.
3. Antes del tag `v1.27.0`, César debe cerrar la sección `## [Sin publicar]` del CHANGELOG como `## [1.27.0] - fecha` (regla del `CLAUDE.md`; fuera de alcance de este plan).

VEREDICTO: APROBADO
