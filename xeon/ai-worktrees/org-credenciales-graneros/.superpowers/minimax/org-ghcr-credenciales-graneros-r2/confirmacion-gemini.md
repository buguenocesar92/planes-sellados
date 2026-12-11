revisor=agy cuenta 2 (directo, bwrap solo lectura) casa=Google/Gemini modelo=gemini-4-neon-high
fecha: 2026-12-10T19:00:48-03:00 contexto: git archive HEAD 85137cd + plan.md pr.diff
---
Revisión independiente sobre [plan.md](file:///home/cesar/.cache/agy2.IF2vru/plan.md) y [pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff).

---

### 1. Corrección y alcance

- **Cumplimiento del plan**: el diff cumple exactamente lo especificado en [plan.md](file:///home/cesar/.cache/agy2.IF2vru/plan.md):
  - Modifica únicamente `docker-compose.prod.yml` en sus líneas 15 y 44 ([pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L9-L10), [pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L18-L19)) para migrar la imagen por defecto a `ghcr.io/graneros-municipalidad/credenciales-graneros:latest`.
  - Crea `tests/Unit/ImagenOrganizacionTest.php` con los 6 casos, el reemplazo de `base_path()` por `dirname(__DIR__, 2)` y la guardia `not->toBeEmpty()` en el tercer caso; el SHA-256 del archivo resultante en el diff coincide exactamente con el del plan (`afcde31ac8d2bc3f1db9b4fdcadda0cb32611c2107cddd0a7cb9019a2e81d23f`).
- **Fuera de alcance**: no se tocan `.github/workflows/`, `composer.*`, migraciones ni lógica de despliegue.
- **Matiz**: cumplir un plan sellado no implica que el resultado esté libre de defectos de seguridad o falsos verdes en los tests; los hallazgos de abajo evalúan el diff por sí mismo.

---

### 2. Seguridad

- **Referencia de imagen y titularidad**:
  - La nueva referencia `ghcr.io/graneros-municipalidad/credenciales-graneros:latest` ([pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L10), [pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L19)) usa registro `ghcr.io` y organización en minúsculas (`graneros-municipalidad`), reduciendo el riesgo de depender de una cuenta personal (`muni-graneros`).
  - **Riesgo operativo / cadena de suministro no verificado**: según [plan.md](file:///home/cesar/.cache/agy2.IF2vru/plan.md#L28-L33), ningún workflow de este repo publica la imagen y la comprobación contra GHCR devolvió `404` (con un token sin `read:packages`). Dado que ambos servicios tienen `pull_policy: always` ([pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L11), [pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L20)), tener imágenes re-etiquetadas localmente en el VPS **no evita** un fallo de despliegue si el paquete no existe en `ghcr.io/graneros-municipalidad` o el VPS no tiene permisos de lectura (salvo que `APP_IMAGE` siempre sobrescriba el valor por defecto).
  - Preexistente (no regresión): uso de tag mutable `:latest` sin digest `@sha256:...`, variable `${APP_IMAGE:-...}` sin restricción de registro/organización y `user: "root"` ([pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L12), [pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L21)).
- **Environment de producción y aprobación**: no se añaden ni modifican workflows; el candado en `ImagenOrganizacionTest.php` ([pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L148-L171)) hoy pasa de forma vacua y su heurística (`municipal` o `RUTA_DESPLIEGUE`) es evadible (ver hallazgos).
- **Runners propios**: el diff no modifica runners, pero el test de Dependabot/Xeon ([pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L173-L185)) no detecta el riesgo real de ejecutar PRs en `self-hosted` (ver bloqueante #3).
- **Exposición de secretos**: no se introducen secretos, tokens ni credenciales en el diff.

---

### 3. Tests (eficacia y falsos verdes)

Los tests nuevos presentan varios **falsos verdes** concretos:
1. **Globs vacíos sin guardia**: 5 de los 6 casos no comprueban que `.github/workflows/*.yml` devuelva archivos ([pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L66), [pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L77), [pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L115), [pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L151), [pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L176)), y el caso de mayúsculas tampoco valida `docker-compose*.yml` ([pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L77)). Incluso el caso 3 ([pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L97)) solo valida que exista *algún* `docker-compose*.yml`, no específicamente `docker-compose.prod.yml`.
2. **Caso de Dependabot/Xeon roto**: solo falla si `runs-on:` y `dependabot[bot]` coinciden en la misma línea ([pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L178)). Un workflow con `runs-on: self-hosted` o `runs-on: [self-hosted, xeon]` —que sí mandaría PRs de Dependabot al Xeon— pasa en verde.
3. **Lista negra en vez de lista blanca de dueño**: el caso 3 ([pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L100-L106)) solo prohíbe `ghcr.io/muni-graneros/*` (salvo `muni-php-runtime`). No exige que `docker-compose.prod.yml` apunte a `ghcr.io/graneros-municipalidad/credenciales-graneros` ni bloquea referencias a cuentas/organizaciones equivocadas o suplantables en minúsculas (p. ej. `ghcr.io/graneros-muni/...`).
4. **Evasiones en regex/heurísticas**: espacios en `${{github.repository}}`, variables `$GITHUB_REPOSITORY`, host `GHCR.io`, mayúsculas dentro de `${VAR:-Valor}`, `${GITHUB_ENV}` con llaves y jobs de despliegue que no mencionen `municipal` ni `RUTA_DESPLIEGUE`.

---

### 4. Hallazgos

#### Bloqueantes

1. **Imagen de producción apuntando a paquete no verificado con `pull_policy: always`** — `docker-compose.prod.yml:15-16,44-45` ([pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L10-L11), [pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L19-L20))
   - No hay evidencia de que `ghcr.io/graneros-municipalidad/credenciales-graneros:latest` exista, pertenezca a `Graneros-Municipalidad` ni sea descargable por el VPS (la única consulta registrada dio `404` sin `read:packages` y ningún workflow del repo la construye). Con `pull_policy: always`, un despliegue sin `APP_IMAGE` fallará aunque exista copia local re-etiquetada. Debe verificarse existencia, propiedad y permiso de pull antes de integrar el cambio (no depender solo de un aviso manual en el cuerpo del PR).
2. **Falsos verdes por ausencia de guardias contra `glob()` vacío** — `tests/Unit/ImagenOrganizacionTest.php:38,49,69,87,123,148` ([pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L66), [pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L77), [pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L97), [pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L115), [pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L151), [pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L176))
   - Ninguno de los tests que inspeccionan workflows comprueba `not->toBeEmpty()` sobre `.github/workflows/*.yml` ni sobre `imagenOrgJobs()`. El caso de mayúsculas tampoco valida que `docker-compose*.yml` no esté vacío, y el caso 3 no exige explícitamente que `docker-compose.prod.yml` esté entre los archivos leídos.
3. **Test de runner Xeon/Dependabot da falso verde ante la regresión real** — `tests/Unit/ImagenOrganizacionTest.php:145-157` ([pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L173-L185))
   - Buscar `runs-on:` y `dependabot[bot]` en la misma línea ([pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L178)) deja pasar en verde `runs-on: self-hosted` o `runs-on: [self-hosted, xeon]` (que enviarían Dependabot y otros PRs al Xeon) y también omite bloques `runs-on:` multilínea. Debe verificarse la propiedad real sobre el YAML parseado (p. ej. no permitir runners propios en workflows de PR o exigir `ubuntu-latest`) o eliminar este test engañoso si ya lo cubre otro test más estricto.
4. **Candado de organización basado en lista negra, no en lista blanca** — `tests/Unit/ImagenOrganizacionTest.php:66-82` ([pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L94-L110))
   - El test solo rechaza `ghcr.io/muni-graneros/...` ([pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L100)). No valida que `docker-compose.prod.yml` use `ghcr.io/graneros-municipalidad/credenciales-graneros` ni impide referencias a un dueño equivocado o suplantable en `ghcr.io/<otro-dueno>/...`. Conviene invertir el criterio a lista blanca (`ghcr.io/graneros-municipalidad/...` más la excepción explícita `ghcr.io/muni-graneros/muni-php-runtime`) y asertar la imagen esperada en `docker-compose.prod.yml`.

#### No bloqueantes

1. **Extensiones y archivos omitidos por los globs** — `tests/Unit/ImagenOrganizacionTest.php:16,27,49,68` ([pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L44), [pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L55), [pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L77), [pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L96)): solo se leen `*.yml` y `docker-compose*.yml`; quedarían fuera `.github/workflows/*.yaml`, `compose.yml`/`compose.yaml`, `docker-compose*.yaml` y `Dockerfile`.
2. **Evasiones en regex de `github.repository` y mayúsculas**:
   - `tests/Unit/ImagenOrganizacionTest.php:39` ([pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L67)): `str_contains` literal omite `${{github.repository}}` (sin espacio), múltiples espacios y `$GITHUB_REPOSITORY` / `${GITHUB_REPOSITORY_OWNER}` en shell.
   - `tests/Unit/ImagenOrganizacionTest.php:52,55` ([pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L80), [pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L83)): `/ghcr\.io\/\S+/` no captura `GHCR.io/...` (sensible a mayúsculas), y `preg_replace('/\$\{[^}]*\}?/', ...)` elimina valores por defecto con mayúsculas como `ghcr.io/${ORG:-Graneros-Municipalidad}/app`.
3. **Fragilidad en candados futuros (`IMAGEN` y `environment: produccion`)**:
   - `tests/Unit/ImagenOrganizacionTest.php:94-99` ([pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L122-L127)): no inspecciona `$paso['env']` ni `$job['env']`, no reconoce `${GITHUB_ENV}` con llaves ni heredocs, y `str_contains($m[1], ',,}')` acepta normalización parcial.
   - `tests/Unit/ImagenOrganizacionTest.php:126-127` ([pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L154-L155)): un job de despliegue futuro en `ubuntu-latest` o `self-hosted` sin las cadenas `municipal` ni `RUTA_DESPLIEGUE` no queda cubierto; además, `implode(' ', $runsOn)` falla si `runs-on` es un objeto con `labels: [...]`.
4. **Endurecimiento preexistente fuera de alcance** — `docker-compose.prod.yml:15-17,44-46` ([pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L10-L12), [pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L19-L21)) y `tests/Unit/ImagenOrganizacionTest.php:75` ([pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff#L103)): etiqueta `:latest` sin digest, ejecución como `root` y mantenimiento de la imagen base `muni-php-runtime` bajo la cuenta de usuario `muni-graneros`.

---

### 5. Qué no se puede comprobar con los archivos disponibles

Al disponer solo de [plan.md](file:///home/cesar/.cache/agy2.IF2vru/plan.md) y [pr.diff](file:///home/cesar/.cache/agy2.IF2vru/pr.diff) (sin el repositorio completo ni acceso a GitHub/GHCR/VPS), **no se pudo comprobar**:
- La existencia real, propiedad organizacional, digest y permisos de lectura desde el VPS del paquete `ghcr.io/graneros-municipalidad/credenciales-graneros:latest` en GHCR.
- El resto de `docker-compose.prod.yml` (posibles otros servicios aparte de los dos hunks), `docker-compose.yml`, `Dockerfile`, scripts y documentación para confirmar que no quedan otras referencias a `muni-graneros/credenciales-graneros`.
- El contenido real de `.github/workflows/*.yml` y de `tests/Unit/CiSinXeonTest.php` (runners efectivos, secretos, permisos `GITHUB_TOKEN`, ausencia de jobs de despliegue).
- La configuración en GitHub del entorno `produccion` (revisores requeridos, restricciones de rama) y las reglas de protección de `develop` y `main`.
- La presencia de `symfony/yaml` en `composer.lock`, la configuración de `tests/Pest.php` y PHPStan nivel 8, los resultados reales de CI (Pint, Pest, PHPStan) y el texto efectivo del PR en GitHub.
- El historial Git de la rama (base `1cdd855`, `cherry-pick -x e8dc60a`, estado de la rama anterior).

VEREDICTO: CAMBIOS
--- rc=0
