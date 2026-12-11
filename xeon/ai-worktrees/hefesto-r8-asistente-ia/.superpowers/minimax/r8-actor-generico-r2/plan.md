# Plan r8-actor-generico-r2 (rehace r8-actor-generico) — anexo: autorizar el actor de cualquier guard en el asistente

Repo hefesto-scaffold (Hefesto) · worktree `~/ai-worktrees/hefesto-r8-asistente-ia` · rama
`feature/r8-asistente-ia-spec`. Anexo de los planes `r8-asistente-ia` (sellado 29-nov, base c056a2a) y
`r8-asistente-ia-superficies` (sellado y APROBADO 29-nov). Spec: `docs/superpowers/specs/2026-11-29-r8-asistente-negocio-ia-design.md`,
sección «Superficies (decisión 29-nov)».

## Por qué r2

El `verificacion.txt` de `r8-actor-generico` quedó con dos `inicio` sin `fin` (líneas 1 y 14): el constructor
relanzó cada comando con el anterior todavía abierto. Por regla, el slug se rehace con uno nuevo sin tocar el archivo
viejo. La Tarea 1 ya está hecha en el commit `03fd9c5a`. La base de revisión es `bd58727d`, la misma del slug viejo,
para que la revisión vea ese commit. **Crítica del plan omitida (`ARQ_CRITICA_PLAN=0`):** el contenido es idéntico al
plan sellado de `r8-actor-generico`; solo cambian el slug y los comandos de verificación (carga-segura, y lo pesado
pasa al CI del PR).

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Antecedente

- **Decisión de César (29-nov):** el dueño del negocio entra por la app pública **Inertia con guard propio** (modelo
  de cliente, no `App\Models\User`); el staff por Filament (guard `web`); las integraciones por la API. Los tres
  llaman al mismo dominio `app/Asistente`. Por eso el asistente **no puede depender** de `App\Models\User`.
- Esa decisión se construyó en el carril `r8-asistente-ia-superficies` (commits efd6c3e plan + tests del arquitecto,
  bad39d2, 9e2a39d, 7c6e670, c3f69ae), revisado y APROBADO el 29-nov.
- La revisión cruzada de Copilot del 1-dic sobre `r8-asistente-ia` (`.superpowers/minimax/r8-asistente-ia/revision-3.md`)
  comparó el diff acumulado `c056a2a..4815e50` contra el plan original, que fija `para(User $usuario)` y prohíbe
  modificar fixtures, y pidió volver al contrato `User`. **No se vuelve atrás**: eso deshace la decisión de César.
  Este anexo deja por escrito, en un plan sellado propio, la autorización formal de esa expansión y de los fixtures.

Reglas del constructor: TDD. El único archivo que escribe el constructor es el test de aceptación de la Tarea 1,
**copiado literal** del bloque de abajo (no se cambia para que pase). **No se toca nada de `app/`, `config/`,
`database/`, `tests/Fixtures/` ni los demás tests** (incluido `PoliciesCubrenTodoTest` y su conteo). Commit local con
`git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <ruta>` (español, sin atribución a IA ni
`Co-Authored-By`). Nunca push/PR/stash. No leer `.env`. Ninguna llamada a un LLM ni a la red. No subir
`CARGA_MAX_*` ni ninguna variable de cupo de `carga-segura`. No tocar `~/.claude/skills/` ni los scripts de revisión.

**Regla dev-8a (1-dic), obligatoria en anexos y enmiendas:** prohibido usar `docker` (ni `docker inspect`, `exec`,
`ps`, `logs` ni `compose`) y prohibido inspeccionar contenedores o procesos ajenos (`/proc/*/environ`, `ps e`, etc.);
prohibido leer el entorno o las credenciales de otros (variables, `.env*`, llaves, tokens); prohibido editar a mano
`verificacion.txt` (solo lo escribe `verificar.sh`). El motor de pruebas queda **fijo**: Pest local con SQLite en
memoria, exactamente `$P` tal como está abajo; no se cambia de motor ni de base. Este carril no necesita base de datos
externa; si apareciera esa necesidad, se escribe `bloqueo.md` y la lanza el arquitecto, nunca el constructor.

```bash
V=~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh
P='php -d memory_limit=1G ./vendor/bin/pest'
```

## Diagnóstico (lo que se expandió respecto del plan `r8-asistente-ia`)

- **Contrato de inquilino por persona autenticable:** `app/Asistente/Contratos/ResuelveInquilino.php:28`
  `para(Authenticatable $persona): ?string` (el plan original decía `para(User $usuario)`);
  `app/Asistente/InquilinoDeConfiguracion.php:21` igual.
- **Identidad por tipo + id:** nuevo `app/Asistente/Actor.php:22-55` (`Actor::de()`, `clave()` = `"{tipo}:{id}"`);
  `app/Asistente/Ambito.php:22-27` (`usuarioId` `int|string`, cuarto parámetro `tipoDeActor = 'usuario'`) y
  `:44` `claveDeActor()`; `app/Asistente/FabricaDeAmbito.php:28` `para(Authenticatable&Authorizable $persona)`.
- **Orquestador:** `app/Asistente/Asistente.php:65` `preguntar(Authenticatable&Authorizable …)`, `:164` `encolar(…)`,
  `:183` `respuestaPendiente(Authenticatable …)`, `:199` `estadoDe(Authenticatable …): EstadoDeRespuesta`.
- **Cola:** `app/Asistente/Jobs/ResponderPregunta.php:43-48` constructor
  `(string $tipoDeActor, int|string $actorId, string $pregunta, string $clave)` (el plan original llevaba
  `int $usuarioId` y `User::findOrFail`); `:76-79` `claveDeRespuesta()` compartida con el orquestador;
  `:108-127` rehidrata solo clases de la lista declarada; `config/asistente.php:96-98` clave nueva
  `'actores' => [User::class]` (código, no variable de entorno).
- **Estado de respuesta:** nuevo `app/Asistente/EstadoDeRespuesta.php:18-69` (`pendiente`/`lista`/`error`,
  `toArray()` con claves `estado, texto, citas, encontrado, error`).
- **Fixtures** (el plan original, línea 6, dice «No se modifican … los fixtures»):
  - **Modificado** `tests/Fixtures/Asistente/InquilinosFijos.php:16-19` — de `para(User $usuario)` /
    `$usuario->id` a `para(Authenticatable $persona)` / `getAuthIdentifier()`. Lo cambió el arquitecto en efd6c3e.
  - **Nuevos** `tests/Fixtures/Asistente/ClienteDePrueba.php` (cuenta de otro guard, tabla `clientes_de_prueba`)
    e `InquilinosPorActor.php` (resuelve por `Actor::de()->clave()`), ambos de efd6c3e.
  - **Nuevo** `tests/Fixtures/Asistente/OtraConnectionException.php`: es del carril `asistente-proveedor-conexion`
    (aprobado con su propio plan); este anexo no lo toca ni lo autoriza de nuevo.
- Tests del plan original modificados: `AsistenteJailbreakTest.php:141` y `SeudonimizadorYPromptTest.php:66` ya
  están autorizados en el propio plan sellado `r8-asistente-ia` («Corrección del arquitecto (29-nov)»). Nada que hacer.

### Decisión sobre cada fixture original modificado

- `InquilinosFijos.php`: **se autoriza, no se restaura.** La versión de la base (`para(User $usuario)`) es
  incompatible con el contrato `para(Authenticatable $persona)`: PHP no deja estrechar el tipo de un parámetro en
  una implementación (comprobado por el arquitecto el 1-dic: `PHP Fatal error: Declaration of F::para(U $u): ?string
  must be compatible with R::para(A $p): ?string`). Restaurarlo rompe la carga de la clase y con ella todos los tests
  del asistente que la usan, o obliga a volver a `User`, que es justo lo que la decisión de César prohíbe. El cambio
  conserva la semántica del fixture (id ⇒ inquilino) y la Tarea 1 lo fija con un test.
- No hay otro fixture original modificado. **No hay tarea de restauración.**

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: el anexo no agrega código de producción; solo autoriza lo ya
  construido y lo fija con un test de contrato. El Strategy de `ResuelveInquilino` (plan `r8-asistente-ia`) no cambia.

## Tarea 1 — Test de contrato del actor genérico (ya verde contra el código actual)

Archivo **nuevo** (el único que se escribe): `tests/Feature/Asistente/ContratoDeActorGenericoTest.php`, con este
contenido exacto:

```php
<?php

/*
 * Anexo r8-actor-generico (1-dic). Fija como CONTRATO lo que el carril r8-asistente-ia-superficies construyó por la
 * decisión de César del 29-nov (la app de cliente es Inertia con guard propio): el inquilino se resuelve para
 * cualquier persona autenticable, la cola viaja con tipo e id del actor, la respuesta sale como EstadoDeRespuesta y
 * los fixtures de inquilino cumplen ese contrato. Lo escribió el arquitecto: no se cambia para que pase.
 */

use App\Asistente\Actor;
use App\Asistente\Contratos\ResuelveInquilino;
use App\Asistente\EstadoDeRespuesta;
use App\Asistente\InquilinoDeConfiguracion;
use App\Asistente\Jobs\ResponderPregunta;
use App\Asistente\Respuesta;
use App\Models\User;
use Illuminate\Contracts\Auth\Authenticatable;
use Illuminate\Contracts\Queue\ShouldBeEncrypted;
use Illuminate\Contracts\Queue\ShouldQueue;
use Tests\Fixtures\Asistente\ClienteDePrueba;
use Tests\Fixtures\Asistente\InquilinosFijos;
use Tests\Fixtures\Asistente\InquilinosPorActor;

/** El tipo del primer parámetro de `para()` de una clase de inquilino. */
function tipoDelParametroDeInquilino(string $clase): string
{
    $parametro = (new ReflectionMethod($clase, 'para'))->getParameters()[0];
    $tipo = $parametro->getType();

    return $tipo instanceof ReflectionNamedType ? $tipo->getName() : (string) $tipo;
}

it('el contrato de inquilino recibe a cualquier persona autenticable, no al modelo de staff', function () {
    expect(tipoDelParametroDeInquilino(ResuelveInquilino::class))->toBe(Authenticatable::class)
        ->and(tipoDelParametroDeInquilino(InquilinoDeConfiguracion::class))->toBe(Authenticatable::class)
        ->and((string) (new ReflectionMethod(ResuelveInquilino::class, 'para'))->getReturnType())->toBe('?string');
});

it('los fixtures de inquilino cumplen el contrato por tipo e id y no confunden dos guards con el mismo id', function () {
    $staff = (new User)->forceFill(['id' => 7]);
    $cliente = (new ClienteDePrueba)->forceFill(['id' => 7]);

    $porId = new InquilinosFijos([7 => 'neg-a']);
    $porActor = new InquilinosPorActor([
        Actor::de($staff)->clave() => 'neg-a',
        Actor::de($cliente)->clave() => 'neg-b',
    ]);

    expect($porId)->toBeInstanceOf(ResuelveInquilino::class)
        ->and($porActor)->toBeInstanceOf(ResuelveInquilino::class)
        ->and(tipoDelParametroDeInquilino(InquilinosFijos::class))->toBe(Authenticatable::class)
        ->and(tipoDelParametroDeInquilino(InquilinosPorActor::class))->toBe(Authenticatable::class)
        // El fixture original conserva su semántica: id => inquilino.
        ->and($porId->para($staff))->toBe('neg-a')
        ->and($porId->para((new User)->forceFill(['id' => 8])))->toBeNull()
        // El fixture por actor distingue el guard aunque el id sea el mismo.
        ->and($porActor->para($staff))->toBe('neg-a')
        ->and($porActor->para($cliente))->toBe('neg-b')
        ->and($porActor->para((new ClienteDePrueba)->forceFill(['id' => 8])))->toBeNull();
});

it('la cola viaja con el tipo y el id del actor, va cifrada y la clave de la respuesta lleva los dos', function () {
    $parametros = array_map(
        fn (ReflectionParameter $p): string => $p->getName(),
        (new ReflectionMethod(ResponderPregunta::class, '__construct'))->getParameters(),
    );

    expect($parametros)->toBe(['tipoDeActor', 'actorId', 'pregunta', 'clave'])
        ->and(is_subclass_of(ResponderPregunta::class, ShouldQueue::class))->toBeTrue()
        ->and(is_subclass_of(ResponderPregunta::class, ShouldBeEncrypted::class))->toBeTrue()
        ->and(ResponderPregunta::claveDeRespuesta('cliente', 7, 'abc'))->toBe('asistente:respuesta:cliente:7:abc')
        ->and(ResponderPregunta::claveDeRespuesta('cliente', 7, 'abc'))
        ->not->toBe(ResponderPregunta::claveDeRespuesta('usuario', 7, 'abc'));
});

it('el estado de la respuesta tiene tres formas fijas y el error viaja solo como código', function () {
    $claves = ['estado', 'texto', 'citas', 'encontrado', 'error'];

    $pendiente = EstadoDeRespuesta::pendiente()->toArray();
    $lista = EstadoDeRespuesta::lista(new Respuesta('Vendiste 10 [[periodo:x]].', ['periodo:x'], true))->toArray();
    $error = EstadoDeRespuesta::error('PreguntaInvalida')->toArray();

    expect(array_keys($pendiente))->toBe($claves)
        ->and(array_keys($lista))->toBe($claves)
        ->and(array_keys($error))->toBe($claves)
        ->and($pendiente)->toBe(['estado' => 'pendiente', 'texto' => null, 'citas' => [], 'encontrado' => false, 'error' => null])
        ->and($lista)->toBe(['estado' => 'lista', 'texto' => 'Vendiste 10 [[periodo:x]].', 'citas' => ['periodo:x'], 'encontrado' => true, 'error' => null])
        ->and($error)->toBe(['estado' => 'error', 'texto' => null, 'citas' => [], 'encontrado' => false, 'error' => 'PreguntaInvalida']);
});
```

Es un test que fija comportamiento ya construido: **no hay rojo**. Pasa contra el código actual (el arquitecto lo
corrió el 1-dic: exit 0, `4 warnings (23 assertions)`; el aviso es el ambiental de toda la suite del asistente en
este worktree sin `.env`, igual que en `r8-asistente-ia-superficies`). Si no pasa, no se toca `app/` ni el test: se escribe `bloqueo.md` con la salida.

Verificación:
```bash
bash $V r8-actor-generico-r2 1 "~/bin/carga-segura r8r2-t1 -- $P tests/Feature/Asistente/ContratoDeActorGenericoTest.php"
bash $V r8-actor-generico-r2 1 "~/bin/carga-segura r8r2-t1b -- $P tests/Feature/Asistente/ActorDeCualquierGuardTest.php tests/Feature/Asistente/AmbitoTest.php"
```
Esperado: exit 0 en ambos (4 tests sin fallos en el primero —avisos ambientales permitidos—; 0 fallos en el segundo).

## Verificación final

```bash
bash $V r8-actor-generico-r2 final "~/bin/carga-segura r8r2-asis -- $P tests/Feature/Asistente"
bash $V r8-actor-generico-r2 final "./vendor/bin/pint --test tests/Feature/Asistente/ContratoDeActorGenericoTest.php"
bash $V r8-actor-generico-r2 final "red-team-fuzzer ."
bash $V r8-actor-generico-r2 final "universal-pattern-detector --with-semgrep ."
```
Todos exit 0. PHPStan completo y la suite completa los verifica el CI del PR, con el comando literal de «Evidencia
remota» del brief de dev-8c, registrado como `final`. No correr la suite completa ni PHPStan completo en el Xeon.

## Fuera de alcance

- Volver al contrato `User`, quitar `Actor`, `EstadoDeRespuesta`, `asistente.actores` o el soporte multi-guard.
- Restaurar `InquilinosFijos.php` (ver la decisión arriba) o tocar cualquier otro fixture, test existente o `apoyo.php`.
- Re-sellar o editar el plan de `r8-asistente-ia` o de `r8-asistente-ia-superficies`.
- Cambiar `PoliciesCubrenTodoTest` o su conteo.
- Rutas, controladores, páginas Inertia, API y recursos Filament del asistente; el guard de cliente y su modelo (U7).
- Push, PR, merge.

PLAN_LISTO
