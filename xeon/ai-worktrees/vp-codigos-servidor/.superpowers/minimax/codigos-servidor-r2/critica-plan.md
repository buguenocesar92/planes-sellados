Encontré 3 objeciones. La más grave es la 1: con el orden de pasos que da el plan, `revisar` rechaza la entrega sin llegar a revisarla. El resto del plan se sostiene contra el código real:
- Los scripts del r2, el anexo y los nombres completos de los tests que esperan los rojos coinciden con `sesionGuardia.test.js:37,44`, `emitirCodigoSesionRevocada.test.js:46-63` y `codigoSesionRevocadaCliente.test.js:62-108`.
- El diagnóstico de `FILTROS` cuadra con `relojDeMediodia.mjs:125-128,145`.
- La compuerta (`comprobar-entrega.sh`, reglas 3, 4, 5 y 8) acepta la forma de las etiquetas, los comandos repetidos y los escáneres.

1. **El `base.txt` que pide el plan lo pisa `sellar`, y entonces `revisar` rechaza la entrega.** El plan dice (línea 43) que «el arquitecto escribe esa base en `base.txt`». Pero `claude-arquitecto.sh:712`, dentro de `sellar_plan()`, hace `git -C "$REPO" rev-parse HEAD > "$STATE/base.txt"` sin mirar si el archivo ya existe.
   - Si el arquitecto escribe `aec74078…` antes de sellar, `sellar` lo reemplaza por `f8302b88…`, que es el HEAD actual.
   - El r2 no commitea nada, así que el diff contra esa base queda vacío. Entonces `revisar` agrega «No hay cambios desde la base … nada que revisar» (`claude-arquitecto.sh:1126-1129`) y sale con 2, una ronda tras otra.
   - **Corrección:** en «Base de revisión», decir el orden exacto. Primero `bash $S/claude-arquitecto.sh sellar codigos-servidor-r2`. DESPUÉS, `printf '%s\n' <base> > /home/cesar/.local/state/minimax-arquitecto/vp-codigos-servidor-2144321fc16b/codigos-servidor-r2/base.txt`. Por último, comprobarlo con `cat` antes de `revisar`. Agregar también: «si se vuelve a sellar (replan), hay que volver a escribir `base.txt`».

2. **La base `aec74078` le pasa al revisor unos 240 commits ajenos.** Con esa base, `revisar` genera `diff.patch` y `cambiados.txt` con todo lo que trajo `graneros/develop` (`claude-arquitecto.sh:1116,1119`). Copilot recibiría un parche enorme que no es de esta rama. Puede pasarse de contexto o aprobar sin leer lo que importa.
   - `22480c280c469b6af5caad313c205610b32fad68` es ancestro de HEAD (es `f5809d5^2`). Contra esa base, `git diff` da exactamente lo que el PR aporta a develop: 34 archivos, +1140 −219 según la r1. Ahí entran #119, la resolución de la fusión y los dos fixes. Es además la misma base que ya usan los escáneres.
   - **Corrección:** fijar `base.txt = 22480c280c469b6af5caad313c205610b32fad68` y reescribir el párrafo «Base de revisión» con esa base. Si el arquitecto quiere quedarse con `aec74078`, que lo justifique y avise que el diff incluye develop.

3. **El plan prohíbe tocar archivos versionados, pero dos de sus comandos lo hacen.** El Entorno (línea 142) prohíbe «editar, crear, borrar … cualquier archivo versionado», y la línea 146 dice que lo único que escribe el constructor es lo de `.superpowers/…`. Sin embargo, la Tarea 4 paso 3 y el final 1b corren `node scripts/ci/puertosLibres.mjs`, que reescribe `app/firebase.test.json` (un archivo versionado), y lo restauran con `git checkout -- app/firebase.test.json` en el `trap`.
   - Un constructor que sigue el texto al pie de la letra puede leer esto como una contradicción y frenar con `bloqueo.md`. O, al revés, puede tomarlo como permiso para tocar ese archivo fuera de esos comandos.
   - **Corrección:** agregar en el Entorno esta excepción literal: «Única excepción: `app/firebase.test.json` lo reescribe `puertosLibres.mjs` y lo restaura el `trap` (`git checkout -- app/firebase.test.json`) dentro del mismo `bash -c` de la Tarea 4 paso 3 y del final 1b. Fuera de esos dos comandos no se toca. Si queda modificado, es `bloqueo.md`; no se restaura a mano.»

CRITICA: OBJECIONES
