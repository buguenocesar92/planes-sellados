# hefesto-app-restaurante — cierre (6-dic-2026)

Repo: Hefesto-spa/hefesto-app-restaurante
Estado inicial: `develop` = `main` = 4243f4e («Aplicacion: hefesto-app-restaurante»). La API **sí** traía `artisan` y `public/index.php`, pero `artisan` moría con un error fatal (`withBindings(..., is_singleton: true)`). No había `composer.lock`, ni `.gitignore` en la API, ni CI. Declara `laravel/framework ^12` con `laravel/tinker ^2.9`, una combinación compatible: el choque tinker/Laravel 13 del diagnóstico no aplica a este repo. La suite nunca se había ejecutado.
Qué hice: rama `feature/esqueleto-construible` (worktree en /home/cesar/Dev/ai-worktrees/restaurante-construible) → PR #1 a `develop` → CI verde → merge `--merge` → PR #2 `develop`→`main` → CI verde → `AUTORIZAR_MAIN=1 gh pr merge --merge`.
PR: #1 https://github.com/Hefesto-spa/hefesto-app-restaurante/pull/1 · #2 https://github.com/Hefesto-spa/hefesto-app-restaurante/pull/2
Merge develop: 2fc5498f22475047149aadf87e5b6cd76f0fc6c3   Release main: ba89217a2e73cd761949621816ffd54c140fe09d
CI: PR #1, run 47666419734: api, web, secretos y «CI listo» en verde. El log del job api dice `Tests: 60, Errors: 5, Failures: 2` y `fallan: 7 (conocidas: 7)`. PR #2: todos los checks en verde (más CodeQL).
Producción: no despliega desde GitHub (solo hay ci.yml). **No está lista para producción** (ver abajo).

## Qué cambió
API:
- `withSingletons()` en lugar del parámetro inexistente; `artisan` ejecutable.
- `composer.lock` con Composer 2.11.3 sobre PHP 8.4: Laravel 12.75.0, tinker 2.11.1. `php: ^8.4`, porque el lock trae Symfony 8.
- Sintaxis PHP rota: SQL con `''` dentro de cadenas de comilla simple, en la migración de RLS y en `VerificarAislamientoCommand`. Las migraciones no aplicaban; ahora aplican las 14.
- Modelos y servicios: trait `UUID` inexistente → `HasUuids`; `Usuario` implementa `Authenticatable`; `HasFactory`; `tenant_id` se toma de `app.tenant_id` (el enlace `tenant.actual` no lo registraba nadie); `tenant_id` en la tabla intermedia de mesas; `abierta_at` en `fillable` de Comanda y Cuenta; `Date::use(CarbonImmutable)`; `RelojDeCocina::panel` recibe el restaurante como string (uuid) y no como int; `ComandaResource` expone `tenant_id`.
- Pruebas de precios: no elegían el término de la carne, que es obligatorio.
- `.gitignore` de la API y esqueleto de `storage/`.
Web:
- No instalaba: `nuxt 4.6.2` exacto con `vue-router ^4.5`. Pasa a `nuxt ^4.6.2` y `vue-router ^5.5.3`, más `@types/node` y el lock.
- Errores de tipo reales: `useApi.ts` empezaba con `<script setup>`, había un `v-for` con «en» en vez de «in», un import roto en el callback OIDC, un `id_token` con partes vacías y una sesión sin tipar. Sin `any`, `!` ni `@ts-ignore`.
CI: api (PHP 8.4 con ext-redis, PostgreSQL 17, Redis 7), web (Node 22, typecheck + build), gitleaks con sha256 y «CI listo». `scripts/probar-api.sh` compara la suite con `api/tests/fallos-conocidos.txt` (el mismo patrón que veterinaria) y falla si aparece un fallo nuevo **o** si uno de la lista empieza a pasar.

## Qué quedó a medias
- **7 pruebas en rojo**, listadas con su causa en `api/tests/fallos-conocidos.txt`. La CI da verde porque los compara con esa lista; no significa que pasen:
  - 4 en MesasCombinablesTest: `unique(mesa_id)` en `grupo_mesas_mesas` contradice las mesas combinables. Hace falta una **decisión de producto**: o la combinación saca la mesa de su grupo propio, o el único pasa a `(grupo_mesas_id, mesa_id)`.
  - 1 de aislamiento: el ayudante de la prueba crea la comanda sin ítems. La prueba está incompleta; no es una fuga de datos.
  - 2 del panel de cocina: el orden y la cantidad de pedidos no cuadran. Sin diagnosticar.
- **Defectos que la suite no ve** (anotados en docs/10). Sin esto, el ingreso real no funciona:
  - `ResolverRestaurante` (alias `restaurante`) no está en ninguna ruta.
  - No hay `config/auth.php`, así que el guard apunta a `App\Models\User`.
  - `usuarios` tiene RLS forzada antes de que se fije el restaurante.
  - `/api/salud-interno` está detrás de `auth`.
- La imagen de Docker no se construyó.
