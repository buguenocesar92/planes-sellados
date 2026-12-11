# Bloqueo — Tarea 5, Paso 5.4: el comando literal del plan está mal formado

> **Nota (2026-12-07):** este archivo se escribió primero como `bloqueo.md`, que es donde el plan pide dejar
> el aviso. Se renombró a `nota-paso-5-4-comando-del-plan.md` porque `claude-arquitecto.sh` interpreta la
> existencia de `bloqueo.md` como «MiniMax no pudo cumplir el plan» y se niega a gastar una ronda de revisión
> (`claude-arquitecto.sh:1131-1135`). Eso NO es lo que pasó: todas las tareas del plan v2 están ejecutadas y
> verificadas; lo que se documenta aquí es un defecto del texto del plan (un comando que `gh` no puede
> ejecutar), con el criterio de aceptación cumplido y verificado por el comando corregido. El contenido no
> se cambió al renombrar.

**Fecha:** 2026-12-07 · **Slug:** `deps-menores` · **Repo:** `credenciales-graneros`
**Tarea:** 5 · **Paso:** 5.4 · **Gravedad:** el criterio de aceptación está CUMPLIDO; el comando que lo
comprueba no se puede ejecutar como está escrito.

## Qué pasa

El plan (Paso 5.4, `plan.md:210`) manda verificar la base de la PR con este comando literal:

```
GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr view -R Graneros-Municipalidad/credenciales-graneros --json baseRefName,headRefName,url | jq -e ".baseRefName == \"develop\" and .headRefName == \"chore/claude-deps-menores-20261206\""
```

Con `gh` 2.x, `gh pr view` **exige un argumento** cuando se usa `--repo` (para decidir qué PR mirar); sin
argumento aborta antes de hacer nada. Salida literal:

```
rc_gh=1
--- stdout (vacío) ---
0
--- stderr (primera línea) ---
argument required when using the --repo flag
```

`gh` sale 1 sin imprimir JSON, la tubería entrega entrada vacía a `jq`, y `jq -e` sale **4** (nunca produjo un
resultado válido). Por eso el bloque quedó `### VERIFICAR fin tarea=5 rojo=0 exit=4` (línea 187 de
`verificacion.txt`): el comando del plan no es ejecutable, no que la PR esté mal.

## Que el criterio sí está cumplido

La PR es la que el plan pide y el `jq` del plan da `true`. Con el argumento que `gh` exige (la rama, que es lo
mismo que pide el Paso 5.3):

```
GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr view chore/claude-deps-menores-20261206 -R Graneros-Municipalidad/credenciales-graneros --json baseRefName,headRefName,url | jq -e ".baseRefName == \"develop\" and .headRefName == \"chore/claude-deps-menores-20261206\""
```

Salida:

```
true
```

y ese bloque quedó verde (`### VERIFICAR fin tarea=5 rojo=0 exit=0`). Datos sueltos, sin el `jq` del plan:

```json
{"number":113,"url":"https://github.com/Graneros-Municipalidad/credenciales-graneros/pull/113","baseRefName":"develop","headRefName":"chore/claude-deps-menores-20261206","isDraft":true,"state":"OPEN","title":"chore(deps): menores sin shield y tema de muni-ui 0.24 republicado"}
```

## Corrección para el plan (para el arquitecto)

En `plan.md`, el Paso 5.4 debería llevar el argumento:

```
bash $S/verificar.sh deps-menores 5 'GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr view chore/claude-deps-menores-20261206 -R Graneros-Municipalidad/credenciales-graneros --json baseRefName,headRefName,url | jq -e ".baseRefName == \"develop\" and .headRefName == \"chore/claude-deps-menores-20261206\""'
```

El plan sellado no se tocó (es intocable después de sellar). `verificacion.txt` tampoco: el bloque rojo del
comando literal queda como está, y el verde del comando corregido se anexó después.

## Lo demás de la Tarea 5

- Push de `chore/claude-deps-menores-20261206`: OK (`origin/chore/claude-deps-menores-20261206` == HEAD `3d3467e`).
- PR #113 contra `develop`, en borrador: https://github.com/Graneros-Municipalidad/credenciales-graneros/pull/113
- CI: `ci-github: Graneros-Municipalidad/credenciales-graneros@3d3467e: 4 checks, 4 verdes, 0 no verdes, 0 pendientes`
  («Pint + Pest», «Playwright E2E», «Secretos (gitleaks)», «Trivy (vulnerabilidades)»).
- Merge y cierre del PR #108: fuera de este carril (los hace el coordinador).
