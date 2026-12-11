No sigue pendiente ningún ítem de la revisión anterior: la ronda 2 aprobó sin observaciones.

**Lo que está bien:**
- Se quitó el atajo de dependabot en `ci.yml:9` y en `pages.yml:23`. Quedó solo `vars.RUNNER_CI == 'xeon'` y el resto de la expresión no cambió.
- El paso que corre la política está en el lugar exacto que pide el plan: después de `checkout` y antes de `setup-node`.
- Los 8 casos de aceptación del plan siguen intactos en el test.
- Ningún cambio sale del alcance del plan; la diff solo toca 4 archivos.
- Sin secretos en el código.
- `verificacion.txt` tiene todo lo que pide el plan:
  - el rojo (dos «FALLO … dependabot»);
  - el verde;
  - `actionlint` y `shellcheck` con salida 0;
  - los dos escáneres limpios;
  - `gh pr checks 18` todo `pass`, con el HEAD del PR igual al HEAD local.
- El guion ya no coincide con el «contenido exacto» del plan. La diferencia viene de lo que pidieron las rondas anteriores y es aceptable.

**Problema introducido en esta ronda (commit 9e4afb8):**

1. **`scripts/check-workflow-runners.sh:59` y `:66`: la política vuelve a poder fallar abierta.**
   - **Qué está mal:** el `awk` abre una «cadena entrecomillada» ante cualquier `"` o `'` que siga a un carácter no alfanumérico, en cualquier parte de la línea. En YAML las comillas solo delimitan un escalar cuando son su primer carácter. Dentro de un escalar plano, `echo "hola` o `Rock 'n roll` es YAML válido.
   - **Efecto:** con esa comilla suelta, `q` queda abierto. Desde ahí, `if (dentro) next` se salta todas las líneas siguientes hasta otra comilla igual, incluida una clave `runs-on` real.
   - **Ejemplo:**
     ```yaml
     jobs:
       a:
         runs-on: ubuntu-24.04
         steps:
           - run: echo "hola
       b:
         runs-on: [self-hosted, xeon-ci]
     ```
     GitHub manda el job `b` a un runner propio y el guion responde «Política de runners OK».
   - **Por qué importa:** contradice el objetivo del commit 37d6163 («la política no puede fallar abierta»). El guion del plan, que trabajaba línea por línea, no tenía este hueco.
   - **Corrección esperada:**
     - En el bucle de caracteres del `awk`, abrir una cadena solo cuando la comilla está al inicio de un valor YAML. Para eso, una bandera `inicio_valor`:
       - vale 1 al empezar la línea (tras la sangría y los `- `);
       - vuelve a 1 tras `:` seguido de espacio y tras `[`, `{` o `,`;
       - pasa a 0 con cualquier otro carácter que no sea espacio.
       La condición actual `prev !~ /[A-Za-z0-9]/` se reemplaza por `inicio_valor`.
     - Como red de seguridad, si al terminar el archivo `q != ""`, el guion debe fallar (`FALLO: <archivo>: cadena sin cerrar`, salida 1) en vez de dar OK.
     - Agregar en `scripts/check-workflow-runners.test.sh`, antes del `printf` final (línea 206), un caso de regresión con exactamente el YAML de arriba que espere salida 1 y el texto `fuera de vars.RUNNER_CI`:
       ```bash
       caso_yaml comilla_suelta '…'
       esperar 1 'fuera de vars.RUNNER_CI' "$tmp/comilla_suelta"
       ```
     - Con el guion actual, ese caso debe registrarse en rojo con `verificar.sh … --rojo` antes del arreglo.
     - Los casos `cadena_multilinea`, `en_comando`, `en_comando_flujo`, `comentario_inline` y `escalar_bloque` deben seguir pasando.

VEREDICTO: CAMBIOS
