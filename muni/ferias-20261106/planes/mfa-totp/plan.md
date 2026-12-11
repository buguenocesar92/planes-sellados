# Plan: segundo factor con app autenticadora (TOTP) en venta-puestos

Base: `origin/main` @ 7b32432. SDK: `firebase` 12.19.0 (`app/package.json:21`), que trae `@firebase/auth` 1.13.6.

## Diagnóstico

**Qué ofrece el SDK de verdad.** Lo revisé en `app/node_modules/firebase/node_modules/@firebase/auth/dist/auth-public.d.ts:3523-3612` y en https://firebase.google.com/docs/auth/web/totp-mfa.

- `TotpMultiFactorGenerator` tiene:
  - `generateSecret(session: MultiFactorSession): Promise<TotpSecret>`
  - `assertionForEnrollment(secret, oneTimePassword)`
  - `assertionForSignIn(enrollmentId, oneTimePassword)`
  - `FACTOR_ID: 'totp'`
- `TotpSecret` tiene `secretKey`, `hashingAlgorithm`, `codeLength`, `codeIntervalSeconds`, `enrollmentCompletionDeadline` y `generateQrCodeUrl(accountName?, issuer?)`.
- **`getTotpSecret` no existe**: hay que usar `generateSecret`.
- Al iniciar sesión, los hints del resolver traen `factorId` (`"phone"` o `"totp"`) y `uid`. La aserción TOTP se arma con `assertionForSignIn(hint.uid, otp)` y luego se llama a `resolver.resolveSignIn(aserción)`. TOTP no usa reCAPTCHA.
- El build de Node, que es el que carga vitest, sí define `TotpMultiFactorGenerator.FACTOR_ID = "totp"` (`dist/node-esm/totp-BU9AvxK8.js:7556`).
- **Problema con el QR.** `generateQrCodeUrl` arma la URL concatenando texto sin codificar (`totp-BU9AvxK8.js:7641`):
  `` `otpauth://totp/${issuer}:${accountName}?secret=…&issuer=${issuer}…` ``
  Si recibe `"Ferias Graneros"`, la URI queda con un espacio, lo que no es válido según RFC 3986 y el Key-Uri-Format. Un correo con `+` también rompe la URI. Por eso hay que pasar los dos argumentos con `encodeURIComponent`.

**Cómo está el código hoy.**

- `app/src/lib/mfa.js:5-11` importa solo lo de SMS (`PhoneAuthProvider`, `PhoneMultiFactorGenerator`, `RecaptchaVerifier`).
- `app/src/lib/mfa.js:17-29`: `MENSAJES_MFA` está pensado para SMS. En `:28`, `operation-not-allowed` dice «por SMS».
- `app/src/lib/mfa.js:88-95`: `pistasSmsMfa` usa un respaldo `?? "phone"` porque `PhoneMultiFactorGenerator.FACTOR_ID` no existe en el build de Node.
- **Cuidado con los mocks.** `tests/unit/mfa.test.js:3-14` y `tests/unit/mfaEnrolamiento.test.js:4-17` mockean `firebase/auth` **sin** `TotpMultiFactorGenerator`. Vitest lanza un error al *acceder* a una exportación que el mock no define. Por eso `mfa.js` **no puede leer `TotpMultiFactorGenerator` a nivel de módulo ni en las funciones de SMS**: `FACTOR_TOTP` tiene que ser el literal `"totp"`.
- `app/src/components/EnrolamientoMfa.jsx:31-106` solo sabe inscribir SMS y llama a `onInscrito` apenas termina. No deja elegir método ni agregar un respaldo.
- En `AuthGuard.jsx` (Login):
  - `:64-70` y `:127-163`: los estados y handlers del desafío están dentro de `Login`.
  - `:110-117`: solo se queda con la primera pista SMS. Si la cuenta tiene un factor TOTP, el mensaje dice «no es SMS y aún no está disponible».
- **Bug: formularios anidados.** El `<form onSubmit={completarMfa}>` de `AuthGuard.jsx:317` queda dentro de `<form onSubmit={handleSubmit}>` (`:227-355`). Eso es HTML inválido, y Enter puede mandar el formulario equivocado.
- `AuthGuard.jsx:550`, `useAuth.js:59`, `apiAuth.js:28` y `.env.example:22` hablan solo de «SMS».
- `firebase.json`: la CSP tiene `img-src 'self' data: …`. Un `<svg>` dibujado directo no necesita cambios en la CSP.
- En el lockfile no hay ninguna librería de QR. No hay analítica en `app/src`: no aparecen `logEvent`, `gtag` ni `sentry`.
- Los tests de componentes usan `// @vitest-environment jsdom`, `@testing-library/react`, `userEvent` y `tests/helpers/axe.js` (`violaciones`), y mockean `../../src/lib/mfa.js` con `vi.mock(…, async (original) => ({ ...(await original()), ...falsos }))`.
- **Un test existente que hay que cuidar.** `authGuardApiAuth.test.js:49-54` muestra `EnrolamientoMfa` con el `mfa.js` **real** y un usuario falso. Si el componente llama a `multiFactor(user)` sin protección, revienta. Por eso `tiposFactorInscritos` tiene que ser tolerante a errores.
- Identity Platform hoy tiene SMS habilitado solo para CL. TOTP lo habilita el coordinador por REST, conservando SMS. La API Laravel no cambia.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita patrón? No: hay solo dos tipos de factor (`phone` y `totp`) y se distinguen en dos lugares (inscripción y desafío). Un `switch` por `factorId` es más simple que una Strategy. La regla de al menos 3 casos no se cumple. Si llega un tercer factor (por ejemplo passkeys), se reevalúa Strategy (https://refactoring.guru/es/design-patterns/strategy).

## Tarea 1 — Adaptadores TOTP en `lib/mfa.js` y portapapeles

**Archivos**
- `app/src/lib/mfa.js`: agregar código; las funciones de SMS no cambian.
- `app/src/lib/portapapeles.js`: nuevo.
- `app/tests/unit/mfaTotp.test.js`: nuevo.
- `app/tests/unit/portapapeles.test.js`: nuevo.

**Contratos exactos en `mfa.js`.** Sumar `TotpMultiFactorGenerator` al import de `firebase/auth`. Se accede a él **solo dentro** de las funciones TOTP.

```js
export const FACTOR_SMS = "phone";          // literal: el build de Node no expone PhoneMultiFactorGenerator.FACTOR_ID
export const FACTOR_TOTP = "totp";          // literal: los mocks de firebase/auth de los tests de SMS no definen TotpMultiFactorGenerator
export const EMISOR_TOTP = "Ferias Graneros";
export const NOMBRE_FACTOR_TOTP = "App autenticadora";

export async function generarSecretoTotp(user)            // multiFactor(user).getSession() → TotpMultiFactorGenerator.generateSecret(session)
export function urlQrTotp(secreto, cuentaVisible)          // secreto.generateQrCodeUrl(encodeURIComponent(cuentaVisible || "operador"), encodeURIComponent(EMISOR_TOTP))
export function normalizarCodigoOtp(texto)                 // quita espacios y guiones; "^\d{6}$" → string, si no → null
export function agruparClaveTotp(clave)                    // "JBSWY3DPEHPK3PXP" → "JBSW Y3DP EHPK 3PXP" (solo para mostrar)
export async function completarEnrolamientoTotp({ user, secreto, codigo })
  // codigo normalizado; si es null → throw { code: "auth/invalid-verification-code" } sin llamar al SDK
  // TotpMultiFactorGenerator.assertionForEnrollment(secreto, codigo) → multiFactor(user).enroll(aserción, NOMBRE_FACTOR_TOTP)
export function pistasTotpMfa(resolver)                    // hints con factorId === FACTOR_TOTP
export function pistasMfaSoportadas(resolver)              // [...totp, ...phone], conserva el orden relativo y descarta factorId desconocidos
export function crearAsercionTotpMfa(hint, codigo)         // TotpMultiFactorGenerator.assertionForSignIn(hint.uid, String(codigo).trim())
export function etiquetaPistaMfa(hint)
  // totp: "App autenticadora", o "App autenticadora (<displayName>)" si el displayName existe y es distinto
  // phone: `SMS al ${hint.phoneNumber || "teléfono registrado"}`
export function tiposFactorInscritos(user)                 // Set de factorId; user null o si multiFactor lanza → new Set() (solo afecta las opciones que se ofrecen; la exigencia real la impone el servidor)
export function mensajeErrorTotp(error, fallback)          // MENSAJES_TOTP[code] || MENSAJES_MFA[code] || fallback
```

`MENSAJES_TOTP` (textos exactos):

| code | mensaje |
|---|---|
| `auth/invalid-verification-code` | El código no es correcto o ya cambió. Escribe el código que muestra ahora la app y revisa que la hora del teléfono sea automática. |
| `auth/code-expired` | El código ya cambió. Escribe el que muestra ahora la app. |
| `auth/invalid-multi-factor-session` / `auth/missing-multi-factor-session` | La clave de inscripción venció. Genera una clave nueva y escanéala otra vez. |
| `auth/operation-not-allowed` | La app autenticadora aún no está habilitada en el sistema. Usa SMS o avisa a soporte. |
| `auth/too-many-requests` | Demasiados intentos. Espera unos minutos antes de volver a intentar. |
| `auth/maximum-second-factor-count-exceeded` | Ya tienes el máximo de segundos factores inscritos. |
| `auth/second-factor-already-in-use` | Esa app autenticadora ya está inscrita en tu cuenta. |

Agregar también a `MENSAJES_MFA` la clave `"auth/too-many-requests": "Demasiados intentos. Espera unos minutos antes de volver a intentar."`.

**Regla:** nada de `console.*` en `mfa.js`. El secreto y el código nunca se concatenan en un mensaje ni en un `Error`.

**`portapapeles.js`**

```js
export async function copiarTexto(texto)  // navigator.clipboard.writeText; si no existe → throw new Error("portapapeles-no-disponible")
```

**Test `app/tests/unit/mfaTotp.test.js`**

```js
// app/tests/unit/mfaTotp.test.js — aceptación mfa-totp T1; no modificar sin el arquitecto.
import { describe, expect, it, vi, beforeEach } from "vitest";

const mocks = vi.hoisted(() => ({
  getMultiFactorResolver: vi.fn(),
  multiFactor: vi.fn(),
  PhoneAuthProvider: class PhoneAuthProvider { verifyPhoneNumber() { return Promise.resolve("verification-id"); } },
  PhoneMultiFactorGenerator: { FACTOR_ID: "phone", assertion: vi.fn(() => "asercion-sms") },
  RecaptchaVerifier: vi.fn(function RecaptchaVerifier() {}),
  TotpMultiFactorGenerator: {
    FACTOR_ID: "totp",
    generateSecret: vi.fn(),
    assertionForEnrollment: vi.fn(() => "asercion-totp-enrol"),
    assertionForSignIn: vi.fn(() => "asercion-totp-login"),
  },
}));
vi.mock("firebase/auth", () => mocks);

const {
  FACTOR_SMS, FACTOR_TOTP, EMISOR_TOTP, NOMBRE_FACTOR_TOTP,
  generarSecretoTotp, urlQrTotp, completarEnrolamientoTotp, normalizarCodigoOtp, agruparClaveTotp,
  pistasTotpMfa, pistasMfaSoportadas, crearAsercionTotpMfa, etiquetaPistaMfa,
  tiposFactorInscritos, mensajeErrorTotp, mensajeErrorMfa,
} = await import("../../src/lib/mfa.js");

const T = mocks.TotpMultiFactorGenerator;
beforeEach(() => { vi.clearAllMocks(); });

describe("constantes TOTP", () => {
  it("usa los identificadores del SDK y el emisor municipal", () => {
    expect(FACTOR_SMS).toBe("phone");
    expect(FACTOR_TOTP).toBe("totp");
    expect(EMISOR_TOTP).toBe("Ferias Graneros");
    expect(NOMBRE_FACTOR_TOTP).toBe("App autenticadora");
  });
});

describe("inscripción TOTP", () => {
  it("genera el secreto con la sesión MFA del usuario", async () => {
    const secreto = { secretKey: "JBSWY3DPEHPK3PXP" };
    mocks.multiFactor.mockReturnValue({ getSession: vi.fn(async () => "sesion-mfa") });
    T.generateSecret.mockResolvedValue(secreto);
    await expect(generarSecretoTotp({ uid: "u1" })).resolves.toBe(secreto);
    expect(T.generateSecret).toHaveBeenCalledWith("sesion-mfa");
  });

  it("codifica cuenta y emisor antes de armar la URL otpauth (el SDK no los codifica)", () => {
    const secreto = { generateQrCodeUrl: vi.fn(() => "otpauth://totp/x") };
    expect(urlQrTotp(secreto, "ana+feria@muni.cl")).toBe("otpauth://totp/x");
    expect(secreto.generateQrCodeUrl).toHaveBeenCalledWith("ana%2Bferia%40muni.cl", "Ferias%20Graneros");
    urlQrTotp(secreto, "");
    expect(secreto.generateQrCodeUrl).toHaveBeenLastCalledWith("operador", "Ferias%20Graneros");
  });

  it.each([["123456", "123456"], [" 123 456 ", "123456"], ["123-456", "123456"]])("normaliza %s", (e, s) => {
    expect(normalizarCodigoOtp(e)).toBe(s);
  });
  it.each(["12345", "1234567", "abcdef", "", null, undefined])("rechaza %s", (v) => {
    expect(normalizarCodigoOtp(v)).toBeNull();
  });

  it("agrupa la clave de a 4 solo para mostrarla", () => {
    expect(agruparClaveTotp("JBSWY3DPEHPK3PXP")).toBe("JBSW Y3DP EHPK 3PXP");
  });

  it("completa la inscripción con la aserción TOTP y el nombre visible", async () => {
    const enroll = vi.fn(async () => undefined);
    mocks.multiFactor.mockReturnValue({ enroll });
    const secreto = { secretKey: "S" };
    await completarEnrolamientoTotp({ user: { uid: "u1" }, secreto, codigo: " 123 456 " });
    expect(T.assertionForEnrollment).toHaveBeenCalledWith(secreto, "123456");
    expect(enroll).toHaveBeenCalledWith("asercion-totp-enrol", "App autenticadora");
  });

  it("un código mal formado no llega al SDK", async () => {
    mocks.multiFactor.mockReturnValue({ enroll: vi.fn() });
    await expect(completarEnrolamientoTotp({ user: { uid: "u1" }, secreto: {}, codigo: "12" }))
      .rejects.toMatchObject({ code: "auth/invalid-verification-code" });
    expect(T.assertionForEnrollment).not.toHaveBeenCalled();
  });
});

describe("desafío con varios factores", () => {
  const sms = { factorId: "phone", uid: "e-sms", phoneNumber: "+56•••••5678" };
  const totp = { factorId: "totp", uid: "e-totp", displayName: "App autenticadora" };
  const otro = { factorId: "webauthn", uid: "e-x" };

  it("ordena la app autenticadora primero y descarta factores desconocidos", () => {
    const resolver = { hints: [sms, otro, totp] };
    expect(pistasMfaSoportadas(resolver)).toEqual([totp, sms]);
    expect(pistasTotpMfa(resolver)).toEqual([totp]);
    expect(pistasMfaSoportadas(null)).toEqual([]);
  });

  it("crea la aserción de login con el uid del hint", () => {
    expect(crearAsercionTotpMfa(totp, " 123456 ")).toBe("asercion-totp-login");
    expect(T.assertionForSignIn).toHaveBeenCalledWith("e-totp", "123456");
  });

  it("etiqueta cada hint en español sin duplicar el nombre", () => {
    expect(etiquetaPistaMfa(totp)).toBe("App autenticadora");
    expect(etiquetaPistaMfa({ ...totp, displayName: "Mi celular" })).toBe("App autenticadora (Mi celular)");
    expect(etiquetaPistaMfa(sms)).toBe("SMS al +56•••••5678");
    expect(etiquetaPistaMfa({ factorId: "phone" })).toBe("SMS al teléfono registrado");
  });
});

describe("factores inscritos", () => {
  it("devuelve los tipos inscritos y tolera usuarios que el SDK no reconoce", () => {
    mocks.multiFactor.mockReturnValue({ enrolledFactors: [{ factorId: "phone" }] });
    const tipos = tiposFactorInscritos({ uid: "u1" });
    expect(tipos.has("phone")).toBe(true);
    expect(tipos.has("totp")).toBe(false);
    expect(tiposFactorInscritos(null).size).toBe(0);
    mocks.multiFactor.mockImplementation(() => { throw new TypeError("no es un User"); });
    expect(tiposFactorInscritos({ uid: "u1" }).size).toBe(0);
    mocks.multiFactor.mockReset();
  });
});

describe("mensajes TOTP", () => {
  it("traduce los errores sin filtrar el texto del SDK", () => {
    expect(mensajeErrorTotp({ code: "auth/invalid-verification-code" })).toMatch(/no es correcto/);
    expect(mensajeErrorTotp({ code: "auth/invalid-verification-code" })).toMatch(/hora/);
    expect(mensajeErrorTotp({ code: "auth/invalid-multi-factor-session" })).toMatch(/clave nueva/);
    expect(mensajeErrorTotp({ code: "auth/operation-not-allowed" })).toMatch(/app autenticadora.*no está habilitada/i);
    expect(mensajeErrorTotp({ code: "auth/too-many-requests" })).toMatch(/intentos/);
    expect(mensajeErrorTotp({ code: "auth/maximum-second-factor-count-exceeded" })).toMatch(/máximo/);
    expect(mensajeErrorTotp({ code: "auth/requires-recent-login" })).toMatch(/inicia sesión/i);
    expect(mensajeErrorTotp({ code: "auth/x", message: "detalle interno" }, "No se pudo.")).toBe("No se pudo.");
    expect(mensajeErrorMfa({ code: "auth/too-many-requests" })).toMatch(/intentos/);
  });

  it("no escribe en la consola", async () => {
    const espias = ["log", "info", "warn", "error", "debug"].map((m) => vi.spyOn(console, m).mockImplementation(() => {}));
    mocks.multiFactor.mockReturnValue({ getSession: vi.fn(async () => "s"), enroll: vi.fn() });
    T.generateSecret.mockResolvedValue({ secretKey: "JBSWY3DPEHPK3PXP" });
    await generarSecretoTotp({ uid: "u1" });
    await completarEnrolamientoTotp({ user: { uid: "u1" }, secreto: {}, codigo: "123456" });
    await completarEnrolamientoTotp({ user: { uid: "u1" }, secreto: {}, codigo: "x" }).catch(() => {});
    for (const e of espias) { expect(e).not.toHaveBeenCalled(); e.mockRestore(); }
  });
});
```

**Test `app/tests/unit/portapapeles.test.js`**

```js
// app/tests/unit/portapapeles.test.js — aceptación mfa-totp T1; no modificar sin el arquitecto.
import { describe, it, expect, vi, afterEach } from "vitest";
const { copiarTexto } = await import("../../src/lib/portapapeles.js");
afterEach(() => vi.unstubAllGlobals());

describe("copiarTexto", () => {
  it("usa la API asíncrona del portapapeles", async () => {
    const writeText = vi.fn(async () => undefined);
    vi.stubGlobal("navigator", { clipboard: { writeText } });
    await copiarTexto("JBSWY3DPEHPK3PXP");
    expect(writeText).toHaveBeenCalledWith("JBSWY3DPEHPK3PXP");
  });
  it("falla de forma explícita sin portapapeles", async () => {
    vi.stubGlobal("navigator", {});
    await expect(copiarTexto("x")).rejects.toThrow("portapapeles-no-disponible");
  });
});
```

**Verificación**

```bash
cd app && npx vitest run tests/unit/mfaTotp.test.js tests/unit/portapapeles.test.js tests/unit/mfa.test.js tests/unit/mfaEnrolamiento.test.js
```

Salida esperada: los 4 archivos en verde. Los tests de SMS existentes siguen en verde sin tocarlos, lo que prueba que no se lee `TotpMultiFactorGenerator` fuera de las funciones TOTP.

**Criterios de aceptación**
- Las funciones de SMS no cambian.
- No hay `console.*`.
- No hay accesos a `TotpMultiFactorGenerator` a nivel de módulo.

## Tarea 2 — Componente `CodigoQr` (dependencia `uqr`, pequeña y auditada)

**Por qué una dependencia.** Programar un codificador QR a mano (Reed-Solomon, máscaras, versiones) es fácil de hacer mal y difícil de revisar. Propongo `uqr@0.1.3`:
- Es de unjs y es un port del generador de referencia de Nayuki.
- Licencia MIT, **sin dependencias**, ESM, separable por partes.
- Su última publicación es de 2026-04.

Se usa solo `encode()`, que devuelve una matriz de booleanos, y el `<svg>` lo arma React: **sin `dangerouslySetInnerHTML`** y sin cambios en la CSP. **Si el coordinador rechaza la dependencia**, `EnrolamientoTotp` no monta `CodigoQr` y queda la clave en texto más el enlace `otpauth`, que de todos modos son obligatorios. Esa alternativa está aislada en un solo componente.

**Archivos**
- `app/package.json` y `app/package-lock.json`: con `npm --prefix app install --save-exact uqr@0.1.3`.
- `app/src/components/CodigoQr.jsx`: nuevo.
- `app/tests/unit/codigoQr.test.js`: nuevo.

**Contrato**
- `export default function CodigoQr({ texto, etiqueta, tamano = 208 })`.
- Fragmento obligatorio: `encode(texto, { ecc: "M", border: 0 })`, con la matriz en `data` y `lado = data.length`.
- Un solo `<path>` con un segmento `M{x} {y}h1v1h-1z` por cada módulo oscuro.
- `viewBox={`-4 -4 ${lado + 8} ${lado + 8}`}`: zona de silencio de 4 módulos, como pide el estándar.
- `<rect>` blanco de fondo, `fill="#000"`, `shapeRendering="crispEdges"`, `role="img"`, `aria-label={etiqueta}`, `width` y `height` iguales a `tamano`.
- `style={{ forcedColorAdjust: "none" }}`, para que el contraste forzado de Windows no lo vuelva ilegible.
- Usar `useMemo` sobre `texto`.
- El texto no va en ningún atributo, `title` ni `data-*`.
- Antes de programar, revisar en `app/node_modules/uqr/dist/index.d.ts` que `encode` acepte `ecc` y `border`. Si `border` no existe, igual pasar `border: 0` y que el test, que usa la misma llamada, siga siendo coherente.

**Test `app/tests/unit/codigoQr.test.js`**

```js
// @vitest-environment jsdom
// app/tests/unit/codigoQr.test.js — aceptación mfa-totp T2; no modificar sin el arquitecto.
import { describe, it, expect, afterEach } from "vitest";
import * as React from "react";
import { render, cleanup, screen } from "@testing-library/react";
import { encode } from "uqr";
import { violaciones } from "../helpers/axe.js";

globalThis.React = React;
const { default: CodigoQr } = await import("../../src/components/CodigoQr.jsx");
afterEach(() => cleanup());

const CLAVE = "JBSWY3DPEHPK3PXP";
const URL_OTP = `otpauth://totp/Ferias%20Graneros:ana%40muni.cl?secret=${CLAVE}&issuer=Ferias%20Graneros&algorithm=SHA1&digits=6`;
const montar = () => render(React.createElement(CodigoQr, { texto: URL_OTP, etiqueta: "Código QR para la app autenticadora" }));

describe("CodigoQr", () => {
  it("dibuja un SVG accesible con la matriz de uqr y zona de silencio de 4 módulos", async () => {
    const { container } = montar();
    const img = screen.getByRole("img", { name: "Código QR para la app autenticadora" });
    expect(img.tagName.toLowerCase()).toBe("svg");
    const { data } = encode(URL_OTP, { ecc: "M", border: 0 });
    expect(img.getAttribute("viewBox")).toBe(`-4 -4 ${data.length + 8} ${data.length + 8}`);
    const d = img.querySelector("path").getAttribute("d");
    expect((d.match(/M/g) || []).length).toBe(data.flat().filter(Boolean).length);
    expect(await violaciones(container)).toEqual([]);
  });

  it("no deja la clave en el marcado del SVG", () => {
    const { container } = montar();
    expect(container.innerHTML).not.toContain(CLAVE);
  });
});
```

**Verificación**

```bash
cd app && npx vitest run tests/unit/codigoQr.test.js \
  && npm ls uqr \
  && node -e "const p=require('./node_modules/uqr/package.json');if(p.dependencies&&Object.keys(p.dependencies).length)process.exit(1);console.log(p.version,p.license)" \
  && npm audit signatures
```

Salida esperada: test en verde, `uqr@0.1.3`, `0.1.3 MIT`, firmas verificadas.

**Criterios de aceptación**
- Versión exacta, sin `^`.
- Ninguna dependencia transitiva nueva.
- Sin `innerHTML`.

## Tarea 3 — Inscripción: elegir método, flujo TOTP y factor de respaldo

**Archivos**
- `app/src/components/EnrolamientoMfa.jsx`: pasa a orquestar los pasos.
- `app/src/components/EnrolamientoSms.jsx`: nuevo. Es el cuerpo actual de `EnrolamientoMfa.jsx:31-219` movido tal cual, más un botón «Volver».
- `app/src/components/EnrolamientoTotp.jsx`: nuevo.
- `app/tests/unit/enrolamientoTotp.test.js`: nuevo.
- `app/tests/unit/enrolamientoMfa.test.js`: actualizado. Abajo va el archivo completo; lo actualiza el arquitecto.

**Contrato de `EnrolamientoMfa({ user, auth, onInscrito, onCancelar })`**

Se conservan el `h2` «Inscribe tu segundo factor» y el botón «Cancelar y salir». Los pasos son `elegir → totp | sms → listo`.

1. **elegir.** `<fieldset>` con `<legend>` «¿Cómo quieres recibir tus códigos?» y dos radios:
   - «App autenticadora (recomendado)», con la ayuda «Google Authenticator, Microsoft Authenticator u otra app compatible. Funciona sin señal.» Viene marcada por defecto.
   - «SMS (mensaje de texto al celular)».
   - Se ocultan los tipos que ya están inscritos, según `tiposFactorInscritos(user)` (calculado en el inicializador de `useState`).
   - Botón «Continuar».
2. **totp.** `<EnrolamientoTotp user onInscrito={() => marcar("totp")} onVolver>`.
3. **sms.** `<EnrolamientoSms user auth onInscrito={() => marcar("phone")} onVolver>`. Conserva todos los textos y comportamientos actuales.
4. **listo.**
   - `h3` «Segundo factor inscrito» con `tabIndex={-1}` y foco al llegar.
   - Si falta un tipo: botón «Agregar SMS como respaldo» o «Agregar app autenticadora como respaldo», que lleva directo a ese paso.
   - Botón «Terminar», que llama a `onInscrito()`. **`onInscrito` ya no se llama al inscribir, sino al terminar.**
5. **Volver** desde totp o sms lleva a `inscritos.size ? "listo" : "elegir"`.
6. Al cambiar de paso, el foco va al `h3` del paso nuevo (WCAG 2.4.3).
7. Hay **una sola** región `role="alert"` y **una sola** `role="status"` por paso montado: las tiene cada subcomponente, no el orquestador.

**Contrato de `EnrolamientoTotp({ user, onInscrito, onVolver })`**
- Al montar llama una sola vez a `generarSecretoTotp(user)` (con una ref como candado). `secreto` vive **solo** en `useState` y se borra con `setSecreto(null)` al tener éxito, al volver y al generar uno nuevo.
- Nunca se guarda en storage, en la URL, en `console`, en `data-*`, en `key` ni en `title`.
- Muestra:
  - `h3` «Configura tu app autenticadora», con `tabIndex -1` y foco al montar.
  - Una lista `<ol>` de pasos.
  - `<CodigoQr texto={url} etiqueta="Código QR para la app autenticadora" />`, con `url = urlQrTotp(secreto, user.email)`.
  - «¿No puedes escanear? Escribe esta clave en la app:» y `<code>{agruparClaveTotp(secreto.secretKey)}</code>`.
  - Botón «Copiar clave», que hace `copiarTexto(secreto.secretKey)` sin espacios. Si funciona, la región status dice «Clave copiada al portapapeles.». Si falla, la región alert dice «No se pudo copiar. Selecciona la clave y cópiala a mano.».
  - Enlace `<a href={url}>` «Abrir en la app autenticadora», para cuando está en el mismo teléfono.
- El campo tiene el label «Código de 6 dígitos de la app», `inputMode="numeric"`, `autoComplete="one-time-code"` y **sin `maxLength`**. `onChange` hace `replace(/\D/g, "").slice(0, 6)` para que pegar «123 456» funcione. Lleva `aria-describedby` hacia el error y `aria-invalid`.
- El botón «Activar app autenticadora» se deshabilita solo mientras está ocupado. Si el código es inválido, la alerta dice «Escribe los 6 dígitos que muestra la app.» y no llama a Firebase.
- Errores, pasados por `mensajeErrorTotp(err, "No se pudo activar la app autenticadora.")`:
  - Después de un código rechazado se limpia el campo y vuelve el foco a él.
  - Con `invalid-multi-factor-session` o `missing-multi-factor-session` aparece el botón «Generar una clave nueva».
  - Si falla `generarSecretoTotp`, la alerta muestra el mensaje y aparecen los botones «Reintentar» y «Volver».
- Mientras genera, la región status dice «Generando tu clave…».
- Los botones tienen como mínimo 44×44 px.

**Test `app/tests/unit/enrolamientoTotp.test.js`**

```js
// @vitest-environment jsdom
// app/tests/unit/enrolamientoTotp.test.js — aceptación mfa-totp T3; no modificar sin el arquitecto.
import { describe, it, expect, vi, beforeEach, afterEach } from "vitest";
import * as React from "react";
import { render, cleanup, screen, waitFor } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { violaciones } from "../helpers/axe.js";

globalThis.React = React;

const CLAVE = "JBSWY3DPEHPK3PXP";
const URL_OTP = `otpauth://totp/Ferias%20Graneros:ana%40muni.cl?secret=${CLAVE}&issuer=Ferias%20Graneros&algorithm=SHA1&digits=6`;

const mfa = vi.hoisted(() => ({
  generarSecretoTotp: vi.fn(),
  completarEnrolamientoTotp: vi.fn(),
  tiposFactorInscritos: vi.fn(),
  crearRecaptchaMfa: vi.fn(),
  enviarCodigoEnrolamientoSms: vi.fn(),
  completarEnrolamientoSms: vi.fn(),
}));
vi.mock("../../src/lib/mfa.js", async (original) => ({ ...(await original()), ...mfa }));
const portapapeles = vi.hoisted(() => ({ copiarTexto: vi.fn() }));
vi.mock("../../src/lib/portapapeles.js", () => portapapeles);

const { default: EnrolamientoMfa } = await import("../../src/components/EnrolamientoMfa.jsx");

const secretoFalso = () => ({
  secretKey: CLAVE, codeLength: 6, codeIntervalSeconds: 30,
  generateQrCodeUrl: vi.fn((cuenta, emisor) => `otpauth://totp/${emisor}:${cuenta}?secret=${CLAVE}&issuer=${emisor}&algorithm=SHA1&digits=6`),
});
const montar = (props = {}) => render(React.createElement(EnrolamientoMfa, {
  user: { uid: "u1", email: "ana@muni.cl" }, auth: {}, onInscrito: vi.fn(), onCancelar: vi.fn(), ...props,
}));
const continuarConApp = async () => {
  await userEvent.click(screen.getByRole("button", { name: "Continuar" }));
  return screen.findByLabelText("Código de 6 dígitos de la app");
};
const activar = () => userEvent.click(screen.getByRole("button", { name: "Activar app autenticadora" }));

beforeEach(() => {
  for (const f of [...Object.values(mfa), ...Object.values(portapapeles)]) f.mockReset();
  mfa.tiposFactorInscritos.mockReturnValue(new Set());
  mfa.crearRecaptchaMfa.mockReturnValue({ clear: vi.fn() });
  mfa.generarSecretoTotp.mockImplementation(async () => secretoFalso());
  portapapeles.copiarTexto.mockResolvedValue(undefined);
  localStorage.clear();
  sessionStorage.clear();
});
afterEach(() => cleanup());

describe("Elección del método", () => {
  it("ofrece la app autenticadora (recomendado) por defecto y SMS como alternativa", () => {
    montar();
    expect(screen.getByRole("group", { name: /Cómo quieres recibir tus códigos/ })).toBeTruthy();
    expect(screen.getByLabelText(/App autenticadora \(recomendado\)/).checked).toBe(true);
    expect(screen.getByLabelText(/^SMS/).checked).toBe(false);
  });

  it("si ya tiene app autenticadora inscrita, solo ofrece SMS", () => {
    mfa.tiposFactorInscritos.mockReturnValue(new Set(["totp"]));
    montar();
    expect(screen.queryByLabelText(/App autenticadora/)).toBeNull();
    expect(screen.getByLabelText(/^SMS/).checked).toBe(true);
  });
});

describe("Inscripción con app autenticadora", () => {
  it("muestra QR, clave en texto y enlace otpauth codificado, sin violaciones de axe", async () => {
    const s = secretoFalso();
    mfa.generarSecretoTotp.mockResolvedValue(s);
    const { container } = montar();
    expect(await violaciones(container)).toEqual([]);
    await continuarConApp();
    expect(mfa.generarSecretoTotp).toHaveBeenCalledTimes(1);
    expect(s.generateQrCodeUrl).toHaveBeenCalledWith("ana%40muni.cl", "Ferias%20Graneros");
    expect(screen.getByRole("img", { name: "Código QR para la app autenticadora" })).toBeTruthy();
    expect(screen.getByText("JBSW Y3DP EHPK 3PXP")).toBeTruthy();
    expect(screen.getByRole("link", { name: /Abrir en la app autenticadora/ }).getAttribute("href")).toBe(URL_OTP);
    expect(await violaciones(container)).toEqual([]);
  });

  it("el campo es numérico, de un solo uso, acepta pegar con espacio y el foco va al título del paso", async () => {
    montar();
    const campo = await continuarConApp();
    await waitFor(() => expect(document.activeElement).toBe(screen.getByRole("heading", { name: "Configura tu app autenticadora" })));
    expect(campo.getAttribute("inputmode")).toBe("numeric");
    expect(campo.getAttribute("autocomplete")).toBe("one-time-code");
    await userEvent.type(campo, "123 456");
    expect(campo.value).toBe("123456");
  });

  it("un código incompleto muestra el error en role=alert y no llama a Firebase", async () => {
    montar();
    const campo = await continuarConApp();
    await userEvent.type(campo, "123");
    await activar();
    expect(screen.getByRole("alert").textContent).toMatch(/6 dígitos/);
    expect(campo.getAttribute("aria-invalid")).toBe("true");
    expect(mfa.completarEnrolamientoTotp).not.toHaveBeenCalled();
  });

  it("inscribe con el secreto en memoria, lo descarta y ofrece SMS como respaldo", async () => {
    const s = secretoFalso();
    mfa.generarSecretoTotp.mockResolvedValue(s);
    mfa.completarEnrolamientoTotp.mockResolvedValue(undefined);
    const onInscrito = vi.fn();
    montar({ onInscrito });
    await userEvent.type(await continuarConApp(), "123456");
    await activar();
    const titulo = await screen.findByRole("heading", { name: "Segundo factor inscrito" });
    await waitFor(() => expect(document.activeElement).toBe(titulo));
    expect(mfa.completarEnrolamientoTotp).toHaveBeenCalledWith({ user: expect.objectContaining({ uid: "u1" }), secreto: s, codigo: "123456" });
    expect(screen.queryByText("JBSW Y3DP EHPK 3PXP")).toBeNull();
    expect(onInscrito).not.toHaveBeenCalled();
    await userEvent.click(screen.getByRole("button", { name: "Agregar SMS como respaldo" }));
    expect(await screen.findByLabelText(/Teléfono móvil/)).toBeTruthy();
  });

  it("Terminar avisa al guard", async () => {
    mfa.completarEnrolamientoTotp.mockResolvedValue(undefined);
    const onInscrito = vi.fn();
    montar({ onInscrito });
    await userEvent.type(await continuarConApp(), "123456");
    await activar();
    await userEvent.click(await screen.findByRole("button", { name: "Terminar" }));
    expect(onInscrito).toHaveBeenCalledTimes(1);
  });

  it("un código rechazado muestra un mensaje claro, conserva la clave y devuelve el foco al campo", async () => {
    mfa.completarEnrolamientoTotp.mockRejectedValue({ code: "auth/invalid-verification-code", message: "detalle interno" });
    montar();
    const campo = await continuarConApp();
    await userEvent.type(campo, "123456");
    await activar();
    await waitFor(() => expect(screen.getByRole("alert").textContent).toMatch(/no es correcto/));
    expect(screen.getByRole("alert").textContent).not.toContain("detalle interno");
    expect(screen.getByText("JBSW Y3DP EHPK 3PXP")).toBeTruthy();
    expect(campo.value).toBe("");
    await waitFor(() => expect(document.activeElement).toBe(campo));
  });

  it("una clave vencida ofrece generar una nueva", async () => {
    mfa.completarEnrolamientoTotp.mockRejectedValue({ code: "auth/invalid-multi-factor-session" });
    montar();
    await userEvent.type(await continuarConApp(), "123456");
    await activar();
    await waitFor(() => expect(screen.getByRole("alert").textContent).toMatch(/clave nueva/));
    await userEvent.click(screen.getByRole("button", { name: "Generar una clave nueva" }));
    await waitFor(() => expect(mfa.generarSecretoTotp).toHaveBeenCalledTimes(2));
  });

  it("si TOTP no está habilitado, lo avisa y permite volver a elegir SMS", async () => {
    mfa.generarSecretoTotp.mockRejectedValue({ code: "auth/operation-not-allowed", message: "OPERATION_NOT_ALLOWED" });
    montar();
    await userEvent.click(screen.getByRole("button", { name: "Continuar" }));
    await waitFor(() => expect(screen.getByRole("alert").textContent).toMatch(/app autenticadora.*no está habilitada/i));
    expect(screen.getByRole("alert").textContent).not.toContain("OPERATION_NOT_ALLOWED");
    await userEvent.click(screen.getByRole("button", { name: "Volver" }));
    expect(screen.getByLabelText(/^SMS/)).toBeTruthy();
  });

  it("Copiar clave copia la clave sin espacios y lo anuncia", async () => {
    montar();
    await continuarConApp();
    await userEvent.click(screen.getByRole("button", { name: "Copiar clave" }));
    expect(portapapeles.copiarTexto).toHaveBeenCalledWith(CLAVE);
    await waitFor(() => expect(screen.getByRole("status").textContent).toMatch(/Clave copiada/));
  });

  it("si no se puede copiar, pide copiarla a mano", async () => {
    portapapeles.copiarTexto.mockRejectedValue(new Error("portapapeles-no-disponible"));
    montar();
    await continuarConApp();
    await userEvent.click(screen.getByRole("button", { name: "Copiar clave" }));
    await waitFor(() => expect(screen.getByRole("alert").textContent).toMatch(/cópiala a mano/));
  });

  it("nunca escribe la clave ni el código en la consola ni en el almacenamiento", async () => {
    const espias = ["log", "info", "warn", "error", "debug"].map((m) => vi.spyOn(console, m).mockImplementation(() => {}));
    mfa.completarEnrolamientoTotp
      .mockRejectedValueOnce({ code: "auth/invalid-verification-code" })
      .mockResolvedValueOnce(undefined);
    montar();
    const campo = await continuarConApp();
    await userEvent.type(campo, "111111");
    await activar();
    await waitFor(() => expect(screen.getByRole("alert").textContent).toMatch(/no es correcto/));
    await userEvent.type(campo, "222222");
    await activar();
    await screen.findByRole("heading", { name: "Segundo factor inscrito" });
    const texto = espias.flatMap((e) => e.mock.calls.flat()).map((x) => {
      try { return typeof x === "string" ? x : JSON.stringify(x); } catch { return String(x); }
    }).join("\n");
    for (const secreto of [CLAVE, "111111", "222222"]) expect(texto).not.toContain(secreto);
    const almacen = JSON.stringify({ ...localStorage }) + JSON.stringify({ ...sessionStorage });
    expect(almacen).not.toContain(CLAVE);
    espias.forEach((e) => e.mockRestore());
  });
});
```

**Test actualizado `app/tests/unit/enrolamientoMfa.test.js`** (archivo completo; el arquitecto lo actualiza para el paso de elección)

```js
// @vitest-environment jsdom
// app/tests/unit/enrolamientoMfa.test.js — aceptación vp-auth-exchange T4 + mfa-totp T3; no modificar sin el arquitecto.
import { describe, it, expect, vi, beforeEach, afterEach } from "vitest";
import * as React from "react";
import { readFileSync } from "node:fs";
import { fileURLToPath } from "node:url";
import path from "node:path";
import { render, cleanup, screen, waitFor } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { violaciones } from "../helpers/axe.js";

globalThis.React = React;

const mfa = vi.hoisted(() => ({
  crearRecaptchaMfa: vi.fn(),
  enviarCodigoEnrolamientoSms: vi.fn(),
  completarEnrolamientoSms: vi.fn(),
  tiposFactorInscritos: vi.fn(),
  generarSecretoTotp: vi.fn(),
}));
vi.mock("../../src/lib/mfa.js", async (original) => ({ ...(await original()), ...mfa }));

const { default: EnrolamientoMfa } = await import("../../src/components/EnrolamientoMfa.jsx");

const montar = (props = {}) => render(React.createElement(EnrolamientoMfa, {
  user: { uid: "u1" }, auth: {}, onInscrito: vi.fn(), onCancelar: vi.fn(), ...props,
}));
const elegirSms = async () => {
  await userEvent.click(screen.getByLabelText(/^SMS/));
  await userEvent.click(screen.getByRole("button", { name: "Continuar" }));
};
const telefono = () => screen.getByLabelText(/Teléfono móvil/);

beforeEach(() => {
  for (const f of Object.values(mfa)) f.mockReset();
  mfa.crearRecaptchaMfa.mockReturnValue({ clear: vi.fn() });
  mfa.tiposFactorInscritos.mockReturnValue(new Set());
  mfa.generarSecretoTotp.mockReturnValue(new Promise(() => {}));
});
afterEach(() => cleanup());

describe("EnrolamientoMfa por SMS", () => {
  it("sin violaciones de axe en ambos pasos", async () => {
    mfa.enviarCodigoEnrolamientoSms.mockResolvedValue("verif");
    const { container } = montar();
    await elegirSms();
    expect(await violaciones(container)).toEqual([]);
    await userEvent.type(telefono(), "912345678");
    await userEvent.click(screen.getByRole("button", { name: "Enviar código" }));
    await screen.findByLabelText(/Código recibido por SMS/);
    expect(await violaciones(container)).toEqual([]);
  });

  it("un teléfono inválido muestra el error en texto y no llama a Firebase", async () => {
    montar();
    await elegirSms();
    await userEvent.type(telefono(), "12345");
    await userEvent.click(screen.getByRole("button", { name: "Enviar código" }));
    expect(screen.getByRole("alert").textContent).toMatch(/\+56 9/);
    expect(telefono().getAttribute("aria-invalid")).toBe("true");
    expect(mfa.enviarCodigoEnrolamientoSms).not.toHaveBeenCalled();
  });

  it("envía el código al número normalizado, anuncia el envío y lleva el foco al código", async () => {
    mfa.enviarCodigoEnrolamientoSms.mockResolvedValue("verif");
    montar();
    await elegirSms();
    await userEvent.type(telefono(), "+56 9 1234 5678");
    await userEvent.click(screen.getByRole("button", { name: "Enviar código" }));
    const codigo = await screen.findByLabelText(/Código recibido por SMS/);
    expect(mfa.enviarCodigoEnrolamientoSms).toHaveBeenCalledWith(expect.objectContaining({ telefono: "+56912345678", user: { uid: "u1" } }));
    expect(mfa.crearRecaptchaMfa).toHaveBeenCalledWith({}, expect.any(String));
    expect(screen.getByRole("status").textContent).toMatch(/5678/);
    await waitFor(() => expect(document.activeElement).toBe(codigo));
  });

  it("inscribe el factor, ofrece la app como respaldo y avisa al guard al terminar", async () => {
    mfa.enviarCodigoEnrolamientoSms.mockResolvedValue("verif");
    mfa.completarEnrolamientoSms.mockResolvedValue(undefined);
    const onInscrito = vi.fn();
    montar({ onInscrito });
    await elegirSms();
    await userEvent.type(telefono(), "912345678");
    await userEvent.click(screen.getByRole("button", { name: "Enviar código" }));
    await userEvent.type(await screen.findByLabelText(/Código recibido por SMS/), "123456");
    await userEvent.click(screen.getByRole("button", { name: "Inscribir segundo factor" }));
    await screen.findByRole("heading", { name: "Segundo factor inscrito" });
    expect(mfa.completarEnrolamientoSms).toHaveBeenCalledWith({ user: { uid: "u1" }, verificationId: "verif", codigo: "123456" });
    expect(screen.getByRole("button", { name: "Agregar app autenticadora como respaldo" })).toBeTruthy();
    expect(onInscrito).not.toHaveBeenCalled();
    await userEvent.click(screen.getByRole("button", { name: "Terminar" }));
    expect(onInscrito).toHaveBeenCalledTimes(1);
  });

  it("un error de Firebase se muestra traducido y libera el reCAPTCHA", async () => {
    const clear = vi.fn();
    mfa.crearRecaptchaMfa.mockReturnValue({ clear });
    mfa.enviarCodigoEnrolamientoSms.mockRejectedValue({ code: "auth/unverified-email", message: "detalle interno" });
    montar();
    await elegirSms();
    await userEvent.type(telefono(), "912345678");
    await userEvent.click(screen.getByRole("button", { name: "Enviar código" }));
    await waitFor(() => expect(screen.getByRole("alert").textContent).toMatch(/correo/i));
    expect(screen.getByRole("alert").textContent).not.toContain("detalle interno");
    expect(clear).toHaveBeenCalled();
  });

  it("Cancelar y salir llama a onCancelar", async () => {
    const onCancelar = vi.fn();
    montar({ onCancelar });
    await userEvent.click(screen.getByRole("button", { name: "Cancelar y salir" }));
    expect(onCancelar).toHaveBeenCalledTimes(1);
  });
});

describe("CSP del panel y reCAPTCHA del segundo factor", () => {
  it("las rutas del panel permiten los orígenes que usa el reCAPTCHA de Firebase Auth", () => {
    const raizApp = path.resolve(fileURLToPath(import.meta.url), "..", "..", "..");
    const f = JSON.parse(readFileSync(path.join(raizApp, "firebase.json"), "utf8"));
    for (const fuente of ["/!(inscripcion)/**", "/"]) {
      const bloque = f.hosting.headers
        .filter((h) => h.source === fuente)
        .find((h) => h.headers.some((x) => x.key === "Content-Security-Policy"));
      const csp = bloque.headers.find((x) => x.key === "Content-Security-Policy").value;
      expect(csp).toMatch(/script-src[^;]*https:\/\/www\.google\.com\/recaptcha\//);
      expect(csp).toMatch(/script-src[^;]*https:\/\/www\.gstatic\.com\/recaptcha\//);
      expect(csp).toMatch(/frame-src[^;]*https:\/\/www\.google\.com\/recaptcha\//);
      expect(csp).toMatch(/connect-src[^;]*https:\/\/identitytoolkit\.googleapis\.com/);
    }
  });
});
```

**Verificación**

```bash
cd app && npx vitest run tests/unit/enrolamientoTotp.test.js tests/unit/enrolamientoMfa.test.js tests/unit/authGuardApiAuth.test.js
```

Salida esperada: los 3 en verde. `authGuardApiAuth` sigue viendo el heading /segundo factor/ con el `mfa.js` real, gracias a que `tiposFactorInscritos` tolera usuarios falsos.

**Criterios de aceptación**
- El secreto solo existe en el estado de `EnrolamientoTotp`.
- `EnrolamientoSms` conserva todos los textos actuales.
- Pasa axe sin violaciones.

## Tarea 4 — Desafío del login con varios factores (`DesafioMfa`) y formularios no anidados

**Archivos**
- `app/src/components/DesafioMfa.jsx`: nuevo.
- `app/src/components/AuthGuard.jsx`, componente `Login`:
  - Quitar los estados `mfaHint`, `mfaCode`, `mfaVerificationId`, `mfaSending`, `mfaError` y `recaptchaRef` (`:65-70`, `:77`).
  - Quitar los handlers `:127-163` y el panel `:306-329`.
  - En `:110-117`, quedarse solo con `setMfaResolver(result.mfaResolver)`.
  - Cuando hay `mfaResolver`, renderizar `<DesafioMfa>` **en lugar del** `<form onSubmit={handleSubmit}>` (dentro de la misma tarjeta, con logo y título), nunca dentro de él.
  - `onResuelto` deja `mfaResolver` en null; desde ahí sigue `useAuth` con `onAuthStateChanged`.
  - `onCancelar` deja `mfaResolver` en null, limpia `error` y devuelve el foco al campo de correo.
- `app/tests/unit/desafioMfa.test.js`: nuevo.
- `app/tests/unit/authGuardApiAuth.test.js`: **agregar** al final el `describe` de abajo. Los tests existentes no cambian.

**Contrato de `DesafioMfa({ auth, resolver, onResuelto, onCancelar })`**
- `pistas = pistasMfaSoportadas(resolver)` y `elegida` empieza en `pistas[0]`, así que TOTP va primero.
- Si `pistas.length === 0`: la región alert dice «Tu segundo factor no es compatible con este inicio de sesión. Avisa a soporte.» y hay un botón «Volver».
- Si `pistas.length > 1`: `<fieldset>` con `<legend>` «Elige cómo verificar tu identidad» y un radio por pista con el label `etiquetaPistaMfa(hint)`. Al cambiar de pista se limpian el código, el `verificationId` y el error, y se libera el reCAPTCHA.
- **TOTP**:
  - Campo con el label exacto «Código de 6 dígitos de tu app autenticadora», `inputMode="numeric"`, `autoComplete="one-time-code"`, solo dígitos con `slice(0, 6)` y foco al elegirlo o al montar.
  - Botón submit «Verificar».
  - Llama a `resolverDesafioMfa(resolver, crearAsercionTotpMfa(hint, codigo))`.
  - Los errores pasan por `mensajeErrorTotp(err, "No se pudo verificar el código.")`. Después de un error se limpia el campo y vuelve el foco a él.
  - No crea reCAPTCHA.
- **SMS**:
  - Botón «Enviar código SMS» con `crearRecaptchaMfa(auth, recaptchaId)` y `enviarCodigoSmsMfa(auth, resolver, hint, verificador)`.
  - Luego aparece el campo con el label exacto «Código SMS» y el botón «Verificar», que usa `crearAsercionSmsMfa(verificationId, codigo)`.
  - La región status dice «Código enviado al teléfono {hint.phoneNumber}».
  - Los errores pasan por `mensajeErrorMfa`.
- Si el código no son 6 dígitos, la alerta dice «Escribe los 6 dígitos del código.» y no llama a Firebase.
- Un solo `role="alert"` siempre montado, un solo `role="status"` siempre montado y un botón «Volver» que llama a `onCancelar`.
- Hay un `<form>` propio por factor. Nunca hay formularios anidados.
- Al desmontar se libera el reCAPTCHA. No hay `console.*`.

**Test `app/tests/unit/desafioMfa.test.js`**

```js
// @vitest-environment jsdom
// app/tests/unit/desafioMfa.test.js — aceptación mfa-totp T4; no modificar sin el arquitecto.
import { describe, it, expect, vi, beforeEach, afterEach } from "vitest";
import * as React from "react";
import { render, cleanup, screen, waitFor } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { violaciones } from "../helpers/axe.js";

globalThis.React = React;

const mfa = vi.hoisted(() => ({
  crearRecaptchaMfa: vi.fn(),
  enviarCodigoSmsMfa: vi.fn(),
  crearAsercionSmsMfa: vi.fn(() => "asercion-sms"),
  crearAsercionTotpMfa: vi.fn(() => "asercion-totp"),
  resolverDesafioMfa: vi.fn(),
}));
vi.mock("../../src/lib/mfa.js", async (original) => ({ ...(await original()), ...mfa }));

const { default: DesafioMfa } = await import("../../src/components/DesafioMfa.jsx");

const TOTP = { factorId: "totp", uid: "e-totp", displayName: "App autenticadora" };
const SMS = { factorId: "phone", uid: "e-sms", phoneNumber: "+56•••••5678" };
const montar = (hints, props = {}) => {
  const resolver = { session: "s", hints };
  const onResuelto = vi.fn();
  const onCancelar = vi.fn();
  const r = render(React.createElement(DesafioMfa, { auth: {}, resolver, onResuelto, onCancelar, ...props }));
  return { ...r, resolver, onResuelto, onCancelar };
};
const campoTotp = () => screen.getByLabelText("Código de 6 dígitos de tu app autenticadora");

beforeEach(() => {
  for (const f of Object.values(mfa)) f.mockReset();
  mfa.crearRecaptchaMfa.mockReturnValue({ clear: vi.fn() });
  mfa.crearAsercionSmsMfa.mockReturnValue("asercion-sms");
  mfa.crearAsercionTotpMfa.mockReturnValue("asercion-totp");
  mfa.enviarCodigoSmsMfa.mockResolvedValue("verif");
  mfa.resolverDesafioMfa.mockResolvedValue("credencial");
});
afterEach(() => cleanup());

describe("DesafioMfa", () => {
  it("con solo app autenticadora pide el código, enfoca el campo y resuelve sin reCAPTCHA", async () => {
    const { resolver, onResuelto, container } = montar([TOTP]);
    expect(screen.queryByRole("group")).toBeNull();
    await waitFor(() => expect(document.activeElement).toBe(campoTotp()));
    expect(campoTotp().getAttribute("inputmode")).toBe("numeric");
    expect(campoTotp().getAttribute("autocomplete")).toBe("one-time-code");
    expect(await violaciones(container)).toEqual([]);
    await userEvent.type(campoTotp(), "123 456");
    await userEvent.click(screen.getByRole("button", { name: "Verificar" }));
    await waitFor(() => expect(onResuelto).toHaveBeenCalledTimes(1));
    expect(mfa.crearAsercionTotpMfa).toHaveBeenCalledWith(TOTP, "123456");
    expect(mfa.resolverDesafioMfa).toHaveBeenCalledWith(resolver, "asercion-totp");
    expect(mfa.crearRecaptchaMfa).not.toHaveBeenCalled();
  });

  it("con dos factores deja elegir, con la app primero aunque el SDK la liste después", async () => {
    const { resolver, onResuelto, container } = montar([SMS, TOTP]);
    expect(screen.getByRole("group", { name: "Elige cómo verificar tu identidad" })).toBeTruthy();
    expect(screen.getByLabelText(/^App autenticadora/).checked).toBe(true);
    expect(await violaciones(container)).toEqual([]);
    await userEvent.click(screen.getByLabelText("SMS al +56•••••5678"));
    expect(screen.queryByLabelText("Código de 6 dígitos de tu app autenticadora")).toBeNull();
    await userEvent.click(screen.getByRole("button", { name: "Enviar código SMS" }));
    const campo = await screen.findByLabelText("Código SMS");
    expect(mfa.enviarCodigoSmsMfa).toHaveBeenCalledWith({}, resolver, SMS, expect.anything());
    expect(screen.getByRole("status").textContent).toMatch(/5678/);
    expect(await violaciones(container)).toEqual([]);
    await userEvent.type(campo, "654321");
    await userEvent.click(screen.getByRole("button", { name: "Verificar" }));
    await waitFor(() => expect(onResuelto).toHaveBeenCalledTimes(1));
    expect(mfa.crearAsercionSmsMfa).toHaveBeenCalledWith("verif", "654321");
  });

  it("un código de la app rechazado muestra el error en español y devuelve el foco", async () => {
    mfa.resolverDesafioMfa.mockRejectedValue({ code: "auth/invalid-verification-code", message: "detalle interno" });
    montar([TOTP]);
    await userEvent.type(campoTotp(), "123456");
    await userEvent.click(screen.getByRole("button", { name: "Verificar" }));
    await waitFor(() => expect(screen.getByRole("alert").textContent).toMatch(/no es correcto/));
    expect(screen.getByRole("alert").textContent).not.toContain("detalle interno");
    expect(campoTotp().value).toBe("");
    expect(campoTotp().getAttribute("aria-invalid")).toBe("true");
    await waitFor(() => expect(document.activeElement).toBe(campoTotp()));
  });

  it("un código incompleto no llega a Firebase", async () => {
    montar([TOTP]);
    await userEvent.type(campoTotp(), "12");
    await userEvent.click(screen.getByRole("button", { name: "Verificar" }));
    expect(screen.getByRole("alert").textContent).toMatch(/6 dígitos/);
    expect(mfa.resolverDesafioMfa).not.toHaveBeenCalled();
  });

  it("demasiados intentos se explica", async () => {
    mfa.resolverDesafioMfa.mockRejectedValue({ code: "auth/too-many-requests" });
    montar([TOTP]);
    await userEvent.type(campoTotp(), "123456");
    await userEvent.click(screen.getByRole("button", { name: "Verificar" }));
    await waitFor(() => expect(screen.getByRole("alert").textContent).toMatch(/intentos/));
  });

  it("al cambiar de factor se limpia el código y el error", async () => {
    mfa.resolverDesafioMfa.mockRejectedValue({ code: "auth/invalid-verification-code" });
    montar([TOTP, SMS]);
    await userEvent.type(campoTotp(), "123456");
    await userEvent.click(screen.getByRole("button", { name: "Verificar" }));
    await waitFor(() => expect(screen.getByRole("alert").textContent).toMatch(/no es correcto/));
    await userEvent.click(screen.getByLabelText("SMS al +56•••••5678"));
    expect(screen.getByRole("alert").textContent).toBe("");
    await userEvent.click(screen.getByLabelText(/^App autenticadora/));
    expect(campoTotp().value).toBe("");
  });

  it("un factor no soportado se avisa y Volver cancela", async () => {
    const { onCancelar } = montar([{ factorId: "webauthn", uid: "x" }]);
    expect(screen.getByRole("alert").textContent).toMatch(/no es compatible/);
    await userEvent.click(screen.getByRole("button", { name: "Volver" }));
    expect(onCancelar).toHaveBeenCalledTimes(1);
  });

  it("no hay formularios anidados", () => {
    const { container } = montar([TOTP, SMS]);
    expect(container.querySelector("form form")).toBeNull();
  });
});
```

**Bloque agregado al final de `app/tests/unit/authGuardApiAuth.test.js`**

```js
describe("Login: elección de factor y formularios no anidados (mfa-totp T4)", () => {
  it("con app autenticadora y SMS deja elegir, no anida formularios y Volver regresa al correo", async () => {
    const signIn = vi.fn().mockResolvedValue({
      success: false, error: "Se requiere un segundo factor de autenticación.", mfaRequired: true,
      mfaResolver: { session: "s", hints: [
        { factorId: "phone", uid: "e-sms", phoneNumber: "+56•••••5678" },
        { factorId: "totp", uid: "e-totp", displayName: "App autenticadora" },
      ] },
    });
    estadoAuth.valor = base({ user: null, signIn });
    const { container } = render(React.createElement(Login));
    await userEvent.type(screen.getByLabelText("Correo Electrónico", { selector: "input" }), "a@b.cl");
    await userEvent.type(screen.getByLabelText("Contraseña", { selector: "input" }), "clave-prueba");
    await userEvent.click(screen.getByRole("button", { name: /Iniciar Sesión/ }));
    expect(await screen.findByRole("group", { name: /Elige cómo verificar/ })).toBeTruthy();
    expect(screen.getByLabelText(/^App autenticadora/).checked).toBe(true);
    expect(screen.getByLabelText("Código de 6 dígitos de tu app autenticadora")).toBeTruthy();
    expect(container.querySelector("form form")).toBeNull();
    expect(await violaciones(container)).toEqual([]);
    await userEvent.click(screen.getByRole("button", { name: "Volver" }));
    const correo = await screen.findByLabelText("Correo Electrónico", { selector: "input" });
    await waitFor(() => expect(document.activeElement).toBe(correo));
  });
});
```

**Verificación**

```bash
cd app && npx vitest run tests/unit/desafioMfa.test.js tests/unit/authGuardApiAuth.test.js
```

Salida esperada: los dos en verde, incluido el test SMS existente «el código SMS tiene etiqueta…», que no se modifica.

**Criterios de aceptación**
- `Login` ya no tiene estados ni handlers de SMS.
- No hay `form form`.
- Elige TOTP por defecto cuando existe.

## Tarea 5 — Textos, documentación y verificación final

**Archivos y cambios exactos**
- `app/src/hooks/useAuth.js:59`: «Tu cuenta operativa debe inscribir un segundo factor (app autenticadora o SMS) antes de continuar.»
- `app/src/components/AuthGuard.jsx:550`: «Segundo factor inscrito. Inicia sesión de nuevo y verifica con tu app autenticadora o el código SMS.»
- `app/src/lib/apiAuth.js:28`: «Tu cuenta necesita verificar el segundo factor. Inicia sesión de nuevo para continuar.»
- `app/.env.example:22`: «… un segundo factor (app autenticadora o SMS).»
- `app/src/components/EnrolamientoMfa.jsx:2`: el comentario de cabecera pasa a describir los dos métodos.
- `docs/MFA.md`: agregar una sección «App autenticadora (TOTP)» con:
  - La API real: `generateSecret`, `assertionForEnrollment` y `assertionForSignIn`; `getTotpSecret` no existe.
  - El emisor «Ferias Graneros» y la codificación de los argumentos de `generateQrCodeUrl`.
  - La política: el secreto solo vive en memoria y nunca va a logs.
  - La habilitación por REST que hace el coordinador, conservando SMS:
    `PATCH https://identitytoolkit.googleapis.com/admin/v2/projects/PROJECT_ID/config?updateMask=mfa` con `{"mfa":{"state":"ENABLED","enabledProviders":["PHONE_SMS"],"providerConfigs":[{"state":"ENABLED","totpProviderConfig":{"adjacentIntervals":5}}]}}`.
    Antes del PATCH hay que hacer un `GET` de la config y conservar `enabledProviders` y las regiones SMS actuales (`smsRegionConfig` es otro campo y no se toca con `updateMask=mfa`).
  - La dependencia `uqr@0.1.3`.

**Verificación**

```bash
cd app && npm run test:unit && npm run build \
  && ! git grep -nE "console\.(log|info|warn|error|debug)" -- src/lib/mfa.js src/lib/portapapeles.js src/components/EnrolamientoMfa.jsx src/components/EnrolamientoTotp.jsx src/components/EnrolamientoSms.jsx src/components/DesafioMfa.jsx src/components/CodigoQr.jsx \
  && ! git grep -n "dangerouslySetInnerHTML\|localStorage\|sessionStorage" -- src/components/EnrolamientoTotp.jsx src/components/CodigoQr.jsx src/components/DesafioMfa.jsx \
  && ! git grep -n "segundo factor (SMS)" -- src
```

Salida esperada: todos los tests unitarios en verde, `astro build` sin errores y ninguna coincidencia en los `git grep` negados. Además corren `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` con `verificar.sh … final`.

**Criterios de aceptación**
- Ningún texto de la UI dice que el segundo factor es solo SMS.
- La documentación tiene el comando REST que conserva SMS.

## Fuera de alcance

- Habilitar TOTP en Identity Platform. Lo hace el coordinador por REST, como dice `docs/MFA.md`.
- La API Laravel: ya acepta cualquier `sign_in_second_factor`.
- Una página «Seguridad de la cuenta» en el panel (menú del dashboard) para agregar o quitar factores en cualquier momento a operadores que ya tienen uno. Por ahora el respaldo se ofrece en el paso «listo» de la inscripción. Quitar factores (`unenroll`, que puede provocar `auth/user-token-expired`) queda para un plan aparte.
- Pruebas e2e de TOTP con Playwright: hay que confirmar si el emulador de Auth soporta TOTP; si no, la prueba se hace a mano en staging con una app real.
- Cargar `CodigoQr` o `uqr` de forma diferida (`React.lazy`) para sacarlo de la isla `AuthGuard client:load`. Primero hay que medir el peso con `astro build`.
- Mostrar `enrollmentCompletionDeadline` y una cuenta regresiva del código.
- Cambiar la política de exigencia (`exigirMfaOperadores`, `ROLES_OPERADORES_MFA`) o las regiones SMS.
- Recuperar la cuenta cuando se pierde el teléfono o la app (lo hace soporte con el Admin SDK).

PLAN_LISTO
