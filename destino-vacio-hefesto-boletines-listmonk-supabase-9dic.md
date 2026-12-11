# hefesto-boletines-listmonk-supabase — la puerta de «destino vacío» (9-dic-2026)

**Repo:** `personal/mvp/hefesto-boletines-listmonk-supabase` · **Rama:** `feature/minimax-guard-tls-canonico`
**Commit:** `457960c` · **Software:** listmonk 6.2.0 + PostgreSQL (Supabase)

> **Nada de push, PR ni merge**: este carril deja el trabajo local.

## 1. Clase del defecto

**CLASE 2 — atada a la base correcta, pero NO fallaba cerrado.**

La cuenta se hacía con `psql` **sin** mirar el código de salida ni exigir una
respuesta numérica: un `psql` caído (contenedor parado, base inexistente) se
leía como «0 tablas» y la restauración pasaba encima de los datos existentes.
El rechazo por destino ocupado salía con **código 1** en vez del 5 documentado.

Peor: el **modo de prueba** del kit (`HEFESTO_KIT_TEST=1`) restauraba sobre un
directorio local **sin pasar por la puerta**: en ese modo no había puerta
ninguna, y por eso la puerta tampoco estaba probada.

**Arreglo (común):** la cuenta exige **código de salida 0** y una **respuesta
numérica**; si no se puede determinar, se aborta con **código 5**. El mensaje
distingue «el destino tiene N tablas» de «no se pudo comprobar si el destino
está vacío». La cuenta y la restauración siguen nombrando **la misma** base.

## 2. Ficheros y líneas tocados

| Fichero | Qué cambió |
|---|---|
| `scripts/restore.py` | Nueva función `cuenta_tablas()` (línea 39): exige código de salida 0 y una respuesta numérica, y aborta con `RespaldoError(..., 5)` si no se puede determinar. La cuenta (línea 91) va atada a la base del kit (`--dbname="$PGDATABASE"`), la misma donde escribe el `pg_restore`. El rechazo por destino ocupado sale con **código 5**. El **modo de prueba** (líneas 77-78) ahora solo se usa si se nombra el destino (`TEST_RESTORE_DESTINO`); por defecto la restauración va por su cuenta, con la puerta delante. |
| `tests/stubs/docker` | Resuelve la base de la orden (`--dbname`, con `$PGDATABASE` resuelto como lo resolvería el contenedor), responde distinto por base, puede simular un `psql` caído (`STUB_PSQL_RC`) y anota la base consultada y la base donde se restaura. `ps` respeta `STUB_RUNNING`. |
| `tests/destino_vacio.bats` | Nuevo, 5 casos: la puerta se ejercita por la **vía real** (sin `TEST_RESTORE_DESTINO`). |

## 3. Los casos del test y su resultado

| Caso | Resultado |
|---|---|
| (a) destino **con tablas** → **rechazado** (código 5) | `ok (código 5, base consultada = `postgres`)` |
| (b) la cuenta **falla** (contenedor caído / base inexistente / error de permisos) → **rechazado**, **no** «destino vacío» | `ok (código 5, mensaje «No se pudo consultar…»)` |
| (c) salida **no numérica** → **rechazado** | `ok (código 5, mensaje «no devolvió un número de tablas»)` |
| (d) destino **realmente vacío** → **se restaura** | `ok (código 0)` |
| (extra) la cuenta y la restauración van a la **misma** base | `ok (psql y pg_restore: `postgres` en los dos)` |
| (extra) respuesta **vacía** → rechazada, no leída como «0 tablas» | `— (ya cubierto por el caso de la cuenta que falla)` |

### ROJO comprobado (revirtiendo **solo** `scripts/restore.py` con `git apply -R`)

```
1..5
not ok 1 la puerta mira la base donde restaura el kit
not ok 2 la puerta rechaza con 5 un destino que ya tiene tablas
not ok 3 la puerta aborta con 5 si la cuenta de tablas no se puede hacer
not ok 4 la puerta aborta con 5 si la cuenta de tablas no es un numero
not ok 5 la restauracion escribe en la misma base que mira la puerta
ROJO_EXIT=1
```

****5 de 5 fallan.****

### VERDE

```
bats tests/destino_vacio.bats   ->   5 ok, 0 fallos   (EXIT=0)
bats tests/*.bats               -> 132 ok, 0 fallos  (EXIT_SUITE=0)
```

## 4. Ensayo

El kit tiene `tests/ensayo-restauracion.sh` (restauración real con Docker): no corre aquí (sin `## Docker permitido`). La prueba de la puerta es la del stub, que responde distinto por base.

## 5. Los tres escáneres, en 0

| Escáner | Resultado |
|---|---|
| `red-team-fuzzer .` | **exit 0 — 0 ALTO, 0 MEDIO** |
| `universal-pattern-detector --with-semgrep .` | **exit 0 — 0 ALTO, 0 MEDIO** |
| `gitleaks detect --source . --no-banner --redact` | **exit 0 — 0 filtraciones** |

## 6. Commit local

```
457960c fix(respaldo): la puerta de destino vacio no fallaba cerrado
```

Mensaje en español, con el porqué, **sin atribución a IA**. Nada de push, PR ni merge.

## 7. Lo que este carril NO toca

- `scripts/respaldo_contrato.py` y `scripts/respaldo_firma.py` (los edita el carril de la firma).
- Los ficheros del guard (`tls_destino.sh`, `verificar_base_de_datos.sh`, `coolify-check.sh`, `estado-coolify.sh`): solo invocados.
- El compose y los secretos.

