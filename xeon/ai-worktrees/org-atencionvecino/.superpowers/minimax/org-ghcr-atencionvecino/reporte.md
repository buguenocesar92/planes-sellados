# Reporte — org-ghcr-atencionvecino

Plan: `.superpowers/minimax/org-ghcr-atencionvecino/plan.md` · rama `bugfix/ghcr-organizacion` · base `545ad26` (origin/develop)

## Qué quedó hecho

### Tarea 1 — nombre de imagen en minúsculas y referencias a la organización

- `.github/workflows/imagen.yml`
  - Se quitó el `env:` de workflow y el de job que armaban `IMAGEN: ghcr.io/${{ github.repository }}`.
  - Ahora cada job que usa `IMAGEN` la declara en `$GITHUB_ENV` con
    `echo "IMAGEN=ghcr.io/${GITHUB_REPOSITORY,,}" >> "$GITHUB_ENV"` (job `construir` y job `desplegar`),
    antes de su primer uso. Con `GITHUB_REPOSITORY=Graneros-Municipalidad/atencionvecino` la variable
    queda en `ghcr.io/graneros-municipalidad/atencionvecino`.
  - Todos los usos previos (build, publicación, `:latest`, despliegue, rollback) siguen leyendo
    `$IMAGEN` / `${{ env.IMAGEN }}` sin cambios.
- `docker-compose.prod.yml`: el valor por defecto de `app` y `worker` pasa a
  `ghcr.io/graneros-municipalidad/atencionvecino:latest`.
- `.github/workflows/limpieza-ghcr.yml`: consulta el tipo del dueño
  (`gh api "users/$OWNER" --jq .type`) y usa `/orgs` o `/users` según sea
  organización o cuenta de usuario. Antes pedía siempre `/users`: con la
  organización la lista salía vacía y la limpieza no borraba nada, en silencio.
  Si el tipo no se puede consultar, falla con `::error::` y `exit 1` en vez de adivinar.
- Test nuevo: `tests/Unit/ImagenOrganizacionTest.php` (6 casos: los 4 criterios del plan más
  el de la limpieza y el que la variable no viene de un `env:` de workflow o job).

### Tarea 2 — `environment: produccion` en los jobs que instalan en el VPS

- El job `desplegar` de `imagen.yml` declara `environment: produccion`. Es el único job que
  instala en el servidor (corre en `runs-on: [self-hosted, municipal]` y usa `RUTA_DESPLIEGUE`).
  No se creó ni se renombró ningún environment: se usa el que ya existe con su revisor.
  No se tocó ningún job de CI, de build ni de limpieza.
- Caso de test agregado al mismo archivo, con la lista explícita de jobs sin environment
  (`assertSame([], …)`): no se salta aunque no hubiera ninguno.

## Desviaciones respecto del plan (con su motivo)

1. **El runner es `phpunit`, no `pest`.** Pest no es dependencia de este repositorio
   (`composer.json` no lo trae; `vendor/bin/pest` no existe) y el plan pone
   «No tocar composer.json ni composer.lock» fuera de alcance, así que su comando literal
   no se puede ejecutar. El repo además exige PHPUnit en `tests/Unit`
   (`CLAUDE.md` del repo) y los 30 tests que ya había ahí son clases de PHPUnit.
   El archivo de test se escribió como clase de PHPUnit, con los MISMOS criterios de
   aceptación del plan. El comando de verificación registrado es
   `carga-segura org-atencionvecino-tN -- ./vendor/bin/phpunit tests/Unit/ImagenOrganizacionTest.php`.
   Instalar Pest queda a decisión del arquitecto.

2. **El paso que declara `IMAGEN` va segundo en el job `construir`, no primero.**
   `tests/Unit/DespliegueTrasCiTest.php:99` fija como invariante del repo que el PRIMER paso
   del build sea el que exige CI verde en el disparo manual. Poner el paso nuevo primero
   rompía ese test. Como ese paso no usa `IMAGEN`, moverlo después de él sigue cumpliendo
   el requisito duro del plan («el paso va ANTES del primer uso de la variable»); la suite
   Unit completa queda en verde sin tocar ningún test previo.

3. **PHPStan no es dependencia del repo** (no hay `phpstan.neon` ni `vendor/bin/phpstan`),
   así que el comando del plan no aplica tal cual. Se corrió el PHPStan global (2.3.6)
   en nivel 8 sobre el único archivo PHP que agrega este plan:
   `phpstan analyse --level=8 --autoload-file=vendor/autoload.php tests/Unit/ImagenOrganizacionTest.php` → sin errores.

4. **Sin Docker**, como manda el plan y la regla del constructor: la suite se corrió en el host
   (`./vendor/bin/phpunit`), no con `make test` (que usa `docker compose exec`).

## Verificaciones (todas en `verificacion.txt`, con su código de salida real)

| Tarea | Comando | exit |
| --- | --- | --- |
| 1 (rojo) | phpunit `ImagenOrganizacionTest` | 1 (falló: 5 casos en rojo) |
| 1 | phpunit `ImagenOrganizacionTest` | 0 |
| 2 (rojo) | phpunit `ImagenOrganizacionTest` | 1 (falló: `imagen.yml :: desplegar` sin environment) |
| 2 | phpunit `ImagenOrganizacionTest` | 0 |
| 1 (re-verificada tras reordenar el paso) | phpunit `ImagenOrganizacionTest` | 0 |
| 2 (re-verificada) | phpunit `ImagenOrganizacionTest` | 0 |
| final | phpunit `tests/Unit` (suite completa) | 0 — 218 tests, 1648 aserciones |
| final | phpstan nivel 8 sobre el test nuevo | 0 — sin errores |
| final | YAML válido (python yaml.safe_load) | 0 |
| final | `bash -n` del script de limpieza | 0 |
| final | `red-team-fuzzer .` | 0 — 0 alto, 0 medio |
| final | `universal-pattern-detector --with-semgrep .` | 0 — sin hallazgos |
| final | `actionlint .github/workflows/*.yml` | 0 — sin avisos |

## Riesgos que quedan (fuera del alcance del plan, para que los tome el arquitecto)

1. **La documentación todavía habla del nombre viejo de la imagen.**
   `README-despliegue.md:268` («la sube a `ghcr.io/muni-graneros/atencionvecino`») y
   `docs/despliegue-primer-arranque-produccion.md:337,340,509` (`APP_IMAGE="ghcr.io/muni-graneros/atencionvecino:$SHA"`)
   apuntan a la cuenta de usuario. El plan limita el cambio a workflows y `docker-compose*.yml`,
   así que no se tocaron. Con el nombre viejo, un operador que siga el runbook de primer arranque
   o de rollback pediría una imagen que ya no se publica. El diagnóstico del plan dice que en el
   VPS las imágenes viejas ya están re-etiquetadas con el nombre nuevo, pero el runbook debería
   decir lo mismo.

2. **El job `desplegar` ahora espera la aprobación de César.** Es lo que pide el plan, pero
   mientras una aprobación esté pendiente el grupo de concurrencia `despliegue-atencionvecino`
   (`cancel-in-progress: false`) deja en cola los despliegues siguientes: es el mismo
   comportamiento que el archivo ya documenta para el runner inexistente.

3. **`gh api "users/$OWNER"` necesita que el token vea a la organización.** Con
   `GHCR_LIMPIEZA_TOKEN` (PAT) no hay problema; con el `GITHUB_TOKEN` por defecto puede faltar
   `read:org`. El script falla con `::error::` en ese caso: se nota, en vez de borrar en silencio
   como antes.

## Commits

- `7c97c0a` fix(ci): imagen en minúsculas y publicada desde la organización
- `6463be9` feat(ci): el despliegue declara el environment de produccion
- `e1c6fa7` fix(ci): el paso del nombre de la imagen va despues del chequeo de CI

Sin push, sin merge y sin despliegue (el plan dice «Sin push»).
