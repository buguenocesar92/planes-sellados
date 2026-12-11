# Encargo común: brief de brainstorming de un sistema nuevo de Hefesto (1-dic)

Entidad HEFESTO solamente (nunca muni ni muni-kit). Trabajo de LECTURA e investigación: no edites ningún repo, no
hagas commit ni push, no corras suites, docker ni nada pesado (el Xeon está en memoria crítica). No leas .env.

Fuentes de entrada:
- Ficha del sistema en ~/Dev/reports/personal/hefesto-sistemas-nuevos-propuesta-20261201.md (§2, tu número) y sus §0, §4, §5.
- Plataforma unificada: ~/ai-worktrees/hefesto-plataforma-unificada/docs/superpowers/specs/2026-11-30-plataforma-unificada-design.md
  (Central, Derechos/Entitlements, planes, catálogo, paquetes) y su anexo de contratos.
- Piezas reutilizables del núcleo: ~/Dev/reports/personal/orden-hefesto-expansion-20261201.md §1 punto 0 (Clientes con
  RUT y PII cifrada, máquinas de estado, importador, catálogo con IVA, pagos y caja, inventario, agenda, PDF) y el repo
  ~/Dev/personal/hefesto-scaffold (usa codebase-memory primero: search_graph / get_architecture; si no está indexado,
  grep acotado). Specs de R1 cobro (~/ai-worktrees/hefesto-cobro-dte-spec/docs/superpowers/specs/), U2 equipo
  (~/ai-worktrees/hefesto-u2-u6-spec/docs/superpowers/specs/) y requerimientos (~/ai-worktrees/hefesto-req-spec/...).

Qué hacer:
1. Verificar con FUENTE OFICIAL (bcn.cl, dt.gob.cl, sii.cl, chilecompra.cl / api.mercadopublico.cl, cmfchile.cl,
   suseso.cl, sag.gob.cl, etc.) cada punto marcado [verificar] en la ficha y cada norma que la ficha cite. Para cada
   una: texto vigente resumido, URL, fecha de consulta, y si cambia el diseño. Si no lo encuentras, dilo.
2. Investigación de mercado mínima: competidores REALES que operan en Chile en ese rubro (con URL), precio público si
   lo hay, y disponibilidad real de las API que el sistema necesitaría (documentación oficial, autenticación, costo).
   Nada inventado: lo que no verifiques va como «no lo sé».
3. Mapa de reutilización: qué piezas del núcleo/R1/R2/R7/R8/U2/Central usa, con archivo o spec:línea cuando exista, y
   qué es nuevo de verdad.
4. Brief de brainstorming (para la parada con César), en español claro, ≤ 2 páginas:
   - «Lo que entiendo»: qué es, para quién y por qué, en 4–6 líneas.
   - Hallazgos que cambian el diseño (legal, mercado, API), en viñetas cortas.
   - Las 3–5 preguntas para César que de verdad cambian lo que se construye, cada una con las opciones concretas, qué
     intercambia cada una y cuál recomiendas y por qué. Nada que el repo o la propuesta ya respondan.
   - Enfoques de construcción (2–3) con el recomendado.
   - MVP vendible propuesto (alcance mínimo), lo que queda fuera, y riesgos legales con su mitigación (Ley 21.719 siempre).
   - Tamaño estimado y dependencias bloqueantes (qué R/U/pieza común debe existir antes).

Entrega: escribe el brief en ~/Dev/reports/personal/sistemas-nuevos/<NN>-<nombre>-brief.md y devuelve un resumen de
≤ 15 líneas con las preguntas para César y cualquier hallazgo que invalide la ficha.

## Agregado 1-dic noche
- Spec de piezas comunes del núcleo (P1 Clientes, etc.): ~/ai-worktrees/hefesto-piezas-comunes/docs/superpowers/specs/2026-12-01-nucleo-piezas-comunes-design.md. Úsala para el mapa de reutilización con sus identificadores (P1…).
- Ya verificado en otros briefs, NO lo repitas: Ley 21.719 rige desde 15-oct-2027 (Ley 21.855, DO 23-nov-2026); el SII no tiene API oficial del RCV (solo CSV); Fintoc Movements exige claves bancarias del cliente y precio no público; finanzas abiertas CMF (NCG 569) no llega a empresas antes de mediados de 2028; `presets/modulos/` no existe aún en develop; R7 WhatsApp sigue en rama y la decisión de Studio es que Hefesto no inicia conversaciones de marketing por WhatsApp; D8b (razón social) bloquea Apple/Meta.
- Formato y extensión: como ~/Dev/reports/personal/sistemas-nuevos/01-cobra-brief.md. Lee los briefs 01–05 si tu sistema reutiliza Cobra, Caja, Karin o Vuelve.
