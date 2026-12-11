---
paths:
  - 'app/Support/Salud/**'
  - 'app/Notifications/**'
  - 'app/Avisos/**'
  - 'app/Jobs/**'
  - 'app/Providers/**'
  - 'app/Filament/Pages/SaludDelSistema.php'
---

# Una cola caída se ve igual que una noche tranquila

Todos los avisos del CAD son `ShouldQueue`. Con el worker muerto las denuncias entran, se
guardan bien y **no suena nada**: el sistema puede estar completamente muerto por dentro sin
que nada lo diga. Por eso existen tres piezas con un criterio común:

- `App\Support\Salud\Latido` (caché, 7 días). El worker marca en el evento `Looping` —que se
  dispara **aunque no haya trabajos**, justo el caso a distinguir— y el planificador en
  `ScheduledTaskStarting`. Lo que no dejó marca, no corrió. Un latido basado en «último
  trabajo procesado» no distingue nada.
- `Event::listen(JobFailed)` → `activity('operacion')` con trabajo, conexión, cola, intentos
  y motivo recortado. **Nunca el payload**: en los avisos lleva el incidente serializado
  (Ley 21.719).
- `SaludDelSistema` (permiso en `$lectura` del `RolesSeeder`: la ve todo el que entra al
  panel, no solo el administrador) y los mismos chequeos en `php artisan app:doctor`.

## Un canal de notificación que va a fallar no se encola

`AvisoDelCad::via()` agrega `mail` solo si el transporte no va a lanzar. Con el correo mal
configurado, el escalamiento ya había fallado cuatro veces en `failed_jobs` sin dejar una
línea de log: el aviso igual llega por campana y tiempo real, y la causa la reporta el
diagnóstico **una vez** en lugar del síntoma cien veces. `MAIL_MAILER=log` sí se encola a
propósito.

La lógica de correo no se duplica acá: sale de `Muni\Shared\Correo\ConfiguracionDeCorreo`.

## Redis guarda la cola de despacho: la política de expulsión importa

Con `mem_limit` chico y sin `maxmemory`, el OOM killer se llevaba la cola. Va `volatile-lru`,
que **solo expulsa lo que tiene vencimiento**: nunca los trabajos encolados. No lo cambies a
`allkeys-lru` «para que no se llene».

## Una acción atómica se escribe atómica

Reasignar un incidente con `asignar()` + `desasignar()` sueltos lo deja «pendiente» y sin
nadie yendo entre los dos pasos. Va un `reasignar()` que hace las dos cosas.
