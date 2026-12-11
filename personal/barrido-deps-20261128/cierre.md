# Cierre del barrido de dependencias y CVE de Hefesto (28-nov, cerrado 29-nov)

Arquitecto: Claude Fable 5.2 (retoma el 29-nov lo que dejó Claude Opus al cortarse por cuota). Todo Hefesto, cuenta
`buguenocesar92`. Nada municipal. Sin push, PR, CI ni merge: ninguna rama `chore/deps-20261128` ni
`chore/deps-cve-scaffold` tiene ref remota local (`git branch -r --contains HEAD` vacío en las 10; no se consultó la red).
«Lista para publicar» = aprobado final (salida 0 o provisional confirmado por otra casa), árbol limpio y cola
provisional vacía. La publicación la hace el arquitecto principal cuando se reabra el CI de Hefesto.

**Resultado: los 9 repos quedan APROBADOS.** El estado se reconstruyó el 29-nov desde git, `verificacion.txt`,
`revision-*.md` y `claude-arquitecto.sh estado`/`pendientes` de cada worktree; coincide con lo heredado. Lo único que
faltaba era el carril nuevo de hefesto-scaffold (verificación final y revisión), cerrado hoy.

## Estado por repo

| Repo (rama, HEAD) | Estado | Descartado y por qué | Integrado | Verificación | Revisor | Lista para publicar |
|---|---|---|---|---|---|---|
| hefesto-scaffold (`chore/deps-cve-scaffold` bb3d9b3, ~/ai-worktrees/hefesto-deps-cve, base origin/develop a62d497) | **APROBADO** (salida 0, ronda 1, 29-nov) | laravel/framework, filament/* y predis: los cubre `feature/deps-ultimo` (ya aprobado, otro carril; no se tocó). Este carril no toca `composer.json`/`composer.lock` raíz, así que no hubo commits que descartar | 6ea52cb setup-go 7.1.0 y setup-uv 10.4.0 por SHA (#135, #137); 9bddd63 marked 18.2.1 y playwright 1.65.1 en e2e (#136, #138); bb3d9b3 astro 7.4.13 en el preset (GHSA-mh32-jxcr-mh9f, GHSA-r3h5-4585-7x3w). Cherry-picks idénticos a los heredados (`git range-diff`: los tres con `=`) | Tareas 1-3 exit 0 (heredadas). Final 29-nov 06:14 exit 0 bajo carga-segura: composer audit sin avisos, npm audit 0 en preset y e2e, política de workflows OK, Pest `tests/Generador` sin fallos (5901 aserciones), red-team-fuzzer 0 ALTO/0 MEDIO sobre 8 archivos. `composer install --dry-run`: vendor ya coincidía con el lock, no hizo falta COMPOSER_AUTH | Claude Fable 5.2 (final). Gemini, Copilot y Codex estaban sin cuota al revisar (ver bloqueos). Los mismos tres parches ya los aprobó Gemini (r1) y los confirmó Claude (r2) en el carril heredado | **Sí** |
| hefesto-scaffold (`chore/deps-20261128` 52c11d0, ~/ai-worktrees/deps-hefesto-scaffold, base 7ce2117) | Aprobado, **reemplazado** | Rama entera: quedó 10 commits detrás de develop (#151). Se conserva como referencia, **no se publica** ni se borra | — (su contenido entró en la fila de arriba) | final exit 0 sobre 7ce2117 | Gemini (provisional, CI) → Claude r2 | **No** (la sustituye `chore/deps-cve-scaffold`) |
| calify-fit-api (0848175) | APROBADO r1 | Ninguno | symfony 8.1.12/13 + league/csv 9.30.0 (7 avisos composer, 21 paquetes del lock, 0 majors), driver.js 1.14.0 y motion 14.14.0 (#42), playwright 1.65.1 y marked 18.2.1 en e2e (#41, #43) | final exit 0: audit composer y npm, Pint, PHPStan, Pest (Postgres en Docker), build, escáneres | Gemini (final) | **Sí** |
| hefesto-cotizador (a6836e1) | APROBADO r2 | Ninguno | symfony 8.1.12/13 + league/csv 9.30 (PKSA-kwst-yd6p-pksp, CVE-2026-133756/133743/133751/133746; 11 paquetes, 0 majors), astro 7.4.13 (mismos 2 GHSA), port de SecretosDeArchivo (cabeceras HTTP_/REDIRECT_, realpath, solo regulares, tope 64 KiB; rojo→verde 19/19) | final exit 0: audit, PHPStan, Pest, build astro, escáneres | Gemini (provisional) → Claude (confirmar) | **Sí**. Nota: `frontend-astro/package.json` estrecha el rango de astro de `^6.0.0 \|\| ^7.0.0` a `^7.4.13` (ya estaba en 7.4.1 instalado) |
| hefesto-portal (dbfd7e9) | APROBADO r1 | Ninguno | symfony 8.1.12/13 + league/csv 9.30.0 (10 paquetes, solo lock, 0 majors) | final exit 0: audit, PHPStan 8, Pest, escáneres | Gemini (final) | **Sí**, con nota: dbfd7e9 versiona `verificacion.txt` (6 799 líneas) y `reporte.md`; conviene sacarlo antes del PR |
| recordatorios (420ce49) | APROBADO r2 | Ninguno | symfony 8.1.12/13 + league/csv 9.30.0 (12 paquetes, 0 majors; error-handler, event-dispatcher y mime pasan a 8.2.0, misma major) | final exit 0: audit, PHPStan, suite aislada (test-aislado.sh), escáneres | Gemini (final) | **Sí en lo técnico**; su CLAUDE.md dice «repo solo local: sin remoto, sin push» y tiene `origin` en GitHub: decide César |
| hefesto-laravel-shared (d87455d) | APROBADO r2 | **#9 activitylog ^5** (major, rompe 10 tests) y **#10 permission ^8** (major): a la lista para César | actions/checkout v4 → v7 (#8) | final exit 0: composer update, audit --no-dev, Pint, PHPStan, Pest, escáneres | Gemini (provisional) → Claude (confirmar) | **Sí** |
| hefesto-arcop-open-gen-auditor (229c17b) | APROBADO r2 | Ninguno | actions/checkout v4 → v7 (#6) | final exit 0: Pint, PHPStan, Pest 86/1 skip, audit, escáneres 0 hallazgos | Gemini (provisional) → Claude (confirmar) | **Sí**, con test inestable preexistente (abajo) |
| hefesto-signudoc (b67d754) | APROBADO r2 | Ninguno | typescript-eslint 8.74.0 (minimatch 11.0.9, 7 avisos moderados de dev), solo lock | Tarea 1 exit 0 (lint, typecheck, 589 tests, format, audit, build); final exit 0, escáneres 0 hallazgos | Gemini (final) | **Sí**; si entra antes el PR #2 (toca el lock), regenerar con `npm update typescript-eslint` |
| ordenia-docker-coolify-supabase (6fe85e4, base main) | APROBADO r1 | Ninguno | next 16.4.3 → 16.4.5 (7 GHSA moderate) | final exit 0: npm ci, audit, build, test, tsc, escáneres | Gemini (final) | **Sí**, con nota: 6fe85e4 versiona `verificacion.txt` |

Los 10 worktrees tienen árbol limpio y `pendientes` vacío. No se lanzó constructor en ningún carril: no hubo ronda de
CAMBIOS ni código que escribir.

## Majors: lista para César (no aplicados)

| Paquete | Dónde | Qué pasa |
|---|---|---|
| spatie/laravel-activitylog ^4 → ^5 | hefesto-laravel-shared #9 (consumidores: calify-fit-api, hefesto-cotizador, hefesto-laravel-mfa, hefesto-scaffold) | Rompe: 10 tests caen porque la tabla `activity_log` ya no se crea sola (AuditoriaEsObligatoriaTest, LimpiarDatosOperativosCommandTest, TestbenchDescribeElSistemaTest). Requiere migración propia |
| spatie/laravel-permission ^7 → ^8 | hefesto-laravel-shared #10 (dev) | La suite pasa igual que la base (617, 14 skip), pero es roles/permisos: zona sensible, decide César |
| Transitivos mayores que exige astro 7.4.13 (informativo, ya integrado) | preset astro-react del scaffold y hefesto-cotizador | p-queue 9.3.5 → 10.0.0, sisteransi 1.0.5 → 2.0.0, satteri 0.10.5 → 0.11.7, @oxc-project/types 0.156 → 0.160, y `@emnapi/*` 2.0.0-beta.2 opcionales bajo el rolldown anidado. Los fija astro por sus propios rangos: no se excluyen sin quedarse en la versión vulnerable. El revisor anota además que astro 7.4.13 sube el mínimo de Node a 22.23.4 (el workflow del preset usa `node-version: "22"`, resuelve bien) |
| minimatch 10 → 11 anidado bajo typescript-eslint (informativo, ya integrado) | hefesto-signudoc | Es el arreglo del aviso; solo herramientas de desarrollo |

Comprobado el 29-nov lock contra lock con la base de cada carril: 0 majors en `composer.lock` en los repos PHP y
ningún major directo en `composer.json`/`package.json`. Los únicos saltos mayores son los transitivos npm de la tabla.

## Comprobaciones hechas al retomar (29-nov)

- Pines de acciones contra upstream (`gh api …/git/ref/tags/…`): `actions/setup-go` v7.1.0 = d8cbb8045d7f… y
  `astral-sh/setup-uv` v10.4.0 = 1db35dd8eee1…; coinciden con los workflows. El revisor no podía verlo sin red.
- Los «591 warnings» de Pest en `tests/Generador` son `file_get_contents(<worktree>/.env)` de phpdotenv: el worktree
  no tiene `.env`. Es del entorno, igual que en la corrida heredada; ningún test falla.
- La verificación `final` de hefesto-arcop-open-gen-auditor y hefesto-signudoc encadena los escáneres con `;`
  (`red-team-fuzzer . ; universal-pattern-detector …`): el exit 0 registrado solo refleja al último comando. Leí la
  salida: red-team-fuzzer dio 0 ALTO/0 MEDIO en ambos y la suite está en verde en la Tarea 1. Sin efecto en el
  veredicto, pero el `;` no debe repetirse en planes nuevos.

## Bloqueos y pendientes

- **Roles del 29-nov no cumplidos al pie en el carril nuevo**: la cadena fue `gemini,copilot,codex,claude`, pero
  Gemini (argon y flash), Copilot (auto) y Codex estaban sin cuota y volvieron a enfriamiento; revisó Claude Fable,
  que es aprobación final. Falta, si César la quiere, la pasada de Copilot sobre `deps-cve-scaffold` (los parches son
  idénticos a los que Gemini ya aprobó en el carril heredado). La crítica del plan por Copilot tampoco se hizo: la
  skill solo critica con DeepSeek, que está sin saldo, y el plan ya estaba sellado y construido.
- **Publicación**: las 9 ramas listas esperan a que se reabra el CI de Hefesto. Ojo strix-guard: elige la allowlist por
  el basename del worktree (`deps-<repo>`, `hefesto-deps-cve`); si bloquea un push legítimo, empujar desde un worktree
  con el nombre exacto del repo.
- **hefesto-scaffold**: `chore/deps-cve-scaffold` y `feature/deps-ultimo` no se solapan en archivos (una toca workflows
  y locks npm; la otra composer raíz, assets publicados de Filament, `.env.example`, CHANGELOG y tests; comprobado con
  `git diff --name-only origin/develop...feature/deps-ultimo`); el orden de entrada da igual. **#134** (back-merge del hotfix CVE-2026-126714)
  sigue necesario, fuera de estos carriles.
- **node_modules en el preset** (`~/ai-worktrees/hefesto-deps-cve/presets/astro-react/archivos/frontend-astro/`): lo
  dejó el `npm ci` de la Tarea 3; lo ignora `~/.gitignore_global`, no el `.gitignore` del repo, y
  `tools/aplicar-frontend-astro-react.php` copia el preset sin exclusiones. No generar proyectos desde ese worktree
  sin borrarlo (el borrado recursivo está bloqueado por el hook en esta sesión).
- **hefesto-arcop-open-gen-auditor**: `tests/RecepcionSinEnumeracionTest.php:43` falla ~6 % de las veces (subcadena en
  vez de segmento de ruta; preexistente en 5a592b7). Propuesta en `reporte.md` del carril; necesita su propio plan.
- **Paquetes hefesto-laravel-***: rojos previos sin diagnosticar, no de deps: acceso (3 tests de CandadosDeAccesoTest
  dan 404) y panel-base (PluginTest, TypeError). Sin avisos de seguridad en los 7.
- **Limpieza**: el volumen Docker `deps_cotizador_tmp_pgdata` (datos de prueba), `/tmp/deps-cotizador-compose` (claves
  desechables de esa corrida) y `~/.cache/deps-audit-paquetes` siguen ahí; el borrado está denegado por permisos.
- **Flujo**: la revisión que el arquitecto escribe en `.superpowers/` rompe `npm run format:check` de signudoc si se
  versiona; arreglar en la skill o en `.prettierignore` (no en el carril).
