# venta-puestos — estado al pausar (3-dic-2026)

Orden de César (vía Brain, 3-dic): de muni solo siguen seguridad-graneros e inventario-graneros. venta-puestos queda PAUSADO.

## Producción
- SIN CAMBIOS. El #179 está en main y NO se desplegó.
- El run del 1-dic (46783829594) se forzó a cancelado; no corrió.
- El temporizador del dispatch del 3-dic a las 22:05 fue cancelado.

## main (e701e59b)
- #179 (release de develop) y #187 (release: el job deploy y los workflows manuales corren en `ubuntu-latest`, no en el runner del Xeon).
- Variables `DEPLOY_FIREBASE`, `DEPLOY_FUNCTIONS` y `DEPLOY_INDEXES` en true: un dispatch en main despliega hosting y reglas, luego índices y luego funciones.

## develop
- Además de lo que está en main: #188, con los textos de las leyes (Ley 19.628 vigente; Ley 21.719 desde el 15-oct-2027, según la Ley 21.855). Va en el próximo release.

## Al retomar
1. Despachar el workflow «CI/CD Ferias Graneros» en main, fuera del horario de venta. Después, `scratchpad/humo-179.sh <run_id>` o un humo equivalente: funciones listadas, 200 en ferias-graneros.web.app, en ferias.municipalidadgraneros.cl y en /inscripcion/prueba/, y el hash de reglas.
2. Avisar a Brain para que desregistre y apague `actions-runner-venta-puestos` (Xeon). Sigue activo, pero ningún workflow de main lo usa.
3. Release develop→main con el #188.

## Pendientes
- `FIREBASE_SERVICE_ACCOUNT` es un secreto de REPOSITORIO. Recrearlo como secreto del environment `production`, rotando la clave, y borrar el de repo. Lo hace César.
- Corregir el comentario de `ci-cd.yml`, que atribuye el secreto al environment.
- Decidir si se sube `CONSENTIMIENTO_VERSION` a v2. Exige cambiar firestore.rules (que exige 'v1') y la API, y desplegarlas juntas. Lo decide César.
- Quitar la rama `xeon-ci` de `RUNS_ON_CI` (con `RUNNER_CI=github` no se usa).
- Opcional: jsdom 31 (Dependabot #92) y Tailwind 4 (#94).
