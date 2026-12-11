# Plan · next-ia · el generador de assets valida la paleta y escapa el SVG

Repo: `/home/cesar/Dev/personal/next-ia` · rama `feature/minimax-landing-visual` · carril: `astro-front/`.

Hallazgo del revisor de seguridad automático (MEDIUM): el generador concatena
valores de `scripts/paleta.json` dentro de atributos XML sin validar. Un token
con `"` o `<` rompería el SVG y podría inyectar marcado (XSS almacenado).

## Diagnóstico

- `astro-front/scripts/generar-assets.py:54` carga la paleta y la usa tal cual.
- `astro-front/scripts/generar-assets.py:112-116, 133-166` interpola los hex
  (`fill="{PALETA['--hf-bg']}"`, `stroke="{color_capa}"`) dentro del SVG.
- `astro-front/scripts/generar-assets.py:56` (`color()`) convierte el hex a
  RGB: un token inválido revienta con un `ValueError` y un traceback, o peor,
  pasa de largo si no se usa en ese momento (`--hf-muted`).

## Patrones de diseño (Refactoring Guru)

**No.** Es una validación de entrada y un escapado de salida: no hay tres
casos concretos ni acoplamiento probado que justifique un patrón. Introducir
uno aquí sería *patternitis*.

## Tarea 1 · Validar la paleta y escapar el SVG (test primero)

**Archivos:** `astro-front/scripts/generar-assets.py` · `astro-front/tests/generadorAssets.test.ts`

**Tests de aceptación:**
1. Un token que no es `#rrggbb` aborta el generador (código distinto de cero,
   mensaje claro, sin traceback) y NO escribe ningún asset.
2. Con la paleta buena, el generador escribe los assets de siempre.
3. El SVG generado es XML bien formado (`xml.etree.ElementTree`).
4. El SVG generado es byte a byte el que está versionado.
5. Un valor hostil interpolado sale inerte: no abre etiquetas ni atributos.

**Comando de verificación:** `env -C astro-front npx vitest run tests/generadorAssets.test.ts`

## Fuera de alcance

- `filament-admin/` (otro carril) y los componentes de la landing.
- `scripts/generar-video.py`: no genera SVG (sólo vídeo); su paleta no llega
  a un XML.
- Cambiar el aspecto de los assets: el SVG generado tiene que salir igual.

PLAN_LISTO
