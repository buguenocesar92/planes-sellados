# hefesto-app-optica — cierre (6-dic-2026)

Repo: Hefesto-spa/hefesto-app-optica
Estado inicial: PR #2 (feature/cierre-ci → develop) con la CI en rojo: `API PHPUnit` (composer install en la raíz,
"Composer could not find a composer.json file") y `Nuxt typecheck` (`vigentes`, `process` sin @types/node).
El trabajo del carril anterior (artisan, public/index.php, composer.lock, config, @types/node) estaba **sin
commitear** en el worktree, junto con un mecanismo de «fallos conocidos» (`api/tests/fallos-conocidos.txt` +
`scripts/comparar-fallos.php` + `scripts/suite-api.sh`) que daba la CI por verde con 7 tests reales fallando.
**Ese mecanismo se descartó**: habría sido un verde en falso.

Qué hice:
- Commit del esqueleto (49795a7): artisan, public/index.php, bootstrap/providers.php, config, EsquemaServiceProvider
  (macro `check` de las migraciones), composer.lock con PHP 8.4 (`php: ^8.4`), columna `ocurrido_en`, routes/web.php
  roto por un comentario sin abrir, @types/node, package-lock.json, `ResumenRecetas.vigentes`, scripts/install-ci.sh.
- Siete fallos reales corregidos (4e58c65):
  - **Seguridad**: una cuenta inactiva conservaba todas sus capacidades (`CapacidadesDeUsuario`). Ahora quedan todas en false.
  - `CalculadoraDeVencimiento` pasaba el enum a `Vencimiento::anulada(string)` (TypeError).
  - Pruebas de aislamiento: dentro de la transacción de RefreshDatabase el `set_config(..., true)` sobrevive (savepoint);
    pasan a DatabaseTruncation con TRUNCATE directo. La inserción cruzada pasaba `tenant_id` por create() (no asignable
    en masa) y nunca llegaba al WITH CHECK.
  - Fixtures incoherentes: receta vencida con emisión posterior (CHECK de la base), caso «no verificable» que la propia
    suite define como compatible, ojo inválido rechazado por el cast antes de llegar al CHECK.
- CI (88840a8): `scripts/install-ci.sh`, PHP 8.4, y suite con un rol `hefesto_app` sin SUPERUSER/BYPASSRLS
  (con `postgres` la RLS se ignora y el aislamiento no se probaba).

PR: #2 https://github.com/Hefesto-spa/hefesto-app-optica/pull/2   Merge develop: f1784261
Release: #3 https://github.com/Hefesto-spa/hefesto-app-optica/pull/3   Release main: c9f60bea70a5401e6b1fd57d967958135a455369
CI: PR #2 y PR #3 en verde: API PHPUnit pass, Nuxt typecheck pass, Gitleaks pass (+ CodeQL en la release).
Local: Laravel Framework 13.45.0; phpunit 63/63 OK contra PostgreSQL 18.6 con rol sin privilegios; npm run typecheck exit 0.
Producción: no despliega desde GitHub (el repo solo tiene ci.yml; no hay imagen.yml ni RUTA_DESPLIEGUE).
Qué quedó a medias: nada del alcance de CI. Dependabot avisa 5 vulnerabilidades (4 moderadas, 1 baja) en la rama por
defecto: no se trataron en este carril.
