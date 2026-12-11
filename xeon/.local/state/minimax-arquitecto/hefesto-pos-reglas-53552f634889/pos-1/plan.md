# Plan: POS del núcleo, carril `pos-1` (esqueleto, doble llave, ejecutor, bitácora, apertura, autorización y mostrador compartido)

Spec: `docs/superpowers/specs/2026-12-01-modulo-pos-design.md` @ `41567600` (PR #177): §3.1, §4 R-PIN y R-AUT, §6, §10,
§12 fila POS-1, §14 D14 y D15, Anexo A.0, A.1, A.2a, A.3 y A.5. Decisiones vinculantes:
`.superpowers/minimax/pos-1/decisiones.md` (todas, incluidas las del 2-dic y el contrato con #210 del 3-dic).
Entidad Hefesto. Repo `buguenocesar92/hefesto-scaffold`.
Base: `origin/develop` **con** `pos-reglas` (#196), `pos-reglas-endurecer`, `comun`, `caja` y el carril del ancla de la
bitácora (#210) ya fusionados. Rama `feature/pos-1`, worktree `~/ai-worktrees/hefesto-pos-1` (fuera de `/tmp`). El plan
se copia y se sella en ese worktree.

## Diagnóstico

Leído en `7e7e74fb` (punta de `pos-reglas-endurecer`, `~/ai-worktrees/hefesto-pos-endurecer`), en `b2b34689`
(`feature/nucleo-piezas-comunes-spec`, `~/ai-worktrees/hefesto-piezas-comunes`: código de `comun` y plan de `caja`) y
en la spec `41567600`. Las líneas son las de esos commits.

1. **Lo que POS-1 hereda de `pos-reglas`.**
   - `presets/modulos/pos/src/Seguridad/CadenaDeBitacora.php:15-17`: `GENESIS` y los 14 `CAMPOS`; `:25-42` `hash()`;
     `:51-85` `primeraRota()` acepta solo arreglos (`:56`). #210 lo amplía (`verificarConAncla`). POS-1 solo cambia la
     constante `CAMPOS` (`:17`): suma `terminal_id` al final (decisiones, «Spec decidida por el coordinador» 1: el
     terminal va dentro del hash), antes de que exista ningún dato. Las filas literales de
     `CadenaDeBitacoraTest.php:10-28`, `:44-46`, `:68-71`, `CadenaDeBitacoraFilasIlegiblesTest.php:14-29`, `:47-62` y
     `HashAnteriorConSaltoDeLineaTest.php:13-28` necesitan el campo nuevo; si #210 ya está en la base, también
     `anclaFila()` (`AnclaDeBitacoraTest.php`) y `concurrenciaFila()` (`AnclaDeBitacoraConcurrenciaTest.php`).
     `EscritorDeBitacora` deriva sus filas de `CAMPOS`: **verificar tras integrar ambos carriles** que la tabla de
     prueba de #210 y `pos_operaciones` lleven `terminal_id`.
   - `src/Excepciones/ReglaDePosIncumplida.php:7` es `final`; D15-8 (spec `:1235`) y §6 (`:667-669`) piden quitarlo para
     que `AutorizacionPropia` la extienda.
   - `src/Enums/RolCaja.php:22-34` ya trae `alMenos()` e `inferior()`.
   - `src/PosServiceProvider.php:12-19` solo comprueba `hefesto/php` y fusiona la config; `config/pos.php:5-15` trae
     `autoautorizacion` (`:6`) y `umbrales`. **POS-1 no tiene autoautorización** (decisiones, «Sin autoautorización en
     POS-1», regla de César del 1-dic; §14-D7 = false): la Tarea 1 quita la clave, ajusta
     `MaquinasPosTest.php:75` y la línea D7 de `presets/modulos/pos/README.md:24`.
   - `tests/Generador/Modulos/Pos/Arranque.php:27-50` no tiene base de datos y `registrarAutoload()` usa `base_path()`:
     no sirve cuando un dataset se evalúa al recolectar, antes de que exista la aplicación.
2. **Contratos reales de `comun`** (`presets/modulos/comun/src/` en `b2b34689`):
   - `Tenancy/PerteneceATenant.php`: en la versión que entra a develop (`nucleo-comun-r2`,
     `~/ai-worktrees/hefesto-nucleo-comun-r2/presets/modulos/comun/src/Tenancy/PerteneceATenant.php:23-56`) el trait ya
     hace `mergeGuarded(['tenant_id'])` (`:25-28`), toma el tenant del resolutor en `creating` (lanza `TenantNoResuelto`
     si un `tenant_id` explícito no coincide, `:39-41`) y, en `updating`, lanza
     `Hefesto\Modulos\Comun\Tenancy\TenantInmutable` (`extends ViolacionDeTenant`) si cambió `tenant_id` (`:50-54`).
     La spec pide que el `tenant_id` del cuerpo «se ignore» (`:734`): los modelos POS declaran además
     `$guarded = ['id', 'tenant_id']` y **usan la guardia de comun**, sin trait propio. Si el `PerteneceATenant` que
     está en develop no lanza `TenantInmutable`, se para con `bloqueo.md`.
   - `Tenancy/TenantScope.php:22-31`: sin tenant, `1 = 0`. `Tenancy/ResolutorDeTenant.php:13` `tenantActual(): ?string`.
   - `Idempotencia/Idempotencia.php:28-49`: `ejecutar(string $clave, array $entrada, Closure $operacion): array`, clave
     de 1 a 191 caracteres (`:21`, `:30-32`), `ClaveIdempotenciaReutilizada` con otra huella (`:64-66`).
   - `Busqueda/IndiceDeBusqueda.php:53-60` solo acepta los normalizadores `rut|correo|telefono`, y
     `ComunServiceProvider.php:46-51` no enlaza `BlindIndex` suelto: el `ip_hash` (D15-9, spec `:99`, `:1024-1026`) se
     calcula con `Hefesto\Crypto\BlindIndex` construido con `KeyRing::fromConfig` sobre `comun.indice`
     (`config/comun.php:21-24`); `BlindIndex::computeWith` (`packages/hefesto-php/src/Crypto/BlindIndex.php:41-61`)
     devuelve `v{n}:` + 64 hex.
   - Cifrado: el FQCN real es `Hefesto\Shared\Privacidad\CifradoCast` (`Estados/Transicion.php:8`); el borrador decía
     `Hefesto\Shared\Casts\CifradoCast`, que no existe.
   - `tests/Generador/Modulos/Comun/Arranque.php`: hasta r2, en SQLite el esquema raíz completo no migra
     (`create_personas_table` usa `REGEXP_REPLACE`) y los tests con base **se saltan** con un falso verde. El arreglo es
     `nucleo-comun-r5` (`~/ai-worktrees/hefesto-nucleo-comun-r2/.superpowers/minimax/nucleo-comun-r5/plan.md:31-38`):
     `Arranque::registrarFuncionesSqlite()` registra `REGEXP_REPLACE` determinista en la conexión SQLite, y el esquema raíz
     completo migra. El `Arranque` de caja hace lo mismo (decisiones, «Firmas de nucleo-caja corregidas»). Como POS usa
     las tablas de caja (y `users`, `activity_log`, `com_solicitudes`), su `Arranque` migra también el esquema raíz
     **completo** y llama a `registrarFuncionesSqlite()` (de r5). Instala el `DatabaseTransactionsManager` antes de abrir
     la transacción, como comun; `conTenant(?string)` sale de comun.
3. **Contratos de `caja`: todavía es un plan** (`.superpowers/minimax/nucleo-caja/plan.md` en `b2b34689`). Este plan
   usa sus firmas. **Hay que confirmarlas contra el código de caja cuando entre a `develop`**:
   - **Firmas corregidas por dev-a3 antes de construir** (decisiones, «Firmas de nucleo-caja corregidas», 3-dic):
     `Contratos\AutorizaCaja::puede(string $actorId, string $habilidad, ?string $cajaId = null): bool`. `caja` y sus
     `Gate::allows('caja.x', $cajaId)` evalúan al `ActorDeCaja`, no al usuario web. `:86` `bindIf(AutorizaCaja::class,
     DenegarTodo::class)`.
   - `Contratos\ActorDeCaja::actorId(): ?string` y, nuevo, `causante(): ?Model` con
     `(string) causante()->getKey() === actorId()`. Si falta o no cuadra, `caja` lanza `ActorDeCajaNoDisponible` (falla
     cerrado) y usa el causante en `causedBy`. `activity_log.causer_id` es bigint: el actor del POS es siempre un `User`
     con clave entera, nunca un ULID de terminal o asignación.
   - `:95` `Contratos\RegistroDeCajas` (`existe(string): bool`, `nombre(string): string`), sin binding por omisión.
   - `:271-280` `Caja::abrirSesion(string $caja, Dinero $apertura, string $claveIdempotencia): SesionCaja`: primero
     `autorizar('caja.abrir', $caja)` (sobre el `ActorDeCaja`), después `actor()`, registro (`CajaDesconocida`), apertura no
     negativa, `CajaYaAbierta`; guarda `abierta_por = actor()` y `abierta_clave`. `:273` la clave guardada en
     `com_solicitudes` es `caja.<op>:<clave>`.
   - `:117-120` `caj_sesiones` (`caja`, `abierta_por`, `apertura`, `cerrada_en`, `abierta_clave`) y
     `SesionCaja::estado(): EstadoSesion` **derivado, sin columna**. El borrador usaba `usuario_id`, que no existe.
   - `:132-133` `CajaYaAbierta` («Ya hay una caja abierta»), `CajaDesconocida`.
4. **Actor de caja en el mostrador compartido.** En un terminal compartido el usuario web es el dueño de la cookie, no
   el cajero activo (R-PIN, spec `:439-442`). Con las firmas corregidas de caja ya no hace falta «tapar» `Caja::autorizar`:
   caja autoriza y audita con el `ActorDeCaja`, y el del POS (`ActorDelPos`) entrega el cajero activo **solo mientras
   corre el ejecutor**; fuera de él devuelve `null` y caja falla cerrado. `AutorizacionPos::puede` recibe el `actorId` y
   solo concede si coincide con el actor en curso (decisión del arquitecto, 3-dic: fuera del ejecutor niega).
5. **El ancla de la bitácora la entrega #210** (decisiones, «Contrato con #210», 3-dic): la tabla `pos_bitacora_anclas`,
   `Seguridad\EscritorDeBitacora::anexar` y `CadenaDeBitacora::verificarConAncla`. POS-1 aporta en
   `pos_operaciones` las columnas `secuencia` (unsignedBigInteger, `unique(tenant_id, secuencia)`), `hash_anterior` y
   `hash` (char 64), y escribe cada fila **solo** con `EscritorDeBitacora::anexar` dentro de su transacción. `secuencia`
   queda fuera del hash (`CAMPOS` no cambia). Las filas leídas de la base se pasan como **arreglos** (`(array)` de cada
   `stdClass`), como pide la confirmación Opus de `pos-reglas`. **Contrato final sellado por #210** (dev-24, 3-dic,
   rama `feature/pos-bitacora-ancla` sobre `7e7e74fb`), que igual hay que confirmar contra el código al entrar:
   - `anexar(string $tenantId, array $fila, callable $insertar): array` corre **dentro de la transacción del ejecutor**
     (savepoint), hace `insertOrIgnore` y `lockForUpdate` del ancla y devuelve `hash_anterior`, `hash` y `secuencia`;
   - **rechaza** la fila si ya trae `hash`, `hash_anterior` o `secuencia`, o un `tenant_id` distinto de `$tenantId`. Por
     eso el ejecutor le pasa la fila **sin** esos tres campos (y con el `tenant_id` del contexto), y `$insertar` recibe
     la fila completa, ya sellada, y solo hace el insert;
   - `verificarConAncla(iterable $filasOrdenadasPorSecuencia, mixed $ancla): ?RupturaDeBitacora`: null = íntegra; los
     tipos de ruptura son `fila_rota`, `secuencia`, `truncada`, `no_cuadra_con_ancla` y `ancla_invalida`;
   - la migración `presets/modulos/pos/database/migrations/0001_create_pos_bitacora_anclas_table.php` es de #210: las de
     POS-1 parten en `0002`. `tenant_id` es `string(64)`, como `comun` (`0002_create_com_outbox_table.php:15`).
   Si al construir #210 no está en la base, la **Tarea 4 espera** (ver Global); este carril no lo implementa.
6. **La spec manda sobre el borrador en estos puntos:**
   - Usuario técnico: `users.tecnico` no existe y su prueba es pendiente de POS-7 (spec `:537-541`, `:1491`). Se quita
     `EsTecnico` del borrador.
   - `OperacionDeCaja` (spec `:639-659`) trae `objeto(): ?array{tipo, id}` y `operacionAutorizable(): ?string`. Se suma
     `autorizacionId(): ?string`: el ejecutor no tiene otra forma de leer la autorización adjunta.
   - `EscenarioDePrueba` (spec `:629-637`) usa `User` de la aplicación, que no puede aparecer en `src/`: aquí se tipa
     `Authenticatable`. Se le suman `cajaB()`, `supervisorA()`, `habilitadoEnTerminal()` y `pinDe()`, que necesitan las
     fábricas `ejemploValido`.
   - `OtorgarAutorizacion::para(..., solicitante:, autorizador:, pin:)` (spec `:1971`, `:2171`, `:2365`) **se ejecuta
     como el solicitante** (el cajero que opera), y el autorizador se identifica con su PIN. El actor es entonces el
     solicitante (rol mínimo cajero), y el ejecutor comprueba aparte que el autorizador tenga rol supervisor o superior
     vigente en la caja y la habilidad `pos.autorizar`. La columna «cajero: no» de la tabla de §6 (`:572`) se refiere a
     quién puede **ser** autorizador (decisión del arquitecto, 3-dic). Además, sin excepción: el autorizador nunca es
     el solicitante (no hay autoautorización) y la sesión de caja es **siempre explícita** (`sesion:`); los tests del
     Anexo que llaman `para` sin sesión suman `sesion: $e->sesionA()`.
   - §6 (`:585-589`): el `ActorDeCaja` del POS devuelve el actor en curso. La spec dice que fuera del ejecutor lanza
     `OperacionSinEjecutor`; con el contrato corregido de caja devuelve **`null`** y caja falla cerrado con
     `ActorDeCajaNoDisponible` (decisiones, «Firmas de nucleo-caja corregidas»). Con `$cajaId = null`, `AutorizaCaja` concede solo habilidades sin caja (`:590-592`).
   - Adaptaciones mecánicas de los tests del Anexo, sin cambiar su lógica:
     - `Arranque` en vez de `RefreshDatabase` (§11 `:1035-1037`);
     - el namespace `Tests\Generador\Modulos\Pos\Soporte` en vez de `Tests\Feature\...`;
     - `ejecutorPos()` y `ultimaOperacionPos()` en vez de `ejecutor()` y `ultimaOperacion()`, para que no choquen con
       funciones globales de otros tests;
     - el orden por `secuencia`, no por `id`;
     - `Comun::conTenant(null)` en vez de `config(['comun.tenant' => null])`: el resolutor de los tests es una instancia
       y esa config no lo apaga (A.2a `:1812`);
     - `estado()` como método (A.5 `:2285`);
     - el PIN errado de A.5 `:2326` va en `try/catch` (lanza);
     - `objeto_id` como string (A.3 `:2050`);
     - `activar()` pasa a ser método de `EscenarioPos`;
     - `VerificadorDeBitacora::verificar()` en vez de `CadenaDeBitacora::verificar()`, porque `CadenaDeBitacora` la
       edita #210.
7. **Sin rutas en POS-1** (spec `:687-689`, `:1103`): todo se prueba a nivel de dominio. Las versiones HTTP quedan en
   las listas `PENDIENTES_*` de A.1.
8. **Detalles del entorno.**
   - `App\Models\User` tiene id entero y `LogsActivity` (`app/Models/User.php:20-23`); `activity_log` usa
     `nullableMorphs('causer')`, así que `causer_id` es entero.
   - Laravel `^13.0`, Pest `^4.7`, PHP `^8.4` (`composer.json`). `tests/Pest.php:16-18` extiende `TestCase` en
     `Generador`. El CI corre Pest sobre MariaDB (`.github/workflows/ci.yml:69`, `:189`).
   - `phpstan.neon` analiza `presets/` y no `tests/`; `scanDirectories` de `Crypto` y `StateMachine` lo agrega `comun`.
   - Pest arch: el `not->toUse([... Caja::class ...])` de A.1 compara prefijos de namespace. Fuera de `Operaciones`,
     nada en `src/` puede nombrar `Hefesto\Modulos\Caja\Caja` ni `Hefesto\Modulos\Caja\CajaServiceProvider`, y el
     provider comprueba `caja` con `interface_exists(ActorDeCaja::class)`.
   - Argon2id con los costos por omisión (64 MB, t=4) hace lentos los 301 otorgamientos de A.3: el `Arranque` de prueba
     baja `hashing.argon` (solo en tests).

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **Sí: Command.**
- Enlace: https://refactoring.guru/es/design-patterns/command
- Regla de conveniencia (catálogo de `claude-arquitecto.sh patron command`): «Conveniente cuando un método supera las
  50 líneas: extrae la operación a un método privado o a un comando». Aplicabilidad del sitio que se cumple: «Utiliza
  el patrón Command cuando quieras parametrizar objetos con operaciones».
- Casos concretos: `AbrirSesion`, `HabilitarCajero`, `RevocarCajero`, `OtorgarAutorizacion`, `ActivarCajeroConPin` y
  `DesbloquearPin` en este carril, y 12 más en POS-2 a POS-5. Cada una es un objeto (`OperacionDeCaja`) con toda la
  solicitud. Un invocador único (`EjecutorDeOperaciones`) les aplica igual tenant, actor, doble llave, PIN,
  autorización, idempotencia, transacción y bitácora. Sin el comando, el ejecutor sería un `match` por operación de
  cientos de líneas. La spec ya lo exige (`:578-616`).
- Evaluado y **descartado**: Strategy para `HabilidadesDeTenant`, `ActorDeCaja` y `RegistroDeCajas`. Son puntos de
  inyección con una implementación de producción cada uno, sin algoritmos intercambiables en runtime.

## Global

- Namespace `Hefesto\Modulos\Pos\`, carpeta `presets/modulos/pos/`. Tests en `tests/Generador/Modulos/Pos/`
  (namespace `Tests\Generador\Modulos\Pos\…`; soporte en `Soporte/`, fixtures de operación en `Fixtures/`). Cada test
  nuevo empieza con `require_once __DIR__.'/Arranque.php';`.
- **Los tests de este plan son copia literal**: no se renombran ni se cambian valores. Los tests nuevos no declaran
  funciones globales, salvo las de `OperacionesDeCajaContratoTest.php` que trae el plan. Los tests existentes de
  `pos-reglas` no se tocan, salvo los ajustes literales de la Tarea 1 (filas con `terminal_id` y la aserción de
  autoautorización).
- Todo `final`, salvo `ReglaDePosIncumplida`. `declare(strict_types=1)`, PHP ^8.4. Dinero siempre en `int` CLP (en la
  bitácora y en las autorizaciones); hacia `caja`, `Dinero::clp()`. Nada de `float`.
- Migraciones `presets/modulos/pos/database/migrations/000N_create_pos_*_table.php`, portables (SQLite, MariaDB,
  Postgres): `ulid('id')->primary()`, `string('tenant_id', 64)->index()`, `timestamps()`. **Sin claves foráneas**
  (`caj_*`, `inv_*`, `users`): solo índices.
- Modelos con `HasUlids`, `PerteneceATenant` (que trae la guardia `TenantInmutable` de comun) y
  `$guarded = ['id', 'tenant_id']`.
- Mensajes en español, exactos como en este plan (los tests comparan el texto).
- PIN: siempre `#[\SensitiveParameter]` en todo parámetro que lo reciba. Nunca aparece en logs, excepciones,
  bitácora, `activity_log`, huella de idempotencia ni `com_solicitudes`.
- Toda fila de `pos_operaciones` se escribe con `Ejecucion\Bitacora::registrar`, que usa **solo**
  `EscritorDeBitacora::anexar` (#210). Nada de `Operacion::create` ni `DB::table('pos_operaciones')->insert` fuera del
  callable de `anexar`.
- **#210 es dependencia.** `Hefesto\Modulos\Pos\Seguridad\EscritorDeBitacora`, la tabla `pos_bitacora_anclas` y
  `CadenaDeBitacora::verificarConAncla` los entrega otro carril. No se crean, no se copian y no se simulan. Antes de la
  Tarea 4, `test -f presets/modulos/pos/src/Seguridad/EscritorDeBitacora.php`. Si falla, se escribe
  `.superpowers/minimax/pos-1/bloqueo.md` («falta EscritorDeBitacora de #210») y **se PARA** sin empezar la Tarea 4. Si
  la firma difiere de la del Diagnóstico 5, se ajusta solo la llamada en `Bitacora` y `VerificadorDeBitacora`, y se dice
  en el mensaje del commit.
- **Dependencias de `comun` y `caja`:** se usan las firmas de este plan. Si el código fusionado difiere solo en un
  `use` o en el nombre de un parámetro, se ajusta la llamada; si difiere en comportamiento, se para con `bloqueo.md`.
  Prohibido tocar `presets/modulos/comun`, `presets/modulos/caja`, `packages/`, `core-rs/`, `schemas/`,
  `phpstan.neon`, `.github/`, `CadenaDeBitacora.php` (salvo la constante `CAMPOS` en la Tarea 1), `EscritorDeBitacora.php`, `0001_create_pos_bitacora_anclas_table.php` y el repo `hefesto-pos`. Prohibido crear rutas, controladores,
  middleware o pantallas.
- PHPStan nivel 8 sin baseline nuevo ni `@phpstan-ignore` (prohibido siempre). Todo `array` en propiedad, parámetro o
  retorno lleva su forma en PHPDoc. **PHPStan completo solo lo valida el CI del PR; correrlo en local está
  prohibido.** También está prohibido correr en local `pest --testsuite=Generador`, `pest` sin ruta, E2E o builds. Pint
  en verde.
- Commits en español, uno por tarea, `git -c core.fsmonitor=false commit --only -- <rutas>` (nunca `-c core.hooksPath=/dev/null`, `--no-verify` ni `SKIP_PREPUSH_TESTS`; el pre-commit corre siempre), **sin atribución a IA** (ni `Co-Authored-By`).
- **Carga, siempre explícita:** todo lo pesado va como `~/bin/carga-segura pos-1 -- <comando>` (ya está en cada
  comando). Nunca `carga-segura` sin argumentos, con `--help` o `-i`, ni con `VAR=valor` sueltos como argumentos:
  imprime el entorno con tokens. **No definir ni subir `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` ni ninguna variable
  `CARGA_*`.** Nunca `pkill -f`.
- Si falta `vendor/`: `~/bin/carga-segura pos-1 -- composer install --no-interaction --no-progress` antes de la
  Tarea 1 (no cuenta como tarea). No copiar `vendor/` de otro worktree.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- **Motor de pruebas fijo:** SQLite en memoria (`DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`), exactamente como en
  los comandos. Si algo parece exigir MariaDB, Postgres o Redis, se detiene y se escribe
  `.superpowers/minimax/pos-1/bloqueo.md` con el error literal.
- **Enmienda de seguridad del entorno (coordinador, 1-dic):**
  - prohibido usar `docker`, `podman` o cualquier inspección de contenedores;
  - prohibido inspeccionar procesos ajenos (`ps e`, `/proc/<pid>/environ|cmdline`);
  - prohibido leer `.env`, `auth.json`, `*.key` o `~/.config/*` con claves, y volcar `env`/`printenv`;
  - prohibido editar `verificacion.txt` a mano: solo lo escribe `bash $S/verificar.sh`, y es de solo anexar.
- No editar nada bajo `~/.claude`, `~/.config-claude` ni el estado del arquitecto.
- Si una verificación se corta, se repite y la interrupción se deja como está. Prohibido anteponer texto a una marca.
- Todo comando Pest lleva `--fail-on-incomplete --fail-on-skipped` (rojo, verde y final). Un verde con
  "(0 assertions)" no es verde. Un salto solo es válido si está en `## Saltos esperados`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Saltos esperados

Ninguno. Los tests que dependen del motor (alteración de `pos_operaciones` con el trigger de Postgres) no se saltan:
ramifican con `DB::getDriverName()` y aseveran en ambas ramas. Si un test se salta, es un rojo: se escribe
`bloqueo.md` con la salida y se PARA.

## Tarea 1 — Lo heredado de `pos-reglas`: `terminal_id` dentro del hash y sin autoautorización

Tarea pura (sin base de datos), antes de cualquier tabla y del ejecutor.

**Archivos:**
- `presets/modulos/pos/src/Seguridad/CadenaDeBitacora.php`: **solo** la constante `CAMPOS` (`:17`) cambia; se le suma
  `'terminal_id'` al final, después de `'ocurrio_en'`. `terminal_id` es string nullable: lo normaliza la regla general
  de `normalizar()` (escalar → string). Nada más del archivo cambia (ni docblock, ni `hash()`, ni `primeraRota()`).
- `presets/modulos/pos/config/pos.php`: se quita la clave `'autoautorizacion'` (`:6`).
- `presets/modulos/pos/README.md:24`: la línea D7 pasa a «**D7:** sin autoautorización: quien autoriza nunca es quien
  solicita (regla de César, 1-dic).».
- Ajustes literales de tests existentes (únicos cambios permitidos en ellos):
  - `tests/Generador/Modulos/Pos/CadenaDeBitacoraTest.php`:
    - en `filaDeBitacora()`, después de `'ocurrio_en' => '2026-12-01T15:00:00Z',` se agrega `'terminal_id' => null,`;
    - en «el hash sale de la forma canonica documentada», el JSON termina en
      `"ocurrio_en":"2026-12-01T15:00:00Z","terminal_id":null}` (en vez de `"ocurrio_en":"2026-12-01T15:00:00Z"}`);
    - al dataset de «cambiar cualquier campo cambia el hash» se le agrega `['terminal_id', 'TERM-1'],` después de
      `['ocurrio_en', '2026-12-01T15:00:01Z'],`.
  - `tests/Generador/Modulos/Pos/CadenaDeBitacoraFilasIlegiblesTest.php` (las dos filas `$fila`) y
    `tests/Generador/Modulos/Pos/HashAnteriorConSaltoDeLineaTest.php` (su `$fila`): `'terminal_id' => null,` después
    de `'ocurrio_en' => '2026-12-01T15:00:00Z',`.
  - Si #210 ya está en la base: `'terminal_id' => null` en `anclaFila()` (`AnclaDeBitacoraTest.php`) y en
    `concurrenciaFila()` (`AnclaDeBitacoraConcurrenciaTest.php`), con el mismo criterio (son literales a propósito).
  - `tests/Generador/Modulos/Pos/MaquinasPosTest.php:75`: `->and(config('pos.autoautorizacion'))->toBeFalse()` pasa a
    `->and(config()->has('pos.autoautorizacion'))->toBeFalse()`.
- `CHANGELOG.md`: entrada en la sección sin publicar («la bitácora sella también el terminal; sin autoautorización»).

### Test de aceptación — `tests/Generador/Modulos/Pos/TerminalEnLaCadenaTest.php`

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use Hefesto\Modulos\Pos\Seguridad\CadenaDeBitacora;
use Tests\Generador\Modulos\Pos\Arranque;

beforeEach(fn () => Arranque::preparar());

$fila = fn (array $cambios = []): array => array_merge([
    'tenant_id' => 'T1',
    'caja_id' => 'CAJA-A',
    'sesion_caja_id' => 'S1',
    'operacion' => 'registrar_venta',
    'actor_id' => 7,
    'autorizador_id' => null,
    'clave_idempotencia' => '01JABCDEFGHJKMNPQRSTVWXYZ0',
    'objeto_tipo' => 'venta',
    'objeto_id' => 'V1',
    'monto' => 5500,
    'resultado' => 'ok',
    'codigo_error' => null,
    'ip_hash' => 'v1:'.str_repeat('a', 64),
    'ocurrio_en' => '2026-12-01 15:00:00',
    'terminal_id' => 'TERM-A',
], $cambios);

$encadenar = function (array $filas): array {
    $cadena = new CadenaDeBitacora;
    $anterior = CadenaDeBitacora::GENESIS;
    foreach ($filas as $i => $f) {
        $filas[$i]['hash_anterior'] = $anterior;
        $filas[$i]['hash'] = $anterior = $cadena->hash($anterior, $f);
    }

    return $filas;
};

it('terminal_id es el ultimo campo sellado y los catorce anteriores no cambian', function () {
    expect(CadenaDeBitacora::CAMPOS)->toBe(['tenant_id', 'caja_id', 'sesion_caja_id', 'operacion', 'actor_id', 'autorizador_id', 'clave_idempotencia', 'objeto_tipo', 'objeto_id', 'monto', 'resultado', 'codigo_error', 'ip_hash', 'ocurrio_en', 'terminal_id']);
});

it('alterar el terminal de una fila rompe la cadena en esa fila', function () use ($fila, $encadenar) {
    $cadena = new CadenaDeBitacora;
    $filas = $encadenar([$fila(), $fila(['terminal_id' => null, 'operacion' => 'otorgar_autorizacion']), $fila(['monto' => 1200])]);

    expect($cadena->primeraRota($filas))->toBeNull();

    $otroTerminal = $filas;
    $otroTerminal[1]['terminal_id'] = 'TERM-B';
    $sinTerminal = $filas;
    $sinTerminal[2]['terminal_id'] = null;
    $borrado = $filas;
    unset($borrado[0]['terminal_id']);

    expect($cadena->primeraRota($otroTerminal))->toBe(1)
        ->and($cadena->primeraRota($sinTerminal))->toBe(2)
        ->and($cadena->primeraRota($borrado))->toBe(0);
});

it('el hash exige terminal_id presente y escalar, y null y texto dan hashes distintos', function () use ($fila) {
    $cadena = new CadenaDeBitacora;
    $sin = $fila();
    unset($sin['terminal_id']);

    expect(fn () => $cadena->hash(CadenaDeBitacora::GENESIS, $sin))->toThrow(InvalidArgumentException::class, 'Falta el campo terminal_id');
    expect(fn () => $cadena->hash(CadenaDeBitacora::GENESIS, $fila(['terminal_id' => ['TERM-A']])))->toThrow(InvalidArgumentException::class);
    expect($cadena->hash(CadenaDeBitacora::GENESIS, $fila(['terminal_id' => null])))
        ->not->toBe($cadena->hash(CadenaDeBitacora::GENESIS, $fila(['terminal_id' => ''])))
        ->not->toBe($cadena->hash(CadenaDeBitacora::GENESIS, $fila()));
});

it('pos no trae autoautorizacion en su configuracion', function () {
    expect(config()->has('pos.autoautorizacion'))->toBeFalse();
});
```

### Pasos

1. Rojo: `bash $S/verificar.sh pos-1 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-1 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/TerminalEnLaCadenaTest.php'`
2. Implementar (la constante, la config, el README y los ajustes literales de arriba).
3. Verde: `bash $S/verificar.sh pos-1 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-1 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/TerminalEnLaCadenaTest.php tests/Generador/Modulos/Pos/CadenaDeBitacoraTest.php tests/Generador/Modulos/Pos/CadenaDeBitacoraFilasIlegiblesTest.php tests/Generador/Modulos/Pos/HashAnteriorConSaltoDeLineaTest.php tests/Generador/Modulos/Pos/MaquinasPosTest.php'`
4. Si #210 está en la base: `bash $S/verificar.sh pos-1 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-1 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/AnclaDeBitacoraTest.php tests/Generador/Modulos/Pos/AnclaDeBitacoraConcurrenciaTest.php'`
5. Commit: `feat(pos): la bitácora sella el terminal de cada operación y se quita la autoautorización`.

**Criterios:** verdes; `git diff` de `CadenaDeBitacora.php` toca solo la línea de `CAMPOS`.

## Tarea 2 — Contrato A.1 en rojo, ocho tablas, modelos con guardia, `Arranque` con base y `EscenarioPos` base

**Archivos:**
- `tests/Generador/Modulos/Pos/OperacionesDeCajaContratoTest.php`: el test de contrato **literal** de abajo. En esta
  tarea solo se registra su rojo; pasa a verde en la Tarea 5.
- `tests/Generador/Modulos/Pos/Arranque.php` (se amplía; `preparar()` conserva su uso por los tests puros):
  - `registrarAutoload(?string $raiz = null): void`, una sola vez, con `$raiz ?? base_path()`. Con
    `require $raiz.'/vendor/autoload.php'` hace `addPsr4` de:
    - `Hefesto\Modulos\Pos\` → `presets/modulos/pos/src/`;
    - `Hefesto\Modulos\Comun\` → `presets/modulos/comun/src/`;
    - `Hefesto\Modulos\Caja\` → `presets/modulos/caja/src/`;
    - `Hefesto\{Chile,Core,Crypto,StateMachine}\` → `packages/hefesto-php/src/{…}/`.
  - `preparar(): void`: `registrarAutoload()` y registra `ComunServiceProvider`, `CajaServiceProvider` y
    `PosServiceProvider`, en ese orden. Sin base.
  - `prepararConBase(): void`:
    - `preparar()`;
    - `config(['comun.indice.actual' => 1, 'comun.indice.claves' => [1 => base64_encode(str_repeat('p', 32))], 'hashing.argon' => ['memory' => 1024, 'threads' => 1, 'time' => 1]])`;
    - `\Tests\Generador\Modulos\Comun\Arranque::registrarFuncionesSqlite()` (de `nucleo-comun-r5`; no hace nada fuera
      de SQLite), siempre, antes de migrar y también cuando la tabla ya existe: cada test abre una conexión nueva y la
      columna generada de `personas` necesita la función en cada inserción;
    - si no existe la tabla `pos_cajeros_habilitados`, `migrate:fresh --force` con `--path` =
      - `database/migrations` **completo** en todos los motores (como comun r5 y caja);
      - y además `presets/modulos/comun/database/migrations`, `presets/modulos/caja/database/migrations` y
        `presets/modulos/pos/database/migrations` (esta incluye `0001_create_pos_bitacora_anclas_table.php` de #210).
      Si falla, `\RuntimeException('migrate:fresh con el módulo pos falló: '.Artisan::output())`;
    - el gestor `DatabaseTransactionsManager`, `beginTransaction()` y la reversión en `beforeApplicationDestroyed`,
      copiados de `Tests\Generador\Modulos\Comun\Arranque::preparar()` (`:66-78`);
    - `\Tests\Generador\Modulos\Comun\Arranque::conTenant('T1')`.
- Migraciones en `presets/modulos/pos/database/migrations/`, de `0002` a `0009` (`0001` es la del ancla, de #210, y no
  se toca). En todas, `tenant_id` es `string('tenant_id', 64)`, como en `comun`:
  - `0002_create_pos_cajas_table.php`:
    - columnas `string codigo 20`, `string nombre 120`, `string bodega_id 26 nullable` (sin FK, D15-10),
      `boolean activa default true`, `integer umbral_descuento_bps default 1000`, `bigInteger umbral_diferencia default 1000`,
      `bigInteger umbral_devolucion default 20000`, `bigInteger umbral_retiro default 0`;
    - `unique(tenant_id, codigo)`.
  - `0003_create_pos_asignaciones_table.php`:
    - columnas `ulid caja_id` (índice), `unsignedBigInteger user_id`, `string rol 16`, `timestamp vigente_desde`,
      `timestamp vigente_hasta nullable`, `unsignedBigInteger otorgada_por`;
    - `unique(tenant_id, caja_id, user_id)`.
  - `0004_create_pos_pines_table.php`:
    - columnas `unsignedBigInteger user_id`, `string pin_hash 255`, `unsignedTinyInteger intentos default 0`,
      `timestamp bloqueado_hasta nullable`, `timestamp rotado_en`;
    - `unique(tenant_id, user_id)`.
  - `0005_create_pos_autorizaciones_table.php`:
    - columnas `ulid caja_id`, `string operacion 64`, `unsignedBigInteger solicitante_id`,
      `unsignedBigInteger autorizador_id`, `string objeto_tipo 64 nullable`, `string objeto_id 64 nullable`,
      `bigInteger monto nullable`, `text motivo nullable`, `timestamp expira_en`, `timestamp usada_en nullable`;
    - índice `(tenant_id, caja_id)`.
  - `0006_create_pos_operaciones_table.php`:
    - columnas `ulid caja_id`, `ulid sesion_caja_id nullable`, `string operacion 64`,
      `unsignedBigInteger actor_id` (NOT NULL), `unsignedBigInteger autorizador_id nullable`,
      `string clave_idempotencia 191 nullable`, `string objeto_tipo 64 nullable`, `string objeto_id 64 nullable`,
      `bigInteger monto nullable`, `string resultado 16`, `string codigo_error 64 nullable`, `string ip_hash 80`,
      `char hash_anterior 64`, `char hash 64`, `timestamp ocurrio_en`, `string terminal_id 26 nullable`,
      `unsignedBigInteger secuencia`;
    - `unique(tenant_id, secuencia)`, índices `(tenant_id, caja_id)` y `(tenant_id, sesion_caja_id)`;
    - si `DB::getDriverName() === 'pgsql'`: la función `pos_operaciones_inmutable()` (plpgsql,
      `RAISE EXCEPTION 'pos_operaciones solo admite INSERT'`) y el trigger homónimo `BEFORE UPDATE OR DELETE ... FOR EACH ROW`.
      `down()` los borra antes de la tabla.
  - `0007_create_pos_terminales_table.php`: `ulid caja_id`, `string nombre 120`, `char token_hash 64` (unique),
    `unsignedBigInteger registrado_por`, `timestamp revocado_en nullable`.
  - `0008_create_pos_terminal_sesiones_table.php`:
    - columnas `ulid terminal_id`, `ulid sesion_caja_id`, `unsignedBigInteger user_id`, `timestamp login_mfa_en`,
      `timestamp reautenticado_en`, `timestamp vence_en`, `boolean activo default false`,
      `string activo_clave 26 nullable`, `timestamp ultima_actividad_en nullable`,
      `unsignedTinyInteger intentos_pin default 0`, `timestamp pin_bloqueado_hasta nullable`;
    - `unique(tenant_id, terminal_id, user_id)` y `unique(tenant_id, activo_clave)`. `activo_clave` vale `terminal_id`
      mientras la fila está `activo` y `null` si no: una sola activa por terminal, portable, como `abierta_clave` de caja.
  - `0009_create_pos_cajeros_habilitados_table.php`:
    - columnas `ulid sesion_caja_id`, `unsignedBigInteger user_id`, `unsignedBigInteger habilitado_por`,
      `timestamp habilitado_en`, `timestamp revocado_en nullable`;
    - `unique(tenant_id, sesion_caja_id, user_id)`.
- Modelos en `presets/modulos/pos/src/Models/`, con lo de Global y casts explícitos:
  - ids de usuario `integer`, montos `integer`, fechas `immutable_datetime`, `rol` → `RolCaja`, `activa`/`activo`
    `boolean`;
  - `Caja` (`pos_cajas`), `Asignacion` (`pos_asignaciones`), `Pin` (`pos_pines`, `$hidden = ['pin_hash']`),
    `Autorizacion` (`pos_autorizaciones`, `motivo` → `\Hefesto\Shared\Privacidad\CifradoCast`), `Operacion`
    (`pos_operaciones`), `Terminal` (`pos_terminales`, `$hidden = ['token_hash']`), `TerminalSesion`
    (`pos_terminal_sesiones`) y `CajeroHabilitado` (`pos_cajeros_habilitados`).
- `src/Ejecucion/ContextoDeEjecucion.php`: `final class` con un contador estático de profundidad.
  - `/** @template T @param \Closure(): T $f @return T */ public static function ejecutar(\Closure $f): mixed`
    incrementa, ejecuta y decrementa en `finally`.
  - `public static function activo(): bool`.
- `src/Ejecucion/SoloDesdeElEjecutor.php` (trait): `bootSoloDesdeElEjecutor()` registra `saving` y `deleting`, que
  lanzan `OperacionSinEjecutor` si `! ContextoDeEjecucion::activo()`.
  - Lo usan `Autorizacion`, `Operacion` y `CajeroHabilitado`.
  - `Caja`, `Asignacion`, `Pin`, `Terminal` y `TerminalSesion` son de configuración o de dispositivo (spec
    `:609-612`).
- `Operacion::booted()`: `updating` y `deleting` lanzan `\LogicException('La bitácora no se modifica')`.
- `src/Excepciones/OperacionSinEjecutor.php`: `final class … extends \LogicException`, mensaje por omisión
  «Las operaciones de caja solo se escriben desde el ejecutor».
- `src/Excepciones/ReglaDePosIncumplida.php`: **se quita `final`** (D15-8). Nada más cambia.
- `tests/Generador/Modulos/Pos/Soporte/EscenarioPos.php` (`final class`, namespace
  `Tests\Generador\Modulos\Pos\Soporte`). Es la base de A.0; las Tareas 3 a 7 la amplían.
  - Propiedades públicas: `string $tenant`, `Caja $cajaA`, `Caja $cajaB`, `User $cajeroA`, `User $supervisorA`,
    `User $supervisor2A`, `User $adminA` (`App\Models\User`, `Hefesto\Modulos\Pos\Models\Caja`).
  - `static crear(string $tenant = 'T1'): self`:
    - `Comun\Arranque::conTenant($tenant)`;
    - crea las cajas `A` («Caja A») y `B` («Caja B»), con `bodega_id` null;
    - crea, en este orden, `adminA`, `cajeroA`, `supervisorA` y `supervisor2A` con `User::factory()->create()`;
    - crea sus `Asignacion` vigentes en A (`vigente_desde = now()->subDay()`, `otorgada_por = adminA`): administrador,
      cajero, supervisor y supervisor.
  - `tenant(): string`, `cajaA(): Caja`, `cajaB(): Caja`, `titularA(): User` (= `cajeroA`), `supervisorA(): User`.
  - `usuarioCon(RolCaja $rol, string $cajaId, bool $vencida = false, bool $sinHabilidad = false): User`:
    - usuario nuevo con asignación en esa caja;
    - con `$vencida`, desde −2 días y hasta −1 día;
    - `$sinHabilidad` se guarda en `private array $sinHabilidad` (`array<int, true>`) y lo usa la Tarea 3.
  - `usuarioSinAsignacion(): User`; `otraCajaQue(string $cajaId): string` (A ↔ B).
  - `filasDeNegocio(): array` (`array<string, int>`): conteo con `DB::table()` de `pos_cajas`, `pos_asignaciones`,
    `pos_pines`, `pos_autorizaciones`, `pos_terminales`, `pos_terminal_sesiones`, `pos_cajeros_habilitados`,
    `caj_sesiones`, `caj_cobros` y `caj_movimientos` (no `pos_operaciones` ni `pos_bitacora_anclas`).
  - `como(User $u, \Closure $f): mixed`:
    - guarda el usuario web previo;
    - `conTenant($this->tenant)` y `Auth::guard('web')->setUser($u)`;
    - devuelve `$f()`;
    - en `finally` restaura el previo (`setUser`) o, si no había, `forgetUser()`.
- `presets/modulos/pos/README.md`: sección «POS-1» (tablas, ejecutor, bitácora encadenada vía #210, PIN, mostrador
  compartido) e instalación manual (migraciones, PSR-4, provider; requiere `comun`, `caja` y el ancla #210).
- `CHANGELOG.md`: entrada en la sección sin publicar.

### Test de contrato — `tests/Generador/Modulos/Pos/OperacionesDeCajaContratoTest.php`

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use Hefesto\Modulos\Caja\Caja;
use Hefesto\Modulos\Caja\Contratos\CuentaCorriente;
use Hefesto\Modulos\Documentos\Documentos;
use Hefesto\Modulos\Inventario\Inventario;
use Hefesto\Modulos\Pos\Atributos\Transicion;
use Hefesto\Modulos\Pos\Contratos\OperacionDeCaja;
use Hefesto\Modulos\Pos\Ejecucion\EjecutorDeOperaciones;
use Hefesto\Modulos\Pos\Ejecucion\RegistroDeOperaciones;
use Hefesto\Modulos\Pos\Enums\RolCaja;
use Hefesto\Modulos\Pos\Excepciones\AutorizacionInvalida;
use Hefesto\Modulos\Pos\Excepciones\AutorizacionRequerida;
use Hefesto\Modulos\Pos\Excepciones\OperacionSinEjecutor;
use Hefesto\Modulos\Pos\Models\Autorizacion;
use Hefesto\Modulos\Pos\Models\Operacion;
use Hefesto\Modulos\Pos\PosServiceProvider;
use Hefesto\Modulos\Pos\Seguridad\VerificadorDeBitacora;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Auth\AuthenticationException;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Route;
use Spatie\Activitylog\Models\Activity;
use Symfony\Component\Finder\Finder;
use Tests\Generador\Modulos\Pos\Arranque;
use Tests\Generador\Modulos\Pos\Soporte\EscenarioPos;

beforeEach(fn () => Arranque::prepararConBase());

/** Carriles que pueden ser dueños de una pendiente (§12). */
const CARRILES_POS = ['POS-2', 'POS-3', 'POS-4', 'POS-5', 'POS-6', 'POS-7', 'POS-8', 'POS-9', 'POS-10', 'POS-11'];

/** Piso: estas operaciones existen o están pendientes con su carril. Strings, porque una pendiente aún no existe. */
const PISO_DE_OPERACIONES = [
    'Hefesto\Modulos\Pos\Operaciones\AbrirSesion',
    'Hefesto\Modulos\Pos\Operaciones\RegistrarVenta',
    'Hefesto\Modulos\Pos\Operaciones\AnularVenta',
    'Hefesto\Modulos\Pos\Operaciones\RegistrarMovimientoManual',
    'Hefesto\Modulos\Pos\Operaciones\SolicitarCierre',
    'Hefesto\Modulos\Pos\Operaciones\CerrarSesion',
    'Hefesto\Modulos\Pos\Operaciones\CerrarConDiferencia',
];

/** Pendientes con su carril. Cada carril borra sus entradas en el mismo commit en que las implementa. */
const PENDIENTES_OPERACIONES = [
    'Hefesto\Modulos\Pos\Operaciones\RegistrarVenta' => 'POS-2',
    'Hefesto\Modulos\Pos\Operaciones\RegistrarMovimientoManual' => 'POS-3',
    'Hefesto\Modulos\Pos\Operaciones\SolicitarCierre' => 'POS-3',
    'Hefesto\Modulos\Pos\Operaciones\CerrarSesion' => 'POS-3',
    'Hefesto\Modulos\Pos\Operaciones\CerrarConDiferencia' => 'POS-3',
    'Hefesto\Modulos\Pos\Operaciones\AnularVenta' => 'POS-4',
];

/** Las 12 transiciones de §5. Si una máquina cambia, esta lista cambia en el mismo commit. */
const TRANSICIONES_DE_LAS_MAQUINAS = [
    'sesion-caja-pos.solicitar_cierre', 'sesion-caja-pos.cerrar', 'sesion-caja-pos.cerrar_con_diferencia', 'sesion-caja-pos.recontar',
    'venta-pos.emitir', 'venta-pos.anular', 'venta-pos.devolver_parcial', 'venta-pos.devolver_total',
    'devolucion-pos.emitir', 'devolucion-pos.solicitar_autorizacion', 'devolucion-pos.autorizar', 'devolucion-pos.rechazar',
];

const PENDIENTES_TRANSICIONES = [
    'sesion-caja-pos.solicitar_cierre' => 'POS-3',
    'sesion-caja-pos.cerrar' => 'POS-3',
    'sesion-caja-pos.cerrar_con_diferencia' => 'POS-3',
    'sesion-caja-pos.recontar' => 'POS-3',
    'venta-pos.emitir' => 'POS-2',
    'venta-pos.anular' => 'POS-4',
    'venta-pos.devolver_parcial' => 'POS-4',
    'venta-pos.devolver_total' => 'POS-4',
    'devolucion-pos.emitir' => 'POS-4',
    'devolucion-pos.solicitar_autorizacion' => 'POS-4',
    'devolucion-pos.autorizar' => 'POS-4',
    'devolucion-pos.rechazar' => 'POS-4',
];

/** Versiones HTTP pendientes (A.2b, A.3, A.5): la ruta con ese nombre no debe existir mientras esté aquí. */
const PENDIENTES_RUTAS = [
    'pos.ventas.store' => 'POS-2',
    'pos.ventas.comprobante' => 'POS-2',
    'pos.ventas.pdf' => 'POS-2',
    'pos.clientes.buscar' => 'POS-2',
    'pos.devoluciones.store' => 'POS-4',
    'pos.asignaciones.update' => 'POS-8',
    'pos.terminal' => 'POS-9',
    'pos.terminal.activar' => 'POS-9',
];

/** Pendientes sin detector automático: el test solo valida su carril; el carril dueño las quita al implementarlas. */
const PENDIENTES_SIN_DETECTOR = [
    'A.3 el usuario tecnico importado no opera ni inicia sesion (define el usuario tecnico)' => 'POS-7',
    'A.3 el pin no inicia sesion (route login)' => 'POS-9',
    'D14 tope de 8 h de la sesion web y reautenticacion con guard y rutas' => 'POS-9',
    'A.5 solo el titular cierra: un cajero habilitado activo recibe 403' => 'POS-3',
];

function directorioDelModuloPos(): string
{
    return dirname((string) (new ReflectionClass(PosServiceProvider::class))->getFileName());
}

/** @return list<class-string<OperacionDeCaja>> */
function operacionesDeCajaDescubiertas(): array
{
    Arranque::registrarAutoload(dirname(__DIR__, 4)); // el dataset se evalúa antes de que exista la aplicación
    $encontradas = [];
    foreach ((new Finder())->files()->in(directorioDelModuloPos())->name('*.php') as $archivo) {
        $clase = 'Hefesto\\Modulos\\Pos\\'.str_replace(['/', '.php'], ['\\', ''], $archivo->getRelativePathname());
        if (! class_exists($clase)) {
            continue;
        }
        $reflexion = new ReflectionClass($clase);
        if ($reflexion->isInstantiable() && $reflexion->implementsInterface(OperacionDeCaja::class)) {
            $encontradas[] = $clase;
        }
    }
    sort($encontradas);

    return $encontradas;
}

/** @return list<string> 'maquina.transicion' declaradas con #[Transicion] en las operaciones descubiertas */
function transicionesMapeadas(): array
{
    $mapeadas = [];
    foreach (operacionesDeCajaDescubiertas() as $clase) {
        foreach ((new ReflectionClass($clase))->getAttributes(Transicion::class) as $atributo) {
            $t = $atributo->newInstance();
            $mapeadas[] = $t->maquina.'.'.$t->transicion;
        }
    }
    sort($mapeadas);

    return $mapeadas;
}

dataset('operaciones_de_caja', function () {
    $ops = operacionesDeCajaDescubiertas();

    return array_combine($ops, array_map(fn (string $c) => [$c], $ops));
});

function ejecutorPos(): EjecutorDeOperaciones
{
    return app(EjecutorDeOperaciones::class);
}

function ultimaOperacionPos(): Operacion
{
    return EscenarioPos::ultimaOperacion();
}

it('cada operacion del piso esta implementada o pendiente con su carril, nunca ambas ni ninguna', function () {
    $descubiertas = operacionesDeCajaDescubiertas();

    foreach (PISO_DE_OPERACIONES as $clase) {
        $hecha = in_array($clase, $descubiertas, true);
        $pendiente = array_key_exists($clase, PENDIENTES_OPERACIONES);
        expect($hecha && $pendiente)->toBeFalse("{$clase} ya está implementada: quítela de PENDIENTES_OPERACIONES")
            ->and($hecha || $pendiente)->toBeTrue("{$clase} no está implementada ni pendiente: queda sin dueño");
    }
    expect(array_diff(array_keys(PENDIENTES_OPERACIONES), PISO_DE_OPERACIONES))->toBe([]);
});

it('toda pendiente nombra un carril de §12 y ninguna ruta pendiente existe ya', function () {
    foreach ([PENDIENTES_OPERACIONES, PENDIENTES_TRANSICIONES, PENDIENTES_RUTAS, PENDIENTES_SIN_DETECTOR] as $lista) {
        foreach ($lista as $que => $carril) {
            expect(CARRILES_POS)->toContain($carril, "{$que}: carril {$carril} inexistente");
        }
    }
    foreach (PENDIENTES_RUTAS as $ruta => $carril) {
        expect(Route::has($ruta))->toBeFalse("la ruta {$ruta} ya existe: quítela de PENDIENTES_RUTAS ({$carril})");
    }
});

it('toda operacion descubierta esta en el registro y viceversa', function () {
    $registradas = RegistroDeOperaciones::todas();
    sort($registradas);

    expect($registradas)->toBe(operacionesDeCajaDescubiertas());
});

it('cada una de las 12 transiciones tiene exactamente una operacion o una pendiente con su carril', function () {
    $enArchivos = [];
    foreach (glob(dirname(directorioDelModuloPos()).'/resources/statemachine/*.machine.json') ?: [] as $archivo) {
        $maquina = json_decode((string) file_get_contents($archivo), true, flags: JSON_THROW_ON_ERROR);
        foreach ($maquina['transitions'] as $t) {
            $enArchivos[] = basename($archivo, '.machine.json').'.'.$t['name'];
        }
    }
    $mapeadas = transicionesMapeadas();
    $esperadas = TRANSICIONES_DE_LAS_MAQUINAS;
    sort($esperadas);

    expect($esperadas)->toHaveCount(12)
        ->and(array_values(array_diff($enArchivos, $esperadas)))->toBe([])
        ->and(array_values(array_diff($mapeadas, $enArchivos)))->toBe([])
        ->and($mapeadas)->toBe(array_values(array_unique($mapeadas)))
        ->and(array_values(array_intersect($mapeadas, array_keys(PENDIENTES_TRANSICIONES))))
        ->toBe([], 'transición ya mapeada: quítela de PENDIENTES_TRANSICIONES');

    $conDueno = [...$mapeadas, ...array_keys(PENDIENTES_TRANSICIONES)];
    sort($conDueno);
    expect($conDueno)->toBe($esperadas);
});

it('sin usuario autenticado no ejecuta ni escribe nada', function (string $clase) {
    $e = EscenarioPos::crear();
    $op = $clase::ejemploValido($e);
    Auth::guard('web')->logout();
    $antes = $e->filasDeNegocio();
    $bitacora = Operacion::query()->count();

    expect(fn () => ejecutorPos()->ejecutar($op))->toThrow(AuthenticationException::class);
    expect($e->filasDeNegocio())->toBe($antes)
        ->and(Operacion::query()->count())->toBe($bitacora);
})->with('operaciones_de_caja');

it('rechaza sin asignacion, en otra caja, con asignacion vencida o sin la habilidad', function (string $clase, string $caso) {
    $e = EscenarioPos::crear();
    $op = $clase::ejemploValido($e);
    $usuario = match ($caso) {
        'sin_asignacion' => $e->usuarioSinAsignacion(),
        'otra_caja' => $e->usuarioCon($op->rolMinimo(), $e->otraCajaQue($op->cajaId())),
        'vencida' => $e->usuarioCon($op->rolMinimo(), $op->cajaId(), vencida: true),
        'sin_habilidad' => $e->usuarioCon($op->rolMinimo(), $op->cajaId(), sinHabilidad: true),
    };
    $antes = $e->filasDeNegocio();

    expect(fn () => $e->como($usuario, fn () => ejecutorPos()->ejecutar($op)))
        ->toThrow(AuthorizationException::class);

    $fila = ultimaOperacionPos();
    expect($e->filasDeNegocio())->toBe($antes)
        ->and($fila->resultado)->toBe('rechazada')
        ->and($fila->actor_id)->toBe($usuario->getKey())
        ->and($fila->caja_id)->toBe($op->cajaId());
})->with('operaciones_de_caja')->with(['sin_asignacion', 'otra_caja', 'vencida', 'sin_habilidad']);

it('rechaza un rol por debajo del minimo', function (string $clase) {
    $e = EscenarioPos::crear();
    $op = $clase::ejemploValido($e);
    $inferior = $op->rolMinimo()->inferior();

    if ($inferior === null) {
        expect($op->rolMinimo())->toBe(RolCaja::Cajero);

        return;
    }
    $usuario = $e->usuarioCon($inferior, $op->cajaId());
    $antes = $e->filasDeNegocio();

    expect(fn () => $e->como($usuario, fn () => ejecutorPos()->ejecutar($op)))
        ->toThrow(AuthorizationException::class);
    expect($e->filasDeNegocio())->toBe($antes);
})->with('operaciones_de_caja');

it('requiereCajeroHabilitado: solo el titular o un cajero habilitado ejecuta; soloTitular: solo el titular', function (string $clase) {
    $e = EscenarioPos::crear();
    $op = $clase::ejemploValido($e);

    if (! $op->requiereCajeroHabilitado() && ! $op->soloTitular()) {
        expect($op->requiereCajeroHabilitado())->toBeFalse();

        return;
    }
    $otro = $e->usuarioCon($op->rolMinimo(), $op->cajaId());
    if ($op->soloTitular()) {
        $e->habilitarEnTerminal($otro); // habilitado, pero no titular
    }
    $antes = $e->filasDeNegocio();

    expect(fn () => $e->como($otro, fn () => ejecutorPos()->ejecutar($op)))
        ->toThrow(AuthorizationException::class);
    expect($e->filasDeNegocio())->toBe($antes);
})->with('operaciones_de_caja');

it('exige una autorizacion vigente y propia de la operacion cuando corresponde', function (string $clase) {
    $e = EscenarioPos::crear();
    $op = $clase::ejemploValido($e);
    $actor = $e->actorValido($op);

    if (! $op->requiereAutorizacion()) {
        expect($op->requiereAutorizacion())->toBeFalse();

        return;
    }
    $antes = $e->filasDeNegocio();

    expect(fn () => $e->como($actor, fn () => ejecutorPos()->ejecutar($op->conAutorizacion(null))))
        ->toThrow(AutorizacionRequerida::class);
    $ajena = $e->autorizacionAjena($op, $e->supervisor2A);
    expect(fn () => $e->como($actor, fn () => ejecutorPos()->ejecutar($op->conAutorizacion($ajena))))
        ->toThrow(AutorizacionInvalida::class);
    expect($e->filasDeNegocio())->toBe($antes);
})->with('operaciones_de_caja');

it('con usuario valido deja actor, caja y autorizador en la bitacora y en activity_log', function (string $clase) {
    $e = EscenarioPos::crear();
    $op = $clase::ejemploValido($e);
    $actor = $e->actorValido($op);

    $resultado = $e->como($actor, fn () => ejecutorPos()->ejecutar($op));

    $fila = ultimaOperacionPos();
    expect($resultado->ok)->toBeTrue()
        ->and($fila->resultado)->toBe('ok')
        ->and($fila->operacion)->toBe($op->nombre())
        ->and($fila->actor_id)->toBe($actor->getKey())
        ->and($fila->caja_id)->toBe($op->cajaId())
        ->and($fila->tenant_id)->toBe($e->tenant)
        ->and(app(VerificadorDeBitacora::class)->verificar($e->tenant))->toBeTrue();
    if ($op->requiereAutorizacion()) {
        expect($fila->autorizador_id)->not->toBeNull()->not->toBe($actor->getKey());
    }

    $actividad = Activity::query()->orderByDesc('id')->firstOrFail();
    expect($actividad->causer_id)->toBe($actor->getKey())
        ->and($actividad->properties->get('caja_id'))->toBe($op->cajaId());
})->with('operaciones_de_caja');

it('escribir un modelo transaccional del pos fuera del ejecutor lanza OperacionSinEjecutor', function () {
    $e = EscenarioPos::crear();

    expect(fn () => Autorizacion::query()->create([
        'caja_id' => $e->cajaA->getKey(),
        'operacion' => 'retiro',
        'solicitante_id' => $e->cajeroA->getKey(),
        'autorizador_id' => $e->supervisorA->getKey(),
        'monto' => 5000,
        'motivo' => 'deposito banco',
        'expira_en' => now()->addSeconds(120),
    ]))->toThrow(OperacionSinEjecutor::class);
});

it('toda ruta pos lleva auth, sesion acotada, mfa y throttle', function () {
    $rutas = collect(Route::getRoutes()->getRoutes())
        ->filter(fn ($r) => str_starts_with((string) $r->getName(), 'pos.'));

    if (array_key_exists('pos.ventas.store', PENDIENTES_RUTAS)) {
        expect($rutas)->toBeEmpty('POS-1 no crea rutas pos.*: las primeras llegan con POS-2');

        return;
    }
    expect($rutas)->not->toBeEmpty();
    foreach ($rutas as $ruta) {
        $mw = collect($ruta->gatherMiddleware())->filter(fn ($m) => is_string($m));
        $nombre = (string) $ruta->getName();
        expect($mw->contains(fn ($m) => $m === 'auth' || str_starts_with($m, 'auth:')))->toBeTrue("{$nombre} sin auth")
            ->and($mw->contains('sesion.acotada'))->toBeTrue("{$nombre} sin sesion.acotada")
            ->and($mw->contains('mfa'))->toBeTrue("{$nombre} sin mfa")
            ->and($mw->contains(fn ($m) => str_starts_with($m, 'throttle:')))->toBeTrue("{$nombre} sin throttle");
    }
});

arch('las operaciones de caja son finales e implementan el contrato')
    ->expect('Hefesto\Modulos\Pos\Operaciones')
    ->classes()
    ->toImplement(OperacionDeCaja::class)
    ->toBeFinal();

arch('solo Operaciones e Importacion usan los servicios de escritura de las piezas')
    ->expect('Hefesto\Modulos\Pos')
    ->not->toUse([Caja::class, Inventario::class, CuentaCorriente::class, Documentos::class])
    ->ignoring(['Hefesto\Modulos\Pos\Operaciones', 'Hefesto\Modulos\Pos\Importacion']);
```

### Test de aceptación — `tests/Generador/Modulos/Pos/EsquemaPosTest.php`

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use Hefesto\Modulos\Comun\Tenancy\TenantInmutable;
use Hefesto\Modulos\Pos\Enums\RolCaja;
use Hefesto\Modulos\Pos\Excepciones\OperacionSinEjecutor;
use Hefesto\Modulos\Pos\Models\Asignacion;
use Hefesto\Modulos\Pos\Models\Autorizacion;
use Hefesto\Modulos\Pos\Models\Caja;
use Hefesto\Modulos\Pos\Models\CajeroHabilitado;
use Hefesto\Modulos\Pos\Models\Operacion;
use Illuminate\Database\UniqueConstraintViolationException;
use Illuminate\Support\Facades\Schema;
use Tests\Generador\Modulos\Comun\Arranque as Comun;
use Tests\Generador\Modulos\Pos\Arranque;
use Tests\Generador\Modulos\Pos\Soporte\EscenarioPos;

beforeEach(fn () => Arranque::prepararConBase());

it('crea las ocho tablas de POS-1 con id, tenant y marcas de tiempo, y la del ancla existe', function () {
    foreach (['pos_cajas', 'pos_asignaciones', 'pos_pines', 'pos_autorizaciones', 'pos_operaciones', 'pos_terminales', 'pos_terminal_sesiones', 'pos_cajeros_habilitados'] as $tabla) {
        expect(Schema::hasTable($tabla))->toBeTrue($tabla)
            ->and(Schema::hasColumns($tabla, ['id', 'tenant_id', 'created_at', 'updated_at']))->toBeTrue($tabla);
    }
    expect(Schema::hasTable('pos_bitacora_anclas'))->toBeTrue('falta la tabla del ancla de #210')
        ->and(Schema::hasColumns('pos_operaciones', ['caja_id', 'sesion_caja_id', 'operacion', 'actor_id', 'autorizador_id', 'clave_idempotencia', 'objeto_tipo', 'objeto_id', 'monto', 'resultado', 'codigo_error', 'ip_hash', 'hash_anterior', 'hash', 'ocurrio_en', 'terminal_id', 'secuencia']))->toBeTrue()
        ->and(Schema::hasColumns('pos_terminal_sesiones', ['terminal_id', 'sesion_caja_id', 'user_id', 'login_mfa_en', 'reautenticado_en', 'vence_en', 'activo', 'activo_clave', 'ultima_actividad_en', 'intentos_pin', 'pin_bloqueado_hasta']))->toBeTrue()
        ->and(Schema::hasColumns('pos_autorizaciones', ['caja_id', 'operacion', 'solicitante_id', 'autorizador_id', 'objeto_tipo', 'objeto_id', 'monto', 'motivo', 'expira_en', 'usada_en']))->toBeTrue()
        ->and(Schema::hasColumns('pos_cajas', ['codigo', 'nombre', 'bodega_id', 'activa', 'umbral_descuento_bps', 'umbral_diferencia', 'umbral_devolucion', 'umbral_retiro']))->toBeTrue();
});

it('ninguna tabla pos guarda json y el unico text de POS-1 es el motivo cifrado', function () {
    $permitidos = ['pos_autorizaciones.motivo'];
    $tablas = collect(Schema::getTables())->pluck('name')->filter(fn ($t) => str_starts_with($t, 'pos_'));

    expect($tablas->count())->toBeGreaterThanOrEqual(9);
    foreach ($tablas as $tabla) {
        foreach (Schema::getColumns($tabla) as $columna) {
            $tipo = strtolower($columna['type_name']);
            expect(in_array($tipo, ['json', 'jsonb'], true))->toBeFalse("{$tabla}.{$columna['name']} es JSON");
            if (in_array($tipo, ['text', 'mediumtext', 'longtext'], true)) {
                expect($permitidos)->toContain("{$tabla}.{$columna['name']}");
            }
        }
    }
});

it('el escenario crea dos cajas con sus umbrales y cuatro usuarios asignados en A', function () {
    $e = EscenarioPos::crear();
    $a = Caja::query()->findOrFail($e->cajaA->getKey());

    expect(Caja::query()->pluck('codigo')->sort()->values()->all())->toBe(['A', 'B'])
        ->and($a->tenant_id)->toBe('T1')
        ->and($a->bodega_id)->toBeNull()
        ->and($a->activa)->toBeTrue()
        ->and([$a->umbral_descuento_bps, $a->umbral_diferencia, $a->umbral_devolucion, $a->umbral_retiro])->toBe([1000, 1000, 20000, 0])
        ->and(Asignacion::query()->where('caja_id', $e->cajaA->getKey())->count())->toBe(4)
        ->and(Asignacion::query()->where('user_id', $e->cajeroA->getKey())->sole()->rol)->toBe(RolCaja::Cajero)
        ->and(Asignacion::query()->where('user_id', $e->adminA->getKey())->sole()->rol)->toBe(RolCaja::Administrador)
        ->and($e->otraCajaQue($e->cajaA->getKey()))->toBe($e->cajaB->getKey())
        ->and($e->otraCajaQue($e->cajaB->getKey()))->toBe($e->cajaA->getKey());
});

it('usuarioCon crea asignaciones vencidas y usuarioSinAsignacion no tiene ninguna', function () {
    $e = EscenarioPos::crear();
    $vencido = $e->usuarioCon(RolCaja::Supervisor, $e->cajaB->getKey(), vencida: true);
    $sin = $e->usuarioSinAsignacion();

    $asignacion = Asignacion::query()->where('user_id', $vencido->getKey())->sole();
    expect($asignacion->caja_id)->toBe($e->cajaB->getKey())
        ->and($asignacion->rol)->toBe(RolCaja::Supervisor)
        ->and($asignacion->vigente_hasta->isPast())->toBeTrue()
        ->and(Asignacion::query()->where('user_id', $sin->getKey())->exists())->toBeFalse();
});

it('las cajas de otro tenant no se ven y sin tenant no se ve nada', function () {
    EscenarioPos::crear('T1');
    $t2 = EscenarioPos::crear('T2');

    Comun::conTenant('T1');
    expect(Caja::query()->count())->toBe(2)
        ->and(Caja::query()->find($t2->cajaA->getKey()))->toBeNull()
        ->and(Asignacion::query()->where('caja_id', $t2->cajaA->getKey())->count())->toBe(0);

    Comun::conTenant(null);
    expect(Caja::query()->count())->toBe(0)
        ->and(Asignacion::query()->count())->toBe(0);
});

it('el codigo es unico por tenant, el tenant del cuerpo se ignora y el tenant de una fila no cambia', function () {
    EscenarioPos::crear();

    $c = Caja::query()->create(['tenant_id' => 'OTRO', 'codigo' => 'C', 'nombre' => 'Caja C']);
    expect($c->tenant_id)->toBe('T1');
    expect(fn () => Caja::query()->create(['codigo' => 'A', 'nombre' => 'Otra A']))
        ->toThrow(UniqueConstraintViolationException::class);

    $c->tenant_id = 'T2';
    expect(fn () => $c->save())->toThrow(TenantInmutable::class);

    Comun::conTenant('T2');
    expect(Caja::query()->create(['codigo' => 'A', 'nombre' => 'A de T2'])->tenant_id)->toBe('T2');
});

it('los modelos transaccionales no se escriben fuera del ejecutor', function () {
    $e = EscenarioPos::crear();

    expect(fn () => Autorizacion::query()->create(['caja_id' => $e->cajaA->getKey(), 'operacion' => 'retiro', 'solicitante_id' => 1, 'autorizador_id' => 2, 'expira_en' => now()]))
        ->toThrow(OperacionSinEjecutor::class);
    expect(fn () => CajeroHabilitado::query()->create(['sesion_caja_id' => str_repeat('0', 26), 'user_id' => 1, 'habilitado_por' => 2, 'habilitado_en' => now()]))
        ->toThrow(OperacionSinEjecutor::class);
    expect(fn () => Operacion::query()->create(['caja_id' => $e->cajaA->getKey(), 'operacion' => 'x', 'actor_id' => 1, 'resultado' => 'ok']))
        ->toThrow(OperacionSinEjecutor::class);
});
```

### Pasos

1. Rojo del contrato: `bash $S/verificar.sh pos-1 2 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-1 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/OperacionesDeCajaContratoTest.php'`
2. Rojo de la tarea: `bash $S/verificar.sh pos-1 2 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-1 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/EsquemaPosTest.php'`
3. Implementar.
4. Verde: `bash $S/verificar.sh pos-1 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-1 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/EsquemaPosTest.php'`
5. Verde de lo existente (`pos-reglas` usa el `Arranque` cambiado): `bash $S/verificar.sh pos-1 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-1 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/CadenaDeBitacoraTest.php tests/Generador/Modulos/Pos/CadenaDeBitacoraFilasIlegiblesTest.php tests/Generador/Modulos/Pos/CajaFiadoDiaCsvTest.php tests/Generador/Modulos/Pos/DesbordeDeImportesTest.php tests/Generador/Modulos/Pos/DevolucionReglasTest.php tests/Generador/Modulos/Pos/HashAnteriorConSaltoDeLineaTest.php tests/Generador/Modulos/Pos/MaquinasPosTest.php tests/Generador/Modulos/Pos/OrigenConFormasInvalidasTest.php tests/Generador/Modulos/Pos/OrigenDelMvpTest.php tests/Generador/Modulos/Pos/PagoDeTotalNoPositivoTest.php tests/Generador/Modulos/Pos/ReembolsoConDatosInvalidosTest.php tests/Generador/Modulos/Pos/ReferenciaDePagoTest.php tests/Generador/Modulos/Pos/TotalesYPagosTest.php'`
6. Commit: `feat(pos): ocho tablas, modelos con guardia de ejecutor y tenant inmutable, escenario base; test(pos): contrato de operaciones de caja en rojo`.

**Criterios:** el contrato queda en rojo por clases inexistentes, no por un error de sintaxis; el esquema en verde; los
13 archivos de `pos-reglas` siguen verdes. Si las migraciones de #210 o de caja no están en la base, se para con
`bloqueo.md`.

## Tarea 3 — Doble llave: habilidades, `AutorizaCaja`, `ActorDeCaja`, `RegistroDeCajas` y asignaciones vigentes

**Archivos:**
- `src/Habilidades.php`:
  - `final class Habilidades`;
  - `public const array TODAS = ['pos.vender', 'pos.mover_efectivo', 'pos.cerrar_con_diferencia', 'pos.devolver', 'pos.autorizar', 'pos.fiado.limite', 'pos.reportes.ver', 'pos.reportes.costos', 'pos.exportar', 'pos.cajas.gestionar'];`
  - `public const array SIN_CAJA = ['pos.reportes.ver', 'pos.reportes.costos', 'pos.exportar'];`
- `src/Contratos/HabilidadesDeTenant.php`: `interface HabilidadesDeTenant { public function tiene(\Illuminate\Contracts\Auth\Authenticatable $usuario, string $habilidad): bool; }`.
  El docblock dice que es el enchufe de la plantilla `TenantRole` de U2 (PC-11; D9: owner → administrador, manager →
  supervisor, seller → cajero) y que, mientras U2 no lo enlace, niega todo.
- `src/Integracion/SinHabilidades.php`: implementa `HabilidadesDeTenant` y devuelve `false`.
- `src/Cajas/Asignaciones.php`: `vigente(Authenticatable $usuario, string $cajaId): ?RolCaja` devuelve el rol de la
  asignación del tenant (con `TenantScope`) que cumpla `vigente_desde <= now()` y `vigente_hasta` null o futura.
- `src/Ejecucion/ActorEnCurso.php` (singleton): `fijar(?Authenticatable $actor): void` y `actor(): ?Authenticatable`.
  Solo lo fija el ejecutor (Tarea 4).
- `src/Integracion/AutorizacionPos.php` implementa `\Hefesto\Modulos\Caja\Contratos\AutorizaCaja`.
  `puede(string $actorId, string $habilidad, ?string $cajaId = null): bool`:
  - `$sujeto = app(ActorEnCurso::class)->actor()`. **Solo mientras corre el ejecutor** hay actor en curso; fuera de él
    (`$sujeto` null) devuelve `false` siempre (decisión del arquitecto, 3-dic);
  - si `(string) $sujeto->getAuthIdentifier() !== $actorId`, `false`: no concede por un id que no es el del actor
    validado (Diagnóstico 4);
  - sin `app(HabilidadesDeTenant::class)->tiene($sujeto, $habilidad)`, `false`;
  - con `$cajaId === null`, `in_array($habilidad, Habilidades::SIN_CAJA, true)`;
  - en otro caso, `app(Asignaciones::class)->vigente($sujeto, $cajaId) !== null`.
- `src/Integracion/ActorDelPos.php` implementa `\Hefesto\Modulos\Caja\Contratos\ActorDeCaja`:
  - `actorId(): ?string`: con `ActorEnCurso::actor()` null (fuera del ejecutor), `null`, y caja falla cerrado con
    `ActorDeCajaNoDisponible`. Si no, `(string) $actor->getAuthIdentifier()`;
  - `causante(): ?\Illuminate\Database\Eloquent\Model`: el mismo actor si es un `Model` (el `User` del cajero activo,
    clave entera), si no `null`. Siempre cumple `(string) causante()->getKey() === actorId()`.
- `src/Integracion/RegistroDeCajasPos.php` implementa `\Hefesto\Modulos\Caja\Contratos\RegistroDeCajas`:
  - `existe(string $caja): bool` = `Caja::query()->whereKey($caja)->where('activa', true)->exists()`;
  - `nombre(string $caja): string` = el `nombre`, o `\Hefesto\Modulos\Caja\Excepciones\CajaDesconocida` si no existe en
    el tenant.
- `src/PosServiceProvider.php`:
  - `register()`, además de lo de `pos-reglas`:
    - si `! trait_exists(\Hefesto\Modulos\Comun\Tenancy\PerteneceATenant::class)` o
      `! interface_exists(\Hefesto\Modulos\Caja\Contratos\ActorDeCaja::class)`, lanza
      `\LogicException('pos necesita los módulos comun y caja')`. **No** se nombra `Hefesto\Modulos\Caja\Caja`
      (arch, Diagnóstico 8);
    - `bindIf(HabilidadesDeTenant::class, SinHabilidades::class)`;
    - `bind(AutorizaCaja::class, AutorizacionPos::class)`, `bind(ActorDeCaja::class, ActorDelPos::class)` y
      `bind(RegistroDeCajas::class, RegistroDeCajasPos::class)` (`bind`, no `bindIf`: el POS reemplaza los de caja);
    - `singleton(Asignaciones::class)` y `singleton(ActorEnCurso::class)`.
  - `boot()`, para cada `Habilidades::TODAS`: `Gate::define($h, fn (?Authenticatable $u, ?string $cajaId = null) => ($id = app(ActorDeCaja::class)->actorId()) !== null && app(AutorizaCaja::class)->puede($id, $h, $cajaId))`.
    Igual que los `caja.*`: el `Gate` evalúa al `ActorDeCaja`, no al usuario que recibe.
- `config/pos.php` agrega `'autorizacion_segundos' => 120, 'pin_intentos' => 5, 'pin_bloqueo_minutos' => 15,
  'reautenticacion_minutos' => 60, 'bloqueo_inactividad_s' => 120, 'autorizables' => ['descuento', 'retiro', 'anular_venta', 'devolucion']`.
- `EscenarioPos::comoActorEnCurso(Authenticatable $u, \Closure $f): mixed` (estático, solo de pruebas): fija
  `ActorEnCurso` con `$u`, devuelve `$f()` y en `finally` lo vuelve a `null`. Reproduce el estado del ejecutor para
  probar la doble llave antes de que exista (Tarea 4).
- `tests/Generador/Modulos/Pos/Soporte/HabilidadesDePrueba.php` implementa `HabilidadesDeTenant`:
  - concede toda habilidad que empiece por `caja.` o `pos.`, salvo a los ids de `private array $negados`
    (`array<int, true>`);
  - `negar(int $id): void`.
- `EscenarioPos::crear()`: antes de crear nada enlaza un `HabilidadesDePrueba` nuevo con `app()->instance` (y lo
  guarda). `usuarioCon(..., sinHabilidad: true)` llama a `negar()`.

### Test de aceptación — `tests/Generador/Modulos/Pos/DobleLlaveTest.php`

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use App\Models\User;
use Hefesto\Modulos\Caja\Caja as ServicioCaja;
use Hefesto\Modulos\Caja\Contratos\ActorDeCaja;
use Hefesto\Modulos\Caja\Contratos\AutorizaCaja;
use Hefesto\Modulos\Caja\Contratos\RegistroDeCajas;
use Hefesto\Modulos\Caja\Excepciones\ActorDeCajaNoDisponible;
use Hefesto\Modulos\Caja\Excepciones\CajaDesconocida;
use Hefesto\Modulos\Caja\Models\SesionCaja;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Hefesto\Modulos\Pos\Cajas\Asignaciones;
use Hefesto\Modulos\Pos\Contratos\HabilidadesDeTenant;
use Hefesto\Modulos\Pos\Enums\RolCaja;
use Hefesto\Modulos\Pos\Habilidades;
use Hefesto\Modulos\Pos\Integracion\ActorDelPos;
use Hefesto\Modulos\Pos\Integracion\AutorizacionPos;
use Hefesto\Modulos\Pos\Integracion\RegistroDeCajasPos;
use Hefesto\Modulos\Pos\Integracion\SinHabilidades;
use Hefesto\Modulos\Pos\Models\Asignacion;
use Hefesto\Modulos\Pos\Models\Caja;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Gate;
use Tests\Generador\Modulos\Comun\Arranque as Comun;
use Tests\Generador\Modulos\Pos\Arranque;
use Tests\Generador\Modulos\Pos\Soporte\EscenarioPos;

beforeEach(fn () => Arranque::prepararConBase());

it('pos enlaza los contratos de caja y declara sus habilidades; sin plantilla de roles niega todo', function () {
    $u = User::factory()->create();
    $caja = Caja::query()->create(['codigo' => 'A', 'nombre' => 'Caja A']);
    Asignacion::query()->create(['caja_id' => $caja->getKey(), 'user_id' => $u->getKey(), 'rol' => RolCaja::Administrador, 'vigente_desde' => now()->subDay(), 'otorgada_por' => $u->getKey()]);

    expect(app(AutorizaCaja::class))->toBeInstanceOf(AutorizacionPos::class)
        ->and(app(ActorDeCaja::class))->toBeInstanceOf(ActorDelPos::class)
        ->and(app(RegistroDeCajas::class))->toBeInstanceOf(RegistroDeCajasPos::class)
        ->and(app(HabilidadesDeTenant::class))->toBeInstanceOf(SinHabilidades::class)
        ->and(EscenarioPos::comoActorEnCurso($u, fn () => Gate::forUser($u)->allows('pos.vender', $caja->getKey())))->toBeFalse()
        ->and(EscenarioPos::comoActorEnCurso($u, fn () => Gate::forUser($u)->allows('caja.abrir', $caja->getKey())))->toBeFalse()
        ->and(EscenarioPos::comoActorEnCurso($u, fn () => Gate::forUser($u)->allows('pos.reportes.ver')))->toBeFalse();
    foreach (Habilidades::TODAS as $h) {
        expect(Gate::has($h))->toBeTrue($h);
    }
});

it('con la plantilla la doble llave exige la habilidad y una asignacion vigente en esa caja', function () {
    $e = EscenarioPos::crear();
    $a = $e->cajaA->getKey();
    $b = $e->cajaB->getKey();
    $sin = $e->usuarioCon(RolCaja::Cajero, $a, sinHabilidad: true);
    $vencido = $e->usuarioCon(RolCaja::Cajero, $a, vencida: true);
    $puede = fn (User $u, string $h, ?string $caja = null): bool => EscenarioPos::comoActorEnCurso(
        $u,
        fn () => $caja === null ? Gate::forUser($u)->allows($h) : Gate::forUser($u)->allows($h, $caja),
    );

    expect($puede($e->cajeroA, 'pos.vender', $a))->toBeTrue()
        ->and($puede($e->cajeroA, 'caja.abrir', $a))->toBeTrue()
        ->and($puede($e->cajeroA, 'caja.abrir', $b))->toBeFalse()
        ->and($puede($e->cajeroA, 'caja.abrir'))->toBeFalse()
        ->and($puede($e->cajeroA, 'pos.reportes.ver'))->toBeTrue()
        ->and($puede($sin, 'pos.vender', $a))->toBeFalse()
        ->and($puede($sin, 'caja.abrir', $a))->toBeFalse()
        ->and($puede($vencido, 'caja.abrir', $a))->toBeFalse()
        ->and(EscenarioPos::comoActorEnCurso($e->cajeroA, fn () => app(AutorizaCaja::class)->puede((string) $sin->getKey(), 'pos.vender', $a)))->toBeFalse();
});

it('sin ejecutor un cajero con asignacion y habilidades no autoriza nada', function () {
    $e = EscenarioPos::crear();
    $a = $e->cajaA->getKey();
    Auth::guard('web')->setUser($e->cajeroA);

    foreach (Habilidades::TODAS as $h) {
        expect(Gate::forUser($e->cajeroA)->allows($h, $a))->toBeFalse($h)
            ->and(Gate::allows($h, $a))->toBeFalse($h)
            ->and(app(AutorizaCaja::class)->puede((string) $e->cajeroA->getKey(), $h, $a))->toBeFalse($h);
    }
    expect(Gate::forUser($e->cajeroA)->allows('caja.abrir', $a))->toBeFalse()
        ->and(Gate::forUser($e->cajeroA)->allows('pos.reportes.ver'))->toBeFalse()
        ->and(EscenarioPos::comoActorEnCurso($e->cajeroA, fn () => Gate::forUser($e->cajeroA)->allows('caja.abrir', $a)))->toBeTrue();
});

it('dentro del ejecutor manda el actor en curso, no el usuario que pasa el gate', function () {
    $e = EscenarioPos::crear();
    $a = $e->cajaA->getKey();
    $sinAsignacion = $e->usuarioSinAsignacion();

    expect(EscenarioPos::comoActorEnCurso($e->cajeroA, fn () => Gate::forUser($sinAsignacion)->allows('caja.abrir', $a)))->toBeTrue()
        ->and(EscenarioPos::comoActorEnCurso($sinAsignacion, fn () => Gate::forUser($e->cajeroA)->allows('caja.abrir', $a)))->toBeFalse();
});

it('la asignacion vigente da el rol; vencida, futura, de otra caja o de otro tenant no', function () {
    $e = EscenarioPos::crear();
    $asignaciones = app(Asignaciones::class);
    $futuro = User::factory()->create();
    Asignacion::query()->create(['caja_id' => $e->cajaA->getKey(), 'user_id' => $futuro->getKey(), 'rol' => RolCaja::Cajero, 'vigente_desde' => now()->addDay(), 'otorgada_por' => $e->adminA->getKey()]);

    expect($asignaciones->vigente($e->cajeroA, $e->cajaA->getKey()))->toBe(RolCaja::Cajero)
        ->and($asignaciones->vigente($e->adminA, $e->cajaA->getKey()))->toBe(RolCaja::Administrador)
        ->and($asignaciones->vigente($e->cajeroA, $e->cajaB->getKey()))->toBeNull()
        ->and($asignaciones->vigente($e->usuarioCon(RolCaja::Supervisor, $e->cajaA->getKey(), vencida: true), $e->cajaA->getKey()))->toBeNull()
        ->and($asignaciones->vigente($futuro, $e->cajaA->getKey()))->toBeNull();

    EscenarioPos::crear('T2');
    Comun::conTenant('T2');
    expect($asignaciones->vigente($e->cajeroA, $e->cajaA->getKey()))->toBeNull();
});

it('el registro de cajas conoce solo las cajas activas del tenant', function () {
    $e = EscenarioPos::crear();
    $t2 = EscenarioPos::crear('T2');
    Comun::conTenant('T1');
    $e->cajaB->forceFill(['activa' => false])->save();
    $registro = app(RegistroDeCajas::class);

    expect($registro->existe($e->cajaA->getKey()))->toBeTrue()
        ->and($registro->nombre($e->cajaA->getKey()))->toBe('Caja A')
        ->and($registro->existe($e->cajaB->getKey()))->toBeFalse()
        ->and($registro->existe($t2->cajaA->getKey()))->toBeFalse()
        ->and($registro->existe('no-existe'))->toBeFalse();
    expect(fn () => $registro->nombre($t2->cajaA->getKey()))->toThrow(CajaDesconocida::class);
});

it('fuera del ejecutor el actor de caja falla cerrado y caja no abre nada', function () {
    $e = EscenarioPos::crear();
    $cajeroB = $e->usuarioCon(RolCaja::Cajero, $e->cajaB->getKey());
    Auth::guard('web')->setUser($cajeroB);

    expect(app(ActorDeCaja::class)->actorId())->toBeNull()
        ->and(app(ActorDeCaja::class)->causante())->toBeNull();
    // El POS no corta antes: su ActorDeCaja devuelve null fuera del ejecutor y es caja quien falla cerrado.
    expect(fn () => app(ServicioCaja::class)->abrirSesion($e->cajaB->getKey(), Dinero::clp(0), 'fuera-del-ejecutor'))
        ->toThrow(ActorDeCajaNoDisponible::class);
    expect(SesionCaja::query()->where('caja', $e->cajaB->getKey())->count())->toBe(0);
});
```

### Pasos

1. Rojo: `bash $S/verificar.sh pos-1 3 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-1 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/DobleLlaveTest.php'`
2. Implementar.
3. Verde: `bash $S/verificar.sh pos-1 3 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-1 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/DobleLlaveTest.php tests/Generador/Modulos/Pos/EsquemaPosTest.php'`
4. Commit: `feat(pos): doble llave con habilidades de tenant que fallan cerradas, actor de caja solo desde el ejecutor y registro de cajas`.

**Criterios:** verdes. Se elige `ActorDeCajaNoDisponible` (no `OperacionSinEjecutor`) porque `ActorDelPos` devuelve
`null` fuera del ejecutor, como pide el contrato corregido de caja: el corte es de caja y es el mismo para cualquier
`ActorDeCaja`. Si el código de caja autoriza antes de pedir el actor y lanza otra excepción, o si abre la sesión, se
para con `bloqueo.md` citando la línea de caja (no se ajusta el test).

## Tarea 4 — `EjecutorDeOperaciones`, contratos, bitácora vía #210 y `GestionarAsignaciones`

**Antes de empezar:** `test -f presets/modulos/pos/src/Seguridad/EscritorDeBitacora.php`. Si no existe, `bloqueo.md`
y PARA (Global).

**Archivos:**
- `src/Contratos/OperacionDeCaja.php` (la de spec `:639-659`, más `autorizacionId()`):
```php
interface OperacionDeCaja
{
    /** Fábrica obligatoria: una instancia válida sobre el escenario de prueba. */
    public static function ejemploValido(EscenarioDePrueba $e): static;
    public function nombre(): string;
    /** Resuelta desde un modelo del servidor, nunca del request. */
    public function cajaId(): string;
    public function sesionCajaId(): ?string;
    public function claveIdempotencia(): string;
    /** @return array{tipo: string, id: string}|null */
    public function objeto(): ?array;
    public function monto(): ?int;
    /** Nombre con que R-AUT ata la autorización; null si nunca se autoriza. */
    public function operacionAutorizable(): ?string;
    public function autorizacionId(): ?string;
    public function habilidad(): string;
    public function rolMinimo(): RolCaja;
    public function requiereCajeroHabilitado(): bool;
    public function soloTitular(): bool;
    public function requiereAutorizacion(): bool;
    public function conAutorizacion(?string $autorizacionId): static;
    public function aplicar(ContextoDeOperacion $ctx): Resultado;
}
```
- `src/Contratos/EscenarioDePrueba.php`. El docblock dice que solo lo implementa el soporte de pruebas:
```php
interface EscenarioDePrueba
{
    public function tenant(): string;
    public function cajaA(): Caja;
    public function cajaB(): Caja;
    public function sesionA(): SesionCaja;
    public function titularA(): Authenticatable;
    public function supervisorA(): Authenticatable;
    public function terminalA(): Terminal;
    public function usuarioCon(RolCaja $rol, string $cajaId, bool $vencida = false, bool $sinHabilidad = false): Authenticatable;
    /** Usuario nuevo de A, cajero, habilitado en la sesión de A y (desde la Tarea 7) con ingreso MFA en el terminal de A. */
    public function habilitadoEnTerminal(): Authenticatable;
    public function pinDe(Authenticatable $usuario): string;
}
```
  (`Caja` = `Hefesto\Modulos\Pos\Models\Caja`, `SesionCaja` = `Hefesto\Modulos\Caja\Models\SesionCaja`,
  `Terminal` = `Hefesto\Modulos\Pos\Models\Terminal`.)
- `src/Contratos/DeclaraAutorizador.php`: `interface DeclaraAutorizador { public function autorizadorId(): int; }`. Lo
  implementa `OtorgarAutorizacion` (Tarea 6) para que su fila lleve `autorizador_id`.
- `src/Atributos/Transicion.php`: `#[\Attribute(\Attribute::TARGET_CLASS | \Attribute::IS_REPEATABLE)] final class Transicion { public function __construct(public string $maquina, public string $transicion) {} }`.
- `src/Ejecucion/Resultado.php`:
  - `final readonly class Resultado` con `public bool $ok`, `public ?string $objetoTipo = null`,
    `public ?string $objetoId = null` y `public array $datos = []` (`array<string, int|string|bool|null>`);
  - `aArray(): array{ok: bool, objeto_tipo: ?string, objeto_id: ?string, datos: array<string, int|string|bool|null>}`;
  - `static desdeArray(array $a): self`.
- `src/Ejecucion/ContextoDeOperacion.php`: `final readonly class` con `string $tenant`, `Authenticatable $actor`,
  `RolCaja $rol`, `Caja $caja`, `?SesionCaja $sesion`, `bool $esTitular`, `bool $esHabilitado`,
  `?Terminal $terminal` y `?Autorizacion $autorizacion`; `conAutorizacion(?Autorizacion $a): self`.
- `src/Ejecucion/RegistroDeOperaciones.php`: `final class` con `public const array OPERACIONES = []`
  (`list<class-string<OperacionDeCaja>>`) y `public static function todas(): array`. Las Tareas 5, 6 y 7 agregan las
  suyas.
- `src/Mostrador/TerminalActual.php` (singleton): `fijar(?Terminal $t): void` y `terminal(): ?Terminal`. En POS-1 solo
  lo fijan los tests; en POS-9, el middleware de la cookie. La lógica de terminal del ejecutor llega en la Tarea 7.
- `src/Ejecucion/ResolutorDeActor.php`: `actual(OperacionDeCaja $op): ?Authenticatable` devuelve
  `Auth::guard('web')->user()`. La Tarea 7 agrega el terminal.
- `src/Seguridad/HuellaDeIp.php` (singleton): `de(?string $ip): string` =
  `(new BlindIndex(KeyRing::fromConfig(['current' => config('comun.indice.actual'), 'keys' => config('comun.indice.claves')])))->compute('pos.ip', $ip ?? '')`.
  Construye el `BlindIndex` la primera vez que se pide; con la config inválida lanza lo de `KeyRing` (falla cerrado).
- `src/Ejecucion/Bitacora.php` (singleton). `registrar(array $f): Operacion`, con
  `$f` = `array{caja_id: string, sesion_caja_id: ?string, operacion: string, actor_id: int, autorizador_id: ?int, clave_idempotencia: ?string, objeto_tipo: ?string, objeto_id: ?string, monto: ?int, resultado: 'ok'|'rechazada', codigo_error: ?string, terminal_id: ?string}`:
  - sin `ContextoDeEjecucion::activo()`, `OperacionSinEjecutor`;
  - arma `$fila` con `tenant_id` (del resolutor), los campos de `$f` (`terminal_id` = id del `TerminalActual` en las
    filas del ejecutor y del PIN; `null` en `GestionarAsignaciones` y fuera de un terminal), `ip_hash = HuellaDeIp::de(request()->ip())` y
    `ocurrio_en = now()->utc()->format('Y-m-d H:i:s')`. Son exactamente los 15 `CAMPOS` (con `terminal_id`, Tarea 1), con los valores tal como se
    guardan, y **nunca** `hash`, `hash_anterior` ni `secuencia` (`anexar` los rechaza);
  - llama a `app(EscritorDeBitacora::class)->anexar($tenant, $fila, function (array $sellada) use (&$operacion): void { $operacion = Operacion::query()->create($sellada); })`
    y devuelve `$operacion`. `$sellada` es la fila completa (los 14 campos más `hash_anterior`, `hash` y `secuencia`).
    Siempre se llama dentro de una transacción abierta por el ejecutor (Diagnóstico 5).
- `src/Seguridad/VerificadorDeBitacora.php` (singleton). `verificar(string $tenant): bool`:
  - lee `DB::table('pos_operaciones')->where('tenant_id', $tenant)->orderBy('secuencia')->lazy()` y convierte cada fila
    con `(array)`;
  - lee el ancla con `DB::table('pos_bitacora_anclas')->where('tenant_id', $tenant)->first()`, también como arreglo, o
    null (el segundo parámetro es `mixed`: un ancla corrupta la reporta `ancla_invalida`);
  - devuelve `app(CadenaDeBitacora::class)->verificarConAncla($filas, $ancla) === null`.
- `src/Excepciones/AutorizacionRequerida.php` («Esta operación requiere autorización de un supervisor») y
  `AutorizacionInvalida.php` («La autorización no es válida para esta operación»): `final … extends ReglaDePosIncumplida`.
- `src/Ejecucion/EjecutorDeOperaciones.php`. `ejecutar(OperacionDeCaja $op): Resultado`; orden según §6
  (`spec:597-616`). El docblock dice que no se llama dentro de una transacción del llamador.
  0. Si `ContextoDeEjecucion::activo()` o `ActorEnCurso::actor() !== null`: `\LogicException('El ejecutor no se anida')`.
  1. **Tenant:** `ResolutorDeTenant::tenantActual()`; null o `''` → `TenantNoResuelto`, sin fila.
  2. **Actor:** `ResolutorDeActor::actual($op)`; null → `AuthenticationException`, sin fila.
     `ActorEnCurso::fijar($actor)`, y en el `finally` de todo el método, `fijar(null)`.
  3. **Caja del objeto:**
     - `Pos\Models\Caja::query()->findOrFail($op->cajaId())`. Otro tenant → `ModelNotFoundException`, sin fila;
     - si `sesionCajaId()` no es null, `SesionCaja::query()->findOrFail()`. Si su `caja` no es la de la operación,
       `ModelNotFoundException`;
     - si es null y la operación exige cajero habilitado o titular, la sesión con `cerrada_en` null de esa caja,
       consultada con el **modelo** `SesionCaja` (nunca el servicio `Caja`, por la regla arch);
     - `$terminal = TerminalActual::terminal()`. Desde la Tarea 7, con terminal, la caja de la operación debe ser la del
       terminal; si no, `AuthorizationException` (con fila).
  4. **Desde aquí, todo rechazo deja fila.** Asignación vigente y permiso:
     - `$rol = Asignaciones::vigente($actor, $caja)`. Si es null, o `! app(AutorizaCaja::class)->puede((string) $actor->getAuthIdentifier(), $op->habilidad(), $caja->getKey())`,
       o `! $rol->alMenos($op->rolMinimo())`, lanza
       `AuthorizationException('No tiene permiso para esta operación en esta caja')`;
     - `esTitular` = sesión no nula y `$sesion->abierta_por === (string) $actor->getAuthIdentifier()`;
     - `esHabilitado` = existe un `CajeroHabilitado` de esa sesión y ese usuario con `revocado_en` null;
     - si la operación exige habilitado o titular y no hay sesión, `ReglaDePosIncumplida('No hay una caja abierta')`;
     - `requiereCajeroHabilitado() && ! (esTitular || esHabilitado)` o `soloTitular() && ! esTitular` → `AuthorizationException`;
     - sesión no nula con `cerrada_en` no nulo → `ReglaDePosIncumplida('La sesión de caja está cerrada')`.
  5. **Autorización:** si `requiereAutorizacion()` y `autorizacionId()` es null → `AutorizacionRequerida`. La validación
     y el consumo los completa la Tarea 6; el PIN, la Tarea 6.
  6. **Idempotencia y efecto:**
     - `Idempotencia::ejecutar('pos.'.$op->nombre().':'.$op->claveIdempotencia(), $huella, fn () => DB::transaction(fn () => ContextoDeEjecucion::ejecutar(...)))`;
     - `$huella = ['operacion' => nombre, 'caja' => cajaId, 'sesion' => sesionCajaId, 'objeto' => objeto(), 'monto' => monto(), 'autorizacion' => autorizacionId(), 'actor' => (string) actor id]`,
       nunca el PIN;
     - dentro: `$r = $op->aplicar($ctx)`; `Bitacora::registrar` con `resultado = 'ok'`. El objeto de la fila es el del
       `Resultado` si no es null y, si no, el de `objeto()`. `autorizador_id` es el de la autorización consumida o
       `$op->autorizadorId()` si implementa `DeclaraAutorizador`;
     - **lo último:** `activity('pos')->causedBy($actor)->withProperties(['caja_id', 'sesion_caja_id', 'operacion', 'objeto_tipo', 'objeto_id', 'monto'])->log('pos.'.$op->nombre())`;
     - devuelve `$r->aArray()`. Una repetición con la misma clave y la misma huella devuelve
       `Resultado::desdeArray`, sin filas nuevas.
     - **No** se fija el usuario web a mano: `caja` toma el actor de `ActorDeCaja` (decisión dev-a3 2).
  - **Rechazo** (excepción lanzada en los pasos 4-6):
    - se mapea a `codigo_error`, comprobando las subclases primero: `AutorizacionRequerida` → `autorizacion_requerida`,
      `AutorizacionInvalida` → `autorizacion_invalida`, `PinIncorrecto` → `pin_incorrecto`, `PinBloqueado` →
      `pin_bloqueado` (estas dos llegan en la Tarea 6), `AuthorizationException` → `sin_permiso` y cualquier otra
      `ReglaDePosIncumplida` → `regla`;
    - tras el rollback, en una `DB::transaction` propia y dentro de `ContextoDeEjecucion::ejecutar`, escribe **una**
      fila `resultado = 'rechazada'` con actor, caja, sesión, `operacion = $op->nombre()`, clave, `objeto()`, `monto()`
      y ese código;
    - relanza la misma excepción;
    - otras excepciones (`ModelNotFoundException`, `ClaveIdempotenciaReutilizada`, errores) se relanzan sin fila.
- `src/Acciones/GestionarAsignaciones.php` (nombre exacto, decisiones 2-dic). Acción del backoffice, sin ejecutor:
  - `cambiarRol(Caja $caja, Authenticatable $usuario, RolCaja $nuevo): Asignacion` y
    `asignar(Caja $caja, Authenticatable $usuario, RolCaja $rol, ?\DateTimeInterface $desde = null, ?\DateTimeInterface $hasta = null): Asignacion`;
  - el actor es `Auth::guard('web')->user()`; null → `AuthenticationException`;
  - el actor debe tener rol `Administrador` vigente en `$caja` y `HabilidadesDeTenant::tiene($actor, 'pos.cajas.gestionar')`.
    Si no, en `DB::transaction` + `ContextoDeEjecucion::ejecutar` escribe la fila `gestionar_asignacion` `rechazada`
    (`sin_permiso`) y lanza `AuthorizationException('Solo un administrador de la caja gestiona asignaciones')`;
  - `cambiarRol` sin asignación previa → `ReglaDePosIncumplida('El usuario no tiene asignación en esta caja')`;
  - en `DB::transaction` + `ContextoDeEjecucion::ejecutar`: guarda la asignación; escribe la fila de bitácora
    `operacion = 'gestionar_asignacion'`, `resultado = 'ok'`, actor, caja, `objeto_tipo = 'usuario'` y
    `objeto_id = (string) id`; y, al final,
    `activity('pos')->causedBy($actor)->withProperties(['caja_id', 'usuario_id', 'anterior' => rol anterior o 'ninguno', 'nuevo'])->log('pos.gestionar_asignacion')`,
    sin nombres ni correos.
- `PosServiceProvider::register()`: `singleton` de `EjecutorDeOperaciones`, `Bitacora`, `ResolutorDeActor`,
  `HuellaDeIp`, `VerificadorDeBitacora`, `TerminalActual` y `GestionarAsignaciones`.
- `tests/Generador/Modulos/Pos/Fixtures/OperacionDePrueba.php` (`final`, implementa `OperacionDeCaja`; **no** está en
  `src/`, así que el contrato no la descubre).
  - Constructor:
    `(string $cajaId, string $clave, RolCaja $rolMinimo = RolCaja::Cajero, bool $requiereAutorizacion = false, ?int $monto = null, bool $fallar = false, bool $requiereHabilitado = false, bool $soloTitular = false, ?string $sesionCajaId = null, ?string $autorizacionId = null, ?string $abrirCaja = null)`.
    `$abrirCaja` solo existe para probar el causante de caja (Tarea 7): el fixture vive en `tests/`, fuera de la regla arch.
  - `static sobreA(EscenarioDePrueba $e, mixed ...$opciones): self` = `new self($e->cajaA()->getKey(), (string) Str::ulid(), ...$opciones)`.
  - `static efectos(): int` = `CajeroHabilitado::query()->where('user_id', '>=', 900000)->count()`.
  - `nombre()` `'prueba'`, `habilidad()` `'pos.vender'`, `operacionAutorizable()` `'prueba'`, `objeto()` null;
    `conAutorizacion()` devuelve un clon.
  - `aplicar()`:
    - crea un `CajeroHabilitado` con `sesion_caja_id = $ctx->sesion?->getKey() ?? str_repeat('0', 26)`,
      `user_id = random_int(900000, 999999)`, `habilitado_por` = el actor y `habilitado_en = now()`;
    - si `$abrirCaja` no es null, `app(\Hefesto\Modulos\Caja\Caja::class)->abrirSesion($abrirCaja, Dinero::clp(0), $this->clave)`;
    - si `$fallar`, lanza `ReglaDePosIncumplida('Regla de prueba incumplida')`;
    - devuelve `new Resultado(true, 'prueba', null, ['actor_id' => (int) app(ActorDeCaja::class)->actorId()])`.
  - `ejemploValido($e)` = `self::sobreA($e)`.
- `EscenarioPos` implementa `EscenarioDePrueba`. Suma `ejecutar(OperacionDeCaja $op): Resultado`
  (= `app(EjecutorDeOperaciones::class)->ejecutar($op)`) y
  `static ultimaOperacion(): Operacion` (= `Operacion::query()->orderByDesc('secuencia')->firstOrFail()`). Los métodos
  de la interfaz que todavía no existen lanzan `\LogicException('disponible desde la Tarea N')`: `sesionA` y
  `habilitadoEnTerminal` (5), `pinDe` (6) y `terminalA` (7).

### Test de aceptación — `tests/Generador/Modulos/Pos/EjecutorTest.php`

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use Hefesto\Crypto\BlindIndex;
use Hefesto\Modulos\Comun\Idempotencia\ClaveIdempotenciaReutilizada;
use Hefesto\Modulos\Comun\Tenancy\TenantNoResuelto;
use Hefesto\Modulos\Pos\Ejecucion\ContextoDeEjecucion;
use Hefesto\Modulos\Pos\Enums\RolCaja;
use Hefesto\Modulos\Pos\Excepciones\OperacionSinEjecutor;
use Hefesto\Modulos\Pos\Excepciones\ReglaDePosIncumplida;
use Hefesto\Modulos\Pos\Models\Operacion;
use Hefesto\Modulos\Pos\Seguridad\VerificadorDeBitacora;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Auth\AuthenticationException;
use Illuminate\Database\Eloquent\ModelNotFoundException;
use Illuminate\Database\QueryException;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;
use Spatie\Activitylog\Models\Activity;
use Tests\Generador\Modulos\Comun\Arranque as Comun;
use Tests\Generador\Modulos\Pos\Arranque;
use Tests\Generador\Modulos\Pos\Fixtures\OperacionDePrueba;
use Tests\Generador\Modulos\Pos\Soporte\EscenarioPos;

beforeEach(fn () => Arranque::prepararConBase());

it('sin usuario autenticado lanza AuthenticationException y no escribe nada', function () {
    $e = EscenarioPos::crear();
    $op = OperacionDePrueba::sobreA($e);
    Auth::guard('web')->forgetUser();
    $antes = $e->filasDeNegocio();
    $bitacora = Operacion::query()->count();

    expect(fn () => $e->ejecutar($op))->toThrow(AuthenticationException::class);
    expect(Operacion::query()->count())->toBe($bitacora)->and($e->filasDeNegocio())->toBe($antes);
});

it('sin tenant resuelto no ejecuta ni escribe', function () {
    $e = EscenarioPos::crear();
    $op = OperacionDePrueba::sobreA($e);
    $total = DB::table('pos_operaciones')->count();
    Auth::guard('web')->setUser($e->cajeroA);
    Comun::conTenant(null);

    expect(fn () => $e->ejecutar($op))->toThrow(TenantNoResuelto::class);
    expect(DB::table('pos_operaciones')->count())->toBe($total);
});

it('cada falla de la doble llave da 403 con una sola fila rechazada', function (string $caso) {
    $e = EscenarioPos::crear();
    $op = OperacionDePrueba::sobreA($e, rolMinimo: RolCaja::Supervisor);
    $usuario = match ($caso) {
        'sin_asignacion' => $e->usuarioSinAsignacion(),
        'otra_caja' => $e->usuarioCon(RolCaja::Supervisor, $e->cajaB->getKey()),
        'vencida' => $e->usuarioCon(RolCaja::Supervisor, $e->cajaA->getKey(), vencida: true),
        'sin_habilidad' => $e->usuarioCon(RolCaja::Supervisor, $e->cajaA->getKey(), sinHabilidad: true),
        'rol_inferior' => $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey()),
    };
    $antes = $e->filasDeNegocio();
    $bitacora = Operacion::query()->count();

    expect(fn () => $e->como($usuario, fn () => $e->ejecutar($op)))->toThrow(AuthorizationException::class);

    $fila = EscenarioPos::ultimaOperacion();
    expect(Operacion::query()->count())->toBe($bitacora + 1)
        ->and($e->filasDeNegocio())->toBe($antes)
        ->and($fila->resultado)->toBe('rechazada')
        ->and($fila->codigo_error)->toBe('sin_permiso')
        ->and($fila->operacion)->toBe('prueba')
        ->and($fila->actor_id)->toBe($usuario->getKey())
        ->and($fila->caja_id)->toBe($e->cajaA->getKey())
        ->and(app(VerificadorDeBitacora::class)->verificar('T1'))->toBeTrue();
})->with(['sin_asignacion', 'otra_caja', 'vencida', 'sin_habilidad', 'rol_inferior']);

it('una caja de otro tenant da 404 sin escribir en ningun tenant', function () {
    $t1 = EscenarioPos::crear('T1');
    $op = OperacionDePrueba::sobreA($t1);
    $t2 = EscenarioPos::crear('T2');
    $total = DB::table('pos_operaciones')->count();

    expect(fn () => $t2->como($t2->supervisorA, fn () => $t2->ejecutar($op)))->toThrow(ModelNotFoundException::class);
    expect(DB::table('pos_operaciones')->count())->toBe($total);
});

it('con usuario valido deja la fila ok encadenada, la huella de ip y activity_log sin pii', function () {
    $e = EscenarioPos::crear();

    $r = $e->como($e->cajeroA, fn () => $e->ejecutar(OperacionDePrueba::sobreA($e, monto: 1590)));

    $fila = EscenarioPos::ultimaOperacion();
    expect($r->ok)->toBeTrue()
        ->and($r->datos['actor_id'])->toBe($e->cajeroA->getKey())
        ->and($fila->resultado)->toBe('ok')
        ->and($fila->operacion)->toBe('prueba')
        ->and($fila->actor_id)->toBe($e->cajeroA->getKey())
        ->and($fila->caja_id)->toBe($e->cajaA->getKey())
        ->and($fila->tenant_id)->toBe('T1')
        ->and($fila->monto)->toBe(1590)
        ->and($fila->terminal_id)->toBeNull()
        ->and($fila->ip_hash)->toMatch('/\Av1:[0-9a-f]{64}\z/')
        ->and($fila->ip_hash)->toBe(BlindIndex::computeWith(str_repeat('p', 32), 1, 'pos.ip', '127.0.0.1'))
        ->and($fila->secuencia)->toBe((int) DB::table('pos_operaciones')->where('tenant_id', 'T1')->max('secuencia'))
        ->and(app(VerificadorDeBitacora::class)->verificar('T1'))->toBeTrue();

    $actividad = Activity::query()->orderByDesc('id')->firstOrFail();
    expect($actividad->description)->toBe('pos.prueba')
        ->and($actividad->causer_id)->toBe($e->cajeroA->getKey())
        ->and(array_keys($actividad->properties->toArray()))
        ->toEqualCanonicalizing(['caja_id', 'sesion_caja_id', 'operacion', 'objeto_tipo', 'objeto_id', 'monto']);
});

it('una regla incumplida en aplicar revierte el efecto y deja una fila rechazada', function () {
    $e = EscenarioPos::crear();
    $bitacora = Operacion::query()->count();

    expect(fn () => $e->como($e->cajeroA, fn () => $e->ejecutar(OperacionDePrueba::sobreA($e, fallar: true))))
        ->toThrow(ReglaDePosIncumplida::class, 'Regla de prueba incumplida');

    $fila = EscenarioPos::ultimaOperacion();
    expect(OperacionDePrueba::efectos())->toBe(0)
        ->and(Operacion::query()->count())->toBe($bitacora + 1)
        ->and($fila->resultado)->toBe('rechazada')
        ->and($fila->codigo_error)->toBe('regla');
});

it('la misma clave no repite el efecto ni la fila, usa el prefijo pos y otra huella se rechaza', function () {
    $e = EscenarioPos::crear();
    $clave = (string) Str::ulid();
    $op = new OperacionDePrueba($e->cajaA->getKey(), $clave, monto: 100);
    $bitacora = Operacion::query()->count();

    $r1 = $e->como($e->cajeroA, fn () => $e->ejecutar($op));
    $r2 = $e->como($e->cajeroA, fn () => $e->ejecutar($op));

    expect($r2)->toEqual($r1)
        ->and(Operacion::query()->count())->toBe($bitacora + 1)
        ->and(OperacionDePrueba::efectos())->toBe(1)
        ->and(DB::table('com_solicitudes')->where('clave', 'pos.prueba:'.$clave)->exists())->toBeTrue()
        ->and(EscenarioPos::ultimaOperacion()->clave_idempotencia)->toBe($clave);
    expect(fn () => $e->como($e->cajeroA, fn () => $e->ejecutar(new OperacionDePrueba($e->cajaA->getKey(), $clave, monto: 200))))
        ->toThrow(ClaveIdempotenciaReutilizada::class);
});

it('la cadena detecta una fila alterada y una fila final borrada por fuera del modelo', function () {
    $e = EscenarioPos::crear();
    foreach ([100, 200, 300] as $monto) {
        $e->como($e->cajeroA, fn () => $e->ejecutar(OperacionDePrueba::sobreA($e, monto: $monto)));
    }
    expect(app(VerificadorDeBitacora::class)->verificar('T1'))->toBeTrue();

    $alterar = fn () => DB::table('pos_operaciones')->where('operacion', 'prueba')->where('monto', 200)->update(['monto' => 2000]);
    $borrarUltima = fn () => DB::table('pos_operaciones')->where('tenant_id', 'T1')->orderByDesc('secuencia')->limit(1)->delete();
    if (DB::getDriverName() === 'pgsql') {
        expect($alterar)->toThrow(QueryException::class);

        return;
    }

    $borrarUltima();
    expect(app(VerificadorDeBitacora::class)->verificar('T1'))->toBeFalse();
    $alterar();
    expect(app(VerificadorDeBitacora::class)->verificar('T1'))->toBeFalse();
});

it('la bitacora no se modifica ni se borra, ni siquiera desde el ejecutor', function () {
    $e = EscenarioPos::crear();
    $e->como($e->cajeroA, fn () => $e->ejecutar(OperacionDePrueba::sobreA($e)));
    $fila = EscenarioPos::ultimaOperacion();

    expect(fn () => $fila->update(['monto' => 1]))->toThrow(OperacionSinEjecutor::class);
    expect(fn () => ContextoDeEjecucion::ejecutar(fn () => $fila->update(['monto' => 1])))
        ->toThrow(LogicException::class, 'La bitácora no se modifica');
    expect(fn () => ContextoDeEjecucion::ejecutar(fn () => $fila->delete()))
        ->toThrow(LogicException::class, 'La bitácora no se modifica');
});

it('el ejecutor no se anida', function () {
    $e = EscenarioPos::crear();

    expect(fn () => $e->como($e->cajeroA, fn () => ContextoDeEjecucion::ejecutar(fn () => $e->ejecutar(OperacionDePrueba::sobreA($e)))))
        ->toThrow(LogicException::class, 'El ejecutor no se anida');
});
```

### Test de aceptación — `tests/Generador/Modulos/Pos/IdentidadPosTest.php` (A.3, nivel de dominio)

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use Hefesto\Modulos\Pos\Acciones\GestionarAsignaciones;
use Hefesto\Modulos\Pos\Cajas\Asignaciones;
use Hefesto\Modulos\Pos\Enums\RolCaja;
use Illuminate\Auth\Access\AuthorizationException;
use Spatie\Activitylog\Models\Activity;
use Tests\Generador\Modulos\Pos\Arranque;
use Tests\Generador\Modulos\Pos\Soporte\EscenarioPos;

beforeEach(fn () => Arranque::prepararConBase());

it('cambiar un rol de caja deja valor anterior y nuevo sin pii', function () {
    $e = EscenarioPos::crear();
    $cajero = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey());

    $e->como($e->adminA, fn () => app(GestionarAsignaciones::class)->cambiarRol($e->cajaA, $cajero, RolCaja::Supervisor));

    $fila = EscenarioPos::ultimaOperacion();
    $props = Activity::query()->orderByDesc('id')->firstOrFail()->properties->toArray();
    expect($fila->operacion)->toBe('gestionar_asignacion')
        ->and($fila->resultado)->toBe('ok')
        ->and($fila->actor_id)->toBe($e->adminA->getKey())
        ->and($fila->objeto_tipo)->toBe('usuario')
        ->and($fila->objeto_id)->toBe((string) $cajero->getKey())
        ->and($fila->caja_id)->toBe($e->cajaA->getKey())
        ->and($props)->toMatchArray(['anterior' => 'cajero', 'nuevo' => 'supervisor'])
        ->and((string) json_encode($props))->not->toContain($cajero->email)->not->toContain($cajero->name)
        ->and(app(Asignaciones::class)->vigente($cajero, $e->cajaA->getKey()))->toBe(RolCaja::Supervisor);
});

it('solo un administrador de la caja cambia roles y el rechazo queda en la bitacora', function () {
    $e = EscenarioPos::crear();
    $cajero = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey());

    expect(fn () => $e->como($e->supervisorA, fn () => app(GestionarAsignaciones::class)->cambiarRol($e->cajaA, $cajero, RolCaja::Administrador)))
        ->toThrow(AuthorizationException::class, 'Solo un administrador de la caja gestiona asignaciones');

    expect(EscenarioPos::ultimaOperacion()->only(['operacion', 'resultado', 'actor_id']))
        ->toBe(['operacion' => 'gestionar_asignacion', 'resultado' => 'rechazada', 'actor_id' => $e->supervisorA->getKey()])
        ->and(app(Asignaciones::class)->vigente($cajero, $e->cajaA->getKey()))->toBe(RolCaja::Cajero);
});
```

### Pasos

1. Comprobar #210: `test -f presets/modulos/pos/src/Seguridad/EscritorDeBitacora.php` (si falla: `bloqueo.md` y PARA).
2. Rojo: `bash $S/verificar.sh pos-1 4 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-1 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/EjecutorTest.php tests/Generador/Modulos/Pos/IdentidadPosTest.php'`
3. Implementar.
4. Verde: `bash $S/verificar.sh pos-1 4 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-1 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/EjecutorTest.php tests/Generador/Modulos/Pos/IdentidadPosTest.php tests/Generador/Modulos/Pos/DobleLlaveTest.php tests/Generador/Modulos/Pos/EsquemaPosTest.php tests/Generador/Modulos/Pos/CadenaDeBitacoraTest.php'`
5. Commit: `feat(pos): ejecutor único de operaciones de caja con doble llave, idempotencia pos.<op> y bitácora encadenada vía el ancla`.

**Criterios:** verdes. Ninguna fila sale sin `ip_hash`, `hash_anterior`, `hash` y `secuencia`.
`grep -rn "pos_operaciones')->insert\|Operacion::query()->create" presets/modulos/pos/src` solo muestra el callable de
`Bitacora`.

## Tarea 5 — `AbrirSesion`, `HabilitarCajero`, `RevocarCajero`, escenario con sesión, aislamiento y contrato en verde

**Archivos:**
- `src/Operaciones/AbrirSesion.php` (`final`):
  - `para(Caja $caja, int $fondo, string $clave): self`;
  - `nombre()` `'abrir_sesion'`, `habilidad()` `'caja.abrir'`, `rolMinimo()` Cajero, booleanos `false`,
    `operacionAutorizable()` null, `cajaId()` = id del modelo, `sesionCajaId()` null, `objeto()` null,
    `monto()` = `$fondo`;
  - `aplicar()`:
    - `$fondo < 0` → `ReglaDePosIncumplida('Importe inválido')`;
    - el actor ya es `abierta_por` de otra sesión abierta del tenant → `ReglaDePosIncumplida('Ya tiene una caja abierta en otra caja')`;
    - `app(\Hefesto\Modulos\Caja\Caja::class)->abrirSesion($cajaId, Dinero::clp($fondo), $clave)`. Traduce
      `CajaYaAbierta` a `ReglaDePosIncumplida('Ya hay una caja abierta')` y `CajaDesconocida` a
      `ReglaDePosIncumplida('La caja no está activa')`;
    - devuelve `Resultado(true, 'sesion_caja', $sesion->getKey())`;
  - `ejemploValido($e)` = `para($e->cajaB(), 20000, (string) Str::ulid())`.
- `src/Operaciones/HabilitarCajero.php` (`final`):
  - `para(SesionCaja $sesion, Authenticatable $usuario, string $clave): self`;
  - `nombre()` `'habilitar_cajero'`, `habilidad()` `'pos.vender'`, `rolMinimo()` Cajero, booleanos `false`;
    `cajaId()` = `$sesion->caja`; `sesionCajaId()` = id; `objeto()` = `['tipo' => 'usuario', 'id' => (string) id]`;
  - `aplicar()`:
    - un actor que no es titular ni supervisor o superior → `AuthorizationException('Solo el titular o un supervisor habilita cajeros')`;
    - un usuario sin asignación vigente en la caja → `ReglaDePosIncumplida('El usuario no tiene asignación vigente en esta caja')`;
    - crea o reactiva (`revocado_en = null`) la fila `CajeroHabilitado` con `habilitado_por` = actor;
  - `ejemploValido($e)` = `para($e->sesionA(), $e->usuarioCon(RolCaja::Cajero, $e->cajaA()->getKey()), ulid)`.
- `src/Operaciones/RevocarCajero.php` (`final`):
  - misma firma y mismo permiso; `nombre()` `'revocar_cajero'`;
  - pone `revocado_en = now()` y desactiva la `TerminalSesion` del usuario en esa sesión, si existe (`activo = false`,
    `activo_clave = null`);
  - si el usuario no estaba habilitado → `ReglaDePosIncumplida('El usuario no está habilitado en esta sesión')`;
  - `ejemploValido($e)` = `para($e->sesionA(), $e->habilitadoEnTerminal(), ulid)`.
- `RegistroDeOperaciones::OPERACIONES`: agrega las tres.
- `EscenarioPos`:
  - `crear()` abre la sesión de A **por el ejecutor**:
    `como(cajeroA, fn () => ejecutar(AbrirSesion::para(cajaA, 20000, ulid)))`;
  - `sesionA(): SesionCaja` (la sesión abierta de A, releída);
  - `habilitarEnTerminal(User $u): void`: si `$u` no es `cajeroA`, `como(cajeroA, ejecutar(HabilitarCajero::para(sesionA(), $u, ulid)))`.
    La Tarea 7 suma el ingreso MFA;
  - `habilitadoEnTerminal(): User` = `usuarioCon(Cajero, A)` + `habilitarEnTerminal`;
  - `actorValido(OperacionDeCaja $op): User`, en este orden:
    1. si `requiereCajeroHabilitado()` o `soloTitular()`, `cajeroA`;
    2. si `rolMinimo()` es Supervisor o más y la caja es A, `supervisorA` (Administrador → `adminA`);
    3. si `sesionCajaId()` es la de `sesionA()`, `cajeroA`;
    4. si no, `usuarioCon(rolMinimo(), cajaId())`.

### Test de aceptación — `tests/Generador/Modulos/Pos/SesionYHabilitacionTest.php`

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use Hefesto\Modulos\Pos\Enums\RolCaja;
use Hefesto\Modulos\Pos\Excepciones\ReglaDePosIncumplida;
use Hefesto\Modulos\Pos\Models\Asignacion;
use Hefesto\Modulos\Pos\Models\CajeroHabilitado;
use Hefesto\Modulos\Pos\Models\Operacion;
use Hefesto\Modulos\Pos\Operaciones\AbrirSesion;
use Hefesto\Modulos\Pos\Operaciones\HabilitarCajero;
use Hefesto\Modulos\Pos\Operaciones\RevocarCajero;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;
use Tests\Generador\Modulos\Pos\Arranque;
use Tests\Generador\Modulos\Pos\Soporte\EscenarioPos;

beforeEach(fn () => Arranque::prepararConBase());

it('la apertura con fondo 20000 deja al titular en una sesion de la caja del pos y la idempotencia anidada', function () {
    $e = EscenarioPos::crear();
    $s = $e->sesionA();
    $fila = Operacion::query()->where('operacion', 'abrir_sesion')->where('resultado', 'ok')->sole();
    $clavePos = (string) DB::table('com_solicitudes')->where('clave', 'like', 'pos.abrir_sesion:%')->value('clave');

    expect($s->caja)->toBe($e->cajaA->getKey())
        ->and($s->abierta_por)->toBe((string) $e->cajeroA->getKey())
        ->and($s->apertura->clp)->toBe(20000)
        ->and($s->cerrada_en)->toBeNull()
        ->and($fila->actor_id)->toBe($e->cajeroA->getKey())
        ->and($fila->monto)->toBe(20000)
        ->and($fila->objeto_tipo)->toBe('sesion_caja')
        ->and($fila->objeto_id)->toBe($s->getKey())
        ->and(DB::table('com_solicitudes')->where('clave', 'caja.abrir:'.Str::after($clavePos, 'pos.abrir_sesion:'))->exists())->toBeTrue();
});

it('segunda apertura rechazada: Ya hay una caja abierta', function () {
    $e = EscenarioPos::crear();
    $otro = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey());

    expect(fn () => $e->como($otro, fn () => $e->ejecutar(AbrirSesion::para($e->cajaA, 0, (string) Str::ulid()))))
        ->toThrow(ReglaDePosIncumplida::class, 'Ya hay una caja abierta');
    expect(EscenarioPos::ultimaOperacion()->only(['resultado', 'actor_id', 'codigo_error']))
        ->toBe(['resultado' => 'rechazada', 'actor_id' => $otro->getKey(), 'codigo_error' => 'regla']);
});

it('un usuario no abre dos cajas y el fondo no es negativo', function () {
    $e = EscenarioPos::crear();
    Asignacion::query()->create(['caja_id' => $e->cajaB->getKey(), 'user_id' => $e->cajeroA->getKey(), 'rol' => RolCaja::Cajero, 'vigente_desde' => now()->subDay(), 'otorgada_por' => $e->adminA->getKey()]);
    $cajeroB = $e->usuarioCon(RolCaja::Cajero, $e->cajaB->getKey());

    expect(fn () => $e->como($e->cajeroA, fn () => $e->ejecutar(AbrirSesion::para($e->cajaB, 0, (string) Str::ulid()))))
        ->toThrow(ReglaDePosIncumplida::class, 'Ya tiene una caja abierta en otra caja');
    expect(fn () => $e->como($cajeroB, fn () => $e->ejecutar(AbrirSesion::para($e->cajaB, -1, (string) Str::ulid()))))
        ->toThrow(ReglaDePosIncumplida::class, 'Importe inválido');
});

it('una caja inactiva no se abre y un usuario asignado solo a B no abre A', function () {
    $e = EscenarioPos::crear();
    $soloB = $e->usuarioCon(RolCaja::Cajero, $e->cajaB->getKey());

    expect(fn () => $e->como($soloB, fn () => $e->ejecutar(AbrirSesion::para($e->cajaA, 0, (string) Str::ulid()))))
        ->toThrow(AuthorizationException::class);

    $e->cajaB->forceFill(['activa' => false])->save();
    expect(fn () => $e->como($soloB, fn () => $e->ejecutar(AbrirSesion::para($e->cajaB, 0, (string) Str::ulid()))))
        ->toThrow(ReglaDePosIncumplida::class, 'La caja no está activa');
});

it('el titular y un supervisor habilitan; un cajero habilitado no habilita a otro', function () {
    $e = EscenarioPos::crear();
    $b = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey());
    $c = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey());
    $d = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey());

    $e->como($e->cajeroA, fn () => $e->ejecutar(HabilitarCajero::para($e->sesionA(), $b, (string) Str::ulid())));
    $e->como($e->supervisorA, fn () => $e->ejecutar(HabilitarCajero::para($e->sesionA(), $c, (string) Str::ulid())));

    expect(CajeroHabilitado::query()->where('sesion_caja_id', $e->sesionA()->getKey())->whereNull('revocado_en')->pluck('user_id')->sort()->values()->all())
        ->toBe(collect([$b->getKey(), $c->getKey()])->sort()->values()->all())
        ->and(CajeroHabilitado::query()->where('user_id', $c->getKey())->value('habilitado_por'))->toBe($e->supervisorA->getKey())
        ->and(Operacion::query()->where('operacion', 'habilitar_cajero')->where('resultado', 'ok')->count())->toBe(2);
    expect(fn () => $e->como($b, fn () => $e->ejecutar(HabilitarCajero::para($e->sesionA(), $d, (string) Str::ulid()))))
        ->toThrow(AuthorizationException::class, 'Solo el titular o un supervisor habilita cajeros');
});

it('no se habilita a quien no tiene asignacion vigente en la caja', function () {
    $e = EscenarioPos::crear();
    $vencido = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey(), vencida: true);

    expect(fn () => $e->como($e->cajeroA, fn () => $e->ejecutar(HabilitarCajero::para($e->sesionA(), $vencido, (string) Str::ulid()))))
        ->toThrow(ReglaDePosIncumplida::class, 'El usuario no tiene asignación vigente en esta caja');
});

it('revocar deja revocado_en, se puede volver a habilitar y todo queda en la bitacora', function () {
    $e = EscenarioPos::crear();
    $b = $e->habilitadoEnTerminal();

    $e->como($e->cajeroA, fn () => $e->ejecutar(RevocarCajero::para($e->sesionA(), $b, (string) Str::ulid())));
    expect(CajeroHabilitado::query()->where('user_id', $b->getKey())->sole()->revocado_en)->not->toBeNull();

    $e->como($e->cajeroA, fn () => $e->ejecutar(HabilitarCajero::para($e->sesionA(), $b, (string) Str::ulid())));
    expect(CajeroHabilitado::query()->where('user_id', $b->getKey())->sole()->revocado_en)->toBeNull()
        ->and(Operacion::query()->where('operacion', 'revocar_cajero')->where('resultado', 'ok')->count())->toBe(1);
    expect(fn () => $e->como($e->cajeroA, fn () => $e->ejecutar(RevocarCajero::para($e->sesionA(), $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey()), (string) Str::ulid()))))
        ->toThrow(ReglaDePosIncumplida::class, 'El usuario no está habilitado en esta sesión');
});
```

### Test de aceptación — `tests/Generador/Modulos/Pos/PosAislamientoTest.php` (A.2a)

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use Hefesto\Modulos\Caja\Models\SesionCaja;
use Hefesto\Modulos\Comun\Tenancy\TenantNoResuelto;
use Hefesto\Modulos\Pos\Enums\RolCaja;
use Hefesto\Modulos\Pos\Models\Asignacion;
use Hefesto\Modulos\Pos\Models\Autorizacion;
use Hefesto\Modulos\Pos\Models\Caja;
use Hefesto\Modulos\Pos\Models\CajeroHabilitado;
use Hefesto\Modulos\Pos\Models\Operacion;
use Hefesto\Modulos\Pos\Operaciones\HabilitarCajero;
use Hefesto\Modulos\Pos\Seguridad\VerificadorDeBitacora;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Database\Eloquent\ModelNotFoundException;
use Illuminate\Database\QueryException;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;
use Tests\Generador\Modulos\Comun\Arranque as Comun;
use Tests\Generador\Modulos\Pos\Arranque;
use Tests\Generador\Modulos\Pos\Soporte\EscenarioPos;

beforeEach(fn () => Arranque::prepararConBase());

it('una sesion de caja de otro tenant no se encuentra y no deja filas', function () {
    $t1 = EscenarioPos::crear('T1');
    $sesionT1 = $t1->sesionA();
    $t2 = EscenarioPos::crear('T2');
    $u = $t2->usuarioCon(RolCaja::Cajero, $t2->cajaA->getKey());
    $antes = $t2->filasDeNegocio();
    $bitacora = DB::table('pos_operaciones')->count();

    expect(fn () => $t2->como($t2->supervisorA, fn () => $t2->ejecutar(
        HabilitarCajero::para($sesionT1, $u, (string) Str::ulid())
    )))->toThrow(ModelNotFoundException::class);
    expect($t2->filasDeNegocio())->toBe($antes)
        ->and(DB::table('pos_operaciones')->count())->toBe($bitacora)
        ->and(SesionCaja::query()->find($sesionT1->getKey()))->toBeNull();
});

it('sin tenant resuelto las consultas devuelven cero filas y el ejecutor no escribe', function () {
    $e = EscenarioPos::crear();
    $op = HabilitarCajero::para($e->sesionA(), $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey()), (string) Str::ulid());
    $total = DB::table('pos_operaciones')->count();
    Auth::guard('web')->setUser($e->cajeroA);
    Comun::conTenant(null);

    expect(Caja::query()->count())->toBe(0)
        ->and(Asignacion::query()->count())->toBe(0)
        ->and(Autorizacion::query()->count())->toBe(0)
        ->and(Operacion::query()->count())->toBe(0)
        ->and(CajeroHabilitado::query()->count())->toBe(0)
        ->and(SesionCaja::query()->count())->toBe(0);
    expect(fn () => $e->ejecutar($op))->toThrow(TenantNoResuelto::class);
    expect(DB::table('pos_operaciones')->count())->toBe($total);
});

it('un usuario asignado solo a la caja B no opera sobre la sesion de A', function () {
    $e = EscenarioPos::crear();
    $supervisorB = $e->usuarioCon(RolCaja::Supervisor, $e->cajaB->getKey());
    $u = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey());

    expect(fn () => $e->como($supervisorB, fn () => $e->ejecutar(
        HabilitarCajero::para($e->sesionA(), $u, (string) Str::ulid())
    )))->toThrow(AuthorizationException::class);
    expect(EscenarioPos::ultimaOperacion()->only(['resultado', 'caja_id', 'actor_id']))
        ->toBe(['resultado' => 'rechazada', 'caja_id' => $e->cajaA->getKey(), 'actor_id' => $supervisorB->getKey()]);
});

it('la caja y el tenant de la bitacora salen de la sesion y del contexto, no de la operacion', function () {
    $e = EscenarioPos::crear();
    $u = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey());

    $e->como($e->cajeroA, fn () => $e->ejecutar(HabilitarCajero::para($e->sesionA(), $u, (string) Str::ulid())));

    $fila = Operacion::query()->where('operacion', 'habilitar_cajero')->sole();
    expect($fila->caja_id)->toBe($e->cajaA->getKey())
        ->and($fila->sesion_caja_id)->toBe($e->sesionA()->getKey())
        ->and($fila->tenant_id)->toBe($e->tenant);
});

it('la cadena es por tenant: alterar T2 no rompe T1', function () {
    EscenarioPos::crear('T1');
    EscenarioPos::crear('T2');
    $alterar = fn () => DB::table('pos_operaciones')->where('tenant_id', 'T2')->update(['monto' => 1]);

    if (DB::getDriverName() === 'pgsql') {
        expect($alterar)->toThrow(QueryException::class);

        return;
    }
    $alterar();

    expect(app(VerificadorDeBitacora::class)->verificar('T1'))->toBeTrue()
        ->and(app(VerificadorDeBitacora::class)->verificar('T2'))->toBeFalse()
        ->and((int) DB::table('pos_operaciones')->where('tenant_id', 'T1')->max('secuencia'))->toBe(DB::table('pos_operaciones')->where('tenant_id', 'T1')->count());
});
```

### Pasos

1. Rojo: `bash $S/verificar.sh pos-1 5 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-1 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/SesionYHabilitacionTest.php tests/Generador/Modulos/Pos/PosAislamientoTest.php'`
2. Implementar.
3. Verde: `bash $S/verificar.sh pos-1 5 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-1 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/SesionYHabilitacionTest.php tests/Generador/Modulos/Pos/PosAislamientoTest.php tests/Generador/Modulos/Pos/EjecutorTest.php tests/Generador/Modulos/Pos/DobleLlaveTest.php'`
4. Contrato en verde: `bash $S/verificar.sh pos-1 5 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-1 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/OperacionesDeCajaContratoTest.php'`
5. Commit: `feat(pos): apertura de sesión por el ejecutor, cajeros habilitados con titular único y aislamiento por tenant y caja`.

**Criterios:** los tres comandos verdes; el contrato corre sus casos sobre `AbrirSesion`, `HabilitarCajero` y
`RevocarCajero`.

## Tarea 6 — PIN Argon2id, `OtorgarAutorizacion` (R-AUT), consumo de la autorización y costo constante

**Archivos:**
- `src/Seguridad/ServicioDePin.php` (singleton):
  - `fijar(Authenticatable $u, #[\SensitiveParameter] string $pin): Pin`:
    - exige `/\A\d{6}\z/`; si no, `ReglaDePosIncumplida('El PIN debe tener 6 dígitos')`;
    - guarda `pin_hash = Hash::driver('argon2id')->make($pin)`, `intentos = 0`, `bloqueado_hasta = null` y
      `rotado_en = now()`;
    - `activity('pos')->causedBy($u)->withProperties(['usuario_id'])->log('pos.pin_rotado')`.
  - `verificar(Authenticatable $dueno, #[\SensitiveParameter] string $pin, ?TerminalSesion $enTerminal, array $base): void`.
    `$base` = `array{caja_id: string, sesion_caja_id: ?string, actor_id: int, clave_idempotencia: ?string, terminal_id: ?string}`.
    - Los contadores son los de `$enTerminal` (`intentos_pin`, `pin_bloqueado_hasta`; R-PIN) o, si es null, los de
      `pos_pines` (`intentos`, `bloqueado_hasta`; R-AUT).
    - Bloqueado (fecha futura) → lanza `PinBloqueado`, sin escribir (la fila la pone el ejecutor).
    - Sin `Pin`, o con `Hash::driver('argon2id')->check()` falso:
      - sin `Pin`, igual calcula un `check` contra un hash Argon2id fijo de relleno, para no filtrar por tiempo quién
        tiene PIN;
      - en `DB::transaction` propia + `ContextoDeEjecucion::ejecutar` (sobrevive al rechazo): `intentos + 1` y la fila
        `operacion = 'pin_fallido'` (`rechazada`, `codigo_error = 'pin_incorrecto'`, `objeto_tipo = 'usuario'`,
        `objeto_id` = id del dueño);
      - al llegar a `config('pos.pin_intentos')`: bloqueo `now() + pos.pin_bloqueo_minutos`, `intentos = 0` y una fila
        `operacion = 'pin_bloqueado'` (`ok`, mismo objeto);
      - lanza `PinIncorrecto`.
    - Correcto → no escribe.
  - `registrarExito(Authenticatable $dueno, ?TerminalSesion $enTerminal, array $base): void`: lo llama el ejecutor
    dentro de la transacción del efecto. Pone los contadores en cero y escribe la fila `operacion = 'pin_ok'`.
  - `desbloquear(Authenticatable $u, ?TerminalSesion $enTerminal): void`: contadores del terminal y de `pos_pines` en
    cero.
  - Nunca escribe el PIN, su hash ni su largo en filas, actividad, logs ni mensajes.
- `src/Contratos/VerificaPin.php`: `usuarioDelPin(): Authenticatable`, `pin(): string`,
  `terminalDelPin(): ?Terminal` y `validarAntesDelPin(ContextoDeOperacion $ctx): void`.
- `src/Excepciones/PinIncorrecto.php` (`final … extends ReglaDePosIncumplida`, «PIN incorrecto»).
- `src/Excepciones/PinBloqueado.php` (`final … extends \DomainException`, «PIN bloqueado; pida a un supervisor que lo
  desbloquee»; en HTTP, POS-9 lo traduce a 423).
- `src/Excepciones/AutorizacionPropia.php` (`final … extends ReglaDePosIncumplida`, sin argumentos, «Otro supervisor debe
  autorizar»).
- `src/Operaciones/OtorgarAutorizacion.php` (`final`, implementa `OperacionDeCaja`, `VerificaPin` y `DeclaraAutorizador`):
  - `public static function para(string $operacion, ?string $objetoId, ?int $monto, Authenticatable $solicitante, Authenticatable $autorizador, #[\SensitiveParameter] string $pin, ?string $clave = null, ?string $motivo = null, ?SesionCaja $sesion = null): self`.
    - La sesión es **siempre la explícita** `$sesion` (decisión del arquitecto, 3-dic: elegirla implícitamente arriesga
      autorizar sobre la caja equivocada). Con `$sesion` null: `ReglaDePosIncumplida('Indique la sesión de caja de la
      autorización')`, en `para` y sin fila. Si hay `TerminalActual` y su caja no es la de `$sesion`, el ejecutor
      rechaza con `AuthorizationException` (paso 4: la caja del terminal manda). Con `$clave` null, `Str::ulid()`.
  - `nombre()` `'otorgar_autorizacion'`, `habilidad()` `'pos.vender'`, `rolMinimo()` Cajero, los demás booleanos
    `false`, `operacionAutorizable()` null.
  - `cajaId()` y `sesionCajaId()` de la sesión. `objeto()` = `$objetoId` null ? null :
    `['tipo' => 'autorizacion_de', 'id' => $objetoId]`. `monto()` = `$monto`. `autorizadorId()` = id del autorizador.
  - `usuarioDelPin()` = autorizador; `terminalDelPin()` null (contadores de `pos_pines`).
  - `validarAntesDelPin($ctx)`, en este orden y antes de mirar el PIN:
    1. solicitante ≠ actor → `ReglaDePosIncumplida('La autorización la pide quien opera la caja')`;
    2. autorizador = solicitante → `AutorizacionPropia`, **siempre** (sin autoautorización; ninguna configuración lo
       cambia). Cubre «el PIN del cajero activo nunca autoriza sus propias operaciones»;
    3. `$operacion` ∉ `config('pos.autorizables')` → `ReglaDePosIncumplida('Esa operación no se autoriza')`;
    4. autorizador sin rol vigente Supervisor o más en la caja, o sin `HabilidadesDeTenant::tiene($autorizador, 'pos.autorizar')`
       → `AuthorizationException('El autorizador no puede autorizar en esta caja')`. Se usan `Asignaciones` y
       `HabilidadesDeTenant` directamente, no `AutorizaCaja`, que dentro del ejecutor evalúa al actor.
  - `aplicar()`:
    - crea la `Autorizacion` (caja, operación, solicitante, autorizador, `objeto_id`, monto, motivo,
      `expira_en = now() + pos.autorizacion_segundos`);
    - devuelve `Resultado(true, 'autorizacion', $id)`.
  - `ejemploValido($e)` = `para('retiro', null, 10000, solicitante: $e->titularA(), autorizador: $e->supervisorA(), pin: $e->pinDe($e->supervisorA()), sesion: $e->sesionA())`.
- `EjecutorDeOperaciones`, completando los pasos 5 y 6:
  - **paso 5:** si la operación implementa `VerificaPin`:
    - `validarAntesDelPin($ctx)`;
    - `ServicioDePin::verificar($op->usuarioDelPin(), $op->pin(), <TerminalSesion del dueño en terminalDelPin(), o null>, $base)`.
  - **dentro de la transacción del paso 6, antes de `aplicar`:**
    - si `requiereAutorizacion()`, relee la autorización con `lockForUpdate`. Es válida solo si:
      - existe en el tenant y su `caja_id` es la de la operación;
      - `operacion` = `operacionAutorizable()`;
      - `objeto_id` = `objeto()['id'] ?? null` y `monto` = `monto()`;
      - `solicitante_id` = actor;
      - `usada_en` es null y `expira_en` es futura;
      - `autorizador_id` ≠ actor y ≠ `solicitante_id`, sin excepción;
    - si no es válida, `AutorizacionInvalida`. Si lo es, `usada_en = now()` y la fila de la operación lleva su
      `autorizador_id`. **No** se prevalida fuera de la transacción: así un reintento con la misma clave devuelve el
      resultado guardado;
    - si la operación implementa `VerificaPin`, `registrarExito()`.
- `RegistroDeOperaciones::OPERACIONES`: agrega `OtorgarAutorizacion`.
- `EscenarioPos`:
  - `crear()` fija los PIN con `ServicioDePin::fijar`: cajeroA `135790`, supervisorA `246810`, supervisor2A `975310`,
    adminA `112233`. `usuarioCon` y `usuarioSinAsignacion` fijan `135790`. Los guarda en `private array $pines`
    (`array<int, string>`);
  - `pinDe(Authenticatable $u): string`;
  - `autorizacion(string $operacion, ?string $objetoId, ?int $monto, User $solicitante, ?User $autorizador = null): string`:
    como `$solicitante`, ejecuta
    `OtorgarAutorizacion::para($operacion, $objetoId, $monto, solicitante: $solicitante, autorizador: $autorizador ?? $this->supervisorA, pin: $this->pinDe(...), sesion: $this->sesionA())`
    y devuelve `objetoId` del `Resultado`;
  - `autorizacionAjena(OperacionDeCaja $op, User $autorizador): string` = `autorizacion(operacionAutorizable() ?? 'retiro', null, (monto() ?? 0) + 1, actorValido($op), $autorizador)`.

### Test de aceptación — `tests/Generador/Modulos/Pos/AutorizacionTest.php`

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use Hefesto\Modulos\Pos\Enums\RolCaja;
use Hefesto\Modulos\Pos\Excepciones\AutorizacionInvalida;
use Hefesto\Modulos\Pos\Excepciones\AutorizacionPropia;
use Hefesto\Modulos\Pos\Excepciones\AutorizacionRequerida;
use Hefesto\Modulos\Pos\Excepciones\PinBloqueado;
use Hefesto\Modulos\Pos\Excepciones\PinIncorrecto;
use Hefesto\Modulos\Pos\Excepciones\ReglaDePosIncumplida;
use Hefesto\Modulos\Pos\Models\Autorizacion;
use Hefesto\Modulos\Pos\Models\Operacion;
use Hefesto\Modulos\Pos\Models\Pin;
use Hefesto\Modulos\Pos\Operaciones\OtorgarAutorizacion;
use Hefesto\Modulos\Pos\Seguridad\ServicioDePin;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Log\Events\MessageLogged;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Str;
use Spatie\Activitylog\Models\Activity;
use Tests\Generador\Modulos\Pos\Arranque;
use Tests\Generador\Modulos\Pos\Fixtures\OperacionDePrueba;
use Tests\Generador\Modulos\Pos\Soporte\EscenarioPos;

beforeEach(function () {
    Arranque::prepararConBase();
    config(['pos.autorizables' => [...config('pos.autorizables'), 'prueba']]);
});

it('el pin se guarda con argon2id, nunca en claro, y exige seis digitos', function () {
    $e = EscenarioPos::crear();
    $hash = Pin::query()->where('user_id', $e->supervisorA->getKey())->sole()->pin_hash;

    expect($hash)->toStartWith('$argon2id$')->not->toContain('246810');
    foreach (['12345', '1234567', 'abcdef', "123456\n", ' 123456', '١٢٣٤٥٦'] as $malo) {
        expect(fn () => app(ServicioDePin::class)->fijar($e->cajeroA, $malo))
            ->toThrow(ReglaDePosIncumplida::class, 'El PIN debe tener 6 dígitos');
    }
});

it('el cajero pide y un supervisor otorga con su pin una autorizacion de 120 segundos atada a operacion, objeto y monto', function () {
    $this->freezeSecond();
    $e = EscenarioPos::crear();

    $id = $e->autorizacion('retiro', null, 10000, $e->cajeroA);

    $aut = Autorizacion::query()->findOrFail($id);
    $fila = Operacion::query()->where('operacion', 'otorgar_autorizacion')->where('resultado', 'ok')->sole();
    expect($aut->operacion)->toBe('retiro')
        ->and($aut->monto)->toBe(10000)
        ->and($aut->objeto_id)->toBeNull()
        ->and($aut->solicitante_id)->toBe($e->cajeroA->getKey())
        ->and($aut->autorizador_id)->toBe($e->supervisorA->getKey())
        ->and($aut->caja_id)->toBe($e->cajaA->getKey())
        ->and($aut->usada_en)->toBeNull()
        ->and($aut->expira_en->format('Y-m-d H:i:s'))->toBe(now()->addSeconds(120)->format('Y-m-d H:i:s'))
        ->and($fila->actor_id)->toBe($e->cajeroA->getKey())
        ->and($fila->autorizador_id)->toBe($e->supervisorA->getKey())
        ->and($fila->objeto_id)->toBe($id)
        ->and(Operacion::query()->where('operacion', 'pin_ok')->count())->toBe(1);
});

it('nadie se autoriza a si mismo: Otro supervisor debe autorizar, sin mirar el pin', function () {
    $e = EscenarioPos::crear();

    expect(fn () => $e->como($e->supervisorA, fn () => $e->ejecutar(
        OtorgarAutorizacion::para('retiro', null, 10000, solicitante: $e->supervisorA, autorizador: $e->supervisorA, pin: '246810', sesion: $e->sesionA())
    )))->toThrow(AutorizacionPropia::class, 'Otro supervisor debe autorizar');
    expect(new AutorizacionPropia)->toBeInstanceOf(ReglaDePosIncumplida::class)
        ->and(Autorizacion::query()->count())->toBe(0)
        ->and(Operacion::query()->where('operacion', 'pin_ok')->count())->toBe(0)
        ->and(EscenarioPos::ultimaOperacion()->only(['operacion', 'resultado', 'codigo_error']))
        ->toBe(['operacion' => 'otorgar_autorizacion', 'resultado' => 'rechazada', 'codigo_error' => 'regla']);
});

it('la autorizacion la pide quien opera; un cajero o un supervisor de otra caja no autorizan; lo no autorizable se rechaza', function () {
    $e = EscenarioPos::crear();
    $cajero = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey());
    $supervisorB = $e->usuarioCon(RolCaja::Supervisor, $e->cajaB->getKey());
    $otorgar = fn ($solicitante, $autorizador, string $operacion = 'retiro') => $e->como($e->cajeroA, fn () => $e->ejecutar(
        OtorgarAutorizacion::para($operacion, null, 10000, solicitante: $solicitante, autorizador: $autorizador, pin: $e->pinDe($autorizador), sesion: $e->sesionA())
    ));

    expect(fn () => $otorgar($e->supervisor2A, $e->supervisorA))->toThrow(ReglaDePosIncumplida::class, 'La autorización la pide quien opera la caja');
    expect(fn () => $otorgar($e->cajeroA, $cajero))->toThrow(AuthorizationException::class, 'El autorizador no puede autorizar en esta caja');
    expect(fn () => $otorgar($e->cajeroA, $supervisorB))->toThrow(AuthorizationException::class, 'El autorizador no puede autorizar en esta caja');
    expect(fn () => $otorgar($e->cajeroA, $e->supervisorA, 'abrir_sesion'))->toThrow(ReglaDePosIncumplida::class, 'Esa operación no se autoriza');
    expect(Autorizacion::query()->count())->toBe(0);
});

it('cinco pin errados bloquean quince minutos aunque despues sea el correcto', function () {
    $this->freezeSecond();
    $e = EscenarioPos::crear();
    $otorgar = fn (string $pin) => $e->como($e->cajeroA, fn () => $e->ejecutar(
        OtorgarAutorizacion::para('retiro', null, 10000, solicitante: $e->cajeroA, autorizador: $e->supervisorA, pin: $pin, sesion: $e->sesionA())
    ));

    foreach (range(1, 5) as $_) {
        expect(fn () => $otorgar('000000'))->toThrow(PinIncorrecto::class, 'PIN incorrecto');
    }
    expect(fn () => $otorgar('246810'))->toThrow(PinBloqueado::class);
    expect(Operacion::query()->where('operacion', 'pin_fallido')->count())->toBe(5)
        ->and(Operacion::query()->where('operacion', 'pin_bloqueado')->count())->toBe(1)
        ->and(Operacion::query()->where('codigo_error', 'pin_bloqueado')->count())->toBe(1)
        ->and(Autorizacion::query()->count())->toBe(0);

    $this->travel(16)->minutes();
    expect($otorgar('246810')->ok)->toBeTrue()
        ->and(Pin::query()->where('user_id', $e->supervisorA->getKey())->sole()->intentos)->toBe(0);
});

it('la operacion que requiere autorizacion la exige vigente, propia, de su monto y de un solo uso', function () {
    $this->freezeSecond();
    $e = EscenarioPos::crear();
    $op = fn (?string $aut) => (new OperacionDePrueba($e->cajaA->getKey(), (string) Str::ulid(), requiereAutorizacion: true, monto: 568))->conAutorizacion($aut);
    $ejecutar = fn (OperacionDePrueba $o) => $e->como($e->cajeroA, fn () => $e->ejecutar($o));

    expect(fn () => $ejecutar($op(null)))->toThrow(AutorizacionRequerida::class);
    $malas = [
        $e->autorizacion('retiro', null, 568, $e->cajeroA),
        $e->autorizacion('prueba', null, 900, $e->cajeroA),
        $e->autorizacion('prueba', null, 568, $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey())),
        (string) Str::ulid(),
    ];
    foreach ($malas as $mala) {
        expect(fn () => $ejecutar($op($mala)))->toThrow(AutorizacionInvalida::class);
    }
    expect(Operacion::query()->where('codigo_error', 'autorizacion_requerida')->count())->toBe(1)
        ->and(Operacion::query()->where('codigo_error', 'autorizacion_invalida')->count())->toBe(4);

    $buena = $e->autorizacion('prueba', null, 568, $e->cajeroA);
    $conBuena = $op($buena);
    $r1 = $ejecutar($conBuena);
    $r2 = $ejecutar($conBuena); // reintento con la misma clave: el resultado guardado, sin consumir otra vez
    expect($r2)->toEqual($r1)
        ->and(Operacion::query()->where('operacion', 'prueba')->where('resultado', 'ok')->sole()->autorizador_id)->toBe($e->supervisorA->getKey())
        ->and(Autorizacion::query()->findOrFail($buena)->usada_en)->not->toBeNull();
    expect(fn () => $ejecutar($op($buena)))->toThrow(AutorizacionInvalida::class);

    $vencida = $e->autorizacion('prueba', null, 568, $e->cajeroA);
    $this->travel(121)->seconds();
    expect(fn () => $ejecutar($op($vencida)))->toThrow(AutorizacionInvalida::class);
});

it('ni con pos.autoautorizacion en true el mismo usuario se autoriza', function () {
    config(['pos.autoautorizacion' => true]);
    $e = EscenarioPos::crear();

    expect(fn () => $e->como($e->supervisorA, fn () => $e->ejecutar(
        OtorgarAutorizacion::para('retiro', null, 10000, solicitante: $e->supervisorA, autorizador: $e->supervisorA, pin: '246810', sesion: $e->sesionA())
    )))->toThrow(AutorizacionPropia::class, 'Otro supervisor debe autorizar');
    expect(Autorizacion::query()->count())->toBe(0)
        ->and(Operacion::query()->where('operacion', 'otorgar_autorizacion')->where('resultado', 'ok')->count())->toBe(0)
        ->and(Operacion::query()->where('operacion', 'autoautorizacion')->count())->toBe(0);
});

it('el autorizador nunca es el usuario que solicita, aunque sea un cajero con su propio pin', function () {
    $e = EscenarioPos::crear();

    expect(fn () => $e->como($e->cajeroA, fn () => $e->ejecutar(
        OtorgarAutorizacion::para('retiro', null, 10000, solicitante: $e->cajeroA, autorizador: $e->cajeroA, pin: '135790', sesion: $e->sesionA())
    )))->toThrow(AutorizacionPropia::class, 'Otro supervisor debe autorizar');
    expect(Autorizacion::query()->count())->toBe(0)
        ->and(Operacion::query()->where('operacion', 'pin_ok')->count())->toBe(0);

    $id = $e->autorizacion('retiro', null, 10000, $e->cajeroA);
    $aut = Autorizacion::query()->findOrFail($id);
    expect($aut->autorizador_id)->not->toBe($aut->solicitante_id);
});

it('sin sesion de caja explicita la autorizacion se rechaza sin escribir', function () {
    $e = EscenarioPos::crear();
    $bitacora = Operacion::query()->count();

    expect(fn () => OtorgarAutorizacion::para('retiro', null, 10000, solicitante: $e->cajeroA, autorizador: $e->supervisorA, pin: '246810'))
        ->toThrow(ReglaDePosIncumplida::class, 'Indique la sesión de caja de la autorización');
    expect(Autorizacion::query()->count())->toBe(0)
        ->and(Operacion::query()->count())->toBe($bitacora);
});

it('el pin no queda en la bitacora, en activity_log, en las autorizaciones, en com_solicitudes ni en los logs', function () {
    $mensajes = [];
    Event::listen(MessageLogged::class, function (MessageLogged $m) use (&$mensajes) {
        $mensajes[] = $m->message.json_encode($m->context);
    });
    $e = EscenarioPos::crear();
    $otorgar = fn (string $pin) => $e->como($e->cajeroA, fn () => $e->ejecutar(
        OtorgarAutorizacion::para('retiro', null, 10000, solicitante: $e->cajeroA, autorizador: $e->supervisorA, pin: $pin, sesion: $e->sesionA())
    ));

    try {
        $otorgar('864201');
    } catch (PinIncorrecto) {
    }
    $otorgar('246810');

    $todo = Operacion::query()->get()->toJson()
        .Activity::query()->where('description', 'like', 'pos.%')->get()->toJson()
        .DB::table('pos_autorizaciones')->get()->toJson()
        .DB::table('com_solicitudes')->get()->toJson()
        .implode('', $mensajes);
    expect($todo)->not->toContain('864201')->not->toContain('246810')->not->toContain('$argon2id$');
});
```

### Test de aceptación — `tests/Generador/Modulos/Pos/EsquemaNormalizadoTest.php` (A.3, nivel de dominio)

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use Hefesto\Modulos\Pos\Operaciones\OtorgarAutorizacion;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Tests\Generador\Modulos\Pos\Arranque;
use Tests\Generador\Modulos\Pos\Soporte\EscenarioPos;

beforeEach(fn () => Arranque::prepararConBase());

it('ninguna tabla pos guarda json y los unicos text son los cifrados', function () {
    $permitidos = ['pos_espera.nombre', 'pos_devoluciones.motivo', 'pos_anulaciones.motivo', 'pos_autorizaciones.motivo'];
    $tablas = collect(Schema::getTables())->pluck('name')->filter(fn ($t) => str_starts_with($t, 'pos_'));

    expect($tablas)->not->toBeEmpty();
    foreach ($tablas as $tabla) {
        foreach (Schema::getColumns($tabla) as $columna) {
            $tipo = strtolower($columna['type_name']);
            expect(in_array($tipo, ['json', 'jsonb'], true))->toBeFalse("{$tabla}.{$columna['name']} es JSON");
            if (in_array($tipo, ['text', 'mediumtext', 'longtext'], true)) {
                expect($permitidos)->toContain("{$tabla}.{$columna['name']}");
            }
        }
    }
});

it('otorgar una autorizacion cuesta las mismas consultas con 0 o 300 operaciones previas', function () {
    $e = EscenarioPos::crear();
    $otorgar = fn () => $e->como($e->cajeroA, fn () => $e->ejecutar(
        OtorgarAutorizacion::para('retiro', null, 5000, solicitante: $e->cajeroA, autorizador: $e->supervisorA, pin: '246810', sesion: $e->sesionA())
    ));
    $contar = function () use ($otorgar): int {
        DB::flushQueryLog();
        DB::enableQueryLog();
        $otorgar();
        DB::disableQueryLog();

        return count(DB::getQueryLog());
    };

    $conCero = $contar();
    for ($i = 0; $i < 300; $i++) {
        $otorgar();
    }

    expect($contar())->toBe($conCero);
});
```

### Pasos

1. Rojo: `bash $S/verificar.sh pos-1 6 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-1 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/AutorizacionTest.php tests/Generador/Modulos/Pos/EsquemaNormalizadoTest.php'`
2. Implementar.
3. Verde: `bash $S/verificar.sh pos-1 6 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-1 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/AutorizacionTest.php tests/Generador/Modulos/Pos/EsquemaNormalizadoTest.php tests/Generador/Modulos/Pos/EjecutorTest.php tests/Generador/Modulos/Pos/SesionYHabilitacionTest.php'`
4. Contrato: `bash $S/verificar.sh pos-1 6 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-1 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/OperacionesDeCajaContratoTest.php'`
5. Commit: `feat(pos): PIN Argon2id con bloqueo y autorizaciones de otra persona, de uso único, 120 s, atadas a operación, objeto y monto`.

## Tarea 7 — Mostrador compartido R-PIN: terminal, ingreso MFA, cajero activo, activación y desbloqueo (A.5)

**Archivos:**
- `src/Mostrador/Mostrador.php` (singleton):
  - `registrarTerminal(Caja $caja, string $nombre, Authenticatable $registradoPor): array`
    (`array{terminal: Terminal, secreto: string}`):
    - exige rol Administrador vigente en la caja y `HabilidadesDeTenant::tiene(..., 'pos.cajas.gestionar')`; si no,
      `AuthorizationException('Solo un administrador de la caja registra terminales')`;
    - `secreto = rtrim(strtr(base64_encode(random_bytes(32)), '+/', '-_'), '=')` y guarda
      `token_hash = hash('sha256', $secreto)`;
    - en `DB::transaction` + `ContextoDeEjecucion::ejecutar`: la fila de bitácora `registrar_terminal` (`ok`, objeto
      `('terminal', id)`) y la actividad `pos.terminal_registrado`, sin el secreto;
    - la cookie `httpOnly` firmada la pone POS-9.
  - `revocarTerminal(Terminal $t, Authenticatable $por): void`: mismo permiso; pone `revocado_en = now()`, desactiva sus
    entradas (`activo = false`, `activo_clave = null`) y escribe la fila `revocar_terminal`.
  - `terminalPorSecreto(#[\SensitiveParameter] string $secreto): ?Terminal`: busca por `hash('sha256')`, compara con
    `hash_equals` e ignora los revocados.
  - `registrarIngreso(Terminal $t, Authenticatable $u, \DateTimeInterface $loginMfaEn): TerminalSesion` (en POS-9 lo
    llama el listener del login con MFA):
    - exige la sesión abierta de la caja del terminal (`ReglaDePosIncumplida('La caja del terminal no está abierta')`)
      y la asignación vigente del usuario (`AuthorizationException`);
    - crea o actualiza la fila única con `sesion_caja_id`, `login_mfa_en`, `reautenticado_en = $loginMfaEn`,
      `vence_en = $loginMfaEn + pos.reautenticacion_minutos` y `ultima_actividad_en = now()`. No toca los contadores de
      PIN;
    - **solo** la deja `activo` si el terminal no tiene otra activa.
  - `cajeroActivo(Terminal $t): ?Authenticatable` devuelve la entrada `activo` del terminal solo si se cumple todo:
    - el terminal no está revocado;
    - `vence_en` es futuro;
    - `sesion_caja_id` es la sesión abierta actual de la caja;
    - `ultima_actividad_en` está dentro de `pos.bloqueo_inactividad_s`;
    - el usuario es titular o habilitado no revocado, con asignación vigente.
    Si algo falla, `null` (terminal bloqueado: pide PIN).
- `src/Contratos/ActivaCajeroDelTerminal.php`: interfaz marcadora de las operaciones que reactivan un terminal bloqueado.
- `ResolutorDeActor::actual(OperacionDeCaja $op)`:
  - sin usuario web → null;
  - sin `TerminalActual` → el usuario web;
  - con terminal: lo relee del tenant (`Terminal::query()->find`). Si es null o está revocado → null;
  - si `$op instanceof ActivaCajeroDelTerminal` → el usuario web, dueño de la cookie del terminal (la doble llave se le
    aplica igual). Es el actor **provisional**: ver el cambio de actor en el ejecutor;
  - si no → `Mostrador::cajeroActivo()`.
- `EjecutorDeOperaciones`:
  - tras un efecto `ok` con terminal, dentro de la transacción y antes de la bitácora, actualiza `ultima_actividad_en`
    de la entrada del actor en ese terminal. El `ContextoDeOperacion` lleva el terminal;
  - **cambio de actor de `ActivaCajeroDelTerminal`** (decisión del arquitecto, 3-dic): el PIN se verifica en el paso 5
    con el usuario web como actor. Si el PIN es **errado** o está bloqueado, el actor de todas las filas (`pin_fallido`,
    `pin_bloqueado` y la `rechazada` del ejecutor) sigue siendo el usuario web: el cajero no quedó probado. Si el PIN es
    **correcto**, desde ese punto el actor pasa a ser `$op->usuarioDelPin()`: `ActorEnCurso::fijar()` con él, el
    `ContextoDeOperacion` se rehace con su rol vigente, y la fila `pin_ok`, la fila `ok` de la operación, la huella de
    idempotencia y `activity_log` (causer) llevan al cajero activado.
- `src/Operaciones/ActivarCajeroConPin.php` (`final`, implementa `OperacionDeCaja`, `VerificaPin` y
  `ActivaCajeroDelTerminal`):
  - `para(Terminal $terminal, Authenticatable $usuario, #[\SensitiveParameter] string $pin, string $clave): self`.
    Resuelve la sesión abierta de la caja del terminal; si no hay,
    `ReglaDePosIncumplida('La caja del terminal no está abierta')`;
  - `nombre()` `'cambio_cajero'`, `habilidad()` `'pos.vender'`, `rolMinimo()` Cajero,
    `requiereCajeroHabilitado()` `true`; objeto `('usuario', (string) id)`;
  - `usuarioDelPin()` = `$usuario`; `terminalDelPin()` = `$terminal`;
  - `validarAntesDelPin($ctx)`. Lanza `AuthorizationException('El usuario no puede activarse en este terminal')` si:
    - hay terminal en el contexto y no es este;
    - el usuario no tiene entrada en este terminal y esta sesión con `vence_en` futuro;
    - no tiene asignación vigente en la caja;
    - no es titular ni habilitado vigente;
  - `aplicar()`:
    - deja activa la entrada del usuario (`activo = true`, `activo_clave = terminal_id`; las demás del terminal,
      `false`/`null`) y `ultima_actividad_en = now()`;
    - la sesión de caja **no** cambia;
  - `ejemploValido($e)`: con `$u = $e->habilitadoEnTerminal()`, devuelve `para($e->terminalA(), $u, $e->pinDe($u), ulid)`.
- `src/Operaciones/DesbloquearPin.php` (`final`):
  - `para(Authenticatable $usuario, Terminal $terminal, string $clave): self`;
  - `nombre()` `'pin_desbloqueado'`, `habilidad()` `'pos.autorizar'`, `rolMinimo()` Supervisor, booleanos `false`;
    `cajaId()` = la caja del terminal, `sesionCajaId()` null, objeto `('usuario', (string) id)`;
  - `aplicar()`: `ServicioDePin::desbloquear($usuario, <su TerminalSesion en ese terminal>)`; sin entrada,
    `ReglaDePosIncumplida('El usuario no tiene sesión en este terminal')`;
  - `ejemploValido($e)` = `para($e->habilitadoEnTerminal(), $e->terminalA(), ulid)`.
- `RegistroDeOperaciones::OPERACIONES`: agrega las dos. Quedan las seis de POS-1.
- `PosServiceProvider::register()`: `singleton(Mostrador::class)`.
- `EscenarioPos`:
  - `crear()` registra el terminal de A (`Mostrador::registrarTerminal(cajaA, 'Mostrador 1', adminA)`), guarda el
    secreto y registra el ingreso de `cajeroA` (que queda activo);
  - `terminalA(): Terminal` y `secretoTerminalA(): string`;
  - `habilitarEnTerminal()` suma `registrarIngreso(terminalA, $u, now())`;
  - `enTerminal(Terminal $t, \Closure $f): mixed` fija `TerminalActual` y restaura el anterior en `finally`;
  - `activar(User $u, string $pin): Resultado` =
    `como(cajeroA, fn () => enTerminal(terminalA, fn () => ejecutar(ActivarCajeroConPin::para(terminalA, $u, $pin, ulid))))`.

### Test de aceptación — `tests/Generador/Modulos/Pos/MostradorCompartidoTest.php` (A.5, nivel de dominio)

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use Hefesto\Modulos\Caja\Contratos\AutorizaCaja;
use Hefesto\Modulos\Caja\Enums\EstadoSesion;
use Hefesto\Modulos\Caja\Models\SesionCaja;
use Hefesto\Modulos\Pos\Enums\RolCaja;
use Hefesto\Modulos\Pos\Excepciones\AutorizacionPropia;
use Hefesto\Modulos\Pos\Excepciones\PinBloqueado;
use Hefesto\Modulos\Pos\Excepciones\ReglaDePosIncumplida;
use Hefesto\Modulos\Pos\Models\Asignacion;
use Hefesto\Modulos\Pos\Models\CajeroHabilitado;
use Hefesto\Modulos\Pos\Models\Operacion;
use Hefesto\Modulos\Pos\Models\TerminalSesion;
use Hefesto\Modulos\Pos\Mostrador\Mostrador;
use Hefesto\Modulos\Pos\Operaciones\DesbloquearPin;
use Hefesto\Modulos\Pos\Operaciones\HabilitarCajero;
use Hefesto\Modulos\Pos\Operaciones\OtorgarAutorizacion;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Auth\AuthenticationException;
use Illuminate\Support\Facades\Gate;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Str;
use Spatie\Activitylog\Models\Activity;
use Tests\Generador\Modulos\Pos\Arranque;
use Tests\Generador\Modulos\Pos\Fixtures\OperacionDePrueba;
use Tests\Generador\Modulos\Pos\Soporte\EscenarioPos;

beforeEach(fn () => Arranque::prepararConBase());

it('cambio de cajero sin cerrar la sesion', function () {
    $e = EscenarioPos::crear();
    $b = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey());
    $e->habilitarEnTerminal($b);

    expect($e->activar($b, '135790')->ok)->toBeTrue();

    expect($e->sesionA()->fresh()->estado())->toBe(EstadoSesion::Abierta)
        ->and(TerminalSesion::query()->where('activo', true)->value('user_id'))->toBe($b->getKey())
        ->and(Operacion::query()->where('operacion', 'cambio_cajero')->where('resultado', 'ok')->sole()->actor_id)->toBe($b->getKey())
        ->and(Operacion::query()->where('operacion', 'pin_ok')->sole()->actor_id)->toBe($b->getKey())
        ->and(Operacion::query()->where('operacion', 'cambio_cajero')->sole()->terminal_id)->toBe($e->terminalA()->getKey())
        ->and(Activity::query()->where('description', 'pos.cambio_cajero')->sole()->causer_id)->toBe($b->getKey());
});

it('la operacion queda atribuida al cajero activo y no al duenno de la cookie', function () {
    $e = EscenarioPos::crear();
    $b = $e->usuarioCon(RolCaja::Supervisor, $e->cajaA->getKey());
    $c = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey());
    $e->habilitarEnTerminal($b);
    $e->activar($b, '135790');

    $e->como($e->cajeroA, fn () => $e->enTerminal($e->terminalA(), fn () => $e->ejecutar(
        HabilitarCajero::para($e->sesionA(), $c, (string) Str::ulid())
    )));

    expect(CajeroHabilitado::query()->where('user_id', $c->getKey())->value('habilitado_por'))->toBe($b->getKey())
        ->and(Operacion::query()->where('operacion', 'habilitar_cajero')->orderByDesc('secuencia')->value('actor_id'))->toBe($b->getKey())
        ->and(Operacion::query()->where('operacion', 'habilitar_cajero')->orderByDesc('secuencia')->value('terminal_id'))->toBe($e->terminalA()->getKey());
});

it('la actividad de caja tiene como causer al cajero activo y no al usuario web', function () {
    $e = EscenarioPos::crear();
    $b = $e->usuarioCon(RolCaja::Supervisor, $e->cajaA->getKey());
    Asignacion::query()->create(['caja_id' => $e->cajaB->getKey(), 'user_id' => $b->getKey(), 'rol' => RolCaja::Cajero, 'vigente_desde' => now()->subDay(), 'otorgada_por' => $e->adminA->getKey()]);
    $e->habilitarEnTerminal($b);
    $e->activar($b, '135790');
    $antes = (int) Activity::query()->max('id');

    $e->como($e->cajeroA, fn () => $e->enTerminal($e->terminalA(), fn () => $e->ejecutar(
        OperacionDePrueba::sobreA($e, requiereHabilitado: true, abrirCaja: $e->cajaB->getKey())
    )));

    $deCaja = Activity::query()->where('id', '>', $antes)->where('description', 'not like', 'pos.%')->get();
    expect(SesionCaja::query()->where('caja', $e->cajaB->getKey())->sole()->abierta_por)->toBe((string) $b->getKey())
        ->and($deCaja)->not->toBeEmpty()
        ->and($deCaja->pluck('causer_id')->unique()->values()->all())->toBe([$b->getKey()])
        ->and($deCaja->pluck('causer_id')->contains($e->cajeroA->getKey()))->toBeFalse();
});

it('fuera del ejecutor el cajero activo del terminal no autoriza nada', function () {
    $e = EscenarioPos::crear();
    $b = $e->usuarioCon(RolCaja::Supervisor, $e->cajaA->getKey());
    $e->habilitarEnTerminal($b);
    $e->activar($b, '135790');

    $e->como($e->cajeroA, fn () => $e->enTerminal($e->terminalA(), function () use ($e, $b) {
        foreach (['pos.vender', 'pos.autorizar', 'caja.abrir', 'caja.cobrar'] as $h) {
            expect(Gate::forUser($b)->allows($h, $e->cajaA->getKey()))->toBeFalse($h)
                ->and(Gate::allows($h, $e->cajaA->getKey()))->toBeFalse($h)
                ->and(app(AutorizaCaja::class)->puede((string) $b->getKey(), $h, $e->cajaA->getKey()))->toBeFalse($h);
        }
    }));
});

it('en el terminal el actor de caja y el causer son el cajero activo', function () {
    $e = EscenarioPos::crear();
    $b = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey());
    $e->habilitarEnTerminal($b);
    $e->activar($b, '135790');

    $r = $e->como($e->cajeroA, fn () => $e->enTerminal($e->terminalA(), fn () => $e->ejecutar(
        OperacionDePrueba::sobreA($e, requiereHabilitado: true)
    )));

    expect($r->datos['actor_id'])->toBe($b->getKey())
        ->and(Operacion::query()->where('operacion', 'prueba')->sole()->actor_id)->toBe($b->getKey())
        ->and(Activity::query()->where('description', 'pos.prueba')->sole()->causer_id)->toBe($b->getKey());
});

it('solo el titular: un supervisor habilitado y activo recibe 403 en una operacion soloTitular', function () {
    $e = EscenarioPos::crear();
    $b = $e->usuarioCon(RolCaja::Supervisor, $e->cajaA->getKey());
    $e->habilitarEnTerminal($b);
    $e->activar($b, '135790');

    expect(fn () => $e->como($e->cajeroA, fn () => $e->enTerminal($e->terminalA(), fn () => $e->ejecutar(
        OperacionDePrueba::sobreA($e, soloTitular: true)
    ))))->toThrow(AuthorizationException::class);
});

it('cinco fallos bloquean y un supervisor desbloquea', function () {
    $e = EscenarioPos::crear();
    $b = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey());
    $e->habilitarEnTerminal($b);

    foreach (range(1, 5) as $_) {
        expect(fn () => $e->activar($b, '000000'))->toThrow(ReglaDePosIncumplida::class);
    }
    // con PIN errado el actor es el dueño del terminal (cajeroA), no el cajero que no quedó probado
    expect(Operacion::query()->where('operacion', 'pin_fallido')->pluck('actor_id')->unique()->values()->all())->toBe([$e->cajeroA->getKey()])
        ->and(Operacion::query()->where('operacion', 'cambio_cajero')->where('resultado', 'rechazada')->pluck('actor_id')->unique()->values()->all())->toBe([$e->cajeroA->getKey()])
        ->and(Operacion::query()->where('operacion', 'pin_fallido')->pluck('terminal_id')->unique()->values()->all())->toBe([$e->terminalA()->getKey()]);
    expect(fn () => $e->activar($b, '135790'))->toThrow(PinBloqueado::class); // bloqueado aunque el PIN sea correcto
    expect(Operacion::query()->where('operacion', 'pin_bloqueado')->count())->toBe(1)
        ->and(TerminalSesion::query()->where('activo', true)->value('user_id'))->toBe($e->cajeroA->getKey());

    $e->como($e->supervisorA, fn () => $e->ejecutar(DesbloquearPin::para($b, $e->terminalA(), (string) Str::ulid())));
    expect($e->activar($b, '135790')->ok)->toBeTrue()
        ->and(Operacion::query()->where('operacion', 'pin_desbloqueado')->where('resultado', 'ok')->count())->toBe(1);
});

it('el pin nunca queda en logs ni en la bitacora', function () {
    Log::spy();
    $e = EscenarioPos::crear();
    $b = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey());
    $e->habilitarEnTerminal($b);

    try {
        $e->activar($b, '864201');
    } catch (ReglaDePosIncumplida) {
    }

    $bitacora = Operacion::query()->get()->toJson().Activity::query()->get()->toJson();
    expect($bitacora)->not->toContain('864201')->not->toContain('$argon2id$');
    Log::shouldNotHaveReceived('info', fn ($m, $c = []) => str_contains($m.json_encode($c), '864201'));
});

it('sin asignacion no se activa con pin', function () {
    $e = EscenarioPos::crear();
    $sin = $e->usuarioSinAsignacion();

    expect(fn () => $e->activar($sin, '135790'))->toThrow(AuthorizationException::class);
    expect(TerminalSesion::query()->where('activo', true)->value('user_id'))->toBe($e->cajeroA->getKey());
});

it('sin login mfa previo en el terminal no se activa con pin', function () {
    $e = EscenarioPos::crear();
    $c = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey()); // asignado, pero nunca entró en este terminal
    $e->como($e->cajeroA, fn () => $e->ejecutar(HabilitarCajero::para($e->sesionA(), $c, (string) Str::ulid())));

    expect(fn () => $e->activar($c, '135790'))->toThrow(AuthorizationException::class);
});

// D14 en POS-1: solo la vigencia de 1 h de la entrada del terminal (pos_terminal_sesiones.vence_en).
it('la entrada vence a la hora sin reautenticar', function () {
    $e = EscenarioPos::crear();
    $b = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey());
    $e->habilitarEnTerminal($b);

    $this->travel(61)->minutes();
    expect(fn () => $e->activar($b, '135790'))->toThrow(AuthorizationException::class);
});

it('el terminal se bloquea a los dos minutos sin uso y un terminal revocado no opera', function () {
    $e = EscenarioPos::crear();
    $op = fn () => OperacionDePrueba::sobreA($e, requiereHabilitado: true);
    $enA = fn (Closure $f) => $e->como($e->cajeroA, fn () => $e->enTerminal($e->terminalA(), $f));

    $this->travel(3)->minutes();
    expect(fn () => $enA(fn () => $e->ejecutar($op())))->toThrow(AuthenticationException::class);

    $e->activar($e->cajeroA, '135790'); // reactiva con PIN tras la inactividad
    expect($enA(fn () => $e->ejecutar($op()))->ok)->toBeTrue();

    app(Mostrador::class)->revocarTerminal($e->terminalA(), $e->adminA);
    expect(fn () => $enA(fn () => $e->ejecutar($op())))->toThrow(AuthenticationException::class);
    expect(fn () => $e->activar($e->cajeroA, '135790'))->toThrow(AuthenticationException::class);
});

it('el pin del cajero activo no autoriza sus propias operaciones', function () {
    $e = EscenarioPos::crear();
    $sup = $e->supervisorA;
    $e->habilitarEnTerminal($sup);
    $e->activar($sup, '246810');

    expect(fn () => $e->como($e->cajeroA, fn () => $e->enTerminal($e->terminalA(), fn () => $e->ejecutar(
        OtorgarAutorizacion::para('descuento', null, 900, solicitante: $sup, autorizador: $sup, pin: '246810', sesion: $e->sesionA())
    ))))->toThrow(AutorizacionPropia::class);
});

it('el terminal lo registra un administrador de la caja, se reconoce por su secreto y nunca lo guarda en claro', function () {
    $e = EscenarioPos::crear();
    $m = app(Mostrador::class);

    expect(fn () => $m->registrarTerminal($e->cajaA, 'Mostrador 2', $e->cajeroA))
        ->toThrow(AuthorizationException::class, 'Solo un administrador de la caja registra terminales');
    expect($m->terminalPorSecreto($e->secretoTerminalA())?->getKey())->toBe($e->terminalA()->getKey())
        ->and($m->terminalPorSecreto('otro-secreto'))->toBeNull()
        ->and($e->terminalA()->fresh()->getRawOriginal('token_hash'))->toBe(hash('sha256', $e->secretoTerminalA()))
        ->and(Operacion::query()->where('operacion', 'registrar_terminal')->where('resultado', 'ok')->count())->toBe(1);
});
```

### Pasos

1. Rojo: `bash $S/verificar.sh pos-1 7 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-1 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/MostradorCompartidoTest.php'`
2. Implementar.
3. Verde: `bash $S/verificar.sh pos-1 7 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-1 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/MostradorCompartidoTest.php tests/Generador/Modulos/Pos/AutorizacionTest.php tests/Generador/Modulos/Pos/SesionYHabilitacionTest.php'`
4. Contrato completo: `bash $S/verificar.sh pos-1 7 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-1 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/OperacionesDeCajaContratoTest.php'`
5. Commit: `feat(pos): mostrador compartido con cajero activo validado por el servidor, PIN por terminal y desbloqueo`.

**Criterios:** el contrato corre sus casos sobre las seis operaciones de POS-1 y ninguna queda fuera de
`RegistroDeOperaciones`.

## Verificación final

En el Xeon solo corren los tests del módulo, `pint` acotado y los dos escáneres estáticos. PHPStan completo y la suite
entera los corre el CI del PR en GitHub Actions (`pint --test`, `phpstan analyse`, `pest` sobre MariaDB).

El constructor corre cada una con `bash $S/verificar.sh pos-1 final '<comando>'`, en este orden y en verde:

1. `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-1 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos`
2. `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-1 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Comun tests/Generador/Modulos/Caja`
3. `./vendor/bin/pint --test presets/modulos/pos tests/Generador/Modulos/Pos`
4. `~/bin/carga-segura pos-1 -- red-team-fuzzer .`
5. `~/bin/carga-segura pos-1 -- universal-pattern-detector --with-semgrep .`

Después, el **arquitecto** (el constructor nunca hace push) empuja `feature/pos-1`, abre el PR a `develop` en
`buguenocesar92/hefesto-scaffold` y registra la evidencia del CI con el comando remoto nuevo:

6. `bash $S/verificar.sh pos-1 final 'gh pr checks P -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks P -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"'`
   - P = número del PR. Se corre con el HEAD empujado y con los checks ya registrados. Rojo solo con los checks
     terminados.
   - Las comillas internas son dobles porque el comando entero va entre simples. El `!` va sobre `printf`: si `gh`
     falla, la asignación sale distinta de 0 y la cadena no da verde.
   - Pide todos los checks en `pass` o `skipping` y `headRefOid` igual al HEAD local.

Si el CI falla en un test que ya fallaba en la base del PR sin este cambio, se demuestra con el run de esa base y se
anota; no se arregla aquí. La concurrencia real de `lockForUpdate` y el trigger de Postgres los ejercita el CI.

## Revisión

- **Mientras Opus esté sin cuota (hasta el 6-dic 13:00):** revisan Codex, Gemini o Copilot (cuenta Hefesto), nunca
  sonnet como revisor final. POS es zona sensible (pagos, permisos, migraciones): su APROBADO queda **PROVISIONAL**
  hasta confirmarlo con Opus el 6-dic. Codex y Copilot no se confirman entre sí. Las comprobaciones inline de buckets
  van con `command grep` o `bash -c`.
- Con Opus disponible: `CLAUDE_ARQUITECTO_MODEL=opus CLAUDE_REVISOR_MODEL=opus` antes de cada `revisar` o `confirmar`.
- Los constructores se lanzan con `BASH_DEFAULT_TIMEOUT_MS=3600000 BASH_MAX_TIMEOUT_MS=3600000`. Un constructor solo
  se corta si no hay un `verificar.sh` vivo. Antes de relanzarlo, todos los inicios de bloque deben tener su fin; si no,
  se va directo a r2.
- `ARQ_REPLAN_AUTO=0` (zona sensible). Antes de revisar: `cmp` del plan sellado contra el del repo y diff contra git.
- Al pedir el merge, confirmar que el log del paso final 6 muestra la lista de checks y no una salida vacía.

## Fuera de alcance

- Rutas, controladores, middleware de la cookie de terminal, Inertia y las versiones HTTP de A.2b, A.3 y A.5. Son de
  POS-2 (ventas), POS-8 (backoffice) y POS-9 (terminal), y quedan en `PENDIENTES_RUTAS` y `PENDIENTES_SIN_DETECTOR`
  con su carril. Con ellas van el throttle de PIN por ruta y el `423` de `PinBloqueado`.
- D14: el tope de 8 h de la sesión web y la reautenticación con guard y rutas (POS-9). Aquí solo la vigencia de 1 h de
  la entrada del terminal.
- `RegistrarVenta`, `AnularVenta`, `RegistrarMovimientoManual`, `SolicitarCierre`, `CerrarSesion` y
  `CerrarConDiferencia`, y las 12 transiciones (POS-2, POS-3 y POS-4). También `Venta`, `Espera` y los demás modelos
  transaccionales.
- `EscenarioPos` con artículos, cliente y `venta()`: llegan con POS-2.
- El usuario técnico `importado` y su prueba (POS-7).
- El ancla de la bitácora: la tabla `pos_bitacora_anclas`, `EscritorDeBitacora` y `verificarConAncla` son de #210. Aquí
  solo se usan.
- `pos:verificar-bitacora` programado y la retención y seudonimización de 6 años (D11): POS-10.
- La autoautorización (§14-D7 = false, regla de César del 1-dic): quien autoriza nunca es quien solicita, sin
  configuración que lo cambie.
- La plantilla `TenantRole` de U2 (PC-11): aquí solo el enchufe `HabilidadesDeTenant`.
- Copiar los tests a `tests/Feature/Modulos/Pos/`: cuando exista la instalación del módulo.
- Cambios en `comun`, `caja`, `packages/`, `schemas/`, `phpstan.neon`, `.github/`, `CadenaDeBitacora.php` o el repo
  `hefesto-pos`. Corregir el causer de las actividades de `caja` (Diagnóstico 4) se reporta a dev-a3.

## Crítica antes de sellar

PLAN_LISTO
