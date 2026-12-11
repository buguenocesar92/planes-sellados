# Revisión de las specs de mantenciones, distribuidora y soporte (01-dic-2026)

Entidad: Hefesto. Solo lectura: no edité specs ni código, no corrí Docker, tests ni builds, no abrí `.env` ni datos reales.
Código de referencia: `hefesto-scaffold` `origin/develop` = `a62d497a` (sin `git fetch`: puede estar atrasado respecto de GitHub)
y `hefesto-laravel-shared` (tags locales y `ls-remote` del remoto). **PC** = spec de piezas comunes, commit `71b74c6c`.
Los pedidos a piezas comunes están en `pedidos-a-piezas-comunes-20261201.md` (misma carpeta).

Claves: **MAN** mantenciones, **DIS** distribuidora, **SOP** soporte.

---

## 1. Lo que quedó «sin verificar», verificado

| Punto | Veredicto | Evidencia |
|---|---|---|
| Tag publicado de `DecodificadorAcotado` | **Está publicado, en v0.1.0 y v0.2.0.** El riesgo MAN R4 («bloquea F3») se cierra | `hefesto-laravel-shared`, `src/Imagen/DecodificadorAcotado.php` existe en los tags `v0.1.0` y `v0.2.0`; ambos tags están en el remoto (`ls-remote`: `v0.1.0` → `3865d70f`, `v0.2.0` → `f92ad9db`). En v0.1.0: `:36` `MAXIMO_BYTES_POR_DEFECTO = 8_388_608`, `:39` formatos JPEG, PNG y WebP, `:59` `preparar(...)`. El scaffold ya lo recibe: `composer.json:20` (`"hefesto/laravel-shared": "^0.1"`) y `composer.lock:2847` (`v0.1.0`) |
| | **Dos avisos** | (a) `composer.lock:2851` fija el commit `0446d4a5`, que no es el commit del tag `v0.1.0` actual (`3865d70f`): el tag se movió después de generar el lock. La clase está en ambos commits, pero el lock está desfasado. (b) `^0.1` no admite `v0.2.0`: para usar algo que solo esté en 0.2 hay que subir la restricción |
| Base por omisión en `presets/esquema.json` | **`mariadb`.** MAN D-1 y DIS D-1 (islas con Postgres) exigen pasar `db: postgres` de forma explícita | `presets/esquema.json:45` `"default": "mariadb"`; `:46` describe Postgres como «conserva el motor de un MVP que nació en Supabase». `config/database.php:26` `env('DB_CONNECTION', 'mariadb')`. La decisión del 28-nov («Hefesto usa Postgres por omisión») no está reflejada en develop |
| `inertia-react` trae `spatie/laravel-data` y `typescript-transformer` | **Sí, los instala el preset.** No están en el `composer.json` raíz | `presets/inertia-react/Preset.php:37-38` (`spatie/laravel-data`, `spatie/laravel-typescript-transformer`); `presets/inertia-react/preset.json:4` fija `^4.23` y `^3.3`. El paquete se llama `spatie/laravel-typescript-transformer` |
| | **Hallazgo que las specs no ven** | El preset instala una **consola de operador en `/consola`** (`resources/js/consola/`, `routes/consola.php`, `app/Data/Consola/`), con su propio grupo de middleware y un test que vigila «que Inertia no se cuela fuera de `/consola`» (`preset.json:4`). No es una app pública ni un portal de cliente. `/terreno` (MAN §4.9) y `/soporte` (SOP §4.9) no caben en el preset tal como está: hay que ampliarlo o crear otro punto de montaje, y ese test fallará hasta entonces |
| Driver de cola | **Redis con `queue:work`, sin Horizon.** | `.env.example:141` `QUEUE_CONNECTION=redis`; `docker-compose.prod.yml:91` y `docker/supervisord.conf:14` corren `queue:work redis --queue=default,rebuilds`; `docker-compose.endurecido.yml:236` usa `--queue=default,cf-pages-webhooks`. `laravel/horizon` no aparece en `composer.json` ni en `presets/`. No existe `config/queue.php` en develop: rige el del framework |
| | **Consecuencias** | (a) Los jobs de los módulos (`com_outbox`, `soporte:sla`) deben ir a la cola `default` o se quedan sin consumir, que es justo el fallo que documenta `docker-compose.prod.yml:90`. (b) El planificador sí existe: `docker-compose.prod.yml:106` y `docker/supervisord.conf:27` (`schedule:work`). SOP R-7 queda en «hay worker y planificador; no hay Horizon» |

Otras comprobaciones hechas de paso:
- `GuardOp` compara campo contra constante y `auditReasonRequired` existe: `packages/hefesto-php/src/StateMachine/GuardOp.php:7`, `TransitionValidator.php:38,66-70`. Las guardas con payload calculado de las tres specs son viables.
- `CifradoCast` y `PropagaSupresion` existen en `hefesto-laravel-shared` v0.1.0 (`src/Privacidad/CifradoCast.php`, `src/Privacidad/Contratos/PropagaSupresion.php`). `AportaDatosDelTitular`, `EvaluaSupresion` y `FuenteDeDatosDelCliente` **no existen** en `app/`, `config/` ni `packages/` de develop.
- `presets/modulos/` no existe en develop ni en el worktree de PC. `presets/terreno/` sí existe en develop.

**No pude determinarlo:** si el móvil del `settings` de los seeds es real, si las demos de ChatGPT Sites siguen publicadas, los plazos legales de conservación (5 y 6 años), la paridad de redondeo `Math.round` frente a milésimas (requiere correr el test) y el throttle detrás de Traefik (requiere probarlo).

---

## 2. Decisiones tomadas sin consultar

### 2.1 Mantenciones (§12-bis, D-1 a D-18)

**(a) Técnicas y reversibles, no necesitan al dueño:** D-2 (encendido por derecho con respaldo en config), D-3 (tabla propia `man_equipos`), D-4 (jornada 00:00–23:59 si `agenda` no acepta recursos sin jornada), D-6 (ubicación cifrada), D-14 (presupuesto JS ≤ 150 KB), D-15 (sin informes retroactivos al importar), D-16 (motivo mínimo de 10 caracteres).

**(b) Necesitan al dueño:**
1. **D-1.** ¿Las islas de mantenciones nacen en Postgres aunque el scaffold tenga MariaDB por omisión? Recomendación de la spec: Postgres. Vale igual para distribuidora y debería decidirse una vez, cambiando `presets/esquema.json`.
2. **D-7.** ¿Se prohíbe iniciar una visita antes del día agendado? El MVP lo permitía. Recomendación: prohibirlo. Ojo: impide adelantar una visita si el técnico pasa antes; habría que cancelar y agendar otra (D-12).
3. **D-8.** ¿Se agrega «descartar» a los incidentes? Recomendación: sí, para los abiertos por error.
4. **D-9.** ¿v1 sale sin uso sin conexión? Recomendación: sí, con reintentos; offline en F6. La propia spec dice que sin señal es «el caso normal del rubro» (R3): puede decidir si el módulo se vende o no.
5. **D-10.** ¿Quien escanea el QR de un equipo sin sesión ve una ficha mínima (código, categoría, estado, última mantención)? Recomendación: sí, apagable. Es una superficie pública nueva que el MVP no tenía.
6. **D-11.** ¿Informes y fotos se conservan 5 años, fotos descartadas 30 días, canceladas 24 meses? Recomendación: sí. El plazo de 5 años no tiene respaldo legal verificado.
7. **D-12.** ¿v1 sin reprogramar visitas (cancelar y agendar otra)? Recomendación: sí, como el MVP.
8. **D-13.** ¿Se rechaza la supresión de un cliente con visitas programadas o en curso? Recomendación: sí. Es un límite a un derecho legal: conviene que lo vea quien responde por Cumplimiento.
9. **D-17.** ¿La recepción del cliente sigue siendo nombre más casilla marcada por el técnico, sin firma? Recomendación: sí, rotulada «registro de recepción, no firma». Afecta el valor probatorio del informe.
10. **D-18.** ¿Se aceptan re-etiquetar todos los equipos al migrar, porque los QR impresos del MVP dejan de servir? Recomendación: sí. Es trabajo en terreno para el cliente piloto.

**(c) Dependen del frente pendiente («personal de la pyme en Filament tras VPN o en Inertia+React»):**
- **D-5.** Rol `tecnico` y app de terreno por túnel público con guard de staff y MFA. El técnico es personal de la pyme: si la respuesta es «Inertia sin VPN», D-5 encaja; si es «Filament tras VPN», la app de terreno pierde sentido.
- **§4.8 completo** (no listado como decisión): coordinador y dueño de la pyme operan en **Filament tras VPN**. Es exactamente lo que soporte D-2 dice que U2 prohíbe. Todo el panel de mantenciones depende de esta respuesta.

### 2.2 Distribuidora (§12-bis, D-1 a D-19)

**(a) Técnicas y reversibles:** D-2, D-4 (estado `despachado` en vez de «En ruta»), D-11 (rutas importadas como nota sin conductor), D-16 (sin offline), D-17 (el pedido es un `Documento` que se numera al confirmar), D-18 (stock físico = disponible + reservado al importar), D-19 (motivo mínimo).

**(b) Necesitan al dueño:**
1. **D-1.** Postgres por omisión (misma pregunta que mantenciones).
2. **D-3.** ¿Las listas de precio pasan de tres niveles fijos a listas libres con precio especial por artículo? Recomendación: sí. Es alcance nuevo que el MVP no tiene.
3. **D-5.** ¿La distribuidora no acepta fiado (`credito_cliente`) como medio de pago? Recomendación: no lo acepta; su crédito es el plazo del pedido.
4. **D-7.** ¿Se puede bloquear a un cliente para nuevos pedidos? Recomendación: sí (nuevo).
5. **D-8.** ¿Se prohíbe crear pedidos con fecha de entrega pasada? Recomendación: sí. Impide registrar después una venta ya entregada.
6. **D-9.** ¿v1 sin reembolsos, solo anulación de un cobro mal ingresado? Recomendación: sí. Consecuencia: un pedido pagado no se puede cancelar de ninguna forma; hay que anular el cobro primero.
7. **D-10.** ¿Cobranza con antigüedad 0–30, 31–60 y más de 60 días, sin intereses? Recomendación: sí.
8. **D-13.** ¿La deuda nunca se comunica a terceros ni viaja en avisos? Recomendación: sí.
9. **D-14.** ¿Se rechaza la supresión de un cliente con saldo o pedidos en curso? Recomendación: sí.
10. **D-15.** ¿Con R9, el courier recibe dirección y receptor pero no montos ni el número de pedido? Recomendación: sí.
11. **No listadas y son de alcance o dinero:** sin rutas en v1 (no-meta; la spec reconoce que es un retroceso frente al MVP, R3); conservación de 6 años «habitual», sin verificar (§8.5); cupo único para fiado y crédito (P-5/R2).

**(c) Dependen del frente:**
- **D-6** (carteras de vendedor) y **D-12** (rol `bodeguero`), y todo §4.9: vendedor, bodeguero y encargado son personal de la pyme y la spec los pone en **Filament tras VPN**. La página «Preparación del día» en tablet de bodega tras VPN es además un problema práctico.

### 2.3 Soporte (§12.2, D-1 a D-21)

**(a) Técnicas y reversibles:** D-1, D-5 (notas internas en tabla aparte), D-6 (contenido cifrado, sin búsqueda de texto), D-13 (sin tiempo real), D-17 (texto plano), D-21 (lo importado conserva el SLA continuo).

**(b) Necesitan al dueño:**
1. **D-3.** ¿El SLA pasa a horas hábiles (lunes a viernes 09:00–18:00, con feriados) y solo «urgente» corre 24×7? Recomendación: sí. Cambia los plazos comprometidos: 8 h hábiles son más de un día corrido.
2. **D-4.** ¿La bolsa mensual no arrastra saldo, y si se activa arrastra solo un mes? Recomendación: sí. Es dinero del contrato.
3. **D-7.** ¿Los tickets resueltos se cierran solos a los 5 días hábiles? Recomendación: sí.
4. **D-8.** ¿Al reabrir se conserva el tiempo consumido en vez de los plazos originales? Recomendación: sí.
5. **D-9.** ¿Cambiar la prioridad recalcula los plazos? Recomendación: sí; un incumplimiento ya marcado no se borra.
6. **D-10.** ¿El sobreconsumo de la bolsa no bloquea, solo avisa al 80 % y al 100 %? Recomendación: sí. Decide si se generan horas extra sin aprobación previa del cliente.
7. **D-11.** ¿El período se cierra el tercer día hábil del mes siguiente y después solo se corrige con ajustes? Recomendación: sí.
8. **D-12.** ¿El cliente puede elegir prioridad baja, normal o alta, y «urgente» solo un agente? Recomendación: sí.
9. **D-14.** ¿Los correos al cliente van sin el cuerpo del mensaje, solo con enlace? Recomendación: sí. Baja la comodidad del cliente a cambio de no filtrar contenido.
10. **D-15.** ¿La entrada de tickets por correo queda fuera de la primera entrega? Recomendación: sí (F6).
11. **D-18.** ¿Adjuntos solo PDF, PNG, JPEG, WebP, TXT y CSV, 10 MB por archivo, sin ZIP? Recomendación: sí. Un cliente no podrá mandar logs comprimidos.
12. **D-19.** ¿El portal bloquea números de tarjeta y solo advierte las contraseñas? Recomendación: sí.
13. **D-20.** ¿Adjuntos 12 meses y contenido 24 meses tras el cierre? Recomendación: sí. Sin respaldo legal citado.
14. **Abiertas que requieren abogado** (no son decisiones del autor): cláusula de encargo (R-4) y si el derecho de acceso alcanza las notas internas (R-5).

**(c) Dependen del frente:**
- **D-2.** Es la única spec que trata el tema de frente: agentes de Hefesto en Filament, clientes en Inertia, consola de agente de pyme en F7 y **no vender a pymes antes de F7**. Si la respuesta pendiente es «pyme en Filament», F7 desaparece y el módulo se vende antes.
- **D-16** (los agentes ven todos los tickets) se vuelve sensible cuando el agente es de una pyme.

---

## 3. Datos de origen y migración

No abrí estados reales. La estructura sale de `lib/transfer.ts`, de las migraciones y de lo que las specs citan.

**Formato común a los tres** (verificado en archivo):
- Supabase: tabla `hefesto_<app>_states(workshop_id text PK, state jsonb, revision bigint, updated_at)` y `hefesto_<app>_sessions(workshop_id, token_hash, expires)`; RLS activada sin políticas, acceso solo `service_role` (`supabase/migrations/202610130001_hefesto_taller.sql:4-22`; el archivo se llama «taller» en los tres). **Una fila = todo el negocio de una instancia.**
- D1 (ChatGPT Sites): tabla `<app>(owner PK, data text, revision)` (`db/schema.ts:2`): una fila por usuario de ChatGPT.
- Portable: SQLite o Supabase, mismo JSON.
- Respaldo descargable: `{format, schemaVersion: 1, ...}` o `{state: {...}}`, validado por `validateTransfer` (`lib/transfer.ts:2`).
- Hay un `migration/prepare_odoo.py` en cada MVP (hacia Odoo): obsoleto, no usar.
- **Volumen:** según el inventario §3.3 no hay datos reales de clientes. Lo único medible son los seeds. Con datos reales, el volumen lo limita el diseño: todo el estado se reescribe en cada guardado, así que una instancia difícilmente pasa de unos pocos MB.

| | Mantenciones | Distribuidora | Soporte |
|---|---|---|---|
| `format` | `hefesto-mantenciones` | `hefesto-distribuidora` | `hefesto-soporte` |
| Colecciones | `settings`, `customers`, `technicians`, `templates`, `assets`, `visits` (con `checklist`, `photos`, `materials`, `history` dentro), `incidents`, `audit` | `settings` (con `discounts`), `customers`, `inventory`, `suppliers`, `orders` (con `lines`, `payments`, `history`), `purchases` (con `lines`, `receipts`), `routes`, `movements`, `audit` | `settings` (con `sla`), `customers`, `agents`, `contracts`, `tickets` (con `messages`, `timeEntries`, `history`), `articles`, `audit` |
| Destino | `cli_clientes` + `cli_contactos`, `age_recursos` + `man_tecnicos`, `man_plantillas`, `man_equipos`, `age_citas` + `man_visitas` y sus hijas, `man_incidentes` | `cli_clientes` + `dis_condiciones_cliente`, `art_*`, `inv_*` (existencias, proveedores, compras), `doc_documentos` + `dis_pedidos`, `caj_cobros` | `cli_clientes` + `cli_contactos`, `sop_agentes`, `sop_contratos`, `sop_periodos_bolsa`, `sop_tickets`, `sop_mensajes`, `sop_notas_internas`, `sop_registros_tiempo`, `sop_articulos` |
| Seed como fixture | `hefesto-mantenciones-odoo/seed/mantenciones.state.json`: 3 clientes, 3 técnicos, 3 plantillas, 5 equipos, 2 visitas, 1 incidente (dato de la spec) | `hefesto-distribuidora-odoo/seed/distribuidora.state.json`: 4 clientes, 8 productos, 1 proveedor, 5 pedidos, 1 ruta (dato de la spec) | `hefesto-soporte-odoo-extract/seed/soporte.state.json` existe; **la spec no lo menciona** y usa el `seed()` de `domain.ts` |
| Campos personales | cliente: nombre, contacto, correo, teléfono, dirección; técnico: nombre, teléfono; visita: `receiver`, `receiptNote`, notas, trabajo; equipo: `location`; **fotos en base64**; `audit.detail` y `history` con nombres; actor = correo en Sites | cliente: razón social, contacto, **RUT en texto libre**, correo, teléfono, dirección, cupo y plazo; pedido: dirección, `receiver`; ruta: `driver`; proveedor: contacto, correo, teléfono; `audit.detail`; actor = correo | cliente: nombre, contacto, correo, teléfono, notas; agente: nombre; **contenido libre de tickets, mensajes y notas internas** (puede traer credenciales y datos de terceros); `audit.detail`; `history.actor` = correo |
| Dificultad propia | Decodificar y re-codificar las fotos; tokens QR nuevos (re-etiquetar); visitas pasadas fuera de jornada | Reconstruir stock físico = `stock` + reservado; conservar precio y costo de las líneas; totales al peso contra `round(neto × 1,19)`; RUT inválidos | Separar `messages` por `kind`; recuperar `originalMinutes` de los anulados; crear períodos por contrato y mes; SLA continuo para lo importado |

**Huecos de migración que las specs no cubren:**
1. **`sessions` no se migra** (correcto), pero ninguna spec lo dice: son hashes de sesión y deben borrarse con el estado.
2. **La fila D1 es por `owner`** (un usuario de ChatGPT): varias filas pueden ser el mismo negocio o negocios distintos. Falta la regla «una fila → un tenant» y qué hacer con más de una.
3. **`workshop_id` → `tenant_id`**: ninguna spec dice cómo se asigna el tenant de destino. Debe salir del comando (`--tenant` resuelto por el operador), nunca del archivo.
4. **Las tres mandan `history[]` a `com_transiciones`**, contra PC Anexo D P-7.
5. **Mantenciones conserva el texto de `history` como motivo cifrado**, y ese texto trae el nombre de quien recibió (§2.5-4): PII que entra a un registro que «no se borra nunca» (PC §6.1-4). Distribuidora y soporte tienen el mismo problema con menos detalle.
6. **Soporte importa `agents` sin cuenta**: los tickets abiertos quedan asignados a agentes que no pueden operar hasta que alguien los vincule.
7. **Soporte no pide `FilaD1Sites`** aunque su MVP tiene D1.
8. **Borrado del origen**: ninguna spec dice qué pasa con la fila de Supabase o D1 tras migrar. Mientras exista, la PII sigue en claro allá.

---

## 4. Qué se puede construir ya y qué queda bloqueado

Criterio de «ya»: no usa ninguna clase de `comun`, `clientes`, `agenda`, `documentos`, `caja`, `inventario` ni `importador`, y no depende del frente. Son clases puras, JSON y fixtures con sus tests, en una rama de trabajo. **Las migraciones `man_*`, `dis_*` y `sop_*` no entran**: todas llevan `tenant_id` con `PerteneceATenant` y claves foráneas a `cli_clientes`.

### 4.1 Mantenciones

Ya, en orden:
1. `visita.machine.json` e `incidente.machine.json`, validadas con el validador de `hefesto-php`; test por transición permitida y prohibida (M2, M8, M14, M16).
2. Clase pura `CierreDeVisita`: calcula `cierre_valido` y `con_fallas` (M11) desde una lista de puntos; tests con los casos del MVP.
3. Clase pura `ProximaPreventiva` (M1, M12, M13): hoy + intervalo en `America/Santiago`, con test en cambio de hora.
4. Clase pura `EstadoDeEquipo` (M15, M16; §4.6).
5. `TokenQr`: generar 32 bytes, base64url, sha256, comparación en tiempo constante; tests.
6. Validador del estado `hefesto-mantenciones` v1 (port de `validateTransfer`) y fixture a partir del seed de `mantenciones-odoo`.
7. Mapeador como funciones puras «estado → DTO de destino» (sin escribir), con conteos y cuadratura de `labor` y materiales.
8. Envoltorio de `DecodificadorAcotado` para fotos, con fixtures (EXIF con GPS, PNG con PHP incrustado, SVG, HEIC): la clase ya está publicada (§1).
9. Vista Blade del informe con datos de arreglo (sin `Documento`).

Bloqueado:
- Migraciones, modelos, Actions y policies → `comun`, `clientes` y **`agenda`, que no tiene plan**. Es el módulo con la dependencia más lejana.
- Numeración de visitas → P-1 (o tabla propia).
- Informe emitido y `/v/{token}` → `documentos`.
- Importación real → `importador` y P-9.
- Panel Filament y app de terreno → decisión del frente, P-10, P-6, la parada de diseño con César y el preset `inertia-react`, que hoy solo monta `/consola`.

### 4.2 Distribuidora

Ya, en orden:
1. `pedido.machine.json` con tests de transición (D1, D7, D10).
2. Clase pura `PrecioPara` sobre enteros en milésimas (D2), con **test de paridad contra `Math.round`** sobre los 8 productos del seed y las tres listas: cierra el «sin verificar» de R7.
3. Clase pura `CupoDeCredito` (D4, D6): deuda + total ≤ cupo.
4. Clase pura `SaldoVencido` y antigüedad por tramos (D19, D-10).
5. Clase pura `ReconstruccionDeStock` (D-18): físico = disponible + reservado de pedidos abiertos, con test de paridad sobre el seed.
6. Validador del estado `hefesto-distribuidora` v1 y fixture desde `distribuidora-odoo/seed`.
7. Mapeador puro a DTO con cuadratura: Σ totales con `round(neto × 1,19)`, Σ pagos, disponible por SKU.
8. Interfaz `PlanificadorDeDespacho` y `DespachoManual`.
9. Test de paridad de IVA: `Iva::fromNet` de `hefesto-php` (ya en develop) contra `round(neto × 1,19)` sobre los pedidos del seed.

Bloqueado:
- **Todo el dominio persistente.** El pedido es un `Documento` (enfoque B): sin `documentos` no hay ni borrador. Es el módulo más bloqueado: necesita seis piezas.
- `confirmar` y `despachar` → modelo de reserva, P-1 y P-3 de `inventario`.
- Cobranza → `caja`.
- Panel → decisión del frente.

### 4.3 Soporte

Ya, en orden:
1. `MinutosHabiles` (`entre`, `sumar`) y el valor `Calendario`, puros: es la pieza más difícil y no depende de nada. Tests de F2: viernes 17:30 + 1 h hábil, feriado, sábado, continuo, cambio de hora con `getTransitions`.
2. `RelojSla`: consumido y `vence_en` a partir de tramos (pausa, reapertura, cambio de prioridad), puro.
3. `CalculoDeBolsa`: consumo, disponible, extra y monto con aritmética entera; tests con los valores de `tests/sla-bolsa.test.mjs`.
4. `ticket.machine.json` con tests de las nueve transiciones.
5. `DetectorDeSecretos` puro (Luhn, clave privada, tokens, pares clave: valor), con tests.
6. Valor `Actor` y `AlcanceDelSolicitante` como especificación con tests de tabla.
7. Validador del estado `hefesto-soporte` v1 y fixture desde `soporte-odoo-extract/seed`.
8. Mapeador puro a DTO: separación por `kind`, `originalMinutes`, períodos por contrato y mes, cuadratura de minutos.
9. Archivo de feriados con su formato y test de carga (el contenido lo revisa una persona).

Bloqueado:
- Migraciones, modelos, Actions → `comun` y `clientes`, que ya tienen plan. **Es el primero que puede arrancar de verdad.**
- Número `TK-n` → PCS-2 (o tabla propia).
- Portal → U7 (solo spec), PCS-3, preset `inertia-react` y parada con César.
- Avisos in-app → U1 (solo spec).
- Importación real → `importador`.

---

## 5. Incoherencias

### 5.1 Entre las tres specs

| # | Tema | Mantenciones | Distribuidora | Soporte |
|---|---|---|---|---|
| 1 | Frente del personal de la pyme | Filament tras VPN + app de terreno pública | Filament tras VPN | Lo reconoce como prohibido por U2 y aplaza la pyme a F7 |
| 2 | Roles | `coordinador` (= Encargado), `tecnico`, `dueno` | `encargado`, `vendedor`, `bodeguero`, `dueno` | `soporte_agente`, `soporte_supervisor` (con prefijo) |
| 3 | Permisos | Prefijo `mantenciones.` en tabla propia | Prefijo `distribuidora.` | Nombres que genera Shield |
| 4 | Clave de decisiones | `D-1` en §12-bis | `D-1` en §12-bis, y además **`D1…D21` son las reglas del MVP** (§2.3): `D-6` y `D6` son cosas distintas en el mismo documento | `D-1` en §12.2, riesgos `R-1` con guion |
| 5 | Clave de pedidos | `P-n` | `P-n` (chocan con los `P-n` de PC Anexo D y los `Pn` del Anexo B) | `PCS-n` |
| 6 | Dónde se guarda el número | `man_visitas.numero` bigint | número en `Documento` + `numero_origen` bigint | `sop_tickets.numero` string `TK-n` |
| 7 | Reglas de negocio | Actions; sin test de arquitectura | Actions; sin test de arquitectura | Actions + `arch()` que prohíbe escribir modelos desde Filament o HTTP |
| 8 | Comando de conservación | `mantenciones:retencion` | `distribuidora:retencion` | `soporte:conservacion` |
| 9 | Semilla demo | Faker `ChileProvider`, `@demo.invalid` | igual | Faker `es_CL`, `@example.test` (el inventario §3.2 acordó `@demo.invalid`) |
| 10 | Base de datos | «Islas con `db: postgres`» | igual | «Postgres por omisión», tests en ambos |
| 11 | Receptor de un tercero | `man_visitas.recibido_por` | `dis_entregas.recibido_por` | no aplica |
| 12 | Notas | `man_notas`, cifradas, solo inserción | `dis_notas`, igual | dos tablas (`sop_mensajes`, `sop_notas_internas`) |
| 13 | Estados terminales | `finales` declarados | `entregado` es final pero admite cobros | `cerrado` «final salvo reabrir» (un final con transición de salida no es final) |
| 14 | Idioma de columnas | español, timestamps sin nombrar | español | español pero `created_at/updated_at` explícitos |
| 15 | Fuente D1 | la pide | la pide | no la pide |

### 5.2 Con la spec de piezas comunes

1. **Contrato ARCOP desfasado.** Las tres citan `PropagaSupresion` (Anexo B P5) y piden `AportaDatosDelTitular`/`EvaluaSupresion`. PC ya lo reemplazó por `FuenteDeDatosDelCliente` (Anexo C V4).
2. **`history[]`** a `com_transiciones`: PC Anexo D P-7 dice que no.
3. **Roles frente a habilidades.** PC Anexo D P-11: las piezas declaran Gates (`documentos.emitir`, `caja.cobrar`, `inventario.ajustar`…) que la vertical asigna a `owner` y `manager` de U2. Ninguna spec dice qué habilidades reciben `bodeguero`, `vendedor` o `tecnico`. Ejemplo: el bodeguero «recibe compras y ajusta stock» → necesita `inventario.recibir` e `inventario.ajustar`.
4. **Distribuidora P-4 y P-10 y soporte PCS-6 ya están resueltos** en los anexos de PC.
5. **Nombres:** `Caja::pagado` (DIS) frente a `Caja::pagadoNeto`; `Impreso::pdf` (SOP) frente a `Impresor::pdf`; `Numerador` (MAN) frente a `Secuencia` (SOP).
6. **Mantenciones usa `Agenda::liberar` y «agendar»**, que PC no define; PC expone `Agenda::reservar`.
7. **Máquina de cita.** PC trae una máquina común con `pendiente/confirmada/en_atencion/…`; mantenciones define la suya en `man_visitas` y no dice qué estado lleva la `Cita`.
8. **Soporte marca `documentos` como opcional** pero guarda los datos del emisor ahí (`doc_emisores`).
9. **Distribuidora guarda `dis_pedidos.estado`** además de `Documento.estado`, que según PC §8.2 es «de la máquina de la vertical»: dos columnas de estado para lo mismo. Mantenciones no tiene el problema (su estado es de la visita, no del documento).
10. **Rol `sistema` entregando pedidos** (DIS §4.8, R9): PC lo define para comandos programados, no para un sistema externo. Un courier que mueve estados con rol `sistema` no deja rastro de quién fue.
11. **Las tres dicen «PC es borrador»** y tienen razón: PC cambió el mismo día (commit `71b74c6c`). Deben releer los anexos antes de sellar cualquier plan.
12. **Formato de fecha de la spec:** PC y las tres piden guardarse en `docs/superpowers/specs/`; estas tres están solo en `~/Dev/reports/personal/specs-nucleo/`.

---

## 6. Riesgos de seguridad y de Ley 21.719 que las specs no cubren

### 6.1 Aislamiento e IDOR

1. **Claves foráneas entre módulos sin verificar tenant.** `man_equipos.cliente_id`, `dis_pedidos.cliente_id`, `sop_tickets.cliente_id` y `contacto_id` apuntan a tablas de otro módulo. `TenantScope` filtra lecturas, no valida que el id que llega en un formulario sea del mismo tenant. Falta la regla «toda FK recibida de la petición se resuelve con el modelo bajo scope» y su test. Hoy la isla tiene un solo tenant, pero el modo `membresia` (U7) lo cambia.
2. **Soporte: `contacto_id` de otra empresa.** `sop_tickets.contacto_id` no se valida contra `cliente_id`. Un agente (o el importador) puede crear un ticket del cliente A con un contacto del cliente B, y ese contacto lo verá en el portal. Falta la restricción `contacto.cliente_id = ticket.cliente_id`.
3. **Soporte: quién concede `puede_ver_todos`.** `sop_accesos_portal` da a un contacto acceso a todos los tickets de su empresa. La spec no dice quién lo otorga ni con qué verificación. Un agente engañado por teléfono puede abrirle la empresa entera a un contacto. Debe ser del supervisor, con motivo, y avisar a la empresa.
4. **Soporte: enlace `Customer` ↔ `Contacto`.** PCS-3 no repite la condición de PC V7 (correo verificado y coincidencia única). Sin ella, registrarse con el correo de otro da acceso a sus tickets.
5. **Mantenciones: empresas cliente entre sí.** No hay portal en v1, pero la ficha pública `/e/{token}` muestra `codigo` y `categoria`. `codigo` es texto libre: si el cliente lo usa como «DEPTO-502-GONZALEZ», es PII pública. Falta validar el formato del código o no mostrarlo.
6. **Mantenciones: el técnico ve equipos «por QR con sesión».** Cualquier técnico con una etiqueta ve la ficha de cualquier equipo de cualquier cliente del tenant, con ubicación. No queda claro si es intencional; falta registro de acceso a fichas fuera de sus visitas.
7. **Mantenciones: `/v/{token}` entrega el sha256 del PDF.** No es PII, pero el token impreso no caduca ni se revoca: falta `revocado_en` para informes, como sí lo tienen los equipos.
8. **Distribuidora: `bodeguero` «sin precios ni cobros».** El control está descrito sobre secciones de la ficha («403 sobre la sección»). El PDF de la nota de pedido y la hoja de despacho traen precios y totales; la spec no dice que el bodeguero no pueda descargarlos. Con Livewire, además, las propiedades públicas viajan al navegador aunque no se pinten.
9. **Distribuidora: carteras apagadas por omisión** (D-6): todo vendedor ve cupo, deuda y precios especiales de todos los clientes. Para un módulo cuyo riesgo principal es la cartera (R6), el valor por omisión debería ser el restrictivo.
10. **Distribuidora: `PlanificadorDeDespacho` y R9.** Un tercero que llama a `entregar` necesita autenticación propia, idempotencia y límite al conjunto de pedidos que planificó. No está.
11. **Colas y outbox sin tenant en el job.** Los jobs de `com_outbox` y `soporte:sla` corren fuera de una petición: con `TenantFijo` funciona; con `membresia`, un job sin tenant devuelve 0 filas o, peor, usa el de otro. Las specs no fijan que cada job lleve y restaure su tenant.
12. **Tabla `sop_sla_tramos`, `sop_feriados`, `man_plantilla_puntos`, `man_visita_puntos`, `man_materiales`** se listan sin `tenant_id` explícito en la definición (las hijas `cascade`). PC §4 exige `tenant_id` en cada tabla; la RLS de Postgres lo necesita en todas.

### 6.2 Datos personales sin cifrar o mal tratados

1. **Nombre del técnico y del agente en claro.** `age_recursos.nombre` (PC §8.5) y `sop_agentes.nombre_visible` no se cifran, y el nombre del técnico se imprime en un PDF inmutable. Son datos de trabajadores. Falta decidir cifrado y qué pasa con el PDF cuando el ex trabajador pide supresión: la spec de mantenciones anonimiza `man_tecnicos` pero no los informes emitidos.
2. **PDF emitidos frente a supresión.** Las specs dicen que el informe o la nota «conserva la instantánea seudonimizada». Lo seudonimizable es la columna `instantanea_cliente`; el **archivo PDF ya generado** tiene el nombre, la dirección y (en mantenciones) fotos y el nombre de quien recibió. Nadie dice si el PDF se regenera, se borra o se conserva con `pdf_sha256` inválido. PC D2 tampoco. Es el hueco más grande de las tres.
3. **`history[]` importado con nombres** hacia `com_transiciones`, que no se purga (§3, punto 5).
4. **Fotos de mantenciones dentro del PDF** se conservan 5 años aunque la foto original se borre a los 30 días o tras suprimir.
5. **`dis_entregas.comprobante`, `sop_mensajes.referencia`, `sop_tickets.numero`, `zona`** se declaran «no PII» y van en claro, pero son texto libre: nada impide escribir un nombre o un teléfono. Falta validación de formato o cifrado.
6. **`sop_articulos.cuerpo` en claro** con visibilidad `clientes`: un agente puede pegar un caso real. La spec solo «advierte en la UI»; el `DetectorDeSecretos` no se aplica a los artículos.
7. **Adjuntos de soporte sin cifrado de aplicación ni antivirus** (lo reconoce como R-2), y pueden contener cédulas, liquidaciones o bases de clientes de la pyme. Para el primer uso real (la mesa de Hefesto) es un riesgo aceptado sin que nadie lo haya aceptado.
8. **Deuda de personas naturales** (distribuidora): los montos van en claro unidos por `cliente_id`. La spec lo justifica, pero no trata los datos de obligaciones económicas como categoría con reglas propias en la Ley 21.719 ni cita la norma. **Requiere revisión legal**; no lo afirmo como incumplimiento.
9. **Proveedor persona natural:** distribuidora lo delega en «la pieza»; PC §8.4 cifra solo el `rut` del proveedor: `nombre`, `correo`, `telefono` y `contacto` quedan en claro.
10. **IP en throttles** (`/e/{token}`, portal de soporte «por IP hasheada»): PC §6.1-6 exige base legal escrita, `BlindIndex` con clave y purga a 90 días. Ninguna spec lo declara.

### 6.3 Exportación y supresión

1. **Los vetos no tienen salida.** Mantenciones (visitas abiertas), distribuidora (saldo pendiente) y soporte (contrato vigente) rechazan la supresión. Un cliente moroso de la distribuidora no puede ser suprimido nunca. Falta: plazo máximo del veto, bloqueo del tratamiento mientras dura (dato conservado pero no usado) y respuesta formal al titular con el motivo. `hefesto-laravel-shared` v0.1.0 trae `Privacidad/Bloqueos.php` y `Ciclo/PreviaDeSupresion.php`, que parecen servir para esto; no los leí.
2. **Titulares que no son clientes:** contacto de empresa, quien recibe una visita o una entrega, terceros mencionados en un ticket, conductor. No hay forma de buscarlos (nombre cifrado sin índice) ni de exportarles o suprimirles nada. Mantenciones lo admite a medias («se exporta lo enlazado por id»).
3. **Exportación de soporte y secretos.** La exportación entrega mensajes completos; si un mensaje contiene datos de otra persona (otro contacto de la misma empresa escribió en el ticket), se entregan al solicitante. Falta filtrar por autor.
4. **Notas internas fuera de la exportación** (R-5): decisión con efecto legal tomada por omisión; necesita abogado antes de F4.
5. **Oposición y rectificación:** ninguna spec dice cómo se rectifica un dato copiado en una instantánea emitida (dirección de entrega equivocada en un pedido ya confirmado).
6. **Supresión parcial en soporte:** «los mensajes del titular pasan a [suprimido]», pero las respuestas del agente que citan al titular quedan.
7. **Encargo de tratamiento.** Cuando el módulo se venda a una pyme, la pyme es responsable y Hefesto encargado. Solo soporte lo menciona (§8.1). Mantenciones y distribuidora no dicen quién responde una solicitud ARCOP ni dónde queda el contrato de encargo.
8. **Origen sin borrar** tras migrar (§3, punto 8): el estado JSON en Supabase o D1 sigue con toda la PII en claro y una contraseña compartida.
9. **Prueba (c) de PC §6.1-7** («tras la supresión, ni la fila ni las fuentes devuelven el valor original») no está en los criterios de aceptación de ninguna de las tres con ese alcance: las tres prueban «textos nulos», no que el PDF, las fotos, `com_transiciones` y `activity_log` queden limpios.

### 6.4 Otros

1. **App de terreno fuera de VPN** (MAN D-5): única superficie de staff expuesta, sobre un guard que no existe. Si se construye antes de que la plataforma lo dé, será un guard hecho a mano.
2. **`--forzar-demo` en producción** (MAN y DIS §10.2): un comando que siembra datos en producción con una bandera. Debería exigir además que el tenant esté marcado como demo en base.
3. **`--emitir-informes` del importador** (MAN D-15) emite documentos con fecha pasada: rompe la idea de que `emitido_en` es el momento real y permite fabricar informes con fecha anterior. Debe quedar marcado `origen=importado` en el PDF.
4. **CSV de cobranza** (DIS): escapa fórmulas, pero no dice quién puede exportar ni que la exportación quede en `activity_log`.
5. **`DetectorDeSecretos`** con casilla «no es un secreto, enviar igual»: el valor detectado no debe ir al log ni al mensaje de error; la spec no lo dice.

---

## 7. Lo que no hice

- No ejecuté ninguna suite ni el validador de máquinas; las tareas de §4 son estimación por lectura.
- No leí completos los `domain.ts` ni `page.tsx`: las reglas M1–M20 y D1–D21 las tomo de las specs.
- No leí los planes sellados de PC (`.superpowers/minimax/nucleo-*`), solo comprobé que existen: pueden resolver ya algún pedido.
- No abrí los `seed/*.state.json`: los conteos son los que declaran las specs.
- No leí `Bloqueos.php` ni `PreviaDeSupresion.php` de `hefesto-laravel-shared`.
- Las afirmaciones legales (plazos, alcance del derecho de acceso, datos de deuda) quedan como preguntas para un abogado.
