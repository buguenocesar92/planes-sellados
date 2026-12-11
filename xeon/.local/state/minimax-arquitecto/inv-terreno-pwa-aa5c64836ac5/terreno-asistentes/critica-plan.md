Encontré 15 objeciones. Hay tres problemas de fondo: el backend del que depende la Tarea 2 no existe en la rama, el caso «Ajeno» no se puede producir con el código actual, y las Tareas 3 y 4 piden datos que esas pantallas no reciben. No pude abrir los `diseno/*.dc.html` porque el hook de entorno bloquea el Glob, así que no comprobé que los textos citados como literales sean los del diseño.

1. **El backend que se da por hecho no está en esta rama.** El plan dice que la base incluye `terreno-direccion-trabajo`, pero `routes/api.php:113-133` no tiene `PUT/DELETE /api/v1/direccion-de-trabajo` ni existe `app/Http/Controllers/Api/V1/DireccionDeTrabajoController.php`. Además, `ContextoInventarioData::para` (`app/Data/Terreno/Inventario/ContextoInventarioData.php:42-43`) sigue devolviendo `direccion = null` para la cuenta general, y `leerBootstrap` (`apiInventario.ts:80-122`) no lee `direccion_de_trabajo_id`.
   **Corrección:** añadir una «Precondición» antes de la Tarea 1: «`git log --oneline | grep -i direccion-de-trabajo` y `php artisan route:list --name=direccion-de-trabajo` deben devolver resultado; si no, escribir `bloqueo.md` y parar». Alternativa: reordenar para construir y mergear primero el plan backend.

2. **El caso «Ajeno» no se alcanza nunca con un código `MUNG-NNNNNN`.** `resolverLectura` (`resolverLectura.ts:61-67`) devuelve `{tipo:'activo', enIndice:false}` sin consultar al servidor cuando el texto ya es un código municipal. El plan dice «si hay un activo, pasa al 2», así que un código de otra dirección avanza a «Confirmar». El rechazo solo llega después, como 404 de la verificación, y el E2E de la Tarea 6 fallaría.
   **Corrección:** en el paso 1, cuando `tipo==='activo' && !enIndice`:
   - con señal, llamar `consultarLookup(codigo)`: `null` → texto «Ajeno»; si lanza → texto «Sin señal…»;
   - sin señal pero con bootstrap cargado → texto «Ajeno»;
   - sin señal y sin bootstrap → «Sin señal…».

   Hay que reescribir el test «inexistente en el índice sin red» con un `MUNG-` que no esté en el índice. Hoy es ambiguo: con texto no-`MUNG` y sin red, `resolverLectura` da `sin_conexion`, no «Ajeno».

3. **El envío de «Sí, es este» falla siempre.** El plan lo escribe como `cola.enviar({ruta: rutaVerificar(codigo), cuerpo: {client_uuid}})`, sin `descripcion`. `crearMutacion` (`colaInventario.ts:115-117`) lanza «Falta la descripción» y `enviar` devuelve `rechazada` («Esa acción no está permitida.»).
   **Corrección:** cada `enviar` de los asistentes debe llevar `descripcion` (p. ej. `Verificación de ${codigo}`, `Traslado de ${codigo}`) y un `client_uuid` nuevo con `uuidV4()`. El test debe afirmar `expect(enviar).toHaveBeenCalledWith(expect.objectContaining({ruta:'/api/v1/activos/MUNG-000001/verificar', descripcion: expect.stringContaining('MUNG-000001')}))`.

4. **«Reportar un problema» no tiene de dónde sacar los estados.** El bootstrap no trae estados (`apiInventario.ts:29-34`), e `InventarioController::escanear` (`:38-41`) no pasa props. Los estados solo llegan a la ficha, vía `OpcionesDeVerificacionData::estandar()` (`:71`).
   **Corrección:** permitir editar `InventarioController::escanear` para que pase `'opciones' => OpcionesDeVerificacionData::estandar()`, sumarlo a las rutas permitidas y testearlo en `InicioDeTerrenoTest` con `assertInertia(fn($p)=>$p->has('opciones.estados'))`.

5. **La tarjeta del paso 2 quedaría vacía.** `consultarLookup` devuelve solo el código (`apiInventario.ts:212-232`) y el índice solo mapea huella → código. Ni tipo, ni marca, ni modelo, ni «Debería estar en» salen de ahí, así que con la regla «si no viene no se pinta» la tarjeta tendría solo el código, contra el diseño aprobado «tal cual».
   **Corrección:** autorizar en `apiInventario.ts` una función nueva `consultarActivo(texto)` que devuelva `{codigo, tipoEquipo, marca, modelo, recintoNombre}` del primer `activos[]` del lookup, validado con los parsers tolerantes existentes y con su test. Si no, declararlo en «Fuera de alcance».

6. **El alta no enviaría marca, modelo ni serie, y el catálogo citado no existe.** `nuevaAlta` (`captura.ts:53-71`) solo manda `categoria`, `tipo_equipo`, `recinto_id`, `estado` y `cantidad`. Los pasos 2 y 3 se perderían en silencio, aunque `GuardarActivoRequest:59-61` sí acepta `marca`, `modelo` y `serial_fabricante`. Además, `nuevaAlta` exige una `Ronda` que el asistente no tiene. Y «categorías y tipos del `catalogo` del bootstrap» no existe: lo que hay es `captura.tipos` / `captura.categoria` de `CapturaData` (`:19-22`, solo «Mobiliario»).
   **Corrección:**
   - `lib/asistentes/alta.ts` arma su propia `NuevaMutacion`: `{ruta: RUTA_ALTA, cuerpo:{categoria: captura.categoria, tipo_equipo, marca|null, modelo|null, serial_fabricante|null, recinto_id, cantidad:1}, archivo: foto, descripcion:'Alta de 1 × '+tipo}`;
   - el test afirma esas claves exactas en `cuerpo`;
   - el paso 1 usa `usePage().props.captura.tipos`;
   - decir explícitamente qué pasa si los seis íconos del diseño no calzan con `Escritorio…Otro`.

7. **El paso de departamento invoca una función que no existe y otra que no se usa.**
   - `useInventarioLocal` no expone ninguna función para volver a pedir el bootstrap (`useInventarioLocal.ts:163` solo devuelve `{bootstrap, ronda, cargando, fijarRonda}`). La recarga ocurre sola porque el efecto depende de `direccionFija` (`:141`).
   - `apiInventario.ts` usa axios, no `fetch`.

   **Corrección:** «PUT con `axios.put('/api/v1/direccion-de-trabajo', {direccion_id})` (axios ya manda `X-XSRF-TOKEN`); con 204, `router.reload({only:['inventario']})`. El cambio de `inventario.direccion.id` vuelve a disparar la descarga en `useInventarioLocal`; no se toca el hook». Test: mockear `descargarBootstrap` y afirmar que se llama dos veces.

8. **La pantalla de «cambiar» departamento queda a criterio del constructor.** «Ruta de cliente o modal; elegir la más simple» deja la decisión a quien no debe tomarla.
   **Corrección:** fijarlo. Por ejemplo, «`Inicio.tsx` monta `<PasoDepartamento>` dentro de `Asistente` con estado local `cambiando`; al terminar vuelve a `cambiando=false`. Sin ruta nueva». Con su test.

9. **La Tarea 1 enlaza una ruta que se crea recién en la Tarea 5.** «Revisar una sala» apunta a `terreno.auditorias.asistente`, y `ruta()` (Ziggy, `config/ziggy.php:78-81`) lanza con un nombre que no existe.
   **Corrección:** crear la ruta `GET /terreno/auditorias` en la Tarea 1, o pintar esa acción recién en la Tarea 5 y mover su caso de test a la Tarea 5.

10. **`GET /terreno/auditorias` queda sin autorización.** Con «el mismo middleware que `auditorias.checklist`», cualquier cuenta con segundo factor, incluso sin rol de inventario, recibe 200. Además, `ChecklistDeSalaController` (`:27`) exige `string $recinto` y `ChecklistDeSalaData` no es nullable. Tampoco está nombrado el «test existente» del controlador, y ni el controlador ni su test figuran en «Rutas permitidas».
   **Corrección:**
   - `->can('viewAny', Activo::class)` en la ruta nueva;
   - un método aparte `ChecklistDeSalaController::asistente()` que hace `Inertia::render('Terreno/Inventario/Checklist', ['checklist' => null])`;
   - nombrar el archivo de test;
   - sumar ambos a «Rutas permitidas»;
   - tests: `Roles::USUARIO` → 403 y auditor → 200.

11. **El asistente de sala reimplementaría lógica que ya existe en `useChecklist`.** El plan pide componer `armarLote`, `mutacionDeLote` y «el cierre de `apiInventario`», pero esa función de cierre no existe (solo `rutaCerrarAuditoria`). La orquestación de abrir, fusionar, lotes y cierre ya vive en `hooks/useChecklist.ts:63-67`.
   **Corrección:** «el paso 2 en adelante monta un hijo `key={recintoId}` que usa `useChecklist(recinto, cola.enviar)`. Un código de la lista → `marcar(id,'presente')`. Vistos = `resumen.revisados`, Faltan = `resumen.sin_revisar`. Enviar = `enviarAhora()` y luego `cerrar(cola.pendientes)`. Mapear `enviada` → «Revisión enviada.», `encolada` → el texto de la cola, `rechazada` → alerta». Además, con `motivoParaNoCerrar` bloqueando sin señal (`checklist.ts:322-324`), el texto «queda en el teléfono» solo aplica a `encolada`; hay que decirlo.

12. **Los E2E existentes se rompen y el constructor no puede corregirlos.** `e2e/tests/terreno-inventario.spec.ts:17-21` espera que escanear navegue a la ficha y que exista el botón «Buscar» después de «Código o serial». El asistente lo reemplaza. Esos archivos no están en «Rutas permitidas», y el constructor tiene prohibido correr Playwright, así que lo vería recién en la CI.
   **Corrección:** listar `e2e/tests/terreno-inventario.spec.ts` y `terreno-checklist.spec.ts` como editables, con los flujos nuevos (escribir código → «Paso 2 de 4», no la URL de la ficha).

13. **El botón del recorrido dentro del `<dialog>` modal no se vería.** El guion en línea (`components/terreno/onboarding.blade.php:25-36`) dispara driver.js con el clic, pero el diálogo sigue en la capa superior y tapa el recorrido.
   **Corrección:** «el `onClick` del botón cierra el diálogo (escribe la clave y devuelve el foco) en el mismo evento; el guion global arranca el tour». Test: al pulsarlo, `dialog.open === false` y se dispara `terreno:arrancar-tour`.

14. **El borrador en `localStorage` no tiene dueño.** `terreno.asistente.<clave>` es global en un teléfono compartido: la persona siguiente recupera el borrador de la anterior (recinto y código de otra dirección), y `cerrarSesion` (`CascaraTerreno.tsx:55-69`) no lo borra.
   **Corrección:**
   - clave `terreno.asistente.${userId}.${clave}`;
   - al recuperar, validar recinto y código contra el bootstrap vigente;
   - `cerrarSesion` borra todas las `terreno.asistente.*`;
   - sumar `CascaraTerreno` como archivo cuyo comportamiento cambia, con su test.

15. **Verificaciones no ejecutables o ambiguas.**
   - Tarea 6: «el typecheck que se usó en `terreno-pwa`» → escribir el comando exacto, `bash -c 'cd e2e && npm run typecheck'`. Para `--rojo`, usar un spec que todavía no existe: `test -f e2e/tests/terreno-asistentes.spec.ts`.
   - `@axe-core/playwright` ya está en `e2e/package.json:16`: quitar el «si no, se omite».
   - Tarea 1: precisar si `Inicio` va dentro de `CascaraTerreno`. Si va, la apertura automática de la bienvenida tiene que pasar por la misma instancia del «?» (por ejemplo una prop `bienvenidaInicial`), para no montar dos `<dialog>`.

CRITICA: OBJECIONES
