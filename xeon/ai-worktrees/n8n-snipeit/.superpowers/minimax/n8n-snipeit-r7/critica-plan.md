**Crítica del plan `n8n-snipeit-r7`**

Revisé el plan contra el código. La verificación de la Tarea 2 obliga a copiar los archivos byte a byte, así que la lógica de los literales queda bien cubierta. Lo que comprobé y está bien:

- **Conteo de tests:** 11 tests por workflow × 2 = 22, más 7 globales, da 29. Los 11 rojos son los esperados: forma ×2, correos ×2, Remove Duplicates ×2, retención, CI y los 3 del kit. El test de `kit.json` pasa porque se reemplaza en la misma tarea. Eso da 18 verdes y 11 rojos.
- **Diagnóstico de CI:** es correcto. La línea `ci.yml:17` tiene sangría 8 y `ci.yml:21` tiene 6, y el test mide la sangría de la línea `uses:`. Intercambiar el orden de las dos líneas deja `--numstat` en `2 2`.
- **Lista blanca de campos:** `fechas_activos` es un campo permitido porque coincide con `(fecha…)[a-z_]*`. Las lecturas de `Config` se descartan antes de la comprobación.
- **Escapes:** `verificar.sh` ejecuta los comandos con `bash -c` (`verificar.sh:175`), y los escapes de `\"`, `\\n` y `\\x60` sobreviven a esa capa. La expresión regular de la comparación byte a byte encuentra bien cada bloque, incluido el README con cuatro backticks.
- **Seguridad:** no hay riesgo de SSRF, porque la URL sale de un valor literal de `Config`. El correo solo lleva ids, fechas y conteos. No veo secretos.

**Objeciones**

1. **Los escáneres de la Tarea final cubren el repo entero y el plan no dice qué hacer con hallazgos ajenos** (plan:1355-1356 y 1364-1365).
   - `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` revisan todo el repo: el compose, los scripts y `ci.yml` completo. La regla global pide revisar solo el diff.
   - Si salen con código 1 por algo que ya existía fuera de `n8n/` y de las 2 líneas de `ci.yml`, el plan se contradice. Por un lado espera «todos con código 0»; por otro, solo ordena parar cuando el hallazgo está en archivos del plan. El implementador no sabe si seguir, parar o tratar de arreglarlo. Además, `verificacion.txt` quedaría con `exit=1` sin explicación.
   - **Corrección:** agregar después de plan:1365 este texto literal: «Si cualquiera de los dos sale ≠ 0, copia al informe las rutas de cada hallazgo. Si alguna está bajo `n8n/` o es `.github/workflows/ci.yml`, para y reporta. Si todas están fuera de esas rutas, no corrijas nada, anota "hallazgo preexistente fuera de alcance: <ruta>" y sigue con los comandos siguientes. La salida esperada de esos dos comandos es entonces "0, o ≠ 0 solo con hallazgos fuera de n8n/ y ci.yml".»

2. **La sección «Crítica del plan» se contradice sobre el número de rondas** (plan:1370-1384).
   - La Ronda 4 aparece antes que la Ronda 3.
   - La Ronda 3 dice «corregidas sin sellar (tope de 3 rondas del carril)», pero después hubo una Ronda 4, y esta crítica sería la quinta.
   - El revisor no puede saber qué versión del plan es la que está sellada.
   - **Corrección:** ordenar las rondas 1→4. Quitar «tope de 3 rondas» o explicar por qué se pasó de ese tope. Agregar una línea que diga cuántas rondas hubo y qué crítica es la última antes de `sellar`.

CRITICA: OBJECIONES
