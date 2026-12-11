# Plan: backfill de `municipioId` en ferias, espejos públicos y usuarios (vp-backfill-tenant)

Instrucciones al constructor (obligatorias):
- Repo `muni-graneros/venta-puestos`. Base: rama `feature/claude-auth-exchange-20261106` (trae
  `app/scripts/preflightDatosReglas.mjs`). Trabaja en un worktree nuevo
  `/home/cesar/Dev/muni/.worktrees/vp-backfill-tenant-20261106`, rama `feature/claude-backfill-tenant-20261106`
  creada desde esa base. Antes: `/home/cesar/Dev/scripts/sesion estado .` y `sesion tomar . "backfill tenant"`;
  al terminar `sesion soltar .`.
- Registra CADA verificación con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-backfill-tenant <N|final> [--rojo] '<cmd>'`
  (primero `--rojo` con el test nuevo fallando, después en verde).
- Commits: por tarea, `git add <rutas nuevas exactas>` y `git commit --only -- <rutas>`; mensajes en español,
  convencionales (`feat(scripts): …`, `ci: …`, `test: …`), sin atribución a IA ni `Co-Authored-By`.
- No se agregan dependencias (el script usa solo `node:` y los helpers existentes; nada de `firebase-admin`). Si por
  algo hiciera falta una versión, se obtiene con `npm view <paquete> version`, nunca de memoria.
- Prohibido tocar: `app/firestore.rules`, `app/scripts/preflightDatosReglas.mjs`,
  `app/tests/unit/preflightDatosReglas.test.js`, `app/scripts/verificarTarifas.mjs`, `.github/workflows/ci-cd.yml`
  y la skill del arquitecto.
- El script nunca imprime valores de datos de usuarios ni de ferias: solo IDs de documento, nombres de campo, códigos
  y conteos. El único valor que puede aparecer es el tenant (dato de configuración, no PII). Nunca imprime el token,
  la credencial ni el cuerpo de una respuesta de error.

## Diagnóstico

1. Producción (`ferias-graneros`): 25 `ferias` y 5 `usuarios` sin `municipioId` ni `tenantId`
   (`RUNBOOK-DESPLIEGUE.md:149-150`). Valor del tenant: **`municipio-graneros`** (`RUNBOOK-DESPLIEGUE.md:206`).
2. Reglas nuevas (`vp-reglas-20261106/app/firestore.rules`):
   - `municipioUsuario()` (:61-66): `municipioId` manda aunque esté vacío; si no está, `tenantId`.
   - `mismoMunicipio` (:70-83): la feria vale `municipioId` y si no `tenantId`; feria sin tenant ⇒ `true`.
   - `allow list` de `ferias` (:1017): **solo `devs` o admin/alcalde con `municipioUsuario() == ''`**.
   - Espejo `inscripciones_publicas` (:1425-1455): `municipioId` del espejo **debe ser igual** al de la feria
     (`espejoPublicoBienFormado`, :1440-1441).
3. API Laravel: `UsuarioOperativo::desdeFirebase` lee `tenantId ?? municipioId` (`app/Ferias/UsuarioOperativo.php:79`)
   y rechaza si difiere de `FERIAS_TENANT_ID` (:81). `FirestoreRest.php:174` hace lo mismo con la feria. **Las
   precedencias son opuestas** (reglas: `municipioId` primero; API: `tenantId` primero): escribir solo `municipioId`
   es coherente para ambos únicamente si no existe un `tenantId` distinto ⇒ el script trata un `tenantId` distinto como
   conflicto.
4. Preflight (`vp-auth-exchange-20261106/app/scripts/preflightDatosReglas.mjs`): exporta `CAMPOS_USUARIO` (:32),
   `MUNICIPIO_VALIDO` (:65), `desdeDocumentoFirestore` (:90, descarta `name`/`updateTime`), `tenantDe` (:103),
   `validarDatosReglas` (:139), `formatearInforme` (:257). `urlColeccion` (:110) solo permite `usuarios` y `ferias`
   (:28). Token: `tokenDeAcceso` de `scripts/verificarTarifas.mjs:64` (JWT RS256, alcance `datastore`, :26).
   Admin/alcalde **con** tenant ⇒ error `listado_ferias_bloqueado` (:233-236); sin tenant con ferias con tenant ⇒
   `sin_acceso_ferias_con_municipio` (:237-239).
5. **Consecuencia (bloqueo real, no lo resuelve este plan):** con las reglas nuevas no existe estado de datos en el
   que las ferias tengan municipio y un admin/alcalde pueda listarlas: si el admin no tiene tenant pierde el `get` de
   cada feria (`mismoMunicipio`), si lo tiene pierde el `list` (:1017). El front lista con
   `getDocs(collection(db, "ferias"))` sin filtro (`src/components/GestionFerias.jsx:558`,
   `src/components/GestionUsuarios.jsx:263`). Por eso el script **simula el estado resultante y corre el preflight
   ANTES de escribir**: si el resultado bloquearía a alguien, no escribe nada y sale 1. Hoy, con admins en producción,
   `--aplicar` va a negarse hasta que se resuelva el listado acotado (ver Fuera de alcance).
6. Reglas de `main` (las que hoy están en producción): el espejo exige
   `keys().hasOnly([... 'abierta','actualizado'])` **sin `municipioId`** (`git show origin/main:app/firestore.rules`,
   bloque `match /inscripciones_publicas/{feriaId}` ≈:1074-1080). Escribir `municipioId` en los espejos mientras rigen
   las reglas de `main` rompe toda edición del espejo desde el panel ⇒ el job documenta que `aplicar` se corre después
   de publicar las reglas nuevas.
7. CI: el deploy (`.github/workflows/ci-cd.yml:286-298`) corre solo con `workflow_dispatch` en `main`, runner
   `[self-hosted, munigraneros]`, `environment: production`, guarda `GITHUB_WORKFLOW_REF` (:312-324), grupo
   `venta-puestos-deploy-produccion` (:302-304), credencial con `umask 077` (:384-390), proyecto prohibido
   `venta-puestos|venta-puestos-rescate` (:371-375). El environment no tiene revisores (plan Free, :296-297).
8. La base no tiene `app/functions/` (no hay tests de funciones que correr en esta rama).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, es un script de una sola pasada: núcleo puro (planificar) +
  E/S REST mínima; la inyección de `fetch` como parámetro basta para testear sin abstracciones nuevas.

## Tarea 1 — Núcleo puro: `planificarBackfill`

Archivo nuevo `app/scripts/backfillTenant.mjs` (solo la parte pura en esta tarea) y test
`app/tests/unit/backfillTenant.test.js`.

Contratos exactos (exports):

```js
// Documento con versión: lo que devuelve la lectura REST de este script.
// { id: string, nombre: string /* resource name completo */, updateTime: string, datos: object, tipos: object }

export const COLECCIONES_BACKFILL = Object.freeze(["ferias", "inscripciones_publicas", "usuarios"]);
export const MAX_ESCRITURAS = 500; // límite de un commit de Firestore: un solo commit = atómico

/**
 * @param {{ ferias: Doc[], espejos: Doc[], usuarios: Doc[] }} datos
 * @param {string} tenant  debe cumplir MUNICIPIO_VALIDO (importado del preflight); si no, lanza Error("tenant inválido")
 * @returns {{
 *   escrituras: { coleccion: string, id: string, nombre: string, updateTime: string }[],
 *   conflictos: { coleccion: string, id: string, problema: "municipio_distinto"|"municipio_no_texto", campos: string[] }[],
 *   avisos:     { coleccion: string, id: string, problema: "espejo_sin_feria", campos: string[] }[],
 *   conteos: Record<"ferias"|"inscripciones_publicas"|"usuarios", { total: number, escribir: number, yaCorrectos: number }>
 * }}
 */
export function planificarBackfill({ ferias = [], espejos = [], usuarios = [] } = {}, tenant) {}
```

Regla por documento (igual para las tres colecciones):
- Para cada campo de `["municipioId", "tenantId"]` presente: si no es string ⇒ conflicto `municipio_no_texto`
  (`campos: [campo]`); si es string no vacío y `!== tenant` ⇒ conflicto `municipio_distinto` (`campos: [campo]`).
  Un mismo documento puede sumar un conflicto por campo.
- Sin conflicto: se escribe si `datos.municipioId !== tenant` (falta o es `""`); si ya es `tenant` ⇒ `yaCorrectos`.
- Espejo sin feria del mismo id en `ferias` ⇒ aviso `espejo_sin_feria` (`campos: ["municipioId"]`) y **no** se
  escribe (las reglas exigen igualdad con la feria).
- Orden de `escrituras`: ferias, luego espejos, luego usuarios; dentro de cada colección, por `id` ascendente.
- No muta la entrada.

Test (completo; falla antes porque el módulo no existe):

```js
// app/tests/unit/backfillTenant.test.js — aceptación vp-backfill-tenant T1-T3; no modificar sin el arquitecto.
import { describe, it, expect } from "vitest";
import { planificarBackfill, MAX_ESCRITURAS, COLECCIONES_BACKFILL } from "../../scripts/backfillTenant.mjs";

const T = "municipio-graneros";
const BASE = "projects/ferias-graneros/databases/(default)/documents";
const D = (coleccion, id, datos, updateTime = "2026-11-06T10:00:00.000000Z") =>
  ({ id, nombre: `${BASE}/${coleccion}/${id}`, updateTime, datos, tipos: {} });
const claves = (lista) => lista.map((p) => `${p.coleccion}/${p.id}:${p.problema}:${p.campos.join(",")}`);

describe("planificarBackfill", () => {
  it("marca ferias, espejos y usuarios sin municipio, en orden y con su updateTime", () => {
    const plan = planificarBackfill({
      ferias: [D("ferias", "f2", { nombre: "B" }), D("ferias", "f1", { nombre: "A", municipioId: "" })],
      espejos: [D("inscripciones_publicas", "f1", { nombre: "A" }, "2026-11-06T11:00:00.000000Z")],
      usuarios: [D("usuarios", "u1", { rol: "vendedor", activo: true, feriasAsignadas: ["f1"] })],
    }, T);
    expect(plan.conflictos).toEqual([]);
    expect(plan.avisos).toEqual([]);
    expect(plan.escrituras).toEqual([
      { coleccion: "ferias", id: "f1", nombre: `${BASE}/ferias/f1`, updateTime: "2026-11-06T10:00:00.000000Z" },
      { coleccion: "ferias", id: "f2", nombre: `${BASE}/ferias/f2`, updateTime: "2026-11-06T10:00:00.000000Z" },
      { coleccion: "inscripciones_publicas", id: "f1", nombre: `${BASE}/inscripciones_publicas/f1`, updateTime: "2026-11-06T11:00:00.000000Z" },
      { coleccion: "usuarios", id: "u1", nombre: `${BASE}/usuarios/u1`, updateTime: "2026-11-06T10:00:00.000000Z" },
    ]);
    expect(plan.conteos).toEqual({
      ferias: { total: 2, escribir: 2, yaCorrectos: 0 },
      inscripciones_publicas: { total: 1, escribir: 1, yaCorrectos: 0 },
      usuarios: { total: 1, escribir: 1, yaCorrectos: 0 },
    });
  });

  it("es idempotente: lo que ya tiene el tenant no se vuelve a escribir", () => {
    const plan = planificarBackfill({
      ferias: [D("ferias", "f1", { municipioId: T })],
      espejos: [D("inscripciones_publicas", "f1", { municipioId: T })],
      usuarios: [D("usuarios", "u1", { municipioId: T }), D("usuarios", "u2", { tenantId: T })],
    }, T);
    // u2 tiene tenantId correcto pero no municipioId: se completa municipioId (las reglas lo leen primero).
    expect(plan.escrituras.map((e) => `${e.coleccion}/${e.id}`)).toEqual(["usuarios/u2"]);
    expect(plan.conteos.ferias).toEqual({ total: 1, escribir: 0, yaCorrectos: 1 });
    expect(plan.conteos.usuarios).toEqual({ total: 2, escribir: 1, yaCorrectos: 1 });
  });

  it("nunca sobrescribe un municipio distinto: lo reporta como conflicto en municipioId o tenantId", () => {
    const plan = planificarBackfill({
      ferias: [D("ferias", "f1", { municipioId: "otra-comuna" }), D("ferias", "f2", {})],
      espejos: [],
      usuarios: [
        D("usuarios", "u1", { tenantId: "otra-comuna" }),
        D("usuarios", "u2", { municipioId: T, tenantId: "otra-comuna" }),
        D("usuarios", "u3", { municipioId: 7 }),
      ],
    }, T);
    expect(claves(plan.conflictos)).toEqual([
      "ferias/f1:municipio_distinto:municipioId",
      "usuarios/u1:municipio_distinto:tenantId",
      "usuarios/u2:municipio_distinto:tenantId",
      "usuarios/u3:municipio_no_texto:municipioId",
    ]);
    expect(plan.escrituras.map((e) => `${e.coleccion}/${e.id}`)).toEqual(["ferias/f2"]);
  });

  it("no escribe un espejo cuya feria no existe y lo avisa", () => {
    const plan = planificarBackfill({ ferias: [], espejos: [D("inscripciones_publicas", "x", {})], usuarios: [] }, T);
    expect(plan.escrituras).toEqual([]);
    expect(claves(plan.avisos)).toEqual(["inscripciones_publicas/x:espejo_sin_feria:municipioId"]);
  });

  it("rechaza un tenant inválido y no muta la entrada", () => {
    const ferias = [D("ferias", "f1", { nombre: "A" })];
    expect(() => planificarBackfill({ ferias }, "")).toThrow("tenant inválido");
    expect(() => planificarBackfill({ ferias }, "evil/../x")).toThrow("tenant inválido");
    planificarBackfill({ ferias }, T);
    expect(ferias[0].datos).toEqual({ nombre: "A" });
  });

  it("expone las colecciones y el límite de un commit atómico", () => {
    expect(COLECCIONES_BACKFILL).toEqual(["ferias", "inscripciones_publicas", "usuarios"]);
    expect(MAX_ESCRITURAS).toBe(500);
  });
});
```

Verificación: `verificar.sh vp-backfill-tenant 1 --rojo 'cd app && npx vitest run tests/unit/backfillTenant.test.js'`
(falla: módulo inexistente) y luego sin `--rojo` ⇒ `6 passed`.

Criterios: función pura sin E/S; importa `MUNICIPIO_VALIDO` desde `./preflightDatosReglas.mjs` (no lo copia).

## Tarea 2 — REST: lectura con versión, cuerpo del commit y simulación

En `app/scripts/backfillTenant.mjs` agregar (exports exactos):

```js
const HOST_FIRESTORE = "https://firestore.googleapis.com"; // fijo; nunca viene de argumentos
export function urlLectura(projectId, coleccion, { campos = [], pageToken } = {}) {}
//  - projectId debe cumplir /^[a-z][a-z0-9-]{4,28}[a-z0-9]$/ (mismo que el preflight) o lanza "projectId inválido"
//  - coleccion ∈ COLECCIONES_BACKFILL o lanza "colección no permitida"
//  - pageSize=300, un mask.fieldPaths por campo, pageToken si viene (mismo formato que urlColeccion del preflight)
export function urlCommit(projectId) {}
//  - `${HOST_FIRESTORE}/v1/projects/${projectId}/databases/(default)/documents:commit`, mismo control de projectId
export function desdeDocumentoConVersion(doc, projectId, coleccion) {}
//  - { ...desdeDocumentoFirestore(doc), nombre: doc.name, updateTime: doc.updateTime }
//  - lanza "documento inesperado" si doc.name no empieza por
//    `projects/${projectId}/databases/(default)/documents/${coleccion}/` o si falta updateTime
export function cuerpoCommit(escrituras, tenant) {}
//  - lanza "demasiadas escrituras" si escrituras.length > MAX_ESCRITURAS (no se parte: un commit = atómico)
//  - { writes: escrituras.map(e => ({ update: { name: e.nombre, fields: { municipioId: { stringValue: tenant } } },
//      updateMask: { fieldPaths: ["municipioId"] }, currentDocument: { updateTime: e.updateTime } })) }
export function simularPostEstado({ ferias, usuarios }, escrituras, tenant) {}
//  - devuelve { ferias, usuarios } NUEVOS (copias) con datos.municipioId = tenant en los docs escritos; no muta
```

Test (agregar al mismo archivo, al final):

```js
import {
  urlLectura, urlCommit, desdeDocumentoConVersion, cuerpoCommit, simularPostEstado,
} from "../../scripts/backfillTenant.mjs";

describe("REST del backfill", () => {
  it("arma URLs con host fijo y rechaza proyectos o colecciones ajenas", () => {
    expect(urlLectura("ferias-graneros", "inscripciones_publicas", { campos: ["municipioId", "tenantId"], pageToken: "a=" })).toBe(
      "https://firestore.googleapis.com/v1/projects/ferias-graneros/databases/(default)/documents/inscripciones_publicas?pageSize=300&mask.fieldPaths=municipioId&mask.fieldPaths=tenantId&pageToken=a%3D",
    );
    expect(urlCommit("ferias-graneros")).toBe(
      "https://firestore.googleapis.com/v1/projects/ferias-graneros/databases/(default)/documents:commit",
    );
    expect(() => urlLectura("evil.com/x", "ferias")).toThrow("projectId inválido");
    expect(() => urlLectura("ferias-graneros", "config")).toThrow("colección no permitida");
    expect(() => urlCommit("x")).toThrow("projectId inválido");
  });

  it("conserva name y updateTime, y rechaza documentos de otra ruta", () => {
    const doc = {
      name: "projects/ferias-graneros/databases/(default)/documents/ferias/f1",
      updateTime: "2026-11-06T10:00:00.123456Z",
      fields: { nombre: { stringValue: "A" } },
    };
    expect(desdeDocumentoConVersion(doc, "ferias-graneros", "ferias")).toEqual({
      id: "f1", nombre: doc.name, updateTime: doc.updateTime, datos: { nombre: "A" }, tipos: { nombre: "stringValue" },
    });
    expect(() => desdeDocumentoConVersion({ ...doc, name: "projects/otro/databases/(default)/documents/ferias/f1" }, "ferias-graneros", "ferias")).toThrow("documento inesperado");
    expect(() => desdeDocumentoConVersion({ ...doc, updateTime: undefined }, "ferias-graneros", "ferias")).toThrow("documento inesperado");
  });

  it("el commit escribe solo municipioId con precondición updateTime, en un único lote", () => {
    const e = { coleccion: "ferias", id: "f1", nombre: "projects/p/databases/(default)/documents/ferias/f1", updateTime: "t1" };
    expect(cuerpoCommit([e], "municipio-graneros")).toEqual({
      writes: [{
        update: { name: e.nombre, fields: { municipioId: { stringValue: "municipio-graneros" } } },
        updateMask: { fieldPaths: ["municipioId"] },
        currentDocument: { updateTime: "t1" },
      }],
    });
    expect(() => cuerpoCommit(Array.from({ length: 501 }, () => e), "municipio-graneros")).toThrow("demasiadas escrituras");
  });

  it("simula el estado resultante sin mutar la entrada", () => {
    const ferias = [{ id: "f1", datos: { nombre: "A" } }, { id: "f2", datos: { nombre: "B" } }];
    const usuarios = [{ id: "u1", datos: { rol: "devs" } }];
    const post = simularPostEstado({ ferias, usuarios }, [
      { coleccion: "ferias", id: "f1" }, { coleccion: "usuarios", id: "u1" }, { coleccion: "inscripciones_publicas", id: "f1" },
    ], "municipio-graneros");
    expect(post.ferias.map((f) => f.datos.municipioId)).toEqual(["municipio-graneros", undefined]);
    expect(post.usuarios[0].datos.municipioId).toBe("municipio-graneros");
    expect(ferias[0].datos).toEqual({ nombre: "A" });
    expect(usuarios[0].datos).toEqual({ rol: "devs" });
  });
});
```

Verificación: `verificar.sh vp-backfill-tenant 2 --rojo '…'` y en verde
`cd app && npx vitest run tests/unit/backfillTenant.test.js` ⇒ `10 passed`.

## Tarea 3 — Orquestación `ejecutar` y CLI

Exports exactos:

```js
export function parsearArgs(argv) {}
//  argv = process.argv.slice(2). Forma: <projectId> --tenant <id> [--dry-run | --aplicar]
//  - dry-run es el defecto; --dry-run y --aplicar juntos ⇒ Error("modo ambiguo"); flag desconocido ⇒ Error("argumento desconocido")
//  - valida projectId (regex del preflight) y tenant (MUNICIPIO_VALIDO) ⇒ Error("projectId inválido"/"tenant inválido")
//  - devuelve { projectId, tenant, aplicar: boolean }

export async function ejecutar({ projectId, tenant, aplicar, token, fetchImpl = fetch, log = console.log }) {}
//  Devuelve el código de salida (0 | 1). Pasos:
//  1. Lee usuarios (mask CAMPOS_USUARIO del preflight: sin correo ni nombre), ferias (sin máscara: el preflight
//     necesita todas las claves) e inscripciones_publicas (mask ["municipioId","tenantId"]), paginando.
//     Error de red o HTTP ≠ 200 ⇒ log `::error::backfill: no se pudo leer <coleccion> (HTTP <n|sin respuesta>)`, 1.
//  2. plan = planificarBackfill(...). Log por escritura: `::notice::escribir <coleccion>/<id> (municipioId)`;
//     por aviso `::warning::<coleccion>/<id>:<problema> (<campos>)`; por conflicto
//     `::error::<coleccion>/<id>:<problema> (<campos>)`; resumen
//     `::notice::backfill: <n> escrituras (ferias <a>, espejos <b>, usuarios <c>), <k> conflictos, tenant <tenant>`.
//     Hay conflictos ⇒ 1 (no escribe nada).
//  3. Simulación: validarDatosReglas(simularPostEstado(...)); si hay errores ⇒ imprime formatearInforme(...) y
//     `::error::backfill: el estado resultante no pasa el preflight; no se escribe nada` ⇒ 1 (también en dry-run).
//  4. dry-run ⇒ `::notice::backfill: dry-run, sin escrituras` ⇒ 0.
//  5. aplicar con escrituras > 0: POST urlCommit con cuerpoCommit(...) (Authorization Bearer, timeout 15 s).
//     HTTP 200 ⇒ sigue. 400/409 ⇒ `::error::backfill: un documento cambió durante el backfill (precondición); vuelva a correr`
//     ⇒ 1. Otro ⇒ `::error::backfill: commit rechazado (HTTP <n>)` ⇒ 1. Nunca imprime el cuerpo de la respuesta.
//  6. Post-verificación: relee las 3 colecciones; re-planifica (debe dar 0 escrituras y 0 conflictos) y corre
//     validarDatosReglas sobre lo leído; imprime formatearInforme. Limpio ⇒ `::notice::backfill: aplicado y verificado` ⇒ 0;
//     si no ⇒ `::error::backfill: verificación posterior fallida` ⇒ 1.
//
//  main(): parsearArgs (error ⇒ `::error::backfill: <mensaje>` a stderr, exit 2); token con
//  tokenDeAcceso(process.env.GOOGLE_APPLICATION_CREDENTIALS ?? "") dentro de try (falla o null ⇒
//  `::error::backfill: sin credencial`, exit 1); process.exit(await ejecutar(...)).
//  Guardia de ejecución directa igual a preflightDatosReglas.mjs:324.
```

Test (agregar al final del archivo):

```js
import { spawnSync } from "node:child_process";
import { fileURLToPath } from "node:url";
import { parsearArgs, ejecutar } from "../../scripts/backfillTenant.mjs";

const SCRIPT = fileURLToPath(new URL("../../scripts/backfillTenant.mjs", import.meta.url));
const P = "ferias-graneros";
const RAIZ = `projects/${P}/databases/(default)/documents`;
const valor = (v) => typeof v === "boolean" ? { booleanValue: v }
  : Array.isArray(v) ? { arrayValue: { values: v.map(valor) } } : { stringValue: v };
const rest = (coleccion, id, datos, updateTime = "2026-11-06T10:00:00.000000Z") => ({
  name: `${RAIZ}/${coleccion}/${id}`, updateTime,
  fields: Object.fromEntries(Object.entries(datos).map(([k, v]) => [k, valor(v)])),
});

/** fetch falso: estado en memoria; el commit aplica municipioId y cambia updateTime. */
function fetchFalso(estado, { commitStatus = 200 } = {}) {
  const llamadas = [];
  const fn = async (url, opciones = {}) => {
    llamadas.push({ url, opciones });
    if (url.endsWith(":commit")) {
      if (commitStatus === 200) {
        for (const w of JSON.parse(opciones.body).writes) {
          const [coleccion, id] = w.update.name.split("/").slice(-2);
          const doc = estado[coleccion].find((d) => d.name.endsWith(`/${coleccion}/${id}`));
          doc.fields.municipioId = w.update.fields.municipioId;
          doc.updateTime = "2026-11-06T12:00:00.000000Z";
        }
      }
      return { status: commitStatus, ok: commitStatus === 200, json: async () => ({ secreto: "no-imprimir" }) };
    }
    const coleccion = new URL(url).pathname.split("/").pop();
    return { status: 200, ok: true, json: async () => ({ documents: estado[coleccion] }) };
  };
  fn.llamadas = llamadas;
  return fn;
}
const estadoBase = () => ({
  ferias: [rest("ferias", "f1", { nombre: "A", activa: true })],
  inscripciones_publicas: [rest("inscripciones_publicas", "f1", { nombre: "A" })],
  usuarios: [
    rest("usuarios", "u1", { rol: "vendedor", activo: true, feriasAsignadas: ["f1"] }),
    rest("usuarios", "u0", { rol: "devs", activo: true }),
  ],
});
const capturar = () => { const lineas = []; const log = (l) => lineas.push(String(l)); return { lineas, log }; };

describe("CLI y ejecución", () => {
  it("parsea argumentos con dry-run por defecto y rechaza combinaciones inválidas", () => {
    expect(parsearArgs([P, "--tenant", "municipio-graneros"])).toEqual({ projectId: P, tenant: "municipio-graneros", aplicar: false });
    expect(parsearArgs([P, "--tenant", "municipio-graneros", "--aplicar"]).aplicar).toBe(true);
    expect(() => parsearArgs([P, "--tenant", "municipio-graneros", "--aplicar", "--dry-run"])).toThrow("modo ambiguo");
    expect(() => parsearArgs([P, "--tenant", "a b"])).toThrow("tenant inválido");
    expect(() => parsearArgs(["evil.com", "--tenant", "x"])).toThrow("projectId inválido");
    expect(() => parsearArgs([P, "--tenant", "x", "--force"])).toThrow("argumento desconocido");
  });

  it("dry-run lista lo que escribiría y no hace commit", async () => {
    const f = fetchFalso(estadoBase());
    const { lineas, log } = capturar();
    expect(await ejecutar({ projectId: P, tenant: "municipio-graneros", aplicar: false, token: "tk", fetchImpl: f, log })).toBe(0);
    expect(f.llamadas.some((l) => l.url.endsWith(":commit"))).toBe(false);
    expect(lineas).toContain("::notice::escribir ferias/f1 (municipioId)");
    expect(lineas).toContain("::notice::escribir usuarios/u1 (municipioId)");
    expect(lineas.join("\n")).not.toMatch(/"A"|nombre: A/);
  });

  it("aplicar hace UN commit con precondición y verifica después", async () => {
    const estado = estadoBase();
    const f = fetchFalso(estado);
    const { lineas, log } = capturar();
    expect(await ejecutar({ projectId: P, tenant: "municipio-graneros", aplicar: true, token: "tk", fetchImpl: f, log })).toBe(0);
    const commits = f.llamadas.filter((l) => l.url.endsWith(":commit"));
    expect(commits).toHaveLength(1);
    const writes = JSON.parse(commits[0].opciones.body).writes;
    expect(writes).toHaveLength(4);
    expect(writes.every((w) => w.currentDocument.updateTime === "2026-11-06T10:00:00.000000Z")).toBe(true);
    expect(commits[0].opciones.headers.Authorization).toBe("Bearer tk");
    expect(lineas).toContain("::notice::backfill: aplicado y verificado");
    // Segunda corrida: idempotente, sin commit.
    const g = fetchFalso(estado);
    expect(await ejecutar({ projectId: P, tenant: "municipio-graneros", aplicar: true, token: "tk", fetchImpl: g, log })).toBe(0);
    expect(g.llamadas.some((l) => l.url.endsWith(":commit"))).toBe(false);
  });

  it("municipio distinto: reporta, sale 1 y no escribe nada", async () => {
    const estado = estadoBase();
    estado.ferias.push(rest("ferias", "f9", { nombre: "Z", municipioId: "otra-comuna" }));
    const f = fetchFalso(estado);
    const { lineas, log } = capturar();
    expect(await ejecutar({ projectId: P, tenant: "municipio-graneros", aplicar: true, token: "tk", fetchImpl: f, log })).toBe(1);
    expect(f.llamadas.some((l) => l.url.endsWith(":commit"))).toBe(false);
    expect(lineas).toContain("::error::ferias/f9:municipio_distinto (municipioId)");
  });

  it("si el estado resultante bloquea a un admin, no escribe (listado de ferias)", async () => {
    const estado = estadoBase();
    estado.usuarios.push(rest("usuarios", "u2", { rol: "admin", activo: true }));
    const f = fetchFalso(estado);
    const { lineas, log } = capturar();
    expect(await ejecutar({ projectId: P, tenant: "municipio-graneros", aplicar: true, token: "tk", fetchImpl: f, log })).toBe(1);
    expect(f.llamadas.some((l) => l.url.endsWith(":commit"))).toBe(false);
    expect(lineas).toContain("::error::usuarios/u2:listado_ferias_bloqueado (municipioId)");
    expect(lineas).toContain("::error::backfill: el estado resultante no pasa el preflight; no se escribe nada");
  });

  it("precondición fallida: sale 1 sin imprimir el cuerpo de la respuesta", async () => {
    const f = fetchFalso(estadoBase(), { commitStatus: 400 });
    const { lineas, log } = capturar();
    expect(await ejecutar({ projectId: P, tenant: "municipio-graneros", aplicar: true, token: "tk", fetchImpl: f, log })).toBe(1);
    expect(lineas).toContain("::error::backfill: un documento cambió durante el backfill (precondición); vuelva a correr");
    expect(lineas.join("\n")).not.toContain("no-imprimir");
  });

  it("los usuarios se leen con máscara mínima (sin correo ni nombre)", async () => {
    const f = fetchFalso(estadoBase());
    await ejecutar({ projectId: P, tenant: "municipio-graneros", aplicar: false, token: "tk", fetchImpl: f, log: () => {} });
    const urlUsuarios = f.llamadas.find((l) => l.url.includes("/documents/usuarios?")).url;
    expect(urlUsuarios).toContain("mask.fieldPaths=rol");
    expect(urlUsuarios).not.toMatch(/mask\.fieldPaths=(email|correo|nombre)/);
  });

  it("CLI: argumentos inválidos ⇒ 2; sin credencial ⇒ 1, sin filtrar secretos", () => {
    const malo = spawnSync(process.execPath, [SCRIPT, P, "--tenant", "a b"], { encoding: "utf8" });
    expect(malo.status).toBe(2);
    expect(malo.stderr).toContain("::error::backfill: tenant inválido");
    const sinCred = spawnSync(process.execPath, [SCRIPT, P, "--tenant", "municipio-graneros"], {
      encoding: "utf8", env: { ...process.env, GOOGLE_APPLICATION_CREDENTIALS: "/no/existe.json" },
    });
    expect(sinCred.status).toBe(1);
    expect(`${sinCred.stdout}${sinCred.stderr}`).toContain("::error::backfill: sin credencial");
    expect(`${sinCred.stdout}${sinCred.stderr}`).not.toMatch(/private_key|BEGIN PRIVATE/);
  });
});
```

Nota para el constructor: el preflight reporta `listado_ferias_bloqueado` con `campos: [campo]` donde `campo` es
`municipioId` tras la simulación; si la línea exacta difiere por el formato de `formatearInforme`, el test manda
(no cambies el preflight: ajusta tu simulación para que el usuario simulado tenga `municipioId`).

Verificación: `verificar.sh vp-backfill-tenant 3 --rojo '…'` y en verde
`cd app && npx vitest run tests/unit/backfillTenant.test.js` ⇒ `18 passed`; además
`cd app && npx vitest run tests/unit/preflightDatosReglas.test.js` sigue verde.

## Tarea 4 — Job manual del CI (zona sensible)

Archivo nuevo `.github/workflows/backfill-tenant.yml` (no se toca `ci-cd.yml`). Contenido obligatorio:

- `name: Backfill de tenant (manual)`; `on: workflow_dispatch` **únicamente**, con inputs:
  `modo` (`type: choice`, `options: [dry-run, aplicar]`, `default: dry-run`, `required: true`) y
  `tenant` (`type: string`, `default: municipio-graneros`, `required: true`).
- `permissions: contents: read` a nivel de workflow.
- Un job `backfill`: `if: github.ref == 'refs/heads/main'`; `runs-on: [self-hosted, munigraneros]`;
  `environment: production`; `timeout-minutes: 15`;
  `concurrency: { group: venta-puestos-deploy-produccion, cancel-in-progress: false }` (mismo grupo que el deploy:
  nunca corre a la vez que una publicación de reglas); `defaults.run.working-directory: app`.
- Pasos, en orden:
  1. Guardia `GITHUB_WORKFLOW_REF` terminada en `@refs/heads/main` (copiar el paso de `ci-cd.yml:312-324`, con
     `working-directory: ${{ github.workspace }}`).
  2. Guardia de actor para `aplicar`: con `env: MODO: "${{ inputs.modo }}"`, si `MODO == aplicar` y
     `GITHUB_ACTOR != GITHUB_REPOSITORY_OWNER` ⇒ `::error::aplicar solo lo dispara el owner del repo` y exit 1
     (el environment no tiene revisores en plan Free; esta es la aprobación).
  3. `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7` con `persist-credentials: false`.
  4. `actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7`, `node-version: 22`, sin caché.
     Sin `npm ci` (el script no tiene dependencias).
  5. `Backfill` con `env:` `FIREBASE_PROJECT_ID`, `FIREBASE_SERVICE_ACCOUNT`, `PUBLIC_FIREBASE_PROJECT_ID` (secrets),
     `GOOGLE_APPLICATION_CREDENTIALS: "${{ runner.temp }}/firebase-service-account.json"`,
     `MODO: "${{ inputs.modo }}"`, `TENANT: "${{ inputs.tenant }}"`; `run` con `set -euo pipefail`, las mismas
     guardias de `ci-cd.yml:365-376` (faltantes, proyecto ≠ público, proyectos prohibidos), `umask 077`,
     `rm -f` + `printf` + `chmod 600` del archivo de credencial, y:
     ```bash
     case "$MODO" in
       dry-run) FLAG=--dry-run ;;
       aplicar) FLAG=--aplicar ;;
       *) echo "::error::modo inválido"; exit 1 ;;
     esac
     node scripts/backfillTenant.mjs "$FIREBASE_PROJECT_ID" --tenant "$TENANT" "$FLAG"
     ```
  6. `Borrar credencial` con `if: always()`: `rm -f "$RUNNER_TEMP/firebase-service-account.json"`.
- Comentario de cabecera (español) que diga: correr primero `dry-run`; `aplicar` solo **después** de publicar las
  reglas nuevas (las de `main` rechazan `municipioId` en el espejo) y con el listado acotado de ferias resuelto; el
  script se niega solo si el resultado bloquearía a alguien.
- Ningún `${{ inputs.* }}` dentro de un `run:` (inyección): solo en `env:`.

Test `app/tests/unit/backfillTenantWorkflow.test.js` (completo):

```js
// Aceptación vp-backfill-tenant T4 — no modificar sin el arquitecto.
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";

const yml = readFileSync(new URL("../../../.github/workflows/backfill-tenant.yml", import.meta.url), "utf8");
const lineas = yml.split("\n");

describe("workflow backfill-tenant", () => {
  it("solo se dispara a mano, en main, en el runner y environment del deploy", () => {
    expect(yml).toMatch(/^on:\s*\n\s+workflow_dispatch:/m);
    expect(yml).not.toMatch(/^\s+(push|pull_request|pull_request_target|schedule|workflow_run):/m);
    expect(yml).toMatch(/if:\s*github\.ref == 'refs\/heads\/main'/);
    expect(yml).toMatch(/runs-on:\s*\[self-hosted, munigraneros\]/);
    expect(yml).toMatch(/environment:\s*production/);
    expect(yml).toMatch(/group:\s*venta-puestos-deploy-produccion/);
    expect(yml).toMatch(/cancel-in-progress:\s*false/);
    expect(yml).toMatch(/\*@refs\/heads\/main\)/);
    expect(yml).toMatch(/^permissions:\s*\n\s+contents:\s*read/m);
  });
  it("modo dry-run por defecto y aplicar solo para el owner", () => {
    expect(yml).toMatch(/options:\s*\[dry-run, aplicar\]/);
    expect(yml).toMatch(/default:\s*dry-run/);
    expect(yml).toContain("GITHUB_REPOSITORY_OWNER");
  });
  it("los inputs nunca se interpolan dentro de run:", () => {
    for (const l of lineas.filter((x) => x.includes("${{ inputs."))) {
      expect(l).toMatch(/^\s+(MODO|TENANT):\s*"\$\{\{ inputs\.(modo|tenant) \}\}"\s*$/);
    }
  });
  it("credencial con permisos mínimos, checkout sin credenciales y limpieza siempre", () => {
    expect(yml).toContain("umask 077");
    expect(yml).toContain("persist-credentials: false");
    expect(yml).toMatch(/if:\s*always\(\)[\s\S]*rm -f "\$RUNNER_TEMP\/firebase-service-account\.json"/);
    expect(yml).toMatch(/venta-puestos\|venta-puestos-rescate\)/);
    expect(yml).toContain('node scripts/backfillTenant.mjs "$FIREBASE_PROJECT_ID" --tenant "$TENANT" "$FLAG"');
  });
});
```

Verificación: `--rojo` (archivo inexistente) y en verde
`cd app && npx vitest run tests/unit/backfillTenantWorkflow.test.js` ⇒ `4 passed`; además
`verificar.sh vp-backfill-tenant 4 'actionlint .github/workflows/backfill-tenant.yml'` si `actionlint` está instalado
(si no está, regístralo como no disponible; no lo instales con curl|sh).

## Tarea 5 — Verificación final

Sin cambios de código salvo correcciones que exijan estos comandos (cada una en su commit `fix(...)`).

1. `verificar.sh vp-backfill-tenant final 'cd app && npm run test:unit'` ⇒ 0 fallos.
2. Funciones: la base no tiene `app/functions/` ⇒ registra
   `verificar.sh vp-backfill-tenant final 'test ! -d app/functions'` (salida 0) como constancia.
3. Reglas sin tocar: `verificar.sh vp-backfill-tenant final 'git diff --exit-code feature/claude-auth-exchange-20261106 -- app/firestore.rules app/scripts/preflightDatosReglas.mjs app/scripts/verificarTarifas.mjs .github/workflows/ci-cd.yml'`
   ⇒ salida 0. Reglas contra la línea base: copia FUERA del repo `/tmp/claude-1000/vp-venta-servidor/emu-exec.sh` a
   `/tmp/claude-1000/vp-backfill-tenant/emu-exec.sh` cambiando solo `WT=/home/cesar/Dev/muni/.worktrees/vp-backfill-tenant-20261106`
   y `TMPCFG=/tmp/claude-1000/vp-backfill-tenant/firebase.test.json`; corre
   `verificar.sh vp-backfill-tenant final 'cd app && bash /tmp/claude-1000/vp-backfill-tenant/emu-exec.sh firestore "npx vitest run tests/reglas --no-file-parallelism"'`
   y compara el total y los fallos con el mismo comando sobre la base (worktree
   `/home/cesar/Dev/muni/.worktrees/vp-auth-exchange-20261106`, en solo lectura): **sin fallos nuevos**.
4. `verificar.sh vp-backfill-tenant final 'cd app && npm run build'` ⇒ salida 0.
5. `verificar.sh vp-backfill-tenant final 'red-team-fuzzer .'` y
   `verificar.sh vp-backfill-tenant final 'universal-pattern-detector --with-semgrep .'` ⇒ salida 0 (1 = hallazgo alto:
   corregir en commit propio y repetir).
6. `git status --porcelain` limpio; `git log --oneline feature/claude-auth-exchange-20261106..HEAD` = 4 commits
   (+ correcciones). No push, no PR, no correr el job. `sesion soltar .`.

## Fuera de alcance

- **Listado acotado de ferias para admin/alcalde con tenant** (bloqueante para que `--aplicar` pase con los admins
  reales): cambiar `allow list` de `ferias` (`firestore.rules:1017`) a un listado con restricción de consulta
  `resource.data.municipioId == municipioUsuario()` y filtrar con `where("municipioId", "==", tenant)` en
  `GestionFerias.jsx:558` y `GestionUsuarios.jsx:263`, más ajustar `listado_ferias_bloqueado` del preflight. Va en un
  slug propio (`vp-listado-ferias-tenant`) sobre la rama de reglas.
- Correr el job o escribir en producción (lo dispara César, primero `dry-run`).
- Backfill de `tenantId` (el script escribe solo `municipioId`; un `tenantId` distinto es conflicto). Paso B4 del
  runbook (5 usuarios con `tenantId` por consola) y su secuencia con §6.1.
- Subcolecciones de ferias (puestos, ventas, inscripciones), `configuracion/*`, Auth custom claims.
- Cambios en la API Laravel (precedencia `tenantId ?? municipioId`).
- Publicación de reglas, `ci-cd.yml`, revisores del environment.

PLAN_LISTO
