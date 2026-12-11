Critiqué el plan contra el código real: la spec, `CLEANROOM.md`, `verificar.sh` y las herramientas de `~/Dev/reports/personal/mfa-oss-cleanroom-tools/`. Revisé estos puntos y están bien:

- Los vectores de RFC 4226 y RFC 6238.
- El conteo de 6 tests de bats.
- El conteo de 13 tests de enums.
- La lógica de `LicensesTest` con varias licencias.
- La comprobación del modo `100755`.

Encontré 11 objeciones.

## Objeciones

1. **El chequeo de una comparación directa de `$code` en la Tarea 4 nunca encuentra nada.** `verificar.sh` corre el comando con `bash -c` (`verificar.sh:175`). Dentro de las comillas dobles, `\$code` llega a grep como `$code`. En ERE de GNU, `$` es un ancla en cualquier posición, así que `$code` nunca coincide y `! grep …` siempre sale 0, aunque el código use `===` directamente.
   **Corrección:** `'grep -q hash_equals src/Otp/Totp.php && ! grep -nE "(===?|!==?)\s*[$](code|input)\b|[$](code|input)\s*(===?|!==?)" src/Otp/Totp.php'`. Además, agregar un test de comportamiento: un código de 6 dígitos que difiere solo en el último dígito devuelve `null`.

2. **El chequeo de contaminación del paso «Remoto» falla o no es fiable si se corre sobre el árbol de trabajo.** `check-contamination.sh:117` solo excluye `.git`, `tools`, `vendor` y `node_modules`. Recorre el sistema de archivos y no respeta `.gitignore`. Por eso revisaría `.superpowers/` (este mismo plan, donde el propio plan dice que hubo aciertos con `verificar` y `comprobar`), `composer.lock` y `.phpunit.cache/`. El paso promete «sale 0» y eso no se va a cumplir.
   **Corrección:** correrlo sobre una exportación del commit:
   `tmp=$(mktemp -d); git archive <commit> | tar -x -C "$tmp"; tools/cleanroom/check-contamination.sh <original> "$tmp"`
   y anotar en `CLEANROOM.md` ese commit, no el worktree.

3. **El plan no dice cómo se lanza al constructor y choca con el flujo por defecto.** Prohíbe MiniMax, pero el flujo estándar (`minimax-construye.sh`) lanza justamente MiniMax. Tampoco da el comando exacto, la fecha mínima ni qué hacer antes del 2026-12-10 (hoy es 06-12).
   **Corrección:** agregar una sección «Lanzamiento» con:
   - el comando literal (por ejemplo `codex exec -s workspace-write -C ~/ai-worktrees/mfa-oss-fase1 "<prompt>"`);
   - la prohibición explícita de usar `minimax-construye.sh`;
   - la regla «no lanzar antes del 2026-12-10; si se lanza antes, bloqueo».

4. **La cadena de revisión no respeta la regla de que revise otra casa.** `CLEANROOM.md:57-58` exige un revisor de otro proveedor. Si construye Codex, la cadena por defecto de `revisar` (`copilot → codex → …`) haría revisar a Copilot, que según el CLAUDE.md global comparte proveedor GPT con Codex, o al mismo Codex.
   **Corrección:** fijar en el plan, según quién construya:
   - Si construye Codex: `ARQUITECTO_CADENA=claude,claude-api` (sin copilot ni codex).
   - Si construye Sonnet: `ARQUITECTO_CADENA=codex,copilot`.

   En ambos casos, indicar que el revisor corre solo con el worktree, sin acceso al original.

5. **`LICENSE` necesita red no autorizada y su aceptación no se puede comprobar.** El plan pide descargar el texto de apache.org, pero la regla de red (línea 21) solo permite Packagist. La aceptación «`LICENSE` es el texto oficial» no tiene comando de verificación.
   **Corrección:** que el arquitecto deje `LICENSE` en `~/Dev/reports/personal/mfa-oss-cleanroom-tools/` (igual que las herramientas) y la Tarea 2 lo verifique con `cmp`, o con `sha256sum -c` contra un hash fijado en el plan.

6. **`shell_exec` en `LicensesTest` probablemente haga fallar la verificación final.** `universal-pattern-detector --with-semgrep` y `red-team-fuzzer` suelen marcar `shell_exec` como inyección de comandos de severidad alta (salida 1), y el plan no prevé esa excepción. Además depende de un shell.
   **Corrección:** usar `new Symfony\Component\Process\Process(['composer','licenses','--no-dev','--format=json'], $root)` con `mustRun()`. `symfony/process` llega como dependencia de desarrollo vía testbench y `laravel/framework`. Como no hay shell, desaparece la inyección.

7. **Falta `#[\SensitiveParameter]` donde la spec lo exige (§7.4).** `Base32::encode($bytes)` y `Base32::decode($text)` reciben el secreto TOTP, pero el plan no les pone el atributo. El test de reflexión solo cubre `Hotp` y `Totp`, y tampoco revisa `Crockford::normalize`.
   **Corrección:** agregar el atributo a `Base32::encode`, `Base32::decode` y `Crockford::normalize`, y extender el dataset de `marks every secret-bearing parameter as sensitive` (o un test equivalente en Base32Test/CrockfordTest) a `[Base32::class,'encode','bytes']`, `[Base32::class,'decode','text']` y `[Crockford::class,'normalize','input']`.

8. **El plan acepta una clave vacía en vez de fallar cerrado.** `Hotp::generate('')` produce códigos válidos con HMAC de clave vacía, y la spec §7.1 prohíbe tratar un secreto vacío como válido.
   **Corrección:** lanzar `InvalidArgumentException` si `$key === ''` (o si mide menos de 16 bytes, el mínimo de RFC 4226 §4) y agregar `['', 0, 6]` al dataset de errores de `HotpTest`, con la clave como parámetro.

9. **`Totp` no valida `$digits` en el constructor.** `new Totp(30, 5)` se construye sin error. Con un código de 5 dígitos, `match()` termina lanzando una excepción desde `Hotp` en vez de devolver `null`, lo que contradice el contrato «falla → null».
   **Corrección:** validar 6..8 en `Totp::__construct` y agregar `[30, 1, 5]` y `[30, 1, 9]` al dataset de `validates its configuration`, cambiando la firma a `(int $period, int $drift, int $digits)`.

10. **Hay criterios de aceptación que ningún test comprueba.** «Código mal formado rechazado sin cálculo», «recorre siempre la ventana completa» y «devuelve el primer paso que coincide» pasarían aunque el código hiciera lo contrario.
    **Corrección:** quitarlos de **Aceptación** y dejarlos como requisito de revisión manual, o hacerlos comprobables. Por ejemplo, para «sin cálculo», un test con `Totp(30, 6, 0)`, clave vacía y código `'abc'` que debe devolver `null` sin excepción (esto depende de la objeción 8).

11. **Hay ambigüedades menores que un constructor literal puede ejecutar mal.**
    - En las Tareas 4 y 5 el comando rojo omite el prefijo completo `bash "$S/verificar.sh" mfa-oss-fase1 4|5 --rojo`. Corrección: escribirlo literal, como en las Tareas 2 y 3.
    - La Tarea 1 obliga al constructor a leer una ruta fuera del worktree, contra `CLEANROOM.md:51` («receives only this repository»). Corrección: que el arquitecto commitee las herramientas (y `LICENSE`) en `main` antes de crear la rama, como ya hizo con `generic-identifiers.txt`. La Tarea 1 pasa entonces a ser solo de verificación (`bats` y `test -x`).

CRITICA: OBJECIONES
