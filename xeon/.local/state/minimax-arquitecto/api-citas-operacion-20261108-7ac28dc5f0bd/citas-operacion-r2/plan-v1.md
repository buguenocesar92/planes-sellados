# Plan r2: operación de las citas de pago — cerrar la revisión 16 e integrar `origin/develop`

Slug: `citas-operacion-r2` (ronda nueva de `citas-operacion`, cuyo plan sellado NO se toca; su `verificacion.txt`
tampoco). Worktree `/home/cesar/Dev/muni/.worktrees/api-citas-operacion-20261108`, rama
`feature/claude-citas-operacion-20261108`, repo `Graneros-Municipalidad/ferias-api-graneros`. Base de integración:
`origin/develop` = `323bcfc` (Merge PR #145). HEAD de partida: `dddbf70`. ZONA SENSIBLE (citas de pago, contacto de
personas, correo masivo): no hay merge en este plan.

## Datos de cliente: no

## Diagnóstico

Medido hoy (2026-12-10) con `git -C <worktree> …`:

1. **Revisión 16 = CAMBIOS por compuertas mecánicas**, no por código (`.superpowers/minimax/citas-operacion/revision-16.md`):
   - (1) y (2) «verificación interrumpida» de `tools/dev/test-aislado.sh citas_operacion …` y de
     `universal-pattern-detector --with-semgrep .`; (3) el detector salió **exit 2**; (4) y (5) dos archivos sin commit.
   - **Qué significa el exit 2 del detector** (leído en `verificacion.txt:46408-46431` y en la cabecera de
     `/usr/local/bin/universal-pattern-detector`, línea 35: «Exit: 0 sin hallazgos ALTOS · 1 hay hallazgos ALTOS · 2 error de
     uso/ejecución»): fue un **error de ejecución**, no un hallazgo. Semgrep murió con
     `OSError: [Errno 30] Read-only file system: '/home/cesar/.semgrep/settings…yml'` y luego
     `'/home/cesar/.semgrep/semgrep.log'`: el sandbox del constructor anterior montaba `~/.semgrep` en solo lectura. La
     tercera corrida, con `SEMGREP_SETTINGS_FILE=… SEMGREP_LOG_FILE=…` apuntando a `/tmp`, salió exit 0
     (`verificacion.txt:46432-46889`). Resolución en este plan: la Tarea final corre el detector **desde el principio** con
     esas dos variables apuntando a un directorio escribible propio del slug, y nunca la forma pelada.
   - `test-aislado.sh` usa `docker run` (`tools/dev/test-aislado.sh:13-17`). Desde el 2-dic no hay Docker ni suites en
     local para el constructor: en este plan la suite Pest completa, PHPStan nivel 8 y Pint corren en el CI de GitHub
     (job «Pint + Pest» de `.github/workflows/ci.yml:45-164`, que ya trae `phpstan analyse` en `:154-155` y `pest` en
     `:163-164`). Localmente solo corren los tests unitarios sin base de datos (sondeado hoy: todo test bajo
     `tests/Feature/` falla en local con `QueryException` porque usan `uses(RefreshDatabase::class)` (p. ej.
     `tests/Feature/Ferias/Citas/RitmoDeCorreoTest.php:29`) con `DB_DATABASE=sistema_test` (`phpunit.xml:28` solo fija el nombre, no `DB_CONNECTION`; el archivo sin seguimiento
     `sistema_test` indica que en local la conexión es SQLite); los de `tests/Unit/Ferias/FirestoreRestOperacionDeCitasTest.php` y
     `tests/Unit/Ferias/ListaDeAtencionTest.php` pasan: 6 y 8 casos verdes).

2. **Los dos archivos sin commit son exactamente la corrección que pidió la revisión 15** (ítem 1 de
   `revision-15.md`: «`citasDelDia`/`conContacto` no usan el contacto que vive en el documento sin migrar»). `git diff` hoy:
   - `app/Ferias/Firebase/OperacionDeCitasFirestore.php:87` agrega `'rutId', 'telefono'` al `$select` de `citasDelDia`;
     `:136-143` arma el contacto desde `privado/contacto` si `batchGet` lo trajo y, si no, desde los campos
     `CAMPOS_DE_CONTACTO_DE_LA_LISTA` del documento, y siempre los quita de `campos`; el docblock `:76-79` lo dice.
   - `tests/Unit/Ferias/FirestoreRestOperacionDeCitasTest.php:89-124` agrega el caso
     «usa el contacto antiguo de la inscripción cuando falta el documento privado» (runQuery con `rutId`/`telefono`/`email` en
     `fields`, batchGet `missing`; afirma `select` con `rutId` y `telefono` y sin `email`, `contacto` exacto y `campos` sin
     `rutId`/`telefono`).
   - **Decisión:** se CONSERVAN y se commitean (Tarea 1), con su rojo registrado antes. Sondeado hoy: con el cambio puesto el
     test pasa.

3. **La rama está 498 commits detrás de `origin/develop`** (`git rev-list --count HEAD..origin/develop` = 498; base
   común `fb8114b`). `git merge-tree --write-tree origin/develop HEAD` da **6 conflictos de contenido**:
   - `.env.example:322-336`: develop agregó `FERIAS_CATALOGO_CACHE_*`; la rama `FERIAS_RETENCION_DIAS` y
     `FERIAS_CORREO_POR_MINUTO`.
   - `app/Providers/AppServiceProvider.php:125-160` (develop: bindings de `EnviadorSms`, `PaseDeCanal`,
     `CodigoDeVerificacion`; rama: binding `OperacionDeCitas`) y `:222-228` (develop: `registrarLimiteDeConsultaDeFerias()`
     y `registrarLimiteDelBuzon()`; rama: `registrarLimiteDeCorreoMasivo()`).
   - `config/ferias.php:309-339` (develop: `catalogo_cache`; rama: `retencion_dias` y `correo_por_minuto`).
   - `routes/ferias.php:28-33` (develop: `use App\Http\Middleware\CorsDeLaWebMunicipal;`; rama:
     `use App\Http\Middleware\AutorizarListaDeAtencion;`).
   - `tests/Feature/ApiExigeSegundoFactorTest.php:222-244` (listas de rutas con la misma pila: develop agrega
     `ferias.apertura.*`, `ferias.rechazo.aviso`, `ferias.salud`; rama agrega las cinco `ferias.citas.*` nuevas).
   - `tests/Feature/Ferias/RutasEstrictasTest.php:15-21` (título: develop «cincuenta y una», rama «treinta y cuatro»,
     base «veintinueve») y `:101-115` (develop: `ferias.apertura.*`, `ferias.rechazo.aviso`, `ferias.avisos.campana`; rama: las
     cinco `ferias.citas.*`). Develop = 51 rutas, la rama agrega 5 → **56, «cincuenta y seis»**.
   - Sin conflicto de ruta: develop tiene `POST /ferias/{feriaId}/avisos/{campana}` (`routes/ferias.php:618`, con
     `where campana = recordar-confirmacion|duplicados|invitar-rechazadas`) y la rama `POST /ferias/{feriaId}/avisos` (sin
     segmento): son rutas distintas.

4. **Duplicaciones semánticas que la fusión NO marca como conflicto y hay que resolver** (develop resolvió lo mismo de otra
   forma mientras la rama estaba abierta):
   - **Dos limitadores para el mismo buzón.** Develop tiene `RateLimiter::for('correo-buzon', … config('ferias.correos_por_minuto') …)->by('buzon')`
     (`AppServiceProvider.php:655-659` de develop), config `correos_por_minuto` = 25 (`config/ferias.php:247` de develop),
     `horas_reintento_correo` = 12 (`:281`) y el trait `App\Notifications\Concerns\LimitadoPorElBuzon` (middleware
     `RateLimited('correo-buzon')` solo para `mail`, `retryUntil` = `horas_reintento_correo`, `maxExceptions = 3`), ya usado por
     `NotificacionConVoucher` (`:53`), `RecordatorioFeria` (`:59`), `ConfirmarInscripcion`, `DatosModificados` y
     `ComprobanteDeVenta`. La rama agregó otro limitador `ferias-correo-masivo` (`AppServiceProvider.php:528-547` de la rama,
     config `correo_por_minuto` = 20 en `config/ferias.php:173`), y `CitaDePagoAsignada` (que hereda de
     `NotificacionConVoucher`) lo **sobrescribe** con su propio `middleware()` (`app/Notifications/CitaDePagoAsignada.php:41-52`
     de la rama) y su propio `retryUntil()` de 2 h (`:56-64`) y `$tries = 10` (`:32`). `AvisoMasivoNotificacion`
     (`app/Notifications/AvisoMasivoNotificacion.php:43`, `:57-60`, `:69-72`) hace lo mismo. Dos topes independientes para un solo
     buzón suman 45/min contra Microsoft, que es lo que ambos querían evitar. **Decisión:** queda solo el de develop; las dos
     notificaciones usan `LimitadoPorElBuzon`. Esto también resuelve la «observación fuera del plan» de la revisión 15 (5000
     avisos a 20/min con 2 h de reintento): con 25/min y 12 h, 5000 avisos tardan 200 min y caben en el plazo.
   - **Dos validadores de correo.** Develop declara `NormalizadorInscripcion::elCorreoSePuedeEnviar(string): bool` como «el
     único criterio» (`app/Ferias/NormalizadorInscripcion.php:383-413` de develop; rechaza bytes no UTF-8, forma no `x@y.z`,
     dominio literal entre corchetes, lo que `filter_var` rechaza y lo que `Symfony\Component\Mime\Address` no arma) y ya lo
     aplica en `GestionCitasPago::avisar` (`app/Ferias/Citas/GestionCitasPago.php:502` de develop, commit `7e3d593`). La rama
     agregó `App\Ferias\CorreoValido::esValido` (`app/Ferias/CorreoValido.php`, filter_var + Egulias RFC), usado en
     `GestionCitasPago.php:329` (rama), `app/Jobs/ReenviarLoteDeCitas.php:170` y `AvisoMasivoNotificacion.php:118`.
     **Decisión:** se borra `CorreoValido` y los tres usos pasan a `elCorreoSePuedeEnviar` (con `is_string` y `trim` delante,
     como hace develop).
   - **Contrato en choque sobre la dirección inválida en «Asignar citas».** Develop prueba que una dirección no enviable
     **no deja fila** en `voucher_envios` (`tests/Feature/Ferias/CitasPagoApiTest.php:162-178` de develop: `count() === 0` para
     esa inscripción, con IPv4/IPv6 entre corchetes y un byte `FF`). La rama (Tarea 7 del plan anterior) la registra como fila
     `fallido`/`direccion_invalida` mediante `App\Ferias\Citas\EnvioDescartadoDeCita` (`GestionCitasPago.php:55` y
     `:325-337` de la rama) y lo prueban dos casos de `tests/Feature/Ferias/Citas/RitmoDeCorreoTest.php`
     («una dirección que no vale no se manda, y queda escrito por qué» y «… nunca pasa por encolar: la fila nace fallida»).
     Tras la fusión, el chequeo de develop corre primero y el bloque de la rama queda muerto, y los dos tests chocan.
     Medido hoy sobre el árbol de `git merge-tree --write-tree origin/develop HEAD` (`4e011d9`):
     `git diff origin/develop 4e011d9 -- app/Ferias/Citas/GestionCitasPago.php` tiene **exactamente tres hunks**: `+use App\Ferias\CorreoValido;`
     (`:9`), `+private readonly EnvioDescartadoDeCita $descartados = new EnvioDescartadoDeCita,` (`:56`) y el bloque
     `if (! CorreoValido::esValido($correo)) { … $this->descartados->registrar(…) … continue; }` (`:508-521`). Nada más de la
     rama vive en ese archivo.
     **Decisión del arquitecto:** manda el contrato de develop, que está fusionado y en producción (cambiarlo es decisión de
     César, ver Fuera de alcance). Se borra `EnvioDescartadoDeCita` y el bloque de la rama en `avisar`; los dos casos de
     `RitmoDeCorreoTest` se reescriben al contrato de develop (ver Tarea 3).
   - **`ferias.correo_por_minuto` ya lo lee develop**: `app/Console/Commands/RecordarConfirmaciones.php:202-216` (de develop)
     calcula la separación entre recordatorios con `config('ferias.correo_por_minuto')` y cae a 3 s si no existe; develop no
     define esa clave en `config/ferias.php`, y `tests/Feature/Ferias/RecordarConfirmacionComandoTest.php:155-157` la fija
     a mano. Al quitar la clave de la rama, ese comando queda exactamente como en develop (3 s). Esos dos archivos son de
     develop y **no se tocan**.
   - `App\Ferias\CorreoValido::esValido('usuario@[192.0.2.1]')` devuelve `true` (medido hoy con `php -r` sobre el vendor del
     worktree; `filter_var` también lo acepta), mientras `elCorreoSePuedeEnviar` lo rechaza por los corchetes: es el rojo
     semántico de los casos nuevos de la Tarea 3.
   - Medido hoy sobre `4e011d9`, el `git grep` de `CorreoValido|EnvioDescartadoDeCita|ferias-correo-masivo|correo_por_minuto|FERIAS_CORREO_POR_MINUTO`
     aparece en: `.env.example:335`, `app/Ferias/Citas/EnvioDescartadoDeCita.php`, `app/Ferias/Citas/GestionCitasPago.php:9,56,512`,
     `app/Ferias/CorreoValido.php`, `app/Jobs/ReenviarLoteDeCitas.php:8,170`, `app/Notifications/AvisoMasivoNotificacion.php:9,59,118`,
     `app/Notifications/CitaDePagoAsignada.php:51`, `app/Providers/AppServiceProvider.php:689-704`, `config/ferias.php:339`,
     `tests/Feature/Ferias/Citas/RitmoDeCorreoTest.php:37,72,92` y los dos de develop del punto anterior. Todos, salvo esos
     dos de develop, están nombrados en la Tarea 3.
   - Otras coincidencias auto-fusionadas sin conflicto (`FirestoreRest.php`, `GestionCitasPago.php`, `CitaDePagoAsignada.php`,
     `tests/Fakes/RepositorioFeriasEnMemoria.php`) pueden romper en compilación o en PHPStan por firmas que develop cambió:
     las detecta la Tarea 2 con `php -l` y PHPStan acotado, y el CI de GitHub en la Tarea final.

5. **Rondas anteriores**: la revisión 15 (Opus) dio por cumplidas las Tareas 1-7 del plan `citas-operacion` salvo el ítem
   del contacto heredado (punto 2). Seguridad revisada sin hallazgos (CSV neutraliza fórmulas, PDF escapa, acceso por feria,
   trazas sin PII). Este plan no rehace nada de eso.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una fusión con resolución de conflictos y la eliminación de dos
  duplicados (limitador y validador) a favor de lo que develop ya tiene; reutilizar el trait existente no introduce ningún
  patrón nuevo.

## Para el revisor

El alcance real de este plan es `git diff 323bcfc...HEAD` (lo que la rama agrega sobre develop), más las tareas 1 y 3.
Lo que entra por el commit de fusión de la Tarea 2 (498 commits de develop, ya revisados y fusionados por sus propias PR) no
es obra de este plan: un hallazgo ahí no es un CAMBIO de esta ronda. La Tarea final deja como evidencia
`git diff --stat 323bcfc...HEAD`.

## Reglas para el constructor

- Trabaja SOLO en el worktree de arriba y en esta rama. Antes de empezar: `bash /home/cesar/Dev/scripts/sesion estado .`,
  `git status`, `git log --oneline -3`. HEAD debe ser `dddbf70` con exactamente los 2 archivos modificados del Diagnóstico 2;
  si no, para y reporta. Un archivo sin seguimiento `sistema_test` (base SQLite que crean los tests locales) se
  tolera: no se borra ni se agrega nunca a un commit; todo `git add` es por nombre de archivo.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Toda verificación con
  `bash $S/verificar.sh citas-operacion-r2 <N|final> [--rojo] '<comando>'`, nunca con `tee` ni a mano. `verificacion.txt` es de
  solo anexar: nunca lo edites, borres ni renombres. Un bloque cortado → paras y reportas (se rehace con slug r3).
- TDD: en cada tarea con test que hoy falla, primero `verificar.sh … <N> --rojo '<cmd>'` (debe salir 0 = el test falló),
  después el código, después `verificar.sh … <N> '<cmd>'` en verde.
- Todo comando de PHP/Composer/Pest/PHPStan pasa por `~/bin/carga-segura citas-r2-<algo> -- <cmd>`. Nada de Docker
  (no existe `## Docker permitido` en este plan): **prohibido `tools/dev/test-aislado.sh`, `make test`, `docker`**. No subas
  `CARGA_MAX_*`.
- Commits: uno por tarea con el mensaje literal dado, `git commit --only -- <rutas>` (en la Tarea 2, el commit de fusión
  se hace con `git commit --no-edit` tras `git add` de los archivos resueltos: es la única excepción, porque un merge no se
  puede commitear con `--only`). Sin atribución a IA, sin `--no-verify`, sin `*_OMITIR`, sin `SKIP_PREPUSH`, sin tocar
  `core.hooksPath`. Si un hook falla, corriges la causa.
- Prohibido: `git push`, abrir PR, `git reset --hard`, `git rebase`, `git stash`, borrar ramas o worktrees, force-push,
  lanzar `claude-arquitecto.sh revisar/confirmar/sellar`, editar este plan o `.superpowers/minimax/citas-operacion/`.
- No toques archivos fuera de los nombrados en cada tarea. Los tests existentes de develop mandan: si un test de develop
  contradice una instrucción de este plan, o un test de aceptación de este plan es contradictorio consigo mismo, **paras y
  reportas** con el nombre del test y la salida; no lo «arreglas» cambiando el test de develop salvo donde este plan lo dice.
- Logs, trazas y mensajes de commit: nunca correos, RUT, nombres, teléfonos ni ids de inscripción.

## Tarea 1 — Commitear la corrección del contacto heredado (revisión 15, ítem 1)

**Pasos**
1. Guarda el cambio de código en un parche fuera del repo:
   `mkdir -p ~/.cache/citas-operacion-r2 && git diff -- app/Ferias/Firebase/OperacionDeCitasFirestore.php > ~/.cache/citas-operacion-r2/contacto.patch`
   y comprueba que no está vacío (`test -s …`).
2. Retira SOLO el cambio de código para registrar el rojo: `git restore -- app/Ferias/Firebase/OperacionDeCitasFirestore.php`
   (el test modificado se queda puesto).
3. Rojo: `bash $S/verificar.sh citas-operacion-r2 1 --rojo '~/bin/carga-segura citas-r2-t1 -- ./vendor/bin/pest tests/Unit/Ferias/FirestoreRestOperacionDeCitasTest.php --filter="usa el contacto antiguo" --fail-on-incomplete --fail-on-skipped --fail-on-risky'`
   Debe salir 0 (el caso falla porque el `select` no trae `rutId`).
4. Repón el código: `git apply ~/.cache/citas-operacion-r2/contacto.patch`. `git diff --stat` debe volver a mostrar los 2
   archivos (19 y 37 líneas aprox.).
5. Verde: `bash $S/verificar.sh citas-operacion-r2 1 '~/bin/carga-segura citas-r2-t1 -- ./vendor/bin/pest tests/Unit/Ferias/FirestoreRestOperacionDeCitasTest.php tests/Unit/Ferias/ListaDeAtencionTest.php --fail-on-incomplete --fail-on-skipped --fail-on-risky'`
   (14 casos, 0 fallos; `--fail-on-risky` hace fallar un test sin aserciones).

**Tests de aceptación**
- `tests/Unit/Ferias/FirestoreRestOperacionDeCitasTest.php` › «usa el contacto antiguo de la inscripción cuando falta el
  documento privado»: entrada runQuery con `estado`, `rutId`=`123456785`, `telefono`=`912345678`, `email` en `fields`; batchGet
  `missing`. Aserciones: `select` contiene `rutId` y `telefono` y no `email`; `$citas[0]['contacto'] === ['rutId' => '123456785', 'telefono' => '912345678']`;
  `$citas[0]['campos']` sin `rutId` ni `telefono`. **Rojo hoy** sin el cambio de código; verde con él.
- Regresión: los otros 5 casos del mismo archivo y los 8 de `tests/Unit/Ferias/ListaDeAtencionTest.php`.

**Verificación**: los dos comandos de los pasos 3 y 5.

**Commit**: `git commit --only -- app/Ferias/Firebase/OperacionDeCitasFirestore.php tests/Unit/Ferias/FirestoreRestOperacionDeCitasTest.php -m "fix(ferias): la lista del día usa el RUT y el teléfono de la inscripción sin migrar cuando falta su contacto privado"`

## Tarea 2 — Fusionar `origin/develop` y resolver los seis conflictos

**Pasos**
1. `git fetch origin` (si pide credenciales, para y reporta: el coordinador hace el fetch). La fusión es SIEMPRE contra
   `323bcfc` (la base medida en el Diagnóstico), aunque `origin/develop` haya avanzado; si avanzó, anótalo en el reporte final.
   Comprueba `git cat-file -t 323bcfc` = `commit`.
2. `git merge --no-ff --no-commit 323bcfc`. Deben aparecer exactamente los 6 conflictos del Diagnóstico 3. Si aparece otro,
   para y reporta (sin `git merge --abort` salvo que lo diga el reporte).
3. Resuelve así (sin dejar marcadores `<<<<<<<`, `|||||||`, `=======`, `>>>>>>>`):
   - `.env.example`: conserva los dos bloques, primero el de develop (`FERIAS_CATALOGO_CACHE_*`) y después el de la rama
     (`FERIAS_RETENCION_DIAS` y `FERIAS_CORREO_POR_MINUTO`; este último se quita en la Tarea 3).
   - `app/Providers/AppServiceProvider.php`: en `register` conserva los tres bindings de develop y después el binding
     `OperacionDeCitas` de la rama; en `boot` conserva `registrarLimiteDeConsultaDeFerias();` y `registrarLimiteDelBuzon();` de
     develop y, a continuación, `registrarLimiteDeCorreoMasivo();` de la rama (se quita en la Tarea 3). Revisa que los `use`
     de arriba incluyan los de las dos partes sin duplicados.
   - `config/ferias.php`: conserva el bloque `catalogo_cache` de develop y después `retencion_dias` y `correo_por_minuto` de
     la rama, cada uno con su comentario `/* | … */` completo.
   - `routes/ferias.php`: conserva las dos líneas `use`, en orden alfabético:
     `AutorizarFormularios`, `AutorizarListaDeAtencion`, `CorsDeLaWebMunicipal`.
   - `tests/Feature/ApiExigeSegundoFactorTest.php`: la lista queda con las entradas de develop y las cinco de la rama
     (`ferias.citas.reenviar` POST, `ferias.citas.aviso` POST, `ferias.citas.lista` GET/HEAD, `ferias.citas.asistencia` POST,
     `ferias.citas.reagendar` POST), con los comentarios de las dos.
   - `tests/Feature/Ferias/RutasEstrictasTest.php`: título
     `it('las únicas rutas api/v1 son estas cincuenta y seis, y solo en los métodos que les corresponden', …)` y la lista con
     las entradas de develop más las cinco de la rama (cada una con `'OPTIONS'` como en la rama). Si el test cuenta las rutas
     con un número literal además del título, ese número pasa a 56.
4. `git diff --name-only --diff-filter=U` vacío y `git grep -n -E '^(<<<<<<<|\|\|\|\|\|\|\||>>>>>>>)' -- app config routes tests database resources .env.example` vacío.
5. Sincroniza dependencias con el `composer.lock` de develop, SIN scripts (el `post-install-cmd` de `composer.json` hace
   `git config core.hooksPath …` en la config compartida y el `post-autoload-dump` corre `artisan filament:upgrade`, que
   republica assets): primero `test ! -L vendor` (si `vendor` es un enlace, para y reporta: modificarías el de otro worktree);
   después `~/bin/carga-segura citas-r2-composer -- composer install --no-interaction --no-progress --no-scripts`,
   `~/bin/carga-segura citas-r2-composer -- composer dump-autoload --no-scripts` y
   `~/bin/carga-segura citas-r2-composer -- php artisan package:discover --ansi` (el descubrimiento de paquetes que
   `--no-scripts` se salta). No `composer update`. Si falla por red o por un paquete privado, para y reporta. Luego
   `git status --porcelain --untracked-files=no` solo debe mostrar archivos del merge en curso.
6. Verificación de compilación, con el merge TODAVÍA SIN COMMITEAR (solo lo que difiere de develop):
   `bash $S/verificar.sh citas-operacion-r2 2 '~/bin/carga-segura citas-r2-lint -- bash -c "git diff --name-only --diff-filter=AM 323bcfc -- \"*.php\" | xargs -r -n1 php -l"'`
   (todo `No syntax errors detected`).
7. PHPStan acotado a lo que trae la rama, también antes del commit:
   `bash $S/verificar.sh citas-operacion-r2 2 '~/bin/carga-segura citas-r2-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Ferias/Citas app/Ferias/Firebase/OperacionDeCitasFirestore.php app/Ferias/Firebase/FirestoreRest.php app/Ferias/Contratos/OperacionDeCitas.php app/Ferias/Purga/RetencionDeInscripciones.php app/Console/Commands/RetencionFerias.php app/Http/Controllers/Ferias/CitasOperacionController.php app/Http/Middleware/AutorizarListaDeAtencion.php app/Jobs/EncolarLoteDeAviso.php app/Jobs/ReenviarLoteDeCitas.php app/Models/AvisoMasivo.php app/Models/AvisoMasivoEnvio.php app/Models/CitaAvisoEnviado.php app/Notifications/AvisoMasivoNotificacion.php app/Notifications/CitaDePagoAsignada.php app/Providers/AppServiceProvider.php'`.
   Si sale con errores que vienen de una firma que develop cambió (p. ej. `RegistroDeEnvios::encolar`,
   `GestionCitasPago::reasignar`, `escribirCitas`, el campo `turno`), corrige SOLO los archivos de la rama listados en ese
   comando para que usen la firma de develop, sin tocar métodos de develop, y vuelve a correr el mismo comando hasta exit 0.
   Esas correcciones entran en el MISMO merge (`git add` por nombre).
7b. Ensayo del PHPStan del hook, con el merge ya staged y ANTES del commit (reproduce `.githooks/pre-commit.xeon-original`:
   staged `*.php` ACMR filtrados por los `paths:` de `phpstan.neon` de develop, que son `app` y `tools`, con
   `--memory-limit=1G`, `:132`). Primero `git add` por nombre de lo que irá en el commit (paso 8), luego:
   `bash $S/verificar.sh citas-operacion-r2 2 'mapfile -t F < <(git diff --cached --name-only --diff-filter=ACMR -- "*.php" | grep -E "^(app|tools)/"); echo "${#F[@]} archivos"; test ${#F[@]} -eq 0 || ~/bin/carga-segura citas-r2-hookphpstan -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress "${F[@]}"'`
   Si sale distinto de 0, **no hagas el commit**: deja el merge staged tal cual (sin `merge --abort`, sin reset), escribe
   `bloqueo.md` con la salida y para. El coordinador decide: si es solo memoria del host, repetir el commit cuando haya
   menos carga; si son errores de archivos que solo cambió develop, replanificar como r3 (decisión de César). La ronda no
   se pierde: el merge staged queda intacto.
8. Commit de fusión: `git add` por nombre de los 6 archivos resueltos más los corregidos en el paso 7 (nada más) y
   `~/bin/carga-segura citas-r2-merge -- git commit --no-edit -m "chore(ferias): fusiona develop (323bcfc) en la operación de citas de pago"`.
   El hook es `.githooks/pre-commit`, que primero corre `.githooks/pre-commit.xeon-original`. Sobre **todos** los `.php`
   staged del merge (también los que solo cambió develop) hace: gitleaks y bloqueo de `*.key`/llaves privadas
   (`pre-commit:27-44`); Pint con `|| true` que **reescribe y vuelve a hacer `git add`** de lo que cambie
   (`pre-commit.xeon-original:43-51`), sin fallar; y PHPStan con `--memory-limit=1G` (`:132`). Si falla en un archivo
   que SOLO cambió develop, o PHPStan se queda sin memoria dentro del hook («PHPStan encontró errores» con un error de
   memoria), **para** y reporta con la salida: no lo corrijas, no lo saltes, no reintentes. Si falla en un archivo de la
   rama, corrígelo, `git add` por nombre y repite el commit.
8b. Inmediatamente después del commit de fusión, registrar que el merge solo difiere de develop en archivos de la rama
   (detecta un Pint del hook que reescribió archivos de develop o una resolución que tocó otros):
   `bash $S/verificar.sh citas-operacion-r2 2 'export LC_ALL=C; test -z "$(git diff --name-only 323bcfc HEAD | sort | comm -23 - <(git diff --name-only fb8114b dddbf70 | sort))"'`.
   Si no sale 0, para y reporta la lista (`LC_ALL=C; git diff --name-only 323bcfc HEAD | sort | comm -23 - <(git diff --name-only fb8114b dddbf70 | sort)`; `LC_ALL=C` porque `sort` y `comm` tienen que usar el mismo orden).
9. Regresión unitaria: `bash $S/verificar.sh citas-operacion-r2 2 '~/bin/carga-segura citas-r2-t2 -- ./vendor/bin/pest tests/Unit/Ferias/FirestoreRestOperacionDeCitasTest.php tests/Unit/Ferias/ListaDeAtencionTest.php --fail-on-incomplete --fail-on-skipped --fail-on-risky'`.

**Tests de aceptación**
- No hay rojo en esta tarea (es una fusión). Regresión: los comandos 7, 8 y 9 en verde. Los tests Feature de
  `RutasEstrictasTest` y `ApiExigeSegundoFactorTest` se comprueban en el CI de la Tarea final.

**Commit**: el de fusión del paso 8 (un solo commit).

## Tarea 3 — Un solo tope del buzón y un solo validador de correo

**Pasos**
1. Reescribe primero los tests (rojo):
   - `tests/Feature/Ferias/Citas/RitmoDeCorreoTest.php`:
     - «el ritmo por omisión son veinte correos por minuto» → renombra a
       `it('el ritmo del buzón es el de develop: veinticinco por minuto y doce horas de reintento')` con
       `expect(config('ferias.correos_por_minuto'))->toBe(25)->and(config('ferias.horas_reintento_correo'))->toBe(12)->and(config()->has('ferias.correo_por_minuto'))->toBeFalse();`
     - En los dos casos «con dos por minuto…», cambia `config()->set('ferias.correo_por_minuto', 2)` por
       `config()->set('ferias.correos_por_minuto', 2)`, agrega `RateLimiter::clear(md5('correo-buzon'.'buzon'))`
       antes del POST (es la clave que arma `RateLimited`: `md5($this->limiterName.$limit->key)`,
       `vendor/laravel/framework/src/Illuminate/Queue/Middleware/RateLimited.php:78`, con `->by('buzon')` del limitador de
       develop), y al final, además de `correosSalidos()` = 2, afirma que el tope que actuó es el de develop:
       `expect(RateLimiter::attempts(md5('correo-buzon'.'buzon')))->toBeGreaterThanOrEqual(2)`.
     - «las dos notificaciones declaran el limitador de correo masivo» → renombra a
       `it('las dos notificaciones usan el tope del buzón de develop')`, y por cada una de
       `new CitaDePagoAsignada('f1', 'inscripcion')` y `new AvisoMasivoNotificacion('envio')`:
       `expect(class_uses_recursive($notificacion))->toHaveKey(LimitadoPorElBuzon::class)`;
       `$mw = $notificacion->middleware(new AnonymousNotifiable, 'mail'); expect($mw)->toHaveCount(1)->and($mw[0])->toBeInstanceOf(RateLimited::class);`
       y `expect((fn () => $this->limiterName)->call($mw[0]))->toBe('correo-buzon');`
       y `expect($notificacion->middleware(new AnonymousNotifiable, 'database'))->toBe([]);`
     - «el aviso de cita se puede reintentar durante un par de horas» → renombra a
       `it('los dos avisos esperan en la cola las horas de reintento del buzón')` y afirma, para las dos notificaciones,
       `$notificacion->retryUntil()->getTimestamp()` entre `now()->addHours(12)->subMinute()` y `now()->addHours(12)->addMinute()`.
     - El docblock de cabecera del archivo (`:18-28`): reescribe el párrafo «Y UNA DIRECCIÓN QUE NO VALE…» así: en «Asignar
       citas» una dirección que no vale no sale y no deja fila en `voucher_envios` (contrato de develop); en el reenvío queda
       `sin_correo` en `cita_avisos_enviados`; en el aviso masivo queda `omitido`/`direccion_invalida`.
     - «una dirección que no vale no se manda, y queda escrito por qué» → renombra a
       `it('una dirección que no vale no recibe el aviso de cita y no deja fila de envío')`: misma escena (`josé@ñandú`),
       `assertOk()`, `avisosEncolados` = 0, `Notification::assertNothingSent()` y
       `expect(VoucherEnvio::query()->where('origen', 'cita_pago')->count())->toBe(0)`.
     - «una dirección que no vale nunca pasa por encolar: la fila nace fallida» → se BORRA (contradice el contrato de develop,
       `CitasPagoApiTest.php:162-178`).
     - «el reenvío tampoco manda a una dirección que no vale» → se conserva igual y la escena suma una segunda inscripción
       `EscenarioCitas::idDe('b') => EscenarioCitas::inscripcion('b', 'pendiente', '2026-12-07', ['email' => 'usuario@[192.0.2.1]'])`
       (con fecha: sin ella no entra al reenvío): ninguno se envía (`Notification::assertNothingSent()`), 0 filas
       `voucher_envios` `cita_pago` y `CitaAvisoEnviado::query()->where('resultado','sin_correo')->count()` = 2.
   - `tests/Feature/Ferias/Citas/AvisoMasivoTest.php`: agrega
     `it('un aviso masivo a una dirección con IP literal queda omitida')`: copia exacta de la escena de
     `AvisoMasivoTest.php:202-218` cambiando solo el sufijo `'p'` por `'q'` y el `email` por `'usuario@[192.0.2.1]'` (mismo
     POST `/api/v1/ferias/f1/avisos` con `asunto` «Cambio de horario» y el mismo `mensaje`, `assertStatus(202)`,
     `Notification::assertNothingSent()`, `AvisoMasivoEnvio::query()->where('inscripcion_id', $id)->sole()` con
     `estado->value` = `omitido` y `error_codigo` = `direccion_invalida`). Rojo hoy: `CorreoValido` acepta ese literal
     (Diagnóstico 4). El caso existente `AvisoMasivoTest.php:202-218` (`josé@ñandú` →
     `direccion_invalida`) es regresión y NO se toca.
   - Rojo: estos son tests Feature (necesitan MariaDB) y no corren en local. Registra el rojo con el test unitario nuevo
     `tests/Unit/Ferias/UnSoloCriterioDeCorreoTest.php`:
     - `it('no existe un segundo validador de correo')`: `expect(class_exists(\App\Ferias\CorreoValido::class))->toBeFalse()->and(class_exists(\App\Ferias\Citas\EnvioDescartadoDeCita::class))->toBeFalse();`
     - `it('no existe un segundo limitador para el buzón')`: con `$asp = file_get_contents(base_path('app/Providers/AppServiceProvider.php'))`,
       `$cfg = file_get_contents(base_path('config/ferias.php'))` y `$env = file_get_contents(base_path('.env.example'))`, cada
       negativa lleva antes su guarda positiva sobre el mismo contenido (un archivo leído vacío no puede dar verde):
       `expect($asp)->toContain("'correo-buzon'")->not->toContain('ferias-correo-masivo');`
       `expect($cfg)->toContain("'correos_por_minuto'")->toContain("'retencion_dias'")->not->toContain("'correo_por_minuto'");`
       `expect($env)->toContain('FERIAS_RETENCION_DIAS')->not->toContain('FERIAS_CORREO_POR_MINUTO');`
     - `it('las notificaciones de la operación de citas usan el trait del buzón')`: para `CitaDePagoAsignada::class` y
       `AvisoMasivoNotificacion::class`: `class_uses_recursive($clase)` contiene `LimitadoPorElBuzon::class`;
       `(new ReflectionMethod($clase, 'middleware'))->getFileName()` es igual a
       `(new ReflectionClass(LimitadoPorElBuzon::class))->getFileName()`, y lo mismo para `retryUntil` (PHP copia los métodos
       del trait en la clase que lo usa: por eso se compara el archivo, no la clase declarante); `$r = new ReflectionClass($clase)`
       cumple `! $r->hasProperty('tries') || $r->getProperty('tries')->getDeclaringClass()->getName() !== $clase`; y, sin base de
       datos, `$mw = (new $clase(...args de prueba))->middleware(new AnonymousNotifiable, 'mail')` tiene 1 elemento
       `RateLimited` cuyo `limiterName` (leído con `(fn () => $this->limiterName)->call($mw[0])`) es `'correo-buzon'`
       (args: `('f1', 'inscripcion')` y `('envio')`).
     - `it('el reenvío solo manda a direcciones que develop acepta')`, sin base de datos, con un doble de Mockery de la
       interfaz `OperacionDeCitas` (extiende `RepositorioFerias`, que declara `inscripcion(string $feriaId, string $id): ?array`,
       `app/Ferias/Contratos/RepositorioFerias.php:120`):
       ```php
       it('el reenvío solo manda a direcciones que develop acepta', function (string $correo, ?string $esperado) {
           $repo = Mockery::mock(OperacionDeCitas::class);
           $repo->shouldReceive('inscripcion')->andReturn(['email' => $correo]);
           $job = new ReenviarLoteDeCitas('f1', 1, ['i1'], 'u1', null);

           expect((new ReflectionMethod($job, 'correoDe'))->invoke($job, $repo, 'i1'))->toBe($esperado);
       })->with([
           'IP literal' => ['usuario@[192.0.2.1]', null],
           'con espacios alrededor' => [' a@b.cl ', 'a@b.cl'],
       ]);
       ```
       (firma real: `private function correoDe(OperacionDeCitas $repo, string $id): ?string`, `app/Jobs/ReenviarLoteDeCitas.php:160`;
       constructor `:56-62`). Rojo hoy: `CorreoValido` acepta el literal con IP (Diagnóstico 4) y devuelve la dirección en
       vez de `null`. Imports: `use App\Ferias\Contratos\OperacionDeCitas;` y `use App\Jobs\ReenviarLoteDeCitas;`.
     - `uses(Tests\TestCase::class)` sin `RefreshDatabase`.
     - Imports exactos de `tests/Unit/Ferias/UnSoloCriterioDeCorreoTest.php` (además de los que pida su contenido de
       validación de correo): `use App\Notifications\AvisoMasivoNotificacion;`, `use App\Notifications\CitaDePagoAsignada;`,
       `use App\Notifications\Concerns\LimitadoPorElBuzon;`, `use Illuminate\Notifications\AnonymousNotifiable;` y
       `use Illuminate\Queue\Middleware\RateLimited;`.
   - Imports de `tests/Feature/Ferias/Citas/RitmoDeCorreoTest.php` (hoy `:5-16`): agregar
     `use Illuminate\Support\Facades\RateLimiter;` y `use App\Notifications\Concerns\LimitadoPorElBuzon;` (siempre: el
     caso de arriba escribe `LimitadoPorElBuzon::class` sin barra inicial; nunca el nombre completo), en orden alfabético; quitar `use App\Ferias\Voucher\EstadoEnvio;` solo si, tras reescribir los casos, ya
     no queda ningún `EstadoEnvio::` en el archivo (hoy se usa en `:137`, `:174` y `:178`). Pint `--test` lo comprueba.
     `bash $S/verificar.sh citas-operacion-r2 3 --rojo '~/bin/carga-segura citas-r2-t3 -- ./vendor/bin/pest tests/Unit/Ferias/UnSoloCriterioDeCorreoTest.php --fail-on-incomplete --fail-on-skipped --fail-on-risky'` (debe salir 0).
2. Código:
   - `app/Notifications/CitaDePagoAsignada.php`: borra `public int $tries = 10;`, el método `middleware()`, el método
     `retryUntil()` y los `use DateTimeInterface;` / `use Illuminate\Queue\Middleware\RateLimited;` que queden sin uso. Hereda
     el trait de `NotificacionConVoucher`. El resto del archivo (toMail, etc.) no cambia.
   - `app/Notifications/AvisoMasivoNotificacion.php`: agrega `use App\Notifications\Concerns\LimitadoPorElBuzon;` y
     `use LimitadoPorElBuzon;` dentro de la clase; borra `public int $tries = 10;`, su `middleware()` y su `retryUntil()` y los
     `use` sin uso; en el punto que hoy llama `CorreoValido::esValido($correo)` (`:118`), usa
     `! NormalizadorInscripcion::elCorreoSePuedeEnviar($correo)` **sin `trim`** (se valida el mismo valor que se envía:
     `correoDe()` de `:218-221` lo pasa sin `trim` a `routeNotificationFor('mail')`; una dirección con espacios queda
     `omitido`/`direccion_invalida` en vez de fallar luego en Symfony). El `is_string`/vacío de la línea anterior ya da
     `sin_correo` y no cambia. Importa `App\Ferias\NormalizadorInscripcion`.
   - `app/Jobs/ReenviarLoteDeCitas.php:170` (las líneas `:164-168` ya hacen `is_string` y `trim`): reemplaza solo esa línea por
     `return NormalizadorInscripcion::elCorreoSePuedeEnviar($correo) ? $correo : null;` (importa la clase, quita el `use` de
     `CorreoValido`).
   - `app/Ferias/Citas/GestionCitasPago.php`: ANTES de tocarlo, registra
     `bash $S/verificar.sh citas-operacion-r2 3 'git diff 323bcfc -- app/Ferias/Citas/GestionCitasPago.php'` (solo evidencia
     del punto de partida: sale 0 siempre). Si el diff
     muestra algo más que la línea `use App\Ferias\CorreoValido;`, el parámetro `$descartados` del constructor y el bloque
     `if (! CorreoValido::esValido(...))` de `avisar`, PARA y reporta (no borres lo demás). Si solo muestra eso, deja `avisar`
     y el constructor **idénticos a `origin/develop`**: borra la
     línea `use App\Ferias\CorreoValido;`, el parámetro `EnvioDescartadoDeCita $descartados` del constructor y el bloque
     `if (! CorreoValido::esValido($correo)) { … }` de la rama. Registra que quedó idéntico (falla si no):
     `bash $S/verificar.sh citas-operacion-r2 3 'test -z "$(git diff 323bcfc -- app/Ferias/Citas/GestionCitasPago.php)"'`.
   - Borra `app/Ferias/CorreoValido.php` y `app/Ferias/Citas/EnvioDescartadoDeCita.php` (`git rm`) y regenera el autoload
     (con `optimize-autoloader` el classmap aún los nombra y `class_exists` haría `include` de un archivo que ya no existe):
     `~/bin/carga-segura citas-r2-dump -- composer dump-autoload --no-scripts` y
     `~/bin/carga-segura citas-r2-dump -- php artisan package:discover --ansi`.
   - `app/Providers/AppServiceProvider.php`: borra la llamada `$this->registrarLimiteDeCorreoMasivo();` y el método
     `registrarLimiteDeCorreoMasivo()` con su docblock.
   - `config/ferias.php`: borra la clave `correo_por_minuto` con su comentario. `retencion_dias` se queda.
   - `.env.example`: borra las dos líneas de comentario y `# FERIAS_CORREO_POR_MINUTO=`. `FERIAS_RETENCION_DIAS` se queda.
   - `git grep -n -E "CorreoValido|EnvioDescartadoDeCita|ferias-correo-masivo|correo_por_minuto|FERIAS_CORREO_POR_MINUTO" -- app config routes database resources .env.example tests ':!tests/Unit/Ferias/UnSoloCriterioDeCorreoTest.php' ':!tests/Feature/Ferias/Citas/RitmoDeCorreoTest.php' ':!app/Console/Commands/RecordarConfirmaciones.php' ':!tests/Feature/Ferias/RecordarConfirmacionComandoTest.php'`
     debe quedar vacío (los dos primeros tests nombran las cadenas a propósito, para prohibirlas; los dos últimos son de
     develop, ver Diagnóstico 4, y no se tocan). Regístralo (falla si queda algo):
     `bash $S/verificar.sh citas-operacion-r2 3 '! git grep -n -E "CorreoValido|EnvioDescartadoDeCita|ferias-correo-masivo|correo_por_minuto|FERIAS_CORREO_POR_MINUTO" -- app config routes database resources .env.example tests ":!tests/Unit/Ferias/UnSoloCriterioDeCorreoTest.php" ":!tests/Feature/Ferias/Citas/RitmoDeCorreoTest.php" ":!app/Console/Commands/RecordarConfirmaciones.php" ":!tests/Feature/Ferias/RecordarConfirmacionComandoTest.php"'`.
3. Verde: `bash $S/verificar.sh citas-operacion-r2 3 '~/bin/carga-segura citas-r2-t3 -- ./vendor/bin/pest tests/Unit/Ferias/UnSoloCriterioDeCorreoTest.php tests/Unit/Ferias/FirestoreRestOperacionDeCitasTest.php tests/Unit/Ferias/ListaDeAtencionTest.php --fail-on-incomplete --fail-on-skipped --fail-on-risky'`
   y `bash $S/verificar.sh citas-operacion-r2 3 '~/bin/carga-segura citas-r2-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Notifications app/Jobs app/Ferias/Citas app/Providers/AppServiceProvider.php'`
   y `bash $S/verificar.sh citas-operacion-r2 3 '~/bin/carga-segura citas-r2-pint -- ./vendor/bin/pint --test app/Notifications/CitaDePagoAsignada.php app/Notifications/AvisoMasivoNotificacion.php app/Jobs/ReenviarLoteDeCitas.php app/Ferias/Citas/GestionCitasPago.php app/Providers/AppServiceProvider.php config/ferias.php tests/Unit/Ferias/UnSoloCriterioDeCorreoTest.php tests/Feature/Ferias/Citas/RitmoDeCorreoTest.php tests/Feature/Ferias/Citas/AvisoMasivoTest.php'`.

**Tests de aceptación** (rojos hoy: los cuatro de `UnSoloCriterioDeCorreoTest` y, en CI, los reescritos de
`RitmoDeCorreoTest` y el nuevo de `AvisoMasivoTest`; regresión: `CitasPagoApiTest.php:162-178` de develop, que exige 0 filas
para la dirección inválida, y los dos casos «con dos por minuto…», que siguen dando 2 correos salidos de 5).

**Commit**: `git commit --only -- app/Notifications/CitaDePagoAsignada.php app/Notifications/AvisoMasivoNotificacion.php app/Jobs/ReenviarLoteDeCitas.php app/Ferias/Citas/GestionCitasPago.php app/Ferias/CorreoValido.php app/Ferias/Citas/EnvioDescartadoDeCita.php app/Providers/AppServiceProvider.php config/ferias.php .env.example tests/Unit/Ferias/UnSoloCriterioDeCorreoTest.php tests/Feature/Ferias/Citas/RitmoDeCorreoTest.php tests/Feature/Ferias/Citas/AvisoMasivoTest.php -m "fix(ferias): la operación de citas usa el tope del buzón y el criterio de correo de develop en vez de duplicarlos"`

## Tarea final

Locales (las registra el constructor, en este orden):
1. `bash $S/verificar.sh citas-operacion-r2 final 'export TMPDIR=/tmp/pest-privado-citas-r2 && mkdir -p "$TMPDIR" && ~/bin/carga-segura citas-r2-final -- ./vendor/bin/pest tests/Unit/Ferias/UnSoloCriterioDeCorreoTest.php tests/Unit/Ferias/FirestoreRestOperacionDeCitasTest.php tests/Unit/Ferias/ListaDeAtencionTest.php tests/Unit/Ferias/NormalizadorInscripcionTest.php --fail-on-incomplete --fail-on-skipped --fail-on-risky'`
   (lista **cerrada** de archivos que corren sin base: los tres primeros usan `uses(TestCase::class)` sin
   `RefreshDatabase` y `NormalizadorInscripcionTest` no usa `TestCase`; medido por grep el 10-dic). La carpeta
   `tests/Unit` completa **no** corre en local: tiene tests con base de datos (p. ej.
   `tests/Unit/Ferias/RegistroDeEnviosTest.php:18`, `uses(TestCase::class, RefreshDatabase::class)`) y la cubre el CI
   de GitHub, igual que `tests/Feature`. `--fail-on-risky` hace fallar los sin aserciones.
2. `bash $S/verificar.sh citas-operacion-r2 final '~/bin/carga-segura citas-r2-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
   (nivel 8, sin baseline; si la carga no lo deja correr completo, para y reporta: no lo reemplaces por uno acotado).
3. `bash $S/verificar.sh citas-operacion-r2 final '~/bin/carga-segura citas-r2-pint -- ./vendor/bin/pint --test'`
4. `bash $S/verificar.sh citas-operacion-r2 final 'red-team-fuzzer --base 323bcfc .'`
5. `bash $S/verificar.sh citas-operacion-r2 final 'mkdir -p "$HOME/.cache/citas-operacion-r2/semgrep" && SEMGREP_SETTINGS_FILE="$HOME/.cache/citas-operacion-r2/semgrep/settings.yml" SEMGREP_LOG_FILE="$HOME/.cache/citas-operacion-r2/semgrep/semgrep.log" universal-pattern-detector --base 323bcfc --with-semgrep .'`
   (exit 0 = sin ALTOS; exit 1 = hallazgo ALTO → se corrige si está en un archivo que la rama toca; uno en un archivo que la
   rama no toca se documenta en el mensaje del commit siguiente o en `bloqueo.md` y no se corrige; exit 2 = error de ejecución: para y reporta la salida, no lo
   reintentes con otra forma).
6. `bash $S/verificar.sh citas-operacion-r2 final 'git diff --check 323bcfc...HEAD && test -z "$(git status --porcelain --untracked-files=no)"'`
7. Alcance comprobable: los archivos que difieren de develop son solo los de la rama más los que la rama cambió
   después del merge (Tarea 3):
   `bash $S/verificar.sh citas-operacion-r2 final 'export LC_ALL=C; m=$(git rev-list --merges -1 --first-parent HEAD) && test -z "$(git diff --name-only 323bcfc HEAD | sort | comm -23 - <( (git diff --name-only fb8114b dddbf70; git diff --name-only $m HEAD) | sort -u))"'`
   y después, como evidencia para el revisor, `bash $S/verificar.sh citas-operacion-r2 final 'git diff --stat 323bcfc...HEAD'`.

Del coordinador (no del constructor), después de que el constructor termine: push de la rama, PR a `develop` (borrador si hace
falta) y `bash $S/verificar.sh citas-operacion-r2 final 'GH_TOKEN="$(gh auth token --user muni-graneros)" bash $S/ci-github.sh --repo Graneros-Municipalidad/ferias-api-graneros'`
en el worktree (el remoto `origin` es `Graneros-Municipalidad/ferias-api-graneros` y la cuenta `muni-graneros` tiene acceso:
comprobado hoy con fetch y `gh pr view`; los paquetes privados de `composer.json` siguen en `github.com/muni-graneros`, que
es otra cosa) (los jobs «Pint + Pest» —Pint, PHPStan nivel 8, composer audit, migraciones, Pest completo—, «Reinicio de Redis
y worker», «Trivy», «Playwright E2E» y «Secretos (gitleaks)» en verde para el HEAD empujado). Solo entonces `revisar`.
**Lanzamiento del constructor:** si se lanza con `minimax-construye.sh` y el arnés encadena `revisar` al terminar, esa
primera revisión saldrá CAMBIOS por falta de la evidencia de CI (sin push ni suite Feature): es **esperado** y no es un
rechazo del código. El coordinador empuja, corre `ci-github.sh` como arriba y vuelve a lanzar `revisar`.

## Notas de la crítica

Ronda 3 de Opus, objeción 7 (el repo sería de otra organización que la cuenta): falso positivo. `origin` es
`https://github.com/Graneros-Municipalidad/ferias-api-graneros.git` y la cuenta `muni-graneros` hizo `fetch` y `gh pr view`
sobre él hoy; `github.com/muni-graneros` en `composer.json` son los paquetes privados, otro asunto.

## Crítica Opus ronda 4 (10-dic): resolución

(1) La Tarea final corre una lista cerrada de cuatro archivos de `tests/Unit` sin base; la carpeta entera va al CI
(`RegistroDeEnviosTest.php:18` usa `RefreshDatabase`). (2) Imports exactos de `UnSoloCriterioDeCorreoTest.php` y de
`RitmoDeCorreoTest.php` (`RateLimiter`; `EstadoEnvio` se quita solo si queda sin uso). (3) Hook descrito como es
(gitleaks, Pint que reescribe y re-agrega, PHPStan 1G) y paso 8b que prueba que el merge solo difiere de develop en
archivos de la rama. (4) Paso 7 de la final con criterio verificable (`comm`). Menor: `phpunit.xml:28` solo fija el
nombre de la base.

## Sellado forzado (César, 10-dic)

Ronda 5 de Opus (la última). Sus seis objeciones quedaron **aplicadas** (ninguna pendiente): (1) paso 7b que ensaya el
PHPStan del hook (paths `app`/`tools` de `phpstan.neon` de develop, 1G) y, si falla, deja el merge staged y decide el
coordinador; (2) los dos criterios de `GestionCitasPago` y del `git grep` quedan registrados y fallan si no se cumplen;
(3) se declara que la revisión encadenada antes del CI sale CAMBIOS y es esperada; (4) test de conducta sin base de
`ReenviarLoteDeCitas::correoDe` con doble de Mockery (IP literal → null, espacios → recortado), rojo hoy; (5) el aviso masivo
valida sin `trim`, el mismo valor que envía; (6) import único de `LimitadoPorElBuzon`. Menores tras aplicarlas: no
bloquean la construcción y ningún test queda imposible ni trivial. Zona sensible: la aprobación final sigue requiriendo
`confirmar` de otra casa.

## Fuera de alcance

- Cambiar el contrato de develop sobre la dirección inválida en «Asignar citas» (hoy: no deja fila en `voucher_envios`). Si
  César quiere trazabilidad (`fallido`/`direccion_invalida`), es un plan aparte que cambia `CitasPagoApiTest.php:162-178` a
  propósito.
- Cambiar los valores de `correos_por_minuto` (25) u `horas_reintento_correo` (12) de develop.
- El panel `venta-puestos` (botones de reenviar, aviso, lista, asistencia, reagendar) y programar `ferias:retencion`.
- Todo lo que el plan `citas-operacion` ya dejó fuera.
- Merge de la PR (zona sensible: queda abierta con CI verde, pendiente de confirmación de otra casa).

PLAN_LISTO
