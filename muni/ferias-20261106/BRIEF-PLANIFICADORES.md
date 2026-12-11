# Brief común para arquitectos (planes de la etapa 2, ferias Graneros)

Eres arquitecto: **solo planificas**, no editas código ni haces commits. Escribes UN plan sellable en español.

## Sistema
- Frontend + funciones: repo `muni-graneros/venta-puestos`. Código base de referencia (más reciente, con
  `app/functions/` ya creado): worktree `/home/cesar/Dev/muni/.worktrees/vp-venta-servidor-20261106` (rama
  `feature/claude-venta-servidor-20261106`, sobre la integración `feature/minimax-integracion-origin-main-2026-11-05`).
  Léelo en solo lectura. App en `app/` (Astro 5.18, React 19.2, Firebase 12.19, Tailwind 3.4, vitest 5, Node ≥22).
  Funciones en `app/functions/` (firebase-functions v2, `southamerica-west1`, núcleo puro + handler, copia verificada
  `compartido/`). Reglas `app/firestore.rules`. Roles: devs, admin (permisos granulares), vendedor (ferias asignadas),
  alcalde (solo lectura).
- API Laravel 13/PHP 8.5: `/home/cesar/Dev/muni/.worktrees/api-integracion-20261106` (inscripciones públicas,
  confirmación, panel de inscritos, correo institucional, Sanctum). Solo si tu frente lo toca.
- Contrato canónico: `docs/CONTRATO-CANONICO-FERIA-VENTA-LARAVEL-2026-11-06.md` del repo front.
- Catálogo funcional (qué existe de verdad): `/home/cesar/Dev/reports/muni/ferias-20261106/catalogo-funcional.md`.
- **Decisión de arquitectura obligatoria:** `/home/cesar/Dev/reports/muni/ferias-20261106/ADR-001-backend-funciones.md`
  (léela completa y cúmplela: todo validado en backend vía funciones callable, reglas que niegan la escritura del
  cliente, bandera `PUBLIC_FUNCIONES_ACTIVAS`, Blaze aún no activo).
- Restricción conocida: las Rules ya superan el presupuesto de 1.000 expresiones en el camino de venta; **no agregues
  expresiones a ese camino**. Cortes tempranos y baratos.
- Emulador: el puerto 8380 lo ocupa un contenedor ajeno; las verificaciones con emulador usan config temporal fuera del
  repo y `flock /tmp/claude-1000/emulador-ferias.lock` (ver `/tmp/claude-1000/vp-venta-servidor/emu-exec.sh` y
  `funciones-emu.sh` como ejemplo).
- Calidad: WCAG 2.2 AA, sin PII en logs/historial, RUT parcial en vistas, mensajes en español con texto exacto.

## Formato obligatorio del plan (si no cumple, no se sella)
1. `# Plan: <título>` + instrucciones al constructor: registrar cada verificación con
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh <slug> <N|final> [--rojo] '<cmd>'`;
   commits `git commit --only -- <rutas>` (si hay archivos nuevos, `git add` de esas rutas exactas antes), mensajes en
   español, convencionales, sin atribución a IA; versiones exactas con `npm view`.
2. `## Diagnóstico` con archivo:línea reales (léelos).
3. `## Patrones de diseño (Refactoring Guru)` con exactamente `- ¿La solución amerita un patrón de diseño? **No**, <razón>.`
   o **Sí** con nombre, regla de conveniencia (`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh patron <nombre>`)
   y enlace https://refactoring.guru/… (solo con ≥3 casos concretos o acoplamiento probado).
4. `## Tarea 1` … `## Tarea N` (**máximo 6**): archivos exactos, firmas y contratos exactos, **TEST COMPLETO** en
   bloque de código (falla antes, pasa después), comando de verificación y salida esperada, criterios de aceptación.
5. Última tarea = verificación final: `cd app && npm run test:unit`, tests de funciones, comparación de reglas contra
   la línea base (sin fallos nuevos), `npm run build`, `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`.
6. `## Fuera de alcance`.
7. Última línea exacta: `PLAN_LISTO`.

Escribe el plan en `/home/cesar/Dev/reports/muni/ferias-20261106/planes/<slug>/plan.md`. Al terminar responde en
≤150 palabras: ruta, nº de tareas, decisiones y riesgos para el arquitecto jefe.
