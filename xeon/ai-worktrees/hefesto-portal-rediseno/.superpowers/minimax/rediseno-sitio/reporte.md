# Rediseño del sitio público — entrega

Plan: `.superpowers/minimax/rediseno-sitio/plan.md` · Rama `feature/rediseno-sitio` ·
Base de la revisión `02db203`.

## Qué se hizo

| Tarea | Qué quedó | Commit |
|---|---|---|
| 1 | El keyframe `hs-aparecer` solo desplaza: nada queda atenuado por estar fuera del visor | `1953d62` |
| 2 | Sección **Productos** (ocho sistemas, estado escrito) + enlace «Productos» en la cabecera | `01ef2b5` |
| 3 | Sección **ARCOP / Ley 21.719** como oferta destacada, sin prometer cumplimiento | `f5e88d0` |
| 4 | Sección **De la idea a producción** (3 etapas, 7 piezas) y numeración correlativa de secciones | `65e0e67` |

Commiteado aparte, ajeno al rediseño: `07746c5` (assets publicados de Filament, que seguían
en 5.10.1 mientras `composer.lock` ya fijaba v5.11.0; los archivos del worktree son idénticos
byte a byte a `vendor/filament/*/dist`).

## Verificaciones (salida real en `verificacion.txt`)

- Tarea 1 en rojo primero: 11 fallos / 1 pasa antes del código; el keyframe en verde después.
- `tests/Feature/Sitio` completo: **90 pasan, 744 aserciones**.
- PHPStan nivel 8: **sin errores** (504 archivos).
- `pint --dirty`: **passed**, sin cambios pendientes.
- `npm run build`: **compila**.
- `red-team-fuzzer .`: **0 alto, 0 medio** (salida 0).
- `universal-pattern-detector --with-semgrep .`: **salida 0**. Los dos únicos hallazgos sobre
  archivos de esta rama son `BAJO` «Large Class» sobre `lang/{es,en}/sitio.php`: es un array de
  traducciones, y el repo exige que ambos archivos tengan exactamente las mismas claves
  (`SitioStudioTest`), así que partirlo rompería la convención. El resto de los hallazgos son
  de `public/js/filament/**`, que no es código de este repo.
- Compuerta de entrega (`comprobar-entrega.sh`): **sin motivos**.

## Comprobaciones en el navegador (no pedidas por el plan, pero el criterio lo exige)

- La navegación de escritorio **no se desborda** con el enlace nuevo: medido a 1440, 1280,
  1150, 1024 y 1001 px, en `/` y `/en` (`.desktop-nav` sin scroll horizontal, sin desborde global).
- Contraste de los textos nuevos, calculado con los tokens reales: **≥ 4,5:1** en claro y en
  oscuro (estado 15,0:1; rubro y descripción 5,75:1; signo del estado 5,88:1; texto de ARCOP
  5,99:1; número de etapa 5,88:1). El borde de las tarjetas usa `--hs-linea`, el mismo criterio
  que `.stack-card` y `.integration-card` de todo el sitio.
- Los estados de cada tarjeta quedan alineados dentro de la fila (medido: las cuatro alturas
  de la fila coinciden al píxel).

## Decisiones que conviene que revise el arquitecto

1. **Numeración de `/estudio` y `/precios`.** El plan pedía revisar que no quedaran rotas. En
   vez de «01» en cada página, se conservó la intención del diseño original (la etiqueta es el
   número de la sección dentro del sitio): `/estudio` muestra **05** y `/precios** muestra **11**,
   los mismos números que sus secciones en la portada. `/plataforma` ya mostraba 01 y sigue igual.
2. **`e2e/tests/asistente.spec.ts`** tenía el mismo comentario sobre la «opacidad parcial» que
   el plan pedía corregir en `sitio.spec.ts`. Se actualizó también, porque con el keyframe
   nuevo ese comentario quedó falso. No cambia ninguna prueba.
3. **Nombre del producto ARCOP en inglés**: se dejó «Panel ARCOP» sin traducir, siguiendo la
   indicación del plan de no traducir los nombres de producto.

## Fuera de alcance, no se tocó

`hefesto-studio-docker` y cualquier otro repo · `config/asistente/faq.yml`,
`resources/asistente/sistema.md` y los borradores legales (la mención de KraftDo es pregunta
abierta para César) · planes, precios, registro, textos legales, rutas, sitemap, JavaScript del
sitio · dependencias. Sin push, PR, merge ni despliegue.
