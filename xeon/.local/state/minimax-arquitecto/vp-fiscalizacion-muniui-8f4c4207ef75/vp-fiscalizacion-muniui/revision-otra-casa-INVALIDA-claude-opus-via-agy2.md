# Revisión de otra casa — vp-fiscalizacion-muniui (22480c28..a2589b9c)

- Cuenta: agy cuenta 2 (credencial propia de esa cuenta), invocación directa, repo en solo lectura (bwrap)
- Casa: Google Antigravity / Gemini, ARQ_GEMINI_MUNI=1 — no Claude
- Fecha: 2026-12-07 00:06 -0300
- Plan: sha256 6f8944f5bcc671d0

revisor=agy cuenta 2 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-07T00:03:20-03:00 contexto: git archive HEAD a2589b9c + .superpowers/minimax/vp-fiscalizacion-muniui/diff-revision.patch .superpowers/minimax/vp-fiscalizacion-muniui/plan.md
---
Empiezo leyendo el plan y el diff.
Diff leído; coincide casi literalmente con el plan. Ahora verifico contra el árbol real (config de Tailwind/vitest/playwright, guarda de paleta, .gitignore, restos de azul).
La terminal no está disponible en este entorno; sigo solo con lectura de archivos.
Hay un `e2e/playwright.config.mjs` previo (script `test:e2e`); reviso si recoge el nuevo spec, y también la guarda de paleta y .gitignore.
La terminal falla y `read_file` no lista directorios; delego búsquedas (grep/listados) a un subagente de investigación de solo lectura.
Mientras tanto, leo los componentes en HEAD.
Lectura de componentes completa. Espero al subagente para confirmar si el `e2e/playwright.config.mjs` existente (testDir `.`, testMatch `**/*.spec.mjs`) recoge el nuevo spec y si eso corre en CI.
Espero el informe del subagente.
# Revisión: vp-fiscalizacion-muniui (22480c28..a2589b9c)

**Cómo revisé:** la terminal no funcionó en este entorno (`fork/exec … operation not permitted`), así que no corrí vitest ni Playwright, y tampoco `git diff` ni los controles de `verificar.sh`. Todo lo que sigue sale de leer el diff, el plan y los archivos de HEAD. Las cifras de verde que da el plan (392 y 572 passed) no las reproduje.

## Apego al plan
- **Rutas:** el diff toca exactamente las 13 rutas permitidas: 7 del arnés, 3 JSX, `MuniFranjaGob.jsx`, `tailwind.config.mjs` y el test nuevo. No hay cambios en `lib/`, `hooks/`, reglas, `functions/`, `package*.json` ni en tests existentes.
- **Clases:** los reemplazos coinciden uno a uno con la tabla 1.2c. La franja se agrega antes de `EncabezadoMarca` en las dos ramas (`Fiscalizacion.jsx:465` y `:495`) y el import está en `:29`.
- **Encabezado:** el `<header>` conserva `bg-white … text-slate-900 border-slate-200` y el alt del escudo (`Fiscalizacion.jsx:267-271`).
- **Sin azul ni `dark:`:** en los tres JSX no queda ninguna clase `blue|red|amber|emerald-\d` ni `dark:`.
- **Lógica:** no veo cambios de lógica. Hooks, llamadas, textos, props y orden de elementos quedan iguales; el diff solo toca `className`, constantes de clases, la franja y el import.
- **Guarda de paleta:** `paleta.js:44-49` deja fuera de la regla de relleno a `muni-campo`, `*suave` y `muni-tenue`. Los pares nuevos superan los umbrales: aviso/blanco 5,93, peligro sobre peligrosuave 5,48 y borde de campo 3,73 (≥3 para campos, `paletaGuarda.test.js:62-66`).

## Seguridad
No hay hallazgos:
- **Permisos y bitácora:** no se toca servidor, permisos, reglas ni bitácora. La rama `!permitido` mantiene la misma comprobación (`Fiscalizacion.jsx:307`, `:462`).
- **Arnés fuera de producción:** los stubs de sesión y API solo se activan por alias en `app/e2e/capturas-fiscalizacion/vite.config.mjs:16-19`. No entran al build de Astro: Tailwind escanea `./src/**` (`tailwind.config.mjs:21`) y las páginas viven en `src/pages`. El servidor del arnés escucha solo en `127.0.0.1:8791`.
- **Datos y secretos:** los datos son 100 % ficticios (`stubs/fiscalizacionCliente.js:116-121`), sin secretos, sin PII en logs y sin inyección.
- **Zona horaria, cambio de horario y medianoche:** no aplican. No cambia ninguna lógica de fechas: `fechaVenta` se pinta como string (`Fiscalizacion.jsx:253`), y el arnés fija `timezoneId: "America/Santiago"` (`capturas-fiscalizacion/playwright.config.mjs:104` del diff).

## Hallazgos

1. **[MENOR] La suite e2e general también recoge el spec de capturas.**
   - `app/e2e/playwright.config.mjs:4-5` usa `testDir: "."` y `testMatch: "**/*.spec.mjs"`, sin `testIgnore`. Por eso `npm run test:e2e` (`app/package.json:15`) también ejecuta `e2e/capturas-fiscalizacion/capturas.spec.mjs`.
   - Lo hace contra `baseURL :8746` y en dos proyectos, cuando el spec necesita el Vite de `:8791` con `?escenario=`. Resultado: 18 fallos.
   - Además, `mkdirSync(DESTINO)` corre al importar el módulo (`capturas.spec.mjs:15`) y crea directorios en `$HOME` aunque solo se listen los tests.
   - No lo marco bloqueante porque esa config ya recoge `pila/recorrido.spec.mjs` del mismo modo, y no encontré que corra en CI (`.github` no se pudo listar).
   - Arreglo sugerido: `testIgnore: "capturas-fiscalizacion/**"` en la config general, y mover el `mkdirSync` a un `beforeAll`.

2. **[MENOR] Tests que pasarían aunque el CSS no se generara.**
   - Todo `fiscalizacionMuniUi.test.js` comprueba cadenas de `className` (`:557-598` en el diff). No valida que Tailwind genere `bg-muni`, `outline-muni-foco`, `accent-muni-fuerte` ni `border-t-[5px]`.
   - El único control en navegador real es la prueba de foco (`capturas.spec.mjs:42-55`). Mide estilo y ancho del contorno, pero no su color: seguiría pasando con `outline-blue-700` o con el color por defecto.
   - Sugerencia: comparar `outlineColor` y `backgroundColor` contra `rgb(15, 118, 110)`.

3. **[MENOR] El bloque «lógica intacta» es una guarda débil.**
   - Cuenta subcadenas (`fiscalizacionMuniUi.test.js` del diff, `:619-656`). Si cambian los argumentos de `verificar(` o la condición de `permitido`, pasa igual.
   - La garantía real es el control `git diff -w -U0 | grep -vE …` del plan (1.3), que no pude ejecutar.

4. **[MENOR] Cambio perceptible en la banda de «alerta».**
   - Pasa de `bg-amber-300 text-slate-900` (amarillo claro) a `bg-muni-aviso text-white`, un café oscuro #8a5a00 (`Fiscalizacion.jsx:36`).
   - Lo autoriza el plan y cumple contraste, pero en terreno puede perderse la idea de «amarillo = alerta». Conviene confirmarlo con César en las capturas antes del pase a producción.

5. **[MENOR] Tokens con nombres casi iguales.**
   - Ahora conviven los semánticos `tenue`, `campo` y `peligro` (`tailwind.config.mjs:84-94`) con `muni.tenue`, `muni.campo` y `muni.peligro` (`:99-113`), que tienen valores distintos.
   - Hay riesgo de confundirlos más adelante. `paletaTokens.test.js` no cubre la familia `muni`; los valores solo los fija el test nuevo.

6. **[MENOR] El arnés depende de paquetes no declarados.**
   - `vite.config.mjs:4` importa `@vitejs/plugin-react`, que no está en `app/package.json:35-48`; llega de forma transitiva por Astro.
   - El plan lo reconoce como riesgo y no afecta producción.

7. **[MENOR] Fuera de alcance, para dejarlo registrado.**
   - `Layout.astro:68` sigue con `theme-color #2563eb` (azul), así que la barra del navegador no queda teal.
   - El plan lo excluye de forma explícita, así que es correcto que no se tocara.

No encontré bloqueantes en lo leído; queda pendiente correr las suites y los controles del plan.

REVISION: APROBADO
--- rc=0
