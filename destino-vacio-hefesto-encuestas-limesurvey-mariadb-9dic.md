# hefesto-encuestas-limesurvey-mariadb — la puerta de «destino vacío» (9-dic-2026)

**Repo:** `personal/mvp/hefesto-encuestas-limesurvey-mariadb` · **Rama:** `coolify`
**Commit:** `0e1408a` · **Software:** LimeSurvey 7.5.1+261007 + MariaDB

> **Nada de push, PR ni merge**: este carril deja el trabajo local.

## 1. Clase del defecto

**CLASE 2 — atada a la base correcta, pero NO fallaba cerrado.**

La cuenta se comparaba con `'0'` sin mirar el código de salida ni exigir una
respuesta numérica. Si la consulta fallaba o devolvía algo que no era un
número, el mensaje era el de un destino **ocupado** («la base del destino no
está vacía»), que es un mensaje **incorrecto**: el problema no era que hubiera
datos, sino que no se pudo comprobar. Y una respuesta vacía se leía como «no
hay tablas».

**Arreglo (común):** la cuenta exige **código de salida 0** y una **respuesta
numérica**; si no se puede determinar, se aborta con **código 5**. El mensaje
distingue «el destino tiene N tablas» de «no se pudo comprobar si el destino
está vacío». La cuenta y la restauración siguen nombrando **la misma** base.

## 2. Ficheros y líneas tocados

| Fichero | Qué cambió |
|---|---|
| `scripts/restore.py` | Nueva función `cuenta_tablas()` (línea 44): exige código de salida 0 y una respuesta numérica, y aborta con `RespaldoError(..., 5)` si no se puede determinar. La llamada (línea 83) sigue atada a `MARIADB_DATABASE`, la misma base donde se importa el respaldo. El mensaje del destino ocupado incluye **cuántas** tablas hay. |
| `tests/stubs/docker` | La rama de la cuenta puede fallar (`STUB_PSQL_RC`) y puede devolver una respuesta vacía o no numérica (`STUB_PSQL_OUT`); además anota la orden en `STUB_SQL_CMD_FILE`. |
| `tests/destino_vacio.bats` | Nuevo, 6 casos. La prueba genera su propio par de claves age en el temporal, así que **no se salta** por falta de `AGE_IDENTITY_FILE`. |

## 3. Los casos del test y su resultado

| Caso | Resultado |
|---|---|
| (a) destino **con tablas** → **rechazado** (código 5) | `ok (código 5)` |
| (b) la cuenta **falla** (contenedor caído / base inexistente / error de permisos) → **rechazado**, **no** «destino vacío» | `ok (código 5, mensaje «No se pudo consultar…», NO «no está vacía»)` |
| (c) salida **no numérica** → **rechazado** | `ok (código 5, mensaje «no devolvió un número de tablas»)` |
| (d) destino **realmente vacío** → **se restaura** | `ok (código 0, con informe y auditoría)` |
| (extra) la cuenta y la restauración van a la **misma** base | `ok (la cuenta y la importación nombran `MARIADB_DATABASE`)` |
| (extra) respuesta **vacía** → rechazada, no leída como «0 tablas» | `ok (código 5: una respuesta vacía NO es «0 tablas»)` |

### ROJO comprobado (revirtiendo **solo** `scripts/restore.py` con `git apply -R`)

```
1..6
ok 1 la puerta rechaza con 5 un destino que ya tiene tablas
not ok 2 la puerta aborta con 5 si la cuenta de tablas no se puede hacer
not ok 3 la puerta aborta con 5 si la cuenta de tablas no es un numero
not ok 4 la puerta aborta con 5 si la cuenta de tablas viene vacia
ok 5 la cuenta y la importacion van a la misma base
ok 6 un destino vacio se restaura
ROJO_EXIT=1
```

****3 de 6 fallan** (los tres de «fallar cerrado»).**

### VERDE

```
bats tests/destino_vacio.bats   ->   6 ok, 0 fallos   (EXIT=0)
bats tests/*.bats               ->   23 ok, 0 fallos  (EXIT_SUITE=0)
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
0e1408a fix(respaldo): la puerta de destino vacio decia 'la base no esta vacia' cuando la cuenta fallaba
```

Mensaje en español, con el porqué, **sin atribución a IA**. Nada de push, PR ni merge.

## 7. Lo que este carril NO toca

- `scripts/respaldo_contrato.py` y `scripts/respaldo_firma.py` (los edita el carril de la firma).
- Los ficheros del guard (`tls_destino.sh`, `verificar_base_de_datos.sh`, `coolify-check.sh`, `estado-coolify.sh`): solo invocados.
- El compose y los secretos.

