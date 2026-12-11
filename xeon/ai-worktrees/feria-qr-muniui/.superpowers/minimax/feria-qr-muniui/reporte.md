# Reporte — la pantalla del revisor QR (Terreno/Scanner) pasa a muni-ui

Repo `feria-graneros` · worktree `/home/cesar/ai-worktrees/feria-qr-muniui` · rama
`feature/claude-scanner-muni-ui-20261206` · base `d2f175f` · plan
`.superpowers/minimax/feria-qr-muniui/plan.md`.

Sin push, sin PR, sin merge, sin despliegue (hay ferias en curso). Todo commiteado local: 5 commits,
uno por tarea. La evidencia de cada comando está en `verificacion.txt` (32 bloques cerrados: 3 rojos
previstos + 29 verdes). **No hubo bloqueos**: `bloqueo.md` no existe.

## Tarea 1 — arnés sin Laravel + caracterización de la lógica

| Verificación | Exit | Resultado |
|---|---|---|
| Rojo (arnés inexistente) | 1 | `Error: …/e2e/harness.config.ts does not exist`, **0 tests ejecutados** |
| Verde: arnés ×2 seguidas | 0 | `9 passed` (7,9 s) + `9 passed` (27,0 s) |
| Verde: TSC raíz + `e2e/` | 0 | sin salida de `tsc` |

Archivos nuevos: `e2e/harness.config.ts`, `e2e/harness/terreno/{index.html,main.tsx,vite.config.mjs}`,
`e2e/harness/tests/{datos.ts,scanner-logica.spec.ts}`; `e2e/tsconfig.json` (+`harness/**/*.ts`).
Commit `f7d7458`. Controles post-commit: las 7 rutas exactas y el árbol limpio, ambos 0.

## Tarea 2 — componentes muni + `muni-react.css` + ficha y formulario

| Verificación | Exit | Resultado |
|---|---|---|
| Rojo (`-g "T2 ·"`) | 1 | **8 failed, 0 passed** (2 estáticos + 6 de DOM) |
| Verde: arnés completo | 0 | `17 passed` (9 T1 + 8 T2) |
| Verde: TSC raíz + `e2e/` | 0 | — |
| Verde: `npm run build` | 0 | `✓ built in 2.95s` |
| Verde: PIEL (`TerrenoUsaShadcn…`) | 0 | `9 passed (23 assertions)` |
| Verde: guarda de lógica + guarda de hex | 0 | ningún bloque del diff se traslapa con la lógica; cero colores literales |

Nuevos: `resources/css/muni-react.css`, `resources/js/components/muni/` (13 componentes + `tonos.ts`).
Modificados: `resources/css/terreno.css` (**una** línea: `@import './muni-react.css';`),
`ResultadoFicha.tsx`, `FormularioVisita.tsx`. Commit `d3f9e6d`.
Medido: las iniciales conservan los colores del servidor (`rgb(13, 45, 26)` / `rgb(34, 197, 94)` /
borde `1px solid rgba(34, 197, 94, 0.267)`).

## Tarea 3 — cabecera y lector QR con muni-ui

| Verificación | Exit | Resultado |
|---|---|---|
| Control previo: ningún E2E lee el título/tooltip de `/feria` | 0 | sin coincidencias |
| Rojo (`-g "T3 ·"`) | 1 | **11 failed, 0 passed** |
| Guardia T3g **antes** del cambio | 0 | `1 passed` |
| Verde: arnés completo | 0 | `29 passed` (9 T1 + 8 T2 + 11 T3 + 1 T3g) |
| Verde: TSC raíz + `e2e/` | 0 | — |
| Verde: `npm run build` | 0 | `✓ built in 2.35s` |
| Verde: PIEL | 0 | `9 passed (23 assertions)` |
| Verde: guarda de lógica + `ftab-*` + cero hex | 0 | — |

Modificados: `CascaraTerreno.tsx` (cabecera, franja, escudo sobre placa, solapas, chip oculto bajo
640 px, `aria-label` del enlace al panel), `pages/Terreno/Scanner.tsx` (imports y JSX), y el bloque
T3 del spec. Commit `f481eee`.
El bloque de lógica del `Scanner` (base l.16-343) quedó **byte a byte idéntico** (verificado con
`diff`): solo cambiaron los imports de presentación y el JSX.

## Tarea 4 — WCAG 2.2 AA con axe (guardia)

| Verificación | Exit | Resultado |
|---|---|---|
| `-g "T4 ·"` | 0 | `9 passed` — 8 combinaciones estado × paleta **sin violaciones** de axe |
| Suite completa + TSC | 0 | `38 passed` + TSC 0 |

Sin paso `--rojo` (no se puede garantizar un rojo de axe; la Tarea lo declara guardia, no TDD).
Nuevo: `e2e/harness/tests/scanner-a11y.spec.ts`. Commit `cf9bc81`.
Medido: el botón primario trae `--muni-accent` (`rgb(245, 158, 11)` oscuro / `rgb(15, 118, 110)`
claro) y la ficha `--muni-surface` (`rgb(17, 22, 32)` / `rgb(255, 255, 255)`): las dos paletas
llegan a los componentes nuevos.

## Tarea 5 — capturas de revisión

| Verificación | Exit | Resultado |
|---|---|---|
| `capturas` con `CAPTURAS_DIR` | 0 | `10 passed` + 10 PNG en `/home/cesar/Dev/reports/muni/feria-qr-muniui/` |

Nuevo: `e2e/harness/capturas/capturas.spec.ts`. Commit `a6986ff`. Las PNG **no** se commitean.
Las 10 se **abrieron y miraron** una por una (líneas abajo).

### Las 10 capturas, una por una

1. `scanner-390x844-oscuro-1-normal.png` — Estado normal en oscuro: franja de 7 colores, escudo
   cargado sobre su placa clara, título en una línea, «Ayuda», avatar «FI»; el marco de la cámara
   con esquinas ámbar, «Activar cámara» primario y el campo de búsqueda. **La cabecera cabe en
   390 px**: no hay control cortado ni desborde.
2. `scanner-390x844-oscuro-2-qr-valido.png` — QR válido: aviso verde con **ícono de visto + título
   + detalle** (texto, no solo color), ficha con iniciales «AP», insignia «AL DÍA» con punto y
   texto, y las cuatro filas de datos. Cabecera intacta.
3. `scanner-390x844-oscuro-3-qr-invalido.png` — QR inválido: aviso rojo con el **glifo octógono con
   cruz del tono `danger`** + el texto del servidor, sin ficha. El aviso flotante repite el mensaje.
   Cabecera intacta.
4. `scanner-390x844-oscuro-4-sin-conexion.png` — Sin conexión: «1 visita pendiente de sincronizar.»
   y el aviso «Conexión ausente…». Cabecera arriba del todo, sin banda.
5. `scanner-390x844-claro-1-normal.png` — Estado normal en **claro**: los mismos componentes salen de
   la paleta clara (acento teal, esquinas teal, placa del escudo blanca). La cabecera cabe.
6. `scanner-390x844-claro-2-qr-valido.png` — QR válido en claro: aviso verde con ícono y título,
   insignia «AL DÍA», `<select>` nativo en blanco, «Nueva búsqueda» teal. Sin desbordes.
7. `scanner-390x844-claro-3-qr-invalido.png` — QR inválido en claro: aviso rojo con el glifo del
   tono y el texto del servidor. Cabecera intacta.
8. `scanner-390x844-claro-4-sin-conexion.png` — Sin conexión en claro: contador de pendientes y
   aviso «Conexión ausente…». Cabecera arriba del todo.
9. `scanner-1280x800-oscuro-1-normal.png` — Escritorio en oscuro: **las 4 solapas visibles** (la
   activa con subrayado ámbar), el chip «Fiscalizadora Demo» a la vista, sin desborde horizontal.
10. `scanner-1280x800-claro-1-normal.png` — Escritorio en claro: lo mismo en la paleta clara. Sin
    desborde.

Las 10 tienen el escudo **real** cargado (`logo-graneros.png` del servidor, `naturalWidth > 0`) y los
avisos/insignias muestran **texto + ícono**, nunca solo color.

## Verificación final

| Verificación | Exit | Resultado |
|---|---|---|
| Arnés completo | 0 | `38 passed` (23,2 s) |
| Control `--list` (sin `CAPTURAS_DIR`) | 0 | `Total: 38 tests in 3 files`, ningún test de capturas |
| TSC raíz + `e2e/` | 0 | — |
| `npm run build` | 0 | `✓ built in 2.90s` |
| PIEL | 0 | `9 passed (23 assertions)` |
| Alcance (diff vs `d2f175f`) | 0 | exactamente las **30 rutas** del plan, ni una más |
| Árbol sin cambios ni sin seguimiento (fuera de `.superpowers/`) | 0 | limpio |
| `terreno.css` | 0 | una sola línea agregada: `+@import'./muni-react.css';` |
| Control `--help` de los escáneres | 0 | los dos aceptan `--base` |
| `red-team-fuzzer --base d2f175f .` | 0 | 30 archivos analizados · **0 ALTO, 0 MEDIO** |
| `universal-pattern-detector --with-semgrep --base d2f175f .` | 0 | 21 archivos · **0 ALTO, 0 MEDIO**, 3 BAJO |

Los 3 BAJO del detector de patrones **no se corrigieron, a propósito**: (1) el `switch` de 4 ramas
del glifo de `MuniAviso` y (2) los 6 «parámetros» de `MuniAviso` son un componente de React que
recibe un objeto de props, no una firma que crezca; el plan los evaluó explícitamente y decidió
**no** introducir un Strategy/Builder (sería ceremonia sin un segundo consumidor). (3) el archivo
`Scanner.tsx` mide 479 líneas, menos que las 487 de la base: es la lógica que el plan declara fuera
de alcance, no algo que este plan deba extraer.

## Pantallas que heredan la cabecera sin capturas: Puestos, Registro, Historial

`CascaraTerreno` es compartida: en las tres cambian la cabecera (`h-13`→`h-14`, franja, escudo con
placa, solapas muni), el desplazamiento del contenido (`mt-24`→`mt-[108px]`) y el chip del usuario se
oculta bajo 640 px. Ninguna de las 10 capturas las muestra: **la aprobación de las capturas no
aprueba esas tres pantallas.**

## Deudas

1. **Documentación que queda desactualizada y este plan no puede tocar:**
   `resources/css/terreno.css:1-25` y el docblock de
   `tests/Feature/TerrenoUsaShadcnSobreTokensMunicipalesTest.php:20-23` siguen diciendo que la app de
   terreno se compone de los «PRIMITIVES de shadcn»; el Scanner y la cabecera ya usan
   `components/muni`.
2. **Al imprimir, la cabecera de terreno desaparece:** el paquete aplica
   `.muni-topbar { display: none !important }` en `@media print`
   (`vendor/muni-graneros/laravel-muni-ui/resources/css/muni-ui.css:477-480`).
3. **`EntradaFoto` y `BotonInstalar` quedan fuera de alcance:** el botón de vista previa de
   `EntradaFoto.tsx:65-68` (`p-1`, sin mínimo) mide menos de 44×44 con una foto cargada, y ese estado
   («con foto») no se prueba en el arnés; `BotonInstalar` (`ui/button`, `outline-none`) no muestra el
   foco y solo aparece cuando el navegador ofrece instalar, cosa que el arnés no simula. Ambos se
   excluyen de forma explícita con `data-fuera-alcance`.
4. **El resto de las pantallas con `ui/button` e `ui/input` sigue con `outline-none`** (foco
   invisible): el fallo de foco de la base que esta pantalla arregla (WCAG 2.4.7) sigue en Puestos,
   Registro, Historial, `EntradaFoto` y `BotonInstalar`.
5. **`muni-react.css` es una copia a clases** de reglas que en el paquete viven dentro de Blade
   (`laravel-muni-ui` no trae React). Puede derivar del paquete en la próxima versión sin que nada
   avise. Lo correcto a mediano plazo es extraer `muni-ui-react` en el paquete (fuera de alcance).
6. **El arnés no corre en CI:** protege localmente y en la revisión, pero un cambio futuro puede
   romperlo sin que GitHub lo note. Sumarlo es tocar `.github/` (fuera de alcance).
7. **La solapa «Historial» queda fuera de pantalla a 390 px** en las capturas de móvil: la barra de
   solapas es `overflow-x: auto` (se desplaza con el dedo). Es el comportamiento del base, no una
   regresión, pero conviene que César lo confirme en el teléfono.

## Desvíos del plan

1. **`e2e/harness/capturas/capturas.spec.ts`: una línea agregada** —
   `await page.evaluate(() => window.scrollTo(0, 0));` antes de cada captura. Motivo: el flujo «sin
   conexión» baja la página (hay que pulsar «enviar visita») y la captura de página completa se ancla
   al scroll actual, así que la cabecera fija aparecía flotando a ~105 px con una banda vacía encima.
   Con el scroll arriba, la imagen es lo que ve el fiscalizador al abrir la app. Se detectó al
   **mirar** las capturas, no en los tests; no cambia el producto ni ningún otro archivo.
2. **Sin otros desvíos.** Los 30 archivos del diff son exactamente los que el plan nombra, los
   `data-tour`, los `htmlFor`, el `maxLength`, los `data-testid`, los roles y los textos de negocio
   quedan como estaban (T1 los caracteriza y sigue en verde).

## Suites que NO corren acá (van en GitHub sobre el commit publicado)

Pest completo (incluye `TerrenoDataTourTest`, `FiscalizacionFotoTest`, `RegistroPuestoTest`,
`TerrenoSinLivewireNiAdminTest`, `AdminFeriaRetiradoTest`, `CandadosDelEcosistemaTest`), PHPStan
nivel 8 y el job `e2e` (con `accesibilidad.spec.ts` sobre la pantalla real en oscuro). Este plan no
publica: lo hace el coordinador cuando corresponda.
