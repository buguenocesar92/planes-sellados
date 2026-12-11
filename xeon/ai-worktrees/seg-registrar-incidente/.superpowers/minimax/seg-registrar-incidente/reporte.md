# Reporte del constructor — seg-registrar-incidente

Seis tareas del plan, un commit por tarea (más un arreglo). Sin push. Verificación final: las seis, exit 0 (`verificacion.txt`).

## Desviaciones y notas (nada del plan quedó sin cumplir)

- **Commit extra `229e2642`**: el hook de seguridad señaló que el alcance (`AlcanceDeIncidentes`) se comprobaba DESPUÉS de crear. Pasó antes del alta (hoy `SoloOperacionDeLaCentral` ya lo frena en la ruta; es segunda línea).
- **Test 7 (segundo factor)**: en `testing` el MFA viene apagado; el test lo enciende (`muni-mfa.enabled`) y además comprueba que la ruta lleve el middleware `mfa`.
- **Test 8 (CSRF → 419)**: la suite desactiva `PreventRequestForgery` (`runningUnitTests`); el test enlaza una subclase que lo reactiva para esa ruta y comprueba el 419 de verdad.
- **Rojo de la Tarea 3**: la primera corrida con `--rojo` salió verde porque yo había implementado antes; se rehízo restaurando temporalmente los componentes originales (2 fallos reales) y luego se volvió a la versión con tema. El bloque verde de esa primera corrida queda en `verificacion.txt`.
- **Rojo de la Tarea 5**: los 3 tests de `Sala.registrarYAsignar` fallaron; los 3 de `ModalDeRegistro.asignar` pasaron ya en rojo porque el botón «Registrar y asignar» del modal se construyó en la Tarea 4 (Sala le pasaba `puedeAsignar={false}` hasta la Tarea 5).
- **`AccionesDeAtajos.registrar` es opcional**: la sala sólo lo pasa con `create_incidente`; sin él la tecla I no hace nada ni se come la tecla. Así los tests existentes de atajos no se tocaron.
- **Store**: `incidente/creado` ya no pisa una tarjeta que existe (la respuesta del POST trae la completa; el evento de Reverb, una delgada). No hay duplicados porque se indexa por id.
- **Tema `consola` y el pin**: el color del marcador de MapLibre (`#b91c1c`) es una opción de la librería y sigue siendo el de siempre; las clases no llevan hex ni `--sp-*`.
- **Tailwind**: `publico.css` y `consola.css` suman `@source '../js/geo/componentes'` (sin eso las clases de los componentes movidos no se generaban).
- **Ayuda**: además de la `I` en la leyenda, se agregó un tema «Registrar un aviso…» a `sala/ayuda.ts` (la guía queda en 6 temas, el tope) y una sección en `docs/manual/roles/operador.md`.
- **E2E de Playwright**: escrito, NO ejecutado (parada de diseño). Su limpieza borra sólo incidentes con el prefijo, nunca al usuario de la sesión (`borrarIncidentesDePrueba` de `sala-datos.ts` lo habría hecho). `tsc` del paquete `e2e/` no se corrió.
- Los WARN de Pest por el archivo de entorno faltante son el ruido conocido del worktree; 0 fallos.
- `universal-pattern-detector`: 0 ALTO, 0 MEDIO, 39 BAJO (olores de tamaño; los de `MapaConPin.tsx` y `Callejero.tsx` ya existían al moverlos).

## Pendientes del propio plan (fuera de alcance, anotados en `docs/PENDIENTE.md`)

- Validación jurídica del aviso verbal (P4).
- `CreateIncidente` de Filament sin operador ni bitácora (P7).
- Parada de diseño con César antes de integrar (capturas, E2E).

## Ronda 2 (revisión 1)

- Cambios 1-4 aplicados con sus tests (Sala.test, MapaConPin.tema.test, ModalDeRegistro.test): cierre/anuncio/foco al registrar sin asignar; textos del mapa por tema; `confirmaFuera` se reinicia al mover/quitar el pin, elegir calle y descartar borrador; «Antes» sin fecha no envía y pinta el error con `aria-invalid`.
- Observación: el filtro `AlcanceDeIncidentes::soloEmergencias` (commit `229e2642`) es una segunda línea hoy inalcanzable (`SoloOperacionDeLaCentral` ya frena la ruta) y sin test propio; se conserva a propósito.
- Re-verificado en `final`: tsc, Vitest (179 archivos / 1665 tests), red-team-fuzzer y universal-pattern-detector. Pest y PHPStan no se repitieron: el backend no cambió en esta ronda.
