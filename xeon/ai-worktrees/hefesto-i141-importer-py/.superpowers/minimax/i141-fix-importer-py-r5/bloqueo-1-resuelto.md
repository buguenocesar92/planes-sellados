# Bloqueo — i141-fix-importer-py-r5 (constructor Sonnet, 10-dic)

**Falla de entorno previa.** La línea base Pest (último verde de la Tarea 1, con HEAD en `a1d8e040`) salió con exit 1.
Por la regla del plan (Tarea 1, «Línea base PHP») PARO antes de la Tarea 2. No toqué código, configuración ni tests.

- `git rev-parse HEAD`: `a1d8e040bbed6547aae73abec6d8e9910792d776`
- Comando: `~/bin/carga-segura i141-pest-todo -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: UV_OFFLINE=1 vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/ImportadorUniversalTest.php tests/Generador/Importador`
- Resultado: `Tests: 558 warnings (2456 assertions)`, 0 fallos de aserción, exit 1.

## Diagnóstico

Los 558 tests pasan sus aserciones; cada uno emite el mismo warning de PHP y el resultado global es exit 1. Reproducido
fuera de `verificar.sh` con `--display-warnings` sobre `tests/Generador/Importador/EsquemasIrTest.php`:

```
file_get_contents(/home/cesar/ai-worktrees/hefesto-i141-importer-py/.env): Failed to open stream: No such file or directory
at vendor/vlucas/phpdotenv/src/Store/File/Reader.php:73
  8   tests/TestCase.php:11
```

El worktree no tiene `.env` (es un worktree; ese archivo no se versiona). El plan prohíbe tocarlo («Prohibiciones del
constructor»), así que no lo creé. Remedio conocido (memoria `feature-suite-necesita-mariadb-aislada`): copiar
`.env.example` a `.env` en el worktree (y, si hace falta, `APP_KEY` por `sed`); con ese archivo la suite deja de emitir
el warning del dotenv. Lo decide el arquitecto: o se crea antes de relanzar, o el plan lo autoriza.

## Estado de la evidencia (`verificacion.txt` de r5)

- Paso 0 en verde (HEAD = `a1d8e040`, árbol limpio, `uv sync --locked --offline` exit 0, `BASH_MAX_TIMEOUT_MS=3600000`).
- Tarea 1, verdes con exit 0: focal pytest, `pytest -q tests/importer` (segunda corrida, ver abajo), ruff, mypy, bandit,
  rutas, sin `type: ignore|noqa|nosec`.
- Tarea 1, Pest (línea base): exit 1 (este bloqueo). Repetir el mismo comando en verde limpia el par.

## Desviación a revisar: restos de la r1 apartados

La primera corrida de `pytest -q tests/importer` de la Tarea 1 dio exit 1 con 23 fallos, **todos** en los dos tests sin
seguimiento que dejó la r1 (`test_importer_defaults_pii.py`, 12; `test_importer_openapi_endurecimiento.py`, 11): son
tests de las Tareas 2 y 3, que todavía no tienen su código. El plan los declara no confiables y ordena sobrescribirlos
antes de los rojos de las Tareas 2 y 3, pero no previó que existen durante los verdes de la Tarea 1. Los **moví**
(no borré) a `/tmp/claude-1000/i141-restos-r1/` y repetí el mismo comando: exit 0, que queda como último del par.
Al relanzar: las Tareas 2 y 3 escriben esos archivos con el contenido del plan (no hace falta restaurar los restos).

## Salida completa (sin códigos ANSI)

```

   WARN  Tests\Generador\ImportadorUniversalTest
  ! it importa la fixture, verifica y cifra los campos de datos persona… 3.38s  
  ! it importa la fixture, verifica y cifra los campos de datos persona… 2.89s  
  ! it importa la fixture, verifica y cifra los campos de datos persona… 2.79s  
  ! it importa la fixture, verifica y cifra los campos de datos persona… 2.90s  
  ! it importa la fixture, verifica y cifra los campos de datos persona… 2.88s  
  ! it ningún archivo emitido desde supabase contiene valores de sus IN… 2.67s  
  ! it dry-run, solo-ir y reemplazar desde un origen real → file_get_c… 10.92s  
  ! it module add instala el módulo importado y la segunda vez es un no… 3.05s  
  ! it origen inexistente, URL no permitida y slug inválido fallan sin…  0.16s  
  ! it origen inexistente, URL no permitida y slug inválido fallan sin…  0.15s  
  ! it origen inexistente, URL no permitida y slug inválido fallan sin…  0.15s  
  ! it origen inexistente, URL no permitida y slug inválido fallan sin…  0.15s  

   WARN  Tests\Generador\Importador\CiInstalaUvTest
  ! it instala uv antes de Pest con el mismo pin y versión que data-py.… 0.06s  
  ! it el paso de uv solo corre donde existe el importador → file_get_c… 0.03s  

   WARN  Tests\Generador\Importador\ComandoImportTest
  ! it import --desde-ir --json compila el módulo y module verify lo ap… 0.30s  
  ! it --dry-run no escribe nada y devuelve el IR y la lista que emitir… 0.17s  
  ! it --solo-ir escribe solo modulo.ir.json → file_get_contents(/home/… 0.15s  
  ! it sin --reemplazar no pisa un módulo existente; con --reemplazar s… 0.43s  
  ! it los errores van a stderr con salida 1 y no escriben nada with da… 0.15s  
  ! it los errores van a stderr con salida 1 y no escriben nada with da… 0.15s  
  ! it los errores van a stderr con salida 1 y no escriben nada with da… 0.15s  
  ! it los errores van a stderr con salida 1 y no escriben nada with da… 0.16s  
  ! it los errores van a stderr con salida 1 y no escriben nada with da… 0.15s  
  ! it los errores van a stderr con salida 1 y no escriben nada with da… 0.16s  
  ! it los errores van a stderr con salida 1 y no escriben nada with da… 0.15s  
  ! it los errores van a stderr con salida 1 y no escriben nada with da… 0.15s  
  ! it los errores van a stderr con salida 1 y no escriben nada with da… 0.14s  
  ! it importa una fixture real pasando por data-py → file_get_contents… 2.84s  

   WARN  Tests\Generador\Importador\ComandoModuleTest
  ! it list --json vacío cuando no hay módulos → file_get_contents(/hom… 0.15s  
  ! it list --json describe un módulo válido → file_get_contents(/home/… 0.17s  
  ! it verify --json aprueba un módulo íntegro → file_get_contents(/hom… 0.17s  
  ! it verify detecta archivo alterado, no declarado, IR alterado y sym… 0.15s  
  ! it verify detecta archivo alterado, no declarado, IR alterado y sym… 0.16s  
  ! it verify detecta archivo alterado, no declarado, IR alterado y sym… 0.16s  
  ! it verify detecta archivo alterado, no declarado, IR alterado y sym… 0.15s  
  ! it verify detecta archivo alterado, no declarado, IR alterado y sym… 0.15s  
  ! it verify detecta archivo alterado, no declarado, IR alterado y sym… 0.15s  
  ! it acción desconocida, slug inválido o verify sin slug van a stderr… 0.14s  
  ! it acción desconocida, slug inválido o verify sin slug van a stderr… 0.14s  
  ! it acción desconocida, slug inválido o verify sin slug van a stderr… 0.15s  
  ! it acción desconocida, slug inválido o verify sin slug van a stderr… 0.15s  
  ! it verify rechaza un arcop mal formado con exactamente los errores…  0.15s  
  ! it verify rechaza un arcop mal formado con exactamente los errores…  0.16s  
  ! it verify rechaza un arcop mal formado con exactamente los errores…  0.16s  
  ! it verify rechaza un arcop mal formado con exactamente los errores…  0.15s  
  ! it verify rechaza un arcop mal formado con exactamente los errores…  0.16s  
  ! it verify rechaza un arcop mal formado con exactamente los errores…  0.15s  
  ! it verify rechaza un arcop mal formado con exactamente los errores…  0.15s  
  ! it verify rechaza un arcop mal formado con exactamente los errores…  0.15s  
  ! it verify rechaza un arcop mal formado con exactamente los errores…  0.15s  
  ! it verify rechaza un arcop mal formado con exactamente los errores…  0.15s  
  ! it verify rechaza un arcop mal formado con exactamente los errores…  0.16s  
  ! it verify rechaza un arcop mal formado con exactamente los errores…  0.16s  
  ! it verify rechaza un arcop mal formado con exactamente los errores…  0.15s  
  ! it verify rechaza un arcop mal formado con exactamente los errores…  0.15s  
  ! it verify rechaza un arcop mal formado con exactamente los errores…  0.15s  
  ! it verify rechaza un arcop mal formado con exactamente los errores…  0.14s  
  ! it verify rechaza un arcop mal formado con exactamente los errores…  0.15s  
  ! it verify --json aprueba un módulo sin campos ARCOP, cuyo arcop es…  0.15s  
  ! it verify rechaza un arcop bien formado que no coincide con el que…  0.15s  
  ! it verify rechaza un arcop bien formado que no coincide con el que…  0.14s  
  ! it verify rechaza un arcop bien formado que no coincide con el que…  0.14s  
  ! it verify rechaza un arcop bien formado que no coincide con el que…  0.15s  
  ! it verify rechaza un arcop bien formado que no coincide con el que…  0.14s  
  ! it verify rechaza un arcop bien formado que no coincide con el que…  0.15s  
  ! it verify rechaza un arcop bien formado que no coincide con el que…  0.15s  
  ! it verify aprueba el arcop reescrito con el mismo contenido que emi… 0.17s  
  ! it verify aprueba academia, un módulo no veterinario con arcop no v… 0.16s  
  ! it verify aprueba academia, un módulo no veterinario con arcop no v… 0.15s  
  ! it verify aprueba academia, un módulo no veterinario con arcop no v… 0.17s  
  ! it verify aprueba academia, un módulo no veterinario con arcop no v… 0.17s  
  ! it verify aprueba academia, un módulo no veterinario con arcop no v… 0.16s  

   WARN  Tests\Generador\Importador\CompiladorTest
  ! it emite los mismos bytes dos veces y el manifiesto declara cada ar… 0.07s  
  ! it emite los mismos bytes dos veces y el manifiesto declara cada ar… 0.03s  
  ! it emite los mismos bytes dos veces y el manifiesto declara cada ar… 0.03s  
  ! it el mapa ARCOP del manifiesto sale del IR → file_get_contents(/ho… 0.04s  
  ! it compila a presets/modulos/<slug>, sin restos temporales, y el módulo v… 0.05s  
  ! it si el módulo existe falla sin tocarlo, y con reemplazar lo reemp… 0.05s  
  ! it una ruta emitida peligrosa o repetida se rechaza antes de escrib… 0.05s  
  ! it una ruta emitida peligrosa o repetida se rechaza antes de escrib… 0.04s  
  ! it una ruta emitida peligrosa o repetida se rechaza antes de escrib… 0.05s  
  ! it una ruta emitida peligrosa o repetida se rechaza antes de escrib… 0.03s  
  ! it module verify detecta un archivo que el IR ya no emite igual (no… 0.20s  
  ! it el compilador emite modulo.tsp al final del orden fijo y lo decl… 0.04s  
  ! it el compilador emite modulo.tsp al final del orden fijo y lo decl… 0.03s  
  ! it el compilador emite modulo.tsp al final del orden fijo y lo decl… 0.03s  
  ! it module verify detecta un modulo.tsp editado, borrado o editado c… 0.18s  
  ! it module verify detecta un modulo.tsp editado, borrado o editado c… 0.17s  
  ! it module verify detecta un modulo.tsp editado, borrado o editado c… 0.18s  

   WARN  Tests\Generador\Importador\ContratoIrTspTest
  ! it el TypeSpec del IR declara los mismos nombres y valores que el J… 0.05s  
  ! it el candado detecta una propiedad quitada del TypeSpec → file_get… 0.03s  
  ! it el candado detecta un valor de enum agregado solo al TypeSpec →…  0.03s  

   WARN  Tests\Generador\Importador\Emisores\CargaRealRecursoTest
  ! it el formulario carga con los campos editables y sin estado, tenan… 0.05s  
  ! it la tabla carga y las columnas cifradas no se buscan ni se ordena… 0.06s  
  ! it las páginas cargan y Laravel descubre la policy sin registrarla…  0.03s  
  ! it la transición con MFA se niega sin el gate step-up-mfa, también…  0.04s  
  ! it super_admin con Gate::before no salta el step-up MFA de una tran… 0.03s  
  ! it con el step-up completado la transición pasa la verificación ref… 0.03s  
  ! it la transición se hace con permiso, gate y regla del modelo; sin…  0.04s  
  ! it candado: el inspector headless solo mira el primer nivel, así qu… 0.03s  

   WARN  Tests\Generador\Importador\Emisores\ConvivenciaDeEmisoresTest
  ! it el recurso emitido y los modelos reales se cargan juntos en un m… 0.05s  

   WARN  Tests\Generador\Importador\Emisores\EmisoresDeDatosTest
  ! it emite el árbol dorado completo, ordenado y estable with ('veteri… 0.04s  
  ! it emite el árbol dorado completo, ordenado y estable with ('academ… 0.04s  
  ! it todo archivo emitido es PHP válido with ('minimo') → file_get_co… 0.12s  
  ! it todo archivo emitido es PHP válido with ('veterinaria') → file_g… 0.35s  
  ! it todo archivo emitido es PHP válido with ('multitenant_sin_rls')…  0.30s  
  ! it rechaza dos emisores que producen la misma ruta → file_get_conte… 0.03s  
  ! it las migraciones emitidas corren y se revierten en sqlite with ('… 0.05s  
  ! it las migraciones emitidas corren y se revierten en sqlite with ('… 0.04s  
  ! it las migraciones emitidas corren y se revierten en sqlite with ('… 0.03s  
  ! it la PII queda cifrada en la columna y el hash es el HMAC con clav… 0.06s  
  ! it cada tenant ve solo sus filas, sin usuario no ve nada y no se es… 0.04s  
  ! it la máquina de estados, los valores enum y la regla de negocio fu… 0.04s  
  ! it el middleware no toca la base fuera de PostgreSQL → file_get_con… 0.04s  
  ! it en PostgreSQL el middleware fija el tenant del usuario (o vacío)… 0.05s  
  ! it en PostgreSQL el middleware fija el tenant del usuario (o vacío)… 0.03s  
  ! it un IR con inyección no pasa el validador → file_get_contents(/ho… 0.03s  
  ! it forzado por Reflection, ningún emisor llega a emitir with datase… 0.03s  
  ! it forzado por Reflection, ningún emisor llega a emitir with datase… 0.03s  
  ! it forzado por Reflection, ningún emisor llega a emitir with datase… 0.03s  
  ! it forzado por Reflection, ningún emisor llega a emitir with datase… 0.04s  
  ! it el texto libre del IR nunca llega al código y los defaults se es… 0.34s  

   WARN  Tests\Generador\Importador\Emisores\EmisoresUiSinEfectosTest
  ! it ningún emisor de UI escribe a disco, ejecuta procesos ni lee arc… 0.05s  
  ! it ningún emisor de UI escribe a disco, ejecuta procesos ni lee arc… 0.03s  
  ! it ningún emisor de UI escribe a disco, ejecuta procesos ni lee arc… 0.03s  
  ! it ningún emisor de UI escribe a disco, ejecuta procesos ni lee arc… 0.03s  
  ! it ningún emisor de UI escribe a disco, ejecuta procesos ni lee arc… 0.03s  
  ! it los cuatro emisores cumplen la interfaz Emisor → file_get_conten… 0.03s  
  ! it las rutas emitidas para veterinaria no se pisan entre emisores →… 0.03s  

   WARN  Tests\Generador\Importador\Emisores\FastApiModuleEmitterTest
  ! it emite los cuatro archivos Python, iguales al golden → file_get_c… 0.05s  
  ! it sin python-fastapi ni polars no emite nada; con polars sí → file… 0.03s  
  ! it es determinista y todo el Python emitido es sintaxis válida → fi… 0.12s  
  ! it ningún modelo Pydantic ni esquema Polars lleva campos personales… 0.03s  
  ! it el router solo tiene un GET de métricas y una sola entidad lleva… 0.03s  

   WARN  Tests\Generador\Importador\Emisores\FilamentResourceEmitterTest
  ! it emite recurso y tres páginas por entidad, igual al golden → file… 0.04s  
  ! it es determinista y todo lo emitido compila → file_get_contents(/h… 0.39s  
  ! it las columnas de campos cifrados no son searchable ni sortable →…  0.04s  
  ! it el formulario no muestra primaria, tenant, estado ni columnas _h… 0.03s  
  ! it cada tipo IR se mapea a su componente → file_get_contents(/home/… 0.08s  
  ! it la acción con MFA invoca el gate sin pasar por Gate::before, y l… 0.04s  
  ! it sin máquina de estados no emite acciones de transición ni Gate →… 0.04s  
  ! it el nombre libre del módulo entra escapado y el PHP sigue compila… 0.08s  

   WARN  Tests\Generador\Importador\Emisores\GuardiaReservadasTest
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.04s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.04s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.04s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.04s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it un nombre de entidad que es palabra reservada de PHP no se emite… 0.03s  
  ! it Guardia::entidad rechaza la palabra reservada y deja pasar los n… 0.03s  
  ! it un nombre válido parecido a una reservada emite PHP que pasa php… 0.12s  
  ! it un nombre válido parecido a una reservada emite PHP que pasa php… 0.12s  
  ! it un nombre válido parecido a una reservada emite PHP que pasa php… 0.13s  
  ! it un nombre válido parecido a una reservada emite PHP que pasa php… 0.12s  
  ! it un nombre válido parecido a una reservada emite PHP que pasa php… 0.13s  
  ! it cada palabra de la lista rompe de verdad una declaración de clas… 3.60s  
  ! it un campo o una entidad con nombre reservado de Python no se emit… 0.04s  
  ! it un campo o una entidad con nombre reservado de Python no se emit… 0.03s  
  ! it un campo o una entidad con nombre reservado de Python no se emit… 0.03s  
  ! it un campo o una entidad con nombre reservado de Python no se emit… 0.03s  
  ! it un campo o una entidad con nombre reservado de Python no se emit… 0.03s  
  ! it un campo o una entidad con nombre reservado de Python no se emit… 0.03s  
  ! it un campo o una entidad con nombre reservado de Python no se emit… 0.03s  
  ! it en el compilador, una entidad None o un campo from se rechazan a… 0.03s  
  ! it en el compilador, una entidad None o un campo from se rechazan a… 0.03s  
  ! it sin preset de Python, campos from y class siguen emitiendo un mó… 0.12s  
  ! it nombres parecidos a las reservadas de Python dan un models.py qu… 0.10s  
  ! it la lista de Python es exactamente keyword.kwlist del Python 3.12… 0.08s  

   WARN  Tests\Generador\Importador\Emisores\HashYTenantEmitterTest
  ! it emite el trait de hash dorado with ('veterinaria', 'veterinaria'… 0.09s  
  ! it emite el trait de hash dorado with ('academia', 'multitenant_sin… 0.03s  
  ! it emite el scope y el middleware de tenant dorados solo cuando hay… 0.03s  
  ! it minimo no emite trait, scope ni middleware → file_get_contents(/… 0.03s  

   WARN  Tests\Generador\Importador\Emisores\MigracionPortableEmitterTest
  ! it emite las migraciones doradas with ('veterinaria', 'veterinaria'… 0.03s  
  ! it emite las migraciones doradas with ('academia', 'multitenant_sin… 0.03s  
  ! it minimo emite una sola migración sin SQL crudo → file_get_content… 0.03s  
  ! it mapea cada tipo del IR a una columna portable y escapa los defau… 0.08s  
  ! it ordena por claves foráneas, respeta pk con otro nombre y set_nul… 0.03s  
  ! it una autorreferencia no es ciclo → file_get_contents(/home/cesar/… 0.04s  
  ! it rechaza ciclos, set_null sin nullable y FK de tipo incompatible…  0.03s  
  ! it rechaza ciclos, set_null sin nullable y FK de tipo incompatible…  0.03s  
  ! it rechaza ciclos, set_null sin nullable y FK de tipo incompatible…  0.03s  
  ! it toda migración emitida con SQL crudo pregunta por el motor (regl… 0.03s  
  ! it toda migración emitida con SQL crudo pregunta por el motor (regl… 0.03s  
  ! it toda migración emitida con SQL crudo pregunta por el motor (regl… 0.03s  

   WARN  Tests\Generador\Importador\Emisores\ModeloEloquentEmitterTest
  ! it emite los modelos dorados with ('veterinaria', 'veterinaria') →…  0.04s  
  ! it emite los modelos dorados with ('academia', 'multitenant_sin_rls… 0.03s  
  ! it compila la fórmula a PHP canónico with ('round(a * b, 2)', 'roun… 0.03s  
  ! it compila la fórmula a PHP canónico with ('(a+b)/2', '((float) $th… 0.03s  
  ! it compila la fórmula a PHP canónico with ('-a + abs(b)', '-(float)… 0.04s  
  ! it compila la fórmula a PHP canónico with ('max(a, b, 1.5)', 'max((… 0.03s  
  ! it compila la fórmula a PHP canónico with ('a - -b', '(float) $this… 0.03s  
  ! it compila la fórmula a PHP canónico with ('a * 0.5', '(float) $thi… 0.03s  
  ! it compila la fórmula a PHP canónico with ('--a', '-(-(float) $this… 0.03s  
  ! it los menos unarios seguidos emiten PHP que compila with ('--a') →… 0.08s  
  ! it los menos unarios seguidos emiten PHP que compila with ('a - --b… 0.08s  
  ! it los menos unarios seguidos emiten PHP que compila with ('---a')…  0.07s  
  ! it rechaza fórmulas mal formadas o con aridad incorrecta with ('exe… 0.03s  
  ! it rechaza fórmulas mal formadas o con aridad incorrecta with ('a *… 0.03s  
  ! it rechaza fórmulas mal formadas o con aridad incorrecta with ('rou… 0.03s  
  ! it rechaza fórmulas mal formadas o con aridad incorrecta with ('abs… 0.03s  
  ! it rechaza fórmulas mal formadas o con aridad incorrecta with ('min… 0.04s  
  ! it rechaza fórmulas mal formadas o con aridad incorrecta with ('a +… 0.03s  
  ! it rechaza fórmulas mal formadas o con aridad incorrecta with ('(a'… 0.03s  
  ! it rechaza fórmulas mal formadas o con aridad incorrecta with ('a)'… 0.03s  
  ! it rechaza fórmulas mal formadas o con aridad incorrecta with ('c *… 0.03s  
  ! it rechaza fórmulas mal formadas o con aridad incorrecta with ('rou… 0.03s  
  ! it rechaza fórmulas mal formadas o con aridad incorrecta with ('a b… 0.03s  
  ! it rechaza fórmulas mal formadas o con aridad incorrecta with ('1..… 0.03s  
  ! it rechaza fórmulas mal formadas o con aridad incorrecta with ('')…  0.03s  
  ! it rechaza fórmulas mal formadas o con aridad incorrecta with ('a *… 0.03s  
  ! it rechaza fórmulas mal formadas o con aridad incorrecta with ('a *… 0.03s  
  ! it pk con otro nombre: $primaryKey, sin HasUuids y sin ARCOP → file… 0.07s  
  ! it un nombre de relación que pisa un método de Eloquent no se emite… 0.04s  

   WARN  Tests\Generador\Importador\Emisores\NombresYEsquemaTest
  ! it Nombres convierte entre snake y studly → file_get_contents(/home… 0.05s  
  ! it Nombres rechaza entradas que no son identificadores with dataset… 0.03s  
  ! it Nombres rechaza entradas que no son identificadores with dataset… 0.03s  
  ! it Nombres rechaza entradas que no son identificadores with dataset… 0.03s  
  ! it Nombres rechaza entradas que no son identificadores with dataset… 0.03s  
  ! it Nombres rechaza entradas que no son identificadores with dataset… 0.03s  
  ! it Nombres rechaza entradas que no son identificadores with dataset… 0.03s  
  ! it Nombres rechaza entradas que no son identificadores with dataset… 0.03s  
  ! it ArchivoEmitido rechaza rutas absolutas, con .. o con caracteres…  0.03s  
  ! it ArchivoEmitido rechaza rutas absolutas, con .. o con caracteres…  0.04s  
  ! it ArchivoEmitido rechaza rutas absolutas, con .. o con caracteres…  0.03s  
  ! it ArchivoEmitido rechaza rutas absolutas, con .. o con caracteres…  0.03s  
  ! it ArchivoEmitido rechaza rutas absolutas, con .. o con caracteres…  0.03s  
  ! it ArchivoEmitido rechaza rutas absolutas, con .. o con caracteres…  0.03s  
  ! it ArchivoEmitido rechaza rutas absolutas, con .. o con caracteres…  0.03s  
  ! it Esquema lee veterinaria con tipos → file_get_contents(/home/cesa… 0.03s  
  ! it Esquema lee minimo y academia → file_get_contents(/home/cesar/ai… 0.03s  
  ! it Esquema re-valida cada identificador aunque el IR se haya manipu… 0.03s  
  ! it Esquema re-valida cada identificador aunque el IR se haya manipu… 0.03s  
  ! it Esquema re-valida cada identificador aunque el IR se haya manipu… 0.03s  
  ! it Esquema re-valida cada identificador aunque el IR se haya manipu… 0.03s  
  ! it Esquema re-valida cada identificador aunque el IR se haya manipu… 0.04s  
  ! it Esquema re-valida cada identificador aunque el IR se haya manipu… 0.03s  
  ! it Esquema re-valida cada identificador aunque el IR se haya manipu… 0.03s  
  ! it Esquema re-valida cada identificador aunque el IR se haya manipu… 0.03s  
  ! it Esquema re-valida cada identificador aunque el IR se haya manipu… 0.03s  
  ! it Esquema re-valida cada identificador aunque el IR se haya manipu… 0.03s  
  ! it Esquema re-valida cada identificador aunque el IR se haya manipu… 0.03s  
  ! it Esquema re-valida cada identificador aunque el IR se haya manipu… 0.03s  
  ! it Esquema re-valida cada identificador aunque el IR se haya manipu… 0.03s  
  ! it Esquema rechaza un IR válido que no se puede emitir de forma seg… 0.03s  
  ! it Esquema rechaza un IR válido que no se puede emitir de forma seg… 0.03s  
  ! it Esquema rechaza un IR válido que no se puede emitir de forma seg… 0.03s  
  ! it Esquema rechaza un IR válido que no se puede emitir de forma seg… 0.04s  
  ! it Esquema rechaza un IR válido que no se puede emitir de forma seg… 0.03s  
  ! it Esquema rechaza un IR válido que no se puede emitir de forma seg… 0.03s  
  ! it Esquema rechaza un IR válido que no se puede emitir de forma seg… 0.03s  
  ! it Esquema rechaza un IR válido que no se puede emitir de forma seg… 0.03s  
  ! it Esquema lee la clasificación de cada campo y los flags auditable… 0.03s  
  ! it Esquema rechaza una clasificación o un flag de entidad manipulad… 0.03s  
  ! it Esquema rechaza una clasificación o un flag de entidad manipulad… 0.03s  
  ! it Esquema rechaza una clasificación o un flag de entidad manipulad… 0.03s  
  ! it Esquema rechaza una clasificación o un flag de entidad manipulad… 0.03s  
  ! it Esquema rechaza una clasificación o un flag de entidad manipulad… 0.03s  

   WARN  Tests\Generador\Importador\Emisores\PoliticaEmitterTest
  ! it emite una policy por entidad, igual al golden → file_get_content… 0.07s  
  ! it es determinista y cada policy compila → file_get_contents(/home/… 0.12s  
  ! it cada policy declara los cinco permisos Shield y transicionar sol… 0.03s  
  ! it el módulo mínimo produce una sola policy sin transicionar → file… 0.03s  

   WARN  Tests\Generador\Importador\Emisores\ReglasUiTest
  ! it ArchivoEmitido rechaza rutas vacías, absolutas, con .. o caracte… 0.04s  
  ! it ArchivoEmitido rechaza rutas vacías, absolutas, con .. o caracte… 0.03s  
  ! it ArchivoEmitido rechaza rutas vacías, absolutas, con .. o caracte… 0.03s  
  ! it ArchivoEmitido rechaza rutas vacías, absolutas, con .. o caracte… 0.03s  
  ! it ArchivoEmitido rechaza rutas vacías, absolutas, con .. o caracte… 0.03s  
  ! it ArchivoEmitido rechaza rutas vacías, absolutas, con .. o caracte… 0.03s  
  ! it ArchivoEmitido rechaza rutas vacías, absolutas, con .. o caracte… 0.03s  
  ! it ArchivoEmitido rechaza rutas vacías, absolutas, con .. o caracte… 0.04s  
  ! it ArchivoEmitido acepta una ruta relativa normal → file_get_conten… 0.03s  
  ! it Nombres convierte y rechaza lo que no es un nombre → file_get_co… 0.03s  
  ! it identificador y valorEnum rechazan lo que podría romper el códig… 0.03s  
  ! it identificador y valorEnum rechazan lo que podría romper el códig… 0.03s  
  ! it identificador y valorEnum rechazan lo que podría romper el códig… 0.03s  
  ! it identificador y valorEnum rechazan lo que podría romper el códig… 0.03s  
  ! it identificador y valorEnum rechazan lo que podría romper el códig… 0.03s  
  ! it identificador y valorEnum rechazan lo que podría romper el códig… 0.03s  
  ! it identificador y valorEnum rechazan lo que podría romper el códig… 0.03s  
  ! it identificador y valorEnum rechazan lo que podría romper el códig… 0.03s  
  ! it identificador y valorEnum rechazan lo que podría romper el códig… 0.03s  
  ! it identificador y valorEnum aceptan lo válido → file_get_contents(… 0.03s  
  ! it literalPhp devuelve PHP válido que vuelve a ser el mismo texto a… 0.03s  
  ! it etiquetas y kebab → file_get_contents(/home/cesar/ai-worktrees/h… 0.03s  
  ! it clasifica campos cifrados, personales y hashes → file_get_conten… 0.03s  
  ! it belongsToDe y campoTitulo → file_get_contents(/home/cesar/ai-wor… 0.03s  
  ! it ordenTopologico pone primero el destino de cada belongsTo aunque… 0.03s  
  ! it lineasUse ordena como Pint, sin duplicados → file_get_contents(/… 0.03s  

   WARN  Tests\Generador\Importador\Emisores\TestModuloEmitterTest
  ! it emite el test de migraciones y el de módulo, iguales al golden →… 0.05s  
  ! it es determinista, compila y no deja importaciones sin usar with (… 0.11s  
  ! it es determinista, compila y no deja importaciones sin usar with (… 0.12s  
  ! it es determinista, compila y no deja importaciones sin usar with (… 0.13s  
  ! it un módulo sin tenant, sin PII y sin MFA no emite esos tests → fi… 0.03s  
  ! it emite un test de PII por entidad con campos cifrados y uno de MF… 0.03s  
  ! it una entidad que se referencia a sí misma no se llama en bucle →…  0.03s  
  ! it las migraciones esperadas incluyen las tablas pivote de belongsT… 0.03s  

   WARN  Tests\Generador\Importador\Emisores\TypeSpecModuloEmitterTest
  ! it emite el modulo.tsp dorado de veterinaria → file_get_contents(/h… 0.04s  
  ! it emite los mismos bytes dos veces, con el namespace del módulo y…  0.03s  
  ! it emite los mismos bytes dos veces, con el namespace del módulo y…  0.03s  
  ! it emite los mismos bytes dos veces, con el namespace del módulo y…  0.03s  
  ! it la clave de tenant sale en la cabecera solo si el módulo la tien… 0.03s  
  ! it la tabla de tipos cubre los quince tipos lógicos del IR → file_g… 0.03s  
  ! it describe largo, unicidad, default numérico y tabla pivote de aca… 0.04s  
  ! it el literal de texto escapa barra, comillas, interpolación y salt… 0.03s  
  ! it el literal de texto escapa barra, comillas, interpolación y salt… 0.03s  
  ! it el literal de texto escapa barra, comillas, interpolación y salt… 0.03s  
  ! it el literal de texto escapa barra, comillas, interpolación y salt… 0.03s  
  ! it el literal de texto escapa barra, comillas, interpolación y salt… 0.03s  
  ! it el literal de texto escapa barra, comillas, interpolación y salt… 0.03s  
  ! it el literal de texto escapa barra, comillas, interpolación y salt… 0.03s  
  ! it el literal de texto escapa barra, comillas, interpolación y salt… 0.03s  
  ! it un IR con palabras reservadas, dígitos y defaults hostiles sale…  0.03s  
  ! it un default entero que no cabe en int32 no se emite → file_get_co… 0.03s  
  ! it un IR manipulado después del validador no llega al .tsp with dat… 0.03s  
  ! it un IR manipulado después del validador no llega al .tsp with dat… 0.04s  
  ! it un IR manipulado después del validador no llega al .tsp with dat… 0.03s  
  ! it un IR manipulado después del validador no llega al .tsp with dat… 0.03s  
  ! it un IR manipulado después del validador no llega al .tsp with dat… 0.03s  
  ! it un IR manipulado después del validador no llega al .tsp with dat… 0.03s  
  ! it un IR manipulado después del validador no llega al .tsp with dat… 0.03s  

   WARN  Tests\Generador\Importador\EsquemasIrTest
  ! it cada esquema es JSON 2020-12 con su $id y sin propiedades abiert… 0.05s  
  ! it cada esquema es JSON 2020-12 con su $id y sin propiedades abiert… 0.03s  
  ! it cada esquema es JSON 2020-12 con su $id y sin propiedades abiert… 0.03s  
  ! it el IR declara exactamente las propiedades del diseño → file_get_… 0.03s  
  ! it el corpus tiene un esperado por cada inválido y nada más → file_… 0.04s  

   WARN  Tests\Generador\Importador\ModuleAddTest
  ! it copia el módulo, renombra las migraciones con la hora y lo anota… 0.34s  
  ! it con data-py en el proyecto copia también el Python del módulo →…  0.40s  
  ! it la misma versión ya instalada sale 0 sin tocar nada, aunque el á… 0.48s  
  ! it otra versión instalada, conflicto de archivo, árbol sucio, módul… 0.35s  
  ! it otra versión instalada, conflicto de archivo, árbol sucio, módul… 0.37s  
  ! it otra versión instalada, conflicto de archivo, árbol sucio, módul… 0.35s  
  ! it otra versión instalada, conflicto de archivo, árbol sucio, módul… 0.38s  
  ! it otra versión instalada, conflicto de archivo, árbol sucio, módul… 0.40s  
  ! it otra versión instalada, conflicto de archivo, árbol sucio, módul… 0.36s  
  ! it otra versión instalada, conflicto de archivo, árbol sucio, módul… 0.35s  
  ! it registra el ServiceProvider del módulo una sola vez si el módulo… 0.36s  
  ! it registra el middleware de tenant en el grupo web y en la pila au… 0.50s  
  ! it si el proyecto ya registró el middleware a mano, no lo duplica →… 0.35s  
  ! it add sin --proyecto es error de uso → file_get_contents(/home/ces… 0.32s  
  ! it modulo.tsp describe el módulo: no se copia al proyecto ni figura… 0.38s  

   WARN  Tests\Generador\Importador\ModuloTspCompilaTest
  ! it el compilador local es el que fija schemas/typespec/package.json… 0.04s  
  ! it el modulo.tsp de cada IR del corpus compila sin errores ni adver… 0.03s  
  ! it el modulo.tsp de cada IR del corpus compila sin errores ni adver… 0.03s  
  ! it el modulo.tsp de cada IR del corpus compila sin errores ni adver… 0.03s  
  ! it compila un IR con palabras reservadas, valores que empiezan con…  0.03s  
  ! it la compilación detecta un modulo.tsp roto (el test no pasa en va… 0.04s  

   WARN  Tests\Generador\Importador\ModuloTspDerivaTest
  ! it el modulo.tsp emitido declara las mismas entidades, campos y val… 0.04s  
  ! it el modulo.tsp emitido declara las mismas entidades, campos y val… 0.04s  
  ! it el modulo.tsp emitido declara las mismas entidades, campos y val… 0.03s  
  ! it el candado lee bien un IR con palabras reservadas y un default q… 0.03s  
  ! it el candado detecta lo que sobra o falta en el TypeSpec with data… 0.03s  
  ! it el candado detecta lo que sobra o falta en el TypeSpec with data… 0.03s  
  ! it el candado detecta lo que sobra o falta en el TypeSpec with data… 0.03s  
  ! it el candado detecta lo que sobra o falta en el TypeSpec with data… 0.03s  
  ! it el candado detecta lo que sobra o falta en el TypeSpec with data… 0.03s  
  ! it el candado detecta lo que sobra o falta en el TypeSpec with data… 0.03s  
  ! it el candado detecta lo que el IR tiene y el TypeSpec no with data… 0.04s  
  ! it el candado detecta lo que el IR tiene y el TypeSpec no with data… 0.03s  
  ! it el candado detecta lo que el IR tiene y el TypeSpec no with data… 0.03s  
  ! it el candado detecta lo que el IR tiene y el TypeSpec no with data… 0.03s  

   WARN  Tests\Generador\Importador\OrigenYPuenteTest
  ! it rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a gi… 0.04s  
  ! it rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a gi… 0.03s  
  ! it rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a gi… 0.03s  
  ! it rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a gi… 0.03s  
  ! it rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a gi… 0.03s  
  ! it rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a gi… 0.03s  
  ! it rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a gi… 0.04s  
  ! it rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a gi… 0.03s  
  ! it rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a gi… 0.03s  
  ! it rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a gi… 0.03s  
  ! it rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a gi… 0.03s  
  ! it rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a gi… 0.03s  
  ! it rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a gi… 0.03s  
  ! it rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a gi… 0.03s  
  ! it rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a gi… 0.03s  
  ! it rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a gi… 0.03s  
  ! it rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a gi… 0.03s  
  ! it rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a gi… 0.03s  
  ! it rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a gi… 0.04s  
  ! it rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a gi… 0.03s  
  ! it rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a gi… 0.03s  
  ! it rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a gi… 0.03s  
  ! it rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a gi… 0.03s  
  ! it rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a gi… 0.03s  
  ! it clona github con la orden endurecida, entorno mínimo y borra el…  0.03s  
  ! it clona github con la orden endurecida, entorno mínimo y borra el…  0.03s  
  ! it clona github con la orden endurecida, entorno mínimo y borra el…  0.03s  
  ! it un clon fallido o un error del consumidor también borran el tmp…  0.03s  
  ! it un origen local se resuelve con realpath, no se clona ni se borr… 0.03s  
  ! it un origen local inexistente o que no es directorio es error de u… 0.03s  
  ! it el puente corre uv run con argumentos en arreglo y devuelve resu… 0.04s  
  ! it el puente devuelve el resumen como JSON sin convertir un {} vací… 0.03s  
  ! it el puente traduce ok:false y salidas que no son sobre a ErrorDeU… 0.03s  
  ! it el puente traduce ok:false y salidas que no son sobre a ErrorDeU… 0.03s  
  ! it el puente traduce ok:false y salidas que no son sobre a ErrorDeU… 0.03s  
  ! it el puente traduce ok:false y salidas que no son sobre a ErrorDeU… 0.03s  
  ! it el puente traduce ok:false y salidas que no son sobre a ErrorDeU… 0.03s  
  ! it el puente traduce ok:false y salidas que no son sobre a ErrorDeU… 0.03s  
  ! it el puente traduce ok:false y salidas que no son sobre a ErrorDeU… 0.03s  
  ! it el puente traduce ok:false y salidas que no son sobre a ErrorDeU… 0.03s  
  ! it el detalle de un fallo sin sobre se recorta a 500 caracteres → f… 0.03s  
  ! it PuenteDataPy ya no tiene escanear(): el resumen solo viaja como…  0.03s  
  ! it un resumen inválido llega a PHP sin sus valores (data-py real) →… 2.15s  

   WARN  Tests\Generador\Importador\SalidaDeConsolaSeguraTest
  ! it TextoDeTerminal deja el texto ajeno visible e inofensivo with da… 0.07s  
  ! it TextoDeTerminal deja el texto ajeno visible e inofensivo with da… 0.04s  
  ! it TextoDeTerminal deja el texto ajeno visible e inofensivo with da… 0.04s  
  ! it TextoDeTerminal deja el texto ajeno visible e inofensivo with da… 0.03s  
  ! it TextoDeTerminal deja el texto ajeno visible e inofensivo with da… 0.03s  
  ! it TextoDeTerminal deja el texto ajeno visible e inofensivo with da… 0.03s  
  ! it TextoDeTerminal deja el texto ajeno visible e inofensivo with da… 0.03s  
  ! it TextoDeTerminal deja el texto ajeno visible e inofensivo with da… 0.03s  
  ! it TextoDeTerminal deja el texto ajeno visible e inofensivo with da… 0.04s  
  ! it module verify no deja que una clave del IR reescriba la terminal… 0.27s  
  ! it module verify --json sigue siendo JSON cuando la fórmula trae un… 0.16s  
  ! it module verify aguanta un archivo con nombre hostil dentro del mó… 0.29s  
  ! it module list no deja que el nombre de un módulo reescriba la term… 0.29s  
  ! it import --desde-ir no deja que el IR reescriba la terminal → file… 0.16s  
  ! it import --dry-run --json devuelve el nombre del módulo tal cual,<etiquetas>…  0.17s  

   WARN  Tests\Generador\Importador\ValidadorIrTest
  ! it acepta cada IR válido del corpus with ('/home/cesar/ai-worktrees… 0.04s  
  ! it acepta cada IR válido del corpus with ('/home/cesar/ai-worktrees… 0.03s  
  ! it acepta cada IR válido del corpus with ('/home/cesar/ai-worktrees… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('campo_dup… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('cifrado_u… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('decimal_e… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('decimal_s… 0.02s  
  ! it rechaza cada IR inválido con el código esperado with ('default_i… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('dos_prima… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('entidad_d… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('enum_sin_… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('hash_sin_… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('headless_… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('ir_versio… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('maquina_e… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('maquina_e… 0.04s  
  ! it rechaza cada IR inválido con el código esperado with ('maquina_e… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('pii_borra… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('pii_plano… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('pivot_sin… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('propiedad… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('regla_ent… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('regla_ent… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('regla_exp… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('regla_exp… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('regla_exp… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('regla_exp… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('regla_exp… 0.04s  
  ! it rechaza cada IR inválido con el código esperado with ('regla_exp… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('regla_exp… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('regla_exp… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('regla_exp… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('regla_exp… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('regla_exp… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('regla_exp… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('regla_exp… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('regla_exp… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('relacion_… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('relacion_… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('relacion_… 0.04s  
  ! it rechaza cada IR inválido con el código esperado with ('relations… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('sin_entid… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('sin_prima… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('tabla_dup… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('tenant.js… 0.03s  
  ! it rechaza cada IR inválido con el código esperado with ('version_m… 0.03s  
  ! it rechaza lo que no es objeto with (null) → file_get_contents(/hom… 0.03s  
  ! it rechaza lo que no es objeto with ('texto') → file_get_contents(/… 0.03s  
  ! it rechaza lo que no es objeto with ([1, 2]) → file_get_contents(/h… 0.03s  
  ! it los errores de esquema cortan antes de los semánticos → file_get… 0.03s  
  ! it ModuloIr lanza ErrorDeIr con JSON roto y expone el slug de uno v… 0.03s  
  ! it distingue un objeto vacío de un arreglo vacío → file_get_content… 0.04s  
  ! it ModuloIr rechaza relations como objeto aunque PHP lo decodifique… 0.03s  
  ! it las fórmulas no aceptan números con ceros iniciales with dataset… 0.03s  
  ! it las fórmulas no aceptan números con ceros iniciales with dataset… 0.03s  
  ! it las fórmulas no aceptan números con ceros iniciales with dataset… 0.03s  
  ! it las fórmulas no aceptan números con ceros iniciales with dataset… 0.03s  
  ! it las fórmulas no aceptan números con ceros iniciales with dataset… 0.03s  
  ! it cada rama del tokenizador de fórmulas tiene su fixture en el cor… 0.03s  
  ! it cada rama del tokenizador de fórmulas tiene su fixture en el cor… 0.03s  
  ! it cada rama del tokenizador de fórmulas tiene su fixture en el cor… 0.03s  
  ! it cada rama del tokenizador de fórmulas tiene su fixture en el cor… 0.03s  
  ! it cada rama del tokenizador de fórmulas tiene su fixture en el cor… 0.03s  
  ! it cada rama del tokenizador de fórmulas tiene su fixture en el cor… 0.03s  
  ! it cada rama del tokenizador de fórmulas tiene su fixture en el cor… 0.03s  
  ! it cada rama del tokenizador de fórmulas tiene su fixture en el cor… 0.03s  
  ! it cada rama del tokenizador de fórmulas tiene su fixture en el cor… 0.03s  
  ! it un número fuera de rango (1e400 se decodifica como INF) no es nu… 0.03s  
  ! it el error de una fórmula no repite el texto de la fórmula → file_… 0.03s  
  ! it la gramática completa rechaza lo que CompiladorDeRegla rechaza,…  0.03s  
  ! it la gramática completa rechaza lo que CompiladorDeRegla rechaza,…  0.03s  
  ! it la gramática completa rechaza lo que CompiladorDeRegla rechaza,…  0.03s  
  ! it la gramática completa rechaza lo que CompiladorDeRegla rechaza,…  0.03s  
  ! it la gramática completa rechaza lo que CompiladorDeRegla rechaza,…  0.03s  
  ! it la gramática completa rechaza lo que CompiladorDeRegla rechaza,…  0.03s  
  ! it la gramática completa rechaza lo que CompiladorDeRegla rechaza,…  0.04s  
  ! it la gramática completa rechaza lo que CompiladorDeRegla rechaza,…  0.03s  
  ! it la gramática completa rechaza lo que CompiladorDeRegla rechaza,…  0.03s  
  ! it la gramática completa rechaza lo que CompiladorDeRegla rechaza,…  0.03s  
  ! it la gramática completa rechaza lo que CompiladorDeRegla rechaza,…  0.03s  
  ! it la gramática completa rechaza lo que CompiladorDeRegla rechaza,…  0.03s  
  ! it la gramática completa rechaza lo que CompiladorDeRegla rechaza,…  0.03s  
  ! it la gramática completa rechaza lo que CompiladorDeRegla rechaza,…  0.03s  
  ! it la gramática completa rechaza lo que CompiladorDeRegla rechaza,…  0.03s  
  ! it la gramática completa rechaza lo que CompiladorDeRegla rechaza,…  0.03s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.03s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.03s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.04s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.03s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.03s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.03s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.03s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.03s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.03s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.03s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.03s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.03s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.03s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.03s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.04s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.03s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.03s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.03s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.03s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.03s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.03s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.03s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.03s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.03s  
  ! it el validador y CompiladorDeRegla aceptan las mismas fórmulas wit… 0.03s  

  Tests:    558 warnings (2456 assertions)
  Duration: 75.37s

exit=1
```
