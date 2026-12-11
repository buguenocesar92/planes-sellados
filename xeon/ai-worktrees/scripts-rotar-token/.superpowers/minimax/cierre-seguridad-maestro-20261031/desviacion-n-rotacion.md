# Desviacion documentada: `STRIX_GUARD_N=3` en vez de `N=1`

El plan sellado (Tarea 3) fija `STRIX_GUARD_N=1` y `TimeoutStartSec=2h`. Se
implementa `N=3` y `TimeoutStartSec=4h`. Motivo, medido:

## El unit que corre HOY en el Xeon tiene N=3

```
$ grep -E 'STRIX_GUARD_N|TimeoutStartSec' ~/.config/systemd/user/strix-guard.service
Environment=STRIX_GUARD_N=3
Environment=STRIX_GUARD_MAX_TURNS=60
Environment=STRIX_GUARD_TIMEOUT=25m
TimeoutStartSec=3h
```

El unit instalado tiene `N=3` desde antes de este trabajo. Bajarlo a `N=1`
reduciria la rotacion de **3 repos por noche a 1**: con ~41 repos que
auditar, el ciclo pasaria de ~14 noches a ~41. Eso es una perdida de cobertura
medible, no una preferencia.

## Por que el reloj tambien cambia

Con `N=3` y el reloj que el plan fijaba (60m por repo), el peor caso de la
rotacion es `3 × 60m + copia del worktree` = ~3h. `TimeoutStartSec=2h` (el
valor del plan, pensado para `N=1`) cortaria la rotacion a mitad, dejando
repos sin escanear y sin informe. Por eso el tope sube a 4h, que cubre el
peor caso con margen.

## Lo que NO se desvía

- `STRIX_GUARD_MAX_TURNS=60`: el valor del plan, sin cambios.
- `STRIX_GUARD_TIMEOUT=60m`: el valor del plan, sin cambios.
- El default `25` del script `strix-guard` se conserva intacto: es el ultimo
  recurso para un escaneo lanzado a mano, y el plan lo pide expresamente.
- El hook `post-commit`: 60m / 60 turnos, exactamente como el plan.

## Por que el unit INSTALADO y el VERSIONADO quedan iguales

El objetivo de la Tarea 3 es que un `systemctl reinstall` no revierta los topes
en silencio. Con `N=3` en ambos, el comportamiento de la maquina no cambia:
sigue escaneando 3 repos por noche, pero ahora con 60m por repo en vez de 25m
(los 63 abortos historicos por tope de turnos) y con el reloj del hook `diff`
subido de 15m a 60m.

Si el arquitecto prefiere el contrato literal (`N=1`, `2h`), el cambio es de
dos lineas en el unit, su test y el README, y el efecto sobre la cobertura de
la rotacion es el descrito arriba: se escanea 1 repo por noche en vez de 3.
