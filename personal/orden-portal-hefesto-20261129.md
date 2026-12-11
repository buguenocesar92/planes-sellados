César, 29-nov (vía coordinador). Entidad: HEFESTO (cuenta personal buguenocesar92). Repo: /home/cesar/Dev/personal/hefesto-portal
(sitio público hefesto.studio; textos en lang/es/sitio.php, test tests/Feature/Sitio/SitioStudioTest.php). Trabaja en un
worktree propio bajo ~/ai-worktrees/ desde origin/develop. Roles: ~/Dev/reports/personal/orden-roles-20261129.md.
Flujo: superpowers:brainstorming → spec → plan sellado → construcción → revisión. Skill blade-livewire-design (landing
en Blade). WCAG 2.2 AA obligatorio. Todo lo pesado por ~/bin/carga-segura.

Captura de referencia de la página actual: /home/cesar/Dev/screencapture-hefesto-studio-cl-2026-11-29-11_55_29.png.

1. Defectos visibles (verifícalos en vivo con chrome-devtools/playwright antes de corregir: pueden ser de la captura):
   - El bloque «IA aplicada al desarrollo / Más capacidad para construir» aparece DUPLICADO.
   - «Buenas preguntas. Respuestas claras.» se corta y se superpone.
   - En «Las herramientas detrás de tus soluciones» las tarjetas 05–08 quedan atenuadas y se pisan (Datos y rendimiento
     tapa sus etiquetas): animación de aparición atascada o z-index.
   - En «05.1 El siguiente paso: conectar» la fila superior de tarjetas sale cortada.
   - Texto gris pequeño sobre fondo oscuro: medir contraste (4.5:1) en claro y oscuro y corregir.
2. Contenido: el sitio no muestra lo que Hefesto ya construye. Propón (spec) e implementa:
   - Sección «Productos» con los sistemas reales del núcleo (Calify, Ordenia, Recordatorios, Signudoc, panel ARCOP
     Ley 21.719, POS, Cotizador, Public Lead Finder), cada uno con estado honesto (en producción / piloto / en
     desarrollo). Lee ~/.config/strix-revisor/hefesto.txt y las fichas de la bóveda (01-Hefesto-Studio) para no inventar.
   - Sección «De la idea a producción»: requerimientos → MVP → graduación a producción, con lo que ya existe (scaffold,
     Studio, CI/CD propio, revisiones de seguridad automáticas, accesibilidad WCAG, respaldos cifrados, monitoreo).
     Sin cifras ni promesas que no se puedan sostener.
   - ARCOP / Ley 21.719 como oferta destacada (la ley entra en vigor el 1-dic-2026), sin prometer cumplimiento.
   - «KraftDo» aparece como «primer cliente»: la empresa ya no usa ese nombre. NO lo cambies tú: déjalo anotado como
     pregunta para César en el spec.
3. PARADA OBLIGATORIA: antes de integrar, deja capturas escritorio/móvil y claro/oscuro de la rama y avisa a César
   (avisar-telegram "hefesto-portal: rediseño listo para revisar") y al coordinador. No fusiones a main.
Sin atribución a IA. No leas .env. Nunca gh auth switch.
