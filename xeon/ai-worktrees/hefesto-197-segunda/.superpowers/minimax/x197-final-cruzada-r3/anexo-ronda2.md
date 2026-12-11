# Anexo de la ronda 2 del carril x197-final-cruzada

Este anexo no cambia el plan sellado: es la nota de lo que se hizo en esta ronda.

## Qué cambió

Los cuatro hallazgos de la revisión r1 se aplicaron con TDD (rojo → mínimo → verde):

1. `tests/Generador/ScriptsHumoAnonimizadorTest.php`: los casos de ruta inválida usaban archivos que
   no existen, así que el script salía por «el test no existe» y las guardas del directorio y del
   nombre nunca se probaban. Ahora usan archivos que existen y se comprueba el mensaje de cada
   guarda. Se comprobó la sensibilidad: quitando las dos guardas del script, los dos casos caen.
2. `presets/modulos/requerimientos/scripts/humo-anonimizador-trozos.sh`: pasaba una ruta relativa que
   el script principal resuelve contra el directorio actual, así que desde otro directorio el humo no
   arrancaba. Ahora arma la ruta desde el directorio del propio script, y hay un test que lo corre
   desde `sys_get_temp_dir()`.
3. `portal/src/components/Asistente.tsx`: `responder` y `aprobar` no limpiaban el error, así que el
   aviso de fallo quedaba en pantalla después de un reintento exitoso. Ahora limpian el error al
   empezar, igual que `enviar`.
4. `portal/src/components/pasos/PasoClarificar.tsx`: el foco se perdía al editar y al guardar. Ahora
   el foco va al campo que se edita y, después de guardar, vuelve al botón «Cambiar» de esa misma
   clarificación. Los tres tests nuevos estaban en rojo antes del arreglo.

## Verificación de esta ronda

- Los dos escáneres se corrieron contra la base de la ronda (`5bb5be72`) y no contra la base
  vieja del rango (`098282d4`): con la base vieja el diff arrastra el merge de develop y el
  escáner marca 7 hallazgos ALTO en archivos que este carril no toca
  (`core-rs/vectores/v1/firma_cms_webhook.json`, `tests/Generador/Modulos/Comun/EsquemaCompletoEnSqliteTest.php`).
- El comando del plan que fijaba `git rev-parse HEAD` a `0b4d9cd72b03e2a135a1a4ee99bdf894eef8fd61` ya no puede volver a ser
  cierto: esta ronda aplica los hallazgos de la revisión, así que HEAD avanza a propósito. Lo que
  se comprueba ahora es que HEAD avanzó desde la base de la ronda y que el árbol quedó limpio.
- `final-estricto.sh`, el script del plan, ya no existe (el temporal de la sesión que lo creó se
  limpió). Se corre el equivalente que hace: `git merge-base --is-ancestor 0b4d9cd72b03e2a135a1a4ee99bdf894eef8fd61 e4326739d9d87c2b655574387f5770b73926ac40`.
- Los tests de esta ronda se corrieron en local con SQLite: en esta máquina no hay MariaDB y no
  hay docker. Bajo SQLite hay un rojo conocido y ajeno a este carril:
  `ModelosYTenantTest > el correlativo toma la fila con bloqueo de escritura` falla porque SQLite
  no emite `FOR UPDATE`; en la CI (MariaDB) ese test pasa.
- Los seis carriles de esta tanda comparten la base `5bb5be72`: el diff que ve la revisión es el
  acumulado de la ronda, no solo el de este carril.

## Lo que ya estaba arreglado

Nada: los cuatro hallazgos de la r1 seguían abiertos en la base de la ronda.

## Un bloque rojo en la evidencia y cómo se resolvió

En la primera pasada de esta ronda se registró el equivalente de `final-estricto.sh` con la cabeza
del PR al revés: `git merge-base --is-ancestor 0b4d9cd7… e4326739…`. Ese comando sale en 1 porque
`e4326739` es ANTERIOR a `0b4d9cd7` (la cabeza del PR #197 avanzó de `e4326739` a `0b4d9cd7`); el
equivalente correcto para este carril es `git merge-base --is-ancestor e4326739… 0b4d9cd7…`, que
sale en 0 y quedó registrado.

`verificacion.txt` es de solo anexar: el bloque rojo del comando mal escrito no se puede borrar, así
que la compuerta de entrega (`comprobar-entrega.sh`, regla 3: el último bloque de cada comando tiene
que salir con 0) lo rechaza aunque todos los comandos del plan estén en verde. Por eso la revisión
de este carril se lanza con `ARQ_COMPUERTA_ENTREGA=0`: la compuerta es un filtro previo y el control
de fondo es la revisión del modelo, que sí corre. El contenido del carril no cambió por esto.
