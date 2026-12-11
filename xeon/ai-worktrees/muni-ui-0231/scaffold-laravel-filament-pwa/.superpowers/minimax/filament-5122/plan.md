# Plan: el scaffold sube a Filament 5.12.2 por los avisos de seguridad del 2026-11-28

Rama `bugfix/filament-5122-avisos-20261130`, base `origin/develop` (`51d13a1`). Worktree:
`/home/cesar/ai-worktrees/muni-ui-0231/scaffold-laravel-filament-pwa`. Zona sensible: autorización y XSS del panel.

## Diagnóstico

- `composer.lock` trae todos los `filament/*` en `v5.12.0`; `composer.json:19` pide `filament/filament` `^5.10` y
  `composer.json:37` pide `filament/upgrade` `^5.10`.
- `php ~/ai-worktrees/dev26/composer/composer.phar audit --locked` (2026-11-30) informa 13 avisos en 7 paquetes
  `filament/*`, entre ellos: «Mounted action authorization can be bypassed» (actions, schemas, tables), «RichEditor
  input handling may allow JavaScript execution» y «RichEditor attachment authorization bypasses may expose private
  files» (forms), «Malformed login input can disclose registered email addresses» (filament), «Hidden pivot
  attributes may be exposed in relationship UI state» y «Formula injection protection can be bypassed in generated
  exports». Todos se corrigen en la 5.12.1 o posterior.
- El CI corre `composer audit --no-dev --format=plain` (`.github/workflows/ci.yml:158`) y bloquea: hoy todo PR con
  código queda en rojo por esto.
- `tests/Feature/PisoDeFilamentTest.php` fija el piso en 5.10.0 (líneas 31 y 48): un proyecto generado que haga
  `composer update` puede volver a una versión con los avisos sin que nada falle.
- Los assets de Filament viajan en git (`public/css/filament`, `public/js/filament`, `public/fonts/filament`) y
  `tests/Feature/AssetsDeFilamentAlineadosTest.php` exige que sean los de la versión instalada: hay que republicarlos.
- Una simulación (`composer update 'filament/*' livewire/livewire --with-all-dependencies --dry-run`) resuelve los
  once `filament/*` a `v5.12.2` y no mueve nada más (`livewire/livewire` se queda en `v4.4.10`).

## Entorno

- Composer del host es viejo: usar SIEMPRE `php ~/ai-worktrees/dev26/composer/composer.phar` (2.11). Node:
  `~/.nvm/versions/node/v24.22.0/bin` DELANTE en el `PATH` de toda corrida de Pest (el envoltorio ya lo hace).
- Paquetes privados: `COMPOSER_AUTH` en el entorno del comando con el token de `gh auth token --user muni-graneros`,
  sin imprimirlo ni escribirlo en disco. Nunca `gh auth switch`.
- `tests/Feature` usa MariaDB y Redis: efímeros propios en 127.0.0.1:33981 (MariaDB, usuario `sistema`, clave
  `sistema_pw`, base `sistema_test`) y 127.0.0.1:33982 (Redis), nombres `filament-5122-db` y `filament-5122-redis`,
  con el envoltorio `~/ai-worktrees/_pruebas-muni-ui/pest`. Retirarlos al terminar.
- Todo comando pesado por `~/bin/carga-segura filament -- <cmd>`, uno a la vez; la cola puede tardar: esperar con el
  tope largo, no cancelar. **Prohibido** definir o subir `CARGA_MAX_TRABAJOS` o `CARGA_MAX_HOLGADO`.
- No leer archivos de entorno reales; no tocar `.githooks`; temporales en `~/ai-worktrees/_pruebas-muni-ui/tmp`.
- Para una misma verificación, siempre el MISMO texto de comando en `verificar.sh`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es subir el piso de una dependencia y republicar sus assets.

## Tarea 1 — Piso en 5.12.2, lock en 5.12.2 y assets republicados

### Prueba de aceptación (primero, en rojo)

En `tests/Feature/PisoDeFilamentTest.php`, y solo ahí:

1. Agregar al final del comentario de cabecera, antes de ` */`, este párrafo (con una línea ` *` vacía antes):

```
 * Y Filament <5.12.1 tiene los avisos publicados el 2026-11-28: se puede saltar la
 * autorización de una acción montada, el RichEditor deja ejecutar JavaScript y entrega
 * adjuntos privados, el login revela correos registrados con una entrada malformada, y
 * otros (`composer audit` los lista). El piso sube a 5.12.2.
```

2. Cambiar el título `'composer.json exige Filament 5.10 o superior'` por `'composer.json exige Filament 5.12.2 o superior'`.
3. En la primera prueba, cambiar `version_compare($minima, '5.10.0', '>=')` por `version_compare($minima, '5.12.2', '>=')`
   y su mensaje por
   `"{$paquete} en {$seccion} admite {$minima} ({$constraint}): por debajo de 5.12.2 quedan los avisos del 2026-11-28",`.
4. En la segunda prueba, cambiar `'5.10.0', '>='` por `'5.12.2', '>='` y su mensaje por
   `"{$paquete['name']} {$paquete['version']} está bajo 5.12.2",`.

No tocar nada más de ese archivo.

Rojo esperado: fallan las tres pruebas (dos del dataset por `^5.10`, una por el lock en `v5.12.0`).

    bash $S/verificar.sh filament-5122 1 --rojo '~/bin/carga-segura filament -- ~/ai-worktrees/_pruebas-muni-ui/pest tests/Feature/PisoDeFilamentTest.php'

### Cambio

1. `composer.json`: `"filament/filament": "^5.12.2"` y `"filament/upgrade": "^5.12.2"`. Nada más.
2. `~/bin/carga-segura filament -- php ~/ai-worktrees/dev26/composer/composer.phar update 'filament/*' --with-all-dependencies --no-interaction --no-progress`
   (con `COMPOSER_AUTH` en el entorno). En `composer.lock` solo pueden cambiar los paquetes `filament/*` (a
   `v5.12.2` o posterior dentro de 5.x) y `content-hash`. Si se mueve CUALQUIER otro paquete, o aparece un problema de
   resolución, no forzar: deshacer, escribir `.superpowers/minimax/filament-5122/bloqueo.md` con la salida literal y terminar.
3. Republicar los assets: `php artisan filament:assets` (los scripts de Composer pueden haberlo hecho ya con
   `filament:upgrade`; correrlo igual). Si `post-update-cmd` republicó `public/vendor/muni-ui/`, ese directorio NO
   debe cambiar de contenido (muni-ui no se movió): si cambia, deshacer ese cambio con `git checkout -- public/vendor/muni-ui`
   y anotarlo.
4. No editar a mano nada bajo `public/`, `vendor/` ni código de `app/`. Si una prueba existente falla por un cambio
   de comportamiento de Filament 5.12.1/5.12.2, NO adaptarla: escribir `bloqueo.md` con la salida literal de las
   que fallan y terminar sin commit (lo decide el arquitecto en un plan v2).

### Verificación (todas con salida 0)

    bash $S/verificar.sh filament-5122 1 '~/bin/carga-segura filament -- ~/ai-worktrees/_pruebas-muni-ui/pest tests/Feature/PisoDeFilamentTest.php tests/Feature/AssetsDeFilamentAlineadosTest.php tests/Generador/AssetsDeFilamentViajanAlProyectoTest.php tests/Generador/ElTemaPublicadoEsElDelPaqueteDeInterfazTest.php'
    bash $S/verificar.sh filament-5122 final 'php ~/ai-worktrees/dev26/composer/composer.phar audit --locked --no-dev --format=plain'
    bash $S/verificar.sh filament-5122 final 'php ~/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish'
    bash $S/verificar.sh filament-5122 final '~/bin/carga-segura filament -- ~/ai-worktrees/_pruebas-muni-ui/pest tests/Feature'
    bash $S/verificar.sh filament-5122 final '~/bin/carga-segura filament -- ~/ai-worktrees/_pruebas-muni-ui/pest tests/Unit'
    bash $S/verificar.sh filament-5122 final '~/bin/carga-segura filament -- ~/ai-worktrees/_pruebas-muni-ui/pest tests/Generador'
    bash $S/verificar.sh filament-5122 final '~/bin/carga-segura filament -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
    bash $S/verificar.sh filament-5122 final './vendor/bin/pint --test tests/Feature/PisoDeFilamentTest.php'
    bash $S/verificar.sh filament-5122 final 'red-team-fuzzer .'
    bash $S/verificar.sh filament-5122 final 'universal-pattern-detector --with-semgrep .'

Si `composer audit` sigue informando avisos de paquetes que NO son `filament/*`, no intentar arreglarlos: registrar
la salida y escribir `bloqueo.md` (es otro carril). Si `tests/Generador` falla una vez por un error interno de npm
(`edgesOut`), repetir el MISMO comando una vez.

### Commit único, local

`git commit --only -- composer.json composer.lock tests/Feature/PisoDeFilamentTest.php public/css/filament public/js/filament public/fonts/filament`
(solo las rutas de `public/` que de verdad cambiaron; usar `git add -N` si aparece algún archivo nuevo), con:

    El scaffold sube a Filament 5.12.2 por los avisos de seguridad del 28-nov

    La 5.12.0 tiene trece avisos: se puede saltar la autorización de una
    acción montada, el RichEditor deja ejecutar JavaScript y el login revela
    correos registrados. composer audit ya bloqueaba el CI. El piso pasa a
    ^5.12.2 para que un sistema generado no vuelva a una versión con avisos,
    y los assets publicados son los de la versión instalada.

Sin atribución a IA en el commit.

## Fuera de alcance

- `livewire/livewire`, Laravel y cualquier otro paquete; `laravel-muni-ui`, `laravel-muni-mfa`, `laravel-muni-shared`.
- Código de `app/`, vistas, configuración y cualquier otra prueba.
- README, CHANGELOG, CLAUDE.md, `docs/`, presets, `tools/`.
- Push, PR y cualquier consulta a la API de GitHub.

PLAN_LISTO
