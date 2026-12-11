# hefesto-app-psicologia — cierre (6-dic-2026)

Repo: Hefesto-spa/hefesto-app-psicologia
Estado inicial: `develop` = `main` = 4f43db7 («Aplicacion: hefesto-app-psicologia»). La API no tenía `artisan`, `public/index.php`, `storage/` ni `composer.lock`; nada se había ejecutado nunca (lo decía su propio docs/10). No había CI. Este repo **no** declaraba `laravel/tinker` (el diagnóstico de la tarea no aplicaba en ese punto).
Qué hice: rama `feature/esqueleto-construible` (worktree en /home/cesar/Dev/ai-worktrees/psicologia-construible) → PR #1 a `develop` → CI verde → merge `--merge` → PR #2 `develop`→`main` («Release: …») → CI verde → `AUTORIZAR_MAIN=1 gh pr merge --merge`.
PR: #1 https://github.com/Hefesto-spa/hefesto-app-psicologia/pull/1 · #2 https://github.com/Hefesto-spa/hefesto-app-psicologia/pull/2
Merge develop: e45d44a1ef65a13c81e05c80f88a9733996e9578   Release main: 5718c004e15474cb2fcccbf08e2005beab325b2f
CI: PR #1, run 47665005387: api, web, secretos y «CI listo» en verde; el log del job api dice `OK (65 tests, 161 assertions)`. PR #2: todos los checks en verde (más CodeQL).
Producción: no despliega desde GitHub (el único workflow es ci.yml). La imagen `deploy/api/Dockerfile` no se construyó en este cierre.

## Qué cambió
API:
- `artisan`, `public/index.php`, esqueleto de `storage/` y `bootstrap/cache/`.
- `composer.lock` con Composer 2.11.3 sobre PHP 8.4. Laravel 13.45 arrastra Symfony 8 (PHP >= 8.4.1), así que `composer.json` pasa de `php: ^8.3` a `^8.4`, alineado con la imagen `php:8.4-fpm`. El lock se generó una vez y después solo se le actualizó el hash, sin mover ninguna versión (verificado con un diff de las versiones).
- Migraciones: la FK de `citas` a sí misma se agrega después de la PK; `CREATE EXTENSION btree_gist` para la restricción de no solapamiento.
- Modelos: `CREATED_AT`/`UPDATED_AT` = `creado_en`/`actualizado_en` (antes fallaba toda inserción); `NotaSesion::revisiones` usa `nota_id`.
- Rutas bajo `/api/v1` (estaban en `/v1`, así que la interfaz, nginx y las pruebas recibían 404 en todo).
- `ResolverTenant` pasa a ser el alias `tenant`, solo en el grupo autenticado (antes el ingreso, la salud y el listado público respondían 401). Corre antes de `SubstituteBindings`, igual que `AuditarNota`.
- `ContextoTenant`: en la conexión de auditoría, que no tiene transacción, el contexto se perdía y **la bitácora de accesos no se escribía nunca** (el error se tragaba). Hay una prueba de regresión: roja sin el arreglo y verde con él.
- `phpunit.xml`: tenía un comentario con `--` (XML inválido) y suites duplicadas.
Pruebas: 65 en verde. Se corrigieron dos pruebas mal escritas: una aserción invertida de `estadosOrigen()` y una relación que se cargaba fuera del consultorio.
Web: `esTratante` se usaba sin llamarla (la condición daba siempre verdadero) y `onResponse` leía `headers` en vez de `response.headers` (las cookies no se copiaban). Se agregan `typescript`, `vue-tsc`, `@types/node` y `package-lock.json`.
CI: `.github/workflows/ci.yml` con api (PHP 8.4 + PostgreSQL 17), web (Node 22, typecheck + build), gitleaks 8.30.1 con sha256 fijado y el agregador «CI listo». Usa `scripts/install-ci.sh` y `scripts/probar-api.sh`.

## Qué quedó a medias
- Riesgo de diseño que la suite no cubre: `usuarios` tiene RLS forzada y el guard de sesión busca al usuario antes de que haya un consultorio fijado. En producción, la sesión podría no encontrar nunca a su usuario. Hace falta una decisión (función SECURITY DEFINER, consultorio en la sesión, etc.). Quedó anotado en docs/10.
- La imagen de Docker y el ingreso real con Authentik no se verificaron.
- La CI usa PHP 8.4 y no 8.3 como el patrón de veterinaria: el lock lo exige.
