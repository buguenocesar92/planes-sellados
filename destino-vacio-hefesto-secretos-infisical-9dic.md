# hefesto-secretos-infisical — la puerta de «destino vacío» (9-dic-2026)

**Repo:** `personal/mvp/hefesto-secretos-infisical` · **Rama:** `feature/minimax-infisical-kit-20261209`
**Commit:** `dbbbc9b` · **Software:** Infisical + PostgreSQL + Redis

> **Nada de push, PR ni merge**: este carril deja el trabajo local.

## 1. Clase del defecto

**CLASE 2 — atada a la base correcta, pero NO fallaba cerrado (shell).**

La cuenta se comparaba con un patrón de dígitos: si la consulta **fallaba** o
devolvía algo que no era un número, el script caía en la rama de «destino
vacío» y **seguía restaurando** encima de los datos existentes. Un fallo de
la cuenta no es un destino vacío. Además el rechazo por destino ocupado salía
con **código 1**, no con el 5.

**Arreglo (común):** la cuenta exige **código de salida 0** y una **respuesta
numérica**; si no se puede determinar, se aborta con **código 5**. El mensaje
distingue «el destino tiene N tablas» de «no se pudo comprobar si el destino
está vacío». La cuenta y la restauración siguen nombrando **la misma** base.

## 2. Ficheros y líneas tocados

| Fichero | Qué cambió |
|---|---|
| `scripts/restore-infisical.sh` | La cuenta (líneas 175-180) ahora **comprueba el código de salida** del `psql` y **exige una respuesta numérica**; si no se puede determinar, `die` con **código 5** y el mensaje «No se pudo comprobar si la base … está vacía». `die()` acepta ahora un código (por omisión, 1). El rechazo por destino ocupado sale con **código 5**. La comprobación **posterior** (cuántas tablas quedan tras restaurar) también distingue una cuenta fallida de una base sin tablas. |
| `tests/stubs/docker` | La rama `psql` puede fallar (`STUB_PSQL_RC`) y `STUB_TABLAS` puede quedar vacía (respuesta vacía de la cuenta). |
| `tests/destino_vacio.bats` | Nuevo, 5 casos, contra el **script de shell** (la puerta de `scripts/restore.py`, en Python, ya fallaba cerrado: `instancia.tablas_publicas()` exigía código de salida y un entero). |

## 3. Los casos del test y su resultado

| Caso | Resultado |
|---|---|
| (a) destino **con tablas** → **rechazado** (código 5) | `ok (código 5, «ya tiene 7 tablas»)` |
| (b) la cuenta **falla** (contenedor caído / base inexistente / error de permisos) → **rechazado**, **no** «destino vacío» | `ok (código 5, «No se pudo comprobar…», NO «ya tiene»)` |
| (c) salida **no numérica** → **rechazado** | `ok (código 5, «No se pudo comprobar…»)` |
| (d) destino **realmente vacío** → **se restaura** | `ok (código 0, «RESTAURACION TERMINADA»)` |
| (extra) la cuenta y la restauración van a la **misma** base | `— (la cuenta y el `pg_restore` nombran la misma `POSTGRES_DB`)` |
| (extra) respuesta **vacía** → rechazada, no leída como «0 tablas» | `ok (código 5: una respuesta vacía NO es «0 tablas»)` |

### ROJO comprobado (revirtiendo **solo** `scripts/restore-infisical.sh` con `git apply -R`)

```
1..5
not ok 1 la puerta rechaza con 5 un destino que ya tiene tablas
not ok 2 la puerta aborta con 5 si la cuenta de tablas no se puede hacer
not ok 3 la puerta aborta con 5 si la cuenta de tablas no es un numero
not ok 4 la puerta aborta con 5 si la cuenta de tablas viene vacia
ok 5 un destino vacio se restaura
ROJO_EXIT=1
```

****4 de 5 fallan.** Con el código anterior, una cuenta fallida o no numérica NO paraba la restauración.**

### VERDE

```
bats tests/destino_vacio.bats   ->   5 ok, 0 fallos   (EXIT=0)
bats tests/*.bats               ->   89 ok, 0 fallos  (EXIT_SUITE=0)
shellcheck -S warning -x scripts/restore-infisical.sh  ->  exit 0
```

## 4. Ensayo

El kit tiene `tests/contrato_respaldo_real.sh` (ensayo real con Docker): no corre aquí (sin `## Docker permitido`).

## 5. Los tres escáneres, en 0

| Escáner | Resultado |
|---|---|
| `red-team-fuzzer .` | **exit 0 — 0 ALTO, 0 MEDIO** |
| `universal-pattern-detector --with-semgrep .` | **exit 0 — 0 ALTO, 0 MEDIO** |
| `gitleaks detect --source . --no-banner --redact` | **exit 0 — 0 filtraciones** |

## 6. Commit local

```
dbbbc9b fix(respaldo): la puerta de destino vacio del script de shell degradaba a 'destino vacio'
```

Mensaje en español, con el porqué, **sin atribución a IA**. Nada de push, PR ni merge.

## 7. Lo que este carril NO toca

- `scripts/respaldo_contrato.py` y `scripts/respaldo_firma.py` (los edita el carril de la firma).
- Los ficheros del guard (`tls_destino.sh`, `verificar_base_de_datos.sh`, `coolify-check.sh`, `estado-coolify.sh`): solo invocados.
- El compose y los secretos.

