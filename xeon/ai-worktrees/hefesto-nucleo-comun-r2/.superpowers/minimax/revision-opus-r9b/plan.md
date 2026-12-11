# Pedido de revisión de código — nucleo-comun-r9b, Tareas 1 a 3 (bde7e04a, e0a5d5de, 986ff605), 4-dic

Solo lectura. Construyó Codex por la opción B; revisa Claude (Opus), otra casa. Brain/César: en zona sensible
construye Codex y revisa Opus.

- Diff: `git diff aed9a113..986ff605` (Tareas 1 a 3). La Tarea 4 se construyó en nucleo-comun-r9c (db0d6677) y se revisa
  por el arnés en ese slug; no es parte de este pedido.
- Plan sellado: `.superpowers/minimax/nucleo-comun-r9b/plan.md` (diagnóstico: los 6 hallazgos de Codex en
  `.superpowers/minimax/revision-codex-212/revision-codex.txt`).
- Evidencia: `.superpowers/minimax/nucleo-comun-r9b/verificacion.txt`. T1, T2 y T3 tienen rojo por su motivo, verde,
  pint y commit. El rojo de T4 quedó rechazado (`rojo=1 exit=0`), y el bloqueo se apartó como
  `bloqueo-plan-t4-clave-indice-1139.md`. Por eso r9b no tiene escáneres finales: corrieron en r9c sobre el HEAD que incluye
  estas tareas.

Verifica contra el plan y el código real:
1. Outbox: el handler corre con `TenantDelMensaje` y el resolutor anterior se restaura siempre (finally); un mensaje sin
   handler cuenta como fallo y nunca se marca entregado; docblocks de `procesarPendientes` y `alRecibir`.
2. IndiceDeBusqueda: mensajes fijos sin el valor, RUT sin excepción previa, correo sin ningún espacio, UTF-8 inválido
   rechazado con mensaje fijo.
3. Fixture: rut y correo con CifradoCast; el test descifra la fila cruda.
4. Tests que pasarían en falso, regresiones en otros tests, PHPStan nivel 8, seguridad (tenant, PII).
No objetes estilo. Por hallazgo: qué, archivo:línea, por qué, corrección.
Última línea exacta: REVISION: APROBADO o REVISION: CAMBIOS.
