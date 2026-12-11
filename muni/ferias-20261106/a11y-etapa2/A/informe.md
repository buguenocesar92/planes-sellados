# A11y etapa 2, grupo A: matriz final, equivalencias de procedencia, catalogo de sectores (WCAG 2.2 AA)

Fecha 2026-11-07. Playwright (Chromium) contra emuladores propios, un build por rama con `PUBLIC_USAR_EMULADORES=true`
y `PUBLIC_FUNCIONES_ACTIVAS=true`. Config temporal fuera del repo, puertos Firestore 8791 / Auth 9791 / hub 4791 / estatico 5891,
candado `/tmp/claude-1000/emulador-a11y-a.lock`, `-Xmx1g`. No se toco el 8380 ni `ferias-demo-firebase`. Repos sin cambios (git status limpio en los 3).
Ramas: matriz `feature/claude-matriz-final-20261106` (334e487), equivalencias `feature/claude-vp-equivalencia-procedencia-20261106` (f3ee076),
sectores `feature/claude-vp-catalogo-sectores-20261106` (8d6d158). axe-core 4.14.0 (wcag2a/aa, 21, 22aa, best-practice).
Panel sin tema oscuro (se mide en claro). Cuerpo con `zoom: 0.8` (Layout.astro:102): los tamanos "renderizados" son 0.8 de los declarados.

## Capturas (esta carpeta)
`{matriz,equivalencias,sectores}-{desktop,movil}-claro-*.png` (editor, dialogo, resumen, validacion, error, lista, puestos, paleta...) y recortes
de los cuatro estados `*-{reposo,hover,foco,activo}.png`. Oscuro: solo `matriz-desktop-oscuro-editor.png` (preferencia del SO; el panel no cambia, por diseno).

## Hallazgos

| # | Hallazgo | Criterio WCAG 2.2 | archivo:linea | Severidad |
|---|---|---|---|---|
| 1 | Al pulsar "Guardar equivalencias" (Enter/Espacio) el boton se deshabilita mientras guarda y el foco cae a `body`; al terminar no vuelve. | 2.4.3 Orden del foco | `app/src/components/EquivalenciasProcedencia.jsx:30,103` | Alta |
| 2 | Idem en "Guardar sectores": tras guardar, confirmar o bloqueo el foco queda en `body`; tras guardar con exito el dialogo cierra y el foco no vuelve al boton "Sectores" (Esc y X si vuelven). | 2.4.3 | `app/src/components/CatalogoSectores.jsx:253,256` | Alta |
| 3 | El aviso "Sectores guardados (version N)" sale por `Toast`, sin `role`/`aria-live`: no se anuncia (no aparecio en ningun `status/alert` del DOM). Es el unico feedback de exito y el foco esta perdido (hallazgo 2). | 4.1.3 Mensajes de estado | `app/src/components/Toast.jsx:11`; uso en `GestionFerias.jsx` (`mostrarToast("Sectores guardados`) | Alta |
| 4 | Anillo de foco de inputs/selects de la matriz = `amber-400` (#fbbf24) sobre blanco: 1.67:1; 123 de 150 paradas del recorrido lo usan. Borde de campo `slate-200` sobre blanco 1.24:1. | 1.4.11 Contraste no textual | `app/src/components/MatrizPrecios.jsx:11` | Media |
| 5 | Checkbox "No aplica" 10x10 px renderizados (x39) y chips de rubro/procedencia y botones "Agregar" de 18 px de alto. | 2.5.8 Tamano del objetivo (minimo) | `MatrizPrecios.jsx:161-168,188,190,196,198` | Media |
| 6 | `<label>` anidado: `CampoRegla` envuelve otro `<label>` (39 casos); el nombre accesible del precio es "PRECIO / No aplica". axe no lo marca. | 1.3.1 / 4.1.2 | `MatrizPrecios.jsx:4-9,161` | Media |
| 7 | El error de validacion de la matriz es texto (7.6:1, `role=status`) pero no marca el campo (`aria-invalid` y `aria-describedby` nulos). Idem errores del catalogo de sectores (`role=alert`, 17:1): citan "sector 1/2" en texto, sin enlazar el campo. | 3.3.1 Identificacion del error | `MatrizPrecios.jsx:203-205`; `CatalogoSectores.jsx:237-242` | Media |
| 8 | `ul role="status"` de advertencias: rol no permitido en `ul` (axe `aria-allowed-role`). | 4.1.2 | `EquivalenciasProcedencia.jsx:88` | Baja |
| 9 | Equivalencias vive en un contenedor con scroll propio `max-h-[35%]`: 155 px visibles (193 de contenido) en 1280x800 y 183 (229) en 390x844. | 1.4.10 Reflujo (usabilidad) | `GestionFerias.jsx:2316` | Baja |
| 10 | Targets de 35.2 px renderizados (44 declarados x zoom 0.8) en dialogo de sectores, `BotonSector`, `ConfirmModal`; "Sectores" 66x29. Cumplen 24 px; no cumplen los 44 de terreno. | 2.5.8 (AA ok) / criterio interno 44 | `CatalogoSectores.jsx:14-16`; `BotonSector.jsx:7`; `ConfirmModal.jsx:143,150`; `Layout.astro:102` | Baja |
| 11 | Seleccion del `BotonSector` solo por relleno de color + `aria-pressed` (sin marca no cromatica salvo sombra). El chip si lleva letra. | 1.4.1 Uso del color | `BotonSector.jsx:10-13` | Baja |
| 12 | Textos de 10-11 px declarados (8-8.8 renderizados) con `slate-500` 4.76:1: cumple el numero, legibilidad justa. | 1.4.3 (cumple) | `MatrizPrecios.jsx:6,45,177` | Baja |
| 13 | Matriz ancha (`min-w-[1160px]`) con scroll horizontal en 390 px. | 1.4.10 (tabla de datos, discutible) | `MatrizPrecios.jsx:98,103` | Baja |
| 14 | Con sectores gestionados, controles deshabilitados sin `aria-describedby` hacia el aviso; 2 botones deshabilitados sin texto/aria-label visible al DOM. | 1.3.1 / 4.1.2 | `GestionFerias.jsx:2125-2182` | Baja |
| 15 | Heredado, no atribuible a las ramas: a 1280x800 la columna "Agenda de pagos" se superpone a "Informacion General" (ver `matriz-desktop-claro-editor.png`); axe `heading-order` y `region` (version fija "v3.25.0") en las 3 pantallas. | 1.4.10 / best-practice | layout del editor y `Layout.astro` | Baja |

Sin hallazgo (verificado OK): boton "Cargar matriz oficial" y su flujo; `ConfirmModal`; paleta de sectores; foco de `BotonSector`; reduced-motion.

## Recorrido por teclado y cuatro estados
- **Matriz.** Boton "Cargar matriz oficial (nov. 2026)": Enter abre `alertdialog`, foco inicial en "Cancelar", Tab/Shift+Tab ciclan solo entre los 2 botones (trampa), Esc cierra y devuelve el foco al boton, el editor sigue abierto. "Cargar en el editor" -> `role=status` con "39 reglas. Aun no esta guardada" (8.75:1); foco se queda en el boton. Recorrido de 150 paradas desde el boton: 0 sin foco, 0 tapadas, 0 fuera de vista en escritorio (13 fuera de vista en movil, dentro del scroll interno), 0 caidas a body.
  Estados (reposo/hover/foco/activo) boton oficial: texto #92400e sobre #fff 7.09, hover #fffbeb 6.84, activo 6.84, foco outline amber-700 (anillo 4.15 escritorio / 4.98 movil vs fondo). Dialogo: Cancelar 9.45/8.40/foco UA #101010 17.4; Confirmar #fff sobre #b45309 5.02. "+ Regla" 5.02, hover 7.09. "Eliminar regla" 7.58, hover 5.30.
- **Equivalencias.** Select con etiqueta asociada, Flechas cambian valor; Tab llega a "Guardar equivalencias". Select: 10.35, anillo emerald-700 5.48 (foco/activo). Guardar: #fff sobre #047857 5.48, hover 7.68. Error (mock) `role=alert` 6.47; exito `role=status` 5.48. Foco cae a body (hallazgo 1).
- **Sectores.** Dialogo `role=dialog`, `aria-modal`, nombre desde h2; foco inicial en "Cerrar"; ciclo de 18 elementos sin escapar; Esc y X cierran y devuelven foco a "Sectores". Boton lista 5.49 / hover 4.72 / foco UA 15.6. Campo: borde #94a3b8 (2.56:1 sobre blanco, pero el campo tiene etiqueta y anillo blue-700 6.7:1 al foco). Guardar #fff sobre #1d4ed8 6.70, hover 8.72. `BotonSector`: seleccionado 6.70, no seleccionado 11.87, chip 5.48; Espacio y Enter seleccionan.
- Movil 390x844: sin desborde horizontal de pagina en las tres (scrollWidth 390); mismos resultados.

## Contraste por pixel (valores medidos)
Pixel y calculo coinciden en todos los casos medidos (tabla arriba). Paleta de sectores, chip con texto blanco: azul 6.70, verde 5.48, ambar 5.02, violeta 7.10, rosa 6.29, cian 5.36, gris 10.35. Etiquetas matriz `slate-500` 4.76; resumen oficial #78350f sobre #fffbeb 8.75; validacion #991b1b sobre #fef2f2 7.60.

## axe-core
Matriz (editor, tras cargar, dialogo): `heading-order` (moderate, 1), `region` (moderate, 1); dialogo sin violaciones. Equivalencias: ademas `aria-allowed-role` (minor, `ul[aria-live=polite]`). Sectores: lista `heading-order`, `region`; dialogo (con y sin error) y editor con sectores gestionados sin violaciones; grilla de puestos solo `region`. Movil identico.

## Reduced motion
Con `prefers-reduced-motion: reduce`: animacion del `ConfirmModal` 0.2 s -> 1e-05 s (global.css:103), transiciones de boton 1e-05 s en las 3 pantallas. Sin reduce: 0.2 s. OK.

## Lo que no pude verificar
- Cloud Functions real: no se levanto emulador Functions (5791); `adminGuardar*` se simulo interceptando la red. El sufijo "[400]" del mensaje de error viene del mock, no se reporta.
- CSP/headers de `firebase.json`: el estatico propio no los aplica.
- Advertencias de equivalencias (`text-alerta`) nunca se dispararon con la semilla (1 sola procedencia editable): su contraste y anuncio sin medir. Estado `habilitado=false` ("Disponible al activar el plan Blaze") sin medir: build solo con funciones activas.
- Boton "Cargar matriz oficial" deshabilitado (sin sectores): no se alcanzo ese estado; Esc dentro del editor de feria (si cierra y pierde cambios) no medido.
- Lector de pantalla real, zoom 200 %/320 px, espaciado de texto, `tapados` del recorrido de equivalencias (12 en escritorio, sin interpretar: recorre calendario y modal).
- Solo claro; el tema oscuro no existe. Un solo run por pantalla, datos sinteticos.
