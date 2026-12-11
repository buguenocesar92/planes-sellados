# Auditoría de `tevkert/queue-prefork` v1.2.0 (para seguridad-graneros y ferias-api-graneros)

27 de noviembre de 2026, carril queue-prefork (devsecops). Esta auditoría es solo lectura más pruebas en contenedores
de prueba del Xeon. Nada entró en producción: esa decisión es de César.

**Paquete auditado:** github.com/tevkert/queue-prefork, tag `v1.2.0`, commit
`9178f8468a483f512728860e00082ac0cf580d8d`. Al instalarlo, Composer descargó exactamente ese commit
(`source.reference` y `dist.reference` en `composer.lock`), y `diff -r` de `src/` y `bin/` contra el clon auditado
no muestra diferencias.

## Resumen

**Apto con condiciones, solo para Horizon (seguridad-graneros). No apto para `queue:work` en nuestras imágenes
(ferias-api-graneros).**
- **El problema de `queue:work`:** nuestras imágenes usan PHP ZTS (FrankenPHP), y ahí el paquete no logra forkear
  y cae a stock. No es un riesgo de seguridad, pero no ahorra nada y deja un proceso ocioso.
- **El riesgo de suministro es real:**
  - el mantenedor es una cuenta nueva y anónima;
  - las 100 estrellas son de un repositorio que tiene un mes.
- **Condiciones:**
  - versión fijada al commit auditado;
  - interruptor apagado por defecto;
  - cada subida de versión exige una auditoría nueva (la exige un test).

## Qué ejecuta

- **Autoload `files` → `src/hook.php`.** Corre en todo proceso que cargue Composer, pero sale de inmediato si
  `PHP_SAPI !== 'cli'` (`hook.php:11-13`).
  - No toca el servidor web (Octane/FrankenPHP) ni Reverb.
  - En CLI actúa solo cuando el comando es `queue:work` u `horizon`, o cuando `HP_ROLE=probe`. Si algo falla,
    sigue en stock (`try/catch Throwable`).
- **Service provider** (package discovery). Registra los comandos `queue-prefork:doctor`, `status`, `switch` y
  `retire`, y algunos bindings de Horizon solo para `artisan horizon`. Sustituye clases internas de Horizon
  (`AddSupervisor`, `SupervisorFactory`, `Supervisor`, `ProcessPool`), pero solo después de comprobar por
  reflexión que coinciden con Horizon 5.23–5.52 (`src/Horizon/Compatibility.php`). Nosotros usamos 5.50.1.
- **Template.** Es un proceso PHP propio, lanzado con `proc_open` + `setsid`, que NO carga la app: usa un autoloader
  propio solo para `Tevkert\QueuePrefork\`. Fuerza `opcache.enable_cli=1`, `validate_timestamps=1`, JIT apagado y
  `auto_prepend_file=` vacío.
- **Instalación.** El paquete no tiene scripts de Composer ni plugin. Los únicos `scripts` de su `composer.json` son
  de test.

## Fork, conexiones y señales

- **No hereda estado de la app.** El fork ocurre antes de bootear Laravel: cada worker hace `require artisan`
  después del fork (`bin/template.php:28`). Por eso no se comparten conexiones MariaDB ni Redis, ni singletons, ni
  semillas aleatorias.
  - Lo verificamos en vivo: un job en un worker forkeado tuvo su propio `CONNECTION_ID()`.
  - Lo blinda el test `tests/Feature/QueuePrefork/HorizonPreforkProcesaJobsTest.php`: conexión propia y reconexión
    DB/Redis dentro del worker.
- **Threads.** Antes del primer fork el template revisa `/proc/self/status` y `/proc/self/task` y se rechaza si hay
  threads extra (`Audit.php:86-117`). No lo apagamos (`QUEUE_PREFORK_THREAD_AUDIT` queda en su valor por defecto,
  `true`).
- **Señales.**
  - El pid que arrancó supervisord o docker-init conserva las señales y el código de salida.
  - `horizon:terminate`, `pause` y `continue` siguen funcionando, y el healthcheck `pgrep -f 'artisan horizon$'`
    sigue valiendo: el maestro mantiene su línea de comandos.
  - Si Horizon es PID 1, el paquete corre stock. En nuestros servicios no lo es: `worker` usa supervisord y
    `worker-lento` tiene `init: true`. Lo blinda un test.
- **Shell.** El stub (`bin/stub.sh`) usa `escapeshellarg` para el argv y lee desde un directorio 0700. Los `eval` que
  usa solo reciben constantes o enteros. Los `shell_exec` usan el pid casteado a `(int)`. No encontramos inyección.

## Red y sistema de archivos

- **Red:** sin HTTP, curl, `fsockopen` ni telemetría. Solo sockets unix locales y el Redis que Horizon ya usa
  (snapshot `prefork:snapshot:*`, que solo guarda pids, estados y estadísticas de opcache).
- **Lecturas:**
  - El `.env`, pero solo para las claves `QUEUE_PREFORK_*` y `APP_CONFIG_CACHE` (`EarlyConfig`/`DotEnv`). No
    encontramos ninguna ruta que registre valores.
  - `bootstrap/cache/config.php`, que carga igual que Laravel.
  - `/proc`.
- **Escrituras:**
  - Directorio runtime `/tmp/qp-<uid>` o `hp-<uid>-<id>`, con modo 0700 que el paquete re-verifica en cada uso.
  - `storage/logs/queue-prefork-*.log`, solo en modo `queue:work` sin FFI.
  - `storage/framework/queue-prefork.off*`, solo si alguien usa `queue-prefork:switch`.
- **Hallazgos bajos, aceptados:**
  - **B-1.** El campo `prepend` del mensaje se incluye con `require` sin validar (`WorkerContext.php:174`). Para
    abusarlo hace falta ya ejecutar código como el mismo uid dentro del contenedor, así que no escala privilegios.
  - **B-2.** El log compartido de `queue:work` usa la umask del proceso. No aplica a Horizon.
  - **B-3.** Los errores de parseo incluyen el argv completo. Nuestros comandos no llevan secretos en argv.

## Compatibilidad medida

| Repo | Worker | PHP | Resultado |
|---|---|---|---|
| seguridad-graneros | Horizon 5.50.1 | 8.5.12 ZTS, pcntl, posix, opcache, sin FFI | El doctor dice «prefork». Contenedor de prueba con el entorno `local` (6 supervisores y 7 workers): stock 892 MiB (al límite de 896 MiB), prefork 221 MiB. |
| ferias-api-graneros | 2× `queue:work` | 8.5.12 ZTS | **Cae a stock.** Sin FFI: «stub could not run». Con FFI instalado en una imagen de prueba: «peer pid mismatch». |

**Por qué cae a stock con ZTS:**
- **Causa:** `Support/Fd::number()` calcula el número de descriptor con `stat("/proc/self/fd/N")`. En PHP ZTS, el
  virtual CWD de TSRM resuelve el enlace mágico `socket:[…]` como texto, y `stat` devuelve false.
- **Reproducción:** con PHP NTS 8.4 del host, `stat` devuelve true. Con la imagen ZTS, devuelve false, aunque
  `lstat` y `readlink` sí funcionan.
- **Consecuencia:** ferias no integra el paquete, y el mismo motivo aplica a hefesto-portal.
- **Arreglo posible upstream** (sin reportar; lo decide César): usar `fopen('php://fd/N')` + `fstat`.

## Mantenedor, actividad y suministro

- **Autor:** «Ando Hakobyan», cuenta de GitHub `tevkert`, de tipo usuario.
  - Cuenta creada el 2026-10-04: 0 seguidores y 1 repositorio público, que es este.
  - Los commits no están firmados (`%G? = N`).
- **Repositorio:** creado el 2026-10-28; último push el 2026-11-20.
  - 36 commits: 31 del autor y 5 de otros tres contribuyentes.
  - 100 estrellas, 9 forks y 0 issues abiertos.
- **Riesgo:** 100 estrellas en un mes, para una cuenta sin historial, puede ser inflado de estrellas. El código es
  coherente y tiene tests y documentación extensos, pero el riesgo de una versión futura maliciosa es real.
- **Mitigación:**
  - restricción `^1.2` con lock fijado al commit auditado;
  - `tests/Unit/QueuePreforkFijadoTest.php` falla si cambia el commit, así que cualquier subida obliga a auditar de
    nuevo;
  - Dependabot y cve-autofix no deben subirlo sin revisión.

## Licencia (Ley 17.336)

- **Licencia:** MIT, «Copyright (c) 2026 Ando Hakobyan».
- **Uso permitido:** comercial, modificación y distribución, siempre que se conserve el aviso de copyright y de
  licencia. Ese aviso viaja en `vendor/tevkert/queue-prefork/LICENSE` dentro de la imagen.
- **Sin cesión de derechos:** el paquete no transfiere derechos sobre el código municipal y no impone copyleft.
- **Conclusión:** compatible con la Ley 17.336 conservando el aviso.

## `composer audit`

`composer audit --locked` sobre el lock de la rama `feature/queue-prefork` de seguridad-graneros: «No security
vulnerability advisories found». Que no aparezcan avisos no prueba que el paquete no tenga vulnerabilidades.

## Condiciones de entrada (de dev-49 y de esta auditoría)

1. `QUEUE_PREFORK` queda **apagado por defecto**: si la variable no existe, el worker arranca exactamente como hoy.
   Lo prueba un test.
2. La versión queda fijada al commit auditado, con un test que la vigila.
3. `QUEUE_PREFORK_QUEUE_WORK=false`, por ZTS.
4. **Se habilita en producción solo si César lo decide:** `QUEUE_PREFORK=true` en el `.env` del VPS, luego
   `config:cache` y reiniciar el worker. Antes de habilitarlo hay que correr `queue-prefork:doctor` y medir con
   `queue-prefork:status`.
