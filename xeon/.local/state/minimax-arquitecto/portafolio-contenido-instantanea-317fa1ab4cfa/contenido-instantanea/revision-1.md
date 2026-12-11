Revisión terminada: leí el plan, el diff completo, los fuentes y `verificacion.txt`. Hay tres correcciones menores; el resto cumple.

**Lo que cumple**
- Los seis archivos de `tests/contenido/` son idénticos a los del plan.
- Los conteos de `verificacion.txt` cuadran con los tests del diff (12 + 14 + 11 + 8 = 45).
- Las nueve verificaciones de la Tarea 5 están en el estado esperado. Las dos con `exit=1` inicial (5 por `TMPDIR` vacío, 7 por `src/env.d.ts`) se repitieron con `exit=0`.
- Tras el refactor final se repitieron los tests, los builds y los escáneres.
- El orden de comprobaciones de `verificar.ts` es el del plan y `JSON.parse` ocurre después de verificar la firma.
- El filtrado de esquemas en `markdown.ts` se aplica sobre el atributo ya normalizado, y el HTML crudo se escapa.
- `CasePage.astro` conserva el marcado y los estilos; el diff no crea ninguna clave ni instantánea dentro del repo.
- Acepto tres desvíos declarados: `resumen` con ambos idiomas nulos (lo exige el test del plan), el cambio de `src/env.d.ts` (lo exige la verificación 7) y la regla de `.gitignore`.

**Cambios pedidos**

1. `src/lib/contenido/esquema.ts:56` — `alt: EsquemaBilingue` acepta `{ es: null, en: null }`. El contrato exige al menos un idioma no nulo en todo campo bilingüe; la excepción que fuerza el test es solo `resumen`, y este desvío no está en el reporte. Corrección: `alt: BilingueConIdioma`, y ajustar el comentario de cabecera (líneas 7-9) para que la única excepción nombrada sea `resumen`. No tocar los tests del plan.

2. `src/lib/contenido/index.ts:9-10` y `src/env.d.ts:1-3` — el comentario afirma que «la clave pública no es un dato público y no debe llegar al cliente». Es falso y documenta mal el modelo de seguridad: lo que protege la firma es la clave privada, que nunca está en este repo. Corrección: decir que las variables son rutas del entorno de build, que se leen de `process.env` y por eso no llevan prefijo `PUBLIC_`.

3. `README.md:1-50` — se reescribió el archivo entero (título, tabla de comandos traducida, sección de documentación). El plan solo pedía documentar las tres variables y quitar `FILAMENT_API_*`. Corrección: restaurar el README de `d4e0a7e` y agregar únicamente la sección «Contenido del sitio» (variables, respaldo local, ejemplo con `scripts/instantanea-demo.mjs`, regla de rutas) y la fila `npm test`.

**Observaciones que no bloquean**
- `casosDesdeContenido` no rechaza slugs duplicados dentro de `casos`; dos casos con el mismo slug chocarían en la misma ruta. El plan no lo pide: es un hueco del contrato, para un plan posterior.
- `cargarInstantanea` vuelve a leer `contenido.json` después de verificar su hash. Es consecuencia de la firma que fijó el plan (`verificarInstantanea` devuelve solo el manifiesto) y el riesgo en build es bajo.
- La afirmación del reporte de que el HTML de los casos existentes no cambia (salvo el nombre del bundle CSS) no está respaldada en `verificacion.txt`; se comprobó fuera de `verificar.sh`.
- Los escáneres reportan «diff contra d5b123c252f6», distinto de la base `d4e0a7e` de esta revisión. No pude contrastar qué alcance cubrieron.

VEREDICTO: CAMBIOS
