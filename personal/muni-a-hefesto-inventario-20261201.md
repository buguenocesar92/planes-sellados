# Inventario muni → Hefesto (sala limpia, multimunicipio): priorización

Fecha: 2026-12-01 · Alcance: solo lectura de `~/Dev/muni` (disco local), fichas de la bóveda `02-Muni-Graneros`,
`~/Dev/personal/hefesto-scaffold` (`origin/develop` en `a62d497a` y ramas locales) y paquetes `hefesto-laravel-*`.
No se leyeron `.env`, semillas con datos, planillas ni volcados. Sin código ni textos institucionales copiados.

Convenciones: **[V]** verificado en archivos (README, `composer.json`, modelos, rutas, `config/`, git log local);
**[I]** inferido. Tamaños de reescritura **sobre el núcleo Hefesto ya existente**: S ≤ 3 días, M 1–2 semanas,
L ≥ 3 semanas. «Acoplamiento» = archivos de `app/`, `config/` y vistas que nombran a la comuna (conteo bruto [V]).

> Aviso de método: las fichas de la bóveda de `inventario-graneros`, `dispositivos-graneros` y `ferias-api-graneros`
> están mal compiladas (muestran el texto del scaffold, no el del sistema). Se corrigió leyendo el repo: el README de
> `inventario-graneros` en `origin/develop`, la spec de `dispositivos-graneros` y el catálogo de rutas de
> `ferias-api-graneros` [V]. Conviene arreglar `obsidian:sync` para esos tres.

---

## 1. Piezas del núcleo Hefesto disponibles hoy

| Pieza | Dónde | Estado |
|---|---|---|
| Panel Filament 5 SPA + Shield + onboarding + ARCOP + CSP + `EncryptedSeguro` + PWA | preset `completo` del scaffold | `develop` [V] |
| Modelo `Persona` + `PersonaResolver` | `app/Models`, `app/Services/PersonaResolver` | `develop` [V] |
| API headless con tokens y outbox | `app/Services/HeadlessApi` | `develop` [V] |
| PWA de terreno offline (cola, cifrado local, service worker) | preset `terreno` | `develop` [V] |
| App pública React / Astro | presets `inertia-react`, `astro-react` | `develop` [V] |
| Microservicios Python / Polars / Go | presets `python-fastapi`, `polars`, `go-gateway` | `develop` [V] |
| RUT, IVA, DTE, índices (UF), checkout | crate `core-rs/hefesto-chile` (+ Wasm) | `develop` [V] |
| Máquina de estados | crate `core-rs/hefesto-statemachine`; PHP/Filament en ramas locales `feature/sm-php`, `feature/sm-filament` | Rust en `develop`, PHP sin integrar [V] |
| Motor declarativo (TypeSpec → manifiesto UI → validador) | `origin/feature/motor-declarativo` | **no** en `develop` [V] |
| Módulo de requerimientos | `origin/feature/requerimientos-spec` (spec) | spec, sin integrar [V] |
| Shared (RUT, auditoría, privacidad, correo, SSO, imagen), MFA, acceso, ARCOP, candados, UI, onboarding, centinela, panel-base | `~/Dev/personal/hefesto-laravel-*` | v0.1.0, sala limpia [V] |
| Firma/sello de documentos | `~/Dev/personal/hefesto-signudoc` | v0.9.2, app aparte [V] |
| Anonimizador previo a servicios externos | `~/Dev/personal/hefesto-anonimizador` | existe [V nombre], madurez no revisada |

Lo que **no** existe en Hefesto [V por ausencia en `develop`]: multi-tenencia (tenant por municipio), adaptador de
mensajería WhatsApp, antivirus como servicio, bitácora con cadena de hashes, maestro de personas como servicio,
integración con terminales biométricos, ruteo propio (OSRM), pasarela de pago chilena (Webpay/Transbank).
**Multi-tenencia es el bloqueante transversal**: ningún sistema de abajo es «multimunicipio» sin ella. Una sola
pista: `ferias-api-graneros` ya filtra por un identificador de tenant configurable [V].

---

## 2. Inventario por sistema

Columnas: (1) qué resuelve · (2) a quién le sirve · (3) qué parametrizar · (4) tamaño · (5) piezas Hefesto ·
(6) paquetes muni de los que depende hoy · (7) norma sectorial (además de Ley 21.719 y Decreto 1/2015).

### 2.1 Sistemas de negocio (candidatos a producto)

| Sistema | (1) Qué resuelve | (2) Demanda municipal | (3) Específico de la comuna a parametrizar | (4) | (5) Hefesto | (6) Deps muni | (7) Norma sectorial |
|---|---|---|---|---|---|---|---|
| **atencionvecino** | Requerimientos ciudadanos (OIRS): ingreso web con evidencia y ubicación, seguimiento por enlace sin cuenta, derivación entre departamentos con historial, firma de conformidad, acta y respuesta en PDF sellada, mapa, KPIs, exportación, ARCOP, auditoría [V] | **Todas**: toda municipalidad atiende reclamos y solicitudes; la mayoría lo hace con planillas o correo [I] | Árbol de departamentos/oficinas, tipos de requerimiento y plazos; canal WhatsApp (hoy vía servicio de mensajería propio); sello electrónico (servicio de firma propio); geocodificación y capas del mapa; textos del acta. Acoplamiento alto en vistas (43 archivos) [V], pero los servicios externos tienen **adaptadores nulos** [V] | M | Panel, Persona, ARCOP, auditoría, PWA, statemachine (estados de requerimiento), signudoc para sello [V] | laravel-muni-shared, laravel-arcop-panel [V] | Ley 19.880 (plazos y procedimiento) [I]; Ley 19.799 (firma electrónica) [I]; Ley 21.180 (transformación digital) [I]; no confundir con solicitudes de Ley 20.285 [I] |
| **inventario-graneros** | Catastro de bienes muebles por dirección y recinto: alta con correlativo, traslados con historial, acta de entrega, auditoría de salas desde el teléfono con QR/código de barras, OCR de etiquetas con bandeja de discrepancias, telemetría de hardware de PCs, importador de planilla [V, `origin/develop`] | **Todas**: el inventario de bienes es obligación contable de todo servicio público [I] | Formato del correlativo, direcciones y recintos, formato de la planilla de origen del importador, plantilla del acta. Acoplamiento bajo (8 archivos en `main`) [V]. **No está en producción** (`develop`, sin despliegue) [V] | M | Preset `terreno` (PWA offline), `inertia-react`, `python-fastapi` (OCR), Persona, auditoría, MFA [V] | shared, mfa, ui, candados [V] | Normativa contable de la CGR para el sector público (NICSP-CGR) y DL 1.263 [I, verificar] |
| **credenciales-graneros** | Emisión de credenciales de funcionarios contra plantilla, verificación pública por QR sin cuenta (identificador no enumerable), revocación con motivo, trazabilidad [V] | **Todas**; generalizable a credenciales de inspectores, feriantes, voluntarios, permisos [I] | Plantilla visual (escudo, colores), campos mostrados en la verificación pública, estructura de departamentos. Acoplamiento muy bajo (7 archivos) [V] | S | Panel, Persona, auditoría, `hefesto-crypto` para firma del QR [V], landing pública [V] | shared, ui [V] | Ley 19.799 si se pretende valor probatorio [I] |
| **rrhh-graneros** | Gestión de personas: dotación, solicitudes de permisos administrativos y feriados con saldos y topes, calendario, documentos imprimibles, calidad contractual [V] | **Todas** [I]; reemplazo típico de planillas o del módulo de RR.HH. de un ERP municipal [I] | Topes y reglas por calidad contractual, feriados regionales, áreas, **formularios imprimibles con fundamentos legales** (hoy transcritos de un sistema anterior: no reutilizar, ver §4) [V]. Acoplamiento bajo (8 archivos) [V] | M | Panel, Persona, statemachine (aprobaciones), `hefesto-chile` (RUT), MFA [V] | shared, mfa, ui, candados [V] | Ley 18.883 (Estatuto Administrativo de Funcionarios Municipales) [I]; Código del Trabajo para el personal que se rige por él [I]; honorarios [I] |
| **discapacidad-graneros** | Registro de personas con discapacidad, atenciones en mesón, agenda de citas, ayudas técnicas, programas sociales, tutores, historial; dos interfaces (operador y administración) [V] | **Todas** las que tengan oficina de discapacidad [I]; demanda real pero presupuesto bajo [I] | Catálogos (tipos de atención, ayudas, programas), sectores/ubicaciones, integración opcional con servicio de analítica [V]. Acoplamiento medio (32 archivos) [V]. Dato sensible de salud | M | Panel, Persona, ARCOP, `EncryptedSeguro`, auditoría, `polars` (informes) [V] | shared, mfa, ui, candados [V] | Ley 20.422 (igualdad de oportunidades e inclusión) [I]; Registro Nacional de la Discapacidad como fuente externa [I] |
| **control-acceso-graneros** (+ `dahua-bridge`, `dahua-reports`) | Asistencia y control de acceso: consolida marcaciones de terminales de reconocimiento facial, unifica identidad entre equipos, turnos y horarios, feriados, anomalías, reportes programados, tiempo real; puente en la LAN y microservicio de reportes [V] | **Según tamaño**: municipios medianos y grandes con varios edificios [I]; los vendedores de relojes control ya lo ofrecen [I] | **Hardware de una marca concreta** (protocolo del terminal), red LAN/VPN del municipio, reglas de jornada, turnos y feriados, SSO. Acoplamiento bajo en código (13 archivos) pero alto en infraestructura [V] | L | Persona, `python-fastapi`/`polars`, HeadlessApi (ingesta), statemachine [V]; falta un adaptador de hardware genérico | shared, mfa, ui, candados [V] | Ley 18.883 (jornada) [I]; pronunciamientos de CGR y Dirección del Trabajo sobre control biométrico [I, verificar]; biometría = dato sensible |
| **licencias-graneros** | Licencias de conducir en línea: el ciudadano sube documentos desde el celular, OCR y ~20 capas antifraude (biometría facial, reuso de imagen, vida), agenda de exámenes, pagos, apelaciones, restricciones, comprobante con QR, asistente con buscador y LLM local [V] | **Todas las que tengan dirección de tránsito** [I]; alto valor percibido [I] | Proceso diseñado a partir de un **instructivo técnico interno** de la municipalidad [V], horarios y bloques, tipos de trámite, convenios de canje de licencias extranjeras, lugar de examen, pago, certificados. Acoplamiento alto (41 archivos) [V] y dependencia de OCR, biometría, LLM y buscador como servicios aparte [V] | L | Panel, Persona, `python-fastapi` (OCR/forense), `hefesto-chile`, anonimizador, statemachine [V] | shared, ui, candados [V] | Ley 18.290 (Tránsito) y su reglamento de licencias [I, verificar decreto vigente]; Ley 19.799 [I]; biometría = dato sensible |
| **feria-graneros** + **ferias-api-graneros** + **venta-puestos** | Ferias libres en tres piezas: fiscalización en terreno con QR y estado de pago de puestos (Al día/Moroso/Por vencer), rubros, fiscalizadores, pagos en línea en sandbox [V]; API de inscripciones y catálogo de ferias sobre una base heredada en la nube, con filtro por tenant [V]; y un **rescate por ingeniería inversa** del sistema de venta de puestos de un programador anterior [V] | **Según tamaño**: comunas con ferias libres y de temporada [I] | Ordenanza local de ferias, tarifas y derechos, rubros, sectores y topes, calendario, procedencia del feriante, pasarela de pago. Lógica partida en tres repos y una base heredada [V] | L | PWA `terreno`, `hefesto-chile` (checkout, IVA), statemachine, Persona [V]; falta pasarela de pago | shared, ui, candados (feria y ferias-api) [V] | DL 3.063 (Rentas Municipales: derechos y permisos) [I]; ordenanza municipal de ferias [I]; normativa de pagos de la pasarela [I] |
| **seguridad-graneros** (+ variante `seguridad-graneros-mfa`) | CAD de seguridad pública: recepción y despacho de incidentes, mapa con ruteo propio, app de terreno (web y APK) con pasos de procedimiento, rondas, infracciones, pánico, audio y transcripción; denuncia ciudadana con folio; turnos, flota, combustible e inventario del móvil; ingesta desde cámaras; reportes [V] | **Según tamaño**: comunas con dirección de seguridad y patrullaje propio [I]; demanda creciente [I] | Tipos de incidente y procedimientos, callejero y mapa base de la comuna, flota, cámaras, plantillas de cierre, canal WhatsApp. Acoplamiento alto (59 archivos) y tamaño mayor del ecosistema (573 archivos PHP, 693 tests) [V] | L (≥ 8 semanas [I]) | Panel, PWA `terreno`, `inertia-react`, statemachine, Persona, `python-fastapi` [V] | shared, ui, candados [V] | Ley 20.965 (consejos y planes comunales de seguridad pública) [I, verificar]; Ley 18.695 [I]; denuncias y audio = dato sensible |
| **web-graneros** (y su gemelo `paginaweb-graneros`) | Sitio institucional con panel: noticias, concejo y sus documentos, transparencia, trámites, calendario, galería, emergencias, ofertas laborales, biblioteca/préstamos, museo, plan regulador, accesibilidad [V] | **Todas**, pero mercado saturado de plantillas y proveedores [I] | Prácticamente todo el contenido, estructura de menús, organizaciones, concejo. El sistema más acoplado (92 archivos) [V] | L | Preset `astro-react` + `HeadlessApi` + `Sitio` del scaffold [V] | shared, mfa, ui, candados + un paquete de LLM [V] | Ley 20.285 (transparencia activa) [I]; Ley 18.695 (publicidad de actos del concejo) [I]; Ley 21.180 [I] |
| **dispositivos-graneros** | Catálogo privado de aplicaciones Android: inscripción de equipos con consentimiento, canales piloto/estable, publicación con verificación de certificado y versión creciente, descargas firmadas, actualización obligatoria [V] | **Solo algunas** (las que repartan APK propias); sirve más como **infraestructura interna de Hefesto** para distribuir sus apps de terreno [I] | Casi nada: catálogo de aplicaciones y huellas de certificado. Acoplamiento bajo (14 archivos) [V] | S–M | Panel, HeadlessApi, `hefesto-crypto` [V] | shared, mfa, ui, candados [V] | Ley 21.663 (marco de ciberseguridad) si el municipio queda alcanzado [I, verificar] |
| **SIGDOM** | Gestión de la Dirección de Obras: certificados y trámites, patentes, fiscalizaciones, circulares, formularios ministeriales, mapa por rol de propiedad, tableros, auditoría [V] | **Todas** (toda comuna tiene DOM) [I] | Todo: migrado desde planillas de la comuna, capas geográficas locales [V]. Stack Flask, fuera del estándar [V]. **Los 4 commits locales son de otros autores** [V]: no es base utilizable | L | Panel, Persona, statemachine, motor declarativo (formularios) [V/I] | ninguno [V] | DFL 458 (LGUC) y DS 47 (OGUC), circulares DDU [I]; Ley 20.285 [I] |

### 2.2 Servicios de plataforma (`plataforma-graneros`) — piezas de núcleo, no productos

| Servicio | Qué resuelve [V] | Equivalente Hefesto | Tamaño | Nota |
|---|---|---|---|---|
| Maestro de personas + hub | Identidad única de la persona entre sistemas, emisión de credenciales a sistemas consumidores, webhooks | `Persona` + `PersonaResolver` (local, no servicio) [V] | M | Necesario para multimunicipio con varios productos |
| Sello electrónico | Firma Ed25519 y verificación pública | `hefesto-signudoc`, `hefesto-crypto` [V] | S (integrar) | Ya existe del lado Hefesto |
| Mensajería | Envío/recepción por WhatsApp para todos los sistemas | no existe [V] | M | Atención al vecino y seguridad lo usan |
| Antivirus como servicio | Escaneo de cada archivo subido por un vecino | no existe [V] | S | |
| Bitácora de accesos | Solo-agregar, cadena de hashes, servicio-a-servicio | auditoría local de shared [V], sin cadena | S | |
| OCR / analítica / TTS / LLM con guardia | Microservicios sin estado | presets `python-fastapi`, `polars` [V] | — | Reescribir solo si un producto los pide |
| SSO, gestor de secretos, observabilidad, wiki, respaldos | Infraestructura | `infra-contabo` del lado Hefesto [I] | — | No es producto |

### 2.3 Paquetes municipales y herramientas

- **Paquetes** (`laravel-muni-shared`, `-mfa`, `-ui`, `-candados`, `-acceso`, `-onboarding`, `laravel-arcop-panel`,
  `laravel-centinela`, `laravel-panel-base`, `laravel-anonimizacion`, `laravel-rag`): ya tienen contraparte de sala
  limpia `hefesto-laravel-*` v0.1.0 [V], salvo RAG (sin equivalente verificado). No se reescriben: se completan.
  `laravel-muni-ui` y el correo institucional llevan la identidad de la comuna (escudo, paleta) [V]: nunca portar.
- **Herramientas internas, no producto**: `informe-graneros` (formato institucional, no portar), `requerimientos-graneros`
  (Hefesto ya tiene su spec propia de módulo de requerimientos [V]), `demo-engine` (genérico, útil para Hefesto [I]),
  `network_discovery` (mapeo de red por LLDP/CDP; commits mayoritariamente de otro autor [V]: no usar como base),
  `vigilancia-vencimientos` (vigía de TLS/dominios, trivial), `secretos-graneros`, `plane-graneros`, `rescate-*`,
  `manuales-*`, `scaffold-laravel-filament-pwa` (el scaffold municipal: Hefesto ya es la base única).

---

## 3. Orden propuesto

Criterio: menor acoplamiento a la comuna, mayor demanda municipal, menor exposición legal (§4), y cuánto del núcleo
Hefesto ya está hecho. **Paso 0 obligatorio antes de cualquiera**: multi-tenencia en el núcleo (tenant por
municipio, aislamiento de datos, identidad visual por tenant) — sin eso no hay «multimunicipio» [I].

| # | Producto Hefesto | Viene de | Tamaño | Por qué en este lugar |
|---|---|---|---|---|
| 1 | Atención al vecino (OIRS) | atencionvecino | M | Demanda universal, servicios externos ya detrás de adaptadores, el núcleo cubre ARCOP, auditoría, firma y estados. WhatsApp queda como módulo opcional posterior |
| 2 | Inventario de bienes muebles con auditoría en terreno | inventario-graneros | M | Obligación de todos los servicios, acoplamiento bajo, encaja con el preset `terreno`. **Condición**: aclarar el origen de la especificación (§4) |
| 3 | Credenciales verificables por QR | credenciales-graneros | S | Victoria rápida, acoplamiento mínimo, sirve además a ferias e inspección; buen producto de entrada a bajo precio |
| 4 | Permisos y feriados del personal | rrhh-graneros | M | Demanda universal, reglas de Ley 18.883 son comunes a todas las municipalidades; redactar los formularios desde la norma, no desde los del legado |
| 5 | Registro y atención de personas con discapacidad | discapacidad-graneros | M | Dominio estándar (Ley 20.422) y catálogos parametrizables; dato sensible bien resuelto por el núcleo |
| 6 | Asistencia de funcionarios, independiente del hardware | control-acceso-graneros | L | Demanda real pero amarrado a una marca de terminal y a la red del municipio; requiere diseñar un adaptador genérico primero |
| 7 | Ferias libres unificadas (inscripción + venta + fiscalización + pago) | feria + ferias-api | L | Valor alto pero ordenanzas muy locales, lógica partida en tres repos, falta pasarela de pago. **Excluir `venta-puestos` como fuente** |
| 8 | Licencias de conducir en línea | licencias-graneros | L | Muy atractivo pero el más regulado, con biometría y un proceso derivado de un instructivo interno: el de mayor riesgo legal (§4) |
| 9 | CAD de seguridad comunal | seguridad-graneros | L | Producto completo y valioso, pero el más grande y más acoplado al territorio |
| — | Sitio institucional | web-graneros | L | Mercado saturado; dejar como plantilla Astro del scaffold, no como producto |
| — | DOM | SIGDOM | L | Demanda alta, pero el código no es de César y está fuera del stack: si se hace, desde cero con spec propia |

**Contraste con la hipótesis de partida** (atención de vecinos, inventario, control de acceso, discapacidad,
licencias, ferias): se confirman 1, 2 y 5. Se cambia: **control de acceso baja** (hardware y red), **licencias y ferias
bajan** (regulación, fragmentación, riesgo de autoría y un rescate de código ajeno), y **suben credenciales (S) y RR.HH.**
(acoplamiento bajo, demanda universal).

---

## 4. Riesgos legales a resolver por César antes de ofrecer nada

Solo se señalan preguntas; no es opinión jurídica. Requiere abogado.

### 4.1 Titularidad del código y de la especificación (Ley 17.336)

- La Ley 17.336 contiene una regla específica para programas computacionales producidos por dependientes en el
  desempeño de sus funciones, que asigna la titularidad al empleador salvo estipulación escrita en contrario
  [I, verificar artículo y texto vigente]. Pregunta clave: **¿en qué calidad trabajó César en cada sistema?** (planta,
  contrata, honorarios, ninguna) y si su contrato o decreto de nombramiento incluye desarrollo de software entre sus
  funciones. La respuesta puede ser distinta por sistema y por período.
- Señales en los repos [V]: todos los sistemas de §2.1 tienen commits desde cuentas de correo institucionales de la
  municipalidad (en `seguridad-graneros`, la mayoría de los commits no atribuidos a la cuenta personal; también
  `atencionvecino`, `rrhh-graneros`, `network_discovery`), se alojan en una cuenta GitHub de la municipalidad, se
  despliegan en infraestructura municipal y se construyeron con paquetes del ecosistema municipal. Los `composer.json`
  declaran «MIT» (valor heredado del esqueleto de Laravel [I]) sin titular explícito: no resuelve nada y podría
  argumentarse en cualquier sentido.
- **Especificaciones y textos institucionales**: aunque el código se reescriba en sala limpia, la especificación
  funcional puede ser obra de la municipalidad o de sus funcionarios. Casos con evidencia [V]: licencias se diseñó
  sobre un instructivo técnico interno; rrhh contiene formularios con fundamentos legales transcritos de un sistema
  anterior; la bóveda guarda una especificación técnica y planillas del inventario en `02-Muni-Graneros/Documentos/`
  (no se abrieron). La sala limpia debe partir de una spec redactada desde la norma pública y la práctica general, no
  de estos documentos.
- **Código de terceros**: `venta-puestos` reconstruye por ingeniería inversa el sistema de un programador anterior
  [V]; `SIGDOM` y `network_discovery` tienen la mayoría o la totalidad de sus commits de otros autores [V]. Ninguno debe
  usarse ni siquiera como referencia de la sala limpia.
- Bases de datos y contenidos (catálogos, callejeros, procedimientos, plantillas de cierre) también pueden tener
  titular municipal: no exportar ninguno.

### 4.2 Probidad e inhabilidades (Ley 18.575, Ley 19.886, Ley 18.883)

- Ley 18.575, título de probidad administrativa: uso de información a la que se accede por el cargo, uso de bienes,
  horas y recursos del servicio para fines particulares, y actividades particulares que interfieran con el cargo
  [I, verificar artículos]. Riesgo concreto: haber desarrollado o probado código para Hefesto en horario municipal, en
  equipos o servidores municipales (p. ej. el mismo Xeon con runners de ambas entidades), o con conocimiento de procesos
  internos.
- Ley 19.886 (compras públicas) y su modificación reciente: inhabilidades para contratar con un organismo respecto de sus
  funcionarios directivos y de sociedades en que ellos o sus parientes participen, y reglas de conflicto de interés que
  la reforma amplió [I, verificar alcance exacto tras la Ley 21.634]. Pregunta: ¿puede Hefesto (empresa de César) vender
  a **otras** municipalidades mientras él es funcionario de una? ¿y a la propia, nunca?
- Ley 18.883: prohibiciones e incompatibilidades del funcionario municipal; eventual deber de declarar intereses o
  patrimonio si su cargo lo exige [I, verificar].
- Riesgo reputacional adicional: ofrecer a otro municipio un producto «equivalente» al que la comuna usa puede leerse
  como aprovechamiento del cargo aunque el código sea nuevo. Conviene documentar la sala limpia (quién escribe la spec,
  sin acceso a los repos municipales, con trazas fechadas).

### 4.3 Sistemas con más riesgo por encargo formal de la municipalidad [I salvo lo marcado]

| Riesgo | Sistemas | Motivo |
|---|---|---|
| Muy alto | licencias, rrhh, venta-puestos, SIGDOM | Proceso definido por un instructivo interno [V]; formularios institucionales transcritos [V]; código de un tercero rescatado [V]; código de otros autores [V] |
| Alto | seguridad, atencionvecino, web, feria/ferias-api, inventario | Sistemas encargados por direcciones concretas, en producción para el municipio (inventario: con especificación guardada en la bóveda [V]); commits desde cuentas institucionales [V] |
| Medio | discapacidad, control-acceso, credenciales, dispositivos | Igualmente construidos en el cargo, pero el dominio es genérico y la spec se puede reescribir solo desde la norma pública |
| Bajo | paquetes ya reescritos como `hefesto-laravel-*` | Ya pasaron por una sala limpia [V según memoria del proyecto]; aun así quedan bajo la misma pregunta de titularidad del conocimiento previo |

---

## 5. Cobertura y límites de esta revisión

- Revisados: 13 sistemas de negocio (contando `web`/`paginaweb` y `seguridad`/`seguridad-mfa` como uno cada par, y
  `dahua-bridge`/`dahua-reports` dentro de control de acceso), 5 servicios de plataforma, 11 paquetes y 10 herramientas
  o repos de infraestructura; 39 fichas de la bóveda.
- No ejecuté nada, no medí calidad ni cobertura de tests, no abrí documentos de `Documentos/`, planillas ni semillas.
- Los tamaños son estimaciones sobre el núcleo Hefesto actual y **no incluyen** la multi-tenencia (paso 0).
- Las normas marcadas [I] deben verificarse en la Biblioteca del Congreso antes de usarlas en una propuesta comercial.
