# Revisión de otra casa — vp-fiscalizacion-muniui (22480c28..a2589b9c)

- Cuenta: agy cuenta 2 (credencial propia de esa cuenta), invocación directa, repo en solo lectura (bwrap)
- Casa: Google Antigravity, modelo --model gemini-4-neon-high, ARQ_GEMINI_MUNI=1
- Fecha: 2026-12-07 00:42 -0300
- Plan: sha256 6f8944f5bcc671d0

revisor=agy cuenta 2 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-07T00:35:38-03:00 contexto: git archive HEAD a2589b9c + .superpowers/minimax/vp-fiscalizacion-muniui/diff-revision.patch .superpowers/minimax/vp-fiscalizacion-muniui/plan.md
---
### Resumen de la revisión

Se revisó el diff completo ([diff-revision.patch](file:///home/cesar/.cache/agy2.A0pHiN/.superpowers/minimax/vp-fiscalizacion-muniui/diff-revision.patch)) contra el plan ([plan.md](file:///home/cesar/.cache/agy2.A0pHiN/.superpowers/minimax/vp-fiscalizacion-muniui/plan.md)) y contra los archivos reales en `HEAD`.

- **Alcance y fidelidad al plan:** los 13 archivos del diff coinciden exactamente con las rutas y contenidos especificados en el plan. No hay cambios en `app/src/lib/`, `app/src/hooks/`, `firestore.rules`, `functions/`, `package*.json`, `Layout.astro`, `global.css` ni en tests existentes. En producción solo cambian clases Tailwind, los tokens `muni`/`gob` en [tailwind.config.mjs:95-123](file:///home/cesar/.cache/agy2.A0pHiN/app/tailwind.config.mjs#L95-L123) y la inserción decorativa de `<MuniFranjaGob />` en [Fiscalizacion.jsx:465](file:///home/cesar/.cache/agy2.A0pHiN/app/src/components/Fiscalizacion.jsx#L465) y [Fiscalizacion.jsx:495](file:///home/cesar/.cache/agy2.A0pHiN/app/src/components/Fiscalizacion.jsx#L495).
- **Contraste y guarda de paleta:** los 13 tokens `muni` y 7 `gob` cumplen los umbrales WCAG 2.2 AA (`>= 4.5:1` texto, `>= 3:1` UI) y son compatibles con `rgbBase`/`esSaturado` en [paleta.js:28-49](file:///home/cesar/.cache/agy2.A0pHiN/app/tests/helpers/paleta.js#L28-L49) y con [paletaGuarda.test.js](file:///home/cesar/.cache/agy2.A0pHiN/app/tests/unit/paletaGuarda.test.js). No quedan clases `*-blue-*` ni `dark:` en [Fiscalizacion.jsx](file:///home/cesar/.cache/agy2.A0pHiN/app/src/components/Fiscalizacion.jsx), [LectorQr.jsx](file:///home/cesar/.cache/agy2.A0pHiN/app/src/components/LectorQr.jsx) ni [InstalarApp.jsx](file:///home/cesar/.cache/agy2.A0pHiN/app/src/components/InstalarApp.jsx).
- **Seguridad y casos de borde (zona horaria `America/Santiago`, DST, medianoche):** sin hallazgos. No se altera autorización, reglas, bitácora ni manejo de fechas/horas; los stubs del arnés usan datos 100 % ficticios, no entran al build de Astro y el servidor Vite escucha únicamente en `127.0.0.1` ([vite.config.mjs:22](file:///home/cesar/.cache/agy2.A0pHiN/app/e2e/capturas-fiscalizacion/vite.config.mjs#L22)).

---

### Hallazgos

1. **[MENOR] Colisión del spec del arnés con `npm run test:e2e` y creación de directorio fuera del repo al importar el módulo** — [capturas.spec.mjs:6-15](file:///home/cesar/.cache/agy2.A0pHiN/app/e2e/capturas-fiscalizacion/capturas.spec.mjs#L6-L15), [playwright.config.mjs:4-5](file:///home/cesar/.cache/agy2.A0pHiN/app/e2e/playwright.config.mjs#L4-L5)
   - `app/e2e/playwright.config.mjs` usa `testDir: "."` y `testMatch: "**/*.spec.mjs"` sin `testIgnore`, por lo que correr `npm run test:e2e` descubre y ejecuta `app/e2e/capturas-fiscalizacion/capturas.spec.mjs` contra `http://127.0.0.1:8746` en lugar del arnés en `:8791` (el repo ya tenía esta misma coexistencia con `app/e2e/pila/recorrido.spec.mjs` y `test:e2e` no corre en `.github/workflows/ci-cd.yml`, y el plan prohibía editar `app/e2e/playwright.config.mjs`).
   - Además, `mkdirSync(DESTINO, { recursive: true })` en [capturas.spec.mjs:15](file:///home/cesar/.cache/agy2.A0pHiN/app/e2e/capturas-fiscalizacion/capturas.spec.mjs#L15) corre en el nivel superior al cargar el archivo (incluso con `--list`), escribiendo en una ruta personal fuera del repo (`${process.env.HOME}/Dev/reports/muni/vp-fiscalizacion-muniui`); si `HOME` no está definido, crearía literalmente `./undefined/Dev/reports/muni/vp-fiscalizacion-muniui` dentro de `app/`. Conviene mover el `mkdirSync` a `test.beforeAll` y usar un fallback seguro (p. ej. `os.tmpdir()` o dentro de `e2e/salida/`).

2. **[MENOR] Test de foco visible en Playwright pasaría aunque `focus-visible:outline-muni-foco` no generara CSS** — [capturas.spec.mjs:36-49](file:///home/cesar/.cache/agy2.A0pHiN/app/e2e/capturas-fiscalizacion/capturas.spec.mjs#L36-L49), [LectorQr.jsx:15](file:///home/cesar/.cache/agy2.A0pHiN/app/src/components/LectorQr.jsx#L15), [LectorQr.jsx:89](file:///home/cesar/.cache/agy2.A0pHiN/app/src/components/LectorQr.jsx#L89)
   - El test solo comprueba `outlineStyle !== "none"` y `outlineWidth >= 2`, sin verificar `outlineColor` ni `toBeFocused()`. Como el botón `Escanear` tiene `text-white` y `focus-visible:outline focus-visible:outline-4`, si Tailwind dejara de generar `outline-muni-foco` (riesgo citado en el plan), el contorno caería a `currentColor` (`rgb(255, 255, 255)` sobre fondo blanco, invisible) y el test seguiría pasando.
   - Asimismo, los 8 casos de [capturas.spec.mjs:17-34](file:///home/cesar/.cache/agy2.A0pHiN/app/e2e/capturas-fiscalizacion/capturas.spec.mjs#L17-L34) miden solo `height >= 44` (no `width`, y omiten los `<label>` de los `input[type=radio]` en `Observacion`) y no afirman colores computados de la piel (`bg-muni`, `border-gob-*`, fondo claro en `dark`), delegando esa verificación por completo a la inspección visual de las PNG.

3. **[MENOR] Tests unitarios en [fiscalizacionMuniUi.test.js](file:///home/cesar/.cache/agy2.A0pHiN/app/tests/unit/fiscalizacionMuniUi.test.js) que pasarían ante regresiones parciales de la piel**
   - [fiscalizacionMuniUi.test.js:81-89](file:///home/cesar/.cache/agy2.A0pHiN/app/tests/unit/fiscalizacionMuniUi.test.js#L81-L89): comprueba `franja.children` de largo 7, pero no que los 7 elementos lleven las 7 clases `border-gob-*` ni `border-t-[5px]`, ni cubre la rama `!permitido` ([Fiscalizacion.jsx:465](file:///home/cesar/.cache/agy2.A0pHiN/app/src/components/Fiscalizacion.jsx#L465)).
   - [fiscalizacionMuniUi.test.js:122-127](file:///home/cesar/.cache/agy2.A0pHiN/app/tests/unit/fiscalizacionMuniUi.test.js#L122-L127): revisa la ausencia de `blue-` y `dark:` en `Fiscalizacion.jsx` y `LectorQr.jsx`, pero omite [InstalarApp.jsx](file:///home/cesar/.cache/agy2.A0pHiN/app/src/components/InstalarApp.jsx) (revertir `InstalarApp.jsx` por completo dejaría la suite en verde). Tampoco verifica los tonos `muni` de `TarjetaResultado` (`BANDA_TONO`/`BORDE_TONO`), `Pendientes` (`border-muni-aviso bg-muni-avisosuave`), `Observacion` ni `ENLACE`.
   - [fiscalizacionMuniUi.test.js:159-198](file:///home/cesar/.cache/agy2.A0pHiN/app/tests/unit/fiscalizacionMuniUi.test.js#L159-L198): el bloque «lógica intacta» cuenta subcadenas en texto fuente crudo (incluidos comentarios) y omite `InstalarApp.jsx`; la verificación conductual real depende de las suites existentes (`fiscalizacionPantalla.test.js`, `lectorQrComponente.test.js`, `instalarApp.test.js`), que permanecen intactas.

4. **[MENOR] Resolución de `content` de Tailwind en el arnés acoplada al `cwd`** — [vite.config.mjs:21](file:///home/cesar/.cache/agy2.A0pHiN/app/e2e/capturas-fiscalizacion/vite.config.mjs#L21), [tailwind.config.mjs:21](file:///home/cesar/.cache/agy2.A0pHiN/app/tailwind.config.mjs#L21)
   - Como `tailwind.config.mjs` declara `content: ["./src/**"]` relativo al directorio de trabajo, arrancar `vite --config app/e2e/capturas-fiscalizacion/vite.config.mjs` desde la raíz del repo (en vez de `app/`, como fija [playwright.config.mjs:14](file:///home/cesar/.cache/agy2.A0pHiN/app/e2e/capturas-fiscalizacion/playwright.config.mjs#L14)) compilaría sin utilidades Tailwind sin avisar.

REVISION: APROBADO
--- rc=0
