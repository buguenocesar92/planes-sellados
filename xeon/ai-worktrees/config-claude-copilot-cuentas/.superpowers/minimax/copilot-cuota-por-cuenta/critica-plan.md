Hice la revisión contrastando el plan con `bin/copilot-worker`, `proveedores.sh` (`_copilot_cuenta`, `copilot_lectura`, `consultar`), `criticos.sh` (`_critico_copilot`, `criticar_plan`), `comun.sh`, el hook `arquitecto-sesion.sh`, `_accion_estado`, `calidad.bats`, `aislar.bash`, `hooks.bats` y el `setup` de `criticos.bats`. Las rutas y líneas que cita el plan coinciden con el código. Encontré cuatro tests que pasarían con la implementación mal hecha y un punto ambiguo.

1. **cpc4 no comprueba el rc 4 dentro de `consultar`.** Hoy el rc 4 no es 3, y el texto del mock («cuota mensual agotada (HTTP 402)») no calza con `_ARQ_PATRON_CUOTA_DEFECTO` (`comun.sh:77`). Si el constructor no implementa la rama rc 4 en `consultar`, la cuenta 1 cae en «otro rc» (`proveedores.sh:1011-1013`: `error`, `hubo_error=1`), la cuenta 2 responde y la función sale 0. cpc4 quedaría verde aunque `consultar` nunca marque la cuota mensual; cpc1 sí lo prueba, pero solo en el crítico.
   **Corrección:** agregar a cpc4 estas aserciones:
   - `grep -qx "mes:$(date -u +%Y-%m)" "$XDG_STATE_HOME/minimax-arquitecto/cuota/copilot-buguenocesar92-gpt-6.1-sol"`
   - `grep -q 'revisar copilot-buguenocesar92-gpt-6.1-sol cuota-mes' "$(estado)/consultas.log"`
   - `! grep -q 'revisar copilot-buguenocesar92-gpt-6.1-sol error' "$(estado)/consultas.log"`

2. **cpc17 corre con la compuerta apagada, así que no prueba nada.** El plan pone cpc17 en la lista del `unset COPILOT_CUENTA2_HABILITADA`. Sin la compuerta, `_copilot_cuentas` devuelve una sola cuenta, y `copilot-cuentas = "buguenocesar92"` se cumple aunque el éxito no corte el bucle.
   **Corrección:** pasar cpc17 a la lista que hace `export COPILOT_CUENTA2_HABILITADA=1`.

3. **cpc12 y cpc13 no prueban la regla de entidad para la cuenta 2.** Los dos corren sin la compuerta:
   - En cpc13 (`COPILOT_CUENTA=cbuguenom3lla` en un repo municipal), el `status 1` sale de la compuerta, no del veto de entidad. Pasaría aunque `_copilot_cuentas` aceptara `cbuguenom3lla` en muni.
   - cpc12 («nunca lista la cuenta 2») se cumple trivialmente si la cuenta 2 está desactivada.

   **Corrección:** en cpc12 y en el caso `cbuguenom3lla` de cpc13, `export COPILOT_CUENTA2_HABILITADA=1` antes del `run`, y sacar los dos tests de la lista del `unset`.

4. **La segunda parte de cpc24 (`consultar`) no prueba nada.** La primera parte (crítico) deja `copilot-buguenocesar92-gpt-6.1-sol` con un epoch de 30 min por el timeout. En la segunda, `en_enfriamiento` salta a `buguenocesar92`, y `cbuguenom3lla` ya tiene su marca `mes:`, así que el worker no se llama. La aserción sobre la marca mensual pasa sin ejecutar la rama de timeout de `consultar`.
   **Corrección:** antes de la segunda parte:
   - hacer `rm -f "$XDG_STATE_HOME/minimax-arquitecto/cuota/copilot-buguenocesar92-gpt-6.1-sol"` y `: > "$HOME/mockout/copilot-cuentas"`;
   - fijar explícitamente `ARQUITECTO_CADENA=copilot`;
   - después del `run`, agregar `[ "$(paste -sd' ' "$HOME/mockout/copilot-cuentas")" = "buguenocesar92" ]` y `grep -q 'revisar copilot-buguenocesar92-gpt-6.1-sol timeout' "$(estado)/consultas.log"`, además de la aserción `mes:` que ya está.

5. **Paso ambiguo en cpc24.** «Luego lo mismo con el `run bash -c '…consultar…'` de cpc4» no dice si se repiten `ARQUITECTO_CADENA=copilot`, `COPILOT_CUENTA=buguenocesar92` y el mock. Un implementador sin criterio propio puede reutilizar el entorno del primer `run` o rehacerlo.
   **Corrección:** escribir literal la preparación de la segunda parte (la del punto 4), sin remitir a cpc4.

CRITICA: OBJECIONES
