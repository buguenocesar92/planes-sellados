# Evaluación PHP 8.6 en Hefesto (2026-11-28)

Esto es solo una evaluación. La rama es local y no hay push, PR ni imágenes publicadas.
Fuentes: `php86-investigacion-hefesto.md` y `php86-prueba-hefesto.md`.

## Recomendación: **todavía no**. Va mejor que municipal: revisar a fines de diciembre

La suite del scaffold da el mismo resultado en 8.6.0 que en 8.5.13: 1431 y 1429 pasan, con los mismos 7
fallos (probablemente del montaje de la prueba). No hubo deprecaciones nuevas y PHPStan sale limpio. Lo que
bloquea son las extensiones y el framework:

| Bloqueo | Qué lo destraba |
|---|---|
| phpredis solo compila con 6.4.0RC1; `install-php-extensions` falla | phpredis 6.4.0 estable |
| pcov solo compila desde master, sin release | release de pcov con soporte para 8.6 |
| Laravel 13.30.1; el parche para 8.6 llegó en 13.44.1 | subir el scaffold a ≥ 13.44.1 (se puede hacer ya, en 8.5) |
| `phpstan_turbo` está compilado para 8.5 y no carga en 8.6 | recompilarlo para 8.6 (PHPStan corre igual sin él) |
| Octane, Horizon y Livewire 4 no tienen 8.6 en su CI | que lo agreguen |

## Límites de la prueba

- `composer install` dentro del contenedor dio 404 en los paquetes privados `hefesto/*` por falta de token. Se
  usó el vendor del host, así que la resolución de dependencias bajo 8.6 quedó sin probar.
- No se levantó la app con tráfico real.

## Orden, cuando se destrabe

1. Subir hefesto-scaffold a Laravel ≥ 13.44.1 en PHP 8.5.
2. `hefesto-scaffold/docker/base/php-runtime` con mbstring explícito, phpredis estable y pcov estable.
3. Apps generadas, empezando por las que no usan Octane.

## Estado

- Rama local `feature/evaluar-php86` (8759a9d) en `~/ai-worktrees/php86-hefesto-runtime`.
- Constructor MiniMax, revisión Gemini y confirmación de Claude.
- Imágenes locales `php86-eval/hefesto-runtime:local` y `php85-eval/hefesto-runtime:local`, que se pueden
  borrar.
- El repo `hefesto-php-runtime` no existe: la base vive en el scaffold.
