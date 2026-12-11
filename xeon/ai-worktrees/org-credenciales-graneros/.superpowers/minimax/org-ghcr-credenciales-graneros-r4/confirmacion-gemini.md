revisor=agy cuenta 2 (directo, bwrap solo lectura) casa=Google/Gemini modelo=gemini-4-neon-high
fecha: 2026-12-10T19:41:13-03:00 contexto: git archive HEAD 7f48a29 + .superpowers/minimax/org-ghcr-credenciales-graneros-r4/plan.md .superpowers/minimax/org-ghcr-credenciales-graneros-r4/pr.diff .superpowers/minimax/org-ghcr-credenciales-graneros-r4/confirmacion-previa.md
---
Revisión independiente en modo lectura sobre el árbol del repositorio, [plan.md](file:///home/cesar/.cache/agy2.wKL8x3/.superpowers/minimax/org-ghcr-credenciales-graneros-r4/plan.md), [pr.diff](file:///home/cesar/.cache/agy2.wKL8x3/.superpowers/minimax/org-ghcr-credenciales-graneros-r4/pr.diff) y [confirmacion-previa.md](file:///home/cesar/.cache/agy2.wKL8x3/.superpowers/minimax/org-ghcr-credenciales-graneros-r4/confirmacion-previa.md).

---

### 1. Estado de los 4 bloqueantes de la ronda anterior

1. **Imagen por defecto sin verificar con `pull_policy: always`** — **RESUELTO**
   - [docker-compose.prod.yml:15](file:///home/cesar/.cache/agy2.wKL8x3/docker-compose.prod.yml#L15) y [docker-compose.prod.yml:44](file:///home/cesar/.cache/agy2.wKL8x3/docker-compose.prod.yml#L44) ([pr.diff:23-24](file:///home/cesar/.cache/agy2.wKL8x3/.superpowers/minimax/org-ghcr-credenciales-graneros-r4/pr.diff#L23-L24), [pr.diff:32-33](file:///home/cesar/.cache/agy2.wKL8x3/.superpowers/minimax/org-ghcr-credenciales-graneros-r4/pr.diff#L32-L33)) eliminan el fallback `:-ghcr.io/...:latest` y exigen `APP_IMAGE` con `${APP_IMAGE:?APP_IMAGE es obligatoria, p. ej. ghcr.io/graneros-municipalidad/credenciales-graneros:<sha>}` (sintaxis Compose `:?` que detiene la interpolación si la variable falta o está vacía, sin `": "` que rompa el escalar YAML).
   - [.env.example:7-9](file:///home/cesar/.cache/agy2.wKL8x3/.env.example#L7-L9) documenta la variable comentada sin alterar desarrollo/CI.
   - [tests/Unit/RedisEndurecidoTest.php:903-933](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/RedisEndurecidoTest.php#L903-L933) verifica con `docker compose --env-file /dev/null ... config --format json` y `'APP_IMAGE' => false` que Compose falla con `APP_IMAGE es obligatoria`, y [tests/Unit/RedisEndurecidoTest.php:234-235](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/RedisEndurecidoTest.php#L234-L235) provee `APP_IMAGE` a `configEfectiva()` para los escenarios existentes.

2. **Globs sin guardia de cantidad > 0** — **RESUELTO**
   - [tests/Unit/ImagenOrganizacionTest.php:13-28](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/ImagenOrganizacionTest.php#L13-L28) usa `GLOB_BRACE` y lanza `RuntimeException` si `glob()` devuelve `[]`; [tests/Unit/ImagenOrganizacionTest.php:96-98](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/ImagenOrganizacionTest.php#L96-L98) prueba esa guardia.
   - [tests/Unit/ImagenOrganizacionTest.php:30-39](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/ImagenOrganizacionTest.php#L30-L39) hace pasar `imagenOrgJobs()` por `imagenOrgArchivos('.github/workflows/*.{yml,yaml}')`, y todos los casos de compose y workflows pasan por `imagenOrgArchivos(...)` (incluida la lectura directa de `docker-compose.prod.yml` en [tests/Unit/ImagenOrganizacionTest.php:160](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/ImagenOrganizacionTest.php#L160) y la cobertura `*.{yml,yaml}` y `{docker-compose,compose}*.{yml,yaml}` en [:114](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/ImagenOrganizacionTest.php#L114) y [:148](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/ImagenOrganizacionTest.php#L148)).

3. **Caso Dependabot/Xeon línea por línea** — **RESUELTO**
   - [tests/Unit/ImagenOrganizacionTest.php:46-79](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/ImagenOrganizacionTest.php#L46-L79) parsea el YAML con `Yaml::parse()`, extrae etiquetas de `runs-on` como escalar, lista (en línea o multilínea) y mapa (`labels`/`group`), y aplica lista blanca estricta `/^ubuntu-(latest|\d+\.\d+)$/`.
   - [tests/Unit/ImagenOrganizacionTest.php:227-258](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/ImagenOrganizacionTest.php#L227-L258) valida 8 casos negativos (`self-hosted`, `[self-hosted, xeon]`, lista multilínea, mapa con `labels`/`group`, expresión por `dependabot[bot]`, `municipal`, `group: municipal`, `${{ vars.RUNNER }}`), 3 positivos y recorre todos los workflows del repo. También se corrigió el manejo de `runs-on` en mapa dentro del test de `environment: produccion` en [:208](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/ImagenOrganizacionTest.php#L208).

4. **Candado de imagen por lista negra y sin exigir nombre exacto en `docker-compose.prod.yml`** — **RESUELTO**
   - [tests/Unit/ImagenOrganizacionTest.php:81-89](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/ImagenOrganizacionTest.php#L81-L89) reemplaza la lista negra por lista blanca: todo `ghcr.io(?::\d+)?/<dueño>` (host insensible a mayúsculas) en workflows y compose debe tener dueño exactamente igual a `graneros-municipalidad` (cubierto con 6 casos negativos y 1 positivo en [:131-157](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/ImagenOrganizacionTest.php#L131-L157)).
   - [tests/Unit/ImagenOrganizacionTest.php:91-94](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/ImagenOrganizacionTest.php#L91-L94) y [:159-165](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/ImagenOrganizacionTest.php#L159-L165) parsean `docker-compose.prod.yml` con `Yaml::PARSE_CUSTOM_TAGS` (necesario por los `!override` en [docker-compose.prod.yml:24,26,47,64,77](file:///home/cesar/.cache/agy2.wKL8x3/docker-compose.prod.yml#L24-L77)) y exigen el valor exacto en `services.app.image` y `services.worker.image`.

---

### 2. Corrección y alcance del diff frente al plan

- **Archivos modificados**: [pr.diff](file:///home/cesar/.cache/agy2.wKL8x3/.superpowers/minimax/org-ghcr-credenciales-graneros-r4/pr.diff) toca exactamente los 4 archivos previstos en [plan.md:178](file:///home/cesar/.cache/agy2.wKL8x3/.superpowers/minimax/org-ghcr-credenciales-graneros-r4/plan.md#L178): `.env.example`, `docker-compose.prod.yml`, `tests/Unit/ImagenOrganizacionTest.php` y `tests/Unit/RedisEndurecidoTest.php`.
- **Fidelidad al plan**:
  - [.env.example:7-9](file:///home/cesar/.cache/agy2.wKL8x3/.env.example#L7-L9) y [docker-compose.prod.yml:15,44](file:///home/cesar/.cache/agy2.wKL8x3/docker-compose.prod.yml#L15) coinciden literalmente con [plan.md:150-155](file:///home/cesar/.cache/agy2.wKL8x3/.superpowers/minimax/org-ghcr-credenciales-graneros-r4/plan.md#L150-L155).
  - [tests/Unit/ImagenOrganizacionTest.php](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/ImagenOrganizacionTest.php) y [tests/Unit/RedisEndurecidoTest.php](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/RedisEndurecidoTest.php) coinciden con el diseño y casos descritos en [plan.md:37-69,123-132,212](file:///home/cesar/.cache/agy2.wKL8x3/.superpowers/minimax/org-ghcr-credenciales-graneros-r4/plan.md#L37-L69) y con los archivos presentes en el árbol de trabajo.
  - No se tocan `Dockerfile`, `.github/workflows/`, `composer.*`, `tests/Unit/CiSinXeonTest.php` ni migraciones.

---

### 3. Seguridad y falsos verdes en los tests nuevos

- **Cadena de suministro de imágenes**:
  - Se elimina el riesgo de apuntar silenciosamente a `ghcr.io/graneros-municipalidad/credenciales-graneros:latest` inexistente.
  - `APP_IMAGE` queda obligatoria en el compose de producción; el propio Compose no valida qué registro/digest se pasa en el `.env` del VPS ni anula `build:` heredado de [docker-compose.yml:9-11,52-54](file:///home/cesar/.cache/agy2.wKL8x3/docker-compose.yml#L9-L11) (riesgo de build local silencioso si se pasa una imagen inexistente con `pull_policy: always` y no se usa `--no-build`, ya documentado como fuera de alcance en [plan.md:33-34,195](file:///home/cesar/.cache/agy2.wKL8x3/.superpowers/minimax/org-ghcr-credenciales-graneros-r4/plan.md#L195)).
  - [Dockerfile:52](file:///home/cesar/.cache/agy2.wKL8x3/Dockerfile#L52) mantiene `ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-2026.11@sha256:...` fijada por digest (fuera de alcance en [plan.md:193](file:///home/cesar/.cache/agy2.wKL8x3/.superpowers/minimax/org-ghcr-credenciales-graneros-r4/plan.md#L193)).
  - Impacto operativo previsto antes de pasar a `main` ([plan.md:182-189](file:///home/cesar/.cache/agy2.wKL8x3/.superpowers/minimax/org-ghcr-credenciales-graneros-r4/plan.md#L182-L189)): en el VPS ningún subcomando de Compose sobre `docker-compose.prod.yml` (incluidos `down`, `ps`, `logs`) funcionará sin `APP_IMAGE` definida en `.env`.
- **Runners**:
  - En los workflows inspeccionados ([.github/workflows/ci.yml:36,122,137](file:///home/cesar/.cache/agy2.wKL8x3/.github/workflows/ci.yml#L36) y [.github/workflows/secretos.yml:34](file:///home/cesar/.cache/agy2.wKL8x3/.github/workflows/secretos.yml#L34)), los 4 jobs usan `runs-on: ubuntu-latest`. Tanto `ImagenOrganizacionTest.php` como [tests/Unit/CiSinXeonTest.php:36-63](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/CiSinXeonTest.php#L36-L63) bloquean runners propios.
- **Secretos**:
  - No se introducen secretos, tokens ni credenciales en el diff.
- **Falsos verdes en los tests nuevos**:
  - Los 4 falsos verdes bloqueantes de la ronda anterior quedaron cerrados.
  - Quedan solo casos de borde menores (listados abajo en «No bloqueantes») y los dos candados prospectivos heredados (`IMAGEN` en [:167-201](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/ImagenOrganizacionTest.php#L167-L201) y `environment: produccion` en [:203-225](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/ImagenOrganizacionTest.php#L203-L225)), que hoy son inertes porque no existe workflow de publicación/despliegue (explícitamente en [plan.md:47-48,197-198](file:///home/cesar/.cache/agy2.wKL8x3/.superpowers/minimax/org-ghcr-credenciales-graneros-r4/plan.md#L197-L198)).

---

### 4. Hallazgos nuevos

#### Bloqueantes

Ninguno.

#### No bloqueantes

1. **Inconsistencia de puerto en la regex de mayúsculas de `ghcr.io`** — [tests/Unit/ImagenOrganizacionTest.php:117](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/ImagenOrganizacionTest.php#L117) frente a [:83](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/ImagenOrganizacionTest.php#L83): `imagenOrgDuenosAjenos` contempla puerto opcional (`ghcr\.io(?::\d+)?/`), pero el test de mayúsculas usa `/ghcr\.io\/\S+/i` sin `(?::\d+)?`. Una referencia como `GHCR.io:443/graneros-municipalidad/App:latest` pasaría ambos tests.
2. **Validación de `runs-on.group` con la misma regex que etiquetas `ubuntu-*`** — [tests/Unit/ImagenOrganizacionTest.php:60-63,72](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/ImagenOrganizacionTest.php#L60-L63): `group` en `runs-on` siempre selecciona un runner group de organización/empresa, no un runner hospedado estándar; un grupo llamado `ubuntu-latest` pasaría el filtro (baja probabilidad práctica; rechazar incondicionalmente cualquier `group` sería más limpio).
3. **Colisión potencial por `basename()` al combinar globs con `+`** — [tests/Unit/ImagenOrganizacionTest.php:24,114,148](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/ImagenOrganizacionTest.php#L24): indexar por `basename($archivo)` y unir dos arreglos con `+` descartaría silenciosamente un archivo del segundo glob si compartiera nombre base con un workflow; usar ruta relativa desde la raíz evita esa colisión.
4. **Cobertura de `APP_IMAGE=""` (cadena vacía) en el test de Compose** — [tests/Unit/RedisEndurecidoTest.php:903-933](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/RedisEndurecidoTest.php#L903-L933): el test comprueba `APP_IMAGE` ausente (`false`), no vacía (`""`). La sintaxis `:?` de Compose cubre ambos casos, por lo que es solo una mejora menor de cobertura; además, en entornos sin `docker compose` el test se omite con `markTestSkipped` ([:905-909](file:///home/cesar/.cache/agy2.wKL8x3/tests/Unit/RedisEndurecidoTest.php#L905-L909)), por lo que su ejecución efectiva depende del CI en `ubuntu-latest`.

---

### 5. Qué no se puede comprobar con estos archivos

- **Ejecución real de pruebas y linters**: en este entorno de solo lectura sin ejecución de procesos (sin `php`, `vendor/`, Pint, PHPStan ni `docker compose`) no se pudo ejecutar Pest, `pint --test`, `phpstan` ni `docker compose --env-file /dev/null -f docker-compose.yml -f docker-compose.prod.yml config --format json`, ni comprobar en vivo los logs de GitHub Actions (incluido que `test_produccion_exige_app_image_y_compose_se_detiene_sin_ella` pasara sin omitirse).
- **Integridad Git y metadatos del PR #115**: sin acceso a `git`, `sha256sum` ni a la API de GitHub, no se pudo confirmar que el árbol de trabajo corresponda al HEAD empujado, que `pr.diff` sea el diff completo contra `e8e8530` sin archivos adicionales, los hashes SHA-256 citados en `plan.md`, ni que la rama base del PR #115 sea `develop` ni el contenido del cuerpo del PR.
- **Listado exhaustivo del directorio**: sin comandos de shell para listar/buscar en el árbol completo, no se pudo verificar que no existan otros workflows en `.github/workflows/` ni otros `compose*.{yml,yaml}` o scripts de despliegue fuera de los archivos leídos.
- **Estado real de GHCR, GitHub y VPS**: no se puede comprobar la existencia o permisos de descarga de la imagen en `ghcr.io/graneros-municipalidad/credenciales-graneros`, el contenido del `.env` del VPS (`APP_IMAGE`), la versión de Docker Compose del VPS ni las reglas de protección de ramas y entorno `produccion` en GitHub.

VEREDICTO: APROBADO
--- rc=0
