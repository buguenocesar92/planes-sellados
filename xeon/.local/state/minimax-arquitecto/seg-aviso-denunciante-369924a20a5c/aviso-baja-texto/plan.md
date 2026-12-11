# Plan: la página de baja confirmada no promete lo que el sistema no hace

Rama `feature/claude-aviso-denunciante-20261124`, worktree `~/ai-worktrees/seg-aviso-denunciante`. Hallazgo de la
verificación en navegador (2026-11-27).

## Diagnóstico

- `resources/views/vecino/baja-correo-lista.blade.php:14-17` dice: «Si más adelante quieres volver a recibirlos, marca
  la casilla del aviso por correo al hacer una denuncia nueva.»
- Eso es falso desde el commit ac91f92d: `app/Services/Publico/RegistroDeDenunciaCiudadana.php` («La baja del correo NO
  se levanta acá») y el test `tests/Feature/Vecino/BajaDeCorreoDelVecinoTest.php:124` («una denuncia nueva con la
  casilla marcada NO levanta una baja existente»). La spec `docs/superpowers/specs/2026-11-24-aviso-al-denunciante-design.md`
  dice: «Para volver a suscribirse, el vecino escribe al correo de contacto de privacidad».
- El correo de contacto es `config('privacidad.correo_contacto')` (`config/privacidad.php:45`).
- `tests/Feature/Vecino/BajaDeCorreoDelVecinoTest.php:96-99` hace el POST firmado y comprueba la frase de éxito.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es corregir un texto de una vista.

## Tarea 1: texto veraz en la baja confirmada

Constructor: haiku.

Archivos: `resources/views/vecino/baja-correo-lista.blade.php`, `tests/Feature/Vecino/BajaDeCorreoDelVecinoTest.php`.

Test (primero; debe fallar antes del cambio). Agregar en `BajaDeCorreoDelVecinoTest.php`, usando los mismos helpers
que el test de la línea 96 (`bajaUrl($aviso)` y la forma en que ese test crea `$aviso`):

```php
it('la baja confirmada dice cómo volver a suscribirse sin prometer que una denuncia nueva la levanta', function () {
    config(['privacidad.correo_contacto' => 'privacidad@ejemplo.cl']);
    // $aviso creado igual que en el test «el POST firmado da de baja la dirección…»

    $this->post(bajaUrl($aviso))->assertOk()
        ->assertSee('privacidad@ejemplo.cl')
        ->assertDontSee('al hacer una denuncia nueva');
});
```

Vista: reemplazar el párrafo por
`Si más adelante quieres volver a recibirlos, escríbenos a <a class="volver" href="mailto:{{ $correo }}">{{ $correo }}</a>.`
con `$correo = (string) config('privacidad.correo_contacto')` resuelto en la vista con `@php` o, mejor, pasado desde
`BajaDeCorreoController::confirmar` (`app/Http/Controllers/Vecino/BajaDeCorreoController.php:32-40`) como
`view('vecino.baja-correo-lista', ['correoContacto' => ...])`. El enlace hereda el estilo de la clase existente del
layout (`volver` u otra ya definida en `resources/views/consulta/layout.blade.php`); no agregar CSS nuevo.

Verificación (con `bash $S/verificar.sh aviso-baja-texto 1 '<comando>'`; Pest y PHPStan SIEMPRE bajo el `flock`):

```bash
flock /home/cesar/ai-worktrees/_planes/seg-suite.lock bash -c '. /home/cesar/ai-worktrees/_planes/seg-aviso/env.sh && nice -n 10 ./vendor/bin/pest --compact tests/Feature/Vecino tests/Feature/DocumentacionAlDiaTest.php'
flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
./vendor/bin/pint --test app tests
```
Y la final: `bash $S/verificar.sh aviso-baja-texto final 'red-team-fuzzer .'` y
`bash $S/verificar.sh aviso-baja-texto final 'universal-pattern-detector --with-semgrep .'`. Todo sale 0.

Criterios de aceptación: la página ya no dice que una denuncia nueva levanta la baja; muestra el correo de contacto
de privacidad como enlace `mailto:`; el test nuevo falló antes y pasa después. Commit
`git commit --only -m 'fix(vecino): la baja confirmada indica el correo de privacidad para volver a suscribirse' -- <rutas>`,
en español, sin atribución a IA, sin `--no-verify`.

## Fuera de alcance

Cambiar la lógica de la baja, el GET de confirmación, el layout, `phpunit.xml` (skip-worktree con base propia), push,
PR, `gh`, `pkill -f`, `reset`, `rebase`, `stash`, cambiar de rama.

PLAN_LISTO
