# Plan `inv-composer-org-r2`: endurecer el test de repositorios y cerrar la evidencia

Zona sensible: dependencias y CI. Sigue a `inv-composer-org`: el cambio de URLs ya está hecho en `8321c54`. Este r2
existe por dos motivos:
- la evidencia `final` del r1 quedó abierta, porque el harness mató `carga-segura` con el host cargado y `verificar.sh`
  ya no deja anexar;
- la re-crítica de Gemini del plan r1 (3-dic, `CRITICA: OBJECIONES`) dejó objeciones pendientes.

## Diagnóstico

- `tests/Feature/RepositoriosDeComposerTest.php` (commit `8321c54`):
  - `:21-34` compara cada repositorio con `toHaveKey` y la `url`, pero no exige que sean exactamente 4, que `type` sea
    `vcs` ni que `no-api` sea `true`. `composer.json:106-125` declara `no-api: true`, y sin él Composer consulta
    `api.github.com` y muere sin cuota (lo advierte `tools/usar-paquete-compartido.php:409-411`).
  - No comprueba que `require` (`composer.json:26-28`) y `require-dev` (`:48`) conserven los nombres
    `muni-graneros/laravel-muni-*`, que el plan r1 prohíbe renombrar.
  - `:66-73` busca el dueño viejo en el texto crudo. Da verde falso si el JSON se reescribe con barras escapadas
    (`github.com\/muni-graneros\/`) o si aparece una URL SSH (`github.com:muni-graneros/`).
  - `:58-63` cuenta los paquetes con el prefijo `muni-graneros/laravel-muni-`. Un paquete futuro de la misma
    organización con otro nombre no entraría en la cuenta.
- La objeción 3 de Gemini (el diff del lock) la cerró el arquitecto con evidencia sobre `ed98719..8321c54`:
  - `git diff --numstat` da `9	9	composer.lock`;
  - el filtro estricto (solo `"content-hash"` y las 8 `"url"` de los cuatro paquetes municipales) no deja ninguna línea.

  Las objeciones 1 y 2 eran de procedimiento del r1 y ya no aplican.

## Datos de cliente: no

Solo toca un test. No lee ni envía datos de personas.

## Preparación (antes de cualquier comando)

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
test -x "$S/verificar.sh" && test -x /home/cesar/ai-worktrees/.herramientas/inv-composer-pest.sh && test -x ~/bin/carga-segura && echo PREFLIGHT_OK
```

Si no imprime `PREFLIGHT_OK`, para y escríbelo en `reporte.md`.

Archivos que puedes escribir: `tests/Feature/RepositoriosDeComposerTest.php` (el único que se commitea) y, como evidencia
del harness, `.superpowers/minimax/inv-composer-org-r2/verificacion.txt` (lo anexa `verificar.sh`) y `reporte.md`.
`composer.json` solo se muta de forma temporal en la prueba de mordida, con respaldo y restauración (abajo).

## Hooks omitidos: phpstan del pre-commit

El worktree no tiene Docker y el hook de PHPStan lo exige. Se salta solo ese hook, con su interruptor documentado
`PHPSTAN_HOOK_OMITIR=1`. Los demás hooks corren. Commits con `git -c core.fsmonitor=false commit --only …`.

## Patrones de diseño (Refactoring Guru)

No aplica: es un test de configuración.

## Tarea 1: el test de repositorios no deja pasar defectos

Archivo: solo `tests/Feature/RepositoriosDeComposerTest.php`.

Orden literal:
1. Cambiar el test.
2. `./vendor/bin/pint --dirty --format agent`.
3. Verificación en verde (abajo).
4. Commit.

El código ya está bien: el `--rojo` de esta tarea no es «test antes del código», sino la **prueba de mordida de la
aserción de `no-api`**. Alcance de esa prueba: demuestra solo que la aserción de `no-api` falla si el valor cambia. Las
demás aserciones nuevas (cantidad, `type`, `require`, dueño viejo normalizado, conteo del lock) no se mutan en este
plan; el reporte no debe decir que se probaron por mutación.

Procedimiento exacto, con respaldo fuera del repo y restauración garantizada:

```bash
git diff --quiet -- composer.json || { echo "composer.json ya tenía cambios: para"; exit 1; }
respaldo="$(mktemp -d)"; cp composer.json "$respaldo/composer.json"
trap 'cp "$respaldo/composer.json" composer.json' EXIT
php -r '$j=json_decode(file_get_contents("composer.json"),true); $j["repositories"][0]["no-api"]=false; file_put_contents("composer.json", json_encode($j, JSON_PRETTY_PRINT|JSON_UNESCAPED_SLASHES)."\n");'
bash $S/verificar.sh inv-composer-org-r2 1 --rojo '~/bin/carga-segura inv-composer -- /home/cesar/ai-worktrees/.herramientas/inv-composer-pest.sh tests/Feature/RepositoriosDeComposerTest.php'
cp "$respaldo/composer.json" composer.json; trap - EXIT
git diff --quiet -- composer.json && echo COMPOSER_JSON_RESTAURADO
```

Corre todo eso en **un solo** proceso de shell (el `trap` vive solo ahí) y en primer plano: `verificar.sh` no se corta.
Si no imprime `COMPOSER_JSON_RESTAURADO`, para. Nunca `git checkout -- composer.json`.

Cambios:
- **Caso de `composer.json`:**
  - `expect($repositorios)->toHaveCount(4)`;
  - en cada uno, `type === 'vcs'` y `'no-api' === true`. Alcance: `no-api` protege la **resolución** VCS (Composer no
    consulta la API de GitHub para leer el repositorio). No garantiza que la **descarga** evite `api.github.com`: el
    lock trae `dist.url` en `api.github.com` (`composer.lock:5258-5261`) y CI instala con `--prefer-dist`
    (`consola.yml:104-113`). Ni el test ni el reporte deben afirmar lo contrario;
  - `require` tiene las claves `muni-graneros/laravel-muni-mfa`, `muni-graneros/laravel-muni-shared` y
    `muni-graneros/laravel-muni-ui`;
  - `require-dev` tiene `muni-graneros/laravel-muni-candados`.
- **Caso del dueño viejo:**
  - antes de buscar, normaliza `$contenido = str_replace('\/', '/', strtolower(...))`;
  - rechaza `github.com/muni-graneros/`, `api.github.com/repos/muni-graneros/` y `github.com:muni-graneros/`.
- **Conteo del lock:** no cuentes toda la organización. Para cada nombre de `$esperados` exige que aparezca
  **exactamente una vez** entre `packages` + `packages-dev` del lock. Para todo paquete del lock cuyo nombre empiece
  con `muni-graneros/` (sea de `$esperados` o uno futuro), exige que ni `source.url` ni `dist.url`, normalizadas como
  arriba, contengan `github.com/muni-graneros/`, `api.github.com/repos/muni-graneros/` ni `github.com:muni-graneros/`.
  Un paquete nuevo legítimo de la organización no rompe el test; uno con la URL vieja, sí.
- No cambies nada más del archivo.

Commit:
`PHPSTAN_HOOK_OMITIR=1 git -c core.fsmonitor=false commit --only -m '<mensaje en español con el porqué>' -- tests/Feature/RepositoriosDeComposerTest.php`.

## Verificación (sin Docker, solo los tests puntuales)

Si `carga-segura` espera más de 10 minutos porque el host está cargado, **no lo mates**: espera. Si el harness lo
corta, deja escrito en `reporte.md` dónde quedó.

```bash
# el --rojo ya se registró en la prueba de mordida de arriba
bash $S/verificar.sh inv-composer-org-r2 1 '~/bin/carga-segura inv-composer -- /home/cesar/ai-worktrees/.herramientas/inv-composer-pest.sh tests/Feature/RepositoriosDeComposerTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/VersionDelPaqueteCompartidoTest.php tests/Feature/MfaDelPaqueteTest.php tests/Unit/ImagenesFijadasTest.php'
bash $S/verificar.sh inv-composer-org-r2 final '~/bin/carga-segura inv-composer -- bash -c "./vendor/bin/pint --test tests/Feature/RepositoriosDeComposerTest.php && COMPOSER_DISABLE_NETWORK=1 composer validate --no-check-publish --no-check-all --strict"'
```

**Verificación del PR (la corre el arquitecto después del push), dos entradas `final`:**

```bash
bash $S/verificar.sh inv-composer-org-r2 final 'GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr checks <N> --watch --fail-fast -R Graneros-Municipalidad/inventario-graneros && test "$(GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr view <N> -R Graneros-Municipalidad/inventario-graneros --json headRefOid --jq .headRefOid)" = "$(git rev-parse HEAD)" && echo "headRefOid=HEAD=$(git rev-parse HEAD)"'
bash $S/verificar.sh inv-composer-org-r2 final 'GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr checks <N> -R Graneros-Municipalidad/inventario-graneros --json name,bucket | jq -e '"'"'all(.[]; .bucket == "pass" or .bucket == "skipping") and ([.[] | select(.name == "TypeScript + Vitest + build")] | length >= 1 and all(.bucket == "pass"))'"'"''
```

- Todo en pass o skipping, `headRefOid=HEAD=<sha>`, y el job «TypeScript + Vitest + build» (`consola.yml`) en
  **pass**, no `skipping`.

**Diagnóstico si Consola falla** (lo lee el arquitecto):
- 404 en el paso «Instalar dependencias PHP» (`consola.yml:104-113`): revisar **token, URL y permisos**. El log de
  Composer dice qué repositorio y qué URL dieron 404: con eso se distingue una URL mal escrita o un repositorio
  inexistente (se corrige aquí) de un token sin acceso (`COMPOSER_GH_TOKEN` de la organización, que solo carga César).
- Falla en «Instalar dependencias» (`npm ci`, `consola.yml:127-128`): es `demo-engine`. `package.json:18` y
  `package-lock.json:48` lo bajan de `https://github.com/muni-graneros/demo-engine/archive/refs/tags/v1.18.2.tar.gz`,
  que no es de Composer y va a su propio carril.

Reglas: sin Docker, sin red para Composer, sin suites completas, **sin push**, sin `skip`. `verificacion.txt` es de solo
anexar. `vendor/` está enlazado con enlaces duros: no edites nada dentro. No toques ningún archivo fuera de los listados en «Preparación».

## Fuera de alcance (seguimiento anotado por el arquitecto)

- `package.json:18` y `package-lock.json:48` (`demo-engine` desde `github.com/muni-graneros/…`): carril npm aparte. Hay que
  confirmar si la descarga de la tarball sigue la redirección y si cambia el `integrity`.
- `tools/usar-paquete-compartido.php:201` (`'repositorio' => 'https://github.com/muni-graneros/laravel-muni-shared.git'`)
  y `:458` (filtra URLs con `str_contains($url, 'muni-graneros/')`). Con las URLs nuevas ese filtro deja de coincidir.
  Hoy `VersionDelPaqueteCompartidoTest` pasa porque solo mira la versión, no la URL (`:13-23`): un proyecto generado
  con esa herramienta puede seguir dependiendo de la redirección del dueño viejo. **Este plan no cierra la migración
  de esa herramienta**: queda como seguimiento obligatorio con su propio carril y su test de URL, y el reporte de
  este carril lo dice así.
- Los nombres de paquete `muni-graneros/laravel-muni-*`, `COMPOSER_GH_TOKEN` y los workflows.

## Crítica de Codex (3-dic)

Gemini sin cuota (enfriamiento 16:17), crítica de Codex registrada. Codex criticó en solo lectura
(`codex exec -s read-only`). Veredicto literal: `CRITICA: OBJECIONES`, 8 puntos, los 8 incorporados (alcance de
`no-api`, alcance de la mutación, conteo por nombre esperado, `tools/usar-paquete-compartido.php` como seguimiento
obligatorio, `headRefOid`, mutación con respaldo y `trap`, `$S` y preparación, diagnóstico del 404). Texto completo en
`critica-codex.md`. Se sella con `ARQ_CRITICA_PLAN=0` por la excepción que CEREBRO reactivó el 3-dic. Antes del merge
hace falta la re-crítica de Gemini.

PLAN_LISTO
