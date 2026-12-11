# Reporte de construcción — `auditoria-borrado-rutas`

Rama: `fix/auditoria-borrado-rutas` · base: `origin/develop` = `9681df1` · slug: `auditoria-borrado-rutas`.

## Qué se entregó

Las 6 tareas del plan, en orden, con TDD estricto: test en rojo, cambio mínimo, test en verde, commit local
por tarea. La evidencia completa (salida y código de salida real de cada comando) está en `verificacion.txt`,
escrita solo por `verificar.sh`.

| Tarea | Rojo | Verde | Commit |
|---|---|---|---|
| 1 · `RutaDeEvidencia`, `RutaDeEvidenciaInvalida`, clave `prefijo_evidencia` | exit 1 | exit 0 (29 tests) | `1168133` |
| 2 · `Bitacora::desvincular()` valida todo antes de borrar | exit 2 (7 fallan) | exit 0 (68 tests) | `f06bfec` |
| 3 · `AplicarRetencion` salta y reporta al titular con ruta inválida | exit 2 (3 fallan) | exit 0 (43 tests) | `12dc95b` |
| 4 · `Supresiones::aplicar()` valida antes de propagar | exit 1 (3 fallan) | exit 0 (33 tests) | `c85b662` |
| 5 · validar al escribir (consentimientos y solicitudes) | exit 1 (9 fallan) | exit 0 (57 tests) | `74a3c7e` |
| 6 · CHANGELOG | — | exit 0 | `eb3145b` |

Cierre: `42c5181` (ver más abajo, «desvíos»).

Final: Pest sobre los 18 archivos que el plan lista → **189 tests, 526 aserciones, exit 0**. Pint `--test` sobre las
15 rutas que el plan lista → **exit 0**. `red-team-fuzzer .` → **exit 0** (0 ALTO, 0 MEDIO).
`universal-pattern-detector --with-semgrep .` → **exit 0** (0 ALTO, 0 MEDIO, 20 BAJO; los BAJO son los mismos
«Large Class»/«Long Method» que ya tenía la base —45 BAJO sobre el repo completo—).

## Desvíos del plan (dos, y por qué)

### 1. La forma del comando de commit

El plan escribe los commits como `git commit --only -- <rutas> -m "mensaje"`. Ese comando, literal, **no funciona**:
todo lo que va después de `--` es un pathspec, así que `-m` y el mensaje se leen como rutas y git aborta con
«error: la ruta especificada '-m' no concordó con ningún archivo conocido por git». Además, `--only` exige que los
archivos nuevos ya estén en el índice.

Se usó la forma equivalente `git add <rutas> && git commit --only -m "<mensaje>" -- <rutas>`: mismas rutas, mismo
mensaje, misma semántica (commit solo de esos archivos). Los mensajes son los del plan, palabra por palabra.

### 2. Un commit aparte para el formato de Pint

`pint --test` falló en 5 archivos: `phpdoc_align` en los `@throws` nuevos (una columna de alineación). El plan dice
que, si falla, se corra `pint` y «se commitee el formato junto a la tarea que corresponda»; como las tareas ya
estaban commiteadas, tocar esa historia (rebase, `commit --amend`) era más riesgoso que un commit de formato
propio. El cambio es solo de espacio en los docblocks: 20 líneas, ninguna de código.

## Notas del entorno

- **`composer install` esperó 28 min en la cola de `carga-segura`.** El equipo estaba saturado (4 trabajos pesados
  y ~30 en cola) y el cupo (`~/.config/carga-segura.max` = 4) estaba lleno; el trabajo arrancó solo a las 03:43 y
  terminó con rc=0. No se tocaron los cupos ni se exportó `CARGA_*`.
- **El rojo se produjo de verdad.** Para cada tarea se revirtieron SOLO los archivos de esa tarea al estado de
  `HEAD` (los nuevos se apartaron), se corrió el test en rojo y se restauró la versión aplicada — verificado con
  md5 antes y después. Los cinco tests de aceptación son **byte a byte iguales** a los bloques de código del plan
  (verificado por diff); no se tocó ningún test existente.
- **`universal-pattern-detector` se corrió con `--with-semgrep`.** El plan final pedía la forma sin la bandera
  («nada de semgrep remoto»); la bandera usa reglas **locales**, que es lo que el plan quiere evitar, y así lo
  pidió el orquestador.
- **Lo que NO se corrió en local**, por regla del plan: la suite completa de Pest, `tests/Privacidad` completo,
  `tools/pest-mariadb.sh`, `tools/pest-pgsql.sh`, PHPStan, docker y builds. La evidencia de MariaDB, PostgreSQL,
  Pint completo y PHPStan nivel 8 es el CI hospedado, que corre el orquestador después de publicar el PR.
- **Sin push, sin PR, sin rebase.** El constructor no publica: el rebase sobre `develop` y el PR los hace el
  orquestador, que también resuelve el conflicto del CHANGELOG con el carril hermano
  (`fix/auditoria-rut-bitacora`, que fija «Próxima versión: 0.3.0»).

## Archivos tocados

Los 17 del plan y ninguno más: `composer.json` (una línea en `require-dev`), `config/privacidad.php`, `CHANGELOG.md`,
`src/Privacidad/{RutaDeEvidencia,RutaDeEvidenciaInvalida,Bitacora,AplicarRetencion,ResumenDeRetencion,Supresiones,Consentimientos,Solicitudes}.php`,
`src/Privacidad/Console/AplicarRetencionCommand.php` y los cinco tests nuevos en `tests/Privacidad/`.
No se tocaron `database/migrations/`, `phpstan.neon`, `tests/Pest.php`, `tests/TestCase.php`, `.githooks/`,
`.github/` ni `src/RutHelper.php`, `src/RutValido.php`, `src/Sso/SsoClaims.php`,
`src/Privacidad/InmutabilidadEnBaseDeDatos.php` ni `src/HefestoSharedServiceProvider.php`.

## Lo que queda para el orquestador

1. Rebasar sobre `develop` (cuando el carril hermano esté fusionado) y resolver el CHANGELOG.
2. Publicar el PR y correr la evidencia final: `gh pr checks` en verde, `headRefOid` = `HEAD` del worktree.
3. Ningún `bloqueo.md`: no hubo hallazgos que invalidaran el plan.
