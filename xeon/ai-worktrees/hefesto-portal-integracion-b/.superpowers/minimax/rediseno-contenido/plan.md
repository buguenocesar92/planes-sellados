# Plan: las secciones nuevas del sitio también se copian al contenido editable

Repo: `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-rediseno` · rama `feature/rediseno-sitio`.
Sigue a `rediseno-sitio` y `rediseno-pulidos` (aprobados). Spec: `docs/superpowers/specs/2026-11-29-rediseno-sitio-design.md`.

Reglas de trabajo para quien construye:
- Un commit local, mensaje en español con el porqué, **sin ninguna atribución a IA**, con
  `git commit --only -- <rutas>`. No hacer push, PR ni merge.
- No instalar ni actualizar dependencias: `vendor/` y `node_modules/` ya están.
- No leer `.env`. No tocar nada fuera de este worktree (ni la skill del arquitecto ni sus scripts).
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <comando>`; puede tardar en arrancar porque hace fila.
  **No cambies `CARGA_MAX_*` ni ninguna otra variable de carga-segura**: si la cola no avanza, espera.
- No uses `make test` ni `tools/dev/test-aislado.sh`: los tests corren con
  `~/.local/state/portal-rediseno/pest.sh [args de pest]` (Pest en el host con base propia).

## Diagnóstico

La suite completa de la rama da 87 fallas; 85 fallan igual sobre `origin/develop` (registro Postgres ausente en el
host, sin `pdo_pgsql`, etc.: entorno, fuera de alcance). Las dos propias de la rama son
`tests/Feature/ApiPublica/ContenidoTest.php:27` («copia cada texto de lang/{idioma}/sitio.php…», en `es` y `en`):
faltan en `site_contents` todas las claves `productos.*`, `arcop.*` y `camino.*`.

Causa: `database/seeders/SiteContentSeeder.php:24-32` (`PAGINA_POR_SECCION`) asigna página a cada sección de
`lang/{idioma}/sitio.php`; `paginaDe()` (`:62-69`) devuelve `null` para una sección que no está en el mapa, y `run()`
(`:48`) la salta. El rediseño agregó tres secciones a la portada (`productos`, `arcop`, `camino`) y no las sumó al mapa,
así que sus textos no llegan al panel (no se pueden editar) ni a la API pública. Las vistas leen `__('sitio.…')`
directo, por eso el sitio se ve bien igual.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es agregar tres entradas a un mapa constante existente.

## Tarea 1: productos, ARCOP y el camino se copian a la página «portada»

Agregar en `tests/Feature/ApiPublica/ContenidoTest.php`, justo después del test
`asigna cada sección a su página y numera el orden según el archivo` (no dentro de él), este test tal cual:

```php
it('copia las secciones del rediseño a la portada', function (string $idioma): void {
    foreach (['productos.etiqueta', 'arcop.titulo_1', 'camino.etiqueta'] as $clave) {
        expect(contenidoDe($idioma, $clave)->page)->toBe('portada')
            ->and(contenidoDe($idioma, $clave)->body)->toBe(trans("sitio.{$clave}", [], $idioma));
    }
})->with(['es', 'en']);
```

Si `productos.etiqueta` o `camino.etiqueta` no existen como claves de texto en `lang/es/sitio.php`, usar en su lugar la
primera clave de texto de esa sección según `Arr::dot`, y dejarlo dicho en el mensaje del commit.

Rojo (debe fallar antes del cambio):
`bash $S/verificar.sh rediseno-contenido 1 --rojo '~/bin/carga-segura portal-contenido-pest -- ~/.local/state/portal-rediseno/pest.sh tests/Feature/ApiPublica/ContenidoTest.php --filter="secciones del rediseño"'`

Cambio, solo en `database/seeders/SiteContentSeeder.php`: en `PAGINA_POR_SECCION`, en la fila de la portada, agregar
`'productos' => 'portada'`, `'arcop' => 'portada'` y `'camino' => 'portada'`. No cambiar `run()`, `paginaDe()` ni el
orden: la posición sale del orden de `lang/{idioma}/sitio.php`.

Verificación:
`bash $S/verificar.sh rediseno-contenido 1 '~/bin/carga-segura portal-contenido-pest -- ~/.local/state/portal-rediseno/pest.sh tests/Feature/ApiPublica tests/Feature/Sitio'`
→ las dos carpetas en verde (incluidos los dos casos de `copia cada texto…` que hoy fallan).

Verificación final (por `verificar.sh rediseno-contenido final '<comando>'`):
- `~/bin/carga-segura portal-contenido-pest -- ~/.local/state/portal-rediseno/pest.sh tests/Feature/ApiPublica tests/Feature/Sitio` → verde.
- `~/bin/carga-segura portal-contenido-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G database/seeders/SiteContentSeeder.php` → salida 0.
- `./vendor/bin/pint --test database/seeders/SiteContentSeeder.php tests/Feature/ApiPublica/ContenidoTest.php` → salida 0.

## Fuera de alcance

- Las 85 fallas de entorno que también ocurren en `origin/develop`.
- Re-sembrar bases existentes o tocar despliegue: el seeder ya es idempotente y solo agrega lo que falta.
- Cualquier cambio de texto, vista, CSS o ruta. Push, PR, merge y despliegue.

PLAN_LISTO
