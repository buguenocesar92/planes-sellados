# Adecuación de las 27 verticales `hefesto-app-*` a la Especificación Maestra v2026.11

Fecha: 2026-11-14. Entidad: Hefesto / KraftDo SpA (cuenta `buguenocesar92`). Solo lectura: no se ejecutó nada de los
repos, no se abrió ningún `.env`, no se tocó ningún contenedor, no hay commits.

Marco: `motor-hefesto-especificacion-maestra-v2026.11.md` (versión con el principio 4 y la sección 3 de Docker
Rootless e islas de red). Insumos: `verticales-hefesto-app-20261114.md` (informe anterior), los 27 clones, el plan
`veterinaria-arranque`, `hefesto-portal@origin/develop` (`79059b0`) y `hefesto-scaffold@origin/develop` (`354c6ee`).

Convención de citas: `vertical/ruta:línea` es relativo a
`/tmp/claude-1000/-home-cesar-Dev/58242034-1df3-4a13-a14b-604d48b3c601/scratchpad/verticales/hefesto-app-<vertical>/`.
En migraciones, la línea es la del `Schema::create` de la tabla. `portal:` y `scaffold:` son rutas en `origin/develop`
de cada repo. Scripts de extracción usados (modelos, tablas, columnas, rutas, roles):
`/tmp/claude-1000/-home-cesar-Dev/58242034-1df3-4a13-a14b-604d48b3c601/scratchpad/scripts-adecuacion/` (`forma.py`,
`roles.py`, `cols.py`).

## 0. Lo que cambia respecto del informe anterior

1. El informe anterior concluyó «27 dominios distintos, no se consolidan por configuración» midiendo **parecido de
   archivos**. Medido por **forma del dominio** (tablas y columnas), la conclusión es otra: 19 de las 27 caben en
   **cinco esqueletos funcionales**, 3 no son rubros sino piezas del propio Hefesto, y 3 son únicas. No se consolidan
   «por configuración» a secas; se consolidan como **núcleo común + un módulo por grupo + tablas específicas por
   rubro**.
2. Hallazgo que más pesa: **las 27 son casi enteras backoffice**. De los 27 enums de rol, solo 5 tienen un rol de
   cliente final (`colegio/api/app/Enums/RolUsuario.php:61` apoderado, `gimnasio/api/app/Enums/RolUsuario.php:25`
   socio, `control-obras/api/app/Enums/RolUsuario.php:29` cliente, `portal-autoservicio/api/app/Enums/RolUsuario.php:16`
   y `portal-onboarding`). Las otras 22 solo tienen personal interno (por ejemplo
   `veterinaria/api/app/Enums/RolClinico.php:35-44`, `peluqueria/api/app/Enums/RolSalon.php:17-19`,
   `ferreteria/api/app/Enums/RolOperador.php:22-25`). Bajo la spec (§1.3 y §4.2), eso significa que **las 212 páginas
   Nuxt y las ~957 rutas REST son administración y pasan a Filament; no se reescriben en React ni se conservan como
   REST**. La cara pública (reservar hora, ver mi ficha, pagar) **no existe hoy en ninguna vertical**: se diseña nueva
   y una sola vez.
3. Consecuencia en costo: desaparecen del presupuesto el cascarón BFF por repo, las 41 partidas de «páginas» y los 27
   arranques de `api/`. Ver §7.

## 1. ¿Qué es «equivalente»? Agrupación por forma del dominio

Criterio: dos verticales son equivalentes si comparten las mismas tablas troncales con las mismas columnas troncales,
aunque cambien los nombres. Ejemplo medido, la tabla de citas:

| Vertical | Tabla | Columnas troncales | Cita |
|---|---|---|---|
| clinica-dental | `citas` | paciente, profesional, procedimiento, `fecha_inicio/fin`, `duracion_minutos`, `estado`, `motivo`, `notas` | `clinica-dental/api/database/migrations/2026_02_10_000016_crear_tabla_citas.php:40` |
| clinica-salud | `citas` | paciente, profesional, sala, tipo de atención, `inicio/fin`, `estado`, motivo | `clinica-salud/api/database/migrations/2026_01_20_000009_crear_tabla_citas.php:34` |
| psicologia | `citas` | paciente, profesional, tipo de atención, `fecha_inicio/fin`, `duracion_minutos`, `estado` | `psicologia/api/database/migrations/2026_10_18_000017_crear_tabla_citas.php:33` |
| veterinaria | `citas` | mascota, tutor, profesional, tipo de atención, `inicio/fin`, `estado`, `motivo` | `veterinaria/api/database/migrations/2026_10_17_000007_crear_tabla_citas.php:45` |
| peluqueria | `citas` | clienta, profesional, servicio, `fecha_inicio/fin`, `duracion_minutos`, `estado`, `silla` | `peluqueria/api/database/migrations/2026_10_18_000008_crear_tabla_citas.php:50` |

Lo mismo ocurre con la persona atendida (`rut, nombres, apellidos, telefono, correo, activo` en
`clinica-dental/…000007_crear_tabla_pacientes.php:34`, `clinica-salud/…000007_crear_tabla_pacientes.php:25`,
`optica/…000003_crear_tabla_pacientes.php:22`, `veterinaria/…000004_crear_tabla_tutores.php:33`,
`peluqueria/…000006_crear_tabla_clientas.php:37`, `fotografia/…000004_crear_clientes_y_paquetes.php:35`), con
`bloqueos_agenda` (dental `:28`, salud `:18`, peluquería `:36`) y con el par plan + inscripción + cobro periódico
(`gimnasio/…000003_crear_tabla_planes.php:21` y `…000005_crear_tabla_membresias.php:21`;
`guarderia/…000009_crear_tabla_planes_matriculas_pagos.php:33,53,74`;
`escuela-musica/…000008_crear_tabla_planes.php:35` y `…000009_crear_tabla_inscripciones.php:28`).

### 1.1 Grupos

| Grupo | Esqueleto funcional | Verticales | N |
|---|---|---|---:|
| **G1 Atención con agenda y ficha** | cliente + profesional + servicio/tarifa + cita + bloqueo de agenda + ficha con acceso auditado + cobro | clinica-dental, clinica-salud, psicologia, veterinaria, peluqueria | 5 |
| **G2 Comercio: inventario y venta de mostrador** | artículo + unidad + stock por ubicación + movimiento + venta/ítems + pago + cierre de caja | ferreteria, panaderia, vina, restaurante, almacen | 5 |
| **G3 Inscritos, asistencia y cobro periódico** | persona inscrita + responsable + plan + matrícula/membresía + asistencia/visita + pago por período | colegio, escuela-musica, guarderia, gimnasio | 4 |
| **G4 Expedientes con etapas y documentos** | caso + partes + etapas/estados + documentos versionados + plazos/alertas | estudio-abogados, notaria, inmobiliaria, control-obras | 4 |
| **G5 Orden de trabajo con producción y entrega** | cliente + pedido/ítems + orden a taller o laboratorio + control/prueba + entrega + abonos | optica, fotografia, imprenta | 3 |
| **G6 Piezas de Hefesto (no son rubros)** | alta de empresas, panel de operación del cliente, mesa de solicitudes | portal-onboarding, panel-operacion-cliente, portal-autoservicio | 3 |
| **Únicas** | sin par | agencia-viajes, flota-vehiculos, parqueadero | 3 |
| | | **Total** | **27** |

### 1.2 Tabla por vertical

LOC PHP y páginas vienen del informe anterior (§1). «Tablas» son las de dominio leídas de las migraciones.

| Vertical | Grupo | Entidades principales | LOC PHP · págs. | Rarezas |
|---|---|---|---|---|
| clinica-dental | G1 | pacientes, profesionales, citas, bloqueos, tarifas, odontograma/piezas, planes de tratamiento, alergias | 12.987 · 13 | odontograma y desbloqueo de alergias propios; RUT solo por regex; dinero entero `_clp` |
| clinica-salud | G1 | pacientes, profesionales, salas, citas, evoluciones, recetas, consentimientos | 8.001 · 5 | variable de tenancy `app.clinica_id`; salud humana |
| psicologia | G1 | pacientes, citas, notas de sesión con revisión, instrumentos, derivaciones, boletas, pagos | 11.892 · 11 | 23 migraciones; boletas propias (`psicologia/…000023_crear_tabla_boletas.php:38`); salud mental |
| veterinaria | G1 | tutores, mascotas, citas, consultas, vacunas/esquemas, prescripciones, productos, ventas | 10.358 · 4 | piloto: 51 de 67 tests pasan y nadie puede iniciar sesión (plan, hechos 15-16); `app.clinica_id` (`veterinaria/api/app/Services/Tenancy/ContextoTenant.php:64`); el sujeto atendido (mascota) no es quien paga (tutor) |
| peluqueria | G1 | clientas, profesionales, servicios, citas, ventas, comisiones, cortes de caja | 11.081 · 11 | liquidación de comisiones; antecedentes de salud con acceso auditado; dinero `unsignedBigInteger` |
| ferreteria | G2 | productos/variantes, sucursales, stock, listas de precios, cajas, ventas, transferencias | 11.905 · 11 | **dinero y cantidades en `decimal`** (`ferreteria/…000012_crear_ventas_de_mostrador.php:38,79`); multi-sucursal |
| panaderia | G2 | artículos, recetas, tandas, lotes, mermas, ventas, pagos, pedidos de torta | 10.574 · 10 | `decimal` en dinero (`panaderia/…000007_crear_ventas_pagos_y_lotes_cierre.php:57,95,126`); producción diaria |
| vina | G2 | parcelas, vendimias, lotes, etapas de vinificación, embotellados, ventas, pagos | 6.561 · 6 | `decimal` en dinero (`vina/…000005_crear_ventas_pagos_y_despachos.php:26,54,78`); trazabilidad parcela → botella |
| restaurante | G2 | mesas/zonas, productos, modificadores, comandas, cuentas divididas, pagos, turnos | 6.969 · 4 | Laravel ^12; flujo de cocina (estaciones); dinero entero (`restaurante/…000012_crear_tabla_cuentas.php:33,80`) |
| almacen | G2 | artículos, ubicaciones, saldos, movimientos, conteos, oleadas, pedidos, reservas | 9.184 · 12 | bodega pura: **no tiene dinero ni clientes**; cantidades `decimal` |
| colegio | G3 | alumnos, apoderados, cursos, matrículas, asistencias, conducta, comunicaciones, entrevistas | 10.202 · 9 | rol apoderado; **sin cobro**; menores de edad; comunicaciones con acuse de recibo |
| escuela-musica | G3 | alumnos, responsables, docentes, clases, planes, inscripciones, asistencias, pagos, préstamo de instrumentos | 7.932 · 12 | clases grupales con cupo (`escuela-musica/…000011_crear_tabla_clases.php:34`); recuperaciones |
| guarderia | G3 | niños, responsables, planes, matrículas, asistencias, autorizaciones de retiro, fichas médicas, pagos | 9.688 · 10 | `app.guarderia_id` (`guarderia/api/app/Services/Tenancy/ContextoTenant.php:57`); menores y datos médicos |
| gimnasio | G3 | socios, planes, membresías, cobros, visitas, eventos de acceso, rutinas | 6.728 · 4 | rol socio; control de acceso físico; `web/` sin directorio `app/` |
| estudio-abogados | G4 | clientes, expedientes, partes, plazos, documentos versionados con huella, tareas | 7.751 · 5 | ningún test hace una petición HTTP; Nuxt 3; sin dinero |
| notaria | G4 | expedientes, partes, etapas con semáforo, documentos versionados, agenda, cobranzas | 7.773 · 5 | cobranza en `decimal` con moneda (`notaria/…000015_crear_tabla_cobranzas.php:34`); tiene agenda propia (`…000014_crear_tabla_agenda_citas.php:29`) |
| inmobiliaria | G4 | propiedades, clientes, solicitudes, visitas, ofertas, operaciones, cambios de estado | 9.409 · 4 | embudo comercial más que expediente; tiene `artisan`; dinero `bigInteger` |
| control-obras | G4 | obras, etapas, tareas, inspecciones, hallazgos, avances de pago, bitácora | 7.140 · 4 | rol cliente; `decimal` en dinero (`control-obras/…000004_crear_tabla_obras.php:27`); Nuxt 3 |
| optica | G5 | pacientes, graduaciones, recetas, armazones, lentes, pedidos a laboratorio, control de calidad, entregas | 11.435 · 14 | **no modela cobro**; `ssr: false`; `decimal` solo en medidas ópticas (correcto) |
| fotografia | G5 | clientes, paquetes, contratos, sesiones, selecciones, pedidos a laboratorio, abonos, conservación | 11.690 · 11 | única con módulo 11 real (informe anterior §4); tiene agenda de sesiones (afín a G1) |
| imprenta | G5 | clientes, pedidos/ítems, artes, pruebas, planchas, papeles, órdenes de producción, entregas | 8.152 · 11 | `decimal` en precios; además lleva stock de librería (afín a G2) |
| portal-onboarding | G6 | empresas, planes, kits, solicitudes, pasos de aprovisionamiento, aprobaciones | 6.882 · 3 | duplica el alta de `hefesto-portal`; `app.empresa_id` + `app.acceso_hefesto` (`portal-onboarding/api/app/Servicios/Tenancy/ContextoEmpresa.php:115-116`) |
| panel-operacion-cliente | G6 | sitios, respaldos, estados de integración, contadores de seguridad | 3.921 · 5 | duplica «Mi sistema» del portal; Laravel ^12; token propio |
| portal-autoservicio | G6 | categorías de servicio, solicitudes con eventos, documentos, invitaciones | 5.971 · 9 | mesa de solicitudes del cliente; `monto_bruto` en `decimal` |
| agencia-viajes | única | proveedores, productos, vuelos, asientos, tarifas, reservas, pasajeros, pagos | 8.711 · 6 | inventario de cupos con políticas de cancelación; dinero en **céntimos** (`agencia-viajes/…000009_crear_tabla_reservas.php:36`) |
| flota-vehiculos | única | vehículos, conductores, documentos con vencimiento, mantenciones, combustible, viajes | 7.756 · 2 | gestión de activos; Laravel ^12; token propio; `decimal` en costos |
| parqueadero | única | lugares, vehículos, movimientos de ingreso/salida, tarifas por tiempo, boletas, mensualidades, reclamos | 10.766 · 11 | cobro por tiempo; la mensualidad es afín a G3 (`parqueadero/…000008_crear_tabla_mensualidades.php:37`); Nuxt 3 |

Lecturas transversales:

- **Tenancy ya es uniforme en el diseño.** 23 de 27 usan columna `tenant_id` y variable `app.tenant_id`; las cuatro
  excepciones solo cambian el nombre de la variable (`app.clinica_id`, `app.guarderia_id`, `app.empresa_id`). Es la
  misma idea escrita 27 veces: se escribe una.
- **Dinero:** 9 verticales guardan dinero en `decimal` (ferreteria, panaderia, vina, notaria, control-obras, imprenta,
  flota-vehiculos, portal-autoservicio) o céntimos (agencia-viajes). La spec §1.5 lo prohíbe: se convierte a `BIGINT`
  de pesos al portar, no se copia.
- **Fronteras de grupo difusas** en 4 casos (fotografia y notaria tienen agenda; imprenta tiene stock; parqueadero
  tiene mensualidad). No es problema: los módulos de agenda, cobro y catálogo son del núcleo y se activan por rubro.

## 2. Arquitectura destino única

Un solo repositorio, **`hefesto-verticales`** (nombre propuesto), generado con el scaffold: un proyecto Laravel
multi-tenant sobre PostgreSQL con RLS, que se despliega como dos servicios (API pública y backoffice Filament), más un
frontend Astro + React en el mismo repo (`frontend-astro/`, como ya lo dispone el preset
`scaffold:presets/astro-react/archivos/frontend-astro`).

### 2.1 Capas

| Pieza | Qué contiene | Dónde corre |
|---|---|---|
| Núcleo común | tenants y su rubro, usuarios y roles, clientes (RUT validado + índice ciego + cifrado), profesionales, catálogo de servicios y productos, agenda (citas y bloqueos), cobro (cargos, pagos, anulaciones; `BIGINT`), documentos adjuntos, bitácora de accesos a datos sensibles | ambos servicios |
| Módulo por grupo | G1 ficha de atención; G3 inscripción, asistencia y período; G4 expediente; G5 orden de trabajo. Cada uno con sus tablas, servicios de dominio y recursos Filament | ambos |
| Extensión por rubro | tablas específicas (`vet_mascotas`, `vet_vacunas`, `dental_odontogramas`…), sus recursos Filament, textos y tema | ambos |
| Backoffice | **todo** en Filament + Livewire, un solo panel `/admin`, recursos por módulo visibles según el rubro del tenant | solo `net-private-admin` |
| API pública | `/api/v1/*` mínima: solo lo que hace el cliente final (§4) | tras el gateway, `net-api-core` |
| Frontend | un Astro + React con `@hefesto/wasm`; tema, textos y módulos visibles salen de `GET /api/v1/negocio` | `net-public-edge` |

### 2.2 Decisión: qué es un «módulo»

**Carpetas dentro de la aplicación (`app/Rubros/<Grupo>/…`) registradas por configuración. No paquetes Composer.**

- La regla ya escrita del núcleo dice que un paquete Composer `hefesto/<nombre>` «solo existe cuando dos sistemas lo
  necesitan» y descartó `modules/` con manifiestos por sobreingeniería (`scaffold:docs/superpowers/arquitectura/nucleo-v6.md:590`
  y `:596`). Aquí hay **un** sistema consumidor.
- Un ingeniero: un `composer.lock`, un PHPStan, una suite, un despliegue. Un paquete por grupo agrega versionado,
  repositorios de paquetes y saltos de versión entre piezas que siempre se despliegan juntas.
- Mecanismo concreto, sin infraestructura nueva:
  - `config/rubros.php`: mapa `rubro → { grupo, módulos, etiquetas, tema, módulos públicos }`. Ejemplo:
    `veterinaria → { grupo: atencion, módulos: [agenda, cobro, ficha, catalogo], etiquetas: { cliente: "Tutor",
    sujeto: "Mascota" } }`.
  - `tenants.rubro` (texto validado contra las claves de ese archivo). El rubro se fija al crear el tenant y no lo
    cambia el propio tenant.
  - Un solo `RubrosServiceProvider` recorre la configuración y registra migraciones, políticas y recursos Filament de
    cada módulo. Cada recurso decide su visibilidad preguntando al tenant actual si tiene el módulo. **La firma exacta
    de descubrimiento y de visibilidad en Filament 5 debe leerse del vendor instalado (Boost / context7) al escribir el
    plan; no se afirma aquí de memoria.**
  - Un test de arquitectura impide que `app/Rubros/A` importe de `app/Rubros/B`: los módulos solo dependen del núcleo.
- Lo que sí es paquete compartido: **`Hefesto\Chile` en PHP**, porque lo necesitan al menos esta plataforma, el portal
  (que hoy trae su propio módulo 11 en `portal:app/Rules/Rut.php:22-50`) y el POS. **Hoy no existe**: en
  `scaffold@origin/develop` no hay ningún archivo con `namespace Hefesto\Chile` (búsqueda sin resultados), y
  `nucleo-v6.md:464-465` confirma que no hay test de paridad PHP ↔ Rust para RUT ni implementación PHP del índice
  ciego. Es la primera pieza a construir (§7, plan B2), contra los vectores de `scaffold:core-rs/crates/hefesto-chile/tests/vectors/`.

### 2.3 Decisión: esquema por rubro

**Una base PostgreSQL, un esquema, tablas comunes + tablas específicas con prefijo de módulo; todas con `tenant_id` y
RLS.** No un esquema por tenant ni una base por rubro.

- Toda tabla de dominio lleva `tenant_id uuid NOT NULL`, `ENABLE` + `FORCE ROW LEVEL SECURITY` y una política
  `tenant_id = nullif(current_setting('app.current_tenant_id', true), '')::uuid`. El `nullif` es la corrección que el
  portal ya verificó para fallar cerrado en vez de reventar (`portal:docs/AISLAMIENTO.md`, §2 punto 2).
- El contexto se fija por transacción con `set_config(..., true)`, como ya hacen las verticales
  (`peluqueria/api/app/Services/Tenancy/ContextoSalon.php:51`) y el portal (`portal:app/Registry/PgRegistryReader.php:286`).
  Sin contexto no hay filas y las escrituras fallan. Los trabajos en cola fijan el tenant en un middleware de job; un
  job sin tenant aborta.
- La aplicación se conecta con roles **no dueños y sin `BYPASSRLS`**; las migraciones corren con otro rol. Dos roles
  de aplicación: `app_api` (permisos solo sobre las tablas que usa la cara pública) y `app_admin` (backoffice). Así un
  fallo en la API pública no alcanza tablas que nunca debió ver, aunque el RLS estuviera mal.
- Claves foráneas compuestas `(tenant_id, id)` entre tablas de dominio: la base rechaza una cita que apunte a un
  cliente de otro tenant.
- **Un test de arquitectura recorre el catálogo de PostgreSQL y falla si existe una tabla con `tenant_id` sin política
  forzada, o una columna de dinero que no sea `bigint`.** Reemplaza a los 27 juegos de pruebas de aislamiento.
- Lo específico de un rubro va en tablas propias, no en columnas JSON genéricas ni en un modelo de atributos dinámicos.
  El sujeto atendido que no es el cliente (mascota, niño, alumno) es una tabla del rubro o del módulo con FK al cliente.
- Datos sensibles (RUT, contacto, fichas): cifrado de campo + índice ciego HMAC para buscar por RUT
  (formato `v<n>:<hex>`, `nucleo-v6.md:268`). Hoy 25 de 27 verticales los guardan en claro (informe anterior §4).

### 2.4 Qué NO se construye

- No 27 repos, ni 27 despliegues, ni un paquete Composer por módulo, ni `modules/` con manifiestos.
- **No REST para el backoffice** y no React/Inertia para operadores: las ~957 rutas actuales no se portan.
- No BFF Nuxt, no OIDC con Authentik reimplementado por vertical (20 `AuthController` distintos): el personal entra al
  panel Filament por la red privada; el cliente final entra con código de un solo uso.
- No FFI de PHP a Rust (spec §1.2). No motor de formularios ni «constructor de rubros» por interfaz: un rubro nuevo es
  código revisado.
- No G6: sus tres dominios ya existen en `hefesto-portal` (§6).
- **No inventario, contabilidad ni DTE propios**: la spec §2 capa 4 fija a Odoo como maestro único. Ver la decisión 1
  de §9 para G2.
- No se porta ningún rubro sin cliente que lo pida.

## 3. Clasificación de frontera (una vertical por grupo)

Regla: lo que hace el personal → Filament. Lo que hace el cliente final → Astro + React + Wasm + REST. Las páginas
citadas son las de `web/app/pages/` de cada clon.

### G1 · veterinaria (y cómo cambia con peluquería)

| Pantalla o flujo | Hoy | Destino |
|---|---|---|
| Agenda del día, crear y mover citas, bloqueos | Nuxt `agenda` (143 líneas) | **Filament** (página de agenda del módulo) |
| Tutores y mascotas, ficha clínica, consultas, controles, vacunas, prescripciones | Nuxt `tutores/index`, `mascotas/[id]` | **Filament** (recursos; la ficha con bitácora de acceso) |
| Venta de mostrador | solo API (`veterinaria/api/routes/web.php:175-178`), sin pantalla | **Filament** (acción de cobro); si hay caja real, POS |
| Profesionales, tipos de atención, productos, esquemas de vacunación, usuarios, auditoría | solo API | **Filament** |
| Reservar hora (elegir servicio, profesional y horario; RUT validado en Wasm) | **no existe** | **Astro + React** → `POST /api/v1/reservas` |
| Mis mascotas, próximas vacunas, mis horas, cancelar | **no existe** | **Astro + React** → `/api/v1/yo/…` |
| Pagar un cargo | **no existe** | **Astro + React** → redirección a la pasarela |
| Página del negocio (servicios, precios, horario) | **no existe** | **Astro** estático con datos del tenant |

Peluquería: sus 11 páginas (agenda, clientas, comisiones, corte de caja, productos, profesionales, reportes, servicios)
son todas de personal → Filament. La cara pública es la misma del grupo, sin «sujetos».

### G2 · ferretería

Sus 11 páginas (`mostrador`, `corte-de-caja`, `productos`, `stock`, `transferencias`, `sucursales`, `unidades`,
`reportes`) son operación interna. Destino según la spec: **caja → POS** (Wasm calcula totales, spec §2 capa 1);
**stock, listas de precios, transferencias y reportes → Odoo**; nada a React de administración. Público posible:
catálogo de productos con precio y disponibilidad (solo lectura).

### G3 · gimnasio (único del grupo con rol de cliente)

| Pantalla o flujo | Hoy | Destino |
|---|---|---|
| Panel, socios, membresías, cobros, visitas manuales, rutinas, administración | Nuxt `index`, `socios/[id]`, `visitas/*` | **Filament** |
| Mi membresía, mis pagos, mis visitas, mi rutina | rol `socio` definido, sin páginas propias | **Astro + React** → `/api/v1/yo/membresia`, `/yo/asistencia`, `/yo/cobros` |
| Inscribirse y pagar la mensualidad | no existe | **Astro + React** |

Colegio y guardería añaden al público: comunicaciones al apoderado con acuse y asistencia del menor (solo lectura).

### G4 · estudio de abogados

Sus 5 páginas (`expedientes`, `expedientes/[id]`, `plazos`, tablero) → **Filament**. Público nuevo y acotado: el
cliente ve el estado de su caso y descarga los documentos que el estudio marque como compartidos. Nada más: plazos,
partes y notas internas no salen de la red privada.

### G5 · imprenta

Sus 11 páginas (pedidos, producción, pruebas, planchas, papeles, merma, entregas, librería, reportes) → **Filament**.
Público: seguimiento del pedido y aprobación de la prueba por el cliente.

### Únicas y G6

Agencia de viajes, flota y parqueadero: todo Filament; público solo si un cliente lo pide (reserva de cupo, pago de
mensualidad). G6: ver §6.

## 4. Contrato REST público mínimo (`/api/v1`)

Reglas del contrato:

- **Dinero y cantidades en enteros.** `*_clp` = pesos enteros; `*_milesimas` = cantidades fraccionarias × 1000;
  tasas en puntos base (`tasa_bps: 1900`), igual que `scaffold:core-rs/crates/hefesto-chile/src/iva.rs:11`. Un número
  con decimales en un campo de dinero se rechaza con 422.
- **El cliente nunca elige el tenant.** El tenant sale del nombre de host público, resuelto en el servidor, y viaja
  firmado. Un token de cliente final queda atado a su tenant; si no coinciden, 404. Sin tenant resuelto: 404, nunca
  datos.
- **Firma:** el navegador no puede guardar el secreto HMAC del gateway. Las islas React llaman a rutas del mismo
  origen servidas por Astro en modo servidor, y es Astro quien firma hacia el gateway (cabecera
  `X-Hefesto-Gateway-Signature: t=<unix>,v1=<hmac>`, `scaffold:gateway-go/README.md:35-40`). Ver decisión 3 de §9.
- RUT: se valida en el navegador con Wasm (experiencia) **y otra vez** en el servidor con `Hefesto\Chile` (autoridad).
- Escrituras con `Idempotency-Key`. Errores con un formato único `{ "error": { "codigo", "mensaje", "campos" } }`.
- Contrato publicado como OpenAPI; los tipos TypeScript se generan (el preset ya trae
  `scripts/generate-api-client.mjs`), no se escriben a mano.

### 4.1 Común a todo rubro

| Método y ruta | Auth | Cuerpo / respuesta (resumen) |
|---|---|---|
| `GET /negocio` | no | `{ nombre, rubro, tema, modulos_publicos[], horario[], consentimiento_version }` |
| `GET /servicios` | no | `[{ id, nombre, duracion_min, precio_clp }]` |
| `GET /profesionales` | no | `[{ id, nombre_publico, servicio_ids[] }]` |
| `GET /disponibilidad?servicio_id&profesional_id&desde&hasta` | no | `[{ inicio, fin, profesional_id }]` (ventana máxima acotada) |
| `POST /reservas` | no (+ Turnstile + límite de tasa) | `{ servicio_id, profesional_id?, inicio, cliente: { rut, nombre, correo, telefono }, consentimiento_version }` → `201 { id, estado, inicio, fin, precio_clp }` |
| `POST /acceso/codigo` | no | `{ correo }` → siempre `202` (no revela si existe) |
| `POST /acceso/verificar` | no | `{ correo, codigo }` → `{ token, expira_en }` |
| `GET /yo` | token | `{ nombre, rut_enmascarado, correo }` |
| `GET /yo/reservas` · `DELETE /yo/reservas/{id}` | token | lista / cancelación dentro del plazo del negocio |
| `GET /yo/cobros` | token | `[{ id, concepto, monto_clp, estado, vence_el }]` |
| `POST /yo/cobros/{id}/pago` | token | → `{ url_pago }` (la URL la construye el servidor; el cliente no envía ninguna) |
| `POST /webhooks/pagos` | firma de la pasarela | confirma el pago; idempotente por id de evento |

### 4.2 Extensiones por grupo (solo si el rubro activa el módulo público)

| Grupo | Rutas | Notas |
|---|---|---|
| G1 | `GET /yo/sujetos`, `GET /yo/sujetos/{id}/resumen` | veterinaria: mascotas y próximas vacunas. **Salud humana: la ficha clínica no se expone en la v1**; solo horas y cobros |
| G2 | `GET /catalogo/productos`, `GET /catalogo/productos/{id}` | solo lectura; la venta entra por el POS, no por aquí |
| G3 | `GET /yo/membresia`, `GET /yo/asistencia`, `GET /yo/dependientes`, `GET /yo/comunicaciones`, `POST /yo/comunicaciones/{id}/acuse` | apoderado solo ve a sus dependientes |
| G4 | `GET /yo/casos`, `GET /yo/casos/{id}`, `GET /yo/casos/{id}/documentos/{doc}` | solo documentos marcados como compartidos; descarga por enlace firmado de corta vida |
| G5 | `GET /yo/pedidos`, `GET /yo/pedidos/{id}`, `POST /yo/pedidos/{id}/prueba/aprobar` | |

Nada de administración entra aquí. Un test de arquitectura lista las rutas del servicio API y falla si aparece un
recurso que no esté en este contrato.

## 5. Qué se rescata de las ~241.000 líneas

Dato de calidad que condiciona todo: en la única vertical que se ejecutó, 3 de 18 migraciones estaban rotas, 16 de 67
tests no pasan, **ninguno** de los 67 hace una petición HTTP y el inicio de sesión lanza `TypeError` (plan
`veterinaria-arranque`, hechos 7-8 y 15-16). El código vale como **especificación escrita con cuidado**, no como
software.

| Tipo | Volumen | Qué se hace | Valor real |
|---|---|---|---|
| Migraciones | 412 archivos | Se leen como especificación: tablas, columnas, restricciones, estados. Se reescriben para el esquema común (dinero a `BIGINT`, FK compuestas, RLS uniforme) | **Alto.** Es lo mejor del conjunto |
| Modelos Eloquent | ~400 | Relaciones, casts y estados como referencia; el archivo no se copia (otra base de clases, otro tenancy) | Medio |
| Servicios de dominio puros (cálculo de próxima dosis, tarifa por tiempo, comisiones, semáforo de etapas, prorrateos) | parte de `app/Services` | Se portan **con su test unitario primero**; son lógica sin infraestructura. Totales e IVA se reemplazan por `Hefesto\Chile` | **Alto** en lo que sobreviva al test |
| Tests | 1.332 métodos | Los unitarios de dominio se portan casi directos. Los de aislamiento/RLS se reemplazan por el test de arquitectura único. Los de permisos se vuelven casos para las políticas de Filament | Alto como **catálogo de casos**, bajo como código |
| Políticas y capacidades por rol | 27 juegos | La matriz rol × acción se traslada a políticas y roles del panel | Medio-alto |
| Reglas de validación (`FormRequest`) | por vertical | Se cosechan para los formularios Filament y los `Data` de la API. Las de RUT se descartan (5 expresiones regulares distintas, 6 sin validar) | Medio |
| Controladores, recursos JSON y rutas REST | ~957 rutas | **Se descartan**: eran REST de administración, que la spec prohíbe | Nulo |
| Auth OIDC, tenancy, middleware, `bootstrap/` | ×27 | Se descartan: se escribe una vez | Nulo (la idea ya está tomada) |
| `deploy/` (Caddy, Dockerfiles, compose) | ×27 | Se descartan: nunca se construyeron y el de veterinaria no arranca por lectura (plan, hecho 24) | Nulo |
| `docs/00…10` | ×27 | Se conservan como lectura de dominio. Corregir la referencia legal: citan la Ley 19.628, la norma es la 21.719 | Medio |
| Frontend Vue/Nuxt | 63.244 líneas, 212 páginas | **Nada como código.** Sirve el inventario de pantallas, el orden de los campos y los textos | Solo como inventario |

Estimación honesta: se reutiliza como **conocimiento** cerca de la mitad del PHP (migraciones, modelos, servicios,
tests) y como **código copiado** menos del 10 %.

### Procedimiento repetible para portar un rubro (un plan sellado, 6 tareas)

1. **Ficha de dominio.** Correr `cols.py` y `forma.py` sobre el clon; marcar cada tabla como «ya está en el núcleo»,
   «ya está en el módulo del grupo» o «específica». Listar estados, reglas y roles. Sale un documento corto, no código.
2. **Esquema específico.** Migraciones de las tablas específicas con `tenant_id`, RLS, FK compuestas, dinero `BIGINT`,
   RUT cifrado + índice ciego. Verde: el test de arquitectura del catálogo.
3. **Dominio.** Portar los servicios puros con sus tests unitarios (rojo primero, usando los casos de la vertical
   original); todo cálculo de dinero y RUT por `Hefesto\Chile`.
4. **Backoffice.** Recursos y páginas Filament a partir del inventario de páginas Nuxt y de la matriz de roles; tests
   Livewire por rol (quien no tiene la capacidad no ve ni ejecuta).
5. **Rubro y cara pública.** Entrada en `config/rubros.php` (etiquetas, tema, módulos públicos); si el rubro agrega
   rutas públicas, van con test de contrato y tipos regenerados.
6. **Cierre.** E2E del flujo público y de un flujo de backoffice con dos tenants (aislamiento real), accesibilidad
   WCAG 2.2 AA, PHPStan nivel 8, semilla de demostración.

## 6. `hefesto-portal`: sistema aparte (plano de control), no la base de la plataforma

Decisión: **no es la base.** Evidencia:

- **Su base es MariaDB**, sin RLS posible: `portal:docker-compose.yml:141` (`mariadb:11.8.9`),
  `portal:docker-compose.prod.yml:54` y `portal:docs/AISLAMIENTO.md:7` («MariaDB no tiene Row-Level Security»). La
  plataforma exige PostgreSQL con RLS en todas las tablas de dominio. El propio documento descarta reescribir sus
  migraciones para PostgreSQL (`AISLAMIENTO.md`, §4).
- **El PostgreSQL con RLS no es suyo**: es el registro, «otro repositorio» (`AISLAMIENTO.md:49`), y el portal solo
  lee con el rol `portal_reader`. El SQL de `portal:database/registry/politicas-rls.sql:97-174` «no está aplicado en
  ningún entorno» (`AISLAMIENTO.md:91`).
- **Su dominio es Hefesto vendiendo y aprovisionando**, no el negocio del cliente: modelos `RegistrationDraft`,
  `Prospect`, `StudioRequest`, `BrandDraft`, `Mockup`, `SiteTemplate`, `OutboundCommand`, `TenantMembership`
  (`portal:app/Models/`). No hay clientes del tenant, agenda, catálogo ni cobro al cliente final.
- Su tenancy es por membresía y `tenant_uuid` con un scope de aplicación (`portal:app/Models/Concerns/AcotadoAlTenant.php`),
  correcto para un plano de control y distinto del modelo de datos de la plataforma.

Relación propuesta: **portal + registro = plano de control** (alta, plan, pago de la suscripción, marca);
**`hefesto-verticales` = plano de producto**. El registro es la fuente de verdad de qué tenants existen y con qué
rubro; la plataforma recibe el alta por el mismo mecanismo de comandos que el portal ya tiene y nunca escribe en el
registro. Las tres verticales de G6 se cierran contra el portal: `portal-onboarding` duplica el alta
(`portal:routes/app.php:86-108`), `panel-operacion-cliente` duplica «Mi sistema» (`:72-77`) y `portal-autoservicio` es
la mesa de pedidos (`:132-145`). No se portan; lo que aporten se anota como pendientes del portal.

### Lo que le falta al portal para cumplir la spec

1. **Aplicar el RLS del registro de verdad** (es trabajo en `hefesto-registro`, con su dueño). Antes hay que resolver
   lo que el propio SQL deja abierto:
   - modelo de permisos: con `security_invoker`, `portal_reader` necesita `SELECT` sobre tablas base y vería columnas
     que hoy no ve (`politicas-rls.sql:170-174`); o se aceptan o se rehacen las vistas;
   - el listado de todos los tenants del panel (`tenantsParaPanel()`) necesita otro rol (`ops_reader`), no una
     variable que cualquiera pueda fijar;
   - tres vistas quedan sin política: cobros únicos, pagos de prospectos y catálogo de planes
     (`politicas-rls.sql:182-184`); la primera sí lleva datos de tenant;
   - una prueba con dos tenants que corra en CI contra PostgreSQL real, y recién entonces quitar el filtro
     `tenant_uuid = ?` como única barrera (se conserva como segunda).
2. **Datos propios en MariaDB:** la spec admite MariaDB, pero el RLS solo existe en PostgreSQL. O se migra la base del
   portal a PostgreSQL, o queda como excepción escrita con el aislamiento de aplicación y sus pruebas actuales
   (decisión 2 de §9).
3. **Frontera pública.** Hoy no cumple §1.3:
   - sitio de marketing en Blade (`portal:routes/sitio.php:40-58`: portada, plataforma, estudio, precios, legal, en
     español e inglés) → **Astro** estático;
   - cuenta (`portal:routes/web.php:109-137`: registro, ingreso, recuperación, verificación de correo) y app del
     cliente en Inertia (`portal:routes/app.php:56-145`: mi sistema, mis sistemas, alta, acciones, estudio, marca,
     maquetas) → **Astro + React sobre `/api/v1`**. Hoy `portal:routes/api.php:14` declara que no expone ningún JSON
     propio: ese contrato hay que crearlo;
   - **consola de operador en Inertia + React** (`portal:routes/consola.php:158-175`, `resources/js/consola/pages/Escritorio.tsx`,
     `Eventos.tsx`) → **Filament**: es backoffice hecho en React, justo lo que la spec prohíbe;
   - el panel `/admin` ya es Filament y ya está tras WireGuard (`portal:app/Providers/Filament/AdminPanelProvider.php:47,154`):
     se queda;
   - la vista previa de maquetas (`portal:routes/maquetas.php:24-31`) es contenido generado servido en host aislado:
     se queda en el servidor.
4. **Contenedores:** el compose de producción solo endurece un servicio (`portal:docker-compose.prod.yml:157-163`) y
   declara `user: "root"` en la base común (`:47`). Debe pasar al esquema de §8.
5. Reemplazar `app/Rules/Rut.php` por `Hefesto\Chile` cuando exista.

Aviso de coherencia: el `CLAUDE.md` global todavía define «landing Blade + app Inertia/React» y MariaDB como estándar;
la spec v2026.11 dice Astro + React por REST y PostgreSQL con RLS. Este documento sigue la spec. Conviene actualizar
esa regla para que las sesiones siguientes no reconstruyan Inertia.

## 7. Hoja de ruta en planes sellados (≤ 6 tareas cada uno)

### 7.1 Base de la plataforma: 6 planes

| Plan | Entrega | Verificación |
|---|---|---|
| **B1 Esqueleto y tenancy** | Repo `hefesto-verticales` generado con el scaffold (PostgreSQL), tabla de tenants con rubro, contexto por transacción, roles `app_api`/`app_admin`/migrador, test de arquitectura del catálogo (RLS forzado, dinero `bigint`) | suite contra PostgreSQL real con dos tenants; sin contexto → cero filas y escritura rechazada |
| **B2 `Hefesto\Chile` en PHP** | RUT, IVA, totales de venta e índice ciego nativos, validados contra los vectores JSON de Rust; CI que corre los mismos vectores en Rust, Wasm y PHP | vectores idénticos en los tres |
| **B3 Núcleo de dominio** | clientes (RUT cifrado + índice ciego), profesionales, catálogo, agenda con bloqueos y no-solape, cobro en enteros, bitácora de accesos; `config/rubros.php` y el proveedor de módulos | tests de dominio; PHPStan 8 |
| **B4 Backoffice Filament** | panel único por red privada, roles y políticas, recursos del núcleo, página de agenda, visibilidad por módulo del tenant | tests Livewire por rol; accesibilidad del panel |
| **B5 API pública y frontend** | `/api/v1` común (§4.1) con OpenAPI y tests de contrato; Astro en modo servidor que firma hacia el gateway; islas React de reserva y «mis horas»; Wasm para RUT y montos; tema por rubro | Playwright del flujo de reserva; `tsc --noEmit`; WCAG 2.2 AA |
| **B6 Despliegue endurecido** | imagen única, compose de §8 con las cinco redes, dos servicios, secretos como archivos, CI en el Xeon | pruebas de §8.4 (alcance de red y rutas por servicio) |

### 7.2 Primer grupo con su piloto: 2 planes

| Plan | Entrega |
|---|---|
| **P1 Módulo G1 + veterinaria (dominio y panel)** | módulo «ficha de atención»; extensión veterinaria (mascotas, consultas, controles, vacunas y esquemas, prescripciones) con los casos de sus 67 tests; cálculo de próxima dosis corregido (hoy falla: `veterinaria/api/app/Services/Vacunas/CalculadorDeProximaDosis.php:95`); recursos Filament |
| **P2 Veterinaria cara pública y cierre** | `/yo/sujetos` y próximas vacunas, pago de un cargo, E2E con dos clínicas, semilla de demostración, plantilla del procedimiento de §5 |

El plan `veterinaria-arranque` en curso **se termina y ahí se detiene esa línea**: su valor es la medición y las tres
migraciones corregidas, que son insumo de P1. Los planes 2 a 7 del informe anterior (contrato del `api/` antiguo,
cascarón BFF, páginas React de administración) **no se ejecutan**: construían justo lo que la spec prohíbe.

### 7.3 Costo marginal

| Caso | Planes |
|---|---:|
| Rubro nuevo en un grupo ya construido (peluquería tras veterinaria) | **1** |
| Igual, con datos de salud humana o de menores (dental, salud, psicología, guardería, colegio) | **2** (cifrado de ficha, consentimiento, revisión de aislamiento) |
| Primer rubro de un grupo nuevo (abre G3, G4 o G5) | **2-3** (módulo del grupo + rubro) |
| Vertical única | **2** |

### 7.4 Comparación

| Escenario | Planes |
|---|---:|
| Informe anterior: base + piloto | 7 (y dejaba 26 repos separados por convertir) |
| Informe anterior: convertir las 27 | ~70-100 |
| **Este diseño: base + piloto** | **8** (y deja la plataforma lista para todos los rubros) |
| Este diseño: todo G1 | 8 + 1 (peluquería) + 6 (tres de salud humana) = **15** |
| Este diseño: G1 + G3 + G4 + G5 + únicas, sin G2 ni G6 | **~38-42** |
| Con G2 como módulos propios (contra la spec) | +9-10 → **~50** |

Son órdenes de magnitud; el piloto P1-P2 es la medida. La recomendación no cambia: **base + piloto, y cada rubro
siguiente solo con cliente**.

### 7.5 Los 27 repos públicos

| Cuándo | Qué | Por qué |
|---|---|---|
| **Ahora**, sin esperar nada | Pasar a **privados** los 27 `hefesto-app-*` y los 5 duplicados sin prefijo (`flota-vehiculos`, `fotografia`, `gimnasio`, `guarderia`, `imprenta`) | exponen el diseño de tenancy, permisos y despliegue de sistemas de salud y de menores; no hay ningún usuario que dependa de que sean públicos. `gitleaks` solo se corrió sobre veterinaria (plan, hecho 22): correrlo en los otros 26 antes de dar el tema por cerrado |
| Al aprobarse el rubro en la plataforma | **Archivar** ese repo (solo lectura) con una nota que apunte al módulo | quedan como especificación consultable |
| Al cerrar la base (B6) | Archivar los 3 de G6 y los 5 duplicados | no se portan |
| Nunca por ahora | Borrar | son la especificación de dominio; archivado y privado ya no cuesta nada |

Ninguna de estas acciones se ejecutó en esta tarea.

## 8. Despliegue: Docker Rootless e islas de red (spec §1.4 y §3)

Estado de partida: el compose de producción del scaffold no cumple (`scaffold:docker-compose.prod.yml:43` usa
`user: "root"` y no declara `read_only`, `cap_drop` ni redes internas). El gateway existe pero ningún compose lo
levanta y su límite de tasa es en memoria, no en Redis (`nucleo-v6.md`, encabezado y §1.2); la firma lleva marca de
tiempo pero no nonce (`scaffold:gateway-go/README.md:40`). Ambas son brechas contra la spec §2 capa 2 y van en B6 o
en un plan del gateway.

### 8.1 Qué servicio va en cada red

| Servicio | Imagen | `net-public-edge` | `net-api-core` | `net-private-admin` | `net-data-vault` | `net-workers` |
|---|---|:-:|:-:|:-:|:-:|:-:|
| `edge` (Caddy; única entrada del túnel público) | caddy | sí | | | | |
| `web` (Astro en modo servidor) | node | sí | | | | |
| `gateway` (`hefesto-gw`) | distroless | sí | sí | | | |
| `api` (Laravel, superficie `api`) | plataforma | | sí | | sí | |
| `admin` (Laravel, superficie `admin`: Filament) | plataforma | | | sí | sí | |
| `tunel-admin` (conector Cloudflare Access / Tailscale) | conector | | | sí | | |
| `worker`, `scheduler` (colas y tareas) | plataforma | | | | sí | sí |
| `postgres`, `redis` | oficiales | | | | sí | |

Qué garantiza: `web` no ve a `api` (solo al gateway); el gateway no ve la base; `admin` no es alcanzable desde
`net-public-edge` ni desde `net-api-core`; la base solo la ven `api`, `admin` y los workers.

### 8.2 El mismo proyecto Laravel como dos servicios

Una sola imagen, una variable `HEFESTO_SUPERFICIE` y dos identidades de base de datos:

| | `api` | `admin` |
|---|---|---|
| `HEFESTO_SUPERFICIE` | `api` | `admin` |
| Rutas que registra `bootstrap/app.php` | solo `routes/api.php` (`/api/v1/*`) | solo el panel Filament y Livewire |
| Proveedor del panel Filament | **no se registra**: `/admin` y `/livewire/*` responden 404 | registrado |
| Sesión | sin estado (token) | sesión en Redis |
| Rol de PostgreSQL | `app_api` (permisos mínimos) | `app_admin` |
| Redes | `net-api-core` + `net-data-vault` | `net-private-admin` + `net-data-vault` |

Comparten modelos, políticas, colas y reglas (spec §2 capa 3). La separación no depende de un middleware: en el
servicio `api` el código del panel no está cargado, y en `admin` no existen las rutas públicas. `worker` y
`scheduler` usan la misma imagen con superficie `worker` (ninguna ruta HTTP).

### 8.3 `docker-compose.yml` endurecido (plantilla)

No se ejecutó; es el diseño que B6 debe probar. Las imágenes van fijadas por digest (aquí `<digest>`).

```yaml
x-endurecido: &endurecido
  read_only: true
  cap_drop: ["ALL"]
  security_opt: ["no-new-privileges:true"]
  restart: unless-stopped

x-tmp: &tmp
  - /tmp:rw,noexec,nosuid,nodev,size=64m
  - /run:rw,noexec,nosuid,nodev,size=8m

x-plataforma: &plataforma
  <<: *endurecido
  image: ghcr.io/kraftdo/hefesto-verticales@sha256:<digest>
  user: "10001:10001"
  tmpfs:
    - /tmp:rw,noexec,nosuid,nodev,size=64m
    - /run:rw,noexec,nosuid,nodev,size=8m
    - /app/storage/framework:rw,noexec,nosuid,nodev,size=128m,uid=10001,gid=10001
    - /data:rw,noexec,nosuid,nodev,size=16m,uid=10001,gid=10001
    - /config:rw,noexec,nosuid,nodev,size=8m,uid=10001,gid=10001

services:
  edge:
    <<: *endurecido
    image: caddy@sha256:<digest>
    user: "10002:10002"
    tmpfs: *tmp
    volumes:
      - ./deploy/Caddyfile:/etc/caddy/Caddyfile:ro
    networks: [net-public-edge]
    # Sin "ports": el túnel público entra a esta red; no se publica nada en el host.

  web:
    <<: *endurecido
    image: ghcr.io/kraftdo/hefesto-verticales-web@sha256:<digest>
    user: "10003:10003"
    tmpfs: *tmp
    environment:
      API_URL: http://gateway:8080
      GATEWAY_HMAC_SECRET_FILE: /run/secrets/gateway_hmac
    secrets:
      - { source: gateway_hmac, target: gateway_hmac, uid: "10003", gid: "10003", mode: 0400 }
    networks: [net-public-edge]

  gateway:
    <<: *endurecido
    image: ghcr.io/kraftdo/hefesto-gw@sha256:<digest>
    user: "65532:65532"
    tmpfs: *tmp
    environment:
      HEFESTO_GW_HMAC_SECRET_FILE: /run/secrets/gateway_hmac
      # upstream = http://api:8080 (nombre exacto de la variable: ver gateway-go/README.md)
    secrets:
      - { source: gateway_hmac, target: gateway_hmac, uid: "65532", gid: "65532", mode: 0400 }
    networks: [net-public-edge, net-api-core]

  api:
    <<: *plataforma
    environment:
      HEFESTO_SUPERFICIE: api
      DB_USERNAME: app_api
      DB_PASSWORD_FILE: /run/secrets/db_app_api
      APP_KEY_FILE: /run/secrets/app_key
    secrets:
      - { source: db_app_api, target: db_app_api, uid: "10001", gid: "10001", mode: 0400 }
      - { source: app_key, target: app_key, uid: "10001", gid: "10001", mode: 0400 }
    networks: [net-api-core, net-data-vault]

  admin:
    <<: *plataforma
    environment:
      HEFESTO_SUPERFICIE: admin
      DB_USERNAME: app_admin
      DB_PASSWORD_FILE: /run/secrets/db_app_admin
      APP_KEY_FILE: /run/secrets/app_key
    secrets:
      - { source: db_app_admin, target: db_app_admin, uid: "10001", gid: "10001", mode: 0400 }
      - { source: app_key, target: app_key, uid: "10001", gid: "10001", mode: 0400 }
    networks: [net-private-admin, net-data-vault]

  tunel-admin:
    <<: *endurecido
    image: cloudflare/cloudflared@sha256:<digest>
    user: "65532:65532"
    tmpfs: *tmp
    command: tunnel --no-autoupdate run --token-file /run/secrets/tunel_admin
    secrets:
      - { source: tunel_admin, target: tunel_admin, uid: "65532", gid: "65532", mode: 0400 }
    networks: [net-private-admin, salida-tunel]

  worker:
    <<: *plataforma
    command: php artisan horizon
    environment:
      HEFESTO_SUPERFICIE: worker
      DB_USERNAME: app_admin
      DB_PASSWORD_FILE: /run/secrets/db_app_admin
      APP_KEY_FILE: /run/secrets/app_key
    secrets:
      - { source: db_app_admin, target: db_app_admin, uid: "10001", gid: "10001", mode: 0400 }
      - { source: app_key, target: app_key, uid: "10001", gid: "10001", mode: 0400 }
    networks: [net-workers, net-data-vault]

  scheduler:
    <<: *plataforma
    command: php artisan schedule:work
    environment:
      HEFESTO_SUPERFICIE: worker
      DB_USERNAME: app_admin
      DB_PASSWORD_FILE: /run/secrets/db_app_admin
      APP_KEY_FILE: /run/secrets/app_key
    secrets:
      - { source: db_app_admin, target: db_app_admin, uid: "10001", gid: "10001", mode: 0400 }
      - { source: app_key, target: app_key, uid: "10001", gid: "10001", mode: 0400 }
    networks: [net-workers, net-data-vault]

  postgres:
    <<: *endurecido
    image: postgres@sha256:<digest>
    user: "70:70"
    tmpfs: *tmp
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_superusuario
    secrets:
      - { source: db_superusuario, target: db_superusuario, uid: "70", gid: "70", mode: 0400 }
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks: [net-data-vault]

  redis:
    <<: *endurecido
    image: redis@sha256:<digest>
    user: "999:999"
    tmpfs: *tmp
    command: ["redis-server", "/run/secrets/redis_conf"]   # requirepass dentro del archivo
    secrets:
      - { source: redis_conf, target: redis_conf, uid: "999", gid: "999", mode: 0400 }
    volumes:
      - redisdata:/data
    networks: [net-data-vault]

networks:
  net-public-edge: {}                    # única red con el túnel público
  net-api-core: { internal: true }
  net-private-admin: { internal: true }
  net-data-vault: { internal: true }
  net-workers: { internal: true }
  salida-tunel: {}                       # solo el conector del túnel privado; ver nota 1

volumes:
  pgdata: {}
  redisdata: {}

secrets:
  gateway_hmac: { file: ./secretos/gateway_hmac }
  app_key: { file: ./secretos/app_key }
  db_app_api: { file: ./secretos/db_app_api }
  db_app_admin: { file: ./secretos/db_app_admin }
  db_superusuario: { file: ./secretos/db_superusuario }
  redis_conf: { file: ./secretos/redis.conf }
  tunel_admin: { file: ./secretos/tunel_admin }
```

Notas honestas sobre la plantilla (todas se resuelven y prueban en B6):

1. **Una red `internal: true` no tiene salida.** El conector del túnel privado necesita llegar a su proveedor: por eso
   lleva una sexta red de salida en la que está **solo él**. La spec lista cinco; esta es la mínima desviación que
   hace funcionar el túnel. Alternativa sin sexta red: conector de Tailscale en el host rootless (no verificado).
2. **Salida de la aplicación** (correo, pasarela de pago, Odoo): `api`, `admin` y los workers quedan sin internet por
   diseño. Lo que necesite salir va por cola a un worker, y los workers salen por un proxy con lista blanca de
   destinos, único contenedor con salida. No está en la plantilla: su forma depende de la decisión de pasarela.
3. **Secretos como archivos:** Laravel no lee variables `*_FILE` por sí solo; hace falta un cargador mínimo en el
   arranque (leer el archivo, fijar la configuración, no registrar el valor). `postgres` sí admite
   `POSTGRES_PASSWORD_FILE`. Los archivos de `./secretos/` van con modo 0400 y fuera del repo.
4. **`read_only` con FrankenPHP/Octane:** las rutas de `tmpfs` (`/data`, `/config`, `storage/framework`) son las que
   suele necesitar; las vistas se precompilan en la imagen. No verificado: la lista exacta sale de arrancar la imagen.
5. **Rootless:** sin puertos por debajo de 1024, sin socket de Docker montado, sin `privileged`. Los `uid` de los
   secretos de compose fuera de Swarm no siempre se respetan; si no, se montan como volúmenes de solo lectura con el
   dueño correcto.
6. Las migraciones corren como tarea puntual con el rol migrador, no en el arranque de `api` ni de `admin`.

### 8.4 Pruebas de aceptación del despliegue (B6)

- Desde `web`: `api:8080` y `postgres:5432` no resuelven ni conectan; `gateway:8080` sí.
- Desde `gateway`: `postgres` y `admin` inalcanzables.
- `GET /admin` contra el servicio `api` → 404; `GET /api/v1/negocio` contra `admin` → 404.
- `docker inspect` de cada contenedor: `ReadonlyRootfs=true`, `CapDrop=[ALL]`, usuario distinto de 0,
  `no-new-privileges`.
- Petición a `/api/v1/*` sin firma válida → 401 en el gateway, sin llegar a PHP.
- Con el rol `app_api`, un `SELECT` sobre una tabla de backoffice → permiso denegado.

## 9. Riesgos y decisiones que solo puede tomar el dueño

1. **G2 (ferretería, panadería, viña, almacén, restaurante): ¿Odoo + POS o módulos propios?** La spec dice que Odoo
   es el maestro único de inventario, contabilidad y DTE. Recomendación: no portarlas como módulos; son configuración
   de Odoo más el POS. Solo las comandas de cocina del restaurante justificarían código propio. Portarlas igual cuesta
   ~10 planes y crea un segundo inventario.
2. **`hefesto-portal`: ¿migra a PostgreSQL y a Astro + React, o queda como excepción escrita?** Hoy es MariaDB,
   Blade e Inertia, con consola de operador en React. Y quién aplica el RLS en `hefesto-registro` y con qué modelo de
   permisos (§6).
3. **Astro en modo servidor que firma hacia el gateway.** El navegador no puede custodiar el secreto HMAC; la
   alternativa es renunciar a la firma por petición para clientes de navegador y dejar token + límite de tasa. Afecta
   también al POS y a calify-fit.
4. **Datos de salud humana y de menores (dental, salud, psicología, guardería, colegio): ¿misma base compartida o un
   segundo despliegue del mismo código («isla salud»)?** Recomendación: mismo repositorio, despliegue y base separados
   para esos rubros cuando llegue el primer cliente real; un fallo de RLS no debe poder cruzar fichas clínicas con una
   peluquería. Requiere además base de licitud y consentimiento según la Ley 21.719 antes de cualquier dato real.
5. **Privatizar ya los 32 repos** (27 + 5 duplicados) y fijar el **siguiente rubro tras veterinaria** según un cliente
   concreto, no según el catálogo.

Riesgos técnicos sin decisión pendiente: `Hefesto\Chile` en PHP no existe y bloquea B3; `@hefesto/core-wasm` sigue
marcado experimental y sin revisión criptográfica humana (`nucleo-v6.md:610`); el gateway aún no usa Redis ni nonce;
la firma de Filament 5 para visibilidad por tenant debe confirmarse en el vendor antes de sellar B4.

## 10. Límites de este análisis

- No se ejecutó, instaló ni compiló nada. Las plantillas de §8 y los contratos de §4 son diseño, no código probado.
- La agrupación sale de extraer tablas, columnas, rutas y roles con scripts sobre los 27 clones, más lectura dirigida
  de las tablas troncales citadas. No se leyeron uno por uno los servicios de dominio de las 27; la proporción
  «rescatable» de §5 es una estimación.
- No verificado: contenido de `hefesto-registro` (solo se leyó lo que el portal documenta de él), existencia de
  `Hefesto\Chile` fuera del scaffold, comportamiento de `read_only` y de los secretos con `uid` en Docker rootless, y
  la API exacta de Filament 5.
- Los conteos de planes son órdenes de magnitud; P1 y P2 los convierten en medida.
