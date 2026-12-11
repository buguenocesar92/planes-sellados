# Revisión ronda 2: token-composer-sin-disco

Lo implementado cumple el plan sellado. No encontré nada que deba corregirse.

## La falla de la ronda 1

La ronda 1 rechazó el cambio por una verificación de la tarea 3 que salió en rojo. La corrida volvió a hacerse con el comando corregido que el arquitecto fijó en el plan (excluye `AclDeRedisDelDespliegueTest` y `VersionDeFrankenphpTest`). Esta vez salió con código 0: 189 pruebas pasaron, 40 se saltaron por el entorno y no falló ninguna.

## Contraste con el diff y los tests

- **Tarea 1 (el test):** cubre los 8 casos que pide el plan, con la expresión de `COMPOSER_AUTH` exacta. La corrida en rojo se hizo desde `dev26/base-dispositivos`, una copia del código anterior al cambio: fallan 6 casos y pasan 3. El caso 4 y los dos del caso 8 también pasan con el código viejo, y eso es correcto porque el código viejo ya los cumplía. En verde pasan los 9.
- **El test prueba comportamiento de verdad:** ejecuta la RUN real del Dockerfile con `sh`, un `composer` falso y un entorno armado a mano, de modo que no hereda un `COMPOSER_AUTH` del sistema. Después revisa que nada quede en el directorio de Composer ni en el de trabajo.
- **Tarea 2 (Dockerfile):** ya no hay `cp`, ni `composer config --global`, ni `mkdir "$COMPOSER_HOME"`. El secreto vive solo como variable exportada dentro de la misma RUN y el comentario explica por qué. No se tocó nada más del Dockerfile.
- **Tarea 3 (CI):** el YAML entre comillas simples con `''` produce exactamente la expresión esperada.
  - Los dos `setup-php` llevan `GITHUB_TOKEN: ''`.
  - Desaparecieron `COMPOSER_GH_TOKEN` del `env` y el bloque `composer config`.
  - `actionlint` salió con 0 y el grep salió limpio.
- **Fuera de alcance:** el diff toca solo 3 archivos, que son el test, el `Dockerfile` y `ci.yml`. No hay cambios en `desplegar.yml` ni en `runs-on` o los pins.
- **Commits:** son 3, en español y sin ninguna atribución a la IA.
- **Tarea final:** Pint, PHPStan, `red-team-fuzzer` y `universal-pattern-detector` salieron todos con 0.
- **Seguridad:**
  - No hay secretos en el código: los valores del test son ficticios.
  - El texto de la RUN no lleva el valor del token, así que no aparece en el historial de la imagen.
  - El cambio no abre vectores de inyección, IDOR ni SSRF.

## Observaciones que no bloquean

1. `ComposerEnElBuildTest` y el `WorkflowDeDespliegueTest` de Feature terminan con advertencias de `file_get_contents(/home…` en lugar de verde limpio, aunque las 24 aserciones pasan. El plan dice «verde». Ya ocurría en el código base y el arquitecto lo aceptó en la ronda 1 como un tema del entorno local, así que no lo cuento como cambio. Conviene confirmarlo en CI.
2. No pude comprobar si las funciones globales nuevas del test chocan con otra de `tests/Feature` que tenga el mismo nombre: esta sesión no tiene grep, y el subagente al que se lo pedí tampoco pudo ejecutarlo. Las funciones son `pasosDeLosWorkflows`, `runSinComentarios`, `contenidoDelArbol` y `correrRunDelSecreto`. Con todo `tests/Unit` cargado no hubo «Cannot redeclare», pero el resto de `tests/Feature` no se cargó. Un choque tumbaría la suite completa del CI. Antes del push conviene correr:
   `grep -rnE "function (pasosDeLosWorkflows|runSinComentarios|contenidoDelArbol|correrRunDelSecreto|runDelSecretoDeComposer|workflowsParaElToken)\b" tests`
3. Detalles menores en `tests/Unit/TokenDeComposerSinDiscoTest.php`:
   - Hay dos docblocks seguidos antes de `raizDelRepoDelToken()`, en las líneas 8–31 del archivo nuevo, y el primero queda suelto.
   - `correrRunDelSecreto()` no borra el directorio temporal que crea en `/tmp`, que contiene tokens ficticios.

VEREDICTO: APROBADO
