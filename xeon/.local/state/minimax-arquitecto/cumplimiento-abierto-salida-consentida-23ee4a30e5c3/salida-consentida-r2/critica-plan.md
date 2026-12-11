La crítica deja 7 objeciones concretas al plan `salida-consentida-r2`. Ninguna toca el diseño de fondo. Lo contrasté con `41dfbb4` y la mayoría de lo que cita existe y vale: `AsientoNuevo.php:16,18-22,125-141`, `BitacoraEnBase.php:20,47-69`, `tests/Pest.php:8-9`, `ci.yml:66-69,79-128`, `FronteraTest.php:63-91`, `DocumentosTest.php:113-115`, `ReglaTldInterno.php:9-10`, `ReglaRutValido.php:30-34`, `phpstan.neon:5-10`, `tests/Soporte/RelojFijo.php`, `Inquilino::de`, `Eslabon::GENESIS/hash`, `Asiento::canonico`, y los argumentos de `similitud.sh` y `ci-github.sh`.

1. **El comando del orquestador para la CI falla por la ruta.** Está en el paso 3 (`plan.md:441`) y en la verificación final (`plan.md:2009`): `verificar.sh … final 'bash $S/ci-github.sh --repo …'`. `verificar.sh:175` lo ejecuta con `bash -c "$comando"` en un proceso hijo. Como `S` va entre comillas simples y no se exporta, el hijo lo recibe vacío, intenta abrir `/ci-github.sh` y sale con 127. Eso queda registrado como una CI en rojo falsa.
   **Corrección:** usar la ruta absoluta en los dos sitios: `'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/cumplimiento-abierto'`. La alternativa es exigir `export S=…` antes, con una línea explícita.

2. **Si el desarrollador olvida el destinatario o los campos en la huella, ningún test lo nota.** §Tabla (`plan.md:348-350`) mete `destinatario` y `campos` en la huella. Pero el test «rechaza reutilizar una clave con otra solicitud» (`plan.md:1726-1744`) solo cambia `titular`, `finalidad` y `categorias`. La variante `categorias` cambia a la vez categorías y campos. Una implementación que omita `destinatario` o `campos` pasa todos los tests, y la misma clave con otro receptor devuelve «enviada, repetida».
   **Corrección:** agregar dos variantes al `match` y al `->with([...])`:
   - `'destinatario' => EscenarioDeSalida::solicitud(destinatario: 'otro')`
   - `'campos' => EscenarioDeSalida::solicitud(datos: ['rut' => EscenarioDeSalida::RUT])` (mismas categorías `['correo','rut']`, distintos campos)

   Ambas deben lanzar `ClaveDeSalidaReutilizada` sin asiento ni envío.

3. **`CatalogoDeDestinatarios` puede lanzar `TypeError`, lo mismo que el plan dice evitar.** El plan promete que una configuración con tipos erróneos «nunca lance `TypeError`» (`plan.md:261-265`). Pero solo pide `is_string` para `url` y las categorías. Una clave entera (`[0 => [...]]`, típica de una configuración escrita como lista) llega a `Codigo::valido(string)` con `strict_types` y lanza `TypeError`.
   **Corrección:**
   - Exigir `is_string($codigo) && Codigo::valido($codigo)` para cada clave.
   - Agregar al dataset de «rechaza configuraciones mal formadas»: `'clave numérica' => [[0 => ['url' => 'https://receptor.example/entrada', 'categorias' => ['correo']]]]`.
   - Agregar también: `'configuración vacía' => [[]]`, si una configuración vacía debe rechazarse. Si no, declarar explícitamente que el catálogo vacío es válido.

4. **Falta documentar el efecto de 0b sobre la conexión del anfitrión.** El paso 0b (`plan.md:364-381`) cambia `innodb_snapshot_isolation` para **toda la sesión** de la conexión que comparte el anfitrión. Con Octane la conexión vive entre peticiones, así que el código del anfitrión también queda sin ese aislamiento. Además, la marca `aislamientoAjustado` por instancia sobrevive a una reconexión, y la sesión nueva vuelve a `ON`. `BitacoraEnBase.php:20,47-69` tiene el mismo patrón, pero `docs/salidas.md` no lo menciona.
   **Corrección:** agregar a los «Límites conocidos» de la Tarea 6 (`plan.md:1799-1810`): «en MariaDB la puerta apaga `innodb_snapshot_isolation` en la sesión de la conexión compartida (afecta al resto del proceso) y no lo reaplica tras una reconexión». Agregar también `innodb_snapshot_isolation` a la lista de palabras exigidas por el test `documenta la puerta…` (`plan.md:1921`).

5. **El orden «actualizar la fila y después asentar» no tiene test.** El orden está fijado en 1e y 1f (`plan.md:400-407`). Pero `BitacoraEnMemoria` no es transaccional, y los tests solo comprueban que un asiento fallido deja `filas() === []`. Eso también pasa si se asienta **antes** del `update`. Si el asiento va primero y el `update` falla, queda un asiento `salida.intentada` sin fila coherente, y ningún test lo detecta.
   **Corrección:** en `BitacoraEnMemoria::asentar`, registrar el estado de la fila al asentar. Por ejemplo, `public array $estadosAlAsentar` con `DB::table(TablaDeSalidas::NOMBRE)->where('clave', …)->value('estado')`. Esa clase está en `tests/Soporte`, que ya usa `DB` en `TransporteDeRegistro`. Luego afirmar:
   - en `EnvioTest`: `->and($e->bitacora->estadosAlAsentar)->toBe(['intentada', 'enviada'])`;
   - en `RechazoTest`: `['rechazada']`.

6. **El diagnóstico se contradice sobre `BitacoraEnBase`.** `plan.md:63` dice que ya existe en la base. `plan.md:90-92` dice «para que cuando exista `BitacoraEnBase`…». Un constructor literal podría copiar el texto erróneo en `docs/salidas.md`.
   **Corrección:** cambiar la frase de `plan.md:91-92` a «para que, al cablear `BitacoraEnBase` (ya en `develop`), la fila y el asiento queden en la misma transacción (prueba conjunta: fuera de alcance)».

7. **Faltan avisos de la guardia de publicación para `docs/salidas.md`.** La Tarea 6 avisa del TLD interno, de `::` y de las IP. No avisa de que la regla `ReglaMarcaPropia` (`herramientas/Guardia/ReglaMarcaPropia.php:14,29`) rechaza la marca de la empresa en cualquier línea. Tampoco avisa de `ReglaPendiente` (la marca `PENDIENTE` seguida de dos puntos). Al describir el origen (probanza, informes, rutas del arquitecto), el constructor puede escribir el nombre del repo de referencia o rutas `~/Dev/...` y romper la guardia en la Tarea 6.
   **Corrección:** agregar a la Tarea 6: «`docs/salidas.md` no nombra la marca ni el repo de referencia, ni rutas locales, informes o la spec; tampoco usa la marca de dato pendiente. Se describe solo la puerta».

Hay un riesgo que no exige corrección para este carril, pero el revisor debería tenerlo presente. `AislamientoTest` (`plan.md:1448-1460`) pasa siempre en local y solo prueba algo en la matriz MariaDB de la CI. El plan lo reconoce. Eso hace la objeción 1 más grave: si `ci-github.sh` falla por la ruta, 0b queda sin ninguna evidencia.

CRITICA: OBJECIONES
