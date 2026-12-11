# Plan: vigencia verificada de la Ley N° 21.719 en los seis instrumentos (instrumentos-v3)

## Datos de cliente: no

Repo `Graneros-Municipalidad/ciberseguridad-graneros`, rama `feature/ley-21719-vigencia` (desde `develop` 543c6fb).
Leer completo `instrumentos/REGLAS.md` (manda, salvo su línea 12: aquí el constructor sí regenera los PDF). El
constructor no abre `~/Dev/reports/` ni otros repos, ni consulta la web: este Diagnóstico es su única fuente.

## Diagnóstico

El arquitecto verificó hoy en la Biblioteca del Congreso Nacional (Ley Chile, ficha de la Ley 21.719):

- Ley N° 21.719, «Regula la protección y el tratamiento de los datos personales y crea la Agencia de Protección de
  Datos Personales»: promulgada el 25 de noviembre de 2024, publicada el 13 de diciembre de 2024.
- Su artículo primero transitorio, modificado por la **Ley N° 21.855** (Diario Oficial del 23 de noviembre de
  2026), fija que las modificaciones a la Ley N° 19.628 entran en vigencia el **15 de octubre de 2027**. Hasta
  entonces rige la Ley N° 19.628 sobre protección de la vida privada.
- Artículo 14 sexies (deber de reportar las vulneraciones a las medidas de seguridad), en síntesis fiel: el
  responsable reporta a la **Agencia de Protección de Datos Personales**, por los medios más expeditos posibles y
  **sin dilaciones indebidas**, las vulneraciones que ocasionen destrucción, filtración, pérdida o alteración
  accidental o ilícita de datos personales, o su comunicación o acceso no autorizados, **cuando exista un riesgo
  razonable para los derechos y libertades de los titulares**; registra esas comunicaciones (naturaleza, efectos,
  categorías de datos, número aproximado de titulares y medidas); y, cuando se trate de **datos sensibles, datos de
  niños y niñas menores de catorce años o datos relativos a obligaciones de carácter económico, financiero, bancario
  o comercial**, comunica también a los titulares, en lenguaje claro, y si no es posible individualmente, mediante
  aviso en un medio masivo de alcance nacional. La ley no fija un número de horas.

Hoy los seis instrumentos citan deberes de la Ley N° 21.719 como vigentes y dejan «plazo [verificar]» en la
notificación de brechas (por ejemplo: Política l.63 y l.172; Incidentes l.228-231; PCO l.124 y l.223; DRP l.44,
l.166 y l.291; Riesgos l.110 y l.278; Inventario l.96). Riesgos l.278 (decisión pendiente 11) dice «considerando su
entrada en vigencia [verificar]».

## Nota sobre la crítica del plan

Se sella con `ARQ_CRITICA_PLAN=0`: es un reemplazo de texto con hechos verificados en fuente oficial, sin decisiones
de diseño, y el test de aceptación comprueba cada mención. Copilot y DeepSeek están vetados en repos municipales y
César pidió gastar lo mínimo de Claude; la revisión Opus de la entrega lo contrasta con este plan.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son cambios de texto en documentos Markdown.

## Reglas para el constructor

- Español formal de Chile. Solo se editan los seis `documento.md`, sus PDF, `instrumentos/ESTADO.md` y el test por
  copia. No se cambian las versiones del «Control del documento».
- Los «[verificar]» que no tratan de la vigencia ni del plazo de notificación de la Ley N° 21.719 (encargado de
  datos, registro de actividades, conservación, transferencias, etc.) **se mantienen**.
- PDF con el mismo comando y la misma versión y clasificación que indica `instrumentos/ESTADO.md` para cada uno
  (Política, Incidentes, Inventario: `--version 0.1`, «Uso interno»; PCO: `--version 0.1`, «Reservado /
  confidencial»; DRP y Riesgos: `--version 0.2`, «Reservado / confidencial»), con
  `--linea "Departamento de Informática · Ciberseguridad" --fecha 2026-12-06`.
- Topes del test: ≤ 5.300 palabras y ≤ 16 páginas. La Política ya tiene 16 páginas: lo que se agrega se compensa
  acortando texto propio de esa misma sección.
- Verificar con `bash $S/verificar.sh instrumentos-v3 <N|final> [--rojo] '<comando>'`; commit por tarea con
  `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA. Sin `--no-verify`. Sin push.

## Tarea 1: test actualizado

- `scripts/verificar-instrumentos.sh` pasa a ser copia byte a byte de `.superpowers/minimax/instrumentos-v3/aceptacion.sh`.
- `bash $S/verificar.sh instrumentos-v3 1 'cmp scripts/verificar-instrumentos.sh .superpowers/minimax/instrumentos-v3/aceptacion.sh'`
- `bash $S/verificar.sh instrumentos-v3 1 --rojo 'bash scripts/verificar-instrumentos.sh'`

## Tarea 2: los seis instrumentos

En cada documento que menciona la Ley N° 21.719:
- En su marco normativo (o en la primera mención si no hay sección de marco), una oración: «La Ley N° 21.719
  (publicada el 13 de diciembre de 2024) entra en vigencia el 15 de octubre de 2027, según la modificación de la
  Ley N° 21.855; hasta esa fecha rige la Ley N° 19.628. Este instrumento aplica desde ya sus principios como buena
  práctica y deja preparado su cumplimiento.» (En los documentos más largos puede abreviarse, pero debe conservar
  «15 de octubre de 2027» y «Ley N° 21.855».)
- Toda mención del plazo de notificación de brechas de la Ley N° 21.719 que diga «plazo [verificar]», «[verificar
  plazo]» o equivalente se reemplaza por «sin dilaciones indebidas (art. 14 sexies, desde el 15 de octubre de 2027)»
  o la remisión a la sección 9 del Procedimiento de Gestión y Notificación de Incidentes de Ciberseguridad.

Política (7.3, la viñeta de brechas) y Procedimiento de Incidentes (§9) llevan el contenido del art. 14 sexies del
Diagnóstico: a quién (Agencia de Protección de Datos Personales y, en los tres casos, titulares), cuándo («sin
dilaciones indebidas», «riesgo razonable»), los tres casos que exigen comunicar a los titulares (con la frase
«menores de catorce años»), el registro de las comunicaciones, y la cita «art. 14 sexies». Incidentes §9 aclara que
hasta el 15 de octubre de 2027 este deber no es exigible y que la Municipalidad igualmente evalúa y registra cada
brecha con este mismo criterio.

Riesgos, decisión pendiente 11: reemplazar «considerando su entrada en vigencia [verificar]» por «considerando que
la Ley N° 21.719 rige desde el 15 de octubre de 2027 (Ley N° 21.855) y que, mientras tanto, se aplica la Ley
N° 21.663 al reporte de incidentes». Mismo ajuste en la celda Pendiente de H-1 en 14.4 si menciona la vigencia.

PDF de los seis regenerados. Verificación:
`bash $S/verificar.sh instrumentos-v3 2 'bash scripts/verificar-instrumentos.sh'` → `RESULTADO: OK (6 instrumentos)`.

## Tarea 3: estado y escáneres

- `instrumentos/ESTADO.md`: palabras, páginas y conteo de «[verificar]» de los seis; en «Verificado», agregar la
  vigencia de la Ley N° 21.719 (15-oct-2027, Ley N° 21.855) y el art. 14 sexies como verificados en BCN el 6-dic.
- `bash $S/verificar.sh instrumentos-v3 final 'bash scripts/verificar-instrumentos.sh'`,
  `bash $S/verificar.sh instrumentos-v3 final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh instrumentos-v3 final 'universal-pattern-detector --with-semgrep .'`.

## Fuera de alcance

- `instrumentos/REGLAS.md` (lo actualiza el arquitecto).
- La ficha de evaluación de H-1 (es otro documento, fuera del repo).
- Push y PR.

PLAN_LISTO
