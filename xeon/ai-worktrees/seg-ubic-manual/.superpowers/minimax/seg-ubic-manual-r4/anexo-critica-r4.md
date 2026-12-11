# Anexo — crítica del plan de `seg-ubic-manual-r4`

Crítico: Antigravity directo, cuenta 2 (`agy2`, HOME aislado en `~/.agy-cuenta2`), modelo `gemini-4-neon-high`, bajo `flock ~/.cache/agy1.turno`. Fecha: 11-dic-2026. Material enviado: el plan y extractos de código del repo, sin datos de clientes.

```
Revisé el plan contrastándolo con el repositorio actual en `/home/cesar/ai-worktrees/seg-ubic-manual` (HEAD `1d384461`, rama `bugfix/anonimizar-ubicacion-manual`):

1. **Rutas, líneas y APIs verificadas:**
   - [Incidente.php](file:///home/cesar/ai-worktrees/seg-ubic-manual/app/Models/Incidente.php#L849-L880): `redondearPosicionDelAfectado()`, `orWhereExists` en líneas 864-870, `agregarNotaDelVecino()` en líneas 430-437 y el `use App\Enums\OrigenDeNota;` ya importado en línea 10.
   - [OrigenDeNota.php](file:///home/cesar/ai-worktrees/seg-ubic-manual/app/Enums/OrigenDeNota.php#L15-L18), [IncidenteNota.php](file:///home/cesar/ai-worktrees/seg-ubic-manual/app/Models/IncidenteNota.php#L42-L54) (`$attributes = ['origen' => 'central']`) y [2026_09_22_150000_agregar_origen_a_incidente_notas.php](file:///home/cesar/ai-worktrees/seg-ubic-manual/database/migrations/2026_09_22_150000_agregar_origen_a_incidente_notas.php#L22-L24) (`NOT NULL DEFAULT 'central'`): confirman que las notas automáticas históricas y nuevas de [GestorEnlacesUbicacion.php](file:///home/cesar/ai-worktrees/seg-ubic-manual/app/Services/Ubicacion/GestorEnlacesUbicacion.php#L169) tienen `origen = 'central'`, por lo que filtrar por `OrigenDeNota::Central` no omite ningún pin legítimo del vecino (sin regresión bajo Ley 21.719).
   - En Laravel 13, `Illuminate\Database\Query\Builder::where()` dentro de `orWhereExists` convierte `BackedEnum` vía `castBinding()` (`enum_value()`), ligándolo como parámetro preparado `'central'` sin SQL interpolado y compatible con PHPStan nivel 8.
   - [AnonimizarDenunciantes.php](file:///home/cesar/ai-worktrees/seg-ubic-manual/app/Console/Commands/AnonimizarDenunciantes.php#L30-L33) y [AnonimizarDenunciantes.php](file:///home/cesar/ai-worktrees/seg-ubic-manual/app/Console/Commands/AnonimizarDenunciantes.php#L155-L160), más [CHANGELOG.md](file:///home/cesar/ai-worktrees/seg-ubic-manual/CHANGELOG.md#L18-L19), coinciden con los textos desfasados a corregir.

2. **Tests (n4 y n5) y criterios verificables:**
   - Todos los imports usados por `n4` y `n5` ya existen en [AnonimizarDenunciantesTest.php](file:///home/cesar/ai-worktrees/seg-ubic-manual/tests/Feature/AnonimizarDenunciantesTest.php#L5-L14) y [PersonaTitularDeDatosTest.php](file:///home/cesar/ai-worktrees/seg-ubic-manual/tests/Feature/PersonaTitularDeDatosTest.php#L5-L13).
   - `n4` y `n5` fallan en rojo con el código actual (redondean al coincidir `user_id IS NULL` y `NOTA_AUTOMATICA`) y pasan en verde solo cuando se añade el filtro de origen `Central`, mientras los tests existentes `n1`, `n2` y `n3` impiden que una implementación que borre el `orWhereExists` o `whereNull('user_id')` pase en falso positivo.
   - El margen de [DocumentacionAlDiaTest.php](file:///home/cesar/ai-worktrees/seg-ubic-manual/tests/Feature/DocumentacionAlDiaTest.php#L291-L311) respecto de [README.md](file:///home/cesar/ai-worktrees/seg-ubic-manual/README.md#L54) (7099 pruebas declaradas frente a `7049+`, margen de 100) admite sin problema los 2 tests nuevos.
   - Los scripts y herramientas de verificación (`verificar.sh`, `~/bin/carga-segura`, `red-team-fuzzer`, `universal-pattern-detector`) existen en el entorno y los comandos son verificables.

3. **Seguridad y notas menores no bloqueantes:**
   - Sin riesgos de inyección SQL, IDOR, SSRF ni exposición de secretos.
   - Como detalle menor de referencia en el texto explicativo (no afecta la ejecución): en la Tarea 1 se cita [IncidenteNota.php](file:///home/cesar/ai-worktrees/seg-ubic-manual/app/Models/IncidenteNota.php#L86) para `OrigenDeNota::Central`, aunque línea 86 usa `OrigenDeNota::Vecino` y `OrigenDeNota::Central` está en la línea 92.

CRITICA: SIN_OBJECIONES

[exited with code 0]
```
