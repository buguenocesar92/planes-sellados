# control-acceso-graneros: laravel-muni-ui 0.21.0 → 0.22.2 (23-nov-2026)

- PR a develop: https://github.com/muni-graneros/control-acceso-graneros/pull/169 (rama `chore/claude-muni-ui-0222-20261123`, commit `00efbce`). Sin release ni deploy: el release a main va mañana, después de los releases de MFA de dev-23.
- Cambios:
  - `composer.json` pasa a `^0.22`.
  - `composer.lock` lo calculó Composer 2.11 (imagen `composer:2.11`) y solo mueve laravel-muni-ui, ref 704b861.
  - Se republicó `public/vendor/muni-ui/filament.css`.
  - Test `tests/Unit/MuniUiVersion0222Test.php`.
  - CHANGELOG.
- La etiqueta v0.21.0 del paquete apunta al código de 0.19, así que de hecho llegan 0.20.0 a 0.22.2.
- Lo que no aplica acá:
  - El sistema no registra `MuniPanel` ni carga `vendor/muni-ui/filament.css`, así que el foco de la barra lateral de 0.22.2 no llega al panel. El panel usa su tema propio. Registrar MuniPanel queda como decisión aparte para César.
  - Sin componentes `<x-muni::*>`: el nonce CSP y `segmented` no aplican.
  - Filament 5.11.3 cumple el `conflict` de 0.22.0.
- Verificación (`verificacion.txt` del carril):
  - Suite completa con exit 0: 197 pasan y 1 omitido. La primera corrida falló en `PoliticaDeContenidoTest` (websocket) por entorno: el worktree no tiene `.env` y faltaban las `REVERB_*`.
  - PHPStan, Pint, `npm run build`, alcance, red-team-fuzzer y universal-pattern-detector, todos con exit 0.
- Revisión: APROBADO en la ronda 2, por Claude. Gemini y Copilot no tenían cuota. La ronda 1 dio CAMBIOS en las compuertas mecánicas: la suite en rojo por entorno, y el fuzzer marcó el script de alcance del plan, que se reescribió con cadenas literales.
- Pendiente: CI en el Xeon y merge a develop por el tren.
