# Estado av-markercluster-2 (PAUSA de César hasta el jueves, 6-dic)

- Revisión Opus: APROBADO (revision-1.md). Escáneres y build final en 0. Mapa probado en navegador (12 clusters + 2
  marcadores con 60 puntos ficticios, clic abre el cluster, sin errores de consola).
- PR #203 a develop (reemplaza #190): CI 4/4 verde sobre c38aa6a, pero la rama iba 14 commits detrás de develop.
- Local, SIN push: merge de origin/develop (sin conflictos; develop no toca JS ni package*.json). `npm ci` se cortó
  a mitad por la pausa: node_modules puede estar incompleto.

## Al retomar
1. `npm ci` en el worktree (con carga-segura).
2. `verificar.sh av-markercluster-2 final` con node --test + vite build.
3. push (pre-push completo), `ci-github.sh --intervalo 120` sobre el nuevo HEAD, `behind_by=0` y
   `gh pr merge 203 --merge --match-head-commit <sha>`. Script: scratchpad av-aldia.sh / av-merge.sh.
4. Avisar a dev-9e.
