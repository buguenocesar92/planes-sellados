# Revisión 2 — panel MiniMax meticuloso (provisional)
## Revisor 1: criterios
He revisado el diff, el working tree y los archivos del repo contra el plan sellado. Resumen de lo que encontré:

## 1. Criterios de aceptación (plan.md)

| Criterio | Estado | Evidencia |
|---|---|---|
| T1-C1 `deploy/` versionado (3 archivos) | **CUMPLE** | `deploy/compose.yaml:1-5`, `deploy/.env.example:1-14`, `deploy/README.md:1-57`; test 4 verde (verificacion.txt:85-89) |
| T1-C2 `.env.example` sin valores | **CUMPLE** | `deploy/.env.example:4-14` todas `NOMBRE=`; test 2 (verificacion.txt:20) |
| T1-C3 CI renderiza los dos compose | **CUMPLE (código)** | `.github/workflows/ci.yml:71` (raíz) y `ci.yml:76-88` (deploy) |
| T2-C1 `restore.py` restaura base y archivos, deja informe y log | **CUMPLE** | `scripts/restore.py:45-61`; test 20 (verificacion.txt:207-213) |
| T2-C2 destino = `PGDATABASE`, no `postgres` | **CUMPLE** | `scripts/restore_db.py:77` (`--dbname="$PGDATABASE"`, expandido dentro del contenedor) + `compose.yaml:4`; tests 23-24; probado de verdad en el ensayo (verificacion.txt:333 `TABLAS_DESTINO=21`) |
| T2-C3 falla si la restauración no deja tablas | **CUMPLE** | `scripts/restore_db.py:98-100`; test 25 (verificacion.txt:409) |
| T3-C1 restaura sobre base vacía y vuelven las filas | **CUMPLE PARCIAL** | verificacion.txt:318 `TABLAS_DESTINO_ANTES=0`, :333-334. Falta el volumen de archivos (plan.md:243) → ítem 1 |
| T3-C2 `app` sano sobre la base restaurada | **CUMPLE** | `scripts/ensayo_restauracion.sh:177-178`; verificacion.txt:352-356 |
| T3-C3 si no puede completarse, error literal y salida ≠ 0 | **CUMPLE** | `ensayo_restauracion.sh:12,20-23,81` (`set -euo pipefail` + `fallo`) |
| T4 catálogo + README + RESTORE + ACCEPTANCE | **CUMPLE** | `catalogo.yaml:1-26`, `README.md:11,30-39`, `docs/RESTORE.md` pasos 4-5, `docs/ACCEPTANCE.md:14-35` |
| T5 estado Coolify documentado | **CUMPLE** | `catalogo.yaml:18-19`, `README.md:39,50`, `docs/COOLIFY.md` (api/health, coolify-token, apps.tsv, conclusión "no desplegado") |

## 2. Comandos de verificación del plan

| Comando del plan | Estado | Evidencia |
|---|---|---|
| T1 rojo `bats tests/deploy.bats` | **CUMPLE** | verificacion.txt:1-15 (exit 1) |
| T1 verde `bats tests/deploy.bats` | **CUMPLE** | :16-22 (4/0) |
| T1 **render** `docker compose -f deploy/compose.yaml config` | **FALTA** | no hay entrada para esta tarea en verificacion.txt → ítem 5 |
| T2 rojo `bats tests/backup_restore.bats` | **FALTA** | la primera entrada de tarea=2 ya es `rojo=0` (verificacion.txt:23) → ítem 6 |
| T2 verde (25 tests) | **CUMPLE** (26 tests, superset) | :23-50, :54-82 |
| T2 `py_compile` | **CUMPLE** | :51-53 |
| T3 ensayo (exit 0 + `ESQUEMA_ORIGEN=`…`HEALTH=ok`) | **PARCIAL** | exit 0 ✓ (:357), pero faltan `HEALTH=ok` y `ESQUEMA_*` → ítem 2 |
| T4 verificación | **PARCIAL** | :358-359 exit 0, pero con `\|\| true` → ítem 4 |
| T5 verificación | **CUMPLE** | :360-361 (exit 0, sin `\|\| true`) — cierra el ítem 2 de la revisión 1 |
| Final escáneres | **PARCIAL** | gitleaks detect ✓ (:378-382), red-team ✓ (:362-368), detector ✓ (:370-376); falta `gitleaks git` posterior al último commit → ítem 10 |

## 3. Ítems de CAMBIOS

1. **`scripts/ensayo_restauracion.sh:165-174` — el ensayo no verifica el volumen de archivos restaurado.** El plan (plan.md:243, paso 8) exige comprobar "que el volumen de archivos recuperó su contenido"; el script solo mira la base (tablas/filas) y la salud. La salida muestra además el aviso de compose de que el volumen origen quedó intacto (`verificacion.txt:323`), o sea, la mitad de archivos es justo donde un no-op silencioso se escondería. **Corrección:** contar los archivos del volumen origen antes del respaldo y comparar tras la restauración con el volumen destino (p. ej. `dc run --rm --no-deps -T --entrypoint find filetools /files -mindepth 1 -maxdepth 2`), exigir `secretkey.txt` presente y `ARCHIVOS_ORIGEN=`/`ARCHIVOS_DESTINO=` iguales y ≥ 1; si no, `fallo`.

2. **`scripts/ensayo_restauracion.sh:143-144,172-173,179-180` — los marcadores de salida no son los que el plan exige.** El plan (plan.md:248) pide `ESQUEMA_ORIGEN=`, `ESQUEMA_DESTINO=`, `FILAS_ORIGEN=`, `FILAS_DESTINO=`, `HEALTH=ok`; el script imprime `TABLAS_ORIGEN=`/`TABLAS_DESTINO=` y `HEALTH={"version":` (JSON truncado), de modo que `HEALTH=ok` **no aparece nunca** en la evidencia (verificacion.txt:182 y :355). **Corrección:** renombrar a `ESQUEMA_ORIGEN=`/`ESQUEMA_DESTINO=` y, tras `esperar … salud_app`, imprimir `HEALTH=ok` solo si la comprobación devuelve 0 (si no, `fallo` con salida ≠ 0).

3. **`scripts/ensayo_restauracion.sh:141-142,170-171,174` — se comparan conteos, no "la misma fila".** El plan (plan.md:243) pide "la misma fila de marcador que en el origen"; `[ "$FILAS_DESTINO" = "$FILAS_ORIGEN" ]` también pasaría con una fila distinta, y `docs/ACCEPTANCE.md:9` sigue listando "conserva usuarios y marcadores" como pendiente mientras :23 afirma que las filas vuelven. **Corrección:** consultar la fila por identidad en origen y destino (`SELECT count(*) FROM bookmarks_bookmark WHERE title='Ensayo Hefesto' AND url='https://ejemplo.invalid/ensayo'` → 1 en destino) y comprobar también el usuario sembrado (`auth_user`), con marcadores `MARCADOR_ORIGEN=`/`MARCADOR_DESTINO=`/`USUARIO_DESTINO=`.

4. **[REPETIDO] Verificación de la Tarea 4 en verde falso.** El ítem 1 de la revisión 1 ("Tarea 4 sin verificación en verde") se saldó con una entrada, pero el comando ejecutado (verificacion.txt:358) termina en `|| true`, así que **nunca puede fallar**, y la comprobación extra que añadió (`grep -q "catalogo.yaml" README.md`) es **falsa**: `README.md` (96 líneas, leído completo) no menciona `catalogo.yaml`. **Corrección:** quitar el `|| true`, volver al comando del plan (plan.md:293) o al extendido, y hacer que README.md referencie el catálogo (p. ej. en "Estado", `README.md:39`: "Entrada de catálogo: `catalogo.yaml`"); repetir la verificación dejando el exit real.

5. **Falta la evidencia del render de `deploy/compose.yaml` (Tarea 1).** El plan (plan.md:100) exige ese comando y en `verificacion.txt` no hay ninguna entrada de render para la tarea 1 (solo los dos `bats`, :1-22). La CI lo renderiza (ci.yml:76-88) pero la rama no se ha publicado, así que no hay corrida que lo respalde. **Corrección:** `bash $S/verificar.sh integ-biblioteca-linkding-supabase 1 'bash -c "T=$(mktemp); awk -F= '"'"'/^[A-Za-z_][A-Za-z0-9_]*=[[:space:]]*$/ { printf \"%s=placeholder_render_%s\\n\", $1, tolower($1); next } { print }'"'"' deploy/.env.example > $T; docker compose --env-file $T -f deploy/compose.yaml config --quiet"'` y anexar la salida.

6. **Falta la evidencia del rojo de la Tarea 2.** El plan (plan.md:222) pide `bats tests/backup_restore.bats` en rojo (exit 1) antes de implementar; la primera entrada de tarea 2 ya viene en `rojo=0` (verificacion.txt:23) y no hay ninguna corrida en rojo de esa suite, así que no consta que los tests nuevos detectaran el defecto. **Corrección:** reproducir el rojo contra el código previo (`git show bb9c542:scripts/restore_db.py` y `:scripts/restore_files.py` en un directorio temporal, con los tests actuales) y anexar la salida con el fallo; sin tocar el código del repo.

7. **`deploy/compose.yaml:4-5` — no está verificado que las rutas relativas del compose incluido resuelvan contra la raíz.** `compose.yaml:18,74,79,84` monta `./certs`, `./ops`, `./ops/custom.py`; con `include: - ../compose.yaml` el proyecto Compose es `deploy/`, y `config --quiet` (ci.yml:84) **no dice** dónde quedaron esos montajes: si se resolvieran contra `deploy/`, en producción se montarían directorios equivocados (`certs/ca.crt` vacío, `ops/custom.py` inexistente) y el arranque fallaría sin que el render lo delate. El plan lo daba por verificado (plan.md:14) pero no hay evidencia. **Corrección:** añadir al paso de CI (y a la verificación local) una aserción sobre el render, p. ej. `docker compose --env-file "$T" -f deploy/compose.yaml config | grep -E 'source: .*(certs|ops)'` debe mostrar rutas bajo la raíz del repo y **no** bajo `deploy/`, y anexar el resultado.

8. **`scripts/restore.py:49-57` — no se propaga el código de salida de la mitad que falló.** El plan (plan.md:142) dice literalmente "si alguna mitad sale distinto de 0, `restore.py` devuelve ese código y **no** escribe informe final"; la implementación devuelve siempre 5 y el código real de la mitad solo queda dentro del mensaje. **Corrección:** `raise RespaldoError(msg, proc.returncode)` (o `raise SystemExit(proc.returncode)` tras auditar), conservando el mensaje, y añadir un test que compruebe que `restore.py` devuelve el código de la mitad que falló (p. ej. con el stub devolviendo un código distinto para `restore_files.py`).

9. **`scripts/ensayo_restauracion.sh` — sin evidencia de `shellcheck`/`bash -n`.** Es un `.sh` nuevo en `scripts/` y la CI ejecuta `shellcheck -S warning -x` y `bash -n` sobre todos (ci.yml:103-108): un aviso de shellcheck rompe el job, y no hay ninguna corrida local que lo descarte (el plan no lo pedía, pero la CI sí). **Corrección:** `bash $S/verificar.sh integ-biblioteca-linkding-supabase final 'shellcheck -S warning -x scripts/ensayo_restauracion.sh && bash -n scripts/ensayo_restauracion.sh'` y anexar la salida.

10. **Escaneo de historia sin evidencia posterior al último commit.** El plan (plan.md:308) pide `gitleaks git --redact --no-banner` en el cierre; la única corrida (verificacion.txt:229-232) es de antes del commit `537e02d` ("31 commits scanned"), mientras el cierre posterior solo corrió `gitleaks detect` sobre el árbol ("32 commits scanned", :378-382). El commit tocó `.gitleaks.toml` y `scripts/restore_db.py`, que sí entran en el historial. **Corrección:** `bash $S/verificar.sh integ-biblioteca-linkding-supabase final 'gitleaks git --redact --no-banner'` y anexar la salida.

## 4. Observaciones (no bloquean)

- El ensayo usa **dos** prefijos de volumen (`hefesto-biblioteca-ensayo-origen-$$` y `-destino-$$`, `ensayo_restauracion.sh:26-27`) frente al "prefijo de volumen único" del plan (plan.md:330): está justificado por la exigencia de destino vacío y ambos se limpian (`limpiar`, :31-37).
- La red externa se crea a mano con subnet explícita (`:75-81`) porque el demonio de Docker de la máquina tiene agotados los pools; queda fuera del literal "compose up/down y nada más", está documentado en el commit y se borra en el `trap`.
- `scripts/restore.py:59-61` registra `destino=str(RAIZ)` (raíz del kit), no el destino real (base/volumen); es cosmético pero conviene que el informe diga qué base y qué volumen se tocaron.
- El plan pedía el destino con el `PGDATABASE` sin `--dbname`; MiniMax lo resolvió con `sh -c 'pg_restore --dbname="$PGDATABASE" …'` porque `pg_restore` leyendo de stdin exige `--dbname` (error literal documentado en el commit `483a610`). La desviación es correcta y está probada de verdad por el ensayo.

Revisión 1: el ítem 2 ("Tarea 5 sin verificación en verde") está cerrado (verificacion.txt:360-361, exit 0 real); el ítem 1 sigue abierto en su sustancia por el punto 4 de esta lista.
## Revisor 2: seguridad
He revisado el plan sellado contra el estado real del repo (archivos del working tree, `diff.patch`, `log.txt`, `verificacion.txt` completo). Resumen de lo que **sí** está correcto y luego los ítems que bloquean.

**Verificado y correcto (con cita):**
- `deploy/compose.yaml:4-5` incluye el compose canónico de la raíz; `deploy/.env.example:4-14` lista las 11 variables del compose sin un solo valor; `tests/deploy.bats:21-26` las deriva del compose, no a mano.
- `scripts/restore_db.py:77` resuelve el destino con `--dbname="$PGDATABASE"` dentro del contenedor (no duplica `DB_NAME`), y `scripts/restore_db.py:98-100` falla si la base destino queda sin tablas. El fallo real del `pg_restore` está reproducido en `tests/stubs/docker:143-146` y `tests/stubs/docker:148-167`.
- `scripts/restore.py:45-57` orquesta las dos mitades y borra el informe si una falla; `scripts/restore.py:58-61` deja `restore-report.json` y `logs/restore.log`.
- `.gitleaks.toml:13-22` (forma mapa) es la única que leen 8.18.4 (el de CI) y 8.30.1; la causa del `FTL Failed to load config` está bien diagnosticada en `537e02d`.
- Sin cambios fuera de alcance: `compose.yaml` (líneas 1-9/10-84/85-87 coinciden con las citadas en el plan), `scripts/respaldo_contrato.py:291-328` y `:331-348` intactos; el diff solo toca `.gitleaks.toml`, `README.md`, `catalogo.yaml`, `docs/`, `scripts/ensayo_restauracion.sh`, `scripts/restore_db.py`, `tests/`.
- Sin hallazgos de seguridad en lo revisado: sin inyección (todo `subprocess` en forma de lista), sin traversal (`scripts/restore_files.py:33-41` rechaza absolutos, `..`, symlinks y no-archivos antes de extraer), `.env` nunca en claro (`scripts/respaldo_contrato.py:84-121`), auditoría sin valores de secretos (`scripts/respaldo_contrato.py:331-339`).

**No pude verificar:** la resolución de rutas relativas (`./ops`, `./certs`, `./sql`) bajo el `include:` de `deploy/compose.yaml` — no puedo ejecutar Docker desde esta sesión. El plan afirma que se comprobó en máquina (`plan.md:14`) y el precedente de la organización usa el mismo patrón, pero en esta ronda no hay ninguna ejecución que lo respalde (ver ítem 4).

---

## Ítems de CAMBIOS

**1. `scripts/ensayo_restauracion.sh:143-144, 172-173, 180` — la salida no es la que exige el plan.**
El plan (`plan.md:248`) pide salida con `ESQUEMA_ORIGEN=`, `ESQUEMA_DESTINO=`, `FILAS_ORIGEN=`, `FILAS_DESTINO=`, `HEALTH=ok`. Lo real es `TABLAS_ORIGEN=`, `TABLAS_DESTINO=`, `FILAS_ORIGEN=`, `FILAS_DESTINO=`, `HEALTH={"version":` (el `%% *` trunca el JSON de `/health`; no es un marcador verificable). Faltan dos marcadores y `HEALTH` no vale `ok`.
*Corrección exacta:* imprimir `ESQUEMA_ORIGEN=<n>` y `ESQUEMA_DESTINO=<n>` (conteo de tablas de `schemaname='public'` en origen y destino) y `HEALTH=ok` solo cuando `salud_app` responde, `HEALTH=ko` + `fallo` si no. Repetir la verificación del plan con un `grep -q` por marcador para que el exit code los pruebe.

**2. `scripts/ensayo_restauracion.sh:160-174` — no se comprueba el volumen de archivos (plan `plan.md:243`).**
El paso 8 del plan exige comprobar «que el volumen de archivos recuperó su contenido»; el script solo mira la base. Además la fila de marcador se comprueba por **conteo** (`FILAS_DESTINO = FILAS_ORIGEN`), no por contenido: una fila duplicada con el mismo conteo pasaría.
*Corrección exacta:* tras el restore, listar el volumen destino (`dc run --rm --no-deps -T --entrypoint find filetools /files -mindepth 1 -maxdepth 2`) y fallar si el archivo sembrado no está; y comparar el **título** de la fila de marcador en origen y destino, no el conteo.

**3. La mitad de archivos de `scripts/restore.py` no tiene ninguna prueba de comportamiento.**
`tests/backup_restore.bats:203-214` solo comprueba que existen `restore-report.json` y `logs/restore.log`: si `restore.py` dejara de llamar a `restore_files.py`, la suite seguiría en verde (el informe lo escribe `restore.py` al final). Y en el ensayo real tampoco se verifica el volumen (ítem 2). El contrato de «archivos» queda sin probar en ningún nivel, que es justo la mitad que `restore.py` vino a unificar.
*Corrección exacta:* en `tests/stubs/docker`, registrar la extracción real (`tar`) en un contador sibling del de psql (`${STUB_STATE_FILE}.tar`), y en `tests/backup_restore.bats` añadir una aserción de que ese contador es ≥1 tras `restore.py --confirmar` y 0 cuando la mitad de archivos falla. Con eso el test falla antes del cambio.

**4. Tarea 1: falta la verificación del render de `deploy/compose.yaml` (`plan.md:100`).**
En `verificacion.txt:1-22` la tarea 1 solo tiene las dos corridas de `bats tests/deploy.bats`; no aparece el tercer comando que el plan exige (`docker compose --env-file $T -f deploy/compose.yaml config --quiet` → exit 0). El criterio de aceptación 3 («la CI renderiza los dos compose») queda sin comprobar: el cambio de CI existe (`.github/workflows/ci.yml:76-88`) pero nadie ejecutó el render, ni local ni en CI.
*Corrección exacta:* ejecutar ese comando y anexar la salida real a `verificacion.txt`. Aprovechar el mismo render para **mostrar las rutas resueltas** (`docker compose ... config` y revisar que `volumes[].source` de `app`/`preflight` apuntan a `<repo>/ops`, `<repo>/certs`, `<repo>/sql` y no a `deploy/ops`): es lo único que zanja el punto que no pude verificar.

**5. Tarea 4: la verificación registrada es vacía (`verificacion.txt:358`).**
El comando termina en `|| true`, así que la cadena `&&` **nunca** puede devolver distinto de 0: el `exit=0` anotado no prueba nada del criterio de aceptación. Además el `grep -q "scripts/restore.py" README.md docs/RESTORE.md` del plan (`plan.md:293`) con dos archivos solo exige coincidencia en **uno** de ellos (aquello sí está bien: ambos lo mencionan, `README.md:37` y `docs/RESTORE.md:19`).
*Corrección exacta:* repetir la verificación sin `|| true` y con un `grep -q` por archivo, anexando el código de salida real.

**6. `scripts/restore.py:55-57` — desviación menor respecto del plan (`plan.md:142`).**
El plan dice que si una mitad sale distinto de 0, `restore.py` «devuelve ese código»; la implementación devuelve siempre 5 y deja el código real solo en el mensaje y en la auditoría.
*Corrección exacta:* `raise RespaldoError(..., proc.returncode)` (si se prefiere mantener 5 por el espacio de códigos del contrato, dejarlo escrito en el plan y en el docstring, no dejar la discrepancia silenciosa).

---

**Sobre `[REPETIDO]`:** no pude marcar ningún ítem como repetido porque la revisión de la ronda 1 no está en el estado que se me entregó (`plan.md`, `diff.patch`, `log.txt`, `archivos.txt`, `status.txt`, `verificacion-recortada.txt`; no hay informe de revisión previo). Si alguno de estos seis puntos ya se había marcado en la ronda 1, corresponde anteponerle `[REPETIDO]`.

**Observaciones que no bloquean** (anotadas para el cierre, no exigidas por el plan): `scripts/coolify-check.sh:19` sigue validando solo `compose.yaml` aunque `deploy/README.md:56` diga que ese script comprueba el contrato local de Coolify; el ensayo no corre en CI, así que una regresión en `restore.py` no la atrapa la CI; y la lista blanca de gitleaks por ruta (`(.gitleaks.toml:16`) excluye todo `.env.example`, por lo que un secreto colocado ahí nunca se escanea (preexistente, no introducido en esta ronda).
## Revisor 3: tests
He revisado el repo en solo lectura (plan, `diff.patch`, `log.txt`, `archivos.txt`, `status.txt`, `verificacion.txt` completo) y contrastado cada afirmación de MiniMax con el código real y con los tests, no solo con la salida que declaró.

## Criterios de aceptación del plan

| Criterio | Estado | Evidencia que cites |
|---|---|---|
| T1-C1 `deploy/` versionado | CUMPLE | `deploy/compose.yaml:1-5`, `deploy/.env.example:4-14` (11 vars, 0 valores), `deploy/README.md:1-57` |
| T1-C2 `.env.example` sin valores | CUMPLE | test 2 (`tests/deploy.bats:14-19`)确实 detecta un valor |
| T1-C3 CI renderiza los dos compose | CUMPLE (código) | `.github/workflows/ci.yml:71,84` — **sin ejecución local** (ítem 4) |
| T2-C1 `restore.py` restaura base **y** archivos | **CUMPLE PARCIAL** | `scripts/restore.py:45-57`; la mitad de archivos no está probada (ítems 1-2) |
| T2-C2 destino = `PGDATABASE` | CUMPLE | `scripts/restore_db.py:77` + `compose.yaml:4`; probado de verdad en el ensayo |
| T2-C3 falla si no deja tablas | CUMPLE | `scripts/restore_db.py:98-100`; test `tests/backup_restore.bats:255-265` |
| T3-C1/C2/C3 | CUMPLE PARCIAL | `scripts/ensayo_restauracion.sh`; falta el volumen (ítem 1) y los marcadores (ítem 6) |
| T4 catálogo + docs | CUMPLE (contenido) | `catalogo.yaml:1-26`, `README.md:11,33-39`, `docs/RESTORE.md:19-20`, `docs/ACCEPTANCE.md:14-35` |
| T5 estado Coolify | CUMPLE | `docs/COOLIFY.md`, `catalogo.yaml:16-19` |

## Ítems de CAMBIOS

1. **`scripts/ensayo_restauracion.sh:154-182` — el ensayo nunca verifica que el volumen de archivos se restaurara.** El plan (plan.md:243, paso 8) lo exige: «y que el volumen de archivos recuperó su contenido». El script solo mira la base (`:160-174`) y la salud (`:176-180`); no hay una sola llamada a `filetools` para listar el volumen destino después del `restore.py` (`:165`). La evidencia muestra los contenedores `filetools-run` creados (`verificacion.txt:324,328`), o sea la extracción ocurrió, pero su resultado no se comprueba. Si `restore_files.py` no extrajera nada, el ensayo seguiría imprimiendo `ENSAYO=ok`. **Corrección exacta:** antes del respaldo, listar el volumen origen (`dc run --rm --no-deps -T --entrypoint find filetools /files -mindepth 1 -maxdepth 2`) y contar; después del `restore.py`, listar el volumen destino y exigir que `secretkey.txt` esté presente y que el conteo coincida con el del origen; si no, `fallo "el volumen destino no recupero su contenido"` (exit ≠ 0).

2. **`tests/backup_restore.bats:203-214` — la suite no prueba que `restore.py` restaure la mitad de archivos.** El test solo comprueba que existan `restore-report.json` y `logs/restore.log`, y **los dos los produce también `restore_db.py` solo** (`scripts/restore_db.py:101-104`). Consecuencia: si `MITADES` (`scripts/restore.py:26`) quedara en `("restore_db.py",)`, o si se borrara la llamada de extracción (`scripts/restore_files.py:52-55`), la suite seguiría en verde. El stub tiene la rama `tar)` (`tests/stubs/docker:117-124`) pero ningún contador que pruebe que se invocó. **Corrección exacta:** contar las extracciones en el stub (fichero hermano del de psql, `${STUB_STATE_FILE}.tar`, incremented en la rama `tar)`), y en la suite assertar que tras `restore.py --confirmar` el contador es ≥ 1 y que es 0 cuando la mitad de archivos se rechaza (el caso de `STUB_FIND_OUTPUT` con contenido).

3. **[REPETIDO] La verificación de la Tarea 4 sigue siendo un verde falso.** `verificacion.txt:358-359`: el comando termina en `|| true`, así que la cadena `&&` no puede devolver ≠ 0; además la última comprobación **falla de verdad**: `grep -q "catalogo.yaml" README.md` — `README.md` (96 líneas, leído completo) no contiene el literal `catalogo.yaml` (`:39` dice «entrada de catálogo», sin el nombre del archivo). El `exit=0` anotado no prueba el criterio de aceptación. **Corrección exacta:** quitar el `|| true`, hacer que `README.md` referencie el archivo (p. ej. en «Estado», `README.md:39`: «Entrada de catálogo: `catalogo.yaml`») y repetir la verificación dejando el exit real.

4. **Falta la evidencia del render de `deploy/compose.yaml` (Tarea 1, plan.md:100).** En `verificacion.txt:1-22` la tarea 1 solo tiene los dos `bats`; no aparece el `docker compose --env-file $T -f deploy/compose.yaml config --quiet` que el plan exige. La CI lo renderiza (`ci.yml:84`) pero la rama no está publicada, así que nada lo respalda. **Corrección exacta:** ejecutar ese comando y anexar la salida; y en la misma corrida comprobar las rutas resueltas (`docker compose ... config | jq -r '.services.app.volumes[]|select(.type=="bind").source'`) apuntando a `<repo>/ops` y `<repo>/certs`, **no** a `deploy/…`: `config --quiet` no valida que los orígenes de los bind existan, así que un render verde no demuestra la resolución relativa que el plan afirma (plan.md:14).

5. **Falta la evidencia del rojo de la Tarea 2 (plan.md:222).** La primera entrada de tarea 2 ya viene en `rojo=0` (`verificacion.txt:23`) y no hay ninguna corrida en rojo de `bats tests/backup_restore.bats` con los tests y el stub actuales, así que la afirmación del commit `483a610` («Sin la corrección fallan tres pruebas») no tiene respaldo. **Corrección exacta:** correr la suite actual contra el `restore_db.py` anterior (`git show bb9c542:scripts/restore_db.py`) en un directorio temporal y anexar la salida con el fallo, sin tocar el código del repo.

6. **La salida del ensayo no es la que el plan exige (plan.md:248).** El plan pide `ESQUEMA_ORIGEN=`, `ESQUEMA_DESTINO=`, `FILAS_ORIGEN=`, `FILAS_DESTINO=`, `HEALTH=ok`. El script imprime `TABLAS_ORIGEN=`/`TABLAS_DESTINO=` (`ensayo_restauracion.sh:143,172`) y `HEALTH={"version":` (`:180`, el `${SALUD%% *}` trunca el JSON): `HEALTH=ok` **no aparece nunca** en la evidencia (`verificacion.txt:182,355`). **Corrección exacta:** imprimir `ESQUEMA_ORIGEN=`/`ESQUEMA_DESTINO=` con el conteo de tablas de `schemaname='public'` y `HEALTH=ok` solo si `salud_app` devuelve 0 (`HEALTH=ko` + `fallo` si no); repetir la verificación con un `grep -q` por marcador para que el exit code los pruebe.

7. **`scripts/restore.py:55-57` — no se propaga el código de salida de la mitad que falló.** El plan (plan.md:142) dice literalmente «si alguna mitad sale distinto de 0, `restore.py` devuelve ese código»; la implementación devuelve siempre 5 y el código real solo queda dentro del mensaje y de la auditoría. **Corrección exacta:** `raise RespaldoError(msg, proc.returncode)` (o `raise SystemExit(proc.returncode)` tras auditar), conservando el mensaje.

8. **`scripts/restore.py:41-44` — una restauración interrumpida deja un informe que dice «restaurado».** El comentario del propio script dice «el de una restauración a medias no debe quedar como si la restauración se hubiera completado», pero el código solo borra el informe cuando una mitad **devuelve** ≠ 0. Si el proceso muere entre las dos mitades (Ctrl-C, corte de luz), queda el `restore-report.json` que escribió `restore_db.py` con `resultado: "restaurado"` (`scripts/restore_db.py:101-102`) y **sin ningún campo que distinga «se restauró la base» de «se restauró todo»**: el operador puede leerlo como restauración completa. **Corrección exacta:** que cada mitad escriba su informe con un discriminante (p. ej. `resultado="restaurado_base"` / `"resultado":"restaurado_archivos"` y `mitad="db"`/`"files"`), de modo que un informe stale sea distinguible; `restore.py` sigue escribiendo el informe final.

9. **`scripts/ensayo_restauracion.sh:174` — la fila de marcador se comprueba por conteo, no por identidad.** El plan (plan.md:243) pide comprobar «la **misma** fila de marcador que en el origen»; `[ "$FILAS_DESTINO" = "$FILAS_ORIGEN" ]` también pasaría con una fila distinta. **Corrección exacta:** consultar la fila por identidad en origen y destino (`SELECT count(*) FROM bookmarks_bookmark WHERE title='Ensayo Hefesto' AND url='https://ejemplo.invalid/ensayo'`) y comprobar también el usuario sembrado, con marcadores `MARCADOR_ORIGEN=`/`MARCADOR_DESTINO=`/`USUARIO_DESTINO=`; y alinear `docs/ACCEPTANCE.md:9` (sigue listando «conserva usuarios y marcadores» como pendiente mientras `:23` afirma que las filas vuelven).

## Observaciones (no bloquean)

- El stub usa `STUB_PSQL_OUT_AFTER_POR_DEFECTO:-1` (`tests/stubs/docker:182`) en vez del `STUB_PSQL_OUT` que pedía el plan (plan.md:145). La desviación es necesaria (si no, el test de «restaura y deja informe» fallaría) y cada test que necesita un valor lo fija explícitamente (`tests/backup_restore.bats:260-261`). Queda anotado para que no se lea como默认值 silencioso.
- La rama `sh)` del stub (`tests/stubs/docker:148-167`) comprueba la **presencia** de `--dbname=`, no su valor: un destino equivocado que no sea `postgres` (p. ej. `--dbname=mvp_biblioteca` hardcodeado) pasaría el stub; solo lo cubre el grep de `--dbname=postgres` (`tests/backup_restore.bats:238-243`) y el ensayo real.
- El ensayo usa **dos** prefijos de volumen y crea la red a mano con subnet explícita (`ensayo_restauracion.sh:26-29,74-81`), fuera del «prefijo de volumen único / compose up-down y nada más» del plan (plan.md:330). Está justificado por los pools de direcciones agotados del demonio Docker y documentado en el commit; el `trap` (`:31-37`) borra volumen, red y temporal.
- `deploy/README.md:56` remite a `scripts/coolify-check.sh` como contrato local de Coolify, pero ese script solo inspecciona `compose.yaml` (`scripts/coolify-check.sh:19`). Si se apuntara a `deploy/compose.yaml` serviría de canario (su chequeo de binds exige que estén bajo `REPO_ROOT`, `:131-139`), pero hoy no lo hace.
- `gitleaks git` (plan.md:308) se ejecutó antes del último commit (`verificacion.txt:229-232`, «31 commits»); el cierre posterior solo corrió `gitleaks detect` sobre 32 commits (`:378-382`). El `.gitleaks.toml` quedó en la forma de mapa `[allowlist]`, que es la única que leen 8.18.4 (CI) y 8.30.1, y se comprobó con ambas (`:224-238`).
- `.gitleaks.toml` no estaba en la lista de archivos del plan, pero su arreglo era condición para que la verificación final del plan pasara: el escáner abortaba con «Failed to load config» y no escaneaba nada (`verificacion.txt:219,222`). Cambio justificado y documentado.
- Sin hallazgos de seguridad nuevos: sin inyección (todo `subprocess` en forma de lista), sin traversal (`scripts/restore_files.py:33-41` rechaza absolutos, `..`, symlinks y no-archivos antes de extraer), sin secretos en código ni en el `.env` de ejemplo, sin SSRF ni IDOR introducidos, `.env` nunca en claro (`scripts/respaldo_contrato.py:84-121`) y auditoría sin valores sensibles (`scripts/respaldo_contrato.py:331-339`).

## NO VERIFICADO

- Que `include: - ../compose.yaml` resuelva `./certs`, `./ops` y `./sql` contra la raíz del repo y no contra `deploy/`: es lo que afirma el plan (plan.md:14) y no hay ejecución en esta ronda que lo respalde (ítem 4). Nada en el repo lo contradice.
- La respuesta literal `401 {"message":"Unauthenticated."}` de `/api/v1/applications` que documenta `docs/COOLIFY.md:26-28`: plausible y coherente con la ausencia de token, pero no lo puedo comprobar desde aquí. El `200 OK` de `/api/health` sí consta en el plan.
VEREDICTO: CAMBIOS
