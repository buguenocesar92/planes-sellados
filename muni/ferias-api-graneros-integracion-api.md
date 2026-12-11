# ferias-api-graneros — integración de la API (10-nov-2026)

Rama `release/claude-ferias-api-20261110`, base del plan `072d74d`. Worktree
`~/Dev/muni/.worktrees/api-integracion-20261110`. Plan sellado:
`.superpowers/minimax/integracion-api/plan.md` (v1 → v4). **Estado: el bloqueo de la v3 quedó
resuelto por el arquitecto** (opción A: se conservan los hunks de despliegue) y la v4 —fusionar
la punta actual de `main`— está construida, verificada y commiteada. Falta la revisión final.

## Qué resuelve

Una sola rama de publicación con las ramas de la API que estaban separadas, más los defectos que
la revisión encontró al integrarlas:

- **El número de inscripción es único por feria.** Índice `numeroIndex/{número}` en el mismo
  commit que la confirmación, reintento con otro número cuando el sorteado ya es de otra
  inscripción, comando de relleno del índice y configuración de cola consolidada en
  `config/queue.php`.
- **El aviso del comprobante y del voucher se toma con una reserva atómica.** La idempotencia
  era preguntar «¿este envío ya salió?» (una lectura) y después mandar: entre uno y otro cabe
  otro worker, que pregunta lo mismo, ve lo mismo y manda el correo también. Ahora el aviso toma
  la fila con un `UPDATE` condicional (`voucher_envios.reservado_en`), y de dos workers que
  llegan a la vez solo uno lo consigue. La reserva tiene plazo (el mismo `retry_after` de la
  cola): si el worker se muere antes de mandar, otro la puede tomar.
- **La promoción desde la lista de espera vuelve al contrato.** Se había quitado porque no
  pasaba por el contador del cupo; la revisión la pidió de vuelta y quedó con sus ocho pruebas.
- **La confirmación lleva número, índice de RUT y cita de pago en un solo commit.** Es lo que
  exigía la v4 tras el merge con `main`: la rama traía el número único con su reintento, `main`
  traía el cerrojo de citas con su precondición, y ninguna de las dos se pierde.

## Qué cambió

| Tarea | Qué hizo |
|---|---|
| Plan v1 · 1 | Quita el `use RuntimeException;` sin namespace: en paralelo PHPUnit lo convertía en ErrorException y la suite no arrancaba. |
| Plan v1 · 2 | Merge de `bugfix/claude-api-unicidad-20261110`. Dos conflictos resueltos guardando las dos intenciones: la comprobación del número ocupado (api-unicidad) con el `tokenHash` de la confirmación (correo robusto), y el reintento con otro número con el 503 de «intenta más tarde» (correo robusto). |
| Plan v1 · 3 | Reserva atómica del envío (columna `reservado_en`, plazo, y el correo sale igual si el registro no responde). |
| Plan v2 · 1 | La prueba de la reserva pasa a ser concurrencia de verdad: dos procesos con `pcntl_fork()`, dos conexiones y una barrera común. |
| Plan v2 · 2 | Restaura `promoverDeListaEspera` (contrato, REST y doble) desde `56e955c`, sin tocar la unicidad de números. |
| Plan v3 · 3 | Las verificaciones, sin warnings: el worktree ya tiene `.env` (lo crea `tools/dev/test-aislado.sh`, vacío y en `.gitignore`). |
| Plan v3 · 4 | **Anulada por el arquitecto**: la opción A deja los hunks de despliegue, y `ColaConfiguracionTest`/`ArgumentosOctaneTest` los vigilan. |
| Plan v4 · 1 | Merge de `origin/main` conservando las dos garantías (número único y cerrojo de citas). Merge `657a151` (cupo de citas de `main`) y `b0f59a4` (`main` otra vez, con el panel que corrige el correo sin contacto). |
| Plan v4 · 2 | El despliegue queda conservado y vigilado: no se toca `docker-compose.prod.yml` ni `docker/supervisord.conf`. |

Commits: `5d245db`, `d62cc6f` (merge), `d4df2bf`, `3daac4c`, `8eba6ac`, `df4c410`, `072d74d`,
`657a151` (merge), `b0f59a4` (merge).

## Verificaciones

Con `verificar.sh` y el entorno de esta máquina (PHP 8.5.12 del host, MariaDB propia, `APP_KEY`
efímera), todo con salida 0: `pest --fail-on-warning` (suite entera: 20 omitidas, 3426 en verde),
`phpstan analyse --memory-limit=2G`, `pint --test`, `red-team-fuzzer .` (0 ALTO) y
`universal-pattern-detector --with-semgrep .` (0 ALTO). La compuerta de entrega del arquitecto da
0: sin motivos.

## Lo que decide el arquitecto

1. **La revisión final de la v4** y, después, el push, el PR, el merge y el despliegue: los hace
   el arquitecto.
2. **Dos defectos ya anotados que no entran en este plan**: `RegistroDeEnvios::marcarFallido()`
   puede pisar una fila «enviado» (el panel ofrecería reenviar un correo ya recibido), y el
   recordatorio previo decide con una lectura antes de mandar, en su propia tabla.
