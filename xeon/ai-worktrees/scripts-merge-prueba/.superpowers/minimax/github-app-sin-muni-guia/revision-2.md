**Revisión ronda 2: `github-app-sin-muni-guia`**

Sin ítems de cambio. No ejecuté nada: contrasté el diff, el árbol de trabajo, el código que la guía describe y `verificacion.txt`.

**Tarea 1, contra el plan**
- `docs/github-app/PASOS-CESAR.md:106-107`: la frase reemplazada es literalmente la del plan, y la antigua («Las dos herramientas lo rechazan si no es así») ya no está.
- `docs/github-app/PASOS-CESAR.md:131`: la fila `el token alcanza repositorios no pedidos` nombra los dos orígenes con el texto exacto del plan.
- No cambia nada más en la guía; ningún título `## …` fue tocado.
- `github-app/tests/pasos.bats:74-78`: el test 9 es idéntico al del plan y va al final del archivo.

**La guía dice la verdad sobre el código**
- `github-app/instalar-gh-app-secretos:57-60` solo valida el directorio, `client-id` y `clave.pem`; no lee ninguna lista de paquetes.
- `github-app/lib.sh:140-149`: `gha_paquetes` es quien valida la lista local con `gha_seguro`, y sus dos orígenes son los que nombra la fila de la tabla.

**El test prueba el comportamiento**
- Las tres aserciones calzan con el texto real de la guía, cada una en una sola línea física.
- El rojo registrado falla en la primera aserción (`pasos.bats`, línea 75), que es lo esperado antes del cambio.

**`verificacion.txt` (dato de MiniMax, coherente con el diff)**
- Rojo de la tarea 1: salida 1.
- Verde de la tarea 1: 80 de 80, salida 0, con el test 9 incluido.
- Final del plan: 80 de 80 y `2 files changed, 9 insertions(+), 2 deletions(-)`, que coincide con el commit `94efd68`.
- Los dos ítems de la revisión 1 están corregidos: hay una corrida final con `red-team-fuzzer` (0 alto, 0 medio) y `universal-pattern-detector --with-semgrep` (0 hallazgos), salida 0.
- `universal-pattern-detector` analizó 0 archivos porque el diff es shell y Markdown; eso no es un fallo, pero tampoco aporta cobertura.

**Seguridad y alcance**
- El cambio es de documentación y un test con `grep`: no hay secretos ni valores sensibles en el diff, ni superficie nueva.
- Fuera de la guía y el test solo hay evidencia del carril en `.superpowers/minimax/github-app-sin-muni-guia/`; `lib.sh`, `gh-app-token`, `instalar-gh-app-secretos` y `entidades.bats` no fueron tocados.
- Los tres commits no llevan atribución a IA.

VEREDICTO: APROBADO
