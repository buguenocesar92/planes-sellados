Encontré una objeción que bloquea y otra menor. Revisé el plan v12 contra el código real. Casi todo lo que afirma se sostiene:

- Las líneas que cita existen y dicen lo que dice: `claude-arquitecto.sh:632`, `:1130-1135`, `:1241`, `:686`; `proveedores.sh:79`, `:117`, `:528`, `:718-736`; `criticos.sh:311`.
- `_copilot_redactar` (`proveedores.sh:598-602`) convierte `rut_9.876.543-2.txt` en `rut_[RUT].txt`, así que la aserción de ra2 es correcta.
- La compuerta de entrega viene apagada en las suites (`aislar.bash:29`), así que ra2 y ra4 pueden salir con 0.
- `comprobar-entrega.sh:126-130` ignora los bloques `rojo=1`, así que los rojos de ra4 y de la Tarea 1 no ensucian el verde.
- Los helpers que usa el plan existen: `arg_tras`, `args`, `crear_clave` y `sellar` en `respaldo.bats:46`, `:45`, `:602` y `:92`; `STATE` y `CTX` en `copilot-contexto.bats:16` y `:58`.

Objeciones:

1. **El `cd /tmp` del humo cambia el directorio de la shell del constructor, y el paso siguiente se corre en el lugar equivocado.** La Tarea 2, en «Humo con la CLI real», escribe `cd /tmp && out="$(… claude -p …)"` y lo mismo con `claude-switch minimax`. Ese `cd` se queda en la shell. El paso que viene después en el plan es `bash $S/verificar.sh revisor-contexto-en-state final 'red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`. Un constructor que siga el plan al pie de la letra lo correría desde `/tmp`. En ese caso los escáneres revisan `/tmp` y no el repo, y `verificar.sh` resuelve el repo y `$WORK` desde el directorio actual, así que la evidencia queda mal o falla.
   **Corrección:** meter el `cd` dentro de la sustitución, para que la shell externa no se mueva y `$out` siga disponible para `jq`:
   - Claude nativo: `out="$(cd /tmp && env -u … timeout 120 claude -p "Responde solo: OK" … 2>&1)"; rc=$?`
   - MiniMax: `out="$(cd /tmp && timeout 120 claude-switch minimax -p … 2>&1)"; rc=$?`
   - Agregar al plan: «El humo no cambia el directorio de la shell. Antes de los escáneres, `cd "$(git rev-parse --show-toplevel)"` desde el worktree».

2. **La ruta `claude-api` (`proveedores.sh:116-117`) recibe `--tools "Read,Glob"` sin ninguna prueba con la CLI real.** El humo solo repite `:78-79` y `:527-528`. Esa misma función documenta que la CLI 2.1.318 se cuelga o responde «Invalid API key» con algunas combinaciones de opciones junto a `--settings` (`proveedores.sh:100-103` y `:119-121`). ra1c solo comprueba los argumentos contra un mock, así que pasaría aunque la opción nueva rompiera esa ruta.
   **Corrección:** no correrla, porque gasta crédito de la consola. En la sección del humo, agregar: «La combinación `--tools` + `--settings "$ajustes"` + `ANTHROPIC_API_KEY` (ruta `claude-api`, `proveedores.sh:116-117`) no se prueba con la CLI real. Se anota como pendiente explícito en `$WORK/humo-cli.md`, con la línea `PENDIENTE claude-api: --tools sin humo real (gasta crédito)`, y se informa en el cierre». Así el revisor y César saben que esa ruta quedó sin probar.

No tengo más objeciones: los rojos de ra1–ra4, ra1b, ra1c, ra2b y ra3b fallan por la razón correcta antes del cambio, y no encontré tests que pasen con una implementación incorrecta.

CRITICA: OBJECIONES
