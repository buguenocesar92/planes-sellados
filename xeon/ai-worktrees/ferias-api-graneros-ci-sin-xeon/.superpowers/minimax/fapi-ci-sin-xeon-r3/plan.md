## Diagnóstico

Medido hoy (2026-12-10). El estado vigente es el de la sección «Estado al re-sellar», más abajo.

1. **Lo que quedó de r2.** `.superpowers/minimax/fapi-ci-sin-xeon-r2/revision-1.md` pidió CAMBIOS por una sola objeción: «Falta la verificación inicial `--rojo` ejecutada antes de modificar». r3 rehízo la evidencia desde cero. El rojo real de la Tarea 1 está en `verificacion.txt:1-3` (exit 3, `SIN_ENVIRONMENT`).
2. **La rama estaba 16 commits detrás de develop.** El arquitecto la integró en `dacc30b` (merge limpio de `323bcfc` sobre `41f8bdc`). Después integró `origin/develop` `48c1059` (#148) en `610c2ae`, que solo cambia `composer.lock`.
3. **Xeon en develop.** `origin/develop` sigue con `vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]'` en `ci.yml:37-42,46,178,283,366,397`, `desplegar.yml:46-52,65`, `limpieza-ghcr.yml:52` y `secretos.yml:34`. Esta rama lo arregla en `41f8bdc`; falta publicarlo (PR #146).
4. **El environment `produccion` en el job que instala.** De la rama `bugfix/ghcr-organizacion`, las minúsculas de la imagen y `$PREFIJO` ya están en develop. Lo que faltaba es la Tarea 1 de este plan. El job `desplegar` (`.github/workflows/desplegar.yml`, con `runs-on: [self-hosted, despliegue]`) ahora declara `environment: produccion` en `desplegar.yml:204-205` (commit `f832cf0`). La revisión 2 confirma que eso está bien.
5. **El environment existe.** Tiene política de ramas `develop` y `main`, sin `required_reviewers`. Sus variables y secretos propios están vacíos (`[]`, solo nombres), así que no sombrea `RUTA_DESPLIEGUE`, `RUTA_SECRETOS`, `URL_SALUD` ni `APLICAR_MIGRACIONES`.
6. **Tests existentes que parsean `desplegar.yml`.** Son `DespliegueEsperaAlCiTest`, `WorkflowDeDespliegueTest`, `HigieneDeWorkflowsTest`, `ImagenEnMinusculasTest`, `DespliegueVuelveAtrasTest`, `HigieneDeDespliegueTest`, `ComposerEnElBuildTest`, `TokenDeComposerSinDiscoTest`, `VueltaAtrasPullMissingTest` y `WorkflowRunRamaRealTest`. Ninguno compara las claves del job completo, y el CI sobre `610c2ae` salió 5/5 en verde (`verificacion.txt:52-59`).
7. **[REPETIDO] La evidencia del CI con el comando sellado sigue en rojo.** Es la causa de esta ronda.
   - `verificacion.txt:60-61`: `bash .superpowers/minimax/fapi-ci-sin-xeon-r3/evidencia-ci.sh` sale `exit=1` sin mensaje.
   - Causa medida. `evidencia-ci.sh:13` solo quita el byte ESC real (`s/\x1b\[[0-9;]*m//g`). El log de Actions trae además los colores como texto literal `^[[…m`. Por eso la línea `PASS  Tests\Unit\DespliegueExigeEnvironment…` no calza con el `awk` de `:14`, el bloque `B` queda vacío y `test … -eq 3` de `:15` falla sin imprimir nada.
   - La prueba de la causa: `evidencia-ci-ansi-literal.sh` es idéntico salvo por el segundo `sed` (`:14`, `-e 's/\^\[\[[0-9;]*m//g'`) y salió `OK: corrida 48638307188 sobre 610c2ae…` (`verificacion.txt:62-64`).
   - La compuerta empareja por **texto literal del comando**. El verde de otro script abre otro par y deja en rojo el del plan.
   - Además, `evidencia-ci-ansi-literal.sh:3` se atribuye falsamente al arquitecto (revisión 2, punto 2).
   - Solución: corregir el **contenido** de `evidencia-ci.sh` (misma ruta, así que el mismo texto de comando), borrar la copia y volver a correr el comando literal.
   - `.superpowers/` está en `.gitignore:60`, así que nada de esto genera commits.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No.** Se corrige un `sed` en un script de evidencia y se borra una copia. No hay modelo de dominio y un patrón solo sumaría indirección.

## Reglas para el constructor

- `export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todo comando se corre desde la raíz del worktree `/home/cesar/ai-worktrees/ferias-api-graneros-ci-sin-xeon`. Usa rutas absolutas o `git -C …`, porque un hook bloquea `cd`.
- TDD: en cada tarea, PRIMERO el rojo con `bash $S/verificar.sh fapi-ci-sin-xeon-r3 <N> --rojo '<comando>'`, luego el cambio y luego el verde con `bash $S/verificar.sh fapi-ci-sin-xeon-r3 <N> '<comando>'`. El rojo de cada tarea se corre UNA sola vez: si ya existe en `verificacion.txt`, es un reintento y no se repite.
- **La Tarea 1 está CERRADA** (commit `f832cf0`, evidencia en `verificacion.txt:1-14`). No se vuelve a ejecutar ni a commitear. Los pasos 1-4 de la Tarea final también están en verde (`verificacion.txt:15-43`) y no se repiten.
- Prohibido:
  - Docker, `composer install`, `npm`, `carga-segura` anidado, subir `CARGA_MAX*`.
  - push, PR, merge, `git commit`, `git reset`, borrar ramas o worktrees, force-push.
  - editar `verificacion.txt` a mano.
  - tocar cualquier archivo del repo versionado, `.github/copilot-instructions.md`, `.githooks/` o `vendor/`.
  - **crear cualquier otro script de evidencia** o usar un comando de verificación distinto de los literales de este plan.
- Los únicos archivos que esta ronda toca son `.superpowers/minimax/fapi-ci-sin-xeon-r3/evidencia-ci.sh` (se reescribe) y `.superpowers/minimax/fapi-ci-sin-xeon-r3/evidencia-ci-ansi-literal.sh` (se borra). Los dos están ignorados por git: no hay commit en esta ronda.
- Si un comando del plan falla de una forma no prevista aquí: PARAR, escribir `.superpowers/minimax/fapi-ci-sin-xeon-r3/bloqueo.md` con la salida completa y reportar. No relajar aserciones ni inventar alternativas.

## Base de revisión

`base.txt` = `dacc30b`. El diff propio de r3 es `dacc30b..f832cf0`: `.github/workflows/desplegar.yml` (+2 líneas) y `tests/Unit/DespliegueExigeEnvironmentProduccionTest.php`. `f832cf0..610c2ae` es el merge de develop (#148, solo `composer.lock`), ya revisado en su PR. Los escáneres corrieron con `--base 323bcfc` (más amplio) y salieron 0.

## Tarea 1 — el job que instala en el VPS declara `environment: produccion` (CERRADA)

Cerrada en `f832cf0`; no se ejecuta. Se conserva el texto porque la Tarea final paso 1 compara el test byte a byte con este bloque.

**Pasos (históricos)**
0. Precondición: `command -v php && php -v | head -1` y `python3 -c "import yaml"`.
1. Rojo: `bash $S/verificar.sh fapi-ci-sin-xeon-r3 1 --rojo 'python3 -c "import yaml,sys; j=yaml.safe_load(open(\".github/workflows/desplegar.yml\"))[\"jobs\"][\"desplegar\"]; ok=j.get(\"environment\")==\"produccion\"; print(\"CON_ENVIRONMENT\" if ok else \"SIN_ENVIRONMENT\"); sys.exit(0 if ok else 3)"'`. Salida 3 con `SIN_ENVIRONMENT`.
2. Crear `tests/Unit/DespliegueExigeEnvironmentProduccionTest.php` con EXACTAMENTE este contenido:

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/*
 * César aprueba cada instalación en producción: el environment `produccion` del repositorio
 * es donde vive (o vivirá) la regla de aprobación, y GitHub solo aplica las reglas de un
 * environment a los jobs que lo declaran. Todo job que instala en
 * el servidor municipal (runner propio, o que usa RUTA_DESPLIEGUE) debe declararlo. Los jobs de
 * CI, de construcción y de limpieza no lo declaran: no instalan nada y no deben esperar una
 * aprobación.
 */

/** @return array<string, array<string, mixed>> clave «archivo:job» => job */
function jobsDeTodosLosWorkflowsParaEnvironment(): array
{
    $archivos = glob(dirname(__DIR__, 2).'/.github/workflows/*.{yml,yaml}', GLOB_BRACE) ?: [];
    sort($archivos);
    $jobs = [];
    foreach ($archivos as $archivo) {
        $flujo = Yaml::parseFile($archivo);
        foreach ($flujo['jobs'] ?? [] as $nombre => $job) {
            $jobs[basename($archivo).':'.$nombre] = (array) $job;
        }
    }

    return $jobs;
}

function jobInstalaEnElServidor(array $job): bool
{
    // runs-on puede ser texto, lista o mapa {group, labels}: se normaliza a una lista de etiquetas.
    $runsOn = $job['runs-on'] ?? [];
    if (is_string($runsOn)) {
        $runsOn = [$runsOn];
    } elseif (is_array($runsOn) && ! array_is_list($runsOn)) {
        $runsOn = array_merge((array) ($runsOn['labels'] ?? []), isset($runsOn['group']) ? [(string) $runsOn['group']] : []);
    }
    $etiquetas = is_array($runsOn) ? $runsOn : [];
    if (in_array('self-hosted', $etiquetas, true) || in_array('despliegue', $etiquetas, true)) {
        return true;
    }

    return str_contains(json_encode($job, JSON_UNESCAPED_SLASHES) ?: '', 'RUTA_DESPLIEGUE');
}

function nombreDelEnvironment(array $job): ?string
{
    $environment = $job['environment'] ?? null;
    if (is_array($environment)) {
        $environment = $environment['name'] ?? null;
    }

    return is_string($environment) ? $environment : null;
}

it('instalan: solo desplegar', function (): void {
    $instalan = array_keys(array_filter(jobsDeTodosLosWorkflowsParaEnvironment(), 'jobInstalaEnElServidor'));
    sort($instalan);

    expect($instalan)->toBe(['desplegar.yml:desplegar']);
});

it('instalar exige produccion', function (): void {
    $sinEnvironment = [];
    foreach (jobsDeTodosLosWorkflowsParaEnvironment() as $clave => $job) {
        if (jobInstalaEnElServidor($job) && nombreDelEnvironment($job) !== 'produccion') {
            $sinEnvironment[] = $clave;
        }
    }

    expect($sinEnvironment)->toBe([]);
});

it('CI sin environment', function (): void {
    $conEnvironment = [];
    foreach (jobsDeTodosLosWorkflowsParaEnvironment() as $clave => $job) {
        if (! jobInstalaEnElServidor($job) && array_key_exists('environment', $job)) {
            $conEnvironment[] = $clave;
        }
    }

    expect($conEnvironment)->toBe([]);
});
```

3. En `.github/workflows/desplegar.yml`, job `desplegar`, entre `runs-on: [self-hosted, despliegue]` y `timeout-minutes: 15`, con 4 espacios de sangría:
   ```yaml
       # Cada instalación en producción pasa por el environment produccion (ahí se configura la aprobación).
       environment: produccion
   ```

**Tests de aceptación (sin cambios)**
- «instalan: solo desplegar»: `toBe(['desplegar.yml:desplegar'])`.
- «instalar exige produccion»: `toBe([])`. El rojo lo reprodujo el Python del paso 1 y el verde Pest lo da el CI.
- «CI sin environment»: `toBe([])`.
- Regresión: `DespliegueEsperaAlCiTest`, `WorkflowDeDespliegueTest`, `HigieneDeWorkflowsTest`, `ImagenEnMinusculasTest` y `CiSinXeonTest` en verde en el CI. Lo comprueba `evidencia-ci.sh` (Tarea 2).

**Verificación (histórica, ya en verde en `verificacion.txt:4-14`):** no se repite.

## Tarea 2: `evidencia-ci.sh` quita también los colores ANSI literales `^[[…m` y el comando sellado sale 0

**Archivos**
- Reescribir: `/home/cesar/ai-worktrees/ferias-api-graneros-ci-sin-xeon/.superpowers/minimax/fapi-ci-sin-xeon-r3/evidencia-ci.sh`.
- Borrar: `/home/cesar/ai-worktrees/ferias-api-graneros-ci-sin-xeon/.superpowers/minimax/fapi-ci-sin-xeon-r3/evidencia-ci-ansi-literal.sh`.
- Ningún otro archivo.

**Paso 0 — precondición.** Correrla tal cual, sin `verificar.sh`:

`test "$(git -C /home/cesar/ai-worktrees/ferias-api-graneros-ci-sin-xeon rev-parse HEAD)" = 610c2ae0719490bfdf2b1c1d67f63fc901114c44 && test -z "$(git -C /home/cesar/ai-worktrees/ferias-api-graneros-ci-sin-xeon status --porcelain)" && gh auth token --user muni-graneros >/dev/null && echo PRE_OK`

Salida esperada: `PRE_OK`. Si no sale `PRE_OK` (HEAD movido, árbol sucio o sin token de `muni-graneros`), escribir `bloqueo.md` con la salida y PARAR. No hacer `gh auth switch`.

**Paso 1 — rojo (una sola vez, ANTES de tocar los archivos).** Copiar este comando literal:

`bash $S/verificar.sh fapi-ci-sin-xeon-r3 2 --rojo 'set -e; diff <(awk '"'"'/^```bash$/{f=1;next} f&&/^```$/{exit} f'"'"' .superpowers/minimax/fapi-ci-sin-xeon-r3/plan.md) .superpowers/minimax/fapi-ci-sin-xeon-r3/evidencia-ci.sh; test ! -e .superpowers/minimax/fapi-ci-sin-xeon-r3/evidencia-ci-ansi-literal.sh; bash -n .superpowers/minimax/fapi-ci-sin-xeon-r3/evidencia-ci.sh'`

Rojo válido: `exit=1` y un `diff` que muestra, entre otras, la línea `L="$(gh run view …` con un solo `sed` frente a la del plan con dos `-e`. Si sale 0, el script ya estaba corregido: `bloqueo.md` y PARAR.

**Paso 2 — reescribir `evidencia-ci.sh`.** Usar la herramienta **Write** (no `echo`, `cat <<EOF` ni `sed -i`) sobre la ruta absoluta de arriba. El contenido es EXACTAMENTE el bloque siguiente, carácter por carácter (incluidos `✓`, `⨯` y las comillas), y termina en UN salto de línea tras la última línea. Es el único bloque `bash` de este plan: el comando de verificación lo extrae y lo compara byte a byte.

```bash
#!/usr/bin/env bash
# Evidencia del CI de fapi-ci-sin-xeon-r3. Contenido fijado por el arquitecto en plan.md (Tarea 2); no se edita fuera del plan.
# Sale 0 solo si la corrida «CI» exitosa del HEAD publicado trae los tres casos del test nuevo en verde
# y ningún FAIL en las suites de regresión de los workflows.
# El log de Actions trae los colores ANSI de dos formas: el byte ESC real y el texto literal «^[[…m»; se quitan las dos.
set -euo pipefail
R=Graneros-Municipalidad/ferias-api-graneros
GH_TOKEN="$(gh auth token --user muni-graneros)"
export GH_TOKEN
SHA="$(git rev-parse HEAD)"
RID="$(gh run list -R "$R" -w CI -c "$SHA" -L 5 --json databaseId,conclusion \
  -q '[.[] | select(.conclusion=="success")][0].databaseId')"
{ [ -n "$RID" ] && [ "$RID" != null ]; } || { echo "sin corrida CI exitosa para $SHA"; exit 1; }
L="$(gh run view "$RID" -R "$R" --log | sed -e 's/\x1b\[[0-9;]*m//g' -e 's/\^\[\[[0-9;]*m//g')"
B="$(awk '/PASS +Tests.Unit.DespliegueExigeEnvironment/{f=1;next} f&&/(PASS|FAIL|WARN|RISKY|SKIP|TODO) +Tests/{f=0} f' <<<"$L")"
OK_N="$(grep -c '✓' <<<"$B" || true)"
if [ "$OK_N" -ne 3 ]; then echo "casos en verde del test nuevo: $OK_N (se esperaban 3)"; exit 1; fi
if grep -q '⨯' <<<"$B"; then echo "⨯ en el test nuevo"; exit 1; fi
for CASO in 'instalan: solo desplegar' 'instalar exige produccion' 'CI sin environment'; do
  grep -qF "$CASO" <<<"$B" || { echo "falta el caso: $CASO"; exit 1; }
done
if grep -qE 'FAIL +Tests.(Feature|Unit).(DespliegueEsperaAlCi|WorkflowDeDespliegue|HigieneDeWorkflows|ImagenEnMinusculas|CiSinXeon)Test' <<<"$L"; then echo "FAIL de regresión"; exit 1; fi
echo "OK: corrida $RID sobre $SHA"
```

Frente al script anterior cambian solo cuatro cosas:
- la cabecera (líneas 2 y 5);
- el segundo `-e` del `sed`, que es la corrección;
- el conteo de `✓` y el bucle de casos, que ahora imprimen por qué fallan en lugar de salir mudos.

La lógica de aceptación es la misma que dio `OK` en `verificacion.txt:62-64`.

**Paso 3 — borrar la copia.** `rm /home/cesar/ai-worktrees/ferias-api-graneros-ci-sin-xeon/.superpowers/minimax/fapi-ci-sin-xeon-r3/evidencia-ci-ansi-literal.sh`

**Paso 4 — verde de la tarea.** Es el mismo comando del paso 1, sin `--rojo`:

`bash $S/verificar.sh fapi-ci-sin-xeon-r3 2 'set -e; diff <(awk '"'"'/^```bash$/{f=1;next} f&&/^```$/{exit} f'"'"' .superpowers/minimax/fapi-ci-sin-xeon-r3/plan.md) .superpowers/minimax/fapi-ci-sin-xeon-r3/evidencia-ci.sh; test ! -e .superpowers/minimax/fapi-ci-sin-xeon-r3/evidencia-ci-ansi-literal.sh; bash -n .superpowers/minimax/fapi-ci-sin-xeon-r3/evidencia-ci.sh'`

Salida esperada: sin texto y `exit=0`. Si `diff` muestra diferencias, corregir el archivo con Write para que coincida con el bloque y repetir SOLO este paso. No tocar el plan.

**Paso 5 — el comando sellado, literal.** Este es el que cierra el punto [REPETIDO]. El texto entre comillas tiene que ser idéntico, byte a byte, al de `verificacion.txt:60`:

`bash $S/verificar.sh fapi-ci-sin-xeon-r3 final 'bash .superpowers/minimax/fapi-ci-sin-xeon-r3/evidencia-ci.sh'`

Salida esperada: `OK: corrida 48638307188 sobre 610c2ae0719490bfdf2b1c1d67f63fc901114c44` y `exit=0`. El número de corrida puede ser otro si hay una corrida CI exitosa posterior del mismo SHA; el SHA sí tiene que ser ese.

- Si sale 1 con un mensaje (`casos en verde…`, `falta el caso…`, `⨯…`, `FAIL de regresión`, `sin corrida…`): NO editar el script, NO crear otro y NO cambiar el comando. Escribir `bloqueo.md` con el mensaje completo y PARAR.
- Si sale distinto de 0 sin mensaje, o por un error de red o de `gh`: repetir **exactamente el mismo comando** una vez. Si persiste, `bloqueo.md`.

**Test de aceptación.** En esta tarea el test es el propio script: su contrato es «sale 0 solo si los tres casos del test nuevo aparecen con `✓`, ningún `⨯`, y no hay `FAIL` en las cinco suites de regresión». El rojo de la tarea es el paso 1 y el rojo de la evidencia ya existe (`verificacion.txt:60-61`, exit 1). No hay Pest nuevo porque no cambia código del producto.

**Criterios de aceptación verificables**
- `verificacion.txt` tiene un bloque `tarea=2 rojo=1` con `exit=1` y, después, un bloque `tarea=2 rojo=0` con `exit=0`.
- Su último bloque `cmd=bash .superpowers/minimax/fapi-ci-sin-xeon-r3/evidencia-ci.sh` termina en `exit=0` con la línea `OK: corrida … sobre 610c2ae0719490bfdf2b1c1d67f63fc901114c44`.
- `evidencia-ci-ansi-literal.sh` no existe.
- `git -C /home/cesar/ai-worktrees/ferias-api-graneros-ci-sin-xeon status --porcelain` está vacío y `rev-parse HEAD` = `610c2ae…`: no se tocó nada versionado.

**Commit:** ninguno, porque `.superpowers/` está ignorado (`.gitignore:60`).

## Tarea final

Los pasos 1-4 (comprobador sin Xeon, alcance `dacc30b..f832cf0`, `red-team-fuzzer --base 323bcfc .` y `HOME=/home/cesar universal-pattern-detector --with-semgrep --base 323bcfc .`) ya están en verde en `verificacion.txt:15-43` sobre un código que no cambió: no se repiten. `ci-github.sh` ya está en verde sobre `610c2ae` (`verificacion.txt:52-59`). Lo único pendiente es el paso 5 de la Tarea 2. El constructor termina ahí: sin push y sin `revisar` (el arnés revisa al terminar).

## Antes de `revisar` (arquitecto)

1. Ya hecho: rama `bugfix/claude-ci-sin-xeon-20261210` publicada, PR #146 a `develop`.
2. `ci-github.sh` en verde sobre `610c2ae` (hecho).
3. Evidencia `evidencia-ci.sh` en verde con el comando literal: Tarea 2, paso 5.
4. Con `export GH_TOKEN="$(gh auth token --user muni-graneros)"`, leer las `protection_rules` del environment y sus variables y secretos (solo nombres). El reporte dice textualmente que, si no aparece `required_reviewers`, el despliegue sigue sin aprobación.
5. Condición de cierre: los pasos 2 y 3 en verde.
6. Inmediatamente antes del merge, repetir la lectura de variables y secretos del environment (solo nombres). Si aparece `RUTA_DESPLIEGUE`, `RUTA_SECRETOS`, `URL_SALUD` o `APLICAR_MIGRACIONES`, no se mergea. Si `update-branch` mueve la punta, se espera el CI en verde y el arquitecto re-planifica la evidencia sobre el SHA nuevo.

## Cambios al plan

- **Nueva Tarea 2** (reemplaza la instrucción «Antes de `revisar`» paso 3 como trabajo del constructor). La instrucción anterior («correr `evidencia-ci.sh`») falló dos veces porque el script no quitaba el ANSI literal `^[[…m`. Ahora el plan fija el contenido exacto del script, la forma de escribirlo (Write), el borrado de la copia y el comando literal que lo comprueba.
- **Regla relajada solo para esta ronda.** El constructor puede reescribir `evidencia-ci.sh` (antes «no se edita») y borrar `evidencia-ci-ansi-literal.sh`, ambos ignorados por git. Sigue prohibido crear otros scripts de evidencia.
- **Ningún criterio de aceptación cambia.** El paso 5 sigue exigiendo el verde del comando literal `bash .superpowers/minimax/fapi-ci-sin-xeon-r3/evidencia-ci.sh`. El contrato del script (3 `✓`, sin `⨯`, los tres nombres y sin `FAIL` de regresión) es idéntico; solo se agregan mensajes de fallo.

## Estado al re-sellar (vigente)

- Rama `bugfix/claude-ci-sin-xeon-20261210` (PR #146 → `develop`), HEAD `610c2ae` = merge de `origin/develop` `48c1059` (#148) sobre `f832cf0`.
- La Tarea 1 está cerrada en `f832cf0`.
- El rojo de CI sobre `f832cf0` (job `149439926798`) fue solo `composer audit` (14 avisos en guzzle, laravel/framework y carbon), resuelto por #148. El CI sobre `610c2ae` salió 5/5 en verde.
- Las críticas de Opus de las rondas 1-6 quedaron resueltas en el plan sellado anterior; no se reabren.

## Fuera de alcance

- Repetir la Tarea 1 o los pasos 1-4 de la Tarea final; cualquier commit nuevo en el repo.
- Minúsculas de la imagen y limpieza de GHCR por `/$PREFIJO`: ya están en develop.
- Configurar `required_reviewers` en `produccion`: es un ajuste de GitHub que hace César. Sin esa regla no hay compuerta de aprobación, y en repos privados depende del plan de GitHub de la organización.
- `run-name` y deployment sobre `workflow_run.head_sha`: es un riesgo informado y queda para otro plan.
- `concurrency` del despliegue con aprobaciones pendientes: se informa, no se cambia.
- Pint local (no hay `vendor/`): corre en el CI.
- Documentos fuera de `.github/` que citan el Xeon, y el valor de las variables `RUNNER_CI`.
- Push, PR, merge a develop, release a main y despliegue: a cargo del arquitecto.

PLAN_LISTO
