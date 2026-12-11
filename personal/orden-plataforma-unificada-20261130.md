César, 30-nov 01:45 (vía coordinador dev-ec): «Hay que mezclar todo lo que se ofrece en Hefesto: los MVP, servicios,
ecosistema Hefesto, Coolify, MVP rápidos; de toda esa mezcla debe salir algo grandioso». Entidad: HEFESTO.
Roles: orden-roles-20261129.md (Fable 5.2 arquitecto (ya tiene saldo, 30-nov)).
MODO: solo lectura, investigación y documentos. Nada de docker, suites ni builds. Subagentes de lectura (de a uno si
free -g da <8 GB disponibles o carga >30).

Objetivo: UNA plataforma y UNA oferta, no un montón de piezas sueltas. Diseñar cómo se juntan, para el cliente, en una
sola cuenta y un solo dashboard (Inertia+React, sin VPN), todas estas líneas que hoy van por separado:
1. Núcleo Hefesto (hefesto-scaffold): sistemas a medida, módulos, Filament tras VPN para staff.
2. Rescatar mi sitio (R3/R4, sesión hefesto-import) + Lead Finder (R11) como embudo de entrada.
3. Traductor universal (sesión hefesto-traductor, dev-c3): «pasa tu sistema y sale en Hefesto».
4. Servicios gestionados (sesión hefesto-servicios): los 53 software libres, activación bajo demanda.
5. MVP rápidos en Coolify + Supabase (memoria project-mvps-coolify-2026-10-17) y su graduación a producción
   (graduar G1–G5, sesión hefesto-md-crud).
6. Apps propias verticales (POS, reservas, taller, veterinaria, cotizaciones…) y productos nuevos (Hefesto Bolsillo,
   ~/Dev/proyectos/hefesto bolsillo arquitectura.md; mañana César agrega el de fotos restauradas).
7. Confianza y cumplimiento: página de estado, informe mensual, panel ARCOP, módulo Cumplimiento (open-core).
8. Cobro (R1), boleta (R2), WhatsApp (R7), asistente IA (R8), couriers (R9).

Preguntas que el spec debe responder:
- Recorrido del cliente: cómo llega (lead finder, diagnóstico gratis, portal, WhatsApp), qué ve el primer día y cómo
  crece (de MVP rápido o servicio gestionado → sistema graduado → módulos y servicios añadidos) sin cambiar de cuenta.
- El catálogo único: qué se ofrece en cada nivel (gratis / pago / a medida), cómo se mezclan (un POS que ya trae
  boleta, WhatsApp, asistente IA y respaldo; un sitio rescatado que suma reservas y Chatwoot), y paquetes por rubro
  (comercio, salud/veterinaria, taller, servicios profesionales, comunidad).
- La pieza técnica común que lo hace posible: identidad única (OIDC del núcleo hacia todo), facturación única,
  aprovisionamiento único (desplegar/Coolify por nodo), observabilidad y respaldo comunes, aislamiento por cliente.
- Qué ya existe, qué está en curso en otra sesión (NO duplicar: citar la sesión dueña) y qué falta, con un mapa de
  dependencias y el orden de construcción que dé antes algo vendible.
- Precios y freemium coherentes entre líneas (base: hefesto-precios-rescate-20261129.md §8).
- Marca y mensaje: qué es Hefesto en una frase para una pyme chilena, y la página del portal que lo cuenta
  (la diseña portal-hefesto con parada para César).
- Riesgos: legales (licencias de terceros, Ley 21.719, Ley 19.496), operativos (un solo operador humano: César) y de
  capacidad (Xeon/Contabo).
Entregable: docs/superpowers/specs/2026-11-30-plataforma-unificada-design.md en hefesto-scaffold (worktree desde
origin/develop) + un diagrama simple. Parada con César: resumen de 15 líneas a dev-ec. Coordinar por mensaje con
dev-c3, dev-78, dev-2c, dev-75 y la sesión hefesto-servicios; no editar sus ramas.
Reglas de siempre: sin Co-Authored-By, sin credenciales, entidades sin mezclar (nada municipal), sin subir cupos.

AGREGADO (30-nov 02:15): César aprobó D1–D8 del spec de plataforma unificada (dev-e7, rama feature/plataforma-unificada-spec). D2 reemplaza el multi-tenant compartido del 14-nov: isla por cliente de pago. Razón social: pendiente de César.
