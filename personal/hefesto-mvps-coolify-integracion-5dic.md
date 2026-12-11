# hefesto-mvps-coolify — Integración (5-dic-2026)

Repo: `Hefesto-spa/hefesto-mvps-coolify`

**No es un kit de software de terceros**: es la herramienta de línea de comandos que da de alta los 54 kits en Coolify (`desplegar.sh`, `aplicar-sql.sh`, `instalar-supabase.sh`). No tiene servicio que desplegar, base que respaldar ni licencia de terceros que declarar, así que los puntos 1, 2 y 4 **no aplican** y no inventé una receta `deploy/` ni un `catalogo.yaml` para él. Lo que sí tenía era trabajo firme sin publicar.

Repo: hefesto-mvps-coolify
Estado inicial: en `Hefesto-spa` solo existía `main` (3f53c38). El checkout principal (rama `plan/hefesto-mvps-coolify-w2-2026-10-20`, remoto solo el fork personal) tenía **sin commitear desde el 20-oct**: 9 archivos modificados y `.github/`, `.gitleaks.toml`, `docs/` y tres suites nuevas sin seguimiento.
Qué hice: agregué el remoto `hefesto`; worktree `~/Dev/ai-worktrees/hefesto-mvps-coolify-integracion-5dic` desde `hefesto/main`, rama `feature/topologia-repos-y-stubs-fail-closed`; porté el trabajo pendiente (el checkout principal quedó intacto); creé `develop` desde `main` **por API**; PR #1 → CI (falló, corregido en la misma rama) → verde → merge → release #2 → verde → `AUTORIZAR_MAIN=1` merge. `2c9d2e3` verificado como ancestro de `main`. Sin tags.
PR: #1 https://github.com/Hefesto-spa/hefesto-mvps-coolify/pull/1   Merge develop: `72053b7eacb1fd3258645b07c336f2621132de4b`   Release main: #2 `51645c5d52eb37c313c23e949a084a36b820a8a8`
CI: «Suite, shellcheck y secretos» verde en #1 y #2 (bats 101, `shellcheck -S style`, `bash -n`, gitleaks 8.18.4).
Producción: no despliega desde GitHub; **no se ejecutó contra Coolify** (proyecto `hefesto`: 0 aplicaciones).
Qué quedó a medias: el test de regeneración byte a byte de plantillas se salta (aquí faltan `hefesto-studio-docker` y `ordenia-docker-coolify-supabase`; en la CI no hay repos).

## Cambios publicados

- `57fcd62` **fix**: `REPOS_DIR` tenía por defecto `~/Dev/<repo>`, que no existe, así que `rol_bd_kit` no leía el `sql/` de ningún kit. El cambio pendiente lo movía a `~/Dev/personal`, que **también quedó viejo** tras la mudanza de los kits a `~/Dev/personal/mvp` (`MOVIDOS.tsv`); quedó en `~/Dev/personal/mvp`, definido en un solo sitio. Stubs `curl`/`docker` que salen con 97 fuera de una suite (antes un test podía pegarle a la API real de Coolify).
- `ebd391f` **ci**: workflow (dispara también en `develop`), `.gitleaks.toml` solo con `[allowlist]`, `docs/API-COOLIFY.md` + `tests/api-contrato.bats`, `docs/ROLLBACK.md`, `tests/apps-tsv.bats`, `tests/plantillas-drift.bats`.
- `2c9d2e3` **test**: la primera CI falló con el error literal `eventos falló por algo que no es un pendiente: error: no encuentro la API key de Resend en /home/runner/.config/hefesto/resend.env`. El test leía la **clave real de Resend del operador** en `~/.config/hefesto/resend.env`: pasaba solo en la máquina que la tiene. Ahora usa un `RESEND_ENV_FILE` de prueba. Verificado con `HOME` vacío: 101/101.

## Evidencia

- `bats tests/`: 101/101 (1 *skip* declarado). En local hizo falta `htpasswd` (la CI instala `apache2-utils`).
- gitleaks 8.18.4 (historial y árbol) y 8.30.1: sin hallazgos.
