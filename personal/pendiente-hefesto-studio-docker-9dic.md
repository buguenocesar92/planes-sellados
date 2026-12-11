# Pendiente: hefesto-studio-docker — 2026-12-09

**Repo:** `~/Dev/personal/hefesto-studio-docker` · **Rama del checkout:** `main` (36 commits detrás de
`origin/main`)

## Qué estaba a medias

Un fichero sin commitear: `docs/HANDOFF-MAESTRO-ECOSISTEMA.md`, con dos cosas:

- Le faltaba la **sección 8**: la evolución de `hefesto-scaffold` (auto-API de Filament, perímetro
  de VPN/Tunnel, preset `astro-react`, CLI-Anything) — el mismo texto que en el handoff de
  `portafolio`.
- El ejemplo de variables de entorno traía **un token con forma de secreto**
  (`hefesto_live_token_reemplazar_por_secreto_seguro`) y un identificador de hook en claro.

## Qué completé

- Versioné la sección 8.
- El ejemplo ahora referencia la variable de la API (`${HEFESTO_API_TOKEN:?}`) y escribe el hook
  como `<TU_HOOK_ID>`: nada con forma de credencial en un documento que se copia y pega.

## Por qué el commit no está en `main`

El `pre-commit` de este repo (instalado en `.git/hooks`, sin `core.hooksPath`) **prohíbe commits
directos en `main`**:

```
❌ [BLOQUEO XEON]: Prohibido hacer commit directo en main.
   Lee AI_GITFLOW_RULES.md y usa git worktree o crea una rama feature/<ia>-<tarea> desde develop.
```

Saltárselo (`--no-verify`) o tocar los hooks no está permitido, así que seguí el protocolo del
propio repo (CLAUDE.md §3): **worktree con rama de tarea**, commit ahí y el checkout principal
limpio.

- Worktree: `~/ai-worktrees/hefesto-studio-docker-handoff` (retirado al terminar; la rama queda).
- Rama: `docs/minimax-handoff-scaffold-2026-12-09`, desde `main` (`3129e1e`).
- El checkout principal quedó limpio: el cambio ya está versionado en la rama, así que el archivo
  se restauró a `HEAD` para no dejar el mismo trabajo sucio en dos sitios (riesgo de doble commit).

## Evidencia

- El commit se hizo **con el hook puesto** (rama de tarea → el gate de ramas pasa).
- El texto del commit es el mismo que quedó en `portafolio` (mismo blob de partida `019b8f9…`).

## Commit

- `ca8d3fc` — `docs(handoff): documenta la evolución del scaffold y limpia el ejemplo de entorno`
  (rama `docs/minimax-handoff-scaffold-2026-12-09`, **no** en `main`)

## Qué quedó fuera

- No se hizo push, PR ni merge de esa rama: `main` sigue sin este cambio y el documento igual se
  versionó en `portafolio`, donde el mismo cambio sí quedó commiteado en `main`.
- `develop` (17 commits por detrás de `main`) no tiene este documento: el handoff vive en `main`.
- Sin push, PR, merge, release ni despliegue.
