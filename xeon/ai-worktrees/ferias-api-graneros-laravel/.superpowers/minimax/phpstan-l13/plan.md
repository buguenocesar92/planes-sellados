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
    'de 101 caracteres multibyte' => [str_repeat('ñ', 101)],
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
    // Límite de :266 (mb_strlen <= 100): 100 caracteres pasan la validación de forma y los rechaza
    // AgendaPagos::seleccionar (MAX_ID = 80, app/Ferias/AgendaPagos.php:20,70) → «no corresponde».
    // Con `< 100` el primero daría «no es válido»; con strlen en vez de mb_strlen, el segundo (200 bytes) también.
    'id de 100 caracteres' => [str_repeat('b', 100), '2026-12-08'],
    'id de 100 caracteres multibyte' => [str_repeat('ñ', 100), '2026-12-08'],
]);

it('sin agenda en la feria, una selección bien formada no corresponde', function () use ($baseAgenda) {
    [$doc, $errores] = NormalizadorInscripcion::procesar(
        [...$baseAgenda, 'bloquePagoId' => 'bloque-1', 'fechaPagoProgramada' => '2026-12-08'],
    );

    expect($doc)->toBeNull()
        ->and($errores)->toBe(['bloquePagoId' => 'El bloque de pago no corresponde a esta feria o a esa fecha.']);
});
```

Si algún caso de este test **no** pasa con el código actual, NO se ajusta el código para que pase: se detiene la tarea,
se escribe `.superpowers/minimax/phpstan-l13/bloqueo.md` con el caso y la salida exacta, y se reporta (el test es de caracterización; el arquitecto decide si el caso estaba mal escrito).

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
   `$V 1 --rojo '~/bin/carga-segura ferias-stan-rojo -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress --error-format=raw app/Ferias/NormalizadorInscripcion.php > /tmp/phpstan-l13-rojo.txt 2>&1; test $? -ne 1 || ! grep -q "NormalizadorInscripcion.php:273:Offset .fechaPagoProgramada. on array" /tmp/phpstan-l13-rojo.txt'`
   El comando solo falla (= rojo válido) si PHPStan sale con **rc=1 y** el error concreto está en la salida. Si PHPStan
   se cae (rc 255, memoria, contenedor) o ya no reporta el error, el comando sale 0, `verificar.sh --rojo` sale 1 y
   **se detiene la tarea**: no se aplica 1b, se escribe `.superpowers/minimax/phpstan-l13/bloqueo.md` con la salida
   de `verificar.sh` y el contenido de `/tmp/phpstan-l13-rojo.txt`, y se reporta al arquitecto.
2. Caracterización en verde **antes** de 1b (fija el comportamiento actual):
   `$V 1 '~/bin/carga-segura ferias-caract-antes -- /home/cesar/ai-worktrees/dev26/php85 vendor/bin/pest --colors=never tests/Unit/Ferias/NormalizadorAgendaPagoTest.php'`
2b. Línea base de la suite relevante **antes** de 1b (separa fallos de entorno de fallos del cambio;
   `tests/Feature/Ferias/InscripcionesApiTest.php` usa `RefreshDatabase` contra `DB_DATABASE=sistema_test`,
   `phpunit.xml:28`):
   `$V 1 '~/bin/carga-segura ferias-rel-antes -- /home/cesar/ai-worktrees/dev26/php85 vendor/bin/pest --colors=never tests/Unit/Ferias/NormalizadorInscripcionTest.php tests/Unit/Ferias/NormalizadorAgendaPagoTest.php tests/Feature/Ferias/AgendaInscripcionApiTest.php tests/Feature/Ferias/FormularioSinFeriaApiTest.php tests/Feature/Ferias/InscripcionesApiTest.php'`
   Si falla con el código actual, es entorno o un fallo previo, no el cambio: **no se aplica 1b**, se escribe
   `bloqueo.md` con la salida (qué tests y con qué mensaje) y se reporta. No se saca ningún archivo de la lista ni se
   cambia el comando.
3. Aplicar 1b. Caracterización en verde **después**:
   `$V 1 '~/bin/carga-segura ferias-caract -- /home/cesar/ai-worktrees/dev26/php85 vendor/bin/pest --colors=never tests/Unit/Ferias/NormalizadorAgendaPagoTest.php'`
4. Suite relevante después de 1b (mismos archivos que 2b; unit del normalizador + API de agenda, formulario sin feria e
   inscripciones):
   `$V 1 '~/bin/carga-segura ferias-rel -- /home/cesar/ai-worktrees/dev26/php85 vendor/bin/pest --colors=never tests/Unit/Ferias/NormalizadorInscripcionTest.php tests/Unit/Ferias/NormalizadorAgendaPagoTest.php tests/Feature/Ferias/AgendaInscripcionApiTest.php tests/Feature/Ferias/FormularioSinFeriaApiTest.php tests/Feature/Ferias/InscripcionesApiTest.php'`
5. PHPStan completo con rc 0 (el comando del CI, `.github/workflows/ci.yml:155`, con la memoria de la regla global:
   2G en lugar del 1G del CI):
   `$V 1 '~/bin/carga-segura ferias-phpstan -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
   Si da otro error (por ejemplo sobre `$bloqueValido`/`$fechaValida` o en `:276-281`), no se inventa otra
   corrección: se para y se reporta la salida exacta al arquitecto.
6. Pint como en el CI (`.github/workflows/ci.yml:152`; el repo no trae `pint.json` ni documenta otra variante):
   `$V 1 '/home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pint --test app/Ferias/NormalizadorInscripcion.php tests/Unit/Ferias/NormalizadorAgendaPagoTest.php'`
   Si falla, correr `/home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pint app/Ferias/NormalizadorInscripcion.php tests/Unit/Ferias/NormalizadorAgendaPagoTest.php`
   y repetir la verificación 6 (y la 3).
7. Solo cambiaron las dos rutas de la tarea frente a HEAD inicial:
   `$V 1 'test -z "$(git -c core.fsmonitor= diff --name-only 67641e2 -- . | grep -vxE "app/Ferias/NormalizadorInscripcion.php|tests/Unit/Ferias/NormalizadorAgendaPagoTest.php")" && test -z "$(git -c core.fsmonitor= ls-files --others --exclude-standard | grep -vxE "sistema_test|tests/Unit/Ferias/NormalizadorAgendaPagoTest.php|\.superpowers/.*")"'`

Commit local (uno solo, test y cambio juntos), exactamente estos dos comandos, en este orden:

```
git -c core.fsmonitor= add -- tests/Unit/Ferias/NormalizadorAgendaPagoTest.php
git -c core.fsmonitor= commit -m "fix(phpstan): decide la agenda de pago con booleanos y no con isset sobre \$errores" -m "PHPStan 2.3.7 (arrastrado por el bump a Laravel 13.44.1) da por siempre presente la clave fechaPagoProgramada en la unión de shapes de \$errores y rompe el nivel 8 del CI. El isset era lógica real: equivale a «falló la validación de bloque/fecha». Se calcula esa validación en booleanos locales, sin cambiar mensajes ni orden. Test de caracterización nuevo." --only -- app/Ferias/NormalizadorInscripcion.php tests/Unit/Ferias/NormalizadorAgendaPagoTest.php
```

Los `-m` van **antes** del `--` (después de `--` git los tomaría como rutas); sin `-m` git abriría un editor. Sin
`-N`, sin `git add` de otras rutas, sin atribución a IA (el hook `commit-msg` la rechaza). El repo usa
`core.hooksPath=.githooks`: `pre-commit` corre gitleaks, Pint y PHPStan sobre lo staged. Si un hook falla, se detiene,
se escribe `bloqueo.md` con la salida exacta y se reporta; **nunca `--no-verify`**.

## Final

Registrar con `final` (mismo prefijo `$V`):
1. `$V final '~/bin/carga-segura ferias-phpstan-final -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
2. `$V final '~/bin/carga-segura ferias-unit-final -- bash /home/cesar/ai-worktrees/dev26/comparar-unit.sh ferias-api-graneros /home/cesar/ai-worktrees/ferias-api-graneros-laravel'`
3. `$V final '/home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pint --test app/Ferias/NormalizadorInscripcion.php tests/Unit/Ferias/NormalizadorAgendaPagoTest.php'`
4. Escáneres, **una ruta por llamada** (ambos aceptan una sola ruta posicional; contrato de `--help` y cabecera:
   exit 0 = sin hallazgos ALTOS, 1 = hay ALTO, 2 = error de uso/ejecución). `--base 67641e2` fija la base en HEAD
   inicial (sin ella usan el merge-base con `origin/develop` y arrastran todo el bump del PR). Con un archivo explícito
   el alcance es «archivo» (el archivo entero). Línea base medida por el arquitecto el 29-nov sobre el código actual:
   `red-team-fuzzer --base 67641e2 app/Ferias/NormalizadorInscripcion.php` → rc=0 (0 ALTO, 0 MEDIO) y
   `universal-pattern-detector --base 67641e2 --with-semgrep app/Ferias/NormalizadorInscripcion.php` → rc=0.
   - `$V final 'red-team-fuzzer --base 67641e2 app/Ferias/NormalizadorInscripcion.php'`
   - `$V final 'red-team-fuzzer --base 67641e2 tests/Unit/Ferias/NormalizadorAgendaPagoTest.php'`
   - `$V final 'universal-pattern-detector --base 67641e2 --with-semgrep app/Ferias/NormalizadorInscripcion.php'`
   - `$V final 'universal-pattern-detector --base 67641e2 --with-semgrep tests/Unit/Ferias/NormalizadorAgendaPagoTest.php'`
   No se cambian estos comandos ni se prueban variantes (la compuerta toma el último resultado de cada comando exacto y
   un intento fallido queda registrado). Salida 1 = hallazgo ALTO: si está en las líneas que cambia 1b o en el test
   nuevo, se corrige dentro del alcance y se repite; si está en código no tocado, se para y se reporta. Salida 2
   (error de ejecución; p. ej. semgrep o `HOME` no escribible en el sandbox): se para, `bloqueo.md` con la salida, y
   se reporta.
5. Árbol limpio salvo `sistema_test` (`.superpowers/` está en `.gitignore:60`):
   `$V final 'test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all | grep -vxE "\?\? sistema_test")"'`
6. Exactamente un commit sobre HEAD inicial y exactamente las dos rutas de la tarea:
   `$V final 'test "$(git -c core.fsmonitor= rev-list --count 67641e2..HEAD)" = 1 && test "$(git -c core.fsmonitor= diff --name-only 67641e2..HEAD | sort)" = "$(printf "%s\n" app/Ferias/NormalizadorInscripcion.php tests/Unit/Ferias/NormalizadorAgendaPagoTest.php)"'`

## Fuera de alcance

- Baseline de PHPStan, `ignoreErrors` nuevos en `phpstan.neon` o `@phpstan-ignore` en el código.
- Fijar o bajar `phpstan/phpstan` / `larastan` en `composer.lock` para esquivar la regla.
- Cualquier otro cambio en `NormalizadorInscripcion.php` (renombres, comentarios, reordenar validaciones) o en
  `AgendaPagos.php`.
- Modificar `tests/Unit/Ferias/NormalizadorInscripcionTest.php` u otros tests existentes.
- Los 7 fallos previos de la suite Unit sobre develop (`/home/cesar/ai-worktrees/dev26/base-fallos-ferias-api.txt`).
- `sistema_test` (no versionado, ajeno) y cualquier archivo fuera de las dos rutas de la tarea.
- Push, PR, CI, merge o despliegue (lo hace el arquitecto).

## Respuesta a la crítica

Respaldo del plan previo: `plan.v1-antes-de-critica.md`.

1. **Escáneres con dos rutas (salida 2) — ACEPTADA.** Verificado con `--help`: una sola ruta posicional; cabecera de
   ambos: 0 sin ALTO, 1 ALTO, 2 error de uso/ejecución. Final 4 pasa a cuatro llamadas de una ruta cada una, con
   `--base 67641e2`, se borra el plan B «por directorio» y se agrega qué hacer con salida 1 y 2. Línea base medida
   (rc=0 en ambos sobre el archivo actual).
2. **Final 6/7 siempre salen 0 — ACEPTADA.** Ahora son Final 5 (`test -z` sobre `status --porcelain
   --untracked-files=all` filtrando solo `?? sistema_test`; `sistema_test` es archivo, no directorio) y Final 6
   (`rev-list --count` = 1 **y** `diff --name-only 67641e2..HEAD` igual a la lista exacta de las dos rutas).
3. **Commit sin `-m` y `add -N` ambiguo — ACEPTADA.** Dos comandos exactos (`add --` explícito y `commit -m … -m …
   --only -- <rutas>`), sin `-N`. Verificado: `core.hooksPath=.githooks`, el `pre-commit` corre gitleaks, Pint y
   PHPStan sobre lo staged; si falla, `bloqueo.md` y nunca `--no-verify`.
4. **Verificación 4 sin línea base — ACEPTADA en parte.** Se agrega 2b (misma lista, `ferias-rel-antes`) antes de 1b;
   si falla, se para sin aplicar 1b. Se **rechaza** sacar `InscripcionesApiTest.php` de la lista: es el flujo de
   inscripción que pasa por `NormalizadorInscripcion::procesar`, y con la línea base un fallo de entorno ya queda
   distinguido sin perder cobertura. (Verificado: usa `RefreshDatabase`; los otros dos Feature no; `phpunit.xml:28`
   fija `DB_DATABASE=sistema_test`.)
5. **Límite de `mb_strlen` sin cubrir — ACEPTADA y ampliada.** Casos nuevos: id de 100 caracteres (pasa `:266`, lo
   rechaza `seleccionar` por `MAX_ID = 80` → «no corresponde»; detecta `< 100`), id de 100 `ñ` (detecta `strlen` en vez
   de `mb_strlen`) y 101 `ñ` en el dataset de «no es válido».
6. **Rojo que no sale rojo y frase falsa sobre el CI — ACEPTADA.** La verificación 1 exige rc=1 de PHPStan **y** el
   error por nombre (`test $? -ne 1 || ! grep …`), de modo que una caída de PHPStan no cuenta como rojo; si no da
   rojo, se para y se escribe `bloqueo.md`. Verificado `.github/workflows/ci.yml:155` usa `--memory-limit=1G`: la
   verificación 5 dice ahora «el comando del CI con 2G en lugar de 1G».

> Crítica del plan (29-nov): claude (claude-opus-5-5) con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

PLAN_LISTO
