Ya revisé el plan contra el código real. Ninguna objeción bloquea la construcción.

**Comprobado en el repo:**
- **Runbook.** Los textos que el plan manda reemplazar están tal cual en `docs/INSTALACION.md`:
  - el recurso `"Docker Compose"` (`:30-31`);
  - el salto de numeración 2 → 4 → 5 → 6 (`:32-38`);
  - `httpd started` (`:57`);
  - el párrafo de `list_db` (`:65-66`);
  - la línea de Coolify en §0 (`:21`), justo antes de donde va la GitHub App.
- **Docstring.** `compose/render_odoo_conf.py:3-4` coincide con el reemplazo. La palabra «montada» solo aparece en la línea 3, así que `! grep -q "montada"` sirve y `numstat 2/2` es correcto. `os.execv` está en `:50`, como prevé la nota de la verificación final.
- **Conteo de tests.** Hay 22 (6 + 8 + 7 + 1). El ancla `self.assertIn("id -un", texto)` está en `tests/test_odoo_conf_seguro.py:232`, dentro del método indicado.
- **Rojo.** La primera aserción nueva (`assertNotIn('New Resource → "Docker Compose"')`) falla con el runbook actual. Así sale «22 tests, failures=1» y se cumple la condición en rojo.
- **Verde.** Cada aserción tiene su texto en los reemplazos de la Tarea 2:
  - «oculta el gestor web de bases» y «Odoo rechaza sus operaciones» quedan en líneas distintas, pero cada aserción busca su frase entera dentro de una sola línea;
  - `\n4. Monta el repo` y `\n5. Domain del servicio \`odoo\`` salen del cambio de número;
  - «GitHub App de Coolify», «Private Repository» y «HTTP service (werkzeug) running» también quedan escritas.
- **Log de arranque.** `compose/odoo.conf:15` tiene `workers = 4`, así que el mensaje `HTTP service (werkzeug) running` es el que corresponde.
- **`list_db`.** `compose/odoo.conf:8` tiene `list_db = False`, así que el texto nuevo describe el estado real.
- **Lint.** `ruff` usa las reglas por defecto (sin E501). La línea 4 del docstring ya era larga y no rompe nada.
- **Seguridad.** No aparecen valores de secretos ni comandos de red o Docker. El alcance se limita a tres archivos, y el constructor no puede saltarse los hooks.

**Observaciones menores (no bloquean):**
- El test no comprueba directamente `3. Build Pack` ni que haya desaparecido `6. Domain`. Lo cubren de forma indirecta `assertNotIn("\n4. Build Pack")`, la aserción positiva de `5. Domain` y los `grep` de la verificación en verde.
- El cambio del docstring solo lo comprueban los `grep` y el `numstat` de `verificar.sh`, no un unittest. Basta para un cambio de texto.

CRITICA: SIN_OBJECIONES
