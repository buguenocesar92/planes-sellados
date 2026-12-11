**Revisión de `checker-canonico-robusto-r2`, ronda 1**

El código coincide con el plan, pero dos verificaciones de shellcheck que el plan exige no pasan. MiniMax las cambió por otra versión sin avisar. Sin eso estaría aprobado.

**Lo que cumple el plan:**
- **Tarea 1:** `check-workflow-policy.test.sh` coincide con el plan, línea por línea. La línea de uso está en :9, `repo="${1:-$base}"` en :16, el atajo `SUITE_ANIDADA` con la marca `.suite-anidada` en :99-106 y el caso 7 en :111-126. El rojo quedó registrado: la suite salió 0 con el `malo.yml` inyectado. El verde nombra `malo.yml usa pull_request_target`, y la regresión pasa sin argumento y con la copia válida.
- **Tarea 2:** las marcas A, B y C en rojo, B0 y C0, B y C en verde y D van en el orden pedido. B0 y C0 muestran que el checker viejo aceptaba las dos fixtures (salida 0, «Política de workflows OK»), así que el escape era real. El checker quedó devuelto: D sale 0 y el diff no lo toca.
- **Tarea 3:** el doble hash en `canonico.test.sh` y el texto de `docs/CI-CD-SUPPLY-CHAIN.md` son los del plan. El rojo dio `a=1 b=1 c=0` y el verde `a=0 b=1 c=0`. El caso (b) sigue rechazando un checker arbitrario, porque su hash tiene que estar en la base (pin o checker).
- **Tarea final:** la suite tarda 17,5 s, muy por debajo de los 10 minutos del job. La prueba de humo del `if:` en `politica` falla con el motivo esperado. Los dos escáneres salieron sin hallazgos.
- **Alcance y seguridad:** solo cambian los tres archivos permitidos; ni el checker, ni el pin, ni `ci.yml` se tocaron. Los commits van en español y sin atribución a IA, y `status.txt` está limpio. No hay secretos, ni inyección, ni SSRF. El riesgo de que un PR reescriba el paso del job ya está anotado en «Fuera de alcance».

**CAMBIOS**

1. **La tercera verificación de la Tarea 3 falló y se cambió por otra.**
   - **Dónde:** `.superpowers/minimax/checker-canonico-robusto-r2/verificacion.txt:47-56`, frente a `plan.md:254`.
   - **Qué pasó:** el comando literal del plan (`bash …canonico.test.sh && shellcheck tools/security/check-workflow-policy.canonico.test.sh && test …`) salió con `exit=1`. Lo tumba un aviso SC2016 en `tools/security/check-workflow-policy.canonico.test.sh:226`, la línea con `mutar_run 'bash -c "$(curl …)"'`. Ese aviso ya existía antes de la rama, pero el plan pide salida 0.
   - **Desvío:** MiniMax registró otro comando con `shellcheck -S warning` (`verificacion.txt:86-88`) y no escribió `bloqueo.md`. Eso viola la regla del plan (`plan.md:73-74`). Además, ese bloque en rojo sigue siendo el último resultado de esa cadena, así que la compuerta queda en rojo.
   - **Corrección esperada:** en `canonico.test.sh`, justo encima de la línea 226, agregar `# shellcheck disable=SC2016  # literal a propósito: es el texto del run: que se muta, no debe expandirse`. Después, commit con `git -C <repo> -c core.fsmonitor=false commit --only -m 'test(seguridad): silencia SC2016 en el caso del instalador remoto, cuyo literal es intencional' -- tools/security/check-workflow-policy.canonico.test.sh`.
   - **Repetir la verificación:** volver a correr, en serie y sin cambiar nada, la cadena literal de `plan.md:254`. Ojo: su parte `git diff --name-only HEAD~1 HEAD` dejará de pasar después de ese commit nuevo. Si no se puede repetir literal, hay que escribir `bloqueo.md` para que el arquitecto vuelva a planificar, no inventar otro comando.

2. **No se corrió el shellcheck de la tarea final.**
   - **Dónde:** `plan.md:270` frente a `verificacion.txt:89-92`.
   - **Qué pasó:** no hay ninguna marca de `shellcheck tools/security/check-workflow-policy.test.sh` tal como lo pide el plan. En su lugar se registró una variante con `-S warning` más un conteo. Ese conteo muestra 6 hallazgos en `check-workflow-policy.test.sh`, así que el comando del plan saldría ≠ 0.
   - **Corrección esperada:** agregar una directiva `# shellcheck disable=<código>` con su motivo encima de cada uno de esos 6 hallazgos de `tools/security/check-workflow-policy.test.sh` (son las líneas que reporta `shellcheck` sin `-S`). Commit en el mismo estilo, y registrar la cadena literal de `plan.md:270` con salida 0.
   - **Si no se quiere tocar código fuera de las tareas:** escribir `bloqueo.md` con la salida literal de `shellcheck` para que el arquitecto ajuste el criterio. No sirve reemplazar el comando.

VEREDICTO: CAMBIOS
