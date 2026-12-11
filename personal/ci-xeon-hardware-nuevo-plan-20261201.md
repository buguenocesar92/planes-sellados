> **OBSOLETO (2-dic 02:30):** César apagó el CI/CD del Xeon. No correr la ventana ni los scripts de sudo.

# CI del Xeon con el hardware nuevo: plan (1-dic, 19:45; 9 slots a las 20:00)

Orden de César (vía coordinador): «ver qué arreglos hay que hacer ahora que tenemos el doble de RAM y el doble de disco
duro para que no se cuelgue y tener más CI/CD». Aquí solo hay un plan: nada se ejecutó todavía, ni con sudo ni reiniciando el despachador.

## Lo medido

| Recurso | Valor |
|---|---|
| RAM | 121 GB en total; a las 19:31, 34 GB usados y 87 GB disponibles |
| Swap | 68 GB, casi libre |
| Hilos | 72 |
| Carga a las 19:31 | 10 a 15 |
| Disco raíz (nvme1) | 89 % usado, 97 GB libres; `~/ai-worktrees` ocupa 140 GB |
| NVMe 2 (`/srv/rapido`) | 19 %, 739 GB libres |

`/etc/ci-xeon/config.env`:
- `CI_SLOTS=5`, `CI_VCPU=6`, `CI_RAM_GB=6`.
- `CI_SLOTS_SIN_CACHE="5"`: el slot 5 es de la instancia personal.
- `CI_SLOTS_PRESTABLES="1 2 3"`.

Unidades:
- Despachador municipal: `CI_SLOTS=6` y `CI_MEM_RESERVA_GB=2` (valor por omisión de `config.sh`).
- Cada VM: `MemoryMax=8G`.
- Slice de las VMs: `MemoryHigh=infinity` y `MemoryMax=38 GiB`. Ya no tiene el `MemoryHigh` que congeló 6 VMs el 30-nov.
- `user-1000.slice`: `MemoryHigh=64G` y `MemoryMax=80G`.

El municipal usa menos slots de los que parece:
- Se toma el menor de dos valores: 6 en la unidad y 5 en el host, así que queda en 5.
- El slot 5 es de la personal, así que al municipal le quedan 4 (los slots 1 a 4).
- Por eso `estado.sh` muestra 4.

## 1. Slots y recursos por VM (decisión de César 1-dic: «sí, dale con 9 slots»)

**9 slots en total.** El municipal queda con 8 (1–4 y 6–9) y la personal sigue con el 5. Además, la personal toma prestados el 1, el 2 o el 3 cuando el municipal no tiene cola (`CI_SLOTS_PRESTABLES="1 2 3"`).

No le doy un slot fijo más a la personal: la prioridad es el municipal (seguridad primero) y el préstamo ya cubre a la personal cuando el municipal está ocioso. Además, la instancia personal no lanza VMs desde el 29-nov, y eso hay que arreglarlo antes de darle más capacidad.

Cada VM queda igual: 6 vCPU y 6 GB.

| Recurso | Cuenta | Tope o margen |
|---|---|---|
| vCPU | 9 × 6 = 54 de 72 hilos | Quedan 18 hilos para las sesiones; se acepta sobrecompromiso. `carga-segura` frena a carga 48 |
| RAM de las VMs | Cada VM tiene `MemoryMax=8G` en su unidad y un RSS medido de 5,4 a 7,4 GB con `-m 6G`: las 9 llegan a unos 67 GB | Slice de VMs: `MemoryMax=64G`, `MemoryHigh=infinity`. Si las 9 topan a la vez, el OOM del slice mata una VM, nunca el host |
| RAM de las sesiones | Hoy unos 50 GB | `user-1000.slice`: `MemoryHigh=56G`, `MemoryMax=64G` |
| Total | 64 + 64 = 128 de 121 GB | El pico simultáneo de ambos lo absorbe el swap de 68 GB; la defensa real es `CI_MEM_RESERVA_GB=8` |

**Reserva del despachador.** `CI_MEM_RESERVA_GB` pasa de 2 a 8: no arranca una VM si quedan menos de 14 GB disponibles. Es la defensa real cuando las sesiones suben.

**Vuelta atrás acordada con César.** Si `/proc/pressure/memory` («some avg60») pasa de 5 % sostenido, se baja a 8 slots (`CI_SLOTS=8` en `config.env` y en la unidad municipal). Si no basta, se corre `revertir`.

**`carga-segura` no se toca.** Su umbral real es `CARGA_MAX_LOAD=48` (holgada 36, RAM mínima 16 GB). El «30» era la guarda de la orden de roles para la máquina de 62 GB; el coordinador le propone a César subirla.

## 2. Disco: sacar la E/S del raíz

**Ya está hecho.** `/var/lib/ci-xeon` está montado desde `/dev/nvme0n1p1[/ci-xeon]` (`findmnt`). Ahí viven la imagen dorada (15 GB) y los discos efímeros de las VMs (`/var/lib/ci-xeon/tmp`). La E/S de las VMs ya no toca el raíz.

**Falta:**

1. **La caché de dependencias.** `/var/lib/ci-xeon-cache` ocupa 2,8 GB y sigue en el raíz. Va al NVMe 2 en el script de sudo:
   - Se copia con rsync y se monta encima con un bind en fstab, así que la ruta no cambia.
   - La copia del raíz queda intacta para volver atrás.
2. **El raíz al 89 %.** No es del CI. `~/ai-worktrees` ya está en el NVMe 2: un bind persistente lo monta desde `nvme0n1p1[/cesar/ai-worktrees]`; lo hizo dev-2c con César a las 18:50. Lo que sigue ocupando el raíz son tres cosas, y dev-2c las limpia después de la demo de telefonía:
   - los 140 GB viejos que quedaron tapados por el montaje;
   - el data-root de Docker;
   - `/var/lib/ci-xeon.old`.
3. **Opcional:** 3 imágenes doradas viejas (`golden.fallida`, `pre-cache-fix` y `v1-cache-sin-noexec`) ocupan unos 14 GB en el NVMe 2. No presionan el raíz. Se pueden archivar cuando César quiera.

## 3. Lo que necesita sudo de César

Script: `~/Dev/reports/personal/ci-xeon-hardware-nuevo-sudo-20261201.sh`, con `aplicar` y `revertir <respaldo>`. Pasa `bash -n` y shellcheck limpio.

- Se niega a correr si hay VMs del CI vivas; nunca corta un job.
- Guarda un respaldo de `config.env` y `fstab` en `/root/ci-xeon-respaldo-<fecha>`.
- Fija en `config.env` todas las claves de capacidad: `CI_SLOTS=9`, `CI_VCPU=6`, `CI_RAM_GB=6`, `CI_SLOTS_SIN_CACHE="5"` y `CI_SLOTS_PRESTABLES="1 2 3"`. Hacen falta todas porque `instalar-host.sh`, que corre antes dentro del script de imagen, reescribe `config.env` entero con los valores por omisión: `CI_SLOTS=4`, `CI_RAM_GB=4`, sin el slot de la personal y sin préstamo.
- Drop-ins `zz-hardware-20261201.conf`:
  - slice de VMs: `MemoryMax=64G` y `MemoryHigh=infinity`;
  - `user-1000.slice`: 56G y 64G.
- La caché pasa al NVMe 2 con un bind en fstab (`x-systemd.requires-mounts-for=/srv/rapido`).
- `revertir` restaura los respaldos, desmonta el bind y borra los drop-ins.

**Orden con la imagen #41+#43.**
- #41 cambia la imagen dorada (PHP 8.5 horneado y descargas robustas).
- #43 hace que una parada ordenada de una VM (salida 143) no deje la unidad como fallida.
- Las dos están abiertas y el script de su imagen es de otra sesión.

El orden propuesto, todo en la misma ventana con 0 VMs:
1. Script de imagen #41+#43.
2. Este script.
3. Yo subo `CI_SLOTS=9` y `CI_MEM_RESERVA_GB=8` en la unidad municipal, traigo `main` al checkout vivo y reinicio el despachador con aviso por Telegram.

Esto espera el aviso de que los releases 2 y 3 de seguridad están en producción.

## 4. Por qué el slot 1 aparece «failed»

No es una falla. A las 18:39:55 el despachador apagó la VM del slot 1 porque el runner 939 llevaba más de 600 s ocioso (`slot 1: runner 939 ocioso más de 600s; baja y apagado`). Lo hizo con `sudo lanzar-vm detener 1`.

QEMU terminó por SIGTERM con salida 143. La unidad no declara `SuccessExitStatus=143`, así que systemd la marca `failed`.

- No bloquea nada: el siguiente `systemctl start` del slot funciona igual.
- Lo corrige ci-xeon #43, que entra con la ventana de arriba.
- Mientras tanto, `sudo systemctl reset-failed 'ci-xeon-vm@*'` limpia la marca. Necesita sudo, porque es una unidad del sistema.

## Correcciones tras la revisión del script (1-dic, 20:15)

Un revisor independiente revisó los dos scripts de sudo. En el de hardware se corrigió lo siguiente:

- **Barrera de mantenimiento.** Pone la marca `/run/ci-xeon/mantenimiento`, que `lanzar-vm` respeta, para que no arranque ninguna VM mientras corre el script.
- **Qué cuenta como «VM viva».** También cuenta las VMs en `deactivating`, y además exige que estén inactivos `ci-xeon-cache.service` y `ci-xeon-mantenimiento.service`.
- **Orden de los pasos.** El `rsync` de la caché va primero. Si falla algo a medias, un `trap ERR` revierte lo hecho.
- **Segunda corrida.** Si ya existen el drop-in o el montaje de la caché, sale con «ya aplicado».
- **fstab.** La línea de la caché lleva `nofail`, como los otros bind que dependen de `/srv/rapido`. Así el host arranca aunque falte el NVMe 2.
- **Respaldo de `config.env`.** `aplicar` acepta la copia de `config.env` tomada antes del script de imagen; `revertir` vuelve a esa copia.
- **Slice de las VMs.** Pasa de 58G a 64G, por el RSS real de las VMs.
- **Pendiente en `main`.** Hay que dejar `CI_SLOTS=9` y `CI_RAM_GB=6` como valores por omisión en `config.sh`, para que un `instalar-host.sh` futuro no vuelva a bajarlos.

**Pendiente en el script de imagen (dev-86):**
- Debe respaldar y restaurar `/etc/ci-xeon/config.env`, `red.nft`, `ci-xeon-red`, las unidades de caché, `sudoers.d` y `tmpfiles.d`.
- `revertir` debe extraer a un directorio temporal antes de borrar `/usr/local/lib/ci-xeon`.
- Debe correr `instalar-host.sh` con `CI_SLOTS`, `CI_RAM_GB=6` y `CI_SLOTS_SIN_CACHE=5` en el entorno, para que la unidad de la VM quede con `MemoryMax=8G` y no con 6G, que provocaría OOM con `-m 6G`.
- `comprobar` mide el disco equivocado: debe medir el del respaldo, que está en el raíz.

**En la ventana**, los despachadores (municipal y personal) se detienen ANTES del comando de sudo y se arrancan DESPUÉS. Eso lo hace la sesión de ci-xeon.
