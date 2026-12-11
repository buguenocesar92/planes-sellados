# Protocolo de cierre de Hefesto (5-dic-2026)

Instrucciones para todos los agentes que cierran un repo de Hefesto. César lo autorizó: publicar, PR, `develop`,
release a `main` y despliegue, sin preguntar.

## Entidad y cuentas (no se mezclan)

- **Hefesto es su propia entidad.** Nada de esto toca repos municipales (`Graneros-Municipalidad/*`).
- Token de GitHub para **todo Hefesto**: `export GH_TOKEN="$(gh auth token --user buguenocesar92)"` (es admin de
  `Hefesto-spa/*`). **Nunca** uses el token `muni-graneros` en Hefesto: da 404.
- Los **push** van por SSH: `git@github.com:Hefesto-spa/<repo>.git`. Si el remoto de tu checkout es el fork personal
  (`https://github.com/buguenocesar92/<repo>.git`), agrega el de la organización y publica ahí:
  `git remote add hefesto git@github.com:Hefesto-spa/<repo>.git` y `git push hefesto <rama>:<rama>`.
- Si el repo **no tiene remoto**, crea la repo en `Hefesto-spa`:
  `gh repo create Hefesto-spa/<repo> --private --description "..."` y publica `main` y `develop`.

## Ramas

- El gate de la organización **rechaza** `plan/*`, `wip/*`, `archivo/*` y `fix/*`: solo `feature/*`, `bugfix/*`,
  `hotfix/*` y `release/*`. Renombra al publicar (`git branch -m`).
- Nunca borres una rama, nunca `push --force` sobre una rama que exista en el remoto.
- Commits en español, con el porqué. **Nunca** atribución a IA en el mensaje ni en el cuerpo del PR.

## Secuencia

1. **Aíslate**: no trabajes en el checkout principal. Usa un worktree:
   `git worktree add /home/cesar/ai-worktrees/<slug> -b <rama-publica> origin/develop`.
   Si el trabajo ya está commiteado en una rama local, **publica esa rama** (no lo reimplementes).
2. **Antes del PR**: suite local en verde con lo que el repo tenga (`make test`, `composer test`, `npm test`; mira su
   `CLAUDE.md` y su `package.json`/`composer.json`), más `pint`/`phpstan` si existen. Si el repo no tiene forma de correr
   la suite en esta máquina, dilo y sigue con lo verificable (lint, un test focal).
3. **PR a `develop`**, nunca a `main`. Cuerpo en español: qué cambia, por qué, cómo se verificó.
4. **Espera la CI del PR** (hasta 45 min). Si falla: lee el log (`gh run view --log-failed`), corrige **en la misma
   rama**, push. Si la CI no puede pasar por el entorno (faltan secretos, el repo no tiene CI, el workflow está roto
   desde antes), **no la fuerces**: deja el PR abierto y repórtalo con el error literal.
5. **Merge a `develop`** con `--merge` (nunca squash, nunca `--admin` salvo que el gate lo exija).
6. **Release a `main`**: PR `develop` → `main`, título `Release: <lo que entra>`, cuerpo con la lista de cambios.
   Espera la CI verde y mergea con `AUTORIZAR_MAIN=1 gh pr merge --merge` (César lo autorizó; el gate local
   `mavis-main-gate` exige esa variable).
7. **Despliegue**: si el repo tiene flujo (`imagen.yml`/`despliegue` con `RUTA_DESPLIEGUE`), verifica que la imagen
   corrió y que el contenedor quedó sano, y repórtalo con la imagen (sha). Si no despliega desde GitHub, dilo y di qué
   hay que hacer a mano.
8. **Etiqueta**: solo si el repo usa tags y el merge a `main` está verificado:
   `git merge-base --is-ancestor <commit> <tag>` antes de empujar el tag.

## Qué hacer si el código está incompleto

- Si hay un plan en el repo (`.superpowers/`, `docs/`, `plan.md`) o el alcance se deduce de los commits, **termínalo**
  con TDD (test rojo → mínimo → verde) y commitea por tarea.
- Si falta una decisión de negocio o de producto que no puedas inferir, **publica lo que esté** hasta ese punto y
  reporta exactamente qué falta y qué decisión bloquea. No inventes alcance.

## Reglas que no se negocian

- Nunca toques repos de `Graneros-Municipalidad/*` desde este carril.
- Nunca leas ni imprimas valores de secretos (`.env`, `.enc.env`, credenciales). Verifica el estado por comandos
  (`php artisan`, `docker exec`, `gh secret list`), no leyendo el valor.
- Nunca `docker compose down` de una isla en producción, nunca borres volúmenes.
- Nada de `git push` a `main` sin PR.

## Reporte (obligatorio, en un solo mensaje)

```
Repo: <nombre>
Estado inicial: <rama local, commits sin publicar, CI>
Qué hice: <publicación, PR, CI, merge, release, deploy>
PR: <número y URL>   Merge develop: <sha>   Release main: <sha>
CI: <estado con la evidencia>
Producción: <imagen/sha y contenedores sanos, o "no despliega">
Qué quedó a medias: <lista, con la causa>
```
Y escribe el mismo contenido en `~/Dev/reports/personal/<repo>-cierre-5dic.md`.

## Cómo funciona el sandbox de Codex (verificado el 6-dic-2026)

Tres cosas que hay que saber para que un carril de Codex **pueda escribir**:

1. **La única raíz escribible es `/home/cesar/Dev`**. Los worktrees van a
   `/home/cesar/Dev/ai-worktrees/<slug>`, **no** a `~/ai-worktrees` (queda en solo lectura dentro del sandbox).
2. **`ssh` a pelo falla dentro del sandbox**. Para el push por SSH hay que usar la configuración del host:
   `export GIT_SSH_COMMAND="ssh -F /home/cesar/.ssh/config"`.
3. **La API de Coolify es `http://10.77.0.1:8000`** y el token está en `~/.config/coolify/token` (no se imprime:
   se lee en la llamada). Docker y gitleaks 8.30.1 funcionan dentro del sandbox.

Además: **vigila el disco**. El tmpfs de `/tmp` (31 GB) se llenó una vez con clones de repos y dejó un carril
entero sin poder escribir (el error se veía como `Read-only file system`, no como disco lleno). Si el sandbox sale
en solo lectura, libera las cachés regenerables de `/tmp` (`npm`, `phpstan`, `pytest`) y reintenta.
