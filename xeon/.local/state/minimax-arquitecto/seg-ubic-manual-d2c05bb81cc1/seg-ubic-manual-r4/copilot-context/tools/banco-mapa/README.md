# Banco del mapa de la sala

Mide INP y FPS del mapa (`MapaVivo`) con N móviles, sin backend ni base de datos.

```bash
node --test tools/banco-mapa/medidas.test.mjs          # las medidas, sin navegador
node tools/banco-mapa/medir.mjs --n 25,100,250 --salida /tmp/despues.json
node tools/banco-mapa/medir.mjs --n 100 --salida /tmp/d.json --capturas /tmp/capturas
BANCO_RAIZ=/ruta/a/otro/worktree node tools/banco-mapa/medir.mjs --n 25,100,250 --salida /tmp/antes.json
```

- `medir.mjs` levanta Vite por API y Chromium headless (el de `e2e/node_modules`); las teselas de
  OpenStreetMap se responden con una imagen fija. Sale con 3 si `MemAvailable` ≤ 8 GB.
- `BANCO_RAIZ` elige de qué árbol sale el código medido (`resources/js`, `resources/css`); el banco
  es siempre el de este árbol, así el antes y el después se miden con la misma vara. Ese árbol
  necesita `node_modules` (un enlace simbólico al de este repo basta).
- FPS: marcas de `requestAnimationFrame` durante 10 s con todos los móviles moviéndose cada 1 s
  por el camino real de la sala (búfer de posiciones → `patrulla/posiciones`).
- INP: Event Timing (`durationThreshold: 16`, la mayor duración por `interactionId`) sobre una
  serie fija: pasar el mouse y enfocar con un clic tres marcadores, Enter y Esc, cuatro flechas
  sobre el mapa y un clic en un punto vacío. Una interacción de menos de 16 ms no se informa: si
  ninguna llega al umbral, `inp_ms` vale 16 e `interacciones_medidas` vale 0.
- Cada tamaño se mide **tres veces** y queda la **mediana** (y cada pasada en `pasadas`): en una
  máquina compartida una sola pasada se mueve decenas de milisegundos. `--repeticiones N` lo
  cambia; para comparar antes y después, el mismo número en las dos.
- `--capturas <dir>`: cuatro PNG de `?escena=dotacion` (claro y oscuro, 1440 y 390 px),
  `contraste.json` (contorno del marcador contra el mapa por píxeles; número de la dotación contra
  su fondo por estilo calculado) y `teclado.json` (Tab, Enter, Tab adentro, Esc). Sale con 1 si un
  contorno queda bajo 3:1, un número bajo 4,5:1 o falla un paso del teclado.
- La página sola: `npx vite --config tools/banco-mapa/vite.config.mjs` y abrir
  `?n=100&mover=1`, `?escena=dotacion&tema=oscuro` o `?escena=estados`.

El método de `inp()` y `fps()` es el de `tools/carga/tiempo-real/lib/tablero.js` (PR #305).
