<!-- crítica: claude (claude-fable-5-2), 2026-11-29T20:02:37-03:00 -->
Contrasté el plan con el código real. Las rutas, las líneas citadas y las APIs existen y el arreglo es coherente, pero hay objeciones que corregir antes de sellar: una hace rechazar la entrega, tres dejan pasar un resultado malo y el resto es menor.

## Lo que sí verifiqué y está bien

- **Líneas del test de MFA:** 98, 106, 115-119, 128, 138-139 y 148 de `tests/Feature/MfaProtegeAccionesTest.php` coinciden con lo citado.
- **Líneas del test de exportes:** 322-390, 326 y 354-358 de `tests/Feature/Ferias/Exportes/ExportacionesPageTest.php` coinciden.
- **Livewire:** `PersistentMiddleware.php:43-44, 98-104, 115, 195, 215-223` y `SubsequentRender.php:40-51` dicen lo que el plan afirma (el `flushState()` está en la línea 40, no en la 41).
- **Filament:** `ValidatePanelOrigin.php:86-95, 177-183, 199-205, 220-226` coinciden; la clase no tiene constructor, así que `new ValidatePanelOrigin` es válido.
- **App:** `VerificarMfa.php:133-160, 176-224, 342-353` coinciden; `Notification::assertSentToTimes` existe (`NotificationFake.php:127`).
- **Parche:** los bloques del plan son idénticos a `arreglo-validado.diff`, y el orden alfabético de los `use` es correcto.
- **Entorno:** `.gitignore:60`, `ci.yml:151-152`, `~/bin/carga-segura` y `/home/cesar/ai-worktrees/dev26/php85` existen.
- **Tuberías:** `verificar.sh:83` corre `bash -c` sin `pipefail`, así que los `grep -c … | grep -qx 0` funcionan.

## Objeciones

1. **Tipo de commit prohibido (bloqueante).** El plan propone `test(mfa): …` y `test(exportes): …`. El `CLAUDE.md` del repo (§5) solo admite `feat`, `fix`, `chore`, `security` y `docs`.
   - Corrección: `fix(tests): el snapshot de MFA lleva origen y ruta de Livewire 4.4.10 y una llamada real a reenviar mide el efecto` y `fix(tests): cada petición del caso intercalado lleva su contexto de panel de Filament 5.12`.
   - Añadir a las reglas: «tipo de commit solo `fix` o `chore`; nunca `test`».

2. **Las verificaciones 5 de ambas tareas pasan en vacío si se commitea antes.** Usan `git diff HEAD -- <archivo>`; tras el commit el diff queda vacío y el `grep -c` da 0.
   - Corrección: cambiar `diff HEAD` por `diff 9fc2ed5` en las dos. Funciona antes y después del commit.

3. **Nada verifica el código fuera de los `it(...)`.** `cuerpos-it.php:28` solo calcula el hash de las llamadas `it(` de nivel superior. Quedan sin vigilar `beforeEach`, `actualizacionLivewireDesde()`, `snapshotDeSesionSinVerificar()`, los `use` y los helpers de exportes. El grep de la Tarea 1 mira solo líneas `^\+`, así que una línea borrada del helper pasa.
   - Corrección: añadir al Final, registrada con `$V final`:
     `git -c core.fsmonitor= diff 9fc2ed5..HEAD -- tests/Feature/Ferias/Exportes/ExportacionesPageTest.php tests/Feature/MfaProtegeAccionesTest.php | grep -v '^index ' | diff - <(grep -v '^index ' .superpowers/minimax/tests-l13/arreglo-validado.diff)` → rc 0.
   - El arquitecto debe probar esta línea una vez antes de sellar (orden de archivos y abreviatura de hashes); no la ejecuté.

4. **El test nuevo «verificado el segundo factor, «reenviar»… sí corre» pasaría con el código mal.** Solo exige que `effects.redirect` sea un string distinto de `route('mfa.verify')`. También lo cumple el redirect al login de `VerificarMfa.php:179-183` (sesión perdida). Además no usa `Notification::fake()`, así que no detecta que `reenviar()` mande un código con el factor ya superado, que es justo lo que protege la guarda de la línea 188.
   - Corrección: añadir `Notification::fake();` al inicio y `$usuario = auth()->user();` tras tomar el snapshot.
   - Sustituir la aserción final por `expect($respuesta->json('components.0.effects.redirect'))->toBe($usuario->homePath());` (`User.php:77-84` devuelve `/admin`).
   - Añadir `Notification::assertSentToTimes($usuario, MfaCodeNotification::class, 1);` (solo el del montaje).
   - Esto cambia el hash: el arquitecto debe revalidar y regenerar `cuerpos-esperados-Mfa.txt` y `arreglo-validado.diff` con su sha256 antes de sellar.

5. **`sin-fallos-nuevos` no ve tests que desaparecen ni que pasan a saltados.** `junit.py:42-53` solo compara rojos. Si los dos archivos del plan no corrieran en la suite final, o un verde pasara a `skipped`, da rc 0.
   - Corrección: añadir al Final dos comprobaciones con el filtro de clase que ya existe (`junit.py:56-57`) y un `vacio.txt` de 0 bytes creado por el arquitecto:
     `python3 -I …/junit.py rojos …/junit-suite-final.xml …/vacio.txt MfaProtegeAccionesTest` y lo mismo con `ExportacionesPageTest`.
   - El plan debe exigir `tests=10` y `tests=15` en esas salidas.
   - El plan debe exigir también que la línea `base: N tests … | final: M tests` cumpla M = N + 3.

6. **El diagnóstico de la Causa 1 afirma algo que el código contradice.** Dice que el snapshot trae `memo.route = null` por ser «montaje de prueba, sin ruta». `InitialRender.php:22-29, 54` registra una ruta real `/livewire-unit-test-endpoint/<rnd>` y `PersistentMiddleware.php:44` guarda `getRouteContext(request()->route())`. Lo esperable es `['uri' => 'livewire-unit-test-endpoint/…', 'domain' => null]` (valor en ejecución NO VERIFICADO).
   - El 404 sale igual por la línea 195, así que el arreglo no cambia.
   - Corrección: reescribir la frase como «`memo.route` es el de la ruta de prueba de Livewire, no el de `$path`».
   - Consecuencia: `memo.origin` ya viene legítimo en el snapshot, y sobrescribirlo no hace falta para evitar el 404. Dejarlo dicho en el plan o quitar esa línea y revalidar.

7. **La Tarea 2 instancia una clase `@internal`.** `ValidatePanelOrigin.php:22` dice «Never call or extend this class… may change in minor and patch releases». Es el mismo tipo de acoplamiento que rompió estos tests.
   - Corrección: registrarlo como riesgo aceptado en «Fuera de alcance».
   - Añadir al comentario del test: «clase @internal de Filament: si un bump la cambia, este test es el primero que hay que mirar».

8. **Pares rojo/verde con comandos distintos (NO VERIFICADO).** Los comandos `--rojo` usan otros nombres y otros junit que sus verdes (`ferias-tl13-rojo1`/`junit-rojo1.xml` frente a `ferias-tl13-t1`/`junit-tarea1.xml`), y la línea base de la suite va como tarea 1 mientras su verde va en `final`. No abrí `claude-arquitecto.sh`.
   - Corrección: antes de sellar, confirmar cómo empareja la compuerta. Si es por comando, usar la misma cadena en rojo y verde, o declarar en el plan que los rojos son registros independientes.

9. **Falta qué hacer ante un rojo nuevo ajeno en la suite final.** El paso 0 lo cubre para la base, el Final no. El implementador podría tocar un test ajeno o quedarse en bucle.
   - Corrección: añadir «si `sin-fallos-nuevos` lista un NUEVO ROJO fuera de los dos archivos, correr ese test solo una vez con `pest-con-db.sh <archivo>` registrado con `$V final`. Si pasa, repetir una vez los pasos 1-2. Si no, detenerse y reportar sin tocar nada».

10. **Falta la verificación previa que exige el repo.** El `CLAUDE.md` (§1) pide `sesion estado .`, `git status`, `git branch --show-current` y `git worktree list` antes de editar.
    - Corrección: añadir un paso inicial que confirme rama `bugfix/claude-laravel-13441-20261128` y HEAD `9fc2ed5`, y que detenga y reporte si no coinciden.

11. **El paso 3 del Final (PHPStan) no cubre lo que cambia.** `phpstan.neon:19-27` analiza `app` y `tools` y excluye `tests/**`.
    - Corrección: mantenerlo como control de no-regresión, pero decirlo en el plan para que nadie lo lea como cobertura de los tests.

12. **Sintaxis de los escáneres NO VERIFICADA.** No pude comprobar `red-team-fuzzer --base 9fc2ed5 <archivo>` ni `universal-pattern-detector --with-semgrep --base … <archivo>`.
    - Corrección: que el arquitecto corra los cuatro comandos una vez sobre el HEAD actual y anote el rc esperado.
    - El plan tampoco dice qué hacer si el detector sale 2 por entorno: indicar que se reporta con la salida.

Sin hallazgos de seguridad en el cambio: no toca `app/`, no relaja middleware, no introduce secretos, y `pest-con-db.sh` usa solo credenciales de prueba públicas del CI y una `APP_KEY` aleatoria.

CRITICA: OBJECIONES
