# Escalado (arquitecto, 3-dic-2026): 4 rondas sin APROBADO

`claude-arquitecto.sh revisar` salió 3 (ESCALAR) antes de la ronda 5; Gemini no llegó a revisar.

## Única diferencia de fondo con Codex
Codex pide tres veces restaurar `expect(views.length).toBeGreaterThan(20)` en `frontend/src/layoutOverflow.test.ts`.
Es imposible sin agregar vistas: la base 39c83a9 tenía 22 vistas y el carril borró las 3 de campañas
(CampaignDetail, CampaignEdit, Campaigns), quedan 19. Con `> 20` el test falla siempre (rojo registrado en la ronda 3).
Decisión del arquitecto: `> 18` (falla si se pierde cualquiera de las 19), con comentario en el test (e5710a5).
Evidencia: bloque `contar-vistas.sh` en `verificacion.txt` (tarea 4, exit 0).

## El otro ítem de la revisión 4 ya está resuelto
Los verdes de pytest de las Tareas 2, 3 y 5 se re-registraron con `-m "not e2e and not perf and not docker"` (exit 0).

## Quién destraba
Opus (cuota semanal desde el 6-dic 13:00) en modo `confirmar`/revisión, o César. No se relanza Codex.
