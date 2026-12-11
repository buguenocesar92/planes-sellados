# Plan sellable — vp-fiscalizacion-muniui

Zona sensible: no (solo presentación). Construye: sonnet (CONSTRUCTOR_MODELO=sonnet bash /home/cesar/Dev/reports/seguridad-octubre-2026/continuacion-20261026/claude-api-construye.sh vp-fiscalizacion-muniui). Revisión: agy.

## Docker permitido: no

Regla: **verificacion.txt SOLO ANEXAR** (lo escribe `verificar.sh`; nunca `tee` a mano, nunca editar ni borrar). Si algo
no coincide con lo que este plan dice (salida esperada, línea citada, archivo, conteo): escribir `bloqueo.md` con el
motivo exacto y PARAR. Leer también `anexo-coordinador.md` (choque con el lanzador).

Repo: worktree `/home/cesar/ai-worktrees/vp-fiscalizacion-muniui`, rama `feature/claude-vp-fiscalizacion-muniui-20261206`,
base `22480c28` (graneros/develop). `app/node_modules` ya instalado con `npm ci` (no tocar `package.json` ni el lock).
Commits: `git -C /home/cesar/ai-worktrees/vp-fiscalizacion-muniui commit --only -- <rutas>`, mensaje en español, sin
atribución a IA. Sin push. Los comandos de verificación corren en la raíz del repo (`verificar.sh` hace `bash -c` ahí):
los tests de `app/` se corren con `env -C app npx …` (varios tests leen `package.json`/`public/` relativos a `app/`).

## Objetivo

La pantalla del fiscalizador (ruta real **`/verificar/`**, no `/terreno`: `app/src/pages/verificar.astro:12`) pasa a la
piel de laravel-muni-ui (franja institucional, escudo, acento teal, bordes de control y foco muni, avisos muni) sin
tocar la lógica (lector QR, cola de pendientes/offline, Firestore/API, textos de negocio) ni reglas. Va a producción
mañana: cambio mínimo, solo clases.

## Diagnóstico (medido en 22480c28)

- Stack: Astro 7.4.13 + React 19.3.1 (JSX) + Tailwind 3.4.18 por PostCSS (`app/package.json`, `app/postcss.config.mjs`).
  No hay GPS en esta pantalla (grep sin resultados): nada que preservar ahí.
- venta-puestos **no usa nada de muni-ui** hoy: sin `--muni-*` ni import del paquete (grep `muni` en `app/src` solo da
  «municipal»/«municipioId»). El único tema es `[data-tema="municipal"]` del formulario embebido
  (`app/src/styles/global.css:30-35`), que no aplica a `/verificar/`.
- El escudo YA es el de muni-ui: `app/public/logo.png` tiene el mismo sha256 (`eca992f2…`) que
  `laravel-muni-ui/resources/images/logo-graneros.png`. Se reutiliza; no se copia nada.
- Tokens: muni-ui v0.22.x es CSS plano (`resources/css/muni-ui.css:45-143`), sin React. NO se copia esa hoja: la guarda
  de paleta (`app/tests/unit/paletaGuarda.test.js` + `app/tests/helpers/paleta.js:28-38`) mide contraste solo sobre
  clases de Tailwind con colores hex de `tailwind.config.mjs` (`rgbBase` acepta «familia-variante», una sola palabra
  de variante). Por eso los tokens entran como familias `muni` y `gob` en `theme.extend.colors` con los valores claros
  VERBATIM del paquete, y la guarda los sigue midiendo. Pares medidos (fórmula W3C de `tests/helpers/contraste.js`):
  acento/blanco 5,47; acento-fuerte/blanco 7,58; fuerte sobre suave 7,27; borde de campo/blanco 3,73; ok/blanco 5,31;
  warn/blanco 5,93; danger/blanco 6,34; danger sobre danger-bg 5,48; muted/blanco 6,28.
- **Modo oscuro: la app es SOLO CLARA.** El panel no tiene tema oscuro por decisión S14a (`app/tailwind.config.mjs:7`,
  y `paletaGuarda` falla ante cualquier `dark:` en estos archivos). No se agrega oscuro antes de un pase a producción.
  Las capturas «oscuro» se toman con `prefers-color-scheme: dark` para probar que la pantalla sigue clara y legible.
- Táctil: `<body style="zoom: 0.8">` (`app/src/layouts/Layout.astro`, body) ⇒ la clase `min-h-[60px]` = 48 px reales
  ≥ 44. Se conserva; `fiscalizacionPantalla.test.js:391` y `lectorQrComponente.test.js:25` ya la fijan.
- Clases a cambiar (todas las demás líneas quedan iguales):
  - `app/src/components/Fiscalizacion.jsx:33-50` (constantes `BANDA_TONO`, `BORDE_TONO`, `BOTON*`, `CAMPO`, `ENLACE`),
    `:147` y `:155` (radios), `:178`, `:183`, `:277` (subtítulo `text-slate-500`), `:466`, `:501`, `:544-545`, `:555`,
    `:585`, `:622`; franja antes de `<EncabezadoMarca>` en `:464` y `:493`.
  - `app/src/components/LectorQr.jsx:15`, `:81`, `:89`, `:106`.
  - `app/src/components/InstalarApp.jsx:71`, `:76` (solo lo usa `Fiscalizacion.jsx`; caja azul visible arriba).
- Detalle (a) «mensaje dos veces (alerta + toast)»: en `/verificar/` **no hay toast** (grep `toast` en
  `Fiscalizacion.jsx`, `LectorQr.jsx`, `InstalarApp.jsx`: 0). QR que no es un código de fiscalización: el lector lo
  descarta en silencio (`app/src/lib/lectorQr.js:12-13`); código que no existe: un solo aviso, la tarjeta «NO EXISTE».
  Error de red: una sola alerta + la caja «Pendientes» (contenido distinto). Medido: ya sale una vez. Se FIJA con test
  (pasa en la base: es guarda de regresión, no rojo).
- Detalle (b) input de foto: **no existe** en esta pantalla (0 `type="file"`). No se crea uno (sería funcionalidad
  nueva); se fija con test que no aparece un «Choose File» en inglés.
- Tests existentes que caracterizan la lógica y NO se tocan: `fiscalizacionPantalla.test.js` (28 casos),
  `fiscalizacionMarca.test.js` (6; exige `bg-white text-slate-900 border-slate-200` en el `<header>` y alt
  «Municipalidad de Graneros» exacto: por eso el header conserva esas clases y el alt, y la franja va FUERA del
  `<header>`), `lectorQrComponente.test.js`, `lectorQr.test.js`, `instalarApp.test.js`, `pwaFiscalizacion.test.js`,
  `verificarBundle.test.js`, `paletaGuarda.test.js`, `paletaTokens.test.js`.

## Tarea 1 — Tokens muni, franja y piel de /verificar/ (TDD)

Archivos: crear `app/tests/unit/fiscalizacionMuniUi.test.js` y `app/src/components/muni/MuniFranjaGob.jsx`;
modificar `app/tailwind.config.mjs`, `app/src/components/Fiscalizacion.jsx`, `app/src/components/LectorQr.jsx`,
`app/src/components/InstalarApp.jsx`.

### 1.1 Test (literal; crear tal cual)

```js
// @vitest-environment jsdom
// app/tests/unit/fiscalizacionMuniUi.test.js — aceptación vp-fiscalizacion-muniui (no modificar sin el arquitecto).
// /verificar/ con la piel de laravel-muni-ui (v0.22.x): franja institucional, escudo, acento teal y foco muni,
// 60 px de clase (= 48 px reales con el zoom 0.8 del layout; terreno pide 44). La lógica NO cambia: lo fijan
// fiscalizacionPantalla/lectorQrComponente (intactos) y el bloque «lógica intacta» de este archivo.
import { describe, it, expect, vi, afterEach, beforeEach } from "vitest";
import * as React from "react";
import { readFileSync } from "node:fs";
import { dirname, resolve } from "node:path";
import { fileURLToPath } from "node:url";
import { render, cleanup, screen, within } from "@testing-library/react";
import config from "../../tailwind.config.mjs";

globalThis.React = React;

const T = "v1." + "a".repeat(40) + "." + "b".repeat(22);
const api = vi.hoisted(() => ({ verificar: null, leerContexto: null, observar: null }));
const sesion = vi.hoisted(() => ({ valor: null }));
vi.mock("../../src/lib/fiscalizacionCliente.js", () => ({
  verificar: (...a) => api.verificar(...a),
  leerContexto: (...a) => api.leerContexto(...a),
  observar: (...a) => api.observar(...a),
  pedirCodigoVerificacion: vi.fn(),
}));
vi.mock("../../src/hooks/useAuth.js", () => ({ useAuth: () => sesion.valor }));
vi.mock("../../src/lib/firebase.js", () => ({ db: {}, auth: { currentUser: null } }));
vi.mock("firebase/firestore", () => ({
  collection: vi.fn(() => ({})), query: vi.fn(() => ({})), where: vi.fn(() => ({})),
  getDocs: vi.fn(async () => ({ docs: [] })),
}));

const { default: Fiscalizacion } = await import("../../src/components/Fiscalizacion.jsx");

const inspector = () => ({
  user: { uid: "insp" }, rol: "inspector", nombre: "Inés Inspectora", feriasAsignadas: ["f1"], permisos: [], municipioId: "",
  signOut: vi.fn(async () => ({ success: true })),
});
const CONTEXTO = { ok: true, feria: { id: "f1", nombre: "Feria Sintética", sectores: [{ nombre: "Sector Molino", totalPuestos: 40 }] } };
const NO_EXISTE = { fiscalizacionId: "fis2", origen: "qr", estado: "no_existe", puestos: [], titular: null, giro: null, monto: null, pagado: null, fechaVenta: null };
const FALLO_RED = { ok: false, status: 0, codigo: "red", mensaje: "No pudimos conectar. Revisa la señal e intenta de nuevo." };
const montar = () => render(React.createElement(Fiscalizacion, { baseUrl: "https://api.prueba.invalid" }));
const ir = (ruta) => window.history.replaceState(null, "", ruta);
const fuente = (r) => readFileSync(resolve(dirname(fileURLToPath(import.meta.url)), "../../src/components", r), "utf8");

beforeEach(() => {
  sesion.valor = inspector();
  api.leerContexto = vi.fn(async () => CONTEXTO);
  api.verificar = vi.fn(async () => ({ ok: true, resultado: NO_EXISTE }));
  api.observar = vi.fn(async () => ({ ok: true }));
  window.sessionStorage.clear();
  ir("/verificar/");
});
afterEach(cleanup);

describe("tokens muni-ui en tailwind.config.mjs", () => {
  it("la familia `muni` copia los valores claros de laravel-muni-ui v0.22.x (muni-ui.css)", () => {
    expect(config.theme.extend.colors.muni).toMatchObject({
      DEFAULT: "#0f766e", // --muni-accent
      fuerte: "#115e59", // --muni-accent-strong
      suave: "#f0fdfa", // --muni-accent-soft
      tinta: "#1a1d24", // --muni-text
      tenue: "#5a6070", // --muni-muted
      campo: "#7b849c", // --muni-field-border
      foco: "#0f766e", // --muni-focus
      exito: "#0f7a5a", // --muni-ok-fg
      exitosuave: "#e2f5ee", // --muni-ok-bg
      aviso: "#8a5a00", // --muni-warn-fg
      avisosuave: "#fef3dc", // --muni-warn-bg
      peligro: "#b03030", // --muni-danger-fg
      peligrosuave: "#fdeaea", // --muni-danger-bg
    });
  });
  it("la franja institucional usa los 7 colores gob de muni-ui", () => {
    expect(config.theme.extend.colors.gob).toEqual({
      lima: "#adcd60", petroleo: "#355a63", oro: "#eab02c", naranja: "#c76421", celeste: "#7ccbe1", carmin: "#ca3048", gris: "#9c9b9b",
    });
  });
});

describe("piel muni en /verificar/", () => {
  it("franja institucional decorativa arriba del encabezado, con sus 7 colores", async () => {
    const { container } = montar();
    await screen.findByRole("heading", { name: "Buscar por puesto" });
    const franja = container.querySelector("[data-muni='franja-gob']");
    expect(franja).not.toBeNull();
    expect(franja.getAttribute("aria-hidden")).toBe("true");
    expect(franja.children).toHaveLength(7);
    expect(Boolean(franja.compareDocumentPosition(screen.getByRole("banner")) & Node.DOCUMENT_POSITION_FOLLOWING)).toBe(true);
  });

  it("el escudo es el oficial de muni-ui (/logo.png, mismo sha) y queda dentro del encabezado", async () => {
    montar();
    await screen.findByRole("heading", { name: "Buscar por puesto" });
    const escudo = within(screen.getByRole("banner")).getByRole("img", { name: "Municipalidad de Graneros" });
    expect(escudo.getAttribute("src")).toBe("/logo.png");
  });

  it("los botones de acción usan el acento muni, 60 px de clase y foco muni de 4 px", async () => {
    montar();
    await screen.findByRole("heading", { name: "Buscar por puesto" });
    for (const nombre of ["Escanear", "Buscar puesto"]) {
      const c = screen.getByRole("button", { name: nombre }).className;
      expect(c, nombre).toMatch(/\bbg-muni\b/);
      expect(c, nombre).toMatch(/\bhover:bg-muni-fuerte\b/);
      expect(c, nombre).toMatch(/\bmin-h-\[60px\]/);
      expect(c, nombre).toMatch(/\bfocus-visible:outline-4\b/);
      expect(c, nombre).toMatch(/\bfocus-visible:outline-muni-foco\b/);
      expect(c, nombre).not.toMatch(/blue-/);
    }
  });

  it("campos con el borde de control muni (3,73:1) y foco muni", async () => {
    montar();
    await screen.findByRole("heading", { name: "Buscar por puesto" });
    for (const campo of [screen.getByLabelText("Sector"), screen.getByLabelText("Número de puesto")]) {
      expect(campo.className).toMatch(/\bborder-muni-campo\b/);
      expect(campo.className).toMatch(/\bfocus-visible:outline-muni-foco\b/);
      expect(campo.className).toMatch(/\bmin-h-\[60px\]/);
    }
  });

  it("ni Fiscalizacion.jsx ni LectorQr.jsx conservan el azul histórico ni usan `dark:`", () => {
    for (const r of ["Fiscalizacion.jsx", "LectorQr.jsx"]) {
      expect(fuente(r), r).not.toMatch(/\b(bg|text|border|outline|accent)-blue-\d/);
      expect(fuente(r), r).not.toMatch(/(^|[\s"'`])dark:/m);
    }
  });

  it("el error de red sale con los colores de peligro muni y una sola vez", async () => {
    api.verificar = vi.fn(async () => FALLO_RED);
    ir(`/verificar/#${T}`);
    montar();
    await screen.findByRole("heading", { name: "Pendientes (1)" });
    expect(screen.getAllByText(FALLO_RED.mensaje)).toHaveLength(1);
    const alerta = screen.getByText(FALLO_RED.mensaje).closest("[role=alert]");
    expect(alerta.className).toMatch(/\bbg-muni-peligrosuave\b/);
    expect(alerta.className).toMatch(/\bborder-muni-peligro\b/);
    expect(screen.getAllByRole("alert")).toHaveLength(1);
  });

  it("QR que no corresponde a un comprobante: un solo aviso (la tarjeta), sin alerta repetida ni toast", async () => {
    ir(`/verificar/#${T}`);
    montar();
    await screen.findByRole("heading", { name: "NO EXISTE" });
    expect(screen.getAllByText("El código no corresponde a ningún comprobante.")).toHaveLength(1);
    expect(screen.queryAllByRole("alert")).toHaveLength(0);
    expect(document.querySelector("[data-toast], .toast")).toBeNull();
  });

  it("la pantalla no tiene input de archivo (no hay «Choose File» en inglés que traducir)", async () => {
    const { container } = montar();
    await screen.findByRole("heading", { name: "Buscar por puesto" });
    expect(container.querySelector("input[type=file]")).toBeNull();
  });
});

// Lógica intacta: los textos de negocio y las llamadas de la base 22480c28 siguen tal cual en el fuente.
// Conteos medidos en 22480c28; la piel solo toca className, la franja y las constantes de clases.
describe("lógica intacta", () => {
  const CONTEOS = {
    "Fiscalizacion.jsx": {
      "verificar(": 1, "observar(": 1, "leerContexto(": 1, "guardarPendientes(": 1, "leerPendientes(": 1,
      "replaceState(": 2, "avisarCierreSesionSeguridad(": 1, "cerrarSesionAutomatica(": 1, "useEffect(": 6,
      "useState(": 18, "useRef(": 4, "setTokenEntrante(": 3, "fijarPendientes(": 2, "consultar(": 4,
    },
    "LectorQr.jsx": { "crearLector(": 1, "vibrate?.(80)": 1, "visibilitychange": 2, "alSinCamara?.(": 1, "alLeer?.(": 1, "useState(": 2 },
  };
  const TEXTOS = {
    "Fiscalizacion.jsx": [
      "Observación guardada.", "Esta fiscalización ya tiene una observación.", "No se pudo guardar la observación. Intenta de nuevo.",
      "No escribas datos personales: ni nombres, ni RUT, ni teléfonos.", "Guardar observación", "Leído del código del comprobante.",
      "Buscado por sector y número.", "Ferias · Municipalidad de Graneros", "Cerrar sesión", "Elige una feria para verificar.",
      "Tu sesión venció. Inicia sesión de nuevo para verificar el comprobante.", "Algo falló. Intenta de nuevo.",
      "No se pudieron cargar las ferias. Revisa la señal y recarga la página.", "No hay ferias activas para fiscalizar.",
      "Verificando…", "Códigos leídos que aún no tienen respuesta. Reenvíalos cuando vuelva la señal.", "Buscar por puesto",
      "Para un comprobante que no se puede leer o un puesto sin comprobante.", "Número de puesto", "Buscar puesto",
      "El comprobante corresponde a una venta sin cobro: no hay pago que mostrar.", "Cargando ferias…",
    ],
    "LectorQr.jsx": [
      "No hay permiso para usar la cámara. Actívalo en los ajustes del navegador o usa «Buscar por puesto».",
      "Este teléfono no tiene una cámara disponible para leer el código. Usa «Buscar por puesto».",
      "Otra aplicación está usando la cámara. Ciérrala e intenta de nuevo, o usa «Buscar por puesto».",
      "No se pudo abrir la cámara. Intenta de nuevo o usa «Buscar por puesto».", "Detener cámara", "Escanear",
      "Abriendo la cámara…", "Apunta la cámara al código del comprobante. La imagen no se guarda.",
    ],
  };
  const contar = (s, aguja) => s.split(aguja).length - 1;
  for (const [archivo, conteos] of Object.entries(CONTEOS)) {
    it(`${archivo}: mismas llamadas y hooks que en la base`, () => {
      const s = fuente(archivo);
      for (const [aguja, n] of Object.entries(conteos)) expect(contar(s, aguja), `${archivo} «${aguja}»`).toBe(n);
    });
    it(`${archivo}: los textos de negocio siguen tal cual`, () => {
      const s = fuente(archivo);
      for (const t of TEXTOS[archivo]) expect(s.includes(t), `${archivo} «${t}»`).toBe(true);
    });
  }
});
```

Rojo (medido en 22480c28: **7 failed | 7 passed (14)**; fallan los dos de tokens, franja, botones, campos,
azul/dark y error de red; pasan escudo, NO EXISTE una vez, sin input de archivo y los 4 de «lógica intacta»):

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-fiscalizacion-muniui 1 --rojo 'env -C app npx vitest run tests/unit/fiscalizacionMuniUi.test.js'
```

### 1.2 Implementación (solo clases; ningún cambio de lógica, texto, prop, hook ni orden de elementos)

a) `app/tailwind.config.mjs`: dentro de `theme.extend.colors`, tras `decorativo: colores.slate[300],`, agregar:

```js
        // Piel muni-ui de /verificar/ (vp-fiscalizacion-muniui): valores claros VERBATIM de
        // laravel-muni-ui v0.22.x resources/css/muni-ui.css (--muni-*). Una sola palabra por variante: la guarda
        // de paleta (tests/helpers/paleta.js rgbBase) solo mide «familia-variante». Pares medidos en
        // tests/unit/fiscalizacionMuniUi.test.js y en paletaGuarda.
        muni: {
          DEFAULT: "#0f766e", // --muni-accent (5,47:1 con blanco)
          fuerte: "#115e59", // --muni-accent-strong
          suave: "#f0fdfa", // --muni-accent-soft
          tinta: "#1a1d24", // --muni-text
          tenue: "#5a6070", // --muni-muted
          campo: "#7b849c", // --muni-field-border (3,73:1)
          foco: "#0f766e", // --muni-focus
          exito: "#0f7a5a", // --muni-ok-fg
          exitosuave: "#e2f5ee", // --muni-ok-bg
          aviso: "#8a5a00", // --muni-warn-fg
          avisosuave: "#fef3dc", // --muni-warn-bg
          peligro: "#b03030", // --muni-danger-fg
          peligrosuave: "#fdeaea", // --muni-danger-bg
        },
        // Identidad institucional (--muni-gob-*): solo en la franja, como borde decorativo.
        gob: {
          lima: "#adcd60",
          petroleo: "#355a63",
          oro: "#eab02c",
          naranja: "#c76421",
          celeste: "#7ccbe1",
          carmin: "#ca3048",
          gris: "#9c9b9b",
        },
```

b) Crear `app/src/components/muni/MuniFranjaGob.jsx` (literal):

```jsx
// app/src/components/muni/MuniFranjaGob.jsx — franja institucional de 7 colores (gob-stripe.blade.php de
// laravel-muni-ui v0.22.x). Decorativa. Bordes superiores y no fondo, como el Blade: sale también impresa.
// Clases completas (sin interpolar el color): Tailwind las encuentra y la guarda de paleta las lee.
const COLORES = [
  "border-gob-lima",
  "border-gob-petroleo",
  "border-gob-oro",
  "border-gob-naranja",
  "border-gob-celeste",
  "border-gob-carmin",
  "border-gob-gris",
];

export default function MuniFranjaGob() {
  return (
    <div data-muni="franja-gob" role="presentation" aria-hidden="true" className="flex h-[5px] w-full">
      {COLORES.map((c) => (
        <i key={c} className={`block flex-1 border-t-[5px] ${c}`} />
      ))}
    </div>
  );
}
```

c) Reemplazos de clases, por subcadena exacta, en `Fiscalizacion.jsx`, `LectorQr.jsx` e `InstalarApp.jsx` (todas las
apariciones en esos tres archivos; ninguna otra edición salvo d):

| antes | después |
|---|---|
| `outline-blue-700` | `outline-muni-foco` |
| `bg-blue-700 text-white hover:bg-blue-800` | `bg-muni text-white hover:bg-muni-fuerte` |
| `border-2 border-slate-700 bg-white text-slate-900 hover:bg-slate-100` | `border-2 border-muni-campo bg-white text-muni-tinta hover:bg-muni-suave` |
| `border-2 border-slate-600 bg-white px-4 py-3 text-xl text-slate-900` | `border-2 border-muni-campo bg-white px-4 py-3 text-xl text-muni-tinta` |
| `border-2 border-slate-600 bg-white px-4 py-2` | `border-2 border-muni-campo bg-white px-4 py-2` |
| `text-blue-800` | `text-muni-fuerte` |
| `has-[:checked]:border-blue-800 has-[:checked]:bg-blue-50` | `has-[:checked]:border-muni-fuerte has-[:checked]:bg-muni-suave` |
| `accent-blue-800` | `accent-muni-fuerte` |
| `border-red-700 bg-red-50` | `border-muni-peligro bg-muni-peligrosuave` |
| `text-red-900` | `text-muni-peligro` |
| `text-red-800` | `text-muni-peligro` |
| `exito: "bg-emerald-700 text-white"` | `exito: "bg-muni-exito text-white"` |
| `alerta: "bg-amber-300 text-slate-900"` | `alerta: "bg-muni-aviso text-white"` |
| `peligro: "bg-red-700 text-white"` | `peligro: "bg-muni-peligro text-white"` |
| `"border-emerald-700"` | `"border-muni-exito"` |
| `"border-amber-600"` | `"border-muni-aviso"` |
| `"border-red-700"` | `"border-muni-peligro"` |
| `border-amber-600 bg-amber-50` | `border-muni-aviso bg-muni-avisosuave` |
| `text-base text-slate-500` | `text-base text-muni-tenue` |
| `border-blue-800 bg-blue-50` (InstalarApp) | `border-muni bg-muni-suave` |
| `border-2 border-slate-700 bg-white px-5 py-3 text-xl font-bold text-slate-900 hover:bg-slate-100` (InstalarApp) | `border-2 border-muni-campo bg-white px-5 py-3 text-xl font-bold text-muni-tinta hover:bg-muni-suave` |

NO cambiar: el `<header>` de `EncabezadoMarca` (`bg-white … text-slate-900`, `border-slate-200`), el `alt` del escudo,
`min-h-[60px]`, `min-h-[92px]`, ningún texto.

d) `Fiscalizacion.jsx`: agregar `import MuniFranjaGob from "./muni/MuniFranjaGob.jsx";` justo después de
`import LectorQr from "./LectorQr.jsx";`, y `<MuniFranjaGob />` como línea inmediatamente ANTERIOR a cada una de las
dos `<EncabezadoMarca nombre={nombre} esInspector={esInspector} onCerrarSesion={signOut} />` (`:464` y `:493`).

### 1.3 Verde (medido con este mismo cambio aplicado de prueba: **10 files, 392 passed**)

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-fiscalizacion-muniui 1 'env -C app npx vitest run tests/unit/fiscalizacionMuniUi.test.js tests/unit/fiscalizacionMarca.test.js tests/unit/fiscalizacionPantalla.test.js tests/unit/lectorQrComponente.test.js tests/unit/lectorQr.test.js tests/unit/instalarApp.test.js tests/unit/paletaGuarda.test.js tests/unit/paletaTokens.test.js tests/unit/pwaFiscalizacion.test.js tests/unit/verificarBundle.test.js'
```

Esperado: `Test Files  10 passed (10)` · `Tests  392 passed (392)`, exit 0.

Control «solo clases» en los tres JSX (sale 0 si no hay ninguna línea cambiada fuera de clases/franja/comentarios):

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-fiscalizacion-muniui 1 '! git diff -w -U0 22480c28 -- app/src/components/Fiscalizacion.jsx app/src/components/LectorQr.jsx app/src/components/InstalarApp.jsx | grep -E "^[+-]" | grep -vE "^(\+\+\+|---) " | grep -vE "className=|^[+-]const (BOTON|BOTON_PRIMARIO|BOTON_SECUNDARIO|CAMPO|ENLACE) = |^[+-]  (exito|alerta|peligro|neutro): \"|<MuniFranjaGob />|^\+import MuniFranjaGob from \"\./muni/MuniFranjaGob\.jsx\";|^[+-]\s*//"'
```

Esperado: sin salida, exit 0 (medido así sobre el cambio de prueba).

Commit: `git commit --only -- app/tests/unit/fiscalizacionMuniUi.test.js app/src/components/muni/MuniFranjaGob.jsx app/tailwind.config.mjs app/src/components/Fiscalizacion.jsx app/src/components/LectorQr.jsx app/src/components/InstalarApp.jsx`
— «feat(verificar): piel muni-ui en la pantalla del fiscalizador (franja, acento teal, foco y avisos muni) sin tocar la lógica».

## Tarea 2 — Arnés de capturas sin Firebase + capturas entregables

Arnés en `app/e2e/capturas-fiscalizacion/` (Vite 8.3.8 y `@vitejs/plugin-react` ya vienen en `app/node_modules` por
Astro: **no se agregan dependencias**; Playwright 1.65.1 y Chromium ya instalados). Monta `Fiscalizacion.jsx` con
`useAuth` y `fiscalizacionCliente` reemplazados por stubs de datos 100 % ficticios, el mismo `zoom: 0.8` del layout y
`app/public` (escudo). No entra al build de Astro (está fuera de `src/pages`). Medido: 9 passed en 10,7 s.

Crear tal cual:

`app/e2e/capturas-fiscalizacion/vite.config.mjs`
```js
// Arnés de capturas de /verificar/ (vp-fiscalizacion-muniui): monta Fiscalizacion.jsx sin Firebase ni API,
// con la sesión y la API reemplazadas por stubs de datos 100 % ficticios. No entra al build de Astro.
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "tailwindcss";
import autoprefixer from "autoprefixer";
import { fileURLToPath } from "node:url";

const aqui = (r) => fileURLToPath(new URL(r, import.meta.url));

export default defineConfig({
  root: aqui("."),
  publicDir: aqui("../../public"),
  plugins: [react()],
  resolve: {
    alias: [
      { find: /^\.\.\/hooks\/useAuth\.js$/, replacement: aqui("./stubs/useAuth.js") },
      { find: /^\.\.\/lib\/fiscalizacionCliente\.js$/, replacement: aqui("./stubs/fiscalizacionCliente.js") },
    ],
  },
  css: { postcss: { plugins: [tailwindcss({ config: aqui("../../tailwind.config.mjs") }), autoprefixer()] } },
  server: { host: "127.0.0.1", port: 8791, strictPort: true },
  logLevel: "warn",
});
```

`app/e2e/capturas-fiscalizacion/index.html`
```html
<!DOCTYPE html>
<html lang="es" style="margin: 0; padding: 0; width: 100%; overflow-x: hidden;">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
    <title>Arnés · Fiscalización</title>
  </head>
  <!-- Mismo zoom que Layout.astro pone a /verificar/: 60 px de clase = 48 px reales. -->
  <body style="zoom: 0.8; margin: 0; padding: 0; overflow-x: hidden;">
    <div id="raiz"></div>
    <script type="module" src="./main.jsx"></script>
  </body>
</html>
```

`app/e2e/capturas-fiscalizacion/main.jsx`
```jsx
import "../../src/styles/global.css";
import { createRoot } from "react-dom/client";
import Fiscalizacion from "../../src/components/Fiscalizacion.jsx";

createRoot(document.getElementById("raiz")).render(<Fiscalizacion baseUrl="https://api.ficticia.invalid" />);
```

`app/e2e/capturas-fiscalizacion/stubs/useAuth.js`
```js
// Sesión ficticia de un fiscalizador: ningún dato real.
const SESION = {
  user: { uid: "fiscal-ficticio" }, rol: "inspector", nombre: "Fiscal Ficticio", feriasAsignadas: ["feria-ficticia"],
  permisos: [], municipioId: "", signOut: async () => ({ success: true }),
};
export const useAuth = () => SESION;
```

`app/e2e/capturas-fiscalizacion/stubs/fiscalizacionCliente.js`
```js
// API ficticia: el escenario sale de ?escenario= (normal | valido | invalido | sinconexion).
const escenario = new URLSearchParams(window.location.search).get("escenario") ?? "normal";
const CONTEXTO = { ok: true, feria: { id: "feria-ficticia", nombre: "Feria Ficticia de Prueba", sectores: [{ nombre: "Sector Ficticio", totalPuestos: 30 }] } };
const VALIDO = {
  fiscalizacionId: "fis-ficticia", origen: "qr", estado: "valido", feria: { id: "feria-ficticia", nombre: "Feria Ficticia de Prueba" },
  puestos: [{ sector: "Sector Ficticio", numero: 12, esExtra: false }], cantidadPuestos: 1,
  titular: { nombre: "Persona Ficticia", rutParcial: "11.111.***-1" }, giro: "Verduras", monto: 15000, pagado: true, fechaVenta: "2026-12-07",
};
const INVALIDO = { fiscalizacionId: "fis-ficticia-2", origen: "qr", estado: "no_existe", puestos: [], titular: null, giro: null, monto: null, pagado: null, fechaVenta: null };

export const leerContexto = async () => CONTEXTO;
export const observar = async () => ({ ok: true });
export const pedirCodigoVerificacion = async () => ({ ok: false });
export const verificar = async () => {
  if (escenario === "valido") return { ok: true, resultado: VALIDO };
  if (escenario === "invalido") return { ok: true, resultado: INVALIDO };
  return { ok: false, status: 0, codigo: "red", mensaje: "No pudimos conectar. Revisa la señal e intenta de nuevo." };
};
```

`app/e2e/capturas-fiscalizacion/playwright.config.mjs`
```js
import { defineConfig } from "@playwright/test";
import { fileURLToPath } from "node:url";

// El servidor corre en app/: Tailwind resuelve `content: ["./src/**"]` contra el directorio de trabajo.
const APP = fileURLToPath(new URL("../..", import.meta.url));
export default defineConfig({
  testDir: ".",
  testMatch: "capturas.spec.mjs",
  workers: 1,
  retries: 0,
  outputDir: "../salida/capturas-fiscalizacion",
  reporter: "list",
  use: { baseURL: "http://127.0.0.1:8791", browserName: "chromium", locale: "es-CL", timezoneId: "America/Santiago", viewport: { width: 390, height: 844 }, deviceScaleFactor: 2, isMobile: true, hasTouch: true },
  webServer: { command: "npx vite --config e2e/capturas-fiscalizacion/vite.config.mjs", url: "http://127.0.0.1:8791/", cwd: APP, reuseExistingServer: false, timeout: 60000 },
});
```

`app/e2e/capturas-fiscalizacion/capturas.spec.mjs`
```js
// Capturas de revisión de /verificar/ con la piel de muni-ui: 390×844, preferencia clara y oscura, cuatro estados.
// Además mide en el navegador real: 44 px táctiles y foco visible. Datos 100 % ficticios.
import { test, expect } from "@playwright/test";
import { mkdirSync } from "node:fs";

const DESTINO = process.env.CAPTURAS_DIR ?? `${process.env.HOME}/Dev/reports/muni/vp-fiscalizacion-muniui`;
const TOKEN = "v1." + "a".repeat(40) + "." + "b".repeat(22);
const ESTADOS = [
  { n: "1-normal", q: "normal", hash: "", espera: { role: "heading", name: "Buscar por puesto" } },
  { n: "2-qr-valido", q: "valido", hash: `#${TOKEN}`, espera: { role: "heading", name: "VÁLIDO" } },
  { n: "3-qr-invalido", q: "invalido", hash: `#${TOKEN}`, espera: { role: "heading", name: "NO EXISTE" } },
  { n: "4-sin-conexion", q: "sinconexion", hash: `#${TOKEN}`, espera: { role: "heading", name: "Pendientes (1)" } },
];

mkdirSync(DESTINO, { recursive: true });

for (const esquema of ["light", "dark"]) {
  for (const e of ESTADOS) {
    test(`${esquema} ${e.n}`, async ({ page }) => {
      await page.emulateMedia({ colorScheme: esquema, reducedMotion: "reduce" });
      await page.goto(`/?escenario=${e.q}${e.hash}`);
      await expect(page.getByRole(e.espera.role, { name: e.espera.name })).toBeVisible();
      // 44×44 en terreno: todo botón, campo y enlace visible mide al menos 44 px reales de alto.
      const bajos = await page.evaluate(() =>
        [...document.querySelectorAll("button, a[href], input:not([type=radio]), select, textarea")]
          .filter((el) => el.offsetParent !== null)
          .map((el) => ({ t: (el.textContent || el.id).trim().slice(0, 30), h: el.getBoundingClientRect().height }))
          .filter((x) => x.h < 44),
      );
      expect(bajos).toEqual([]);
      await page.screenshot({ path: `${DESTINO}/verificar-390x844-${esquema === "light" ? "claro" : "oscuro"}-${e.n}.png`, fullPage: true });
    });
  }
}

test("foco visible: el botón Escanear muestra un contorno de al menos 2 px al tabular", async ({ page }) => {
  await page.goto("/?escenario=normal");
  const boton = page.getByRole("button", { name: "Escanear" });
  await expect(boton).toBeVisible();
  await boton.focus();
  await page.keyboard.press("Shift+Tab");
  await page.keyboard.press("Tab");
  const contorno = await boton.evaluate((el) => {
    const s = getComputedStyle(el);
    return { estilo: s.outlineStyle, ancho: parseFloat(s.outlineWidth) };
  });
  expect(contorno.estilo).not.toBe("none");
  expect(contorno.ancho).toBeGreaterThanOrEqual(2);
});
```

Verificación (sin rojo: el arnés es infraestructura de captura; pasa también en la base, medido 9 passed):

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-fiscalizacion-muniui 2 'env -C app npx playwright test -c e2e/capturas-fiscalizacion/playwright.config.mjs && ls /home/cesar/Dev/reports/muni/vp-fiscalizacion-muniui/verificar-390x844-*.png | wc -l'
```

Esperado: `9 passed`, y `8` (las 8 PNG en `~/Dev/reports/muni/vp-fiscalizacion-muniui/`), exit 0. Mirar las 8 PNG y
anotar en `reporte.md` una línea por captura (qué estado, franja visible, acento teal, sin texto cortado).

Commit: `git commit --only -- app/e2e/capturas-fiscalizacion` — «test(verificar): arnés de capturas sin Firebase de la
pantalla del fiscalizador (390 px, cuatro estados, 44 px y foco medidos en Chromium)».

## Verificación final

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-fiscalizacion-muniui final 'env -C app npx vitest run tests/unit'
```
Esperado: exit 0, `Test Files  572 passed | 1 skipped (573)` (≈11 min; correrlo con timeout de Bash ≥ 20 min y NO
cortarlo). Medido con el cambio de prueba SIN commitear: `1 failed | 571 passed | 1 skipped`; el único rojo fue
`publicacionArbolFinal.test.js › no tiene cambios sin commitear`, que exige el árbol limpio: con las dos tareas ya
commiteadas debe pasar. Si falla cualquier otro: bloqueo.md.

Control de rutas (sale 0 si el diff contra la base solo toca las rutas permitidas y el árbol está limpio):

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-fiscalizacion-muniui final 'test -z "$(git status --porcelain --untracked-files=all -- . ":!.superpowers")" && ! git diff --name-only 22480c28 HEAD | grep -vxE "app/src/components/(Fiscalizacion|LectorQr|InstalarApp)\.jsx|app/src/components/muni/MuniFranjaGob\.jsx|app/tailwind\.config\.mjs|app/tests/unit/fiscalizacionMuniUi\.test\.js|app/e2e/capturas-fiscalizacion/(vite\.config\.mjs|index\.html|main\.jsx|playwright\.config\.mjs|capturas\.spec\.mjs|stubs/useAuth\.js|stubs/fiscalizacionCliente\.js)"'
```
Esperado: sin salida, exit 0. Cualquier otra ruta (lib/, hooks/, firestore.rules, functions/, package*.json, tests
existentes, Layout.astro, global.css) = bloqueo.

Escáneres estáticos sobre el diff:
```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-fiscalizacion-muniui final 'red-team-fuzzer . && universal-pattern-detector --with-semgrep .'
```
Esperado: exit 0 (salida 1 = hallazgo alto: corregir solo si está en las rutas de este plan; si no, bloqueo.md).

## Fuera de alcance

- Lógica: `app/src/lib/**`, `app/src/hooks/**`, lector (`lib/lectorQr.js`), cola de pendientes, API/Firestore,
  `firestore.rules`, `functions/`, permisos, textos de negocio, PWA (`manifest-fiscalizacion.json`, `sw.js`).
- Modo oscuro (la app es solo clara por S14a; agregarlo exige quitar la regla `dark:` de `paletaGuarda`: decisión de
  César, no de esta rama).
- Input de foto: no existe en `/verificar/`; crearlo es funcionalidad nueva.
- Copiar `muni-ui.css` o la fuente DM Sans (la pantalla queda con la fuente del sistema, como hoy).
- `Layout.astro` (`zoom: 0.8`, `theme-color #2563eb`, manifiesto), resto del panel, AuthGuard/login.
- Tests existentes: no se modifica ninguno.
- CHANGELOG.md (lleva el número de PR: lo agrega quien abra la PR), push, PR, merge, despliegue.

## Riesgos

- Producción mañana: el cambio es solo de clases; si Tailwind no generara una clase nueva (p. ej. `accent-muni-fuerte`,
  `outline-muni-foco`, `border-t-[5px]`), la pantalla quedaría sin ese color pero funcional. Las capturas del arnés usan
  el mismo Tailwind/config que el build y lo muestran.
- `npm run build` no se corre aquí (la guarda del build exige variables `PUBLIC_*` de producción que no van en el repo).
- El `zoom: 0.8` del body deja ~20 % de margen derecho en 390 px (se ve en las capturas); es comportamiento previo de
  `/verificar/`, no de esta rama.
- La «oscura» de las capturas es la misma pantalla clara bajo `prefers-color-scheme: dark`: decirlo así al entregar.
- Arnés depende de Vite y `@vitejs/plugin-react` transitivos de Astro (no declarados): si Astro deja de traerlos, el
  arnés falla con un error claro; no afecta producción.

PLAN_LISTO
