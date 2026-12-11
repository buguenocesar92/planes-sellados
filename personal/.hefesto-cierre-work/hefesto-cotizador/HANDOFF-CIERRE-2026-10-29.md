# Handoff de cierre — Hefesto Scaffold — 2026-10-29

## Objetivo

`buguenocesar92/hefesto-scaffold` es un generador Laravel/Filament y agent-native
para construir proyectos Aegis con API headless, seguridad zero-exposure,
frontends Astro/React, túneles Cloudflare y reconstrucción automática desde CMS.
El flujo de publicación es siempre GitHub → checks → Cloudflare Pages.

## Estado remoto (cierre 2026-10-29)

- `main` recibe en este release todo lo de `develop` hasta el sync #41. El SHA del
  merge de este release es el último de `main`; verificarlo con los comandos de abajo.
- Historial ya fusionado: #34–#36 (zero-exposure, cascarón Python B, CLI agent-native),
  #37 (release), #38 (hotfix de `permissions:` duplicado en `ci.yml`/`generador.yml`),
  #39 (bumps de Dependabot #18/#19 reaplicados), #40 (release de #39), #41 (sync
  `main → develop`: CVE Filament 5.11.0, proxies fail-closed, guardas de arranque),
  #43 y #44 (abajo). PR #30 obsoleto y cerrado.
- Todos los workflows de `main` y `develop` tienen una sola clave `permissions:`.
- `main` 64f7870 (post-hotfix) quedó con CI, Generador y Supply chain en `success` y
  Despliegue `skipped`.

## Correcciones del cierre

- **#43 generador.** (1) Con `--shared=hefesto`, `tools/usar-paquete-compartido.php`
  reescribía imports con `str_replace` y dejaba el bloque `use` desordenado: todo proyecto
  nuevo nacía con Pint (y `lint --strict`) en rojo. `tools/ordenar-imports.php` reordena
  con la misma comparación que Pint. (2) `--frontend=inertia-react` no se generaba con
  npm 10: vitest 4.1.x + vite ≥ 8.2 rompen el arborist (`edgesOut`). Ahora `vitest ^5.0.5`
  y `@types/node ^22.12`. Verificado con npm 10.9.8: generación real, `npm ci`,
  `vitest run` 27/27, `tsc --noEmit`, `pint --test`; suite en serie con MariaDB 1079/0.
- **#44 security.** `scaffold security --sast` sólo corría gitleaks y daba `ok: true`
  aunque no analizara nada. Ahora agrega semgrep (`p/php` + `p/secrets`), informa
  `missing` y, con `--sast` explícito, falla si falta una herramienta. La salida de
  semgrep se reduce a regla/ruta/línea: el secreto encontrado nunca llega al JSON.
- **Dependabot.** Sus runs no reciben secretos de Actions (el repo sólo tiene
  `COMPOSER_GH_TOKEN` como secreto de Actions, ninguno de Dependabot), así que sus PRs
  fallan siempre al clonar el repo privado. Se reaplican a mano en una rama propia
  (#39). Alternativa: crear el secreto de Dependabot `COMPOSER_GH_TOKEN`.

## Pendiente conocido

- **CI de GitHub sin cuota.** Desde #43 los jobs `ubuntu-latest` no arrancan: «recent
  account payments have failed or your spending limit needs to be increased». #43, #44,
  #41 y este release se fusionaron con verificación local y revisión del arquitecto,
  por decisión de César. Al restablecer el cobro, re-ejecutar los workflows del SHA final
  de `main` y aceptar sólo `success`/`skipped`. No hay runner registrado para la etiqueta
  `isla-hefestoscaffold`.
- **PR #42** (README de rojos de entorno) queda abierto: su sección de npm 10 quedó
  obsoleta por #43 (comentado en el PR).

## Comandos de verificación

```bash
git fetch origin
for f in .github/workflows/*.yml; do echo "$f $(git show origin/main:$f | grep -c '^permissions:')"; done
gh run list --repo buguenocesar92/hefesto-scaffold --branch main --limit 10 \
  --json name,status,conclusion,headSha
gh pr list --repo buguenocesar92/hefesto-scaffold --state open
cp -n .env.example .env && php artisan key:generate   # sin .env, Pest da warnings
php -d memory_limit=1G ./vendor/bin/pest              # necesita MariaDB (ver phpunit.xml)
./vendor/bin/pint --test
./vendor/bin/phpstan analyse --memory-limit=1G --no-progress
python3 -m unittest discover -s agent-harness/tests
./bin/scaffold security --sbom --sast --sca --json    # --sast exige gitleaks y semgrep
```

## Arquitectura funcional ya integrada

- Cascarones A–E: core Laravel/Filament, automatización Python/FastAPI, portal
  Astro/React, terreno offline-first y MVP PostgreSQL/RLS.
- Auto-API Filament: schema, listados, detalle por slug/ID y escrituras con scopes.
- Tokens `read:ssg`/`write:cms`, listas CIDR y acceso fail-closed.
- `/admin` sólo por VPN autorizada; API sólo por VPN o Cloudflare Tunnel autenticado
  y Bearer token.
- Cambios en Filament disparan outbox/retry, webhook HMAC y `repository_dispatch`;
  Astro regenera rutas dinámicas y Cloudflare Pages publica desde GitHub.
- CLI PHP y arnés `cli-anything-hefesto` con salida JSON, entrevista arquitectónica,
  recomendación de tecnologías, generación, doctor/test/lint/security/upgrade/evidence.
- Auditorías de PR previas: Pint/Pest, PHPStan 8, Playwright, MariaDB/Postgres,
  Trivy, Gitleaks, npm/composer audit y supply-chain.

## Regla de cierre

No declarar terminado por el hecho de que el PR esté fusionado. El objetivo sólo está
completo cuando el SHA final de `main` tiene workflows cargados y verdes, el handoff
coincide con ese SHA y no quedan cambios locales no explicados. El acceso a GitHub y
cualquier token deben permanecer fuera del repositorio.
