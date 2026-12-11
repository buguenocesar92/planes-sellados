# laravel-muni-mfa: el corte de sesiones se aplica a los guards de sesión (2026-11-16)

Rama local `bugfix/claude-corte-con-token-20261116` (worktree `/tmp/ai-worktrees/laravel-muni-mfa`),
base `5d1cd87` (`origin/develop`). Sin push, sin PR, sin despliegue, sin etiqueta: el plan deja
`git push`, PR, merge y `v1.25.2` fuera de alcance.

## Qué se hizo

**Tarea 1 — el corte de sesiones mira los guards de sesión, no el guard por omisión** (commit `7eb6ed6`,
plan `.superpowers/minimax/corte-por-guard/plan.md`).

El corte por cuenta (`users.sesiones_validas_desde`, que pone el rescate del segundo factor) cerraba
la sesión sobre `Auth::guard()`, el guard por omisión del momento. Bajo `auth:sanctum,web` —la ruta
`/broadcasting/auth` de seguridad-graneros— ese guard es el de petición de Sanctum, un
`Illuminate\Auth\RequestGuard` que **no tiene `logout()`**: la app de terreno de una cuenta rescatada
recibía un 500 en cada petición con token y dejaba de autorizar sus canales en vivo. El corte, que es
de SESIONES, se estaba aplicando a un guard de petición.

Ahora `CerrarSesionesRevocadas::cerrarSiFueRevocada()` aplica el corte a los guards de sesión:

- si el guard por omisión es de sesión (`StatefulGuard`), a ese, igual que antes (panel de Filament,
  rutas `web`, rutas `auth:otro-guard-de-sesion`);
- si no lo es, a **todos** los guards configurados con driver `session`: la cookie revocada se cierra
  esté en el guard que esté, y una petición que solo trae un token personal —que no tiene usuario en
  ningún guard de sesión— no se toca (su token se revoca por su propia vía).

No se usa `config('auth.defaults.guard')`: `Auth::shouldUse()` lo reescribe con el guard de la ruta.

## TDD

`tests/Feature/CorteDeSesionesPorGuardTest.php` (nuevo, los siete casos literales del plan, con el
guard REAL de Sanctum y no uno simulado):

- **Rojo**: 5 de los 7 casos fallaban con `BadMethodCallException: Illuminate\Auth\RequestGuard::logout
  does not exist` (los que el plan predice: 1, 2, 3, 4 y 5); pasaban el 6 y el 7, que son el
  comportamiento de siempre.
- **Verde**: 7/7 tras el cambio.

`tests/Feature/DocumentacionTest.php`: la comprobación «la versión más nueva va inmediatamente debajo
de `## [Sin publicar]`, que queda vacío» pasa del test de la 1.25.1 al test nuevo de la 1.25.2, con la
misma regla que se usó al publicar la 1.25.1 (commit `84b4fc5`).

## Verificaciones (`.superpowers/minimax/corte-por-guard/verificacion.txt`)

| Verificación | Resultado |
|---|---|
| Rojo del test nuevo | exit 2 (5 fallos, 2 verdes) |
| Rojo de `DocumentacionTest` | exit 1 (falta la sección 1.25.2) |
| Verde de `DocumentacionTest` | exit 0 (17 tests) |
| Verde del test nuevo + `CerrarSesionesRevocadasTest` + `MfaTokensPersonalesTest` | exit 0 (23 tests) |
| `make check` (pint + PHPStan nivel 8 + suite) | exit 0 — pint `passed`, `[OK] No errors`, **577 tests / 2781 assertions** |
| Árbol de trabajo limpio | exit 0 |
| `red-team-fuzzer --base origin/develop .` | exit 0 — 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep --base origin/develop .` | exit 0 — 0 ALTO, 0 MEDIO, 0 BAJO |

Compuerta de entrega (`comprobar-entrega.sh`): salida 0, sin motivos.

## Desviación acotada del plan

El fragmento de `guardsDeSesion()` usa `app('auth')->guard(...)` en vez de la fachada `Auth::guard(...)`.
Motivo: Larastan resuelve la fachada con el guard **configurado** por omisión (`SessionGuard`) y da por
hecho que `instanceof StatefulGuard` es siempre cierto — pero ese es justo el guard que
`Auth::shouldUse()` cambia en runtime, que es el bug que se corrige. El manager devuelve el contrato
`Guard`, que sí puede ser un guard de petición. Comportamiento idéntico en runtime; el plan autorizaba
un ajuste de tipos en ese fragmento si PHPStan nivel 8 lo pedía. El resto del fragmento es literal.

## Revisión

Codex (primer arquitecto de la cadena de la sesión MiniMax): **VEREDICTO: APROBADO**, sin ítems de
CAMBIOS (`revision-1.md`). Sin hallazgos de inyección, IDOR, SSRF, secretos ni cambios fuera de alcance.

Nota: la lista de zonas sensibles del script busca `(^|/)app/Http/Middleware/`, y este paquete tiene el
middleware en `src/Http/Middleware/`, así que la revisión no quedó marcada como provisional aunque el
cambio toque auth. Sin publicación de por medio (push/PR/merge están fuera de alcance), la compuerta
no bloquea nada.

## Fuera de alcance

`git push`, PR, merge y etiqueta `v1.25.2`; los sistemas que consumen el paquete.
