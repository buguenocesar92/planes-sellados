## Crítica del plan `portal-registro-cerrado-r5`

No encontré ninguna objeción que bloquee el plan. Lo contrasté con el código real.

**Lo que confirmé:**
- **Corrección de la r4.** `pest.sh` reenvía `"$@"` tal cual a Pest (`~/.local/state/portal-pest/pest.sh:27`), así que `--colors=never` llega. `verificar.sh` ejecuta el comando con `bash -c` desde la raíz del repo (`verificar.sh:112,175`), de modo que los `<<<`, las sustituciones `$(…)` y las rutas relativas (`chk.sh`, `config/legal.php`) funcionan. Ningún comando lleva comillas simples que rompan el `'<cmd>'`.
- **Expresión `Tests:[^0-9]*6 passed`.** No acepta «16 passed»: el `[^0-9]*` no puede saltarse un dígito.
- **Los 4 fallos de `AltaTest` dependen del entorno.** `phpunit.xml:59` fuerza `REGISTRY_HOST=registry-test`, que en el carril del host no existe. `r3/bloqueo.md` guarda los cuatro nombres y el texto «No pudimos leer los planes», y la comprobación `alta.planes.0.codigo` coincide con `AltaTest.php:53`.
- **La guarda de `AltaTest.php:254-259`.** Exige que `config/legal.php` no contenga `env(`, y el archivo actual (`config/legal.php:20-28`) no lo tiene. La clave quedó en `config/portal.php:20` con `filter_var(..., FILTER_VALIDATE_BOOL)`, y el middleware compara estrictamente `!== true` (`RegistroPublicoHabilitado.php:34`). Con eso falla cerrado y no puede abrir sin los textos aprobados (la comprobación de textos va antes, `:29`).
- **La suite sigue con el registro abierto sin tocar `phpunit.xml`.** Ya fuerza `PORTAL_REGISTRO_ABIERTO=true` (`phpunit.xml:43`), que entró en 0aa7290, así que la lista de 7 rutas del paso 1 es correcta. `e2e/bin/levantar-e2e:35` también pasa `-e PORTAL_REGISTRO_ABIERTO=true`.
- **El `.env` vacío que crea `pest.sh:14`.** No ensucia `git status` porque `.env` y `.superpowers/` están en `.gitignore:12,54`.
- **Tests de aceptación.** Los 6 de `RegistroCerradoPorConfiguracionTest.php` cubren el cierre por omisión, el valor «no», el 503 sin crear cuenta, la apertura con ambas condiciones, que la variable no abre sin textos y el valor de `.env.example`. El test de «abierto» hace que el de «cerrado» no pase en vacío.
- **Seguridad.** No hay entradas del usuario nuevas ni secretos en el plan. `pest.sh` no imprime la credencial.

**Observaciones menores, opcionales:**
- En la verificación de la línea 87, `Tests:.*4 failed.*18 passed` es más laxa que las otras: aceptaría «14 failed». Con 22 tests en total no puede dar un falso verde, pero para ser coherente podría quedar como `Tests:[^0-9]*4 failed, 18 passed`.
- Los escáneres de la Tarea final se corren sobre `.` y no sobre el diff. Si ya hay hallazgos previos en el repo saldrán 1 y el carril se detiene con `bloqueo.md`. El plan ya lo prevé (decide el arquitecto), pero podría costar otra ronda sin que haya un defecto propio.
- Como dice el plan, el alta de plan (`routes/app.php:86-109`) y `maquetas.cotizar` no pasan por el middleware. Por eso la PR #62 no debe mergearse hasta que César decida; ese bloqueo depende del arquitecto, no de este plan.

CRITICA: SIN_OBJECIONES
