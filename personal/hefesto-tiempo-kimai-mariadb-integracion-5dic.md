# hefesto-tiempo-kimai-mariadb — Integración (5-dic-2026)

Repo: `Hefesto-spa/hefesto-tiempo-kimai-mariadb` · Software: Kimai 2.69.0 + MariaDB 11.4

Repo: hefesto-tiempo-kimai-mariadb
Estado inicial: Contrato de respaldo ya en `main` (PR #7/#8). El carril anterior dejó cambios sin commitear en `/tmp/hefesto-integracion-worktrees/hefesto-tiempo-kimai-mariadb` (rama `feature/integracion-5dic-2026`, base `coolify` y no `develop`). **No los publiqué tal cual**: quitaban las guardas `:?` del compose, vaciaban la documentación del `.env.example`, dejaban `deploy/compose.yaml` como un `include` (que Coolify no garantiza) y en el `.gitleaks.toml` conservaban `[[allowlists]]` y borraban `[allowlist]`, justo al revés de lo que lee la CI (8.18.4).
Qué hice: worktree `~/Dev/ai-worktrees/hefesto-tiempo-kimai-mariadb-integracion-5dic` desde `develop`, rama `feature/integracion-catalogo-5dic`, commit `bcfccab`; PR a `develop` → CI verde → merge `--merge` → release a `main` → CI verde → `AUTORIZAR_MAIN=1 gh pr merge --merge`. Verificado con `git merge-base --is-ancestor bcfccab hefesto/main`. El repo no usa tags.
PR: #9 https://github.com/Hefesto-spa/hefesto-tiempo-kimai-mariadb/pull/9   Merge develop: `a5dcf3e920585d4dcb021e0ece4fdfb3d6a68c0a`   Release main: #10 `16ef048fd4ae9fddf0fbaed0a6e7a81b7f74840c`
CI: PR y release en verde: «Compose, sintaxis, pruebas y secretos» (render del compose, py_compile, shellcheck, bats, gitleaks 8.18.4) y «Analisis de vulnerabilidades y secretos» (trivy).
Producción: **no desplegado**. API de Coolify `http://10.77.0.1:8000` (4.4.6), consultada el 6-dic: proyectos `My first project` y `hefesto`; **0 aplicaciones**; el único recurso es el servicio `supabase` (`running:healthy`). Ningún recurso de este kit.
Qué quedó a medias: Sin despliegue: alta manual en Coolify con `deploy/README.md`. `kimai2_users` estaba en 0 en el ensayo (no se corrió el bootstrap del admin); la fila que se mide es la tabla testigo.

## Los cinco puntos

| Punto | Estado | Evidencia |
|---|---|---|
| 1. Receta | hecho | `deploy/compose.yaml` copia exacta del compose de la raíz (lo comprueba `tests/receta.bats`), `deploy/.env.example` solo nombres, `deploy/README.md` con el orden (recurso → variables → dominio a `app:8001` → bootstrap del admin y borrar `ADMINPASS` → aceptación → respaldo). `docker compose -f deploy/compose.yaml config` OK. |
| 2. Respaldo y restauración **probado** | hecho | MariaDB 11.4 + Kimai 2.69.0 en proyecto Docker efímero (subred explícita: el pool de Docker del host está agotado). Tabla testigo con 1 fila + archivo testigo en `data` → `backup.py` con receptor age → `check_backup.py` OK → `DROP TABLE`, base recreada vacía (`tablas_tras_destruccion=0`), `data` y `plugins` vaciados → `restore.py --confirmar CONFIRMAR_RESTAURACION` → **`restored_rows=1`**, `archivo_testigo=testigo`, `kimai2_users antes=0 despues=0`, `app` vuelve a quedar *healthy*. Reproducible: `tests/ensayo-restauracion.sh` (no lo corre la CI: necesita Docker, age y openssl; destruye solo su proyecto efímero). |
| 3. Secrets | hecho | Variables por entorno; `deploy/.env.example` sin valores (lo comprueba `tests/receta.bats`). `.gitleaks.toml` solo con `[allowlist]`. gitleaks **8.18.4** (historial y árbol) y 8.30.1: sin hallazgos. |
| 4. Catálogo | hecho | `catalogo.yaml` en el kit: software, versión, imagen por digest, **licencia** (Kimai AGPL-3.0, MariaDB GPL-2.0; nota Ley 17.336), receta, variables, contrato de respaldo con el resultado del ensayo, estado y URL (`null`). El repo del portal no se tocó. |
| 5. Despliegue | **no desplegado** | API de Coolify `http://10.77.0.1:8000` (4.4.6), consultada el 6-dic: proyectos `My first project` y `hefesto`; **0 aplicaciones**; el único recurso es el servicio `supabase` (`running:healthy`). Ningún recurso de este kit. El alta es manual. |

Suite local: `bats tests/` 17/17.
