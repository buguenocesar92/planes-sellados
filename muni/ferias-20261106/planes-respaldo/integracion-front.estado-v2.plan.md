# Plan: Integración del release del front de ferias (venta-puestos, 6-nov)

Slug: `integracion-front`. Sistema: `muni-graneros/venta-puestos` (Municipalidad de Graneros). Referencia completa de
conflictos y reglas: `/home/cesar/Dev/reports/muni/ferias-20261106/planes/integracion-front/PLAN-INTEGRACION.md`
(léelo entero antes de empezar; las reglas §2.x de ese archivo son parte de este plan).

## Instrucciones al constructor

- **Worktree propio** desde la base, con la rama de release:
  `git -C /home/cesar/Dev/muni/venta-puestos worktree add -b release/ferias-front-20261106 /home/cesar/Dev/muni/.worktrees/vp-integracion-front-20261106 9201592`.
  Luego `/home/cesar/Dev/scripts/sesion tomar /home/cesar/Dev/muni/.worktrees/vp-integracion-front-20261106 "integracion-front"`
  (al terminar, `sesion soltar`). Antes de cualquier operación destructiva: `git -C <wt> rev-parse --show-toplevel`
  debe dar el worktree nuevo. **Nunca** `reset`/`checkout` en el checkout principal ni en los worktrees de las ramas.
- Ramas a integrar = su HEAD local al empezar. Anota los SHA en `/tmp/claude-1000/integracion-front/shas.txt`
  (`git rev-parse <rama>` de cada una). Si una rama avanza después, no la persigas: se reintegra en otra ronda.
- **No** se integran `feature/claude-form-forasteros-20261106` (sus 7 commits ya están en el hotfix) ni
  `demo/claude-video-funcionalidades-20261106`.
- `npm ci` en `app/` y en `app/functions/` (lockfiles; este plan no agrega dependencias. Si hiciera falta una:
  versión exacta con `npm view <pkg> version`).
- Emulador: copia `/tmp/claude-1000/vp-venta-servidor/{emu-exec.sh,funciones-emu.sh,comparar-reglas.sh}` a
  `/tmp/claude-1000/integracion-front/` y cambia `WT=` por el worktree nuevo y `TMPCFG`/`D` por rutas bajo
  `/tmp/claude-1000/integracion-front/`. Todo emulador corre bajo `flock /tmp/claude-1000/emulador-ferias.lock`
  (los scripts ya lo hacen). 8380 es de un contenedor ajeno: no lo toques.
- Registra **cada** verificación (rojo y verde) desde la raíz del worktree con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh integracion-front <N|final> [--rojo] '<cmd>'`.
- **Merges**: `git merge --no-ff --no-commit <rama>`; resuelve según PLAN-INTEGRACION §2; `git add` **solo** de las
  rutas resueltas (`git add -- <ruta>`); comprueba `git diff --cached --name-only --diff-filter=U` vacío y
  `git grep -nE '^(<{7}|>{7}|={7})( |$)' -- app .github docs` vacío; `git commit --no-edit` con mensaje
  `merge: integra <rama> (<qué se resolvió>)`. Es la única excepción a `--only` (un merge no admite `--only`).
- Commits de código nuevo (no merge): `git add <rutas nuevas exactas>` y `git commit --only -- <rutas>`; mensajes en
  español, convencionales, **sin** atribución a IA ni `Co-Authored-By`.
- Tras cada merge que toque `app/src/lib`: `npm --prefix app/functions run copiar-compartido` y commitea
  `app/functions/compartido/` en el mismo merge.
- Sin push, sin PR, sin deploy. La publicación la decide César (repo municipal).

## Diagnóstico

Simulación con `git merge-tree --write-tree` (tabla completa en PLAN-INTEGRACION §1):

1. develop está 7 commits por delante de la base (PR #22): puerto del emulador de pruebas 8385
   (`app/firebase.test.json:8` en develop), `.github/dependabot.yml`, SHA de actions. Choca en
   `.github/workflows/ci-cd.yml` (chequeo del emulador y `setup-node`) y en los comentarios de puerto de
   `app/tests/reglas/{firestore,inscripciones,reservas}.rules.test.js`.
2. El hotfix (`hotfix/claude-formulario-forasteros-20261106`, FF sobre origin/main b97336b) entra sin conflicto
   textual, pero `app/src/lib/inscripcion.js:13` importa `./comunasChile.js` y `comunasChile.js:15` importa
   `../data/comunas-chile.json`. `inscripcion.js` está en el cierre compartido por `app/src/lib/fichaRut.js:11` y
   `app/src/lib/ventaForm.js:7`, y `cierreCompartido` (`app/functions/scripts/copiarCompartido.mjs:19-36`) lanza
   con un especificador que no es `./x.js`. Con venta-servidor + hotfix la copia y su test quedan rotos.
3. `ENTRADAS` (`copiarCompartido.mjs:12`) y `toHaveLength(16)` (`app/tests/unit/compartidoFunciones.test.js:14`)
   los cambian las 6 ramas de etapa 2 (17/18/19). Cierre real de la unión, ya corregido el punto 2: 27.
4. `app/functions/src/index.js`: equivalencia, sectores, plantillas y bitácora declaran cada una
   `const EXIGIR_MFA = defineBoolean("EXIGIR_MFA", …)`; bitácora además `const db`. La unión textual duplica
   declaraciones (SyntaxError). `bitacoraDespliegue.test.js:40-46` exige el literal `onCall(\n  { region: REGION, enforceAppCheck: !enEmulador`.
5. `app/src/lib/funcionesCliente.js` lo crean 4 ramas con API distinta (permisos: `llamarFuncion(nombre, datos)`;
   sectores: valida nombre, `timeout`, errores normalizados, `funcionesActivas(env)`, `__reiniciarFunciones`;
   plantillas: `mensajeDeErrorFuncion`, `nuevaClaveIdempotencia`, timeout 60 s; bitácora: App Check en cada llamada).
   El test de bitácora «sin App Check fuera del emulador no llama» falla con la versión de sectores (solo mira App
   Check al crear la instancia).
6. `exportar_contacto`: reportes lo agrega a `PERMISOS_DISPONIBLES` de `GestionUsuarios.jsx`, que permisos-granulares
   eliminó en favor de `DESCRIPCION_PERMISOS` (`app/src/lib/permisos.js:31-40`). `validarPermisos` (lo usa
   `app/src/lib/usuarioAdmin.js:104`) rechazaría el permiso: hay que agregarlo a `PERMISOS` (`permisos.js:18-27`).
   `app/tests/unit/reportesPantalla.test.js:178-181` lo busca en `GestionUsuarios.jsx`.
7. Historial: bitácora reemplaza `tipoConfig` por el catálogo `app/src/lib/tiposEvento.js`; su marcador
   `sectores_modificados` (`tiposEvento.js:68`, `tests/unit/tiposEvento.test.js:21`) no lo escribe nadie: sectores
   escribe `sectores_actualizados`. Sectores y plantillas meten `sectores_actualizados`/`plantilla_guardada` en
   `tipoHistorialValido` de `app/firestore.rules` (plantillas además `plantillaId` en `detalles`, rules:1565 y 1580
   de su rama), aunque solo los escriben funciones Admin SDK; reportes usa `TIPOS_SOLO_SERVIDOR`
   (`Historial.jsx:190` de su rama). `catalogoSectoresContrato.test.js:14-15` exige el tipo en la regla y en el
   texto de `Historial.jsx`.
8. `firestore.rules`: equivalencia y sectores agregan cada una un campo protegido y una función al `update` de
   feria (líneas 168 y 193-196 en ambas ramas); sectores y plantillas agregan el mismo `match /operaciones_admin`.
9. `useAuth.js`: auth-exchange quita `await firebaseSignOut(auth)` (su línea 47-60); permisos pasa
   `setPermisos, setMunicipioId` a `limpiarFicha` (su línea 55).
10. `GestionFerias.jsx`: permisos cambia `rol === "devs"` por `puede(perfil, "gestionar_usuarios")` (su línea
    1402); plantillas inserta antes el botón «Crear desde plantilla» (su línea 1388) con `rol !== "alcalde" && rol !== "vendedor"`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, es integración de ramas: se unen catálogos y clientes ya
  existentes y se mueve un módulo puro; no hay variación de comportamiento nueva que encapsular.

## Decisiones del arquitecto jefe (7-nov)

- **D1 aprobada:** `plantilla_guardada` y `sectores_actualizados` salen de `tipoHistorialValido` (solo los escriben
  funciones, ADR-001); ajustar los tests de sectores y reportes que los escribían desde el cliente.
- Agregar al final del orden de merge la rama `feature/claude-matriz-final-20261106` (matriz oficial nov-2026 de 3 columnas).
  Los tests de `vp-equivalencia-procedencia` que esperan montos viejos se actualizan a la matriz final.
- Push y PR están autorizados por César (objetivo de la tarea); el constructor NO hace push: lo hace el arquitecto.

## Alcance de esta corrida (arquitecto jefe, 7-nov)

- `origin/main` ya contiene el hotfix del formulario (PR #23, `1131cea`) y la corrección de CSP (PR #24, `fef8667`):
  intégralos desde `origin/main` (no desde la rama del hotfix).
- Ramas APROBADAS a integrar en este orden: develop → origin/main → `feature/claude-reglas-certificacion-20261106`
  (incluye `vp-reglas-personas`) → `feature/claude-auth-exchange-20261106` → `feature/claude-venta-servidor-20261106`
  (incluye `vp-venta-idempotencia`) → `feature/claude-vp-permisos-granulares-20261106` (verifica el nombre real con
  `git branch --list '*permisos*'`) → equivalencias → sectores → plantillas → `feature/claude-matriz-final-20261106`.
- `vp-reportes-exportacion` y `vp-bitacora` NO entran ahora (siguen en revisión); quedan para una segunda pasada.
  Si una tarea del plan depende de ellas, márcala como pendiente y sigue.
- Decisiones vigentes: tenant en modo compatibilidad; panel sin tema oscuro (paletaGuarda); D1 aprobada.

## Re-plan v2 (arquitecto jefe, 7-nov) — fuente única de permisos en TODAS las funciones (opción 1)

El guardia `app/functions/tests/unit/autorizacionGuardia.test.js` se conserva intacto. Cada manejador de etapa 2 migra a
`autorizar(perfil, accion, contexto)` de `compartido/permisos.js`, **exigiendo el mismo permiso que pide hoy** (sin
cambio de comportamiento salvo eliminar el alias inexistente `configurar_ferias`):
- equivalencias → acción `configurar_equivalencias` (roles devs, admin; permiso `gestion_ferias`); municipio vía
  `operaFeria(perfil, feria, feriaId)`.
- sectores → acción `configurar_sectores` (devs, admin; permiso `gestion_puestos`).
- plantillas (al integrarlas en esta corrida) → `guardar_plantilla` y `crear_feria_desde_plantilla` (devs, admin;
  `gestion_ferias`).
- reportes y bitácora (segunda pasada) → `consultar_reportes` (devs, admin, alcalde; admin requiere `historial` o
  `ventas` según su plan), `exportar_reportes` (devs, admin con `historial`), `exportar_contacto` como PERMISO nuevo
  en `PERMISOS` (requerido además para exportar datos de contacto), `consultar_bitacora` (devs, alcalde, admin con
  `historial`).
Si una acción ya existe en `ACCIONES` con ese rol/permiso, úsala en vez de crear otra. Actualiza en `permisos.js` la
tabla `ACCIONES`, `DESCRIPCION_PERMISOS` (para `exportar_contacto`) y los tests de conteo/matriz de permisos
(`compartidoFunciones.test.js`, tests de permisos) coherentemente, y regenera `functions/compartido` (hash). Para cada
función: tests de rechazo por rol, por permiso faltante y por feria/municipio ajeno, y de aceptación. Las demás tareas
del plan siguen igual. Esto aplica a las Tareas 3, 4 y 5.

## Tarea 1 — Sincronizar con develop y main, reglas y auth

Merges, en este orden: `origin/develop`, `hotfix/claude-formulario-forasteros-20261106`,
`feature/claude-reglas-certificacion-20261106`, `feature/claude-auth-exchange-20261106`.

Resolución (PLAN-INTEGRACION §2.8, §2.9): `ci-cd.yml` → chequeo del emulador con `127.0.0.1:8385`; `setup-node` y
demás actions con el SHA de la base (v7) y el comentario de la base. Tests de reglas: se conserva
`const HOY = fechaCupo();` y el comentario pasa a 8385. Después, `git grep -n 8380 -- app .github` y cambia a 8385
toda referencia de puerto del emulador de pruebas (no los comentarios que nombran el contenedor ajeno).

Línea base: tras el merge de reglas-certificacion, corre la suite de reglas y guarda los FAIL en
`/tmp/claude-1000/integracion-front/fallos-base.txt` (debe estar vacío: reglas-certificacion deja 0 fallos; si no lo
está, detente y repórtalo, no sigas).

Test nuevo `app/tests/unit/integracionPuertos.test.js`:

```js
// integracion-front (Tarea 1): el emulador de pruebas usa 8385 (8380 lo ocupa un contenedor ajeno del host).
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";

const leer = (ruta) => readFileSync(new URL(ruta, import.meta.url), "utf8");

describe("puerto del emulador de pruebas", () => {
  it("firebase.test.json levanta Firestore en 8385", () => {
    expect(JSON.parse(leer("../../firebase.test.json")).emulators.firestore.port).toBe(8385);
  });
  it("el chequeo del emulador del CI apunta a 8385", () => {
    const ci = leer("../../../.github/workflows/ci-cd.yml");
    expect(ci).toContain('FIRESTORE_EMULATOR_HOST||\\"127.0.0.1:8385\\"');
    expect(ci).not.toContain('FIRESTORE_EMULATOR_HOST||\\"127.0.0.1:8380\\"');
  });
  it("el formulario público del hotfix está integrado", () => {
    expect(leer("../../src/lib/inscripcion.js")).toContain('from "./comunasChile.js"');
  });
});
```

Verificación:
- Rojo (antes del merge de develop, sobre 9201592): `… verificar.sh integracion-front 1 --rojo 'cd app && npx vitest run tests/unit/integracionPuertos.test.js'` → falla.
- Verde: `… verificar.sh integracion-front 1 'cd app && npm run test:unit && bash /tmp/claude-1000/integracion-front/emu-exec.sh firestore "vitest run tests/reglas --no-file-parallelism"'`
  → unit 0 fallos; reglas 0 fallos.

Criterios: 4 merge commits; `.github/dependabot.yml` presente; `integracionPuertos.test.js` en verde; reglas 0 fallos.

## Tarea 2 — Venta en servidor y copia compartida sana

Merge `feature/claude-venta-servidor-20261106`. Resolución: `ci-cd.yml` según §2.8 (env `PUBLIC_API_AUTH_MODO`,
`PUBLIC_EXIGIR_MFA_OPERADORES`, `PUBLIC_VENTAS_SERVIDOR`; pasos de funciones en test; preflight antes del deploy de
reglas; «Desplegar funciones» antes de «Borrar credencial temporal»). `firebase.test.json`: firestore 8385 +
`functions` y emuladores `auth`/`functions` de venta-servidor.

Código nuevo (commit aparte, después del merge): `app/src/lib/rutContacto.js`, módulo puro sin imports, con
`normalizarRut`, `formatearRut`, `normalizarTelefono`, `validarEmail` y sus auxiliares privados
(`digitoVerificador`, `SEPARADORES_RUT`) **movidos sin cambiar una línea** desde `inscripcion.js`.
`inscripcion.js` hace `import { normalizarRut, formatearRut, normalizarTelefono, validarEmail } from "./rutContacto.js";`
y `export { normalizarRut, formatearRut, normalizarTelefono, validarEmail } from "./rutContacto.js";`.
`fichaRut.js:11` y `ventaForm.js:7` importan de `./rutContacto.js`. En `compartidoFunciones.test.js:13`
`"inscripcion.js"` → `"rutContacto.js"`; deja el `toHaveLength` en el valor real que dé
`node -e 'import("./app/functions/scripts/copiarCompartido.mjs").then(m=>console.log(m.cierreCompartido("app/src/lib/").length))'`
(esperado aquí: 16 — el mismo número que la base: sale `inscripcion.js`, entra `rutContacto.js`). `npm --prefix app/functions run copiar-compartido`.

Test nuevo `app/tests/unit/rutContacto.test.js`:

```js
// integracion-front (Tarea 2): RUT y contacto en un módulo puro, para que las funciones no arrastren el formulario.
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";
import { fileURLToPath } from "node:url";
import * as rc from "../../src/lib/rutContacto.js";
import * as ins from "../../src/lib/inscripcion.js";
import { cierreCompartido } from "../../functions/scripts/copiarCompartido.mjs";

const LIB = fileURLToPath(new URL("../../src/lib/", import.meta.url));

describe("rutContacto", () => {
  it("inscripcion.js re-exporta las mismas funciones (misma referencia)", () => {
    for (const n of ["normalizarRut", "formatearRut", "normalizarTelefono", "validarEmail"]) {
      expect(typeof rc[n], n).toBe("function");
      expect(ins[n], n).toBe(rc[n]);
    }
  });
  it("comportamiento conservado", () => {
    expect(rc.normalizarRut("12.345.678-5")).toBe("123456785");
    expect(rc.normalizarRut("12.345.678-0")).toBeNull();
    expect(rc.formatearRut("123456785")).toBe("12.345.678-5");
    expect(rc.normalizarTelefono("+56 9 1234 5678")).toBe("+56 9 1234 5678");
    expect(rc.validarEmail("ana@correo.cl")).toBe(true);
    expect(rc.validarEmail("no-es-correo")).toBe(false);
  });
  it("no importa nada", () => {
    expect(readFileSync(`${LIB}rutContacto.js`, "utf8")).not.toMatch(/^\s*import\s/m);
  });
  it("el cierre compartido no arrastra el formulario ni la lista de comunas", () => {
    const cierre = cierreCompartido(LIB);
    expect(cierre).toContain("rutContacto.js");
    for (const f of ["inscripcion.js", "comunasChile.js", "configFormulario.js"]) expect(cierre).not.toContain(f);
  });
});
```

Verificación:
- Rojo (tras el merge, antes del código nuevo): `… verificar.sh integracion-front 2 --rojo 'cd app && npx vitest run tests/unit/rutContacto.test.js tests/unit/compartidoFunciones.test.js'` → falla (`cierreCompartido` lanza).
- Verde: `… verificar.sh integracion-front 2 'npm --prefix app/functions run verificar-compartido && cd app && npm run test:unit && bash /tmp/claude-1000/integracion-front/funciones-emu.sh'`
  → sin diferencias; unit 0 fallos; funciones 0 fallos.

Criterios: `registrarVenta` carga en el emulador; `compartido/` sin `inscripcion.js`.

## Tarea 3 — Permisos, equivalencias y sectores; index.js y cliente de funciones

Merges: `feature/claude-permisos-granulares-20261106`, `feature/claude-vp-equivalencia-procedencia-20261106`,
`feature/claude-vp-catalogo-sectores-20261106`.

Resolución: `useAuth.js` (§2.9); `ci-cd.yml` (`PUBLIC_FUNCIONES_ACTIVAS` una vez); `ENTRADAS` acumulado (§2.1);
`index.js` (§2.2: una `EXIGIR_MFA`, un `opcionesAdmin`, `ADMIN_EXIGIR_MFA` intacto); `firestore.rules` (§2.5, campos
protegidos y las dos funciones en ambos `update`, un solo `operaciones_admin`); `funcionesCliente.js`: versión de
sectores con App Check verificado en cada llamada a `llamarFuncion` (antes de `instanciaFunciones()`),
`instanciaFunciones()` ya sin esa comprobación. `GestionUsuarios.jsx`/`GestionFerias.jsx` de permisos ya llaman
`llamarFuncion(nombre, datos)`: compatible. `compartidoFunciones.test.js`: `toHaveLength` al valor real.

Test nuevo `app/tests/unit/indexFunciones.test.js`:

```js
// integracion-front (Tarea 3): index.js de las funciones tras unir las ramas.
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";

const idx = readFileSync(new URL("../../functions/src/index.js", import.meta.url), "utf8");
const veces = (texto) => idx.split(texto).length - 1;

describe("index.js de las funciones", () => {
  it("cada parámetro de MFA se declara una sola vez", () => {
    for (const p of ["VENTAS_EXIGIR_MFA", "EXIGIR_MFA", "ADMIN_EXIGIR_MFA"]) {
      expect(veces(`defineBoolean("${p}"`), p).toBe(1);
    }
    expect(veces("const db = ")).toBeLessThanOrEqual(1);
  });
  it("exporta cada función una sola vez, con región fija y App Check", () => {
    for (const n of ["registrarVenta", "adminGuardarUsuario", "adminGuardarEquivalencias", "adminGuardarSectores"]) {
      expect(veces(`export const ${n} = onCall(`), n).toBe(1);
    }
    expect(idx).not.toMatch(/enforceAppCheck:\s*false/);
  });
  it("sin marcadores de conflicto", () => {
    expect(idx).not.toMatch(/^(<{7}|>{7}|={7})/m);
  });
});
```

Verificación:
- Rojo: `… verificar.sh integracion-front 3 --rojo 'cd app && npx vitest run tests/unit/indexFunciones.test.js tests/unit/funcionesCliente.test.js'` → falla (antes de resolver).
- Verde: `… verificar.sh integracion-front 3 'npm --prefix app/functions run verificar-compartido && cd app && npm run test:unit && bash /tmp/claude-1000/integracion-front/emu-exec.sh firestore "vitest run tests/reglas --no-file-parallelism" && bash /tmp/claude-1000/integracion-front/funciones-emu.sh'`
  → 0 fallos en unit, reglas y funciones.

Criterios: los 4 exports cargan en el emulador; reglas 0 fallos (incluye `*Presupuesto*`).

## Tarea 4 — Plantillas y reportes; exportar_contacto en la tabla de permisos

Merges: `feature/claude-vp-plantillas-feria-20261106`, `feature/claude-vp-reportes-exportacion-20261106`.

Resolución: `index.js` (§2.2, plantillas conserva `LLAMABLE_ADMIN`; reportes con `REPORTES_EXIGIR_MFA`);
`funcionesCliente.js` + `mensajeDeErrorFuncion` y `nuevaClaveIdempotencia` de plantillas; `CopiarFeria.jsx` pasa
`{ timeout: 60000 }` como tercer argumento en sus dos `llamarFuncion`; `GestionFerias.jsx` (§2.7); `Historial.jsx`
y `tipoHistorialValido`: unión provisional (la Tarea 5 los rehace); `appCheckEnterprise.test.js` (§2.9);
`GestionUsuarios.jsx` (§2.3: gana permisos, se borra `PERMISOS_DISPONIBLES`).
`permisos.js`: `"exportar_contacto"` al final de `PERMISOS`; su entrada en `DESCRIPCION_PERMISOS` (label
«Exportar contacto», descripción de reportes, sin `requiereCodigo`); en `ACCIONES`
`exportar_contacto_reportes: accion("Exportar datos de contacto en reportes", ["admin"], "exportar_contacto")`.
Ajusta `permisos.test.js` (nueve permisos y sus etiquetas, 16 acciones), regenera la tabla de
`docs/PERMISOS-POR-ROL.md` con `tablaPermisosMarkdown()` y `reportesPantalla.test.js:178-181` (§2.3).
`npm --prefix app/functions run copiar-compartido` (permisos.js está en el cierre).

Test nuevo `app/tests/unit/permisosExportarContacto.test.js`:

```js
// integracion-front (Tarea 4): el permiso de reportes vive en la fuente única de permisos.
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";
import { PERMISOS, DESCRIPCION_PERMISOS, ACCIONES, validarPermisos, puede } from "../../src/lib/permisos.js";

describe("exportar_contacto", () => {
  it("es un permiso conocido, con etiqueta, y el validador lo acepta", () => {
    expect(PERMISOS).toContain("exportar_contacto");
    expect(DESCRIPCION_PERMISOS.find((p) => p.id === "exportar_contacto")?.label).toBe("Exportar contacto");
    expect(validarPermisos(["ventas", "exportar_contacto"])).toMatchObject({ ok: true });
  });
  it("solo un admin con el permiso marcado puede exportar contacto", () => {
    expect(ACCIONES.exportar_contacto_reportes.permiso).toBe("exportar_contacto");
    expect(puede({ rol: "admin", activo: true, permisos: ["exportar_contacto"] }, "exportar_contacto_reportes")).toBe(true);
    expect(puede({ rol: "admin", activo: true, permisos: ["ventas"] }, "exportar_contacto_reportes")).toBe(false);
    expect(puede({ rol: "alcalde", activo: true, permisos: ["exportar_contacto"] }, "exportar_contacto_reportes")).toBe(false);
  });
  it("Gestión de Usuarios ya no tiene su lista propia de permisos", () => {
    const fuente = readFileSync(new URL("../../src/components/GestionUsuarios.jsx", import.meta.url), "utf8");
    expect(fuente).not.toContain("const PERMISOS_DISPONIBLES");
    expect(fuente).toContain("DESCRIPCION_PERMISOS");
  });
});
```

Si la firma real de `puede`/`validarPermisos` en `permisos.js` difiere de la usada aquí (léela antes), ajusta solo la
llamada, no la intención, y anótalo en el commit.

Verificación:
- Rojo: `… verificar.sh integracion-front 4 --rojo 'cd app && npx vitest run tests/unit/permisosExportarContacto.test.js'` → falla.
- Verde: `… verificar.sh integracion-front 4 'npm --prefix app/functions run verificar-compartido && cd app && npm run test:unit && bash /tmp/claude-1000/integracion-front/funciones-emu.sh'` → 0 fallos.

Criterios: `adminGuardarUsuario` acepta `exportar_contacto` (test de integración de usuarios en verde);
`reporteVentas`/`reporteExportar`/`adminGuardarPlantilla`/`adminCrearFeriaDesdePlantilla` cargan.

## Tarea 5 — Bitácora: catálogo único de tipos y tipos del servidor fuera de la regla

Merge `feature/claude-vp-bitacora-20261106`. Resolución: `ci-cd.yml` (paso de índices entre constancia y funciones;
`PUBLIC_FUNCIONES_ACTIVAS` una sola vez); `firestore.indexes.json` (unión de arrays, JSON válido); `index.js`
(+`bitacoraConsultar`, `bitacoraExportar`, una `const db`); `funcionesCliente.js` (ya cumple el test de bitácora);
`tests/unit/funcionesCliente.test.js`: los dos `describe` (si los mocks chocan, el de bitácora a
`funcionesClienteBitacora.test.js`); `Historial.jsx`: estructura de bitácora (§2.6).
`tiposEvento.js`: `sectores_modificados` → `sectores_actualizados` («Sectores actualizados», ferias, servidor);
agrega `plantilla_guardada` («Plantilla guardada», ferias, servidor), `equivalencias_procedencia_modificadas`
(«Equivalencias de procedencia modificadas», ferias, servidor), `reporte_exportado` («Reporte exportado»,
auditoria, servidor); íconos en `ESTILO_TIPO` (reusa los de las ramas). `firestore.rules` (D1, §2.5): quita
`'sectores_actualizados'` y `'plantilla_guardada'` de `tipoHistorialValido` y `'plantillaId'` con su `valorTexto` de
la validación de `detalles`. Tests: `tiposEvento.test.js:21` `SOLO_SERVIDOR` = `["agenda_modificada",
"sectores_actualizados", "usuario_permisos_cambiados", "codigo_autorizacion_emitido", "plantilla_guardada",
"equivalencias_procedencia_modificadas", "reporte_exportado"]`; `catalogoSectoresContrato.test.js:14-15` y
`reportesPantalla.test.js:173-176` según §2.5/§2.6. `copiar-compartido` (tiposEvento.js está en el cierre).

Test nuevo `app/tests/unit/tiposServidorIntegracion.test.js`:

```js
// integracion-front (Tarea 5): los tipos que escriben las funciones están en el catálogo y la regla no los acepta.
import { describe, it, expect, vi } from "vitest";
import { readFileSync } from "node:fs";
import * as React from "react";
import { TIPOS_EVENTO, tiposDeGrupo } from "../../src/lib/tiposEvento.js";

globalThis.React = React;
vi.mock("../../src/lib/firebase.js", () => ({ default: {}, db: {}, auth: { currentUser: null }, obtenerAppCheck: () => null }));
const { tipoConfig, configTipo } = await import("../../src/components/Historial.jsx");
const REGLAS = readFileSync(new URL("../../firestore.rules", import.meta.url), "utf8");
const listaRegla = () => REGLAS.match(/function tipoHistorialValido[\s\S]*?tipo in \[([^\]]*)\]/)[1];

const NUEVOS = {
  sectores_actualizados: ["Sectores actualizados", "ferias"],
  plantilla_guardada: ["Plantilla guardada", "ferias"],
  equivalencias_procedencia_modificadas: ["Equivalencias de procedencia modificadas", "ferias"],
  reporte_exportado: ["Reporte exportado", "auditoria"],
};

describe("tipos escritos por las funciones", () => {
  it("están en el catálogo como servidor, con etiqueta y grupo", () => {
    for (const [t, [etiqueta, grupo]] of Object.entries(NUEVOS)) {
      expect(TIPOS_EVENTO[t], t).toMatchObject({ etiqueta, grupo, escritor: "servidor" });
      expect(tipoConfig[t]?.label, t).toBe(etiqueta);
      expect(configTipo(t).label, t).toBe(etiqueta);
      expect(tiposDeGrupo(grupo), t).toContain(t);
    }
    expect(TIPOS_EVENTO.sectores_modificados).toBeUndefined();
  });
  it("la regla del navegador no los acepta", () => {
    for (const t of Object.keys(NUEVOS)) expect(listaRegla(), t).not.toContain(`'${t}'`);
    expect(REGLAS).not.toContain("'plantillaId'");
  });
});
```

Verificación:
- Rojo: `… verificar.sh integracion-front 5 --rojo 'cd app && npx vitest run tests/unit/tiposServidorIntegracion.test.js'` → falla.
- Verde: `… verificar.sh integracion-front 5 'npm --prefix app/functions run verificar-compartido && cd app && npm run test:unit && bash /tmp/claude-1000/integracion-front/emu-exec.sh firestore "vitest run tests/reglas --no-file-parallelism" && bash /tmp/claude-1000/integracion-front/funciones-emu.sh'`
  → 0 fallos en las tres suites.

Criterios: 10 exports en `index.js`; reglas 0 fallos (incluye `historialOrigen` y presupuestos); `compartido/` = cierre.

## Tarea 6 — Verificación final

Todo con `… verificar.sh integracion-front final '<cmd>'`, desde la raíz del worktree:

1. `npm --prefix app/functions run verificar-compartido` → sin diferencias; y
   `node -e 'import("./app/functions/scripts/copiarCompartido.mjs").then(m=>console.log(m.cierreCompartido("app/src/lib/").length))'` → 27
   (igual al `toHaveLength` del test; si difiere, el test manda y se explica en el informe).
2. `cd app && npm run test:unit` → 0 fallos.
3. `bash /tmp/claude-1000/integracion-front/emu-exec.sh firestore "vitest run tests/reglas --no-file-parallelism"` →
   **0 fallos**; `bash /tmp/claude-1000/integracion-front/comparar-reglas.sh` → ningún FAIL nuevo respecto de
   `fallos-base.txt` (vacío).
4. `npm --prefix app/functions run test:unit && bash /tmp/claude-1000/integracion-front/funciones-emu.sh` → 0 fallos.
5. Build de producción con los rellenos de PR de `ci-cd.yml` (mismos `PUBLIC_*` que el job `build` en
   `pull_request`, `PUBLIC_USAR_EMULADORES` sin definir): `cd app && npx astro build && test -f dist/index.html && test -f dist/inscripcion/index.html && node scripts/verificarBundle.mjs dist` → OK.
6. `cd app && npx vitest run tests/unit/preflightDatosReglas.test.js tests/unit/ci.test.js tests/unit/despliegueFunciones.test.js tests/unit/bitacoraDespliegue.test.js`
   y `emu-exec.sh firestore "vitest run tests/reglas/preflightCoherencia.rules.test.js --no-file-parallelism"` → 0 fallos.
7. `git grep -nE '^(<{7}|>{7}|={7})( |$)' -- app .github docs` → vacío; `git diff --check 9201592..HEAD` → vacío.
8. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → salida 0.
9. `git log --oneline --first-parent 9201592..HEAD` → 11 merges en el orden del plan + los commits de las Tareas 1-5.

## Fuera de alcance

- Push, PR, deploy, tags y la sincronización remota de develop/main (PLAN-INTEGRACION §4; la decide César).
- Activar Blaze, `PUBLIC_FUNCIONES_ACTIVAS`, `PUBLIC_VENTAS_SERVIDOR`, `DEPLOY_FUNCTIONS`, `DEPLOY_INDEXES` o
  `configuracion/funciones.usuariosServidor`.
- Unificar `funciones.js` (permisos), `funcionesActivas.js` (reportes), `ventaServidorCliente.js` y
  `funcionesCliente.js` en un solo cliente (deuda anotada).
- Integrar `feature/claude-form-forasteros-20261106`, la rama demo y `feature/claude-supabase-migracion`.
- Cambios de comportamiento de las ramas más allá de las reglas de resolución de PLAN-INTEGRACION §2.
- Reescribir historia (rebase, squash) de cualquier rama.

PLAN_LISTO
