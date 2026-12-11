# hefesto-app-estudio-abogados — cierre (6-dic-2026)

Repo: Hefesto-spa/hefesto-app-estudio-abogados
Estado inicial: PR #1 (feature/cierre-ci → develop) en rojo: `API PHPUnit` (composer install en la raíz: "Composer
could not find a composer.json file") y `Nuxt typecheck` (`~/tipos/api` no encontrado, `definePageMeta`/`useSesion`
sin auto-import: Nuxt no usaba `app/` como srcDir). El esqueleto del carril anterior estaba **sin commitear**, junto con
una lista de 13 «fallos conocidos» que daba la CI por verde con tests reales fallando: **descartada**.

Qué hice:
- 80addd7 esqueleto: artisan, public/index.php, bootstrap/, config, composer.lock PHP 8.4 (`php: ^8.4`), HasFactory,
  SQL de migraciones, `srcDir: app/` en Nuxt, @types/node, package-lock.json, scripts/install-ci.sh.
- e12e20b fallos reales:
  - `Usuario` sin `Authorizable`: `$usuario->can()` no existía; los Form Requests de recibir documento y abrir causa reventaban.
  - Cartera: un rol sin cartera completa y sin ficha de abogado filtraba por `abogado_responsable_id IS NULL` y veía las
    causas sin responsable; ahora no ve ninguna (scope `Expediente::visiblesPara`, usado por el controlador).
  - Recepción de documentos: la copia descartada de una colisión chocaba con el índice único `(documento_id, version)`;
    migración nueva 2026_10_17_000022 lo vuelve parcial (fuera las copias de colisión). El duplicado exacto ya no guarda
    copia. El aviso de «contenido ya archivado en otra causa» ahora se busca también para documentos nuevos.
  - Tests: `$this->user` sin fijar, conteos que olvidaban el cliente de `crearEstudio()`, partes duplicadas, UPDATE sobre
    fila oculta por RLS (0 filas, no excepción) y prueba de contexto movida a una clase con transacciones reales.
- aef8130 CI: scripts/install-ci.sh, PHP 8.4, suite con rol `hefesto_app` sin SUPERUSER/BYPASSRLS.

PR: #1 https://github.com/Hefesto-spa/hefesto-app-estudio-abogados/pull/1   Merge develop: edb66136
Release: #2 https://github.com/Hefesto-spa/hefesto-app-estudio-abogados/pull/2   Release main: 349dbe39b69d0e388ab795ac884220db0dc7d751
CI: PR #1 y PR #2: API PHPUnit pass, Nuxt typecheck pass, Gitleaks pass (+ CodeQL en la release).
Local: Laravel Framework 13.45.0; phpunit 44/44 OK (PostgreSQL 18.6, rol sin privilegios); npm run typecheck exit 0.
Producción: no despliega desde GitHub (solo ci.yml).
Qué quedó a medias: nada del alcance de CI. Nota: la migración nueva cambia un índice; si existiera alguna base ya
creada, se aplica con `php artisan migrate` (no hay despliegue desde GitHub que la haya creado).
