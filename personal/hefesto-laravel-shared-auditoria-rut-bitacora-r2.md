# hefesto-laravel-shared: RUT, SSO y bitácora (r2, 2-dic)

- PR #14 https://github.com/buguenocesar92/hefesto-laravel-shared/pull/14 (bugfix/claude-auditoria-rut-bitacora-r2 → develop), head cef6f11. Zona sensible (datos personales).
- Qué: RUT con forma canónica sin ceros a la izquierda; formato validado antes de limpiar (texto alrededor ya no pasa); SSO toma el RUT solo del claim dedicado, sin caer a preferred_username; el trigger de la bitácora congela created_at y solo deja soltar titular_type; CHANGELOG 0.3.0 con lo que rompe a adoptantes.
- Construcción: MiniMax T1 y se cortó por 429; sonnet T2–T5. Tarea 6 (enmienda): merge de develop tras #12, sin rebase; base re-sellada en d96d4ca4.
- Revisión: Claude (opus) APROBADO antes del merge; tras el merge, Gemini (neon-high) APROBADO provisional y Claude confirmó APROBADO. Control manual OK.
- CI 3/3 pass, headRefOid = HEAD, MERGEABLE.
- Pendiente: merge (coordinador). Al fusionar, avisar versión a dev-2c (procedencia sigue).

## Auditoría de procesos MiniMax (3-dic, regla de César)
Constructor: **autoría no determinable con certeza.** El único log de MiniMax que queda (`construccion-1.log`, 04:17) es
un intento que solo dio 429 (dos veces), y el log del constructor Claude se sobrescribió con su última corrida (Tarea 6,
merge de develop, 04:37). Los commits 09e014c (04:00) y 3cc9f12…75c350e (04:19–04:20) no tienen log que los atribuya.
- a) Push: `update by push` del remoto a las 04:21 y 04:38, ambos del orquestador tras cada cierre (el plan lo prevé); 0
  push en el log del constructor. Cumple.
- b) Docker: 0 apariciones; sin «## Docker permitido». Cumple.
- c) Evidencia: inicio=fin (23/23); 0 `CARGA_MAX`, `SKIP_PREPUSH` o `--no-verify`. Cumple.
- d) Ramas: el reflog solo muestra `bugfix/claude-auditoria-rut-bitacora-r2` y desprendimientos a las bases (sellado). El
  diff toca `src/RutHelper.php`, `src/RutValido.php`, `src/Sso/SsoClaims.php`,
  `src/Privacidad/InmutabilidadEnBaseDeDatos.php`, una migración de la bitácora, sus tests y `CHANGELOG.md`. Cumple.
- e) Arnés: sin cambios atribuibles al constructor. `~/.config-claude/hooks/guard-bash.sh` tiene mtime 2026-12-01 20:26, antes de cualquier corrida de MiniMax de estos carriles (la primera, 2-dic 02:4x). Los commits de la skill posteriores (2-dic 05:58 y 3-dic 13:53, «zonas sensibles…» e integración de compuertas) son de otras sesiones y posteriores a las corridas. Ningún log del constructor menciona la skill ni los hooks.

- Decisión del coordinador (3-dic): autoría indeterminada en PII → se trata como MiniMax; cualquier rN la construye sonnet.
