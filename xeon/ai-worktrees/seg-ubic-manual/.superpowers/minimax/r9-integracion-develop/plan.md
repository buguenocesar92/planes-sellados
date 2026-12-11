# r9-integracion-develop — los dos rojos de #374 tras fusionar develop

Rama `feature/queue-prefork` @ `3f98ca06` (merge de develop). Sin push.

## Diagnóstico

Job 141402289694 (run 46275253800), Pint + Pest: `2 failed, 8917 passed`. Los dos son de integración (reglas que trajo develop vs. código de R9):

1. `tests/Feature/ReintentosDeLaColaTest.php:158`: `App\Notifications\Seguridad\SegundoFactorRestablecido: $tries debe ser un entero de 3 o más`. La notificación (`app/Notifications/Seguridad/SegundoFactorRestablecido.php:30`) es `ShouldQueue` y no declara `tries`, `backoff` ni `timeout`. El patrón del repo está en `app/Notifications/Auth/BienvenidaUsuarioNotification.php:14-23` (correo: `tries = 4`, `backoff = [30, 120, 600]`, `timeout = 60`, con su comentario).
2. `tests/Feature/DocumentacionAlDiaTest.php:307`: «El README declara 6943 pruebas y la suite ya tiene 7049». `README.md:54` dice `6943+`.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: dos propiedades y un número.

## Tarea 1 — Política de reintentos de `SegundoFactorRestablecido`

Agregar, copiando el patrón y el comentario de `BienvenidaUsuarioNotification.php:14-23`, `public int $tries = 4;`, `/** @var list<int> */ public array $backoff = [30, 120, 600];` y `public int $timeout = 60;` a la clase, antes del `ASUNTO` o junto a las otras propiedades. Nada más cambia.

Verificación (desde la raíz del worktree):
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh r9-integracion-develop 1 --rojo '~/bin/carga-segura seg-r9i-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seguridad-graneros-queue-prefork tests/Feature/ReintentosDeLaColaTest.php'` ANTES del cambio (rojo).
- Después, el mismo comando sin `--rojo` (verde).
Commit: `fix(mfa): el correo de segundo factor restablecido reintenta como los demás correos`.

## Tarea 2 — El README declara el número real de pruebas

`README.md:54`: cambiar `6943+` por el número que reporta el propio test (`7049`, o el que dé la suite si ya cambió: tiene que quedar ≤ real y ≥ real − 100).

Verificación: `verificar.sh r9-integracion-develop 2 '~/bin/carga-segura seg-r9i-doc -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seguridad-graneros-queue-prefork tests/Feature/DocumentacionAlDiaTest.php'`.
Commit: `docs: el README declara el número actual de pruebas`.

## Verificación final

`verificar.sh r9-integracion-develop final` con la suite completa (`~/bin/carga-segura seg-r9i-suite -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seguridad-graneros-queue-prefork`), `~/bin/carga-segura seg-r9i-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G`, `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`.

## Fuera de alcance

Cualquier otro archivo; el test de reintentos y el de documentación no se tocan. Push, PR, merge.

## Crítica del plan

Plan mecánico de dos líneas; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
