# Plan r8-asistente-ia-superficies — el asistente sirve a cualquier guard (decisión de César 29-nov)

Repo hefesto-scaffold (Hefesto) · worktree `~/ai-worktrees/hefesto-r8-asistente-ia` · rama
`feature/r8-asistente-ia-spec` (sobre 96337b3; carriles `r8-asistente-ia` y `r8-pg-having` aprobados).
Spec: `docs/superpowers/specs/2026-11-29-r8-asistente-negocio-ia-design.md`, sección «Superficies (decisión 29-nov)».

Decisión: el dueño del negocio entra por la app pública Inertia (guard de cliente con modelo propio), el staff por
Filament (guard `web`) y las integraciones por la API Sanctum. Los tres llaman al MISMO dominio `app/Asistente`.

Reglas del constructor: TDD. Los tests de aceptación **ya están escritos y commiteados** por el arquitecto
(`tests/Feature/Asistente/ActorDeCualquierGuardTest.php`, `tests/Fixtures/Asistente/ClienteDePrueba.php`,
`tests/Fixtures/Asistente/InquilinosPorActor.php`, y `InquilinosFijos.php` ya adaptado): **no se modifican**, ni
ellos ni `apoyo.php` ni los demás tests de `tests/Feature/Asistente/`. Si un test parece imposible, escribir
`bloqueo.md` con el motivo exacto en vez de cambiarlo. Commit local por tarea con
`git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas>` (español, sin atribución a IA).
Nunca push/PR. No leer `.env`. Ninguna llamada real a un LLM ni a la red. No agregar dependencias de Composer.
Nombres en español como el resto de `app/Asistente`. `./vendor/bin/pint` antes de cada commit. No tocar nada de
`~/.claude/skills/` ni los scripts de revisión.

```bash
V=~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh
P='php -d memory_limit=1G ./vendor/bin/pest'
```

## Diagnóstico

- `app/Asistente/Contratos/ResuelveInquilino.php:25` — `para(User $usuario)`: el contrato de inquilino exige el
  modelo de staff. Una cuenta de cliente (U7: modelo `Customer`, guard propio) no puede resolverse.
- `app/Asistente/InquilinoDeConfiguracion.php:21` — misma firma.
- `app/Asistente/FabricaDeAmbito.php:27,48` — `para(User $usuario)` y `new Ambito($inquilino, $usuario->id, …)`:
  el ámbito identifica a la persona solo por id.
- `app/Asistente/Ambito.php:22-26` — no guarda el tipo del actor.
- `app/Asistente/Asistente.php:59,158,175,251,278` — `preguntar`, `encolar`, `respuestaPendiente`,
  `consumirTopes`, `auditar` tipados con `User`.
- `app/Asistente/Asistente.php:256` — clave del tope `asistente:usuario:{id}`: un cliente y un staff con el mismo
  id comparten tope diario (uno le agota las preguntas al otro).
- `app/Asistente/Asistente.php:301-304` y `app/Asistente/Jobs/ResponderPregunta.php:55-58` — clave de caché
  `asistente:respuesta:{id}:{clave}`: con la misma clave, un cliente con el id de un staff lee su respuesta (datos
  de otro negocio). Hoy no es explotable (un solo guard); lo sería al llegar el guard de cliente.
- `app/Asistente/Jobs/ResponderPregunta.php:36-44` — el job lleva `int $usuarioId` y hace `User::findOrFail`:
  una pregunta de un cliente se respondería como el staff del mismo id.
- `app/Asistente/Asistente.php:175-180` — la respuesta encolada sale como arreglo suelto (`?array`): no hay un
  contrato estable para Inertia ni para la API.
- No hay lógica en Filament, Livewire ni controladores, ni rutas del asistente (`git diff a62d497..HEAD --stat`):
  nada que mover. El inquilino ya sale del servidor.
- Rojo confirmado por el arquitecto (29-nov): `$P tests/Feature/Asistente/ActorDeCualquierGuardTest.php` →
  `Tests: 11 failed` (`Class "App\Asistente\Actor" not found`, etc.). `AmbitoTest` sigue verde con el fixture adaptado.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es ensanchar tipos (de `User` a las interfaces
  `Authenticatable`/`Authorizable` de Laravel) y dar forma de valor inmutable a dos datos que hoy son un `int` y un
  arreglo sueltos (`Actor`, `EstadoDeRespuesta`). Un objeto de valor no es un patrón del catálogo, y el Strategy que
  ya existe (`ResuelveInquilino`, del plan `r8-asistente-ia`) no cambia. No se agrega una clase Action por caso de
  uso (los métodos del orquestador ya lo son) ni un adaptador de U7 (U7 no existe en develop).

## Tarea 1 — Actor de cualquier guard: identidad, ámbito, topes y auditoría

Archivos:
- **Nuevo** `app/Asistente/Actor.php`: `final readonly class Actor` con `public string $tipo`,
  `public int|string $id`; `public static function de(Authenticatable $persona): self` (tipo =
  `$persona->getMorphClass()` si es `Illuminate\Database\Eloquent\Model`, si no `$persona::class`; id =
  `getAuthIdentifier()`, que debe ser `int|string`; otro tipo → `AccesoDenegado`); `public function clave(): string`
  → `"{$tipo}:{$id}"`.
- `app/Asistente/Contratos/ResuelveInquilino.php` e `InquilinoDeConfiguracion.php`:
  `para(\Illuminate\Contracts\Auth\Authenticatable $persona): ?string`. Docblocks al día (ya no «usuario» de staff).
- `app/Asistente/Ambito.php`: `public int|string $usuarioId` y cuarto parámetro
  `public string $tipoDeActor = 'usuario'` (los tests existentes construyen `new Ambito('neg-a', 1, [...])` con tres
  argumentos: deben seguir funcionando); método `claveDeActor(): string` → `"{$tipoDeActor}:{$usuarioId}"`.
- `app/Asistente/FabricaDeAmbito.php`: `para(Authenticatable&Authorizable $persona): Ambito`
  (`Illuminate\Contracts\Auth\Access\Authorizable`); arma el ámbito con `Actor::de($persona)`.
- `app/Asistente/Asistente.php`: `preguntar(Authenticatable&Authorizable $persona, string $pregunta)`; el tope por
  persona usa `"asistente:actor:{$ambito->claveDeActor()}"`; `auditar` hace `causedBy` solo si la persona es
  `Model` (PHPStan nivel 8) y conserva las mismas propiedades.
- Ningún archivo de `app/Asistente/` puede seguir importando `App\Models\User`.

Tests de aceptación (ya escritos, en `tests/Feature/Asistente/ActorDeCualquierGuardTest.php`): «el actor se
identifica por tipo e id…», «arma el ámbito de una cuenta de cliente…», «la cuenta de cliente pregunta por su
negocio y la auditoría la nombra…», «el tope diario de un staff no se lo gasta un cliente con el mismo id».

Verificación:
```bash
bash $V r8-asistente-ia-superficies 1 --rojo "$P tests/Feature/Asistente/ActorDeCualquierGuardTest.php"
bash $V r8-asistente-ia-superficies 1 "$P tests/Feature/Asistente/ActorDeCualquierGuardTest.php --filter='el actor se identifica|arma el ámbito de una cuenta|la auditoría la nombra|el tope diario de un staff'"
bash $V r8-asistente-ia-superficies 1 "$P tests/Feature/Asistente/AmbitoTest.php tests/Feature/Asistente/AsistenteRespuestaTest.php tests/Feature/Asistente/AsistenteJailbreakTest.php tests/Feature/Asistente/FuenteYCatalogoTest.php tests/Feature/Asistente/HerramientasDeNegocioTest.php"
```
Esperado: rojo con 11 fallos; después los 4 filtrados en verde y los tests previos sin un fallo.

## Tarea 2 — Cola y respuesta por actor, con lista de tipos permitidos

Archivos:
- `config/asistente.php`: clave nueva `'actores' => [\App\Models\User::class]` con su comentario (qué modelos
  pueden preguntar por la cola; un sistema con cuentas de cliente agrega el suyo). No es variable de entorno.
- `app/Asistente/Jobs/ResponderPregunta.php`: constructor
  `(string $tipoDeActor, int|string $actorId, string $pregunta, string $clave)`. `handle()`:
  1. resuelve la clase con `Relation::getMorphedModel($tipoDeActor) ?? $tipoDeActor`;
  2. si la clase **no está** en `config('asistente.actores')`, o no es un `Model` que implemente `Authenticatable`
     y `Authorizable`, o la fila no existe → guarda `['error' => 'AccesoDenegado']` en la caché y termina **sin**
     llamar al asistente ni al proveedor (nunca instanciar una clase que venga del payload sin pasar por la lista);
  3. si no, pregunta y guarda como hoy (`toArray()` o `['error' => class_basename($e)]`).
  La clave de caché es `"asistente:respuesta:{$tipoDeActor}:{$actorId}:{$clave}"`. Sigue `ShouldBeEncrypted`.
- `app/Asistente/Asistente.php`: `encolar(Authenticatable&Authorizable $persona, …)` despacha con
  `Actor::de($persona)`; `respuestaPendiente(Authenticatable $persona, string $clave)` lee con la misma clave por
  actor. Una sola función privada arma la clave (que el job y el orquestador no puedan divergir: p. ej. método
  estático público en el job que usa el orquestador).

Tests de aceptación (ya escritos): «la respuesta encolada de un staff no la lee un cliente con el mismo id y la
misma clave», «la pregunta encolada por una cuenta de cliente se responde con su negocio», «la cola no rehidrata
un tipo de actor que el despliegue no declaró», «de fábrica el único actor declarado es el modelo de staff».

Verificación:
```bash
bash $V r8-asistente-ia-superficies 2 "$P tests/Feature/Asistente/ActorDeCualquierGuardTest.php --filter='la respuesta encolada de un staff|la pregunta encolada por una cuenta|la cola no rehidrata|de fábrica el único actor'"
bash $V r8-asistente-ia-superficies 2 "$P tests/Feature/Asistente/AsistenteRespuestaTest.php tests/Feature/ConfiguracionPresenteTest.php tests/Feature/EnvExampleCompletoTest.php"
```
Esperado: 0 failed en ambos.

## Tarea 3 — Contrato de salida para Inertia y la API, y frontera del dominio

Archivos:
- **Nuevo** `app/Asistente/EstadoDeRespuesta.php`: `final readonly class` con `public string $estado`
  (`'pendiente'|'lista'|'error'`), `public ?string $texto`, `/** @var list<string> */ public array $citas`,
  `public bool $encontrado`, `public ?string $error`; constructores con nombre `pendiente()`, `lista(Respuesta)`,
  `error(string $codigo)`; `toArray()` con las claves en este orden exacto: `estado, texto, citas, encontrado, error`.
- `app/Asistente/Asistente.php`: `estadoDe(Authenticatable $persona, string $clave): EstadoDeRespuesta` sobre lo
  que hay en caché: nada (o clave de otro actor) → `pendiente`; `['error' => X]` → `error(X)`; si no → `lista`.
  `respuestaPendiente()` se conserva (lo usa un test previo).
- Frontera: ningún archivo de `app/Asistente/` importa `App\Models\User`, `App\Http\`, Filament, Livewire,
  Inertia, `Illuminate\Http\`, Sanctum, ni llama a `request(`, `auth(`, `Auth::`, `session(` (el test lo recorre
  ignorando comentarios).

Tests de aceptación (ya escritos): «el estado de una respuesta viaja como contrato…», «un error de la pregunta
encolada viaja como código…», «el dominio del asistente no conoce ninguna superficie ni el modelo de staff».

Verificación:
```bash
bash $V r8-asistente-ia-superficies 3 "$P tests/Feature/Asistente/ActorDeCualquierGuardTest.php"
```
Esperado: `Tests: 11 passed`.

## Verificación final

```bash
bash $V r8-asistente-ia-superficies final "$P tests/Feature/Asistente"
bash $V r8-asistente-ia-superficies final "$P tests/Feature/EnvExampleCompletoTest.php tests/Feature/ConfiguracionPresenteTest.php tests/Feature/PoliticaDeSpatieTest.php"
bash $V r8-asistente-ia-superficies final "~/bin/carga-segura r8s-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress"
bash $V r8-asistente-ia-superficies final "./vendor/bin/pint --test app config tests/Feature/Asistente tests/Fixtures/Asistente"
bash $V r8-asistente-ia-superficies final "red-team-fuzzer ."
bash $V r8-asistente-ia-superficies final "universal-pattern-detector --with-semgrep ."
```
Todos exit 0. Si un escáner sale 1, corregir el hallazgo alto (no silenciarlo). No correr la suite completa.

Además: una línea en `CHANGELOG.md` (sección sin publicar, junto a la de R8) diciendo que el asistente acepta
cualquier guard y que la cola exige declarar el modelo en `asistente.actores`.

## Fuera de alcance

- Rutas, controladores, páginas Inertia, endpoints de la API y recursos Filament del asistente (esperan a U7 y a
  la parada de pantallas con César).
- El guard de cliente, el modelo `Customer`, `ResolvesTenant` y su adaptador (son de U7, otra sesión).
- Sembrar permisos `asistente.*` para otro guard; agregar `spatie/laravel-data` o cualquier dependencia.
- Cambiar herramientas, fuentes, prompt, seudonimizador o proveedor. Push/PR/merge.

PLAN_LISTO
