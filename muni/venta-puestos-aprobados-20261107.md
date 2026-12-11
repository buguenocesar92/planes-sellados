# venta-puestos / ferias-api — slugs aprobados (7-nov-2026)

- `vp-hotfix-formulario` (venta-puestos, base origin/main): formulario solo forasteros, comuna autocompletada local,
  configuración dinámica del espejo. Aprobado (Codex). PR #23 → main abierta; merge tras deploy de la API.
- `vp-reglas` (venta-puestos, base integración): reglas certificadas (83 fallos → 0), regla `personas` corregida
  (limpieza de PII de ventas anuladas), `igualALaVenta` restaurada, holgura medida (venta nueva 44, lote app 25,
  front viejo 9 aceptado). Aprobado.
- `api-textos-notificaciones` (ferias-api): textos y plantillas de correo versionados. Aprobado.
- `vp-plantillas-feria` (venta-puestos, base `feature/claude-venta-servidor-20261106`): duplicar una feria o
  crearla desde una plantilla guardada, con las dos callables de administración (plantillas_feria, escritura
  solo del servidor, lectura por municipio) y los tres diálogos del panel. Aprobado (Codex). Rama local, sin
  push ni merge (el plan no los pide).
