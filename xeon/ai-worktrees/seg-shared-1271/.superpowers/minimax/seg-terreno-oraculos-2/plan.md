# Plan: seg-terreno-oraculos-2 — oráculos de existencia que quedaban en la API de terreno, dictado estricto y alcance del audio en la línea de tiempo

Repo `seguridad-graneros` (municipal). Worktree `/home/cesar/ai-worktrees/seg-terreno-oraculos-2`, rama
`bugfix/claude-seg-terreno-oraculos-2-20261127`, creada desde `bugfix/claude-seg-terreno-autorizar-20261127`
(`103280f9`). Continúa lo que el carril `seg-terreno-autorizar` dejó en «Fuera de alcance».

## Reglas obligatorias del carril

- MEMORIA: Pest SOLO así (levanta MariaDB y Redis propios del worktree; nunca la base compartida):
  `PEST='flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-terreno-oraculos-2'`
  y SOLO los archivos de test que este plan nombra. Nunca la suite completa.
- PHPStan, Pint y `php -l` SOLO en docker y bajo el mismo candado:
  `PHPD='flock /home/cesar/ai-worktrees/_planes/seg-suite.lock docker run --rm -u 1000:1000 -v /home/cesar/ai-worktrees/seg-terreno-oraculos-2:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app -d memory_limit=2G'`
  (`$PHPD ./vendor/bin/phpstan analyse --memory-limit=2G <archivos>`, `$PHPD ./vendor/bin/pint <archivos>`).
- TODA verificación se registra con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-terreno-oraculos-2 <N|final> [--rojo] '<comando>'`
  (no con `tee`): la compuerta de entrega lee esas marcas. En el comando, escribir el candado y el script completos
  (las variables `PEST`/`PHPD` de arriba son solo abreviaturas de este documento).
- Los avisos `file_get_contents(/app/.env)` de Pest son del entorno (el worktree no tiene ese archivo): no son un fallo
  y no se «arreglan». No crear ese archivo.
- Sin `pkill -f`, sin `migrate:fresh`, sin push, sin `gh`, sin `git stash`, sin cambiar de rama. Sin atribución a IA
  en los commits (mensajes en español, sin `Co-Authored-By`). Commit por tarea con `git commit --only -- <rutas>`.
- No tocar `phpunit.xml`, `routes/`, migraciones ni nada de `~/.claude` (la skill y sus scripts no se editan).
  `vendor/` está sin seguimiento y NO se commitea.
- Los dos tests de aceptación YA ESTÁN COMMITEADOS por el arquitecto y NO se modifican:
  `tests/Feature/TerrenoSinOraculoDeExistenciaTest.php` y `tests/Feature/AudioEnLasCronologiasRespetaElAlcanceTest.php`
  (`.superpowers/minimax/seg-terreno-oraculos-2/aceptacion/` guarda la copia: tampoco se toca).
  Si uno no puede pasar, detenerse y escribir `bloqueo.md`; no editarlos.
- Ningún test EXISTENTE se edita. Si uno falla por el cambio, detenerse y escribir `bloqueo.md` con el nombre del
  test y la aserción.

## Diagnóstico

Estado comprobado por el arquitecto antes de sellar (`$PEST` sobre los dos tests nuevos): `31 failed` en
`TerrenoSinOraculoDeExistenciaTest` + `AudioEnLasCronologiasRespetaElAlcanceTest` (28 y 3). Los que pasan son los
casos legítimos y las protecciones, y deben seguir pasando.

1. **Binding implícito de `{incidente}` — `app/Http/Controllers/Api/PatrulleroController.php:477` (`aceptar`),
   `:486` (`enSitio`), `:495` (`resolver`), `:595` (`recibido`), `:624` (`ruta`).** El binding corre antes que el
   controlador: un id inexistente o en la papelera contesta 404 y uno ajeno 403 (`exigirQueSeaDeLaPatrulla()` `:1214`,
   `exigirQueLaPatrullaLoAtienda()` `:1240`). Es un oráculo de existencia sobre ids correlativos. Además MariaDB lee
   `"12abc"` como 12: hoy `POST /api/patrullero/incidentes/{propio}abc/aceptar` ACEPTA el incidente.
2. **Binding implícito de `{procedimiento}` y `{paso}` — `app/Http/Controllers/Api/ProcedimientoController.php:138`
   (`cumplirPaso`), `:156` (`cerrar`), `:173` (`derivar`), `:202` (`cursarInfraccion`), `:229` (`adjuntarFoto`),
   `:333` (`confirmarPatente`), `:374` (`miniatura`).** Mismo oráculo (404 inexistente, 403 ajeno por
   `verificarQueEsDeSuTurno()` `:512`) y misma lectura laxa (`{propio}abc/cerrar` opera sobre el propio). En
   `cumplirPaso`, `{paso}` también va por binding: un procedimiento AJENO con un paso inexistente contesta 404 en vez
   de 403. El propio docblock de `:498-511` lo reconoce («un id inexistente da 404 en el binding»).
3. **`app/Http/Controllers/Api/AudioController.php:182` (`confirmarDictado`).** Binding de `{audio}`: 404 inexistente,
   403 ajeno.
4. **`AudioController::dictado()` `:128-150`.** `procedimiento_id` e `incidente_id` del cuerpo se leen con `(int)`:
   `"12abc"`, `12.5`, `"12e0"` o `[12]` (`(int)` de un arreglo no vacío es 1) se convierten en un id y se busca ESE
   recurso. Sobre un recurso propio la respuesta es el 422 de la validación posterior; sobre uno ajeno, 403: dos
   respuestas distintas para la misma basura. `deIncidente()`/`deProcedimiento()` (`:63`, `:86`) ya usan
   `ctype_digit` + `find`: es el patrón.
5. **`app/Support/Caso/ArmadorDeCronologia.php:280-290` FILTRA.** `audios()` calcula su propio «alcanza»
   (`procedimiento_id === null || incidente_id !== null || $veProcedimientos`) sin `AlcanceDeIncidentes`. La ficha de
   un incidente con `turno_origen_id` trae los procedimientos de la ronda de ese móvil
   (`Procedimiento::scopeDeLaFichaDe`, `app/Models/Procedimiento.php:422`), estén o no ligados a ESE incidente. Una
   cuenta que es SÓLO «Gestión de riesgo» con `widget_cronologia_de_audio`, `escuchar_audio_de_terreno`,
   `view_any_procedimiento` y `view_procedimiento`, mirando una emergencia a su alcance, recibe en el arreglo la
   TRANSCRIPCIÓN (`texto`) y la URL del audio de un procedimiento ligado a un robo y del de un procedimiento sin
   incidente. `AudioDeTerrenoPolicy::alcanzaElExpediente()` (`app/Policies/AudioDeTerrenoPolicy.php:76-105`) niega esos
   dos audios, pero el texto viaja en el arreglo sin pasar por la policy. Comprobado con el test (3 fallos).
6. **`app/Filament/Widgets/CronologiaDeAudio.php` NO filtra.** `canView()` (`:51-55`) niega a quien es sólo
   emergencias y el widget ni siquiera monta para esa cuenta (403): los tests de protección ya pasan en verde. No se
   toca. `app/Support/Audio/TramosDeAudio.php` no calcula alcance propio: recibe `$tienePermiso` de quien llama.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son arreglos de causa que repiten un criterio ya escrito
  (`ctype_digit` + `find` + autorizar, de `AudioController::deIncidente()`) y reutilizan `AlcanceDeIncidentes`, la clase
  que ya centraliza la regla de alcance; un método privado por controlador basta y no hay variación de comportamiento
  que justifique una abstracción nueva.

## Tarea 1: las rutas de terreno con `{incidente}` no delatan qué incidentes existen

Archivo de producción (único): `app/Http/Controllers/Api/PatrulleroController.php`.

Test (ya commiteado): `tests/Feature/TerrenoSinOraculoDeExistenciaTest.php`.

Paso rojo (registrar ANTES de tocar el controlador; el mismo archivo cubre las tareas 1, 2 y 3):
`verificar.sh seg-terreno-oraculos-2 1 --rojo '<PEST> tests/Feature/TerrenoSinOraculoDeExistenciaTest.php'`

Nuevas firmas (sin binding implícito; los nombres de parámetro de `routes/api.php` NO cambian):

```php
public function aceptar(Request $request, Incidente|string $incidente): JsonResponse
public function enSitio(Request $request, string $incidente): JsonResponse
public function resolver(Request $request, Incidente|string $incidente): JsonResponse
public function recibido(Request $request, string $incidente): JsonResponse
public function ruta(Request $request, string $incidente, OsrmRuta $osrm): JsonResponse
```

Resolución a mano, el mismo criterio en los cinco (extraer a un método privado):

```php
// `ctype_digit` y no el `find` a secas: MariaDB lee «12abc» como 12.
$encontrado = ctype_digit($incidente) ? Incidente::query()->find((int) $incidente) : null;
```

**Corrección del plan (v2, tras el `bloqueo.md` de la ronda 1).** `aceptar` y `resolver` llevan la unión
`Incidente|string` y NO `string` a secas: `tests/Feature/AceptarTrasReasignacionTest.php:124` y
`tests/Feature/ResolverTrasReasignacionTest.php:106` llaman al controlador directamente con un modelo desactualizado
a propósito (la carrera de la reasignación) y no se editan. Con una unión Laravel NO hace binding implícito (el
binding sólo mira parámetros con UNA clase `UrlRoutable`), así que por HTTP sigue llegando el texto de la URL y se
resuelve a mano; el test de aceptación lo comprueba (si hubiera binding volvería el 404). El método que resuelve
(`incidenteDeLaUrl()` o como se llame) devuelve tal cual un `Incidente` ya recibido y busca cuando recibe texto. Dejar
un comentario corto junto a esas dos firmas que diga por qué la unión (las pruebas de la carrera entregan el modelo
que la patrulla tenía en pantalla; por la ruta siempre llega texto). `enSitio`, `recibido` y `ruta` quedan en `string`.

Contrato:
- Un incidente que no se encuentra (inexistente, no numérico: `abc`, `-1`, `1e3`, `12abc`; `0`; en la papelera, que el
  `find` normal ya excluye) responde EXACTAMENTE lo que hoy recibe uno ajeno, nunca 404 ni 500:
  - `aceptar`, `enSitio`, `resolver`, `recibido`: 403 `'Ese incidente no está asignado a tu patrulla.'`
  - `ruta`: 403 `'Ese incidente no lo está atendiendo tu patrulla.'`
- Para un incidente que SÍ existe nada cambia: mismos tres 403 de `exigirQueSeaDeLaPatrulla()` (propio pánico, apoyo,
  ajeno) en el mismo orden, mismo 200, mismos 422. Los textos de los mensajes no se tocan.
- En `resolver()` la autorización (incluida la resolución del incidente) sigue siendo lo PRIMERO, antes de
  `$request->validate()` y antes de decodificar la foto. `transicionar()` sigue comprobando de nuevo.
- La forma sugerida: que `exigirQueSeaDeLaPatrulla()` y `exigirQueLaPatrullaLoAtienda()` reciban el `?Incidente` ya
  buscado (o el string) y devuelvan el `Incidente`, abortando con SU mensaje de «ajeno» cuando es null. Se puede
  resolver de otra forma mientras el contrato se cumpla y no quede la regla escrita cinco veces.
- No tocar `tomarAvisoDeProximidad`, `dejarPasarAvisoDeProximidad`, `panico`, ni `DetalleDeAvisosController::apoyo`
  (ya responden lo mismo exista o no).
- Actualizar los comentarios que dejen de ser ciertos y sumar, donde se resuelve, por qué no hay binding (un id
  inexistente, uno mal escrito y uno ajeno responden lo mismo). Español, tono del archivo, sin borrar la historia que
  cuentan los comentarios existentes.

Verificación (todas con `verificar.sh seg-terreno-oraculos-2 1 '<comando>'`, salida esperada 0):
- `<PEST> tests/Feature/TerrenoSinOraculoDeExistenciaTest.php --filter="un incidente inexistente|un incidente propio|el incidente propio|NO acepta el incidente"`
  → todos verdes (los casos de dictado son de la tarea 3 y este filtro no los incluye).
- `<PEST> tests/Feature/TerrenoAutorizaAntesDeValidarTest.php tests/Feature/ApiPatrulleroTest.php tests/Feature/DesenlaceAlResolverTest.php tests/Feature/DerivacionAlResolverTest.php tests/Feature/CierreGuiadoTest.php tests/Feature/ResolverTrasReasignacionTest.php tests/Feature/FotoDeTerrenoValidacionTest.php tests/Feature/Auditoria/OCostoDeDecodificarFotosTest.php tests/Feature/PatrullasDeApoyoTest.php tests/Feature/TurnoConPanicoAbiertoTest.php tests/Feature/AcuseDeReciboDelDespachoTest.php tests/Feature/AccionIdempotenteTest.php tests/Feature/AceptarTrasReasignacionTest.php`
  → verdes SIN modificar ninguno. (Si alguno de esos archivos no existe, quitarlo del comando y anotarlo.)
- Los tests de la ruta por calle: `grep -rln "incidentes/.*/ruta" tests/Feature` y correr con `<PEST>` los archivos
  que salgan → verdes.
- `<PHPD> ./vendor/bin/phpstan analyse --memory-limit=2G app/Http/Controllers/Api/PatrulleroController.php` → sin errores.
- `<PHPD> ./vendor/bin/pint --test app/Http/Controllers/Api/PatrulleroController.php` → sin diferencias (si las hay,
  correr pint sin `--test` y repetir).

Commit: `Las acciones de terreno sobre un incidente responden lo mismo a un id inexistente que a uno ajeno`
(ruta: `app/Http/Controllers/Api/PatrulleroController.php`).

## Tarea 2: las rutas de terreno con `{procedimiento}` (y `{paso}`) no delatan qué procedimientos existen

Archivo de producción (único): `app/Http/Controllers/Api/ProcedimientoController.php`.

Nuevas firmas:

```php
public function cumplirPaso(Request $request, string $procedimiento, string $paso): JsonResponse
public function cerrar(Request $request, string $procedimiento): JsonResponse
public function derivar(Request $request, string $procedimiento): JsonResponse
public function cursarInfraccion(Request $request, string $procedimiento): JsonResponse
public function adjuntarFoto(Request $request, string $procedimiento): JsonResponse
public function confirmarPatente(Request $request, string $procedimiento, string $foto): JsonResponse
public function miniatura(Request $request, string $procedimiento, string $foto): Response
```

Contrato:
- `verificarQueEsDeSuTurno()` pasa a resolver el procedimiento a mano
  (`ctype_digit($procedimiento) ? Procedimiento::query()->find((int) $procedimiento) : null`) y a devolverlo; sigue
  siendo la PRIMERA sentencia de los siete métodos, antes de `validate()`. Inexistente, no numérico, `0` y ajeno
  responden el mismo 403 `'Ese procedimiento no es de tu turno.'`. Nunca 404 por el procedimiento.
- `{paso}` de `cumplirPaso` se resuelve a mano y DESPUÉS de la pertenencia:
  `ctype_digit($paso) ? PasoProcedimiento::query()->find((int) $paso) : null`; si es null, 404
  (`abort(Response::HTTP_NOT_FOUND)`), que es lo que hoy recibe un paso inexistente sobre el procedimiento propio. Un
  procedimiento ajeno responde 403 exista o no el paso.
- `{foto}` de `miniatura` y `confirmarPatente` queda como está (ya se resuelve a mano, 404 y 403 respectivamente).
- Para el procedimiento propio nada cambia: mismos 200/201/422, mismo JSON, mismas reglas de validación.
- Reescribir el docblock de `verificarQueEsDeSuTurno()` para que siga siendo cierto: ya no hay «404 en el binding»;
  el recurso se resuelve a mano para que inexistente y ajeno respondan lo mismo. Ajustar el comentario de
  `miniatura()`/`confirmarPatente()` sólo si deja de ser cierto.

Verificación (todas con `verificar.sh seg-terreno-oraculos-2 2 '<comando>'`, salida esperada 0):
- `<PEST> tests/Feature/TerrenoSinOraculoDeExistenciaTest.php --filter="un procedimiento inexistente|un procedimiento ajeno|el procedimiento propio|NO cierra el procedimiento|en el procedimiento propio"`
  → todos verdes (los casos de dictado son de la tarea 3 y este filtro no los incluye).
- `<PEST> tests/Feature/TerrenoAutorizaAntesDeValidarTest.php tests/Feature/ApiProcedimientosTest.php tests/Feature/ProcedimientoEnCursoTest.php tests/Feature/EvidenciaSinSenalIdempotenteTest.php tests/Feature/GaleriaDelProcedimientoTest.php tests/Feature/ContratoDeTiposDeProcedimientoTest.php tests/Feature/ContratoDeTiposDeTerrenoTest.php`
  → verdes SIN modificar ninguno.
- Los tests de la patente y de las fotos del procedimiento: `grep -rln "fotos/.*patente\|procedimientos/.*/fotos\|procedimientos/.*/infracciones\|procedimientos/.*/derivar" tests/Feature`
  y correr con `<PEST>` los archivos que salgan y no estén ya en la lista de arriba → verdes.
- `<PHPD> ./vendor/bin/phpstan analyse --memory-limit=2G app/Http/Controllers/Api/ProcedimientoController.php` → sin errores.
- `<PHPD> ./vendor/bin/pint --test app/Http/Controllers/Api/ProcedimientoController.php` → sin diferencias.

Commit: `Las acciones de terreno sobre un procedimiento responden lo mismo a un id inexistente que a uno ajeno`
(ruta: `app/Http/Controllers/Api/ProcedimientoController.php`).

## Tarea 3: confirmar un dictado sin oráculo y `dictado()` con la validación estricta

Archivo de producción (único): `app/Http/Controllers/Api/AudioController.php`.

### 3a. `confirmarDictado()`

Nueva firma: `public function confirmarDictado(Request $request, string $audio): Response`. Resolver a mano
(`ctype_digit($audio) ? AudioDeTerreno::query()->find((int) $audio) : null`). Inexistente, no numérico, `0`, ajeno y
«no es un dictado» responden el mismo 403 `'Ese dictado no es tuyo.'`. El dictado propio se confirma igual que hoy
(204, borra archivo, fila y transcripción, deja la línea en la bitácora). Sigue SIN exigir el interruptor.

### 3b. `dictado()`

Reemplazar los dos `(int) $request->input(...)` por la misma validación estricta de `deIncidente()`/`deProcedimiento()`.
El id del cuerpo sólo se toma como id si es un entero limpio:

```php
// Un entero JSON positivo o un texto de sólo dígitos. Nada de `(int)`: «12abc», 12.5 y [12] no son el 12.
$id = match (true) {
    is_int($valor) => $valor > 0 ? $valor : null,
    is_string($valor) && ctype_digit($valor) => (int) $valor,
    default => null,
};
```

Contrato:
- La estructura no cambia: `filled('procedimiento_id')` manda sobre `filled('incidente_id')`; sin ninguno, 403
  `'Debes especificar un incidente o procedimiento.'`; la autorización sigue ANTES del `validate()`.
- Un id que no es un entero limpio se trata como un recurso que no existe: 403 con el mensaje del recurso
  (`'Ese procedimiento no es de tu turno.'` / `'Ese incidente no está asignado a tu patrulla.'`), sin `errors`, sin
  guardar nada. Ya no llega al 422 de la validación.
- El caso legítimo no cambia: el id como número JSON o como texto de dígitos sigue dando 201.
- `deIncidente()`, `deProcedimiento()`, `descartado()` y `recibirTramo()` NO se tocan.
- Actualizar el docblock de la clase/los comentarios si dejan de ser ciertos.

Verificación (todas con `verificar.sh seg-terreno-oraculos-2 3 '<comando>'`, salida esperada 0):
- `<PEST> tests/Feature/TerrenoSinOraculoDeExistenciaTest.php` → TODOS verdes, 0 fallos (cierra las tareas 1, 2 y 3).
- Volver a correr, con `verificar.sh seg-terreno-oraculos-2 1 '<comando>'` y EXACTAMENTE el mismo texto de comando,
  los comandos de la tarea 1 que la ronda 1 dejó registrados en rojo en `verificacion.txt` (el del filtro
  `"un incidente|el incidente propio|NO acepta el incidente"` y el de los doce archivos existentes): ahora deben salir
  0, para que la compuerta de entrega no vea un par (tarea, comando) en rojo.
- `<PEST> tests/Feature/TerrenoAutorizaAntesDeValidarTest.php tests/Feature/DictadoTest.php tests/Feature/SubidaDeAudioTest.php tests/Feature/EventosDeAudioTest.php tests/Feature/TranscribirAudioTest.php`
  → verdes SIN modificar ninguno.
- `<PHPD> ./vendor/bin/phpstan analyse --memory-limit=2G app/Http/Controllers/Api/AudioController.php` → sin errores.
- `<PHPD> ./vendor/bin/pint --test app/Http/Controllers/Api/AudioController.php` → sin diferencias.

Commit: `Confirmar un dictado no delata cuáles existen y el dictado lee su id sin conversiones laxas`
(ruta: `app/Http/Controllers/Api/AudioController.php`).

## Tarea 4: la línea de tiempo del caso respeta el alcance de incidentes en el audio

Archivos de producción: `app/Support/Caso/ArmadorDeCronologia.php` y, si la regla de lista se escribe ahí (recomendado,
para que siga habiendo UNA regla), `app/Support/Audio/TramosDeAudio.php`. NO tocar `AudioDeTerrenoPolicy`,
`CronologiaDeAudio`, `AlcanceDeIncidentes` ni las vistas.

Test (ya commiteado): `tests/Feature/AudioEnLasCronologiasRespetaElAlcanceTest.php`.

Paso rojo (registrar ANTES de tocar producción):
`verificar.sh seg-terreno-oraculos-2 4 --rojo '<PEST> tests/Feature/AudioEnLasCronologiasRespetaElAlcanceTest.php'`

Contrato de `ArmadorDeCronologia::audios()` — el «alcanza» de cada tramo pasa por `AlcanceDeIncidentes` y da lo mismo
que `AudioDeTerrenoPolicy::alcanzaElExpediente()`:

1. Si `! AlcanceDeIncidentes::soloEmergencias($usuario)`: la expresión de hoy, SIN ninguna consulta extra
   (`CronologiaDelCasoTest` cuenta las consultas: una por fuente, nunca por evento).
2. Si es sólo emergencias:
   - tramo con `incidente_id`: alcanza si `AlcanceDeIncidentes::permite($usuario, <ese incidente>)`. Para el
     `incidente_id` del caso que se está armando se usa el `$incidente` que ya pasó la puerta de entrada; los demás
     se traen en UNA consulta (`Incidente::withTrashed()->with('tipo')->whereKey($ids)->get()`), nunca una por tramo.
     Si el incidente no aparece, NO alcanza (cierra en falla).
   - tramo sólo con `procedimiento_id`: alcanza si `$veProcedimientos` Y
     `AlcanceDeIncidentes::permiteProcedimiento($usuario, <ese procedimiento>)`, con los procedimientos traídos en UNA
     consulta y su `incidente` (con `tipo`) cargado. Sin procedimiento, NO alcanza.
   - tramo sin incidente ni procedimiento: no puede aparecer en esta consulta; si apareciera, queda como hoy.
3. El lazy loading está deshabilitado: no usar `$tramo->incidente` ni `$tramo->procedimiento` sin cargar.
4. Las otras dos ramas de `TramosDeAudio::puedeEscuchar()` (quien grabó y la dotación) NO pasan por el alcance: es la
   doctrina de la Dirección del Trabajo y el test lo fija.
5. Con «no alcanza» y sin esas dos ramas: `puede_escuchar` false, `url` null y `texto` null (el evento del tramo sigue
   saliendo, como hoy para quien no tiene el permiso).

Actualizar el comentario de `audios()` (`ArmadorDeCronologia.php:287-288`), el punto «audio» del docblock de la clase
y, si se toca, el docblock de `TramosDeAudio`, para que cuenten la regla nueva.

Verificación (todas con `verificar.sh seg-terreno-oraculos-2 4 '<comando>'`, salida esperada 0):
- `<PEST> tests/Feature/AudioEnLasCronologiasRespetaElAlcanceTest.php` → 9 verdes, 0 fallos.
- `<PEST> tests/Feature/CronologiaDelCasoTest.php tests/Feature/TodoSobreEsteCasoEnLaFichaTest.php tests/Feature/CronologiaDeAudioTest.php tests/Feature/CronologiaDeAudioSoloEnLaFichaTest.php tests/Feature/TramosDeAudioTest.php tests/Feature/AudioEnLaFichaDelProcedimientoTest.php tests/Feature/AudioDeTerrenoAlcanceDelIncidenteTest.php tests/Feature/PermisosDeAudioTest.php tests/Feature/GestionDeRiesgoPuertasTest.php tests/Feature/PoliciesCubrenTodoTest.php`
  → verdes SIN modificar ninguno.
- `<PHPD> ./vendor/bin/phpstan analyse --memory-limit=2G app/Support/Caso/ArmadorDeCronologia.php app/Support/Audio/TramosDeAudio.php` → sin errores.
- `<PHPD> ./vendor/bin/pint --test app/Support/Caso/ArmadorDeCronologia.php app/Support/Audio/TramosDeAudio.php` → sin diferencias.

Commit: `La línea de tiempo del caso respeta el alcance de incidentes: gestión de riesgo no lee la transcripción de un robo`
(rutas: los archivos de producción tocados).

## Tarea 5: CHANGELOG y documentación al día

Archivo: `CHANGELOG.md`, sección `## [Sin publicar]`, bajo `### Seguridad` (junto a las dos entradas del carril
anterior, mismo estilo: negrita con el titular, prosa en español para quien opera el sistema). DOS entradas:
1. La API de terreno ya no delata qué incidentes, procedimientos o dictados existen en NINGUNA de sus rutas: aceptar,
   llegar, resolver, acusar recibo y pedir la ruta de un incidente; cumplir un paso, cerrar, derivar, cursar una
   infracción, adjuntar o ver una foto y confirmar una patente de un procedimiento; y confirmar un dictado responden
   lo mismo (403) a un id inexistente, mal escrito o en la papelera que a uno ajeno (antes 404). Un id con basura
   detrás del número («12abc») ya no se lee como el 12. El dictado lee el id de su recurso sin conversiones. La app de
   terreno ya trataba 403 y 404 igual: no requiere actualización. **Al desplegar:** nada.
2. La línea de tiempo del caso respeta el alcance de «Gestión de riesgo» en el audio: en la ficha de una emergencia
   nacida del pánico de un móvil ya no entrega la transcripción ni el enlace del audio de procedimientos de esa ronda
   que están fuera de su alcance (ligados a otro incidente o sin incidente). Quien grabó y la dotación conservan su
   derecho. **Al desplegar:** nada.

Documentación: `grep -rn "404" docs README.md | grep -i "patrullero\|terreno\|procedimiento\|incidente"`; si alguna
línea describe el 404 viejo de estas rutas, corregirla; si no hay, no tocar nada más.

Verificación (con `verificar.sh seg-terreno-oraculos-2 5 '<comando>'`, salida esperada 0):
- `<PEST> tests/Feature/DocumentacionAlDiaTest.php` → verde.

Commit: `CHANGELOG: oráculos de existencia restantes de la API de terreno y alcance del audio en la línea de tiempo`.

## Verificación final

Con `verificar.sh seg-terreno-oraculos-2 final '<comando>'`, salida esperada 0 en cada uno:
- `<PEST> tests/Feature/TerrenoSinOraculoDeExistenciaTest.php tests/Feature/AudioEnLasCronologiasRespetaElAlcanceTest.php tests/Feature/TerrenoAutorizaAntesDeValidarTest.php tests/Feature/AudioDeTerrenoAlcanceDelIncidenteTest.php tests/Feature/DocumentacionAlDiaTest.php`
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`
- `git status --porcelain --untracked-files=no` sin salida (todo commiteado).

## Fuera de alcance

- **Audio suelto** (sin incidente ni procedimiento) concedido a «Gestión de riesgo» con el permiso
  (`AudioDeTerrenoPolicy.php:90-92`): NO se cambia; es una decisión para César.
- `CronologiaDeAudio` (no filtra: sólo quedan sus tests de protección), `AudioDeTerrenoPolicy`, `AlcanceDeIncidentes`.
- Que la línea de tiempo LISTE (folio, tipo y estado, sin enlace ni fotos) los procedimientos de la ronda fuera del
  alcance de gestión de riesgo: es otro hallazgo, se reporta y no se toca acá.
- `routes/`, migraciones, `phpunit.xml`, la app de terreno (`resources/app-terreno`), Android.
- `DetalleDeAvisosController::apoyo`, los avisos de proximidad, `deIncidente()`/`deProcedimiento()` (ya resueltos).
- Push, PR, `gh`, suite completa.

PLAN_LISTO
