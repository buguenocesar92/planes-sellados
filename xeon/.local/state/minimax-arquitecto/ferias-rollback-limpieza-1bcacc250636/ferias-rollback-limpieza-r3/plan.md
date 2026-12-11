# Plan r3: vuelta atrás con imagen local y limpieza de GHCR por tipo de dueño (ferias-api-graneros)

Repo: `ferias-api-graneros`, worktree `~/ai-worktrees/ferias-rollback-limpieza`, rama
`bugfix/rollback-cache-y-limpieza-org`, base `1d94bd810fee9363e4b533cfbb2ad3a383f5b38c` (origin/develop).

## Objetivo

Desde el paso a la organización `Graneros-Municipalidad` hay dos defectos en los workflows:

- (A) La vuelta atrás de `desplegar.yml` levanta la imagen anterior heredando `pull_policy: always` del compose
  (`docker-compose.prod.yml:12` y `:83`). Si la etiqueta anterior ya no está en el registro (la limpieza de GHCR
  borra versiones viejas), el `up` falla justo cuando hace falta volver, aunque la
  imagen esté en el disco del servidor. Se corrige con el patrón ya en producción en atencionvecino
  (`.github/workflows/imagen.yml:562` de su develop): `up -d … --pull missing`, que usa la imagen local si está y solo
  baja la que falta. En el VPS corre Docker Compose v5.8.0, cuyo `up --pull` acepta `always|missing|never`
  (comprobado con `docker compose up --help` como `app-ferias`).
- (B) `limpieza-ghcr.yml` lista y borra por `/users/$OWNER/...` (`:73` y `:124`). Con dueño organización la API
  responde 404, el listado cae en el `::warning::No se pudo listar … se omite` y la limpieza no borra NADA, en silencio.
  Se copia el patrón de atencionvecino (`.github/workflows/limpieza-ghcr.yml:62-80` de su develop): consultar el tipo
  del dueño y usar `/orgs` o `/users`; si la consulta falla o el tipo es otro, fallar sin borrar nada.

- (C) Agregado en r2 (indicación de César vía coordinador, 4-dic-2026): César no autorizó borrar imágenes de forma
  programada. `limpieza-ghcr.yml:22-24` dispara por `schedule` (`cron: '17 5 * * 0'`); se quita el `schedule:` y queda
  solo `workflow_dispatch` (que por defecto simula). El workflow ya está deshabilitado en GitHub.

## Por qué r3 (solo evidencia)

r2 lo construyó Codex: tests y workflows quedaron escritos SIN commit. Su verificación de la tarea 1 se cortó por el
entorno después del `php -l` (bloque abierto en `ferias-rollback-limpieza-r2/verificacion.txt`, ver su `bloqueo.md`);
`verificar.sh` no anexa sobre un bloque abierto y pide un slug nuevo con evidencia desde cero. r3 no cambia ni el
código ni los tests: es el mismo contenido de r2, re-verificado. El arquitecto comprobó a mano que pint, actionlint,
los `grep`, los tests de despliegue (20 passed, 1 skipped) y el `chmod 0755` de los dobles están bien.

Estado heredado y pasos de r3 (los ejecuta el arquitecto; no se escribe código):
- 0 se reemplaza por: HEAD = 1d94bd8 y `git status --short` muestra solo los 3 archivos modificados y
  `tests/Unit/LimpiezaGhcrDuenoTest.php` sin seguimiento.
- 0a ya está hecho (tests escritos por Codex en r2).
- 0b/0c: con los workflows de vuelta en la base (`git stash push -- .github/workflows`), se corren 0b y 0c tal cual;
  luego `git stash pop` y `git diff --stat` debe volver a mostrar los dos workflows.
- 1 y 2 ya están hechos; se sigue con 3 (pint, sin cambios esperados), 4 (verificación de la tarea 1), 5 (commit) y
  6 (verificación final).

## Diagnóstico

- `.github/workflows/desplegar.yml:350-380`: función `volver_atras`. En `:369` está
  `$COMPOSE up -d --wait --wait-timeout 240` con `APP_IMAGE="${IMAGEN}:${SHA_ANTERIOR}"` exportada en `:368`.
- `.github/workflows/limpieza-ghcr.yml:64-68`: `set -euo pipefail`, `OWNER="${GITHUB_REPOSITORY_OWNER,,}"`,
  `REPO=…`, `PAQUETES="${PAQUETES_GHCR:-${REPO,,}}"`; `:69` la línea `ACCEPT=…`; `:73` el listado
  `gh api --paginate "/users/$OWNER/packages/container/$PKG/versions?per_page=100"`; `:124` el borrado
  `gh api -X DELETE "/users/$OWNER/packages/container/$PKG/versions/$ID" --silent`.
- `tests/Feature/DespliegueVuelveAtrasTest.php`: ejecuta el guion real del paso «Desplegar y verificar» con `docker`,
  `git`, `curl` y `sleep` falsos (función `desplegarConComandosFalsos`, `:50-135`). Corre en local (vendor del checkout
  principal copiado; 22 casos verdes sobre la base). El caso `vuelve a la versión anterior…` (`:138-161`, aserción en `:147`) exige
  que después del `git reset --hard <viejo>` aparezca `up -d --wait`: por eso `--pull missing` va DESPUÉS de
  `--wait --wait-timeout 240`, no entre `-d` y `--wait`.
- Medido por el arquitecto sobre la base 1d94bd8:
  - `./vendor/bin/pest tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/HigieneDeWorkflowsTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Unit/ImagenEnMinusculasTest.php --fail-on-skipped` → 37 passed, salida 0.
  - `"$HOME/.local/bin/actionlint" -ignore "label \"despliegue\" is unknown" -ignore SC2016 .github/workflows/desplegar.yml .github/workflows/limpieza-ghcr.yml` → salida 0. Los dos `-ignore` tapan hallazgos previos de la base: la etiqueta del runner propio (`desplegar.yml:209`) y un SC2016 informativo en el guion del preflight (comillas simples a propósito).
  - `./vendor/bin/pint --test tests/Feature/DespliegueVuelveAtrasTest.php` → salida 0.
  - `./vendor/bin/pest tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/DespliegueEsperaAlCiTest.php` (sin `--fail-on-skipped`: 1 omitido en local) → 20 passed, 1 skipped, salida 0. Cubren la línea del despliegue normal.
  - `red-team-fuzzer .` → 0 y `universal-pattern-detector --with-semgrep .` → 0 («sin hallazgos»).
  - `tests/Feature/HigieneDeDespliegueTest.php` tiene 2 casos rojos en la base (contraseña de plantilla): ajeno a esta tarea, no se toca ni entra en los comandos.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No: son dos cambios de pocas líneas en guiones bash de workflows, copiados de un patrón ya en producción (atencionvecino). Lo de abajo describe la forma, no introduce abstracciones.

- **Strategy** (mínimo): el prefijo de la API (`orgs`/`users`) se elige una vez según el tipo del dueño y el resto
  del guion lo usa sin ramas. No se introduce nada más.
- **Test double (Fake)**: `gh`, `curl`, `docker`, `git` falsos en el PATH que anotan cada llamada en una bitácora;
  se prueba el bash real extraído del YAML, no una copia.
- Sin abstracciones nuevas: se copian líneas ya probadas en producción en atencionvecino.

## Tarea 1: `--pull missing` en la vuelta atrás y prefijo por tipo de dueño en la limpieza

Archivos que se tocan (solo estos):
- `.github/workflows/desplegar.yml`
- `.github/workflows/limpieza-ghcr.yml`
- `tests/Feature/DespliegueVuelveAtrasTest.php`
- `tests/Unit/LimpiezaGhcrDuenoTest.php` (nuevo)

### Pasos, en este orden

0. Punto de partida: `git rev-parse HEAD` debe ser `1d94bd810fee9363e4b533cfbb2ad3a383f5b38c` y
   `git diff --quiet 1d94bd810fee9363e4b533cfbb2ad3a383f5b38c -- .github tests` debe salir 0. Si no, ver «Reintentos».
0a. Escribir SOLO los tests (abajo, «Tests de aceptación»). No tocar los workflows todavía.
0b. Rojo, una vez:
    `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ferias-rollback-limpieza-r3 1 --rojo './vendor/bin/pest tests/Unit/LimpiezaGhcrDuenoTest.php tests/Feature/DespliegueVuelveAtrasTest.php --log-junit .superpowers/minimax/ferias-rollback-limpieza-r3/rojo.xml'`
0c. Que el rojo sea el previsto (el script lo escribió el arquitecto; no se edita):
    `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ferias-rollback-limpieza-r3 1 'python3 .superpowers/minimax/ferias-rollback-limpieza-r3/rojo-esperado.py .superpowers/minimax/ferias-rollback-limpieza-r3/rojo.xml'`
    Debe salir 0: fallan exactamente los 4 casos de limpieza que dependen de `/orgs` o de la consulta del tipo, el
    caso del `schedule` y el caso nuevo de la vuelta atrás; pasa el caso de dueño usuario. Si sale 1, se corrigen los TESTS (no el script)
    y se repiten 0b y 0c.
1. Cambio en `desplegar.yml` (A): en `volver_atras`, reemplazar la línea
   `              $COMPOSE up -d --wait --wait-timeout 240`
   por (misma sangría, comentario incluido):
   ```bash
              # La imagen anterior puede seguir EN DISCO aunque su etiqueta ya
              # no exista en el registro (la limpieza de GHCR borra versiones
              # viejas). Heredar el pull_policy: always del compose haría fallar
              # la vuelta atrás justo cuando más hace falta. Con «pull missing»
              # se usa la imagen local si está y solo se baja si falta.
              $COMPOSE up -d --wait --wait-timeout 240 --pull missing
   ```
   Ninguna otra línea de `desplegar.yml` cambia: el despliegue normal sigue con `$COMPOSE pull` y su `up` sin `--pull`.
2. Cambio en `limpieza-ghcr.yml` (B):
   - Después de la línea `ACCEPT=…` (`:69`) y antes del `for PKG in $PAQUETES; do`, una línea en blanco y este bloque
     (sangría de 10 espacios como el resto del `run`):
     ```bash
          # El dueño puede ser una organización (Graneros-Municipalidad) o una
          # cuenta de usuario, y la API de paquetes usa un prefijo distinto para
          # cada caso: con el equivocado el listado da 404, el paquete se omite
          # y la limpieza no borra NADA, en silencio. Por eso el tipo se consulta
          # antes y, si no se puede, se falla en vez de adivinar.
          if ! TIPO="$(gh api "users/$OWNER" --jq .type 2>err.txt)"; then
              echo "::error::No se pudo consultar el tipo de $OWNER ($(head -c 200 err.txt)): la API de paquetes necesita /orgs o /users. No se borró nada."
              exit 1
          fi
          case "$TIPO" in
              Organization) PREFIJO='orgs' ;;
              User) PREFIJO='users' ;;
              *)
                  echo "::error::Tipo de dueño inesperado para $OWNER: ${TIPO}. No se borró nada."
                  exit 1
                  ;;
          esac
     ```
   - `:73`: `"/users/$OWNER/packages/container/$PKG/versions?per_page=100"` → `"/$PREFIJO/$OWNER/packages/container/$PKG/versions?per_page=100"`.
   - `:124`: `"/users/$OWNER/packages/container/$PKG/versions/$ID"` → `"/$PREFIJO/$OWNER/packages/container/$PKG/versions/$ID"`.
   - `PAQUETES="${PAQUETES_GHCR:-${REPO,,}}"` y el `env:` `PAQUETES_GHCR: ${{ vars.PAQUETES_GHCR }}` quedan intactos.
   - Después del cambio, `grep -c '/users/' .github/workflows/limpieza-ghcr.yml` debe dar 0.
   - (C) En el bloque `on:` (`:22-30`), borrar las líneas `  schedule:` y `    - cron: '17 5 * * 0'`; `workflow_dispatch`
     y sus `inputs` quedan intactos. En el comentario de cabecera, reemplazar la frase «Una vez por semana se
     conservan las últimas versiones etiquetadas y se borra el resto.» (`:4-5`) por «Solo se ejecuta a mano
     (workflow_dispatch, que por defecto simula): el borrado programado no está autorizado. Al ejecutarla se
     conservan las últimas versiones etiquetadas y se borra el resto.», ajustando el corte de líneas a 100 columnas.
     El comentario `# En la ejecución programada no hay input: ahí se borra de verdad.` del paso pasa a
     `# Fuera de workflow_dispatch no hay input: SIMULAR queda en false.` La expresión de `SIMULAR` no cambia.
3. `./vendor/bin/pint tests/Unit/LimpiezaGhcrDuenoTest.php tests/Feature/DespliegueVuelveAtrasTest.php` (solo esos dos).
4. Verificación de la tarea 1 (abajo), tal cual, hasta que salga 0.
5. Commit:
   `git -c core.fsmonitor=false add -- tests/Unit/LimpiezaGhcrDuenoTest.php` y luego
   `git -c core.fsmonitor=false commit --only -m "fix(ci): vuelta atrás con imagen local y limpieza de GHCR por tipo de dueño" -m "<porqué en español, 2-4 líneas>" -- .github/workflows/desplegar.yml .github/workflows/limpieza-ghcr.yml tests/Feature/DespliegueVuelveAtrasTest.php tests/Unit/LimpiezaGhcrDuenoTest.php`.
   Sin `Co-Authored-By` ni ninguna mención a IA en el mensaje.
6. Verificación `final` (abajo).

### Tests de aceptación

#### `tests/Feature/DespliegueVuelveAtrasTest.php` (se extiende)

- `desplegarConComandosFalsos` recibe un parámetro nuevo al final, `bool $imagenAnteriorSoloLocal = false`.
- En su docblock, inmediatamente antes de la línea `@return` (`:48`), agregar
  `@param  bool  $imagenAnteriorSoloLocal  si el registro ya no tiene la etiqueta anterior (solo existe en el disco del servidor)`.
- El heredoc PHP NO interpola constantes. Código exacto: antes del heredoc del `docker` falso,
  `$viejo = DESPLIEGUE_SHA_VIEJO;` y `$soloLocal = $imagenAnteriorSoloLocal ? 'true' : 'false';`. Dentro del heredoc,
  justo antes de la línea `if echo "\$linea" | grep -qE '$fallaSi'; then exit 1; fi`, esta línea:
  `if [ "$soloLocal" = true ] && [ "\${APP_IMAGE:-}" = "ghcr.io/ejemplo/sistema:$viejo" ] && [[ "\$*" == *" up -d"* ]] && [[ "\$*" != *"--pull missing"* ]] && [[ "\$*" != *"--pull never"* ]]; then touch '$dir/reversion-fallida'; echo 'imagen anterior no encontrada en el registro' >&2; exit 1; fi`
  (Con el flag en falso el doble se comporta igual que hoy: los 22 casos existentes no cambian.)
- El `curl` falso: su contenido pasa a ser
  `"#!/bin/bash\necho \"curl\" >> '$bitacora'\n[ -f '$dir/reversion-fallida' ] && exit 7\n".($saludResponde ? 'exit 0' : 'exit 7')."\n"`,
  así una vuelta atrás que no levantó nada se ve como «TAMPOCO responde».
- Caso nuevo, con el mismo `->skip(fn (): bool => despliegueSinBash(), 'sin bash en este entorno')` que los demás:
  ```php
  it('vuelve a la imagen anterior aunque su etiqueta ya no esté en el registro, usando la local', function () {
      $r = desplegarConComandosFalsos(
          'APP_IMAGE=\S+:'.DESPLIEGUE_SHA_NUEVO.' .* up -d --wait --wait-timeout',
          imagenAnteriorSoloLocal: true,
      );

      $despuesDeVolver = substr($r['bitacora'], (int) strpos($r['bitacora'], 'git reset --hard '.DESPLIEGUE_SHA_VIEJO));

      // Primera aserción: sobre la base el rojo lo da el doble (vuelta atrás sin imagen), no el regex.
      expect($r['salida'])->not->toContain('TAMPOCO responde')
          ->and($r['codigo'])->not->toBe(0)
          ->and($r['bitacora'])->toContain('git reset --hard '.DESPLIEGUE_SHA_VIEJO)
          // Al volver no heredó el pull_policy: always del compose.
          ->and($despuesDeVolver)->toMatch('/docker APP_IMAGE=ghcr\.io\/ejemplo\/sistema:'.DESPLIEGUE_SHA_VIEJO.' compose .* up -d .*--pull missing/')
          ->and($r['salida'])->toContain('El sitio volvió a '.DESPLIEGUE_SHA_VIEJO.' y responde.')
          ->and($r['marca'])->toBe(DESPLIEGUE_SHA_VIEJO);
  })->skip(fn (): bool => despliegueSinBash(), 'sin bash en este entorno');
  ```
  El nombre del caso debe contener literalmente `etiqueta ya no esté en el registro` (lo busca `rojo-esperado.py`).

#### `tests/Unit/LimpiezaGhcrDuenoTest.php` (nuevo)

Pest, `declare(strict_types=1);`. En `tests/Unit` no hay TestCase de Laravel: rutas con
`dirname(__DIR__, 2)`, sin `base_path()`. Todas las funciones globales del archivo llevan el prefijo
`limpiezaGhcrDueno` (p. ej. `limpiezaGhcrDuenoGuion()`, `limpiezaGhcrDuenoEjecutar()`) y las constantes, si las hay,
`LIMPIEZA_GHCR_DUENO_`.

- `limpiezaGhcrDuenoGuion(): string`: `Symfony\Component\Yaml\Yaml::parseFile` de
  `.github/workflows/limpieza-ghcr.yml`, devuelve el `run` del paso con `name` `Borrar versiones sobrantes` del job
  `limpiar`; si no está, `RuntimeException`.
- `limpiezaGhcrDuenoEjecutar(string $duenio, string $tipo, string $paquetes = '', string $simular = 'false'): array{codigo:int, bitacora:string, salida:string}`:
  directorio temporal propio (`sys_get_temp_dir()` + `random_bytes`), con `bin/` y una bitácora. Ejecuta
  `['bash', '-c', limpiezaGhcrDuenoGuion()]` con `Symfony\Component\Process\Process`, cwd = el directorio temporal,
  timeout 60 y entorno: `PATH` = `bin/` + PATH real, `GITHUB_REPOSITORY_OWNER` = `$duenio`,
  `GITHUB_REPOSITORY` = `$duenio.'/ferias-api-graneros'`, `PAQUETES_GHCR` = `$paquetes`, `KEEP` = `'10'`,
  `SIMULAR` = `$simular`, `GH_TOKEN` = `'token-falso'`, `GITHUB_ACTOR` = `'actor-falso'`, `TIPO_DUENO` = `$tipo`,
  `BITACORA` = ruta de la bitácora. Devuelve `salida` = `$proceso->getOutput().$proceso->getErrorOutput()`,
  `codigo` = `(int) $proceso->getExitCode()` y `bitacora` = `(string) @file_get_contents(<bitácora>)`, leída antes de
  borrar el directorio. `jq` es el real: antes de ejecutar, la función hace
  `expect((new Process(['sh', '-c', 'command -v jq']))->run())->toBe(0, 'el guion de limpieza necesita jq en el PATH');`
  para fallar con un mensaje claro si falta (sin `->skip`). Borra el directorio al terminar.
  - `gh` falso (bash): anota `gh $*` en la bitácora y luego, en este orden exacto,
    `case "$*" in "api users/"*) … ;; *"/packages/container/"*"/versions?per_page=100"*) … ;; *) exit 0 ;; esac`
    (el primer patrón empieza con `api users/` sin barra inicial: no captura el listado `--paginate /users/...`):
    - `api users/*` (la consulta del tipo): si `TIPO_DUENO` es `__falla__`, sale 1; si no, imprime `$TIPO_DUENO` y sale 0.
    - contiene `/packages/container/` y `/versions?per_page=100`: imprime dos líneas (lo que daría `--jq`):
      `{"id":101,"digest":"sha256:aaa","created":"2026-01-02T00:00:00Z","tags":["v1.0.0"]}` y
      `{"id":202,"digest":"sha256:bbb","created":"2026-01-01T00:00:00Z","tags":[]}`; sale 0.
    - cualquier otra (incluido `-X DELETE`): sale 0.
  - `curl` falso: anota `curl $*`; si algún argumento contiene `/token?`, imprime `{"token":"t"}`; si no, imprime
    `{"schemaVersion":2}`; sale 0.
  Con esos datos la versión 101 se conserva y la 202 (sin etiqueta, vieja, no es hija) se borra si `SIMULAR=false`.
- Casos (nombres literales; `rojo-esperado.py` los busca por estas frases y exige el motivo del rojo en el mensaje
  de fallo: por eso la PRIMERA aserción de cada caso es la que se indica primero abajo, en ese orden):
  1. `it('con dueño organización lista y borra por /orgs')`: `('Graneros-Municipalidad', 'Organization')` → primero, la bitácora
     contiene `gh api --paginate /orgs/graneros-municipalidad/packages/container/ferias-api-graneros/versions?per_page=100`;
     después: código 0; contiene `gh api -X DELETE /orgs/graneros-municipalidad/packages/container/ferias-api-graneros/versions/202`;
     no contiene `/users/`; contiene `gh api users/graneros-municipalidad --jq .type`; y el orden, sin que un `false` de `strpos` lo
     deje pasar: `$consulta = strpos($r['bitacora'], 'gh api users/'); $listado = strpos($r['bitacora'], 'packages/container');`
     `expect($consulta)->toBeInt()->and($listado)->toBeInt()->and($consulta)->toBeLessThan($listado);`
  2. `it('con dueño usuario lista y borra por /users')`: `('muni-graneros', 'User')` → código 0; la bitácora contiene
     `gh api --paginate /users/muni-graneros/packages/container/ferias-api-graneros/versions?per_page=100` y
     `gh api -X DELETE /users/muni-graneros/packages/container/ferias-api-graneros/versions/202`; no contiene `/orgs/`.
     (Pasa también sobre la base: es el caso que no debe romperse.)
  3. `it('si no se puede consultar el tipo del dueño falla sin listar ni borrar')`:
     `('Graneros-Municipalidad', '__falla__')` → primero, la salida contiene `No se borró nada`; después, código distinto de 0;
     la bitácora no contiene `packages/container`.
  4. `it('con un tipo de dueño inesperado falla sin listar ni borrar')`: `('Graneros-Municipalidad', 'Bot')` →
     primero, la salida contiene `Tipo de dueño inesperado`; después, código distinto de 0; la bitácora no contiene `packages/container`.
  5. `it('respeta PAQUETES_GHCR con dueño organización')`:
     `('Graneros-Municipalidad', 'Organization', 'api-ferias imagen-extra', 'true')` → primero, la bitácora contiene
     `/orgs/graneros-municipalidad/packages/container/api-ferias/versions?per_page=100` y
     `/orgs/graneros-municipalidad/packages/container/imagen-extra/versions?per_page=100`; no contiene
     `ferias-api-graneros/versions`; no contiene `-X DELETE` (simulación); código 0.
  6. `it('la limpieza solo se ejecuta a mano, sin schedule')`: con `Yaml::parseFile` del workflow (la clave del
     disparador es `on`), `expect(implode(',', array_keys($flujo['on'])))->toBe('workflow_dispatch');` como primera
     aserción; después, `expect((string) file_get_contents(<workflow>))->not->toContain('cron:');`.
  Ningún caso usa `->skip`. `jq` está en local (`/usr/bin/jq`) y en `ubuntu-latest`; si un runner propio no lo
  trae, la comprobación de arriba lo dice.

### Verificación de la tarea 1

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ferias-rollback-limpieza-r3 1 'set -e; ./vendor/bin/pest tests/Unit/LimpiezaGhcrDuenoTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/HigieneDeWorkflowsTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Unit/ImagenEnMinusculasTest.php --fail-on-skipped; php -l tests/Unit/LimpiezaGhcrDuenoTest.php; php -l tests/Feature/DespliegueVuelveAtrasTest.php; ./vendor/bin/pint --test tests/Unit/LimpiezaGhcrDuenoTest.php tests/Feature/DespliegueVuelveAtrasTest.php; "$HOME/.local/bin/actionlint" -ignore "label \"despliegue\" is unknown" -ignore SC2016 .github/workflows/desplegar.yml .github/workflows/limpieza-ghcr.yml; test "$(grep -c "/users/" .github/workflows/limpieza-ghcr.yml)" = 0; test "$(grep -c -- "--pull missing" .github/workflows/desplegar.yml)" = 1; test "$(grep -c -- "--wait-timeout 240 --pull missing" .github/workflows/desplegar.yml)" = 1; ./vendor/bin/pest tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/DespliegueEsperaAlCiTest.php'
```

### Verificación final

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ferias-rollback-limpieza-r3 final 'set -e; ./vendor/bin/pest tests/Unit/LimpiezaGhcrDuenoTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/HigieneDeWorkflowsTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Unit/ImagenEnMinusculasTest.php --fail-on-skipped; "$HOME/.local/bin/actionlint" -ignore "label \"despliegue\" is unknown" -ignore SC2016 .github/workflows/desplegar.yml .github/workflows/limpieza-ghcr.yml; ./vendor/bin/pest tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/DespliegueEsperaAlCiTest.php; test -z "$(git status --porcelain -- .github tests)"; test "$(git diff --name-only 1d94bd810fee9363e4b533cfbb2ad3a383f5b38c..HEAD | sort | tr "\n" " ")" = ".github/workflows/desplegar.yml .github/workflows/limpieza-ghcr.yml tests/Feature/DespliegueVuelveAtrasTest.php tests/Unit/LimpiezaGhcrDuenoTest.php "'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ferias-rollback-limpieza-r3 final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ferias-rollback-limpieza-r3 final 'universal-pattern-detector --with-semgrep .'
```

En los escáneres, salida 1 = hallazgo alto. Si el hallazgo está en uno de los cuatro archivos de esta tarea, se
corrige; si está en otro archivo, no se toca: se escribe `bloqueo.md` con el hallazgo y se detiene. Nunca se
reformula un comando de verificación.

### Reintentos

Los pasos 0 y 0a se ejecutan una vez; 0b y 0c se repiten hasta que 0c salga 0, corrigiendo solo los tests.
Si hay un bloque `--rojo` de 0b pero ningún verde de 0c, y los workflows no difieren de 1d94bd8 ni hay commits
posteriores: se saltan 0 y 0a, se corrigen los tests y se repiten 0b y 0c. Es un reintento solo si `verificacion.txt` ya tiene un bloque
`--rojo` de la tarea 1 con el comando de 0b Y un bloque verde (exit=0) con el comando de 0c: entonces no se repiten
0 a 0c, se corrige lo que observó la revisión y se sigue desde el paso 3 (pint), con commit nuevo (no `--amend`).
Si esos bloques no existen pero los workflows ya difieren de 1d94bd8 o hay commits después de 1d94bd8, se escribe
`bloqueo.md` y se detiene, sin revertir nada por cuenta propia.

## Restricciones

- Sin Docker real: el `docker` de los tests es falso. Este plan no tiene `## Docker permitido`.
- No tocar `.githooks`, `composer.json`, `composer.lock`, `vendor/`, `.env*`, ni la skill/arnés de revisión.
- `verificacion.txt` es de solo anexar. Prohibido subir `CARGA_MAX_TRABAJOS` o `CARGA_MAX_HOLGADO`.
- No editar `rojo-esperado.py` ni este plan.
- Sin push, sin PR: el arquitecto publica.

## Fuera de alcance

- `HigieneDeDespliegueTest` (2 rojos previos en la base) y `WorkflowDeDespliegueTest` (1 omitido en local).
- El despliegue normal (`$COMPOSE pull` y su `up`), el preflight y cualquier otro workflow (`ci.yml`, `secretos.yml`).
- Otros repos (atencionvecino ya tiene ambos patrones; paginaweb, rrhh y plataforma van en otros carriles).
- Release a `main` y despliegue. Volver a habilitar el workflow en GitHub (lo decide César).
- Vuelta atrás a un SHA desplegado antes del cambio de organización: la imagen local se llama
  `ghcr.io/muni-graneros/…` y para Docker es otra referencia; `--pull missing` no la encuentra. Requiere volver a
  etiquetarla (`docker tag`) a mano o un cambio aparte. Hoy el último despliegue (32ffc344) ya está en el nombre
  nuevo, así que la próxima vuelta atrás sí queda cubierta.
- Permiso de borrado con dueño organización: el `DELETE /orgs/...` con `GITHUB_TOKEN` exige que el repo tenga rol
  Admin sobre el paquete («Manage Actions access»); con un rol menor da 403 y el guion lo deja en `::warning::`.
  Tras el merge, el arquitecto revisa la primera corrida real y, si aparece `No se pudo borrar la versión`, se define
  `GHCR_LIMPIEZA_TOKEN` o se da el rol. No lo prueba este plan.
- La vuelta atrás manual por `workflow_dispatch` a un SHA que la limpieza ya borró del registro sigue fallando en
  `$COMPOSE pull` (`desplegar.yml:401`); queda para otro carril.
- Instalar `jq` en el job de Pest de `ci.yml` si un runner propio no lo trae (el CI corre hoy en GitHub).

## Sellado sin nueva crítica

Sellado con `ARQ_CRITICA_PLAN=0` tras 4 rondas de crítica de Opus (todas las objeciones corregidas en el plan,
incluidas las de la ronda 4: reintentos de 0b/0c, tests de despliegue adicionales medidos en la base, definición de
`salida` y error de la consulta del tipo con `err.txt`). Regla vigente: crítica en bucle tras 4 rondas → se sella con
el porqué escrito.

## Datos de cliente: no

Solo workflows y tests con datos ficticios; ningún dato personal ni de producción.

PLAN_LISTO
