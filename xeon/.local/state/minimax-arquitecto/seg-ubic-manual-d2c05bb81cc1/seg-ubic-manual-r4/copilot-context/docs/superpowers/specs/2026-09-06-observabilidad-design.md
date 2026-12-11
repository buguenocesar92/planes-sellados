# Observabilidad del CAD: Horizon, salud real y vigilancia del planificador

**Fecha:** 2026-09-06
**Origen:** §3.3 y §3.4 de `IDEAS_MEJORA_FLUJO_2026-08-30.md`
**Rama:** `fix/xss-onboarding-titulo-descripcion` (la rama en la que estaba el repo)

---

## 1. El problema, dicho por lo que se rompe

Este sistema es una central de despacho. Lo que hace por su cuenta —avisar de una
denuncia, escalar lo que nadie atendió, borrar el rastro GPS que la Ley 21.719 obliga a
borrar— no pasa por la web: pasa por la **cola** y por el **planificador**. Los dos
tienen la misma propiedad incómoda que ya documenta `app/Support/Salud/Latido.php`:
cuando se caen, la aplicación web sigue respondiendo perfecta.

Hoy hay tres piezas artesanales que atacan ese problema y lo hacen razonablemente bien:

| Pieza | Qué hace hoy |
|---|---|
| `app/Support/Salud/Latido.php` | Marca en caché cada vuelta del worker (`Looping`) y cada tarea del planificador (`ScheduledTaskStarting`) |
| `app/Filament/Pages/SaludDelSistema.php` | 9 revisiones en castellano, escritas por su CONSECUENCIA, para el turno de la central |
| `app/Console/Commands/Doctor.php` | El mismo diagnóstico desde la línea de comandos |

Lo que **falta**, y que no es cosmético:

1. **No se ve la cola.** `queue:work` bajo supervisord (`numprocs=2`) no dice cuántos
   trabajos esperan, cuánto tardan, cuál falló ni deja reintentar uno. `failed_jobs` se
   cuenta, pero nadie la mira y su contenido incluye el payload completo —el incidente
   serializado, o sea datos personales—.
2. **Nada avisa si una tarea programada dejó de correr.** El latido dice
   «el planificador está vivo», no «`avisos:escalar` no corre desde hace 40 minutos».
   Un `withoutOverlapping()` atascado deja el planificador vivo y la tarea muerta: el
   latido daría verde.
3. **No hay diagnóstico legible por una máquina.** `/up` devuelve 204 sin contenido
   (a propósito, ver `bootstrap/app.php`). Uptime-Kuma no puede distinguir «Octane
   responde» de «Octane responde pero Redis está caído».

## 2. Qué se construye

### 2.1 Horizon reemplaza a `queue:work` (§3.3)

- `laravel/horizon` **^5.48** (`v5.48.3` es la última estable; la rama 6.x sólo existe
  como `6.x-dev`). Verificado con `composer show --available laravel/horizon`:
  `illuminate/* ^9.21|^10.0|^11.0|^12.0|^13.0` → compatible con `laravel/framework
  v13.30.1`. Exige `ext-pcntl` y `ext-posix`: **ambas presentes** en la imagen
  (`php -m` dentro de `seguridad-graneros-app-frankenphp`).
- **Una sola cola.** `grep -rn "onQueue" app/` no devuelve nada y no hay
  `config/queue.php`: todo el sistema despacha a `default` sobre la conexión `redis`.
  El supervisor de Horizon se configura para esa cola y ninguna más; inventar colas que
  el código no usa deja procesos ociosos comiendo los 512 MB del contenedor.
- **Balanceo y procesos.** Hoy son `numprocs=2` fijos. Se conserva ese techo como piso
  de comparación: `balance => 'auto'`, `minProcesses => 1`, `maxProcesses => 3` en
  producción y `2` en local. El contenedor `worker` tiene `mem_limit: 512m` y `cpus: 1`:
  cada proceso PHP de cola ronda los 80–120 MB, así que 3 es el máximo que cabe sin
  invitar al OOM killer —y perder la cola en una central de emergencias es perder los
  avisos en curso, exactamente lo que ya advierte el comentario del Redis en el compose—.
- **El planificador NO se toca.** Horizon supervisa la cola, no el `schedule:work`. El
  programa `laravel-schedule` de `docker/supervisord.conf` se queda tal cual.
- **`/horizon` con Gate por rol.** El panel de Horizon deja ver el payload de cada
  trabajo: en este sistema eso es el incidente serializado —dirección, descripción,
  denunciante—. No puede quedar en «cualquier autenticado». Gate `viewHorizon`
  restringido a `Roles::ADMINISTRADOR`, más `auth` y `mfa` en el middleware de la ruta.
  Candado: 403 para `operador`, 200 para `administrador`, redirección para el anónimo.
- **Healthcheck del compose.** `pgrep -f 'queue:work'` deja de tener sentido: pasa a
  `pgrep -f 'artisan horizon'`, que cubre el proceso maestro y sus supervisores.

### 2.2 `spatie/laravel-health` (§3.4)

- `spatie/laravel-health` **^1.40** (`1.40.2`; `illuminate/* ^11.0|^12.0|^13.0`).
- Comprobaciones **reales**, no configuración leída: base de datos, Redis, espacio en
  disco, migraciones al día, caché, modo depuración apagado y estado de Horizon.
- **El endpoint va con token, no abierto.** El sistema hoy no está publicado en internet
  (loopback del VPS + VPN + túnel SSH, ver `docker-compose.prod.yml`), pero eso es una
  propiedad del despliegue de hoy y el propio compose anota que el día que se publique
  detrás del Caddy sólo hay que cambiar el `.env`. Un endpoint de salud enumera la
  infraestructura interna —qué motor de base, cuánto disco queda, si Redis está vivo,
  cuánto atraso tiene la cola—: es reconocimiento gratis para quien ya tiene un pie
  dentro. Se protege con un secreto en `.env` (`SALUD_TOKEN`) comparado con
  `hash_equals()` y un `throttle`, y **`/up` se queda como está** —204 sin cuerpo— para
  el healthcheck de Docker, que no necesita saber nada.
- **`Latido.php` y `SaludDelSistema.php` se CONSERVAN.** No es duplicación: health no
  cubre nada de lo que hace la mitad de esa pantalla —el vencimiento del secreto de
  Graph, la configuración de Reverb, los avisos que no salieron en 24 h— y, sobre todo,
  no cubre el registro que le da sentido: revisiones escritas para quien está en la
  central a las tres de la mañana y no puede arreglar el worker, pero sí puede coordinar
  por radio. health responde a una máquina; `SaludDelSistema` responde a una persona.
  Se detalla en §3.

### 2.3 `spatie/laravel-schedule-monitor` (§3.4)

- `spatie/laravel-schedule-monitor` **^4.3** (`4.3.1`; `illuminate/bus ^13.0`).
- Registra las **9** tareas de `routes/console.php` con nombre propio y tiempo de
  gracia, para que la ausencia de una corrida sea un hecho consultable y no una
  deducción. Sin Oh Dear: este sistema no manda nada a un tercero.
- El sincronizado (`schedule-monitor:sync`) entra en el arranque, y la limpieza de
  registros viejos se agenda como una tarea más.

### 2.4 Pulse: **NO se instala** (decisión, con los números)

No es «queda pendiente»: es una decisión tomada. Las razones, medidas:

- **El VPS.** AncondaWeb, 12 vCPU y **15 GB de RAM** para **seis islas** (web 8010,
  inclusión 8020, atención 8030, secretos 8040, seguridad 8050, analítica 8060), cada
  una con su Docker rootless, su MariaDB y su Redis. Sólo esta isla ya declara
  `mem_reservation` por 1.356 MB y `mem_limit` por 3,75 GB.
- **Pulse cobra tres veces.** (a) Un proceso `pulse:check` de larga vida, otro PHP
  residente por isla; (b) grabadores por petición que escriben en `pulse_entries` /
  `pulse_values`; (c) un panel Livewire con agregaciones pesadas.
- **Y las cobra en el peor sitio.** Por defecto escribe en la **misma MariaDB** que
  tiene que aceptar incidentes (`mem_limit: 1g`). Añadir volumen de escritura a la base
  de la que depende tomar una denuncia es un riesgo directo sobre la función principal.
  La alternativa recomendada —`PULSE_INGEST_DRIVER=redis`— cae sobre el **mismo Redis**
  que ya está capado a 200 MB y que guarda sesiones, caché **y la cola de despacho**,
  con un comentario en el compose que dice literalmente que llenarlo es perder los
  avisos en curso.
- **Y no aporta nada que no esté cubierto.** Horizon da la cola; Sentry
  (`sentry/sentry-laravel ^4.26`, ya instalado) da las excepciones; `laravel-health` da
  la infraestructura; Umami da la analítica web. Lo único que Pulse sumaría es
  «peticiones lentas» y «consultas lentas», que en un sistema de 30 usuarios
  concurrentes no justifica un proceso residente y una tabla que crece por petición.

Se revisará si alguna vez esta isla se muda a una máquina propia, o si aparece un
problema de rendimiento que Horizon y Sentry no expliquen. La medición en vivo del VPS
queda pendiente: hace falta la VPN.

## 3. `Latido.php` y `SaludDelSistema.php`: qué se conserva y por qué

| Revisión de `SaludDelSistema` | ¿La cubre `laravel-health`? |
|---|---|
| Base de datos | **Sí** — `DatabaseCheck` |
| Memoria del sistema (caché) | **Sí** — `CacheCheck` / `RedisCheck` |
| Espacio en disco | **Sí** — `UsedDiskSpaceCheck` |
| Entrega de avisos (latido de la cola) | **Parcial** — health mira Horizon, no el latido |
| Tareas programadas (latido del planificador) | **Parcial** — lo cubre mejor schedule-monitor |
| Avisos que no salieron (24 h) | **No** |
| Tiempo real (Reverb configurado) | **No** |
| Correo (modo y credenciales que faltan) | **No** |
| Permiso para enviar correo (vencimiento del secreto de Graph) | **No** |

Cuatro de nueve revisiones no tienen equivalente y son justamente las específicas de
este sistema. Además, `Latido` sigue siendo la única señal que distingue **worker vivo y
ocioso** de **worker muerto** —`Looping` se dispara aunque no haya trabajos—, cosa que
ninguna métrica de cola puede decir cuando la cola está vacía.

**Se conservan los tres.** Lo que cambia es que dejan de ser lo único: health añade el
diagnóstico legible por máquina que hoy no existe, y schedule-monitor añade la
granularidad por tarea que el latido no tiene.

## 4. Octane: qué se revisa en cada paso

El repo corre FrankenPHP en modo worker (`OCTANE_SERVER=frankenphp`). Riesgos conocidos
del ecosistema que aplican acá:

- **Estado entre peticiones.** Ningún paquete puede dejar datos de un usuario visibles
  al siguiente. `Health::checks([...])` se registra una sola vez al arrancar el worker:
  hay que comprobar que registrarlo en `boot()` no acumule checks duplicados en el
  segundo arranque, y que ningún check guarde el resultado en una propiedad estática.
- **Bindings `scoped`.** Es la trampa que ya costó un 403 general en licencias
  (`gotcha_shield_octane_scoped`): un binding `scoped` configurado en `boot()` se
  descarta al terminar la petición y vuelve sin configurar. Todo lo que estos paquetes
  registren como `scoped` tiene que entrar por `register()`.
- **`register_shutdown_function`** no corre por petición bajo Octane
  (`gotcha_octane_register_shutdown_function`): si algún paquete lo usa, se sustituye
  por `app()->terminating()`.
- **`config/octane.php` → `flush`.** Si alguno de los paquetes deja un singleton con
  estado por petición, va a esa lista, donde ya está `PermissionRegistrar`.

## 5. Lo que NO se hace

- No se toca `/up` ni el healthcheck de `app`.
- No se instala Pulse (§2.4).
- No se borra `Latido`, `SaludDelSistema` ni `Doctor` (§3).
- No se inventan colas nuevas.
- No se manda nada a Oh Dear ni a ningún tercero.
- No se hace push, merge ni tag.

## 6. Cómo se sabrá que quedó bien

- `/horizon` da 403 al `operador` y 200 al `administrador`, con test.
- El healthcheck del contenedor `worker` sigue en `healthy` con Horizon corriendo.
- `php artisan health:check` reporta todas las comprobaciones y ninguna miente.
- El endpoint de salud da 401/403 sin token y JSON con token, con test.
- `php artisan schedule-monitor:list` muestra las 9 tareas de `routes/console.php`.
- La suite Pest sigue verde y `vendor/bin/pint --test` limpio.
