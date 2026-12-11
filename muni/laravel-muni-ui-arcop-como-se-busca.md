# laravel-muni-ui · arcop-como-se-busca (29-nov)

Aprobado por Fable 5.2 (ronda 2). Rama local `bugfix/claude-arcop-como-se-busca-20261129`, tres commits (dbe46af, 9461e5c, 6210fd9), versión 0.23.1. Sin push.

- `SolicitudResource` ya no da 500 con un buscador que no declara `comoSeBusca()`: usa `DescribeComoSeBusca` (shared 1.27), en transición un método público sin interfaz, y si no el texto por defecto.
- Baseline de PHPStan borrado (era su única entrada); nivel 8 sin errores.
- 12 casos nuevos; probado también contra shared 1.26. Pest completo 1573 passed.
- Bloqueante para integrar: `require-dev` pide `^1.27`, que no resuelve hasta que César ponga el tag `v1.27.0` en laravel-muni-shared (rama `bugfix/claude-arcop-como-se-busca-20261129`, commits 8093b3b y 12d193b). Tras el tag: push de ambas ramas y repetir `composer install` limpio.
