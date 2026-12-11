# Reporte de construcción — deps (PR #143)

Rama `bugfix/claude-deps-20261128`, base `584eae4`. Solo local: sin push, PR ni CI.

## Commits
- `bd02f9f` — `composer.lock` (67 cambios, 0 saltos mayores). `composer.json` no cambia: la única restricción
  que movía el PR era la de filament-shield, que está excluida.
- `d4a0142` — assets de Filament 5.12.0 en `public/` (32 archivos).

## Versiones
- Los 43 paquetes del PR que se integran quedan en la versión del PR o superior, sin cambiar de major.
- Fijos: filament-shield 4.2.0, laravel-permission 7.4.2.
- Por encima del PR: laravel/framework 13.44.1, octane 2.26.0, livewire 4.4.10, muni-shared 1.26.0,
  muni-ui 0.22.4, rector 2.9.2.
- Arrastrados: varios componentes de Symfony pasan a 8.2.0; entra symfony/polyfill-deepclone y sale
  symfony/polyfill-uuid.
- `composer check-platform-reqs --lock` en la imagen PHP 8.5: sin incumplimientos.

## Verificación (`verificacion.txt`, 10 bloques con exit=0)
- Tarea 1 (1–6) y finales (1–4) en verde.
- Unit: 26 failed, 13 skipped, 133 passed; sin fallos nuevos frente a la línea base.
- Auditoría: 0 avisos.
- red-team-fuzzer: 0 ALTO, 0 MEDIO.
- universal-pattern-detector: 0 ALTO, 22 MEDIO, 36 BAJO. Todos los MEDIO y los BAJO impresos (28) están en
  `public/js` (assets minificados de Filament); 8 BAJO no se imprimieron.

## Sin cubrir
- semgrep no analizó completos algunos JS minificados de `public/js/filament` (Timeout / PartialParsing).
  La salida dice 7 archivos; los avisos de dos corridas nombran 8 en total (varía `file-upload.js`).
- Suite Feature, pruebas con MariaDB y panel en navegador: no se corrieron (fuera de alcance; las corre el CI).
  muni-shared 1.24 → 1.26 toca el SSO en potencia: mirar esos tests en el CI.
