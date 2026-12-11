# seguridad-graneros — seg-claves-listas (2026-11-27)

Rama `bugfix/claude-seg-claves-listas-20261127` (local, sin push), desde `bugfix/claude-seg-en-vivo-clave-20261127` (`8e3691a6`). HEAD `2467f800`.

Mismo defecto de la lista «En vivo» (clave de lista no única o posicional) corregido en: «Qué pasó en el turno» del panel,
bitácora de «Reproducir un incidente», recorrido y «Últimas 12 horas» de la sala, marcadores de hito de `MapaVivo`,
«Cronología de audio» y «Todo sobre este caso».

- Reproducido antes: panel con 0 filas de 7; consola con 4 marcadores de 6; bitácora con 6 filas para 5 hitos.
- Commits: `19108b63` tests, `677fa0ff` panel, `5088651c` consola, `7ed457f4` widgets, `2467f800` CHANGELOG (plan `fa112856`).
- Verificación final con salida 0: node --test, Vitest (75 archivos, 739 tests), tsc, typecheck e2e, Playwright (14/14),
  Pest del área + DocumentacionAlDiaTest, PHPStan nivel 8, red-team-fuzzer, universal-pattern-detector.
  Vitest y el E2E fallaron una vez por máquina saturada y pasaron al repetirlos sin cambios.
- Revisión: `claude-arquitecto.sh revisar` ronda 1, Opus, VEREDICTO: APROBADO (salida 0). Sin crítica de DeepSeek (sin saldo).
- Navegador (1440 y 390 px, claro y oscuro): panel 7 filas, también durante la reproducción; consola 7 filas y 6 marcadores;
  teclado conserva el foco. Los widgets se comprobaron por Pest; «Cronología de audio» no se abrió en navegador.
- Constructor: Fable 5.2 headless, una ronda.
