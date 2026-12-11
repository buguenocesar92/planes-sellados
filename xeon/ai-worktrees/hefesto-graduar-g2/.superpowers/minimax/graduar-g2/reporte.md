# Reporte graduar-g2 — ronda de corrección 1

Revisión 1, ítems 1 y 2 (tarea 6, phpstan):
- El comando literal del plan, `phpstan analyse --memory-limit=2G --no-progress generador/Graduar`, sale con 1 por
  un error ajeno al código: «Ignored error pattern … presets/inertia-react/archivos/app/* was not matched». Ese
  `ignoreErrors` de `phpstan.neon` no calza al analizar solo `generador/Graduar`. No lo causa este carril.
- No se tocó `phpstan.neon` (fuera de alcance). Se retiró la marca del comando literal (`VERIFICAR-RETIRADO`, salida y
  exit intactos) y se corrió, para la tarea 6, `phpstan analyse --memory-limit=2G --no-progress` sobre todo el
  repositorio: `[OK] No errors`.
- Deuda: si el plan quiere el comando acotado, hay que arreglar ese `ignoreErrors` en otra rama.
