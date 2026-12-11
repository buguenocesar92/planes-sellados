# Patrulla sugerida por ETA real (F1)

- **Fecha:** 2026-11-24. Pedido de César (F1), recibido a través de la sesión coordinadora.
- **Rama:** `feature/claude-eta-patrulla-20261124`, desde `origin/develop` en `ef1f1e7f`. Los archivo:línea de este
  documento se refieren a ese commit.
- **Plan:** `.superpowers/minimax/eta-patrulla/plan.md`.

## 1. Qué ya existe (no se rehace)

El ETA real por calles ya está construido y en producción:

- `OsrmProximidad` (`app/Services/Despacho/OsrmProximidad.php:79-86`) hace **una sola** llamada `/table/v1/car` para N
  patrullas, con la URL de `config('despacho.osrm_url')` (`config/despacho.php:36`, `OSRM_URL=http://osrm:5000`,
  servicio `osrm` del compose, contenedor `seguridad-graneros-app-osrm`) y timeout `osrm_timeout_s` (2 s). Ordena por
  duración (`:108`).
- `ProximidadResiliente` (`ProximidadResiliente.php:29-39`) cae a `HaversineProximidad` ante cualquier fallo y registra
  solo clase y código del error (`MotivoDeFallo::contexto`, Ley 21.719).
- `OpcionesDeDespacho::paraElSelector()` (`app/Support/Despacho/OpcionesDeDespacho.php:36-100`) ofrece las 3 más
  cercanas con «distancia · N min» y «(aprox.)» cuando es línea recta; `leyenda()` (`:106-144`) dice en texto
  «Ruteo no disponible: distancias en línea recta…». Lo usan Filament (`IncidentesTable.php:1007,1056`,
  `MapaOperativo.php:259`) y el modal de asignación de la sala (`AccionesDeSalaController::patrullas`, `:99-126`).
- SSRF: el host sale de config; el cliente solo elige el id del incidente, nunca el host ni las coordenadas.

## 2. Qué falta de verdad

1. **Caché.** No hay ninguna. Abrir el modal de la sala o el selector de Filament hace **dos** llamadas a OSRM por
   render (`paraElSelector()` en `:60` y `leyenda()` en `:135`), y Filament repinta `options` y `helperText` en cada
   petición Livewire. Con OSRM caído, cada llamada espera el timeout: 2 × 2 s por apertura.
2. **Excluir `DEMO-CARGA-*`.** La marca existe solo en el PR #305 (`feature/claude-carga-tiempo-real-20261123`, abierto):
   `Vehiculo::PREFIJO_DE_SIMULACION`, `Turno::scopeDespachables()` y `->despachables()` en
   `OpcionesDeDespacho::turnosDisponibles()`. En `develop` un móvil `DEMO-CARGA-001` se sugiere como cualquier otro.
3. **La sala.** El botón «Cercanas» de cada tarjeta (`TarjetaDeIncidente.tsx:346-385`) mide **en el navegador y en
   línea recta** (`filtros.ts:158-169`, `patrullasCercanas`), sin ETA y sin OSRM. Es lo que el operador ve primero; el
   ETA real solo aparece después, dentro del modal, como texto pegado al nombre.

## 3. Alternativas y decisión

### 3.1 Dónde vive la caché

- **A. En `OpcionesDeDespacho`, por `incidente:turno`** (como `EstimadorDeLlegada`, `:63-81`). Simple, pero queda
  ciega al movimiento del móvil: 30 s a 50 km/h son 400 m de error, y no sirve a otros consumidores.
- **B. Decorador `ProximidadEnCache` del contrato `CalculadorProximidad`, por par (turno, posición del móvil, punto del
  incidente).** **Elegida.**
  - Se pone **dentro** de `ProximidadResiliente`, envolviendo solo a `OsrmProximidad`: solo se cachea ruta real,
    nunca una línea recta, así que al volver OSRM no queda un «aprox.» pegado.
  - Por par: en un render con 5 patrullas, si 4 están en caché, la llamada `table` lleva solo la que falta. Sigue
    siendo **una** llamada por render, nunca N.
  - La clave lleva la posición redondeada a 4 decimales (~11 m): un móvil que se mueve invalida su par solo, y el
    error por redondeo es de segundos.
  - **TTL 30 s** (`OSRM_CACHE_S`, 0 la apaga). El grafo de OSRM es estático (no hay tráfico), así que para la misma
    clave el resultado es idéntico: el TTL no compra exactitud, solo acota memoria y la vida de claves de móviles que
    ya se movieron. 30 s es el mismo criterio que `EstimadorDeLlegada::SEGUNDOS_DE_CACHE`.
  - **Privacidad:** la clave es un HMAC-SHA256 (con `app.key`) del material, no las coordenadas en claro; el valor son
    dos números. Nada personal en Redis ni en logs.
  - **Redis caído:** se trata como caché vacía; nunca degrada OSRM a línea recta ni rompe el despacho.
- **C. Caché por petición (memo estático).** Resuelve el doble llamado pero no los repintados de Livewire ni las
  aperturas seguidas. Bajo Octane, además, un estático vive entre peticiones. Descartada.

### 3.2 OSRM caído

Sin nada más, cada apertura espera 2 timeouts. Se agrega a `ProximidadResiliente` una **pausa tras fallo**: al caer,
anota en caché `despacho:osrm:pausa` por `OSRM_PAUSA_TRAS_FALLO_S` (15 s) y, mientras esté, va directo a línea recta
sin esperar ni volver a registrar el warning. La leyenda en texto sigue diciendo «Ruteo no disponible…». 15 s: el peor
caso de quedarse en línea recta tras volver OSRM, frente a ahorrar 2–4 s por apertura durante la caída.

### 3.3 `DEMO-CARGA-*`

- **A. Esperar a que #305 entre a `develop`.** Bloquea F1 sin fecha.
- **B. Reescribir la exclusión aquí.** Duplica y garantiza conflicto con #305.
- **C. Traer de #305 los tres archivos con el contenido exacto** (`git checkout <rama #305> -- Turno.php Vehiculo.php
  OpcionesDeDespacho.php`). **Elegida.** Para esos tres archivos, `git diff origin/develop <rama #305>` es exactamente la
  marca de simulación (44 líneas, nada más), así que el blob queda idéntico y el merge con #305, sea cual sea el orden,
  no conflictúa en esas líneas. F1 agrega su test propio de que un `DEMO-CARGA-*` no se sugiere ni recibe ETA.

### 3.4 La sala

- **A. Reutilizar `sala.patrullas`.** Arrastra el cálculo de `ocupadas` y entrega el ETA como texto dentro del nombre.
- **B. Endpoint nuevo `GET /consola/sala/incidentes/{incidente}/cercanas`** con datos estructurados
  (`eta_min`, `distancia_m`, `estimada`) y la misma leyenda. **Elegida.** Mismo permiso (`despachar_incidente`), mismo
  grupo de middleware (`throttle:consola`, MFA), mismos turnos que el modal (fuente única: `OpcionesDeDespacho`).
- **UI:** la tarjeta recibe una prop opcional `pedirCercanas`. Con ella (Tablero, operador con permiso de despacho), al
  abrir «Cercanas» muestra «Calculando el tiempo por calle…» y luego la lista ordenada por ETA, «M-07 · 4 min · 1,2 km»,
  con «(aprox.)» y la leyenda en texto cuando es línea recta. Si la petición falla, muestra la lista en línea recta de
  hoy con el aviso en texto «No se pudo calcular el tiempo por calle: distancias en línea recta.». Sin la prop (cola de
  avisos sin confirmar, o sin permiso) todo queda como hoy. No se reordena nada bajo el puntero: la lista por ETA
  aparece en lugar del aviso de carga, no encima de otra lista.

## 4. Seguridad, rendimiento, accesibilidad

- **SSRF:** sin cambios en cómo se arma la URL; el endpoint nuevo recibe solo `{incidente}` por route model binding.
- **IDOR:** `Gate::authorize(Permisos::DESPACHAR_INCIDENTE)`, igual que `sala.patrullas`; la sala ya muestra todo
  incidente a quien opera la central.
- **Timeouts:** se mantienen 2 s (`OSRM_TIMEOUT_S`) y `retry(0)`; la pausa tras fallo evita encadenarlos.
- **Logs:** ningún log nuevo con coordenadas; los fallos de caché se registran solo con `MotivoDeFallo::contexto`.
- **N+1:** `turnosDisponibles()` ya hace eager load de `tramos.vehiculo` y `ocupantes.user.roles`; el test de la
  Tarea 4 fija que el número de consultas del endpoint no crece con las patrullas.
- **WCAG 2.2 AA:** «(aprox.)» y la leyenda son texto; el estado de carga va en `aria-live="polite"`; el botón «Asignar»
  por fila conserva 44×44.

## 5. Coordinación

- **aviso-proximidad** (`feature/claude-aviso-proximidad-20261124`, sin commits sobre `ef1f1e7f`): su spec toca
  `Despachador::transicionar()`, `Vehiculo::registrarRastro()`, `config/despacho.php` (clave nueva `proximidad`) y lee
  `OpcionesDeDespacho::turnosDisponibles()`. F1 **no toca** `Despachador.php` ni `registrarRastro()`. Compartidos:
  `config/despacho.php` (F1 agrega dos claves junto a `osrm_presupuesto_s`, `:68`; ellos agregan `proximidad` al final),
  `app/Models/Turno.php` y `Vehiculo.php` (ambos dependen de #305: con la opción 3.3.C el contenido es el mismo),
  `.env.example` y `resources/js/consola/types/generated.d.ts` (regenerado: conflicto mecánico, se regenera).
- **#305:** ver 3.3.

## 6. Fuera de alcance

ETA de patrullas ocupadas, rutas dibujadas en el mapa, `OsrmRuta` del APK, el aviso por proximidad, tráfico en vivo.
