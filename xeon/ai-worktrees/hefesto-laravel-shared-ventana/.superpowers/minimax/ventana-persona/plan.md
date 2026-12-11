# ventana-persona: la frontera de la persona queda documentada y fijada con tests

Repo `hefesto-laravel-shared`, rama `bugfix/claude-ventana-anonimizacion` (PR #20). **Base: `1073ef9`**. Esta es la ronda
de corrección de la revisión final, que pidió CAMBIOS (`.superpowers/minimax/ventana-anonimizacion/revision-codex.md`,
objeción 1). **Zona sensible:** privacidad (Ley 21.719). Construye sonnet. La revisión final la hace otro proveedor
sobre `6026f8f..HEAD`.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Datos de cliente: no

## Diagnóstico

**La objeción de la revisión.** En `src/Privacidad/Bitacora.php:351`, las tablas del módulo solo truncan filas con
`created_at < ventana`. La llamada de la persona (`:385-391`) filtra solo por clave, así que una persona creada dentro
de la ventana también recibe el UPDATE de truncado. La revisión pide aplicar ese filtro «o una guarda equivalente», y
agregar regresión.

**Por qué no se copia el filtro de las tablas.** La versión 1 de este plan lo intentaba, y la crítica (`critica-plan.md`,
objeción 1) mostró que eso empeora la privacidad:

- En las tablas, el filtro existe para que una fila nacida dentro de la anonimización **no reciba el ref**. La persona no
  recibe ref nunca, así que esa razón no aplica a ella.
- Hoy, la persona creada dentro de la ventana se trunca con piso en su `created_at` (`truncarAlDia`, `:672-675`). Su
  `updated_at` queda igual a `created_at`, que ya estaba a la vista, así que el truncado nunca agrega precisión.
- Con el filtro, esa persona conservaría el `updated_at` exacto de la anonimización. Con reloj desfasado, o con el
  `travelTo` de `AnonimizacionDelGrafoTest.php:696`, ese instante es posterior a `created_at` y queda expuesto. Ese test
  empezaría a fallar en las corridas posteriores a las 13:37:21.

**Decisión.** La persona se trunca siempre, y el piso en `created_at` es la guarda equivalente: ninguna marca de la
persona queda más fina que el día, salvo su propio `created_at`. Se documenta en el comentario y se fija con dos tests de
regresión. No hay cambio de comportamiento, así que los tests nacen en verde. Su poder de detección se comprueba con una
mutación temporal, descrita en la Tarea 1.

## Patrones de diseño (Refactoring Guru)

No aplica: un comentario y dos tests de regresión.

## Tarea 1: tests que fijan la frontera de la persona, y el comentario

**Archivos:** `tests/Privacidad/BitacoraDesvincularTest.php` y `src/Privacidad/Bitacora.php`. En este último solo
cambian el comentario de `:382-384` y el docblock de `truncarAlDia()` (`:640-648`); ninguna línea de código.

1. **Los tests.** Al final de `tests/Privacidad/BitacoraDesvincularTest.php` se agregan, tal cual:

```php
it('una persona creada dentro de la anonimización queda con updated_at en su created_at, nunca en el instante exacto', function () {
    $this->travelTo(now()->setDate(2026, 6, 10)->setTime(15, 30, 20));
    $persona = PersonaDePrueba::create([
        'nombre' => 'Recién Llegada',
        'documento' => '33.333.333-3',
        'fecha_nacimiento' => now()->subYears(30)->toDateString(),
    ]);
    $tabla = $persona->getTable();

    // anonimizar() escribe updated_at segundos después, dentro de la misma ventana.
    $instante = now();
    $this->travelTo(now()->addSeconds(7));
    DB::table($tabla)->where($persona->getKeyName(), $persona->getKey())->update(['updated_at' => now()]);

    app(Bitacora::class)->desvincular($persona, desde: $instante);

    $fila = DB::table($tabla)->where($persona->getKeyName(), $persona->getKey())->first();
    expect(Carbon\Carbon::parse($fila->updated_at)->format('Y-m-d H:i:s'))->toBe('2026-06-10 15:30:20')
        ->and(Carbon\Carbon::parse($fila->created_at)->format('Y-m-d H:i:s'))->toBe('2026-06-10 15:30:20');
});

it('una persona sin created_at queda con updated_at truncado al día', function () {
    $this->travelTo(now()->setDate(2026, 6, 10)->setTime(15, 30, 20));
    $persona = PersonaDePrueba::create([
        'nombre' => 'Sin Fecha',
        'documento' => '44.444.444-4',
        'fecha_nacimiento' => now()->subYears(30)->toDateString(),
    ]);
    $tabla = $persona->getTable();

    $this->travelTo(now()->setDate(2026, 6, 12)->setTime(9, 15, 42));
    DB::table($tabla)->where($persona->getKeyName(), $persona->getKey())->update(['created_at' => null, 'updated_at' => now()]);

    app(Bitacora::class)->desvincular($persona, desde: now());

    $fila = DB::table($tabla)->where($persona->getKeyName(), $persona->getKey())->first();
    expect(Carbon\Carbon::parse($fila->updated_at)->format('Y-m-d H:i:s'))->toBe('2026-06-12 00:00:00');
});
```

   Verde:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ventana-persona 1 'vendor/bin/pest tests/Privacidad/BitacoraDesvincularTest.php --fail-on-incomplete --fail-on-skipped'` → exit 0.

2. **El poder de detección, con una mutación temporal.** Se agrega temporalmente, en la llamada de la persona
   (`Bitacora.php:385-391`), `->where(fn ($q) => $q->whereNull('created_at')->orWhere('created_at', '<', $ventana))` al
   builder del segundo argumento. Con eso, el primer test tiene que fallar:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ventana-persona 1 '! vendor/bin/pest tests/Privacidad/BitacoraDesvincularTest.php --filter="una persona creada dentro" --colors=never --fail-on-incomplete --fail-on-skipped > /tmp/vpersona-rojo.txt; grep -E "Tests: +1 failed" /tmp/vpersona-rojo.txt && grep -qF "2026-06-10 15:30:27" /tmp/vpersona-rojo.txt'`
   → exit 0. Falla exactamente ese test, y falla porque `updated_at` quedó en el instante exacto, no por un error de
   sintaxis. **Después se revierte la mutación** y `Bitacora.php` vuelve a ser idéntico al de `1073ef9`:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ventana-persona 1 'git diff --quiet 1073ef9 -- src/Privacidad/Bitacora.php'`
   → exit 0.

3. **El comentario.** El comentario de `:382-384`, encima de la llamada de la persona, se reemplaza por:

```php
            // La persona misma: anonimizar() le acaba de escribir updated_at (y
            // quizás deleted_at u otro *_en) en este instante. Se trunca SIEMPRE,
            // sin la frontera created_at < ventana de las tablas: esa frontera
            // existe para que lo nacido dentro de la anonimización no reciba el
            // ref, y la persona no lo recibe nunca. Si naciera dentro de la
            // ventana, el piso deja updated_at en su created_at, que ya está a
            // la vista: truncar nunca agrega precisión, y no truncar dejaría el
            // instante exacto. created_at queda intacto.
```

4. **El docblock de `truncarAlDia()` (`:640-648`).** Solo cambia el comentario; el cuerpo del método no se toca. La frase
   «Y se llama solo sobre las filas que reciben el ref (created_at < ventana): truncar una nacida dentro de la
   anonimización la bajaría de la ventana y le daría el ref.» se reemplaza por:
   «En las tablas del módulo se llama solo sobre las filas que reciben el ref (created_at < ventana): truncar una nacida
   dentro de la anonimización la bajaría de la ventana y le daría el ref. En la persona se llama siempre: nunca recibe ref,
   y el piso evita agregar precisión.»
   Y la frase «el created_at es un hecho anterior a la anonimización.» se reemplaza por: «el created_at es un hecho que ya
   estaba a la vista.» Las líneas nuevas conservan la sangría y el prefijo `     * ` del docblock.

### Verdes

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ventana-persona 1 'vendor/bin/pest tests/Privacidad/BitacoraDesvincularTest.php tests/Privacidad/AnonimizacionDelGrafoTest.php tests/Privacidad/SupresionArcopTest.php --fail-on-incomplete --fail-on-skipped'` → exit 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ventana-persona 1 'vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` → exit 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ventana-persona 1 'vendor/bin/pint --test src/Privacidad/Bitacora.php tests/Privacidad/BitacoraDesvincularTest.php'` → exit 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ventana-persona 1 'test -z "$(git diff 1073ef9 -- src/Privacidad/Bitacora.php | grep -E "^[-+]" | grep -vE "^(\+\+\+|---)" | grep -vE "^[-+]\s*(//|\*|$)")"'` → exit 0 (en `Bitacora.php` solo cambian comentarios).

Commit:
`git -c core.fsmonitor=false commit -m "test(privacidad): fija la frontera de la persona en la ventana de anonimización; el piso en created_at es la guarda" --only -- src/Privacidad/Bitacora.php tests/Privacidad/BitacoraDesvincularTest.php`

## Verificación final

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ventana-persona final '~/bin/carga-segura vpersona -- vendor/bin/pest --colors=never --fail-on-incomplete'` → exit 0. En `1073ef9` la suite local dio `1 risky, 15 skipped, 740 passed`. Ahora tiene que dar `15 skipped` y `742 passed`.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ventana-persona final 'grep -E "Tests: +1 risky, 15 skipped, 742 passed" .superpowers/minimax/ventana-persona/verificacion.txt'` → exit 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ventana-persona final 'red-team-fuzzer .'` → exit 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ventana-persona final 'universal-pattern-detector --with-semgrep .'` → exit 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ventana-persona final 'git diff --quiet HEAD && test "$(git rev-list --count 1073ef9..HEAD)" = 1 && test "$(git diff --name-only 1073ef9 HEAD | tr "\n" " ")" = "src/Privacidad/Bitacora.php tests/Privacidad/BitacoraDesvincularTest.php "'` → exit 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ventana-persona final 'test -z "$(git diff 1073ef9 HEAD -- src/Privacidad/Bitacora.php | grep -E "^[-+]" | grep -vE "^(\+\+\+|---)" | grep -vE "^[-+]\s*(//|\*|$)")"'` → exit 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ventana-persona final 'test -z "$(git diff 1073ef9 HEAD -- tests/Privacidad/BitacoraDesvincularTest.php | grep -E "^-" | grep -vE "^---")"'` → exit 0 (ningún test existente cambia).
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ventana-persona final 'test -z "$(git status --porcelain --untracked-files=all -- . ":!.superpowers")"'` → exit 0.
- **Remota.** La corre el arquitecto después del push: `evidencia-estricta.sh` sobre el #20, con los tres jobs.

## Criterios de aceptación

- Un solo commit con los dos archivos. En `Bitacora.php` solo cambia el comentario.
- Los dos tests nuevos pasan, y el primero falla con la mutación. Ningún test existente se modifica.

## Prohibiciones

- No tocar el código de `truncarAlDia()` (solo su docblock, `:640-648`), `AplicarRetencion.php`, `Supresiones.php`, otros tests, `vendor/`, `composer.*`, la skill
  ni los hooks. No leer `.env`. No subir `CARGA_MAX`. Sin Docker.
- Nunca `--no-verify`, `SKIP_PREPUSH_TESTS` ni `HUMAN_OVERRIDE`. No hacer push.

## Fuera de alcance

- La frontera de las tablas del módulo, ya aprobada.
- Una tabla de titular sin columna `created_at`. No hay fixture que la cubra (`personas_de_prueba` tiene `timestamps()`).
  Riesgo aceptado: sin `created_at` no hay piso y se trunca al día, que es la dirección segura.
- Remediar los datos de la 0.2.0: no hay datos reales (César, 3-dic). Queda anotado en UPGRADING.

Críticas: Opus (v1, 6 objeciones, que llevaron a reescribir la decisión) y Gemini (v2, 5 objeciones). Todas quedaron incorporadas; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
