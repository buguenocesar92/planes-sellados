**Revisión de sitio-portal-seo, ronda 1: queda un cambio pendiente, una evidencia que falta en `verificacion.txt`.**

Lo que revisé:
- **Tests de aceptación.** `scripts/test-sin-dominio-kraftdo.cjs`, `scripts/test-portada-proximamente.cjs` y `scripts/test-seo.cjs` son idénticos al plan, línea por línea. Las salidas en rojo y en verde de las tareas 1, 2 y 3 coinciden con lo que el plan espera.
- **Tarea 1.** `content/kraftdo.json` deja `website` y `platform` vacíos y conserva Instagram. `src/components/studio/KraftdoPage.astro:139,353,358` muestra esos enlaces solo si la URL existe, y el texto del párrafo pasó a «Descubre KraftDo.». `t1.py` quita solo el bloque `kraftdo-links`.
- **Tarea 2.** `t2.py` hace todos los reemplazos de los pasos 1 al 3h y comprueba que cada cadena aparezca una sola vez. El diálogo de acceso se reemplazó por el evento `hefesto-open-client-demo`, el botón «Próximamente» quedó sin color ni opacidad y el diccionario tiene las tres entradas nuevas. `scripts/test-unified.cjs:6-8` cumple el paso 0 y el paso 4: la línea de legales es la del carril `exposicion-interna`, y los tres scripts reescritos solo se exigen por su `id`.
- **Tarea 3.** `astro.config.mjs`, `scripts/seo-postbuild.mjs`, `public/robots.txt` y `package.json` cumplen el plan. `dist/sitemap-0.xml` tiene 70 `<loc>`, con los 6 legales y `/plantillas/`.
- **Alcance.** Los commits incluyen solo las rutas permitidas: nada de Ordenia, `_astro`, `plantillas` ni de los archivos del carril `exposicion-interna`.
- **Seguridad.** No encontré secretos, SSRF, inyección ni IDOR. El sitemap se arma desde un directorio local y desde una constante fija.

No ejecuté comandos (el subagente tampoco tenía Bash). Por eso no comprobé que `dist/sitemap.xml` sea idéntico byte a byte a `dist/sitemap-index.xml`, aunque al leerlos el texto coincide; tampoco medí la diferencia de `studio-fragments.json` contra la base ni contrasté con git los conteos de la guarda kraftdo. Esos puntos quedan respaldados solo por los tests y por los scripts `t1.py` y `t2.py`.

**Cambios**

1. `.superpowers/minimax/sitio-portal-seo/verificacion.txt` (sección `tarea=final`, después del build de las 21:36:45): falta la evidencia que pide el plan en «Verificación final» (`plan.md:374-375`), que es `git status --short dist public` después del build final. Sin esa salida no se puede saber si el último build cambió algún archivo permitido sin commitear: `dist/index.html`, `dist/sitemap-0.xml`, `dist/sitemap.xml`, `dist/robots.txt` o los HTML de kraftdo.
   - **Corrección:** correr `~/bin/carga-segura sitio-portal-seo -- npm run build` y luego `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sitio-portal-seo final 'git status --short dist public'`, sin restaurar antes.
   - **Resultado esperado:** solo la deriva ya anotada (48 `dist/rubros/*/index.html` y 8 `dist/soluciones/*/index.html`).
   - Si aparece otro archivo permitido, commitearlo con `git commit --only`. Recién después restaurar la deriva con `git checkout -- dist/rubros dist/soluciones`.

Dos observaciones que no bloquean:
- El plan pedía anotar la línea base y la deriva en `bloqueo.md`, pero quedaron en `.superpowers/minimax/sitio-portal-seo/notas-construccion.md`. El contenido está; solo cambia el archivo.
- `universal-pattern-detector` reporta «0 archivos analizados» y `red-team-fuzzer` reporta 17. Parece un tema de alcance de la herramienta, no del cambio.

VEREDICTO: CAMBIOS
