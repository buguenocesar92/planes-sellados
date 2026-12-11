# hefesto-scaffold · servicios gestionados — spec v2 (con el agregado de César de 01:45), parada con César (30-nov)

Resumen para dev-ec (15 líneas). Solo lectura: nada de docker, suites ni builds.
1. Spec: ~/ai-worktrees/hefesto-scaffold-servicios-gestionados/docs/superpowers/specs/2026-11-30-servicios-gestionados-design.md, rama feature/servicios-gestionados-spec @ c66d4121 (desde origin/develop), sin push ni plan sellado.
2. No se archiva ninguno. Tres niveles: 9 destacados + Kopia/Kuma de infraestructura; «catálogo» 23 kits livianos; «a pedido» 18 kits pesados o con condición, más los Odoo Community. Activación bajo demanda: sin contrato no hay instancia ni imagen descargada (costo ocioso cero).
3. Fuera hasta tener confirmación escrita (solo 3, con URL upstream en §5.3): draw.io (README: «test version», marca con permiso), Dify (licencia propia, cláusula multi-inquilino ambigua), LibreDTE (términos propios, solo beta; R2 ya va por proveedor).
4. Licencias de ~60 proyectos verificadas hoy contra upstream: servicios-gestionados-upstream-20261130.md y lotes 1 y 2. Todas las demás permiten el servicio sin modificar código.
5. Hallazgos: el kit de SigNoz usa la imagen Enterprise (cambiar a signoz-community antes de ofrecer); File Browser está archivado y sin parches; 10 proyectos restringen su marca en nombre o dominio (Mautic incluso en subdominios); Rallly pide clave de licencia por instancia; casi todos los kits están atrás de upstream.
6. Regla: sin parches a código ajeno, sin marca blanca, solo ediciones libres (lista cerrada de imágenes), nombre comercial propio y subdominio opaco sin el nombre del software.
7. OIDC real en 4 de los 9 destacados; Chatwoot por enlace de sesión; el resto con cuenta propia creada por la orden de alta. El emisor OIDC lo pone la plataforma unificada (dev-e7).
8. Arquitectura alineada con la plataforma unificada: órdenes de alta, agente por nodo con preparar/aplicar/verificar/suspender/retirar; el núcleo nunca llama a la infraestructura. Una isla por organización, un compose por servicio.
9. Mora: día 0 se apaga y libera memoria; día 30 se archiva en respaldo frío fuera del nodo; día 90 se borra con avisos.
10. Escalado (§7.9): nodo = VPS de 48 GB (~37 GB reservables); se contrata otro al 70 % de reserva y al 80 % las altas van a lista de espera; una organización vive entera en un nodo; mover = respaldo → restauración → cambio de CNAME; respaldo y sondeo comunes fuera de los nodos. Costo por nodo ~$44.000 al mes (se paga con 3 Agendas).
11. Catálogo público (§7.10): fuente JSON del núcleo con estado calculado (disponible / piloto / a pedido / próximamente / lista de espera); «disponible» exige licencia verificada, restauración probada, vía ARCOP, retiro probado y capacidad. Si la fuente está vieja, el portal muestra «a pedido». Ojo: el repo hefesto-portal hoy es Laravel + React, no Astro.
12. Lo gratis no crea instancias: demostración compartida de solo lectura por destacado (reemplaza la prueba de 14 días de la v1).
13. Ley 21.719: conector ARCOP por servicio; datos personales de los 44 restantes quedaron inferidos y se verifican antes de pasar a «disponible».
14. Precios, piloto (Agenda + Boletines) y 12 criterios de «listo para vender»: sin cambios. La medición real de RAM/CPU/disco queda como carril S10, por carga-segura.
15. Decisiones de César (§13): las 8 de antes. Nuevas que salen del agregado: confirmar el reparto catálogo / a pedido y si se piden las confirmaciones escritas de draw.io, Dify y Nextcloud.
