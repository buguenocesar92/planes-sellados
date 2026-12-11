# hefesto-ia-aplicada-dify — la puerta de «destino vacío» (9-dic-2026)

**Repo:** `personal/mvp/hefesto-ia-aplicada-dify` · **Rama:** `**sin git** (el kit no está bajo control de versiones)`
**Commit:** `**sin commit: el kit no es un repositorio git**` · **Software:** Dify (compose propio) + PostgreSQL

> **Nada de push, PR ni merge**: este carril deja el trabajo local.

## 1. Clase del defecto

**CLASE 2 — atada a la base correcta, pero NO fallaba cerrado (shell).**

La cuenta se hacía con `docker exec ... psql ... 2>/dev/null || echo "-1"` y
después se comparaba con `!= "-1" && -gt 0`. Si la cuenta **fallaba**, la
variable valía `-1` y **las dos comprobaciones se saltaban**: la restauración
seguía adelante. Y si la respuesta no era un número, `[[ ... -gt 0 ]]` lo
trataba como 0: también se seguía restaurando. Además el rechazo por destino
ocupado salía con **código 1**, no con el 5.

**Arreglo (común):** la cuenta exige **código de salida 0** y una **respuesta
numérica**; si no se puede determinar, se aborta con **código 5**. El mensaje
distingue «el destino tiene N tablas» de «no se pudo comprobar si el destino
está vacío». La cuenta y la restauración siguen nombrando **la misma** base.

## 2. Ficheros y líneas tocados

| Fichero | Qué cambió |
|---|---|
| `scripts/restore-dify.sh` | La cuenta (líneas 143-149) ahora **comprueba el código de salida** del `psql` y **exige una respuesta numérica**; si no se puede determinar, `die` con **código 5** y el mensaje «No se pudo comprobar si la base … está vacía». `die()` acepta ahora un código (por omisión, 1). El rechazo por destino ocupado sale con **código 5**. |
| `tests/stubs/docker` | La rama `psql` del `exec` responde `STUB_PSQL_OUT` y puede fallar (`STUB_PSQL_RC`). |
| `tests/destino_vacio.bats` | Nuevo, 5 casos. |

## 3. Los casos del test y su resultado

| Caso | Resultado |
|---|---|
| (a) destino **con tablas** → **rechazado** (código 5) | `ok (código 5, «ya tiene 7 tablas»)` |
| (b) la cuenta **falla** (contenedor caído / base inexistente / error de permisos) → **rechazado**, **no** «destino vacío» | `ok (código 5, «No se pudo comprobar…», NO «ya tiene»)` |
| (c) salida **no numérica** → **rechazado** | `ok (código 5, «No se pudo comprobar…»)` |
| (d) destino **realmente vacío** → **se restaura** | `ok (código 0, «RESTAURACION TERMINADA»)` |
| (extra) la cuenta y la restauración van a la **misma** base | `— (la cuenta y el `pg_restore` nombran la misma `PG_DB`)` |
| (extra) respuesta **vacía** → rechazada, no leída como «0 tablas» | `ok (código 5: una respuesta vacía NO es «0 tablas»)` |

### ROJO comprobado (**sin git**: se revirtió **a mano** el cambio de producción (se guardó una copia del fichero nuevo y se reconstruyó el anterior), y se volvió a dejar el fichero arreglado)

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
bats tests/*.bats               ->   26 ok, 0 fallos  (EXIT_SUITE=0)
shellcheck -S warning -x scripts/*.sh  ->  exit 0
```

## 4. Ensayo

El kit no tiene ensayo real de restauración con Docker (el `scripts/restore-dify.sh` es interactivo: pide «SI»). La prueba de la puerta es la del stub.

## 5. Los tres escáneres, en 0

| Escáner | Resultado |
|---|---|
| `red-team-fuzzer .` | **exit 0 — 0 ALTO, 0 MEDIO (`--todo`, el repo no es git)** |
| `universal-pattern-detector --with-semgrep .` | **exit 0 — 0 ALTO, 0 MEDIO (`--todo`)** |
| `gitleaks detect --source . --no-banner --redact` | **exit 0 — 0 filtraciones** |

## 6. Commit local

```
**Sin commit: este kit NO es un repositorio git.**
El trabajo queda en el árbol de trabajo, a la espera de que quien lo assembla lo meta bajo git.
```

Mensaje en español, con el porqué, **sin atribución a IA**. Nada de push, PR ni merge.

## 7. Lo que este carril NO toca

- `scripts/respaldo_contrato.py` y `scripts/respaldo_firma.py` (los edita el carril de la firma).
- Los ficheros del guard (`tls_destino.sh`, `verificar_base_de_datos.sh`, `coolify-check.sh`, `estado-coolify.sh`): solo invocados.
- El compose y los secretos.

> **Punto de atención:** sin git no hay commit, ni rama, ni trazabilidad del cambio. Cuando este kit
> entre en el control de versiones, el arreglo debe volver a cerrarse con su commit (el fichero
> arreglado es `scripts/restore-dify.sh`, con la cuenta en las líneas 143-149).
