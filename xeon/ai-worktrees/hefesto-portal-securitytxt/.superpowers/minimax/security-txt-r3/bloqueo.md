# Bloqueo security-txt-r3 — Tarea 3, paso 4 (verde imposible con el código del plan)

Tareas 1 y 2 en verde y commiteadas (b0dfc02, merge 4a3e8aa). Tarea 3: rojo `2 failed, 22 passed` OK, literales 2b OK,
código del paso 3 aplicado tal cual (sin commitear). El verde falla:

## 1. `withoutMiddleware(SetCacheHeaders::class)` no excluye el middleware del grupo

Pest focal tras el cambio: `Tests: 2 failed, 22 passed (54 assertions)`.

    FAILED  it no deja security.txt en…
    Expecting 'max-age=300, no-store, public…ge=300' not to contain 's-maxage'.
    FAILED  it la ruta de security.txt…
    Expecting 'Illuminate\Http\Middleware\Se…0;etag' not to start with 'Illuminate\Http\Middleware\Se…eaders'.

Causa (laravel/framework v13.46.0, `vendor/laravel/framework/src/Illuminate/Routing/Router.php:828-862`):
`resolveMiddleware` resuelve el alias del grupo a `Illuminate\Http\Middleware\SetCacheHeaders:public;max_age=300;s_maxage=300;etag`
y lo rechaza solo si `in_array($name, $excluded, true)` (string exacto) o si `class_exists($name)` y es subclase de un
excluido. Con parámetros, `class_exists` da false y `in_array` no coincide con la clase pelada → no se excluye.
No hay ningún `explode(':', $name, 2)[0]` en esa versión: la premisa del Diagnóstico («Router.php:877-879 compara
también la clase sin parámetros») es falsa; 877-879 hoy es `sortMiddleware`.

Alternativa que el arquitecto puede evaluar (no aplicada, fuera del plan): excluir el string exacto del grupo,
`->withoutMiddleware('cache.headers:public;max_age=300;s_maxage=300;etag')` (se resuelve al mismo string y
`in_array` coincide), a costa de depender del texto de `bootstrap/app.php:152`; o un middleware propio posterior.

## 2. Pint rechaza el test literal del plan

`./vendor/bin/pint --test … tests/Feature/Sitio/SecurityTxtTest.php` →
`{"tool":"pint","result":"fail","files":[{"path":"tests/Feature/Sitio/SecurityTxtTest.php","fixers":["fully_qualified_strict_types","ordered_imports"]}]}`
El `\Illuminate\Http\Middleware\SetCacheHeaders::class` en línea del segundo test pide un `use` arriba. Según el plan
(«si el que falla es el test literal, bloqueo.md y PARA») no se corrió pint sin `--test`.

Estado del árbol: modificados sin commitear `routes/sitio.php`, `app/Http/Controllers/Sitio/SecurityTxtController.php`,
`tests/Feature/Sitio/SecurityTxtTest.php`, `.ai/rules/sitio-publico.md` (exactamente el paso 1 y 3 de la Tarea 3).
Tarea final no ejecutada.
