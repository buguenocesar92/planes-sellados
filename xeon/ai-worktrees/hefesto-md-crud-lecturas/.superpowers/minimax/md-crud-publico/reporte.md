# Reporte — md-crud-publico

## Tarea 1 — `publicWritable` abre solo el alta

### Test ajustado (autorizado por el plan)

- `data-py/tests/test_hefesto_crud_seguridad.py::test_cuerpo_sobre_el_tope_es_413`: el router
  pasa a montarse con `auth_dep=allow` (además de `owner_of=dueno`). El lote ahora exige
  autenticación siempre, así que sin `auth_dep` la respuesta sería `401 auth_required` y el
  test dejaría de probar el `413 payload_too_large` del cuerpo. Con `auth_dep` entregada, el
  413 del lote sigue igual. Ninguna aserción del test cambió.

El resto de la suite no necesitó ajustes: los tests que ya escriben de forma anónima usan
manifiestos sin `publicWritable` (`remate_cierre`, `onboarding_hogar`) o entregan `auth_dep`
(`test_hefesto_crud_router.py`, `test_hefesto_crud_cifrados.py`,
`test_hefesto_crud_batch_paridad.py`, `test_hefesto_crud_acceso.py`,
`test_hefesto_crud_dueno.py`).

### El diccionario `FICHA` del test nuevo

`FICHA` se copió tal cual del plan y valida contra `schemas/modulos/ficha_comercio.ui.schema.json`
sin cambios: `rut` con `rut_mod11`, `sku` con el patrón `^[A-Z]{3}-[0-9]{4}$`, `categoria`
en la lista `panaderia`/`verduleria`/`almacen`, `abre_en`/`cierra_en` con `after_field` y
`despacho` en `False` (sin `radio_km`, que solo es obligatorio si `despacho` es `true`).
No hubo que ajustarlo.

### Rojo y verde

- Rojo (antes del cambio en `factory.py`): fallan exactamente los tres tests que anticipa el
  plan — `test_anonimo_no_edita_ni_borra_registros_publicos` (200 en vez de 401),
  `test_anonimo_no_carga_lotes_en_manifiesto_publico` (200 en vez de 401) y
  `test_lote_anonimo_gigante_da_401_antes_que_413` (413 en vez de 401).
- Verde: suite completa de `data-py` en verde tras el cambio.

### Nota de implementación

`_write_dependencies` recibe ahora `allow_public`. La lista de dependencias del alta
(`POST /`) se construye con `allow_public=True` y la del resto de escrituras
(`PATCH /{id}`, `DELETE /{id}`, `POST /batch-ingest`) con `allow_public=False`. El orden
—autenticación, step-up, tope de cuerpo— se mantiene en las cuatro, y por eso una petición
anónima al lote con cuerpo gigante responde `401` y no `413`: la autenticación se resuelve
antes que el tope de cuerpo, y `owner_of` no llega a llamarse.

## Tarea 2 — README

- `data-py/README.md`, tabla de parámetros: la fila de `auth_dep` ahora dice que el
  `401 auth_required` alcanza a toda lectura (salvo `public_read=True`) y a toda escritura
  «salvo el alta individual (`POST /`) de un manifiesto con `security.publicWritable: true`».
- `data-py/README.md`, párrafo «El dueño sale de la sesión, nunca del request»: `owner_of`
  recibe `None` «y solo en el alta individual»; `PATCH /{id}`, `DELETE /{id}` y
  `POST /batch-ingest` exigen `auth_dep` siempre (`401 auth_required` si falta) y no llegan
  a llamarla.

Una frase en cada lugar, como pedía el plan. Ningún test se adjustsó ni se borró: el README
no tiene test propio más allá de `test_readme_crud.py`, que sigue en verde.

## Verificaciones

| Tarea | Comando | Salida |
|---|---|---|
| 1 (rojo) | `cd data-py && uv run pytest tests/test_hefesto_crud_publico.py -q` | 1 (fallan los tres tests previstos) |
| 1 | `cd data-py && uv run pytest -q` | 0 |
| 2 | `cd data-py && uv run pytest tests/test_readme_crud.py -q && grep -q "batch-ingest" README.md` | 0 |
| final | `cd data-py && uv run pytest -q && uv run ruff check . && uv run ruff format --check . && uv run mypy src` | 0 |
| final | `red-team-fuzzer .` | 0 (0 alto, 0 medio; 11 archivos del diff) |
| final | `universal-pattern-detector --with-semgrep .` | 0 (0 alto, 0 medio, 9 bajo preexistentes) |

Los 9 hallazgos bajos del detector de patrones son de estructura (`Clase Diosa` en
`factory.py`, `Método Extenso` en `list_records` y `build_crud_router`, `Lista Larga de
Parámetros` en `_model`, `build_crud_router`, `list`): ya estaban antes de este cambio y son
ajenos al alcance del plan.

## Commits

- `740c03f` — `fix(hefesto-crud): publicWritable abre solo el alta, no editar, borrar ni el lote`
- `8e932fe` — `docs(data-py): el README precisa que publicWritable abre solo el alta`

Sin push ni merge: el plan dice que el CI de Hefesto está en pausa.

