# Plan: el puesto extra exige una sesión vigente (venta-puestos #165)

## Objetivo
La PR #165 (puestos-extra) se fusionó con develop en 703225cb. Develop trae la guardia
`app/functions/tests/unit/sesionGuardia.test.js`: toda callable que lee la ficha de quien llama tiene que llamar a
`exigirSesionVigente` (`src/sesion.js`). La callable nueva `adminAgregarPuestoExtra` no lo hace. Hoy una sesión
revocada (marca `sesion_valida_desde` en la ficha) todavía puede crear puestos extra con precio. Hay que cerrar ese
hueco con la misma comprobación que el resto de las callables, sin cambiar nada más.

## Diagnóstico
- `src/puestos/agregarPuestoExtra.js:165-171`: dentro de la transacción se lee la ficha
  (`tx.getAll(db.doc(\`usuarios/${uid}\`), …)`) y se autoriza con `autorizar(perfil, "agregar_puesto", …)`. No se
  comprueba la revocación.
- `src/sesion.js:27`: `exigirSesionVigente(perfil, request, ErrorDelModulo)` lanza
  `new ErrorDelModulo("no_autorizado", MENSAJE_SESION_REVOCADA)`. `ErrorPuestoExtra` acepta `(codigo, mensaje)`
  (ver `:85`, `ErrorPuestoExtra("no_autorizado", MENSAJES_PUESTO_EXTRA.sin_mfa)`).
- Patrón a seguir: `src/grilla/mantenerGrilla.js:80-82` (leer la ficha → `exigirSesionVigente` → `autorizar`) y
  `ferias/eliminarFeria.js`, que también lo hace dentro de una transacción.
- `vitest run tests/unit/sesionGuardia.test.js` sobre 703225cb: 1 fallo, porque la lista de manejadores incluye
  `puestos/agregarPuestoExtra.js` y `COMPROBACIONES` no lo tiene.

## Patrones de diseño (Refactoring Guru)
No aplica: es una cláusula de guarda existente aplicada en un lugar más.

## Entorno
- Todo se ejecuta en `app/functions`, con `node_modules` ya instalado.
- Los tests unitarios se corren en local: `npx vitest run tests/unit/...`.
- Los de integración (`tests/integracion`, emulador de Firestore) se corren en el CI del PR, no en local. Sin Docker.

## Reglas para el constructor
- Sin push ni PR. No tocar `.env`, `.githooks`, `firestore.rules` ni `~/.claude`. No escribir fuera del worktree.
- Commit con `git -c core.fsmonitor=false commit --only -- <rutas>`, mensaje en español, sin atribución a IA,
  nunca `--no-verify`.
- Toda verificación va con
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh puesto-extra-sesion <1|final> [--rojo] '<comando>'`.
  `verificacion.txt` es de solo anexar. Si algo sale mal, se corrige y se repite EL MISMO comando.
- No se quita ni se debilita ninguna aserción existente. Datos de prueba ficticios.

## Tarea 1: `adminAgregarPuestoExtra` comprueba la revocación de sesión

### Orden obligatorio
1. Escribir los tests.
2. Correr el rojo.
3. Cambiar `src/`.
4. Correr el verde.

### Tests de aceptación
1. `app/functions/tests/unit/sesionGuardia.test.js`: agregar a `COMPROBACIONES` la entrada
   `"puestos/agregarPuestoExtra.js": 1, // dentro de la transacción, tras leer la ficha`.
2. `app/functions/tests/integracion/sesionRevocadaAdmin.test.js`:
   - agregar `import { crearAdminAgregarPuestoExtra } from "../../src/puestos/agregarPuestoExtra.js";`;
   - agregar este caso literal a `CASOS`, en el sector Molino, que no necesita siembra extra. Sus 20 puestos y la
     regla `21..final` dejan cubierto el número 21:
     `["adminAgregarPuestoExtra", crearAdminAgregarPuestoExtra(deps), { feriaId: FERIA, sector: "Sector Molino", motivo: "Puesto adicional pedido en terreno", idempotencyKey: "clave-extra-sesion-000001" }],`
   - en el arreglo de `instantanea()`, sumar `await contar(\`ferias/${FERIA}/puestos_extra\`), await contar(\`ferias/${FERIA}/avisos_admin\`)`;
   - en el `it` de las llamadas con sesión vigente (hoy `:105-112`), agregar
     `expect(await porNombre.adminAgregarPuestoExtra()).toMatchObject({ estado: "creado", puestoId: "molino_21", reglaCreada: false });`
     y que el título del `it` nombre el puesto extra. Si `porNombre` tiene otra forma, adaptar solo la manera de
     invocarlo, manteniendo la aserción;
   - líneas 2-3 del comentario de cabecera: «…bloqueo, grilla, eliminar feria, puesto extra y verificarCorreoPropio…».
   No se quita ni se debilita ninguna aserción.

### Cambio
En `app/functions/src/puestos/agregarPuestoExtra.js`:
- `import { exigirSesionVigente } from "../sesion.js";` junto a los demás `import`.
- La línea exacta `exigirSesionVigente(perfil, request, ErrorPuestoExtra);`, insertada después de
  `const perfil = perfilSnap.exists ? perfilSnap.data() : null;` (`:168`) y antes de `autorizar(...)` (`:171`).
  `request` es el parámetro de la callable (`:151`) y la guardia exige ese literal. No se acepta otra forma.
- Una ficha inexistente o sin `sesion_valida_desde`, con un token sin `auth_time`, da `sesionVigente === true`
  (0 <= 0). Por eso los tests de `adminAgregarPuestoExtra.test.js` no cambian de resultado.

### Verificación
- Rojo, con los tests ya escritos y ANTES del cambio en `src/`:
  `verificar.sh puesto-extra-sesion 1 --rojo 'bash -c "cd app/functions && npx vitest run tests/unit/sesionGuardia.test.js"'`.
  El fallo tiene que ser `puestos/agregarPuestoExtra.js llama a exigirSesionVigente…` (falta el import o hay 0
  llamadas). Si falla la prueba de la lista, el test no quedó bien.
- Verde: el mismo comando, sin `--rojo`.
- Unitarios completos:
  `verificar.sh puesto-extra-sesion 1 'bash -c "cd app/functions && npx vitest run tests/unit"'`. Tiene que salir 0.
- Sintaxis del test de integración:
  `verificar.sh puesto-extra-sesion 1 'node --check app/functions/tests/integracion/sesionRevocadaAdmin.test.js'`.
- En functions no hay lint: no se registra nada.

### Commit
`fix(puestos-extra): el alta de puesto extra rechaza una sesión revocada`
(`src/puestos/agregarPuestoExtra.js`, `tests/unit/sesionGuardia.test.js`, `tests/integracion/sesionRevocadaAdmin.test.js`).

## Verificación final
- `verificar.sh puesto-extra-sesion final 'red-team-fuzzer --base 703225cb .'`
- `verificar.sh puesto-extra-sesion final 'universal-pattern-detector --with-semgrep --base 703225cb .'`
- `reporte.md` con lo hecho y `git log --oneline 703225cb..HEAD`.

## Criterio del arquitecto después de publicar
El push lo hace el arquitecto después de `revisar`. El CI de la PR #165 tiene que salir en verde estricto. En el log
de integración, el conteo de `sesionRevocadaAdmin.test.js` tiene que subir respecto de develop por el caso nuevo y
la aserción de éxito.

## Fuera de alcance
- `firestore.rules`, la UI del panel y el resto de las callables.
- Los borradores #110 y #119.

## Respuesta a la crítica (opus, ronda 1)
Apliqué las 10 objeciones:
- ficha inexistente da sesión vigente;
- caso literal en Molino;
- aserción de éxito real;
- instantánea con `puestos_extra` y `avisos_admin`;
- orden del rojo;
- sin lint;
- línea exacta;
- push del arquitecto;
- comentario exacto.

Construye Codex cuando haya cupo, porque es zona sensible. Se sella con `ARQ_CRITICA_PLAN=0`, porque gemini está
vetado y Codex no tiene cupo para criticar.

PLAN_LISTO
