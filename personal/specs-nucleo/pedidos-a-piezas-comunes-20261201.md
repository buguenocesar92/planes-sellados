# Pedidos de mantenciones, distribuidora y soporte a las piezas comunes (01-dic-2026)

Entidad: Hefesto. Solo lectura. Fuentes: las tres specs de `~/Dev/reports/personal/specs-nucleo/2026-12-01-modulo-{mantenciones,distribuidora,soporte}-design.md`
y la spec de piezas comunes (**PC**) `~/ai-worktrees/hefesto-piezas-comunes/docs/superpowers/specs/2026-12-01-nucleo-piezas-comunes-design.md`
en su commit `71b74c6c` (incluye anexos A–D y D1–D4 resueltas).

## Resumen

1. Las tres specs hacen **26 pedidos explícitos** (mantenciones 10, distribuidora 10, soporte 6), que son **21 distintos** al quitar repetidos.
2. **Ya cubiertos por PC: 3** (DIS P-4 anulación por transición, DIS P-10 medios por destino, SOP PCS-6 PDF sin `Documento`). Los autores no vieron los anexos B–D.
3. **Cubiertos a medias: 6** (4 distintos): QR de verificación, documento sin cobro, modelo de reserva de stock y el punto de extensión ARCOP (pedido tres veces).
4. **Nuevos: 17** (14 distintos). Los que más pesan: secuencia fuera de `documentos`, reserva atómica y `consumirReserva`, deuda agregada para el cupo, cuenta U7 de un contacto, pieza de archivos, recurso sin jornada.
5. Además hay **9 pedidos implícitos**: cosas que las specs dan por hechas y PC no define o definió distinto (§12).
6. **Bloquean mantenciones:** `comun`, `clientes`, `agenda` (sin plan sellado todavía) y MAN P-1 para F1; `documentos` para F3; `importador` + MAN P-9 para F4; MAN P-6, P-10 y la decisión del frente para F5.
7. **Bloquean distribuidora:** `comun`, `clientes`, `articulos`, `documentos`, `inventario` y DIS P-1/P-3 (modelo de reserva y consumo) para F1; `caja` para F2; `importador` para F3.
8. **Bloquean soporte:** solo `comun` y `clientes` para F1 (PCS-2 tiene salida propia); U7 + PCS-3 para F4; `importador` para F5. Es el módulo menos bloqueado.
9. **Incompatibilidades reales entre módulos: 4**, todas por configuración global por instalación: costeo de inventario, estados de cita que bloquean, cupo de crédito único y efectivo sin sesión por clase (§11).
10. PC tiene planes en `.superpowers/minimax/` para `nucleo-comun`, `nucleo-clientes`, `nucleo-articulos-documentos`, `nucleo-caja` y `nucleo-inventario`. **No hay plan de `agenda` ni de `importador`**, y no existe aún `presets/modulos/` en ese worktree.

Claves: **MAN** mantenciones (§5.7), **DIS** distribuidora (§5.8), **SOP** soporte (§5.6). Estado: **Cubierto**, **Parcial**, **Nuevo**.

---

## 1. `comun`

| Pedido | Contrato que se necesita | Quién / origen | ¿PC lo cubre? | Nota |
|---|---|---|---|---|
| Secuencia correlativa fuera de `documentos` | `Secuencia::siguiente(string $tipo): int` por tenant y tipo, `lockForUpdate` en la transacción de quien llama, sin repetir bajo concurrencia; `fijarSiguiente(tipo, n)` que rechaza `n ≤ máximo usado` | MAN P-1 (visita ≥ 3001, se numera **al agendar**); SOP PCS-2 (`TK-n`, se numera al crear) | **Nuevo.** PC §8.2 solo tiene `doc_secuencias`, que asigna al emitir un `Documento`; Anexo D P-4 da `Documentos::fijarSiguiente` pero no un `siguiente()` público | Mismo pedido con dos nombres (`Numerador`, `Secuencia`). Conviene una sola tabla `com_secuencias` y que `doc_secuencias` la use. «Sin huecos» no aplica igual: una visita cancelada o un ticket descartado conservan su número. Salida si no se acepta: tabla propia en cada módulo (trivial) |
| Calendario hábil | `CalendarioHabil` (horario semanal, feriados por tenant) y `MinutosHabiles::entre(a, b): int` / `sumar(desde, minutos): CarbonImmutable`, puras, correctas en cambio de hora | SOP PCS-1 | **Nuevo** | Soporte lo implementa en su namespace si no se acepta (`sop_calendarios`, `sop_feriados`). No bloquea. `agenda` tiene `Jornada` por recurso, que es otro concepto: no unificar a la fuerza |
| Almacén de archivos | Ver §9 | MAN P-5, SOP PCS-5 | **Nuevo** | |
| Extensión ARCOP por vertical | Ver §2 | MAN P-7, DIS P-9, SOP PCS-4 | **Parcial** | |

Uso sin pedido (ya está en PC §5): tenant, `Dinero`, `Cantidad`, `com_transiciones`, reloj, `com_solicitudes`, `com_outbox`, `BuscaTitularesCompuesto`.

## 2. `clientes` (Cliente, Contacto, ARCOP, cupo)

| Pedido | Contrato | Quién / origen | ¿PC lo cubre? | Nota |
|---|---|---|---|---|
| Exportar y vetar por vertical | `AportaDatosDelTitular` (bloque de datos del titular por módulo) y `EvaluaSupresion` (veto con motivo antes de suprimir) | MAN P-7, DIS P-9, SOP PCS-4 (los tres citan «P-3 de reservas») | **Parcial.** Anexo C V4: `FuenteDeDatosDelCliente { clave(); exportar(Cliente): array; suprimir(Cliente, string $fundamento): void }`, registrada con `Clientes::registrarFuente()`; reemplaza a `PropagaSupresion` (Anexo B P5). Cubre exportar y propagar. **No define el veto**: hoy solo se consigue lanzando dentro de `suprimir`, que revierte la transacción pero no devuelve un motivo legible antes de empezar | Falta agregar `puedeSuprimir(Cliente): ?string` (o equivalente). Los tres vetos son compatibles: mantenciones (visitas abiertas), distribuidora (saldo o pedidos en curso), soporte (tickets activos o contrato vigente) |
| Titulares que no son `Cliente` | Exportación y supresión para un `Contacto` (persona de la empresa) y para terceros (quien recibe una visita o una entrega) | MAN §8.4, SOP §8.5 (implícito) | **Nuevo.** `FuenteDeDatosDelCliente` recibe solo `Cliente`; `Contacto` no implementa `TitularDeDatos` en PC §6 | Sin esto, el contacto de una empresa no puede ejercer sus derechos por separado de la empresa |
| Cuenta U7 de un contacto | `Contacto.customer_id` nullable, `unique(tenant_id, customer_id)`; resolutor `SolicitanteDelPortal` (`Customer` → `Cliente` o `Contacto`) | SOP PCS-3 | **Nuevo.** Anexo C V7 solo enlaza `Cliente ↔ Customer` | Bloquea F4 de soporte para clientes empresa. Debe heredar la regla de V7: nunca enlazar con correo sin verificar |
| Deuda agregada para el cupo | `ConsultaDeDeuda` extensible: cada vertical aporta su deuda; `limite_credito` se compara con fiado + aportes, con `lockForUpdate` sobre el cliente | DIS P-5 | **Nuevo.** PC §6: `LimiteDeCreditoExcedido` mira solo `cli_movimientos_cuenta` | Sin esto hay dos cupos independientes (DIS R2). Ver §11-C |

## 3. Máquinas de estado e historial

| Pedido | Contrato | Quién / origen | ¿PC lo cubre? | Nota |
|---|---|---|---|---|
| Cambios que no son transición en el historial | Registrar asignación, prioridad y categoría en `com_transiciones` con `desde = hacia` | SOP §4.4 (implícito) | **Nuevo.** PC §5 define la tabla como listener de `StateTransitioned` | Si `comun` no lo admite, van a `activity_log` sin PII. Hay que decidir uno |
| Rol `sistema` | Transiciones desde comandos programados | SOP §4.5, DIS §4.8, MAN §4.6 | **Cubierto.** Anexo B P9 | |
| `history[]` importado | Las tres specs lo mandan a `com_transiciones` con `actor_rol='importado'` | MAN §10.1, DIS §10.1, SOP §10.1 | **Contradice a PC.** Anexo D P-7: el importador **no** escribe `history[]` en `com_transiciones`; va a las notas de la vertical | Corregir en las tres specs: destino `man_notas`, `dis_notas`, y en soporte una tabla o nota equivalente |

No hay pedidos sobre el formato `hefesto.statemachine/v1`. Las tres usan `stateMachinePayload()` calculado y motivo mínimo de 10 caracteres del crate.

## 4. `importador`

| Pedido | Contrato | Quién / origen | ¿PC lo cubre? | Nota |
|---|---|---|---|---|
| Fuente D1 de ChatGPT Sites | `FilaD1Sites`: fila `<app>(owner, data, revision)` con `data` como texto JSON | MAN P-8, DIS P-8 | **Nuevo.** PC §7 trae `FilaSupabase`, `ArchivoDeRespaldo`, `TallerV2`, `PosStores` | Soporte no lo pide y su MVP también tiene D1 (`db/schema.ts:2`). No bloquea: el respaldo descargado entra por `ArchivoDeRespaldo` |
| Saltar jornada y pasado al importar | Modo de `agenda` solo para el importador: acepta citas pasadas y fuera de jornada; el traslape entre abiertas se sigue validando | MAN P-9 | **Nuevo** | Bloquea importar visitas (F4). Es un pedido a `agenda`, se anota aquí porque lo dispara el importador |
| Cobros importados sin sesión | `origen=importado`, `sesion_caja_id` null, fuera de cuadratura | DIS §5.5 | **Cubierto.** Anexo B P10 | |
| RUT inválido | Rechazo, o `--rut-invalido=prospecto` | DIS §10.1 | **Cubierto.** Anexo B P6 | |
| Orden entre mapeadores | `dependeDe()` | las tres (implícito) | **Cubierto.** Anexo D P-8 | Las specs no lo declaran; cada mapeador debe hacerlo |
| Existencia inicial importada | Movimiento `conteo` con motivo «Importado» en vez de reproducir `movements[]` | DIS §10.1 | **Parcial.** PC §7 mapea `movements` → movimiento de stock; distribuidora decide no usar ese mapeador | Hay que poder desactivar el mapeador común de `movements` por formato |

## 5. `articulos` (catálogo con IVA)

| Pedido | Contrato | Quién / origen | ¿PC lo cubre? | Nota |
|---|---|---|---|---|
| Hook de precio | `ResuelvePrecio` registrable que `documentos` llama al agregar una línea; la vertical registra el suyo (listas) | DIS P-7 | **Nuevo** | No bloquea: `PrecioPara::calcular` arma la línea en la Action. Riesgo si no existe: un recurso Filament genérico de documentos agrega líneas saltándose la lista |
| Listas de precio por cliente | Quedan en la vertical | DIS §4.3 | **Cubierto por exclusión.** PC §8.1 y §10 las dejan fuera | |

## 6. `documentos` (numeración, PDF, QR)

| Pedido | Contrato | Quién / origen | ¿PC lo cubre? | Nota |
|---|---|---|---|---|
| Anular sin documento de anulación | Tipo no tributario cuya anulación es la transición de la vertical, con guarda «sin cobros» | DIS P-4 | **Cubierto.** Anexo D P-1: `Documentos::registrarTipo($tipo, TipoDeDocumento)` con `tributario=false` y `anulacion='transicion'`, guarda `pagado_neto == 0` | La spec de distribuidora lo deja «sin verificar»; puede cerrarse |
| PDF sin `Documento` | PDF con marca del tenant sin número ni totales | SOP PCS-6 | **Cubierto.** Anexo C V5: `Impresor::pdf(string $vista, array $datos, ?string $urlQr = null): PdfGenerado{bytes, sha256}` y `ArchivoEmitido` (`doc_archivos`) para archivar inmutable | El nombre es `Impresor`, no `Impreso`. También sirve para la hoja de etiquetas QR de mantenciones (§4.8) |
| Documento sin cobro y sin totales impresos | Tipo que no admite cobros y cuya vista no muestra totales | MAN P-4 | **Parcial.** `Cobrable::admiteCobro()` puede devolver siempre `false` (Anexo B P2) y la vista es sobrescribible (PC §8.2). No hay opción declarada en `TipoDeDocumento` | Riesgo no tratado: `emitir()` publica `documento.emitido {total}` (PC §8.2) y R2 podría tomar un informe de visita por una venta. Falta que el evento lleve `tributario=false` o que el tipo pueda no publicarlo |
| QR de verificación que no caduca | URL `/v/{token}` con token de 32 bytes, solo su sha256 en base, página sin PII | MAN P-3 | **Parcial.** PC §8.2 ofrece QR «hacia una URL firmada de verificación»; `Impresor::pdf` acepta `$urlQr` arbitraria | Mantenciones puede generar su token y pasarlo. Para que no se reimplemente en taller y arriendos, conviene que `documentos` traiga `doc_verificaciones(token_hash, documento_id, revocado_en)` |
| Costo en la línea | `LineaDocumento.costo_unitario` copiado, no impreso | DIS P-6 | **Nuevo.** PC §8.2 no lo trae | Salida: tabla `dis_costos_linea` 1:1. Si se agrega, ocultarlo de toda vista y Data class de cliente |
| dompdf sin recursos remotos ni PHP | `isRemoteEnabled=false`, `isPhpEnabled=false`, imágenes solo desde disco privado | MAN §4.7 y §7.1, DIS §7 (citan «PC-7 del taller») | **No figura en PC** | Pedido implícito. Debe quedar como requisito de `Impresor`, con test |
| Emisor por tenant | Datos del negocio impresos | las tres (`settings`) | **Cubierto.** Anexo D P-10 `doc_emisores` | Soporte depende de `documentos` solo como opcional: si no lo instala, no tiene dónde guardar el emisor |
| Vista previa | `Documento::vistaPrevia()` | MAN §5.4, §7.4 | **Cubierto.** Anexo B P4 | No lleva hash; mantenciones quiere guardar el sha256 del borrador mostrado: lo calcula ella |
| Fijar numeración al importar | `fijarSiguiente` | DIS §5.4 | **Cubierto.** Anexo D P-4 | |

## 7. `caja` (pagos)

| Pedido | Contrato | Quién / origen | ¿PC lo cubre? | Nota |
|---|---|---|---|---|
| Medios por tipo de documento | Quitar `credito_cliente` para el tipo `pedido` | DIS P-10 | **Cubierto con un hueco.** Anexo B P3: `Cobrable::mediosPermitidos()` y `MedioNoPermitido` | `Documento` es la clase que implementa `Cobrable` para todos los tipos: falta decir que delega en `TipoDeDocumento`. Ver §11-D |
| Anular cobro mal ingresado | Registro `tipo=anulacion` con motivo | DIS §4.7 | **Cubierto.** Anexo B P10 | |
| Pagado neto | `Caja::pagadoNeto(Cobrable)` | DIS §4.5 (lo llama `Caja::pagado`) | **Cubierto.** Anexo D P-5 | Corregir el nombre en la spec |

Mantenciones y soporte no usan `caja`.

## 8. `inventario`

| Pedido | Contrato | Quién / origen | ¿PC lo cubre? | Nota |
|---|---|---|---|---|
| Modelo de reserva | Columna `reservado` por existencia; disponible = físico − reservado; idempotencia por `(ref, articulo)` | DIS P-1 | **Parcial.** PC §8.4 nombra `Inventario::reservar/liberar`, liberación idempotente y restitución única; no define columnas ni disponible | Bloquea F1 de distribuidora. Mismo pedido PC-3 del taller |
| Reserva multilínea atómica | `reservarTodo(list<[articulo, cantidad]>, ref)`: falla entera y devuelve la lista de faltantes | DIS P-2 | **Nuevo** | La atomicidad la da la transacción de la vertical; lo que falta de verdad es la lista de faltantes y un solo `SELECT … FOR UPDATE` por lote (DIS §9.2). Orden de candados por `articulo_id` ascendente: debe fijarlo la pieza, no cada vertical |
| Consumir reserva | `consumirReserva(ref)`: movimiento `venta` negativo con costo según costeo, apaga la reserva, sin doble descuento | DIS P-3 | **Nuevo** | Bloquea `despachar` |
| Costeo `ultimo` | `config('inventario.costeo')` | DIS §4.6 | **Cubierto**, pero global. Ver §11-A | |

## 9. Archivos (pieza que PC no tiene)

| Pedido | Contrato | Quién / origen | ¿PC lo cubre? | Nota |
|---|---|---|---|---|
| Imágenes de terreno | Pieza `archivos`: `DecodificadorAcotado::preparar` (re-codifica, quita EXIF/GPS, sha256), disco privado, miniatura, tope por dueño, URL temporal firmada | MAN P-5 (segunda vertical tras taller PC-4) | **Nuevo** | Salida: `man_fotos` copia el patrón de `tal_fotos` |
| Adjuntos genéricos | `AlmacenDeAdjuntos` en `comun`: disco privado, MIME por contenido, sha256 verificado al servir, URL firmada corta que **vuelve a comprobar la policy**, gancho `EscanerDeAdjuntos`, cifrado en reposo opcional | SOP PCS-5 | **Nuevo** | Salida: lo implementa soporte |

Los dos pedidos son la misma pieza con dos perfiles y no chocan: perfil **imagen** (re-codificar siempre) y perfil **adjunto** (PDF, TXT, CSV: no se re-codifican, se valida MIME y se sirve como descarga). Difieren en el lugar (`archivos` nueva frente a `comun`): decidir uno. Recomendación: módulo `archivos` propio, porque `comun` es dependencia de todo y no debe arrastrar GD.

## 10. `agenda`

| Pedido | Contrato | Quién / origen | ¿PC lo cubre? | Nota |
|---|---|---|---|---|
| Recurso sin jornada | `Recurso.sin_jornada` (o jornada opcional): valida solo traslape y que termine el mismo día | MAN P-2 | **Nuevo.** PC §8.5 exige que la cita caiga dentro de la jornada | Salida prevista (D-4): jornada 00:00–23:59 los 7 días. No bloquea |
| Liberar una cita | `Agenda::liberar(Cita)` al cerrar o cancelar | MAN §4.4, §4.5 (implícito) | **No figura.** PC solo expone `Agenda::reservar(SolicitudDeReserva)` y `Disponibilidad` (Anexo C V3); la ocupación depende del estado de la cita | Falta definir si liberar es una transición de la máquina de cita o un método |
| Estados que ocupan | `programada`, `en_curso` | MAN §4.4 | **Parcial.** Anexo C V1: `config('agenda.estados_que_bloquean')` y `config('agenda.maquina_cita')`, globales | Ver §11-B |
| Bypass para el importador | Ver §4 | MAN P-9 | **Nuevo** | |

`agenda` no tiene plan sellado en el worktree de PC. Es la dependencia más lejana de mantenciones.

## 11. Incompatibilidades entre módulos

Todas vienen de que PC configura por instalación (`config()`), y una isla puede tener varias verticales.

- **A. Costeo de inventario.** Distribuidora necesita `ultimo` (D17); POS usa `promedio_ponderado` (PC §8.4). `config('inventario.costeo')` es uno solo. La propia spec de distribuidora justifica el enfoque B con «el POS y la distribuidora del mismo negocio verían dos stocks» (§3): en ese caso, uno de los dos queda con el costo mal. Hay que elegir: costeo por tenant aceptando que distribuidora cambie de regla, o costeo por artículo o bodega.
- **B. Estados de cita y máquina de cita.** Mantenciones ocupa con `programada`/`en_curso`; PC trae por omisión `pendiente`, `confirmada`, `en_atencion` y permite reemplazar **la máquina entera** por config. Veterinaria, reservas y mantenciones en la misma isla no pueden tener cada una su máquina. Mantenciones además tiene máquina propia en `man_visitas.estado`: falta decir qué estado lleva la `Cita` 1:1 y quién la mueve. Propuesta: la `Cita` usa la máquina común y cada vertical traduce (`programada→confirmada`, `en_curso→en_atencion`, `completada|observada→completada`).
- **C. Cupo de crédito.** PC: `limite_credito` es el tope del fiado (POS). Distribuidora lo usa como cupo del crédito comercial y además prohíbe `credito_cliente` (D-5). Sin DIS P-5, el mismo campo significa dos cosas y un cliente puede deber dos veces el cupo.
- **D. Efectivo sin sesión y medios por tipo.** Anexo D P-6 autoriza efectivo sin sesión por **clase** `Cobrable`; Anexo B P3 da medios por `Cobrable`. Como todos los tipos (`cotizacion`, `venta`, `pedido`, `informe_visita`) son la clase `Documento`, no se puede autorizar a cotizaciones y negar a pedidos. Distribuidora lo sufre (R5: cobro contra entrega). Debe resolverse por `TipoDeDocumento`.

No son incompatibles, pero conviene unificarlos: la secuencia (MAN P-1 + SOP PCS-2), los archivos (MAN P-5 + SOP PCS-5) y el veto ARCOP (tres veces).

## 12. Pedidos implícitos (no numerados en las specs)

1. `Agenda::liberar` y traducción de estados de cita (MAN).
2. dompdf endurecido en `Impresor` (MAN, DIS).
3. `documento.emitido` que distinga tipos no tributarios (MAN, DIS).
4. Titulares que no son `Cliente`: contactos y receptores (MAN, DIS, SOP).
5. `com_transiciones` para cambios sin transición (SOP).
6. Desactivar el mapeador común de `movements` por formato (DIS).
7. Rol operativo ligado a `Recurso`, hoy tres nombres: `tecnico`, `profesional`, `mecanico` (MAN R7). PC Anexo D P-11 declara **habilidades (Gates)** asignadas a `owner` y `manager` de U2, no roles; ninguna de las tres specs declara sus habilidades con ese esquema.
8. U1 debe aceptar un `Customer` de U7 como destinatario (SOP §5.4). No es de PC; es de U1.
9. Guard de staff fuera de VPN con MFA (MAN P-10) y componentes React del kit (MAN P-6). No son de PC; son de plataforma y de `hefesto/laravel-ui`.

## 13. Qué pedirle a la sesión de piezas comunes, en orden

1. Responder el veto ARCOP y los titulares que no son `Cliente` (afecta a las tres y al plan `nucleo-clientes`, que ya está escrito).
2. `com_secuencias` en `comun` (afecta al plan `nucleo-comun`, también escrito).
3. Modelo de reserva, `reservarTodo` y `consumirReserva` en `nucleo-inventario`.
4. Resolver A–D de §11 antes de sellar `caja`, `inventario` y `agenda`.
5. `Contacto.customer_id` (PCS-3), junto con V7.
6. Decidir dónde vive la pieza de archivos.
7. Escribir los planes de `agenda` e `importador`, que hoy no existen.
