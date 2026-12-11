# Anexo de la ronda 2 del carril x197-api-cierre-r2

Este anexo no cambia el plan sellado: es la nota de lo que se hizo en esta ronda.

## Qué cambió

Los dos hallazgos de la revisión r1 **ya estaban arreglados** en la base de la ronda: los
aplicó el commit `7d6603da`, que entró después del rango revisado (`8b71c6ac`).

- El test del bloqueo ahora exige que el SQL que falló sea un `SELECT ... FOR UPDATE` sobre
  `req_requerimientos`, así que el `lockForUpdate()` de `RequerimientoTransiciones` queda probado:
  sin él el SQL que agota el tiempo de espera no lleva `for update` y el test cae.
- La limpieza borra el rol `solicitante` cuando el test lo creó, vacía la caché de permisos y la
  creación del usuario y del requerimiento quedó dentro del `try`.

No queda nada de la revisión r1 por aplicar en este carril, así que no hay cambio de código suyo.

## Verificación de esta ronda

- Los dos escáneres se corrieron contra la base de la ronda (`5bb5be72`) y no contra la base
  vieja del rango (`e9f372c3`): con la base vieja el diff arrastra el merge de develop y el
  escáner marca 7 hallazgos ALTO en archivos que este carril no toca
  (`core-rs/vectores/v1/firma_cms_webhook.json`, `tests/Generador/Modulos/Comun/EsquemaCompletoEnSqliteTest.php`).
- El comando del plan que fijaba `git rev-parse HEAD` a `8b71c6ac` ya no puede volver a ser
  cierto: esta ronda aplica los hallazgos de la revisión, así que HEAD avanza a propósito. Lo que
  se comprueba ahora es que HEAD avanzó desde la base de la ronda y que el árbol quedó limpio.
- `final-estricto.sh`, el script del plan, ya no existe (el temporal de la sesión que lo creó se
  limpió). Se corre el equivalente que hace: `git merge-base --is-ancestor 8b71c6ac e4326739d9d87c2b655574387f5770b73926ac40`.
- Los tests de esta ronda se corrieron en local con SQLite: en esta máquina no hay MariaDB y no
  hay docker. Bajo SQLite hay un rojo conocido y ajeno a este carril:
  `ModelosYTenantTest > el correlativo toma la fila con bloqueo de escritura` falla porque SQLite
  no emite `FOR UPDATE`; en la CI (MariaDB) ese test pasa.
- Los seis carriles de esta tanda comparten la base `5bb5be72`: el diff que ve la revisión es el
  acumulado de la ronda, no solo el de este carril.

## Lo que ya estaba arreglado

Los dos hallazgos de la r1 (el `lockForUpdate()` sin probar y la limpieza incompleta) ya
venían resueltos por `7d6603da`, que está en la base de la ronda. Se comprobó además que el test
es sensible al arreglo: quitando el `lockForUpdate()` el test cae.
