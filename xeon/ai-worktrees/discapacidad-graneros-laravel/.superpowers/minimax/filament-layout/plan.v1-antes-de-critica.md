# Plan: re-sincronizar el override del layout de Filament con 5.12.1 — discapacidad-graneros

Rama `bugfix/claude-laravel-13441-20261128` (HEAD `6bb1cab`), worktree
`/home/cesar/ai-worktrees/discapacidad-graneros-laravel`, PR muni-graneros/discapacidad-graneros #143.
**Solo local:** un commit local, sin push ni PR (los publica el arquitecto).

## Diagnóstico

El CI del PR #143 está rojo solo por `Tests\Feature\Seguridad\OverrideDeLayoutDeFilamentTest`. No es un defecto del
test: es el candado avisando de que el paquete cambió y hay que volver a copiar el layout.

Medido en el worktree (sha256sum y diff, 29-nov):

| Archivo | sha256 |
|---|---|
| `resources/views/vendor/filament-panels/components/layout/base.blade.php` (override, copia de 5.10.2) | `fdce60785520b7265116d9891f83e5b8fd00a9154dd8b9ff06f0e236df895d52` |
| `vendor/filament/filament/resources/views/components/layout/base.blade.php` (paquete, v5.12.1 según `composer.lock`) | `fb1f134a6d4cc424eb81f6b421a5c55f36fc9c4479a4333c53f1f77eef73ef65` |

- `tests/Feature/Seguridad/OverrideDeLayoutDeFilamentTest.php:23` fija `SHA256_DEL_LAYOUT_DE_FILAMENT` en `fdce6078…`
  (huella del paquete 5.10.2). El override tiene exactamente esa huella: es la copia sin modificar de 5.10.2.
- Falla `:67-73` («el layout del paquete no cambió desde que se copió»): el paquete ahora da `fb1f134a…`.
- Falla `:61-65` («el override es copia exacta del layout del paquete»): `fdce6078…` ≠ `fb1f134a…`.
- Siguen en verde `:42`, `:48` y `:75` (existe, es el que se dibuja, todos los `<script>` llevan nonce).

Diferencia completa entre el override (5.10.2) y el paquete (5.12.1): seis líneas, ninguna de seguridad.

| Línea | 5.10.2 (override actual) | 5.12.1 (paquete) |
|---|---|---|
| 22, 106, 166 | `filament()->hasDarkModeForced()` | `filament()->isDarkModeForced()` |
| 86 | `--mono-font-family` | `--font-family-mono` |
| 87 | `--serif-font-family` | `--font-family-serif` |
| 89 | `--collapsed-sidebar-width` | `--sidebar-collapsed-width` |

`hasDarkModeForced()` sigue existiendo en 5.12.1 pero está marcado `@deprecated`
(`vendor/filament/filament/src/Panel/Concerns/HasDarkMode.php:35-41`), así que el override viejo no rompe en PHP; sí
deja al panel declarando los nombres viejos de las variables CSS mientras el resto del paquete ya es 5.12.1.

La clave de `localStorage` **no** cambia en este salto: el override actual ya usa `filament:theme:mode` (líneas 104,
108 y 114), igual que el paquete. Ese renombre llegó en 5.10.2 y ya está absorbido
(`e2e/tests/calendario-reagendar.spec.ts:761` lo documenta).

**Qué aporta de seguridad el override.** Ninguna modificación de contenido: es copia byte a byte del paquete (lo exige
el test `:61`). Lo que aporta es fijar el layout para que la política de contenido sin `'unsafe-inline'`
(`app/Support/Csp/PoliticaDeContenido.php:52-56` y `:102`) no dependa de lo que haga el paquete: el layout toma el
nonce con `$cspNonce = Vite::cspNonce();` (línea 13) y lo pone en sus cinco `<script>` en línea. En 5.12.1 siguen
siendo cinco y los cinco lo llevan (líneas 103, 107, 111, 156-159 y 166-167 del paquete). Por eso la re-sincronización
es una copia exacta, sin parche encima; no hay nada que re-aplicar a mano.

## Patrones de diseño (Refactoring Guru)

No. Es re-copiar una vista del paquete y actualizar la huella de su candado.

## Tarea 1: re-copiar el layout 5.12.1 y actualizar el candado

Rojo de partida (ya existe, no hay que escribirlo): el test del override falla con 2 pruebas en rojo sobre `6bb1cab`.
Registrarlo con `--rojo` antes de tocar nada (comando en «Verificación»).

1. Copia exacta, con `cp`, sin abrir ni reformatear el archivo (cualquier byte distinto rompe el test `:61`):
   `cp vendor/filament/filament/resources/views/components/layout/base.blade.php resources/views/vendor/filament-panels/components/layout/base.blade.php`
2. Comprobar que el paquete instalado es el esperado antes de fijar la huella:
   `sha256sum vendor/filament/filament/resources/views/components/layout/base.blade.php` debe dar
   `fb1f134a6d4cc424eb81f6b421a5c55f36fc9c4479a4333c53f1f77eef73ef65`. Si da otra cosa, `vendor/` no corresponde a
   `composer.lock` (filament/filament v5.12.1): detenerse y reportarlo, no fijar una huella distinta.
3. En `tests/Feature/Seguridad/OverrideDeLayoutDeFilamentTest.php`:
   - línea 23: `SHA256_DEL_LAYOUT_DE_FILAMENT` pasa a `'fb1f134a6d4cc424eb81f6b421a5c55f36fc9c4479a4333c53f1f77eef73ef65'`;
   - comentario de cabecera, líneas 9 y 20: `v5.10.2` pasa a `v5.12.1` (es la versión de la que se copió);
   - añadir, tras `RUTA_DEL_OVERRIDE`, la constante `const GUIONES_EN_LINEA_DEL_LAYOUT = 5;` con un comentario de una
     línea que diga que es la cantidad de `<script>` en línea del layout copiado y que se recuenta al re-sincronizar;
   - añadir al final del archivo el test de aceptación de abajo, tal cual.
4. No se toca nada más: ni `app/`, ni la política de contenido, ni otros tests.

Test de aceptación nuevo (asegura que la protección sigue presente y que no se pierde ni se cuela un guion):

```php
it('el override toma el nonce de Vite y lo pone en cada uno de sus guiones en línea', function (): void {
    $contenido = (string) file_get_contents(base_path(RUTA_DEL_OVERRIDE));

    expect($contenido)->toContain('$cspNonce = Vite::cspNonce();',
        'El override ya no toma el nonce de Vite: los <script> quedarían etiquetados con una variable vacía.');

    preg_match_all('/<script\b[^>]*>/i', $contenido, $coincidencias);

    expect($coincidencias[0])->toHaveCount(GUIONES_EN_LINEA_DEL_LAYOUT,
        'Cambió la cantidad de <script> en línea del layout. Revisá uno por uno que lleven nonce y actualizá GUIONES_EN_LINEA_DEL_LAYOUT.');

    foreach ($coincidencias[0] as $etiqueta) {
        expect($etiqueta)->toContain('nonce="{{ $cspNonce }}"',
            'Un <script> del override no usa el nonce de la política: el navegador lo bloquea en silencio.');
    }
});
```

Este test nace en verde (5.10.2 y 5.12.1 cumplen los dos): es un candado de regresión, no el rojo de la tarea.
Para probar que detecta la regresión, el constructor quita a mano el atributo `nonce` de un `<script>` del override,
corre el test, confirma que falla, y **restaura el archivo con el mismo `cp` del paso 1** antes de seguir. Esa
comprobación se reporta en el informe; no se commitea el archivo mutilado.

Criterio de aceptación: las 6 pruebas del archivo en verde (las 5 existentes y la nueva); `git diff` del override
contra el paquete vacío; solo cambian los dos archivos de la tarea.

Commit local (uno solo, mensaje en español, sin atribución a IA ni `Co-Authored-By`):

```
git -c core.fsmonitor= commit --only -m "fix(csp): re-sincroniza el override del layout de Filament con 5.12.1" -m "El candado OverrideDeLayoutDeFilamentTest fallaba porque filament/filament pasó de 5.10.2 a 5.12.1 y su layout cambió (isDarkModeForced y los nombres de tres variables CSS). Se vuelve a copiar tal cual y se actualiza la huella. Los cinco guiones en línea siguen llevando el nonce; un test nuevo fija esa cantidad y el origen del nonce." -- resources/views/vendor/filament-panels/components/layout/base.blade.php tests/Feature/Seguridad/OverrideDeLayoutDeFilamentTest.php
```

### Verificación

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. PHP local es 8.4; el repo se prueba con PHP 8.5 mediante
`/home/cesar/ai-worktrees/dev26/php85` (contenedor sin red; este test no usa base de datos). Todo desde la raíz del
worktree y por `~/bin/carga-segura` (hace fila si el Xeon está cargado: esperar, no lanzar una segunda copia).

Rojo, antes del paso 1:

```
bash $S/verificar.sh filament-layout 1 --rojo '~/bin/carga-segura discapacidad-layout -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pest tests/Feature/Seguridad/OverrideDeLayoutDeFilamentTest.php'
```

Verde, después del commit:

1. `bash $S/verificar.sh filament-layout 1 '~/bin/carga-segura discapacidad-layout -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pest tests/Feature/Seguridad/OverrideDeLayoutDeFilamentTest.php'`
2. `bash $S/verificar.sh filament-layout 1 'cmp resources/views/vendor/filament-panels/components/layout/base.blade.php vendor/filament/filament/resources/views/components/layout/base.blade.php'`
3. `bash $S/verificar.sh filament-layout 1 '~/bin/carga-segura discapacidad-layout -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/phpstan analyse --memory-limit=2G'`
4. `bash $S/verificar.sh filament-layout 1 '~/bin/carga-segura discapacidad-layout -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pint --test'`
5. `bash $S/verificar.sh filament-layout 1 'test "$(git -c core.fsmonitor= diff --name-only 6bb1cab..HEAD | sort | tr "\n" " ")" = "resources/views/vendor/filament-panels/components/layout/base.blade.php tests/Feature/Seguridad/OverrideDeLayoutDeFilamentTest.php "'`

PHPStan analiza solo `app/` (`phpstan.neon:6-7`) y esta tarea no toca `app/`: un error ahí es previo a la tarea, se
reporta con su salida y no se corrige acá. Pint sí revisa `tests/`: el test editado tiene que pasar `--test`; si Pint
marca otros archivos que la tarea no tocó, se reporta y no se corrigen.

## Final

Registrar con `final`:

1. `bash $S/verificar.sh filament-layout final '~/bin/carga-segura discapacidad-layout -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pest tests/Feature/Seguridad/OverrideDeLayoutDeFilamentTest.php'`
2. `bash $S/verificar.sh filament-layout final 'red-team-fuzzer .'`
3. `bash $S/verificar.sh filament-layout final 'universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

- Push, PR, CI y cualquier cambio en `composer.json` o `composer.lock`.
- Modificar el contenido del layout (añadir o quitar nonces, hooks o estilos): el override es copia exacta.
- `app/Support/Csp/*` y sus comentarios que citan «v5.10.2» (`NonceParaVite.php:14`, `PoliticaDeContenido.php:52`):
  describen desde cuándo el paquete trae el nonce y siguen siendo ciertos.
- Los assets publicados en `public/` (ya republicados en `1f6b0ed`) y los specs E2E.
- Verificación visual del panel (ancho de la barra lateral colapsada, fuentes mono y serif, modo oscuro): queda para
  el CI/E2E del PR; este carril no levanta la aplicación.
- La suite completa de Pest y los fallos previos de la suite Unit en develop.
- `~/.claude` y los scripts del arquitecto.

PLAN_LISTO
