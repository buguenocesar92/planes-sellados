# ESTADO i141-fix-emisores-datos (6-dic, 20:35): plan listo, SIN sellar
- Worktree ~/ai-worktrees/hefesto-141-emisores, rama fix/import-emisores-datos, plan sobre 8b0321ca.
- Se re-sella como -r2, desde origin/develop, cuando ya estén fusionados el RLS r5 de dev-da (scaffold-rls-falla-cerrado-fk-tenant-r5) y credenciales-r2.
- Entrega atómica: el mismo PR lleva `scaffold-rls-pivotes-tenant` (dev-da) encima de estas tareas, y no se fusiona sin ellas.
- Crítica: agy ronda 1 incorporada (critica-agy-ronda1.md); ronda 2 sin cuota (429). Pendiente al re-sellar.
- 7-dic 00:45: SELLADO con crítica externa de agy (SOLO FORMA): critica-externa-sellado.md.
- Orden con dev-da (7-dic): (1) RLS r5 entra a develop; (2) re-sellar emisores-datos sobre develop y construir en fix/import-emisores-datos; (3) avisar a dev-da el HEAD; dev-da escribe y sella scaffold-rls-pivotes-tenant sobre ese HEAD, en la misma rama y PR.

# 8-dic: CONSTRUIDO sobre una base compuesta (las dependencias NO estaban fusionadas en develop)

- HEAD de la rama al terminar: `af9b1f7f` (Tarea 3) sobre `f52e5e11` (Tarea 2) sobre `c1d272ed` (Tarea 1).
- Ninguno de los dos cambios ajenos estaba en `origin/develop` (8b0321ca) al construir: se comprobó con
  `git merge-base --is-ancestor <commit> origin/develop` (RLS r5 y credenciales-r2, ambos "NO en develop").
- Decisión del constructor: no esperar al merge. Se creó la base local aplicando los dos cambios encima de
  `origin/develop` (8b0321ca) con `git cherry-pick`, en este orden y sin conflictos:

  1. RLS r5 (dev-da), rama `fix/rls-falla-cerrado-fk-tenant`, worktree `~/ai-worktrees/hefesto-rls-tenant`:
     - `86f6a587` test(import): la RLS emitida debe fallar cerrado y la FK no debe cruzar tenants → `556f45ca`
     - `244f6788` fix(import): la RLS emitida falla cerrado y las FK entre tablas aisladas son compuestas con el tenant → `c641b673`
  2. credenciales-r2, rama `fix/import-credenciales`, worktree `~/ai-worktrees/hefesto-141-cred`:
     - `bf488bb5` feat(import): clase credential en el contrato del IR → `b7d783a3`
     - `6edfc2e1` fix(import): el etiquetador clasifica contraseñas, tokens, claves y secretos como credential → `d7ed9c90`
     - `147e1e4f` fix(import): el recurso Filament emitido nunca muestra ni edita una credencial → `528361ef`
     - `1a811ee2` fix(import): el modelo Eloquent emitido cifra las credenciales con el cast nativo encrypted → `d34ec432`
     - `152621c4` fix(import): el test emitido verifica con Hash::check el password hasheado → `e662a1b0`
     - `2758c72a` fix(import): el validador rechaza un campo con nombre de credencial sin clasificar → `6c4f763f`

- **Base compuesta = `6c4f763f`** (los 8 cherry-picks). Desde ahí van los 3 commits del plan; el diff contra esa
  base son exactamente los 22 archivos que el plan declara y el conteo es exactamente 3 (LISTA_22_OK).
- La Tarea 0 (compuerta) dio `DEPENDENCIAS_OK` sobre esa base, y los 23 bloques «Antes» del plan aparecen
  literales y una sola vez (0 fallos): no hubo bloqueo.
- **Qué implica el rebase futuro.** Los dos checks estructurales del plan que usan
  `B="$(git merge-base HEAD origin/develop)"` (la lista de 22 archivos y `rev-list --count = 3`) gave 1 en esta
  rama, porque `origin/develop` todavía no trae las dependencias: el diff contra develop incluye también los
  archivos de RLS r5 y credenciales-r2, y el conteo da 11 commits en vez de 3. Los demás verdes y los dos
  escáneres dieron 0.
  Cuando RLS r5 y credenciales-r2 entren en `develop`, hay que **rebasar esta rama**: `git rebase --onto <develop
  nuevo> 6c4f763f fix/import-emisores-datos` (los 8 cherry-picks se vuelven vacíos y se descartan) y **repetir
  toda la verificación final**: con el develop nuevo, `git merge-base HEAD origin/develop` dará el develop nuevo,
  la lista de 22 archivos y el conteo de 3, darán 0 sin tocar nada más. Si el rebase produce conflictos, es
  porque el develop nuevo traiga otra versión de RLS r5 o de credenciales-r2: se resuelven a favor del develop
  (los cherry-picks son copia de lo que ya entró) y se repite la verificación.
- `verificacion.txt` (solo lo escribe `verificar.sh`): el primer verde de `i141-emd-pest-1` salió con exit=1
  porque el worktree no tenía el compilador TypeSpec (`schemas/typespec/node_modules`), que hace que
  `CredencialesModeloTest` se salte un test y `--fail-on-skipped` devuelva 1. Con el compilador copiado (mismo
  `package-lock.json` que `hefesto-141-cred`) el mismo comando da exit=0 y quedó anotado después.

# Entorno del worktree (lo necesita el siguiente carril: dev-da construye encima de este HEAD)

- `vendor/` y `schemas/typespec/node_modules/` no venían en el worktree: se copiaron de
  `~/ai-worktrees/hefesto-141-cred` (mismos `composer.lock` y `package-lock.json`). Sin el compilador TypeSpec,
  `CredencialesModeloTest` se salta un test y cualquier suite con `--fail-on-skipped` sale 1.
- `data-py/.venv` (lo crea solo `uv run --project data-py`, que usa `ComandoImportTest` y `GuardiaReservadasTest`)
  tiene enlaces simbólicos que apuntan fuera del repo, y `claude-arquitecto.sh revisar` **se niega a consultar**
  ("enlace simbólico fuera del repo"). Se movió a
  `~/.local/state/hefesto-141-emisores/traslado/data-py-venv`; se puede volver a poner cuando toque, pero hay que
  sacarlo de nuevo antes de revisar.
- Revisión (`ARQUITECTO_CADENA=minimax ... revisar i141-fix-emisores-datos`): **salida 2 (CAMBIOS)**, en la
  compuerta mecánica, sin gastar modelo (`revisor-1.txt` = `compuertas`). Motivos: (1) y (2) los dos checks
  estructurales que usan `git merge-base HEAD origin/develop` (los explicados más arriba: las dependencias no
  están en develop); (3) «Tarea 0 sin verificación en verde», que es un choque con el propio plan: la Tarea 0
  dice expresamente que NO se registra en `verificacion.txt` (si se registrara con `exit=1` contaminaría la
  compuerta de la revisión). Nada de esto es un defecto del código: contra la base compuesta el plan da 3 commits
  y los 22 archivos exactos (LISTA_22_OK).
