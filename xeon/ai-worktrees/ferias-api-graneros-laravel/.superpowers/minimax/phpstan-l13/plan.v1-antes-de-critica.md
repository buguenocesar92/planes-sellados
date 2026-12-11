# Plan: PHPStan nivel 8 en verde tras el bump a Laravel 13.44.1 — ferias-api-graneros

Worktree `/home/cesar/ai-worktrees/ferias-api-graneros-laravel`, rama `bugfix/claude-laravel-13441-20261128`
(PR muni-graneros/ferias-api-graneros #133). **Solo local:** commits locales, sin push, PR ni CI (los publica el
arquitecto). PHP del repo: `/home/cesar/ai-worktrees/dev26/php85`. Todo lo pesado (PHPStan, Pest) va por
`~/bin/carga-segura <nombre> -- <cmd>`.

## Estado inicial

`git -c core.fsmonitor= status --short` medido por el arquitecto antes de sellar:

```
?? sistema_test
```

(`sistema_test` es ajeno: no se toca, no se borra, no se commitea; los commits van con `--only -- <rutas>`.)
HEAD: `67641e2 chore(deps): republica los assets de Filament 5.12.1 en public/`.

## Diagnóstico

El CI de #133 está rojo solo en el paso `./vendor/bin/phpstan analyse` (`.github/workflows/ci.yml:155`). Salida real,
corrida por el arquitecto el 29-nov con
`~/bin/carga-segura ferias-phpstan -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress --error-format=raw`
→ **rc=1**, un único error:

```
app/Ferias/NormalizadorInscripcion.php:273:Offset 'fechaPagoProgramada' on array{}|array{nombrePersona?: 'Ingresa tu nombre…', rut?: …, …}|array{…, email: 'Correo electrónico…', …} in isset() always exists and is not nullable.
```

**Por qué aparece ahora.** El bump del lock arrastró `phpstan/phpstan` 2.3.1 → 2.3.7 (larastan lo pide con
`--with-dependencies`). El código no cambió; cambió la inferencia de PHPStan sobre la unión de *array shapes* de
`$errores`.

**El `isset` es lógica real, no defensa muerta.** `app/Ferias/NormalizadorInscripcion.php:252-289`:

- `:256` `if ($tieneBloque || $tieneFecha)`, `:265` `if ($tieneBloque && $tieneFecha)`.
- `:266-268` si `bloquePagoId` no es string, trae espacios en los bordes o pasa de 100 caracteres →
  `$errores['bloquePagoId'] = 'El bloque de pago no es válido para esta feria.'`.
- `:269-271` si `fechaPagoProgramada` no es string o no es una fecha `Y-m-d` real (`AgendaPagos::fechaValida`,
  `app/Ferias/AgendaPagos.php:87`) → `$errores['fechaPagoProgramada'] = 'La fecha de pago programada no es válida.'`.
- `:273` solo si **ninguna** de las dos validaciones falló se consulta la agenda (`AgendaPagos::seleccionar`); si no
  hay bloque coincidente, `:281` `'El bloque de pago no corresponde a esta feria o a esa fecha.'`; si lo hay, `:285-286`
  se guarda la forma canónica.

La clave `fechaPagoProgramada` de `$errores` puede faltar perfectamente en `:273` (fecha válida): es un falso positivo
de PHPStan 2.3.7 al estrechar la unión con `! isset($errores['bloquePagoId']) && …`. Además, dentro de la rama
`:265` ninguna de esas dos claves puede venir de antes: en todo `procesar()` solo se escriben en `:259`, `:262`
(ramas excluyentes con `:265`), `:267`, `:270` y `:281` (verificado con `grep -nE 'bloquePagoId|fechaPagoProgramada'`).
Por eso `isset($errores['bloquePagoId'])` en `:273` equivale exactamente a «falló la validación de `:266`» y
`isset($errores['fechaPagoProgramada'])` a «falló la de `:269`».

**Corrección elegida (mínima, sin cambio de comportamiento, sin baseline ni `@phpstan-ignore`):** calcular las dos
validaciones en booleanos locales y decidir con ellos en lugar de releer `$errores`. Es De Morgan sobre las mismas
condiciones; los mensajes, el orden de escritura de las claves y la llamada a `seleccionar` quedan idénticos.
**Sin sondear:** el arquitecto preparó la sonda (test en verde sobre el código actual y PHPStan sobre una copia con el
cambio) pero `carga-segura` la tuvo más de 30 min en cola (6 trabajos, tope 4) y se canceló. Por eso las
verificaciones 1 y 2 de la Tarea 1 corren **antes** de aplicar 1b: si la 2 no da verde con el código actual, se para.

No se toca `tests/Unit/Ferias/NormalizadorInscripcionTest.php` (cabecera «no modificar sin el arquitecto»): el test de
caracterización va en un archivo nuevo.

## Patrones de diseño (Refactoring Guru)

No aplica. Es un ajuste local de una condición (*Extract Variable*, Fowler); no hay estructura que diseñar.

## Tarea 1: sacar el `isset` sobre `$errores` de la selección de agenda, con test de caracterización

### 1a. Test de caracterización (primero, y tiene que pasar con el código ACTUAL)

Crear `tests/Unit/Ferias/NormalizadorAgendaPagoTest.php` con exactamente este contenido:

```php
<?php

// tests/Unit/Ferias/NormalizadorAgendaPagoTest.php — caracterización de la selección de agenda de pago
// (NormalizadorInscripcion::procesar). Fija el comportamiento previo al ajuste de PHPStan 2.3.7; no modificar sin el arquitecto.
use App\Ferias\NormalizadorInscripcion;

$baseAgenda = [
    'nombrePersona' => 'Ana Prueba Soto', 'rut' => '12.345.678-5', 'telefono' => '9 1234 5678',
    'email' => 'ana@correo.cl', 'edad' => '34', 'genero' => 'Femenino', 'giro' => 'Repostería',
    'comunaOrigen' => 'Rancagua', 'consentimiento' => true,
    'correoConfirmacion' => 'ana@correo.cl', 'aceptaBases' => true, 'mayorDeEdad' => true,
];

$feriaAgenda = ['agendaPagos' => [
    ['id' => 'bloque-1', 'fecha' => '2026-12-08', 'cantidad' => 20],
]];

it('guarda bloque y fecha canónicos cuando la selección coincide con la agenda', function () use ($baseAgenda, $feriaAgenda) {
    [$doc, $errores] = NormalizadorInscripcion::procesar(
        [...$baseAgenda, 'bloquePagoId' => 'bloque-1', 'fechaPagoProgramada' => '2026-12-08'],
        $feriaAgenda,
    );

    expect($errores)->toBe([])
        ->and($doc)->toMatchArray(['bloquePagoId' => 'bloque-1', 'fechaPagoProgramada' => '2026-12-08']);
});

it('sin bloque ni fecha no exige agenda ni escribe esas claves', function () use ($baseAgenda, $feriaAgenda) {
    [$doc, $errores] = NormalizadorInscripcion::procesar(
        [...$baseAgenda, 'bloquePagoId' => '', 'fechaPagoProgramada' => null],
        $feriaAgenda,
    );

    expect($errores)->toBe([])
        ->and($doc)->not->toHaveKeys(['bloquePagoId', 'fechaPagoProgramada']);
});

it('pide la fecha si llega solo el bloque y el bloque si llega solo la fecha', function () use ($baseAgenda, $feriaAgenda) {
    [$doc, $errores] = NormalizadorInscripcion::procesar([...$baseAgenda, 'bloquePagoId' => 'bloque-1'], $feriaAgenda);
    expect($doc)->toBeNull()->and($errores)->toBe(['fechaPagoProgramada' => 'Indica la fecha de pago.']);

    [$doc, $errores] = NormalizadorInscripcion::procesar([...$baseAgenda, 'fechaPagoProgramada' => '2026-12-08'], $feriaAgenda);
    expect($doc)->toBeNull()->and($errores)->toBe(['bloquePagoId' => 'Indica el bloque de pago.']);
});

it('un bloque mal formado da solo el error de bloque inválido, sin consultar la agenda', function (mixed $bloque) use ($baseAgenda, $feriaAgenda) {
    [$doc, $errores] = NormalizadorInscripcion::procesar(
        [...$baseAgenda, 'bloquePagoId' => $bloque, 'fechaPagoProgramada' => '2026-12-08'],
        $feriaAgenda,
    );

    expect($doc)->toBeNull()
        ->and($errores)->toBe(['bloquePagoId' => 'El bloque de pago no es válido para esta feria.']);
})->with([
    'entero' => [7],
    'con espacio al borde' => [' bloque-1'],
    'de 101 caracteres' => [str_repeat('b', 101)],
]);

it('una fecha inválida da solo el error de fecha, sin consultar la agenda', function (mixed $fecha) use ($baseAgenda, $feriaAgenda) {
    [$doc, $errores] = NormalizadorInscripcion::procesar(
        [...$baseAgenda, 'bloquePagoId' => 'bloque-1', 'fechaPagoProgramada' => $fecha],
        $feriaAgenda,
    );

    expect($doc)->toBeNull()
        ->and($errores)->toBe(['fechaPagoProgramada' => 'La fecha de pago programada no es válida.']);
})->with([
    'día inexistente' => ['2026-02-30'],
    'formato chileno' => ['08-12-2026'],
    'número' => [20261208],
]);

it('bloque y fecha inválidos a la vez dan los dos errores en ese orden', function () use ($baseAgenda, $feriaAgenda) {
    [$doc, $errores] = NormalizadorInscripcion::procesar(
        [...$baseAgenda, 'bloquePagoId' => ' x', 'fechaPagoProgramada' => '2026-13-01'],
        $feriaAgenda,
    );

    expect($doc)->toBeNull()->and($errores)->toBe([
        'bloquePagoId' => 'El bloque de pago no es válido para esta feria.',
        'fechaPagoProgramada' => 'La fecha de pago programada no es válida.',
    ]);
});

it('bloque y fecha bien formados que no están en la agenda dan «no corresponde»', function (string $bloque, string $fecha) use ($baseAgenda, $feriaAgenda) {
    [$doc, $errores] = NormalizadorInscripcion::procesar(
        [...$baseAgenda, 'bloquePagoId' => $bloque, 'fechaPagoProgramada' => $fecha],
        $feriaAgenda,
    );

    expect($doc)->toBeNull()
        ->and($errores)->toBe(['bloquePagoId' => 'El bloque de pago no corresponde a esta feria o a esa fecha.']);
})->with([
    'fecha de otro día' => ['bloque-1', '2026-12-09'],
    'bloque de otra feria' => ['bloque-9', '2026-12-08'],
]);

it('sin agenda en la feria, una selección bien formada no corresponde', function () use ($baseAgenda) {
    [$doc, $errores] = NormalizadorInscripcion::procesar(
        [...$baseAgenda, 'bloquePagoId' => 'bloque-1', 'fechaPagoProgramada' => '2026-12-08'],
    );

    expect($doc)->toBeNull()
        ->and($errores)->toBe(['bloquePagoId' => 'El bloque de pago no corresponde a esta feria o a esa fecha.']);
});
```

Si algún caso de este test **no** pasa con el código actual, NO se ajusta el código para que pase: se detiene la tarea y
se reporta el caso y la salida (el test es de caracterización; el arquitecto decide si el caso estaba mal escrito).

### 1b. Cambio en `app/Ferias/NormalizadorInscripcion.php`

Dentro de `if ($tieneBloque && $tieneFecha) {` (`:265`), reemplazar exactamente:

```php
                if (! is_string($bloquePagoId) || trim($bloquePagoId) !== $bloquePagoId || mb_strlen($bloquePagoId) > 100) {
                    $errores['bloquePagoId'] = 'El bloque de pago no es válido para esta feria.';
                }
                if (! is_string($fechaPagoProgramada) || ! AgendaPagos::fechaValida($fechaPagoProgramada)) {
                    $errores['fechaPagoProgramada'] = 'La fecha de pago programada no es válida.';
                }

                if (! isset($errores['bloquePagoId']) && ! isset($errores['fechaPagoProgramada'])) {
```

por:

```php
                $bloqueValido = is_string($bloquePagoId) && trim($bloquePagoId) === $bloquePagoId && mb_strlen($bloquePagoId) <= 100;
                $fechaValida = is_string($fechaPagoProgramada) && AgendaPagos::fechaValida($fechaPagoProgramada);

                if (! $bloqueValido) {
                    $errores['bloquePagoId'] = 'El bloque de pago no es válido para esta feria.';
                }
                if (! $fechaValida) {
                    $errores['fechaPagoProgramada'] = 'La fecha de pago programada no es válida.';
                }

                if ($bloqueValido && $fechaValida) {
```

Nada más cambia en el archivo (ni el cuerpo del `if`, ni comentarios, ni otras líneas). Sin `@phpstan-ignore`, sin
tocar `phpstan.neon`, sin baseline.

### Verificación (en este orden, cada una con `verificar.sh … 1`)

Prefijo: `V='bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh phpstan-l13'`.

1. Rojo por nombre, **antes** de 1b (con el código actual el error concreto tiene que estar):
   `$V 1 --rojo '~/bin/carga-segura ferias-stan-rojo -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress --error-format=raw app/Ferias/NormalizadorInscripcion.php > /tmp/phpstan-l13-rojo.txt 2>&1; ! grep -q "NormalizadorInscripcion.php:273:Offset .fechaPagoProgramada. on array" /tmp/phpstan-l13-rojo.txt'`
2. Caracterización en verde **antes** de 1b (fija el comportamiento actual):
   `$V 1 '~/bin/carga-segura ferias-caract-antes -- /home/cesar/ai-worktrees/dev26/php85 vendor/bin/pest --colors=never tests/Unit/Ferias/NormalizadorAgendaPagoTest.php'`
3. Aplicar 1b. Caracterización en verde **después**:
   `$V 1 '~/bin/carga-segura ferias-caract -- /home/cesar/ai-worktrees/dev26/php85 vendor/bin/pest --colors=never tests/Unit/Ferias/NormalizadorAgendaPagoTest.php'`
4. Suite relevante (unit del normalizador + API de agenda y formulario sin feria):
   `$V 1 '~/bin/carga-segura ferias-rel -- /home/cesar/ai-worktrees/dev26/php85 vendor/bin/pest --colors=never tests/Unit/Ferias/NormalizadorInscripcionTest.php tests/Unit/Ferias/NormalizadorAgendaPagoTest.php tests/Feature/Ferias/AgendaInscripcionApiTest.php tests/Feature/Ferias/FormularioSinFeriaApiTest.php tests/Feature/Ferias/InscripcionesApiTest.php'`
5. PHPStan completo con rc 0 (el mismo comando del CI, con la memoria de la regla global):
   `$V 1 '~/bin/carga-segura ferias-phpstan -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
   Si da otro error (por ejemplo sobre `$bloqueValido`/`$fechaValida` o en `:276-281`), no se inventa otra
   corrección: se para y se reporta la salida exacta al arquitecto.
6. Pint como en el CI (`.github/workflows/ci.yml:152`; el repo no trae `pint.json` ni documenta otra variante):
   `$V 1 '/home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pint --test app/Ferias/NormalizadorInscripcion.php tests/Unit/Ferias/NormalizadorAgendaPagoTest.php'`
   Si falla, correr `/home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pint app/Ferias/NormalizadorInscripcion.php tests/Unit/Ferias/NormalizadorAgendaPagoTest.php`
   y repetir la verificación 6 (y la 3).
7. Solo cambiaron las dos rutas de la tarea frente a HEAD inicial:
   `$V 1 'test -z "$(git -c core.fsmonitor= diff --name-only 67641e2 -- . | grep -vxE "app/Ferias/NormalizadorInscripcion.php|tests/Unit/Ferias/NormalizadorAgendaPagoTest.php")" && test -z "$(git -c core.fsmonitor= ls-files --others --exclude-standard | grep -vxE "sistema_test|tests/Unit/Ferias/NormalizadorAgendaPagoTest.php|\.superpowers/.*")"'`

Commit local (uno solo, test y cambio juntos):
`git -c core.fsmonitor= commit --only -- app/Ferias/NormalizadorInscripcion.php tests/Unit/Ferias/NormalizadorAgendaPagoTest.php`
(antes `git -c core.fsmonitor= add -N tests/Unit/Ferias/NormalizadorAgendaPagoTest.php` si `--only` no toma el archivo
nuevo), mensaje en español, sin atribución a IA, por ejemplo:

```
fix(phpstan): decide la agenda de pago con booleanos y no con isset sobre $errores

PHPStan 2.3.7 (arrastrado por el bump a Laravel 13.44.1) da por siempre
presente la clave fechaPagoProgramada en la unión de shapes de $errores
y rompe el nivel 8 del CI. El isset era lógica real: equivale a «falló
la validación de bloque/fecha». Se calcula esa validación en booleanos
locales, sin cambiar mensajes ni orden. Test de caracterización nuevo.
```

## Final

Registrar con `final` (mismo prefijo `$V`):
1. `$V final '~/bin/carga-segura ferias-phpstan-final -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
2. `$V final '~/bin/carga-segura ferias-unit-final -- bash /home/cesar/ai-worktrees/dev26/comparar-unit.sh ferias-api-graneros /home/cesar/ai-worktrees/ferias-api-graneros-laravel'`
3. `$V final '/home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pint --test app/Ferias/NormalizadorInscripcion.php tests/Unit/Ferias/NormalizadorAgendaPagoTest.php'`
4. `$V final 'red-team-fuzzer app/Ferias/NormalizadorInscripcion.php tests/Unit/Ferias/NormalizadorAgendaPagoTest.php'`
5. `$V final 'universal-pattern-detector --with-semgrep app/Ferias/NormalizadorInscripcion.php tests/Unit/Ferias/NormalizadorAgendaPagoTest.php'`
   (si alguno de los dos escáneres no acepta archivos sueltos, correrlo sobre `app/Ferias` y `tests/Unit/Ferias` por
   separado; nunca sobre `.`. Salida 1 = hallazgo alto en lo tocado: se corrige; si el hallazgo es en código no tocado
   por esta tarea, se reporta y no se corrige.)
6. `$V final 'git -c core.fsmonitor= status --short'` — esperado: solo `?? sistema_test` (y lo de `.superpowers/` si
   aparece); nada staged ni modificado.
7. `$V final 'git -c core.fsmonitor= log --oneline 67641e2..HEAD'` — esperado: exactamente un commit, el de la Tarea 1.

## Fuera de alcance

- Baseline de PHPStan, `ignoreErrors` nuevos en `phpstan.neon` o `@phpstan-ignore` en el código.
- Fijar o bajar `phpstan/phpstan` / `larastan` en `composer.lock` para esquivar la regla.
- Cualquier otro cambio en `NormalizadorInscripcion.php` (renombres, comentarios, reordenar validaciones) o en
  `AgendaPagos.php`.
- Modificar `tests/Unit/Ferias/NormalizadorInscripcionTest.php` u otros tests existentes.
- Los 7 fallos previos de la suite Unit sobre develop (`/home/cesar/ai-worktrees/dev26/base-fallos-ferias-api.txt`).
- `sistema_test` (no versionado, ajeno) y cualquier archivo fuera de las dos rutas de la tarea.
- Push, PR, CI, merge o despliegue (lo hace el arquitecto).

PLAN_LISTO
