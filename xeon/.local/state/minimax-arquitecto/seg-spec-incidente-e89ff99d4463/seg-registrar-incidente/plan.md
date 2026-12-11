# seg-registrar-incidente — registrar un incidente desde la sala de la consola

Worktree del constructor: `/home/cesar/ai-worktrees/seg-registrar-incidente` (NUEVO; lo crea quien lanza la construcción, no este plan: `git -C /home/cesar/Dev/muni/seguridad-graneros fetch -q origin develop && git -C /home/cesar/Dev/muni/seguridad-graneros worktree add -b feature/registrar-incidente-sala /home/cesar/ai-worktrees/seg-registrar-incidente origin/develop`) · Rama: `feature/registrar-incidente-sala` desde `origin/develop` · Sin push.

Spec (manda sobre este plan en caso de duda): `docs/superpowers/specs/2026-11-30-registrar-incidente-en-sala-design.md`, hoy en la rama local `feature/spec-registrar-incidente` (worktree `/home/cesar/ai-worktrees/seg-spec-incidente`). Si no está en el worktree del constructor, leerlo desde esa ruta; no reescribirlo.

## Reglas para el constructor

- Trabajar SOLO en `/home/cesar/ai-worktrees/seg-registrar-incidente`. Sin push, sin PR, sin merge.
- No subir `CARGA_MAX_TRABAJOS` ni ninguna variable `CARGA_*`. Un trabajo pesado a la vez, siempre por `~/bin/carga-segura`.
- Comandos en primer plano (nada de `&`, `nohup` ni segundo plano).
- Si un comando de verificación falla, corregir el código y repetir el comando IDÉNTICO; no cambiarlo, no acotarlo, no saltarlo.
- Sin `vendor/` o sin `node_modules/`: `~/bin/carga-segura seg-regin-composer -- composer install --no-interaction --prefer-dist` y `npm ci`. Nunca editar `vendor/`.
- Tipos TS: se generan desde las Data classes con `npm run types:generate`; nunca editar `resources/js/consola/types/generated.d.ts` a mano. Eloquent nunca viaja al cliente sin Data class.
- TDD por tarea: test rojo (`--rojo`) → mínimo → verde → commit local con `git commit --only -m "<mensaje>" -- <rutas>`. Mensajes en español. NUNCA `Co-Authored-By` ni atribución a IA.
- No tocar la skill del arquitecto, `verificar.sh`, `seg-test.sh` ni los tests existentes para hacerlos pasar. Los tests públicos de `Callejero` y `MapaConPin` no se editan.
- Vitest y tsc se corren desde la raíz del worktree.
- Molde de verificación (V): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente <N> [--rojo] '<comando>'`.
- Molde Pest (P): `~/bin/carga-segura seg-reginc-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-registrar-incidente <tests>`.

## Diagnóstico

- No existe alta de incidentes en la consola: `routes/consola.php:98-135` solo tiene acciones sobre un `{incidente}` existente; `AccionesDeSalaController.php:55` en adelante opera sobre incidentes ya creados.
- El alta de Filament (`app/Filament/Resources/Incidentes/Pages/CreateIncidente.php:25-32`) solo emite `IncidenteCreado`: no guarda `registrado_por_user_id` ni bitácora. Queda FUERA de este plan (decisión P7).
- Molde del servicio: `app/Services/Despacho/RegistroDePanico.php:53-133` (transacción `attempts: 3`, `Incidente::create` con `registrado_por_user_id` en :95, `activity('despacho')` en :99-103, `AvisoEnVivo::intentar(IncidenteCreado::dispatch)` en :113-116).
- El folio se toma en `creating` (`app/Models/Incidente.php:199-209`) y ninguna lectura puede ir antes dentro de la transacción (error 1020 con `innodb_snapshot_isolation`). `folio` no es fillable (:119-123). Nombre y teléfono van con `EncryptedSeguro` (:185-186). `Incidente` no usa `LogsActivity`.
- Estado: la denuncia ciudadana nace `SinConfirmar` (`app/Services/Publico/RegistroDeDenunciaCiudadana.php:193`); `Despachador::asignar` (`app/Services/Despacho/Despachador.php:83`) exige `Pendiente`. Acá nace `Pendiente` (P1).
- Permiso: `IncidentePolicy::create` → `create_incidente` (`app/Policies/IncidentePolicy.php:34-37`); lo tienen operador y supervisor (`database/seeders/RolesSeeder.php:129,230,237`), jefatura no (:253). Sin cambios en el seeder (P9).
- Limitador `consola` 120/min por usuario: `app/Providers/AppServiceProvider.php:746-754`. Falta uno propio del alta.
- La sala ya pinta el incidente nuevo por evento: `app/Events/IncidenteCreado.php:40-80` (canal privado `central`, sin PII) y `resources/js/consola/sala/store.ts:436` (`incidente/creado`).
- Calles: `Calle::sugerencias` (`app/Models/Calle.php:133-144`) es local; `SugerenciasDeDireccion::para` (`app/Services/Publico/SugerenciasDeDireccion.php:41-86`) sale a Photon si hay menos de 3: NO se usa en la consola (P3).
- Teléfono chileno: la validación vive privada en `app/Http/Requests/RegistrarDenunciaRequest.php:209-214` (`TelefonoChileno::normalizar`); se reutiliza `TelefonoChileno`, no se copia la expresión.
- Componentes de ubicación atados a lo público: `resources/js/publico/components/denuncia/Callejero.tsx` (10 usos de `--sp-*`) y `MapaConPin.tsx` (6); funciones puras ya compartidas en `resources/js/geo/pinEnMapa.ts`. Consumidores públicos: `Formulario.tsx`, `Emergencia.tsx`, `publico/ubicacion/UbicacionMapa.tsx`.
- UI: barra `resources/js/consola/components/sala/BarraDeSala.tsx:48-59` (props opcionales como `alBuscar`); atajos `resources/js/consola/sala/atajos.ts:28-42` (la `i` está libre) y leyenda :45-59; cableado en `resources/js/consola/pages/Sala.tsx:228` (`instalarAtajos`) y :307 (`alBuscar`); modal `components/ui/Modal.tsx:29-45`; cliente `sala/api.ts:78` (`pedir`); `lib/permisos.ts:36` (`usePermiso`); `components/sala/ModalDeAsignacion.tsx:73`.
- Rutas nuevas deben entrar una a una en `config/ziggy.php` (`tests/Feature/Consola/ZiggyListaBlancaTest.php:152`) y tener puerta (`tests/Feature/Consola/ConsolaExigeAutorizacionTest.php`).

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? Sí: Observer (https://refactoring.guru/es/design-patterns/observer), ya en uso en `IncidenteCreado` con sus listeners y la sala escuchando por Reverb; el alta nueva solo emite ese mismo evento. No se agrega ningún patrón nuevo: el servicio de alta es una clase sin estado con el molde de `RegistroDePanico`.

## Tarea 1 — Backend del alta: ruta, policy, throttle, servicio, Data, evento, bitácora e idempotencia

Archivos nuevos: `routes/consola/registro.php` (requerido desde `routes/consola.php` junto a los demás `require`), `app/Http/Controllers/Consola/RegistrarIncidenteController.php` y `OpcionesDeRegistroController.php` (invocables), `app/Http/Requests/Consola/RegistrarIncidenteRequest.php`, `app/Data/Consola/Sala/RegistroDeIncidenteData.php`, `OpcionesDeRegistroData.php`, `TipoParaRegistrarData.php`, `app/Services/Despacho/RegistroDeIncidenteEnSala.php`. Editar: `config/ziggy.php`, `app/Providers/AppServiceProvider.php`, `generated.d.ts` (solo vía `npm run types:generate`).

Contrato:
- `POST /consola/sala/incidentes` → `consola.sala.registrar`, con `throttle:registro-de-incidente` (`Limit::perMinute(20)->by('registro:'.$usuario->getAuthIdentifier())`). `GET /consola/sala/registro/opciones` → `consola.sala.registro.opciones`.
- Ambos: `Gate::authorize('create', Incidente::class)` como primera línea. El `FormRequest::authorize()` devuelve `true`.
- Reglas (spec §4): `origen` en `llamada|whatsapp|presencial|radio|otro`; `tipo_incidente_id` existente, activo y distinto de `TipoIncidente::CODIGO_PANICO_PATRULLA`; `prioridad` enum; `descripcion` 5–2000; `direccion` máx. 255, obligatoria si no hay punto; `latitud`+`longitud` juntos o ninguno, dentro de `LimiteComunal::contiene()` o con `fuera_de_comuna=true`; `calle_id` opcional `exists`; `ocurrido_en` opcional, no futuro y no anterior a 7 días (vacío = ahora); `reportado_por` opcional máx. 120; `reportante_telefono` opcional máx. 20 validado con `TelefonoChileno::normalizar`; `clave_de_envio` `uuid` obligatoria.
- El servicio arma el arreglo campo a campo (nunca `$request->all()`): fija `estado => Pendiente`, `registrado_por_user_id` desde la sesión y `origen_ubicacion` (`MarcadaEnMapa` si el cliente dice que marcó el pin con `punto_marcado=true`, `Geocodificada` si el punto viene del centro de la calle, `SinPrecisar` sin punto). No acepta `turno_id` (P2).
- Servicio: resolver tipo y límite comunal ANTES de la transacción; `DB::transaction(..., attempts: 3)` con `Incidente::create` como PRIMERA operación y luego `activity('despacho')->performedOn()->causedBy($autor)->withProperties(['origen','prioridad','tipo_incidente_id','origen_ubicacion','fuera_de_comuna','con_informante'])->log('incidente_registrado_en_sala')`; fuera de la transacción `AvisoEnVivo::intentar(fn () => IncidenteCreado::dispatch($incidente), ...)`.
- Idempotencia: llave `registro-sala:{userId}:{uuid}`. Bajo `Cache::lock` de esa llave: si la caché ya tiene un id de incidente, devolver ese incidente con `200` sin crear, sin bitácora y sin evento; si no, crear y guardar el id 10 minutos, `201`. Si la caché falla, registrar igual y `Log::warning` sin PII.
- Respuesta: `{ incidente: IncidenteDeSalaData }` (misma carga de relaciones que `AccionesDeSalaController::responder`). `opciones`: `OpcionesDeRegistroData` con tipos activos sin pánico (`id`, `nombre`, `grupo`, `prioridad_sugerida`), canales permitidos con su etiqueta y prioridades.

Tests de aceptación — `tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php`:
1. `registra un incidente pendiente con folio, canal y operador`: 201; fila con `estado=pendiente`, folio no nulo, `origen=llamada`, `registrado_por_user_id` = usuario.
2. `deja una entrada de bitacora despacho sin datos personales`: una `Activity` `incidente_registrado_en_sala` cuyo JSON de propiedades no contiene nombre, teléfono, dirección ni descripción enviados.
3. `emite IncidenteCreado una sola vez y sin datos del informante`: `Event::fake`; un despacho; `broadcastWith()` sin `reportado_por` ni teléfono.
4. `niega el registro a quien no tiene create_incidente`: 403 con `access_panel_admin` y `despachar_incidente` presentes; cero incidentes.
5. `jefatura no puede registrar`: rol jefatura sembrado con `RolesSeeder` → 403.
6. `niega el registro a gestion de riesgo`: 403 por `SoloOperacionDeLaCentral`.
7. `exige sesion y segundo factor`: sin sesión redirige al ingreso; sin segundo factor superado no llega al controlador; cero incidentes.
8. `rechaza el pedido sin token csrf`: 419.
9. `ignora estado folio turno y registrado_por_user_id enviados por el cliente`: se crean con los valores del servidor.
10. `rechaza los canales camara y ciudadano`: 422 en `origen`.
11. `rechaza el tipo panico de patrulla y los tipos inactivos`: 422 en `tipo_incidente_id`.
12. `acepta el registro sin informante y no guarda rut`: 201; `reportado_por`, teléfono y `reportante_rut_norm` nulos aunque se envíe un RUT.
13. `guarda cifrados el nombre y el telefono del informante`: el valor crudo de la columna (`DB::table`) no contiene el texto; el modelo lo devuelve en claro.
14. `rechaza un telefono que no es chileno`: 422 en `reportante_telefono`.
15. `exige direccion o punto en el mapa`: 422.
16. `rechaza un punto fuera de la comuna sin confirmacion y lo acepta confirmado`: 422 y luego 201 con `fuera_de_comuna=true`.
17. `marca la procedencia de la ubicacion segun como se indico`: tres casos → `marcada_en_mapa`, `geocodificada`, `sin_precisar`.
18. `usa ahora si no se indica cuando ocurrio y rechaza una fecha futura`.
19. `devuelve el mismo incidente si se repite la clave de envio`: segundo POST 200, mismo id, un solo folio, una sola bitácora, un solo evento.
20. `la clave de envio de otro usuario no devuelve su incidente`: otro operador con el mismo uuid crea uno distinto.
21. `limita los registros por minuto y responde 429 con retry-after`: el pedido 21 del mismo usuario.
22. `el incidente registrado se puede asignar con el despachador`: `Despachador::asignar` lo deja `asignado`.
`tests/Feature/Consola/OpcionesDeRegistroTest.php`: 23. `lista solo tipos activos y sin panico, con su prioridad sugerida`; 24. `ofrece solo los cinco canales de la sala`; 25. `niega las opciones sin create_incidente`.
`tests/Unit/Services/RegistroDeIncidenteEnSalaTest.php`: 26. `no consulta la base antes de tomar el folio dentro de la transaccion` (primer query de la transacción es el del contador de folio, con `DB::listen`); 27. `revierte el incidente si falla la bitacora`.
Además deben seguir verdes con las rutas nuevas: `ZiggyListaBlancaTest`, `ConsolaExigeAutorizacionTest`, `FronteraDeLaConsolaTest`, `TiposGeneradosAlDiaTest`.

Verificación:
- Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente 1 --rojo '~/bin/carga-segura seg-reginc-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-registrar-incidente tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php tests/Feature/Consola/OpcionesDeRegistroTest.php tests/Unit/Services/RegistroDeIncidenteEnSalaTest.php'`
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente 1 '~/bin/carga-segura seg-reginc-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-registrar-incidente tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php tests/Feature/Consola/OpcionesDeRegistroTest.php tests/Unit/Services/RegistroDeIncidenteEnSalaTest.php tests/Feature/Consola/ZiggyListaBlancaTest.php tests/Feature/Consola/ConsolaExigeAutorizacionTest.php tests/Feature/Consola/FronteraDeLaConsolaTest.php tests/Feature/Consola/TiposGeneradosAlDiaTest.php'`

Commit: `feat(sala): alta de incidentes desde la consola con bitácora e idempotencia`.

## Tarea 2 — Endpoint de calles solo con el callejero local

Archivos: `app/Http/Controllers/Consola/CallesDeLaSalaController.php` (invocable), ruta `GET /consola/sala/registro/calles` → `consola.sala.registro.calles` en `routes/consola/registro.php`, `app/Data/Consola/Sala/CalleSugeridaData.php`, `config/ziggy.php`, tipos regenerados.

Contrato: `Gate::authorize('create', Incidente::class)`; `q` string; responde `{ calles: CalleSugeridaData[] }` (`id`, `nombre`, `sector`, `lat`, `lng`, `fuente: 'callejero'`) SOLO desde `Calle::sugerencias()` (hay que pedir también `id`: ampliar la selección sin romper a los llamadores actuales); cabecera `Cache-Control: no-store, private`. Prohibido usar `SugerenciasDeDireccion`, `Geocodificacion` o `Muni\Shared\Geocoder`. Sin `Log::` ni `activity()`.

Tests — `tests/Feature/Consola/CallesDeLaSalaTest.php`:
1. `sugiere calles del callejero con su centro`: 200 y forma exacta.
2. `no sale a terceros aunque el callejero traiga pocas`: `Http::preventStrayRequests()` + `Http::fake()` y `Http::assertNothingSent()` con una sola calle coincidente.
3. `no registra lo tecleado`: cero filas nuevas en `activity_log` y `Log::spy()` sin llamadas.
4. `no sugiere con menos de tres letras`: lista vacía.
5. `niega las calles sin create_incidente`: 403.
6. `responde sin cache`.
7. `el controlador no depende del geocodificador` (test de arquitectura: el archivo no referencia `SugerenciasDeDireccion`, `Geocodificacion` ni `Geocoder`).
Regresión, sin editarlos: `tests/Feature/Publico/CallesPublicasTest.php`, `tests/Feature/Publico/EmergenciaCiudadanaTest.php`, `tests/Feature/Calles/CatalogoDeCallesTest.php` y `tests/Feature/CallejeroVersionadoTest.php` siguen verdes (la selección ampliada de `Calle::sugerencias` no cambia la respuesta pública ni la de Filament: `IncidenteForm.php:214`, `UbicacionEnGraneros.php:108`).

Verificación:
- Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente 2 --rojo '~/bin/carga-segura seg-reginc-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-registrar-incidente tests/Feature/Consola/CallesDeLaSalaTest.php'`
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente 2 '~/bin/carga-segura seg-reginc-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-registrar-incidente tests/Feature/Consola/CallesDeLaSalaTest.php tests/Feature/Consola/ZiggyListaBlancaTest.php tests/Feature/Consola/ConsolaExigeAutorizacionTest.php tests/Feature/Consola/TiposGeneradosAlDiaTest.php tests/Feature/Publico/CallesPublicasTest.php tests/Feature/Publico/EmergenciaCiudadanaTest.php tests/Feature/Calles/CatalogoDeCallesTest.php tests/Feature/CallejeroVersionadoTest.php'`

Commit: `feat(sala): sugerencias de calle solo desde el callejero local`.

## Tarea 3 — Componentes de ubicación compartidos, sin romper lo público

- Mover con `git mv` `Callejero.tsx` y `MapaConPin.tsx` a `resources/js/geo/componentes/`. En `resources/js/publico/components/denuncia/` quedan dos archivos de re-export (`export * from '@/geo/componentes/Callejero'`, ídem `MapaConPin`): los imports y los tests públicos NO se tocan.
- Prop nueva opcional `tema?: 'publico' | 'consola'` (por defecto `'publico'`): elige el juego de clases. `'publico'` deja el marcado y las clases EXACTAMENTE como hoy; `'consola'` usa los tokens de `resources/css/consola.css`, sin hex en TSX.
- `Callejero` acepta ya `fuente` opcional: no se cambia su contrato de datos.

Tests (Vitest):
1. `resources/js/geo/componentes/Callejero.tema.test.tsx`: `con tema consola no usa variables publicas` (ninguna clase con `--sp-`); `sin tema conserva las clases publicas` (snapshot de `className` del input igual al de hoy); `en consola mantiene el combobox accesible` (rol, `aria-expanded`, flechas y Enter eligen).
2. `resources/js/geo/componentes/MapaConPin.tema.test.tsx`: `con tema consola no usa variables publicas`; `las flechas siguen moviendo el pin y anunciandolo`.
3. `resources/js/geo/componentes/reexportes.test.ts`: `la ruta publica reexporta los mismos componentes` (identidad de referencia).
4. Sin editar y en verde: todos los `*.test.tsx` existentes de `resources/js/publico/components/denuncia/` y `resources/js/publico/ubicacion/`.

Verificación:
- Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente 3 --rojo '~/bin/carga-segura seg-regin-vitest -- npx vitest run resources/js/geo/componentes'`
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente 3 '~/bin/carga-segura seg-regin-vitest -- npx vitest run resources/js/geo resources/js/publico'`
- Tipos: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente 3 '~/bin/carga-segura seg-regin-tsc -- npx tsc --noEmit'`

Commit: `refactor(geo): callejero y mapa con pin compartidos entre lo público y la consola`.

## Tarea 4 — Modal de registro, botón en la barra, atajo I y borrador local

Archivos nuevos: `resources/js/consola/components/sala/ModalDeRegistro.tsx`, `resources/js/consola/sala/borradorDeRegistro.ts`, `resources/js/consola/sala/avisoAlInformante.ts` (constante única con el texto de spec §10 y el comentario «pendiente validación jurídica/César»). Editar: `BarraDeSala.tsx` (prop `alRegistrar?`), `atajos.ts` (`i: 'registrar'` en mapa, interfaz y leyenda), `pages/Sala.tsx` (estado del modal, acción del atajo, aplicar la respuesta al store), `lib/salir.ts` (borrar el borrador al cerrar sesión), `store.ts` solo si hace falta una acción para insertar el incidente devuelto sin duplicar con el evento.

Comportamiento (spec §3, §8, §9):
- Botón `<Boton variante="peligro">` «Registrar incidente» con icono, `<kbd>I</kbd>`, `aria-keyshortcuts="i"`, alto ≥ 44 px, antes de «Buscar»; solo con `usePermiso('create_incidente')`; en móvil conserva texto.
- Modal sobre `<Modal>`: `cerrarAlTocarElFondo={false}`, `primerFocoRef` en «Canal». Orden: Canal (radios, por defecto «Llamada» SIEMPRE, P6), Tipo (combobox filtrable agrupado), Prioridad (se precarga con `prioridad_sugerida` al elegir tipo; texto + icono), Dirección (`Callejero` `tema="consola"` contra `consola.sala.registro.calles`) + «Marcar en el mapa» (`MapaConPin` `tema="consola"`, diferido), Qué pasa (textarea con contador), Cuándo ocurrió (visible, por defecto «ahora», P8), Informante (`<details>` cerrado con el aviso verbal; nombre y teléfono).
- `Ctrl+Enter` envía. Todos los controles ≥ 44×44 px, con `<label>` y error en texto por `aria-describedby`.
- Envío con `pedir()` a `consola.sala.registrar` e incluye `clave_de_envio` (`crypto.randomUUID()` al abrir; se conserva hasta el éxito).
- Estados: opciones cargando (skeleton de altura final) y error con «Reintentar»; enviando (`aria-busy`, botones deshabilitados); 422 pinta cada error y enfoca el primero; 403/429/500/red → franja `role="alert"` y se conserva todo para reintentar con la MISMA clave.
- Éxito: cierra, inserta el incidente (indexado por `id`, el evento posterior no duplica), foco en la tarjeta nueva y región viva «Incidente {folio} registrado».
- Borrador: `localStorage` `sala.registro.borrador.{usuarioId}`, debounce 500 ms, todo en `try/catch`, caduca a 12 h, se borra al registrar, con «Descartar borrador» y al cerrar sesión. NUNCA incluye `reportado_por` ni `reportante_telefono` (P5): al recuperar vuelven vacíos. Al reabrir con borrador: aviso en texto «Recuperamos lo que estabas escribiendo» + «Descartar».
- `Esc`/«Cancelar» cierran sin preguntar y devuelven el foco al botón. Sin animación bajo `prefers-reduced-motion`.

Tests (Vitest):
- `resources/js/consola/sala/atajos.test.ts` (agregar): `la tecla i abre el registro`; `la i no actua con un modal abierto ni en un campo de texto`; `la i no actua con los atajos apagados`; `la leyenda incluye registrar incidente`.
- `resources/js/consola/components/sala/BarraDeSala.registrar.test.tsx`: `muestra el boton solo con create_incidente`; `el boton tiene nombre accesible y declara el atajo`; `sin alRegistrar no se dibuja`.
- `resources/js/consola/components/sala/ModalDeRegistro.test.tsx`: `pone el foco en canal y llamada viene elegida`; `precarga la prioridad sugerida del tipo y deja cambiarla`; `muestra cuando ocurrio con ahora por defecto`; `envia con ctrl+enter el cuerpo esperado con clave de envio`; `pinta los errores 422 en texto y enfoca el primero`; `ante un error de red conserva lo escrito y reintenta con la misma clave`; `muestra el aviso de 429 en una alerta`; `al registrar cierra, anuncia el folio y avisa al padre con el incidente`; `el informante viene cerrado y muestra el aviso verbal`; `muestra reintentar si las opciones no cargan y no deja enviar`; `cada campo tiene etiqueta`.
- `resources/js/consola/components/sala/ModalDeRegistro.borrador.test.tsx`: `guarda y recupera el borrador`; `nunca guarda el nombre ni el telefono del informante` (se inspecciona el JSON crudo); `borra el borrador al registrar`; `descartar borrador lo elimina`; `funciona si localStorage lanza`; `descarta un borrador vencido`; `no mezcla borradores de dos usuarios`.
- `resources/js/consola/lib/salir.test.ts` (crear o ampliar): `cerrar sesion borra el borrador de registro`.
- `resources/js/consola/sala/store.test.ts` (agregar): `no duplica la tarjeta cuando el evento llega despues de la respuesta`.
- `resources/js/consola/pages/Sala.test.tsx` (agregar): `la i abre el modal de registro`.

Verificación:
- Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente 4 --rojo '~/bin/carga-segura seg-regin-vitest -- npx vitest run resources/js/consola/components/sala/ModalDeRegistro.test.tsx resources/js/consola/components/sala/ModalDeRegistro.borrador.test.tsx resources/js/consola/components/sala/BarraDeSala.registrar.test.tsx'`
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente 4 '~/bin/carga-segura seg-regin-vitest -- npx vitest run resources/js/consola'`
- Tipos: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente 4 '~/bin/carga-segura seg-regin-tsc -- npx tsc --noEmit'`

Commit: `feat(sala): modal «Registrar incidente» con atajo I y borrador local`.

## Tarea 5 — «Registrar y asignar» encadenando el modal de asignación

- Botón secundario «Registrar y asignar» en el pie de `ModalDeRegistro`, solo con `usePermiso('despachar_incidente')`.
- Hace el MISMO `POST` de alta (sin `turno_id`); con el éxito cierra el registro y `Sala.tsx` abre el `ModalDeAsignacion` existente con `urlDePatrullas` = `consola.sala.patrullas` del incidente nuevo. Asignar o encolar usa las rutas y manejadores que la sala ya tiene. No se modifica `ModalDeAsignacion` salvo que un test lo exija.
- Si el operador cierra el modal de asignación o la asignación falla (409), el incidente queda `Pendiente` en el tablero y el foco va a su tarjeta. Sin cambios en el backend.

Tests (Vitest):
- `resources/js/consola/components/sala/ModalDeRegistro.asignar.test.tsx`: `no ofrece registrar y asignar sin permiso de despacho`; `registrar y asignar hace un solo alta y pide abrir la asignacion del incidente creado`; `si el alta falla no pide abrir la asignacion`.
- `resources/js/consola/pages/Sala.registrarYAsignar.test.tsx`: `tras registrar abre asignar patrulla sobre el incidente nuevo`; `al cancelar la asignacion el incidente sigue pendiente y recibe el foco`; `un 409 al asignar deja el incidente en el tablero y muestra el aviso`.
Pest (regresión del contrato, sin código nuevo): `tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php` test 22 y agregar 28. `el incidente recien registrado ofrece patrullas y se asigna por la ruta de la sala` (GET `consola.sala.patrullas` 200 y POST `consola.sala.asignar` 200 con `estado=asignado`).

Verificación:
- Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente 5 --rojo '~/bin/carga-segura seg-regin-vitest -- npx vitest run resources/js/consola/components/sala/ModalDeRegistro.asignar.test.tsx resources/js/consola/pages/Sala.registrarYAsignar.test.tsx'`
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente 5 '~/bin/carga-segura seg-regin-vitest -- npx vitest run resources/js/consola'`
- Pest: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente 5 '~/bin/carga-segura seg-reginc-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-registrar-incidente tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php'`
- Tipos: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente 5 '~/bin/carga-segura seg-regin-tsc -- npx tsc --noEmit'`

Commit: `feat(sala): «Registrar y asignar» abre la asignación del incidente nuevo`.

## Tarea 6 — E2E de accesibilidad, CHANGELOG y documentación

- `e2e/tests/consola-sala-registrar-incidente.spec.ts` (se escribe; se ejecuta en la parada de diseño, no en esta compuerta): `registra por teclado de punta a punta y la tarjeta aparece en pendientes`; `esc cierra y devuelve el foco; al reabrir recupera el borrador sin datos del informante`; `sin violaciones de axe con el modal abierto en claro y oscuro`; `los controles miden al menos 44 px y no hay scroll horizontal a 390 px`; `el registro no hace pedidos a otros origenes`. Con `reduced-motion`, sin WebGL real y cerrando el navegador siempre.
- `CHANGELOG.md`, sección `## [Sin publicar]` → `### Agregado`: una entrada en lenguaje de usuario (botón, canales, atajo I, borrador sin datos del informante, solo callejero local, texto del aviso pendiente de validación jurídica).
- Documentación: agregar el flujo a la doc de la consola/sala que `tests/Feature/DocumentacionAlDiaTest.php` vigile (leer ese test primero y seguir lo que exija); anotar en `docs/PENDIENTE.md` los dos pendientes: validación jurídica del aviso verbal y `CreateIncidente` de Filament sin operador ni bitácora.
- Ayuda de atajos: si existe guía (`AyudaDeAtajos.guia.test.tsx`), incluir la `I`.

Tests: `tests/Unit/ChangelogTest.php` y `tests/Feature/DocumentacionAlDiaTest.php` en verde; `resources/js/consola/components/sala/AyudaDeAtajos.test.tsx` y `AyudaDeAtajos.guia.test.tsx` en verde con `muestra el atajo I para registrar incidente` agregado.

Verificación:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente 6 '~/bin/carga-segura seg-reginc-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-registrar-incidente tests/Unit/ChangelogTest.php tests/Feature/DocumentacionAlDiaTest.php'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente 6 '~/bin/carga-segura seg-regin-vitest -- npx vitest run resources/js/consola/components/sala/AyudaDeAtajos.test.tsx resources/js/consola/components/sala/AyudaDeAtajos.guia.test.tsx'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente 6 '~/bin/carga-segura seg-regin-tsc -- npx tsc --noEmit'`

Commit: `docs(sala): registrar incidente en el registro de cambios, la guía y el E2E`.

## Verificación final

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente final '~/bin/carga-segura seg-reginc-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-registrar-incidente tests/Feature/Consola tests/Feature/Publico tests/Unit/Services tests/Unit/ChangelogTest.php tests/Feature/DocumentacionAlDiaTest.php'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente final '~/bin/carga-segura seg-regin-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente final '~/bin/carga-segura seg-regin-tsc -- npx tsc --noEmit'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente final '~/bin/carga-segura seg-regin-vitest -- npx vitest run resources/js/consola resources/js/geo resources/js/publico'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente final 'universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

- La integración final: push, PR, merge a `develop` y despliegue ocurren SOLO después de la parada de diseño con César (spec §13). El constructor deja la UI lista para las capturas (escritorio y 390 px, claro y oscuro, estados del modal) pero sin fusionar ni publicar.
- Ejecutar el E2E de Playwright y las capturas: las hace el arquitecto en la parada de diseño.
- Corregir `CreateIncidente` de Filament (operador y bitácora): carril aparte (P7).
- Geocodificación externa (Photon, Nominatim) desde la consola (P3).
- Elegir patrulla dentro del modal de registro o `turno_id` en el alta (P2).
- Cambios en `RolesSeeder`, permisos nuevos o alta para jefatura (P9).
- RUT, correo o consentimiento de aviso por correo del informante; integración de telefonía o WhatsApp.
- Cambios en `IncidenteCreado`, `Despachador`, `ColaDeDespacho` o `ModalDeAsignacion` más allá de lo que un test de este plan exija.
- Validación jurídica del texto del aviso verbal (P4): queda el texto por defecto, marcado como pendiente.

## Crítica del plan

El punto más frágil es la Tarea 3: mover `Callejero` y `MapaConPin` puede alterar el bundle público o sus clases; por eso los tests públicos no se editan y el tema por defecto conserva el marcado actual; los comandos de este plan no se ejecutaron antes de sellar porque el worktree del constructor aún no existe.

PLAN_LISTO
