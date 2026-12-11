# org-ghcr-plataforma-graneros: imagen y despliegue de plataforma-graneros desde la organización Graneros-Municipalidad

## Diagnóstico
El 2-dic-2026 el repo pasó de la cuenta de usuario `muni-graneros` a la organización `Graneros-Municipalidad`, que es Enterprise.
Desde entonces `github.repository` vale `Graneros-Municipalidad/plataforma-graneros` y `github.repository_owner` vale `Graneros-Municipalidad`.
Docker rechaza mayúsculas en una referencia de imagen (`invalid reference format: repository name must be lowercase`), así que
falla todo workflow que arme `ghcr.io/${{ github.repository }}` (o con `repository_owner`): no se construye ninguna imagen
y no se despliega. Las imágenes nuevas viven en `ghcr.io/graneros-municipalidad/...`. Las viejas siguen en
`ghcr.io/muni-graneros/...`, y en el VPS ya están re-etiquetadas con el nombre nuevo para el rollback.
Además, César exige aprobar cada despliegue a producción: el environment `produccion` del repo ya tiene a César como revisor
obligatorio y la política de rama `main`. Esa regla solo aplica a los jobs que declaran `environment: produccion`.

Ocurrencias en origin/develop (base de este plan):
- `.github/workflows/imagen-monitoreo.yml:42:  IMAGEN: ghcr.io/muni-graneros/uptime-kuma-graneros`
- `.github/workflows/imagen-escaneo-archivos.yml:46:  IMAGEN: ghcr.io/${{ github.repository_owner }}/escaneo-archivos-graneros-app`
- `.github/workflows/imagen-escaneo-archivos.yml:305:    environment: produccion`
- `.github/workflows/imagen-escaneo-archivos.yml:312:      IMAGEN: ghcr.io/${{ github.repository_owner }}/escaneo-archivos-graneros-app`
- `docker-compose.observabilidad.yml:40:    environment:`
- `docker-compose.observabilidad.yml:64:    environment: &glitchtip_env`
- `docker-compose.observabilidad.yml:97:    environment: *glitchtip_env`
- `docker-compose.observabilidad.yml:109:    environment: *glitchtip_env`
- `docker-compose.logs.yml:20:    environment:`
- `.github/workflows/imagen-registro-accesos.yml:45:  IMAGEN: ghcr.io/${{ github.repository_owner }}/registro-accesos-graneros-app`
- `.github/workflows/imagen-registro-accesos.yml:301:    environment: produccion`
- `.github/workflows/imagen-registro-accesos.yml:308:      IMAGEN: ghcr.io/${{ github.repository_owner }}/registro-accesos-graneros-app`
- `docker-compose.yml:18:    environment:`
- `docker-compose.yml:52:    environment:`
- `docker-compose.yml:79:    environment:`
- `docker-compose.yml:110:    environment:`
- `docker-compose.yml:150:    environment:`
- `docker-compose.yml:167:    environment:`
- `docker-compose.yml:208:    environment:`
- `docker-compose.yml:234:    environment:`
- `docker-compose.proxy.yml:33:    environment:`
- `docker-compose.prod.yml:14:    environment:`
- `docker-compose.prod.yml:30:    environment:`
- `docker-compose.wiki.yml:21:    environment:`
- `docker-compose.wiki.yml:56:    environment:`
- `docker-compose.n8n.yml:35:    environment:`

## Patrones de diseño (Refactoring Guru)
No amerita patrón: es normalizar un valor de configuración en CI y declarar el environment. Un template method o una acción
compuesta reutilizable sumarían indirección en cada sistema sin ganancia.

## Tarea 1: nombre de imagen en minúsculas y referencias a la organización
- En cada workflow de `.github/workflows/`, todo `IMAGEN`/`IMAGE_NAME` que hoy se arma con `${{ github.repository }}` o
  `${{ github.repository_owner }}` se calcula en minúsculas. Hacerlo con un paso al inicio de cada job que lo use:
  `run: echo "IMAGEN=ghcr.io/${GITHUB_REPOSITORY,,}" >> "$GITHUB_ENV"`, o `${GITHUB_REPOSITORY_OWNER,,}/<nombre>` para las
  imágenes con nombre propio. Quitar el `env:` viejo de nivel workflow o de job que use la expresión con mayúsculas. Ese paso
  va ANTES del primer uso de la variable en el job. Todos los usos posteriores (build, push, deploy, rollback, trivy, smoke)
  siguen leyendo `$IMAGEN` / `env.IMAGEN` sin otros cambios. Si el workflow usa `docker/metadata-action` con `images:`,
  pasarle la variable en minúsculas.
- Toda referencia literal `ghcr.io/muni-graneros/<imagen de ESTE repo>` en workflows y `docker-compose*.yml` pasa a
  `ghcr.io/graneros-municipalidad/<imagen>`, con el valor por defecto del compose incluido.
  NO se tocan `ghcr.io/muni-graneros/muni-php-runtime` (la imagen base sigue en la cuenta de usuario) ni las URLs de
  paquetes composer `github.com/muni-graneros/laravel-*`.
- `limpieza-ghcr.yml`, si existe: el OWNER va en minúsculas para el token de ghcr, y la API de paquetes usa
  `/orgs/$OWNER/packages` o `/users/$OWNER/packages` según el `.type` del dueño (`gh api users/$OWNER --jq .type`). Si no
  logra consultarlo, falla con `::error::`.
Test de aceptación: archivo nuevo `tests/Unit/ImagenOrganizacionTest.php` (Pest), que solo lee archivos, sin base ni red.
1. Ningún archivo de `.github/workflows/*.yml` contiene `ghcr.io/${{ github.repository` ni `${{ github.repository_owner }}/`.
2. Ninguna referencia `ghcr.io/...` de los workflows ni de `docker-compose*.yml` tiene mayúsculas (sin contar `${...}` y `$VAR`).
3. Ningún workflow ni compose contiene `ghcr.io/muni-graneros/`, salvo `ghcr.io/muni-graneros/muni-php-runtime`.
4. En cada job que usa `IMAGEN` (o `IMAGE_NAME`), la línea que la define en `$GITHUB_ENV` aparece antes de su primer uso.
Comando de verificación (sin vendor, sin carga): `bash -c '! grep -rnF "ghcr.io/\${{ github.repository" .github/workflows && ! grep -rnF "\${{ github.repository_owner }}/" .github/workflows && ! (grep -rnF "ghcr.io/muni-graneros/" .github/workflows docker-compose*.yml | grep -v muni-php-runtime) && php -l tests/Unit/ImagenOrganizacionTest.php'`. Se registra primero con `--rojo` (falla antes del cambio). El test Pest lo ejecuta el CI del PR en GitHub: en el Xeon no se instala vendor ni se corre Pest (orden de César del 2-dic). Referencia de un test ya aprobado del mismo cambio: `~/ai-worktrees/org-atencionvecino/tests/Unit/ImagenOrganizacionTest.php`.

## Tarea 2: los jobs que instalan en el VPS declaran `environment: produccion`
Todo job que instala en el servidor (corre en `runs-on: [self-hosted, municipal]`, o usa `RUTA_DESPLIEGUE`, o hace
`docker compose ... up` en el VPS) declara `environment: produccion`. El environment ya existe con su revisor; no se crea
otro ni se cambia el nombre de uno existente. Si un job ya declara `produccion`, queda igual. NO se agrega environment a
jobs de CI, de build o de limpieza.
Test de aceptación: en el mismo archivo de test, un caso que recorre los workflows, ubica cada job cuyo bloque contiene
`municipal` en `runs-on` o `RUTA_DESPLIEGUE`, y exige `environment: produccion` en ese job. Si el repo no tiene ningún job
así, el caso lo verifica con un `expect(...)->toBe([])` explícito y no se salta.
Comando de verificación (sin vendor): `bash -c 'php -l tests/Unit/ImagenOrganizacionTest.php && python3 -c "import yaml,glob;[yaml.safe_load(open(f)) for f in glob.glob(\".github/workflows/*.yml\")]"'`. El test Pest lo ejecuta el CI del PR.

## Tarea 3: Dependabot ya no va al Xeon
El CI del Xeon se apagó el 2-dic (`RUNNER_CI=github` en todos los repos). Los `runs-on` todavía mandan los PR de Dependabot al
runner `xeon-ci` con `|| github.actor == 'dependabot[bot]'`; esos jobs quedarían en cola para siempre.
- En cada `runs-on:` de `.github/workflows/*.yml`, quitar exactamente el fragmento ` || github.actor == 'dependabot[bot]'` y dejar
  el resto de la expresión igual (paréntesis incluidos; si queda `(vars.RUNNER_CI == 'xeon')`, se deja así).
- NO tocar las condiciones `!= 'dependabot[bot]'` de los `if:` de despliegue o imagen: esas impiden desplegar desde Dependabot y siguen.
Test de aceptación: en `tests/Unit/ImagenOrganizacionTest.php`, un caso que recorre los workflows y exige que ninguna línea `runs-on:`
contenga `dependabot[bot]`.
Comando de verificación: `bash -c '! grep -nE "runs-on:.*dependabot\[bot\]" .github/workflows/*.yml && php -l tests/Unit/ImagenOrganizacionTest.php'`, registrado primero con `--rojo`.

## Verificación final
Sin carga en el Xeon: nada de composer install, Pest, PHPStan ni docker en local.
- El constructor deja registrado en local, como tarea `final`: el YAML válido
  (`python3 -c 'import yaml,glob;[yaml.safe_load(open(f)) for f in glob.glob(".github/workflows/*.yml")]'`), `actionlint .github/workflows/*.yml`
  si está instalado, y `php -l tests/Unit/ImagenOrganizacionTest.php`.
- El arquitecto (no el constructor) empuja la rama, abre el PR a `develop` en `Graneros-Municipalidad/plataforma-graneros` y registra
  `verificar.sh org-ghcr-plataforma-graneros final 'gh pr checks <N> --watch --fail-fast -R Graneros-Municipalidad/plataforma-graneros'`: todo pass/skipping y
  headRefOid igual a HEAD. Ahí corren el test nuevo, la suite y PHPStan.

## Fuera de alcance
- Sin docker, sin credenciales ajenas, sin editar verificacion.txt a mano y sin subir CARGA_MAX_TRABAJOS.
- No tocar la lógica de despliegue, de rollback ni de migraciones, más allá de cómo se nombra la imagen.
- No tocar composer.json ni composer.lock. El constructor no hace push: el push y el PR los hace el arquitecto.
- Sin `~/bin/carga-segura` ni suites locales: la verificación pesada es el CI del PR.

PLAN_LISTO
