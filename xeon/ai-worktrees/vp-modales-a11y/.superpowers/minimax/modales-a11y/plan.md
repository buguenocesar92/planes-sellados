# Plan modales-a11y — los modales de Dashboard, Gestión de Ferias y Gestión de Puestos son diálogos reales

Repo: venta-puestos (Municipalidad de Graneros). Rama `bugfix/claude-modales-a11y-20261127`, base develop `83a742a5`.
Norma: WCAG 2.2 AA 2.1.1 (teclado), 2.1.2, 2.4.3 (orden del foco), 4.1.2 (nombre, función, valor); Decreto N°1/2015 SEGPRES.

Regla de oro del cambio: NO cambian textos visibles, clases CSS, estructura del DOM (ni un nodo más ni uno menos)
ni lógica de negocio. Solo se añaden atributos (`role`, `aria-*`, `id`, `type="button"`) y el comportamiento de
`useDialogoModal` (app/src/lib/dialogoModal.js, que NO se toca).

## Diagnóstico

Reproducido el 2026-11-27 con los tests de aceptación de este plan copiados temporalmente al worktree
(`env -C app npx vitest run tests/unit/panelDialogo.test.jsx tests/unit/dashboardModalesDialogo.test.jsx tests/unit/gestionFeriasModalesDialogo.test.jsx tests/unit/listaPreciosModalDialogo.test.js`):
11 fallan y 1 pasa (el que solo comprueba que el recorte de fuente existe), con
`Unable to find role="dialog" and name "<título>"` en los ocho modales montables, `Failed to resolve import
PanelDialogo.jsx` y `la X no declara aria-label="Cerrar"`. Es decir: los modales se abren, pero no exponen rol de
diálogo, y sin el hook no atrapan el foco ni cierran con Esc.

El patrón correcto ya existe: `useDialogoModal` (app/src/lib/dialogoModal.js:34) con pila de diálogos; lo usan
`DialogoFeria` (GestionFerias.jsx:443-466), `SinCobroDialogo` (Dashboard.jsx:571), `DialogoCodigoGeneral`
(Dashboard.jsx:2188) y 15 componentes más.

Modales sin diálogo, verificados línea a línea (son 9, como decía la auditoría; cambian detalles):

| # | Archivo:línea del overlay | Panel (línea) | Título (línea) | Componente / forma | X del encabezado |
|---|---|---|---|---|---|
| 1 | Dashboard.jsx:157 | 158 | `<h2>` Modo Presentación (172) | `PantallaSelectorModal` (125) | 175-182, SIN nombre |
| 2 | Dashboard.jsx:326-327 | 328 | `<h2>` Ventas de {usuario} (342) | `VentasUsuarioModal` (278, exportado, `React.memo`, sigue montado con `isOpen=false`: retorno temprano en 292 DESPUÉS de sus hooks) | 350-354, SIN nombre |
| 3 | Dashboard.jsx:1159-1160 | 1161 | `<h2>` Verificar Pagos (1180) | `VerificarPagosModal` (647) | ya tiene `aria-label="Cerrar Verificar Pagos"` (1184-1199): NO tocar |
| 4 | Dashboard.jsx:1942 | 1943 | `<h2>` Registro de Ventas (1962) | `RegistroVentasModal` (1730) | 1966-1973, SIN nombre |
| 5 | Dashboard.jsx:3591 | 3592 | `<h2>` Exportar Datos (3594) | en línea dentro de `Dashboard` (`showExportModal`) | ya tiene `aria-label="Cerrar exportación"` (3605): NO tocar |
| 6 | GestionFerias.jsx:2820-2821 | 2822 | `<h2>` Asignar Vendedores (2825) | en línea (`showAsignarModal`) | 2828-2832, SIN nombre |
| 7 | GestionFerias.jsx:2952-2953 | 2954 | `<h2>` Exportar Datos (2968) | en línea (`showExportModal`) | 2972-2979, SIN nombre |
| 8 | GestionFerias.jsx:3079 | 3080 | `<h3>` Tu Código de Autorización (3095) | en línea (`showCodigoModal`; se re-renderiza cada segundo) | 3099-3103, SIN nombre |
| 9 | GestionPuestos.jsx:1494 | 1495 (panel lateral `fixed inset-y-0 right-0`) | `<h2>` Lista de Precios (1499-1509) | `ListaPreciosModal` (1475) — **UI MUERTA**: nadie llama `setShowListaPrecios(true)` (solo 2273 y 4980); no exportado | 1510-1518, SIN nombre |

Diferencias con el informe de auditoría:
- Las X sin nombre son 7, no 3: Dashboard 175, 350, 1966; GestionFerias 2828, 2972, 3099; GestionPuestos 1510. Las de
  Verificar Pagos y del exportar del Dashboard YA tienen nombre propio y hay tests que lo fijan.
- Dentro del modal 2 hay otro botón solo-ícono sin nombre: la X que limpia el buscador (Dashboard.jsx:377-384). Se
  nombra `Limpiar búsqueda` en la Tarea 2.
- El modal 9 es inalcanzable para un usuario; se corrige igual (costo mínimo) y se fija por fuente, no por montaje.
- No hay más: el resto de los `fixed inset-0` de app/src/components ya tiene `role="dialog"`/`alertdialog`.

Por qué NO basta llamar al hook dentro de cada componente:
- El efecto de `useDialogoModal` corre UNA vez, al montar (`[]`). En los modales 5-8 (JSX en línea dentro de un
  componente siempre montado) y en el 2 (montado con `isOpen=false`) el contenedor no existe al montar: el hook
  quedaría inerte para siempre.
- En el 9, llamar al hook después de `if (!isOpen) return null` haría que al cerrar React descartara los hooks sin
  correr la limpieza: el listener y la entrada de la pila quedarían colgados y NINGÚN otro diálogo volvería a
  cerrar con Esc.
- Solución única para los 9: un componente `PanelDialogo` que ES el `<div>` del panel y se monta solo mientras el
  modal está abierto (igual que `DialogoFeria`, pero sin clases fijas).

Ensayo previo (en una copia fuera del repo, con la implementación de este plan): los 15 tests nuevos pasan y, de los
173 archivos de `tests/unit` que mencionan Dashboard, GestionFerias, GestionPuestos o el hook (1.532 tests), no falla
ninguno por el cambio (los dos únicos fallos, `listadoFeriasTenant` y `listadoUsuariosTenant`, usan `git grep` y la
copia no era un repositorio git). **No hay tests preexistentes que modificar.**

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **Sí**: Decorator.
Patrón: Decorator (https://refactoring.guru/es/design-patterns/decorator). Regla de conveniencia: «Se aplica cuando necesites asignar funcionalidades adicionales a objetos durante el tiempo de ejecución sin descomponer el código que utiliza esos objetos.» Un Decorator ligero (componente envoltorio) da la semántica de diálogo a nueve paneles sin tocar su aspecto; cablear el hook en cada sitio no funciona porque el panel no existe al montar.

- **Extract Component / Decorator ligero**: `PanelDialogo` envuelve el panel existente y le añade semántica y
  comportamiento de diálogo sin cambiar su interfaz visual (mismas clases, mismo `<div>`).
- **Remove Duplication**: un solo punto (`PanelDialogo` → `useDialogoModal`) en vez de nueve cableados manuales.
- No se refactoriza `DialogoFeria` ni los modales que ya llaman al hook directamente (fuera de alcance).

## Tarea 1 — Componente `PanelDialogo` y ayuda de test común

Constructor: haiku

Archivos a crear (ninguno existe hoy):
- `app/src/components/PanelDialogo.jsx`
- `app/tests/helpers/dialogo.js`
- `app/tests/unit/panelDialogo.test.jsx`

Tests de aceptación — `app/tests/helpers/dialogo.js` (copiar literal):

```js
// app/tests/helpers/dialogo.js — plan modales-a11y; no modificar sin el arquitecto.
// Contrato común de un diálogo modal (WCAG 2.2 AA 2.1.1, 2.1.2, 2.4.3, 4.1.2): rol y nombre, foco inicial
// dentro, Tab atrapado en los dos sentidos, Esc cierra y el foco vuelve al disparador.
import { expect } from "vitest";
import { screen, within } from "@testing-library/react";

const ENFOCABLES =
  'a[href], button:not([disabled]), input:not([disabled]), select:not([disabled]), textarea:not([disabled]), [tabindex]:not([tabindex="-1"])';

/** La X del encabezado: el primer botón con ese nombre, solo ícono y con el ícono oculto al lector. */
export function comprobarEquis(dialogo, nombre = "Cerrar") {
  const equis = within(dialogo).getAllByRole("button", { name: nombre })[0];
  expect(equis.textContent.trim()).toBe("");
  expect(equis.getAttribute("aria-label")).toBe(nombre);
  expect(equis.querySelector("svg").getAttribute("aria-hidden")).toBe("true");
  return equis;
}

/**
 * @param {{ user: object, nombre: string|RegExp, disparador?: HTMLElement|null, equis?: string }} o
 *   `disparador`: el elemento que debe recuperar el foco al cerrar (omitir si el diálogo no nace de un clic).
 */
export async function comprobarDialogo({ user, nombre, disparador = null, equis = "Cerrar" }) {
  const dialogo = await screen.findByRole("dialog", { name: nombre });
  expect(dialogo.getAttribute("aria-modal")).toBe("true");
  expect(dialogo.contains(document.activeElement)).toBe(true);
  comprobarEquis(dialogo, equis);

  const enfocables = dialogo.querySelectorAll(ENFOCABLES);
  const primero = enfocables[0];
  const ultimo = enfocables[enfocables.length - 1];
  ultimo.focus();
  await user.tab();
  expect(document.activeElement).toBe(primero);
  await user.tab({ shift: true });
  expect(document.activeElement).toBe(ultimo);

  await user.keyboard("{Escape}");
  expect(screen.queryByRole("dialog", { name: nombre })).toBeNull();
  if (disparador) expect(document.activeElement).toBe(disparador);
}
```

`app/tests/unit/panelDialogo.test.jsx` (copiar literal):

```jsx
// @vitest-environment jsdom
// app/tests/unit/panelDialogo.test.jsx — plan modales-a11y, Tarea 1; no modificar sin el arquitecto.
// PanelDialogo: el panel de un modal como diálogo real (useDialogoModal) sin tocar sus clases.
import { describe, it, expect, afterEach } from "vitest";
import * as React from "react";
import { render, cleanup, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { comprobarDialogo } from "../helpers/dialogo.js";
import { __pilaDialogos } from "../../src/lib/dialogoModal.js";

globalThis.React = React;

const { default: PanelDialogo } = await import("../../src/components/PanelDialogo.jsx");

function Arnes({ bloqueado = false }) {
  const [abierto, setAbierto] = React.useState(false);
  return (
    <div>
      <button type="button" onClick={() => setAbierto(true)}>Abrir</button>
      {abierto && (
        <PanelDialogo tituloId="arnes-titulo" onCerrar={() => setAbierto(false)} bloqueado={bloqueado} className="bg-white p-4">
          <h2 id="arnes-titulo">Título de prueba</h2>
          <button type="button" aria-label="Cerrar" onClick={() => setAbierto(false)}>
            <svg aria-hidden="true" />
          </button>
          <input aria-label="Campo" />
          <button type="button">Último</button>
        </PanelDialogo>
      )}
    </div>
  );
}

afterEach(cleanup);

describe("PanelDialogo", () => {
  it("es un diálogo con nombre, atrapa el foco, Esc lo cierra y el foco vuelve al disparador", async () => {
    const user = userEvent.setup();
    render(<Arnes />);
    const disparador = screen.getByRole("button", { name: "Abrir" });
    await user.click(disparador);
    await comprobarDialogo({ user, nombre: "Título de prueba", disparador });
    expect(__pilaDialogos()).toBe(0);
  });

  it("es un <div> que conserva las clases recibidas y no añade otras", async () => {
    const user = userEvent.setup();
    render(<Arnes />);
    await user.click(screen.getByRole("button", { name: "Abrir" }));
    const dialogo = screen.getByRole("dialog");
    expect(dialogo.tagName).toBe("DIV");
    expect(dialogo.className).toBe("bg-white p-4");
    expect(dialogo.getAttribute("aria-labelledby")).toBe("arnes-titulo");
  });

  it("con `bloqueado`, Esc no cierra", async () => {
    const user = userEvent.setup();
    render(<Arnes bloqueado />);
    await user.click(screen.getByRole("button", { name: "Abrir" }));
    await user.keyboard("{Escape}");
    expect(screen.getByRole("dialog", { name: "Título de prueba" })).toBeTruthy();
  });
});
```

Implementación — `app/src/components/PanelDialogo.jsx` (copiar literal; el `import React` es necesario porque los
tests usan el JSX clásico):

```jsx
// app/src/components/PanelDialogo.jsx
// El panel de un modal como diálogo real (WCAG 2.2 AA 2.1.1, 2.1.2, 2.4.3, 4.1.2): role="dialog", aria-modal,
// nombre desde su título y el comportamiento de `useDialogoModal` (foco inicial, Tab atrapado, Esc cierra y el
// foco vuelve al disparador). Es el mismo <div> que ya pintaba el panel: no añade clases ni nodos.
//
// Se monta SOLO mientras el modal está abierto: el hook se engancha al montar y se suelta al desmontar. Por eso
// sirve también dentro de componentes que siguen montados con `isOpen=false` o que pintan el modal en línea.
import React from "react";
import { useDialogoModal } from "../lib/dialogoModal.js";

export default function PanelDialogo({ tituloId, onCerrar, bloqueado = false, className, children }) {
  const ref = useDialogoModal({ onCerrar, bloqueado });
  return (
    <div ref={ref} role="dialog" aria-modal="true" aria-labelledby={tituloId} className={className}>
      {children}
    </div>
  );
}
```

Tests preexistentes afectados: ninguno (archivos nuevos; `paletaGuarda.test.js` y los tests que recorren
`src/components` pasan con el archivo nuevo, comprobado en el ensayo).

Verificación:

```
env -C app npx vitest run tests/unit/panelDialogo.test.jsx tests/unit/paletaGuarda.test.js
```

Rojo esperado antes de implementar: `Failed to resolve import "../../src/components/PanelDialogo.jsx"`.

## Tarea 2 — Dashboard.jsx: cinco modales como diálogo

Constructor: sonnet

Archivos a tocar: `app/src/components/Dashboard.jsx`. Archivo a crear: `app/tests/unit/dashboardModalesDialogo.test.jsx`.

Reglas (leer antes de editar):
- En cada modal, el `<div className="…">` del PANEL (no el overlay `fixed inset-0`) pasa a ser
  `<PanelDialogo tituloId="…" onCerrar={…} className="…">` con EXACTAMENTE la misma cadena de clases, y su `</div>`
  de cierre pasa a `</PanelDialogo>`. El título recibe el `id` correspondiente. Nada más cambia de sitio.
- No renombrar ni mover `const PantallaSelectorModal`, `const VentasUsuarioModal`, `const VerificarPagosModal`,
  `const RegistroVentasModal`, `const puestosFiltrados = useMemo(`: hay tests que recortan la fuente por esos
  marcadores (`paletaGuarda`, `compradorVistas`, `pagoSinCodigo`, `dashboardAccionesVenta`). No añadir componentes
  nuevos dentro de Dashboard.jsx.
- NO cambiar `aria-label="Cerrar Verificar Pagos"` ni `aria-label="Cerrar exportación"` (los fijan
  `dashboardVerificarPagosA11y.test.js:113-120`, que además exige un único botón llamado exactamente «Cerrar» en
  Verificar Pagos, y `a11yDashboardExportar.test.js:79`).
- `VentasUsuarioModal` conserva `if (!isOpen) return null;` y sus props; no llamar a `useDialogoModal` dentro de él.
- Ids de título (únicos en el archivo, comprobado): `pantalla-titulo`, `ventas-usuario-titulo`,
  `verificar-pagos-titulo`, `registro-ventas-titulo`, `exportar-datos-titulo`.
- `onCerrar`: `onClose` en los cuatro componentes; `() => setShowExportModal(false)` en el exportar (lo mismo que
  hace su X).

Cambio exacto (diff contra `83a742a5`; aplicarlo tal cual):

```diff
--- a/app/src/components/Dashboard.jsx
+++ b/app/src/components/Dashboard.jsx
@@ -113,2 +113,3 @@
 import { useDialogoModal } from "../lib/dialogoModal.js";
+import PanelDialogo from "./PanelDialogo.jsx";
 import { MENSAJE_SIN_PERMISO, puedeExportarVentas, exportarVentas } from "../lib/exportVentas.js";
@@ -157,3 +158,3 @@
     <div className="fixed inset-0 z-50 flex items-center justify-center bg-black/70 backdrop-blur-sm animate-fadeIn">
-      <div className="bg-gradient-to-br from-slate-800 to-slate-900 rounded-2xl shadow-2xl border border-slate-700 p-8 max-w-2xl w-full mx-4 animate-slideUp">
+      <PanelDialogo tituloId="pantalla-titulo" onCerrar={onClose} className="bg-gradient-to-br from-slate-800 to-slate-900 rounded-2xl shadow-2xl border border-slate-700 p-8 max-w-2xl w-full mx-4 animate-slideUp">
         <div className="flex items-center justify-between mb-6">
@@ -171,3 +172,3 @@
             <div>
-              <h2 className="text-2xl font-bold text-white">Modo Presentación</h2>
+              <h2 id="pantalla-titulo" className="text-2xl font-bold text-white">Modo Presentación</h2>
               <p className="text-slate-400 text-sm">Selecciona la pantalla donde deseas mostrar el dashboard</p>
@@ -176,6 +177,8 @@
           <button
+            type="button"
             onClick={onClose}
+            aria-label="Cerrar"
             className="text-slate-400 hover:text-white transition-colors p-2 hover:bg-slate-700 rounded-lg"
           >
-            <svg className="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
+            <svg aria-hidden="true" className="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
               <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M6 18L18 6M6 6l12 12" />
@@ -272,3 +275,3 @@
         </div>
-      </div>
+      </PanelDialogo>
     </div>
@@ -327,3 +330,3 @@
       <div className="fixed inset-0 z-[101] flex items-center justify-center p-4">
-        <div className="bg-white rounded-xl shadow-2xl max-w-3xl w-full max-h-[85vh] overflow-hidden">
+        <PanelDialogo tituloId="ventas-usuario-titulo" onCerrar={onClose} className="bg-white rounded-xl shadow-2xl max-w-3xl w-full max-h-[85vh] overflow-hidden">
           <div className="bg-gradient-to-r from-blue-600 to-blue-700 p-4 text-white flex items-center justify-between">
@@ -341,3 +344,3 @@
               <div>
-                <h2 className="text-lg font-bold">Ventas de {usuario}</h2>
+                <h2 id="ventas-usuario-titulo" className="text-lg font-bold">Ventas de {usuario}</h2>
                 <p className="text-white text-xs">
@@ -349,4 +352,4 @@
             </div>
-            <button onClick={onClose} className="text-white hover:bg-white/20 transition-colors p-2 rounded-lg">
-              <svg className="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
+            <button type="button" onClick={onClose} aria-label="Cerrar" className="text-white hover:bg-white/20 transition-colors p-2 rounded-lg">
+              <svg aria-hidden="true" className="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                 <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M6 18L18 6M6 6l12 12" />
@@ -377,6 +380,8 @@
                 <button
+                  type="button"
                   onClick={() => setBusqueda("")}
+                  aria-label="Limpiar búsqueda"
                   className="absolute inset-y-0 right-0 pr-3 flex items-center text-tenue hover:text-slate-800"
                 >
-                  <svg className="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
+                  <svg aria-hidden="true" className="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                     <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M6 18L18 6M6 6l12 12" />
@@ -562,3 +567,3 @@
           </div>
-        </div>
+        </PanelDialogo>
       </div>
@@ -1160,3 +1165,3 @@
       <div className="fixed inset-0 z-[51] flex items-center justify-center p-1 md:p-4">
-        <div className="bg-white rounded-xl shadow-2xl max-w-[95vw] w-full max-h-[98vh] md:max-h-[95vh] overflow-hidden flex flex-col border border-slate-200">
+        <PanelDialogo tituloId="verificar-pagos-titulo" onCerrar={onClose} className="bg-white rounded-xl shadow-2xl max-w-[95vw] w-full max-h-[98vh] md:max-h-[95vh] overflow-hidden flex flex-col border border-slate-200">
           <div className="bg-slate-800 px-4 py-3 md:px-8 md:py-5 flex items-center justify-between flex-shrink-0">
@@ -1179,3 +1184,3 @@
               <div>
-                <h2 className="text-base md:text-xl font-semibold text-white">Verificar Pagos</h2>
+                <h2 id="verificar-pagos-titulo" className="text-base md:text-xl font-semibold text-white">Verificar Pagos</h2>
                 <p className="text-white text-xs md:text-sm hidden md:block">Gestión de pagos de puestos vendidos</p>
@@ -1686,3 +1691,3 @@
           </div>
-        </div>
+        </PanelDialogo>
       </div>
@@ -1942,3 +1947,3 @@
     <div className="fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-1 md:p-4">
-      <div className="bg-white rounded-xl shadow-2xl w-full max-w-6xl max-h-[98vh] md:max-h-[95vh] flex flex-col overflow-hidden border border-slate-200">
+      <PanelDialogo tituloId="registro-ventas-titulo" onCerrar={onClose} className="bg-white rounded-xl shadow-2xl w-full max-w-6xl max-h-[98vh] md:max-h-[95vh] flex flex-col overflow-hidden border border-slate-200">
         <div className="bg-slate-800 px-4 py-3 md:px-8 md:py-5 flex items-center justify-between">
@@ -1961,3 +1966,3 @@
             <div>
-              <h2 className="text-base md:text-xl font-semibold text-white">Registro de Ventas</h2>
+              <h2 id="registro-ventas-titulo" className="text-base md:text-xl font-semibold text-white">Registro de Ventas</h2>
               <p className="text-white text-xs md:text-sm">{puestos.length} registros</p>
@@ -1966,6 +1971,8 @@
           <button
+            type="button"
             onClick={onClose}
+            aria-label="Cerrar"
             className="w-8 h-8 md:w-10 md:h-10 bg-slate-700 hover:bg-slate-600 rounded-lg flex items-center justify-center transition-colors"
           >
-            <svg className="w-4 h-4 md:w-5 md:h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
+            <svg aria-hidden="true" className="w-4 h-4 md:w-5 md:h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
               <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M6 18L18 6M6 6l12 12" />
@@ -2158,3 +2165,3 @@
         </div>
-      </div>
+      </PanelDialogo>
     </div>
@@ -3591,5 +3598,5 @@
         <div className="fixed inset-0 bg-black/50 flex items-center justify-center z-50 p-4">
-          <div className="bg-white rounded-2xl shadow-2xl max-w-md w-full p-6 max-h-[90vh] overflow-y-auto">
+          <PanelDialogo tituloId="exportar-datos-titulo" onCerrar={() => setShowExportModal(false)} className="bg-white rounded-2xl shadow-2xl max-w-md w-full p-6 max-h-[90vh] overflow-y-auto">
             <div className="flex items-center justify-between mb-6">
-              <h2 className="text-xl font-bold text-slate-900 flex items-center gap-2">
+              <h2 id="exportar-datos-titulo" className="text-xl font-bold text-slate-900 flex items-center gap-2">
                 <svg className="w-6 h-6 text-exito" fill="none" stroke="currentColor" viewBox="0 0 24 24">
@@ -3746,3 +3753,3 @@
             </button>
-          </div>
+          </PanelDialogo>
         </div>
```

Tests de aceptación — `app/tests/unit/dashboardModalesDialogo.test.jsx` (copiar literal):

```jsx
// @vitest-environment jsdom
// app/tests/unit/dashboardModalesDialogo.test.jsx — plan modales-a11y, Tarea 2; no modificar sin el arquitecto.
// Los cinco modales del Dashboard son diálogos reales (WCAG 2.2 AA 2.1.1, 2.4.3, 4.1.2; Decreto 1/2015).
// Mismo arnés que dashboardVerificarPagosA11y.test.js: el Dashboard real, con Firestore simulado.
import { describe, it, expect, vi, beforeEach, afterEach } from "vitest";
import * as React from "react";
import { render, cleanup, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { comprobarDialogo } from "../helpers/dialogo.js";
import { __pilaDialogos } from "../../src/lib/dialogoModal.js";

globalThis.React = React;

const m = vi.hoisted(() => ({ useAuth: vi.fn(), getDoc: vi.fn() }));

const VENDIDO = {
  id: "molino_1",
  data: () => ({
    numero: 1, sector: "Sector Molino", estado: "vendido",
    venta: { nombrePersona: "Persona Ficticia", fechaVenta: "2026-11-01T10:00:00", montoVenta: 10000, pagado: false },
  }),
};

vi.mock("firebase/firestore", async (importOriginal) => ({
  ...(await importOriginal()),
  doc: (_db, col, id) => ({ col, id }),
  getDoc: (...a) => m.getDoc(...a),
  getDocs: async () => ({ docs: [], forEach: () => {} }),
  collection: (_db, ruta) => ruta,
  query: (ref) => ref,
  where: () => ({}),
  onSnapshot: (ref, ok) => { ok({ docs: String(ref).endsWith("/puestos") ? [VENDIDO] : [] }); return () => {}; },
}));
vi.mock("../../src/hooks/useAuth.js", () => ({ useAuth: () => m.useAuth() }));
vi.mock("../../src/hooks/useFirestore.js", () => ({
  useFeriaStats: () => ({ stats: { sectores: [], totalVendidos: 0 }, loading: false }),
  useVentasPorFecha: () => ({ salesByDate: [], loading: false, sectorNames: [] }),
  useVentasPorUsuario: () => ({ salesByUser: {}, loading: false }),
  useCompradores: () => ({}),
  getVentasByUser: vi.fn(),
  cambiarPagoVenta: vi.fn(),
  modificarPuestoAutorizado: vi.fn(),
  registrarHistorial: vi.fn(),
}));
vi.mock("../../src/components/CodigoAutorizacionModal.jsx", () => ({ default: () => null }));
vi.mock("../../src/lib/firebase.js", () => ({ db: {}, auth: { currentUser: null } }));
vi.mock("react-chartjs-2", () => ({ Chart: () => null }));

const { default: Dashboard, VentasUsuarioModal } = await import("../../src/components/Dashboard.jsx");

beforeEach(() => {
  vi.clearAllMocks();
  m.getDoc.mockResolvedValue({ exists: () => true, id: "f1", data: () => ({ nombre: "Feria Prueba", sectores: [{ nombre: "Sector Molino" }] }) });
  m.useAuth.mockReturnValue({
    user: { uid: "u1", email: "a@t.local" }, nombre: "Ana", rol: "admin", permisos: ["ventas"], municipioId: "",
    feriasAsignadas: [], puedeAutorizar: false, signOut: vi.fn(),
  });
});
afterEach(() => { cleanup(); window.history.pushState({}, "", "/"); });

async function abrirDesdeMenu(titulo) {
  window.history.pushState({}, "", "/dashboard/f1");
  const user = userEvent.setup();
  render(<Dashboard />);
  await screen.findByText("Puestos Vendidos", {}, { timeout: 5000 });
  const disparador = screen.getAllByTitle(titulo)[0];
  await user.click(disparador);
  return { user, disparador };
}

describe("Dashboard: cada modal es un diálogo real", () => {
  it.each([
    ["Pantalla", "Modo Presentación", "Cerrar"],
    ["Verificar Pagos", "Verificar Pagos", "Cerrar Verificar Pagos"],
    ["Ver Ventas", "Registro de Ventas", "Cerrar"],
    ["Exportar Datos", "Exportar Datos", "Cerrar exportación"],
  ])("«%s» abre el diálogo «%s»: foco atrapado, Esc cierra y el foco vuelve al botón", async (titulo, nombre, equis) => {
    const { user, disparador } = await abrirDesdeMenu(titulo);
    await comprobarDialogo({ user, nombre, disparador, equis });
    expect(__pilaDialogos()).toBe(0);
  });

  it("«Ventas de <usuario>» (VentasUsuarioModal): diálogo con nombre, Esc llama a onClose y no deja restos al cerrar", async () => {
    function Arnes() {
      const [abierto, setAbierto] = React.useState(false);
      return (
        <div>
          <button type="button" onClick={() => setAbierto(true)}>Abrir</button>
          <VentasUsuarioModal isOpen={abierto} onClose={() => setAbierto(false)} usuario="Vera" ventas={[]} onVerBoleta={() => {}} compradores={{}} />
        </div>
      );
    }
    const user = userEvent.setup();
    render(<Arnes />);
    expect(screen.queryByRole("dialog")).toBeNull();
    const disparador = screen.getByRole("button", { name: "Abrir" });
    await user.click(disparador);
    // La X que limpia el buscador (solo ícono) también tiene nombre; no cambia lo que hace.
    const buscador = screen.getByPlaceholderText("Buscar por nombre o RUT");
    await user.type(buscador, "ana");
    const limpiar = screen.getByRole("button", { name: "Limpiar búsqueda" });
    expect(limpiar.querySelector("svg").getAttribute("aria-hidden")).toBe("true");
    await user.click(limpiar);
    expect(buscador.value).toBe("");
    buscador.focus(); // el botón desaparece al limpiar: el foco se repone a mano para medir el diálogo
    await comprobarDialogo({ user, nombre: "Ventas de Vera", disparador });
    // Sigue montado con isOpen=false: el diálogo debe haberse desenganchado de la pila.
    expect(__pilaDialogos()).toBe(0);
  });
});
```

Tests preexistentes que fijan estos modales (comprobados en verde con el cambio; NO se modifican, deben seguir
pasando): `dashboardVerificarPagosA11y.test.js`, `a11yDashboardExportar.test.js`,
`ventasUsuarioModalBusqueda.test.jsx`, `paletaGuarda.test.js` (región `const PantallaSelectorModal` →
`const VentasUsuarioModal`), `compradorVistas.test.js`, `pagoSinCodigo.test.js`, `dashboardAccionesVenta.test.js`,
`dashboardFiltroSinCobro.test.js`, `dashboardSinCobroFoco.test.js`, `dashboardExportarDesdeUrl.test.js`.

Verificación:

```
env -C app npx vitest run tests/unit/dashboardModalesDialogo.test.jsx tests/unit/dashboardVerificarPagosA11y.test.js tests/unit/a11yDashboardExportar.test.js tests/unit/ventasUsuarioModalBusqueda.test.jsx tests/unit/paletaGuarda.test.js tests/unit/compradorVistas.test.js tests/unit/pagoSinCodigo.test.js tests/unit/dashboardAccionesVenta.test.js tests/unit/dashboardFiltroSinCobro.test.js tests/unit/dashboardSinCobroFoco.test.js tests/unit/dashboardExportarDesdeUrl.test.js
```

Rojo esperado antes de implementar: 5 fallos, `Unable to find role="dialog" and name "Modo Presentación"` (y los
otros tres títulos) y `Unable to find an accessible element with the role "button" and name "Limpiar búsqueda"`.

## Tarea 3 — GestionFerias.jsx: tres modales como diálogo

Constructor: sonnet

Archivos a tocar: `app/src/components/GestionFerias.jsx`. Archivo a crear: `app/tests/unit/gestionFeriasModalesDialogo.test.jsx`.

Reglas: las mismas de la Tarea 2. No tocar `DialogoFeria` (443-466) ni el import de `useDialogoModal`. Ids:
`asignar-vendedores-titulo`, `exportar-ferias-titulo`, `codigo-propio-titulo`. `onCerrar`: `cerrarModalAsignar`,
`() => setShowExportModal(false)` y `() => setShowCodigoModal(false)` (lo mismo que hace cada X). El modal del código
se re-renderiza cada segundo: `PanelDialogo` es un componente de módulo, así que no se remonta.

Cambio exacto (diff contra `83a742a5`):

```diff
--- a/app/src/components/GestionFerias.jsx
+++ b/app/src/components/GestionFerias.jsx
@@ -153,2 +153,3 @@
 import { useDialogoModal } from "../lib/dialogoModal.js";
+import PanelDialogo from "./PanelDialogo.jsx";
 import { detalleAutorizacion } from "../lib/autorizacionHistorial.js";
@@ -2821,10 +2822,10 @@
           <div className="fixed inset-0 z-[51] flex items-center justify-center p-4">
-            <div className="bg-white rounded-xl shadow-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto">
+            <PanelDialogo tituloId="asignar-vendedores-titulo" onCerrar={cerrarModalAsignar} className="bg-white rounded-xl shadow-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto">
               <div className="sticky top-0 bg-gradient-to-r from-purple-600 to-purple-700 p-5 text-white flex items-center justify-between rounded-t-xl">
                 <div>
-                  <h2 className="text-xl font-bold">Asignar Vendedores</h2>
+                  <h2 id="asignar-vendedores-titulo" className="text-xl font-bold">Asignar Vendedores</h2>
                   <p className="text-sm text-white mt-1">{feriaParaAsignar.nombre}</p>
                 </div>
-                <button onClick={cerrarModalAsignar} className="text-white hover:bg-white/20 transition-colors p-2 rounded-lg">
-                  <svg className="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
+                <button type="button" onClick={cerrarModalAsignar} aria-label="Cerrar" className="text-white hover:bg-white/20 transition-colors p-2 rounded-lg">
+                  <svg aria-hidden="true" className="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                     <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M6 18L18 6M6 6l12 12" />
@@ -2944,3 +2945,3 @@
               </div>
-            </div>
+            </PanelDialogo>
           </div>
@@ -2953,3 +2954,3 @@
           <div className="fixed inset-0 z-[51] flex items-center justify-center p-4">
-            <div className="bg-white rounded-xl shadow-2xl max-w-lg w-full max-h-[85vh] overflow-hidden flex flex-col border border-slate-200">
+            <PanelDialogo tituloId="exportar-ferias-titulo" onCerrar={() => setShowExportModal(false)} className="bg-white rounded-xl shadow-2xl max-w-lg w-full max-h-[85vh] overflow-hidden flex flex-col border border-slate-200">
               <div className="bg-slate-800 px-6 py-5 flex items-center justify-between flex-shrink-0">
@@ -2967,3 +2968,3 @@
                   <div>
-                    <h2 className="text-lg font-semibold text-white">Exportar Datos</h2>
+                    <h2 id="exportar-ferias-titulo" className="text-lg font-semibold text-white">Exportar Datos</h2>
                     <p className="text-white text-sm">Selecciona una feria para exportar</p>
@@ -2972,6 +2973,8 @@
                 <button
+                  type="button"
                   onClick={() => setShowExportModal(false)}
+                  aria-label="Cerrar"
                   className="w-9 h-9 bg-slate-700 hover:bg-slate-600 rounded-lg flex items-center justify-center transition-colors"
                 >
-                  <svg className="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
+                  <svg aria-hidden="true" className="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                     <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M6 18L18 6M6 6l12 12" />
@@ -3070,3 +3073,3 @@
               </div>
-            </div>
+            </PanelDialogo>
           </div>
@@ -3079,3 +3082,3 @@
         <div className="fixed inset-0 bg-black/60 backdrop-blur-sm flex items-center justify-center z-50 p-4">
-          <div className="bg-white rounded-2xl shadow-2xl max-w-sm w-full overflow-hidden">
+          <PanelDialogo tituloId="codigo-propio-titulo" onCerrar={() => setShowCodigoModal(false)} className="bg-white rounded-2xl shadow-2xl max-w-sm w-full overflow-hidden">
             <div className="p-4 border-b border-slate-100 bg-gradient-to-r from-rose-50 to-orange-50">
@@ -3094,3 +3097,3 @@
                   <div>
-                    <h3 className="font-bold text-slate-900">Tu Código de Autorización</h3>
+                    <h3 id="codigo-propio-titulo" className="font-bold text-slate-900">Tu Código de Autorización</h3>
                     <p className="text-xs text-slate-500">Comparte para autorizar cambios</p>
@@ -3098,4 +3101,4 @@
                 </div>
-                <button onClick={() => setShowCodigoModal(false)} className="p-2 hover:bg-slate-100 rounded-lg transition-colors">
-                  <svg className="w-5 h-5 text-slate-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
+                <button type="button" onClick={() => setShowCodigoModal(false)} aria-label="Cerrar" className="p-2 hover:bg-slate-100 rounded-lg transition-colors">
+                  <svg aria-hidden="true" className="w-5 h-5 text-slate-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                     <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M6 18L18 6M6 6l12 12" />
@@ -3183,3 +3186,3 @@
             </div>
-          </div>
+          </PanelDialogo>
         </div>
```

Tests de aceptación — `app/tests/unit/gestionFeriasModalesDialogo.test.jsx` (copiar literal):

```jsx
// @vitest-environment jsdom
// app/tests/unit/gestionFeriasModalesDialogo.test.jsx — plan modales-a11y, Tarea 3; no modificar sin el arquitecto.
// «Asignar Vendedores», «Exportar Datos» y «Tu Código de Autorización» son diálogos reales
// (WCAG 2.2 AA 2.1.1, 2.4.3, 4.1.2). Mismos mocks que gestionFeriasDialogo.test.js.
import { describe, it, expect, vi, afterEach } from "vitest";
import * as React from "react";
import { render, cleanup, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { comprobarDialogo } from "../helpers/dialogo.js";
import { __pilaDialogos } from "../../src/lib/dialogoModal.js";

globalThis.React = React;

const FERIA = {
  nombre: "Feria Sintética", activa: true, fechaInicio: "2026-12-07", fechaFin: "2026-12-08", limiteDiario: 10,
  sectores: [{ nombre: "Sector Molino", totalPuestos: 10 }, { nombre: "Sector Plaza", totalPuestos: 5 }],
  precios: [{ sector: "Sector Molino", desde: 1, hasta: 5, precio: 5000 }],
  rubros: ["Bazar"], tiposProcedencia: ["Local"],
  preciosRubros: [{ sector: "Sector Molino", rubro: "Bazar", precios: { Local: 3000 } }],
};
vi.mock("../../src/hooks/useAuth.js", () => ({
  useAuth: () => ({ user: { uid: "u1", email: "a@b.cl" }, rol: "devs", nombre: "Ana", puedeAutorizar: true, municipioId: "", sessionState: "autenticada", signOut: vi.fn() }),
}));
vi.mock("../../src/lib/firebase.js", () => ({ db: {}, auth: { currentUser: null } }));
vi.mock("firebase/firestore", async (original) => ({
  ...(await original()),
  collection: vi.fn(() => ({})),
  doc: vi.fn(() => ({})),
  getDocs: vi.fn(async () => ({
    docs: [{ id: "f1", data: () => FERIA }],
    forEach(fn) { this.docs.forEach(fn); },
  })),
  getDoc: vi.fn(async () => ({ exists: () => false, data: () => ({}) })),
  setDoc: vi.fn(), updateDoc: vi.fn(), deleteDoc: vi.fn(),
}));
vi.mock("../../src/hooks/useFirestore.js", () => ({
  useCodigoAutorizacion: () => ({ codigo: "123456", segundosRestantes: 20, error: null }),
  validarCodigoAutorizacion: vi.fn(), registrarHistorial: vi.fn(),
  actualizarFeriaConTarifa: vi.fn(), crearFeriaConTarifa: vi.fn(),
}));

const { default: GestionFerias } = await import("../../src/components/GestionFerias.jsx");

afterEach(cleanup);

async function abrir(nombreBoton) {
  const user = userEvent.setup();
  render(<GestionFerias />);
  const disparador = (await screen.findAllByRole("button", { name: nombreBoton }))[0];
  await user.click(disparador);
  return { user, disparador };
}

describe("Gestión de Ferias: los tres modales restantes son diálogos reales", () => {
  it.each([
    [/Asignar vendedores/i, "Asignar Vendedores"],
    [/^Exportar Datos/, "Exportar Datos"],
    [/^Código Autorización/, "Tu Código de Autorización"],
  ])("%s abre el diálogo «%s»: foco atrapado, Esc cierra y el foco vuelve al botón", async (nombreBoton, nombre) => {
    const { user, disparador } = await abrir(nombreBoton);
    await comprobarDialogo({ user, nombre, disparador });
    expect(__pilaDialogos()).toBe(0);
  });
});
```

Tests preexistentes que fijan estos modales (verdes con el cambio; NO se modifican):
`gestionFeriasDialogo.test.js` (sellado), `gestionFeriasFocoInicial.test.js`, `panelFeriasExportarContacto.test.js`,
`paletaGuarda.test.js`.

Verificación:

```
env -C app npx vitest run tests/unit/gestionFeriasModalesDialogo.test.jsx tests/unit/gestionFeriasDialogo.test.js tests/unit/gestionFeriasFocoInicial.test.js tests/unit/panelFeriasExportarContacto.test.js tests/unit/paletaGuarda.test.js
```

Rojo esperado antes de implementar: 3 fallos, `Unable to find role="dialog" and name "Asignar Vendedores"`,
`"Exportar Datos"` y `"Tu Código de Autorización"`.

## Tarea 4 — GestionPuestos.jsx: `ListaPreciosModal` nace como diálogo

Constructor: haiku

Archivos a tocar: `app/src/components/GestionPuestos.jsx`. Archivo a crear: `app/tests/unit/listaPreciosModalDialogo.test.js`.

`ListaPreciosModal` es UI muerta y no se exporta: no se puede abrir montando la pantalla, así que el test es de
FUENTE (regex), como otros del repo; el comportamiento real lo cubre `panelDialogo.test.jsx`. No exportar el
componente, no revivirlo, no mover `if (!isOpen) return null;` ni el `useMemo`. No mover ni renombrar
`const ListaPreciosModal = (` (lo usan como marcador `ventaFichaRutCableado.test.js:7` y
`contactoPorRutCableado.test.js:8`).

Cambio exacto (diff contra `83a742a5`):

```diff
--- a/app/src/components/GestionPuestos.jsx
+++ b/app/src/components/GestionPuestos.jsx
@@ -177,2 +177,3 @@
 import { useDialogoModal } from "../lib/dialogoModal.js";
+import PanelDialogo from "./PanelDialogo.jsx";
 import { modoVenta, solicitudVentaServidor, mensajeErrorVentaServidor, MENSAJE_VENTA_SERVIDOR_NO_HABILITADA } from "../lib/ventaServidor.js";
@@ -1494,3 +1495,3 @@
       <div className="fixed inset-0 bg-black/50 z-40 animate-fadeIn" onClick={onClose} />
-      <div className="fixed inset-y-0 right-0 w-full md:w-[456px] bg-white shadow-2xl border-l-2 border-slate-300 z-50 overflow-y-auto animate-slideInRight">
+      <PanelDialogo tituloId="lista-precios-titulo" onCerrar={onClose} className="fixed inset-y-0 right-0 w-full md:w-[456px] bg-white shadow-2xl border-l-2 border-slate-300 z-50 overflow-y-auto animate-slideInRight">
         <div className="p-3.5 md:p-5">
@@ -1498,3 +1499,3 @@
             <div className="flex-1">
-              <h2 className="text-base md:text-xl font-bold text-slate-900 flex items-center gap-2">
+              <h2 id="lista-precios-titulo" className="text-base md:text-xl font-bold text-slate-900 flex items-center gap-2">
                 <svg className="w-5 h-5 md:w-5.5 md:h-5.5 text-exito" fill="none" stroke="currentColor" viewBox="0 0 24 24">
@@ -1512,6 +1513,8 @@
             <button
+              type="button"
               onClick={onClose}
+              aria-label="Cerrar"
               className="text-slate-600 hover:text-slate-900 transition-colors p-1.5 hover:bg-slate-200 rounded-lg flex-shrink-0"
             >
-              <svg className="w-4.5 h-4.5 md:w-5.5 md:h-5.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
+              <svg aria-hidden="true" className="w-4.5 h-4.5 md:w-5.5 md:h-5.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                 <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M6 18L18 6M6 6l12 12" />
@@ -1585,3 +1588,3 @@
         </div>
-      </div>
+      </PanelDialogo>
     </>
```

Tests de aceptación — `app/tests/unit/listaPreciosModalDialogo.test.js` (copiar literal):

```js
// app/tests/unit/listaPreciosModalDialogo.test.js — plan modales-a11y, Tarea 4; no modificar sin el arquitecto.
// `ListaPreciosModal` (GestionPuestos.jsx) es UI muerta: nadie llama `setShowListaPrecios(true)` y el componente
// no se exporta, así que no se puede abrir montando la pantalla. Se fija por FUENTE que, si alguien lo revive,
// nace como diálogo real: su panel es un <PanelDialogo> (comportamiento probado en panelDialogo.test.jsx) con
// nombre desde el título, y la X tiene nombre accesible.
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";

const fuente = readFileSync(new URL("../../src/components/GestionPuestos.jsx", import.meta.url), "utf8");
const inicio = fuente.indexOf("const ListaPreciosModal = (");
const modal = fuente.slice(inicio, fuente.indexOf("export const PuestoButton", inicio));

describe("ListaPreciosModal: nace como diálogo real", () => {
  it("el recorte del componente existe", () => {
    expect(inicio).toBeGreaterThan(-1);
    expect(modal).toContain("Lista de Precios");
  });

  it("el panel es un PanelDialogo con las mismas clases, que cierra con onClose y se nombra desde el título", () => {
    expect(fuente).toMatch(/import PanelDialogo from "\.\/PanelDialogo\.jsx";/);
    expect(modal).toMatch(
      /<PanelDialogo\s+tituloId="lista-precios-titulo"\s+onCerrar=\{onClose\}\s+className="fixed inset-y-0 right-0 w-full md:w-\[456px\] bg-white shadow-2xl border-l-2 border-slate-300 z-50 overflow-y-auto animate-slideInRight"\s*>/,
    );
    expect(modal).toMatch(/<h2\s+id="lista-precios-titulo"/);
    expect(modal).toContain("</PanelDialogo>");
  });

  it("sigue sin montarse cerrado: el retorno temprano va antes del panel", () => {
    expect(modal.indexOf("if (!isOpen) return null;")).toBeGreaterThan(-1);
    expect(modal.indexOf("if (!isOpen) return null;")).toBeLessThan(modal.indexOf("<PanelDialogo"));
  });

  it("la X tiene nombre accesible y su ícono es decorativo", () => {
    const equis = modal.match(/<button\b[^>]*aria-label="Cerrar"[^>]*>\s*<svg\b[^>]*>/);
    expect(equis, "la X no declara aria-label=\"Cerrar\"").not.toBeNull();
    expect(equis[0]).toMatch(/type="button"/);
    expect(equis[0]).toMatch(/onClick=\{onClose\}/);
    expect(equis[0]).toMatch(/<svg\b[^>]*aria-hidden="true"/);
  });
});
```

Tests preexistentes relacionados (verdes con el cambio; NO se modifican): `listaPreciosPanel.test.js`,
`listaPreciosProcedencia.test.js`, `ventaFichaRutCableado.test.js`, `contactoPorRutCableado.test.js`,
`paletaGuarda.test.js`.

Verificación:

```
env -C app npx vitest run tests/unit/listaPreciosModalDialogo.test.js tests/unit/listaPreciosPanel.test.js tests/unit/listaPreciosProcedencia.test.js tests/unit/ventaFichaRutCableado.test.js tests/unit/contactoPorRutCableado.test.js tests/unit/paletaGuarda.test.js
```

Rojo esperado antes de implementar: 3 fallos (`import PanelDialogo`, retorno temprano antes del panel,
`la X no declara aria-label="Cerrar"`).

## Verificación final

Archivos afectados: `app/src/components/PanelDialogo.jsx` (nuevo), `app/src/components/Dashboard.jsx`,
`app/src/components/GestionFerias.jsx`, `app/src/components/GestionPuestos.jsx`, `app/tests/helpers/dialogo.js`
(nuevo) y cuatro tests nuevos en `app/tests/unit/`. No se toca `src/lib`, reglas ni funciones: no aplican
`copiarCompartido.mjs --verificar` ni los comandos de emulador.

```
env -C app npm run test:unit
env -C app npm run build
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
git diff 83a742a5 --stat -- app/src
```

- `git diff` solo debe mostrar los cuatro archivos de `app/src/components` citados, y en los tres existentes
  únicamente las líneas de los diffs de las tareas (ninguna clase CSS ni texto visible cambia).
- Tras construir, comprobar que el constructor no tocó `app/src/lib/dialogoModal.js`, tests preexistentes ni la skill.
- Opcional, solo si el coordinador lo pide: capturas en navegador (escritorio y móvil) de cada modal abierto y
  recorrido real con Tab/Esc; con lector de pantalla, que anuncie «diálogo, <título>».

## Fuera de alcance

- Refactorizar `DialogoFeria` o los modales que ya usan `useDialogoModal` para que pasen por `PanelDialogo`.
- Revivir, exportar o borrar `ListaPreciosModal`; arreglar su `useMemo` tras el retorno temprano.
- Bloquear Esc mientras hay una operación en curso (`bloqueado`): hoy la X y el clic en el fondo cierran igual, y
  este plan no cambia comportamiento de negocio.
- Cerrar con clic en el fondo donde hoy no se puede (modales 1, 4, 5 y 8) y devolver el foco al buscador tras
  «Limpiar búsqueda».
- Otros botones solo-ícono fuera de estos modales (p. ej. «Eliminar» con `title` en GestionFerias, los de
  GestionPuestos), `<label>` sin asociar dentro de los modales, contraste y el `zoom: 0.8` del layout.
- El diálogo nuevo de puestos extra del otro carril (toca los mismos archivos: resolver el conflicto al integrar).
- Cambios en e2e (ningún spec abre estos modales; comprobado con grep).

PLAN_LISTO
