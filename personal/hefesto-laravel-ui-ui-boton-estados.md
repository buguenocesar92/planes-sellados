# hefesto-laravel-ui: ui-boton-estados (carril 1 de la auditoría, 2026-11-30)

- **Rama / PR:** `feature/claude-ui-boton-estados`, cinco commits (`9cc955f` … `7f0d631`), PR #12 a `develop`. Sin fusionar.
- **Qué corrige (H-01, H-02, H-20):** el texto del botón de peligro bajo el cursor medía 3,76:1 en oscuro (token nuevo
  `--hf-on-danger`, 4,5:1 en las cuatro paletas); el botón no tenía estado deshabilitado ni de carga; un doble clic
  enviaba dos veces.
- **Cómo quedó:** props `disabled`, `loading`, `loading-target`. Con `wire:click` el botón se marca ocupado con
  `aria-disabled`, indicador y un candado de clic de Alpine; no usa `disabled`, así el foco no se pierde. Un
  `type="submit"` no recibe nada automático. El `aria-disabled` que pone la app conserva su variante.
- **Construyó:** constructor alternativo en Sonnet (MiniMax sin saldo toda la noche). **Revisó:** Codex, aprobado en la
  segunda ronda (pidió no confundir `wire:clickaway` con `wire:click`). Antes, una revisión independiente del diff
  completo encontró ocho defectos del diseño del plan (el más grave: la prop `target` se tragaba el `target` HTML),
  corregidos en la Tarea 5.
- **Verificado:** suite completa 1.451 en verde con un test excluido; bancos de navegador en 1440 y 390 px, claro y
  oscuro, dos hojas, teclado y movimiento reducido; banco con Livewire real (doble clic y dos Enter: una petición);
  reja de accesibilidad; PHPStan 8 y Pint; escáneres sin hallazgo alto. Capturas en `build/boton-estados/capturas/`.
- **Deuda que deja a la vista:**
  - `PlantillaDePantallaTest` («salto, recorrido, foco bajo la cabecera») falla en `develop` sin tocar con Firefox 159.
    Excluido de la verificación final. Sin verificar con versiones anteriores de Firefox.
  - En oscuro, el botón «Guardando» (con indicador) queda unos píxeles más alto que sus vecinos en la captura.
  - Durante la carga por Livewire no se anuncia nada a lectores de pantalla más allá de `aria-disabled`.
  - El CI del PR no corre hasta que la instancia personal del runner tenga slot (PR #11).
- **Proceso:** el plan se reselló cuatro veces; la evidencia de las rondas viejas quedó archivada intacta junto a
  `nota-verificacion.md`, que explica cada rojo. Un error del arquitecto (Playwright equivocado en el entorno del
  carril) produjo 23 fallos falsos; corregido y repetido.
- **Pendiente:** `/design-sync` (cambió el botón y hay token nuevo).

## Agregado (2026-11-30): brecha del CI y el test de Firefox

- **El CI no instala navegadores.** `ci.yml` no crea `.venv-a11y`, así que todos los bancos de navegador se saltan en
  el CI y solo corren en local. Por eso `develop` llevaba un test de Firefox en rojo sin que nadie lo viera. La brecha
  se resuelve cuando el PR #11 (runner del Xeon) esté en `develop`.
- **El test de Firefox no es un defecto del componente.** Diagnosticado: en la página `publica` el último Tab saca el
  foco del documento y el script asumía que un Shift+Tab lo devolvía a la última parada; en Firefox 159 sin ventana ya
  no ocurre. Con el foco puesto de forma explícita, el script pasa completo en Chromium y Firefox. Va como carril
  aparte: `plantilla-firefox-vuelta`, rama `bugfix/claude-plantilla-firefox-ida-vuelta`.
