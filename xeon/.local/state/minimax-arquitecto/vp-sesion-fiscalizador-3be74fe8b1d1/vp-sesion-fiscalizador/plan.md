# Plan vp-sesion-fiscalizador — sesión diaria del Fiscalizador y cierre remoto de sesiones

**Zona sensible: sí (sesiones/auth). Construye: sonnet (`CONSTRUCTOR_MODELO=sonnet bash /home/cesar/Dev/reports/seguridad-octubre-2026/continuacion-20261026/claude-api-construye.sh vp-sesion-fiscalizador`), NUNCA MiniMax. Revisión de otra casa (agy) antes de fusionar.**

Repo: `venta-puestos` (Graneros-Municipalidad). Worktree `/home/cesar/ai-worktrees/vp-sesion-fiscalizador`, rama
`feature/claude-vp-sesion-fiscalizador-20261206`, base `graneros/develop` 22480c28. Va a producción mañana temprano.

## Docker permitido: no

> **REGLA: `verificacion.txt` SOLO ANEXAR** (lo escribe únicamente `verificar.sh`; nunca `tee`, `>`, ni edición a
> mano). **Si una salida no coincide con la «esperada medida» de este plan: escribir `bloqueo.md` con el comando y la
> salida, y PARAR.** No improvisar, no tocar tests para que pasen, no tocar `firestore.rules`.

Todos los comandos se corren desde la raíz del worktree con
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-sesion-fiscalizador <N|final> [--rojo] '<cmd>'`.
Nunca `cd X && …` (el hook lo bloquea): usar `env -C <dir>`, `npm --prefix`, `git -C`. Commit local por tarea con
`git commit --only -- <rutas>` (mensaje en español, sin atribución a IA). Sin push, sin merge.

## Objetivo

1. El rol `inspector` (rótulo visible «Fiscalizador») **no** cierra por inactividad; su sesión vence a las 23:59:59
   America/Santiago del día de su inicio de sesión (primer instante del día siguiente). Los demás roles siguen con
   `AUTH_IDLE_TIMEOUT_MS` = 60 min.
2. Cierre remoto: un Superadmin cierra desde el panel de usuarios todas las sesiones de otro usuario (teléfono perdido):
   `revokeRefreshTokens(uid)` + marca `sesion_valida_desde` + bitácora, autorizado en el servidor.

## Diagnóstico (con evidencia)

- **Rol**: sale de la ficha Firestore `usuarios/{uid}.rol`, no de custom claims (no hay `setCustomUserClaims` en el
  repo). `app/src/hooks/useAuth.js:134` y `:212` (`datosUsuario.rol`). El Fiscalizador es el rol guardado
  `inspector`: `app/src/lib/permisos.js:10,35` (`inspector: "Fiscalizador"`), `:65` (solo `fiscalizar`). La PWA de
  fiscalización es `/verificar/` (no `/terreno`): `app/src/pages/verificar.astro:1-15`,
  `app/public/manifest-fiscalizacion.json:7` (`start_url: "/verificar/"`); `AuthGuard` envuelve `Fiscalizacion`.
  Decisión: la política se elige por **rol** (`inspector`), no por ruta: el inspector solo puede fiscalizar, y por
  ruta un inspector que abra `/` quedaría con otra política.
- **Inactividad hoy**: `app/src/lib/sesion.js:5-6` (60 min, «No hay tope absoluto»); se instala para todos en
  `app/src/components/AuthGuard.jsx:417-429` (`vigilarInactividad`, deps `[user?.uid]`, sin mirar el rol).
- **«Día del login»**: se cuenta desde `authTime` del ID token (`user.getIdTokenResult()).authTime`, string UTC;
  documentado por Firebase como la hora en que el usuario se autenticó, no la del último refresco). Es robusto porque
  el ID token lo firma Google: el cliente no puede cambiar `auth_time` sin volver a autenticarse (contraseña + segundo
  factor, `ROLES_OPERADORES_MFA` incluye `inspector`, `app/src/lib/mfa.js:17`). `user.metadata.lastSignInTime` no
  sirve: es metadato del usuario, no del token. Límite honesto: el tope de medianoche se aplica en el cliente
  (con `Date.now()` del equipo); no hay tope en el servidor sin tocar reglas. Lo que sí corta en el servidor es el
  cierre remoto (punto siguiente).
- **Cambio de horario**: Chile cambia a las 24:00 (medido con el tzdata de Node 22.23.4: 2026-04-05T03:00Z pasa a
  23:00 UTC-4 → el 4-abr-2026 dura 25 h; 2026-09-06T04:00Z salta a 01:00 UTC-3 → el 6-sep-2026 dura 23 h). Por eso
  el vencimiento se calcula buscando con `Intl.DateTimeFormat(…, { timeZone: "America/Santiago" })` el primer
  instante cuya fecha calendario cambia, sin offsets fijos.
- **Revocación: ya existe casi todo (no duplicar)**:
  - Cliente: `AuthGuard.jsx:431-484` fuerza `user.getIdToken(true)` cada `AUTH_ACTIVE_CHECK_INTERVAL_MS` = 5 min
    (`sesion.js:13`) y cierra con `ESTADOS_SESION.REVOCADA` si el error es `auth/user-token-expired`,
    `auth/id-token-revoked` o `auth/user-disabled` (`sesion.js:28-41`). Tras `revokeRefreshTokens` el refresco falla
    con `auth/user-token-expired` → el teléfono queda fuera en ≤ 5 min con la app abierta; si estaba cerrada, el SDK
    no puede refrescar al reabrir. **No hace falta cambiar el cliente para detectarla.**
  - Servidor: `usuarios/{uid}.sesion_valida_desde` (segundos) + `auth_time` del token: `app/firestore.rules:53-60`
    (`sesionVigente`, ya en develop) y `app/functions/src/sesion.js` (`exigirSesionVigente`). La marca la escribe
    `marcarSesionValidaDesde` (`app/functions/src/usuarios/sesionPropia.js:27-41`). Con la marca, Firestore rechaza
    **al instante** el ID token ya emitido (no espera a que venza la hora).
  - `adminGuardarUsuario` ya revoca al desactivar/eliminar/cambiar rol (`adminGuardarUsuario.js:249-254`) y tiene el
    patrón de acción sin cambio de ficha `restablecerSegundoFactor` (`:217`, `nucleo.js:15,137,207-213,305`).
  - Rama `vp-codigos-servidor` (`emitirCodigoAutorizacion`, `sesionGuardia`, sin fusionar): toca
    `functions/src/index.js`, `permisos.js`, `useFirestore.js` y tests de reglas. **Este plan no toca ninguno de esos
    archivos**: no agrega callable nueva (reutiliza `adminGuardarUsuario`), así que no choca con su `index.js` ni con
    `sesionGuardia.test.js`.
- **Decisión de diseño del cierre remoto**: acción nueva `cerrarSesiones` dentro de la callable existente
  `adminGuardarUsuario` (no función nueva): hereda App Check, MFA administrativo (`verificarSesionAdmin`,
  `nucleo.js:113-130`), `exigirSesionVigente` del actor, idempotencia y la bitácora `historial` en la misma
  transacción. Permiso: `gestionar_usuarios` (hoy **solo `devs`/Superadmin**, `permisos.js:86`) + mismo municipio +
  nunca la propia cuenta. «Admin» en el pedido de César = quien gestiona usuarios (Superadmin); abrirlo al rol
  `admin` exigiría abrirle la pantalla de usuarios: fuera de alcance (ver avisos).
- **Reglas**: **no se tocan**. La bitácora la escribe el Admin SDK (no pasa por reglas); el tipo nuevo es
  `escritor: "servidor"`.
- **Despliegue**: ver sección «Despliegue». El pipeline publica `hosting,firestore:rules` en un mismo paso
  (`.github/workflows/ci-cd.yml:774`) y las funciones en otro posterior (`DEPLOY_FUNCTIONS`).

## Tarea 0 — Dependencias (sin commit)

```
npm --prefix app ci --no-audit --no-fund --ignore-scripts
npm --prefix app/functions ci --no-audit --no-fund
```
Esperado medido: ambos salen 0. (No va a `verificacion.txt`; no hay nada que commitear.)

## Tarea 1 — Sesión diaria del Fiscalizador (`sesion.js` + `AuthGuard.jsx`)

Archivos: `app/tests/unit/sesionDiaria.test.js` (nuevo), `app/src/lib/sesion.js`, `app/src/components/AuthGuard.jsx`.

### 1.1 Test (crear EXACTAMENTE este archivo)

`app/tests/unit/sesionDiaria.test.js`:

```js
// vp-sesion-fiscalizador: el Fiscalizador (rol `inspector`) no cierra por inactividad; su sesión vence al terminar,
// en America/Santiago, el día calendario de su inicio de sesión (`authTime` del ID token). Los demás roles siguen
// con 60 minutos de inactividad.
import { afterEach, describe, expect, it, vi } from "vitest";
import {
  AUTH_IDLE_TIMEOUT_MS,
  ROL_SESION_DIARIA,
  finDelDiaSantiago,
  venceSesionDiaria,
  vigilarSesion,
} from "../../src/lib/sesion.js";

const ms = (iso) => Date.parse(iso);
const MIN = 60 * 1000;
const HORA = 60 * MIN;

function superficie() {
  return {
    addEventListener: vi.fn(),
    removeEventListener: vi.fn(),
    setTimeout: (...a) => setTimeout(...a),
    clearTimeout: (...a) => clearTimeout(...a),
    setInterval: (...a) => setInterval(...a),
    clearInterval: (...a) => clearInterval(...a),
  };
}

function vigilar({ rol, inicio, authTime = inicio, falla = false }) {
  vi.useFakeTimers();
  vi.setSystemTime(inicio);
  const onExpire = vi.fn();
  const onFinDeDia = vi.fn();
  const detener = vigilarSesion({
    rol,
    obtenerAuthTimeMs: () => (falla ? Promise.reject(new Error("sin red")) : Promise.resolve(authTime)),
    onExpire,
    onFinDeDia,
    target: superficie(),
    almacen: null,
    ahora: () => Date.now(),
    monotonico: () => Date.now(),
  });
  return { onExpire, onFinDeDia, detener };
}

describe("finDelDiaSantiago: primer instante del día siguiente en America/Santiago", () => {
  it("día normal (verano, UTC-3): inicio 08:00 → vence a las 00:00 del día siguiente", () => {
    expect(finDelDiaSantiago(ms("2026-12-07T11:00:00Z"))).toBe(ms("2026-12-08T03:00:00Z"));
  });
  it("inicio a las 23:50 → vence 10 minutos después", () => {
    const inicio = ms("2026-12-08T02:50:00Z");
    expect(finDelDiaSantiago(inicio) - inicio).toBe(10 * MIN);
  });
  it("día de 25 h (fin del horario de verano, 4-abr-2026): vence a las 24:00 de la hora ya atrasada", () => {
    const comienzo = ms("2026-04-04T03:00:00Z"); // 00:00 del 4-abr (UTC-3)
    expect(finDelDiaSantiago(comienzo)).toBe(ms("2026-04-05T04:00:00Z"));
    expect(finDelDiaSantiago(comienzo) - comienzo).toBe(25 * HORA);
    // 22:30 (UTC-3) del 4-abr: quedan 2 h 30, no 1 h 30 (la hora 23 se repite).
    expect(finDelDiaSantiago(ms("2026-04-05T01:30:00Z"))).toBe(ms("2026-04-05T04:00:00Z"));
  });
  it("día de 23 h (inicio del horario de verano, 6-sep-2026, empieza a la 01:00)", () => {
    const comienzo = ms("2026-09-06T04:00:00Z");
    expect(finDelDiaSantiago(comienzo) - comienzo).toBe(23 * HORA);
  });
});

describe("venceSesionDiaria", () => {
  it("un authTime inválido no da vencimiento (se cae a la inactividad)", () => {
    for (const x of [undefined, null, NaN, 0, -1, "1765105200000", Infinity]) expect(venceSesionDiaria(x)).toBeNull();
    expect(venceSesionDiaria(ms("2026-12-07T11:00:00Z"))).toBe(ms("2026-12-08T03:00:00Z"));
  });
});

describe("vigilarSesion", () => {
  afterEach(() => vi.useRealTimers());

  it("el rol de la sesión diaria es `inspector` (rótulo «Fiscalizador»)", () => {
    expect(ROL_SESION_DIARIA).toBe("inspector");
  });

  it("Fiscalizador: sigue dentro tras 3 h sin actividad", async () => {
    const v = vigilar({ rol: "inspector", inicio: ms("2026-12-07T11:00:00Z") });
    await vi.advanceTimersByTimeAsync(3 * HORA);
    expect(v.onExpire).not.toHaveBeenCalled();
    expect(v.onFinDeDia).not.toHaveBeenCalled();
    v.detener();
  });

  it("Fiscalizador: queda fuera a las 00:00 de Santiago, una sola vez", async () => {
    const v = vigilar({ rol: "inspector", inicio: ms("2026-12-07T11:00:00Z") });
    await vi.advanceTimersByTimeAsync(ms("2026-12-08T03:00:00Z") - ms("2026-12-07T11:00:00Z") - MIN);
    expect(v.onFinDeDia).not.toHaveBeenCalled();
    await vi.advanceTimersByTimeAsync(2 * MIN);
    expect(v.onFinDeDia).toHaveBeenCalledTimes(1);
    await vi.advanceTimersByTimeAsync(HORA);
    expect(v.onFinDeDia).toHaveBeenCalledTimes(1);
    expect(v.onExpire).not.toHaveBeenCalled();
    v.detener();
  });

  it("Fiscalizador que entra a las 23:50: fuera 10 minutos después", async () => {
    const v = vigilar({ rol: "inspector", inicio: ms("2026-12-08T02:50:00Z") });
    await vi.advanceTimersByTimeAsync(9 * MIN);
    expect(v.onFinDeDia).not.toHaveBeenCalled();
    await vi.advanceTimersByTimeAsync(2 * MIN);
    expect(v.onFinDeDia).toHaveBeenCalledTimes(1);
    v.detener();
  });

  it("Fiscalizador: el vencimiento se cuenta desde authTime, no desde que se abrió la app", async () => {
    // Inició sesión ayer a las 20:00 y abre la PWA hoy a las 07:00: fuera al primer chequeo.
    const v = vigilar({ rol: "inspector", inicio: ms("2026-12-08T10:00:00Z"), authTime: ms("2026-12-07T23:00:00Z") });
    await vi.advanceTimersByTimeAsync(31 * 1000);
    expect(v.onFinDeDia).toHaveBeenCalledTimes(1);
    v.detener();
  });

  it("otro rol: fuera a los 60 minutos de inactividad", async () => {
    const v = vigilar({ rol: "vendedor", inicio: ms("2026-12-07T11:00:00Z") });
    await vi.advanceTimersByTimeAsync(AUTH_IDLE_TIMEOUT_MS - MIN);
    expect(v.onExpire).not.toHaveBeenCalled();
    await vi.advanceTimersByTimeAsync(MIN);
    expect(v.onExpire).toHaveBeenCalledTimes(1);
    expect(v.onFinDeDia).not.toHaveBeenCalled();
    v.detener();
  });

  it("Fiscalizador sin authTime legible: falla hacia lo restrictivo (60 min de inactividad)", async () => {
    const v = vigilar({ rol: "inspector", inicio: ms("2026-12-07T11:00:00Z"), falla: true });
    await vi.advanceTimersByTimeAsync(AUTH_IDLE_TIMEOUT_MS);
    expect(v.onExpire).toHaveBeenCalledTimes(1);
    v.detener();
  });

  it("detener antes de que llegue authTime no deja vigilancia viva", async () => {
    const v = vigilar({ rol: "inspector", inicio: ms("2026-12-08T02:50:00Z") });
    v.detener();
    await vi.advanceTimersByTimeAsync(HORA);
    expect(v.onFinDeDia).not.toHaveBeenCalled();
    expect(v.onExpire).not.toHaveBeenCalled();
  });
});
```

Rojo:
```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-sesion-fiscalizador 1 --rojo 'env -C app npx vitest run tests/unit/sesionDiaria.test.js'
```
Esperado medido: el comando sale 1 con `Tests  13 failed (13)` (los imports no existen); `verificar.sh` sale 0.

### 1.2 Implementación

**`app/src/lib/sesion.js`**: cambiar el comentario de la línea 5 a
`/** 60 minutos exactos sin interacción: no se configura por entorno. Sin tope absoluto salvo el rol de sesión diaria. */`
y AGREGAR al final del archivo exactamente esto (no tocar nada más del archivo):

```js

/**
 * Rol con sesión diaria (rótulo «Fiscalizador»): trabaja en terreno con el teléfono en el bolsillo, así que no cierra
 * por inactividad; su sesión vence al terminar, en America/Santiago, el día calendario de su inicio de sesión.
 */
export const ROL_SESION_DIARIA = "inspector";
export const ZONA_SESION_DIARIA = "America/Santiago";
/** Cada cuánto se compara la hora con el vencimiento (además de al volver la pestaña a primer plano). */
export const AUTH_DAY_CHECK_INTERVAL_MS = 30 * 1000;
/** Cota segura: ningún día calendario dura más de 25 h. */
const DIA_MAXIMO_MS = 26 * 60 * 60 * 1000;

let formatoDia = null;
const diaEnZona = (ms) => {
  formatoDia ??= new Intl.DateTimeFormat("en-CA", { timeZone: ZONA_SESION_DIARIA, year: "numeric", month: "2-digit", day: "2-digit" });
  return formatoDia.format(ms);
};

/**
 * Primer instante (ms) del día calendario siguiente, en America/Santiago, al de `ms`. Busca el cambio de fecha con
 * Intl en vez de sumar un desfase fijo: así respeta los días de 23 h y de 25 h del cambio de horario.
 */
export function finDelDiaSantiago(ms) {
  const dia = diaEnZona(ms);
  let mismoDia = ms;
  let otroDia = ms + DIA_MAXIMO_MS;
  while (otroDia - mismoDia > 1) {
    const medio = Math.floor((mismoDia + otroDia) / 2);
    if (diaEnZona(medio) === dia) mismoDia = medio;
    else otroDia = medio;
  }
  return otroDia;
}

/** Vencimiento (ms) de la sesión diaria para un `authTime` en ms; null si no es un instante válido. */
export function venceSesionDiaria(authTimeMs) {
  if (typeof authTimeMs !== "number" || !Number.isFinite(authTimeMs) || authTimeMs <= 0) return null;
  return finDelDiaSantiago(authTimeMs);
}

/** Llama onExpire() UNA vez cuando `ahora()` alcanza `venceEn`. Devuelve su limpiador. */
export function vigilarFinDeDia({ venceEn, onExpire, ahora = () => Date.now(), target }) {
  const superficie = target ?? (typeof window === "undefined" ? null : window);
  if (!superficie || typeof onExpire !== "function") return () => {};
  let detenido = false;
  const revisar = () => {
    if (detenido || ahora() < venceEn) return;
    detenido = true;
    onExpire();
  };
  // El intervalo se congela con el teléfono dormido: al volver a primer plano se revisa de inmediato.
  const intervalo = superficie.setInterval(revisar, AUTH_DAY_CHECK_INTERVAL_MS);
  superficie.addEventListener("visibilitychange", revisar);
  revisar();
  return () => {
    detenido = true;
    superficie.clearInterval(intervalo);
    superficie.removeEventListener("visibilitychange", revisar);
  };
}

/**
 * Elige la vigilancia según el rol. `inspector`: vence al terminar el día de `obtenerAuthTimeMs()` (el `authTime`
 * del ID token: lo firma Firebase y solo cambia al volver a autenticarse) y llama onFinDeDia(). Si authTime no se
 * puede leer, cae a la inactividad de 60 min (lo más restrictivo). Los demás roles: `vigilarInactividad`.
 */
export function vigilarSesion({ rol, obtenerAuthTimeMs, onFinDeDia, ...inactividad }) {
  if (rol !== ROL_SESION_DIARIA) return vigilarInactividad(inactividad);
  let cancelado = false;
  let detener = null;
  const porInactividad = () => {
    if (!cancelado) detener = vigilarInactividad(inactividad);
  };
  Promise.resolve()
    .then(() => obtenerAuthTimeMs())
    .then((authTimeMs) => {
      if (cancelado) return;
      const venceEn = venceSesionDiaria(authTimeMs);
      if (venceEn === null) return porInactividad();
      detener = vigilarFinDeDia({ venceEn, onExpire: onFinDeDia, ahora: inactividad.ahora, target: inactividad.target });
      return undefined;
    }, porInactividad);
  return () => {
    cancelado = true;
    detener?.();
  };
}
```

**`app/src/components/AuthGuard.jsx`**:
- En el import de `../lib/sesion.js` (líneas 31-37) reemplazar `vigilarInactividad,` por `vigilarSesion,` (ya no se
  usa `vigilarInactividad` en este archivo; comprobar con grep).
- Reemplazar el efecto de las líneas 417-429 (desde `// No hay expiración absoluta` hasta su `}, [user?.uid]);`) por:

```jsx
  // Sin expiración absoluta salvo el Fiscalizador: los demás roles cierran tras 60 minutos de inactividad real. El
  // Fiscalizador (`inspector`) no cierra por inactividad; su sesión vence al terminar, en America/Santiago, el día de su
  // inicio de sesión (`authTime` del ID token). Ver `vigilarSesion` en lib/sesion.js.
  useEffect(() => {
    if (!user?.uid) return undefined;
    setAvisoInactividad(false);
    // Identifica el inicio de sesión; no se usa como hora (es del servidor y el reloj del equipo puede diferir).
    marcarInicioSesion({ marcaLogin: `${user.uid}:${user.metadata?.lastSignInTime ?? ""}` });
    return vigilarSesion({
      rol,
      obtenerAuthTimeMs: async () => Date.parse((await user.getIdTokenResult()).authTime),
      onFinDeDia: () => cerrarPor(ESTADOS_SESION.EXPIRADA, "Tu jornada terminó: la sesión de fiscalización se cierra a medianoche. Inicia sesión nuevamente."),
      onAviso: () => setAvisoInactividad(true),
      onActividad: () => setAvisoInactividad(false),
      onExpire: () => cerrarPor(ESTADOS_SESION.EXPIRADA, "Tu sesión se cerró por inactividad. Inicia sesión nuevamente."),
    });
  }, [user?.uid, rol]);
```
(`rol` ya viene de `useAuth()` en la línea 393.) No tocar el efecto de revocación (431-484).

Verde:
```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-sesion-fiscalizador 1 'env -C app npx vitest run tests/unit/sesionDiaria.test.js tests/unit/sesion.test.js tests/unit/sesionInactividad.test.js tests/unit/sesionReloj.test.js tests/unit/avisoInactividad.test.js'
```
Esperado: sale 0, todos los archivos `passed` (medido: `sesionDiaria.test.js` 13 passed; los otros cuatro ya existían y
pasan en develop).

Commit: `git commit --only -- app/src/lib/sesion.js app/src/components/AuthGuard.jsx app/tests/unit/sesionDiaria.test.js -m "feat(sesión): el Fiscalizador no cierra por inactividad y su sesión vence a medianoche de Santiago"`
(con `git add` previo SOLO del archivo de test nuevo: `git add -- app/tests/unit/sesionDiaria.test.js`).

## Tarea 2 — Acción `cerrarSesiones` en `adminGuardarUsuario` (servidor)

Archivos: `app/functions/tests/unit/cerrarSesiones.test.js` (nuevo), `app/functions/src/usuarios/nucleo.js`,
`app/functions/src/usuarios/adminGuardarUsuario.js`, `app/src/lib/usuarioAdmin.js`, `app/src/lib/tiposEvento.js`,
`app/src/lib/estiloTipoEvento.js`, y las copias `app/functions/compartido/usuarioAdmin.js`,
`app/functions/compartido/tiposEvento.js` (las genera el script, no se editan a mano).

### 2.1 Test (crear EXACTAMENTE este archivo)

`app/functions/tests/unit/cerrarSesiones.test.js`:

```js
// vp-sesion-fiscalizador: `adminGuardarUsuario` con la acción `cerrarSesiones` cierra a distancia las sesiones de
// otro usuario (Fiscalizador con el teléfono perdido): revoca sus refresh tokens, deja la marca
// `sesion_valida_desde` (las reglas rechazan al instante el ID token ya emitido) y escribe la bitácora.
// Unitario, con `db` y `auth` falsos (mismo arnés que usuariosFiscalizador.test.js).
import { describe, it, expect, vi } from "vitest";
import { crearAdminGuardarUsuario } from "../../src/usuarios/adminGuardarUsuario.js";
import { ACCIONES_ADMIN } from "../../src/usuarios/nucleo.js";
import { TIPOS_USUARIO } from "../../compartido/usuarioAdmin.js";
import { TIPOS_EVENTO } from "../../compartido/tiposEvento.js";

class HttpsError extends Error {
  constructor(estado, mensaje, detalles) { super(mensaje); this.code = estado; this.details = detalles; }
}

const VALIDO = "Mon, 07 Dec 2026 15:00:07 GMT";
const VALIDO_SEG = Math.floor(Date.parse(VALIDO) / 1000);

function entorno(fichas = {}, { revocar = async () => {} } = {}) {
  const docs = new Map(Object.entries(fichas));
  const snap = (ruta) => ({ exists: docs.has(ruta), data: () => docs.get(ruta) });
  let n = 0;
  const tx = {
    get: async (ref) => snap(ref.path),
    getAll: async (...refs) => refs.map((r) => snap(r.path)),
    create: (ref, datos) => { if (docs.has(ref.path)) throw new Error("ya existe"); docs.set(ref.path, datos); },
    set: (ref, datos) => { docs.set(ref.path, datos); },
    update: (ref, datos) => { docs.set(ref.path, { ...docs.get(ref.path), ...datos }); },
    delete: (ref) => { docs.delete(ref.path); },
  };
  const db = {
    doc: (path) => ({ path, update: async (d) => docs.set(path, { ...docs.get(path), ...d }) }),
    collection: (nombre) => ({ doc: () => ({ path: `${nombre}/auto${++n}` }) }),
    getAll: async (...refs) => refs.map((r) => snap(r.path)),
    runTransaction: async (fn) => fn(tx),
  };
  const auth = {
    createUser: vi.fn(), deleteUser: vi.fn(), updateUser: vi.fn(),
    revokeRefreshTokens: vi.fn(revocar),
    getUser: vi.fn(async () => ({ tokensValidAfterTime: VALIDO })),
  };
  const log = { info: vi.fn(), warn: vi.fn(), error: vi.fn() };
  const fn = crearAdminGuardarUsuario({
    db, auth, log, HttpsError, FieldValue: { serverTimestamp: () => "MARCA" },
    opciones: () => ({ exigirMfa: false, exigirAppCheck: false }), ahora: () => Date.UTC(2026, 11, 7, 15),
  });
  const llamar = (data, uid = "dev") => fn({ auth: { uid, token: { email: `${uid}@prueba.invalid` } }, data });
  const bitacoras = () => [...docs.entries()].filter(([ruta]) => ruta.startsWith("historial/")).map(([, d]) => d);
  return { docs, auth, log, llamar, bitacoras };
}

const DEV = { rol: "devs", activo: true, nombre: "Dev", email: "dev@prueba.invalid", municipioId: "graneros" };
const FISCAL = { rol: "inspector", activo: true, nombre: "Fiscal Sintético", municipioId: "graneros", feriasAsignadas: ["f1"] };
const CLAVE = "clave-cerrar-000000000000001";
const pedir = (uid = "i1") => ({ accion: "cerrarSesiones", uid, idempotencyKey: CLAVE });
const errorDe = async (promesa) => { try { await promesa; return null; } catch (e) { return e; } };

describe("cerrarSesiones: forma y catálogo", () => {
  it("es una acción admitida, con tipo de bitácora propio escrito por el servidor", () => {
    expect(ACCIONES_ADMIN).toContain("cerrarSesiones");
    expect(TIPOS_USUARIO.usuario_sesiones_cerradas).toBe("Sesiones del usuario cerradas");
    expect(TIPOS_EVENTO.usuario_sesiones_cerradas).toMatchObject({ grupo: "usuarios", escritor: "servidor" });
  });
  it("solo lleva uid: otro campo es `validacion` y no revoca nada", async () => {
    const e = entorno({ "usuarios/dev": DEV, "usuarios/i1": FISCAL });
    const error = await errorDe(e.llamar({ ...pedir(), datos: {} }));
    expect(error?.details?.codigo).toBe("validacion");
    expect(e.auth.revokeRefreshTokens).not.toHaveBeenCalled();
  });
});

describe("cerrarSesiones: autorización en el servidor", () => {
  it("sin permiso de gestionar usuarios (admin, vendedor, fiscalizador) → permission-denied, sin revocar ni bitácora", async () => {
    const actores = [
      { rol: "admin", activo: true, municipioId: "graneros", permisos: ["gestion_ferias", "historial", "ventas"] },
      { rol: "vendedor", activo: true, municipioId: "graneros", feriasAsignadas: ["f1"] },
      { rol: "inspector", activo: true, municipioId: "graneros", feriasAsignadas: ["f1"] },
    ];
    for (const actor of actores) {
      const e = entorno({ "usuarios/dev": actor, "usuarios/i1": FISCAL });
      const error = await errorDe(e.llamar(pedir()));
      expect(error?.code, actor.rol).toBe("permission-denied");
      expect(e.auth.revokeRefreshTokens).not.toHaveBeenCalled();
      expect(e.bitacoras()).toHaveLength(0);
      expect(e.docs.get("usuarios/i1").sesion_valida_desde).toBeUndefined();
    }
  });
  it("sin sesión → unauthenticated", async () => {
    const e = entorno({ "usuarios/i1": FISCAL });
    const fn = crearAdminGuardarUsuario({
      db: {}, auth: e.auth, log: e.log, HttpsError, FieldValue: {}, opciones: () => ({ exigirMfa: false, exigirAppCheck: false }),
    });
    const error = await errorDe(fn({ data: pedir() }));
    expect(error?.code).toBe("unauthenticated");
    expect(e.auth.revokeRefreshTokens).not.toHaveBeenCalled();
  });
  it("un superadmin de otro municipio no puede (permission-denied)", async () => {
    const e = entorno({ "usuarios/dev": DEV, "usuarios/i1": { ...FISCAL, municipioId: "rancagua" } });
    expect((await errorDe(e.llamar(pedir())))?.code).toBe("permission-denied");
    expect(e.auth.revokeRefreshTokens).not.toHaveBeenCalled();
  });
  it("no sobre la propia cuenta (failed-precondition)", async () => {
    const e = entorno({ "usuarios/dev": DEV });
    expect((await errorDe(e.llamar(pedir("dev"))))?.code).toBe("failed-precondition");
    expect(e.auth.revokeRefreshTokens).not.toHaveBeenCalled();
  });
  it("usuario inexistente → not-found", async () => {
    const e = entorno({ "usuarios/dev": DEV });
    expect((await errorDe(e.llamar(pedir("nadie"))))?.code).toBe("not-found");
    expect(e.auth.revokeRefreshTokens).not.toHaveBeenCalled();
  });
});

describe("cerrarSesiones: efecto", () => {
  it("con permiso: revoca los refresh tokens, deja sesion_valida_desde, bitácora sin correo y la ficha intacta", async () => {
    const e = entorno({ "usuarios/dev": DEV, "usuarios/i1": FISCAL });
    const r = await e.llamar(pedir());
    expect(r).toMatchObject({ ok: true, accion: "cerrarSesiones", uid: "i1", sesionesCerradas: true });
    expect(e.auth.revokeRefreshTokens).toHaveBeenCalledTimes(1);
    expect(e.auth.revokeRefreshTokens).toHaveBeenCalledWith("i1");
    expect(e.docs.get("usuarios/i1")).toEqual({ ...FISCAL, sesion_valida_desde: VALIDO_SEG });
    const bitacoras = e.bitacoras();
    expect(bitacoras).toHaveLength(1);
    expect(bitacoras[0]).toMatchObject({
      tipo: "usuario_sesiones_cerradas",
      descripcion: "Sesiones del usuario cerradas: Fiscal Sintético",
      usuarioUid: "dev",
    });
    expect(JSON.stringify(bitacoras)).not.toContain("fiscal@");
  });
  it("si Auth falla al revocar: responde sesionesCerradas false, lo registra sin PII y no deja la marca", async () => {
    const e = entorno({ "usuarios/dev": DEV, "usuarios/i1": FISCAL }, { revocar: async () => { throw Object.assign(new Error("x"), { code: "auth/internal-error" }); } });
    const r = await e.llamar(pedir());
    expect(r).toMatchObject({ ok: true, sesionesCerradas: false });
    expect(e.log.warn).toHaveBeenCalledWith("usuario_revocacion_fallida", expect.objectContaining({ uid: "i1", codigoAuth: "auth/internal-error" }));
    expect(e.docs.get("usuarios/i1").sesion_valida_desde).toBeUndefined();
  });
});
```

Rojo:
```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-sesion-fiscalizador 2 --rojo 'env -C app/functions npx vitest run tests/unit/cerrarSesiones.test.js'
```
Esperado medido: el comando sale 1 con `Tests  7 failed | 2 passed (9)` (pasan ya «solo lleva uid» y «sin sesión»,
que son guardas que existen); `verificar.sh` sale 0.

### 2.2 Implementación (cambios exactos)

`app/functions/src/usuarios/nucleo.js`:
1. Línea 15: agregar `"cerrarSesiones"` al final de `ACCIONES_ADMIN`.
2. En `CAMPOS_POR_ACCION` (después de `restablecerSegundoFactor: Object.freeze(["uid"]),`, línea 137):
   `  cerrarSesiones: Object.freeze(["uid"]),`
3. En `autorizarAdmin`, justo después de `const propia = actorUid === solicitud.uid;` (línea 206), es decir DESPUÉS
   de la comprobación de `gestionar_usuarios` y de municipio:
   ```js
     if (solicitud.accion === "cerrarSesiones") {
       if (propia) throw new ErrorAdmin("autoproteccion");
       return;
     }
   ```
4. En `TIPO_POR_ACCION` (después de la línea 305): `  cerrarSesiones: "usuario_sesiones_cerradas",`
5. Actualizar el comentario de cabecera del archivo si enumera acciones (una línea).

`app/functions/src/usuarios/adminGuardarUsuario.js`:
1. Línea 217: `} else if (accion === "restablecerSegundoFactor") {` →
   `} else if (accion === "restablecerSegundoFactor" || accion === "cerrarSesiones") {` (la ficha no cambia).
2. Justo ANTES de `if (accion === "eliminar") respuesta.authEliminada = …` (línea 256), insertar:
   ```js
       if (accion === "cerrarSesiones") {
         const revocado = await intentarAuth("usuario_revocacion_fallida", contexto, () => auth.revokeRefreshTokens(uid), ["auth/user-not-found"]);
         const marcado = revocado && await intentarAuth("usuario_marca_sesion_fallida", contexto, () => marcarSesionValidaDesde({ db, auth, uid, revocado: true, ahora }));
         respuesta.sesionesCerradas = marcado;
       }
   ```
3. Agregar una línea al comentario de cabecera: la acción `cerrarSesiones` revoca las sesiones de OTRO usuario
   (teléfono perdido) y deja `sesion_valida_desde`, después de la transacción (bitácora + idempotencia).

`app/src/lib/usuarioAdmin.js` (`TIPOS_USUARIO`, después de `usuario_segundo_factor_restablecido`):
`  usuario_sesiones_cerradas: "Sesiones del usuario cerradas",`

`app/src/lib/tiposEvento.js` (después de `usuario_segundo_factor_restablecido`, línea 90):
`  usuario_sesiones_cerradas: Object.freeze({ etiqueta: "Sesiones cerradas", grupo: "usuarios", escritor: "servidor" }),`

`app/src/lib/estiloTipoEvento.js` (después de `usuario_segundo_factor_restablecido`, línea 77):
`  usuario_sesiones_cerradas: { icon: "SC", color: "text-aviso", bgColor: "bg-amber-100" },`

`app/tests/unit/tiposEvento.test.js` línea 23 (lista `SOLO_SERVIDOR`): agregar `"usuario_sesiones_cerradas"` al
final del arreglo: `…"puesto_bloqueado", "puesto_desbloqueado", "usuario_sesiones_cerradas"];` (medido: sin esto
falla «los tipos nuevos los escribe solo el servidor y la regla no los acepta», que cuenta los tipos).

Copiar lo compartido (obligatorio: el `predeploy` de functions lo verifica):
```
node app/functions/scripts/copiarCompartido.mjs
```
Esperado medido: `Copiados 33 archivos a functions/compartido.` y quedan modificados solo
`functions/compartido/tiposEvento.js` y `functions/compartido/usuarioAdmin.js`.

Verde:
```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-sesion-fiscalizador 2 'env -C app/functions npx vitest run tests/unit/cerrarSesiones.test.js tests/unit/carrilDUsuarios.test.js tests/unit/usuariosFiscalizador.test.js tests/unit/usuariosNucleo.test.js'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-sesion-fiscalizador 2 'node app/functions/scripts/copiarCompartido.mjs --verificar'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-sesion-fiscalizador 2 'env -C app npx vitest run tests/unit/tiposEvento.test.js'
```
Esperado: ambos salen 0 (medido: `cerrarSesiones.test.js` 9 passed; suite unitaria completa de functions con este
cambio: `Test Files 38 passed (38)`, `Tests 538 passed (538)`).

Commit: `git add -- app/functions/tests/unit/cerrarSesiones.test.js` y
`git commit --only -- app/functions/tests/unit/cerrarSesiones.test.js app/tests/unit/tiposEvento.test.js app/functions/src/usuarios/nucleo.js app/functions/src/usuarios/adminGuardarUsuario.js app/src/lib/usuarioAdmin.js app/src/lib/tiposEvento.js app/src/lib/estiloTipoEvento.js app/functions/compartido/usuarioAdmin.js app/functions/compartido/tiposEvento.js -m "feat(usuarios): cerrar a distancia las sesiones de otro usuario (teléfono perdido), con bitácora"`

## Tarea 3 — Botón «Cerrar sesiones» en la edición del usuario (panel)

Archivos: `app/tests/unit/cerrarSesionesGestionUsuarios.test.js` (nuevo), `app/src/components/GestionUsuarios.jsx`.

### 3.1 Test (crear EXACTAMENTE este archivo)

`app/tests/unit/cerrarSesionesGestionUsuarios.test.js`:

```js
// @vitest-environment jsdom
// vp-sesion-fiscalizador: «Cerrar sesiones» en la edición del usuario (teléfono perdido de un Fiscalizador).
// Mismo arnés que carrilDGestionUsuarios.test.js.
import { describe, it, expect, vi, afterEach, beforeEach } from "vitest";
import * as React from "react";
import { render, cleanup, screen, within, waitFor } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

globalThis.React = React;

const fs = vi.hoisted(() => ({ getDocs: vi.fn(), setDoc: vi.fn(), updateDoc: vi.fn(), deleteDoc: vi.fn() }));
const fn = vi.hoisted(() => ({ llamarFuncion: vi.fn() }));
vi.mock("firebase/firestore", () => ({
  getDocs: (...a) => fs.getDocs(...a), collection: (_db, n) => n, query: (r) => r, orderBy: () => ({}), where: () => ({}),
  updateDoc: (...a) => fs.updateDoc(...a), doc: (_db, col, id) => ({ col, id }), deleteDoc: (...a) => fs.deleteDoc(...a), setDoc: (...a) => fs.setDoc(...a),
}));
vi.mock("firebase/auth", () => ({ sendPasswordResetEmail: vi.fn() }));
vi.mock("../../src/lib/firebase.js", () => ({ db: {}, auth: {}, crearCuentaAuth: vi.fn() }));
vi.mock("../../src/lib/funcionesCliente.js", () => ({ llamarFuncion: (...a) => fn.llamarFuncion(...a) }));
vi.mock("../../src/hooks/useFirestore.js", () => ({ registrarHistorial: vi.fn() }));
vi.mock("../../src/hooks/useAuth.js", () => ({
  useAuth: () => ({ user: { uid: "yo", email: "devs@t.local" }, rol: "devs", sessionState: "autenticada", signOut: vi.fn() }),
}));

const { default: GestionUsuarios } = await import("../../src/components/GestionUsuarios.jsx");

const FISCAL = { id: "i1", data: () => ({ nombre: "Fiscal Ficticio", email: "fiscal@t.local", rol: "inspector", activo: true, feriasAsignadas: [] }) };
const YO = { id: "yo", data: () => ({ nombre: "Yo Mismo", email: "devs@t.local", rol: "devs", activo: true }) };
const BOTON = "Cerrar sesiones";

beforeEach(() => {
  vi.stubEnv("PUBLIC_FUNCIONES_ACTIVAS", "true");
  fs.getDocs.mockImplementation(async (ref) => ({ docs: ref === "usuarios" ? [FISCAL, YO] : [] }));
  fn.llamarFuncion.mockReset();
});
afterEach(() => { cleanup(); vi.unstubAllEnvs(); vi.restoreAllMocks(); });

async function abrirEdicion(u, correo) {
  render(React.createElement(GestionUsuarios));
  await screen.findAllByText("Fiscal Ficticio");
  for (const b of screen.getAllByRole("button", { name: /Cambiar contraseña y datos/ })) {
    await u.click(b);
    const d = screen.getByRole("dialog", { name: "Editar Datos del Usuario" });
    if (within(d).getByLabelText(/^Email/).value === correo) return d;
    await u.click(within(d).getByRole("button", { name: "Cancelar" }));
  }
  throw new Error("no se encontró el usuario en la lista");
}
const llamadas = () => fn.llamarFuncion.mock.calls.filter(([, d]) => d?.accion === "cerrarSesiones");

describe("Cerrar sesiones", () => {
  it("pide confirmación accesible y llama a adminGuardarUsuario con cerrarSesiones y el uid", async () => {
    fn.llamarFuncion.mockResolvedValue({ ok: true, accion: "cerrarSesiones", uid: "i1", sesionesCerradas: true });
    const u = userEvent.setup();
    const d = await abrirEdicion(u, "fiscal@t.local");
    const boton = within(d).getByRole("button", { name: BOTON });
    expect(boton.getAttribute("type")).toBe("button");
    expect(boton.className).toContain("min-h-[44px]");
    await u.click(boton);
    const alerta = screen.getByRole("alertdialog", { name: BOTON });
    expect(alerta.textContent).toContain("Fiscal Ficticio");
    expect(document.activeElement.textContent).toBe("Cancelar");
    expect(fn.llamarFuncion).not.toHaveBeenCalled();
    await u.click(within(alerta).getByRole("button", { name: "Cerrar sesiones" }));
    await waitFor(() => expect(llamadas()).toHaveLength(1));
    const [nombre, datos] = fn.llamarFuncion.mock.calls[0];
    expect(nombre).toBe("adminGuardarUsuario");
    expect(datos).toEqual({ accion: "cerrarSesiones", uid: "i1", idempotencyKey: expect.stringMatching(/^[A-Za-z0-9_-]{16,128}$/) });
    expect(await screen.findByText(/Sesiones de Fiscal Ficticio cerradas/)).toBeTruthy();
  });

  it("si el servidor no alcanzó a revocar, lo dice como error", async () => {
    fn.llamarFuncion.mockResolvedValue({ ok: true, accion: "cerrarSesiones", uid: "i1", sesionesCerradas: false });
    const u = userEvent.setup();
    const d = await abrirEdicion(u, "fiscal@t.local");
    await u.click(within(d).getByRole("button", { name: BOTON }));
    await u.click(within(screen.getByRole("alertdialog")).getByRole("button", { name: "Cerrar sesiones" }));
    expect(await screen.findByText("No se pudieron cerrar las sesiones. Vuelve a intentarlo.")).toBeTruthy();
  });

  it("Esc cierra la confirmación sin llamar a la función; no se ofrece sobre la propia cuenta", async () => {
    const u = userEvent.setup();
    const d = await abrirEdicion(u, "fiscal@t.local");
    await u.click(within(d).getByRole("button", { name: BOTON }));
    await u.keyboard("{Escape}");
    expect(screen.queryByRole("alertdialog")).toBeNull();
    expect(fn.llamarFuncion).not.toHaveBeenCalled();
    await u.click(within(d).getByRole("button", { name: "Cancelar" }));
    for (const b of screen.getAllByRole("button", { name: /Cambiar contraseña y datos/ })) {
      await u.click(b);
      const otro = screen.getByRole("dialog", { name: "Editar Datos del Usuario" });
      if (within(otro).getByLabelText(/^Email/).value === "devs@t.local") {
        expect(within(otro).queryByRole("button", { name: BOTON })).toBeNull();
        return;
      }
      await u.click(within(otro).getByRole("button", { name: "Cancelar" }));
    }
    throw new Error("no se encontró la cuenta propia");
  });
});
```

Rojo:
```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-sesion-fiscalizador 3 --rojo 'env -C app npx vitest run tests/unit/cerrarSesionesGestionUsuarios.test.js'
```
Esperado medido: el comando sale 1 con `Tests  3 failed (3)`; `verificar.sh` sale 0.

### 3.2 Implementación (`app/src/components/GestionUsuarios.jsx`)

1. Después de `const claveFactorRef = useRef(null);` (línea 194):
   ```jsx
     // Cerrar sesiones (teléfono perdido): confirmación y bloqueo propio; clave nueva por pulsación.
     const [confirmarCierre, setConfirmarCierre] = useState(false);
     const [enviandoCierre, setEnviandoCierre] = useState(false);
   ```
2. En `cerrarEdicion` (línea 476), después de `setConfirmarFactor(false);` agregar `setConfirmarCierre(false);`.
3. Justo antes de `const handleEditSubmit = async (e) => {` (línea 517):
   ```jsx
     const confirmarCerrarSesiones = async () => {
       setConfirmarCierre(false);
       const usuario = usuarioEditando;
       if (!usuario || enviandoCierre) return;
       setEnviandoCierre(true);
       try {
         const r = await llamarFuncion("adminGuardarUsuario", { accion: "cerrarSesiones", uid: usuario.id, idempotencyKey: nuevaClaveIdempotencia() });
         if (r?.sesionesCerradas === true) {
           showSnackbar(`Sesiones de ${usuario.nombre} cerradas. Sus equipos quedan fuera en menos de 5 minutos.`, "success");
         } else {
           showSnackbar("No se pudieron cerrar las sesiones. Vuelve a intentarlo.", "error");
         }
       } catch (error) {
         showSnackbar(mensajeAdmin(error), "error");
       } finally {
         setEnviandoCierre(false);
       }
     };

   ```
4. Dentro del mismo bloque `funcionesActivas(...) && usuarioEditando.id !== user?.uid` del botón «Restablecer segundo
   factor», después de su `<p>` de ayuda (línea 1551-1553, «Para quien perdió o cambió el celular…»):
   ```jsx
                     <button
                       type="button"
                       onClick={() => setConfirmarCierre(true)}
                       disabled={enviandoCierre}
                       aria-busy={enviandoCierre ? "true" : undefined}
                       className="mt-3 w-full min-h-[44px] px-4 py-2 bg-red-50 hover:bg-red-100 text-red-800 rounded-lg font-semibold transition-colors text-sm border border-red-200 disabled:opacity-60 disabled:cursor-not-allowed"
                     >
                       Cerrar sesiones
                     </button>
                     <p className="text-xs text-tenue mt-1">
                       Para un teléfono perdido: cierra la sesión en todos sus equipos. Podrá volver a entrar con su contraseña.
                     </p>
   ```
5. Justo antes de `{snackbar && <Snackbar …` (línea 1720):
   ```jsx
         {confirmarCierre && usuarioEditando && (
           <ConfirmModal
             type="warning"
             title="Cerrar sesiones"
             message={`¿Cerrar todas las sesiones de ${usuarioEditando.nombre}?

   Sus equipos quedan fuera en menos de 5 minutos. Podrá volver a entrar con su contraseña y su segundo factor.`}
             confirmText="Cerrar sesiones"
             cancelText="Cancelar"
             onConfirm={confirmarCerrarSesiones}
             onCancel={() => setConfirmarCierre(false)}
           />
         )}
   ```
   (La línea en blanco y la continuación del `message` van pegadas al margen izquierdo, igual que el modal de
   «Restablecer segundo factor» de las líneas 1708-1718.)

Verde:
```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-sesion-fiscalizador 3 'env -C app npx vitest run tests/unit/cerrarSesionesGestionUsuarios.test.js tests/unit/carrilDGestionUsuarios.test.js'
```
Esperado medido: sale 0, `Test Files 2 passed (2)`.

Commit: `git add -- app/tests/unit/cerrarSesionesGestionUsuarios.test.js` y
`git commit --only -- app/src/components/GestionUsuarios.jsx app/tests/unit/cerrarSesionesGestionUsuarios.test.js -m "feat(usuarios): botón «Cerrar sesiones» para un teléfono perdido"`

## Verificación final

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-sesion-fiscalizador final 'env -C app/functions npx vitest run tests/unit'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-sesion-fiscalizador final 'env -C app npx vitest run tests/unit'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-sesion-fiscalizador final 'node app/functions/scripts/copiarCompartido.mjs --verificar'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-sesion-fiscalizador final 'git diff --exit-code 22480c28 -- app/firestore.rules app/firebase.json app/functions/src/index.js .github'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-sesion-fiscalizador final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-sesion-fiscalizador final 'universal-pattern-detector --with-semgrep .'
```
Esperado: todos salen 0. La suite de app incluye `publicacionArbolFinal.test.js`, que exige el árbol sin cambios:
correr la final DESPUÉS de los tres commits (`.superpowers/` y `node_modules/` están ignorados). El `git diff --exit-code` prueba que NO se tocaron reglas, `firebase.json`, `index.js` ni
workflows. Escáneres: salida 1 = hallazgo alto → `bloqueo.md` y parar. Las suites con emulador (`test:reglas`,
`test:funciones`) y el build corren en el CI de GitHub sobre el commit publicado; no se corren en local.

## Fuera de alcance

- `app/firestore.rules` (ningún cambio; el deploy de reglas da 403), `app/firebase.json`, `.github/workflows/*`,
  `app/functions/src/index.js`, `app/src/lib/permisos.js` (los tocan otras ramas).
- Abrir el cierre remoto al rol `admin` (hoy `gestionar_usuarios` es solo `devs`).
- Tope de medianoche impuesto en el servidor (exigiría reglas con `auth_time`).
- Cambiar la vigilancia de revocación del cliente (`AuthGuard.jsx:431-484`): ya detecta la revocación.
- Docs, CHANGELOG y versión: los hace el coordinador al cerrar la rama.
- Fusionar `vp-codigos-servidor` o tocar su trabajo.

## Riesgos

1. **Teléfono perdido con sesión abierta hasta medianoche**: es el costo de quitar la inactividad. Lo mitiga el
   cierre remoto: revocación + `sesion_valida_desde` (Firestore rechaza al instante si las reglas con `sesionVigente`
   están vivas en producción) y el cliente sale en ≤ 5 min con la app abierta. Quien encuentra el teléfono no puede
   volver a entrar sin contraseña + segundo factor.
2. **El tope de medianoche es del cliente**: un equipo con la hora atrasada a mano o alguien que manipule el JS
   prolonga su sesión; el `auth_time` no se puede falsear, pero la comparación la hace el equipo. Aceptado para el
   plazo; el control fuerte es el cierre remoto.
3. **Si las reglas de producción son anteriores al 2026-11-24** (sin `sesionVigente`), el cierre remoto corta el
   refresco pero el ID token ya emitido sirve hasta 1 h para Firestore; el cliente igual cierra en ≤ 5 min.
4. **Bitácora antes que Auth** (mismo patrón que `restablecerSegundoFactor`): si `revokeRefreshTokens` falla, la
   bitácora dice «Sesiones del usuario cerradas» y la respuesta trae `sesionesCerradas: false`; el panel lo muestra
   como error y el log `usuario_revocacion_fallida` lo deja. Se reintenta con otra pulsación.
5. Mientras se lee `authTime` (una promesa) no hay vigilancia: milisegundos. Si falla, cae a 60 min de inactividad.

## Mediciones (arquitecto, 2026-12-06, Node 22.23.4, sin Docker)

- Tarea 1: rojo `Tests 13 failed (13)`; verde `Tests 13 passed (13)`.
- Tarea 2: rojo `Tests 7 failed | 2 passed (9)`; verde `Tests 9 passed (9)`; suite unitaria completa de functions con
  el cambio: `Test Files 38 passed (38)`, `Tests 538 passed (538)`; `copiarCompartido.mjs` → `Copiados 33 archivos`.
- Tarea 3: rojo `Tests 3 failed (3)`; verde junto a `carrilDGestionUsuarios`: `Test Files 2 passed`.
- Con los tres cambios aplicados: los 45 archivos de `app/tests/unit` que tocan AuthGuard, GestionUsuarios,
  `lib/sesion.js`, `estiloTipoEvento` o `usuarioAdmin` → `Test Files 45 passed (45)`, `Tests 602 passed (602)`.
  Suite completa de app (antes del arreglo de `tiposEvento.test.js` y con el árbol sucio):
  `2 failed | 570 passed | 1 skipped (573)`; las dos fallas eran `tiposEvento.test.js` (resuelta en la Tarea 2) y
  `publicacionArbolFinal.test.js` (árbol sin commitear; pasa tras los commits). La suite de app tarda ~15 min.
- No medido: suites con emulador (`test:reglas`, `test:funciones`), build de Astro, prueba en un teléfono real.

## Despliegue (para el coordinador)

Cómo se publica hoy (`.github/workflows/ci-cd.yml`, `docs/deploy-produccion.md`): **manual**, `workflow_dispatch`
sobre `main` (fusionar no despliega). Cuenta: la cuenta de servicio del secreto `FIREBASE_SERVICE_ACCOUNT`, proyecto
del secreto `FIREBASE_PROJECT_ID` (`ferias-graneros`). Pasos del job `deploy`:
1. `firebase deploy --only hosting,firestore:rules` (línea ~774): hosting y reglas **en el mismo comando**.
2. Índices solo si `DEPLOY_INDEXES=true`.
3. «Desplegar funciones» solo si `DEPLOY_FUNCTIONS=true` (`firebase deploy --only functions`; el `predeploy`
   verifica `functions/compartido`).

Este cambio necesita **hosting + functions**, NO reglas. **Aviso bloqueante:** como el paso 1 publica reglas junto
con hosting, y el deploy de reglas da **403** (la cuenta de servicio no tiene `roles/firebaserules.admin`,
`docs/deploy-produccion.md:105`), el pipeline tal cual falla en el paso 1 y **no llega a publicar ni hosting ni
funciones**. Opciones, en orden:
- (a) Dar `roles/firebaserules.admin` a la cuenta de servicio y correr el pipeline normal (publica también las reglas
  de `develop`/`main`: revisar antes qué reglas quedan vivas, `preflightDatosReglas.mjs` lo exige).
- (b) Publicar a mano con una cuenta autorizada del proyecto, desde el commit de `main` ya construido:
  `npx --yes firebase-tools@15.34.0 deploy --only hosting,functions --project ferias-graneros --non-interactive`
  (dentro de `app/`, con el `dist` compilado con las variables de producción del job `build`; no compilar con
  `PUBLIC_USAR_EMULADORES=true`, que es lo que hace `npm run build`).
- No tocar el workflow en esta rama (fuera de alcance). Si **functions tampoco** se puede publicar: el tope de
  medianoche (solo hosting) funciona igual, pero el botón «Cerrar sesiones» devolverá error (la acción no existe en
  el servidor viejo); el cierre remoto de emergencia queda entonces en la consola de Firebase → Authentication →
  deshabilitar al usuario (el cliente lo detecta como `auth/user-disabled` en ≤ 5 min).
- Requisitos del botón: `PUBLIC_FUNCIONES_ACTIVAS=true` en el build. Comprobar antes que producción tiene las reglas
  con `sesionVigente` (cambio del 2026-11-24); si no, el corte en Firestore tarda hasta 1 h (riesgo 3).
- Camino de ramas: PR de esta rama a `develop` → release `develop` → `main` (arrastra todo lo no publicado de
  `develop`: según el README, #168 a #178 sin desplegar; revisar el alcance del release antes de mañana).

## Aviso a César

- El Fiscalizador queda con sesión abierta hasta medianoche aunque deje el teléfono: un teléfono perdido es una
  sesión abierta. La mitigación es el botón «Cerrar sesiones» (Superadmin, panel de usuarios): corta el refresco y,
  con las reglas vigentes, Firestore lo rechaza al instante; la app abierta sale en ≤ 5 min. Si el teléfono no tiene
  bloqueo de pantalla, cualquiera lo usa hasta que alguien pulse el botón.
- Hoy solo Superadmin (`devs`) puede pulsarlo. Si quieres que un `admin` lo haga, es otro cambio (abrirle la gestión
  de usuarios o un permiso nuevo).

PLAN_LISTO
