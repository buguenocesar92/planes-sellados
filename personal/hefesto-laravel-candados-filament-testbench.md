# hefesto-laravel-candados — filament-testbench (2026-11-21)

- Rama `bugfix/claude-filament-testbench` (4c1219c), PR #8 → main. APROBADO por gemini-4-argon-high, salida 0.
- Causa: el descubrimiento de Testbench lee el `vendor` del esqueleto, que falta tras un `composer install` limpio, así que Filament no se registraba. No es un cambio de versión: el lock viejo da los mismos 11 fallos.
- Arreglo: `tests/TestCase.php` arma el manifiesto desde el vendor del paquete. Solo cambian pruebas y CHANGELOG, sin `src/`, así que no corresponde etiqueta v0.1.2.
- Verificación: rojo 11 failed → verde 159 passed (estado limpio y sucio), pint OK, PHPStan src OK, escáneres 0.
- Revisión: ~/.local/state/minimax-arquitecto/hefesto-laravel-candados-filament-testbench-b98abd475358/filament-testbench/revision-1.md
