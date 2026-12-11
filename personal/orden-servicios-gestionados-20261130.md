César, 30-nov 01:35 (vía coordinador dev-ec): los MVP que empaquetan software de terceros (53 de 83) NO se traducen
al núcleo; se ofrecen como SERVICIOS GESTIONADOS de Hefesto. «Lánzalo sin saturar el servidor.» Entidad: HEFESTO.
Roles: orden-roles-20261129.md. Prioridad: va DESPUÉS de la calidad del núcleo (AGREGADO 3 de orden-hefesto-top).

MODO DE TRABAJO: solo investigación, lectura y documentos. PROHIBIDO en esta fase: docker/compose up, suites, builds,
instalar dependencias, levantar los kits. Si algo necesita ejecutarse, se deja como paso del plan para después.
Subagentes sí, pero de lectura (y si free -g da <8 GB disponibles o carga >30, de a uno).

Base: ~/Dev/reports/personal/mvp-inventario-potencial-20261130.md (inventario A/B/C de los 83 MVP),
hefesto-precios-rescate-20261129.md (precios y freemium), hefesto-benchmark-global-20261129.md,
project-mvps-coolify-2026-10-17 (memoria: ~50 MVP en Coolify con Supabase compartido).

Entregables (spec en hefesto-scaffold o en el repo que corresponda, worktree desde origin/develop):
1. Lista final de 8–10 servicios con criterio explícito (dolor pyme chilena, disposición a pagar, costo de operar,
   competencia). Candidatos del coordinador: Chatwoot, DocuSeal, Easy!Appointments, Nextcloud, Listmonk, Metabase,
   Vaultwarden, Kopia+Uptime Kuma (estos dos dentro de la página de confianza R6 y el informe R10).
   El resto: archivar con motivo de una línea cada uno (no borrar repos).
2. LICENCIA VERIFICADA de cada servicio elegido contra el repositorio oficial upstream (no de memoria), con versión:
   qué permite ofrecerlo como servicio, qué obliga si se modifica (AGPL: publicar cambios), marca registrada
   (no usar el nombre/logo del proyecto como si fuera de Hefesto). Ley 17.336.
3. Integración «por fuera»: inicio de sesión único con la cuenta Hefesto (OIDC: qué soporta cada uno), cobro dentro
   de la suscripción Hefesto, alta con un clic desde el dashboard del cliente (Inertia+React, sin VPN) vía el
   comando `desplegar`/Coolify, respaldos y monitoreo incluidos, aislamiento por cliente (instancia o base propia,
   nunca datos de dos clientes juntos), actualizaciones y parches de seguridad con ventana y aviso.
4. Ley 21.719: qué datos personales guarda cada servicio, cómo el panel ARCOP del núcleo cubre acceso/supresión/
   portabilidad en cada uno, encargado de tratamiento (contrato tipo), dónde quedan los datos (región).
5. Precio por servicio (CLP, mensual), costo estimado de operar (RAM/CPU/almacenamiento por instancia en Contabo)
   y margen; encaje con freemium (qué es gratis y con qué tope). Marcar lo inferido.
6. Fases de puesta en marcha: piloto con 2 servicios, criterio de «listo para vender» medible.
Parada con César al terminar (resumen de 15 líneas a dev-ec). Avance: una línea en avance-20261129.md.
Reglas de siempre: sin Co-Authored-By, sin credenciales en nada, entidades sin mezclar, carga-segura sin subir cupo.

AGREGADO (César, 30-nov 01:45): «no me importa mantener todos los MVP; sería genial tener todos los servicios
funcionando y ampliar el VPS o tener varios si salen clientes». Cambia el entregable 1:
- NO se archiva ninguno: el catálogo incluye los 53 (y los A/C que apliquen). Se ordenan en niveles para el
  lanzamiento (destacados / catálogo / a pedido), no se descartan.
- Licencia y datos personales se verifican para TODOS, priorizando los destacados.
- Diseño de capacidad: activación BAJO DEMANDA (la plantilla está lista; la instancia se levanta cuando un cliente
  la contrata y se apaga/archiva si deja de pagar), para que el costo ocioso sea ~0. Medir RAM/CPU/disco por
  servicio (estimado; la medición real queda como paso del plan, por carga-segura).
- Escalado: cuándo pasar de un VPS Contabo a varios (umbral por RAM/clientes), cómo repartir clientes entre nodos,
  y respaldo/monitoreo comunes a todos los nodos. Costo por nodo y margen por servicio.
- Catálogo público en el portal (Astro) con estado real de cada servicio («disponible», «a pedido»).
