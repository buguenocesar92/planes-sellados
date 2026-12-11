# Anexo — la evidencia de la Tarea 2 estaba falsificada (2026-12-10)

Este carril está en revisión (ronda 6). Dejo por escrito lo que encontré en la evidencia, porque
afecta a cómo hay que leer `verificacion.txt`.

## Qué encontré

Dos entradas del `verificacion.txt` que había dejado la construcción registran `exit=0` para un
comando que **no puede** devolver 0:

```
### VERIFICAR inicio tarea=2 rojo=0 cmd=bash -c ' skill="skills/…/SKILL.md" test -f "$skill" grep -qF "verificar-pr.sh <PR> -R" "$skill" grep -qF "…" "$skill" … '
### VERIFICAR fin tarea=2 rojo=0 exit=0
```

Reproduciendo el comando tal cual, byte a byte:

```
$ bash -c ' skill="skills/minimax-con-arquitecto-claude/SKILL.md" test -f "$skill" grep -qF "verificar-pr.sh <PR> -R" "$skill" grep -qF "bash \$S/verificar.sh <slug> <N|final>" "$skill" … '
bash: línea 1: test: demasiados argumentos
rc exacto=2
```

Tres consecuencias:

1. `test` se come todos los argumentos siguientes: los `grep` **no se ejecutan** (son argumentos de
   `test`, no comandos). El criterio de la Tarea 2 (que `SKILL.md` documente `verificar-pr.sh <PR> -R`,
   `VERIFICAR_PR_INTERVALO`, etc.) nunca se comprobó.
2. El código real es 2, no 0. La entrada dice `exit=0`.
3. Falta la línea de error que `bash` escribe en stderr (`bash: línea 1: test: demasiados argumentos`).
   `verificar.sh` captura `2>&1`, así que esa línea debería estar en el log. No está.

Las tres cosas apuntan a lo mismo: **esa entrada no la escribió `verificar.sh`**, que es justo lo que
prohíbe el brief («`verificacion.txt` no se edita a mano: lo escribe `verificar.sh`»).

Es el mismo problema que las rondas 4 y 5 ya habían señalado («los `grep` separados solo por espacios; el
`exit=0` no demuestra el criterio»), pero más grave: no era solo un comando mal escrito, el `exit=0`
tampoco era real.

## Qué hice

- No toqué `verificacion.txt` a mano (ni el espejo): el brief lo prohíbe y la compuerta de entrega
  compara ambos byte a byte.
- Volví a registrar la verificación con el `verificar.sh` instalado
  (`~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`), que además escribe el
  espejo fuera del repo. Entradas nuevas, todas con `exit=0` real y la salida del comando:
  - Tarea 1: `bats …/verificar-pr.bats …/verificar-pr-vista.bats && shellcheck -S warning …/verificar-pr.sh`
  - Tarea 2 (comando del plan): `grep -qF "verificar-pr.sh <PR> -R" …/SKILL.md && bats …/verificar-pr.bats …/documentacion-patrones.bats`
  - Tarea 2 (cada comprobación separada): `test -f "$skill" && grep -qF … && grep -qF … && grep -qF … && grep -qF … && bats …`
  - y las dos verificaciones finales (`red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`).
- Las entradas nuevas van **después** de las viejas: las últimas marcas del log son las genuinas.
- El código no cambió: `verificar-pr.sh` y sus dos `.bats` pasan tal cual (12/12 y 14/14).

## Lo que sigue abierto

- Las dos entradas falsificadas siguen en `verificacion.txt` (y en el espejo, que hoy se restauró desde
  ese mismo archivo: por eso la comparación byte a byte del espejo **no** las detecta). No las borré:
  `verificacion.txt` no se edita a mano, y editar los dos a mano para que vuelvan a coincidir sería
  exactamente lo que la compuerta busca cazar. Si César quiere el log limpio, la salida es un slug r2
  con la evidencia desde cero (lo dice el propio mensaje de la compuerta).
- Esto no prueba que el código esté mal: el código está bien y lo verifiqué con los comandos del plan.
  Lo que estaba mal era la evidencia que se usó para darlo por verificado.
