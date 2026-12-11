Sin ítems de cambio: la implementación cumple el plan y la revisión anterior (aprobada, sin ítems) no dejó nada pendiente.

- **Contrato de `release-main.sh`**: hay una sola lectura de `headRefOid` (`release-main.sh:42`), antes de `gate_pr_checks_verdes` (`:43`), y queda vacía si `gh` falla. La validación `^[0-9a-f]{40}$` usa `[[ =~ ]]` (`:52`). `gate_head_intacto` va con el token municipal y la salida descartada (`:55`), con las ramas 1, otro distinto de 0 y 0 con los textos exigidos (`:57-62`). La fusión se ata al `head_pr` leído al principio; `GATE=` y `. "$GATE"` siguen literales y no hay `disable` nuevos.
- **Índice de la línea 2**: comprobé cada entrada contra el archivo real (L28, L35, L30/31/46/47, L42/52/55/62, L62, L43, L55) y todas contienen su texto; la entrada `intacto=gate_head_intacto L55` está.
- **Tests**: `tests/test-release-main-head.bats` coincide con la copia del arquitecto al leer ambas; el `cmp` de `verificacion.txt` es la prueba byte a byte. `tests/test-release-main-checks.bats` tiene exactamente los tres cambios del plan, sin tocar ningún `@test`.
- **Los tests prueban el comportamiento**: el `gh` falso mueve el head tras cada lectura y rechaza el merge si el sha no es el actual. Cubren el push tras los checks, el head mal formado (incluido `--admin` y rc≠0 con sha válido) y el head no comprobable.
- **Seguridad**: el valor que llega a `--match-head-commit` solo puede ser un sha de 40 hexadecimales, así que se cierra la inyección de argumentos. Todos los caminos nuevos son fail-closed y no hay secretos en el diff.
- **Alcance**: el commit único `c3994ed` toca solo los tres archivos, con mensaje en español y sin atribución a IA. `gate-8a51.sh` no cambia, y `verificacion.txt` y `revision-1.md` siguen sin versionar.
- **`verificacion.txt`**: coincide con lo esperado y es coherente con el diff. El rojo falla en los tests 1, 2, 4, 5, 6 y 8; el verde da `1..17` todo `ok` con `shellcheck` sin salida; los tres comandos finales salen con 0 (76 tests `ok`).

Una observación que no bloquea: `universal-pattern-detector` informa «0 archivos analizados» en su alcance de diff. Su exit 0 cumple el plan, pero ese escáner no aporta evidencia sobre este cambio.

VEREDICTO: APROBADO
