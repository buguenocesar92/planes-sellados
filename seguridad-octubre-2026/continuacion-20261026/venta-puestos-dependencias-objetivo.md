# Objetivo para el arquitecto: dependencias de venta-puestos

Fecha: 2026-10-26. Investigación de Codex, solo lectura del código. Constructor solicitado: MiniMax con subagentes reales. No se creó worktree, no se modificó código ni se lanzó otro constructor.

## Resultado solicitado

Actualizar las dependencias vulnerables de `app/` en una rama aislada de `muni-graneros/venta-puestos`, manteniendo el sitio estático de Firebase Hosting, sus temas y formulario embebido y ambas exportaciones de PDF. Resolver también las dependencias transitivas afectadas que suban con el conjunto compatible; conservar versiones concretas y un lockfile reproducible. No ejecutar `npm audit fix --force`, `--legacy-peer-deps` ni desactivar auditorías para declarar éxito.

## Diagnóstico comprobado

La referencia de esta investigación es `origin/main=9dfddc5`. La rama `feature/claude-sacar-rescate` contiene un cambio separado de documentación y evidencia; NO debe recibir cambios de dependencias. Su HEAD avanzó a `5ef90f794fed31c0f41e7f7eed3bc02c33196c0c` durante la investigación. El checkout principal está en `feature/actualizacion-8-diciembre`; no cambiarle la rama ni el árbol. Existe además el PR draft #6 `feature/minimax-hardening-deploy`, que modifica package.json/lock/config pero conserva las versiones vulnerables: tampoco usarlo como base ni pisar sus cambios.

- `app/package.json:14-16`: `@astrojs/react=4.4.1`, `@astrojs/tailwind=6.0.2`, `astro=5.15.3`.
- `app/package.json:19-21`: `firebase=12.5.0`, `html2canvas=1.4.1`, `jspdf=3.0.3`.
- `app/package.json:33-38`: overrides fijos `dompurify=3.3.0` y `rollup=4.52.5`; `canvg`, `core-js` y `@kurkle/color` también están fijados: no actualizarlos sin necesidad comprobada.
- `app/package-lock.json:2913`, `:3760`, `:4657`: entradas de Astro, DOMPurify y jsPDF.
- `reports/seguridad-octubre-2026/cve/venta-puestos_app-node.json`: auditoría guardada con 21 paquetes vulnerables (2 críticos, 15 altos, 4 moderados). Es una fotografía; refrescar severidades y versiones antes de sellar.
- `reports/seguridad-octubre-2026/cve/INVENTARIO.md:17-25`: mínimos deducidos entonces: jsPDF >4.2.0, Astro >=7.3.2, DOMPurify >=3.4.17, Rollup >=4.59.0, Sharp >=0.35.5, Zod >=4.6.6 y grpc-js >=1.13.6.
- La integración actual `@astrojs/tailwind` declara compatibilidad con Astro 3/4/5, no con Astro 7. Un salto mayor requiere una ruta de Tailwind 3 comprobada, sin instalar con peers inválidos ni migrar los estilos a Tailwind 4 por conveniencia.
- Node activo: `v22.23.2`; npm `10.9.8`. Hay Node 22.23.1, 22.23.2 y 24.22.0 instalados. No actualizar ni cambiar el Node global ni el workflow dentro de este trabajo.

## Contratos que deben preservarse

1. `app/astro.config.mjs:61-64`: `output: "static"`. Mantener la integración React y la conducta de la guarda de emuladores (`:38-58`). Tailwind no debe inyectar una segunda copia de preflight (`applyBaseStyles: false` en la integración actual).
2. `app/tailwind.config.mjs:9`, `:13-19`, `:79-123`: conservar escaneo de `.astro/.jsx`, modo oscuro por `data-modo`, colores `primario`, radio y utilidades propias. `app/src/styles/global.css:11-13` ya incluye las tres directivas de Tailwind.
3. `app/src/components/VoucherModal.jsx:450-470`: importación nombrada `jsPDF`, `html2canvas` del comprobante a PNG, `addImage`, tamaño A4 y `save` con el nombre actual. Verificar resultado PDF real y la imagen, no solamente que un mock haya sido llamado.
4. `app/src/components/Dashboard.jsx:2367-2383`: importación `default` de jsPDF, `text` y `save` del resumen. Verificar compatibilidad real de esa exportación, el contenido PDF y el nombre esperado.
5. La compilación con emuladores debe producir al menos `dist/index.html` y `dist/inscripcion/index.html`. No contactar Firebase productivo en pruebas.
6. La base tiene 8 fallos unitarios heredados en `componentesCodigoAutorizacion.test.js` y `hookCodigoAutorizacion.test.js` (54 pasan). La evidencia comparada contra `9dfddc5` está en `sacar-rescate/.superpowers/minimax/sacar-rescate/verificacion.txt`. Registrar su baseline y exigir ausencia de fallos nuevos; no decir que la suite está verde ni arreglar esa funcionalidad por fuera del alcance.

## Fuentes primarias consultadas

- [jsPDF: HTML Injection in output methods](https://github.com/parallax/jsPDF/security/advisories/GHSA-wfv2-pwc8-crg5): afecta <=4.2.0; parche >=4.2.1. El uso actual `save` no prueba explotabilidad por los overloads de `output`; la actualización elimina la dependencia vulnerable.
- [Astro: RCE through AVIF image optimization](https://github.com/withastro/astro/security/advisories/GHSA-26w7-cxv4-gfx2): afecta <7.2.8; parche 7.2.8 con Sharp 0.35.4. La exposición depende de procesar AVIF no confiable. El sitio es estático; el riesgo de esta ruta corresponde al build.
- [DOMPurify: detached subtree in IN_PLACE hooks](https://github.com/cure53/DOMPurify/security/advisories/GHSA-mrv2-3pqr-j5jr): parche 3.4.17. El upstream consultado lo clasifica LOW y la auditoría guardada HIGH: conservar la fuente/fecha y refrescar, sin presentar la severidad histórica como dato vigente.
- npm registry: consultas versionadas completadas con escalación de red tras `EAI_AGAIN`. Astro 7.3.2 y React integration 7.0.0 admiten Node >=22.12.0; Vite 8.3.0 y plugin-react 6.1.1 admiten el mismo Node 22. Astro latest 7.4.2 y React integration latest 7.1.1 exigen >=22.23.4, superior al Node activo. El plan concreto contiene la matriz completa y el gate estricto de instalación/auditoría. Se comprobaron también `dist.integrity` de Astro, su integración y Vite.

El orquestador asignó después el worktree `/home/cesar/Dev/muni/.worktrees/continuacion-20261026-venta-dependencias`, rama `hotfix/codex-dependencias-20261026`, slug `venta-dependencias-20261026`. La especificación implementable está en `venta-puestos-dependencias-plan.md`. Este agente solo escribió ambos documentos; no creó ni modificó ese worktree.

## Trabajo paralelo de MiniMax

Un coordinador y hasta tres subagentes reales, según memoria y slots. Responsabilidades disjuntas:

- A: investigación de versiones/advisories/engines/peers; solo su reporte auxiliar.
- B: pruebas de aceptación ejecutables de ambas rutas PDF y del build estático; solo archivos nuevos de pruebas que el plan asigne. No tocar manifest/lock/config.
- C: análisis y propuesta concreta de migración Astro/Tailwind; solo su reporte auxiliar hasta que el coordinador acepte la propuesta.
- Coordinador: único escritor de `package.json`, `package-lock.json` y configuración Astro/PostCSS; integra resultados, ejecuta `npm install`/`npm ci` secuencialmente y hace commits locales por tarea.

Los subagentes no deben correr instalaciones en paralelo dentro del mismo árbol ni compartir el lockfile como archivo de edición. Registrar sus identificadores reales y resultados en `verificacion.txt`; no fingir subagentes mediante párrafos rotulados.

## Verificación y límites

Exigir `npm ci` limpio, `npm ls` coherente sin peers inválidos, auditorías actualizadas completas y `--omit=dev`, PDFs reales y build estático. Objetivo: cero hallazgos critical/high en ambos inventarios; documentar lo restante con fuente y alcance. Registrar los exit codes verdaderos con `pipefail`/`PIPESTATUS`, incluida la suite heredada. Ejecutar los escáneres del flujo antes de la revisión arquitectónica. No introducir patrones de diseño: no existe aquí un diagnóstico de tres casos o un acoplamiento que justifique uno.

Fuera de alcance: `rescate/`, `docs/re` y sus valores originales, tag de evidencia, allowlists, `.gitleaksignore`, `.env*`, SOPS, credenciales y proyectos Firebase, Node/nvm del host, CI, otros worktrees, pushes, merges y despliegues. Si alguna dependencia solo puede corregirse violando estas restricciones, dejar un bloqueo específico con metadatos verificables y volver al arquitecto.

## Estado y gate de Strix, separado de este plan

`sacar-rescate` tiene commit T3 `5ef90f7`: el documento quedó redactado. La verificación del constructor registra un export de 122 archivos con gitleaks sin hallazgos, `rescate/` ausente y 43 archivos conservados en el tag local. Falta que el arquitecto revise esta ronda y dé salida 0.

Antes de Strix: revisión aprobada, export/staging exacto sanitizado comprobado con gitleaks, ausencia de residuos con la clave y selección explícita de la rama limpia. `strix/campana-claude.sh venta-puestos` escanea el checkout principal, no ese worktree: no sirve tal cual. Mantener `strix-guard`, las protecciones y el presupuesto ya autorizado. Publicar rama/tag/PR solo tras revisión; no duplicar el proceso de rescate que ya está activo.
