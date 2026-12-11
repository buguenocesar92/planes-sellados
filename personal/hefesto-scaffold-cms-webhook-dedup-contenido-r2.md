# hefesto-scaffold — cms-webhook-dedup-contenido-r2 (10-dic-2026)

- Rama `feature/cms-webhook-firma-dedup-r2` (7 cherry-picks sobre `8b0321ca`): firma v2 + dedup por contenido (409).
- Plan no estaba sellado en el estado del arnés: sellado forzado (como documenta el plan) sobre su base.
- Bloqueo en Tarea 1 por error de forma del plan (greps de «motivo» sobre salida de Pest con ANSI): instrucción del arquitecto con variante sin colores; compuerta apagada documentada.
- Revisión Opus: r1 CAMBIOS (compuerta), r2 CAMBIOS (faltaban los 8 verdes de la Tarea 2; el constructor había dicho que estaban), r3 APROBADO.
- PR #273 a develop, **sin merge** (firma de webhooks). **CI no corre: la PR choca con develop en `CHANGELOG.md`** (develop avanzó). Falta `ci-github.sh` + `CASOS-OK` (tests Feature del dedup no han corrido en ninguna parte). Requiere re-plan `-r3`: traer develop y resolver CHANGELOG.
- Solapa con PR #272 (misma firma v2).
