Revisé el plan contra el código de la rama. Las citas del diagnóstico son correctas:

- `ci.yml:15-20`
- `compose.yaml:4,14,16,21,33-35`
- `ops/start.py:15-16`
- `README.md:17-18,29,31`

El bloque YAML de la Tarea 2 cuadra con la sangría que pide el test de CI. El rojo de la Tarea 1 con el `.gitkeep` también funciona: `kit.json`, la CI y el README fallan por aserción. Quedan tres huecos en el test literal.

1. **La rama falsa del IF `Es UUID` puede quedar sin conectar y el test pasa igual** (plan:609-618). Las dos comprobaciones de la salida falsa están dentro de `for (const c of w.connections[ifs[0].name]?.main?.[1] ?? [])`. Si esa salida está vacía, el bucle no corre. El test de grafo (plan:272-278) tampoco lo detecta, porque sin el nodo `Aviso genérico` no hay ningún nodo suelto.
   - **Efecto:** las llamadas con el secreto válido pero sin UUID se descartan en silencio. Así se pierde la alarma de «posible secreto filtrado» que piden U6 y S4.
   - **Corrección:** antes del bucle, en el test de la ronda 3, agregar:
     ```js
     const falso = (w.connections[ifs[0].name]?.main?.[1] ?? []).map((c) => c.node);
     assert.deepEqual(falso, ['Aviso genérico'], 'IF falso → Aviso genérico');
     ```

2. **Ningún test comprueba las claves de `Config`** (plan:387-396 y 949-953). El test solo exige que `Config` tenga literales y vaya justo después del disparador. Si falta `aviso_para`, el `toEmail` (`$('Config').first().json.aviso_para`) queda vacío. Si falta `panel_url`, el enlace sale vacío. Si falta `base_url`, la URL del HTTP queda rota. Con cualquiera de esas faltas, todos los tests siguen en verde. Además, el correo de `vigilancia-con-error` puede omitir el enlace al panel sin que nada falle (plan:527 solo pide `$json.ids`).
   - **Corrección:** agregar al test de la ronda 7 (plan:560):
     ```js
     for (const [f, claves] of [['pagina-cambio.json', ['aviso_para', 'panel_url']], ['vigilancia-con-error.json', ['aviso_para', 'base_url', 'panel_url']]]) {
       const cfg = leer(f).nodes.find((n) => n.name === 'Config');
       const a = Object.fromEntries((cfg?.parameters?.assignments?.assignments ?? []).map((x) => [x.name, x.value]));
       assert.deepEqual(Object.keys(a).sort(), claves, `${f}: claves de Config`);
       assert.equal(a.aviso_para, 'REEMPLAZAR@example.cl');
       for (const k of ['base_url', 'panel_url']) if (k in a) assert.equal(a[k], 'https://REEMPLAZAR', `${f}: Config.${k}`);
     }
     ```
     Agregar también `assert.match(JSON.stringify(avisos[0].parameters ?? {}), /\$\('Config'\)\.first\(\)\.json\.panel_url/, 'el resumen lleva el enlace al panel');` en el test de `vigilancia-con-error`.

3. **El test se contradice con `stickyNote`.** `TIPOS_PERMITIDOS` lo admite (plan:214), y tanto el test de grafo como el de minimización lo tratan como legítimo. Pero el test `kit: typeVersion fija` (plan:622-626) rechaza todo tipo que no esté en `TV`, y el test de la tabla de nodos del README (plan:436-438) exige una fila para cada nodo, `stickyNote` incluido. Un constructor que agregue una nota de documentación, cosa que la lista blanca permite, ve fallar dos tests sin una regla que lo explique.
   - **Corrección:** cerrarlo de forma explícita. Hay dos caminos:
     - (a) Quitar `'stickyNote'` de `TIPOS_PERMITIDOS` y agregar a «Especificación vigente» la línea «sin nodos `stickyNote`».
     - (b) En los dos tests mencionados, saltar los nodos con `n.type === 'n8n-nodes-base.stickyNote'`.

   Recomiendo (a), porque es más simple y deja el JSON más corto.

CRITICA: OBJECIONES
