# hefesto-biblioteca-linkding-supabase — la puerta de «destino vacío» (9-dic-2026)

**Repo:** `personal/mvp/hefesto-biblioteca-linkding-supabase` · **Rama:** `coolify`
**Commit:** `5cbcd4f` · **Software:** Linkding 1.47.0 + PostgreSQL (Supabase)

> **Nada de push, PR ni merge**: este carril deja el trabajo local.

## 1. Clase del defecto

**CLASE 1 — la cuenta NO estaba atada a la base donde se restaura.**

La puerta contaba las tablas con `psql` **sin `--dbname`**: el cliente usaba la
base por defecto del contenedor (`PGDATABASE` = `${DB_NAME:-postgres}` del
compose), mientras el `pg_restore` escribía en el **literal** `postgres`
(`--dbname=postgres`). Si `DB_NAME` ≠ `postgres`, se contaba una base y se
restauraba en otra: la puerta podía dejar pasar un destino lleno de datos.

Aparte, la puerta **fallaba abierta**: `dc(...)` usaba `check=True` sin mirar el
código de salida (un `psql` caído → `CalledProcessError` sin traducir, salida 1
en vez de 5) y no exigía que la respuesta fuera un número.

**Arreglo:** la base de destino se resuelve desde el propio servicio `dbtools`
(`PGDATABASE`) y se usa **el mismo** nombre en la cuenta y en la restauración;
se exige código de salida 0 y una respuesta numérica; si la base no se puede
determinar, se aborta con código 5.

## 2. Ficheros y líneas tocados

| Fichero | Qué cambió |
|---|---|
| `scripts/restore_db.py` | Nuevas funciones `base_destino()` (línea 30: resuelve `PGDATABASE` del servicio `dbtools` con `printenv`) y `cuenta_tablas(base)` (línea 52: comprueba el código de salida, exige entero, aborta con `RespaldoError(..., 5)`). La puerta (líneas 87-88) y el `pg_restore` usan **el mismo** `--dbname=<base>`. Ya no queda el literal `postgres`. |
| `tests/stubs/docker` | El stub resuelve `--dbname`, responde distinto por base (`STUB_PSQL_TABLAS_<BASE>`), puede simular un `psql` caído (`STUB_PSQL_RC`) y expone `PGDATABASE` (`STUB_PGDATABASE`). Anota la base consultada (`STUB_PSQL_DB_FILE`) y la base donde se restaura (`STUB_PGRESTORE_DB_FILE`). |
| `tests/destino_vacio.bats` | Nuevo, 8 casos. |

## 3. Los casos del test y su resultado

| Caso | Resultado |
|---|---|
| (a) destino **con tablas** → **rechazado** (código 5) y **atado a la base correcta** | `ok (base consultada = `postgres`)` |
| (b) la cuenta **falla** (contenedor caído / base inexistente / error de permisos) → **rechazado**, **no** «destino vacío» | `ok (código 5, mensaje «No se pudo consultar…»)` |
| (c) salida **no numérica** → **rechazado** | `ok (código 5, mensaje «no devolvió un número de tablas»)` |
| (d) destino **realmente vacío** → **se restaura** | `ok (código 0)` |
| (extra 1) base por defecto **con** tablas, base de destino vacía → decide la de destino | `ok (código 0)` |
| (extra 2) base por defecto vacía, base de destino **con** tablas → rechaza | `ok (código 5)` |
| (extra 3) la restauración escribe en la **misma** base que mira la puerta | `ok (psql y pg_restore: `postgres` en los dos)` |
| (extra 4) base de destino **indeterminable** → aborta con 5 | `ok (código 5)` |

### ROJO comprobado (revirtiendo **solo** `scripts/restore_db.py` con `git apply -R`)

```
1..8
not ok 1 la puerta mira la base de destino y no la base por defecto del contenedor
not ok 2 la puerta rechaza con 5 un destino que ya tiene tablas
not ok 3 la puerta aborta con 5 si la cuenta de tablas no se puede hacer
not ok 4 la puerta aborta con 5 si la cuenta de tablas no es un numero
not ok 5 la puerta decide por la base de destino, no por la base por defecto
not ok 6 la puerta rechaza con 5 si la base de destino tiene tablas aunque la por defecto este vacia
not ok 7 la restauracion escribe en la misma base que mira la puerta
not ok 8 la puerta aborta con 5 si la base de destino no se puede determinar
ROJO_EXIT=1
```

****8 de 8 fallan.** Con el código anterior la puerta miraba otra base (1, 5, 6, 7) y fallaba abierta o con el mensaje equivocado (2, 3, 4, 8).**

### VERDE

```
bats tests/destino_vacio.bats   ->   8 ok, 0 fallos   (EXIT=0)
bats tests/*.bats               ->   26 ok, 0 fallos  (EXIT_SUITE=0)
```

## 4. Ensayo

El kit no tiene ensayo propio con Docker: la prueba de que la puerta decide bien es la del stub, que responde distinto por base (exactamente la condición que fallaba). El ensayo real necesita Docker y no corre aquí (sin `## Docker permitido`).

## 5. Los tres escáneres, en 0

| Escáner | Resultado |
|---|---|
| `red-team-fuzzer .` | **exit 0 — 0 ALTO, 0 MEDIO** |
| `universal-pattern-detector --with-semgrep .` | **exit 0 — 0 ALTO, 0 MEDIO** |
| `gitleaks detect --source . --no-banner --redact` | **exit 0 — 0 filtraciones** |

## 6. Commit local

```
5cbcd4f fix(respaldo): la puerta de destino vacio miraba la base equivocada y fallaba abierta
```

Mensaje en español, con el porqué, **sin atribución a IA**. Nada de push, PR ni merge.

## 7. Lo que este carril NO toca

- `scripts/respaldo_contrato.py` y `scripts/respaldo_firma.py` (los edita el carril de la firma).
- Los ficheros del guard (`tls_destino.sh`, `verificar_base_de_datos.sh`, `coolify-check.sh`, `estado-coolify.sh`): solo invocados.
- El compose y los secretos.

