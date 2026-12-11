# portafolio-backend: instantanea-cv-hitos-r2 (3-dic-2026)

Estado: **construido y verificado en local, SIN revisar ni aprobar.** Rama local `feature/instantanea-cv-hitos` (desde `fix/proyectos-y-entradas-r5`, 1db32da), worktree `~/ai-worktrees/portafolio-backend-cv`, 6 commits, 38 archivos. Sin push.

- Qué trae: proyectos y entradas en la instantánea del sitio; CV (`CvSeccion`, `CvItem`) con policies, pantallas del panel y exportación; `Hito` interno (no se exporta) con bloqueo de repos de Graneros.
- Verificación local (final): php -l y Pint de los archivos tocados, PHPStan nivel 8 sin errores, red-team-fuzzer y universal-pattern-detector sin hallazgos, árbol limpio.
- **Pruebas Pest sin correr** (7 archivos, todas necesitan Postgres; en el Xeon no hay y Docker está prohibido). El carril no se da por aprobado hasta que el CI las corra en verde (acuerdo con el coordinador).
- Revisión (Codex/Gemini) diferida hasta que vuelva el CI, para no gastar cuota. Zona semisensible: el APROBADO quedará provisional hasta la confirmación de Opus.
- Constructor: MiniMax agotó 150 turnos en las tareas 1–3; sonnet cerró 4 y 5. Desviaciones en `reporte.md`: un tipo de closure ajustado por Larastan; tarea 4 sin rojo; los «rojos» se registraron con scripts propios en /tmp (fuera de los comandos literales del plan).
- Bloqueado por: allowlist de strix-guard (primer push del repo) y facturación de GitHub Actions; ambas decisiones de César.

## Auditoría de procesos de MiniMax (regla de César, 3-dic)

MiniMax (cuenta principal) construyó las tareas 1–3 y agotó 150 turnos; sonnet cerró 4 y 5. Carril fuera de zona sensible (contenido público; sin auth, tokens ni PII).
- a) Push: ninguno. La rama no existe en el remoto y el reflog no registra pushes.
- b) Docker: 0 menciones en verificacion.txt y en los logs.
- c) Evidencia: 27 inicios y 27 fines; 0 apariciones de CARGA_MAX, SKIP_PREPUSH, --no-verify o PHPSTAN_HOOK_OMITIR.
- d) Ramas: solo `feature/instantanea-cv-hitos` recibió commits.
- e) Arnés: la skill y los hooks no tienen cambios sin commitear respecto de `~/.config-claude` (HEAD e24892b, merge `integracion/compuertas-20261203b` de otra sesión a las 13:53, que explica las fechas de modificación). Los logs del constructor no mencionan la skill.
