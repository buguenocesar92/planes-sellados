# ESTADO (pausa 6-dic): carril 0020 (contexto app.prospect_uuid, panel sin credencial, registro fijado por SHA en ci.yml)
- r1, r2 y r3: los tres se cortaron en el rojo de la tarea 1 por la cola de carga-segura. Ninguna implementación.
  Queda sin versionar tests/Feature/Registry/ContextoDelRegistroTest.php (literal del plan). Rama
  fix/registro-0020-contexto en e6e485e (antes, fusionar origin/develop).
- **Siguiente paso: r4** = copia de este plan (con dos críticas de Opus incorporadas). Patrón A/B recomendado: el
  constructor (sonnet headless) edita por tarea y el arquitecto corre rojo y verde sin timeout. Revisa Copilot cuenta 2.
- Decisiones ya tomadas:
  - nada de ops_reader en el portal; el panel falla visible;
  - dev-00 construye `v_panel_tenants` y `portal_panel_reader` en hefesto-registro (contrato confirmado);
  - después del merge, borrar la variable de repo HEFESTO_REGISTRO_REF.
