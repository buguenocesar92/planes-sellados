# Servicios gestionados de Hefesto: brecha frente a lo mejor del rubro

- **Fecha:** 2026-12-01 · **Entidad:** Hefesto · **Tipo:** investigación de solo lectura (web + la spec).
- **Spec contrastada:** `hefesto-scaffold-servicios-gestionados/docs/superpowers/specs/2026-11-30-servicios-gestionados-design.md`
  (leída entera, §1–§17). Donde §15–§17 corrigen a las secciones anteriores, usé §15–§17.
- **Comparados:** Cloudron, Elestio, PikaPods, YunoHost, Coolify (autoalojado y Cloud), Sandstorm, Railway, Render y
  el Marketplace de DigitalOcean.
- **Método y límites:** cada dato lleva una referencia `[Xn]` a la lista de fuentes del final. Las páginas se leyeron
  hoy con una herramienta que resume el contenido; no abrí ningún producto ni creé cuentas. Las referencias marcadas
  **(b)** salieron del resumen de un buscador y no de la lectura directa de la página: valen menos. «No encontrado»
  significa que no estaba en las páginas consultadas, no que el producto no lo tenga.
- **Advertencia de fondo:** se compara un **diseño en papel** contra **productos en operación**. Según §15 de la
  spec, hoy no existe el proveedor OIDC, ni el guard `cliente`, ni el cobro, ni el ejecutor, y `hefesto desplegar` no
  despliega. Todo lo que este informe llama «ventaja de Hefesto» es ventaja del diseño, no del servicio.

## 1. Tabla comparativa por eje

Columna «Hefesto» = lo que la spec dice, con su sección.

### 1.1 Alta: de elegir la aplicación a usarla

| Quién | Pasos y tiempo | Qué pide |
|---|---|---|
| **Hefesto (spec)** | Meta de 10 min en percentil 95, sin persona (§7.3, §10.3.1). Nivel «a pedido»: 5 días hábiles con persona (§4.0). Si no cabe: lista de espera (§7.6). Hoy nada se despliega solo (§15) | Correo verificado, plan Básico o superior, contrato de encargo aceptado. No pide host ni URL (§7.3) |
| Cloudron | Instalación desde la tienda; no encontré tiempo publicado [C1][C7] | Subdominio (opcional) y si usa ingreso único, que no se puede cambiar después [C1]. Antes hay que tener un servidor propio con Cloudron |
| Elestio | 6 pasos; «about 2 to 3 minutes» [E2] | Proveedor, región, tamaño de máquina, nivel de soporte y ventana de mantenimiento [E2] |
| PikaPods | 5 pasos; tiempo no publicado [P2] | Apodo, región (UE o EE. UU.) y recursos; cuenta sin tarjeta [P2] |
| YunoHost | «In just a few clicks» sobre un servidor que uno mismo instaló [Y1] | Servidor propio y dominio configurado [Y1][Y2] |
| Coolify | Plantilla Docker Compose desde «Create New Resource» [K1] | Servidor propio conectado por SSH, también en Cloud [K3] |
| Sandstorm | No encontrado en lo consultado | — |
| Railway | 3 pasos: «Deploy Now», variables si la plantilla las pide, «Deploy» [R2] | Variables de entorno de la plantilla [R2] |
| Render | Sin catálogo de aplicaciones de terceros en lo consultado; despliega código propio [N1] | — |
| DigitalOcean Marketplace | Imagen de Droplet preconfigurada; la puesta a punto la indica cada ficha [D1] | Una máquina de pago y seguir las instrucciones del proveedor de la imagen [D1] |

### 1.2 Ingreso único y usuarios entre aplicaciones

| Quién | Qué ofrece |
|---|---|
| **Hefesto (spec)** | OIDC del núcleo **por construir** (§3, §15). De 9 destacados: 4 con OIDC, 1 con enlace de sesión, 4 sin ingreso único (§7.4). Choque abierto con la plataforma unificada: esos 4 quedan `a_pedido` hasta que César decida (§16). Accesos por miembro en `svc_accesos`; la baja de un usuario debe borrarlo también dentro del producto, con test por servicio (§17.4) |
| Cloudron | Directorio central: «the same username and password across apps»; grupos para dar acceso por aplicación; cinco roles [C4]. Reconoce el límite: al quitar un usuario «apps may keep their own sessions» y hay que desactivarlo dentro de cada aplicación [C4]. Grupos, roles y directorio son del plan más alto [C5] |
| Elestio | No encontrado ingreso único entre aplicaciones. MFA para la cuenta de Elestio [E4]; credenciales de cada servicio por correo y en el panel [E2] |
| PikaPods | No encontrado. Cada aplicación maneja sus cuentas [P5 no lo cubre] |
| YunoHost | Portal con ingreso único (NGINX + SSOwat) y usuarios en LDAP [Y1]. La integración con SSO/LDAP es parte del nivel 9 de calidad de un paquete, o sea no todos la tienen [Y4] |
| Coolify | No encontrado para las aplicaciones desplegadas |
| Sandstorm | La plataforma autentica una vez y le dice a la aplicación quién es el usuario; las aplicaciones no manejan contraseñas. Compartir lo resuelve la plataforma [S1] |
| Railway / Render | Solo para el panel del proveedor. Render: OIDC desde Pro, SAML y SCIM desde Scale [N4] |
| DigitalOcean | No aplica: entrega una máquina [D1] |

### 1.3 Actualizaciones

| Quién | Automáticas, ventana, prueba, vuelta atrás |
|---|---|
| **Hefesto (spec)** | Vigilante diario que solo reporta; prueba en instancia sintética sin datos → respaldo previo → ventana martes 02:00–05:00 con aviso de 48 h → humo → vuelta atrás automática. Crítico ≤ 72 h; resto ≤ 14 días; salto mayor nunca sin prueba y nota (§7.7). Realidad: 7 de 9 kits atrás de upstream tras un mes sin proceso (§3) |
| Cloudron | Automáticas según política (desactivadas / solo aplicaciones / plataforma y aplicaciones), con días y horas elegibles. Respaldo antes de cada actualización: «no backup, no update». Vuelta atrás = restaurar ese respaldo, que se conserva 3 semanas [C3][C2]. Declara versiones «within days» y arreglos de seguridad «within 24h» [C7] |
| Elestio | Ventana elegida por el cliente al crear el servicio (UTC); solo versiones menores y de parche, «to avoid breaking changes» [E2]. Sistema operativo: menores cada domingo por omisión; mayores vía clon o, en el nivel 3, en sitio con hasta 1 h de corte [E6 (b)] |
| PikaPods | Automáticas. Rutinarias: probadas en staging, solo estables con ≥ 48 h publicadas, llegan en ~1 semana. Cambios incompatibles: aviso por correo con 1 semana. Seguridad: «typically within a few hours». Aviso de actualizaciones opcional por pod [P4]. Unas dos al mes, de segundos [P6] |
| YunoHost | Manuales desde el panel o la consola [Y3]. Respaldo de seguridad antes de actualizar una aplicación y restauración si falla, según el código y los ayudantes de empaquetado [Y6 (b)] |
| Coolify | El servicio guarda una copia de la plantilla al crearse; los cambios del catálogo no le llegan. Actualizar es editar la etiqueta de la imagen a mano; recomiendan probar los saltos mayores en un clon [K6 (b)]. Cloud solo actualiza Coolify, no lo desplegado [K2][K3] |
| Railway | Aviso cuando el autor de la plantilla publica una actualización; llega como rama y PR al repo del usuario. Las imágenes Docker no se revisan [R1][R2] |
| Render | Despliegue sin corte y verificación de salud antes de cambiar el tráfico; vuelta atrás manual a un despliegue anterior con un clic [N1][N2]. Es para código propio |
| DigitalOcean | Depende de quién mantiene la imagen: DigitalOcean, SharkLabs (experimental, puede no mantenerse) o el proveedor externo [D1]. Lo ya desplegado queda a cargo del usuario [D2 (b)] |

### 1.4 Respaldo y restauración

| Quién | Frecuencia, destino, cifrado, restauración por el usuario, clonar |
|---|---|
| **Hefesto (spec)** | Diario, cifrado, clave por cliente, a almacenamiento externo; **prueba de restauración semanal** (§7.7). Estado del catálogo exige respaldo < 26 h y restauración probada < 35 días (§16). Pérdida máxima 24 h; recuperación 4 h hábiles (§7.9). **No hay restauración pedida por el cliente ni clon.** Realidad: restic a R2 asumiendo el nivel gratuito de 10 GB, que Documentos rompe; la restauración semanal solo está en una rama (§15). Bóveda: respaldo con documentación contradictoria y nunca ensayado (§17.5) |
| Cloudron | Intervalo configurable; ~25 destinos (S3, B2, R2, Contabo, NFS, SSHFS…); cifrado AES-256 opcional con clave que Cloudron no guarda; restaurar, importar y **clonar** una aplicación desde el panel; verificación de integridad; correo si un respaldo falla [C2][C1] |
| Elestio | Estrategia 3-2-1 por omisión: dos copias remotas en centros de datos distintos y una local [E3]. Retención 7 / 14 / 30 días según nivel de soporte [E1]. «One-click restore» diario y fuera del sitio [E5]. Clon disponible para todos [E6 (b)] |
| PikaPods | Propio: diario de todo el servidor, solo para desastres; restaurar un pod es por correo, con costo, y la consistencia de la base «not guaranteed». Del usuario: restic a un bucket S3 suyo, nocturno, cifrado con clave que solo él tiene; la restauración es por consola y a mano («control-panel integration… planned») [P3] |
| YunoHost | Manual, a un `.tar` local o disco externo; restaurar desde el panel. La propia documentación pide probar la restauración [Y2] |
| Coolify | Solo volcados programados de bases (cron) a local, S3, SFTP, FTPS o WebDAV; no cubre volúmenes; cifrado no mencionado. Advierte que un respaldo exitoso no prueba que se pueda restaurar [K4]. Cloud no respalda lo del usuario [K3] |
| Railway | Por volumen: diario (6 días), semanal (27) y mensual (89); restaurar desde la pestaña Backups en segundos o minutos; solo dentro del mismo proyecto [R3] |
| Render | Postgres: recuperación a un punto en el tiempo (3 o 7 días) hacia una instancia nueva, lanzada por el usuario; exportaciones lógicas descargables [N3] |
| DigitalOcean | No encontrado para las imágenes del Marketplace; es responsabilidad del usuario [D1] |

### 1.5 Estado y transparencia

| Quién | Qué ve el cliente |
|---|---|
| **Hefesto (spec)** | Sondeo por instancia que alimenta la página de confianza (R6) y el informe mensual (R10): disponibilidad, último respaldo, última restauración probada (§4.3, §7.7). Catálogo público con estado calculado (§7.10). Avisos por correo y panel en cada cambio de estado (§7.5). `/metrics` y paneles de administración no se publican (§7.7). **La spec no define qué muestra la pantalla «estado» de una instancia** (S5, §11) ni uso de disco frente a la cuota. Realidad: Uptime Kuma es por servidor, no por instancia (§15) |
| Cloudron | Por aplicación: visor de registros (14 días), gráficos de CPU, memoria, disco y red, aviso si la aplicación se queda sin memoria [C1]; bitácora de eventos de correo [C9] |
| Elestio | Monitoreo 24/7 «with instant alerts»; acceso a registros; página de estado del proveedor [E5][E1] |
| PikaPods | Tarjeta del pod con estado, barra de disco y uso de CPU y memoria; «View Logs»; «Report Issue» [P8]. Publica ~99,95 % histórico y aclara que no es un SLA [P6]. Revisa periódicamente el DNS del dominio propio y avisa [P7] |
| YunoHost | No consultado (ver §6) |
| Coolify | Avisos por correo, Discord, Telegram, Slack, Pushover o webhook sobre despliegues, respaldos, contenedores y servidor [K7] |
| Railway | Registros filtrables, métricas por servicio, tableros, alertas por umbral (plan Pro) por correo, panel o webhook [R5] |
| Render | Historial de despliegues y eventos; retención de registros 7 / 14 / 30 días según plan [N1][N4] |
| DigitalOcean | No aplica a la aplicación |

### 1.6 Aislamiento y seguridad

| Quién | Unidad de aislamiento, dominio, certificados, correo de salida |
|---|---|
| **Hefesto (spec)** | Isla por cliente (usuario Linux + dockerd rootless + slice de memoria), un compose y una red por servicio, base propia por instancia (§7.2). Nodo compartido entre clientes. Subdominio opaco en un dominio aparte; **dominio propio diferido** (§7.3). Red de salida cerrada salvo lo necesario (§7.8). Correo: relevo SMTP propio con topes, **proveedor sin elegir** y rebotes sin definir (§7.8, §17.6). Hefesto retiene el administrador de sistema (§7.3, corregido por §17.1) |
| Cloudron | Contenedor por aplicación con sistema de archivos de solo lectura, AppArmor, sin root; un subdominio por aplicación; **los servicios de base se comparten** entre aplicaciones con credenciales separadas [C1][C6]. Certificados automáticos [C6]. Correo de las aplicaciones configurado solo, con DKIM, SPF y DMARC automáticos [C1][C9] |
| Elestio | Máquina virtual dedicada por servicio, con SSH de root [E5 (b en parte)][E1]. Cortafuegos por omisión, certificados automáticos, limitador por IP [E4]. DNS y SMTP incluidos [E1]. Insignias ISO 27001, SOC 2, HIPAA y GDPR sin detalle de auditoría [E8] |
| PikaPods | Contenedor aislado por aplicación con límites de CPU, memoria y disco [P1]. Un dominio propio por pod con certificado automático [P7]. **Sin correo de salida**: el cliente trae su proveedor; puerto 25 cerrado [P5]. Cortafuegos por IP [P8] |
| YunoHost | Sin contenedores: las aplicaciones comparten sistema, cada una con su usuario de pocos privilegios [Y1]. Certificados Let's Encrypt y pila de correo completa incluidos [Y1] |
| Coolify | Contenedores en el servidor del usuario; el endurecimiento y el cortafuegos son del usuario, también en Cloud [K3] |
| Sandstorm | Una caja de arena por «grain» (por documento), sin red por omisión, hostname aleatorio por sesión, seccomp; declara haber neutralizado más del 95 % de las vulnerabilidades publicadas de sus aplicaciones [S1] |
| Railway / Render | Contenedor por servicio del proveedor; Render ofrece entornos aislados de red desde Pro [N4] |
| DigitalOcean | Máquina virtual del cliente; todo lo demás es suyo [D1] |

### 1.7 Catálogo

| Quién | Tamaño, madurez declarada, aplicación abandonada |
|---|---|
| **Hefesto (spec)** | 9 destacados + 23 «catálogo» + 18 «a pedido» + 3 fuera (§4, §5). Estado **calculado** con cuatro compuertas y evidencia vigente (§4.0, §7.10). Lista cerrada de imágenes (§6.2). **No hay señal de salud del proyecto de origen ni política de abandono**: File Browser archivado se detectó a mano (§5.2) |
| Cloudron | Tienda oficial más «Community apps» aparte, con actualizaciones del autor [C1][C10]. No encontré el total ni etiquetas de madurez |
| Elestio | «400+» [E1][E2]. No encontré etiquetas de madurez |
| PikaPods | 132 en la lista [P9]. Criterios de admisión públicos: imagen oficial, desarrollo activo, licencia apta, que no compita con el alojamiento de pago del autor [P4]. Reparte hasta 20 % del ingreso con el autor [P1]. No dice qué pasa con una abandonada [P4] |
| YunoHost | «More than 500» [Y1]. **Nivel de calidad 0–10 calculado por CI cada viernes**: instalar, actualizar, respaldar y restaurar, linter; bajo nivel 5 no se muestra salvo que el usuario lo pida. Marca `package-not-maintained`; `graveyard.toml` para las muertas [Y4][Y5] |
| Coolify | ~320 plantillas [K5]. Insignia «Outdated» automática si la imagen principal no se actualiza en 2 meses [K1] |
| Sandstorm | Total no encontrado. Proyecto de voluntarios, movido a sandstorm.org en 2024 [S2][S4]; un rastreador externo lo describe «slowing down» [S5 (b)] |
| Railway | Plantillas de la comunidad; el autor cobra comisión y atiende dudas [R1]. Sin señal pública de madurez en lo consultado |
| DigitalOcean | «Hundreds»; tres clases según quién mantiene: DigitalOcean, SharkLabs (experimental) o el proveedor [D1] |

### 1.8 Salida

| Quién | Exportar y migrar |
|---|---|
| **Hefesto (spec)** | Exportación descargable **en la baja**, durante 30 días; luego retiro y borrado con constancia (§7.5, §7.7). En la práctica es volcado de base y archivos, no el formato del producto (§17.6). Premium puede recibir el paquete Docker firmado en su servidor (§6.2.8). **Sin exportación a pedido mientras está activo** |
| Cloudron | Respaldo a almacenamiento propio y migración del servidor entero a otro proveedor con el archivo de configuración [C2][C7]. Al cancelar la suscripción todo sigue corriendo, sin actualizaciones [C3] |
| Elestio | «No lock-in contracts, cancellation fees, or proprietary formats»; volcados y archivos por SSH; respaldos descargables antes de cancelar [E5][E1 (b)] |
| PikaPods | SFTP y acceso a la base por pod; respaldo propio en bucket del cliente; afirma que se puede ir a otro proveedor [P1][P3] |
| YunoHost / Coolify | Servidor propio: los datos nunca salieron del cliente [Y1][K3]. Coolify Cloud: al terminar la suscripción los contenedores siguen corriendo [K3] |
| Railway | Restauración solo dentro del mismo proyecto [R3]; «eject» del repo de la plantilla [R2] |
| Render | Exportación lógica de Postgres descargable [N3] |
| DigitalOcean | Máquina del cliente |

### 1.9 Modelo de precio (solo el modelo)

| Quién | Modelo |
|---|---|
| **Hefesto (spec)** | Por aplicación, tarifa plana mensual en pesos hasta un tope de usuarios o volumen, como complemento de un plan obligatorio; una boleta (§7.5, §9). Sin instancia gratis: demostración compartida (§9.3) |
| Cloudron | Suscripción por instalación, no por aplicación («We are not in the business of reselling apps»); el servidor lo paga aparte el cliente [C5] |
| Elestio | Por recurso: una máquina por servicio, por hora; el nivel de soporte se paga aparte y fija retención y tiempos de respuesta [E1] |
| PikaPods | Por recurso (CPU, memoria, disco) por hora con saldo prepagado; mínimo mensual por pod; pausar deja de cobrar CPU y memoria [P1][P6] |
| YunoHost | Gratis; proyecto de voluntarios sin garantías [Y1] |
| Coolify | Autoalojado gratis; Cloud por servidor conectado [K2] |
| Railway | Suscripción + uso por recurso [R4] |
| Render | Tarifa del espacio de trabajo + cómputo por servicio [N4] |
| DigitalOcean | La máquina; la imagen puede traer licencia del proveedor [D1] |

### 1.10 Soporte y documentación para el usuario final

| Quién | Qué ofrece |
|---|---|
| **Hefesto (spec)** | Guía de primer uso en español y las 10 dudas más probables por servicio (§10.3.11); manuales ya redactados para 4 servicios (§17). **Sin canal, alcance ni plazo de respuesta declarados** |
| Cloudron | Foro atendido por sus ingenieros, documentación, correo para temas privados, sesiones 1 a 1 pagadas aparte [C8] |
| Elestio | Tres niveles: respuesta en 3 días (incluido), 24 h hábiles, 4 h hábiles; SLA 99,5 % y 99,9 % en los niveles pagados [E1][E5] |
| PikaPods | «Report Issue» por pod; respuesta «within a few hours on working days». **Declara lo que no cubre**: cómo usar la aplicación, plugins, errores internos, migraciones; para eso deriva a la documentación oficial, un asistente de IA, foros o un freelance [P4] |
| YunoHost | Comunidad; soporte comercial de terceros [Y1] |
| Coolify | Comunidad en Discord; Cloud agrega correo limitado [K2][K3] |
| Railway / Render | Para desarrolladores; soporte con plazos como complemento de pago o en Enterprise [R4][N4] |
| DigitalOcean | Del proveedor de la imagen [D2 (b)] |

Idiomas: todas las páginas consultadas están en inglés. No verifiqué si alguna tiene traducción al español (§6).

## 2. Dónde Hefesto queda por debajo

Orden por daño probable a una pyme que ya es cliente, no por dificultad.

### B1. El cliente no puede restaurar ni clonar su instancia
- **Evidencia:** Cloudron restaura, importa y clona desde el panel [C2][C1]. Railway restaura un respaldo desde la
  pestaña Backups [R3]. Render recupera a un punto en el tiempo hacia una instancia nueva [N3]. Elestio anuncia
  restauración en un clic [E5]. La spec solo tiene la restauración de prueba semanal, hecha por operación, y la
  restauración posterior al retiro «`a_pedido` con persona» (§7.5, §7.7).
- **A quién afecta:** a quien borra algo por error (una lista de suscriptores, un libro del manual). Hoy la respuesta
  sería un ticket y minutos humanos, justo el costo que §9 dice que decide el margen.
- **Qué cerrar:** un encargo `restaurar` que el dueño de la cuenta lanza eligiendo uno de los respaldos conservados;
  antes de restaurar se toma un respaldo del estado actual; prueba: borrar un registro, restaurar al respaldo previo,
  el registro vuelve y el estado anterior a la restauración sigue disponible como respaldo.

### B2. Ingreso único: cinco de nueve destacados no lo tienen y el proveedor no existe
- **Evidencia:** Cloudron da un directorio central con acceso por grupos a cada aplicación [C4]; YunoHost un portal con
  ingreso único [Y1]; Sandstorm autentica en la plataforma y la aplicación nunca ve la contraseña [S1]. En Hefesto el
  proveedor OIDC está por construir (§15), cuatro destacados usan cuenta propia del producto (§7.4) y por la regla de
  la plataforma quedan en `a_pedido` (§16).
- **A quién afecta:** a todo cliente con más de un servicio, y al piloto: Agenda, el de mayor «dolor», no puede ser
  `disponible`.
- **Qué cerrar:** (a) la decisión de §16, que es de César y bloquea; (b) un requisito ya escrito pero no medido: por
  cada servicio, un test en que quitar el acceso en Hefesto deja al usuario sin poder entrar al producto en un plazo
  fijado. Nota: Cloudron documenta que ahí **no** llega («apps may keep their own sessions» [C4]); si Hefesto cumple
  §17.4, en este punto queda por encima.

### B3. El cliente no ve qué le pasa a su instancia
- **Evidencia:** Cloudron muestra registros y gráficos por aplicación y avisa cuando se queda sin memoria [C1];
  PikaPods muestra estado, barra de disco, uso de CPU y memoria y registros en la tarjeta del pod [P8]; Railway da
  métricas y alertas por umbral [R5]. La spec promete disponibilidad mensual y último respaldo en R6 y R10, pero no
  define el contenido de la pantalla «estado» (S5) y nada dice del disco frente a la cuota (§7.6 solo fija «disco
  inicial»). Además el sondeo real es por servidor, no por instancia (§15).
- **A quién afecta:** a quien llena el disco de Documentos o Firmas y se entera cuando deja de funcionar; y a
  operación, que recibe la consulta.
- **Qué cerrar:** contrato de datos de estado por instancia (versión, estado, último respaldo, última restauración
  probada, disco usado y cuota, próxima ventana, últimos eventos) y aviso al 80 % y 95 % de disco. Prueba: llenar el
  volumen de una instancia de ensayo hasta el 80 % genera el aviso por los dos canales.

### B4. Dominio propio diferido
- **Evidencia:** PikaPods lo ofrece con certificado automático y revisión periódica del DNS [P7]; Cloudron instala en
  el dominio del cliente [C1]; Elestio lo incluye [E8]. La spec lo deja «para una fase posterior» y publica en
  `<servicio>-<opaco>.<dominio de servicios>` (§7.3).
- **A quién afecta:** a los servicios que ven los clientes de la pyme: la página de reservas de Agenda, el formulario
  de suscripción y los enlaces de Boletines, los documentos de Firmas. Una dirección opaca en un dominio desconocido
  se parece a un engaño.
- **Qué cerrar:** un nombre propio por instancia mediante CNAME hacia el subdominio asignado, verificado por consulta
  DNS (el servidor nunca hace una petición HTTP al nombre que escribe el cliente, para no abrir SSRF), certificado
  automático y revisión periódica con aviso. Prueba: CNAME correcto queda activo con certificado válido; CNAME a otro
  destino se rechaza; al romper el DNS llega el aviso.

### B5. Salida: exportar solo al darse de baja
- **Evidencia:** PikaPods da SFTP, acceso a la base y respaldo en un bucket del cliente con una clave que solo él
  tiene [P1][P3]; Elestio da SSH de root y promete formatos estándar [E5]; Cloudron migra el servidor completo [C2].
  En la spec la exportación aparece al entrar en `en_baja` (§7.5) y es un volcado técnico, no el formato del producto
  (§17.6).
- **A quién afecta:** al cliente que evalúa contratar y pregunta «¿y si me quiero ir?», y al que necesita una copia
  propia por auditoría.
- **Qué cerrar:** exportación a pedido con la instancia activa, con un límite de frecuencia; y por servicio un
  procedimiento escrito y ensayado de «levantar esta exportación fuera de Hefesto». Prueba: la exportación de una
  instancia de ensayo levanta en un contenedor limpio con conteos iguales.

### B6. Correo de salida sin resolver, y lo necesitan más servicios de los previstos
- **Evidencia:** Cloudron configura solo el correo de cada aplicación y crea DKIM, SPF y DMARC [C1][C9]; Elestio
  incluye SMTP [E1]. La spec diseñó un relevo con topes pero no tiene proveedor ni camino para los rebotes, y descubrió
  después que Manual interno y Bóveda también lo necesitan para invitar y recuperar acceso (§7.8, §13.7, §17.6).
- **A quién afecta:** a todo servicio con invitaciones o recuperación de clave: sin correo el alta «funciona» y el
  segundo usuario no puede entrar.
- **Qué cerrar:** el correo transaccional como capacidad de la plataforma que toda instancia recibe en el alta, separado
  del envío masivo de Boletines. Prueba por servicio: la invitación a un segundo usuario llega y un rebote queda
  registrado. PikaPods tampoco lo resuelve (el cliente trae su proveedor [P5]): aquí basta con igualar a Cloudron.

### B7. Parches: plazos más lentos que el mejor y prueba sin datos reales
- **Evidencia:** PikaPods aplica arreglos de seguridad «typically within a few hours», espera 48 h de estabilidad en
  los rutinarios y avisa los cambios incompatibles con 1 semana [P4]; Cloudron declara 24 h para seguridad [C7] y
  conserva 3 semanas el respaldo previo a cada actualización [C2]; Elestio deja elegir la ventana [E2]. La spec fija
  ≤ 72 h para lo crítico y 48 h de aviso para todo, y prueba en una instancia **sintética sin datos** (§7.7).
- **A quién afecta:** a quien tiene años de datos: las migraciones de esquema fallan con datos reales, no con una base
  vacía. Coolify recomienda probar los saltos mayores en un clon [K6 (b)].
- **Qué cerrar:** (a) el salto de versión mayor se prueba sobre la copia que ya deja la restauración semanal;
  (b) aviso de 7 días para cambios incompatibles; (c) retención declarada del respaldo previo a cada actualización.
  El plazo de 72 h no lo discuto con cifras: es una decisión de costo de operación; sí conviene medir el tiempo real
  en el piloto y publicarlo.

### B8. Una sola copia de respaldo y un supuesto de costo roto
- **Evidencia:** Elestio guarda dos copias remotas en centros de datos distintos más una local [E3]. La spec escribe a
  un único almacenamiento externo (§7.9) y el rol asume el nivel gratuito de R2 de 10 GB, que Documentos (50 GB)
  supera (§15).
- **A quién afecta:** a todos los clientes a la vez si ese almacenamiento falla o se bloquea la cuenta.
- **Qué cerrar:** decidir y declarar cuántas copias y dónde; un ensayo de restauración desde la copia secundaria; y
  corregir el costo de respaldo de §9 con el volumen real.

### B9. El catálogo no sabe si el proyecto de origen sigue vivo
- **Evidencia:** YunoHost recalcula el nivel de cada aplicación por CI cada semana, oculta las de nivel bajo y marca
  las no mantenidas [Y4][Y5]; Coolify pone «Outdated» si la imagen no se actualiza en 2 meses [K1]; DigitalOcean
  separa quién mantiene cada imagen [D1]. Las compuertas de Hefesto miden la operación propia (§4.0), no al proyecto.
- **A quién afecta:** al cliente de un servicio de nicho cuyo autor lo abandona; con ~50 productos va a ocurrir.
- **Qué cerrar:** campo calculado por el vigilante (fecha de la última versión estable, repositorio archivado) y una
  política escrita: a partir de qué umbral se cierran las altas, cuánto aviso recibe el cliente y qué exportación se
  le garantiza. Prueba: un servicio de ensayo marcado como archivado deja de admitir altas y dispara el aviso.

### B10. Soporte sin alcance ni plazo
- **Evidencia:** Elestio publica tiempos de respuesta por nivel [E1]; PikaPods publica su plazo habitual y la lista
  exacta de lo que no atiende [P4]. La spec pide guía y preguntas frecuentes (§10.3.11) y nada más.
- **A quién afecta:** al cliente (no sabe qué esperar) y al margen (soporte sin límite es el supuesto de 6 minutos de
  §9 sin defensa).
- **Qué cerrar:** cada ficha declara canal, horario, plazo de primera respuesta y qué queda fuera. Se mide en el
  piloto junto a los minutos por instancia.

### Brechas menores
- **Tiempo de alta:** meta de 10 min frente a los 2–3 min de Elestio [E2]. No es grave si el cliente ve el avance; los
  estados de la orden ya existen (§7.3) y solo falta mostrarlos (se suma a B3).
- **Pausa voluntaria:** PikaPods deja pausar y cobra solo el disco [P6]. La spec solo suspende por mora. Para negocios
  de temporada tendría sentido y además libera memoria, que es la restricción dura del diseño.
- **Elegir la ventana:** Elestio y Cloudron dejan elegir días y horas [E2][C3]; Hefesto fija martes de madrugada.
  Razonable para una pyme chilena; a lo sumo, permitir posponer una vez.

## 3. Dónde Hefesto puede ser mejor que todos (para una pyme chilena)

Solo lo que el diseño sostiene. Todo está sin construir (§15).

1. **Respaldo con restauración probada como condición de venta.** Un servicio baja de `disponible` si el último
   respaldo tiene más de 26 h o la última restauración probada más de 35 días (§16). Ninguno de los comparados publica
   algo así: PikaPods dice que la consistencia de sus respaldos de servidor no está garantizada y recomienda al cliente
   verificar los suyos cada mes [P3]; Coolify advierte que un respaldo exitoso no prueba nada [K4]; YunoHost le pide
   al usuario que ensaye [Y2]. Es la ventaja más sólida del diseño, y también la más cara de cumplir.
2. **Ley 21.719 por servicio.** Contrato de encargo aceptado antes de activar, conectores de búsqueda, exportación y
   supresión por titular, bitácora, y limitaciones dichas por producto (§8). En las páginas consultadas no encontré en
   ningún competidor herramientas por titular: Elestio muestra insignias de cumplimiento sin detalle [E8] y la ayuda
   de PikaPods no cubre el contrato de encargo [P6]. Límite honesto: seis servicios tienen supresión con limitación
   declarada (§8.2.2) y las tablas de §8 ya fueron corregidas una vez por la lectura de los manuales (§17.3).
3. **Acompañamiento en español sobre el uso de la aplicación.** PikaPods excluye de forma expresa enseñar a usar la
   aplicación y manda al cliente a foros, a un asistente de IA o a contratar un freelance [P4]; Elestio y Cloudron
   atienden la plataforma. La spec exige guía de primer uso por servicio y ya hay manuales, guía de venta y guion para
   cuatro (§10.3.11, §17). Se sostiene solo si B10 fija el alcance: sin límite, se come el margen.
4. **El asistente inicial se completa antes de publicar y Hefesto retiene el administrador de sistema** (§7.3, §7.8).
   Cierra «el primero que entra toma el administrador», que en un Marketplace queda a cargo del usuario [D1]. Con la
   salvedad de §17.1: en tres de cuatro productos el rol intermedio no existe y hay que decidirlo ficha por ficha.
5. **Controles fuera del producto.** Topes de envío en un relevo propio, importación de suscriptores que obliga a
   declarar el origen del consentimiento, lista de supresión en HMAC (§7.8, §17.3). No lo vi en ninguno: todos
   entregan el producto y dejan el abuso al cliente (PikaPods solo cierra el puerto 25 [P5]).
6. **Catálogo que no promete lo que no cabe ni lo que no opera.** Estado calculado, lista de espera sin cobro,
   degradación a «a pedido» si la fuente tiene más de una hora (§7.6, §7.10). Los demás escalan con recursos y no
   necesitan esto; para un operador pequeño es lo correcto.
7. **Licencia y marca tratadas en serio**: página de avisos por servicio, solo ediciones libres, sin marca ajena en
   nombre ni subdominio (§6). Protege a Hefesto más que al cliente; no es argumento de venta.
8. **Una cuenta y una boleta en pesos, con precio plano.** Es lo que la spec propone (§7.5, §9) y ningún comparado
   lo da: todos cobran por recurso, por servidor o por suscripción en moneda extranjera [E1][P1][C5][R4][N4]. Pero R1
   y U7 son solo specs (§15) y el piloto factura a mano: hoy es intención.
9. **Integración con el resto de la plataforma.** El diseño la enuncia (catálogo único, accesos por miembro, R6, R10,
   exportación total R5) pero depende de módulos que no existen. No es una ventaja demostrable todavía.

## 4. Qué no copiar

| Qué | Quién lo hace | Por qué no |
|---|---|---|
| SSH de root, SFTP y acceso directo a la base para el cliente | Elestio [E5], PikaPods [P1][P3] | Anula los controles que Hefesto pone fuera del producto (§7.3, §17.1) y convierte cada cambio manual del cliente en soporte. La necesidad legítima detrás (salida y copia propia) se cubre con B5 |
| Una máquina virtual por servicio | Elestio [E1] | Aislamiento mejor que el de Hefesto, pero con costo fijo por servicio; el diseño se ordena en torno a no pagar memoria ociosa (§2, §7.6) |
| Bases compartidas entre aplicaciones, o aplicaciones sin contenedor en el mismo sistema | Cloudron [C1], YunoHost [Y1] | Válido cuando el servidor es de un solo dueño. Hefesto pone a varios clientes en un nodo: base propia por instancia es la regla correcta (§2) |
| Servidor de correo completo dentro de la oferta base | Cloudron [C9], YunoHost [Y1] | La spec ya midió que operar correo es caro en horas (§5.2). Basta con correo transaccional de salida (B6) |
| Catálogo abierto mantenido por terceros | Coolify [K1], Railway [R1], DigitalOcean [D1] | El resultado visible es la insignia «Outdated» y plantillas que no se actualizan solas [K6 (b)]. Hefesto vende operación: cada entrada necesita un responsable |
| Dejar los saltos de versión mayor al cliente | Elestio (solo menores y parches automáticos [E2]), Coolify (editar la etiqueta a mano [K6 (b)]) | Es trasladar al cliente el trabajo por el que paga |
| Saldo de bienvenida o prueba gratis con instancia propia | PikaPods [P1], Railway [R4] | La spec ya lo descartó por antiabuso y memoria (§9.3); la demostración compartida de solo lectura lo resuelve |
| Cobro por recurso y por hora | PikaPods [P1], Railway [R4], Elestio [E1] | Obliga al cliente a dimensionar CPU y memoria; una pyme no técnica no puede. Sí vale copiar la pausa (brecha menor) |
| Restauración por correo y con costo | PikaPods para sus respaldos propios [P3] | Es exactamente lo que B1 pide evitar |
| El modelo de «grains» de Sandstorm | Sandstorm [S1] | Exige reempaquetar cada aplicación; su alojamiento gestionado cerró a fines de 2019 [S3 (b)] y el proyecto avanza lento [S5 (b)]. Los principios sí sirven: la plataforma autentica, sin red por omisión, hostname no adivinable |
| Mostrar registros crudos del producto al cliente | Cloudron [C1], PikaPods [P8] | Los registros de software ajeno pueden traer secretos y datos de terceros; la spec prohíbe secretos en registros (§7.8). Mejor una lista de eventos redactada por Hefesto (B3) |

## 5. Carriles de mejora propuestos

Pequeños e independientes entre sí. Todos dependen de que exista el ejecutor (S3), salvo los que se indican.
«Pantalla nueva» = requiere parada con César antes de integrar.

| # | Carril | Qué cambia | Evidencia | Cómo se comprueba | ¿Pantalla nueva? |
|---|---|---|---|---|---|
| 1 | `restauracion-autoservicio` | Encargo `restaurar`: el dueño elige un respaldo conservado; se respalda el estado actual antes; un encargo a la vez por instancia | B1 · [C2][R3][N3][E5] | Test: borrar un registro, restaurar, el registro vuelve; el estado previo queda como respaldo; un miembro sin rol dueño recibe 403; instancia ajena responde 404 | **Sí** (lista de respaldos y confirmación) |
| 2 | `estado-instancia-visible` | Contrato de datos de estado por instancia (versión, estado, último respaldo, última restauración probada, disco usado y cuota, próxima ventana, eventos, pasos de la orden en curso) y avisos al 80 % y 95 % de disco | B3 · [C1][P8][R5] | Test del contrato sin fugas (sin nodo, sin memoria libre); llenar un volumen de ensayo dispara los dos avisos; el alta muestra el paso en curso | **Sí** (define el contenido de «estado» de S5) |
| 3 | `prueba-mayor-con-copia-real` | Un salto de versión mayor se ensaya sobre la copia que deja la restauración semanal, no solo en la instancia sintética | B7 · [K6 (b)][C3] | Registro del ensayo con conteos antes y después; el vigilante rechaza programar un salto mayor sin ese registro vigente | No |
| 4 | `avisos-y-retencion-de-parches` | Aviso de 7 días para cambios incompatibles; espera mínima tras publicación estable para los rutinarios; retención declarada del respaldo previo a cada actualización | B7 · [P4][C2] | Test por tramo: un parche marcado «incompatible» no se programa antes de 7 días del aviso; el respaldo previo existe hasta el plazo declarado | No (usa los avisos existentes) |
| 5 | `dominio-propio-cname` | Un nombre propio por instancia por CNAME, verificado solo por DNS, certificado automático, revisión periódica con aviso | B4 · [P7][C1] | CNAME correcto queda activo con certificado válido; CNAME a otro destino se rechaza; el servidor no emite ninguna petición HTTP al nombre ingresado (test); romper el DNS genera aviso | **Sí** (campo y estado de verificación en la instancia) |
| 6 | `exportacion-en-vida` | Exportación a pedido con la instancia activa, con tope de frecuencia, descarga de un solo uso; por servicio, procedimiento ensayado para levantarla fuera | B5 · [P3][E5][C2] | La exportación de una instancia de ensayo levanta en un contenedor limpio con conteos iguales; segundo pedido dentro del tope se rechaza; enlace vencido responde 404 | **Sí**, menor (acción nueva; puede reutilizar la vista de exportación de la baja) |
| 7 | `salud-upstream-en-catalogo` | El vigilante calcula por servicio la fecha de la última versión estable y si el repositorio está archivado; política escrita de abandono (cierre de altas, aviso, exportación garantizada) | B9 · [Y4][Y5][K1][D1] | Un servicio de ensayo marcado archivado deja de admitir altas, baja de `disponible` y dispara el aviso; la fuente pública trae el campo | No (un campo más en la ficha y en la fuente pública) |
| 8 | `correo-transaccional-de-plataforma` | Toda instancia recibe en el alta credenciales del relevo para invitaciones y recuperación, separadas del envío masivo; camino de rebotes definido | B6 · [C1][C9][E1] | Por servicio: la invitación a un segundo usuario llega; un rebote queda registrado; exceder el tope corta el envío. **Bloqueado por §13.7** (proveedor, decisión de César) | No |
| 9 | `segunda-copia-de-respaldo` | Decidir y declarar número y ubicación de copias; ensayo de restauración desde la copia secundaria; corregir el costo de respaldo de §9 con volumen real | B8 · [E3] · §15 | Restauración en verde desde la copia secundaria; la ficha publica dónde quedan las copias (lo exige también §8.3) | No. Depende de la región (§13.1) |
| 10 | `alcance-de-soporte-en-ficha` | Cada ficha declara canal, horario, plazo de primera respuesta y lo que queda fuera; se mide en el piloto junto a los minutos por instancia | B10 · [P4][E1] | El validador del catálogo (S1) rechaza una ficha sin esos campos; informe del piloto con plazo real de respuesta. No depende del ejecutor | No (texto de la ficha). Los plazos los fija César |

Fuera de la lista por no ser carril sino decisión: el ingreso a servicios sin OIDC (B2, §16).

## 6. Lo que no pude verificar

- **Nada se probó en vivo.** No creé cuentas ni desplegué nada en ningún competidor: tiempos de alta, calidad real de
  las restauraciones y comportamiento de los avisos son lo que cada uno declara.
- **Las páginas se leyeron a través de un resumidor.** Las citas textuales en inglés vienen de ese resumen; antes de
  usarlas en material público hay que abrir la página.
- **Datos que salieron de un buscador y no de la página (b):** sistema operativo y clon en Elestio [E6], retención de
  bases [E7], parte de sus afirmaciones de salida [E1], actualización de servicios en Coolify [K6], el respaldo de
  seguridad de YunoHost antes de actualizar [Y6], responsabilidad de los proveedores en DigitalOcean [D2], el cierre de
  Oasis [S3] y la actividad de Sandstorm [S5]. Este último es además un rastreador de terceros, no una fuente oficial.
- **Cloudron:** cuántas aplicaciones tiene la tienda (la página no carga el listado sin JavaScript), si etiqueta
  madurez, cómo prueba los paquetes antes de publicarlos y qué hace con uno abandonado. Tampoco el tiempo de
  instalación ni si la vuelta atrás tras una actualización fallida es automática (la documentación solo describe
  restaurar el respaldo).
- **Elestio:** ingreso único entre aplicaciones, cifrado de los respaldos, detalle de alertas, y qué cubre cada
  certificación. Las retenciones difieren entre páginas (por nivel de soporte en una, por nombre de plan en otra).
- **PikaPods:** tiempo de arranque de un pod, retención de sus respaldos propios, quién crea la cuenta de
  administrador en el primer ingreso, qué pasa cuando se acaba el saldo, si ofrece contrato de encargo, si se puede
  fijar una versión, y qué hace con una aplicación abandonada.
- **YunoHost:** las páginas de ingreso único, proveedores e inicio devolvieron 404, 403 o vacío; lo de SSO viene de
  la página de presentación. No verifiqué respaldos automáticos, monitoreo, idiomas ni el número exacto de
  aplicaciones (la página dice «más de 500»; el listado visible mostraba unas 350 antes de cortarse). La escala de
  niveles la leí de una revisión antigua del documento en su Git, no de la documentación vigente.
- **Coolify:** si hay ingreso único para lo desplegado, la lista de eventos de aviso, las métricas, y el respaldo de
  volúmenes (la página solo cubre bases).
- **Sandstorm:** proveedores de ingreso (404), número de aplicaciones, respaldo, actualizaciones y estado actual del
  mantenimiento por fuente oficial.
- **Railway y Render:** se consultaron por la experiencia de alta y estado, como pedía el encargo. No son comparables
  en catálogo ni en ingreso único; no revisé sus páginas de estado ni sus términos de salida.
- **DigitalOcean Marketplace:** las páginas de detalle, de inicio rápido y la ficha de una aplicación devolvieron 404;
  solo tengo la página general y los términos para proveedores vía buscador. No hay dato de respaldo, de pasos
  posteriores a la creación ni del total.
- **Idiomas:** no verifiqué si algún competidor tiene panel o documentación en español. La afirmación «todas las
  páginas consultadas están en inglés» describe lo que leí, no su oferta.
- **Mercado chileno:** no busqué competidores locales ni revendedores en Chile de estos productos; la spec tampoco
  tiene ese dato (§14).
- **Del lado de Hefesto:** todo sale de la spec. No leí código, no ejecuté kits y no contrasté las specs hermanas
  (plataforma unificada, U7, R1, Cumplimiento). Si la spec de la plataforma ya define la pantalla de estado, la
  restauración por el cliente o el dominio propio, B1, B3 y B4 se reducen. La spec de servicios no menciona segundo
  factor para la cuenta Hefesto que haría de proveedor de identidad; no sé si U7 lo cubre.

## Fuentes

**Cloudron**
- [C1] https://docs.cloudron.io/apps/
- [C2] https://docs.cloudron.io/backups/
- [C3] https://docs.cloudron.io/updates/
- [C4] https://docs.cloudron.io/user-management/
- [C5] https://www.cloudron.io/pricing.html
- [C6] https://docs.cloudron.io/security/
- [C7] https://www.cloudron.io/
- [C8] https://www.cloudron.io/support.html
- [C9] https://docs.cloudron.io/email/
- [C10] https://docs.cloudron.io/packaging/publishing/

**Elestio**
- [E1] https://elest.io/pricing
- [E2] https://docs.elest.io/getting-started/create-service/
- [E3] https://docs.elest.io/books/backups/export/html
- [E4] https://docs.elest.io/books/security/export/html
- [E5] https://elest.io/elestio-vs-self-hosting
- [E6] (b) https://docs.elest.io/books/frequently-asked-questions/page/how-are-operating-systemos-upgrades-managed
- [E7] (b) https://docs.elest.io/platform/databases/
- [E8] https://elest.io/fully-managed-services

**PikaPods**
- [P1] https://www.pikapods.com/
- [P2] https://help.pikapods.com/manage/getting-started
- [P3] https://help.pikapods.com/manage/backup
- [P4] https://help.pikapods.com/faq/apps
- [P5] https://help.pikapods.com/faq/technical
- [P6] https://help.pikapods.com/faq/account
- [P7] https://help.pikapods.com/manage/custom-domains
- [P8] https://help.pikapods.com/manage/debug
- [P9] https://www.pikapods.com/apps

**YunoHost**
- [Y1] https://doc.yunohost.org/en/admin/what_is_yunohost
- [Y2] https://doc.yunohost.org/en/admin/backups
- [Y3] https://doc.yunohost.org/en/admin/upgrade
- [Y4] https://git.yunohost.org/YunoHost/doc/raw/commit/0fe332749180a196fed9d144f0b7ae1ac9fb0e5f/packaging_apps_levels.md
- [Y5] https://git.yunohost.org/YunoHost/apps/raw/branch/main/README.md
- [Y6] (b) https://git.yunohost.org/YunoHost/yunohost/raw/tag/debian/11.1/helpers/backup

**Coolify**
- [K1] https://coolify.io/docs/services/overview
- [K2] https://coolify.io/pricing
- [K3] https://coolify.io/docs/get-started/cloud
- [K4] https://coolify.io/docs/databases/backups
- [K5] https://coolify.io/docs/services/all
- [K6] (b) https://next.coolify.io/docs/services/operations/update-service
- [K7] https://coolify.io/docs/knowledge-base/notifications

**Sandstorm**
- [S1] https://docs.sandstorm.io/en/latest/using/security-practices/
- [S2] https://sandstorm.org/
- [S3] (b) https://sandstorm.io/news/
- [S4] (b) https://sandstorm.io/news/2024-01-14-move-to-sandstorm-org
- [S5] (b) https://ideaproof.io/open-source/project/sandstorm

**Railway**
- [R1] https://docs.railway.com/reference/templates
- [R2] https://docs.railway.com/guides/deploy
- [R3] https://docs.railway.com/reference/backups
- [R4] https://docs.railway.com/reference/pricing/plans
- [R5] https://docs.railway.com/guides/observability

**Render**
- [N1] https://render.com/docs/deploys
- [N2] https://render.com/docs/rollbacks
- [N3] https://render.com/docs/postgresql-backups
- [N4] https://render.com/pricing

**DigitalOcean Marketplace**
- [D1] https://docs.digitalocean.com/products/marketplace/
- [D2] (b) https://marketplace.digitalocean.com/vendors/guidelines-resources
