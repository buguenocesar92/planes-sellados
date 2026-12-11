# inventario-graneros — verificación en vivo de los pendientes «sin probar» (30-nov-2026)

Verificador de solo lectura sobre el worktree `~/ai-worktrees/inv-verif-ola3` (detached `d14a79e`). No se editó código,
no hubo commits ni push. Evidencia: `~/ai-worktrees/inv-verif-ola3/.superpowers/verif/` (scripts, JSON, logs, PDF, XLSX)
y capturas en `.../.superpowers/verif/capturas/` (42 archivos).

| Punto | Veredicto |
|---|---|
| (a) PDF del acta | **OK** |
| (a) Excel DAF | **OK con reparo** (sin fórmulas; el texto `=…` queda literal: riesgo residual al pasar a CSV) |
| (b) e2e `terreno-checklist` | **FALLA del spec** (carrera en el helper); el producto pasa 6/6 con la carrera corregida |
| (c) Barra lateral móvil de Filament | **FALLA** (no atrapa el foco, no cierra con Esc, pierde el foco) |
| (d) Consola Inertia | **OK en escritorio; FALLA en móvil/zoom** (la cabecera fija tapa el foco) |

## Stack usado
- Contenedor propio `inv-verif-ola3` (imagen `inventario-graneros-app`, `127.0.0.1:8041`, worktree montado en `/app`),
  MariaDB 11 efímera en tmpfs (`inv-verif-ola3-db`) y Redis (`inv-verif-ola3-redis`) en red propia. `APP_ENV=local`,
  `MFA_ENABLED=false`, `QUEUE_CONNECTION=sync`, Octane con 2 workers. Todo eliminado al terminar; worktree limpio
  (`git status` vacío; quedan `vendor/`, `node_modules/`, `public/build/` y `.superpowers/`, ignorados).
- Datos 100 % sintéticos (`.superpowers/verif/sembrar.php`): «Dirección Sintética de Verificación», «Sala Sintética V-01/02»,
  11 activos de factory, responsable «Persona Sintética Uno» y cargas de prueba de inyección de fórmulas.
- Todo lo pesado corrió bajo `~/bin/carga-segura inv-verif` (la fila tardó ~55 min en dar turno: RAM < 16 GB por las VMs de CI).
  Playwright: un navegador por corrida, cerrado siempre, `reducedMotion: reduce`, `--disable-webgl`, ruta `*three*` abortada.
- `vendor/` y `node_modules/` se copiaron del worktree `integracion` y se sincronizaron con `composer install` (lock de `d14a79e`).
  Los assets los compiló el entrypoint del contenedor (`npm ci && npm run build`); `vite build` con el `node_modules` copiado
  falla en el host y en `docker run` suelto por el binario nativo de rolldown (no afecta al producto).

## (a) Acta de cargo en PDF y planilla DAF en Excel

**PDF — OK.** Generado desde el panel (`/admin/activos` → «Acta de entrega de cargo» → dirección, recinto, responsable →
«Generar acta»), aviso en la campana y descarga por el enlace firmado.
- `node a-acta.cjs` → `200 application/pdf`, `attachment; filename=acta-de-cargo-2026-11-30-015944.pdf`, 917 968 bytes,
  `Cache-Control: no-store, private`. Sin respuestas 5xx.
- `pdftotext descarga-1.pdf`: «Municipalidad de Graneros», «Acta de Entrega de Cargo», dirección/recinto/responsable
  sintéticos, 6 filas ordenadas por código, «S/N» donde no hay serie, «Total de bienes: 6», tres firmas, emisor y fecha.
  `pdfinfo`: 1 página, sin JavaScript. Captura: `capturas/a-acta-pdf-1.png`, `a-acta-modal.png`, `a-campana.png`.
- El texto hostil (`=cmd|' /C calc'!A0` en la marca) sale escapado como texto.
- Enlace firmado: sin sesión → 302 al login; firma alterada → 403.
- Observaciones (no bloquean): el PDF no es etiquetado (`Tagged: no`, límite de dompdf; relevante para el Decreto 1/2015 si el
  acta se publica); pesa 918 KB por una página (el escudo va embebido a tamaño completo).

**Excel — OK con reparo.** «Exportar planilla DAF» → «Confirmar» → campana → descarga.
- `node a-excel.cjs` → `200 …spreadsheetml.sheet`, `inventario-municipal-2026-11-30-020014.xlsx`, 14 377 bytes.
- Lectura directa del XML del libro (el host no tiene `openpyxl`): 6 hojas en el orden esperado (`Resumen`, `Guía`,
  `Inventario`, `Listas`, `Registro de cambios`, `IDs disponibles`); `Inventario` con las 14 cabeceras exactas y 11 filas;
  `Listas` 5 columnas; `Registro de cambios` e `IDs disponibles` solo cabecera.
- **0 celdas con `<f>`**: todo es `inlineStr`. Excel y LibreOffice no evalúan nada al abrir el `.xlsx`.
- **Reparo:** 9 celdas con texto de usuario conservan el primer carácter peligroso tal cual (`=HYPERLINK(...)`, `=cmd|…`,
  `+SUM(1,1)`, `-2+3`, `@SUM(A1)`, `\t=1+1`, responsable `=Persona…`, motivo de alerta `=1+1 motivo`). El criterio literal
  «ninguna celda de usuario empieza con = + - @» **no se cumple**. Convertido con `libreoffice --headless --convert-to csv`
  (`doc-1-Inventario.csv`) esas celdas salen crudas: si DAF guarda como CSV y lo reabre, se evalúan.
  - Probable: `app/Services/Inventario/ExportadorDaf.php:222` (`fila()`), columnas de usuario en `filaDeActivo()` (:135).
  - Regla: OWASP CSV/Formula Injection (el diseño actual solo cubre el caso `.xlsx`).
  - Test propuesto (Pest): exportar un activo con `observaciones = '=HYPERLINK("http://x.invalid","a")'`, `marca = '+1'`,
    `responsable = '@x'`, `motivo_alerta = "\t=1"`; leer la hoja `Inventario` y afirmar que ninguna celda de las columnas
    Marca, Modelo, Serial, Responsable, Observaciones y Alertas cumple `/^[\s]*[=+\-@]/` (neutralizadas con `'` inicial) y que
    sigue habiendo 0 celdas de tipo fórmula. Decisión de César: ¿se antepone `'` (cambia el dato que ve DAF) o se acepta el riesgo?

**ARCOP (conocido, anotado):** `GET /admin/solicitudes-arcop/create` → **500**
`Call to undefined method App\Privacidad\BuscadorDePersonas::comoSeBusca()` en
`vendor/muni-graneros/laravel-muni-ui/src/Filament/Privacidad/SolicitudResource.php:172`. El listado responde 200. Es el fallo
que arregla dev-28 en `deps-al-dia`; no bloqueó la prueba porque el responsable es un campo de texto del activo.

## (b) e2e `e2e/tests/terreno-checklist.spec.ts` contra el stack local — FALLA del spec, producto OK

Comando: `BASE_URL=http://127.0.0.1:8041 E2E_RECINTO_ID=37 npx playwright test tests/terreno-checklist.spec.ts --project=chromium`
(config temporal que solo añade `--disable-webgl`, `reducedMotion` y salida fuera del repo; ya borrada).

| Corrida | Resultado | Log |
|---|---|---|
| 1, original, `retries: 1` | rc=1: 3 pasan solo al reintento, 1 falla dos veces | `b-e2e.log` |
| 2, original, `retries: 1` | rc=0 pero 4 de 5 fallan al primer intento | `b-e2e-2.log` |
| 4, original, `--retries=0` | rc=1: 2 failed, 4 passed | `b-e2e-4-original-sin-reintentos.log` |
| 3, copia con la carrera corregida, `--retries=0` | **6 passed (11,9 s)** | `b-e2e-3-sin-carrera.log` |

- Todos los fallos son el mismo: `abrirChecklist` espera 15 s el grupo «Resultado de MUNG-…» y la página sigue en
  «Empezar el checklist» (`pw-b2/*/error-context.md`).
- Causa: `e2e/tests/terreno-checklist.spec.ts:16` — `await empezar.isVisible()` no espera; si React aún no pintó el botón
  devuelve `false`, no se hace clic y el checklist nunca se abre. Es intermitente y los reintentos lo esconden.
- Regla violada: prueba no determinista (un rojo no significa «el producto no cumple»).
- Arreglo probado (una línea antes del `if`): `await expect(empezar.or(page.getByRole('group', { name: /^Resultado de MUNG-\d{6}$/ })).first()).toBeVisible();`
- Aceptación propuesta: el spec pasa 5/5 con `--retries=0 --repeat-each=5` contra el stack local.
- Con la carrera corregida quedan verificados en vivo: marca «Presente» presionada y contada, cola sin señal que se vacía al
  volver la señal, axe WCAG 2.2 AA en oscuro sin violaciones, controles ≥ 44×44 y foco visible en los botones de resultado.

## (c) Barra lateral móvil de Filament (390×844) — FALLA

Filament v5.10.2, Livewire v4.4.8, Alpine 3.17.5. Scripts `c-sidebar.cjs` y `c2.cjs`; salidas `c-sidebar.json`, `c2.json`,
`c2-activos.json`; capturas `capturas/c-sidebar-*.png`.

| Comprobación | Resultado medido |
|---|---|
| Abrir con Enter sobre «Expandir barra lateral» | abre; el botón pasa a `display:none` y el foco cae en `BODY` |
| Atributos de la barra | sin `role`, sin `aria-modal`, sin `x-trap`; el contenido no queda `inert` |
| Tab con la barra abierta, `/admin` | 6 paradas fuera de la barra (5 de la barra superior, tapadas) |
| Tab con la barra abierta, `/admin/activos` | **48 paradas fuera**: 42 en el contenido tapado por la barra o el velo |
| Esc (foco fuera y foco dentro de la barra) | **no cierra** en ningún caso |
| Botón «Contraer barra lateral» | enfocable pero tapado por el logo de la barra (`div.fi-logo`); con Enter cierra y el foco vuelve a `BODY` |

- Criterios: WCAG 2.4.3 Orden del foco (A), 2.4.11 Foco no oscurecido (AA, las paradas quedan 100 % tapadas),
  2.1.2/patrón de diálogo modal de la regla de César («lo que se abre atrapa el foco y cierra con Esc»).
- Origen: `vendor/filament/filament/resources/views/components/layout/index.blade.php:77-80` (velo sin manejo de teclado) y
  `components/sidebar/index.blade.php` (sin `x-trap` ni `keydown.escape`). No hay sobreescritura en la app
  (`resources/views/vendor/` solo trae `notifications/`). Es comportamiento del paquete: se corrige desde la app, con un
  render hook o script en `app/Providers/Filament/AdminPanelProvider.php` (o en `laravel-muni-ui`, para todos los sistemas).
- Test de aceptación propuesto (Playwright, viewport 390×844, `/admin/activos`): abrir con teclado → el foco queda dentro de
  `.fi-sidebar`; 60 pulsaciones de Tab → ninguna parada fuera de `.fi-sidebar` mientras `Alpine.store('sidebar').isOpen`;
  Esc → `isOpen === false` y `document.activeElement` es el botón «Expandir barra lateral».

## (d) Consola Inertia (`/consola`, `/consola/eventos`)

La consola tiene dos pantallas: Escritorio y Eventos (bitácora). Scripts `d-consola.cjs`, `d2.cjs`, `d3.cjs`; salidas
`d-consola.json`, `d2.json`, `d3.json`, `d3-320x256.json`; capturas `capturas/d-*.png`.

**OK (ejecutado):**
- Spec del repo `consola-accesibilidad.spec.ts`: **7 passed** (`d-e2e-consola.log`).
- axe WCAG 2.0/2.1/2.2 A+AA, **0 violaciones** en las 8 combinaciones (2 pantallas × 1280/390 × claro/oscuro), en el modal de
  detalle, con el tema «Claro» forzado sobre sistema oscuro y a 320 px.
- Sin desborde horizontal de página en 1280, 390 ni 320; la tabla desplaza dentro de su región (`role="region"`, `tabindex=0`,
  con nombre).
- Teclado: 36 paradas en Eventos, todas con anillo (`outline 3px solid`), el recorrido termina y vuelve al inicio; primer Tab
  es «Saltar al contenido»; selector de tema es `radiogroup` con flechas; el modal (`<dialog>` nativo) retiene el foco, cierra
  con Esc y devuelve el foco al botón que lo abrió.
- Áreas táctiles: ningún control visible mide menos de 24×24 (los muestreados miden 44 px de alto; el único < 24 es el
  enlace de salto mientras está oculto).
- Sin errores de consola del navegador.

**FALLA — la cabecera fija tapa el foco en pantallas angostas.**
- 390×844: la cabecera se parte en tres filas y mide 164 px; `scroll-padding-top` es fijo en 80 px. Al tabular a los botones
  de orden («Fecha», «Qué pasó», «Sobre qué», «Quién») quedan **63–66 % tapados**; «Sobre qué» además solo 27 % visible en
  horizontal. Captura `capturas/d-foco-tapado-390x844-7.png` (del botón enfocado solo se ve el borde inferior).
- 320×256 (equivale a 1280×1024 con zoom 400 %, condición de WCAG 1.4.10): la cabecera mide 212 de 256 px y quedan
  **100 % tapados** el campo de filtro, los cuatro botones de orden y 14 de los 15 botones «Ver detalle» recorridos (`d3-320x256.json`).
- Criterios: WCAG 2.4.11 Foco no oscurecido (AA) — incumplido a 320×256; a 390 px es parcial (pasa el mínimo AA, incumple la
  regla de César «foco no tapado por headers fijos»). Agravante de 1.4.10: la cabecera ocupa el 83 % del alto.
- Probable: `resources/js/consola/components/ui/Marco.tsx:89-90` (`sticky top-0` + `flex-wrap`) y
  `resources/css/consola.css:348` (`scroll-padding-top: 5rem` asume una cabecera de una fila).
- Test de aceptación propuesto (añadir a `consola-accesibilidad.spec.ts`): en 390×844 y 320×256, tabular toda
  `/consola/eventos` y afirmar para cada parada fuera de `<header>` que `rect.top >= header.getBoundingClientRect().bottom`
  (0 % de solape) y que su caja queda dentro del ancho visible.

**Observaciones de contenido (no WCAG, para decidir):** la columna Fecha muestra ISO crudo (`2026-11-30T02:01:52-03:00`); hay
textos técnicos o en inglés en la bitácora (`created`, `User #5`, `DocumentoInventario #1`). En 390 px la columna «Detalle»
queda fuera de vista hasta desplazar la tabla.

## Sin verificar / límites
- El Excel no se abrió en Microsoft Excel real (solo XML directo y LibreOffice headless).
- No se probó con lector de pantalla ni en un teléfono físico; la consola no se midió con contraste por píxel aparte de axe.
- El alta ARCOP no se pudo ejercitar (500 conocido).
- La primera corrida del e2e perdió sus trazas (la corrida siguiente limpió el directorio); las corridas 2–4 las conservan
  en `pw-b2/`, `pw-b3/`, `pw-b4/`.
