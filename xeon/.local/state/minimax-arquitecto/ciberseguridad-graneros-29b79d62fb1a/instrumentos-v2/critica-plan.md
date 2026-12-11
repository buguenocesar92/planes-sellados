Revisé el plan contra `aceptacion.sh`, `scripts/verificar-instrumentos.sh`, los dos documentos, `REGLAS.md`, `ESTADO.md` y la skill `informe-graneros`. La ronda anterior quedó bien resuelta: primeras anclas nuevas, tope de 5.300 palabras, «R-11 a R-17» con su negativa, fila Alto exacta, sin cifras en 14.4 y filas literales de versión e historial. Quedan estas objeciones:

1. **La comprobación de la versión 0.2 en el PDF del DRP no detecta nada.** `aceptacion.sh:137` usa `grep -qF "0.2"`. El DRP tiene `### 10.2 Suplencias y disponibilidad` (`4-plan-recuperacion-desastres/documento.md:236`), y «10.2» ya aparece en el PDF v0.1, en el índice y en el título de la sección. Si el PDF se regenera con `--version 0.1`, la comprobación pasa igual.
   **Corrección:** en `aceptacion.sh:137`, cambiar a `grep -qE '(^|[^0-9.])0\.2([^0-9]|$)'`. Agregar también la comprobación en el Markdown: `grep -qF '| Versión | 0.2 (borrador) |' "$md"` y `grep -qF '| Historial | 0.1: versión inicial. 0.2: hallazgos tratados del 6-dic-2026. |' "$md"` para esos dos documentos. Después, volver a sellar.

2. **La fila H-1 se contradice con la Ley N° 21.719.** El Diagnóstico (plan l.45-46) dice que «no consta» la evaluación como posible brecha. Sin embargo, la Tarea 2 (l.92-93) pone «Evaluación como posible brecha… [verificar]» en la columna **Tratamiento aplicado**, y eso afirma que ya se hizo. Además, según el transitorio de la ley, la Ley 21.719 entraría en vigor a fines de 2026, cerca del 6-dic [verificar]. Si ya está vigente, el deber de notificar podría aplicarse de verdad.
   **Corrección:** sacar esa frase de «Tratamiento aplicado» y ponerla en **Pendiente** de H-1: «Completar el cifrado en los sistemas restantes, corregir los procesos automáticos y evaluar la exposición como posible brecha de datos personales según el Procedimiento de Gestión y Notificación de Incidentes de Ciberseguridad [verificar]». Agregar una decisión pendiente 11 en Riesgos con esa evaluación. El arquitecto debe avisar a César de la posible vigencia de la ley antes de sellar.

3. **Faltan los valores de R-16 y R-17 en 14.2.** El plan (l.75-78) da el tratamiento, pero no dice qué va en «Controles existentes (a validar)» ni en «Residual esperado». Un implementador sin criterio propio tendrá que inventar el nivel residual, y `7.2` (`documento.md:133`) restringe cómo se baja.
   **Corrección:** dar las celdas literales. Por ejemplo, R-16: Controles «Cifrado de los archivos existentes (en curso)», Residual «4 Bajo». R-17: Controles «Indicador de última copia corregido», Residual «6 Medio». Dar también la descripción de cada uno con la fórmula de la sección 4, en ≤ 25 palabras.

4. **El plan dice que el test revisa las fechas de cierre, pero no lo hace.** El plan (l.42) dice que en 14.4 no van fechas de cierre de lo que sigue abierto «(el test lo comprueba)». `aceptacion.sh:219` solo busca `[0-9]+ (sistemas|archivos)`, así que «el 7-dic-2026» o «siete sistemas» pasarían.
   **Corrección:** agregar al bloque de 14.4 `sed … | grep -E '^\| H-' | grep -nEi '[0-9]{1,2}-(ene|feb|mar|abr|may|jun|jul|ago|sep|oct|nov|dic)|(un|uno|dos|tres|cuatro|cinco|seis|siete|ocho|nueve|diez) (sistemas?|archivos?)'` con su `falla`. Se limita a las filas `| H-` para que no choque con el título «(6-dic-2026)».

5. **La verificación de `ESTADO.md` es débil e incompleta** (Tarea 4, l.113):
   - `grep -F "$w"` busca la cifra en cualquier parte del archivo, no en la fila del instrumento.
   - No comprueba las páginas ni el `--version 0.2`, que la tarea sí pide.
   - La línea 8 de `ESTADO.md` es una sola línea compartida por los seis instrumentos, y el plan no dice cómo escribir dos versiones en ella.

   **Corrección:** verificar por fila: `grep -E "^\| $n \|.*\| $w \| $p \|"`, con `n=4|5` y `p=$(pdfinfo … | awk '/^Pages:/{print $2}')`, y agregar `grep -q -- '--version 0.2' instrumentos/ESTADO.md`. Dar el texto literal: en la línea 8, después de `--version 0.1`, «(0.2 para DRP y Riesgos)».

6. **Queda una frase de versión ambigua en el plan.** Las l.58-59 («En su «Control del documento», versión «0.2 borrador» y una línea de historial…») repiten las l.55-56 con otro formato, sin paréntesis. Eso invita a agregar un segundo historial o a escribir «0.2 borrador».
   **Corrección:** borrar la frase de l.58-59 y dejar solo las filas literales de l.55-56.

CRITICA: OBJECIONES
