# Bloqueo: la Tarea 4 (instalar el kit) no se puede hacer todavía

## Qué exige el plan

La Tarea 4 arranca **solo** cuando `hefesto-laravel-ui` publique la etiqueta `v0.3.0` (la que sale de la
rama `kit-linea-original`) y esa versión traiga las tres cosas del plan: (a) el mapa `sistema` →
`data-hf-theme="system"` en el selector, (b) oscuro como tokens de `:root` y de `[data-hf-theme="dark"]`, y
(c) un bloque `@media (prefers-color-scheme: light)` donde `[data-hf-theme="system"]` tome los tokens claros
(crema) de `[data-hf-theme="light"]`.

## Por qué no arranca: la etiqueta no existe

Comprobado contra el ORIGEN real del kit (no contra el checkout local), el 2026-12-02:

```
$ git -C ~/Dev/personal/hefesto-laravel-ui ls-remote --tags origin
fc9e4fc991435fed706ef7335ac3fad34ae0c407	refs/tags/security-2026-10-29
5f6dd62a58c84fd79bed0c99c4f56fc12a9d25fe	refs/tags/v0.1.0
40cee633758d5dc2bbc45b8f253e6c3315a914c8	refs/tags/v0.1.0^{}
ddbf17ce124ba46172c854a5c1314b1a5ece159e	refs/tags/v0.2.0
96b78836234e512aa81e7624dadbbfe8a2c04e16	refs/tags/v0.2.0^{}
e74135ab56f867ebfafd37e2adbeb36bb35ea5f0	refs/tags/v0.2.1
f673c5ac837df0fd47696dd1bbd30baad83ba301	refs/tags/v0.2.1^{}
```

La última etiqueta publicada es `v0.2.1`. No hay `v0.3.0`.

La rama `kit-linea-original` tampoco existe: `git -C ~/Dev/personal/hefesto-laravel-ui for-each-ref` no la
trae, ni como rama local ni como remote-tracking (`refs/remotes/origin/…`).

## La salida exacta de composer

Sondeo con el mismo motor y las mismas fuentes VCS que usaría la instalación real, en una COPIA de
`composer.json`/`composer.lock` en `/tmp` (el repositorio NO se tocó: `git status` muestra `composer.json`
sin cambios), con las dos fuentes `vcs`/`no-api` que pide el plan:

```
$ cd /tmp/kit-probe-tema && composer require "hefesto/laravel-ui:^0.3.0" --dry-run --no-interaction
./composer.json has been updated
Running composer update hefesto/laravel-ui
Loading composer repositories with package information
Updating dependencies
Your requirements could not be resolved to an installable set of packages.

  Problem 1
    - Root composer.json requires hefesto/laravel-ui ^0.3.0, found hefesto/laravel-ui[dev-feature/mavis-gate-secretos-hefesto-laravel-ui, ..., dev-plan/hefesto-laravel-ui, v0.1.0, v0.2.0, v0.2.1] but it does not match the constraint.

Installation failed, reverting ./composer.json and ./composer.lock to their original content.
```

Composer SÍ encuentra el paquete en la fuente VCS y lista lo que hay: `v0.1.0`, `v0.2.0`, `v0.2.1` y las
ramas de desarrollo. `v0.3.0` no está. La restricción `^0.3.0` no se puede satisfy con nada de eso.

Aparte: `hefesto/laravel-ui` no está en Packagist (`composer show --available hefesto/laravel-ui` →
«Package "hefesto/laravel-ui" not found»), o sea que sin las fuentes VCS el paquete no aparece de ninguna
forma. No es un problema de credenciales: no hubo que autenticarse ni se pidió ninguna.

## Por qué no hay rodeo

El plan lo dice de entrada: «Si al construir la etiqueta no existe, composer no la resuelve o pide
credenciales, NO se busca rodeo: se escribe `bloqueo.md` con la salida exacta de composer y la tarea queda
pendiente». No hay etiqueta, así que la Tarea 4 no arranca.

Tampoco se instalaron versiones anteriores (`^0.2.1`): la Tarea 4 exige `v0.3.0` porque son ESA versión las
tres cosas que el plan cobra (el mapa `sistema`→`system` y los tokens oscuros/claros). Con `v0.2.1` el
`KitDelTemaInstaladoTest` fallaría, y el plan no autoriza bajar la versión.

## Qué sí quedó hecho (las tareas 1 a 3 no dependen del kit)

Las tres tareas del carril están completas y verdes: `TemaDelAnfitrion` y `data-hf-theme` en los cuatro
layouts; el grupo «sitio» descifra la cookie y, con preferencia válida, la respuesta deja de ser cacheable en
compartido; y la ruta `POST /preferencias/tema` que guarda la preferencia. El kit no hace falta para nada de
eso: hasta que una vista cargue `hefesto-ui.css`, el atributo `data-hf-theme` no cambia nada visible.

Para cerrar la Tarea 4 hace falta que `hefesto-laravel-ui` publique `v0.3.0` con las tres condiciones de arriba
(las hace dev-2c en `kit-linea-original`). Después, el paso pendiente es el que dice el plan: `repositories` con
las dos fuentes VCS en `composer.json` y `composer require "hefesto/laravel-ui:^0.3.0"`, más el test
`tests/Feature/Tema/KitDelTemaInstaladoTest.php`, sin cargar la hoja del kit en ninguna vista.
