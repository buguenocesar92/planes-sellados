# hefesto-vigilancia-changedetection — Integración (5-dic-2026)

Repo: `Hefesto-spa/hefesto-vigilancia-changedetection` · Software: changedetection.io 0.60.9

Repo: hefesto-vigilancia-changedetection
Estado inicial: Contrato de respaldo ya en `main` (PR #6/#7). Cambios sin commitear del carril anterior en `/tmp/…` (mismos defectos); no se publicaron tal cual. La imagen nunca se había ejecutado.
Qué hice: worktree `~/Dev/ai-worktrees/hefesto-vigilancia-changedetection-integracion-5dic` desde `develop`, rama `feature/integracion-catalogo-5dic`, commit `10b43f6`; PR a `develop` → CI verde → merge `--merge` → release a `main` → CI verde → `AUTORIZAR_MAIN=1 gh pr merge --merge`. Verificado con `git merge-base --is-ancestor 10b43f6 hefesto/main`. El repo no usa tags.
PR: #8 https://github.com/Hefesto-spa/hefesto-vigilancia-changedetection/pull/8   Merge develop: `fcd949164a195d549aff5ae8af6140db57270e34`   Release main: #9 `30b1fe1a72fc9c32b37a76ab4041b1ee5f663550`
CI: PR y release en verde: «Compose, sintaxis, pruebas y secretos» (render del compose, py_compile, shellcheck, bats, gitleaks 8.18.4) y «Analisis de vulnerabilidades y secretos» (trivy).
Producción: **no desplegado**. API de Coolify `http://10.77.0.1:8000` (4.4.6), consultada el 6-dic: proyectos `My first project` y `hefesto`; **0 aplicaciones**; el único recurso es el servicio `supabase` (`running:healthy`). Ningún recurso de este kit.
Qué quedó a medias: Sin despliegue: alta manual con `deploy/README.md`. No se probó la detección real de cambios sobre una página.

## Los cinco puntos

| Punto | Estado | Evidencia |
|---|---|---|
| 1. Receta | hecho | `deploy/compose.yaml` = compose de la raíz con `, ./ops:` → `, ../ops:`; `deploy/.env.example` solo nombres; `deploy/README.md` con el orden (hash con `configure.py` → recurso → variables → dominio a `app:5000` → primera revisión → respaldo). `docker compose -f deploy/compose.yaml config` OK. |
| 2. Respaldo y restauración **probado** | hecho | Imagen fijada en proyecto efímero: el inicializador crea el store, la API exige key. Watch testigo creado por la API (`watches_antes=1`) → `backup.py` con receptor age → `check_backup.py` OK → watch borrado por la API (`watches_tras_borrado=0`) y volumen vaciado → `restore.py --confirmar` → **`restored_rows=1`** (watches), título intacto. Reproducible: `tests/ensayo-restauracion.sh` (no lo corre la CI: necesita Docker, age y openssl; destruye solo su proyecto efímero). |
| 3. Secrets | hecho | Variables por entorno; `deploy/.env.example` sin valores (lo comprueba `tests/receta.bats`). `.gitleaks.toml` solo con `[allowlist]`. gitleaks **8.18.4** (historial y árbol) y 8.30.1: sin hallazgos. |
| 4. Catálogo | hecho | `catalogo.yaml` en el kit: software, versión, imagen por digest, **licencia** (changedetection.io Apache-2.0 (texto en `LICENSE-changedetection.txt`); nota Ley 17.336), receta, variables, contrato de respaldo con el resultado del ensayo, estado y URL (`null`). El repo del portal no se tocó. |
| 5. Despliegue | **no desplegado** | API de Coolify `http://10.77.0.1:8000` (4.4.6), consultada el 6-dic: proyectos `My first project` y `hefesto`; **0 aplicaciones**; el único recurso es el servicio `supabase` (`running:healthy`). Ningún recurso de este kit. El alta es manual. |

Suite local: `bats tests/` 17/17.
