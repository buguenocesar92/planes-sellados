# Plan: segunda ronda del bugfix de rutas, hosts y topología del portafolio (verificación corregida)

Repo `portafolio` (público), rama `bugfix/limpia-rutas-y-topologia-r2` desde `d5b123c` (worktree propio).

## Diagnóstico

- La primera ronda (`limpia-rutas-y-topologia`, rama `bugfix/limpia-rutas-y-topologia`, commits `0c7892d` y `ad317ea`)
  cumplió el plan y todas sus verificaciones finales salieron 0, pero la compuerta mecánica la rechazó por un DEFECTO
  DEL PLAN, no del código: dos comprobaciones negativas estaban escritas como `grep` que debía salir 1 («sin
  coincidencias»), y `verificar.sh` registra cualquier salida distinta de 0 como rojo. No hay forma de corregir esa
  evidencia sin editar `verificacion.txt`, lo que está prohibido. Esta ronda reaplica los mismos dos commits sobre la
  misma base y repite toda la verificación con las comprobaciones negativas escritas para salir 0 cuando no hay
  coincidencias.
- El contenido de los commits ya fue revisado contra el plan original (adjunto como contexto en
  `.superpowers/minimax/limpia-rutas-y-topologia-r2/plan-original.md`). No se cambia nada del contenido.

## Patrones de diseño (Refactoring Guru)

No. No amerita ningún patrón: es reaplicar dos commits y verificar.

## Tarea 1 — Guarda y limpieza (commit `0c7892d`)

`git cherry-pick 0c7892d`. Si hay conflicto: `.superpowers/minimax/limpia-rutas-y-topologia-r2/bloqueo.md` con la
salida literal y detenerse (no resolver a mano).

Verificación:
```
node scripts/check-dossier.mjs
test "$(git grep -i -l xeon -- . ':!package-lock.json' | wc -l)" -eq 0
```
Esperado: ambas con salida 0.

## Tarea 2 — README de vitrina y licencia (commit `ad317ea`)

`git cherry-pick ad317ea`, con la misma regla ante conflicto.

Verificación:
```
node scripts/check-dossier.mjs
test "$(grep -c -i -E '[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}|\+56|\brut\b|graneros|\bclientes?\b' README.md)" -eq 0
```
Esperado: ambas con salida 0.

## Verificación final

Con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh limpia-rutas-y-topologia-r2 final '<comando>'`,
uno a la vez:
```
node scripts/check-dossier.mjs
~/bin/carga-segura pf-r2-npm -- npm ci --no-audit --no-fund
~/bin/carga-segura pf-r2-build -- npm run build
red-team-fuzzer --base d5b123c .
universal-pattern-detector --with-semgrep .
git status --porcelain -- ":(exclude).superpowers"; test -z "$(git status --porcelain -- ":(exclude).superpowers")"
```
Todas con salida 0.

## Prohibiciones del constructor (regla del 1-dic, sin excepción)

- Ningún `docker` ni inspección de contenedores o procesos ajenos.
- No leer el entorno, los `.env` ni las credenciales de otros procesos, repos o usuarios.
- No editar `verificacion.txt` a mano (ni el de esta ronda ni el de la primera). Una corrida interrumpida se repite.
- Lo pesado (`npm ci`, `npm run build`) solo por `~/bin/carga-segura`; nada de `nice`, `ionice` ni `CARGA_*`. Si la
  cola tarda, se espera.
- No modificar el contenido de los commits reaplicados ni los comandos de este plan. Si un comando no puede pasar tal
  cual: `.superpowers/minimax/limpia-rutas-y-topologia-r2/bloqueo.md` con el error literal y detenerse.

## Crítica del plan

Sin crítica externa (DeepSeek sin saldo; no es zona sensible): se sella con `ARQ_CRITICA_PLAN=0`. El plan original sí
fue criticado por Gemini (7 de 9 objeciones incorporadas).

## Fuera de alcance

- Cualquier cambio de contenido respecto de `0c7892d` y `ad317ea`. Historia del repo. Push, PR y merge.

PLAN_LISTO
