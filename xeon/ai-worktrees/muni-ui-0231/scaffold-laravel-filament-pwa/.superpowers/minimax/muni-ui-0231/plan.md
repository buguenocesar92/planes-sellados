# Plan: el scaffold pasa de laravel-muni-ui 0.19 a 0.23.1 y republica el tema del panel

## Diagnóstico
`composer.json:28` exige `"muni-graneros/laravel-muni-ui": "^0.19"` y el lock está en `v0.19.0`. En 0.x el `^0.19`
no cruza a 0.20+, así que el scaffold (y todo sistema generado) lleva cuatro versiones sin los arreglos del paquete:

- 0.20.0: franja institucional en la barra; `<x-muni::segmented>` ya no envía formularios POST solo; los componentes
  con CSS emiten `<style nonce>` (el host debe llamar `Vite::useCspNonce()`: el scaffold ya lo hace en
  `app/Support/Csp/NonceParaVite.php:33`).
- 0.21 / 0.22.0: borde de campo con contraste 3:1 en `@layer components` (una utilidad del host sobre `.fi-input-wrp`
  ahora le gana al tema).
- 0.22.1: Filament 5.11+ dejaba entrar al alta ARCOP sin permiso de recepción (el scaffold está en Filament 5.12).
- 0.22.2 foco de la barra lateral; 0.22.3 el primario por defecto de `MuniPanel` cambia (no afecta: el scaffold usa
  `conColores(false)` en `app/Providers/Filament/AdminPanelProvider.php:141`); 0.22.4 contraste del placeholder.
- 0.23.1: el panel ARCOP consulta `DescribeComoSeBusca` con `instanceof` (el buscador del scaffold ya la implementa
  desde el commit `19861fc`, base de esta rama).

El paquete no renombra ni quita props, slots, clases ni eventos en el rango, y no hay configuración nueva obligatoria.
Requiere `php ^8.3`, `illuminate ^12|^13` y declara conflicto con `filament/filament >=5.0 <5.10.1` (5.12.0 pasa).
Hay que volver a publicar el tema: `public/vendor/muni-ui/filament.css` está versionado (junto a
`filepond-video.js`, `logo-graneros.png` y `nombre-accesible-select.js`) y debe quedar igual al de `vendor/`.
`composer.json:71` ya lo publica en `post-update-cmd` con `--force`.

La etiqueta `v0.23.1` es anotada (objeto `a517a7de…`) sobre el commit de fusión `30245c5` de main del paquete: el lock
debe resolver la referencia `30245c5…`.

**Bloqueo de la ronda 1 (resuelto en este plan v2).** `laravel-muni-mfa` v1.26.1 (la del lock) exige
`laravel-muni-ui ^0.19 || ^0.20 || ^0.21 || ^0.22`: Composer no resuelve muni-ui 0.23.1 sin subir también el paquete
del segundo factor a **v1.26.3** (commit `492e831`), la primera que acepta `^0.23`. Esa subida trae, además del
cambio de dependencia, la 1.26.2: `/mfa/ajustes` ya no responde 403 a quien entró con un factor débil, sino que pide
el factor que falta (middleware `ReforzarSesionParaAjustes`, `Support/RefuerzoDeSesion`, cambios en `VerificarMfa` y
`StepUp`). Es zona de autenticación: las pruebas del scaffold sobre el segundo factor se adaptan SOLO como dice la Tarea 2 (plan v3).

Entorno: este worktree ya tiene `vendor/` (del lock de `19861fc`), el envoltorio `~/ai-worktrees/_pruebas-muni-ui/pest`
y dos contenedores efímeros (`muni-ui-0231-db`, `muni-ui-0231-redis`) de la ronda 1: reutilizarlos y retirarlos al
terminar. La prueba nueva ya está escrita (sin commit) y su rojo ya quedó registrado: no repetirlo. Composer del host es viejo: usar SIEMPRE
`php ~/ai-worktrees/dev26/composer/composer.phar` (2.11). Node: `~/.nvm/versions/node/v24.22.0/bin` DELANTE en el `PATH`
de toda corrida de Pest (con el npm 10 del host falla `tests/Generador/Nucleo/ComandoNewTest.php:495` por un error
interno de npm, ajeno al código). Si Composer pide credenciales de paquetes privados, `COMPOSER_AUTH` en el entorno del
comando con el token de `gh auth token --user muni-graneros`, sin imprimirlo ni escribirlo en disco (nunca
`gh auth switch`). `tests/Feature` usa MariaDB y Redis: efímeros propios (se retiran al terminar) o
`tools/dev/test-aislado.sh`. Todo comando pesado por `~/bin/carga-segura muni-ui -- <cmd>`, uno a la vez; la cola
puede tardar mucho: esperar con el tope largo, no cancelar. **Prohibido** definir o subir `CARGA_MAX_TRABAJOS` o
`CARGA_MAX_HOLGADO`. No leer archivos de entorno reales; no tocar `.githooks`; temporales nunca en `/tmp`
(`~/ai-worktrees/_pruebas-muni-ui/`). Para una misma verificación usar siempre el MISMO texto de comando en
`verificar.sh` (si se repite, el último registro de ese texto es el que cuenta); no dejar corridas a medias.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es subir el mínimo de una dependencia y republicar un asset; no hay estructura nueva.

## Tarea 1 — Prueba roja, subir muni-ui a 0.23.1 y republicar el tema

Archivos (y solo estos):
- NUEVO `tests/Generador/ElTemaPublicadoEsElDelPaqueteDeInterfazTest.php`
- `composer.json` (solo las líneas `:26` y `:28`), `composer.lock`
- `public/vendor/muni-ui/**` (lo que cambie al publicar; puede agregarse algún archivo nuevo del paquete)
- `lang/vendor/**` SOLO si el `post-update-cmd` del propio repo lo republica y cambia

### 1a. Prueba (ANTES del código; las aserciones no se cambian)

```php
<?php

/**
 * El tema del panel (`public/vendor/muni-ui/filament.css`) está versionado
 * porque viaja tal cual al sistema generado. Si se sube el paquete de interfaz
 * sin volver a publicarlo, el panel carga un CSS viejo y nadie se entera: los
 * arreglos de contraste y de foco del paquete no llegan. Y en 0.x el `^0.N`
 * no cruza a la versión siguiente, así que el mínimo hay que subirlo a mano.
 */
it('el scaffold exige el paquete de interfaz desde la 0.23.1', function () {
    $composer = json_decode((string) file_get_contents(base_path('composer.json')), true, flags: JSON_THROW_ON_ERROR);

    expect($composer['require']['muni-graneros/laravel-muni-ui'])->toBe('^0.23.1');
});

it('el lock resuelve una versión del paquete de interfaz que consulta la interfaz del buscador', function () {
    $lock = json_decode((string) file_get_contents(base_path('composer.lock')), true, flags: JSON_THROW_ON_ERROR);

    $version = collect($lock['packages'])
        ->firstWhere('name', 'muni-graneros/laravel-muni-ui')['version'] ?? null;

    expect($version)->not->toBeNull();
    expect(version_compare(ltrim((string) $version, 'v'), '0.23.1', '>='))->toBeTrue("lock en {$version}");
});

it('cada asset publicado del paquete de interfaz es el que trae el paquete instalado', function () {
    $publicados = glob(base_path('public/vendor/muni-ui/*.{css,js}'), GLOB_BRACE) ?: [];

    expect($publicados)->not->toBeEmpty();

    $paquete = base_path('vendor/muni-graneros/laravel-muni-ui');
    $delPaquete = [];

    $archivos = new RecursiveIteratorIterator(
        new RecursiveDirectoryIterator($paquete, FilesystemIterator::SKIP_DOTS)
    );

    foreach ($archivos as $archivo) {
        if (in_array($archivo->getExtension(), ['css', 'js'], true)) {
            // Por contenido y no por nombre: el paquete publica su
            // `muni-ui-filament.css` como `filament.css`.
            $delPaquete[] = hash_file('sha256', $archivo->getPathname());
        }
    }

    $viejos = [];

    foreach ($publicados as $publicado) {
        if (! in_array(hash_file('sha256', $publicado), $delPaquete, true)) {
            $viejos[] = basename($publicado);
        }
    }

    expect($viejos)->toBe([], 'publicados que no coinciden con ningún archivo del paquete instalado');
});

it('el paquete del segundo factor es uno que acepta este paquete de interfaz', function () {
    // laravel-muni-mfa declara con qué versiones de la interfaz convive: la
    // 1.26.3 es la primera que acepta ^0.23. Con un mínimo más bajo, Composer
    // puede dejar el proyecto generado sin solución.
    $composer = json_decode((string) file_get_contents(base_path('composer.json')), true, flags: JSON_THROW_ON_ERROR);

    expect($composer['require']['muni-graneros/laravel-muni-mfa'])->toBe('^1.26.3');
});
```

(La cuarta prueba es nueva en el plan v2: agregarla al archivo ya escrito; es roja hasta el paso 1b.)

Registrar el rojo con `vendor/` del lock actual (0.19.0): fallan la primera y la segunda. La tercera debe PASAR en
rojo (los publicados de hoy coinciden con 0.19.0); si la tercera falla ya en rojo, la prueba no calza con cómo el
paquete guarda sus assets (p. ej. el publicado se genera o se renombra): NO relajarla; escribir
`.superpowers/minimax/muni-ui-0231/bloqueo.md` con el nombre del archivo y dónde está su origen en el paquete, y
detenerse.

    bash $S/verificar.sh muni-ui-0231 1 --rojo '<pest> tests/Generador/ElTemaPublicadoEsElDelPaqueteDeInterfazTest.php'

### 1b. Código
1. `composer.json:28` → `"^0.23.1"` y `composer.json:26` → `"^1.26.3"`.
2. `~/bin/carga-segura muni-ui -- php ~/ai-worktrees/dev26/composer/composer.phar update muni-graneros/laravel-muni-ui muni-graneros/laravel-muni-mfa --no-interaction --no-progress`
   (sin `--with-all-dependencies`). El diff de `composer.lock` debe tocar SOLO los bloques de
   `muni-graneros/laravel-muni-ui` (versión `v0.23.1`, referencia `30245c5…`) y de `muni-graneros/laravel-muni-mfa`
   (versión `v1.26.3`, referencia `492e831…`), y `content-hash`. Si Composer necesita
   mover otro paquete, o resuelve otra referencia, detenerse y escribir `bloqueo.md` con la salida literal.
3. Si el `post-update-cmd` no corrió o falló, publicar a mano:
   `php artisan vendor:publish --tag=muni-ui-filament --force` (con el entorno efímero de pruebas; no leer `.env` reales).
4. Revisar `git status`: solo deben cambiar los archivos de la lista. Si `vendor:publish` toca otra cosa
   (p. ej. `public/js/filament/**` por `filament:upgrade`), NO commitearla si está ignorada por git; si está
   versionada y cambió, detenerse y escribir `bloqueo.md` (es otra subida, fuera de alcance).

Sin tocar `app/`, vistas, CSS propio, `tools/` ni presets. Si alguna prueba existente falla por un cambio de
comportamiento de cualquiera de los dos paquetes (no por el entorno; en especial las del segundo factor por el
refuerzo de sesión de la 1.26.2), NO adaptar pruebas ni código: escribir `bloqueo.md` con la prueba, el
mensaje literal y la versión del paquete que lo introduce, y detenerse; el arquitecto replanifica.

### Verificación (registrada con `verificar.sh`; `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`)

    bash $S/verificar.sh muni-ui-0231 1 '<pest> tests/Generador/ElTemaPublicadoEsElDelPaqueteDeInterfazTest.php tests/Feature/AssetsDelPanelPublicadosTest.php tests/Feature/ArcopNuevaSolicitudTest.php tests/Feature/ArcopListoTest.php'

Salida esperada: todas pasan, 0 fallan.

    bash $S/verificar.sh muni-ui-0231 1 'test "$(git diff 19861fc -- composer.lock | grep -c "^[-+] *\"name\"")" = 0 && git diff 19861fc -- composer.lock | grep -q "30245c5" && git diff 19861fc -- composer.lock | grep -q "492e831"'

Salida esperada: código 0.

    bash $S/verificar.sh muni-ui-0231 final '~/bin/carga-segura muni-ui -- <pest> tests/Generador'
    bash $S/verificar.sh muni-ui-0231 final '~/bin/carga-segura muni-ui -- <pest> tests/Feature'
    bash $S/verificar.sh muni-ui-0231 final '~/bin/carga-segura muni-ui -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
    bash $S/verificar.sh muni-ui-0231 final './vendor/bin/pint --test tests/Generador/ElTemaPublicadoEsElDelPaqueteDeInterfazTest.php'
    bash $S/verificar.sh muni-ui-0231 final 'red-team-fuzzer .'
    bash $S/verificar.sh muni-ui-0231 final 'universal-pattern-detector --with-semgrep .'

Todas con código 0. `tests/Feature` va COMPLETO (el paquete pinta todo el panel). `<pest>` es un envoltorio propio
(bajo `~/ai-worktrees/_pruebas-muni-ui/`) que fija el entorno efímero y el `PATH` con Node 24 y Composer 2.11.
Si `tests/Feature` completo tiene fallos que también ocurren en `19861fc` con el mismo entorno, demostrarlo corriendo
SOLO esos archivos en un worktree aparte de `19861fc` (nunca `git stash`), dejarlo escrito en
`.superpowers/minimax/muni-ui-0231/notas.md` con el error literal y terminar SIN commit de arreglo: el arquitecto decide.

### Criterios de aceptación
- Las cuatro pruebas nuevas existen con las aserciones de arriba y pasan; el rojo quedó registrado con `--rojo`.
- El lock solo mueve `laravel-muni-ui` a `v0.23.1` (`30245c5`) y `laravel-muni-mfa` a `v1.26.3` (`492e831`).
- `public/vendor/muni-ui/filament.css` cambió y coincide con el del paquete instalado.
- Un solo commit local, en español y sin atribución a ninguna IA:
  `git commit --only -m "El scaffold pasa a laravel-muni-ui 0.23.1 y republica el tema del panel" -- <rutas>`
  con cuerpo de 3-4 líneas con el porqué (qué arreglos del paquete llegan: contraste de borde y placeholder, foco de
  la barra lateral, permiso de recepción ARCOP en Filament 5.11+, interfaz del buscador).
- Árbol limpio al terminar (puede quedar `vendor/`, ignorado). NO hacer push ni abrir PR.

## Tarea 2 — Las dos pruebas del segundo factor siguen al paquete 1.26.3 (plan v3)

La ronda 2 dejó `tests/Feature` completo con 2 fallos, ambos por la subida del paquete del segundo factor (el resto,
945, pasa). El arquitecto decidió adaptarlas así, y SOLO así:

Archivos (y solo estos, además de los de la Tarea 1):
- `tests/Feature/MfaAjustesAdopcionTest.php`
- `tests/Feature/MfaDoceSeisAdopcionTest.php`

### 2a. `tests/Feature/MfaAjustesAdopcionTest.php`
Desde la 1.26.2 el middleware `ReforzarSesionParaAjustes` del paquete ya no responde 403 a una cuenta AUTORIZADA que
entró con un factor débil: la manda a completar el factor fuerte (`RefuerzoDeSesion::iniciar()`): a `mfa.verify` si
tiene uno inscrito, o a `mfa.metodos` si no tiene ninguno (el caso de la cuenta de fábrica de la prueba). Lo que la
prueba protege no cambia: con solo correo NO se ven los ajustes.

Reemplazar la prueba «super_admin verificado solo por correo recibe 403 (factor débil)» (`:76-84`) por:

```php
it('super_admin verificado solo por correo no entra: se le pide un factor fuerte', function () {
    // Desde laravel-muni-mfa 1.26.2 ya no es un 403 seco: la cuenta autorizada
    // que entró con un factor débil va a inscribir o pasar uno fuerte. Lo que
    // no cambia es que con solo el correo los ajustes no se muestran.
    $admin = ajustesMfaCuentaConRol('super_admin');

    $respuesta = $this->actingAs($admin)
        ->withSession(ajustesMfaSesion($admin, 'email'))
        ->get(route('mfa.ajustes'));

    $respuesta->assertRedirect(route('mfa.metodos'));
    expect($respuesta->getContent())->not->toContain('Ajustes del segundo factor');
});

it('una cuenta sin el rol no inicia ningún refuerzo aunque entró solo por correo', function () {
    // El refuerzo es solo para quien está autorizado: a los demás, 403, y la
    // sesión no queda con ninguna marca de refuerzo que otra petición pueda usar.
    $cuenta = ajustesMfaCuentaConRol('administrator');

    $this->actingAs($cuenta)
        ->withSession(ajustesMfaSesion($cuenta, 'email'))
        ->get(route('mfa.ajustes'))
        ->assertForbidden()
        ->assertSessionMissing(\Muni\Mfa\Support\RefuerzoDeSesion::CLAVE_REGRESO)
        ->assertSessionMissing(\Muni\Mfa\Support\RefuerzoDeSesion::CLAVE_SIN_FACTOR_FUERTE);
});
```

(Si Pint pide importar la clase con `use` en vez del nombre completo, hacerlo; la aserción es la misma.)
En el docblock del archivo (`:11-15`) cambiar «1.26.1» por «1.26.3» y agregar una frase: quien entró con un factor
débil y está autorizado es enviado a completar uno fuerte en vez de recibir 403. Las demás pruebas del archivo NO se
tocan (en particular la del código de recuperación sigue exigiendo 403 y debe seguir pasando).

Si la primera prueba nueva redirige a otra ruta que `mfa.metodos`, o la segunda no da 403, NO ajustar la aserción:
escribir `bloqueo.md` con la respuesta literal (código y cabecera `Location`) y detenerse.

### 2b. `tests/Feature/MfaDoceSeisAdopcionTest.php`
Solo el mínimo de versión (`:18-32`): en las dos primeras pruebas cambiar `1.26.1` por `1.26.3` en el nombre de la
prueba, en `->toBe('^1.26.3')` y en los dos `version_compare(…, '1.26.3', '>=')`. El docblock (`:10-15`) conserva lo
que dice y agrega: «1.26.3 es la primera que convive con laravel-muni-ui ^0.23». Nada más del archivo cambia.

### Verificación de la tarea 2

    bash $S/verificar.sh muni-ui-0231 2 '<pest> tests/Feature/MfaAjustesAdopcionTest.php tests/Feature/MfaDoceSeisAdopcionTest.php'

Salida esperada: todas pasan, 0 fallan. Luego TODAS las verificaciones `final` de la Tarea 1 (incluida
`tests/Feature` completo, con el MISMO texto de comando que en la ronda 2, que ahora debe salir con 0) y además:

    bash $S/verificar.sh muni-ui-0231 final './vendor/bin/pint --test tests/Feature/MfaAjustesAdopcionTest.php tests/Feature/MfaDoceSeisAdopcionTest.php'

El commit único de la Tarea 1 incluye también estos dos archivos; su cuerpo menciona que el paquete del segundo
factor sube a 1.26.3 y que `/mfa/ajustes` ahora pide el factor que falta en vez de responder 403.
Renombrar `bloqueo.md` a `bloqueo-ronda2.md` antes de empezar. Al terminar, retirar los contenedores efímeros.

## Fuera de alcance
- Capturas o revisión visual del panel (la hace el arquitecto aparte antes de fusionar).
- Subir Filament, laravel-muni-shared u otro paquete.
- README, CHANGELOG y CLAUDE.md (van en el PR de documentación).
- Cerrar el PR #186; otros sistemas; publicar, abrir PR o fusionar.

## Cambios al plan (v2)
- Se sube también `laravel-muni-mfa` a `^1.26.3` (bloqueo de la ronda 1: sin eso Composer no resuelve).
- Cuarta prueba de aceptación para ese mínimo; el criterio del lock admite el segundo bloque.
- El entorno de la ronda 1 se reutiliza; el rojo ya registrado no se repite.
- v3: Tarea 2 con la adaptación exacta de las dos pruebas del segundo factor que la ronda 2 dejó en rojo.

PLAN_LISTO
