# Plan r2: los tests de la portada no dependen del historial de git (PR #15 de hefesto-studio-docker)

## Por qué r2

El slug `portal-seo-sin-historial` dejó en su `verificacion.txt` un bloque `### VERIFICAR inicio tarea=final` sin su
`fin`: la verificación final `npm test` quedó esperando cupo en `carga-segura` (cola trabada por constructores
envueltos, 2-dic) y el harness la cortó. El constructor no editó el archivo, pero por la regla del coordinador del 2-dic
un carril con un inicio abierto no aprueba: se rehace la evidencia desde cero en este slug. El código YA está commiteado
(304d4c2, sobre c0feff7) y no se reescribe salvo lo que pida la Tarea 1. Prohibido leer, copiar o editar el
`verificacion.txt` del slug viejo.

Además, desde el 2-dic César prohíbe carga en el Xeon: en local solo tests puntuales; `npm test` completo y el clon
superficial van como evidencia remota (CI del PR en GitHub).

Sellado con `ARQ_CRITICA_PLAN=0`: es el mismo plan ya criticado y construido; no es zona sensible (tests de una página
pública). Revisa Codex (respaldo Gemini/Claude). Constructor: Claude (sonnet), no MiniMax (429 de ritmo).

## Reglas (obligatorias)

- Prohibido docker/podman, inspeccionar procesos ajenos, leer `.env` o credenciales.
- Prohibido editar a mano `verificacion.txt` o anteponer texto a una marca. **Si verificacion.txt tiene un bloque
  VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.**
- Prohibido `git push`, `gh`, lanzar `revisar`/`confirmar`, commitear `.superpowers/`, `rebase`, `reset --hard` o
  `push --force`. Prohibido `CARGA_MAX*`, nice/ionice.
- No commitear la deriva de `dist/rubros` y `dist/soluciones` (restaurarla con `git checkout --`).
- Si algo es imposible: `.superpowers/minimax/portal-seo-sin-historial-r2/bloqueo.md` y parar.

## Diagnóstico

- El código del carril está en 304d4c2 (`scripts/test-unified.cjs`, `scripts/test-portada-proximamente.cjs`,
  `scripts/test-sin-historial.cjs`, `scripts/test-clon-superficial.sh`, `tests/fixtures/portada-original.json`,
  `package.json`, `README.md`), sobre c0feff7.
- La rama está detrás de `main`: el PR #16 (merge 032f9560) también tocó `scripts/test-unified.cjs`, así que el PR #15
  necesita traer main antes del CI final.
- El `verificacion.txt` del slug viejo tiene 12 inicios y 11 fines (el inicio huérfano es el `npm test` final cortado
  en la cola de carga-segura).

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No: es un merge y el registro de evidencia; el código del carril (una fixture fija en vez de git)
no introduce estructura nueva.

## Tarea 1: traer main (PR #16 ya fusionado) con merge y evidencia desde cero

1. `git merge --no-ff origin/main` (sin rebase). Si `scripts/test-unified.cjs` choca: conservar TODO lo que trajo main
   (#16) y, además, el enfoque de este carril (sin git: secciones y scripts desde `tests/fixtures/portada-original.json`,
   mensaje `'original script retained'`). Si la fixture no cubre algo que #16 agregó, NO tocar la fixture: las
   aserciones nuevas de #16 se mantienen tal cual contra la portada actual. Commit del merge con mensaje en español,
   sin atribución a IA.
2. Rojo reconstruido (sin tocar el árbol principal): `git worktree add --detach ~/ai-worktrees/.tmp-portal-seo-rojo c0feff7`,
   copiar ahí SOLO `scripts/test-sin-historial.cjs` desde HEAD y registrar:
   `verificar.sh portal-seo-sin-historial-r2 1 --rojo 'cd ~/ai-worktrees/.tmp-portal-seo-rojo && node scripts/test-sin-historial.cjs'` → ≠ 0
   (ahí `test-unified.cjs` y `test-portada-proximamente.cjs` todavía usan git). Después
   `git worktree remove --force ~/ai-worktrees/.tmp-portal-seo-rojo`.
3. Verdes en HEAD (comandos literales con
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh portal-seo-sin-historial-r2 1 '<cmd>'`):
   - `node scripts/test-sin-historial.cjs` → 0
   - `node scripts/test-unified.cjs` → 0
   - `node scripts/test-portada-proximamente.cjs` → 0
   - `node -e "const j=require('./tests/fixtures/portada-original.json');process.exit(j.secciones.length>=5&&j.scripts.sha256.length>=1&&j.scripts.porId.length===3?0:1)"` → 0
   - `git status --short dist public` (solo deriva de rubros/soluciones o nada)
   - `red-team-fuzzer .` → 0 y `universal-pattern-detector --with-semgrep .` → 0
4. Parar ahí. NO correr `npm test` completo ni el clon superficial en local.

## Verificación final (la registra el arquitecto, no el constructor)

Tras el push de la rama, con el CI del PR #15 terminado:
`verificar.sh portal-seo-sin-historial-r2 final 'gh pr checks 15 -R buguenocesar92/hefesto-studio-docker --watch --interval 300 && test "$(gh pr view 15 -R buguenocesar92/hefesto-studio-docker --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 15 -R buguenocesar92/hefesto-studio-docker --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'`
El job `validate` del CI corre `npm test` en checkout superficial: es la prueba de que el fallo del run 46784567644
quedó corregido.

## Fuera de alcance

Cambiar `fetch-depth`; el contenido de la portada; los tests que leen el árbol de trabajo; Ordenia; exposicion-interna;
cualquier cambio de código fuera del merge.

PLAN_LISTO
