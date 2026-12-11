# Bloqueo: la suite completa no puede dar exit 0 en este worktree

Me detuve **antes del commit y de las verificaciones finales**. El cambio está hecho y sin commitear en el worktree (63 rutas modificadas, borradas o nuevas).

## Qué difiere del plan

El plan pide `carga-segura recordatorios-isla -- ./vendor/bin/pest` con exit 0. Eso no se puede lograr en este worktree, y no por el cambio.

**Corrida literal del plan** (evidencia en `verificacion.txt`, tarea 1, `exit=2`): `214 failed, 612 warnings, 6 passed`.
- Causa: `Illuminate\Encryption\MissingAppKeyException`. El worktree **no tiene `.env`** (solo `.env.example`) y el plan prohíbe editarlo.
- Con eso, `CredencialesDePlantilla::comprobar()` sale en la primera línea (`blank(config('app.key'))`), así que también fallan los candados de `HigieneDeDespliegueTest` sobre contraseñas de plantilla.

**Corrida con `APP_KEY` solo en el entorno del proceso** (un valor aleatorio; no edité `.env`): `10 failed, 816 warnings, 6 passed`. Los 10 fallos restantes:

| Test | Causa |
|---|---|
| `EsquemaDiagramaTest` (2) | usa `information_schema.statistics`: necesita MariaDB, aquí corre en SQLite |
| `Panel\WaitlistMetricsTest` (1), `Waitlist\DoubleOptInTest` (2), `Waitlist\RetencionDeLaListaTest` (2), `Waitlist\WaitlistSignupModelTest` (1) | `ON CONFLICT … VALUES(value)` y otro SQL propio de MariaDB: en SQLite dan `near "VALUES": syntax error` |
| `SaludDelSistemaTest > no expone contraseñas…` (1) | depende de la config `database.connections.mysql.*`, que sin `.env` no existe |
| `SkillsDelProyectoTest > la copia del repo no se separó de la del equipo` (1) | **lo causa el plan** (ver abajo) |

Hay una MariaDB escuchando en `127.0.0.1:8212`/`3306`, pero es la del checkout principal. Usarla pisaría la base `sistema_test` de otras sesiones (CLAUDE.md, sección tests). `tools/dev/test-aislado.sh` usa Docker, que tengo prohibido. No lo hice.

## Conflicto entre el plan y un test existente

El plan manda quitar las menciones a `muni-graneros/laravel-muni-ui` de `.claude/skills/blade-livewire-design/SKILL.md`. `tests/Feature/SkillsDelProyectoTest.php:81` compara el md5 de esa copia con `~/.claude/skills/blade-livewire-design/SKILL.md`. Editar la copia del repo la separa de la del equipo (`ea29e08b…` frente a `bc049b65…`), y el test falla en este equipo. En CI y en el contenedor se salta, porque ahí no existe `~/.claude`.

Saldría con una de estas dos decisiones, y es del arquitecto:
1. Editar también la copia del equipo (`make skills-sync` va en sentido equipo→repo, así que habría que hacer el cambio primero allá).
2. Revertir la edición del SKILL.md y dejar esas menciones como (D) o conocimiento de la skill.

Hice lo literal del plan y no toqué `~/.claude`.

## Qué sí está verificado

- Tests nuevos y ajustados (Tn, 13 archivos), con `APP_KEY` por entorno: **3 passed, 77 warnings, 0 failed** (356 assertions). Los «warnings» son un aviso de Pest por el `.env` ausente, no fallos.
- Rojo registrado con `verificar.sh` (`rojo=1`, `exit=2`) antes de los cambios.
- `actionlint .github/workflows/*.yml` → exit 0. `pint --dirty` → passed.
- PHPStan no corrido: lo pide el plan solo si hay cambios PHP fuera de tests, y los hay (`app/Http/Controllers/ReadyzController.php`, `bootstrap/app.php`, `app/Http/Middleware/NoncePorPeticion.php` y `routes/web.php` solo en comentarios). Queda pendiente.

## Otras desviaciones menores, para que el arquitecto las valide

1. **No existe servicio `scheduler`**: el plan lo menciona, pero el agendador corre dentro del `worker` (supervisord: `queue:work` + `schedule:work`). Un servicio aparte lo ejecutaría dos veces. El compose tiene `app` y `worker`, y el test exige que no haya `scheduler`.
2. **`/readyz` no existía**: lo agregué (`ReadyzController`, ruta en `bootstrap/app.php` sin middleware, `ReadyzTest`).
3. **El entrypoint de producción no se tocó**: su bloque `/app/.env.host` es condicional (`if [ -f … ]`), no una exigencia. Con `env_file` las variables llegan por el entorno del proceso y Laravel las lee de ahí.
4. **El worker pasa por el entrypoint de producción** (antes heredaba el de desarrollo). Ejecuta el comando como `www-data` tras comprobar la base y nunca migra. Ajusté `MigracionesNoSeAplicanSolasEnProduccionTest` en consecuencia.
5. **Quité más de lo que el plan lista**, por ser clase (I): el servidor MCP `github` de `.mcp.json` (su token era `GH_PAT_MUNI`), el target `new` del Makefile, `tools/usar-paquete-compartido.php`, `docs/PAQUETE-COMPARTIDO.md`, los 3 `*.bak-*` y `public/vendor/muni-ui/` (3 archivos huérfanos del paquete municipal, sin referencias).
6. **`.scaffold-meta.json` sigue con `"entidad": "kraftdo"`** (metadato histórico del generador; el plan solo menciona `scaffold.json`).
7. **No toqué** `.claude/skills/*` más allá de lo del plan (la tabla de versiones de `blade-livewire-design` nombra repos municipales; las skills `auditoria-seguridad` y `catalogo-funcional` nombran «muni-kit»), ni `tools/aplicar-frontend-inertia-react.php` y `tools/paletas-de-entidad.php` (código del generador con la entidad `muni`), ni `.githooks/pre-commit`, que tengo prohibido editar.

## Para continuar

Con tu decisión sobre el SKILL.md y sobre cómo dar a la suite una base MariaDB y un `APP_KEY` sin tocar `.env`, retomo en: commit único → `verificar.sh … final` (suite, PHPStan, escáneres, árbol limpio) → `reporte.md`.
