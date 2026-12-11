# Crítica Codex 1 de tenant-volcado-prueba-r4 (2026-12-04 01:07, codex exec read-only; excepción Brain 4-dic: agy sin sesión)

1. `.superpowers/minimax/tenant-volcado-prueba-r4/plan.md:717-721,1042-1049`: el test de argumentos de `muestra` pasa aunque `muestra` no exista, porque todas las llamadas inválidas devuelven 2. Corrección exacta: añadir `RETIRO_PRUEBA_SEMILLA=0 run "$S" muestra 1; [ "$status" -ne 2 ]`.

2. `.superpowers/minimax/tenant-volcado-prueba-r4/plan.md:153-164`: el contrato no exige exactamente las bases `wordpress` y `odoo`; además, una base declarada `ausente` solo comprueba bytes 0 y puede ocultar `wpdb`/`odoodb`, excluidos de la comparación de volúmenes. Corrección: exigir dos bases únicas con nombres exactos y, para `ausente`, exigir simultáneamente dump inexistente y datadir de 0 bytes; añadir esos casos al test.

3. `.superpowers/minimax/tenant-volcado-prueba-r4/plan.md:135-148`: `credencial_cargar` acepta cualquier bucket válido, aunque el plan exige exclusivamente `hefesto-retiro`. Corrección exacta: tras validar el formato, exigir `[[ $R2R_BUCKET == hefesto-retiro ]] || return 1`.

4. `.superpowers/minimax/tenant-volcado-prueba-r4/plan.md:135-144`: el `trap` del código actual se instala después de las comprobaciones iniciales; una ejecución terminada por `SIGKILL` puede dejar `trabajo/`, y una siguiente ejecución sin identidad sale sin borrarlo. Corrección exacta: instalar el `trap` y borrar `"$TRABAJO"` inmediatamente después de la compuerta de host, antes de `requisitos`.

5. `.superpowers/minimax/tenant-volcado-prueba-r4/plan.md:138-144,1040-1041`: el parser de `tar -tv` separa por espacios, por lo que un volumen legítimo con espacios o nombres no ASCII produce `volumen_distinto`. Corrección: sustituir `tar -tv`/`awk` por un parser de metadatos que preserve nombres literalmente y añadir una prueba con esos nombres.

6. `.superpowers/minimax/tenant-volcado-prueba-r4/plan.md:847-858,1025-1032`: el bloque «Final» del cuerpo incluye un `verificar.sh` con `gh pr checks`, pero el guion ejecutable lo omite y declara que el constructor nunca ejecuta el final remoto. Corrección: separar explícitamente el comando remoto en una sección exclusiva del arquitecto o eliminarlo del bloque Final local.

VEREDICTO: OBJECIONES