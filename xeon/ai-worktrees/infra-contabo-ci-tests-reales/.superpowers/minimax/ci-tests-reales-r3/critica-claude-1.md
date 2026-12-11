# Crítica Codex 1 de ci-tests-reales-r3 (2026-12-04 03:44, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)

No encontré defectos reales en el plan `ci-tests-reales-r3`.

- **Las tres sustituciones de la Tarea 3 coinciden con el código.** Cada texto viejo del bloque Python aparece exactamente una vez en `tests/islas.bats:898`, `:899-900` y `:1108`, así que el `--numstat` `3 3` es correcto.
- **El rojo de la Tarea 3 falla por el motivo pedido.** En HEAD, `grep -cF 's/--uid-owner [0-9]+(-[0-9]+)?/…'` da 1 (solo la `:1108`), no 2. Con el cambio pasan las cuatro aserciones:
  - el patrón aparece en 898 y 1108;
  - `65000` desaparece;
  - el patrón viejo `[0-9]+/` ya no calza, porque ahora lo sigue `(`;
  - `grep -A1` sobre `t0.rules' && iptables -S ISLAS-SALIDA"` devuelve la nueva `:900`.
- **El test 988 conserva su comportamiento.** El salto de la regla 9 de la plantilla (`! --uid-owner 0 -j ISLAS-SALIDA`) no calza con el proceso de uid 0, ni con `! 0` ni con `65000`. Lo que decide el resultado es la regla 28, el rango `2100-2199`, que pasa a `0`: manda el tráfico a ISLAS-EGRESO, que rechaza el destino LOCAL y deja salir el `:53` del resolver. El resultado esperado sigue siendo «cerrado abre». La explicación del plan («las reglas de `--uid-owner` de las islas») es algo vaga, pero correcta.
- **Las restauraciones dejan el árbol limpio.** Los rojos de las Tareas 1 y 2 restauran con `trap` y comprueban el árbol limpio al final del bloque. El bloque `cat >>` de la Tarea 3 no se puede reanudar, pero el plan lo documenta.
- **El guion coincide con el cuerpo del plan.** Los comandos de `verificar.sh` son idénticos carácter a carácter en las Tareas 1, 2 y 3 y en el Final.
- **Los conteos cuadran.** `tests/islas.bats` tiene 87 líneas `@test`, todas al inicio de línea, así que `bats --count` debería dar 87. `tests/runners-ci.bats` existe y `make hooks` solo hace `git config core.hooksPath .githooks`.
- **Nada toca red ni secretos.** No hay Docker, `unshare`, `gh` ni `push` en el guion. Los hooks de `.githooks` no contienen `docker`, `ssh`, `curl` ni `gh`. Todo lo remoto queda fuera de los bloques `guion`.

VEREDICTO: APROBADO
