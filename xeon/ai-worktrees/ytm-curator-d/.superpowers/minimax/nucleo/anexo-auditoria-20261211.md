# Anexo: auditoría del carril `nucleo` (2026-12-11)

Rastro del carril, para quien lo retome. Nada de esto se versiona: vive en
`.superpowers/minimax/nucleo/` del worktree.

## De dónde salió el objetivo

- Plan original sellado (62 KB, 6 tareas): estado de la casa principal
  `~/.local/state/minimax-arquitecto/ytm-curator-d-c01fd312dace/nucleo/plan.md`
  (`ytm-curator-d` + hash del *realpath* de `~/Dev/personal/ytm-curator-d`).
- El worktree `~/ai-worktrees/ytm-curator-d` tiene su propio id de estado
  (`ytm-curator-d-b8e18d1ce9ac`), que **no existía**: por eso el plan se reconstruyó aquí.
- Historial de revisiones (mismo estado): ronda 1 `codex` CAMBIOS, ronda 2 `codex` CAMBIOS,
  ronda 3 `copilot` APROBADO, ronda 4 `claude` CAMBIOS (métricas en
  `~/.local/state/minimax-arquitecto/metricas.tsv`, 11-nov-2026).
- Los dos ítems de la ronda 4 (sanitizador sin duración; simulacro que escribía estado) se
  corrigieron en `66dbad4`, `dafe0d0` y `0916191`, con su rojo y su verde en el espejo de la
  evidencia. **La ronda 5 nunca corrió**: el estado quedó en "ronda 4, CAMBIOS" con el código
  ya corregido.
- Cierre: `3b63751` (12-dic) versionó la evidencia en verde; `CERRADO.md` (12-dic) marca el
  carril como INTEGRADO (`f2d785e` está en `hefesto/main` y `hefesto/develop`).

## Auditoría contra el plan sellado (12-dic-2026)

Se contrastó el código con el plan original, contrato por contrato. Se corrigió en este carril
(Tarea N del plan reconstruido):

| Hallazgo | Dónde | Arreglo |
|---|---|---|
| El simulacro cerraba el feedback de la semana anterior (dato real del usuario) | `engines/radar.py:57` | Tarea 1 |
| `TZ_NAME` no tenía efecto sobre el calendario | `daemon.py:113-142` | Tarea 2 |
| `liked_seen_at` guardaba la primera sighting, no el momento del Like | `db.py:193-207` | Tarea 3 |
| `pick_recent` con `n=0` devolvía una canción | `ai_curator.py:345` | Tarea 4 |
| La re-afirmación reabría la etiqueta `<datos_usuario>` | `ai_curator.py:26-29` | Tarea 5 |
| El primer sondeo con historial vacío contaba todo el historial como reproducciones | `engines/history.py:35-47` | Tarea 6 |

Quedan anotados, sin arreglar, con el motivo (está en "Fuera de alcance" del plan):

- `db.py:547`, `db.py:573`: `set_playlist_id` y `set_replacement` usan `CURRENT_TIMESTAMP` en vez
  de ISO-8601 UTC. El arreglo cambia la firma que fija el plan sellado y arrastra a
  `ensure_playlist`. Hoy nada lee esas columnas.
- `engines/folders.py:117`: una playlist de género que baja de `MIN_GENRE_SIZE` conserva sus
  miembros. Decisión deliberada del constructor, ya revisada.
- `engines/sanitizer.py:102`: `present` no se actualiza tras un `replace_item`. Requiere una fila
  de `replacements` inconsistente; el arreglo correcto es resolver la cadena de reemplazos.
- `engines/burnout.py:52`: en simulacro el resumen y la bóveda simulada no coinciden. El plan y
  la ronda 4 lo dejaron así a propósito.
- `engines/folders.py`: se clasifican con LLM canciones no marcadas como Like. Lo prescribe el
  plan original.
- Cobertura faltante (verificada por mutación: el código roto no rompe la suite):
  `extract_json` levantando `ValueError`, la regla "ids duplicados se ignoran" de `classify`, y
  el `base_url`/`timeout` del adaptador de OpenAI.

## Lo que este carril NO hace

- No corre contra la cuenta real de YouTube Music ni contra un LLM real: la suite es offline.
- No toca `Dockerfile` ni `docker-compose.yml` (la CI del repo ya los valida).
- No publica: nada de push, PR ni merge.
