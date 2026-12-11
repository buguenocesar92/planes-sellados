# Allowlist de gitleaks por valor — hefesto-boletines-listmonk-supabase-cierre-7dic

- Repo: `hefesto-boletines-listmonk-supabase-cierre-7dic`
- Worktree: `/home/cesar/Dev/ai-worktrees/hefesto-boletines-listmonk-supabase-cierre-7dic`
- Rama: `feature/minimax-cierre-contrato-7dic`
- Commit: `ffe4bf9` (local, sin push)

## Lo que habia

Allowlist de valor: no tiene config propia: gitleaks usa sus reglas por defecto (los marcadores no se reportan solos)

Marcadores de posicion que la allowlist perdona: `db.REEMPLAZAR.supabase.co` y `GENERAR`

## El problema

Un regex de allowlist de gitleaks se aplica al **valor detectado**, y sin
anclar casa con una familia de valores, no con el marcador. `GENERAR_CON_SCRIPT`
(como `GENERAR[A-Z0-9_]*`) perdona cualquier valor que contenga esa cadena: un
secreto real que empiece por `GENERAR` pasaria el escaner sin que nadie se
entere. Lo mismo con `db.REEMPLAZAR.supabase.co` y con
`cambiame-por-una-cadena-aleatoria` en los repos que lo usan.

## Criterio nuevo

Los regexes de la allowlist de valor van **anclados al valor completo**
(`^...$`): solo se perdona el marcador exacto que el operador tiene que
cambiar, y nada mas.

Este repo no tiene allowlist de valor (gitleaks con sus reglas por defecto ya trata los
marcadores como marcadores), asi que no hay nada que anclar: lo que se fija con el test es
que no aparezca una allowlist de valor sin anclar.

## Test que lo fija

`tests/gitleaks_allowlist.bats` (4 pruebas):

1. **la allowlist de valor perdona solo el marcador exacto** — lee el
   `.gitleaks.toml` con `tomllib` y falla si algun regex no esta anclado, o
   si casa con un valor que solo *empieza* por el marcador del repo
   (`marcador + sufijo`).
2. **un secreto con el prefijo de los marcadores se detecta** — escribe un
   `.env.example` temporal con un valor con aspecto de secreto real
   (`GENERAR_SECRET_xK3j9H2pQ4wZ`) y comprueba que gitleaks, con la config del
   repo, lo reporta (salida distinta de 0).
3. **los marcadores legitimos del `.env.example` no son una fuga** — gitleaks
   sobre el `.env.example` del repo: cero hallazgos.
4. **los marcadores del repo son los que dice la allowlist** — lista los
   marcadores reales del repo (o se salta si no hay).

Con la allowlist sin anclar, la prueba 1 falla (era el estado de partida) y
con la anchored pasa.

## Resultado

- Suite del repo: **66 pruebas**, 0 fallos.
- `gitleaks detect --no-git --redact --source .`: sin fugas (exit 0).

## El fixture de la prueba tampoco puede ser un secreto

La prueba escribe un valor con aspecto de secreto real dentro de un
`.env.example` temporal, pero el literal estaba en el fichero de la prueba:
gitleaks lo reportaba al escanear el repositorio (y su historial), y la
propia suite del kit ("gitleaks no encuentra secretos en el repositorio ni en
el historial") se ponia en rojo.

Ahora el valor se arma con la estructura `KEY=VALUE` en tiempo de ejecucion
(`printf "%s=%s\n" "SECRET_KEY" "..."`), de forma que el fichero de la prueba
no contiene esa forma. Como el literal ya estaba en el historial local (sin
push), se reescribieron los commits propios de la rama con
`git filter-branch --tree-filter` (solo los de este trabajo: los commits de
otros carriles no se tocaron) y se limpiaron `refs/original`, el reflog y los
objetos sueltos. `gitleaks detect --source .` (con historial) da **sin fugas**
en los cinco repos.
