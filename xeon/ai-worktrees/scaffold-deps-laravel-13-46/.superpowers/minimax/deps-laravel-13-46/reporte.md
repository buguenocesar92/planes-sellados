# Reporte — deps-laravel-13-46

Commit: `80a4e080` (`composer.json` + `composer.lock`).

## Variante de `composer update`
- (a) sin `-w`: falló con «Your requirements could not be resolved» (guzzle 8.6.4+ exige `guzzlehttp/psr7 ^3.6.1`, fijado en 3.6.0).
- (b) con `-w`: **funcionó** (24 actualizaciones, 0 instalaciones, 0 bajas). (c) no se usó.

## Paquetes cuya versión cambió (base `HEAD~1`)
| Paquete | Antes | Después |
|---|---|---|
| guzzlehttp/guzzle | 8.6.2 | 8.7.0 |
| guzzlehttp/psr7 | 3.6.0 | 3.6.1 |
| laravel/framework | 13.45.0 | 13.46.0 |
| laravel/prompts | 0.3.28 | 0.3.29 |
| symfony/console | 8.2.0 | 8.2.1 |
| symfony/css-selector | 8.2.0 | 8.2.1 |
| symfony/error-handler | 8.2.0 | 8.2.1 |
| symfony/event-dispatcher | 8.2.0 | 8.2.1 |
| symfony/finder | 8.2.0 | 8.2.1 |
| symfony/http-foundation | 8.2.0 | 8.2.1 |
| symfony/http-kernel | 8.2.0 | 8.2.1 |
| symfony/mailer | 8.2.0 | 8.2.1 |
| symfony/mime | 8.2.0 | 8.2.1 |
| symfony/polyfill-deepclone | 1.43.2 | 1.44.1 |
| symfony/polyfill-intl-grapheme | 1.43.3 | 1.44.1 |
| symfony/polyfill-mbstring | 1.43.3 | 1.44.1 |
| symfony/polyfill-php86 | 1.43.0 | 1.44.1 |
| symfony/process | 8.2.0 | 8.2.1 |
| symfony/routing | 8.2.0 | 8.2.1 |
| symfony/string | 8.2.0 | 8.2.1 |
| symfony/translation | 8.2.0 | 8.2.1 |
| symfony/uid | 8.2.0 | 8.2.1 |
| symfony/var-dumper | 8.2.0 | 8.2.1 |
| webmozart/assert | 2.5.1 | 2.6.0 |

Sin cambios de versión mayor, sin paquetes nuevos ni quitados; filament, livewire y `hefesto/*` intactos (4.4 y 4.8 en verde).

## Verificaciones
Tarea 1: rojo `composer audit` exit=1 → verde exit=0; 4.1–4.8 exit=0. Final 1–5 exit=0
(`red-team-fuzzer`: 0 ALTO/0 MEDIO; `universal-pattern-detector`: 0 archivos de código, no prueba nada sobre este diff).

## Pendientes
- `laravel/mcp` v0.9.4 (dev): 3 avisos, el arreglo exige `>=1.2.1` (cambio mayor). PR aparte.
- `CLAUDE.md` cita `laravel/framework v13.42.0` en la tabla de versiones: desactualizado.
- Aceptación en CI (job «Pint + PHPStan + audit» y suite) la verifica el arquitecto tras el push.
