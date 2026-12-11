# Token de Composer sin disco — dispositivos-graneros y ferias-api-graneros (27-nov)

Porta a los dos repos el arreglo de scaffold #183. Los dos aprobados por el arquitecto: ferias-api en la revisión 2 y
dispositivos en la ronda 2, tras corregir y volver a sellar el plan. Ramas `bugfix/claude-token-composer-sin-disco-20261127`,
**solo en local**: sin push mientras dev-49 tenga el CI del Xeon para seguridad-graneros.

## Hallazgo (alto)

Etapa `vendor` del `Dockerfile` (dispositivos `:78`, ferias-api `:102`): el secreto de build `composer_auth` se copiaba
a `$COMPOSER_HOME/auth.json` o se guardaba con `composer config --global` y no se borraba. El token quedaba en una capa
intermedia, y `desplegar.yml` exporta las capas a la caché de GitHub Actions (`cache-to: type=gha,mode=max`). La imagen
final no lo lleva.

Además, en el CI `composer config --global` y setup-php (que escribe `github.token`) dejaban `auth.json` en el runner.

## Cambios (3 commits por repo, solo 3 archivos)

1. `tests/Unit/TokenDeComposerSinDiscoTest.php`: candado con los 8 casos. Ejecuta la RUN real con `sh` y un composer
   falso, y comprueba que no queda nada en disco.
2. `Dockerfile`: el secreto pasa a `COMPOSER_AUTH` dentro de la misma RUN.
3. `ci.yml`: `COMPOSER_AUTH` solo en los pasos que instalan, y `GITHUB_TOKEN: ''` en setup-php.

## Verificación local

- Herramientas: PHP 8.5 del runtime municipal en contenedor (`~/ai-worktrees/dev26/php85`), Pint, PHPStan nivel 8,
  actionlint, red-team-fuzzer y universal-pattern-detector, todos con salida 0.
- Tests excluidos por fallar igual en la base, por el entorno local (Alpine sin bash, sin extensión yaml):
  `HigieneDeDespliegueTest` en los dos repos, más `AclDeRedisDelDespliegueTest` y `VersionDeFrankenphpTest` en dispositivos.
  Los tres pasan en el CI.
- Dispositivos: en la versión 1 del plan el CI completo de Unit falló por esos tests de entorno. El arquitecto acotó la
  verificación y volvió a sellar el plan. La evidencia de la versión 1 está archivada en `archivo-plan-v1/`, y toda la
  evidencia se rehízo con la versión 2.

## Pendiente de César

- **Rotar `COMPOSER_GH_TOKEN` y purgar la caché de Actions** de dispositivos-graneros y ferias-api-graneros: el token
  ya quedó exportado ahí en cada despliegue anterior.
- Push y PR a develop cuando se libere el CI.
- Los otros ~13 repos municipales todavía usan `composer config --global` en el CI. Su riesgo es menor, porque las VMs
  son de un solo uso, pero conviene el mismo endurecimiento como carril aparte.
