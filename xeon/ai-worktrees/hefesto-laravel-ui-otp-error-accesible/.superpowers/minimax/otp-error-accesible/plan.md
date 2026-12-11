# Plan: el `otp-input` nombra su grupo y comunica el error (A4)

Repo: `hefesto-laravel-ui` (Hefesto). Rama `bugfix/claude-otp-input-error-accesible`, base `origin/develop`.
Origen: hallazgo A4 de `~/Dev/reports/personal/auditoria-hefesto-medias-tablero-20261201.md` (WCAG 1.3.1, 3.3.1, 3.3.2, 4.1.2). Cerrarlo en el kit cierra también A11Y-3 de hefesto-scaffold y A1 de hefesto-portal cuando suban de versión.

## Diagnóstico

- `resources/views/components/otp-input.blade.php:1-4`: las únicas props son `length` y `name`. No hay etiqueta, ayuda ni error.
- `:9-29`: el contenedor no tiene `role="group"` ni nombre accesible. Un lector de pantalla oye «Dígito 1» sin saber de qué código se trata.
- `:32-41`: las casillas no llevan `aria-invalid` ni `aria-describedby`. La pantalla de MFA que consume el componente solo puede mostrar el error fuera de él, sin relación programática.
- No hay manejo de foco: tras un código rechazado el foco queda donde estaba (la última casilla, con el código borrado o no).
- Patrón a seguir, ya probado en el kit: `resources/views/components/input.blade.php:29-62` (id determinista, encadenar `aria-describedby`) y `:135-146` (región viva presente desde el primer render, error con icono, `--hf-danger-fg` sobre `--hf-danger-bg`). Su candado es `tests/CamposConErrorTest.php`.

## Diseño (decidido por el arquitecto)

Props nuevas, todas opcionales, sin romper a quien ya usa el componente:

| Prop | Por omisión | Efecto |
|---|---|---|
| `label` | `'Código de verificación'` | Nombre del grupo. Se emite en un `<span id="{id}-label">` |
| `labelHidden` | `false` | Si es true, la etiqueta lleva la clase `hf-sr` (solo lector) |
| `hint` | `null` | Ayuda bajo las casillas, `id="{id}-hint"` |
| `error` | `null` | Mensaje de error en texto, `id="{id}-error"` |

Reglas:

1. **Id determinista**, nunca `uniqid()`: manda el `id` del consumidor; si no viene, `hf-otp-` + `name` saneado con la misma regla de `input.blade.php:36-38`. El `id` se saca de la bolsa de atributos y va en el contenedor del grupo.
2. **Grupo**: el contenedor que hoy lleva `x-data` pasa a tener `role="group"`, `aria-labelledby="{id}-label"` y `aria-describedby` con (en este orden) el `aria-describedby` del consumidor, el id de la ayuda si hay ayuda y el id del error si hay error. Sin ninguno de los tres no se emite el atributo.
3. **Casillas**: `aria-label="Dígito N de L"`. Con error, TODAS llevan `aria-invalid="true"` y la clase `hf-otp--error` (borde `var(--hf-field-border-error)`); la PRIMERA lleva además `aria-describedby="{id}-error"` (así el error se oye al recibir el foco aunque el lector no anuncie la descripción del grupo). Sin error no se emite `aria-invalid` ni esa clase.
4. **Error en texto**, mismo marcado que `input.blade.php:139-145`: icono `aria-hidden` + texto, `color:var(--hf-danger-fg)` sobre `background:var(--hf-danger-bg)`. Vive dentro de una región `role="status" aria-live="polite"` con `min-height:15px` que existe SIEMPRE, haya o no error (el error llega por Livewire sin recarga). La ayuda y el error conviven.
5. **Foco al error**: el `<span>` del error lleva `x-init="$nextTick(() => enfocarPrimera())"`: Alpine lo ejecuta en el render inicial y también cuando Livewire inserta el nodo. Además, en el `$watch('value')` existente: si el valor nuevo queda vacío y el contenedor tiene `data-hf-otp-error="1"`, se llama a `enfocarPrimera()` (cubre el segundo código rechazado, cuando el consumidor limpia el código y el nodo del error no se vuelve a crear). `enfocarPrimera()` es un método nuevo del `x-data` que hace `this.$refs.d0?.focus()`. El contenedor emite `data-hf-otp-error="1"` solo con error.
6. La etiqueta, las casillas y la región viva quedan dentro de un envoltorio en columna; la fila de casillas conserva `display:flex;gap:9px;`. `x-modelable="value"`, el `<input type="hidden">`, el pegado y el retroceso NO cambian de comportamiento. `{{ $attributes }}` (incluido `wire:model`) sigue aplicándose al elemento que tiene `x-data` y `x-modelable`.
7. La clase `.hf-sr` se define en el `<style>` del componente (misma regla que `input.blade.php:151`), porque el otp puede usarse sin ningún `input` en la página. El `<style>` sigue con `Nonce::attr()` y dentro de `@once`.
8. `label`, `hint` y `error` se imprimen SIEMPRE con `{{ }}` (escapados). Nada de `{!! !!}` salvo el nonce que ya existe.

## Patrones de diseño (Refactoring Guru)

No. No amerita ningún patrón. Es una plantilla Blade con cuatro props nuevas y un método de Alpine; no hay jerarquía de objetos ni variación de algoritmo. Extraer la región de error compartida con `input`/`select` a un componente común sería un Template/Composite prematuro para dos usos y queda fuera de alcance.


## Tarea 1 — Grupo con nombre, error en texto y foco

Archivos: `resources/views/components/otp-input.blade.php` (modificar), `tests/OtpInputErrorAccesibleTest.php` (crear, contenido exacto de abajo), `workbench/resources/views/formulario.blade.php` (opcional: no hace falta tocarlo), `CHANGELOG.md` (una entrada en la sección sin publicar: «`otp-input`: etiqueta de grupo, ayuda, error en texto con `aria-invalid` y `aria-describedby`, y foco a la primera casilla al fallar (A4)»). Si existe documentación de props generada (`npm run registro`, `docs/`), actualizarla solo si algún test de la suite lo exige.

Orden TDD: crear el test, verlo rojo, implementar, verde, suite completa, commit.

### Test de aceptación (`tests/OtpInputErrorAccesibleTest.php`, copiar tal cual)

```php
<?php

use Illuminate\Support\Facades\Blade;

/*
| A4 de la auditoría de medias (2026-12-01): el campo de código de un solo uso
| de la pantalla de MFA no nombraba su grupo ni comunicaba el error.
| WCAG 2.2 AA: 1.3.1, 3.3.1, 3.3.2, 4.1.2 y 4.1.3.
*/

function otpHf(string $atributos = ''): string
{
    return Blade::render('<x-hefesto::otp-input '.$atributos.' />');
}

/** Devuelve las etiquetas <input> visibles (sin la oculta) en orden. */
function otpCasillas(string $html): array
{
    preg_match_all('/<input\b[^>]*class="[^"]*\bhf-otp\b[^"]*"[^>]*>/s', $html, $m);

    return $m[0];
}

it('el grupo tiene rol y se nombra con su etiqueta visible', function () {
    $html = otpHf('name="codigo"');

    expect(preg_match('/<div\b[^>]*\brole="group"[^>]*>/s', $html, $grupo))->toBe(1);
    expect($grupo[0])->toContain('id="hf-otp-codigo"')
        ->toContain('aria-labelledby="hf-otp-codigo-label"')
        ->toContain('x-modelable="value"');
    expect(preg_match('/<span\b[^>]*id="hf-otp-codigo-label"[^>]*>\s*Código de verificación\s*<\/span>/su', $html))->toBe(1);
});

it('la etiqueta se puede cambiar y ocultar a la vista sin quitarla del lector', function () {
    $html = otpHf('name="codigo" label="Código del correo" label-hidden');

    expect(preg_match('/<span\b[^>]*id="hf-otp-codigo-label"[^>]*>/s', $html, $etiqueta))->toBe(1);
    expect($etiqueta[0])->toContain('hf-sr');
    expect($html)->toContain('Código del correo')
        ->toContain('.hf-sr {');
});

it('cada casilla dice su posición dentro del total', function () {
    $casillas = otpCasillas(otpHf('name="codigo" :length="4"'));

    expect($casillas)->toHaveCount(4);
    expect($casillas[0])->toContain('aria-label="Dígito 1 de 4"');
    expect($casillas[3])->toContain('aria-label="Dígito 4 de 4"');
});

it('sin error no marca nada como inválido pero la región viva ya existe', function () {
    $html = otpHf('name="codigo"');

    expect($html)->not->toContain('aria-invalid')
        ->not->toContain('hf-otp--error"')
        ->not->toContain('data-hf-otp-error')
        ->not->toContain('aria-describedby')
        ->not->toContain('id="hf-otp-codigo-error"');
    expect(preg_match('/<div\b[^>]*role="status"[^>]*aria-live="polite"[^>]*>/s', $html))->toBe(1);
});

it('con error lo escribe en texto y lo asocia al grupo y a la primera casilla', function () {
    $html = otpHf('name="codigo" error="El código no es válido o ya venció."');

    expect(preg_match('/<div\b[^>]*\brole="group"[^>]*>/s', $html, $grupo))->toBe(1);
    expect($grupo[0])->toContain('aria-describedby="hf-otp-codigo-error"')
        ->toContain('data-hf-otp-error="1"');

    expect(preg_match('/<span\b[^>]*id="hf-otp-codigo-error"[^>]*>.*?El código no es válido o ya venció\..*?<\/span>/su', $html, $error))->toBe(1);
    expect($error[0])->toContain('var(--hf-danger-fg)')
        ->toContain('var(--hf-danger-bg)')
        ->toContain('aria-hidden="true"')
        ->toContain('enfocarPrimera()');

    $casillas = otpCasillas($html);
    expect($casillas)->toHaveCount(6);

    foreach ($casillas as $casilla) {
        expect($casilla)->toContain('aria-invalid="true"')->toContain('hf-otp--error');
    }

    expect($casillas[0])->toContain('aria-describedby="hf-otp-codigo-error"');
    expect($casillas[1])->not->toContain('aria-describedby');
});

it('la región viva del error está presente y contiene el mensaje', function () {
    $html = otpHf('name="codigo" error="Código incorrecto."');

    expect(preg_match('/<div\b[^>]*role="status"[^>]*aria-live="polite"[^>]*>(.*?)<\/div>/su', $html, $region))->toBe(1);
    expect($region[1])->toContain('id="hf-otp-codigo-error"');
});

it('la ayuda y el error conviven y se encadenan con la descripción del consumidor', function () {
    $html = otpHf('name="codigo" hint="Revisa tu correo." error="Código incorrecto." aria-describedby="aviso-externo"');

    expect(preg_match('/<div\b[^>]*\brole="group"[^>]*>/s', $html, $grupo))->toBe(1);
    expect($grupo[0])->toContain('aria-describedby="aviso-externo hf-otp-codigo-hint hf-otp-codigo-error"');
    expect(substr_count($grupo[0], 'aria-describedby='))->toBe(1);
    expect($html)->toContain('id="hf-otp-codigo-hint"')->toContain('Revisa tu correo.');
});

it('respeta el id del consumidor y sanea un name con notación de arreglo', function () {
    expect(otpHf('name="codigo" id="mfa"'))->toContain('id="mfa"')
        ->toContain('aria-labelledby="mfa-label"')
        ->not->toContain('hf-otp-codigo');

    $html = otpHf('name="pasos[0][codigo]"');
    expect(preg_match('/\brole="group"[^>]*\bid="(hf-otp-[A-Za-z0-9_-]+)"|\bid="(hf-otp-[A-Za-z0-9_-]+)"[^>]*\brole="group"/s', $html, $m))->toBe(1);
    expect($html)->toContain('name="pasos[0][codigo]"');
});

it('el error y la etiqueta se imprimen escapados', function () {
    $html = Blade::render(
        '<x-hefesto::otp-input name="codigo" :label="$l" :error="$e" :hint="$h" />',
        ['l' => '<b>x</b>', 'e' => '<script>alert(1)</script>', 'h' => '<img src=x onerror=alert(1)>']
    );

    expect($html)->not->toContain('<script>alert(1)</script>')
        ->not->toContain('<b>x</b>')
        ->not->toContain('<img src=x')
        ->toContain('&lt;script&gt;');
});

it('el foco vuelve a la primera casilla cuando el código se limpia con error', function () {
    $html = otpHf('name="codigo" error="Código incorrecto."');

    expect($html)->toContain('enfocarPrimera(){')
        ->toContain('hfOtpError');
    expect(preg_match('/\.hf-otp--error\s*\{[^}]*var\(--hf-field-border-error\)/s', $html))->toBe(1);
});

it('sigue enlazándose con wire:model y conserva el input oculto', function () {
    $html = otpHf('name="codigo" wire:model="codigo"');

    expect(preg_match('/<div\b[^>]*\brole="group"[^>]*>/s', $html, $grupo))->toBe(1);
    expect($grupo[0])->toContain('wire:model="codigo"');
    expect($html)->toContain('<input type="hidden" name="codigo" :value="code">');
});
```

Notas para que el test sea alcanzable:
- El `<div role="group">` es el MISMO elemento que lleva `x-data`, `x-modelable`, `id`, `data-hf-otp-error` y los `$attributes` del consumidor. Como el `x-data` contiene `>` (en `=>`), las expresiones `[^>]*` de los tests exigen que `role`, `id`, `aria-labelledby`, `aria-describedby`, `data-hf-otp-error`, `x-modelable` y los `$attributes` vayan ANTES del atributo `x-data` en la etiqueta. Emitir `x-data` al final de la etiqueta de apertura.
- En el `$watch('value')`, leer el estado de error con `this.$root.dataset.hfOtpError` (de ahí la cadena `hfOtpError` que busca el test).
- El método se declara literalmente como `enfocarPrimera(){`.
- La fila de casillas y la región viva son `<div>` sin otros `<div>` anidados dentro de la región viva (el test captura hasta el primer `</div>`).

Verificación de la tarea:

```
vendor/bin/pest tests/OtpInputErrorAccesibleTest.php
```
Esperado: 11 pruebas en verde. Antes de implementar: rojo (registrar con `--rojo`).

```
vendor/bin/pest
vendor/bin/phpstan analyse --memory-limit=2G
vendor/bin/pint --test
```
Esperado: los tres con salida 0. Si un test existente de registro/vitrina/documentación falla por las props nuevas, regenerar lo que ese test indique (`npm run registro`) y commitearlo en la misma tarea. No se modifica ningún test existente salvo que afirme literalmente el `aria-label="Dígito N"` antiguo; en ese caso se actualiza a la forma nueva y se dice en el reporte.

Commit (español, sin atribución a IA): `fix(a11y): el otp-input nombra su grupo y comunica el error en texto`
con `git commit --only -- <rutas>`.

## Fuera de alcance

- A1, A2, A3 y S3 del mismo tablero (carriles aparte).
- Limitar intentos del OTP (es del paquete de MFA, dueño dev-88).
- Publicar versión, tag, push o PR: lo hace el arquitecto tras la revisión.
- Cambiar el comportamiento de pegado, retroceso o `x-modelable`.
- Tocar `input.blade.php` u otros componentes.
- El constructor no define variables `CARGA_*` ni toca `.githooks`, `.env` ni los scripts de la skill.

PLAN_LISTO
