# Reporte — f2-req-exportar (`requerimientos:exportar` con huella y firma verificadas)

Rama `feature/fabrica-f2-req-exportar`, base `8182239` (plan `docs(f2): plan de requerimientos:exportar`).
Plan: `.superpowers/minimax/f2-req-exportar/plan.md`. Evidencia: `verificacion.txt`.

## Qué se construyó

El módulo `presets/modulos/requerimientos` gana el comando
`php artisan requerimientos:exportar REQ-AAAA-NNNN --salida=<dir> [--tenant=<id>]`, que escribe
`requerimiento.json` y `requerimiento.comprobante.json`: la única entrada de `scaffold mvp` (F3).
El comando verifica la huella SHA-256 del sello y la firma Ed25519 contra las claves públicas
publicadas **antes** de tocar el disco, y escribe de forma atómica y exclusiva.

| Tarea | Qué quedó | Commit |
|---|---|---|
| 1 | `ExportacionRechazada`, `ClavesPublicas`, `VerificadorDeExportado`, `config/requerimientos-claves.json` (vacío) | `a6d6eb2` |
| 2 | `Consola/ExportarRequerimiento`, `Exportacion/FirmaDeExportacion`, `Exportacion/ExportadorDeRequerimiento`, bloque `exportacion` de la configuración, registro en el provider | `de65185` |
| 3 | `Exportacion/SalidaSegura`: ruta validada (absoluta, sin `..`, sin enlaces, nunca sobrescribe) y publicación atómica con `link()` sobre un directorio de preparación | `dacc239` |
| 4 | Sección `## Exportación para la fábrica de MVP` del README del módulo | `52dbe56` |
| — | Refactor del verificador: `forma()` partida en `formaRequerimiento()` y `formaComprobante()` | `96592c6` |
| 1 | Corrección: `kids()` devuelve los kids numéricos como cadena | `4791161` |
| 3 | Corrección: la salida creada por el comando se borra si la escritura falla | `f782ac9` |
| 4 | Corrección: el comando documentado para la clave pública lee la semilla del `.env` | `08d4521` |

Los cinco archivos de test se transcribieron **literalmente** del plan (se extrajeron con `sed` del
propio `plan.md`, sin reescritura) y no se modificaron.

## Verificaciones (todas con `verificar.sh`)

| Tarea | Rojo | Verde | Otras |
|---|---|---|---|
| 1 | test inexistente (exit 2) | Pest `Exportacion` (exit 0) | PHPStan nivel 8 `[OK] No errors` |
| 2 | comando inexistente (exit 2) | Pest `Exportacion` (exit 0) | PHPStan `[OK] No errors`; suite del módulo 322 pasan + 4 saltados |
| 3 | rutas inseguras aceptadas (exit 2) | Pest `Exportacion` (exit 0) | PHPStan `[OK] No errors` |
| 4 | README sin la sección (exit 1) | Pest `Exportacion` (exit 0) | — |
| final | — | suite del módulo **349 pasan + 4 saltados** (1773 aserciones) | PHPStan `[OK] No errors`; Pint `passed`; `red-team-fuzzer` exit 0 (0 ALTO, 0 MEDIO); `universal-pattern-detector --with-semgrep` exit 0 (0 ALTO, 0 MEDIO, 17 BAJO) |

La compuerta de entrega (`comprobar-entrega.sh`) pasa con exit 0: cada tarea con su bloque verde, los
dos escáneres en 0 y nada sin commitear.

## Ronda de corrección (revisión 1: CAMBIOS)

La revisión pidió tres cambios; los tres están hechos y verificados.

| Hallazgo | Corrección | Evidencia |
|---|---|---|
| Un fallo de escritura dejaba el directorio de salida creado: el `rmdir` corría antes de borrar el directorio de preparación, así que fallaba en silencio | `SalidaSegura::escribir()` borra la preparación **antes** de quitar la salida | Reproducción con `ulimit -f 1` (escritura que falla): la versión de HEAD dejaba `salida_existe=SI` (vacía), la corregida deja `salida_existe=NO` |
| El comando documentado para obtener la clave pública leía la semilla de `getenv()`, pero la semilla vive solo en el `.env`: `base64_decode` devolvía vacío y `sodium` lanzaba | El comando del README lee la última aparición de `REQUERIMIENTOS_EXPORTACION_CLAVE_PRIVADA` en el `.env`, no imprime la semilla y sale con 1 si falta o no es válida | Probado en un `.env` con dos apariciones: devuelve la clave pública de la última; sin `.env`, error y exit 1 |
| `kids()` no cumplía `list<string>`: un kid numérico (`"2026"`) queda como clave entera del arreglo | `kids()` devuelve `array_map('strval', array_keys(...))` | Probado: con un kid `"2026"`, `kids()` devuelve `string` y `clave("2026")` sigue resolviendo |

Verificaciones repetidas en serie después de los cambios (todas con `verificar.sh`, exit 0):

| Tarea | Comando | Resultado |
|---|---|---|
| 3 | Pest `tests/Generador/Modulos/Requerimientos/Exportacion` | 107 pasan (472 aserciones) |
| 3 | PHPStan nivel 8 del módulo | `[OK] No errors` |
| final | suite del módulo | 349 pasan + 4 saltados (1773 aserciones) |
| final | PHPStan nivel 8 del módulo | `[OK] No errors` |
| final | Pint `--test` | `passed` |
| final | `red-team-fuzzer .` | exit 0 (0 ALTO, 0 MEDIO) |
| final | `universal-pattern-detector --with-semgrep .` | exit 0 (0 ALTO, 0 MEDIO, 17 BAJO) |

Los cinco archivos de test del plan **no se tocaron**: el defecto de la limpieza tras un fallo de
escritura no lo cubre ninguno de ellos (el de permisos `0500` usa un directorio preexistente), y el
plan no permite agregar tests; la evidencia del arreglo es la reproducción directa de la clase.

## Decisiones y desvíos

- **Sin patrón de diseño**, como decidió el arquitecto: el comando es lineal y el verificador son
  clases chicas con una responsabilidad cada una. No se introdujeron Strategy, Template Method ni
  Chain of Responsibility.
- **Ed25519 con clave propia de exportación**, no la HMAC del portal (que es simétrica y no sirve
  para «claves públicas»). `FirmaDeComprobante`, `ComprobanteController`, `routes/` y el OpenAPI no
  se tocaron.
- **Un BAJO del escáner de patrones queda anotado y no se sigue**: `universal-pattern-detector`
  señala `Consola/ExportarRequerimiento.php:95` («la llamada `json` recibe un array asociativo de 4
  entradas sin tipar»). Es la forma del sobre del comprobante (`comprobante`, `alg`, `kid`, `firma`),
  no una lista de parámetros: un falso positivo de la heurística, y contradice la decisión del
  arquitecto de no introducir un patrón. Los otros 16 BAJO son de código preexistente del módulo.
- **Un método largo que sí se corrigió**: el verificador tenía un `verificar()` de 81 líneas. Se partió
  en `formaRequerimiento()` / `formaComprobante()` + `comprobarCorrespondencia()`, con el orden de las
  comprobaciones (forma → kid → firma → huella → correspondencia) explícito en el método. Sin cambio de
  comportamiento: los 87 assertions de la Tarea 1 siguen verdes.
- **Limpieza de un resto de la corrida roja**: la corrida roja de la Tarea 3 (cuando el comando aún
  aceptaba rutas relativas) dejó un directorio `f2-salida-relativa/` en la raíz del worktree. Se borró
  a mano; el árbol quedó limpio y `git status --short` no muestra nada.
- **Dos correcciones que hizo falta el hook de Pint**: el `use` de `ExportarRequerimiento` en el
  provider y el de `SalidaSegura` en el comando se quitaron al agregarlos antes de su uso (el hook
  borra imports que aún no se usan). Se re-agregaron en la misma edición que los usa.

## Lo que queda fuera de este carril

Como dice el plan: `GET /api/requerimientos/v1/claves` (publicar las claves por HTTP), `scaffold mvp`
(F3), la firma HMAC del comprobante del portal, migraciones, modelos, rutas, vistas y OpenAPI. Nada
de `entidad: muni`.

Mientras no se publique una clave pública en `config/requerimientos-claves.json`, **toda exportación
falla cerrada** con `kid_desconocido`: es el comportamiento previsto, no un defecto.
