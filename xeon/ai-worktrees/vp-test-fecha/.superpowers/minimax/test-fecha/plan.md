# Plan — test-fecha: `gestionFormulariosFaltantes.test.jsx` depende del reloj real

Rama `bugfix/claude-test-fecha-formularios-20261127` (base develop `83a742a5`). Solo cambia UN archivo de test;
ningún código de producción.

## Diagnóstico

**Reproducido** el 27-nov-2026 15:00 -03 en este worktree:

```
env -C app npx vitest run tests/unit/gestionFormulariosFaltantes.test.jsx
→ Test Files 1 failed (1) · Tests 2 failed | 1 passed (3)
  - «abre con ventana completa y muestra faltantes que devuelve la API»  (:33) expected "vi.fn()" to be called with [ 'Form0000000000000001', true ]
  - «tras configurar y guardar, los faltantes de la API se borran…»      (:58) Unable to find an element with the text: Falta una ventana válida
```

Causa:

- `app/tests/unit/gestionFormulariosFaltantes.test.jsx:29` y `:46` siembran `cierraEn: "2026-11-27T13:00:00-03:00"`.
  El archivo no fija el reloj (ni `useFakeTimers` ni `setSystemTime`).
- `app/src/components/GestionFormularios.jsx:208` calcula `faltantesSinFeria(formulario, Date.now())` en cada render.
- `app/src/lib/aperturaInscripciones.js:26` (`validarVentana`): `else if (cierraMs <= ahoraMs) errores.cierraEn = "El cierre ya pasó"`.
  Desde las 13:00 del 27-nov hay un faltante local → `bloqueado = true` (`GestionFormularios.jsx:210`) → el clic en
  «Abrir Navidad» no llama a `cliente.cambiarEstado` → los dos tests fallan. El componente está bien: es el test el
  que caducó.

Comprobación de la causa con un reloj simulado (setup de vitest que desplaza solo `Date`, en el scratchpad, no en el
repo): con el reloj un día atrás el archivo original da **3 passed**; con el reloj real o adelantado, **2 failed**.

### Barrido de otras «bombas de tiempo» (resultado: no hay más)

Método: `grep` de fechas literales entre 2026-11 y 2027-12 (`202(6-1[12]|7-[01][0-9])-DD`, `Date.UTC(2026, 10|11…)`,
`2027,`) en `app/tests` y `app/functions/tests` → 274 archivos. Los unitarios se corrieron con el reloj real
desplazado +4, +12, +35, +200 y +400 días (y también sin desplazar):

| Conjunto | Archivos / tests | Fallos en +0, +4, +12, +35, +200, +400 días |
|---|---|---|
| `app/tests/unit` con literales 2026-11…2027-12 | 202 / 2084 | solo los 2 de `gestionFormulariosFaltantes.test.jsx`, idénticos en los seis puntos |
| `app/tests/unit` con literales anteriores o `Date.UTC(`/`new Date(20…` (solo +400) | 25 / 252 | 0 |
| `app/functions/tests/unit` con literales (+35 y +400) | 13 / 257 | 0 |

Los citados en el encargo **no dependen del reloj real** y NO se tocan:

- `tests/unit/espejoApertura.test.js:11` (`cierraEn` 2026-11-30): `escrituraAperturaEspejo` no consulta el reloj; pasa a +400 días.
- `tests/unit/inscritosAuditoria.test.js:165`: solo ejercita `onCerrar` y la bitácora; pasa a +400 días.
- `tests/unit/programarInscripciones.test.jsx:39,197-198`: inyecta el reloj por prop (`:11`, `ahora: Date.parse("2026-11-08T15:00:00Z")`;
  `ProgramarInscripciones.jsx:13-17,53,82`); pasa a +400 días.
- `tests/reglas/espejoConfiguracion.rules.test.js:26` y `aperturaSoloApi.rules.test.js:21`: `firestore.rules` no compara
  `abreEn`/`cierraEn` con `request.time` (solo aparecen en el comentario de `:1807`); son cadenas opacas para las reglas.

Sin emulador (por código, no se ejecutaron): las reglas solo comparan `request.time` con `config/dia` (sembrado con el
reloj real en `tests/helpers/cierre.js:17-22`), `expira` de reservas/autorizaciones y marcas `== request.time`. Las únicas
fechas literales futuras con tipo `Timestamp` son las reservas `uid: "bloqueo-administrativo"` con `expira`
2026-12-31 (`tests/reglas/bloqueoPuestos.rules.test.js:118`, `functions/tests/integracion/bloqueoPuestos.test.js:25`,
`gestionarBloqueo.test.js:9`): no vencen como bomba porque reglas (`firestore.rules:1453-1457`) y funciones
(`src/lib/bloqueoPuestos.js:125-126,141`) deciden por el `uid`, no por `expira` (el propio test de reglas `:187-191`
la vence a mano y espera lo mismo). Los demás literales de `tests/reglas` y `functions/tests/integracion` son datos
(`fechaPago`, `fechaRetiro`, `agendaPagos`, filtros de reportes, `fechaInicio` de plantillas) que ni reglas ni funciones
comparan con el reloj (`reportes.js` y `plantillas/*.js` solo usan `ahora()` para frecuencia y `createdAt`).

Límites del barrido, dichos tal cual: (1) `functions/tests/unit/resumenDisparadores.test.js` y `resumenPublico.test.js`
no cargaron en este worktree (falta `firebase-admin`, no hay `app/functions/node_modules`); sus literales (2026-11-23 y
-25) ya están en el pasado y hoy pasan en develop, así que no pueden vencer; (2) `tests/reglas` y
`functions/tests/integracion` se revisaron por lectura, no con reloj simulado (no hay `libfaketime` en la máquina);
(3) los ~324 archivos unitarios sin fechas literales no se corrieron desplazados.

### Tests preexistentes que fijan el comportamiento que cambia

Ninguno fuera del propio archivo: `grep -rn "gestionFormulariosFaltantes"` en el repo (sin `node_modules`) no devuelve
nada, y ningún test lee este archivo con `readFileSync`. No cambia código de producción, así que no hay tests de
código fuente (regex sobre `src/`) afectados.

## Patrones de diseño (Refactoring Guru)

No aplica ningún patrón GoF: es higiene de tests. Se elimina el *smell* de dependencia oculta de un global no
determinista (el reloj) fijándolo en el arreglo del test, con el mismo recurso que ya usa el repo
(`tests/unit/jornadaVencida.test.js:55-60`: `vi.useFakeTimers({ toFake: ["Date"] })` + `vi.setSystemTime(...)` en
`beforeEach` y `vi.useRealTimers()` en `afterEach`). No se introduce un helper nuevo (`fijarReloj` no existe en el repo
y un solo uso no lo justifica) ni se inyecta el reloj en `GestionFormularios` (sería tocar producción).

Por qué reloj fijo y no fechas relativas a `Date.now()`: se falsea **solo `Date`**; `setTimeout`/`setInterval` siguen
reales, así que `findBy*` y `waitFor` de Testing Library funcionan igual (comprobado: 4/4 en verde). Las fechas
relativas mantendrían el test dependiente del reloj y de la zona horaria.

## Tarea 1 — Reloj fijo en `gestionFormulariosFaltantes.test.jsx`

Constructor: haiku

**Archivo a tocar (único):** `app/tests/unit/gestionFormulariosFaltantes.test.jsx`. No tocar `app/src/**`.

**Rojo:** ya existe — los 2 tests de `:28` y `:45` fallan hoy (ver Diagnóstico). Confirmarlo con el comando de
verificación ANTES de editar (`--rojo`): debe dar `2 failed | 1 passed`.

**Cambios exactos:**

1. Línea 2, añadir `beforeEach` al import:

```js
import { describe, it, expect, vi, beforeEach, afterEach } from "vitest";
```

2. Reemplazar la línea 16 (`afterEach(cleanup);`) por:

```js
// Reloj fijo: GestionFormularios evalúa la ventana con `faltantesSinFeria(formulario, Date.now())`. Con el reloj
// real, estos tests empezaron a fallar el 27-nov-2026 a las 13:00 (hora del `cierraEn` de la fixture): «El cierre ya pasó».
// Solo se falsea `Date` (mismo patrón que jornadaVencida.test.js): `findBy*` y `waitFor` necesitan los timers reales.
const AHORA = new Date("2026-11-20T12:00:00-03:00");
beforeEach(() => { vi.useFakeTimers({ toFake: ["Date"] }); vi.setSystemTime(AHORA); });
afterEach(() => { cleanup(); vi.useRealTimers(); });
```

3. Añadir, como último `it` dentro del `describe("formularios sin feria", …)` (después del test «tras configurar y
   guardar…», antes del `});` final), el test que fija a propósito el comportamiento que antes rompía por accidente:

```js
  // El comportamiento que antes rompía la suite por accidente, ahora fijado a propósito.
  it("con el plazo de cierre vencido, «Abrir» queda bloqueado y lo dice en texto", async () => {
    vi.setSystemTime(new Date("2026-11-27T13:00:00-03:00"));
    const vencida = { ...FORM, abreEn: "2026-11-09T00:00:00-03:00", cierraEn: "2026-11-27T13:00:00-03:00" };
    const api = cliente({ listar: vi.fn(async () => ({ ok: true, formularios: [vencida] })) }); render(<GestionFormularios cliente={api} modo="sanctum" />);
    const fila = await screen.findByText("Navidad").then((n) => n.closest("tr"));
    expect(within(fila).getByRole("button", { name: "Abrir Navidad" }).getAttribute("aria-disabled")).toBe("true");
    expect(fila.textContent).toContain("El cierre ya pasó");
    fireEvent.click(within(fila).getByRole("button", { name: "Abrir Navidad" }));
    expect(api.cambiarEstado).not.toHaveBeenCalled();
  });
```

No cambiar nada más: los tres tests existentes y sus fixtures (`cierraEn: "2026-11-27T13:00:00-03:00"` en `:29` y
`:46`) quedan como están; con `AHORA` = 20-nov la ventana 9-nov → 27-nov está abierta.

**Aceptación:**

- El archivo queda con 4 tests y los 4 pasan.
- `grep -c 'toFake: \["Date"\]' app/tests/unit/gestionFormulariosFaltantes.test.jsx` → `1`; `vi.useRealTimers()` en el `afterEach`.
- `git diff --stat` muestra solo `app/tests/unit/gestionFormulariosFaltantes.test.jsx`.

**Verificación:**

```
env -C app npx vitest run tests/unit/gestionFormulariosFaltantes.test.jsx
```

Esperado: `Test Files 1 passed (1) · Tests 4 passed (4)`. (El arquitecto lo comprobó con el archivo resultante en una
copia temporal: 4/4 con el reloj real y 4/4 con el reloj a +400 días.)

Commit local: `git commit --only -- app/tests/unit/gestionFormulariosFaltantes.test.jsx`, mensaje en español con el
porqué (p. ej. «test: fija el reloj en gestionFormulariosFaltantes; el cierre del 27-nov venció y rompía la suite»).
Sin atribución a IA.

## Verificación final

```
env -C app npx vitest run tests/unit/gestionFormulariosFaltantes.test.jsx
env -C app npm run test:unit
env -C app npm run build
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

- No se toca `src/lib` compartido → no corre `copiarCompartido.mjs --verificar`.
- No se tocan reglas ni funciones → no se levanta ningún emulador (nada de `flock`).
- `test:unit` completo debe quedar sin fallos: el barrido muestra que estos 2 eran los únicos que dependían de la fecha.

## Fuera de alcance

- Código de producción: `GestionFormularios.jsx` sigue llamando a `Date.now()`; inyectar el reloj por prop (como
  `ProgramarInscripciones`) sería una mejora aparte.
- Los tests citados que ya fijan o inyectan el reloj, o cuyas fechas no se comparan con el reloj (`espejoApertura`,
  `inscritosAuditoria`, `programarInscripciones`, reglas `espejoConfiguracion`/`aperturaSoloApi`, reservas
  `bloqueo-administrativo`): no se tocan.
- Un guardia permanente contra bombas de tiempo (setup de vitest o job de CI que corra la suite con el reloj
  adelantado, o instalar `libfaketime` en el Xeon para las suites con emulador): decisión de César.
- `app/e2e` (sin literales con hora en el rango), push, PR y CI.

PLAN_LISTO
