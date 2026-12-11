# hefesto-app-panel-operacion-cliente — cierre (6-dic-2026) — PUBLICADO, CI EN VERDE, LARAVEL 13

Repo: Hefesto-spa/hefesto-app-panel-operacion-cliente
Estado inicial: rama feature/cierre-ci con PR #1 abierto y CI en rojo («Composer could not find a composer.json
file»; TS1005 en server/api/panel/[...ruta].ts). 27 cambios del carril anterior SIN COMMITEAR (se descartaron
fallos-conocidos.txt, comparar-fallos.php y suite-api.sh). Laravel 12.75.0.
Qué hice: reproduje la suite con PostgreSQL 18.6 efímero y rol sin SUPERUSER/BYPASSRLS (38 pruebas, 22 errores,
5 fallos), arreglé todas las causas, subí a Laravel 13, corregí el typecheck web y dejé la CI con el patrón de optica
+ ext-redis.
PR: #1 https://github.com/Hefesto-spa/hefesto-app-panel-operacion-cliente/pull/1   Merge develop: 3991ae62
Release: #2 https://github.com/Hefesto-spa/hefesto-app-panel-operacion-cliente/pull/2   Release main: f8042f82
CI: verde en el PR y en la release (API PHPUnit ✓, Nuxt typecheck ✓, Gitleaks ✓, CodeQL ✓). Suite: 38/38.
Producción: no despliega desde GitHub (solo ci.yml). La imagen deploy/Dockerfile.api se construye a mano.

## Laravel 12 → 13: HECHO
laravel/framework ^13.37 (13.45.0), phpunit ^13.4 (13.5.1), collision ^8.9; `composer update -W` sin conflictos.
Único cambio de código: @dataProvider de docblock → atributo (PHPUnit 13). 38/38 en 12 y en 13: no rompió nada.

## Redis: DECLARADO
El código SÍ usa Redis: la caché `panel` (config/cache.php) y la imagen de producción instalan ext-redis por pecl.
La CI declara `redis` en setup-php. Las pruebas no dependen de un Redis: PANEL_CACHE_DRIVER=array en phpunit.xml.
Nota: config/redis.php es código muerto (Laravel lee `database.redis`, que no existe → cliente phpredis por
omisión) y predis/predis no se usa. No se tocó: elegir phpredis o predis es decisión de infraestructura.

## Clasificación (27 pruebas en rojo)
(a) Defectos reales del código:
- En una petición HTTP nadie fijaba app.tenant_id: con el rol de producción la RLS devolvía cero filas en TODO el
  panel. AutenticarConToken corre la petición dentro de ContextoTenant::ejecutarAislado(). (ResolverTenant es
  global y corre antes del token, sin usuario.)
- ContextoTenant::actual() ignoraba ejecutarAislado(): alcance global sin tenant y clave de caché «sin-tenant»
  compartida entre empresas.
- LectorPrometheus descartaba toda serie con etiquetas (offset mal sumado).
- ConsultaCacheada: diffInSeconds con signo (Carbon 3), así que nunca marcaba datos viejos; además la marca de
  tiempo perdía los microsegundos.
- Esqueleto: providers => [] (no arrancaba), ruta /sitios, `serve` registraba PUT /storage/{path}.
(b) Pruebas mal construidas: sitio creado sin tenant (21 fallos); prueba de caché escribiendo en el store Redis
  de producción; NoExponeDatosSensiblesTest comparaba subcadenas y contradecía a SoloLecturaTest; directorio y
  suite AISlamiento → Aislamiento.
(c) Decisiones de negocio: ninguna.

## Qué quedó a medias
- Nada de la suite. Pendiente de decisión de infraestructura: config/redis.php y predis/predis muertos.
- El último commit de código se titula «tres defectos» y lista cuatro (está publicado; no se reescribe historia).
