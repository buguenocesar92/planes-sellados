# hefesto-inventario-homebox-supabase — la puerta de «destino vacío» (9-dic-2026)

**Repo:** `personal/mvp/hefesto-inventario-homebox-supabase` · **Rama:** `plan/w3-kits-odoo-a-hefesto-inventario-homebox-supabase`
**Commit:** `3d5bb83` · **Software:** Homebox 0.26.2 + PostgreSQL (Supabase)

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
| `scripts/restore.py` | Nuevas funciones `base_destino()` (línea 10) y `cuenta_tablas(base)` (línea 26), escritas en el estilo compacto del kit; la puerta (líneas 50-51) y el `pg_restore` usan **el mismo** `--dbname=<base>`. El rechazo por destino ocupado sale con **código 5**. No se toca `scripts/common.py` (lo edita otro carril). |
| `tests/stubs/docker` | **Nuevo**: el kit no tenía stub de docker, así que sus pruebas no ejercitaban la restauración. El stub resuelve `--dbname`, responde distinto por base, puede simular un `psql` caído, expone `PGDATABASE` y lleva el estado de los servicios detenidos (`STUB_STATE_FILE`). |
| `tests/destino_vacio.bats` | Nuevo, 8 casos. El respaldo se construye con el propio `scripts/backup.py` sobre una **copia** del repo en un temporal (así el test no depende del formato del manifiesto). |

## 3. Los casos del test y su resultado

| Caso | Resultado |
|---|---|
| (a) destino **con tablas** → **rechazado** (código 5) y **atado a la base correcta** | `ok (base consultada = `postgres`)` |
| (b) la cuenta **falla** (contenedor caído / base inexistente / error de permisos) → **rechazado**, **no** «destino vacío» | `ok (código 5)` |
| (c) salida **no numérica** → **rechazado** | `ok (código 5)` |
| (d) destino **realmente vacío** → **se restaura** | `ok (código 0)` |
| (extra 1) base por defecto **con** tablas, base de destino vacía → decide la de destino | `ok (código 0)` |
| (extra 2) base por defecto vacía, base de destino **con** tablas → rechaza | `ok (código 5)` |
| (extra 3) la restauración escribe en la **misma** base que mira la puerta | `ok (psql y pg_restore: `postgres` en los dos)` |
| (extra 4) base de destino **indeterminable** → aborta con 5 | `ok (código 5)` |

### ROJO comprobado (revirtiendo **solo** `scripts/restore.py` con `git apply -R`)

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

****8 de 8 fallan.****

### VERDE

```
bats tests/destino_vacio.bats   ->   8 ok, 0 fallos   (EXIT=0)
bats tests/*.bats               ->   31 ok, 0 fallos  (EXIT_SUITE=0)
```

## 4. Ensayo

El kit no tiene ensayo real de restauración con Docker. La prueba de la puerta es la del stub.

## 5. Los tres escáneres, en 0

| Escáner | Resultado |
|---|---|
| `red-team-fuzzer .` | **exit 0 — 0 ALTO, 0 MEDIO** |
| `universal-pattern-detector --with-semgrep .` | **exit 0 — 0 ALTO, 0 MEDIO** |
| `gitleaks detect --source . --no-banner --redact` | **exit 0 — 0 filtraciones** |

## 6. Commit local

```
3d5bb83 fix(respaldo): la puerta de destino vacio miraba la base equivocada y fallaba abierta
```

Mensaje en español, con el porqué, **sin atribución a IA**. Nada de push, PR ni merge.

## 7. Lo que este carril NO toca

- `scripts/respaldo_contrato.py` y `scripts/respaldo_firma.py` (los edita el carril de la firma).
- Los ficheros del guard (`tls_destino.sh`, `verificar_base_de_datos.sh`, `coolify-check.sh`, `estado-coolify.sh`): solo invocados.
- El compose y los secretos.

> **Coordinación:** el repo tenía cambios sin commitear de otro carril (compose, `scripts/common.py`,
> `scripts/backup.py`, `tests/`). El commit de este carril lleva `--only` y solo sus tres rutas: lo ajeno
> sigue sin commitear y en su sitio.
