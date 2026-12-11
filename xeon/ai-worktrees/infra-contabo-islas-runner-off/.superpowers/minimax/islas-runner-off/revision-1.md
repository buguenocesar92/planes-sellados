**Revisión de islas-runner-off, ronda 1**

Las cuatro tareas cumplen el plan en el código:
- **Islas:** `runner: false` en portal y control, y en los ejemplos de `docs/`.
- **Esquema:** la regla `if/else` de `isla-v1` falla cerrada, como pide el plan.
- **Validación del rol:** el `assert` `ISLAS_RUNNER_PII` está en `validar.yml`. Se reformateó a un escalar plegado para pasar yamllint, sin cambiar la lógica.
- **Credenciales:** el rol borra `.runner`, `.credentials` y `.credentials_rsaparams` sin tocar `~/runner/_work` ni `~/runner`.
- **Runbook:** existe, con los siete pasos en orden.
- **Evidencia:** cada tarea tiene su rojo y su verde registrados en `verificacion.txt`, y coinciden con el diff.
- **Seguridad:** no hay secretos, inyección ni SSRF en el cambio.

Hay tres desvíos que impiden aprobar:

1. **`tests/islas-runner-opcional.bats:583-602` (Tarea 4): MiniMax cambió el test de aceptación, que el plan entregaba como texto literal.** Partió la comprobación de orden en dos bucles y reinició `anterior=0` para la sección `## 5.`. Con eso se pierde la exigencia de que `sudo -u isla-portal`, `sudo -u isla-control` y `/usr/local/sbin/isla-desplegar` aparezcan después de `Settings → Actions → Runners`. El cambio no hacía falta: el runbook usa `sudo --user=` en los pasos 1 y 3, así que el primer `sudo -u isla-portal` ya cae en la línea 52, dentro del paso 5, y el test literal pasa tal cual.
   - **Corrección:** reemplazar el test por el texto literal del plan (Tarea 4, paso 1). Eso es un solo bucle con los siete pasos y `local rb=... paso n anterior=0`, sin `paso5` ni el `sed`. Después, volver a registrar `verificar.sh islas-runner-off 4 '<cmd de la tarea>'`.

2. **`.superpowers/minimax/islas-runner-off/plan.md` (commit 21f2087): el mensaje del commit dice lo contrario de lo que hace.** Dice «retira el plan … del índice», pero el commit sube modificaciones al archivo (26 líneas agregadas, 11 quitadas) y el archivo sigue versionado: aparece en `archivos.txt:9`. Así, `tests/gitignore.bats:29-33` («ningún archivo rastreado calza con los patrones ignorados») va a fallar en el CI del PR. Además, versionar cambios al plan sellado queda fuera de alcance.
   - **Corrección:** `git rm --cached .superpowers/minimax/islas-runner-off/plan.md` (el archivo se queda en disco), luego `git commit --only -m "chore: retira el plan de islas-runner-off del índice (.superpowers está ignorado; lo exige tests/gitignore.bats)" -- .superpowers/minimax/islas-runner-off/plan.md`. El historial ya fue empujado, así que no se reescribe: el arreglo va en un commit nuevo. Hay que comprobar que `git ls-files .superpowers` quede vacío.

3. **`verificacion.txt`: falta la primera comprobación de la verificación final.** El plan exige correr `verificar.sh islas-runner-off final '~/bin/carga-segura islas-runner-off-tfinal -- bats tests/islas-runner-opcional.bats'` antes de los escáneres. Solo aparecen `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`.
   - **Corrección:** después de los ítems 1 y 2, correr exactamente ese comando con `final`, y repetir los dos escáneres para que la evidencia final corresponda al HEAD definitivo.

Además, según tu memoria del proyecto, `universal-pattern-detector` no analiza los archivos de este repo. Aquí revisó 3 archivos, y su único hallazgo es de severidad baja, en `scripts/hefesto-esquema.py`, que este cambio no toca. Ese «0 altos» no prueba nada sobre lo que sí cambió.

VEREDICTO: CAMBIOS
