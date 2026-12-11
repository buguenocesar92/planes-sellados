# Plan seg-candados-diarios — candados de las tareas diarias y horarias del planificador

Rama: `feature/claude-seg-candados-diarios-20261127` (desde `origin/release/claude-r6-20261127`).
Worktree: `/home/cesar/ai-worktrees/seg-candados-diarios`. Solo local: sin push, sin `gh`.

## Diagnóstico

- `routes/console.php` deja 19 tareas diarias u horarias con `->withoutOverlapping()` a secas, que en Laravel es
  `expiresAt = 1440` minutos:
  - diarias: `backup:clean` (:18-22, 01:00), `backup:run` (:24-28, 01:30), `backup:monitor` (:52-56, 08:30),
    `vehiculos:purgar-rastro` (:67-71), `avisos:purgar` (:86-90), `novedades:purgar` (:101-105),
    `sanctum:prune-expired` (:125-129), `activitylog:clean --force` (:140-144), `lecturas:purgar` (:164-168),
    `terreno:purgar-telefonos` (:184-188), `queue:prune-failed` (:199-203), `incidentes:anonimizar-denunciantes`
    (:215-219), `vecino:purgar` (:229-233), `activitylog:clean vecino` (:245-249), los tres `model:prune`
    (:381-385, :401-405, :413-417) y `reportes:diario-jefatura` (:429-434);
  - horaria: `turnos:cerrar-vencidos` (:112-116). Para ella el candado de 1.440 min es peor: un huérfano la salta
    24 corridas seguidas.
- Laravel suelta el candado al terminar y ante SIGTERM, pero no si al proceso lo matan sin aviso (memoria
  agotada, SIGKILL). Con 1.440 min, el huérfano de `backup:run` de las 01:30 vence a las 01:30 del día siguiente,
  en el mismo minuto en que el planificador decide si corre: el respaldo de esa noche puede saltarse en silencio.
  `schedule:clear-cache` (docker/supervisord.conf) solo lo cubre si el contenedor reinicia.
- `tests/Feature/CandadosDelPlanificadorTest.php` (:50-110) solo ata las tareas de ≤ 5 min; nada impide que una
  tarea programada tenga vencimiento ≥ su intervalo.
- Duraciones (para fijar cada N): las purgas borran por lotes (`PurgarRastroVehiculos.php:46-57`, lotes de 2.000);
  la base de producción pesa unos cientos de MB (la tabla más grande, historial de salud, llegó a 129 MB,
  `docs/DESPLIEGUE.md:2693`); el techo del vigilante es `MaximumStorageInMegabytes => 5000` (`config/backup.php:337`)
  para todos los respaldos guardados; `BACKUP_DISKS` admite un disco externo (`config/backup.php:16-23`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es fijar un argumento numérico en 19 llamadas existentes y
  atarlo con un test; no hay estructura nueva que introducir.

## Tarea 1 — test de aceptación en rojo y vencimientos por tarea

Archivos: `tests/Feature/CandadosDelPlanificadorTest.php`, `routes/console.php`.

1. Copiar **tal cual** `.superpowers/minimax/seg-candados-diarios/CandadosDelPlanificadorTest.php` sobre
   `tests/Feature/CandadosDelPlanificadorTest.php` (agrega dos tests: «ninguna tarea diaria u horaria guarda su
   candado tanto como su intervalo» y «cada tarea diaria u horaria trae el vencimiento que se decidio para ella»; los tres
   tests previos quedan idénticos). No modificar el test después.
2. Registrar el rojo:
   `bash $S/verificar.sh seg-candados-diarios 1 --rojo 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-candados-diarios --compact tests/Feature/CandadosDelPlanificadorTest.php'`
   Esperado: los dos tests nuevos fallan (1.440 ≥ intervalo), los tres previos pasan.
3. En `routes/console.php`, cambiar `->withoutOverlapping()` por `->withoutOverlapping(N)` en las 19 tareas, con
   exactamente estos N (por `monitorName`):

   | monitorName | N |
   |---|---|
   | respaldo-de-la-base | 360 |
   | respaldo-limpieza | 60 |
   | respaldo-vigilante | 30 |
   | reporte-diario-jefatura | 30 |
   | cierre-de-turnos-vencidos | 30 |
   | todas las demás (purga-*, anonimizacion-de-denunciantes, vecino-podar-registro-avisos) | 60 |

   Cada cambio lleva un comentario corto en español en el estilo de las tareas frecuentes del mismo archivo
   (`// El candado vence en N minutos, no en 24 h: …`) que diga por qué N es mayor que lo que tarda y menor que el
   intervalo. Para `backup:run` el comentario incluye la estimación por tamaño (base de cientos de MB; peor caso
   5.000 MB: volcado ≈ 9 min, ZIP ≈ 9 min, copia externa a 2 MB/s ≈ 42 min, < 1,5 h; 6 h vencen a las 07:30, antes
   del vigilante de las 08:30). Para las purgas basta un comentario común razonado una vez y una referencia breve en
   las demás («mismo motivo que …»), sin repetir párrafos. No tocar horarios, `monitorName`, `graceTimeInMinutes`
   ni ninguna otra línea.
4. Verde:
   `bash $S/verificar.sh seg-candados-diarios 1 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-candados-diarios --compact tests/Feature/CandadosDelPlanificadorTest.php tests/Feature/TareasVigiladasTest.php tests/Feature/Vecino/PurgaDelVecinoTest.php tests/Feature/AlertasTecnicas/AvisadorTest.php'`
   Esperado: exit 0.
5. Pint:
   `bash $S/verificar.sh seg-candados-diarios 1 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock docker run --rm -u "$(id -u):$(id -g)" -v /home/cesar/ai-worktrees/seg-candados-diarios:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app ./vendor/bin/pint --test routes/console.php tests/Feature/CandadosDelPlanificadorTest.php'`
   Esperado: exit 0.
6. Commit: `git commit --only -- routes/console.php tests/Feature/CandadosDelPlanificadorTest.php` con mensaje en
   español (p. ej. `fix(planificador): candados de las tareas diarias y horarias vencen antes de su corrida siguiente`).

Criterios de aceptación:
- Los 5 tests de `CandadosDelPlanificadorTest.php` en verde; el archivo es idéntico al de `.superpowers/`.
- Ninguna tarea de `routes/console.php` queda con `->withoutOverlapping()` sin argumento
  (`grep -c -- '->withoutOverlapping()' routes/console.php` = 0). Los comentarios que mencionan
  `withoutOverlapping()` (p. ej. el de `avisos:sin-senal`/`avisos:escalar`) quedan como estaban: si se tocaron,
  revertirlos.
- Diff de `routes/console.php` limitado a los argumentos de `withoutOverlapping` y sus comentarios.

## Tarea 2 — CHANGELOG

Archivo: `CHANGELOG.md`.

1. Bajo `## [Sin publicar]` → `### Corregido`, ampliar la viñeta existente «**Un contenedor que muere a media
   corrida ya no deja al planificador saltándose tareas un día entero.**» (no crear otra): agregar que ahora también
   las tareas diarias y la horaria sueltan su candado antes de su corrida siguiente (respaldo 6 h, purgas y podas
   1 h, vigilante, reporte y cierre de turnos 30 min), y que el test impide que cualquier tarea programada tenga un
   vencimiento igual o mayor que su intervalo. Mantener «**Al desplegar:** nada.» si no está, agregarlo.
2. Verificar:
   `bash $S/verificar.sh seg-candados-diarios 2 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-candados-diarios --compact tests/Feature/DocumentacionAlDiaTest.php'`
   Esperado: exit 0.
3. Commit: `git commit --only -- CHANGELOG.md`.

## Verificación final

- `bash $S/verificar.sh seg-candados-diarios final 'red-team-fuzzer .'`
- `bash $S/verificar.sh seg-candados-diarios final 'universal-pattern-detector --with-semgrep .'`
- Todo commiteado (`git status --short` sin cambios fuera de `.superpowers/` y `vendor/`).

## Cambio respecto de v1 (bloqueo de la ronda 1)

La v1 exigía «vencimiento < intervalo» a TODAS las tareas, incluidas las frecuentes. Es imposible para las de cada
minuto (el vencimiento se cuenta en minutos enteros, mínimo 1) y contradice los números ya decididos (2 y 3) de las
frecuentes. El test de aceptación v2 aplica esa regla solo a las tareas de intervalo > 5 min; las frecuentes siguen
atadas por los dos tests previos (≤ 10 min y lista cerrada). Recopiar el test desde `.superpowers/` (cambió).
El trabajo de la ronda 1 en `routes/console.php` se conserva; `bloqueo.md` queda resuelto por esta versión.

## Fuera de alcance

- Las tareas frecuentes (≤ 5 min) y sus vencimientos ya decididos (2/3/4).
- Horarios, `graceTimeInMinutes`, `monitorName`, `docker/supervisord.conf`, `schedule:clear-cache`.
- `onOneServer`, el driver de cache del mutex, PHPStan del proyecto completo, push, `gh`.
- Cualquier archivo fuera de `routes/console.php`, `tests/Feature/CandadosDelPlanificadorTest.php` y `CHANGELOG.md`.

PLAN_LISTO
