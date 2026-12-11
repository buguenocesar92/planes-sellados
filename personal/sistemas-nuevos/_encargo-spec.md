# Encargo común: spec de diseño de un sistema nuevo de Hefesto (borrador con opciones por omisión)

Entidad HEFESTO. Trabajo de texto: no edites código, no corras suites ni docker, no hagas push, no leas .env.
Worktree: ~/ai-worktrees/hefesto-sistemas-nuevos-specs (rama feature/sistemas-nuevos-specs, base origin/develop a62d497a).

Entrada: el brief del sistema en ~/Dev/reports/personal/sistemas-nuevos/NN-<nombre>-brief.md (léelo entero), la spec
de piezas comunes ~/ai-worktrees/hefesto-piezas-comunes/docs/superpowers/specs/2026-12-01-nucleo-piezas-comunes-design.md
(@6783e35c; usa sus módulos y no redefinas sus tablas ni reglas), la plataforma unificada
~/ai-worktrees/hefesto-plataforma-unificada/docs/superpowers/specs/2026-11-30-plataforma-unificada-design.md (Central,
Derechos, planes) y, si tu sistema se apoya en otro (Cobra, Caja, Karin, Vuelve), su brief.

César todavía NO respondió las preguntas del brief. Regla: en cada pregunta abierta toma como valor por omisión la
recomendación del brief, y si hay una opción más conservadora (menos datos personales, menos integración externa, menos
alcance, sin mover dinero ajeno), usa la conservadora. Márcalo como «Por omisión (pendiente de César, pregunta N)», para
que cambiar la respuesta sea editar una línea. Nada del diseño puede depender de una respuesta distinta sin decirlo.

Escribe docs/superpowers/specs/2026-12-01-<slug>-design.md con estas secciones:
1. Intención y porqué; objetivos, no-objetivos y anti-objetivos.
2. Restricciones legales verificadas (cita lo que el brief verificó, con URL; no reinventes).
3. Enfoques considerados (2–3) y el elegido, con porqué.
4. Diseño: módulo `presets/modulos/<slug>/`, prefijo de tablas, namespace `Hefesto\Modulos\<Nombre>\`; modelo de datos
   (solo tablas propias); máquinas de estado (`hefesto.statemachine/v1`); reglas de negocio numeradas; integración con
   piezas comunes y con otros sistemas (eventos, puertos); Central/Derechos (qué plan o complemento lo habilita).
5. Roles y permisos por tenant (slugs de U2: dueno, encargado, operador… o los que correspondan) con tests de IDOR y de
   aislamiento entre tenants; un TEST DE CONTRATO que falle si una transición sensible no queda atada a un usuario
   autenticado con permiso y registrada en la auditoría.
6. Pantallas: paneles Filament; app pública Inertia+React con el kit hefesto-laravel-ui. Lista de pantallas y estados;
   toda pantalla nueva de app pública lleva parada con César antes de construir (decláralo).
7. Ley 21.719 (rige desde 15-oct-2027 por Ley 21.855; se diseña con su estándar): base de licitud por tratamiento,
   minimización, cifrado (EncryptedSeguro) de PII, registro de tratamiento, exportación y supresión ARCOP, plazos de
   conservación.
8. Seguridad: SSRF, IDOR, inyección, CSRF/throttle, webhooks firmados si aplica; el cliente nunca decide hosts.
9. Tests de aceptación en Pest, con el código de cada test escrito completo (no solo nombres).
10. Plan de carriles ordenado (cada carril = un plan sellado futuro), con dependencias bloqueantes.
11. Fuera de alcance.
12. Decisiones abiertas para César: las preguntas del brief con el valor por omisión que usaste.

Extensión orientativa: 400–700 líneas. Español claro; código y nombres en inglés.
Commit: `git -C ~/ai-worktrees/hefesto-sistemas-nuevos-specs add docs/superpowers/specs/<archivo> && git -C ~/ai-worktrees/hefesto-sistemas-nuevos-specs commit --only -m "docs(spec): <sistema>, borrador con opciones por omisión" -- docs/superpowers/specs/<archivo>`.
Otros agentes commitean en el mismo worktree: si git dice index.lock, espera 10 s y reintenta. Sin Co-Authored-By ni
ninguna atribución a IA. Toca solo tu archivo.
Devuelve ≤12 líneas: SHA, las decisiones por omisión que tomaste y todo lo del brief que resultó incoherente al diseñar.

## Agregado (orden de César vía dev-8a, 1-dic noche): «nivel mundial»
Sección obligatoria 13. «Comparación con los mejores del rubro»: 3–5 productos líderes (mundiales y chilenos), con
evidencia y URL de cada afirmación (documentación, página de precios, changelog). Tabla de capacidades: qué tienen
ellos, qué tiene esta spec y qué le falta a cada uno. Cierra con «Qué nos hace mejores» (concreto y verificable) y
«Mejoras para después del MVP» en una lista priorizada. Lo que amplíe el alcance del MVP NO entra en la spec: queda
listado como propuesta para César. Lo que no verifiques va como «no lo sé».
