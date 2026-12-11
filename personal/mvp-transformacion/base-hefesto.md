# Base Hefesto para transformar apps (diagnóstico, solo lectura, 2026-12-06)

Fuente: `gh` (cuenta buguenocesar92, org Hefesto-spa) sobre las ramas remotas. El checkout local `~/Dev/personal/hefesto-scaffold`
está DESACTUALIZADO (rama `feature/headless-api-openapi-contract`, composer.json con URLs `buguenocesar92/…` y `^0.1`): no usarlo
como referencia, usar `origin/develop`.

## 1. Paquetes compartidos (todos en Hefesto-spa; el nombre del repo lleva prefijo `hefesto-`)

| Repo | Paquete | Rama por defecto | Último tag | PHP | Laravel |
|---|---|---|---|---|---|
| hefesto-laravel-acceso | hefesto/laravel-acceso | main | v0.4.0 | ^8.4 | ^13 (illuminate/*), Filament ^5.12.2, Livewire ^4.4.8 |
| hefesto-laravel-mfa | hefesto/laravel-mfa | main | v0.1.0 (+ `security-2026-10-29`) | ^8.4 | ^13, Filament ^5.12.2, Livewire ^4.4.8; exige hefesto/laravel-shared ^0.2 y laravel-ui ^0.2 |
| hefesto-laravel-shared | hefesto/laravel-shared | main | v0.2.0 | ^8.4 | ^11\|^12\|^13 |
| hefesto-laravel-panel-base | hefesto/laravel-panel-base | main | v0.1.3 | ^8.3 | ^12\|^13, Filament ^5.12.2, shield ~4.2.0 |
| hefesto-laravel-ui | hefesto/laravel-ui | main | v0.3.0 | ^8.4 | ^13; exige shared ^0.2 |
| hefesto-laravel-candados | hefesto/laravel-candados | main | v0.2.0 | ^8.4 | ^13, Pest ^4 (dev) |
| hefesto-laravel-onboarding / -centinela | hefesto/laravel-onboarding / -centinela | main | v0.2.0 / v0.2.1 | ^8.3 | ^11-13 / ^12-13 |

Archivados (no usar): `laravel-arcop-panel`, `laravel-anonimizacion` (existe además `hefesto-laravel-arcop-panel`).

**Instalación en una app: repositorios VCS (sin Satis ni Packagist privado), `no-api: true`, con token de solo lectura**
(`COMPOSER_GH_TOKEN`; en CI se pasa como `COMPOSER_AUTH` solo durante `composer install --no-scripts --no-plugins`).
Ejemplo exacto, `composer.json` de `Hefesto-spa/hefesto-scaffold` en `develop`:

```json
"require": { "hefesto/laravel-shared": "^0.1", "hefesto/laravel-ui": "^0.1" },
"require-dev": { "hefesto/laravel-candados": "^0.1" },
"repositories": {
  "hefesto-shared":   {"type": "vcs", "url": "https://github.com/Hefesto-spa/hefesto-laravel-shared.git"},
  "hefesto-ui":       {"type": "vcs", "url": "https://github.com/Hefesto-spa/hefesto-laravel-ui.git"},
  "hefesto-candados": {"type": "vcs", "url": "https://github.com/Hefesto-spa/hefesto-laravel-candados.git"}
}
```
Un paquete que depende de otro declara también su repo (p. ej. laravel-acceso declara ui, shared y candados con
`"no-api": true, "canonical": false`). Composer no resuelve repos VCS de dependencias transitivas: la app debe declararlos todos.

Hallazgos que importan:
- **El scaffold (develop) solo trae shared ^0.1, ui ^0.1 y candados ^0.1.** NO incluye acceso, mfa ni panel-base. Los tags actuales
  de shared/ui son 0.2.x/0.3.0, así que una app generada hoy queda una menor atrás y mfa 0.1.0 (que pide shared/ui ^0.2) no
  resuelve contra ellos sin subir esos rangos.
- Ninguna app consultada (portal, calify-fit, apps `hefesto-app-*`) usa laravel-acceso; `hefesto-portal` (develop) no declara
  ningún `hefesto/*` ni repositorios (su composer.json solo trae Inertia, Data y typescript-transformer).
- PR abiertos que cambian API (solo informativo, los lleva dev-dd):
  - laravel-shared #7 «Reescritura limpia 1.0.0» (mayor, rompe API) y #21 «Cifrado 0.4.0: EncryptedSeguro y CifradoCast fallan cerrado» (borrador; no fusionar antes de cortar 0.3.0).
  - laravel-mfa #14 «MFA 0.3.0: todos los canales, recuperación de 80 bits» (en construcción).
  - laravel-acceso #10 «Adoptar hefesto/laravel-ui 1.0 y CI en el Xeon».
  - laravel-ui #26 (densidad acotada de tokens) y #19 (docs del kit).
  - panel-base, candados, onboarding, centinela: sin PR abiertos.

## 2. Plantilla del scaffold

- Canónico: **Hefesto-spa/hefesto-scaffold** (rama por defecto `main`, trabajo en `develop`). El `origin` local ya apunta ahí
  (`git@github.com:Hefesto-spa/hefesto-scaffold.git`); lo que quedó con `buguenocesar92/…` es el composer.json local viejo.
  PR #245 (fusionado) corrigió que los paquetes bajen de la org; #244 corrigió las URLs del lock.
- `./scaffold new` (shim de `php bin/scaffold new`) **copia el árbol del propio scaffold** (`generador/Operaciones/CopiarArbol.php`
  con `Exclusiones::delArbolBase()`: excluye `/vendor`, `node_modules`, `public/build|hot|storage`, `.env*`, etc.). El scaffold
  tiene `artisan` y `public/` en la raíz de `develop`, y no están en la lista de exclusión, así que **sí produce `artisan` y
  `public/index.php`** (afirmación por lectura de código y árbol; no ejecuté `new`, ni siquiera `--dry-run`).
- El «esqueleto incompleto» (sin `artisan` ni `public/index.php`, `laravel/tinker ^2.10` en conflicto con `laravel/framework ^13`)
  NO es un defecto del scaffold sino de las apps `hefesto-app-*` (api/ escrita a mano). Se arregló app por app con PR
  «API y web construibles, con CI»: colegio #1/#2, control-obras #1/#2, clinica-dental #1, inmobiliaria #3, imprenta #3,
  almacen #2, agencia-viajes #2, portal-autoservicio #2. Receta del PR colegio #1: `artisan`, `public/index.php`, `storage/`,
  `bootstrap/cache/`, `bootstrap/providers.php`, `laravel/tinker ^3.2`, PHP ^8.4, `composer.lock` nuevo (Composer 2.11.3).
  No encontré PR del scaffold que trate eso. Abiertos del scaffold relevantes: #247 (release de diciembre), #219 (a11y), #218
  (quita identidad municipal del árbol común), #189 (seguridad del núcleo), #192 (perfil de institución), #203 (catálogo de servicios).
- Generar una app con los 5 paquetes: **no existe hoy**. Presets disponibles: `aegis-control-plane, astro-react, completo,
  go-gateway, inertia-react, modulos, mvp-supabase, paquete-compartido, polars, python-fastapi, rescate, rust-wasm, terreno`.
  `paquete-compartido` solo instala shared+ui (+candados dev; `tools/usar-paquete-compartido.php`). Para tener acceso/mfa/panel-base
  hay que añadir los repos VCS y requires a ese preset (o un preset nuevo) y subir los rangos a shared/ui ^0.2/^0.3.
  Comando base: `php bin/scaffold new --desde=/ruta/scaffold.json --dry-run` (manifiesto: `nombre`, `entidad: hefesto`, `db`, `frontend`;
  esquema en `presets/esquema.json`; `./scaffold catalogo --json` lista lo elegible). Para probar sin token: `--repos-locales`
  (nunca para desplegar).

## 3. CI de la organización

- No existe `Hefesto-spa/.github` ni repo de CI aparte. **El workflow reutilizable vive en el scaffold:**
  `Hefesto-spa/hefesto-scaffold/.github/workflows/ci.yml` (`on: workflow_call`, PR #231; job `ci-listo` agregador #236 para el ruleset de la org).
  Jobs: `estatico` (Pint+PHPStan+audit), `tests`, `seguridad`, `secretos`, `ci-listo`.
- Uso desde una app (según comentario del archivo y `tests/Generador/CiReutilizableTest.php`):
  `uses: Hefesto-spa/hefesto-scaffold/.github/workflows/ci.yml@<sha>` con `secrets: COMPOSER_GH_TOKEN: ${{ secrets.COMPOSER_GH_TOKEN }}`
  (por nombre, nunca `inherit`). No pude abrir un llamador real de ejemplo; el formato exacto sale del test.
- Acciones fijadas por SHA con comentario de versión (checkout v7.0.1, setup-php 2.40.0, cache v6.1.0, setup-node v7.1.0, setup-uv v10.4.0,
  upload-artifact v7.0.2). `permissions: contents: read` a nivel de workflow (`ci-listo` con `permissions: {}`).
  Token solo en la instalación (`--no-scripts --no-plugins`), vacío en PR desde forks, sin `pull_request_target`.
- Contraste: el CI propio de `hefesto-portal` (develop) y de `hefesto-registro` usa `actions/checkout@v7` por tag (no SHA) y NO llama al reutilizable.

## 4. Módulo de privacidad

- Contrato público: `hefesto/laravel-shared` `src/Privacidad/Contratos/BuscaTitulares.php`, interfaz en l.30, **`comoSeBusca(): string` en l.65**
  (paquete público para quien lo instala; el repo es privado).
- Implementación: `Hefesto-spa/hefesto-scaffold` (develop) **`app/Privacidad/BuscadorDePersonas.php`**, clase l.25, `buscar` l.39,
  `encontrar` l.65, **`comoSeBusca` l.88**. Es código de la app generada (no es paquete). Lo cambió PR #238 (fusionado).
- Consumo en UI: `hefesto-laravel-ui` `src/Filament/Privacidad/AyudaDeBusqueda.php`. También mencionado en arcop-panel.
- Resto del módulo en shared: `src/Privacidad/**` (Bitacora, Solicitudes, Supresiones, Retención, Consentimientos, Brechas…), config `config/privacidad.php`.

## 5. App de referencia «de punta a punta»

No hay una que use los 5 paquetes. La más completa y reciente es **hefesto-app-colegio** (PR #1/#2): API Laravel 13 en `api/` + web Nuxt,
CI propio (`.github/workflows/ci.yml`: install-ci.sh, migraciones y PHPUnit contra PostgreSQL 18, typecheck, build, Gitleaks, agregador «CI listo»),
imágenes `deploy/api/Dockerfile` y `deploy/web/Dockerfile` (construyen). No usa paquetes hefesto/* (composer.json de raíz inexistente; vive en `api/`)
ni llama al CI reutilizable. Sin evidencia de despliegue a producción (README advierte que no está lista para datos de menores).
- `hefesto-portal` (develop): Laravel 13, Filament 5.12.2, Inertia 3, Data + typescript-transformer; workflows `ci.yml` (Pint+Pest, ubuntu-24.04,
  `contents: read`), `consola.yml`, `desplegar.yml`, `migrar.yml`. Sin paquetes `hefesto/*`.
- `hefesto-registro`: no es Laravel (bats + Postgres 17); `ci.yml` y `desplegar.yml`. `calify-fit`: `ci.yml` y `pages.yml`; no pude leer su composer.json (no existe en la raíz).

## No verificado
- No ejecuté `new` (ni dry-run) ni leí el ci.yml completo de ningún llamador real; los `uses:` del reutilizable salen del comentario del archivo.
- Tampoco revisé si hay PR abiertos del scaffold sobre los 5 paquetes (solo busqué títulos).
