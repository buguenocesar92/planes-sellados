# Plan: seg-terreno-autorizar — alcance en el audio de terreno y oráculos de existencia en la API de terreno

Repo `seguridad-graneros` (municipal). Worktree `/home/cesar/ai-worktrees/seg-terreno-autorizar`, rama
`bugfix/claude-seg-terreno-autorizar-20261127` desde `origin/develop` (`b5fd833b`). Hallazgos B-2 y B-3 de la
auditoría del 2026-11-27.

## Reglas obligatorias del carril

- MEMORIA: Pest SOLO así (levanta MariaDB y Redis propios del worktree; nunca la base compartida):
  `PEST='flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-terreno-autorizar'`
  y SOLO los archivos de test que este plan nombra. Nunca la suite completa.
- PHPStan, Pint y `php -l` SOLO en docker y bajo el mismo candado:
  `PHPD='flock /home/cesar/ai-worktrees/_planes/seg-suite.lock docker run --rm -u 1000:1000 -v /home/cesar/ai-worktrees/seg-terreno-autorizar:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app -d memory_limit=2G'`
  (`$PHPD ./vendor/bin/phpstan analyse --memory-limit=2G <archivos>`, `$PHPD ./vendor/bin/pint <archivos>`).
- TODA verificación se registra con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-terreno-autorizar <N|final> [--rojo] '<comando>'`
  (no con `tee`): la compuerta de entrega lee esas marcas. En el comando, escribir el candado y el script completos
  (las variables `PEST`/`PHPD` de arriba son solo abreviaturas de este documento).
- Los avisos `file_get_contents(/app/.env)` de Pest son del entorno (el worktree no tiene ese archivo): no son un fallo
  y no se «arreglan». No crear ese archivo.
- Sin `pkill -f`, sin `migrate:fresh`, sin push, sin `gh`, sin `git stash`, sin cambiar de rama. Sin atribución a IA
  en los commits (mensajes en español, sin `Co-Authored-By`). Commit por tarea con `git commit --only -- <rutas>`.
- No tocar `phpunit.xml`. `vendor/` está sin seguimiento y NO se commitea.
- Los dos tests de aceptación YA ESTÁN COMMITEADOS por el arquitecto y NO se modifican:
  `tests/Feature/AudioDeTerrenoAlcanceDelIncidenteTest.php` y `tests/Feature/TerrenoAutorizaAntesDeValidarTest.php`.
  Si uno no puede pasar, detenerse y escribir `bloqueo.md`; no editarlos.

## Diagnóstico

1. **B-2 — `app/Policies/AudioDeTerrenoPolicy.php:61-68`.** `alcanzaElExpediente()` devuelve `true` en cuanto el audio
   tiene `incidente_id`, sin consultar `App\Support\Despacho\AlcanceDeIncidentes`. Una cuenta que es SÓLO «Gestión de
   riesgo» (alcance: grupo «Emergencias», spec 2026-11-21) y que tenga `escuchar_audio_de_terreno` oye el audio de un
   robo pidiendo `/audios/{ruta}`; con `descargar_audio_de_terreno`, se lo lleva. `FotoPrivadaController.php:133-152`
   sí pasa por la policy del incidente/alcance. La rama «sólo procedimiento» (línea 67) tiene el mismo hueco: mira el
   permiso `view_procedimiento` y no `AlcanceDeIncidentes::permiteProcedimiento()` (un procedimiento sin incidente está
   fuera del alcance de gestión de riesgo, `AlcanceDeIncidentes.php:152-169`).
2. **B-3a — `app/Http/Controllers/Api/PatrulleroController.php:497-516` vs `:540`.** `resolver()` llama a
   `$request->validate()` ANTES de `exigirQueSeaDeLaPatrulla()`: incidente ajeno + cuerpo mal armado contesta 422 con
   el mapa de campos, no 403. Contradice la regla escrita en `ProcedimientoController.php:496-508`.
3. **B-3b — `app/Http/Controllers/Api/AudioController.php:45-60` y `:65-80`.** `deIncidente(Request, Incidente)` y
   `deProcedimiento(Request, Procedimiento)` usan binding implícito: un id inexistente da 404 (el binding corre antes
   que el controlador) y uno ajeno 403. Es un oráculo de existencia. Además el binding deja que MariaDB convierta
   `"12abc"` en `12` (verificado: hoy `POST /api/patrullero/incidentes/{propio}abc/audio` contesta 201). `dictado()`
   (`:98-143`) ya resuelve a mano después de autorizar: es el patrón a seguir.
4. **B-3c — `app/Http/Controllers/Api/ProcedimientoController.php:73`.** `abrir()` valida
   `'incidente_id' => ['nullable','integer','exists:incidentes,id']`: un id inexistente da 422 y uno ajeno 201 (se
   abre sin incidente, porque `:91-93` ya filtra con `$turno->incidentes()->find(...)`). El `exists` sobra y delata.

Estado comprobado por el arquitecto antes de sellar (mismo comando `$PEST` sobre los dos tests nuevos):
`20 failed, 12 warnings`. Fallan exactamente los casos del defecto; los 12 que pasan son los casos legítimos, que
deben seguir pasando.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son cuatro arreglos de causa (un chequeo de alcance que faltaba y
  tres reordenamientos «autorizar antes de validar») que reutilizan `AlcanceDeIncidentes`, la clase que ya centraliza
  la regla; no hay variación de comportamiento ni tres casos nuevos que justifiquen una abstracción.

## Tarea 1: el audio de terreno respeta el alcance de incidentes (B-2)

Archivo: `app/Policies/AudioDeTerrenoPolicy.php` (único archivo de producción de esta tarea).

Test (ya commiteado): `tests/Feature/AudioDeTerrenoAlcanceDelIncidenteTest.php`.

Paso rojo (registrar ANTES de tocar la policy):
`verificar.sh seg-terreno-autorizar 1 --rojo '<PEST> tests/Feature/AudioDeTerrenoAlcanceDelIncidenteTest.php'`

Contrato de `alcanzaElExpediente(AuthUser $authUser, AudioDeTerreno $audio): bool` (sigue privado; `view` y
`download` lo siguen llamando igual; NO cambiar `view`, `download` ni `retain`):

1. `$usuario = $authUser instanceof \App\Models\User ? $authUser : null;`
2. Si `$audio->incidente_id !== null` (cuelgue o no además de un procedimiento):
   - si `! AlcanceDeIncidentes::soloEmergencias($usuario)` → `true` (comportamiento actual intacto, sin consulta
     extra, también con el incidente en la papelera);
   - si no: `$incidente = Incidente::withTrashed()->whereKey($audio->incidente_id)->first();` y devolver
     `$incidente instanceof Incidente && AlcanceDeIncidentes::permite($usuario, $incidente)`. Cierra en falla: sin
     incidente (ni vivo ni en la papelera), `false`.
3. Si `$audio->procedimiento_id === null` (audio suelto, sin expediente) → `true`, como hoy.
   `PoliciesCubrenTodoTest` invoca la policy con un modelo vacío y depende de esto.
4. Sólo procedimiento: `if (! $authUser->can('view_procedimiento')) return false;` (literal `can('view_procedimiento')`
   intacto: `PoliciesCubrenTodoTest` lee los permisos del archivo con una regex). Después, si
   `! AlcanceDeIncidentes::soloEmergencias($usuario)` → `true`; si no,
   `$procedimiento = Procedimiento::query()->whereKey($audio->procedimiento_id)->first();` y devolver
   `$procedimiento instanceof Procedimiento && AlcanceDeIncidentes::permiteProcedimiento($usuario, $procedimiento)`.

No usar relaciones perezosas (`$audio->incidente`): el lazy loading está deshabilitado; consultar como arriba.
Actualizar el docblock de `alcanzaElExpediente()` (hoy dice «El de un incidente sigue como estaba») para que cuente la
regla nueva en español, con el mismo tono del archivo. No tocar `TramosDeAudio`, `CronologiaDeAudio` ni
`ArmadorDeCronologia`.

Verificación (todas con `verificar.sh seg-terreno-autorizar 1 '<comando>'`, salida esperada 0):
- `<PEST> tests/Feature/AudioDeTerrenoAlcanceDelIncidenteTest.php` → 9 casos verdes (8 pruebas, una con dos roles), 0 fallos.
- `<PEST> tests/Feature/AudioPrivadoTest.php tests/Feature/PermisosDeAudioTest.php tests/Feature/PoliciesCubrenTodoTest.php tests/Feature/AudioEnLaFichaDelProcedimientoTest.php tests/Feature/CronologiaDeAudioTest.php tests/Feature/TramosDeAudioTest.php tests/Feature/AlcanceDeProcedimientosYTurnosTest.php`
  → verdes SIN modificar ninguno de esos archivos.
- `<PHPD> ./vendor/bin/phpstan analyse --memory-limit=2G app/Policies/AudioDeTerrenoPolicy.php` → sin errores.
- `<PHPD> ./vendor/bin/pint --test app/Policies/AudioDeTerrenoPolicy.php` → sin diferencias (si las hay, correr pint
  sin `--test` y repetir).

Criterios de aceptación: los de arriba; el diff de producción de la tarea es un solo archivo.

Commit: `El audio de terreno respeta el alcance de incidentes: gestión de riesgo no oye el audio de un robo`
(rutas: `app/Policies/AudioDeTerrenoPolicy.php`).

## Tarea 2: la API de terreno autoriza antes de validar y no delata qué ids existen (B-3)

Archivos de producción (solo estos tres):
`app/Http/Controllers/Api/PatrulleroController.php`, `app/Http/Controllers/Api/AudioController.php`,
`app/Http/Controllers/Api/ProcedimientoController.php`. NO tocar `routes/api.php` (los nombres de parámetro
`{incidente}` y `{procedimiento}` quedan igual).

Test (ya commiteado): `tests/Feature/TerrenoAutorizaAntesDeValidarTest.php`.

Paso rojo (registrar ANTES de tocar los controladores):
`verificar.sh seg-terreno-autorizar 2 --rojo '<PEST> tests/Feature/TerrenoAutorizaAntesDeValidarTest.php'`

### 2a. `PatrulleroController::resolver()`

Mover la llamada `$this->exigirQueSeaDeLaPatrulla($request, $incidente);` para que sea la PRIMERA sentencia del
método, antes de `$request->validate([...])`. Nada más cambia: mismas reglas, mismos mensajes, misma decodificación de
la foto después, `transicionar()` sigue comprobando de nuevo. Reescribir el comentario largo que hoy precede a esa
llamada para que siga siendo cierto: la autorización va antes que la validación (no se regala el mapa de campos ni un
422 a un incidente ajeno) y antes que la foto (costo de GD, pista 23); la foto se VALIDA antes de la transición y se
ESCRIBE después. No borrar la historia que el comentario cuenta (auditorías 2026-08-29 y 2026-09-29).

### 2b. `AudioController::deIncidente()` y `deProcedimiento()`

Nuevas firmas (sin binding implícito):

```php
public function deIncidente(Request $request, string $incidente): JsonResponse
public function deProcedimiento(Request $request, string $procedimiento): JsonResponse
```

Orden dentro de cada método, sin cambios hasta el rol: `exigirInterruptor()` → `autor()` → rol `PATRULLERO` (403
«Esta API es solo para patrulleros.») → resolver el recurso A MANO → autorizar → `recibirTramo(...)` igual que hoy.

Resolución a mano (mismo criterio en los dos; se puede extraer a un método privado si queda más claro):

```php
$encontrado = ctype_digit($incidente) ? Incidente::query()->find((int) $incidente) : null;
$turno = $encontrado?->turno;

if ($encontrado === null || $turno === null || ! $this->patrulleroAutorizado($autor, $turno)) {
    abort(Response::HTTP_FORBIDDEN, 'Ese incidente no está asignado a tu patrulla.');
}
```

y para el procedimiento, `Procedimiento::query()->find(...)` con el mensaje `'Ese procedimiento no es de tu turno.'`.
Contrato:
- inexistente, no numérico (`abc`, `-1`, `1e3`, `12abc`), `0`, en la papelera (el `find` normal ya la excluye) y ajeno
  responden TODOS el mismo 403 con el mismo `message` que hoy recibe el ajeno. Nunca 404 ni 500.
- `ctype_digit` es obligatorio: sin él, `find('12abc')` deja que MariaDB lo lea como 12.
- el caso legítimo no cambia: mismo 201, mismo JSON, mismo 422 de validación con cuerpo vacío sobre un recurso propio,
  mismo `incidente: $procedimiento->incidente` en `deProcedimiento`.
- `dictado()`, `confirmarDictado()`, `descartado()` y `recibirTramo()` NO se tocan.
Actualizar el docblock de la clase solo si hace falta para que no mienta (puede sumar una línea: el recurso se
resuelve a mano después de autorizar el rol, para que un id inexistente y uno ajeno respondan lo mismo).

### 2c. `ProcedimientoController::abrir()`

En el `validate()` de `abrir()`, la regla de `incidente_id` pasa a ser `['nullable', 'integer']` (se quita
`'exists:incidentes,id'`). `tipo_id` queda igual. El resto del método no cambia: `$turno->incidentes()->find(...)`
ya deja en `null` lo que no es del turno, exista o no. Sumar un comentario de una o dos líneas junto a la regla que
diga por qué NO lleva `exists` (un 422 a un id inexistente y un 201 a uno ajeno le dice al que prueba ids cuáles
existen).

Verificación (todas con `verificar.sh seg-terreno-autorizar 2 '<comando>'`, salida esperada 0):
- `<PEST> tests/Feature/TerrenoAutorizaAntesDeValidarTest.php` → todos verdes, 0 fallos.
- Casos legítimos, SIN modificar ninguno de estos archivos:
  `<PEST> tests/Feature/SubidaDeAudioTest.php tests/Feature/DictadoTest.php tests/Feature/EventosDeAudioTest.php tests/Feature/TranscribirAudioTest.php tests/Feature/ApiProcedimientosTest.php tests/Feature/ProcedimientoEnCursoTest.php tests/Feature/EvidenciaSinSenalIdempotenteTest.php tests/Feature/AccionIdempotenteTest.php`
  → verdes.
- `<PEST> tests/Feature/ApiPatrulleroTest.php tests/Feature/DesenlaceAlResolverTest.php tests/Feature/DerivacionAlResolverTest.php tests/Feature/CierreGuiadoTest.php tests/Feature/ResolverTrasReasignacionTest.php tests/Feature/FotoDeTerrenoValidacionTest.php tests/Feature/Auditoria/OCostoDeDecodificarFotosTest.php tests/Feature/PatrullasDeApoyoTest.php tests/Feature/TurnoConPanicoAbiertoTest.php tests/Feature/AbilidadesTokenTerrenoTest.php tests/Feature/VersionMinimaDeTerrenoTest.php`
  → verdes.
  Si alguno de estos tests existentes falla por el cambio (por ejemplo, uno que esperara 404 o el 422 del `exists`),
  NO editarlo: detenerse y escribir `bloqueo.md` con el nombre del test y la aserción.
- `<PHPD> ./vendor/bin/phpstan analyse --memory-limit=2G app/Http/Controllers/Api/PatrulleroController.php app/Http/Controllers/Api/AudioController.php app/Http/Controllers/Api/ProcedimientoController.php`
  → sin errores.
- `<PHPD> ./vendor/bin/pint --test app/Http/Controllers/Api/PatrulleroController.php app/Http/Controllers/Api/AudioController.php app/Http/Controllers/Api/ProcedimientoController.php`
  → sin diferencias.

Commit: `La API de terreno autoriza antes de validar: un id inexistente y uno ajeno responden lo mismo`
(rutas: los tres controladores).

## Tarea 3: CHANGELOG y documentación al día

Archivo: `CHANGELOG.md`, sección `## [Sin publicar]`. Agregar bajo `### Seguridad` (crear el subtítulo dentro de «Sin
publicar» si no existe, siguiendo el orden y el estilo de las entradas vecinas: negrita con el titular, prosa en
español para quien opera el sistema, sin jerga de código innecesaria) DOS entradas:
1. El audio de terreno respeta el alcance de «Gestión de riesgo»: con el permiso de escuchar o descargar, esa unidad
   ya no puede oír ni llevarse el audio de un incidente fuera de las emergencias (ni el de un procedimiento sin
   incidente). Quien grabó y la dotación conservan su derecho.
2. La API de terreno ya no delata qué incidentes o procedimientos existen: resolver un incidente ajeno responde 403
   aunque el cuerpo venga mal armado; subir audio a un id inexistente responde lo mismo que a uno ajeno (403, antes
   404); abrir un procedimiento con un incidente inexistente responde lo mismo que con uno ajeno (se abre sin
   incidente, antes 422). La app de terreno ya trataba 403 y 404 igual: no requiere actualización.

Si alguna documentación del repo (buscar con `grep -rn "exists:incidentes\|incidentes/{incidente}/audio" docs README.md`)
describe las respuestas viejas (404 de audio, 422 de `incidente_id`), corregir esa línea; si no hay, no tocar nada más.

Verificación (con `verificar.sh seg-terreno-autorizar 3 '<comando>'`, salida esperada 0):
- `<PEST> tests/Feature/DocumentacionAlDiaTest.php` → verde.

Commit: `CHANGELOG: alcance del audio de terreno y oráculos de existencia de la API de terreno`.

## Verificación final

Con `verificar.sh seg-terreno-autorizar final '<comando>'`, salida esperada 0 en cada uno:
- `<PEST> tests/Feature/AudioDeTerrenoAlcanceDelIncidenteTest.php tests/Feature/TerrenoAutorizaAntesDeValidarTest.php tests/Feature/DocumentacionAlDiaTest.php`
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`
- `git status --porcelain --untracked-files=no` sin salida (todo commiteado).

## Fuera de alcance

- `TramosDeAudio`, `CronologiaDeAudio`, `ArmadorDeCronologia` (calculan su propio «alcanza»; viven dentro de fichas
  que la policy del incidente/procedimiento ya cierra) y el audio suelto sin expediente.
- `AudioController::dictado()` y el resto de rutas con binding implícito de la API de terreno (`aceptar`, `en-sitio`,
  `recibido`, `procedimientos/{procedimiento}/...`): no son parte de B-3.
- `routes/`, migraciones, `phpunit.xml`, la app de terreno (`resources/app-terreno`), Android.
- Push, PR, `gh`, suite completa.

PLAN_LISTO
