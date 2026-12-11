Revisé el diff contra el plan sellado: los dos tests corregidos, el test nuevo, el alcance y la evidencia de `verificacion.txt`. No encontré nada que pida cambios.

**Tarea 1 (em22)**
- `entorno-minimo.bats:558-562` tiene exactamente las líneas del plan: la sonda se queda con la última línea de la salida y conserva el código de salida de Python.
- El test exige el código 1 y el texto `PermissionError`, así que solo pasa con el bloqueo real del socket y no con cualquier otro fallo.
- Evidencia: el rojo registrado sobre dd6dce0 muestra el fallo original (el traceback de Python repetía `print("conectado")`), y después queda `ok`.

**Tarea 2 (`minimax-cuentas.bats`)**
- `setup()` aísla `HOME` y `TMPDIR` y deja la identidad de git, igual que `minimax-construye.bats:16-20`.
- El mock de `claude-switch` es literal del plan: toma `T` del directorio padre de `$PWD` y lee el código de salida de `mock.exit`.
- El mock de `bwrap` es una copia byte a byte de `minimax-construye.bats:53-68`, con el `chmod` ampliado y `export ENTORNO_MINIMO_BWRAP` justo después de la línea de `PATH`.
- El test «un fallo que no es de saldo…» cambia solo `MOCK_EXIT=5` por `echo 5 > "$T/mock.exit"`. No se tocó ningún otro `@test` ni el mock de `curl`.
- Evidencia: el rojo muestra los 9 fallos de código de salida que cita el plan, y el verde da `1..13` con 13 `ok` y ningún `# skip`.

**Tarea 3 (em35)**
- El encabezado y los siete casos están en el orden y con las aserciones literales del plan.
- En los casos con contraseña, el test comprueba que no se imprime el secreto (`secreto-*`).
- El coordinador comprobó el hash del script de mutación y luego corrió el control (pasa) y las dos mutaciones. Las dos fueron detectadas, en las líneas 754 y 773 de la copia mutada, que corresponden a los casos `ssh://u:secreto-ssh@` y `https://x@`. Eso cuadra con la rama que quita cada mutación.
- El filtro de em33 y em35 da `1..2` en verde.

**Alcance y seguridad**
- El único commit (a0f3db8) toca solo `tests/entorno-minimo.bats` y `tests/minimax-cuentas.bats`. No hay cambios en `scripts/` ni en el script de mutación.
- No hay secretos reales: `secreto-ssh` y `secreto-gs` son valores de prueba.
- Los cambios no abren vectores nuevos de inyección, IDOR ni SSRF.

**Verificación final**
- Las tres suites del plan dan `1..91`, todo `ok`.
- La suite completa bajo `carga-segura` da `1..528`, todo `ok`. Cuadra con el diagnóstico (527 tests) más em35.
- `red-team-fuzzer` y `universal-pattern-detector` terminan en 0 sin hallazgos.

Queda pendiente, fuera de este slug y documentado en el plan: los otros caminos por los que una credencial puede quedar en la config de git (`pushurl`, `insteadOf`, `include*`, `config.worktree`, un token usado como usuario ssh). Van en `entorno-minimo-git-credenciales`. Mientras no se instale, sigue la regla de no darle al constructor repos con credenciales en la config de git.

VEREDICTO: APROBADO
