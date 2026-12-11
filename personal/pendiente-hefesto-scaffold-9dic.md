# hefesto-scaffold — cierre del trabajo a medias (9-dic-2026)

- **Repo:** `~/Dev/personal/hefesto-scaffold` · **Rama:** `feature/headless-api-openapi-contract` (sin cambiar)
- **Commits:** `6531668c` (gate + pin + test) · `db9d96cc` (CHANGELOG con el contrato nuevo)
- **Entidad:** Hefesto (personal). Nada municipal tocado.

## Qué estaba a medias

El checkout principal tenía **dos cosas sin commitear**, de dos carriles distintos:

1. `.githooks/pre-push` y `.githooks/strix-guard.sha256` modificados: el gate de secretos con el **rango
   viejo** (`rango="$local_sha"` para una rama nueva) se había cambiado a la plantilla vigente, pero **a medias**:
   el test del repo (`tests/Feature/HookPrePushTest.php`) seguía fijando el rango viejo y el hook **rompía 3
   aserciones** (reproducido: `Tests: 3 failed, 8 passed`).
2. Los 28 assets publicados de Filament (`public/css|js/filament/**`) y `.codex-isolated/hefesto-scaffold-laravel-skeleton/`
   (copia aislada de Codex, con su propio `.git`): **carril ajeno**, no tocado.

## El contrato: qué cambió y por qué (comprobado antes de tocar el test)

- **¿El contrato nuevo está documentado?** Sí, en cuatro sitios:
  - el **propio hook v2** (`hefesto-scaffold/.githooks/pre-push`, bloque de comentario «RAMA NUEVA …»):
    escanea toda la ascendencia (`<sha> --do-walk`) y solo excluye el remoto destino si se puede **probar**
    que es un remoto (nombre seguro, configurado en `git remote`, sin remotos «hijos»);
  - el **plan del carril** `~/Dev/scripts/.worktrees/hooks-rango-20261031/.superpowers/minimax/strix-hooks-rango-nuevo-20261031/plan.md`
    (diagnóstico y tareas) y `…/strix-gate-v2-20261104/plan.md:141` («`instalar-hook` DEPRECADO/no usar»);
  - los **tests del carril** `strix-guard/tests/hallazgos-rango.bats` (cabecera: hallazgos 2 y 3 de la revisión
    externa de scripts#11) y `strix-guard/tests/hooks-regression.bats` («actualiza un V2 puro obsoleto al rango
    nuevo»);
  - el **propagador canónico** `strix-guard/verificacion/propagar-hooks-rango.sh`, que certifica el rango por repo.
- **¿El rango viejo fijaba un comportamiento que ya no debe?** No: fijaba un **defecto**. Con `rango="$local_sha"`
  el escáner trata el sha como revisión suelta (`--no-walk`) y escanea **solo la punta** de la rama nueva: un
  secreto en un commit **intermedio** pasaba sin escanear (verde falso). Además el nombre del remoto entraba sin
  validar en el rango que gitleaks parte por espacios (un destino `--max-count=0` hacía que se escanearan 0 commits).
  El carril lo clasifica como «degradación» y su instalador **repara** los hooks V2 puros con ese rango.
  ⇒ El test se ajustó al contrato vigente; **no se relajó ninguna aserción**: el escaner de mentira ahora
  rechaza la ref cuyo sha **aparece** en el rango (`tests/Feature/HookPrePushTest.php:80`), en vez de exigir que
  el rango sea exactamente el sha.
- El contrato queda además **escrito en el repo**, porque `.githooks/` **viaja a los sistemas generados**
  (`generador/Generacion/PostGeneracion.php:96` pone `core.hooksPath=.githooks`; `hefesto-portal/.githooks/` lo tiene):
  entrada nueva en el `CHANGELOG.md` bajo «Sin publicar» (commit `db9d96cc`).

## Qué completé

1. `6531668c` — `.githooks/pre-push` (plantilla vigente: ascendencia completa en rama nueva, nombre del remoto
   validado antes de excluirlo, re-chequeo del pin antes de invocar el escáner), `.githooks/strix-guard.sha256`
   realineado con el escáner en disco (`da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c` =
   `sha256sum ~/Dev/scripts/strix-guard/strix-guard`) y `tests/Feature/HookPrePushTest.php` ajustado al contrato
   nuevo (3 aserciones: las de las ramas nuevas, líneas 249 y 306, y el comparador del escáner sintético, línea 80).
2. `db9d96cc` — `CHANGELOG.md`: el contrato nuevo, por qué y qué implications tiene para un sistema generado.

## Evidencia

- `vendor/bin/pest tests/Feature/HookPrePushTest.php` → **11 passed (66 assertions)**; antes del ajuste:
  **3 failed, 8 passed** (el fallo reproducido primero, el fix después).
- `shellcheck .githooks/pre-push` → limpio.
- Propagador canónico en modo informe: `personal/hefesto-scaffold → ok · rango nuevo · pin correcto · marcador V2`.
- `vendor/bin/pest tests/Feature` (suite entera) → **394 fallos por `getaddrinfo for db failed`**: el repo exige
  Docker/MariaDB (`make test` o `tools/dev/test-aislado.sh`) y aquí la BD no está arriba. Los 394 son de ese
  entorno (373 en `tests/TestCase.php`); `HookPrePushTest` **no aparece** entre los fallos y pasa en verde.
- Mismo hook byte a byte que el de `infra-contabo`, verificado funcionalmente allí (permite limpio, bloquea con
  `ghp_…`, escanea ascendencia cuando no hay remoto y falla cerrado sin refs).

## Qué quedó fuera (carril ajeno, sin tocar)

- **Los 28 assets de Filament** (`public/css/filament/filament/app.css`, `public/js/filament/**`): al empezar
  este trabajo estaban sucios con la build **v5.10.1** (idénticos a los de `hefesto-portal`, cuyo lock es v5.10.1)
  mientras `composer.lock` fija **v5.11.0** y `HEAD` tiene los assets de v5.11.0
  (`ef2634b7 fix(security): actualiza dependencias vulnerables de Filament`): commitearlos habría sido
  **regresar** ese fix de seguridad, y la causa era `vendor/` desfasado (filament v5.10.1 instalado contra un
  lock en v5.11.0). **No se tocaron.** Durante este pase **otra sesión lo resolvió**: `vendor/` quedó en
  filament **v5.11.0** (= `composer.lock`) y los assets volvieron a su estado de `HEAD`
  (`public/js/filament/filament/app.js` = 19702 bytes = v5.11.0), así que el checkout quedó limpio de eso.
- `.codex-isolated/hefesto-scaffold-laravel-skeleton/` (copia aislada con su propio `.git`): artefacto de otra
  sesión; sigue sin tocarse.
- Push/PR/merge: fuera del encargo (la rama ya está en `origin`, 0/0).

## Hallazgos

1. **El instalador vigente degradaría el gate.** `~/Dev/scripts/strix-guard/strix-guard` (rama
   `feature/mavis-gate-wrapper-v2-2026-10-20`, sin el carril del rango v2 mergeado) sigue embebiendo la
   **plantilla vieja** en su heredoc: `strix-guard instalar-hook` sobrescribiría el hook v2 de cualquier repo con
   la variante que escanea solo la punta. La plantilla v2 solo existe en
   `~/Dev/scripts/.worktrees/hooks-rango-20261031/strix-guard/hooks/pre-push`. **No reinstalar hooks en la flota
   hasta que ese carril se mergee.**
2. **Dos tests del carril `scripts` ya están en rojo** por el **git 2.53**, no por el hook: `hallazgos-rango.bats`
   (casos «solo se excluye un remoto … sin remotos hijos» y «un secreto que solo está en `refs/remotes/origin/foo/`»)
   asumen que se puede crear un remoto llamado `origin/foo`; git 2.53 lo rechaza
   (`fatal: remote name 'origin/foo' is a subset of existing remote 'origin'`). El hook, en cambio, **sí** es
   correcto: hoy ese remoto no se puede crear.
3. El plan maestro v6 (`…/v6-polyglot-kernel/plan.md`) ya avisaba de esto: «el checkout principal está 117
   commits detrás de `origin/develop`, con dos archivos de hooks modificados por otra sesión → nadie construye en
   el checkout principal». Los hooks de este commit son los que ese plan señalaba; el resto del checkout sigue
   para los worktrees del carril v6.
4. **Pendiente de César, no de este carril** (consta en `~/Dev/reports/personal/estado-dev-2c-traductor-6dic.md:48`):
   los sistemas del scaffold generados **antes** de la allowlist se topan con un falso positivo de gitleaks
   (`sk_live_abc123`, el ejemplo de `.claude/skills/laravel-best-practices/rules/config.md:35`) y el gate bloquea
   el push. En el scaffold actual **ya está resuelto**: su `.gitleaks.toml` allowlista `\.claude/skills/` y
   `.agents/skills/`, y los sistemas generados heredan ese archivo (comprobado en `hefesto-portal/.gitleaks.toml`),
   por lo que `gitleaks detect --no-git` aquí **no** reporta ese ejemplo (los 22 hallazgos del árbol son de
   `vendor/` y `.superpowers/`, sin relación). Con el rango v2 el gate escanea **más** commits de una rama nueva,
   así que un sistema con ese ejemplo en su historia sí queda bloqueado: de ahí la importancia de regenerar los
   sistemas affected con el scaffold actual.
