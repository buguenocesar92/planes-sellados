# seg-tel-f5b-r5 — Los tests negativos prueban las guardas del controlador y la paridad con el canal

Worktree `/home/cesar/ai-worktrees/seg-tel-f5b`, base = HEAD actual. Sin push.

## Diagnóstico (Codex, segunda casa sobre `f1185047...HEAD`)

- `tests/Feature/Telefonia/TranscripcionEnLaSalaTest.php:89`: el patrullero queda rechazado antes por el middleware `can:access_panel_admin`. Si se borrara `Gate::authorize('viewAny', …)` de `app/Http/Controllers/Consola/TranscripcionDeLlamadaEnSalaController.php:32`, el test seguiría verde.
- Pasa lo mismo con Gestión de riesgo: la detiene `SoloOperacionDeLaCentral` antes de llegar a la guarda `soloEmergencias` del controlador.
- No hay ninguna prueba directa de que Gestión de riesgo no pueda firmar `private-central.telefonia`, que es la paridad entre el GET y el canal.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. Son tests nuevos con usuarios construidos para llegar a la guarda.

## Tarea 1 — Tests que alcanzan cada guarda

1. **Un usuario con `access_panel_admin`** (y lo que haga falta para pasar el middleware del grupo de la sala: MFA, `SoloOperacionDeLaCentral` si aplica), **pero sin `view_any_incidente`**:
   - el GET da 403;
   - **prueba de mutación:** comentar temporalmente en el working tree `Gate::authorize(...)` del controlador, registrar con `verificar.sh … --rojo` que el test **falla** (da 200) y restaurar con `git checkout -- <archivo>`. Ese cambio no se commitea.
2. **Un usuario que pase todo el middleware del grupo y que `AlcanceDeIncidentes::soloEmergencias` considere solo de emergencias.** Si `SoloOperacionDeLaCentral` hace imposible ese usuario, documentarlo en `reporte.md` con el archivo y la línea que lo impiden, y probar la guarda del controlador con un test de unidad o de controlador que la invoque directamente. Mutación igual que en el punto 1, sobre `abort_if(AlcanceDeIncidentes::soloEmergencias(...))`.
3. **Paridad con el canal:** el mismo usuario de Gestión de riesgo (o el `soloEmergencias` del punto 2) recibe 403 al firmar `private-central.telefonia` en `POST /broadcasting/auth`. Usar el patrón de `tests/Feature/CanalDeAudioDeLaCentralTest.php:46-96` o el de `ApiFirmadaDeTelefoniaTest.php:388-399`. Un operador con permiso recibe 200 en ambos.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-f5b-r5 1 [--rojo] '~/bin/carga-segura seg-f5b-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-tel-f5b tests/Feature/Telefonia'`

Commit: `test(sala): los rechazos del GET de transcripción llegan a las guardas del controlador y coinciden con el canal`.

## Verificación final

- `verificar.sh seg-tel-f5b-r5 final '~/bin/carga-segura seg-f5b-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-tel-f5b tests/Feature/Telefonia tests/Feature/Consola tests/Unit'`
- `verificar.sh seg-tel-f5b-r5 final '~/bin/carga-segura seg-f5b-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-tel-f5b-r5 final 'red-team-fuzzer .'`
- `verificar.sh seg-tel-f5b-r5 final 'universal-pattern-detector --with-semgrep .'`

Reglas:
- Comandos en primer plano.
- Repetir un comando fallido idéntico.
- **Nunca** editar `verificacion.txt`.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`. La mutación temporal no se commitea.
- No tocar el código de producción, salvo la mutación temporal.

## Fuera de alcance

Cambios de comportamiento, el frontend, push, PR y merge.

## Crítica del plan

Responde a Codex. Se sella con ARQ_CRITICA_PLAN=0; revisa Opus todo F5b (base `ac32c474`) y Codex confirma.

PLAN_LISTO
