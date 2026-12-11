# Pendientes y contradicciones: manual v3 (8-nov-2026)

Fuentes: componentes y `lib/` del panel de `origin/main` (`50211ba`, copia en `/tmp/claude-1000/video-final/app/src/`), `docs/MFA.md`, API de citas (rama `origin/feature/claude-citas-pago-20261108`), `despliegues-20261108.md`, `INFORME-CIERRE.md`, `despliegue-front/post-despliegue.md` y `vars-despues.txt`.

## A. Qué cambió respecto del borrador del 7-nov

1. **Capturas.** Las 29 marcas `[CAPTURA: …]` (más la mención del párrafo «Capturas») pasaron a figuras con leyenda; hay 40 figuras en total (lista en C). `grep -c "CAPTURA:" manual-v3.md` da 0.
2. **Etiquetas de estado**, ajustadas solo con evidencia escrita (informe de cierre, registros de despliegue del 8-nov):
   - Panel (matriz, pestañas, agenda, inscritos, permisos, reportes, bitácora, plantillas, sectores): «release de la integración» publicado el 7-8 nov (run 42428823317) y `main` re-publicado el 8-nov 12:30 UTC (run 42478609833). Pasan a **En producción desde el 8-nov**.
   - Lo que usa funciones del servidor (equivalencias al guardar, sectores, plantillas, reportes, búsqueda de bitácora): plan Blaze activo y 10 funciones publicadas (8-nov ~01:45-02:16 UTC); `PUBLIC_FUNCIONES_ACTIVAS=true`. Etiqueta **funciones del servidor activas**. Falta la prueba de App Check en un navegador real (queda declarada pendiente en los informes).
   - Textos y correos por feria: la API entrega 2 (7-nov) los trae; sin pantalla en el panel. Etiqueta **por comandos del equipo técnico**.
   - **Apagadas:** venta validada en el servidor (`PUBLIC_VENTAS_SERVIDOR=false`) y exigencia del segundo factor (`PUBLIC_EXIGIR_MFA_OPERADORES=false`).
   - **No operativas hoy:** pantalla «Formularios» y citas de pago. Ver C.1.
3. **Nueva sección 4.10 «Citas de pago»** (calendario y generador de días hábiles, cupo, horario y lugar, «Asignar citas», reasignar, columna «Cita de pago», correo y comprobante con la cita).
4. **6.2 reescrita** como «Segundo factor: app autenticadora o SMS». El texto del 7-nov era incorrecto para `main`: citaba «Se requiere un segundo factor para continuar.», «Factor SMS: teléfono», «Solicitar código» y «Validar código», que no existen. Los rótulos reales (`EnrolamientoMfa/Totp/Sms.jsx`, `DesafioMfa.jsx`, `mfa.js`) están copiados.
5. **Rótulos corregidos** al leer el código: 3.1 y 3.2 (Nuevo formulario, Datos opcionales, Comunas, Plazo, Cupo, acciones de la lista, ventana de vincular); 4.9 («Ver RUT completo» no es un botón: se abre el detalle con «Ver envíos», se elige un motivo y se pulsa «Mostrar RUT completo»); 5.1 («Incluir datos de contacto (nombre, teléfono y correo)»); 4.6 (aparece el recuadro «Mostrar las ferias ya desactivadas»).
6. **Tabla 7.2 (rol × acción):** se regeneró con la función del propio panel y se comparó celda por celda (`herramientas/verificar-tabla-permisos.mjs`): **no cambió ninguna celda** respecto del 7-nov (24 acciones). Cambió la referencia a «`origin/main` (8-nov-2026)». Se agregó una fila de referencia «Gestionar citas de pago», que **no es una acción de `permisos.js`**: el panel usa `editar_feria` (verificado en `GestionFerias.jsx` y `Inscritos.jsx`).
7. **Modal «Editar Feria» y matriz:** verificado en captura (figura 8): «Información General» ocupa todo el ancho y la matriz no queda recortada. El borrador no traía ninguna nota que lo contradijera.
8. **«(borrador)» se mantiene en el título.** Motivos: ninguna función nueva se probó con una cuenta real de funcionario (lo dicen los informes), quedan puntos «por confirmar» (C.2 a C.5) y las pantallas de citas, formularios y segundo factor se ilustran con respuestas simuladas.
9. Párrafo «Capturas» de «Cómo leer este manual» reescrito: explica las tres clases de figura y que los datos son ficticios. Glosario con «Segundo factor», «Cita de pago» y «App autenticadora (TOTP)»; «Blaze» actualizado.

## B. Cómo se hicieron las capturas (repetible)

`herramientas/capturar.sh` (usa `capturar.mjs`, `apisimulada.mjs`, `ilustraciones.mjs`, `lib.mjs`) contra el entorno ya levantado (front 8766, copia con MFA exigida 8767, emuladores 8761/8762/8764). Cada figura es independiente, con un reintento. `herramientas/construir-pdf.py` arma HTML y PDF (mismo método que v2). Para volver a generar todo: `./capturar.sh && python3 construir-pdf.py`; `NO_VENDER=1` evita la única escritura posible.

Qué se hizo en el navegador de captura, sin tocar la build ni el disco del front:
- **Modo «sanctum» forzado en memoria** (se reescribe en vuelo una línea del módulo `useAuth*.js`) y **API de ferias simulada** en `http://127.0.0.1:9` (la URL de la API de la build): citas de pago, formularios, historial de envíos del detalle. Sin esto, esas pantallas solo muestran el aviso de sesión de la API (la figura de Inscritos sin simular lo mostraba).
- **Función `reporteVentas` simulada**: en el entorno de pruebas responde 403 «No tienes permiso para ver los reportes de esta feria» a todas las ferias y roles (las ferias del seed no traen municipio y la función falla cerrado).
- **Auth simulada** para el segundo factor: el emulador devuelve 400 a `mfaEnrollment:start` (no implementa TOTP) y no hay cuentas con factor. Clave de demostración (`JBSW…`, ejemplo público); no se activó ningún factor.
- Escrituras reales en los emuladores: una cuenta ficticia temporal («cuenta.desactivada@ejemplo.invalid»), creada y borrada en la figura 6-1; y los inicios de sesión de cada captura (quedan en el historial). Ninguna venta, feria ni usuario del elenco se creó o desactivó. El comprobante se tomó de un puesto ya vendido por la otra sesión; si no existe, `capturar.mjs` vende un puesto ficticio (el 6).

## C. Contradicciones y dudas

1. **Citas de pago y «Formularios» no funcionan hoy en producción.** `vars-despues.txt`: `PUBLIC_API_AUTH_MODO=firebase`. En ese modo el cliente lanza `sanctum_requerido` antes de llamar a la API y las pantallas muestran «La gestión de formularios necesita la sesión de la API municipal. Pide a soporte que la active.» Pasar a `sanctum` **exige además segundo factor** a los operadores (el intercambio de token lo pide en el servidor), así que las citas dependen de inscribir a los 10 usuarios y de la fase 2. El informe de cierre da las citas por publicadas y pendientes de prueba con cuenta real, sin mencionar esta dependencia. **Decisión de César:** cuándo pasar a `sanctum`.
2. **App autenticadora (TOTP):** el panel la ofrece, pero que esté habilitada en Identity Platform «no consta» (el script del 8-nov se aplicó sin `--con-totp`). Hasta entonces, elegirla da «La app autenticadora aún no está habilitada en el sistema. Usa SMS o avisa a soporte.» El manual lo dice como «por confirmar».
3. **Mensajes de la API de citas** copiados de la rama `feature/claude-citas-pago-20261108` (el worktree de la API ya no existe; se leyó con `git show`). El informe de cierre dice que esa API está publicada (`f9240f0e`); no se verificó que el texto publicado sea idéntico.
4. **Por confirmar en 4.10:** (a) si el correo se reenvía al *cambiar* una cita a mano (el código revisado lo hace al asignar); (b) orden de reparto: el código ordena por `confirmadoEn` y luego `creadoEn` (el encargo decía «orden de inscripción»); (c) «Cambiar cita» no se pudo ejecutar en el entorno: las inscripciones del seed no tienen ids de 20 letras y números y el cliente las rechaza («El identificador de la feria o de la inscripción no es válido.»). Con datos reales sí funcionaría; la figura 25 muestra la sección sin pulsar el botón.
5. **Dato del entorno de pruebas:** el mapa de puestos de la Feria del Molino mostraba 0 vendidos en el sector Molino y 3-4 en total, aunque el seed prevé 12 ventas (3 con pago programado). Probablemente efecto de la otra sesión; el comprobante de la figura salió del puesto 4 que esa sesión vendió.
6. **Rótulo de rol inconsistente en la interfaz:** Tomás (superadmin) aparece como «Superadmin» en la lista de ferias, «Devs» en el Historial y «Administrador» en Gestión de Usuarios. No se tocó; conviene unificarlo.
7. **Permisos de administradores:** el simulacro del 8-nov (`ops/permisos-admins-dryrun.txt`) encontró 5 cuentas (3 superadmin, 1 vendedor, 1 alcalde) y ningún administrador; el manual lo afirma así. Verificar antes de crear administradores nuevos (deben nacer con permisos).
8. **Otros ya abiertos, sin cambio:** `exportar_contacto` no lo trae ningún rol fijo (se asigna a un admin por nombre; el superadmin no exporta contacto); el alias `configurar_ferias` sigue sin decidir; permisos de Inscritos y Formularios en la API no leídos; App Check en navegador real sin evidencia; sin duración absoluta de sesión en el panel; 83 pruebas de reglas en rojo de la rama de integración (condición de la fase 2, según el informe de cierre); fotos del elenco inexistentes.
9. **Alcance de «verificado el 7-nov»:** solo la pantalla del formulario público (no se envió ninguna inscripción); 2.2 y el cupo se apoyan en el informe de despliegue de la API.

## D. Figuras y su tipo (40)

Tipos: **R** = captura real del entorno de pruebas · **S** = captura con respuestas de la API simuladas (la pantalla es real) · **I** = ilustración esquemática (rotulada dentro de la imagen y en la leyenda).

| Archivo | Tipo | Nota |
|---|---|---|
| 2-1-formulario-escritorio | R | 1366×1180 para que quepa completo |
| 2-1-formulario-celular | R | 390×844 |
| 2-1-aviso-graneros | R | |
| 2-2-correo-confirmacion | **I** | el correo lo genera la API; texto de `ConfirmarInscripcion.php` |
| 3-1-lista-formularios | S | API de formularios simulada |
| 3-1-vincular-revisar | S | |
| 3-2-constructor-preguntas | S | |
| 4-1-modal-editar-feria-arriba | R | verificación del layout del modal |
| 4-1-editor-matriz | R | |
| 4-1-historial-versiones | R | |
| 4-2-cargar-matriz-confirmacion | R | no se guarda |
| 4-2-matriz-39-reglas | R | sin guardar |
| 4-3-equivalencias | R | |
| 4-4-sectores | R | no se pulsó «Guardar sectores» (podría escribir); el aviso de impacto solo está descrito |
| 4-5-correo-vista-previa | **I** | no hay pantalla en el panel; la vista previa la pide el equipo técnico a la API |
| 4-6-lista-ferias | R | |
| 4-7-agenda | R | |
| 4-8-crear-desde-plantilla | R | no se pulsó «Crear feria» |
| 4-9-inscritos | S | solo el panel «Citas de pago» está simulado |
| 4-9-inscritos-tabla | R | columna «Cita de pago» con «—» |
| 4-9-ver-rut-completo | S | historial de envíos simulado; lista de motivos desplegada para la captura |
| 4-10-citas-generador | S | |
| 4-10-citas-fechas | S | no se guardó |
| 4-10-citas-panel-asignar | S | |
| 4-10-citas-reasignar | S | sin pulsar «Cambiar cita» (C.4c) |
| 4-10-correo-cita | **I** | texto de `CitaDePagoAsignada.php` |
| 5-1-reporte | S | función `reporteVentas` simulada (C: 403 en el entorno) |
| 5-1-exportar | S | no se pulsó «Exportar» |
| 5-2-historial | R | filtro «Permisos cambiados», función real |
| 6-1-login | R | pantalla oscura |
| 6-1-cuenta-desactivada | R | cuenta ficticia temporal |
| 6-2-elegir-metodo | R | copia del panel con MFA exigida (8767) |
| 6-2-app-qr | S | clave y QR de demostración |
| 6-2-sms | R | |
| 6-2-desafio | S | respuesta de Auth simulada |
| 6-2-desafio-error | S | respuesta de Auth simulada |
| 6-3-mapa-precios | R | |
| 6-3-comprobante | R | |
| 7-1-ficha-nicolas | R | |
| 7-1-boton-deshabilitado | R | |

Resumen: **23 capturas reales, 14 capturas con API simulada, 3 ilustraciones** (todas las ilustraciones son correos: el panel no los genera y el entorno no levanta la API de ferias).

Se verificó cada PNG a ojo (sin errores rojos inesperados, sin datos que no sean ficticios; los RUT visibles empiezan con 99.).
