# Plan rescate-plan-mapeo (carril 4, parte B: preguntas, plan de mapeo, excedentes y plazos)

## Datos de cliente: no

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (todos los `$S` de este plan son esta ruta; úsala
como `"$S"`).

Estado: **plan completo, sin sellar hasta pasar la crítica de otra casa** (zona sensible). Además, no se sella hasta que (1) el carril 3
(`feature/rescate-diagnostico`) esté aprobado e integrado en esta rama, (2) la Parte A (`rescate-extraccion`) esté
construida y aprobada, (3) [D1–D6 decididos por dev-8a el 3-dic] y (4) pase la crítica de
zona sensible. Antes de sellar, el arquitecto rebasa sobre el último commit aprobado de la Parte A, comprueba cada
firma marcada **[c3]** y **[4A]** contra el código real, corre `composer install` en `packages/hefesto-rescate`
(hoy no hay `vendor/`: el constructor no tiene red) y corre la línea base de la verificación final.
La primera crítica (opus, 3-dic) está atendida en «Respuesta a la crítica»; falta la vuelta de un crítico de otra
casa (no Anthropic). La marca `PLAN_LISTO` del final dice que el texto está completo; no autoriza a sellar antes de
cumplir estas condiciones.

**Constructor: Codex** (zona sensible: MiniMax no construye este plan; sin cuota de Codex, sonnet). **Revisa:
Gemini** (Antigravity); confirma otra casa, nunca Codex.

Spec: `docs/superpowers/specs/2026-11-29-rescatar-mi-sitio-motor-design.md` (copia de trabajo leída:
`scratchpad/spec-rescate.md`; §18 en `7dfaf04f`). Se usan §7.1 (T1, T2, T9 y las filas de `mapeando`,
`esperando_respuesta`, `esperando_cotizacion_complementaria`, `suspendido`), §7.3, §7.4.6, §7.5, §7.6, §8, §9.2,
§9.4, §10.3, §12, §13 (fila 4 y «tareas programadas»), §16.1, §16.2, §16.8 y §18.1 (§8 y §13 según la corrección
`2412daa3` de `origin/feature/rescate-spec`: sin estado `vencido`, con vencimiento de la cotización). La spec manda en lo que este plan
no fije. Plan anterior: `.superpowers/minimax/rescate-extraccion/plan.md` (Parte A, «4A»): este plan es su
continuación y deja el rescate en `plan_listo` o `esperando_cotizacion_complementaria`.

Entidad **Hefesto**. **Zona sensible**: purga datos personales, borra claves de cliente y decide qué URLs del
cliente responden 410. Después de construir pasa por `/security-review`.

**Base:** rama `feature/rescate-extraccion-plan` (la misma de 4A, con 4A construida encima), apilada sobre
`feature/rescate-diagnostico` (carril 3) → `feature/rescate-red-segura` (#166) → `feature/rescate-contrato` (#154).
Worktree `/home/cesar/ai-worktrees/hefesto-rescate-extraccion`. Dueño: dev-cf.

## Por qué

4A deja el rescate en `mapeando` con todo lo extraído y sus gaps, y nadie lo saca de ahí: `responder_pregunta` sigue
en `NO_DISPONIBLES` (501), no hay plan `rescate-plan-v1` que el portal pueda leer, nadie calcula los excedentes de
§16.8 y ningún reloj aplica T2 (suspensión a 7 días), la purga de datos personales de §8, el borrado de la clave a los
30 días de §9.2, la cancelación a los 90 días ni el vencimiento de la cotización a los 30. Sin esos relojes el motor
guarda datos personales y claves de clientes que se fueron, sin plazo: eso incumple la minimización de la Ley 21.719
(§9.4) y la promesa de borrado verificable de §7.4.

## Diagnóstico

### Lo que ya existe y este plan usa (firmas comprobadas en el worktree, 3-dic)

Paquete `packages/hefesto-rescate` (rutas relativas a él):

- **Estados** (`src/Estado.php`): `Estado::espera(?string $audiencia)` (`:47-72`), `esFinal()` (`:74`), `esGratis()`
  (`:80-89`). No existe `vencido` (`:8-9`): la cotización vence y vuelve atrás.
- **Máquina** (`src/Maquina/DefinicionDeLaMaquina.php`): `SUSPENDIBLES` (`:24`, incluye
  `esperando_cotizacion_complementaria`), `ETAPAS_CON_PREGUNTA` (`:27`), `vencer_cotizacion` esperando_anticipo →
  diagnostico_listo con `cotizacion_vencida` (`:66`), `esperar_respuesta` (emite `pregunta_creada`) y
  `responder_pregunta__<etapa>` con guarda `etapa_pregunta` (emite `pregunta_resuelta`) (`:88-91`), `mapeo_completo`
  (emite `plan_listo`) y `mapeo_con_excedentes` (emite `cotizacion_complementaria_requerida`) (`:92-93`),
  `cotizacion_complementaria_aceptada|rechazada` → plan_listo (`:94-95`), `suspender` y
  `suspender__esperando_respuesta` (guarda audiencia `cliente` y etapa distinta de la gratis) (`:137-138`),
  `reanudar__sin_insumos` (guarda `insumos_completos=false`) → esperando_credencial, `reanudar__extrayendo` (guarda
  `datos_purgados=true`) y `reanudar__<estado>` por `estado_previo` (`:139-143`), `cancelar_rescate` (`:146`).
  **Este plan no cambia la máquina.**
- `MaquinaRescate::aplicar(Rescate $rescate, string $accion, Detalle $detalle = new Detalle): void`
  (`src/Maquina/MaquinaRescate.php:45`): elige la variante `<accion>__*` por guardas (`:49-80`), exige `audiencia`
  al entrar a `esperando_respuesta` (`:90-92`), guarda `estado_previo` al entrar a `suspendido` (`:110-112`), fija y
  limpia `etapa_pregunta`/`audiencia_pregunta` (`:127-135`), actualiza `estado_desde` (`:149`) y escribe, en orden,
  `estado_cambiado`, el evento propio y `eventosAdicionales` (`:164-172`).
- `Detalle(array $datosEvento = [], ?CodigoGap $codigoBloqueo = null, ?string $audiencia = null, array
  $eventosAdicionales = [])` (`src/Maquina/Detalle.php:20-25`).
- `RegistroDeEventos::registrar(Rescate, TipoEvento, array $datos, ?Estado $estadoNuevo): RescateEvento`
  (`src/Eventos/RegistroDeEventos.php:24`, exige transacción abierta) y `registrarHecho(Rescate, TipoEvento, array)`
  (`:53`), que **rechaza** con `hecho_con_transicion` los tipos que emite alguna transición (`:55-56`, `:70`):
  `pregunta_creada`, `pregunta_resuelta`, `plan_listo`, `rescate_suspendido`, `cotizacion_vencida`,
  `cotizacion_complementaria_requerida`. `datos_personales_purgados` y `credencial_borrada` sí son hechos.
- `DatosDeEvento::validar` (`src/Eventos/DatosDeEvento.php:29-40`) solo valida dos tipos; el resto lo valida el schema
  `rescate-evento-v1`, que fija `datos_cotizacion_vencida = {estado_previo}` y
  `datos_cotizacion_complementaria_requerida = {excedentes: volumen}`.
- **Despachador** (`src/Comandos/Despachador.php`): `NO_DISPONIBLES = ['csv_entregado', 'responder_pregunta']`
  (`:41-44`; 4A saca `csv_entregado`), `consultaDelRescate(string $id, ?string $conexion = null): Builder` con candado
  (`:76`), idempotencia por `rescate_comandos` (misma clave y mismo sha256 → 200 con la respuesta guardada; otro sha256
  → 409 `idempotencia_reutilizada`, `:115-122`), `enTransaccion` (relee con candado, registra el comando y un 4xx
  deshace todo: no queda memorizado, `:154-190`), `manejador` (`:287-318`), `CotizacionComplementariaRechazada` solo
  aplica la máquina (`:294`), `Reanudar` solo aplica la máquina (`:303`), `cotizacion()` fija `cubre` (`:321-325`) y
  `cancelar()` borra la clave, suelta el dominio y emite `vista_previa_rechazada_tras_rondas` si corresponde
  (`:387-411`), **sin purgar datos personales**.
- `ReglasDeDatos` (`src/Comandos/ReglasDeDatos.php`): `validar` (`:33`), `base(string $claves)` (`:183`),
  `idOpaco()` (`:244`), `sinRepetidos()` (`:252`); `responder_pregunta` cae en el `default` (`:176-178`).
- `Custodia::borrar(Rescate $rescate, string $motivo): ?array` (`src/Custodia/Custodia.php:159-186`): `null` si no hay
  credencial (idempotente), destruye el archivo, pone `credencial_cifrada = null`, guarda la constancia y emite
  `credencial_borrada` por `registrarHecho`. `guardar(Rescate, CredencialDeOrigen)` (`:71`).
- `Jobs\ValidarCredencial::handle` fija `insumos_completos = true` antes de `iniciar_extraccion`
  (`src/Jobs/ValidarCredencial.php:74`).
- `Panel\AccionesDeCesar::responderPreguntaComoCesar(Rescate, string $actor)` (`src/Panel/AccionesDeCesar.php:114-123`)
  solo mueve la máquina; su docblock dice que guardar la respuesta «es del carril 4». `accionar()` (`:149-164`) escribe
  `rescate_acciones_cesar`. El botón está en `src/Panel/Paginas/VerRescate.php:93`.
- **Esquema** (`database/migrations/2026_11_29_000001_crear_tablas_del_rescate.php`): `rescates.estado_previo` (`:19`),
  `insumos_completos` (`:25`), `datos_purgados` (`:26`), `estado_desde` (`:37`), `cubre` (`:43`), columnas de la
  credencial (`:52-55`); `rescate_comandos` con `creado_en` (`:88-98`). Ninguna columna guarda la última acción del
  cliente: el reloj de T2 se arma con `estado_desde` y `rescate_comandos.creado_en`.
- `Modelos\Rescate::cargaDeGuardas()` (`src/Modelos/Rescate.php:186-202`).
- Rutas (`routes/rescate.php:18-24`): solo `eventos`, `comandos`, `rescates/{id}`, `llave-credenciales`, `cola`. No
  existen `…/plan` ni `…/preguntas` de §7.6. Patrón de controlador: `RescatesController` (`:17-40`, valida el ULID y
  responde 404 `rescate_no_existe`); `Respuestas::error/json` (`src/Http/Respuestas.php:17,35`). La firma del portal
  cubre la URI con query (`src/Http/Middleware/VerificarFirmaPortal.php:71`).
- **Frontera de salida** (`tests/Feature/Red/SalidaUnicaRescateTest.php:7-28`): `Hefesto\Rescate` no puede usar
  `Illuminate\Http\Client` ni ningún cliente HTTP salvo `RedServiceProvider`, y `EscanerDeSalidas`
  (`packages/hefesto-red-segura/src/Arquitectura/EscanerDeSalidas.php:41-44`) prohíbe esos nombres en `src/` **sin
  permiso posible**. Ver D1.
- **Schemas** (`schemas/rescate/`): `rescate-plan-v1` (filas con `maxItems 500`, `recurso_id` `id_opaco`, `origen.url`
  `^https?://`, `destino` nulo u objeto `{modulo, ruta_nueva, entidad}`, `resumen.totales` y `resumen.cobertura`,
  `excedentes` = `volumen`), `rescate-pregunta-v1` (forma exacta de la pregunta), `rescate-comando-v1.schema.json:292`
  (`datos_responder_pregunta`: `pregunta_id` xor `pregunta_ids[1..500]`, `valor` cadena ≤ 200 o lista ≤ 50,
  `respondido_por` `id_opaco`). Fixtures `fixtures/validos/rescate-plan-v1/pagina-1.json` y
  `rescate-pregunta-v1/url-huerfana.json`. **Este plan no cambia ningún schema.**
- Tests: `tests/Pest.php` (`rescate()` `:41`, `sobre()` `:57`, `comando()` `:65`, `llamar()` `:88`); `tests/TestCase.php`
  (sqlite `:memory:`); patrón de eventos emitidos para validar con Node: `tests/Feature/EndurecimientoTest.php:16-22`
  y `schemas/test/rescate-eventos-emitidos.test.mjs`. Las funciones globales `cesar()`, `emitidos()`, `sellar()`,
  `entregar()` ya existen en otros tests: este plan **no declara funciones globales** (usa `tests/Soporte`).

### Contratos del carril 3 **[c3]** (rama local `feature/rescate-diagnostico`, `54cd1575`, 2-dic; sin push ni aprobación)

- `Diagnostico\TipoPlataforma` (`src/Diagnostico/TipoPlataforma.php:10-15`, `esWordpress()` `:18`, `esOdoo()` `:24`).
- `Diagnostico\ReglaDeDestino::para(string $url, TipoPlataforma $plataforma): array{tipo, ruta_nueva, estado,
  codigo_motivo}` (`src/Diagnostico/ReglaDeDestino.php:19`), con `codigo_motivo` ∈ `plataforma_no_soportada`,
  `resolver_por_api`, `consulta_desconocida`, `responde_410`, `entrada_con_fecha`, `producto`, `categoria`, `etiqueta`,
  `entrada_odoo`, `conserva_ruta`, `ruta_no_normalizable` (plan c3 `:863-885`).
- `Diagnostico\PlanPreliminar::armar(array $urls, TipoPlataforma, array $titulos)` (`:15`) → filas `{url, tipo,
  ruta_nueva, estado, codigo_motivo, titulo}`.
- `Diagnostico\TextoDelOrigen::neutralizar(string $texto, int $maximo = 300): string` (`:15`).
- `Diagnostico\PaginaLeida::desdeHtml(string $html, string $url)` (`:49`) con `?string $titulo` (`:34`) y
  `array $formularios` (`:39`).
- `Modelos\RescateDiagnostico` (tabla `rescate_diagnosticos`, PK `rescate_id`, `diagnostico` y `plan_preliminar` json;
  migración `2026_12_01_000001_crear_rescate_diagnosticos.php`).
- `Colas\TrabajoDeRescate` (trait que ya está en el worktree: `src/Colas/TrabajoDeRescate.php:17`; `tries()` `:33`,
  `colaPara()` `:42`, `middleware()` `:54`; plan 4A `:64`).

### Contratos de la Parte A **[4A]** (aún sin código; se citan por su plan)

- `Extraccion\AlmacenDeArtefactos` (plan 4A `:237-247`): `desdeConfig()`, `guardar(Rescate, string $nombre, string
  $contenido, bool $pii): string`, `leer(Rescate, string $ruta): string`, `purgarPii(Rescate): int` y, por el ajuste 5, `borrar(Rescate, string $ruta): bool`. Rutas
  `rescates/<id>/pii/…` (cifrado) y `rescates/<id>/publico/…`.
- `Extraccion\Bitacora::registrar(Rescate, string $accion, string $recurso, int $conteo)` y `verificar(string
  $rescateId, ?array $ancla = null): bool` (plan 4A `:249-260`); `accion`/`recurso` con `^[a-z][a-z0-9_.]{1,63}$`.
- `Extraccion\Unidades` (plan 4A `:405-417`): `sembrar`, `proxima`, `hecha`, `fallo`, `omitir`, `pendientes`,
  `proximaEspera`, `reabrirConDatosPersonales(Rescate): int`; `Extraccion\UnidadNueva(string $clave, string $tipo,
  array $parametros = [])`; modelo `Modelos\RescateUnidad` (tabla `rescate_unidades`, etapa `extraccion`, plan 4A
  `:222-227`); modelo `Modelos\RescateInsumo` (tabla `rescate_insumos`, `:228-230`).
- `Extraccion\PlantillasCsv::conDatosPersonales(string $tipo): bool` y `OBLIGATORIOS_ODOO` (plan 4A `:510`).
- Tipos de unidad (plan 4A `:745`): `wp_rest`, `woo_store`, `woo_rest`, `odoo_rpc`, `csv`, `rastreo`. Artefacto de
  cada unidad = su clave con `:` y `/` cambiados por `-` (plan 4A `:1049`); `resumen-estructural.json` público
  (plan 4A `:924`); `gaps-extraccion.json` público (plan 4A `:1064-1069`).
- `ExtraerRescate` aplica `extraccion_completa` y deja el rescate en `mapeando` (plan 4A `:1068`).
- Disco privado `config('rescate.extraccion.disco')` (plan 4A `:107`, `:197`, `:240`).
- Tabla `rescate_bitacora_datos` (plan 4A `:231-233`): `id`, `rescate_id` (26, sin FK), `accion` (32), `recurso` (64),
  `conteo`, `ocurrido_en`, `hmac_anterior`, `hmac`.
- `Extraccion\ContextoDeExtraccion(Rescate $rescate, string $plataforma, string $esquema, ?string $tipoCredencial)`
  (plan 4A `:750-757`) y `Extractor::ejecutar(ContextoDeExtraccion, RescateUnidad): ResultadoDeUnidad` (plan 4A
  `:748`), que implementa `ExtractorRastreo` (plan 4A `:894`, `:928`).
- `Unidades::omitir(RescateUnidad $u, string $motivo): void` (plan 4A `:413`); el motivo queda en
  `rescate_unidades.motivo_fallo` (`string 64`, plan 4A `:226`).

### Lo que este plan exige a 4A (ajustes antes de sellar 4A o de sellar este)

1. **`reabrirConDatosPersonales` cuenta solo lo que cambia**: actualiza las unidades con `contiene_pii = true` y
   `estado <> 'pendiente'`. Si reabre también las ya pendientes, una segunda purga emitiría otro
   `datos_personales_purgados` y rompería la idempotencia que la Tarea 7 prueba.
2. **La unidad `rastreo:url:<sha1>` guarda la URL bajo la clave `url`** (`parametros['url']`). 4A dice que «los
   `parametros` guardan solo la URL normalizada» (plan 4A `:1012-1013`) sin fijar la clave, y este plan la lee.
3. **`ExtractorCsv` omite la unidad cuyo insumo ya no existe** (`omitir($u, 'insumo_purgado')`) en vez de fallarla
   3 veces: tras la purga de un `hashes_wp` (opcional) no hay clave con que re-extraerlo.

4. **`ExtractorRastreo::ejecutar` vuelve a pasar `parametros['url']` por `UrlDeRastreo::normalizar`** (con el esquema
   del contexto) **antes** de pedirla, y si da `null` la omite (`omitir($u, 'url_no_permitida')`) sin tocar la red. 4A
   solo la normaliza al sembrar (plan 4A `:995-996`), pero el valor queda guardado en la base y la Tarea 7 lo vuelve a
   usar al reanudar (reabre las unidades). La Tarea 9 lo prueba con URLs manipuladas.
5. **`AlmacenDeArtefactos::borrar(Rescate $r, string $ruta): bool`**: borra un artefacto del rescate y devuelve `true`
   si existía. Una ruta fuera de `rescates/<id del rescate>/` lanza `\InvalidArgumentException`. El contrato de 4A
   (plan 4A `:237-247`) no la trae, y la purga de la Tarea 7 la necesita para los insumos CSV con datos personales.

Si al construir alguno no se cumple, el constructor escribe `bloqueo.md` y para.

### Decisiones de este plan ([DA] = decisión del arquitecto, la más conservadora)

1. **Preguntas** (§7.3). Tabla `rescate_preguntas` con clave única `(rescate_id, codigo, clave)`: crear es idempotente
   y un re-mapeo no duplica. Catálogo cerrado en código (`CatalogoDePreguntas`): `destino_de_url_huerfana` y
   `datos_inconsistentes` (subtipos `valor_contradictorio` y `referencia_rota`, D4 acordado con el portal), las dos de
   audiencia `cliente`, agrupables y **bloqueantes de `mapeando`**. La huérfana nunca se responde sola: al 7.º día sin
   respuesta suspende T2. `datos_inconsistentes` vence a los 7 días corridos y entonces pasa **siempre** a
   `pedir_revision_hefesto` (nunca a otra opción) [DA: el plazo que afecta al cliente lo confirma César].
2. **Eventos de preguntas.** Al detener `mapeando`, `esperar_respuesta` lleva la primera pregunta nueva en
   `datosEvento` y las demás en `eventosAdicionales` (un `pregunta_creada` por pregunta, después de
   `estado_cambiado`, T9). Al responder la última bloqueante, `responder_pregunta` lleva las resueltas igual. Si la
   respuesta no cambia de estado (quedan otras abiertas), cada `pregunta_resuelta` se escribe con
   `RegistroDeEventos::registrar(..., null)` dentro de la transacción del comando (D5). `pregunta_resuelta` lleva
   `{pregunta_id, codigo, respondida_en}`: **sin el valor ni el autor** (minimización; el autor queda en la tabla y
   en `rescate_comandos.actor`).
3. **Respuesta** (`responder_pregunta`). Errores: 404 `pregunta_no_existe` (también si la pregunta es de otro
   rescate: IDOR), 409 `pregunta_ya_respondida`, 422 `valor_invalido`, 422 `preguntas_no_agrupables` (lote con
   distinto código, no agrupable u opciones distintas), 409 `pregunta_no_es_del_cliente` (audiencia `cesar` desde el
   portal), 409 `transicion_no_permitida` (rescate final o `suspendido`). Lista nueva para el portal: D6.
4. **Plan** (§10.3). Tabla `rescate_plan_filas`, regenerable: `ArmadorDelPlan` la reconstruye entera y de forma
   determinista desde los artefactos de 4A, el plan preliminar [c3], las respuestas y el rechazo de excedentes. Así
   «el plan y las respuestas se conservan» (T2) sin guardar estado frágil: las respuestas viven en
   `rescate_preguntas`. Ninguna fila lleva datos personales: clientes y pedidos son `recurso_id` opacos con
   `origen.api_ref`, sin nombres ni correos.
5. **Reglas de destino definitivas** (`ReglasDeDestinoDefinitivas`), en orden, gana la primera:
   (a) la URL normalizada tiene recurso extraído → la fila del recurso;
   (b) `ReglaDeDestino::para` **[c3]**;
   (c) `resolver_por_api` (`?p=`, `?page_id=`, `?cat=`, `?product=`) se resuelve con el índice de recursos → fila
   `url` con el destino del recurso, `codigo_motivo = consulta_resuelta`;
   (d) `responde_410` → `no_se_migra`;
   (e) página de adjunto (`media.link`) → al destino de la página que lo usa (`adjunto_a_pagina`) o, sin padre, a
   `{modulo: medios, ruta_nueva: null, entidad: medio}` (`adjunto_a_medio`) (D3);
   (f) en WordPress, Woo y Odoo, una regla con ruta pero **sin recurso** es huérfana con `sugerido` = esa ruta;
   (g) todo lo que siga sin ruta y no sea 410 es huérfano con `sugerido = /` → pregunta `destino_de_url_huerfana`.
   Las respuestas: `redirigir_a_sugerido` → `{redirecciones, <sugerido>, null}`, `redirigir_a_inicio` → `/`,
   `responder_410` → `no_se_migra`/`responde_410`. Los parámetros de seguimiento se ignoran al comparar y se
   conservan al redirigir (eso último es del módulo `redirecciones`, carril 6).
6. **Cobertura** (`resumen.cobertura`): cuentan las filas con `origen.url` y `tipo` ∈ {`pagina`, `entrada`,
   `producto`, `categoria`, `url`}. `con_301` = con `destino` no nulo y estado distinto de `no_se_migra` (incluye
   la ruta conservada, que no redirige, y el adjunto sin padre que va a `medios` con ruta nula); `con_410_decidido` = `no_se_migra`; `sin_decidir` = el resto. `plan_listo`
   exige `sin_decidir = 0`: como toda URL sin ruta genera pregunta, `sin_decidir > 0` al cerrar es un error de
   programación y el trabajo lanza `\LogicException('plan_con_urls_sin_decidir')`.
7. **Plataforma `otro`.** Cada página rastreada conserva su ruta normalizada con estado `necesita_persona` y
   `codigo_motivo = plataforma_no_soportada`: tiene recurso y ruta, así que no queda sin decidir.
8. **Excedentes** (§16.8): `max(0, filas vivas − cubre)` para `productos` (filas `producto`), `paginas` (filas
   `pagina`, sin entradas, igual que el tramo del carril 3), `clientes` y `pedidos`; `medios_bytes = 0` y
   `horas_persona = 0` en esta versión (D2). «Viva» = estado distinto de `no_se_migra`. `cubre` nulo cuenta como cero.
   El rechazo de la cotización complementaria marca `rescates.excedentes_rechazados_en` y deja las filas sobrantes de
   cada tipo (por `orden`) en `no_se_migra`/`fuera_de_cotizacion`.
9. **Puente a `extract-ir`** (§9.4, §18.1). Puerto `ExtractIr\ExtractorDeIr` con un doble en los tests y
   `ExtractorDeIrNoConfigurado` por omisión (falla cerrado: no llama a nadie). Manda solo el resumen estructural de 4A
   con `llm: false` y `slug = rescate_<ulid en minúsculas>` (cumple `^[a-z][a-z0-9_]{1,39}$` de
   `synthesizer.py:20` en `feature/scaffold-import`). Reintentos con la unidad `mapeo:extract_ir` de 4A (3 intentos y
   espera exponencial). Si no se obtiene el IR, el mapeo sigue: la fila `componente` del gap `campos_propios` queda
   `necesita_persona` y nada del IR entra al plan. El
   **adaptador HTTP** vive en la app host (D1 decidido): Tarea 10. El paquete conserva su única salida a red.
10. **Reloj de T2** [D2, decidido]: «sin un comando del cliente» = `max(estado_desde, último rescate_comandos.creado_en del
    rescate) ≤ ahora − 7 días`. Suspenden los `SUSPENDIBLES` de la máquina y `esperando_respuesta` de audiencia
    `cliente`; nunca un estado gratis ni uno anterior al anticipo.
11. **Purga** (§8, §9.4) al entrar a `suspendido` y al cancelar: `purgarPii` **[4A]** (solo `pii/` de ese rescate),
    `reabrirConDatosPersonales` **[4A]**, borrado de los `rescate_insumos` personales (y de sus artefactos) y **borrado
    de la credencial** (`Custodia::borrar`, motivo `vencimiento` al suspender y `cancelacion` al cancelar). **D3
    decidido: gana la purga** (minimización, Ley 21.719): no se guarda ninguna clave para volver a extraer datos ya
    purgados; el cliente los vuelve a entregar. Si se borró la credencial o un CSV obligatorio de Odoo →
    `insumos_completos = false`. Si no había nada personal, no hay evento ni `datos_purgados`, la clave sigue (hasta
    los 30 días del punto 13) y reanudar vuelve a `estado_previo`. Con
    purga: `datos_purgados = true`, una línea `purga`/`pii` en la bitácora y `datos_personales_purgados {motivo,
    archivos, unidades_reabiertas, insumos_borrados}` (solo conteos).
12. **Reanudar** limpia `datos_purgados` tras aplicar la máquina. Con la clave o un CSV obligatorio borrados, la
    máquina va a `esperando_credencial` (`reanudar__sin_insumos`) y el cliente entrega de nuevo; si solo se purgó lo
    que el sitio público vuelve a dar (o `hashes_wp`, opcional), va a `extrayendo` y `ExtraerRescate` de 4A re-extrae
    las unidades reabiertas (pasando cada URL de rastreo otra vez por la frontera SSRF, ajuste 4).
13. **Borrado de claves** (§9.2): una sola tarea. `suspendido` ≥ 30 días con credencial → `Custodia::borrar(…,
    'vencimiento')` y, si el tipo es `woo_rest` u `odoo_api_key`, `insumos_completos = false` (reanudar pide la clave
    de nuevo). `en_produccion`, `estable` o `cancelado` con credencial (no debería pasar) → borrar con motivo `corte`
    o `cancelacion` y `Log::critical('rescate.clave_fuera_de_plazo', {rescate_id, estado})`.
14. **Cancelación a 90 días** y `cancelar_rescate` del portal comparten `Comandos\Cancelacion` (sale de
    `Despachador::cancelar`, `:387-411`, sin cambiar su conducta) y ahora además purgan (§9.4).
15. **Cotización a 30 días** (§8 y §13 corregidos en `origin/feature/rescate-spec` `2412daa3`): `esperando_anticipo`
    con 30 días → `vencer_cotizacion`, que vuelve a `estado_previo` (`diagnostico_listo`) y emite `cotizacion_vencida`
    con `datosEvento = ['estado_previo' => 'diagnostico_listo']` (forma del schema). Nunca existe un estado `vencido`
    (§16.1); un test lo comprueba sobre el enum `Estado`.
16. **Programación**: `rescate:mapear-pendientes` cada minuto y `rescate:plazos` cada hora, los dos
    `withoutOverlapping()`. Cada tarea relee el rescate con candado y re-comprueba su condición dentro de la
    transacción: dos corridas = un efecto.
17. **IA: no.** El plan nunca llama al LLM (§18.1): `arch` sobre `Hefesto\Rescate\Mapeo`, `Preguntas` y `Plazos`.
    El mapeo tampoco sale a la red del origen (no usa `ClienteDeOrigen` ni `Hefesto\RedSegura`).

### Contradicciones y decisiones (D1–D6 y §13 decididos por dev-8a el 3-dic)

- **D1 — Frontera de salida vs. puente HTTP a `extract-ir`.** §9.4 pide mandar el resumen a `extract-ir` (HTTP,
  `POST /importer/v1/extract-ir`, bearer, `feature/scaffold-import:data-py/src/hefesto_data/importer/api.py:59`),
  pero `SalidaUnicaRescateTest` y `EscanerDeSalidas` (paquete compartido con el portal) prohíben todo cliente HTTP en
  `src/` del motor, y `ClienteHttpSeguro` no llega a hosts internos (anti-SSRF). Opciones: (A) adaptador en la app
  host de la isla `rescate`, fuera del paquete; (B) abrir una excepción con nombre en la frontera (toca
  `hefesto-red-segura`, compartido). **Decidido: A** (Tarea 10). Es una llamada interna a un host fijo de
  configuración; el cliente nunca decide la URL. Sigue pendiente que `feature/scaffold-import` (#141) llegue a
  `origin/develop`, y cómo la app generada desde `host/scaffold.json` incorpora `host/src` (lo resuelve el scaffold).
- **D2 — Decidido como propone este plan.** Datos que el plan no tiene: `medios_bytes` (4A no descarga medios) y `horas_persona` (las horas las
  confirma César) quedan en 0. Y el reloj de T2 usa `rescate_comandos`, que no distingue un comando del cliente de uno
  del portal (`pago_registrado`).
- **D3 — Decidido: gana la purga.** Ver puntos 11 y 12. La ruta de un adjunto sin padre la fija el módulo `medios`
  (carril 6).
- **D4 — Decidido con el portal (dev-45):** subtipos `valor_contradictorio` (`usar_valor_de_origen_mas_reciente`
  solo si el origen trae fecha confiable y comparable, `omitir_registro`, `pedir_revision_hefesto`) y
  `referencia_rota` (`omitir_registro`, `pedir_revision_hefesto`); hasta 20 ejemplos con `id_externo` y campo, nunca
  valores, más el total afectado; vence a los 7 días a `pedir_revision_hefesto`. **Pendiente de confirmar con el
  portal:** `rescate-pregunta-v1` solo admite parámetros escalares (`maxProperties: 10`, string/int/bool), así que los
  ejemplos viajan como un string `id=campo,id=campo,…` (Tarea 1). Si el portal prefiere una lista, hay que cambiar el
  schema (carril 1). **Fuera de alcance:** bloquear solo los registros en conflicto en vez de todo el mapeo no es
  trivial con el modelo actual (la máquina solo sale de `mapeando` sin preguntas abiertas y `responder_pregunta` solo
  vale en `esperando_respuesta`).
- **D5 — Decidido como propone este plan: `pregunta_resuelta` sin transición.** `registrarHecho` rechaza el tipo a
  propósito (`:55-56`). Este plan usa `registrar(…, null)` dentro de la transacción del comando cuando la respuesta no
  cambia de estado. No se agrega un método nuevo a `RegistroDeEventos`.
- **D6 — Códigos de error nuevos** para el portal: `plan_no_existe` y `parametros_invalidos` **aprobados**;
  `pregunta_no_existe`, `valor_invalido`, `preguntas_no_agrupables`, `pregunta_no_es_del_cliente` y
  `pregunta_no_es_de_cesar` se informan al portal con el plan. `pregunta_ya_respondida` ya está en §7.3.
- **§13 ↔ §16.1 — Resuelto:** §16.1 eliminó el estado `vencido`, no el vencimiento de la cotización; la spec quedó
  corregida en `origin/feature/rescate-spec` (`2412daa3`, §8 y §13). Se implementa `vencer_cotizacion` (punto 15).
- **http (§9.1):** el rastreo puede ir por http si el sitio solo sirve http; la Tarea 9 prueba que por http nunca
  viaja una credencial ni una cookie.
- **Contradicción spec §7.1 T2 ↔ código:** la lista de T2 no incluye `esperando_cotizacion_complementaria`, pero su fila
  de §7.1 y `SUSPENDIBLES` (`DefinicionDeLaMaquina.php:24`) sí. Se sigue el código.
- **Contradicción spec §9.4 ↔ carril 1:** §9.4 pide purgar en `cancelado` y `Despachador::cancelar` no lo hace. Este
  plan lo agrega (punto 14).
- **Contradicción con el encargo:** el carril 3 sí está en una rama (local, sin push, `feature/rescate-diagnostico`,
  `54cd1575`), aunque no aprobado ni integrado en esta.
- **Panel:** el formulario de Filament para que César elija la opción de su pregunta es UI y queda fuera (§17.5).
  Este plan deja el método de dominio y protege el botón actual (Tarea 2).

## Frontera SSRF

- **El plan 4B no usa `parametros['url']` para red.** Lo lee solo `FuenteRastreo` (Tarea 4) como dato: el origen de
  una fila del plan y la clave de comparación de las reglas de destino. Ninguna clase de `Mapeo`, `Preguntas`,
  `Plazos`, `ExtractIr` ni `Jobs\MapearRescate` usa `ClienteDeOrigen`, `Hefesto\Rescate\Red`, `Hefesto\RedSegura` ni
  un cliente HTTP (tests `arch` de las Tareas 5, 6 y 7, y la Tarea 9 corre el mapeo entero con `TransporteFalso`
  y comprueba cero solicitudes).
- **De dónde sale la URL:** nunca la decide el cliente. La siembra el rastreo de 4A sobre el dominio verificado,
  normalizada por `UrlDeRastreo::normalizar` (plan 4A `:995-1013`). Toda descarga pasa por `ClienteHttpSeguro`
  (`packages/hefesto-red-segura`: resolución fijada, redes prohibidas que incluyen `169.254.0.0/16`, redirecciones
  manuales revalidadas; probado en `tests/Politica/RedesProhibidasTest.php` y `tests/ClienteHttpSeguroTest.php`).
- **Por qué hace falta más:** el valor queda guardado en la base. Todo código que lo vuelva a usar tiene que volver a
  validarlo: (a) `FuenteRastreo` lo pasa de nuevo por `UrlDeRastreo::normalizar` antes de ponerlo en el plan (si da
  `null`, la fila no lleva la URL); (b) al reanudar, 4A vuelve a pedir las unidades reabiertas, y por eso el ajuste 4
  exige que `ExtractorRastreo::ejecutar` la re-normalice antes de la red y que la descarga siga pasando por
  `ClienteHttpSeguro`.
- **Tests rojos (Tarea 9):** URL guardada manipulada con otro host, con IP literal `169.254.169.254`, con
  `127.0.0.1`, con `http` cuando `origen_https` es `true`, y con usuario y clave. Todas se rechazan sin llegar al
  transporte (`TransporteFalso` sin solicitudes). Más: por http nunca viaja `Authorization` ni `Cookie`.
- **`extract-ir`** (Tarea 10): llamada interna a una URL fija de configuración; ningún dato de la petición elige el
  host. Un test lo comprueba.

## Respuesta a la crítica

La primera crítica la hizo opus el 3-dic. La zona es sensible, así que antes de sellar falta la vuelta de los críticos
de otra casa. Las 13 objeciones son reales y están aplicadas; la 1, la 4 y la 8 se aplicaron con un ajuste a la
corrección propuesta (motivo en cada fila). Ninguna se rechaza.

| # | Objeción | Decisión |
|---|---|---|
| 1 | El adaptador `Hefesto\Rescate\Host` cae en el `arch` de `SalidaUnicaRescateTest.php:7-20` | **Aplicada con otro nombre.** La corrección propuesta, `Hefesto\RescateHost`, también falla: Pest filtra por prefijo de texto (`LayerLeave::leaveByNameStart`, `substr(...) === $prefijo`, `ta-tikoma/phpunit-architecture-test/src/Elements/Layer/LayerLeave.php:31-38`, la dependencia que usa `pestphp/pest-plugin-arch` para `ignoring` y `expect`), y `Hefesto\RescateHost` empieza por `Hefesto\Rescate`. Queda `Hefesto\HostRescate` en la línea de `composer.json`, las convenciones, los `use` del test, el texto de la Tarea 10 y el `arch` final (`not->toUse('Hefesto\HostRescate')`). |
| 2 | `DatosDeMapeo::redFalsa` choca con `toOnlyBeUsedIn` (`:22-25`) | **Aplicada.** `redFalsa` sale de `DatosDeMapeo` y de la lista de archivos de la Tarea 9. La red falsa se arma en el `beforeEach` de `FronteraSsrfTest.php`, como en `PuertaDeRedSeguraTest.php:24-29`. |
| 3 | «sin nada personal…» va a `esperando_credencial` por `reanudar__sin_insumos` (`DefinicionDeLaMaquina.php:139`) | **Aplicada.** El rescate se crea con `'insumos_completos' => true`. |
| 4 | `new DateTimeImmutable` ignora `setTestNow` | **Aplicada.** Las 11 llamadas pasan a `CarbonImmutable::now()`, con su `use`. Las 11 están en `PuenteExtractIrTest`. `MapearRescateTest` y `FronteraSsrfTest` no llaman a `PuenteExtractIr::ejecutar` con una fecha (grep de `DateTimeImmutable` sobre el plan: solo la firma `:1873` y ese test), así que no había nada que cambiar en ellos. |
| 5 | `ejecutar($r, now())` da `TypeError` | **Aplicada.** Queda `now()->toImmutable()`. |
| 6 | `AlmacenDeArtefactos::borrar` no está en el contrato de 4A | **Aplicada** con la segunda opción, el ajuste 5 a 4A: `borrar(Rescate, string $ruta): bool`, que rechaza rutas fuera del rescate. La primera opción (guardar los insumos como PII) cambia la forma de almacenar de 4A, y no hace falta. «Fuera de alcance» pasa a decir cinco ajustes. |
| 7 | T2 puede suspender antes de que venza `datos_inconsistentes` | **Aplicada.** Se agrega una regla a `sigueVigente`: no suspende si todas las abiertas que bloquean son `datos_inconsistentes` con `suspende_en > ahora`. Se suma un test con plazo de 10 días: al día 8 no suspende, y con una huérfana abierta sí. `suspende_en` queda documentado como plazo mínimo, salvo en `datos_inconsistentes`, donde es el vencimiento. |
| 8 | `Url::limpiar` por subcadena se come `author` | **Aplicada.** El filtro pasa a comparar por segmento: corta por `_ . [ ] -` y por el paso de minúscula a mayúscula, así `apiKey` y `accessToken` siguen cayendo. La expresión propuesta solo cortaba por `_`/`-` y dejaba pasar `apiKey`. Se mantienen `utm_` como prefijo y `gclid`/`fbclid` exactos, y se suma `clave`. El dataset gana tres filas: `author=2`, `hotel`/`filename` con `apiKey`, y `user_name`/`access-token`/`UTM_Campaign`. |
| 9 | Falta `mapeo` en los archivos de la Tarea 1 | **Aplicada.** |
| 10 | `insertOrIgnore` en lote es ambiguo | **Aplicada.** Una fila a la vez, con columnas serializadas a mano y el resultado `1` como prueba de creación, y después se releen los modelos. El lote se valida antes, para que el `IGNORE` solo absorba la clave única. Test nuevo: una pregunta existente más una nueva devuelve solo la nueva. |
| 11 | El dataset de `BorradoDeClaves` no tiene caso negativo | **Aplicada.** Se agrega `wp_app_password` (`ReglasDeDatos.php:166`) con `false`: conserva `insumos_completos` y `reanudar` vuelve a `plan_listo`. |
| 12 | Dependencias sin citar, y la marca final con el plan en BORRADOR | **Aplicada.** Se citan con línea `rescate.extraccion.disco`, `rescate_bitacora_datos`, `ContextoDeExtraccion`, `Extractor::ejecutar`/`ExtractorRastreo`, `Unidades::omitir` con `motivo_fallo`, y `Colas\TrabajoDeRescate` (existe: `src/Colas/TrabajoDeRescate.php:17`). La marca `PLAN_LISTO` vuelve al final, pero el encabezado ya no dice «BORRADOR»: dice «sin sellar hasta pasar la crítica de otra casa» y lista las condiciones de sellado, así que no hay contradicción. `src/Diagnostico` y `src/Extraccion` siguen sin existir en el worktree, y eso ya lo cubren los prerrequisitos 1 y 2 del encabezado. |
| 13 | `texto_corto` guarda texto libre que ninguna purga toca | **Aplicada** con la segunda opción: `purgar` pone `valor = null` en las respuestas `texto_corto` y lo registra en la bitácora, con su test. No se quita el tipo porque la spec §7.3 (línea 349) lo define en el contrato `rescate-pregunta-v1`. |

La línea literal del bloque VERIFICAR y los flags de Pest no cambian. Además de la crítica, en esta vuelta (4-dic) el
plan suma: el commit del constructor sin `core.hooksPath` (`git -c core.fsmonitor=false commit --only -- <rutas>`) y la
sección «Hooks omitidos»; todo lo pesado por `~/bin/carga-segura`; la prohibición explícita de `docker`, `gh`, push y
red; constructor Codex y revisión Gemini; y el «Final remoto» con los nombres exactos de los jobs.

## Respuesta a la crítica (Codex, 4-dic)

agy sin sesión, 4-dic. Por excepción de Brain criticó Codex y el plan se sella con ARQ_CRITICA_PLAN=0.

Veredicto literal en `.superpowers/minimax/rescate-plan-mapeo/critica-codex.txt` (OBJECIONES, 9). Cada una se comprobó
contra el plan, el schema y el código del worktree.

| # | Objeción | Decisión |
|---|---|---|
| 1 | El test Node valida cero archivos si falta `vendor/autoload.php` | **Corregida, en parte.** Es cierto que hoy no hay `vendor/` y que el test pasaba vacío. La verificación de este plan (Tarea 3 y final 4) corre `node --test` con `RESCATE_EMITIDOS_OBLIGATORIOS=1`, y con eso exige los dos directorios y los dos archivos. No se exige «siempre»: el job `Compilador de manifiestos UI y candado de deriva` (`esquemas-ui.yml:45`) corre `schemas/test/*.test.mjs` sin PHP y fallaría siempre. Se agrega al encabezado que el arquitecto corre `composer install` en el paquete antes de la línea base. |
| 2 | Las reglas de `responder_pregunta` no calcan el schema (mínimos de 1) | **Corregida.** Las reglas quedan iguales a `rescate-comando-v1.schema.json:305-310` (0..200, 0..50). La no-vaciedad pasa a ser regla de dominio de `Preguntas::responder` (422 `valor_invalido`), con los tests «texto vacío» y «múltiple vacía», más «valor vacío» en el dataset de errores. |
| 3 | El orden por `clave` contradice el test de la tienda | **Rechazada.** El orden lexicográfico de las claves del fixture es justo el que espera el test: `woo:store:products:1` < `woo:v3:customers:1` < `woo:v3:orders:1` < `wp:media:1` < `wp:pages:1` < `wp:posts:1`, porque `o` (0x6F) < `p` (0x70) en `woo` frente a `wp`. Codex supuso que `wp:` iba antes que `woo:`. |
| 4 | El `Str::slug(name)` de Odoo puede filtrar datos personales | **Rechazada, con aclaración en el plan.** El slug reproduce la URL pública que Odoo ya publica (`/shop/<slug>-<id>`). Un identificador opaco rompería el calce de la redirección, que es el propósito de la fila. Solo entran nombres de producto y categoría (catálogo); `res.partner` y los pedidos no generan slug ni URL. El encabezado de la tabla decía que todo pasaba por `neutralizar`: ahora declara esta excepción y su motivo. |
| 5 | `MapearPendientes` «de a 500» puede dejar rescates fuera | **Corregida.** `chunkById(500)` hasta agotar los ids, sin `limit` ni `take`, y un test con 501 rescates que exige cada id encolado exactamente una vez. |
| 6 | La integración del adaptador en producción no se verifica | **Rechazada como fuera de alcance, con la consecuencia escrita.** Cargar `host/src` y registrar `HostServiceProvider` en la app generada es del scaffold (#141, `feature/scaffold-import`). Generar una app no cabe en este carril: el constructor no tiene red ni Docker. Mientras tanto, producción resuelve `ExtractorDeIrNoConfigurado`, que falla cerrado y deja la unidad omitida con `extract_ir_no_configurado`. Eso queda escrito en «Fuera de alcance». |
| 7 | El tope de bytes no evita bufferizar una respuesta enorme | **Corregida.** El adaptador lee con `stream => true`, en trozos de 8192 bytes, y corta al pasar `maxIrBytes`. Si `Content-Length` ya excede el tope, rechaza sin leer. Quedan prohibidos `body()`, `json()` y `getContents()` sobre el 200. Hay dos tests nuevos: un `PumpStream` sin fin (si se leyera entero, el test no terminaría) y un `Content-Length` excesivo. |
| 8 | http con `red_interna=true` depende de una condición externa | **Rechazada.** `red_interna` activa es una decisión de César que no se reabre. Por omisión es `false` y solo se admite https (regla 1). El candado que verifica la red `internal: true` exclusiva es el entregable del carril `rescate-compose-extract-ir` y de `infra-contabo` («Fuera de alcance»), no de este paquete. |
| 9 | `pint --test` no sigue la regla del repo | **Corregida.** Antes de cada commit con PHP, el constructor corre `vendor/bin/pint --dirty --format agent` en el paquete (`CLAUDE.md:225`). `pint --test` queda solo en la verificación final. |

Además, `$S` queda definido al inicio del plan, y ningún comando de `verificar.sh` lleva comillas simples anidadas.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **Sí, dos.**
- **Strategy** — https://refactoring.guru/es/design-patterns/strategy
  - Regla de conveniencia (de `claude-arquitecto.sh patron strategy`): «Conveniente cuando un switch/match evalúa tipos
    o estados con 3 o más ramas, o hay un mapa de reglas de negocio con 3+ entradas. Con 2 ramas no conviene: un if
    basta.»
  - Caso: 5 fuentes de filas con la misma interfaz (`Mapeo\Fuentes\FuenteDeFilas`): `FuenteWordpress`,
    `FuenteWoocommerce`, `FuenteOdoo`, `FuenteCsv` y `FuenteRastreo`. `ArmadorDelPlan` elige por el `tipo` de la
    unidad de 4A. Es el espejo de los extractores de 4A (también Strategy).
- **Template Method** — https://refactoring.guru/es/design-patterns/template-method
  - Regla de conveniencia (de `claude-arquitecto.sh patron template-method`): «Aplica Template Method sólo si se cumple
    alguna de las 2 condiciones de aplicabilidad del sitio; si el caso es único o trivial, una función o una rama
    condicional basta.» Se cumple la segunda: «muchas clases que contengan algoritmos casi idénticos, pero con
    algunas diferencias mínimas».
  - Caso: 5 tareas de plazo (`VencerCotizacion`, `VencerPreguntasInconsistentes`, `SuspenderPorInactividad`,
    `BorradoDeClaves`, `CancelarPorAbandono`)
    con el mismo esqueleto: candidatos por reloj → transacción → relectura con candado → re-comprobación →
    efecto. `Plazos\TareaDePlazo::correr()` es `final`; las subclases solo definen `candidatos`, `sigueVigente`,
    `aplicar` y `nombre`.
- **Chain of Responsibility**, evaluado y descartado: `ReglasDeDestinoDefinitivas` tiene 7 reglas en orden, por debajo
  del umbral de la regla («más de 10 ramas de complejidad ciclomática»). Un método con retornos tempranos basta.
- No se introduce ningún otro patrón.

## Convenciones (valen para todas las tareas)

- Código: `src/Preguntas/` (`Hefesto\Rescate\Preguntas`), `src/Mapeo/` y `src/Mapeo/Fuentes/`
  (`Hefesto\Rescate\Mapeo`), `src/ExtractIr/`, `src/Plazos/`, `src/Http/Controladores/`, `src/Jobs/`,
  `src/Consola/` (la que crearon el carril 3 y 4A), modelos en `src/Modelos/`; el adaptador de la app host en
  `host/src/` (`Hefesto\HostRescate`, Tarea 10). Tests en `tests/Feature/Mapeo/`, `tests/Feature/Plazos/` y
  `tests/Feature/Host/`. Soportes nuevos en `tests/Soporte/` (namespace `Hefesto\Rescate\Tests\Soporte`). Ninguna
  función global nueva en los tests.
- Datos de prueba **sintéticos**: correos `@demo.invalid`, RUT `11.111.111-1`, nombres «Cliente Uno», dominio
  `ejemplo.cl` (el que crea `rescate()`), claves `ck_` aleatorias. Nada de un sitio real (Ley 17.336).
- `declare(strict_types=1);` en todo PHP nuevo. PHPStan nivel 8 y `pint --test` en verde. Sin `@phpstan-ignore` en
  `src/`.
- Ningún log, excepción, evento, bitácora, `motivo_fallo` ni parámetro de pregunta lleva correos, RUT, nombres de
  clientes, la clave ni cuerpos. Las excepciones propias llevan solo un código (`^[a-z][a-z0-9_]{2,63}$`). Los textos
  del origen que van a una fila o a una pregunta (títulos, nombres de producto) pasan por
  `TextoDelOrigen::neutralizar` **[c3]**. Las URLs se guardan sin fragmento y sin los parámetros que parecen token
  (`key`, `token`, `consumer_*`, `pass*`).
- Reloj: los tests fijan la hora con `Illuminate\Support\Carbon::setTestNow(...)` y la sueltan en `afterEach`.
- Configuración nueva en `config/rescate.php` (solo estas claves):
  ```php
  'plazos' => [
      'suspension_dias' => 7,
      'borrado_clave_dias' => 30,
      'cancelacion_dias' => 90,
      'cotizacion_dias' => 30,
  ],
  'mapeo' => [
      'plazo_inconsistentes_dias' => 7,   // decisión de César (3-dic): 7 días por omisión, configurable
  ],
  'plan' => ['por_pagina' => 100, 'max_por_pagina' => 500],
  'extract_ir' => [
      'max_cuerpo_bytes' => 2097152, 'max_ir_bytes' => 5242880,
      // Solo los lee el adaptador de la app host (Tarea 10). URL fija de un servicio interno; nunca sale de un dato del rescate.
      'url' => env('RESCATE_EXTRACT_IR_URL'), 'token' => env('RESCATE_EXTRACT_IR_TOKEN'), 'timeout' => 10,
      // Si está, manda sobre 'token': archivo con (modo & 0o137) === 0 (p. ej. 0440, dueño 10001, grupo 10010) dentro de la CARPETA que el compose monta en solo lectura
      // (no el archivo suelto: un bind de archivo deja ver el inode viejo tras la rotación). Se relee en cada llamada.
      // Convención del compose endurecido: variable *_FILE con ruta bajo /run/secrets/ (p. ej. /run/secrets/extract-ir/token).
      // 'token_archivo' queda como clave interna de config.
      'token_archivo' => env('RESCATE_EXTRACT_IR_TOKEN_FILE'),
      // true solo si la isla comparte con extract-ir una red Docker `internal: true` exclusiva (candado en infra-contabo).
      // Con false, solo se admite https.
      // true solo con el literal true; '1', 'yes' o ausente → false. Infra solo la pone si la isla declara la red interna.
      'red_interna' => env('RESCATE_EXTRACT_IR_RED_INTERNA', false) === true,
  ],
  ```
  Cada test fija lo que necesita con `config([...])`, `Storage::fake('rescate-privado')` y
  `config(['rescate.bitacora.clave' => str_repeat('b', 32)])`.

### Soporte común — `tests/Soporte/DatosDeMapeo.php` (se escribe en la Tarea 1 y se amplía en las Tareas 3 y 4)

```php
<?php

declare(strict_types=1);

namespace Hefesto\Rescate\Tests\Soporte;

use Hefesto\Rescate\Diagnostico\PlanPreliminar;
use Hefesto\Rescate\Diagnostico\TipoPlataforma;
use Hefesto\Rescate\Extraccion\AlmacenDeArtefactos;
use Hefesto\Rescate\Extraccion\UnidadNueva;
use Hefesto\Rescate\Extraccion\Unidades;
use Hefesto\Rescate\Modelos\Rescate;
use Hefesto\Rescate\Modelos\RescateDiagnostico;
use Hefesto\Rescate\Modelos\RescatePregunta;
use Hefesto\Rescate\Modelos\RescateUnidad;
use Hefesto\Rescate\Preguntas\PreguntaNueva;
use Hefesto\Rescate\Preguntas\Preguntas;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;

final class DatosDeMapeo
{
    public static function huerfana(string $url, string $sugerido = '/'): PreguntaNueva
    {
        return new PreguntaNueva('destino_de_url_huerfana', sha1($url), ['url' => $url, 'sugerido' => $sugerido]);
    }

    /** Un rescate en esperando_respuesta (etapa mapeando) con $n preguntas huérfanas abiertas. */
    public static function esperandoRespuesta(int $n, string $dominio = 'ejemplo.cl'): array
    {
        $r = rescate('mapeando', ['dominio' => $dominio, 'dominio_registrable' => $dominio, 'insumos_completos' => true]);
        $preguntas = DB::transaction(function () use ($r, $n): array {
            $nuevas = app(Preguntas::class)->crear($r, array_map(
                static fn (int $i): PreguntaNueva => self::huerfana('https://'.$r->dominio.'/promo-'.$i),
                range(1, $n),
            ));
            app(Preguntas::class)->detenerSiHayAbiertas($r, $nuevas);

            return $nuevas;
        });

        return [$r->refresh(), $preguntas];
    }

    /** @param array<string, mixed> $atributos  una pregunta escrita directo (para tipos y audiencias que el catálogo no crea) */
    public static function preguntaDirecta(Rescate $r, array $atributos = []): RescatePregunta
    {
        return RescatePregunta::query()->create(array_merge([
            'id' => (string) Str::ulid(),
            'rescate_id' => $r->id,
            'codigo' => 'destino_de_url_huerfana',
            'clave' => bin2hex(random_bytes(8)),
            'audiencia' => 'cliente',
            'tipo' => 'opcion_unica',
            'parametros' => ['url' => 'https://'.$r->dominio.'/x', 'sugerido' => '/'],
            'opciones' => ['redirigir_a_sugerido', 'redirigir_a_inicio', 'responder_410'],
            'bloquea' => ['mapeando'],
            'agrupable' => true,
            'estado' => 'abierta',
            'creada_en' => now(),
            'suspende_en' => now()->addDays(7),
        ], $atributos));
    }

    /** @param list<string> $urls */
    public static function diagnostico(Rescate $r, string $plataforma, array $urls = []): void
    {
        RescateDiagnostico::query()->create([
            'rescate_id' => $r->id,
            'diagnostico' => ['plataforma' => ['tipo' => $plataforma], 'origen_https' => true, 'gaps' => []],
            'plan_preliminar' => PlanPreliminar::armar($urls, TipoPlataforma::from($plataforma), []),
            'sha256' => str_repeat('a', 64),
            'generado_en' => now(),
        ]);
    }

    /** @param array<string, scalar|null> $parametros  una unidad de extracción hecha, con su artefacto */
    public static function unidad(Rescate $r, string $clave, string $tipo, string $contenido, bool $pii = false, array $parametros = [], int $registros = 1, string $extension = 'json'): RescateUnidad
    {
        $unidades = app(Unidades::class);
        $unidades->sembrar($r, 'extraccion', [new UnidadNueva($clave, $tipo, $parametros)]);
        $unidad = RescateUnidad::query()->where('rescate_id', $r->id)->where('etapa', 'extraccion')->where('clave', $clave)->sole();
        $ruta = AlmacenDeArtefactos::desdeConfig()->guardar($r, str_replace([':', '/'], '-', $clave).'.'.$extension, $contenido, $pii);
        $unidades->hecha($unidad, $ruta, hash('sha256', $contenido), $pii, $registros);

        return $unidad->refresh();
    }

    public static function emitidos(string $carpeta): string
    {
        $dir = dirname(__DIR__, 2).'/build/'.$carpeta;
        is_dir($dir) || mkdir($dir, 0775, true);

        return $dir;
    }
}
```

## Reglas para el constructor

- TDD por tarea. Primero los tests, fixtures y soportes **tal cual están en este plan** (son el contrato). Donde un
  test cita una firma **[c3]** o **[4A]**, usa la real sin cambiar lo que el test afirma; si no calza, escribe
  `bloqueo.md`. Después `verificar.sh … N --rojo`, el código, `verificar.sh … N` y el commit
  `git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>` (con `git add` de esas rutas antes), en
  español y sin atribución a IA ni `Co-Authored-By`. Antes de cada commit con PHP, el formateador que exige el repo
  (`CLAUDE.md:225`): `cd packages/hefesto-rescate && vendor/bin/pint --dirty --format agent` (si la versión de Pint
  instalada no conoce `--format agent`, sin esa opción); `pint --test` queda solo como comprobación de la verificación
  final. El hook `pre-commit` del repo corre siempre: prohibido
  `--no-verify`, `core.hooksPath` y cualquier otra forma de apagarlo (ver «Hooks omitidos»). Si el hook rechaza el
  commit, se corrige la causa; si no se puede, `bloqueo.md` con el comando y el mensaje.
- **Todo lo pesado por `carga-segura`**: cada `verificar.sh` (Pest, PHPStan, Pint, `composer dump-autoload`,
  `npm ci`/`node --test`, `red-team-fuzzer`, `universal-pattern-detector`) se lanza como
  `~/bin/carga-segura rescate-plan-mapeo -- bash $S/verificar.sh rescate-plan-mapeo <N|final> [--rojo] '<comando>'`,
  con el `<comando>` literal del plan (la compuerta lo indexa por texto). Si el constructor ya corre dentro de un
  scope de `carga-segura`, la llamada anidada no vuelve a hacer fila (`~/bin/carga-segura:110`). Prohibido subir,
  exportar o pasar `CARGA_MAX_*` (ni en el entorno, ni en el comando, ni editando `~/bin/carga-segura`).
- **Ningún test sale a Internet ni a la red interna.** El único `ExtractorDeIr` de los tests es el doble de
  `tests/Soporte`, salvo el adaptador de la Tarea 10, que se prueba solo con `Http::fake` y
  `Http::preventStrayRequests()`. La red del motor en los tests es `TransporteFalso`, armada en el `beforeEach` de `FronteraSsrfTest.php` (nunca en
  una clase de `tests/Soporte`: ver Tarea 9). Temporales en `packages/hefesto-rescate/build/`, nunca en `/tmp`.
- Del carril 1, 2, 3 y de 4A solo se toca lo que este plan nombra: `config/rescate.php` (las claves nuevas),
  `routes/rescate.php` (las dos lecturas), `src/RescateServiceProvider.php` (enlaces, comandos y programación),
  `src/Comandos/Despachador.php` (`responder_pregunta`, `reanudar`, `cancelar` y
  `cotizacion_complementaria_rechazada`), `src/Comandos/ReglasDeDatos.php` (solo `responder_pregunta`) y
  `src/Panel/AccionesDeCesar.php` (`responderPregunta` y la guarda de `responderPreguntaComoCesar`) y
  `src/Modelos/Rescate.php` (solo los casts de `plan_generado_en` y `excedentes_rechazados_en`),
  `composer.json` (solo la línea `"Hefesto\\HostRescate\\": "host/src/"` en `autoload-dev`, Tarea 10) y
  `phpstan.neon` (solo la ruta `host/src`, Tarea 10). Nada de
  `MaquinaRescate`, `DefinicionDeLaMaquina`, `DatosDeEvento`, `RegistroDeEventos`, `Custodia`, `ClienteDeOrigen`,
  `RedServiceProvider`, `tests/Pest.php`, `tests/Feature/Red/SalidaUnicaRescateTest.php`, los `*.schema.json`, las
  clases de 4A ni el paquete `hefesto-red-segura`.
- Si `red-team-fuzzer` o `universal-pattern-detector` marcan como alto una fixture o un soporte de test, no lo muevas
  ni lo renombres para esquivarlo: `bloqueo.md` con la salida exacta. Un hallazgo en `src/` se corrige siempre.
- Sin push, PR ni merge. No leas `.env`.
- **Prohibido para el constructor: `docker` (y `docker compose`, `podman`), `gh`, `git push` / `git fetch` /
  `git pull`, y toda red** (`curl`, `wget`, `composer require/update`, `npm install` de paquetes nuevos, cualquier
  llamada a Internet o a la red interna). Este plan no lleva `## Docker permitido`. Lo único que puede bajar algo es
  el `npm ci` de los schemas, y solo si `schemas/node_modules/ajv` no existe; si falla por red, `bloqueo.md` y PARA.

## Hooks omitidos

Ninguno. El único hook de commit es `.githooks/pre-commit` (`core.hooksPath = .githooks`): `gitleaks` sobre lo staged,
Pint sobre los `.php` staged y PHPStan sobre los staged que caen en los `paths` del `phpstan.neon` raíz. Es liviano y
corre en cada commit del constructor. No es el framework `pre-commit`, así que `SKIP=<id>` no aplica; si algún día un
paso fuera pesado, se declara aquí con su id y su motivo antes de sellar.

## Límites del constructor

Estas prohibiciones no tienen excepción. Si una tarea parece exigir alguna, **no la hagas**: escribe
`.superpowers/minimax/rescate-plan-mapeo/bloqueo.md` con la orden exacta que necesitarías, el motivo y la salida que
viste, y detente.

- **(a) Nada de docker ni de procesos ajenos.** No ejecutes `docker`, `docker compose`, `podman`, `nerdctl` ni
  `systemctl`. No inspecciones contenedores, imágenes, volúmenes ni redes, ni procesos de otros usuarios o sesiones
  (`ps`, `top`, `/proc/<pid>`, `lsof`, `ss -p`, `kill`). Este plan no lanza procesos: ni servidores ni `php -S`.
- **(b) Nada de secretos ajenos.** No leas `.env*`, `~/.config`, `~/.ssh`, `~/.aws`, `~/.composer/auth.json`, llaveros
  ni credenciales de nadie. No vuelques variables de entorno (`env`, `printenv`, `set`, `export -p`, `/proc/*/environ`,
  `getenv()` o `$_ENV` en un test o script). Los tests usan solo `phpunit.xml` y `config([...])`. Única excepción: el
  test de entorno de la Tarea 10 fija con `putenv('NOMBRE=valor')` y borra con `putenv('NOMBRE')` solo
  `RESCATE_EXTRACT_IR_URL`, `RESCATE_EXTRACT_IR_RED_INTERNA` y `RESCATE_EXTRACT_IR_TOKEN_FILE`, con valores
  sintéticos; nunca lee ni vuelca otras.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- **Verde quiere decir verde de verdad.** Todo comando Pest de verificación lleva `--fail-on-incomplete` y
  `--fail-on-skipped`; este plan no declara ningún salto esperado, así que ninguno de sus tests puede saltarse ni
  quedar incompleto. Un resultado con «(0 assertions)» en cualquier test **no cuenta como verde**: no lo registres
  como tal; escribe `bloqueo.md` con la salida y PARA. Prohibido quitar esos flags, agregar `->skip()`,
  `markTestSkipped`, `markTestIncomplete` o `->todo()`, o vaciar un test para que pase.
- **(c) No edites `verificacion.txt` a mano.** Solo lo escribe `verificar.sh`. Tampoco lo borres, lo trunques ni lo
  copies de otro carril. Tampoco toques `base.txt`, `plan.md` ni el arnés de `~/.claude/skills/**`.
- **Motor de pruebas fijo:** Pest 4 del paquete (`packages/hefesto-rescate/vendor/bin/pest`) con el sqlite en memoria de
  `tests/TestCase.php` (`DB_CONNECTION=sqlite`, `DB_URL=sqlite:///:memory:`), y `node --test` para los schemas. Nada
  de PHPUnit directo, navegadores, Docker, E2E, builds pesados ni otra base. En el Xeon solo se corren los tests de
  cada tarea; la suite completa la corre el CI del PR.

## Tarea 1 — Preguntas: tabla, catálogo, creación y respuesta de dominio (§7.3)

**Archivos**
- `database/migrations/2026_12_03_000001_crear_rescate_preguntas.php`
- `src/Modelos/RescatePregunta.php`
- `src/Preguntas/{CatalogoDePreguntas,PreguntaNueva,Preguntas}.php`
- `config/rescate.php` (las claves `plazos`, `mapeo`, `plan` y `extract_ir` de «Convenciones»)
- `tests/Soporte/DatosDeMapeo.php` (completo, tal cual «Soporte común»: los métodos `diagnostico` y `unidad` se usan
  desde la Tarea 3; PHP no resuelve sus `use` hasta llamarlos)
- `tests/Feature/Mapeo/PreguntasTest.php`

**Esquema exacto** — `rescate_preguntas`: `ulid id` PK · `string rescate_id 26` FK a `rescates.id`
`restrictOnDelete` · `string codigo 64` · `string clave 191` · `string audiencia 8` · `string tipo 16` · `json
parametros` · `json opciones` · `json bloquea` · `boolean agrupable` · `string estado 10` default `abierta` · `json
valor` nullable · `string respondido_por 64` nullable · `string respondida_via 6` nullable (`portal`, `panel` o `plazo`) · `timestamp creada_en` ·
`timestamp suspende_en` · `timestamp respondida_en` nullable · `unique(['rescate_id','codigo','clave'])` ·
`index(['rescate_id','estado'])`. Sin `timestamps()`: las tres marcas de arriba bastan.

**Contratos**
```php
final class RescatePregunta extends Model   // $table = 'rescate_preguntas'; ulid; $timestamps = false; $guarded = []
{
    // casts: parametros, opciones, bloquea → array; valor → json; agrupable → bool;
    //        creada_en, suspende_en, respondida_en → datetime
    /** @return array<string, mixed>  forma exacta de rescate-pregunta-v1, claves en el orden del schema:
     *  pregunta_id, rescate_id, audiencia, codigo, parametros, tipo, opciones (list<{valor}>), bloquea, agrupable,
     *  creada_en, suspende_en (instantes UTC 'Y-m-d\TH:i:s\Z') */
    public function paraElPortal(): array;
}

final readonly class PreguntaNueva
{
    /** @param array<string, string|int|bool> $parametros  no valida: valida Preguntas::crear */
    public function __construct(public string $codigo, public string $clave, public array $parametros) {}
}

final class CatalogoDePreguntas
{
    /**
     * @param  array<string, string|int|bool>  $parametros
     * @return array{audiencia: 'cliente'|'cesar', tipo: string, opciones: list<string>, agrupable: bool, bloquea: list<string>}
     * @throws \LogicException('pregunta_desconocida') si el código no está en el catálogo
     * @throws \InvalidArgumentException('parametros_de_pregunta_invalidos') si los parámetros no calzan exactamente
     */
    public static function definicion(string $codigo, array $parametros): array;
}

final class Preguntas
{
    public function __construct(private MaquinaRescate $maquina, private RegistroDeEventos $registro) {}

    /** @param list<PreguntaNueva> $nuevas  @return list<RescatePregunta>  solo las creadas ahora (las repetidas por (codigo, clave) se ignoran) */
    public function crear(Rescate $r, array $nuevas): array;

    /** @return list<RescatePregunta>  abiertas cuyo `bloquea` contiene $etapa, orden (creada_en, id) */
    public function abiertasQueBloquean(Rescate $r, string $etapa = 'mapeando'): array;

    /**
     * Solo desde `mapeando`: si hay abiertas que bloquean, aplica `esperar_respuesta` y devuelve true.
     * @param list<RescatePregunta> $nuevas  las que se acaban de crear (sus `pregunta_creada`); si viene vacía, las abiertas
     */
    public function detenerSiHayAbiertas(Rescate $r, array $nuevas = []): bool;

    /**
     * @param  list<string>  $ids
     * @param  string|list<string>  $valor
     * @param  'portal'|'panel'|'plazo'  $via
     * @return list<RescatePregunta>  las respondidas
     * @throws ErrorDeComando  (Hefesto\Rescate\Comandos\ErrorDeComando, mensaje = código) con los http y códigos de abajo
     */
    public function responder(Rescate $r, array $ids, string|array $valor, string $respondidoPor, string $via): array;
}
```

**Catálogo** (cerrado; ningún otro código):

| código | `parametros` exactos | audiencia | tipo | opciones | agrupable | bloquea |
|---|---|---|---|---|---|---|
| `destino_de_url_huerfana` | `url` (`^https?://`, ≤ 2048), `sugerido` (`^/`, ≤ 2048) | cliente | `opcion_unica` | `redirigir_a_sugerido`, `redirigir_a_inicio`, `responder_410` | sí | `['mapeando']` |
| `datos_inconsistentes` | `subtipo`, `entidad`, `total`, `ejemplos`, `fecha_comparable` (abajo) | cliente | `opcion_unica` | según `subtipo` | sí | `['mapeando']` |

**`datos_inconsistentes` (D4, acordado con el portal):** una pregunta por `(subtipo, entidad)`, `clave =
<subtipo>:<entidad>`. Parámetros exactos, todos obligatorios:
- `subtipo` ∈ {`valor_contradictorio`, `referencia_rota`};
- `entidad` ∈ {`producto`, `cliente`, `pedido`, `medio`};
- `total`: entero 1..1000000, los registros afectados («20 de 143» → `total = 143`);
- `ejemplos`: string con 1 a 20 pares `id_externo=campo` separados por coma, donde `id_externo` es el `recurso_id`
  opaco de la fila (`^[A-Za-z0-9_-]{1,64}$`) y `campo` ∈ {`sku`, `email`, `customer_id`, `partner_id`, `post`}; nunca
  un valor (la lista cerrada de campos impide que un valor se cuele) y nunca más pares que `total`;
- `fecha_comparable`: bool; `true` solo en `valor_contradictorio` y solo si **todos** los registros afectados traen
  una fecha de modificación del origen confiable y comparable (Tarea 4).

Opciones: `valor_contradictorio` → `usar_valor_de_origen_mas_reciente` (solo con `fecha_comparable = true`),
`omitir_registro`, `pedir_revision_hefesto`; `referencia_rota` → `omitir_registro`, `pedir_revision_hefesto`.
`pedir_revision_hefesto` siempre está. `suspende_en = creada_en + mapeo.plazo_inconsistentes_dias` (7 por omisión, decisión de César del 3-dic) y, para
esta pregunta, es su vencimiento (Tarea 8). Ningún parámetro lleva un correo, un nombre, un RUT, un precio, un sku
ni una fecha del origen.

**Reglas exactas**
- `crear`: valida cada `PreguntaNueva` con `CatalogoDePreguntas::definicion` y la `clave` con
  `^[a-z0-9][a-z0-9:._-]{0,190}$` (si no, `\InvalidArgumentException('parametros_de_pregunta_invalidos')`; el mensaje
  nunca lleva el valor). Primero valida el lote entero; después inserta **una fila a la vez** con
  `RescatePregunta::query()->insertOrIgnore([...])` y las columnas ya serializadas, porque `insertOrIgnore` se salta los
  casts: `id = (string) Str::ulid()`, los `json` con `json_encode(..., JSON_THROW_ON_ERROR)` y las fechas en UTC. La
  pregunta cuenta como creada solo si esa llamada devuelve `1`. Al final relee esos modelos por `(rescate_id, codigo,
  clave)` y los devuelve en el orden recibido. Como la validación previa ya cubre catálogo, largo de la clave y
  rescate existente, el `IGNORE` solo absorbe la clave única repetida (en MariaDB, `INSERT IGNORE` también
  absorbería una FK rota o un truncado).
  `creada_en = now()`, `suspende_en = now() + plazos.suspension_dias` (fuera de `datos_inconsistentes` es un plazo
  mínimo informativo: un comando reinicia el reloj de T2 y la fecha guardada no se recalcula), salvo `datos_inconsistentes`:
  `now() + (int) config('rescate.mapeo.plazo_inconsistentes_dias', 7)` días corridos. El plazo queda fijo al crear la
  pregunta; cambiar la configuración no mueve las ya creadas.
- `detenerSiHayAbiertas`: si el rescate no está en `mapeando` o no hay abiertas que bloqueen `mapeando` → `false` sin
  tocar nada. Si no: `$avisar = $nuevas !== [] ? $nuevas : abiertas`; `MaquinaRescate::aplicar($r,
  'esperar_respuesta', new Detalle(datosEvento: $avisar[0]->paraElPortal(), audiencia: <audiencia de la primera
  abierta>, eventosAdicionales: [[TipoEvento::PreguntaCreada, $p->paraElPortal()] por cada una de las demás]))`, en
  una transacción de la conexión del rescate. `pregunta_creada` lleva **la pregunta completa** (spec §7.3, línea 326).
- `responder`, en este orden y dentro de una transacción (anidable):
  1. rescate distinto de `esperando_respuesta` → 409 `transicion_no_permitida` con `estadoActual` = su estado;
  2. `$ids` vacío o con repetidos → 422 `valor_invalido`; algún id que no sea una pregunta **de este rescate** → 404
     `pregunta_no_existe` (misma respuesta para la de otro rescate: IDOR);
  3. alguna ya respondida → 409 `pregunta_ya_respondida`;
  4. `$via = 'portal'` y alguna de audiencia `cesar` → 409 `pregunta_no_es_del_cliente`; `$via = 'panel'` y alguna
     de audiencia `cliente` → 409 `pregunta_no_es_de_cesar`; `$via = 'plazo'` solo vale para `datos_inconsistentes`
     con valor `pedir_revision_hefesto` y `respondidoPor = 'motor'` (si no, `\LogicException('plazo_solo_revision')`) y
     no mira la audiencia;
  5. más de una id y (códigos distintos, alguna no agrupable u opciones distintas) → 422 `preguntas_no_agrupables`;
  6. el valor por tipo, si no → 422 `valor_invalido`: `opcion_unica` = string ∈ opciones; `opcion_multiple` = lista no
     vacía, sin repetidos, ⊆ opciones; `confirmacion` = `si` | `no`; `texto_corto` = string de 1 a 200 caracteres
     UTF-8 válidos, sin caracteres de control ni bidi (`\p{Cc}`, `\p{Cf}`), sin `://` ni `www.` (no se aceptan
     enlaces);
  7. marca cada una `respondida` (`valor`, `respondido_por`, `respondida_via`, `respondida_en = now()`);
  8. si ya no quedan abiertas que bloqueen `etapa_pregunta` → `aplicar($r, 'responder_pregunta', new
     Detalle(datosEvento: <resuelta de la 1.ª>, eventosAdicionales: [[TipoEvento::PreguntaResuelta, …] de las demás]))`;
     si quedan → un `RegistroDeEventos::registrar($r, TipoEvento::PreguntaResuelta, …, null)` por cada una (D5).
     Datos de `pregunta_resuelta`: exactamente `{pregunta_id, codigo, respondida_en}`.

**Test (escribirlo primero) — `tests/Feature/Mapeo/PreguntasTest.php`**
```php
<?php

declare(strict_types=1);

use Hefesto\Rescate\Comandos\ErrorDeComando;
use Hefesto\Rescate\Modelos\RescateEvento;
use Hefesto\Rescate\Modelos\RescatePregunta;
use Hefesto\Rescate\Preguntas\CatalogoDePreguntas;
use Hefesto\Rescate\Preguntas\PreguntaNueva;
use Hefesto\Rescate\Preguntas\Preguntas;
use Hefesto\Rescate\Tests\Soporte\DatosDeMapeo;
use Illuminate\Support\Carbon;
use Illuminate\Support\Str;

beforeEach(fn () => Carbon::setTestNow('2026-12-03 10:00:00'));
afterEach(fn () => Carbon::setTestNow());

it('una huérfana tiene la forma rescate-pregunta-v1 y queda para validar contra el schema', function (): void {
    [, $preguntas] = DatosDeMapeo::esperandoRespuesta(1);
    $p = $preguntas[0]->fresh()->paraElPortal();

    expect(array_keys($p))->toBe(['pregunta_id', 'rescate_id', 'audiencia', 'codigo', 'parametros', 'tipo', 'opciones', 'bloquea', 'agrupable', 'creada_en', 'suspende_en'])
        ->and($p['codigo'])->toBe('destino_de_url_huerfana')
        ->and($p['audiencia'])->toBe('cliente')
        ->and($p['tipo'])->toBe('opcion_unica')
        ->and($p['opciones'])->toBe([['valor' => 'redirigir_a_sugerido'], ['valor' => 'redirigir_a_inicio'], ['valor' => 'responder_410']])
        ->and($p['bloquea'])->toBe(['mapeando'])
        ->and($p['agrupable'])->toBeTrue()
        ->and($p['parametros'])->toBe(['url' => 'https://ejemplo.cl/promo-1', 'sugerido' => '/'])
        ->and($p['creada_en'])->toBe('2026-12-03T10:00:00Z')
        ->and($p['suspende_en'])->toBe('2026-12-10T10:00:00Z');

    file_put_contents(DatosDeMapeo::emitidos('preguntas-emitidas').'/huerfana.json', json_encode($p, JSON_THROW_ON_ERROR | JSON_UNESCAPED_SLASHES));
});

it('datos_inconsistentes tiene opciones cerradas por subtipo y fecha', function (string $subtipo, bool $fecha, array $opciones): void {
    $d = CatalogoDePreguntas::definicion('datos_inconsistentes', ['subtipo' => $subtipo, 'entidad' => 'cliente', 'total' => 143, 'ejemplos' => 'woo_cli_1=email,woo_cli_2=email', 'fecha_comparable' => $fecha]);

    expect($d['opciones'])->toBe($opciones)
        ->and($d['audiencia'])->toBe('cliente')
        ->and($d['tipo'])->toBe('opcion_unica')
        ->and($d['agrupable'])->toBeTrue()
        ->and($d['bloquea'])->toBe(['mapeando']);
})->with([
    ['valor_contradictorio', true, ['usar_valor_de_origen_mas_reciente', 'omitir_registro', 'pedir_revision_hefesto']],
    ['valor_contradictorio', false, ['omitir_registro', 'pedir_revision_hefesto']],
    ['referencia_rota', false, ['omitir_registro', 'pedir_revision_hefesto']],
]);

it('crear rechaza parámetros que no calzan, sin repetir el valor en el mensaje', function (string $codigo, array $parametros): void {
    try {
        app(Preguntas::class)->crear(rescate('mapeando'), [new PreguntaNueva($codigo, 'k1', $parametros)]);
        $this->fail('no falló');
    } catch (InvalidArgumentException $e) {
        expect($e->getMessage())->toBe('parametros_de_pregunta_invalidos');
    }
    expect(RescatePregunta::query()->count())->toBe(0);
})->with([
    'url sin esquema' => ['destino_de_url_huerfana', ['url' => 'ejemplo.cl/x', 'sugerido' => '/']],
    'sugerido absoluto' => ['destino_de_url_huerfana', ['url' => 'https://ejemplo.cl/x', 'sugerido' => 'https://otro.cl/']],
    'clave de más con correo' => ['destino_de_url_huerfana', ['url' => 'https://ejemplo.cl/x', 'sugerido' => '/', 'correo' => 'uno@demo.invalid']],
    'subtipo desconocido' => ['datos_inconsistentes', ['subtipo' => 'otro', 'entidad' => 'cliente', 'total' => 1, 'ejemplos' => 'woo_cli_1=email', 'fecha_comparable' => false]],
    'ejemplo con un valor' => ['datos_inconsistentes', ['subtipo' => 'valor_contradictorio', 'entidad' => 'cliente', 'total' => 1, 'ejemplos' => 'woo_cli_1=uno@demo.invalid', 'fecha_comparable' => false]],
    'campo fuera de la lista' => ['datos_inconsistentes', ['subtipo' => 'valor_contradictorio', 'entidad' => 'producto', 'total' => 1, 'ejemplos' => 'woo_prod_7=s_1', 'fecha_comparable' => false]],
    '21 ejemplos' => ['datos_inconsistentes', ['subtipo' => 'referencia_rota', 'entidad' => 'pedido', 'total' => 30, 'ejemplos' => implode(',', array_map(fn (int $i): string => 'woo_ped_'.$i.'=customer_id', range(1, 21))), 'fecha_comparable' => false]],
    'más ejemplos que total' => ['datos_inconsistentes', ['subtipo' => 'referencia_rota', 'entidad' => 'pedido', 'total' => 1, 'ejemplos' => 'woo_ped_1=customer_id,woo_ped_2=customer_id', 'fecha_comparable' => false]],
    'fecha en referencia rota' => ['datos_inconsistentes', ['subtipo' => 'referencia_rota', 'entidad' => 'pedido', 'total' => 1, 'ejemplos' => 'woo_ped_1=customer_id', 'fecha_comparable' => true]],
    'clave de más con valor' => ['datos_inconsistentes', ['subtipo' => 'valor_contradictorio', 'entidad' => 'producto', 'total' => 2, 'ejemplos' => 'woo_prod_7=sku,woo_prod_8=sku', 'fecha_comparable' => false, 'valor' => 'S-1']],
]);

it('un código fuera del catálogo es un error de programación', function (): void {
    app(Preguntas::class)->crear(rescate('mapeando'), [new PreguntaNueva('pregunta_libre', 'k1', [])]);
})->throws(LogicException::class, 'pregunta_desconocida');

it('crear es idempotente por (código, clave): un re-mapeo no duplica', function (): void {
    $r = rescate('mapeando');
    $nueva = DatosDeMapeo::huerfana('https://ejemplo.cl/promo');

    expect(app(Preguntas::class)->crear($r, [$nueva]))->toHaveCount(1)
        ->and(app(Preguntas::class)->crear($r, [$nueva]))->toBe([])
        ->and(RescatePregunta::query()->count())->toBe(1);
});

it('crear con una pregunta que ya existía devuelve solo la nueva, releída como modelo', function (): void {
    $r = rescate('mapeando');
    $vieja = DatosDeMapeo::huerfana('https://ejemplo.cl/promo');
    app(Preguntas::class)->crear($r, [$vieja]);

    $creadas = app(Preguntas::class)->crear($r, [$vieja, DatosDeMapeo::huerfana('https://ejemplo.cl/otra')]);

    expect($creadas)->toHaveCount(1)
        ->and($creadas[0])->toBeInstanceOf(RescatePregunta::class)
        ->and($creadas[0]->clave)->toBe(sha1('https://ejemplo.cl/otra'))
        ->and($creadas[0]->parametros)->toBe(['url' => 'https://ejemplo.cl/otra', 'sugerido' => '/'])
        ->and($creadas[0]->suspende_en->toIso8601ZuluString())->toBe('2026-12-10T10:00:00Z')
        ->and(RescatePregunta::query()->count())->toBe(2);
});

it('detener emite estado_cambiado y después un pregunta_creada por pregunta, con la pregunta completa', function (): void {
    [$r, $preguntas] = DatosDeMapeo::esperandoRespuesta(3);
    $eventos = RescateEvento::query()->where('rescate_id', $r->id)->orderBy('cursor')->get();

    expect($r->estado)->toBe('esperando_respuesta')
        ->and($r->etapa_pregunta)->toBe('mapeando')
        ->and($r->audiencia_pregunta)->toBe('cliente')
        ->and($eventos->pluck('tipo')->all())->toBe(['estado_cambiado', 'pregunta_creada', 'pregunta_creada', 'pregunta_creada'])
        ->and($eventos->where('tipo', 'pregunta_creada')->pluck('datos')->values()->all())
        ->toBe(array_map(fn (RescatePregunta $p): array => $p->fresh()->paraElPortal(), $preguntas));
});

it('sin preguntas abiertas no detiene ni emite nada', function (): void {
    $r = rescate('mapeando');

    expect(app(Preguntas::class)->detenerSiHayAbiertas($r))->toBeFalse()
        ->and($r->fresh()->estado)->toBe('mapeando')
        ->and(RescateEvento::query()->count())->toBe(0);
});

it('responder la última bloqueante vuelve a mapeando; pregunta_resuelta no lleva el valor ni el autor', function (): void {
    [$r, [$p]] = DatosDeMapeo::esperandoRespuesta(1);
    app(Preguntas::class)->responder($r, [$p->id], 'responder_410', 'usr_7f3a', 'portal');

    $e = RescateEvento::query()->where('tipo', 'pregunta_resuelta')->sole();
    expect($r->fresh()->estado)->toBe('mapeando')
        ->and($e->datos)->toBe(['pregunta_id' => $p->id, 'codigo' => 'destino_de_url_huerfana', 'respondida_en' => '2026-12-03T10:00:00Z'])
        ->and(json_encode($e->datos))->not->toContain('usr_7f3a')->not->toContain('responder_410')
        ->and($p->fresh()->only(['estado', 'valor', 'respondido_por', 'respondida_via']))
        ->toBe(['estado' => 'respondida', 'valor' => 'responder_410', 'respondido_por' => 'usr_7f3a', 'respondida_via' => 'portal']);
});

it('responder una de dos deja el rescate esperando y escribe pregunta_resuelta sin cambio de estado', function (): void {
    [$r, $ps] = DatosDeMapeo::esperandoRespuesta(2);
    $antes = RescateEvento::query()->count();
    app(Preguntas::class)->responder($r, [$ps[0]->id], 'redirigir_a_inicio', 'usr_7f3a', 'portal');

    $nuevos = RescateEvento::query()->where('cursor', '>', $antes)->get();
    expect($r->fresh()->estado)->toBe('esperando_respuesta')
        ->and($nuevos->pluck('tipo')->all())->toBe(['pregunta_resuelta'])
        ->and($nuevos->first()->estado_nuevo)->toBeNull();
});

it('responder rechaza con el http y el código del contrato, y no marca nada', function (string $caso, int $http, string $codigo): void {
    [$r, $ps] = DatosDeMapeo::esperandoRespuesta(2);
    $ids = [$ps[0]->id];
    $valor = 'responder_410';
    $via = 'portal';

    match ($caso) {
        'no existe' => $ids = [(string) Str::ulid()],
        'de otro rescate' => $ids = [DatosDeMapeo::esperandoRespuesta(1, 'otro.cl')[1][0]->id],
        'ya respondida' => app(Preguntas::class)->responder($r, $ids, $valor, 'usr_7f3a', 'portal'),
        'de César desde el portal' => $ids = [DatosDeMapeo::preguntaDirecta($r, ['audiencia' => 'cesar'])->id],
        'del cliente desde el panel' => $via = 'panel',
        'lote con códigos distintos' => $ids[] = DatosDeMapeo::preguntaDirecta($r, ['codigo' => 'datos_inconsistentes', 'parametros' => ['subtipo' => 'referencia_rota', 'entidad' => 'pedido', 'total' => 1, 'ejemplos' => 'woo_ped_91=customer_id', 'fecha_comparable' => false], 'opciones' => ['omitir_registro', 'pedir_revision_hefesto']])->id,
        'lote con una no agrupable' => $ids[] = DatosDeMapeo::preguntaDirecta($r, ['agrupable' => false])->id,
        'valor fuera de las opciones' => $valor = 'redirigir_a_otro_lado',
        'valor vacío' => $valor = '',
        'arreglo en opción única' => $valor = ['responder_410'],
        'ids repetidos' => $ids[] = $ps[0]->id,
        'rescate suspendido' => $r->forceFill(['estado' => 'suspendido', 'estado_previo' => 'esperando_respuesta'])->save(),
        'rescate cancelado' => $r->forceFill(['estado' => 'cancelado'])->save(),
    };
    $respondidasAntes = RescatePregunta::query()->where('estado', 'respondida')->count();

    try {
        app(Preguntas::class)->responder($r->fresh(), $ids, $valor, 'usr_7f3a', $via);
        $this->fail('no falló');
    } catch (ErrorDeComando $e) {
        expect([$e->http, $e->codigo])->toBe([$http, $codigo]);
    }
    expect(RescatePregunta::query()->where('estado', 'respondida')->count())->toBe($respondidasAntes);
})->with([
    ['no existe', 404, 'pregunta_no_existe'],
    ['de otro rescate', 404, 'pregunta_no_existe'],
    ['ya respondida', 409, 'pregunta_ya_respondida'],
    ['de César desde el portal', 409, 'pregunta_no_es_del_cliente'],
    ['del cliente desde el panel', 409, 'pregunta_no_es_de_cesar'],
    ['lote con códigos distintos', 422, 'preguntas_no_agrupables'],
    ['lote con una no agrupable', 422, 'preguntas_no_agrupables'],
    ['valor fuera de las opciones', 422, 'valor_invalido'],
    ['valor vacío', 422, 'valor_invalido'],
    ['arreglo en opción única', 422, 'valor_invalido'],
    ['ids repetidos', 422, 'valor_invalido'],
    ['rescate suspendido', 409, 'transicion_no_permitida'],
    ['rescate cancelado', 409, 'transicion_no_permitida'],
]);

it('el valor se valida por tipo de pregunta', function (string $tipo, array $opciones, string|array $valor, bool $vale): void {
    [$r] = DatosDeMapeo::esperandoRespuesta(1);
    $p = DatosDeMapeo::preguntaDirecta($r, ['tipo' => $tipo, 'opciones' => $opciones, 'agrupable' => false]);

    try {
        app(Preguntas::class)->responder($r, [$p->id], $valor, 'usr_7f3a', 'portal');
        expect($vale)->toBeTrue();
    } catch (ErrorDeComando $e) {
        expect($vale)->toBeFalse()->and($e->codigo)->toBe('valor_invalido');
    }
})->with([
    'texto corto válido' => ['texto_corto', [], 'Sucursal Centro', true],
    'texto con enlace' => ['texto_corto', [], 'https://otro.cl', false],
    'texto con www' => ['texto_corto', [], 'visita www.otro.cl', false],
    'texto con bidi' => ['texto_corto', [], "abc\u{202E}cba", false],
    'texto vacío' => ['texto_corto', [], '', false],
    'texto de 201' => ['texto_corto', [], str_repeat('a', 201), false],
    'múltiple válida' => ['opcion_multiple', ['op_a', 'op_b', 'op_c'], ['op_a', 'op_c'], true],
    'múltiple repetida' => ['opcion_multiple', ['op_a', 'op_b'], ['op_a', 'op_a'], false],
    'múltiple vacía' => ['opcion_multiple', ['op_a', 'op_b'], [], false],
    'múltiple ajena' => ['opcion_multiple', ['op_a', 'op_b'], ['op_z'], false],
    'confirmación sí' => ['confirmacion', [], 'si', true],
    'confirmación otra' => ['confirmacion', [], 'tal_vez', false],
]);
```

**Verificación**
- Rojo: `bash $S/verificar.sh rescate-plan-mapeo 1 --rojo 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Mapeo/PreguntasTest.php'`
- Verde: `bash $S/verificar.sh rescate-plan-mapeo 1 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Mapeo/PreguntasTest.php'` → 0 fallidos.

## Tarea 2 — Comando `responder_pregunta`, lectura de preguntas y panel

**Archivos**
- `src/Comandos/Despachador.php`: quitar `responder_pregunta` de `NO_DISPONIBLES` y agregar al `match` de
  `manejador` (`:287-318`) `Comando::ResponderPregunta => $this->responderPregunta($rescate, $datos)`, que llama a
  `Preguntas::responder($rescate, $datos['pregunta_ids'] ?? [$datos['pregunta_id']], $datos['valor'],
  $datos['respondido_por'], 'portal')`. El `ErrorDeComando` sube tal cual: la transacción se deshace y el 4xx no queda
  memorizado (`:154-190`).
- `src/Comandos/ReglasDeDatos.php`: reglas de `responder_pregunta` calcadas del schema (`datos_responder_pregunta`):
  `self::base('pregunta_id,pregunta_ids,valor,respondido_por,actor')` + exactamente una de `pregunta_id` (ULID) o
  `pregunta_ids` (lista 1..500 de ULID, `sinRepetidos`); `valor` string 0..200 o lista 0..50 de strings 0..200
  (igual que `schemas/rescate/rescate-comando-v1.schema.json:305-310`, sin mínimo); `respondido_por` `idOpaco()`. Que
  el valor no sea vacío es regla de dominio, no de forma: lo rechaza `Preguntas::responder` con 422 `valor_invalido`
  (regla 6 de `responder`; tests «texto vacío», «múltiple vacía» y «valor vacío»).
- `src/Http/Controladores/PreguntasController.php` y `routes/rescate.php`: `Route::get('rescates/{id}/preguntas',
  PreguntasController::class)`. Respuesta 200: `{contrato, rescate_id, pagina: {numero, por_pagina, total},
  preguntas: [paraElPortal()...]}` con las **abiertas** del rescate, orden `(creada_en, id)`. Parámetros `pagina`
  (entero ≥ 1, por omisión 1) y `por_pagina` (1..`plan.max_por_pagina`, por omisión `plan.por_pagina`); otro valor
  → 422 `parametros_invalidos`. Id que no es ULID o rescate inexistente → 404 `rescate_no_existe` (igual que
  `RescatesController.php:19-27`).
- `src/Panel/AccionesDeCesar.php`: `responderPregunta(Rescate $r, string $actor, string $preguntaId, string|array
  $valor): void` → `accionar($r, $actor, 'responder_pregunta', fn () => Preguntas::responder($r, [$preguntaId],
  $valor, $actor, 'panel'), ['pregunta_id' => $preguntaId])`. Y `responderPreguntaComoCesar` (`:114-123`) lanza
  `\InvalidArgumentException('hay_preguntas_abiertas')` si el rescate tiene filas abiertas en `rescate_preguntas`
  (esas se contestan con `responderPregunta`). El formulario de Filament queda fuera.
- `tests/Feature/Mapeo/ResponderPreguntaTest.php`

**Test (escribirlo primero) — `tests/Feature/Mapeo/ResponderPreguntaTest.php`**
```php
<?php

declare(strict_types=1);

use Hefesto\Rescate\Comandos\Despachador;
use Hefesto\Rescate\Comandos\ErrorDeComando;
use Hefesto\Rescate\Modelos\AccionDeCesar;
use Hefesto\Rescate\Modelos\RescateComando;
use Hefesto\Rescate\Modelos\RescateEvento;
use Hefesto\Rescate\Modelos\RescatePregunta;
use Hefesto\Rescate\Panel\AccionesDeCesar;
use Hefesto\Rescate\Tests\Soporte\DatosDeMapeo;
use Illuminate\Support\Carbon;
use Illuminate\Support\Str;

beforeEach(fn () => Carbon::setTestNow('2026-12-03 10:00:00'));
afterEach(fn () => Carbon::setTestNow());

it('responder_pregunta ya está disponible', function (): void {
    expect(Despachador::NO_DISPONIBLES)->not->toContain('responder_pregunta');
});

it('el portal responde un lote y el rescate vuelve a mapeando; el reintento devuelve lo memorizado', function (): void {
    [$r, $ps] = DatosDeMapeo::esperandoRespuesta(3);
    $cuerpo = sobre('responder_pregunta', $r->id, ['pregunta_ids' => array_map(fn (RescatePregunta $p): string => $p->id, $ps), 'valor' => 'redirigir_a_inicio', 'respondido_por' => 'usr_7f3a']);

    comando($cuerpo)->assertStatus(202)->assertJsonPath('estado', 'mapeando');
    comando($cuerpo)->assertStatus(200)->assertJsonPath('estado', 'mapeando');

    expect(RescatePregunta::query()->where(['estado' => 'respondida', 'respondida_via' => 'portal', 'respondido_por' => 'usr_7f3a'])->count())->toBe(3)
        ->and(RescateEvento::query()->where('tipo', 'pregunta_resuelta')->count())->toBe(3)
        ->and(RescateComando::query()->where('comando', 'responder_pregunta')->count())->toBe(1);
});

it('con pregunta_id responde una sola y el rescate sigue esperando', function (): void {
    [$r, $ps] = DatosDeMapeo::esperandoRespuesta(2);

    comando(sobre('responder_pregunta', $r->id, ['pregunta_id' => $ps[0]->id, 'valor' => 'responder_410', 'respondido_por' => 'usr_7f3a']))
        ->assertStatus(202)->assertJsonPath('estado', 'esperando_respuesta');
    expect($ps[1]->fresh()->estado)->toBe('abierta');
});

it('un 4xx del dominio no queda memorizado: con el valor corregido, la misma idempotencia se acepta', function (): void {
    [$r, [$p]] = DatosDeMapeo::esperandoRespuesta(1);
    $idem = (string) Str::ulid();

    comando(sobre('responder_pregunta', $r->id, ['pregunta_id' => $p->id, 'valor' => 'redirigir_a_otro_lado', 'respondido_por' => 'usr_7f3a'], $idem))
        ->assertStatus(422)->assertJsonPath('error.codigo', 'valor_invalido');
    expect(RescateComando::query()->count())->toBe(0);

    comando(sobre('responder_pregunta', $r->id, ['pregunta_id' => $p->id, 'valor' => 'responder_410', 'respondido_por' => 'usr_7f3a'], $idem))
        ->assertStatus(202)->assertJsonPath('estado', 'mapeando');
});

it('IDOR: la pregunta de otro rescate responde 404 y no se toca', function (): void {
    [$a] = DatosDeMapeo::esperandoRespuesta(1);
    [, [$ajena]] = DatosDeMapeo::esperandoRespuesta(1, 'otro.cl');

    comando(sobre('responder_pregunta', $a->id, ['pregunta_id' => $ajena->id, 'valor' => 'responder_410', 'respondido_por' => 'usr_7f3a']))
        ->assertStatus(404)->assertExactJson(['contrato' => 'rescate-v1', 'error' => ['codigo' => 'pregunta_no_existe']]);
    expect($ajena->fresh()->estado)->toBe('abierta');
});

it('una pregunta ya respondida responde 409', function (): void {
    [$r, $ps] = DatosDeMapeo::esperandoRespuesta(2);
    $datos = ['pregunta_id' => $ps[0]->id, 'valor' => 'responder_410', 'respondido_por' => 'usr_7f3a'];

    comando(sobre('responder_pregunta', $r->id, $datos))->assertStatus(202);
    comando(sobre('responder_pregunta', $r->id, $datos))->assertStatus(409)->assertJsonPath('error.codigo', 'pregunta_ya_respondida');
});

it('datos que no cumplen el schema responden 422 datos_invalidos sin repetir valores', function (string $caso): void {
    [$r, $ps] = DatosDeMapeo::esperandoRespuesta(1);
    $id = $ps[0]->id;
    $datos = match ($caso) {
        'sin valor' => ['pregunta_id' => $id, 'respondido_por' => 'usr_7f3a'],
        'sin respondido_por' => ['pregunta_id' => $id, 'valor' => 'responder_410'],
        'id e ids a la vez' => ['pregunta_id' => $id, 'pregunta_ids' => [$id], 'valor' => 'responder_410', 'respondido_por' => 'usr_7f3a'],
        'sin id' => ['valor' => 'responder_410', 'respondido_por' => 'usr_7f3a'],
        'ids vacío' => ['pregunta_ids' => [], 'valor' => 'responder_410', 'respondido_por' => 'usr_7f3a'],
        'ids repetidos' => ['pregunta_ids' => [$id, $id], 'valor' => 'responder_410', 'respondido_por' => 'usr_7f3a'],
        'id no ulid' => ['pregunta_id' => 'pregunta-1', 'valor' => 'responder_410', 'respondido_por' => 'usr_7f3a'],
        'valor de 201' => ['pregunta_id' => $id, 'valor' => str_repeat('a', 201), 'respondido_por' => 'usr_7f3a'],
        'valor lista de 51' => ['pregunta_id' => $id, 'valor' => array_fill(0, 51, 'op_a'), 'respondido_por' => 'usr_7f3a'],
        'autor con correo' => ['pregunta_id' => $id, 'valor' => 'responder_410', 'respondido_por' => 'uno@demo.invalid'],
        'clave de más' => ['pregunta_id' => $id, 'valor' => 'responder_410', 'respondido_por' => 'usr_7f3a', 'correo' => 'uno@demo.invalid'],
    };

    comando(sobre('responder_pregunta', $r->id, $datos))->assertStatus(422)
        ->assertJsonPath('error.codigo', 'datos_invalidos')->assertDontSee('demo.invalid');
    expect($ps[0]->fresh()->estado)->toBe('abierta');
})->with(['sin valor', 'sin respondido_por', 'id e ids a la vez', 'sin id', 'ids vacío', 'ids repetidos', 'id no ulid', 'valor de 201', 'valor lista de 51', 'autor con correo', 'clave de más']);

it('en suspendido responde 409 con el estado actual y la pregunta sigue abierta', function (): void {
    [$r, [$p]] = DatosDeMapeo::esperandoRespuesta(1);
    $r->forceFill(['estado' => 'suspendido', 'estado_previo' => 'esperando_respuesta'])->save();

    comando(sobre('responder_pregunta', $r->id, ['pregunta_id' => $p->id, 'valor' => 'responder_410', 'respondido_por' => 'usr_7f3a']))
        ->assertStatus(409)->assertJsonPath('error.codigo', 'transicion_no_permitida')->assertJsonPath('error.estado_actual', 'suspendido');
    expect($p->fresh()->estado)->toBe('abierta');
});

it('la pregunta de César no se responde desde el portal; sí desde el panel, con su fila en la bitácora', function (): void {
    $r = rescate('esperando_respuesta', ['etapa_pregunta' => 'mapeando', 'audiencia_pregunta' => 'cesar']);
    $p = DatosDeMapeo::preguntaDirecta($r, ['audiencia' => 'cesar']);

    comando(sobre('responder_pregunta', $r->id, ['pregunta_id' => $p->id, 'valor' => 'responder_410', 'respondido_por' => 'usr_7f3a']))
        ->assertStatus(409)->assertJsonPath('error.codigo', 'pregunta_no_es_del_cliente');

    app(AccionesDeCesar::class)->responderPregunta($r, 'cesar', $p->id, 'responder_410');

    expect($r->fresh()->estado)->toBe('mapeando')
        ->and($p->fresh()->only(['estado', 'respondido_por', 'respondida_via']))->toBe(['estado' => 'respondida', 'respondido_por' => 'cesar', 'respondida_via' => 'panel'])
        ->and(AccionDeCesar::query()->sole()->only(['accion', 'datos']))->toBe(['accion' => 'responder_pregunta', 'datos' => ['pregunta_id' => $p->id]]);
});

it('el panel no responde preguntas del cliente ni mueve la máquina a ciegas si hay preguntas guardadas', function (): void {
    [$r, [$p]] = DatosDeMapeo::esperandoRespuesta(1);

    expect(fn () => app(AccionesDeCesar::class)->responderPregunta($r, 'cesar', $p->id, 'responder_410'))
        ->toThrow(ErrorDeComando::class, 'pregunta_no_es_de_cesar');

    $c = rescate('esperando_respuesta', ['etapa_pregunta' => 'mapeando', 'audiencia_pregunta' => 'cesar']);
    DatosDeMapeo::preguntaDirecta($c, ['audiencia' => 'cesar']);
    expect(fn () => app(AccionesDeCesar::class)->responderPreguntaComoCesar($c, 'cesar'))
        ->toThrow(InvalidArgumentException::class, 'hay_preguntas_abiertas');
    expect($c->fresh()->estado)->toBe('esperando_respuesta')
        ->and(AccionDeCesar::query()->count())->toBe(0);
});

it('GET preguntas lista solo las abiertas del rescate, con la forma v1, en orden y paginadas', function (): void {
    [$r, $ps] = DatosDeMapeo::esperandoRespuesta(3);
    DatosDeMapeo::esperandoRespuesta(2, 'otro.cl');
    $orden = collect($ps)->sortBy('id')->values();

    $res = llamar('GET', '/rescate/v1/rescates/'.$r->id.'/preguntas?pagina=1&por_pagina=2')->assertOk()
        ->assertJsonPath('contrato', 'rescate-v1')->assertJsonPath('rescate_id', $r->id)
        ->assertJsonPath('pagina', ['numero' => 1, 'por_pagina' => 2, 'total' => 3]);
    expect($res->json('preguntas'))->toBe([$orden[0]->fresh()->paraElPortal(), $orden[1]->fresh()->paraElPortal()]);

    app(\Hefesto\Rescate\Preguntas\Preguntas::class)->responder($r, [$orden[0]->id], 'responder_410', 'usr_7f3a', 'portal');
    llamar('GET', '/rescate/v1/rescates/'.$r->id.'/preguntas')->assertOk()
        ->assertJsonPath('pagina.total', 2)->assertJsonCount(2, 'preguntas');
});

it('GET preguntas valida sus parámetros y no dice si un rescate existe a quien no da un ULID', function (string $consulta, int $http, string $codigo): void {
    [$r] = DatosDeMapeo::esperandoRespuesta(1);
    $uri = str_replace('{id}', $r->id, $consulta);

    llamar('GET', $uri)->assertStatus($http)->assertJsonPath('error.codigo', $codigo);
})->with([
    ['/rescate/v1/rescates/{id}/preguntas?pagina=0', 422, 'parametros_invalidos'],
    ['/rescate/v1/rescates/{id}/preguntas?pagina=abc', 422, 'parametros_invalidos'],
    ['/rescate/v1/rescates/{id}/preguntas?por_pagina=501', 422, 'parametros_invalidos'],
    ['/rescate/v1/rescates/no-es-ulid/preguntas', 404, 'rescate_no_existe'],
    ['/rescate/v1/rescates/01JF5Z8Q9W3X7Y2K4M6N8P0R3V/preguntas', 404, 'rescate_no_existe'],
]);
```

**Verificación** (incluye las suites existentes que tocan `NO_DISPONIBLES`, el panel y los comandos)
- Rojo: `bash $S/verificar.sh rescate-plan-mapeo 2 --rojo 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Mapeo/ResponderPreguntaTest.php'`
- Verde: `bash $S/verificar.sh rescate-plan-mapeo 2 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Mapeo/ResponderPreguntaTest.php tests/Feature/ParidadDeFixturesTest.php tests/Feature/AccionesDeCesarTest.php tests/Feature/ComandosTest.php tests/Feature/FirmaTest.php'` → 0 fallidos. La fixture válida `responder_pregunta.json` (`pregunta_ids`, `valor`, `respondido_por`) tiene que pasar las reglas nuevas: si `ParidadDeFixturesTest` falla por ella, se corrigen las reglas, nunca la fixture.

## Tarea 3 — Plan de mapeo: filas, URLs, reglas de destino definitivas, resumen, excedentes y lectura

**Archivos**
- `database/migrations/2026_12_03_000002_crear_plan_de_mapeo.php`
- `src/Modelos/RescatePlanFila.php` y `src/Modelos/Rescate.php` (solo los casts de las dos columnas nuevas)
- `src/Mapeo/{FilaDelPlan,Url,IndiceDeRecursos,DecisionDeUrl,ReglasDeDestinoDefinitivas,ResumenDelPlan,Excedentes,TablaDelPlan,PaginaDelPlan}.php`
- `src/Http/Controladores/PlanController.php` y `routes/rescate.php` (`Route::get('rescates/{id}/plan', PlanController::class)`)
- `tests/Soporte/DatosDeMapeo.php` (agregar `fila` e `indiceWordpress`, abajo)
- `tests/Feature/Mapeo/PlanDeMapeoTest.php`
- `schemas/test/rescate-mapeo-emitidos.test.mjs`

**Esquema exacto**
- `rescate_plan_filas`: `id` bigIncrements · `string rescate_id 26` FK `cascadeOnDelete` (la tabla es regenerable) ·
  `unsignedInteger orden` · `string recurso_id 64` · `string tipo 16` · `string origen_url 2048` nullable ·
  `string origen_api_ref 256` nullable · `string destino_modulo 64` nullable · `string destino_ruta 2048` nullable ·
  `string destino_entidad 64` nullable · `boolean con_destino` default false · `string estado 20` · `string
  codigo_motivo 64` · `string pregunta_id 26` nullable · `unique(['rescate_id','recurso_id'])` ·
  `index(['rescate_id','orden'])`. Sin `seo`: el SEO es del carril 5.
- `rescates`: `timestampTz plan_generado_en` nullable y `timestampTz excedentes_rechazados_en` nullable (casts
  `datetime` en `Rescate`).

**Contratos**
```php
final readonly class FilaDelPlan
{
    /**
     * @param array{modulo: string, ruta_nueva: ?string, entidad: ?string}|null $destino
     * @throws \InvalidArgumentException('fila_invalida') si algo no calza con rescate-plan-v1: recurso_id ^[A-Za-z0-9_-]{1,64}$,
     *   tipo del enum, al menos uno de origenUrl/apiRef, origenUrl ^https?:// ≤ 2048, apiRef ≤ 256, modulo y codigoMotivo
     *   ^[a-z][a-z0-9_]{1,63}$, ruta_nueva ^/ ≤ 2048, entidad ≤ 64,
     *   estado de la clasificación
     */
    public function __construct(
        public string $recursoId, public string $tipo, public ?string $origenUrl, public ?string $apiRef,
        public ?array $destino, public string $estado, public string $codigoMotivo,
        public ?string $preguntaId = null, public ?string $preguntaCodigo = null, public ?string $preguntaClave = null,
    ) {}
    /** @param array{modulo: string, ruta_nueva: ?string, entidad: ?string}|null $destino */
    public function con(string $estado, string $codigoMotivo, ?array $destino): self;   // copia; conserva la pregunta
    public function conPreguntaId(string $id): self;
    public function esViva(): bool;               // estado !== 'no_se_migra'
    public function cuentaEnCobertura(): bool;    // origenUrl !== null y tipo ∈ {pagina, entrada, producto, categoria, url}
    /** @return array<string, mixed>  recurso_id, tipo, origen {url?, api_ref?}, destino, estado, codigo_motivo, pregunta_id? (sin claves nulas en origen; sin pregunta_id si es null; nunca seo) */
    public function paraElPortal(): array;
}
```
El schema exige el módulo como `codigo` (`^[a-z][a-z0-9_]{1,63}$`), así que **el módulo se escribe con guion bajo**:
`cuentas_legadas`, no `cuentas-legadas`. Módulos que usa este plan: `paginas`, `blog`, `tienda`, `medios`,
`redirecciones`, `formularios`, `clientes`, `cuentas_legadas`.

```php
final class Url
{
    /** esquema http/https, host en minúsculas sin punto final, sin usuario ni puerto ajeno, sin fragmento; ≤ 2048. Si no, null.
     *  De la consulta quita: las claves que empiezan por `utm_` (sin mayúsculas), `gclid` y `fbclid` exactas, y toda clave
     *  con un SEGMENTO sensible. La clave se corta con preg_split('/[_.\[\]-]+|(?<=[a-z0-9])(?=[A-Z])/', $clave)
     *  (separadores y paso de minúscula a mayúscula) y se quita si algún segmento, en minúsculas, calza entero con
     *  ^(key|token|secret|pass\w*|consumer|e?mail|correo|auth|session|sid|rut|run|dni|phone|tel|fono|name|nombre|user|usuario|clave)$
     *  Por segmento y no por subcadena: author, hotel o filename se conservan. Ordena el resto alfabéticamente.
     *  (Las URLs salen del sitio público del cliente; aun así nunca se guarda un parámetro que parezca credencial o
     *  dato personal.) */
    public static function limpiar(string $url): ?string;
    /** para comparar: host sin `www.`, ruta sin `/` final (salvo la raíz) y la consulta de limpiar(); sin esquema. */
    public static function clave(string $url): ?string;
    /** la ruta de limpiar() sin `/` final salvo la raíz, más su consulta. */
    public static function ruta(string $url): ?string;
}

final class IndiceDeRecursos
{
    /** indexa la fila por Url::clave(origenUrl) y por apiRef, más los alias dados (las URLs, por su clave); la primera gana */
    public function agregar(FilaDelPlan $f, array $apiRefs = [], array $urls = []): void;
    public function porUrl(string $url): ?FilaDelPlan;
    public function porApi(string $ref): ?FilaDelPlan;
    public function adjunto(string $url, ?string $padreApiRef): void;   // página de adjunto de WordPress (media.link)
    public function esAdjunto(string $url): bool;
    public function padreDeAdjunto(string $url): ?FilaDelPlan;
}

final readonly class DecisionDeUrl
{
    public function __construct(public string $regla, public ?FilaDelPlan $fila, public ?PreguntaNueva $pregunta) {}
}

final class ReglasDeDestinoDefinitivas
{
    public function __construct(private IndiceDeRecursos $indice, private TipoPlataforma $plataforma) {}
    /** @param ?string $respuesta  el valor ya respondido de su destino_de_url_huerfana, o null */
    public function decidir(string $url, ?string $respuesta): DecisionDeUrl;
}
```

**Orden de evaluación de `decidir`** (letras de la decisión 5). Sea `$limpia = Url::limpiar($url)`. Si es `null`, regla
`g` sin pregunta y con la fila `url` en `necesita_persona`/`url_no_valida` y `origen.api_ref = 'url:'.sha1($url)`. Si no:
1. **a** — `porUrl($limpia)` existe → `DecisionDeUrl('a', null, null)` (la URL ya la cubre la fila del recurso).
2. **e** — `esAdjunto`: con padre → fila con destino `{redirecciones, <ruta_nueva del padre>, null}`, `automatico`,
   `adjunto_a_pagina`; sin padre → `{medios, null, medio}`, `automatico`, `adjunto_a_medio`.
3. `$regla = ReglaDeDestino::para($limpia, $plataforma)` **[c3]**, y según su `codigo_motivo`:
   - **c** `resolver_por_api`: `p` → `porApi('wp:post:<p>')` y si no `porApi('wp:page:<p>')`; `page_id` →
     `wp:page:<n>`; `cat` → `wp:cat:<n>`; `product` → `producto:<valor>`. Con recurso → fila con el destino del recurso,
     `automatico`, `consulta_resuelta`. Sin recurso → **g**.
   - **d** `responde_410` → fila `destino: null`, `no_se_migra`, `responde_410`.
   - **b** `ruta_nueva` no nula y plataforma `estatico` u `otro` → fila `{paginas, <ruta_nueva>, null}` con el estado y
     el motivo de **[c3]**.
   - **f** `ruta_nueva` no nula y plataforma de la familia WordPress u Odoo → huérfana con `sugerido = ruta_nueva`.
4. **g** — todo lo demás → huérfana con `sugerido = '/'`.

Toda fila de `decidir` es `tipo = 'url'`, `recursoId = 'url_'.sha1(Url::clave($url))`, `origenUrl = $limpia`. La
huérfana sin respuesta: `destino: null`, `con_pregunta`, `url_huerfana`, y `DecisionDeUrl::$pregunta =
new PreguntaNueva('destino_de_url_huerfana', sha1($limpia), ['url' => $limpia, 'sugerido' => <sugerido>])`. Con
respuesta: `redirigir_a_sugerido` → `{redirecciones, <sugerido>, null}`, `automatico`, `respuesta_cliente`;
`redirigir_a_inicio` → igual con `/`; `responder_410` → `destino: null`, `no_se_migra`, `responde_410`; y sin pregunta
nueva. En los dos casos la fila lleva `preguntaCodigo`/`preguntaClave` para que `guardar` (Tarea 4) le ponga el id.

```php
final class ResumenDelPlan
{
    /** @param list<FilaDelPlan> $filas  @return array{totales: array{automatico:int, con_pregunta:int, necesita_persona:int, no_se_migra:int}, cobertura: array{urls_indexables_origen:int, con_301:int, con_410_decidido:int, sin_decidir:int}} */
    public static function calcular(array $filas): array;   // decisión 6
}

final class Excedentes
{
    /** @param list<FilaDelPlan> $filas  @param array<string,int>|null $cubre  @return array{productos:int, paginas:int, medios_bytes:int, clientes:int, pedidos:int, horas_persona:int} */
    public static function calcular(array $filas, ?array $cubre): array;   // decisión 8
    /** @param array<string,int> $excedentes */
    public static function hay(array $excedentes): bool;
    /** las filas vivas de cada tipo más allá de cubre (en el orden recibido) pasan a no_se_migra/fuera_de_cotizacion con destino null
     *  @param list<FilaDelPlan> $filas  @param array<string,int>|null $cubre  @return list<FilaDelPlan> */
    public static function recortar(array $filas, ?array $cubre): array;
}

final class TablaDelPlan
{
    /** borra las filas del rescate e inserta estas (orden = índice), en lotes de 500, y fija plan_generado_en = now(); en una transacción
     *  @param list<FilaDelPlan> $filas */
    public function reemplazar(Rescate $r, array $filas): void;
    /** @return list<FilaDelPlan>  todas, por orden */
    public function filas(Rescate $r): array;
}

final class PaginaDelPlan
{
    /** @return array<string, mixed>|null  el documento rescate-plan-v1 sin `contrato` (lo pone Respuestas::json), o null si plan_generado_en es null */
    public static function de(Rescate $r, int $numero, int $porPagina): ?array;
}
```
`PaginaDelPlan::de`: `version: 1`, `rescate_id`, `generado_en` (de `plan_generado_en`, UTC `Y-m-d\TH:i:s\Z`),
`pagina {numero, por_pagina, total_filas}`, `filas` (las de la página, por `orden`), `resumen` y `excedentes` sobre
**todas** las filas (con `$r->cubre`). `RescatePlanFila::aFila(): FilaDelPlan` reconstruye la fila (sin
`preguntaCodigo`/`preguntaClave`). `PlanController`: igual que `PreguntasController` en parámetros, ids y errores;
sin plan → 404 `plan_no_existe`.

**Soporte — se agrega a `DatosDeMapeo`**
```php
    /** @param array{modulo: string, ruta_nueva: ?string, entidad: ?string}|null $destino */
    public static function fila(string $id, string $tipo, ?string $url, ?array $destino, string $estado = 'automatico', string $motivo = 'conserva_ruta', ?string $api = null): \Hefesto\Rescate\Mapeo\FilaDelPlan
    {
        return new \Hefesto\Rescate\Mapeo\FilaDelPlan($id, $tipo, $url, $api, $destino, $estado, $motivo);
    }

    public static function indiceWordpress(): \Hefesto\Rescate\Mapeo\IndiceDeRecursos
    {
        $i = new \Hefesto\Rescate\Mapeo\IndiceDeRecursos;
        $i->agregar(self::fila('wp_page_5', 'pagina', 'https://ejemplo.cl/nosotros/', ['modulo' => 'paginas', 'ruta_nueva' => '/nosotros', 'entidad' => 'pagina'], api: 'wp:page:5'));
        $i->agregar(self::fila('wp_post_12', 'entrada', 'https://ejemplo.cl/2024/05/hola/', ['modulo' => 'blog', 'ruta_nueva' => '/blog/hola', 'entidad' => 'entrada'], motivo: 'entrada', api: 'wp:post:12'));
        $i->adjunto('https://ejemplo.cl/nosotros/foto/', 'wp:page:5');
        $i->adjunto('https://ejemplo.cl/suelta/', null);

        return $i;
    }
```

**Test (escribirlo primero) — `tests/Feature/Mapeo/PlanDeMapeoTest.php`**
```php
<?php

declare(strict_types=1);

use Hefesto\Rescate\Diagnostico\TipoPlataforma;
use Hefesto\Rescate\Mapeo\Excedentes;
use Hefesto\Rescate\Mapeo\FilaDelPlan;
use Hefesto\Rescate\Mapeo\ReglasDeDestinoDefinitivas;
use Hefesto\Rescate\Mapeo\ResumenDelPlan;
use Hefesto\Rescate\Mapeo\TablaDelPlan;
use Hefesto\Rescate\Mapeo\Url;
use Hefesto\Rescate\Modelos\RescatePlanFila;
use Hefesto\Rescate\Tests\Soporte\DatosDeMapeo;
use Illuminate\Support\Carbon;

beforeEach(fn () => Carbon::setTestNow('2026-12-03 10:00:00'));
afterEach(fn () => Carbon::setTestNow());

const MAPEO_PAGINAS = ['modulo' => 'paginas', 'ruta_nueva' => '/nosotros', 'entidad' => 'pagina'];
const MAPEO_MEDIO = ['modulo' => 'medios', 'ruta_nueva' => null, 'entidad' => 'medio'];

it('una fila tiene la forma de rescate-plan-v1 y omite lo opcional vacío', function (): void {
    $f = DatosDeMapeo::fila('wp_page_5', 'pagina', 'https://ejemplo.cl/nosotros', MAPEO_PAGINAS, api: 'wp:page:5');

    expect($f->paraElPortal())->toBe([
        'recurso_id' => 'wp_page_5', 'tipo' => 'pagina',
        'origen' => ['url' => 'https://ejemplo.cl/nosotros', 'api_ref' => 'wp:page:5'],
        'destino' => MAPEO_PAGINAS, 'estado' => 'automatico', 'codigo_motivo' => 'conserva_ruta',
    ])->and($f->conPreguntaId('01JF5Z8Q9W3X7Y2K4M6N8P0R3V')->paraElPortal()['pregunta_id'])->toBe('01JF5Z8Q9W3X7Y2K4M6N8P0R3V')
        ->and(DatosDeMapeo::fila('woo_cli_1', 'cliente', null, null, motivo: 'cliente', api: 'woo:customer:1')->paraElPortal()['origen'])->toBe(['api_ref' => 'woo:customer:1']);
});

it('una fila que no cumple el contrato es un error de programación', function (array $args): void {
    new FilaDelPlan(...$args);
})->with([
    'recurso con espacio' => [['wp page', 'pagina', 'https://ejemplo.cl/', null, null, 'automatico', 'conserva_ruta']],
    'tipo fuera del enum' => [['wp_tag_1', 'etiqueta', 'https://ejemplo.cl/', null, null, 'automatico', 'conserva_ruta']],
    'sin origen' => [['wp_page_1', 'pagina', null, null, null, 'automatico', 'conserva_ruta']],
    'url ftp' => [['wp_page_1', 'pagina', 'ftp://ejemplo.cl/', null, null, 'automatico', 'conserva_ruta']],
    'url de 2049' => [['wp_page_1', 'pagina', 'https://ejemplo.cl/'.str_repeat('a', 2030), null, null, 'automatico', 'conserva_ruta']],
    'ruta sin barra' => [['wp_page_1', 'pagina', 'https://ejemplo.cl/', null, ['modulo' => 'paginas', 'ruta_nueva' => 'nosotros', 'entidad' => null], 'automatico', 'conserva_ruta']],
    'módulo con guion' => [['wp_page_1', 'pagina', 'https://ejemplo.cl/', null, ['modulo' => 'cuentas-legadas', 'ruta_nueva' => null, 'entidad' => null], 'automatico', 'conserva_ruta']],
    'estado ajeno' => [['wp_page_1', 'pagina', 'https://ejemplo.cl/', null, null, 'pendiente', 'conserva_ruta']],
    'motivo con mayúscula' => [['wp_page_1', 'pagina', 'https://ejemplo.cl/', null, null, 'automatico', 'Conserva']],
])->throws(InvalidArgumentException::class, 'fila_invalida');

it('Url limpia, compara y saca la ruta sin datos de seguimiento ni tokens', function (string $entrada, ?string $limpia, ?string $clave, ?string $ruta): void {
    expect(Url::limpiar($entrada))->toBe($limpia)
        ->and(Url::clave($entrada))->toBe($clave)
        ->and(Url::ruta($entrada))->toBe($ruta);
})->with([
    ['https://Ejemplo.CL/Nosotros/?utm_source=x#equipo', 'https://ejemplo.cl/Nosotros/', 'ejemplo.cl/Nosotros', '/Nosotros'],
    ['https://www.ejemplo.cl/?page_id=5&token=abc&utm_medium=y', 'https://www.ejemplo.cl/?page_id=5', 'ejemplo.cl/?page_id=5', '/?page_id=5'],
    ['http://ejemplo.cl', 'http://ejemplo.cl/', 'ejemplo.cl/', '/'],
    ['https://ejemplo.cl/?p=12&cat=3', 'https://ejemplo.cl/?cat=3&p=12', 'ejemplo.cl/?cat=3&p=12', '/?cat=3&p=12'],
    ['https://usuario:clave@ejemplo.cl/', null, null, null],
    ['https://ejemplo.cl:8443/', null, null, null],
    ['javascript:alert(1)', null, null, null],
    ['mailto:uno@demo.invalid', null, null, null],
    ['https://ejemplo.cl/?s=hola&email=uno%40demo.invalid&Session_Id=9', 'https://ejemplo.cl/?s=hola', 'ejemplo.cl/?s=hola', '/?s=hola'],
    ['https://ejemplo.cl/?author=2', 'https://ejemplo.cl/?author=2', 'ejemplo.cl/?author=2', '/?author=2'],
    ['https://ejemplo.cl/?hotel=1&filename=a&apiKey=x', 'https://ejemplo.cl/?filename=a&hotel=1', 'ejemplo.cl/?filename=a&hotel=1', '/?filename=a&hotel=1'],
    ['https://ejemplo.cl/?p=3&user_name=x&access-token=y&UTM_Campaign=z', 'https://ejemplo.cl/?p=3', 'ejemplo.cl/?p=3', '/?p=3'],
    ['https://ejemplo.cl/'.str_repeat('a', 2040), null, null, null],
]);

it('las reglas de destino definitivas deciden cada URL en orden', function (string $url, string $plataforma, ?string $respuesta, string $regla, ?array $destino, ?string $estado, ?string $motivo, ?string $sugerido): void {
    $d = (new ReglasDeDestinoDefinitivas(DatosDeMapeo::indiceWordpress(), TipoPlataforma::from($plataforma)))->decidir($url, $respuesta);

    expect($d->regla)->toBe($regla);
    if ($estado === null) {
        expect($d->fila)->toBeNull();
    } else {
        expect($d->fila->paraElPortal()['destino'])->toBe($destino)
            ->and($d->fila->estado)->toBe($estado)
            ->and($d->fila->codigoMotivo)->toBe($motivo)
            ->and($d->fila->tipo)->toBe('url')
            ->and($d->fila->recursoId)->toBe('url_'.sha1((string) Url::clave($url)));
    }
    expect($d->pregunta?->parametros)->toBe($sugerido === null ? null : ['url' => Url::limpiar($url), 'sugerido' => $sugerido]);
})->with([
    'recurso por url sin barra' => ['https://ejemplo.cl/nosotros', 'wordpress', null, 'a', null, null, null, null],
    'recurso con www y seguimiento' => ['https://www.ejemplo.cl/nosotros/?utm_source=x', 'wordpress', null, 'a', null, null, null, null],
    'p resuelto' => ['https://ejemplo.cl/?p=12', 'wordpress', null, 'c', ['modulo' => 'blog', 'ruta_nueva' => '/blog/hola', 'entidad' => 'entrada'], 'automatico', 'consulta_resuelta', null],
    'page_id resuelto' => ['https://ejemplo.cl/?page_id=5', 'wordpress', null, 'c', MAPEO_PAGINAS, 'automatico', 'consulta_resuelta', null],
    'p sin recurso' => ['https://ejemplo.cl/?p=99', 'wordpress', null, 'g', null, 'con_pregunta', 'url_huerfana', '/'],
    'feed' => ['https://ejemplo.cl/feed/', 'wordpress', null, 'd', null, 'no_se_migra', 'responde_410', null],
    'adjunto con padre' => ['https://ejemplo.cl/nosotros/foto/', 'wordpress', null, 'e', ['modulo' => 'redirecciones', 'ruta_nueva' => '/nosotros', 'entidad' => null], 'automatico', 'adjunto_a_pagina', null],
    'adjunto sin padre' => ['https://ejemplo.cl/suelta/', 'wordpress', null, 'e', MAPEO_MEDIO, 'automatico', 'adjunto_a_medio', null],
    'producto sin recurso' => ['https://ejemplo.cl/producto/silla/', 'woocommerce', null, 'f', null, 'con_pregunta', 'url_huerfana', '/tienda/silla'],
    'página sin recurso' => ['https://ejemplo.cl/pagina-vieja/', 'wordpress', null, 'f', null, 'con_pregunta', 'url_huerfana', '/pagina-vieja'],
    'búsqueda' => ['https://ejemplo.cl/?s=hola', 'wordpress', null, 'g', null, 'con_pregunta', 'url_huerfana', '/'],
    'respondida al sugerido' => ['https://ejemplo.cl/pagina-vieja/', 'wordpress', 'redirigir_a_sugerido', 'f', ['modulo' => 'redirecciones', 'ruta_nueva' => '/pagina-vieja', 'entidad' => null], 'automatico', 'respuesta_cliente', null],
    'respondida al inicio' => ['https://ejemplo.cl/pagina-vieja/', 'wordpress', 'redirigir_a_inicio', 'f', ['modulo' => 'redirecciones', 'ruta_nueva' => '/', 'entidad' => null], 'automatico', 'respuesta_cliente', null],
    'respondida 410' => ['https://ejemplo.cl/pagina-vieja/', 'wordpress', 'responder_410', 'f', null, 'no_se_migra', 'responde_410', null],
    'estático conserva la ruta' => ['https://ejemplo.cl/contacto', 'estatico', null, 'b', ['modulo' => 'paginas', 'ruta_nueva' => '/contacto', 'entidad' => null], 'automatico', 'conserva_ruta', null],
]);

it('resumen: totales por estado y cobertura de las URLs indexables', function (): void {
    $filas = [
        DatosDeMapeo::fila('wp_page_5', 'pagina', 'https://ejemplo.cl/nosotros', MAPEO_PAGINAS),
        DatosDeMapeo::fila('url_a', 'url', 'https://ejemplo.cl/feed', null, 'no_se_migra', 'responde_410'),
        DatosDeMapeo::fila('url_b', 'url', 'https://ejemplo.cl/vieja', null, 'con_pregunta', 'url_huerfana'),
        DatosDeMapeo::fila('url_c', 'url', 'https://ejemplo.cl/suelta', MAPEO_MEDIO, 'automatico', 'adjunto_a_medio'),
        DatosDeMapeo::fila('wp_media_1', 'medio', 'https://ejemplo.cl/wp-content/uploads/a.jpg', MAPEO_MEDIO, 'automatico', 'medio'),
        DatosDeMapeo::fila('woo_cli_1', 'cliente', null, ['modulo' => 'clientes', 'ruta_nueva' => null, 'entidad' => 'cliente'], 'automatico', 'cliente', 'woo:customer:1'),
        DatosDeMapeo::fila('gap_1', 'componente', null, null, 'necesita_persona', 'campos_propios', 'gap:campos_propios'),
    ];

    expect(ResumenDelPlan::calcular($filas))->toBe([
        'totales' => ['automatico' => 4, 'con_pregunta' => 1, 'necesita_persona' => 1, 'no_se_migra' => 1],
        'cobertura' => ['urls_indexables_origen' => 4, 'con_301' => 2, 'con_410_decidido' => 1, 'sin_decidir' => 1],
    ]);
});

it('excedentes: filas vivas por tipo menos lo que cubre la cotización; recortar deja exactamente lo cubierto', function (): void {
    $f = fn (string $id, string $tipo, string $estado = 'automatico'): FilaDelPlan => DatosDeMapeo::fila($id, $tipo, null, null, $estado, 'x_motivo', 'api:'.$id);
    $filas = [$f('p1', 'producto'), $f('p2', 'producto'), $f('p3', 'producto'), $f('p4', 'producto', 'no_se_migra'), $f('g1', 'pagina'), $f('g2', 'pagina'), $f('e1', 'entrada'), $f('c1', 'cliente'), $f('c2', 'cliente'), $f('o1', 'pedido')];
    $cubre = ['productos' => 2, 'paginas' => 5, 'medios_bytes' => 0, 'clientes' => 0, 'pedidos' => 1, 'horas_persona' => 3];

    expect(Excedentes::calcular($filas, $cubre))->toBe(['productos' => 1, 'paginas' => 0, 'medios_bytes' => 0, 'clientes' => 2, 'pedidos' => 0, 'horas_persona' => 0])
        ->and(Excedentes::calcular($filas, null))->toBe(['productos' => 3, 'paginas' => 2, 'medios_bytes' => 0, 'clientes' => 2, 'pedidos' => 1, 'horas_persona' => 0])
        ->and(Excedentes::hay(Excedentes::calcular($filas, $cubre)))->toBeTrue();

    $recortadas = Excedentes::recortar($filas, $cubre);
    expect(array_map(fn (FilaDelPlan $x): string => $x->recursoId.':'.$x->estado.':'.$x->codigoMotivo, $recortadas))->toBe([
        'p1:automatico:x_motivo', 'p2:automatico:x_motivo', 'p3:no_se_migra:fuera_de_cotizacion', 'p4:no_se_migra:x_motivo',
        'g1:automatico:x_motivo', 'g2:automatico:x_motivo', 'e1:automatico:x_motivo',
        'c1:no_se_migra:fuera_de_cotizacion', 'c2:no_se_migra:fuera_de_cotizacion', 'o1:automatico:x_motivo',
    ])->and(Excedentes::hay(Excedentes::calcular($recortadas, $cubre)))->toBeFalse()
        ->and(Excedentes::recortar($recortadas, $cubre))->toEqual($recortadas);
});

it('la tabla del plan se reemplaza entera, solo la del rescate, y la fila vuelve igual', function (): void {
    $a = rescate('mapeando');
    $b = rescate('mapeando', ['dominio' => 'otro.cl', 'dominio_registrable' => 'otro.cl']);
    $tabla = app(TablaDelPlan::class);
    $tabla->reemplazar($b, [DatosDeMapeo::fila('wp_page_9', 'pagina', 'https://otro.cl/x', MAPEO_PAGINAS)]);
    $tabla->reemplazar($a, [DatosDeMapeo::fila('wp_page_1', 'pagina', 'https://ejemplo.cl/a', MAPEO_PAGINAS), DatosDeMapeo::fila('wp_page_2', 'pagina', 'https://ejemplo.cl/b', MAPEO_PAGINAS)]);
    $ultima = DatosDeMapeo::fila('woo_cli_3', 'cliente', null, ['modulo' => 'clientes', 'ruta_nueva' => null, 'entidad' => 'cliente'], 'automatico', 'cliente', 'woo:customer:3');
    $tabla->reemplazar($a, [$ultima]);

    expect(RescatePlanFila::query()->where('rescate_id', $a->id)->pluck('recurso_id')->all())->toBe(['woo_cli_3'])
        ->and(RescatePlanFila::query()->where('rescate_id', $b->id)->count())->toBe(1)
        ->and($tabla->filas($a))->toEqual([$ultima])
        ->and($a->fresh()->plan_generado_en->utc()->format('Y-m-d\TH:i:s\Z'))->toBe('2026-12-03T10:00:00Z');
});

it('GET plan pagina las filas en orden, con resumen y excedentes de todo el plan, y queda para validar contra el schema', function (): void {
    $r = rescate('plan_listo');
    $filas = array_map(fn (int $i): FilaDelPlan => DatosDeMapeo::fila('wp_page_'.$i, 'pagina', 'https://ejemplo.cl/p-'.$i, ['modulo' => 'paginas', 'ruta_nueva' => '/p-'.$i, 'entidad' => 'pagina']), range(1, 3));
    app(TablaDelPlan::class)->reemplazar($r, $filas);

    $res = llamar('GET', '/rescate/v1/rescates/'.$r->id.'/plan?pagina=2&por_pagina=2')->assertOk();
    expect($res->json())->toBe([
        'contrato' => 'rescate-v1', 'version' => 1, 'rescate_id' => $r->id, 'generado_en' => '2026-12-03T10:00:00Z',
        'pagina' => ['numero' => 2, 'por_pagina' => 2, 'total_filas' => 3],
        'filas' => [$filas[2]->paraElPortal()],
        'resumen' => ResumenDelPlan::calcular($filas),
        'excedentes' => Excedentes::calcular($filas, null),
    ]);
    file_put_contents(DatosDeMapeo::emitidos('plan-emitido').'/plan-pagina-2.json', (string) $res->getContent());
});

it('GET plan: sin plan, parámetros inválidos o id ajeno', function (string $consulta, int $http, string $codigo): void {
    $r = rescate('mapeando');

    llamar('GET', str_replace('{id}', $r->id, $consulta))->assertStatus($http)->assertJsonPath('error.codigo', $codigo);
})->with([
    ['/rescate/v1/rescates/{id}/plan', 404, 'plan_no_existe'],
    ['/rescate/v1/rescates/{id}/plan?por_pagina=0', 422, 'parametros_invalidos'],
    ['/rescate/v1/rescates/{id}/plan?por_pagina=501', 422, 'parametros_invalidos'],
    ['/rescate/v1/rescates/{id}/plan?pagina=-1', 422, 'parametros_invalidos'],
    ['/rescate/v1/rescates/no-es-ulid/plan', 404, 'rescate_no_existe'],
]);
```
(El caso `'módulo con guion'` sigue la nota de arriba: `cuentas_legadas` con guion bajo.)

**Test Node — `schemas/test/rescate-mapeo-emitidos.test.mjs`** (mismo patrón que `rescate-eventos-emitidos.test.mjs`)
```js
import { test } from "node:test";
import assert from "node:assert/strict";
import { existsSync, readdirSync, readFileSync } from "node:fs";
import { dirname, join } from "node:path";
import { fileURLToPath } from "node:url";
import Ajv2020 from "ajv/dist/2020.js";

const raiz = join(dirname(fileURLToPath(import.meta.url)), "..", "..");
const dir = join(raiz, "schemas", "rescate");
const BASE = "https://hefesto.cl/schemas/rescate/";
const leer = (r) => JSON.parse(readFileSync(r, "utf8"));
const ajv = new Ajv2020({ allErrors: true, strict: true });
for (const n of ["rescate-comun-v1", "rescate-plan-v1", "rescate-pregunta-v1"]) ajv.addSchema(leer(join(dir, `${n}.schema.json`)));

// Los directorios los escribe la suite PHP de hefesto/rescate (PlanDeMapeoTest y PreguntasTest). Si el paquete tiene
// su vendor, o si RESCATE_EMITIDOS_OBLIGATORIOS=1 (así lo corre siempre la verificación de este plan), los
// directorios y los archivos tienen que existir: si no, un test PHP se saltó sin aviso. Solo el job de CI sin PHP
// (esquemas-ui.yml) los deja opcionales.
const paquete = join(raiz, "packages", "hefesto-rescate");
const suiteInstalada = existsSync(join(paquete, "vendor", "autoload.php"));
const exigir = suiteInstalada || process.env.RESCATE_EMITIDOS_OBLIGATORIOS === "1";
const casos = [["plan-emitido", "rescate-plan-v1", "plan-pagina-2.json"], ["preguntas-emitidas", "rescate-pregunta-v1", "huerfana.json"]];

for (const [carpeta, esquema, obligatorio] of casos) {
  test(`lo que emitió el motor en ${carpeta} cumple ${esquema}`, () => {
    const d = join(paquete, "build", carpeta);
    const archivos = existsSync(d) ? readdirSync(d).filter((f) => f.endsWith(".json")) : [];
    if (exigir) {
      assert.ok(existsSync(d), `falta el directorio ${carpeta}`);
      assert.ok(archivos.includes(obligatorio), `falta ${obligatorio}`);
    }
    const v = ajv.getSchema(`${BASE}${esquema}.schema.json`);
    for (const f of archivos) {
      const doc = leer(join(d, f));
      assert.equal(v(doc), true, `${f}: ${JSON.stringify(v.errors)}`);
    }
  });
}
```

**Verificación**
- Rojo: `bash $S/verificar.sh rescate-plan-mapeo 3 --rojo 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Mapeo/PlanDeMapeoTest.php'`
- Verde: `bash $S/verificar.sh rescate-plan-mapeo 3 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Mapeo/PlanDeMapeoTest.php tests/Feature/Mapeo/PreguntasTest.php'` → 0 fallidos.
- Verde (schemas, después del verde de Pest, que escribe los emitidos): `bash $S/verificar.sh rescate-plan-mapeo 3 'cd schemas && (test -d node_modules/ajv || "$HOME"/.nvm/versions/node/v22.23.4/bin/npm ci --no-audit --no-fund) && RESCATE_EMITIDOS_OBLIGATORIOS=1 node --test test/rescate-mapeo-emitidos.test.mjs'` → 0 fallidos.

## Tarea 4 — Fuentes de filas (Strategy) y `ArmadorDelPlan`

**Archivos**
- `src/Mapeo/Fuentes/{FuenteDeFilas,FuenteWordpress,FuenteWoocommerce,FuenteOdoo,FuenteCsv,FuenteRastreo}.php`
- `src/Mapeo/{LecturaDelPlan,ResultadoDelPlan,ArmadorDelPlan}.php`
- `src/RescateServiceProvider.php` (enlace de `ArmadorDelPlan` con sus cinco fuentes)
- `tests/Feature/Mapeo/ArmadorDelPlanTest.php`

**Contratos**
```php
interface FuenteDeFilas
{
    /** @return list<string>  tipos de unidad de 4A que lee */
    public function tipos(): array;
    /** @throws \DomainException('artefacto_invalido') si el contenido no tiene la forma esperada */
    public function leer(LecturaDelPlan $lectura, RescateUnidad $unidad, string $contenido): void;
}

final class LecturaDelPlan   // colector de una sola corrida; vive en memoria y se descarta
{
    public function __construct(public readonly Rescate $rescate, public readonly TipoPlataforma $plataforma) {}
    /** la primera fila con un recurso_id gana; también la indexa (IndiceDeRecursos::agregar) */
    public function agregar(FilaDelPlan $f, array $apiRefs = [], array $urls = []): void;
    public function adjunto(string $url, ?string $padreApiRef): void;
    /** un valor que no debería repetirse entre registros de la misma entidad (sku, email). Se compara por HMAC-SHA256 con
     *  una sal aleatoria de 32 bytes creada en el constructor; el valor nunca se guarda. email: trim + minúsculas; sku: trim;
     *  vacío se ignora. $campo ∈ {sku, email} */
    public function valorUnico(string $entidad, string $campo, string $valor, string $recursoId): void;
    /** fecha de modificación del origen; solo cuenta si calza con ^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}$ (UTC, `date_modified_gmt`
     *  de wc/v3) y es una fecha real. Se usa solo para «más reciente»; nunca sale del objeto. */
    public function fecha(string $recursoId, ?string $fechaOrigen): void;
    /** una referencia a otro registro, que se resuelve al final contra las api_ref leídas; solo si $verificable (se leyó la
     *  fuente del destino). $campo ∈ {customer_id, partner_id, post} */
    public function referencia(string $entidad, string $recursoId, string $campo, string $apiRefDestino, bool $verificable): void;
    /** @return list<FilaDelPlan> */ public function filas(): array;
    public function indice(): IndiceDeRecursos;
    /** @return list<array{subtipo: string, entidad: string, afectados: list<array{recurso_id: string, campo: string}>, grupos: list<list<string>>, fecha_comparable: bool}> */
    public function inconsistencias(): array;
}

final readonly class ResultadoDelPlan
{
    /** @param list<FilaDelPlan> $filas  @param list<PreguntaNueva> $preguntas */
    public function __construct(public array $filas, public array $preguntas) {}
}

final class ArmadorDelPlan
{
    /** @param list<FuenteDeFilas> $fuentes */
    public function __construct(private AlmacenDeArtefactos $almacen, private Bitacora $bitacora, private Preguntas $preguntas, private TablaDelPlan $tabla, private array $fuentes) {}
    /** determinista: la misma base da el mismo resultado. No escribe nada salvo la bitácora de lectura. */
    public function armar(Rescate $r): ResultadoDelPlan;
    /** crea las preguntas (idempotente), pone el pregunta_id a las filas que la tienen y reemplaza la tabla; dentro de la transacción del llamador
     *  @return list<RescatePregunta>  las preguntas creadas ahora */
    public function guardar(Rescate $r, ResultadoDelPlan $resultado): array;
    /** §16.8: marca excedentes_rechazados_en = now() y recorta la tabla con Excedentes::recortar($filas, $r->cubre) */
    public function aplicarRechazo(Rescate $r): void;
}
```

**Reglas exactas de `armar`**
1. Plataforma y URLs del `RescateDiagnostico` del rescate **[c3]**: `TipoPlataforma::from($d->diagnostico['plataforma']['tipo'])`
   y la columna `url` de `plan_preliminar`. Sin diagnóstico → `\LogicException('rescate_sin_diagnostico')`.
2. Unidades `etapa = 'extraccion'`, `estado = 'hecha'` y `artefacto` no nulo, **ordenadas por `clave`**. Por cada una:
   la fuente cuyo `tipos()` contiene `$u->tipo` (ninguna → `\LogicException('fuente_desconocida')`); `contenido =
   $almacen->leer($r, $u->artefacto)`; si `$u->contiene_pii`, `Bitacora::registrar($r, 'lectura', 'plan.'.$u->tipo,
   $u->registros)`. Un `\DomainException` de la fuente → fila `componente` `art_<sha1(clave) 40>`, `api_ref =
   'unidad:'.$u->clave`, `destino: null`, `necesita_persona`, `artefacto_invalido` (nunca el texto de la excepción).
3. `gaps-extraccion.json` público **[4A]** (`rescates/<id>/publico/gaps-extraccion.json`; si no existe, nada): una
   fila `componente` por gap, en orden, `recurso_id = 'gap_<n>'` (n desde 1), `api_ref = 'gap:'.<codigo>`,
   `destino: null`, `necesita_persona`, `codigo_motivo = <codigo>` (un código que no calce con el patrón se cambia
   por `gap_desconocido`). Los `parametros` del gap no entran al plan.
4. Inconsistencias (D4), después de leer todas las unidades:
   - `valor_contradictorio`: grupos de registros de la misma entidad que comparten un `valorUnico` en el mismo campo;
     afectados = todos los registros de los grupos de 2 o más, en orden de lectura. `fecha_comparable` = todos los
     afectados tienen `fecha` válida.
   - `referencia_rota`: referencias verificables cuyo `apiRefDestino` no está entre las `api_ref` leídas (para `wp:<n>`
     vale `wp:page:<n>` o `wp:post:<n>`); afectados = los registros que referencian; `fecha_comparable = false`.
   - Una `PreguntaNueva('datos_inconsistentes', <subtipo>.':'.<entidad>, ['subtipo', 'entidad', 'total' => <afectados>,
     'ejemplos' => <los primeros 20 'recurso_id=campo' unidos por coma>, 'fecha_comparable'])` por `(subtipo, entidad)`
     con afectados. Orden: `valor_contradictorio` antes que `referencia_rota`; entidades `producto`, `cliente`,
     `pedido`, `medio`.
   - Respondida: `omitir_registro` → cada afectado `no_se_migra`/`registro_omitido`; `pedir_revision_hefesto` → cada
     afectado `necesita_persona`/`revision_hefesto`; `usar_valor_de_origen_mas_reciente` → en cada grupo, el de fecha
     mayor (empate: el primero leído) queda con su estado y motivo `valor_mas_reciente` y los demás pasan a
     `no_se_migra`/`reemplazado_por_mas_reciente`. Si una fila está en varias, se aplican en el orden de las preguntas
     y gana el primer `no_se_migra`. Sin respuesta → cada afectado queda `con_pregunta`, motivo = `subtipo`, con
     `preguntaCodigo`/`preguntaClave` de la primera pregunta abierta que lo afecta.
5. Cada URL del plan preliminar, en su orden: `ReglasDeDestinoDefinitivas::decidir($url, <respuesta de su huérfana o
   null>)` con el índice de la lectura. Su fila se agrega (el primer `recurso_id` gana) y su pregunta se junta.
6. Si `excedentes_rechazados_en` no es nulo: `Excedentes::recortar($filas, $r->cubre)`.
7. Preguntas del resultado: primero las de inconsistencias (orden del punto 4), después las huérfanas (orden del
   plan preliminar). Las ya respondidas no vuelven a salir.

**Qué produce cada fuente** (ids sin datos personales; el texto del origen que va a una fila pasa por
`TextoDelOrigen::neutralizar`. Excepción declarada: el `Str::slug(name)` de producto y categoría de Odoo reproduce la
URL pública que Odoo ya publica, `/shop/<slug>-<id>`, para que la redirección calce; los nombres de catálogo no son
datos de clientes, y ni `res.partner` ni ningún campo de cliente entra a un slug)

| unidad (`clave`) | fila | origen | destino | estado / motivo |
|---|---|---|---|---|
| `wp:pages:<n>` `[{id, link, slug}]` | `wp_page_<id>`, `pagina` | `link` limpia, `wp:page:<id>` | `{paginas, Url::ruta(link), pagina}` | `automatico`/`conserva_ruta` |
| `wp:posts:<n>` `[{id, link, slug}]` | `wp_post_<id>`, `entrada` | `link`, `wp:post:<id>` | `{blog, /blog/<slug>, entrada}` | `automatico`/`entrada` |
| `wp:categories:<n>` `[{id, link, slug}]` | `wp_cat_<id>`, `categoria` | `link`, `wp:cat:<id>` | `{blog, /blog/categoria/<slug>, categoria}` | `automatico`/`categoria` |
| `wp:tags:<n>` `[{id, link, slug}]` | `wp_tag_<id>`, `url` | `link`, `wp:tag:<id>` | `{blog, /blog?etiqueta=<slug>, etiqueta}` | `automatico`/`etiqueta` |
| `wp:media:<n>` `[{id, link, source_url, post}]` | `wp_media_<id>`, `medio` | `source_url`, `wp:media:<id>` | `{medios, null, medio}` | `automatico`/`medio`; `post > 0` → `referencia('medio', …, 'post', 'wp:'.post, true)`; además `adjunto(link, post > 0 ? 'wp:'.post : null)`; `IndiceDeRecursos::padreDeAdjunto` resuelve `wp:<n>` con `porApi('wp:page:<n>')` y si no `porApi('wp:post:<n>')`, al decidir (cuando ya se leyó todo) |
| `woo:store:products:<n>` `[{id, permalink, slug, sku, prices{price}}]` y `woo:v3:products:<n>` `[{id, permalink, slug, sku, price}]` | `woo_prod_<id>`, `producto` | `permalink`, `woo:product:<id>`; alias `producto:<slug>`, `producto:<id>` | `{tienda, /tienda/<slug>, producto}` | `automatico`/`producto`; `valorUnico('producto', 'sku', sku)`; en wc/v3, `fecha(date_modified_gmt)` |
| `woo:v3:customers:<n>` `[{id, email}]` | `woo_cli_<id>`, `cliente` | `woo:customer:<id>` | `{clientes, null, cliente}` | `automatico`/`cliente`; `valorUnico('cliente', 'email', email)` y `fecha(date_modified_gmt)` |
| `woo:v3:orders:<n>` `[{id, customer_id}]` | `woo_ped_<id>`, `pedido` | `woo:order:<id>` | `{tienda, null, pedido}` | `automatico`/`pedido`; `customer_id > 0` → `referencia('pedido', …, 'customer_id', 'woo:customer:<cid>', <se leyó alguna woo:v3:customers>)` |
| `odoo:read:product.template:<n>` y `csv:odoo_product_template` `[{id, name, list_price, default_code}]` | `odoo_pt_<id>`, `producto` | `https://<dominio>/shop/<Str::slug(name)>-<id>`, `odoo:product.template:<id>` | `{tienda, /tienda/<Str::slug(name)>, producto}` | `automatico`/`producto`; `valorUnico('producto', 'sku', default_code)` |
| `odoo:read:product.category:<n>` y `csv:odoo_product_category` `[{id, name}]` | `odoo_cat_<id>`, `categoria` | `https://<dominio>/shop/category/<slug>-<id>`, `odoo:product.category:<id>` | `{tienda, /tienda/categoria/<slug>, categoria}` | `automatico`/`categoria` |
| `odoo:read:website.page:<n>` `[{id, url, website_published}]` (solo publicadas) | `odoo_pag_<id>`, `pagina` | `https://<dominio><url>`, `odoo:website.page:<id>` | `{paginas, Url::ruta(...), pagina}` | `automatico`/`conserva_ruta` |
| `odoo:read:res.partner:<n>` y `csv:odoo_res_partner` `[{id, email}]` | `odoo_cli_<id>`, `cliente` | `odoo:res.partner:<id>` | `{clientes, null, cliente}` | `automatico`/`cliente`; `valorUnico('cliente', 'email', email)` (Odoo no trae fecha: nunca es comparable) |
| `odoo:read:sale.order:<n>` y `csv:odoo_sale_order` `[{id, partner_id}]` | `odoo_ped_<id>`, `pedido` | `odoo:sale.order:<id>` | `{tienda, null, pedido}` | `automatico`/`pedido`; `partner_id` (entero o `[id, nombre]`; el nombre se descarta) → `referencia('pedido', …, 'partner_id', 'odoo:res.partner:<id>', <se leyó res.partner>)` |
| `csv:hashes_wp` | `comp_cuentas_legadas`, `componente` | `csv:hashes_wp` | `{cuentas_legadas, null, null}` | `automatico`/`hashes_importados` (una sola fila; nada de su contenido) |
| `rastreo:url:<sha1>` (HTML; URL en `parametros['url']`) | `pag_<sha1(Url::clave(url))>`, `pagina` | la URL | `{paginas, Url::ruta(url), pagina}` | `estatico`: `automatico`/`conserva_ruta`; `otro`: `necesita_persona`/`plataforma_no_soportada`; por cada formulario de `PaginaLeida::desdeHtml` **[c3]**: `form_<sha1(url) 40>_<i>`, `formulario`, `api_ref = 'formulario:'.<i>`, `{formularios, null, formulario}`, `necesita_persona`/`formulario_detectado` |

Las demás claves de esos tipos (`wp:menus`, `woo:v3:coupons|taxes|shipping_zones`, `odoo:fields:*`,
`odoo:read:sale.order.line|stock.quant|product.product`, `csv:odoo_sale_order_line|odoo_stock_quant`, `rastreo:robots`)
no dan filas. Un `id` que no sea un entero positivo (o un texto de solo dígitos, como trae el CSV) descarta el ítem. Contenido que no es una lista JSON (o, en rastreo,
un HTML vacío) → `\DomainException('artefacto_invalido')`.

**Soporte — se agrega a `DatosDeMapeo`** (y `tests/Soporte/DatosDeMapeo.php` entra en la lista de archivos de esta tarea)
```php
    /** Una tienda WooCommerce sintética: 2 productos con el mismo sku (sin fecha), 2 clientes con el mismo correo (con fecha),
     *  y 2 pedidos, uno de un cliente que no existe. */
    public static function tienda(): Rescate
    {
        $r = rescate('mapeando', ['insumos_completos' => true]);
        DatosDeMapeo::diagnostico($r, 'woocommerce', ['https://ejemplo.cl/nosotros/', 'https://ejemplo.cl/?p=12', 'https://ejemplo.cl/feed/', 'https://ejemplo.cl/promo-verano/', 'https://ejemplo.cl/producto/silla/']);
        DatosDeMapeo::unidad($r, 'wp:pages:1', 'wp_rest', json_encode([['id' => 5, 'link' => 'https://ejemplo.cl/nosotros/', 'slug' => 'nosotros', 'title' => ['rendered' => 'Nosotros']]]));
        DatosDeMapeo::unidad($r, 'wp:posts:1', 'wp_rest', json_encode([['id' => 12, 'link' => 'https://ejemplo.cl/2024/05/hola/', 'slug' => 'hola']]));
        DatosDeMapeo::unidad($r, 'wp:media:1', 'wp_rest', json_encode([['id' => 40, 'link' => 'https://ejemplo.cl/nosotros/foto/', 'source_url' => 'https://ejemplo.cl/wp-content/uploads/foto.jpg', 'post' => 5]]));
        DatosDeMapeo::unidad($r, 'woo:store:products:1', 'woo_store', json_encode([
            ['id' => 7, 'permalink' => 'https://ejemplo.cl/producto/silla/', 'slug' => 'silla', 'sku' => 'S-1', 'prices' => ['price' => '15990']],
            ['id' => 8, 'permalink' => 'https://ejemplo.cl/producto/mesa/', 'slug' => 'mesa', 'sku' => 'S-1', 'prices' => ['price' => '24990']],
        ]));
        DatosDeMapeo::unidad($r, 'woo:v3:customers:1', 'woo_rest', json_encode([['id' => 1, 'email' => 'uno@demo.invalid', 'first_name' => 'Cliente Uno', 'date_modified_gmt' => '2026-11-01T10:00:00'], ['id' => 2, 'email' => ' UNO@demo.invalid ', 'date_modified_gmt' => '2026-11-20T10:00:00']]), pii: true, registros: 2);
        DatosDeMapeo::unidad($r, 'woo:v3:orders:1', 'woo_rest', json_encode([['id' => 90, 'customer_id' => 1, 'billing' => ['email' => 'uno@demo.invalid', 'rut' => '11.111.111-1']], ['id' => 91, 'customer_id' => 77, 'total' => '15990']]), pii: true, registros: 2);

        return $r;
    }
```

**Test (escribirlo primero) — `tests/Feature/Mapeo/ArmadorDelPlanTest.php`**
```php
<?php

declare(strict_types=1);

use Hefesto\Rescate\Extraccion\AlmacenDeArtefactos;
use Hefesto\Rescate\Mapeo\ArmadorDelPlan;
use Hefesto\Rescate\Mapeo\FilaDelPlan;
use Hefesto\Rescate\Mapeo\ResumenDelPlan;
use Hefesto\Rescate\Mapeo\TablaDelPlan;
use Hefesto\Rescate\Mapeo\Url;
use Hefesto\Rescate\Modelos\RescatePlanFila;
use Hefesto\Rescate\Modelos\RescatePregunta;
use Hefesto\Rescate\Preguntas\PreguntaNueva;
use Hefesto\Rescate\Preguntas\Preguntas;
use Hefesto\Rescate\Tests\Soporte\DatosDeMapeo;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Storage;

beforeEach(function (): void {
    Carbon::setTestNow('2026-12-03 10:00:00');
    Storage::fake('rescate-privado');
    config(['rescate.bitacora.clave' => str_repeat('b', 32)]);
});
afterEach(fn () => Carbon::setTestNow());

it('arma las filas de una tienda WooCommerce en orden de unidad y después las URLs del plan preliminar', function (): void {
    $res = app(ArmadorDelPlan::class)->armar(DatosDeMapeo::tienda());

    expect(array_map(fn (FilaDelPlan $f): string => $f->recursoId.'|'.$f->estado.'|'.$f->codigoMotivo, $res->filas))->toBe([
        'woo_prod_7|con_pregunta|valor_contradictorio',
        'woo_prod_8|con_pregunta|valor_contradictorio',
        'woo_cli_1|con_pregunta|valor_contradictorio',
        'woo_cli_2|con_pregunta|valor_contradictorio',
        'woo_ped_90|automatico|pedido',
        'woo_ped_91|con_pregunta|referencia_rota',
        'wp_media_40|automatico|medio',
        'wp_page_5|automatico|conserva_ruta',
        'wp_post_12|automatico|entrada',
        'url_'.sha1((string) Url::clave('https://ejemplo.cl/?p=12')).'|automatico|consulta_resuelta',
        'url_'.sha1((string) Url::clave('https://ejemplo.cl/feed/')).'|no_se_migra|responde_410',
        'url_'.sha1((string) Url::clave('https://ejemplo.cl/promo-verano/')).'|con_pregunta|url_huerfana',
    ])->and(array_map(fn (PreguntaNueva $p): string => $p->codigo.'|'.$p->clave, $res->preguntas))->toBe([
        'datos_inconsistentes|valor_contradictorio:producto',
        'datos_inconsistentes|valor_contradictorio:cliente',
        'datos_inconsistentes|referencia_rota:pedido',
        'destino_de_url_huerfana|'.sha1('https://ejemplo.cl/promo-verano/'),
    ])->and(array_map(fn (PreguntaNueva $p): array => $p->parametros, array_slice($res->preguntas, 0, 3)))->toBe([
        ['subtipo' => 'valor_contradictorio', 'entidad' => 'producto', 'total' => 2, 'ejemplos' => 'woo_prod_7=sku,woo_prod_8=sku', 'fecha_comparable' => false],
        ['subtipo' => 'valor_contradictorio', 'entidad' => 'cliente', 'total' => 2, 'ejemplos' => 'woo_cli_1=email,woo_cli_2=email', 'fecha_comparable' => true],
        ['subtipo' => 'referencia_rota', 'entidad' => 'pedido', 'total' => 1, 'ejemplos' => 'woo_ped_91=customer_id', 'fecha_comparable' => false],
    ])->and($res->filas[4]->paraElPortal())->toBe([
        'recurso_id' => 'woo_ped_90', 'tipo' => 'pedido',
        'origen' => ['api_ref' => 'woo:order:90'],
        'destino' => ['modulo' => 'tienda', 'ruta_nueva' => null, 'entidad' => 'pedido'],
        'estado' => 'automatico', 'codigo_motivo' => 'pedido',
    ])->and($res->filas[0]->paraElPortal()['origen'])->toBe(['url' => 'https://ejemplo.cl/producto/silla/', 'api_ref' => 'woo:product:7']);
});

it('ningún dato personal llega al plan, a las preguntas ni a la base; la lectura queda en la bitácora', function (): void {
    $r = DatosDeMapeo::tienda();
    $armador = app(ArmadorDelPlan::class);
    DB::transaction(fn () => $armador->guardar($r, $armador->armar($r)));

    $todo = json_encode([
        RescatePlanFila::query()->get()->toArray(),
        RescatePregunta::query()->get()->toArray(),
        DB::table('rescate_bitacora_datos')->get()->toArray(),
    ]);
    expect($todo)->not->toContain('demo.invalid')->not->toContain('Cliente Uno')->not->toContain('11.111.111-1')
        ->and(DB::table('rescate_bitacora_datos')->where(['rescate_id' => $r->id, 'accion' => 'lectura', 'recurso' => 'plan.woo_rest'])->count())->toBe(2);
});

it('guardar crea las preguntas una vez y enlaza cada fila con la suya', function (): void {
    $r = DatosDeMapeo::tienda();
    $armador = app(ArmadorDelPlan::class);
    $nuevas = DB::transaction(fn () => $armador->guardar($r, $armador->armar($r)));
    $otraVez = DB::transaction(fn () => $armador->guardar($r, $armador->armar($r)));

    $huerfana = RescatePregunta::query()->where('codigo', 'destino_de_url_huerfana')->sole();
    $productos = RescatePregunta::query()->where('clave', 'valor_contradictorio:producto')->sole();
    expect($nuevas)->toHaveCount(4)->and($otraVez)->toBe([])
        ->and(RescatePregunta::query()->count())->toBe(4)
        ->and(RescatePlanFila::query()->whereIn('recurso_id', ['woo_prod_7', 'woo_prod_8'])->pluck('pregunta_id')->unique()->values()->all())->toBe([$productos->id])
        ->and(RescatePlanFila::query()->where('recurso_id', 'url_'.sha1((string) Url::clave('https://ejemplo.cl/promo-verano/')))->value('pregunta_id'))->toBe($huerfana->id)
        ->and(RescatePlanFila::query()->where('recurso_id', 'woo_ped_90')->value('pregunta_id'))->toBeNull();
});

it('la pregunta lleva hasta 20 ejemplos y el total, y ningún valor del origen llega a la base ni al endpoint', function (): void {
    $r = rescate('mapeando', ['insumos_completos' => true]);
    DatosDeMapeo::diagnostico($r, 'woocommerce');
    DatosDeMapeo::unidad($r, 'woo:v3:customers:1', 'woo_rest', json_encode(array_map(
        fn (int $i): array => ['id' => $i, 'email' => 'repetido@demo.invalid', 'first_name' => 'Cliente '.$i, 'date_modified_gmt' => '2026-11-'.str_pad((string) min($i, 28), 2, '0', STR_PAD_LEFT).'T08:00:00'],
        range(1, 25),
    )), pii: true, registros: 25);
    $armador = app(ArmadorDelPlan::class);
    DB::transaction(fn () => $armador->guardar($r, $armador->armar($r)));
    DB::transaction(fn () => app(Preguntas::class)->detenerSiHayAbiertas($r->refresh()));

    $p = RescatePregunta::query()->sole();
    expect($p->parametros['total'])->toBe(25)
        ->and(explode(',', $p->parametros['ejemplos']))->toBe(array_map(fn (int $i): string => 'woo_cli_'.$i.'=email', range(1, 20)))
        ->and($p->opciones)->toBe(['usar_valor_de_origen_mas_reciente', 'omitir_registro', 'pedir_revision_hefesto']);

    $respuesta = llamar('GET', '/rescate/v1/rescates/'.$r->id.'/preguntas')->assertOk()->getContent();
    foreach ([json_encode($p->toArray()), (string) $respuesta] as $texto) {
        expect($texto)->not->toContain('demo.invalid')->not->toContain('Cliente 1')->not->toContain('2026-11-0')->not->toContain('T08:00:00');
    }
});

it('en la tienda, ni la pregunta guardada ni el endpoint llevan sku, precios, correos, nombres ni fechas del origen', function (): void {
    $r = DatosDeMapeo::tienda();
    $armador = app(ArmadorDelPlan::class);
    DB::transaction(fn () => $armador->guardar($r, $armador->armar($r)));
    DB::transaction(fn () => app(Preguntas::class)->detenerSiHayAbiertas($r->refresh()));

    $guardadas = json_encode(RescatePregunta::query()->get()->toArray());
    $endpoint = (string) llamar('GET', '/rescate/v1/rescates/'.$r->id.'/preguntas')->assertOk()->getContent();
    foreach ([$guardadas, $endpoint] as $texto) {
        expect($texto)->not->toContain('S-1')->not->toContain('15990')->not->toContain('24990')->not->toContain('demo.invalid')
            ->not->toContain('Cliente Uno')->not->toContain('2026-11-20')->not->toContain('2026-11-01');
    }
});

it('armar es determinista', function (): void {
    $r = DatosDeMapeo::tienda();

    expect(app(ArmadorDelPlan::class)->armar($r))->toEqual(app(ArmadorDelPlan::class)->armar($r));
});

it('con las respuestas, las filas se deciden y el plan queda sin URLs por decidir', function (): void {
    $r = DatosDeMapeo::tienda();
    $armador = app(ArmadorDelPlan::class);
    $preguntas = app(Preguntas::class);
    DB::transaction(fn () => $armador->guardar($r, $armador->armar($r)));
    DB::transaction(fn () => $preguntas->detenerSiHayAbiertas($r->refresh()));
    $respuestas = ['valor_contradictorio:producto' => 'pedir_revision_hefesto', 'valor_contradictorio:cliente' => 'usar_valor_de_origen_mas_reciente', 'referencia_rota:pedido' => 'omitir_registro', sha1('https://ejemplo.cl/promo-verano/') => 'responder_410'];
    foreach (RescatePregunta::query()->orderBy('id')->get() as $p) {
        $preguntas->responder($r->refresh(), [$p->id], $respuestas[$p->clave], 'usr_7f3a', 'portal');
    }

    $res = $armador->armar($r->refresh());
    $porId = collect($res->filas)->keyBy('recursoId');
    expect($r->estado)->toBe('mapeando')
        ->and($res->preguntas)->toBe([])
        ->and($porId['woo_prod_8']->estado.'|'.$porId['woo_prod_8']->codigoMotivo)->toBe('necesita_persona|revision_hefesto')
        ->and($porId['woo_cli_1']->estado.'|'.$porId['woo_cli_1']->codigoMotivo)->toBe('no_se_migra|reemplazado_por_mas_reciente')
        ->and($porId['woo_cli_2']->estado.'|'.$porId['woo_cli_2']->codigoMotivo)->toBe('automatico|valor_mas_reciente')
        ->and($porId['woo_ped_91']->estado.'|'.$porId['woo_ped_91']->codigoMotivo)->toBe('no_se_migra|registro_omitido')
        ->and($porId['url_'.sha1((string) Url::clave('https://ejemplo.cl/promo-verano/'))]->estado)->toBe('no_se_migra')
        ->and(ResumenDelPlan::calcular($res->filas)['cobertura']['sin_decidir'])->toBe(0);
});

it('Odoo por API y por CSV dan las mismas filas de catálogo, sin el nombre ni el RUT del cliente', function (string $plataforma, string $tipo, string $producto, string $cliente): void {
    $r = rescate('mapeando', ['insumos_completos' => true]);
    DatosDeMapeo::diagnostico($r, $plataforma, ['https://ejemplo.cl/shop/silla-roble-3', 'https://ejemplo.cl/contacto', 'https://ejemplo.cl/web/login']);
    $id = fn (int $n): int|string => $tipo === 'csv' ? (string) $n : $n;   // el CSV trae todo como texto
    DatosDeMapeo::unidad($r, $producto, $tipo, json_encode([['id' => $id(3), 'name' => 'Silla Roble', 'default_code' => 'SR', 'list_price' => '15990']]));
    DatosDeMapeo::unidad($r, $cliente, $tipo, json_encode([['id' => $id(4), 'name' => 'Cliente Uno', 'email' => 'uno@demo.invalid', 'vat' => '11.111.111-1']]), pii: true);
    if ($tipo === 'odoo_rpc') {
        DatosDeMapeo::unidad($r, 'odoo:read:website.page:0', 'odoo_rpc', json_encode([['id' => 6, 'name' => 'Contacto', 'url' => '/contacto', 'website_published' => true], ['id' => 7, 'name' => 'Borrador', 'url' => '/borrador', 'website_published' => false]]));
    }

    $res = app(ArmadorDelPlan::class)->armar($r);
    $ids = array_map(fn (FilaDelPlan $f): string => $f->recursoId, $res->filas);
    expect($ids)->toContain('odoo_pt_3', 'odoo_cli_4', 'url_'.sha1((string) Url::clave('https://ejemplo.cl/web/login')))
        ->and(collect($res->filas)->firstWhere('recursoId', 'odoo_pt_3')->paraElPortal()['destino'])->toBe(['modulo' => 'tienda', 'ruta_nueva' => '/tienda/silla-roble', 'entidad' => 'producto'])
        ->and(json_encode(array_map(fn (FilaDelPlan $f): array => $f->paraElPortal(), $res->filas)))->not->toContain('Cliente Uno')->not->toContain('11.111.111-1')->not->toContain('demo.invalid')
        // con CSV no hay website.page: /contacto queda huérfana; por API la cubre la página publicada
        ->and(collect($res->preguntas)->pluck('codigo')->all())->toBe($tipo === 'odoo_rpc' ? [] : ['destino_de_url_huerfana']);
    if ($tipo === 'odoo_rpc') {
        expect($ids)->toContain('odoo_pag_6')->not->toContain('odoo_pag_7');
    }
})->with([
    'api' => ['odoo_api', 'odoo_rpc', 'odoo:read:product.template:0', 'odoo:read:res.partner:0'],
    'csv' => ['odoo_standard', 'csv', 'csv:odoo_product_template', 'csv:odoo_res_partner'],
]);

it('rastreo: estático conserva la ruta y otro pide persona; cada formulario es una fila', function (string $plataforma, string $estado, string $motivo): void {
    $r = rescate('mapeando', ['insumos_completos' => true]);
    DatosDeMapeo::diagnostico($r, $plataforma, ['https://ejemplo.cl/', 'https://ejemplo.cl/contacto']);
    foreach (['https://ejemplo.cl/' => '<html><head><title>Inicio</title></head><body><p>Hola</p></body></html>', 'https://ejemplo.cl/contacto' => '<html><head><title>Contacto</title></head><body><form action="/enviar" method="post"><input name="correo"></form></body></html>'] as $url => $html) {
        DatosDeMapeo::unidad($r, 'rastreo:url:'.sha1($url), 'rastreo', $html, parametros: ['url' => $url], extension: 'html');
    }

    $filas = collect(app(ArmadorDelPlan::class)->armar($r)->filas);
    $inicio = $filas->firstWhere('recursoId', 'pag_'.sha1((string) Url::clave('https://ejemplo.cl/')));
    expect($inicio->estado.'|'.$inicio->codigoMotivo)->toBe($estado.'|'.$motivo)
        ->and($inicio->paraElPortal()['destino'])->toBe(['modulo' => 'paginas', 'ruta_nueva' => '/', 'entidad' => 'pagina'])
        ->and($filas->where('tipo', 'formulario')->count())->toBe(1)
        ->and($filas->firstWhere('tipo', 'formulario')->codigoMotivo)->toBe('formulario_detectado')
        ->and($filas->where('tipo', 'url')->count())->toBe(0);
})->with([
    ['estatico', 'automatico', 'conserva_ruta'],
    ['otro', 'necesita_persona', 'plataforma_no_soportada'],
]);

it('los gaps de la extracción y un artefacto ilegible son filas para una persona, sin su texto', function (): void {
    $r = rescate('mapeando', ['insumos_completos' => true]);
    DatosDeMapeo::diagnostico($r, 'wordpress');
    AlmacenDeArtefactos::desdeConfig()->guardar($r, 'gaps-extraccion.json', json_encode([
        ['codigo' => 'campos_propios', 'parametros' => ['modelo' => 'res.partner', 'campos' => 3]],
        ['codigo' => 'no_se_pudo_leer', 'parametros' => ['unidad' => 'wp:tags:1', 'tipo' => 'wp_rest', 'motivo' => 'respuesta_inesperada']],
    ]), false);
    DatosDeMapeo::unidad($r, 'wp:pages:1', 'wp_rest', '<html>secreto-del-origen</html>');

    $filas = app(ArmadorDelPlan::class)->armar($r)->filas;
    expect(array_map(fn (FilaDelPlan $f): string => $f->recursoId.'|'.$f->tipo.'|'.$f->estado.'|'.$f->codigoMotivo, $filas))->toBe([
        'art_'.sha1('wp:pages:1').'|componente|necesita_persona|artefacto_invalido',
        'gap_1|componente|necesita_persona|campos_propios',
        'gap_2|componente|necesita_persona|no_se_pudo_leer',
    ])->and(json_encode(array_map(fn (FilaDelPlan $f): array => $f->paraElPortal(), $filas)))->not->toContain('secreto-del-origen')->not->toContain('res.partner');
});

it('el rechazo de la cotización complementaria deja lo sobrante fuera de cotización', function (): void {
    $r = rescate('esperando_cotizacion_complementaria', ['cubre' => ['productos' => 1, 'paginas' => 10, 'medios_bytes' => 0, 'clientes' => 10, 'pedidos' => 10, 'horas_persona' => 0]]);
    app(TablaDelPlan::class)->reemplazar($r, [
        DatosDeMapeo::fila('woo_prod_1', 'producto', 'https://ejemplo.cl/producto/a/', ['modulo' => 'tienda', 'ruta_nueva' => '/tienda/a', 'entidad' => 'producto'], motivo: 'producto'),
        DatosDeMapeo::fila('woo_prod_2', 'producto', 'https://ejemplo.cl/producto/b/', ['modulo' => 'tienda', 'ruta_nueva' => '/tienda/b', 'entidad' => 'producto'], motivo: 'producto'),
    ]);
    DB::transaction(fn () => app(ArmadorDelPlan::class)->aplicarRechazo($r));

    expect(RescatePlanFila::query()->orderBy('orden')->get(['recurso_id', 'estado', 'codigo_motivo', 'con_destino'])->toArray())->toBe([
        ['recurso_id' => 'woo_prod_1', 'estado' => 'automatico', 'codigo_motivo' => 'producto', 'con_destino' => true],
        ['recurso_id' => 'woo_prod_2', 'estado' => 'no_se_migra', 'codigo_motivo' => 'fuera_de_cotizacion', 'con_destino' => false],
    ])->and($r->fresh()->excedentes_rechazados_en)->not->toBeNull();
});
```

**Verificación**
- Rojo: `bash $S/verificar.sh rescate-plan-mapeo 4 --rojo 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Mapeo/ArmadorDelPlanTest.php'`
- Verde: `bash $S/verificar.sh rescate-plan-mapeo 4 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Mapeo/ArmadorDelPlanTest.php tests/Feature/Mapeo/PlanDeMapeoTest.php'` → 0 fallidos.

## Tarea 5 — Puerto hacia `extract-ir` (el adaptador HTTP va en la app host: Tarea 10)

**Archivos**
- `src/ExtractIr/{ExtractorDeIr,ExtractorDeIrNoConfigurado,PeticionDeIr,ResultadoDeIr,PuenteExtractIr}.php`
- `src/RescateServiceProvider.php`: `$this->app->bindIf(ExtractorDeIr::class, ExtractorDeIrNoConfigurado::class)`
  (la app host lo reemplaza con el adaptador de la Tarea 10; el paquete nunca trae un cliente HTTP)
- `tests/Soporte/ExtractorDeIrFalso.php`
- `tests/Feature/Mapeo/PuenteExtractIrTest.php`

**Contratos**
```php
interface ExtractorDeIr
{
    public function extraer(PeticionDeIr $peticion): ResultadoDeIr;
}

final class ExtractorDeIrNoConfigurado implements ExtractorDeIr   // no llama a nadie: siempre ResultadoDeIr::noConfigurado()
{
    public function extraer(PeticionDeIr $peticion): ResultadoDeIr;
}

final readonly class PeticionDeIr
{
    public function __construct(public string $slug, public string $resumen) {}
    /** slug = 'rescate_'.strtolower($r->id) (calza con ^[a-z][a-z0-9_]{1,39}$); el resumen tiene que ser un objeto JSON
     *  @throws \LengthException('resumen_demasiado_grande') si cuerpo() superaría extract_ir.max_cuerpo_bytes
     *  @throws \InvalidArgumentException('resumen_invalido') si no es un objeto JSON */
    public static function para(Rescate $r, string $resumen): self;
    /** JSON exacto {"resumen": <objeto>, "slug": "...", "llm": false}; sin name ni version (§18.1: el plan nunca llama al LLM) */
    public function cuerpo(): string;
}

final readonly class ResultadoDeIr
{
    private function __construct(public string $tipo, public ?string $ir, public ?string $codigo) {}
    public static function ok(string $ir): self;
    public static function reintentar(string $codigo): self;   // un código que no calce con ^[a-z][a-z0-9_]{2,63}$ se guarda como error_inesperado
    public static function rechazado(string $codigo): self;
    public static function noConfigurado(): self;
}

final class PuenteExtractIr
{
    public function __construct(private ExtractorDeIr $extractor, private Unidades $unidades, private AlmacenDeArtefactos $almacen) {}
    /** @return int|null  segundos hasta el próximo intento si la unidad espera; null si no hay nada que hacer o ya terminó */
    public function ejecutar(Rescate $r, \DateTimeImmutable $ahora): ?int;
}
```

**Reglas exactas de `ejecutar`**
1. Si `Storage::disk(config('rescate.extraccion.disco'))->exists('rescates/'.$r->id.'/publico/resumen-estructural.json')`
   es falso → `null`, sin unidad ni llamada.
2. `Unidades::sembrar($r, 'mapeo', [new UnidadNueva('mapeo:extract_ir', 'extract_ir')])` (idempotente). Si esa unidad
   no está `pendiente` → `null`. Si `Unidades::proxima($r, 'mapeo', $ahora)` es `null` → `proximaEspera($r, 'mapeo',
   $ahora)`.
3. `extraer(PeticionDeIr::para($r, $almacen->leer($r, <ruta del resumen>)))`, **fuera** de toda transacción:
   - `ok`: si el IR es JSON válido y mide ≤ `extract_ir.max_ir_bytes` → `guardar($r, 'extract-ir.json', $ir, false)` y
     `hecha($u, $ruta, sha256, false, 1)`; si no → `omitir($u, 'ir_invalido')`;
   - `reintentar` → `fallo($u, $codigo, $ahora)`; devuelve `proximaEspera` (o `null` si quedó `fallida`);
   - `rechazado` → `omitir($u, $codigo)`; `noConfigurado` → `omitir($u, 'extract_ir_no_configurado')`;
   - cualquier `\Throwable` del extractor → `fallo($u, 'error_inesperado', $ahora)`; su mensaje no se guarda ni se loguea.
   `PeticionDeIr::para` que lanza → `omitir($u, <su código>)`.
4. Nada del IR entra al plan en esta versión (decisión 9): queda como artefacto para el carril 5.

**Soporte — `tests/Soporte/ExtractorDeIrFalso.php`**
```php
<?php

declare(strict_types=1);

namespace Hefesto\Rescate\Tests\Soporte;

use Hefesto\Rescate\ExtractIr\ExtractorDeIr;
use Hefesto\Rescate\ExtractIr\PeticionDeIr;
use Hefesto\Rescate\ExtractIr\ResultadoDeIr;

final class ExtractorDeIrFalso implements ExtractorDeIr
{
    /** @var list<PeticionDeIr> */
    public array $peticiones = [];

    /** @param non-empty-list<ResultadoDeIr|\Throwable> $respuestas  en orden; la última se repite */
    public function __construct(private array $respuestas) {}

    public function extraer(PeticionDeIr $peticion): ResultadoDeIr
    {
        $this->peticiones[] = $peticion;
        $r = count($this->respuestas) > 1 ? array_shift($this->respuestas) : $this->respuestas[0];
        if ($r instanceof \Throwable) {
            throw $r;
        }

        return $r;
    }
}
```

**Soporte — se agrega a `DatosDeMapeo`** (y `tests/Soporte/DatosDeMapeo.php` entra en la lista de archivos de esta tarea)
```php
    public const RESUMEN_IR = '{"resumen_version":"1","source_stack":"odoo","files_scanned":0,"tables":[{"name":"res_partner","columns":[{"name":"x_sucursal","raw_type":"char"}]}],"enums":[],"warnings":[]}';

    /** un rescate en mapeando con resumen estructural público y un artefacto personal que nunca debe salir */
    public static function conResumen(): Rescate
    {
        $r = rescate('mapeando', ['insumos_completos' => true]);
        $almacen = AlmacenDeArtefactos::desdeConfig();
        $almacen->guardar($r, 'resumen-estructural.json', self::RESUMEN_IR, false);
        $almacen->guardar($r, 'odoo-read-res.partner-0.json', '[{"id":4,"email":"uno@demo.invalid"}]', true);

        return $r;
    }

    public static function puenteCon(ExtractorDeIrFalso $falso): \Hefesto\Rescate\ExtractIr\PuenteExtractIr
    {
        app()->instance(\Hefesto\Rescate\ExtractIr\ExtractorDeIr::class, $falso);

        return app(\Hefesto\Rescate\ExtractIr\PuenteExtractIr::class);
    }

    public static function unidadIr(Rescate $r): ?RescateUnidad
    {
        return RescateUnidad::query()->where(['rescate_id' => $r->id, 'etapa' => 'mapeo', 'clave' => 'mapeo:extract_ir'])->first();
    }
```

**Test (escribirlo primero) — `tests/Feature/Mapeo/PuenteExtractIrTest.php`**
```php
<?php

declare(strict_types=1);

use Carbon\CarbonImmutable;
use Hefesto\Rescate\Extraccion\AlmacenDeArtefactos;
use Hefesto\Rescate\ExtractIr\ExtractorDeIr;
use Hefesto\Rescate\ExtractIr\PuenteExtractIr;
use Hefesto\Rescate\ExtractIr\ResultadoDeIr;
use Hefesto\Rescate\Modelos\Rescate;
use Hefesto\Rescate\Modelos\RescateUnidad;
use Hefesto\Rescate\Tests\Soporte\DatosDeMapeo;
use Hefesto\Rescate\Tests\Soporte\ExtractorDeIrFalso;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Storage;

beforeEach(function (): void {
    Carbon::setTestNow('2026-12-03 10:00:00');
    Storage::fake('rescate-privado');
});
afterEach(fn () => Carbon::setTestNow());

it('manda solo el resumen estructural, sin LLM, con el slug del rescate, y guarda el IR', function (): void {
    $r = DatosDeMapeo::conResumen();
    $falso = new ExtractorDeIrFalso([ResultadoDeIr::ok('{"version":"1","entities":[]}')]);

    expect(DatosDeMapeo::puenteCon($falso)->ejecutar($r, CarbonImmutable::now()))->toBeNull()
        ->and($falso->peticiones)->toHaveCount(1)
        ->and(json_decode($falso->peticiones[0]->cuerpo(), true))->toBe(['resumen' => json_decode(DatosDeMapeo::RESUMEN_IR, true), 'slug' => 'rescate_'.strtolower($r->id), 'llm' => false])
        ->and($falso->peticiones[0]->cuerpo())->not->toContain('demo.invalid')
        ->and(DatosDeMapeo::unidadIr($r)->estado)->toBe('hecha')
        ->and(AlmacenDeArtefactos::desdeConfig()->leer($r, DatosDeMapeo::unidadIr($r)->artefacto))->toBe('{"version":"1","entities":[]}');
});

it('sin resumen estructural no hay unidad ni llamada', function (): void {
    $falso = new ExtractorDeIrFalso([ResultadoDeIr::ok('{}')]);

    expect(DatosDeMapeo::puenteCon($falso)->ejecutar(rescate('mapeando'), CarbonImmutable::now()))->toBeNull()
        ->and($falso->peticiones)->toBe([])
        ->and(RescateUnidad::query()->count())->toBe(0);
});

it('reintenta con espera y a los 3 intentos deja de llamar; el mapeo sigue sin IR', function (): void {
    $r = DatosDeMapeo::conResumen();
    $falso = new ExtractorDeIrFalso([ResultadoDeIr::reintentar('extract_ir_no_responde')]);
    $puente = DatosDeMapeo::puenteCon($falso);

    $espera = $puente->ejecutar($r, CarbonImmutable::now());
    expect($espera)->toBeInt()->toBeGreaterThan(0)
        ->and($puente->ejecutar($r, CarbonImmutable::now()))->toBeInt()   // todavía en espera: no llama
        ->and($falso->peticiones)->toHaveCount(1);

    foreach ([1, 2, 3] as $dia) {
        Carbon::setTestNow(Carbon::parse('2026-12-03 10:00:00')->addDays($dia));
        $puente->ejecutar($r, CarbonImmutable::now());
    }

    expect($falso->peticiones)->toHaveCount(3)
        ->and(DatosDeMapeo::unidadIr($r)->only(['estado', 'motivo_fallo']))->toBe(['estado' => 'fallida', 'motivo_fallo' => 'extract_ir_no_responde']);
});

it('un rechazo, un IR inválido o demasiado grande y el puerto sin configurar no reintentan', function (string $caso, string $motivo): void {
    $r = DatosDeMapeo::conResumen();
    if ($caso === 'no configurado') {
        $puente = app(PuenteExtractIr::class);
    } else {
        config(['rescate.extract_ir.max_ir_bytes' => 20]);
        $puente = DatosDeMapeo::puenteCon(new ExtractorDeIrFalso([match ($caso) {
            'rechazo' => ResultadoDeIr::rechazado('resumen_invalido'),
            'ir no json' => ResultadoDeIr::ok('no-json'),
            'ir grande' => ResultadoDeIr::ok('{"entities":["'.str_repeat('a', 30).'"]}'),
        }]));
    }

    expect($puente->ejecutar($r, CarbonImmutable::now()))->toBeNull()
        ->and(DatosDeMapeo::unidadIr($r)->only(['estado', 'motivo_fallo']))->toBe(['estado' => 'omitida', 'motivo_fallo' => $motivo])
        ->and($puente->ejecutar($r, CarbonImmutable::now()))->toBeNull();
})->with([
    ['rechazo', 'resumen_invalido'],
    ['ir no json', 'ir_invalido'],
    ['ir grande', 'ir_invalido'],
    ['no configurado', 'extract_ir_no_configurado'],
]);
```
`omitir` guarda su motivo en `motivo_fallo` (4A, `Unidades::omitir`); si 4A lo guarda en otra columna, el constructor
escribe `bloqueo.md` en vez de cambiar la aserción.
```php
it('dos corridas tras el éxito no vuelven a llamar', function (): void {
    $r = DatosDeMapeo::conResumen();
    $falso = new ExtractorDeIrFalso([ResultadoDeIr::ok('{}')]);
    $puente = DatosDeMapeo::puenteCon($falso);
    $puente->ejecutar($r, CarbonImmutable::now());
    $puente->ejecutar($r, CarbonImmutable::now());

    expect($falso->peticiones)->toHaveCount(1);
});

it('la excepción del extractor no deja su mensaje en ninguna parte', function (): void {
    $r = DatosDeMapeo::conResumen();
    DatosDeMapeo::puenteCon(new ExtractorDeIrFalso([new RuntimeException('Bearer tok_secreto_123 uno@demo.invalid')]))->ejecutar($r, CarbonImmutable::now());

    expect(DatosDeMapeo::unidadIr($r)->motivo_fallo)->toBe('error_inesperado')
        ->and(json_encode(DB::table('rescate_unidades')->get()))->not->toContain('tok_secreto_123')->not->toContain('demo.invalid');
});

it('un resumen que no es objeto o que excede el cuerpo máximo no sale', function (string $resumen, string $motivo): void {
    config(['rescate.extract_ir.max_cuerpo_bytes' => 200]);
    $r = rescate('mapeando');
    AlmacenDeArtefactos::desdeConfig()->guardar($r, 'resumen-estructural.json', $resumen, false);
    $falso = new ExtractorDeIrFalso([ResultadoDeIr::ok('{}')]);
    DatosDeMapeo::puenteCon($falso)->ejecutar($r, CarbonImmutable::now());

    expect($falso->peticiones)->toBe([])->and(DatosDeMapeo::unidadIr($r)->motivo_fallo)->toBe($motivo);
})->with([
    ['[1,2,3]', 'resumen_invalido'],
    ['{"tables":"'.str_repeat('x', 300).'"}', 'resumen_demasiado_grande'],
]);

arch('el puente no tiene cliente HTTP, ni red del origen, ni IA')
    ->expect('Hefesto\Rescate\ExtractIr')
    ->not->toUse(['Illuminate\Support\Facades\Http', 'Illuminate\Http\Client', 'GuzzleHttp', 'Symfony\Component\HttpClient', 'Psr\Http\Client', 'Hefesto\RedSegura', 'Hefesto\Rescate\Red', 'Hefesto\Rescate\Ia']);
```

**Verificación**
- Rojo: `bash $S/verificar.sh rescate-plan-mapeo 5 --rojo 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Mapeo/PuenteExtractIrTest.php'`
- Verde: `bash $S/verificar.sh rescate-plan-mapeo 5 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Mapeo/PuenteExtractIrTest.php tests/Feature/Red/SalidaUnicaRescateTest.php'` → 0 fallidos (la frontera de salida sigue sin permisos nuevos).

## Tarea 6 — Trabajo `MapearRescate`, excedentes (`mapeo_completo` / `mapeo_con_excedentes`) y programación

**Archivos**
- `src/Jobs/MapearRescate.php` (`ShouldQueue`, `ShouldBeUnique` con `uniqueId() = $rescateId`, trait
  `TrabajoDeRescate`, cola `config('rescate.colas.pago')`)
- `src/Consola/MapearPendientes.php` (`rescate:mapear-pendientes`)
- `src/RescateServiceProvider.php`: el comando y su programación `everyMinute()->withoutOverlapping()`
- `src/Comandos/Despachador.php`: `Comando::CotizacionComplementariaRechazada => $this->rechazarExcedentes($rescate)`,
  que llama a `ArmadorDelPlan::aplicarRechazo($rescate)` y después `aplicar($rescate,
  'cotizacion_complementaria_rechazada')`, en la misma transacción del comando
- `tests/Soporte/DatosDeMapeo.php` (agregar `responderTienda`, abajo)
- `tests/Feature/Mapeo/MapearRescateTest.php`

**Reglas exactas de `handle()`**
1. Relee el rescate; si no está en `mapeando`, termina.
2. `$espera = PuenteExtractIr::ejecutar($r, now()->toImmutable())` (la firma exige `\DateTimeImmutable`; `now()` es un `Carbon` mutable); si es entero → `$this->release($espera)` y termina.
3. `$resultado = ArmadorDelPlan::armar($r)` (lee artefactos: fuera de transacción).
4. En una transacción: relee con `Despachador::consultaDelRescate($id)->first()`; si ya no está en `mapeando`,
   termina. `$nuevas = guardar($r, $resultado)`. Si `Preguntas::detenerSiHayAbiertas($r, $nuevas)` → termina. Si
   `ResumenDelPlan::calcular($resultado->filas)['cobertura']['sin_decidir'] > 0` → `\LogicException('plan_con_urls_sin_decidir')`.
   `$exc = Excedentes::calcular($resultado->filas, $r->cubre)`; si `Excedentes::hay($exc)` y
   `excedentes_rechazados_en === null` → `aplicar($r, 'mapeo_con_excedentes', new Detalle(datosEvento: ['excedentes'
   => $exc]))`; si no → `aplicar($r, 'mapeo_completo')`.
5. Nunca sale a la red del origen ni llama a la IA.

`MapearPendientes`: `Rescate::query()->where('estado', 'mapeando')->select('id')->chunkById(500, fn ($lote) => …)` y
`MapearRescate::dispatch($id)` por cada id, hasta agotarlos (ULID ordenable: `chunkById` avanza con `id > último`).
Nada de `limit(500)` ni `take`.

**Soporte — se agrega a `DatosDeMapeo`**
```php
    /** responde las 4 preguntas de tienda() (desde esperando_respuesta) y deja el rescate en mapeando.
     *  Quedan vivos: woo_prod_7 y woo_prod_8 (necesita_persona), woo_cli_2, woo_ped_90 y wp_page_5. */
    public static function responderTienda(Rescate $r): void
    {
        $respuestas = [
            'valor_contradictorio:producto' => 'pedir_revision_hefesto',
            'valor_contradictorio:cliente' => 'usar_valor_de_origen_mas_reciente',
            'referencia_rota:pedido' => 'omitir_registro',
            sha1('https://ejemplo.cl/promo-verano/') => 'responder_410',
        ];
        foreach (RescatePregunta::query()->where('rescate_id', $r->id)->where('estado', 'abierta')->orderBy('id')->get() as $p) {
            app(Preguntas::class)->responder($r->refresh(), [$p->id], $respuestas[$p->clave], 'usr_7f3a', 'portal');
        }
        $r->refresh();
    }
```

**Test (escribirlo primero) — `tests/Feature/Mapeo/MapearRescateTest.php`**
```php
<?php

declare(strict_types=1);

use Hefesto\Rescate\Jobs\MapearRescate;
use Hefesto\Rescate\Mapeo\TablaDelPlan;
use Hefesto\Rescate\Modelos\RescateEvento;
use Hefesto\Rescate\Modelos\RescatePlanFila;
use Hefesto\Rescate\Tests\Soporte\DatosDeMapeo;
use Illuminate\Console\Scheduling\Schedule;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Queue;
use Illuminate\Support\Facades\Storage;

const CUBRE_TODO = ['productos' => 10, 'paginas' => 10, 'medios_bytes' => 0, 'clientes' => 10, 'pedidos' => 10, 'horas_persona' => 0];
const CUBRE_SIN_PRODUCTOS = ['productos' => 0, 'paginas' => 10, 'medios_bytes' => 0, 'clientes' => 10, 'pedidos' => 10, 'horas_persona' => 0];

beforeEach(function (): void {
    Carbon::setTestNow('2026-12-03 10:00:00');
    Storage::fake('rescate-privado');
    config(['rescate.bitacora.clave' => str_repeat('b', 32)]);
});
afterEach(fn () => Carbon::setTestNow());

it('las preguntas detienen el mapeo; con todo respondido y cubierto, el plan queda listo y cumple el schema', function (): void {
    $r = DatosDeMapeo::tienda();
    $r->forceFill(['cubre' => CUBRE_TODO])->save();

    MapearRescate::dispatchSync($r->id);
    expect($r->refresh()->estado)->toBe('esperando_respuesta')
        ->and(RescateEvento::query()->where('tipo', 'pregunta_creada')->count())->toBe(4);

    DatosDeMapeo::responderTienda($r);
    MapearRescate::dispatchSync($r->id);

    expect($r->refresh()->estado)->toBe('plan_listo')
        ->and(RescateEvento::query()->where('tipo', 'plan_listo')->count())->toBe(1)
        ->and(RescatePlanFila::query()->where('rescate_id', $r->id)->where('estado', 'con_pregunta')->count())->toBe(0);

    $res = llamar('GET', '/rescate/v1/rescates/'.$r->id.'/plan')->assertOk()->assertJsonPath('resumen.cobertura.sin_decidir', 0);
    file_put_contents(DatosDeMapeo::emitidos('plan-emitido').'/plan-tienda.json', (string) $res->getContent());
});

it('con excedentes pide la cotización complementaria con el volumen, y el evento queda para validar contra el schema', function (): void {
    $r = DatosDeMapeo::tienda();
    $r->forceFill(['cubre' => CUBRE_SIN_PRODUCTOS])->save();
    MapearRescate::dispatchSync($r->id);
    DatosDeMapeo::responderTienda($r);
    MapearRescate::dispatchSync($r->id);

    $e = RescateEvento::query()->where('tipo', 'cotizacion_complementaria_requerida')->sole();
    expect($r->refresh()->estado)->toBe('esperando_cotizacion_complementaria')
        ->and($e->datos)->toBe(['excedentes' => ['productos' => 2, 'paginas' => 0, 'medios_bytes' => 0, 'clientes' => 0, 'pedidos' => 0, 'horas_persona' => 0]]);
    file_put_contents(DatosDeMapeo::emitidos('../eventos-emitidos').'/'.$e->tipo.'-'.$e->cursor.'.json', json_encode($e->paraElPortal(), JSON_THROW_ON_ERROR | JSON_UNESCAPED_SLASHES));
});

it('rechazar la cotización complementaria deja lo sobrante fuera de cotización y el plan listo', function (): void {
    $r = DatosDeMapeo::tienda();
    $r->forceFill(['cubre' => CUBRE_SIN_PRODUCTOS])->save();
    MapearRescate::dispatchSync($r->id);
    DatosDeMapeo::responderTienda($r);
    MapearRescate::dispatchSync($r->id);

    comando(sobre('cotizacion_complementaria_rechazada', $r->id))->assertStatus(202)->assertJsonPath('estado', 'plan_listo');
    expect(RescatePlanFila::query()->where('recurso_id', 'woo_prod_7')->first()->only(['estado', 'codigo_motivo']))->toBe(['estado' => 'no_se_migra', 'codigo_motivo' => 'fuera_de_cotizacion'])
        ->and($r->refresh()->excedentes_rechazados_en)->not->toBeNull();
});

it('aceptar la cotización complementaria deja el excedente en el plan', function (): void {
    $r = DatosDeMapeo::tienda();
    $r->forceFill(['cubre' => CUBRE_SIN_PRODUCTOS])->save();
    MapearRescate::dispatchSync($r->id);
    DatosDeMapeo::responderTienda($r);
    MapearRescate::dispatchSync($r->id);

    comando(sobre('cotizacion_complementaria_aceptada', $r->id, ['referencia_cotizacion' => 'COT-2', 'cubre' => CUBRE_TODO]))->assertStatus(202)->assertJsonPath('estado', 'plan_listo');
    expect(RescatePlanFila::query()->where('recurso_id', 'woo_prod_7')->first()->only(['estado', 'codigo_motivo']))->toBe(['estado' => 'necesita_persona', 'codigo_motivo' => 'revision_hefesto']);
});

it('el trabajo es idempotente y no hace nada fuera de mapeando', function (): void {
    $r = DatosDeMapeo::tienda();
    $r->forceFill(['cubre' => CUBRE_TODO])->save();
    MapearRescate::dispatchSync($r->id);
    DatosDeMapeo::responderTienda($r);
    MapearRescate::dispatchSync($r->id);
    $eventos = RescateEvento::query()->count();
    $filas = app(TablaDelPlan::class)->filas($r);

    MapearRescate::dispatchSync($r->id);
    MapearRescate::dispatchSync($r->id);
    expect(RescateEvento::query()->count())->toBe($eventos)
        ->and(app(TablaDelPlan::class)->filas($r))->toEqual($filas);
});

it('mientras extract-ir espera un reintento, el trabajo se libera sin armar el plan', function (): void {
    $r = DatosDeMapeo::conResumen();
    DatosDeMapeo::diagnostico($r, 'odoo_api');
    $falso = new \Hefesto\Rescate\Tests\Soporte\ExtractorDeIrFalso([\Hefesto\Rescate\ExtractIr\ResultadoDeIr::reintentar('extract_ir_no_responde')]);
    app()->instance(\Hefesto\Rescate\ExtractIr\ExtractorDeIr::class, $falso);

    MapearRescate::dispatchSync($r->id);
    expect($r->refresh()->estado)->toBe('mapeando')
        ->and($falso->peticiones)->toHaveCount(1)
        ->and(RescatePlanFila::query()->count())->toBe(0);
});

it('mapear-pendientes encola solo los rescates en mapeando y está programado cada minuto sin solaparse', function (): void {
    Queue::fake();
    rescate('mapeando');
    rescate('mapeando', ['dominio' => 'otro.cl', 'dominio_registrable' => 'otro.cl']);
    rescate('plan_listo', ['dominio' => 'tercero.cl', 'dominio_registrable' => 'tercero.cl']);

    Artisan::call('rescate:mapear-pendientes');
    Queue::assertPushed(MapearRescate::class, 2);

    $evento = collect(app(Schedule::class)->events())->first(fn ($e): bool => str_contains((string) $e->command, 'rescate:mapear-pendientes'));
    expect($evento)->not->toBeNull()
        ->and($evento->expression)->toBe('* * * * *')
        ->and($evento->withoutOverlapping)->toBeTrue();
});

it('mapear-pendientes recorre más de un lote y encola cada rescate exactamente una vez', function (): void {
    Queue::fake();
    $ids = array_map(fn (int $i): string => rescate('mapeando', ['dominio' => "sitio-$i.cl", 'dominio_registrable' => "sitio-$i.cl"])->id, range(1, 501));

    Artisan::call('rescate:mapear-pendientes');

    $encolados = Queue::pushed(MapearRescate::class)->map(fn (MapearRescate $t): string => $t->rescateId)->all();
    sort($encolados);
    sort($ids);
    expect($encolados)->toBe($ids);
});

arch('el mapeo y las preguntas no usan la IA ni la red del origen')
    ->expect(['Hefesto\Rescate\Mapeo', 'Hefesto\Rescate\Preguntas', 'Hefesto\Rescate\Jobs\MapearRescate'])
    ->not->toUse(['Hefesto\Rescate\Ia', 'Hefesto\Rescate\Red', 'Hefesto\RedSegura', 'Illuminate\Support\Facades\Http', 'Illuminate\Http\Client', 'GuzzleHttp']);
```
`DatosDeMapeo::emitidos('../eventos-emitidos')` escribe en `build/eventos-emitidos`, el directorio que ya valida
`schemas/test/rescate-eventos-emitidos.test.mjs` (`datos_cotizacion_complementaria_requerida`).

**Verificación**
- Rojo: `bash $S/verificar.sh rescate-plan-mapeo 6 --rojo 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Mapeo/MapearRescateTest.php'`
- Verde: `bash $S/verificar.sh rescate-plan-mapeo 6 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Mapeo tests/Feature/ComandosTest.php'` → 0 fallidos, 0 incompletos, 0 omitidos.

## Tarea 7 — Plazos: suspensión a 7 días, purga de datos personales y reanudar

**Archivos**
- `src/Plazos/{TareaDePlazo,SuspenderPorInactividad,PurgaDeDatosPersonales}.php`
- `src/Consola/AplicarPlazos.php` (`rescate:plazos`; corre las tareas que recibe, en orden; en esta tarea solo
  `SuspenderPorInactividad`)
- `src/RescateServiceProvider.php`: el comando y su programación `hourly()->withoutOverlapping()`
- `src/Comandos/Despachador.php`: `Comando::Reanudar => $this->reanudar($rescate)` = `aplicar($rescate, 'reanudar')` y
  después `$rescate->datos_purgados = false`
- `tests/Feature/Plazos/SuspensionYPurgaTest.php`

**Contratos**
```php
abstract class TareaDePlazo   // Template Method
{
    public function __construct(protected MaquinaRescate $maquina) {}
    /** recorre candidatos(); por cada id: transacción → Despachador::consultaDelRescate($id)->first() → sigueVigente → aplicar → save.
     *  Un \Throwable de un rescate se registra como Log::error('rescate.plazo_fallido', ['tarea' => nombre(), 'rescate_id' => $id,
     *  'clase' => $e::class]) —nunca el mensaje— y se sigue con el próximo. @return int  rescates afectados */
    final public function correr(\Carbon\CarbonImmutable $ahora): int;
    abstract public function nombre(): string;
    /** @return iterable<string>  ids */
    abstract protected function candidatos(\Carbon\CarbonImmutable $ahora): iterable;
    abstract protected function sigueVigente(Rescate $r, \Carbon\CarbonImmutable $ahora): bool;
    abstract protected function aplicar(Rescate $r, \Carbon\CarbonImmutable $ahora): void;
}

final class PurgaDeDatosPersonales
{
    public function __construct(private AlmacenDeArtefactos $almacen, private Unidades $unidades, private Bitacora $bitacora, private RegistroDeEventos $registro, private Custodia $custodia) {}
    /** dentro de la transacción del llamador; 'suspension' | 'cancelacion'. @return bool  true si había algo personal */
    public function purgar(Rescate $r, string $motivo): bool;
}
```

**Reglas exactas**
- `SuspenderPorInactividad` (`nombre() = 'suspension'`): candidatos = estado ∈ `DefinicionDeLaMaquina::SUSPENDIBLES` ∪
  {`esperando_respuesta`} con `estado_desde ≤ ahora − plazos.suspension_dias`. `sigueVigente`: el estado sigue en esa
  lista; `max(estado_desde, último rescate_comandos.creado_en del rescate) ≤ ahora − 7 días`; en
  `esperando_respuesta`, `audiencia_pregunta = 'cliente'` y `etapa_pregunta ≠ 'preparando_vista_previa_gratis'` y **no todas** las abiertas que bloquean `etapa_pregunta` son
  `datos_inconsistentes` con `suspende_en > ahora`. Esas preguntas vencen solas (Tarea 8); suspender antes purgaría
  datos y borraría la clave por una pregunta que no espera al cliente;
  nunca `estadoActual()->esGratis()`. `aplicar`: `maquina->aplicar($r, 'suspender')` y después
  `PurgaDeDatosPersonales::purgar($r, 'suspension')`.
- `purgar`: primero borra el texto libre: `valor = null` en las `rescate_preguntas` del rescate con `tipo =
  'texto_corto'` y `valor` no nulo (§7.3 lo limita a «nombres visibles», pero es texto del cliente y puede traer datos
  personales); si fueron `n > 0`, `Bitacora::registrar($r, 'purga', 'respuesta_texto', n)`. Ese paso no cuenta
  para el `bool` ni entra al evento. Después `$archivos = almacen->purgarPii($r)`; `$unidades = unidades->reabrirConDatosPersonales($r)`; por cada
  `RescateInsumo` del rescate con `PlantillasCsv::conDatosPersonales($tipo)`: `almacen->borrar($r, $artefacto)` y
  borrar la fila (`$insumos++`). Si los tres son 0 → `false` sin tocar nada más (ni la clave). Si no (D3: gana la
  purga): `$clave = $custodia->borrar($r, $motivo === 'suspension' ? 'vencimiento' : 'cancelacion') !== null`;
  `datos_purgados = true`; si `$clave` o si se borró algún tipo de `PlantillasCsv::OBLIGATORIOS_ODOO` →
  `insumos_completos = false` (el cliente vuelve a entregar la clave o los CSV); `Bitacora::registrar($r,
  'purga', 'pii', $archivos)`; `RegistroDeEventos::registrar($r, TipoEvento::DatosPersonalesPurgados, ['motivo' =>
  $motivo, 'archivos' => $archivos, 'unidades_reabiertas' => $unidades, 'insumos_borrados' => $insumos], null)`.
  Nunca toca otro rescate ni `publico/`.

**Soporte — se agrega a `DatosDeMapeo`** (y `tests/Soporte/DatosDeMapeo.php` entra en la lista de archivos de esta tarea)
```php
    /** @param array<string, mixed> $atributos  un rescate con una credencial cifrada sintética (nunca una clave real) */
    public static function conClave(string $estado, int $dias, string $tipo = 'woo_rest', array $atributos = []): Rescate
    {
        return rescate($estado, array_merge([
            'estado_desde' => now()->subDays($dias), 'insumos_completos' => true, 'estado_previo' => 'plan_listo',
            'credencial_cifrada' => base64_encode(random_bytes(48)), 'credencial_tipo' => $tipo, 'credencial_kid' => 'x25519-prueba',
        ], $atributos));
    }

    /** Custodia configurada como en CustodiaTest.php:21-27, con llaves de prueba bajo build/. Devuelve el directorio a borrar. */
    public static function configurarCustodia(): string
    {
        $dir = dirname(__DIR__, 2).'/build/llaves-'.bin2hex(random_bytes(6));
        mkdir($dir.'/datos', 0700, true);
        file_put_contents($dir.'/privada.b64', base64_encode(sodium_crypto_box_secretkey(sodium_crypto_box_keypair())));
        config(['rescate.custodia' => ['kid' => 'x25519-prueba', 'llave_privada_ruta' => $dir.'/privada.b64', 'directorio_llaves' => $dir.'/datos']]);

        return $dir;
    }

    public static function limpiarCustodia(string $dir): void
    {
        (new \Illuminate\Filesystem\Filesystem)->deleteDirectory($dir);
    }
```

**Test (escribirlo primero) — `tests/Feature/Plazos/SuspensionYPurgaTest.php`**
```php
<?php

declare(strict_types=1);

use Carbon\CarbonImmutable;
use Hefesto\Rescate\Extraccion\AlmacenDeArtefactos;
use Hefesto\Rescate\Maquina\MaquinaRescate;
use Hefesto\Rescate\Modelos\Rescate;
use Hefesto\Rescate\Modelos\RescateComando;
use Hefesto\Rescate\Modelos\RescateEvento;
use Hefesto\Rescate\Modelos\RescateInsumo;
use Hefesto\Rescate\Modelos\RescateUnidad;
use Hefesto\Rescate\Modelos\RescatePregunta;
use Hefesto\Rescate\Plazos\SuspenderPorInactividad;
use Hefesto\Rescate\Plazos\TareaDePlazo;
use Hefesto\Rescate\Preguntas\PreguntaNueva;
use Hefesto\Rescate\Preguntas\Preguntas;
use Hefesto\Rescate\Tests\Soporte\DatosDeMapeo;
use Illuminate\Console\Scheduling\Schedule;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\Str;
use Monolog\Handler\TestHandler;

beforeEach(function (): void {
    Carbon::setTestNow('2026-12-03 10:00:00');
    Storage::fake('rescate-privado');
    config(['rescate.bitacora.clave' => str_repeat('b', 32)]);
    $this->custodia = DatosDeMapeo::configurarCustodia();
});
afterEach(function (): void {
    Carbon::setTestNow();
    DatosDeMapeo::limpiarCustodia($this->custodia);
});

it('a los 7 días sin comandos suspende y purga solo lo personal de ese rescate, con trazas', function (): void {
    $a = rescate('plan_listo', ['estado_desde' => now()->subDays(8), 'insumos_completos' => true]);
    $b = rescate('plan_listo', ['dominio' => 'otro.cl', 'dominio_registrable' => 'otro.cl', 'insumos_completos' => true]);
    DatosDeMapeo::unidad($a, 'woo:v3:customers:1', 'woo_rest', '[{"id":1,"email":"uno@demo.invalid"}]', pii: true);
    DatosDeMapeo::unidad($a, 'wp:pages:1', 'wp_rest', '[]');
    DatosDeMapeo::unidad($b, 'woo:v3:customers:1', 'woo_rest', '[{"id":1,"email":"dos@demo.invalid"}]', pii: true);

    expect(app(SuspenderPorInactividad::class)->correr(CarbonImmutable::now()))->toBe(1);

    $disco = Storage::disk('rescate-privado');
    $a->refresh();
    expect($a->only(['estado', 'estado_previo', 'datos_purgados']))->toBe(['estado' => 'suspendido', 'estado_previo' => 'plan_listo', 'datos_purgados' => true])
        ->and($disco->allFiles('rescates/'.$a->id.'/pii'))->toBe([])
        ->and($disco->allFiles('rescates/'.$a->id.'/publico'))->toHaveCount(1)
        ->and($disco->allFiles('rescates/'.$b->id.'/pii'))->toHaveCount(1)
        ->and(RescateUnidad::query()->where(['rescate_id' => $a->id, 'clave' => 'woo:v3:customers:1'])->value('estado'))->toBe('pendiente')
        ->and(RescateEvento::query()->where(['rescate_id' => $a->id, 'tipo' => 'datos_personales_purgados'])->sole()->datos)
        ->toBe(['motivo' => 'suspension', 'archivos' => 1, 'unidades_reabiertas' => 1, 'insumos_borrados' => 0])
        ->and(RescateEvento::query()->where(['rescate_id' => $a->id, 'tipo' => 'rescate_suspendido'])->count())->toBe(1)
        ->and(DB::table('rescate_bitacora_datos')->where(['rescate_id' => $a->id, 'accion' => 'purga', 'recurso' => 'pii', 'conteo' => 1])->count())->toBe(1)
        ->and($b->refresh()->estado)->toBe('plan_listo');
});

it('dos corridas tienen un solo efecto', function (): void {
    $r = rescate('plan_listo', ['estado_desde' => now()->subDays(8), 'insumos_completos' => true]);
    DatosDeMapeo::unidad($r, 'woo:v3:customers:1', 'woo_rest', '[]', pii: true);
    $tarea = app(SuspenderPorInactividad::class);

    expect($tarea->correr(CarbonImmutable::now()))->toBe(1)
        ->and($tarea->correr(CarbonImmutable::now()))->toBe(0)
        ->and(RescateEvento::query()->where('tipo', 'datos_personales_purgados')->count())->toBe(1)
        ->and(RescateEvento::query()->where('tipo', 'rescate_suspendido')->count())->toBe(1);
});

it('un comando reciente reinicia el reloj', function (): void {
    $r = rescate('plan_listo', ['estado_desde' => now()->subDays(10)]);
    RescateComando::query()->create([
        'idempotencia' => (string) Str::ulid(), 'rescate_id' => $r->id, 'comando' => 'observar_plan', 'sha256' => str_repeat('c', 64),
        'actor' => null, 'codigo_http' => 202, 'respuesta' => [], 'creado_en' => now()->subDays(2),
    ]);

    expect(app(SuspenderPorInactividad::class)->correr(CarbonImmutable::now()))->toBe(0)
        ->and($r->refresh()->estado)->toBe('plan_listo');
});

it('no suspende fuera de T2, ni la pregunta de César, ni el camino gratis', function (string $estado, array $atributos): void {
    $r = rescate($estado, array_merge(['estado_desde' => now()->subDays(30)], $atributos));

    expect(app(SuspenderPorInactividad::class)->correr(CarbonImmutable::now()))->toBe(0)
        ->and($r->refresh()->estado)->toBe($estado);
})->with([
    ['mapeando', []],
    ['diagnostico_listo', []],
    ['esperando_anticipo', []],
    ['vista_previa_gratis_lista', ['camino' => 'gratis']],
    ['esperando_respuesta', ['etapa_pregunta' => 'mapeando', 'audiencia_pregunta' => 'cesar']],
    ['esperando_respuesta', ['etapa_pregunta' => 'preparando_vista_previa_gratis', 'audiencia_pregunta' => 'cliente']],
    ['suspendido', ['estado_previo' => 'plan_listo']],
    ['cancelado', []],
]);

it('la pregunta del cliente sin respuesta suspende y la pregunta sigue abierta', function (): void {
    [$r, [$p]] = DatosDeMapeo::esperandoRespuesta(1);
    $r->forceFill(['estado_desde' => now()->subDays(8)])->save();
    Carbon::setTestNow(now()->addDays(8));

    expect(app(SuspenderPorInactividad::class)->correr(CarbonImmutable::now()))->toBe(1)
        ->and($r->refresh()->estado)->toBe('suspendido')
        ->and($p->fresh()->estado)->toBe('abierta');
});

it('sin nada personal no hay purga y reanudar vuelve al estado previo', function (): void {
    $r = rescate('esperando_dns', ['estado_desde' => now()->subDays(8), 'insumos_completos' => true]);
    DatosDeMapeo::unidad($r, 'wp:pages:1', 'wp_rest', '[]');
    app(SuspenderPorInactividad::class)->correr(CarbonImmutable::now());

    expect($r->refresh()->datos_purgados)->toBeFalse()
        ->and(RescateEvento::query()->where('tipo', 'datos_personales_purgados')->count())->toBe(0);
    comando(sobre('reanudar', $r->id))->assertStatus(202)->assertJsonPath('estado', 'esperando_dns');
});

it('D3: con purga se borra también la clave; reanudar la pide de nuevo y no queda nada con que re-extraer', function (): void {
    $r = DatosDeMapeo::conClave('plan_listo', 8);
    DatosDeMapeo::unidad($r, 'woo:v3:customers:1', 'woo_rest', '[{"id":1,"email":"uno@demo.invalid"}]', pii: true);
    app(SuspenderPorInactividad::class)->correr(CarbonImmutable::now());

    $r->refresh();
    expect($r->credencial_cifrada)->toBeNull()
        ->and($r->credencial_borrada['motivo'])->toBe('vencimiento')
        ->and($r->insumos_completos)->toBeFalse()
        ->and(RescateEvento::query()->where(['rescate_id' => $r->id, 'tipo' => 'credencial_borrada'])->count())->toBe(1);
    comando(sobre('reanudar', $r->id))->assertStatus(202)->assertJsonPath('estado', 'esperando_credencial');
    expect($r->refresh()->datos_purgados)->toBeFalse();
});

it('sin clave que borrar (WordPress con hashes), reanudar vuelve a extraer lo público y limpia la marca', function (): void {
    $r = rescate('plan_listo', ['estado_desde' => now()->subDays(8), 'insumos_completos' => true]);
    RescateInsumo::query()->create([
        'id' => (string) Str::ulid(), 'rescate_id' => $r->id, 'tipo' => 'hashes_wp', 'sha256' => str_repeat('d', 64), 'bytes' => 10, 'filas' => 1,
        'artefacto' => AlmacenDeArtefactos::desdeConfig()->guardar($r, 'insumo-hashes_wp.csv', "ID,user_email,user_pass\n1,uno@demo.invalid,x\n", true), 'recibido_en' => now(),
    ]);
    app(SuspenderPorInactividad::class)->correr(CarbonImmutable::now());

    expect(RescateInsumo::query()->where('rescate_id', $r->id)->count())->toBe(0)
        ->and($r->refresh()->insumos_completos)->toBeTrue();
    comando(sobre('reanudar', $r->id))->assertStatus(202)->assertJsonPath('estado', 'extrayendo');
    expect($r->refresh()->datos_purgados)->toBeFalse();
});

it('Odoo Standard: purgar los CSV personales pide subirlos de nuevo, y los de catálogo quedan', function (): void {
    $r = rescate('plan_listo', ['estado_desde' => now()->subDays(8), 'insumos_completos' => true]);
    $almacen = AlmacenDeArtefactos::desdeConfig();
    foreach (['odoo_res_partner' => true, 'odoo_product_template' => false] as $tipo => $pii) {
        RescateInsumo::query()->create([
            'id' => (string) Str::ulid(), 'rescate_id' => $r->id, 'tipo' => $tipo, 'sha256' => str_repeat('d', 64), 'bytes' => 10, 'filas' => 1,
            'artefacto' => $almacen->guardar($r, 'insumo-'.$tipo.'.csv', "id,name\n1,Cliente Uno\n", $pii), 'recibido_en' => now(),
        ]);
    }
    app(SuspenderPorInactividad::class)->correr(CarbonImmutable::now());

    expect(RescateInsumo::query()->where('rescate_id', $r->id)->pluck('tipo')->all())->toBe(['odoo_product_template'])
        ->and($r->refresh()->insumos_completos)->toBeFalse()
        ->and(RescateEvento::query()->where('tipo', 'datos_personales_purgados')->sole()->datos['insumos_borrados'])->toBe(1);
    comando(sobre('reanudar', $r->id))->assertStatus(202)->assertJsonPath('estado', 'esperando_credencial');
});

it('una inconsistencia con plazo más largo que T2 no suspende antes de vencer; con una huérfana abierta, sí', function (bool $conHuerfana, int $esperados): void {
    config(['rescate.mapeo.plazo_inconsistentes_dias' => 10]);
    $r = rescate('mapeando', ['insumos_completos' => true]);
    $preguntas = app(Preguntas::class);
    $nuevas = [new PreguntaNueva('datos_inconsistentes', 'referencia_rota:pedido', ['subtipo' => 'referencia_rota', 'entidad' => 'pedido', 'total' => 1, 'ejemplos' => 'woo_ped_91=customer_id', 'fecha_comparable' => false])];
    if ($conHuerfana) {
        $nuevas[] = DatosDeMapeo::huerfana('https://ejemplo.cl/promo');
    }
    DB::transaction(fn () => $preguntas->detenerSiHayAbiertas($r, $preguntas->crear($r, $nuevas)));
    Carbon::setTestNow('2026-12-11 10:00:00');

    expect(app(SuspenderPorInactividad::class)->correr(CarbonImmutable::now()))->toBe($esperados)
        ->and($r->refresh()->estado)->toBe($esperados === 1 ? 'suspendido' : 'esperando_respuesta')
        ->and(RescatePregunta::query()->where('codigo', 'datos_inconsistentes')->value('estado'))->toBe('abierta');
})->with([
    'solo la inconsistencia' => [false, 0],
    'con una huérfana' => [true, 1],
]);

it('la purga borra el texto libre de las respuestas texto_corto y deja las demás', function (): void {
    $r = rescate('plan_listo', ['estado_desde' => now()->subDays(8), 'insumos_completos' => true]);
    $respondida = ['estado' => 'respondida', 'respondido_por' => 'usr_7f3a', 'respondida_via' => 'portal', 'respondida_en' => now()];
    $texto = DatosDeMapeo::preguntaDirecta($r, [...$respondida, 'tipo' => 'texto_corto', 'opciones' => [], 'agrupable' => false, 'valor' => 'Sucursal Centro']);
    $opcion = DatosDeMapeo::preguntaDirecta($r, [...$respondida, 'valor' => 'responder_410']);

    expect(app(SuspenderPorInactividad::class)->correr(CarbonImmutable::now()))->toBe(1)
        ->and($texto->fresh()->valor)->toBeNull()
        ->and($opcion->fresh()->valor)->toBe('responder_410')
        ->and(DB::table('rescate_bitacora_datos')->where(['rescate_id' => $r->id, 'accion' => 'purga', 'recurso' => 'respuesta_texto', 'conteo' => 1])->count())->toBe(1);
});

it('un fallo en un rescate no detiene a los demás ni deja datos personales en el log', function (): void {
    $handler = new TestHandler;
    Log::getLogger()->pushHandler($handler);
    $uno = rescate('plan_listo');
    $dos = rescate('plan_listo', ['dominio' => 'otro.cl', 'dominio_registrable' => 'otro.cl']);
    $tarea = new class(app(MaquinaRescate::class), $uno->id) extends TareaDePlazo
    {
        public array $aplicados = [];

        public function __construct(MaquinaRescate $m, private string $falla) { parent::__construct($m); }

        public function nombre(): string { return 'prueba'; }

        protected function candidatos(CarbonImmutable $ahora): iterable { return Rescate::query()->orderBy('id')->pluck('id'); }

        protected function sigueVigente(Rescate $r, CarbonImmutable $ahora): bool { return true; }

        protected function aplicar(Rescate $r, CarbonImmutable $ahora): void
        {
            if ($r->id === $this->falla) {
                throw new RuntimeException('uno@demo.invalid 11.111.111-1');
            }
            $this->aplicados[] = $r->id;
        }
    };

    expect($tarea->correr(CarbonImmutable::now()))->toBe(1)
        ->and($tarea->aplicados)->toBe([$dos->id])
        ->and(json_encode($handler->getRecords()))->not->toContain('demo.invalid')->not->toContain('11.111.111-1')
        ->and(collect($handler->getRecords())->firstWhere('message', 'rescate.plazo_fallido')['context'])
        ->toBe(['tarea' => 'prueba', 'rescate_id' => $uno->id, 'clase' => RuntimeException::class]);
});

it('rescate:plazos está programado cada hora sin solaparse', function (): void {
    $evento = collect(app(Schedule::class)->events())->first(fn ($e): bool => str_contains((string) $e->command, 'rescate:plazos'));

    expect($evento)->not->toBeNull()
        ->and($evento->expression)->toBe('0 * * * *')
        ->and($evento->withoutOverlapping)->toBeTrue();
});

arch('los plazos no usan la IA ni la red del origen')
    ->expect('Hefesto\Rescate\Plazos')
    ->not->toUse(['Hefesto\Rescate\Ia', 'Hefesto\Rescate\Red', 'Hefesto\RedSegura', 'Illuminate\Support\Facades\Http', 'Illuminate\Http\Client', 'GuzzleHttp']);
```

**Verificación**
- Rojo: `bash $S/verificar.sh rescate-plan-mapeo 7 --rojo 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Plazos/SuspensionYPurgaTest.php'`
- Verde: `bash $S/verificar.sh rescate-plan-mapeo 7 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Plazos tests/Feature/MaquinaTest.php tests/Feature/ComandosTest.php'` → 0 fallidos, 0 incompletos, 0 omitidos.

## Tarea 8 — Borrado de claves a 30 días, cancelación a 90, vencimiento de la cotización a 30 y de `datos_inconsistentes` a 7

**Archivos**
- `src/Plazos/{BorradoDeClaves,CancelarPorAbandono,VencerCotizacion,VencerPreguntasInconsistentes}.php`
- `src/Comandos/Cancelacion.php`: `final class Cancelacion { public function cancelar(Rescate $r): void }` con el cuerpo
  de `Despachador::cancelar` (`:387-411`) sin cambiarlo, más `PurgaDeDatosPersonales::purgar($r, 'cancelacion')` **antes**
  de aplicar `cancelar_rescate`. `Despachador::cancelar` pasa a llamar a `Cancelacion::cancelar`.
- `src/Consola/AplicarPlazos.php`: orden final `VencerCotizacion`, `VencerPreguntasInconsistentes`,
  `SuspenderPorInactividad`, `BorradoDeClaves`, `CancelarPorAbandono` (vencer las preguntas antes de suspender: una
  inconsistencia vencida no debe suspender el rescate si era lo único que faltaba)
- `tests/Feature/Plazos/ClavesCancelacionYCotizacionTest.php`

**Reglas exactas**
- `BorradoDeClaves` (`nombre() = 'borrado_de_claves'`): candidatos = `credencial_cifrada` no nula y (estado
  `suspendido` con `estado_desde ≤ ahora − plazos.borrado_clave_dias`, o estado ∈ {`en_produccion`, `estable`,
  `cancelado`}). `aplicar`: en `suspendido` → `Custodia::borrar($r, 'vencimiento')` y, si `credencial_tipo` ∈
  {`woo_rest`, `odoo_api_key`}, `insumos_completos = false` (el tercer tipo real, `wp_app_password`
  de `ReglasDeDatos.php:166`, la conserva: el test lo cubre); en los otros tres → `Custodia::borrar($r, $estado ===
  'cancelado' ? 'cancelacion' : 'corte')` y `Log::critical('rescate.clave_fuera_de_plazo', ['rescate_id' => $r->id,
  'estado' => $r->estado])`.
- `CancelarPorAbandono` (`nombre() = 'cancelacion'`) [DA]: estado `suspendido` con `estado_desde ≤ ahora −
  plazos.cancelacion_dias` → `Cancelacion::cancelar($r)`. (La spec dice «cancelación a 90 días» sin decir desde
  cuándo; este plan cuenta desde la suspensión, la lectura más conservadora con los datos del cliente porque la purga
  ya ocurrió a los 7.)
- `VencerCotizacion` (`nombre() = 'cotizacion'`): estado `esperando_anticipo` con `estado_desde ≤ ahora −
  plazos.cotizacion_dias` → `aplicar($r, 'vencer_cotizacion', new Detalle(datosEvento: ['estado_previo' =>
  'diagnostico_listo']))`: vuelve a `estado_previo` y emite `cotizacion_vencida`; nunca un estado `vencido`.
- `VencerPreguntasInconsistentes` (`nombre() = 'preguntas_inconsistentes'`) [DA: el plazo,
  `rescate.mapeo.plazo_inconsistentes_dias` con 7 por omisión, decisión de César del 3-dic]: rescates en `esperando_respuesta` con alguna `datos_inconsistentes` abierta y `suspende_en ≤ ahora`.
  `aplicar`: `Preguntas::responder($r, <ids de esas preguntas vencidas>, 'pedir_revision_hefesto', 'motor', 'plazo')`,
  una llamada por pregunta (no son agrupables entre sí si sus opciones difieren). **Siempre** `pedir_revision_hefesto`,
  aunque la pregunta ofrezca otra opción. Nunca toca una `destino_de_url_huerfana`.

Usa `DatosDeMapeo::conClave`, `configurarCustodia` y `limpiarCustodia` de la Tarea 7.

**Test (escribirlo primero) — `tests/Feature/Plazos/ClavesCancelacionYCotizacionTest.php`**
```php
<?php

declare(strict_types=1);

use Carbon\CarbonImmutable;
use Hefesto\Rescate\Estado;
use Hefesto\Rescate\Modelos\RescateEvento;
use Hefesto\Rescate\Modelos\RescatePregunta;
use Hefesto\Rescate\Plazos\BorradoDeClaves;
use Hefesto\Rescate\Plazos\CancelarPorAbandono;
use Hefesto\Rescate\Plazos\VencerCotizacion;
use Hefesto\Rescate\Plazos\VencerPreguntasInconsistentes;
use Hefesto\Rescate\Preguntas\PreguntaNueva;
use Hefesto\Rescate\Preguntas\Preguntas;
use Hefesto\Rescate\Tests\Soporte\DatosDeMapeo;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Storage;

beforeEach(function (): void {
    Carbon::setTestNow('2026-12-03 10:00:00');
    Storage::fake('rescate-privado');
    config(['rescate.bitacora.clave' => str_repeat('b', 32)]);
    $this->custodia = DatosDeMapeo::configurarCustodia();
});
afterEach(function (): void {
    Carbon::setTestNow();
    DatosDeMapeo::limpiarCustodia($this->custodia);
});

it('a los 30 días en suspendido se borra la clave con constancia de vencimiento y reanudar la pide de nuevo', function (string $tipo, bool $pideInsumos): void {
    $r = DatosDeMapeo::conClave('suspendido', 31, $tipo);
    $cifrado = $r->credencial_cifrada;

    expect(app(BorradoDeClaves::class)->correr(CarbonImmutable::now()))->toBe(1);
    $r->refresh();
    expect($r->credencial_cifrada)->toBeNull()
        ->and($r->credencial_borrada)->toBe(['sha256_del_cifrado' => hash('sha256', $cifrado), 'borrada_en' => '2026-12-03T10:00:00Z', 'motivo' => 'vencimiento'])
        ->and($r->insumos_completos)->toBe(! $pideInsumos)
        ->and(app(BorradoDeClaves::class)->correr(CarbonImmutable::now()))->toBe(0)
        ->and(RescateEvento::query()->where('tipo', 'credencial_borrada')->count())->toBe(1);
    if ($pideInsumos) {
        comando(sobre('reanudar', $r->id))->assertStatus(202)->assertJsonPath('estado', 'esperando_credencial');
    } else {
        comando(sobre('reanudar', $r->id))->assertStatus(202)->assertJsonPath('estado', 'plan_listo');
    }
})->with([
    ['woo_rest', true],
    ['odoo_api_key', true],
    ['wp_app_password', false],
]);

it('a los 29 días la clave sigue', function (): void {
    $r = DatosDeMapeo::conClave('suspendido', 29);

    expect(app(BorradoDeClaves::class)->correr(CarbonImmutable::now()))->toBe(0)
        ->and($r->refresh()->credencial_cifrada)->not->toBeNull();
});

it('una clave que sobrevivió al corte o a la cancelación se borra y se avisa sin datos', function (string $estado, string $motivo): void {
    Log::spy();
    $r = DatosDeMapeo::conClave($estado, 0);

    app(BorradoDeClaves::class)->correr(CarbonImmutable::now());
    expect($r->refresh()->credencial_borrada['motivo'])->toBe($motivo);
    Log::shouldHaveReceived('critical')->with('rescate.clave_fuera_de_plazo', ['rescate_id' => $r->id, 'estado' => $estado])->once();
})->with([
    ['en_produccion', 'corte'],
    ['estable', 'corte'],
    ['cancelado', 'cancelacion'],
]);

it('a los 90 días en suspendido se cancela: purga, borra la clave y el rescate queda cancelado', function (): void {
    $r = DatosDeMapeo::conClave('suspendido', 91);
    DatosDeMapeo::unidad($r, 'woo:v3:customers:1', 'woo_rest', '[{"id":1,"email":"uno@demo.invalid"}]', pii: true);

    expect(app(CancelarPorAbandono::class)->correr(CarbonImmutable::now()))->toBe(1);
    $r->refresh();
    expect($r->estado)->toBe('cancelado')
        ->and($r->credencial_borrada['motivo'])->toBe('cancelacion')
        ->and(Storage::disk('rescate-privado')->allFiles('rescates/'.$r->id.'/pii'))->toBe([])
        ->and(RescateEvento::query()->where('tipo', 'datos_personales_purgados')->sole()->datos['motivo'])->toBe('cancelacion')
        ->and(app(CancelarPorAbandono::class)->correr(CarbonImmutable::now()))->toBe(0);
});

it('a los 89 días no se cancela', function (): void {
    $r = DatosDeMapeo::conClave('suspendido', 89);

    expect(app(CancelarPorAbandono::class)->correr(CarbonImmutable::now()))->toBe(0)->and($r->refresh()->estado)->toBe('suspendido');
});

it('cancelar_rescate del portal ahora también purga', function (): void {
    $r = rescate('plan_listo', ['insumos_completos' => true]);
    DatosDeMapeo::unidad($r, 'woo:v3:customers:1', 'woo_rest', '[]', pii: true);

    comando(sobre('cancelar_rescate', $r->id))->assertStatus(202)->assertJsonPath('estado', 'cancelado');
    expect(Storage::disk('rescate-privado')->allFiles('rescates/'.$r->id.'/pii'))->toBe([])
        ->and(RescateEvento::query()->where('tipo', 'datos_personales_purgados')->sole()->datos['motivo'])->toBe('cancelacion');
});

it('la cotización vence a los 30 días y vuelve a diagnostico_listo; el evento queda para validar contra el schema', function (): void {
    $r = rescate('esperando_anticipo', ['estado_desde' => now()->subDays(31)]);
    $joven = rescate('esperando_anticipo', ['dominio' => 'otro.cl', 'dominio_registrable' => 'otro.cl', 'estado_desde' => now()->subDays(29)]);

    expect(app(VencerCotizacion::class)->correr(CarbonImmutable::now()))->toBe(1)
        ->and(app(VencerCotizacion::class)->correr(CarbonImmutable::now()))->toBe(0)
        ->and($r->refresh()->estado)->toBe('diagnostico_listo')
        ->and($joven->refresh()->estado)->toBe('esperando_anticipo');
    $e = RescateEvento::query()->where('tipo', 'cotizacion_vencida')->sole();
    expect($e->datos)->toBe(['estado_previo' => 'diagnostico_listo']);
    file_put_contents(DatosDeMapeo::emitidos('../eventos-emitidos').'/'.$e->tipo.'-'.$e->cursor.'.json', json_encode($e->paraElPortal(), JSON_THROW_ON_ERROR | JSON_UNESCAPED_SLASHES));
});

it('§16.1: el enum Estado no tiene vencido', function (): void {
    expect(Estado::tryFrom('vencido'))->toBeNull()
        ->and(array_map(fn (Estado $e): string => $e->value, Estado::cases()))->not->toContain('vencido');
});

it('con el valor por omisión, datos_inconsistentes vence a los 7 días corridos y pasa siempre a pedir_revision_hefesto; la huérfana no se toca', function (): void {
    $r = rescate('mapeando', ['insumos_completos' => true]);
    $preguntas = app(Preguntas::class);
    DB::transaction(function () use ($r, $preguntas): void {
        $nuevas = $preguntas->crear($r, [
            new PreguntaNueva('datos_inconsistentes', 'valor_contradictorio:cliente', ['subtipo' => 'valor_contradictorio', 'entidad' => 'cliente', 'total' => 2, 'ejemplos' => 'woo_cli_1=email,woo_cli_2=email', 'fecha_comparable' => true]),
            DatosDeMapeo::huerfana('https://ejemplo.cl/promo'),
        ]);
        $preguntas->detenerSiHayAbiertas($r, $nuevas);
    });
    $tarea = app(VencerPreguntasInconsistentes::class);

    Carbon::setTestNow('2026-12-10 09:59:59');
    expect($tarea->correr(CarbonImmutable::now()))->toBe(0);

    Carbon::setTestNow('2026-12-10 10:00:00');
    expect($tarea->correr(CarbonImmutable::now()))->toBe(1)
        ->and($tarea->correr(CarbonImmutable::now()))->toBe(0);

    $inconsistente = RescatePregunta::query()->where('codigo', 'datos_inconsistentes')->sole();
    expect($inconsistente->only(['estado', 'valor', 'respondido_por', 'respondida_via']))
        ->toBe(['estado' => 'respondida', 'valor' => 'pedir_revision_hefesto', 'respondido_por' => 'motor', 'respondida_via' => 'plazo'])
        ->and(RescatePregunta::query()->where('codigo', 'destino_de_url_huerfana')->value('estado'))->toBe('abierta')
        ->and($r->refresh()->estado)->toBe('esperando_respuesta');
});

it('con el plazo configurado en 3 días vence al tercer día exacto', function (): void {
    config(['rescate.mapeo.plazo_inconsistentes_dias' => 3]);
    $r = rescate('mapeando', ['insumos_completos' => true]);
    $preguntas = app(Preguntas::class);
    DB::transaction(fn () => $preguntas->detenerSiHayAbiertas($r, $preguntas->crear($r, [
        new PreguntaNueva('datos_inconsistentes', 'valor_contradictorio:producto', ['subtipo' => 'valor_contradictorio', 'entidad' => 'producto', 'total' => 2, 'ejemplos' => 'woo_prod_7=sku,woo_prod_8=sku', 'fecha_comparable' => false]),
    ])));
    $tarea = app(VencerPreguntasInconsistentes::class);

    expect(RescatePregunta::query()->sole()->suspende_en->toIso8601ZuluString())->toBe('2026-12-06T10:00:00Z');
    Carbon::setTestNow('2026-12-06 09:59:59');
    expect($tarea->correr(CarbonImmutable::now()))->toBe(0);
    Carbon::setTestNow('2026-12-06 10:00:00');
    expect($tarea->correr(CarbonImmutable::now()))->toBe(1)
        ->and(RescatePregunta::query()->sole()->valor)->toBe('pedir_revision_hefesto');
});

it('si la inconsistencia era lo único abierto, al vencer el rescate vuelve a mapeando', function (): void {
    $r = rescate('mapeando', ['insumos_completos' => true]);
    $preguntas = app(Preguntas::class);
    DB::transaction(fn () => $preguntas->detenerSiHayAbiertas($r, $preguntas->crear($r, [
        new PreguntaNueva('datos_inconsistentes', 'referencia_rota:pedido', ['subtipo' => 'referencia_rota', 'entidad' => 'pedido', 'total' => 1, 'ejemplos' => 'woo_ped_91=customer_id', 'fecha_comparable' => false]),
    ])));
    Carbon::setTestNow('2026-12-10 10:00:00');

    app(VencerPreguntasInconsistentes::class)->correr(CarbonImmutable::now());
    expect($r->refresh()->estado)->toBe('mapeando');
});

it('el plazo solo puede elegir pedir_revision_hefesto', function (): void {
    [$r, [$p]] = DatosDeMapeo::esperandoRespuesta(1);

    app(Preguntas::class)->responder($r, [$p->id], 'responder_410', 'motor', 'plazo');
})->throws(LogicException::class, 'plazo_solo_revision');
```

**Verificación**
- Rojo: `bash $S/verificar.sh rescate-plan-mapeo 8 --rojo 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Plazos/ClavesCancelacionYCotizacionTest.php'`
- Verde: `bash $S/verificar.sh rescate-plan-mapeo 8 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Plazos tests/Feature/CustodiaTest.php tests/Feature/ComandosTest.php'` → 0 fallidos, 0 incompletos, 0 omitidos.

## Tarea 9 — Frontera SSRF: la URL guardada se vuelve a validar y por http no viaja nada secreto

Ver «Frontera SSRF». El mapeo no sale a la red; esta tarea lo prueba y cierra el único reuso del valor guardado que
hace 4B (`FuenteRastreo`). Prueba además el ajuste 4 de 4A (`ExtractorRastreo` al reanudar): si esos casos dan rojo
porque 4A no lo aplicó, **no toques `ExtractorRastreo`**: escribe `bloqueo.md` con la salida y PARA.

**Archivos**
- `src/Mapeo/LecturaDelPlan.php` (tercer parámetro del constructor), `src/Mapeo/ArmadorDelPlan.php` (reglas 1 y 2),
  `src/Mapeo/Fuentes/FuenteRastreo.php`
- `tests/Feature/Mapeo/FronteraSsrfTest.php`

**Contratos y reglas exactas**
- `LecturaDelPlan::__construct(public readonly Rescate $rescate, public readonly TipoPlataforma $plataforma, public
  readonly string $esquema = 'http')`. `ArmadorDelPlan::armar` (regla 1) lo pasa como `'https'` solo si
  `$d->diagnostico['origen_https'] === true`; en cualquier otro caso, incluido el campo ausente, `'http'` (la misma
  regla de 4A, plan 4A `:1035-1036`).
- `FuenteRastreo::leer`: antes de usar `parametros['url']`, `$url = UrlDeRastreo::normalizar((string)
  ($unidad->parametros['url'] ?? ''), $lectura->esquema.'://'.$lectura->rescate->dominio.'/', $lectura->rescate,
  $lectura->esquema)`. Si da `null` → `throw new \DomainException('url_no_permitida')`. La fila y sus formularios se
  arman con la URL **normalizada**, nunca con el valor guardado.
- `ArmadorDelPlan::armar`, regla 2: el `\DomainException` de una fuente deja `codigo_motivo = 'url_no_permitida'` si
  ese es su mensaje y `artefacto_invalido` en cualquier otro caso (el texto de otras excepciones sigue sin guardarse).
- Ninguna clase de 4B llama a `ClienteDeOrigen`, `ClienteHttpSeguro` ni a un cliente HTTP (los `arch` de las
  Tareas 5, 6 y 7 siguen en verde). `UrlDeRastreo` es una función pura de 4A: no resuelve DNS ni abre conexiones.

**Red falsa — en el `beforeEach` de `FronteraSsrfTest.php`, no en `DatosDeMapeo`.** Una clase de `tests/Soporte`
(namespace `Hefesto\Rescate\Tests\Soporte`, `composer.json:37`) que haga `new ClienteHttpSeguro` rompe el
`toOnlyBeUsedIn([ClienteDeOrigen, RedServiceProvider])` de `SalidaUnicaRescateTest.php:22-25`. El archivo de test
no es una clase, y así lo arma hoy `tests/Feature/Red/PuertaDeRedSeguraTest.php:24-29`. `ResolvedorFalso` y
`TransporteFalso` los carga el autoload de `tests/Pest.php:16-23`. Solo `ejemplo.cl` resuelve.

**Test (escribirlo primero) — `tests/Feature/Mapeo/FronteraSsrfTest.php`**
```php
<?php

declare(strict_types=1);

use Hefesto\RedSegura\ClienteHttpSeguro;
use Hefesto\RedSegura\PeticionDeRed;
use Hefesto\RedSegura\PeticionRechazada;
use Hefesto\RedSegura\Tests\Soporte\ResolvedorFalso;
use Hefesto\RedSegura\Tests\Soporte\TransporteFalso;
use Hefesto\Rescate\Extraccion\ContextoDeExtraccion;
use Hefesto\Rescate\Extraccion\ExtractorRastreo;
use Hefesto\Rescate\Extraccion\UnidadNueva;
use Hefesto\Rescate\Extraccion\Unidades;
use Hefesto\Rescate\Jobs\MapearRescate;
use Hefesto\Rescate\Mapeo\ArmadorDelPlan;
use Hefesto\Rescate\Mapeo\FilaDelPlan;
use Hefesto\Rescate\Mapeo\Url;
use Hefesto\Rescate\Modelos\RescateDiagnostico;
use Hefesto\Rescate\Modelos\RescateUnidad;
use Hefesto\Rescate\Red\ClienteDeOrigen;
use Hefesto\Rescate\Red\EtapaDeRed;
use Hefesto\Rescate\Red\PresupuestoDeRescate;
use Hefesto\Rescate\Tests\Soporte\ContadorEnMemoria;
use Hefesto\Rescate\Tests\Soporte\DatosDeMapeo;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Storage;

const URLS_MANIPULADAS = [
    'otro host' => ['https://otro.example/x'],
    'metadatos de la nube' => ['https://169.254.169.254/latest/meta-data/'],
    'loopback' => ['https://127.0.0.1/'],
    'http con origen_https true' => ['http://ejemplo.cl/nosotros/'],
    'usuario y clave' => ['https://usuario:clave@ejemplo.cl/'],
];
const HTML_SIMPLE = '<html><head><title>X</title></head><body><p>Hola</p></body></html>';

beforeEach(function (): void {
    Carbon::setTestNow('2026-12-03 10:00:00');
    Storage::fake('rescate-privado');
    config(['rescate.bitacora.clave' => str_repeat('b', 32)]);
    $this->red = new TransporteFalso;
    app()->instance(ClienteHttpSeguro::class, new ClienteHttpSeguro(new ResolvedorFalso(['ejemplo.cl' => [['93.184.216.34']]]), $this->red));
    app()->instance(PresupuestoDeRescate::class, new PresupuestoDeRescate(new ContadorEnMemoria));
});
afterEach(fn () => Carbon::setTestNow());

it('FuenteRastreo vuelve a validar la URL guardada: una manipulada no entra al plan ni toca la red', function (string $url): void {
    $r = rescate('mapeando', ['insumos_completos' => true]);
    DatosDeMapeo::diagnostico($r, 'estatico');
    DatosDeMapeo::unidad($r, 'rastreo:url:'.sha1('https://ejemplo.cl/'), 'rastreo', HTML_SIMPLE, parametros: ['url' => 'https://ejemplo.cl/'], extension: 'html');
    DatosDeMapeo::unidad($r, 'rastreo:url:manipulada', 'rastreo', HTML_SIMPLE, parametros: ['url' => $url], extension: 'html');

    $filas = app(ArmadorDelPlan::class)->armar($r)->filas;
    $portal = json_encode(array_map(fn (FilaDelPlan $f): array => $f->paraElPortal(), $filas), JSON_THROW_ON_ERROR | JSON_UNESCAPED_SLASHES);

    expect(array_map(fn (FilaDelPlan $f): string => $f->recursoId.'|'.$f->estado.'|'.$f->codigoMotivo, $filas))->toBe([
        'pag_'.sha1((string) Url::clave('https://ejemplo.cl/')).'|automatico|conserva_ruta',
        'art_'.sha1('rastreo:url:manipulada').'|necesita_persona|url_no_permitida',
    ])
        ->and($portal)->not->toContain($url)
        ->and($this->red->solicitudes)->toBe([]);
})->with(URLS_MANIPULADAS);

it('un sitio solo http (origen_https false) conserva sus URLs http y rechaza las https guardadas', function (): void {
    $r = rescate('mapeando', ['insumos_completos' => true]);
    DatosDeMapeo::diagnostico($r, 'estatico');
    $d = RescateDiagnostico::query()->where('rescate_id', $r->id)->sole();
    $d->diagnostico = ['plataforma' => ['tipo' => 'estatico'], 'origen_https' => false, 'gaps' => []];
    $d->save();
    DatosDeMapeo::unidad($r, 'rastreo:url:a', 'rastreo', HTML_SIMPLE, parametros: ['url' => 'http://ejemplo.cl/'], extension: 'html');
    DatosDeMapeo::unidad($r, 'rastreo:url:b', 'rastreo', HTML_SIMPLE, parametros: ['url' => 'https://ejemplo.cl/otra'], extension: 'html');

    $filas = app(ArmadorDelPlan::class)->armar($r)->filas;

    expect(array_map(fn (FilaDelPlan $f): string => $f->recursoId.'|'.$f->codigoMotivo, $filas))->toBe([
        'pag_'.sha1((string) Url::clave('http://ejemplo.cl/')).'|conserva_ruta',
        'art_'.sha1('rastreo:url:b').'|url_no_permitida',
    ])->and($this->red->solicitudes)->toBe([]);
});

it('al reanudar, ExtractorRastreo vuelve a validar la URL guardada y no llega al transporte (ajuste 4 de 4A)', function (string $url): void {
    $r = rescate('extrayendo', ['insumos_completos' => true]);
    app(Unidades::class)->sembrar($r, 'extraccion', [
        new UnidadNueva('rastreo:url:'.sha1('https://ejemplo.cl/'), 'rastreo', ['url' => 'https://ejemplo.cl/']),
        new UnidadNueva('rastreo:url:manipulada', 'rastreo', ['url' => $url]),
    ]);
    $contexto = new ContextoDeExtraccion($r, 'estatico', 'https', null);
    $unidad = fn (string $clave): RescateUnidad => RescateUnidad::query()->where(['rescate_id' => $r->id, 'etapa' => 'extraccion', 'clave' => $clave])->sole();

    app(ExtractorRastreo::class)->ejecutar($contexto, $unidad('rastreo:url:manipulada'));
    expect($this->red->solicitudes)->toBe([])
        ->and($unidad('rastreo:url:manipulada')->estado)->toBe('omitida');

    // control: la misma puerta sí deja pasar la URL legítima, así que el cero de arriba no es un transporte desconectado
    app(ExtractorRastreo::class)->ejecutar($contexto, $unidad('rastreo:url:'.sha1('https://ejemplo.cl/')));
    expect($this->red->solicitudes)->toHaveCount(1)
        ->and($this->red->solicitudes[0]->url->host)->toBe('ejemplo.cl');
})->with(URLS_MANIPULADAS);

it('por http nunca viaja una credencial ni una cookie', function (): void {
    $r = rescate('extrayendo', ['insumos_completos' => true]);
    $this->red->responder('http://ejemplo.cl/', TransporteFalso::html('<html><body><a href="/b">b</a></body></html>', 200, ['set-cookie' => ['sesion=abc123; Path=/']]));
    app(Unidades::class)->sembrar($r, 'extraccion', [
        new UnidadNueva('rastreo:url:'.sha1('http://ejemplo.cl/'), 'rastreo', ['url' => 'http://ejemplo.cl/']),
        new UnidadNueva('rastreo:url:'.sha1('http://ejemplo.cl/b'), 'rastreo', ['url' => 'http://ejemplo.cl/b']),
    ]);
    $contexto = new ContextoDeExtraccion($r, 'estatico', 'http', 'woo_rest');
    foreach (['http://ejemplo.cl/', 'http://ejemplo.cl/b'] as $url) {
        app(ExtractorRastreo::class)->ejecutar($contexto, RescateUnidad::query()->where(['rescate_id' => $r->id, 'clave' => 'rastreo:url:'.sha1($url)])->sole());
    }
    $conClave = PeticionDeRed::get('http://ejemplo.cl/wp-json/wc/v3/products?per_page=1')
        ->conAutorizacionBasica('ejemplo.cl', 'ck_'.bin2hex(random_bytes(8)), 'cs_'.bin2hex(random_bytes(8)));

    expect(fn () => app(ClienteDeOrigen::class)->obtener($r, EtapaDeRed::Extraccion, $conClave))->toThrow(PeticionRechazada::class)
        ->and($this->red->solicitudes)->toHaveCount(2);
    foreach (array_keys($this->red->solicitudes) as $i) {
        expect(preg_grep('/^(authorization|proxy-authorization|cookie)\s*:/i', $this->red->cabecerasDe($i)))->toBe([]);
    }
});

it('el mapeo entero de una tienda no hace ninguna solicitud de red', function (): void {
    $r = DatosDeMapeo::tienda();

    MapearRescate::dispatchSync($r->id);

    expect($r->refresh()->estado)->toBe('esperando_respuesta')
        ->and($this->red->solicitudes)->toBe([]);
});
```

**Verificación**
- Rojo: `bash $S/verificar.sh rescate-plan-mapeo 9 --rojo 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Mapeo/FronteraSsrfTest.php'`
- Verde: `bash $S/verificar.sh rescate-plan-mapeo 9 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Mapeo tests/Feature/Extraccion/ExtractorRastreoTest.php tests/Feature/Red/SalidaUnicaRescateTest.php tests/Feature/Red/PuertaDeRedSeguraTest.php'` → 0 fallidos, 0 incompletos, 0 omitidos.

## Tarea 10 — Adaptador HTTP de `extract-ir` en la app host (D1)

El paquete conserva su única salida a red. El adaptador usa el espacio de nombres `Hefesto\HostRescate`, que **no
empieza por** `Hefesto\Rescate`: los `arch` de Pest filtran por prefijo de texto (`LayerLeave::leaveByNameStart`,
`substr($nombre, 0, strlen($prefijo)) === $prefijo`), así que `Hefesto\RescateHost` o `Hefesto\Rescate\Host`
caerían en el primer `arch` de `SalidaUnicaRescateTest.php:7-20`, que prohíbe la fachada `Http` en todo
`Hefesto\Rescate` salvo `RedServiceProvider`, y ese test no se toca. El adaptador vive en
`packages/hefesto-rescate/host/src`, junto al manifiesto `host/scaffold.json` de la app host de la isla `rescate`.
Es una llamada interna a una URL **fija de configuración** (`rescate.extract_ir.url`): ningún dato del rescate, de la
petición ni de la respuesta elige el host. Destino: `POST /importer/v1/extract-ir` con bearer
(`feature/scaffold-import:data-py/src/hefesto_data/importer/api.py:59`).

**Archivos**
- `host/src/ExtractorDeIrHttp.php`, `host/src/HostServiceProvider.php` (namespace `Hefesto\HostRescate`)
- `composer.json`: `"Hefesto\\HostRescate\\": "host/src/"` en `autoload-dev` (solo esa línea; después,
  `composer dump-autoload` dentro de `packages/hefesto-rescate`). La app generada lo carga a su manera (fuera de alcance).
- `phpstan.neon`: agrega `host/src` a `paths`.
- `tests/Feature/Host/ExtractorDeIrHttpTest.php`

**Contratos**
```php
final class ExtractorDeIrHttp implements ExtractorDeIr
{
    /** No guarda el token ni la configuración: los lee en cada llamada a extraer(). */
    public function __construct(private \Illuminate\Contracts\Config\Repository $config) {}
    public static function desdeConfig(): self;   // new self(app('config'))
    public function extraer(PeticionDeIr $peticion): ResultadoDeIr;
}

final class HostServiceProvider extends \Illuminate\Support\ServiceProvider
{
    // register(): $this->app->bind(ExtractorDeIr::class, fn (): ExtractorDeIr => ExtractorDeIrHttp::desdeConfig());
    // bind y no bindIf: le gana al ExtractorDeIrNoConfigurado del paquete (Tarea 5).
}
```

**Reglas exactas de `extraer`**
0. En **cada** llamada lee de `$this->config`: `extract_ir.url`, `timeout`, `max_ir_bytes`, `red_interna` (`=== true`;
   ausente o no booleano cuenta como `false`) y el token. Nada de eso queda en una propiedad, una estática ni un caché.
   Token: si `extract_ir.token_archivo` es un string no vacío, el token sale **solo** de ese archivo (nunca se cae a
   `extract_ir.token`): `clearstatcache(true, $ruta)`; tiene que ser un archivo regular (`is_file`) que no sea enlace
   simbólico (`! is_link`, que mira la entrada con `lstat`), cuyo modo cumpla **una sola expresión**,
   `(fileperms($ruta) & 0o137) === 0` (con los paréntesis: en PHP `===` liga más fuerte que `&`), y con contenido no
   vacío tras `trim`. Lo que no cumpla → token ausente. `0o137` = `0100` (x del dueño) + `0020` (w del grupo) + `0010`
   (x del grupo) + `0007` (todo lo de otros): se permite la lectura de grupo (el token es `0440`, dueño 10001, grupo
   10010, y `worker-rescate` lo lee por `group_add: ["10010"]`) y se rechaza cualquier bit de ejecución.

   | Modo | Resultado | Por qué |
   |---|---|---|
   | `0400`, `0440`, `0600`, `0640` | se usa | solo lectura/escritura del dueño y lectura del grupo |
   | `0444` | falla cerrado | lectura de otros (`0004`) |
   | `0460` | falla cerrado | escritura del grupo (`0020`) |
   | `0644` | falla cerrado | lectura de otros |
   | `0660` | falla cerrado | escritura del grupo |
   | `0700`, `0500` | falla cerrado | ejecución del dueño (`0100`) |
   | enlace simbólico (aunque apunte a un `0400`), directorio, ausente, vacío | falla cerrado | no es un archivo regular propio con contenido |
1. Falla cerrado sin llamar a nadie (`ResultadoDeIr::noConfigurado()`) si el token es nulo o vacío, o si la URL no
   cumple todo esto según `parse_url`: host no vacío, sin `user`/`pass`, sin `query` ni `fragment`, y el esquema
   (en minúsculas) cumple:
   - `https` → se llama, sea cual sea `red_interna`;
   - `http` → se llama **solo** si `red_interna === true`; con `false` o ausente, falla cerrado;
   - cualquier otro esquema (`ftp`, `file`, `gopher`, ninguno…) → falla cerrado siempre.
   El esquema sale solo de `rescate.extract_ir.url`; así el plan sirve tanto si César acepta http interno como si no
   (basta con no poner `red_interna=true`).
2. `Http::withToken($token)->timeout($timeout)->connectTimeout(min(5, $timeout))->withoutRedirecting()
   ->withOptions(['stream' => true])->accept('application/json')->withBody($peticion->cuerpo(), 'application/json')
   ->post($url)`. Sin `->retry()`: los reintentos son de la unidad `mapeo:extract_ir` (Tarea 5). La URL es siempre
   `$this->url`, tal cual. **El cuerpo nunca se materializa entero**: con `stream`, se lee de
   `$respuesta->toPsrResponse()->getBody()` en trozos de 8192 bytes con `read()`, sumando, y en cuanto la suma pasa de
   `maxIrBytes` se cierra el stream (`close()`) y se devuelve `rechazado('ir_demasiado_grande')`. Si la cabecera
   `Content-Length` ya pasa de `maxIrBytes`, se rechaza sin leer. Prohibido `->body()`, `->json()`, `getContents()` o
   `(string) $body` sobre la respuesta 200.
3. Respuesta:
   - 200 con cuerpo de hasta `maxIrBytes` (leído como en la regla 2) → `ok(<cuerpo>)`; más grande →
     `rechazado('ir_demasiado_grande')`;
   - 400, 413 o 422 → `rechazado(<error.code del JSON si calza con ^[a-z][a-z0-9_]{2,63}$, si no 'extract_ir_rechazo'>)`;
   - 401 o 403 → `rechazado('extract_ir_no_autoriza')`;
   - 3xx → `rechazado('extract_ir_redirige')` (nunca se sigue);
   - 429 o 5xx → `reintentar('extract_ir_no_responde')`;
   - cualquier otro código → `rechazado('extract_ir_respuesta_inesperada')`.
4. `Illuminate\Http\Client\ConnectionException` → `reintentar('extract_ir_no_responde')`. No captura nada más
   (`PuenteExtractIr` ya convierte cualquier otra excepción en `error_inesperado` sin guardar su mensaje).
5. No escribe logs. Ni el token, ni la ruta de su archivo, ni el cuerpo aparecen en un resultado, una excepción propia
   o un log.

**Test (escribirlo primero) — `tests/Feature/Host/ExtractorDeIrHttpTest.php`**
```php
<?php

declare(strict_types=1);

use Hefesto\Rescate\ExtractIr\ExtractorDeIr;
use Hefesto\Rescate\ExtractIr\PeticionDeIr;
use Hefesto\Rescate\ExtractIr\ResultadoDeIr;
use Hefesto\HostRescate\ExtractorDeIrHttp;
use Hefesto\HostRescate\HostServiceProvider;
use Hefesto\Rescate\Tests\Soporte\DatosDeMapeo;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Storage;
use Monolog\Handler\TestHandler;

const IR_URL = 'https://extract-ir.interno.invalid/importer/v1/extract-ir';

beforeEach(function (): void {
    Carbon::setTestNow('2026-12-03 10:00:00');
    Storage::fake('rescate-privado');
    config(['rescate.bitacora.clave' => str_repeat('b', 32)]);
    $this->token = 'tk_'.bin2hex(random_bytes(16));
    config(['rescate.extract_ir.url' => IR_URL, 'rescate.extract_ir.token' => $this->token, 'rescate.extract_ir.timeout' => 10, 'rescate.extract_ir.max_ir_bytes' => 5242880]);
    Http::preventStrayRequests();
    $this->peticion = PeticionDeIr::para(DatosDeMapeo::conResumen(), DatosDeMapeo::RESUMEN_IR);
});
afterEach(function (): void {
    Carbon::setTestNow();
    foreach (glob(dirname(__DIR__, 3).'/build/token-ir-*') ?: [] as $f) {
        if (is_dir($f) && ! is_link($f)) {
            rmdir($f);

            continue;
        }
        if (! is_link($f)) {
            @chmod($f, 0600);
        }
        unlink($f);
    }
});

it('manda el resumen con llm false a la URL fija, con bearer, y devuelve el IR', function (): void {
    Http::fake([IR_URL => Http::response('{"ir_version":"1"}', 200, ['Content-Type' => 'application/json'])]);

    expect(ExtractorDeIrHttp::desdeConfig()->extraer($this->peticion))->toEqual(ResultadoDeIr::ok('{"ir_version":"1"}'));
    Http::assertSentCount(1);
    Http::assertSent(fn (Request $q): bool => $q->url() === IR_URL && $q->method() === 'POST'
        && $q->hasHeader('Authorization', 'Bearer '.$this->token)
        && $q->body() === $this->peticion->cuerpo()
        && json_decode($q->body(), true, 512, JSON_THROW_ON_ERROR)['llm'] === false);
});

it('ningún dato de la petición elige el host: un resumen con URLs y hosts sigue yendo solo a la URL de configuración', function (): void {
    Http::fake([IR_URL => Http::response('{}', 200)]);
    $trampa = '{"url":"https://169.254.169.254/latest/meta-data/","host":"127.0.0.1","endpoint":"http://otro.invalid/x","tables":[]}';

    ExtractorDeIrHttp::desdeConfig()->extraer(PeticionDeIr::para(DatosDeMapeo::conResumen(), $trampa));

    Http::assertSentCount(1);
    Http::assertSent(fn (Request $q): bool => $q->url() === IR_URL);
});

it('traduce cada respuesta a un resultado y no sigue redirecciones', function (int $estado, string $cuerpo, ResultadoDeIr $esperado): void {
    Http::fake([IR_URL => Http::response($cuerpo, $estado, ['Location' => 'https://otro.invalid/x', 'Content-Type' => 'application/json'])]);

    expect(ExtractorDeIrHttp::desdeConfig()->extraer($this->peticion))->toEqual($esperado);
    Http::assertSentCount(1);
})->with([
    '400 con código' => [400, '{"error":{"code":"resumen_invalido"}}', ResultadoDeIr::rechazado('resumen_invalido')],
    '422 con código raro' => [422, '{"error":{"code":"Tiene Espacios"}}', ResultadoDeIr::rechazado('extract_ir_rechazo')],
    '413 sin cuerpo' => [413, '', ResultadoDeIr::rechazado('extract_ir_rechazo')],
    '401' => [401, '', ResultadoDeIr::rechazado('extract_ir_no_autoriza')],
    '403' => [403, '', ResultadoDeIr::rechazado('extract_ir_no_autoriza')],
    '302 a otro host' => [302, '', ResultadoDeIr::rechazado('extract_ir_redirige')],
    '429' => [429, '', ResultadoDeIr::reintentar('extract_ir_no_responde')],
    '500' => [500, '', ResultadoDeIr::reintentar('extract_ir_no_responde')],
    '503' => [503, '', ResultadoDeIr::reintentar('extract_ir_no_responde')],
    '204' => [204, '', ResultadoDeIr::rechazado('extract_ir_respuesta_inesperada')],
]);

it('un IR más grande que el tope no se devuelve', function (): void {
    config(['rescate.extract_ir.max_ir_bytes' => 64]);
    Http::fake([IR_URL => Http::response('{"x":"'.str_repeat('a', 64).'"}', 200)]);

    expect(ExtractorDeIrHttp::desdeConfig()->extraer($this->peticion))->toEqual(ResultadoDeIr::rechazado('ir_demasiado_grande'));
});

it('un cuerpo sin fin se corta al pasar el tope, sin leerlo entero', function (): void {
    config(['rescate.extract_ir.max_ir_bytes' => 65536]);
    $leidos = 0;
    $sinFin = new \GuzzleHttp\Psr7\PumpStream(function (int $n) use (&$leidos): string {
        $leidos += $n;

        return str_repeat('a', $n);
    });
    Http::fake([IR_URL => fn () => new \GuzzleHttp\Promise\FulfilledPromise(new \GuzzleHttp\Psr7\Response(200, ['Content-Type' => 'application/json'], $sinFin))]);

    expect(ExtractorDeIrHttp::desdeConfig()->extraer($this->peticion))->toEqual(ResultadoDeIr::rechazado('ir_demasiado_grande'))
        ->and($leidos)->toBeLessThanOrEqual(65536 + 2 * 8192);
});

it('un Content-Length mayor que el tope se rechaza sin leer el cuerpo', function (): void {
    config(['rescate.extract_ir.max_ir_bytes' => 64]);
    Http::fake([IR_URL => Http::response('{}', 200, ['Content-Length' => '1048576'])]);

    expect(ExtractorDeIrHttp::desdeConfig()->extraer($this->peticion))->toEqual(ResultadoDeIr::rechazado('ir_demasiado_grande'));
});

it('sin conexión pide reintento y el token no queda en ningún log', function (): void {
    $handler = new TestHandler;
    Log::getLogger()->pushHandler($handler);
    Http::fake([IR_URL => fn () => throw new ConnectionException('cURL error 7: extract-ir.interno.invalid')]);

    expect(ExtractorDeIrHttp::desdeConfig()->extraer($this->peticion))->toEqual(ResultadoDeIr::reintentar('extract_ir_no_responde'))
        ->and(json_encode($handler->getRecords()))->not->toContain($this->token);
});

it('falla cerrado sin llamar a nadie si falta el token o la URL no es una URL fija limpia', function (?string $url, ?string $token): void {
    Http::fake();
    config(['rescate.extract_ir.url' => $url, 'rescate.extract_ir.token' => $token]);

    expect(ExtractorDeIrHttp::desdeConfig()->extraer($this->peticion))->toEqual(ResultadoDeIr::noConfigurado());
    Http::assertNothingSent();
})->with([
    'sin URL' => [null, 'tk_x'],
    'sin token' => [IR_URL, null],
    'token vacío' => [IR_URL, ''],
    'con usuario' => ['https://u:p@extract-ir.interno.invalid/importer/v1/extract-ir', 'tk_x'],
    'con consulta' => [IR_URL.'?destino=http://169.254.169.254/', 'tk_x'],
    'file' => ['file:///etc/passwd', 'tk_x'],
    'relativa' => ['/importer/v1/extract-ir', 'tk_x'],
]);

it('el esquema sale de la URL de configuración: http solo con red_interna true, https siempre, otro esquema nunca', function (string $url, ?bool $redInterna, bool $llama): void {
    Http::fake(['*' => Http::response('{}', 200)]);
    config(['rescate.extract_ir.url' => $url, 'rescate.extract_ir.red_interna' => $redInterna]);

    $resultado = ExtractorDeIrHttp::desdeConfig()->extraer($this->peticion);

    if ($llama) {
        expect($resultado)->toEqual(ResultadoDeIr::ok('{}'));
        Http::assertSentCount(1);
        Http::assertSent(fn (Request $q): bool => $q->url() === $url);
    } else {
        expect($resultado)->toEqual(ResultadoDeIr::noConfigurado());
        Http::assertNothingSent();
    }
})->with([
    'http con red_interna false' => ['http://extract-ir:8000/importer/v1/extract-ir', false, false],
    'http con red_interna ausente' => ['http://extract-ir:8000/importer/v1/extract-ir', null, false],
    'http con red_interna true' => ['http://extract-ir:8000/importer/v1/extract-ir', true, true],
    'https con red_interna false' => [IR_URL, false, true],
    'https con red_interna true' => [IR_URL, true, true],
    'ftp aunque sea red interna' => ['ftp://extract-ir/importer/v1/extract-ir', true, false],
    'file aunque sea red interna' => ['file:///importer/v1/extract-ir', true, false],
    'gopher aunque sea red interna' => ['gopher://extract-ir:70/_x', true, false],
]);

it('relee el token del archivo en cada llamada: rotarlo no exige reiniciar', function (): void {
    $ruta = dirname(__DIR__, 3).'/build/token-ir-'.bin2hex(random_bytes(6));
    $viejo = 'tk_'.bin2hex(random_bytes(16));
    $nuevo = 'tk_'.bin2hex(random_bytes(16));
    file_put_contents($ruta, $viejo."\n");
    chmod($ruta, 0400);
    config(['rescate.extract_ir.token_archivo' => $ruta]);
    Http::fake([IR_URL => Http::response('{}', 200)]);
    $adaptador = ExtractorDeIrHttp::desdeConfig();

    $adaptador->extraer($this->peticion);
    // rotación como la hace infra: temporal en la misma carpeta, 0400 y rename atómico sobre el archivo
    $temporal = $ruta.'.tmp';
    file_put_contents($temporal, $nuevo);
    chmod($temporal, 0400);
    rename($temporal, $ruta);
    $adaptador->extraer($this->peticion);

    $usa = fn (string $token): array => Http::recorded()->map(fn (array $par): bool => $par[0]->hasHeader('Authorization', 'Bearer '.$token))->all();
    expect($usa($viejo))->toBe([true, false])
        ->and($usa($nuevo))->toBe([false, true])
        ->and($usa($this->token))->toBe([false, false]);
});

it('un token con lectura de dueño y, a lo más, lectura de grupo se usa', function (int $modo): void {
    $ruta = dirname(__DIR__, 3).'/build/token-ir-'.bin2hex(random_bytes(6));
    $token = 'tk_'.bin2hex(random_bytes(16));
    file_put_contents($ruta, $token);
    chmod($ruta, $modo);
    config(['rescate.extract_ir.token_archivo' => $ruta]);
    Http::fake([IR_URL => Http::response('{}', 200)]);

    expect(ExtractorDeIrHttp::desdeConfig()->extraer($this->peticion))->toEqual(ResultadoDeIr::ok('{}'));
    Http::assertSent(fn (Request $q): bool => $q->hasHeader('Authorization', 'Bearer '.$token));
})->with(['0400' => [0400], '0440' => [0440], '0600' => [0600], '0640' => [0640]]);

it('con token_archivo configurado, un archivo vacío, ausente, enlazado o con permisos abiertos falla cerrado y no cae al token de configuración', function (string $caso): void {
    $ruta = dirname(__DIR__, 3).'/build/token-ir-'.bin2hex(random_bytes(6));
    $conModo = function (int $modo) use ($ruta): void {
        file_put_contents($ruta, 'tk_'.bin2hex(random_bytes(16)));
        chmod($ruta, $modo);
    };
    match ($caso) {
        'vacío' => [file_put_contents($ruta, "  \n"), chmod($ruta, 0600)],
        'no existe' => null,
        '0444' => $conModo(0444),
        '0460' => $conModo(0460),
        '0644' => $conModo(0644),
        '0660' => $conModo(0660),
        '0700' => $conModo(0700),
        '0500' => $conModo(0500),
        'enlace simbólico a un 0400' => [file_put_contents($ruta.'.real', 'tk_'.bin2hex(random_bytes(16))), chmod($ruta.'.real', 0400), symlink($ruta.'.real', $ruta)],
        'directorio' => mkdir($ruta, 0700),
    };
    config(['rescate.extract_ir.token_archivo' => $ruta]);
    Http::fake();

    expect(ExtractorDeIrHttp::desdeConfig()->extraer($this->peticion))->toEqual(ResultadoDeIr::noConfigurado());
    Http::assertNothingSent();
})->with(['vacío', 'no existe', '0444', '0460', '0644', '0660', '0700', '0500', 'enlace simbólico a un 0400', 'directorio']);

it('config/rescate.php lee del entorno la URL, red_interna (solo el literal true) y la ruta del token', function (): void {
    $leer = fn (): array => (require dirname(__DIR__, 3).'/config/rescate.php')['extract_ir'];
    try {
        putenv('RESCATE_EXTRACT_IR_URL=https://extract-ir.interno.invalid/importer/v1/extract-ir');
        putenv('RESCATE_EXTRACT_IR_TOKEN_FILE=/run/secrets/extract-ir/token');
        putenv('RESCATE_EXTRACT_IR_RED_INTERNA=true');
        expect($leer())->toMatchArray([
            'url' => 'https://extract-ir.interno.invalid/importer/v1/extract-ir',
            'token_archivo' => '/run/secrets/extract-ir/token',
            'red_interna' => true,
        ]);
        putenv('RESCATE_EXTRACT_IR_RED_INTERNA=1');
        expect($leer()['red_interna'])->toBeFalse();
        putenv('RESCATE_EXTRACT_IR_RED_INTERNA');
        expect($leer()['red_interna'])->toBeFalse();
    } finally {
        putenv('RESCATE_EXTRACT_IR_URL');
        putenv('RESCATE_EXTRACT_IR_TOKEN_FILE');
        putenv('RESCATE_EXTRACT_IR_RED_INTERNA');
    }
});

it('la app host enlaza el adaptador y el paquete no depende de la app host', function (): void {
    app()->register(HostServiceProvider::class);

    expect(app(ExtractorDeIr::class))->toBeInstanceOf(ExtractorDeIrHttp::class);
});

arch('el paquete no usa la app host')
    ->expect('Hefesto\Rescate')
    ->not->toUse('Hefesto\HostRescate')
    ->ignoring('Hefesto\Rescate\Tests');
```

**Verificación**
- Rojo: `bash $S/verificar.sh rescate-plan-mapeo 10 --rojo 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Host/ExtractorDeIrHttpTest.php'`
- Verde: `bash $S/verificar.sh rescate-plan-mapeo 10 'cd packages/hefesto-rescate && composer dump-autoload --no-interaction && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Host tests/Feature/Mapeo/PuenteExtractIrTest.php tests/Feature/Red/SalidaUnicaRescateTest.php && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=2G --no-progress'` → 0 fallidos, 0 incompletos, 0 omitidos y `[OK] No errors`.

## Verificación final

Cada comando se registra dos veces con el arnés, `~/bin/carga-segura rescate-plan-mapeo -- bash $S/verificar.sh
rescate-plan-mapeo 10 '<comando>'` y `~/bin/carga-segura rescate-plan-mapeo -- bash $S/verificar.sh rescate-plan-mapeo
final '<comando>'`, con el texto exacto, en este orden y con el árbol limpio
sobre el último commit de la Tarea 10. En el Xeon solo corren los tests de las tareas de este plan; la suite completa
del paquete la corre el CI del PR.
1. `cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Mapeo tests/Feature/Plazos tests/Feature/Host tests/Feature/ParidadDeFixturesTest.php tests/Feature/AccionesDeCesarTest.php tests/Feature/ComandosTest.php tests/Feature/CustodiaTest.php tests/Feature/Red/SalidaUnicaRescateTest.php` → 0 fallidos, 0 incompletos, 0 omitidos.
2. `cd packages/hefesto-rescate && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=2G --no-progress` → `[OK] No errors`.
3. `cd packages/hefesto-rescate && vendor/bin/pint --test src config database routes host/src tests/Feature/Mapeo tests/Feature/Plazos tests/Feature/Host tests/Soporte` → sin archivos a corregir.
4. `cd schemas && (test -d node_modules/ajv || "$HOME"/.nvm/versions/node/v22.23.4/bin/npm ci --no-audit --no-fund) && RESCATE_EMITIDOS_OBLIGATORIOS=1 node --test test/rescate-mapeo-emitidos.test.mjs test/rescate-eventos-emitidos.test.mjs test/rescate.test.mjs` → 0 fallidos.
5. `for d in src tests config database routes host; do gitleaks dir --no-banner --redact packages/hefesto-rescate/$d || exit 1; done` → `no leaks found` en las seis.
6. `red-team-fuzzer .` → salida 0.
7. `universal-pattern-detector --with-semgrep .` → salida 0.

### Final remoto (lo corre el arquitecto tras el push; el constructor nunca)

Tras el push de la rama y con el PR abierto hacia `develop` (los filtros `paths` de los workflows solo disparan en PR
hacia `main` o `develop`), el arquitecto reemplaza `P` por el número del PR y corre, con la cuenta personal:

```bash
gh pr checks P -R Hefesto-spa/hefesto-scaffold && for j in "Pint + Pest" "Trivy (vulnerabilidades)" "Secretos (gitleaks)" "Compilador de manifiestos UI y candado de deriva" "Paridad Rust/Wasm, Python y PHP" "Paquete hefesto-astro-ui (tests, tipos, auditoría)" "Paquete hefesto-mobile-ui (tests, tipos, auditoría)"; do test "$(gh pr checks P -R Hefesto-spa/hefesto-scaffold --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done
```

Por qué esos jobs (nombres `name:` exactos de `.github/workflows`):
- `Pint + Pest` (`ci.yml:24`): corre Pest y PHPStan del paquete `hefesto/rescate` (`ci.yml:226-242`).
- `Trivy (vulnerabilidades)` (`ci.yml:244`) y `Secretos (gitleaks)` (`ci.yml:480`): recorren todo el árbol, incluido
  `packages/hefesto-rescate` y su `composer.json`.
- `Compilador de manifiestos UI y candado de deriva` (`esquemas-ui.yml:27`): se dispara por `schemas/**` y corre
  `node --test schemas/test/*.test.mjs` (`esquemas-ui.yml:45`), que incluye el nuevo
  `schemas/test/rescate-mapeo-emitidos.test.mjs` (Tarea 3).
- `Paridad Rust/Wasm, Python y PHP` (`motor-declarativo.yml:91`) y la matriz `Paquete ${{ matrix.paquete }} (tests,
  tipos, auditoría)` (`motor-declarativo.yml:41`, `paquete` ∈ {`hefesto-astro-ui`, `hefesto-mobile-ui`}, `:47-49`):
  se disparan por `schemas/**`.

Saltos aceptados (único `skipping` admitido): `Provenance y attestation SBOM` (`supply-chain.yml:69-71`) y `Firma
Cosign keyless` (`supply-chain.yml:93-95`), porque su `if:` exige `push` a `main`; en un PR siempre se saltan. Cualquier
otro job en `skipping`, `cancel` o `pending` es rojo. Los jobs que no tocan lo de este plan (`Playwright E2E`,
`Política de workflows`, `SBOM CycloneDX`, `Proyecto generado (…)`, `Construir preview segura`) los cubre el primer
`gh pr checks` (sale distinto de 0 con fallos o pendientes).

## Fuera de alcance

- Cómo la app generada desde `host/scaffold.json` carga `host/src` y registra `HostServiceProvider` (lo resuelve el
  scaffold), y el despliegue de `extract-ir` en la red interna de la isla (#141 en `feature/scaffold-import`).
  **Consecuencia aceptada:** hasta que ese carril lo haga y lo pruebe con una app generada, producción resuelve
  `ExtractorDeIrNoConfigurado` (falla cerrado: el mapeo sigue sin IR y la unidad `mapeo:extract_ir` queda omitida con
  `extract_ir_no_configurado`). No es un fallo silencioso de seguridad; es una función que todavía no se enciende.
- **Dependencia externa: candado de red de `extract-ir`** [DA, César] (compose de `infra-contabo`, otro repo y otro
  carril). Criterio exacto: `RESCATE_EXTRACT_IR_RED_INTERNA=true` solo se pone si (1) `worker-rescate` y `extract-ir` comparten
  una red Docker declarada `internal: true`; (2) esa red tiene conectados exactamente esos dos servicios, sin un tercer
  contenedor; (3) la URL configurada apunta al nombre de servicio de `extract-ir` en esa red; y (4) un chequeo del
  compose falla el despliegue si cualquiera de las tres deja de cumplirse. Queda para César junto con el plazo de
  `datos_inconsistentes` (`rescate.mapeo.plazo_inconsistentes_dias`, 7 por omisión). Dentro del paquete solo queda el
  fallo cerrado por `red_interna`: mientras el candado no exista, el adaptador solo llama por https.
- Carril propio `rescate-compose-extract-ir` (dueño dev-cf): plantilla del compose endurecido con el servicio
  extract-ir, el servicio `worker-rescate` (único consumidor de las colas del rescate, único en la red y único con el
  token), la red internal:true exclusiva `rescate-ir`, la carpeta del token montada en solo lectura en
  `/run/secrets/extract-ir/` y las variables RESCATE_EXTRACT_IR_* (`RESCATE_EXTRACT_IR_TOKEN_FILE`).
  infra-contabo solo verifica con su candado.
- **Bloquear solo los registros en conflicto** (D4) en vez de detener todo el mapeo: no es trivial con el modelo
  actual (la máquina solo sale de `mapeando` sin preguntas abiertas y `responder_pregunta` solo vale en
  `esperando_respuesta`). Queda para una versión posterior si el portal lo pide.
- Usar el IR en el plan (campos propios → módulos): carril 5.
- SEO de las filas (`seo` del schema), descarga de medios y `medios_bytes` real; `horas_persona` (las confirma César).
- El texto que el portal muestra en cada pregunta y la UI del portal; el formulario de Filament para que César elija
  la opción (§17.5).
- Aplicar las redirecciones, los 410, el sufijo de sku, la fusión de clientes o la importación de hashes: módulos
  `redirecciones`, `tienda`, `clientes` y `cuentas_legadas` (carril 6).
- Cambios a `MaquinaRescate`, `DefinicionDeLaMaquina`, `RegistroDeEventos`, `DatosDeEvento`, los `*.schema.json`,
  `hefesto-red-segura` o las clases de 4A (los cinco ajustes de 4A van en el plan de 4A).
- Distinguir comandos del cliente de los del portal en el reloj de T2 (D2, decidido: no se distinguen en esta versión).
- Postgres: la concurrencia real de los candados solo se prueba allí; aquí, SQLite en memoria.

PLAN_LISTO
