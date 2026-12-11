Contrasté el plan con el código del worktree. Estas anclas coinciden con lo que el plan cita:

- `ValidadorIr.php` en `:19-20` («Las cinco reglas condicionales»), `:468-488` y `:547-573`.
- `ir_validation.py` en `:288-325`.
- `security_tagger.py`: `_contains` existe en `:136`.
- `ModeloEloquentEmitter.php` en `:96-100`, `:157-160` y `:280-290`.
- `TestModuloEmitter.php`: `:15`, `:129-133` y `:337-381`; `ejemplo()` devuelve `'texto de prueba'`.
- `ReglasUi.php` en `:56-72`.
- Los helpers `uiIr`, `uiCampo`, `uiPorRuta`, `uiMetodo` y `emisoresSintaxisValida`, y `seOmitePorHerramientaAusente` en `tests/Pest.php:141`.
- `veterinaria.json` (6 campos en `entities[0]`, con el preset `python-fastapi`) y `minimo.json` (sin PII, así que `credencial_headless.json` sí prueba la rama nueva).
- `esperados.json` ya viene ordenado.

Nada en `core-rs/` ni en el overlay depende del enum de clasificación. Quedan dos objeciones de fondo y dos menores:

1. **La Tarea 2, paso 2 bis, no cuadra con la opción B y puede bloquear la compuerta para siempre** (plan:946-954; la opción B está en plan:9-10). El plan dice que en la opción B un script corre los `verificar.sh` literales. Pero el paso 2 bis necesita que el constructor meta un stub entre el primer y el segundo `--rojo`, y lo quite antes del paso 3. Si el script corre los comandos sin esa pausa, pasan tres cosas:
   - el segundo rojo es la misma cadena que el primero, así que vuelve a dar `ImportError`;
   - el verde `... -k falsos_positivos` corre sin el stub y queda en rojo;
   - ese comando no se repite en el paso 7, así que su último resultado queda en rojo y la compuerta no se cierra nunca.

   Además, «al menos 41 fallos» no lo comprueba ningún comando.
   **Corrección:**
   - Repetir literal `~/bin/carga-segura cred-py -- env -C data-py uv run --no-sync pytest -q tests/importer/test_importer_credenciales.py -k falsos_positivos` en los verdes del paso 7 de la Tarea 2.
   - Declarar que el conteo de 41 es evidencia para quien revisa, no un criterio que se verifique solo. Si se quiere comprobar, añadir un comando explícito que cuente los `FAILED` de la salida.
   - O quitar el paso 2 bis si el script de la opción B no admite ediciones entre dos comandos de una misma tarea.

2. **Los escáneres de la verificación final corren sobre todo el repo, no sobre el diff** (plan:1936-1937). El CLAUDE.md global pide pasarlos sobre el diff. Sobre `.`, `red-team-fuzzer` puede salir con 1 por hallazgos anteriores ajenos al cambio, y el plan no dice qué hacer en ese caso. `universal-pattern-detector` excluye `tests/` y hay que pasarle los archivos uno por uno: un «0 archivos analizados» no prueba nada.
   **Corrección:**
   - Correr el detector por archivo: `for f in $(git diff --name-only HEAD~5 HEAD -- '*.php' '*.py' ':!tests' ':!data-py/tests'); do universal-pattern-detector --with-semgrep "$f" || exit 1; done`.
   - Para `red-team-fuzzer`: limitarlo a los archivos del diff si acepta rutas. Si no, añadir una instrucción: un hallazgo alto en un archivo fuera de `git diff --name-only HEAD~5 HEAD` se anota en `reporte.md` y no se corrige; uno dentro del diff obliga a escribir bloqueo.md y parar.

3. **(menor) Un test que pasaría aunque el emisor estuviera mal** (Tarea 4, «un password escrito en claro por fuera del modelo no autentica», plan:1586-1605). `Hash::check('secreto-sintetico', 'secreto-sintetico')` da `false` (o lanza) con cualquier cast, o sin cast. Solo la aserción de `toJson()` toca código emitido. Aun así, el criterio de aceptación de plan:1727-1728 lo presenta como garantía del cambio.
   **Corrección:**
   - Renombrarlo y declararlo prueba de caracterización del framework en los criterios.
   - O añadir una aserción sobre el modelo emitido, por ejemplo que `$usuario->getCasts()['password']` sea `'hashed'`.

4. **(menor) Una aserción vacía en la Tarea 3** (plan:1291). `router.py` nunca menciona nombres de campo (`FastApiModuleEmitter.php:148-201`), así que `not->toContain('api_key')` sobre `router.py` pasa siempre y no fija nada. El criterio final (plan:1946-1947) la cuenta como cubierta.
   **Corrección:** quitar `router.py` de ese criterio, o anotar en el test que es una guarda contra un cambio futuro y no una prueba del arreglo.

CRITICA: OBJECIONES
