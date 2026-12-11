# Plan: el buscador de «Ventas del usuario» deja de botar el panel (TDZ en Dashboard.jsx)

Rama y worktree: los mismos que `puesto-extra-precio` (`bugfix/claude-puestos-extra-precio-20261124`, `/tmp/ai-worktrees/vp-puestos-extra`). Se sella **después** de que termine ese plan.

Reglas: las mismas del plan `puesto-extra-precio`. Unitarios con `cd app && npx vitest run <archivo>`. No cambiar ninguna etiqueta visible. No editar `CHANGELOG.md`. Commit con `git commit --only -- <rutas>`, en español y sin atribución a IA.

## Diagnóstico (confirmado)

- `app/src/components/Dashboard.jsx:85` importa `formatearNumeroPuesto` desde `../lib/sectores.js`.
- Dentro de `VentasUsuarioModal` (`:277`), `useMemo` (`:280-289`) llama a `formatearNumeroPuesto(venta)` en `:286`, **durante el render**.
- En el mismo componente, `:307` declara `const formatearNumeroPuesto = (numero, sector) => …`. Esa declaración **sombrea la importada en todo el cuerpo del componente**.
- Cuando `busqueda` no está vacía, el callback del `useMemo` se ejecuta antes de llegar a `:307` y lanza `ReferenceError: Cannot access 'formatearNumeroPuesto' before initialization` (zona muerta temporal). Si el usuario escribe una letra en el buscador del modal, el panel se cae.
- Aunque no hubiera TDZ, la firma local `(numero, sector)` recibiría `venta` y `sector` llegaría `undefined`, así que `sector.toLowerCase()` lanzaría `TypeError`.
- La semántica está comprobada en Node con el mismo patrón: `ReferenceError: Cannot access 'g' before initialization`.
- `:417` usa la versión local para mostrar el número en la tabla. Esa salida visible **no debe cambiar**: Molino → número, Tranque → `A-NNN`, otros → número.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: hay que sacar una función pura y quitar un sombreado de nombre.

## Tarea 1 — Filtro puro y sin sombreado

Archivos:
- `app/src/lib/filtrarVentasUsuario.js`:
  ```js
  export function filtrarVentasUsuario(ventas, busqueda, { compradorDe, rutVisible, coincideRut, formatearNumeroPuesto }) {}
  ```
  Usa la **misma** lógica que `Dashboard.jsx:280-289` (nombre, RUT, puesto), con las dependencias inyectadas para no arrastrar imports de Firebase. Si `busqueda` sin espacios queda vacía, devuelve `ventas` tal cual.
- `Dashboard.jsx`:
  - el `useMemo` de `VentasUsuarioModal` llama a `filtrarVentasUsuario` pasándole el `formatearNumeroPuesto` **importado** de `sectores.js`;
  - el formateador local de `:307` se renombra a `numeroVisibleEnTabla` (mismo cuerpo, misma salida) y `:417` lo usa.

Test `app/tests/unit/filtrarVentasUsuario.test.js` (escribirlo primero):

```js
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";
import { filtrarVentasUsuario } from "../../src/lib/filtrarVentasUsuario.js";
import { formatearNumeroPuesto } from "../../src/lib/sectores.js";

const deps = {
  compradorDe: () => null,
  rutVisible: (venta) => venta.rut ?? "",
  coincideRut: (rut, termino) => rut.replace(/[.-]/g, "").toLowerCase().includes(termino.replace(/[.-]/g, "")),
  formatearNumeroPuesto,
};
const VENTAS = [
  { id: "v1", nombrePersona: "Ana Pruebas", rut: "11.111.111-1", numero: 201, sector: "Sector Tranque" },
  { id: "v2", nombrePersona: "Beto Pruebas", rut: "22.222.222-2", numero: 15, sector: "Sector Molino" },
];

describe("filtrarVentasUsuario (antes reventaba el panel por TDZ al escribir en el buscador)", () => {
  it("sin búsqueda devuelve todas", () => {
    expect(filtrarVentasUsuario(VENTAS, "   ", deps)).toBe(VENTAS);
  });
  it("busca por nombre sin lanzar", () => {
    expect(filtrarVentasUsuario(VENTAS, "ana", deps).map((v) => v.id)).toEqual(["v1"]);
  });
  it("busca por número de puesto con la etiqueta vigente", () => {
    expect(filtrarVentasUsuario(VENTAS, "a-201", deps).map((v) => v.id)).toEqual(["v1"]);
    expect(filtrarVentasUsuario(VENTAS, "15", deps).map((v) => v.id)).toEqual(["v2"]);
  });
  it("busca por RUT", () => {
    expect(filtrarVentasUsuario(VENTAS, "22222222", deps).map((v) => v.id)).toEqual(["v2"]);
  });
});

describe("Dashboard.jsx no vuelve a sombrear el formateador compartido", () => {
  const fuente = readFileSync(new URL("../../src/components/Dashboard.jsx", import.meta.url), "utf8");
  it("ningún componente redeclara formatearNumeroPuesto", () => {
    expect(fuente).not.toMatch(/const\s+formatearNumeroPuesto\s*=/);
  });
  it("el modal usa el filtro puro", () => {
    expect(fuente).toContain("filtrarVentasUsuario(");
  });
});
```

Si `formatearNumeroPuesto` de `sectores.js` exige `sectoresConfig` para distinguir Molino, pasarle lo mismo que hoy recibe en `:286` (nada) y **ajustar solo el valor esperado del caso «15»** al resultado real de la función compartida, explicándolo en el commit. El caso `a-201` no se toca.

Verificación: `cd app && npx vitest run tests/unit/filtrarVentasUsuario.test.js` → 6 en verde, más los unitarios existentes que importan `Dashboard` (`grep -l Dashboard app/tests/unit/*.test.js`) en verde. Registrar el rojo previo con `verificar.sh dashboard-tdz 1 --rojo`.

## Verificación final

- `cd app && npm run test:unit` → verde.
- `cd app && npm run build` → 0.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → sin altos ni medios.

## Fuera de alcance

Cambiar etiquetas, unificar los formateadores y cualquier otra vista.

PLAN_LISTO
