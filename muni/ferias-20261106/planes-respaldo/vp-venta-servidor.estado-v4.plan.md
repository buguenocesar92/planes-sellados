# Plan: cerrar y verificar la compuerta de `registrarVenta`

## Diagnóstico

El worktree está limpio en `794592b` (`git status --short` no devuelve líneas). El plan anterior decía `12d0984`, pero ese commit ya fue superado por la corrección de la callable.

- El navegador aún conserva la escritura directa mediante `registrarVentasConCupo` (`app/src/hooks/useFirestore.js:1892-1988`).
- El panel selecciona el escritor con `modoVenta` (`app/src/lib/ventaServidor.js:12-16`) y llama a `registrarVentaServidor` cuando corresponde (`app/src/components/GestionPuestos.jsx:2340-2377`).
- La callable lee feria, perfil, jornada, tarifas e idempotencia dentro de una transacción (`app/functions/src/venta/registrarVenta.js:33-40`).
- La guardia requerida ya está implementada y ocurre antes de idempotencia y de cualquier escritura (`app/functions/src/venta/registrarVenta.js:41-49`):

```js
if (feria?.ventaServidor !== true) {
  throw new N.ErrorVenta("sin_permiso");
}
```

- La fixture ya establece `ventaServidor: true` (`app/functions/tests/integracion/entorno.js:28-31`) y exporta `FieldValue` (`:7`).
- La regresión actual solo prueba `false` y ausencia, y solo comprueba puesto e historial (`app/functions/tests/integracion/registrarVenta.test.js:94-112`). Falta probar `null`, `"true"`, `1`, cupo, comprador, reserva e idempotencia.
- Firestore Rules ya bloquea ventas nuevas del navegador cuando la marca es verdadera (`app/firestore.rules:246-251`, `:921-930`) y mantiene `operaciones_venta` solo para Admin SDK (`:1040-1042`).
- La configuración de Functions, emuladores, CSP, CI y documentación ya existe (`app/firebase.json:291-333`, `app/firebase.test.json:1-10`, `.github/workflows/ci-cd.yml:137-146`, `:422-445`, `docs/venta-servidor.md:1-101`).

## Patrones de diseño (Refactoring Guru)

**No** — el caso de uso tiene una sola implementación; la separación entre núcleo puro y adaptador transaccional ya resuelve la variación sin introducir Strategy, Factory u otro patrón adicional.

## Cambios al plan

- Se conserva lo ya implementado en las tareas 1, 2, 4, 5 y 6.
- La guardia de producción y la fixture de Functions de la tarea 3 ya están implementadas; la tarea 3 queda limitada a completar la prueba de regresión.
- Se reescribe la verificación final con los comandos exactos solicitados. No sustituirlos por scripts alternativos, `git status --porcelain` ni `|| true`.
- No cambian los criterios funcionales; se amplía la cobertura de la prueba para cumplir la revisión-3.

## Tarea 1: Base pura compartida y copia verificada — CONSERVADA

**Archivos exactos ya creados o modificados; no tocarlos:**

- `app/src/lib/grillaPuestos.js`
- `app/src/lib/cupoDiario.js`
- `app/src/lib/precioVenta.js`
- `app/src/hooks/useFirestore.js`
- `app/functions/package.json`
- `app/functions/package-lock.json`
- `app/functions/scripts/copiarCompartido.mjs`
- `app/functions/compartido/agendaPagos.js`
- `app/functions/compartido/comprador.js`
- `app/functions/compartido/csv.js`
- `app/functions/compartido/cupoDiario.js`
- `app/functions/compartido/estadoPuesto.js`
- `app/functions/compartido/fichaRut.js`
- `app/functions/compartido/grillaPuestos.js`
- `app/functions/compartido/inscripcion.js`
- `app/functions/compartido/inscritos.js`
- `app/functions/compartido/jornadaDia.js`
- `app/functions/compartido/nombreUsuario.js`
- `app/functions/compartido/personas.js`
- `app/functions/compartido/precioDinamicoFeria.js`
- `app/functions/compartido/precioVenta.js`
- `app/functions/compartido/topeVenta.js`
- `app/functions/compartido/ventaForm.js`
- `app/tests/unit/grillaPuestos.test.js`
- `app/tests/unit/cupoDiarioEstado.test.js`
- `app/tests/unit/precioVentaResultado.test.js`
- `app/tests/unit/compartidoFunciones.test.js`

**Qué queda fijado**

- `puestoDeGrilla(sectores, puestoId)` deriva número y sector desde la feria.
- `estadoCupoDelDia(cupoData, puestos, ventaId)` conserva `legado` y añade una clave por puesto.
- `resultadoPrecioVenta(...)` distingue `precio: null` de un precio válido.
- `functions/compartido` debe ser byte a byte igual a `src/lib`.

El script conserva estas expresiones críticas:

```js
const IMPORTACION = /(?:^|\n)\s*(?:import|export)\s+(?:[^'";]*?\s+from\s+)?["']([^"']+)["']/g;
const ESPECIFICADOR_VALIDO = /^\.\/[A-Za-z0-9_-]+\.js$/;
const IMPORT_DINAMICO = /\bimport\s*\(/;
```

**Test TDD completo existente**

`app/tests/unit/grillaPuestos.test.js`, `app/tests/unit/cupoDiarioEstado.test.js`, `app/tests/unit/precioVentaResultado.test.js` y `app/tests/unit/compartidoFunciones.test.js`. No crear una segunda implementación ni modificar sus aserciones.

**Verificación**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 1 'cd app && npx vitest run tests/unit/grillaPuestos.test.js tests/unit/precioVentaResultado.test.js tests/unit/cupoDiarioEstado.test.js tests/unit/compartidoFunciones.test.js && node functions/scripts/copiarCompartido.mjs --verificar'
```

Salida esperada: código `0`, todos los tests verdes y `functions/compartido coincide con src/lib.`

**Aceptación**

- No se modifica ningún archivo de esta tarea.
- La copia pasa comparación SHA-256.
- Ningún módulo compartido importa Firebase, React, `import.meta` ni `import()` dinámico.

## Tarea 2: Núcleo puro de venta — CONSERVADA

**Archivos exactos ya creados o modificados; no tocarlos:**

- `app/functions/src/venta/nucleo.js`
- `app/functions/tests/unit/nucleo.test.js`

**Contrato**

No cambiar estas firmas:

```js
validarSolicitud(data)
verificarSesion(request, opciones)
verificarPerfil(perfil, feria, feriaId)
derivarPuesto(solicitado, feria, docPuesto)
preciosDeVenta(puestos, ficha, feria, tarifas)
aHttpsError(error, HttpsError)
```

`validarSolicitud` solo acepta `feriaId`, `idempotencyKey`, `puestos` y `comprador`. El servidor deriva monto, número, sector, `ventaId`, cupo, agenda e historial.

**Test TDD completo existente**

`app/functions/tests/unit/nucleo.test.js:1-345`, incluyendo:

- sesión, App Check y MFA;
- perfil, rol, tenant y feria asignada;
- rechazo de campos derivados del cliente;
- precio `null` como `sin_precio`;
- mezcla de sectores como `validacion`;
- traducción de `ErrorVenta` sin filtrar PII.

**Verificación**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 2 'cd app/functions && npm ci && npm run test:unit'
```

Salida esperada: código `0`, todos los unitarios de Functions verdes.

**Aceptación**

- No hay imports de Firebase en `nucleo.js`.
- El cliente no puede imponer monto, número, sector, `ventaId` ni campos de auditoría.
- Una venta con sectores distintos devuelve `validacion`.

## Tarea 3: Completar la regresión estricta de `ventaServidor`

**Archivo exacto a modificar:**

- `app/functions/tests/integracion/registrarVenta.test.js`

No modificar nuevamente:

- `app/functions/src/venta/registrarVenta.js`
- `app/functions/tests/integracion/entorno.js`

La guardia existente debe permanecer exactamente en `registrarVenta.js:42-44`.

**Qué cambiar**

Reemplazar el test actual de las líneas `94-112` por este test completo:

```js
  it.each([
    ["false", false],
    ["ausente", undefined],
    ["null", null],
    ["cadena true", "true"],
    ["entero 1", 1],
  ])(
    "rechaza una venta directa si ventaServidor es %s y no escribe ningún documento",
    async (_etiqueta, marca) => {
      const reservaPath = `ferias/${FERIA}/reservas/molino_1`;
      await sembrar({
        [reservaPath]: {
          uid: "vend",
          nombre: "V",
          expira: new Date(Date.now() + 300000),
        },
      });

      if (marca === undefined) {
        await db.doc(`ferias/${FERIA}`).update({
          ventaServidor: FieldValue.delete(),
        });
      } else {
        await db.doc(`ferias/${FERIA}`).update({
          ventaServidor: marca,
        });
      }

      expect(
        await codigoDe(
          crearManejador()(peticion({ data: solicitud() })),
        ),
      ).toBe("sin_permiso");

      expect(await leer(RUTA("molino_1"))).toBeNull();
      expect(await leer(CUPO())).toBeNull();
      expect(
        await leer(`ferias/${FERIA}/compradores/puestos_molino_1`),
      ).toBeNull();
      expect(await leer(reservaPath)).toMatchObject({
        uid: "vend",
        nombre: "V",
      });
      expect(await contar("historial")).toBe(0);
      expect(await contar(`ferias/${FERIA}/operaciones_venta`)).toBe(0);
    },
  );
```

El test debe conservar la importación existente de `FieldValue` desde `./entorno.js`.

**TDD y verificación**

En el estado actual, la guardia ya existe; por tanto, ejecutar directamente:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 3 'cd app && npm run test:funciones'
```

Salida esperada: código `0`; unitarios e integración de Functions verdes.

Para reproducir el rojo histórico antes de la guardia, solo sobre el snapshot `12d0984` y antes de aplicar `registrarVenta.js:42-44`:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 3 --rojo 'cd app && npm run test:funciones'
```

Salida esperada histórica: código `1`, porque `false`, ausencia, `null`, `"true"` y `1` no podían ser rechazados por la callable anterior.

**Aceptación**

- Los cinco valores reciben `details.codigo === "sin_permiso"`.
- No se crea puesto, cupo, comprador, reserva, historial ni `operaciones_venta`.
- La reserva preexistente permanece intacta.
- La marca booleana `true` continúa permitiendo las ventas válidas existentes.
- La guardia permanece dentro de la transacción y antes de toda escritura.
- La prueba agregada queda por debajo de 20 KB de diff.

## Tarea 4: Firestore Rules detrás de `ventaServidor` — CONSERVADA

**Archivos ya modificados; no tocarlos:**

- `app/firestore.rules`
- `app/tests/reglas/ventaServidor.rules.test.js`

**Contrato**

Conservar exactamente:

```text
feriaVendeHoy:
  f.get('ventaServidor', false) != true
```

La marca solo puede ser modificada por `devs` (`app/firestore.rules:185-188`). `operaciones_venta` permanece con `allow read, write: if false` (`:1040-1042`).

**Test TDD completo existente**

`app/tests/reglas/ventaServidor.rules.test.js:55-145`, con cobertura de:

- marca ausente y falsa;
- lote completo;
- contador sin puesto;
- puesto sin contador;
- comprador aislado;
- escrituras de cliente;
- lecturas y correcciones autorizadas;
- permisos de `devs`;
- bloqueo de `operaciones_venta`.

**Verificación**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 4 'cd app && npm run test:reglas'
```

Salida esperada: código `0`, sin fallos nuevos.

La evidencia histórica roja, si se reconstruye desde `9201592` antes de las reglas, debe usar exactamente:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 4 --rojo 'cd app && npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "npx vitest run tests/reglas/ventaServidor.rules.test.js --no-file-parallelism"'
```

**Aceptación**

- Una feria marcada rechaza cualquier subconjunto de una venta nueva desde el navegador.
- Pagos, reservas, lecturas y correcciones siguen funcionando.
- No se modifican `escrituraPuesto`, `cupoIncrementado` ni reglas ajenas al contrato.

## Tarea 5: Panel y cliente callable — CONSERVADA

**Archivos ya creados o modificados; no tocarlos:**

- `app/src/lib/ventaServidor.js`
- `app/src/lib/ventaServidorCliente.js`
- `app/src/components/GestionPuestos.jsx`
- `app/firebase.json`
- `app/src/lib/firebase.js`
- `app/tests/unit/ventaServidor.test.js`
- `app/tests/unit/ventaServidorPanel.test.js`
- `app/tests/unit/cabecerasCsp.test.js`
- `app/tests/unit/appCheckEnterprise.test.js`

**Contrato**

```js
modoVenta({ ventaServidor: true }, "true") === "servidor";
modoVenta({ ventaServidor: true }, "false") === "bloqueado";
modoVenta({}, "true") === "cliente";
```

En modo servidor:

- llamar únicamente a `registrarVentaServidor`;
- usar `ventaIdDelIntento(...)` como `idempotencyKey`;
- no llamar a `registrarVentasConCupo`;
- no crear una segunda entrada `venta_registrada`.

En modo bloqueado, no escribir.

**Test TDD completo existente**

- `app/tests/unit/ventaServidor.test.js:1-78`
- `app/tests/unit/ventaServidorPanel.test.js:1-30`
- `app/tests/unit/cabecerasCsp.test.js:1-67`
- `app/tests/unit/appCheckEnterprise.test.js:1-100`

**Verificación**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 5 'cd app && npx vitest run tests/unit/ventaServidor.test.js tests/unit/ventaServidorPanel.test.js tests/unit/cabecerasCsp.test.js tests/unit/cabeceras.test.js tests/unit/integracionPr6.test.js'
```

Salida esperada: código `0`.

**Aceptación**

- Feria sin marca: comportamiento cliente existente.
- Feria marcada y bandera falsa: bloqueo sin escritura.
- Feria marcada y bandera verdadera: solo callable.
- CSP contiene exactamente `https://southamerica-west1-ferias-graneros.cloudfunctions.net`.
- No se introducen secretos ni valores de credenciales.

## Tarea 6: Despliegue preparado y cierre reproducible — CONSERVADA

**Archivos ya creados o modificados; no tocarlos:**

- `app/firebase.json`
- `app/firebase.test.json`
- `app/package.json`
- `.github/workflows/ci-cd.yml`
- `app/tests/unit/despliegueFunciones.test.js`
- `docs/venta-servidor.md`

**Configuración crítica**

- `app/firebase.json:313-330`: Functions Node 22 y predeploy exacto:

```json
"predeploy": [
  "node \"$RESOURCE_DIR/scripts/copiarCompartido.mjs\" --verificar"
]
```

- `app/package.json:11-14`: scripts `test:unit`, `test:reglas`, `test:funciones`.
- `.github/workflows/ci-cd.yml:422-439`: despliegue condicionado exactamente por:

```yaml
if: vars.DEPLOY_FUNCTIONS == 'true'
```

- El build conserva `PUBLIC_VENTAS_SERVIDOR=false` en pull requests.
- No activar Blaze, Functions ni `PUBLIC_VENTAS_SERVIDOR` en este plan.

**Test TDD completo existente**

`app/tests/unit/despliegueFunciones.test.js:1-84`, que cubre Functions, Node 22, puertos del emulador, CI, despliegue opcional, CSP y documentación.

**Verificación final exacta**

Ejecutar en este orden, conservando stdout, stderr y código de salida completos en la evidencia de verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor final 'cd app && npm run test:unit && npm run test:reglas && npm run test:funciones && node functions/scripts/copiarCompartido.mjs --verificar && npm run build'
```

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor final-status 'git status --short && git diff --stat 9201592..HEAD'
```

```bash
red-team-fuzzer .
```

```bash
universal-pattern-detector --with-semgrep .
```

No reemplazar estos comandos por `git status --porcelain`, scripts de emulador alternativos ni `|| true`.

**Salida esperada**

- Primera orden: código `0`; unitarios, reglas, Functions, copia y build verdes.
- Segunda orden: `git status --short` muestra únicamente el cambio de `app/functions/tests/integracion/registrarVenta.test.js` si aún no se creó commit; el diff relativo a `9201592` no contiene credenciales.
- `red-team-fuzzer .`: código `0`.
- `universal-pattern-detector --with-semgrep .`: código `0`.

**Aceptación**

- CI conserva sus jobs y el despliegue de Functions sigue siendo opcional.
- La copia compartida se verifica antes del deploy.
- La documentación cubre Blaze, App Check, MFA, región y rollback.
- Todas las verificaciones exactas quedan registradas con su salida completa.
- El cambio adicional de esta replanificación queda por debajo de 20 KB.

## Fuera de alcance

- No tocar `app/src/hooks/useFirestore.js`, salvo que una prueba existente falle por la regresión.
- No tocar nuevamente `app/functions/src/venta/registrarVenta.js` ni `app/functions/tests/integracion/entorno.js`.
- No modificar `app/firestore.rules` ni `app/tests/reglas/ventaServidor.rules.test.js`.
- No cambiar precios, cupos, reservas, idempotencia, MFA, App Check, CSP ni región.
- No activar `PUBLIC_VENTAS_SERVIDOR`, `DEPLOY_FUNCTIONS` ni Blaze.
- No desplegar Firebase, Functions, Hosting ni reglas.
- No modificar Laravel, Webpay, migraciones, seeders ni esquemas de producción.
- No leer ni modificar `.env`, llaves, certificados, `auth.json`, archivos SOPS ni credenciales.
- No añadir rate limiting, TTL de `operaciones_venta`, E2E de navegador ni cambios de UX.
- No corregir fallos preexistentes de la línea base.

PLAN_LISTO
# Plan: cerrar y verificar la compuerta de `registrarVenta`

## Diagnóstico

El worktree está limpio en `794592b` (`git status --short` no devuelve líneas). El plan anterior decía `12d0984`, pero ese commit ya fue superado por la corrección de la callable.

- El navegador aún conserva la escritura directa mediante `registrarVentasConCupo` (`app/src/hooks/useFirestore.js:1892-1988`).
- El panel selecciona el escritor con `modoVenta` (`app/src/lib/ventaServidor.js:12-16`) y llama a `registrarVentaServidor` cuando corresponde (`app/src/components/GestionPuestos.jsx:2340-2377`).
- La callable lee feria, perfil, jornada, tarifas e idempotencia dentro de una transacción (`app/functions/src/venta/registrarVenta.js:33-40`).
- La guardia requerida ya está implementada y ocurre antes de idempotencia y de cualquier escritura (`app/functions/src/venta/registrarVenta.js:41-49`):

```js
if (feria?.ventaServidor !== true) {
  throw new N.ErrorVenta("sin_permiso");
}
```

- La fixture ya establece `ventaServidor: true` (`app/functions/tests/integracion/entorno.js:28-31`) y exporta `FieldValue` (`:7`).
- La regresión actual solo prueba `false` y ausencia, y solo comprueba puesto e historial (`app/functions/tests/integracion/registrarVenta.test.js:94-112`). Falta probar `null`, `"true"`, `1`, cupo, comprador, reserva e idempotencia.
- Firestore Rules ya bloquea ventas nuevas del navegador cuando la marca es verdadera (`app/firestore.rules:246-251`, `:921-930`) y mantiene `operaciones_venta` solo para Admin SDK (`:1040-1042`).
- La configuración de Functions, emuladores, CSP, CI y documentación ya existe (`app/firebase.json:291-333`, `app/firebase.test.json:1-10`, `.github/workflows/ci-cd.yml:137-146`, `:422-445`, `docs/venta-servidor.md:1-101`).

## Patrones de diseño (Refactoring Guru)

**No** — el caso de uso tiene una sola implementación; la separación entre núcleo puro y adaptador transaccional ya resuelve la variación sin introducir Strategy, Factory u otro patrón adicional.

## Cambios al plan

- Se conserva lo ya implementado en las tareas 1, 2, 4, 5 y 6.
- La guardia de producción y la fixture de Functions de la tarea 3 ya están implementadas; la tarea 3 queda limitada a completar la prueba de regresión.
- Se reescribe la verificación final con los comandos exactos solicitados. No sustituirlos por scripts alternativos, `git status --porcelain` ni `|| true`.
- No cambian los criterios funcionales; se amplía la cobertura de la prueba para cumplir la revisión-3.

## Tarea 1: Base pura compartida y copia verificada — CONSERVADA

**Archivos exactos ya creados o modificados; no tocarlos:**

- `app/src/lib/grillaPuestos.js`
- `app/src/lib/cupoDiario.js`
- `app/src/lib/precioVenta.js`
- `app/src/hooks/useFirestore.js`
- `app/functions/package.json`
- `app/functions/package-lock.json`
- `app/functions/scripts/copiarCompartido.mjs`
- `app/functions/compartido/agendaPagos.js`
- `app/functions/compartido/comprador.js`
- `app/functions/compartido/csv.js`
- `app/functions/compartido/cupoDiario.js`
- `app/functions/compartido/estadoPuesto.js`
- `app/functions/compartido/fichaRut.js`
- `app/functions/compartido/grillaPuestos.js`
- `app/functions/compartido/inscripcion.js`
- `app/functions/compartido/inscritos.js`
- `app/functions/compartido/jornadaDia.js`
- `app/functions/compartido/nombreUsuario.js`
- `app/functions/compartido/personas.js`
- `app/functions/compartido/precioDinamicoFeria.js`
- `app/functions/compartido/precioVenta.js`
- `app/functions/compartido/topeVenta.js`
- `app/functions/compartido/ventaForm.js`
- `app/tests/unit/grillaPuestos.test.js`
- `app/tests/unit/cupoDiarioEstado.test.js`
- `app/tests/unit/precioVentaResultado.test.js`
- `app/tests/unit/compartidoFunciones.test.js`

**Qué queda fijado**

- `puestoDeGrilla(sectores, puestoId)` deriva número y sector desde la feria.
- `estadoCupoDelDia(cupoData, puestos, ventaId)` conserva `legado` y añade una clave por puesto.
- `resultadoPrecioVenta(...)` distingue `precio: null` de un precio válido.
- `functions/compartido` debe ser byte a byte igual a `src/lib`.

El script conserva estas expresiones críticas:

```js
const IMPORTACION = /(?:^|\n)\s*(?:import|export)\s+(?:[^'";]*?\s+from\s+)?["']([^"']+)["']/g;
const ESPECIFICADOR_VALIDO = /^\.\/[A-Za-z0-9_-]+\.js$/;
const IMPORT_DINAMICO = /\bimport\s*\(/;
```

**Test TDD completo existente**

`app/tests/unit/grillaPuestos.test.js`, `app/tests/unit/cupoDiarioEstado.test.js`, `app/tests/unit/precioVentaResultado.test.js` y `app/tests/unit/compartidoFunciones.test.js`. No crear una segunda implementación ni modificar sus aserciones.

**Verificación**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 1 'cd app && npx vitest run tests/unit/grillaPuestos.test.js tests/unit/precioVentaResultado.test.js tests/unit/cupoDiarioEstado.test.js tests/unit/compartidoFunciones.test.js && node functions/scripts/copiarCompartido.mjs --verificar'
```

Salida esperada: código `0`, todos los tests verdes y `functions/compartido coincide con src/lib.`

**Aceptación**

- No se modifica ningún archivo de esta tarea.
- La copia pasa comparación SHA-256.
- Ningún módulo compartido importa Firebase, React, `import.meta` ni `import()` dinámico.

## Tarea 2: Núcleo puro de venta — CONSERVADA

**Archivos exactos ya creados o modificados; no tocarlos:**

- `app/functions/src/venta/nucleo.js`
- `app/functions/tests/unit/nucleo.test.js`

**Contrato**

No cambiar estas firmas:

```js
validarSolicitud(data)
verificarSesion(request, opciones)
verificarPerfil(perfil, feria, feriaId)
derivarPuesto(solicitado, feria, docPuesto)
preciosDeVenta(puestos, ficha, feria, tarifas)
aHttpsError(error, HttpsError)
```

`validarSolicitud` solo acepta `feriaId`, `idempotencyKey`, `puestos` y `comprador`. El servidor deriva monto, número, sector, `ventaId`, cupo, agenda e historial.

**Test TDD completo existente**

`app/functions/tests/unit/nucleo.test.js:1-345`, incluyendo:

- sesión, App Check y MFA;
- perfil, rol, tenant y feria asignada;
- rechazo de campos derivados del cliente;
- precio `null` como `sin_precio`;
- mezcla de sectores como `validacion`;
- traducción de `ErrorVenta` sin filtrar PII.

**Verificación**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 2 'cd app/functions && npm ci && npm run test:unit'
```

Salida esperada: código `0`, todos los unitarios de Functions verdes.

**Aceptación**

- No hay imports de Firebase en `nucleo.js`.
- El cliente no puede imponer monto, número, sector, `ventaId` ni campos de auditoría.
- Una venta con sectores distintos devuelve `validacion`.

## Tarea 3: Completar la regresión estricta de `ventaServidor`

**Archivo exacto a modificar:**

- `app/functions/tests/integracion/registrarVenta.test.js`

No modificar nuevamente:

- `app/functions/src/venta/registrarVenta.js`
- `app/functions/tests/integracion/entorno.js`

La guardia existente debe permanecer exactamente en `registrarVenta.js:42-44`.

**Qué cambiar**

Reemplazar el test actual de las líneas `94-112` por este test completo:

```js
  it.each([
    ["false", false],
    ["ausente", undefined],
    ["null", null],
    ["cadena true", "true"],
    ["entero 1", 1],
  ])(
    "rechaza una venta directa si ventaServidor es %s y no escribe ningún documento",
    async (_etiqueta, marca) => {
      const reservaPath = `ferias/${FERIA}/reservas/molino_1`;
      await sembrar({
        [reservaPath]: {
          uid: "vend",
          nombre: "V",
          expira: new Date(Date.now() + 300000),
        },
      });

      if (marca === undefined) {
        await db.doc(`ferias/${FERIA}`).update({
          ventaServidor: FieldValue.delete(),
        });
      } else {
        await db.doc(`ferias/${FERIA}`).update({
          ventaServidor: marca,
        });
      }

      expect(
        await codigoDe(
          crearManejador()(peticion({ data: solicitud() })),
        ),
      ).toBe("sin_permiso");

      expect(await leer(RUTA("molino_1"))).toBeNull();
      expect(await leer(CUPO())).toBeNull();
      expect(
        await leer(`ferias/${FERIA}/compradores/puestos_molino_1`),
      ).toBeNull();
      expect(await leer(reservaPath)).toMatchObject({
        uid: "vend",
        nombre: "V",
      });
      expect(await contar("historial")).toBe(0);
      expect(await contar(`ferias/${FERIA}/operaciones_venta`)).toBe(0);
    },
  );
```

El test debe conservar la importación existente de `FieldValue` desde `./entorno.js`.

**TDD y verificación**

En el estado actual, la guardia ya existe; por tanto, ejecutar directamente:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 3 'cd app && npm run test:funciones'
```

Salida esperada: código `0`; unitarios e integración de Functions verdes.

Para reproducir el rojo histórico antes de la guardia, solo sobre el snapshot `12d0984` y antes de aplicar `registrarVenta.js:42-44`:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 3 --rojo 'cd app && npm run test:funciones'
```

Salida esperada histórica: código `1`, porque `false`, ausencia, `null`, `"true"` y `1` no podían ser rechazados por la callable anterior.

**Aceptación**

- Los cinco valores reciben `details.codigo === "sin_permiso"`.
- No se crea puesto, cupo, comprador, reserva, historial ni `operaciones_venta`.
- La reserva preexistente permanece intacta.
- La marca booleana `true` continúa permitiendo las ventas válidas existentes.
- La guardia permanece dentro de la transacción y antes de toda escritura.
- La prueba agregada queda por debajo de 20 KB de diff.

## Tarea 4: Firestore Rules detrás de `ventaServidor` — CONSERVADA

**Archivos ya modificados; no tocarlos:**

- `app/firestore.rules`
- `app/tests/reglas/ventaServidor.rules.test.js`

**Contrato**

Conservar exactamente:

```text
feriaVendeHoy:
  f.get('ventaServidor', false) != true
```

La marca solo puede ser modificada por `devs` (`app/firestore.rules:185-188`). `operaciones_venta` permanece con `allow read, write: if false` (`:1040-1042`).

**Test TDD completo existente**

`app/tests/reglas/ventaServidor.rules.test.js:55-145`, con cobertura de:

- marca ausente y falsa;
- lote completo;
- contador sin puesto;
- puesto sin contador;
- comprador aislado;
- escrituras de cliente;
- lecturas y correcciones autorizadas;
- permisos de `devs`;
- bloqueo de `operaciones_venta`.

**Verificación**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 4 'cd app && npm run test:reglas'
```

Salida esperada: código `0`, sin fallos nuevos.

La evidencia histórica roja, si se reconstruye desde `9201592` antes de las reglas, debe usar exactamente:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 4 --rojo 'cd app && npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "npx vitest run tests/reglas/ventaServidor.rules.test.js --no-file-parallelism"'
```

**Aceptación**

- Una feria marcada rechaza cualquier subconjunto de una venta nueva desde el navegador.
- Pagos, reservas, lecturas y correcciones siguen funcionando.
- No se modifican `escrituraPuesto`, `cupoIncrementado` ni reglas ajenas al contrato.

## Tarea 5: Panel y cliente callable — CONSERVADA

**Archivos ya creados o modificados; no tocarlos:**

- `app/src/lib/ventaServidor.js`
- `app/src/lib/ventaServidorCliente.js`
- `app/src/components/GestionPuestos.jsx`
- `app/firebase.json`
- `app/src/lib/firebase.js`
- `app/tests/unit/ventaServidor.test.js`
- `app/tests/unit/ventaServidorPanel.test.js`
- `app/tests/unit/cabecerasCsp.test.js`
- `app/tests/unit/appCheckEnterprise.test.js`

**Contrato**

```js
modoVenta({ ventaServidor: true }, "true") === "servidor";
modoVenta({ ventaServidor: true }, "false") === "bloqueado";
modoVenta({}, "true") === "cliente";
```

En modo servidor:

- llamar únicamente a `registrarVentaServidor`;
- usar `ventaIdDelIntento(...)` como `idempotencyKey`;
- no llamar a `registrarVentasConCupo`;
- no crear una segunda entrada `venta_registrada`.

En modo bloqueado, no escribir.

**Test TDD completo existente**

- `app/tests/unit/ventaServidor.test.js:1-78`
- `app/tests/unit/ventaServidorPanel.test.js:1-30`
- `app/tests/unit/cabecerasCsp.test.js:1-67`
- `app/tests/unit/appCheckEnterprise.test.js:1-100`

**Verificación**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 5 'cd app && npx vitest run tests/unit/ventaServidor.test.js tests/unit/ventaServidorPanel.test.js tests/unit/cabecerasCsp.test.js tests/unit/cabeceras.test.js tests/unit/integracionPr6.test.js'
```

Salida esperada: código `0`.

**Aceptación**

- Feria sin marca: comportamiento cliente existente.
- Feria marcada y bandera falsa: bloqueo sin escritura.
- Feria marcada y bandera verdadera: solo callable.
- CSP contiene exactamente `https://southamerica-west1-ferias-graneros.cloudfunctions.net`.
- No se introducen secretos ni valores de credenciales.

## Tarea 6: Despliegue preparado y cierre reproducible — CONSERVADA

**Archivos ya creados o modificados; no tocarlos:**

- `app/firebase.json`
- `app/firebase.test.json`
- `app/package.json`
- `.github/workflows/ci-cd.yml`
- `app/tests/unit/despliegueFunciones.test.js`
- `docs/venta-servidor.md`

**Configuración crítica**

- `app/firebase.json:313-330`: Functions Node 22 y predeploy exacto:

```json
"predeploy": [
  "node \"$RESOURCE_DIR/scripts/copiarCompartido.mjs\" --verificar"
]
```

- `app/package.json:11-14`: scripts `test:unit`, `test:reglas`, `test:funciones`.
- `.github/workflows/ci-cd.yml:422-439`: despliegue condicionado exactamente por:

```yaml
if: vars.DEPLOY_FUNCTIONS == 'true'
```

- El build conserva `PUBLIC_VENTAS_SERVIDOR=false` en pull requests.
- No activar Blaze, Functions ni `PUBLIC_VENTAS_SERVIDOR` en este plan.

**Test TDD completo existente**

`app/tests/unit/despliegueFunciones.test.js:1-84`, que cubre Functions, Node 22, puertos del emulador, CI, despliegue opcional, CSP y documentación.

**Verificación final exacta**

Ejecutar en este orden, conservando stdout, stderr y código de salida completos en la evidencia de verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor final 'cd app && npm run test:unit && npm run test:reglas && npm run test:funciones && node functions/scripts/copiarCompartido.mjs --verificar && npm run build'
```

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor final-status 'git status --short && git diff --stat 9201592..HEAD'
```

```bash
red-team-fuzzer .
```

```bash
universal-pattern-detector --with-semgrep .
```

No reemplazar estos comandos por `git status --porcelain`, scripts de emulador alternativos ni `|| true`.

**Salida esperada**

- Primera orden: código `0`; unitarios, reglas, Functions, copia y build verdes.
- Segunda orden: `git status --short` muestra únicamente el cambio de `app/functions/tests/integracion/registrarVenta.test.js` si aún no se creó commit; el diff relativo a `9201592` no contiene credenciales.
- `red-team-fuzzer .`: código `0`.
- `universal-pattern-detector --with-semgrep .`: código `0`.

**Aceptación**

- CI conserva sus jobs y el despliegue de Functions sigue siendo opcional.
- La copia compartida se verifica antes del deploy.
- La documentación cubre Blaze, App Check, MFA, región y rollback.
- Todas las verificaciones exactas quedan registradas con su salida completa.
- El cambio adicional de esta replanificación queda por debajo de 20 KB.

## Fuera de alcance

- No tocar `app/src/hooks/useFirestore.js`, salvo que una prueba existente falle por la regresión.
- No tocar nuevamente `app/functions/src/venta/registrarVenta.js` ni `app/functions/tests/integracion/entorno.js`.
- No modificar `app/firestore.rules` ni `app/tests/reglas/ventaServidor.rules.test.js`.
- No cambiar precios, cupos, reservas, idempotencia, MFA, App Check, CSP ni región.
- No activar `PUBLIC_VENTAS_SERVIDOR`, `DEPLOY_FUNCTIONS` ni Blaze.
- No desplegar Firebase, Functions, Hosting ni reglas.
- No modificar Laravel, Webpay, migraciones, seeders ni esquemas de producción.
- No leer ni modificar `.env`, llaves, certificados, `auth.json`, archivos SOPS ni credenciales.
- No añadir rate limiting, TTL de `operaciones_venta`, E2E de navegador ni cambios de UX.
- No corregir fallos preexistentes de la línea base.

PLAN_LISTO
