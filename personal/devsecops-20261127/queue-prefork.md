# Carril queue-prefork (Fase 4), 2026-11-27, xeon-x99

Estado: **seguridad-graneros APROBADO en local (revisión 2, Opus) y sin push.** ferias-api-graneros y hefesto-portal: NO se integra (incompatibilidad con ZTS). Nada de push, PR ni CI, por orden de César/dev-49.

## 1. Auditoría de `tevkert/queue-prefork`

- **Fuente:** github.com/tevkert/queue-prefork, tag v1.2.0, commit `9178f8468a483f512728860e00082ac0cf580d8d`.
  Licencia MIT, creado el 2026-10-28, 100 estrellas, 36 commits, un solo autor, ~11,5 k líneas en `src/`.
- **Método:** leí el README, `Support/RuntimeDir`, `Support/Identity`, `Support/Fd` y `Handoff` (stub y modo
  shared-log). Un subagente auditor revisó `hook.php`, `Template`, `WorkServer`, `WorkerContext`, `CommandLine`,
  `stub.sh`, `EarlyConfig`/`DotEnv` y `Native`. No ejecutamos nada del clon. El paquete que instala composer es
  idéntico byte a byte (`diff -r` sobre `src/` y `bin/`) al commit auditado.
- **Hallazgos:**
  - Sin telemetría ni llamadas de red: solo usa sockets unix y el Redis de Horizon.
  - No trae scripts ni plugin de composer, y no tiene código ofuscado.
  - `hook.php` sale de inmediato si `PHP_SAPI !== 'cli'`, así que no toca Octane ni FrankenPHP web.
- **Riesgo clásico del fork (conexiones DB/Redis compartidas):** no aplica por diseño. El template nunca carga la
  app, y cada worker hace `require artisan` después del fork (`bin/template.php:28`). Así, cada worker abre sus
  propias conexiones. Lo verificamos en vivo: un job en un worker preforkeado obtuvo su propio `CONNECTION_ID()`,
  y la tarea 3 del plan lo blinda con un test.
- **Validación del solicitante:**
  - El directorio runtime es 0700 por euid. Se rechaza si es un symlink, si tiene otro dueño o si tiene otro modo.
  - Sin FFI, el solicitante demuestra el control del pid con un token abierto en `/proc/<pid>/fd`.
  - argv, entorno y cwd se leen de `/proc` del pid ya probado. Además se exige el mismo binario PHP, cgroup y
    namespaces, y que el script esté dentro de la release.
- **Riesgos bajos (aceptados):**
  - **B-1.** `prepend` llega en el mensaje del cliente sin validar (`WorkerContext.php:174`). Para explotarlo
    hace falta ya ejecutar código como el mismo uid dentro del contenedor, así que no escala privilegios.
  - **B-2.** En modo shared-log (sin FFI), la salida de los workers va a `storage/logs/queue-prefork-*.log` con
    la umask del proceso.
  - **B-3.** Los errores de `CommandLine` incluyen el argv completo. Por eso nunca hay que poner secretos en argv.
- **Veredicto:** apto con condiciones.

### Compatibilidad por repo (evidencia medida en el Xeon)

| Repo | Worker | PHP (imagen) | ¿Integrar? | Motivo |
|---|---|---|---|---|
| seguridad-graneros | Horizon 5.50.1 bajo supervisord | 8.5.12 ZTS, pcntl+posix+opcache, sin FFI | **Sí** | `queue-prefork:doctor` responde «Horizon: prefork, master forked from a host template». Un job se procesó en un worker forkeado con conexión propia. |
| ferias-api-graneros | 2× `queue:work` bajo supervisord | 8.5.12 ZTS, sin FFI | **No** | Incompatible: ver «ZTS» abajo. Probado también con FFI instalado: sigue fallando. |
| hefesto-portal | 2× `queue:work` (plantilla) | dunglas/frankenphp 8.5 ZTS. Imagen `hefesto-scaffold-app` comprobada: ZTS, el `stat` de `/proc` falla | **No** | La misma incompatibilidad. Recomendación más abajo. |

**ZTS rompe `queue:work` en v1.2.0.**
- **Síntomas:** sin FFI, el log muestra «stock: the stub script could not run». Con FFI, «the template refused
  (peer pid mismatch)». En los dos casos los workers corren stock y además queda un template ocioso (~20 MB PSS).
- **Causa raíz:** `Support/Fd::number()` obtiene el número de descriptor con `stat("/proc/self/fd/N")`. En PHP
  ZTS, el virtual CWD de TSRM resuelve el enlace mágico `socket:[…]` como si fuera texto, y `stat` devuelve false.
  Con `lstat` y `readlink` sí funciona.
- **Reproducción:** NTS (host PHP 8.4) devuelve `stat=true`; ZTS (imagen del worker y hefesto-scaffold) devuelve
  `stat=false`.
- **Alcance:** Horizon no pasa por esa ruta y funciona.
- **Arreglo upstream sugerido** (no publicado: decide César si se abre el issue): calcular el número de
  descriptor con `fopen("php://fd/N")` + `fstat`, o comparar con `lstat`+`readlink`, cuando `PHP_ZTS` es true.

## 2. RAM antes (docker stats, 3 muestras, workers reales del Xeon)

Muestras en `queue-prefork-ram-antes.txt` (12:18:30, 12:18:52 y 12:19:13):

| Worker | Muestra 1 | Muestra 2 | Muestra 3 |
|---|---:|---:|---:|
| ferias-api-graneros-app-worker | 140,4 MiB | 140,6 MiB | 140,6 MiB |
| seguridad-graneros-app-worker | 413,9 MiB | 415,3 MiB | 415,2 MiB |
| inventario-graneros-app-worker | 146,1 MiB | 145,5 MiB | 145,2 MiB |
| cas-graneros-app-worker | 141,1 MiB | 140,9 MiB | 141,7 MiB |

Fuera de alcance: inventario y cas (no se pidió integrarlos). El worker real de seguridad corre el checkout
principal, con una config más vieja (4 supervisores) y 19 h encendido con zram, así que no se puede comparar
directo con un contenedor recién creado.

## 3. RAM después: seguridad-graneros (contenedores de prueba `seg-prefork-test-*`)

No se recreó ningún contenedor de seguridad-graneros (condición de dev-49). El worker del Xeon monta el checkout
principal, que está en otra rama y lo usan otras sesiones. Por eso medí en contenedores aparte:
- **Configuración común:** imagen `seguridad-graneros-worker` (la misma del worker real), supervisord como PID 1,
  entorno `local` de Horizon (6 supervisores y 7 workers), MariaDB/Redis de prueba aislados y código de la rama.
- **Medición:** 90 s después de arrancar. Después de despachar 3 jobs de prueba, tomé 3 muestras cada 15 s.
- **Resultado:** ambos modos procesaron los 3 jobs (el log está en `queue-prefork-ram-despues.txt`).

| Worker | Modo | docker stats (3 muestras) | PSS de los PHP |
|---|---|---|---|
| seg-prefork-test-stock | rama con la config por defecto (sin `QUEUE_PREFORK`, o sea stock) | 945,9 / 946,1 / 946,1 MiB de 1 GiB | 946,5 MiB |
| seg-prefork-test-prefork | `QUEUE_PREFORK=true` | 221,1 / 221,8 / 220,8 MiB | 193,6 MiB |

**Ahorro:** −77 % (≈ 725 MiB).
- **Stock:** con la config de develop, el worker queda al borde de su `mem_limit`.
- **Prefork:** el status dice «Horizon: prefork, template 7 (hosts the master)».
- **Apagado por defecto, probado en vivo:** sin la variable, el doctor dice «Nothing running» y el worker arranca stock.
- **Sin cambios:** ferias, inventario y cas siguen con los valores de la sección 2.

## 4. Lo que quedó en seguridad-graneros (rama local `feature/queue-prefork`)

**Ubicación:** worktree `/home/cesar/ai-worktrees/seguridad-graneros-queue-prefork`, desde `origin/develop`
f63f2373. 13 archivos, +903 líneas.

**Commits:**

| Commit | Qué hace |
|---|---|
| a84649c0 | Instala tevkert/queue-prefork v1.2.0, fijado al commit auditado. El lock solo agrega ese paquete (`queue-prefork-lockdiff.sh`). |
| 6f7c23fd | Interruptores en `.env.example` y contratos de contenedor: Horizon no es PID 1, `worker-lento` tiene `init: true`. |
| 7221c95c | CHANGELOG y runbook en `docs/DESPLIEGUE.md`. |
| 7fe4f762 | Test de integración: Horizon real procesa jobs en workers nacidos del template, con conexión DB/Redis propia y reconexión. |
| 656340a2 | **Apagado por defecto** (condición de dev-49): `config/queue-prefork.php` con `enabled => env('QUEUE_PREFORK', false)` y `QUEUE_PREFORK=${QUEUE_PREFORK:-false}` en el worker de desarrollo y en `worker`/`worker-lento` de producción. Test `QueuePreforkApagadoPorDefectoTest`. |
| 2eeb87ff | Ajustes finos nombrados en `.env.example`. |

También queda `QUEUE_PREFORK_QUEUE_WORK=false`, por ZTS.

**Verificación** (todo con `verificar.sh`, en la imagen del worker, PHP 8.5 ZTS):
- **Tests nuevos:** en verde.
- **PHPStan nivel 8:** OK.
- **`red-team-fuzzer` y `universal-pattern-detector`:** 0 hallazgos.
- **Suite completa:** 8413 passed y 42 failed. Los 42 fallos son idénticos en `origin/develop` con el mismo runner:
  la imagen Alpine no trae bash, y son tests de workflow y CI (lista en `queue-prefork-fallos-base.txt`).
- **Línea base de develop:** la calculé corriendo esos 21 archivos en un worktree de develop. Las 103 fallas de
  Reverb de la primera corrida eran del runner (no tenía `REVERB_*`); las corregí ahí.

**Revisión:**
- Ronda 1: CAMBIOS por compuertas mecánicas. Había evidencia de una corrida de la suite interrumpida por el timeout
  del constructor.
- Archivé esa evidencia como `verificacion-ronda1-historial.txt` y re-corrí cada comando del plan desde cero.
- Ronda 2: **APROBADO** (Claude/Opus). Gemini quedó fuera por el veto en repos muni.

**Constructores:**
- opus: tareas 1–4.
- fable: tarea 5 y final. Lo cortó mi timeout de 2 h, no la cuota: la suite tarda ~65 min. El cierre de la
  verificación lo hice yo.

**Bloqueos resueltos:**
- Ronda 1: el worktree no tenía `.env`. El runner ahora monta `queue-prefork-envvacio` (solo un comentario) de solo
  lectura.
- El hook impidió que el constructor creara el `.env` y no lo esquivé.

## 5. Pendiente (espera CI o decisión de César)

- **Push y PR a develop:** esperan a que dev-49 libere el CI y avise que seguridad-graneros quedó en producción.
  Entonces hay que traer develop **por merge** (no rebase) y resolver `CHANGELOG.md` en «Sin publicar».
- **Fecha de integración:** dev-49 la dejó para R7.
- **Encenderlo en producción lo decide César:** `QUEUE_PREFORK=true` en el `.env` del VPS, luego `config:cache` y
  reiniciar el worker. Antes, `queue-prefork:doctor`. Auditoría para esa decisión:
  `~/Dev/reports/muni/queue-prefork-auditoria-20261127.md`. Riesgo de suministro: mantenedor nuevo y anónimo, y 100
  estrellas en 1 mes.
- **Issue upstream con el arreglo de ZTS:** sin abrir, a decisión de César. Si se arregla, ferias y hefesto-portal
  (y hefesto-scaffold, que es la base única de Hefesto y donde convendría estandarizarlo) podrían usarlo con
  `queue:work`. No toqué hefesto-scaffold.
- **Limpieza que el permiso del harness no me dejó hacer:**
  - worktrees vacíos `~/ai-worktrees/{ferias-api-graneros,hefesto-portal}-queue-prefork` con ramas
    `feature/queue-prefork` sin commits;
  - worktree de develop `~/ai-worktrees/seguridad-graneros-qp-base`;
  - copia de medición `~/ai-worktrees/seg-prefork-test-app`.

  Los cuatro se pueden borrar: nadie los monta (verificado con `docker inspect`). La infraestructura de prueba
  `pest-qp-*` ya la eliminé.
- **Respaldos locales sin commit:** `docker-compose*.yml.bak-20261127` en el worktree de seguridad.

