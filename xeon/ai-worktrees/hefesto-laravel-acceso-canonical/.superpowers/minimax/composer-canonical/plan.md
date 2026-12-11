# composer-canonical: los repositorios vcs privados de hefesto-laravel-acceso vuelven a ser canónicos

> Construye haiku headless; revisa Copilot cuenta 2. Lo lanza el coordinador, no el arquitecto.
> Si `verificacion.txt` tiene un bloque `### VERIFICAR inicio` sin su fin, NO lo toques: escribe `bloqueo.md` con la línea y PARA.

Repo `Hefesto-spa/hefesto-laravel-acceso`, worktree `~/ai-worktrees/hefesto-laravel-acceso-canonical`, rama `bugfix/composer-canonical`
desde `origin/develop` (base `d29856e9030ccdd6da175cc5ac1efbc0e4e2a8fc`; en `main` las líneas son iguales). `vendor/` ya está copiado en el worktree
(está en `.gitignore`); no se instala nada.

## Datos de cliente: no

## Diagnóstico

- `composer.json:81 y :87` declara `"canonical": false` en `hefesto-ui` (`hefesto/laravel-ui`) y `hefesto-shared` (`hefesto/laravel-shared`).
- Con `canonical: false`, Composer sigue buscando el mismo nombre en los repositorios siguientes —Packagist va siempre
  implícito al final— y elige la versión más alta. Los paquetes `hefesto/*` son privados y **no** existen en Packagist
  (`https://repo.packagist.org/p2/hefesto/laravel-shared.json`, `…/laravel-ui.json` y `…/laravel-candados.json`
  responden 404 el 2026-12-06), así que cualquiera puede registrar el nombre y publicar, por ejemplo,
  `hefesto/laravel-shared 0.999`: Composer lo preferiría sobre el `v0.2.0` propio (confusión de dependencias).
- Documentación oficial (Composer 2, «Repository priorities»,
  https://getcomposer.org/doc/articles/repository-priorities.md#canonical-repositories): «By default in Composer 2.x all
  repositories are canonical»; un repositorio canónico detiene la búsqueda en cuanto contiene el paquete, y la propia
  página pone como ejemplo de riesgo un repositorio privado no canónico frente a una versión mayor publicada en
  packagist.org. Borrar la línea deja el valor por omisión (`true`).
- Comprobado por el arquitecto antes de sellar (copia de `composer.json` sin la línea, fuera del repo, sin `.env`):
  `composer validate` → válido; `composer install --dry-run --no-scripts --no-plugins` resuelve el árbol completo con
  `hefesto/laravel-shared v0.2.0`, `hefesto/laravel-ui v0.2.1` y `hefesto/laravel-candados v0.1.1` desde los repositorios vcs propios y ningún otro paquete del árbol comparte nombre con ellos (los nombres
  `hefesto/*` no existen en Packagist). `hefesto-candados` ya es canónico (no declara la opción) y resuelve igual.
- Ni el README, ni `docs/`, ni `CHANGELOG.md`, ni los workflows citan `canonical`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es borrar una opción de configuración; un arreglo de causa no es un patrón.

## Restricciones del constructor (haiku headless)

- Sin red, Docker, `git push`, PR, merge, `stash`, `reset`, `rebase`, `checkout` ni `commit --amend`.
- Nunca `pkill`; si hay que detener algo, por PID.
- Sin variables `*_OMITIR`, sin `--no-verify` ni otra forma de saltar hooks, sin tocar `core.hooksPath`, sin
  `composer install`/`update`/`require`.
- Solo se tocan `composer.json` y `tests/RepositoriosCanonicosTest.php`. Ningún otro archivo (ni `CHANGELOG.md`, ni el plan).
- Commits en español y **sin** atribución a IA (nada de `Co-Authored-By`, «Claude», «Generated with», etc.).
- `verificacion.txt` se escribe solo con `verificar.sh`; nunca se edita, se borra ni se regenera.
- Si algo del plan no se puede cumplir, `bloqueo.md` con el motivo literal y PARA.

## Tarea 1: `composer.json` sin `canonical: false`, con su test

**Archivos:** `tests/RepositoriosCanonicosTest.php` (nuevo) y `composer.json`.

**1. Test primero.** Crear `tests/RepositoriosCanonicosTest.php` con este contenido exacto:

```php
<?php

declare(strict_types=1);

/**
 * Los paquetes hefesto/* son privados y no están publicados en Packagist. Un
 * repositorio declarado con `canonical: false` hace que Composer siga buscando
 * el mismo nombre en los repositorios siguientes (Packagist va siempre último)
 * y elija la versión más alta: quien publique `hefesto/laravel-shared 0.999`
 * en Packagist se instalaría en lugar del paquete propio (confusión de
 * dependencias). Con el valor por omisión de Composer 2 (canónico) Packagist
 * no se consulta para un nombre que ya está en el repositorio propio.
 * https://getcomposer.org/doc/articles/repository-priorities.md#canonical-repositories
 */
it('declara canónicos todos sus repositorios', function () {
    $composer = json_decode((string) file_get_contents(__DIR__.'/../composer.json'), true, flags: JSON_THROW_ON_ERROR);

    $repositorios = array_filter($composer['repositories'] ?? [], 'is_array');

    expect($repositorios)->not->toBeEmpty();

    foreach ($repositorios as $nombre => $repositorio) {
        expect($repositorio['canonical'] ?? true)
            ->toBeTrue("el repositorio {$nombre} no es canónico");
    }
});
```

**2. Rojo** (debe fallar porque `composer.json` todavía declara `canonical: false`):

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" composer-canonical 1 --rojo '~/bin/carga-segura canon-acceso -- vendor/bin/pest --colors=never tests/RepositoriosCanonicosTest.php'`

Salida esperada: `Tests:    1 failed`, y `verificar.sh` sale 0 (rojo confirmado).

**3. Cambio exacto** en `composer.json` (dos veces, una por repositorio listado en el diagnóstico). Antes:

```json
            "no-api": true,
            "canonical": false
```

Después (se borra la línea **y** la coma final de `"no-api": true`, para que el JSON siga siendo válido):

```json
            "no-api": true
```

No se cambia nada más del archivo (ni orden, ni sangría, ni salto de línea final).

**4. Verde:**

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" composer-canonical 1 '~/bin/carga-segura canon-acceso -- vendor/bin/pest --colors=never tests/RepositoriosCanonicosTest.php'`
  → `Tests:    1 passed`.
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" composer-canonical 1 'composer validate --no-check-publish'` → `./composer.json is valid`.
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" composer-canonical 1 'vendor/bin/pint --test tests/RepositoriosCanonicosTest.php'` → `passed`.

**5. Commit** (el mensaje ya está escrito en `.superpowers/minimax/composer-canonical/commit-1.txt`; no se edita):

```bash
git add -- tests/RepositoriosCanonicosTest.php
git -c core.fsmonitor=false commit --only -F .superpowers/minimax/composer-canonical/commit-1.txt -- composer.json tests/RepositoriosCanonicosTest.php
```

**Criterios de aceptación:**
1. `grep -c '"canonical"' composer.json` da `0`.
2. `git diff d29856e -- composer.json` solo quita las dos líneas `"canonical": false` y la coma final de la línea anterior (`--numstat` = `2 4`; lo comprueba la verificación final 1).
3. El test nuevo falla sobre la base y pasa después del cambio.
4. Un solo commit, con exactamente `composer.json` y `tests/RepositoriosCanonicosTest.php`.

**Alcance:** ningún otro archivo; si el pre-commit (gitleaks + pint + phpstan sobre lo staged) falla, se corrige el
test (no el hook) o se escribe `bloqueo.md`.

## Verificación final

Todas con `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`, en la raíz del worktree:

1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" composer-canonical final 'test "$(git branch --show-current)" = bugfix/composer-canonical && git merge-base --is-ancestor d29856e9030ccdd6da175cc5ac1efbc0e4e2a8fc HEAD && test -x vendor/bin/pest && ! grep -q "\"canonical\"" composer.json && test "$(git diff --name-only d29856e9030ccdd6da175cc5ac1efbc0e4e2a8fc..HEAD | sort | tr "\n" " ")" = "composer.json tests/RepositoriosCanonicosTest.php " && test "$(git diff --numstat d29856e9030ccdd6da175cc5ac1efbc0e4e2a8fc..HEAD -- composer.json)" = "$(printf "2\t4\tcomposer.json")"'`
2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" composer-canonical final 'composer validate --no-check-publish'`
3. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" composer-canonical final '~/bin/carga-segura canon-acceso -- vendor/bin/pest --colors=never --fail-on-incomplete'`
4. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" composer-canonical final '~/bin/carga-segura canon-acceso-rtf -- red-team-fuzzer .'`
5. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" composer-canonical final '~/bin/carga-segura canon-acceso-upd -- universal-pattern-detector --with-semgrep .'`
6. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" composer-canonical final 'gitleaks git --log-opts="d29856e9030ccdd6da175cc5ac1efbc0e4e2a8fc..HEAD" --redact --no-banner .'`
7. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" composer-canonical final '! git log --format=%B d29856e9030ccdd6da175cc5ac1efbc0e4e2a8fc..HEAD | grep -i -E "co-authored-by|generated with|claude|anthropic|minimax|haiku|copilot|openai" && test -z "$(git status --porcelain)"'`

**Remoto** (lo corre el coordinador después de empujar la rama y abrir el PR a `develop`; el constructor no):

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" composer-canonical final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-laravel-acceso --intervalo 120'`

## Fuera de alcance

- `CHANGELOG.md` y la versión del paquete: la entrada la agrega quien publique la release.
- `main`: entra por el flujo develop → main, no en esta rama.
- Los otros repos de Hefesto con la misma opción: cada uno tiene su propio plan `composer-canonical`.
- `composer.lock` (no se versiona en esta librería) y cualquier `composer install`/`update`.
- Reemplazar `vcs` por un índice Composer privado o fijar `"packagist.org": false`.

PLAN_LISTO
