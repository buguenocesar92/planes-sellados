# calidad-seguridad-3: la prueba de la frontera VPN en acciones Livewire se adapta a Livewire 4.4.10

Worktree `~/ai-worktrees/hefesto-calidad-barrido`, rama `feature/calidad-barrido-20261201` (no cambiar de rama), PR #189.
Sigue a `calidad-seguridad-2`, que ya cerró su evidencia. Este slug es nuevo para que la evidencia sea aparte.

**Crítica del plan: `ARQ_CRITICA_PLAN=0`.** El cambio está en el helper de un archivo de test: no toca `app/`, auth en
producción, datos, infraestructura ni migraciones. Repite literalmente el arreglo que develop ya aplicó al test hermano
`tests/Feature/MfaProtegeAccionesTest.php` en #184.

## Diagnóstico

- El merge de develop tras #184 (cd8f4aa9) sube `livewire/livewire` de v4.4.8 a v4.4.10. En el CI del #189, «Pint + Pest»
  da 3 fallos, todos en `tests/Feature/FronteraVpnEnAccionesLivewireTest.php` (líneas 102, 111 y 118): se esperaban
  403/200/200 y llega 404.
- Causa: en 4.4.10, `PersistentMiddleware::extractRequestContextFromSnapshot()` exige `memo.origin` y `memo.route`. Además,
  `getApplicablePersistentMiddleware()` responde `abort(404)` si `memo.route` no es `['uri' => …, 'domain' => …]` de la
  ruta de `memo.path`. El helper `accionDelPanelDesdeIp()` reetiqueta `memo.path` a `/admin/usuarios` pero deja el
  `memo.route` del componente original, y por eso llega un 404 antes de que corra la frontera VPN.
  (`memo.origin` ya es el correcto: el snapshot se toma en el mismo proceso de test.)
- Arreglo, el mismo de `MfaProtegeAccionesTest.php` en develop: guardar la ruta resuelta en `$ruta` y fijar
  `$snapshot['memo']['route'] = ['uri' => $ruta->uri(), 'domain' => $ruta->getDomain()]` antes de volver a firmar. Las
  aserciones (403 fuera de la VPN, 200 dentro, 200 con la frontera apagada) no cambian.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son tres líneas de un helper de test.

## Reglas para el constructor (obligatorias)

- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Solo este worktree, esta rama y el archivo de la Tarea 1. No tocar `app/`, `.githooks`, `.github/`, `composer.*`,
  `phpstan.neon` ni `phpunit.xml`, ni crear `pint.json`.
- Prohibido: docker, tests con base de datos, suites, PHPStan completo, Playwright, `--no-verify`, `git stash`,
  `git add -A`, push, PR, merge, editar `verificacion.txt` a mano, subir `CARGA_MAX*`, leer `.env` o credenciales, `pkill`.
- Commit con `git -c core.fsmonitor=false commit --only -- <rutas>`, en español, sin `Co-Authored-By` ni atribución a IA.
- Registrar con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad-3 <N|final> [--rojo] '<comando>'`.
  `verificar.sh` ya corre el comando con `bash -c`: no se envuelve en otro.

## Tarea 1: el helper fija `memo.route` de la ruta del panel

Archivo: `tests/Feature/FronteraVpnEnAccionesLivewireTest.php`. Se reemplaza con `cp` por
`.superpowers/minimax/calidad-seguridad-3/aceptacion/FronteraVpnEnAccionesLivewireTest.php`, sin cambiar una línea.

Verificación, primero con `--rojo` (antes del `cp`) y después en verde, con el comando literalmente idéntico:
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad-3 1 --rojo 'grep -q "memo.\]\[.route.\] = \[.uri. => \$ruta->uri(), .domain. => \$ruta->getDomain()\]" tests/Feature/FronteraVpnEnAccionesLivewireTest.php && diff -q .superpowers/minimax/calidad-seguridad-3/aceptacion/FronteraVpnEnAccionesLivewireTest.php tests/Feature/FronteraVpnEnAccionesLivewireTest.php && ./vendor/bin/pint --test tests/Feature/FronteraVpnEnAccionesLivewireTest.php && php -l tests/Feature/FronteraVpnEnAccionesLivewireTest.php'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad-3 1 'grep -q "memo.\]\[.route.\] = \[.uri. => \$ruta->uri(), .domain. => \$ruta->getDomain()\]" tests/Feature/FronteraVpnEnAccionesLivewireTest.php && diff -q .superpowers/minimax/calidad-seguridad-3/aceptacion/FronteraVpnEnAccionesLivewireTest.php tests/Feature/FronteraVpnEnAccionesLivewireTest.php && ./vendor/bin/pint --test tests/Feature/FronteraVpnEnAccionesLivewireTest.php && php -l tests/Feature/FronteraVpnEnAccionesLivewireTest.php'
```

Commit:
```bash
git -c core.fsmonitor=false commit --only -m 'pruebas: la frontera VPN en acciones Livewire fija memo.route, como exige Livewire 4.4.10' -- tests/Feature/FronteraVpnEnAccionesLivewireTest.php
```

## Tarea final: verificación completa [ARQUITECTO]

Push de la rama (nunca a develop ni a main; no se fusiona nada: solo fusiona dev-86). Cuando el #189 tenga checks del
HEAD nuevo:
`GH_TOKEN="$(gh auth token --user buguenocesar92)" bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad-3 final '/tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/evidencia-pr.sh hefesto-scaffold 189'`.
Exige todos los checks en pass o skipping y `headRefOid` = `HEAD`. El CI corre `FronteraVpnEnAccionesLivewireTest` contra
MariaDB con Livewire 4.4.10.

## Fuera de alcance

- Cambiar código de `app/` o las aserciones del test.
- `MfaProtegeAccionesTest.php`, que ya arregló develop.

PLAN_LISTO
