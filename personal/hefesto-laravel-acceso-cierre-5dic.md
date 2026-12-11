Repo: hefesto-laravel-acceso
Estado inicial: rama `plan/hefesto-laravel-acceso` publicada, 1 commit por delante de `origin/develop`
  (`81f0679 chore: publica cambios locales pendientes`), sin PR. La rama base era `d21ac62`, **36 commits
  atrás** de `develop`: su merge habría revertido el SSO que exige MFA del IdP (PR #14), los hooks con la
  regla de tags (PR #16), el piso de Filament `^5.12.2` y el trabajo de CI (PR #15). `origin/main` en
  `2a43783` (release 0.2.0), `origin/develop` en `49e5029`. Sin PR abiertos hacia `main`.

Qué hice:
- Aislé el trabajo en un worktree (`/home/cesar/ai-worktrees/acceso-cierre`) desde `origin/develop`, y
  **rebaseé el contenido** del commit de `plan/` sobre `develop` con `git cherry-pick`, en vez de mergear la
  rama estancada. Un solo conflicto (`composer.json`): lo resolví **uniendo** las dos partes — el piso de
  Livewire `^4.4.8` y Filament `^5.12.2` que traía `develop` (más los avisos de seguridad que corregieron)
  con `spatie/laravel-activitylog` que traía el commit de `plan/`.
- **Terminé lo que estaba a medias, con TDD, en dos frentes:**
  1. **La auditoría guardaba la dirección IP completa.** El commit de `plan/` escribía
     `request()->ip()` en el rastro. El plan sellado del carril `auth-auditoria-arcop` de este mismo repo lo
     prohíbe sin rodeos («IP siempre truncada (/24 IPv4, /48 IPv6) o HMAC con sal; nunca completa»), y la
     Ley 21.719 obliga a reducir el dato que identifica a una persona concreta. Añadí
     `src/Support/RedDelOrigen.php` y moví la reducción al servicio (`RegistroDeAccesos`), no a quien llama:
     quien pase la IP completa no la escribe. Tests: `190.22.141.77` → `190.22.141.0/24`,
     `2800:150:a01:7:1::9` → `2800:150:a01::/48`, y `sin-red` para lo que no es una IP. Verificados en rojo
     revirtiendo el fix del servicio (fallan con la IP completa en vez del prefijo).
  2. **El job de CI «Pest sobre PostgreSQL» fallaba.** La primera corrida del PR cayó solo en ese job. La
     causa no era la suite: era el paso que verifica, después de la corrida, que la suite corrió contra
     PostgreSQL de verdad. La consulta estaba copiada del job de MariaDB y pedía `prueba.migrations`, pero en
     PostgreSQL `prueba` es el nombre de la **base**, no de un esquema: la tabla `migrations` vive en el
     esquema `public` (donde la crea la conexión del paquete, con `search_path=public`). Lo reproduje contra
     un `postgres:17-alpine` local: con `prueba.migrations` la cuenta da 0 y el job sale con error; con
     `public.migrations` da 2 y el job pasa. El script local `tools/pest-pgsql.sh` ya usaba
     `public.migrations`: el que se había equivocado era el job. Corregido en `fix(ci)`.
- **Versión 0.3.0**: los paquetes de Composer de este ecosistema no llevan campo `version` en `composer.json`
  (la versión la da el tag); subí la versión en el `CHANGELOG.md` y marqué los cambios incompatibles con
  **Rompe**. El commit toca la API pública: `spatie/laravel-activitylog` pasa a ser dependencia obligatoria.
- Publicación, PR a `develop`, CI verde en los tres jobs, merge con `--merge` (vía `merge-gated.sh`), PR de
  release `develop`→`main`, merge con `AUTORIZAR_MAIN=1`, y tag `v0.3.0` verificado con `git merge-base
  --is-ancestor` contra el merge de `develop` (`68b5810`) antes de empujarlo.

PR: #19 https://github.com/Hefesto-spa/hefesto-laravel-acceso/pull/19 (→ develop)
    #20 https://github.com/Hefesto-spa/hefesto-laravel-acceso/pull/20 (→ main)
Merge develop: 68b58100644ba7c5c860b066f1cc93ee181da665
Release main: e3318352a39fa0ccb2c8253a9fa2b9f50ed95566
Tag: v0.3.0 (anotado; `git merge-base --is-ancestor 68b5810 v0.3.0` = OK. Verificado además por API: el tag
  apunta a `e331835`, que es exactamente `main`)

CI: verde en los dos PRs, en los tres jobs.
  - PR #19: `Pint + PHPStan + Pest` — success (54s); `Pest sobre MariaDB` — success (1m25s); `Pest sobre
    PostgreSQL` — success (1m14s), run 47600532123. (La corrida anterior, 47599525838, falló solo en el job
    de PostgreSQL por el defecto del paso de verificación, ya descrito y corregido.)
  - PR #20: los tres jobs — success (54–57s, 1m16–1m38s), runs 47600822727 y 47600871156.
  - Local antes del PR: `./vendor/bin/pest` → **175 passed** (559 assertions); `./vendor/bin/pint --test` →
    `{"tool":"pint","result":"passed"}`; `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress`
    (nivel 8, sin baseline) → `[OK] No errors`; `composer audit --no-dev --format=plain` → sin avisos.

Producción: no despliega. El repo es una librería de Composer sin imagen ni flujo de despliegue; lo que se
publica es el tag `v0.3.0` para que los consumidores lo instalen por VCS.

Qué quedó a medias:
- **Aviso a los consumidores (este es el paquete que más se usa: `hefesto-scaffold` y los sistemas
  municipales).** `spatie/laravel-activitylog` pasa a ser dependencia **obligatoria**: el sistema tiene que
  publicar y correr las migraciones de `spatie/laravel-activitylog` (`vendor:publish --tag=activitylog-migrations`
  + `migrate`) **antes** de actualizar a la 0.3.0. Sin la tabla `activity_log`, el provider del paquete falla
  al arrancar —a propósito: es mejor un arranque ruidoso que un acceso sin rastro en silencio. El README lo
  dice. **Esto es una acción manual pendiente en los sistemas adoptantes**; no la hice porque no está en el
  encargo y son repos de otros carriles (y los municipales, que este carril no toca).
- **`hefesto/laravel-shared` tiene un tag `v0.3.0` publicado solo en el checkout local**, no en
  `Hefesto-spa/hefesto-laravel-shared` ni en el fork personal (los dos remotos siguen con `v0.1.0` y
  `v0.2.0`). No lo toqué (no estaba en el encargo), pero mientras tanto el `shared` que se puede instalar es
  el 0.2.0.
- **La decisión de quién es dueño del segundo factor sigue pendiente.** `docs/DECISION-SEGUNDO-FACTOR.md`
  deja el análisis escrito (Opción A: que `hefesto/laravel-mfa` sea el dueño; Opción B: que `acceso` conserve
  el suyo) y sus consecuencias, con la recomendación. Mientras tanto este paquete conserva su propia
  implementación y **no** declara `hefesto/laravel-mfa`. La decisión es de César, no del código.
- Quedan dos PRs abiertos que no toqué: #18 «CI fuera del Xeon» y #17 «advertencia de tenancy en las marcas
  de MFA y SSO», más el DRAFT #10 «Adoptar hefesto/laravel-ui 1.0».

---

## Barrido de PRs huérfanos, 6-dic-2026: PR #18 «CI fuera del Xeon»

Repo: Hefesto-spa/hefesto-laravel-acceso
Estado inicial: #18 (`ci/sin-xeon` → `develop`) abierto desde el 4-dic, `CONFLICTING`, 19 commits atrás. Ningún carril lo tenía: el informe de las 12:16 no lo menciona y el de cierre dice «no lo toqué».
Qué hice: rama `bugfix/ci-sin-xeon` (el gate no acepta `ci/*`) = commit `370353d` + merge de `develop` (`f509f9b`). En el conflicto, `develop` había sumado el job `test-pgsql`: pasó de `ubuntu-latest` a `ubuntu-24.04`, «CI listo» también lo espera y `CI_SIN_XEON_JOBS` lo incluye. PR #25 → `develop`; cerré el #18 como superado (la rama `ci/sin-xeon` no se borró). Release #26 → `main`.
PR: #25 https://github.com/Hefesto-spa/hefesto-laravel-acceso/pull/25   Merge develop: `cc40eab67cd672ab06aa390a19363b008fe42dd8`   Release main: #26 → `8bd19a147119b4ef6cfcb383098fd25cbc14337a`
CI: local `pest` 201 en verde, `pint --test` y `phpstan` OK. #25 sobre `f509f9b`: Pint + PHPStan + Pest, Pest sobre MariaDB, Pest sobre PostgreSQL y CI listo, todos success. #26: success. Push a `main` `8bd19a14`: success.
Producción: no despliega (librería de Composer).
Qué quedó a medias: sin tag. El cambio es solo de CI; `v0.4.0` ya existe y los tags los empuja César. El #10 (borrador, «Adoptar hefesto/laravel-ui 1.0 y CI en el Xeon») sigue abierto, sin tocar.
