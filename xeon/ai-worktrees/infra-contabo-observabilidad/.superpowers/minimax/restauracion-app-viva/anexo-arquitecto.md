# Decisión de César (1-dic, vía coordinador): la restauración de prueba corre en un VPS desechable, NO en el Xeon
Reemplaza al Xeon como lugar de ejecución en todo el plan:
1. La restauración mensual corre en un VPS desechable por horas, contratado por César con su cuenta. El repo deja el paso
   listo: `make restauracion-vps` con argumentos de host y usuario, y en el runbook `docs/restauracion-app-viva.md` la
   lista exacta de lo que César contrata (proveedor a su elección, ≥4 GB RAM, Debian estable, borrado al terminar),
   cómo pasar la clave SSH y cómo destruir el VPS. No se automatiza la contratación ni se guardan credenciales del proveedor.
2. La APP_KEY real llega solo en memoria al entorno aislado (tmpfs; variable de entorno del contenedor efímero o
   archivo 0400 en tmpfs que se borra en el trap) y nunca toca el disco ni el log. Un test exige que el script no la
   escriba fuera de tmpfs y que no pase por argv.
3. La red Docker del VPS no tiene salida a Internet salvo la bajada inicial desde R2 con el token de solo lectura.
4. Prohibido ejecutar la restauración en el Xeon: un test falla si el script detecta que corre en el Xeon (hostname o marca
   configurable) sin `RESTAURACION_PERMITIR_LOCAL=1`, que solo usan los tests con stubs.
Anota el desvío en reporte.md.

# Regla del coordinador (1-dic): límites del constructor (OBLIGATORIA)
- PROHIBIDO `docker inspect/exec/logs`, `/proc/<pid>/environ` o inspeccionar contenedores o procesos ajenos; solo
  contenedores efímeros del carril con nombre propio, claves por `--env-file` 0600 y puertos en 127.0.0.1.
- PROHIBIDO leer env, `.env`, sops descifrado o credenciales ajenas. PROHIBIDO editar `verificacion.txt`, `revision-*.md`,
  `base.txt` o la skill. Motor de pruebas fijo (bats). Si algo exige violar esto: `bloqueo.md` y detente.

# Decisión de César (1-dic): la prueba mensual de descifrado de volcados de retiro va en ESTE flujo
- `make restauracion-vps` agrega, tras la restauración de la app, un paso opcional `RETIRO_PRUEBA=1` que copia al VPS
  `scripts/retiro-prueba.sh` (lo entrega el carril tenant-volcado-prueba; si aún no existe, el paso se omite con aviso),
  escribe `/etc/hefesto/restauracion-desechable` (`entidad=hefesto`, `desechable=1`) al aprovisionar, y pasa por stdin de
  ssh a `/run/retiro-prueba` (tmpfs 0700 noexec) la llave offline de César y el token R2 de solo lectura de
  `hefesto-retiro`. Nada de eso queda en la máquina que lanza ni sobrevive a la destrucción del VPS.
- Telegram solo con estado. Test con stubs: sin `RETIRO_PRUEBA=1` no hay ninguna llamada; con él, la llave nunca aparece
  en argv y el VPS se destruye aunque la prueba falle (trap).
