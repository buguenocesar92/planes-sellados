# Anexo de la ronda 2 del carril x197-github-r2

Este anexo no cambia el plan sellado: es la nota de lo que se hizo en esta ronda.

## Qué cambió

El hallazgo 1 (un PR mergeado contra cualquier rama despliega el requerimiento) **ya estaba
arreglado en el código**: `ClienteGitHub::prsDeRama()` devuelve `base_ref` y el sincronizador solo
toma en cuenta el PR cuya base es la rama configurada. Lo que faltaba era el test, y se agregó:

- `tests/Generador/Modulos/Requerimientos/SincronizarTrazasTest.php`: un PR mergeado con
  `base_ref` de otra rama deja el requerimiento en construcción, no vincula la traza y no registra
  ninguna transición de despliegue. Se comprobó la sensibilidad: quitando el filtro por rama base,
  el test cae.

El hallazgo 2 (el job del webhook no toleraba la carrera) **ya estaba arreglado y con test**:
`SincronizarTraza::handle()` captura `TransicionRechazada` y solo la tolera cuando el requerimiento
ya no está en construcción.

## Verificación de esta ronda

- Los dos escáneres se corrieron contra la base de la ronda (`5bb5be72`) y no contra la base
  vieja del rango (`fc4266e2`): con la base vieja el diff arrastra el merge de develop y el
  escáner marca 7 hallazgos ALTO en archivos que este carril no toca
  (`core-rs/vectores/v1/firma_cms_webhook.json`, `tests/Generador/Modulos/Comun/EsquemaCompletoEnSqliteTest.php`).
- El comando del plan que fijaba `git rev-parse HEAD` a `2f8aa5c3` ya no puede volver a ser
  cierto: esta ronda aplica los hallazgos de la revisión, así que HEAD avanza a propósito. Lo que
  se comprueba ahora es que HEAD avanzó desde la base de la ronda y que el árbol quedó limpio.
- `final-estricto.sh`, el script del plan, ya no existe (el temporal de la sesión que lo creó se
  limpió). Se corre el equivalente que hace: `git merge-base --is-ancestor 2f8aa5c3 e4326739d9d87c2b655574387f5770b73926ac40`.
- Los tests de esta ronda se corrieron en local con SQLite: en esta máquina no hay MariaDB y no
  hay docker. Bajo SQLite hay un rojo conocido y ajeno a este carril:
  `ModelosYTenantTest > el correlativo toma la fila con bloqueo de escritura` falla porque SQLite
  no emite `FOR UPDATE`; en la CI (MariaDB) ese test pasa.
- Los seis carriles de esta tanda comparten la base `5bb5be72`: el diff que ve la revisión es el
  acumulado de la ronda, no solo el de este carril.

## Lo que ya estaba arreglado

El arreglo del código de los dos hallazgos de la r1 ya estaba en la base de la ronda; al
hallazgo 1 le faltaba el test, que se agregó.
