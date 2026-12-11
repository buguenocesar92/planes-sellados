# hefesto-portal — runner de CI según cuota (`RUNNER_CI`)

**Fecha:** 2026-11-16 · **Entidad:** KraftDo / Hefesto (`buguenocesar92`) · **Rama:** `feature/claude-runner-ci` ·
**Base:** `66816a2` · **Commit:** `f7e6d09` · **Estado:** aprobado, sin publicar (push/PR fuera de alcance del plan).

## Qué se hizo

Cuatro jobs del repo corrían fijos en `ubuntu-latest`. Con la cuota de GitHub Actions
agotada (o el pago fallido), GitHub los rechaza y no corren: el vigilante de `ci-xeon`
pone entonces la variable de repositorio `RUNNER_CI=xeon` y esos jobs deberían ir a la
VM QEMU de un solo uso del Xeon. Con `runs-on` fijo, la variable no llega a importar:
el job se queda en GitHub y no corre mientras dure el corte.

Ahora los cuatro eligen runner con una expresión:

```
runs-on: ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
```

- `ci.yml` / `seguridad` (Trivy), `ci.yml` / `e2e` (Playwright), `ci.yml` / `secretos`
  (gitleaks), `consola.yml` / `consola` (TypeScript + Vitest + build).
- Con `RUNNER_CI=xeon` → `self-hosted`/`xeon-ci` (la VM del Xeon). Sin la variable →
  `ubuntu-latest`, como siempre.
- Las PR de **Dependabot** van siempre al Xeon: Dependabot no recibe `vars`, así que
  su término va aparte. Consecuencia conocida: las PR de Dependabot van al Xeon haya
  cuota o no; si el Xeon está caído, quedan en cola.
- Las PR desde **forks** van SIEMPRE a GitHub (`head.repo.full_name == repository`):
  nunca código ajeno en hardware propio.
- Cada job lleva encima el comentario que explica el porqué.

## Lo que NO se tocó (y queda pendiente de decisión)

- **`ci.yml/tests` (Pint + Pest), el job principal: sigue en `ubuntu-24.04`.** Con la
  cuota agotada **ese job no corre**. Está declarado como excepción en el test, con su
  motivo (la diferencia de qpdf con `ubuntu-latest`), porque pasarlo al Xeon es otra
  decisión: parece compatible con la VM (`ImageOS=ubuntu24`, qpdf por apt con sudo,
  `sudo tee -a /etc/apt/hosts`, postgres desde internet), pero no lo da por hecho el
  plan.
- `desplegar.yml` y `migrar.yml` (runner de la isla `[self-hosted, isla-portal]`).
- Permisos, `uses:`, pasos, `services`, `env`, `dependabot.yml`.

## Verificación

| Qué | Resultado |
|---|---|
| Test nuevo + los 3 candados que leen los workflows | 35 tests, exit 0 |
| Suite completa del repo | 2427 pasaron, 80 saltados, exit 0 |
| PHPStan nivel 8 | `[OK] No errors` |
| Pint | `pint --test` sobre todo el árbol: 809 archivos, PASS |
| actionlint (1.7.7) | exit 0 |
| red-team-fuzzer / universal-pattern-detector | 0 hallazgos |

Revisión del arquitecto: Codex (CAMBIOS en la ronda 1 → corregido: la verificación
exacta de Pint quedó en verde con contenido) y Codex + Gemini (APROBADO final).

## Seguridad: por qué una PR corre en el runner propio

Un escáner automático marcó **MEDIUM «Untrusted pull-request code execution on a
self-hosted runner»**. Se documentó y **no se cambió la expresión** (es la decisión
sellada del plan, revisada por Codex y Gemini); lo que sigue es el análisis, con la
documentación de GitHub verificada:

- **PR desde un fork → GitHub.** La condición `head.repo.full_name == github.repository`
  lo rechaza: nunca código ajeno en hardware propio.
- **PR de Dependabot → Xeon, pero SIN secretos del repo.** GitHub: «Workflows triggered
  by Dependabot pull requests are treated as though they are from a forked repository» →
  sin secretos y con `GITHUB_TOKEN` de sólo lectura. El workflow ya lo contempla
  (`if [ -n "$COMPOSER_GH_TOKEN" ]` con aviso de que sólo se pueden bajar paquetes
  públicos).
- **PR desde una rama del propio repo → Xeon, con `COMPOSER_GH_TOKEN`.** Quien tiene
  push ya puede leer ese secreto en cualquier CI, incluso en GitHub-hosted: no hay
  escalamiento.
- El trigger es `pull_request`, **no** `pull_request_target` (que es justamente el que
  GitHub marca como peligroso con contenido no confiable).
- La VM del Xeon es de un solo uso (QEMU efímera, registro JIT, sin LAN), la mitigación
  que GitHub recomienda para self-hosted runners.

**La variante «más segura» que propone el escáner** (sólo `push` a la rama por defecto)
deja **todas** las PR en GitHub-hosted: con la cuota agotada, **ninguna PR se valida**.
Es exactamente el problema que este plan viene a resolver, y el plan asume ese coste a
conciencia («consecuencia conocida»).

**La palanca real está en otro lado:** en que la VM del Xeon se destruya de verdad
después de cada job y en que el runner JIT no se reutilice. Eso es del plan de
`ci-xeon`, que este no toca.

## Dos cosas del entorno que conviene que sepa

- **Pint `--dirty` no funciona en un worktree:** `.git` es un archivo que apunta al
  `.git` del checkout principal, y `tools/dev/test-aislado.sh` monta el checkout en
  `/app` y nada más, así que dentro del contenedor git no encuentra el repositorio y
  Pint aborta. En el checkout principal el `.git` es un directorio y funciona sin más.
  Para correrlo se usó un envoltorio de `docker` (fuera del repo) que le da al
  contenedor, en solo lectura, el mismo `.git` que el checkout principal tiene de
  fábrica. El chequeo es el mismo.
- **`composer install` republica los estáticos de Filament** en `public/` (script
  `post-autoload-dump` → `artisan filament:upgrade`). Como el `composer.lock` de este
  worktree es más nuevo que los assets commiteados, esos cambios se restauraron antes
  de commitear: el diff final son sólo los 3 archivos del plan.
