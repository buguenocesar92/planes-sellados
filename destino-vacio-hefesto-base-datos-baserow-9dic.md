# hefesto-base-datos-baserow — la puerta de «destino vacío» (9-dic-2026)

**Repo:** `personal/mvp/hefesto-base-datos-baserow` · **Rama:** `coolify`
**Commit:** `bc602d1` · **Software:** Baserow 2.4.1 + PostgreSQL

> **Nada de push, PR ni merge**: este carril deja el trabajo local.

## 1. Clase del defecto

**CLASE 2 — atada a la base correcta, pero NO fallaba cerrado.**

`contar_tablas()` convertía la respuesta con `int()` y, si **no era un
número**, devolvía **0**: un `psql` caído, una base inexistente o un error de
permisos se leían como «0 tablas» y la restauración pasaba encima de los
datos existentes. El código de salida de la consulta **no se miraba** (la
función usa `subprocess.run` sin `check`), así que un fallo salía como «la
base ya tiene 0 tablas», que es un mensaje incorrecto.

**Arreglo (común):** la cuenta exige **código de salida 0** y una **respuesta
numérica**; si no se puede determinar, se aborta con **código 5**. El mensaje
distingue «el destino tiene N tablas» de «no se pudo comprobar si el destino
está vacío». La cuenta y la restauración siguen nombrando **la misma** base.

## 2. Ficheros y líneas tocados

| Fichero | Qué cambió |
|---|---|
| `scripts/restore.py` | `contar_tablas()` (línea 112) ahora **exige código de salida 0** (`die(..., 5)`) y **exige una respuesta numérica** (`die(..., 5)`); ya no degrada a 0. La llamada (línea 303) no cambia: la cuenta sigue atada a la base donde se restaura (`DATABASE_NAME`). |
| `tests/stubs/docker` | La rama `-tAc` (la cuenta) puede fallar (`STUB_PSQL_RC`) y puede devolver una respuesta vacía o no numérica (`STUB_PSQL_OUT`). |
| `tests/destino_vacio.bats` | Nuevo, 5 casos. |

## 3. Los casos del test y su resultado

| Caso | Resultado |
|---|---|
| (a) destino **con tablas** → **rechazado** (código 5) | `ok (código 5)` |
| (b) la cuenta **falla** (contenedor caído / base inexistente / error de permisos) → **rechazado**, **no** «destino vacío» | `ok (código 5, mensaje «No se pudo consultar…»)` |
| (c) salida **no numérica** → **rechazado** | `ok (código 5, mensaje «no devolvió un número de tablas»)` |
| (d) destino **realmente vacío** → **se restaura** | `ok (código 0, con informe)` |
| (extra) la cuenta y la restauración van a la **misma** base | `— (la cuenta va atada a `DATABASE_NAME`, la misma base donde se restaura)` |
| (extra) respuesta **vacía** → rechazada, no leída como «0 tablas» | `ok (código 5: una respuesta vacía NO es «0 tablas»)` |

### ROJO comprobado (revirtiendo **solo** `scripts/restore.py` con `git apply -R`)

```
1..5
ok 1 la puerta rechaza con 5 un destino que ya tiene tablas
not ok 2 la puerta aborta con 5 si la cuenta de tablas no se puede hacer
not ok 3 la puerta aborta con 5 si la cuenta de tablas no es un numero
not ok 4 la puerta aborta con 5 si la cuenta de tablas viene vacia
ok 5 un destino vacio se restaura
ROJO_EXIT=1
```

****3 de 5 fallan** (los tres de «fallar cerrado»).**

### VERDE

```
bats tests/destino_vacio.bats   ->   5 ok, 0 fallos   (EXIT=0)
bats tests/*.bats               ->   66 ok, 0 fallos  (EXIT_SUITE=0)
```

## 4. Ensayo

El kit tiene `tests/ensayo-restauracion.sh` (restauración real con Docker): no corre aquí (sin `## Docker permitido`).

## 5. Los tres escáneres, en 0

| Escáner | Resultado |
|---|---|
| `red-team-fuzzer .` | **exit 0 — 0 ALTO, 0 MEDIO** |
| `universal-pattern-detector --with-semgrep .` | **exit 0 — 0 ALTO, 0 MEDIO** |
| `gitleaks detect --source . --no-banner --redact` | **exit 0 — 0 filtraciones** |

## 6. Commit local

```
bc602d1 fix(respaldo): la puerta de destino vacio leia un numero que no era un numero como cero
```

Mensaje en español, con el porqué, **sin atribución a IA**. Nada de push, PR ni merge.

## 7. Lo que este carril NO toca

- `scripts/respaldo_contrato.py` y `scripts/respaldo_firma.py` (los edita el carril de la firma).
- Los ficheros del guard (`tls_destino.sh`, `verificar_base_de_datos.sh`, `coolify-check.sh`, `estado-coolify.sh`): solo invocados.
- El compose y los secretos.

