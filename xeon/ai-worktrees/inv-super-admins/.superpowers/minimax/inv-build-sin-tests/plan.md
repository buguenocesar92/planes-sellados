# Plan: el build de producción no empaqueta los tests de páginas

## Diagnóstico

El primer `construir` de main (run 47309299949, commit 53570ac) falló en `Dockerfile:149` (`RUN npm run build`):

```
Error: [vite]: Rolldown failed to resolve import "@testing-library/react" from "/app/resources/js/terreno/pages/Terreno/Escaner.test.tsx".
```

- `resources/js/terreno/app.tsx:30` y `resources/js/consola/app.tsx:22` resuelven las páginas con `import.meta.glob<ModuloDePagina>('./pages/**/*.tsx')`. El patrón incluye `pages/Terreno/Escaner.test.tsx` y `consola/pages/Eventos.test.tsx`, así que Vite los empaqueta como trozos de producción (en el log aparece `Checklist.test-*.js`).
- La imagen instala con `npm ci --omit=dev --ignore-scripts` (`Dockerfile:128`): `@testing-library/react` es devDependency y no está, por eso Rolldown falla. En el job de CI «TypeScript + Vitest + build» sí están las devDeps y el error no aparece.
- Además de romper la imagen, publicar tests como trozos servibles es código muerto en producción.

## Patrones de diseño (Refactoring Guru)

No amerita patrón: es un filtro de rutas en una llamada existente de Vite. Agregar una abstracción sería *patternitis*.

## Tarea 1

Archivos:
- `resources/js/terreno/app.tsx`
- `resources/js/consola/app.tsx`
- `tests/Feature/BuildDeProduccionSinTestsTest.php` (nuevo)

Cambio exacto en las DOS entradas: el glob pasa a excluir los tests de páginas, con un comentario de una o dos líneas que diga por qué (la imagen instala sin devDependencies):

```ts
const paginas = import.meta.glob<ModuloDePagina>(['./pages/**/*.tsx', '!./pages/**/*.test.tsx']);
```

Test de aceptación completo (escribirlo primero, debe fallar antes del cambio):

```php
<?php

declare(strict_types=1);

/*
 * La imagen de producción instala con `npm ci --omit=dev`: un test de página
 * empaquetado arrastra imports de devDependencies (@testing-library/react) y
 * rompe `npm run build` dentro del Dockerfile (run 47309299949). Los globs de
 * páginas de cada entrada Inertia tienen que dejar fuera los *.test.tsx.
 */

dataset('entradas inertia', [
    'terreno' => ['resources/js/terreno/app.tsx'],
    'consola' => ['resources/js/consola/app.tsx'],
]);

it('el glob de páginas excluye los tests', function (string $entrada): void {
    $codigo = file_get_contents(base_path($entrada));

    expect($codigo)->not->toBeFalse();
    expect(preg_match_all('/import\.meta\.glob<[^>]+>\(([^;]+)\);/', $codigo, $globs))->toBeGreaterThan(0);

    foreach ($globs[1] as $argumentos) {
        if (str_contains($argumentos, './pages/')) {
            expect($argumentos)->toContain("'!./pages/**/*.test.tsx'");
        }
    }
})->with('entradas inertia');

it('hay tests dentro de pages, así que la exclusión no es decorativa', function (): void {
    $tests = array_merge(
        glob(base_path('resources/js/terreno/pages/**/*.test.tsx')) ?: [],
        glob(base_path('resources/js/consola/pages/*.test.tsx')) ?: [],
    );

    expect($tests)->not->toBeEmpty();
});
```

Comando de verificación (rojo antes del cambio, verde después):

```
~/bin/carga-segura inv-build -- /home/cesar/ai-worktrees/.herramientas/inv-build-pest.sh tests/Feature/BuildDeProduccionSinTestsTest.php
```

Salida esperada en verde: `3 passed`.

Criterios de aceptación:
- Los dos globs excluyen `!./pages/**/*.test.tsx`; nada más cambia en esos archivos salvo el comentario.
- El test nuevo pasa; ningún test existente se rompe.
- Sin `eager: true` (se conserva la carga perezosa).

## Cierre

```
~/bin/carga-segura inv-build -- bash -c "./vendor/bin/pint --test tests/Feature/BuildDeProduccionSinTestsTest.php && ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress"
```

## Fuera de alcance

- Cambiar `Dockerfile`, `vite.config.*`, `package.json` o mover tests de carpeta.
- Otros globs fuera de `pages/`.
- No usar Docker; no subir CARGA_MAX; `verificacion.txt` es de solo anexar.

## Crítica del plan

Sellado con ARQ_CRITICA_PLAN=0: agy (Gemini) sin sesión el 4-dic; excepción autorizada por CEREBRO. La revisión la cubren Codex (revisar) y Opus (confirmar).

PLAN_LISTO
