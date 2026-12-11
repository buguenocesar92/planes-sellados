# Bloqueo — Tarea 1, paso 3 (update acotado)

**Comando** (receta, literal del plan): `composer-privado.sh pw5122-update update 'filament/*' --with=filament/filament:5.12.3 --with-dependencies --with=bezhansalleh/filament-shield:4.2.0 --with=spatie/laravel-permission:7.4.2 --with=muni-graneros/laravel-muni-ui:0.21.0 --with=muni-graneros/laravel-muni-mfa:1.26.2 --no-interaction --no-scripts --no-progress --ignore-platform-req='ext-*'`

**Salida:** el update salió 0 y resolvió los 11 `filament/*` a v5.12.3, pero ADEMÁS subió
`league/csv 9.30.0 => 9.30.1` ("Upgrading league/csv (9.30.0 => 9.30.1)"; 12 updates en vez de 11).

**Comprobación** `solo-filament.py 3c0abf2d… v5.12.3` → salida 1:
`cambios: 12; fuera de alcance: ['league/csv']; filament/* fuera de v5.12.3: ninguno`.

**Qué esperaba el plan:** lock cambia solo en los 11 `filament/*` (+content-hash); `league/csv` queda en 9.30.0
(tabla de literales; «Update de symfony/* y league/csv no se corre»). Regla de parada: no se corrige ni se
reintenta con otros flags.

**Causa probable:** algún `filament/*` 5.12.3 (probablemente filament/support o actions) requiere `league/csv`
`^9.30.1`/similar y `--with-dependencies` lo arrastra; en la prueba en seco con 5.12.2 no ocurrió.
(No verificado: no se inspeccionó el `require` de los paquetes.)

**Estado del worktree (sin commitear, sin revertir):** `composer.json` con el piso `^5.12.2` (sed aplicado),
`composer.lock` actualizado (incluye league/csv 9.30.1), `vendor/` en 5.12.3. No se hizo ningún commit.
Verificaciones ya registradas: Paso 0 completo (verde; suite BASE: 102 failed, 183 passed, 3 skipped) y rojo de
`filament-todos.py` con su causa. Pendientes: Tarea 1 verificaciones 1–9 + commit, Tarea 2 y Final.

**Decisión que necesita el arquitecto:** aceptar league/csv 9.30.1 (ajustando `series.py`/`solo-filament.py`/tabla
del plan) o fijar league/csv en 9.30.0 con un `--with=league/csv:9.30.0` si 5.12.3 lo permite.
