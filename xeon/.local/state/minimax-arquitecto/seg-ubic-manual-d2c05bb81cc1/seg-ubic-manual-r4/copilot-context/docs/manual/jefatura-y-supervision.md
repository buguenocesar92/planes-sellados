> **Reemplazado por [`roles/jefatura.md`](roles/jefatura.md) y [`roles/supervisor.md`](roles/supervisor.md).** No uses este documento: se conserva solo como registro histórico (retirarlo es decisión pendiente). Tiene datos vencidos: el plazo y el protocolo de los tipos los configuran supervisor y administrador (no jefatura), y las plantillas de cierre ya están en la sala. El índice de los manuales vigentes está en [`roles/README.md`](roles/README.md).

# Qué cambió para jefatura y supervisión

Guía corta de las funcionalidades del panel que administra jefatura y que usan también
supervisión y, en algunos casos, operadores. En tuteo, paso a paso.

## 1. Gestión de flota: kilometraje, vencimientos y mantenciones

Cada móvil ahora lleva su kilometraje actual y los tres vencimientos que le importan a la
flota: **revisión técnica**, **permiso de circulación** y **SOAP**. Además hay un historial de
mantenciones y un aviso en el escritorio cuando algo está por vencer.

**Quién puede ver y editar qué:**

- **Administrador y jefatura:** ven y editan todo (el kilometraje, los tres vencimientos y el
  historial de mantenciones).
- **Supervisor:** sólo ve esta información, no puede editarla.
- **Operador:** no tiene acceso a esta parte de la ficha del vehículo ni al historial de
  mantenciones.

**Cómo se usa:**

1. Entra a **Vehículos** y abre la ficha del móvil que te interesa.
2. Verás la sección **«Kilometraje y vencimientos»**: kilometraje actual, vencimiento de
   revisión técnica, vencimiento de permiso de circulación y vencimiento de SOAP.
3. Para registrar una mantención nueva, ve al menú **Mantenciones** (dentro de «Seguridad
   Pública») y pulsa **Nuevo**.
4. Completa: **Móvil**, **Fecha**, **Tipo** (texto libre, por ejemplo «cambio de aceite»,
   «frenos», «neumáticos», «revisión general») y, si corresponde, el **Kilometraje** del móvil
   en ese momento. Puedes agregar una **Nota**.
5. Si el kilometraje que escribes es mayor al que el vehículo tenía registrado, el sistema
   actualiza solo el kilometraje actual del móvil. Si escribes uno menor, no lo toca.
6. En el escritorio (dashboard) vas a ver una tarjeta con dos números: **«Vencidos»**
   (revisión técnica, permiso de circulación o SOAP ya vencidos) y **«Vencen pronto»** (dentro
   de los próximos 30 días). Al pulsar cualquiera de las dos, vas directo al listado de
   mantenciones.

**Si algo falla:** si no ves la sección de kilometraje en la ficha del vehículo ni la tarjeta
del escritorio, es porque tu rol no tiene el permiso — hoy sólo administrador, jefatura y
supervisor (este último sólo para ver). Pide el acceso al administrador si te corresponde.

## 2. Plantillas de cierre por tipo de incidente

Un catálogo de textos de cierre sugeridos, uno por tipo de incidente (por ejemplo «Patrulla
concurrió, sin novedad en el lugar» o «Se orientó a las partes»), para no escribir la misma nota
desde cero cada vez que se repite el mismo caso.

**Quién administra el catálogo y quién lo usa:**

- **Jefatura** redacta y mantiene las plantillas (crear, editar, activar o desactivar).
- **Operador y supervisor** las usan al resolver un incidente **desde el panel**: no necesitan
  un permiso nuevo, ya lo tienen con `despachar_incidente`.

**Cómo se usa (jefatura, para mantener el catálogo):**

1. Ve al menú **«Plantillas de cierre»** (dentro de «Seguridad Pública»).
2. Pulsa **Nuevo**. Completa: **Tipo de incidente** (a qué tipo se ofrece), **Nombre** (lo que
   va a ver el operador en el selector, por ejemplo «Sin novedad en el lugar»), **Texto
   sugerido** (lo que se precarga en la nota de cierre) y el orden en que aparece en la lista.
3. El interruptor **«Activa»** decide si se ofrece o no: una plantilla inactiva no aparece en el
   selector del operador, pero no se borra — queda guardada por si la vuelves a activar.
4. **Nunca escribas nombres, RUT, direcciones ni ningún otro dato de una persona en el texto de
   la plantilla:** se redacta antes de que exista el incidente concreto, así que no puede tener
   datos de nadie en particular (Ley 21.719). Si el caso real necesita ese detalle, el operador
   lo agrega a mano al elegir la plantilla, editando la nota antes de guardar.

**Cómo se usa (operador o supervisor, al resolver un incidente desde el panel):**

1. Abre la acción **Resolver** del incidente en la tabla de incidentes.
2. Si el tipo de ese incidente tiene plantillas activas, vas a ver un selector
   **«Plantilla de cierre»** (con la opción **«Sin plantilla»** si prefieres escribir libre).
3. Al elegir una, el campo **«Nota»** se precarga con el texto sugerido. Puedes editarlo antes
   de guardar, igual que si lo hubieras escrito tú.
4. Sin plantillas para ese tipo, el selector no aparece y el flujo sigue igual que siempre.

**Importante:** esto sólo aplica al resolver desde **el panel**. La sala de operaciones
(`/consola/sala`) tiene su propio formulario de cierre y todavía no ofrece estas plantillas —
está anotado como paso siguiente.

**Si algo falla:** si no ves el selector al resolver, revisa que el tipo de ese incidente tenga
al menos una plantilla activa. Si crees que debería tener una y no aparece, avísale a jefatura
para que revise el catálogo.

## 3. SLA propio y protocolo por tipo de incidente

Hasta ahora todos los tipos de incidente medían su plazo de atención contra el mismo SLA
general de la central. Ahora cada tipo puede tener su propio plazo para las cuatro etapas, y
además un protocolo corto que le dice al operador qué hacer primero.

**Quién lo configura:**

- **Jefatura** entra a **Tipos de incidente**, abre el tipo que quiere ajustar y despliega la
  sección **«SLA propio y protocolo»**.
- Ahí puede fijar, en minutos, cuatro plazos: **SLA de pánico**, **SLA de denuncia sin
  confirmar**, **SLA sin atender** y **SLA de asignado sin acuse**.
- Cada uno es **opcional**: si lo dejas vacío, ese tipo sigue usando el plazo general de la
  central, igual que antes. No hace falta completar los cuatro.
- El campo **«Protocolo»** es un texto libre (hasta 2000 caracteres) con lo primero que el
  operador debe hacer ante ese tipo de incidente.
- **Igual que las plantillas de cierre: nunca escribas nombres, direcciones ni datos de una
  persona real en el protocolo** — se redacta para el tipo en general, no para un caso
  concreto.

**Dónde lo ve el operador:**

1. Al abrir la **ficha del incidente** en la sala (`/consola/sala`), si el tipo de ese
   incidente tiene protocolo cargado, aparece una sección **«Protocolo»** entre el relato y los
   antecedentes, con el texto tal como lo redactó jefatura.
2. Si el tipo no tiene protocolo, esa sección simplemente no aparece.
3. El vecino que consulta su aviso **nunca** ve el protocolo: es información sólo para quien
   despacha.
4. Los cuatro plazos del SLA se aplican solos: el operador no tiene que hacer nada — la alerta
   de «Por vencer» y «Vencido» de la sala (ver la sección 5 de
   `docs/manual/operadores-cambios-fase4.md`) ya usa el plazo propio del tipo cuando existe.

**Si algo falla:** si cambiaste el SLA de un tipo y no ves el efecto en la sala, revisa que
hayas guardado el formulario del tipo de incidente; los incidentes ya abiertos antes del cambio
recalculan su plazo con la nueva configuración la próxima vez que la sala se actualiza.

## ¿Dudas?

Para cualquier duda sobre permisos o sobre estas tres pantallas, contacta al administrador del
sistema.
