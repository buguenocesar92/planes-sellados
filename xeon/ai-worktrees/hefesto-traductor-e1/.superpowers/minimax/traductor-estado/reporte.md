# Reporte — traductor-estado (carril 4b)

Base del carril: `e2e8deab` (`base-carril.txt`). Un commit por tarea, sin push.

## Tareas

1. **`vistos` en la forma observada** (`nucleo.py`): `informe["vistos"]` con las clases ordenadas de cada campo
   de `campos`. Fixture `tests/Generador/fixtures/traductor/estado/tienda/` regenerada con `traducir-observar` y
   con `dorados.jsonl` copiado. Doc en `forma-observada.md`.
2. **`FormaDeEstado` y `ErrorDeForma`** (`generador/Traductor/Estado/`). Tests `apoyo.php` y
   `FormaDeEstadoTest.php` copiados tal cual del plan.
3. **Runtime** `Canon`, `Cargador`, `Proyector`, `ErrorDeEstado` (`generador/Traductor/Estado/Runtime/`) y
   `EstadoEmitter` (`generador/Traductor/Emisor/`). `EstadoTest.php` copiado tal cual.
4. **Medición sobre el POS** (`EstadoPosTest.php`), `docs/traductor/estado.md` y cifra en `docs/traductor/README.md`.

## Medición del POS

Forma observada regenerada (190 dorados: 170 operaciones, 20 consultas). `medicion-estado.json`:

- Estados distintos: **63**; ida y vuelta con canon idéntico: **63**; fallidos: **0** (ningún código).
- `sinOriginal()` del POS: **vacío**.
- Políticas de nulos del POS (campos no sintéticos): 89 `prohibido`, 9 `omitir`, 2 `null`, 0 `ambiguo`.

## Desviaciones y observaciones

- `test_observar_vistos.py`: `ruff format` partió la última aserción del primer test en tres líneas (lo exige
  `ruff format --check .`; el plan lo permite). Por eso hay en `verificacion.txt` un `ruff check .` y un
  `ruff format --check .` con salida 1, repetidos letra por letra en verde.
- El worktree no tiene `.env`: cada test de Pest muestra un *warning* de `phpdotenv` (`file_get_contents(.env)`).
  No es un fallo (salida 0) y no se creó el `.env` (no se leen ni se tocan archivos de secretos).
- Decisiones no escritas en el plan, tomadas por el mínimo:
  - Una entidad `objeto` sin su clave en el estado no carga fila (tabla vacía) y el proyector no la emite.
  - Una `coleccion` con clave sintética (no ocurre en «tienda» ni en el POS) usa la posición + 1 como clave.
  - Un valor no texto en un `enum` es `tipo_invalido`; un texto fuera del mapa es `enum_desconocido`.
  - El cargador vacía las tablas en orden inverso al del esquema e inserta en el orden del esquema; no ordena por
    claves foráneas (el POS no las necesitó en sqlite).
  - `datetime` además del formato comprueba que la fecha exista (`instante_invalido`).
- La medición es sobre sqlite en memoria; no se probó contra MariaDB (allí `decimal` vuelve como texto, caso que
  el proyector maneja pero sin test).

## Cierre (tarea 4)

| Verificación | Resultado |
|---|---|
| `pest tests/Generador/Traductor` | 0 fallos (1766 aserciones) |
| `pest --testsuite=Generador` | **salida 1**: 1 fallo ajeno al carril (ver `bloqueo.md`) |
| PHPStan nivel 8 completo | sin errores |
| `pint --test` | en verde |
| `pytest` de data-py | 1351 pasan, 15 omitidos |
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 162 BAJO; archivos nuevos uno a uno: 0 ALTO/MEDIO |
| Sin `CARGA_*`, sin atribución, dentro del alcance, árbol limpio | en verde |

**Pendiente**: `ImportadorNoViajaAProyectosTest` falla por `test_observar_modulo.py` y `test_observar_cli.py`
(carril 3b, anteriores a la base), que mencionan `hefesto_data.importer` fuera de `data-py/tests/importer`. Están
fuera del alcance de este plan; no se corrigieron y el comando no se repitió en verde.

## Ronda 2

Commit `40e36183` — `test(traductor): los tests de la forma observada no mencionan al importador`. Solo dos archivos:

- `data-py/tests/traductor/test_observar_modulo.py`: `test_no_modifica_sus_argumentos_y_el_modulo_refinado_es_valido`
  recibe `tmp_path`, escribe `modulo.ir.json` con `serializar` y valida `salida.sistema` con
  `contract_errors("sistema-ir-v1", …, tmp_path)`, tal cual el plan. Imports añadidos: `from pathlib import Path` y
  `from hefesto_data.traductor.lector.ensamblar import serializar`. Ya no importa `hefesto_data.importer`.
- `data-py/tests/traductor/test_observar_cli.py`: sale `"hefesto_data.importer.scanner"` de la tupla de prohibidos.

| Verificación | Resultado |
|---|---|
| `pytest tests/traductor` (tarea 1) | 471 pasan, 15 omitidos |
| `ruff check .` / `ruff format --check .` (tarea 1) | en verde |
| `pest --testsuite=Generador` (tarea 4) | **salida 0** (9525 aserciones; los *warnings* son del `.env` ausente) |
| `pytest` completo de data-py | 1351 pasan, 15 omitidos |
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 162 BAJO (los mismos de la ronda 1) |
| `CARGA_*`, atribución, alcance (comando nuevo `dentro-del-alcance-ronda2`), árbol limpio | en verde |

El pendiente de la ronda 1 (`ImportadorNoViajaAProyectosTest`) queda resuelto. El comando de alcance antiguo
(`dentro-del-alcance`) no se repitió: ya no admite los dos archivos y el plan lo reemplaza por el nuevo. No hay
`bloqueo.md` abierto.
