# Plan: los textos visibles nombran la Ley 19.628 (vigente) y la Ley 21.719 (desde el 15-oct-2027)

## Objetivo
Cambio autorizado por César, transmitido por Nuevo cerebro. Hoy los textos que ve una persona citan solo
«(Ley 21.719)», como si esa ley rigiera. La Ley 21.855 (Diario Oficial del 23-nov-2026) postergó la entrada
en vigencia de la Ley 21.719 al 15 de octubre de 2027, y la base legal vigente es la Ley 19.628. Los textos
deben nombrar las dos leyes:
- la Ley 19.628, como base vigente;
- la Ley 21.719, como la ley para la que el sistema está preparado, con su fecha de entrada en vigencia.

**Nunca** decir que la 21.719 «rige», «está vigente» o «ya aplica».

## Diagnóstico
Textos visibles que citan solo la 21.719 (en `graneros/develop`):
- `app/src/components/FormularioInscripcion.jsx:1454-1455`: etiqueta de la casilla de consentimiento
  («… de esta feria (Ley 21.719).»).
- `app/src/components/Inscritos.jsx:1272`: ayuda de la exportación de contacto (`#exportar-contacto-ayuda`).
- `app/src/lib/exportarInscritos.js:54-55`: `AVISO_ARCHIVO_CONTACTO`, que se muestra en el panel y en el
  encabezado del PDF. Lo fija `app/tests/unit/exportarContactoAvisos.test.js:25`.
- `app/src/lib/inscritosPdf.js:18`: `PIE_IZQUIERDO` del PDF de inscritos. Lo fijan
  `app/tests/unit/inscritosPdf.test.js:96` y `:152`.

Los comentarios de código que citan la 21.719 como criterio de diseño NO se tocan.

`CONSENTIMIENTO_VERSION` (`app/src/lib/inscripcion.js:32`) se queda en `"v1"`. `app/firestore.rules:379` exige
`consentimientoVersion == 'v1'`, y la API de inscripción la valida aparte; subirla rompe las inscripciones
hasta que se desplieguen reglas y API juntas. Este cambio solo agrega la base legal: la finalidad, los datos
y los plazos no cambian. El arquitecto deja pendiente para César la decisión de versionar.

## Patrones de diseño (Refactoring Guru)
No aplica un patrón GoF. Sí una fuente única: un módulo de constantes (`app/src/lib/baseLegal.js`), para que
los cuatro textos no diverjan la próxima vez que cambie la ley.

## Reglas para el constructor
- Prohibido Docker. Prohibido subir `CARGA_MAX_TRABAJOS` o `CARGA_MAX_HOLGADO`.
- `verificacion.txt` solo se anexa.
- No ejecutar las suites de emulador, el build ni `npm run test` completo. Solo los archivos de test nombrados,
  con `npx vitest run <archivos>` desde `app/` (antes, `npm ci` en `app/`). La suite completa la corre el CI
  de GitHub.
- No tocar `CONSENTIMIENTO_VERSION`, `firestore.rules`, las funciones, `.env*` ni `.githooks`.
- Commits locales por tarea, con `git commit --only -- <rutas>`. Sin push.

## Tarea 1: módulo `baseLegal.js`

### Cambios
Crear `app/src/lib/baseLegal.js`:
```js
// Base legal de los textos que ve una persona. Vigente: Ley 19.628. La Ley 21.719 entra en vigencia el
// 15 de octubre de 2027 (Ley 21.855, Diario Oficial del 23-nov-2026): el sistema está preparado para ella,
// pero ningún texto puede decir que ya rige.
export const LEY_VIGENTE = "Ley 19.628";
export const LEY_PREPARADA = "Ley 21.719";
export const FECHA_LEY_PREPARADA = "15 de octubre de 2027";

/** Frase larga, para avisos y ayudas. */
export const BASE_LEGAL_DATOS = `${LEY_VIGENTE}; el sistema ya está preparado para la ${LEY_PREPARADA}, que entra en vigencia el ${FECHA_LEY_PREPARADA}`;

/** Frase corta, para pies de página. */
export const BASE_LEGAL_CORTA = `${LEY_VIGENTE}; ${LEY_PREPARADA} desde el ${FECHA_LEY_PREPARADA}`;
```

### Tests de aceptación
Nuevo `app/tests/unit/baseLegal.test.js`:
```js
import { describe, it, expect } from "vitest";
import { BASE_LEGAL_DATOS, BASE_LEGAL_CORTA, LEY_VIGENTE, LEY_PREPARADA, FECHA_LEY_PREPARADA } from "../../src/lib/baseLegal.js";

const PROHIBIDO = /(rige|vigente|ya aplica|en vigor)[^.;]{0,40}21\.719|21\.719[^.;]{0,40}(rige|está vigente|ya aplica|en vigor)/i;

describe("base legal de los textos visibles", () => {
  it("nombra la ley vigente y la preparada con su fecha", () => {
    expect(LEY_VIGENTE).toBe("Ley 19.628");
    expect(LEY_PREPARADA).toBe("Ley 21.719");
    expect(FECHA_LEY_PREPARADA).toBe("15 de octubre de 2027");
    for (const t of [BASE_LEGAL_DATOS, BASE_LEGAL_CORTA]) {
      expect(t).toContain("Ley 19.628");
      expect(t).toContain("Ley 21.719");
      expect(t).toContain("15 de octubre de 2027");
      expect(t).not.toMatch(PROHIBIDO);
    }
  });
  it("la 19.628 va antes que la 21.719", () => {
    for (const t of [BASE_LEGAL_DATOS, BASE_LEGAL_CORTA]) {
      expect(t.indexOf("19.628")).toBeLessThan(t.indexOf("21.719"));
    }
  });
});
```

### Verificación
`cd app && npx vitest run tests/unit/baseLegal.test.js` (con `--rojo` antes de crear el módulo).

## Tarea 2: los cuatro textos usan la base legal

### Cambios
1. `FormularioInscripcion.jsx`, etiqueta de `#consentimiento`: «Acepto que la Municipalidad de Graneros trate
   mis datos para gestionar mi inscripción y la asignación de puestos de esta feria ({BASE_LEGAL_DATOS}).».
   Importar `BASE_LEGAL_DATOS`; el resto del texto no cambia.
2. `Inscritos.jsx:1272`: «Marca solo los datos que necesitas. Cada exportación queda registrada con tu cuenta,
   el motivo y los datos pedidos ({BASE_LEGAL_DATOS}).»
3. `exportarInscritos.js`: `AVISO_ARCHIVO_CONTACTO` pasa a ser «Este archivo contiene RUT y datos de contacto.
   Guárdalo solo en equipos municipales, no lo reenvíes y elimínalo al terminar (` + BASE_LEGAL_DATOS + `).»
4. `inscritosPdf.js`: `PIE_IZQUIERDO` pasa a ser «Uso interno municipal. Contiene datos personales
   (` + BASE_LEGAL_CORTA + `).».
   Si falla un test del PDF que comprueba que el pie cabe en su ancho:
   - agregar a `baseLegal.js` la constante `BASE_LEGAL_PIE` = «Ley 19.628; Ley 21.719 desde el 15-10-2027» y
     usarla en el pie;
   - agregar su test en `baseLegal.test.js`, con las mismas reglas: las dos leyes, la fecha y sin «rige».

   No acortar nada más.
5. Actualizar las expectativas literales de `exportarContactoAvisos.test.js:25` y de
   `inscritosPdf.test.js:96,152` al texto nuevo, importando las constantes o con el literal completo.

### Tests de aceptación
Nuevo `app/tests/unit/textosBaseLegal.test.js`:
```js
// Ningún texto visible cita la 21.719 sola ni dice que ya rige (Ley 21.855: vigencia el 15-oct-2027).
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";
import { AVISO_ARCHIVO_CONTACTO } from "../../src/lib/exportarInscritos.js";
import { BASE_LEGAL_DATOS } from "../../src/lib/baseLegal.js";

const leer = (r) => readFileSync(new URL(r, import.meta.url), "utf8");
const sinComentarios = (t) =>
  t.replace(/\{\/\*[\s\S]*?\*\/\}/g, "").replace(/\/\*[\s\S]*?\*\//g, "").split("\n").filter((l) => !l.trim().startsWith("//")).join("\n");

const ARCHIVOS = [
  "../../src/components/FormularioInscripcion.jsx",
  "../../src/components/Inscritos.jsx",
  "../../src/lib/exportarInscritos.js",
  "../../src/lib/inscritosPdf.js",
];

describe("textos visibles con la base legal", () => {
  it.each(ARCHIVOS)("%s no cita «(Ley 21.719)» sola fuera de comentarios", (r) => {
    expect(sinComentarios(leer(r))).not.toMatch(/\(Ley 21\.719\)/);
  });
  it("el aviso del archivo de contacto lleva la base legal completa", () => {
    expect(AVISO_ARCHIVO_CONTACTO).toContain(BASE_LEGAL_DATOS);
  });
  it("el consentimiento y la ayuda de exportación usan BASE_LEGAL_DATOS", () => {
    expect(leer("../../src/components/FormularioInscripcion.jsx")).toMatch(/de esta feria \(\{BASE_LEGAL_DATOS\}\)/);
    expect(leer("../../src/components/Inscritos.jsx")).toMatch(/los datos pedidos \(\{BASE_LEGAL_DATOS\}\)/);
  });
});
```
Además, si un test de render existente ya monta `FormularioInscripcion`, añadirle un `it` que compruebe que
la etiqueta de `#consentimiento` contiene «Ley 19.628» y «15 de octubre de 2027». Para encontrarlo:
`grep -l "consentimiento" app/tests/unit/formularioInscripcion*.test.js`. Si ninguno lo monta de forma
reutilizable, omitir este punto y decirlo en el reporte.

### Verificación
`cd app && npx vitest run tests/unit/baseLegal.test.js tests/unit/textosBaseLegal.test.js tests/unit/exportarContactoAvisos.test.js tests/unit/inscritosPdf.test.js tests/unit/exportarInscritos.test.js tests/unit/formularioInscripcionCorreo.test.js`

## Verificación final
Cada uno de estos comandos, con `verificar.sh <slug> final`:
- el comando de la Tarea 2;
- `red-team-fuzzer .`;
- `universal-pattern-detector --with-semgrep .`.

## Fuera de alcance
- Subir `CONSENTIMIENTO_VERSION`: lo decide César y exige desplegar reglas y API juntas.
- Los comentarios de código que citan la 21.719.
- El aviso de privacidad desplegable (Responsable, Finalidad, Conservación…).
- Desplegar: el cambio va a develop y sale en un release posterior.

PLAN_LISTO
