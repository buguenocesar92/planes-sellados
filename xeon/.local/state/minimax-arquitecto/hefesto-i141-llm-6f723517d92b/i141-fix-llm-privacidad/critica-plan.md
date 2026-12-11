La crítica sale con **objeciones**. El fondo del plan está bien: los bloques «antes» existen tal como dice (`overlay.py:116-146`, `llm.py:16` y `:20`, `ComandoImport.php:31`, `:47` y `:56-57`), y los helpers de los tests existen con esa firma (`col`, `resumen(enums=)`, `binarioDeImport`, `scan(root: Path)`). `llm_view` solo tiene un consumidor (`overlay.py:270`), y la vía HTTP (`api.py:99-107`) también pasa por `extract_ir`. Las fixtures suman las 8 que exige el test: 3 de data-py y 5 de `tests/Generador/fixtures/import`. Lo que falla está en la evidencia TDD y en los criterios.

1. **El rojo de la Tarea 1 anuncia un código de salida que no va a ocurrir.** El paso 2 dice «→ sale 1», pero un `ImportError` al recolectar hace que pytest salga con **2**, no con 1. Además, `verificar.sh --rojo` devuelve 0 cuando el comando falla (`verificar.sh:181-184`). Un implementador literal ve `exit=2`, cree que se desvió, escribe `bloqueo.md` y para.
   **Corrección:** escribir «el comando falla (pytest sale con 2 por error de recolección; `verificar.sh --rojo` devuelve 0)». En el rojo de la Tarea 2, de la misma forma: «Pest sale ≠0».

2. **Un criterio de aceptación contradice a los rojos.** La línea 463 pide «los dos rojos … y todos los verdes … todos con `exit=0`», pero un rojo nunca registra `exit=0`.
   **Corrección:** «los bloques `rojo=1` con `exit≠0`; los bloques `rojo=0` de la Tarea 1 (`1`) y de la Tarea 2 (`2` y `final`) con `exit=0`».

3. **El único rojo de la Tarea 1 no prueba que los tests detecten la fuga.** Falla solo porque falta el símbolo `KNOWN_RAW_TYPES`. Estos tests nunca se ven fallar contra el `llm_view` con fuga: `test_llm_view_no_envia_valores_de_enum_ni_tipos_desconocidos`, `test_extract_ir_no_entrega_marcadores_al_proveedor`, `test_llm_view_solo_deja_nombres_y_tipos`, el `"canino" not in vista` y el test del prompt. Si estuvieran mal escritos y pasaran siempre, nada lo delataría. En zona sensible eso no basta.
   **Corrección:** partir el paso 3 en dos y agregar un segundo rojo entre medio:
   - Primero se aplican solo 3a y 3b (el import de `TYPE_MAP`, `KNOWN_RAW_TYPES`, `llm_raw_type` y el docstring).
   - Rojo 1b, que debe salir ≠0 con fallos de aserción y no de recolección:
     `bash "$S/verificar.sh" i141-fix-llm-privacidad 1 --rojo '~/bin/carga-segura i141-llm-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_overlay.py -k "no_lleva_source or no_envia_valores or solo_deja_nombres or no_entrega_marcadores or prompt_no_promete"'`
   - Después se aplican 3c, 3d y 3e.
   - En el paso 6, ese mismo `-k` en verde antes de la suite completa.

4. **Pint: el plan se contradice con la regla que cita.** Cita `AGENTS.md:153-154`, y la línea 154 dice literalmente «Do not run `vendor/bin/pint --test --format agent`». Aun así, el paso 6 de la Tarea 2 la usa como verde.
   **Corrección:** quitar la cita «(regla de `AGENTS.md:153-154`)» del paso 4. Para el verde hay dos opciones: dejar `--test` declarado como excepción solo de verificación (no modifica nada), o reemplazarlo por `vendor/bin/pint --format agent generador/Consola/ComandoImport.php tests/Generador/Importador/ComandoImportTest.php && git diff --exit-code -- generador/Consola/ComandoImport.php tests/Generador/Importador/ComandoImportTest.php`.

5. **Falta acotar el riesgo que deja el cambio del prompt.** Ahora se le pide al modelo `state_machines: []`, pero `OVERLAY_SCHEMA` (`overlay.py:51-64`) sigue aceptándolas. `merge_overlay` (`overlay.py:197-205`) aplica una máquina si los valores que el modelo adivina coinciden con los reales, por ejemplo `activo` o `inactivo`. O sea, una máquina de estados inventada, sin valores a la vista, puede entrar al IR. Es un problema de integridad, no de privacidad, y el plan prohíbe tocar `merge_overlay` y `extract_ir`.
   **Corrección:** agregar a `## Fuera de alcance` la línea «Descartar en `extract_ir` las `state_machines` que vengan de `AnthropicProvider` (hoy se aplican si los valores adivinados coinciden): PR aparte». Así el riesgo queda registrado y no lo descubre después la revisión.

6. **Detalle del criterio 1:** «más solo commits de `.superpowers/`, si los hay» choca con los chequeos `HEAD~1` y `HEAD~2` del paso 6 de la Tarea 2. Un commit de `.superpowers/` intercalado los rompe.
   **Corrección:** eliminar esa salvedad. El propio plan dice que no se versiona, así que tienen que ser exactamente dos commits consecutivos.

CRITICA: OBJECIONES
