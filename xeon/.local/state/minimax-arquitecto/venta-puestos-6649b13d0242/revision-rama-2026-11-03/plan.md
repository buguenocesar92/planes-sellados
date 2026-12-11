## Diagnóstico

- `sesion` no está instalado. `git status` está limpio; rama actual `bugfix/minimax-cve-2026-10-27`.
- La corrección Unicode ya está aplicada en `app/firestore.rules:229-239`, usando `idDeGrilla()`.
- El protocolo nuevo del cupo sigue siendo vulnerable en `app/firestore.rules:205-217`: solo exige que exista la clave del puesto actual. Permite claves adicionales falsas y valores distintos de `true`.
- El cliente genera el mapa completo en `app/src/hooks/useFirestore.js:1278-1287` y registra lotes multi-puesto en `app/src/hooks/useFirestore.js:1309-1367`.
- El test existente de lotes en `app/tests/reglas/panelVentas.rules.test.js:169-187` verifica claves, pero no intenta una clave falsa ni un valor inválido.
- No existe backend de ventas versionado; el diseño documenta Firebase directo desde navegador y sin Cloud Functions en `docs/superpowers/specs/2026-10-15-rescate-venta-puestos-design.md:16`.
- La eliminación de nombres de compradores ya está aplicada en `app/src/components/GestionPuestos.jsx:147-165,1593-1605,1677-1690`, con pruebas en `app/tests/unit/historialTipos.test.js:186-221`.
- La higiene de artefactos ya está aplicada en `.gitignore:38-42`, `emuladores/.dockerignore:1-7` y `app/tests/unit/artefactosLocales.test.js:16-28`.
- `verificar.sh` ya existe completo en `verificar.sh:1-15`.
- El commit actual usa el tipo no permitido `refactor(ventas): ...`; debe quedar como `chore(ventas): ...`.

## Patrones de diseño (Refactoring Guru)

**No**. Son correcciones de reglas de seguridad, contratos de datos, PII y metadatos Git; no existe una familia de objetos o algoritmos que justifique un patrón.

## Cambios al plan

La aceptación anterior que permitía una venta multi-puesto atómica desde el navegador cambia porque es imposible verificar todas las claves dinámicas de un mapa con las reglas actuales: las reglas solo pueden comprobar la clave construida para el puesto que está siendo evaluado.

El protocolo seguro de esta primera parte será una clave `puestos` por escritura. La venta multi-puesto atómica mediante backend confiable queda explícitamente fuera de alcance.

## Tarea 1: Cerrar el mapa del cupo y limitar el cliente a una escritura por puesto

Archivos exactos a modificar:

- `app/firestore.rules`
- `app/src/hooks/useFirestore.js`
- `app/tests/reglas/panelVentas.rules.test.js`
- `app/tests/reglas/hallazgosCodex.rules.test.js`
- `app/tests/reglas/cuposCodigos.rules.test.js`
- `app/tests/reglas/inscripciones.rules.test.js`

Qué cambiar:

1. En `app/firestore.rules:205-217`, reemplazar la validación de `cupoSubeLoVendido()` por un contrato de exactamente una clave nueva:

```rules
function cupoSubeLoVendido(cupoDespues, cupoAntes, aumento, puestoId) {
  let mapaDespues = cupoDespues.get('puestos', null);
  let mapaAntes = cupoAntes.get('puestos', {});
  let cambios = mapaDespues.diff(mapaAntes);
  let ventaId = request.resource.data.venta.get('ventaId', '');
  let clave = puestoId + '_' + ventaId;

  return mapaDespues is map
    && mapaAntes is map
    && cambios.addedKeys().size() == 1
    && cambios.removedKeys().size() == 0
    && cambios.changedKeys().size() == 0
    && aumento == 1
    && ventaId is string
    && ventaId.size() >= 1
    && ventaId.size() <= 60
    && cambios.addedKeys().hasAll([clave])
    && mapaDespues.get(clave, null) == true;
}
```

No eliminar la compatibilidad legacy de `cupoSubeExacto()`: el formato sin `puestos` sigue exigiendo `aumento == 1` y `puestoId` exacto.

2. En `app/src/hooks/useFirestore.js`, exportar una constante y hacer explícito el contrato:

```js
export const MENSAJE_VENTA_MULTIPLE_CLIENTE =
  "Por seguridad, una venta nueva solo puede registrar un puesto por escritura.";
```

Antes de iniciar `runTransaction()` en `registrarVentasConCupo()`:

```js
if (lista.length !== 1) {
  throw new Error(MENSAJE_VENTA_MULTIPLE_CLIENTE);
}
```

En `estadoCupoDelDia()`, conservar el mapa previo, agregar solo `${puesto.id}_${ventaId}` con valor `true` y exigir que `lista` tenga exactamente un elemento. No generar otro `ventaId`.

3. En `panelVentas.rules.test.js`, cambiar el test multi-puesto existente para ejecutar tres ventas unitarias consecutivas y conservar la comprobación de `vendidos === 3` y de las tres claves.

Añadir este test completo:

```js
it.skipIf(sinJornadaPosible)(
  "rechaza desde el cliente una venta de varios puestos sin escribir nada",
  async () => {
    await expect(
      registrarVentasConCupo(
        FERIA,
        [puesto("molino_7", 7), puesto("molino_8", 8)],
        venta(),
      ),
    ).rejects.toThrow(MENSAJE_VENTA_MULTIPLE_CLIENTE);

    const cupo = await getDoc(
      doc(db, "ferias", FERIA, "cupos_diarios", fechaCupo()),
    );
    expect(cupo.exists()).toBe(false);
  },
);
```

Añadir también estos ataques directos contra las reglas:

```js
it.skipIf(sinJornadaPosible)(
  "rechaza una clave de cupo que no corresponde al puesto vendido",
  async () => {
    const lote = writeBatch(db);
    lote.set(doc(db, "ferias", FERIA, "puestos", "molino_7"), {
      numero: 7,
      sector: "Sector Molino",
      estado: "vendido",
      venta: {
        nombrePersona: "Ana",
        cupoFecha: fechaCupo(),
        vendedorUid: UID_OPERADOR,
        ventaId: "ventaAtaque01",
      },
    });
    lote.set(doc(db, "ferias", FERIA, "cupos_diarios", fechaCupo()), {
      vendidos: 2,
      actualizado: serverTimestamp(),
      puestoId: "molino_7",
      puestos: {
        "molino_7_ventaAtaque01": true,
        "fantasma_ventaAtaque01": true,
      },
    });

    await expect(lote.commit()).rejects.toMatchObject({
      code: "permission-denied",
    });
  },
);

it.skipIf(sinJornadaPosible)(
  "rechaza una clave nueva cuyo valor no es true",
  async () => {
    const lote = writeBatch(db);
    lote.set(doc(db, "ferias", FERIA, "puestos", "molino_7"), {
      numero: 7,
      sector: "Sector Molino",
      estado: "vendido",
      venta: {
        nombrePersona: "Ana",
        cupoFecha: fechaCupo(),
        vendedorUid: UID_OPERADOR,
        ventaId: "ventaAtaque02",
      },
    });
    lote.set(doc(db, "ferias", FERIA, "cupos_diarios", fechaCupo()), {
      vendidos: 1,
      actualizado: serverTimestamp(),
      puestoId: "molino_7",
      puestos: {
        "molino_7_ventaAtaque02": false,
      },
    });

    await expect(lote.commit()).rejects.toMatchObject({
      code: "permission-denied",
    });
  },
);
```

4. En `hallazgosCodex.rules.test.js`, conservar la prueba de que `artesanía_1` y `ñuñoa_2` se venden individualmente. Cambiar la expectativa del lote de dos puestos a `assertFails()`, porque el protocolo seguro ya no permite dos claves en una escritura.

5. En `cuposCodigos.rules.test.js` e `inscripciones.rules.test.js`, eliminar los casos que esperan que un único documento de cupo acepte 10 claves nuevas. Sustituirlos por escrituras unitarias consecutivas, cada una con incremento `+1` y una sola clave.

Comando exacto:

```bash
cd app && npx --yes firebase-tools@15.34.0 emulators:exec \
  --config firebase.test.json --only firestore --project demo-venta-puestos \
  "npx vitest run tests/reglas/hallazgosCodex.rules.test.js tests/reglas/panelVentas.rules.test.js tests/reglas/cuposCodigos.rules.test.js tests/reglas/inscripciones.rules.test.js --no-file-parallelism"
```

Salida esperada: código `0`; todos los archivos aparecen como `passed`; fallan los ataques de clave extra, valor falso y lote multi-clave con `permission-denied`.

Criterios de aceptación:

- Una venta unitaria con `artesanía_1` o `ñuñoa_2` pasa.
- Una escritura con dos claves nuevas, aunque ambas parezcan válidas, es rechazada.
- Una clave nueva con valor distinto de `true` es rechazada.
- El cliente no inicia transacción para una lista de más de un puesto.
- Cada venta unitaria incrementa `vendidos` exactamente en `1`.
- No se modifican `idDeGrilla()`, `respaldoCalza()` ni `origenBienFormado()`.
- No se leen ni introducen credenciales.

## Tarea 2: Conservar la minimización de PII en la bitácora

Estado: ya cumplida. No modificar archivos.

Archivos existentes que deben permanecer sin cambios:

- `app/src/components/GestionPuestos.jsx`
- `app/tests/unit/historialTipos.test.js`

La prueba completa existente debe seguir siendo equivalente a:

```js
describe("GestionPuestos: la bitácora no nombra al comprador", () => {
  const puestos = [
    { id: "artesanía_1", venta: { nombrePersona: "Ana Compradora" } },
    { id: "ñuñoa_2", venta: { nombrePersona: "Ana Compradora" } },
  ];

  it("la venta registrada usa IDs y no el nombre", () => {
    const descripcion = descripcionVentaRegistrada(puestos);

    expect(descripcion).toBe(
      "Venta de 2 puestos (artesanía_1, ñuñoa_2)",
    );
    expect(descripcion).not.toContain("Ana Compradora");
  });

  it("la cancelación conserva solo la traza del autorizador", () => {
    const descripcion = descripcionVentaCancelada(puestos, {
      nombre: "Autorizador",
      email: "autorizador@prueba.invalid",
    });

    expect(descripcion).toBe(
      "Venta cancelada: puestos (artesanía_1, ñuñoa_2). " +
        "Autorizado por: Autorizador (autorizador@prueba.invalid)",
    );
    expect(descripcion).not.toContain("Ana Compradora");
  });
});
```

Comando exacto:

```bash
cd app && npx vitest run tests/unit/historialTipos.test.js
```

Salida esperada: código `0`, archivo `passed`.

Criterios de aceptación:

- Ninguna descripción `venta_registrada` o `venta_cancelada` contiene `nombrePersona`.
- Los IDs de puestos permanecen en la descripción.
- El autorizador continúa como traza de autorización.

## Tarea 3: Conservar la exclusión de artefactos locales

Estado: ya cumplida. No modificar archivos.

Archivos existentes:

- `.gitignore`
- `emuladores/.dockerignore`
- `app/tests/unit/artefactosLocales.test.js`

La prueba completa existente debe permanecer equivalente a:

```js
describe("artefactos locales", () => {
  it("ignora worktrees, reportes y .superpowers en Git", () => {
    expect(gitignore).toContain(".worktrees/");
    expect(gitignore).toContain("**/reporte.md");
    expect(gitignore).toContain(".superpowers/");
  });

  it("excluye artefactos del contexto Docker", () => {
    expect(dockerignore).toContain("**/reporte.md");
    expect(dockerignore).toContain("**/.superpowers/");
    expect(dockerfile).not.toMatch(/^\s*COPY\s+\.\s+/m);
  });
});
```

Comando exacto:

```bash
cd app && npx vitest run tests/unit/artefactosLocales.test.js
git -C .. check-ignore -q --no-index .worktrees/ reporte.md .superpowers/verificacion.txt
```

Salida esperada: ambos comandos terminan con código `0`; el segundo no imprime nada.

Criterios de aceptación:

- No se borra ningún worktree.
- No se modifica ningún plan o informe de otra sesión.
- No se añade `COPY .` al Dockerfile.

## Tarea 4: Conservar la verificación del repositorio

Estado: ya cumplida. No crear otro script.

Archivo existente:

- `verificar.sh`

Debe conservar exactamente estas operaciones:

```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)"

printf '%s\n' "== tests completos =="
(
  cd "$ROOT/app"
  npm test
)

printf '%s\n' "== diff check =="
git -C "$ROOT" diff --check

printf '%s\n' "VERIFICACION_OK"
```

Comando exacto:

```bash
./verificar.sh
```

Salida esperada: código `0`, suite completa en `passed`, `git diff --check` sin salida y última línea `VERIFICACION_OK`.

Criterios de aceptación:

- No lee ni imprime secretos.
- No hace commit, push, merge, PR ni despliegue.
- No añade dependencias PHP ni Composer.

## Tarea 5: Corregir el tipo del commit actual

Archivos exactos: ninguno; solo metadatos de Git.

Ejecutar únicamente sobre el commit actual `cc9d625`, sin cambiar archivos ni hacer push:

```bash
git commit --amend -m "chore(ventas): lee el cupo del dia una sola vez en la transaccion"
```

Verificación exacta:

```bash
test "$(git show -s --format=%s HEAD)" = \
  "chore(ventas): lee el cupo del dia una sola vez en la transaccion"
```

Salida esperada: ninguna y código `0`.

Criterios de aceptación:

- El asunto no empieza por `refactor:`.
- Usa un tipo permitido por `AGENTS.md`.
- No se hace push ni se reescribe ningún commit ajeno.

## Fuera de alcance

- Crear un backend nuevo, Cloud Function o API de ventas.
- Restaurar la venta multi-puesto atómica desde navegador.
- Cambiar configuraciones de Coolify, Firebase Hosting o Docker.
- Modificar archivos `.env`, certificados, llaves, `auth.json`, archivos SOPS o credenciales.
- Modificar otros worktrees.
- Cambiar `idDeGrilla()`, reglas de fichas, reservas o autorizaciones no relacionadas.
- Borrar, revertir o guardar en stash cambios ajenos.
- Hacer push, PR, merge o despliegue.

PLAN_LISTO
## Diagnóstico

- `sesion` no está instalado. `git status` está limpio; rama actual `bugfix/minimax-cve-2026-10-27`.
- La corrección Unicode ya está aplicada en `app/firestore.rules:229-239`, usando `idDeGrilla()`.
- El protocolo nuevo del cupo sigue siendo vulnerable en `app/firestore.rules:205-217`: solo exige que exista la clave del puesto actual. Permite claves adicionales falsas y valores distintos de `true`.
- El cliente genera el mapa completo en `app/src/hooks/useFirestore.js:1278-1287` y registra lotes multi-puesto en `app/src/hooks/useFirestore.js:1309-1367`.
- El test existente de lotes en `app/tests/reglas/panelVentas.rules.test.js:169-187` verifica claves, pero no intenta una clave falsa ni un valor inválido.
- No existe backend de ventas versionado; el diseño documenta Firebase directo desde navegador y sin Cloud Functions en `docs/superpowers/specs/2026-10-15-rescate-venta-puestos-design.md:16`.
- La eliminación de nombres de compradores ya está aplicada en `app/src/components/GestionPuestos.jsx:147-165,1593-1605,1677-1690`, con pruebas en `app/tests/unit/historialTipos.test.js:186-221`.
- La higiene de artefactos ya está aplicada en `.gitignore:38-42`, `emuladores/.dockerignore:1-7` y `app/tests/unit/artefactosLocales.test.js:16-28`.
- `verificar.sh` ya existe completo en `verificar.sh:1-15`.
- El commit actual usa el tipo no permitido `refactor(ventas): ...`; debe quedar como `chore(ventas): ...`.

## Patrones de diseño (Refactoring Guru)

**No**. Son correcciones de reglas de seguridad, contratos de datos, PII y metadatos Git; no existe una familia de objetos o algoritmos que justifique un patrón.

## Cambios al plan

La aceptación anterior que permitía una venta multi-puesto atómica desde el navegador cambia porque es imposible verificar todas las claves dinámicas de un mapa con las reglas actuales: las reglas solo pueden comprobar la clave construida para el puesto que está siendo evaluado.

El protocolo seguro de esta primera parte será una clave `puestos` por escritura. La venta multi-puesto atómica mediante backend confiable queda explícitamente fuera de alcance.

## Tarea 1: Cerrar el mapa del cupo y limitar el cliente a una escritura por puesto

Archivos exactos a modificar:

- `app/firestore.rules`
- `app/src/hooks/useFirestore.js`
- `app/tests/reglas/panelVentas.rules.test.js`
- `app/tests/reglas/hallazgosCodex.rules.test.js`
- `app/tests/reglas/cuposCodigos.rules.test.js`
- `app/tests/reglas/inscripciones.rules.test.js`

Qué cambiar:

1. En `app/firestore.rules:205-217`, reemplazar la validación de `cupoSubeLoVendido()` por un contrato de exactamente una clave nueva:

```rules
function cupoSubeLoVendido(cupoDespues, cupoAntes, aumento, puestoId) {
  let mapaDespues = cupoDespues.get('puestos', null);
  let mapaAntes = cupoAntes.get('puestos', {});
  let cambios = mapaDespues.diff(mapaAntes);
  let ventaId = request.resource.data.venta.get('ventaId', '');
  let clave = puestoId + '_' + ventaId;

  return mapaDespues is map
    && mapaAntes is map
    && cambios.addedKeys().size() == 1
    && cambios.removedKeys().size() == 0
    && cambios.changedKeys().size() == 0
    && aumento == 1
    && ventaId is string
    && ventaId.size() >= 1
    && ventaId.size() <= 60
    && cambios.addedKeys().hasAll([clave])
    && mapaDespues.get(clave, null) == true;
}
```

No eliminar la compatibilidad legacy de `cupoSubeExacto()`: el formato sin `puestos` sigue exigiendo `aumento == 1` y `puestoId` exacto.

2. En `app/src/hooks/useFirestore.js`, exportar una constante y hacer explícito el contrato:

```js
export const MENSAJE_VENTA_MULTIPLE_CLIENTE =
  "Por seguridad, una venta nueva solo puede registrar un puesto por escritura.";
```

Antes de iniciar `runTransaction()` en `registrarVentasConCupo()`:

```js
if (lista.length !== 1) {
  throw new Error(MENSAJE_VENTA_MULTIPLE_CLIENTE);
}
```

En `estadoCupoDelDia()`, conservar el mapa previo, agregar solo `${puesto.id}_${ventaId}` con valor `true` y exigir que `lista` tenga exactamente un elemento. No generar otro `ventaId`.

3. En `panelVentas.rules.test.js`, cambiar el test multi-puesto existente para ejecutar tres ventas unitarias consecutivas y conservar la comprobación de `vendidos === 3` y de las tres claves.

Añadir este test completo:

```js
it.skipIf(sinJornadaPosible)(
  "rechaza desde el cliente una venta de varios puestos sin escribir nada",
  async () => {
    await expect(
      registrarVentasConCupo(
        FERIA,
        [puesto("molino_7", 7), puesto("molino_8", 8)],
        venta(),
      ),
    ).rejects.toThrow(MENSAJE_VENTA_MULTIPLE_CLIENTE);

    const cupo = await getDoc(
      doc(db, "ferias", FERIA, "cupos_diarios", fechaCupo()),
    );
    expect(cupo.exists()).toBe(false);
  },
);
```

Añadir también estos ataques directos contra las reglas:

```js
it.skipIf(sinJornadaPosible)(
  "rechaza una clave de cupo que no corresponde al puesto vendido",
  async () => {
    const lote = writeBatch(db);
    lote.set(doc(db, "ferias", FERIA, "puestos", "molino_7"), {
      numero: 7,
      sector: "Sector Molino",
      estado: "vendido",
      venta: {
        nombrePersona: "Ana",
        cupoFecha: fechaCupo(),
        vendedorUid: UID_OPERADOR,
        ventaId: "ventaAtaque01",
      },
    });
    lote.set(doc(db, "ferias", FERIA, "cupos_diarios", fechaCupo()), {
      vendidos: 2,
      actualizado: serverTimestamp(),
      puestoId: "molino_7",
      puestos: {
        "molino_7_ventaAtaque01": true,
        "fantasma_ventaAtaque01": true,
      },
    });

    await expect(lote.commit()).rejects.toMatchObject({
      code: "permission-denied",
    });
  },
);

it.skipIf(sinJornadaPosible)(
  "rechaza una clave nueva cuyo valor no es true",
  async () => {
    const lote = writeBatch(db);
    lote.set(doc(db, "ferias", FERIA, "puestos", "molino_7"), {
      numero: 7,
      sector: "Sector Molino",
      estado: "vendido",
      venta: {
        nombrePersona: "Ana",
        cupoFecha: fechaCupo(),
        vendedorUid: UID_OPERADOR,
        ventaId: "ventaAtaque02",
      },
    });
    lote.set(doc(db, "ferias", FERIA, "cupos_diarios", fechaCupo()), {
      vendidos: 1,
      actualizado: serverTimestamp(),
      puestoId: "molino_7",
      puestos: {
        "molino_7_ventaAtaque02": false,
      },
    });

    await expect(lote.commit()).rejects.toMatchObject({
      code: "permission-denied",
    });
  },
);
```

4. En `hallazgosCodex.rules.test.js`, conservar la prueba de que `artesanía_1` y `ñuñoa_2` se venden individualmente. Cambiar la expectativa del lote de dos puestos a `assertFails()`, porque el protocolo seguro ya no permite dos claves en una escritura.

5. En `cuposCodigos.rules.test.js` e `inscripciones.rules.test.js`, eliminar los casos que esperan que un único documento de cupo acepte 10 claves nuevas. Sustituirlos por escrituras unitarias consecutivas, cada una con incremento `+1` y una sola clave.

Comando exacto:

```bash
cd app && npx --yes firebase-tools@15.34.0 emulators:exec \
  --config firebase.test.json --only firestore --project demo-venta-puestos \
  "npx vitest run tests/reglas/hallazgosCodex.rules.test.js tests/reglas/panelVentas.rules.test.js tests/reglas/cuposCodigos.rules.test.js tests/reglas/inscripciones.rules.test.js --no-file-parallelism"
```

Salida esperada: código `0`; todos los archivos aparecen como `passed`; fallan los ataques de clave extra, valor falso y lote multi-clave con `permission-denied`.

Criterios de aceptación:

- Una venta unitaria con `artesanía_1` o `ñuñoa_2` pasa.
- Una escritura con dos claves nuevas, aunque ambas parezcan válidas, es rechazada.
- Una clave nueva con valor distinto de `true` es rechazada.
- El cliente no inicia transacción para una lista de más de un puesto.
- Cada venta unitaria incrementa `vendidos` exactamente en `1`.
- No se modifican `idDeGrilla()`, `respaldoCalza()` ni `origenBienFormado()`.
- No se leen ni introducen credenciales.

## Tarea 2: Conservar la minimización de PII en la bitácora

Estado: ya cumplida. No modificar archivos.

Archivos existentes que deben permanecer sin cambios:

- `app/src/components/GestionPuestos.jsx`
- `app/tests/unit/historialTipos.test.js`

La prueba completa existente debe seguir siendo equivalente a:

```js
describe("GestionPuestos: la bitácora no nombra al comprador", () => {
  const puestos = [
    { id: "artesanía_1", venta: { nombrePersona: "Ana Compradora" } },
    { id: "ñuñoa_2", venta: { nombrePersona: "Ana Compradora" } },
  ];

  it("la venta registrada usa IDs y no el nombre", () => {
    const descripcion = descripcionVentaRegistrada(puestos);

    expect(descripcion).toBe(
      "Venta de 2 puestos (artesanía_1, ñuñoa_2)",
    );
    expect(descripcion).not.toContain("Ana Compradora");
  });

  it("la cancelación conserva solo la traza del autorizador", () => {
    const descripcion = descripcionVentaCancelada(puestos, {
      nombre: "Autorizador",
      email: "autorizador@prueba.invalid",
    });

    expect(descripcion).toBe(
      "Venta cancelada: puestos (artesanía_1, ñuñoa_2). " +
        "Autorizado por: Autorizador (autorizador@prueba.invalid)",
    );
    expect(descripcion).not.toContain("Ana Compradora");
  });
});
```

Comando exacto:

```bash
cd app && npx vitest run tests/unit/historialTipos.test.js
```

Salida esperada: código `0`, archivo `passed`.

Criterios de aceptación:

- Ninguna descripción `venta_registrada` o `venta_cancelada` contiene `nombrePersona`.
- Los IDs de puestos permanecen en la descripción.
- El autorizador continúa como traza de autorización.

## Tarea 3: Conservar la exclusión de artefactos locales

Estado: ya cumplida. No modificar archivos.

Archivos existentes:

- `.gitignore`
- `emuladores/.dockerignore`
- `app/tests/unit/artefactosLocales.test.js`

La prueba completa existente debe permanecer equivalente a:

```js
describe("artefactos locales", () => {
  it("ignora worktrees, reportes y .superpowers en Git", () => {
    expect(gitignore).toContain(".worktrees/");
    expect(gitignore).toContain("**/reporte.md");
    expect(gitignore).toContain(".superpowers/");
  });

  it("excluye artefactos del contexto Docker", () => {
    expect(dockerignore).toContain("**/reporte.md");
    expect(dockerignore).toContain("**/.superpowers/");
    expect(dockerfile).not.toMatch(/^\s*COPY\s+\.\s+/m);
  });
});
```

Comando exacto:

```bash
cd app && npx vitest run tests/unit/artefactosLocales.test.js
git -C .. check-ignore -q --no-index .worktrees/ reporte.md .superpowers/verificacion.txt
```

Salida esperada: ambos comandos terminan con código `0`; el segundo no imprime nada.

Criterios de aceptación:

- No se borra ningún worktree.
- No se modifica ningún plan o informe de otra sesión.
- No se añade `COPY .` al Dockerfile.

## Tarea 4: Conservar la verificación del repositorio

Estado: ya cumplida. No crear otro script.

Archivo existente:

- `verificar.sh`

Debe conservar exactamente estas operaciones:

```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)"

printf '%s\n' "== tests completos =="
(
  cd "$ROOT/app"
  npm test
)

printf '%s\n' "== diff check =="
git -C "$ROOT" diff --check

printf '%s\n' "VERIFICACION_OK"
```

Comando exacto:

```bash
./verificar.sh
```

Salida esperada: código `0`, suite completa en `passed`, `git diff --check` sin salida y última línea `VERIFICACION_OK`.

Criterios de aceptación:

- No lee ni imprime secretos.
- No hace commit, push, merge, PR ni despliegue.
- No añade dependencias PHP ni Composer.

## Tarea 5: Corregir el tipo del commit actual

Archivos exactos: ninguno; solo metadatos de Git.

Ejecutar únicamente sobre el commit actual `cc9d625`, sin cambiar archivos ni hacer push:

```bash
git commit --amend -m "chore(ventas): lee el cupo del dia una sola vez en la transaccion"
```

Verificación exacta:

```bash
test "$(git show -s --format=%s HEAD)" = \
  "chore(ventas): lee el cupo del dia una sola vez en la transaccion"
```

Salida esperada: ninguna y código `0`.

Criterios de aceptación:

- El asunto no empieza por `refactor:`.
- Usa un tipo permitido por `AGENTS.md`.
- No se hace push ni se reescribe ningún commit ajeno.

## Fuera de alcance

- Crear un backend nuevo, Cloud Function o API de ventas.
- Restaurar la venta multi-puesto atómica desde navegador.
- Cambiar configuraciones de Coolify, Firebase Hosting o Docker.
- Modificar archivos `.env`, certificados, llaves, `auth.json`, archivos SOPS o credenciales.
- Modificar otros worktrees.
- Cambiar `idDeGrilla()`, reglas de fichas, reservas o autorizaciones no relacionadas.
- Borrar, revertir o guardar en stash cambios ajenos.
- Hacer push, PR, merge o despliegue.

PLAN_LISTO
