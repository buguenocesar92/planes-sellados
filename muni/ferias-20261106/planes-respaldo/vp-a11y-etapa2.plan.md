# Plan: correcciones de accesibilidad (WCAG 2.2 AA) de las pantallas de etapa 2

Worktree: `/home/cesar/Dev/muni/.worktrees/vp-integracion-front-20261106` (rama `release/ferias-front-20261106`,
después de `integracion-front` APROBADA). Especificación: `/home/cesar/Dev/reports/muni/ferias-20261106/a11y-etapa2/A/informe.md`
y `.../a11y-etapa2/B/informe.md` (hallazgos con archivo:línea de las ramas originales; ubícalos en la rama integrada).
Registra con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-a11y-etapa2 <N|final> [--rojo] '<cmd>'`.
Commits `git commit --only -- <rutas>`, español, sin atribución a IA. Decisión de diseño vigente: el panel NO tiene tema
oscuro (no agregues `dark:`; guarda `paletaGuarda.test.js`).

## Diagnóstico

Verificación en navegador real (7-nov): altas — foco perdido a `body` al guardar en equivalencias y sectores
(2.4.3; `EquivalenciasProcedencia.jsx:30,103`, `CatalogoSectores.jsx:253,256`) y en plantillas tras guardar; aviso
«Sectores guardados» por `Toast` sin región viva (4.1.3). Medias — anillo de foco ámbar 1,67:1 (`MatrizPrecios.jsx:11`)
y ~1,5:1 en `CopiarFeria.jsx` (~:32-35), borde de campos 1,48:1 (`CopiarFeria.jsx:36`) (1.4.11); objetivos táctiles bajo
24×24 (checkbox 10×10, chips 18 px, botones de fila 16×16 en usuarios) (2.5.8); `label` anidados con nombre accesible
duplicado; errores sin `aria-invalid`/`aria-describedby`. Funcional: botones de copiar plantilla habilitados para un
admin sin `gestion_ferias` (debe usar `permisos.js` y el patrón aria-disabled + motivo).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, son correcciones puntuales de marcado y estilos.

## Tarea 1 — Foco y anuncios

Tras guardar (éxito o error) el foco vuelve al botón que disparó la acción o a un encabezado/mensaje con `tabIndex=-1`;
el `Toast` (o el componente de aviso común) usa una región `role="status"`/`aria-live="polite"` siempre montada. Tests
unitarios con testing-library: tras guardar, `document.activeElement` no es `body`; el mensaje está dentro de la región viva.

## Tarea 2 — Contraste de foco y bordes, tamaño de objetivos

Anillo de foco con contraste ≥ 3:1 contra el fondo en matriz, copiar plantilla y demás controles nuevos (usa el token de
foco del panel si existe); bordes de campos ≥ 3:1; objetivos interactivos ≥ 24×24 (padding/área, sin cambiar el diseño).
Test: el test de paleta/contraste existente cubre los nuevos pares; agrega casos si faltan.

## Tarea 3 — Formularios y permisos

`label` sin anidar con nombre accesible único; errores con `aria-invalid="true"` y `aria-describedby` al texto del error;
botones de plantillas condicionados por `puede(perfil,'guardar_plantilla'|'crear_feria_desde_plantilla')` con el patrón
`aria-disabled` + motivo de `permisos.js`. Tests unitarios.

## Tarea 4 — Verificación final

`final`: `npm run test:unit`, build, `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`; y un recorrido
axe-core con Playwright de matriz, equivalencias, sectores, usuarios, plantillas y reportes en escritorio y móvil
(emulador con puertos propios y candado propio; `JAVA_TOOL_OPTIONS=-Xmx1g`): 0 violaciones serias/críticas.

## Fuera de alcance

Tema oscuro del panel; rediseño visual.

PLAN_LISTO
