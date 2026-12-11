# Informe de seguridad informática — Octubre 2026

**Alcance:** sistemas de la Municipalidad de Graneros (cuerpo principal) y, en anexo separado, sistemas de KraftDo SpA / Hefesto.
**Fecha de corte:** 26 de octubre de 2026
**Elaborado por:** César Bugueño, con apoyo de herramientas de análisis automatizado
**Estado del documento:** 🟡 **TRABAJO EN CURSO.** La corrección está hecha en el código; el despliegue a los servidores sigue en proceso. Este informe se actualizará.

---

## 1. Resumen ejecutivo

En octubre de 2026 se publicaron varias vulnerabilidades graves a nivel mundial. La más importante fue **"PHP2Shell"** (21 de octubre). Afecta al lenguaje PHP, en el que están escritos casi todos nuestros sistemas, y permite que un atacante **tome control de un servidor web sin usuario ni contraseña**. Hubo ataques reales cuatro días antes de que se publicara el parche, y el CSIRT del Gobierno de Chile emitió una alerta crítica.

**Qué hicimos:**

- **El mismo día del aviso (21 de octubre) se corrigió el código de todos los sistemas** municipales y de KraftDo. Hay evidencia en GitHub, con fecha y hora.
- **La mayoría de los sistemas municipales en producción ya corre la versión corregida**, verificado directamente en el servidor el 26 de octubre.
- **Un sistema (Registro de Discapacidad, SIREDIC) seguía con la versión vulnerable en producción.** Su despliegue estaba detenido por un control de seguridad nuestro, que exige revisar los cambios a la base de datos antes de aplicarlos. Se aprobó y **se desplegó con éxito el 26 de octubre**, verificado en el servidor (sección 5). Hoy los seis sistemas PHP del servidor municipal corren la versión corregida.
- **No se detectaron indicios de explotación** en ninguno de nuestros servidores. Se revisaron los registros desde el 17 de octubre, la fecha del primer ataque conocido en el mundo.

**Por qué el impacto fue bajo:** nuestra infraestructura está diseñada en capas. Cada sistema vive aislado en su propio "compartimento", sin privilegios de administrador, detrás de un único punto de entrada y con controles automáticos que impiden desplegar cambios inseguros (sección 6).

**El costo:** atender esta emergencia, más el rescate del sistema de ferias heredado del programador anterior, **retrasó trabajo planificado**, en particular la liberación de mejoras de **Seguridad Graneros** (sección 7).

---

## 2. Qué pasó en el mundo en octubre (contexto público)

| Fecha | Qué ocurrió | Gravedad | ¿Nos afecta? | Fuente |
|---|---|---|---|---|
| 21-oct | **PHP2Shell** (CVE-2026-109618 y CVE-2026-109619): dos fallas en PHP que permiten ejecutar código en el servidor sin autenticarse. Afecta a FrankenPHP, el servidor que usamos. Explotación activa desde el 17-oct, según Amazon Threat Intelligence | **Crítica** (9.2 / 10) | **Sí.** Es la base de todos nuestros sistemas | CSIRT Chile AVC26-00740 · Laravel Forge · php.net |
| 23-oct | **Tercera falla de PHP2Shell** (CVE-2026-115560), todavía **sin parche**. Requiere una configuración específica de sesiones | Por definir | **Bajo riesgo.** Laravel no usa ese mecanismo y apagamos la opción involucrada (`upload_progress`) | CSIRT Chile AVC26-00740 (actualización) |
| 21-oct | **Node.js**: 10 vulnerabilidades de severidad alta. Las versiones 20.x y anteriores ya no reciben parche | Alta | **Parcial.** Node solo se usa para compilar las pantallas, no corre en los servidores municipales | CSIRT Chile AVC26-00743 |
| 1 al 6-oct | **Filament** (CVE-2026-104181): en el doble factor (MFA), un usuario con sesión iniciada podía reconfigurarlo sin reingresar su contraseña | Media (5.4) | **Sí**, en los paneles. Corregido el 6-oct | Mend / Vulert / Packagist |
| 15-oct | **symfony/yaml** (CVE-2026-109413): un archivo YAML malicioso puede botar el servidor (denegación de servicio) | Alta (8.7) | Bajo: nuestros sistemas no leen YAML enviado por usuarios. Corregido | Wiz / OpenCVE / Debian |
| 7 al 13-oct | **Ataques a la "cadena de suministro" de npm**: paquetes maliciosos (MALFEX, 40.767 descargas) y una falla en npm que permitía publicar versiones falsas de más de 1.500 paquetes | Alta | No se detectaron paquetes maliciosos en nuestros proyectos. Las versiones están fijadas y se auditan a diario | The Hacker News · Help Net Security |
| Todo el mes | **Livewire** (CVE-2025-54068): falla de 2025, usada en ataques reales; CISA la marcó como "explotada activamente" | Crítica (9.8) | **No.** Usamos Livewire 4, que no está afectado (la falla es de la versión 3 hasta la 3.6.3) | Tenable · CISA KEV |
| 16 y 23-oct | Campañas de fraude en Chile (troyano Mispadu; correos falsos a nombre de Carabineros) | — | Riesgo para los funcionarios (correo), no para los sistemas | CSIRT Chile ACF26-01223 y ACF26-01225 |

> **¿Qué es un CVE?** Un número de identificación único y público que se asigna a cada falla de seguridad conocida, para que todos hablen de lo mismo. La gravedad se mide de 0 a 10 (CVSS); sobre 9 es "crítica".

---

## 3. Cómo nos afectó: sistemas municipales

### 3.1 PHP2Shell: estado por sistema

"Código corregido" significa que la corrección está en la rama `main`, la versión oficial del código. "En producción" es lo que **realmente corre en el servidor**, verificado conectándose a él el 26-oct a las 12:29.

| Sistema | Código corregido | En producción (26-oct) | Estado |
|---|---|---|---|
| Página web municipal (web-graneros) | ✅ 21-oct (PR #101) | ✅ PHP 8.5.12, mitigación activa | **Protegido** |
| Atención al Vecino (SAV) | ✅ 21-oct (PR #112) | ✅ PHP 8.4.27, mitigación activa | **Protegido** |
| Seguridad Graneros | ✅ 21-oct (PR #197) | ✅ PHP 8.5.12, mitigación activa | **Protegido** |
| Dispositivos | ✅ | ✅ PHP 8.5.12, mitigación activa | **Protegido** |
| API de Ferias | ✅ 21-oct (PR #77) | ✅ PHP 8.5.12. ⚠️ Falta apagar `upload_progress` | Protegido contra las dos fallas con parche; queda una mitigación menor pendiente |
| **Registro de Discapacidad (SIREDIC)** | ✅ 21-oct (PR #86) | ✅ PHP 8.5.12, mitigación activa. **Desplegado el 26-oct**; antes corría PHP 8.5.9 | **Protegido desde el 26-oct** (sección 5) |
| Licencias, RRHH, Control de Acceso, Plataforma | ✅ 21 y 22-oct (PR #107, #64, #100, #73) | No están en este servidor o no corren PHP público. Verificación pendiente | En verificación |

### 3.2 Otros hallazgos de seguridad propios del mes

Además de las alertas mundiales, **nuestras propias auditorías** (escáner Strix, revisión manual y revisión con IA) encontraron problemas en nuestro código. Encontrarlos nosotros, antes que un atacante, es justamente el objetivo:

| Sistema | Problema (en simple) | Gravedad | Estado |
|---|---|---|---|
| Atención al Vecino | La memoria temporal de sesiones (Redis) no pedía contraseña. Solo era accesible desde dentro del servidor, no desde internet | Alta | ✅ **Corregido y desplegado el 26-oct.** El primer intento se revirtió solo porque la contraseña configurada era el texto «null». Se corrigió la configuración y ahora Redis exige contraseña (verificado en el servidor) |
| Registro de Discapacidad | Datos personales y notas clínicas quedaban en el historial de actividad | Alta (Ley 21.719) | Corregido en el código (PR #95). Va en el despliegue del 26-oct. La limpieza del historial antiguo requiere aprobación |
| Registro de Discapacidad | Un texto malicioso en el mapa podía ejecutar código en el navegador de un funcionario (XSS) | Alta | Corregido (PR #95). Va en el despliegue del 26-oct |
| Registro de Discapacidad | Contraseña escrita en un script de datos de prueba | Alta | Corregido (PR #95). Va en el despliegue del 26-oct |
| Ferias (fiscalización) | Contraseñas de la base de datos escritas en el archivo de configuración (CVSS 9.1) | **Crítica** | La configuración de producción ya usa variables. Falta cambiar esas contraseñas |
| Ferias (fiscalización) | Un usuario podía sobrescribir los datos de cualquier persona del padrón (IDOR) | Alta | Pendiente |
| Plataforma, Credenciales, librería de UI | Una supresión de datos que se podía revertir, XSS en el registro inicial, averiguar un nombre a partir del RUT en un formulario público y una fuga de datos entre organismos | Alta / Media | Pendiente |
| Redis (todos los sistemas) | Tres fallas nuevas de Redis sin parche del fabricante (CVE-2026-25243, 23479 y 23631) | Media | Mitigadas en el código (sin puerto expuesto, contraseña y comandos peligrosos bloqueados). Ramas listas en 5 sistemas; falta desplegar |
| Configuración (todos) | Si una variable de configuración quedaba vacía, se apagaban el doble factor y los límites de intentos | Media | **Corregido** en todo el ecosistema (1 al 9 de octubre) |
| Control de Acceso | El reporte de asistencia contaba como presentes también los accesos **denegados** | Alta | Corregido en el código; falta desplegar |
| Control de Acceso | Un token antiguo de los lectores no tenía restricción | Alta | Mitigado (queda registro de cada uso); se cerrará cuando todos los lectores migren |
| Licencias | Inyección en la cabecera "Host", que podía permitir robar cuentas al recuperar la contraseña | Alta | En corrección |
| RRHH | El borrado masivo en el panel se saltaba los candados de protección | Alta | En corrección |
| Página web municipal | Credenciales de base de datos y respaldo escritas en el código | Alta | ✅ **Corregido y desplegado el 26-oct** (PR #110, junto con otras 19 correcciones de seguridad). Para desplegar hubo que quitar antes un paquete obsoleto cuyo repositorio se había borrado y que impedía construir la versión nueva. Falta cambiar esas credenciales |
| SIGDOM (Dirección de Obras) | Varios: XSS, cuentas dadas de baja que no pierden su sesión, mapeo erróneo de datos del SII, inyección de fórmulas en Excel | Alta / Media | Diagnosticado y documentado; corrección pendiente |

### 3.3 Credenciales expuestas durante el trabajo (el punto más importante por cerrar)

Una **credencial** es una llave digital: una contraseña, una clave de acceso o un token. Durante el trabajo intensivo del mes, varias llaves de producción **quedaron visibles donde no debían**: en registros de herramientas, en el historial de cambios del código o pegadas en conversaciones de trabajo. **No hay evidencia de que alguien externo las haya usado.** Aun así, la práctica correcta es **cambiarlas todas**, porque no se puede probar que nadie las vio.

| Llave expuesta | Dónde quedó visible | Estado |
|---|---|---|
| Clave maestra que cifra todos los secretos de producción (age/SOPS) | Una sesión de trabajo | ✅ **Cambiada** (rotada), y verificado que los sistemas descifran con la clave nueva |
| Llaves de la base de datos, de la app y del correo (Microsoft Graph) de Atención al Vecino | Registro de una herramienta de análisis (~20-oct) | ⏳ Pendiente de cambiar |
| 26 valores secretos en el historial de código (web, Atención al Vecino, Discapacidad, Seguridad, Dispositivos) | Historial de git | ⏳ Rotación parcial pendiente (MariaDB, `APP_SECRETO` de web, `APP_KEY` de discapacidad) |
| Tokens de acceso a GitHub (lectura y escritura sobre los repositorios privados) | Archivos temporales del equipo de desarrollo | Limpiados; ⏳ falta regenerarlos |
| Token del DNS municipal (Cloudflare) | Una conversación de trabajo (23-oct) | ⏳ Pendiente de revocar |
| Clave de un servicio de IA (Anthropic) | Una conversación de trabajo (24-oct) | ⏳ **Urgente**, pendiente de revocar |
| Claves de la cuenta de servicio de Firebase (ferias) | Equipo de desarrollo | ⏳ Pendiente de borrar |
| Llave de almacenamiento R2 de un rescate anterior | Un cambio publicado | ⏳ Sin evidencia de rotación |

**Lección:** el volumen de trabajo en paralelo con herramientas automatizadas aumentó la cantidad de lugares por donde puede filtrarse una llave. Ya se reforzaron los escáneres de secretos (gitleaks y strix-guard bloquean subir código con llaves). La rotación misma requiere intervención manual.

### 3.4 Otros datos a cuidar

- **Archivo con datos personales de 460 personas** (CSV) en el repositorio de secretos sin exclusión explícita, y una copia suelta en el equipo de desarrollo. Hay que borrar la copia y excluir el archivo (Ley 21.719).
- **Sistema de ferias original (Firebase del ex programador):** guardaba contraseñas en claro y permitía a cualquier usuario con sesión leer y escribir todo. Por la Ley 21.719, **conviene evaluar con Jurídica si corresponde notificar** esa exposición.
- **Separación entre entidades (Municipalidad / empresa):** se detectaron dos cruces que hay que corregir:
  - Código del paquete municipal ARCOP quedó publicado unas 8 horas (17 y 18-oct) en dos repositorios de la cuenta personal. Ya son privados (verificado el 26-oct).
  - Unos scripts de la empresa usan el **servidor municipal** como paso para administrar la VPN de la empresa. ⏳ Hay que eliminar esa ruta.

  Además hay copias de repositorios municipales en la carpeta personal, que el vigilante clasifica mal.
- **SIGDOM (Dirección de Obras):** auditoría completa con varias fallas altas: XSS, sesiones que sobreviven al cierre de sesión o a la baja del usuario, CORS permisivo, sin CSP y debilidades en el doble factor. Todo está documentado y **aún no se corrige**.

---

## 4. Cronología de la respuesta

| Fecha | Hito |
|---|---|
| 6-oct | Se corrige la falla del doble factor de Filament en todos los paneles (PR en discapacidad #53, licencias #77, feria #50 y web #48) |
| 15 al 26-oct | Rescate del sistema de ferias heredado (sección 8) |
| 17-oct | Primeros ataques conocidos de PHP2Shell en el mundo (aún no públicos) |
| 21-oct, 12:47 | El CSIRT de Gobierno publica la alerta crítica de PHP |
| **21-oct, 20:02 a 23:37** | **Corrección de PHP2Shell aplicada al código de todos los sistemas municipales y de KraftDo**, con pruebas automáticas en verde |
| 22-oct | Límites de memoria en producción (refuerzo contra la primera falla) y liberación a `main` |
| 22 al 25-oct | Despliegue a los servidores, uno por uno, con respaldo y reversión automática |
| 24-oct | Barrido completo con el escáner Strix en todos los sistemas; se priorizan los hallazgos altos |
| 26-oct | Revisión de registros de producción, detección de SIREDIC sin desplegar y despliegue aprobado |

---

## 5. Revisión de registros de producción (26-oct)

Siguiendo la recomendación del CSIRT, se revisó el servidor municipal en busca de rastros de ataque **desde el 17 de octubre**. La revisión fue de solo lectura: no se cambió nada y no se extrajeron datos de vecinos.

| Qué se buscó | Por qué | Resultado |
|---|---|---|
| Errores de memoria y caídas del proceso PHP | El ataque provoca corrupción de memoria | **0** en 13 contenedores |
| Archivos nuevos `.php` o ejecutables en carpetas temporales, de almacenamiento y públicas | Un atacante exitoso suele dejar una "puerta trasera" | **0** |
| Procesos extraños (consola, descargas) dentro de los sistemas | Señal de control remoto | **0** (los únicos encontrados eran de la propia revisión) |
| Comandos de consola en los registros | Señal de ejecución remota | **0** |
| Envíos de archivos anómalos (más de 20 MB) a la puerta de entrada | Forma típica del ataque | **0** |
| Tráfico total desde el 17-oct | Contexto | 141.321 peticiones. 63.222 fueron rechazadas (en su mayoría robots que escanean internet buscando fallas) |

**Conclusión:** **no se detectaron indicios de explotación.** Por rigor no afirmamos que "no hubo intrusión", porque ninguna revisión de registros puede probar una ausencia. Lo que sí podemos decir es que no quedó ninguna de las huellas que deja este ataque.

**Caso SIREDIC:** el 25-oct llegaron 7 envíos de archivos que el sistema rechazó (no existía la dirección). PHP procesa ese tipo de envío antes de que la aplicación responda, así que estos intentos sí llegaron a la parte vulnerable. Aun así, no hay ninguna huella posterior: ni caídas, ni archivos, ni procesos.

**Resultado del despliegue de SIREDIC (26-oct, 13:11):** ✅ **exitoso.**

1. Se aprobaron los cambios a la base de datos: dos cambios que solo agregan (una tabla nueva y una columna nueva) y no modifican datos existentes.
2. El sistema automático hizo un respaldo de la base, aplicó esos cambios y desplegó la versión corregida, después de pasar pruebas, pruebas de navegador (E2E) y el escáner de vulnerabilidades.
3. Verificado en el servidor: los tres componentes PHP corren **PHP 8.5.12 con la mitigación activa** y el sitio responde con normalidad (HTTP 200).
4. Este despliegue incluye además las **3 correcciones altas propias** de Discapacidad: datos personales en el historial, XSS en el mapa y la contraseña en datos de prueba.
5. El interruptor que permite migrar se volvió a apagar al terminar.

**Ventana de exposición de SIREDIC:** del 21-oct (publicación de la falla) al 26-oct (despliegue), sin indicios de explotación.

Evidencia: `logs-php2shell-graneros-2026-10-26.txt`, generado por `revisar-logs-php2shell.sh` (en esta misma carpeta).

---

## 6. Por qué no nos afectó más: una infraestructura en capas

Una vulnerabilidad crítica es como una cerradura defectuosa que aparece en todo el mundo el mismo día. Lo que marca la diferencia es **qué otras barreras hay detrás de esa cerradura**. Las nuestras, todas verificadas en el servidor el 26-oct:

1. **Compartimentos estancos ("islas").** Cada sistema municipal corre en su propio entorno aislado, con su propio usuario y **sin permisos de administrador** (Docker *rootless*). Hay 11 islas. Si un atacante entrara a un sistema, quedaría encerrado en esa isla: no puede tomar control del servidor ni saltar a los demás sistemas.
2. **Una sola puerta de entrada.** Todo el tráfico de internet pasa por un único portero (Caddy) que conoce cada sistema. Las bases de datos y la memoria temporal **no están expuestas a internet**.
3. **Escudo externo.** Los sistemas públicos más sensibles (por ejemplo, SIREDIC) están además detrás de Cloudflare, que filtra tráfico malicioso antes de que llegue a nuestro servidor.
4. **Administración solo por VPN.** Al servidor solo se puede entrar desde la red privada municipal; no hay acceso de administración abierto a internet.
5. **Versiones fijadas y auditadas a diario.** Cada sistema declara exactamente qué versión de cada componente usa. Un vigilante automático revisa todos los días las vulnerabilidades nuevas, por separado para la Municipalidad y para KraftDo. Así se pudo corregir el mismo día.
6. **Despliegues con freno de mano.** Ningún cambio llega a producción si fallan las pruebas automáticas, el escáner de vulnerabilidades (Trivy) o el escáner de secretos. Antes de actualizar se hace un **respaldo cifrado de la base de datos**, y si el sistema nuevo no responde bien, **vuelve solo a la versión anterior**. Esto ocurrió en Atención al Vecino el 26-oct: el sistema volvió solo y el servicio no se cayó.
7. **Cambios a la base de datos solo con aprobación humana.** Ninguna migración se aplica sin revisión. Este control es el que detuvo el despliegue de SIREDIC. Es más lento, pero evita dañar datos sensibles.
8. **Defensa en profundidad dentro de la aplicación:** doble factor (MFA) obligatorio en los paneles, política de seguridad de contenido (CSP) en modo estricto, límites de memoria por sistema y cifrado de datos personales en reposo (Ley 21.719).

**Lo que hay que reconocer:** esta misma arquitectura (pruebas, aprobaciones, despliegue uno por uno) hace que **llevar una corrección a producción tome días y no minutos**. Es el precio de no romper sistemas que atienden a vecinos. SIREDIC es el ejemplo: el código estaba corregido el 21-oct, pero el despliegue esperó la revisión de sus cambios a la base de datos.

---

## 7. Impacto en el trabajo planificado

La emergencia PHP2Shell y sus derivados (despliegues, verificación y errores de arranque descubiertos en el camino) ocuparon gran parte de la semana del 21 al 26 de octubre. Eso **postergó**:

- **Seguridad Graneros:** su versión pendiente (release #177, y luego el intento del 22-oct, PR #202) **no se ha liberado**. Las correcciones de PHP2Shell sí se desplegaron, pero las mejoras funcionales y otras correcciones siguen esperando.
- **Liberaciones de Plataforma (PR #74) y Control de Acceso (PR #103)**, cerradas sin completarse el 22-oct.
- **Las correcciones de seguridad propias** (sección 3.2) de Discapacidad y Control de Acceso, que ya están listas y aprobadas pero esperan su turno de despliegue.

---

## 8. Rescate del sistema de Ferias heredado

El sistema "Gestión de Ferias – Venta de Puestos" (`venta-puestos.web.app`) fue construido por el programador anterior. **Él se llevó el código fuente y conserva el control del proyecto en la nube (Firebase)**, así que la Municipalidad no podía corregirlo ni mantenerlo. Se reconstruyó el sistema a partir de lo que se ve publicado (ingeniería inversa) y se auditó. Resultado: **18 problemas de seguridad heredados**, entre ellos:

| # | Problema heredado (en simple) | Gravedad |
|---|---|---|
| 8.1 | **Las contraseñas de los usuarios se guardaban sin cifrar**, legibles | **Crítica** |
| 8.2 | Al "eliminar" un usuario, este **podía seguir entrando** (solo se borraba su ficha) | **Crítica** |
| 8.3 | El código de autorización de operaciones **se podía calcular sin el autorizador** | **Crítica** |
| 8.4 | Las reglas de acceso a los datos eran desconocidas o permisivas: cualquier usuario con sesión podía leer y modificar todo | Alta |
| 8.6 | RUT y teléfono sin validación | Alta |
| 8.13 | Inyección de fórmulas al exportar a Excel/CSV | Media |
| 8.14 | Movimientos de dinero y borrados **sin rastro en el historial** | Media |
| 8.18 | Componentes con vulnerabilidades conocidas | Alta |

Lista completa: `docs/seguridad-heredada.md` del rescate.

**Qué se hizo:**

- Se construyó un **sistema nuevo y seguro** bajo control municipal: el formulario y el panel en `ferias.municipalidadgraneros.cl` y una API propia en el servidor municipal (isla `app-ferias`). Incluye inscripción con confirmación por correo, protección antibots (App Check), comprobante en PDF y aviso de puesto asignado. **Todo pasó pruebas automáticas, accesibilidad y escaneo de vulnerabilidades.**
- **Pendiente:**
  - Activar el modo estricto de la protección antibots.
  - Probar el recorrido completo con una inscripción real de prueba.
  - Revisión jurídica del aviso de privacidad.
  - Revocar credenciales que circularon durante el trabajo (un token de Cloudflare y claves de despliegue de Firebase).
  - **Acción municipal:** recuperar o dar de baja el proyecto Firebase original que controla el ex programador, y cambiar las contraseñas que quedaron expuestas en ese sistema.

---

## 9. Remediación pendiente (plan de acción)

| Prioridad | Acción | Sistema | Responsable | Estado |
|---|---|---|---|---|
| ✅ 1 | Desplegar la versión corregida (PHP2Shell) | SIREDIC | César | **Hecho el 26-oct**, verificado en el servidor |
| 🔴 2 | Recuperar o dar de baja el proyecto Firebase del ex programador y cambiar las contraseñas expuestas | Ferias (original) | Municipalidad / César | Pendiente |
| 🔴 3 | **Cambiar o revocar todas las credenciales expuestas** de la sección 3.3 (Anthropic, Cloudflare, GitHub, base de datos y correo de Atención al Vecino, valores en el historial de git, Firebase, R2) | Transversal | César | Pendiente; solo la clave maestra está rotada |
| 🔴 3b | Borrar la copia suelta del CSV con datos de 460 personas y excluirlo del repositorio | Secretos | César | Pendiente |
| 🔴 3d | Eliminar los scripts de la empresa que pasan por el servidor municipal | Infraestructura | César | Pendiente |
| 🟠 3c | Evaluar con Jurídica la notificación por la Ley 21.719 del sistema de ferias original | Ferias | Municipalidad | Pendiente |
| 🟠 4 | Desplegar las correcciones de seguridad propias | Control de Acceso; Redis con contraseña en página web, Discapacidad y Seguridad | César | **Desplegadas el 26-oct:** Discapacidad, Atención al Vecino, página web y Seguridad Graneros. Atención al Vecino, Dispositivos y la API de ferias ya exigen contraseña en Redis. Pendientes: Control de Acceso y Redis con contraseña en la web, Discapacidad y Seguridad, que requiere código y claves reales en SOPS (no el literal «null») |
| 🟠 5 | Limpiar los RUT antiguos del historial de actividad (SQL ya propuesto; requiere aprobación) | Discapacidad | César (aprueba) | Pendiente |
| 🟠 6 | Corregir las fallas altas de Licencias, RRHH, la página web y SIGDOM | Varios | Equipo | En corrección / pendiente |
| 🟡 7 | Apagar `upload_progress` en la API de Ferias (mitigación de la tercera falla de PHP2Shell) | Ferias | César | Próximo despliegue |
| 🟡 8 | Aplicar el parche de la tercera falla (CVE-2026-115560) cuando PHP lo publique | Todos | César | Vigilando |
| 🟡 9 | Retomar la liberación de Seguridad Graneros | Seguridad Graneros | César | Postergada por la emergencia |
| 🟡 10 | Activar App Check en modo estricto y completar la revisión jurídica | Ferias (nuevo) | César / Jurídico | Pendiente |

---

## Anexo A — KraftDo SpA / Hefesto (entidad separada)

> Sistemas de la empresa, independientes de la Municipalidad. No comparten servidores, cuentas ni datos.

- **PHP2Shell:** corregido en el código el 21 y 22-oct en hefesto-portal (PR #11), hefesto-scaffold (PR #15), recordatorios (PR #8), la plantilla de WordPress (PHP 8.3.36) y las apps de academia, gimnasio y fotografía (con pruebas automáticas de la mitigación). El inventario automático de runtimes informa 16 entornos en PHP 8.5.12.
- **Dependencias con vulnerabilidades sin corregir (al 26-oct):**
  - **Ordenia** usa Next.js 16.3.4, con vulnerabilidades críticas de ejecución remota (GHSA-673q-mjm6-r5xr, entre otras). **Prioridad alta.**
  - Livewire 4.4.7, Filament 5.7.6 y symfony/yaml en hefesto-scaffold, hefesto-portal y los paquetes hefesto-laravel-*.
  - Según los reportes automáticos del 24 al 26-oct, 18 de 20 repositorios tienen avisos pendientes, la mayoría en herramientas de compilación que no llegan a producción.

**Incidentes y hallazgos propios de KraftDo/Hefesto en octubre:**

| Fecha | Qué pasó | Gravedad | Estado |
|---|---|---|---|
| 16-oct | Secretos del servidor Contabo (contraseña de administración, clave VPN, claves de respaldo, token R2 y otros) quedaron en historiales locales de la herramienta de IA. No fueron públicos | **Crítica** | Rotación fase 1 (`dcac766`) y fase 2 (`40bda44`) hechas. ⏳ Fase 3: clave WireGuard del servidor, revocar el token R2 viejo y la key vieja de MiniMax, y cambiar credenciales en Coolify |
| 24-oct | API key de Anthropic en el historial de Codex | Alta | ⏳ **Pendiente de revocar** |
| 17-oct | 62 MVP publicados como repos públicos. Dos traían el paquete municipal ARCOP | Alta (cruza entidades) | Pasados a privados el 18-oct; **verificado privados el 26-oct** |
| 18 y 19-oct | Se cortó la VPN de Contabo. Quedaron en `main` scripts que rotan la llave de la VPN de la empresa **pasando por el servidor municipal** | Alta (cruza entidades) | ⏳ **Pendiente:** restaurar la VPN y eliminar la ruta por el servidor municipal |
| 19-oct | Paquete MFA: un token personal podía saltarse el segundo factor | Alta (solo código) | Corregido (`fcce3b7`) |
| 8-oct | 5 avisos de seguridad de Filament (XSS en carga de archivos, MFA por correo) en 10 repos | Media/Alta | Parcial: 4 PR mergeados, el resto pendiente |
| 19-oct | Auditoría: contraseñas por defecto en configuraciones, 3 instalaciones de Odoo con el puerto 8069 expuesto, RUT sin cifrar en un importador de Odoo | Media | Parcial: LibreDTE, POS y taller-odoo corregidos; el resto pendiente |
| 14 al 17-oct | Endurecimiento de la infraestructura antes de desplegar (n8n, POS, portal, Hermes) | Media | Corregido en el código. ⏳ Hermes: el agente corre sin pedir permisos y la firma HMAC no está conectada |
| 6 y 10-oct | Cadena de suministro de IA: 2 skills de terceros en cuarentena (una enviaba un `.env` a un servicio externo). Se descartó OmniRoute por un RCE (CVE-2026-88062) | Media | Contenido |
| 7-oct | Corte del DNS de kraftdo.cl al mover la zona de cuenta; el dominio no tiene SPF ni DMARC | Baja | `app` restaurada; ⏳ SPF, DMARC y bucket R2 pendientes |

**Prioridades KraftDo:**
1. Revocar la key de Anthropic, el token R2 viejo y la key vieja de MiniMax.
2. Terminar la fase 3 de WireGuard y quitar la ruta por el servidor municipal.
3. Actualizar Next.js en Ordenia.
4. Cerrar los Odoo con el puerto 8069 expuesto y las contraseñas por defecto en `recordatorios`.

---

## Anexo B — Calidad de los reportes automáticos

El vigilante automático de vulnerabilidades (CVE Watcher) es útil, pero se detectaron errores en sus informes que conviene conocer antes de citarlos:

- Algunos encabezados afirmaban "PHPStan validado" y "revisión de Copilot" que en realidad no se ejecutaron (plantilla fija en 48 archivos del 22 y 23-oct).
- Una versión anterior del vigilante **modificó repositorios** (estados `PATCHED_AND_VERIFIED` y `ROLLBACK_*` del 22-oct). Eso contradice la regla de que solo reporta. Desde el 24-oct funciona en modo solo lectura. **Pendiente:** revisar si borró trabajo sin guardar.
- Una copia antigua del repositorio municipal `paginaweb-graneros` aparece clasificada como "personal". Hay que reubicarla o eliminarla para no mezclar entidades.
- Muestra "CVE-N/A" y severidad "None" cuando la fuente no publica esos datos. Los CVE en sí (por ejemplo, CVE-2026-109413) son reales.

---

## Fuentes

**Alertas oficiales**
- CSIRT Gobierno de Chile, AVC26-00740 «PHP – Vulnerabilidad Crítica» (21-oct-2026, actualizada el 23-oct): https://csirt.gob.cl/alertas/avc26-00740/
- CSIRT Gobierno de Chile, AVC26-00743 «Node.js – Vulnerabilidad Crítica» (22-oct-2026): https://csirt.gob.cl/alertas/avc26-00743/
- CSIRT Gobierno de Chile, listado de alertas (Fortinet AVC26-00741, GitLab AVC26-00744, Cisco AVC26-00746, Oracle Java AVC26-00745, campañas ACF26-01223 y ACF26-01225): https://csirt.gob.cl/alertas/
- PHP, archivo de anuncios 2026: https://www.php.net/archive/2026.php
- Laravel Forge, «PHP security advisory (CVE-2026-109618, CVE-2026-109619)»: https://laravel.com/forge/docs/knowledge-base/php-security-release-october-2026

**Prensa especializada**
- elhacker.NET, «Pesadilla ciberseguridad 21 oct: fallos en PHP y Node.js…»: https://blog.elhacker.net/2026/10/pesadilla-ciberseguridad-21-oct-fallos.html
- elhacker.NET, «Surge un tercer fallo de PHP2Shell que no recibirá un parche de emergencia»: https://blog.elhacker.net/2026/10/surge-un-tercer-fallo-de-php2shell-que.html
- RedesZone, «Dos vulnerabilidades críticas en PHP…»: https://www.redeszone.net/noticias/seguridad/dos-vulnerabilidades-criticas-php-peligro-web/
- The Hacker News, «Eight Malicious npm Packages Downloaded 40,767 Times…» (oct-2026): https://thehackernews.com/2026/10/eight-malicious-npm-packages-downloaded.html
- Help Net Security, «npm Trusted Publishing flaw exposed 1,500+ npm packages to takeover» (13-oct-2026): https://www.helpnetsecurity.com/2026/10/13/slugfest-npm-trusted-publishing-flaw/

**Bases de vulnerabilidades**
- CVE-2026-104181 (Filament MFA): https://vulert.com/vuln-db/CVE-2026-104181 · https://www.mend.io/vulnerability-database/CVE-2026-104181/
- CVE-2026-109413 (symfony/yaml): https://www.wiz.io/it-it/vulnerability-database/cve/cve-2026-109413 · https://security-tracker.debian.org/tracker/CVE-2026-109413
- CVE-2025-54068 (Livewire, catálogo KEV de CISA): https://www.tenable.com/cve/CVE-2025-54068

**Evidencia interna** (rutas en el equipo de desarrollo)
- Revisión de registros de producción: `~/Dev/reports/seguridad-octubre-2026/logs-php2shell-graneros-2026-10-26.txt`
- Handoff de despliegue: `~/Dev/HANDOFF-despliegue-seguridad-2026-10-25.md`
- Hallazgos altos por sistema: `~/Dev/reports/muni/*-seg-high.md`; runbook: `release-seg-high-runbook.md`
- SIGDOM: `~/Dev/reports/muni/sigdom-revision-logica-seguridad-2026-10-26.md`
- Ferias: `~/Dev/reports/muni/ferias-*.md` y `docs/seguridad-heredada.md` del rescate
- Pull requests en GitHub (organización `muni-graneros`), citados por número en las secciones 3 y 4

---

## Glosario

- **Vulnerabilidad:** un defecto en un programa que un atacante puede aprovechar.
- **Parche:** la corrección de ese defecto que publica el fabricante.
- **Mitigación:** una medida que bloquea el ataque mientras no se puede aplicar el parche.
- **Despliegue:** instalar la versión nueva de un sistema en el servidor real (producción).
- **Producción:** el sistema que usan de verdad los vecinos y funcionarios.
- **Ejecución remota de código (RCE):** que un atacante logre que el servidor obedezca sus instrucciones a distancia. Es lo más grave que puede pasar.
- **XSS:** inyectar código malicioso que se ejecuta en el navegador de otra persona.
- **Docker rootless / isla:** forma de correr cada sistema aislado y sin privilegios de administrador.
- **CSIRT:** el equipo de respuesta a incidentes de ciberseguridad del Gobierno de Chile.
- **Ley 21.719:** la ley chilena de protección de datos personales.
