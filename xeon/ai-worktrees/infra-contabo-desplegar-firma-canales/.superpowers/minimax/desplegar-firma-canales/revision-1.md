**Revisión ronda 1 — `desplegar-firma-canales`** (diff `a318168..98d3688`, 5 commits)

No hay ítems de CAMBIOS: lo implementado cumple el plan y la evidencia coincide con el diff.

**Contraste diff ↔ plan**
- **Tarea 1 (firma):** `isla-desplegar` coincide con la referencia: ruta fija de `desplegar.json`, guarda de modo test, `conf_confiable`, excepción con vencimiento, compose con `<slug>-app:<etiqueta>` desde una sola llamada a `config`, y contador en `avisar`. `islas-vigia` admite las etapas nuevas e `ISLA_FIRMA_SALTADA`. En `tests/isla-desplegar.bats` solo cambian `setup()` y `buzon()`.
- **Tarea 2 (smoke):** `smoke()` corre sin shell y con `timeout`, `detalle` no pasa de 200 caracteres, `smoke.json` se escribe en el sitio y no sigue enlaces.
- **Tarea 3 (rol):** `desplegar.json.j2`, las validaciones `ISLAS_FIRMA` / `ISLAS_SMOKE`, cosign 3.1.6 con los sha256 del plan y el estado común root 0755 están como se pidió.
- **Tarea 4 (canales):** `isla-canal` e `islas-canales` son idénticos a la referencia. El token va solo en `GH_TOKEN` de cada llamada a `gh`, la isla mide con `env -i`, y `.propuesto` se escribe solo con un PR abierto confirmado.
- **Tarea 5:** `canales.yml`, las tres plantillas, defaults, validación del token con `no_log`, Makefile y README están según el plan. En `vars.yml` solo entra el bloque `islas_firma_saltar`, con `hasta: 2026-12-29` (commit del 29-nov + 30 días). `islas_canales_activo` sigue en `false`.
- **Tests:** los seis `.bats` y los cuatro stubs son los del plan, sin aserciones adaptadas.
- **Alcance:** no se tocó el runbook, `islas_lista`, `roles/islas-hermes`, `roles/alertas*`, `.gitleaks.toml` ni sops. No hay secretos en código; los tokens de test se arman con `printf`.

**Verificación (`verificacion.txt`)**
- Los rojos de las tareas 1 a 5 fallan por la causa esperada (17/19, 7/9, plantilla ausente, código 127, defaults ausentes).
- Los verdes de las tareas 1 a 6 y las tres entradas `final` terminan con `exit=0`, con los conteos del plan (18 + 19 + 9 + 7 + 15 + 11).
- El test de los 30 días corre sin «skip» después del commit.
- La reverificación sobre `98d3688` también está en verde.
- No leí las líneas 992–1099 del archivo (el listado de la corrida `final` de bats); su cierre sí lo vi con `exit=0`.

**Observaciones no bloqueantes**
1. `roles/islas/files/islas-vigia:15` suma `# shellcheck disable=SC1091`, una línea más que la única prevista por el plan. Es lo que hace pasar el comando de verificación 3 de la tarea 1 (el primer intento quedó en `exit=1` por el SC1091 informativo preexistente, y el reintento en 0). Está explicado en el commit `d16ca7c` y no cambia comportamiento.
2. `universal-pattern-detector` reporta «0 archivos analizados»: su resultado limpio no prueba nada en este repo. `red-team-fuzzer` sí analizó 28 archivos, sin hallazgos.
3. Riesgo operativo ya declarado en el plan: si portal, control y calify no publican imagen firmada antes del 2026-12-29, dejan de poder desplegarse hasta renovar la fecha en un PR.

VEREDICTO: APROBADO
