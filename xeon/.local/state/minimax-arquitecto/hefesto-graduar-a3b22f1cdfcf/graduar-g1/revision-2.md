Revisión terminada. De los seis ítems de la ronda 1, cuatro quedaron corregidos (1, 3, 4 y 6) y dos solo a medias (2 y 5); además aparece un defecto nuevo en el documento de rechazo.

**Verificación (`verificacion.txt`, contrastada con el diff y los tests):**
- Las tareas 1 a 3 tienen su par rojo/verde, y los 33 bloques tienen inicio y fin.
- El último `final` es posterior al commit `09ac4ea`: Pest de `tests/Generador` sin fallos, 108 tests de Node en verde, PHPStan `[OK] No errors`, Pint `passed`.
- `red-team-fuzzer` reporta 0 ALTO y 0 MEDIO; `universal-pattern-detector` reporta 1 BAJO (`ValidadorDeGraduacion.php`, 390 líneas), que no bloquea.
- El comando `final` agrega `node --test schemas/test/*.test.mjs` al del plan; es un superconjunto y lo acepto.
- No pude confirmar en `package.json` que `ajv` ya fuera dependencia (un hook bloqueó la búsqueda); me apoyo en que el test de Node pasa.

**Cambios pedidos:**

1. **[REPETIDO] `generador/Graduar/EstadoDeGraduacion.php:61`** — un `estado.json` sin `identidad` conserva sus pasos, porque la condición solo invalida cuando la identidad en disco no es nula y difiere.
   - Vector: el repo del MVP lo arma el cliente. Un `graduacion/estado.json` versionado con `pasos` en `ok: true` y sin `identidad` se reutiliza tal cual, y saltará las fases de datos y compuerta cuando existan.
   - Corrección: `if ($disco['identidad'] !== $identidad->huella) { $pasos = []; }`.
   - Test en `EstadoDeGraduacionTest.php`: escribir a mano un `estado.json` con un paso `ok: true` sin `identidad` (y otro con `identidad` de tipo no string); tras `cargar`, `hecho()` debe ser `false`.

2. **[REPETIDO] `generador/Graduar/IdentidadDeGraduacion.php:37-55`** — la huella no identifica el origen validado: solo lleva `raiz`, `slug`, `cliente`, `mvp.version`, los E2E, motor y modo.
   - Efecto: si el código del MVP cambia (nuevo HEAD) sin tocar `mvp.version` ni los recorridos, `verificar-origen` queda «hecho» y `graduacion.json` sale con el `mvp_origen.commit` viejo. En G2–G4 un volcado o una compuerta corridos sobre el commit anterior se reutilizarían.
   - Corrección: agregar a la huella el HEAD del MVP (el mismo `git rev-parse HEAD` de `PasoVerificarOrigen`, o `sin-git`) y el `sha256` del contenido de `mvp.json` y de `scaffold.json`.
   - Tests en `ComandoGraduarTest.php` con `PasoContador`: entre dos corridas, cambiar un campo de `mvp.json` que no sea `version` (por ejemplo `modulos`), y en otro caso cambiar `scaffold.json`; `corridas` debe ser 2.
   - Test unitario: `IdentidadDeGraduacion::de` da huellas distintas para el mismo MVP con dos commits distintos (repo git temporal con dos commits).

3. **`generador/Graduar/DocumentoDeGraduacion.php:38-47`** — `cliente` y `slug` se copian de `mvp.json` con `texto()`, sin comprobar que sean slugs.
   - Efecto: con `slug: "Taller-Perez"` el origen se rechaza, pero el documento de rechazo lleva ese slug, `GraduacionJson::escribir` lo declara inválido y no se escribe `graduacion.json`. El operador ve «graduacion.json inválido: slug…» en vez del motivo del rechazo. El plan exige que el primer rechazo escriba el documento con `estado: rechazado` y `motivo`.
   - Corrección: copiar `cliente` y `slug` solo si pasan `ValidadorDeGraduacion::esSlug()`, y derivar `imagen` del slug solo en ese caso.
   - Test en `ComandoGraduarTest.php` (binario real): con `slug` `Taller-Perez`, y aparte con `cliente` inválido, sale 1, existe `graduacion/graduacion.json` con `estado: rechazado`, `motivo` que contiene `slug` (o `cliente`) y sin esa clave.

4. **[REPETIDO] `generador/Consola/ComandoGraduar.php:98` y `:141-144`** — la lista de fases se valida al construir `CorredorDeFases`, después de `preparar()` y de `EstadoDeGraduacion::cargar()`.
   - Efecto: con una lista inválida ya se crearon `graduacion/`, su `.gitignore` y `estado.json` en el MVP. La ronda 1 pedía validar antes de escribir estado.
   - Corrección: construir el `CorredorDeFases` al inicio de `execute()`, tras validar las opciones y antes de `preparar()`, y pasarlo a `correrFases()`.
   - Test: en `una lista de fases que no sirve se avisa y no se gradúa`, añadir `is_dir($dir.'/graduacion')` → `false`.
   - El test `una lista inválida se rechaza antes de tocar el estado` (`CorredorDeFasesTest.php:36-43`) no prueba nada, porque `hecho('Contador')` es falso con o sin validación; reemplazarlo por la aserción anterior o eliminarlo.

**Sin acción para MiniMax:** `EstadoDeGraduacion::cargar()` ahora exige una `IdentidadDeGraduacion`, lo que cambia el contrato que el plan fijó para G2–G4. Es consecuencia de la revisión 1 y lo acepto, pero los planes de esos carriles deben usar la firma nueva.

VEREDICTO: CAMBIOS
