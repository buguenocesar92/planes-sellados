## Crítica de `sitios-puente-inverso`: no hay objeciones bloqueantes

Comparé el plan con el código del worktree y todas las referencias que cita coinciden:

- **Posición del llamado.** `astro-front/src/pages/index.astro:12` es `import CuposFundadores…`. La sección `#comparativa` abre en `:42` y cierra en `:65`, `:66` es la línea en blanco y `:67` es `<CuposFundadores />`. Las dos líneas nuevas caben donde el plan dice, y el `numstat` `2\t0` es correcto.
- **Destino del ancla.** `CuposFundadores.astro:29` abre con `<section id="cupos"`, así que la comprobación del HTML publicado tiene a dónde apuntar.
- **Botón que se copia.** La clase del botón secundario está en `Hero.astro:129`. El plan agrega `no-underline` porque el suyo es un `<a>` y no un `<button>`, y está bien.
- **Foco, borde y contraste.**
  - `global.css:289-291` define el foco de 3 px, y `--hf-focus` está en `:104`.
  - `global.css:44` documenta `--hf-border-3` con 3,79:1.
  - `global.css:253` define `scroll-padding-top: 5.5rem`, de modo que el salto a `#puente-sitios` no queda bajo la cabecera.
  - `Encabezado.astro:15` es la cabecera `sticky top-0`.
- **Pruebas y tipos.**
  - `vitest.config.ts:6` incluye `tests/**/*.test.ts`.
  - `tsconfig.typecheck.json:9` incluye `tests/**/*.ts`.
  - Los scripts `build`, `test` y `typecheck` de `astro-front/package.json:10-14` son los que el plan cita.
- **Rojo.** El test lee el componente dentro de cada `it`, así que sin componente fallan 3 tests sin romper la carga del archivo. El rojo que espera, `Tests 3 failed (3)`, es alcanzable.
- **Tests existentes que podrían chocar.**
  - `contratoVisual.test.ts:71-72` solo revisa rutas `/video`, `/fondos`, `/texturas`, `/og-image` y `/favicon`, así que la URL externa del enlace no lo rompe.
  - `politicaRed.test.ts` prueba la lógica del arnés y no recorre `src/`.
  - Un `<a href>` es navegación y no una petición a terceros, así que respeta la regla de la landing estática.
- **Spec.** `docs/superpowers/specs/2026-12-10-next-ia-sitios-design.md:751-753` es la fuente que cita el diagnóstico.
- **Seguridad.** El componente es estático, con un enlace fijo a un dominio propio, sin entrada de usuario ni secretos. No veo inyección, IDOR ni SSRF. El riesgo de publicar un enlace muerto ya queda en «Fuera de alcance» como prerrequisito de merge.
- **Tests débiles.** No veo tests que pasen con código malo:
  - El test de fuentes exige el `<h2>`, el texto literal, el `href` y la posición después del cierre de `#comparativa`.
  - El comando sobre `dist/index.html` comprueba lo mismo en el HTML ya construido.
  - La verificación final limita el diff de `astro-front` a esos tres archivos exactos.

### Observaciones menores (no cambian el veredicto)

1. **Aviso de carril.** `CLAUDE.md` §5 («Costura de carriles») pide coordinar con `sesion estado`/`sesion tomar`, y el plan solo usa `git status`. Como se construye en un worktree aparte y la precondición 4 confirma que `index.astro` es idéntico en las dos ramas, el riesgo real es solo un conflicto al hacer merge. Mejora opcional: agregar a la precondición `/home/cesar/Dev/scripts/sesion estado /home/cesar/Dev/personal/next-ia` y copiar su salida a `capturas/notas.md`. Si hay un marcador ajeno que menciona `astro-front`, escribir `bloqueo.md`.
2. **Colores en la salida del rojo.** El rojo depende de que Vitest imprima sin códigos ANSI. Con la salida capturada en `$(…)` no hay TTY y eso ya se cumple. Si alguna vez apareciera `FORCE_COLOR` en el entorno, el rojo saldría 0 y no se registraría, pero el error es seguro: no daría un falso rojo. Si se quiere blindar, anteponer `NO_COLOR=1` al `npm` del comando rojo.

CRITICA: SIN_OBJECIONES
