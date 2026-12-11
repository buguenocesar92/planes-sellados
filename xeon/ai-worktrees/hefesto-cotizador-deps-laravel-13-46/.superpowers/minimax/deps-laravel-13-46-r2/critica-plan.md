## Crítica de `deps-laravel-13-46-r2`

No encontré objeciones que bloqueen el plan. Lo contrasté con el código real y lo que afirma se cumple:

- **Archivos y líneas citados.** `ci.yml:151-152` corre `composer audit --no-dev --format=plain`. `Dockerfile:91` instala con `composer install --no-dev`. `composer.json:22` ya tiene `^13.46` y `composer.json:37` tiene `laravel/boost ^2.4`. El `CHANGELOG.md:6,26` tiene `## Sin publicar` con su `### Seguridad`. `.gitignore:54` ignora `.superpowers/`, así que la comprobación final de `git status` limpio es coherente.
- **Comprobaciones nuevas.**
  - `t1a-solo-mcp.sh` exige que `check-composer-audit.sh` salga 1, que no haya avisos fuera de `laravel/mcp` y que `laravel/mcp` esté solo en `packages-dev`. Si sale 2 (red o JSON ilegible), la comprobación falla y no pasa en falso.
  - `t1h-exacto.php` exige el cambio exacto en `composer.json` (numstat 1/1 más las líneas) y en el lock (exactamente 3 cambios de versión). Reutiliza `lib.php` (`BASE`, `lock_base`, `lock_actual`, `versiones`), que existe.
- **Los rojos tienen sentido.**
  - El rojo de T1.c sobre el lock de la BASE da 1.
  - El rojo de T1.a se corre en una copia que reproduce `tools/security/` y la ruta relativa que usa el script (con `raiz` resuelto por `BASH_SOURCE`). Además de pedir el código 1, busca las líneas `laravel/framework` y `guzzlehttp/guzzle`, así que no puede pasar por un error de red.
  - `verificar.sh:175` corre los comandos con `bash -c` en la raíz del repo, así que `<<<` y `$PWD` funcionan.
- **Commits.** Los `-m` van antes de `--only --`, que es el error de la nota anterior. El hook `.githooks/pre-commit:35-36` termina sin hacer nada cuando no hay `.php` staged, así que no hace falta Docker ni saltarse hooks. No existe un hook `commit-msg`.
- **Seguridad.** No hay código nuevo ni entradas externas. `COMPOSER_AUTH` queda fuera del texto que guarda `verificar.sh`. Aceptar `laravel/mcp` solo en desarrollo está justificado (`Dockerfile:91`, `--no-dev`), tiene su slug de seguimiento y queda escrito en el CHANGELOG.

Dos observaciones que no bloquean, porque el plan ya define qué hacer en ambos casos:

1. **El camino alternativo de T1 paso 2 casi nunca termina en verde.** Si el working tree no trae el update, `composer update --minimal-changes` podría resolver otras versiones (por ejemplo guzzle 8.6.4 o framework 13.46.x). T1.h exige 8.7.0 y 13.46.0, así que eso terminaría en `bloqueo.md`. Hoy el working tree ya trae el update (git status: `M composer.json`, `M composer.lock`), así que no afecta.
2. **Los escáneres de la tarea final revisan todo el repo, no solo el diff.** `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` pueden fallar por hallazgos que ya estaban en la BASE. El plan manda a `bloqueo.md` sin editar nada, que es seguro, pero quien lea el bloqueo debe compararlo con la BASE antes de culpar a este cambio.

CRITICA: SIN_OBJECIONES
