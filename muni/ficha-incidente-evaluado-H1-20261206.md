# Ficha de incidente evaluado H-1: respaldos y volcados de bases de datos sin cifrar en el servidor municipal

> **RESERVADO — para decisión de Asesoría Jurídica.** Esta ficha no notifica nada. Propone una recomendación técnica
> que Jurídica confirma o corrige y firma. No contiene datos de personas, credenciales ni contenido de los archivos.

## Resumen ejecutivo

El 6 de diciembre de 2026 el Departamento de Informática detectó en el servidor municipal de aplicaciones copias de
respaldo y volcados de bases de datos guardados **sin cifrar**. Ese mismo día, con autorización, se cifraron 62
archivos y se borraron de forma segura los originales y sus copias (107 rutas). Algunos contenían datos personales y,
en el caso del sistema de inclusión, **datos sensibles** (discapacidad y situación social).

Con los hechos reunidos, la recomendación técnica es: **no es una brecha notificable hoy**, pero sí un **incidente de
seguridad que se registra**, con medidas urgentes (sección 5; una decisión del responsable se aparta de la recomendación, ver 5.1). Las razones:

1. La Ley N° 21.719, que crea el deber de reportar vulneraciones (art. 14 sexies), **entra en vigencia el 15 de octubre
   de 2027** (Ley N° 21.855). Hoy rige la Ley N° 19.628, que no contiene ese deber.
2. Aun aplicando desde ya el criterio del art. 14 sexies como buena práctica, **no hay evidencia de acceso o
   comunicación no autorizados**: según los permisos verificados, los archivos solo eran legibles por la cuenta de
   servicio de su propio sistema, por el administrador del servidor y, en un caso, por el equipo municipal de copia de
   respaldo, todos autorizados.
3. Esa conclusión tiene **dos límites** que Jurídica debe ponderar: entre el 26 de octubre y el 7 de noviembre de 2026
   no hay registros de acceso al servidor, y el servidor no registraba lecturas de archivos. No se puede demostrar ni
   descartar que el administrador o un tercero con sus credenciales los haya leído.

Se pide a Jurídica: (a) confirmar o corregir la recomendación; (b) decidir si se informa a la ANCI de forma voluntaria;
(c) aprobar el registro del caso en la bitácora de incidentes.

## Control del documento

| Campo | Valor |
|---|---|
| Versión | 0.1 (borrador para decisión) |
| Fecha | 2026-12-06 |
| Elaborado por | Departamento de Informática (Encargado/a de Ciberseguridad) |
| Fuente de los hechos | Ficha de hechos H-1 del 6-dic-2026 y registro de cifrado (custodia del Departamento de Informática) |
| Decide y firma | Asesoría Jurídica |
| Clasificación | Reservado / confidencial |

## 1. Hechos

### 1.1 Qué se encontró

| Grupo | Sistema | Qué era | Archivos | Desde | Datos personales (según el esquema de la base; nada se abrió) |
|---|---|---|---|---|---|
| G1 | Registro de accesos | Volcados previos a actualizaciones | 2 | 22-nov-2026 | Titulares **seudonimizados** y referencias cifradas; nombre y correo de funcionarios; direcciones IP |
| G2 | Ferias | Volcados manuales previos a cambios | 5 | 9-nov-2026 | Nombre, correo y dirección de operadores; contacto de postulantes **enmascarado o en hash**; los datos de postulantes viven en otro servicio |
| G2 | Sitio web municipal | Volcado manual | 1 | 9-nov-2026 | Identificación (RUT o documento) y contacto de personas que solicitan préstamos; contacto institucional |
| G3 | Ferias | Respaldo de una limpieza de duplicados | 2 | 10-nov-2026 | No determinable sin abrir (probablemente registros de ferias) |
| G4 | Ferias | Respaldos automáticos comprimidos (base de datos y archivos de la aplicación) | 33 | 26-oct-2026 | Los de ferias; **probablemente también credenciales de la aplicación** |
| G4 | Inclusión (discapacidad) | Respaldos automáticos comprimidos | 9 (+ copias) | 30-ago-2026 | **Sensibles:** RUT, domicilio y coordenadas, sexo, fecha de nacimiento, tutores (posibles menores o personas dependientes), **tipo de discapacidad, credencial y certificado, pensión y programa social** |

Los respaldos de inclusión son pequeños (unos 13 KB cada uno), lo que sugiere poco volumen de registros; desde el 24 de
octubre de 2026 excluyen los documentos sensibles adjuntos. No se pudo comprobar el contenido porque ya no existen.

### 1.2 Quién podía leerlos (permisos verificados en el servidor)

- **G1, G2, G3 y G4 de ferias:** solo la cuenta de servicio del propio sistema y el administrador del servidor. Ninguna
  otra cuenta podía atravesar los directorios.
- **G4 de inclusión:** además, la **cuenta del equipo municipal de copia de respaldo**, que los trajo a su almacenamiento
  cifrado (ver 1.4).
- No había otras cuentas con privilegios de administrador.

### 1.3 Evidencia de acceso

| Periodo | Qué hay | Resultado |
|---|---|---|
| 26-oct al 7-nov-2026 (13 días) | **Sin registros** de acceso remoto (rotación semanal de 4 copias) | No se puede saber. Incluye un ingreso de la cuenta de despliegue el **6-nov-2026 a las 07:17**, sin origen registrado, que la Jefatura del Departamento de Informática **reconoció como propio** (un despliegue): acceso autorizado |
| 8-nov al 6-dic-2026 | Registros completos de acceso remoto | Solo ingresaron el administrador (desde la red privada y la VPN municipales) y la cuenta del equipo de copia, tres veces al día. **Ninguna cuenta ajena** |
| Todo el periodo | Auditoría del sistema activa, **sin reglas de lectura de archivos** | No hay registro de qué archivos leyó cada cuenta autorizada |

No se encontró ninguna copia de estos archivos fuera del servidor, salvo la del equipo de copia (1.4): no hay copias en
la nube ni subidas desde los procesos de integración.

### 1.4 Copia en el equipo municipal de respaldo

Los respaldos de inclusión de agosto a octubre se copiaron, probablemente desde al menos el 21-nov-2026, al equipo
municipal de copia de respaldo, que los guarda en un **almacenamiento cifrado** (con frase de paso) bajo custodia
municipal. **Siguen allí**: el borrado del 6-dic se hizo en el servidor, no en ese equipo.

### 1.5 Exposición que sigue abierta

- Los respaldos de **ferias se siguen generando sin cifrar cada noche** y una tarea temporal los cifra unos 30 minutos
  después, hasta configurar la clave de archivo (plazo interno: 20-dic-2026).
- Las copias de inclusión en el equipo de respaldo (1.4).
- Las credenciales de la aplicación de ferias que probablemente viajaban dentro de sus respaldos.

## 2. Marco normativo

| Norma | Qué dice para este caso | Estado |
|---|---|---|
| Ley N° 21.719 (datos personales) | Art. 14 sexies: reportar a la Agencia de Protección de Datos Personales, «sin dilaciones indebidas», las vulneraciones de seguridad que causen destrucción, filtración, pérdida, alteración o **acceso o comunicación no autorizados**, cuando exista **riesgo razonable** para los titulares; y comunicarlas a los titulares si son datos sensibles, de menores de catorce años o económico-financieros | Publicada el 13-dic-2024; **entra en vigencia el 15 de octubre de 2027** (artículo primero transitorio, modificado por la Ley N° 21.855, D.O. 23-nov-2026). Verificado en BCN el 6-dic-2026. **No exigible hoy** |
| Ley N° 19.628 (vida privada) | Deber del responsable de cuidar los datos con la debida diligencia [verificar cita del artículo] | **Vigente**. No establece deber de notificar brechas |
| Ley N° 21.663 (marco de ciberseguridad) | Reporte a la ANCI de los incidentes con efectos significativos: alerta temprana en 3 horas y actualización a las 72 horas | **Vigente**. Si este caso califica depende de los criterios del Decreto Supremo N° 295 de 2024 y la Instrucción General N° 1 de la ANCI [verificar criterios de efecto significativo] |

## 3. Evaluación

### 3.1 ¿Hubo una vulneración en el sentido del art. 14 sexies?

Hubo una **falla de una medida de seguridad**: copias con datos personales y sensibles guardadas sin cifrar. Pero el
art. 14 sexies exige además una consecuencia (destrucción, filtración, pérdida, alteración, o acceso o comunicación no
autorizados). Con la evidencia disponible:

- No hubo destrucción, pérdida ni alteración: los datos de producción no se afectaron.
- No hay evidencia de **filtración** ni de **comunicación** a terceros: no se encontraron copias fuera del servidor salvo
  la del equipo municipal, que es una copia autorizada bajo custodia municipal y en almacenamiento cifrado.
- No hay evidencia de **acceso no autorizado**: solo cuentas autorizadas podían leer los archivos, y desde el 8-nov solo
  ingresaron cuentas autorizadas.

### 3.2 Riesgo razonable para los titulares

**Bajo**, con las reservas de 3.3. La exposición fue interna, a cuentas con autorización para administrar esos mismos
sistemas y con acceso legítimo a las bases de datos de producción, que contienen los mismos datos. Un volcado sin
cifrar no amplió quién podía ver los datos; amplió el **daño posible si el servidor o esas cuentas hubieran sido
comprometidos**.

### 3.3 Reservas que pueden cambiar la evaluación

1. ~~El ingreso de la cuenta de despliegue del 6-nov-2026 a las 07:17.~~ **Cerrada el 6-dic-2026:** la Jefatura del
   Departamento de Informática lo reconoce como propio (un despliegue). Queda como acceso autorizado; la base es su
   declaración, porque el origen no quedó registrado.
2. **El periodo 26-oct al 7-nov-2026** no tiene registros: cualquier afirmación sobre él es una inferencia.
3. **Las credenciales de ferias** que viajaban en sus respaldos: si alguna se usó fuera de lo normal, el caso cambia.

## 4. Recomendación (para firma de Jurídica)

1. **No notificar** a titulares ni a autoridad de datos: el deber no es exigible hasta el 15 de octubre de 2027 y, aun
   aplicando su criterio, no se verifica acceso o comunicación no autorizados ni riesgo razonable.
2. **Registrar** el caso como incidente de seguridad, severidad **Media**, en la bitácora del Procedimiento de Gestión y
   Notificación de Incidentes de Ciberseguridad, con esta ficha como respaldo (en la Metodología de Gestión de Riesgos
   figura como R-16 y como hallazgo H-1).
3. **ANCI:** no corresponde reporte obligatorio salvo que los criterios del DS N° 295 califiquen el caso como de efecto
   significativo [verificar]; Jurídica decide si se informa de forma voluntaria.
4. **Reevaluar** si se cumple cualquiera de las reservas 2 o 3 de 3.3 (la 1 está cerrada).

## 5. Medidas que se recomiendan ya (técnicas, no dependen de la decisión jurídica)

| N° | Medida | Responsable (rol) | Plazo sugerido |
|---|---|---|---|
| 1 | Explicar el ingreso de la cuenta de despliegue del 6-nov-2026 | Jefatura del Departamento de Informática | **Cumplida** el 6-dic-2026 (despliegue propio) |
| 2 | Rotar **todas** las credenciales de la aplicación de ferias (base de datos, servicios de terceros y llave de la aplicación, con recifrado de los datos cifrados) | Departamento de Informática | Próximo despliegue de ferias (decidido por el responsable) |
| 3 | Copias de inclusión (agosto a octubre) en el equipo municipal de respaldo: **no se eliminan**; salen por la rotación de copias (ver 5.1) | Departamento de Informática | Según la rotación (unos 16 días) |
| 4 | Configurar la clave de archivo de los respaldos de ferias y retirar la tarea temporal | Departamento de Informática | Antes del 20-dic-2026 |
| 5 | Registros de acceso persistentes con retención de al menos 90 días y reglas de auditoría de lectura sobre los directorios de respaldo | Departamento de Informática | 30 días |
| 6 | Confirmar que ningún proceso deja volcados sin cifrar (ya en curso) | Departamento de Informática | 30 días |

### 5.1 Decisiones del responsable que se apartan de la recomendación técnica

| Fecha | Decisión | Recomendación técnica original | Riesgo que se acepta |
|---|---|---|---|
| 2026-12-06 | Las copias de inclusión del equipo municipal de respaldo no se eliminan a mano: salen solas cuando rotan las copias. Lo decidió la Jefatura del Departamento de Informática | Borrado seguro o cifrado, con registro, en 7 días | Datos sensibles (discapacidad, situación social, menores o dependientes) siguen guardados sin cifrar a nivel de archivo, dentro del almacenamiento cifrado del equipo, hasta que sale la última copia que los contiene. Como el servidor ya no tiene esos archivos, las copias nuevas no los traen. La rotación conserva unas 16 copias, así que deberían desaparecer en unos 16 días. **Conviene registrar en la bitácora la fecha en que se compruebe que ya no están** |

## Firma

| Rol | Decisión | Fecha | Firma |
|---|---|---|---|
| Asesoría Jurídica | ☐ Acoge la recomendación ☐ La modifica (indicar) | | |
| Encargado/a de Ciberseguridad | Elaboró | 2026-12-06 | |
