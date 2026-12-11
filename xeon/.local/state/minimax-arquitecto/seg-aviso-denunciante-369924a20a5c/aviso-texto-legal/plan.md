# Plan: el texto legal del correo queda como borrador detrás de un interruptor apagado

Rama `feature/claude-aviso-denunciante-20261124` (PR #316), worktree `~/ai-worktrees/seg-aviso-denunciante`, ya unida con
`origin/develop` (bec55033) en el commit 7dbaf2bb. Pedido de César: «deja el texto legal como borrador detrás de su
interruptor apagado (Jurídica lo entrega)».

## Diagnóstico

- `config/privacidad.php:116-123`: `aviso_correo_vecino` (texto de licitud, BORRADOR pendiente de Jurídica) y
  `version_aviso_correo_vecino` (`2026-11-24-borrador`). Hoy ese borrador se muestra SIEMPRE al vecino.
- `app/Data/Publico/FormularioDeDenunciaData.php:92` declara `public string $avisoCorreo` y `:149` lo llena con
  `(string) config('privacidad.aviso_correo_vecino')`.
- `resources/js/publico/components/denuncia/Formulario.tsx:691` pone `aria-describedby={campoId('avisar-licitud')}` en
  la casilla y `:704-706` pinta `<p id={campoId('avisar-licitud')}>{formulario.avisoCorreo}</p>` sin condición.
- `resources/views/denuncia/partials/formulario-sin-javascript.blade.php:236` (`aria-describedby`) y `:246` (`<p>`):
  lo mismo en el formulario sin JavaScript.
- `app/Services/Publico/RegistroDeDenunciaCiudadana.php:279` graba en `aviso_correo_version` la versión del borrador
  aunque el texto que vio el vecino haya sido solo la etiqueta de la casilla.
- `config/features.php` es donde nacen los interruptores Pennant (`FeaturesServiceProvider` los define todos desde ahí;
  `tests/Feature/InterruptoresDeFeaturesTest.php:50` exige que toda feature declarada la lea algún código).
- Tipos TS generados: `resources/js/consola/types/generated.d.ts:449` (`avisoCorreo: string`). Se regeneran con
  `php artisan typescript:transform` (CLAUDE.md:373-378: borrar antes el manifiesto
  `resources/js/consola/types/typescript-transformer-manifest.json` si el generador no reescribe). Nunca a mano.

Decisión del arquitecto: el interruptor gobierna **solo el texto legal** (párrafo de licitud y su versión), no el
aviso por correo, que ya existía antes del PR y sigue funcionando con la casilla como consentimiento. Apagado: no se
muestra el borrador y la versión grabada dice que el vecino vio solo la casilla. Encendido (cuando Jurídica entregue
el texto por `VECINO_AVISO_CORREO` y su versión por `VECINO_VERSION_AVISO_CORREO`): se muestra y se graba esa versión.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una condición sobre un interruptor Pennant ya existente como
  mecanismo, en tres puntos; no hay variación de comportamiento que encapsular.

## Tarea 1: interruptor `texto-legal-del-correo` (nace apagado)

Constructor: sonnet.

Archivos:
- `config/features.php`: agregar después de `'aviso-por-proximidad' => false,` (línea 257):
  ```php
  // Texto legal de la casilla «Avísame por correo» (spec 2026-11-24, aviso al
  // denunciante). Nace APAGADO: el texto de `privacidad.aviso_correo_vecino` es
  // un BORRADOR pendiente de Asesoría Jurídica y apagado no se muestra; la casilla
  // sigue siendo el consentimiento y se graba la versión `solo-casilla-2026-11-24`.
  // Se enciende cuando Jurídica entregue el texto (VECINO_AVISO_CORREO y
  // VECINO_VERSION_AVISO_CORREO en el .env): `php artisan feature texto-legal-del-correo encendida`.
  'texto-legal-del-correo' => false,
  ```
- `app/Data/Publico/FormularioDeDenunciaData.php`: `public ?string $avisoCorreo` y
  `avisoCorreo: Feature::active('texto-legal-del-correo') ? (string) config('privacidad.aviso_correo_vecino') : null`.
  Actualizar el comentario de la propiedad (null = borrador apagado).
- `app/Services/Publico/RegistroDeDenunciaCiudadana.php`: constante pública
  `public const VERSION_SOLO_CASILLA = 'solo-casilla-2026-11-24';` con docblock de una línea, y en `:279`:
  `'aviso_correo_version' => $quiereAvisoPorCorreo ? (Feature::active('texto-legal-del-correo') ? (string) config('privacidad.version_aviso_correo_vecino') : self::VERSION_SOLO_CASILLA) : null,`
  (`Laravel\Pennant\Feature` ya está importado, línea 29). Se puede extraer a un método privado `versionDelConsentimiento(): string`.
- `resources/js/publico/components/denuncia/Formulario.tsx`: `aria-describedby` solo si `formulario.avisoCorreo` es
  string no vacío (si no, `undefined`), y el `<p>` solo en ese caso. Ajustar el comentario JSX de `:701-703`.
- `resources/views/denuncia/partials/formulario-sin-javascript.blade.php`: `aria-describedby` y el `<p>` dentro de
  `@if (filled($formulario->avisoCorreo))`.
- `resources/js/consola/types/generated.d.ts`: regenerado → `avisoCorreo: string | null`.
- `config/privacidad.php:108-115`: el comentario agrega que el texto solo se muestra con `texto-legal-del-correo`
  encendido. `.env.example:864-868`: una línea que diga lo mismo. No cambiar los textos ni las versiones por defecto.

Tests (escribir primero, deben fallar antes del código):

En `tests/Feature/Publico/TextoDeLaCasillaDelCorreoTest.php`, los dos tests existentes que comprueban el texto legal
encienden el interruptor (`Feature::activate('texto-legal-del-correo');`) y se agregan:

```php
it('con el interruptor apagado el formulario React no recibe el borrador legal', function () {
    Feature::activate('denuncia-en-react');
    config(['privacidad.aviso_correo_vecino' => 'Texto de prueba de licitud del correo.']);

    expect(Feature::active('texto-legal-del-correo'))->toBeFalse();

    $this->get('/denuncia')->assertOk()->assertInertia(fn (Assert $pagina) => $pagina
        ->where('formulario.avisoCorreo', null));
});

it('con el interruptor apagado el formulario sin JavaScript no muestra el borrador legal pero sí la casilla', function () {
    config(['privacidad.aviso_correo_vecino' => 'Texto de prueba de licitud del correo.']);

    $this->get(route('denuncia.sin-js'))->assertOk()
        ->assertDontSee('Texto de prueba de licitud del correo.')
        ->assertDontSee('avisar-por-correo-licitud')
        ->assertSee('cuando la central revise mi aviso, cuando una patrulla vaya en camino y cuando se cierre.');
});
```

En `tests/Feature/Vecino/ConsentimientoDelCorreoTest.php`: el test de `:56` enciende el interruptor
(`Feature::activate('texto-legal-del-correo');`, importar `Laravel\Pennant\Feature` si falta) y se agrega, con el mismo
helper/forma de envío que usa ese test:

```php
it('con el interruptor apagado graba que el vecino vio solo la casilla', function () {
    config(['privacidad.version_aviso_correo_vecino' => 'v-prueba-1']);
    // mismo envío con la casilla marcada que el test de la línea 56
    // ...
    expect($incidente->aviso_correo_consentido_en)->not->toBeNull()
        ->and($incidente->aviso_correo_version)->toBe(\App\Services\Publico\RegistroDeDenunciaCiudadana::VERSION_SOLO_CASILLA);
});
```

En `resources/js/publico/components/denuncia/Formulario.test.tsx`: un test nuevo que renderiza con
`avisoCorreo: null` y comprueba que la casilla «Avísame por correo» existe, no tiene `aria-describedby` y no aparece el
párrafo de licitud; y que con el texto (fixture actual) la casilla sí lo tiene. Las otras fixtures
(`Denuncia.test.tsx`, `Formulario.errores.test.tsx`, `Denuncia.emergencia.test.tsx`) no se tocan salvo que `tsc` lo exija.

Verificación (cada comando con `bash $S/verificar.sh aviso-texto-legal 1 '<comando>'`; Pest y PHPStan SIEMPRE dentro de
`flock /home/cesar/ai-worktrees/_planes/seg-suite.lock`, con la base propia del carril):

```bash
flock /home/cesar/ai-worktrees/_planes/seg-suite.lock bash -c '. /home/cesar/ai-worktrees/_planes/seg-aviso/env.sh && nice -n 10 ./vendor/bin/pest --compact tests/Feature/Publico/TextoDeLaCasillaDelCorreoTest.php tests/Feature/Vecino tests/Feature/InterruptoresDeFeaturesTest.php tests/Feature/DocumentacionAlDiaTest.php'
flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
npx vitest run resources/js/publico
npx tsc --noEmit
./vendor/bin/pint --test app config tests
```
(La ruta de `DocumentacionAlDiaTest.php` puede estar en otra carpeta de `tests/`: usar la real.) Salida esperada: todo 0.

Criterios de aceptación:
- Interruptor declarado apagado; apagado, ningún formulario muestra el borrador ni referencia su id; encendido, igual que hoy.
- La casilla, su etiqueta y el envío del correo no cambian con el interruptor.
- La versión grabada es `solo-casilla-2026-11-24` apagado y `privacidad.version_aviso_correo_vecino` encendido.
- `generated.d.ts` regenerado por el comando, no a mano.
- Commit local: `git commit --only -m 'feat(vecino): el texto legal del correo queda como borrador tras su interruptor apagado' -- <rutas>`
  en español, SIN atribución a IA (ni Co-Authored-By ni Claude-Session). Sin `--no-verify`.

## Tarea 2: documentación del interruptor

Constructor: haiku.

Archivos: `docs/DESPLIEGUE.md` (en la sección donde se listan los interruptores de la PWA/vecino o, si no hay, junto a
la fila de `VECINO_VERSION_AVISO_PUSH`, ~línea 1099: una fila/línea para `texto-legal-del-correo` que diga qué hace
apagado y cómo se enciende tras recibir el texto de Jurídica), `docs/PENDIENTE.md` (un ítem: «Texto legal de la
casilla del correo: Jurídica entrega VECINO_AVISO_CORREO y su versión; luego encender `texto-legal-del-correo`»), y
`CHANGELOG.md` (una línea en la sección sin publicar). Si `docs/manual/roles/vecino.md` o
`docs/manual/funcional/catalogo-tareas.*` citan el párrafo de licitud como visible siempre, aclarar que aparece cuando
Jurídica lo aprueba. Comprobar con `DocumentacionAlDiaTest` (mismo `flock`).

Verificación: `bash $S/verificar.sh aviso-texto-legal 2 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock bash -c ". /home/cesar/ai-worktrees/_planes/seg-aviso/env.sh && ./vendor/bin/pest --compact <ruta real de DocumentacionAlDiaTest.php>"'`. Salida 0.
Commit `docs: ...` con `git commit --only`, sin atribución.

## Verificación final

`bash $S/verificar.sh aviso-texto-legal final 'red-team-fuzzer .'` y
`bash $S/verificar.sh aviso-texto-legal final 'universal-pattern-detector --with-semgrep .'`.

## Fuera de alcance

- Redactar el texto legal definitivo (Jurídica).
- Apagar o condicionar el aviso por correo, la baja, el registro o el tope.
- Tocar la migración renombrada, `routes/console.php`, `phpunit.xml` (tiene `skip-worktree` con la base propia: no
  commitearlo), push, PR o `gh`.
- `pkill -f`, `reset`, `rebase`, `stash`, cambiar de rama.

PLAN_LISTO
