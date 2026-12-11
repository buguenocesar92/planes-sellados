# Plan: el contrato de permisos de la API coincide con el permisos.js final del panel

Worktree `/home/cesar/Dev/muni/.worktrees/api-contrato-permisos-20261107` (rama `feature/claude-api-contrato-permisos-20261107`
desde origin/develop). PHP 8.5: tests `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh contrato <rutas>`,
PHPStan con `--entrypoint php`, Pint `test-aislado.sh contrato --pint`; commits con `PATH=/tmp/php85-path:$PATH`.
Registra con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-contrato-permisos <N|final> [--rojo] '<cmd>'`.
Commits `git commit --only -- <rutas>`, español, sin atribución a IA. No hagas push. Si `vendor/` no existe o difiere del
lock, instálalo con `composer install` dentro del contenedor (`--entrypoint composer`).

## Diagnóstico

La API (release 2 + formularios) tiene un contrato de permisos generado desde `app/src/lib/permisos.js` del panel con un
test de paridad (búscalo: JSON versionado y su test). La integración del panel
(`/home/cesar/Dev/muni/.worktrees/vp-integracion-front-20261106/app/src/lib/permisos.js`, rama `release/ferias-front-20261106`)
agregó acciones (`configurar_equivalencias`, `configurar_sectores`, `guardar_plantilla`, `crear_feria_desde_plantilla`,
`consultar_reportes`, `exportar_reportes`, `consultar_bitacora`) y el permiso `exportar_contacto`, y eliminó el alias
`configurar_ferias`. La API aún acepta `configurar_ferias` (p.ej. `PermisoFormularios`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, es regenerar un contrato y quitar un alias.

## Tarea 1 — Regenerar el contrato y quitar el alias

- Regenera el JSON del contrato desde el `permisos.js` de la integración con el mismo script/procedimiento que usó la
  sincronización (si es un script, úsalo; si fue manual, documenta el comando en el commit). El test de paridad debe
  pasar contra el nuevo contrato (actualiza la huella/versión que el test fije).
- Elimina el alias `configurar_ferias` en toda la API (búscalo); `ferias:formularios`/`editar_feria` dependen solo de
  `gestion_ferias` (devs global). Test: un admin con `configurar_ferias` y sin `gestion_ferias` NO obtiene la ability ni
  pasa la acción (403); con `gestion_ferias` sí.
- Commit: `fix(permisos): el contrato de la API coincide con el panel y sin alias configurar_ferias`.

## Tarea 2 — Verificación final

`final`: suite completa, PHPStan completo, Pint, `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`.

## Fuera de alcance

Cambios de comportamiento distintos del alias.

PLAN_LISTO
