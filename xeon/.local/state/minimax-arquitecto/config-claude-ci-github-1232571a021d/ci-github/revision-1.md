## Revisión de ci-github, ronda 1

**Contraste de `verificacion.txt` con el diff:**
- **Tarea 1.** El rojo sale con 127 porque el script no existía. Después vienen 30/30 en verde y shellcheck limpio.
- **Tarea 2.** En el rojo fallan los tests que esperan el aviso (1, 5, 6, 7 y 8). Pasan los que no deben dispararlo (2, 3, 4 y 9), que es lo esperado. Después vienen 48/48 en verde.
- **Tarea 3.** Pasan los dos comandos. La línea de `CLAUDE.md` coincide al carácter con la del plan y es el único cambio en ese archivo.
- **Final.** Pasan los 468 tests de bats con `exit=0`, y los dos escáneres no reportan hallazgos.

**Lo que se cumple:**
- **Tests.** Cubren los 24 casos del plan más las precisiones: 12b cuenta las 2 llamadas a `commits/`, el 13e usa `GIT_CEILING_DIRECTORIES`, el 22 corre sin `jq` con `timeout` por ruta absoluta y el 23 comprueba el host fijo también en `auth token`. Todos usan `--intervalo 0` y `--timeout` de 5 o menos.
- **Script.** Respeta el orden de salidas de la precisión 19. El commit se reintenta en cada vuelta y el agrupado se hace por `name` y mayor `id`. Los estados clásicos se quedan con el primero de cada `context`, y la URL ausente se imprime como `-`.
- **Aviso en `sellar`.** Está entre `sellar_plan` y el `echo SELLADO`, con `|| true`, y se emite una sola vez por stderr.
- **SKILL.md.** La sección trae la tabla de siete códigos, el flujo del coordinador y la línea de riesgo aceptado.
- **Alcance.** No se tocó `verificar.sh`, la compuerta ni el arnés.

**CAMBIOS:**

1. **`skills/minimax-con-arquitecto-claude/scripts/ci-github.sh:113-114`** (función `gh_api`). `GH_TOKEN="$token"` se pasa como **argumento** de `env`. Eso contradice la precisión 17 del plan («El token nunca va en argumentos. El token solo entra por el entorno»).
   - **Riesgo:** mientras `env` no hace `exec` de `gh`, el token aparece en `/proc/<pid>/cmdline` y en `ps`, que cualquier usuario del host puede leer. El test 17 no lo detecta porque solo registra los argumentos de `gh`, no los de `env`.
   - **Corrección exacta:** poner la asignación como prefijo del comando, para que llegue en el entorno de `env` y no en su argv:
     ```bash
     GH_TOKEN="$token" env -u GH_HOST -u GH_ENTERPRISE_TOKEN -u GITHUB_ENTERPRISE_TOKEN -u GITHUB_TOKEN \
       gh api --hostname github.com "$@" >"$salida" 2>"$errores"
     ```
   - **Test que lo cubra:** agregar a `tests/ci-github.bats` un caso que ponga un `env` falso al frente del `PATH`. Ese `env` registra su `"$*"` en un log y luego hace `exec /usr/bin/env "$@"`. El test comprueba que ese log no contiene `tok-` y que el resultado sigue siendo 0.

VEREDICTO: CAMBIOS
