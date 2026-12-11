# Bloqueo: falta la verificación `final` en verificacion.txt

- La tarea 1 está completa: el commit es `8321c54`, el rojo está registrado (`tarea=1 rojo=1`) y el verde también (`tarea=1 exit=0`, 20 tests pasan).
- La primera corrida de `verificar.sh inv-composer-org final '…'` se quedó esperando más de 15 min en
  `carga-segura` (la carga del host andaba entre 17 y 20) y el límite de tiempo del harness la mató. En
  `verificacion.txt` quedó abierto el bloque de la línea 106 (`### VERIFICAR inicio tarea=final`), sin su `fin`.
- Al reintentar, `verificar.sh` respondió: «bloque abierto en verificacion.txt (línea 106 …): la verificación
  anterior se cortó. No se anexa nada: rehaz con un slug r2 y evidencia desde cero.»
- No edité `verificacion.txt`, que es de solo anexar, y tampoco creé el slug r2 (eso exige un plan sellado, y le
  toca al arquitecto).
- Corrí el mismo comando fuera de `verificar.sh` y de `carga-segura`. Es solo informativo y no cuenta como evidencia
  registrada:
  `./vendor/bin/pint --test tests/Feature/RepositoriosDeComposerTest.php && COMPOSER_DISABLE_NETWORK=1 composer validate --no-check-publish --no-check-all --strict`
  → `{"tool":"pint","result":"passed"}` `./composer.json is valid` `exit=0`.

Para destrabarlo, el arquitecto tiene que abrir un slug r2, o decidir cómo cerrar el bloque abierto, y repetir la verificación `final`.
