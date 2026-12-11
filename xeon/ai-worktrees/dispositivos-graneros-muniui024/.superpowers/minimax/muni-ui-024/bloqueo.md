# Bloqueo — muni-ui-024 (dispositivos-graneros: laravel-muni-ui ^0.19 → ^0.24)

Fecha: 2026-12-07. Worktree: `/home/cesar/ai-worktrees/dispositivos-graneros-muniui024`.
Rama: `chore/claude-muni-ui-024-20261206`. Base del plan: `0938b67` (HEAD al empezar).

## Motivo (una línea)

El plan sellado no es ejecutable tal como está: **`laravel-muni-mfa` no tiene publicada ninguna versión que
acepte `laravel-muni-ui ^0.24`**, así que Composer no puede resolver el lock sin tocar otro paquete — y el plan
prohíbe exactamente eso (`-w`/`-W`, «no tocar otros paquetes» y el `diff` del paso 5 que exige que solo
`muni-graneros/laravel-muni-ui` cambie).

## Error LITERAL

Comando del paso 2 del plan:

```
~/bin/carga-segura composer-dispositivos -- bash /home/cesar/ai-worktrees/dev26/composer-muni.sh \
  update muni-graneros/laravel-muni-ui:0.24.0 --no-interaction --no-scripts
```

Salida:

```
Loading composer repositories with package information
Updating dependencies
Your requirements could not be resolved to an installable set of packages.

  Problem 1
    - Root composer.json requires muni-graneros/laravel-muni-ui ^0.24, found muni-graneros/laravel-muni-ui[v0.24.0] but these were not loaded, likely because it conflicts with another require.
  Problem 2
    - muni-graneros/laravel-muni-mfa is locked to version v1.26.2 and an update of this package was not requested.
    - muni-graneros/laravel-muni-mfa v1.26.2 requires muni-graneros/laravel-muni-ui ^0.19 || ^0.20 || ^0.21 || ^0.22 -> found muni-graneros/laravel-muni-ui[v0.19.0, ..., v0.22.4] but it conflicts with your root composer.json require (^0.24).

Use the option --with-all-dependencies (-W) to allow upgrades, downgrades and removals for packages currently locked to specific versions.
RC=2
```

Confirmación con el árbol de paquetes (mismo plan, sin tocar nada):

```
$ bash /home/cesar/ai-worktrees/dev26/composer-muni.sh prohibits muni-graneros/laravel-muni-ui 0.24.0
muni-graneros/laravel-muni-mfa v1.26.2 requires muni-graneros/laravel-muni-ui (^0.19 || ^0.20 || ^0.21 || ^0.22)
```

## Diagnóstico

- `laravel-muni-ui` **v0.24.0 no es el problema**: su `composer.json` (tag `v0.24.0`) solo exige `php ^8.3` e
  `illuminate/* ^12|^13`, y su `conflict` es `filament/filament >=5.0 <5.10.1`, que este repo cumple con el
  `^5.12.2` que ya exige. La actualización pedida es viable en sí misma.
- El bloqueo es **`laravel-muni-mfa`**, que declara una restricción dura sobre la versión de `laravel-muni-ui`:
  - `v1.26.2` (la del lock de este repo): `^0.19 || ^0.20 || ^0.21 || ^0.22` — **no** acepta `^0.24`.
  - `v1.26.3` (la más alta **publicada**): `^0.19 || ^0.20 || ^0.21 || ^0.22 || ^0.23` — **tampoco** acepta `^0.24`.
  - No existe ningún tag `v1.26.4`. `composer show -a muni-graneros/laravel-muni-mfa` lista como más alta `v1.26.3`
    (released 2026-11-23); lo demás son ramas `dev-*`.
- La corrección **ya existe aguas arriba, pero sin publicar**: en `muni-graneros/laravel-muni-mfa` está abierto el
  PR **#30** `bugfix/claude-mfa-muni-ui-024-20261204 → develop`, commit `f3703332`
  («fix(deps): acepta laravel-muni-ui ^0.24 (1.26.4)»), que ensancha el constraint a
  `^0.19 || ^0.20 || ^0.21 || ^0.22 || ^0.23 || ^0.24`. Sus checks están en verde
  («Pint + PHPStan + Pest: success», «Secretos (gitleaks): success»), pero **el PR está abierto y no hay tag**.
  Por eso la rama `dev-bugfix/claude-mfa-muni-ui-024-20261204` existe como `dev-*` y no satisface el `^1.26` del
  manifiesto raíz con `minimum-stability: stable`.

## Por qué no se puede sortear dentro del plan

1. `-w`/`-W` están prohibidos por el plan, y la actualización forzada arrastraría `laravel-muni-mfa` al lock:
   el `diff` del paso 5 (`map(select(.name != "muni-graneros/laravel-muni-ui"))`) exige que **ningún otro paquete**
   cambie, así que también fallaría.
2. Publicar el tag `v1.26.4` de `laravel-muni-mfa` es **fuera de alcance** del plan («No tocar otros paquetes
   (`laravel-muni-shared`, `laravel-muni-mfa`, `candados`, Filament)») y de este constructor (sin push, sin PR,
   sin merge, y en otro repositorio).
3. Apuntar el `repositories` del manifiesto a la rama `bugfix/...` cambiaría `composer.json`, el `content-hash` y
   la entrada de `mfa` del lock (referencia y `dist.reference`), rompiendo el `diff` del paso 5 y el candado de
   `ComposerLockDeReleaseTest`. Además metería en el lock un commit sin publicar.

## Estado en que queda el worktree

- **Mitad aplicada revertida.** El paso 2 había dejado `composer.json` con `^0.24` y el lock en `v0.19.0`. Ese
  estado intermedio es inviable y rompe la verificación final del plan; con el manifiesto a `^0.24` y el lock a
  `v0.19.0`, `composer validate --no-check-publish` sale **2**:

  ```
  ./composer.json is valid but your composer.lock has some errors
  # Lock file errors
  - The lock file is not up to date with the latest changes in composer.json, it is recommended that you run `composer update` or `composer update <package name>`.
  - Required package "muni-graneros/laravel-muni-ui" is in the lock file as "v0.19.0" but that does not satisfy your constraint "^0.24".
  RC=2
  ```

  Por eso `composer.json` volvió a `^0.19` (estado de `0938b67`): manifiesto, lock y `vendor/` coherentes.
- **Único commit nuevo**: el test de aceptación del paso 1 (`tests/Unit/MuniUi024Test.php`), que es exactamente lo
  que el plan manda commitear antes del rojo. El rojo está registrado en `verificacion.txt`
  (`### VERIFICAR fin tarea=1 rojo=1 exit=1`): Pest corrió y falló 6 de 10 casos (el manifiesto pide `^0.19`, el
  lock fija `v0.19.0`, el tema publicado es el de 0.19 y no trae las marcas de 0.20 a 0.22.2).
- Los pasos 3 a 7 (publicar tema e imágenes, editar el `content-hash` de `ComposerLockDeReleaseTest`, los verdes,
  `CLAUDE.md` y `CHANGELOG.md`) **no se hicieron**: dependen del paquete instalado en 0.24 y documentarían una
  versión que no está instalada.

## Qué desbloquea este slug

1. Mergear el PR #30 de `muni-graneros/laravel-muni-mfa` y **publicar el tag `v1.26.4`** (el commit `f3703332`).
2. Después, relanzar este slug desde el **paso 2** con el plan sellado tal cual: `composer require … --no-update`
   ya está hecho en el historial del commit de test, así que el constructor puede arrancar directo con el
   `composer update muni-graneros/laravel-muni-ui:0.24.0`.
3. Con `mfa` en `v1.26.4` el `diff` del paso 5 **también** falla (mfa sería el único paquete besides muni-ui que
   cambia): el plan debería actualizarse para admitir `laravel-muni-mfa v1.26.4` como parte del cambio, o
   equivalentemente `composer.json` debería subir su requisito a `^1.26.4` y el `diff` excluir también ese
   paquete. **Esto hay que decidirlo antes de re-sellar**; no lo decidí yo: tocar el plan sellado no me corresponde.

## Comandos y salidas de este intento

| Paso | Comando | Salida |
|---|---|---|
| prep | `composer-muni.sh install --no-interaction --no-scripts` | `Nothing to install, update or remove` (rc 0) |
| prep | `composer-muni.sh validate --no-check-publish` | `./composer.json is valid` (rc 0) |
| prep | `artisan package:discover` | todos los paquetes `DONE` (rc 0) |
| 1 | `verificar.sh muni-ui-024 1 --rojo '<pest MuniUi024Test>'` | `exit=1` (rojo correcto: 6 failed, 4 passed) |
| 2 | `composer-muni.sh require "muni-graneros/laravel-muni-ui:^0.24" --no-update --no-interaction --no-scripts` | `./composer.json has been updated` (rc 0) — revertido después |
| 2 | `composer-muni.sh update muni-graneros/laravel-muni-ui:0.24.0 --no-interaction --no-scripts` | **rc 2 — BLOQUEO** (error literal arriba) |
| 2 | `composer-muni.sh validate --no-check-publish` (con el manifiesto a `^0.24`) | rc 2 (lock desactualizado) — por eso se revirtió |

## Nota sobre `ESTADO.md`

`ESTADO.md` está sin seguimiento en la raíz del worktree y **no** está en `.gitignore` ni en
`.git/info/exclude`. La verificación final del plan (`test -z "$(git status --porcelain)"`) lo cuenta como
archivo ajeno y falla por eso, no por trabajo hecho acá. No se borró (no es mío) ni se versionó (rompería la
comprobación de la lista de archivos del plan).
