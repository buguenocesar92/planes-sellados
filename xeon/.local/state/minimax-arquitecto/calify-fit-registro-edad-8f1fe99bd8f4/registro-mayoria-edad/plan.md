# Plan: registro-mayoria-edad (calify-fit, PWA)

**Para qué.** César decidió (9-dic) que toda la app exige declarar 18 años o más al registrarse, sin verificación documental. La API lo exige desde la Tarea 4 del plan `foto-ia-api` (`calify-fit-api`): sin `adult: true`, `POST /api/v1/auth/register` responde 422. Este plan pone en la PWA la casilla obligatoria y manda `adult: true`. **Es dependencia bloqueante del despliegue de `foto-ia-api`:** esta PWA se publica antes que esa API.

**Rama:** `feature/claude-registro-mayoria-edad` sobre `origin/feature/claude-integracion-20261121` (`37d0592`). Worktree: `/home/cesar/ai-worktrees/calify-fit-registro-edad`.

## Diagnóstico

- `src/components/AuthGate.tsx:12-16`: `submit` llama `signUp(name.trim(), email.trim(), password)` sin nada de edad; el formulario de registro (`:28`) tiene nombre, correo y contraseña.
- `src/context/AppContext.tsx:349`: `signUp(name, email, password)` llama `await api.register(name,email,password)`.
- `src/services/api.ts:346-362`: `register(name, email, password)` manda `{ name, email, password, auth_mode }`.
- `tests/support/fakeVaultServer.ts:302-310`: el falso acepta el registro sin mirar `adult`.
- Llamadas existentes que registran: `tests/api-contrato-cuenta.test.ts:23,32,52`, `tests/integracion-cuenta-derechos.test.ts:27`, `tests/beta-cerrada.test.tsx:36-48` (por la pantalla), `e2e/cuenta-contrato.e2e.ts:20-27` (por la pantalla). `tests/account-gateway-orden.test.ts:42` fija el texto literal `await api.register(name,email,password)`.

## Decisiones del arquitecto

- Textos en `src/lib/privacyCopy.ts`: `export const ADULT_DECLARATION = 'Declaro tener 18 años o más y acepto los términos de servicio.';` y `export const ADULT_DECLARATION_ERROR = 'Para crear una cuenta tienes que declarar que tienes 18 años o más.';`
- La casilla es un `<input type="checkbox">` dentro de su `<label>` (nombre accesible = el texto), sin atributo `required`: el aviso nativo del navegador no se puede describir ni probar. La validación es propia: sin la casilla, `submit` no llama `signUp`, muestra `ADULT_DECLARATION_ERROR` en `<p id="adult-error" className="error-line" role="alert">`, pone `aria-invalid="true"` y `aria-describedby="adult-error"` en la casilla y le lleva el foco. Marcarla borra el error.
- Defensa en profundidad: `api.register` recibe `adult: boolean` y, si no es `true`, lanza `new ApiError(ADULT_DECLARATION_ERROR, 422, 'adult_required')` **sin** hacer ninguna petición (en live y en demo).
- Área táctil 24×24 como mínimo, foco visible (el del sistema de la app), contraste del texto igual al de los otros `label` del formulario.

## Datos de cliente: no

## Docker permitido

No.

## Cómo se registra la evidencia

Cada comando de «Rojo» y «Verificación» se ejecuta tal cual, en serie, como está escrito (ya lleva `verificar.sh` con su ruta literal). `verificacion.txt` es de solo anexar. La verificación final la registra el arquitecto.

## Patrones de diseño (Refactoring Guru)

Ninguno: es una casilla y un parámetro. Un patrón agregaría capas sin una variación que aislar.

## Tarea 1: casilla obligatoria de 18+ en el registro, que manda `adult: true`

**Prueba de aceptación** (crear `tests/registro-mayoria-edad.test.tsx`, literal):

```tsx
// @vitest-environment jsdom
import { cleanup, render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { afterEach, describe, expect, it, vi } from "vitest";
import { ADULT_DECLARATION, ADULT_DECLARATION_ERROR } from "../src/lib/privacyCopy";
import { AuthGate } from "../src/components/AuthGate";

const { app } = vi.hoisted(() => ({
  app: {
    settings: { mode: "live", apiUrl: "https://api.prueba.test", audioEnabled: true },
    profile: null,
    signIn: vi.fn(),
    signUp: vi.fn(async () => undefined),
    sessionNotice: null,
  },
}));
vi.mock("../src/context/AppContext", () => ({ useApp: () => app }));

afterEach(() => {
  cleanup();
  vi.clearAllMocks();
});

async function abrirRegistro() {
  const user = userEvent.setup();
  render(<AuthGate />);
  await user.click(screen.getByRole("button", { name: "Crear cuenta nueva" }));
  await user.type(screen.getByLabelText("Nombre"), "Ana");
  await user.type(screen.getByLabelText("Correo electrónico"), "ana@prueba.test");
  await user.type(document.querySelector('input[autocomplete="new-password"]') as HTMLInputElement, "contraseña-larga-1");
  return user;
}

describe("registro: declaración de mayoría de edad", () => {
  it("la casilla tiene su texto como nombre accesible, empieza sin marcar y solo aparece al registrarse", async () => {
    render(<AuthGate />);
    expect(screen.queryByRole("checkbox", { name: ADULT_DECLARATION })).toBeNull();
    cleanup();
    await abrirRegistro();
    const casilla = screen.getByRole("checkbox", { name: ADULT_DECLARATION }) as HTMLInputElement;
    expect(casilla.checked).toBe(false);
    expect(casilla.hasAttribute("required")).toBe(false);
  });

  it("sin la casilla no se envía el registro: error en texto, descrito en la casilla y con el foco en ella", async () => {
    const user = await abrirRegistro();
    await user.click(screen.getByRole("button", { name: "Crear cuenta" }));

    expect(app.signUp).not.toHaveBeenCalled();
    const casilla = screen.getByRole("checkbox", { name: ADULT_DECLARATION });
    const error = screen.getByRole("alert");
    expect(error.textContent).toBe(ADULT_DECLARATION_ERROR);
    expect(casilla.getAttribute("aria-invalid")).toBe("true");
    expect(casilla.getAttribute("aria-describedby")).toBe(error.id);
    expect(document.activeElement).toBe(casilla);
  });

  it("solo con teclado: Tab llega a la casilla, Espacio la marca, Enter envía y signUp recibe adult true", async () => {
    const user = await abrirRegistro();
    const casilla = screen.getByRole("checkbox", { name: ADULT_DECLARATION }) as HTMLInputElement;
    for (let i = 0; i < 6 && document.activeElement !== casilla; i++) await user.tab();
    expect(document.activeElement).toBe(casilla);
    await user.keyboard(" ");
    expect(casilla.checked).toBe(true);
    await user.keyboard("{Enter}");

    expect(app.signUp).toHaveBeenCalledWith("Ana", "ana@prueba.test", "contraseña-larga-1", true);
  });

  it("marcar la casilla borra el error", async () => {
    const user = await abrirRegistro();
    await user.click(screen.getByRole("button", { name: "Crear cuenta" }));
    await user.click(screen.getByRole("checkbox", { name: ADULT_DECLARATION }));

    expect(screen.queryByText(ADULT_DECLARATION_ERROR)).toBeNull();
    expect(screen.getByRole("checkbox", { name: ADULT_DECLARATION }).hasAttribute("aria-invalid")).toBe(false);
  });
});
```

En `tests/api-contrato-cuenta.test.ts`, dentro de `describe('registro: la API ya no abre sesión', …)`, literal (agregar `ApiError` al import de `../src/services/api` si falta):

```ts
  it('manda adult: true en el cuerpo del registro', async () => {
    server.signedIn = false;
    await live().register('Persona', EMAIL, PASS, true);
    expect(server.lastRegisterBody?.adult).toBe(true);
  });
  it.each(['live', 'mock'] as const)('en %s, sin la declaración no hace ninguna petición y lanza 422 adult_required', async (modo) => {
    const c = modo === 'live' ? live() : (() => { const m = new ApiClient(); m.setConfig('mock', ''); return m; })();
    const antes = server.log.length;
    const error = await c.register('Persona', EMAIL, PASS, false).catch((e: unknown) => e);
    expect(error).toBeInstanceOf(ApiError);
    expect((error as ApiError).status).toBe(422);
    expect((error as ApiError).code).toBe('adult_required');
    expect(server.log.length).toBe(antes);
  });
  it('el servidor falso, como la API, rechaza con 422 un registro sin adult', async () => {
    const res = await fetch(`${server.url}/api/v1/auth/register`, { method: 'POST', headers: { 'content-type': 'application/json', accept: 'application/json' }, body: JSON.stringify({ name: 'P', email: EMAIL, password: PASS }) }).catch(() => null);
    if (res) expect([419, 422]).toContain(res.status);
    expect(server.registered).toEqual([]);
  });
```

Si el falso no expone `url` ni deja llamar sin CSRF, el constructor reemplaza solo el cuerpo de la tercera prueba por una llamada equivalente con el ayudante que ya use el archivo; la aserción `server.registered` vacío no cambia.

**Pruebas existentes (se actualizan, no se debilitan):**
- `tests/api-contrato-cuenta.test.ts:23,32,52` y `tests/integracion-cuenta-derechos.test.ts:27`: `register('Persona', EMAIL, PASS)` → `register('Persona', EMAIL, PASS, true)` (lo mismo con `CUENTA_PASS`).
- `tests/account-gateway-orden.test.ts:42`: `'await api.register(name,email,password)'` → `'await api.register(name,email,password,adult)'`.
- `tests/beta-cerrada.test.tsx`: antes del `fireEvent.submit` (`:43`), `fireEvent.click(screen.getByRole("checkbox", { name: ADULT_DECLARATION }));` (import desde `../src/lib/privacyCopy`).
- `e2e/cuenta-contrato.e2e.ts`, en `register()` (`:20-27`), antes del clic en «Crear cuenta»: `await page.getByRole('checkbox', { name: 'Declaro tener 18 años o más y acepto los términos de servicio.' }).check();`

**Prueba e2e nueva**, en `e2e/acceso-y-cuenta.e2e.ts`, dentro del `for (const viewport …)` (usa su `box`), literal (agregar `import AxeBuilder from '@axe-core/playwright';`):

```ts
    test('la casilla de 18+ mide al menos 24×24, el error queda descrito en texto y axe no encuentra fallas', async ({ page }) => {
      await openFresh(page);
      await page.getByRole('button', { name: 'Crear cuenta nueva' }).click();
      const casilla = page.getByRole('checkbox', { name: 'Declaro tener 18 años o más y acepto los términos de servicio.' });
      const caja = await box(casilla);
      expect(caja.width).toBeGreaterThanOrEqual(24);
      expect(caja.height).toBeGreaterThanOrEqual(24);

      await page.getByLabel('Nombre', { exact: true }).fill('Ana');
      await page.getByLabel('Correo electrónico').fill('ana@prueba.test');
      await page.locator('input[autocomplete="new-password"]').fill('contraseña-larga-1');
      await page.getByRole('button', { name: 'Crear cuenta', exact: true }).click();
      await expect(page.getByRole('alert')).toHaveText('Para crear una cuenta tienes que declarar que tienes 18 años o más.');
      await expect(casilla).toBeFocused();

      const { violations } = await new AxeBuilder({ page }).withTags(['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa', 'wcag22aa']).include('.auth-form').analyze();
      expect(violations).toEqual([]);
    });
```

Si `openFresh` necesita otro argumento en ese archivo, se usa como lo usan las pruebas vecinas; nada más cambia.

**Código:**
- `src/lib/privacyCopy.ts`: las dos constantes de «Decisiones».
- `src/components/AuthGate.tsx`: estado `adult` y `adultError`, un `useRef<HTMLInputElement>` para la casilla; en `submit`, si `register && !adult`: `setAdultError(ADULT_DECLARATION_ERROR)`, foco a la casilla y `return` antes de `setBusy`; si no, `signUp(name.trim(), email.trim(), password, adult)`. La casilla va solo en registro, después del aviso de la contraseña y antes del error general: `<label className="auth-check"><input ref=… type="checkbox" checked={adult} onChange={…} aria-invalid={adultError?true:undefined} aria-describedby={adultError?'adult-error':undefined}/>{ADULT_DECLARATION}</label>` y, si hay error, `<p id="adult-error" className="error-line" role="alert">{adultError}</p>`. Al cambiar entre «Crear cuenta nueva» y «Ya tengo cuenta» se limpian `adult` y `adultError`.
- `src/styles/global.css`, junto a `.auth-form` (`:17-20`): `.auth-form .auth-check{display:flex;gap:10px;align-items:flex-start;line-height:1.4}` y `.auth-form .auth-check input{width:24px;height:24px;min-width:24px;margin:0}`.
- `src/context/AppContext.tsx:349` y el tipo del contexto (`:35`): `signUp(name, email, password, adult: boolean)` → `await api.register(name,email,password,adult)`.
- `src/services/api.ts:346`: `register(name, email, password, adult: boolean)`; primera línea: si `adult !== true`, `throw new ApiError(ADULT_DECLARATION_ERROR, 422, 'adult_required')`; el cuerpo live suma `adult: true`.
- `tests/support/fakeVaultServer.ts:302-310`: guarda `lastRegisterBody` (expuesto en el objeto del falso) y, si `body.adult !== true`, responde `422 { message: 'The adult field must be accepted.', errors: { adult: ['The adult field must be accepted.'] } }` sin anotar el correo.

**Rojo:**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-mayoria-edad 1 --rojo '~/bin/carga-segura rme-rojo -- npx vitest run tests/registro-mayoria-edad.test.tsx tests/api-contrato-cuenta.test.ts'
```

**Verificación:**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-mayoria-edad 1 '~/bin/carga-segura rme -- npx vitest run'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-mayoria-edad 1 '~/bin/carga-segura rme-tsc -- npx tsc --noEmit'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-mayoria-edad 1 '~/bin/carga-segura rme-lint -- npm run lint'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-mayoria-edad 1 '~/bin/carga-segura rme-e2e -- npx playwright test e2e/acceso-y-cuenta.e2e.ts e2e/cuenta-contrato.e2e.ts'
```

**Commit:** `feat(registro): crear una cuenta exige marcar la declaración de mayoría de edad` -- `src/lib/privacyCopy.ts src/components/AuthGate.tsx src/styles/global.css src/context/AppContext.tsx src/services/api.ts tests/support/fakeVaultServer.ts tests/registro-mayoria-edad.test.tsx tests/api-contrato-cuenta.test.ts tests/integracion-cuenta-derechos.test.ts tests/account-gateway-orden.test.ts tests/beta-cerrada.test.tsx e2e/cuenta-contrato.e2e.ts e2e/acceso-y-cuenta.e2e.ts`

## Verificación final (la registra el arquitecto)

```
~/bin/carga-segura rme-final -- npx vitest run
~/bin/carga-segura rme-build -- npm run build
~/bin/carga-segura rme-e2e-todo -- npx playwright test
~/bin/carga-segura rme-tsc-final -- npx tsc --noEmit
```

Capturas de la pantalla de registro con el error, a 1280 y 390 px, claro y oscuro, en el informe de cierre.

## Fuera de alcance

- Pedir la declaración a cuentas creadas antes (la API las deja con `adult_declared_at` nulo): otra decisión.
- Enlazar el texto de los términos de servicio desde la casilla: la PWA no tiene hoy una página de términos.
- Verificación documental de edad: César decidió que basta la declaración.

PLAN_LISTO
