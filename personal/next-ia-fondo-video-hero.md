# Next-IA · fondo de vídeo del hero

**Repo:** `~/Dev/personal/next-ia` (Hefesto) · **Rama:** `feature/minimax-landing-visual`
**Fecha:** 2026-12-10 · **Carril:** sesión `dev-59` (MiniMax)

## Qué se pidió

Un vídeo de fondo para la portada (hero) de la landing de Next-IA, «super
impresionante», dejado **fijado** como fondo, con **autoplay** y **animación**.

## Qué había

`astro-front/public/video/hero-loop.mp4` era un borro naranja de 1280×720 y
8 s: una mancha gaussiana sin estructura, con la que el hero se veía plano.
El repositorio ya tenía la infraestructura (el `<video>` en `Hero.astro`, el
generador `scripts/generar-video.py`, el velo, la pausa y el test de
contraste), pero el asset era de relleno.

## Qué se hizo

### 1. El generador (`astro-front/scripts/generar-video.py`)

Reescrito para dibujar una escena, con ruido de valor **periódico** (período 1
en `u = x + t`), deformación de dominio y fBm:

- nebulosa de datos en cian en el tercio superior;
- tres **cintas de aurora** con núcleo plano, filo de luz en el borde superior
  y estriación vertical (crestas del ruido a lo largo de `u`);
- filamentos finos (crestas `1 - |2n - 1|` elevadas a la 12);
- dos capas de estrellas con centelleo;
- dos focos naranjas de energía (el token de acento de la marca).

La luz vive en la **mitad derecha**, que es donde no hay texto: el titular y el
párrafo ocupan la columna izquierda y ahí el fondo se queda oscuro.

**El loop no tiene costura**: todo lo que se anima es función de `t` con
período 1, y el ruido envuelve en `u`, así que el fotograma 360 enlaza con el
primero. El grano es estático a propósito: si derivara, el loop brillaría en
el empalme.

Salida: `hero-loop.mp4` (H.264 yuv420p, `+faststart`), `hero-loop.webm` (VP9) y
`hero-poster.webp` (el primer fotograma). 1920×1080, 30 fps, 12 s.

### 2. La integración

- La capa del fondo pasa a **`fixed`**: el fondo queda clavado a la ventana y
  no se va con el scroll.
- `data-fondo-video` + `@keyframes hf-deriva-fondo` en `global.css`: deriva
  lenta (escala y desplazamiento) sobre el vídeo. Se apaga con
  `prefers-reduced-motion: reduce`, igual que la reproducción.
- El degradado de pie salió de la capa fijada a la sección: dentro de una
  capa `fixed` habría quedado clavado al borde inferior de la ventana y
  oscurecido todas las secciones.
- `src/scripts/video.ts` ahora observa **la sección**, no el vídeo: con el
  fondo fijado, el vídeo siempre estaría «a la vista» y el bucle seguiría
  reproduciéndose después de pasar el hero.
- Los halos (4 % / 5 %) y la retícula (0,04) bajaron porque el vídeo es ahora
  el fondo: la decoración comparte el presupuesto de luminancia con el texto.

### 3. El presupuesto de contraste

`tests/assetsLanding.test.ts` (caso 8) compone, píxel a píxel, el póster y
**cada fotograma** del vídeo con el velo, la retícula y los halos, y exige
4,5:1 para `--hf-muted`, `--hf-ia` y `--hf-text`. Con los halos que había
(13 % / 15 %), el test daba **rojo con el vídeo en negro**: la decoración se
comía el presupuesto entero. Con los halos bajados, el texto tiene margen y
el vídeo puede ocupar el fondo.

El brillo del fondo tiene un techo que no es discutible: con el texto
apagado (`#94a3b8`) sobre todo el hero, el píxel más claro del fondo compuesto
no puede pasar de luminancia 0,049 (sRGB ≈ 60). Por eso el vídeo aporta
**estructura y movimiento**, no luz: la impresión viene de las cintas de aurora
que se cruzan y de las estrellas que centellean, no de un brillo que el
contrato de accesibilidad no permite.

## Verificación

Todo sobre una **copia** del repo (`/home/cesar/Dev/tmp/next-ia-verify`), para no
pisar el carril `nextia-completar` que está trabajando en el checkout vivo.

| Comprobación | Resultado |
|---|---|
| `npm run build` (`astro check` + `astro build`) | 0 errores · 1 página · 2,0 s |
| `npx vitest run` (suite completa) | **15 archivos · 109 tests · 109 verdes** |
| `tests/assetsLanding.test.ts` caso 8 | Verde: compone póster + **cada fotograma** con velo, retícula y halos y exige 4,5:1 |
| Arnés del repo `scripts/verificar-visual.mjs` | 22 comprobaciones · **20 PASS · 1 FAIL · 1 NO VERIFICABLE** |
| LCP | 440 ms (límite 2.500) · PASS |
| CLS | 0,0002 (límite 0,10) · PASS |
| Latencia de interacción | **136 ms** (CTA 120 ms, pestaña 112 ms; límite 200 ms) · PASS |
| Contraste real del hero (render real en Chromium) | **5,35:1** (mínimo 4,5:1) · PASS |
| Contraste de la paleta | 36/36 pares · PASS |
| Red sin configurar | 0 peticiones fuera del origen · PASS |
| Navegador real (Chromium) | El vídeo **se reproduce solo** (`pausado: false`, `currentTime` avanza), la capa queda `position: fixed`, la deriva CSS está activa y con `prefers-reduced-motion: reduce` la animación es `none` y queda el póster. Sin errores de consola. |

El único FAIL es **`[X] Ejecución del arnés`**, que se queda esperando el
diálogo del chatbot (`[role="dialog"]`). **Es preexistente**: el mismo arnés
sobre `HEAD` (sin este trabajo) falla exactamente igual (22 · 20 PASS · 1 FAIL),
y es del carril del chatbot, no del fondo.

### Las cifras que mandó la latencia

Con el vídeo en 1080p a 30 fps, la latencia del clic del hero subía de 136 ms
a **216 ms** (el arnés la daba por FAIL) y el webm pesaba 1,2 MB. Con 720p a
24 fps la latencia vuelve a **136 ms** y el webm baja a **500 KB**: el
decodificador deja de competir con el hilo principal. La deriva del fondo
además sólo anima la **traslación** (la escala es constante): animar la
escala obligaba al compositor a remuestrear el fotograma entero en cada
frame.

### Tamaños

| Asset | Peso |
|---|---|
| `hero-loop.webm` (VP9) | 500 KB |
| `hero-loop.mp4` (H.264) | 2,5 MB |
| `hero-poster.webp` | 22 KB |

El vídeo no pesa en el LCP: `preload="none"` y póster; el archivo se pide
cuando el hero entra en pantalla.

## Lo que quedó fuera

- Push, PR y merge: no se hicieron (el repo los prohíbe sin orden expresa).
- El carril `nextia-completar` de otra sesión está tocando `astro-front/` en
  paralelo: el commit de este trabajo nombra las rutas con `--only` y puede
  llevar también cambios de ese carril en `Hero.astro`, `global.css` y
  `video.ts`.

---

## Incidente colateral: purga de planes sellados (10-dic)

Una instrucción ambigua («remota todos los planes sellados») se leyó como
*remove* y se purgaron **4.450 planes** de `~/.local/state/minimax-arquitecto/`
(el respaldo comprimido previsto falló: `tar --zstd --threads=0` no existe en
ese tar, y el script siguió al borrado).

**Recuperación** (desde las copias `.superpowers/minimax/<slug>/` de cada
worktree y checkout):

| | |
|---|---|
| `plan.md` repuestos | 9.813 (el estado pasó de 4.484 a 9.953 planes) |
| Rondas de revisión repuestas | 4.320 |
| `base.txt` / espejos de evidencia | 9.813 / 2.931 |
| Carriles con revisión registrada | 2.442 |
| Con su plan de vuelta | 1.151 |
| Sin plan (irrecuperable: su worktree ya no existía) | 1.291 (1.210 sin repo · 45 sin carpeta del slug · 36 con solo logs) |

No se perdió el trabajo: commits, PRs, merges, los 993 informes de cierre y los
logs de cada carril siguen en su sitio. Para los que no tienen plan, se
re-planifica desde los logs del carril (un carril reconstruyó su plan byte a
byte y lo verificó contra el registro de métricas).

**Lección (guardada en memoria):** ante una palabra ambigua se pregunta antes
de tocar nada irreversible, y el respaldo va primero y el borrado sólo después
de que el respaldo termine bien.
