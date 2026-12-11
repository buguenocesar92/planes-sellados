# seg-doc-token — PENDIENTE.md deja de decir que el token de terreno va sin cifrar

Rama `docs/token-terreno-cerrado` desde `origin/develop` @ `ed21d6f8`. Sin push (lo hace el arquitecto).

## Diagnóstico

- El token de terreno se guarda cifrado desde la 1.3.11: plugin propio `TokenSeguro`, AES-GCM con clave no exportable del Keystore. Entró en `a4e37d7e` (PR #380) y está en main (PR #381, tag `v1.3.11`); la entrada del CHANGELOG está en la 1.3.11.
- `docs/PENDIENTE.md:1202-1207` todavía lo da como abierto («se guarda sin cifrar en `@capacitor/preferences`… decide César»), y `docs/PENDIENTE.md:1312-1313` repite «Sigue abierta la del token de terreno sin cifrar».
- El mismo archivo marca lo cerrado con `~~…~~ — **RESUELTO**: …` (ver `docs/PENDIENTE.md:1208`).

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: es un cambio de documentación.

## Tarea 1 — Marcar el ítem como resuelto

1. `docs/PENDIENTE.md:1202-1207`: tachar la primera oración del ítem al estilo de la línea 1208 y seguir con: «— **RESUELTO** en la 1.3.11 (`a4e37d7e`, PR #380): el token vive cifrado con AES-GCM y una clave no exportable del Keystore (plugin propio `TokenSeguro`, sin dependencia de terceros). La migración desde Preferences borra el token en claro, la falla es cerrada (nunca vuelve a escribir en claro) y el cierre de sesión borra todo. Lo cobran `TokenDeSesionTest` (unitario, en el CI) y `token-seguro.test.ts`. Falta solo la prueba en teléfono real (`connectedDebugAndroidTest` y actualizar desde 1.3.10 con sesión abierta).» Se conserva la oración «revocar el token, rotar la contraseña o quitar el rol… ante un teléfono perdido», que sigue valiendo.
2. `docs/PENDIENTE.md:1312-1313`: borrar el ítem «Sigue abierta la del token de terreno sin cifrar…».
3. Nada más del archivo cambia.

Verificación (desde la raíz del worktree):
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-doc-token 1 '~/bin/carga-segura seg-doctoken-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-doc-token tests/Feature/DocumentacionAlDiaTest.php'`
- `verificar.sh seg-doc-token 1 'test "$(grep -c "token de terreno sin cifrar" docs/PENDIENTE.md)" = 0'`

Commit: `docs: el token de terreno cifrado en el Keystore ya está resuelto (1.3.11)`.

## Verificación final

`verificar.sh seg-doc-token final` con el comando de `DocumentacionAlDiaTest` de arriba, `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`. Si no hay vendor: `~/bin/carga-segura seg-doctoken-install -- composer install --no-interaction` antes.

## Fuera de alcance

Código, tests, CHANGELOG (ya trae la entrada de la 1.3.11), otros ítems de PENDIENTE.md. Push, PR, merge.

## Crítica del plan

Plan mecánico de documentación; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
