Implementé bien las tareas 2 y 3, pero el registro de verificación no cierra la tarea 4 y no explica qué pasó con los cambios ajenos en `.env.example`.

**Lo que está bien:**
- **Tarea 2:** `app/Listeners/RegistrarAcceso.php:45-61` hace exactamente lo que pide el plan. Si no hay correo, `cuenta_hash` queda en `null`. `contexto()` no cambió, así que `ip_hash`, `dispositivo` y `cuando` se mantienen. Los tests piden la huella exacta, que el correo no aparezca en ninguna forma, que no haya hash sin correo y que dos correos distintos den huellas distintas. Se conserva el test `no guarda la contraseña intentada`. El paso en rojo y el paso en verde quedan registrados.
- **Tarea 3:** `config/app.php:76` y `AppServiceProvider.php:371` coinciden con el plan. No se tocó `bootstrap/app.php` ni se añadió `TrustHosts`. El test de Host se apartó del plan, y con razón: la primera versión con `withHeader('Host')` pasó en rojo (verificacion.txt:127), lo que confirma que Symfony pisa esa cabecera. La versión con la dirección `http://atacante.example/...` sí falla sin el cambio y además comprueba la ruta del panel, el token y la firma.
- **Tarea 1:** el `git log` coincide con lo esperado (solo `ea4e7a7`). No hubo cambios en `UserPolicy` ni en los tests de escalada.
- **Final:** Pest 1016 pasan, 11 se saltan, 0 fallan. PHPStan sin errores sobre el commit final. Gitleaks sin filtraciones, en el árbol y en la historia, con el comando `detect`, que equivale a `dir`/`git` en la 8.18. Esa desviación está documentada.

**CAMBIOS**

1. **Strix sin evidencia** (`.superpowers/minimax/strix-followup-2026-10-27/verificacion.txt:286-310`)
   - **Qué falla:** la primera llamada falló. La «corregida» (`campana-claude.sh ferias-api-graneros`) no tiene ninguna salida registrada, solo una línea de resumen (`:309`). Tampoco hay prueba de las precondiciones: 12 GB libres, que `STRIX_GUARD_API_KEY_FILE` sea legible sin mostrar su contenido, que se use la allowlist `~/Dev/scripts/strix-guard/allowlist/ferias-api-graneros.toml`, el modo deep y `STRIX_GUARD_MAX_BUDGET=20`.
   - **Qué falla además:** el resumen dice «1 MEDIUM» sin decir cuál es. Eso incumple el criterio «Los tres hallazgos MEDIUM del 26-oct aparecen como corregidos o descartados con evidencia».
   - **Corrección:** añadir a verificacion.txt, sin secretos:
     - la salida de la corrida corregida;
     - el commit que analizó el informe (debe ser `c6c8c82`);
     - el título y la ubicación del MEDIUM que queda;
     - el estado de cada uno de los tres hallazgos del 26-oct, citando la sección del informe.
   - **Si el MEDIUM es uno de esos tres:** la tarea no está cerrada y hay que corregirlo o descartarlo con evidencia.

2. **Cambios ajenos en `.env.example` desaparecidos** (`.superpowers/minimax/strix-followup-2026-10-27/verificacion.txt:304-305`)
   - **Qué falla:** el plan (`plan.md:3`, `plan.md:380`) dice que `.env.example` tenía cambios ajenos sin commitear que no debían tocarse. El estado final solo muestra `?? .worktrees/`, y diff.patch (que incluye lo no commiteado) no trae `.env.example`. O sea, ese archivo volvió a estar igual que en `fc54069`. Esos cambios se perdieron, y ninguno de los dos commits los contiene.
   - **Corrección:** explicar en verificacion.txt qué pasó con esas modificaciones.
     - Si MiniMax las revirtió (checkout, stash, restore u otro), es una violación del alcance: hay que restaurarlas tal como estaban, sin commitearlas.
     - Si las quitó el usuario, dejarlo dicho de forma explícita.

3. **Triage no registrado** (`.superpowers/minimax/strix-followup-2026-10-27/verificacion.txt:1-5`)
   - **Qué falla:** el plan exige como «Resultado obligatorio» la tabla de triage, con el hallazgo 1 ya corregido y los hallazgos 2 y 3 pendientes, marcada antes de las tareas 2 y 3. Solo están las salidas de git.
   - **Corrección:** añadir bajo «Tarea 1» la tabla de `plan.md:39-43` con la evidencia `UserPolicy.php:40-48`, `ea4e7a7`, `RegistrarAcceso.php:42-46` y `RestablecerContrasenaNotification.php:37-39`.

4. **Faltan los `use` del plan** (`tests/Feature/CorreoRestablecerContrasenaTest.php:3-10`)
   - **Qué falla:** los tests nuevos usan `Route::get` (`:87`) y `Str::uuid()` (`:85`) sin importarlos. Hoy funcionan solo por los alias globales de Laravel, aunque el plan los declara de forma explícita.
   - **Corrección:** añadir `use Illuminate\Support\Facades\Route;` y `use Illuminate\Support\Str;`.

Una nota que no bloquea: la corrida de PHPStan de la Tarea 2 (verificacion.txt:66-99) falló al arrancar (`Class "ZipArchive" not found`), así que ese «No errors» no vale. La corrida final sobre `c6c8c82` (`:280-283`) sí es válida y cubre ese código.

VEREDICTO: CAMBIOS
