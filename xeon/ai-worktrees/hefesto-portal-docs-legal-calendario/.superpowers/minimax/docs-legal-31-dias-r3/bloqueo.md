# Bloqueo: docs-legal-31-dias-r3 (tarea 1, paso rojo)

Motivo: `verificacion.txt` tiene un bloque `VERIFICAR inicio` sin su `fin` (una corrida anterior se cortó). El plan
dice: «Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin … escribe bloqueo.md … y PARA». Por eso no
se continúa.

Error literal de `verificar.sh` (salida 65, no se anexó nada):

```
verificar.sh: bloque abierto en verificacion.txt (línea 1: ### VERIFICAR inicio tarea=1 rojo=1 cmd=~/bin/carga-segura portal-docs-legal-31-dias-r3-pest -- ~/.local/state/portal-pest/pest.sh /home/cesar/ai-worktrees/hefesto-portal-docs-legal-calendario sistema_def_docs31_test tests/Feature/Legal/BorradoresLegalesPlazosTest.php): la verificación anterior se cortó. No se anexa nada: rehaz con un slug r2 y evidencia desde cero.
```

Estado al parar:
- `verificacion.txt` sin tocar (1 línea). No se editó, borró ni movió.
- Test `tests/Feature/Legal/BorradoresLegalesPlazosTest.php`: presente, sin versionar, con el contenido literal del plan.
- Ningún reemplazo de texto aplicado en `resources/legal/borradores/`. Sin commits. Sin push, PR ni merge.

Lo que haría falta decidir: el mensaje sugiere «rehacer con un slug r2», pero el plan sellado fija el slug
`docs-legal-31-dias-r3` y prohíbe editar la evidencia. Cambiar el slug o recortar el bloque abierto requiere una
decisión del arquitecto (un plan r4 sellado o una corrida de limpieza autorizada), no del constructor.
