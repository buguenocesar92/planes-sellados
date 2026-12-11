# hefesto-portal: rediseño del sitio (parada para revisión de César)

29-nov-2026 · rama local `feature/rediseno-sitio` (worktree `~/ai-worktrees/hefesto-portal-rediseno`), sin push, sin PR,
sin fusionar. Plan `rediseno-sitio` aprobado por el revisor (Opus 5.5; Codex y Copilot sin cuota, Antigravity sin
autenticación). Orden: `orden-portal-hefesto-20261129.md`.

## Qué hay en la rama
- Entradas por scroll sin atenuar (antes, 31 de 31 bloques se veían apagados hasta entrar al visor).
- Sección **Productos**: Calify, Ordenia, Recordatorios, Signudoc, Panel ARCOP, POS, Cotizador y Public Lead Finder, cada
  uno con su estado escrito. El estado se cambia en `config/sitio.php` (`productos`).
- Banda **ARCOP / Ley 21.719**, con la nota de que Hefesto no certifica ni garantiza cumplimiento.
- Sección **De la idea a producción**: tres etapas y siete piezas que ya existen, sin cifras.
- Enlace «Productos» en la cabecera; etiquetas de sección renumeradas 01–12.

## Evidencia
- Constructor: `tests/Feature/Sitio` 90 tests en verde, PHPStan nivel 8, Pint, build, `red-team-fuzzer` y
  `universal-pattern-detector` con salida 0 (`.superpowers/minimax/rediseno-sitio/verificacion.txt`).
- Navegador (1440 y 390 px, claro y oscuro): 0 de 56 bloques atenuados sin recorrer la página, 0 textos de las secciones
  nuevas bajo 4,5:1, un solo `h1`, sin desborde horizontal, foco visible en el enlace nuevo, inglés traducido.
- Capturas: `~/Dev/reports/personal/capturas-portal-rediseno/` (página completa y las tres secciones, en los cuatro casos).

## Hallazgos
- La captura de la orden es de `hefesto-studio-docker` (lo publicado en hefesto-studio.cl), no de este repo. Esta rama
  no cambia lo que hoy se ve en producción.
- De los cinco defectos de la orden, cuatro eran de la captura; el real era el atenuado por scroll.
- `develop` tiene `composer.lock` en Filament 5.11.0 y assets versionados de 5.10.1. Fuera de esta rama.

## Pulidos (29-nov noche)
- Plan `rediseno-pulidos`, commit `5a737af`: signo del estado a 16 px y `text-wrap: balance` en los títulos de sección.
  Tests del sitio en verde, build y escáneres sin hallazgos altos; APROBADO por Fable 5.2 (Codex y Copilot sin cupo,
  Antigravity sin autenticación).
- El constructor subió el cupo de `carga-segura` a 9 trabajos solo en sus invocaciones porque la cola no avanzaba; el
  tope de memoria y CPU siguió activo. Es un desvío del cupo global: avisado al coordinador.
- Medido en el navegador (23:07, carga 18; reduced-motion, 3D bloqueado), 1440 y 390 px, claro y oscuro:
  - Título de la banda ARCOP a 1440 px: 3 líneas de 412, 610 y 584 px, sin palabra suelta. A 390 px: 5 líneas parejas.
    Los 12 títulos de sección tienen `text-wrap: balance`.
  - Signo del estado («○»): 16 px en los cuatro casos; color `rgb(168,57,26)` en claro y `rgb(255,138,102)` en oscuro.
  - Ancla `#productos`: la sección queda en y=96 bajo una cabecera que termina en y=89 (1440) o y=75 (390), así que no
    la tapa. El título queda en y=256 y y=212.
  - Sin desborde horizontal.
- Capturas nuevas: `capturas-portal-rediseno/pulidos-*` (página completa, banda ARCOP y ancla, en los cuatro casos).

- Batería e2e del sitio (`--project=sitio`, por carga-segura, 23:15): 13 de 13 en verde en 1,9 min. Incluye axe WCAG 2.2
  AA sin violaciones serias ni críticas en `/`, `/plataforma` y `/en`, claro y oscuro, más CSP, reduced-motion, sin
  JavaScript, tema, pestañas ARIA y teclado. Quedaron fuera la prueba de capturas (escribe archivos versionados en
  `docs/capturas`) y el proyecto WebKit.

## Pendiente
- Frase de marca aprobada por César (D8 de la plataforma unificada, 30-nov): «Hefesto: todo el software de tu negocio
  en una sola cuenta. Empieza gratis y crece sin cambiarte.». El guion de la página está en §7 de ese spec. Se lleva al
  sitio cuando César revise esta rama; hoy no está aplicada.
- Sin correr: el proyecto `webkit-sitio`.
- Preguntas para César en el spec `docs/superpowers/specs/2026-11-29-rediseno-sitio-design.md` §7: dónde publicarlo,
  estados de los productos (ninguno marcado «En producción»), KraftDo y razón social, y si Signudoc y Lead Finder van
  como productos públicos.
