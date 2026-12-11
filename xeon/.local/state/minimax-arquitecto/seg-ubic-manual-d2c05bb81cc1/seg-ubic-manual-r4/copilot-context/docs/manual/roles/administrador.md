# Manual del administrador — Seguridad Pública de Graneros

> **Para quién es:** quien administra el sistema. En los ejemplos aparece **Andrés Navarro**, un
> personaje ficticio: todas las personas, RUT, correos, folios y patentes de las capturas son
> inventados.
>
> **Qué vas a lograr:** dar y quitar accesos con el rol correcto, mantener el catálogo y la flota
> listos para despachar, acreditar la edad del titular en una solicitud ARCOP, cortar el acceso de
> un teléfono perdido, revisar la auditoría y saber si el sistema está sano. **No lees datos de
> vecinos si no te corresponde:** tener todos los permisos no es motivo para abrir fichas.

## Índice

1. [Tu superficie y cómo entras](#1-tu-superficie-y-cómo-entras)
2. [Tu trabajo, en orden](#2-tu-trabajo-en-orden)
   - [2.1 Crear una cuenta y asignarle rol](#21-crear-una-cuenta-y-asignarle-rol)
   - [2.2 Editar, rotar la contraseña o borrar una cuenta](#22-editar-rotar-la-contraseña-o-borrar-una-cuenta)
   - [2.3 Roles y permisos (Shield)](#23-roles-y-permisos-shield)
   - [2.4 Revisar la auditoría y los eventos](#24-revisar-la-auditoría-y-los-eventos)
   - [2.5 Revisar la salud del sistema](#25-revisar-la-salud-del-sistema)
   - [2.6 El escritorio de la consola](#26-el-escritorio-de-la-consola)
   - [2.7 Los tours de ayuda (Onboarding)](#27-los-tours-de-ayuda-onboarding)
   - [2.8 Revocar el acceso de terreno (teléfono perdido)](#28-revocar-el-acceso-de-terreno-teléfono-perdido)
   - [2.9 Tipos de incidente: SLA propio y protocolo](#29-tipos-de-incidente-sla-propio-y-protocolo)
   - [2.10 Móviles, kilometraje y vencimientos, mantenciones, combustible e inventario](#210-móviles-kilometraje-y-vencimientos-mantenciones-combustible-e-inventario)
   - [2.11 ARCOP: acreditar la edad del titular y resolver solicitudes](#211-arcop-acreditar-la-edad-del-titular-y-resolver-solicitudes)
   - [2.12 La papelera de incidentes: borrar con motivo y restaurar](#212-la-papelera-de-incidentes-borrar-con-motivo-y-restaurar)
   - [2.13 Adjuntar fotos que llegaron por otro canal](#213-adjuntar-fotos-que-llegaron-por-otro-canal)
   - [2.14 Los teléfonos de patrulla y el catálogo de actualizaciones](#214-los-teléfonos-de-patrulla-y-el-catálogo-de-actualizaciones)
   - [2.15 Encender o apagar la grabación de voz en terreno](#215-encender-o-apagar-la-grabación-de-voz-en-terreno)
3. [Lo que el sistema hace solo y te afecta](#3-lo-que-el-sistema-hace-solo-y-te-afecta)
4. [Privacidad y buenas prácticas (Ley 21.719)](#4-privacidad-y-buenas-prácticas-ley-21719)
5. [Preguntas frecuentes](#5-preguntas-frecuentes)
6. [Referencias](#6-referencias)

---

## 1. Tu superficie y cómo entras

Trabajas en el **panel de gestión** (`/admin`, rotulado «Administración»), desde un computador.
Tu menú tiene más grupos que el de los demás: **Privacidad** (Solicitudes ARCOP), **Seguridad Pública** (sala, incidentes, turnos, flota, reportes, catálogo,
plantillas, ARCOP), **Administración** (Usuarios, Roles, Auditoría) y **Sistema** (Onboarding, Salud del
sistema). Desde la consola (`/consola`) también abres **Eventos**.

![Panel con el menú del administrador: Escritorio, Privacidad, Seguridad Pública, Administración; a la derecha, la lista de Roles](../img/roles/administrador/02-roles.webp)

> **El mapa vive solo en la sala.** Las pantallas «Mapa operativo» y «Tablero de despacho» del panel están **ocultas** (no aparecen en el menú y, si abres su enlace, el sistema dice que no tienes acceso). En su lugar, el menú del panel trae **«Sala de operaciones»** y **«Mapa de la sala»**, que muestran el mismo mapa en vivo de la sala. Si alguien necesita volver a ver las pantallas viejas, es una decisión de informática (se enciende sin reinstalar nada).

**Cómo entras (con segundo factor):**

1. En la portada toca **«Acceso funcionarios»** → **«Acceso al sistema»**.
2. Escribe **«Correo electrónico»** y **«Contraseña»** y toca **«Entrar»**.

   ![Pantalla «Acceso al sistema»](../img/roles/administrador/01-acceso-al-sistema.webp)

3. En **«Verificación en dos pasos»** escribe el **«Código de 6 dígitos»** que llegó a tu correo y
   toca **«Verificar código»** («Enviar otro código» si no llegó).

**A dónde llegas:** al **Escritorio del panel**. Sus tarjetas dependen de los permisos; la de
**«Solicitudes ARCOP vencidas / por vencer»** (vencen dentro de 5 días), en la práctica, hoy solo
la ves tú (hallazgo del mapa funcional: su permiso no está asignado a otro rol).

**Si algo sale mal al entrar:** «Credenciales inválidas.», «Demasiados intentos. Inténtalo de nuevo en N
segundos.» (en `/admin/login`; en `/login` la página se detiene con un error 429: espera un minuto), «El código ingresado es incorrecto o ha expirado.»,
«Ya pediste varios códigos. Espera N minutos antes de pedir otro.» y «No pudimos enviarte el
código. …». Si el código no le llega a **nadie**, revisa «Correo» en Salud del sistema (2.5).
«Recordarme» nunca salta el segundo factor.

---

## 2. Tu trabajo, en orden

### 2.1 Crear una cuenta y asignarle rol

**Qué es:** dar acceso a un funcionario con el rol que le corresponde: **operador**,
**supervisor**, **jefatura**, **patrullero** o **administrador**. El rol decide todo lo que la
cuenta puede ver y hacer; no se reparten permisos persona por persona.

**Pasos:**

1. En **Administración → «Usuarios»** ves cada cuenta con su rol (Nombre, Correo, Roles, Creado).
   El buscador de la tabla filtra por nombre o correo.

   ![Listado de Usuarios con sus roles y las acciones Editar y Revocar acceso de terreno](../img/roles/administrador/03-usuarios.webp)

2. Toca **«Crear usuario»** y completa **«Nombre»**, **«Correo»** y **«Contraseña»**. El ícono de
   la llave genera una contraseña segura («Contraseña segura generada — Haz clic en el icono del
   ojo para verla.»); el ojo la muestra.
3. En **«Roles»** elige el rol.

   ![Formulario «Crear usuario» con nombre, correo, contraseña enmascarada y el selector de Roles](../img/roles/administrador/04-crear-usuario.webp)

4. Toca **«Crear»** (o «Crear y crear otro»).

**El sistema confirma:** «Usuario creado», y vuelves al listado **«Usuarios»** con la cuenta nueva. La persona
recibe el correo de bienvenida «Tu cuenta en …».

![Aviso «Usuario creado» y la cuenta nueva con el rol Operador](../img/roles/administrador/05-usuario-creado.webp)

**Si algo sale mal:**

| Mensaje | Qué pasó | Qué hacer |
|---|---|---|
| «El campo correo ya ha sido registrado.» | Ya existe una cuenta con ese correo. | Busca la cuenta existente y edítala. |
| «Solo un administrador puede otorgar o retirar el rol «administrador».» | Otro rol intentó dar o quitar administrador. | Hazlo tú. |
| «No se puede quitar el rol al último administrador: el sistema quedaría sin nadie que lo administre.» | Era el último administrador. | Crea o asigna otro administrador antes. |

**Nota:** el escritorio de la consola avisa «N cuenta(s) creada(s) sin ningún rol: no pueden entrar
a nada.» (2.6). El **patrullero** no usa el panel: entra solo a la app de terreno del teléfono.

### 2.2 Editar, rotar la contraseña o borrar una cuenta

**Qué es:** cambiar nombre, correo, contraseña o rol; borrar una cuenta que ya no corresponde.

**Pasos:**

1. En «Usuarios» toca **«Editar»** en la fila.
2. Cambia lo que haga falta. En **«Contraseña»**: «Déjala en blanco para mantener la actual.» Para **rotarla**, escribe o genera una nueva con la llave.
3. En **«Roles»**, quita un rol con la «x» de su etiqueta o agrega otro.
4. Toca **«Guardar cambios»**. Para eliminar la cuenta, **«Borrar»** (arriba a la derecha) y
   confirma.

**El sistema confirma:** «Guardado» (o el aviso de borrado del panel).

**Si algo sale mal:** las mismas reglas del rol administrador de 2.1.

> **No existe «desactivar usuario».** Para cortar el acceso de un patrullero usa 2.8; para
> cualquier otra cuenta, quítale el rol o bórrala.

### 2.3 Roles y permisos (Shield)

**Qué es:** la pantalla **«Roles»** (grupo «Administración») con las casillas de permisos de cada
rol: recursos, páginas, tarjetas del escritorio y permisos propios del despacho (despachar,
descartar, cancelar, revocar acceso de terreno, escuchar o entregar audio…).

**Pasos:**

1. Entra a **«Roles»** (captura de la sección 1: Administrador, Operador, Supervisor, Jefatura,
   Patrullero, con su número de permisos).
2. Toca **«Editar»** en un rol, marca o desmarca permisos y guarda. Para uno nuevo, toca **«Crear rol»**,
   escribe el nombre, marca sus permisos y guarda: aparece «Rol creado» y vuelves a la lista. La lista
   no muestra ni pide «Guard»: eso lo fija el sistema.

**El sistema confirma:** «Guardado». El cambio afecta a todas las cuentas de ese rol en el panel,
la sala y la app.

**Ten en cuenta:**

- El rol **Administrador** muestra «Todos (acceso total)» en la columna de permisos, porque los pasa
  **todos** por regla general.
- El rol **Patrullero** muestra 0: no entra al panel; su acceso lo decide el rol mismo en la app.
- **No borres roles** («Borrar»): las cuentas quedarían sin acceso. Tampoco inventes permisos
  sueltos: cada cambio de permisos es una decisión de la Dirección y queda en la auditoría.
- Hallazgo conocido: la jefatura no tiene el permiso de editar móviles, por lo que no puede
  actualizar los vencimientos (ver 2.10). Corregirlo aquí es una decisión que debe tomar la
  Dirección; mientras tanto los actualizas tú.

### 2.4 Revisar la auditoría y los eventos

**Qué es:** quién hizo qué y cuándo: cambios de estado, lecturas de datos personales, pedidos de
foto original, moderación de respuestas, exportaciones, revocaciones y borrados de incidentes. La ven
**el administrador y la jefatura** (esta última, solo para leer); el supervisor y el operador no.

**Auditoría (panel):**

1. Entra a **Administración → «Auditoría»**. Columnas: **Fecha**, **Usuario** («Sistema» si fue
   automático), **Acción**, **Entidad**, **ID registro**, **Evento** y los cambios. Filtra por
   evento con el embudo.

   ![Auditoría con «Acceso de terreno revocado desde el panel» en la primera fila, seguida de moderaciones y transiciones](../img/roles/administrador/17-auditoria.webp)

2. Es **de solo lectura**: nadie la edita desde el panel. Las direcciones IP se guardan en clave
   (hash), nunca a la vista.

**Eventos (consola):**

1. En la consola (`/consola`) toca **«Eventos»** → **«Registro de actividad»** (Fecha, Qué pasó,
   Sobre qué, Quién, Detalle).
2. En **«Filtrar eventos»** escribe, por ejemplo, «terreno» («Busca en las cuatro columnas a la
   vez. Ignora tildes y mayúsculas.»).
3. Toca **«Ver detalle»** para ver el evento completo.

![Eventos filtrados por «terreno»: «1 de los 100 eventos más recientes coincide con el filtro.»](../img/roles/administrador/18-eventos.webp)

**El sistema confirma:** «N de M eventos coinciden con el filtro.»

**Si algo sale mal:** «Ningún evento coincide con el filtro.» — cambia o borra el texto.

### 2.5 Revisar la salud del sistema

**Qué es:** un semáforo en palabras de lo que la central necesita para funcionar. Lo pueden leer
todos los que entran al panel (sirve al turno de noche), pero tú eres quien lo mira a diario.

**Pasos:**

1. Entra a **Sistema → «Salud del sistema»**.
2. Lee cada recuadro: **Base de datos**, **Entrega de avisos**, **Tareas programadas**, **Avisos
   que no salieron**, **Tiempo real**, **Correo**, **Permiso para enviar correo** (solo aparece si el correo sale por Microsoft), **Memoria del
   sistema** y **Espacio en disco** (con transcripción y visión solo si sus interruptores están
   encendidos).
3. Baja a **«Si algo está en rojo»**.

![Salud del sistema: las tarjetas en «Bien», salvo «Tareas programadas» en «Mal» y «Correo» en «Atención»](../img/roles/administrador/19-salud-del-sistema.webp)

**El sistema confirma (en verde):** «Los avisos de denuncias y pánico se están entregando.»,
«Corren el escalamiento y los borrados por plazo legal.», «El mapa y los avisos se actualizan
solos.», «El sistema puede enviar correo.», «Funciona: los avisos en vivo y el cierre de sesiones pueden usarla.» (Memoria del sistema)

**Si algo está en rojo:** «Anota qué dice el recuadro rojo y pásalo tal cual a quien mantiene el
servidor…». Los rojos posibles:

| Recuadro | Mensaje | Qué significa |
|---|---|---|
| Base de datos | «No responde. No se puede tomar ninguna denuncia.» | Base caída: urgencia. |
| Entrega de avisos | «Sin señal desde … Las denuncias se están guardando, pero NO van a sonar en pantalla. Avisa a quien mantiene el servidor y coordina por radio mientras tanto.» | La cola de trabajos no corre. |
| Tareas programadas | «Sin señal … No se escala lo que nadie atiende ni se borra lo que corresponde por plazo legal.» | El planificador se detuvo. |
| Tiempo real | «Apagado: el mapa y los avisos no se actualizan solos, hay que recargar la página.» | El servicio en vivo está caído. |
| Correo | «Falta configurar el envío (N datos). Ningún correo sale del sistema, incluido el escalamiento.» | Correo sin configurar (ni códigos de ingreso ni escalamiento). |
| Permiso para enviar correo | «Venció hace N días: el correo ya no sale. Hay que renovarlo en el registro de la aplicación.» | Credencial de envío vencida. |
| Memoria del sistema | «No responde. Sin ella no se entregan avisos ni se pueden cerrar sesiones.» | Memoria caída. |

> En la captura, «Correo» está en rojo porque el equipo de grabación no tiene correo configurado.
> El respaldo diario de la base se vigila también desde aquí. El monitor técnico de colas
> (Horizon, `/horizon`) es solo tuyo y no lo usa nadie más.

### 2.6 El escritorio de la consola

**Qué es:** la portada de `/consola` (pestaña **«Escritorio»**, junto a Sala, Mi turno y Eventos).

**Pasos:** abre `/consola` o toca «Escritorio» en la barra de la consola.

**El sistema confirma:** tres tarjetas:

- **«Cuentas con acceso»**: «Todas las cuentas tienen un rol asignado.» o el aviso «N cuenta(s)
  creada(s) sin ningún rol: no pueden entrar a nada.»
- **«Eventos de hoy»**: «Registrados en la bitácora desde las …» (o «Sin movimiento registrado
  desde las …»).
- **«Entorno»**: «Estás trabajando sobre los datos reales.» o «Copia de trabajo: lo que hagas acá
  no afecta a los datos reales.» Míralo antes de probar algo.

> Esta pantalla no aparece en las capturas del video; los textos salen del catálogo.

### 2.7 Los tours de ayuda (Onboarding)

**Qué es:** los recorridos guiados que cada funcionario ve al tocar **«Ayuda»** en el panel.

**Pasos:**

1. Entra a **Sistema → «Onboarding»**.
2. Crea o edita un tour: **«Nombre»**, **«Sistema»**, **«Rol»** («El tour se mostrará a los
   usuarios con este rol.»), **«Superficie»**, **«Activo»**; en las pestañas, los pasos (título,
   descripción, elemento de la pantalla, posición) y el progreso por usuario (se puede resetear).
3. Toca **«Previsualizar»** para verlo antes de activarlo.

**El sistema confirma:** «Guardado». Hoy viene sembrado solo el tour inicial del panel para el rol
administrador; los demás roles no tienen tour hasta que los crees.

> Esta pantalla no aparece en las capturas del video; los textos salen del catálogo.

### 2.8 Revocar el acceso de terreno (teléfono perdido)

**Qué es:** cierra la app de terreno en el teléfono de un patrullero y, si hace falta, le quita el
rol para que no vuelva a entrar. El supervisor también puede hacerlo sin esperarte.

**Pasos:**

1. En **«Usuarios»** busca al patrullero (por ejemplo, «Ignacio») y toca **«Revocar acceso de
   terreno»** en su fila.
2. Escribe el **«Motivo»** («Obligatorio. Queda en la bitácora. Sin correos ni datos de
   personas.»), por ejemplo «Teléfono extraviado durante el patrullaje».
3. En **«Qué hacer»** marca lo que corresponde (viene marcada la primera):
   - **«Cerrar sus sesiones de la app de terreno»**: la app de ese teléfono se cierra.
   - **«Quitar el rol Patrullero: cierra la sesión abierta y no le deja abrir otra»**.

   ![Diálogo «Revocar acceso de terreno de» la persona elegida, con el motivo y el grupo «Qué hacer» con «Cerrar sus sesiones de la app de terreno» marcada](../img/roles/administrador/14-revocar-acceso-de-terreno.webp)

4. Toca **«Revocar»**.

**El sistema confirma:** **«Acceso de terreno revocado»** con un resumen. Si solo cerraste las
sesiones: «Se cerró 1 sesión de la app de terreno. Conserva el rol patrullero: con su contraseña puede volver a entrar. Si el teléfono se
perdió, quita el rol o cambia la contraseña.» (o «Se cerraron N sesiones…»). Si quitaste el rol: «… Ya no tiene el rol
patrullero: no puede volver a entrar a la app.» En el teléfono aparece «Tu sesión se cerró: la
central revocó el acceso de este teléfono.» Si la persona no tenía sesiones abiertas y no
quitaste el rol, el aviso es informativo y se titula «No había nada que revocar».

![Aviso «Acceso de terreno revocado»: conserva el rol patrullero y con su contraseña puede volver a entrar](../img/roles/administrador/16-acceso-revocado.webp)

**Cuándo además rotar la contraseña o quitar el rol:**

| Situación | Qué marcar | Qué más hacer |
|---|---|---|
| Teléfono del móvil que se reinstala o cambia de manos, sin riesgo | «Cerrar sus sesiones…» | Nada: el patrullero vuelve a entrar con su contraseña. |
| **Teléfono perdido o robado** | «Cerrar sus sesiones…» | **Además**: quita el rol Patrullero (la otra casilla) **o** rota su contraseña en «Editar» (2.2). Cerrar las sesiones **no impide** volver a entrar con la contraseña. |
| La persona deja de patrullar (baja, cambio de funciones) | Las dos casillas | Si deja el municipio, borra la cuenta (2.2). |
| Sospecha de que alguien conoce su contraseña | «Cerrar sus sesiones…» | Rota la contraseña y avísale por un canal seguro. |

**Si algo sale mal:**

| Mensaje | Qué pasó |
|---|---|
| «Marca al menos una de las dos casillas.» | No elegiste qué revocar. |
| «El motivo es obligatorio, de hasta 200 caracteres y sin correos.» | Motivo vacío, largo o con un correo. |
| «El acceso de un administrador no se revoca desde aquí.» | La cuenta es administradora. |
| «No puedes revocar tu propio acceso desde aquí.» | Intentaste revocarte a ti. |
| «No se pudieron cerrar sus sesiones de terreno — Puede que alguna sesión de la app de terreno siga abierta. …» | Falla parcial: el aviso dice si el rol Patrullero SÍ o NO se quitó. Repite la revocación y, si persiste, quita el rol. |

![El diálogo exige marcar al menos una de las dos casillas](../img/roles/administrador/15-revocar-sin-casilla.webp)

La revocación queda en la **Auditoría** («Acceso de terreno revocado desde el panel») y en
**Eventos** (2.4).

### 2.9 Tipos de incidente: SLA propio y protocolo

**Qué es:** el catálogo de hechos (robo, hurto, riña, ruidos molestos…) con su prioridad sugerida
y, para cada tipo, su propio plazo por etapa y el protocolo que ve la operadora en la ficha. Lo
editan el supervisor y tú; la jefatura solo lo ve.

**Pasos:**

1. Entra a **«Tipos de incidente»**: Orden, Código, Nombre, Prioridad sugerida, Activo y cuántos
   incidentes tiene cada uno.

   ![Tipos de incidente con su código, prioridad sugerida y el botón Crear tipo de incidente](../img/roles/administrador/06-tipos-de-incidente.webp)

2. Toca **«Editar»** (o **«Crear tipo de incidente»**): **Código** («Sin acentos ni eñes: se usa
   en la base y en las URL.»), **Nombre** («El nombre que ve el operador. Acá sí van los
   acentos.»), **«Prioridad sugerida»**, **«Color de la etiqueta»** (se elige de una lista), **«Orden en la lista»** y
   **«Activo»** («Un tipo inactivo no se ofrece al registrar, pero se conserva en el histórico.»).
3. En **«SLA propio y protocolo»** (opcional; vacío = el plazo general de la central): «SLA de
   pánico (min)», «SLA de denuncia sin confirmar (min)», «SLA sin atender (min)», «SLA de
   asignado sin acuse (min)» y **«Protocolo»** («Qué hacer primero ante este tipo de incidente. Lo
   ve el operador en la ficha; el vecino nunca lo ve.»).
4. Toca **«Guardar cambios»**.

![«SLA propio y protocolo» del tipo Riña: SLA sin atender 5 minutos, protocolo escrito y el aviso «Guardado»](../img/roles/administrador/07-sla-propio-y-protocolo.webp)

**El sistema confirma:** «Guardado». La sala aplica el plazo propio en sus alertas («Por vencer»,
«Vencido») y muestra el protocolo en la ficha.

**Si algo sale mal:** los campos con asterisco son obligatorios. El protocolo tiene hasta 2000
caracteres y **nunca** lleva nombres, direcciones ni datos de una persona (Ley 21.719).

**Tipos de procedimiento:** en **«Tipos de procedimiento»** están los que la patrulla elige en la
app (código, nombre, categoría, «permite infracción», activo, orden). Los pasos del protocolo de
cada tipo vienen cargados de fábrica: no hay pantalla para editarlos.

### 2.10 Móviles, kilometraje y vencimientos, mantenciones, combustible e inventario

**Qué es:** la flota lista para despachar. Sin móviles activos la central no tiene a quién
mandar.

**Móviles:**

1. Entra a **«Móviles»**: Código, Nombre, Tipo, Patente, «Última posición», «Señal» (Al día /
   Retrasada / Sin señal) y Batería.

   ![Listado de Móviles con su señal: P-03 «Sin señal · nunca reportó»](../img/roles/administrador/08-moviles.webp)

2. **«Crear móvil»** o **«Editar»**: **Código** («Como lo nombra la radio: P-01, M-02.»),
   **Nombre**, **Tipo** (Automóvil, Motocicleta, Bicicleta — «Solo los motorizados registran
   kilometraje: una bicicleta no lleva odómetro.»), **Patente** y **Activo** («Un móvil inactivo
   deja de aparecer para despachar, pero conserva su historial.»).
3. En **«Kilometraje y vencimientos»**: «Kilometraje actual» y los vencimientos de **revisión
   técnica**, **permiso de circulación** y **SOAP**. Toca **«Guardar cambios»**.

   ![Editar móvil (P-03) con la sección Kilometraje y vencimientos](../img/roles/administrador/09-movil-kilometraje-y-vencimientos.webp)

**El sistema confirma:** «Guardado». El escritorio de jefatura y supervisión muestra «Vencidos» y
«Vencen pronto» (dentro de 30 días).

> **Hallazgo — la jefatura no puede editar estas fechas hoy.** Aunque responde por la flota, su
> rol no tiene el permiso de editar el móvil, que es donde viven los vencimientos. Mientras la
> Dirección no decida corregirlo en «Roles» (2.3), las fechas las actualizas tú cuando la jefatura
> te las pida.

Listado vacío: «Todavía no hay móviles cargados — Sin móviles la central no puede despachar a
nadie.»

**Mantenciones:** **«Crear mantención»** con Móvil, Fecha, Tipo, Kilometraje («Si es mayor al
actual del móvil, lo actualiza.») y Nota. Normalmente las registra la jefatura (ver su manual).

**Combustible:** las cargas (móvil, turno, litros, monto, odómetro, fecha) con el total del
período. Las registran la central y la patrulla.

**Inventario:**

1. Entra a **«Inventario»**: Código, Nombre, Categoría, Estado y Activo.

   ![Inventario con radios, chalecos, botiquín, extintor y linterna](../img/roles/administrador/10-inventario.webp)

2. Para cambiar un estado (por ejemplo, una linterna que volvió rota), toca **«Editar»**, elige
   **«Estado»** (Bueno, Regular, Dañado, De baja) y **«Guardar cambios»**. Nuevo ítem: **«Crear
   ítem»**.

   ![Editar ítem «Linterna recargable» con estado Dañado y el aviso «Guardado»](../img/roles/administrador/11-item-danado.webp)

**Si algo sale mal:** los campos obligatorios vacíos se marcan en el formulario.

### 2.11 ARCOP: acreditar la edad del titular y resolver solicitudes

**Qué es:** un vecino puede ejercer en el mesón sus derechos sobre sus datos (Ley 21.719):
**A**cceso, **R**ectificación, **C**ancelación o supresión, **O**posición y **P**ortabilidad.
Antes de recibir la solicitud se acredita su fecha de nacimiento con la cédula en la mano: los
menores ejercen por su representante legal.

**Acreditar la fecha de nacimiento:**

1. Entra a **«Acreditar edad (ARCOP)»**. La pantalla lo aclara: «No se le pide a todo el que llama
   a reportar algo. Complétala acá solo cuando alguien va a ejercer un derecho ARCOP (Ley 21.719) y
   ya está mostrando su cédula en el mesón.»
2. En **«Denunciante»**, **«Buscar por RUT…»** (con o sin puntos ni guión). El nombre y el apellido
   van cifrados: no se buscan por texto; si no tienes el RUT, ubica el incidente por folio y entra
   al RUT desde ahí.
3. Escribe la **«Fecha de nacimiento»** y el **«Documento con que se acreditó»** (por ejemplo
   «Cédula de identidad N° …»; «Sin esto, «acreditada» sería la palabra de nadie: queda en la
   bitácora, no en la ficha.»).

   ![Formulario «Acreditar fecha de nacimiento» completo](../img/roles/administrador/12-acreditar-fecha-de-nacimiento.webp)

4. Toca **«Acreditar»**.

**El sistema confirma:** **«Fecha de nacimiento acreditada — Ya se puede recibir una solicitud
ARCOP de esta persona.»**

![Aviso «Fecha de nacimiento acreditada»](../img/roles/administrador/13-fecha-acreditada.webp)

**Si algo sale mal:** «Ese denunciante ya no está en el registro» — fue anonimizado por plazo entre
medio: no hay datos que entregar.

**La bandeja «Solicitudes ARCOP»** (grupo «Privacidad»):

> **Requisito de configuración:** la bandeja necesita que el servidor tenga configurados
> `PRIVACIDAD_SISTEMA` y `PRIVACIDAD_DISCO_EVIDENCIA`. Sin ellos la lista sale vacía y «Recibir
> una solicitud» falla con un error del servidor. Por eso el video (capítulo 20) no la muestra: lo
> que sigue sale del catálogo funcional. Si te pasa, pídele a quien mantiene el servidor que
> configure esas dos variables; no es un problema de permisos.

1. **Recibir** (lo hace normalmente el operador del mesón): «Recibir una solicitud» (pantalla
   «Recibir una solicitud ARCOP») → «Quién viene
   y por quién» (titular, **«RUN leído de la cédula»** — «El de la cédula que el solicitante tiene
   en la mano, no el que dicta.» —, quién ejerce el derecho y, si no es el titular, el documento de
   representación) y «Qué pide» («Derecho que ejerce» y «Detalle que dicta el ciudadano»). Queda
   **«Recibida»** con su plazo legal. Si falta la edad: «Falta acreditar la fecha de nacimiento del
   titular».
2. **Tomar:** filtra por **«Plazo legal»** («Vencidas», «Por vencer (5 días)», «Sin resolver») y
   toca **«Tomar»** → «Tomar la solicitud» («Solicitud en trámite.»).
3. **Resolver** con fundamento («Es literalmente lo que se le responde al titular.»): «Resolver»
   (acoger, acoger parcialmente o rechazar), «Rectificar» → «Aplicar la rectificación y acoger»,
   o «Suprimir» → «Aplicar la supresión y resolver».
4. Para acceso o portabilidad, **«Descargar el expediente»** (archivo JSON con los datos del
   titular).

**El sistema confirma:** «Solicitud acogida.» (o acogida parcialmente / rechazada), «Rectificación
aplicada y solicitud acogida. — El cambio quedó propagado al maestro de personas.», «Supresión
aplicada.», «Supresión aplicada solo en este sistema.» o «Supresión acogida parcialmente: no se
borró ningún dato.»

**Separación de funciones:** quien recibió la solicitud **no debería** resolverla; el diálogo lo
advierte. Aunque tengas todos los permisos, deja que la resuelva el supervisor si la recibiste tú.

**La bitácora de ARCOP:** acreditar la edad queda en la bitácora del sistema, como dice la propia
pantalla («queda en la bitácora, no en la ficha»). El módulo de privacidad lleva además la bitácora
de cada solicitud (registro, resolución y descarga del expediente), que es una de las razones por
las que necesita las dos variables de configuración de arriba.

---

### 2.12 La papelera de incidentes: borrar con motivo y restaurar

**Qué es:** a veces hay que sacar un incidente de circulación: un duplicado, un error de ingreso. **Solo tú, el
administrador, puedes hacerlo**; el supervisor, el operador y la jefatura **no tienen** el botón. El incidente
**no se destruye**: va a la **papelera**, deja de verse en la sala, el mapa y los reportes, y queda la
constancia de quién lo hizo y por qué. El borrado definitivo **no existe** en el panel.

**Pasos para borrar**

1. En **Incidentes**, abre el incidente (**Editar**) por su folio. Arriba a la derecha aparece el botón rojo **Borrar**.
2. En **«Mover el incidente a la papelera»** lee el aviso («Deja de verse en la sala, el mapa y los reportes.
   Queda la constancia de quién lo hizo y por qué; el administrador puede restaurarlo.»).
3. Escribe el **Motivo** (obligatorio, hasta 200 caracteres: «Por qué se borra (duplicado, error de
   ingreso…). Sin datos personales.»). **No escribas teléfonos, RUT ni correos**: el sistema lo rechaza con
   «Escribe sólo el motivo, sin teléfonos, RUT ni correos.», porque el motivo queda en una bitácora que lee la
   jefatura.
4. Toca **Mover a la papelera**.

![Diálogo «Mover el incidente a la papelera»: el aviso de que deja de verse en la sala, el mapa y los reportes, el campo «Motivo» escrito y el botón «Mover a la papelera»](../img/roles/administrador/20-papelera-motivo.webp)

**El sistema confirma:** «El incidente está en la papelera.» Desaparece de la lista normal.

**Pasos para ver y restaurar**

1. En **Incidentes**, abre el filtro **Papelera** (solo tú lo ves) y elige **«Sólo los borrados»** (o «Con
   los borrados»).
2. Abre el incidente y toca **Restaurar** (o el botón **Restaurar** de su fila).

![El listado de incidentes con el filtro «Papelera» en «Sólo los borrados»: queda solo el 2026-000124, que se restaura con el botón «Restaurar» de su fila](../img/roles/administrador/21-papelera-filtro.webp)

**El sistema confirma:** «El incidente volvió de la papelera.» Un incidente en la papelera no admite acciones
de despacho (no se confirma, asigna ni resuelve).

**Qué queda registrado:** en la **Auditoría** aparecen «movió el incidente a la papelera» (con quién, folio y
motivo) y «sacó el incidente de la papelera». Nunca figuran datos del reportante. La jefatura la ve así
(el motivo está en la columna «Cambios», que se activa con «Alternar columnas»):

![La Auditoría vista por la jefatura, en solo lectura, con la columna «Cambios» activada: arriba, «Movió el incidente a la papelera» con quién lo hizo, el folio y el motivo, sin datos del reportante](../img/roles/jefatura/25-auditoria-papelera.webp)

**Si algo sale mal:** si el botón **Borrar** no aparece, es porque no estás entrando con la cuenta de
administrador. Un enlace a un incidente borrado responde «no encontrado» a quien no sea administrador.

### 2.13 Adjuntar fotos que llegaron por otro canal

**Qué es:** si el vecino manda fotos del hecho por WhatsApp, correo o las entrega en persona, la central las
**adjunta al incidente** para que no se pierdan. Lo hace quien puede editar el incidente: tú, el operador y el
supervisor.

**Pasos**

1. Abre el incidente en el panel (**Editar**) y toca **Adjuntar fotos**.
2. En **«Adjuntar fotos recibidas por otro canal»** elige hasta **3 fotos JPG, PNG o WEBP de 8 MB cada una**
   («Se les quitan los datos de ubicación y del teléfono. Adjunta sólo lo que sirve para el hecho.»).
3. Escribe **Cómo llegó**: solo el canal («WhatsApp del vecino, correo, entregada en persona…»). **Sin
   teléfonos, RUT ni correos** («Escribe sólo el canal, sin teléfonos, RUT ni correos.»).
4. Toca **Adjuntar**.

![Diálogo «Adjuntar fotos recibidas por otro canal»: el campo de fotos con la foto elegida, «Cómo llegó» con «WhatsApp del vecino» y el botón Adjuntar](../img/roles/operador/29-adjuntar-fotos-panel.webp)

**El sistema confirma:** «Se adjuntó 1 foto.» o «Se adjuntaron N fotos.» En la ficha del incidente, la sección
**«Fotos adjuntas»** lista cada una con su miniatura, el origen, **cómo llegó**, **quién la subió** y cuándo; en la
sala aparece como **«Recibida por otro canal»**. Cada foto queda con una huella que prueba que no se alteró
(**cadena de custodia**) y cada apertura queda en la auditoría.

![Aviso «Se adjuntó 1 foto.» y, en la ficha del incidente, la sección «Fotos adjuntas» con la miniatura, su origen, cómo llegó y quién la subió](../img/roles/operador/30-fotos-adjuntadas.webp)

**Si algo sale mal:** una foto dañada, que no es imagen o es demasiado grande se rechaza con un mensaje y **no
se adjunta ninguna** hasta corregirlo.

### 2.14 Los teléfonos de patrulla y el catálogo de actualizaciones

**Qué es:** la app de terreno se instala y se actualiza **sin tienda**: la Municipalidad publica el archivo
firmado y un **catálogo** lo reparte a los teléfonos inscritos. Tú no lo operas desde este panel, pero te toca
cuando:

- **Se prepara un teléfono nuevo:** quien lo instala sigue la guía
  [Puesta en marcha de un teléfono de patrulla](puesta-en-marcha-telefono.md) (descargar el APK, permiso
  «instalar apps desconocidas», **inscribir el teléfono** con el código que emite el **administrador del
  catálogo**, ubicación «todo el tiempo» y batería «sin restricciones»).
- **Un patrullero reporta un problema:** su guía es
  [Tu teléfono de patrulla](telefono-del-patrullero.md) («Sin GPS», «No hay conexión con el catálogo»).
- **Se pierde un teléfono:** revoca el acceso de terreno (sección 2.8) **y** pide al administrador del
  catálogo que lo **dé de baja** de allí (son dos pasos distintos: el primero corta la sesión; el segundo, las
  actualizaciones).

**Cosas que conviene saber:** el catálogo guarda solo la versión de la app, la de Android y la última consulta
(en un teléfono personal, tampoco el modelo); nunca la ubicación, el número ni las apps instaladas. Una
versión nueva entra primero a un grupo piloto y otra persona la promueve; los teléfonos la instalan **fuera de
turno**.

### 2.15 Encender o apagar la grabación de voz en terreno

**Qué es:** la página **Sistema → «Interruptores del sistema»** te deja encender o apagar la grabación de voz de
la app de terreno (botones «Grabar intervención» y «Dictar»). **Solo el rol administrador la ve**: el supervisor y el
operador no la tienen en el menú y, si escriben la dirección, reciben «403».

**Antes de encender:** grabar voz en terreno es tratamiento de datos personales (Ley 21.719). Hace falta la
autorización de Asesoría Jurídica y el acto administrativo que declara finalidad, base de licitud y plazo de
conservación (ver `docs/superpowers/analisis/2026-09-21-marco-legal-grabacion-audio.md` y las puertas de
`docs/DESPLIEGUE.md`). El propio cuadro de confirmación lo recuerda: «Grabar voz en terreno es tratamiento de datos
personales (Ley 21.719). Confirma que cuentas con la autorización de Asesoría Jurídica.»

**Para encender:**

1. Entra a **Sistema → «Interruptores del sistema»**.
2. En la tarjeta «Grabación de voz en terreno (Dictar)» toca **«Encender»**.
3. Lee el aviso del cuadro.
4. Escribe el **motivo** (de 10 a 200 caracteres, sin correos electrónicos).
5. Marca la casilla que confirma la autorización de Asesoría Jurídica y confirma.

**Qué pasa después:** no hace falta reinstalar la app. Los teléfonos con turno abierto se actualizan al instante si
el aviso en vivo está funcionando; si no, en la siguiente lectura del turno, que sin aviso en vivo ocurre cada 30
segundos (con el aviso en vivo conectado, la lectura de respaldo es cada 2 minutos).

**Para apagar:** toca **«Apagar»** en la misma tarjeta y escribe el motivo; no hay casilla. Los teléfonos dejan de
grabar, descartan los tramos que aún no se enviaron y el botón desaparece. **Lo ya enviado al servidor no se borra**:
sigue su propio plazo de conservación.

**Dónde queda el rastro:** la propia tarjeta muestra quién lo cambió por última vez, cuándo y por qué; el detalle
completo está en **Auditoría** (registro `interruptores`). Si lo cambió alguien por la consola del servidor, la
tarjeta dice «Consola del servidor».

**¿Por qué no veo otros interruptores?** Desde el panel solo se administran los de la lista autorizada; hoy es uno. El
resto se sigue manejando con `php artisan feature` por VPN.

## 3. Lo que el sistema hace solo y te afecta

| Qué hace | Cuándo | Qué ves tú |
|---|---|---|
| **Respalda la base de datos** | Cada noche (01:00–01:30) y vigilancia a las 08:30. | Se refleja en «Salud del sistema». |
| **Escala los avisos sin atender** | Cada 2 minutos; segundo escalón a supervisión, jefatura y administración. | Correos «Aviso sin atender · Folio …» y «Sigue sin atenderse · Folio …». Si no llegan a nadie, revisa «Correo». |
| **Avisa de un checklist incompleto** | Cuando una patrulla sale sin radio o chaleco. | Notificación con el turno y lo que falta. |
| **Borra y anonimiza por plazo (Ley 21.719)** | Cada noche (00:15 a 02:00). | Denunciantes anonimizados («Ese denunciante ya no está en el registro»), rastros GPS de 30 días, fotos y audios de 180 días. Varios plazos siguen **pendientes de ratificar por Asesoría Jurídica**. |
| **Cierra turnos olvidados** | Cada hora (más de 16 horas abiertos). | Turnos «Cerrado automáticamente». |
| **Limpia las fotos** | Al subir cada foto. | Fotos sin metadatos (GPS, modelo, hora). |

Si «Tareas programadas» está en rojo, **nada** de lo anterior corre: ni escalamiento ni borrados
por plazo.

---

## 4. Privacidad y buenas prácticas (Ley 21.719)

- **Tener todos los permisos no es una autorización.** No abras fichas con datos de vecinos, fotos
  originales ni audios si no hay un motivo de tu trabajo. Todo queda en la auditoría, también lo
  tuyo. «Respuestas de vecinos» aparece en tu menú, pero la lista te sale vacía a propósito: leer
  el comentario del vecino y moderarlo es de la jefatura.
- **Motivos sin datos de personas:** en revocaciones y retenciones describe el hecho («Teléfono
  extraviado durante el patrullaje»), sin correos, RUT ni nombres.
- **Contraseñas:** genera contraseñas seguras con la llave y entrégalas por un canal seguro, nunca
  por chat ni correo junto al usuario. No reutilices una.
- **Roles, no permisos sueltos:** si alguien necesita más acceso, se decide para el rol, con la
  Dirección.
- **Protocolos, plantillas y catálogos** se redactan sin saber a qué aviso concreto se aplicarán:
  nunca nombres ni direcciones.
- **ARCOP:** separa quien recibe de quien resuelve, compara el RUN de la cédula y registra el
  documento con que se acreditó la edad.
- **Las IP se guardan en clave** y la bitácora no se edita. No saques copias de la auditoría fuera
  del sistema salvo requerimiento formal.

---

## 5. Preguntas frecuentes

**Creé la cuenta y la persona dice que no le llegó nada.**
Revisa «Correo» en Salud del sistema. Sin correo configurado no sale la bienvenida ni el código de
ingreso.

**¿Cómo desactivo a un funcionario que se va?**
No existe «desactivar». Quítale el rol o bórrale la cuenta; si es patrullero, revoca antes su
acceso de terreno con las dos casillas.

**Cerré las sesiones de un teléfono robado. ¿Ya está?**
No. Con su contraseña podría volver a entrar. Quita también el rol Patrullero o rota la contraseña.

**«Marca al menos una de las dos casillas.»**
El diálogo necesita saber qué hacer: cerrar las sesiones, quitar el rol o ambas cosas.

**«No se puede quitar el rol al último administrador…»**
Asigna primero el rol administrador a otra cuenta.

**«El acceso de un administrador no se revoca desde aquí.»**
Una cuenta administradora no usa la app de terreno: si hay que cortarle el acceso, cambia su rol o
su contraseña.

**La bandeja «Solicitudes ARCOP» está vacía o «Recibir una solicitud» da error.**
Faltan `PRIVACIDAD_SISTEMA` y `PRIVACIDAD_DISCO_EVIDENCIA` en el servidor. Pídeselo a quien lo
mantiene.

**«Ese denunciante ya no está en el registro.»**
Se anonimizó por plazo. No quedan datos personales que acreditar ni entregar.

**La jefatura me pide cambiar la fecha del SOAP de un móvil.**
Hazlo en «Móviles» → «Editar» → «Kilometraje y vencimientos». Hoy su rol no puede (hallazgo).

**Abro «Respuestas de vecinos» y no hay nada.**
Es a propósito: esa bandeja es de la jefatura (y del supervisor, solo las «No se resolvió»). Al
administrador técnico la lista le sale vacía aunque tenga todos los permisos.

**¿Por qué el rol Administrador dice «Todos (acceso total)» y no una cantidad?**
Porque los tiene todos por regla general; no hace falta marcarlos.

**«Correo» sale en rojo con «Falta configurar el envío».**
Ningún correo sale, tampoco el escalamiento ni los códigos. Pásale el texto a quien mantiene el
servidor.

**¿Dónde veo quién pidió una foto original o quién exportó el CSV?**
En «Auditoría» (panel) o en «Eventos» (consola), filtrando.

---

## 6. Referencias

- **Curso en video para administración:** `demo/salida/final/curso-administrador.mp4` (6:09; se
  genera en local y se distribuye aparte, no está en el repositorio). Capítulos: 01 Preparación
  (cuentas, roles, catálogo, flota), 02 Ingreso, 19 Flota (vencimientos e inventario), 20
  Privacidad (acreditar la edad), 21 Control (revocación, auditoría, eventos y salud).
- **Guion completo del video:** [`../guion-tutorial.md`](../guion-tutorial.md).
- **Mapa funcional** (pantallas, estados y matriz de permisos):
  [`../funcional/mapa-funcional.md`](../funcional/mapa-funcional.md) · catálogo de tareas:
  [`../funcional/catalogo-tareas.md`](../funcional/catalogo-tareas.md) (ADM-01 a ADM-07, SUP-06,
  SUP-08, SUP-09, OPE-28, OPE-29).
- **Reemplaza a:** [`../MANUAL_USUARIO.md`](../MANUAL_USUARIO.md) (plantilla genérica heredada,
  con capturas `img/pantalla-*.png` que no corresponden a este sistema).
- **Teléfonos de patrulla:** [`puesta-en-marcha-telefono.md`](puesta-en-marcha-telefono.md) y
  [`telefono-del-patrullero.md`](telefono-del-patrullero.md).
- **Índice de manuales por rol:** [`README.md`](README.md).
