# P2-10 — Un solo rótulo visible por rol

## Diagnóstico
Hoy el mismo rol se ve distinto según la pantalla (`/home/cesar/Dev/reports/muni/ferias-20261106/manual/v3/pendientes.md:39`: Tomás aparece como «Superadmin», «Devs» y «Administrador»). Hay 6 rótulos armados a mano:
- `app/src/components/GestionFerias.jsx:1442-1448`: devs → «Superadmin», admin → «Admin», otro valor → el valor crudo.
- `app/src/components/GestionUsuarios.jsx:540-541` (`getRolLabel`: «Devs»/«Admin», usado en `:864` y `:1036`); `:719` (devs → «Administrador», el resto crudo); `:1265-1268` y `:1439-1442` (opciones «Devs (Superadmin)», «Admin», «Alcalde (Solo Lectura)»).
- `app/src/components/Historial.jsx:155-169` (`etiquetaRol`: «Devs»/«Admin»/«Operador»), usado en `:360`.
- `app/src/components/Dashboard.jsx:2698` y `app/src/components/GestionPuestos.jsx:3352`: «Dev»/«Admin».
- `app/src/lib/tiposEvento.js:163-166`: el resumen de la bitácora muestra el valor crudo («Rol: vendedor → admin»). La pantalla lo dibuja y la función de bitácora lo usa vía `functions/compartido` (`app/functions/src/bitacora/nucleo.js:327`).

El manual usa Superadmin / Administrador / Alcalde / Vendedor (`manual-v3.md:701-703`). Los valores guardados (`devs`, `admin`, `alcalde`, `vendedor`) están en `app/src/lib/permisos.js:30` (`ROLES`) y no cambian. `permisos.js` es puro y se copia byte a byte a `app/functions/compartido/` (`app/tests/unit/compartidoFunciones.test.js:18-20`; script `npm --prefix functions run copiar-compartido`). Pruebas con los rótulos viejos: `app/tests/unit/historialPantalla.test.js:153-156,167`, `app/tests/unit/tiposEvento.test.js:92` y `app/functions/tests/integracion/bitacora.test.js:132`.

## Patrones de diseño (Refactoring Guru)
- ¿Amerita patrón? No: alcanza con una tabla congelada y una función pura en el módulo que ya es la fuente única de roles; es reemplazar literales por una constante, no diseñar un patrón.

## Tarea 1 — Fuente única en `permisos.js`
- En `app/src/lib/permisos.js`, después de `ROLES`:
  ```js
  export const ETIQUETAS_ROL = Object.freeze({ devs: "Superadmin", admin: "Administrador", alcalde: "Alcalde", vendedor: "Vendedor" });
  /** Rótulo visible de un rol guardado. No cambia el valor guardado. */
  export function etiquetaRol(rol) {
    return typeof rol === "string" && Object.prototype.hasOwnProperty.call(ETIQUETAS_ROL, rol) ? ETIQUETAS_ROL[rol] : "Sin rol";
  }
  ```
- Copiar a `functions/compartido` con `cd app && npm --prefix functions run copiar-compartido`.

Test (primero, completo):
```js
// app/tests/unit/etiquetasRol.test.js — aceptación P2-10 (plan vp-rotulo-rol); no modificar sin el arquitecto.
import { describe, it, expect } from "vitest";
import { readFileSync, readdirSync } from "node:fs";
import { ETIQUETAS_ROL, ROLES, etiquetaRol } from "../../src/lib/permisos.js";

const COMPONENTES = new URL("../../src/components/", import.meta.url);
const sinComentarios = (t) => t.replace(/\/\*[\s\S]*?\*\//g, "").replace(/^\s*\/\/.*$/gm, "").replace(/\{\s*\/\*[\s\S]*?\*\/\s*\}/g, "");

describe("rótulo de rol: una sola fuente (P2-10)", () => {
  it("cada rol guardado tiene el rótulo del manual", () => {
    expect(ETIQUETAS_ROL).toEqual({ devs: "Superadmin", admin: "Administrador", alcalde: "Alcalde", vendedor: "Vendedor" });
    expect(Object.keys(ETIQUETAS_ROL).sort()).toEqual([...ROLES].sort());
    expect(Object.isFrozen(ETIQUETAS_ROL)).toBe(true);
  });

  it("traduce sin cambiar el valor guardado; lo desconocido es «Sin rol»", () => {
    for (const r of ROLES) expect(etiquetaRol(r)).toBe(ETIQUETAS_ROL[r]);
    for (const x of ["", undefined, null, "otro", "__proto__", "toString", 3]) expect(etiquetaRol(x)).toBe("Sin rol");
  });

  it("ninguna pantalla arma el rótulo por su cuenta", () => {
    const prohibidos = [
      /===\s*"(devs|admin|alcalde|vendedor)"\s*\?\s*"(Superadmin|Administrador|Admin|Devs|Dev|Alcalde|Vendedor)"/,
      /getRolLabel/,
      />\s*(Devs|Dev|Admin)\s*</,
      /Devs \(Superadmin\)/,
      /devs:\s*"Devs"/,
    ];
    const archivos = readdirSync(COMPONENTES).filter((f) => f.endsWith(".jsx"));
    expect(archivos.length).toBeGreaterThan(10);
    for (const archivo of archivos) {
      const fuente = sinComentarios(readFileSync(new URL(archivo, COMPONENTES), "utf8"));
      for (const patron of prohibidos) expect(fuente, `${archivo}: ${patron}`).not.toMatch(patron);
    }
  });
});
```
Verificación: rojo con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-rotulo-rol 1 --rojo 'cd app && npx vitest run tests/unit/etiquetasRol.test.js'`. El test de fuentes queda rojo hasta la Tarea 2; los dos primeros `it` pasan al terminar esta tarea. Verde parcial: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-rotulo-rol 1 'cd app && npx vitest run tests/unit/etiquetasRol.test.js -t "rótulo del manual|traduce" && npx vitest run tests/unit/compartidoFunciones.test.js'`.

## Tarea 2 — Usar `etiquetaRol` en todas las pantallas
- `GestionFerias.jsx:1442-1448` → `{etiquetaRol(rol)}`. Agregar `etiquetaRol` al import de `../lib/permisos.js` en `:131`.
- `GestionUsuarios.jsx`: borrar `getRolLabel` (`:540-541`) y usar `etiquetaRol(usuario.rol)` en `:864` y `:1036`; `:719` → `etiquetaRol(rol)`. Los dos `<select>` (`:1265-1268`, `:1439-1442`) se arman con `ROLES.map((r) => <option key={r} value={r}>{r === "alcalde" ? \`${etiquetaRol(r)} (solo lectura)\` : etiquetaRol(r)}</option>)`. `ROLES` ya tiene el orden actual (devs, admin, vendedor, alcalde) y los `value` no cambian.
- `Historial.jsx:155-169`: borrar la función local; `import { etiquetaRol } from "../lib/permisos.js";` y `export { etiquetaRol };` para no romper importaciones.
- `Dashboard.jsx:2698` y `GestionPuestos.jsx:3352` → `{etiquetaRol(rol)}`.
- Actualizar `app/tests/unit/historialPantalla.test.js` (autorizado por el arquitecto): `:154` → `"Administrador"`, `:155` → `"Superadmin"`, `:167` → `toContain("Superadmin")`. Las aserciones `not.toContain("Administrador")` de `:162` (alcalde) y `:168` (devs) se mantienen.

Verificación: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-rotulo-rol 2 'cd app && npx vitest run tests/unit/etiquetasRol.test.js tests/unit/historialPantalla.test.js tests/unit/permisosPantallas.test.js tests/unit/menuMovilPantallas.test.js'`. Resultado esperado: todo en verde.

## Tarea 3 — El resumen de la bitácora usa los rótulos
- `app/src/lib/tiposEvento.js`: `import { etiquetaRol } from "./permisos.js";` y en `:166` ``partes.push(`Rol: ${etiquetaRol(rolAntes)} → ${etiquetaRol(rolDespues)}`)``. Actualizar el comentario de `:14` («Módulo puro: solo importa ./permisos.js, también puro»). Volver a copiar con `npm --prefix functions run copiar-compartido`. El cierre sigue en 27 archivos, porque `permisos.js` ya es una entrada.
- Actualizar `app/tests/unit/tiposEvento.test.js:92` → `"Rol: Vendedor → Administrador"` y `app/functions/tests/integracion/bitacora.test.js:132` → `"Rol: Vendedor → Administrador"`.
- Agregar a `etiquetasRol.test.js`:
  ```js
  import { resumenCambio } from "../../src/lib/tiposEvento.js";
  it("el resumen de la bitácora usa los rótulos", () => {
    expect(resumenCambio({ rolAntes: "vendedor", rolDespues: "devs" })).toBe("Rol: Vendedor → Superadmin");
  });
  ```
Verificación:
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-rotulo-rol 3 'cd app && npx vitest run tests/unit/etiquetasRol.test.js tests/unit/tiposEvento.test.js tests/unit/compartidoFunciones.test.js && npm --prefix functions run verificar-compartido'`
- Final: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-rotulo-rol final 'cd app && npm run test:unit && npm --prefix functions run test:unit && npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only auth,firestore,functions --project demo-venta-puestos "npm --prefix functions run test:integracion -- bitacora" && npm run build'`. Si el 8385 está ocupado, `cd app && node ../scripts/ci/puertosLibres.mjs` sin commitear `firebase.test.json`.

Criterios: ningún valor guardado cambia (`value` de los `<option>`, reglas y funciones intactos); los rótulos salen solo de `ETIQUETAS_ROL`.

## Fuera de alcance
- La descripción que se guarda en `usuarioAdmin.js:30` («(rol: devs → admin)»): es texto ya almacenado.
- Renombrar los valores de rol.
- Textos del manual.
- Los colores de los distintivos.

PLAN_LISTO
