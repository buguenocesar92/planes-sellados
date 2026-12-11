# Integración del release del front (venta-puestos, 2026-11-06)

Arquitecto de integración, solo lectura. Simulación con `git merge-tree --write-tree` sobre los HEAD locales del
6-nov (worktree desacoplado temporal `/tmp/claude-1000/integ-sim`, ya retirado). Plan sellable para el constructor:
`plan.md` en esta carpeta.

## 0. Ramas y topología medida (no supuesta)

| Rama | HEAD | Nace de | Commits propios |
|---|---|---|---|
| base `feature/minimax-integracion-origin-main-2026-11-05` | 9201592 | — | — |
| `feature/claude-reglas-certificacion-20261106` | 390fa49 | 9201592 | 3 |
| `feature/claude-auth-exchange-20261106` | 5d67ba9 | 9201592 | 13 |
| `feature/claude-venta-servidor-20261106` | 9349306 | 9201592 | 9 (12d0984 + 794592b + 9349306) |
| `feature/claude-permisos-granulares-20261106` (sin `vp-`) | f684318 | 12d0984 | 12 |
| `feature/claude-vp-equivalencia-procedencia-20261106` | 772eec4 | 12d0984 | 11 |
| `feature/claude-vp-catalogo-sectores-20261106` | 8d6d158 | 12d0984 | 12 |
| `feature/claude-vp-plantillas-feria-20261106` | f933007 | 12d0984 | 13 |
| `feature/claude-vp-reportes-exportacion-20261106` | 9b1e7c4 | 12d0984 | 12 |
| `feature/claude-vp-bitacora-20261106` | d79bb5e | 12d0984 | 12 |
| `hotfix/claude-formulario-forasteros-20261106` | 3d3683f | origin/main b97336b (FF) | 12 |
| `feature/claude-form-forasteros-20261106` | 71bd86e | 9201592 | 7 — **no se integra**: `git cherry` confirma que sus 7 commits están dentro del hotfix |
| `demo/claude-video-funcionalidades-20261106` | d754f75 | 9201592 | fuera de alcance (no se publica) |

- `origin/main` b97336b: la base solo le falta el merge commit del PR #21 (contenido ya incluido; merge limpio).
- `origin/develop` 7e1b11e: la base está **7 commits detrás** de develop y 452 por delante (no 615). Esos 7 son el
  PR #22 (dependabot, actions fijadas por SHA, emulador de pruebas en **8385** porque 8380 lo ocupa el contenedor
  ajeno). develop y main divergen entre sí (main 423 / develop 124 propios), pero la integración ya contiene todo
  main y todo develop salvo esos 7.
- Las 6 ramas de etapa 2 no tienen 794592b ni 9349306 (las dos últimas de venta-servidor): se integran después de
  venta-servidor y no chocan con él (merge-tree limpio en los 6 casos).

## 1. Conflictos simulados (orden propuesto, secuencial)

| Paso | Merge | Conflictos (archivo) |
|---|---|---|
| 1 | origin/develop | `.github/workflows/ci-cd.yml`, `app/tests/reglas/{firestore,inscripciones,reservas}.rules.test.js` |
| 2 | hotfix formulario (≙ main nuevo) | ninguno textual — **rompe la copia compartida** (ver §2.1) |
| 3 | reglas-certificacion | ninguno |
| 4 | auth-exchange | ninguno |
| 5 | venta-servidor | `ci-cd.yml`, `app/firebase.test.json` |
| 6 | permisos-granulares | `ci-cd.yml`, `app/src/hooks/useAuth.js` |
| 7 | equivalencia-procedencia | `functions/scripts/copiarCompartido.mjs`, `functions/src/index.js`, `tests/unit/compartidoFunciones.test.js` |
| 8 | catalogo-sectores | `firestore.rules`, `copiarCompartido.mjs`, `index.js`, `src/lib/funcionesCliente.js` (add/add), `compartidoFunciones.test.js` |
| 9 | plantillas-feria | `firestore.rules`, `copiarCompartido.mjs`, `index.js`, `GestionFerias.jsx`, `Historial.jsx`, `funcionesCliente.js` (add/add), `appCheckEnterprise.test.js`, `compartidoFunciones.test.js` |
| 10 | reportes-exportacion | `copiarCompartido.mjs`, `index.js`, `GestionUsuarios.jsx`, `compartidoFunciones.test.js` |
| 11 | bitacora | `ci-cd.yml`, `firestore.indexes.json`, `copiarCompartido.mjs`, `index.js`, `Historial.jsx`, `funcionesCliente.js` (add/add), `appCheckEnterprise.test.js`, `compartidoFunciones.test.js`, `tests/unit/funcionesCliente.test.js` (add/add) |

`app/firebase.json`: lo tocan venta-servidor y las 6 de etapa 2, pero ninguna lo cambia respecto de 12d0984 → sin
conflicto. `permisos.js` no choca textualmente (solo lo crea permisos-granulares): el trabajo es semántico (§2.3).

## 2. Reglas de resolución

### 2.1 Copia compartida y conteo (`copiarCompartido.mjs`, `compartidoFunciones.test.js`) — BLOQUEANTE oculto
- El hotfix hace que `src/lib/inscripcion.js:13` importe `./comunasChile.js`, que en su línea 15 importa
  `../data/comunas-chile.json`. `inscripcion.js` está en el cierre porque `fichaRut.js:11` y `ventaForm.js:7` lo
  importan. Resultado: `cierreCompartido` lanza «importa "../data/comunas-chile.json", que no es un archivo
  relativo de src/lib» → la copia, el test y el deploy de funciones quedan rotos. Sin conflicto textual, no se ve.
- Corrección (código nuevo, con test): crear `src/lib/rutContacto.js` puro con `normalizarRut`, `formatearRut`,
  `normalizarTelefono`, `validarEmail` (y sus auxiliares privados), movidos tal cual desde `inscripcion.js`, que los
  importa y **re-exporta** (no cambia la API para `GestionPuestos`, `FormularioInscripcion`, etc.). `fichaRut.js` y
  `ventaForm.js` importan de `./rutContacto.js`. El cierre deja de contener `inscripcion.js`.
- `ENTRADAS` = unión: las 11 base + `permisos.js`, `usuarioAdmin.js`, `equivalenciasProcedencia.js`,
  `catalogoSectores.js`, `plantillaFeria.js`, `tarifas.js`, `reporteVentas.js`, `reporteExportacion.js`,
  `tiposEvento.js` (20).
- Cierre calculado sobre la unión con la corrección: **27 archivos** (agendaPagos, catalogoSectores, comprador,
  configuracionFeria, csv, cupoDiario, equivalenciasProcedencia, estadoPuesto, fichaRut, grillaPuestos, inscritos,
  jornadaDia, nombreUsuario, permisos, personas, plantillaFeria, precioDinamicoFeria, precioVenta,
  reporteExportacion, reporteVentas, rutContacto, sectores, tarifas, tiposEvento, topeVenta, usuarioAdmin,
  ventaForm). Las ramas decían 17/18/19: **no se suman**. En el test: lista fija de dependencias con
  `rutContacto.js` en lugar de `inscripcion.js`, más los `toContain` de plantillas, y `toHaveLength(27)` solo
  después de confirmarlo con `node -e` sobre `cierreCompartido`.
- Tras cada merge que toque `src/lib`: `npm --prefix app/functions run copiar-compartido` y commitear
  `app/functions/compartido/` (el test compara sha256 y que no sobre nada).

### 2.2 `app/functions/src/index.js`
- Unión de exports: `registrarVenta`, `adminGuardarUsuario`, `adminGuardarEquivalencias`, `adminGuardarSectores`,
  `adminGuardarPlantilla`, `adminCrearFeriaDesdePlantilla`, `reporteVentas`, `reporteExportar`,
  `bitacoraConsultar`, `bitacoraExportar` (10).
- Cuatro ramas declaran `const EXIGIR_MFA = defineBoolean("EXIGIR_MFA", …)`: **una sola** declaración y un solo
  `opcionesAdmin` (el de plantillas/bitácora) para equivalencias, sectores, plantillas y bitácora. Se mantienen
  aparte `VENTAS_EXIGIR_MFA`, `ADMIN_EXIGIR_MFA` (documentado en `docs/venta-servidor.md` de permisos) y
  `REPORTES_EXIGIR_MFA` (el alcalde no tiene segundo factor). Una sola `const db = getFirestore()`.
- Cada `export const X = onCall(` conserva literalmente sus opciones (región, App Check, cors, timeout, memoria,
  maxInstances): `bitacoraDespliegue.test.js` lo comprueba con regex. Imports arriba, ordenados por módulo.
- Cabecera: unir los párrafos de documentación de cada rama.

### 2.3 `permisos.js` / `GestionUsuarios.jsx` / `exportar_contacto`
- `GestionUsuarios.jsx`: gana permisos-granulares (imports de `usuarioAdmin`, `DESCRIPCION_PERMISOS`, `funciones.js`,
  `funcionesCliente.js`); **se elimina** `PERMISOS_DISPONIBLES` de reportes. El badge `exportar_contacto` del mapa
  de etiquetas (lo trae reportes) se conserva (merge automático).
- `permisos.js`: `PERMISOS` agrega `"exportar_contacto"` al final (9); `DESCRIPCION_PERMISOS` agrega
  `{ id: "exportar_contacto", label: "Exportar contacto", descripcion: "Exportar nombre, teléfono y correo de compradores en los reportes (con motivo y registro en el Historial)" }`
  (sin `requiereCodigo`). Sin esto `validarPermisos` → `adminGuardarUsuario` rechaza el permiso con «Permiso
  desconocido.». `ACCIONES` agrega `exportar_contacto_reportes: accion("Exportar datos de contacto en reportes", ["admin"], "exportar_contacto")` (16).
- Tests: `permisos.test.js` («nueve permisos», etiquetas, `ACCIONES` 16); `docs/PERMISOS-POR-ROL.md` regenerado con
  `tablaPermisosMarkdown()`; `reportesPantalla.test.js:178-181` lee el id en `src/lib/permisos.js` y el badge en
  `GestionUsuarios.jsx`.

### 2.4 `app/src/lib/funcionesCliente.js` (add/add en 4 ramas) y su test
- Base: versión de catalogo-sectores (valida nombre, `timeout` por llamada, caché `nombre:timeout`,
  `funcionesActivas(env)`, `__reiniciarFunciones`, errores normalizados con `.codigo`/`.details`).
- Cambio obligatorio: comprobar App Check **en cada llamada**, antes de crear el llamable (el test de bitácora
  «sin App Check fuera del emulador no llama» falla con la versión de sectores, que solo lo mira al crear la
  instancia).
- Agregar de plantillas `mensajeDeErrorFuncion` y `nuevaClaveIdempotencia`. `CopiarFeria.jsx` pasa
  `{ timeout: 60000 }` (sus funciones tienen `timeoutSeconds: 60`); `ConsultaBitacora` ya pasa 120000 al exportar.
- `tests/unit/funcionesCliente.test.js`: un archivo con los dos `describe` (sectores y bitácora), cada uno con sus
  propios mocks vía `vi.hoisted`; si los mocks se pisan, dos archivos (`funcionesCliente.test.js` y
  `funcionesClienteBitacora.test.js`). `funciones.js` (permisos) y `funcionesActivas.js` (reportes) quedan: deuda
  anotada, no se unifican en esta integración.

### 2.5 `app/firestore.rules`
- Campos protegidos de la feria: `'ventaServidor', 'equivalenciasProcedencia', 'sectoresVersion'` (comas
  correctas) y ambas funciones (`equivalenciasIntactas`, `sectoresDelServidorIntactos`); en los dos `update`:
  `&& ventaServidorIntacto() && equivalenciasIntactas() && sectoresDelServidorIntactos()`.
- **Decisión D1 (tipos que escribe el servidor):** sectores y plantillas metieron `sectores_actualizados` y
  `plantilla_guardada` en `tipoHistorialValido` (escritura del navegador), pero solo los escriben funciones con Admin
  SDK. Bitácora establece que esos tipos no se aceptan desde el cliente (ADR-001). Regla: **se quitan de
  `tipoHistorialValido`**, también la clave `plantillaId` y su `valorTexto` en la validación de `detalles` (cuesta
  expresiones en el camino de venta, que ya está sobre presupuesto). Se invierte la aserción de
  `catalogoSectoresContrato.test.js:14` (la regla NO lo acepta; el catálogo lo marca `servidor`) y la `:15` pasa a
  leer `filtros` (con bitácora los tipos del grupo ya no están escritos en `Historial.jsx`). Esos tests dicen «no
  modificar sin el arquitecto»: este plan es esa autorización.
- `match /operaciones_admin/{operacionId}` lo agregan sectores y plantillas: queda **un** bloque.
- Resto: unión. Usuarios (`usuariosPorServidor`, `configuracion/funciones`), `plantillas_feria`,
  `operaciones_admin` y las colecciones de equivalencias/sectores, tal cual.

### 2.6 `Historial.jsx` + `tiposEvento.js`
- Gana la estructura de bitácora (catálogo `lib/tiposEvento.js`, `tipoConfig` derivado, `configTipo` con
  `esTipoEvento`, filtros por grupo). Se descartan `TIPOS_SOLO_SERVIDOR` de reportes y las entradas manuales de
  sectores y plantillas.
- `TIPOS_EVENTO` (escritor `servidor`): `sectores_actualizados` (reemplaza el marcador `sectores_modificados`,
  que nadie escribe), `plantilla_guardada`, `equivalencias_procedencia_modificadas` (grupo ferias),
  `reporte_exportado` (grupo auditoria) — más sus íconos en `ESTILO_TIPO`.
- Tests: `tiposEvento.test.js:21` `SOLO_SERVIDOR` con los 7 tipos servidor; `reportesPantalla.test.js:173-176`
  pasa a `tipoConfig.reporte_exportado.label === "Reporte exportado"` y `filtros(auditoria).tipos` `toContain`.

### 2.7 `GestionFerias.jsx`
- Se conserva `puede(perfil, "gestionar_usuarios")` (permisos) para el bloque que era `rol === "devs"`; el botón
  «Crear desde plantilla» y el aviso de plantillas entran con la condición `puede(perfil, "crear_feria")` en lugar
  de `rol !== "alcalde" && rol !== "vendedor"` (un admin sin «Gestión de Ferias» no ve un botón que el servidor
  rechazaría). Si `gestionFeriasCopia.test.js` usa un admin sin permisos, su fixture recibe `permisos: ["gestion_ferias"]`.

### 2.8 `.github/workflows/ci-cd.yml`
- Env del build: unión de `PUBLIC_API_AUTH_MODO`, `PUBLIC_EXIGIR_MFA_OPERADORES` (auth), `PUBLIC_VENTAS_SERVIDOR`,
  `PUBLIC_FUNCIONES_ACTIVAS` (una sola vez, con el comentario de bitácora).
- Job de test: «Instalar dependencias de funciones» + «Tests de funciones» tras `test:reglas`.
- Deploy, en orden: `verificarTarifas` → `preflightDatosReglas` (bloqueante) → deploy hosting+reglas → constancia
  → «Desplegar índices» (`DEPLOY_INDEXES`) → «Desplegar funciones» (`DEPLOY_FUNCTIONS`) → borrar credencial.
- develop: puerto **8385** en el chequeo del emulador; los SHA de actions de la integración (v7) ganan a los de
  develop (v4). `dependabot.yml` entra limpio.

### 2.9 Resto
- `firebase.test.json`: firestore en 8385 (develop) + `functions` (fuente) y emuladores `auth`/`functions` de venta-servidor;
  `grep -rn 8380 app/tests app/firebase.test.json .github` → todo a 8385 (salvo comentarios que expliquen el
  contenedor ajeno).
- Tests de reglas de develop (comentario del puerto): gana la línea de la integración (`const HOY = fechaCupo();`)
  + el comentario con 8385.
- `useAuth.js`: sin `firebaseSignOut` (auth-exchange: el operador sin MFA se queda para inscribirlo) y
  `limpiarFicha(setRol, setNombre, setFeriasAsignadas, setPuedeAutorizar, setPermisos, setMunicipioId)` (permisos).
- `firestore.indexes.json`: unión de arrays (puestos/puestos_extra de sectores + historial de bitácora); validar
  con `node -e 'JSON.parse(...)'`.
- `appCheckEnterprise.test.js`: excepción única `FormularioInscripcion.jsx`, `lib/firebase.js`,
  `lib/ventaServidorCliente.js`, `lib/funcionesCliente.js` con el comentario de bitácora.

## 3. Orden óptimo y por qué
1. **develop** primero: trae el puerto 8385 (sin él las reglas no corren en el host) y deja la integración
   contenedora de develop → el PR a develop será sin conflictos.
2. **hotfix** (≙ main tras su PR): así cada paso siguiente se prueba con el formulario nuevo.
3. reglas-certificacion → 4. auth-exchange (limpios; fijan la línea base de reglas en 0 fallos y el preflight).
5. **venta-servidor** + corrección `rutContacto` (aparece aquí la copia compartida).
6. permisos-granulares (tabla de permisos antes que reportes; `useAuth` antes que nadie dependa de `permisos`).
7. equivalencia → 8. catalogo-sectores (su `funcionesCliente` es la base) → 9. plantillas → 10. reportes.
11. **bitácora al final**: reescribe `Historial`; se resuelve una vez incorporando los tipos de 8-10.

## 4. Camino a develop y main
Historial de PRs: los releases van como `release/*` o `feature/*` → **main** (#9, #14-#21, merge commit); develop se
sincroniza aparte (#22 `bugfix/minimax-cve-2026-10-27` → develop, que integró origin/develop).
1. Hotfix: PR `hotfix/claude-formulario-forasteros-20261106` → main (FF sobre b97336b; merge commit). Despliega
   (hosting + reglas). Requiere la autorización del owner del gate de main (`AUTORIZAR_MAIN=1`).
2. Integración: rama `release/ferias-front-20261106` creada desde el resultado del plan (ya contiene develop,
   main+hotfix y todo lo demás). PR → **main** con merge commit (no squash: preserva ancestros y deja el sync trivial).
3. PR `release/ferias-front-20261106` → **develop**: sin conflictos (contiene develop completo). No usar
   `--delete-branch` (memoria: así se borró develop en otros repos).
4. Si main avanzó entre medio: merge de origin/main en la release antes de los PR, nunca rebase.
5. Despliegue con banderas apagadas: `PUBLIC_FUNCIONES_ACTIVAS`, `PUBLIC_VENTAS_SERVIDOR`, `DEPLOY_FUNCTIONS`,
   `DEPLOY_INDEXES` en false/ausentes; `usuariosServidor` sin crear. Activar Blaze, funciones e índices es un paso
   posterior con su propio runbook.
- Publicación (push/PR) de un repo municipal: necesita autorización explícita de César (regla del 27-oct). El
  constructor trabaja solo en local.

## 5. Checklist post-merge (en el worktree de integración, con `emu-exec.sh` / `funciones-emu.sh` y flock)
- [ ] `cd app && npm ci && npm --prefix functions ci`
- [ ] `npm --prefix app/functions run verificar-compartido` → sin diferencias; cierre = 27.
- [ ] `cd app && npm run test:unit` → 0 fallos.
- [ ] Reglas: `emu-exec.sh firestore "vitest run tests/reglas --no-file-parallelism"` → **0 fallos** (incluye los
      `*Presupuesto*` y `preflightCoherencia`; la unión de equivalencias+sectores suma expresiones al `update` de feria).
- [ ] Funciones: `npm --prefix functions run test:unit` + `funciones-emu.sh` (`auth,firestore,functions`,
      `test:integracion`) → 0 fallos; los 10 exports cargan en el emulador.
- [ ] Build de producción con relleno de PR (`PUBLIC_*` de ci-cd.yml) → `npx astro build`;
      `test -f dist/index.html && test -f dist/inscripcion/index.html`; `node scripts/verificarBundle.mjs dist` → OK.
- [ ] Preflight: `node --test`/vitest de `preflightDatosReglas.test.js`; contra el emulador sembrado si hay semilla;
      en producción corre en el deploy (bloqueante, requiere lectura de Firestore de la cuenta de servicio).
- [ ] `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .` → salida 0.
- [ ] `git diff --check` y búsqueda de marcadores de conflicto (`^[<>=]{7}`) → nada.
