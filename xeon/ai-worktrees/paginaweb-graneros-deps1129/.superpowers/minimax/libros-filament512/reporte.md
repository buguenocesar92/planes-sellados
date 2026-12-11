# Reporte libros-filament512

Commit: 3c0abf2 «fix(libros): el panel vuelve a guardar libros con Filament 5.12.1» (2 archivos, `->integer()` + 1 test nuevo).

Verde: rojo 1 (data.paginas / cadena de caracteres), LibrosPanelTest (exit 0, 6 con aviso `!` de file_get_contents), PHPStan, alcance, commit, Pint, estado final, red-team-fuzzer, universal-pattern-detector.

Desviación: PHPStan por ci-php.sh falla al arrancar («APP_URL tiene que ser https», sin APP_ENV; CI usa APP_ENV=testing). Se corrió con `ci-php.sh env APP_ENV=testing APP_URL=http://localhost:8011 ./vendor/bin/phpstan …` -> [OK] No errors.

PENDIENTE / ROJO: suite completa final = exit 1: 95 failed, 188 passed, 3 skipped (2163 warnings), 418 s.
Fallos en páginas del sitio (BarraSuperiorDelSitioTest, FrontPublicoRenderTest «500 is less than 500», etc.), NO en LibrosPanelTest.
Aislado, BarraSuperiorDelSitioTest falla igual (assertSee del subtítulo del enlace; view:clear no lo arregla).
Ajeno al carril; no se tocó código. El log muestra en la suite: $pdf_url indefinida en guia-servicios, yt_thumb() indefinida, vista sitio.dom no encontrada.
Posible causa de entorno local (sin .env, imagen ci-php85); no comparado contra BASE (prohibido checkout/stash). Lo decide el arquitecto.
