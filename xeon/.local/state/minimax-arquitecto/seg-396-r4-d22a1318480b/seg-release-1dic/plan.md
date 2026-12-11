# seg-release-1dic — Integración previa al release: evidencia en el CI de GitHub (PR #409)

Worktree `/home/cesar/ai-worktrees/seg-e2e-develop`, rama `fix/e2e-develop-1dic` (PR #409 → develop). Base de revisión: `origin/develop` 5b9a819a. Es la misma cabeza del release #407.

## Diagnóstico (por qué existe este slug)

César, 2-dic 02:35: «nada de carga en este xeon nunca mas todo por github solo construccion de codigo». En local solo corren los tests puntuales; la suite completa, Playwright, el E2E del APK, PHPStan y los builds corren en el CI del PR en GitHub.

Este slug reúne, sobre la rama del PR, la evidencia de los carriles ya construidos cuya verificación local completa quedó cortada:
- `seg-e2e-develop-r1b`: solo alcanzó la Tarea 1.
- `seg-e2e-r2b-r2`: la suite completa quedó con exit≠0 por contención de la base compartida, y la repetición fue cortada al apagarse la carga.

Sus `verificacion.txt` se conservan intactos como evidencia (solo anexar).

Carriles ya aprobados que viajan en la misma rama:
- `seg-e2e-npm-r1` (merge ab77ae11);
- `seg-e2e-apk-r2` (merge 08655af4; APROBADO por Codex, revision-1);
- `seg-ghcr-org-r2`, que se integra cuando esté aprobado.

**No hay código nuevo en este slug.** El revisor revisa el diff completo `5b9a819a..HEAD`.

Rojos de referencia (citados, no repetidos):
- r1: el rojo de cada tarea está en `seg-e2e-develop/.superpowers/minimax/seg-e2e-develop-r1/verificacion.txt`, en bloques no retocados.
- r2b: el rojo de la Tarea 1 está en `seg-e2e-r2/.superpowers/minimax/seg-e2e-r2b-r2/verificacion.txt`.
- APK: su rojo está en `seg-e2e-apk/.superpowers/minimax/seg-e2e-apk-r2/verificacion.txt`.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No, porque es integración y verificación; no se escribe código.

## Docker permitido

Solo para la base y Redis de prueba de los tests puntuales, a través de `~/bin/carga-segura` con `/home/cesar/.local/share/seg-mfa/seg-test.sh`.

## Tarea 1 — Denuncia en React, tarjeta de acceso y mitigaciones del CI (carril r1)

Verificación:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-release-1dic 1 '~/bin/carga-segura seg-rel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-e2e-develop tests/Feature/WorkflowsMitiganCuelgueDeSetupPhpTest.php tests/Feature/TarjetaDeAccesoNoSaltaAlCargarTest.php'`
- `verificar.sh seg-release-1dic 1 '~/bin/carga-segura seg-rel-vitest -- npx vitest run resources/js/publico/components/denuncia/Formulario.errores.test.tsx'`

## Tarea 2 — Jobs livianos y candados del CI (carriles r2 y r2b)

Verificación:
- `verificar.sh seg-release-1dic 2 '~/bin/carga-segura seg-rel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-e2e-develop tests/Feature/EscenariosDeTerrenoEnElCiTest.php tests/Feature/RedisSobreviveAlReinicioEnElCiTest.php tests/Feature/RunnersPropiosDelCiTest.php tests/Feature/JobsLivianosEnGitHubTest.php tests/Feature/TopeDelJobDePestEnElCiTest.php tests/Feature/WorkflowsMitiganCuelgueDeSetupPhpTest.php'`

## Tarea 3 — Rastro del APK sin duplicados (carril APK)

Verificación:
- `verificar.sh seg-release-1dic 3 '~/bin/carga-segura seg-rel-vitest -- npx vitest run e2e/tests/medicion-del-rastro.vitest.ts'`
- `verificar.sh seg-release-1dic 3 '~/bin/carga-segura seg-rel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-e2e-develop tests/Feature/RastroSinDuplicadosTest.php'`

## Tarea 4 — Imagen en minúsculas y ghcr de la organización (carril seg-ghcr-org-r2)

Después del merge de `fix/ghcr-organizacion` en esta rama.

Verificación:
- `verificar.sh seg-release-1dic 4 '~/bin/carga-segura seg-rel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-e2e-develop tests/Unit/ImagenEnMinusculasTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Unit/LimpiezaGhcrTest.php'`

## Verificación final

Con la rama empujada y HEAD local igual a la cabeza del PR:
- `verificar.sh seg-release-1dic final 'GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr checks 409 --watch --fail-fast -R Graneros-Municipalidad/seguridad-graneros'`
- `verificar.sh seg-release-1dic final 'bash /home/cesar/ai-worktrees/_planes/pr-verde-estricto.sh 409 /home/cesar/ai-worktrees/seg-e2e-develop'`. El script sale 0 solo si:
  - todos los checks están en bucket `pass` o `skipping`;
  - hay al menos un check;
  - `headRefOid` es igual al `git rev-parse HEAD` local.
- `verificar.sh seg-release-1dic final 'red-team-fuzzer .'`
- `verificar.sh seg-release-1dic final 'universal-pattern-detector --with-semgrep .'`

Reglas:
- `verificacion.txt` es de solo anexar.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- Sin `--no-verify`.
- Sin suite completa, Playwright, PHPStan completo ni builds en local.

## Fuera de alcance

- Código nuevo.
- Dependabot en `runs-on` (carril posterior al release).
- URLs de Composer.
- El merge a main (#407).

PLAN_LISTO
