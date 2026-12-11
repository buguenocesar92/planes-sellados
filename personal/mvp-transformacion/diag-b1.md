# Diagnóstico B1: 5 apps propias hacia "Hefesto de punta a punta"

Fecha 2026-12-06. Solo lectura. Todo se midió sobre `origin/main` (la copia local de varios repos está atrasada; ver tabla). Nada se ejecutó (sin composer, npm, docker ni tests): "arranca" se infiere de archivos y de lo que dice el propio repo.

## Hallazgo transversal

De los 5, **solo veterinaria es Laravel**. Los otros 4 no son Laravel: 3 son Next/vinext (pnpm/npm) y 1 es Python FastAPI + React. El punto (1) (paquetes `hefesto/laravel-*`) y buena parte del punto (2) no se pueden cumplir en esos 4 sin reescribirlos en el scaffold. Esto contradice la premisa "esqueletos sin artisan"; solo se cumplía en la copia local atrasada de veterinaria.

## Resumen

| Repo | Remoto | Stack | Copia local vs origin | PR abiertos | CI (últimos) |
|---|---|---|---|---|---|
| hefesto-app-veterinaria | Hefesto-spa/hefesto-app-veterinaria | Laravel 13 + Nuxt 4 (Vue) | main, **atrás 35** (HEAD 35c7762, origin 9ca76ae) | 0 | CI success (develop, main) |
| hefesto-arriendos-supabase-odoo | Hefesto-spa/… | Next 16.3.4 / vinext + Supabase/SQLite | rama feature/odoo-migracion-arriendos-20261206, atrás 12 (e0db607 vs 62babb5); limpia | 0 | CI, Despliegue, CodeQL success |
| hefesto-cotizaciones-supabase-odoo | Hefesto-spa/… | idéntico a arriendos | rama feature/odoo-migracion-cotizaciones-20261206, atrás 12 (cc4c5e0 vs 171c304); limpia | 0 | CI, Despliegue, CodeQL success |
| hefesto-lead-finder-coolify | **Hefesto-spa/hefesto-lead-finder** (privado; el nombre `-coolify` es solo el directorio local) | Python 3.12 FastAPI + React 19 | rama ensayo/coolify-leadfinder, 4 adelante / **148 atrás** de origin/main (550085d); 1 línea modificada en .gitignore | 0 abiertos (#19 a #23 fusionados) | CI success x3 |
| hefesto-pos-source | Hefesto-spa/… (**ARCHIVADO**) | Next 16.3.4 / vinext + D1 | main atrás 6 (3e04f2b vs 9874d8d); `.gitignore` modificado y `middleware.js` + `tests/middleware.test.mjs` sin seguir (ya están en origin: chocarán al hacer pull) | 0 (#1, #2 fusionados) | ci success x3 |

No existe `Hefesto-spa/hefesto-lead-finder-coolify` ni `buguenocesar92/hefesto-lead-finder-coolify`. El repo vive en Hefesto-spa/hefesto-lead-finder.
Los PR de cotizaciones y arriendos: 0 abiertos al consultar; no se tocó nada.

## 1. hefesto-app-veterinaria

- **Stack** (`api/composer.json`, `web/package.json`): PHP ^8.3 (medido 8.4.28), laravel/framework ^13.37 (lock 13.42.0), socialite ^5.31, firebase/php-jwt ^7.2, predis ^3.7, phpunit ^13.0.3; PostgreSQL 18.6 con RLS. Web: nuxt ^4.6.2, vue ^3.5.44, vue-router ^5.4.0, typescript ^5.9.2. Auth OIDC vía Authentik.
- **Arranca:** sí en origin/main (`api/artisan`, `api/public/index.php`, `bootstrap/providers.php`, `composer.lock`). `docs/ESTADO-REAL.md:1-30`: instala, migra 19 migraciones, 57 rutas, suite 85/95 (10 fallos conocidos, 6 causas G2-G7) y **nadie puede iniciar sesión** (G2/G6). La copia local atrasada sí es esqueleto parcial; origin no.
- **Tamaño propio:** ~12.956 líneas PHP (api/app, routes, config, database, tests; 87 archivos en app+database) y ~1.026 líneas web (Nuxt). 192 archivos versionados.
- **Puntos:**
  1. Paquetes compartidos: **falta**. Ningún `hefesto/*` en `api/composer.json:10-16`. Auth propia con Authentik/Socialite/php-jwt (`api/app/Services/Auth/*`).
  2. Privacidad: **falta**. Sin BuscadorDePersonas ni comoSeBusca. `docs/07-SEGURIDAD-Y-LEY-19628.md` cita la Ley 19.628; `docs/ESTADO-REAL.md:170` admite que debe ser 21.719. Sí hay bitácora inmutable de fichas (`Services/Ficha/BitacoraFichas.php`, `AuditarFicha`) y RLS por clínica. RUT sin validar dígito (`TutorController.php:111`).
  3. CI: **hecho/casi**. `.github/workflows/ci.yml`: checkout fijado a sha de 40 (`3d3c42e5…`), `permissions: contents: read` (línea 16), ubuntu-24.04, corre `herramientas/probar.sh` (migra en Postgres y compara con fallos conocidos) y verifica la imagen; agregador "CI listo". Parcial por los 10 fallos "conocidos" tolerados.
  4. Despliegue: **falta**. No hay workflow de despliegue; solo `deploy/` (Dockerfile, compose, Caddy) sin condición `Hefesto-spa/*` ni verificación.
  5. Marca/WCAG: **falta**. Interfaz Nuxt/Vue; Vue está vetado por la regla de stack. Sin evidencia de WCAG (grep de `wcag|aria-` en web/ vacío).
- **Recomendación: transformar la API, regenerar la web.** La API es Laravel real, con tests de aislamiento y RLS, y vale conservarla. Hay que (a) agregar los 5 paquetes hefesto/*, reemplazando el auth Authentik por laravel-acceso/mfa o integrándolo; (b) módulo de privacidad y base legal 21.719; (c) cerrar G2/G6 (login); (d) workflow de despliegue con condición Hefesto-spa; (e) **reescribir la web Nuxt/Vue en Inertia+React** (Vue vetado) o Blade/Filament. Estimación: **9-11 tareas** (3 paquetes/auth, 2 privacidad, 1 login/fallos conocidos, 1 despliegue, 3-4 frontend). Hacer primero `git pull` en la copia local (atrás 35).

## 2 y 3. hefesto-arriendos-supabase-odoo y hefesto-cotizaciones-supabase-odoo

Son prácticamente el mismo kit (mismo `package.json`, mismas carpetas, ~mismo tamaño); cambia el dominio.

- **Stack** (`package.json`): name `site-creator-vinext-starter`, Node >=22.13, next 16.3.4, react/react-dom 19.2.6, vinext 1.0.0-beta.5, vite 8.0.13, drizzle-orm 0.45.2, tailwindcss 4.2.1, typescript 5.9.3, wrangler 4.92.0, zod ^3.25.76, pnpm. Servidor portable propio (`portable/`, Node 22) con Supabase PostgreSQL o SQLite; Odoo solo como CSV de preparación (`migration/prepare_odoo.py`, `docs/INSTALACION.md:26`), sin conexión automática.
- **Arranca:** sí como app Node/Next (tiene package.json, app/, portable/Dockerfile, `/health`). Es un starter de plataforma de sitios generado, no un esqueleto roto. `catalogo.yaml`: `estado: imagen_verificada_sin_despliegue`, `url: null`, Coolify "sin_alta" (GitHub App sin app_id, deploy keys desactivadas en la org).
- **Tamaño propio:** poco. app ~160 líneas (una `page.tsx` monolítica con JSX en línea), lib ~80, db 15, migration ~18, supabase SQL 25, portable 60, hooks 19, tests ~325, scripts ~2.000 (casi todo arnés), más 62 componentes shadcn de plantilla. ~53 archivos de código no-plantilla.
- **Puntos:**
  1. Paquetes compartidos: **falta, no aplicable** (no es Laravel). `catalogo.yaml:37` lo reconoce: "laravel-acceso y laravel-mfa son paquetes de panel, sin OIDC".
  2. Privacidad: **falta**. `catalogo.yaml:38`: la búsqueda de clientes ocurre en el navegador; no hay buscador en el servidor ni contrato `comoSeBusca()`. Sin mención de Ley 21.719.
  3. CI: **hecho**. `.github/workflows/ci.yml`: checkout `3d3c42e5…` y setup-node `8fccf151…` fijados a 40, `permissions: contents: read` (líneas 9-10); corre `npm test`, typecheck, lint, build portable, `check:coolify` y gitleaks. CI success en main. Es suite real del kit (tests de contraste, catálogo, etc.), no la de Laravel.
  4. Despliegue: **parcial**. `desplegar.yml:42` y `:100` condicionan por `github.repository == 'Hefesto-spa/<repo>'` y `ref == main`, con `contents: read` (línea 36-37); success en main, pero solo verifica la imagen; el despliegue Coolify real está bloqueado (`catalogo.yaml`, `estado_coolify: sin_alta`) y `url: null`. No está verificado en vivo.
  5. Marca/WCAG: **parcial**. `tests/contraste.test.mjs` mide 1.4.3 y 1.4.11. Falta foco, teclado, área táctil y marca Hefesto (el paquete es el starter de terceros: `package.json` name `site-creator-vinext-starter`).
- **Recomendación: archivar la versión actual y regenerar desde el scaffold** (Laravel + Filament, paquetes hefesto/*), usando estos repos como especificación funcional (el dominio de arriendos y cotizaciones está en `app/page.tsx`, `db/`, `supabase/migrations`). El código propio es chico y se puede reescribir: no hay deuda que valga la pena arrastrar. Alternativa barata si César quiere conservarlos como kits Next: cerrar solo (4) y (5) y declarar que el criterio (1)-(2) no aplica; **no cumplirían "Hefesto de punta a punta"**. Estimación regenerar: **8-10 tareas por repo** (modelos/migraciones, panel Filament, flujos de dominio, privacidad, CI, despliegue, WCAG); como arriendos y cotizaciones comparten forma, una plantilla común baja el segundo a ~5. Los dos tienen sesión paralela con ramas `feature/odoo-migracion-*`: no se tocó.

## 4. hefesto-lead-finder-coolify (remoto: Hefesto-spa/hefesto-lead-finder)

- **Stack** (`pyproject.toml`, `frontend/package.json`): Python >=3.12; fastapi >=0.115,<1, sqlalchemy >=2.0,<3, alembic >=1.14,<2, celery[redis] >=5.4,<6, psycopg >=3.2,<4, argon2-cffi, pyotp, cryptography >=50,<51, uvicorn. Frontend: react 19.3.0, react-router 8.4.0, vite 8.3.5, tailwindcss 4.3.3, typescript 6.0.3, vitest 5.0.3. Redis, Postgres, Caddy (docker-compose.prod.yml, deploy/).
- **Arranca:** sí; app completa (backend, frontend, migraciones alembic, CLI `leadfinder`), con pruebas e2e, de rendimiento y de Caddy. La copia local está en una rama de ensayo atrasada 148 commits: hay que ponerla en `origin/main` antes de cualquier trabajo.
- **Tamaño propio:** el mayor y real. ~20.200 líneas backend Python, ~14.100 frontend TS/TSX, ~22.800 de tests, ~1.200 de migraciones (~58.000 en total).
- **Puntos:**
  1. Paquetes compartidos: **falta, no aplicable** (Python/FastAPI). Tiene su propio auth (argon2, MFA TOTP por `pyotp`).
  2. Privacidad: **parcial y fuerte**. Ley 21.719 ya modelada: enmascarado de emails/teléfonos personales (`backend/app/extractors/email_classification.py:5`, `models.py:125`), registro de exportaciones (`api/exports.py:205`), baja/oposición (`api/suppressions.py:133`), `AGENTS.md:36`, `README.md:393`. No existe BuscadorDePersonas/comoSeBusca (no es Laravel, no consta el contrato).
  3. CI: **hecho**. `.github/workflows/ci.yml`: todas las acciones fijadas a sha de 40 (comprobado: ninguna `uses:` sin sha), `permissions: contents: read` (línea 13-14), 4 jobs. CI success. Se usa ubuntu-latest, no la versión fija.
  4. Despliegue: **parcial/falta la condición**. `desplegar.yml` y `migrar.yml` corren en runner self-hosted `isla-leadfinder`, con `contents: read`, pero la guarda es solo `github.ref == 'refs/heads/main'` (línea 32): **no hay condición `github.repository == 'Hefesto-spa/…'`**. Clona con `${GITHUB_REPOSITORY}`. Los PR #20-#23 dicen que el estado es "no desplegado" (verificado), es decir, falta despliegue verificado.
  5. Marca/WCAG: **parcial**. Frontend React con `eslint-plugin-jsx-a11y` y componente StatusBlock con test; sin evidencia medida de WCAG ni marca Hefesto. Está en React puro (Vite SPA), no Inertia.
- **Recomendación: conservar y adaptar como servicio Python (no regenerar).** Es producto real y grande; reescribirlo en Laravel sería caro y no aporta. Pasar el criterio de cierre a "equivalente Python": (a) sincronizar la copia local con origin/main; (b) fijar la guarda de repo en Hefesto-spa y verificar el despliegue en la isla; (c) auditoría WCAG y marca; (d) contrato de privacidad equivalente a comoSeBusca como endpoint si el portal lo necesita; (e) decisión de César sobre si (1) se excusa para apps no Laravel. Estimación: **5-6 tareas**.

## 5. hefesto-pos-source (ARCHIVADO)

- **Stack** (`package.json`): mismo starter vinext: next 16.3.4, react 19.2.6, vinext 1.0.0-beta.5, vite 8.0.13, drizzle-orm 0.45.2, Cloudflare D1/Workers, tailwind 4.2.1. Es el código fuente de un POS demo (README: "Hefesto POS 2.1", "aplicación privada de demostración", `/api/pos` con token Bearer vía `middleware.js`).
- **Arranca:** sí como app Next; origin trae 5 archivos de `app/`, `lib/` (pos.ts, recovery.ts, advanced.ts), `db/schema.ts`, `drizzle/` y 9 tests. Depende del runtime de Sites de OpenAI (`.openai/hosting.json`) y del binding D1 `DB`.
- **Tamaño propio:** ~3.000 líneas de TS/JS/SQL (sin shadcn ni vendor), 50 archivos.
- **Puntos:**
  1. Paquetes: **falta, no aplicable**.
  2. Privacidad: **falta**. Sin 21.719 ni buscador; maneja clientes y fiados.
  3. CI: **parcial**. `.github/workflows/ci.yml` con acciones fijadas a sha de 40, pero **sin bloque `permissions`** (hereda los permisos por defecto), runner `ubuntu-latest`. Corre lint, typecheck, test, build y gitleaks. Success.
  4. Despliegue: **falta**. Sin workflow de despliegue; el repo está archivado (no admite pushes ni PR).
  5. Marca/WCAG: **falta**. Sin evidencia.
- **Recomendación: archivar (ya lo está) y regenerar el POS en el scaffold cuando toque.** Es un demo del starter, con dependencia del runtime de OpenAI Sites. Sirve de especificación funcional (ventas, caja, stock, fiados, compras, devoluciones en `lib/pos.ts`). Mantener archivado; si se quiere conservar algo, regenerar en Laravel/Filament: **~10-12 tareas** (módulo grande). La copia local tiene cambios sin seguir que ya están en origin: descartarlos tras comprobar, no mezclar.

## Prioridad sugerida

1. lead-finder (más valor, menos trabajo: 5-6 tareas) y veterinaria (única Laravel: 9-11).
2. Arriendos/cotizaciones: decidir una vez para los dos (archivar + regenerar con plantilla común).
3. POS: dejar archivado.

## Pendiente de aclarar (decisión de César)

- Si el criterio (1) se debe exigir a apps que no son Laravel (lead-finder y los tres Next). Si sí, solo veterinaria sobrevive sin regeneración completa.
- Los 10 fallos "conocidos" de veterinaria (G2-G7) no se reprodujeron aquí: se citan de `docs/ESTADO-REAL.md`.
