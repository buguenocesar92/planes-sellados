# Plan: laravel-muni-shared 1.27.3: la bitácora rechaza un RUN

## Datos de cliente: no

## Objetivo
`privacidad_bitacora` es append-only, se conserva años y nadie puede corregirla. Un RUN que entre ahí es un dato personal imborrable. Dos islas lo dejaban entrar por el texto libre de la acreditación de edad: seguridad-graneros #396 y atencionvecino #198, que ya están en arreglo. César decidió (4-dic) que la bitácora rechace un RUN de forma visible: una excepción que nombra el evento y nunca el valor, con su test. Antes se contó en producción: las bitácoras de las 8 islas tienen 0 filas, así que no hace falta comando de reparación. Zona sensible: construye Codex y revisa Opus.

## Diagnóstico (archivo:línea, en 6ee61cc)
1. `src/Privacidad/BitacoraEnBaseDeDatos.php:13-28`: `registrar()` guarda `$datos` sin mirar el contenido. Es la única implementación de `Contratos/RegistroDeEvidencia` y la única escritura de filas nuevas: `Bitacora::registrarConstancia` (`src/Privacidad/Bitacora.php:662-672`) también pasa por ella.
2. `src/Privacidad/ResultadoDePropagacion.php:128-131`: `paraEvidencia()` copia `motivo`, que es texto que viene del maestro remoto (`Rectificaciones.php:119-123` y `:152`). Si el maestro responde «RUT 12.345.678-5 no existe», ese RUN termina en la bitácora. Con el rechazo, además, `rectificacion.fallida` reventaría dentro del `catch` de `Rectificaciones`. Por eso se seudonimiza en origen: el motivo no necesita el RUN.
3. En las islas, las únicas llamadas a `registrar()` con claves de documento (`git grep` sobre origin/develop de todos los repos muni) son `atencionvecino` `AcreditarEdadController.php:64` y `seguridad-graneros` `AcreditarEdadArcop.php:163`. Las dos ya están corregidas en sus PR. Las islas tienen que subir a 1.27.3 DESPUÉS de fusionar esos PR, y esto se anota en el CHANGELOG.

## Patrones de diseño (Refactoring Guru)
No amerita un patrón GoF. Se agrega un detector puro, `DetectorDeRun` (Extract Class), que usan la bitácora (para rechazar) y `ResultadoDePropagacion` (para enmascarar). Es una cláusula de guarda en el único punto de escritura.

## Tarea 1 — Detector y rechazo en la bitácora
1. Clase final nueva, `src/Privacidad/DetectorDeRun.php`, con dos métodos estáticos puros:
   - `contiene(array $datos): bool`. Devuelve true si, a cualquier profundidad:
     - (a) algún valor string cumple `/(?<![\d.])(\d{1,2}\.\d{3}\.\d{3}-[\dkK]|\d{7,8}-[\dkK])(?!\d)/`, o
     - (b) alguna CLAVE, comparada en minúsculas, es `run`, `rut`, `run_hash`, `numero_documento` o `cedula` y su valor no es null ni `''`.
     La clave `documento` NO está en la lista: un texto como «Cédula presentada en el mesón» es legítimo, y si trae un número, lo atrapa el caso (a).
   - `enmascarar(string $texto): string` reemplaza cada coincidencia del regex por `[RUN]`.
   - Docblock con el porqué: la bitácora no se puede corregir.
2. Excepción nueva, `src/Privacidad/RunEnLaBitacora.php`: `final class RunEnLaBitacora extends DomainException`.
   - Constructor `__construct(public readonly string $evento)`.
   - Mensaje exacto: `"La bitácora no acepta un RUN: el evento «{$evento}» trae uno. Registrá el tipo de documento o un seudónimo, nunca el número."`
   - El mensaje NUNCA incluye el valor.
3. `BitacoraEnBaseDeDatos::registrar()`: si `DetectorDeRun::contiene($datos)`, lanza `RunEnLaBitacora($evento)` ANTES de crear la fila. Comentario con el porqué.
4. Tests nuevos en `tests/Privacidad/BitacoraTest.php`:
   - Lanza `RunEnLaBitacora` con `['documento' => 'Cédula 12.345.678-5']`, con `['a' => ['b' => '12345678-K']]` y con `['rut' => 'x']`. En los tres casos `EntradaBitacora::count() === 0`.
   - El mensaje contiene el nombre del evento y NO contiene `12.345.678-5` ni `12345678`. Se comprueba con `try/catch` y `expect($e->getMessage())`.
   - `registrarConstancia` con un RUN también lanza y no deja fila.
   - Sin falsos positivos: `['ocurrido' => '2026-12-04 10:00:00', 'monto' => '1.234.567', 'codigo' => 'abc-1', 'documento' => 'Cédula presentada en el mesón', 'tipo_documento' => 'cedula_identidad', 'persona_id' => 7, 'run' => null]` se registra sin error.
   - Unit `tests/Privacidad/DetectorDeRunTest.php`: casos de `contiene` (los de arriba) y `enmascarar('RUT 12.345.678-5 y 9876543-2 no existen') === 'RUT [RUN] y [RUN] no existen'`.
   - Un test existente que choque por mandar un RUN a la bitácora se ajusta SOLO cambiando el dato a uno sin RUN, nunca relajando la aserción. Cada ajuste se lista en el informe con archivo:línea.

Verificación:
- `vendor/bin/pest tests/Privacidad/BitacoraTest.php tests/Privacidad/DetectorDeRunTest.php`, primero en rojo con `verificar.sh shared-1273-rechazo-run 1 --rojo '<ese comando>'` y después en verde.

## Tarea 2 — El motivo del maestro se seudonimiza en origen
1. `ResultadoDePropagacion::paraEvidencia()` devuelve `'motivo' => $this->motivo === null ? null : DetectorDeRun::enmascarar($this->motivo)`. Si `motivo` no es nullable en la clase, se mantiene el tipo que tenga.
2. Test en el archivo de tests que hoy cubre `Rectificaciones` (búscalo con `grep -l "rectificacion.fallida" tests`): cuando el maestro falla con un motivo que trae `12.345.678-5`, se registra `rectificacion.fallida` (no revienta), su `datos.propagacion.motivo` contiene `[RUN]` y el JSON de `datos` no contiene `12.345.678-5`.

Verificación:
- `vendor/bin/pest tests/Privacidad`, primero en rojo con `verificar.sh shared-1273-rechazo-run 2 --rojo '<ese comando>'` y después en verde.

## Verificación final
- `vendor/bin/pest`
- `vendor/bin/phpstan analyse --memory-limit=1G`
- `vendor/bin/pint --test`
- El arquitecto corre `COMPOSER_PROCESS_TIMEOUT=0 composer test:mariadb` (Docker), no el constructor.

## CHANGELOG
En `[Sin publicar]`:
- Cambiar la línea «Se publicará como **1.27.2**…» por un encabezado propio, `## [1.27.2] - 2026-12-04`, para las entradas que ya están ahí. 1.27.2 ya se publicó.
- Abrir un `[Sin publicar]` nuevo arriba: «Se publicará como **1.27.3** (parche)».
- `### Cambiado`: «`RegistroDeEvidencia::registrar` lanza `RunEnLaBitacora` si los datos traen un RUN (forma 12.345.678-5 o 12345678-5) o una clave run/rut/run_hash/numero_documento/cedula con valor».
- `### Corregido`: el motivo del maestro se enmascara.
- `### Al actualizar`: «Subir a 1.27.3 DESPUÉS de fusionar el arreglo de la acreditación de edad (seguridad-graneros #396, atencionvecino #198): con el formulario viejo, acreditar con un número de cédula lanzaría la excepción.»

## Fuera de alcance
- El comando de reparación: hay 0 filas en producción, decidido el 4-dic.
- Cambiar los formularios de las islas.

## Reglas para el constructor
- Sin Docker, sin red y sin `CARGA_MAX_TRABAJOS`. No editar `verificacion.txt` a mano, ni el plan, ni la skill. No leer `.env`.
- El sandbox de Codex deja `.git` en solo lectura: NO intentes commitear ni rodearlo con índices temporales. El arquitecto commitea. Deja el árbol con los cambios y repórtalos por tarea.

## Sellado sin nueva crítica
Es un parche chico, con un único punto de escritura y decisiones ya tomadas por César. Se sella con `ARQ_CRITICA_PLAN=0` para ahorrar Opus (César, 4-dic). La revisión de la construcción la hace Opus.

PLAN_LISTO
