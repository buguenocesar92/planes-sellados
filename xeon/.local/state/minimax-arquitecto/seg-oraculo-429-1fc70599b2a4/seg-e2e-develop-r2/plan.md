# seg-e2e-develop-r2 — /root/.curlrc reintenta todos los errores, y los jobs livianos pueden ir a GitHub

Worktree `/home/cesar/ai-worktrees/seg-e2e-develop`, base = HEAD actual. Sin push.

## Diagnóstico (dev-45, medido el 1-dic)

El cuelgue no viene de apt. Viene de `install.sh` de setup-php, que baja PHP 8.5 de los releases de GitHub con `sudo curl` sin timeout.
- Como esos curl corren con sudo, solo `/root/.curlrc` los afecta. El `$HOME/.curlrc` del runner no les sirve.
- Faltan reintentos ante 403 y otros errores HTTP transitorios. Si un mirror no responde 200, setup-php prueba otro, así que reintentar no rompe nada.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No, porque son cambios de configuración de CI (una línea de curlrc y una condición de runs-on) sin código que estructurar.

## Tarea 1 — `retry-all-errors` en /root/.curlrc

1. En cada paso «apt y curl robustos (mitigación CI Xeon, 1-dic)» de `.github/workflows/`, agregar la línea `retry-all-errors` al contenido que se escribe en `/root/.curlrc`.
2. Mantener la escritura de `$HOME/.curlrc`: no estorba.
3. Mantener `timeout-minutes: 8` en el paso de setup-php.
4. El test de contrato de workflows de la r1 exige ahora `retry-all-errors` en el contenido escrito a `/root/.curlrc`.

**Rojo primero:** registrar el test con `--rojo` y después dejarlo en verde con el comando idéntico.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-e2e-develop-r2 1 [--rojo] '<el mismo comando de Pest de la Tarea 1 de seg-e2e-develop-r1, tal como quedó en su verificacion.txt>'`

Commit: `ci: curl de setup-php reintenta también los errores HTTP transitorios`.

## Tarea 2 — Jobs livianos a los minutos gratis de GitHub (decisión de César, 1-dic)

**Contexto.** César decidió que, mientras queden los 2.000 minutos de diciembre, los jobs livianos corran en `ubuntu-latest` y los pesados sigan en el Xeon. El interruptor es la variable de repo `RUNNER_CI_LIVIANO=github`; la pone dev-ec cuando esto esté en develop.

1. En `.github/workflows/ci.yml`, los jobs **`ya-probado`**, **`tests`** (Pint + Pest), **`seguridad`** (Trivy), **`transcriptor`**, **`vision`** y **`cambios-terreno`**, y el job de **`.github/workflows/secretos.yml`**, eligen `ubuntu-latest` cuando `vars.RUNNER_CI_LIVIANO == 'github'`. Si no, siguen exactamente la expresión `runs-on` actual.
   - Hay que mantener la condición de PR de forks y la de dependabot que ya tenga cada expresión.
   - La forma recomendada es anteponer `vars.RUNNER_CI_LIVIANO == 'github' && 'ubuntu-latest' || (<expresión actual>)`.
   - Hay que comprobar el resultado con la tabla de verdad del test.
2. **No cambian:** `e2e*`, `e2e-android`, `escenarios-terreno`, `redis-reinicio`, `apk`, `avd`, `imagen` y `desplegar`.
3. `tests` en `ubuntu-latest`:
   - comprobar que declara `services` MariaDB y Redis y que no depende de rutas ni cachés propias del Xeon (`/var/lib/ci-xeon`, la caché montada en `/dev/vdb` o variables `XEON_*`);
   - si algún paso depende de eso, debe quedar condicionado (`if: runner.environment == 'self-hosted'`) con la ruta normal de setup como alternativa;
   - anotar en `reporte.md` lo encontrado.
4. README de CI (el que ya documenta `RUNNER_CI`; búscalo con `grep -rl RUNNER_CI docs README*`): agregar una línea que explique que `RUNNER_CI_LIVIANO=github` manda los jobs livianos a GitHub mientras haya minutos, y que, cuando aparezca «spending limit», se borra la variable y todo vuelve al Xeon.

**Test de contrato** (mismo archivo de la Tarea 1 de la r1 o uno hermano):
- los 7 jobs livianos contienen `vars.RUNNER_CI_LIVIANO == 'github'` en su `runs-on`;
- los 8 pesados **no** lo contienen;
- la expresión de los livianos conserva intacta la expresión anterior como alternativa (comparar con la de `origin/develop` leída del propio test o fijada como constante).

Verificación: `verificar.sh seg-e2e-develop-r2 2 [--rojo] '<el mismo comando de Pest de la Tarea 1>'`

Commit: `ci: los jobs livianos pueden correr en GitHub con RUNNER_CI_LIVIANO=github mientras haya minutos gratis`.

## Verificación final

- `verificar.sh seg-e2e-develop-r2 final '<el mismo comando de Pest de la Tarea 1>'`
- `verificar.sh seg-e2e-develop-r2 final 'red-team-fuzzer .'`

Reglas: comandos en primer plano; **nunca** editar `verificacion.txt`; no cambiar `CARGA_MAX_TRABAJOS`; nada sin commitear fuera de `.superpowers/`.

## Fuera de alcance

Todo lo demás.

PLAN_LISTO
