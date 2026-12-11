# La sala en modo contingencia si Reverb cae, y métricas de alertas sin «Enterado»

Fecha: 2026-09-26 · Estado: **propuesto** (sin plan ni código). Origen: backlog
`docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md`, «Transversal e infraestructura»
(líneas 168-171). Consola de operador: manda la skill `inertia-react-design`.

Dos ítems que se tocan en un punto: los dos hablan de lo que pasa con una alerta cuando nadie la
recibe a tiempo. El primero asegura que la alerta llegue aunque Reverb esté caído; el segundo mide
cuánto tarda alguien en darse por enterado.

---

## 1. Contexto: lo que existe HOY (verificado en `fase4-completar`, `82fa0cb`)

### 1.1 Conexión en vivo y reconciliación

- `resources/js/consola/sala/echo.ts:60-99` — `observarConexion()` traduce el estado de Pusher a
  tres: `conectando`, `en_vivo`, `caido`. `caido` sólo se declara tras **10 s** (`plazoMs = 10_000`)
  sin volver a `connected` desde `unavailable`/`disconnected`/`failed`. Mientras tanto dice
  `conectando`.
- `resources/js/consola/sala/echo.ts:25-30` — sin `<meta name="reverb-key">`, `crearEcho()` devuelve
  `null` y `useSalaEnVivo.ts:85-89` despacha `conexion: 'caido'` **para siempre**, sin reintento.
- `resources/js/consola/sala/useSalaEnVivo.ts:93-104` — al volver a `en_vivo` después de haber
  estado caído, despacha `reconciliar`; nada más. **Mientras está caído no se consulta nada**: la
  sala queda congelada en el último estado recibido.
- `useSalaEnVivo.ts:37-80` — la reconciliación: `necesitaReconciliar` en el store dispara, con rebote
  de 2 s (`REBOTE_MS`), un `GET /consola/sala/estado` y un `sala/cargar` que **reemplaza** incidentes,
  patrullas, umbrales y `generadoEn` (`store.ts:147-152`). Guardia `reconciliando` para no solapar.
  Si falla, aviso en texto «No se pudo actualizar la sala. Se vuelve a intentar.» (`:51`), pero **no
  se vuelve a intentar**: nada re-arma `necesitaReconciliar` tras el error (`reconciliado` lo baja en
  el `finally`, `:54`).
- `app/Http/Controllers/Consola/SalaController.php:36-41` — `estado()`: `view_any_incidente` y
  `ArmadorDeSala::armar()`, que incluye `generado_en` (`app/Support/Consola/ArmadorDeSala.php:55`).
- `resources/js/consola/components/sala/BarraDeSala.tsx:20-25, 49-56` — `role="status"` con punto
  de color (decorativo, `aria-hidden`) + texto «Conectando» / «En vivo» / «Sin conexión en vivo» y,
  caído, un botón «Recargar estado» (`pedirReconciliacion`). **No muestra la hora de la última
  actualización** (`generadoEn` vive en el store y no se pinta).
- Presencia: `useSalaEnVivo.ts:112-116` (`echo.join('sala')` con `here/joining/leaving`) y
  `routes/channels.php:58-68` (id, nombre, rol; nunca el correo; no se persiste). Con Reverb caído la
  lista «Quién está en la sala» (`BarraDeSala.tsx`) **queda congelada con la última foto**, sin decir
  que ya no es fiable.

### 1.2 Alertas, sonido y pánico durante una caída

- `resources/js/consola/sala/alertas.ts:54-145` — `evaluarAlertas()` es pura y corre en cada tick de
  1 s (`useSalaEnVivo.ts:31-35`) desde `AvisosDeSla.tsx:111-132`. Compara contra el store, no contra
  los eventos: **no le importa de dónde llegó el incidente**.
- Pánico (`alertas.ts:85-98`): un incidente con `es_panico` (o `tipo_codigo === 'panico_patrulla'`)
  que no está en `estado.panicos` genera `panico` en el acto; sin «Enterado», `panico_recordatorio`
  cada 20 s (`INTERVALO_DE_PANICO_MS`). `AvisosDeSla.tsx:125-131` hace `sonar('panico')` (sirena)
  para los dos, y aviso del sistema operativo si la pestaña está oculta.
- **Respuesta a la pregunta del backlog: sí, un pánico que entra por `sala/cargar` suena** en el
  tick siguiente, igual que uno que llega por Reverb (el comentario de `alertas.ts:39-42` ya cuenta
  con que es la reconciliación la que completa `es_panico`). El problema no es el sonido: es que **hoy,
  con Reverb caído, no hay `sala/cargar` hasta que Reverb vuelve** o alguien pulsa «Recargar
  estado». Un pánico durante la caída no suena nunca mientras dure la caída.
- Efecto secundario a cuidar: tras una caída larga, cada incidente nuevo que ya viene vencido entra
  con `antes === undefined` y genera **una alerta `vencido` por incidente** (`alertas.ts:113-114`),
  no un resumen (el resumen sólo existe en la primera evaluación, `:133-142`).
- Limitación de navegador: en una pestaña oculta, Chrome agrupa los temporizadores encadenados
  (hasta una vez por minuto tras 5 min oculta). Afecta al tick de 1 s y a cualquier consulta
  periódica; el socket de Reverb no lo sufre.

### 1.3 Acciones del operador

- `resources/js/consola/sala/acciones.ts:10-24` — cada acción es un `POST` HTTP propio,
  independiente de Reverb; la respuesta (`incidente`) se aplica al store con `incidente/actualizado`.
  Un error queda como aviso en palabras y pide reconciliar. **Con Reverb caído las acciones siguen
  funcionando**; lo que se pierde es ver las de los demás.
- Riesgo de carrera (existe hoy y el sondeo lo haría más frecuente): una consulta de estado que salió
  ANTES de una acción y vuelve DESPUÉS pisa con `sala/cargar` el incidente que la acción ya había
  actualizado (el store no compara frescura).

### 1.4 Limitador

- `app/Providers/AppServiceProvider.php:516-524` — `throttle:consola`: **120/min por usuario**
  (`consola:{id}`), 30/min por huella de IP sin sesión. Cubo compartido por todas las pestañas del
  mismo usuario y por todo `/consola` (sala, eventos, ficha, mapa, acciones).
- Consumo fijo actual por pestaña: `useLlegadas.ts:13, 63` (`GET /sala/llegadas` cada 30 s = 2/min)
  y las capas del mapa bajo demanda. `pedir()` traduce el 429 a «Demasiadas acciones seguidas»
  (`api.ts:48-49`) y no lee `Retry-After`.

### 1.5 «Enterado»

- Se registra **sólo en el navegador**: `AvisosDeSla.tsx:146-152` agrega el id a
  `estado.current.enterados` (un `useRef`). No hay endpoint, ni `activity_log`, ni tabla: `grep -ri
  enterado app/` sólo encuentra un comentario (`app/Services/Despacho/Despachador.php:145`).
- Consecuencias: el «Enterado» es **por pestaña**, se pierde al recargar (el pánico vuelve a sonar) y
  no lo ven los demás operadores. Para la Jefatura no existe.
- Lo que el servidor sí sabe de alertas vencidas: `app/Console/Commands/EscalarSiNadieAtendio.php`
  (`avisos:escalar`, cada 2 min, `routes/console.php:198`) escala a supervisores los hechos `PANICO`,
  `DENUNCIA_NUEVA` e `INCIDENTE_ASIGNADO` (`:49-53`) que siguen sin atender pasado el mismo umbral que
  usa la sala (`UmbralesDeSlaData::desdeConfig()` lee `avisos.escalar.*`). Deja constancia en
  `notifications` (`type = AvisoDelCad`, `data->escalado = true`, `data->nivel`, `data->incidente_id`,
  `:219-226`), purgada a `avisos.conservar_dias` (90, `config/avisos.php:60`).
- La bitácora de la sala ya registra al operador como `causer` en `activity('sala')`
  (`SalaController.php:51-54`, «abrió la ficha del incidente en la sala»). `activity_log` se purga con
  `activitylog:clean` (`routes/console.php:123`, 365 días por defecto).

---

## 2. Objetivo

1. Que la sala **nunca quede ciega en silencio**: si el tiempo real cae, sigue viendo el estado por
   consulta periódica, lo dice en palabras, dice de cuándo es lo que muestra y vuelve sola al tiempo
   real. Un pánico durante la caída suena.
2. Que la Jefatura vea, agregado y sin nombres, **cuántas alertas quedan sin «Enterado» y cuánto se
   tarda en darlo**, con una fuente de verdad en el servidor y sin migración.

---

## 3. Diseño — Ítem 1: modo contingencia

### 3.1 Estados

Se agrega un cuarto valor a `Conexion` (`store.ts`): `contingencia`. `caido` desaparece como estado
visible: pasa a ser la causa.

| Estado | Cuándo | Qué hace la sala |
|---|---|---|
| `conectando` | Primer render y mientras Pusher negocia (≤ 10 s) | Nada extra |
| `en_vivo` | Pusher `connected` | Tiempo real; sin sondeo |
| `contingencia` | 10 s sin `connected` (el `caido` de hoy) **o** `crearEcho() === null` | Sondeo de `GET /consola/sala/estado` |

Al pasar de `contingencia` a `en_vivo`: una última reconciliación (ya existe, `useSalaEnVivo.ts:97-101`)
y se detiene el sondeo. No hay botón de «volver al tiempo real»: vuelve sola.

### 3.2 Sondeo: intervalo, backoff y jitter

Módulo puro nuevo `resources/js/consola/sala/contingencia.ts` (sin React, como `alertas.ts`), con un
planificador que recibe el resultado de cada intento y devuelve la espera siguiente:

- **Base 10 s** (`INTERVALO_BASE_MS`). Primera consulta **en el acto** al entrar en contingencia.
- **Jitter ±20 %** sobre cada espera: tras un reinicio de Reverb, N pestañas no consultan al mismo
  segundo.
- **Backoff** ante error de red o 5xx: 10 → 20 → 40 → 60 s (tope `INTERVALO_MAXIMO_MS = 60 s`); un
  éxito vuelve a la base.
- **429**: se respeta `Retry-After` si viene (acotado a 60 s); si no, se salta directo al tope. Para
  eso `ErrorDeSala` debe exponer las cabeceras o el `Retry-After` ya parseado (`api.ts:55-80`).
- **401/419**: se detiene el sondeo y se dice «La sesión expiró: recarga la página y vuelve a entrar.»
  (mismo texto de `api.ts`). Seguir consultando no arregla una sesión.
- Pestaña oculta: **se sigue consultando** (la sala avisa desde segundo plano: título de la pestaña y
  aviso del sistema), al mismo ritmo; el navegador podrá espaciarlo (ver §1.2), y se dice en el
  criterio.
- Reutiliza `reconciliar()` y su guardia `reconciliando` (`useSalaEnVivo.ts:41-56`): nunca dos
  consultas en vuelo. Se aprovecha para arreglar el reintento perdido de §1.1: el fallo de una
  reconciliación fuera de contingencia vuelve a pedir una tras el backoff.

**Presupuesto contra `throttle:consola`**: 6/min por pestaña en base, más los 2/min de `useLlegadas`
= 8/min. Tres pestañas del mismo operador (sala + panel + otra sala) = 24/min, el 20 % del cupo de
120; queda margen de sobra para acciones y capas. Ninguna excepción al limitador ni cubo propio: si
el sondeo lo agota, el diseño está mal, no el limitador. `useLlegadas` sigue igual (no depende de
Reverb).

### 3.3 Frescura y carreras («ninguna acción se pierde»)

- Contador de generación en el store: cada `incidente/actualizado` (respuesta de una acción) sube
  `generacionLocal`. Cada consulta anota la generación al salir; si al volver es menor que la actual,
  la respuesta **se descarta** y se programa otra con la base (no con backoff). Así una consulta vieja
  no deshace lo que el operador acaba de hacer.
- Además, `sala/cargar` compara `generado_en` con el `generadoEn` guardado y descarta una respuesta
  más vieja que la última aplicada (respuestas desordenadas).
- Las acciones **no se encolan** sin conexión HTTP: si el servidor tampoco responde, la acción falla
  con su mensaje en palabras, como hoy. Encolar un despacho para mandarlo minutos después, sobre un
  estado que ya cambió, es peor que decir que no se pudo (decisión abierta D-3 si César lo quiere
  distinto).

### 3.4 Alertas y sonido en contingencia

- No hace falta tocar `alertas.ts` para que el pánico suene: basta con que el sondeo alimente el store
  (§1.2). Se agrega un test que lo fija.
- **Tras una caída de más de un intervalo**, la primera reconciliación agrupa los `vencido` que traiga
  en **una** alerta de resumen («Mientras no hubo conexión en vivo: 3 vencidos») igual que al abrir la
  sala; los `panico` nunca se agrupan ni se silencian. Se implementa pasando a `evaluarAlertas()` una
  marca `trasCorte: true` en la primera evaluación después de un `sala/cargar` de contingencia.

### 3.5 Presencia (canal `sala`)

- Sin Reverb no hay presencia, y **no se sondea**: haría falta guardar quién está en la sala en el
  servidor, y la decisión E-J6 / decisión 9 la deja como proporcionada justamente porque no se
  persiste.
- En contingencia, la lista «Quién está en la sala» se reemplaza por el texto «No se sabe quién más
  está en la sala sin conexión en vivo.» (no la última foto, que mentiría).
- Al volver, `pusher-js` re-suscribe los canales y `here()` repuebla la lista; un test lo verifica con
  el doble de Echo (si no fuera así, el hook vuelve a hacer `join`).

### 3.6 Lo que se ve y se oye (barra)

- Texto del estado, dentro del `role="status"` existente: «Sin conexión en vivo · la sala se
  actualiza cada 10 s». En backoff: «Sin conexión en vivo · no se pudo actualizar; se reintenta en
  40 s».
- Al lado, **fuera de la región viva**: «Última actualización: 14:32:05» en un `<time
  dateTime=…>`, tomado de `generado_en` del servidor (no del reloj del cliente). Si tiene más de
  3 intervalos base (30 s), se agrega la palabra «(desactualizada)»: el color nunca va solo.
- La región viva sólo anuncia **cambios de modo** (entrar en contingencia, pasar a backoff, volver a
  «En vivo»), no cada consulta: la hora que cambia cada 10 s está fuera de ella para que un lector de
  pantalla no hable cada 10 s.
- «Recargar estado» se conserva: fuerza una consulta inmediata y reinicia el backoff (sin saltarse el
  429: si hay `Retry-After` vigente, el botón queda deshabilitado con el texto de cuánto falta).

### 3.7 Criterios de aceptación

1. Con Reverb detenido y la pestaña visible, un pánico creado en el servidor **suena y aparece en la
   franja en ≤ 25 s** desde su creación en el peor caso (10 s hasta declarar la contingencia + 12 s
   de intervalo con jitter + la consulta), y **≤ 15 s** si la sala ya estaba en contingencia.
   Pestaña oculta: ≤ 75 s (límite del navegador), dicho en el runbook.
2. Ninguna acción hecha durante la contingencia desaparece o se revierte en pantalla por una
   consulta posterior (§3.3); una acción que falla lo dice en palabras.
3. Con Reverb detenido 10 min, una pestaña hace ≤ 60 consultas de estado (base 10 s) y ninguna recibe
   429 con uso normal (sala + llegadas).
4. Al volver Reverb, la barra dice «En vivo» en ≤ 10 s desde `connected`, el sondeo se detiene y la
   presencia se repuebla.
5. Sin `reverb-key` (entorno sin Reverb) la sala funciona en contingencia permanente y lo dice.

---

## 4. Diseño — Ítem 2: métricas de alertas sin «Enterado»

### 4.1 Fuente de verdad (sin migración)

- **Endpoint nuevo**: `POST /consola/sala/incidentes/{incidente}/enterado` (ruta
  `consola.sala.enterado`, dentro del grupo de `routes/consola.php`, con `throttle:consola`), cuerpo
  `{ nivel: 'panico' | 'vencido' }` validado con un Form Request. Autoriza con `view` sobre el
  incidente (el mismo que la ficha). Responde 204.
- Escribe **una fila en `activity_log`**: `activity('sala-alertas')->causedBy($user)->performedOn($incidente)
  ->event('enterado')->withProperties(['nivel' => …, 'segundos' => …])->log('marcó enterado una alerta de la sala')`.
- `segundos` lo **calcula el servidor**, nunca el cliente: para `panico`, desde `created_at`; para
  `vencido`, desde el vencimiento del plazo con las mismas reglas de `sla.ts` (situación, `desde`,
  umbral de `avisos.escalar.*`). Esas reglas se portan a una clase `App\Support\Consola\PlazoDeLaSala`
  con un **fixture JSON compartido** (`tests/fixtures/plazos-de-la-sala.json`) que corren el test de
  Vitest de `sla.ts` y el de Pest: si una regla cambia en un lado y no en el otro, falla uno de los dos.
- Idempotente: si ya hay fila `enterado` para ese incidente, ese `nivel` y ese usuario, responde 204
  sin escribir. La métrica usa **el primer «Enterado» por incidente y nivel** (de cualquiera).
- Cliente: `cerrar()` en `AvisosDeSla.tsx:146` sigue siendo inmediato y local; además dispara el POST
  sin bloquear la interfaz (un reintento con backoff si falla; si se pierde, se pierde una muestra de
  la métrica, no la alerta). Nada del «Enterado» depende de Reverb, así que funciona en contingencia.
- **Denominador de «sin Enterado»**: los pánicos (exacto: `incidentes` con tipo pánico creados en el
  periodo) y, para vencidos, **los escalamientos de nivel 1** que ya deja `avisos:escalar` en
  `notifications` (§1.5): son la constancia del servidor de que un pánico, una denuncia nueva o un
  asignado pasaron su plazo sin atender. «Vencidos sin Enterado» = incidentes distintos con
  escalamiento nivel 1 y sin fila `enterado`/`vencido`. No cubre la situación «pendiente sin
  atender» (`sin_atender_min`), que no escala hoy: decisión D-5.
- **Sin migración**: `activity_log` ya tiene `log_name`, `event`, `subject_*`, `causer_*`,
  `properties` y `created_at`. Si el volumen hace lenta la consulta del widget, la migración mínima
  sería un índice `(log_name, event, created_at)` en `activity_log`, con su SQL de revisión en
  `docs/migraciones/2026-09-XX-indice-de-alertas-en-activity-log.sql.txt`; no se propone de entrada.

### 4.2 Widget para Jefatura

- `App\Filament\Widgets\AlertasDeLaSala` (`StatsOverviewWidget`), **`use HasWidgetShield;`**, mismo
  molde que `SatisfaccionDelVecino` (`app/Filament/Widgets/SatisfaccionDelVecino.php`). Permiso
  `widget_alertas_de_la_sala` (confirmar el nombre con `FilamentShield::getWidgets()` antes de
  escribirlo en `RolesSeeder`), sembrado **sólo a jefatura** (el administrador pasa por
  `Gate::before`). Decisión D-6 si también el supervisor.
- Últimos 30 días, cuatro cifras, todas de la comuna, **sin desglose por operador, turno ni rol**:
  1. Pánicos: total y cuántos quedaron sin «Enterado».
  2. Tiempo hasta el «Enterado» de un pánico: **mediana** y promedio («2 min 10 s»).
  3. Alertas vencidas (escalamientos nivel 1): total y cuántas sin «Enterado».
  4. Tiempo hasta el «Enterado» de un vencido: mediana y promedio.
- Con menos de 5 casos en una cifra: «Sin datos suficientes» (evita que una cifra con un solo caso
  identifique a quien estaba de turno esa noche). Decisión D-7 sobre el umbral.
- Cálculo en SQL agregado (`count`, `avg` sobre `properties->segundos`); la mediana en PHP sobre la
  columna ya filtrada (una lista de enteros, nunca modelos). `pollingInterval` nulo: no es un tablero
  en vivo.

### 4.3 Criterios de aceptación

1. Pulsar «Enterado» en la sala deja exactamente una fila `sala-alertas`/`enterado` con `segundos`
   calculado por el servidor; pulsarlo dos veces no duplica.
2. El widget no aparece (ni en el escritorio) para un operador ni un supervisor sin el permiso, y sí
   para jefatura.
3. El widget nunca muestra un nombre, correo, id de usuario ni folio.

---

## 5. Accesibilidad (WCAG 2.2 AA)

- **1.4.1 / 1.3.3**: el estado de conexión y la frescura van en palabras; el punto de color sigue
  `aria-hidden`. «(desactualizada)» es texto.
- **4.1.3 Mensajes de estado**: un solo `role="status"` para el modo; la hora de la última
  actualización fuera de la región viva (§3.6). Las alertas siguen en las regiones de `AvisosDeSla`
  (`assertive` para pánico/vencido).
- **2.2.1 Tiempo ajustable**: el sondeo no expira nada ni retira alertas urgentes.
- **2.4.11 Foco no oscurecido**: el texto de contingencia vive dentro de la barra en flujo (misma
  regla B3-H1), sin franja fija nueva.
- **2.5.8 Tamaño del objetivo**: «Recargar estado» conserva `min-h-[32px]`.
- Widget: `Stat` de Filament con descripción en texto; tiempos con unidades escritas («2 min 10 s»),
  no «02:10».

## 6. Privacidad (Ley 21.719)

- El sondeo trae el mismo `SalaData` que ya trae la reconciliación: **nada nuevo del reportante**.
- La presencia no se sondea ni se persiste (decisión 9 de `docs/privacidad/decisiones-del-municipio.md`).
- La fila `enterado` guarda al operador como `causer`, **igual que la bitácora ya lo hace** con
  «abrió la ficha» (§1.5): no se agrega ningún dato nuevo del funcionario. Sin IP, sin agente de
  usuario en `properties`. Se purga con el `activitylog:clean` existente (365 días). Decisión D-4 si
  César prefiere no guardar el `causer` (la métrica no lo necesita).
- El widget es agregado de la comuna y aplica el mínimo de 5 casos (§4.2).
- El log del cliente o del servidor ante un fallo del sondeo no lleva el cuerpo de la respuesta.

## 7. Octane

- `PlazoDeLaSala` es una clase sin estado (métodos puros que reciben el incidente, los umbrales y
  la hora); los umbrales se leen de `config()` en cada llamada, no en una propiedad estática.
- El endpoint y el widget no guardan nada en singletons ni estáticos; la mediana se calcula por
  petición. Nada de `Octane::table` ni caché compartida para las métricas.
- El planificador del sondeo vive en el cliente; el servidor no guarda estado de contingencia.

## 8. Tests candado propuestos

**Vitest** (`resources/js/consola/**`):

- `contingencia.test.ts`
  - «entra en contingencia a los 10 s de caída y consulta en el acto»
  - «espera la base con jitter ±20 % entre consultas»
  - «ante un error duplica la espera hasta 60 s y vuelve a la base con un éxito»
  - «ante un 429 respeta Retry-After y nunca consulta antes»
  - «ante un 419 deja de consultar y lo dice»
  - «con crearEcho nulo queda en contingencia permanente»
- `useSalaEnVivo.test.tsx`
  - «un pánico que llega por consulta durante la caída suena como pánico» (espía de `sonar`)
  - «una consulta que salió antes de una acción no pisa el incidente actualizado»
  - «al volver a en_vivo detiene el sondeo y reconcilia una vez»
  - «un fallo de reconciliación fuera de contingencia vuelve a intentarse»
- `alertas.test.ts` — «tras un corte agrupa los vencidos en un resumen y nunca agrupa un pánico»
- `BarraDeSala.test.tsx`
  - «en contingencia dice en palabras cada cuánto se actualiza y la hora de la última actualización»
  - «la hora de la última actualización está fuera de la región viva»
  - «con más de 30 s sin actualizar dice (desactualizada)»
  - «en contingencia no muestra la lista vieja de presencia»
- `sla.test.ts` — corre el fixture `plazos-de-la-sala.json`.
- `AvisosDeSla.test.tsx` — «Enterado manda el POST sin esperar su respuesta para cerrar la alerta».

**Pest** (`tests/Feature/Consola/…`):

- `EnteradoDeAlertaTest`: registra la fila con `segundos` del servidor; ignora un `segundos` mandado
  por el cliente; idempotente; 403 sin `view` sobre el incidente; 422 con un `nivel` desconocido;
  `properties` sin IP ni correo.
- `PlazoDeLaSalaTest`: corre el fixture compartido (paridad con `sla.ts`).
- `AlertasDeLaSalaWidgetTest` (**candado de CLAUDE.md**): «sin `widget_alertas_de_la_sala` no se ve,
  ni en el escritorio» (`canView()` falso **y** `assertDontSeeLivewire` en `/admin`); «jefatura sí lo
  ve»; «con menos de 5 casos dice Sin datos suficientes»; «nunca muestra nombre, correo ni folio».
- `LimitadorDeLaConsolaSobreviveALaCacheDeRutasTest` (existente) sigue verde con la ruta nueva.
- La ruta `consola.sala.enterado` entra en la lista blanca de `config/ziggy.php` (`only`, líneas
  71-79 junto a las demás de la sala), a propósito, como manda CLAUDE.md.

## 9. Fuera de alcance

- «Enterado» compartido entre operadores (que el de uno apague la sirena de los demás): cambia la
  forma de trabajar de la sala; decisión D-1, no se hace aquí.
- Persistir el «Enterado» para que sobreviva a una recarga de la pestaña (misma decisión D-1).
- Cola offline de acciones del operador (§3.3).
- Sondear la presencia o las posiciones de las patrullas por separado: el sondeo usa el mismo
  `GET /consola/sala/estado`, que ya trae las patrullas.
- Pruebas de carga de Reverb (otro ítem del mismo backlog).
- Desglose de las métricas por operador, turno o franja horaria.

## 10. Decisiones abiertas para César

- **D-1** ¿El «Enterado» sigue siendo por pestaña (hoy) o pasa a ser de la sala entera (el de uno
  vale para todos y sobrevive a recargar)? Este spec lo deja por pestaña y sólo lo **registra**.
- **D-2** ¿Base de 10 s está bien? Bajarla a 5 s duplica el consumo (12/min por pestaña, sigue bajo
  el cupo) y deja el criterio del pánico en ≤ 20 s.
- **D-3** ¿Sin cola offline de acciones (propuesto) o se quiere encolar algo (por ejemplo «descartar»)?
- **D-4** ¿El `causer` del «Enterado» se guarda (igual que «abrió la ficha») o se registra anónimo?
  La métrica agregada no lo necesita; una auditoría de un pánico mal atendido sí.
- **D-5** «Vencidos sin Enterado» cubre sólo lo que `avisos:escalar` ya escala (pánico, denuncia
  nueva, asignado sin recibir). ¿Hace falta también «pendiente sin atender»? Implicaría escalarlo o
  registrar el vencimiento de otra forma.
- **D-6** ¿El widget es sólo de Jefatura o también del supervisor?
- **D-7** ¿Umbral mínimo de 5 casos para mostrar una cifra?
- **D-8** Los escalamientos se purgan a los 90 días (`avisos.conservar_dias`): la ventana del widget
  (30 días) cabe, pero una métrica trimestral o anual no. ¿Se queda en 30 días?

## 11. Plan de tareas (TDD, corto)

1. **Planificador puro** `contingencia.ts` + `contingencia.test.ts` (rojo → verde). `api.ts` expone
   `Retry-After` en `ErrorDeSala`.
2. **Hook**: `useSalaEnVivo` usa el planificador en `contingencia`, arregla el reintento de la
   reconciliación, generación local contra carreras. Tests de `useSalaEnVivo.test.tsx`.
3. **Alertas tras corte**: marca `trasCorte` en `evaluarAlertas` y su test.
4. **Barra**: estado `contingencia`, frescura, presencia honesta. `BarraDeSala.test.tsx` + revisión
   con axe en la E2E de la sala (`e2e/tests/…sala…`), con Reverb detenido.
5. **Plazo en PHP**: fixture compartido, `PlazoDeLaSala` + `PlazoDeLaSalaTest` + `sla.test.ts`.
6. **Endpoint `enterado`**: Form Request, ruta (+ línea en `config/ziggy.php`), controlador,
   `EnteradoDeAlertaTest`. Cliente:
   POST desde `cerrar()` y su test.
7. **Widget** `AlertasDeLaSala` con `HasWidgetShield`, permiso en `RolesSeeder` (tras confirmar el
   nombre con `FilamentShield::getWidgets()`), `AlertasDeLaSalaWidgetTest` con el candado del menú.
8. **Cierre**: `vendor/bin/pint --dirty --format agent`, `npm run types:check`, `npm run test:js`,
   `php artisan test --compact`; runbook en `docs/DESPLIEGUE.md` («Si Reverb cae: qué ve la sala»),
   CHANGELOG, e índice.
