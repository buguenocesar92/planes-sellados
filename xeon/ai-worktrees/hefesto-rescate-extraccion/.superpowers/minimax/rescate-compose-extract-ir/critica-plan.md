## Crítica del plan `rescate-compose-extract-ir`

Revisé el plan contra el código del worktree, en solo lectura. No pude ejecutar comandos, así que **no comprobé los 10 sha256** de los fixtures. Las citas a `NingunCandadoUsaToContainConMensajeTest`, `LosTestsQueEjecutanHerramientasTest`, `phpstan.neon`, `tests/Pest.php` y `README-despliegue.md` (`:169/:178/:269`) vienen de un subagente que tampoco tenía grep ni shell, y algunas las dio sin releer el archivo. Los demás `archivo:línea` sí los abrí: compose endurecido, `DespliegueEndurecidoTest`, `MotorPostgresTest`, `aplicar-motor-db.php`, `completo/Preset.php`, `EjecutarHerramienta`, `Proyecto`, `Registro`, `Exclusiones`, `ContratosDePresetsTest` y `PresetsRealesTest`. Coinciden con lo que cita el plan.

### Objeciones

1. **`idempotente: true` en `presets/rescate/preset.json` rompe un candado que el plan no corre.** `tests/Generador/Nucleo/ContratosDePresetsTest.php:110-112` exige que todo preset con una `EjecutarHerramienta` declare `"idempotente": false`, y `EjecutarHerramienta::esIdempotente()` devuelve `false` (`generador/Operaciones/EjecutarHerramienta.php:100-103`). Con `true` pasa además esto: `:119-145` aplicaría el preset sobre `tests/Generador/fixtures/scaffold-minimo`, que no trae `docker-compose.endurecido.yml`, así que la herramienta sale con 1 y el test se cae con `ErrorDeOperacion`. La verificación de la Tarea 2 y la final no incluyen ese test, así que el verde local tapa un rojo seguro en CI.
   **Corrección:** `"idempotente": false` en el preset.json de la Tarea 2. Agregar `tests/Generador/Nucleo/ContratosDePresetsTest.php` al comando verde de la Tarea 2 y al punto 1 de la verificación final.

2. **Ningún test ejecuta los cambios de la Tarea 3 contra un compose que traiga el rescate.** `composeEndurecido()` lee siempre `base_path('docker-compose.endurecido.yml')` (`tests/Feature/DespliegueEndurecidoTest.php:16-19`), y ese es el compose de la raíz, sin bloque. Por eso `hayRescate()` da siempre `false` en el scaffold y quedan sin ejercitar:
   - las ramas `montajeExento` y `sinSecretoExento` (cambios 7 y 9);
   - las sumas a las listas esperadas (cambios 3, 4 y 5);
   - `serviciosDeAplicacion()` con `worker-rescate`.

   Si el constructor pone mal un `continue`, olvida el `sort` o invierte `hayRescate()`, todo queda en verde. El fallo aparecería recién en el primer proyecto generado con `--con rescate`.
   **Corrección:** agregar a la Tarea 3 un test, por ejemplo en `ComposeExtractIrGeneracionTest.php`, que:
   - genere el compose con rescate (mariadb y postgres);
   - corra `vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/DespliegueEndurecidoTest.php` con `Symfony\Component\Process\Process` en un arreglo, con cwd `base_path()` y env `['HEFESTO_COMPOSE_ENDURECIDO' => <ruta generada>, 'DB_CONNECTION' => 'sqlite']`;
   - exija salida 0.

   Para que funcione, `composeEndurecido()` (y las lecturas de texto de `:129`) tienen que leer `$_SERVER['HEFESTO_COMPOSE_ENDURECIDO'] ?? base_path(...)`. Hace falta además un rojo: el mismo subproceso contra el compose generado con `worker-rescate.volumes[0].read_only=false` debe salir con ≠0. El límite (b) prohíbe `getenv()`/`$_ENV` en tests, así que el plan tiene que autorizar explícitamente leer **esa única** clave.

3. **El validador deja leer el token a un tercer servicio** (zona sensible, y es el contrato con el candado de infra):
   - a) **Regla 7.** Solo mira montajes cuyo `source` contenga `extract-ir` o cuyo `target` empiece con `CARPETA`, y `secrets` cuyo JSON mencione `extract-ir`. Quedan fuera dos vías:
     - un servicio que monte el directorio padre (`${ISLA_SECRETOS}:/s:ro`);
     - un secreto de compose con nombre neutro (`secrets: [foo]` y, arriba, `secrets: foo: file: ${ISLA_SECRETOS}/extract-ir-cliente/token`). El JSON del servicio no menciona `extract-ir` y pasa igual.

     **Corrección:** en la regla 7, (i) resolver cada `secrets` del servicio contra `compose.secrets.<nombre>.file` y marcarlo si contiene `extract-ir-cliente`; (ii) tratar como «toca el token» todo `source` que sea `${ISLA_SECRETOS}` o prefijo de `ORIGEN` (por ejemplo `${ISLA_SECRETOS}`, `${ISLA_SECRETOS}/`); (iii) marcar los volúmenes con nombre o `configs` de nivel superior cuyo `driver_opts.device` o `file` contenga `extract-ir`. Cada caso necesita su variación en el dataset de `cada variación del ok cae en su motivo` (motivo `token_otro_servicio`).
   - b) **Regla 8.** Solo mira `group_add` en los demás servicios. Un tercero con `user: "10001:10001"` (dueño del archivo) o con gid primario `10010` (`user: "1000:10010"`) lee el `0440` sin `group_add`.
     **Corrección:** la regla 8 también marca `grupo_token` cuando cualquier otro servicio tiene en `user` un uid `10001` o un gid `10010`. Agregar las dos variaciones al dataset.

4. **El plan se contradice sobre su estado.** El encabezado dice «BORRADOR… No se sella hasta que pase la crítica» y «Crítica del plan: Pendiente» (`plan.md:3, :101-104`), pero el archivo termina en `PLAN_LISTO` (`:1419`). Un constructor literal tomaría el plan como listo.
   **Corrección:** antes de sellar, reemplazar `:3-9` y `:101-104` por el resultado de esta crítica y las precondiciones ya cumplidas (worktree creado, `vendor/` instalado, línea base corrida y 4B e `import-token-archivo` comprobados), o quitar `PLAN_LISTO` hasta entonces.

5. **Los sha256 no están demostrados en el plan.** El constructor tiene prohibido cambiar el hash (`:129-130`). Si un hash del plan no calza con su bloque (un espacio final o el salto final), la Tarea 1 queda bloqueada sin salida.
   **Corrección:** el arquitecto extrae cada bloque del plan con un comando reproducible (por ejemplo `awk` entre la línea del fixture y su cierre de bloque) y corre `sha256sum` antes de sellar. Anotar ese comando en el plan como la forma de comprobar el fixture.

6. **La verificación final es ambigua.** «Cada comando se registra con `verificar.sh … 3 '<comando>'` y con `verificar.sh … final '<comando>'`» (`:1385-1386`) no dice si va dos veces ni en qué orden. Según la experiencia anotada en memoria (sin comprobar en este repo), la compuerta exige el último verde de cada cadena, y un comando registrado de forma distinta deja un bloque rojo permanente.
   **Corrección:** «Cada comando se registra **una vez** con `bash $S/verificar.sh rescate-compose-extract-ir final '<comando>'`, en serie, en este orden.»

7. **La verificación final omite candados que el cambio afecta.** El punto 1 no incluye `ContratosDePresetsTest` (ver 1). Tampoco cubre ningún test de catálogo o de `new --con` que enumere los opcionales. El subagente no pudo grepear todo el repo: solo confirmó la lista fija de `PresetsRealesTest.php:49-61`.
   **Corrección:** agregar `tests/Generador/Nucleo/ContratosDePresetsTest.php` al punto 1. Antes de sellar, el arquitecto corre `grep -rln "python-fastapi" tests/ docs/ README*.md CLAUDE.md` y suma al plan cada lista fija que deba incluir `rescate`.

8. **El rojo de la Tarea 3 no prueba el cambio del candado.** El comando rojo sale rojo solo por el test nuevo del README. Los casos nuevos de `DespliegueEndurecidoTest` (`motivo … toBeIn([null,'sin_bloque'])` y `solo worker-rescate consume…`) pasan igual contra la raíz con o sin el cambio.
   **Corrección:** con la objeción 2 resuelta, el rojo de la Tarea 3 incluye el subproceso sobre el compose generado con rescate. Sin los cambios 3 a 9, ese subproceso falla en redes exactas, montajes y secretos.

CRITICA: OBJECIONES
