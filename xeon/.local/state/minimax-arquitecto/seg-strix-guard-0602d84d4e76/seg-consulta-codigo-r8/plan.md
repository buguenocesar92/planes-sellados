# seg-consulta-codigo-r8 — el corte del canje es un ajuste del panel, no una variable de entorno

Worktree `/home/cesar/ai-worktrees/seg-consulta-codigo`, rama `feature/consulta-por-codigo` (PR #403), base = HEAD actual. Sin push: lo hace el arquitecto. Pedido de dev-ec en nombre de César (30-nov).

## Diagnóstico

- Hoy el corte del canje sale de `config('consulta.canje.corte')` (`config/consulta.php:18`), que a su vez lee `env('CONSULTA_CANJE_CORTE')`, y lo consume `app/Support/Publico/CanjeDeCodigo.php:43`.
- Para fijarlo, César tiene que correr `sops set` justo al desplegar. Es fácil olvidarlo y nadie más puede hacerlo. Además no es un secreto.
- **Decisión:** que el corte sea un **ajuste del panel** («Interruptores del sistema», `app/Filament/Pages/InterruptoresDelSistema.php`). El molde es `app/Support/Publico/TelefonoDeEmergencia.php`, con tabla `ajustes`, caché, validación al guardar y al leer, y `Activity` del cambio.
- **Valor inicial:** la migración guarda **una vez**, al migrar, la fecha del despliegue **+ 1 día** (America/Santiago, a las 00:00 de ese día). Si la fila ya existe, no la pisa: es idempotente.
- Un administrador lo puede cambiar desde el panel, y el cambio queda auditado.
- **Cierre ante valores inválidos:** se mantiene la regla de la ronda 3, es decir, el canje se cierra ante un valor ilegible. Ahora la fila nace en la migración, así que el caso «sin valor» solo ocurre si alguien la borra a mano.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: se reutiliza el molde de `TelefonoDeEmergencia`.

## Tarea 1 — Ajuste «corte del canje»

1. **Tests primero (rojo, Pest):**
   - **(a1)** Tras migrar sobre una base vacía, existe la fila `ajustes` con la clave `consulta.canje.corte` y la fecha `hoy + 1 día`. Usar `travelTo` para fijar «hoy».
   - **(a2)** Correr de nuevo la migración (`down`/`up` o el método idempotente) no cambia una fecha ya guardada.
   - **(a3)** `CanjeDeCodigo::activo()` lee el ajuste, no la variable de entorno. Con la fecha de mañana el canje queda cerrado hoy y abierto mañana. Pasados 90 días desde el corte, se cierra.
   - **(a4)** Desde el panel, un administrador cambia la fecha:
     - queda una `Activity` con valor anterior y nuevo y su autor;
     - una fecha inválida se rechaza con un mensaje claro;
     - un rol sin permiso no puede cambiarla. Seguir el permiso con que `InterruptoresDelSistema` protege el teléfono.
   - **(a5)** La regla de cierre sigue vigente: con un valor ilegible en la fila (escrito a mano), `activo()` devuelve false y `GET /consultar` responde 200.
2. **Implementación:**
   - clase `app/Support/Publico/CorteDelCanje.php` con el molde de `TelefonoDeEmergencia`: `fecha()`, `guardar()` con auditoría, caché y validación;
   - migración de datos que inserta el valor inicial si no existe;
   - campo en `InterruptoresDelSistema` junto al teléfono, con un texto de ayuda de qué hace y por qué;
   - `CanjeDeCodigo` usa `CorteDelCanje`;
   - **quitar** `CONSULTA_CANJE_CORTE` de `config/consulta.php` y de `.env.example`. Si algún test o documento lo nombra, actualizarlo.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo-r8 1 [--rojo] '~/bin/carga-segura seg-concod-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/Publico tests/Feature/Interruptores tests/Feature/DocumentacionAlDiaTest.php'`. Si los tests de Interruptores viven en otra carpeta, buscarla con `grep -rln InterruptoresDelSistema tests`.

Commit: `feat(consulta): el corte del canje es un ajuste auditado del panel, fijado al migrar en el día siguiente`.

## Tarea 2 — Docs

En `docs/DESPLIEGUE.md` y `CHANGELOG.md`, reemplazar el paso «fijar `CONSULTA_CANJE_CORTE`» por esto: el corte se fija solo al migrar (despliegue + 1 día), se ajusta desde Interruptores del sistema y cada cambio queda auditado.

Verificación: `verificar.sh seg-consulta-codigo-r8 2 '! grep -rn "CONSULTA_CANJE_CORTE" config .env.example docs CHANGELOG.md app'`.

Commit: `docs(consulta): el corte del canje ya no es una variable de entorno`.

## Verificación final

- `verificar.sh seg-consulta-codigo-r8 final '<el Pest de la Tarea 1>'`
- `verificar.sh seg-consulta-codigo-r8 final '~/bin/carga-segura seg-concod-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-consulta-codigo-r8 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. Una corrida en rojo se registra **solo** con `--rojo`.

## Fuera de alcance

Cambiar la regla de 90 días, el canje en sí, push, PR y merge.

## Crítica del plan

Ajuste acotado pedido por César; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
