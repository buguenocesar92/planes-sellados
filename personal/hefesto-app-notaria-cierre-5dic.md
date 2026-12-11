# hefesto-app-notaria — cierre (6-dic-2026)

Repo: Hefesto-spa/hefesto-app-notaria
Estado inicial: PR #2 (feature/cierre-ci → develop) en rojo: `API PHPUnit` ("Composer could not find a composer.json
file": composer install en la raíz) y `Nuxt typecheck` (`etapa` de tipo unknown en expedientes/[id].vue y `datos`
inexistente en expedientes/index.vue). El esqueleto del carril anterior estaba **sin commitear**, junto con una lista de
14 «fallos conocidos» que daba la CI por verde con tests reales fallando: **descartada**.

Qué hice:
- 41ba2ee esqueleto: artisan, public/index.php, bootstrap/, config, composer.lock PHP 8.4 (`php: ^8.4`), factories,
  SQL de RLS, @types/node, package-lock.json, proxy con readRawBody, scripts/install-ci.sh.
- 5a0eeef fallos reales (API y web):
  - `Controller` base sin `AuthorizesRequests`: cada `$this->authorize()` devolvía 500.
  - SemaforoEtapa comparaba con el reloj real, no con `$ahora` (días negativos); el resumen sin umbral explica que no hay plazo legal.
  - RevisorDeSemaforo dejaba abiertas para siempre las alertas de etapas terminadas.
  - ExpedienteFactory creaba el tipo de operación en otra notaría (RLS lo rechaza).
  - Web: el listado leía `datos` pero el script exponía `data` (la tabla nunca se pintaba); el detalle usa el tipo Expediente.
  - Tests: `/api/v1` → `/v1` (la API sirve /v1; /api es el proxy de Nuxt), APP_KEY generada al vuelo (no se versiona
    ninguna clave), `meta.total`, UPDATE sobre fila oculta por RLS (0 filas), contexto probado con transacciones reales.
- f059275 CI: scripts/install-ci.sh, PHP 8.4, suite con rol `hefesto_app` sin SUPERUSER/BYPASSRLS.

PR: #2 https://github.com/Hefesto-spa/hefesto-app-notaria/pull/2   Merge develop: b46997ba
Release: #3 https://github.com/Hefesto-spa/hefesto-app-notaria/pull/3   Release main: fa9eb1097fbe3749a72c757ff2c9839810224c91
CI: PR #2 y PR #3: API PHPUnit pass, Nuxt typecheck pass, Gitleaks pass (+ CodeQL en la release).
Local: Laravel Framework 13.45.0; phpunit 50/50 OK (PostgreSQL 18.6, rol sin privilegios); npm run typecheck exit 0.
Producción: no despliega desde GitHub (solo ci.yml).
Qué quedó a medias: nada del alcance de CI.
