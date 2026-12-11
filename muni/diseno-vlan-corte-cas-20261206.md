# BORRADOR — DISEÑO, NO APLICADO

# Municipalidad de Graneros — Segmentación de red en 6 VLAN y regla de corte de la red plana hacia el servidor de CAS Chile

Fecha del borrador: 2026-12-06 · Estado: propuesta para revisión de la Municipalidad · Entidad: Municipalidad de Graneros

> **Alcance de este documento.** Es solo diseño. No se ha ejecutado ningún cambio ni ninguna conexión contra equipos de red, switches, firewall ni contra el servidor de CAS. Todo dato de la red actual que no figura en los documentos del repositorio local está marcado «[verificar en terreno]». Los rangos de direccionamiento son **ejemplos ficticios** y deben reemplazarse por el plan real del municipio. No contiene credenciales ni datos de personas.

## 0. Fuentes revisadas (solo lectura local)

- `~/Dev/proyectos/arquitectura_y_especificaci_n_compilador_cas_a_hefesto.md` y su prompt maestro: describen CAS Chile (12 ejecutables cliente VB6, capa SOAP `.asmx`, más de 4.000 procedimientos almacenados en 47 bases SQL Server) y registran que el servidor de producción es `192.168.1.43` (la única IP real de este documento) y que el equipo de desarrollo usa un clon de solo esquema, nunca producción.
- Mismos documentos: los clientes CAS usan la cuenta `sa` desde cada puesto, con la clave descifrada localmente desde el registro de Windows. Esto implica que **cualquier equipo que alcance el puerto del SQL es un candidato a sysadmin** y es la razón principal de este diseño.
- Fichas de la bóveda `02-Muni-Graneros` (`network_discovery`, `dispositivos-graneros`, `seguridad-graneros`): existe una herramienta piloto de descubrimiento de topologías L2/L3 (`network_discovery`) y sistemas municipales propios (CAD de seguridad, dispositivos). No contienen inventario de red ni VLAN. No se encontró ninguna mención a VLAN, segmentación ni al puerto 1433 de producción en los documentos revisados.
- `~/Dev/muni/manuales-seguridad-graneros`: es el manual de usuario del sistema de seguridad pública (roles operador, supervisor, etc.); no trata de red. No hay texto previo que este diseño contradiga.

## 1. Situación actual supuesta y riesgos

### 1.1 Lo que sí está documentado
- El servidor SQL de producción de CAS está en la LAN municipal en `192.168.1.43`.
- Los clientes CAS se conectan directo a SQL Server con una cuenta de máxima jerarquía (`sa`).
- El segmento `192.168.1.0/24` aparenta ser la LAN general [verificar en terreno: máscara real y si hay más de un /24].

### 1.2 Lo que se supone (todo [verificar en terreno])
- La red es **plana**: usuarios, impresoras, wifi, cámaras, servidores y equipos de red comparten el mismo dominio de broadcast y no hay filtrado interno. [verificar en terreno]
- El router/firewall de borde hace NAT hacia Internet y no filtra tráfico este-oeste. [verificar en terreno]
- Los switches son administrables y soportan 802.1Q; los puertos de acceso están en la VLAN 1 o equivalente. [verificar en terreno: marca, modelo, firmware, cuáles son no administrables]
- La wifi de invitados, si existe, comparte la red interna o llega a ella. [verificar en terreno]
- Hay equipos fuera de la sede central (dependencias remotas, cámaras) conectados por enlaces cuyo tratamiento no se conoce. [verificar en terreno]
- Quiénes acceden hoy al 1433 de CAS: se supone «todos los puestos con el cliente CAS instalado» y algún servidor de integración de pagos. [verificar en terreno: inventario real de orígenes]
- Existen aplicaciones de terceros o de CAS (otras municipalidades, reportes, respaldos) que consultan el SQL desde equipos no inventariados. [verificar en terreno]

### 1.3 Riesgos de la red plana
| # | Riesgo | Consecuencia |
|---|---|---|
| R1 | Cualquier equipo (incluido uno de público, impresora, cámara o notebook ajeno) alcanza el 1433 de CAS | Con la clave `sa` recuperable desde un puesto, compromiso total de datos financieros y de personas |
| R2 | Propagación lateral de malware o ransomware entre puestos y servidores | Detención de la operación financiera y de RRHH; cumplimiento en riesgo |
| R3 | Wifi de invitados o dispositivos IoT con credenciales débiles dentro de la red interna | Puerta de entrada de bajo costo |
| R4 | Sin separación de gestión, interfaces de switches y firewall alcanzables desde cualquier puesto | Toma de control de la red |
| R5 | Sin registro de flujos hacia CAS | No se puede reconstruir quién se conectó ni cuándo (agravado por el `sa` compartido) |
| R6 | Retiro abrupto de la conectividad plana | Corte de puestos legítimos no inventariados; por eso el corte se diseña por fases (sección 4) |

Los riesgos R1 y R5 no se resuelven solo con VLAN: el diseño de CAS (cuenta `sa` universal) sigue vigente. La segmentación reduce la exposición, no reemplaza el hardening ni la futura migración. Medidas complementarias recomendadas: rotar la cuenta de acceso al SQL cuando el proveedor lo permita, y registrar el acceso al puerto en el firewall. [verificar con el proveedor de CAS: si admite cuentas distintas de `sa` y qué puertos/instancias usa el servidor]

## 2. Seis segmentos propuestos

Direccionamiento **de ejemplo** con rango privado ficticio `10.20.X.0/24` (ejemplo, no corresponde a la red real; la IP real de CAS, `192.168.1.43`, se menciona solo para la regla de corte). Puerta de enlace sugerida `.1` de cada segmento (ejemplo).

| VLAN (ejemplo) | Nombre | Propósito | Quién vive ahí | Ejemplo de red |
|---|---|---|---|---|
| 10 | SRV-CRITICOS | Servidores cuya caída o fuga es grave: SQL de CAS, servidor de integración de pagos, servidores de archivos y respaldo | Servidor SQL de CAS (hoy `192.168.1.43`), servidor de integración de pagos, respaldos | 10.20.10.0/24 (ejemplo) |
| 20 | ADMIN-MUNI | Puestos de trabajo de funcionarios (administración, RRHH, adquisiciones, obras, etc.) | PC y notebooks municipales | 10.20.20.0/24 (ejemplo) |
| 21 | FINANZAS (subred de VLAN 20 o VLAN propia, ver nota) | Puestos autorizados de finanzas/tesorería con acceso a CAS | Un número acotado de puestos nominados por la Dirección de Finanzas | 10.20.21.0/24 (ejemplo) |
| 30 | PUBLICO | Atención de público y módulos de autoatención | Puestos de mesón, oficinas de partes, pantallas, tótems | 10.20.30.0/24 (ejemplo) |
| 40 | INVITADOS | Wifi de visitantes y concejo | Dispositivos personales ajenos | 10.20.40.0/24 (ejemplo) |
| 50 | IOT-CAMARAS | Cámaras, control de acceso, relojes, impresoras de red, telefonía IP y dispositivos del sistema de seguridad pública | Equipos embebidos | 10.20.50.0/24 (ejemplo) |
| 99 | GESTION | Administración de switches, access points, firewall, hipervisores | Interfaces de gestión; estación de administración dedicada | 10.20.99.0/24 (ejemplo) |

**Nota sobre el conteo.** Se piden 6 VLAN. La propuesta base son seis: **10 SRV-CRITICOS, 20 ADMIN-MUNI, 30 PUBLICO, 40 INVITADOS, 50 IOT-CAMARAS, 99 GESTION**. La fila «21 FINANZAS» es una **variante opcional** (subred o grupo de direcciones dentro de ADMIN-MUNI, aislado por regla de firewall o por VLAN propia) que se decide con el municipio; si se adopta como VLAN propia el total pasa a siete. Para mantener seis, los puestos de finanzas se identifican en ADMIN-MUNI con reservas DHCP/IP fija y se autorizan por dirección (ver 3.2). [verificar en terreno: cantidad de puestos CAS y si los puestos de finanzas pueden agruparse físicamente]

Criterios de diseño:
- Los puestos de público (VLAN 30) no llegan nunca a CAS ni a servidores críticos, salvo servicios web publicados de forma explícita.
- La gestión (VLAN 99) es alcanzable solo desde una estación de administración y, a futuro, por VPN con MFA.
- Las cámaras y el IoT no inician conexiones hacia ADMIN-MUNI; solo hacia su servidor de grabación/gestión. Si el sistema de seguridad pública (CAD) requiere ver cámaras o dispositivos, se publica un flujo explícito. [verificar en terreno: el origen exacto de esos flujos]
- Las sedes remotas se asignan al segmento que corresponda a su función; el enlace se trata como parte de esa VLAN o por túnel con reglas propias. [verificar en terreno]

## 3. Matriz de flujos permitidos (denegar por defecto)

Política base: **todo lo no listado está denegado** entre segmentos, con registro (log) de las denegaciones hacia SRV-CRITICOS y GESTION.

### 3.1 Matriz por segmento (origen en filas, destino en columnas)

| Origen \ Destino | SRV-CRITICOS (10) | ADMIN-MUNI (20) | PUBLICO (30) | INVITADOS (40) | IOT-CAMARAS (50) | GESTION (99) | Internet |
|---|---|---|---|---|---|---|---|
| **SRV-CRITICOS** | intra-VLAN según necesidad | Respuestas a conexiones iniciadas por 20 (estado) | Denegado | Denegado | Denegado | Denegado (salvo agente de monitoreo, ver 3.3) | Solo actualizaciones/respaldo a destinos listados |
| **ADMIN-MUNI** | Solo servicios publicados (ver 3.2) | Permitido entre pares solo si hay necesidad (impresión) | Denegado | Denegado | Solo impresión y servicios publicados | Denegado | Web filtrada |
| **PUBLICO** | Solo servicios web publicados (si existen) | Denegado | Denegado | Denegado | Solo impresora asignada | Denegado | Web filtrada |
| **INVITADOS** | Denegado | Denegado | Denegado | Aislamiento de clientes | Denegado | Denegado | Solo web (80/443, DNS) |
| **IOT-CAMARAS** | Solo hacia el servidor de grabación/gestión que corresponda | Denegado | Denegado | Denegado | intra-VLAN según necesidad | Denegado | Denegado (salvo actualizaciones del fabricante a destinos listados) |
| **GESTION** | Administración (SSH/RDP/HTTPS) | Denegado | Denegado | Denegado | Administración | intra-VLAN | Solo actualizaciones |

[verificar en terreno: servicios publicados reales: DNS, DHCP, directorio/AD si existe, antivirus, respaldo, correo, impresión, NTP.]

### 3.2 Regla central: acceso al SQL de CAS (192.168.1.43 → destino SRV-CRITICOS tras el corte)

Hay **un único flujo permitido hacia el SQL de CAS**, con estas condiciones:

| Origen | Destino | Puerto | Acción |
|---|---|---|---|
| Lista cerrada de puestos autorizados de Finanzas/Tesorería (por IP reservada o grupo de direcciones; nominados por la Dirección de Finanzas) | Servidor SQL de CAS | TCP 1433 | **Permitir** |
| Servidor de integración de pagos | Servidor SQL de CAS | TCP 1433 | **Permitir** |
| Cualquier otro origen (ADMIN-MUNI restante, PUBLICO, INVITADOS, IOT-CAMARAS, GESTION, Internet) | Servidor SQL de CAS | cualquiera | **Denegar y registrar** |

Condiciones adicionales:
- **Solo 1433/TCP.** Si CAS usa instancia nombrada, puerto dinámico, SQL Browser (UDP 1434) o DTC/MSSOAP, se documenta y se añade explícitamente lo estrictamente necesario; no se abre un rango. [verificar con el proveedor de CAS: puertos reales, instancias y la capa SOAP `.asmx` (¿está en el mismo servidor, otro puerto HTTP?)]
- Las listas de origen se mantienen como objetos/alias nombrados en el firewall (p. ej. «CAS_PUESTOS_FINANZAS»), con responsable y fecha de revisión; cada alta o baja se registra.
- El tráfico de respaldo del SQL hacia el servidor de respaldo y el monitoreo desde GESTION son flujos propios (3.3), no se mezclan con la regla de acceso de usuarios.
- Se habilita registro de conexiones aceptadas y denegadas hacia el 1433 durante al menos los primeros 30 días, para detectar orígenes legítimos no inventariados antes del endurecimiento final.
- Esta regla no sustituye la autenticación a nivel de CAS ni resuelve el uso de `sa`.

### 3.3 Otros flujos mínimos (todos [verificar en terreno])
- DNS/DHCP/NTP desde cada segmento hacia los servidores correspondientes.
- Monitoreo (ping/SNMP/agente) desde GESTION hacia equipos, con credenciales propias.
- Respaldo del servidor SQL hacia el servidor de respaldo (puertos del software de respaldo).
- Actualizaciones de Windows y del antivirus por proxy o por destinos listados.
- Salida a Internet: web filtrada para ADMIN-MUNI y PUBLICO; mínima para INVITADOS; denegada por defecto para SRV-CRITICOS e IOT.

## 4. Regla de corte de la red plana hacia CAS

**Objetivo:** pasar de «todos alcanzan al SQL de CAS» a «solo los orígenes autorizados alcanzan 1433», sin interrumpir la operación financiera.

### 4.1 Estrategia
Corte en **dos etapas** para minimizar el riesgo:
1. **Etapa A (observación, sin corte):** registrar en el firewall todo origen que hable con el servidor de CAS durante al menos 2 semanas hábiles que incluyan un cierre de mes y el pago de remuneraciones. Con eso se completa el inventario de orígenes. Esta etapa no cambia la conectividad.
2. **Etapa B (corte):** aplicar las reglas de la sección 3.2 en la ventana acordada. La reubicación física/lógica del servidor SQL a la VLAN 10 puede hacerse en la misma ventana o en una posterior; para bajar el riesgo se recomienda **primero el filtro por origen en la red actual y después el cambio de VLAN** (así el servidor mantiene su dirección durante el corte). [decidir con el municipio]

### 4.2 Secuencia de cambio (Etapa B)
1. **T-7 días:** confirmar con la Dirección de Finanzas la lista final de puestos y con el proveedor de CAS los puertos y servicios. Congelar cambios no relacionados.
2. **T-3 días:** respaldo completo verificado del servidor SQL y de la configuración del firewall y switches. Preparar las reglas en modo «registrar, no bloquear» y el procedimiento de reversa impreso.
3. **T-1 día:** comunicar a los usuarios de finanzas, tesorería y atención el horario y el contacto de soporte. Verificar que el responsable de finanzas puede validar pruebas.
4. **Inicio de ventana (T0):** confirmar que no hay proceso de cierre contable ni de remuneraciones en curso. Tomar captura del estado de conexiones activas al servidor.
5. **T0 + 15 min:** crear los objetos/alias y las reglas de permiso (puestos de finanzas y servidor de pagos → 1433). Aún sin la regla de denegación general.
6. **T0 + 30 min:** pruebas previas desde un puesto autorizado y desde el servidor de pagos (ver 4.5) con las reglas de permiso ya activas.
7. **T0 + 45 min:** activar la **denegación general** hacia el servidor de CAS (todo lo demás, con registro), por encima de la regla de «permitir todo» heredada, que se deja deshabilitada, no borrada.
8. **T0 + 60 min:** pruebas de humo completas (4.5). Verificar el registro de denegaciones: cualquier origen legítimo denegado se corrige con un alta puntual y registrada.
9. **Cierre:** si todo pasa, mantener vigilancia reforzada y el procedimiento de reversa disponible durante 5 días hábiles, y documentar la configuración final.

### 4.3 Ventana propuesta (la decide el municipio)
Criterios: fuera del horario de atención, sin cierre contable, sin pago de remuneraciones, sin vencimiento de obligaciones relevantes (por ejemplo, plazos de patentes u otros pagos masivos) y con personal clave localizable. [verificar en terreno: calendario contable y de remuneraciones del municipio]

| Alternativa | Fecha y horario propuestos | Comentario |
|---|---|---|
| **A** | Sábado 2026-12-12, 14:00 a 18:00 | Cercana en el tiempo; riesgo: puede coincidir con preparación de cierre anual o pagos de fin de año. [verificar calendario] |
| **B** | Sábado 2027-01-16, 14:00 a 18:00 | Evita el cierre de año y las fechas de pago de diciembre; permite cumplir la Etapa A completa antes del corte. |

**La elección de fecha y hora la decide la Municipalidad.** Recomendación técnica: la Etapa A (observación) debe estar completa antes del corte; con la fecha A esto exige iniciar la observación de inmediato y podría quedar corta, por lo que se inclina por la alternativa B salvo urgencia.

### 4.4 Plan de reversa
- **Tiempo máximo en el estado de corte sin pruebas satisfactorias: 30 minutos desde la activación de la denegación general (paso 7).** Si las pruebas de humo críticas no pasan en ese plazo, se revierte sin más análisis.
- **Reversa:** (1) deshabilitar la regla de denegación general; (2) habilitar de nuevo la regla heredada de «permitir todo»; (3) si se cambió la VLAN del servidor, restaurar el puerto del switch y la configuración anterior; (4) repetir las pruebas de humo mínimas (4.5, pruebas 1 a 3); (5) comunicar el resultado.
- Tiempo estimado de reversa: 15 minutos. Las configuraciones previas (firewall y switches) se exportan y guardan fuera de los equipos antes de la ventana.
- Criterio de reversa inmediata: caída de CAS para algún puesto de finanzas, error en el servidor de pagos, o cualquier incidente que impida pagos o recaudación.
- El análisis de la causa se hace después de la reversa, no durante la ventana.

### 4.5 Pruebas de humo posteriores
Ejecutadas por las personas responsables (por rol), con evidencia (captura o nota con hora):
1. Un puesto autorizado de tesorería abre CAS e ingresa al módulo financiero. [verificar: módulo a probar con la Dirección de Finanzas]
2. Una consulta de lectura y una operación de prueba acordada en CAS desde un puesto de finanzas.
3. El servidor de integración de pagos procesa una transacción de prueba o una conciliación de lectura acordada.
4. Un puesto de ADMIN-MUNI no autorizado **no** logra conectar al 1433 (prueba negativa); queda registrado como denegado.
5. Un equipo de PUBLICO e INVITADOS tampoco logra conectar (pruebas negativas).
6. El respaldo programado del servidor SQL se ejecuta o se valida su conectividad.
7. El monitoreo (GESTION) ve el servidor.
8. Revisión del registro de denegaciones: sin orígenes legítimos pendientes.

### 4.6 Responsables por rol (no por nombre)
| Rol | Responsabilidad |
|---|---|
| Autoridad que aprueba (Alcaldía/administración municipal) | Aprueba la ventana y el riesgo |
| Encargado de TI / informática municipal | Dirige el cambio; decide ejecutar o revertir |
| Administrador de red/firewall | Ejecuta las reglas y la reversa |
| Administrador del servidor SQL / soporte del proveedor de CAS | Confirma puertos, servicios y estado de CAS; valida el servidor |
| Responsable de la Dirección de Finanzas / Tesorería | Nomina los puestos; ejecuta y firma las pruebas funcionales |
| Responsable de la integración de pagos | Valida el servidor de pagos |
| Encargado de seguridad de la información / ciberseguridad | Revisa reglas, registros y el cumplimiento; custodia la evidencia |
| Mesa de ayuda | Atiende a usuarios durante y después de la ventana |

## 5. Alineación normativa (solo lo citado con seguridad)

- **Ley N° 21.663 (Ley Marco de Ciberseguridad):** establece obligaciones de gestión de riesgos y de reporte de incidentes para organismos del Estado y servicios esenciales, y crea la Agencia Nacional de Ciberseguridad (ANCI). La segmentación y el control de acceso a sistemas críticos son medidas coherentes con esas obligaciones. Si la Municipalidad queda calificada como entidad obligada y qué artículos y reglamentos le aplican: [verificar norma]. Plazos, calificación como operador de importancia vital y reporte de incidentes: [verificar norma].
- **Decreto N° 1/2015 SEGPRES:** se tiene como norma técnica sobre sistemas y sitios web de los órganos de la Administración del Estado (aplica a accesibilidad y sitios web, no a segmentación de red). No exige VLAN; se menciona solo para no confundir el alcance. Cualquier requisito de seguridad de red derivado de otras normas técnicas del Estado (por ejemplo, la norma sobre seguridad y confidencialidad de documentos electrónicos): [verificar norma].
- **Ley N° 21.719 (protección de datos personales):** CAS contiene datos personales (territoriales, RRHH, financieros). La segmentación y el registro de accesos apoyan los deberes de seguridad y trazabilidad. Artículos aplicables y fecha de entrada en vigencia plena: [verificar norma].

Este documento no es asesoría jurídica. La interpretación de aplicabilidad la confirma el encargado de ciberseguridad o la asesoría jurídica del municipio.

## 6. Lo que queda pendiente (todo antes de cualquier aplicación)

1. Inventario real de red: switches, firewall, enlaces, sedes remotas, puestos con CAS. [verificar en terreno]
2. Etapa A de observación de orígenes hacia el SQL de CAS.
3. Confirmación con el proveedor de CAS de puertos, instancias y capa SOAP.
4. Decisión del municipio: fecha de ventana (A o B), VLAN de finanzas opcional, orden del corte (filtro primero, cambio de VLAN después).
5. Plan de direccionamiento real que reemplace los rangos de ejemplo.
6. Revisión por el encargado de ciberseguridad y, si corresponde, por asesoría jurídica (sección 5).

*Fin del borrador. No aplicado.*
