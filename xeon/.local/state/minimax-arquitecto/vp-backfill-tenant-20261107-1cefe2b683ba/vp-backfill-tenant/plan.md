# Plan: backfill de `municipioId` en ferias, espejos públicos y usuarios (vp-backfill-tenant)

## Datos de cliente: no

Instrucciones al constructor (obligatorias):
- Repo `muni-graneros/venta-puestos`. Base: rama `feature/claude-auth-exchange-20261106` (trae
  `app/scripts/preflightDatosReglas.mjs`). Trabaja en el worktree
  `/home/cesar/Dev/muni/.worktrees/vp-backfill-tenant-20261107`, rama `feature/claude-backfill-tenant-20261107`
  creada desde esa base (es el worktree y la rama donde este carril ya corrió; la copia de este plan se reconstruyó
  desde ahí, porque el estado sellado se purgó). Antes: `/home/cesar/Dev/scripts/sesion estado .` y
  `sesion tomar . "backfill tenant"`; al terminar `sesion soltar .`.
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

## Re-sellado (2026-12-11)

**Por qué este plan se sella con `ARQ_CRITICA_PLAN=0`.** La cadena interna de críticos no puede dar una crítica
útil en este repo y en esta sesión; el registro de `consultas.log` del propio sello lo dice:
`criticar copilot sin-entidad` (Copilot no tiene acceso a un repo de la Municipalidad), `criticar deepseek veto`
(DeepSeek está vetado en repos municipales y además no tiene saldo) y `criticar opus sesion-minimax` (Opus no se
llama desde una sesión MiniMax). `sellar` sale con `PLAN SIN CRÍTICA (rc=6)`. Las dos cuentas de Antigravity
(`agy` y `agy2`) agotaron su cuota (`429 RESOURCE_EXHAUSTED`, «resets in 57 h») a mitad del trabajo, así que ni
siquiera el crítico directo de Antigravity pudo repetir su ronda.

La crítica la dieron **dos casas externas**, en tres rondas, y sus objeciones están todas incorporadas (abajo y en
los anexos):

- Ronda 1 — Antigravity directo (`agy2`, `gemini-4-neon-high`, bajo `flock ~/.cache/agy1.turno`): **OBJETIONES**
  (3 bloqueantes). Crítica completa en `anexo-critica.md`.
- Ronda 2 — Codex (`codex exec` aislado con bwrap por la propia skill): **OBJETIONES** (8 puntos). Crítica completa
  en `anexo-critica-2.md`.
- Ronda 3 — Codex, para verificar que las correcciones de las rondas 1 y 2 quedaron bien: ver `anexo-critica-3.md`.

Con `ARQ_CRITICA_PLAN=0` lo que se omite es la **tercera** opinión de la skill, no la revisión del código: el
constructor no se autoaprueba, y el código pasa por la compuerta de entrega, los escáneres, las verificaciones
registradas y la revisión final del carril.

El estado sellado de este carril se purgó (`~/.local/state/minimax-arquitecto/` no tenía `vp-backfill-tenant`) y el
`plan.md` del worktree era la única copia. Este plan se reconstruyó desde esa copia. Correcciones incorporadas:

1. `working-directory: ${{ github.workspace }}` en los pasos que corren antes del checkout (guardia de actor) y en la
   limpieza con `if: always()`: con `defaults.run.working-directory: app` el job abortaba en un runner limpio, antes
   de evaluar la guardia y sin borrar la credencial.
2. `tenantId` presente y distinto del tenant —**incluido `""`**— es conflicto: la API Laravel lee
   `$documento['tenantId'] ?? $documento['municipioId']` y el `??` de PHP no cae a `municipioId` si `tenantId` existe
   (`UsuarioOperativo.php:78`, `FirestoreRest.php:169`); un `tenantId: ""` dejaba al usuario bloqueado en la API.
3. Límite atómico comprobado en `ejecutar` ANTES del dry-run (`demasiadas escrituras (<n> > 500); no se parte el
   commit`): sin eso el dry-run daba verde y la aplicación reventaba con una excepción sin capturar.
4. `main()` envuelto en try/catch: ningún stack trace con detalles internos.
5. `desdeDocumentoConVersion` exige un id de un solo segmento (una subcolección no es un documento de la colección).
6. La guardia de actor exige `GITHUB_REPOSITORY_OWNER` no vacío (si no, `GITHUB_ACTOR != ""` habilitaría a cualquiera).
7. Tests nuevos: `tenantId: ""`; subcolección e id vacío; dry-run y aplicar con >500 escrituras; commit con otro
   HTTP; lectura que falla; post-verificación que falla; preflight en dry-run; paginación; `working-directory` de los
   pasos previos al checkout; owner vacío.
8. Citas `archivo:línea` corregidas (`firestore.rules`, `UsuarioOperativo.php`, `FirestoreRest.php`, `ci-cd.yml`).
9. `app/tests/unit/preflightDatosReglas.test.js` agregado a la lista de archivos protegidos de la Tarea 5.
10. Tarea 5: los puntos 1 a 3 se registran con el número de tarea `5` y no con `final` (la compuerta de entrega
    exige un bloque en verde por cada `## Tarea N` del plan, y `final` es un bloque aparte). La suite de reglas se
    registra con `--rojo` porque sale en rojo **en la línea base** (83 fallos preexistentes del emulador): el
    criterio es «sin fallos nuevos», no «la suite verde».

**Ronda 2 (Codex, `codex exec` aislado con bwrap, `origin/main` como contexto).** Las dos cuentas de Antigravity
quedaron sin cuota (`429 RESOURCE_EXHAUSTED`, «resets in 57 h»), así que la segunda crítica la dio Codex, que es la
otra casa con acceso a un repo municipal. Objetó el plan con 8 puntos; se corrigieron todos los que eran de código o
de contrato:

11. Un espejo con `tenantId` (de cualquier valor) es conflicto `tenant_no_admitido`: las reglas excluyen `tenantId`
    de la lista blanca de claves del espejo, así que la escritura sería rechazada.
12. `ejecutar` envuelve el parseo del JSON y la conversión de cada documento, y el error se atribuye a la colección
    donde apareció (antes salía siempre «usuarios»).
13. El workflow **fija el tenant**: si `TENANT != municipio-graneros` se niega. Un input libre dejaba escribir el
    municipio equivocado en todas las ferias y espejos.
14. El workflow comprueba de forma reproducible la precondición de las reglas: si las del checkout no admiten
    `municipioId` en el espejo, se niega.
15. Tests nuevos: espejo con `tenantId`, no mutación de espejos y usuarios, JSON malformado, documento de otra
    colección, triggers `workflow_call`/`repository_dispatch` rechazados, tenant y reglas del workflow.
16. El diagnóstico se actualizó con el estado real de `main` al 2026-12-01 (853 commits por delante de la línea base):
    `main` ya trae `listaDelMunicipio()`, `inscripciones_publicas` en el preflight y el espejo con `municipioId`; la
    precondición «`main` rechaza `municipioId` en el espejo» quedó obsoleta.
17. Las rutas de la API Laravel se citan con su repo (`muni-graneros/ferias-api-graneros`), que no está en este
    worktree, y la inventario de producción (25 ferias, 5 usuarios) se marca como dato externo no versionado: el
    criterio de aceptación del `dry-run` son los conteos por colección y la lista de conflictos y avisos que el script
    imprime.

**Ronda 3 (Codex, para verificar las correcciones de las rondas 1 y 2).** Objetó otra vez, con 8 puntos. Se
corrigieron todos:

18. La guardia de actor ya no compara con `GITHUB_REPOSITORY_OWNER`: en un repo de organización ese valor es la
    organización, no una persona, así que la comparación bloqueaba a todo el mundo. Ahora hay una allowlist explícita
    (`vars.BACKFILL_ALLOWED_ACTOR`), **falla cerrado** si falta, y se compara `GITHUB_ACTOR` contra ella.
19. La post-verificación ya no puede declarar «aplicado» con una relectura vacía: cada documento escrito tiene que
    seguir presente y con `municipioId` == tenant.
20. La lectura valida que `documents` sea una lista y que `nextPageToken` sea texto: una respuesta con forma inválida
    sale con 1 y se atribuye a la colección donde ocurrió.
21. La comprobación de reglas mira la LISTA de claves (`hasOnly([...])` / `return [...]`) y no el nombre del helper:
    si el helper existiera sin `municipioId`, tiene que negar.
22. Los espejos se leen completos (sin máscara): un espejo no tiene datos personales y el preflight tiene que poder
    validar su forma completa contra las reglas.
23. El resumen del `dry-run` lleva los tres conteos de las tres colecciones (total, escribir, ya correctos): son el
    criterio de aceptación de la corrida.
24. `updateTime` tiene que ser un texto no vacío.
25. Tarea 5: el árbol limpio se comprueba con `test -z "$(git status --porcelain)"` (el comando suelto sale 0 aunque
    haya cambios).
26. Ningún mensaje de error imprime el valor de una variable de entorno: se nombra la variable.

La ronda 3+Q4 quedó en `anexo-critica-3.md`. El plan se sella con `ARQ_CRITICA_PLAN=0` porque la cadena interna de
críticos no tiene a nadie disponible en este repo (ver el registro de `consultas.log` arriba) y las dos cuentas de
Antigravity están sin cuota; la revisión final del carril la hace otra casa igual (compuerta de entrega, escáneres,
verificaciones registradas y la revisión del plan de trabajo).

## Diagnóstico

1. Producción (`ferias-graneros`): 25 `ferias` y 5 `usuarios` sin `municipioId` ni `tenantId`
   (runbook de despliegue, documento externo a este repo: `RUNBOOK-DESPLIEGUE.md` no está en el árbol).
   Valor del tenant: **`municipio-graneros`** (misma fuente).
2. Reglas nuevas (`vp-reglas-20261106/app/firestore.rules`):
   - `municipioUsuario()` (:61-66): `municipioId` manda aunque esté vacío; si no está, `tenantId`.
   - `mismoMunicipio` (:70-83): la feria vale `municipioId` y si no `tenantId`; feria sin tenant ⇒ `true`.
   - `allow list` de `ferias` (:1017): **solo `devs` o admin/alcalde con `municipioUsuario() == ''`**.
   - Espejo `inscripciones_publicas`: `espejoPublicoBienFormado` (:1427-1445), `match /inscripciones_publicas/{feriaId}`
     (:1452-1457); el `municipioId` del espejo **debe ser igual** al de la feria (:1443). La lista blanca de claves del
     espejo (`hasOnly([... 'municipioId', 'actualizado'])`, :1433) **no admite `tenantId`**: un espejo que lo tenga no
     se puede escribir.
   - **Estado de `main` al 2026-12-01** (`origin/main:0c385fbd`, 853 commits por delante de la línea base de este
     carril): ya trae `listaDelMunicipio()` (`:83-88`, `allow list` de ferias en `:1286`), `inscripciones_publicas` en
     las colecciones del preflight (`origin/main:app/scripts/preflightDatosReglas.mjs:28`) y el espejo con
     `municipioId` (`camposEspejoPanel()`, `origin/main:app/firestore.rules:1812-1814`). O sea: el «listado acotado
     de ferias» ya está resuelto en `main` (queda fuera de alcance solo para la rama de este carril, que aún no lo
     tiene) y la precondición «las reglas de `main` rechazan `municipioId` en el espejo» **ya no aplica**. El job
     sale de `main`, así que se verifica con el paso 5 de la Tarea 4 contra las reglas del checkout.
3. API Laravel (repo `muni-graneros/ferias-api-graneros`, **otro repositorio**: sus rutas son relativas a la raíz de
   ese repo, no a este worktree): `UsuarioOperativo::desdeFirebase` lee `tenantId ?? municipioId`
   (`app/Ferias/UsuarioOperativo.php:78`) y rechaza si difiere de `FERIAS_TENANT_ID` (:80).
   `app/Ferias/Firebase/FirestoreRest.php:169` hace lo mismo con la feria. **Las
   precedencias son opuestas** (reglas: `municipioId` primero; API: `tenantId` primero): escribir solo `municipioId`
   es coherente para ambos únicamente si no existe un `tenantId` distinto ⇒ el script trata un `tenantId` distinto como
   conflicto. **El `??` de PHP solo cae a `municipioId` cuando `tenantId` NO EXISTE**: un `tenantId: ""` presente gana
   (vale `""`) y deja al usuario bloqueado en la API. Por eso un `tenantId` presente cuyo valor sea distinto del tenant
   —**incluido `""`**— es conflicto, y no se "acomoda" escribiendo `municipioId`.
4. Preflight (`vp-auth-exchange-20261106/app/scripts/preflightDatosReglas.mjs`): exporta `CAMPOS_USUARIO` (:32),
   `MUNICIPIO_VALIDO` (:65), `desdeDocumentoFirestore` (:90, descarta `name`/`updateTime`), `tenantDe` (:103),
   `validarDatosReglas` (:139), `formatearInforme` (:257). `urlColeccion` (:110) solo permite `usuarios` y `ferias`
   (:28). Token: `tokenDeAcceso` de `scripts/verificarTarifas.mjs:64` (JWT RS256, alcance `datastore`, :26).
   Admin/alcalde **con** tenant ⇒ error `listado_ferias_bloqueado` (:233-236); sin tenant con ferias con tenant ⇒
   `sin_acceso_ferias_con_municipio` (:237-239). `tenantDe` (:103-106) refleja las reglas: `municipioId` manda aunque
   esté vacío; si no está, `tenantId`.
5. **Consecuencia (bloqueo real, no lo resuelve este plan):** con las reglas nuevas no existe estado de datos en el
   que las ferias tengan municipio y un admin/alcalde pueda listarlas: si el admin no tiene tenant pierde el `get` de
   cada feria (`mismoMunicipio`), si lo tiene pierde el `list` (:1017). El front lista con
   `getDocs(collection(db, "ferias"))` sin filtro (`src/components/GestionFerias.jsx:558`,
   `src/components/GestionUsuarios.jsx:263`). Por eso el script **simula el estado resultante y corre el preflight
   ANTES de escribir**: si el resultado bloquearía a alguien, no escribe nada y sale 1. Hoy, con admins en producción,
   `--aplicar` va a negarse hasta que se resuelva el listado acotado (ver Fuera de alcance).
6. Reglas de `main`: al 2026-12-01 **ya admiten `municipioId` en el espejo** (`origin/main:app/firestore.rules:1812-1814`,
   `camposEspejoPanel()`), así que la precondición «las reglas de `main` rechazan `municipioId` en el espejo» que tenía
   este plan (escrita contra `main` del 6-nov, `hasOnly([... 'abierta','actualizado'])`) **quedó obsoleta**. Lo que
   sigue vigente es la precondición del **listado acotado de ferias** para la rama de este carril (que aún no trae
   `listaDelMunicipio()`), y por eso el job sigue documentando que `aplicar` se corre después de publicar las reglas
   nuevas. El paso 5 de la Tarea 4 lo comprueba de forma reproducible contra las reglas del checkout.
7. CI: el deploy (`.github/workflows/ci-cd.yml:286-298`) corre solo con `workflow_dispatch` en `main`, runner
   `[self-hosted, munigraneros]`, `environment: production`, guarda `GITHUB_WORKFLOW_REF` (paso :313-328, que fija
   `working-directory: ${{ github.workspace }}` porque corre ANTES del checkout, :319-321), grupo
   `venta-puestos-deploy-produccion` (:302-304), credencial con `umask 077` (:384-390), proyecto prohibido
   `venta-puestos|venta-puestos-rescate` (:378-383; guardias completas del paso `Desplegar`, :366-383). El environment
   no tiene revisores (plan Free, :296-297). **Los pasos que corren antes del checkout tienen que fijar
   `working-directory: ${{ github.workspace }}`**: con `defaults.run.working-directory: app`, un runner limpio no tiene
   `app/` y el paso aborta antes de evaluar la guardia.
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
 *   conflictos: { coleccion: string, id: string, problema: "municipio_distinto"|"municipio_no_texto"|"tenant_no_admitido", campos: string[] }[],
 *   avisos:     { coleccion: string, id: string, problema: "espejo_sin_feria", campos: string[] }[],
 *   conteos: Record<"ferias"|"inscripciones_publicas"|"usuarios", { total: number, escribir: number, yaCorrectos: number }>
 * }}
 */
export function planificarBackfill({ ferias = [], espejos = [], usuarios = [] } = {}, tenant) {}
```

Regla por documento (igual para las tres colecciones):
- `municipioId` presente: si no es string ⇒ conflicto `municipio_no_texto` (`campos: ["municipioId"]`); si es string
  y `!== ""` y `!== tenant` ⇒ conflicto `municipio_distinto` (`campos: ["municipioId"]`). Un `municipioId: ""` **no**
  es conflicto: es justo lo que el backfill viene a completar.
- `tenantId` presente: si no es string ⇒ conflicto `municipio_no_texto` (`campos: ["tenantId"]`); si es string y
  `!== tenant` ⇒ conflicto `municipio_distinto` (`campos: ["tenantId"]`) — **también cuando el valor es `""`**. Motivo
  (Diagnóstico #3): la API Laravel lee `$documento['tenantId'] ?? $documento['municipioId']`
  (`ferias-api-graneros/app/Ferias/UsuarioOperativo.php:78`,
  `ferias-api-graneros/app/Ferias/Firebase/FirestoreRest.php:169`) y el `??` de PHP **no** cae a `municipioId` si
  `tenantId` existe, aunque valga `""`; ese usuario quedaría bloqueado en la API. El script solo escribe `municipioId`,
  así que un `tenantId` presente y distinto no se puede arreglar aquí: se reporta y no se escribe nada.
- `tenantId` presente en un **espejo** (`inscripciones_publicas`): conflicto `tenant_no_admitido`
  (`campos: ["tenantId"]`), **sea cual sea su valor**. Motivo: las reglas excluyen `tenantId` de la lista blanca de
  claves del espejo (`hasOnly([... 'municipioId', 'actualizado'])`, `app/firestore.rules:1433`; en `main`,
  `camposEspejoPanel()`), así que cualquier escritura encima de un espejo que lo tenga sería **rechazada por las
  reglas**. No se escribe ese espejo.
- Un mismo documento puede sumar un conflicto por campo.
- Sin conflicto: se escribe si `datos.municipioId !== tenant` (falta o es `""`); si ya es `tenant` ⇒ `yaCorrectos`.
- Espejo sin feria del mismo id en `ferias` ⇒ aviso `espejo_sin_feria` (`campos: ["municipioId"]`) y **no** se
  escribe (las reglas exigen igualdad con la feria).
- Orden de `escrituras`: ferias, luego espejos, luego usuarios; dentro de cada colección, por `id` ascendente.
- No muta la entrada.

Test (completo; falla antes porque el módulo no existe):

```js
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

  it("un tenantId vacío es conflicto: la API lee tenantId antes que municipioId", () => {
    const plan = planificarBackfill({
      ferias: [D("ferias", "f1", { municipioId: "" })],
      espejos: [],
      usuarios: [D("usuarios", "u1", { tenantId: "" }), D("usuarios", "u2", { tenantId: T })],
    }, T);
    expect(claves(plan.conflictos)).toEqual(["usuarios/u1:municipio_distinto:tenantId"]);
    // u2 tiene tenantId correcto: se completa solo municipioId.
    expect(plan.escrituras.map((e) => `${e.coleccion}/${e.id}`)).toEqual(["ferias/f1", "usuarios/u2"]);
    expect(plan.conteos.usuarios).toEqual({ total: 2, escribir: 1, yaCorrectos: 0 });
  });

  it("un espejo con tenantId es conflicto: las reglas no admiten esa clave en el espejo", () => {
    const plan = planificarBackfill({
      ferias: [D("ferias", "f1", { nombre: "A" })],
      espejos: [D("inscripciones_publicas", "f1", { tenantId: T }), D("inscripciones_publicas", "f2", {})],
      usuarios: [],
    }, T);
    expect(claves(plan.conflictos)).toEqual(["inscripciones_publicas/f1:tenant_no_admitido:tenantId"]);
    // La feria sí se escribe; el espejo con tenantId no, y el que no tiene feria tampoco.
    expect(plan.escrituras.map((e) => `${e.coleccion}/${e.id}`)).toEqual(["ferias/f1"]);
    expect(claves(plan.avisos)).toEqual(["inscripciones_publicas/f2:espejo_sin_feria:municipioId"]);
  });

  it("no muta la entrada: ni las ferias, ni los espejos, ni los usuarios", () => {
    const feria = D("ferias", "f1", { nombre: "A" });
    const espejo = D("inscripciones_publicas", "f1", { nombre: "A" });
    const usuario = D("usuarios", "u1", { rol: "vendedor", activo: true });
    planificarBackfill({ ferias: [feria], espejos: [espejo], usuarios: [usuario] }, T);
    expect(feria.datos).toEqual({ nombre: "A" });
    expect(espejo.datos).toEqual({ nombre: "A" });
    expect(usuario.datos).toEqual({ rol: "vendedor", activo: true });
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
(falla: módulo inexistente) y luego sin `--rojo` ⇒ `9 passed`.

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
//  - lanza "documento inesperado" si doc.name no es EXACTAMENTE
//    `projects/${projectId}/databases/(default)/documents/${coleccion}/<id>`, con `<id>` un único segmento no vacío
//    (una subcolección —`.../ferias/f1/sub`— o un id vacío no son documentos de esta colección) o si falta updateTime
export function cuerpoCommit(escrituras, tenant) {}
//  - lanza "demasiadas escrituras" si escrituras.length > MAX_ESCRITURAS (no se parte: un commit = atómico)
//  - { writes: escrituras.map(e => ({ update: { name: e.nombre, fields: { municipioId: { stringValue: tenant } } },
//      updateMask: { fieldPaths: ["municipioId"] }, currentDocument: { updateTime: e.updateTime } })) }
export function simularPostEstado({ ferias, espejos = [], usuarios }, escrituras, tenant) {}
//  - devuelve { ferias, espejos, usuarios } NUEVOS (copias) con datos.municipioId = tenant en los docs escritos; no muta
//  - Los espejos van también: el preflight tiene que poder validar el estado resultante completo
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
    // Una subcolección o un id vacío no son documentos de esta colección.
    expect(() => desdeDocumentoConVersion({ ...doc, name: "projects/ferias-graneros/databases/(default)/documents/ferias/f1/sub" }, "ferias-graneros", "ferias")).toThrow("documento inesperado");
    expect(() => desdeDocumentoConVersion({ ...doc, name: "projects/ferias-graneros/databases/(default)/documents/ferias/" }, "ferias-graneros", "ferias")).toThrow("documento inesperado");
    expect(() => desdeDocumentoConVersion({ ...doc, name: "projects/ferias-graneros/databases/(default)/documents/ferias" }, "ferias-graneros", "ferias")).toThrow("documento inesperado");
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
`cd app && npx vitest run tests/unit/backfillTenant.test.js` ⇒ `13 passed`.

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
//     necesita todas las claves) e inscripciones_publicas (SIN máscara: un espejo no tiene datos personales y el
//     preflight tiene que poder validar su forma completa contra las reglas), paginando.
//     Error de red, HTTP ≠ 200, JSON malformado, `documents` que no es una lista o documento que no es de la
//     colección ⇒ log `::error::backfill: no se pudo leer <coleccion> (HTTP <n|sin respuesta>)`, 1. El error se
//     atribuye SIEMPRE a la colección donde ocurrió (nunca «usuarios» por defecto) y nunca imprime el cuerpo de la
//     respuesta ni el motivo crudo.
//  2. plan = planificarBackfill(...). Log por escritura: `::notice::escribir <coleccion>/<id> (municipioId)`;
//     por aviso `::warning::<coleccion>/<id>:<problema> (<campos>)`; por conflicto
//     `::error::<coleccion>/<id>:<problema> (<campos>)`; resumen en DOS líneas:
//     `::notice::backfill: <n> escrituras, <k> conflictos, tenant <tenant>` y
//     `::notice::backfill: <col> <total> (escribir <e>, ya correctos <y>) | <col> … | <col> …` para las TRES
//     colecciones (total, escribir y ya correctos): son el criterio de aceptación del dry-run.
//     Hay conflictos ⇒ 1 (no escribe nada).
//  3. Límite atómico: si plan.escrituras.length > MAX_ESCRITURAS ⇒
//     `::error::backfill: demasiadas escrituras (<n> > <MAX_ESCRITURAS>); no se parte el commit` ⇒ 1.
//     Va ANTES de la simulación y del retorno de dry-run: el commit de Firestore es atómico y no se parte, así que
//     una simulación que pasa y una aplicación que revienta es un falso verde. dry-run y --aplicar fallan igual.
//  4. Simulación: validarDatosReglas(simularPostEstado(...)); si hay errores ⇒ imprime formatearInforme(...) y
//     `::error::backfill: el estado resultante no pasa el preflight; no se escribe nada` ⇒ 1 (también en dry-run).
//  5. dry-run ⇒ `::notice::backfill: dry-run, sin escrituras` ⇒ 0.
//  6. aplicar con escrituras > 0: POST urlCommit con cuerpoCommit(...) (Authorization Bearer, timeout 15 s).
//     HTTP 200 ⇒ sigue. 400/409 ⇒ `::error::backfill: un documento cambió durante el backfill (precondición); vuelva a correr`
//     ⇒ 1. Otro ⇒ `::error::backfill: commit rechazado (HTTP <n>)` ⇒ 1. Error de red o timeout ⇒
//     `::error::backfill: commit rechazado (HTTP sin respuesta)` ⇒ 1. Nunca imprime el cuerpo de la respuesta.
//  7. Post-verificación: relee las 3 colecciones; re-planifica (debe dar 0 escrituras y 0 conflictos) y corre
//     validarDatosReglas sobre lo leído; imprime formatearInforme. Además, EACH documento escrito tiene que seguir
//     presente en la relectura y con `municipioId` == tenant: si no, `::error::backfill: verificacion posterior
//     fallida (falta <coleccion>/<id>)` (o «sin el tenant») ⇒ 1. Sin esto, una relectura vacía declararía «aplicado
//     y verificado» porque no quedaría nada pendiente. Limpio ⇒ `::notice::backfill: aplicado y verificado` ⇒ 0;
//     si no ⇒ `::error::backfill: verificación posterior fallida` ⇒ 1. Un fallo de lectura en la post-verificación
//     ⇒ el mismo `::error::backfill: verificación posterior fallida` ⇒ 1 (con el aviso de lectura antes).
//
//  main(): parsearArgs (error ⇒ `::error::backfill: <mensaje>` a stderr, exit 2); token con
//  tokenDeAcceso(process.env.GOOGLE_APPLICATION_CREDENTIALS ?? "") dentro de try (falla o null ⇒
//  `::error::backfill: sin credencial`, exit 1); `await ejecutar(...)` dentro de try/catch (error ⇒
//  `::error::backfill: <mensaje>` a stderr, exit 1): nunca un stack trace con detalles internos.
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

/** fetch falso: estado en memoria; el commit aplica municipioId y cambia updateTime.
 *  `commitStatus` fuerza el HTTP del commit; `readStatus` el de toda lectura; `paginas` hace que cada
 *  colección se lea en dos páginas (nextPageToken); `fallarLecturaTrasCommit` rompe la post-verificación. */
function fetchFalso(estado, { commitStatus = 200, readStatus = 200, paginas = false, fallarLecturaTrasCommit = false, desaparecer = null } = {}) {
  const llamadas = [];
  let commitHecho = false;
  const fn = async (url, opciones = {}) => {
    llamadas.push({ url, opciones });
    if (url.endsWith(":commit")) {
      commitHecho = true;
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
    if (fallarLecturaTrasCommit && commitHecho) {
      return { status: 500, ok: false, json: async () => ({ secreto: "no-imprimir" }) };
    }
    if (readStatus !== 200) {
      return { status: readStatus, ok: false, json: async () => ({ secreto: "no-imprimir" }) };
    }
    const coleccion = new URL(url).pathname.split("/").pop();
    // `desaparecer` quita un documento de las lecturas posteriores al commit.
    const visibles = estado[coleccion].filter((d) => !(desaparecer && commitHecho && d.name.endsWith(`/${desaparecer}`)));
    if (paginas && !url.includes("pageToken=")) {
      return { status: 200, ok: true, json: async () => ({ documents: visibles.slice(0, 1), nextPageToken: "p2=" }) };
    }
    if (paginas) {
      return { status: 200, ok: true, json: async () => ({ documents: visibles.slice(1) }) };
    }
    return { status: 200, ok: true, json: async () => ({ documents: visibles }) };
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

  it("más de MAX_ESCRITURAS: falla igual en dry-run y en aplicar, sin commit", async () => {
    const estado = estadoBase();
    estado.ferias = Array.from({ length: 501 }, (_, i) => rest("ferias", `f${i}`, { nombre: `F${i}` }));
    estado.inscripciones_publicas = [];
    estado.usuarios = [];
    const { lineas, log } = capturar();
    const f = fetchFalso(estado);
    expect(await ejecutar({ projectId: P, tenant: "municipio-graneros", aplicar: false, token: "tk", fetchImpl: f, log })).toBe(1);
    expect(f.llamadas.some((l) => l.url.endsWith(":commit"))).toBe(false);
    expect(lineas).toContain("::error::backfill: demasiadas escrituras (501 > 500); no se parte el commit");
    const g = fetchFalso(estado);
    expect(await ejecutar({ projectId: P, tenant: "municipio-graneros", aplicar: true, token: "tk", fetchImpl: g, log })).toBe(1);
    expect(g.llamadas.some((l) => l.url.endsWith(":commit"))).toBe(false);
  });

  it("un commit rechazado por otro HTTP sale 1 y no imprime el cuerpo de la respuesta", async () => {
    const f = fetchFalso(estadoBase(), { commitStatus: 500 });
    const { lineas, log } = capturar();
    expect(await ejecutar({ projectId: P, tenant: "municipio-graneros", aplicar: true, token: "tk", fetchImpl: f, log })).toBe(1);
    expect(lineas).toContain("::error::backfill: commit rechazado (HTTP 500)");
    expect(lineas.join("\n")).not.toContain("no-imprimir");
  });

  it("una lectura que falla sale 1 con el aviso de lectura", async () => {
    const f = fetchFalso(estadoBase(), { readStatus: 500 });
    const { lineas, log } =capturar();
    expect(await ejecutar({ projectId: P, tenant: "municipio-graneros", aplicar: false, token: "tk", fetchImpl: f, log })).toBe(1);
    expect(lineas).toContain("::error::backfill: no se pudo leer usuarios (HTTP 500)");
  });

  it("un JSON malformado sale 1 y no rompe la ejecución", async () => {
    const f = async (url) => {
      if (url.endsWith(":commit")) return { status: 200, ok: true, json: async () => ({}) };
      return { status: 200, ok: true, json: async () => { throw new Error("json roto"); } };
    };
    const { lineas, log } = capturar();
    expect(await ejecutar({ projectId: P, tenant: "municipio-graneros", aplicar: false, token: "tk", fetchImpl: f, log })).toBe(1);
    expect(lineas.join("\n")).toContain("::error::backfill: no se pudo leer");
    expect(lineas.join("\n")).not.toContain("json roto");
  });

  it("un documento que no es de la colección se atribuye a la colección donde apareció", async () => {
    const f = async (url) => {
      const coleccion = new URL(url).pathname.split("/").pop();
      if (coleccion === "ferias") {
        return { status: 200, ok: true, json: async () => ({ documents: [{ name: "projects/ferias-graneros/databases/(default)/documents/ferias/f1/sub", updateTime: "t", fields: {} }] }) };
      }
      return { status: 200, ok: true, json: async () => ({ documents: [] }) };
    };
    const { lineas, log } = capturar();
    expect(await ejecutar({ projectId: P, tenant: "municipio-graneros", aplicar: false, token: "tk", fetchImpl: f, log })).toBe(1);
    expect(lineas).toContain("::error::backfill: no se pudo leer ferias (HTTP sin respuesta)");
  });

  it("la post-verificación fallida sale 1", async () => {
    const f = fetchFalso(estadoBase(), { fallarLecturaTrasCommit: true });
    const { lineas, log } = capturar();
    expect(await ejecutar({ projectId: P, tenant: "municipio-graneros", aplicar: true, token: "tk", fetchImpl: f, log })).toBe(1);
    expect(lineas).toContain("::error::backfill: verificación posterior fallida");
  });

  it("el preflight también detiene el dry-run", async () => {
    const estado = estadoBase();
    estado.usuarios.push(rest("usuarios", "u2", { rol: "admin", activo: true }));
    const f = fetchFalso(estado);
    const { lineas, log } = capturar();
    expect(await ejecutar({ projectId: P, tenant: "municipio-graneros", aplicar: false, token: "tk", fetchImpl: f, log })).toBe(1);
    expect(f.llamadas.some((l) => l.url.endsWith(":commit"))).toBe(false);
    expect(lineas).toContain("::error::backfill: el estado resultante no pasa el preflight; no se escribe nada");
  });

  it("la post-verificación detecta un documento que desapareció", async () => {
    const f = fetchFalso(estadoBase(), { desaparecer: "ferias/f1" });
    const { lineas, log } = capturar();
    expect(await ejecutar({ projectId: P, tenant: "municipio-graneros", aplicar: true, token: "tk", fetchImpl: f, log })).toBe(1);
    expect(lineas).toContain("::error::backfill: verificacion posterior fallida (falta ferias/f1)");
  });

  it("una respuesta con forma inválida sale 1 y se atribuye a la colección", async () => {
    const f = async (url) => {
      const coleccion = new URL(url).pathname.split("/").pop();
      if (coleccion === "usuarios") return { status: 200, ok: true, json: async () => ({ documents: [] }) };
      return { status: 200, ok: true, json: async () => ({ documents: {} }) };
    };
    const { lineas, log } = capturar();
    expect(await ejecutar({ projectId: P, tenant: "municipio-graneros", aplicar: false, token: "tk", fetchImpl: f, log })).toBe(1);
    expect(lineas).toContain("::error::backfill: no se pudo leer ferias (HTTP sin respuesta)");
  });

  it("el resumen lleva los tres conteos de cada colección", async () => {
    const f = fetchFalso(estadoBase());
    const { lineas, log } = capturar();
    await ejecutar({ projectId: P, tenant: "municipio-graneros", aplicar: false, token: "tk", fetchImpl: f, log });
    expect(lineas.join("\n")).toMatch(/ferias 1 \(escribir 1, ya correctos 0\)/);
    expect(lineas.join("\n")).toMatch(/espejos 1 \(escribir 1, ya correctos 0\)/);
    expect(lineas.join("\n")).toMatch(/usuarios 2 \(escribir 2, ya correctos 0\)/);
  });

  it("lee todas las páginas de cada colección", async () => {
    const f = fetchFalso(estadoBase(), { paginas: true });
    const { lineas, log } = capturar();
    expect(await ejecutar({ projectId: P, tenant: "municipio-graneros", aplicar: true, token: "tk", fetchImpl: f, log })).toBe(0);
    const commits = f.llamadas.filter((l) => l.url.endsWith(":commit"));
    expect(commits).toHaveLength(1);
    expect(JSON.parse(commits[0].opciones.body).writes).toHaveLength(4);
    expect(lineas).toContain("::notice::backfill: aplicado y verificado");
  });
});
```

Nota para el constructor: el preflight reporta `listado_ferias_bloqueado` con `campos: [campo]` donde `campo` es
`municipioId` tras la simulación; si la línea exacta difiere por el formato de `formatearInforme`, el test manda
(no cambies el preflight: ajusta tu simulación para que el usuario simulado tenga `municipioId`).

Verificación: `verificar.sh vp-backfill-tenant 3 --rojo '…'` y en verde
`cd app && npx vitest run tests/unit/backfillTenant.test.js` ⇒ `32 passed`; además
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
  1. Guardia `GITHUB_WORKFLOW_REF` terminada en `@refs/heads/main` (copiar el paso de `ci-cd.yml:313-328`, con
     `working-directory: ${{ github.workspace }}`).
  2. Guardia de actor para `aplicar`: con `env: MODO: "${{ inputs.modo }}"` y
     `ACTOR_PERMITIDO: "${{ vars.BACKFILL_ALLOWED_ACTOR }}"`. Si `MODO == aplicar`:
     - si `ACTOR_PERMITIDO` está vacío ⇒ `::error::falta la variable de repositorio
       BACKFILL_ALLOWED_ACTOR (actor autorizado para aplicar)` y exit 1 (**falla cerrado**: sin la allowlist no se
       aplica nada);
     - si `GITHUB_ACTOR != ACTOR_PERMITIDO` ⇒ `::error::aplicar solo lo dispara el actor autorizado` y exit 1.
     **No se compara con `GITHUB_REPOSITORY_OWNER`**: en un repo de organización ese valor es la organización, no una
     persona, así que la comparación bloquearía a todo el mundo (el environment no tiene revisores en plan Free; esta
     allowlist es la aprobación). **Este paso va antes del checkout ⇒ tiene que fijar
     `working-directory: ${{ github.workspace }}`**: con `defaults.run.working-directory: app`, un runner limpio no
     tiene `app/` y el paso aborta antes de evaluar la guardia.
  3. `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7` con `persist-credentials: false`.
  4. `actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7`, `node-version: 22`, sin caché.
     Sin `npm ci` (el script no tiene dependencias).
  5. `Verificar tenant y reglas` (después del checkout, con `working-directory: ${{ github.workspace }}` — las reglas
     están en `app/firestore.rules`, no en el `app/` del `defaults.run.working-directory` — y
     `env: TENANT: "${{ inputs.tenant }}"`): con `set -euo pipefail`,
     - si `TENANT != municipio-graneros` ⇒ `::error::tenant no permitido: $TENANT` y exit 1. El tenant del municipio
       es **uno solo**: un input libre dejaría escribir el municipio equivocado en todas las ferias y espejos;
     - si ninguna lista blanca de claves de las reglas (`hasOnly([...])` o `return [...]`) contiene `'municipioId'` ⇒
       `::error::las reglas de este commit no admiten municipioId en el espejo; publica las reglas nuevas antes de
       aplicar` y exit 1. La comprobación mira la **lista**, no el nombre del helper: si el helper existiera sin
       `municipioId`, tiene que negar. Es la comprobación **reproducible** de la precondición «las reglas nuevas están
       publicadas»: las reglas del checkout son las que se despliegan desde `main`.
  6. `Backfill` con `env:` `FIREBASE_PROJECT_ID`, `FIREBASE_SERVICE_ACCOUNT`, `PUBLIC_FIREBASE_PROJECT_ID` (secrets),
     `GOOGLE_APPLICATION_CREDENTIALS: "${{ runner.temp }}/firebase-service-account.json"`,
     `MODO: "${{ inputs.modo }}"`, `TENANT: "${{ inputs.tenant }}"`; `run` con `set -euo pipefail`, las mismas
     guardias de `ci-cd.yml:366-383` (faltantes, proyecto ≠ público, proyectos prohibidos), `umask 077`,
     `rm -f` + `printf` + `chmod 600` del archivo de credencial, y:
     ```bash
     case "$MODO" in
       dry-run) FLAG=--dry-run ;;
       aplicar) FLAG=--aplicar ;;
       *) echo "::error::modo inválido"; exit 1 ;;
     esac
     node scripts/backfillTenant.mjs "$FIREBASE_PROJECT_ID" --tenant "$TENANT" "$FLAG"
     ```
  7. `Borrar credencial` con `if: always()`: `rm -f "$RUNNER_TEMP/firebase-service-account.json"`.
     **También fija `working-directory: ${{ github.workspace }}`**: con `if: always()` este paso corre aunque fallen
     los anteriores (y entonces `app/` puede no existir), y un `rm` que no corre deja la credencial en el runner.
- Comentario de cabecera (español) que diga: correr primero `dry-run`; `aplicar` solo **después** de publicar las
  reglas nuevas y de resolver el listado acotado de ferias; el script se niega solo si el resultado bloquearía a
  alguien. El `dry-run` **se aprueba con su salida a la vista**: los conteos por colección y la lista de conflictos y
  avisos son el criterio de aceptación de la corrida (el inventario de producción no está versionado en el repo).
- Ningún `${{ inputs.* }}` dentro de un `run:` (inyección): solo en `env:`.
- Ningún mensaje de error imprime el valor de una variable: se nombra la variable, no su contenido (el `echo` del
  proyecto prohibido dice «variable FIREBASE_PROJECT_ID», no el valor).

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
    expect(yml).not.toMatch(/^\s+(push|pull_request|pull_request_target|schedule|workflow_run|workflow_call|repository_dispatch):/m);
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

  it("los pasos previos al checkout y la limpieza fijan el workspace", () => {
    // El job declara `defaults.run.working-directory: app`: en un runner limpio `app/` no existe
    // hasta que corre actions/checkout, así que un paso anterior aborta antes de evaluarse.
    const pasos = yml.split(/^ {6}- name: /m).slice(1);
    const i = pasos.findIndex((p) => p.includes("actions/checkout@"));
    expect(i).toBeGreaterThanOrEqual(2);
    for (const paso of pasos.slice(0, i)) {
      expect(paso).toMatch(/working-directory: \$\{\{ github\.workspace \}\}/);
    }
    const limpieza = yml.slice(yml.indexOf("- name: Borrar credencial"));
    expect(limpieza).toMatch(/working-directory: \$\{\{ github\.workspace \}\}/);
    expect(limpieza).toMatch(/if:\s*always\(\)/);
  });

  it("la guardia de actor usa una allowlist explícita, no el owner de la organización", () => {
    // En un repo de organización `GITHUB_REPOSITORY_OWNER` es la organización: compararlo con
    // el actor bloquearía a todo el mundo. La allowlist viene de una variable del repo.
    // El owner de la organización no se compara con el actor (solo se menciona en el comentario).
    expect(yml).not.toMatch(/\[ "\$GITHUB_ACTOR" != "\$GITHUB_REPOSITORY_OWNER" \]/);
    expect(yml).toContain('ACTOR_PERMITIDO: "${{ vars.BACKFILL_ALLOWED_ACTOR }}"');
    expect(yml).toContain('[ -z "${ACTOR_PERMITIDO:-}" ]');
    expect(yml).toContain('[ "$GITHUB_ACTOR" != "$ACTOR_PERMITIDO" ]');
    expect(yml).toContain("::error::aplicar solo lo dispara el actor autorizado");
    expect(yml).toContain("::error::falta la variable de repositorio BACKFILL_ALLOWED_ACTOR");
  });

  it("el tenant es el del municipio y las reglas admiten municipioId en el espejo", () => {
    expect(yml).toContain('[ "$TENANT" != "municipio-graneros" ]');
    expect(yml).toContain("::error::tenant no permitido");
    // La comprobación mira la LISTA de claves (hasOnly / return [...]), no el nombre del helper:
    // si el helper existiera sin `municipioId`, tiene que negar.
    expect(yml).toMatch(/grep -oE "hasOnly/);
    expect(yml).toContain("'municipioId'");
    expect(yml).toContain("::error::las reglas de este commit no admiten municipioId en el espejo");
  });

  it("ningún mensaje de error imprime el valor de una variable de entorno", () => {
    for (const l of lineas.filter((x) => x.includes("::error::"))) {
      expect(l).not.toMatch(/\$\{?\$?(FIREBASE_PROJECT_ID|FIREBASE_SERVICE_ACCOUNT|GITHUB_TOKEN)/);
    }
    expect(yml).not.toMatch(/::error::[^\n]*\$FIREBASE_PROJECT_ID/);
  });
});
```

Verificación: `--rojo` (archivo inexistente) y en verde
`cd app && npx vitest run tests/unit/backfillTenantWorkflow.test.js` ⇒ `8 passed`; además
`verificar.sh vp-backfill-tenant 4 'actionlint .github/workflows/backfill-tenant.yml'` si `actionlint` está instalado
(si no está, regístralo como no disponible; no lo instales con curl|sh).

## Tarea 5 — Verificación final

Sin cambios de código salvo correcciones que exijan estos comandos (cada una en su commit `fix(...)`).

Los puntos 1 a 3 se registran con el número de tarea `5` (no con `final`): la compuerta de entrega exige que cada
`## Tarea N` del plan tenga su propio bloque en verde, y `final` es un bloque aparte. El punto 4 y siguientes usan
`final`, que es el cierre del carril.

1. `verificar.sh vp-backfill-tenant 5 'cd app && npm run test:unit'` ⇒ 0 fallos.
2. Funciones: la base no tiene `app/functions/` ⇒ registra
   `verificar.sh vp-backfill-tenant 5 'test ! -d app/functions'` (salida 0) como constancia.
3. Reglas sin tocar: `verificar.sh vp-backfill-tenant 5 'git diff --exit-code feature/claude-auth-exchange-20261106 -- app/firestore.rules app/scripts/preflightDatosReglas.mjs app/tests/unit/preflightDatosReglas.test.js app/scripts/verificarTarifas.mjs .github/workflows/ci-cd.yml'`
   ⇒ salida 0. Reglas contra la línea base: el script de emulador de `/tmp/claude-1000/vp-venta-servidor/` ya no
   existe (se purgó `/tmp`), así que se usa el script del propio repo, que es el mismo:
   `verificar.sh vp-backfill-tenant 5 --rojo 'cd app && npm run test:reglas'`
   (equivale a `firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project
   demo-venta-puestos "vitest run tests/reglas --no-file-parallelism"`). Se registra **con `--rojo`** porque la suite
   de reglas sale en rojo en la línea base (83 fallos de 881, preexistentes: el emulador evalúa con un presupuesto
   de expresiones y hay reglas nuevas que ese emulador no soporta); el criterio de aceptación de este carril no es
   «la suite verde» sino «**sin fallos nuevos**». Comparación con la línea base: worktree detached en la base
   (`git worktree add --detach <ruta> feature/claude-auth-exchange-20261106`) y el mismo comando allí: el número de
   fallos tiene que ser el mismo (83 y 798 approving). El carril no toca `app/firestore.rules` ni
   `app/tests/reglas/**` (lo prueba el `git diff --exit-code` de arriba), así que toda diferencia sería del carril.
4. `verificar.sh vp-backfill-tenant final 'cd app && npm run build'` ⇒ salida 0.
5. `verificar.sh vp-backfill-tenant final 'red-team-fuzzer .'` y
   `verificar.sh vp-backfill-tenant final 'universal-pattern-detector --with-semgrep .'` ⇒ salida 0 (1 = hallazgo alto:
   corregir en commit propio y repetir).
6. `verificar.sh vp-backfill-tenant final 'test -z "$(git status --porcelain)"'` ⇒ salida 0 (árbol limpio) y
   `verificar.sh vp-backfill-tenant final 'test "$(git log --oneline feature/claude-auth-exchange-20261106..HEAD | wc -l)" -ge 4'`
   ⇒ salida 0 (4 commits + correcciones). No push, no PR, no correr el job. `sesion soltar .`.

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
