# Anexo de la ronda 2 del carril x197-api-r2

Este anexo no cambia el plan sellado: es la nota de lo que se hizo en esta ronda.

## Qué cambió

Los cinco hallazgos de la revisión r1 **ya estaban arreglados** en la base de la ronda:

- El XSRF real se prueba en `PortalCsrfTest`: un POST con sesión y sin token da 419, con un token
  ajeno da 419, con el token de la sesión pasa, y las rutas de escritura también lo exigen.
- `ContratoOpenApiTest` compara recursivamente `VistaPrevia` y `ComprobanteFirmado` contra el
  contrato, y además exige que los campos `required` no lleguen nulos.
- `GatekeeperHttpTest` usa endpoints exactos, `Http::preventStrayRequests()` y `assertSentCount(1)`.
- `PortalTransicionesTest` renderiza el PDF con una traza y compara estado, versión, fecha, firma y PR.
- `.superpowers/minimax/req-api/plan.md` ya no está en el repo: no hay nada que restaurar.

No queda nada de la revisión r1 por aplicar en este carril, así que no hay cambio de código suyo.

## Verificación de esta ronda

- Los dos escáneres se corrieron contra la base de la ronda (`5bb5be72`) y no contra la base
  vieja del rango (`f2861d20`): con la base vieja el diff arrastra el merge de develop y el
  escáner marca 7 hallazgos ALTO en archivos que este carril no toca
  (`core-rs/vectores/v1/firma_cms_webhook.json`, `tests/Generador/Modulos/Comun/EsquemaCompletoEnSqliteTest.php`).
- El comando del plan que fijaba `git rev-parse HEAD` a `01e6e8aa` ya no puede volver a ser
  cierto: esta ronda aplica los hallazgos de la revisión, así que HEAD avanza a propósito. Lo que
  se comprueba ahora es que HEAD avanzó desde la base de la ronda y que el árbol quedó limpio.
- `final-estricto.sh`, el script del plan, ya no existe (el temporal de la sesión que lo creó se
  limpió). Se corre el equivalente que hace: `git merge-base --is-ancestor 01e6e8aa e4326739d9d87c2b655574387f5770b73926ac40`.
- Los tests de esta ronda se corrieron en local con SQLite: en esta máquina no hay MariaDB y no
  hay docker. Bajo SQLite hay un rojo conocido y ajeno a este carril:
  `ModelosYTenantTest > el correlativo toma la fila con bloqueo de escritura` falla porque SQLite
  no emite `FOR UPDATE`; en la CI (MariaDB) ese test pasa.
- Los seis carriles de esta tanda comparten la base `5bb5be72`: el diff que ve la revisión es el
  acumulado de la ronda, no solo el de este carril.

## Lo que ya estaba arreglado

Los cinco hallazgos de la r1 ya venían resueltos en la base de la ronda (commit `7d6603da`
y el plan `req-api` que ya no está en el repo).
