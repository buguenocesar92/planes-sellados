# A11y etapa 2, lote B (WCAG 2.2 AA) — 2026-11-07

Método: Playwright (playwright-core 1.64.1, Chromium) contra build con PUBLIC_USAR_EMULADORES=true y PUBLIC_FUNCIONES_ACTIVAS=true, emuladores en 8796/9796/5796/4796 bajo flock `/tmp/claude-1000/emulador-a11y-b.lock`, config y copias de functions FUERA del repo (MFA del servidor apagado con un `.env.local` de la copia, solo laboratorio). axe-core 4.14.0. Sin tema oscuro por diseño (no evaluado). No se tocó el 8380 ni `ferias-demo-firebase`. Capturas y JSON crudos: esta carpeta (`*.png`, `*.json`). Scripts: scratchpad de la sesión (`.../scratchpad/b/`).

## Alcance real
| Pantalla | Escritorio 1280x800 | Móvil 390x844 | Estado |
|---|---|---|---|
| Gestión de usuarios y permisos (rama permisos) | si | si | verificada |
| Gestión de puestos con `aria-disabled` | si | si | verificada |
| Plantillas (Duplicar, Crear desde plantilla, Guardar, vista previa) | si | si | verificada |
| Reportes y exportación | solo una carga manual de prueba (devs) | no | NO VERIFICADA (ver lagunas) |

## Hallazgos (severidad, criterio, archivo:línea)
| # | Hallazgo | Criterio WCAG 2.2 | archivo:línea | Sev. |
|---|---|---|---|---|
| P1 | Foco de «Crear feria», «Cancelar», «Cerrar»: anillo `ring-2` sin color explícito = azul 50 % (rgba 59,130,246,.5). Pixel medido junto al botón: rgb(191,214,250) sobre blanco, aprox. 1,5:1. Los campos sí usan `ring-blue-600` (rgb 37,99,235). | 1.4.11 Contraste no textual (indicador de foco) | `plantillas/app/src/components/CopiarFeria.jsx` constante `BOTON` (~l.32-35) | Mayor |
| P2 | Borde de los campos del diálogo `border-slate-300` = rgb(203,213,225) sobre blanco = 1,48:1. El campo no se distingue sin el foco. | 1.4.11 | `CopiarFeria.jsx:36` (`CAMPO`) | Mayor |
| P3 | Errores de validación («Escribe un nombre…», fecha) en `<p role="alert">` pero el campo no lleva `aria-invalid` ni `aria-describedby` (medido: null en ambos) y el foco queda en el botón enviar. Se anuncia, pero no se asocia. | 3.3.1 Identificación de errores; 1.3.1 | `CopiarFeria.jsx:236` (y campos 190-225) | Menor |
| P4 | Tras crear/guardar con éxito el diálogo se cierra y el foco cae en `body` (escritorio); en móvil, tras Esc en «Crear desde plantilla» el disparador (menú lateral) ya no existe y el foco queda perdido. El toast «Feria creada correctamente» sí es `role=status` (Snackbar.jsx:132). | 2.4.3 Orden del foco | `CopiarFeria.jsx:132,144` + `GestionFerias.jsx` (manejador `onListo`/`onCerrar`) | Menor |
| P5 | En la rama plantillas, un admin SIN permisos ve «Duplicar», «Plantilla» y «Crear desde plantilla» habilitados (sin `disabled`/`aria-disabled`/motivo). El servidor rechaza; la UI no lo explica. (La integración posterior dice añadir `puede(crear_feria)`: confirmar allí.) | 3.3.4 / 4.1.2 (informativo, funcional) | `CopiarFeria.jsx` / `GestionFerias.jsx` botones de copia | Menor |
| U1 | Escritorio: botones de acción de la fila (editar, eliminar) miden 16x16 px y el botón de estado «Activo» 53x16. En móvil son botones grandes (OK). | 2.5.8 Tamaño del objetivo (mínimo) | `GestionUsuarios.jsx` columna ACCIONES (tabla de escritorio) | Mayor |
| U2 | Casillas de permisos 13x13 px en el diálogo de edición; la etiqueta completa mide 45 px de alto y es clicable, así que el objetivo efectivo cumple. | 2.5.8 (cumple por la etiqueta) | `GestionUsuarios.jsx` diálogo de edición | Menor |
| U3 | «Nuevo usuario» valida solo con la validación nativa del navegador (`:invalid`, mensaje "Please fill out this field."); no hay texto de error propio ni `aria-invalid`. | 3.3.1 | `GestionUsuarios.jsx` diálogo de alta | Menor |
| G1 | Gestión de puestos: «Abrir jornada de venta de hoy» 160x21, filtros Molino/Tranque/Disp./Vend. 21 px de alto, «Eliminar» 22 px; en móvil «Selección Múltiple» 53x22 y filtros 20 px. Pestaña de puestos y las mismas alturas en las dos variantes (permiso parcial y sin permisos). | 2.5.8 | `GestionPuestos.jsx` barra de filtros/acciones (puestos pre-existentes; no son de la rama) | Mayor |
| G2 | 200 puestos por página son 200 paradas de Tab; en 60 Tab nunca se sale de la grilla y no hay enlace de salto. | 2.4.1 Evitar bloques | `GestionPuestos.jsx` grilla | Menor |
| G3 | `aria-label` de un puesto libre omite el estado («I 3, puesto 3 impar»); el vendido sí lo dice. Con permiso faltante el motivo se anuncia por `aria-describedby` (sr-only). | 1.3.1 / 4.1.2 | `GestionPuestos.jsx` (PuestoButton) | Menor |
| X1 | axe: `heading-order` (h3 sin h2) en tarjetas de feria y `region` (moderate) por la etiqueta fija `v3.25.0`; pre-existentes. | 1.3.1 (best-practice) | `GestionFerias.jsx` tarjetas; `Layout`/versión | Menor |
| X2 | Selector de fecha: la 4.ª parada de Tab (icono del calendario del navegador) no muestra foco. Comportamiento nativo de Chromium. | 2.4.7 (nativo) | `CopiarFeria.jsx` input `type=date` | Menor |

Positivo con evidencia: `aria-disabled` de los puestos es enfocable, tiene contorno nativo visible y Enter/clic produce el aviso vivo «Te falta el permiso «Registrar Ventas»…»; el diálogo de usuarios, edición, eliminación, comprobante, guardar plantilla, duplicar y crear desde plantilla: `role=dialog`, `aria-modal`, nombre, foco dentro, 30 Tab sin salir, Shift+Tab dentro, Esc cierra y el foco vuelve al disparador (escritorio; ver P4 para móvil); sin scroll horizontal en ninguna vista (scrollX=0); sin elementos tapando el foco (`tapado=0`); «Acceso restringido» en `/usuarios/` para admin sin permiso (texto, no solo color).

## Recorrido por teclado
- Usuarios: 28 paradas (escritorio) y 26 (móvil), todas con `:focus-visible` e indicador; sale del documento sin trampa.
- Ferias (plantillas): 39 / 33 paradas, mismo resultado. Diálogo de copia: orden Cerrar, Nombre, Fecha(3 segmentos + icono), Cancelar, Crear.
- Gestión de puestos: 60 paradas sin llegar al final (G2).
- Estados interactivos medidos por píxel (reposo/hover/foco/activo): «Duplicar» 8,03/6,65/8,03/6,65; «Crear feria» 5,23/6,74/5,23/6,74 (blanco sobre azul); «Cancelar» 9,54/8,52/9,54/8,52. Contraste del texto bien; el problema es el anillo (P1). Capturas `estado-*`.

## Contraste (estilos computados, alfa compuesto)
Usuarios: mínimo 4,51:1, 0 fallos (137/140 nodos). Gestión de puestos: fallos solo en controles deshabilitados (exentos) y un falso positivo (avatar con degradado). Plantillas: los «fallos» son botones con degradado (blanco sobre blanco computado = falso positivo; axe los marca incompletos). Medido por píxel: Plantilla 7,46; Duplicar 8,03; Editar 5,48; Crear feria 5,23. Botones degradado Dashboard/Puestos/Inscritos: NO medidos por píxel.

## axe-core (wcag2a/aa/21/22aa + best-practice)
0 violaciones serias o críticas en todas las vistas medidas. Solo `region` (moderate, etiqueta de versión) y `heading-order` (X1). Incompletas: `color-contrast` (degradados), `aria-valid-attr-value` (1, menú móvil; sin investigar). Detalle en `permisos-parcial*.json`, `puestos-permisos.json`, `plantillas.json`.

## Lo que NO pude verificar
- **Reportes (todo)**: solo una carga manual (devs, escritorio) que confirmó que levanta, que el reporte devuelve datos (10 ventas, 6 pagadas, 4 pendientes) y que hay gráfico + tabla. No ejecuté axe, teclado, móvil, contraste, 24x24, errores de filtros, Exportar con motivo, `prefers-reduced-motion`, ni admin/alcalde. Lectura estática de `Reportes.jsx`: tabla siempre visible con `caption`, región con `tabIndex=0`, errores con `aria-describedby`, `animation:false` en el gráfico, serie única azul, motivo condicional; sin evidencia de navegador.
- `prefers-reduced-motion` en usuarios, puestos y plantillas: no probado (CopiarFeria declara `motion-reduce:transition-none`, sin medir).
- Alta/edición real de usuarios por `adminGuardarUsuario`: no envié el formulario.
- Modo oscuro: fuera de alcance por diseño.
- Lector de pantalla real y 44 px de terreno: no probados. MFA del servidor apagado solo en el laboratorio; `.env*` del repo no se leyeron.
- Rama permisos: emuladores corrieron con sus functions pero el build del reporte no se probó allí.
