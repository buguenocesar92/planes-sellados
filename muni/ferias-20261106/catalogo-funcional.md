# Venta de Puestos de Ferias (Graneros) — Catálogo funcional de las novedades

> **Qué es:** el sistema con que la Municipalidad de Graneros inscribe, asigna y vende puestos de sus ferias.
> **Frentes:** (1) formulario público de inscripción (ciudadano), (2) panel de gestión (Ferias, Inscritos, Puestos, Dashboard, Historial, Usuarios) y (3) la API que envía los correos y vouchers.
> **Quiénes lo usan:** superadmin (`devs`), administrador (`admin`), vendedor, alcalde (solo lectura) y ciudadano.
> **Convención de cada tarea:** Qué es / Pasos / El sistema confirma / Quién. Cada tarea lleva **[NUEVO]** (esta versión) o **[EXISTENTE]**.
> **Uso:** (1) guion de video demo de 8–12 min; (2) manual PDF "Cómo usar las nuevas funcionalidades y qué roles tienen acceso".

## 0. Cómo se levantó este catálogo (léelo antes de grabar)

Fuente: lectura del código (solo lectura). **No se ejecutó la app ni se leyeron los mensajes en vivo**; los textos entre comillas están tomados tal cual del código y deben confirmarse al grabar con datos ficticios. Código leído:

| Parte | Dónde está | Estado |
|---|---|---|
| Panel (matriz, agenda, ferias, sesiones, MFA, ventas, roles) | `app/` rama `feature/minimax-integracion-origin-main-2026-11-05` (worktree `vp-budget-fix-20261106`) | Integrado |
| Reglas de acceso | `app/firestore.rules` | Integrado |
| Inscripción solo para forasteros: validación y lista de 346 comunas | rama `feature/claude-form-forasteros-20261106` (`lib/comunasChile.js`, `lib/inscripcion.js`) | **Aún no integrado** |
| Inscripción solo para forasteros: servidor | rama `feature/claude-api-forasteros-20261106` (API) | **Aún no integrado** |
| Panel de inscritos en la API (envíos, RUT completo, reenvío) | `origin/develop` de `ferias-api-graneros` | Integrado en develop |

### Cuatro diferencias entre lo pedido y lo que hay en el código (corregir antes de narrar)

1. **Duración máxima de sesión.** En el panel solo hay cierre por **inactividad** (2 h por defecto; configurable entre 5 min y 24 h) y verificación cada 5 min. El propio código dice "No hay expiración absoluta" (`AuthGuard.jsx`). La duración máxima existe **en el servidor**: token de la API de 480 min y MFA con antigüedad máxima de 720 min (documentado en el handoff de la API, rama de integración de autenticación). En el video no digas "el panel cierra la sesión tras X horas".
2. **MFA.** Está **apagado**: solo funciona si `PUBLIC_EXIGIR_MFA_OPERADORES=true` y Firebase tiene SMS MFA habilitado (plan Blaze/Identity Platform). El login sabe pedir el código SMS, pero **no existe la pantalla para inscribir el teléfono** (docs/MFA.md la deja pendiente). Se puede mostrar el flujo de login solo con un operador ya enrolado; si no, se explica en una lámina.
3. **Inscripción solo para forasteros.** La validación (lista de 346 comunas, rechazo de Graneros, procedencia fija) y el servidor ya están hechos en sus ramas. El **componente visual `FormularioInscripcion.jsx` sigue con la pregunta "Local / Otra Comuna" y un campo de texto libre**: el autocompletado visual todavía no existe. Esa escena no se puede grabar hasta integrar la pantalla.
4. **Permisos finos del administrador.** Los ocho permisos se guardan y se muestran como etiquetas, pero **la pantalla de puestos y la de ferias solo miran el rol**, no la lista de permisos (lo dice el propio código de `GestionPuestos`). Lo que sí exigen las reglas de Firebase: `gestion_ferias` (o `configurar_ferias`) cuando la feria pertenece a un municipio. Ver la matriz de la sección 12.

Otras dos precisiones: **no hay botón de "rollback"** de la matriz (hay versiones inmutables; volver atrás = editar y guardar la tarifa anterior); y los filtros por **estado y municipio** del catálogo viven en la **API pública** (`GET /api/v1/ferias`); en el panel solo hay pestañas, búsqueda de texto y paginación.

---

# El elenco (personajes ficticios, sin datos reales)

Foto: una sola por personaje, generada con IA, rostro inventado, fondo neutro, tipo carnet; se reutiliza en todos los videos (`demo/assets/<nombre>.png`). Nunca imitar a una persona real. En pantalla, siempre nombre y rol en texto.

- **Marta Olivares** — Administradora (`admin`), Fomento Productivo. Configura las ferias, abre inscripciones y asigna puestos. Quiere que cada feria quede lista y que nadie cobre mal. · `marta.png` · prompt: mujer de 45 años, expresión serena, blazer azul.
- **Tomás Rivera** — Superadmin (`devs`). Mantiene el sistema, crea usuarios y entrega permisos. Quiere que todo cuadre y quede auditado. · `tomas.png` · prompt: hombre de 35 años, camisa a cuadros, mirada tranquila.
- **Paula Fuentes** — Vendedora de terreno (`vendedor`). Atiende a los feriantes en el mesón el día de la feria y solo ve su feria asignada. · `paula.png` · prompt: mujer de 28 años, chaleco reflectante suave, sonrisa amable.
- **Rodrigo Valdés** — Alcalde (solo lectura). Mira cómo van las ventas y la actividad; no modifica nada. · `rodrigo.png` · prompt: hombre de 58 años, traje oscuro, canas.
- **Carlos Mena** — Ciudadano que vive en Rengo y quiere un puesto. Se inscribe en el formulario público. · `carlos.png` · prompt: hombre de 40 años, gorro de lana, sonrisa.
- **Rosa Aguirre** — Ciudadana que vive en Graneros; intenta inscribirse y el sistema le explica por qué no puede. · `rosa.png` · prompt: mujer de 62 años, pelo recogido, expresión curiosa.

Todos los nombres, RUT, correos y teléfonos de la demo se siembran ficticios (RUT con dígito verificador válido pero inventado, correos `@ejemplo.cl`).

# El recorrido de un caso (hilo conductor del video)

Marta crea la **Feria de Primavera**: define dos sectores, carga la **matriz de precios** (los puestos pares cuestan distinto de los impares, y los estacionamientos solo los pueden comprar residentes) y arma la **agenda de pagos** (200 puestos el 8 de diciembre y 200 el 9). Después **abre las inscripciones** y Tomás le asigna a Paula la feria. **Carlos**, que vive en Rengo, se inscribe en el formulario público; **Rosa**, que vive en Graneros, lo intenta y el sistema le explica que la inscripción es solo para personas de fuera. Carlos recibe un correo, **confirma** y obtiene su número (INS-XXXXXXXX). Marta ve la inscripción en el panel, la **asigna a un puesto**, y a Carlos le llega el **voucher** por correo con la fecha de pago. El día de la feria **Paula vende** un puesto nuevo y el precio aparece solo, según la matriz. Al final del día **Rodrigo** abre el Dashboard y el Historial y ve todo (sin datos personales completos). Todo el tiempo, las sesiones de Marta, Tomás y Paula se cierran solas si se van del computador.

**Traspasos explícitos:** lo que Marta configura (matriz y agenda) es lo que Paula ve al vender; lo que Carlos escribe en el formulario es lo que Marta ve en Inscritos (con el RUT parcial); lo que Marta asigna se convierte en el voucher de Carlos; lo que Paula vende es lo que Rodrigo ve en el Dashboard.

---

# Parte 1 · La puerta pública (ciudadano)

## 1.1 Inscribirse en una feria (solo personas de fuera de Graneros) **[NUEVO]**
- **Qué es / para qué:** el ciudadano pide un puesto desde internet. Desde esta versión la inscripción es **solo para personas que no viven en Graneros**; ya no se pregunta "¿eres de la comuna?".
- **Pasos (Carlos):**
  1. Abre el enlace de la feria (o el formulario incrustado en la web municipal).
  2. Escribe nombre completo, RUT, celular, correo, edad (opcional, 18–100), género (opcional) y giro o rubro.
  3. En **la comuna donde vives** empieza a escribir ("Ren…"): el sistema sugiere comunas de las 346 oficiales, sin importar tildes ni la ñ ("nunoa" encuentra "Ñuñoa").
  4. Elige su comuna de la lista, marca el consentimiento de datos y envía.
- **El sistema confirma:** título **"Revisa tu correo"** y el mensaje del servidor: *"Te enviamos un correo para confirmar tu inscripción. Revisa tu bandeja de entrada y el spam."* Y el aviso: *"Tu inscripción se completa cuando confirmas desde el enlace que te enviamos al correo."*
- **Errores reales (escena "¿qué pasa si…?"):**
  - Sin comuna: *"Indica la comuna donde vives."*
  - Comuna que no está en la lista: *"Elige tu comuna de la lista."*
  - Comuna Graneros (Rosa): *"La inscripción es solo para personas que no viven en Graneros."* El servidor también la rechaza (error 422, código `comuna_no_permitida`), así que no se puede esquivar manipulando el formulario.
  - Nombre corto: *"Ingresa tu nombre completo (mínimo 3 caracteres)."*
  - RUT mal escrito: *"RUT inválido. Revisa el número y el dígito verificador."*
  - Celular: *"Teléfono inválido. Usa un celular: 9 1234 5678."* · Correo: *"Correo electrónico inválido."* · Edad: *"La edad debe estar entre 18 y 100 años."* · Giro: *"Indica el giro o rubro."*
  - Sin consentimiento: *"Debes aceptar el tratamiento de tus datos para inscribirte."*
  - Feria cerrada: título "Inscripciones cerradas", *"Las inscripciones para esta feria no están abiertas."* Feria desactivada: *"Esta feria no está activa y no recibe inscripciones."*
  - Muchos intentos: "Demasiados intentos" · *"Demasiados intentos. Espera unos minutos e intenta de nuevo."*
  - Falla de verificación: "No pudimos verificar el formulario" · *"No pudimos verificar el formulario. Recarga la página e intenta de nuevo."*
  - Servicio caído: "No pudimos enviar tu inscripción" · *"Servicio no disponible. Intenta nuevamente en unos minutos."* y la ayuda *"…puedes inscribirte en persona en la Oficina de Fomento Productivo o escribir a fomentoproductivo@municipalidadgraneros.cl."*
- **Detalle que el manual debe decir:** la procedencia de toda inscripción queda registrada como **"Otra Comuna"**, fijada por el servidor; el ciudadano no la elige. **Pendiente por aclarar con Fomento Productivo:** la matriz oficial usa las categorías "Residentes Compañía / Residentes Graneros / Público General", y "Otra Comuna" no es una de ellas; al vender, el operador elige la procedencia y de ahí sale el precio.
- **Quién:** ciudadano (sin cuenta). **Bloqueo de grabación:** la pantalla de autocompletado aún no está integrada (ver sección 0).

## 1.2 Confirmar la inscripción desde el correo **[EXISTENTE]**
- **Qué es:** la inscripción nace "por confirmar"; solo cuenta si la persona confirma desde su correo.
- **Pasos:** Carlos abre el correo *"Confirma tu inscripción — Feria de Primavera"* ("Hola, Recibimos tu inscripción a la Feria de Primavera… Confirmar mi inscripción… El enlace vence en 48 horas. Si no fuiste tú, no hagas nada"), pulsa **Confirmar mi inscripción**.
- **El sistema confirma:** *"Tu inscripción quedó confirmada. Este es tu número: INS-XXXXXXXX"* y *"La municipalidad revisará tu inscripción y te avisará por correo cuando se te asigne un puesto. Revisa también la carpeta de correo no deseado."*
- **Caso de borde:** enlace vencido, ya usado o falso: una misma página dice *"Si ya confirmaste tu inscripción, no necesitas hacer nada. Si no, vuelve a inscribirte en el formulario de la feria."* (es igual para todos los casos a propósito, para no revelar si un RUT existe).
- **Quién:** ciudadano.

---

# Parte 2 · Entrar al sistema y mantenerse dentro

## 2.1 Iniciar sesión **[EXISTENTE]**
- **Pasos:** correo + contraseña (con botón para ver la contraseña) → **Iniciar Sesión**. Pantalla "Sistema de Gestión · Venta de Puestos".
- **El sistema confirma:** entra al panel. Superadmin, administrador y alcalde ven **Gestión de Ferias**; el vendedor pasa directo al panel de **su** feria.
- **Errores reales:** *"Correo o contraseña incorrectos"* · *"El formato del correo electrónico es inválido"* · *"Esta cuenta ha sido deshabilitada"* · *"Demasiados intentos fallidos. Intenta de nuevo más tarde"* · *"Error de conexión. Verifica tu internet"* · cuenta desactivada: *"<Nombre>, tu cuenta ha sido desactivada."* + *"Contacta al administrador para más información."* · sin ficha: *"No se encontró la ficha de usuario. Contacta al administrador."*
- **Vendedor sin feria:** *"Sin Ferias Asignadas"* · *"No tienes ferias asignadas. Contacta al administrador."*
- **Quién:** todos los operadores.

## 2.2 Sesión que se cuida sola **[NUEVO]**
- **Qué es:** el panel cierra la sesión si nadie lo usa y comprueba cada 5 minutos que la cuenta siga activa.
- **Pasos / qué se ve:**
  1. **Inactividad:** sin tocar mouse, teclado, pantalla táctil ni scroll durante 2 horas (valor por defecto) → vuelve al login.
  2. **Verificación periódica:** cada 5 min el panel confirma que la cuenta siga activa y renueva el token. Si Tomás desactiva a Paula, el panel de Paula se cierra **en tiempo real**.
  3. **Cerrar el navegador** cierra la sesión (la sesión vive solo en esa pestaña).
  4. Mientras haya actividad, un vendedor puede trabajar toda la jornada.
- **El sistema confirma (mensajes):** *"Tu sesión se cerró por inactividad. Inicia sesión nuevamente."* · *"Tu cuenta fue desactivada. Contacta al administrador."* · *"Tu sesión fue revocada. Inicia sesión nuevamente."* · *"No se pudo verificar tu cuenta. Revisa la conexión e inténtalo de nuevo."* (un corte de red **no** expulsa).
- **Para la demo:** se graba con el tiempo reducido (la variable `PUBLIC_AUTH_IDLE_TIMEOUT_MS`, mínimo 5 minutos) o se usa lámina.
- **Quién:** todos los operadores. (Máximo absoluto: ver sección 0, punto 1.)

## 2.3 Segundo factor por SMS (MFA) para operadores **[NUEVO — preparado, apagado]**
- **Qué es:** una segunda comprobación con código SMS para superadmin, administrador y vendedor. Se activa más adelante (requiere el plan Blaze de Firebase y SMS MFA habilitado); hoy **no se exige**.
- **Pasos (cuando esté activo):** correo y contraseña → aparece *"Se requiere un segundo factor para continuar."* y *"Factor SMS: <teléfono>"* → **Solicitar código** → llega el SMS → escribir **Código SMS** → **Validar código**.
- **El sistema confirma:** *"Código enviado. Revisa el teléfono terminado en …"*; entra al panel.
- **Errores reales:** *"El código MFA no es válido."* · *"El código MFA expiró. Solicita uno nuevo."* · *"Se alcanzó el límite temporal de SMS. Inténtalo más tarde."* · *"No se pudo validar el captcha. Inténtalo nuevamente."* · *"El teléfono del segundo factor no es válido."* · *"Error de conexión durante la verificación MFA."* · sin teléfono inscrito (cuando se exija): *"Tu cuenta operativa debe tener un segundo factor inscrito. Contacta al administrador."*
- **Quién:** devs, admin, vendedor (no alcalde). **Honestidad en el video:** "preparada, se activa con Blaze"; no mostrar un SMS real.

---

# Parte 3 · Las ferias (configuración)

## 3.1 Gestionar la lista de ferias: pestañas, búsqueda y páginas **[NUEVO]**
- **Qué es:** la pantalla **Gestión de Ferias** ahora separa las ferias en **Activas** y **Inactivas**, con búsqueda y paginación de 6 en 6.
- **Pasos (Marta):**
  1. Abre **Gestión de Ferias**; ve las pestañas **Activas (n)** e **Inactivas (n)** con su conteo.
  2. Escribe en **"Buscar por nombre, ubicación o descripción"**.
  3. Usa **Anterior / Siguiente** ("Mostrando 1–6 de 14 · Página 1 de 3"). Al cambiar de pestaña o de búsqueda vuelve a la página 1.
- **El sistema confirma:** cada feria muestra la etiqueta **Activa** o **Desactivada**. Sin resultados: *"No hay ferias activas que coincidan con la búsqueda"* (o *inactivas*), y *"No hay ferias registradas"* si no hay ninguna.
- **Quién:** devs, admin, alcalde (lectura); el vendedor ve solo las suyas. Ver nota sobre los filtros por estado y municipio en la sección 0.

## 3.2 Feria "activa" vs. formulario "abierto" **[NUEVO]**
- **Qué es:** son **dos interruptores distintos**. **Activa** = la feria está operativa (se pueden vender puestos, vendedores trabajan). **Abierta** = el formulario público recibe inscripciones.
- **Pasos:**
  1. Marta **Activa** una feria (botón Activar/Desactivar en la tarjeta).
  2. En **Inscritos** pulsa **abrir inscripciones** (ver 5.1). Activar **no** abre el formulario.
  3. Si **Desactiva** la feria, el sistema **cierra automáticamente** el formulario público en la misma operación.
- **El sistema confirma:** *"Feria activada"* / *"Feria desactivada"*; en Inscritos, *"Inscripciones abiertas"* / *"Inscripciones cerradas"*. El servidor además exige **ambos** al inscribir (feria abierta **y** activa).
- **Caso de borde:** con la feria desactivada, la venta nueva se bloquea: *"Esta feria está inactiva: no se pueden registrar ventas nuevas. Los pagos y las correcciones siguen disponibles."* Desactivar **no** borra historial.
- **Error:** *"Error al actualizar el estado"*. **Aviso:** *"Feria guardada, pero el formulario público no se actualizó"* (la feria sí quedó guardada).
- **Quién:** devs directo; admin con **código de autorización** (ver 3.6).

## 3.3 Crear o editar una feria **[EXISTENTE; incluye las novedades 3.4 y 3.5]**
- **Pasos (Marta):** **Crear Nueva Feria** (o **Editar**) → nombre, descripción, fechas, ubicación, límite diario, hora de llegada, sectores (nombre y cantidad de puestos), rubros, **procedencias**, **Matriz de precios**, **Agenda de pagos**, normas del comprobante → **Guardar**.
- **El sistema confirma:** *"Feria creada correctamente"* / *"Feria actualizada correctamente"*; si cambió la tarifa: se anota en el Historial *"Tarifa de la feria "<nombre>" actualizada (versión N)"*.
- **Errores reales:** *"Por favor completa todos los campos obligatorios"* · *"Las normas del comprobante necesitan al menos una norma numerada (1., 2., …)"* · primer error de la matriz o de la agenda (ver 3.4 y 3.5) · *"Error al guardar la feria"* · *"Error al eliminar la feria"* · confirmación al borrar: *"¿Estás seguro de eliminar esta feria? Esta acción no se puede deshacer."* → *"Feria eliminada correctamente"*.
- **Quién:** devs; admin (editar y eliminar piden código). Alcalde y vendedor: sin acceso.

## 3.4 Matriz de precios dinámica por feria **[NUEVO]**
- **Qué es:** cada feria tiene su propia tabla de precios, hecha de **reglas ilimitadas**. Cada regla combina: **sector**, **rango de puestos** (desde–hasta), **paridad** (pares / impares / no aplica), **residencia o procedencia**, **rubro**, **ubicación especial** (ambulantes, estacionamientos, zona no numerada), **prioridad** y **precio**. "No aplica" en un criterio significa "cualquier valor".
- **Pasos (Marta):**
  1. Dentro de la feria, en la **Matriz de precios**, pulsa **+ Regla**.
  2. Elige el **Sector**. Escribe **Desde** y **Hasta** (vacío = sin límite: rango abierto).
  3. Elige **Paridad**: *No aplica / Impares / Pares*. Ejemplo: puestos 1–10 pares $130.000 e impares $140.000 (dos reglas sin solapamiento).
  4. Elige **Residencia / procedencia** (Residentes Compañía, Residentes Graneros, Público General) y, si corresponde, **Rubro**.
  5. Para estacionamientos o ambulantes, escribe la **Ubicación especial**; el sistema limpia el rango y la paridad (no se pueden mezclar).
  6. Escribe la **Prioridad** (número entero ≥ 0): si dos reglas se cruzan, gana la más específica y, si empatan, la de mayor prioridad. Dos reglas que se cruzan con la misma prioridad se **rechazan**.
  7. Escribe el **Precio** (ej. $ 50.000) **o** marca **No aplica**.
  8. En **Administrar valores disponibles** agrega o quita rubros y procedencias (cada una con su botón "×").
- **"No aplica" no es $0:** un precio **vacío con "No aplica"** significa *"esta combinación no se vende"* (ej. estacionamientos para Público General). Con "No aplica" el campo de precio se deshabilita. El precio **cero no es válido**. Al vender, ese puesto no se cobra con el precio de otra categoría.
- **Datos oficiales cargados (ejemplo real de la demo):** la matriz municipal tiene 13 filas y 39 reglas (una por fila y categoría): Molino Sur, Molino Norte, Molino sin numerar, Tranque, Estacionamientos ($150.000 residentes; "no aplica" a Público General) y Ambulantes ($12.000). Las tres procedencias son **independientes** aunque Compañía y Graneros tengan hoy los mismos valores; la matriz oficial usa paridad "No aplica". Los puestos que no aparecen en la imagen **no reciben precio** (no se inventa).
- **El sistema confirma (cuadro bajo la matriz):**
  - Verde: **"Matriz lista para guardar"** · *"No hay rangos inválidos ni cruces ambiguos con la misma prioridad."*
  - Rojo: **"Revisa la matriz antes de guardar"** con la lista de errores.
  - Contador: *"3 reglas configuradas. Si dos reglas se cruzan, usa prioridades distintas para hacer explícita la decisión."* Sin reglas: *"Sin reglas configuradas · Agrega una regla para comenzar la matriz."*
- **Errores reales:** *"La regla N no tiene sector."* · *"La regla N tiene un rango o ubicación inválida."* · *"La regla N debe tener un precio entero positivo."* · *"La regla N no puede combinar rango y ubicación."* · *"La regla N solo puede usar paridad con un rango numérico."* · *"La regla N tiene una prioridad inválida."* · *"Las reglas X y Y se solapan sin prioridad explícita distinta."* · al agregar un valor repetido: *"Este rubro ya existe"* / *"Este tipo de procedencia ya existe"*.
- **Qué pasa al vender (lo que Paula ve):** el precio aparece solo, según el puesto, la procedencia y el rubro. Sin regla: *"Este puesto no tiene precio configurado. Pídele al administrador que lo cargue en Gestión de Ferias"* (varios: *"Los puestos #1, #2 no tienen precio configurado…"*). Procedencia sin precio: *"Hay puestos sin precio para la procedencia elegida. No se puede guardar la venta."*
- **Versiones:** cada vez que se guarda un cambio de precios, el sistema crea un **registro inmutable numerado** (versión 1, 2, 3…) con el "antes" y el "después", quién y cuándo; no se puede editar ni borrar. Se ve en el Historial. **Rollback:** no hay botón; volver atrás es editar la matriz y guardar los valores anteriores (queda como una versión nueva). Tampoco se puede reescribir una feria borrada.
- **Quién:** devs, admin (con código para editar). Vendedor y alcalde no la ven; el vendedor solo ve el efecto (el precio).

## 3.5 Agenda de pago por feria **[NUEVO]**
- **Qué es:** el municipio define **qué día paga cada grupo de puestos**, para repartir la afluencia (ej. 200 puestos el 8 de diciembre y 200 el 9). La fecha queda grabada en cada venta y se ve en el voucher.
- **Pasos (Marta):**
  1. En **Agenda de pagos** pulsa **+ Bloque**.
  2. Escribe la **fecha** (calendario real) y la **Cantidad** de puestos (cupo del bloque).
  3. Elige cómo asignar los puestos: **Asignar primeros** (los primeros disponibles, consecutivos, sin repetir los de otros bloques) o abre **Seleccionar puestos (n)** y marca uno por uno (modo manual). Los puestos de otro bloque aparecen bloqueados.
  4. Repite para cada día; **Eliminar** quita un bloque. Sin agenda: *"Sin agenda: las ventas seguirán funcionando como antes, sin fecha programada."*
- **El sistema confirma:** al guardar la feria; al vender, el voucher muestra **"Pago programado: <fecha>"** y el Dashboard "Pago: <fecha>" y "pago programado: <fecha>".
- **Errores reales:** *"El bloque N tiene una fecha inválida."* · *"El bloque N debe tener una cantidad positiva de puestos."* · *"El bloque N indica X puestos, pero selecciona Y."* · *"El puesto … está repetido en el bloque N."* · *"El puesto … está asignado a más de un bloque."* · *"El bloque N tiene un identificador repetido."* · *"El bloque N contiene un puesto inválido."*
- **Quién:** devs, admin (con código). Paula no la edita, pero cada venta suya hereda la fecha del bloque.

## 3.6 Código de autorización (cómo el administrador pide permiso a un superadmin) **[EXISTENTE]**
- **Qué es:** acciones delicadas del administrador (editar, activar/desactivar, eliminar una feria; asignar vendedores) exigen un **código de 6 dígitos** que emite un superadmin (o un usuario marcado como autorizador). El código queda ligado a esa acción y a esa feria y se gasta al usarse.
- **Pasos:** Marta pulsa Editar → el sistema pide el código → Tomás, en **Tu Código de Autorización** (elige la feria), lo genera y se lo dicta → Marta lo escribe.
- **El sistema confirma:** *"Edición autorizada por Tomás Rivera"*, *"Asignación autorizada por …"*; el nombre del autorizador queda en el Historial.
- **Quién:** pide: admin; emite: devs y autorizadores.

## 3.7 Asignar vendedores a una feria **[EXISTENTE]**
- **Pasos:** en la tarjeta de la feria **Asignar vendedores** → marcar a Paula → guardar.
- **El sistema confirma:** *"Vendedores asignados correctamente"* (queda "vendedor_asignado" en el Historial). Error: *"Error al asignar vendedores"*. Paula solo verá esa feria.
- **Quién:** devs; admin con código.

---

# Parte 4 · Usuarios y permisos

## 4.1 Crear, activar y dar permisos a un usuario **[EXISTENTE; el MFA y la sesión son nuevos]**
- **Pasos (Tomás):** **Gestión de Usuarios** → **Crear cuenta de acceso** → nombre, correo, contraseña (generador seguro), **rol**: Devs / Admin / Vendedor / Alcalde. Vendedor: ferias asignadas. Admin: marca permisos entre **Gestión de Ferias, Gestión de Puestos, Registrar Ventas, Ver Historial, Sobrescribir Ventas, Eliminar Ventas, Agregar Puestos, Eliminar Puestos** (los marcados con candado piden código). Editar, **activar/desactivar**, enviar correo de restablecimiento de contraseña o eliminar el acceso.
- **El sistema confirma:** *"Usuario creado exitosamente: <correo>"* · *"Usuario actualizado exitosamente"* · *"Datos del usuario actualizados exitosamente."* · *"Usuario activado exitosamente"* / *"…desactivado exitosamente"* · *"Se envió un correo a <correo> para restablecer su contraseña."* · *"Usuario eliminado exitosamente"* y el aviso *"Se quitó el acceso al panel. La cuenta de correo sigue existiendo en Firebase: <correo>. Para eliminarla del todo hay que hacerlo desde la consola de Firebase."*
- **Errores reales:** *"Por favor complete todos los campos obligatorios"* · *"Por favor ingrese una contraseña"* · *"La contraseña debe tener al menos 6 caracteres"* · *"Este correo electrónico ya está en uso"* · *"Correo electrónico inválido"* · *"Error al guardar usuario: …"*. Quien no es superadmin: *"Acceso Restringido · No tienes permisos para acceder a la gestión de usuarios."*
- **Aviso al manual (sección 0, punto 4):** los permisos finos hoy son informativos en pantalla; mandan el rol y, en reglas, `gestion_ferias`.
- **Quién:** solo devs.

---

# Parte 5 · Inscritos (panel) y asignación

## 5.1 Abrir el formulario y revisar a los inscritos **[EXISTENTE]**
- **Pasos (Marta):** en la feria, **Inscritos** → abrir/cerrar inscripciones → copiar el enlace o el **Código para incrustar** (**Copiar código**) → filtrar por **Todas / Por confirmar / Pendientes / Asignadas / Rechazadas** → **Buscar por nombre o RUT parcial**.
- **El sistema confirma:** *"Inscripciones abiertas"* / *"Inscripciones cerradas"*; la lista se actualiza en vivo. El RUT se ve parcial (los 3 últimos dígitos del cuerpo tapados, ej. "12.345.***-5").
- **Error:** *"No se pudo cambiar el estado de las inscripciones"*.
- **Quién:** devs, admin. **Alcalde:** ve un aviso de sin acceso; vendedor: el sistema lo manda a su panel.

## 5.2 Ver el detalle, el historial de envíos y el RUT completo **[EXISTENTE]**
- **Pasos:** **Ver envíos** → historial de envíos del voucher (destinatario, quién disparó cada envío). **Ver RUT completo**: elegir un **motivo** (*Verificación de identidad en mesa / Solicitud ARCOP de la persona / Corrección de datos*).
- **El sistema confirma:** el RUT completo, con traza de quién lo miró y para qué. **Solo el rol administrador** (no el superadmin) puede verlo: a otros la API responde *"Solo el administrador puede ver el RUT completo."*
- **Mensajes:** *"Todavía no hay envíos registrados para esta inscripción."* · *"No tienes permiso para operar esta feria."* · *"Tu sesión venció. Vuelve a entrar e intenta de nuevo."* · *"Hiciste demasiadas solicitudes. Espera un momento e intenta de nuevo."*
- **Quién:** envíos: devs y admin; RUT completo: solo admin.

## 5.3 Rechazar o devolver a pendiente **[EXISTENTE]**
- **Pasos:** **Rechazar** (modal "Rechazar inscripción" → confirmar) o **volver a pendiente**.
- **El sistema confirma:** *"Inscripción rechazada"* · *"Inscripción devuelta a pendiente"*. Errores: *"No se pudo rechazar la inscripción"* · *"No se pudo actualizar la inscripción"*.
- **Quién:** devs, admin. Las inscripciones "por confirmar" no se pueden gestionar hasta que la persona confirme.

## 5.4 Asignar un puesto a un inscrito y avisarle **[EXISTENTE]**
- **Pasos:** en una inscripción **Pendiente**, **Asignar puesto** → se abre la venta con los datos ya cargados → completar y registrar. El RUT completo se escribe a mano (*"El RUT completo solo lo ve el administrador. Escríbelo a mano para el comprobante."*).
- **El sistema confirma:** la inscripción pasa a **Asignada** y a Carlos le llega el correo *"Puesto asignado — Feria de Primavera"* con su voucher adjunto (ver 6.1).
- **Errores reales:** *"La venta quedó registrada, pero no se pudo actualizar la inscripción."* · *"La asignación quedó registrada, pero no se pudo enviar el correo."* · *"Esta inscripción no admite asignaciones."* · *"No tienes permiso para asignar puestos."*
- **Quién:** devs, admin.

## 5.5 Reenviar el voucher **[EXISTENTE]**
- **Pasos:** en el detalle, **Reenviar voucher** → confirmar (*"Se enviará al correo registrado de la inscripción. No se puede elegir otro correo."*).
- **El sistema confirma:** el mensaje que devuelve la API aparece a la vista tras cerrar la confirmación. Aviso preventivo en la lista: *"Voucher sin enviar: las normas de la feria están incompletas… Corrígelas en Gestión de Ferias y vuelve a avisar."*
- **Quién:** devs, admin.

---

# Parte 6 · La venta de puestos (día de feria)

## 6.1 Vender un puesto **[EXISTENTE; usa la matriz y la agenda nuevas]**
- **Qué es:** el vendedor atiende a un feriante, elige el puesto en el mapa y registra la venta.
- **Pasos (Paula):**
  1. Entra y llega al **panel de su feria**; el mapa muestra puestos por sector y estado. Si la jornada no está abierta, un superadmin/administrador la abre (*"Jornada de venta abierta hasta el fin del día."*).
  2. Selecciona uno o varios puestos disponibles (se **reservan** unos minutos para que nadie más los venda a la vez).
  3. Completa el formulario: nombre, RUT, celular (9 1234 5678), correo, edad, género, giro, rubro, procedencia, dirección y comuna de origen.
  4. El sistema **calcula el precio solo** con la matriz (rubro + procedencia + puesto) y le agrega la **fecha de pago programada** de la agenda.
  5. **Registrar Venta.**
- **El sistema confirma:** se abre el **comprobante (voucher)** con el total y el pago programado.
- **Errores reales:** *"RUT inválido: revisa el número y el dígito verificador."* · *"Ingresa el nombre completo (mínimo 3 caracteres)."* · *"Teléfono inválido. Usa un celular: 9 1234 5678."* · *"La edad debe ser un número entero entre 1 y 120."* · *"Selecciona un género."* · *"Indica el giro (mínimo 2 caracteres)."* · *"Selecciona un rubro de la lista."* · *"Selecciona el tipo de procedencia."* · *"Ingresa la comuna de origen."* · *"Solo puedes seleccionar puestos disponibles para venta"* · cupo: *"Cupo diario agotado: ya se vendieron N puestos hoy. Se reabre mañana."* / *"Cupo diario: solo quedan N puestos disponibles hoy (límite N)."* · *"Máximo N puestos por venta."* · *"No se pudo reservar el puesto. Intenta de nuevo."* · y los de precio de 3.4.
- **Quién:** devs, admin y vendedor (solo su feria). Alcalde: grilla en "Solo lectura".

## 6.2 Marcar pago, sobrescribir o anular una venta **[EXISTENTE]**
- **Pasos:** sobre un puesto vendido: marcar **pagado**, **corregir** datos, o **anular**. Superadmin lo hace directo; administrador y vendedor piden **código de autorización**.
- **El sistema confirma:** *"Corrección autorizada por <nombre>"* · *"Puesto N anulado exitosamente (Autorizado por <nombre>)."* (la venta anulada se conserva como respaldo inmutable).
- **Errores reales:** *"La modificación necesita un código de autorización válido."* · *"La anulación necesita un código de autorización válido."* · *"Autoriza y corrige un puesto por vez para mantener el código ligado al recurso."* · *"Error al anular el puesto N. Por favor intente nuevamente."*
- **Quién:** devs, admin, vendedor (con código los dos últimos). Alcalde: no.

## 6.3 Agregar o quitar puestos **[EXISTENTE]**
- **Pasos:** **Agregar puesto** / **Eliminar puesto extra** (devs y vendedor: confirman; **admin y vendedor al quitar piden código**).
- **El sistema confirma:** *"Puesto N agregado exitosamente al <sector>"* · *"Puesto #N eliminado exitosamente del <sector>"*. Errores: *"Error al agregar el puesto…"* · *"El puesto N está vendido: anula la venta con un código de autorización."* · *"No hay puestos extra en <sector> para eliminar"*.
- **Quién:** devs, admin, vendedor.

## 6.4 Venta validada en el servidor **[FUTURO — no demostrable]**
- **Qué es:** hoy la venta se valida en el navegador y en las reglas de Firebase. Está documentado el **contrato canónico** para que, más adelante, un servidor propio (Laravel) repita el cálculo de precio, el cupo, la reserva y la agenda y escriba la venta de forma atómica.
- **En el video:** una lámina, "En preparación". **No hay pantalla ni cambio visible**; el propio contrato dice que no activa Laravel como escritor ni cambia Firebase.
- **Quién:** nadie lo usa aún.

---

# Parte 7 · Los documentos que genera el sistema

| Documento | Cómo se obtiene | Qué contiene | Quién |
|---|---|---|---|
| **Voucher / comprobante de venta** | Al registrar la venta, o desde el puesto | Datos del feriante, fecha y hora, "Pago programado", "Atendido por", detalle de puestos, **Total a pagar**, normas de la feria | devs, admin, vendedor; alcalde puede abrirlo |
| **Correo "Confirma tu inscripción"** | Al inscribirse | Botón de confirmación, vence en 48 h | ciudadano |
| **Correo "Puesto asignado — <feria>"** | Al asignar | Sectores y números de puesto, total, dónde/cuándo pagar, fecha límite, **voucher PDF adjunto**, aviso de reasignación si no paga | ciudadano |
| **Informe PDF** ("Reporte profesional") | Dashboard → Exportar Datos | Resumen consolidado de ventas | devs, admin, alcalde, vendedor |
| **Datos CSV** de ventas | Dashboard → Exportar Datos | Por puesto: N°, sector, tipo, comprador, RUT, teléfono, procedencia, comuna de origen, precio modificado, vendedor, fecha de venta, **fecha de pago programada**, monto, estado de pago, retiro, estado de registro | devs, admin, alcalde (datos personales reducidos), vendedor |
| **Padrón de inscritos CSV** | Inscritos → Exportar CSV (queda registrado en el Historial) | Inscripciones filtradas, con puestos asignados y fecha de inscripción | devs, admin |
| **Historial CSV** | Historial → exportar | Últimas 500 acciones | devs, admin |

*"PDF generado correctamente"* / *"Error al generar PDF"* / *"Error al exportar CSV"* / *"No se pudo exportar el padrón de inscritos. Inténtalo nuevamente."*

---

# Parte 8 · Reportes e indicadores

## 8.1 Dashboard de la feria **[EXISTENTE]**
- **Pasos (Rodrigo):** **Ferias** → elegir la feria → **Dashboard**: ventas por día y sector (tabla y gráficos), cupo del día, selección de **Día Específico**, **Ver Ventas** (listado con búsqueda: *"No se encontraron ventas con ese criterio"* / *"No hay ventas registradas"*), **Exportar Datos** (PDF y CSV).
- **Quién:** devs, admin, alcalde (sin RUT completo; ve el RUT parcial), vendedor (su feria).

## 8.2 Historial de actividades **[EXISTENTE; recoge versiones de tarifa y activaciones]**
- **Qué es:** bitácora de solo agregado (nadie puede editarla ni borrarla). Recoge, entre otras, ferias creadas/activadas/desactivadas/eliminadas, tarifas con su versión, vendedores asignados, inscripciones abiertas/cerradas, exportaciones y ventas anuladas.
- **Pasos:** **Historial** → "Registro de las últimas 500 acciones realizadas en el sistema".
- **Quién:** ver: devs, admin, alcalde; exportar CSV: devs y admin. Vendedor: *"Acceso Denegado · No tienes permisos para ver el historial del sistema."*

---

# Parte 9 · Lo que el sistema hace solo

- **Cierra la sesión** por inactividad y **expulsa en tiempo real** a una cuenta desactivada o revocada (2.2).
- **Cierra el formulario público** cuando se desactiva una feria (3.2).
- **Crea el registro de versión** de la tarifa en cada cambio de precios, sin intervención (3.4).
- **Reserva el puesto** unos minutos mientras el vendedor lo tiene seleccionado, y la libera al vencer o al terminar (6.1).
- **Hereda la fecha de pago** de la agenda en cada venta (3.5).
- **Descarta bots** sin avisarles (campo oculto y tiempo mínimo de relleno) y limita los intentos por IP (1.1).
- **Vence los enlaces de confirmación** a las 48 horas (1.2).
- **Registra en el Historial** quién autorizó cada acción delicada, y quién miró un RUT completo y para qué.

# Parte 10 · Casos especiales

- **Inscripción con RUT repetido:** se permite a propósito (todo envío válido crea su inscripción); la mesa lo resuelve verificando la cédula y el panel marca los RUT repetidos.
- **Persona de Graneros** que quiere un puesto: el formulario público la rechaza; la atiende Fomento Productivo en la oficina (el sistema entrega ese contacto en el aviso de error).
- **Correo caído** al inscribirse: la inscripción sí queda registrada; el 201 es verdadero.
- **Puesto sin precio / "No aplica":** no se puede vender; se pide al administrador cargar el precio.
- **Fin de la feria:** inactivar conserva historial y ventas; una feria con tarifa registrada no se puede recrear con el mismo identificador.
- **Alcalde:** nunca ve datos personales completos ni inscripciones; solo ventas e historial.
- **Datos personales (Ley 21.719):** la inscripción guarda consentimiento y versión del aviso; el RUT completo exige motivo y deja traza.

---

# 12. Matriz de roles × funciones

Leyenda: **G** = gestiona/ejecuta · **L** = solo ve · **C** = ejecuta con código de autorización · **—** = sin acceso. Verificado en `firestore.rules`, `AuthGuard.jsx`, `GestionUsuarios.jsx` y el código de cada pantalla.

| Función | Superadmin (devs) | Admin | Vendedor | Alcalde | Ciudadano |
|---|---|---|---|---|---|
| Inscribirse en el formulario público **[NUEVO]** | — | — | — | — | G (solo fuera de Graneros) |
| Iniciar sesión; sesión por inactividad **[NUEVO]** | G | G | G | G | — |
| MFA SMS (apagado) **[NUEVO]** | G | G | G | — | — |
| Ver lista de ferias; pestañas y búsqueda **[NUEVO]** | G | G | L (solo asignadas) | L | — |
| Crear feria | G | G (sin código) | — | — | — |
| Editar feria (incluye matriz y agenda) **[NUEVO]** | G | C | — | — | — |
| Activar / desactivar feria **[NUEVO]** | G | C | — | — | — |
| Eliminar feria | G | C | — | — | — |
| Matriz de precios y versiones **[NUEVO]** | G | C | — | — | — |
| Agenda de pago **[NUEVO]** | G | C | — | — | — |
| Asignar vendedores a una feria | G | C | — | — | — |
| Emitir códigos de autorización | G | Solo si está marcado "puede autorizar" | Solo si está marcado | — | — |
| Abrir / cerrar inscripciones | G | G | — | — | — |
| Ver inscritos, rechazar, exportar padrón | G | G | — | — (aviso) | — |
| Ver envíos del voucher; reenviar voucher | G | G | — | — | — |
| Ver RUT completo (con motivo) | — | G | — | — | — |
| Asignar puesto a un inscrito | G | G | — | — | — |
| Abrir jornada de venta | G | G | — | — | — |
| Vender puesto | G | G | G (su feria) | — | — |
| Marcar pago | G | G | G | — | — |
| Sobrescribir / anular venta | G (directo) | C | C | — | — |
| Agregar puesto | G | C | G (confirma) | — | — |
| Eliminar puesto | G | C | C | — | — |
| Dashboard, Ver Ventas, PDF y CSV de ventas | G | G | G (su feria) | L (RUT parcial) | — |
| Historial: ver | G | G | — | L | — |
| Historial: exportar CSV | G | G | — | — | — |
| Gestión de usuarios y permisos | G | — | — | — | — |

**Notas de la matriz**
- Los **permisos finos** del administrador (`gestion_ferias`, `gestion_puestos`, `ventas`, `historial`, `sobrescribir_ventas`, `eliminar_ventas`, `agregar_puestos`, `eliminar_puestos`) se ven como etiquetas en Usuarios, pero las pantallas **no los consultan**: manda el rol. En las reglas, solo `gestion_ferias` (o `configurar_ferias`) se exige y **solo cuando la feria pertenece a un municipio** (administrador de otro municipio no configura ferias ajenas). **Recomendación al equipo:** decidir si se aplican de verdad antes de decir en el manual que "el administrador solo puede lo que se le marcó".
- El **administrador** y el **vendedor** acceden solo a ferias de su municipio; el vendedor solo a las asignadas.
- El **superadmin** puede hacer sin código lo que a otros les pide código.

---

# Cómo usar esto

## Para los MANUALES (PDF "Cómo usar las nuevas funcionalidades y qué roles tienen acceso")
Estructura sugerida (cada manual abre con "quién eres y qué vas a lograr" y el trozo del recorrido que te toca):
1. **Guía del ciudadano** (1 página): inscribirse, confirmar el correo, errores frecuentes, qué hacer si vives en Graneros. *Solo cuando la pantalla esté integrada.*
2. **Manual del administrador (Marta)** — su día: abrir la feria, matriz de precios, agenda, activar/abrir, inscritos, asignar y avisar. Partes 3, 5, 6.2, 7.
3. **Manual del superadmin (Tomás)** — usuarios, permisos, códigos de autorización, sesiones y MFA. Partes 2, 3.6, 4.
4. **Manual del vendedor (Paula)** — entrar, ver su feria, vender, pagar, qué hacer si no hay precio. Partes 2.1, 6.
5. **Manual del alcalde (Rodrigo)** — Dashboard e Historial en solo lectura. Partes 8, 12.
6. **Anexo: matriz de roles × funciones** (sección 12) y **glosario**: activa vs. abierta, "no aplica" vs. $0, prioridad, bloque de agenda, versión de tarifa.
Cada manual incluye una tabla "Qué hacer si ves este mensaje" tomada de los errores reales de cada parte.

## Para el GUION del video (8–12 min, tono cálido de guía, subtítulos siempre)
Datos y personas ficticios, entorno de demostración. Cada tarea = una escena: *Qué es* → narrar, *Pasos* → grabar, *El sistema confirma* → cierre.

| # | Escena | Tiempo | Quién actúa | Contenido |
|---|---|---|---|---|
| 1 | Bienvenida y agenda | 0:30 | Locución | Marca, "novedades de la versión", qué veremos |
| 2 | El elenco y el recorrido | 0:45 | Los 6 personajes | Fotos con nombre y rol; la historia de la Feria de Primavera en 30 s |
| 3 | Entrar y sesiones seguras **[NUEVO]** | 1:00 | Paula, Tomás | Login; inactividad; verificación periódica; desactivar una cuenta y ver cómo se cierra al instante (2.1–2.2) |
| 4 | MFA por SMS (lámina) **[NUEVO]** | 0:30 | Tomás | "Preparada, se activa con Blaze": el flujo del SMS en una lámina, sin SMS real (2.3) |
| 5 | Gestión de ferias: pestañas y filtros **[NUEVO]** | 1:00 | Marta | Activas/Inactivas, búsqueda, paginación; activa vs. abierta y el cierre automático del formulario (3.1–3.2) |
| 6 | Matriz de precios **[NUEVO]** | 2:00 | Marta | Regla pares/impares; rango abierto; procedencia y rubro; estacionamientos con "No aplica" (≠ $0); prioridad y el aviso de cruce; mensaje verde/rojo; versión en el Historial (3.4) |
| 7 | Agenda de pago **[NUEVO]** | 1:00 | Marta | 200 puestos el 8 y 200 el 9; "Asignar primeros" y selección manual; error de puesto repetido (3.5) |
| 8 | Inscripción para forasteros **[NUEVO]** | 1:15 | Carlos, Rosa | Autocompletado de comuna; rechazo de Graneros; correo y confirmación con número INS (1.1–1.2). *Se graba solo cuando la pantalla esté integrada; si no, láminas.* |
| 9 | Inscritos y asignación | 1:00 | Marta | Revisar, RUT parcial, asignar, voucher por correo (5.1, 5.4) |
| 10 | Día de feria: la venta **[EXISTENTE]** | 1:15 | Paula | El precio aparece solo por la matriz; pago programado en el voucher; "puesto sin precio" (6.1, 7) |
| 11 | Quién puede qué | 0:45 | Rodrigo, Tomás | Matriz de roles; el alcalde en solo lectura; códigos de autorización (secciones 3.6 y 12) |
| 12 | Lo que viene y cierre | 0:30 | Locución | Venta validada en servidor (en preparación); recap; "todo queda registrado y auditado" |

Total aprox.: 11:30 (si se recorta MFA y 12 queda en ~10:30). Cada capítulo abre con carta de título y marca; lower-third con foto y nombre cuando un personaje actúa; resaltar el elemento clave de cada paso; mostrar el archivo generado (voucher, CSV).

## Pendientes antes de grabar
1. Integrar o aprobar la pantalla de inscripción con autocompletado (rama `feature/claude-form-forasteros-20261106`) y el servidor (`feature/claude-api-forasteros-20261106`).
2. Confirmar con Fomento Productivo cómo se relaciona la procedencia fija "Otra Comuna" con las categorías de la matriz oficial.
3. Decidir si los permisos finos del administrador se aplicarán de verdad.
4. Decidir si se agrega duración máxima absoluta de sesión en el panel (hoy solo la impone el servidor).
5. Leer en vivo cada mensaje citado, con datos ficticios y un usuario por rol.
