# Cierre Hefesto — ordenia (5-dic-2026)

Repo: `Hefesto-spa/ordenia` **no existe**. El checkout `~/Dev/personal/ordenia` es un **segundo clon del mismo
repositorio** que `~/Dev/personal/ordenia-docker-coolify-supabase`: los dos clones tienen el mismo remoto
(`Hefesto-spa/ordenia-docker-coolify-supabase`), los mismos objetos y las mismas ramas remotas. El plan que
sello el trabajo de calidad lo dice sin ambigüedad: «Repo `ordenia` (GitHub
`buguenocesar92/ordenia-docker-coolify-supabase`)». Por eso **no se creó `Hefesto-spa/ordenia`**: sería un
segundo repositorio con el mismo código, partiría la historia y dejaría dos destinos de despliegue
ambiguos. El detalle del cierre de la línea canónica está en
`ordenia-docker-coolify-supabase-cierre-5dic.md`.

## Estado inicial

- Rama local: `archivo/ordenia-w4-20261020` (02cbbe7, «chore(archivo): conserva el trabajo local sin commitear
  de ordenia w4 (oct-2026)»). El prefijo `archivo/` marca que la línea estaba aparcada; el gate de la
  organización rechaza ese nombre de rama, así que no podía publicarse tal cual.
- Sin publicar: **la línea de calidad** (4 commits, `36299b5` → `12cf7ec`), que era lo único propio de este
  checkout y no existía en ningún remoto:
  - `36299b5` ORD-01: topes por usuario en los `POST` que gastan IA o escriben.
  - `a94a797` ORD-02: freno de login, registro y recuperación por IP real y por correo.
  - `15de99a` ORD-05: los tres diálogos pasan a `<dialog>` nativo con `showModal()`.
  - `12cf7ec`: textos de marca (fuera «KraftDo» y «tu cuenta de Supabase»).
- El contenido de la rama `archivo/` (la línea «w4»: `515ff92`…`2066530`) ya estaba publicado, pero solo como
  parte de `origin/endurecimiento-seguridad`, que nunca se integró en `main` ni en `coolify`.
- CI: la rama `archivo/` no tenía CI (el workflow llegó después, en el PR #4).

## Qué hice

1. **Verifiqué la identidad del repo** antes de publicar nada: `Hefesto-spa/ordenia` da 404 y
   `Hefesto-spa/ordenia-docker-coolify-supabase` es el mismo código (el import por ZIP y el original difieren
   en un solo archivo). No se creó un repo nuevo.
2. **Renombré la línea al publicar**: el plan exigía publicar la rama del trabajo, no un `archivo/*`. La línea
   de calidad se publicó como `feature/cierre-ordenia-20261205`, nombre que el gate acepta.
3. **Fusioné las dos líneas** en esa rama (calidad + `endurecimiento-seguridad`), con el cruce resuelto a mano
   en 12 archivos. Detalle de cada resolución en el informe del repo canónico y en el cuerpo del commit de
   fusión (`d5fa068`).
4. **PR #5 → `develop`**, **release PR #6 → `main`**, **PR #7 → `coolify`**, los tres con CI verde y merge con
   `--merge`. Etiqueta `security-calidad-2026-12-05` sobre `main` (d8dcee8).

## Estado final: la línea `archivo/` está en el remoto

Los 13 commits que estaban sueltos (7 de la línea «w4» y 4 de la línea de calidad, más el parche de next y la
CI) están ahora en `main` **y** en `coolify`. Verificado con `git merge-base --is-ancestor` contra ambos
remotos:

```
515ff92 f61f10b b1362c2 4c393f8 399afb5 e71e6c9 2066530   -> en main | en coolify
36299b5 a94a797 15de99a 12cf7ec 16579b2 3b5a140             -> en main | en coolify
```

Es decir: **no hace falta publicar `archivo/` como histórico**. Su contenido ya está fusionado, revisado por
la CI y en la rama que se despliega. La rama local `archivo/ordenia-w4-20261020` queda como referencia local
(no se borra: la política es no borrar ramas) y su commit `02cbbe7` es una instantánea de un trabajo que ya
está publicado y corregido — la versión buena es la consolidación, no la instantánea.

## Ramas locales de este checkout que no se publicaron

- `archivo/ordenia-w4-20261020` (02cbbe7): contenido publicado y fusionado; nada pendiente.
- `plan/ordenia-w4-2026-10-20` (2066530): es el mismo trabajo «w4», ya en `main` y `coolify`.
- `endurecimiento-seguridad` local (2066530): mismo caso. El remoto homónimo (16e4492) sí se integró.
- `fix/cve-20261029` (0679d9c) y `bugfix/claude-next-16-4-6` (3b5a140): ya publicadas y fusionadas (PR #1 y
  PR #4).
- `feature/claude-calidad-mundial` (12cf7ec): publicada y fusionada en esta sesión.
- `feature/consolidacion-ordenia-20261030` (805df87): ya publicada; ahora integrada en `main` y `coolify`.

## Residuo muerto detectado

- `~/Dev/ordenia/` **no es un repositorio**: solo contiene `.next/` (artefactos de compilación). Es residuo de
  una ejecución antigua, no una tercera copia con trabajo. No se tocó.
- Worktrees de este checkout que ya no tienen trabajo pendiente: `~/ai-worktrees/calidad-ordenia`
  (`feature/claude-calidad-mundial`, fusionada) y `~/ai-worktrees/ordenia-next` (`bugfix/claude-next-16-4-6`,
  fusionada). No se borraron: la limpieza de worktrees fusionados la hace el podador del Xeon.

## CI

Sin CI propia: este checkout nunca tuvo workflow, y la rama `archivo/` tampoco. La CI de la rama canónica
cubrió el resultado: verde en los tres PR (runs 47598090347 / 47598113944 / 47598645437 / 47598783386 /
47598950476), con `# tests 98`, `# pass 90`, `# fail 0`, `# skipped 8` en cada uno. Los 8 omitidos son la suite
`rls-real.test.mjs`, que declara necesitar `ORDENIA_TEST_DATABASE_URL` (Postgres desechable); no hay Postgres
en esta máquina ni en el runner, así que **RLS no se ha probado contra una base real**.

## Producción

No aplica a este checkout: `ordenia` no es un destino de despliegue. El destino es
`Hefesto-spa/ordenia-docker-coolify-supabase`, rama `coolify`, y **la aplicación no existe en Coolify** (0
aplicaciones; solo el servicio compartido `supabase` en `running:healthy`). El repo no despliega desde GitHub:
solo hay `ci.yml`, sin workflow de despliegue. Ver el informe del repo canónico.

## Qué quedó a medias

1. **No se creó `Hefesto-spa/ordenia`** — decisión, no pendiente: el checkout es un clon del repo canónico y
   su contenido ya está publicado y fusionado. Crear un repo homónimo duplicaría el código y partiría la
   historia. Si César quiere un repositorio con ese nombre por Reasons de nomenclatura, es una copia nueva
   (no un «histórico»): habría que decidir si lleva el código o queda vacío.
2. **La rama `archivo/` sigue existiendo en local** y no se borró (política de no borrar ramas). Es inocua:
   su contenido está fusionado.
3. **RLS sin probar contra una base real** y **`<dialog>` sin probar en navegador** — heredado del repo
   canónico, con las mismas causas.
