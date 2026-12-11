## Revisión ronda 2: dependabot-runners-github

Lo de la ronda 1 quedó corregido. El rojo era el `ci-github.sh --timeout 600` (exit 124), que tenía un job pendiente. En `verificacion.txt` ya están las dos corridas nuevas de `ci-github.sh` (`--timeout 5400` y `--timeout 600`): ambas salen `exit=0`, con 22 checks verdes sobre `b854492`. Esas corridas reemplazan a los bloques anteriores para el mismo comando.

Contrasté cada criterio del plan con el diff:

- **Test nuevo (Tarea 1a):** el `sha256sum -c` dio OK. El contenido de `tests/Unit/NingunJobAlRunnerPropioTest.php` en el diff coincide con el heredoc del plan, incluidas las 6 pruebas y la tabla de escenarios.
- **Rojo antes del arreglo (1b):** quedó registrado con `exit=1` y el resultado exacto que pedía el plan, `Tests: 4 failed, 2 passed`. El test detecta la regla vieja.
- **Arreglo de los workflows (1c):** el diff cambia 17 expresiones `runs-on`:
  - 13 en `ci.yml`, 1 en `secretos.yml` y 1 en `avd.yml`, con la forma R1.
  - 2 en `apk.yml`, con la forma R2.

  Todas quedan con `github.actor != 'dependabot[bot]' && github.triggering_actor != 'dependabot[bot]'`. No queda ningún `github.actor == 'dependabot[bot]'`. La condición de forks sigue intacta en todos.
- **Tests que fijaban la regla vieja:**
  - En `tests/Feature/RunnersPropiosDelCiTest.php:34-37` el bloque es exactamente el del plan.
  - En `tests/Feature/JobsLivianosEnGitHubTest.php:60` y `:511-522` la expresión se actualizó y el escenario `'Dependabot va al Xeon'` se reemplazó por los tres que esperan `ubuntu-latest`.
- **Tests en verde (1d y Tarea 2):** sobre los 38 archivos dan `294 warnings, 170 passed` (464 tests, mínimo pedido 460), sin fallos y con rc 0. Coincide con lo que midió el arquitecto.
- **Alcance de los commits:** hay dos, con los mensajes del plan y sin atribución a IA. Los archivos tocados son exactamente los 9 esperados y el árbol de trabajo está limpio.
- **Tarea 2:** los comentarios de `ci.yml:52-53`, `ci.yml:426`, `apk.yml:57-58` e `imagen.yml:52` y la fila del runbook en `docs/CI-RUNNERS-XEON.md:85` son literales del plan. La fila del runbook incluye el riesgo residual de las ramas `dependabot/*`.
- **Tarea final:** Pint no cambió nada. `red-team-fuzzer` y `universal-pattern-detector` salen sin hallazgos y la comprobación de alcance sale 0.
- **Seguridad:** el cambio no relaja ningún control. Restituye y refuerza la exclusión de Dependabot del runner propio. Quedan intactos el `if` de `imagen.yml`, `ya-probado` y las excepciones `[self-hosted, municipal]` con environment `produccion`. No hay secretos en el diff ni cambios fuera de alcance.

Falta lo que el plan reserva para después del merge: comprobar en la PR #432 que los jobs de Dependabot corren en `ubuntu-latest`. Además, César tiene pendiente decidir sobre `COMPOSER_GH_TOKEN`. Hasta que lo decida, los jobs que instalan el paquete privado de MFA seguirán fallando en las PR de Dependabot, por falta de la credencial y no por el runner.

Es zona sensible (CI y despliegue), así que según el plan esta aprobación queda provisional hasta que otra casa la confirme.

VEREDICTO: APROBADO
