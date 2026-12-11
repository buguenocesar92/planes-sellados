# Auditoría de seguridad: funciones callable y reglas de Firestore de la etapa 2 de ferias (Graneros)

**Resumen (altos y medios).** No encontré nada crítico ni alto. Hay tres hallazgos medios:

1. **M-1.** Cinco de las seis ramas desactivan App Check y abren CORS a cualquier origen solo con `FUNCTIONS_EMULATOR=true`. Firebase no reserva esa variable. Solo la rama de venta tiene la guardia doble. Al fusionar, la versión débil puede quedarse.
2. **M-2.** Las ramas de sectores y plantillas dejan que el navegador escriba en la bitácora sus tipos `sectores_actualizados` y `plantilla_guardada`, que debería escribir solo la función. Además, cualquier operador puede poner `operacion: "venta_servidor"`. Así no se distingue una entrada real de la función de una escrita por el cliente.
3. **M-3** (ya existía, sigue abierto hasta encender el interruptor). La regla de `usuarios` deja que cualquier admin cambie `feriasAsignadas` de cualquier usuario, de cualquier municipio. La función nueva lo corrige, pero el interruptor `usuariosServidor` parte apagado.

## Alcance

- Revisé por lectura los diffs `12d0984..HEAD` de cinco ramas (permisos, equivalencias, sectores, plantillas, reportes) y `9201592..HEAD` de la rama de venta. Solo miré `app/functions/**`, `app/firestore.rules` y `app/firebase.json`. No revisé el frontend.
- **Lo que verifiqué ejecutando:** probé con Node, con datos ficticios, los núcleos puros de las funciones (el código sin Firebase). El script quedó en `/tmp/claude-1000/-home-cesar-Dev/bd58fdb8-ea63-44b7-96c5-5141008d42a9/scratchpad/probe.mjs`. Confirmé M-1 contra `firebase-tools/lib/functions/env.js`, donde `FUNCTIONS_EMULATOR` no está entre las claves reservadas.
- **Lo que no ejecuté:** no corrí las reglas en el emulador. M-2 y M-3 salen de leer las reglas, y los tests que propongo son los que lo confirmarían.

## Tabla resumen

| ID | Severidad | Qué | Dónde |
|---|---|---|---|
| M-1 | media | La guardia del emulador es débil en 5 ramas: App Check se apaga y CORS acepta `*` si alguien fija `FUNCTIONS_EMULATOR=true` | `index.js` de permisos:32, equivalencias:36, sectores:31, plantillas:39, reportes:31 |
| M-2 | media | El cliente puede falsificar tipos de bitácora que solo escribe la función, y la marca `operacion` | rules sectores:1513 · plantillas:1495, 1565, 1580, 1589 |
| M-3 | media (ya existía) | Un admin cambia `feriasAsignadas` de cualquier usuario mientras el interruptor esté apagado | rules permisos:981, 990 |
| B-1 | baja | `asignarFeria` cruza municipios cuando la feria no tiene municipio (**verificado**) | `usuarios/nucleo.js:110-119` |
| B-2 | baja | Reportes: el alcalde no necesita segundo factor y `reporteVentas` no tiene límite de frecuencia; cada consulta lee todos los compradores | `reportes/nucleo.js:265-269`, `reportes.js:34-48, 55-97` |
| B-3 | baja | `exportar_contacto` no existe en la lista de permisos válidos; cada función lee los permisos crudos a su manera (**verificado**) | `compartido/permisos.js:18-27`, `reporteExportacion.js:102-113` |
| B-4 | baja | El RUT «parcial» muestra 5 de 8 dígitos más el verificador (**verificado**) | `compartido/inscritos.js:291-298` |
| B-5 | baja | Permisos y plantillas guardan su idempotencia en la misma colección `operaciones_admin` con el mismo id | `usuarios/nucleo.js:150`, `plantillas/nucleo.js` (reexporta `idOperacion` de venta) |

---

## M-1: App Check y CORS dependen de una sola variable de entorno no reservada

- **Cómo se explota.** Alguien con acceso al despliegue deja `FUNCTIONS_EMULATOR=true` en el entorno de la función, por ejemplo copiando `.env.local` a `.env`, o con `gcloud run services update --set-env-vars`. Desde ese momento:
  - `enforceAppCheck` vale `false`;
  - `exigirAppCheck` también vale `false`;
  - `cors` vale `true`, es decir, cualquier origen.

  Con eso, alguien con un token robado de admin o vendedor puede llamar a las funciones desde cualquier script o sitio. El segundo factor sigue exigido, porque es un parámetro aparte.
- **Dónde.** Las cinco ramas usan `const enEmulador = process.env.FUNCTIONS_EMULATOR === "true";` en:
  - `/home/cesar/Dev/muni/.worktrees/vp-permisos-20261106/app/functions/src/index.js:32`
  - `/home/cesar/Dev/muni/.worktrees/vp-equivalencias-20261106/app/functions/src/index.js:36`
  - `/home/cesar/Dev/muni/.worktrees/vp-sectores-20261106/app/functions/src/index.js:31`
  - `/home/cesar/Dev/muni/.worktrees/vp-plantillas-20261106/app/functions/src/index.js:39`
  - `/home/cesar/Dev/muni/.worktrees/vp-reportes-20261106/app/functions/src/index.js:31`

  La rama de venta ya lo resolvió en `/home/cesar/Dev/muni/.worktrees/vp-venta-servidor-20261106/app/functions/src/config.js:10-12`: `appCheckDesactivado()` exige además `FIREBASE_EMULATOR_HUB`, y el prefijo `FIREBASE_` sí está reservado.
- **Severidad media, no alta.** Hace falta un error de configuración de alguien con permiso de despliegue. Pero es una regresión frente a una guardia ya aprobada, y el `index.js` va a chocar en las seis fusiones: quien resuelva los conflictos puede quedarse con la versión débil.
- **Test que lo demuestra.** Es vitest, el framework del repo; Pest no aplica a este backend en Node.
  ```js
  // tests/unit/guardiaEmulador.test.js
  import { readFileSync } from "node:fs";
  it("index.js no decide App Check solo con FUNCTIONS_EMULATOR", () => {
    const src = readFileSync(new URL("../../src/index.js", import.meta.url), "utf8");
    expect(src).not.toMatch(/process\.env\.FUNCTIONS_EMULATOR\s*===\s*"true"/);
    expect(src).toMatch(/appCheckDesactivado\(\)/);
  });
  ```
- **Contagio.** El mismo patrón aparece en dos worktrees que no entraban en este encargo: `vp-bitacora-20261106/app/functions/src/index.js` y `vp-supabase/app/functions/src/index.js`. `vp-integracion-front-20261106` ya usa la guardia doble.
- **Corrección propuesta.** Tras fusionar, que todos los `index.js` importen `appCheckDesactivado` desde `config.js`, y añadir el test anterior. Conviene además activar `consumeAppCheckToken` en las funciones de administración y de exportación, para que un token de App Check no se pueda reutilizar.

## M-2: la bitácora acepta del navegador eventos que solo debería escribir la función

- **Cómo se explota.** Un vendedor activo hace `addDoc(historial, {...})` con su propio correo y uid, con `tipo: "sectores_actualizados"` o `"plantilla_guardada"`, y con `detalles.operacion: "venta_servidor"` o `"funcion_admin"`. Las reglas lo aceptan. El resultado son entradas que imitan las de la función: «Sectores de la feria actualizados (versión 7)», o una venta registrada por el servidor que nunca ocurrió. No hay límite de frecuencia, así que también puede llenar la bitácora. El autor queda registrado con su identidad real, pero el contenido es falso y nada lo distingue de una entrada auténtica.
- **Dónde.**
  - `/home/cesar/Dev/muni/.worktrees/vp-sectores-20261106/app/firestore.rules:1513` agrega `'sectores_actualizados'` a `tipoHistorialValido`.
  - `/home/cesar/Dev/muni/.worktrees/vp-plantillas-20261106/app/firestore.rules:1495` agrega `'plantilla_guardada'`; las líneas 1565 y 1580 agregan `plantillaId`.
  - En la línea 1589 de esa misma rama, `operacion` se acepta como cualquier texto.

  La rama de reportes lo hizo bien: dejó `reporte_exportado` fuera del catálogo y lo prueba en `tests/reglas/reportesExportacion.rules.test.js`.
- **Severidad media.** No se puede suplantar a otra persona, pero falla el requisito de una auditoría que el cliente no pueda falsificar. Además, la trazabilidad que exige la Ley 21.719 depende de esta bitácora.
- **Test que lo demuestra** (reglas, emulador):
  ```js
  it("ningún rol escribe tipos que solo escribe la función ni la marca venta_servidor", async () => {
    for (const uid of ["dev", "admin", "vend"]) {
      for (const tipo of ["sectores_actualizados", "plantilla_guardada"]) {
        await assertFails(addDoc(collection(e.db(uid), "historial"), registro(uid, tipo)));
      }
      await assertFails(addDoc(collection(e.db(uid), "historial"),
        { ...registro(uid, "venta_registrada"), detalles: { operacion: "venta_servidor" } }));
    }
  });
  ```
- **Contagio.** El catálogo es el mismo en todas las ramas `vp-*`. Solo estas dos le agregan tipos que debería escribir únicamente la función.
- **Corrección propuesta.**
  - Sacar esos dos tipos y `plantillaId` del catálogo que acepta el cliente; la función usa Admin SDK y no pasa por las reglas.
  - Que la regla rechace `detalles.operacion` en una lista cerrada de valores reservados al servidor (`venta_servidor`, `funcion_admin`, `feria_desde_plantilla`, `feria_duplicada`, `reporte_exportado`).
  - Mejor aún: marcar el origen en un campo que las reglas prohíban al cliente, por ejemplo `origen: "funcion"`.

## M-3: un admin puede cambiar `feriasAsignadas` de cualquier usuario (ya existía; sigue abierto hasta encender el interruptor)

- **Cómo se explota.** Un admin del municipio A, sin ningún permiso granular, hace `updateDoc(usuarios/<uid de un vendedor de B o de un devs>, { feriasAsignadas: ["feria-de-B"] })`. La regla solo pide rol admin y que no cambie otra cosa: no revisa municipio, rol del destino, existencia de la feria ni permiso `gestion_ferias`. El efecto es dar acceso de venta en ferias ajenas, o quitarlo como sabotaje. La función `asignarFeria` sí lo valida, pero el navegador sigue pudiendo escribir mientras `configuracion/funciones.usuariosServidor` no esté en `true`, y el valor por defecto es `false`.
- **Dónde.** `/home/cesar/Dev/muni/.worktrees/vp-permisos-20261106/app/firestore.rules:990`, con el interruptor en las líneas 979-982.
- **Severidad media.** Abre una escalada lateral entre municipios. Cerrarla depende de un paso manual posterior al despliegue.
- **Test que lo demuestra:**
  ```js
  it("admin sin gestion_ferias no asigna ferias a un vendedor de otro municipio", async () => {
    await e.sembrar({ "usuarios/adminA": { rol: "admin", municipioId: "A", permisos: [] },
                      "usuarios/vendB": { rol: "vendedor", municipioId: "B", feriasAsignadas: [] } });
    await assertFails(updateDoc(doc(e.db("adminA"), "usuarios", "vendB"), { feriasAsignadas: ["fB"] }));
  });
  ```
  Hoy este test fallaría, es decir, la escritura pasa.
- **Contagio.** Solo en esta app. La regla viene de la base `12d0984` y está en todas las ramas.
- **Corrección propuesta.** Incluir el encendido de `usuariosServidor` en la lista de pasos de la publicación de la etapa 2. Mientras tanto, endurecer la regla de admin: mismo municipio que el destino, destino con rol `vendedor` y permiso `gestion_ferias`.

## B-1: `asignarFeria` cruza municipios cuando la feria no tiene municipio (verificado)

- **Cómo se explota.** Un admin de A con `gestion_ferias` llama `asignarFeria` sobre un vendedor de B y una feria sin `municipioId`. `autorizar()` lo deja pasar porque la feria no tiene municipio, y la comprobación del municipio del destino se salta por el mismo motivo. El script de prueba devolvió «PERMITIDO».
- **Dónde.** `/home/cesar/Dev/muni/.worktrees/vp-permisos-20261106/app/functions/src/usuarios/nucleo.js:110-119`.
- **Severidad baja.** Solo afecta a ferias sin municipio, y hoy Graneros opera prácticamente como un solo municipio.
- **Test:**
  ```js
  expect(() => autorizarAdmin({ actor: { rol: "admin", permisos: ["gestion_ferias"], municipioId: "A" }, actorUid: "a",
    solicitud: { accion: "asignarFeria", uid: "v", feriaId: "f", asignar: true },
    objetivo: { rol: "vendedor", municipioId: "B" }, feria: {} })).toThrow(ErrorAdmin);
  ```
- **Contagio.** Solo aquí.
- **Corrección propuesta.** Exigir siempre que el municipio del destino coincida con el de quien llama, salvo que quien llama sea devs.

## B-2: en reportes, el alcalde no pide segundo factor, la consulta no tiene límite y se leen todos los compradores

- **Cómo se explota.** Con la contraseña robada de un alcalde, sin segundo factor, se consultan agregados y nombres de vendedores de cualquier feria del municipio, y se exporta el resumen. Por otro lado, `reporteVentas` no tiene control de frecuencia. Cada llamada lee completas `puestos`, `puestos_extra`, `ventas_anuladas` y `compradores` (con datos personales) aunque solo devuelva agregados. Eso sirve para generar costo en Blaze y no cumple el principio de minimización.
- **Dónde.**
  - `/home/cesar/Dev/muni/.worktrees/vp-reportes-20261106/app/functions/src/reportes/nucleo.js:265-269`
  - `/home/cesar/Dev/muni/.worktrees/vp-reportes-20261106/app/functions/src/reportes/reportes.js:34-48` y `55-97`
- **Severidad baja.** No sale ningún dato del vecino. La exención del alcalde es una decisión documentada.
- **Test:** con `perfil.rol === "alcalde"` y `segundoFactor: false`, que `verificarMfa(..., true)` lance error, si se decide quitar la exención. Y que 6 llamadas seguidas a `reporteVentas` del mismo uid devuelvan `frecuencia`.
- **Contagio.** Solo aquí.
- **Corrección propuesta.**
  - Aplicar `evaluarFrecuencia` también a la consulta.
  - Leer `compradores` solo cuando `tipo === "detalle"`; el resumen no los necesita.
  - Decidir si se exige segundo factor al alcalde, o al menos App Check estricto con `consumeAppCheckToken`.

## B-3: `exportar_contacto` no existe en la lista de permisos válidos (verificado)

- **Qué pasa.** `validarPermisos(["ventas", "exportar_contacto"])` devuelve «Permiso desconocido».
  - Después de fusionar, `adminGuardarUsuario` no puede otorgar ese permiso.
  - Si se edita a un admin que ya lo tiene, la operación falla, o la pantalla lo quita sin avisar.

  Además, cada función lee `perfil.permisos` crudo con su propia lógica, en vez de usar `autorizar()`:
  - `equivalencias/nucleo.js:98` acepta el alias antiguo `configurar_ferias`;
  - `plantillas/nucleo.js:103` y `sectores/nucleo.js:182` no lo aceptan;
  - `reporteExportacion.js:102` tampoco.

  Todas fallan cerrado, pero hay cinco fuentes de verdad.
- **Severidad baja.** Es un problema de coherencia que fallaría cerrado, no un acceso indebido.
- **Test:** `expect(validarPermisos(["exportar_contacto"]).ok).toBe(true)`, junto con un test de que reportes, sectores, plantillas y equivalencias pasen por `autorizar()`.
- **Contagio.** Solo en esta app.
- **Corrección propuesta.** Añadir `exportar_contacto` a `PERMISOS` y a `DESCRIPCION_PERMISOS`, y que todas las funciones autoricen con `compartido/permisos.js`.

## B-4: el RUT «parcial» deja ver demasiado (verificado)

- **Qué pasa.** `rutParcial("12345678K")` devuelve `12.345.***-K`. Solo se ocultan 3 dígitos, y el verificador reduce los candidatos a unos 90. Ese valor va en el detalle que exporta cualquier admin con `ventas` o `historial`. Junto con el puesto, la fecha y la procedencia, permite reidentificar a la persona.
- **Dónde.** `/home/cesar/Dev/muni/.worktrees/vp-reportes-20261106/app/functions/compartido/inscritos.js:291-298`. Se usa en `reporteVentas.js:188-190`.
- **Severidad baja.** El RUT completo nunca sale; esto es una seudonimización débil.
- **Test:** `expect(rutParcial("12345678K")).not.toMatch(/^\d{1,2}\.\d{3}/)`, según la máscara que se elija.
- **Contagio.** El helper es compartido con inscritos, así que afecta también a las vistas de inscripciones de la misma app.
- **Corrección propuesta.** Mostrar solo los primeros 2 dígitos y el verificador (`12.***.***-K`), o un hash corto, y documentar la decisión según la Ley 21.719.

## B-5: permisos y plantillas comparten el espacio de idempotencia

- **Qué pasa.** Permisos y plantillas usan los dos `sha256(uid:clave)` en `operaciones_admin` en la raíz. Si se reutiliza una clave entre funciones, la respuesta es `idempotencia_conflicto`. No se filtra nada, porque además el hash del cuerpo tiene que coincidir.
- **Severidad baja.** Solo provoca errores sobre el propio usuario.
- **Corrección propuesta.** Anteponer el nombre de la función a la clave, como ya hace sectores (`sectores:${uid}:${clave}`).

---

## Lo que revisé y está bien (con referencia)

- **Gestión de usuarios.** `gestionar_usuarios` es exclusivo de devs (`permisos.js:67`). Nadie se puede quitar devs a sí mismo ni desactivarse o eliminarse (`usuarios/nucleo.js:131-135`). Un admin no puede auto-promoverse ni asignar permisos, porque solo un devs llega a `actualizar`. Que devs sea global es por diseño.
- **Campos aceptados.** Todos los validadores tienen lista blanca de claves y comprueban `esObjetoPlano`. No hay `merge` con datos del cliente: `set(merge)` en plantillas usa un objeto armado por el servidor, y el contenido de la plantilla sale de `plantillaDesdeFeria`, que también tiene lista blanca.
- **IDOR por `feriaId` o `plantillaId`.** Siempre se relee el perfil y se compara el municipio dentro de la transacción. Reportes falla cerrado si la feria no tiene municipio (`reportes/nucleo.js:286-293`).
- **Exportación.** El contacto exige `exportar_contacto` y un motivo de una lista cerrada; devs nunca lo obtiene. El RUT completo no sale. CSV y XLSX neutralizan fórmulas. Hay límites de 5.000 filas, 5 MB y 5 exportaciones por 10 minutos. La auditoría se escribe en la misma transacción.
- **Logs y bitácora.** Los logs y la bitácora de las funciones no llevan datos del vecino. La contraseña queda fuera del hash y de la bitácora.
- **Reglas de escritura.** Bloquean al cliente en `plantillas_feria`, `sectores_versiones`, `operaciones_*` y `limites_exportacion`. Protegen también `equivalenciasProcedencia` y `sectores` cuando `sectoresVersion > 0`.

## Lo que no alcancé a auditar

- **El resultado de fusionar las seis ramas.** No lo audité. Los conflictos en `index.js` y `firestore.rules` son justo donde M-1 y M-2 pueden empeorar.
- **El frontend:** `funcionesCliente.js`, `reportesCliente.js` y las pantallas.
- **Las reglas del camino de venta desde el navegador** cuando `ventaServidor` es `false`, y la lectura de `usuarios` y `compradores` desde el cliente (por ejemplo, si un admin puede listar fichas de todos los municipios).
- **La configuración de Firebase Auth:** política de contraseñas (el validador acepta 6 caracteres) y la obligación real de inscribir un segundo factor.
- **El emulador.** No ejecuté ningún test de reglas ni de integración, así que M-2 y M-3 quedan sin verificar en el emulador.
- **El entorno real de despliegue.** No leí ningún `.env`, por lo que no sé qué variables quedan puestas en la función desplegada.