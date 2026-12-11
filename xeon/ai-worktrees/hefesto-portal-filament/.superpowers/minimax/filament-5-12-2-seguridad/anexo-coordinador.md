# Anexo del arquitecto (ronda 1)

- NO HAY OTRO CONSTRUCTOR. `claude-sub-construye.sh filament-5-12-2-seguridad` es el script que TE lanzó (tu proceso
  padre). Para comprobarlo: `ps -o pid,ppid,cmd -p $PPID` y sube por los ppid. No escribas bloqueo.md por eso.
- Lo pesado va por la cola de carga-segura (cupo 4, compartida con otras sesiones). Esperar es normal. Corre cada
  `verificar.sh` en primer plano con el timeout máximo (600000 ms). Si se corta por tiempo, relánzalo igual. Nunca
  cambies CARGA_MAX_* ni otra variable de carga-segura.
- La línea base `~/.local/state/portal-filament/base.xml` la está generando el arquitecto (suite completa sobre
  origin/develop). Si al llegar a la Tarea 2 todavía no existe o está vacía, espera: comprueba cada 5 minutos con
  `sleep 290; test -s ~/.local/state/portal-filament/base.xml`, hasta 90 minutos. Si no aparece, escribe
  bloqueo.md diciéndolo.
- No uses `gh` para nada.
- Dato conocido de Livewire 4.4.10: `/livewire/update` responde 404 cuando `memo.route` del snapshot no coincide con
  `memo.path` (`vendor/livewire/livewire/src/.../PersistentMiddleware.php`, cerca de la línea 195). Los helpers de test
  que arman snapshots a mano fijan solo `memo.path`: `actualizacionLivewireDesde()` en
  `tests/Feature/MfaProtegeAccionesTest.php:119` y, posiblemente, `snapshotDelFormularioDeAcceso()` /
  `intentarAcceder()` en `tests/Feature/UnaSolaPuertaDeAccesoTest.php:137-159`. Si esos tests aparecen como fallas
  nuevas en la Tarea 2, la corrección permitida es que el helper fije también `memo.route` (uri y domain) de la ruta
  a la que corresponde `memo.path`, leyéndolo del código real de PersistentMiddleware. No es una regresión de la app.
  No debilites ninguna aserción: el test tiene que seguir fallando si el middleware persistente del MFA se quita.
