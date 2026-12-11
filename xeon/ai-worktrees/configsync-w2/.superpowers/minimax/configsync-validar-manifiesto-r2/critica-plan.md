Ya contrasté todo el plan con el código; no encontré nada que lo bloquee. Lo que comprobé:

- **Tarea 4, `tests/test_cli.sh`:** las líneas `:30` y `:50` tienen el patrón `"$([[ -f "$peer/.bashrc" ]]; echo $?)"`, tal como dice el plan. La forma nueva `&& echo 0 || echo 1` evita el aviso SC2319. Solo genera SC2015, que es de nivel info, así que `shellcheck -S warning` no lo reporta.
- **Tarea 4, `tests/test_ci_gitleaks.sh:17`:** la línea coincide carácter por carácter con la que el plan reemplaza. El significado no cambia en ninguna de las tres combinaciones (vacío, suma antes de extraer, suma después de extraer).
- **Tarea 4, `.gitleaks.toml`:** las líneas 10-11 traen el literal. Cambiar 2 líneas por 2 no mueve el rango `:7-21` de «Reglas de trabajo».
  - El `sed -n "/^paths = \[/,/^\]/p"` del paso 6 solo abarca las líneas 22-27, así que no recoge el `"(^|/)"` del texto de la descripción en la línea 18.
  - En el `grep` básico, `(^|/)` se toma como texto literal y cuenta 4 entradas, que es lo que el plan espera.
- **Mutación del paso 5:** `bin/configsync:63` coincide con la expresión del `sed` y del `grep`, con la sangría incluida.
  - Sin la validación, cada aviso de falla de `tests/helpers.sh:14,30` empieza con `FALLA <mensaje>`.
  - Los seis mensajes del bloque (`test_cli.sh:36-51`) empiezan con «con el manifiesto roto», incluido «…y el peer apagado…». Por eso `fallas_bloque=6` sale bien, y la última aserción falla porque push ya escribió `.bashrc` en el peer.
- **Tarea 3:** `ci.yml:51-56` descarga primero, verifica el sha256 en la línea 52 antes de `tar xzf` en la 53, y ya no queda ningún `curl | tar`. Coincide con lo que exige el test.
- **Tarea 1:** `tests/test_manifest_validar.sh` tiene 9 aserciones (bloques 1-8, con el 4 partido en 4a y 4b), como dice el plan.
- **`bin/configsync:61-65`:** valida antes de `cs_peer_reachable`, así que el caso del peer apagado sale con 7, como pide el plan.
- **`.superpowers/`:** está en `.gitignore:5`, y el commit del paso 9 usa `--only` con rutas explícitas, así que no puede colarse el `bin/configsync` mutado.

Tres observaciones que no bloquean:

- El cambio en `test_ci_gitleaks.sh:17` no tiene un rojo por mutación. Sobra porque el significado no cambia.
- Si el rojo del paso 5 no diera 6, el plan sigue igual con la restauración. Eso está bien.
- No ejecuté nada. `red-team-fuzzer` y `gitleaks` en verde son predicciones, no resultados medidos.

CRITICA: SIN_OBJECIONES
