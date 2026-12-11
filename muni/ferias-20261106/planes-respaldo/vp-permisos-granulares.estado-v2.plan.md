## Diagnóstico

El worktree está limpio y las tareas base ya están implementadas:

- La fuente única de permisos existe en `app/src/lib/permisos.js:18-205`; `useAuth` expone `permisos` y `municipioId` en `app/src/hooks/useAuth.js:55-74,118-124`.
- `registrarVenta` ya delega en `autorizar` en `app/functions/src/venta/nucleo.js:135-139`.
- La callable de usuarios y la persistencia idempotente de `authEliminada` están implementadas en `app/functions/src/usuarios/adminGuardarUsuario.js:130-149`.
- El interruptor `usuariosServidor` ya está aplicado en `app/firestore.rules:974-992,1727-1744`.
- La UI ya usa permisos en varias rutas, pero quedan huecos:
  - `Dashboard.jsx:868-935,1249-1393`: informe, justificación, retiro, restauración y precio modificado tienen controles deshabilitados, pero sus handlers no revalidan el permiso y varios controles no tienen `title`.
  - `GestionFerias.jsx:661-716,1025-1095,2998-3004`: `guardarAsignaciones` y `handleAutorizacionExitosa` pueden continuar después de perder `asignar_vendedores`; el botón Guardar no usa `propsAccion`.
  - `GestionPuestos.jsx:2247-2276,2638-2692`: las rutas de reserva, venta, sobrescritura, anulación y gestión de puestos carecen de una segunda validación común antes de mutar.
  - `GestionPuestos.jsx:3347-3364,3765-3784`: Registrar puestos y `PuestoButton` no reciben las propiedades de `propsAccion("vender")`.
- El test repetido es incorrecto: `app/tests/unit/permisosManejadoresPuestos.test.js:87-99` dispara `pagehide` dentro de `tocarPuesto`, por lo que el positivo solo observa `liberarReservas`, no `reservarPuestos`. El negativo comparte ese cleanup.

## Patrones de diseño (Refactoring Guru)

**No**. La solución es una tabla de permisos y funciones puras; no existe una familia de objetos ni algoritmos intercambiables que justifique Strategy, State o Chain of Responsibility.

## Cambios al plan

No se cambian criterios de aceptación. Se conservan como cumplidas las tareas anteriores y se separan las correcciones pendientes por pantalla. El ítem `[REPETIDO]` se reescribe con un test independiente de reserva y cleanup, sin reutilizar `tocarPuesto`.

## Tarea 1: permisos compartidos y autorización de venta — CUMPLIDA

Archivos ya completados; no modificar:

- `app/src/lib/permisos.js`
- `app/functions/compartido/permisos.js`
- `app/functions/src/venta/nucleo.js`
- `app/tests/unit/permisos.test.js`
- `app/functions/tests/unit/nucleo.test.js`
- `app/functions/tests/unit/autorizacionGuardia.test.js`
- `app/functions/tests/integracion/registrarVenta.test.js`
- `docs/PERMISOS-POR-ROL.md`

Test completo existente: `app/tests/unit/permisos.test.js` y la integración de `registrarVenta`.

Verificación:

```bash
cd app && npx vitest run tests/unit/permisos.test.js tests/unit/compartidoFunciones.test.js
npm --prefix app/functions run verificar-compartido
npm --prefix app/functions run test:unit
```

Salida esperada:

```text
Test Files ... passed
Tests ... passed
functions/compartido coincide con src/lib.
```

Criterios: `verificarPerfil` no contiene una lista propia de roles; un admin sin `ventas` recibe `sin_permiso`.

## Tarea 2: callable de administración de usuarios — CUMPLIDA

Archivos ya completados; no modificar:

- `app/src/lib/usuarioAdmin.js`
- `app/functions/compartido/usuarioAdmin.js`
- `app/functions/src/usuarios/nucleo.js`
- `app/functions/src/usuarios/adminGuardarUsuario.js`
- `app/functions/src/index.js`
- `app/functions/tests/unit/usuariosNucleo.test.js`
- `app/functions/tests/integracion/adminGuardarUsuario.test.js`

El replay de `eliminar` ya persiste y devuelve `authEliminada` en `app/functions/src/usuarios/adminGuardarUsuario.js:137-149`.

Verificación:

```bash
cd app && npx vitest run tests/unit/usuarioAdmin.test.js tests/unit/compartidoFunciones.test.js
npm --prefix app/functions run verificar-compartido
npm --prefix app/functions run test:unit
```

Salida esperada:

```text
Test Files ... passed
Tests ... passed
functions/compartido coincide con src/lib.
```

Criterios: ningún correo del afectado ni contraseña aparece en logs, historial o respuestas; el doble replay devuelve la misma respuesta.

## Tarea 3: reglas de usuarios por servidor — CUMPLIDA

Archivos ya completados; no modificar:

- `app/firestore.rules`
- `app/tests/reglas/usuariosPorServidor.rules.test.js`

Verificación:

```bash
cd app && bash /tmp/claude-1000/vp-permisos-granulares/emu-exec.sh firestore "vitest run tests/reglas/usuariosPorServidor.rules.test.js tests/reglas/firestore.rules.test.js tests/reglas/authUid.rules.test.js --no-file-parallelism"
bash /tmp/claude-1000/vp-permisos-granulares/comparar-reglas.sh
```

Salida esperada:

```text
Test Files ... passed
Tests ... passed
IDENTICAS
```

Criterios: con `configuracion/funciones.usuariosServidor == true`, el cliente no puede crear, editar ni borrar usuarios; la lectura permanece igual.

## Tarea 4: defensa completa del Dashboard

Archivos:

- Modificar `app/src/components/Dashboard.jsx`.
- Modificar `app/tests/unit/permisosManejadoresDashboard.test.js`.

Cambios exactos:

1. Al inicio de cada handler de escritura añadir la misma guardia:

```js
if (!puede(perfil, "operar_venta")) {
  setAvisoPrecio(motivoNoPuede(perfil, "operar_venta"));
  return;
}
```

Aplicarla, antes de cualquier `setState` o llamada Firestore, en:

- `pedirAccion`
- `guardarPrecioModificado`
- `aplicarPrecioModificado`

`cambiarPago` ya tiene esta defensa y no debe perderse.

2. En los controles de escritura de `VerificarPagosModal`, añadir exactamente:

```jsx
title={motivoNoPuede(perfil, "operar_venta")}
```

Controles: pago, informe social, precio modificado, justificación, Restaurar, Confirmar retiro y Retirar. Mantener `disabled={!puedeOperar ...}` y `aria-describedby={describePermiso}`.

3. En el test renderizado, nunca comprobar solo el texto fuente. Para cada ruta, obtener el handler React del nodo deshabilitado y ejecutarlo directamente, simulando una pantalla antigua:

```js
const propsReact = (node) => node[Object.keys(node).find((k) => k.startsWith("__reactProps"))];
```

Debe probarse:

- `cambiarPago`: no llama `cambiarPagoVenta`.
- informe social: no abre ni ejecuta `modificarPuestoAutorizado`.
- justificación: el `onBlur` no ejecuta escritura.
- retiro: el click de Confirmar no ejecuta escritura.
- restauración: el click no ejecuta escritura.
- precio modificado: ni `guardarPrecioModificado` ni el callback de autorización ejecutan `modificarPuestoAutorizado`.
- cada control tiene `disabled === true`, `aria-describedby` apuntando al aviso y `title` igual a `motivoNoPuede(...)`.

TDD:

```bash
cd app && npx vitest run tests/unit/permisosManejadoresDashboard.test.js --no-file-parallelism
```

Primero debe fallar por al menos una llamada de escritura o por ausencia de `title`; después debe producir:

```text
Test Files 1 passed
Tests ... passed
```

Criterios:

- Ningún handler de escritura continúa sin `puede(perfil, "operar_venta")`.
- Todos los controles enumerados tienen `disabled`, `aria-describedby` y `title`.
- El flujo con permiso conserva su llamada normal.
- No se modifica `app/src/lib/accionesVenta.js`.

## Tarea 5: defensa de asignación de vendedores

Archivos:

- Modificar `app/src/components/GestionFerias.jsx`.
- Modificar `app/tests/unit/permisosManejadoresFerias.test.js`.

En `guardarAsignaciones`, inmediatamente después de validar `feriaParaAsignar`:

```js
if (sinPermiso("asignar_vendedores")) {
  cerrarModalAsignar();
  return;
}
```

En `handleAutorizacionExitosa`, después de comprobar `accionPendiente` y antes de `setShowAuthModal(false)`:

```js
if (accionPendiente.tipo === "asignar" && sinPermiso("asignar_vendedores")) {
  setShowAuthModal(false);
  setAccionPendiente(null);
  return;
}
```

En el botón `Guardar Vendedores` aplicar:

```jsx
{...propsAccion("asignar_vendedores")}
```

El test debe cubrir dos carreras:

1. Abrir el modal con todos los permisos, cambiar la sesión a admin sin `gestion_ferias`, invocar el `onClick` real del botón Guardar y comprobar que no llama `updateDoc`, `llamarFuncion` ni `registrarHistorial`.
2. Abrir el flujo de autorización, cambiar la sesión antes del callback `onSuccess`, ejecutar el callback y comprobar las mismas tres ausencias.

Verificación:

```bash
cd app && npx vitest run tests/unit/permisosManejadoresFerias.test.js --no-file-parallelism
```

Salida esperada:

```text
Test Files 1 passed
Tests ... passed
```

Criterios:

- `guardarAsignaciones` y `handleAutorizacionExitosa` revalidan el permiso.
- El botón Guardar queda deshabilitado, descrito y con `title`.
- La sesión que sí tiene `asignar_vendedores` conserva ambos caminos: callable con bandera y `updateDoc` sin bandera.

## Tarea 6: defensa de ventas y puestos, incluida la prueba repetida

Archivos:

- Modificar `app/src/components/GestionPuestos.jsx`.
- Reemplazar `app/tests/unit/permisosManejadoresPuestos.test.js`.

En `guardarConReserva` y `handleSaveVenta`, antes de cualquier reserva, `setCodigoAceptado` o escritura:

```js
const accionPermiso = ventaInicial ? "sobrescribir_venta" : "vender";
if (!puede(perfil, accionPermiso)) {
  setSnackbar({ message: motivoNoPuede(perfil, accionPermiso), type: "error" });
  return;
}
```

En `handleCodigoSuccess`, antes de `setAutorizadoPor` y de escribir el código, mapear exactamente:

```js
const accionPorTipo = {
  reintentar_sobrescritura: "sobrescribir_venta",
  sobrescribir: "sobrescribir_venta",
  eliminar: "anular_venta",
  agregar_puesto: "agregar_puesto",
  eliminar_puesto: "eliminar_puesto",
  eliminar_puestos_seleccionados: "eliminar_puesto",
};
const permiso = accionPendiente && accionPorTipo[accionPendiente.tipo];
if (permiso && !puede(perfil, permiso)) {
  setSnackbar({ message: motivoNoPuede(perfil, permiso), type: "error" });
  return;
}
```

Debe cubrir las ramas `sobrescribir`, `eliminar`, `agregar_puesto`, `eliminar_puesto` y `eliminar_puestos_seleccionados`.

Para Registrar puestos añadir:

```jsx
{...propsAccion("vender")}
```

Para `PuestoButton`:

- aceptar `disabled`, `"aria-describedby"` y `title` como props;
- combinar `disabled` con los bloqueos existentes;
- conservar el título descriptivo del puesto si no llega un `title` de permiso;
- pasar `...propsAccion(deleteMode ? "eliminar_puesto" : "vender")` al componente.

### Test completo reemplazable

Conservar los mocks e imports del archivo actual y reemplazar el `describe` por:

```js
describe("GestionPuestos: permisos y reservas", () => {
  it("con ventas reserva antes de cualquier cleanup", async () => {
    const u = montar([...PERMISOS]);

    await u.click(screen.getByText("Selección Múltiple"));
    await u.click(screen.getByTitle(/^Puesto 1 - Sector Molino/));

    await vi.waitFor(() => {
      expect(espias.reservarPuestos).toHaveBeenCalledWith(
        "f1",
        ["molino_1"],
        { uid: "u1", nombre: "Ana" },
      );
    });
    expect(espias.liberarReservas).not.toHaveBeenCalled();
  });

  it("pagehide libera una reserva previamente creada", async () => {
    const u = montar([...PERMISOS]);

    await u.click(screen.getByText("Selección Múltiple"));
    await u.click(screen.getByTitle(/^Puesto 1 - Sector Molino/));

    await vi.waitFor(() => {
      expect(espias.reservarPuestos).toHaveBeenCalledTimes(1);
    });

    window.dispatchEvent(new Event("pagehide"));

    await vi.waitFor(() => {
      expect(espias.liberarReservas).toHaveBeenCalledWith(
        "f1",
        ["molino_1"],
      );
    });
  });

  it("sin ventas no reserva ni libera y muestra el motivo", async () => {
    const u = montar(["historial"]);

    await u.click(screen.getByText("Selección Múltiple"));
    await u.click(screen.getByTitle(/^Puesto 1 - Sector Molino/));

    expect(espias.reservarPuestos).not.toHaveBeenCalled();
    expect(espias.liberarReservas).not.toHaveBeenCalled();

    const motivo = motivoNoPuede(
      perfilDeSesion({
        rol: "admin",
        permisos: ["historial"],
        feriasAsignadas: [],
        municipioId: "",
      }),
      "vender",
    );
    expect(await screen.findByText(motivo)).toBeTruthy();
  });
});
```

Importante: no colocar `pagehide` dentro de un helper usado por el positivo o el negativo. El cleanup solo se prueba en el segundo caso.

Verificación TDD:

```bash
cd app && npx vitest run tests/unit/permisosManejadoresPuestos.test.js --no-file-parallelism
```

Salida esperada:

```text
Test Files 1 passed
Tests 3 passed
```

Criterios:

- El primer test demuestra una llamada real a `reservarPuestos`.
- El segundo demuestra que `pagehide` libera solo después de reservar.
- El tercero demuestra que la denegación no reserva ni libera.
- Todos los handlers de mutación revalidan el permiso vigente antes de mutar.
- Registrar puestos y los puestos disponibles muestran el estado disabled y el motivo correcto.

## Tarea 7: gestión de usuarios por callable — CUMPLIDA

No modificar:

- `app/src/lib/funciones.js`
- `app/src/lib/funcionesCliente.js`
- `app/src/components/GestionUsuarios.jsx`
- `app/src/components/GestionFerias.jsx` en el camino de `PUBLIC_FUNCIONES_ACTIVAS`
- `.github/workflows/ci-cd.yml`
- `app/tests/unit/usuariosPorFuncion.test.js`
- `docs/venta-servidor.md`

Verificación existente:

```bash
cd app && npx vitest run tests/unit/usuariosPorFuncion.test.js
```

Salida esperada:

```text
Test Files 1 passed
Tests ... passed
```

Criterios: con la bandera activa no se crea Auth ni se escribe `usuarios/*` desde el cliente; sin la bandera se conserva el camino anterior.

## Tarea 8: verificación final

Ejecutar, en este orden:

```bash
cd app && npx vitest run tests/unit/permisosManejadoresDashboard.test.js tests/unit/permisosManejadoresFerias.test.js tests/unit/permisosManejadoresPuestos.test.js --no-file-parallelism
cd app && npm run test:unit
npm --prefix app/functions run verificar-compartido
bash /tmp/claude-1000/vp-permisos-granulares/funciones-emu.sh
bash /tmp/claude-1000/vp-permisos-granulares/comparar-reglas.sh
cd app && npm run build
git diff --stat
```

Salida esperada:

```text
Test Files ... passed
Tests ... passed
functions/compartido coincide con src/lib.
IDENTICAS
```

Criterios:

- Todos los comandos terminan con código 0.
- `comparar-reglas.sh` imprime `IDENTICAS`.
- No se modifican las reglas del camino de venta ni `ventaServidorCliente.js`.
- El diff queda por debajo de 20 KB y contiene únicamente las defensas y pruebas descritas.

## Fuera de alcance

- No migrar ni rellenar permisos de admins existentes.
- No exigir permisos granulares nuevos en reglas de ferias, puestos, ventas o historial.
- No modificar `app/src/lib/accionesVenta.js`.
- No modificar `app/functions/src/venta/nucleo.js`.
- No cambiar códigos de autorización, MFA, App Check ni contratos de `adminGuardarUsuario`.
- No modificar `app/firestore.rules` salvo que una prueba existente revele una regresión de las tareas ya cumplidas.
- No agregar dependencias.
- No leer ni modificar `.env`, llaves, certificados, `auth.json` ni archivos de credenciales.
- No generar capturas, publicar funciones, desplegar reglas ni activar Blaze.

PLAN_LISTO
## Diagnóstico

El worktree está limpio y las tareas base ya están implementadas:

- La fuente única de permisos existe en `app/src/lib/permisos.js:18-205`; `useAuth` expone `permisos` y `municipioId` en `app/src/hooks/useAuth.js:55-74,118-124`.
- `registrarVenta` ya delega en `autorizar` en `app/functions/src/venta/nucleo.js:135-139`.
- La callable de usuarios y la persistencia idempotente de `authEliminada` están implementadas en `app/functions/src/usuarios/adminGuardarUsuario.js:130-149`.
- El interruptor `usuariosServidor` ya está aplicado en `app/firestore.rules:974-992,1727-1744`.
- La UI ya usa permisos en varias rutas, pero quedan huecos:
  - `Dashboard.jsx:868-935,1249-1393`: informe, justificación, retiro, restauración y precio modificado tienen controles deshabilitados, pero sus handlers no revalidan el permiso y varios controles no tienen `title`.
  - `GestionFerias.jsx:661-716,1025-1095,2998-3004`: `guardarAsignaciones` y `handleAutorizacionExitosa` pueden continuar después de perder `asignar_vendedores`; el botón Guardar no usa `propsAccion`.
  - `GestionPuestos.jsx:2247-2276,2638-2692`: las rutas de reserva, venta, sobrescritura, anulación y gestión de puestos carecen de una segunda validación común antes de mutar.
  - `GestionPuestos.jsx:3347-3364,3765-3784`: Registrar puestos y `PuestoButton` no reciben las propiedades de `propsAccion("vender")`.
- El test repetido es incorrecto: `app/tests/unit/permisosManejadoresPuestos.test.js:87-99` dispara `pagehide` dentro de `tocarPuesto`, por lo que el positivo solo observa `liberarReservas`, no `reservarPuestos`. El negativo comparte ese cleanup.

## Patrones de diseño (Refactoring Guru)

**No**. La solución es una tabla de permisos y funciones puras; no existe una familia de objetos ni algoritmos intercambiables que justifique Strategy, State o Chain of Responsibility.

## Cambios al plan

No se cambian criterios de aceptación. Se conservan como cumplidas las tareas anteriores y se separan las correcciones pendientes por pantalla. El ítem `[REPETIDO]` se reescribe con un test independiente de reserva y cleanup, sin reutilizar `tocarPuesto`.

## Tarea 1: permisos compartidos y autorización de venta — CUMPLIDA

Archivos ya completados; no modificar:

- `app/src/lib/permisos.js`
- `app/functions/compartido/permisos.js`
- `app/functions/src/venta/nucleo.js`
- `app/tests/unit/permisos.test.js`
- `app/functions/tests/unit/nucleo.test.js`
- `app/functions/tests/unit/autorizacionGuardia.test.js`
- `app/functions/tests/integracion/registrarVenta.test.js`
- `docs/PERMISOS-POR-ROL.md`

Test completo existente: `app/tests/unit/permisos.test.js` y la integración de `registrarVenta`.

Verificación:

```bash
cd app && npx vitest run tests/unit/permisos.test.js tests/unit/compartidoFunciones.test.js
npm --prefix app/functions run verificar-compartido
npm --prefix app/functions run test:unit
```

Salida esperada:

```text
Test Files ... passed
Tests ... passed
functions/compartido coincide con src/lib.
```

Criterios: `verificarPerfil` no contiene una lista propia de roles; un admin sin `ventas` recibe `sin_permiso`.

## Tarea 2: callable de administración de usuarios — CUMPLIDA

Archivos ya completados; no modificar:

- `app/src/lib/usuarioAdmin.js`
- `app/functions/compartido/usuarioAdmin.js`
- `app/functions/src/usuarios/nucleo.js`
- `app/functions/src/usuarios/adminGuardarUsuario.js`
- `app/functions/src/index.js`
- `app/functions/tests/unit/usuariosNucleo.test.js`
- `app/functions/tests/integracion/adminGuardarUsuario.test.js`

El replay de `eliminar` ya persiste y devuelve `authEliminada` en `app/functions/src/usuarios/adminGuardarUsuario.js:137-149`.

Verificación:

```bash
cd app && npx vitest run tests/unit/usuarioAdmin.test.js tests/unit/compartidoFunciones.test.js
npm --prefix app/functions run verificar-compartido
npm --prefix app/functions run test:unit
```

Salida esperada:

```text
Test Files ... passed
Tests ... passed
functions/compartido coincide con src/lib.
```

Criterios: ningún correo del afectado ni contraseña aparece en logs, historial o respuestas; el doble replay devuelve la misma respuesta.

## Tarea 3: reglas de usuarios por servidor — CUMPLIDA

Archivos ya completados; no modificar:

- `app/firestore.rules`
- `app/tests/reglas/usuariosPorServidor.rules.test.js`

Verificación:

```bash
cd app && bash /tmp/claude-1000/vp-permisos-granulares/emu-exec.sh firestore "vitest run tests/reglas/usuariosPorServidor.rules.test.js tests/reglas/firestore.rules.test.js tests/reglas/authUid.rules.test.js --no-file-parallelism"
bash /tmp/claude-1000/vp-permisos-granulares/comparar-reglas.sh
```

Salida esperada:

```text
Test Files ... passed
Tests ... passed
IDENTICAS
```

Criterios: con `configuracion/funciones.usuariosServidor == true`, el cliente no puede crear, editar ni borrar usuarios; la lectura permanece igual.

## Tarea 4: defensa completa del Dashboard

Archivos:

- Modificar `app/src/components/Dashboard.jsx`.
- Modificar `app/tests/unit/permisosManejadoresDashboard.test.js`.

Cambios exactos:

1. Al inicio de cada handler de escritura añadir la misma guardia:

```js
if (!puede(perfil, "operar_venta")) {
  setAvisoPrecio(motivoNoPuede(perfil, "operar_venta"));
  return;
}
```

Aplicarla, antes de cualquier `setState` o llamada Firestore, en:

- `pedirAccion`
- `guardarPrecioModificado`
- `aplicarPrecioModificado`

`cambiarPago` ya tiene esta defensa y no debe perderse.

2. En los controles de escritura de `VerificarPagosModal`, añadir exactamente:

```jsx
title={motivoNoPuede(perfil, "operar_venta")}
```

Controles: pago, informe social, precio modificado, justificación, Restaurar, Confirmar retiro y Retirar. Mantener `disabled={!puedeOperar ...}` y `aria-describedby={describePermiso}`.

3. En el test renderizado, nunca comprobar solo el texto fuente. Para cada ruta, obtener el handler React del nodo deshabilitado y ejecutarlo directamente, simulando una pantalla antigua:

```js
const propsReact = (node) => node[Object.keys(node).find((k) => k.startsWith("__reactProps"))];
```

Debe probarse:

- `cambiarPago`: no llama `cambiarPagoVenta`.
- informe social: no abre ni ejecuta `modificarPuestoAutorizado`.
- justificación: el `onBlur` no ejecuta escritura.
- retiro: el click de Confirmar no ejecuta escritura.
- restauración: el click no ejecuta escritura.
- precio modificado: ni `guardarPrecioModificado` ni el callback de autorización ejecutan `modificarPuestoAutorizado`.
- cada control tiene `disabled === true`, `aria-describedby` apuntando al aviso y `title` igual a `motivoNoPuede(...)`.

TDD:

```bash
cd app && npx vitest run tests/unit/permisosManejadoresDashboard.test.js --no-file-parallelism
```

Primero debe fallar por al menos una llamada de escritura o por ausencia de `title`; después debe producir:

```text
Test Files 1 passed
Tests ... passed
```

Criterios:

- Ningún handler de escritura continúa sin `puede(perfil, "operar_venta")`.
- Todos los controles enumerados tienen `disabled`, `aria-describedby` y `title`.
- El flujo con permiso conserva su llamada normal.
- No se modifica `app/src/lib/accionesVenta.js`.

## Tarea 5: defensa de asignación de vendedores

Archivos:

- Modificar `app/src/components/GestionFerias.jsx`.
- Modificar `app/tests/unit/permisosManejadoresFerias.test.js`.

En `guardarAsignaciones`, inmediatamente después de validar `feriaParaAsignar`:

```js
if (sinPermiso("asignar_vendedores")) {
  cerrarModalAsignar();
  return;
}
```

En `handleAutorizacionExitosa`, después de comprobar `accionPendiente` y antes de `setShowAuthModal(false)`:

```js
if (accionPendiente.tipo === "asignar" && sinPermiso("asignar_vendedores")) {
  setShowAuthModal(false);
  setAccionPendiente(null);
  return;
}
```

En el botón `Guardar Vendedores` aplicar:

```jsx
{...propsAccion("asignar_vendedores")}
```

El test debe cubrir dos carreras:

1. Abrir el modal con todos los permisos, cambiar la sesión a admin sin `gestion_ferias`, invocar el `onClick` real del botón Guardar y comprobar que no llama `updateDoc`, `llamarFuncion` ni `registrarHistorial`.
2. Abrir el flujo de autorización, cambiar la sesión antes del callback `onSuccess`, ejecutar el callback y comprobar las mismas tres ausencias.

Verificación:

```bash
cd app && npx vitest run tests/unit/permisosManejadoresFerias.test.js --no-file-parallelism
```

Salida esperada:

```text
Test Files 1 passed
Tests ... passed
```

Criterios:

- `guardarAsignaciones` y `handleAutorizacionExitosa` revalidan el permiso.
- El botón Guardar queda deshabilitado, descrito y con `title`.
- La sesión que sí tiene `asignar_vendedores` conserva ambos caminos: callable con bandera y `updateDoc` sin bandera.

## Tarea 6: defensa de ventas y puestos, incluida la prueba repetida

Archivos:

- Modificar `app/src/components/GestionPuestos.jsx`.
- Reemplazar `app/tests/unit/permisosManejadoresPuestos.test.js`.

En `guardarConReserva` y `handleSaveVenta`, antes de cualquier reserva, `setCodigoAceptado` o escritura:

```js
const accionPermiso = ventaInicial ? "sobrescribir_venta" : "vender";
if (!puede(perfil, accionPermiso)) {
  setSnackbar({ message: motivoNoPuede(perfil, accionPermiso), type: "error" });
  return;
}
```

En `handleCodigoSuccess`, antes de `setAutorizadoPor` y de escribir el código, mapear exactamente:

```js
const accionPorTipo = {
  reintentar_sobrescritura: "sobrescribir_venta",
  sobrescribir: "sobrescribir_venta",
  eliminar: "anular_venta",
  agregar_puesto: "agregar_puesto",
  eliminar_puesto: "eliminar_puesto",
  eliminar_puestos_seleccionados: "eliminar_puesto",
};
const permiso = accionPendiente && accionPorTipo[accionPendiente.tipo];
if (permiso && !puede(perfil, permiso)) {
  setSnackbar({ message: motivoNoPuede(perfil, permiso), type: "error" });
  return;
}
```

Debe cubrir las ramas `sobrescribir`, `eliminar`, `agregar_puesto`, `eliminar_puesto` y `eliminar_puestos_seleccionados`.

Para Registrar puestos añadir:

```jsx
{...propsAccion("vender")}
```

Para `PuestoButton`:

- aceptar `disabled`, `"aria-describedby"` y `title` como props;
- combinar `disabled` con los bloqueos existentes;
- conservar el título descriptivo del puesto si no llega un `title` de permiso;
- pasar `...propsAccion(deleteMode ? "eliminar_puesto" : "vender")` al componente.

### Test completo reemplazable

Conservar los mocks e imports del archivo actual y reemplazar el `describe` por:

```js
describe("GestionPuestos: permisos y reservas", () => {
  it("con ventas reserva antes de cualquier cleanup", async () => {
    const u = montar([...PERMISOS]);

    await u.click(screen.getByText("Selección Múltiple"));
    await u.click(screen.getByTitle(/^Puesto 1 - Sector Molino/));

    await vi.waitFor(() => {
      expect(espias.reservarPuestos).toHaveBeenCalledWith(
        "f1",
        ["molino_1"],
        { uid: "u1", nombre: "Ana" },
      );
    });
    expect(espias.liberarReservas).not.toHaveBeenCalled();
  });

  it("pagehide libera una reserva previamente creada", async () => {
    const u = montar([...PERMISOS]);

    await u.click(screen.getByText("Selección Múltiple"));
    await u.click(screen.getByTitle(/^Puesto 1 - Sector Molino/));

    await vi.waitFor(() => {
      expect(espias.reservarPuestos).toHaveBeenCalledTimes(1);
    });

    window.dispatchEvent(new Event("pagehide"));

    await vi.waitFor(() => {
      expect(espias.liberarReservas).toHaveBeenCalledWith(
        "f1",
        ["molino_1"],
      );
    });
  });

  it("sin ventas no reserva ni libera y muestra el motivo", async () => {
    const u = montar(["historial"]);

    await u.click(screen.getByText("Selección Múltiple"));
    await u.click(screen.getByTitle(/^Puesto 1 - Sector Molino/));

    expect(espias.reservarPuestos).not.toHaveBeenCalled();
    expect(espias.liberarReservas).not.toHaveBeenCalled();

    const motivo = motivoNoPuede(
      perfilDeSesion({
        rol: "admin",
        permisos: ["historial"],
        feriasAsignadas: [],
        municipioId: "",
      }),
      "vender",
    );
    expect(await screen.findByText(motivo)).toBeTruthy();
  });
});
```

Importante: no colocar `pagehide` dentro de un helper usado por el positivo o el negativo. El cleanup solo se prueba en el segundo caso.

Verificación TDD:

```bash
cd app && npx vitest run tests/unit/permisosManejadoresPuestos.test.js --no-file-parallelism
```

Salida esperada:

```text
Test Files 1 passed
Tests 3 passed
```

Criterios:

- El primer test demuestra una llamada real a `reservarPuestos`.
- El segundo demuestra que `pagehide` libera solo después de reservar.
- El tercero demuestra que la denegación no reserva ni libera.
- Todos los handlers de mutación revalidan el permiso vigente antes de mutar.
- Registrar puestos y los puestos disponibles muestran el estado disabled y el motivo correcto.

## Tarea 7: gestión de usuarios por callable — CUMPLIDA

No modificar:

- `app/src/lib/funciones.js`
- `app/src/lib/funcionesCliente.js`
- `app/src/components/GestionUsuarios.jsx`
- `app/src/components/GestionFerias.jsx` en el camino de `PUBLIC_FUNCIONES_ACTIVAS`
- `.github/workflows/ci-cd.yml`
- `app/tests/unit/usuariosPorFuncion.test.js`
- `docs/venta-servidor.md`

Verificación existente:

```bash
cd app && npx vitest run tests/unit/usuariosPorFuncion.test.js
```

Salida esperada:

```text
Test Files 1 passed
Tests ... passed
```

Criterios: con la bandera activa no se crea Auth ni se escribe `usuarios/*` desde el cliente; sin la bandera se conserva el camino anterior.

## Tarea 8: verificación final

Ejecutar, en este orden:

```bash
cd app && npx vitest run tests/unit/permisosManejadoresDashboard.test.js tests/unit/permisosManejadoresFerias.test.js tests/unit/permisosManejadoresPuestos.test.js --no-file-parallelism
cd app && npm run test:unit
npm --prefix app/functions run verificar-compartido
bash /tmp/claude-1000/vp-permisos-granulares/funciones-emu.sh
bash /tmp/claude-1000/vp-permisos-granulares/comparar-reglas.sh
cd app && npm run build
git diff --stat
```

Salida esperada:

```text
Test Files ... passed
Tests ... passed
functions/compartido coincide con src/lib.
IDENTICAS
```

Criterios:

- Todos los comandos terminan con código 0.
- `comparar-reglas.sh` imprime `IDENTICAS`.
- No se modifican las reglas del camino de venta ni `ventaServidorCliente.js`.
- El diff queda por debajo de 20 KB y contiene únicamente las defensas y pruebas descritas.

## Fuera de alcance

- No migrar ni rellenar permisos de admins existentes.
- No exigir permisos granulares nuevos en reglas de ferias, puestos, ventas o historial.
- No modificar `app/src/lib/accionesVenta.js`.
- No modificar `app/functions/src/venta/nucleo.js`.
- No cambiar códigos de autorización, MFA, App Check ni contratos de `adminGuardarUsuario`.
- No modificar `app/firestore.rules` salvo que una prueba existente revele una regresión de las tareas ya cumplidas.
- No agregar dependencias.
- No leer ni modificar `.env`, llaves, certificados, `auth.json` ni archivos de credenciales.
- No generar capturas, publicar funciones, desplegar reglas ni activar Blaze.

PLAN_LISTO
