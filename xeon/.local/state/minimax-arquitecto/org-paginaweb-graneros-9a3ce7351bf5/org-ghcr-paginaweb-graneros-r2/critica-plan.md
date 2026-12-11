## Crítica de `org-ghcr-paginaweb-graneros-r2/plan.md`

No encontré objeciones que bloqueen el plan. Contrasté sus afirmaciones con el código y se sostienen.

**Lo que comprobé:**

- **Ubicación de la edición.** `desplegar.yml:244-248` coincide con lo que cita el plan: `desplegar:` en la 244, `name` en la 245, `needs` en la 246, `runs-on: [self-hosted, municipal]` en la 247 y `timeout-minutes: 15` en la 248. `RUTA_DESPLIEGUE` aparece en las líneas 276 y 298. Las dos líneas nuevas van con 4 espacios, al nivel de las claves del job. Si la sangría queda mal, el YAML no se puede leer o `environment` cae fuera del job, y el test lo detecta.
- **Inventario de jobs.** Los 4 workflows son `ci.yml`, `desplegar.yml`, `limpieza-ghcr.yml` y `secretos.yml`. Los jobs `vigencia` (`:63`), `construir` (`:89`), `limpiar` (`limpieza-ghcr.yml:47`), `secretos` (`secretos.yml:34`) y `tests` (`ci.yml:48`) eligen runner con una expresión `xeon-ci`/`ubuntu-latest`, sin `municipal`. `jobInstalaEnElServidor` devuelve `false` para todos ellos. Solo `desplegar` da `true`:
  - porque es una lista con `self-hosted`, y además
  - porque contiene `RUTA_DESPLIEGUE`.

  Así, el test 1 es verde hoy y no es trivial.
- **El test no pasa en vacío.** El test 3 exige que `nombreDelEnvironment` del job a nivel de job sea `'produccion'`. Si `environment` queda a nivel de paso o con otro nombre, falla. Además:
  - el test 1 asegura que el detector efectivamente marca `desplegar`;
  - el test 2 prueba con dos casos fabricados las dos ramas del detector sobre expresiones (`municipal` → `true`, Xeon con la cadena `self-hosted` → `false`).

  Revisé los literales PHP con `\$` y `\"`: dan la cadena esperada.
- **Rojo.** Con el YAML intacto da 1 fallo (el test 3) y 3 pasados, como dice el plan.
- **Hook de pre-commit.** `.githooks/pre-commit:72-83` solo pasa a PHPStan lo que está bajo los `paths` de `phpstan.neon`, así que el test nuevo no bloquea el commit por PHPStan. Pint corre sobre el archivo y el paso 4 junto con `pint --test` lo cubren.
- **Tests existentes que parsean workflows.** `NingunJobFijoEnGithubTest.php:14-32` solo mira `runs-on`, y el plan no lo toca. Ninguno compara todas las claves del job.
- **Verificación.**
  - `grep -cE "^[-+][^-+]"` = 2 excluye las cabeceras `+++`/`---` y cuenta exactamente las dos líneas añadidas.
  - Las comprobaciones de alcance y de archivos sin versionar funcionan tanto antes como después del commit.
  - `/home/cesar/.local/share/arquitecto-carriles/lint-workflows.sh` existe.
  - En la tarea final, `"... desplegar.yml tests/Unit/...Test.php "`, con su espacio al final, coincide con la salida de `tr "\n" " "`.
- **Seguridad.** El cambio añade una clave declarativa. No toca secretos, `permissions` ni `runs-on`. GitHub crea el deployment del environment sin pedir `deployments: write`, y el environment no tiene `vars` ni secretos propios que tapen los del repositorio. Un `workflow_dispatch` desde `develop`, que la política del environment permite, se omite igual por `vigencia` (`:78-83`) y por la comprobación «nunca hacia atrás» del VPS (`:379-383`).
- **Endpoint de «Antes de revisar».** `environments/produccion/deployment-branch-policies` con `--jq '[.branch_policies[].name]'` es correcto.

**Observaciones que no bloquean (no exigen cambiar el plan):**

1. El detector ignora los jobs que llaman a un workflow reutilizable (`uses:` a nivel de job, sin `runs-on`). Hoy no hay ninguno. Si alguna vez la instalación se mueve a un workflow reutilizable, este contrato dejaría de verla. Conviene anotarlo en el informe de cierre como límite del test.
2. El test «ningún job de CI… declara environment» bloqueará cualquier environment futuro que no sea de instalación, por ejemplo `github-pages`. Así lo quiere el plan, pero hay que saberlo.
3. Como advierte el propio plan, sin `required_reviewers` este cambio no agrega todavía ninguna aprobación: solo deja el despliegue amarrado al environment. El reporte tiene que decirlo tal cual, y el paso 4 de «Antes de revisar» ya lo exige.

CRITICA: SIN_OBJECIONES
