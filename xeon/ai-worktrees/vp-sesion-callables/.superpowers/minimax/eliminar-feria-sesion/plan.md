# Plan: eliminar-feria-sesion (adminEliminarFeria no comprueba la revocación de sesión)

## Diagnóstico
- CI del PR #175 (job 141287281656): `app/functions/tests/unit/sesionGuardia.test.js:37-39` («la lista de manejadores
  es exactamente la esperada más las excepciones») falla porque aparece `ferias/eliminarFeria.js`, que no está en
  `COMPROBACIONES` (`sesionGuardia.test.js:17-30`). Reproducido en local en HEAD 2dbede92: 1 fallo, 27 en verde.
- El manejador llegó a develop con #172. `app/functions/src/ferias/eliminarFeria.js:27` solo llama a
  `N.verificarSesionAdmin` (uid, App Check, segundo factor). Lee la ficha `usuarios/{uid}` dos veces y con ninguna
  comprueba `sesion_valida_desde`:
  - lectura previa: `eliminarFeria.js:34-35` (`perfilPrevio` → `autorizarEliminacion`);
  - dentro de la transacción: `eliminarFeria.js:50-53` (`perfilSnap` → `perfil` → `autorizarEliminacion`), antes de
    las escrituras de `eliminarFeria.js:66-76` (`tx.delete` de la feria y del espejo, `tx.create` del historial).
- Consecuencia: un ID token emitido antes de la revocación (firma válida hasta que vence) todavía borra ferias. Las
  reglas (`sesionVigente` en `app/firestore.rules`) y las otras 12 callables ya lo rechazan.
- Patrón a seguir: `exigirSesionVigente(perfil, request, ErrorDelModulo)` de `app/functions/src/sesion.js:27-31`,
  justo después de leer la ficha y antes de autorizar (`src/sectores/guardarSectores.js:38-40`,
  `src/bitacora/exportar.js:32`; con lectura previa y transacción: `src/usuarios/adminGuardarUsuario.js:109,128`).
- Mapeo de códigos, ya correcto y sin cambios: `exigirSesionVigente` lanza
  `new N.ErrorEliminarFeria("no_autorizado", MENSAJE_SESION_REVOCADA)`; `aHttpsErrorEliminar`
  (`src/ferias/nucleo.js:123-129`) lo traduce con `ESTADO_HTTP_ELIMINAR.no_autorizado = "unauthenticated"`
  (`nucleo.js:11`), `details = { codigo: "no_autorizado" }` y `message = error.message`. Es lo mismo que esperan los
  demás casos de `tests/integracion/sesionRevocadaAdmin.test.js:78-80`. `nucleo.js` NO se toca.
- Una ficha inexistente (`perfil === null`) pasa la guardia (campo ausente vale 0) y sigue cayendo en `sin_permiso`:
  el caso `fantasma` de `tests/integracion/adminEliminarFeria.test.js:135` no cambia.
- Otras callables nuevas sin guardia: ninguna. Revisados todos los `export function crear*` de `src/` y todos los
  `onCall` de `src/index.js`: el único manejador que no llama a `exigirSesionVigente` es `ferias/eliminarFeria.js`
  (`usuarios/sesionPropia.js` es la excepción ya justificada). #174 (bitácora del municipio) no agregó callables:
  `bitacora/consultar.js:28` y `bitacora/exportar.js:32` ya traen la guardia.

## Patrones de diseño (Refactoring Guru)
¿La solución amerita un patrón de diseño? **No**, porque es reutilizar una cláusula de guarda que ya existe (`exigirSesionVigente`) en dos lecturas de un manejador.
Razón: son dos llamadas a un helper existente y dos entradas de test; una abstracción nueva no aporta nada.
Patrón: ninguno (https://refactoring.guru/design-patterns)
Regla de conveniencia: «dos llamadas a una cláusula de guarda existente no justifican una abstracción nueva».

## Tarea 1: adminEliminarFeria exige la sesión vigente en la lectura previa y en la transacción

Archivos a tocar (solo estos tres):
- `app/functions/tests/unit/sesionGuardia.test.js`
- `app/functions/tests/integracion/sesionRevocadaAdmin.test.js`
- `app/functions/src/ferias/eliminarFeria.js`

Orden TDD: primero los tests (pasos A y B), verificación en rojo, después el arreglo (paso C), verificación en verde.

### A. Test de aceptación unitario — `app/functions/tests/unit/sesionGuardia.test.js`
En `COMPROBACIONES`, agregar la entrada después de `"plantillas/crearFeriaDesdePlantilla.js": 1,`:
```js
  "ferias/eliminarFeria.js": 2, // lectura previa y transacción
```
No cambiar nada más de ese archivo (ni `EXCEPCIONES`, ni las expresiones regulares).

Con esto, antes del arreglo quedan en rojo «ferias/eliminarFeria.js llama a exigirSesionVigente 2 vez/veces e
importa src/sesion.js» (no importa el helper y lo llama 0 veces).

### B. Tests de aceptación de integración — `app/functions/tests/integracion/sesionRevocadaAdmin.test.js`
1. En el import de `./entorno.js` agregar `sembrar`:
```js
import { db, FERIA, FERIA_BASE, FieldValue, sembrarBase, sembrar, leer, contar, peticion, crearManejadorVerificarCorreo } from "./entorno.js";
```
2. Agregar el import del manejador, después del de `crearRecalcularGrillaSectores`:
```js
import { crearEliminarFeria } from "../../src/ferias/eliminarFeria.js";
```
3. En la tabla `CASOS`, agregar como ÚLTIMA entrada (después de `verificarCorreoPropio`):
```js
  ["adminEliminarFeria", crearEliminarFeria(deps), { feriaId: FERIA }],
```
   Con esa entrada el `describe.each` existente ya prueba: token revocado → `unauthenticated` +
   `details.codigo = "no_autorizado"` + `MENSAJE_SESION_REVOCADA` y la instantánea (documento de la feria, cantidad
   de ferias, historial) idéntica; token del instante de la revocación o posterior → el rechazo ya no es por sesión.
4. Agregar al final del archivo este `describe` completo:
```js
describe("adminEliminarFeria con la sesión revocada: la feria no se borra (emulador)", () => {
  const ESPEJO = `inscripciones_publicas/${FERIA}`;
  const RESTO = `ferias/${FERIA}/tarifas/1`;
  const eliminarCon = (authTime, dbUsado = db) => crearEliminarFeria({ ...deps, db: dbUsado })(con(authTime, { feriaId: FERIA }));
  const esRechazoDeSesion = (e) => {
    expect(e).not.toBeNull();
    expect(e.code).toBe("unauthenticated");
    expect(e.details).toEqual({ codigo: "no_autorizado" });
    expect(e.message).toBe(MENSAJE_SESION_REVOCADA);
  };
  const nadaSeBorro = async () => {
    expect(await leer(`ferias/${FERIA}`)).not.toBeNull();
    expect(await leer(ESPEJO)).not.toBeNull();
    expect(await leer(RESTO)).not.toBeNull();
    expect(await contar("historial")).toBe(0);
  };

  beforeEach(async () => {
    await sembrarConMapa();
    await sembrar({ [ESPEJO]: { nombre: FERIA_BASE.nombre, activa: true, abierta: false }, [RESTO]: { version: 1 } });
  });

  it("el token anterior a la revocación no borra la feria, ni su espejo público, ni sus subcolecciones", async () => {
    await revocar();
    esRechazoDeSesion(await errorDe(eliminarCon(T0)));
    await nadaSeBorro();
  });

  it("si la sesión se revoca entre la lectura previa y la transacción, la transacción también rechaza", async () => {
    // La lectura previa ve la ficha sin revocar; la revocación llega justo después, antes de la transacción.
    const dbQueRevocaTrasLeer = new Proxy(db, {
      get(objetivo, clave) {
        if (clave === "getAll") {
          return async (...refs) => {
            const snaps = await objetivo.getAll(...refs);
            await revocar();
            return snaps;
          };
        }
        const valor = Reflect.get(objetivo, clave);
        return typeof valor === "function" ? valor.bind(objetivo) : valor;
      },
    });
    esRechazoDeSesion(await errorDe(eliminarCon(T0, dbQueRevocaTrasLeer)));
    expect((await leer("usuarios/dev")).sesion_valida_desde).toBe(REVOCADA);
    await nadaSeBorro();
  });

  it("con el token posterior a la revocación la feria sí se borra y queda en la bitácora", async () => {
    await revocar();
    expect(await eliminarCon(REVOCADA + 1)).toMatchObject({ ok: true, feriaId: FERIA });
    expect(await leer(`ferias/${FERIA}`)).toBeNull();
    expect(await leer(ESPEJO)).toBeNull();
    const entradas = (await db.collection("historial").get()).docs.map((d) => d.data());
    expect(entradas).toHaveLength(1);
    expect(entradas[0]).toMatchObject({ tipo: "feria_eliminada", usuarioUid: "dev", detalles: { feriaId: FERIA } });
  });
});
```
   - El primer test queda rojo sin la guardia de la lectura previa; el segundo queda rojo si falta la guardia DENTRO
     de la transacción (con solo la lectura previa, la feria se borra). Los dos tienen que existir tal cual.
   - No debilitar ninguna aserción. Si el tercer test falla con `feria_con_historia`, NO editar el test ni
     `nucleo.js`: detenerse y reportar el motivo que trae `details.motivos`.
5. Opcional, sin más cambios: en el comentario de cabecera del archivo (líneas 1-3) nombrar también «eliminar feria».

### Verificación en rojo (después de A y B, antes de C)
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh eliminar-feria-sesion 1 --rojo 'env -C app/functions npx vitest run tests/unit/sesionGuardia.test.js'
```
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh eliminar-feria-sesion 1 --rojo "flock /home/cesar/ai-worktrees/.emu.lock env -C app node ../scripts/ci/relojDeMediodia.mjs 'npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only auth,firestore,functions --project demo-venta-puestos \"npm --prefix functions run test:integracion\"'"
```
(El segundo es el mismo comando de `test:funciones` sin el paso de unitarios, que en rojo cortaría antes de llegar al
emulador. Corre toda la integración. Debe fallar SOLO en `sesionRevocadaAdmin.test.js`: el caso `adminEliminarFeria`
«rechaza el token anterior…» y los dos primeros tests del `describe` nuevo. Si falla otro archivo, reportarlo.)
NO envolver ningún comando en `carga-segura`: el constructor ya corre dentro.

### C. Arreglo — `app/functions/src/ferias/eliminarFeria.js`
1. Agregar el import, después del de `./nucleo.js`:
```js
import { exigirSesionVigente } from "../sesion.js";
```
2. Lectura previa (hoy líneas 34-35). Reemplazar
```js
      const [perfilPrevio, feriaPrevia] = await db.getAll(perfilRef, feriaRef);
      autorizarEliminacion(datosDe(perfilPrevio), datosDe(feriaPrevia), feriaId);
```
   por
```js
      const [perfilPrevio, feriaPrevia] = await db.getAll(perfilRef, feriaRef);
      const perfilLeido = datosDe(perfilPrevio);
      exigirSesionVigente(perfilLeido, request, N.ErrorEliminarFeria);
      autorizarEliminacion(perfilLeido, datosDe(feriaPrevia), feriaId);
```
3. Transacción (hoy líneas 51-53). Insertar la guardia inmediatamente después de `const perfil = datosDe(perfilSnap);`
   y antes de `autorizarEliminacion(perfil, feria, feriaId);`:
```js
        const perfil = datosDe(perfilSnap);
        exigirSesionVigente(perfil, request, N.ErrorEliminarFeria);
        const feria = datosDe(feriaSnap);
        autorizarEliminacion(perfil, feria, feriaId);
```
4. Restricciones que impone `sesionGuardia.test.js` (no cambiar el test para esquivarlas):
   - exactamente 2 apariciones del texto `exigirSesionVigente(` en el archivo: NO escribir ese texto en comentarios
     (en un comentario decir «la sesión vigente» o «la revocación de sesión»);
   - cada llamada con la forma `exigirSesionVigente(<identificador>, request, N.ErrorEliminarFeria);`: el primer
     argumento es una variable, no `datosDe(...)` en línea; el segundo es `request` tal cual.
5. Se puede ajustar el texto de los comentarios de los pasos 2 y 4 del manejador para decir que también se comprueba
   la revocación de sesión. Nada más: ni `nucleo.js`, ni `sesion.js`, ni `index.js`, ni el orden de las lecturas.

### Verificación en verde (después de C)
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh eliminar-feria-sesion 1 'env -C app/functions npx vitest run tests/unit/sesionGuardia.test.js'
```
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh eliminar-feria-sesion 1 'flock /home/cesar/ai-worktrees/.emu.lock env -C app npm run test:funciones'
```
(`test:funciones` ignora cualquier filtro de archivo y corre todo: unitarios de functions y toda la integración.)
Las dos con salida 0. `tests/integracion/adminEliminarFeria.test.js` tiene que seguir en verde sin tocarlo.

### Commit
```
git commit --only -m "fix(ferias): adminEliminarFeria rechaza la sesión revocada

El manejador llegó con #172 sin la comprobación de sesion_valida_desde: un token
revocado todavía podía borrar ferias. Ahora exige la sesión vigente en la lectura
previa y de nuevo dentro de la transacción, antes de cualquier escritura." -- app/functions/src/ferias/eliminarFeria.js app/functions/tests/unit/sesionGuardia.test.js app/functions/tests/integracion/sesionRevocadaAdmin.test.js
```
Mensaje en español, sin atribución a ninguna IA (ni `Co-Authored-By` ni «Generated with»). Sin push.

## Verificación final
Cada una con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh eliminar-feria-sesion final '<cmd>'`, sin `carga-segura`:
- `flock /home/cesar/ai-worktrees/.emu.lock env -C app npm run test:funciones`
- `env -C app npm run test:unit`
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`

## Fuera de alcance
- `app/functions/src/ferias/nucleo.js`, `app/functions/src/sesion.js`, `app/functions/src/index.js` y cualquier otro
  manejador: el mapeo de códigos ya es correcto y las demás callables ya traen la guardia.
- `app/functions/tests/integracion/adminEliminarFeria.test.js`, `entorno.js` y el resto de los tests.
- Reglas de Firestore, frontend (`app/src`), CI, workflows y `scripts/`.
- La skill del arquitecto y sus scripts (`~/.claude/skills/...`): no se editan.
- Push, PR, merge y despliegue.

PLAN_LISTO
