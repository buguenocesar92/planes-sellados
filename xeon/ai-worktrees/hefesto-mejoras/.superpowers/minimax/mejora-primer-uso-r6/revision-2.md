Encontré un problema: la evidencia de CI no corresponde al commit que estoy revisando.

**Lo de la revisión anterior sigue en pie.** Esa ronda aprobó sin observaciones y el merge no revirtió nada de lo que exige el plan:
- `tests/Generador/PhpstanSinSilenciosNuevosTest.php:86` mantiene `presets/modulos/requerimientos/config`. Además, `phpstan.neon` coincide con el test: tiene una sola entrada en `ignoreErrors` y la ruta excluida en `:104`.
- `resources/views/components/sitio/pie.blade.php:39` sigue usando `__('sitio.hecho_con')`.
- `app/Filament/Pages/PerfilDeInstitucion.php:50-58` sigue tomando el título y la etiqueta de navegación del catálogo `perfil.*`.
- `tests/Feature/Rendimiento/UltimoUsoDelTokenTest.php:63-66` y `:89-92` conservan `travel(1)` y el comentario exacto en los dos tests.

**Qué trae el diff incremental.** Es solo `d4a2d41f`, el merge de develop `7e0a11eb` hecho por César. Trae las PR #182 (traductor), #272 y #273 (webhook CMS) y #257 (dependabot). MiniMax no tiene commits nuevos y no hay cambios sin commitear ni archivos sin rastrear. No veo trabajo del constructor fuera de alcance. En la resolución del conflicto, `phpstan.neon` se quedó con la versión de esta rama. Por eso ya no está la entrada `reportUnmatched: false` de la consola Inertia que traía `bb15f355`.

## CAMBIOS

1. **`.superpowers/minimax/mejora-primer-uso-r6/verificacion.txt:178-194`: la prueba de CI es de un commit anterior.**
   - **Qué está mal:** la única ejecución de `ci-github.sh` es sobre `dc7dfc8` («ci-github: Hefesto-spa/hefesto-scaffold@dc7dfc8: 14 checks…»). El HEAD de la rama ahora es `d4a2d41f`, un merge que suma miles de líneas en `generador/`, `data-py/`, `app/Services/HeadlessApi/`, migraciones y workflows (`data-py.yml`, `generador.yml`), y que además resolvió a mano el conflicto de `phpstan.neon`.
   - **Por qué importa:** el objetivo del plan es dejar en verde el CI de la PR #208. El verde de las Tareas 2 y 3 depende solo de `ci-github.sh` (plan, «Reglas para el constructor»). Hoy no hay ninguna prueba de que `Pint + Pest`, `Pint + PHPStan + audit` y los dos jobs `Proyecto generado (mariadb|postgres, stan + test)` pasen en el commit actual. Ese punto incluye `PhpstanSinSilenciosNuevosTest` y el PHPStan completo, ahora que el código del traductor convive con el `phpstan.neon` de la rama.
   - **Corrección esperada:** con `d4a2d41f` publicado en `origin/feature/mejoras-nucleo-specs`, correr `env -C /home/cesar/ai-worktrees/hefesto-mejoras bash $S/verificar.sh mejora-primer-uso-r6 final 'bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'`. El bloque debe terminar con `exit=0` y con la línea «ci-github: Hefesto-spa/hefesto-scaffold@d4a2d41: N checks, 0 no verdes, 0 pendientes».
   - **Si algún check falla:** abrir una ronda nueva con un diagnóstico de los fallos del merge, sin tocar el alcance de este plan.

VEREDICTO: CAMBIOS
