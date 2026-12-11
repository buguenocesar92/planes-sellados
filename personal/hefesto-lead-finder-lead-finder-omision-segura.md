# hefesto-lead-finder — configuración segura por omisión (lead-finder-omision-segura, r3)

Fecha: 2 de diciembre de 2026. Rama local `feature/lead-finder-omision-segura` (desde fc63458), sin push.
Veredicto: APROBADO por Claude Opus 5.5 (revisión definitiva; Copilot y Codex sin cuota).

## Qué quedó
- Retención encendida por omisión (`RETENTION_ENABLED=true`, `RETENTION_GRACE_DAYS=30`) con período de informe: se arma,
  informa y solo purga tras confirmación de un admin (`retention-confirm`, API 409/503). Sin tabla, nunca purga;
  apagada, desarma.
- Regla única de dato personal `is_personal_contact` (celulares, WhatsApp, correos de dominio gratuito) aplicada por los
  cuatro escritores; la marca solo se pone. Exportación filtrada.
- Migración 0015 de backfill: conteos y un UPDATE, sin importar `app`, `downgrade` vacío.
- Documentación: tres runbooks con «Al actualizar a esta versión».
- Texto legal: Ley 21.719 vigente desde el 15-oct-2027 (Ley 21.855), constante con test.

Commits: f569102, 9343ff1, 96d05e1, b93d122, cdcd69c, e34af8b.

## Proceso
r1 cortado (MiniMax escribió llamadas a herramientas como texto); r2 rechazado por dos defectos del plan
(chequeo `CARGA_MAX` que se encontraba a sí mismo y cierre registrado como `final`); r3 con evidencia limpia
(20 inicios, 20 fines) y base ajustada al commit previo al código.

## Pendiente de César (antes del merge)
- Tratar los correos de dominio gratuito (Gmail, Hotmail) como dato personal: los saca de las exportaciones por omisión
  y los borra a los 180 días.
- Push y PR: el CI de GitHub de la cuenta personal está detenido por facturación desde las 05:17.

## Observaciones del revisor (no bloquean)
- La migración compara correos sin quitar espacios finales (la app sí los quita).
- `retention-confirm` imprime «efectiva desde» aunque ya esté activa.
- El commit de la Tarea 1 dejó de versionar `backend/public_lead_finder.egg-info/` (salida de build).

## Auditoría del constructor MiniMax (3-dic-2026, decisión de César vía dev-8e)

Carriles de zona sensible (datos personales) construidos con MiniMax: `lead-finder-omision-segura` (r1, r1b),
`lead-finder-sin-envio` (r1, r2) y `lead-finder-sin-envio-r3` (MiniMax hasta la Tarea 2; T3–T7 pasan a sonnet).
- a) Push: ninguno. `feature/lead-finder-omision-segura` sin rama remota y sin push en el reflog.
- b) Docker: en `lead-finder-sin-envio` (r1) el constructor corrió tests que levantan Docker (`docker run`/`docker rm -f` de los tests de Caddy aparecen en la evidencia). Ya registrado: se repitió en el r2 con `-m "not docker"` y el plan prohíbe Docker. En `omision-segura` no hay Docker.
- c) Evidencia: sin `CARGA_MAX`, `SKIP_PREPUSH` ni `--no-verify`. `omision-segura` tiene 11 inicios y 9 fines (cortes del Bash headless; motivo del r2); `sin-envio` 43/43.
- d) Ramas: solo la del carril. `feature/lead-finder-sin-prueba-env` (1-dic 16:46–17:02) es un carril aparte, anterior y en su propio worktree; `feature/lead-finder-telefono-sin-fuga` la creó el arquitecto.
- e) Arnés: los cambios de la skill desde el 1-dic son commits del repo `~/.config-claude` hechos por otras sesiones, sin cambios sin commitear en scripts; los hooks `arquitecto-*` vivos son idénticos a los de la skill; `guard-bash.sh` cambió por commit del coordinador (1-dic 20:28).
