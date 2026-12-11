# scaffold-laravel-filament-pwa: laravel-muni-ui 0.19.0 → 0.22.2 (23-nov-2026)

PR borrador a develop: https://github.com/muni-graneros/scaffold-laravel-filament-pwa/pull/186. Rama `feature/claude-muni-ui-0222-20261123`, porque el guard del Xeon rechaza el prefijo `chore/`. No hay release ni despliegue.

## Hecho
- `ff4c020`: test `EstilosDeMuniUiConNonceTest`. Quedó rojo con 0.19.0.
- `8549028`: `^0.22.2` en `composer.json`. En el lock solo cambia muni-ui. `filament.css` republicado. `CLAUDE.md` y `CHANGELOG.md` al día. `MuniUiAlDiaTest`.
- `5aa31c7`: el lock conserva `plugin-api-version` 2.11.0. El Composer local es 2.8.9 y lo había bajado a 2.6.0, y la revisión 2 lo pidió.
- Construyó Sonnet headless, porque MiniMax no tenía saldo (rc=6).

## Verificación local
- Pest completo: 1525 pasan, 5 omitidos, exit 0.
- PHPStan, Pint, `composer audit --no-dev`, red-team-fuzzer y universal-pattern-detector: exit 0.
- Para que la suite corriera local, el runner `~/.local/share/scaffold-test/test.sh` necesitó tres cosas:
  - MariaDB de test aislada;
  - Redis aislado: sin él fallaban 30 tests;
  - npm 11 como en CI con Node 26: el npm 10.9.9 del host revienta en `ComandoNewTest` con `edgesOut`. Eso también pasa en develop `470b2bb`, así que no viene de este cambio.

## Pendiente
- **Revisión del arquitecto bloqueada por la compuerta mecánica, por un error mío.** En la ronda 2 le pedí al constructor un chequeo `git diff ... composer.lock | grep -c ... -le 6`. El umbral estaba mal: el bloque legítimo de muni-ui cambia 20 líneas. Ese comando quedó con exit 1 en `verificacion.txt` y la compuerta exige que el último resultado de cada comando sea 0. No se puede volver verde sin editar la evidencia o resellar, y no hice ninguna de las dos cosas. La revisión 2 (Claude) aprobó todo lo demás; su único punto, `plugin-api-version`, ya está corregido en `5aa31c7`. Para cerrar hace falta que el arquitecto confirme con una revisión manual del diff, o que César decida abrir una ronda nueva con un plan de verificación corregido.
- CI del Xeon sobre #186: en curso al cerrar este informe.
- Detalle no bloqueante: no se comprobó si `/admin/login` imprime `<style>` de muni-ui. El test usa `/admin/componentes`.
- Los sistemas generados antes desde el scaffold no se tocan.

## Cierre (ronda 3, slug `muni-ui-0222-r3`)
- El chequeo mal planteado de la ronda 2 se reemplazó por uno estructural, `~/.local/share/scaffold-test/lock-solo-muni-ui.py`: el lock difiere de develop solo en laravel-muni-ui, más `content-hash` y `plugin-api-version` 2.11.0. Rojo contra HEAD y verde contra origin/develop.
- Se selló en el worktree `/tmp/ai-worktrees/scaffold-muni-ui-0222-r3`, con base develop `470b2bb`, y se verificó en `5aa31c7`. La primera vez lo sellé sobre HEAD y la compuerta lo rechazó por «sin cambios».
- No se editó `verificacion.txt` de `muni-ui-0222` ni se reselló.
- Verificación final, todo exit 0: Pest 1525/5 omitidos, phpstan, pint, audit, validate, chequeo del lock y los dos escáneres.
- Revisión: **APROBADO** por Claude Opus; Copilot estaba en enfriamiento.
- #186 salió de borrador.
