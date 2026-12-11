# Puente Laravel → núcleo Rust: evaluación con prototipos

Fecha: 2026-11-14 · Entidad: Hefesto / KraftDo SpA · Núcleo evaluado: `hefesto-scaffold` `origin/develop` en `24a620c`
(exportado con `git archive`; el checkout no se tocó). Sin commits ni push.

Prototipos y salidas crudas: `/tmp/claude-1000/-home-cesar-Dev/58242034-1df3-4a13-a14b-604d48b3c601/scratchpad/puente-php/`
(`proto-rs/` cdylib + CLI/daemon, `proto-ext/` extensión, `php/` implementación nativa y bancos de prueba, `fp/` prueba en
FrankenPHP worker, `vectores/nucleo-v1.json`, `run/*.txt` con las mediciones).

## 1. Respuesta corta

La forma correcta hoy es **un paquete Composer en PHP nativo, `hefesto/laravel-nucleo`, atado al crate Rust por un archivo
de vectores compartido**, y un **binario auxiliar `hefesto-nucleo` (CLI)** reservado para lo que no se debe reimplementar,
que se construye solo cuando un sistema Laravel lo necesite. FFI, extensión nativa y Wasm quedan descartados para
producción: los tres funcionan en el banco de pruebas, pero los tres fallan en el despliegue real (imagen
`hefesto-php-runtime`: PHP 8.5.12 **ZTS**, **musl**, sin `ffi`).

Tres hechos medidos deciden:

1. **PHP nativo ya es tan rápido o más que Rust para lo que Laravel necesita.** Índice ciego: 1,9 µs en PHP nativo contra
   5,1 µs por FFI y 4,4 µs por extensión.
2. **FFI no se puede usar de forma segura en FrankenPHP worker.** Con `ffi.enable=preload` (el valor por omisión) ninguna
   variante funciona en los hilos del worker; solo funciona `ffi.enable=true`, que abre FFI a todo el código PHP.
3. **Rust dentro del proceso PHP en Alpine escala al revés.** Con 8 hilos de worker, la misma carga tarda 28,7 s por FFI y
   31,2 s por extensión contra 1,05 s en PHP nativo (contención del asignador de musl; con `mimalloc` baja a 1,4 s).

## 2. Entorno verificado

| Dónde | PHP | Hilos | libc | `ffi` | `bcmath` / `gmp` | `sodium` / `openssl` |
|---|---|---|---|---|---|---|
| Host | 8.4.27 | NTS | glibc | cargado, `ffi.enable=preload` | no comprobado | sí / sí |
| `hefesto-php-runtime:local` (`docker/base/php-runtime/Dockerfile:15`) | 8.5.12 | **ZTS** | **musl** (Alpine 3.24) | **no instalado** | **no / no** | sí (AES-256-GCM disponible) / sí |

Consecuencias directas: un binario nativo para PHP necesita como mínimo dos variantes (host y producción no comparten
versión de PHP, modo de hilos ni libc), y la aritmética que en Rust usa `i128` o `Decimal` hay que escribirla en PHP con
enteros de 64 bits (no hay `bcmath` ni `gmp` en la imagen).

## 3. Mediciones

### 3.1 Latencia por llamada (10 000 llamadas por operación, medidas una a una con `hrtime`)

Imagen de producción más lo necesario para cada opción (PHP 8.5.12 ZTS, musl, CLI, un solo hilo). Entre paréntesis, el host
(PHP 8.4.27 NTS, glibc). Una sola corrida por celda en un equipo compartido: sirven los órdenes de magnitud, no el decimal.

| Opción | RUT p50 | RUT p99 | Índice ciego p50 | Índice ciego p99 | Costo único |
|---|---|---|---|---|---|
| 5. PHP nativo | 0,98 µs (6,21) | 1,15 µs (18,5) | **1,89 µs** (3,29) | 12,8 µs (14,9) | ninguno |
| 1. FFI, búfer reusado | 0,49 µs (1,02) | 0,59 µs (2,37) | 5,07 µs (5,48) | 17,4 µs (17,7) | `FFI::cdef` 240 µs (561) por proceso o hilo |
| 1. FFI, búfer por llamada | — | — | 5,46 µs (6,81) | 17,1 µs (18,8) | igual |
| 2. Extensión (ext-php-rs 0.16.4) | 0,33 µs | 0,44 µs | 4,42 µs | 16,6 µs | carga del módulo |
| 3b. Daemon, socket Unix, conexión viva | 14,2 µs (16,8) | 32,8 µs (39,7) | 21,6 µs (22,1) | 44,8 µs (48,6) | proceso residente |
| 3b. Daemon, conexión por llamada | — | — | 158 µs (140) | 266 µs (256) | igual |
| 3a. CLI por llamada (`proc_open`) | 587 µs (972) | 868 µs (1 368) | 672 µs (1 002) | 1 224 µs (1 355) | ninguno |
| 4. Wasm (`veewee/ext-wasm`, PHP 8.5.12 NTS glibc) | 1,86 µs | 3,49 µs | 9,41 µs | 21,9 µs | compilar el módulo 34,4 ms + instanciar 234 µs |

Notas: la opción 3a se midió con `proc_open`, que es lo que envuelve `Symfony\Process`; el envoltorio suma algo, no resta.
Wasm se midió en `php:8.5-cli` (glibc) porque `ext-wasm` no trae binario para musl; en ese mismo contenedor PHP nativo dio
1,09 µs y 2,07 µs. La extensión solo se midió en la imagen (el host no tiene `php-config`).

Por qué Rust pierde en el índice ciego: `hex()` hace 32 `format!` con asignación cada uno
(`core-rs/crates/hefesto-crypto/src/blind_index.rs:27-33`); `hash_hmac` de PHP no asigna nada intermedio.

### 3.2 FrankenPHP 1.13.5 en modo worker (el modelo de Octane)

10 000 peticiones, concurrencia 32; cada petición hace 100 validaciones de RUT y 100 índices ciegos por el puente y los
compara con el resultado nativo. Imagen de producción + `install-php-extensions ffi`.

| Configuración | 8 hilos | 1 hilo | Resultado |
|---|---|---|---|
| PHP nativo | **1 048 ms** | 7 465 ms | 10 000 correctas |
| FFI, `ffi.enable=true`, `FFI::cdef` al arrancar cada hilo | **28 664 ms** | 11 020 ms | 10 000 correctas |
| FFI solo RUT (índice ciego nativo) | 1 625 ms | — | 10 000 correctas |
| Extensión ext-php-rs | **31 156 ms** | 10 466 ms | 10 000 correctas |
| FFI + `mimalloc` como asignador global de la `.so` | 1 419 ms | 10 321 ms | 10 000 correctas |
| FFI, `ffi.enable=preload`, `FFI::cdef` en el worker | — | — | `FFI API is restricted by "ffi.enable" configuration directive` |
| FFI, `ffi.enable=preload`, `opcache.preload` con `FFI::load` y envoltorio precargado | — | — | `Failed loading scope 'HEFESTO'` |
| Igual, con la directiva `ffi.preload` | — | — | `Failed loading scope 'HEFESTO'` |

Lectura:

- **Sin corrupción ni caídas** en ninguna corrida: las funciones puras del núcleo son seguras entre hilos.
- **Escala al revés**: con 8 hilos FFI y extensión tardan casi el triple que con uno. La causa está del lado Rust (la
  extensión lo sufre igual) y es el asignador de musl: con `mimalloc` desaparece. `mimalloc` además exige la opción
  `local_dynamic_tls` para poder cargarse con `dlopen` en musl (sin ella: `initial-exec TLS`, la `.so` no carga).
- **Los ámbitos precargados de FFI no son visibles en los hilos del worker** de FrankenPHP (ZTS). La única configuración
  que funciona es `ffi.enable=true`, es decir, FFI disponible para cualquier línea de PHP de la aplicación y de `vendor/`.
- **Recarga**: reemplazar la `.so` de forma atómica y reiniciar los workers (`POST /frankenphp/workers/restart`, lo que hace
  `octane:reload`) sí carga la versión nueva (`abi=1` → `abi=2`). La versión vieja queda mapeada en el proceso: musl nunca
  descarga una biblioteca.

### 3.3 Construcción y distribución

| Opción | Artefacto | Tamaño | Construcción en frío | Qué hay que distribuir |
|---|---|---|---|---|
| 1. FFI | `libhefesto_ffi.so` | 291 KiB (glibc), 303 KiB (musl) | 17 s en el host; 27 s en Alpine | 1 `.so` por libc y arquitectura + `ffi` en la imagen (30 s, +1 MB) + cabecera `.h` |
| 2. Extensión | `libhefesto_phpext.so` | 406 KiB | 58 s + 10 s; pide `clang` y cabeceras de PHP; 210 crates en `Cargo.lock` (93 en el de FFI + CLI) | 1 `.so` por **versión menor de PHP × ZTS/NTS × libc × arquitectura**. Hoy ya son dos: 8.4 NTS glibc y 8.5 ZTS musl |
| 3. CLI / daemon | `hefesto-nucleo` | 459 KiB (glibc), 472 KiB (musl) | incluido en los 17 s | 1 binario por arquitectura (estático con musl sirve para todo) |
| 4. Wasm | `hefesto_ffi.wasm` + `wasm.so` | 42 KiB + **28,9 MB** | 7,5 s el módulo | El módulo es portable; el runtime es una extensión nativa con la misma matriz de la opción 2 |
| 5. PHP nativo | código PHP | — | — | `composer require` |

La imagen con compiladores para construir 1 y 2 en Alpine pesa 1,34 GB contra 388 MB del runtime. El Rust de Alpine 3.24 es
1.96.1 y el núcleo fija 1.100.0 (`core-rs/rust-toolchain.toml:2`): compiló, pero fuera de la versión fijada.

## 4. Evaluación por opción

### 4.1 PHP FFI contra una `cdylib`

- **Cubre**: todo el núcleo, incluidos Merkle, bóveda y DTE.
- **Qué hay que añadir al núcleo** (lo hizo el prototipo, `proto-rs/hefesto-ffi/src/lib.rs`):
  - Un crate nuevo `hefesto-ffi` **fuera** de `unsafe_code = "forbid"` (`core-rs/Cargo.toml:10-11`): `extern "C"` y punteros
    crudos son `unsafe` por definición. Es la primera línea de `unsafe` del proyecto.
  - Funciones `#[no_mangle] extern "C"` con cadenas como (puntero, largo), nunca terminadas en NUL.
  - Salida a un búfer del llamador con `out_len`: así Rust no entrega memoria propia y no hace falta `hefesto_free`. Para la
    bóveda harían falta manejadores opacos con `create`/`free`, y ahí sí aparece el riesgo de doble liberación desde PHP.
  - Errores como `i32` negativo con tabla estable (la misma de los códigos Wasm, `nucleo-v6.md` §2.4), sin datos.
  - `catch_unwind` en cada función: un pánico que cruza la frontera C es comportamiento indefinido.
  - `hefesto_abi_version()` y una cabecera `.h` **sin preprocesador** (`FFI::cdef` no entiende `#include` ni `#define`).
- **Octane / FrankenPHP**: ver 3.2. Inviable con `ffi.enable=preload`; viable solo con `ffi.enable=true`.
- **Seguridad**: `ffi.enable=true` convierte cualquier ejecución de PHP arbitrario (deserialización, plantilla, subida mal
  validada) en ejecución de código nativo con lectura de toda la memoria del proceso, incluidas las claves de todos los
  hilos. Un fallo de memoria en la `.so` tumba todos los workers a la vez. Las cadenas PHP que llevan la clave no se borran.
- **Cuando el núcleo cambia**: recompilar por libc, publicar la `.so`, reconstruir la imagen, reiniciar. Un desajuste entre
  cabecera y biblioteca no da error: da memoria corrupta.
- **Veredicto**: descartado en producción. Útil como oráculo en pruebas locales (CLI del host).

### 4.2 Extensión nativa (ext-php-rs)

- **Cubre**: todo. Es la más rápida por llamada (0,33 µs) y la API en PHP queda limpia.
- **Costo**: la matriz de la tabla 3.3, multiplicada por cada versión menor de PHP que salga. `ext-php-rs` va en 0.16.4
  (2026-11-01, cinco versiones en seis semanas) y arrastra 210 crates y `bindgen` contra las cabeceras de PHP.
- **Octane**: misma contención de asignador (31 s). Un pánico o un fallo de memoria mata el proceso completo.
- **Semántica**: una entrada que no es UTF-8 lanza `TypeError` en vez de devolver `false`. Otra divergencia que vigilar.
- **Veredicto**: descartado. Solo se justificaría con un cómputo pesado por petición, y el núcleo no tiene ninguno.

### 4.3 Proceso auxiliar

- **Cubre**: todo, sin tocar PHP ni la imagen más que copiar un binario.
- **CLI por llamada**: 0,6 a 1,0 ms. Inaceptable en un bucle, perfectamente aceptable para operaciones de lote o poco
  frecuentes (raíz de Merkle de una bitácora, cuadratura de un DTE al emitir). Sin estado, sin operación: si falla, falla
  esa llamada. La clave nunca va en `argv` (visible en `/proc/<pid>/cmdline`): por archivo o por stdin.
- **Daemon**: 14 a 22 µs con conexión viva, pero es un servicio más que supervisar (arranque, salud, reinicio, permisos del
  socket), y la conexión viva hay que guardarla por worker en Octane. Su única ventaja real es de seguridad: la clave vive
  en el daemon y PHP nunca la ve. Compilado para musl y con hilos sufriría la misma contención de 3.2.
- **Aísla**: una caída del binario no toca los workers. Compatible con Octane sin condiciones.
- **Veredicto**: CLI como vía de escape para lo no reimplementable. Daemon solo si aparece una ruta caliente.

### 4.4 Wasm en PHP

Verificado en Packagist el 2026-11-14:

| Paquete | Última versión | Qué es | Estado |
|---|---|---|---|
| `veewee/ext-wasm` | 0.2.0 (2026-11-12), 23 descargas | Extensión nativa sobre wasmtime, instalable con PIE; binarios para PHP 8.2 a 8.5 en glibc, NTS y ZTS; **en musl se compila desde el código** | Mantenido, declarado «experimental»; el módulo se reporta a sí mismo como 0.1.0 |
| `extism/extism` | v1.9.1 (2024-12-16) | SDK PHP que carga `libextism` **por FFI** | Sin versiones desde hace 23 meses; hereda todo lo de 4.1 |
| `wasm/wasm` (`php-wasm/php-wasm` abandonado) | 1.1.0 (2021-05-18) | Exige `ext-wasm` de Wasmer | Sin mantenimiento |
| `kambo/webassembly` | v0.1.0-alpha.1 (2025-01-11) | Prueba de concepto por FFI; su README dice «can segfault at any moment» | No usable |
| `jasperweyne/unwasm` | sin versiones etiquetadas | Transpilador de Wasm a PHP | No usable |

No existe un runtime Wasm en PHP puro mantenido. El único mantenido es una extensión nativa: Wasm en PHP paga el costo de
distribución de la opción 2 (28,9 MB en vez de 0,4), es más lento que PHP nativo y no resuelve el caso Alpine. El aislamiento
de memoria que da es real, pero el núcleo no ejecuta código no confiable. **Descartado.**

### 4.5 PHP nativo con paridad por vectores

- **Probado**: `php/Nativo.php` (RUT completo, IVA neto y bruto, índice ciego) pasa **201 comprobaciones, 0 divergencias**
  contra vectores generados por el propio crate, en PHP 8.4 NTS y en PHP 8.5 ZTS.
- **Los vectores detectan divergencias reales** (mutantes aplicados a la implementación PHP):
  - `\s` de PCRE en vez de `White_Space` de Unicode en `validate_strict` → 1 divergencia (espacio duro U+00A0).
  - `\d` con `/u` en `clean` → 3 divergencias (dígitos de ancho completo).
  - IVA con coma flotante → 3 divergencias, **pero solo después de añadir casos en el punto medio exacto sobre 2⁵³**. Con mi
    primer juego de vectores el mutante de coma flotante pasaba limpio. Lección: los vectores se diseñan contra los errores
    probables de cada lenguaje, no se eligen al azar.
- **Hallazgo sobre la paridad que hoy se declara**: `rut.rs:3-5` afirma paridad con `Hefesto\Shared\RutHelper`. Corridos los
  vectores contra el archivo real (`hefesto-laravel-shared/src/RutHelper.php`): 112 comprobaciones, **5 divergencias**.
  - `format("12.345.67K-5")`: Rust `1234567K5`, PHP `1.234.567-5` (el `(int)` de `RutHelper.php:44` trunca en la K).
  - `format("kkkkkkkk")`: Rust `KKKKKKKK`, PHP `0-K`.
  - `calcularDv("")`: Rust `None`, PHP `"0"`. `calcularDv("12a")`: Rust `None`, PHP `"1"`.
  - `calcularDv` con 11 dígitos: Rust `None`, PHP `"6"` (este corte sí está documentado en `rut.rs:69-72`).
  - `clean`, `normalize` y `validate`: sin divergencias.
- **Qué cubre bien**: RUT, IVA, totales de venta y prorrateo con enteros, índice ciego, sobre AEAD `0x01`
  (`openssl_encrypt` con `aes-256-gcm`), contraseñas (`password_hash` ya produce el mismo PHC).
- **Qué NO conviene reimplementar**:
  - **Bóveda y frase de recuperación**: son del cliente por diseño (`nucleo-v6.md` §5.1, «ninguna clave vive en
    JavaScript», y el servidor nunca debe ver DEK ni KEK). En PHP no se reimplementan **ni se puentean**: el servidor guarda
    sobres opacos. Reimplementarlas sería crear la capacidad de abrir bóvedas en el servidor.
  - **Merkle**: la aritmética de índices de `proof`/`verify` (RFC 6962) es fácil de errar en silencio y ningún sistema
    Laravel la usa hoy. Si aparece el consumidor: CLI (operación de lote, 1 ms es irrelevante).
  - **DTE (`check_totals`)**: es aritmética entera y sería portable, pero la tolerancia de ±1 peso no tiene respaldo
    normativo (`nucleo-v6.md` §3.1). No se porta una regla tributaria sin validar; si un sistema Laravel emite DTE antes de
    resolverlo, usa el CLI para que haya una sola implementación que corregir.
  - **`to_clp` y `line_total`** (usan `Decimal`): la imagen no trae `bcmath`. Quedan fuera de la v0.1; se decide entre añadir
    `bcmath` a la imagen o aritmética de punto fijo cuando un sistema los pida.
- **Seguridad**: los secretos en PHP son cadenas inmutables con copias que no se controlan; `sodium_memzero` existe en la
  imagen pero es mejor esfuerzo (igual que `Zeroizing`, §3 del documento del núcleo). Errores: una excepción cuyo mensaje es
  solo el código estable, parámetros marcados `#[\SensitiveParameter]`. Comparaciones con `hash_equals`.
- **Octane**: funciones puras y sin estado; nada que reiniciar entre peticiones.
- **Cuando el núcleo cambia**: cambia el archivo de vectores, el CI del paquete PHP falla hasta que la implementación lo
  siga. Es el costo: dos implementaciones. Es también la única opción donde el cambio no obliga a reconstruir imágenes.

## 5. Tabla comparativa

| | 1. FFI | 2. Extensión | 3. Proceso (CLI) | 4. Wasm | 5. PHP nativo + vectores |
|---|---|---|---|---|---|
| Cobertura del núcleo | Todo | Todo | Todo | Todo | RUT, IVA, venta entera, índice ciego, AEAD, contraseñas |
| Índice ciego p50 | 5,1 µs | 4,4 µs | 672 µs (daemon 21,6 µs) | 9,4 µs | **1,9 µs** |
| 10 000 peticiones, 8 hilos | 28,7 s | 31,2 s | no medido | no medido | **1,05 s** |
| Funciona en la imagen actual | No (falta `ffi`) | No (falta la `.so`) | Sí, copiando 1 binario | No | **Sí, sin cambios** |
| Seguro en FrankenPHP worker | Solo con `ffi.enable=true` | Sí, con contención | Sí | No medido | Sí |
| Artefactos por mantener | `.so` × libc × arquitectura | `.so` × PHP × ZTS × libc × arquitectura | 1 binario × arquitectura | módulo + extensión de 28,9 MB | ninguno |
| Si el núcleo cambia | Recompilar, reconstruir imagen, reiniciar | Igual, por cada PHP | Reemplazar binario | Reemplazar módulo | Actualizar vectores y PHP; `composer update` |
| Fallo típico | Memoria corrupta o caída de todos los workers | Igual | Falla esa llamada | Excepción | Excepción |
| Borrado de secretos | Rust sí, la copia PHP no | Igual | Rust sí; con daemon PHP no ve la clave | Memoria lineal sin borrar | Mejor esfuerzo (`sodium_memzero`) |
| `unsafe` nuevo en el núcleo | Sí | Sí (macros) | No | Sí | No |

## 6. Recomendación

**Combinada, en dos niveles, con el segundo diferido.**

1. **Nivel 1, ahora: `hefesto/laravel-nucleo` en PHP nativo** con RUT, IVA, venta entera e índice ciego, y los vectores
   como contrato. Es lo único que funciona en la imagen actual sin tocarla, es lo más rápido donde importa y cubre todo lo
   que los sistemas Laravel tienen duplicado hoy (sección 9).
2. **Nivel 2, cuando exista un consumidor: binario `hefesto-nucleo`** invocado con `Process` para Merkle y DTE. El mismo
   binario genera los vectores y sirve de oráculo para pruebas diferenciales, así que su primera mitad (generar vectores) se
   construye ya.
3. **Bóveda y recuperación: nunca en el servidor.** Siguen en el cliente por Wasm.

**Lo que se sacrifica:**

- Una sola fuente de verdad en código: habrá dos implementaciones de RUT, IVA e índice ciego. La mitigación son los vectores
  y la prueba diferencial, y no es absoluta: protegen lo que los vectores cubren (ver el mutante de coma flotante).
- El borrado de secretos de Rust en el servidor. Para el índice ciego la clave ya vive en la configuración del worker, igual
  que `APP_KEY`; no empeora lo que hay.
- La posibilidad de «usar todo el núcleo desde PHP mañana». Merkle y DTE cuestan 1 ms por llamada cuando lleguen.

**Lo que haría cambiar la decisión:** un cómputo pesado por petición en el núcleo (no lo hay), o pasar la imagen base a
Debian/glibc y FrankenPHP a un modelo donde `ffi.preload` funcione por hilo. Aun así, la opción sería el daemon antes que FFI.

**Riesgos que señalo aunque no se preguntaron:**

- La criptografía del núcleo no tiene revisión humana (`nucleo-v6.md` §3). El paquete PHP replica formatos; no añade garantía.
- El índice ciego es determinista y el espacio de RUT es pequeño: quien obtenga la clave enumera todos. La clave no puede
  ser `APP_KEY` ni compartirse entre contextos de negocio distintos.
- Cambiar el formato de un hash que ya está en base de datos (sección 9.3) es una migración de datos personales: doble
  escritura, relleno en cola y trazabilidad (Ley 21.719), no un cambio de una línea.

## 7. Contrato propuesto de `hefesto/laravel-nucleo`

Repositorio propio (`hefesto-laravel-nucleo`), PHP `^8.4`, sin extensiones fuera de `hash`, `openssl`, `sodium`, `mbstring`.
Los nombres siguen uno a uno a los del crate para que un vector se lea igual en ambos lados.

### 7.1 Clases y firmas

```php
namespace Hefesto\Nucleo\Chile;

final readonly class Rut                       // equivale a hefesto_chile::rut::Rut
{
    public static function parse(string $input): self;          // lanza RutInvalido
    public static function tryParse(string $input): ?self;
    public static function clean(string $input): string;
    public static function normalize(string $input): string;    // "12345678-5"
    public static function format(string $input): string;       // "12.345.678-5"
    public static function validate(string $input): bool;       // nunca lanza
    public static function validateStrict(string $input): bool; // nunca lanza
    public static function computeDv(string $body): ?string;    // null fuera de 1..10 dígitos
    public function body(): int;
    public function dv(): string;
    public function canonical(): string;                        // entrada del índice ciego
    public function dotted(): string;
}

final readonly class Breakdown { public int $net; public int $vat; public int $total; }

final class Iva
{
    public const int IVA_BPS = 1900;
    public static function fromNet(int $net, int $rateBps = self::IVA_BPS): Breakdown;
    public static function fromGross(int $total, int $rateBps = self::IVA_BPS): Breakdown;
}

final class Sale
{
    /** @param list<int> $lineTotals */
    public static function breakdownFromGrossLines(array $lineTotals, int $rateBps = Iva::IVA_BPS): Breakdown;
    /** @param list<int> $weights @return list<int> la suma es exactamente $total */
    public static function allocate(int $total, array $weights): array;
}
```

```php
namespace Hefesto\Nucleo\Crypto;

final class BlindIndex                          // servicio; se resuelve del contenedor
{
    public function __construct(KeyRing $keys);
    public function compute(string $context, string $value): string;           // con la versión vigente
    /** @return list<string> uno por versión activa, para buscar durante una rotación */
    public function candidates(string $context, string $value): array;
    public function matches(string $stored, string $context, string $value): bool;   // false ante cualquier error
    public static function computeWith(#[\SensitiveParameter] string $key, int $keyVersion,
                                       string $context, string $value): string;      // la primitiva de los vectores
}

final class KeyRing                             // claves de 32 bytes por versión, leídas de la configuración
{
    public function current(): int;
    public function key(#[\SensitiveParameter] int $version): string;          // lanza NucleoMisconfigured
    /** @return list<int> */
    public function versions(): array;
}
```

Integración con Laravel: `NucleoServiceProvider` autodescubierto, `Hefesto\Nucleo\Rules\RutValido` (el mensaje nunca repite
lo escrito), `config/nucleo.php` y el comando `php artisan nucleo:verificar`.

Fase 2, solo con consumidor: `Crypto\Aead::seal/open` (sobre `0x01`), `Crypto\Password` (política de piso y techo sobre
`password_hash`) y `Proceso\NucleoCli` (cliente del binario).

### 7.2 Configuración

```php
// config/nucleo.php
return [
    'blind_index' => [
        'current' => (int) env('NUCLEO_BLIND_INDEX_VERSION', 1),
        'keys' => [
            1 => env('NUCLEO_BLIND_INDEX_KEY_V1'),   // base64 de 32 bytes aleatorios; nunca APP_KEY
        ],
    ],
    'cli' => [
        'binary' => env('NUCLEO_BIN'),               // fase 2
        'timeout' => 2.0,
    ],
];
```

Contraseñas: no hace falta código, basta alinear `config/hashing.php` con `Params::RECOMMENDED`
(`password.rs:17-21`): `argon2id`, `memory` 65536, `time` 4, `threads` 2.

### 7.3 Cómo falla

| Situación | Comportamiento |
|---|---|
| Entrada inválida en `validate*`, `matches` | Devuelve `false`. Nunca lanza |
| Entrada inválida en `parse`, `fromNet`, `compute` | `NucleoException` con `->code()` estable: `rut_length`, `rut_non_digit_body`, `rut_check_digit`, `negative_amount`, `overflow`, `invalid_rate`, `invalid_context`, `invalid_key_version`, `invalid_params`, `invalid_utf8` |
| Clave ausente, mal codificada o de largo distinto de 32 | `NucleoMisconfigured` al resolver el servicio. **Falla cerrado**: jamás calcula un índice con clave vacía |
| Valor o contexto que no es UTF-8 | `invalid_utf8`. Rust no puede recibirlo (`&str`); aceptarlo en PHP crearía índices que el otro lado no puede calcular |
| Binario ausente o vencido el plazo (fase 2) | `BackendUnavailable`; sin reintento automático ni cálculo alternativo |

Reglas fijas: el mensaje de la excepción es el código y nada más (ni el RUT, ni el monto, ni el contexto); los códigos son
los mismos de la tabla Wasm (`nucleo-v6.md` §2.4) más los tres de RUT; los enteros son `int` de 64 bits y el desborde se
detecta, no da la vuelta. `nucleo:verificar` corre los vectores embebidos y sale distinto de cero si alguno diverge: es la
prueba de humo del despliegue.

## 8. Archivo de vectores compartido

### 8.1 Dónde vive

- **Fuente canónica**: `core-rs/vectores/v1/<suite>.json` en `hefesto-scaffold`, versionado. Lo escribe un binario del
  workspace (`cargo run -p hefesto-vectores -- generar`) y el CI corre `-- --check` para que el archivo versionado sea
  exactamente lo que el código produce.
- **El lado Rust queda atado**: cada crate tiene un test que **lee** el JSON y lo ejecuta. Cambiar el comportamiento sin
  regenerar rompe `core-rs.yml`.
- **Copia en el paquete**: `hefesto-laravel-nucleo/tests/vectores/v1/` más `MANIFEST.json` (`source_commit` y `sha256` de
  cada archivo). El CI del paquete verifica los hashes y corre los vectores.
- **El cierre del círculo**: un job `paridad-nucleo` en `hefesto-scaffold` (que tiene `core-rs/` y el paquete en `vendor/`)
  corre `vendor/bin/nucleo-vectores core-rs/vectores/v1`. Regenerar vectores sin actualizar el paquete rompe ese job;
  cambiar el paquete sin respetar los vectores rompe el CI del paquete.

### 8.2 Formato

```json
{
  "schema": "hefesto.vectores/v1",
  "suite": "iva",
  "core_version": "0.1.0",
  "cases": [
    { "id": "iva-0007", "fn": "from_net",
      "in":  { "net": "9007199254741045", "rate_bps": 1900 },
      "out": { "net": "9007199254741045", "vat": "1711367858400799", "total": "10718567113141844" } },
    { "id": "iva-0012", "fn": "from_net",
      "in":  { "net": "9223372036854775807", "rate_bps": 1900 },
      "err": "overflow" },
    { "id": "bi-0001", "fn": "compute",
      "in":  { "key_hex": "4242…42", "key_version": 1, "context": "personas.rut", "value": "12345678-5" },
      "out": "v1:…" }
  ]
}
```

Reglas:

1. Cada caso tiene `out` o `err`, nunca ambos. `err` es el código estable.
2. Los `i64` viajan como **cadena decimal** (un número JSON pierde precisión sobre 2⁵³). Los bytes, en hexadecimal en
   minúscula con sufijo `_hex`.
3. `id` es estable y no se reutiliza: un caso que deja de valer se elimina, no se recicla.
4. Solo funciones deterministas. Para `seal` y `hash` (nonce y sal aleatorios) van vectores de `open` y `verify`, más una
   prueba cruzada en CI (cifra un lado, abre el otro), que es lo que ya hace `interop_php.sh` para contraseñas.
5. Las suites incluyen a propósito las trampas de cada lenguaje: punto medio exacto sobre 2⁵³, `i64::MAX`, espacios Unicode,
   dígitos de ancho completo, K minúscula, byte NUL en el contexto, cadena vacía.
6. Un cambio incompatible crea `v2/`; `v1/` se conserva mientras exista un consumidor.

## 9. Lógica duplicada que el paquete reemplazaría

Búsqueda con `grep` en los cuatro repos Laravel de `~/Dev/personal` (los que tienen `artisan`: `calify-fit-api`,
`hefesto-portal`, `hefesto-scaffold`, `recordatorios`) y en los paquetes `hefesto-laravel-*`.

### 9.1 Validación de RUT: cinco implementaciones, tres dialectos

| Archivo:línea | Qué es | Nota |
|---|---|---|
| `hefesto-laravel-shared/src/RutHelper.php:15-84` | `clean`, `normalize`, `format`, `validate`, `calcularDv` | La «fuente única» en PHP. 5 divergencias con Rust (sección 4.5) |
| `hefesto-scaffold/app/Helpers/RutHelper.php:14-83` | Copia de la anterior | Idéntica salvo un comentario |
| `hefesto-laravel-shared/src/RutValido.php:14-31` y `hefesto-scaffold/app/Rules/RutValido.php:12-23` | Regla de validación | Delegan en `RutHelper` |
| `hefesto-portal/app/Rules/Rut.php:30-55` | `normalizar` y módulo 11 propio (`:40-55`) | Tercer dialecto: guion opcional y `\s` ASCII. 3 divergencias contra `validate_strict` en mis vectores. Usada en `Http/Requests/App/Alta/LegalRequest.php:8`, `Http/Controllers/App/AltaController.php:21`, `Actions/Alta/EnviarRegistro.php:13` |
| `hefesto-laravel-centinela/src/Centinela.php:479-495` | `pareceRut`, módulo 11 propio (`:489`) | Para minimizar datos en la tabla de fricción |
| `calify-fit-api/app/DTOs/PersonaDTO.php:34`, `hefesto-scaffold/app/DTOs/PersonaDTO.php:34`, `hefesto-laravel-shared/src/Sso/SsoClaims.php:49-50` | Consumidores de `RutHelper` | No cambian si `RutHelper` delega |

Fuera de Laravel (no los cubre este paquete; son candidatos del binding Wasm): `hefesto-pos/lib/odoo/partners.ts:42`.

### 9.2 Cálculo de IVA

**Ninguno en los sistemas Laravel** (la búsqueda de `0.19`, `1.19`, `19/100`, `iva` con `round` no devolvió nada en `app/` ni
en los paquetes). El único cálculo de IVA encontrado está en una app Next.js y usa coma flotante:
`hefesto-taller-v2.1-supabase-odoo/lib/workshop-v1.ts:3` (`Math.round(… * 1.19)`). El IVA del paquete es para sistemas que
vienen, no para reemplazar algo existente.

### 9.3 Hashes de correo, RUT e IP

| Archivo:línea | Qué hace hoy | Frente al índice ciego del núcleo |
|---|---|---|
| `recordatorios/app/Models/WaitlistSignup.php:94-102` | `email_hash` = HMAC-SHA256 del correo normalizado con `waitlist.hash_salt` | Es un índice ciego con otro formato: sin versión de clave ni contexto. Primer candidato. Usado en `Waitlist/SignupService.php:102` |
| `recordatorios/app/Models/WaitlistSignup.php:104-107` | `ip_hash` con prefijo `ip|` y la misma sal | Separación de contexto hecha a mano |
| `hefesto-portal/app/Models/Consent.php:63`, `hefesto-laravel-mfa/src/Support/Auditoria.php:72` | `ip_hash` = HMAC con `app.key` | Reusa `APP_KEY` como clave de seudonimización: rotarla rompe la correlación y no hay versión |
| `hefesto-portal/app/Models/AssistantQuery.php:85`, `hefesto-portal/app/Support/Seguridad/LlaveDeConexion.php:32`, `hefesto-portal/app/Asistente/CupoDeLaSesion.php:50` | HMAC con `app.key` para seudónimos y cupos | Mismo patrón |
| `calify-fit-api/app/Filament/Pages/Auth/Ingresar.php:236`, `hefesto-portal/app/Filament/Pages/Auth/Ingresar.php:236`, `hefesto-scaffold/app/Filament/Pages/Auth/Ingresar.php:236`, `recordatorios/app/Filament/Pages/Auth/Ingresar.php:236`, `hefesto-laravel-acceso/src/Filament/Ingresar.php:247` | Clave de límite de intentos = `sha1(strtolower(trim($correo)))` | SHA-1 **sin clave** del correo en Redis: reversible por diccionario para quien lea la caché |
| `hefesto-portal/app/Http/Controllers/Cuenta/RegistroController.php:102`, `Cuenta/IngresoController.php:87`, `Contacto/ContactoController.php:49` | Igual, con `mb_strtolower` | **Tres normalizaciones distintas del correo**: `strtolower(trim())`, `mb_strtolower(trim())` y `mb_strtolower()` sin `trim` (`ContactoController.php:49`) |

No hay ningún hash de RUT en estos repos: el índice ciego de RUT llega nuevo.

No se reemplazan (son firmas de mensajes, otro problema): `CmsWebhookSignature.php:27`, `hefesto-portal/app/Services/N8n/Signer.php:88,109`,
`hefesto-portal/app/Maquetas/FirmaDeVistaPrevia.php:78-80`, y el `sha1` de verificación de correo, que es el de Laravel.

**Vacío detectado**: el núcleo no normaliza correos («la normalización del valor es de quien llama», `nucleo-v6.md` §3). Si el
paquete PHP inventa su propia normalización, nace una regla que Rust y el cliente Wasm no tienen. La normalización de correo
debe entrar primero al crate, con vectores.

## 10. Planes sellados necesarios, en orden

| # | Slug · repo | Tareas (≤ 6) | Depende de |
|---|---|---|---|
| 1 | `nucleo-vectores-canonicos` · `hefesto-scaffold` (`core-rs/`) | 1. Binario `hefesto-vectores` con `generar` y `--check`. 2. `core-rs/vectores/v1/{rut,iva,sale,blind_index}.json` con las trampas de 8.2. 3. Test por crate que lee y ejecuta el JSON. 4. Job en `core-rs.yml`: `--check` e `interop_php.sh` (pendiente de `nucleo-v6.md` §6). 5. Decidir y dejar escrito quién gana en las 5 divergencias de `RutHelper`. 6. Actualizar `nucleo-v6.md` §2.9 | — |
| 2 | `laravel-nucleo-v01` · repo nuevo `hefesto-laravel-nucleo` | 1. Esqueleto, `NucleoServiceProvider`, `config/nucleo.php`, excepciones con código. 2. `Chile\Rut` y regla `RutValido`. 3. `Chile\Iva`, `Breakdown`, `Sale`. 4. `Crypto\BlindIndex`, `KeyRing`, fallo cerrado. 5. Ejecutor `bin/nucleo-vectores`, `MANIFEST.json`, `nucleo:verificar`. 6. CI: Pest, PHPStan 8, PHP 8.4 NTS y 8.5 ZTS | 1 |
| 3 | `paridad-nucleo-ci` · `hefesto-scaffold` | 1. `composer require hefesto/laravel-nucleo`. 2. Job `paridad-nucleo` contra `core-rs/vectores/v1` del mismo commit. 3. Prueba diferencial con semilla fija: binario del núcleo contra PHP. 4. Decidir si el paquete viaja en el árbol base del generador. 5. Documentación | 1, 2 |
| 4 | `rut-una-sola-implementacion` · `hefesto-laravel-shared`, `hefesto-scaffold`, `hefesto-portal`, `hefesto-laravel-centinela` | 1. `Hefesto\Shared\RutHelper` delega en el paquete, con tests de compatibilidad. 2. Eliminar la copia `hefesto-scaffold/app/Helpers/RutHelper.php`. 3. `hefesto-portal/app/Rules/Rut.php` delega y documenta su dialecto. 4. `Centinela::pareceRut` usa `Rut::computeDv`. 5. Versiones y actualización en las apps | 2 |
| 5 | `indice-ciego-adopcion` · `hefesto-scaffold` (núcleo), `recordatorios`, `hefesto-portal`, `hefesto-laravel-mfa`, `hefesto-laravel-acceso` | 1. Normalización de correo en el crate, con vectores, y su espejo PHP. 2. `recordatorios`: columna nueva, doble escritura y relleno en cola. 3. Cambio de lectura y retiro de la columna vieja. 4. `ip_hash` de portal y MFA con clave dedicada y contexto. 5. Claves de límite de intentos con HMAC en vez de `sha1`. 6. Registro de la migración para trazabilidad | 2 |
| 6 | `nucleo-cli-proceso` · `hefesto-scaffold` y paquete. **Solo cuando un sistema Laravel necesite Merkle o DTE** | 1. Crate `hefesto-cli` con el sobre JSON y los códigos de salida de `hefesto-data` (`nucleo-v6.md` §2.7). 2. Build estático con firma en `hefesto-kernel-build`. 3. `Proceso\NucleoCli` (stdin, plazo, sin secretos en `argv`). 4. Operaciones `merkle.*` y `dte.check_totals`. 5. Binario en `hefesto-php-runtime`. 6. Tests de falla: binario ausente, plazo vencido | 1; y validar §3.1 del núcleo antes de DTE |

Mejora menor para el núcleo, fuera de estos planes: `hex()` sin asignaciones en `blind_index.rs:27-33`.

## 11. Lo que no quedó probado

- Octane propiamente tal: se probó FrankenPHP en modo worker con un script propio, que es el runtime que usa Octane.
- AEAD y contraseñas en PHP: evaluados sobre el código y el entorno (AES-256-GCM y Argon2id disponibles), sin prototipo.
- Daemon y Wasm bajo carga con varios hilos; Wasm en la imagen Alpine (no hay binario para musl).
- Extensión y FFI en Alpine se compilaron con Rust 1.96.1, no con el 1.100.0 fijado.
- Cada medición es una sola corrida en un equipo de 72 núcleos compartido con otras sesiones.
- Las 5 divergencias de `RutHelper` salen de 26 entradas de RUT y 8 cuerpos elegidos a mano; puede haber más.
- Limpieza: las tres imágenes Docker de prototipo (`puente-php-proto:*`) se borraron y el daemon de prueba se detuvo. El
  directorio de prototipos ocupa 903 MB, casi todo cachés de `cargo`.
