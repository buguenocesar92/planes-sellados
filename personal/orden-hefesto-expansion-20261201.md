César, 1-dic ~17:30 (vía dev-ec, decidido con banderas). Entidad: HEFESTO. Coordinador del reparto: dev-8d.
Roles: Opus 5.5 arquitecto, MiniMax construye (si da unrecognized_model, sonnet headless), Antigravity critica (hoy
sin autenticar: Opus, y se anota en el PR), Codex revisa, Copilot review. Máxima cantidad de subagentes en el trabajo
de LECTURA, specs y auditoría (casi no usa RAM). Lo pesado va por carga-segura, dentro del tope de carriles de Hefesto
y con la guarda de ≥8 GB y carga ≤30. La prioridad de CI y máquina sigue siendo seguridad → inventario → Hefesto.

## 1. Portar los MVP al núcleo (hefesto-scaffold)
Inventario: ~/Dev/reports/personal/mvp-a-nucleo-inventario-20261201.md (A 11 · B 55 · C 0 · D 17).
- B (software libre empaquetado) → servicios gestionados (dev-34). No se copia código AGPL/GPL al núcleo.
- D → se archiva. No se borra nada sin respaldo.
- A (código propio) → se porta COMPLETO como módulos del núcleo, en este orden:
  0) piezas comunes: Clientes (RUT y PII cifrada), máquinas de estado, importador «estado JSON → tablas»;
     después catálogo con IVA, pagos y caja, inventario, agenda y PDF. Reutiliza el crate hefesto-chile,
     hefesto-statemachine, hefesto-crypto, Persona y la auditoría;
  1) cotizaciones → 2) POS (desde ~/Dev/personal/hefesto-pos) → 3) reservas → 4) taller → 5) veterinaria (Laravel,
  usar scaffold import / PR #141; el front se rehace en Inertia+React) → 6) arriendos → 7) mantenciones y
  distribuidora → 8) soporte. Lead finder (desde ~/Dev/personal/hefesto-lead-finder) va en un carril Python
  paralelo, con base de licitud (Ley 21.719). Probanza → módulo Cumplimiento. Studio → portal Astro.
- Cada módulo: spec → plan sellado → TDD; Ley 21.719 (cifrado, registro de tratamiento, exportación y supresión);
  front de la app pública en Inertia+React con el kit de hefesto-laravel-ui; pantallas nuevas con parada con César.
- Cuidado: facturacion-chile-libredte tiene 24 archivos sin commitear: no mover esa carpeta.

## 2. Sistemas nuevos (todos aprobados)
Propuesta: ~/Dev/reports/personal/hefesto-sistemas-nuevos-propuesta-20261201.md. Orden:
Cobra → Karin → Licita → Caja → Vuelve → Comunidad → Prevención → Campo → Turismo → Remuneraciones (esta última
solo con un validador laboral externo antes de venderla). Cada uno: brainstorming → spec con parada con César →
plan → construcción. Reutilizan las piezas comunes del punto 1.

## 3. Más trabajo con tokens (aprobado)
a) Auditorías de los ~30 repos de Hefesto: seguridad (IDOR, SSRF, inyección), WCAG 2.2 AA y rendimiento. Cada
   hallazgo se convierte en un carril con su test que lo reproduce.
b) Pruebas faltantes: contrato, mutación en el núcleo, E2E de los flujos críticos (cobro, MFA, islas).
c) Diseños en Claude Code Design (canvas sobre Hefesto UI) del portal, «Mi Hefesto», las landings por producto y el
   POS, con parada con César.
d) Docs: manuales de usuario (skill catalogo-funcional), guías de venta, guiones de video y bóveda al día
   (obsidian:sync).

## Decisiones de hoy que aplican
- Mora: si paga entre el día 30 y el 60, se cobra solo desde que vuelve, sin el período impago.
- Lead finder: deploy/prueba.env sale del árbol (.gitignore + .env.example) y se rota todo lo que sea real. César
  carga los valores nuevos con sops.
- Kit UI: densidad global acotada a una lista cerrada (tablas, listas, formularios; nunca navegación ni
  botones), con piso táctil y sin height fija.
