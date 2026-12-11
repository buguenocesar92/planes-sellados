# Plan `mfa-integrar-develop`: integrar `origin/develop` en `feature/mfa-0-3-0` (PR #14) sin perder los arreglos de seguridad de develop

Repo `Hefesto-spa/hefesto-laravel-mfa` (antes `buguenocesar92/hefesto-laravel-mfa`; GitHub redirige), worktree
`/home/cesar/ai-worktrees/hefesto-laravel-mfa-0-3-0`, rama `feature/mfa-0-3-0`. Zona sensible (MFA, step-up,
auditoría, migraciones, CI). Se construye **después** de que `mfa-dueno-polimorfico-r2` quede commiteado entero
(sus tareas 1-4): el merge necesita el working tree limpio.

## Decisión de César (10-dic): step-up con un solo canal real

Con el step-up encendido (`MFA_STEP_UP_ENABLED`) y una cuenta que solo tiene **un** canal real:
**solo el código de rescate emitido por el administrador** (`CodigoDeRescate`, acto auditado por consola con
`Auditoria::rescateEmitido`) completa la verificación. Un **código de recuperación** del usuario **no** la completa,
ni el correo normal, ni TOTP, ni passkey como único canal: falla cerrado con `StepUpSinSegundoCanal`.
Las cuentas con dos o más canales reales no cambian (el rescate sigue contando como el canal `email` y se pide el
segundo factor, como hoy).

Prerrequisito: `mfa-dueno-polimorfico-r2` commiteado entero (working tree limpio). Hoy (10-dic) el working tree tiene
B3 sin commitear (`config/hefesto-mfa.php`, `src/Metodos/Passkey*.php`, `src/Eventos/PasskeyPosiblementeClonada.php`,
`src/Metodos/Passkey/ContadorDeFirmas.php`, `tests/Feature/PasskeyPosiblementeClonadaTest.php`): es la Tarea 1 de
`mfa-dueno-polimorfico-r2`, que debe estar commiteada antes de empezar.
En un dispositivo de confianza el step-up no se exige (`exigido()` da `false`): la cuenta entra con un factor, como hoy
y como develop (`MfaStepUp::requiresTwoChannels` mira `trustedDevices->isTrusted` antes). La decisión de César
regula la exigencia en dispositivos que no son de confianza.
Las 12 objeciones de la crítica Opus anterior (`critica-plan.md`) están aplicadas abajo, cada una en su sitio.
La conversión para quien actualiza desde 0.2.0 (otra decisión de César del 10-dic) va en el slug aparte
`mfa-upgrade-idempotente`, que se construye **antes** de este (orden de César del 10-dic: `mfa-dueno-polimorfico-r2`,
`mfa-upgrade-idempotente`, `mfa-integrar-develop`). En el merge de la Tarea 1 sus piezas se conservan siempre:
`database/migrations/convertir_tablas_mfa_desde_0_2.php.stub`, las guardas de `crear_codigos_mfa_recuperacion` y
`crear_ajustes_mfa`, su publicación en el proveedor (`hefesto-mfa-migrations` y `hefesto-mfa-migracion-desde-0-2`),
`tests/Feature/ActualizarDesde020Test.php`, `tests/Fixtures/migraciones-0-2-0/` y sus textos de README/CHANGELOG.

## Decisión 3 de César (10-dic): segundo método obligatorio tras el rescate

Tras entrar con el rescate del administrador, una cuenta de un solo canal debe registrar un segundo método MFA
permitido **antes** de usar el sistema (corta el bucle rescate → rotación de contraseña → rescate). Si el correo no
está entre los métodos permitidos y no hay otro método registrable, la configuración no deja activar el step-up:
falla cerrado con un mensaje claro. Va en la **Tarea 3**. Lo dejado para 0.3.1 (aviso al encender el step-up, mensaje
422 en el JS de passkeys) sigue fuera de alcance.

## Diagnóstico

Medido el 10-dic con `git fetch` + `git rev-list --left-right --count HEAD...origin/develop` → `41 22`
(HEAD `b2591b7`, base de merge `7d52801`). La PR #14 está `CONFLICTING` y por eso GitHub no crea el merge ref ni
dispara el workflow `pull_request` («no checks reported»): `.github/workflows/ci.yml` sí tiene `pull_request:` en
`on:`. Al resolver el conflicto el CI corre.

`git merge-tree --write-tree --name-only HEAD origin/develop` da 15 archivos en conflicto (detalle por archivo
abajo, en la Tarea 1). Commits de develop que faltan: `6aeaa53` (vcs a Hefesto-spa), `2241c4f` (blinda step-up y
workflow), `214f84e`/`3ef30ee` (el step-up no se degrada en silencio cuando falta el segundo canal; agrega
`src/Errores/StepUpSinSegundoCanal.php`), `c820ccd` (acciones del workflow fijadas a sha), `df4ddbd` (la purga
conserva bcrypt `$2a$`), `c7a7fdc`/`9759676` (CI en `ubuntu-24.04` hospedado + job «CI listo»), `67b437f`
(pre-push rechaza tags), `459be6d`.

Puntos que no se resuelven solos con el texto del merge:

1. **Step-up que falla abierto en la rama.** `src/Support/StepUp.php:63-78` (`exigido()`) termina con
   `return self::canalesReales($usuario) >= 2;` y su docblock (`:58`) dice «quien solo tiene correo no se
   bloquea». Es exactamente el fallo que develop cerró en `MfaStepUp` (`requiresTwoChannels` ya no mira cuántos
   canales hay; si faltan, `StepUpSinSegundoCanal` y el segundo factor NO se marca). La rama borró `MfaStepUp`
   (conflicto modify/delete) y repartió su lógica en `StepUp` (estática), `RefuerzoDeSesion` y `TrustedDevice`.
   Usos de `StepUp::exigido` en la rama: `src/Livewire/VerificarMfa.php:566` y
   `src/Http/Controllers/PasskeyMfaController.php:135` (números de HEAD `b2591b7`; tras `mfa-dueno-polimorfico`
   pueden moverse unas líneas: buscar el símbolo).
   Tests de la rama que defienden el fallo abierto: `tests/Feature/MfaStepUpTest.php:126` («una cuenta que solo
   tiene correo sigue entrando con un factor»). `tests/Feature/MfaDispositivosAuditoriaTest.php:163-166` (B-4,
   `repiteElPrimerCanal` con un canal da `false`) **no** se toca: `repiteElPrimerCanal` se mantiene igual,
   porque el bloqueo ahora lo da `comprobarSegundoCanal` antes de marcar.
2. **Auditoría obligatoria.** Develop quitó `Auditoria::disponible()`/`forzarDisponibilidad()` y sus guardas,
   movió `spatie/laravel-activitylog` a `require` y hace que el proveedor lance `RuntimeException` si falta
   (`AuditoriaEsObligatoriaTest`, `AuditoriaSeUsaTest`). La rama todavía usa `disponible()` en
   `tests/Feature/AuditoriaActivitylog5Test.php:41`, `tests/Feature/MfaAuditoriaTest.php:35,167` y
   `tests/Unit/ContratoDeAuditoriaTest.php:103-108`.
3. **Purga.** Develop renombró el stub a `database/migrations/2026_10_20_000000_purgar_los_codigos_mfa_en_claro.php`
   y conserva `$2a$`; la rama cambió el stub viejo para conservar además la huella HMAC de 64 hex pero perdió
   `$2b$`/`$2a$`/argon. Hay que unir las dos reglas.
4. **Tests de develop con API que la rama ya no tiene.** `tests/Feature/MfaStepUpSecurityTest.php` (nuevo en
   develop) usa `Contracts\MfaChannelInterface`, `Support\MfaChallenge`, `MfaRecoveryCodeManager`, `MfaStepUp`,
   `TrustedDeviceManager`: no existen en la rama. Se reescribe contra la API de la rama (Tarea 2).
   `tests/Feature/MfaStepUpTest.php` es add/add: se queda la versión de la rama.
5. **Dependencias.** `LockSincronizadoTest` (develop) compara `vendor/composer/installed.json` con
   `composer.json`: tras unir `composer.json` hay que correr `composer update` (el paquete no versiona
   `composer.lock`, está en `.gitignore`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una integración de ramas más portar un arreglo de causa
  (una guarda que lanza un error controlado) a la clase que ya existe; no hay variantes de algoritmo nuevas.

## Reglas para el constructor

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Sin `cd`: `git -C <ruta>`, `env -C <ruta>`.
- TDD: por cada tarea, primero `bash $S/verificar.sh mfa-integrar-develop <N> --rojo '<cmd>'`, luego el cambio,
  luego el verde con `bash $S/verificar.sh mfa-integrar-develop <N> '<cmd>'`. Toda evidencia SOLO con
  `verificar.sh` (corre en la raíz del repo; invócalo con `env -C <ruta>`).
- Todo lo pesado (pest, phpstan, composer) por `~/bin/carga-segura mfa-integrar-develop -- <cmd>` (siempre con
  un comando explícito tras `--`). Si espera cupo, se espera; no se corta ni se lanza otro en paralelo.
- Merge **sin** rebase, **sin** force, **sin** `--squash`: `git -C <ruta> merge --no-ff --no-commit origin/develop`
  tras `git -C <ruta> fetch origin`. Commit del merge con `git -C <ruta> -c core.fsmonitor=false commit` (en un
  merge no se puede usar `--only`; antes de commitear, `git status` no debe mostrar nada ajeno al merge). Las
  tareas siguientes: `git -C <ruta> -c core.fsmonitor=false commit --only -- <rutas>`.
- Mensajes en español, sin atribución a IA, sin `--no-verify`, sin `*_OMITIR`, sin SKIP_PREPUSH. Si un hook
  bloquea, no se rodea: `bloqueo.md` y PARAR.
- Prohibido: docker, `git stash`, `git reset`, `git checkout -- .`, `git clean`, editar `verificacion.txt` o este
  plan, `~/.local/state`, la skill, subir `CARGA_MAX_*`, leer `.env` o entornos ajenos, inspeccionar procesos
  ajenos, pkill, push, PR.
- **Ningún arreglo de seguridad de develop se pierde** y ninguna aserción de develop se debilita, salvo las
  reescrituras de API que nombra este plan. Si un test es contradictorio, o resolver un conflicto exige
  decidir producto, escribir `.superpowers/minimax/mfa-integrar-develop/bloqueo.md` y PARAR.
- La suite completa y PHPStan completo los corre el CI de la PR #14; en local, los tests focales que nombra cada
  tarea.

## Tarea 1: merge de `origin/develop` con todos los conflictos resueltos

**Rojo (antes de tocar nada):** primero `git -C <ruta> fetch origin`; luego
`bash $S/verificar.sh mfa-integrar-develop 1 --rojo 'git merge-tree --write-tree HEAD origin/develop'`
(sale 1 porque hay conflictos → `--rojo` lo registra como rojo esperado).

**Pasos:**
1. Precondiciones (fuera de `verificar.sh`): `git -C <ruta> status --porcelain` vacío (salvo `.superpowers/`,
   ignorado); `git -C <ruta> merge-base --is-ancestor 44c1f5a HEAD`; y `git -C <ruta> log --format=%s 44c1f5a..HEAD`
   contiene los cuatro asuntos literales de `mfa-dueno-polimorfico-r2`, comprobados uno por uno con
   `git -C <ruta> log --format=%s 44c1f5a..HEAD | grep -qxF '<asunto>'`:
   `feat(mfa): una passkey cuyo contador no avanza se rechaza, se audita y se suspende (B3)`,
   `feat(mfa): convive con hefesto-laravel-acceso 0.3 y publica por etiqueta propia las migraciones de quien actualiza`,
   `fix(mfa): el guion de passkeys no guarda estado estático entre peticiones (Octane)` y
   `docs(mfa): dueño polimórfico, rpId por contrato, contador de firmas y convivencia con acceso`.
   Si algo falla (p. ej. quedan cambios de la passkey clonada sin commitear), `bloqueo.md` y PARAR.
2. `git -C <ruta> merge --no-ff --no-commit origin/develop` (el `fetch` ya se hizo antes del rojo).
3. Resolver cada archivo así (si tras `mfa-dueno-polimorfico` aparece un conflicto extra no listado, se aplica
   la misma regla: conservar la funcionalidad de la rama + los arreglos de develop encima):
   - `composer.json`: unión. `require` de la rama (`pragmarx/google2fa`, `spatie/laravel-passkeys`,
     `web-auth/webauthn-lib`) + `hefesto/laravel-shared` y `hefesto/laravel-ui` en `^0.2` (develop) +
     `spatie/laravel-activitylog` en **`require`** con `^4.12 || ^5.0` (la rama soporta la 5:
     `AuditoriaActivitylog5Test`). Activitylog sale de `require-dev` y de `suggest`. URLs `repositories` de
     develop (`https://github.com/Hefesto-spa/hefesto-laravel-…`, `"canonical": false`). `require-dev`: unión
     (`composer/semver ^3.4`, `larastan ^3.11` de develop). `conflict` de la rama (lo pone
     `mfa-dueno-polimorfico` T4) se conserva. `description` y `keywords` de la rama.
     **Piso de seguridad** (pendiente que dejó la revisión Opus de `mfa-dueno-polimorfico-r2`, `revision-3.md`):
     `web-auth/webauthn-lib` pasa de `^5.3.1` a `^5.3.18` (las 5.3.14-5.3.17 tienen el aviso «x5c sent as a CBOR map
     bypasses attestation chain validation») y `conflict` suma `"spomky-labs/pki-framework": "<1.6.4"`.
   - `config/hefesto-mfa.php`: todo lo de la rama; el bloque `auditoria` como en develop (sin la clave
     `disponible`, comentario «no se puede apagar»).
   - Migración de purga: queda **solo** `database/migrations/2026_10_20_000000_purgar_los_codigos_mfa_en_claro.php`
     (nombre de develop, con `declare(strict_types=1)`); el `.stub` viejo se borra (`git rm`). Consulta = unión:
     NO se borra una fila si su valor es bcrypt (`$2y$`, `$2b$`, `$2a$`, largo 60), argon (`$argon2`), ni huella
     HMAC de 64 hex (`noEsHuellaHexadecimal()` de la rama, por driver). Docblock de la rama + los párrafos de
     develop sobre `$2a$` y «no se carga sola». El docblock de la rama apunta hoy a
     `docs/migraciones/2026-10-02-purgar-codigos-mfa-en-claro.sql.txt` (`purgar_los_codigos_mfa_en_claro.php.stub:33-34`),
     que no existe: en la migración unida esa referencia pasa a `database/sql/purgar-codigos-mfa-en-claro.sql.txt`.
   - `database/sql/purgar-codigos-mfa-en-claro.sql.txt`: misma unión; cabecera que apunte al archivo
     `2026_10_20_000000_…php`.
   - `src/Support/Auditoria.php`: sin `ip_hash` ni `dispositivo` en las propiedades (criterio de la rama, «la IP NO se
     guarda, ni siquiera como huella», `Auditoria.php:15-17`, Ley 21.719; develop tampoco los guarda:
     `origin/develop:tests/Feature/MfaAuditoriaTest.php:51-52` exige que **no** estén). Base de la rama (`ContratoDeRegistro`, `RegistroDeActividad`, `comoTexto()`,
     `$propiedades` en `registrarDesdeConsola`) + lo de develop: borrar `disponible()`,
     `forzarDisponibilidad()` y sus guardas; agregar las constantes `EVENTO_FALLIDO`, `EVENTO_VERIFICADO`,
     `EVENTO_RESCATE_EMITIDO` (valores de develop) y los métodos
     `fallo(Model $usuario, string $motivo, array $extra = []): void`,
     `verificado(Model $usuario, array $extra = []): void` y
     `rescateEmitido(Model $usuario, array $extra = []): void` (firmas de develop + `$extra` opcional). Cuerpos
     **exactos** (no se copian de develop):
     - `fallo`: `self::registrar(self::EVENTO_FALLIDO, $usuario, ['motivo' => $motivo] + array_diff_key($extra, ['cuando' => true]));`
     - `verificado`: `self::registrar(self::EVENTO_VERIFICADO, $usuario, array_diff_key($extra, ['cuando' => true]));`
       (`registrar` arma `$propiedades + ['cuando' => now()…]`, `Auditoria.php:69`: sin el filtro, un `cuando` en
       `$extra` reemplazaría la fecha real).
     - `rescateEmitido`: `self::registrarDesdeConsola(self::EVENTO_RESCATE_EMITIDO, $usuario, array_diff_key($extra, array_flip(['origen', 'ejecutado_por', 'sudo_por', 'cuando'])));`
       (en la rama `registrarDesdeConsola` arma `$propiedades + ['origen' => 'consola', …]`, `Auditoria.php:95`: sin el
       filtro, un `origen` en `$extra` le ganaría a `consola`).
       (el rescate lo emite el administrador por consola: `registrarDesdeConsola` lo marca anónimo y guarda
       `origen=consola`, `ejecutado_por`, `sudo_por`, `src/Support/Auditoria.php:83-105`; con `registrar()` la
       auditoría diría que la propia cuenta afectada emitió su rescate).
     Prohibido `activity('mfa.…')` directo: rompe el canal configurable `hefesto-mfa.auditoria.canal`.
     Las propiedades de develop **ganan** sobre `$extra`: en `fallo`, `['motivo' => $motivo] + $extra` (un
     `motivo` dentro de `$extra` no pisa el real). Docblock: «obligatoria».
     Test nuevo en `tests/Unit/ContratoDeAuditoriaTest.php`:
     `it('fallo() no deja que las propiedades extra pisen el motivo', …)`: a diferencia de los demás tests del archivo
     (que usan un registrador falso, `:28-75`), estos dos usan activitylog real y la base de Testbench; primera línea de
     cada `it`: `$usuario = \Hefesto\Mfa\Tests\Fixtures\Usuario::factory()->create();`. Luego `Auditoria::fallo($usuario, 'codigo_invalido', ['motivo' => 'otro', 'metodo' => 'email', 'cuando' => '2000-01-01 00:00:00'])`
     y afirmar
     `$a = \Spatie\Activitylog\Models\Activity::query()->where('event', 'mfa.fallido')->latest('id')->first();`
     `expect($a->properties['motivo'])->toBe('codigo_invalido')->and($a->properties['metodo'])->toBe('email')->and($a->properties['cuando'])->not->toBe('2000-01-01 00:00:00');`
     (misma lectura que `registrosDe()` de `tests/Feature/MfaAuditoriaTest.php:39-41`; `EVENTO_FALLIDO` vale
     `'mfa.fallido'` en develop). Y un segundo test nuevo en el mismo archivo,
     `it('rescateEmitido() deja origen=consola aunque las propiedades extra digan otra cosa', …)`:
     `Auditoria::rescateEmitido($usuario, ['origen' => 'web', 'motivo' => 'perdio_el_telefono'])`, luego
     `$a = \Spatie\Activitylog\Models\Activity::query()->where('event', 'mfa.rescate_emitido')->latest('id')->first();`
     `expect($a->properties['origen'])->toBe('consola')->and($a->properties['motivo'])->toBe('perdio_el_telefono');`
     Su rojo va en el paso 4b, igual que el de `fallo()` (`--filter="origen=consola"`).
     **Rojos de mutación** (paso 4d, después del verde de 4c; esos rojos de 4b solo prueban que el método falta): antes,
     `git diff -- src/Support/Auditoria.php > .superpowers/minimax/mfa-integrar-develop/auditoria-antes.diff`;
     (i) en `fallo` invertir a `$extra + ['motivo' => $motivo]` y registrar
     `bash $S/verificar.sh mfa-integrar-develop 1 --rojo '~/bin/carga-segura mfa-integrar-develop -- ./vendor/bin/pest tests/Unit/ContratoDeAuditoriaTest.php --filter="pisen el motivo"'`;
     restaurar; (ii) en `rescateEmitido` pasar `$extra` sin `array_diff_key(...)` y registrar el mismo comando con
     `--filter="origen=consola"`; restaurar. Tras cada restauración,
     `git diff -- src/Support/Auditoria.php | diff - .superpowers/minimax/mfa-integrar-develop/auditoria-antes.diff` sin
     salida, y repetir el verde de los dos tests. Si una mutación no da rojo, `bloqueo.md` y PARAR.
     **Orden:** en el paso 3 se resuelve todo **salvo** los tres métodos nuevos de `Auditoria`, la llamada a
     `rescateEmitido` y el test nuevo; esos van en 4b-4c, después de `composer update`.
     **Rojo propio (paso 4b):** con `vendor/` ya actualizado, escribir el test nuevo y, ANTES de escribir `fallo()`, registrar
     `bash $S/verificar.sh mfa-integrar-develop 1 --rojo '~/bin/carga-segura mfa-integrar-develop -- ./vendor/bin/pest tests/Unit/ContratoDeAuditoriaTest.php --filter="pisen el motivo"'`.
   - `src/Console/CodigoDeRescate.php`: el archivo de la rama (rescate v2); su llamada de auditoría pasa a
     `Auditoria::rescateEmitido($usuario, [...props de la rama...])` (en el paso 4c, junto con los métodos nuevos).
   - `src/HefestoMfaServiceProvider.php`: el de la rama + el bloque de develop que lanza `RuntimeException` si
     no existe `Spatie\Activitylog\ActivitylogServiceProvider` (texto con `requiere spatie/laravel-activitylog`,
     igual que develop) + la publicación de la purga desde/hacia `2026_10_20_000000_…php` (grupo
     `hefesto-mfa-migrations`, como develop). La publicación del **SQL** de la purga (en la rama, hacia
     `docs/migraciones/2026-10-02-…`, `HefestoMfaServiceProvider.php:384`) queda con origen y destino **exactamente**
     como en develop (`git show origin/develop:src/HefestoMfaServiceProvider.php`).
   - `.github/workflows/ci.yml` (si entra en conflicto): develop como base (runner hospedado, acciones fijadas a sha,
     job «CI listo»). Si un test de la rama sobre el CI (p. ej. `tests/Unit/CiSinTokenEnDiscoTest.php`) choca con el
     `ci.yml` de develop, `bloqueo.md` y PARAR.
   - `src/Livewire/VerificarMfa.php`: la versión de la rama, sin nada del flujo de develop (ni el `use` de
     `StepUpSinSegundoCanal`: entra en la Tarea 2). Las llamadas `Auditoria::registrar('mfa.fallido', …)` de la
     rama **quedan como están**.
   - `src/Support/MfaStepUp.php` (modify/delete): **se borra** (`git rm`); su arreglo se porta a `StepUp` en la
     Tarea 2.
   - `src/Errores/StepUpSinSegundoCanal.php` (llega de develop): su docblock nombra `MfaStepUp::requiresTwoChannels()`
     (medido el 10-dic con `git show origin/develop:src/Errores/StepUpSinSegundoCanal.php`). Solo ese texto pasa a
     `StepUp::exigido()`/`StepUp::comprobarSegundoCanal()`; la firma de `para()`, el mensaje y la jerarquía no cambian.
   - `tests/Feature/MfaStepUpTest.php` (add/add): la versión de la rama.
   - `tests/Feature/MfaStepUpSecurityTest.php` (nuevo de develop, roto): en esta tarea se deja como lo trae
     develop; lo reescribe la Tarea 2.
   - `tests/Feature/MfaAuditoriaTest.php`: el de la rama, con el hunk de develop «la auditoría no tiene
     interruptor» en lugar del test «sin activitylog… no registra nada»; borrar el bloque `afterEach` de
     `tests/Feature/MfaAuditoriaTest.php:35-37` (llama a `forzarDisponibilidad`); la llamada de `:168` desaparece con
     el test «sin activitylog…» que reemplaza el hunk de develop. Al terminar el paso 3,
     `git grep -nE "Auditoria::(disponible|forzarDisponibilidad)\(" -- src tests config` y
     `grep -nE "function (disponible|forzarDisponibilidad)|self::disponible\(" src/Support/Auditoria.php` deben salir
     vacíos (está en la verificación; `TrustedDevice::disponible()` y los `disponible()` de Redis de prueba no son de
     la auditoría y se quedan).
   - `tests/Feature/AuditoriaActivitylog5Test.php:41`: quitar el uso de `disponible()`/`forzarDisponibilidad()`
     sin tocar sus aserciones sobre activitylog 5.
   - `tests/Unit/ContratoDeAuditoriaTest.php`: borrar el test «sin activitylog la auditoría se desactiva en vez
     de romperse» (contradice `AuditoriaEsObligatoriaTest` de develop, que manda); el resto igual.
   - `tests/Feature/PurgaDeCodigosEnClaroTest.php`: unión. Rutas de develop (`2026_10_20…`), lista de
     publicación de la rama, test de huella HMAC de la rama, test `$2a$` de develop, y se repone el test
     `it('conserva los hashes argon2i, argon2id y bcrypt $2b$ y borra el resto', …)` que la rama había borrado,
     copiado literal de `git show 7d52801:tests/Feature/PurgaDeCodigosEnClaroTest.php` (base de merge, `:96`), con la
     ruta de la migración de develop (la migración unida los protege).
   - `tests/Feature/DocumentacionTest.php`: unión (los dos tests nuevos tienen nombres distintos; se conservan
     ambos), con la ruta de la migración de develop y `hefesto-mfa.verificado` de la rama.
   - `README.md`: el texto de la rama (prefijos, rutas `/mfa/…`, tags) + lo de develop (`shared`/`ui ^0.2`,
     activitylog obligatorio, `migrate` tras publicar, migración irreversible, auditoría obligatoria, párrafo
     «el step-up no se degrada en silencio» redactado con `StepUp` y no con `MfaStepUp::requiresTwoChannels()`,
     y con la frase literal «al encender el step-up, las cuentas con un solo canal solo entran con un código de rescate emitido por quien administra el sistema; para que entren solas necesitan un segundo canal o que el step-up se apague»; los códigos de recuperación no completan el step-up).
     Debe contener `v0.2.0`, no «aún no está publicada», ni `github.com/buguenocesar92/`. Fuera la frase «sin
     él, el paquete no audita».
   - `CHANGELOG.md`: conservar ambos bloques; una sola `### Seguridad` en `[Sin publicar]` con las entradas de
     las dos ramas; la `### Cambiado` de develop se mantiene; las menciones a `MfaStepUp` se reescriben con
     `StepUp::exigido()`/`StepUp::comprobarSegundoCanal()`, y la entrada del step-up dice la frase literal
     «al encender el step-up, las cuentas con un solo canal solo entran con un código de rescate emitido por quien administra el sistema; para que entren solas necesitan un segundo canal o que el step-up se apague». Además, una entrada en `### Cambiado` de `[Sin publicar]` marcada **incompatible**: «**Incompatible:** con
     el step-up encendido, una cuenta con un solo canal real ya no entra con un factor ni con un código de
     recuperación; solo con un código de rescate del administrador. Antes de actualizar, revisar las cuentas con un
     solo canal o apagar `step_up`. Si el correo no está entre los `metodos_permitidos`, el rescate no se puede usar
     y una cuenta de un solo canal no tiene salida con el step-up encendido. Tras entrar con el rescate, la persona debe registrar un segundo canal en `/mfa/metodos`; si no, cada ingreso necesita otro rescate, que vuelve a rotar su contraseña.»
   - `README.md`: en el mismo párrafo de la frase del step-up, la frase literal «Tras entrar con el rescate, la persona debe registrar un segundo canal en `/mfa/metodos`; si no, cada ingreso necesita otro rescate, que vuelve a rotar su contraseña.»
   - Cada frase literal que exige un test (la del step-up en README/CHANGELOG y «Antes de actualizar, revisar las
     cuentas con un solo canal o apagar `step_up`.») va en **una sola línea física**, sin cortarla, aunque el plan la
     muestre partida.
   - `tests/Feature/DocumentacionTest.php`: además de la unión de abajo, un test nuevo
     `it('el README avisa que con step-up una cuenta de un canal solo entra con rescate', …)` que exige en
     `README.md` la frase literal de arriba y en `CHANGELOG.md` la cadena `Antes de actualizar, revisar las cuentas con un
     solo canal o apagar \`step_up\`.` y, en ambos archivos, la cadena `Tras entrar con el rescate, la persona debe registrar un segundo canal en \`/mfa/metodos\`; si no, cada ingreso necesita otro rescate, que vuelve a rotar su contraseña.` (rojo propio en el paso 4b, antes de escribir el texto del README).
   - `tests/Unit/CiCorreEnElXeonTest.php`: develop lo borró; debe quedar borrado.
4. Acotado (no sube Laravel, Filament, Livewire ni Pest; `composer.lock` es local y no se versiona), registrado:
   `bash $S/verificar.sh mfa-integrar-develop 1 '~/bin/carga-segura mfa-integrar-develop -- composer update --no-interaction hefesto/laravel-shared hefesto/laravel-ui spatie/laravel-activitylog larastan/larastan composer/semver --with-all-dependencies'`. Si falla por autenticación con los VCS de
   `Hefesto-spa` o porque no existe la versión `^0.2`, `bloqueo.md` con la línea de error y PARAR. **Prohibido**
   crear o editar `auth.json`, exportar `COMPOSER_AUTH` o tocar tokens.
4b. Tests nuevos `fallo() no deja que las propiedades extra pisen el motivo` y `rescateEmitido() deja origen=consola…`
   + sus rojos (ver `Auditoria.php` arriba; uno por `--filter`).
   Y el test nuevo de `DocumentacionTest` («el README avisa que con step-up una cuenta de un canal solo entra con
   rescate») con su rojo
   `bash $S/verificar.sh mfa-integrar-develop 1 --rojo '~/bin/carga-segura mfa-integrar-develop -- ./vendor/bin/pest tests/Feature/DocumentacionTest.php --filter="solo entra con rescate"'`;
   por eso, en el paso 3, la frase literal del step-up y la entrada `### Cambiado` incompatible **no** se escriben
   todavía en `README.md`/`CHANGELOG.md`: se escriben en 4c.
4c. Escribir `fallo`, `verificado`, `rescateEmitido` (y las constantes) en `Auditoria` y la llamada de
   `CodigoDeRescate`; y la frase del step-up en `README.md` y `CHANGELOG.md` (`### Seguridad` y `### Cambiado`).
4d. Verde de los tests nuevos y luego los dos rojos de mutación de `Auditoria` (ver arriba).
5. `./vendor/bin/pint` sobre los archivos PHP resueltos.
5a. PHPStan nivel 8 sobre lo de `src/` que entra en el merge (el pre-commit, `.githooks/pre-commit:56-103`, lo corre
   igual y cancelaría el commit): primero `git add` (paso 5b) y luego registrar
   `bash $S/verificar.sh mfa-integrar-develop 1 '~/bin/carga-segura mfa-integrar-develop -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress $(git diff --cached --name-only --diff-filter=ACMR -- "src/*.php")'`.
   Si falla, `bloqueo.md` con la salida y PARAR (sin `merge --abort`).
5b. `git -C <ruta> add -- <cada archivo resuelto en el paso 3, los escritos en 4b-4c y los que reformateó Pint>` (un
   merge solo commitea lo preparado) y `git -C <ruta> status --porcelain` debe mostrar solo rutas preparadas.
6. Commit del merge con el mensaje de abajo. Después, registrar
   `bash $S/verificar.sh mfa-integrar-develop 1 'test -z "$(git status --porcelain)" && echo arbol-limpio'`.

`tests/Feature/AuditoriaSeUsaTest.php` (de develop) exige solo que `Auditoria.php` declare los tres eventos
(`mfa.fallido`, `mfa.verificado`, `mfa.rescate_emitido`), las tres constantes con esos valores, los métodos `fallo`,
`verificado` y `rescateEmitido`, y que **no** exista `disponible`: no exige llamadores (leído el 10-dic con
`git show origin/develop:tests/Feature/AuditoriaSeUsaTest.php`). Las llamadas `Auditoria::registrar('mfa.verificado', …)`
de la rama se quedan.

**Tests de aceptación (todos de develop o de la rama, ya escritos; deben pasar sin debilitar aserciones):**
`tests/Feature/AuditoriaEsObligatoriaTest.php`, `tests/Feature/AuditoriaSeUsaTest.php`,
`tests/Feature/MfaAuditoriaTest.php`, `tests/Feature/AuditoriaActivitylog5Test.php`,
`tests/Unit/ContratoDeAuditoriaTest.php`, `tests/Feature/PurgaDeCodigosEnClaroTest.php`,
`tests/Feature/MigracionDePurgaInstaladaTest.php`, `tests/Feature/DocumentacionTest.php`,
`tests/Feature/RepositoriosEnLaOrganizacionTest.php`, `tests/Feature/LockSincronizadoTest.php`,
`tests/Unit/CiCorreEnGithubTest.php`, `tests/Unit/CiHospedadoSinXeonTest.php`,
`tests/Unit/CiAccionesFijadasTest.php`, `tests/Unit/CiWorkflowSecurityTest.php`,
`tests/Feature/MfaStepUpTest.php` (regresión de la rama), `tests/Feature/CredencialesPorDuenoTest.php`
(regresión de `mfa-dueno-polimorfico`), `tests/Unit/CiSinTokenEnDiscoTest.php` (de la rama, valida todos los
workflows contra el `ci.yml` de develop), `tests/Feature/MfaCanalDeAuditoriaTest.php` (3 eventos por canal, incluido el
rescate por consola, `:27-51`), `tests/Feature/MfaCodigoDeRescateTest.php` y `tests/Feature/MigracionesDe126Test.php`
(prefijos de fecha sin repetir, `:29-48`).

**Verificación:**
- `bash $S/verificar.sh mfa-integrar-develop 1 'test -z "$(git ls-files -u)" && ! git grep -nE "^(<<<<<<<|>>>>>>>)( |$)" -- . ":!vendor" && test ! -e src/Support/MfaStepUp.php && test ! -e database/migrations/purgar_los_codigos_mfa_en_claro.php.stub && test ! -e tests/Unit/CiCorreEnElXeonTest.php && git merge-base --is-ancestor origin/develop HEAD'`
- `bash $S/verificar.sh mfa-integrar-develop 1 '~/bin/carga-segura mfa-integrar-develop -- ./vendor/bin/pest tests/Feature/AuditoriaEsObligatoriaTest.php tests/Feature/AuditoriaSeUsaTest.php tests/Feature/MfaAuditoriaTest.php tests/Feature/AuditoriaActivitylog5Test.php tests/Unit/ContratoDeAuditoriaTest.php tests/Feature/PurgaDeCodigosEnClaroTest.php tests/Feature/MigracionDePurgaInstaladaTest.php tests/Feature/DocumentacionTest.php tests/Feature/RepositoriosEnLaOrganizacionTest.php tests/Feature/LockSincronizadoTest.php tests/Unit/CiCorreEnGithubTest.php tests/Unit/CiHospedadoSinXeonTest.php tests/Unit/CiAccionesFijadasTest.php tests/Unit/CiWorkflowSecurityTest.php tests/Feature/MfaStepUpTest.php tests/Feature/CredencialesPorDuenoTest.php tests/Unit/CiSinTokenEnDiscoTest.php tests/Feature/MfaCanalDeAuditoriaTest.php tests/Feature/MfaCodigoDeRescateTest.php tests/Feature/MigracionesDe126Test.php tests/Feature/TotpCastCifradoTest.php'`
  (`TotpCastCifradoTest` cubre los casts `CifradoCast`/`EncryptedSeguro` de `hefesto/laravel-shared`, que pasa a `^0.2`).
- `bash $S/verificar.sh mfa-integrar-develop 1 '! git grep -nE "Auditoria::(disponible|forzarDisponibilidad)\(" -- src tests config && ! grep -nE "function (disponible|forzarDisponibilidad)|self::disponible\(" src/Support/Auditoria.php && ! grep -n "docs/migraciones/2026-10-02" database/migrations/2026_10_20_000000_purgar_los_codigos_mfa_en_claro.php && grep -q "registrarDesdeConsola(self::EVENTO_RESCATE_EMITIDO" src/Support/Auditoria.php && ! git grep -n "activity(.mfa\." -- src'`
- `bash $S/verificar.sh mfa-integrar-develop 1 '! grep -n "loadMigrationsFrom" src/HefestoMfaServiceProvider.php && echo purga-no-se-carga-sola'`
- `bash $S/verificar.sh mfa-integrar-develop 1 'test -f database/migrations/convertir_tablas_mfa_desde_0_2.php.stub && grep -q "hefesto-mfa-migracion-desde-0-2" src/HefestoMfaServiceProvider.php && grep -q "hefesto-mfa-migracion-desde-0-2" database/migrations/crear_ajustes_mfa.php.stub && ~/bin/carga-segura mfa-integrar-develop -- ./vendor/bin/pest tests/Feature/ActualizarDesde020Test.php'`
  (las piezas de `mfa-upgrade-idempotente` sobreviven al merge).
- `bash $S/verificar.sh mfa-integrar-develop 1 '! git grep -nE "MfaStepUp\b|MfaRecoveryCodeManager|TrustedDeviceManager|Support\\\\MfaChallenge|Contracts\\\\MfaChannelInterface|auditoria\.disponible" -- src config tests ":!tests/Feature/MfaStepUpSecurityTest.php"'`
  (APIs de develop que la rama no tiene; el único archivo que aún las usa en la Tarea 1 es el `MfaStepUpSecurityTest`
  de develop, que reescribe la Tarea 2). Si sale algo, `bloqueo.md` con la salida y PARAR.
  (la migración de purga vive como `.php` en `database/migrations/`: solo corre si el anfitrión la publica).
- `bash $S/verificar.sh mfa-integrar-develop 1 'composer validate --strict'`
- `bash $S/verificar.sh mfa-integrar-develop 1 'grep -q "\"web-auth/webauthn-lib\": \"^5.3.18\"" composer.json && grep -q "\"spomky-labs/pki-framework\": \"<1.6.4\"" composer.json'`

**Nota:** el commit del merge todavía contiene el `MfaStepUpSecurityTest.php` de develop, que no compila contra la
rama: ese commit no pasa la suite completa y **no se publica sin la Tarea 2** (el push lo hace el arquitecto
después de la Tarea 2).

**Commit (merge):** `Integra develop en feature/mfa-0-3-0: auditoría obligatoria, purga que conserva $2a$ y la huella HMAC, CI hospedado y repos en Hefesto-spa`

## Tarea 2: el step-up no se degrada en silencio (arreglo de develop portado a `StepUp`; solo el rescate completa con un canal)

**Pasos:**
0a. Antes del rojo, línea base (excluye el `MfaStepUpSecurityTest.php` de develop, que no compila contra la rama y
   podría tumbar la carga de Pest; incluye los tests que encienden el step-up por `MFA_STEP_UP_ENABLED`):
   `bash $S/verificar.sh mfa-integrar-develop 2 '~/bin/carga-segura mfa-integrar-develop -- ./vendor/bin/pest $(git grep -l -e step_up -e STEP_UP -- tests/ | grep -v MfaStepUpSecurityTest.php)'`
   (registra qué tests de step-up hay y su estado). Si ahí ya falla algo, se anota en el commit.
   Los tests que dependen del fallo abierto ya están nombrados en el paso 1; si la línea base muestra otro que falle
   por la misma causa tras el cambio (p. ej. uno que trajo develop), `bloqueo.md` con archivo:línea y PARAR.
0b. Otros caminos que marcan la sesión: correr
   `git -C <ruta> grep -n "MarcaDeVerificacion::marcar(\|DesafioMfa::class)->verificar(\|->verificar(\$usuario, \$metodo" -- src/`
   y anotar en el cuerpo del commit cada llamada con su justificación (p. ej. el alta desde el registro en
   `MetodosDeVerificacion`, que no es un inicio de sesión con step-up). Si alguna marca la sesión de un **inicio de
   sesión** fuera de `VerificarMfa::verificar` y `PasskeyMfaController::verificar` sin pasar por la guarda,
   `bloqueo.md` con archivo:línea y PARAR.
0. Antes de tocar tests: listar cada `it(` de `git show origin/develop:tests/Feature/MfaStepUpTest.php` y de
   `git show origin/develop:tests/Feature/MfaStepUpSecurityTest.php` y, para cada uno, anotar en el cuerpo del
   commit de esta tarea el test de la rama (archivo + nombre) que cubre ese caso, o portarlo a
   `MfaStepUpSecurityTest.php` contra la API de la rama. Un test de develop que afirme que el **rescate** no
   completa el step-up con un canal **no** se porta: lo contradice la decisión de César del 10-dic (se anota así en el
   commit). Si otro no se puede mapear ni portar sin decidir producto, `bloqueo.md` y PARAR.
1. Reemplazar **todo** el contenido de `tests/Feature/MfaStepUpSecurityTest.php` por el test de abajo, y en
   `tests/Feature/MfaStepUpTest.php` reemplazar el test de la línea ~127 («una cuenta que solo tiene correo sigue
   entrando con un factor») por el de abajo («una cuenta que solo tiene correo no completa el step-up con un
   factor»). Además, en `tests/Feature/StepUpNoCuentaLaRecuperacionTest.php`, el test de `:29` «con TOTP y códigos de
   recuperación el step-up no se exige» pasa a llamarse «con TOTP y códigos de recuperación el step-up se exige y falta el
   segundo canal»; su `->and(StepUp::exigido($this->usuario))->toBeFalse();` pasa a `->toBeTrue();` y se agrega
   `expect(fn () => StepUp::comprobarSegundoCanal($this->usuario))->toThrow(\Hefesto\Mfa\Errores\StepUpSinSegundoCanal::class);`;
   el comentario de cabecera (`:11-15`, «…así que no se exige») pasa a «…así que se exige y la verificación falla
   cerrado con `StepUpSinSegundoCanal`». Son los **únicos** tests de la rama que dependen del fallo abierto (revisados
   por el arquitecto el 10-dic en los 12 archivos que encienden el step-up: `AjustesExigenFactorFuerteTest`,
   `AjustesPidenElFactorQueFaltaTest`, `MfaAjustesPanelTest`, `MfaDispositivosAuditoriaTest`, `MfaStepUpTest`,
   `MfaTrustedDeviceTest`, `RefuerzoDeSesionTest`, `StepUpCaducaLasMarcasTest`, `StepUpConDosCanalesRealesTest`,
   `StepUpNoCuentaLaRecuperacionTest`, `StepUpTotpYPasskeyTest`, `Unit/AjustesMfaTest`). Registrar los rojos.
2. `src/Support/StepUp.php`:
   - Docblock de la clase (`StepUp.php:11-13`, «cuando la cuenta tiene más de un canal, se le piden DOS
     factores»): reescribirlo: con el interruptor encendido se piden dos factores distintos sin importar cuántos
     canales tenga la cuenta; si falta el segundo, `comprobarSegundoCanal()` lanza `StepUpSinSegundoCanal`, y la
     única salida es un código de rescate emitido por quien administra el sistema.
   - `exigido()`: quitar la condición de cantidad. Queda: forzado → `true`; interruptor apagado → `false`;
     dispositivo confiable → `false`; si no, `true`. Docblock: la exigencia y la disponibilidad son preguntas
     separadas; la falta de canales NO apaga la exigencia.
   - Nuevo `public static function comprobarSegundoCanal(Authenticatable $usuario): void`: si
     `self::canalesReales($usuario) < 2` lanza `\Hefesto\Mfa\Errores\StepUpSinSegundoCanal::para(self::canalesReales($usuario))`
     (firma de develop: `para(int $canalesUtilizables): self`; si tras el merge es otra, se adapta la llamada,
     nunca la clase). La recuperación sigue sin contar (`canalesReales` ya la excluye).
   - Nueva constante `public const MENSAJE_SIN_SEGUNDO_CANAL = 'Este sistema pide verificar por dos canales distintos en los dispositivos que no conoce, y tu cuenta solo tiene uno disponible. Pide a quien administra el sistema un código de rescate, que habilite un segundo canal o que quite esa exigencia.';`
     (texto de develop, `VerificarMfa::stepUpIncompleto`, con la salida del rescate): es el único lugar donde vive.
   - `repiteElPrimerCanal()` no cambia.
3. `src/Livewire/VerificarMfa.php`: **una sola guarda**, anclada por texto (no por número de línea):
   inmediatamente después de la línea `$exigeStepUp = StepUp::exigido($usuario);` y antes de
   `if (StepUp::repiteElPrimerCanal(`. Forma exacta:
   ```php
   // Se lee UNA vez y la misma variable se usa aquí y en el camino del correo (no se vuelve a consultar
   // la caché más abajo: si la marca caducara entre dos lecturas, un código normal quedaría con el
   // step-up ya apagado).
   $deRescate = $metodo->id() === 'email' && CodigoPendiente::esDeRescate($usuario);
   $rescateSinSegundoCanal = false;
   if ($exigeStepUp && ! StepUp::forzado()) {
       try {
           StepUp::comprobarSegundoCanal($usuario);
       } catch (StepUpSinSegundoCanal $error) {
           // Decisión de César (10-dic): con un solo canal real, solo el código de rescate que emitió
           // el administrador (acto auditado por consola) completa la verificación.
           if ($deRescate) {
               $exigeStepUp = false;
               $rescateSinSegundoCanal = true;
           } else {
               $selector->descartarDesafioDe($metodo->id());
               $this->stepUpIncompleto($usuario, $metodo->id(), $error);

               return;
           }
       }
   }
   ```
   En el camino del correo, la línea `$deRescate = CodigoPendiente::esDeRescate($usuario);` (hoy tras el comentario
   «El rescate se decide primero…») **se borra**: se usa la variable de arriba. Por qué no queda carrera
   (va al docblock de la guarda): `$huellaLeida` sale del modelo cargado al inicio de la petición y `consumir` es un
   UPDATE condicionado a esa huella; si entre el inicio y la lectura de `$deRescate` alguien emitió un rescate, la
   columna ya no tiene la huella leída y `consumir` no afecta filas; y un código normal no se escribe mientras el rescate
   está vigente (`VerificarMfa.php:481-485`). La huella **no** se relee de la base entre medio. `StepUp::forzado()` queda fuera: el
   refuerzo de `/mfa/ajustes` tiene su regla en `RefuerzoDeSesion::admite` (comprobada antes) y se pide aunque la
   cuenta tenga un solo canal. Así se rechaza **antes** de comprobar o consumir la credencial (no se consume el
   código ni se audita un `mfa.verificado`) para correo normal, TOTP, passkey y recuperación. El rescate sigue por su
   camino de siempre (sesión posterior al rescate, su tope corto, un solo uso) y, como `$exigeStepUp` queda en
   `false`, `StepUp::marcaLaSesion(false)` marca la sesión al acertar. En la auditoría de éxito del correo
   (`Auditoria::registrar('mfa.verificado', $usuario, ['metodo' => 'email'] + ($deRescate ? ['via' => 'rescate'] : []))`)
   se agrega `+ ($rescateSinSegundoCanal ? ['step_up' => 'rescate_sin_segundo_canal'] : [])`.
   Método privado nuevo, firma exacta
   `private function stepUpIncompleto(Model $usuario, string $metodo, StepUpSinSegundoCanal $error): void`
   (portado de develop): audita `Auditoria::fallo($usuario, 'step_up_sin_segundo_canal', ['metodo' => $metodo])`
   **solo una vez por hora y cuenta** (`if ($this->contador()->incrementar('hefesto-mfa:sin-segundo-canal:'.DuenoDeCredencial::clave($usuario), 3600) === 1)`,
   usando `contador()` que ya existe en el componente; evita llenar `activity_log` en bucle, igual que el tope
   solo audita al cruzarlo; el rechazo con el mensaje ocurre en TODAS las peticiones), luego
   `$this->resetErrorBag();`, `$this->addError('code', StepUp::MENSAJE_SIN_SEGUNDO_CANAL);`,
   `$this->dispatch('mfa-fallido');`. `$error` se recibe para dejar su mensaje en el docblock/registro técnico; no se
   muestra. **`mount()` no cambia en esta tarea** (el envío del código al abrir sigue igual).
4. `src/Http/Controllers/PasskeyMfaController.php`: la misma guarda (sin excepción: una passkey nunca es rescate),
   anclada por texto: inmediatamente después de `$exigeStepUp = StepUp::exigido($usuario);` y antes de
   `if (StepUp::repiteElPrimerCanal(`: si `$exigeStepUp && ! StepUp::forzado()` y `StepUp::comprobarSegundoCanal`
   lanza `StepUpSinSegundoCanal`, `$selector->descartarDesafioDe($metodo->id())`, la misma auditoría una vez por hora
   con la misma llave (`app(\Hefesto\Mfa\Support\Topes\ContadorDeIntentos::class)->incrementar(...)`; el FQCN es
   `Hefesto\Mfa\Support\Topes\ContadorDeIntentos`, interfaz de `src/Support/Topes/ContadorDeIntentos.php:5,13`,
   y se importa con `use`) y `['metodo' => 'passkey']`, y `return response()->json(['message' => StepUp::MENSAJE_SIN_SEGUNDO_CANAL], 422);`,
   sin marcar la sesión ni registrar el primer canal. Imports del controlador: `use Hefesto\Mfa\Errores\StepUpSinSegundoCanal;`,
   `use Hefesto\Mfa\Support\DuenoDeCredencial;` y `use Hefesto\Mfa\Support\Topes\ContadorDeIntentos;` (sin el primero,
   el `catch` apuntaría a una clase inexistente del namespace del controlador y nunca atraparía la excepción). En
   `VerificarMfa`, agregar `use Hefesto\Mfa\Errores\StepUpSinSegundoCanal;` (hoy no está).
4b. Textos que describen el fallo abierto, reescritos con la regla nueva («con el step-up encendido, fuera de un
   dispositivo de confianza, se piden dos canales distintos; con un solo canal real la verificación falla cerrado y solo
   un código de rescate del administrador la completa»):
   - `config/hefesto-mfa.php:176-188` («Solo tiene sentido con más de un canal…», «Una cuenta que solo tiene correo
     sigue entrando con un factor…»); el dispositivo confiable sigue entrando con uno.
   - `src/Livewire/VerificarMfa.php:562-565` (comentario sobre `exigido`, «…o con un solo canal disponible, el flujo es
     el de siempre»).
   - `src/Http/Controllers/PasskeyMfaController.php:131-134` (comentario equivalente).
   - `src/Support/StepUp.php:12` («cuando la cuenta tiene más de un canal, se le piden DOS…») y `:57` («quien solo tiene
     correo no se bloquea»), ya cubiertos por el paso 2 (docblocks de la clase y de `exigido()`).
   - Docblock de `StepUp::repiteElPrimerCanal` (`src/Support/StepUp.php:110`, «una cuenta con un solo canal no queda
     bloqueada»): pasa a «con un solo canal no rechaza por repetición: esa cuenta ya la rechazó antes
     `comprobarSegundoCanal`».
   - En el docblock de la guarda de `VerificarMfa`: cubre a todos los métodos que no son correo (TOTP, passkey,
     recuperación y los canales con código como Telegram/WhatsApp), porque va antes de la rama
     `$metodo->id() !== 'email'`; los canales con código no tienen fixture en este paquete y quedan sin test propio.
5. Si otro test de la rama (fuera de los tres nombrados en el paso 1) afirma que una cuenta de un solo canal completa el
   step-up sin rescate, escribir `bloqueo.md` con archivo:línea y PARAR (el arquitecto decide).

**Regla de helpers (Pest carga todos los archivos en la misma corrida):** ningún test nuevo declara una función
o constante global con un nombre que ya exista en `tests/` (p. ej. `passkeyDeAuditoria`, `cookieDeAuditoria`,
`emitirRescate`, `rescatarCuenta`, `entrarTrasElRescate`, `CLAVE_ROBADA`). La preparación copiada va **en línea**
dentro del `it(...)` o en funciones con prefijo `susc` (único de este archivo). Comprobar con
`git grep -n "^function susc\|^const " -- tests/` que no hay duplicados.

**Test de aceptación** `tests/Feature/MfaStepUpSecurityTest.php` (contenido completo; reemplaza el de develop):

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Errores\StepUpSinSegundoCanal;
use Hefesto\Mfa\Http\Middleware\CerrarSesionesRevocadas;
use Hefesto\Mfa\Livewire\VerificarMfa;
use Hefesto\Mfa\Support\CodigoPendiente;
use Hefesto\Mfa\Support\CodigosDeRecuperacion;
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Hefesto\Mfa\Support\RefuerzoDeSesion;
use Hefesto\Mfa\Support\SelectorDeMetodos;
use Hefesto\Mfa\Support\StepUp;
use Hefesto\Mfa\Support\TrustedDevice;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Notification;
use PragmaRX\Google2FA\Google2FA;
use Spatie\Activitylog\Models\Activity;
use Spatie\LaravelPasskeys\Actions\FindPasskeyToAuthenticateAction;
use Spatie\LaravelPasskeys\Models\Passkey as PasskeyModel;

use function Pest\Livewire\livewire;

/**
 * El step-up no puede fallar ABIERTO (arreglo de develop 214f84e, portado a `StepUp`).
 *
 * La exigencia (interruptor y confianza del dispositivo) y la disponibilidad (canales reales de la cuenta)
 * son dos preguntas separadas: con un solo canal la exigencia sigue viva y el segundo factor NO se marca.
 * Única salida con un solo canal (decisión de César, 10-dic): el código de rescate del administrador.
 */
beforeEach(function (): void {
    registrarMetodosFuertesDePrueba();
    Notification::fake();
    config()->set('hefesto-mfa.enabled', true);
    config()->set('hefesto-mfa.show_code', false);

    // Por omisión, cuenta con un solo canal real: el correo. Los tests de recuperación usan otra
    // configuración (TOTP como único canal real), porque con solo correo la recuperación no se ofrece
    // (`Recuperacion.php:24-26`).
    $this->usuario = Usuario::factory()->create();
    $this->actingAs($this->usuario);
});

it('con el step-up encendido la exigencia sigue viva aunque la cuenta tenga un solo canal', function (): void {
    config()->set('hefesto-mfa.step_up.enabled', true);

    expect(StepUp::exigido($this->usuario))->toBeTrue();
});

/** Registra TOTP en la cuenta (copia en línea de `registrarTotpDePrueba`, `MfaStepUpTest.php:39-52`). */
function suscTotp(Usuario $usuario): string
{
    $totp = new \Hefesto\Mfa\Metodos\Totp(\Filament\Auth\MultiFactor\App\AppAuthentication::make()->codeWindow(1));
    $secreto = $totp->nuevoSecreto();
    $g2fa = new \PragmaRX\Google2FA\Google2FA;
    $totp->registrar($usuario, ['secret' => $secreto, 'code' => $g2fa->oathTotp($secreto, $g2fa->getTimestamp() - 1)]);
    $usuario->refresh();

    return $secreto;
}

/** Ids de los métodos disponibles para la cuenta. */
function suscIds(Usuario $usuario): array
{
    return array_map(fn ($m) => $m->id(), app(SelectorDeMetodos::class)->disponibles($usuario));
}

it('comprobarSegundoCanal lanza el error controlado con un solo canal', function (): void {
    config()->set('hefesto-mfa.step_up.enabled', true);
    expect(suscIds($this->usuario))->toBe(['email']);

    expect(fn () => StepUp::comprobarSegundoCanal($this->usuario))->toThrow(StepUpSinSegundoCanal::class);
});

it('los códigos de recuperación no cuentan como segundo canal', function (): void {
    config()->set('hefesto-mfa.step_up.enabled', true);
    config()->set('hefesto-mfa.metodos_permitidos', ['totp', 'recuperacion']);
    suscTotp($this->usuario);
    app(CodigosDeRecuperacion::class)->generar($this->usuario);

    // Condición previa: TOTP es el único canal real y la recuperación SÍ está disponible.
    expect(suscIds($this->usuario->fresh()))->toEqualCanonicalizing(['totp', 'recuperacion']);
    expect(fn () => StepUp::comprobarSegundoCanal($this->usuario->fresh()))->toThrow(StepUpSinSegundoCanal::class);
});

it('un código de recuperación válido no completa el step-up de una cuenta con un solo canal', function (): void {
    config()->set('hefesto-mfa.step_up.enabled', true);
    config()->set('hefesto-mfa.metodos_permitidos', ['totp', 'recuperacion']);
    suscTotp($this->usuario);
    $codigos = app(CodigosDeRecuperacion::class)->generar($this->usuario);
    expect(suscIds($this->usuario->fresh()))->toEqualCanonicalizing(['totp', 'recuperacion']);

    $c = livewire(VerificarMfa::class)
        ->set('metodo', 'recuperacion')
        ->set('code', $codigos[0])
        ->call('verificar')
        ->assertHasErrors('code');

    expect(collect($c->errors()->get('code'))->implode(' '))->toContain(StepUp::MENSAJE_SIN_SEGUNDO_CANAL)
        ->and(MarcaDeVerificacion::estaVerificada())->toBeFalse()
        ->and(Activity::query()->where('event', 'mfa.verificado')->count())->toBe(0)
        // Rechazado ANTES de consumir: el código sigue sirviendo.
        ->and(app(CodigosDeRecuperacion::class)->consumir($this->usuario->fresh(), $codigos[0]))->toBeTrue();
});

it('un solo canal no completa el step-up: error en pantalla, auditoría y sin marca', function (): void {
    config()->set('hefesto-mfa.step_up.enabled', true);
    expect(suscIds($this->usuario))->toBe(['email']);

    $c = livewire(VerificarMfa::class)
        ->set('metodo', 'email')
        ->set('code', codigoEnviadoA($this->usuario))
        ->call('verificar')
        ->assertHasErrors('code')
        ->assertNoRedirect();

    expect(collect($c->errors()->get('code'))->implode(' '))->toContain(StepUp::MENSAJE_SIN_SEGUNDO_CANAL)
        ->and(MarcaDeVerificacion::estaVerificada())->toBeFalse()
        ->and(StepUp::primerCanal())->toBeNull()
        // Rechazado ANTES de consumir: el código sigue vigente y no hubo `mfa.verificado`.
        ->and(CodigoPendiente::estaVigente($this->usuario->fresh()))->toBeTrue()
        ->and(Activity::query()->where('event', 'mfa.verificado')->count())->toBe(0)
        ->and(DB::table('activity_log')->where('properties', 'like', '%step_up_sin_segundo_canal%')->count())->toBe(1);

    // Un segundo intento también se rechaza, pero no vuelve a auditar dentro de la hora.
    $c->set('code', '000000')->call('verificar')->assertHasErrors('code');
    expect(DB::table('activity_log')->where('properties', 'like', '%step_up_sin_segundo_canal%')->count())->toBe(1)
        ->and(MarcaDeVerificacion::estaVerificada())->toBeFalse();
});

it('con el step-up apagado una cuenta de un canal entra con un factor', function (): void {
    config()->set('hefesto-mfa.step_up.enabled', false);

    livewire(VerificarMfa::class)
        ->set('metodo', 'email')
        ->set('code', codigoEnviadoA($this->usuario))
        ->call('verificar');

    expect(MarcaDeVerificacion::estaVerificada())->toBeTrue();
});

it('en un dispositivo de confianza de la cuenta no se exige el segundo canal', function (): void {
    config()->set('hefesto-mfa.step_up.enabled', true);
    $cookie = confiarDispositivoDePrueba();

    $componente = livewire(VerificarMfa::class);
    request()->cookies->set(TrustedDevice::nombre(), (string) $cookie->getValue());
    // Control: la cookie se aplicó (si no, el test pasaría por otra razón).
    expect(StepUp::exigido($this->usuario))->toBeFalse();

    $componente
        ->set('metodo', 'email')
        ->set('code', codigoEnviadoA($this->usuario))
        ->call('verificar');

    expect(MarcaDeVerificacion::estaVerificada())->toBeTrue();
});
/** Passkey registrada y buscador que la encuentra (copia en línea de `passkeyDeAuditoria`, `MfaDispositivosAuditoriaTest.php:56-71`). */
function suscPasskey(Usuario $usuario): void
{
    DB::table('passkeys')->insert([
        'authenticatable_type' => $usuario->getMorphClass(),
        'authenticatable_id' => $usuario->getKey(),
        'name' => 'Llave',
        'credential_id' => 'cred-susc-'.$usuario->getKey(),
        'data' => '{}',
        'created_at' => now(),
        'updated_at' => now(),
    ]);

    $finder = Mockery::mock(FindPasskeyToAuthenticateAction::class);
    $finder->shouldReceive('execute')->andReturn((new PasskeyModel)->forceFill(['authenticatable_type' => $usuario->getMorphClass(), 'authenticatable_id' => $usuario->getKey()]));
    app()->instance(FindPasskeyToAuthenticateAction::class, $finder);
}

/**
 * Emite el rescate por consola y entra con una sesión posterior (copia en línea de `rescatarCuenta` y
 * `entrarTrasElRescate`, `MfaCodigoDeRescateTest.php:61-69,76-81`). Falla si el comando no sale 0.
 */
function suscRescatar(Usuario $usuario): string
{
    expect(Artisan::call('panel:codigo-de-rescate', ['correo' => $usuario->email, '--force' => true]))->toBe(0);
    preg_match('/\b(\d{6})\b/', Artisan::output(), $codigo);

    test()->travel(2)->seconds();
    test()->actingAs($usuario->refresh());
    session()->put(CerrarSesionesRevocadas::CLAVE_INGRESO, (int) now()->getPreciseTimestamp(6));

    return $codigo[1] ?? '';
}

it('la passkey tampoco completa el step-up si es el único canal', function (): void {
    config()->set('hefesto-mfa.step_up.enabled', true);
    config()->set('hefesto-mfa.metodos_permitidos', ['passkey', 'recuperacion']);
    suscPasskey($this->usuario);
    expect(suscIds($this->usuario->fresh()))->toBe(['passkey']);

    $this->withSession(['passkey-authentication-options' => '{"challenge":"x"}'])
        ->postJson(route('hefesto-mfa.passkey.verify'), ['credential' => '{"id":"cred"}'])
        ->assertStatus(422)
        ->assertJson(['message' => StepUp::MENSAJE_SIN_SEGUNDO_CANAL]);

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse()
        ->and(StepUp::primerCanal())->toBeNull()
        ->and(session()->has('passkey-authentication-options'))->toBeFalse()
        ->and(Activity::query()->where('event', 'mfa.verificado')->count())->toBe(0)
        ->and(DB::table('activity_log')->where('properties', 'like', '%step_up_sin_segundo_canal%')->count())->toBe(1);
});

it('el refuerzo de ajustes por la ruta de passkey no choca con la guarda', function (): void {
    config()->set('hefesto-mfa.step_up.enabled', true);
    config()->set('hefesto-mfa.metodos_permitidos', ['passkey', 'recuperacion']);
    suscPasskey($this->usuario);
    MarcaDeVerificacion::marcar('email');
    RefuerzoDeSesion::iniciar($this->usuario->fresh());
    // Control: sin refuerzo forzado el test no probaría nada.
    expect(StepUp::forzado())->toBeTrue();

    $this->withSession(['passkey-authentication-options' => '{"challenge":"x"}'])
        ->postJson(route('hefesto-mfa.passkey.verify'), ['credential' => '{"id":"cred"}'])
        ->assertOk();

    expect(DB::table('activity_log')->where('properties', 'like', '%step_up_sin_segundo_canal%')->count())->toBe(0);
});

it('un rescate emitido por el administrador completa el step-up de una cuenta con un solo canal', function (): void {
    config()->set('hefesto-mfa.step_up.enabled', true);
    expect(suscIds($this->usuario))->toBe(['email']);

    $codigo = suscRescatar($this->usuario);
    // Precondiciones: si el rescate no se emitió, el test no prueba nada.
    expect($codigo)->toMatch('/^\d{6}$/')
        ->and(CodigoPendiente::esDeRescate($this->usuario->fresh()))->toBeTrue();

    livewire(VerificarMfa::class)
        ->set('metodo', 'email')
        ->set('code', $codigo)
        ->call('verificar')
        ->assertHasNoErrors();

    $verificado = Activity::query()->where('event', 'mfa.verificado')->latest('id')->first();
    expect(MarcaDeVerificacion::estaVerificada())->toBeTrue()
        ->and(CodigoPendiente::esDeRescate($this->usuario->fresh()))->toBeFalse()
        ->and($verificado?->properties['via'] ?? null)->toBe('rescate')
        ->and($verificado?->properties['step_up'] ?? null)->toBe('rescate_sin_segundo_canal');
});

it('un código de correo normal no se vuelve rescate: con un canal y step-up se rechaza', function (): void {
    config()->set('hefesto-mfa.step_up.enabled', true);
    expect(suscIds($this->usuario))->toBe(['email'])
        ->and(CodigoPendiente::esDeRescate($this->usuario))->toBeFalse();

    $c = livewire(VerificarMfa::class)
        ->set('metodo', 'email')
        ->set('code', codigoEnviadoA($this->usuario))
        ->call('verificar')
        ->assertHasErrors('code');

    expect(collect($c->errors()->get('code'))->implode(' '))->toContain(StepUp::MENSAJE_SIN_SEGUNDO_CANAL)
        ->and(MarcaDeVerificacion::estaVerificada())->toBeFalse();
});

it('con el correo fuera de la política, una cuenta de solo TOTP no completa el step-up ni tiene rescate', function (): void {
    config()->set('hefesto-mfa.step_up.enabled', true);
    config()->set('hefesto-mfa.metodos_permitidos', ['totp', 'recuperacion']);
    $secreto = suscTotp($this->usuario);
    app(CodigosDeRecuperacion::class)->generar($this->usuario);
    expect(suscIds($this->usuario->fresh()))->toEqualCanonicalizing(['totp', 'recuperacion']);

    $c = livewire(VerificarMfa::class)
        ->set('metodo', 'totp')
        ->set('code', (new Google2FA)->getCurrentOtp($secreto))
        ->call('verificar')
        ->assertHasErrors('code');

    expect(collect($c->errors()->get('code'))->implode(' '))->toContain(StepUp::MENSAJE_SIN_SEGUNDO_CANAL)
        ->and(MarcaDeVerificacion::estaVerificada())->toBeFalse()
        ->and(Activity::query()->where('event', 'mfa.verificado')->count())->toBe(0);

    // El rescate entra por el método `email`, que la política no permite: no hay salida (decisión de César, 10-dic).
    livewire(VerificarMfa::class)->set('metodo', 'email')->set('code', '123456')->call('verificar')->assertHasErrors('code');
    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
});

it('el refuerzo de ajustes no choca con la guarda aunque queden pocos canales', function (): void {
    config()->set('hefesto-mfa.step_up.enabled', true);
    $secreto = suscTotp($this->usuario);
    config()->set('hefesto-mfa.metodos_permitidos', ['totp', 'recuperacion']);
    MarcaDeVerificacion::marcar('email');
    RefuerzoDeSesion::iniciar($this->usuario->fresh());
    // Control: sin refuerzo forzado el test no probaría nada.
    expect(StepUp::forzado())->toBeTrue();

    livewire(VerificarMfa::class)
        ->set('metodo', 'totp')
        ->set('code', (new Google2FA)->getCurrentOtp($secreto))
        ->call('verificar')
        ->assertHasNoErrors();

    expect(StepUp::sesionConDosFactores())->toBeTrue()
        ->and(StepUp::forzado())->toBeFalse()
        ->and(DB::table('activity_log')->where('properties', 'like', '%step_up_sin_segundo_canal%')->count())->toBe(0);
});
```

Notas sobre los cuatro últimos tests del bloque (escritos completos arriba):
- `suscRescatar` comprueba el código de salida del comando y el test fija dos precondiciones (código de 6 dígitos y
  `esDeRescate` verdadero): si el rescate no se emitió (p. ej. falta `users.sesiones_validas_desde`,
  `CodigoDeRescate.php:74`), falla por la precondición y no se confunde con el rojo que se busca.
- La passkey no se mockea en `SelectorDeMetodos` (`final`); la política la da `metodos_permitidos` (`PoliticaMfa.php:21`).
- Si algún helper o ruta citada cambió de nombre tras el merge, se adapta solo la llamada (no la aserción) y se anota
  en el commit; si hace falta cambiar una aserción, `bloqueo.md`.

**Rojos de mutación** (después del verde de la tarea; antes, guardar el diff como se dice abajo):
(a) Excepción del rescate: dentro del `catch (StepUpSinSegundoCanal $error)` de la guarda, cambiar **solo** `if ($deRescate) {`
por `if (false) {` (la variable `$deRescate` y el camino del correo no se tocan), registrar
`bash $S/verificar.sh mfa-integrar-develop 2 --rojo '~/bin/carga-segura mfa-integrar-develop -- ./vendor/bin/pest tests/Feature/MfaStepUpSecurityTest.php --filter="rescate emitido por el administrador completa"'`,
restaurar exactamente esa línea.
(b) Exclusión del refuerzo: cambiar `if ($exigeStepUp && ! StepUp::forzado()) {` de la guarda por `if ($exigeStepUp) {`,
registrar
`bash $S/verificar.sh mfa-integrar-develop 2 --rojo '~/bin/carga-segura mfa-integrar-develop -- ./vendor/bin/pest tests/Feature/MfaStepUpSecurityTest.php --filter="refuerzo de ajustes no choca"'`,
y restaurar exactamente esa línea.
(c) Exclusión del refuerzo en la ruta de passkey: en `PasskeyMfaController` cambiar `if ($exigeStepUp && ! StepUp::forzado())`
por `if ($exigeStepUp)`, registrar
`bash $S/verificar.sh mfa-integrar-develop 2 --rojo '~/bin/carga-segura mfa-integrar-develop -- ./vendor/bin/pest tests/Feature/MfaStepUpSecurityTest.php --filter="refuerzo de ajustes por la ruta de passkey"'`
y restaurar exactamente esa línea (mismo control de `diff`, con
`git diff -- src/Http/Controllers/PasskeyMfaController.php > .superpowers/minimax/mfa-integrar-develop/passkey-antes.diff`
guardado antes).
Tras cada restauración, repetir el verde completo del archivo. Si una mutación no da rojo, `bloqueo.md` y PARAR. Antes de mutar, guardar
`git diff -- src/Livewire/VerificarMfa.php > .superpowers/minimax/mfa-integrar-develop/verificar-antes.diff` y, tras
restaurar, `git diff -- src/Livewire/VerificarMfa.php | diff - .superpowers/minimax/mfa-integrar-develop/verificar-antes.diff`
sin salida.

Si `activity_log.properties` no contiene el motivo como texto (otro formato de columna), la aserción `like` del
test «un solo canal no completa» se cambia **solo** por la forma equivalente que use `tests/Feature/MfaAuditoriaTest.php` para leer
propiedades, sin quitarla; se anota en el commit.

**Test reemplazado** en `tests/Feature/MfaStepUpTest.php` (en lugar del de la línea ~126):

```php
it('una cuenta que solo tiene correo no completa el step-up con un factor', function (): void {
    config()->set('hefesto-mfa.step_up.enabled', true);

    livewire(VerificarMfa::class)
        ->set('metodo', 'email')
        ->set('code', codigoEnviadoA($this->usuario))
        ->call('verificar')
        ->assertHasErrors('code');

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse()
        ->and(StepUp::primerCanal())->toBeNull();
});
```

Rojos hoy: nueve en `MfaStepUpSecurityTest` («exigencia viva», «comprobarSegundoCanal», «recuperación no cuenta»,
«código de recuperación válido no completa», «un solo canal no completa», «passkey tampoco», «rescate emitido por el
administrador completa» (rojo por la aserción `step_up` de la auditoría), «código de correo normal no se vuelve
rescate» y «solo TOTP no completa»), más el reemplazado de `MfaStepUpTest` y el reescrito de
`StepUpNoCuentaLaRecuperacionTest`.
Regresión (verdes hoy y después): «apagado», «dispositivo de confianza», «el refuerzo de ajustes no choca» y «el
refuerzo de ajustes por la ruta de passkey» (estos dos con rojo de mutación), y el
resto de `MfaStepUpTest`, `MfaDispositivosAuditoriaTest` y `MfaCodigoDeRescateTest`.

**Verificación:**
- Rojo, **uno por test esperado rojo** (con `--filter`), p. ej.:
  `bash $S/verificar.sh mfa-integrar-develop 2 --rojo '~/bin/carga-segura mfa-integrar-develop -- ./vendor/bin/pest tests/Feature/MfaStepUpSecurityTest.php --filter="exigencia sigue viva"'`,
  y lo mismo para «lanza el error controlado», «no cuentan como segundo canal», «recuperación válido no
  completa», «un solo canal no completa», «passkey tampoco», «rescate emitido por el administrador completa»,
  «código de correo normal no se vuelve rescate», «solo TOTP no completa»; en `MfaStepUpTest.php`, «no completa el step-up con un factor»;
  y en `StepUpNoCuentaLaRecuperacionTest.php`, «se exige y falta el segundo canal».
- Verde: `bash $S/verificar.sh mfa-integrar-develop 2 '~/bin/carga-segura mfa-integrar-develop -- ./vendor/bin/pest tests/Feature/MfaStepUpSecurityTest.php tests/Feature/MfaStepUpTest.php tests/Feature/StepUpNoCuentaLaRecuperacionTest.php tests/Feature/MfaDispositivosAuditoriaTest.php tests/Feature/MfaCodigoDeRescateTest.php tests/Feature/AjustesPidenElFactorQueFaltaTest.php tests/Feature/MfaAuditoriaTest.php'`
- Verde amplio: `bash $S/verificar.sh mfa-integrar-develop 2 '~/bin/carga-segura mfa-integrar-develop -- ./vendor/bin/pest $(git grep -l -e step_up -e STEP_UP -- tests/)'`
  (si falla un test fuera de los nombrados, paso 5: `bloqueo.md`).
- `bash $S/verificar.sh mfa-integrar-develop 2 '! git grep -nE "sentido con más de un canal|solo tiene correo sigue entrando|solo tiene correo no se bloquea|tiene más de un canal, se le piden|con dos canales disponibles se piden|con un solo canal disponible, el flujo es el de siempre|un solo canal no queda bloqueada|así que no se exige" -- src config tests README.md'`
  (cada fragmento cabe en una línea física; cubre también `StepUp.php:12` y `:57` y los comentarios de
  `VerificarMfa.php:562` y `PasskeyMfaController.php:131`, que el paso 4b reescribe).
- `bash $S/verificar.sh mfa-integrar-develop 2 '! git grep -nE "MfaStepUp\b|MfaRecoveryCodeManager|TrustedDeviceManager|Support\\\\MfaChallenge|Contracts\\\\MfaChannelInterface|auditoria\.disponible" -- src config tests'`
- `bash $S/verificar.sh mfa-integrar-develop 2 'test -z "$(git status --porcelain)" && echo arbol-limpio'` (tras el commit;
  si Pint tocó algo fuera de las rutas del `--only`, se suma a ese commit).
- `bash $S/verificar.sh mfa-integrar-develop 2 '~/bin/carga-segura mfa-integrar-develop -- ./vendor/bin/phpstan analyse src/Support/StepUp.php src/Livewire/VerificarMfa.php src/Http/Controllers/PasskeyMfaController.php src/Support/Auditoria.php --memory-limit=1G'`

**Commit:** `git -C <ruta> -c core.fsmonitor=false commit --only -- config/hefesto-mfa.php src/Support/StepUp.php src/Livewire/VerificarMfa.php src/Http/Controllers/PasskeyMfaController.php tests/Feature/MfaStepUpSecurityTest.php tests/Feature/MfaStepUpTest.php tests/Feature/StepUpNoCuentaLaRecuperacionTest.php`
(más los que Pint obligue a tocar dentro de esos), mensaje
`fix(mfa): el step-up no se degrada en silencio con un solo canal; solo el rescate del administrador lo completa`

## Tarea 3: segundo método obligatorio tras el rescate y step-up imposible que falla cerrado (decisión 3 de César, 10-dic)

**Diagnóstico (medido en la rama antes del merge; tras las Tareas 1-2 buscar por símbolo, no por línea):**
- Tras el rescate, la sesión queda marcada sin `CLAVE_DOS_FACTORES` (`StepUp::completarCon`) y `ExigirSegundoFactor`
  (`src/Http/Middleware/ExigirSegundoFactor.php:92-104`) deja pasar a cualquier sesión verificada: la persona entra al
  sistema con un solo canal y el siguiente ingreso necesita otro rescate, que rota la contraseña de nuevo (bucle).
- `AjustesMfa::habilitado('step_up')` (`src/Support/AjustesMfa.php:100-127`) devuelve `false` en silencio cuando
  `canalesParaElStepUp()` (`:508-524`) da menos de 2: un step-up pedido por configuración o por la fila de
  `mfa_settings` sin dos métodos se apaga solo (falla **abierto**). Además `canalesParaElStepUp()` no mira la
  política del sistema (`PoliticaMfa::permitidosDelSistema()`, `src/Support/PoliticaMfa.php:19-24`): con
  `metodos_permitidos = ['totp', 'recuperacion']` cuenta correo, TOTP y passkey (3) aunque las cuentas solo puedan
  registrar TOTP.
- La pantalla ya rechaza encender el step-up con menos de dos canales (`AjustesMfa::guardar` → `motivo('step_up')`,
  `:271`), pero **apagar** un canal con el step-up encendido no se controla.
- `MetodosDeVerificacion` ya tiene una región `$aviso` (`role="status"`, `resources/views/metodos-de-verificacion.blade.php:39`)
  que `mount()` llena (`src/Livewire/MetodosDeVerificacion.php:123-131`).

**Regla (César):** si el correo no está entre los métodos permitidos y no hay ningún otro método registrable, el
step-up no se puede activar. Se implementa como la regla general que la contiene: **con menos de dos métodos reales
que las cuentas puedan registrar** (encendidos en `AjustesMfa` **y** en `metodos_permitidos`; la recuperación no
cuenta) el step-up no se activa. Es más estricta que la frase literal (también cubre «solo el correo permitido»,
donde la cuenta rescatada tampoco tendría segundo método que registrar y el bucle volvería).

**Pasos:**
1. Tests nuevos `tests/Feature/StepUpSegundoMetodoTrasRescateTest.php` (texto exacto abajo). Rojos, uno por test:
   `bash $S/verificar.sh mfa-integrar-develop 3 --rojo '~/bin/carga-segura mfa-integrar-develop -- ./vendor/bin/pest tests/Feature/StepUpSegundoMetodoTrasRescateTest.php --filter="no usa el sistema hasta registrar"'`,
   y lo mismo con `--filter="falla cerrado con un mensaje claro"`, `--filter="apagar un método que dejaría"` y
   `--filter="con dos métodos registrables"` (este último rojo porque `stepUpPedidoSinMetodos` no existe),
   `--filter="no hereda la marca"` y `--filter="sin step-up la marca se olvida"`.
2. `src/Errores/StepUpMalConfigurado.php` (nuevo, `final class StepUpMalConfigurado extends RuntimeException`, mismo
   estilo de docblock que `StepUpSinSegundoCanal`) con
   `public static function sinMetodosRegistrables(): self` y el mensaje exacto:
   `El step-up está encendido, pero el sistema tiene menos de dos métodos que las cuentas puedan registrar (encendidos y permitidos en metodos_permitidos; la recuperación no cuenta). Nadie podría completar dos factores: enciende otro método o apaga el step-up.`
3. `src/Support/AjustesMfa.php`:
   - `canalesParaElStepUp()` pasa a `canalesParaElStepUp(?string $sin = null): int`: además de lo que ya pide, el
     canal tiene que estar en `PoliticaMfa::permitidosDelSistema()` y ser distinto de `$sin`. Docblock: suma «y que la
     política del sistema lo permita (`metodos_permitidos`): un método que nadie puede registrar no es un segundo
     canal». Los dos usos actuales (`habilitado`, `motivo`) lo llaman sin argumento.
   - Nuevo `private function stepUpPedido(): bool` = `($this->valorDeLaFila('step_up') ?? $this->valorDeLaConfiguracion('step_up')) && $this->faltanRequisitos('step_up') === []`.
   - Nuevo `public function stepUpPedidoSinMetodos(): bool` = `$this->stepUpPedido() && $this->canalesParaElStepUp() < 2`,
     con docblock: el step-up lo pidió alguien (fila o configuración) y no se puede cumplir.
   - En `guardar()`, **dentro** del cierre del cerrojo y antes de `$this->escribir(...)`: si `! $valor`, la clave no es
     `step_up` ni el correo: primero `foreach ($this->claves() as $otra) { Cache::forget($this->claveDeCache($otra)); }`
     (como el bloque del mínimo: `canalesParaElStepUp` lee `habilitado()` de todas las claves), y luego, si
     `$this->stepUpPedido()` y `$this->canalesParaElStepUp($clave) < 2` →
     `throw AjusteMfaNoPermitido::dejariaElStepUpSinMetodos($clave);`.
   - `habilitado()` y `motivo()` no cambian de forma (el panel sigue mostrando «apagado» con su motivo).
4. `src/Support/AjusteMfaNoPermitido.php`: `public static function dejariaElStepUpSinMetodos(string $clave): self`
   con el mensaje `Con el step-up encendido hacen falta al menos dos métodos que las cuentas puedan registrar: apaga primero el step-up para apagar «{$clave}».`
   (mismo patrón que `sinElMinimo`).
5. `src/Support/StepUp.php`:
   - `exigido()`: el `if (! self::habilitado()) { return false; }` pasa a
     ```php
     if (! self::habilitado()) {
         // Pedido y sin dos métodos registrables: falla CERRADO, nunca un «false» que deja entrar con un factor.
         if (app(AjustesMfa::class)->stepUpPedidoSinMetodos()) {
             throw StepUpMalConfigurado::sinMetodosRegistrables();
         }

         return false;
     }
     ```
     (después del `forzado()`, que no cambia). `StepUp::habilitado()` **no** lanza (lo usan `MetodosDeVerificacion` y
     `RefuerzoDeSesion` para mostrar estado).
   - `public const MENSAJE_MAL_CONFIGURADO = 'El sistema pide dos métodos de verificación, pero no tiene dos que las cuentas puedan registrar. Avisa a quien lo administra.';`
   - `public const CLAVE_SEGUNDO_METODO_PENDIENTE = 'hefesto-mfa.segundo-metodo-pendiente';`
   - `public const MENSAJE_SEGUNDO_METODO_PENDIENTE = 'Entraste con un código de rescate y tu cuenta tiene un solo método. Registra aquí un segundo método para seguir: hasta entonces no puedes usar el sistema.';`
   - `public static function exigirSegundoMetodoTrasRescate(): void`: guarda en la sesión
     `CLAVE_SEGUNDO_METODO_PENDIENTE` = `DuenoDeCredencial::claveDeLaSesion()` (si es `null`, no guarda nada).
   - `public static function segundoMetodoPendiente(Authenticatable $usuario): bool`: lee la marca; si no hay, `false`;
     si no es `DuenoDeCredencial::claveDeLaSesion()` (otra cuenta en la misma sesión), la borra y `false`; si
     `! self::habilitado()` (el step-up se apagó después), la borra y `false`; si
     `self::canalesReales($usuario) >= 2`, la borra y `false`; si no, `true`.
5b. Mensaje claro, no un 500: en `src/Livewire/VerificarMfa.php` (`verificar()`) y en
   `src/Http/Controllers/PasskeyMfaController.php` (`verificar()`), la línea `$exigeStepUp = StepUp::exigido($usuario);`
   pasa a `try { $exigeStepUp = StepUp::exigido($usuario); } catch (StepUpMalConfigurado $error) { report($error); $selector->descartarDesafioDe($metodo->id()); … return; }`,
   donde `…` es en `VerificarMfa`: `$this->resetErrorBag(); $this->addError('code', StepUp::MENSAJE_MAL_CONFIGURADO); $this->dispatch('mfa-fallido');`
   y en el controlador: `return response()->json(['message' => StepUp::MENSAJE_MAL_CONFIGURADO], 422);` (sin marcar la
   sesión). `use Hefesto\Mfa\Errores\StepUpMalConfigurado;` en los dos. Si `mount()` u otro camino de `VerificarMfa`
   también llama a `StepUp::exigido`, la misma captura; listarlos en el commit.
6. `src/Livewire/VerificarMfa.php`: en el camino del correo, inmediatamente **antes** del
   `$this->redirectAfterVerification();` que sigue a `Auditoria::registrar('mfa.verificado', $usuario, ['metodo' => 'email'] + …)`,
   `if ($rescateSinSegundoCanal) { StepUp::exigirSegundoMetodoTrasRescate(); }`.
7. `src/Http/Middleware/ExigirSegundoFactor.php`: después del bloque `if (! MarcaDeVerificacion::estaVerificada()) { … }`
   y antes del `return $next($request);` final:
   `if (($usuario = Auth::user()) !== null && ! $request->routeIs('hefesto-mfa.metodos', 'hefesto-mfa.respaldo', 'hefesto-mfa.passkey.register', 'hefesto-mfa.passkey.register.options') && StepUp::segundoMetodoPendiente($usuario)) { return redirect()->route('hefesto-mfa.metodos'); }`
   (sin la exclusión, un anfitrión que ponga `hefesto-mfa` en `hefesto-mfa.middleware` haría que `/mfa/metodos` se
   redirija a sí misma).
   (las exenciones y la salida, que van antes, siguen libres: la persona puede cerrar sesión).
8. `/mfa/ajustes` **no** necesita código nuevo: con un solo canal `ReforzarSesionParaAjustes` ya redirige a
   `/mfa/metodos` (`RefuerzoDeSesion::iniciar`, `src/Support/RefuerzoDeSesion.php:116-119`); el test lo afirma como
   regresión. Las rutas de `/mfa/metodos` y del alta de passkey no
   cambian: usan `ExigirMfaVerificado`, no `ExigirSegundoFactor`, y son justo donde se registra el segundo método.
9. `src/Livewire/MetodosDeVerificacion.php`, `mount()`: `$this->aviso` pasa a
   `(($u = auth()->user()) !== null && StepUp::segundoMetodoPendiente($u) ? StepUp::MENSAJE_SEGUNDO_METODO_PENDIENTE : null) ?? RefuerzoDeSesion::avisoSinFactorFuerte();`
   (o su forma equivalente legible, con el mismo orden de prioridad).
10. `tests/Feature/MfaStepUpSecurityTest.php` (de la Tarea 2): con la regla nueva, dos tests dejan el sistema con un
    solo método registrable y ahora fallarían por configuración, no por la cuenta. Se cambia **solo** su línea de
    `metodos_permitidos`, para que el sistema tenga dos métodos y la cuenta uno: en «la passkey tampoco completa el
    step-up si es el único canal», `['passkey', 'recuperacion']` → `['passkey', 'totp', 'recuperacion']`; en «con el
    correo fuera de la política, una cuenta de solo TOTP…» y en «un código de recuperación válido no completa el step-up
    de una cuenta con un solo canal», `['totp', 'recuperacion']` → `['totp', 'passkey', 'recuperacion']`. Lo mismo en
    el `beforeEach` de `tests/Feature/StepUpNoCuentaLaRecuperacionTest.php:19` (la cuenta no tiene passkey, así que
    `disponibles` sigue siendo `['totp', 'recuperacion']`).
    Los dos tests de refuerzo (`forzado()` va antes) no cambian.
11. Otros tests de la suite que enciendan el step-up con menos de dos métodos registrables y ahora fallen con
    `StepUpMalConfigurado`: si el test prueba otra cosa (la cuenta, la pantalla), se le agrega a `metodos_permitidos`
    o se enciende **un** método que la cuenta del test no tiene, sin tocar aserciones, y se lista en el cuerpo del
    commit con su porqué. Si el test afirma justamente que el step-up se apaga solo con un canal, `bloqueo.md` con
    archivo:línea y PARAR (el arquitecto decide).
12. Documentación: en `README.md`, `CHANGELOG.md` y `tests/Feature/DocumentacionTest.php`, la frase de la Tarea 1
    «Tras entrar con el rescate, la persona debe registrar un segundo canal en `/mfa/metodos`; si no, cada ingreso
    necesita otro rescate, que vuelve a rotar su contraseña.» se reemplaza, en una sola línea física, por
    «Tras entrar con el rescate, el sistema obliga a registrar un segundo método en `/mfa/metodos` antes de dar acceso al resto del sistema.»
    y se agrega a continuación, también en los tres: «Con el step-up encendido, el sistema necesita al menos dos
    métodos que las cuentas puedan registrar (encendidos y en `metodos_permitidos`; la recuperación no cuenta): si
    no los tiene, la verificación falla con `StepUpMalConfigurado` y la pantalla de ajustes no deja encenderlo ni
    apagar el método que lo dejaría sin dos.» (una sola línea física). El test de `DocumentacionTest` exige las dos.

**Test exacto** (`tests/Feature/StepUpSegundoMetodoTrasRescateTest.php`):

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Errores\StepUpMalConfigurado;
use Hefesto\Mfa\Http\Middleware\CerrarSesionesRevocadas;
use Hefesto\Mfa\Livewire\VerificarMfa;
use Hefesto\Mfa\Metodos\Totp;
use Hefesto\Mfa\Support\AjusteMfaNoPermitido;
use Hefesto\Mfa\Support\AjustesMfa;
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\Route;
use Filament\Auth\MultiFactor\App\AppAuthentication;
use Hefesto\Mfa\Support\StepUp;
use PragmaRX\Google2FA\Google2FA;

use function Pest\Livewire\livewire;

/**
 * Decisión 3 de César (10-dic): tras el rescate, una cuenta de un solo canal registra un segundo método antes de
 * usar el sistema (corta el bucle rescate → rotación de contraseña), y un step-up que nadie podría cumplir falla
 * cerrado con un mensaje claro en vez de apagarse solo.
 */
beforeEach(function (): void {
    registrarMetodosFuertesDePrueba();
    Notification::fake();
    config()->set('hefesto-mfa.enabled', true);
    config()->set('hefesto-mfa.show_code', false);
    config()->set('hefesto-mfa.step_up.enabled', true);
    Route::middleware(['web', 'auth', 'hefesto-mfa'])->get('/prueba-sistema', fn () => 'adentro');

    $this->usuario = Usuario::factory()->create();
    $this->actingAs($this->usuario);
});

/** Emite el rescate por consola y entra con una sesión posterior (como `suscRescatar` de `MfaStepUpSecurityTest`). */
function smtrRescatar(Usuario $usuario): string
{
    expect(Artisan::call('panel:codigo-de-rescate', ['correo' => $usuario->email, '--force' => true]))->toBe(0);
    preg_match('/\b(\d{6})\b/', Artisan::output(), $codigo);

    test()->travel(2)->seconds();
    test()->actingAs($usuario->refresh());
    session()->put(CerrarSesionesRevocadas::CLAVE_INGRESO, (int) now()->getPreciseTimestamp(6));

    return $codigo[1] ?? '';
}

/** Registra TOTP en la cuenta (copia en línea de `registrarTotpDePrueba`, `tests/Feature/MfaStepUpTest.php`). */
function smtrTotp(Usuario $usuario): string
{
    $totp = new Totp(AppAuthentication::make()->codeWindow(1));
    $secreto = $totp->nuevoSecreto();
    $g2fa = new Google2FA;
    $totp->registrar($usuario, ['secret' => $secreto, 'code' => $g2fa->oathTotp($secreto, $g2fa->getTimestamp() - 1)]);
    $usuario->refresh();

    return $secreto;
}

it('tras entrar con el rescate, una cuenta de un solo canal no usa el sistema hasta registrar un segundo método', function (): void {
    config()->set('hefesto-mfa.ajustes.autorizar', fn (): bool => true);
    $codigo = smtrRescatar($this->usuario);
    expect($codigo)->toMatch('/^\d{6}$/');

    livewire(VerificarMfa::class)->set('metodo', 'email')->set('code', $codigo)->call('verificar')->assertHasNoErrors();

    expect(MarcaDeVerificacion::estaVerificada())->toBeTrue()
        ->and(StepUp::segundoMetodoPendiente($this->usuario->fresh()))->toBeTrue();

    $this->withSession(session()->all())->get('/prueba-sistema')->assertRedirect(route('hefesto-mfa.metodos'));
    $this->withSession(session()->all())->get('/admin')->assertRedirect(route('hefesto-mfa.metodos'));
    $this->withSession(session()->all())->get(route('hefesto-mfa.ajustes'))->assertRedirect(route('hefesto-mfa.metodos'));
    $this->withSession(session()->all())->get(route('hefesto-mfa.metodos'))->assertOk()->assertSee(StepUp::MENSAJE_SEGUNDO_METODO_PENDIENTE);

    smtrTotp($this->usuario);

    $this->withSession(session()->all())->get('/prueba-sistema')->assertOk()->assertSee('adentro');
    expect(StepUp::segundoMetodoPendiente($this->usuario->fresh()))->toBeFalse();
});

it('otra cuenta en la misma sesión no hereda la marca de segundo método pendiente', function (): void {
    session()->put(StepUp::CLAVE_SEGUNDO_METODO_PENDIENTE, 'otra-cuenta');

    expect(StepUp::segundoMetodoPendiente($this->usuario))->toBeFalse()
        ->and(session()->has(StepUp::CLAVE_SEGUNDO_METODO_PENDIENTE))->toBeFalse();
});

it('sin step-up la marca se olvida: la cuenta no queda atrapada en /mfa/metodos', function (): void {
    StepUp::exigirSegundoMetodoTrasRescate();
    expect(session()->has(StepUp::CLAVE_SEGUNDO_METODO_PENDIENTE))->toBeTrue();
    config()->set('hefesto-mfa.step_up.enabled', false);

    expect(StepUp::segundoMetodoPendiente($this->usuario))->toBeFalse()
        ->and(session()->has(StepUp::CLAVE_SEGUNDO_METODO_PENDIENTE))->toBeFalse();
});

it('con el step-up encendido y menos de dos métodos registrables, la verificación falla cerrado con un mensaje claro', function (array $permitidos): void {
    config()->set('hefesto-mfa.metodos_permitidos', $permitidos);

    expect(app(AjustesMfa::class)->stepUpPedidoSinMetodos())->toBeTrue()
        ->and(fn () => StepUp::exigido($this->usuario))->toThrow(StepUpMalConfigurado::class, 'menos de dos métodos que las cuentas puedan registrar');

    // Por la pantalla: con el correo permitido se prueba un código de correo; sin él, TOTP. Mensaje claro, sin marcar.
    if (in_array('email', $permitidos, true)) {
        $c = livewire(VerificarMfa::class)->set('metodo', 'email')->set('code', codigoEnviadoA($this->usuario))->call('verificar');
    } else {
        $secreto = smtrTotp($this->usuario);
        $c = livewire(VerificarMfa::class)->set('metodo', 'totp')->set('code', (new Google2FA)->getCurrentOtp($secreto))->call('verificar');
    }

    $c->assertHasErrors('code');
    expect(collect($c->errors()->get('code'))->implode(' '))->toContain(StepUp::MENSAJE_MAL_CONFIGURADO)
        ->and(MarcaDeVerificacion::estaVerificada())->toBeFalse();
})->with([
    'el correo fuera de la política y solo TOTP registrable (caso de César)' => [['totp', 'recuperacion']],
    'solo el correo permitido' => [['email', 'recuperacion']],
]);

it('la pantalla de ajustes no deja encender el step-up imposible ni apagar un método que dejaría el step-up sin dos', function (): void {
    (require __DIR__.'/../../database/migrations/crear_ajustes_mfa.php.stub')->up();
    $ajustes = app(AjustesMfa::class);

    config()->set('hefesto-mfa.metodos_permitidos', ['totp', 'recuperacion']);
    expect(fn () => $ajustes->guardar($this->usuario, 'step_up', true, 'prueba'))->toThrow(AjusteMfaNoPermitido::class);

    // Sistema con correo, TOTP y passkey: apagar passkey deja dos (se puede); apagar después TOTP dejaría uno.
    config()->set('hefesto-mfa.metodos_permitidos', ['passkey', 'totp', 'email', 'recuperacion']);
    $ajustes->guardar($this->usuario, 'passkey', false, 'prueba');
    expect(fn () => $ajustes->guardar($this->usuario, 'totp', false, 'apagar uno de más'))
        ->toThrow(AjusteMfaNoPermitido::class, 'apaga primero el step-up');
    expect(DB::table('mfa_settings')->where('clave', 'totp')->exists())->toBeFalse();
});

it('con dos métodos registrables el step-up se activa y apagar uno de más sí se puede sin step-up', function (): void {
    config()->set('hefesto-mfa.metodos_permitidos', ['email', 'totp', 'recuperacion']);
    config()->set('hefesto-mfa.canales.passkey.enabled', false);

    expect(app(AjustesMfa::class)->stepUpPedidoSinMetodos())->toBeFalse()
        ->and(StepUp::habilitado())->toBeTrue()
        ->and(StepUp::exigido($this->usuario))->toBeTrue();

    (require __DIR__.'/../../database/migrations/crear_ajustes_mfa.php.stub')->up();
    app(AjustesMfa::class)->guardar($this->usuario, 'step_up', false, 'prueba');
    app(AjustesMfa::class)->guardar($this->usuario, 'totp', false, 'sin step-up se puede');

    expect(DB::table('mfa_settings')->where('clave', 'totp')->value('habilitado'))->toBeFalsy()
        ->and(fn () => StepUp::exigido($this->usuario))->not->toThrow(StepUpMalConfigurado::class);
});
```

Notas para el constructor:
- Si `withSession(session()->all())` no lleva la sesión de la prueba Livewire a la petición HTTP (la marca no llega),
  `bloqueo.md` con la salida y PARAR: no se cambia el test por otro mecanismo sin el arquitecto.
- Los `use` se ordenan con Pint; si `Filament\Auth\MultiFactor\App\AppAuthentication` no es el FQCN que usa
  `tests/Feature/MfaStepUpTest.php`, se usa el de ese archivo (es una copia en línea).
- `crear_ajustes_mfa.php.stub` tiene la guarda de `mfa-upgrade-idempotente` (con la tabla ya en 0.3.0 no hace nada).

**Rojos de mutación** (tras el verde; respaldo con `git diff -- <archivo> > .superpowers/minimax/mfa-integrar-develop/t3-antes.diff`
y restauración comprobada con `git diff -- <archivo> | diff - …` sin salida, como en la Tarea 2):
(a) en `StepUp::exigido`, quitar el `throw` (dejar solo `return false;`) →
`bash $S/verificar.sh mfa-integrar-develop 3 --rojo '~/bin/carga-segura mfa-integrar-develop -- ./vendor/bin/pest tests/Feature/StepUpSegundoMetodoTrasRescateTest.php --filter="falla cerrado con un mensaje claro"'`;
(b) en `ExigirSegundoFactor`, quitar la redirección del segundo método →
`… --filter="no usa el sistema hasta registrar"'`;
(c) en `canalesParaElStepUp`, quitar la condición de `PoliticaMfa::permitidosDelSistema()` →
`… --filter="falla cerrado con un mensaje claro"'`.
(d) en `ExigirSegundoFactor`, quitar la exclusión de rutas → ningún test la cubre en SQLite sin un anfitrión con
`hefesto-mfa` en `hefesto-mfa.middleware`: no se exige rojo, se revisa en el diff.
(e) Rojo de documentación: tras editar `DocumentacionTest` y antes de tocar `README.md`/`CHANGELOG.md`,
`bash $S/verificar.sh mfa-integrar-develop 3 --rojo '~/bin/carga-segura mfa-integrar-develop -- ./vendor/bin/pest tests/Feature/DocumentacionTest.php --filter="solo entra con rescate"'`.
Si una de (a)-(c) no da rojo: `bloqueo.md` y PARAR.

**Verificación:**
- `bash $S/verificar.sh mfa-integrar-develop 3 '~/bin/carga-segura mfa-integrar-develop -- ./vendor/bin/pest tests/Feature/StepUpSegundoMetodoTrasRescateTest.php tests/Feature/MfaStepUpSecurityTest.php tests/Feature/StepUpNoCuentaLaRecuperacionTest.php tests/Feature/MfaStepUpTest.php tests/Unit/AjustesMfaTest.php tests/Feature/MfaAjustesPanelTest.php tests/Feature/DocumentacionTest.php tests/Feature/MfaCodigoDeRescateTest.php'`
- Verde amplio: `bash $S/verificar.sh mfa-integrar-develop 3 '~/bin/carga-segura mfa-integrar-develop -- ./vendor/bin/pest $(git grep -l -e step_up -e STEP_UP -e metodos_permitidos -- tests/)'`
- `bash $S/verificar.sh mfa-integrar-develop 3 '~/bin/carga-segura mfa-integrar-develop -- ./vendor/bin/phpstan analyse src/Support/StepUp.php src/Support/AjustesMfa.php src/Support/AjusteMfaNoPermitido.php src/Errores/StepUpMalConfigurado.php src/Livewire/VerificarMfa.php src/Livewire/MetodosDeVerificacion.php src/Http/Middleware/ExigirSegundoFactor.php src/Http/Controllers/PasskeyMfaController.php --memory-limit=1G'`
- `bash $S/verificar.sh mfa-integrar-develop 3 '! git grep -nF "si no, cada ingreso necesita otro rescate" -- README.md CHANGELOG.md tests && test -z "$(git status --porcelain)"'` (tras el commit)

**Commit:** `git -C <ruta> add -- src/Errores/StepUpMalConfigurado.php tests/Feature/StepUpSegundoMetodoTrasRescateTest.php` y
`git -C <ruta> -c core.fsmonitor=false commit --only -- src/Errores/StepUpMalConfigurado.php src/Support/StepUp.php src/Support/AjustesMfa.php src/Support/AjusteMfaNoPermitido.php src/Livewire/VerificarMfa.php src/Livewire/MetodosDeVerificacion.php src/Http/Middleware/ExigirSegundoFactor.php src/Http/Controllers/PasskeyMfaController.php tests/Feature/StepUpSegundoMetodoTrasRescateTest.php tests/Feature/MfaStepUpSecurityTest.php tests/Feature/StepUpNoCuentaLaRecuperacionTest.php README.md CHANGELOG.md tests/Feature/DocumentacionTest.php`
**más** los tests ajustados en el paso 11 (listados con `git -C <ruta> diff --name-only -- tests/`), mensaje
`fix(mfa): tras el rescate se exige un segundo método y un step-up imposible falla cerrado`

## Tarea final

La registra el arquitecto, no el constructor, en este orden: (1) los chequeos locales livianos; (2) solo si
pasan, el push `git -C /home/cesar/ai-worktrees/hefesto-laravel-mfa-0-3-0 push origin feature/mfa-0-3-0` (sin
force; si `origin` rechaza por no fast-forward, se reporta, nunca `--force`); (3) el remoto.
- (1) Local liviano: `bash $S/verificar.sh mfa-integrar-develop final '~/bin/carga-segura mfa-integrar-develop -- ./vendor/bin/pint --test'`,
  `… final 'composer audit'`, `… final 'red-team-fuzzer .; r=$?; test $r -ne 1 && test $r -ne 2 && test $r -lt 126'` y
  `… final 'universal-pattern-detector --with-semgrep .; r=$?; test $r -ne 1 && test $r -ne 2 && test $r -lt 126'`
  (1 = hallazgo alto; 2 = error del escáner; 126/127 = no instalado o no ejecutable: ninguno es verde).
- (3) Remoto (suite Pest completa + PHPStan nivel 8 + Pint + audit en GitHub, job `pruebas` y `CI listo`), tras el push:
  `bash $S/verificar.sh mfa-integrar-develop final 'for i in $(seq 1 20); do gh pr checks 14 -R Hefesto-spa/hefesto-laravel-mfa >/dev/null 2>&1 && break; sleep 30; done; gh pr checks 14 -R Hefesto-spa/hefesto-laravel-mfa --watch --interval 120 && test "$(gh pr view 14 -R Hefesto-spa/hefesto-laravel-mfa --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b=$(gh pr checks 14 -R Hefesto-spa/hefesto-laravel-mfa --json name,bucket -q ".[] | \"\(.name)=\(.bucket)\"") && test -n "$b" && ! printf "%s\n" "$b" | grep -vqE "=(pass|skipping)$" && printf "%s\n" "$b" | grep -qxF "CI listo=pass" && printf "%s\n" "$b" | grep -qxF "Pest + PHPStan + Pint + audit=pass"'`
  (nombres de los jobs de develop: `pruebas` se llama «Pest + PHPStan + Pint + audit», `ci-listo` «CI listo»; una lista
  vacía no es verde).

  El bucle previo solo espera a que GitHub registre los checks (justo tras el push puede responder «no checks
  reported»); su resultado no es evidencia: la evidencia es el `--watch` y las comprobaciones que siguen.

## Fuera de alcance

- Merge de la PR #14 (zona sensible: queda abierta con CI verde, pendiente de confirmación de otra casa).
- Release, tag, `main`.
- Backlog 0.3.1 (`siguientes.md`), B4-B7.
- Cambiar `repiteElPrimerCanal` o el refuerzo de sesión de ajustes (`RefuerzoDeSesion`).
- Cuentas con dos o más canales: el rescate sigue contando como el canal `email` y se pide el segundo factor, como
  hoy (la decisión de César del 10-dic se limita a las cuentas de un solo canal).
- La conversión desde 0.2.0 (slug `mfa-upgrade-idempotente`, construido antes; aquí solo se conserva en el merge).
- Políticas de MFA propias por cuenta (`PoliticaDeMfa` enlazada por el sistema): la regla de la Tarea 3 mira la política del sistema (`metodos_permitidos`).
- El 422 de `PasskeyMfaController` trae `message`, pero `resources/js/hefesto-mfa-passkeys.js:107-108` ignora el
  cuerpo y muestra «No se pudo validar la passkey…», que invita a reintentar: mostrar el mensaje queda para 0.3.1.
- Riesgo conocido para 0.3.1: encender el step-up desde `/mfa/ajustes` (`mfa_settings`, `StepUp::habilitado`) deja de
  inmediato sin acceso propio a las cuentas de un solo canal y la pantalla no lo avisa; hoy solo lo dicen README y
  CHANGELOG. Pendiente: aviso junto a la casilla con la cantidad de cuentas afectadas.
- `mount()` sigue enviando el código por correo a cuentas de un solo canal con step-up encendido (gasta
  `envios_por_ventana` en correos que no sirven): no es de seguridad; pendiente para 0.3.1.

## Sellado forzado (César, 10-dic, ronda 5 de 5)

La quinta ronda de crítica Opus trajo cinco objeciones menores (verificación, forma e imports; ninguna cambia el diseño
ni abre un vector, porque `$extra` solo lo arman llamadas internas del paquete), aplicadas así:
1. Verificación de la Tarea 1: `test ! -e tests/Unit/CiCorreEnElXeonTest.php`.
2. `fallo()`/`verificado()` filtran `cuando` de `$extra`; el test «pisen el motivo» pasa un `cuando` falso y afirma que
   no gana.
3. README/CHANGELOG y `DocumentacionTest`: frase literal sobre registrar un segundo canal tras el rescate.
4. Grep de textos antiguos de la Tarea 2: suma `así que no se exige` y la carpeta `tests`.
5. Imports nombrados en el controlador y en `VerificarMfa`, y la forma exacta de la respuesta 422.

Nota: un primer `sellar` forzado corrió por error sobre el plan sin estas correcciones; este re-sellado lo reemplaza
antes de cualquier construcción.

## Re-sellado (César, 10-dic, decisión 3)

César autorizó re-sellar con UNA ronda de crítica por la decisión 3 (Tarea 3 nueva, cabecera y verificación de la
Tarea 1 por el orden nuevo con `mfa-upgrade-idempotente`). Nada construido de este slug todavía.
**Esa ronda (19:1x) trajo 7 objeciones, tres de fondo** (la 2: `StepUpMalConfigurado` terminaba en un 500 y no en el
mensaje claro que pidió César; la 3: bucle de redirección en `/mfa/metodos`; la 6: la marca sobrevivía al apagado del
step-up). Las siete están aplicadas en la Tarea 3 (pasos 1, 3, 5, 5b, 7, 8, 10, tests y rojos), pero por la regla de
César (una sola ronda) **no se sella**: queda BLOQUEADO hasta que César autorice otra ronda (11-dic).
También entra en la Tarea 1 el piso de seguridad de `web-auth/webauthn-lib` (`^5.3.18`) y el `conflict` de
`spomky-labs/pki-framework <1.6.4`, que pidió la revisión Opus de `mfa-dueno-polimorfico-r2`.

PLAN_LISTO
