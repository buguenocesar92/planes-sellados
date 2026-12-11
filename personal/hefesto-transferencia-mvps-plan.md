# Plan de transferencia de los MVP a Hefesto

**Autorizado por César (6-dic-2026):** «traspases todos los mvps a integrarlos con hefesto: los que son código
externo, integración; y los que son código custom, transformación total a Hefesto».

## El inventario real (medido en disco, `~/Dev/personal/mvp/`)

| Grupo | Cuántos | Qué son | Qué se les hace |
|---|---|---|---|
| **A. Código externo** | 58 | Kits que despliegan software de terceros (HedgeDoc, Snipe-IT, Nextcloud, Odoo, Discourse, Mailu, Kimai, Vikunja, Bookstack, LibreTranslate…) con el compose, el `.env.example`, el contrato de respaldo/restauración y el README | **Integración**: receta de despliegue única, contrato de respaldo probado, Secrets gestionados, entrada en el catálogo del portal, despliegue verificado en Coolify |
| **B. Código propio** | 10 | Código de Hefesto que todavía no es 100 % Hefesto | **Transformación total**: adoptar los paquetes compartidos (`hefesto/laravel-acceso`, `mfa`, `shared`, `panel-base`, `ui`), el módulo de privacidad, la CI de la organización y el despliegue |
| **C. Sin código (documentación o extractos)** | 15 | Carpetas con material de trabajo, sin producto | Decidir: se archivan o se convierten en documentación |

## Grupo A — integración (código externo)

Cada kit externo tiene que quedar en un estado verificable y comparable:

1. **Una receta de despliegue única**: `deploy/` con el compose, el `.env.example` (nombres de variable, nunca
   valores) y el README con el orden de instalación.
2. **El contrato de respaldo y restauración**: los scripts `backup.py` / `restore.py` / `check_backup.py`,
   probados de verdad (restaurar sobre una base vacía), con el criterio de qué se respalda y cada cuánto.
3. **Secrets**: lo que el kit necesita llega por variable de entorno o por el gestor de secretos; nunca en el
   repositorio. Verificado con el escáner.
4. **Catálogo**: una entrada en el catálogo del portal de herramientas, con su estado, su URL y su recipe.
5. **Despliegue**: verificación real del estado del servicio en Coolify (o la razón por la que no está).

**Criterio de cierre por kit**: `docker compose config` limpio · escáner de secretos limpio · contrato de respaldo
probado · entrada en el catálogo · estado de despliegue verificado y reportado.

## Grupo B — transformación total (código propio)

Cada app propio tiene que dejar de ser un proyecto suelto y pasar a ser **Hefesto de punta a punta**:

1. **Paquetes compartidos**: `hefesto/laravel-acceso` (autenticación, SSO, auditoría), `hefesto/laravel-mfa`
   (doble factor), `hefesto/laravel-shared` (la base común), `hefesto/laravel-panel-base` (la batería de
   candados) y `hefesto/laravel-ui` (el kit de interfaz con la marca Hefesto).
2. **Módulo de privacidad**: el `BuscadorDePersonas` con `comoSeBusca()` **público y sin** la interfaz
   `DescribeComoSeBusca` (la municipal 1.24 no tiene esa clase), y la base legal de la Ley 21.719 por sistema.
3. **CI de la organización**: el patrón único (Node 22, PHP 8.3, bats/shellcheck/gitleaks con sha pinneado,
   `permissions: contents: read`, acciones fijadas por sha de 40 caracteres) **que corra la suite real**.
4. **Despliegue**: con la condición de repo corregida a `Hefesto-spa/*` (las que nacieron en la cuenta
   personal la tienen en `buguenocesar92/*` y por eso el job queda *skipped*), la isla y el runner correctos,
   y **verificado**: imagen construida y contenedor sano.
5. **Interfaz**: la marca Hefesto (la skill `blade-livewire-design` / `inertia-react-design` con el kit
   `hefesto-laravel-ui`), accesible WCAG 2.2 AA.

**Criterio de cierre por app**: los cinco puntos de arriba, con la suite del repo en verde y el despliegue
verificado o la razón documentada.

## Orden

1. Terminar la ola de cierre que ya está en marcha (todo verde y publicado).
2. **Grupo B** primero: son los que más se parecen a lo ya construido y los que hacen de referencia para el resto.
3. **Grupo A** por tandas, empezando por los que ya tienen el contrato de respaldo a medio hacer.
4. El **catálogo del portal** se arma al final, con el estado real de cada kit ya verificado.

## Repos del grupo B (transformación total)

- `hefesto-app-veterinaria` — dirs propias: api,web (77 archivos de código)
- `hefesto-arriendos-supabase-odoo` — dirs propias: app (82 archivos de código)
- `hefesto-cotizaciones-supabase-odoo` — dirs propias: app (82 archivos de código)
- `hefesto-lead-finder-coolify` — dirs propias: backend (345 archivos de código)
- `hefesto-pos-source` — dirs propias: app (80 archivos de código)
- `hefesto-probanza` — dirs propias: server (0 archivos de código)
- `hefesto-reservas-supabase-odoo` — dirs propias: app (82 archivos de código)
- `hefesto-soporte-supabase-odoo` — dirs propias: app (82 archivos de código)
- `hefesto-taller-v2.1-supabase-odoo` — dirs propias: app (91 archivos de código)
- `hefesto-vault-onedrive-api-2fa-v3` — dirs propias: api (8 archivos de código)

## Repos del grupo C (decisión pendiente)

- `hefesto-apps-internas-appsmith`
- `hefesto-arriendos-odoo`
- `hefesto-correo-mailu`
- `hefesto-cotizaciones-odoo`
- `hefesto-home-sentinel`
- `hefesto-ia-aplicada-dify`
- `hefesto-mvps-coolify`
- `hefesto-observabilidad-ia-langfuse`
- `hefesto-respaldo-kopia`
- `hefesto-secretos-infisical`
- `hefesto-soporte-odoo`
- `hefesto-soporte-odoo-docs`
- `hefesto-soporte-odoo-extract`
- `hefesto-verticales`
- `hefesto-vps-administrado-coolify`

## Corrección del plan tras el primer diagnóstico (6-dic, 09:00 UTC)

**Los 26 `hefesto-app-*` no son apps terminadas: son esqueletos.** Verificado contra GitHub: su `api/` tiene
`app/ bootstrap/ config/ database/ routes/ tests/ composer.json phpunit.xml` pero **no tiene `artisan` ni `public/`**,
así que no arrancan y no hay suite que correr. A eso se suman un **conflicto de resolución entre Laravel 13 y
`laravel/tinker`** en cinco de ellas, la extensión `ext-pdo_pgsql` ausente, el build web roto en `unctx` en algunas y
un **comentario multilínea sin cerrar** en `hefesto-app-control-obras` (`web/server/api/[...ruta].ts:58`).

**Esto cambia el alcance de dos formas:**

1. **El generador es la raíz**: `hefesto-scaffold` produce ese esqueleto incompleto. Arreglarlo **una vez** en la
   plantilla (con `artisan`, `public/index.php`, `bootstrap/app.php` y un `composer.json` que resuelva) deja
   construibles los 26 sistemas y todos los futuros, en vez de parchear 26 copias.
2. **Transformar una app que no existe es una tarea de producto, no de publicación**: no hay a qué aplicar los
   paquetes compartidos si no hay backend que arranque. Por eso el orden correcto es **primero volver construible**
   (esqueleto + CI que corra la suite real), y **después** la transformación.

**Lo que un carril hizo bien y hay que mantener**: se negó a crear un pipeline vacío o falso. Un workflow que pasa
sin correr nada es peor que no tener CI: es un verde falso.
