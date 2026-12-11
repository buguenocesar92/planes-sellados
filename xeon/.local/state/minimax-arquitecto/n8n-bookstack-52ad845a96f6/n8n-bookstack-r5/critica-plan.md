**Crítica del plan `n8n-bookstack-r5`**

Contrasté el plan con `ci.yml`, `compose.yaml` y `tests/*.bats`. Lo principal se sostiene:

- **CI:** la sangría del checkout es 8 en `.github/workflows/ci.yml:16-19`. Los rojos A y B (pasos 5 y 7) fallan por el motivo que el plan anuncia. Tras el reorden del paso 8, el test de CI y `parametros.py` (`s[0..3]`) quedan coherentes.
- **Zona horaria:** `APP_TIMEZONE: UTC` está en `compose.yaml:31`.
- **Bats:** los tests no dependen de `ci.yml` (`tests/receta.bats` solo mira compose, `.env.example` y catálogo). Reordenar el checkout no rompe la suite bats.
- **Correo:** las expresiones planeadas pasan la lista blanca del test. Los campos leídos son solo `id`, y Config queda excluida por el reemplazo de `workflows.test.mjs:382`.

Objeciones:

1. **Afirma «sin solape ni hueco» y no es cierto ante caídas (plan:47-48).** Hay hueco cuando se pierde una ejecución: n8n caído o reiniciado al minuto :05, o una cola atascada. El Schedule Trigger no recupera las horas perdidas, así que esa hora desaparece sin error. El README solo cubre el caso del correo fallido (Tarea 3, paso 5).
   **Corrección:** en el Diagnóstico, cambiar «sin solape ni hueco» por «sin solape; sin hueco mientras cada ejecución horaria corra». En la Tarea 3, paso 5, agregar: «si n8n no ejecuta una hora (caída o reinicio), esa hora no se recupera; revisar `/pages/recently-updated`». En la verificación de la Tarea 3, agregar `&& grep -qi "no se recupera" n8n/README.md`.

2. **Las garantías de `parametros.py` solo existen en local.** El CI solo corre `node --test`. Una edición futura del workflow podría reintroducir cualquiera de estos problemas y el CI seguiría verde:
   - la ventana con hueco;
   - quitar `filter[updated_at:lt]`;
   - conectar la rama false de `Hay cambios`.

   **Corrección:** en la Tarea 2, paso 8, agregar justo después de `- uses: actions/setup-python@v5` (y su `with`) el step `      - run: pip install pyyaml==6.0.3 && python3 n8n/test/parametros.py`. Agregar en `parametros.py` `assert s[4]["run"] == "pip install pyyaml==6.0.3 && python3 n8n/test/parametros.py", s[4]`. Ajustar «No tocar ningún otro paso» para permitir ese único step. Si se prefiere no tocarlo, declararlo en `## Fuera de alcance` como deuda explícita.

3. **La evidencia de `allowedHttpRequestDomains` se descarta (plan:648).** `... | head -1 | grep -q .` deja en `verificacion.txt` solo el código de salida, no qué archivo y paquete lo contienen. Sin embargo, el README debe «citar en qué paquete y versión apareció» (plan:573, 740), y el revisor no puede contrastarlo.
   **Corrección:** cambiar el final del comando a `| head -1 | grep .` (sin `-q`), para que la ruta quede impresa en la evidencia.

4. **`parametros.py` nunca se ve en rojo.** Se crea y solo se corre en verde (plan:654), lo que contradice la regla TDD de plan:87-89. Un `parametros.py` mal transcrito que no se ejecute contra un workflow erróneo no queda demostrado.
   **Corrección:** crear `parametros.py` antes del paso 3 de la Tarea 2 y correr `verificar.sh n8n-bookstack-r5 2 --rojo 'python3 n8n/test/parametros.py'`. Sigue un comando de motivo, `bash -c "python3 n8n/test/parametros.py 2>&1 | grep -q FileNotFoundError"`, antes de crear el workflow.

5. **Ningún paso prueba que el workflow funcione de verdad en n8n o BookStack.** Docker está prohibido y no hay instancia de prueba. Todo es contrato estructural. Hay tres riesgos reales sin probar:
   - la validación `strict` de `dateTime` con `updated_at` en microsegundos (`…000000Z`);
   - la codificación de `filter[updated_at:gte]` en la query;
   - que `Aggregate` no se ejecute con 0 ítems.

   **Corrección:** en «Tarea final», agregar que el informe diga literalmente «no ejecutado contra n8n ni BookStack reales; validación solo estructural». En el README (Tarea 3, paso 3), incluir una prueba manual de importación: ejecución manual con una página editada en la hora anterior y otra sin cambios.

6. **El asunto del correo es inexacto y la ventana es ambigua para quien lo recibe.** «en la última hora» (plan:604) describe en realidad la hora cerrada anterior, y el destinatario no sabe qué franja ni en qué zona horaria. Agregarla no lee campos del ítem, así que no choca con la lista blanca del test.
   **Corrección:** usar `subject: "=BookStack: {{ $json.id.length }} páginas actualizadas entre {{ $now.startOf('hour').minus({ hours: 1 }).toFormat('HH:mm') }} y {{ $now.startOf('hour').toFormat('HH:mm') }} ({{ $now.zoneName }})"` y ajustar el assert de `parametros.py:695` para que siga exigiendo `$json.id.length`.

CRITICA: OBJECIONES
