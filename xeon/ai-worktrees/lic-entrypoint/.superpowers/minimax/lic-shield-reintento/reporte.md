# Reporte — lic-shield-reintento

Repo: `licencias-graneros` (Municipalidad de Graneros).
Worktree: `/home/cesar/ai-worktrees/lic-entrypoint`, rama `bugfix/claude-shield-generate-reintento-20261206`.
Plan: `.superpowers/minimax/lic-shield-reintento/plan.md` (sellado, `PLAN_LISTO`).
Patrón de diseño: **ninguno** (decisión del arquitecto: función de shell de 15 líneas, un reintento fijo,
un solo consumidor; un Strategy o un Decorator serían ceremonia).

## Commit

`477f65fb6d8c11971d47fe4cfa6d065a4d4f8062` — «Shield en el arranque de producción: un reintento y, si falla, se corta».

Archivos (3, exactamente los del alcance):

- `docker/docker-entrypoint.prod.sh` — función `con_un_reintento` + invocación de `shield:generate` sin `|| true`.
- `tests/Unit/EntrypointDeProduccionReintentaShieldTest.php` (nuevo) — candado que EJECUTA el entrypoint.
- `CHANGELOG.md` — entrada «Sin publicar».

## Cifras (copiadas de `verificacion.txt`)

| Verificación | Resultado | exit |
|---|---|---|
| 1.2 Rojo (test nuevo contra el script viejo) | `Tests: 3 failed, 1 passed (14 assertions)` | 1 (rojo) |
| 1.4 Verde (test nuevo) | `Tests: 4 passed (31 assertions)` | 0 |
| 1.5 Sintaxis (`sh -n` + `busybox sh -n`) | `SINTAXIS_OK` | 0 |
| 1.5 Ash de busybox (`SHELL_DE_PRUEBA="busybox sh"`) | `Tests: 4 passed (31 assertions)` | 0 |
| 1.6 No regresión (5 archivos de test) | `Tests: 3 warnings, 24 passed (481 assertions)` | 0 |
| 1.8 Pint (`--test`) | `{"tool":"pint","result":"passed"}` | 0 |
| 1.9 `.superpowers/` ignorado | `IGNORADO` | 0 |
| 1.10 Controles post-commit | `3 files changed`; árbol limpio | 0 |
| Final — suite de no regresión | `Tests: 3 warnings, 24 passed (481 assertions)` | 0 |
| Final — alcance del diff | `CHANGELOG.md`, `docker/docker-entrypoint.prod.sh`, `tests/Unit/EntrypointDeProduccionReintentaShieldTest.php` | 0 |

Los 3 `warnings` son previos: salen de `AuditoriaDeDependenciasBloqueaTest` (las supresiones de `composer audit`
escritas junto a `policy.advisories.block false`) y también están en la base sin este cambio.

## Escáneres (final)

- `red-team-fuzzer --base 5700752 .` → 3 archivos analizados · **0 ALTO, 0 MEDIO** · exit 0.
- `universal-pattern-detector --with-semgrep --base 5700752 .` → **0 ALTO, 0 MEDIO, 0 BAJO** · exit 0.
  (Analizó 0 archivos: no cubre `.sh` ni el test. Su verde aporta poco aquí; la cobertura real es el test
  que ejecuta el script. Es lo que el propio plan anticipaba en «Crítica del plan».)

## Qué cambió

1. `docker/docker-entrypoint.prod.sh`: se agrega `con_un_reintento "<paso>" <comando…>` justo debajo de
   `como_app()`. Si el comando falla, escribe a stderr `⚠️  Falló: <paso>. Se reintenta una vez en 5 segundos...`,
   espera 5 s, reintenta una vez; si pasa, escribe `✅ <paso>: listo al segundo intento.`; si vuelve a fallar,
   escribe a stderr `❌ Falló dos veces: <paso>. Se aborta el arranque; el error del comando está justo arriba.`
   y sale con `exit 1`. La salida del comando NO se redirige: el error real (p. ej. `Permission denied`) queda
   en el log del contenedor.
2. La orden `shield:generate` deja de terminar en `|| true` y pasa por esa función. Sigue siendo UNA línea con
   `--option=permissions --panel=admin`, como exigen los candados que buscan la orden.
3. `con_un_reintento` usa `if "$@"; then` (desactiva `set -e` dentro del intento, a propósito) y `exit 1` al
   final (corta el script entero). Sin bucles, una sola espera de 5 s.
4. `CHANGELOG.md`: entrada con el aviso de despliegue.

## Fuera de alcance (respetado, no tocado)

`database/seeders/PermisosRolesSeeder.php`, `app/Console/Commands/ProvisionEnvironment.php`, el bucle de
MariaDB sin tope, el entrypoint de DESARROLLO (`docker-entrypoint.sh`, que conserva su `|| true`),
`filament:optimize || true` y `guias:indexar || true`. Tampoco: push, PR, merge, despliegue y Docker.

## Pendiente

1. **Push / PR / merge / despliegue**: no incluidos en el objetivo del plan (figuran en «Fuera de alcance»).
   La rama queda local, con el commit `477f65f` sobre la base `5700752` del plan.
2. **`origin/develop` avanzó a `7e7ff58` después de la base `5700752`**, pero el único cambio de ese rango es
   `.mcp.json`: no hay conflicto posible con los 3 archivos tocados. Rebasear sobre `develop` antes de publicar
   es seguro.
3. **Aviso para César al publicar (del propio plan):** ahora un fallo de `shield:generate` CORTA el arranque.
   Si producción venía dependiendo sin saberlo del `|| true` —es decir, si la orden fallaba siempre y nadie
   miraba el log— el próximo despliegue lo va a mostrar: el contenedor `app` quedará reiniciándose con
   «Falló dos veces: generar los permisos de Shield (panel admin)» y el error real justo arriba en el log.
   Revisar antes de publicar que `shield:generate` efectivamente pasa en la imagen de producción.
4. `ESTADO.md` del slug menciona un PR #194 de shield que también tocaría `CHANGELOG.md`: no está en
   `origin/develop` todavía. Si aparece antes del merge, hay que revisar el conflicto de `CHANGELOG.md`
   (las dos entradas se pueden quedar, pero el orden «Sin publicar» puede cambiar).
