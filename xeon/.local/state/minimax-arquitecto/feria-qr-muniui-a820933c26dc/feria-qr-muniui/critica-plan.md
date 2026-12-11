## Crítica del plan `feria-qr-muniui`

Contrasté el plan con `Scanner.tsx`, `CascaraTerreno.tsx`, `ResultadoFicha.tsx`, `FormularioVisita.tsx`, `terreno.css`, `muni-ui.css` v0.22.4, `TerrenoUsaShadcnSobreTokensMunicipalesTest.php`, `e2e/playwright.config.ts`, `e2e/tsconfig.json`, `e2e/.gitignore`, `lib/estados.ts`, `lib/tipos.ts` y el candado `HigieneDeLaEtapaDeAssets`.

Lo que comprobé y es correcto:
- Los rangos de líneas de las guardas de lógica son correctos: Scanner l.1-9 y l.16-343 (la l.344 está en blanco), Cascara l.44-52 es el comentario y l.77 es `return (`, ResultadoFicha l.2-7 y FormularioVisita l.6-9 son los imports.
- `TipoMensaje` y `varianteDelBanner` existen con las firmas que se usan.
- Ninguna regla de `muni-ui.css` pisa las clases nuevas: el único `.muni-topbar` del paquete está en `@media print`.
- `e2e/playwright.config.ts:19` usa `testDir: './tests'`, así que el CI no recoge el arnés.
- `e2e/node_modules` queda ignorado (`e2e/.gitignore:1`).
- El candado de assets solo mira el `vite.config.js` de la raíz (`HigieneDeLaEtapaDeAssets.php:213`).
- El escudo es cuadrado: `height:auto` de preflight no lo deforma.

Objeciones:

1. **Puestos, Registro e Historial cambian sin que nadie los revise** (crítica 2 del propio plan, que no se resuelve). `CascaraTerreno` es compartida y el plan le cambia la cabecera (`h-13`→`h-14`), el desplazamiento del contenido (`mt-24`→`mt-[108px]`) y esconde el chip del usuario bajo 640 px en las cuatro pantallas. Las 10 capturas de la Tarea 5, que César mira antes del merge, son todas del Scanner.
   **Corrección:** en «Entregable» y en la Tarea 5, agregar que `reporte.md` traiga una sección «Pantallas que heredan la cabecera sin capturas: Puestos, Registro, Historial». Agregar también una línea en «Fuera de alcance»: «su revisión visual a 390 px queda pendiente para César antes del merge». Así la aprobación de las capturas no se lee como aprobación de las cuatro pantallas.

2. **El test T4 «las dos paletas salen de tokens distintos» pasaría aunque los componentes nuevos estuvieran mal.** Mide `document.body.backgroundColor`, que ya viene de `--background`→`--muni-bg` en la base (`terreno.css:85,163`). No toca nada de lo que construye el plan.
   **Corrección:** medir en los dos temas el fondo calculado de `.muni-btn--primary` («Activar cámara») y el de `[data-testid="ficha-puesto"]` (`estadoValido`). Exigir que cada uno sea distinto entre oscuro y claro, y que el del botón primario sea `rgb(245, 158, 11)` en oscuro y `rgb(15, 118, 110)` en claro (`--muni-accent`, `muni-ui.css:256` y `:320`).

3. **El enlace a `/feria` incumple WCAG 2.5.3 (Label in Name, nivel A).** El texto visible son las iniciales («FI»), pero la `aria-label` nueva («Fiscalizadora Demo — volver al panel») no las contiene. Un usuario de control por voz que dice «FI» no lo encuentra. axe no lo detecta: `label-content-name-mismatch` es experimental.
   **Corrección:** en `CascaraTerreno`, usar ``aria-label={`${iniciales} · ${nombreUsuario} — volver al panel`}``. En el test T3 «cabecera municipal», cambiar la aserción a `toHaveAttribute('aria-label', 'FI · Fiscalizadora Demo — volver al panel')`.

4. **El arnés sirve todo `public/` del repo y registra el service worker real.** Con `publicDir: ${raizRepo}/public`, Vite sirve también `public/sw.js`, y `CascaraTerreno` lo registra (`CascaraTerreno.tsx:62-67`). Es estado persistente del navegador que el plan no controla. Además, si existe el enlace simbólico `public/storage` (ignorado por git), queda expuesto en el puerto, aunque solo en `127.0.0.1`. Eso contradice el comentario «Solo lo que el arnés necesita» del `vite.config.mjs`.
   **Corrección:**
   - En `e2e/harness.config.ts`, dentro de `use`, agregar `serviceWorkers: 'block'`.
   - En `vite.config.mjs`, cambiar a `publicDir: \`${raizRepo}/public/images\``.
   - En `main.tsx`, cambiar a `logoUrl: '/logo-graneros.png'`.
   - Volver a medir T1 (81/81) antes de sellar.

5. **El archivo de capturas aborta al cargarse si falta `CAPTURAS_DIR`, y esa combinación nunca se midió.** La medición «33 passed» del plan se hizo sin `capturas.spec.ts`. En la verificación final, `--project=harness` corre con ese archivo ya en el árbol. Si Playwright lo carga, la corrida final cae sin haber probado nada.
   **Corrección:** sacar el `throw` del nivel superior del módulo y ponerlo en `test.beforeAll(() => { if (!DESTINO) throw new Error('Falta CAPTURAS_DIR …'); mkdirSync(DESTINO, { recursive: true }); })`. Agregar a la verificación final `CAPTURAS_DIR= e2e/node_modules/.bin/playwright test --config e2e/harness.config.ts --project=harness --list | grep -vq captura`.

6. **(Menor) Clase sin regla.** `MuniDesplegable` emite `muni-field--select`, pero `muni-react.css` no la define.
   **Corrección:** quitarla de `MuniDesplegable.tsx`, o agregar `.muni-field--select { padding-right: 32px; }` en el bloque de input/select/textarea.

7. **(Menor) Documentación que queda falsa.** `terreno.css:1-25` y el docblock de `TerrenoUsaShadcnSobreTokensMunicipalesTest.php:20-23` siguen diciendo que la app de terreno «se compone de los PRIMITIVES de shadcn». Después de este plan, el Scanner y la cabecera ya no. El plan prohíbe tocarlos, lo que está bien.
   **Corrección:** anotarlo como deuda explícita en `reporte.md`. Agregar también que la cabecera de terreno ahora desaparece al imprimir, porque el paquete aplica `.muni-topbar { display:none !important }` en `@media print` (`muni-ui.css:477-480`).

CRITICA: OBJECIONES
