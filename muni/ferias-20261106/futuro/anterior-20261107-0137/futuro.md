# Ferias de Graneros — Lo que viene

Documento para autoridades y funcionarios municipales · Municipalidad de Graneros · 7 de noviembre de 2026

Este documento explica, en lenguaje no técnico, qué tiene hoy el sistema de ferias, qué está en activación con el plan de pago por uso de Firebase (Blaze), qué se agregó en esta etapa, cómo llegará el pago en línea con Webpay y en qué orden conviene seguir. No contiene datos personales ni credenciales. Las fases no llevan fechas comprometidas.

## 1. Dónde estamos hoy

El sistema ya permite operar una feria de punta a punta desde el panel municipal:

- **Venta de puestos**: se registra la venta de cada puesto por sector y por día.
- **Matriz de precios final de tres columnas**: Residentes La Compañía, Residentes Graneros y Público General. Se carga como una versión, de modo que cada cambio queda registrado y se puede volver atrás.
- **Agenda de ferias**: cada feria tiene sus fechas, sectores y cupos.
- **Formularios sin feria, con campos dinámicos**: se pueden abrir formularios de inscripción que no dependen de una feria específica y vincularlos después a una.
- **Comunas, horario y cupo configurables**: la regla de qué comunas pueden inscribirse, en qué horario y con qué cupo no está fija: se configura.
- **Equivalencias de procedencia**: definen a qué columna de la matriz corresponde cada procedencia.
- Todo esto, junto con los puntos de la sección 3, ya está construido o en construcción.

<!--DIAGRAMA:hoy-->

## 2. Plan Blaze de Firebase: en activación

Blaze ya fue activado y sus funciones están en proceso de activación. Es el plan de **pago por uso** de Firebase: se paga solo lo que se consume por sobre las cuotas gratuitas que Google define, y es el requisito técnico para ejecutar código propio en los servidores (las llamadas «funciones»).

### Qué habilita

1. **Venta validada en el servidor (Cloud Functions).** La venta se comprueba en un lugar controlado (precio, cupo, permisos) antes de guardarse. Nadie puede saltarse una regla manipulando su navegador.
2. **Doble factor por SMS** (Identity Platform) para el personal con acceso al panel: además de la contraseña, un código enviado al teléfono. Solo se aceptan números chilenos (+56).
3. **Funciones para todo lo administrativo.** Según la decisión de arquitectura vigente (ADR-001), toda escritura administrativa nueva (ferias, sectores, plantillas, permisos, textos, formularios, exportaciones) pasa por una función que revisa quién es la persona, si su segundo factor está vigente y si tiene el permiso específico, valida los datos y deja registro de auditoría en el mismo acto.

### Costos a vigilar

- El cobro es variable: depende de las funciones ejecutadas, los datos leídos y escritos y los SMS enviados.
- **SMS a Chile**: según la página oficial de precios de Identity Platform, USD 0,03 por mensaje, y los primeros 10 SMS de cada día no se cobran. La cifra se obtuvo el 7 de noviembre de 2026 mediante búsqueda sobre esa página (no se pudo leer la tabla directamente); conviene reconfirmarla al contratar, porque cambia.
- Se recomienda configurar **alertas de presupuesto** en la consola de facturación de Google Cloud, con un monto mensual definido por la Municipalidad y avisos a varias personas responsables al alcanzar porcentajes de ese monto.
- Las alertas avisan, pero no cortan el servicio por sí solas. Conviene definir quién revisa el gasto cada mes.
- Las tarifas generales de Firebase están en firebase.google.com/pricing; este documento no fija otras cifras.

## 3. Lo nuevo de esta etapa

Todo lo siguiente ya está construido o en construcción:

| Mejora | Qué resuelve |
|---|---|
| **Formularios sin feria** | Inscripciones con campos dinámicos que se vinculan después a una feria. |
| **Comunas, horario y cupo configurables** | La regla de acceso a la inscripción se ajusta sin cambiar el sistema. |
| **Matriz de precios de 3 columnas** | Residentes La Compañía, Residentes Graneros y Público General, cargable como versión. |
| **Permisos granulares** | Cada administrador recibe solo los permisos que necesita. |
| **Equivalencias de procedencia** | Define a qué columna de la matriz corresponde cada procedencia. |
| **Plantillas de feria** | Crear una feria nueva copiando otra o una plantilla guardada. |
| **Catálogo de sectores** | Crear y ordenar sectores y puestos; no se puede reducir por debajo de un puesto ocupado. |
| **Reportes y exportación minimizada** | Por sector, día, procedencia y estado de pago; RUT parcial y contacto solo con permiso y motivo. |
| **Bitácora** | Quién hizo qué y cuándo, con exportación auditada. |
| **Textos y correos configurables** | Los mensajes del formulario y los correos se editan por feria, con versión. |

### Autocompletado de direcciones con Google Maps

Es una mejora opcional que **requiere facturación activa en Google Cloud**. Consideración de la **Ley 21.719**: la dirección es un dato personal y el texto que la persona escribe se envía a un tercero (Google). Antes de activarlo: definir la base de licitud, informarlo en el aviso de privacidad, enviar solo el texto de la dirección (nunca RUT, nombre ni teléfono), permitir escribirla a mano y revisar con Jurídica la transferencia a un proveedor extranjero.

## 4. Webpay (Transbank): lo que viene

La meta es que el feriante pueda **pagar su puesto en línea** con Webpay Plus y que el pago quede conciliado con la venta sin intervención manual. El código está integrado a la rama de desarrollo (develop) pero **inactivo hasta contar con las credenciales de Transbank y una URL pública**.

<!--DIAGRAMA:webpay-->

### Qué está construido

- **Creación de la transacción idempotente**: si el mismo pago se solicita dos veces, no se cobra dos veces.
- **Confirmación (commit) idempotente**: se puede reintentar sin duplicar efectos.
- **Consulta de estado** de cada pago directamente en Transbank.
- **Reembolsos totales o parciales**, también idempotentes.
- **Estados inciertos**: si Transbank no responde a tiempo, el pago queda como «desconocido» y el sistema **no repite la operación a ciegas**.
- **Conciliación posterior**: un proceso consulta el estado real y cierra los casos inciertos.
- **Auditoría sin secretos**: se registra qué pasó, nunca llaves ni tokens.
- Las pruebas unitarias del flujo pasan (17 pruebas). Las pruebas de rutas HTTP deben ejecutarse en el entorno de integración continua antes de liberar.

### Qué falta

1. **Credenciales** del ambiente de integración de Transbank, en el gestor de secretos (nunca en el código).
2. **URL pública** con HTTPS a la que Transbank devuelve al feriante.
3. **Pruebas con Transbank**: crear, confirmar, consultar y reembolsar; simular un corte de conexión y su reintento; verificar el abandono del pago.
4. Revisión de resultados y paso a producción **solo por configuración**.

### Por qué nunca se marca pagado desde el navegador

El navegador del feriante se puede manipular: alguien podría fingir que volvió de Webpay con el pago aprobado. Por eso el sistema **solo considera pagada una venta cuando el servidor consulta a Transbank y este lo confirma**. Lo que trae el navegador es una señal para consultar, nunca una prueba de pago.

## 5. Arquitectura a futuro

El negocio no habla directamente con la base de datos, sino con **contratos de datos estables**: el repositorio de ferias y el directorio de usuarios. Esto mantiene abierta la puerta a cambiar de base de datos en el futuro sin tocar las reglas del negocio y sin cortar el servicio. No se promete ni se planifica ningún proveedor en particular.

## 6. Cumplimiento

- **Ley 21.719 (protección de datos personales)**: minimización (RUT parcial en pantallas y exportaciones), base de licitud documentada para cada dato nuevo, sin datos personales en bitácoras ni registros técnicos, pseudonimización antes de usar servicios externos y trazabilidad de cada acción.
- **Decreto N.º 1/2015 SEGPRES**: los sitios del Estado cumplen accesibilidad W3C. Se aplica WCAG 2.2 nivel AA: contraste suficiente, uso completo con teclado, foco visible, errores explicados en texto y respeto a la preferencia de menos movimiento.
- **Seguridad**: segundo factor obligatorio para el personal, permisos específicos revisados en el servidor, comprobación de la aplicación (App Check), escritura denegada al navegador para los documentos que gestiona una función, secretos fuera del código y pagos confirmados solo por el servidor.

## 7. Línea de tiempo sugerida

Sin fechas comprometidas: cada fase empieza cuando la anterior se verificó.

<!--DIAGRAMA:fases-->

**Fase 1 — Activación de Blaze**
- Completar la venta validada en servidor, el doble factor por SMS (+56) y las funciones administrativas.
- Configurar alertas de presupuesto y designar quién revisa el gasto.

**Fase 2 — Administración completa**
- Terminar lo de esta etapa que sigue en construcción: formularios, reportes, bitácora, plantillas, textos y correos.
- Autocompletado con Google Maps, si hay facturación y visto bueno jurídico.

**Fase 3 — Pagos reales con Webpay**
- Cargar credenciales de integración, habilitar la URL pública y probar con Transbank.
- Paso a producción por configuración tras las pruebas.

## Fuentes internas

ADR-001 (backend con funciones); contexto de la API de ferias; checklist operativo de Webpay Sandbox; planes de la etapa. Precios: página oficial de Identity Platform (cloud.google.com/identity-platform/pricing) y firebase.google.com/pricing.
