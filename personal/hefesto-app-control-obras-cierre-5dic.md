# hefesto-app-control-obras — cierre (6-dic-2026)

Repo: hefesto-app-control-obras
Estado inicial: `develop` = `main` = `c398a2d` (esqueleto sin `artisan` ni `public/`, `laravel/tinker` ^2.10 incompatible con `laravel/framework` ^13.37, comentario sin cerrar en el proxy de la web y sin CI). En el worktree `/home/cesar/Dev/ai-worktrees/construible-control-obras` ya estaba la rama `feature/api-y-web-construibles` (5 commits) publicada, con el PR #1 abierto y la CI en verde.
Qué hice: revisé el PR #1 (esqueleto Laravel 13, tinker ^3.2, PHP ^8.4, composer.lock con Composer 2.11.3, correcciones de arranque y de las pruebas, `scripts/install-ci.sh`, `scripts/probar-api.sh` y `ci.yml` siguiendo el patrón de veterinaria), lo mergeé a `develop` con `--merge`, abrí la release a `main` y la mergeé con `AUTORIZAR_MAIN=1 gh pr merge --merge` cuando la CI quedó en verde.
PR: #1 https://github.com/Hefesto-spa/hefesto-app-control-obras/pull/1 (develop) · #2 https://github.com/Hefesto-spa/hefesto-app-control-obras/pull/2 (Release)
Merge develop: a2c5c195fdb98a3558e19c9c88be09a31c046d0b   Release main: 891b2294479b5d70dd6817ae507535bbb8d66151
CI: verde en el PR #1 (run 47663476574) y en la release #2 (runs 47663763752 y 47663768891): «API (migraciones + PHPUnit)» con 40 pruebas y 106 aserciones contra PostgreSQL 18, «Web (build)», «Gitleaks», «CI listo» y CodeQL.
Web: la app no declara un script `typecheck`, así que la CI no lo llama; corre `pnpm run build`.
Producción: no despliega desde GitHub (el único workflow es `ci.yml`; no hay `imagen.yml` ni `RUTA_DESPLIEGUE`). La imagen `deploy/api/Dockerfile` se construyó en local y `php artisan --version` responde Laravel Framework 13.45.0. Para desplegar hay que construir y publicar las imágenes a mano o agregar un flujo de imagen.
Qué quedó a medias: nada del alcance «construible». Falta un flujo de imagen y despliegue, que este carril no cubre.
