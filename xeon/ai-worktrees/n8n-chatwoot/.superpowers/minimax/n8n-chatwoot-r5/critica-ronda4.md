cuenta=cbuguenom3lla (Copilot cuenta 3, gh-copilot3) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T18:05:19-03:00 contexto: git archive HEAD 31c9c1e + .superpowers/minimax/n8n-chatwoot-r5/plan.md
---
- [FONDO] **Estado sin deduplicar** (reglas, líneas 82–97; test, 367–380): el test solo restringe nodos `Remove Duplicates`. Un aviso `estado` aún podría deduplicar con almacenamiento persistente en otro nodo (p. ej., una tabla o base de datos) y pasar. La prohibición debe cubrir el comportamiento, no solo ese nodo.
- [FONDO] **Lista blanca eludible** (líneas 327–343): se excluyen `fromEmail` y todas las lecturas desde `Config` antes de validar campos. Así pueden pasar expresiones con datos personales en `fromEmail` o datos sensibles canalizados por un nodo llamado `Config`; el test no comprueba que ese nodo solo contenga configuración estática.
- [FONDO] **CI no prueba que se use Node 22** (líneas 426–447): las aserciones revisan texto y orden, no el YAML ni si el paso se ejecuta. Añadir `if: false` a `setup-node` conserva las líneas que el test acepta, pero deja el test corriendo sin configurar Node 22.
- [FONDO] **La comprobación de documentación del README es superficial** (líneas 415–424): basta con una fila que empiece por `endpoint` y cualquier URL que no sea de n8n; no exige que cada endpoint usado tenga su propia URL oficial y versión asociadas. Un README incompleto o con una URL irrelevante pasa.

CRITICA: OBJECIONES
--- rc=0
