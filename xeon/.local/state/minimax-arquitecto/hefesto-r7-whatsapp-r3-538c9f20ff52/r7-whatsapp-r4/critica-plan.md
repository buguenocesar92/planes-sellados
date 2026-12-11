Revisé el plan contra el código real. Comprobé el seeder y el test de policies de HEAD, y los de develop en el worktree `scaffold-deps-laravel-13-46`, que ya tiene `HeadlessApiTokenPolicy` y `Permisos::TODOS`. También revisé `.githooks/pre-commit`, `phpstan.neon`, `composer.json` y `tests/Pest.php`.

Casi todo lo que el plan dice del código es cierto:
- **Policies:** HEAD tiene 6 sin contar `RolePolicy` y develop agrega `HeadlessApiTokenPolicy`, así que el `7` es correcto.
- **Comentario de develop:** dice `hoy quedan 80 con las cinco` / `// policies locales que siguen.` (`PoliciesCubrenTodoTest.php:155-156` de develop). Queda fuera de los bloques en conflicto, como dice el plan.
- **Seeder de develop:** coincide con lo que describe el paso 5 (`RolesSeeder.php:5,54-62,74-78` de develop).
- **Verificación 5:** repite la lista y el límite de memoria que usa el hook (`.githooks/pre-commit:72-83,132`).

Las objeciones que siguen:

1. **La verificación 2 puede pasar sin haber probado nada.** El criterio «con aserciones» no se comprueba: `verificar.sh` solo guarda el código de salida, y Pest sale con 0 aunque haya tests saltados o sin aserciones (ya pasó: «Pest 4 muestra el warning, no el salto»). `EnvExampleCompletoTest` u otro test podría saltarse sin que nadie lo note.
   **Corrección:** envolverla igual que los escáneres:
   `o="$(./vendor/bin/pest --colors=never --fail-on-skipped <mismos 7 archivos> 2>&1)"; rc=$?; printf '%s\n' "$o"; test $rc -eq 0 && grep -qE 'Tests:.*[1-9][0-9]* passed' <<<"$o" && ! grep -qE '(skipped|risky|incomplete)' <<<"$o"`.

2. **La verificación 9 rechaza lo que el hook acepta.** El hook da por buena la salida 1 de PHPStan cuando dice «No files found to analyse», porque todos los archivos pedidos están en `excludePaths` (`.githooks/pre-commit:116-136`). La verificación 9 pasa rutas `presets/*.php`, que pueden caer en `excludePaths` (`phpstan.neon:65-88`), y no tiene esa tolerancia. Si r2+r3 solo tocó archivos excluidos dentro de `presets/`, sale un rojo falso y el plan manda PARAR sin motivo real.
   **Corrección:** capturar la salida y aceptar `rc≠0` solo si contiene `No files found to analyse`, como hace el hook. Lo mismo vale para la verificación 5.

3. **La verificación 5 puede volver a analizar lo que el hook ya no verá.** El plan ya decidió de antemano qué hacer ante un «Allowed memory size», pero no dice qué pasa si la verificación 5 sale 0 y el commit del paso 11 corta por memoria. El paso 11 solo dice «si aun así corta, `bloqueo.md` y PARAR sin reintentar». Así queda el merge a medias y sin decidir si se aborta.
   **Corrección:** en el paso 11, si el hook corta, `git merge --abort`, `bloqueo.md` con la salida y PARAR. Es la misma salida del diagnóstico. Hay que decirlo explícitamente para que el constructor no deje el árbol con `MERGE_HEAD` colgado.

4. **Seguridad y datos personales: el comentario que se conserva contradice el permiso que se asigna.** El paso 5 conserva tal cual el comentario «Los de WhatsApp los usa el staff en solo lectura desde el panel» (`RolesSeeder.php:63`). Pero el mismo paso agrega `...self::PERMISOS_WHATSAPP` a `administrator`, y esa constante incluye `create_whatsapp_consent` y `revoke_whatsapp_consent` (`RolesSeeder.php:43-50,76`). O el comentario miente o el rol recibe escritura sobre consentimientos (Ley 21.719) que no debería tener. El merge no debe cambiar comportamiento, así que no se corrige aquí.
   **Corrección:** agregar a C3 un punto obligatorio: «decidir si `administrator` debe tener `create_/revoke_whatsapp_consent`; si no, corregirlo en `r7-whatsapp-r5`; si sí, corregir el comentario en r5». Anotarlo también en `## Fuera de alcance`.

5. **El orden de los bloques de `.env.example` no se verifica.** El paso 3 exige el bloque de develop primero y después el de WhatsApp, separados por una sola línea vacía, pero ninguna verificación lo comprueba. La 3, la 7 y la 8 solo cuentan líneas o buscan que existan.
   **Corrección:** agregar a la verificación 3 `test "$(grep -n '^ASISTENTE_HABILITADO=' .env.example | cut -d: -f1)" -lt "$(grep -n '^PSEUDONIMO_KEY=' .env.example | cut -d: -f1)"`. Si no, quitar el requisito de orden del paso 3.

6. **El reemplazo del paso 6 no dice qué hacer con la sangría.** Pide reemplazar el texto «+ salto + `// policies locales que siguen.`», pero en el archivo esa línea lleva 4 espacios delante (`PoliciesCubrenTodoTest.php:156` de develop). Un constructor literal podría dejar `// locales.` sin sangría. Después lo arregla Pint, pero la verificación 1 corre antes que la 4 y no lo detecta.
   **Corrección:** escribir el resultado exacto de las dos líneas: `    // ya no pasan por acá, ver el reject() de arriba); hoy son siete policies` y `    // locales.`.

7. **No pude verificar desde aquí que los escáneres acepten `--base`.** `red-team-fuzzer` y `universal-pattern-detector` no aparecen en `~/.local/bin`. El formato que se midió (`diff contra bbe7d4c3d838`) no demuestra que exista la opción `--base origin/develop`.
   **Corrección:** citar en el plan la salida medida de `red-team-fuzzer --help` y `universal-pattern-detector --help` con la opción `--base`. Si no existe, indicar la forma real de fijar la base.

CRITICA: OBJECIONES
