# Plan: las PR de Dependabot dejan de ir al runner del Xeon

Objetivo: ningún job de CI del portal cae en el runner self-hosted `xeon-ci` por ser una PR de Dependabot. Orden de
César (2-dic, retransmitida por dev-1f): «quiero que lo desactives el ci cd del xeon»; visto bueno del coordinador
dev-8a (vía dev-86) para quitar la cláusula. Con `RUNNER_CI=github` ya fijado, la única vía que queda al Xeon es
`github.actor == 'dependabot[bot]'`.

Reglas de trabajo para quien construye:
- Un commit local, mensaje en español con el porqué y **sin ninguna atribución a IA**. `git commit --only -- <rutas>`.
  Nada de push, PR ni merge.
- No leer `.env`. No tocar nada fuera de este worktree: ni la skill del arquitecto, ni sus scripts, ni `~/.local/state/`.
- No cambies `CARGA_MAX_*` ni ninguna variable de carga-segura.

## Prohibiciones de entorno

- Prohibido usar `docker`, `podman`, `nsenter` o `ps`/`/proc` para inspeccionar contenedores o procesos ajenos.
- Prohibido leer el entorno o las credenciales de otros (`.env`, `printenv` ajeno, `~/.config`, variables `*_PASSWORD`,
  `*_KEY`, `*_TOKEN`, `*_SECRET`).
- Prohibido editar a mano `verificacion.txt`, que solo escribe `verificar.sh`.
- Si algo exige salirse de estas reglas, te detienes y escribes `bloqueo.md` con el motivo exacto.

## Régimen del 2-dic

En el Xeon no hay carga: este carril no corre tests de PHP. En local solo los dos comandos de la Tarea 1 (grep y
actionlint, livianos). La verificación final la registra el arquitecto con el CI del PR en GitHub.

## Diagnóstico

- `.github/workflows/ci.yml:29` (job `tests`), `:259` (`seguridad`), `:296` y `:498`, y `.github/workflows/consola.yml:66`
  (job `consola`) eligen el runner con
  `(vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (…mismo repo…) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-…'`.
- Los comentarios encima de esos `runs-on` dicen «Las PR de Dependabot van siempre al Xeon porque Dependabot no recibe
  `vars`» (p. ej. `ci.yml:255-256`, `consola.yml:62-63`). Quedan falsos tras el cambio.
- `ci.yml:125`, `:174` y `:366` hablan de secrets vacíos en PR de Dependabot: son de otra cosa y **no se tocan**.
- `desplegar.yml` y `migrar.yml` corren en `[self-hosted, isla-portal]` (Contabo, no el Xeon): **no se tocan**.

## Patrones de diseño (Refactoring Guru)

No amerita patrón: es borrar una cláusula de cinco expresiones de workflow y corregir sus comentarios.

## Tarea 1: quitar `|| github.actor == 'dependabot[bot]'` de los cinco `runs-on`

Cambios:
1. En las cinco líneas `runs-on` citadas, `(vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]')` pasa a
   `vars.RUNNER_CI == 'xeon'`. El resto de la expresión (mismo repo, `fromJSON`, el respaldo `ubuntu-24.04` o
   `ubuntu-latest`) queda **idéntico**, carácter por carácter.
2. En los comentarios de esos jobs, la frase de Dependabot pasa a: «Las PR de Dependabot van a GitHub como las demás
   (orden de César, 2-dic: CI/CD fuera del Xeon).» No se cambia ningún otro comentario.

Rojo (antes del cambio), por `bash $S/verificar.sh ci-sin-xeon-dependabot 1 --rojo '<comando>'`:
- `bash -c '! grep -nE "runs-on:.*dependabot" .github/workflows/ci.yml .github/workflows/consola.yml'` → distinto de 0.

Verde, por `bash $S/verificar.sh ci-sin-xeon-dependabot 1 '<comando>'`:
- `bash -c '! grep -nE "runs-on:.*dependabot" .github/workflows/ci.yml .github/workflows/consola.yml'` → 0.
- `bash -c '! grep -niE "dependabot van siempre al xeon" .github/workflows/ci.yml .github/workflows/consola.yml'` → 0.
- `actionlint .github/workflows/ci.yml .github/workflows/consola.yml` → 0.
- `bash -c 'test "$(git diff --stat origin/develop -- .github/workflows | tail -1 | grep -oE "[0-9]+ files? changed")" = "2 files changed"'` → 0.

## Verificación final (la registra el arquitecto)

Tras empujar la rama y abrir el PR borrador a `develop`:
`verificar.sh ci-sin-xeon-dependabot final 'gh pr checks <N> --watch --interval 300 --fail-fast -R buguenocesar92/hefesto-portal'`
→ 0, con todos los checks en pass o skipping y `headRefOid` igual a HEAD.

## Fuera de alcance

- `desplegar.yml`, `migrar.yml` y la variable `RUNNER_CI` del repositorio.
- Los comentarios de secrets de Dependabot (`ci.yml:125`, `:174`, `:366`).
- Cualquier otro repo.

## Crítica externa del plan

Sellado con `ARQ_CRITICA_PLAN=0`: el cambio es borrar una cláusula ya acordada con el coordinador, sin código de la
aplicación ni datos; la crítica externa no aporta y la evidencia es el CI de GitHub.

PLAN_LISTO
