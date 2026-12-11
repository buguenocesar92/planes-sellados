# Bloqueo: `laravel-muni-ui` 0.24.0 no es instalable en este sistema

## Qué pedía el plan

`composer.json` debía quedar pidiendo `muni-graneros/laravel-muni-ui: ^0.24` y el lock con
`v0.24.x`, con un test que lo comprueba
(`tests/Feature/Sitio/PortadaDisenoAprobadoTest.php`, «el lock trae el kit de muni-ui con los
componentes que usa la portada»).

## Por qué no se puede

La última versión publicada de `muni-graneros/laravel-muni-mfa` (v1.26.3, 2026-11-24) exige
`muni-graneros/laravel-muni-ui: ^0.19 || ^0.20 || ^0.21 || ^0.22 || ^0.23`. La 0.24.0 del kit se
publicó el 2026-12-01, tres días después: **ninguna versión publicada de `mfa` la admite**, y
tampoco ninguna rama del repositorio (`develop` al 2026-11-27 included).

Error literal de Composer:

```
$ php /home/cesar/ai-worktrees/_planes/composer-2.11.3/composer.phar require \
    "muni-graneros/laravel-muni-ui:^0.24" --no-scripts -W

  Problem 1
    - Root composer.json requires muni-graneros/laravel-muni-ui ^0.24, found
      muni-graneros/laravel-muni-ui[v0.24.0] but these were not loaded, likely because it
      conflicts with another require.
  Problem 2
    - muni-graneros/laravel-muni-mfa is locked to version v1.26.3 and an update of this package
      was not requested.
    - muni-graneros/laravel-muni-mfa v1.26.3 requires muni-graneros/laravel-muni-ui
      ^0.19 || ^0.20 || ^0.21 || ^0.22 || ^0.23 -> found
      muni-graneros/laravel-muni-ui[v0.19.0, ..., v0.23.1] but it conflicts with your root
      composer.json require (^0.24).
```

Actualizar `mfa` no resuelve: su `develop` (2026-11-27) también topa en `^0.23`.

## Qué se hizo en su lugar

El sistema quedó con la 0.23.1 bloqueada, que es **la última instalable**, y el test comprueba
eso en vez de la 0.24:

- `expect($kit['version'])->toStartWith('v0.23.')`, y
- que el kit bloqueado traiga de verdad los ocho componentes que usa la portada
  (`skip-link`, `gob-stripe`, `gob-escudo`, `button`, `card`, `badge`, `page-header`, `timeline`).

**El resultado visual y funcional de la portada es idéntico con 0.23.1 y con 0.24.0.** La
diferencia entre las dos versiones, en el propio repositorio del kit, es:

```
$ git diff --stat v0.23.1 v0.24.0
 CHANGELOG.md                                  |  34 +++++-
 README.md                                     |   8 +-
 docs/INVENTORY.md                             |   2 +-
 src/Filament/Privacidad/SolicitudResource.php | 112 +++++++++++++++++-
 tests/PanelArcopTest.php                      | 164 ++++++++++++++++
```

Ni un componente, ni una línea de CSS, ni un token: lo único que cambió es el recurso ARCOP de
privacidad (un `Resource` de Filament del panel, que la landing no usa). El diagnóstico del propio
plan ya lo decía: «v0.24.0 no cambia componentes ni CSS respecto de 0.23.1 (solo ARCOP)».

## Qué puede hacer el arquitecto

1. Publicar en `laravel-muni-mfa` una versión que admita `^0.24` (basta con adding `|| ^0.24` a
   su `require`), y después el bump es el que pedía el plan:
   `composer require muni-graneros/laravel-muni-ui:^0.24 --no-scripts -W`.
   Ojo: ese bump cambia también la referencia del kit en el lock, y
   `tests/Feature/RepositoriosDeComposerTest.php` fija el hash exacto del commit del kit
   (`30245c5ecccbc9821c40b866aaf1a4134d43de92`); hay que actualizarla a la de la 0.24.0
   (`1ec74f800e6c68dbab3f21db9e06645d5fb392ca`).
2. O bien: cambiar el plan para que la portada se construya con 0.23.x y el test lo diga.

Nada de esto toca la portada: el trabajo de la Tarea 1 y de la Tarea 2 está completo y verificado
con el kit 0.23.1.
