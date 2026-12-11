**Revisión de `github-app-sin-muni-guia2`, ronda 1: sin ítems de CAMBIOS.**

**Cumplimiento del plan (Tarea 1)**
- `github-app/tests/pasos.bats:74-81`: el test 9 es idéntico, carácter por carácter, al del plan (normalización con `tr -s`, dos `grep -qF` literales y dos negaciones).
- `docs/github-app/PASOS-CESAR.md:131`: la celda derecha es exactamente el texto exigido y conserva el formato de tabla. Es el único cambio en la guía (1 línea).
- La nueva redacción es fiel al código: `github-app/lib.sh:247-249` pide el token acotado a la lista y `lib.sh:279-283` compara los repos del token devuelto con la lista por igualdad exacta (sobran o faltan).
- La frase que exige la primera aserción ya existía en `PASOS-CESAR.md:106-107`, partida en dos líneas, así que la normalización de espacios es efectivamente necesaria.

**Los tests prueban el comportamiento**
- El rojo es legítimo: falló en la línea 79, la aserción del texto nuevo, y no por un error de sintaxis; las dos primeras aserciones ya pasaban.
- Los mutantes del diagnóstico quedan cubiertos: «las dos herramientas validan paquetes.txt» rompe el literal de la línea 77, y `ruta-equivocada/paquetes-<entidad>.txt` rompe el de la línea 79.

**Verificación (`verificacion.txt`, contrastada con el diff)**
- Están los tres bloques con los comandos exactos del plan: rojo `exit=1`, verde `exit=0` con 80/80, y final `exit=0` con bats 80/80 más los dos escáneres sin hallazgos.
- El test 37 del listado lleva el título nuevo, coherente con el diff.
- `universal-pattern-detector` reporta «0 archivos analizados»: es lo esperado en un repo de shell, no es evidencia de nada ni un fallo.
- No hay ningún `CARGA_*` en los comandos.

**Seguridad y alcance**
- No se tocó código (`lib.sh`, `gh-app-token`, `instalar-gh-app-secretos`) ni otros tests. No hay secretos, rutas municipales ni mezcla de entidades en el texto nuevo.
- El commit `306c40b` toca solo los dos archivos permitidos y lleva el mensaje del plan.
- Observación no bloqueante: el commit `530f063` añade `.superpowers/minimax/github-app-sin-muni-guia/revision-3.md`, evidencia del carril anterior, con el contenido duplicado (el veredicto aparece dos veces). No afecta a esta tarea; conviene mirar por qué ese archivo se escribió dos veces.

VEREDICTO: APROBADO
