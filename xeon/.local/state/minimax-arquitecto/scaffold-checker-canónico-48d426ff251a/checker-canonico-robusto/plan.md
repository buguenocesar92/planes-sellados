# Plan — checker canónico de la política de workflows (Hefesto-scaffold)

Slug: `checker-canonico-robusto` · Repo: `Hefesto-spa/hefesto-scaffold` (rama `fix/checker-canonico-robusto`, base `origin/develop`).
Origen: encargo del coordinador (8-dic) sobre el informe `~/Dev/reports/chequeo-checker-politica-7dic.md`.

## Datos de cliente: no

No hay datos personales ni de clientes: son scripts de CI y sus fixtures sintéticos.

## Por qué se sella sin crítica (ARQ_CRITICA_PLAN=0)

La cadena de críticos no tiene a nadie disponible: `deepseek` está sin saldo (rc=6, «sin saldo o con
límite hace poco») y `copilot`, `opus` y `gemini` están vetados por las reglas de este carril (no se
llama a Copilot, Claude ni agy). No hay otra casa que critique el plan, así que se sella con
`ARQ_CRITICA_PLAN=0` y este motivo queda escrito, como pide el propio script.

## Diagnóstico

El gate de workflows era fail-open por construcción: el job corría `tools/security/check-workflow-policy.sh`
desde el checkout del PR, así que un PR podía reescribir el checker (y el hash esperado) para aprobar su
propia revisión (`supply-chain.yml:27` y `preview.yml:29`, los dos con checkout sin `ref:`). Y, aunque se
arreglara, en el scaffold el check no era exigible: el ruleset de la org solo exige «CI listo» y el job de
política no estaba en su `needs` (`.github/workflows/ci.yml:589`), así que era decorativo.

Los otros cuatro hallazgos eran escapes demostrables del grep: un valor entrecomillado no se veía
(`uses:`, `pull_request_target`, `permissions: read-all`) y lo que no se entendía se saltaba en vez de
fallar; `docker://` y las subrutas no se cubrían; y el detector de instalador remoto solo veía `curl|sh` y
`wget|sh`.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón de diseño (Refactoring Guru) esta solución? No: el arreglo endurece un script de CI
existente y no introduce ninguna estructura nueva —no hay jerarquía de clases, ni una familia de
comportamientos que varíe, ni un objeto que se componga de forma variable. Lo que se agrega es una tabla
declarada (datos, no comportamiento) y un analizador sobre el YAML ya parseado. El script de shell manda
el documento a PyYAML y usa el resultado; eso no es un patrón de Refactoring Guru, es simplemente usar la
librería que ya está en el repo para leer YAML en vez de adivinarlo con expresiones regulares.

## Tarea 1: el gate deja de validarse a sí mismo (HIGH) y se encadena al check que el ruleset exige

Archivos: `.github/workflows/ci.yml`, `.github/workflows/supply-chain.yml`, `.github/workflows/preview.yml`,
`tests/Generador/CiListoTest.php`, `tests/Generador/CiReutilizableTest.php`.

Qué cambia:
- `ci.yml` gana el job `politica` («Política de workflows»): hace checkout de **dos refs** —la base
  (`github.event.pull_request.base.sha`, o `github.event.before` en `push`) en `base/` y el candidato
  (`github.sha`) en `candidato/`— y corre **el checker de la base** contra **los workflows del candidato**:
  `bash base/tools/security/check-workflow-policy.sh candidato`. El conjunto declarado de workflows también
  es el de la base. `if: github.repository == 'Hefesto-spa/hefesto-scaffold'` (este workflow es el
  reutilizable que las apps llaman con `uses:`; en una app el job se salta).
- El job entra en el `needs` de «CI listo» (`needs: [estatico, tests, seguridad, e2e, secretos, politica]`),
  que es el único check que exige el ruleset de la org; antes el job de política era decorativo.
- `concurrency` del job: `group: ${{ github.workflow_ref }}-${{ github.event.pull_request.number || github.ref }}`
  (la ruta del archivo, no el nombre visible: un workflow con el mismo nombre no se cuela en el grupo).
- `supply-chain.yml`: el job `policy` se renombra `toolchain` («Versiones fijadas del núcleo») y se queda
  solo con la comprobación de pins (el nombre «Política de workflows» no puede repetirse).
- `preview.yml`: el segundo vector del bypass —checkout del PR sin `ref:`— también pasa a dos refs.

Test: `tests/Generador/CiListoTest.php` (needs = todos los jobs, 6 en vez de 5) y
`tests/Generador/CiReutilizableTest.php` (lista de jobs y 7 checkouts) — se actualizan con el cambio.
Comando: `bash tools/security/check-workflow-policy.sh .` → «Política de workflows OK», salida 0.
Criterio: el checker de la base se ejecuta contra el candidato; el job está en el `needs` de «CI listo».

## Tarea 2: el checker parsea el YAML de verdad y falla cerrado (MEDIUM ×4)

Archivos: `tools/security/check-workflow-policy.sh`, `tools/security/check-workflow-policy.test.sh`,
`tools/security/workflows-declarados.txt` (nuevo), `.github/workflows/gateway-imagen.yml`.

Qué cambia:
- `$1` = raíz del árbol a auditar (ya no se deriva de `git rev-parse --show-toplevel`); `$2` = conjunto
  declarado (por omisión, el que está junto al script, o sea el de la base en CI).
- PyYAML (safe) recorre cada escalar: `uses:` exige 40 hex (`owner/repo@sha`), `docker://` exige
  `@sha256:<digest>`, se rechazan subruta y expresión, y una `uses:` ilegible **falla cerrado**.
- `permissions:` debe ser un mapa explícito (un `"write-all"` entrecomillado ya no escapa).
- Los triggers se leen del mapa resuelto (`on` o `true`): cualquier `pull_request_target` se rechaza.
- Los instaladores remotos se buscan sobre los `run:` parseados: pipeline a intérprete (con o sin ruta
  absoluta, con `sudo`/`env`), `eval "$(…)"`, `<(curl …)` y «descargar a un archivo y ejecutarlo después».
- `tools/security/workflows-declarados.txt`: conjunto declarado de workflows de CI/despliegue (ruta + `name:`);
  un workflow fuera del conjunto o con otro nombre se rechaza, y ningún workflow ni job repite nombre.
- `gateway-imagen.yml`: el job `construir` se renombra (duplicaba «Construir, probar y escanear»).

Test: `tools/security/check-workflow-policy.test.sh` — casos nuevos: `uses:` entrecomillado sin SHA,
`uses:` no parseable, `uses:` con expresión, `uses:` con subruta, `docker://` con y sin digest,
`pull_request_target` entrecomillado (tres formas), `permissions: "write-all"` entrecomillado (raíz y job),
`curl … | /bin/sh` (siete formas), `curl -o f && bash f`, `curl > f && ./f`, nombre duplicado, workflow fuera
del conjunto declarado, nombre distinto al declarado, YAML inválido.
Comando: `bash tools/security/check-workflow-policy.test.sh` → `CHECK_WORKFLOW_POLICY_TEST_OK`, salida 0.
Criterio: cada caso nuevo falla antes del arreglo y pasa después (verificado en rojo durante la construcción).

## Fuera de alcance

- Re-copiar el checker a los 6 consumidores y re-verificar su hash: es otra tarea (y otro carril).
- El ruleset de la org (exigir el check de política, `required_workflows`, revisión obligatoria, CODEOWNERS):
  no es de este repo. Riesgo aceptado y documentado: un PR puede borrar o neutralizar el job de política.
- Publicar a `main`: el canónico vive en `develop`; `main` conserva la versión vieja (57 líneas).
- La regla de `subruta` en `uses:` prohibida (pide la instrucción) choca con la opción (b) del informe
  (reusable workflow de la org, `owner/repo/.github/workflows/x.yml@sha`): queda anotado en el informe.

PLAN_LISTO
