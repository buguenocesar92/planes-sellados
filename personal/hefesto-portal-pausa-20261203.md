# hefesto-portal: estado al pausar Hefesto (3-dic ~16:35)

Orden de César vía dev-8e: Hefesto en pausa. Nada corriendo de este carril: bucles de crítica, reintento de 16:50 y
`composer install` del worktree guardia detenidos (el composer no llegó a instalar: `vendor/` ausente). Se retoma
cuando Brain avise.

## PRs y ramas
- Fusionados: #43 textos-r3 (ce5bedba), #44 astro-r2 (6e3ec157), #45 ci-sin-xeon (c30825de, squash).
- Aprobados, esperan CI nuevo (Actions sin billing) + re-revisión (HEAD cambió al sacar plan.md):
  #49 subencargados-r2 (4be6a05), #50 a11y-r2 (f78a582; verdes locales de Tarea 3 con node_modules enlazado →
  sustituto: job «TypeScript + Vitest + build»), #51 panel-oscuro-r2 (afa47b8; parada visual de César antes de main).
- Sin CI: #47 portal-subdominio (ba97831), #48 tope-ia-r2 (9236f5e).
- hefesto-studio-docker #18 (borrador, base develop 45c0b1b): cms-html-saneado-r2, head 0455d7b.
- tema-anfitrion: local 1535cff, sin PR; Tarea 4 espera tokens kit v0.3.0.

## Críticas post hoc (Gemini, 3-dic)
- #43 textos-r3: OBJECIONES. Reales → carril `textos-21719-guardia`. Operativa para César: fila FAQ
  `datos-personales` en producción (FaqSeeder usa firstOrCreate) puede tener el texto viejo; corregir en el panel.
- #44 astro-r2: OBJECIONES. Reales (sin revertir; entrada del operador) → carril `astro-origenes-endurecer`,
  **prioridad alta**: un origen con clave y `\n` deja la clave sin enmascarar y `ArranqueDeProduccion` la mete en una
  RuntimeException que se loguea.
- Pendientes (sin crítico disponible): ci-sin-xeon-r2, subdominio, tope-ia-r2, subencargados-r2, cms-r2, tema-r3,
  a11y-r2, panel-oscuro-r2. Copias en `<worktree>/.superpowers/minimax/<slug>-critica/plan.md` (datos de cliente: no,
  verificado). Gemini en enfriamiento desde 16:17; Copilot sin cuota (también con `auto`); DeepSeek frena por
  credenciales sintéticas en URLs (no se disfrazan).

## Planes nuevos, escritos y SIN sellar
- `~/ai-worktrees/hefesto-portal-origenes` (feature/astro-origenes-endurecer, base 058e5d2):
  `.superpowers/minimax/astro-origenes-endurecer/plan.md`. Falta composer install en el worktree, correr `<PEST>`
  antes de sellar, crítica (gemini→copilot, con COPILOT_ARQUITECTO_MODEL=auto y COPILOT_CUENTA=buguenocesar92, bajo
  flock) y sellar en 058e5d2.
- `~/ai-worktrees/hefesto-portal-textos-guardia` (feature/textos-21719-guardia, base 058e5d2):
  `.superpowers/minimax/textos-21719-guardia/plan.md`. Igual: composer, `<PEST>`, crítica, sellado.
- Ambos: «## Docker permitido» literal, constructor Codex, revisa Gemini.
- Script listo para retomar: scratchpad `criticas-1650.sh` (un intento por carril, orden sensible primero; quitar la
  espera a las 16:50).

## Infra de tests
- `~/.local/state/portal-pest/pest.sh` (único) + `pest.bats` 5/5: solo `docker exec` a hefesto-portal-app-mariadb,
  clave root vía MYSQL_PWD dentro del contenedor, clave de usuario solo por entorno, `--fail-on-*`. El caso 5 se
  comprobó en rojo contra la forma vieja `-p`.

## Auditoría MiniMax (a–e)
Limpia salvo (b): los Pest locales de las r1 usaron `docker exec` sin «## Docker permitido» (wrapper pest.sh viejo).
Registrado como Docker no declarado; no se rehacen.
