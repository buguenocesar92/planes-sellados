# Venta de Puestos de Ferias (Graneros) — Catálogo funcional (Versión 2)

> **Qué es:** el sistema con que la Municipalidad de Graneros inscribe, asigna y vende puestos de sus ferias.
> **Frentes:** (1) formulario público de inscripción (ciudadano), (2) panel de gestión (Ferias, Formularios, Inscritos, Puestos, Dashboard, Historial, Usuarios, Reportes) y (3) la API que envía los correos, vouchers y sincroniza los datos.
> **Quiénes lo usan:** superadmin (`devs`), administrador (`admin`), vendedor, alcalde (solo lectura) y ciudadano.
> **Convención de cada tarea:** Qué es / Pasos / El sistema confirma / Quién. Cada tarea lleva exactamente una de las siguientes marcas de estado:
> - **[EN PRODUCCIÓN]**: desplegado, operativo y verificado en el entorno de producción (según informes del 7-nov-2026).
> - **[APROBADO, PENDIENTE DE DESPLIEGUE]**: diseño y código aprobados en planes y ramas listas para integración y despliegue a producción.
> - **[AL ACTIVAR BLAZE]**: requiere habilitación de servicios de Google Cloud Platform (Cloud Functions v2, Identity Platform) bajo el plan Blaze de Firebase.
> **Uso:** (1) guion de video demo de 8–12 min; (2) manual PDF "Cómo usar las nuevas funcionalidades y qué roles tienen acceso".

---

## 0. Cómo se levantó este catálogo (léelo antes de grabar)

Fuentes de verdad aplicadas en estricto orden de precedencia:
1. **Informes de despliegue a producción (7-nov-2026):**
   - [despliegue-front-hotfix-20261107.md](file:///home/cesar/Dev/reports/muni/ferias-20261106/despliegue-front-hotfix-20261107.md): PR #23 de `muni-graneros/venta-puestos` mergeada a `main` (commit `1131cea3`) y desplegada en Firebase Hosting (versión `sites/ferias-graneros/versions/921968c7b5e8a3d9`).
   - [despliegue-api-20261107.md](file:///home/cesar/Dev/reports/muni/ferias-20261106/despliegue-api-20261107.md): PR #33 de `muni-graneros/ferias-api-graneros` mergeada a `main` (commit `85840a36`), migraciones aplicadas (`firebase_identities`, `personal_access_tokens`), endpoints operativos en `/up` y `/api/v1/ferias`, y formulario temporal creado en producción.
   - [despliegue-api-2-20261107.md](file:///home/cesar/Dev/reports/muni/ferias-20261106/despliegue-api-2-20261107.md): segunda tanda (PR #34, sincronización) pausada preventivamente por hallazgos de seguridad antes de cualquier merge; por tanto, no está en producción.
2. **Notas de versión:**
   - [release-notes/venta-puestos.md](file:///home/cesar/Dev/reports/muni/ferias-20261106/release-notes/venta-puestos.md)
   - [release-notes/ferias-api-graneros.md](file:///home/cesar/Dev/reports/muni/ferias-20261106/release-notes/ferias-api-graneros.md)
3. **Planes aprobados en `planes/`:**
   - [vp-permisos-granulares](file:///home/cesar/Dev/reports/muni/ferias-20261106/planes/vp-permisos-granulares/plan.md): permisos granulares del admin como fuente única (`permisos.js`), denegación por defecto y comprobación en UI/backend.
   - [vp-equivalencia-procedencia](file:///home/cesar/Dev/reports/muni/ferias-20261106/planes/vp-equivalencia-procedencia/plan.md): tabla de mapeo de procedencia ("Otra Comuna" → "Público General").
   - [vp-catalogo-sectores](file:///home/cesar/Dev/reports/muni/ferias-20261106/planes/vp-catalogo-sectores/plan.md): catálogo editable de sectores y puestos mediante callable `adminGuardarSectores`.
   - [vp-plantillas-feria](file:///home/cesar/Dev/reports/muni/ferias-20261106/planes/vp-plantillas-feria/plan.md): clonación y plantillas de ferias mediante callables `adminCrearFeriaDesdePlantilla` y `adminGuardarPlantilla`.
   - [vp-reportes-exportacion](file:///home/cesar/Dev/reports/muni/ferias-20261106/planes/vp-reportes-exportacion/plan.md): reportes avanzados y exportación en servidor mediante callable `reporteExportar`.
   - [vp-bitacora](file:///home/cesar/Dev/reports/muni/ferias-20261106/planes/vp-bitacora/plan.md): consulta paginada y exportación de bitácora mediante callable `bitacoraConsultar`.
   - [vp-matriz-final](file:///home/cesar/Dev/reports/muni/ferias-20261106/planes/vp-matriz-final/plan.md): matriz oficial nov. 2026 de 3 columnas (`Residentes La Compañía`, `Residentes Graneros`, `Público General`), 13 filas, 39 reglas y botón de carga en el editor.
   - [vp-panel-formularios](file:///home/cesar/Dev/reports/muni/ferias-20261106/planes/vp-panel-formularios/plan.md) y [api-formularios-admin](file:///home/cesar/Dev/reports/muni/ferias-20261106/planes/api-formularios-admin/plan.md): pantalla «Formularios» del panel para crear, configurar preguntas accesibles, programar y vincular formularios sin feria.
   - [vp-e2e-flujo](file:///home/cesar/Dev/reports/muni/ferias-20261106/planes/vp-e2e-flujo/plan.md): suite E2E completa y venta validada en servidor (`registrarVenta`).
   - [api-textos-notificaciones](file:///home/cesar/Dev/reports/muni/ferias-20261106/planes/api-textos-notificaciones/plan.md): personalización de textos de formulario y los 4 correos por feria, con versiones inmutables.
   - [api-sinferia-endurecimiento](file:///home/cesar/Dev/reports/muni/ferias-20261106/planes/api-sinferia-endurecimiento/plan.md): cobro de cupo al confirmar y lista de espera.

### Estado general de los componentes

| Componente / Funcionalidad | Dónde reside | Estado actual |
|---|---|---|
| Formulario de forasteros con combobox de comuna (346 comunas) | `app/src/components/FormularioInscripcion.jsx`, `lib/comunasChile.js` | **[EN PRODUCCIÓN]** |
| Reglas de backend y API para inscripción de forasteros y cupos | `app/Http/Controllers/Ferias/InscripcionController.php`, `app/Ferias/` | **[EN PRODUCCIÓN]** |
| Formularios de inscripción sin feria (comandos artisan) | `app/Console/Commands/Formulario*.php` (API `85840a36`) | **[EN PRODUCCIÓN]** |
| Formulario temporal en producción (`Bn1qSWPiSiHbYQ6pD5TQ`) | Firebase Hosting y API (`https://ferias.municipalidadgraneros.cl/inscripcion/Bn1qSWPiSiHbYQ6pD5TQ`) | **[EN PRODUCCIÓN]** |
| Gestión de ferias: pestañas Activas/Inactivas, búsqueda, paginación | `app/src/components/GestionFerias.jsx` | **[EN PRODUCCIÓN]** |
| Cierre de sesión por inactividad (2 h) y revalidación cada 5 min | `app/src/components/AuthGuard.jsx` | **[EN PRODUCCIÓN]** |
| Matriz oficial nov. 2026 de 3 columnas y botón de carga en el editor | `app/src/lib/matrizOficialNov2026.js`, `MatrizPrecios.jsx` | **[APROBADO, PENDIENTE DE DESPLIEGUE]** |
| Equivalencias de procedencia por feria ("Otra Comuna" → "Público General") | `app/src/lib/precioDinamicoFeria.js`, `precioVenta.js` | **[APROBADO, PENDIENTE DE DESPLIEGUE]** |
| Pantalla «Formularios» en el panel (constructor visual de preguntas) | `app/src/components/GestionFormularios.jsx`, `api-formularios-admin` | **[APROBADO, PENDIENTE DE DESPLIEGUE]** |
| Textos de formulario y plantillas de 4 correos por feria | `api-textos-notificaciones` (MariaDB + Firestore) | **[APROBADO, PENDIENTE DE DESPLIEGUE]** |
| Permisos granulares efectivos como fuente única (`permisos.js`) | `app/src/lib/permisos.js`, componentes del panel | **[APROBADO, PENDIENTE DE DESPLIEGUE]** |
| Venta validada en servidor (`registrarVenta` callable) | `app/functions/src/venta/`, Cloud Functions v2 | **[AL ACTIVAR BLAZE]** |
| Segundo factor SMS (MFA) para operadores | Firebase Auth / Identity Platform | **[AL ACTIVAR BLAZE]** |
| Catálogo de sectores editable por servidor (`adminGuardarSectores`) | `app/functions/`, Cloud Function callable | **[AL ACTIVAR BLAZE]** |
| Pantalla de reportes avanzados y exportación XLSX/CSV en servidor | `app/src/pages/reportes.astro`, callable `reporteExportar` | **[AL ACTIVAR BLAZE]** |
| Bitácora consultable con filtros avanzados (`bitacoraConsultar`) | `app/functions/`, Cloud Function callable | **[AL ACTIVAR BLAZE]** |
| Plantillas de feria y clonación (`adminCrearFeriaDesdePlantilla`) | `app/functions/`, Cloud Function callable | **[AL ACTIVAR BLAZE]** |

### Correcciones esenciales respecto a versiones anteriores del catálogo

1. **Formulario de forasteros con comuna (YA EXISTE Y ESTÁ EN PRODUCCIÓN):** La versión anterior indicaba erróneamente que la pantalla de inscripción seguía con la pregunta "Local / Otra Comuna" y texto libre. El hotfix desplegado y verificado el 7-nov en producción reemplazó dicha pregunta por un combobox accesible (`role=combobox`) con las 346 comunas oficiales de Chile (CUT SUBDERE) y autocompletado insensible a tildes y a la "ñ". Si la persona escribe o selecciona "Graneros", el sistema bloquea el envío y muestra inline y en el resumen: *"La inscripción es solo para personas que no viven en Graneros."* La procedencia la fija automáticamente el servidor como "Otra Comuna".
2. **Formularios sin feria (YA EXISTEN):** La versión previa afirmaba que los formularios sin feria no estaban integrados. En la API están **[EN PRODUCCIÓN]** (comandos `ferias:formulario-crear`, `formulario-estado`, `formulario-inscritos` y `formulario-recontar`), y se verificó en producción la creación y respuesta del formulario público temporal `Bn1qSWPiSiHbYQ6pD5TQ`. En el panel de gestión, la interfaz gráfica con constructor visual de preguntas está **[APROBADO, PENDIENTE DE DESPLIEGUE]**.
3. **Matriz de 3 columnas oficiales (YA EXISTE):** Se corrigió la matriz anterior que duplicaba montos en procedencias. Con el plan `vp-matriz-final`, la matriz municipal oficial tiene 3 columnas independientes (`Residentes La Compañía`, `Residentes Graneros`, `Público General`), 13 filas y 39 reglas con paridad en Molino Sur (impares) y Molino Norte (pares). Se incorpora al editor el botón *"Cargar matriz oficial (nov. 2026)"* (**[APROBADO, PENDIENTE DE DESPLIEGUE]**).
4. **Equivalencias de procedencia (YA EXISTE):** Se resuelve la relación entre la procedencia fija del formulario ("Otra Comuna") y las categorías de la matriz mediante la tabla de equivalencias por feria (`equivalenciasProcedencia`), que mapea "Otra Comuna" a "Público General" (**[APROBADO, PENDIENTE DE DESPLIEGUE]**).
5. **Permisos granulares del administrador:** El plan `vp-permisos-granulares` define la fuente única (`permisos.js`), con denegación por defecto (si el admin no tiene permisos explícitos en su ficha, sus acciones se bloquean con `aria-disabled` en UI y 403 en backend) (**[APROBADO, PENDIENTE DE DESPLIEGUE]**).
6. **Duración de sesión:** En el panel solo opera el cierre por inactividad (2 horas por omisión, revalidación cada 5 minutos). La duración absoluta de sesión no se aplica en el navegador; la gobierna el backend (token Sanctum de 480 minutos y antigüedad máxima de MFA de 720 minutos).

---

# El elenco (personajes ficticios, sin datos reales)

Todos los personajes son ficticios, con identificadores generados para efectos de manual y video (`demo/assets/<nombre>.png`), sin relación con personas reales:

- **Marta Olivares** — Administradora (`admin`), Fomento Productivo. Configura ferias, carga la matriz oficial, asigna puestos y revisa inscripciones. · `marta.png` (mujer de 45 años, blazer azul).
- **Tomás Rivera** — Superadmin (`devs`). Mantiene el sistema, gestiona cuentas y emite códigos de autorización. · `tomas.png` (hombre de 35 años, camisa a cuadros).
- **Paula Fuentes** — Vendedora de terreno (`vendedor`). Atiende en el mesón de la feria y registra ventas según la matriz. · `paula.png` (mujer de 28 años, chaleco reflectante).
- **Rodrigo Valdés** — Alcalde (solo lectura). Supervisa indicadores agregados en el Dashboard e Historial sin acceso a datos personales completos. · `rodrigo.png` (hombre de 58 años, traje oscuro).
- **Carlos Mena** — Ciudadano con residencia en Rengo. Se inscribe en el formulario público como postulante forastero. · `carlos.png` (hombre de 40 años, gorro de lana).
- **Rosa Aguirre** — Ciudadana con residencia en Graneros. Intenta inscribirse en el formulario público y el sistema le indica las vías de atención presencial municipal. · `rosa.png` (mujer de 62 años, pelo recogido).

---

# El recorrido de un caso (hilo conductor del video)

Marta crea la **Feria de Primavera**: define sus sectores y, en vez de ingresar reglas a mano, pulsa el botón **"Cargar matriz oficial (nov. 2026)"**, que puebla en el editor las 3 columnas tarifarias oficiales (Residentes La Compañía, Residentes Graneros y Público General) con paridad Sur (impar) y Norte (par). Configura la equivalencia para que las postulaciones de "Otra Comuna" cobren como "Público General" y establece la **agenda de pagos** (200 puestos el 8 de diciembre y 200 el 9). Marta **abre las inscripciones** públicas y Tomás le asigna a Paula la feria.

En paralelo, para postulantes sin feria definida, el municipio abre un **formulario independiente**. **Carlos** (de Rengo) accede al formulario público, busca su comuna en el autocompletado y postula; **Rosa** (de Graneros) intenta hacerlo y el formulario le explica que la vía web es exclusiva para personas de fuera de Graneros. Carlos recibe el correo de confirmación, pulsa el enlace dentro de las 48 horas y obtiene su comprobante con folio `INS-XXXXXXXX` (si el cupo se hubiese completado, el sistema le habría informado su ingreso a lista de espera).

Marta revisa el panel de inscritos (viendo el RUT parcial protegido), **asigna a Carlos un puesto**, y el sistema le remite automáticamente el voucher por correo electrónico con la fecha de pago programada. El día de la feria, **Paula atiende en mesón** y vende un puesto: el precio se autocalcula de forma exacta gracias a la matriz y a la agenda de pagos. Al cierre, **Rodrigo** accede al Dashboard e Historial para auditar la recaudación y los movimientos (sin visualización de datos personales sensibles). Todas las sesiones se mantienen protegidas ante inactividad.

---

# Parte 1 · La puerta pública (ciudadano)

## 1.1 Inscribirse en una feria o formulario público (solo personas de fuera de Graneros) [EN PRODUCCIÓN]
- **Qué es:** formulario web accesible donde el ciudadano postula a un puesto. Es **exclusivo para personas que no residen en Graneros**; no contiene la pregunta de residencia y valida la comuna contra la lista oficial.
- **Pasos (Carlos):**
  1. Ingresa al enlace `/inscripcion/{id}` (sea de una feria o de un formulario independiente).
  2. Completa nombre completo, RUT, celular (formato `9 1234 5678`), correo electrónico, giro o rubro, y opcionalmente edad (18–100) y género.
  3. En **"Comuna donde vives"**, tipea en el combobox accesible (`role=combobox`): el sistema busca en tiempo real sobre las 346 comunas oficiales de Chile (CUT SUBDERE) ignorando tildes y mayúsculas.
  4. Selecciona su comuna ("Rengo").
  5. Responde las preguntas adicionales si el formulario las tiene configuradas.
  6. Marca la casilla obligatoria de consentimiento de tratamiento de datos personales y presiona **Enviar inscripción**.
- **El sistema confirma:** pantalla de éxito con título **"Revisa tu correo"** y mensajes:
  - *"Te enviamos un correo para confirmar tu inscripción. Revisa tu bandeja de entrada y el spam."*
  - *"Tu inscripción se completa cuando confirmas desde el enlace que te enviamos al correo."*
- **Errores reales y casos de borde:**
  - Sin comuna elegida: *"Indica la comuna donde vives."*
  - Comuna fuera de lista: *"Elige tu comuna de la lista."*
  - Comuna Graneros seleccionada (Rosa): mensaje inline y en el bloque superior de errores: *"La inscripción es solo para personas que no viven en Graneros."* (el backend además responde error 422 con código `comuna_no_permitida`, impidiendo cualquier omisión).
  - Nombre menor a 3 caracteres: *"Ingresa tu nombre completo (mínimo 3 caracteres)."*
  - RUT con formato o dígito verificador inválido: *"RUT inválido. Revisa el número y el dígito verificador."*
  - Celular no móvil: *"Teléfono inválido. Usa un celular: 9 1234 5678."*
  - Correo inválido: *"Correo electrónico inválido."*
  - Edad fuera de rango: *"La edad debe estar entre 18 y 100 años."*
  - Rubro omitido: *"Indica el giro o rubro."*
  - Consentimiento no marcado: *"Debes aceptar el tratamiento de tus datos para inscribirte."*
  - Feria cerrada: título **"Inscripciones cerradas"** · *"Las inscripciones para esta feria no están abiertas."*
  - Feria inactiva: *"Esta feria no está activa y no recibe inscripciones."*
  - Fuera de la ventana de fechas: [TEXTO POR CONFIRMAR].
  - Límite de frecuencia por IP: título **"Demasiados intentos"** · *"Demasiados intentos. Espera unos minutos e intenta de nuevo."*
  - Falla en validación de bot / App Check: título **"No pudimos verificar el formulario"** · *"No pudimos verificar el formulario. Recarga la página e intenta de nuevo."*
  - Falla general o servicio caído: título **"No pudimos enviar tu inscripción"** · *"Servicio no disponible. Intenta nuevamente en unos minutos."* junto con el aviso de asistencia presencial en Fomento Productivo.
- **Quién:** ciudadano (sin necesidad de cuenta de usuario).

## 1.2 Confirmar la inscripción desde el correo [EN PRODUCCIÓN]
- **Qué es:** mecanismo de doble opt-in. La postulación nace en estado "por confirmar" y no es válida hasta que el ciudadano verifique su correo dentro del plazo de 48 horas. Al confirmar, el sistema descuenta atómicamente el cupo disponible.
- **Pasos (Carlos):**
  1. Carlos abre en su bandeja de entrada el correo *"Confirma tu inscripción — <Nombre de Feria o Formulario>"*.
  2. Presiona el botón **Confirmar mi inscripción**.
- **El sistema confirma:**
  - **Con cupo disponible:** pantalla con el mensaje *"Tu inscripción quedó confirmada. Este es tu número: INS-XXXXXXXX"* y el aviso *"La municipalidad revisará tu inscripción y te avisará por correo cuando se te asigne un puesto. Revisa también la carpeta de correo no deseado."*
  - **Cupo completado entre la postulación y la confirmación:** la inscripción pasa al estado `lista_espera` y muestra en pantalla: *"El cupo se completó. Quedaste en lista de espera; la municipalidad te contactará si se libera un lugar."*
  - **Enlace vencido (>48 horas), ya utilizado o adulterado:** pantalla genérica segura: *"Si ya confirmaste tu inscripción, no necesitas hacer nada. Si no, vuelve a inscribirte en el formulario de la feria."* (no revela existencia previa de postulaciones).
- **Quién:** ciudadano.

## 1.3 Postulación en formulario temporal o sin feria [EN PRODUCCIÓN]
- **Qué es:** postulación pública a través de un formulario independiente no vinculado inicialmente a ninguna feria (como el formulario temporal desplegado en producción `Bn1qSWPiSiHbYQ6pD5TQ`).
- **Pasos:** el postulante sigue el mismo flujo de 1.1 y 1.2 desde la URL propia del formulario.
- **El sistema confirma:** generación del número de confirmación. Las confirmaciones cuentan contra el cupo propio del formulario y, al vincularse posteriormente a una feria, se traspasan íntegramente a ella.
- **Quién:** ciudadano.

---

# Parte 2 · Entrar al sistema y mantenerse dentro

## 2.1 Iniciar sesión [EN PRODUCCIÓN]
- **Qué es:** acceso seguro de funcionarios y operadores municipales al panel administrativo (`https://ferias.municipalidadgraneros.cl/`).
- **Pasos:** ingresa correo y contraseña en la pantalla "Sistema de Gestión · Venta de Puestos" y pulsa **Iniciar Sesión**.
- **El sistema confirma:** acceso al panel según el rol: superadmin, administrador y alcalde ingresan a **Gestión de Ferias**; el vendedor accede directamente al panel de su feria asignada.
- **Errores reales:**
  - *"Correo o contraseña incorrectos"*
  - *"El formato del correo electrónico es inválido"*
  - *"Esta cuenta ha sido deshabilitada"*
  - *"Demasiados intentos fallidos. Intenta de nuevo más tarde"*
  - *"Error de conexión. Verifica tu internet"*
  - Cuenta desactivada: *"<Nombre>, tu cuenta ha sido desactivada. Contacta al administrador para más información."*
  - Sin ficha de operador: *"No se encontró la ficha de usuario. Contacta al administrador."*
  - Vendedor sin feria: *"Sin Ferias Asignadas · No tienes ferias asignadas. Contacta al administrador."*
- **Quién:** todos los operadores (devs, admin, vendedor, alcalde).

## 2.2 Sesión que se cuida sola (inactividad y revalidación) [EN PRODUCCIÓN]
- **Qué es:** protección activa del panel en el navegador. Cierra la sesión tras 2 horas de inactividad del operador y comprueba cada 5 minutos en tiempo real que la cuenta continúe habilitada.
- **Pasos / Comportamiento:**
  1. Si transcurren 2 horas sin eventos de mouse, teclado o scroll, el panel cierra la sesión local.
  2. Cada 5 minutos el cliente contacta al backend para revalidar la vigencia del usuario. Si un administrador desactiva una cuenta, el operador es expulsado en tiempo real.
  3. Al cerrar la pestaña del navegador, la sesión expira inmediatamente.
  4. La expiración absoluta la fija el backend (token Sanctum de 480 minutos y MFA de 720 minutos).
- **El sistema confirma (mensajes):**
  - *"Tu sesión se cerró por inactividad. Inicia sesión nuevamente."*
  - *"Tu cuenta fue desactivada. Contacta al administrador."*
  - *"Tu sesión fue revocada. Inicia sesión nuevamente."*
  - *"No se pudo verificar tu cuenta. Revisa la conexión e inténtalo de nuevo."* (una falla transitoria de red no expulsa al usuario).
- **Quién:** todos los operadores.

## 2.3 Segundo factor por SMS (MFA) para operadores [AL ACTIVAR BLAZE]
- **Qué es:** comprobación de identidad mediante código numérico enviado por SMS al celular del funcionario.
- **Requisitos de activación:** requiere la migración irreversible a Identity Platform en Google Cloud Platform, configuración de política SMS restringida a Chile (`CL` / `+56`), teléfonos de prueba y plan Blaze activo. Actualmente se encuentra preparado en código pero apagado (`PUBLIC_EXIGIR_MFA_OPERADORES=false`).
- **Pasos (cuando esté activo):**
  1. El operador ingresa correo y contraseña.
  2. El sistema indica: *"Se requiere un segundo factor para continuar."* y *"Factor SMS: <teléfono>"*.
  3. Presiona **Solicitar código**; recibe el SMS institucional.
  4. Ingresa el código en **Código SMS** y pulsa **Validar código**.
- **El sistema confirma:** *"Código enviado. Revisa el teléfono terminado en …"*; ingresa al panel.
- **Errores reales preparados:**
  - *"El código MFA no es válido."*
  - *"El código MFA expiró. Solicita uno nuevo."*
  - *"Se alcanzó el límite temporal de SMS. Inténtalo más tarde."*
  - *"No se pudo validar el captcha. Inténtalo nuevamente."*
  - *"El teléfono del segundo factor no es válido."*
  - *"Error de conexión durante la verificación MFA."*
  - Sin factor registrado: *"Tu cuenta operativa debe tener un segundo factor inscrito. Contacta al administrador."*
- **Quién:** devs, admin, vendedor (no aplica a alcalde).

---

# Parte 3 · Las ferias (configuración)

## 3.1 Gestionar la lista de ferias: pestañas, búsqueda y páginas [EN PRODUCCIÓN]
- **Qué es:** vista principal de **Gestión de Ferias**, con separación visual entre ferias activas e inactivas, barra de búsqueda y paginación de 6 en 6.
- **Pasos (Marta):**
  1. Ingresa a **Gestión de Ferias**; visualiza las pestañas **Activas (n)** e **Inactivas (n)** con sus respectivos conteos.
  2. Escribe en **"Buscar por nombre, ubicación o descripción"**.
  3. Navega con los controles **Anterior / Siguiente** ("Mostrando 1–6 de N · Página X de Y").
- **El sistema confirma:** tarjetas con etiqueta **Activa** o **Desactivada**. Mensajes ante búsqueda sin resultados: *"No hay ferias activas que coincidan con la búsqueda"* (o *inactivas*), y *"No hay ferias registradas"* si la lista está vacía.
- **Quién:** devs, admin, alcalde (solo lectura); vendedor accede solo a su feria asignada.

## 3.2 Feria "activa" vs. formulario "abierto" [EN PRODUCCIÓN]
- **Qué es:** independencia de estados operativos. Una feria **Activa** permite registrar ventas en mesón. Un formulario **Abierto** recibe postulaciones ciudadanas. Al desactivar una feria, el sistema **cierra automáticamente** su formulario público.
- **Pasos:**
  1. Marta activa la feria con el interruptor **Activar/Desactivar** en la tarjeta.
  2. En la sección **Inscritos**, presiona **Abrir inscripciones**.
  3. Si desactiva la feria, el formulario se cierra en la misma transacción.
- **El sistema confirma:** avisos *"Feria activada"* / *"Feria desactivada"*; en inscritos: *"Inscripciones abiertas"* / *"Inscripciones cerradas"*.
- **Comportamiento en venta:** con feria desactivada, la venta nueva se bloquea: *"Esta feria está inactiva: no se pueden registrar ventas nuevas. Los pagos y las correcciones siguen disponibles."*
- **Quién:** devs directo; admin mediante código de autorización.

## 3.3 Crear o editar una feria [EN PRODUCCIÓN]
- **Qué es:** configuración general de la feria: nombre, descripción, fechas, ubicación, límite diario de ventas, normas del comprobante y sectores.
- **Pasos:** pulsa **Crear Nueva Feria** (o **Editar**), completa los campos obligatorios y selecciona **Guardar**.
- **El sistema confirma:** *"Feria creada correctamente"* / *"Feria actualizada correctamente"*.
- **Errores reales:** *"Por favor completa todos los campos obligatorios"* · *"Las normas del comprobante necesitan al menos una norma numerada (1., 2., …)"* · *"Error al guardar la feria"* · *"Error al eliminar la feria"*. Confirmación de eliminación: *"¿Estás seguro de eliminar esta feria? Esta acción no se puede deshacer."* → *"Feria eliminada correctamente"*.
- **Quién:** devs directo; admin con código de autorización.

## 3.4 Matriz de precios dinámica por feria con matriz oficial de 3 columnas [APROBADO, PENDIENTE DE DESPLIEGUE]
- **Qué es:** motor de cálculo tarifario basado en reglas por sector, rango de puestos, paridad, procedencia, rubro, prioridad y precio. Incorpora la **matriz oficial de noviembre de 2026** estructurada en **3 columnas independientes**:
  1. `Residentes La Compañía`
  2. `Residentes Graneros`
  3. `Público General`
  Consta de **13 filas oficiales (39 reglas en total)** basadas en la zonificación municipal:
  - **MOLINO SUR** (impares del Sector Molino): 1 al 157 ($74.000 / $111.000 / $148.000), 159 al 297 ($49.000 / $74.000 / $99.000), 299 al 567 ($41.000 / $62.000 / $82.000), 569 al final ($37.000 / $55.000 / $74.000).
  - **MOLINO NORTE** (pares del Sector Molino): 2 al 224 ($74.000 / $111.000 / $148.000), 226 al 380 ($49.000 / $74.000 / $99.000), 382 al 706 ($41.000 / $62.000 / $82.000), 708 al final ($37.000 / $55.000 / $74.000).
  - **MOLINO – Zona no numerada**: 1 al final ($24.000 / $36.000 / $48.000).
  - **TRANQUE**: 1 al 196 ($66.000 / $99.000 / $132.000), 197 al 233 ($37.000 / $55.000 / $74.000).
  - **ESTACIONAMIENTOS**: 1 al final ($150.000 para residentes de La Compañía y Graneros; **No aplica** / `null` para Público General: esa combinación no se vende).
  - **AMBULANTES**: 1 al final ($12.000 tarifa plana para las tres categorías).
- **Pasos (Marta):**
  1. Dentro de la edición de la feria, se dirige a la sección **Matriz de precios**.
  2. Para cargar la matriz completa municipal, presiona el botón **"Cargar matriz oficial (nov. 2026)"**.
  3. El sistema abre el modal de confirmación con el texto exacto:
     - Título: *"¿Cargar la matriz oficial (nov. 2026)?"*
     - Mensaje: *"Se reemplazarán las reglas del editor (N actualmente) por las de la matriz oficial del municipio.\n\nNo se guarda nada todavía: revisa las reglas y presiona «Guardar». Al guardar se crea una nueva versión de la tarifa y la anterior queda en el historial para volver a ella."*
  4. Presiona **"Cargar en el editor"**.
  5. El editor carga las 39 reglas y muestra el estado:
     - *"Matriz oficial cargada en el editor: 39 reglas. Aún no está guardada: revisa y presiona «Guardar»."*
     - Si la feria carece de algún sector oficial, el sistema lo indica: *"No se cargaron estas filas:"* junto con el motivo exacto (*"la feria no tiene ese sector"*, *"más de un sector corresponde a esa fila"* o *"el sector «X» tiene Y puestos"*).
  6. Para reglas personalizadas, usa **+ Regla**: define Sector, rango Desde–Hasta, Paridad (*No aplica / Impares / Pares*), Residencia/Procedencia, Rubro, Prioridad y Precio (o marca **No aplica**).
  7. Pulsa **Guardar**.
- **El sistema confirma:**
  - En el editor: panel verde *"Matriz lista para guardar"* · *"No hay rangos inválidos ni cruces ambiguos con la misma prioridad."* (o panel rojo con la lista de inconsistencias).
  - Al guardar: registro inmutable en el historial: *"Tarifa de la feria "<nombre>" actualizada (versión N)"*.
- **Errores reales:** *"La regla N no tiene sector."* · *"La regla N tiene un rango o ubicación inválida."* · *"La regla N debe tener un precio entero positivo."* · *"La regla N no puede combinar rango y ubicación."* · *"La regla N solo puede usar paridad con un rango numérico."* · *"La regla N tiene una prioridad inválida."* · *"Las reglas X y Y se solapan sin prioridad explícita distinta."*
- **Efecto en la venta (Paula):** el precio se resuelve automáticamente. Si un puesto no cuenta con regla para la procedencia elegida, la venta se bloquea con el mensaje: *"Este puesto no tiene precio configurado. Pídele al administrador que lo cargue en Gestión de Ferias"* (o *"Hay puestos sin precio para la procedencia elegida. No se puede guardar la venta."*).
- **Quién:** devs directo; admin con código de autorización.

## 3.5 Agenda de pago por feria [EN PRODUCCIÓN]
- **Qué es:** programación municipal que distribuye el pago de los puestos en fechas específicas para evitar aglomeraciones en mesón.
- **Pasos (Marta):**
  1. En **Agenda de pagos**, presiona **+ Bloque**.
  2. Define la fecha del calendario y la cantidad de puestos.
  3. Asigna puestos automáticamente con **Asignar primeros** (consecutivos disponibles) o mediante **Seleccionar puestos (n)** (selección manual en grilla).
  4. Guarda la feria.
- **El sistema confirma:** cada venta realizada sobre un puesto de la agenda hereda automáticamente la fecha programada, reflejándose en el comprobante (voucher) como **"Pago programado: <fecha>"** y en el Dashboard.
- **Errores reales:** *"El bloque N tiene una fecha inválida."* · *"El bloque N debe tener una cantidad positiva de puestos."* · *"El bloque N indica X puestos, pero selecciona Y."* · *"El puesto … está repetido en el bloque N."* · *"El puesto … está asignado a más de un bloque."* · *"El bloque N tiene un identificador repetido."* · *"El bloque N contiene un puesto inválido."*
- **Quién:** devs; admin con código.

## 3.6 Código de autorización [EN PRODUCCIÓN]
- **Qué es:** mecanismo de doble control para acciones de riesgo administrativo (editar feria, activar/desactivar, eliminar feria, asignar vendedores, corregir o anular ventas).
- **Pasos:** al ejecutar la acción, el sistema solicita un código de 6 dígitos de un solo uso. Tomás (devs o autorizador) ingresa a **Tu Código de Autorización**, selecciona la feria, genera el código y se lo proporciona a Marta.
- **El sistema confirma:** *"Edición autorizada por Tomás Rivera"*; el autorizador queda registrado en la bitácora de auditoría.
- **Quién:** solicita: admin o vendedor; emite: devs o usuarios con permiso de autorización.

## 3.7 Asignar vendedores a una feria [EN PRODUCCIÓN]
- **Qué es:** vinculación de operadores de venta a una feria específica para restringir su alcance operativo.
- **Pasos:** en la tarjeta de la feria, selecciona **Asignar vendedores**, marca a Paula y guarda.
- **El sistema confirma:** *"Vendedores asignados correctamente"* (evento `vendedor_asignado` en historial).
- **Quién:** devs directo; admin con código.

## 3.8 Configurar equivalencias de procedencia por feria [APROBADO, PENDIENTE DE DESPLIEGUE]
- **Qué es:** tabla de traducción configurable por feria (`equivalenciasProcedencia`) que resuelve la correspondencia entre la procedencia asignada a las postulaciones públicas ("Otra Comuna") y las categorías oficiales de la matriz tarifaria ("Público General").
- **Pasos:** en la configuración avanzada de la feria, se define la regla de equivalencia: `{"Otra Comuna": "Público General"}`.
- **El sistema confirma:** al vender un puesto a un postulante forastero, el calculador tarifario asigna automáticamente el precio correspondiente a "Público General". Si no existe regla de equivalencia ni regla directa, el puesto queda sin precio (falla segura).
- **Quién:** devs; admin con código.

## 3.9 Textos del formulario y plantillas de correo por feria [APROBADO, PENDIENTE DE DESPLIEGUE]
- **Qué es:** personalización independiente por feria de los textos explicativos del formulario público y de las plantillas de los 4 correos automáticos (`confirmar_inscripcion`, `inscripcion_confirmada`, `puesto_asignado`, `recordatorio`), conservando versiones inmutables en base de datos.
- **Pasos:** en Gestión de Ferias, accede a la pestaña de textos y notificaciones, modifica el contenido y guarda la nueva versión.
- **El sistema confirma:** *"Textos de la feria actualizados (versión N)"* [TEXTO POR CONFIRMAR]. Las notificaciones enviadas a partir de ese momento adoptan la versión vigente.
- **Quién:** devs y admin.

## 3.10 Catálogo de sectores y puestos editable desde el panel (`adminGuardarSectores`) [AL ACTIVAR BLAZE]
- **Qué es:** módulo que permite a administradores con permiso `gestion_puestos` editar la definición de sectores (nombres, cupos de puestos, colores accesibles con contraste AA, ubicaciones especiales) validada y resguardada íntegramente en servidor por la Cloud Function callable `adminGuardarSectores`.
- **Comportamiento:** bloquea reducciones de puestos si existen puestos vendidos o puestos extra creados, exige confirmación ante eventuales desajustes con la matriz de precios, actualiza la versión optimista `sectoresVersion` y audita la operación en una sola transacción. Con funciones apagadas, la interfaz se presenta deshabilitada con el aviso: *"Disponible al activar el plan Blaze"*.
- **Quién:** devs y admin con permiso explícito `gestion_puestos`.

## 3.11 Crear feria desde plantilla o copiando otra (`adminCrearFeriaDesdePlantilla`) [AL ACTIVAR BLAZE]
- **Qué es:** duplicación de configuraciones complejas (sectores, matriz de precios oficial, agenda y normas) hacia una nueva feria a partir de una plantilla guardada o feria anterior mediante Cloud Functions callables (`adminCrearFeriaDesdePlantilla` y `adminGuardarPlantilla`).
- **Quién:** devs y admin con permiso `gestion_ferias`.

---

# Parte 4 · Usuarios y permisos

## 4.1 Crear, activar y editar usuarios en el panel [EN PRODUCCIÓN]
- **Qué es:** módulo de **Gestión de Usuarios** para administrar las cuentas del personal municipal.
- **Pasos (Tomás):**
  1. Ingresa a **Gestión de Usuarios** → **Crear cuenta de acceso**.
  2. Completa nombre, correo institucional, contraseña segura y asigna el rol: `devs`, `admin`, `vendedor` o `alcalde`.
  3. Si es vendedor, asigna las ferias correspondientes.
  4. Permite editar datos, **activar o desactivar** cuentas, o emitir correos de restablecimiento de contraseña.
- **El sistema confirma:**
  - *"Usuario creado exitosamente: <correo>"*
  - *"Usuario actualizado exitosamente"*
  - *"Usuario activado exitosamente"* / *"Usuario desactivado exitosamente"*
  - *"Se envió un correo a <correo> para restablecer su contraseña."*
  - *"Usuario eliminado exitosamente"* junto con el recordatorio: *"Se quitó el acceso al panel. La cuenta de correo sigue existiendo en Firebase: <correo>. Para eliminarla del todo hay que hacerlo desde la consola de Firebase."*
- **Errores reales:** *"Por favor complete todos los campos obligatorios"* · *"La contraseña debe tener al menos 6 caracteres"* · *"Este correo electrónico ya está en uso"* · *"Correo electrónico inválido"*. Quien no sea superadmin recibe: *"Acceso Restringido · No tienes permisos para acceder a la gestión de usuarios."*
- **Quién:** superadmin (`devs`).

## 4.2 Permisos granulares efectivos del administrador (`permisos.js`) [APROBADO, PENDIENTE DE DESPLIEGUE]
- **Qué es:** aplicación efectiva de los **8 permisos granulares** del administrador como fuente única de verdad compartida entre el panel y el backend:
  1. `gestion_ferias`: Crear, editar y eliminar ferias.
  2. `gestion_puestos`: Gestionar puestos y abrir jornada.
  3. `ventas`: Registrar y cobrar ventas.
  4. `historial`: Ver historial del sistema.
  5. `sobrescribir_ventas`: Corregir ventas ya registradas.
  6. `eliminar_ventas`: Anular ventas de puestos.
  7. `agregar_puestos`: Agregar puestos a un sector.
  8. `eliminar_puestos`: Eliminar puestos de un sector.
- **Regla de denegación por omisión:** un administrador que no tenga un permiso asignado explícitamente en su ficha carece de él por completo. En la interfaz gráfica, los botones y acciones que requieren dicho permiso se presentan deshabilitados con atributo `aria-disabled="true"` y tooltip explicativo.
- **El sistema confirma:**
  - En la interfaz: *"Tu cuenta no tiene el permiso «<Permiso>». Las acciones que lo requieren están deshabilitadas: pídeselo a un superadmin."*
  - En el backend / API: respuesta de rechazo con código de error y mensaje: *"Te falta el permiso «<Permiso>». Pídeselo a un superadmin."*
  - Si la cuenta está inactiva: *"Tu cuenta no está activa."*
  - Si el rol no lo admite: *"Tu rol no permite esta acción."*
- **Quién:** configuración: devs; cumplimiento: admin.

## 4.3 Gestión de usuarios por servidor (`adminGuardarUsuario`) [AL ACTIVAR BLAZE]
- **Qué es:** migración de la creación, edición y asignación de usuarios desde el cliente hacia la Cloud Function callable `adminGuardarUsuario` con auditoría unificada y control de tenant.
- **Quién:** devs (y admin con `gestion_ferias` exclusivamente para asignar vendedores de su mismo municipio).

---

# Parte 5 · Inscritos (panel), asignación y gestión de formularios

## 5.1 Abrir el formulario y revisar a los inscritos de una feria [EN PRODUCCIÓN]
- **Qué es:** monitoreo en tiempo real de las postulaciones ciudadanas asociadas a una feria.
- **Pasos (Marta):** en la feria, ingresa a **Inscritos**, filtra por estado (**Todas / Por confirmar / Pendientes / Asignadas / Rechazadas**) o busca por nombre o RUT parcial.
- **El sistema confirma:** lista actualizada en vivo. El RUT de los postulantes se muestra siempre anonimizado (con los 3 dígitos finales del cuerpo ocultos, ej. `12.345.***-5`).
- **Quién:** devs y admin. Alcalde ve aviso de sin acceso; vendedor es derivado a su panel de ventas.

## 5.2 Ver el detalle, el historial de envíos y el RUT completo [EN PRODUCCIÓN]
- **Qué es:** auditoría de comunicaciones y revelación justificada del RUT completo para trámites presenciales de acreditación.
- **Pasos:** presiona **Ver envíos** para revisar el registro de vouchers remitidos. Para ver el RUT completo, presiona **Ver RUT completo** y selecciona obligatoriamente un motivo de la lista cerrada (*Verificación de identidad en mesa / Solicitud ARCOP de la persona / Corrección de datos*).
- **El sistema confirma:** despliega el RUT completo y asienta un registro indeleble en la bitácora con el nombre del funcionario, fecha, hora y motivo. Esta facultad es **exclusiva del rol administrador** (a superadmin y otros roles la API les responde: *"Solo el administrador puede ver el RUT completo."*).
- **Quién:** historial de envíos: devs y admin; RUT completo: solo admin.

## 5.3 Rechazar o devolver a pendiente [EN PRODUCCIÓN]
- **Qué es:** descarte de postulaciones no conformes o reincorporación al flujo de asignación.
- **Pasos:** presiona **Rechazar** (confirmando en modal) o **Volver a pendiente**.
- **El sistema confirma:** *"Inscripción rechazada"* / *"Inscripción devuelta a pendiente"*. Las inscripciones en estado "por confirmar" no admiten modificación mientras el ciudadano no valide su correo.
- **Quién:** devs y admin.

## 5.4 Asignar un puesto a un inscrito y avisarle [EN PRODUCCIÓN]
- **Qué es:** formalización de la asignación. Transfiere los datos del postulante a una venta y envía automáticamente el comprobante oficial.
- **Pasos:** en una inscripción en estado **Pendiente**, presiona **Asignar puesto**, selecciona el puesto en el mapa, completa los datos requeridos (el RUT completo se digita a mano tras cotejar la cédula: *"El RUT completo solo lo ve el administrador. Escríbelo a mano para el comprobante."*) y registra la venta.
- **El sistema confirma:** la inscripción pasa al estado **Asignada** y Carlos recibe automáticamente el correo *"Puesto asignado — <Feria>"* con el voucher PDF adjunto con su agenda de pago.
- **Errores reales:** *"La venta quedó registrada, pero no se pudo actualizar la inscripción."* · *"La asignación quedó registrada, pero no se pudo enviar el correo."* · *"Esta inscripción no admite asignaciones."* · *"No tienes permiso para asignar puestos."*
- **Quién:** devs y admin.

## 5.5 Reenviar el voucher [EN PRODUCCIÓN]
- **Qué es:** reenvío del correo con el comprobante PDF oficial a la casilla registrada.
- **Pasos:** en la ficha del inscrito, pulsa **Reenviar voucher** y confirma (*"Se enviará al correo registrado de la inscripción. No se puede elegir otro correo."*).
- **El sistema confirma:** notificación de envío exitoso devuelta por la API. Aviso preventivo ante fallas de configuración: *"Voucher sin enviar: las normas de la feria están incompletas… Corrígelas en Gestión de Ferias y vuelve a avisar."*
- **Quién:** devs y admin.

## 5.6 Gestión de formularios sin feria en la API (comandos de consola) [EN PRODUCCIÓN]
- **Qué es:** comandos artisan ejecutables en el servidor para crear y gobernar formularios públicos independientes de una feria específica:
  - `php artisan ferias:formulario-crear "<nombre>" [--abrir]`: crea el formulario independiente y devuelve su identificador único y ruta pública `/inscripcion/<id>`.
  - `php artisan ferias:formulario-estado <id> [--abrir|--cerrar]`: abre o cierra la recepción de postulaciones.
  - `php artisan ferias:formulario-inscritos <id>`: reporta el total de postulaciones recibidas y confirmadas.
  - `php artisan ferias:formulario-recontar <id>`: recalcula atómicamente el contador de cupo sobre las inscripciones efectivamente confirmadas.
  - `php artisan ferias:formulario-vincular <id> <feriaId>`: congela el formulario origen y traslada en una sola operación sus postulaciones confirmadas a la feria destino, descontándolas de su cupo.
- **Quién:** superadmin y operadores técnicos en consola de servidor.

## 5.7 Pantalla «Formularios» en el panel (crear, configurar, contar y vincular) [APROBADO, PENDIENTE DE DESPLIEGUE]
- **Qué es:** interfaz visual accesible en el panel administrativo para operar formularios sin feria mediante la API Laravel (cumpliendo ADR-001):
  - Creación de formularios independientes con denominación personalizada.
  - **Constructor visual accesible de preguntas adicionales**: permite agregar, reordenar con teclado y botones (Subir/Bajar) y marcar obligatoriedad sin requerir arrastre con mouse.
  - Configuración de cupo máximo de confirmaciones y ventana de fechas de vigencia.
  - Visualización del balance de inscripciones (recibidas, confirmadas, lista de espera).
  - Acción de **Vincular a Feria**: selector de feria destino para migrar los confirmados de manera transaccional y atómica.
- **Pasos (Marta):** accede a la pestaña **Formularios**, pulsa **Nuevo Formulario**, configura las preguntas, activa el formulario y difunde el enlace. Cumplido el plazo, selecciona **Vincular a feria**, escoge la Feria de Primavera y confirma.
- **El sistema confirma:** creación, actualización de estados y resumen de migración de registros [TEXTO POR CONFIRMAR].
- **Quién:** devs y admin con permiso `gestion_ferias`.

---

# Parte 6 · La venta de puestos (día de feria)

## 6.1 Vender un puesto [EN PRODUCCIÓN]
- **Qué es:** módulo de venta presencial en mesón. El vendedor selecciona el puesto en el mapa interactivo y el sistema calcula automáticamente el precio con base en la matriz oficial y programa la fecha de pago de la agenda.
- **Pasos (Paula):**
  1. Ingresa al panel de su feria asignada; visualiza el mapa de puestos por sector y estado. Si la jornada no está abierta, solicita a un administrador su apertura (*"Jornada de venta abierta hasta el fin del día."*).
  2. Selecciona uno o más puestos disponibles (quedan **reservados** temporalmente por unos minutos para prevenir ventas simultáneas).
  3. Ingresa los datos del comprador: nombre, RUT, celular, correo, procedencia, giro/rubro y dirección.
  4. El sistema determina el precio de forma automática según la matriz (rubro + procedencia/equivalencia + sector y puesto) y asocia la fecha de pago de la agenda.
  5. Presiona **Registrar Venta**.
- **El sistema confirma:** se genera el comprobante (voucher) oficial en pantalla y queda disponible para descarga o impresión.
- **Errores reales:**
  - *"RUT inválido: revisa el número y el dígito verificador."*
  - *"Ingresa el nombre completo (mínimo 3 caracteres)."*
  - *"Teléfono inválido. Usa un celular: 9 1234 5678."*
  - *"La edad debe ser un número entero entre 1 y 120."*
  - *"Selecciona un género."*
  - *"Indica el giro (mínimo 2 caracteres)."*
  - *"Selecciona un rubro de la lista."*
  - *"Selecciona el tipo de procedencia."*
  - *"Ingresa la comuna de origen."*
  - *"Solo puedes seleccionar puestos disponibles para venta"*
  - Cupo diario agotado: *"Cupo diario agotado: ya se vendieron N puestos hoy. Se reabre mañana."* / *"Cupo diario: solo quedan N puestos disponibles hoy (límite N)."*
  - Límite de puestos por compra: *"Máximo N puestos por venta."*
  - Falla de reserva: *"No se pudo reservar el puesto. Intenta de nuevo."*
  - Puesto sin tarifa: *"Este puesto no tiene precio configurado. Pídele al administrador que lo cargue en Gestión de Ferias"*
- **Quién:** devs, admin y vendedor (en su feria asignada). Alcalde accede al mapa en modo "Solo lectura".

## 6.2 Marcar pago, sobrescribir o anular una venta [EN PRODUCCIÓN]
- **Qué es:** gestión posterior sobre ventas ya registradas: asentar pago recibido, corregir datos ingresados por error o anular la venta.
- **Pasos:** sobre el puesto vendido, selecciona **Marcar Pagado**, **Corregir datos** o **Anular**. Superadmin lo ejecuta directamente; administrador y vendedor deben ingresar un **código de autorización**.
- **El sistema confirma:**
  - *"Corrección autorizada por <nombre>"*
  - *"Puesto N anulado exitosamente (Autorizado por <nombre>)."* (el registro anulado se conserva en base de datos como respaldo inmutable).
- **Errores reales:**
  - *"La modificación necesita un código de autorización válido."*
  - *"La anulación necesita un código de autorización válido."*
  - *"Autoriza y corrige un puesto por vez para mantener el código ligado al recurso."*
  - *"Error al anular el puesto N. Por favor intente nuevamente."*
- **Quién:** devs directo; admin y vendedor con código de autorización.

## 6.3 Agregar o quitar puestos [EN PRODUCCIÓN]
- **Qué es:** habilitación de puestos extraordinarios en un sector o remoción de puestos extra sobrantes no vendidos.
- **Pasos:** presiona **Agregar puesto** o **Eliminar puesto extra**.
- **El sistema confirma:** *"Puesto N agregado exitosamente al <sector>"* / *"Puesto #N eliminado exitosamente del <sector>"*.
- **Errores reales:** *"Error al agregar el puesto…"* · *"El puesto N está vendido: anula la venta con un código de autorización."* · *"No hay puestos extra en <sector> para eliminar"*. Para eliminar puestos extra, admin y vendedor requieren código de autorización.
- **Quién:** devs, admin y vendedor.

## 6.4 Venta validada en el servidor (`registrarVenta`) [AL ACTIVAR BLAZE]
- **Qué es:** ejecución transaccional de la venta en backend mediante la Cloud Function callable `registrarVenta` (`southamerica-west1`), gobernada por la bandera de feria `ventaServidor` y la variable de entorno `PUBLIC_VENTAS_SERVIDOR`.
- **Comportamiento:** revalida en servidor la matriz de precios oficial, la agenda de pagos, la reserva de puesto, el cupo diario e idempotencia con registro de auditoría en la misma transacción atómica.
- **Quién:** dev, admin y vendedor (se activa por feria una vez habilitadas las APIs en GCP).

---

# Parte 7 · Los documentos que genera el sistema

| Documento | Cómo se obtiene | Qué contiene | Quién accede | Estado |
|---|---|---|---|---|
| **Voucher / comprobante de venta** | Al registrar la venta o desde la ficha del puesto | Datos del feriante, fecha y hora, "Pago programado", "Atendido por", detalle de puestos, **Total a pagar**, normas de la feria | devs, admin, vendedor; alcalde puede consultarlo | **[EN PRODUCCIÓN]** |
| **Correo "Confirma tu inscripción"** | Al enviar el formulario público web | Enlace tokenizado para confirmación, aviso de vencimiento en 48 horas | Ciudadano postulante | **[EN PRODUCCIÓN]** |
| **Correo "Puesto asignado — <Feria>"** | Al asignar un puesto a un inscrito en el panel | Identificación de puestos asignados, monto a pagar, fecha programada, normas y **voucher PDF adjunto** | Ciudadano postulante | **[EN PRODUCCIÓN]** |
| **Correo "Inscripción confirmada / recibida"** | Al validar el correo desde el enlace | Número de postulación INS-XXXXXXXX, aviso de revisión | Ciudadano postulante | **[EN PRODUCCIÓN]** |
| **Comprobante de formulario sin feria** | Al confirmar en formulario independiente | Folio de confirmación y constancia de postulación | Ciudadano postulante | **[EN PRODUCCIÓN]** |
| **Correo "Recordatorio de feria"** | Proceso automático previo a la feria | Recordatorio del evento, normas y recomendaciones | Ciudadano postulante | **[APROBADO, PENDIENTE DE DESPLIEGUE]** |
| **Informe PDF de ventas ("Reporte profesional")** | Dashboard → Exportar Datos | Consolidado imprimible de ventas por sector y día | devs, admin, alcalde, vendedor | **[EN PRODUCCIÓN]** |
| **Datos CSV de ventas (cliente)** | Dashboard → Exportar Datos | Detalle de transacciones: puesto, sector, procedencia, comuna de origen, vendedor, fecha y pago programado | devs, admin, vendedor; alcalde con datos personales reducidos | **[EN PRODUCCIÓN]** |
| **Padrón de inscritos CSV** | Inscritos → Exportar CSV | Nómina de postulantes, estados y puestos asignados (genera traza en historial) | devs y admin | **[EN PRODUCCIÓN]** |
| **Historial CSV (cliente)** | Historial → Exportar | Descarga de los últimos 500 eventos de la bitácora | devs y admin | **[EN PRODUCCIÓN]** |
| **Exportación XLSX/CSV en servidor (`reporteExportar`)** | Pantalla `/reportes/` | Reporte multidimensional generado en backend con minimización estricta de datos (Ley 21.719) | devs, admin (con permiso `ventas`/`historial`), alcalde (solo agregado) | **[AL ACTIVAR BLAZE]** |

---

# Parte 8 · Reportes, bitácora e indicadores

## 8.1 Dashboard de la feria [EN PRODUCCIÓN]
- **Qué es:** panel analítico con métricas operativas de la feria: recaudación, ventas por sector y día, seguimiento del cupo diario, visualización de ventas registradas y exportación de resúmenes.
- **Pasos (Rodrigo):** ingresa a **Ferias** → selecciona la feria → **Dashboard**. Revisa gráficos y tablas resumen, filtra por fecha o consulta el listado con **Ver Ventas**.
- **Quién:** devs, admin, alcalde (visualiza RUT parcial anonimizado) y vendedor (restringido a su feria).

## 8.2 Historial de actividades (bitácora existente en cliente) [EN PRODUCCIÓN]
- **Qué es:** registro secuencial de los últimos 500 eventos del sistema: ferias creadas/activadas/desactivadas, cambios de tarifas con su número de versión, asignación de vendedores, apertura/cierre de inscripciones, ventas anuladas y trazas de visualización de RUT completo.
- **Pasos:** accede a la pestaña **Historial** para revisar eventos o descargar el CSV.
- **Quién:** lectura: devs, admin, alcalde; exportar CSV: devs y admin. Vendedor no tiene acceso (*"Acceso Denegado · No tienes permisos para ver el historial del sistema."*).

## 8.3 Pantalla de reportes avanzados (`/reportes/`) y exportación en servidor [AL ACTIVAR BLAZE]
- **Qué es:** interfaz analítica avanzada para construir reportes combinados (por sector, día, procedencia, rubro, vendedor y estado de pago) con gráficos accesibles y exportación XLSX/CSV procesada en servidor mediante la función callable `reporteExportar`.
- **Protección de datos (Ley 21.719):** aplica minimización automática. El RUT siempre va en formato parcial; los datos de contacto (nombre, teléfono, correo) se omiten por defecto y solo se incluyen si el usuario cuenta con el permiso explícito `exportar_contacto` y selecciona un motivo válido de lista cerrada. Sin funciones activas, la pantalla muestra: *"Disponible al activar el plan Blaze"*.
- **Quién:** devs, admin (con `ventas` o `historial`) y alcalde (datos agregados).

## 8.4 Bitácora consultable con filtros avanzados (`bitacoraConsultar`) [AL ACTIVAR BLAZE]
- **Qué es:** motor de búsqueda y auditoría en servidor que permite paginación eficiente y filtros combinados por rango de fechas, feria, operador y tipo de evento mediante la función callable `bitacoraConsultar`.
- **Quién:** devs y admin con permiso `historial`.

---

# Parte 9 · Lo que el sistema hace solo

- **Control de sesión:** cierra la sesión local tras 2 horas de inactividad y verifica la cuenta cada 5 minutos, revocando el acceso en tiempo real ante bajas.
- **Cierre automático de formulario:** si se desactiva una feria, el sistema cierra automáticamente la recepción de postulaciones públicas en el mismo paso.
- **Versionado inmutable de tarifas:** cada guardado en la matriz de precios crea una nueva versión histórica numerada (versión 1, 2, ...), resguardando los valores anteriores.
- **Cobro de cupo al confirmar:** el cupo de postulaciones se descuenta atómicamente solo cuando el ciudadano confirma su correo; si se completó, lo deriva a lista de espera.
- **Reserva temporal de puestos:** bloquea temporalmente el puesto seleccionado en el mapa durante el proceso de venta para evitar dobles asignaciones.
- **Determinación de procedencia y exclusión de Graneros:** asigna automáticamente la procedencia "Otra Comuna" a las postulaciones web y rechaza en cliente y servidor a los residentes de Graneros.
- **Mapeo de tarifas por equivalencia:** traduce la procedencia forastera ("Otra Comuna") a la categoría tarifaria correspondiente de la matriz ("Público General").
- **Herencia de agenda de pago:** estampa la fecha de pago programada del bloque correspondiente en cada comprobante de venta emitido.
- **Caducidad de enlaces:** invalida automáticamente los enlaces de confirmación tras 48 horas de su emisión.
- **Registro de auditoría estricto:** anota quién autorizó cada operación delicada y quién visualizó un RUT completo junto con su justificación.

---

# Parte 10 · Casos especiales

- **Postulante con residencia en Graneros:** el formulario web rechaza su postulación. El mensaje orienta al ciudadano para que acuda a la Oficina de Fomento Productivo para su atención directa.
- **Inscripciones duplicadas con el mismo RUT:** el sistema permite el ingreso de postulaciones para evitar bloqueos por errores de digitación; el administrador resuelve en mesa al momento de cotejar la cédula de identidad.
- **Agotamiento de cupo antes de confirmar:** si dos personas postulan simultáneamente y una confirma cuando ya no quedan cupos, el sistema no la rechaza: la asigna al estado `lista_espera` con aviso claro en pantalla.
- **Vinculación de formulario independiente a feria:** las inscripciones confirmadas pasan a contar contra el cupo de la feria destino; las no confirmadas permanecen en el formulario de origen.
- **Puesto con combinación "No aplica":** puestos como estacionamientos para Público General figuran con precio `null` ("No aplica"), lo que significa que esa combinación no se puede vender bajo ninguna circunstancia.
- **Puesto sin tarifa configurada:** si un puesto carece de regla en la matriz, el vendedor no puede asignarle un precio arbitrario ni cobrar $0; la venta se bloquea hasta que el administrador agregue la regla.
- **Perfil del alcalde:** cuenta exclusivamente con permisos de visualización agregada; nunca tiene acceso a inscripciones ciudadanas individuales ni a RUTs completos.

---

# 11. Matriz de roles × funciones

Leyenda de acceso:
- **G**: Gestiona y ejecuta directamente.
- **L**: Solo lectura / visualización.
- **C**: Requiere código de autorización de 6 dígitos.
- **—**: Sin acceso.

| Función del sistema | Superadmin (`devs`) | Administrador (`admin`) | Vendedor (`vendedor`) | Alcalde (`alcalde`) | Ciudadano | Estado técnico |
|---|---|---|---|---|---|---|
| Inscribirse en formulario web con comuna | — | — | — | — | G (solo forasteros) | **[EN PRODUCCIÓN]** |
| Confirmar inscripción por correo (doble opt-in) | — | — | — | — | G | **[EN PRODUCCIÓN]** |
| Postular en formulario temporal / sin feria | — | — | — | — | G | **[EN PRODUCCIÓN]** |
| Iniciar sesión; sesión por inactividad (2 h) | G | G | G | G | — | **[EN PRODUCCIÓN]** |
| Segundo factor por SMS (MFA) | G | G | G | — | — | **[AL ACTIVAR BLAZE]** |
| Ver lista de ferias (pestañas, búsqueda) | G | G | L (solo asignada) | L | — | **[EN PRODUCCIÓN]** |
| Crear feria general | G | G (sin código) | — | — | — | **[EN PRODUCCIÓN]** |
| Editar feria general | G | C | — | — | — | **[EN PRODUCCIÓN]** |
| Activar / desactivar feria | G | C | — | — | — | **[EN PRODUCCIÓN]** |
| Eliminar feria | G | C | — | — | — | **[EN PRODUCCIÓN]** |
| Cargar matriz oficial nov. 2026 (3 columnas) | G | C | — | — | — | **[APROBADO, PENDIENTE DE DESPLIEGUE]** |
| Configurar equivalencias de procedencia | G | C | — | — | — | **[APROBADO, PENDIENTE DE DESPLIEGUE]** |
| Configurar agenda de pagos por bloques | G | C | — | — | — | **[EN PRODUCCIÓN]** |
| Asignar vendedores a una feria | G | C | — | — | — | **[EN PRODUCCIÓN]** |
| Emitir códigos de autorización | G | Solo autorizadores | Solo autorizadores | — | — | **[EN PRODUCCIÓN]** |
| Personalizar textos y correos por feria | G | G | — | — | — | **[APROBADO, PENDIENTE DE DESPLIEGUE]** |
| Catálogo de sectores por función callable | G | G (con permiso) | — | — | — | **[AL ACTIVAR BLAZE]** |
| Crear feria desde plantilla | G | G (con permiso) | — | — | — | **[AL ACTIVAR BLAZE]** |
| Crear y operar formularios sin feria en API | G | G (consola) | — | — | — | **[EN PRODUCCIÓN]** |
| Panel visual de gestión de formularios | G | G (con permiso) | — | — | — | **[APROBADO, PENDIENTE DE DESPLIEGUE]** |
| Abrir / cerrar inscripciones | G | G | — | — | — | **[EN PRODUCCIÓN]** |
| Ver inscritos, filtrar y rechazar | G | G | — | — (aviso) | — | **[EN PRODUCCIÓN]** |
| Ver envíos del voucher y reenviarlo | G | G | — | — | — | **[EN PRODUCCIÓN]** |
| Ver RUT completo (con motivo justificado) | — | G | — | — | — | **[EN PRODUCCIÓN]** |
| Asignar puesto a un inscrito | G | G | — | — | — | **[EN PRODUCCIÓN]** |
| Abrir jornada de venta en mesón | G | G | — | — | — | **[EN PRODUCCIÓN]** |
| Vender puesto (cálculo de precio y agenda) | G | G | G (su feria) | — | — | **[EN PRODUCCIÓN]** |
| Marcar pago de puesto | G | G | G | — | — | **[EN PRODUCCIÓN]** |
| Sobrescribir / anular venta | G (directo) | C | C | — | — | **[EN PRODUCCIÓN]** |
| Agregar puesto extraordinario | G | C | G (confirma) | — | — | **[EN PRODUCCIÓN]** |
| Eliminar puesto extraordinario | G | C | C | — | — | **[EN PRODUCCIÓN]** |
| Venta validada en servidor (`registrarVenta`) | G | G | G (su feria) | — | — | **[AL ACTIVAR BLAZE]** |
| Dashboard, métricas y exportación cliente | G | G | G (su feria) | L (RUT parcial) | — | **[EN PRODUCCIÓN]** |
| Historial de 500 acciones (cliente) | G | G | — | L | — | **[EN PRODUCCIÓN]** |
| Reportes avanzados y exportación servidor | G | G (con permiso) | — | L (agregado) | — | **[AL ACTIVAR BLAZE]** |
| Bitácora consultable por callable | G | G (con permiso) | — | — | — | **[AL ACTIVAR BLAZE]** |
| Gestión de usuarios y credenciales | G | — | — | — | — | **[EN PRODUCCIÓN]** |
| Permisos granulares efectivos (`permisos.js`) | G (asigna) | Cumple asignados | Fijo | Fijo | — | **[APROBADO, PENDIENTE DE DESPLIEGUE]** |

---

# 12. Cómo usar este catálogo

## Para los MANUALES institucionales (PDF)
Estructura modular recomendada para la capacitación municipal:
1. **Guía del ciudadano (1 plana):** cómo postular seleccionando la comuna en el combobox, validación del correo en 48 horas, número INS, qué ocurre en caso de lista de espera y canales de atención presencial para residentes de Graneros.
2. **Manual de la administradora (Marta):** creación de ferias, carga rápida de la matriz oficial de 3 columnas con el botón del editor, configuración de equivalencias, agenda de pago, gestión de formularios sin feria, asignación de puestos y registro de motivos para ver RUTs completos.
3. **Manual del superadministrador (Tomás):** gestión de cuentas, asignación de los 8 permisos granulares efectivos, emisión de códigos de autorización y preparación de MFA.
4. **Manual de la vendedora (Paula):** ingreso a la feria asignada, lectura de puestos reservados en mapa, autocalculador de precios según matriz y procedencia, y protocolo ante puestos sin precio.
5. **Manual de supervisión del alcalde (Rodrigo):** lectura del Dashboard consolidado y consulta del historial de auditoría con datos anonimizados.
6. **Anexo normativo y glosario:** tabla de errores frecuentes y glosario de términos (activa vs. abierta, procedencia vs. categoría de matriz, prioridad, bloques de agenda, versiones de tarifa).

## Para el GUION del video demostrativo (8–12 minutos)
Grabación en entorno de demostración con identidades ficticias y subtítulos continuos:

| # | Escena | Duración estimada | Actores | Foco narrativo y contenido | Estado de la funcionalidad |
|---|---|---|---|---|---|
| 1 | Bienvenida institucional | 0:30 | Locución | Presentación de la versión 2 del sistema de ferias y objetivos | — |
| 2 | Elenco y caso conductor | 0:45 | Los 6 personajes | Presentación de roles y el hilo de la Feria de Primavera | — |
| 3 | Acceso y sesiones protegidas | 1:00 | Paula, Tomás | Inicio de sesión, cierre por inactividad y expulsión en tiempo real | **[EN PRODUCCIÓN]** |
| 4 | Segundo factor SMS (lámina) | 0:30 | Tomás | Demostración conceptual: preparación para activación con Blaze | **[AL ACTIVAR BLAZE]** |
| 5 | Gestión de ferias y formularios | 1:00 | Marta | Pestañas Activas/Inactivas, feria activa vs. formulario abierto, y formularios independientes | **[EN PRODUCCIÓN]** / **[APROBADO, PENDIENTE DE DESPLIEGUE]** |
| 6 | Matriz de precios oficial | 1:45 | Marta | Carga con un clic de la matriz oficial nov. 2026 (3 columnas, 39 reglas), paridad Molino Sur/Norte y equivalencias | **[APROBADO, PENDIENTE DE DESPLIEGUE]** |
| 7 | Agenda de pagos | 0:45 | Marta | Programación de bloques por fecha y asignación de puestos | **[EN PRODUCCIÓN]** |
| 8 | Inscripción pública con comuna | 1:15 | Carlos, Rosa | Combobox de 346 comunas, exclusión explicada de Graneros, confirmación y número INS | **[EN PRODUCCIÓN]** |
| 9 | Revisión y asignación | 1:00 | Marta | Panel de inscritos, RUT parcial, asignación de puesto y emisión del voucher | **[EN PRODUCCIÓN]** |
| 10 | Día de feria: venta en mesón | 1:15 | Paula | Mapa interactivo, reserva temporal, precio resuelto automáticamente y fecha de pago | **[EN PRODUCCIÓN]** |
| 11 | Permisos granulares y roles | 0:45 | Rodrigo, Tomás | Matriz de atribuciones, denegación por defecto, códigos de autorización y perfil de solo lectura | **[APROBADO, PENDIENTE DE DESPLIEGUE]** |
| 12 | Validación en servidor y cierre | 0:45 | Locución | Arquitectura Cloud Functions bajo Blaze, auditoría completa y cierre institucional | **[AL ACTIVAR BLAZE]** |

## Pendientes antes de grabar
1. **Comprobación de envío real en formulario público:** el hotfix está en producción y verificado visualmente en desktop y móvil. Realizar un envío de prueba con RUT ficticio antes de iniciar la captura de video.
2. **Homologación con Fomento Productivo:** ratificar administrativamente la equivalencia entre "Otra Comuna" y la categoría "Público General" de la matriz oficial.
3. **Plan de despliegue de las etapas aprobadas:** programar la publicación del módulo de matriz final (`vp-matriz-final`), equivalencias (`vp-equivalencia-procedencia`), permisos granulares (`vp-permisos-granulares`) y panel de formularios (`vp-panel-formularios`).
4. **Habilitación de infraestructura Blaze en GCP:** coordinar con el administrador de la cuenta de facturación la habilitación de las APIs de Cloud Functions v2, Identity Platform y la fijación de la alerta de presupuesto para activar la venta validada en servidor.
