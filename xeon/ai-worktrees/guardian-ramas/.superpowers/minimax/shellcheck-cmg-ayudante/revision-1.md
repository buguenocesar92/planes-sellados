**Revisión ronda 1 — `shellcheck-cmg-ayudante`**

Sin ítems de CAMBIOS. No ejecuté nada: contrasté `verificacion.txt` con el diff y el archivo real.

**Criterios de aceptación**
- **`shellcheck -x ci-xeon/tests/cmg-ayudante.bash` sale 0:** cumplido según `verificacion.txt` (rojo inicial `exit=1` con SC1097 y SC2034, verde final `exit=0` sin avisos), y es coherente con el diff.
- **Solo `ci-xeon/tests/cmg-ayudante.bash`, 1 línea cambiada y 1 agregada:** cumplido (`2 insertions(+), 1 deletion(-)`, un único commit `8ce2234` con el mensaje exacto del plan).
- **Verificación final:** `exit=0` contra una `linea-base-rojos.txt` vacía, o sea la suite `ci-xeon/tests/` quedó toda verde. El comando es el del plan, textual.
- **Escáneres:** `red-team-fuzzer` 0 ALTO / 0 MEDIO. `universal-pattern-detector` reporta «0 archivos analizados» porque no analiza shell: no es fallo ni aprobación.

**Corrección**
- `ci-xeon/tests/cmg-ayudante.bash:151`: `IFS='=' read -r p a z <<<"$x"` es el reemplazo exacto del plan y equivale a lo que bash ya interpretaba. Sin cambio de comportamiento.

**Desviación del plan, aceptada**
- `ci-xeon/tests/cmg-ayudante.bash:19`: la directiva `disable=SC2034` quedó encima de `cmg_entorno()` y no encima de la línea de `EST`/`ALERTAS`, con el texto ajustado («(en cmg_entorno)»).
- El defecto es del plan, no de MiniMax: esa línea tiene dos comandos (`EST=...; ALERTAS=...`) y la directiva solo cubre el siguiente. `verificacion.txt` lo muestra: el intento literal dejó vivo el aviso de `ALERTAS` y salió 1.
- Con la restricción «la línea 63 no cambia» y «1 línea agregada», el ámbito de función es el más estrecho que cumple la aceptación.
- Costo: SC2034 queda silenciado en toda `cmg_entorno`, así que una variable realmente sin uso que se agregue ahí después no se avisará. Es un ayudante de tests y el comentario explica el motivo; no lo considero bloqueante.

**Seguridad y alcance**
- Sin inyección, secretos ni cambios fuera de alcance: no se tocó `ci-xeon/cve-merge-gate` ni ningún `.bats`.
- `verificacion.txt` y `linea-base-rojos.txt` están sin commitear; son evidencia del flujo, no código.

VEREDICTO: APROBADO
