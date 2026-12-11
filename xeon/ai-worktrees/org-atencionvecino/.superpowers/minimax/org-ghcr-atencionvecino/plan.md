# org-ghcr-atencionvecino: imagen y despliegue de atencionvecino desde la organización Graneros-Municipalidad

## Diagnóstico
El 2-dic-2026 el repo pasó de la cuenta de usuario `muni-graneros` a la organización `Graneros-Municipalidad`, que es Enterprise.
Desde entonces `github.repository` vale `Graneros-Municipalidad/atencionvecino` y `github.repository_owner` vale `Graneros-Municipalidad`.
Docker rechaza mayúsculas en una referencia de imagen (`invalid reference format: repository name must be lowercase`), así que
falla todo workflow que arme `ghcr.io/${{ github.repository }}` (o con `repository_owner`): no se construye ninguna imagen
y no se despliega. Las imágenes nuevas viven en `ghcr.io/graneros-municipalidad/...`. Las viejas siguen en
`ghcr.io/muni-graneros/...`, y en el VPS ya están re-etiquetadas con el nombre nuevo para el rollback.
Además, César exige aprobar cada despliegue a producción: el environment `produccion` del repo ya tiene a César como revisor
obligatorio y la política de rama `main`. Esa regla solo aplica a los jobs que declaran `environment: produccion`.

Ocurrencias en origin/develop (base de este plan):
- `docker-compose.prod.yml:18:    image: ${APP_IMAGE:-ghcr.io/muni-graneros/atencionvecino:latest}`
- `docker-compose.prod.yml:46:    environment: !override`
- `docker-compose.prod.yml:95:    image: ${APP_IMAGE:-ghcr.io/muni-graneros/atencionvecino:latest}`
- `docker-compose.prod.yml:104:    environment: !override`
- `docker-compose.prod.yml:144:    environment:`
- `docker-compose.yml:31:    environment:`
- `docker-compose.yml:106:    environment:`
- `docker-compose.yml:156:    environment:`
- `docker-compose.yml:206:    environment:`
- `.github/workflows/imagen.yml:45:  IMAGEN: ghcr.io/${{ github.repository }}`
- `.github/workflows/imagen.yml:206:    runs-on: [self-hosted, municipal]`
- `.github/workflows/imagen.yml:231:      IMAGEN: ghcr.io/${{ github.repository }}`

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
Comando de verificación: `~/bin/carga-segura org-atencionvecino-t1 -- ./vendor/bin/pest tests/Unit/ImagenOrganizacionTest.php`

## Tarea 2: los jobs que instalan en el VPS declaran `environment: produccion`
Todo job que instala en el servidor (corre en `runs-on: [self-hosted, municipal]`, o usa `RUTA_DESPLIEGUE`, o hace
`docker compose ... up` en el VPS) declara `environment: produccion`. El environment ya existe con su revisor; no se crea
otro ni se cambia el nombre de uno existente. Si un job ya declara `produccion`, queda igual. NO se agrega environment a
jobs de CI, de build o de limpieza.
Test de aceptación: en el mismo archivo de test, un caso que recorre los workflows, ubica cada job cuyo bloque contiene
`municipal` en `runs-on` o `RUTA_DESPLIEGUE`, y exige `environment: produccion` en ese job. Si el repo no tiene ningún job
así, el caso lo verifica con un `expect(...)->toBe([])` explícito y no se salta.
Comando de verificación: `~/bin/carga-segura org-atencionvecino-t2 -- ./vendor/bin/pest tests/Unit/ImagenOrganizacionTest.php`

## Verificación final
- `~/bin/carga-segura org-atencionvecino-final -- ./vendor/bin/pest tests/Unit` (la suite Unit completa en verde).
- `~/bin/carga-segura org-atencionvecino-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G` (nivel del repo, sin errores nuevos).
- YAML válido: `python3 -c 'import yaml,glob;[yaml.safe_load(open(f)) for f in glob.glob(".github/workflows/*.yml")]'`.
Si falta `vendor/`: `~/bin/carga-segura org-atencionvecino-composer -- composer install --no-interaction --no-progress`.

## Fuera de alcance
- Sin docker, sin credenciales ajenas, sin editar verificacion.txt a mano y sin subir CARGA_MAX_TRABAJOS.
- No tocar la lógica de despliegue, de rollback ni de migraciones, más allá de cómo se nombra la imagen.
- No tocar composer.json ni composer.lock. Sin push.

PLAN_LISTO
