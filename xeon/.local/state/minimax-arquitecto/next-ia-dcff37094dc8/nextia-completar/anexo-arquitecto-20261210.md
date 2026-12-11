# Anexo del arquitecto al plan sellado v10 (10-dic) — Tarea 0, paso 2

**Hallazgo del constructor:** al reponer `TOLERANCIA_FONDO`, `[3b]` cae de 14 a 13 PASS en `#metodo`: el `<p>` del
rótulo «MÉTODO» (`CicloMigracion.astro:8`) es un bloque de 768 px y el texto ocupa ~60 px; los cinco puntos fijos del
muestreo (x = 0,12 / 0,5 / 0,88 de la caja del elemento) no caen sobre la tinta. En la línea base pasaba solo porque el
recurso «color contra fondo medido» no tenía tolerancia.

**Decisión: opción (b).** El arnés muestrea sobre la caja de la **tinta del texto**, no sobre la caja del elemento:
para cada elemento medido, `document.createRange()` sobre sus nodos de texto visibles y `getClientRects()`; los puntos de
muestreo se toman dentro de esos rectángulos (mismas proporciones 0,12 / 0,5 / 0,88 y mismo radio). Si el elemento no
tiene nodos de texto con rectángulos de área > 0, se mantiene el comportamiento actual.

Reglas:
- Es un cambio de **dónde** se muestrea, no de umbrales, ventanas, repeticiones ni de `TOLERANCIA_FONDO` (que se repone
  tal como dice el plan). `CicloMigracion.astro` sigue fuera de alcance.
- La lógica de elegir los puntos va en una función pura exportada en `scripts/tolerancia-fondo.mjs` (o un módulo hermano
  `scripts/puntos-muestreo.mjs`), con test vitest: dados rectángulos de texto `[{x:0,y:0,width:60,height:14}]` dentro de
  una caja de 768 px, todos los puntos caen dentro del rectángulo de 60 px; sin rectángulos de texto, devuelve los puntos
  de la caja del elemento. Fase roja antes del cambio.
- `verificar-visual.mjs` debe importar y usar esa función (comprobado en el test con `readFileSync`, igual que
  `decidirMedicion`).
- La verificación de la Tarea 0 sigue exigiendo `PASS [3b]` ≥ 14 (línea base) y no se puede bajar.
- El commit A incluye el módulo y su test.

Si aun así `#metodo` no se puede medir, parar y reportar.
