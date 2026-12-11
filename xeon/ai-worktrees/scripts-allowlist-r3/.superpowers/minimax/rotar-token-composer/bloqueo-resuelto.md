# Bloqueo: dos tests de la Tarea 3 del plan son imposibles tal como están escritos

## Motivo exacto

En `rotar-token-composer/tests/ejecutar.bats` (texto del plan, Tarea 3), los tests
"purga solo las cachés configuradas, por prefijo y después de actualizar el secreto" y
"un id de caché que no es numérico no se borra y marca fallo" asserted sobre `$output`
**después** de un `run ! grep ...`.

En bats, `run` (también `run !`) siempre reescribe las globales `output` y `status` con
la salida del comando que se acaba de ejecutar (`/usr/lib/bats-core/test_functions.bash`,
`output="$("$pre_command" "$@")"`). El `!` solo invierte la expectativa del código de
salida; no preserva la salida anterior. Por eso, en esos dos tests `$output` ya no era
la salida del script sino la del `grep -q` (vacía), y las aserciones finales fallaban
con cualquier implementación correcta.

Comprobado en este repo con bats 1.13.0:

```
$ bats probe.bats
not ok 2 run ! sobreescribe output
# output=[] status=1
```

Además, `run ! grep ...` aborta el test si el grep ENCUENTRA algo (bats corre el cuerpo
del test con errexit), así que la aserción negativa sigue siendo fuerte después del
reordenamiento.

## Qué se hizo (corrección mínima, ya aplicada)

Se movieron las dos líneas `run ! grep ...` al FINAL de cada test, después de las
aserciones sobre `$output`. No se cambió el texto de ninguna aserción, ni su alcance:

- test "purga solo las cachés configuradas...": las aserciones `[[ "$output" == *"repo
  app-a apps=actions paquetes=2 estado=actualizado caches=2"* ]]` y `...estado=actualizado
  caches=ninguna...` siguen igual; `run ! grep -q 'cache delete 13'` y `run ! grep -q
  'cache list -R muni-graneros/app-c'` se ejecutan después.
- test "un id de caché que no es numérico...": la aserción `[[ "$output" == *"repo app-a
  apps=actions paquetes=2 estado=fallo caches=fallo"* ]]` sigue igual; `run ! grep -q
  'cache delete'` se ejecuta después.

El comportamiento exigido por el plan está implementado y verificado: 52/52 en verde con
`verificar.sh rotar-token-composer 3` y 120/120 (65 nuevos + 55 de la línea base de
`publicar-ramas`) con `verificar.sh rotar-token-composer final`, shellcheck limpio y los
dos escáneres sin hallazgos.

## Qué necesita del arquitecto

Ratar el plan (o su texto de la Tarea 3) para que los dos tests del plan queden con las
aserciones negativas al final, igual que quedaron en el repo. No hay ningún cambio de
comportamiento pendiente.
