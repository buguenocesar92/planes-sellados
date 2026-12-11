# Crítica Codex (codex exec -s read-only), 4-dic, r9 — veredicto literal

1. **La prueba es textual, no de ejecución.** `.superpowers/minimax/cobro-flow-r9/plan.md:44-80` solo busca líneas con `grep` y evalúa un `chmod` aislado; no demuestra que `arriba()` ejecute el cambio ni que `dispatcher.py:111-120` arranque como `hefesto-ops`. Puede pasar con la línea dentro de código muerto.  
   **Corrección:** añadir una verificación runtime que ejecute `tests/n8n/correr.sh` filtrando el despachador y exija código 0, sin `PermissionError`, con ambos hosts iniciados.

2. **La afirmación “la CA privada queda fuera” no prueba el código real.** En `.superpowers/minimax/cobro-flow-r9/plan.md:67-79`, el test crea manualmente un directorio que ya excluye `ca.key`; nunca inspecciona los `cp` reales de `tests/n8n/harness.sh:231` y `:239`. Se podría añadir `ca.key` al `cp` y el test seguiría pasando.  
   **Corrección:** verificar explícitamente que ambas órdenes `cp` enumeran solo `ca.pem`, `server.pem` y `server.key`, y que no contienen `ca.key`.

3. **El dedicado solo se prueba por texto.** `.superpowers/minimax/cobro-flow-r9/plan.md:55-65` comprueba la línea de `pki-ded-servidor`, pero `.superpowers/minimax/cobro-flow-r9/plan.md:67-79` ejercita únicamente `pki-servidor`. Un fallo de permisos específico del dedicado podría sobrevivir.  
   **Corrección:** ejecutar el mismo caso de modos para ambos directorios o cubrir el dedicado con la prueba runtime.

4. **El wildcard amplía innecesariamente la exposición de claves.** La corrección propuesta en `.superpowers/minimax/cobro-flow-r9/plan.md:87-90` (`chmod 644 "$R/.../"*`) abre cualquier archivo futuro que se agregue al directorio, incluyendo posibles secretos. Además deja `server.key` legible por cualquier UID dentro del contenedor (`tests/n8n/stub/Dockerfile.host:8-15`).  
   **Corrección:** enumerar los tres archivos esperados y documentar explícitamente la excepción de `server.key`; preferiblemente copiar y luego aplicar `root:hefesto-ops`, directorio `750` y archivos `640` dentro del contenedor.

5. **No hay verificación local del defecto original antes del commit.** La verificación verde de `.superpowers/minimax/cobro-flow-r9/plan.md:92-93` solo corre bats estáticos, `shellcheck` y `bash -n`; no inicia el despachador de `tests/n8n/harness.sh:228-241`. La comprobación real queda diferida a GitHub en `.superpowers/minimax/cobro-flow-r9/plan.md:114-118`, después de un push no especificado.  
   **Corrección:** añadir al alcance de la tarea una orden de `carga-segura` para el E2E filtrado y definir quién hace el push y qué salida exacta habilita la verificación remota.

6. **La dependencia de entrega no está cerrada.** `.superpowers/minimax/cobro-flow-r9/plan.md:31-34` prohíbe al constructor hacer push, mientras `.superpowers/minimax/cobro-flow-r9/plan.md:114-118` presupone que alguien ya publicó la nueva HEAD. No hay tarea ni comando de handoff que garantice esa transición.  
   **Corrección:** añadir una dependencia explícita: “tras verificar el commit, el coordinador publica `feature/cobro-flow-contrato`; luego el arquitecto ejecuta la comprobación remota”.

7. **La referencia declarada de crítica no existe.** `.superpowers/minimax/cobro-flow-r9/plan.md:7` promete `.superpowers/minimax/cobro-flow-r9/critica-codex-20261204.md`, pero el archivo no está presente.  
   **Corrección:** eliminar esa afirmación o generar el artefacto antes de marcar el plan como listo.

CRITICA: OBJECIONES
