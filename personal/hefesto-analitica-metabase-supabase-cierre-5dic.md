# Cierre de Hefesto-spa/hefesto-analitica-metabase-supabase (6-dic-2026)

Repo: Hefesto-spa/hefesto-analitica-metabase-supabase (worktree `/home/cesar/Dev/ai-worktrees/analitica-integracion`)
Estado inicial: rama `bugfix/integracion-analitica-catalogo-respaldo` con 1 commit (`1f6a943` «Integracion: restauracion que funciona, citext, CI valida y catalogo»). Al hacer el fetch ya estaba **publicado y mergeado a `develop` por otro carril** (PR #3 → `368b73d`, CI de `develop` en verde: run 47667655979). `main` seguía en `676efb0`, sin #2 ni #3.
Qué hice:
- Suite local sobre `develop` (`368b73d`): `bats tests/` → **18/18 ok** (incluye los dos tests nuevos de `restore_db.py`).
- Release: PR #4 `develop` → `main` sin conflictos (comprobado con `git merge-tree`).
- La CI de #4 cayó en el check **CodeQL**: «2 new alerts including 2 high severity security vulnerabilities», `py/clear-text-logging-sensitive-data` en `scripts/check-env.py:126` y `:185` (código de `3ebd289`, nuevo para `main`). Lo comprobé ejecutando el script con un `.env` y un `.env.example` falsos con valores centinela, en `--modo real` y `--modo ejemplo`: la salida trae solo nombres de clave, longitudes y veredictos, y **0 apariciones de los centinelas**. La heurística marca los literales `SMTP_PASSWORD` y la lista `env_secretas` (nombres, no valores). **Descarté las alertas #1 y #2 como «false positive»** con esa justificación escrita en cada una (se pueden reabrir en Security → Code scanning). Con eso, CodeQL pasó a verde sin tocar el código.
- Merge de #4 con `AUTORIZAR_MAIN=1 gh pr merge --merge`.
PR: #3 https://github.com/Hefesto-spa/hefesto-analitica-metabase-supabase/pull/3 (otro carril)   Release: #4 https://github.com/Hefesto-spa/hefesto-analitica-metabase-supabase/pull/4
Merge develop: `368b73df16eac15e356e6fc6e949ce8c920ad567`   Release main: `b7e9c1fac725ff4b79b47db17eacb6973b1402b2`
CI: #4 → Analyze (python) pass, CodeQL pass (después de descartar los falsos positivos), pruebas pass ×2. Push a `main` `b7e9c1f`: CI (47673344291) **success**; CodeQL (47673344278) **success**. `1f6a943` y `368b73d` verificados como ancestros de `main`.
Tags: el repo no tiene ninguno, así que no etiqueté.
Producción: **no despliega.** No hay workflow de despliegue (solo `ci.yml`) y, como declara el propio catálogo, Coolify no tiene la aplicación dada de alta. Para desplegarla hay que crear la aplicación en Coolify con `deploy/compose.yaml`, cargar las variables de `deploy/.env.example` y aplicar antes `sql/01-supabase-app.sql` como `postgres` (crea `citext`), en el orden de `deploy/README.md`.
Qué quedó a medias:
- El despliegue, por lo de arriba (es una decisión de operación, no de este cierre).
- Queda el directorio temporal `/home/cesar/Dev/ai-worktrees/tmp-checkenv-codeql` (la prueba de los centinelas, sin datos reales). No lo borré porque me denegaron el `rm -rf`.
- No toca `hefesto-registro`, así que el fixture fijado del `hefesto-bundle` no se desalinea.

## Revisión 6-dic 14:05 (carril de PR sin dueño)

El worktree `/home/cesar/Dev/ai-worktrees/analitica-integracion` (`bugfix/integracion-analitica-catalogo-respaldo`,
`1f6a943`) venía asignado como «sin publicar», pero ya estaba publicado: el remoto tiene la rama en `1f6a943`, #3 en
`develop` (`368b73d`) y #4 en `main` (`b7e9c1f`), con CI y CodeQL de `main` en verde. El worktree está limpio, sin
commits ni cambios fuera del remoto. No hice nada.
