# Plan: página «Seguridad de la cuenta» (P1-6)

## Diagnóstico
- `app/src/hooks/useAuth.js:118-124`: la inscripción de MFA solo aparece cuando es obligatoria y falta el factor (`requiereMfaOperador`). No hay pantalla para ver, agregar o quitar factores.
- `app/src/lib/mfa.js:16` (`ROLES_OPERADORES_MFA = ["devs","admin","vendedor"]`), `:90-92` (`exigirMfaOperadores(valor, modoApi)`: `"true"` o modo `sanctum`), `:262-270` (`tiposFactorInscritos`). `mfa.js:176-182` explica por qué las APIs que algunos mocks de `firebase/auth` no definen se leen solo dentro de funciones. Para no romper esos tests, los adaptadores nuevos van en un archivo aparte.
- Componentes que se reutilizan: `EnrolamientoTotp({ user, onInscrito, onVolver })` (`EnrolamientoTotp.jsx:32`; el secreto vive solo en su estado, `:4-7`), `EnrolamientoSms({ user, auth, onInscrito, onVolver })` (`EnrolamientoSms.jsx:26`) y `DesafioMfa({ auth, resolver, onResuelto, onCancelar })` (`DesafioMfa.jsx:34`; llama `resolver.resolveSignIn`, que también sirve para la reautenticación). Los tres usan un estilo oscuro (texto `white`/`slate-300`), así que la página usa la tarjeta oscura de `EnrolamientoMfa.jsx:77-78` para conservar el contraste.
- `app/src/components/AuthGuard.jsx:520-550`: un vendedor fuera de `/dashboard|/gestion-puestos|/presentacion/{feria}` es **redirigido** a su feria, y uno sin ferias ve «Sin Ferias Asignadas». Sin una excepción, la página nueva es inaccesible para vendedores.
- `AuthGuard.jsx:355-358,470-473`: el aviso del Login sale de `sessionNotice`. `:449-457` usa el patrón de suscripción de `apiAuth.js:76-82` (`suscribirAvisosAuthApi`).
- Menús: `Dashboard.jsx:2472-2655` (`contenidoMenu`, `sidebarCollapsed` en `:2043`, «Cerrar Sesión» en `:2642`), `GestionFerias.jsx:~1552-1640` y `GestionPuestos.jsx:3107` (`contenidoMenu`). Entre los tres cubren el punto de entrada de todos los roles.
- APIs del SDK confirmadas en `app/node_modules/firebase/node_modules/@firebase/auth` 1.13.6 (`dist/auth-public.d.ts`):
  - `EmailAuthProvider.credential(email, password)` (`:1062`), `reauthenticateWithCredential(user, credential)` (`:2788`), `getMultiFactorResolver(auth, error)` (`:1339`), `multiFactor(user)` (`:1777`).
  - `MultiFactorUser.enrolledFactors: MultiFactorInfo[]` (`:1942`), `unenroll(option: MultiFactorInfo | string)` (`:2026`; «Recent re-authentication is required»).
  - `MultiFactorInfo { uid, displayName?, enrollmentTime: string, factorId }` (`:1839-1847`), `PhoneMultiFactorInfo.phoneNumber` (`:2657`).
  - Códigos: `auth/requires-recent-login` (`:523`), `auth/user-token-expired` (`:595`), `auth/invalid-credential` (`:546`), `auth/wrong-password` (`:553`), `auth/multi-factor-auth-required` (`:562`), `auth/missing-password` (`:574`).
- Comportamiento real de `unenroll` (`dist/esm/index-4NFEPWkC.js:7386-7406`): después de `withdrawMfa` llama `user.reload()`. `_logoutIfInvalidated` (`:1337-1356`) **cierra la sesión** ante `auth/user-token-expired` antes de relanzar el error. Por eso la página no puede mostrar el aviso por sí misma (AuthGuard la desmonta al pasar a Login) y necesita un aviso de cierre hacia AuthGuard.

## Patrones de diseño (Refactoring Guru)
- ¿Amerita patrón? No: es una pantalla con un flujo de pocos estados y adaptadores finos sobre el SDK, y el aviso de cierre repite la suscripción que ya existe en `apiAuth.js:76-82` sin abstracción nueva.

## Tarea 1: núcleo sin efectos y adaptadores del SDK
Archivos nuevos:
- `app/src/lib/seguridadCuenta.js`. Sin Firebase directo; importa `ROLES_OPERADORES_MFA` de `./mfa.js`.
  - `RUTA_SEGURIDAD_CUENTA = "/seguridad-cuenta/"`
  - `esRutaSeguridadCuenta(path)`: `"/seguridad-cuenta"` o empieza con `"/seguridad-cuenta/"`.
  - `enmascararTelefono(n)`: `"•••• " + últimos 4 dígitos`, o `""`.
  - `fechaInscripcion(texto)`: `Intl.DateTimeFormat("es-CL", { timeZone: "America/Santiago", dateStyle: "long" })`, o `"Fecha desconocida"`.
  - `describirFactor(info)` devuelve `{ uid, tipo, etiqueta, nombre, detalle, fecha }`. `tipo` es `"totp"|"phone"|"otro"`; `etiqueta` es «App autenticadora»/«SMS»/«Otro factor»; `nombre` es `displayName` recortado o la etiqueta; `detalle` es el teléfono enmascarado o `""`.
  - `puedeQuitarFactor({ cantidad, rol, exigir })`: `false` si `cantidad < 1`, o si `exigir && ROLES_OPERADORES_MFA.includes(rol) && cantidad <= 1`.
  - `mensajeErrorSeguridad(error, fallback)`.
  - `suscribirCierreSesionSeguridad(fn)` devuelve la función para cancelar; `avisarCierreSesionSeguridad(mensaje)`.
- `app/src/lib/cuentaMfa.js`. Importa de `firebase/auth` y lo usa **solo dentro de funciones**.
  - `factoresInscritos(user)` devuelve una copia del array, o `[]` con `try/catch`.
  - `reautenticarConContrasena(user, contrasena)`: sin correo lanza `{code:"seguridad/sin-correo"}`; con contraseña vacía lanza `{code:"auth/missing-password"}`. Si no, llama `reauthenticateWithCredential(user, EmailAuthProvider.credential(user.email, contrasena))`.
  - `quitarFactorMfa(user, uid)` llama `multiFactor(user).unenroll(uid)`.
  - `resolverDeReautenticacion(auth, error)`: `getMultiFactorResolver` solo si `error.code === "auth/multi-factor-auth-required"`; si no, `null`.

Mensajes exactos de `mensajeErrorSeguridad`:

| Código | Mensaje |
|---|---|
| `auth/invalid-credential`, `auth/wrong-password` | «La contraseña no es correcta.» |
| `auth/missing-password` | «Escribe tu contraseña.» |
| `seguridad/sin-correo` | «Tu cuenta no tiene correo asociado. Avisa a soporte.» |
| `auth/requires-recent-login` | «Por seguridad, confirma de nuevo tu contraseña.» |
| `auth/user-token-expired` | «Tu sesión venció. Inicia sesión de nuevo.» |
| `auth/too-many-requests` | «Demasiados intentos. Espera unos minutos antes de volver a intentar.» |
| `auth/network-request-failed` | «Error de conexión. Revisa la red e inténtalo de nuevo.» |
| otro | `fallback` (nunca el texto del SDK) |

Tests (escritos primero, completos):
```js
// app/tests/unit/seguridadCuentaLib.test.js — aceptación vp-seguridad-cuenta T1; no modificar sin el arquitecto.
import { describe, it, expect, vi } from "vitest";
import {
  RUTA_SEGURIDAD_CUENTA, esRutaSeguridadCuenta, describirFactor, enmascararTelefono, fechaInscripcion,
  puedeQuitarFactor, mensajeErrorSeguridad, avisarCierreSesionSeguridad, suscribirCierreSesionSeguridad,
} from "../../src/lib/seguridadCuenta.js";

describe("ruta", () => {
  it("la página vive en /seguridad-cuenta/", () => {
    expect(RUTA_SEGURIDAD_CUENTA).toBe("/seguridad-cuenta/");
    expect(esRutaSeguridadCuenta("/seguridad-cuenta/")).toBe(true);
    expect(esRutaSeguridadCuenta("/seguridad-cuenta")).toBe(true);
    expect(esRutaSeguridadCuenta("/seguridad-cuentas/")).toBe(false);
    expect(esRutaSeguridadCuenta("/dashboard/f1")).toBe(false);
    expect(esRutaSeguridadCuenta(undefined)).toBe(false);
  });
});

describe("factores", () => {
  it("describe la app autenticadora", () => {
    expect(describirFactor({ uid: "f1", factorId: "totp", displayName: "App autenticadora", enrollmentTime: "Sat, 07 Nov 2026 15:00:00 GMT" }))
      .toEqual({ uid: "f1", tipo: "totp", etiqueta: "App autenticadora", nombre: "App autenticadora", detalle: "", fecha: "7 de noviembre de 2026" });
  });
  it("describe el SMS sin el número completo", () => {
    const f = describirFactor({ uid: "f2", factorId: "phone", displayName: "Teléfono SMS", enrollmentTime: "Sun, 08 Nov 2026 15:00:00 GMT", phoneNumber: "+56912345678" });
    expect(f).toEqual({ uid: "f2", tipo: "phone", etiqueta: "SMS", nombre: "Teléfono SMS", detalle: "•••• 5678", fecha: "8 de noviembre de 2026" });
    expect(JSON.stringify(f)).not.toContain("912345");
  });
  it("tolera datos raros", () => {
    expect(describirFactor({ uid: "f3", factorId: "otro", displayName: "  ", enrollmentTime: "no es fecha" }))
      .toEqual({ uid: "f3", tipo: "otro", etiqueta: "Otro factor", nombre: "Otro factor", detalle: "", fecha: "Fecha desconocida" });
    expect(enmascararTelefono("")).toBe("");
    expect(enmascararTelefono(undefined)).toBe("");
    expect(enmascararTelefono("+56 9 1234 5678")).toBe("•••• 5678");
    expect(fechaInscripcion(undefined)).toBe("Fecha desconocida");
  });
});

describe("puedeQuitarFactor", () => {
  it("no deja quitar el último factor si el rol tiene MFA obligatoria", () => {
    for (const rol of ["devs", "admin", "vendedor"]) {
      expect(puedeQuitarFactor({ cantidad: 1, rol, exigir: true }), rol).toBe(false);
      expect(puedeQuitarFactor({ cantidad: 2, rol, exigir: true }), rol).toBe(true);
      expect(puedeQuitarFactor({ cantidad: 1, rol, exigir: false }), rol).toBe(true);
    }
    expect(puedeQuitarFactor({ cantidad: 1, rol: "alcalde", exigir: true })).toBe(true);
    expect(puedeQuitarFactor({ cantidad: 0, rol: "admin", exigir: false })).toBe(false);
  });
});

describe("mensajes y aviso de cierre", () => {
  it("traduce los errores sin filtrar el texto del SDK", () => {
    expect(mensajeErrorSeguridad({ code: "auth/invalid-credential", message: "Firebase: INVALID" })).toBe("La contraseña no es correcta.");
    expect(mensajeErrorSeguridad({ code: "auth/wrong-password" })).toBe("La contraseña no es correcta.");
    expect(mensajeErrorSeguridad({ code: "auth/missing-password" })).toBe("Escribe tu contraseña.");
    expect(mensajeErrorSeguridad({ code: "seguridad/sin-correo" })).toBe("Tu cuenta no tiene correo asociado. Avisa a soporte.");
    expect(mensajeErrorSeguridad({ code: "auth/requires-recent-login" })).toBe("Por seguridad, confirma de nuevo tu contraseña.");
    expect(mensajeErrorSeguridad({ code: "auth/user-token-expired" })).toBe("Tu sesión venció. Inicia sesión de nuevo.");
    expect(mensajeErrorSeguridad({ code: "auth/too-many-requests" })).toBe("Demasiados intentos. Espera unos minutos antes de volver a intentar.");
    expect(mensajeErrorSeguridad({ code: "auth/network-request-failed" })).toBe("Error de conexión. Revisa la red e inténtalo de nuevo.");
    expect(mensajeErrorSeguridad({ code: "x", message: "secreto" }, "Falló.")).toBe("Falló.");
  });
  it("el aviso de cierre llega a los suscriptores y se puede cancelar", () => {
    const fn = vi.fn();
    const dejar = suscribirCierreSesionSeguridad(fn);
    avisarCierreSesionSeguridad("Mensaje");
    expect(fn).toHaveBeenCalledWith("Mensaje");
    dejar();
    avisarCierreSesionSeguridad("Otro");
    expect(fn).toHaveBeenCalledTimes(1);
    expect(suscribirCierreSesionSeguridad(null)).toBeTypeOf("function");
  });
});
```
```js
// app/tests/unit/cuentaMfa.test.js — aceptación vp-seguridad-cuenta T1; no modificar sin el arquitecto.
import { describe, it, expect, vi, beforeEach } from "vitest";

const fb = vi.hoisted(() => ({
  credential: vi.fn(() => ({ tipo: "credencial" })),
  reauthenticateWithCredential: vi.fn(async () => ({ user: {} })),
  unenroll: vi.fn(async () => undefined),
  enrolledFactors: [],
  getMultiFactorResolver: vi.fn(() => ({ hints: [] })),
}));
vi.mock("firebase/auth", () => ({
  EmailAuthProvider: { credential: fb.credential },
  reauthenticateWithCredential: fb.reauthenticateWithCredential,
  multiFactor: () => ({ enrolledFactors: fb.enrolledFactors, unenroll: fb.unenroll }),
  getMultiFactorResolver: fb.getMultiFactorResolver,
}));
const { factoresInscritos, reautenticarConContrasena, quitarFactorMfa, resolverDeReautenticacion } = await import("../../src/lib/cuentaMfa.js");

beforeEach(() => {
  for (const f of [fb.credential, fb.reauthenticateWithCredential, fb.unenroll, fb.getMultiFactorResolver]) f.mockClear();
  fb.enrolledFactors = [];
});

describe("cuentaMfa", () => {
  it("reautentica con el correo de la cuenta y la contraseña escrita", async () => {
    const user = { email: "ana@prueba.invalid" };
    await reautenticarConContrasena(user, "secreta");
    expect(fb.credential).toHaveBeenCalledWith("ana@prueba.invalid", "secreta");
    expect(fb.reauthenticateWithCredential).toHaveBeenCalledWith(user, { tipo: "credencial" });
  });
  it("sin correo o sin contraseña no llama a Firebase", async () => {
    await expect(reautenticarConContrasena({ email: null }, "x")).rejects.toMatchObject({ code: "seguridad/sin-correo" });
    await expect(reautenticarConContrasena({ email: "a@prueba.invalid" }, "")).rejects.toMatchObject({ code: "auth/missing-password" });
    expect(fb.reauthenticateWithCredential).not.toHaveBeenCalled();
  });
  it("quita el factor por su uid", async () => {
    await quitarFactorMfa({ uid: "u1" }, "f-sms");
    expect(fb.unenroll).toHaveBeenCalledWith("f-sms");
  });
  it("lista los factores como copia y tolera un usuario ausente", () => {
    fb.enrolledFactors = [{ uid: "f1" }];
    const lista = factoresInscritos({ uid: "u1" });
    expect(lista).toEqual([{ uid: "f1" }]);
    expect(lista).not.toBe(fb.enrolledFactors);
    expect(factoresInscritos(null)).toEqual([]);
  });
  it("solo pide el resolver si Firebase exige el segundo factor", () => {
    expect(resolverDeReautenticacion({}, { code: "auth/invalid-credential" })).toBeNull();
    expect(resolverDeReautenticacion({}, { code: "auth/multi-factor-auth-required" })).toEqual({ hints: [] });
    expect(fb.getMultiFactorResolver).toHaveBeenCalledTimes(1);
  });
});
```
Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-seguridad-cuenta 1 --rojo 'cd app && npx vitest run tests/unit/seguridadCuentaLib.test.js tests/unit/cuentaMfa.test.js'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-seguridad-cuenta 1 'cd app && npx vitest run tests/unit/seguridadCuentaLib.test.js tests/unit/cuentaMfa.test.js tests/unit/mfa.test.js tests/unit/mfaTotp.test.js'`

Criterios de aceptación: `mfa.js` no cambia. Ningún archivo nuevo usa `console` ni storage.

## Tarea 2: componente `SeguridadCuenta` y página
Archivos: `app/src/components/SeguridadCuenta.jsx` y `app/src/pages/seguridad-cuenta.astro`. La página copia `historial.astro`: `Layout` con título «Seguridad de la cuenta - Venta de Puestos», `<AuthGuard client:load><SeguridadCuenta client:only="react" /></AuthGuard>`.

Contrato de `export default function SeguridadCuenta({ exigirMfa = exigirMfaOperadores() })`:
- Usa `useAuth()` (`user`, `rol`) y `auth` de `../lib/firebase.js`, más los adaptadores de T1. La lista se lee con `factoresInscritos(user)` al montar y después de cada cambio.
- Tarjeta oscura (como `EnrolamientoMfa.jsx:77-78`). Arriba, siempre montados:
  - `<h1 tabIndex={-1}>Seguridad de la cuenta</h1>`;
  - **una** región `role="status"` y **una** `role="alert"` con `id` estable;
  - un enlace «Volver al panel» a `/`.
- Vista «lista»:
  - `<h2>` «Factores inscritos» y una `<ul aria-labelledby>`. Cada `<li>` muestra la etiqueta, el nombre, el detalle y «Inscrito el {fecha}».
  - Si `puedeQuitarFactor` lo permite, cada fila lleva un botón «Quitar» con `aria-label="Quitar {etiqueta}"`. Si no, el texto «Es tu único segundo factor y tu rol lo exige. Agrega otro antes de quitarlo.».
  - Sin factores: «No tienes un segundo factor inscrito.».
  - `<h2>` «Agregar un respaldo» con los botones «Agregar app autenticadora» (si no hay `totp`) y «Agregar SMS» (si no hay `phone`). Con los dos tipos inscritos, el texto «Ya tienes la app autenticadora y el SMS inscritos.».
- Vista «reautenticar»:
  - `<h2>` «Confirma tu identidad» y el texto «Escribe tu contraseña para continuar.».
  - `<form noValidate>` con `<label>` «Contraseña» e `input type="password" autoComplete="current-password"`. El campo lleva `aria-invalid` y `aria-describedby` hacia la alerta cuando hay error.
  - Botones «Confirmar» (submit) y «Cancelar».
  - El foco va al campo. La contraseña se copia a una variable y el estado se vacía **antes** de esperar al SDK.
- Toda acción (agregar o quitar) pasa primero por la reautenticación.
  - `auth/multi-factor-auth-required`: vista «desafío» con `<DesafioMfa auth={auth} resolver={resolverDeReautenticacion(auth, err)} onResuelto={continuar} onCancelar={aLista} />`.
  - Contraseña mala: el mensaje en la alerta, el campo vacío y con `aria-invalid="true"`, y el foco de vuelta al campo cuando deja de estar ocupado.
- Agregar: después de reautenticar se muestra `<EnrolamientoTotp user onInscrito onVolver>` o `<EnrolamientoSms user auth onInscrito onVolver>`.
  - `onInscrito`: vuelve a la lista, recarga los factores y anuncia en el estado «Agregaste la app autenticadora como segundo factor.» o «Agregaste el SMS como segundo factor.».
  - `onVolver`: vuelve a la lista sin anuncio.
- Quitar: después de reautenticar se vuelve a comprobar `puedeQuitarFactor`. Luego `quitarFactorMfa(user, uid)`.
  - Éxito: lista recargada y anuncio «Quitaste la app autenticadora.», «Quitaste el SMS.» o «Quitaste el factor.».
  - `auth/requires-recent-login`: vuelve a «reautenticar» con la acción pendiente y la alerta «Por seguridad, confirma de nuevo tu contraseña.».
  - `auth/user-token-expired`: la alerta y `avisarCierreSesionSeguridad("Tu sesión se cerró por seguridad. Inicia sesión de nuevo y revisa tus segundos factores en «Seguridad de la cuenta».")`.
  - Otro error: «No se pudo quitar el factor. Intenta de nuevo.» y vuelta a la lista.
- `auth/user-token-expired` al reautenticar: la alerta y `avisarCierreSesionSeguridad("Tu sesión venció. Inicia sesión de nuevo.")`.
- Al volver a la lista, el foco va al `h1`. Empezar una acción limpia el estado y la alerta. Los botones miden al menos 44×44 px. Sin `console`, sin storage, y la contraseña no queda en el DOM.

Test (escrito primero, completo):
```js
// @vitest-environment jsdom
// app/tests/unit/seguridadCuenta.test.js — aceptación vp-seguridad-cuenta T2; no modificar sin el arquitecto.
import { describe, it, expect, vi, beforeEach, afterEach } from "vitest";
import * as React from "react";
import { readFileSync } from "node:fs";
import { render, cleanup, screen, waitFor, within } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { violaciones } from "../helpers/axe.js";

globalThis.React = React;

const estadoAuth = vi.hoisted(() => ({ valor: null }));
const cuenta = vi.hoisted(() => ({
  factoresInscritos: vi.fn(), reautenticarConContrasena: vi.fn(), quitarFactorMfa: vi.fn(), resolverDeReautenticacion: vi.fn(),
}));
const stub = vi.hoisted(() => (titulo, prop) => async () => {
  const R = await import("react");
  return {
    default: (props) => R.createElement("div", null,
      R.createElement("h3", null, titulo),
      R.createElement("button", { type: "button", onClick: () => props[prop]?.() }, `${titulo}: terminar`),
      R.createElement("button", { type: "button", onClick: () => (props.onVolver ?? props.onCancelar)?.() }, `${titulo}: volver`)),
  };
});
vi.mock("../../src/hooks/useAuth.js", () => ({ useAuth: () => estadoAuth.valor }));
vi.mock("../../src/lib/firebase.js", () => ({ db: {}, auth: { soy: "auth" } }));
vi.mock("../../src/lib/cuentaMfa.js", () => cuenta);
vi.mock("../../src/components/EnrolamientoTotp.jsx", stub("Stub TOTP", "onInscrito"));
vi.mock("../../src/components/EnrolamientoSms.jsx", stub("Stub SMS", "onInscrito"));
vi.mock("../../src/components/DesafioMfa.jsx", stub("Stub desafío", "onResuelto"));

const { default: SeguridadCuenta } = await import("../../src/components/SeguridadCuenta.jsx");
const { suscribirCierreSesionSeguridad } = await import("../../src/lib/seguridadCuenta.js");

const USER = { uid: "u1", email: "ana@prueba.invalid" };
const TOTP = { uid: "f-totp", factorId: "totp", displayName: "App autenticadora", enrollmentTime: "Sat, 07 Nov 2026 15:00:00 GMT" };
const SMS = { uid: "f-sms", factorId: "phone", displayName: "Teléfono SMS", enrollmentTime: "Sun, 08 Nov 2026 15:00:00 GMT", phoneNumber: "+56912345678" };
const CIERRE_QUITAR = "Tu sesión se cerró por seguridad. Inicia sesión de nuevo y revisa tus segundos factores en «Seguridad de la cuenta».";

const montar = ({ rol = "admin", exigirMfa = true, factores = [TOTP, SMS] } = {}) => {
  estadoAuth.valor = { user: USER, rol, loading: false };
  cuenta.factoresInscritos.mockReturnValue(factores);
  return render(React.createElement(SeguridadCuenta, { exigirMfa }));
};
const confirmarContrasena = async (texto = "secreta") => {
  const campo = await screen.findByLabelText("Contraseña");
  await userEvent.type(campo, texto);
  await userEvent.click(screen.getByRole("button", { name: "Confirmar" }));
};
const filas = () => within(screen.getByRole("list", { name: "Factores inscritos" })).getAllByRole("listitem");

beforeEach(() => {
  for (const f of Object.values(cuenta)) f.mockReset();
  cuenta.reautenticarConContrasena.mockResolvedValue({});
  cuenta.quitarFactorMfa.mockResolvedValue(undefined);
  cuenta.resolverDeReautenticacion.mockReturnValue(null);
});
afterEach(() => cleanup());

describe("lista de factores", () => {
  it("muestra tipo, nombre y fecha, sin el teléfono completo y sin violaciones de axe", async () => {
    const { container } = montar();
    expect(screen.getByRole("heading", { level: 1, name: "Seguridad de la cuenta" })).toBeTruthy();
    expect(filas()).toHaveLength(2);
    expect(filas()[0].textContent).toContain("App autenticadora");
    expect(filas()[0].textContent).toContain("7 de noviembre de 2026");
    expect(filas()[1].textContent).toContain("SMS");
    expect(filas()[1].textContent).toContain("Teléfono SMS");
    expect(filas()[1].textContent).toContain("•••• 5678");
    expect(filas()[1].textContent).toContain("8 de noviembre de 2026");
    expect(container.innerHTML).not.toContain("912345");
    expect(screen.queryByRole("button", { name: /^Agregar/ })).toBeNull();
    expect(screen.getByText("Ya tienes la app autenticadora y el SMS inscritos.")).toBeTruthy();
    expect(await violaciones(container)).toEqual([]);
  });
  it("sin factores lo dice y ofrece los dos métodos", () => {
    montar({ factores: [], exigirMfa: false });
    expect(screen.getByText("No tienes un segundo factor inscrito.")).toBeTruthy();
    expect(screen.getByRole("button", { name: "Agregar app autenticadora" })).toBeTruthy();
    expect(screen.getByRole("button", { name: "Agregar SMS" })).toBeTruthy();
  });
  it("con la app inscrita solo ofrece el SMS como respaldo", () => {
    montar({ factores: [TOTP], exigirMfa: false });
    expect(screen.queryByRole("button", { name: "Agregar app autenticadora" })).toBeNull();
    expect(screen.getByRole("button", { name: "Agregar SMS" })).toBeTruthy();
  });
});

describe("agregar un respaldo", () => {
  it("pide la contraseña, abre la inscripción y vuelve a la lista anunciando el cambio", async () => {
    montar({ factores: [TOTP] });
    await userEvent.click(screen.getByRole("button", { name: "Agregar SMS" }));
    expect(screen.getByRole("heading", { name: "Confirma tu identidad" })).toBeTruthy();
    await waitFor(() => expect(document.activeElement).toBe(screen.getByLabelText("Contraseña")));
    await confirmarContrasena();
    expect(cuenta.reautenticarConContrasena).toHaveBeenCalledWith(USER, "secreta");
    await screen.findByRole("heading", { name: "Stub SMS" });
    cuenta.factoresInscritos.mockReturnValue([TOTP, SMS]);
    await userEvent.click(screen.getByRole("button", { name: "Stub SMS: terminar" }));
    await waitFor(() => expect(screen.getByRole("status").textContent).toBe("Agregaste el SMS como segundo factor."));
    expect(filas()).toHaveLength(2);
    await waitFor(() => expect(document.activeElement).toBe(screen.getByRole("heading", { level: 1 })));
  });
  it("volver desde la inscripción regresa a la lista sin anuncio", async () => {
    montar({ factores: [SMS] });
    await userEvent.click(screen.getByRole("button", { name: "Agregar app autenticadora" }));
    await confirmarContrasena();
    await userEvent.click(await screen.findByRole("button", { name: "Stub TOTP: volver" }));
    await waitFor(() => expect(screen.getByRole("list", { name: "Factores inscritos" })).toBeTruthy());
    expect(screen.getByRole("status").textContent).toBe("");
  });
  it("cancelar la confirmación no llama a Firebase", async () => {
    montar({ factores: [TOTP] });
    await userEvent.click(screen.getByRole("button", { name: "Agregar SMS" }));
    await userEvent.click(screen.getByRole("button", { name: "Cancelar" }));
    expect(cuenta.reautenticarConContrasena).not.toHaveBeenCalled();
    expect(screen.getByRole("list", { name: "Factores inscritos" })).toBeTruthy();
  });
});

describe("quitar un factor", () => {
  it("reautentica, quita el factor elegido y anuncia el cambio", async () => {
    montar();
    await userEvent.click(screen.getByRole("button", { name: "Quitar SMS" }));
    expect(screen.getByRole("heading", { name: "Confirma tu identidad" })).toBeTruthy();
    expect(cuenta.quitarFactorMfa).not.toHaveBeenCalled();
    cuenta.factoresInscritos.mockReturnValue([TOTP]);
    await confirmarContrasena();
    await waitFor(() => expect(cuenta.quitarFactorMfa).toHaveBeenCalledWith(USER, "f-sms"));
    expect(cuenta.reautenticarConContrasena.mock.invocationCallOrder[0]).toBeLessThan(cuenta.quitarFactorMfa.mock.invocationCallOrder[0]);
    await waitFor(() => expect(screen.getByRole("status").textContent).toBe("Quitaste el SMS."));
    expect(filas()).toHaveLength(1);
  });
  it("no deja quitar el último factor si el rol exige MFA, y lo explica", () => {
    montar({ factores: [TOTP], rol: "vendedor", exigirMfa: true });
    expect(screen.queryByRole("button", { name: "Quitar App autenticadora" })).toBeNull();
    expect(screen.getByText("Es tu único segundo factor y tu rol lo exige. Agrega otro antes de quitarlo.")).toBeTruthy();
  });
  it("sin exigencia, o con un rol que no la tiene, sí deja quitar el último", () => {
    montar({ factores: [TOTP], rol: "vendedor", exigirMfa: false });
    expect(screen.getByRole("button", { name: "Quitar App autenticadora" })).toBeTruthy();
    cleanup();
    montar({ factores: [TOTP], rol: "alcalde", exigirMfa: true });
    expect(screen.getByRole("button", { name: "Quitar App autenticadora" })).toBeTruthy();
  });
  it("contraseña incorrecta: error en texto, campo marcado, vacío y con foco, sin quitar nada", async () => {
    cuenta.reautenticarConContrasena.mockRejectedValue({ code: "auth/invalid-credential", message: "Firebase: Error (auth/invalid-credential)." });
    montar();
    await userEvent.click(screen.getByRole("button", { name: "Quitar SMS" }));
    await confirmarContrasena("mala");
    const alerta = await screen.findByText("La contraseña no es correcta.");
    expect(alerta.closest("[role=alert]")).toBeTruthy();
    const campo = screen.getByLabelText("Contraseña");
    expect(campo.getAttribute("aria-invalid")).toBe("true");
    expect(campo.value).toBe("");
    await waitFor(() => expect(document.activeElement).toBe(campo));
    expect(cuenta.quitarFactorMfa).not.toHaveBeenCalled();
    expect(document.body.textContent).not.toContain("Firebase:");
  });
  it("si Firebase pide el segundo factor al reautenticar, muestra el desafío y después quita", async () => {
    const resolver = { hints: [{ uid: "f-totp", factorId: "totp" }] };
    cuenta.reautenticarConContrasena.mockRejectedValue({ code: "auth/multi-factor-auth-required" });
    cuenta.resolverDeReautenticacion.mockReturnValue(resolver);
    montar();
    await userEvent.click(screen.getByRole("button", { name: "Quitar SMS" }));
    await confirmarContrasena();
    await screen.findByRole("heading", { name: "Stub desafío" });
    expect(cuenta.resolverDeReautenticacion).toHaveBeenCalledWith({ soy: "auth" }, { code: "auth/multi-factor-auth-required" });
    expect(cuenta.quitarFactorMfa).not.toHaveBeenCalled();
    await userEvent.click(screen.getByRole("button", { name: "Stub desafío: terminar" }));
    await waitFor(() => expect(cuenta.quitarFactorMfa).toHaveBeenCalledWith(USER, "f-sms"));
  });
  it("auth/requires-recent-login al quitar vuelve a pedir la contraseña y el segundo intento quita", async () => {
    cuenta.quitarFactorMfa.mockRejectedValueOnce({ code: "auth/requires-recent-login" }).mockResolvedValueOnce(undefined);
    montar();
    await userEvent.click(screen.getByRole("button", { name: "Quitar SMS" }));
    await confirmarContrasena();
    await screen.findByText("Por seguridad, confirma de nuevo tu contraseña.");
    expect(screen.getByRole("heading", { name: "Confirma tu identidad" })).toBeTruthy();
    await confirmarContrasena();
    await waitFor(() => expect(cuenta.quitarFactorMfa).toHaveBeenCalledTimes(2));
    await waitFor(() => expect(screen.getByRole("status").textContent).toBe("Quitaste el SMS."));
  });
  it("auth/user-token-expired al quitar avisa que la sesión se cerró", async () => {
    const avisos = [];
    const dejar = suscribirCierreSesionSeguridad((m) => avisos.push(m));
    cuenta.quitarFactorMfa.mockRejectedValue({ code: "auth/user-token-expired" });
    montar();
    await userEvent.click(screen.getByRole("button", { name: "Quitar SMS" }));
    await confirmarContrasena();
    await waitFor(() => expect(avisos).toEqual([CIERRE_QUITAR]));
    expect(screen.getByText(CIERRE_QUITAR)).toBeTruthy();
    dejar();
  });
  it("auth/user-token-expired al reautenticar avisa que la sesión venció y no quita", async () => {
    const avisos = [];
    const dejar = suscribirCierreSesionSeguridad((m) => avisos.push(m));
    cuenta.reautenticarConContrasena.mockRejectedValue({ code: "auth/user-token-expired" });
    montar();
    await userEvent.click(screen.getByRole("button", { name: "Quitar SMS" }));
    await confirmarContrasena();
    await waitFor(() => expect(avisos).toEqual(["Tu sesión venció. Inicia sesión de nuevo."]));
    expect(cuenta.quitarFactorMfa).not.toHaveBeenCalled();
    dejar();
  });
});

describe("privacidad, código y accesibilidad", () => {
  it("no escribe en el almacenamiento del navegador ni deja la contraseña en el DOM", async () => {
    const set = vi.spyOn(Storage.prototype, "setItem");
    montar();
    await userEvent.click(screen.getByRole("button", { name: "Quitar SMS" }));
    await confirmarContrasena("secreta-123");
    await waitFor(() => expect(screen.getByRole("status").textContent).toBe("Quitaste el SMS."));
    expect(set).not.toHaveBeenCalled();
    expect(document.body.innerHTML).not.toContain("secreta-123");
    set.mockRestore();
  });
  it("el código de la página no usa console ni almacenamiento", () => {
    for (const ruta of ["../../src/components/SeguridadCuenta.jsx", "../../src/lib/seguridadCuenta.js", "../../src/lib/cuentaMfa.js"]) {
      const fuente = readFileSync(new URL(ruta, import.meta.url), "utf8");
      expect(fuente, ruta).not.toMatch(/\bconsole\./);
      expect(fuente, ruta).not.toMatch(/localStorage|sessionStorage|indexedDB/);
    }
  });
  it("el paso de la contraseña no tiene violaciones de axe", async () => {
    const { container } = montar();
    await userEvent.click(screen.getByRole("button", { name: "Quitar SMS" }));
    await screen.findByLabelText("Contraseña");
    expect(await violaciones(container)).toEqual([]);
  });
});
```
Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-seguridad-cuenta 2 --rojo 'cd app && npx vitest run tests/unit/seguridadCuenta.test.js'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-seguridad-cuenta 2 'cd app && npx vitest run tests/unit/seguridadCuenta.test.js tests/unit/enrolamientoMfa.test.js tests/unit/enrolamientoTotp.test.js tests/unit/desafioMfa.test.js'`

Criterios de aceptación: todo lo anterior en verde. `EnrolamientoTotp`, `EnrolamientoSms` y `DesafioMfa` se reutilizan sin modificarlos.

## Tarea 3: acceso (AuthGuard), aviso de cierre y enlace en los menús
Archivos:
- `app/src/components/AuthGuard.jsx`:
  - (a) Antes de las ramas del vendedor (`:520`): `if (rol === "vendedor" && esRutaSeguridadCuenta(currentPath)) return <>{children}<AvisoApi …/><VersionBadge/></>;`. Vale con o sin ferias asignadas. Los roles devs/admin/alcalde ya ven los children. Sin rol (MFA pendiente, ficha ausente) no cambia nada.
  - (b) `useEffect(() => suscribirCierreSesionSeguridad((mensaje) => setSessionNotice({ state: ESTADOS_SESION.CERRADA, message: mensaje })), [])`, sin llamar a `signOut` (el SDK ya cerró la sesión).
- Componente nuevo `app/src/components/EnlaceSeguridadCuenta.jsx`: `({ className = "", colapsado = false })` renderiza `<a href={RUTA_SEGURIDAD_CUENTA} aria-label="Seguridad de la cuenta" title="Seguridad de la cuenta" className={className}>` con un `svg` `aria-hidden="true" focusable="false"` (escudo) y `<span className={colapsado ? "lg:hidden" : ""}>Seguridad de la cuenta</span>`.
- Menús: `Dashboard.jsx` (en `contenidoMenu`, bloque inferior antes de «Cerrar Sesión», `colapsado={sidebarCollapsed}`, mismas clases que los botones vecinos), `GestionFerias.jsx` (antes de «Cerrar Sesión», con las clases de sus enlaces) y `GestionPuestos.jsx` (en `contenidoMenu`). Cada uno con `import EnlaceSeguridadCuenta from "./EnlaceSeguridadCuenta.jsx";`.

Tests (escritos primero, completos):
```js
// @vitest-environment jsdom
// app/tests/unit/authGuardSeguridadCuenta.test.js — aceptación vp-seguridad-cuenta T3; no modificar sin el arquitecto.
import { describe, it, expect, vi, afterEach } from "vitest";
import * as React from "react";
import { render, cleanup, screen, act } from "@testing-library/react";

globalThis.React = React;

const estadoAuth = vi.hoisted(() => ({ valor: null }));
vi.mock("../../src/hooks/useAuth.js", () => ({ useAuth: () => estadoAuth.valor }));
vi.mock("../../src/lib/firebase.js", () => ({ db: {}, auth: {} }));
vi.mock("firebase/firestore", () => ({
  doc: vi.fn(() => ({})),
  getDoc: vi.fn(async () => ({ exists: () => true, data: () => ({ activo: true }) })),
  onSnapshot: vi.fn(() => () => {}),
}));
vi.mock("../../src/lib/apiAuth.js", async (original) => ({
  ...(await original()),
  modoAuthApi: () => "firebase",
  encabezadoAutorizacionApi: vi.fn(async () => ({})),
  invalidarTokenApi: vi.fn(),
  suscribirAvisosAuthApi: () => () => {},
}));

const { default: AuthGuard } = await import("../../src/components/AuthGuard.jsx");
const { avisarCierreSesionSeguridad } = await import("../../src/lib/seguridadCuenta.js");

const base = (extra = {}) => ({
  user: { uid: "u1", getIdToken: vi.fn(async () => "t") }, loading: false, nombre: "Vera", rol: "vendedor",
  feriasAsignadas: ["f1"], signOut: vi.fn(async () => ({ success: true })), signIn: vi.fn(), error: null,
  sessionState: "autenticada", ...extra,
});
const arbol = () => React.createElement(AuthGuard, null, React.createElement("p", null, "PAGINA SEGURIDAD"));
const ir = (ruta) => window.history.pushState({}, "", ruta);
afterEach(() => { cleanup(); ir("/"); });

describe("AuthGuard y la página de seguridad de la cuenta", () => {
  it("un vendedor con ferias entra a /seguridad-cuenta/ sin ser redirigido", () => {
    ir("/seguridad-cuenta/");
    estadoAuth.valor = base();
    render(arbol());
    expect(screen.getByText("PAGINA SEGURIDAD")).toBeTruthy();
    expect(screen.queryByText("Redirigiendo...")).toBeNull();
  });
  it("un vendedor sin ferias asignadas también entra", () => {
    ir("/seguridad-cuenta/");
    estadoAuth.valor = base({ feriasAsignadas: [] });
    render(arbol());
    expect(screen.getByText("PAGINA SEGURIDAD")).toBeTruthy();
    expect(screen.queryByText("Sin Ferias Asignadas")).toBeNull();
  });
  it("en otra ruta el vendedor sigue siendo redirigido a su feria", () => {
    ir("/usuarios/");
    estadoAuth.valor = base();
    render(arbol());
    expect(screen.queryByText("PAGINA SEGURIDAD")).toBeNull();
    expect(screen.getByText("Redirigiendo...")).toBeTruthy();
  });
  it("una cuenta sin rol (debe inscribir MFA) no ve la página", () => {
    ir("/seguridad-cuenta/");
    estadoAuth.valor = base({ rol: null, sessionState: "mfa_enrolamiento_requerido" });
    render(arbol());
    expect(screen.queryByText("PAGINA SEGURIDAD")).toBeNull();
  });
  it("el aviso de cierre de la página llega al login", async () => {
    ir("/seguridad-cuenta/");
    estadoAuth.valor = base({ rol: "admin" });
    const { rerender } = render(arbol());
    act(() => avisarCierreSesionSeguridad("Tu sesión venció. Inicia sesión de nuevo."));
    estadoAuth.valor = base({ user: null, rol: null, sessionState: "cerrada" });
    rerender(arbol());
    expect(await screen.findByText("Tu sesión venció. Inicia sesión de nuevo.")).toBeTruthy();
  });
});
```
```js
// @vitest-environment jsdom
// app/tests/unit/enlaceSeguridadCuenta.test.js — aceptación vp-seguridad-cuenta T3; no modificar sin el arquitecto.
import { describe, it, expect, afterEach } from "vitest";
import * as React from "react";
import { readFileSync } from "node:fs";
import { render, cleanup, screen } from "@testing-library/react";
import { violaciones } from "../helpers/axe.js";

globalThis.React = React;
const { default: EnlaceSeguridadCuenta } = await import("../../src/components/EnlaceSeguridadCuenta.jsx");
afterEach(() => cleanup());

describe("enlace «Seguridad de la cuenta»", () => {
  it("es un enlace con nombre accesible a /seguridad-cuenta/, también colapsado", async () => {
    const { container } = render(React.createElement("nav", { "aria-label": "Menú" }, React.createElement(EnlaceSeguridadCuenta, { colapsado: true })));
    const enlace = screen.getByRole("link", { name: "Seguridad de la cuenta" });
    expect(enlace.getAttribute("href")).toBe("/seguridad-cuenta/");
    expect(enlace.querySelector("svg")?.getAttribute("aria-hidden")).toBe("true");
    expect(await violaciones(container)).toEqual([]);
  });
  it("los menús del panel lo muestran", () => {
    for (const archivo of ["Dashboard.jsx", "GestionFerias.jsx", "GestionPuestos.jsx"]) {
      const fuente = readFileSync(new URL(`../../src/components/${archivo}`, import.meta.url), "utf8");
      expect(fuente, archivo).toMatch(/import EnlaceSeguridadCuenta from "\.\/EnlaceSeguridadCuenta\.jsx";/);
      expect(fuente, archivo).toMatch(/<EnlaceSeguridadCuenta\b/);
    }
  });
  it("la página existe y monta el componente dentro de AuthGuard", () => {
    const pagina = readFileSync(new URL("../../src/pages/seguridad-cuenta.astro", import.meta.url), "utf8");
    expect(pagina).toMatch(/<AuthGuard client:load>/);
    expect(pagina).toMatch(/<SeguridadCuenta client:only="react"/);
  });
  it("el enlace no usa console ni almacenamiento", () => {
    const fuente = readFileSync(new URL("../../src/components/EnlaceSeguridadCuenta.jsx", import.meta.url), "utf8");
    expect(fuente).not.toMatch(/\bconsole\.|localStorage|sessionStorage/);
  });
});
```
Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-seguridad-cuenta 3 --rojo 'cd app && npx vitest run tests/unit/authGuardSeguridadCuenta.test.js tests/unit/enlaceSeguridadCuenta.test.js'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-seguridad-cuenta 3 'cd app && npx vitest run tests/unit/authGuardSeguridadCuenta.test.js tests/unit/enlaceSeguridadCuenta.test.js tests/unit/authGuardApiAuth.test.js tests/unit/menuMovil.test.js tests/unit/menuMovilPantallas.test.js tests/unit/gestionPuestosMenuMovil.test.js'`

Criterios de aceptación: el vendedor llega a la página. El resto de las rutas del vendedor sigue igual. Los tests de AuthGuard y de los menús existentes siguen en verde **sin modificarlos**; si uno de ellos exige cambiar, se replanifica con el arquitecto.

## Tarea final
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-seguridad-cuenta final 'cd app && npm run test:unit'`
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-seguridad-cuenta final 'cd app && npm run build && test -f dist/seguridad-cuenta/index.html'`
- Si se corren las reglas (`npm run test:reglas`) y el 8385 está ocupado: desde `app/`, `node ../scripts/ci/puertosLibres.mjs` y `git checkout -- firebase.test.json` al final, sin commitearlo.

## Fuera de alcance
- Enlace en los menús de Historial, Gestión de Usuarios, Formularios e Inscritos (se llega desde los tres menús principales).
- Exigir la MFA en el servidor, `usuariosServidor` y el modo estricto (fase 2).
- Recuperación de cuenta por soporte (P1-8), cambio de contraseña, renombrar factores y bitácora de altas/bajas de factores (el correo de aviso lo manda Identity Platform).
- Duración absoluta de la sesión (P2-11).

PLAN_LISTO
