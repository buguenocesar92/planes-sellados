# Reporte — pos-bitacora-ancla (issue #210)

Rama `feature/pos-bitacora-ancla`, base `7e7e74fb`. Tarea 1 completa: la bitácora encadenada del POS tiene ancla
por tenant y la verificación la contrasta.

## Qué se construyó

| Archivo | Qué hace |
|---|---|
| `presets/modulos/pos/database/migrations/0001_create_pos_bitacora_anclas_table.php` | Tabla `pos_bitacora_anclas`: `tenant_id` (clave primaria, 64), `secuencia`, `hash`, `actualizado_en`. |
| `presets/modulos/pos/src/Seguridad/RupturaDeBitacora.php` | Objeto de valor con el tipo de ruptura (`fila_rota`, `secuencia`, `truncada`, `no_cuadra_con_ancla`, `ancla_invalida`), su índice y su secuencia esperada. |
| `presets/modulos/pos/src/Seguridad/CadenaDeBitacora.php` | Método nuevo `verificarConAncla(iterable $filas, mixed $ancla): ?RupturaDeBitacora`. `hash()`, `primeraRota()` y `CAMPOS` sin cambios: el diff solo agrega líneas. |
| `presets/modulos/pos/src/Seguridad/EscritorDeBitacora.php` | `anexar($tenantId, $fila, $insertar)`: numera y sella la fila con el ancla, bloquea el ancla y lo actualiza comparando con lo que leyó. |
| `presets/modulos/pos/README.md` | Sección «Bitácora encadenada y ancla»: cómo llama POS-1 al escritor desde su transacción, cómo se verifica, de qué depende la serialización real y el límite declarado. |
| `tests/Generador/Modulos/Pos/AnclaDeBitacoraTest.php` | Test de aceptación 1, copiado byte a byte del plan. |
| `tests/Generador/Modulos/Pos/AnclaDeBitacoraConcurrenciaTest.php` | Test de aceptación 2, copiado byte a byte del plan (bloqueo real; se omite en SQLite, corre en el CI con MariaDB). |
| `tests/Pest.php` | **Fuera de la lista de alcance del plan** (ver abajo): registra el PSR-4 del módulo antes de que se carguen los archivos de prueba. |

Sin patrón de diseño nuevo: el plan evaluó que no amerita ninguno (el `callable $insertar` es inyección de
función, no un Strategy) y así quedó.

## Evidencia (`verificacion.txt`)

| # | Comando | Salida |
|---|---|---|
| 1 | Test de aceptación 1, **rojo** (antes del código) | `exit=1` — `DatasetMissing`: la clase `RupturaDeBitacora` todavía no existía |
| 2 | Test de aceptación 1, verde | `exit=0` — 24 tests, 71 aserciones |
| 3 | Test de aceptación 2 (concurrencia) | `exit=0` — se omite en SQLite (motor local) |
| 4 | Tests de bitácora que ya existían | `exit=0` — 22 tests, 41 aserciones |
| 5 | Alcance del diff contra `7e7e74fb` | `exit=1` — el diff tiene un archivo más que el plan (ver abajo) |
| F1 | `pest tests/Generador/Modulos/Pos` | `exit=0` — 147 tests, 488 aserciones |
| F2 | `pint --test presets/modulos/pos tests/Generador/Modulos/Pos` | `exit=0` |
| F3 | `red-team-fuzzer .` | `exit=0` — 0 ALTO, 0 MEDIO (54 archivos analizados) |
| F4 | `universal-pattern-detector --with-semgrep .` | `exit=0` — 0 ALTO, 0 MEDIO, 9 BAJO (25 archivos analizados) |
| — | Test de aceptación 1, **re-verificación post-commit** (último bloque de la Tarea 1) | `exit=0` — 24 tests, 71 aserciones |

PHPStan nivel 8 (el mismo que corre el hook de `pre-commit` sobre los archivos staged) en verde sobre los tres
archivos nuevos; Pint en verde sobre todo el repositorio.

Los warnings que aparecen en la salida de Pest son del `.env` ausente en este worktree
(`file_get_contents(.../.env): Failed to open stream`): son preexistentes y también salen en los tests de POS que
ya existían. No hay ningún fallo.

La compuerta de entrega (`comprobar-entrega.sh`) deja **un** motivo: el comando 5 en rojo, que es la desviación
documentada abajo. Todo lo demás de la compuerta pasa: no hay verificaciones interrumpidas, los dos escáneres
salieron con 0 y no queda nada sin commitear.

## Desviaciones del plan (detalle en `bloqueo.md`)

1. **`tests/Pest.php` está en el diff y la lista de alcance del plan no lo permite.** El test de aceptación
   referencia constantes de clases del módulo en un `->with([...])`, o sea al **cargar** el archivo de prueba;
   el PSR-4 del módulo se registraba en el `beforeEach` (tiempo de ejecución), o sea demasiado tarde. Con tres
   líneas en `tests/Pest.php` (el archivo que Pest carga antes que cualquier test) el test corre sin tocarlo.
   Es el único arreglo posible dentro del repositorio: `base_path()` no existe al cargar los archivos de prueba,
   y `composer.json` y `vendor/` están fuera de alcance. Es el mismo patrón que aplicó el plan de conciliación
   (`0d60f6ef`) por el mismo motivo.
2. **La cadena se verifica antes que la secuencia.** La prosa del plan enumera la regla de secuencia antes que
   la de cadena, pero su propio test de aceptación exige `FILA_ROTA` (y no `SECUENCIA`) para la fila reordenada.
   Se cumple el test, que el plan declara byte a byte.

## Hallazgos del escáner de patrones que no se siguen

Los 9 BAJO de `universal-pattern-detector`: 7 son preexistentes (`RolCaja`, `CuadraturaDeOrigen`,
`InformeDeOrigen`, `LectorPosStores`, `TotalesDeVenta`) y 2 son de este carril: `verificarConAncla` (69 líneas) y
`anexar` (70 líneas), ambos sobre el umbral heurístico de 50. No se sigue la sugerencia de extraer a un
Command: el plan evaluó que este carril no amerita patrón, y los dos métodos son la lista ordenada de reglas que
el plan describe. Salida 0, sin hallazgos altos ni medios.

## Lo que no está verificado acá

- El bloqueo real de fila (`AnclaDeBitacoraConcurrenciaTest`) no se probó localmente: SQLite no lo tiene y el
  motor del CI es MariaDB. Queda para el CI del PR.
- La publicación del ancla fuera de la base (outbox → almacenamiento de solo anexar o sello de tiempo externo)
  sigue fuera de alcance, declarado como límite en el README del módulo.

## Commits

- `ce70b736 fix(test): el PSR-4 del módulo POS se registra antes de cargar los archivos de prueba`
- `bad5e331 feat(pos): la bitácora encadenada se ancla por tenant y la verificación la contrasta`

Nada quedó sin commitear: `git diff --name-only HEAD` está vacío.
