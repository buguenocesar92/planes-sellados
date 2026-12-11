# Reporte — feria-shield-reintento

Repo: `feria-graneros` (Municipalidad de Graneros). Worktree `/home/cesar/ai-worktrees/feria-entrypoint`, rama
`bugfix/claude-shield-generate-reintento-20261206`.

## Commit

- `73383fe50f02123805afc6025b1c46db193220b5` — «Shield en el arranque de producción: un reintento y, si falla, se corta»
- Base: `d2f175fa1e68048b558b86e2e460c382ea620cb6` (`d2f175f`, `origin/develop`).
- Archivos del commit (exactamente 3): `CHANGELOG.md`, `docker/docker-entrypoint.prod.sh`,
  `tests/Unit/EntrypointDeProduccionReintentaShieldTest.php` (261 inserciones, 1 borrado).
- Commit local, sin push ni PR: el plan los deja fuera de alcance.

## Qué cambió

- `docker/docker-entrypoint.prod.sh`: función nueva `con_un_reintento "<paso>" <comando…>` justo debajo de
  `como_app()`. Intenta; si falla, avisa a stderr (`⚠️  Falló: <paso>. Se reintenta una vez en 5 segundos...`),
  espera 5 s, reintenta una vez; si pasa, dice por stdout (`✅ <paso>: listo al segundo intento.`); si vuelve a
  fallar, avisa a stderr (`❌ Falló dos veces: <paso>. …`) y corta con `exit 1`. La salida del comando NO se
  redirige: el error real queda en el log del contenedor.
- La invocación de `shield:generate` pasa de `… || true` a
  `con_un_reintento "generar los permisos de Shield (panel feria)" como_app php artisan shield:generate --all --option=permissions --panel=feria --no-interaction`,
  en UNA línea (para que el candado `CiPruebaLasPoliciesDelRepoTest` siga viendo `--option=permissions`).
- `tests/Unit/EntrypointDeProduccionReintentaShieldTest.php` (nuevo, 4 casos): el primero lee el texto del script;
  los tres siguientes EJECUTAN una copia del entrypoint real de principio a fin con `/app` en un directorio
  temporal, dobles de `su-exec` y `php` primero en el PATH y `sleep` reemplazado por una función de shell
  inyectada tras `set -e`.
- `CHANGELOG.md`: entrada «2026-12-06 · Arranque de producción».

## Cifras (copiadas de `verificacion.txt`)

| Momento | Comando | Salida | Exit |
|---|---|---|---|
| 1.2 rojo | `pest tests/Unit/EntrypointDeProduccionReintentaShieldTest.php` | `Tests:    3 failed, 1 passed (14 assertions)` | 1 (rojo esperado) |
| 1.4 verde | ídem | `Tests:    4 passed (38 assertions)` | 0 |
| 1.5 busybox | `SHELL_DE_PRUEBA="busybox sh" …` | `Tests:    4 passed (38 assertions)` | 0 |
| 1.5 sintaxis | `sh -n … && busybox sh -n …` | `SINTAXIS_OK` | 0 |
| 1.6 no regresión | suite de los 6 archivos que leen el entrypoint | `Tests:    41 passed (978 assertions)` | 0 |
| final | misma suite | `Tests:    41 passed (978 assertions)` | 0 |

- Rojo: fallaron exactamente los tres casos que el plan anticipa (`|| true` presente; 1 intento en vez de 2;
  exit 0 en vez de 1) y pasó el caso «si pasa a la primera, sigue con un solo intento».
- Verde: los 4 casos pasan, con dash (`sh`) y con el ash de busybox (el shell de la imagen Alpine, la ruta de
  `make test`).
- 1.6a (inventario): exit 0 con exactamente los 7 archivos esperados — `tests/Feature/ArranqueDeProduccionTest.php`,
  `tests/Feature/AuditoriaDeDependenciasBloqueaTest.php`, `tests/Feature/CiPruebaLasPoliciesDelRepoTest.php`,
  `tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php` (solo lo nombra en un comentario; no se corre en local),
  `tests/Unit/EntrypointDeProduccionReintentaShieldTest.php`, `tests/Unit/MigracionesNuncaSolasTest.php`,
  `tests/Unit/MitigacionPhp2ShellTest.php`. No hay candado fuera de esa lista.
- 1.8 (Pint): `{"tool":"pint","result":"passed"}`, el archivo quedó sin cambios. El pre-commit volvió a correr Pint
  sobre lo staged y no tocó nada.
- 1.9: `.superpowers/` está ignorado (`IGNORADO`), confirmado antes del commit.
- 1.10: árbol limpio y exactamente los 3 archivos en el commit.

## Escáneres

- `red-team-fuzzer --base d2f175f .` → `Alcance: diff contra d2f175fa1e68 · 3 archivos analizados` ·
  `Hallazgos: 0 ALTO, 0 MEDIO` · exit 0.
- `universal-pattern-detector --with-semgrep --base d2f175f .` → `Alcance: … · 0 archivos analizados` ·
  `Hallazgos: 0 ALTO, 0 MEDIO, 0 BAJO` · exit 0.

El detector de patrones analizó 0 archivos (no cubre `.sh` ni este test); su verde aporta poco. La cobertura real de
este cambio es el test que ejecuta el entrypoint.

## Pendientes

- Push, PR, merge y despliegue: fuera de alcance del plan, no ejecutados. La rama queda local.
- `database/seeders/PermisosRolesSeeder.php` y `app/Console/Commands/ProvisionProduccion.php` siguen llamando
  `Artisan::call('shield:generate', …)` sin mirar el código de salida: fuera de alcance (el seeder corre solo si la
  generación del entrypoint ya pasó, y una excepción sí se propaga).
- El entrypoint de DESARROLLO (`docker-entrypoint.sh:74`) conserva su `|| true`: es desarrollo, no lo pidió César.
- `filament:optimize || true` queda como está: no son permisos.
- La revisión automática de seguridad del plugin `security-guidance` no pudo leer la respuesta del modelo al revisar
  el commit (queda en `/home/cesar/.claude/security/log.txt`); el commit se creó igual, con gitleaks del pre-commit en
  verde («no leaks found»). Si se empuja desde Claude Code, esa revisión se hace en el push.
- `bloqueo.md` no se creó: no hubo ninguna desviación de las cifras del plan.

## Riesgo de despliegue

Aviso a César: un fallo de `shield:generate` ahora corta el arranque. Antes terminaba en `|| true`; si hoy falla en
silencio en producción, el próximo arranque deja el contenedor `app` en bucle de reinicio con «Falló dos veces:
generar los permisos de Shield (panel feria)». Antes de desplegar hay que buscar en los logs actuales de producción
(`docker compose logs app`) la salida de `shield:generate` y confirmar que hoy termina sin error.
