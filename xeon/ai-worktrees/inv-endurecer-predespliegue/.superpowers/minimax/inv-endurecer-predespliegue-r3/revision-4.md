## Revisión ronda 4: `inv-endurecer-predespliegue-r3`

Apruebo. No encontré ningún ítem que corregir. La revisión anterior no dejó observaciones abiertas, así que no hay ítems [REPETIDO].

**Alcance**
- El diff desde `957e721` toca solo `.github/workflows/ci.yml` (job `compose-produccion`), el nuevo `tests/Feature/CiCorreComposeDeProduccionTest.php` y `verificacion.txt`.
- El commit `1920d80` creó `anexo-coordinador.md` y `ad58408` lo borró, así que no queda en el diff.
- No hay cambios de código de la aplicación, de `desplegar.yml` ni del bats.

**Tarea 2: el job**
- `.github/workflows/ci.yml:208-226` coincide línea por línea con el YAML del plan.
- El checkout usa el pin `3d3c42e…` con `persist-credentials: false`.
- El job corre fijo en `ubuntu-latest`.
- No declara `env`, `if`, `continue-on-error` ni `permissions`. Hereda `contents: read` del workflow (`ci.yml:35-36`).

**Tarea 2: el test cubre cada criterio del plan**
- `runs-on` es exactamente `ubuntu-latest` y no contiene `RUNNER_CI`.
- `timeout-minutes` es entero y ≤ 15.
- El primer paso es el checkout con el pin y `persist-credentials` en `false`.
- «Herramientas» incluye las tres líneas exactas. El filtro de comentarios es idéntico a `lineasDeCodigoShell` (`tests/Feature/WorkflowDeDespliegueTest.php:69-75`).
- El paso cuyo `run` es exactamente `bats tests/scripts/compose-produccion.bats` va después de «Herramientas».
- Ni el job ni sus pasos tienen `continue-on-error`, y el job no tiene `if`.
- No hay `env` en el job ni en los pasos, y el job serializado no contiene `secrets.`.
- Si el job declara `permissions`, solo puede ser `contents: read`.

**Evidencia en `verificacion.txt`, contrastada con el diff**
- **Tarea 1:** los dos comandos literales del plan dieron `pest-sin-omitidos: OK` (36 y 107 passed) con `exit=0`.
- **Tarea 2, rojo:** los 7 tests fallan porque falta la clave `compose-produccion`. Es un rojo real.
- **Tarea 2, verde:** hubo intentos intermedios que se desviaron del plan: uno con 1 skipped y `exit=1`, y otro sin `WorkflowDeConsolaTest`. No cuentan, porque después se registró el comando literal completo: `105 passed`, sin omitidos, `exit=0`. La suma cuadra (101 + 4).
- **Final:** hubo dos corridas fallidas intermedias («no checks reported»). La última corrida dio todos los checks en `pass` y `headRefOid=HEAD=ad58408…`, que coincide con el HEAD actual de la rama. El `jq -e` del check «Compose de producción (bats)» devolvió `true` con `exit=0`.
- El archivo se ve de solo anexar: los commits solo agregan líneas y lo no commiteado es la cola de las entradas finales.

**Seguridad**
- El job no usa secretos ni datos reales. No conserva credenciales del checkout y el token queda en solo lectura.
- No hay vectores de inyección, IDOR ni SSRF que aplicar a este cambio.

VEREDICTO: APROBADO
