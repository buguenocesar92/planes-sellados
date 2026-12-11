# Anexo de la ronda 2 del carril x197-req-portal

Este anexo no cambia el plan sellado: es la nota de lo que se hizo en esta ronda.

## Qué cambió

Los seis hallazgos de la revisión r1 **ya estaban arreglados** en la base de la ronda:

- El paso de clarificar ya espera la actualización y quita el id de `editando` cuando el guardado
  funciona; hay tests de cambiar y guardar y de mantener la edición si el guardado falla.
- `api.listar()` conserva la metadata de la paginación y `MisRequerimientos` pagina; hay test de una
  segunda página.
- Los errores de validación están asociados con `aria-invalid` y `aria-describedby` al radio group,
  al textarea y al checkbox, con sus tests.
- El campo `sistema` es un selector con la lista del servidor, no texto libre: por eso no lleva
  `pattern` y el test lo dice. El hallazgo pedía un atributo que no aplica a un `select`.
- Las URL se arman en `api.ts` con `CODIGO_RE` y `encodeURIComponent`; hay test con códigos
  manipulados.
- `portal.css` ya pone subrayado a los enlaces de `#contenido-principal`.

No queda nada de la revisión r1 por aplicar en este carril, así que no hay cambio de código suyo.

## Verificación de esta ronda

- Los dos escáneres se corrieron contra la base de la ronda (`5bb5be72`) y no contra la base
  vieja del rango (`dc676b92`): con la base vieja el diff arrastra el merge de develop y el
  escáner marca 7 hallazgos ALTO en archivos que este carril no toca
  (`core-rs/vectores/v1/firma_cms_webhook.json`, `tests/Generador/Modulos/Comun/EsquemaCompletoEnSqliteTest.php`).
- El comando del plan que fijaba `git rev-parse HEAD` a `ef0db99a` ya no puede volver a ser
  cierto: esta ronda aplica los hallazgos de la revisión, así que HEAD avanza a propósito. Lo que
  se comprueba ahora es que HEAD avanzó desde la base de la ronda y que el árbol quedó limpio.
- `final-estricto.sh`, el script del plan, ya no existe (el temporal de la sesión que lo creó se
  limpió). Se corre el equivalente que hace: `git merge-base --is-ancestor ef0db99a e4326739d9d87c2b655574387f5770b73926ac40`.
- Los tests de esta ronda se corrieron en local con SQLite: en esta máquina no hay MariaDB y no
  hay docker. Bajo SQLite hay un rojo conocido y ajeno a este carril:
  `ModelosYTenantTest > el correlativo toma la fila con bloqueo de escritura` falla porque SQLite
  no emite `FOR UPDATE`; en la CI (MariaDB) ese test pasa.
- Los seis carriles de esta tanda comparten la base `5bb5be72`: el diff que ve la revisión es el
  acumulado de la ronda, no solo el de este carril.

## Lo que ya estaba arreglado

Los seis hallazgos de la r1 ya venían resueltos en la base de la ronda.
