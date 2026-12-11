# PUNTO DE CONTROL 2 — auditoria-frontera-rls-r2 (constructor, 10-dic)

Fase V hecha: implementación de T1, T2 completa e implementación de T3, y los puntos 1-4 de la «Verificación final».
Sin push, sin `gh`, sin docker. El push y el verde remoto (T1, T3 y final con `ci-github.sh`) son del orquestador.

## Commits (sobre 90995e96)
- `24b32bf5` fix(seguridad): la frontera VPN cubre las acciones de Livewire, las subidas, el segundo factor, el onboarding y las descargas de Filament, con un candado sobre todas las rutas; con una cookie robada se operaba el panel desde Internet
  (T1: `AppServiceProvider.php` — `use`, `EnsureVpnOrTunnelAccess::class` sin parámetro en el persistente, `:admin` en subida/previsualización, `prependMiddlewareToGroup('filament.actions', …)`; `routes/web.php` `/verificar-mfa`; `routes/api.php` grupo `onboarding`; `.ai/rules/middleware-del-panel.md`; `CHANGELOG.md`).
- `7235f89e` test(seguridad): candado de la frontera VPN en el grupo /consola del preset, en rojo (T2, test copiado del plan).
- `7b76d51f` fix(seguridad): la consola Inertia del preset va tras la VPN como el panel; servía la bitácora completa a una cookie robada desde Internet
  (T2: `ConsolaSoloPorVpnTest.php` copiado del plan, `routes/consola.php` con la frontera primera y comentario encima de `->middleware([`, docblock «cuarteto», viñeta del CHANGELOG).
- `37a92864` fix(seguridad): RLS del MVP Supabase exige membresía vigente para leer, editar y borrar; quien salía de la organización seguía leyendo y borrando lo que creó
  (T3: las tres políticas + comentario SQL en `001_init.sql`; entrada de CHANGELOG justo después de la de T1/T2).

`git log --oneline --no-merges origin/develop..HEAD`: 37a92864, 7b76d51f, 7235f89e, 24b32bf5, 90995e96, 74023480, 6bf2f70a.
Los dos tests congelados, `AdminPanelProvider.php` y `bootstrap/app.php` no cambian desde 90995e96 (`git diff` vacío).

Desviación menor: en la viñeta de T2 del CHANGELOG escribí «el candado de rutas (`FronteraVpnDelBackofficeTest`)» en vez
de «el candado de rutas de la Tarea 1», porque «Tarea 1» no significa nada para quien lee el CHANGELOG.

## Verificaciones locales (verificar.sh, todas registradas)
- T1 `php -l` de AppServiceProvider/web/api → exit 0. Pint de los tres → passed.
- T2 `--rojo` pest ConsolaDetrasDeLaVpnTest → `rojo=1 exit=1` (2 fallidos). Verde → exit 0, 2 pasados.
  `php -l` de consola.php y ConsolaSoloPorVpnTest.php → exit 0. Pint de los tres → passed.
- T3 pest RlsDelMvpSupabaseTest → exit 0 (3 pasados, 1 omitido: PostgreSQL sin host, esperado en local).
  pest CascaronesDETest + RlsDelMvpSupabaseTest → exit 0 (6 pasados, 1 omitido).
- final 1 `pint --test` de los 8 archivos → exit 0 (`passed`).
- final 2 `red-team-fuzzer --base origin/develop .` → exit 0; 13 archivos, 0 ALTO, 0 MEDIO.
- final 3 `universal-pattern-detector --with-semgrep --base origin/develop .` → exit 0; 0 ALTO, 0 MEDIO, 4 BAJO, todos
  de tamaño previo de `AppServiceProvider.php` (clase de 397 líneas, `register` 76 y `boot` 224 líneas, un match de 2
  ramas). No se siguen: el plan decidió que no amerita patrón y refactorizar el provider está fuera de alcance.
- final 4 `git status --porcelain` → vacío, exit 0.

## Pendiente (orquestador)
Push a `origin/bugfix/claude-auditoria-frontera-rls` (PR #191) y verdes remotos de las tareas 1 y 3 y final con
`ci-github.sh`; comprobar en el log de Pest: FronteraVpnDelBackofficeTest 9 pasados y RlsDelMvpSupabaseTest 4 pasados y
0 omitidos. Siguen pendientes, solo comprobables tras el push a develop (`generador.yml`): `ConsolaSoloPorVpnTest` y
`FronteraVpnDelBackofficeTest` dentro del proyecto `inertia-react` generado.
