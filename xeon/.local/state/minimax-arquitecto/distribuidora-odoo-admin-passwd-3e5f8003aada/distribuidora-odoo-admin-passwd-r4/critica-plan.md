Revisé el plan contra el código: `tests/test_odoo_conf_seguro.py`, `compose/render_odoo_conf.py`, `compose/docker-compose.yaml`, `docs/INSTALACION.md`, `pyproject.toml` y `verificar.sh`. No encontré nada que bloquee.

**Comprobaciones hechas**
- **Reemplazos:** cada texto a reemplazar existe tal cual y una sola vez. La excepción es el bloque `POSTGRES_*` del compose, que aparece dos veces (`docker-compose.yaml:8-10` y `:32-34`), como dice el plan. El bloque de §1 paso 5 coincide con `INSTALACION.md:44-46`, salto de línea incluido.
- **Cantidad de tests:** hoy hay 22 (6 + 8 + 7 + 1). Con `test_acepta_clave_con_doce_distintos` quedan 23, como esperan las verificaciones.
- **Nueva clave de prueba:** `"clave-falsa-de-prueba-0123456789"` tiene 32 caracteres, 23 de ellos distintos, así que supera los dos umbrales. `CLAVE[:16] + "__DB_NAME__" + CLAVE[16:]` sigue pasando. La clave actual, `"a"*20+"__DB_NAME__"+"b"*20`, tiene solo 9 caracteres distintos y fallaría, así que el cambio hace falta.
- **Límite de 12 distintos:** se prueba por los dos lados. `"0123456789a"*3` (33 caracteres, 11 distintos) se rechaza y `"0123456789ab"*3` (12 distintos) se acepta. Además, el mensaje nuevo no contiene ninguno de los valores rechazados, así que `assertNotIn(valor, …)` no se rompe.
- **Tests que no pasarían con código mal hecho:**
  - Sin `O_NOFOLLOW`, el enlace crea `ajeno.conf` y falla `assertFalse(ajeno.exists())`.
  - Si se deja `O_TRUNC`, o falta el control de `st_nlink`, se trunca `duro-origen.conf` y falla la comparación con `"intacto\n"`.
  - En Linux, abrir un enlace simbólico roto con `O_NOFOLLOW|O_CREAT` da `ELOOP`, que el plan convierte en `SystemExit`.
- **Rojo:** con el código actual fallan justo los cuatro tests nombrados. `verificar.sh:181-185` invierte la salida con `--rojo`, así que el `exit 0` / `exit 1` del comando está bien planteado.
- **Conteos con `grep`:** el de la Tarea 1 da 7 líneas distintas y el de `requerido}` en el compose da 7 (1 + 6).
- **ruff:** no hay configuración de ruff en `pyproject.toml`, así que corren las reglas por defecto, sin E501. Las líneas largas no rompen el chequeo.
- **Seguridad:** no se imprime la clave ni la ruta de destino (solo `strerror`). Lo que queda fuera de alcance (FIFO, `st_uid`) está justificado.

**Observaciones menores (no bloquean)**
1. **La verificación en rojo no rechaza otros fallos.** Un `FAIL` o `ERROR` extra no la tumba. El riesgo es bajo porque la verificación en verde exige que pasen los 23. Si se quiere que sea estricta, se puede agregar antes del `exit 1`: `printf "%s\n" "$out" | grep -E "^(FAIL|ERROR): " | grep -vqE "^FAIL: (test_entorno_necesario|test_rechaza_clave_ausente_corta_o_marcador|test_main_no_escribe_nada_si_falla|test_runbook_sin_gestor_de_bases_ni_yaml_pegado) " && exit 0`.
2. **El runbook nombra un error que no aparece literal.** Dice `POSTGRES_* requerido`, pero Compose mostrará `POSTGRES_DB requerido`, `POSTGRES_USER requerido` o `POSTGRES_PASSWORD requerido`. Se entiende igual. Si se prefieren los nombres exactos, también hay que cambiar la aserción del paso 10 de la Tarea 1.
3. **Docstring desactualizado.** El docstring del módulo de tests (`tests/test_odoo_conf_seguro.py:5`) sigue diciendo "falla si falta, es corta o sigue siendo un marcador". Le falta "repetitiva" y el caso del enlace. Es solo texto.

CRITICA: SIN_OBJECIONES
