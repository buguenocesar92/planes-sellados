# seguridad-graneros · seg-en-vivo-clave (2026-11-27)

- Rama `bugfix/claude-seg-en-vivo-clave-20261127` (worktree `~/ai-worktrees/seg-en-vivo-clave`), HEAD `8e3691a6`, sin push.
- Base: rama local `feature/claude-seg-a11y-mapa-despacho-20261127` (`13c21219`), que NO está en origin.
- Bug: la lista «En vivo» del mapa operativo quedaba en blanco con dos eventos del mismo segundo y título
  (clave `ts + titulo` repetida en el `x-for`). Reproducido en navegador y con E2E contra `origin/develop` `cb8ee913`.
- Arreglo: `conClave()` en `resources/js/mapa-recarga.js` (firma del evento + número de aparición), aplicada en el
  estado inicial y en cada recarga; la vista usa `:key="evento.clave"`. Orden y tope de 40 sin cambios.
- Commits: `0fc5639a` plan, `f1121835` fix, `8e3691a6` changelog.
- Revisión: `claude-arquitecto.sh revisar` ronda 1, revisor claude (opus), APROBADO, salida 0.
- Constructor: Claude Fable 5.2 headless. Crítica DeepSeek del plan: no disponible (sin cuota).
- Pendiente reportado, sin arreglar: misma clave en `eventosHastaAhora` (mapa-operativo.blade.php:236),
  `ReproduccionDeIncidente.tsx:150`, `MapaDeLaSala.tsx:560`, `MapaVivo.tsx:1026`; `wire:key` ausente en
  `cronologia-de-audio.blade.php` y por índice en `todo-sobre-este-caso.blade.php:45`.
