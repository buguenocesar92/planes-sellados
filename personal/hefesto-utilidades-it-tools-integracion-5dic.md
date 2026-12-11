# hefesto-utilidades-it-tools — Integración (5-dic-2026)

Repo: `Hefesto-spa/hefesto-utilidades-it-tools` · Software: IT Tools 2026.9.27 (fork sharevb) + Caddy 2

Repo: hefesto-utilidades-it-tools
Estado inicial: Contrato de respaldo ya en `main` (PR #6/#7). Cambios sin commitear del carril anterior en `/tmp/…` (mismos defectos); no se publicaron tal cual. El compose nunca se había levantado: el healthcheck estaba marcado «PENDIENTE de verificación en runtime».
Qué hice: worktree `~/Dev/ai-worktrees/hefesto-utilidades-it-tools-integracion-5dic` desde `develop`, rama `feature/integracion-catalogo-5dic`, commit `c604d72`; PR a `develop` → CI verde → merge `--merge` → release a `main` → CI verde → `AUTORIZAR_MAIN=1 gh pr merge --merge`. Verificado con `git merge-base --is-ancestor c604d72 hefesto/main`. El repo no usa tags.
PR: #8 https://github.com/Hefesto-spa/hefesto-utilidades-it-tools/pull/8   Merge develop: `8415c77c7b9b50202db2fad3c0500b174e37c926`   Release main: #9 `1e09e3a74bf64eaa235e68344233c9f7ebbd555a`
CI: PR y release en verde: «Compose, sintaxis, pruebas y secretos» (render del compose, py_compile, shellcheck, bats, gitleaks 8.18.4) y «Analisis de vulnerabilidades y secretos» (trivy).
Producción: **no desplegado**. API de Coolify `http://10.77.0.1:8000` (4.4.6), consultada el 6-dic: proyectos `My first project` y `hefesto`; **0 aplicaciones**; el único recurso es el servicio `supabase` (`running:healthy`). Ningún recurso de este kit.
Qué quedó a medias: Sin despliegue: alta manual con `deploy/README.md`. No se recorrió la interfaz herramienta por herramienta (CSP).

## Los cinco puntos

| Punto | Estado | Evidencia |
|---|---|---|
| 1. Receta | hecho | `deploy/compose.yaml` = compose de la raíz con `[./ops:` → `[../ops:`; `deploy/.env.example` solo nombres (`BASIC_AUTH_HASH` marcado como literal en Coolify por los `$`); `deploy/README.md` con el orden. El comentario del healthcheck pasa a «verificado en runtime». `docker compose -f deploy/compose.yaml config` OK. |
| 2. Respaldo y restauración **probado** | hecho | El kit es **sin estado** (sin base ni volúmenes): no hay filas que medir, y no lo maquillo como `restored_rows`. Origen levantado: anónimo **401**, con credencial **200** → `backup.py` con receptor age → `check_backup.py` OK → proyecto bajado e instalación borrada → `restore.py --confirmar` en un directorio vacío → `restored_files=6`, `.env` **idéntico** (sha256) → levantado desde lo restaurado: **401/200**. Reproducible: `tests/ensayo-restauracion.sh` (no lo corre la CI: necesita Docker, age y openssl; destruye solo su proyecto efímero). |
| 3. Secrets | hecho | Variables por entorno; `deploy/.env.example` sin valores (lo comprueba `tests/receta.bats`). `.gitleaks.toml` solo con `[allowlist]`. gitleaks **8.18.4** (historial y árbol) y 8.30.1: sin hallazgos. |
| 4. Catálogo | hecho | `catalogo.yaml` en el kit: software, versión, imagen por digest, **licencia** (IT Tools GPL-3.0 (texto en `LICENSE-IT-Tools.txt`), Caddy Apache-2.0; nota Ley 17.336), receta, variables, contrato de respaldo con el resultado del ensayo, estado y URL (`null`). El repo del portal no se tocó. |
| 5. Despliegue | **no desplegado** | API de Coolify `http://10.77.0.1:8000` (4.4.6), consultada el 6-dic: proyectos `My first project` y `hefesto`; **0 aplicaciones**; el único recurso es el servicio `supabase` (`running:healthy`). Ningún recurso de este kit. El alta es manual. |

Suite local: `bats tests/` 20/20.
