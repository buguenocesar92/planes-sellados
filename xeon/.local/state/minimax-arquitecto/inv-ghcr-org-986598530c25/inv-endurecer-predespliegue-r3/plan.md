# Plan `inv-endurecer-predespliegue-r3`: evidencia de #15 desde cero (decisión de César, 3-dic)

Zona sensible: CI/CD. Rama `bugfix/dev-68-endurecer-predespliegue` desde `b6be831`. El código de la aplicación **no
se toca**. Lo construye sonnet.

## Diagnóstico

- La revisión 6 del r2 dio CAMBIOS por evidencia, no por código. El CI completo está en verde con `headRefOid = HEAD =
  b6be831`.
- La Tarea 7 del plan r2 (`:880-883`) exigía dos cosas que hoy no se pueden cumplir:
  1. **Un filtro que mira los nombres.** El filtro `! grep -E 'skipped|↓|sin bash|sin age'` lee también los nombres de
     los tests. Desde la ronda 6 hay tests llamados «M-4: sin age en el servidor…», así que el filtro sale 1 aunque
     pasen 36 de 36 sin omitidos.
  2. **Un bats que necesita Docker.** `bats tests/scripts/compose-produccion.bats` necesita `docker compose`, y desde el
     2-dic no hay carga Docker en el Xeon. Ningún workflow corre ese bats hoy.
- Decisión de César:
  - el filtro mira solo la línea de resumen de Pest;
  - el bats pasa al CI de GitHub, en un job `ubuntu-latest` con `docker compose`, y su evidencia es `gh pr checks` con
    `headRefOid = HEAD`.

## Datos de cliente: no

Toca un workflow y un test de workflow. No lee ni envía datos de personas: el bats usa valores ficticios
(`compose-produccion.bats:17-31`).

## Hooks omitidos: phpstan del pre-commit

El worktree no tiene Docker y el hook de PHPStan lo exige. Se salta solo ese hook, con `PHPSTAN_HOOK_OMITIR=1`; el resto
corre. Commits con `git -c core.fsmonitor=false commit --only -m '…' -- <rutas>`.

## Patrones de diseño (Refactoring Guru)

No aplica: es un job de CI y su candado.

## Tarea 1: la evidencia de Pest mira solo el resumen

No cambia ningún archivo del repo. El ayudante ya existe fuera del repo:
`/home/cesar/ai-worktrees/.herramientas/pest-sin-omitidos.sh`. Lo escribió el arquitecto. Corre el ayudante de Pest y
aprueba solo si:
- Pest sale con 0;
- la última línea `Tests:` dice `N passed`;
- esa línea no trae `skipped`, `failed`, `incomplete`, `risky` ni `todo`.

Registra, en este orden y desde cero en este slug:

```bash
bash $S/verificar.sh inv-endurecer-predespliegue-r3 1 '~/bin/carga-segura inv-end-r3 -- /home/cesar/ai-worktrees/.herramientas/pest-sin-omitidos.sh /home/cesar/ai-worktrees/.herramientas/inv-endurecer-pest.sh tests/Feature/DespliegueVuelveAtrasTest.php'
bash $S/verificar.sh inv-endurecer-predespliegue-r3 1 '~/bin/carga-segura inv-end-r3 -- /home/cesar/ai-worktrees/.herramientas/pest-sin-omitidos.sh /home/cesar/ai-worktrees/.herramientas/inv-endurecer-pest.sh tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/RespaldoPrevioAlDespliegueTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/HigieneDeWorkflowsTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/DespliegueMaterializaSecretosTest.php tests/Feature/DespliegueEntraAlRegistroTest.php tests/Feature/ReadmeDeDespliegueDeLaIslaTest.php'
```

Salida esperada en los dos: `pest-sin-omitidos: OK (Tests: N passed …)` y `exit=0`.

## Tarea 2: el bats del compose de producción corre en el CI de GitHub

Archivos: `.github/workflows/ci.yml` y `tests/Feature/CiCorreComposeDeProduccionTest.php` (nuevo).

1. **Test primero, en rojo.** `tests/Feature/CiCorreComposeDeProduccionTest.php` parsea `.github/workflows/ci.yml` con
   `Symfony\Component\Yaml\Yaml::parseFile` y exige:
   - existe el job `compose-produccion` con `runs-on === 'ubuntu-latest'`, fijo y sin la expresión de `RUNNER_CI`:
     Docker no corre en el Xeon;
   - `timeout-minutes` es entero y ≤ 15;
   - el primer paso usa `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1`, el mismo pin que `ci.yml:81`;
   - el primer paso (checkout) tiene `with.persist-credentials === false`;
   - hay un paso «Herramientas» cuyas líneas de código, sin comentarios, filtradas con el mismo criterio que
     `lineasDeCodigoShell` (`tests/Feature/WorkflowDeDespliegueTest.php:63-75`), incluyen como líneas completas
     `docker compose version`, `jq --version` y `bats --version`;
   - hay un paso cuyo `run`, recortado con `trim`, es **exactamente** `bats tests/scripts/compose-produccion.bats`, y su
     índice es mayor que el del paso «Herramientas»;
   - el job no tiene la clave `continue-on-error` ni la clave `if`, y ningún paso tiene `continue-on-error`;
   - ni el job ni sus pasos declaran `env` ni hacen referencia a `secrets.` (`json_encode` del job sin `secrets.`);
   - el job no declara `permissions` con escritura; si declara `permissions`, solo `contents: read`.
2. **El cambio.** Agrega a `ci.yml`, después del job `seguridad`:
   ```yaml
     compose-produccion:
       name: Compose de producción (bats)
       # Fijo en GitHub: el bats necesita docker compose y desde el 2-dic no hay
       # carga Docker en el Xeon. Valores ficticios: no toca secretos.
       runs-on: ubuntu-latest
       timeout-minutes: 10
       steps:
         - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7
           with:
             persist-credentials: false
         - name: Herramientas
           run: |
             sudo apt-get update
             sudo apt-get install -y --no-install-recommends bats jq
             docker compose version
             jq --version
             bats --version
         - name: Bats del compose de producción
           run: bats tests/scripts/compose-produccion.bats
   ```
   No toques otros jobs ni el bats.
3. **Verificación local** (sin Docker: solo el candado de Pest y la higiene de workflows):
   ```bash
   bash $S/verificar.sh inv-endurecer-predespliegue-r3 2 --rojo '~/bin/carga-segura inv-end-r3 -- /home/cesar/ai-worktrees/.herramientas/inv-endurecer-pest.sh tests/Feature/CiCorreComposeDeProduccionTest.php'
   bash $S/verificar.sh inv-endurecer-predespliegue-r3 2 '~/bin/carga-segura inv-end-r3 -- /home/cesar/ai-worktrees/.herramientas/pest-sin-omitidos.sh /home/cesar/ai-worktrees/.herramientas/inv-endurecer-pest.sh tests/Feature/CiCorreComposeDeProduccionTest.php tests/Feature/HigieneDeWorkflowsTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Unit/VersionDeFrankenPHPTest.php tests/Unit/WorkflowDeConsolaTest.php tests/Feature/ImagenBaseTest.php tests/Feature/AssetsDeFilamentEnLaImagenTest.php tests/Feature/DespliegueEsperaAlCiTest.php'
   ```
   Los nueve archivos después del primero leen `ci.yml`.
4. `./vendor/bin/pint --dirty --format agent` antes del commit. Commit, solo:
   `PHPSTAN_HOOK_OMITIR=1 git -c core.fsmonitor=false commit --only -m '…' -- .github/workflows/ci.yml tests/Feature/CiCorreComposeDeProduccionTest.php`.

## Verificación final (la corre el arquitecto después del push)

```bash
bash $S/verificar.sh inv-endurecer-predespliegue-r3 final 'GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr checks 15 --watch --fail-fast -R Graneros-Municipalidad/inventario-graneros && test "$(GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr view 15 -R Graneros-Municipalidad/inventario-graneros --json headRefOid --jq .headRefOid)" = "$(git rev-parse HEAD)" && echo "headRefOid=HEAD=$(git rev-parse HEAD)"'
```

y además, como entrada separada del mismo slug:

```bash
bash $S/verificar.sh inv-endurecer-predespliegue-r3 final 'GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr checks 15 -R Graneros-Municipalidad/inventario-graneros --json name,bucket | jq -e '"'"'[.[] | select(.name == "Compose de producción (bats)")] | length == 1 and .[0].bucket == "pass"'"'"''
```

Salida esperada: todos los checks en pass, `headRefOid=HEAD=<sha>`, y el `jq -e` sale con 0: exactamente un check
«Compose de producción (bats)» en `pass`, no `skipping`.

Reglas:
- Sin Docker local, sin push (lo hace el arquitecto), sin `skip` y sin suites completas. `verificacion.txt` es de solo
  anexar.
- Corre los `verificar.sh` **uno por uno, en serie**. Espera a que cada uno termine y no lo cortes aunque
  `carga-segura` tarde: un bloque abierto obliga a otro r. Nunca dos a la vez sobre el mismo slug.
- No toques ningún archivo fuera de los de la Tarea 2.

## Fuera de alcance

- Cualquier cambio de código de la aplicación o de `desplegar.yml`: el r2 ya los dejó en `b6be831`.
- Correr el bats en local.

## Crítica de Codex (3-dic)

Gemini sin cuota (enfriamiento 16:17), crítica de Codex registrada. Codex criticó en solo lectura
(`codex exec -s read-only`). Veredicto literal: `CRITICA: OBJECIONES`, 5 puntos, los 5 incorporados; texto completo en
`critica-codex.md`. Se sella con `ARQ_CRITICA_PLAN=0` por la excepción que CEREBRO reactivó el 3-dic.

PLAN_LISTO
