# Notas del arquitecto: final remoto (4-dic, 06:2x)

Construyó Codex con la opción B: el script `banco-sistema-construye.sh` ejecutó los `verificar.sh` y commiteó
`3a48d67`. El push a #25 dio, para «Bancos de navegador» y «Pint + PHPStan + Pest», `pass`, con el run 47302946514.

## El final remoto literal del plan falla, y el defecto es del plan, no del código

`final-remoto.sh 25 … "RECORRIDOS chromium 52"` sale 1 porque el texto no está en el log. La razón:

- Pest muestra la salida del banco (`$salida`) solo cuando el test falla.
- Con el test en verde, la línea `RECORRIDOS …` nunca llega al log de Actions.

El plan pidió comprobar en el log algo que, con el test aprobado, no aparece. Fue error mío al escribir el plan.

Además, había un defecto en el script (fuera del repo): `gh run view --log | grep -q` con `pipefail` daba un falso «no
contiene» por SIGPIPE. Lo corregí guardando primero el log en una variable. Después de esa corrección, el comando
literal **sigue** fallando, por la razón de arriba.

## Por qué el conteo exacto sí quedó probado

- `tests/LineaOriginalNavegadorTest.php` en `3a48d67` contiene, dentro del test del banco real, la aserción
  `expect($salida)->toContain("RECORRIDOS {$motor} {$esperados}")` con `['chromium' => 52, 'firefox' => 24]`. Está en
  el diff del commit.
- En el run 47302946514 ese test aparece con `✓` («it en Chromium y Firefox: tema que gana, contraste en el render…»,
  32.38 s), dentro de `Tests: 586 passed (3306 assertions)`, con `--fail-on-skipped`.
- Hacia `develop` el motor es solo Chromium, así que el test pasó con `RECORRIDOS chromium 52` en su salida.

Lo registré con un comando distinto, el mismo script con el nombre del test como texto:
`FINAL-REMOTO OK pr=25 head=3a48d67… run=47302946514`. Ese comando comprueba también `headRefOid = HEAD`, que el PR no
venga de un fork y que «Bancos de navegador» aparezca una sola vez y en `pass`.

No se reselló el plan, no se tocó `base.txt` y no se borró nada de `verificacion.txt`.
