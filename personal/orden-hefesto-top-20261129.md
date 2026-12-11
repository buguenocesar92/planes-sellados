César, 29-nov (vía coordinador): «dejar Hefesto como top global». Entidad: HEFESTO. Base:
/home/cesar/Dev/reports/personal/hefesto-benchmark-global-20261129.md (brechas, integraciones chilenas, 10 carriles)
y /home/cesar/Dev/reports/personal/hefesto-precios-rescate-20261129.md (cobro, legal, intervención humana).
Roles: ~/Dev/reports/personal/orden-roles-20261129.md. Flujo: brainstorming → spec en docs/superpowers/specs →
plan sellado → construcción → revisión. Una spec por carril, en el repo que corresponda (hefesto-scaffold si es núcleo).
Reparto (cada sesión, solo lo suyo):
- hefesto-requerimientos: R1 cobro recurrente (Oneclick Mall + Fintoc PAC tras una interfaz) y R2 boleta/factura
  intercambiable (OpenFactura/Bsale). Ojo: LibreDTE es AGPL, no embeberlo.
- hefesto-import: R3 y R4 «Rescatar mi sitio» (inventario/plan + vista previa y corte). La UI del portal la diseña
  portal-hefesto: coordina con esa sesión; tú haces el motor de import/transcripción. SSRF: solo hosts del dominio verificado.
- hefesto-md-crud: R5 exportación total (ligada al panel ARCOP), R6 página de confianza (estado, SLA, auditoría
  visible, passkeys) y R10 informe mensual de calidad.
- hefesto-obsidian: R7 WhatsApp transaccional (Cloud API, consentimiento), R8 asistente del negocio con IA (RAG
  filtrado por tenant en la consulta, pseudonimizado, «no lo encuentro»), R9 couriers (Shipit/Envíame).
Prioridad de CI: Hefesto va después de la muni; avanza en local. Carga del Xeon alta: specs y planes ya; construcción
por ~/bin/carga-segura y no lances trabajo pesado si free -g da <8 GB disponibles o carga >30.
Pantallas nuevas: parada con César antes de integrar (diseño con el kit hefesto-laravel-ui).
Avance: una línea por carril en ~/Dev/reports/personal/avance-20261129.md.

AGREGADO (César, 29-nov): MODELO FREEMIUM (ver sección 8 de hefesto-precios-rescate-20261129.md) y
R11 Lead Finder → embudo de Hefesto (sesión hefesto-import, después de R3/R4): ~/Dev/personal/hefesto-lead-finder
(Python/Postgres/Redis, hoy suelto) se integra al ecosistema: login y tenant de Hefesto, y su resultado alimenta el
embudo «Rescatar mi sitio» (detectar con chequeo público liviano negocios con sitio desactualizado → ofrecer
diagnóstico gratis). Legal: solo datos comerciales publicados; si el contacto es persona natural aplica Ley 21.719
(base de licitud, minimización, borrado); correos comerciales con opción de baja (Ley 19.496 art. 28 B) y lista de
exclusión; sin envío masivo automático en la primera versión.

AGREGADO 2 (César, 29-nov noche: «plataforma perfecta y simple para el usuario»). Base:
/home/cesar/Dev/reports/personal/hefesto-nucleo-ux-auditoria-20261129.md (U1–U8, hefesto-scaffold) y
/home/cesar/Dev/reports/personal/hefesto-ui-auditoria-20261129.md (kit: lo lleva la sesión de hefesto-laravel-ui).
OJO: el checkout ~/Dev/personal/hefesto-scaffold está 641 commits detrás de origin/develop: trabaja SIEMPRE en
worktree desde origin/develop y reindexa codebase-memory si lo usas.
Reparto (después de lo que ya tienes en curso):
- hefesto-md-crud: U1 notificaciones in-app → U4 importar CSV con vista previa (depende de U1) → U8 calidad percibida.
- hefesto-requerimientos: U2 equipo e invitaciones (token de un solo uso, desactivar en vez de borrar, roles en
  español con plantillas) → U6 errores en español y rescate de MFA sin consola.
- hefesto-obsidian: U3 primer uso (checklist + datos del negocio editables) → U5 búsqueda ⌘K real y acciones masivas.
- portal-hefesto: U7 llevar las cuentas de cliente del portal al núcleo (Calify adopta primero).
Riesgos de seguridad por carril en el informe (tokens, fórmulas CSV, IDOR, Ley 21.719): son requisitos del plan.

DECISIÓN DE CÉSAR (29-nov noche): la VPN es SOLO para roles técnicos (devs, soporte, operación Hefesto). Los dashboards
del CLIENTE van sin VPN. Arquitectura acordada (aplica a U7, U1–U6 y R*):
- Un solo Laravel con capa de dominio común (Actions/servicios, Policies con aislamiento por tenant, Data classes).
- Dashboard del cliente: app pública Inertia + React + TS (tipos generados de Data classes), por túnel/WAF, con cuentas
  de cliente (guard propio), MFA opcional para el cliente, throttle y verificación de correo. NO es Filament.
- Backoffice Filament: solo por VPN (hostname interno + middleware de IP/red como segunda barrera), guard de staff
  separado, MFA obligatorio. Filament nunca se publica.
- API REST (Sanctum, tokens con alcance) para móvil e integraciones, sobre las MISMAS Actions. Ni Filament expone API
  ni la API expone Filament: los tres son clientes del dominio.
- Seguridad: todo acceso del cliente filtrado por tenant en la consulta (IDOR), sesiones y cookies separadas por guard.

AGREGADO 3 (César, 30-nov 00:30: «aprovechar que tengo IA para mejorar todo lo que pueda Hefesto antes de llevar a
producción, no importa que no venda nada aún»). Cambia el orden, no el reparto:
1. CALIDAD ANTES QUE INGRESOS. R1 (cobro) y R2 (DTE) bajan al final de la cola de su sesión; suben U1–U8, el kit
   (carriles 1–8 de hefesto-ui-auditoria) y la confianza (R5, R6, R10). R3/R4 siguen (son el producto), sin cobro real.
2. CERRAR LO HECHO ANTES DE ABRIR MÁS. Hay muchos carriles APROBADOS en ramas locales sin push. Cada sesión, primero:
   push de sus ramas aprobadas, PR a develop y verde estricto; luego carriles nuevos.
3. BARRIDO DE CALIDAD por repo que toques, como tarea propia con su plan (no dentro de otro carril):
   - seguridad: /security-review sobre la rama + claude-security:scan del repo (IDOR por tenant, SSRF, tokens, CSV);
   - PHPStan nivel 8 sin baseline nuevo, tests de los caminos de error, Playwright con axe en claro y oscuro;
   - rendimiento: N+1, LCP/INP medidos, listados con 10 mil filas;
   - simplicidad: /simplify y borrar lo que no se usa (menos código = menos superficie).
   Hallazgo alto = se corrige antes del merge.
4. Candidatos open source (open-source-candidatos-20261129.md): README, licencia y ejemplos al día; nada se publica
   sin César.
Límites que NO cambian: carga-segura sin subir el cupo, nada pesado con <8 GB libres o carga >30, Playwright cerrado
y sin WebGL, pantallas nuevas con parada para César, entidades sin mezclar, sin Co-Authored-By.
