# hefesto-scaffold — paquetes en la organización Hefesto-spa (6-dic-2026)

Repo: Hefesto-spa/hefesto-scaffold
Estado inicial: `develop` en 266e53f1. El #244 (ya mergeado) había cambiado las URL de `composer.json`/`composer.lock`
a `Hefesto-spa`, pero sin regenerar el content-hash del lock. Quedaban en `buguenocesar92`
`tools/usar-paquete-compartido.php`, `tools/repos-locales.php`, `presets/paquete-compartido/{Preset.php,preset.json}`, el README,
`docs/PAQUETE-COMPARTIDO.md` y `ComandoProvision::CUENTA_GITHUB`. La release #242 fallaba solo en «Tests, tipos y seguridad
del motor de datos» (pip-audit: filelock).
Otro carril ya había hecho el arreglo completo con TDD y lo había abierto como **PR #245**
(`bugfix/paquetes-en-la-organizacion-org`), con la CI entera en verde. No lo dupliqué: lo revisé, lo verifiqué en local y lo publiqué.
La rama local `bugfix/paquetes-en-la-organizacion` (f73fc5f0) es una implementación alternativa de otro carril. Nunca se publicó y
no la borré. #245 la reemplaza: la alternativa además movía el commit de shared/ui en el lock, cosa que #245 no hace.

## Qué cambió (#245)
- Repositorio VCS `https://github.com/Hefesto-spa/hefesto-laravel-shared.git` en `tools/usar-paquete-compartido.php`. Si un proyecto
  declara la cuenta vieja, la herramienta corrige la URL en vez de duplicarla.
- `Preset.php` y `tools/repos-locales.php` reconocen las dos cuentas, porque los sistemas ya generados declaran la vieja.
- `composer.lock`: lo regeneró Composer 2.11.3 y solo cambian el content-hash, `plugin-api-version` y un `published-time`.
  **Ninguna versión ni commit se movió**: lo comprobé con el diff, que da 0 líneas `"version"`.
- Cuenta del repo generado: `Entidad::organizacionDeGitHub()` devuelve `Hefesto => 'Hefesto-spa'`. La usan `provision`,
  `{repoGithub}` y `ProvisionadorCloudflareGit`. **El enum `Entidad` solo tiene `hefesto`**: `entidad: muni` no existe en el
  Manifiesto y nada declara la organización municipal. No inventé `muni-graneros`: por omisión queda `Hefesto-spa` y `--repo`
  la sobreescribe.
- Documentación: README, preset.json, docs/PAQUETE-COMPARTIDO.md, README-despliegue.md y CHANGELOG.
- Además, filelock 4.3.3 en data-py (30 CVE), que era lo que bloqueaba la release.

## Evidencia
- TDD: con el código de `origin/develop`, `tests/Generador/PaquetesEnLaOrganizacionTest.php` da **9 failed**. Con el arreglo da
  0 fallos (41 assertions). Los tests relacionados (Provision, PresetsReales, Manifiesto, ReposLocales, UsarPaqueteCompartido)
  dan 0 fallos y 288 assertions. Las advertencias vienen de que el worktree no tiene `.env`, son del entorno.
- `php composer-2.11.3.phar validate`: `./composer.json is valid`. `composer install` (2.11.3, con el token de lectura global
  de esta máquina) instaló hefesto/laravel-candados v0.1.1, shared v0.1.0 y ui v0.1.0 desde `Hefesto-spa`, sin 404.
- CI del #245: todo pass. «Proyecto generado con los tres flags, de punta a punta»:
  https://github.com/Hefesto-spa/hefesto-scaffold/actions/runs/47636580872/job/146041079224
- CI de la release #242 sobre el head 0489e02c: 29 pass y 4 skipping (los de firma/provenance).

## Publicación
PR: #245 https://github.com/Hefesto-spa/hefesto-scaffold/pull/245
Merge develop: 0489e02c
Release: #242 «Release: cambios de cierre 5-dic» (el PR develop→main que ya existía; lo desbloqueó el #245),
mergeado con AUTORIZAR_MAIN=1. Main: 034d1d17
Push a main: todos los workflows en success. «Despliegue» sale skipped a propósito: solo corre en proyectos generados
(`github.repository == 'plantilla/sin-generar'`).
Producción: el scaffold no despliega.

## Pendiente
1. **Sistemas ya generados**: los que declaran `buguenocesar92/hefesto-laravel-*` en composer.json/lock tienen el mismo
   404 y necesitan su propio PR. Esto incluye a los consumidores municipales, que van en otro carril y no los toqué.
2. **Organización municipal en el generador**: `Entidad` no tiene caso muni. Si el scaffold vuelve a generar sistemas
   municipales, hay que sumar el caso y su organización (decisión de producto).
3. **Versiones**: el scaffold sigue en shared/ui v0.1.0 y candados v0.1.1 (`^0.1`). Subir a v0.2/v0.3 es una decisión
   aparte. Si se suma `hefesto/laravel-acceso` v0.3.0, las migraciones de `activity_log` (spatie/laravel-activitylog) deben
   correr antes.
4. `hefesto/laravel-ui` v0.1.0 declara en su propio composer.json un vcs a `buguenocesar92/hefesto-laravel-shared`. Composer lo
   ignora en una dependencia, pero conviene corregirlo en el repo del paquete.
5. Observación menor: `$normalizar` en `tools/usar-paquete-compartido.php` usa `rtrim($url, '.git')`, que recorta
   caracteres sueltos y no el sufijo. Con las URL reales no tiene efecto. Conviene cambiarlo por `preg_replace('#\.git$#', '', …)`.
