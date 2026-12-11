# ci-xeon: caída de runners del 30-nov 00:19–00:46 (seguridad-graneros, slot 6)

Investigación de solo lectura. No se reinició ni se editó nada.

## Qué pasó

No se cayó solo el slot 6: las **seis VMs (slots 1 a 6) se congelaron a la vez** y se liberaron juntas
(journal del despachador: `slot 1..6: libre` entre 00:46:29 y 00:46:32). El host siguió funcionando
(su journal no tiene huecos), así que se congeló el cgroup de las VMs, no el equipo.

### Evidencia en el guest (consola serie)
`/var/lib/ci-xeon/logs/slot-6.20261130-004440.log`:
- `[ 328.64] rcu: INFO: rcu_preempt detected stalls` (≈00:24:30, 4 min 24 s después del arranque)
- `[1464.81] watchdog: BUG: soft lockup - CPU#5 stuck for 1114s! [php:2985]`
- `rcu: cputime: 0 0 0 ==> 1205955(ms)`: la vCPU no recibió **nada** de CPU del host durante 20 min
- después: `ci-xeon: runner terminó (rc=0)` y un apagado limpio (`[1537.77] reboot: Power down`, 00:44:40)

Lo mismo en los logs de los slots 1 a 5 de la misma ventana (`slot-N.20261130-0044*.log`): lockups de 721 s,
752 s, 933 s, 487 s y 669 s. GitHub da el runner por perdido unos 10 min después de que deja de latir
(congelado a las ~00:23-00:24 → «lost communication» a las 00:33). No hubo OOM, ni en el host ni en el guest. Que
el disco del guest se haya llenado no explica `cputime 0`.

### Causa raíz: MemoryHigh del slice de las VMs
`system-ci\x2dxeon\x2dvm.slice` tiene un drop-in hecho con `systemctl set-property` el 2026-10-05:
- `/etc/systemd/system.control/system-ci\x2dxeon\x2dvm.slice.d/50-MemoryHigh.conf`: `MemoryHigh=36507222016` (34 GiB)
- `/etc/systemd/system.control/system-ci\x2dxeon\x2dvm.slice.d/50-MemoryMax.conf`: `MemoryMax=40802189312` (38 GiB)

Contadores del slice (`/sys/fs/cgroup/system.slice/system-ci\x2dxeon\x2dvm.slice/`):
- `memory.events.local`: `high 8831920` (el **propio slice** pasó su MemoryHigh 8,8 millones de veces), `max 0`, `oom 0`
- `memory.peak`: 37674602496 (35,1 GiB, por encima de los 34 GiB de MemoryHigh)

La carga, desde el 28-nov 07:30, es `/etc/ci-xeon/config.env`: `CI_SLOTS=6`, `CI_RAM_GB=6` (qemu `-m 6G`), y el
drop-in de usuario `zz-prioridad-slots.conf`: `Environment=CI_SLOTS=6`.
6 × (6 GiB del guest + ~0,4 GiB de qemu) ≈ 38 GiB, por encima de los 34 GiB de MemoryHigh. Cada VM tiene
`MemorySwapMax=0` (`ci-xeon-vm@.service`), así que el kernel no puede devolver memoria anónima. Lo único que le
queda es castigar con esperas a todo el subárbol (`mem_cgroup_handle_over_high`). Cada salida de KVM de cada vCPU
duerme ese castigo y las seis VMs quedan detenidas sin OOM. Es la misma clase de fallo que el
`user-1000.slice MemoryHigh=30G` del 29-nov, pero en el slice de sistema de las VMs.

Esto contradice el diseño: `~/Dev/scripts/ci-xeon/instalar-host.sh:228-229` dice explícitamente «No se usa
MemoryHigh: la RAM del guest no se puede recortar sin mandarla a swap». El MemoryHigh se puso a mano en el slice
y quedó vivo. Con 5 slots × 6 GB (≈32 GiB) no se notaba; con 6 slots desde el 28-nov, sí.

Contexto del host en la ventana (`sar`): MemAvailable 8,2–10 GB, swap del host al 48–64 %, pgpgin 60–75 MB/s.
El host también iba justo, lo que impide simplemente subir el tope.

## Arreglo propuesto (el más chico)

1. **Quitar el MemoryHigh del slice** (requiere sudo, en caliente, no mata VMs):
   `sudo systemctl set-property 'system-ci\x2dxeon\x2dvm.slice' MemoryHigh=infinity`
   (reescribe `50-MemoryHigh.conf`). MemoryMax=38G se mantiene como tope duro: si se excede, el OOM
   mata una VM (OOMScoreAdjust=1000), un fallo rápido y visible en vez de seis congeladas 20 min.
2. **Que la carga quepa bajo MemoryMax**: `/etc/ci-xeon/config.env` línea 1, `CI_SLOTS=6` → `CI_SLOTS=5`
   (requiere sudo). `slots_max()` (`despachador.sh:145-149`) lo relee en cada vuelta, así que se aplica sin reiniciar
   el despachador; las VMs en curso no se tocan. 5 × 6,4 ≈ 32 GiB < 38 GiB.
   Alternativa sin sudo: `~/.config/systemd/user/ci-xeon-despachador.service.d/zz-prioridad-slots.conf`
   `CI_SLOTS=6` → `5`, pero exige `systemctl --user restart ci-xeon-despachador`, y el propio drop-in avisa de que eso
   mata las VMs en curso: hacerlo solo con los slots vacíos.

Opcional (código, vía plan): en `despachador.sh:948-952`, además de MemAvailable, no lanzar una VM si
`memory.current` del slice + CI_RAM_GB + 1 GiB supera el `memory.max` del slice.

Prioridad seguridad/inventario: el run 46345548181 se relanzó a las 00:47 (slots 2 y 6) y seguía en curso al
revisar, así que todavía no hay `--log-failed`.

## Requiere sudo de César
Sí, para (1) y para (2) por config.env. La única variante sin sudo es (2) por el drop-in de usuario, con un reinicio
del despachador en un momento sin VMs.
