# Plan: pantalla «Formularios» del panel (crear, configurar, abrir/cerrar/programar, contar y vincular)

Objetivo (después del lunes 9-nov): que devs y admin (con `gestion_ferias`) gestionen desde el panel los formularios de
inscripción sin feria: crearlos, configurarlos con un **constructor visual de preguntas accesible** (agregar, ordenar
y quitar con teclado y botones, sin depender de arrastrar), abrir/cerrar, programar la ventana, ver el conteo de
inscritos y vincularlos a una feria. El navegador **no escribe** `inscripciones_publicas/{id}`: todo pasa por la API
Laravel (`api-formularios-admin`), que valida con el validador PHP único (`ConfiguracionFormulario`) y escribe con la
cuenta de servicio. Es el equivalente, para este dominio, de la decisión 1 de ADR-001 («toda escritura administrativa
pasa por backend»): el backend aquí es la API Laravel porque el dominio de formularios ya vive ahí (plan
`api-formulario-sin-feria`), no una función callable; no se agregan Rules.

## Instrucciones al constructor

- **Dependencias duras.** Este plan se construye DESPUÉS de que estén mergeados: `api-formulario-sin-feria` y
  `api-formularios-admin` (API) y, en el front, `vp-auth-exchange` (`app/src/lib/apiAuth.js`), `vp-form-forasteros`
  (`app/src/lib/comunasChile.js`) y `vp-venta-servidor` (`app/functions/`).
- Worktree NUEVO: `/home/cesar/Dev/muni/.worktrees/vp-panel-formularios-20261106`, rama
  `feature/claude-panel-formularios-20261106`, desde la rama de integración del front que contenga las tres ramas
  anteriores (la indica el arquitecto jefe). Si `git worktree add` falla, **detente** (un worktree fallido hace que
  `git -C` caiga en el checkout principal). Comprobación antes de la Tarea 1:
  ```bash
  cd /home/cesar/Dev/muni/.worktrees/vp-panel-formularios-20261106
  test -f app/src/lib/apiAuth.js && test -f app/src/lib/comunasChile.js && test -d app/functions && grep -q 'ALCANCE = Object.freeze' app/src/lib/apiAuth.js
  git rev-parse HEAD > /tmp/claude-1000/vp-panel-formularios.base
  cd app && npm ci && npm --prefix functions ci
  ```
  Si algo falla, DETENTE y reporta. `/home/cesar/Dev/scripts/sesion tomar . "vp-panel-formularios"` al empezar,
  `sesion soltar .` al terminar.
- **Scripts de emulador** (el 8380 lo ocupa un contenedor ajeno), solo para la comparación de reglas de la Tarea 6:
  ```bash
  D=/tmp/claude-1000/vp-panel-formularios; mkdir -p $D
  for s in emu-exec.sh funciones-emu.sh comparar-reglas.sh; do
    sed -e 's#/home/cesar/Dev/muni/.worktrees/vp-venta-servidor-20261106#/home/cesar/Dev/muni/.worktrees/vp-panel-formularios-20261106#g' \
        -e 's#/tmp/claude-1000/vp-venta-servidor#/tmp/claude-1000/vp-panel-formularios#g' \
        /tmp/claude-1000/vp-venta-servidor/$s > $D/$s; done
  cd /home/cesar/Dev/muni/.worktrees/vp-panel-formularios-20261106/app
  bash $D/emu-exec.sh firestore "vitest run tests/reglas --no-file-parallelism" > $D/base.log 2>&1 || true
  sed 's/\x1b\[[0-9;]*m//g' $D/base.log | grep -E '^ ?FAIL ' | sed -E 's/^ ?//' | sort -u > $D/fallos-base.txt
  ```
  Todo emulador corre bajo `flock /tmp/claude-1000/emulador-ferias.lock` (ya lo hacen los scripts).
- Todo el código vive en `app/` (Astro 5.18, React 19.2.0, vitest 5.0.5, @testing-library/react 16.3.3, jsdom 30.1.3).
  Los tests solo se recogen si terminan en `.test.js` (`vitest.config.mjs`), así que los tests de componentes usan
  `React.createElement`, no JSX, y llevan `// @vitest-environment jsdom` en la primera línea.
- Registra CADA verificación con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-panel-formularios <N|final> [--rojo] '<cmd>'`
  (primero el `--rojo` con el test nuevo fallando, después el verde).
- Commits: uno por tarea, `git commit --only -- <rutas>` (archivos nuevos: `git add <rutas exactas>` antes), en
  español, convencionales, con el porqué, **sin** `Co-Authored-By` ni atribución a IA. **Sin dependencias nuevas**
  (si creyeras necesitar una, detente; las versiones se comprueban con `npm view`, nunca de memoria).
- No toques `app/firestore.rules`, `app/functions/`, la API, `app/tests/unit/apiAuth.test.js` ni
  `app/tests/unit/apiAuthCableado.test.js` (deben seguir verdes). Los comentarios de `apiAuth.js` NO pueden contener
  `localStorage`, `sessionStorage`, `indexedDB` ni `document.cookie` (hay un test que lo busca).
- Ningún token, RUT, correo ni respuesta de vecino en `console.*`, mensajes o commits. Los tests se copian TAL CUAL; si
  uno parece mal, detente y repórtalo.

## Diagnóstico

Líneas de `vp-auth-exchange-20261106` (`apiAuth.js`, `panelFerias.js`, `useAuth.js`), `vp-form-forasteros-20261106`
(`comunasChile.js`) y `vp-venta-servidor-20261106` (resto); en la rama de integración pueden desplazarse unas líneas.

- `app/src/lib/apiAuth.js:20`: `ALCANCE = {NOTIFICAR, PANEL}`. `:191-200`: solo `NOTIFICAR` en modo `sanctum` usa el
  token de la API; cualquier otro alcance manda el ID token de Firebase. `:143-166`: un intercambio por uid, en memoria;
  el token trae las abilities que decidió la API en ese momento. `:26-38`: mensajes al operador; `:53-60` `ErrorAuthApi`.
  Hace falta un alcance `FORMULARIOS` que use SIEMPRE Sanctum y que en modo `firebase` **no** mande el ID token
  (las rutas `api/v1/formularios` solo aceptan Sanctum).
- `app/src/lib/panelFerias.js:62-122` (`llamar`): patrón del cliente del panel: nunca lanza, `{ok:false,status,codigo,mensaje}`,
  reintento único con `renovar:true` ante 401, `Retry-After` → minutos. Se replica para formularios (rutas distintas:
  `panelFerias` arma `/ferias/{f}/inscripciones/{i}/{accion}`, `:39-43`).
- Contrato de la API (plan `api-formularios-admin`, Tarea 3-4): `GET /api/v1/formularios`, `POST /api/v1/formularios`,
  `GET /api/v1/formularios/destinos`, `GET /api/v1/formularios/{id}`, `POST …/{id}/configuracion`, `POST …/{id}/estado`,
  `GET …/{id}/inscritos`, `POST …/{id}/vinculacion` (`simular`), `GET …/{id}/vinculacion`. Errores
  `{ok:false, codigo, mensaje, errores?, cambios?}`; 422 `validacion` con `errores` por ruta (`configuracion.preguntas.0.id`);
  409 `cambios_incompatibles` (`cambios`), `vinculado`, `en_curso`; 202 al encolar la vinculación. Sanctum responde
  403 **sin** `codigo` si al token le falta la ability (token emitido antes de recibir el permiso) ⇒ un reintento con
  intercambio renovado.
- Configuración del formulario (plan `api-formulario-sin-feria`, Tarea 1): `camposOpcionales {edad, genero}`,
  `preguntas` ≤ 8 (`id` `^[a-z][a-z0-9_]{1,31}$`, `etiqueta` 1..120, `tipo` texto|numero|seleccion|sino, `obligatoria`,
  `opciones` 1..20 solo en selección, `max`), `comunasPermitidas` (CUT, no vacía si viene), `comunasExcluidas`
  (omisión `['06106']`), `abreEn`/`cierraEn` ISO con zona, `maxInscripciones` 1..100000. Con inscritos no se puede
  quitar, cambiar de tipo, volver obligatoria ni quitar opciones; una pregunta nueva no puede ser obligatoria.
- `app/src/lib/comunasChile.js:18-20,64-69,88-99`: `COMUNAS_CHILE`, `buscarComuna`, `filtrarComunas(texto, max)`,
  `CUT_GRANEROS`. Se reutilizan para elegir comunas; ninguna búsqueda sale a la red.
- `app/src/hooks/useAuth.js:309-320`: devuelve `{user, rol, nombre, feriasAsignadas, …}`; no expone `permisos`. La
  pantalla se muestra a devs/admin y la API decide con el permiso (`403 sin_permiso`).
- `app/src/lib/dialogoModal.js:34`: `useDialogoModal({onCerrar, bloqueado})` → ref; atrapa el foco, Esc cierra,
  `data-foco-inicial`. `app/src/components/ReenviarVoucher.jsx:24-40`: patrón de diálogo (`role="alertdialog"`,
  `aria-labelledby`, botones `min-h-11 min-w-11`, `focus-visible:ring-2`).
- `app/src/pages/usuarios.astro:8-18`: patrón de página (`Layout` + `AuthGuard client:load` ⊃ isla `client:load`).
- `app/src/components/GestionFerias.jsx:1366-1385`: enlace `href="/usuarios"` del menú lateral (solo `devs`); el
  nuevo enlace a `/formularios` va justo después, para `devs` y `admin`.
- `app/src/components/GestionUsuarios.jsx:76-80`: permiso `gestion_ferias` («Crear, editar y eliminar ferias»), el
  que la API exige al admin (`PermisoFormularios::PERMISO`).

### Decisiones

1. Cliente único `app/src/lib/formulariosCliente.js` (patrón `panelFerias.js`), alcance `FORMULARIOS` de `apiAuth`.
2. Sin `PUBLIC_API_AUTH_MODO=sanctum` la pantalla se muestra deshabilitada con el texto exacto
   «La gestión de formularios necesita la sesión de la API municipal. Pide a soporte que la active.» (análogo a la
   bandera de ADR-001 §4; la bandera aquí es el modo Sanctum, porque el backend es la API, no funciones).
3. Modelo puro `app/src/lib/formularioConfig.js` (agregar/mover/quitar, comunas, ventana local⇄ISO, payload) con
   validación local mínima para ayudar; la autoridad es la API y sus errores se muestran por campo.
4. Ordenar preguntas: botones «Subir»/«Bajar» con el foco que sigue a la pregunta movida y anuncio en región viva.
   No hay drag-and-drop (no hace falta alternativa porque no existe la variante de arrastre).
5. La vinculación es asíncrona: «Revisar» (simulación con el conteo) → «Vincular» (202) → consulta del estado cada
   3 s, como máximo 100 veces, con el progreso en texto.
6. Fechas: el operador escribe en `datetime-local` (hora del navegador, Chile); se manda ISO UTC (`toISOString()`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, son funciones puras de transformación y un cliente HTTP con el
  mismo esqueleto que `panelFerias.js`; los cuatro tipos de pregunta se distinguen con condicionales simples dentro
  de un solo componente, sin variación externa que justifique Strategy o Composite.

## Tarea 1: alcance `FORMULARIOS` en `apiAuth` y cliente `formulariosCliente.js`

Archivos:
- modificar `app/src/lib/apiAuth.js`
- crear `app/src/lib/formulariosCliente.js`
- crear `app/tests/unit/formulariosCliente.test.js`

Contratos:

```js
// apiAuth.js
export const ALCANCE = Object.freeze({ NOTIFICAR: "notificar", PANEL: "panel", FORMULARIOS: "formularios" });
// MENSAJES_AUTH_API gana:
//   sanctum_requerido: "La gestión de formularios necesita la sesión de la API municipal. Pide a soporte que la active."
// encabezadoAutorizacionApi({ alcance, renovar }):
//   alcance === FORMULARIOS && modo !== SANCTUM  ⇒ throw new ErrorAuthApi("sanctum_requerido")  (no pide ID token, no llama a la red)
//   usaSanctum = modo === SANCTUM && (alcance === NOTIFICAR || alcance === FORMULARIOS)
//   !usaSanctum ⇒ ID token de Firebase (igual que hoy);  usaSanctum ⇒ igual que hoy NOTIFICAR (config, uid, intercambio)
// Actualiza el comentario de cabecera (:11-13) para decir que FORMULARIOS también usa el token de la API.

// formulariosCliente.js — módulo puro: nunca lanza; no importa Firebase.
export const PATRON_ID_FORMULARIO = /^[A-Za-z0-9_-]{1,64}$/;
export const MENSAJES_FORMULARIOS = Object.freeze({
  red: "No pudimos conectar. Revisa tu conexión e intenta de nuevo.",
  config: "La API de ferias no está configurada.",
  id_invalido: "El identificador del formulario no es válido.",
  401: "Tu sesión venció. Vuelve a entrar e intenta de nuevo.",
  403: "No tienes permiso para gestionar formularios.",
  404: "No encontramos ese formulario.",
  429: "Hiciste demasiadas solicitudes. Espera un momento e intenta de nuevo.",
  503: "El servicio no está disponible. Intenta en unos minutos.",
  otro: "Algo falló. Intenta de nuevo.",
});
/**
 * @param {{ baseUrl: string, obtenerEncabezado: (o:{alcance:string, renovar:boolean}) => Promise<object>, fetchImpl: Function }} deps
 * @returns {{ listar, ver, crear, configurar, cambiarEstado, inscritos, destinos, simularVinculo, vincular, estadoVinculacion }}
 *   Todas async y devuelven `{ ok: true, ...cuerpoSinOk }` o `{ ok: false, status, codigo, mensaje, errores?, cambios?, reintentarEnSeg? }`.
 *   listar()                       GET  /api/v1/formularios
 *   destinos()                     GET  /api/v1/formularios/destinos
 *   ver(id)                        GET  /api/v1/formularios/{id}
 *   crear({nombre, abrir, configuracion})  POST /api/v1/formularios         cuerpo tal cual
 *   configurar(id, configuracion)  POST /api/v1/formularios/{id}/configuracion  {configuracion}
 *   cambiarEstado(id, abierta)     POST /api/v1/formularios/{id}/estado         {abierta}
 *   inscritos(id)                  GET  /api/v1/formularios/{id}/inscritos
 *   simularVinculo(id, feriaId)    POST /api/v1/formularios/{id}/vinculacion    {feriaId, simular:true}
 *   vincular(id, feriaId)          POST /api/v1/formularios/{id}/vinculacion    {feriaId}
 *   estadoVinculacion(id)          GET  /api/v1/formularios/{id}/vinculacion
 */
export function crearClienteFormularios(deps) {}
/** Instancia por defecto (perezosa): PUBLIC_API_FERIAS_URL + encabezadoAutorizacionApi + fetch. */
export function clienteFormularios() {}
```

Reglas de `llamar` (interno): sin `baseUrl` ⇒ `config` sin red; `id` que no cumple `PATRON_ID_FORMULARIO` ⇒
`{ok:false, status:0, codigo:"id_invalido", mensaje}` sin red; el encabezado se pide con
`{alcance: ALCANCE.FORMULARIOS, renovar:false}`; si lanza `ErrorAuthApi` ⇒ `{ok:false, status: error.status, codigo:
error.codigo, mensaje: error.message}`; cabeceras `{...encabezado, Accept:"application/json"}` y, con cuerpo,
`Content-Type: application/json`; ante **401**, o **403 cuyo cuerpo no trae `codigo`**, pide el encabezado con
`renovar:true` y reintenta UNA vez; éxito = `respuesta.ok && datos?.ok !== false` ⇒ `{ok:true, ...datos}` sin la clave
`ok` duplicada; error ⇒ `mensaje` de la API si es texto no vacío, si no `MENSAJES_FORMULARIOS[status] ?? otro`; 429 con
`Retry-After` ⇒ `reintentarEnSeg` y el mensaje termina en `Intenta en N minuto(s).` (mismo texto que `panelFerias`);
`errores` y `cambios` se copian si son objeto / arreglo; excepción de red ⇒ `red`.

Test `app/tests/unit/formulariosCliente.test.js`:

```js
// app/tests/unit/formulariosCliente.test.js — aceptación vp-panel-formularios T1; no modificar sin el arquitecto.
import { describe, it, expect, vi } from "vitest";
import { ALCANCE, ErrorAuthApi, MENSAJES_AUTH_API, crearAuthApi } from "../../src/lib/apiAuth.js";
import { MENSAJES_FORMULARIOS, crearClienteFormularios } from "../../src/lib/formulariosCliente.js";

const resp = (status, cuerpo, cabeceras = {}) => ({
  ok: status >= 200 && status < 300,
  status,
  json: async () => cuerpo,
  headers: { get: (k) => cabeceras[k.toLowerCase()] ?? null },
});

function armar(respuestas) {
  const fetchImpl = vi.fn();
  for (const r of respuestas) fetchImpl.mockResolvedValueOnce(r);
  const obtenerEncabezado = vi.fn(async ({ renovar }) => ({ Authorization: renovar ? "Bearer s-2" : "Bearer s-1" }));
  const cliente = crearClienteFormularios({ baseUrl: "https://api.test/", obtenerEncabezado, fetchImpl });
  return { cliente, fetchImpl, obtenerEncabezado };
}

describe("apiAuth: alcance FORMULARIOS", () => {
  const exp = () => new Date(Date.now() + 3_600_000).toISOString();

  it("en modo sanctum intercambia y usa el token de la API", async () => {
    const fetchImpl = vi.fn().mockResolvedValueOnce(resp(200, { token: "s-1", expires_at: exp() }));
    const api = crearAuthApi({ baseUrl: "https://api.test", modo: "sanctum", obtenerIdToken: async () => "fb", obtenerUid: () => "u1", fetchImpl });
    await expect(api.encabezadoAutorizacionApi({ alcance: ALCANCE.FORMULARIOS })).resolves.toEqual({ Authorization: "Bearer s-1" });
    expect(fetchImpl.mock.calls[0][0]).toBe("https://api.test/api/v1/auth/exchange");
  });

  it("en modo firebase no manda el ID token: lanza sanctum_requerido sin red", async () => {
    const fetchImpl = vi.fn();
    const obtenerIdToken = vi.fn(async () => "fb");
    const api = crearAuthApi({ baseUrl: "https://api.test", modo: "firebase", obtenerIdToken, obtenerUid: () => "u1", fetchImpl });
    await expect(api.encabezadoAutorizacionApi({ alcance: ALCANCE.FORMULARIOS })).rejects.toMatchObject({ name: "ErrorAuthApi", codigo: "sanctum_requerido" });
    expect(MENSAJES_AUTH_API.sanctum_requerido).toBe("La gestión de formularios necesita la sesión de la API municipal. Pide a soporte que la active.");
    expect(fetchImpl).not.toHaveBeenCalled();
    expect(obtenerIdToken).not.toHaveBeenCalled();
  });

  it("el alcance PANEL sigue con Firebase en modo sanctum", async () => {
    const fetchImpl = vi.fn();
    const api = crearAuthApi({ baseUrl: "https://api.test", modo: "sanctum", obtenerIdToken: async () => "fb", obtenerUid: () => "u1", fetchImpl });
    await expect(api.encabezadoAutorizacionApi({ alcance: ALCANCE.PANEL })).resolves.toEqual({ Authorization: "Bearer fb" });
    expect(fetchImpl).not.toHaveBeenCalled();
  });
});

describe("cliente de formularios", () => {
  it("lista con GET, Bearer y Accept JSON, pidiendo el alcance FORMULARIOS", async () => {
    const { cliente, fetchImpl, obtenerEncabezado } = armar([resp(200, { ok: true, formularios: [{ id: "F1", nombre: "Navidad" }] })]);
    await expect(cliente.listar()).resolves.toEqual({ ok: true, formularios: [{ id: "F1", nombre: "Navidad" }] });
    const [url, op] = fetchImpl.mock.calls[0];
    expect(url).toBe("https://api.test/api/v1/formularios");
    expect(op.method).toBe("GET");
    expect(op.headers).toEqual({ Authorization: "Bearer s-1", Accept: "application/json" });
    expect(op.body).toBeUndefined();
    expect(obtenerEncabezado).toHaveBeenCalledWith({ alcance: ALCANCE.FORMULARIOS, renovar: false });
  });

  it("cada acción usa su método, ruta y cuerpo", async () => {
    const casos = [
      [(c) => c.destinos(), "GET", "/api/v1/formularios/destinos", undefined],
      [(c) => c.ver("F1"), "GET", "/api/v1/formularios/F1", undefined],
      [(c) => c.crear({ nombre: "N", abrir: false, configuracion: { preguntas: [] } }), "POST", "/api/v1/formularios", { nombre: "N", abrir: false, configuracion: { preguntas: [] } }],
      [(c) => c.configurar("F1", { maxInscripciones: 5 }), "POST", "/api/v1/formularios/F1/configuracion", { configuracion: { maxInscripciones: 5 } }],
      [(c) => c.cambiarEstado("F1", true), "POST", "/api/v1/formularios/F1/estado", { abierta: true }],
      [(c) => c.inscritos("F1"), "GET", "/api/v1/formularios/F1/inscritos", undefined],
      [(c) => c.simularVinculo("F1", "feria-x"), "POST", "/api/v1/formularios/F1/vinculacion", { feriaId: "feria-x", simular: true }],
      [(c) => c.vincular("F1", "feria-x"), "POST", "/api/v1/formularios/F1/vinculacion", { feriaId: "feria-x" }],
      [(c) => c.estadoVinculacion("F1"), "GET", "/api/v1/formularios/F1/vinculacion", undefined],
    ];
    for (const [accion, metodo, ruta, cuerpo] of casos) {
      const { cliente, fetchImpl } = armar([resp(200, { ok: true })]);
      await expect(accion(cliente)).resolves.toEqual({ ok: true });
      const [url, op] = fetchImpl.mock.calls[0];
      expect(url).toBe(`https://api.test${ruta}`);
      expect(op.method).toBe(metodo);
      if (cuerpo === undefined) {
        expect(op.body).toBeUndefined();
      } else {
        expect(JSON.parse(op.body)).toEqual(cuerpo);
        expect(op.headers["Content-Type"]).toBe("application/json");
      }
    }
  });

  it("un id fuera de forma no llama a la red", async () => {
    const { cliente, fetchImpl } = armar([]);
    for (const id of ["../x", "", "a b", "x".repeat(65)]) {
      await expect(cliente.ver(id)).resolves.toEqual({ ok: false, status: 0, codigo: "id_invalido", mensaje: MENSAJES_FORMULARIOS.id_invalido });
    }
    expect(fetchImpl).not.toHaveBeenCalled();
  });

  it("422 trae los errores por campo y el mensaje de la API", async () => {
    const errores = { "configuracion.preguntas.0.id": "Esta pregunta pide un dato personal sensible y no se permite." };
    const { cliente } = armar([resp(422, { ok: false, codigo: "validacion", mensaje: "Revisa los campos marcados.", errores })]);
    await expect(cliente.crear({ nombre: "N", abrir: false })).resolves.toEqual({
      ok: false, status: 422, codigo: "validacion", mensaje: "Revisa los campos marcados.", errores,
    });
  });

  it("409 cambios_incompatibles trae la lista", async () => {
    const { cliente } = armar([resp(409, { ok: false, codigo: "cambios_incompatibles", mensaje: "Hay inscripciones.", cambios: ["turno: se eliminó"] })]);
    const r = await cliente.configurar("F1", {});
    expect(r).toMatchObject({ ok: false, status: 409, codigo: "cambios_incompatibles", cambios: ["turno: se eliminó"] });
  });

  it("401 reintenta una sola vez con el encabezado renovado", async () => {
    const { cliente, fetchImpl, obtenerEncabezado } = armar([resp(401, {}), resp(200, { ok: true, formularios: [] })]);
    await expect(cliente.listar()).resolves.toEqual({ ok: true, formularios: [] });
    expect(obtenerEncabezado).toHaveBeenLastCalledWith({ alcance: ALCANCE.FORMULARIOS, renovar: true });
    expect(fetchImpl.mock.calls[1][1].headers.Authorization).toBe("Bearer s-2");
    expect(fetchImpl).toHaveBeenCalledTimes(2);
  });

  it("403 sin código (token sin la ability) reintenta; 403 sin_permiso no", async () => {
    const a = armar([resp(403, { message: "Invalid ability provided." }), resp(200, { ok: true, formularios: [] })]);
    await expect(a.cliente.listar()).resolves.toEqual({ ok: true, formularios: [] });
    expect(a.fetchImpl).toHaveBeenCalledTimes(2);

    const b = armar([resp(403, { ok: false, codigo: "sin_permiso", mensaje: "No tienes permiso para gestionar formularios." })]);
    await expect(b.cliente.listar()).resolves.toEqual({
      ok: false, status: 403, codigo: "sin_permiso", mensaje: "No tienes permiso para gestionar formularios.",
    });
    expect(b.fetchImpl).toHaveBeenCalledTimes(1);
  });

  it("429 dice cuánto esperar; sin red, sin config y sin sesión de API dan su mensaje", async () => {
    const a = armar([resp(429, { ok: false, codigo: "limite", mensaje: "Demasiadas solicitudes." }, { "retry-after": "90" })]);
    await expect(a.cliente.listar()).resolves.toMatchObject({ status: 429, reintentarEnSeg: 90, mensaje: "Demasiadas solicitudes. Intenta en 2 minutos." });

    const sinRed = crearClienteFormularios({ baseUrl: "https://api.test", obtenerEncabezado: async () => ({ Authorization: "Bearer s" }), fetchImpl: vi.fn().mockRejectedValue(new TypeError("x")) });
    await expect(sinRed.listar()).resolves.toMatchObject({ ok: false, codigo: "red", mensaje: MENSAJES_FORMULARIOS.red });

    const sinBase = crearClienteFormularios({ baseUrl: "", obtenerEncabezado: vi.fn(), fetchImpl: vi.fn() });
    await expect(sinBase.listar()).resolves.toMatchObject({ ok: false, codigo: "config", mensaje: MENSAJES_FORMULARIOS.config });

    const sinSanctum = crearClienteFormularios({
      baseUrl: "https://api.test",
      obtenerEncabezado: async () => { throw new ErrorAuthApi("sanctum_requerido"); },
      fetchImpl: vi.fn(),
    });
    await expect(sinSanctum.listar()).resolves.toMatchObject({ ok: false, codigo: "sanctum_requerido", mensaje: MENSAJES_AUTH_API.sanctum_requerido });
  });
});
```

Comando: `cd app && npx vitest run tests/unit/formulariosCliente.test.js tests/unit/apiAuth.test.js tests/unit/apiAuthCableado.test.js`
Salida esperada: rojo antes (módulo inexistente, `ALCANCE.FORMULARIOS` indefinido); verde después, 0 fallos.
Criterios: commit `feat(panel): cliente de formularios con el token de la API municipal`.

## Tarea 2: modelo puro `formularioConfig.js`

Archivos:
- crear `app/src/lib/formularioConfig.js`
- crear `app/tests/unit/formularioConfig.test.js`

Contratos (todas puras e inmutables: devuelven objetos nuevos, nunca mutan la entrada):

```js
export const MAX_PREGUNTAS = 8;
export const MAX_OPCIONES = 20;
export const TIPOS_PREGUNTA = Object.freeze([
  { valor: "texto", texto: "Texto corto" }, { valor: "numero", texto: "Número" },
  { valor: "seleccion", texto: "Selección de una opción" }, { valor: "sino", texto: "Sí o no" },
]);
export const REGLAS_COMUNAS = Object.freeze({ FUERA: "fuera_de_graneros", SOLO: "solo_permitidas", TODAS: "todas" });
/** Config de la UI: { camposOpcionales:{edad,genero}, preguntas:[{clave,id,etiqueta,tipo,obligatoria,opciones:string[],max:string}],
 *  reglaComunas, comunasPermitidas:string[], comunasExcluidas:string[], abreEnLocal:string, cierraEnLocal:string, maxInscripciones:string } */
export function configVacia();
export function agregarPregunta(config);                 // no pasa de MAX_PREGUNTAS (devuelve la misma config)
export function quitarPregunta(config, indice);
export function moverPregunta(config, indice, delta);    // delta -1/+1; fuera de rango ⇒ misma config (===)
export function actualizarPregunta(config, indice, cambios); // tipo≠seleccion ⇒ opciones [];  a seleccion sin opciones ⇒ [""]; tipo sino/seleccion ⇒ max ""
export function agregarOpcion(config, indice);           // no pasa de MAX_OPCIONES
export function quitarOpcion(config, indice, indiceOpcion);
export function actualizarOpcion(config, indice, indiceOpcion, texto);
export function agregarComuna(config, cut);              // a comunasPermitidas, sin repetir, solo CUT de COMUNAS_CHILE
export function quitarComuna(config, cut);
export function localAIso(valorLocal);                   // "" o inválido ⇒ null;  si no new Date(valorLocal).toISOString()
export function isoALocal(iso);                          // null/"" ⇒ "";  "YYYY-MM-DDTHH:mm" en hora local
export function aPayload(config);                        // objeto para la API (ver reglas)
export function desdeApi(configuracion);                 // inverso de aPayload, con claves de UI nuevas
export function validarLocal(config);                    // { [ruta]: mensaje } con rutas de la API (sin prefijo)
export function erroresDeApi(errores);                   // quita el prefijo "configuracion." de cada clave; deja las demás
export function textoEstadoFormulario(f);                // para la lista
```

Reglas:
- `agregarPregunta`: `clave` = cadena única para React (`p-<contador>` de módulo); `id` = el primero libre de
  `pregunta_1`, `pregunta_2`, …; `etiqueta ""`, `tipo "texto"`, `obligatoria false`, `opciones []`, `max ""`.
- `aPayload`: `camposOpcionales` tal cual; `preguntas` = `{id, etiqueta: trim, tipo, obligatoria}` + `opciones`
  (solo selección, cada una `trim`) + `max` (solo texto/número y si `max !== ""`, como `Number`); FUERA ⇒
  `comunasExcluidas` = la de la config si incluye `"06106"`, si no `["06106"]`, sin `comunasPermitidas`; SOLO ⇒
  `comunasPermitidas`, `comunasExcluidas: []`; TODAS ⇒ `comunasExcluidas: []`; `abreEn`/`cierraEn` solo si
  `localAIso` no es null; `maxInscripciones` solo si no es `""`, como `Number`.
- `desdeApi`: `comunasPermitidas` presente ⇒ SOLO; `comunasExcluidas` vacía ⇒ TODAS; si no ⇒ FUERA (conserva la lista).
- `validarLocal` (ayuda, no autoridad): más de `MAX_PREGUNTAS` ⇒ `preguntas`: `Máximo 8 preguntas.`; etiqueta vacía ⇒
  `preguntas.<i>.etiqueta`: `Escribe la pregunta.`; selección sin opciones con texto ⇒ `preguntas.<i>.opciones`:
  `Agrega al menos una opción.`; SOLO sin comunas ⇒ `comunasPermitidas`: `Elige al menos una comuna.`; ambas fechas y
  cierre ≤ apertura ⇒ `cierraEn`: `El cierre debe ser posterior a la apertura.`; `maxInscripciones` no entero 1..100000
  ⇒ `maxInscripciones`: `Escribe un número entre 1 y 100.000, o déjalo vacío.`
- `textoEstadoFormulario(f)`: `f.vinculadoA` ⇒ `Vinculado a ${f.vinculadoA}`; `f.ventana === "invalida"` ⇒
  `Configuración inválida (cerrado)`; `!f.abierta` ⇒ `Cerrado`; `ventana "antes"` ⇒ `Programado`; `"despues"` ⇒
  `Plazo terminado`; si no ⇒ `Abierto`.

Test `app/tests/unit/formularioConfig.test.js`:

```js
// app/tests/unit/formularioConfig.test.js — aceptación vp-panel-formularios T2; no modificar sin el arquitecto.
import { describe, it, expect } from "vitest";
import { buscarComuna } from "../../src/lib/comunasChile.js";
import {
  MAX_PREGUNTAS, REGLAS_COMUNAS, configVacia, agregarPregunta, quitarPregunta, moverPregunta, actualizarPregunta,
  agregarOpcion, actualizarOpcion, agregarComuna, quitarComuna, localAIso, isoALocal, aPayload, desdeApi,
  validarLocal, erroresDeApi, textoEstadoFormulario,
} from "../../src/lib/formularioConfig.js";

const conPreguntas = (n) => {
  let c = configVacia();
  for (let i = 0; i < n; i += 1) c = agregarPregunta(c);
  return c;
};

describe("preguntas", () => {
  it("la config vacía pide edad y género, sin preguntas, solo fuera de Graneros", () => {
    const c = configVacia();
    expect(c.camposOpcionales).toEqual({ edad: true, genero: true });
    expect(c.preguntas).toEqual([]);
    expect(c.reglaComunas).toBe(REGLAS_COMUNAS.FUERA);
    expect(aPayload(c)).toEqual({ camposOpcionales: { edad: true, genero: true }, preguntas: [], comunasExcluidas: ["06106"] });
  });

  it("agrega con ids libres y claves únicas, sin pasar de 8", () => {
    const c = conPreguntas(MAX_PREGUNTAS + 2);
    expect(c.preguntas).toHaveLength(MAX_PREGUNTAS);
    expect(c.preguntas.map((p) => p.id)).toEqual(["pregunta_1", "pregunta_2", "pregunta_3", "pregunta_4", "pregunta_5", "pregunta_6", "pregunta_7", "pregunta_8"]);
    expect(new Set(c.preguntas.map((p) => p.clave)).size).toBe(MAX_PREGUNTAS);
    const sinLa2 = agregarPregunta(quitarPregunta(conPreguntas(3), 1));
    expect(sinLa2.preguntas.map((p) => p.id)).toEqual(["pregunta_1", "pregunta_3", "pregunta_2"]);
  });

  it("mueve sin mutar y fuera de rango devuelve la misma config", () => {
    const c = conPreguntas(3);
    const ids = c.preguntas.map((p) => p.id);
    const m = moverPregunta(c, 0, 1);
    expect(m.preguntas.map((p) => p.id)).toEqual([ids[1], ids[0], ids[2]]);
    expect(c.preguntas.map((p) => p.id)).toEqual(ids);
    expect(moverPregunta(c, 0, -1)).toBe(c);
    expect(moverPregunta(c, 2, 1)).toBe(c);
  });

  it("cambiar el tipo limpia lo que no corresponde", () => {
    let c = actualizarPregunta(conPreguntas(1), 0, { tipo: "texto", max: "50" });
    c = actualizarPregunta(c, 0, { tipo: "seleccion" });
    expect(c.preguntas[0]).toMatchObject({ tipo: "seleccion", opciones: [""], max: "" });
    c = actualizarOpcion(agregarOpcion(c, 0), 0, 1, " Tarde ");
    c = actualizarOpcion(c, 0, 0, "Mañana");
    c = actualizarPregunta(c, 0, { etiqueta: "  Turno  ", obligatoria: true });
    expect(aPayload(c).preguntas).toEqual([{ id: "pregunta_1", etiqueta: "Turno", tipo: "seleccion", obligatoria: true, opciones: ["Mañana", "Tarde"] }]);
    c = actualizarPregunta(c, 0, { tipo: "sino" });
    expect(c.preguntas[0].opciones).toEqual([]);
    expect(aPayload(c).preguntas[0]).toEqual({ id: "pregunta_1", etiqueta: "Turno", tipo: "sino", obligatoria: true });
  });

  it("número con máximo se manda como número", () => {
    const c = actualizarPregunta(actualizarPregunta(conPreguntas(1), 0, { etiqueta: "Metros", tipo: "numero" }), 0, { max: "12" });
    expect(aPayload(c).preguntas[0]).toEqual({ id: "pregunta_1", etiqueta: "Metros", tipo: "numero", obligatoria: false, max: 12 });
  });
});

describe("comunas, ventana y cupo", () => {
  it("solo permitidas manda la lista y no excluye; todas no excluye nada", () => {
    const rengo = buscarComuna("Rengo").cut;
    let c = { ...configVacia(), reglaComunas: REGLAS_COMUNAS.SOLO };
    c = agregarComuna(agregarComuna(agregarComuna(c, rengo), rengo), "99999");
    expect(c.comunasPermitidas).toEqual([rengo]);
    expect(aPayload(c)).toMatchObject({ comunasPermitidas: [rengo], comunasExcluidas: [] });
    expect(quitarComuna(c, rengo).comunasPermitidas).toEqual([]);
    expect(aPayload({ ...configVacia(), reglaComunas: REGLAS_COMUNAS.TODAS })).toMatchObject({ comunasExcluidas: [] });
    expect(aPayload({ ...configVacia(), reglaComunas: REGLAS_COMUNAS.TODAS })).not.toHaveProperty("comunasPermitidas");
  });

  it("la ventana va en ISO UTC y vuelve a la hora local", () => {
    expect(localAIso("")).toBeNull();
    expect(localAIso("no-es-fecha")).toBeNull();
    const iso = localAIso("2026-11-12T09:30");
    expect(iso).toBe(new Date("2026-11-12T09:30").toISOString());
    expect(isoALocal(iso)).toBe("2026-11-12T09:30");
    expect(isoALocal(null)).toBe("");
    const c = { ...configVacia(), abreEnLocal: "2026-11-12T09:30", cierraEnLocal: "", maxInscripciones: "150" };
    expect(aPayload(c)).toMatchObject({ abreEn: iso, maxInscripciones: 150 });
    expect(aPayload(c)).not.toHaveProperty("cierraEn");
  });

  it("desdeApi y aPayload son inversos", () => {
    const api = {
      camposOpcionales: { edad: false, genero: true },
      preguntas: [{ id: "toldo", etiqueta: "¿Tiene toldo?", tipo: "sino", obligatoria: false }],
      comunasExcluidas: ["06106", "13101"],
      abreEn: "2026-11-12T12:00:00+00:00",
      maxInscripciones: 50,
    };
    const c = desdeApi(api);
    expect(c.reglaComunas).toBe(REGLAS_COMUNAS.FUERA);
    expect(c.preguntas[0].clave).toBeTruthy();
    expect(aPayload(c)).toEqual({ ...api, abreEn: new Date("2026-11-12T12:00:00Z").toISOString() });
    expect(desdeApi({ comunasPermitidas: ["13101"], comunasExcluidas: [] }).reglaComunas).toBe(REGLAS_COMUNAS.SOLO);
    expect(desdeApi({ comunasExcluidas: [] }).reglaComunas).toBe(REGLAS_COMUNAS.TODAS);
  });
});

describe("errores y estado", () => {
  it("la validación local usa las rutas de la API y textos en español", () => {
    let c = actualizarPregunta(conPreguntas(2), 1, { etiqueta: "Turno", tipo: "seleccion" });
    c = { ...c, reglaComunas: REGLAS_COMUNAS.SOLO, abreEnLocal: "2026-11-12T09:00", cierraEnLocal: "2026-11-12T08:00", maxInscripciones: "0" };
    expect(validarLocal(c)).toEqual({
      "preguntas.0.etiqueta": "Escribe la pregunta.",
      "preguntas.1.opciones": "Agrega al menos una opción.",
      comunasPermitidas: "Elige al menos una comuna.",
      cierraEn: "El cierre debe ser posterior a la apertura.",
      maxInscripciones: "Escribe un número entre 1 y 100.000, o déjalo vacío.",
    });
    expect(validarLocal(configVacia())).toEqual({});
  });

  it("los errores de la API pierden el prefijo configuracion.", () => {
    expect(erroresDeApi({ "configuracion.preguntas.0.id": "A", nombre: "B" })).toEqual({ "preguntas.0.id": "A", nombre: "B" });
    expect(erroresDeApi(undefined)).toEqual({});
  });

  it("el estado se dice en texto", () => {
    expect(textoEstadoFormulario({ abierta: true, ventana: "abierta" })).toBe("Abierto");
    expect(textoEstadoFormulario({ abierta: false, ventana: "abierta" })).toBe("Cerrado");
    expect(textoEstadoFormulario({ abierta: true, ventana: "antes" })).toBe("Programado");
    expect(textoEstadoFormulario({ abierta: true, ventana: "despues" })).toBe("Plazo terminado");
    expect(textoEstadoFormulario({ abierta: true, ventana: "invalida" })).toBe("Configuración inválida (cerrado)");
    expect(textoEstadoFormulario({ abierta: false, vinculadoA: "feria-x" })).toBe("Vinculado a feria-x");
  });
});
```

Comando: `cd app && npx vitest run tests/unit/formularioConfig.test.js`
Salida esperada: rojo antes; verde después, 0 fallos.
Criterios: commit `feat(panel): modelo puro de la configuración de formularios`.

## Tarea 3: constructor de preguntas y selector de comunas accesibles

Archivos:
- crear `app/src/components/ConstructorPreguntas.jsx`, `app/src/components/SelectorComunas.jsx`
- crear `app/tests/unit/constructorPreguntas.test.js`

Contratos:

```js
// ConstructorPreguntas: controlado. props { config, errores = {}, onCambiar(nuevaConfig), bloqueoTipos = false }
//  - <ol> de preguntas; cada una <li><fieldset><legend>Pregunta {n}</legend> con:
//    input «Texto de la pregunta {n}» (label visible, maxLength 120), select «Tipo de la pregunta {n}» (TIPOS_PREGUNTA),
//    checkbox «Obligatoria (pregunta {n})», en texto: input number «Máximo de caracteres (pregunta {n})» (1..200),
//    en número: «Valor máximo (pregunta {n})» (0..1000000); en selección: lista de inputs «Opción {k} de la pregunta {n}»,
//    botón «Quitar» (aria-label «Quitar opción {k} de la pregunta {n}») y botón «Agregar opción» (aria-label «Agregar opción a la pregunta {n}»).
//    Botones «Subir» / «Bajar» / «Quitar» con aria-label «Subir pregunta {n}» / «Bajar pregunta {n}» / «Quitar pregunta {n}»
//    (contienen el texto visible: WCAG 2.5.3); «Subir» deshabilitado en la primera, «Bajar» en la última.
//  - Botón «Agregar pregunta»; con MAX_PREGUNTAS queda deshabilitado y se muestra «Llegaste al máximo de 8 preguntas.»
//  - Errores: errores["preguntas.<i>.<campo>"] bajo su control, con aria-invalid y aria-describedby; errores["preguntas"] arriba de la lista.
//  - Región viva <p role="status" aria-live="polite"> siempre montada con: «Pregunta movida a la posición {p} de {total}.»,
//    «Pregunta {n} agregada.», «Pregunta quitada.».
//  - Foco: tras mover, al mismo botón (Subir/Bajar) de la pregunta movida en su nueva posición; si ese botón queda
//    deshabilitado, al otro. Tras agregar, al «Texto de la pregunta {n}» nuevo. Tras quitar, a «Agregar pregunta».
//  - bloqueoTipos=true (formulario con inscritos): el select de tipo de las preguntas ya guardadas queda deshabilitado
//    y aparece bajo la lista «Con inscripciones no se puede cambiar el tipo de una pregunta ya publicada.»
//  - Ayuda fija bajo el título: «No pidas datos sensibles (RUT, dirección, salud, cuentas o claves): el sistema los rechaza.»
//  - Todos los botones con clases `min-h-11 min-w-11 … focus-visible:ring-2 focus-visible:ring-blue-600`, sin depender del color.
//  - Ni drag-and-drop ni atajos de teclado ocultos: todo es botón.
//
// SelectorComunas: props { seleccion: string[] (CUT), onAgregar(cut), onQuitar(cut), error }
//  - input type="search" «Buscar comuna»; bajo él, una lista de botones «Agregar {Nombre}» con filtrarComunas(texto, 8)
//    (excluye las ya elegidas); tras agregar, el texto se limpia y el foco vuelve al buscador.
//  - Elegidas: <ul aria-label="Comunas elegidas"> con «{Nombre}» y botón «Quitar» (aria-label «Quitar {Nombre}»).
//    Sin elegidas: «Aún no eliges comunas.»  Región viva: «{Nombre} agregada.» / «{Nombre} quitada.».
```

Test `app/tests/unit/constructorPreguntas.test.js`:

```js
// @vitest-environment jsdom
// app/tests/unit/constructorPreguntas.test.js — aceptación vp-panel-formularios T3; no modificar sin el arquitecto.
import { describe, it, expect, afterEach, vi } from "vitest";
import * as React from "react";
import { render, cleanup, screen, fireEvent, within } from "@testing-library/react";
import { buscarComuna } from "../../src/lib/comunasChile.js";
import { configVacia, agregarPregunta, actualizarPregunta } from "../../src/lib/formularioConfig.js";

globalThis.React = React;

const { default: ConstructorPreguntas } = await import("../../src/components/ConstructorPreguntas.jsx");
const { default: SelectorComunas } = await import("../../src/components/SelectorComunas.jsx");

afterEach(cleanup);

function Arnes({ inicial, errores = {}, bloqueoTipos = false }) {
  const [config, setConfig] = React.useState(inicial);
  return React.createElement(ConstructorPreguntas, { config, errores, bloqueoTipos, onCambiar: setConfig });
}

const conEtiquetas = (...etiquetas) => etiquetas.reduce(
  (c, etiqueta, i) => actualizarPregunta(agregarPregunta(c), i, { etiqueta }),
  configVacia(),
);

describe("ConstructorPreguntas", () => {
  it("agrega una pregunta y lleva el foco a su texto", () => {
    render(React.createElement(Arnes, { inicial: configVacia() }));
    fireEvent.click(screen.getByRole("button", { name: "Agregar pregunta" }));
    const texto = screen.getByLabelText("Texto de la pregunta 1");
    expect(document.activeElement).toBe(texto);
    expect(screen.getByRole("status").textContent).toBe("Pregunta 1 agregada.");
  });

  it("ordena con botones, el foco sigue a la pregunta y se anuncia", () => {
    render(React.createElement(Arnes, { inicial: conEtiquetas("Turno", "Toldo") }));
    expect(screen.getByRole("button", { name: "Subir pregunta 1" }).disabled).toBe(true);
    expect(screen.getByRole("button", { name: "Bajar pregunta 2" }).disabled).toBe(true);

    fireEvent.click(screen.getByRole("button", { name: "Bajar pregunta 1" }));

    expect(screen.getByLabelText("Texto de la pregunta 1").value).toBe("Toldo");
    expect(screen.getByLabelText("Texto de la pregunta 2").value).toBe("Turno");
    // «Bajar» quedó deshabilitado en la última: el foco pasa a «Subir» de la misma pregunta.
    expect(document.activeElement).toBe(screen.getByRole("button", { name: "Subir pregunta 2" }));
    expect(screen.getByRole("status").textContent).toBe("Pregunta movida a la posición 2 de 2.");

    fireEvent.click(document.activeElement);
    expect(screen.getByLabelText("Texto de la pregunta 1").value).toBe("Turno");
    expect(document.activeElement).toBe(screen.getByRole("button", { name: "Bajar pregunta 1" }));
  });

  it("quita una pregunta y el foco va a Agregar pregunta", () => {
    render(React.createElement(Arnes, { inicial: conEtiquetas("Turno", "Toldo") }));
    fireEvent.click(screen.getByRole("button", { name: "Quitar pregunta 1" }));
    expect(screen.getByLabelText("Texto de la pregunta 1").value).toBe("Toldo");
    expect(screen.queryByLabelText("Texto de la pregunta 2")).toBeNull();
    expect(document.activeElement).toBe(screen.getByRole("button", { name: "Agregar pregunta" }));
    expect(screen.getByRole("status").textContent).toBe("Pregunta quitada.");
  });

  it("con 8 preguntas no deja agregar y lo dice en texto", () => {
    render(React.createElement(Arnes, { inicial: conEtiquetas("a1", "a2", "a3", "a4", "a5", "a6", "a7", "a8") }));
    expect(screen.getByRole("button", { name: "Agregar pregunta" }).disabled).toBe(true);
    expect(screen.getByText("Llegaste al máximo de 8 preguntas.")).toBeTruthy();
  });

  it("la selección edita opciones con botones y los errores se asocian al control", () => {
    const inicial = actualizarPregunta(conEtiquetas("Turno"), 0, { tipo: "seleccion" });
    render(React.createElement(Arnes, { inicial, errores: { "preguntas.0.etiqueta": "Esta pregunta pide un dato personal sensible y no se permite." } }));

    fireEvent.change(screen.getByLabelText("Opción 1 de la pregunta 1"), { target: { value: "Mañana" } });
    fireEvent.click(screen.getByRole("button", { name: "Agregar opción a la pregunta 1" }));
    fireEvent.change(screen.getByLabelText("Opción 2 de la pregunta 1"), { target: { value: "Tarde" } });
    expect(screen.getByLabelText("Opción 2 de la pregunta 1").value).toBe("Tarde");
    fireEvent.click(screen.getByRole("button", { name: "Quitar opción 1 de la pregunta 1" }));
    expect(screen.getByLabelText("Opción 1 de la pregunta 1").value).toBe("Tarde");

    const texto = screen.getByLabelText("Texto de la pregunta 1");
    expect(texto.getAttribute("aria-invalid")).toBe("true");
    const idError = texto.getAttribute("aria-describedby");
    expect(document.getElementById(idError).textContent).toContain("Esta pregunta pide un dato personal sensible y no se permite.");
  });

  it("con inscritos bloquea el tipo de las preguntas publicadas", () => {
    render(React.createElement(Arnes, { inicial: conEtiquetas("Turno"), bloqueoTipos: true }));
    expect(screen.getByLabelText("Tipo de la pregunta 1").disabled).toBe(true);
    expect(screen.getByText("Con inscripciones no se puede cambiar el tipo de una pregunta ya publicada.")).toBeTruthy();
  });

  it("no hay arrastre: ningún elemento es draggable", () => {
    const { container } = render(React.createElement(Arnes, { inicial: conEtiquetas("Turno", "Toldo") }));
    expect(container.querySelector("[draggable='true']")).toBeNull();
  });
});

describe("SelectorComunas", () => {
  it("busca, agrega con botón, vuelve el foco al buscador y permite quitar", () => {
    const rengo = buscarComuna("Rengo");
    const onAgregar = vi.fn();
    const onQuitar = vi.fn();
    const { rerender } = render(React.createElement(SelectorComunas, { seleccion: [], onAgregar, onQuitar }));
    expect(screen.getByText("Aún no eliges comunas.")).toBeTruthy();

    const buscador = screen.getByLabelText("Buscar comuna");
    fireEvent.change(buscador, { target: { value: "reng" } });
    fireEvent.click(screen.getByRole("button", { name: `Agregar ${rengo.nombre}` }));
    expect(onAgregar).toHaveBeenCalledWith(rengo.cut);
    expect(buscador.value).toBe("");
    expect(document.activeElement).toBe(buscador);

    rerender(React.createElement(SelectorComunas, { seleccion: [rengo.cut], onAgregar, onQuitar }));
    const lista = screen.getByRole("list", { name: "Comunas elegidas" });
    fireEvent.click(within(lista).getByRole("button", { name: `Quitar ${rengo.nombre}` }));
    expect(onQuitar).toHaveBeenCalledWith(rengo.cut);

    fireEvent.change(buscador, { target: { value: "reng" } });
    expect(screen.queryByRole("button", { name: `Agregar ${rengo.nombre}` })).toBeNull();
  });
});
```

Comando: `cd app && npx vitest run tests/unit/constructorPreguntas.test.js`
Salida esperada: rojo antes; verde después, 0 fallos.
Criterios: commit `feat(panel): constructor de preguntas y selector de comunas operables solo con teclado`.

## Tarea 4: editor de formulario (crear y configurar, programar ventana y cupo)

Archivos:
- crear `app/src/components/EditorFormulario.jsx`
- crear `app/tests/unit/editorFormulario.test.js`

Contrato:

```js
// props { formulario = null (respuesta de cliente.ver().formulario), cliente, onGuardado(resultado), onCancelar }
//  - Crear (formulario null): título «Nuevo formulario»; campo «Nombre del formulario» (3..120, obligatorio);
//    casilla «Abrir apenas se cree».  Editar: título «Configurar «{nombre}»», el nombre no se edita, se muestra
//    «Enlace público: {url}» y, si tieneInscripciones, el aviso (role="note")
//    «Este formulario ya tiene inscripciones: no puedes quitar preguntas, cambiar su tipo, volverlas obligatorias ni quitar opciones.»
//  - Secciones con <fieldset>/<legend>: «Datos opcionales» (casillas «Pedir edad», «Pedir género»); «Preguntas
//    adicionales» (ConstructorPreguntas; bloqueoTipos = tieneInscripciones); «Comunas» (radios «Solo personas de
//    fuera de Graneros», «Solo estas comunas» (muestra SelectorComunas), «Cualquier comuna»); «Plazo» (datetime-local
//    «Abre el» y «Cierra el», con la ayuda «Vacío: sin fecha. La hora es la de Chile continental.»); «Cupo»
//    (input number «Máximo de inscripciones», ayuda «Vacío: sin tope.»).
//  - Guardar («Crear formulario» / «Guardar cambios»): primero validarLocal; si hay errores no llama a la API.
//    Con errores (locales o de la API 422, vía erroresDeApi) aparece arriba un resumen role="alert" con
//    «Revisa los campos marcados.» y el foco va al primer control con aria-invalid="true".
//    409 cambios_incompatibles ⇒ role="alert" con el mensaje de la API y una <ul> con cada línea de `cambios`.
//    Otro error ⇒ role="alert" con el mensaje del cliente. Mientras guarda, el botón muestra «Guardando…» y está deshabilitado.
//    Éxito ⇒ onGuardado(r).   Botón «Cancelar» ⇒ onCancelar().
//  - El estado del formulario se inicializa con desdeApi(formulario?.configuracion) o configVacia().
```

Test `app/tests/unit/editorFormulario.test.js`:

```js
// @vitest-environment jsdom
// app/tests/unit/editorFormulario.test.js — aceptación vp-panel-formularios T4; no modificar sin el arquitecto.
import { describe, it, expect, afterEach, vi } from "vitest";
import * as React from "react";
import { render, cleanup, screen, fireEvent, waitFor } from "@testing-library/react";

globalThis.React = React;

const { default: EditorFormulario } = await import("../../src/components/EditorFormulario.jsx");

afterEach(cleanup);

const clienteFalso = (sobre = {}) => ({
  crear: vi.fn(async () => ({ ok: true, id: "Nuevo00000000000000A", url: "https://f.test/inscripcion/Nuevo00000000000000A" })),
  configurar: vi.fn(async () => ({ ok: true })),
  ...sobre,
});

describe("EditorFormulario: crear", () => {
  it("crea con la configuración armada en pantalla", async () => {
    const cliente = clienteFalso();
    const onGuardado = vi.fn();
    render(React.createElement(EditorFormulario, { cliente, onGuardado, onCancelar: vi.fn() }));

    fireEvent.change(screen.getByLabelText("Nombre del formulario"), { target: { value: "Feria de Verano" } });
    fireEvent.click(screen.getByLabelText("Pedir edad"));
    fireEvent.click(screen.getByRole("button", { name: "Agregar pregunta" }));
    fireEvent.change(screen.getByLabelText("Texto de la pregunta 1"), { target: { value: "¿Tiene toldo?" } });
    fireEvent.change(screen.getByLabelText("Tipo de la pregunta 1"), { target: { value: "sino" } });
    fireEvent.change(screen.getByLabelText("Máximo de inscripciones"), { target: { value: "150" } });
    fireEvent.click(screen.getByRole("button", { name: "Crear formulario" }));

    await waitFor(() => expect(onGuardado).toHaveBeenCalledTimes(1));
    expect(cliente.crear).toHaveBeenCalledWith({
      nombre: "Feria de Verano",
      abrir: false,
      configuracion: {
        camposOpcionales: { edad: false, genero: true },
        preguntas: [{ id: "pregunta_1", etiqueta: "¿Tiene toldo?", tipo: "sino", obligatoria: false }],
        comunasExcluidas: ["06106"],
        maxInscripciones: 150,
      },
    });
  });

  it("con errores locales no llama a la API y lleva el foco al primer campo inválido", async () => {
    const cliente = clienteFalso();
    render(React.createElement(EditorFormulario, { cliente, onGuardado: vi.fn(), onCancelar: vi.fn() }));
    fireEvent.change(screen.getByLabelText("Nombre del formulario"), { target: { value: "Feria" } });
    fireEvent.click(screen.getByRole("button", { name: "Agregar pregunta" }));
    fireEvent.click(screen.getByRole("button", { name: "Crear formulario" }));

    expect(cliente.crear).not.toHaveBeenCalled();
    expect(screen.getByRole("alert").textContent).toContain("Revisa los campos marcados.");
    expect(document.activeElement).toBe(screen.getByLabelText("Texto de la pregunta 1"));
    expect(screen.getByText("Escribe la pregunta.")).toBeTruthy();
  });

  it("muestra los errores 422 de la API en su campo", async () => {
    const cliente = clienteFalso({
      crear: vi.fn(async () => ({
        ok: false, status: 422, codigo: "validacion", mensaje: "Revisa los campos marcados.",
        errores: { "configuracion.preguntas.0.etiqueta": "Esta pregunta pide un dato personal sensible y no se permite." },
      })),
    });
    render(React.createElement(EditorFormulario, { cliente, onGuardado: vi.fn(), onCancelar: vi.fn() }));
    fireEvent.change(screen.getByLabelText("Nombre del formulario"), { target: { value: "Feria" } });
    fireEvent.click(screen.getByRole("button", { name: "Agregar pregunta" }));
    fireEvent.change(screen.getByLabelText("Texto de la pregunta 1"), { target: { value: "Dirección exacta" } });
    fireEvent.click(screen.getByRole("button", { name: "Crear formulario" }));

    await waitFor(() => expect(screen.getByText("Esta pregunta pide un dato personal sensible y no se permite.")).toBeTruthy());
    const texto = screen.getByLabelText("Texto de la pregunta 1");
    expect(texto.getAttribute("aria-invalid")).toBe("true");
    expect(document.activeElement).toBe(texto);
  });
});

describe("EditorFormulario: configurar", () => {
  const formulario = {
    id: "Form0000000000000001", nombre: "Navidad", url: "https://f.test/inscripcion/Form0000000000000001",
    tieneInscripciones: true,
    configuracion: {
      camposOpcionales: { edad: true, genero: true },
      preguntas: [{ id: "turno", etiqueta: "Turno", tipo: "seleccion", obligatoria: false, opciones: ["Mañana", "Tarde"] }],
      comunasExcluidas: ["06106"],
    },
  };

  it("avisa de las inscripciones, bloquea el tipo y muestra los cambios incompatibles del 409", async () => {
    const cliente = clienteFalso({
      configurar: vi.fn(async () => ({ ok: false, status: 409, codigo: "cambios_incompatibles", mensaje: "Hay inscripciones: esos cambios dejarían respuestas sin sentido.", cambios: ["turno: se eliminó"] })),
    });
    render(React.createElement(EditorFormulario, { formulario, cliente, onGuardado: vi.fn(), onCancelar: vi.fn() }));

    expect(screen.getByRole("heading", { name: "Configurar «Navidad»" })).toBeTruthy();
    expect(screen.getByText("Enlace público: https://f.test/inscripcion/Form0000000000000001")).toBeTruthy();
    expect(screen.getByRole("note").textContent).toContain("Este formulario ya tiene inscripciones");
    expect(screen.getByLabelText("Tipo de la pregunta 1").disabled).toBe(true);
    expect(screen.queryByLabelText("Nombre del formulario")).toBeNull();

    fireEvent.click(screen.getByRole("button", { name: "Quitar pregunta 1" }));
    fireEvent.click(screen.getByRole("button", { name: "Guardar cambios" }));

    await waitFor(() => expect(cliente.configurar).toHaveBeenCalledTimes(1));
    expect(cliente.configurar.mock.calls[0][0]).toBe("Form0000000000000001");
    const alerta = await screen.findByRole("alert");
    expect(alerta.textContent).toContain("Hay inscripciones: esos cambios dejarían respuestas sin sentido.");
    expect(alerta.textContent).toContain("turno: se eliminó");
  });

  it("programa la ventana: manda ISO UTC", async () => {
    const cliente = clienteFalso();
    render(React.createElement(EditorFormulario, { formulario: { ...formulario, tieneInscripciones: false }, cliente, onGuardado: vi.fn(), onCancelar: vi.fn() }));
    fireEvent.change(screen.getByLabelText("Abre el"), { target: { value: "2026-11-12T09:00" } });
    fireEvent.change(screen.getByLabelText("Cierra el"), { target: { value: "2026-11-20T18:00" } });
    fireEvent.click(screen.getByRole("button", { name: "Guardar cambios" }));

    await waitFor(() => expect(cliente.configurar).toHaveBeenCalledTimes(1));
    const enviada = cliente.configurar.mock.calls[0][1];
    expect(enviada.abreEn).toBe(new Date("2026-11-12T09:00").toISOString());
    expect(enviada.cierraEn).toBe(new Date("2026-11-20T18:00").toISOString());
    expect(enviada.preguntas[0]).toEqual({ id: "turno", etiqueta: "Turno", tipo: "seleccion", obligatoria: false, opciones: ["Mañana", "Tarde"] });
  });
});
```

Comando: `cd app && npx vitest run tests/unit/editorFormulario.test.js tests/unit/constructorPreguntas.test.js`
Salida esperada: rojo antes; verde después, 0 fallos.
Criterios: commit `feat(panel): editor de formularios con plazo, cupo y comunas, validado por la API`.

## Tarea 5: pantalla «Formularios», vinculación y entrada en el menú

Archivos:
- crear `app/src/components/GestionFormularios.jsx`, `app/src/components/VincularFormulario.jsx`
- crear `app/src/pages/formularios.astro`
- modificar `app/src/components/GestionFerias.jsx` (solo el enlace del menú lateral, junto a `/usuarios`)
- crear `app/tests/unit/gestionFormularios.test.js`

Contratos:

```js
// GestionFormularios: props { cliente = clienteFormularios(), modo = modoAuthApi(), esperar = (ms) => new Promise((r) => setTimeout(r, ms)) }
//  - Importa `useAuth` de "../hooks/useAuth.js" (el test lo simula ahí). El cliente por defecto se crea una sola vez
//    (useRef/useMemo), no en cada render.
//  - useAuth(): rol fuera de devs/admin ⇒ solo el texto «No tienes permiso para gestionar formularios.» (sin llamar a la API).
//  - modo !== "sanctum" ⇒ <h1>Formularios</h1> + role="note" con MENSAJES_AUTH_API.sanctum_requerido; botones deshabilitados; sin llamar a la API.
//  - Si no: <h1>Formularios</h1>, botón «Nuevo formulario» (abre EditorFormulario en la misma página, sin modal), y
//    una tabla con <caption>Formularios de inscripción</caption> y columnas Nombre | Estado | Plazo | Cupo | Acciones.
//    Estado = textoEstadoFormulario(f) (texto, nunca solo color). Acciones por fila (aria-label con el nombre):
//    «Configurar» (ver(id) ⇒ editor), «Abrir»/«Cerrar» (cambiarEstado; «Abrir» no existe si vinculadoA),
//    «Ver inscritos» (inscritos(id) ⇒ texto «Total: {total} · Confirmadas: {confirmadas}» + « · Cupo: {usados} de {max}» si hay cupo,
//    en una región role="status" de la fila), «Vincular a una feria» (abre VincularFormulario; no existe si vinculadoA).
//  - Lista vacía: «Aún no hay formularios.»  Error del cliente: role="alert" con su mensaje y botón «Reintentar».
//  - Tras crear, configurar o cambiar estado: recarga la lista y anuncia en role="status": «Formulario creado.»,
//    «Cambios guardados.», «Formulario abierto.», «Formulario cerrado.».
//
// VincularFormulario: diálogo (useDialogoModal, role="dialog", aria-modal, título «Vincular «{nombre}» a una feria»)
//  props { formulario, cliente, esperar, onCerrar(terminado:boolean) }
//  - Carga destinos(); select «Feria de destino». Botón «Revisar» ⇒ simularVinculo ⇒ texto «Se copiará 1 inscripción.» /
//    «Se copiarán {n} inscripciones.» y aviso «Después de vincular, el formulario queda cerrado y las confirmaciones
//    pendientes se registran en la feria elegida.» Solo entonces se habilita «Vincular».
//  - «Vincular» ⇒ vincular() (202) ⇒ consulta estadoVinculacion() cada 3000 ms (vía `esperar`) hasta que el estado no sea
//    en_curso, como máximo 100 veces. Progreso en role="status": «Vinculando… esto puede tardar unos minutos.»
//    terminada ⇒ «Vinculación terminada: {copiadas} copiadas, {yaCopiadas} ya estaban, {conflictos} con conflicto.»
//    con_conflictos ⇒ ese mismo texto + « Algunas inscripciones ya existían en la feria con otros datos: avisa a soporte.»
//    fallida ⇒ role="alert" «La vinculación falló. Intenta de nuevo o avisa a soporte.»
//    100 consultas sin terminar ⇒ «La vinculación sigue en curso. Vuelve a revisar en unos minutos.»
//  - Mientras vincula, el diálogo está `bloqueado` (Esc no cierra); al terminar, «Cerrar» ⇒ onCerrar(true).
//  - Al desmontar se dejan de hacer consultas (bandera de cancelación).
//
// formularios.astro: igual que usuarios.astro, con <Layout title="Formularios - Venta de Puestos"
//   description="Formularios de inscripción de ferias"> y <AuthGuard client:load><GestionFormularios client:load /></AuthGuard>.
// GestionFerias.jsx: después del bloque `rol === "devs"` de `/usuarios`, un bloque `(rol === "devs" || rol === "admin") && (<a href="/formularios" …>`
//   con el mismo marcado y clases que el de usuarios, textos «Formularios» y «Inscripciones sin feria».
```

Test `app/tests/unit/gestionFormularios.test.js`:

```js
// @vitest-environment jsdom
// app/tests/unit/gestionFormularios.test.js — aceptación vp-panel-formularios T5; no modificar sin el arquitecto.
import { describe, it, expect, afterEach, beforeEach, vi } from "vitest";
import * as React from "react";
import { readFileSync } from "node:fs";
import { render, cleanup, screen, fireEvent, waitFor, within } from "@testing-library/react";

globalThis.React = React;

const auth = vi.hoisted(() => ({ rol: "admin" }));
vi.mock("../../src/hooks/useAuth.js", () => {
  const useAuth = () => ({ user: { uid: "u1" }, rol: auth.rol, nombre: "Marta", feriasAsignadas: [], loading: false, signOut: vi.fn() });
  return { useAuth, default: useAuth };
});

const { default: GestionFormularios } = await import("../../src/components/GestionFormularios.jsx");

const FORM = { id: "Form0000000000000001", nombre: "Navidad", abierta: true, vinculadoA: null, abreEn: null, cierraEn: null, maxInscripciones: 100, ventana: "abierta" };

const clienteFalso = (sobre = {}) => ({
  listar: vi.fn(async () => ({ ok: true, formularios: [FORM] })),
  ver: vi.fn(async () => ({ ok: true, formulario: { ...FORM, url: "https://f.test/inscripcion/x", tieneInscripciones: false, configuracion: { camposOpcionales: { edad: true, genero: true }, preguntas: [], comunasExcluidas: ["06106"] } } })),
  crear: vi.fn(),
  configurar: vi.fn(),
  cambiarEstado: vi.fn(async () => ({ ok: true })),
  inscritos: vi.fn(async () => ({ ok: true, total: 3, porEstado: {}, confirmadas: 2, cupo: { usados: 3, max: 100 } })),
  destinos: vi.fn(async () => ({ ok: true, ferias: [{ id: "feria-verano", nombre: "Feria de Verano" }] })),
  simularVinculo: vi.fn(async () => ({ ok: true, aCopiar: 1 })),
  vincular: vi.fn(async () => ({ ok: true, estado: "en_curso", aCopiar: 1 })),
  estadoVinculacion: vi.fn()
    .mockResolvedValueOnce({ ok: true, estado: "en_curso", resultado: {} })
    .mockResolvedValueOnce({ ok: true, estado: "terminada", resultado: { copiadas: 1, yaCopiadas: 0, conflictos: 0, sinOrigen: 0 } }),
  ...sobre,
});

const montar = (props) => render(React.createElement(GestionFormularios, { modo: "sanctum", esperar: async () => {}, ...props }));

beforeEach(() => { auth.rol = "admin"; });
afterEach(cleanup);

describe("GestionFormularios", () => {
  it("sin modo sanctum queda deshabilitada con el texto exacto y no llama a la API", async () => {
    const cliente = clienteFalso();
    montar({ cliente, modo: "firebase" });
    expect(screen.getByRole("note").textContent).toBe("La gestión de formularios necesita la sesión de la API municipal. Pide a soporte que la active.");
    expect(cliente.listar).not.toHaveBeenCalled();
  });

  it("un vendedor no ve la pantalla", () => {
    auth.rol = "vendedor";
    const cliente = clienteFalso();
    montar({ cliente });
    expect(screen.getByText("No tienes permiso para gestionar formularios.")).toBeTruthy();
    expect(cliente.listar).not.toHaveBeenCalled();
  });

  it("lista con estado en texto, cierra y cuenta inscritos", async () => {
    const cliente = clienteFalso();
    montar({ cliente });
    const tabla = await screen.findByRole("table", { name: "Formularios de inscripción" });
    const fila = within(tabla).getByText("Navidad").closest("tr");
    expect(within(fila).getByText("Abierto")).toBeTruthy();

    fireEvent.click(within(fila).getByRole("button", { name: "Ver inscritos de Navidad" }));
    await waitFor(() => expect(within(fila).getByText("Total: 3 · Confirmadas: 2 · Cupo: 3 de 100")).toBeTruthy());

    fireEvent.click(within(fila).getByRole("button", { name: "Cerrar Navidad" }));
    await waitFor(() => expect(cliente.cambiarEstado).toHaveBeenCalledWith(FORM.id, false));
    await waitFor(() => expect(cliente.listar).toHaveBeenCalledTimes(2));
    expect(screen.getAllByRole("status").some((n) => n.textContent === "Formulario cerrado.")).toBe(true);
  });

  it("vincula: revisa, confirma y sigue el estado hasta terminar", async () => {
    const cliente = clienteFalso();
    montar({ cliente });
    fireEvent.click(await screen.findByRole("button", { name: "Vincular a una feria Navidad" }));

    const dialogo = await screen.findByRole("dialog", { name: "Vincular «Navidad» a una feria" });
    const vincular = within(dialogo).getByRole("button", { name: "Vincular" });
    expect(vincular.disabled).toBe(true);

    await waitFor(() => expect(within(dialogo).getByLabelText("Feria de destino").options.length).toBeGreaterThan(1));
    fireEvent.change(within(dialogo).getByLabelText("Feria de destino"), { target: { value: "feria-verano" } });
    fireEvent.click(within(dialogo).getByRole("button", { name: "Revisar" }));
    await waitFor(() => expect(within(dialogo).getByText("Se copiará 1 inscripción.")).toBeTruthy());
    expect(cliente.simularVinculo).toHaveBeenCalledWith(FORM.id, "feria-verano");

    fireEvent.click(within(dialogo).getByRole("button", { name: "Vincular" }));
    await waitFor(() => expect(within(dialogo).getByText("Vinculación terminada: 1 copiadas, 0 ya estaban, 0 con conflicto.")).toBeTruthy());
    expect(cliente.vincular).toHaveBeenCalledWith(FORM.id, "feria-verano");
    expect(cliente.estadoVinculacion).toHaveBeenCalledTimes(2);
  });

  it("muestra el error del cliente con Reintentar", async () => {
    const cliente = clienteFalso({ listar: vi.fn(async () => ({ ok: false, status: 403, codigo: "sin_permiso", mensaje: "No tienes permiso para gestionar formularios." })) });
    montar({ cliente });
    expect((await screen.findByRole("alert")).textContent).toContain("No tienes permiso para gestionar formularios.");
    expect(screen.getByRole("button", { name: "Reintentar" })).toBeTruthy();
  });
});

describe("página y menú", () => {
  it("la página monta la isla dentro de AuthGuard y el menú enlaza para devs y admin", () => {
    const pagina = readFileSync(new URL("../../src/pages/formularios.astro", import.meta.url), "utf8");
    expect(pagina).toContain('import GestionFormularios from "../components/GestionFormularios.jsx";');
    expect(pagina).toMatch(/<AuthGuard client:load>\s*<GestionFormularios client:load \/>\s*<\/AuthGuard>/);

    const ferias = readFileSync(new URL("../../src/components/GestionFerias.jsx", import.meta.url), "utf8");
    expect(ferias).toMatch(/\(rol === "devs" \|\| rol === "admin"\) && \(\s*<a\s+href="\/formularios"/);
  });
});
```

Comando: `cd app && npx vitest run tests/unit/gestionFormularios.test.js tests/unit/editorFormulario.test.js tests/unit/constructorPreguntas.test.js tests/unit/formularioConfig.test.js tests/unit/formulariosCliente.test.js`
Salida esperada: rojo antes; verde después, 0 fallos.
Verificación visual (obligatoria, se reporta en `verificacion.txt` con las rutas de las capturas): `cd app && PUBLIC_API_AUTH_MODO=sanctum npx astro dev --port 4391`
y con `chrome-devtools`/`playwright` capturar `/formularios` en 1280×800 y 390×844, claro y oscuro, con el editor
abierto y una pregunta enfocada (foco visible); recorrer con Tab el constructor completo (agregar → texto → tipo →
subir/bajar → quitar) sin ratón. Sin la API arriba se verá el error con «Reintentar»: para capturar la tabla basta
interceptar `GET /api/v1/formularios` con `page.route` en Playwright devolviendo el `FORM` del test (no se commitea).
Criterios: commit `feat(panel): pantalla de formularios con vinculación a feria y entrada en el menú`.

## Tarea 6: verificación final

Sin código nuevo salvo correcciones de lo que estos comandos encuentren (cada corrección con su commit).

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
V="bash $S/verificar.sh vp-panel-formularios final"
cd /home/cesar/Dev/muni/.worktrees/vp-panel-formularios-20261106
$V 'cd app && npm run test:unit'
$V 'cd app && npm --prefix functions run test:unit'
$V 'git diff --exit-code "$(cat /tmp/claude-1000/vp-panel-formularios.base)" -- app/firestore.rules app/functions app/tests/unit/apiAuth.test.js app/tests/unit/apiAuthCableado.test.js'
$V 'bash /tmp/claude-1000/vp-panel-formularios/comparar-reglas.sh'
$V 'cd app && npm run build && test -f dist/formularios/index.html'
$V 'grep -rnE "console\.(log|info|warn|error)" app/src/lib/formulariosCliente.js app/src/lib/formularioConfig.js app/src/components/GestionFormularios.jsx app/src/components/EditorFormulario.jsx app/src/components/ConstructorPreguntas.jsx app/src/components/SelectorComunas.jsx app/src/components/VincularFormulario.jsx; test $? -eq 1'
$V 'red-team-fuzzer .'
$V 'universal-pattern-detector --with-semgrep .'
```

Salida esperada: unitarias verdes, 0 fallos; funciones verdes; sin diff en reglas, funciones ni tests de `apiAuth`;
`comparar-reglas.sh` imprime `IDENTICAS`; build OK con `dist/formularios/index.html`; sin `console.*` en los archivos
nuevos; escáneres exit 0. Si `dist` sale en otra carpeta (config de `astro.config.mjs`), ajusta SOLO la ruta del `test -f`.
Criterios: `git status` limpio salvo `.superpowers/`; `sesion soltar .`.

## Fuera de alcance

- La API (slug `api-formularios-admin`) y la configuración CORS.
- Render de `preguntas`/`camposOpcionales`/comunas en el formulario público `/inscripcion/{id}` (plan aparte del front público).
- Que `GestionFerias.jsx` deje de reescribir el espejo de ferias normales perdiendo la configuración (riesgo heredado);
  configurar desde esta pantalla los espejos de ferias normales.
- Firestore Rules y funciones callable (no se agregan expresiones; la escritura de formularios no pasa por el cliente).
- Ocultar el enlace a admins sin `gestion_ferias` (useAuth no expone permisos; la API responde 403 y la pantalla lo
  dice). Si `vp-permisos-granulares` expone permisos en `useAuth`, se afina en ese plan.
- Borrar formularios, listar datos de los inscritos de un formulario y copiar el enlace al portapapeles.

PLAN_LISTO
