# Ferias de Graneros — Lo que viene

Documento para autoridades y funcionarios municipales · Municipalidad de Graneros · actualizado el 9 de noviembre de 2026, 17:00

Este documento explica, en lenguaje no técnico, qué ya está en producción, qué se corrigió respecto de la versión del 7 de noviembre, qué está pendiente o por decidir y qué queda para el futuro (Webpay). No contiene datos personales ni credenciales. No hay fechas comprometidas: lo que no tiene fecha se indica como «sin fecha».

## 1. Ya en producción

<!--DIAGRAMA:hoy-->

**Inscripción del vecino**

- **Cita de pago automática**: al confirmar su correo, la persona recibe sola el día y el número de atención, en orden de confirmación y respetando el cupo de cada día.
- **Un RUT por feria, solo personas naturales**: una segunda inscripción queda como «duplicada»; el RUT de una empresa se rechaza.
- **Formulario más seguro**: el correo se escribe dos veces con sugerencia de corrección; hay que aceptar las bases y declarar ser mayor de 18 años; vecinos de Graneros y La Compañía ven un aviso de trámite presencial.
- **Una feria terminada** ya no recibe ni confirma inscripciones.

**Apertura y cierre**

- **Compuerta de apertura**: la feria debe estar «lista» y tener fecha de apertura y de cierre; el panel indica qué falta.
- **«Programar inscripciones»** reemplaza al interruptor; desde el navegador solo se puede cerrar.
- **El formulario funciona únicamente incrustado en el sitio municipal.**
- **Tope de inscripciones confirmadas** con lista de espera.

**Trabajo de los funcionarios**

- **Rechazar con correo**: la persona recibe el motivo.
- **Lista de inscritos de a 50**, con «Cita de pago» en el CSV y las respuestas del formulario en el detalle.
- **Restaurar una versión anterior de la tarifa**; renombrar un sector en cascada; copiar una feria conserva las equivalencias de procedencia; feriados de Chile en el generador de días de citas.
- **Topes de puestos**: tres consecutivos por inscrito y un máximo por rubro (en pantalla y reglas; ver sección 3 sobre el servidor).
- Matriz de tres columnas con versiones, permisos granulares con motivo, reportes y bitácora, plantillas y catálogo de sectores.

**Seguridad**

- **Doble factor exigido** a los operadores del panel (app autenticadora o SMS), con pantalla «Seguridad de la cuenta» y recuperación de contraseña.
- **Cada administrador ve solo a los usuarios de su municipio**; un único rótulo por rol.
- **Plan Blaze con funciones del servidor** para las escrituras administrativas, con permisos y registro de auditoría.

## 2. Qué cambió respecto del 7 de noviembre

| El 7 de noviembre decía | Hoy (9 de noviembre) |
|---|---|
| Doble factor «próximo» / apagado | Exigido a los operadores |
| Citas de pago no operativas | Asignación automática al confirmar |
| Formularios y citas sin la API | Operativos con la API |
| Fase 2 (venta en servidor) próxima | Funciones operativas desde el 9-nov (antes respondían 401 por un permiso de App Check); falta decidir su uso |
| Lista de «lo que viene» larga | Se movió a «Ya en producción» lo ya entregado |

## 3. Pendiente y por decidir

<!--DIAGRAMA:fases-->

1. **Venta validada en el servidor y reportes.** Las funciones (`registrarVenta` y reportes) quedaron operativas el 9 de noviembre, tras corregir el permiso de App Check (antes respondían 401). Falta **decidir si la feria de diciembre vende con esa validación** (precio, cupo y permisos antes de guardar). Sin fecha.
2. **Tope 1.100 inscripciones contra 1.000 cupos de pago.** A pedido de la Municipalidad, el tope de confirmadas es 1.100, pero las citas alcanzan para 1.000. Decisión abierta: agregar 100 cupos de pago o ajustar el tope.
3. **Pase firmado en la API.** Hoy solo se registra; el «solo en el sitio» es una barrera del navegador, no del servidor. Pendiente exigirlo.
4. **«Último aviso» y fusión de duplicados.** Hoy solo por comando del equipo técnico; pendiente automatizarlos. Sin fecha.
5. **Secretos de producción de ferias cifrados con sops**, como el resto de las islas: preparado y verificado; se activa en el próximo despliegue.
6. **Operación y seguridad** (del backlog del 8 de noviembre, sin reverificar hoy): alerta de presupuesto mensual y confirmar el costo de SMS; recuperación a un punto en el tiempo de la base; cantidades reales de puestos de algunos sectores; procedimiento de recuperación de cuenta con segundo factor perdido; contraseña más larga y duración máxima de sesión.
7. **Mejoras del panel, sin fecha**: pantalla «Textos y correos» por feria; configurar ferias normales desde el panel; copiar las citas al crear desde plantilla; bitácora completa en funciones; limpieza del formulario de origen tras vincular.
8. **Modo estricto por municipio y interruptor de usuarios en servidor**: siguen apagados, sin fecha.

### Costos a vigilar

- Blaze es de **pago por uso**. **SMS a Chile**: según la página de precios de Identity Platform, USD 0,03 por mensaje y los primeros 10 diarios no se cobran (cifra del 7-nov, a reconfirmar).
- Las alertas de presupuesto avisan pero no cortan el servicio: conviene designar quién revisa el gasto.

## 4. Futuro: Webpay (Transbank)

La meta es que el feriante **pague su puesto en línea** con Webpay Plus y que el pago quede conciliado con la venta. Existe un **sandbox en `feria-graneros`**, pero **sigue sin producción**.

<!--DIAGRAMA:webpay-->

**Qué falta**: credenciales de Transbank en el gestor de secretos, URL pública con HTTPS, pruebas completas (crear, confirmar, consultar, reembolsar, corte de conexión) y paso a producción solo por configuración.

**Regla firme**: nunca se marca pagado desde el navegador; el servidor consulta a Transbank y solo si este confirma, la venta pasa a pagada.

## 5. Decisión de plataforma y cumplimiento

**Supabase: evaluada y descartada el 7 de noviembre. Seguimos en Firebase Blaze.** Sin migración de base de datos.

El autocompletado de direcciones con Google Maps sigue siendo **opcional**: exige facturación, base de licitud, aviso de privacidad, enviar solo el texto de la dirección y visto bueno de Jurídica.

- **Ley 21.719**: minimización (RUT parcial), sin datos personales en registros técnicos, trazabilidad.
- **Decreto N.º 1/2015 SEGPRES**: accesibilidad WCAG 2.2 AA.
- **Seguridad**: permisos revisados en el servidor, App Check, secretos fuera del código y pagos confirmados solo por el servidor.

## 6. Qué sigue, sin fechas

**Ya**: inscripción con cita automática, apertura programada, doble factor. **Decidir**: 1.100 contra 1.000; venta en servidor. **Automatizar**: último aviso, duplicados, pase. **Futuro**: Webpay en producción.

## Fuentes internas

Novedades verificadas del 9-nov (API #44-#57, panel #40-#58), cronología de ferias, BACKLOG-FINAL del 8-nov, manual v3 (pendientes), ADR-001. Las horas de despliegue son aproximadas.
