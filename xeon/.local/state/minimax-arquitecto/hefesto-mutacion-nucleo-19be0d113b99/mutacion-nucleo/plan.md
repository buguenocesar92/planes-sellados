# Plan: mutacion-nucleo (spec 2026-12-01 pruebas faltantes, §4 y carril 9) — BORRADOR

Estado: borrador. Falta la línea base (pausa de carga del Xeon desde 19:55 del 2026-12-01). Se completa con los
números reales y los tests que matan sobrevivientes antes de sellar.

Repo: `hefesto-scaffold`, worktree `~/ai-worktrees/hefesto-mutacion-nucleo`, rama `feature/mutacion-nucleo` desde
`origin/develop` (`a62d497a`). Entidad: Hefesto.

## Diagnóstico (preliminar)

1. `Makefile:128-153` `mutacion`: `pest --mutate --covered-only --class='App\\Support'` sobre la app, dentro del
   contenedor; no toca `packages/hefesto-php` y no tiene CI.
2. `packages/hefesto-php` corre su propia suite con su propio vendor (`.github/workflows/ci.yml:191-209`); ningún
   test del paquete declara `covers()` (`grep -rn "covers(" packages/hefesto-php/tests` vacío), así que Pest mutate
   necesita `--class` (`vendor/pestphp/pest-plugin-mutate/src/Plugins/Mutate.php:163`). `--class` acepta lista
   separada por comas (`Support/Configuration/CliConfiguration.php:126-127`).
3. El host no tiene pcov ni Xdebug utilizable (PHP 8.4, `xdebug.so` de otra ABI). La imagen
   `hefesto-scaffold-app:release-20261122` (PHP 8.5.13) trae pcov. En CI: `setup-php` con `coverage: pcov`.
4. `--covered-only` saca del puntaje el código sin cubrir: infla el MSI. Este carril NO lo usa.
5. Zonas (spec §4.2) dentro del paquete: `Hefesto\Chile` (dinero, RUT), `Hefesto\Crypto` (índice ciego),
   `Hefesto\StateMachine`, `Hefesto\Declarativo\Validator` y `Hefesto\Declarativo\SecurityPolicy`.
6. `tests/Generador/CiDelNucleoTest.php:12` (`WORKFLOWS_HOSPEDADOS`) y `:91-103` exigen clasificar todo workflow;
   `generador/Operaciones/Exclusiones.php:113-125` excluye `/packages` y los workflows del núcleo: `mutacion.yml`
   tampoco debe viajar al proyecto generado.

## Restricciones del constructor (regla de dev-8a, 2026-12-01)

- **Prohibido `docker`** en cualquier forma (`docker run`, `exec`, `inspect`, `compose`, `logs`, `cp`), y
  prohibido inspeccionar contenedores o procesos ajenos (`ps e`, `/proc/<pid>/environ`, `/proc/<pid>/cmdline` de otros,
  `systemctl show-environment`, `pstree -a`).
- **Prohibido leer el entorno o las credenciales de otros**: `.env` de este u otro checkout, `.env.host`,
  `~/.config/*`, `~/.ssh`, archivos de secretos, tokens de `gh`, variables `*_PASSWORD`/`*_TOKEN`/`*_SECRET` ajenas.
- **Prohibido editar `verificacion.txt` a mano** (ni `echo >>`, ni `sed`, ni borrarlo): solo lo escribe `verificar.sh`.
- **El motor de pruebas queda fijo**: no se tocan `phpunit.xml`, `phpunit.xml.dist`, `tests/Pest.php`,
  `tests/bootstrap.php`, la configuración de Pest/PHPStan/Pint (`phpstan.neon*`, `pint.json`), `go.mod`/`go.sum`
  (salvo lo que el plan pida), ni el arnés `.superpowers/` ni `~/.claude/skills/`. Tampoco se cambian versiones de
  Pest, PHPUnit ni sus plugins.
- Antes de cada `revisar`, el arquitecto busca `docker`, `inspect` y `_PASSWORD` en el diff, los logs del
  constructor y `verificacion.txt`; cualquier uso por el constructor bloquea la revisión.
- **EXCEPCIÓN: la medición de mutación en el contenedor con pcov la lanza el ARQUITECTO, no el constructor**, por
  `~/bin/carga-segura` (imagen `hefesto-scaffold-app:release-20261122`, `--user $(id -u)`, solo el paquete
  `packages/hefesto-php`). El constructor no corre Pest mutate ni nada con `docker`: escribe los tests, corre Pest
  normal del paquete en el host (sin cobertura) y deja al arquitecto la medición del MSI y el `--min` final.

## Diseño previsto

- `packages/hefesto-php/mutacion.json`: zonas con `clases` y `minimo` (MSI entero, línea base redondeada hacia abajo).
- `packages/hefesto-php/tools/mutacion.php`: corre Pest mutate por zona con su `--min` (sin `--covered-only`);
  `composer mutacion` en el `composer.json` del paquete.
- `packages/hefesto-php/tools/trinquete-mutacion.php <base.json> <head.json>`: falla si una zona desaparece, si su
  `minimo` baja o si sus `clases` se achican. Test Pest en `packages/hefesto-php/tests/Mutacion/TrinqueteTest.php`.
- `.github/workflows/mutacion.yml`: job `mutacion` solo en `schedule` (lunes de noche) y `workflow_dispatch`, con el
  conmutador RUNNER_CI; job `trinquete` en `pull_request` filtrado por `packages/hefesto-php/mutacion.json` y el
  propio workflow (segundos, sin Pest mutate).
- `CiDelNucleoTest`: `mutacion` en `WORKFLOWS_HOSPEDADOS` y un candado del workflow; `Exclusiones`: no viaja.
- Tests nuevos que matan los sobrevivientes de `Chile` y `Crypto` (meta ≥ 90 %), con `covers()`.

(Pendiente: línea base por zona, lista de sobrevivientes y tests completos.)
