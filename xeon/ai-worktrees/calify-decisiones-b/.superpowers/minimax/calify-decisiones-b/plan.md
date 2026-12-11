# Plan: decisiones B de César en los borradores legales y en la configuración de Calify

Repo `calify-fit-api` (Hefesto), worktree `/home/cesar/ai-worktrees/calify-decisiones-b`, rama `docs/claude-calify-decisiones-b`, base `origin/develop` 2781858.

## Objetivo

Dejar escritas en los borradores legales y en la configuración las decisiones de César (B1–B5, 6-dic):

- **B1:** el responsable y prestador es **Hefesto SpA**; el correo de privacidad es **privacidad@hefesto-studio.cl** (el alias lo crea César).
- **B2:** el dominio público es **calify.hefesto-studio.cl** (calify.cesarbugueno.dev redirige con 301; eso es infraestructura, fuera de este repo).
- **B3:** **14 días de prueba sin medio de pago**. La configuración ya dice 14 (`config/calify.php:72`) y el registro no pide tarjeta (`app/Support/Calify/Billing/Billing.php:106-127`; al terminar la prueba el acceso pasa a `NONE` y no hay cobro automático, `:119-126`).
- **B4:** al eliminar la cuenta los datos se borran **de inmediato de la base y de los respaldos dentro de 30 días**. Prohibido escribir «crypto-shredding» o cualquier promesa de borrado criptográfico (no existe).
- **B5 (cambio de César, 6-dic):** el conteo de calorías por foto con IA se ofrecerá **con consentimiento explícito, separado y revocable**, proveedor declarado, sin entrenamiento con los datos, sin EXIF ni GPS, la foto sin guardar salvo elección del usuario, y alternativa manual. La funcionalidad y su prueba «IA solo con consentimiento» las especifica dev-24 (spec aparte) y van en otro PR: hoy `MealController::analyze` (`app/Http/Controllers/Api/V1/MealController.php:29-49`) no llama a ningún modelo. Este plan solo deja el texto del borrador, con el proveedor como marcador: el borrador no se publica hasta elegir y verificar el proveedor.

## Docker permitido

Solo `./tools/dev/test-aislado.sh` y `docker run --rm … calify-fit-api-test-git:local` (PHPStan y Pint), siempre envueltos en `~/bin/carga-segura` y de a uno.

Prohibido:
- `docker compose up/down/restart`, `docker stop/rm` y tocar contenedores ajenos (en el equipo hay contenedores municipales);
- subir `CARGA_MAX_TRABAJOS` y anidar `carga-segura`.

## Entorno

`vendor/` ya está en el worktree: lo copió el arquitecto desde `calify-legal`, con `composer.lock` idéntico (`cmp -s`). No se instala ni se cambia nada en `vendor/`. `red-team-fuzzer --base BASE` existe (`red-team-fuzzer --help`: «--base BASE ref git contra la que se calcula el diff»; se usó igual en `cobros-conciliacion-r2`).

## Cómo se registra la evidencia

Cada comando de «Rojo» y «Verificación» se ejecuta tal cual, en serie y nunca dos a la vez, con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`:

- **Rojos:** `bash $S/verificar.sh calify-decisiones-b <N> --rojo '<comando>'`.
- **Verificaciones:** `bash $S/verificar.sh calify-decisiones-b <N> '<comando>'`.
- **Verificación final:** la registra el arquitecto.

Reglas:
- Cada línea de un bloque es una llamada aparte con el mismo `<N>`.
- Ningún comando lleva comillas simples por dentro.
- `verificacion.txt` es de solo anexar. Nunca detener ni repetir a medias un `verificar.sh`.
- Commits con `git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`, mensajes en español, sin atribución a IA, con los hooks normales (prohibido saltarlos u omitirlos por variable).
- Nunca rutas de `.superpowers/` en un commit.

## Diagnóstico

- `resources/legal/borradores/politica-privacidad.md:7,9,11,34,39,52,55,67` y `terminos-servicio.md:7,10,23,24,31,42,62` tienen los marcadores de B1–B5 (`[RAZÓN SOCIAL]`, `[CORREO DE PRIVACIDAD]`, `[PLAZO]`, `[REVISAR CÉSAR]` de dominio, prueba, borrado e IA). El 3.2 de los términos promete cobro y renovación automáticos, pero `app/Support/Calify/Billing/Billing.php:119-126` deja el acceso en `NONE` al terminar la prueba, sin cobro.
- `tests/Feature/Legal/ComandosLegalesTest.php:51` exige el marcador `[CORREO DE PRIVACIDAD]`, que B1 quita.
- `config/backup.php:347-373` conserva respaldos unos 2,5 años y `routes/console.php:20-29` programa `backup:clean` (01:00) y `backup:run` (01:30) cuando no hay `ISLA_SLUG`: contradice B4.
- La eliminación de la cuenta (`app/Http/Controllers/Api/V1/AccountController.php:125-220`) es inmediata, pero las órdenes de cobro quedan (`billing_orders.user_id` con `nullOnDelete`) y `activity_log` puede guardar nombre y correo (`app/Models/User.php:65-70`): de ahí las excepciones de la fila 39 y del 4.3.

## Patrones de diseño (Refactoring Guru)

No aplica ningún patrón. Es texto de dos borradores, valores de retención de respaldos y dos pruebas de candado.

## Tarea 1: las decisiones B en los borradores legales

**Prueba de aceptación** (crear `tests/Feature/Legal/DecisionesEnBorradoresTest.php`, literal):

```php
<?php

$politica = fn (): string => (string) file_get_contents(base_path('resources/legal/borradores/politica-privacidad.md'));
$terminos = fn (): string => (string) file_get_contents(base_path('resources/legal/borradores/terminos-servicio.md'));

it('el responsable y el prestador son Hefesto SpA, con el correo de privacidad', function () use ($politica, $terminos) {
    expect($politica())->toContain('**Responsable:** Hefesto SpA,')
        ->and($politica())->toContain('contacto de privacidad privacidad@hefesto-studio.cl')
        ->and($politica())->not->toContain('[RAZÓN SOCIAL]')
        ->and($politica())->not->toContain('[CORREO DE PRIVACIDAD]')
        ->and($politica())->not->toContain('qué persona jurídica es el responsable')
        ->and($terminos())->toContain('**Prestador:** Hefesto SpA,')
        ->and($terminos())->not->toContain('[RAZÓN SOCIAL]')
        ->and($terminos())->not->toContain('qué persona jurídica presta Calify');
});

it('el dominio público es calify.hefesto-studio.cl', function () use ($politica) {
    expect($politica())->toContain('calify.hefesto-studio.cl')
        ->and($politica())->not->toContain('cesarbugueno.dev');
});

it('la prueba gratis del borrador coincide con la configuración y no pide medio de pago', function () use ($terminos) {
    $dias = config('calify.billing.trial_days');

    expect($dias)->toBe(14)
        ->and($terminos())->toContain("3.1 **Prueba.** Los primeros {$dias} días desde que creas tu cuenta son gratis y no te pedimos ningún medio de pago para empezar.")
        ->and($terminos())->not->toContain('días de prueba sin pagar')
        ->and($terminos())->not->toContain('se cobra el plan elegido y se renueva');
});

it('el borrado de la cuenta es inmediato en la base y dentro de 30 días en los respaldos, sin promesas criptográficas', function () use ($politica, $terminos) {
    expect($politica())->toContain('| Cuenta y datos de uso | Mientras dure el servicio; al eliminar tu cuenta se borran de inmediato de la base de datos y de los respaldos dentro de 30 días, salvo la facturación y los registros de seguridad y acceso (filas de abajo) |')
        ->and($politica())->toContain('los respaldos se eliminan dentro de 30 días')
        ->and($terminos())->toContain('4.3 **Borrado.** Al eliminar la cuenta, sus datos se borran de inmediato de la base de datos y de los respaldos dentro de 30 días, salvo lo indicado en el punto 4.4 y los registros de seguridad y acceso que describe la Política de privacidad.')
        ->and($terminos())->toContain('Cada respaldo se conserva como máximo 30 días.')
        ->and($terminos())->not->toContain('plazos y borrado de respaldos');

    foreach ([$politica(), $terminos()] as $texto) {
        expect(mb_strtolower($texto))->not->toContain('crypto')
            ->and(mb_strtolower($texto))->not->toContain('shredding')
            ->and(mb_strtolower($texto))->not->toContain('borrado criptográfico');
    }
});

it('la política describe la IA de calorías por foto como opcional y con consentimiento aparte, con el proveedor pendiente', function () use ($politica) {
    expect($politica())->toContain('**Calorías por foto con IA (opcional, todavía no disponible).** Cuando esta función esté disponible, y solo si das un consentimiento aparte que puedes retirar cuando quieras')
        ->and($politica())->toContain('el proveedor no usará tus datos para entrenar modelos')
        ->and($politica())->toContain('Sin ese consentimiento registras tus comidas a mano.')
        ->and($politica())->toContain('[PROVEEDOR DE IA]')
        ->and($politica())->not->toContain('confirmar si se activa el análisis de comidas con IA');
});

it('no toca ningún otro marcador pendiente', function () use ($politica, $terminos) {
    expect(substr_count($politica(), '[REVISAR CÉSAR'))->toBe(7)
        ->and(substr_count($terminos(), '[REVISAR CÉSAR'))->toBe(3);
});

it('cada línea cambiada queda completa y exacta', function () use ($politica, $terminos) {
    expect(explode("\n", $politica()))->toContain('**Responsable:** Hefesto SpA, RUT `[RUT]`, domicilio `[DOMICILIO]`, contacto de privacidad privacidad@hefesto-studio.cl.');
    expect(explode("\n", $politica()))->toContain('**Alcance.** Esta política cubre los datos que Hefesto SpA trata **como responsable** en Calify: la aplicación calify.hefesto-studio.cl (en modo demo y en modo conectado), su servidor y este sitio.');
    expect(explode("\n", $politica()))->toContain('**Sin decisiones automatizadas.** Ninguna decisión con efectos sobre ti se toma solo por un sistema automatizado. **Calorías por foto con IA (opcional, todavía no disponible).** Cuando esta función esté disponible, y solo si das un consentimiento aparte que puedes retirar cuando quieras, Calify enviará la foto de tu comida, sin datos EXIF ni de ubicación, a `[PROVEEDOR DE IA]` para estimar sus calorías; el proveedor no usará tus datos para entrenar modelos y la foto no se guardará salvo que elijas guardarla. Sin ese consentimiento registras tus comidas a mano. `[COMPLETAR: proveedor, país, base de la transferencia internacional y plazo de retención del proveedor; no publicar hasta elegirlo y verificarlo.]`');
    expect(explode("\n", $politica()))->toContain('| Cuenta y datos de uso | Mientras dure el servicio; al eliminar tu cuenta se borran de inmediato de la base de datos y de los respaldos dentro de 30 días, salvo la facturación y los registros de seguridad y acceso (filas de abajo) |');
    expect(explode("\n", $politica()))->toContain('- **Cómo:** escribe a privacidad@hefesto-studio.cl indicando qué derecho ejerces. Podremos pedirte verificar tu identidad, solo con los datos necesarios.');
    expect(explode("\n", $politica()))->toContain('- **Límites:** algunos datos (p. ej. tributarios) debemos conservarlos por ley; los respaldos se eliminan dentro de 30 días.');
    expect(explode("\n", $politica()))->toContain('Hefesto SpA · RUT `[RUT]` · `[DOMICILIO]` · privacidad@hefesto-studio.cl.');
    expect(explode("\n", $terminos()))->toContain('**Prestador:** Hefesto SpA, RUT `[RUT]`, domicilio `[DOMICILIO]`, contacto `[CORREO DE CONTACTO]` (en adelante, "nosotros").');
    expect(explode("\n", $terminos()))->toContain('3.1 **Prueba.** Los primeros 14 días desde que creas tu cuenta son gratis y no te pedimos ningún medio de pago para empezar.');
    expect(explode("\n", $terminos()))->toContain('4.3 **Borrado.** Al eliminar la cuenta, sus datos se borran de inmediato de la base de datos y de los respaldos dentro de 30 días, salvo lo indicado en el punto 4.4 y los registros de seguridad y acceso que describe la Política de privacidad.');
    expect(explode("\n", $terminos()))->toContain('7.2 Los respaldos son una medida de recuperación ante fallas, **no un archivo histórico** ni sustituyen las copias propias del Usuario. Cada respaldo se conserva como máximo 30 días. `[COMPLETAR: frecuencia.]`');
    expect(explode("\n", $terminos()))->toContain('Hefesto SpA · RUT `[RUT]` · `[DOMICILIO]` · `[CORREO DE CONTACTO]`.');
    expect(explode("\n", $terminos()))->toContain('3.2 Al terminar la prueba, para seguir usando Calify eliges un plan y lo pagas en la pasarela; no hacemos cobros automáticos. Precios, moneda e impuestos: `[PRECIOS E IVA]`.');
});
```

**Cambios en `resources/legal/borradores/politica-privacidad.md`.** Cada línea indicada se reemplaza COMPLETA por el contenido exacto del bloque `text` que la sigue (sin agregar ni quitar comillas invertidas, espacios ni signos). Las demás líneas no se tocan.

- Línea 7:

```text
**Responsable:** Hefesto SpA, RUT `[RUT]`, domicilio `[DOMICILIO]`, contacto de privacidad privacidad@hefesto-studio.cl.
```

- Línea 9: se borra solo esa línea (el `[REVISAR CÉSAR: qué persona jurídica …]`); no se borra ninguna línea en blanco.

- Línea 11:

```text
**Alcance.** Esta política cubre los datos que Hefesto SpA trata **como responsable** en Calify: la aplicación calify.hefesto-studio.cl (en modo demo y en modo conectado), su servidor y este sitio.
```

- Línea 34:

```text
**Sin decisiones automatizadas.** Ninguna decisión con efectos sobre ti se toma solo por un sistema automatizado. **Calorías por foto con IA (opcional, todavía no disponible).** Cuando esta función esté disponible, y solo si das un consentimiento aparte que puedes retirar cuando quieras, Calify enviará la foto de tu comida, sin datos EXIF ni de ubicación, a `[PROVEEDOR DE IA]` para estimar sus calorías; el proveedor no usará tus datos para entrenar modelos y la foto no se guardará salvo que elijas guardarla. Sin ese consentimiento registras tus comidas a mano. `[COMPLETAR: proveedor, país, base de la transferencia internacional y plazo de retención del proveedor; no publicar hasta elegirlo y verificarlo.]`
```

- Línea 39:

```text
| Cuenta y datos de uso | Mientras dure el servicio; al eliminar tu cuenta se borran de inmediato de la base de datos y de los respaldos dentro de 30 días, salvo la facturación y los registros de seguridad y acceso (filas de abajo) |
```

- Línea 52:

```text
- **Cómo:** escribe a privacidad@hefesto-studio.cl indicando qué derecho ejerces. Podremos pedirte verificar tu identidad, solo con los datos necesarios.
```

- Línea 55:

```text
- **Límites:** algunos datos (p. ej. tributarios) debemos conservarlos por ley; los respaldos se eliminan dentro de 30 días.
```

- Línea 67:

```text
Hefesto SpA · RUT `[RUT]` · `[DOMICILIO]` · privacidad@hefesto-studio.cl.
```

**Cambios en `resources/legal/borradores/terminos-servicio.md`.** Cada línea indicada se reemplaza COMPLETA por el contenido exacto del bloque `text` que la sigue (sin agregar ni quitar comillas invertidas, espacios ni signos). Las demás líneas no se tocan.

- Línea 7:

```text
**Prestador:** Hefesto SpA, RUT `[RUT]`, domicilio `[DOMICILIO]`, contacto `[CORREO DE CONTACTO]` (en adelante, "nosotros").
```

- Línea 10: se borra solo esa línea (el `[REVISAR CÉSAR: qué persona jurídica …]`); no se borra ninguna línea en blanco.

- Línea 23:

```text
3.1 **Prueba.** Los primeros 14 días desde que creas tu cuenta son gratis y no te pedimos ningún medio de pago para empezar.
```

- Línea 24:

```text
3.2 Al terminar la prueba, para seguir usando Calify eliges un plan y lo pagas en la pasarela; no hacemos cobros automáticos. Precios, moneda e impuestos: `[PRECIOS E IVA]`.
```

- Línea 31:

```text
4.3 **Borrado.** Al eliminar la cuenta, sus datos se borran de inmediato de la base de datos y de los respaldos dentro de 30 días, salvo lo indicado en el punto 4.4 y los registros de seguridad y acceso que describe la Política de privacidad.
```

- Línea 42:

```text
7.2 Los respaldos son una medida de recuperación ante fallas, **no un archivo histórico** ni sustituyen las copias propias del Usuario. Cada respaldo se conserva como máximo 30 días. `[COMPLETAR: frecuencia.]`
```

- Línea 62:

```text
Hefesto SpA · RUT `[RUT]` · `[DOMICILIO]` · `[CORREO DE CONTACTO]`.
```

**Cambio en `tests/Feature/Legal/ComandosLegalesTest.php:51`:** la línea `        ->and($privacidad)->toContain('[CORREO DE PRIVACIDAD]')` pasa a ser `        ->and($privacidad)->toContain('privacidad@hefesto-studio.cl')`. Nada más en ese archivo.

Los números de línea de los borradores son los de la base 2781858: aplicar los cambios de abajo hacia arriba para que no se corran. No tocar ningún otro `[REVISAR CÉSAR]`, `[COMPLETAR]` ni `[PLAZO]` (los decide César con su abogado). Las palabras «abogado» y «conocimiento cero» no pueden aparecer.

**CHANGELOG.md:** insertar inmediatamente después de la línea 10 (`- Devolución pendiente: …`), antes de la línea en blanco 11 y fuera de cualquier subsección `###`, la línea exacta:

```text
- Borradores legales: responsable Hefesto SpA, correo de privacidad, dominio calify.hefesto-studio.cl, 14 días de prueba sin medio de pago, borrado inmediato y respaldos en 30 días, y calorías por foto con IA solo con consentimiento aparte (proveedor pendiente).
```

**Orden obligatorio de la Tarea 1:** (a) crear `DecisionesEnBorradoresTest.php`; (b) registrar el rojo; (c) editar los dos borradores, `ComandosLegalesTest.php:51` y `CHANGELOG.md`; (d) registrar la verificación; (e) commit.

**Rojo** (antes de editar los borradores; debe fallar):
```
~/bin/carga-segura b-1-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_b1 tests/Feature/Legal/DecisionesEnBorradoresTest.php
```

**Verificación:**
```
~/bin/carga-segura b-1 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_b1 tests/Feature/Legal tests/Unit/NoPromesaDeConocimientoCeroTest.php
git diff --numstat 2781858 -- resources/legal/borradores/politica-privacidad.md | command grep -qE "^7[[:space:]]+8[[:space:]]"
git diff --numstat 2781858 -- resources/legal/borradores/terminos-servicio.md | command grep -qE "^6[[:space:]]+7[[:space:]]"
! command grep -qiE "crypto|shredding|borrado criptogr|abogado|conocimiento cero" resources/legal/borradores/politica-privacidad.md resources/legal/borradores/terminos-servicio.md
~/bin/carga-segura b-1-pint -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint tests/Feature/Legal/DecisionesEnBorradoresTest.php tests/Feature/Legal/ComandosLegalesTest.php
~/bin/carga-segura b-1-pint-test -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint --test tests/Feature/Legal/DecisionesEnBorradoresTest.php tests/Feature/Legal/ComandosLegalesTest.php
```

**Commit:** `git -c core.fsmonitor=false commit --only -m "docs(legal): los borradores fijan Hefesto SpA, el dominio, la prueba de 14 días sin medio de pago, el borrado con respaldos en 30 días y la IA de calorías solo con consentimiento aparte" -- resources/legal/borradores/politica-privacidad.md resources/legal/borradores/terminos-servicio.md tests/Feature/Legal/DecisionesEnBorradoresTest.php tests/Feature/Legal/ComandosLegalesTest.php CHANGELOG.md`

## Tarea 2: los respaldos de la propia aplicación se conservan como máximo 30 días

`config/backup.php:343-373` hoy conserva respaldos unos 2,5 años (7 días completos + 16 diarios + 8 semanales + 4 mensuales + 2 anuales). Esa limpieza la programa `routes/console.php:20-29` cuando no hay `ISLA_SLUG`. La política (B4) promete 30 días.

**Prueba de aceptación** (crear `tests/Feature/RespaldosEnTreintaDiasTest.php`, literal):

```php
<?php

use Illuminate\Console\Scheduling\Schedule;

it('los respaldos de la aplicación se conservan como máximo 30 días, como promete la política', function () {
    $estrategia = config('backup.cleanup.default_strategy');

    // La limpieza corre una vez al día (01:00) y el respaldo a las 01:30: 29 + 1 de margen = 30.

    expect($estrategia['keep_all_backups_for_days'] + $estrategia['keep_daily_backups_for_days'])->toBeLessThanOrEqual(29)
        ->and($estrategia['keep_weekly_backups_for_weeks'])->toBe(0)
        ->and($estrategia['keep_monthly_backups_for_months'])->toBe(0)
        ->and($estrategia['keep_yearly_backups_for_years'])->toBe(0);
});

it('la limpieza de respaldos está programada cada día antes del respaldo', function () {
    $eventos = collect(app(Schedule::class)->events());
    $limpieza = $eventos->first(fn ($e): bool => str_contains((string) $e->command, 'backup:clean'));
    $respaldo = $eventos->first(fn ($e): bool => str_contains((string) $e->command, 'backup:run'));

    expect($limpieza?->expression)->toBe('0 1 * * *')
        ->and($respaldo?->expression)->toBe('30 1 * * *');
});
```

**Cambio en `config/backup.php`** (solo valores, no se tocan los comentarios): `'keep_daily_backups_for_days' => 22,`, `'keep_weekly_backups_for_weeks' => 0,`, `'keep_monthly_backups_for_months' => 0,`, `'keep_yearly_backups_for_years' => 0,`. `keep_all_backups_for_days` queda en 7.

**Rojo** (antes del cambio; debe fallar el primer `it`; el segundo ya pasa hoy y queda como candado de la programación):
```
~/bin/carga-segura b-2-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_b2 tests/Feature/RespaldosEnTreintaDiasTest.php
```

**Verificación:**
```
~/bin/carga-segura b-2 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_b2 tests/Feature/RespaldosEnTreintaDiasTest.php
~/bin/carga-segura b-2-pint -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint config/backup.php tests/Feature/RespaldosEnTreintaDiasTest.php
~/bin/carga-segura b-2-pint-test -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint --test config/backup.php tests/Feature/RespaldosEnTreintaDiasTest.php
```

**CHANGELOG.md:** inmediatamente después de la viñeta `- Borradores legales: …` de la Tarea 1, la línea exacta:

```text
- Respaldos de la aplicación: se conservan como máximo 30 días (antes, hasta unos 2,5 años), lo que promete la política.
```

**Commit:** `git -c core.fsmonitor=false commit --only -m "fix(respaldos): la aplicación conserva sus respaldos 30 días, lo que promete la política" -- config/backup.php tests/Feature/RespaldosEnTreintaDiasTest.php CHANGELOG.md`

## Verificación final (la registra el arquitecto)

```
~/bin/carga-segura b-final -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_b_final tests/Feature/Legal tests/Feature/Calify tests/Feature/RespaldosEnTreintaDiasTest.php tests/Unit/NoPromesaDeConocimientoCeroTest.php
~/bin/carga-segura b-stan -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
~/bin/carga-segura b-pint -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint --test
~/bin/carga-segura b-rtf -- red-team-fuzzer --base 2781858 .
~/bin/carga-segura b-upd -- universal-pattern-detector --with-semgrep .
```

## Fuera de alcance

- La funcionalidad de calorías por foto con IA, su consentimiento, la prueba «IA solo con consentimiento» y cualquier cambio en `MealController`: spec de dev-24 y PR propio.
- Las líneas 30 (C1), 31 (C2), 53 (C3) y 58 (C4) de la política: van en sus propios PR.
- RUT, domicilio, correo de contacto de los términos, edad mínima, plazos de salud, de seguridad y tributarios, proveedores y transferencias internacionales: los decide César con su abogado (puntos A, en un archivo fuera del repo).
- El plazo de `activity_log` (registros de seguridad y acceso): queda como `[PLAZO]` en la fila de la política; la línea 39 y el 4.3 lo exceptúan del borrado inmediato.
- La suite completa no se corre en local (la imagen local no trae bash para `WorkflowDeDespliegueTest` y `HigieneDeDespliegueTest` da falsos rojos sin `APP_KEY`): corre en GitHub con `ci-github.sh` sobre el commit publicado.
- El redirect 301 de calify.cesarbugueno.dev y la retención de 30 días de restic: los hace dev-71 en infraestructura. Mientras esa retención no esté activa, César no aprueba ni publica estos textos.
- `DefaultStrategy` nunca borra el respaldo más nuevo: si `backup:run` deja de correr, ese queda. Lo avisa `backup:monitor` (08:30).
- Cualquier cambio en el flujo de cobros o en la PWA.
- El 4.1 («cancelar desde `[LUGAR DE CANCELACIÓN]`») y el punto 12 (renovación automática) de los términos deben reescribirse según el nuevo 3.2 (sin cobros automáticos) antes de aprobar: quedan para César con su abogado (punto A1).
- Una prueba de comportamiento de `backup:clean` con disco falso y archivos fechados: el candado de configuración más el de la programación cubren la decisión; la estrategia es la de spatie sin cambios (`DefaultStrategy`), cuyo cálculo verificó la crítica 5 contra `vendor/spatie/laravel-backup/src/Tasks/Cleanup/Strategies/DefaultStrategy.php:36,42-69`.

## Sellado sin una sexta crítica (6-dic)

Se sella con `ARQ_CRITICA_PLAN=0`. La crítica 5 de Opus dejó cinco objeciones: cuatro incorporadas (facturación en la fila 39, candado de marcadores y `numstat`, `use Schedule`, 4.1 y 12 anotados) y la prueba de comportamiento de `backup:clean` justificada arriba. Las rondas 3 a 5 ya no traían objeciones de diseño sino de redacción y cobertura. El revisor de la construcción es Copilot cuenta 2 (otra casa).

PLAN_LISTO
