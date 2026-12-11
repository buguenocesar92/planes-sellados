## Crítica del plan `instrumentos-v1`

Lo contrasté con `aceptacion.sh`, `REGLAS.md`, `REVISION-OPUS.md` y los seis `documento.md`. Las diez objeciones de la crítica anterior están incorporadas. El mapeo PCO→DRP sigue la regla declarada: lo comprobé contra `3-plan-continuidad/documento.md:124-143`. No edité nada.

### Objeciones

1. **La fila «Clasificación» se duplicaría, y el test pasaría igual.** El plan dice que el «Control del documento» de cada instrumento «agrega la fila Clasificación» (`plan.md:134-135`). Pero tres documentos ya la tienen: Política (`1-politica-seguridad/documento.md:29`), PCO (`3-plan-continuidad/documento.md:35`, «Uso interno. No contiene… datos técnicos de la infraestructura») y DRP (`4-plan-recuperacion-desastres/documento.md:31`, «Uso interno. No publicar…»). Si el constructor agrega la fila «Reservado / confidencial» y deja la antigua, la frase ancla del DRP (`aceptacion.sh:25`) pasa igual, aunque el documento quede con dos clasificaciones contradictorias.
   - **Corrección:** «Si la fila "Clasificación" existe, se **reemplaza** su valor completo por la clasificación indicada; si no existe, se agrega. Cada documento queda con una sola fila "Clasificación".»

2. **La regla de §8 del DRP queda apuntando a la oleada equivocada.** Con la tabla nueva de oleadas, el correo pasa de la oleada 4 a la 5. Sin embargo, `DRP:326` sigue diciendo «La oleada 4 puede adelantarse si el correo es el único canal…». La oleada 4 pasaría a ser la de servicios ciudadanos.
   - **Corrección:** agregar a la lista de textos literales: «La oleada 5 puede adelantarse si el correo es el único canal de coordinación fiable; en ese caso se documenta la decisión.»

3. **Una corrección de Opus deja un nombre no canónico que el test rechaza.** El plan ordena aplicar todas las correcciones de Opus (`plan.md:122`). La de `DRP:192` (`REVISION-OPUS.md:122`) dice «…en la Metodología de Gestión de Riesgos y se corrige…». Eso hace fallar `NO_CANONICO_RE` (`aceptacion.sh:46`) y el constructor no sabrá por qué.
   - **Corrección:** fijar el texto: «Una prueba fallida se registra como riesgo en la Metodología de Gestión de Riesgos de Ciberseguridad y se corrige antes de la siguiente prueba.»

4. **La fila 20 de la tabla 4.2 del PCO conserva una afirmación falsa.** `PCO:143` dice «Copias fuera de línea según DRP». El plan corrige `PCO:196`, pero no esta fila. La copia nueva es traída a diario por un equipo con acceso al servidor, así que no está fuera de línea.
   - **Corrección:** fijar «Copia de respaldo fuera del servidor (ver DRP 5.5)» como modo alternativo de la fila 20.

5. **La redacción de la ubicación de la copia es ambigua.** `plan.md:81-82` dice «ubicado en el **mismo edificio** municipal» sin decir mismo que qué. La frase literal (`:86-88`) y el riesgo (`:89`) dicen que la copia está en un edificio distinto del servidor. Un constructor literal puede escribir «en el mismo edificio que el servidor», y el test solo exige la frase ancla.
   - **Corrección:** reemplazar por «ubicado de forma permanente en un edificio municipal distinto del sitio del servidor».

6. **La fila RED-07 del Inventario está incompleta.** La tabla 7.4 tiene 6 columnas (`6-inventario-activos/documento.md:207`), y el plan (`plan.md:277-278`) solo fija tres, más un dueño con «supervisión». Quedan sin definir la clasificación y la criticidad, y cómo se escribe el dueño.
   - **Corrección:** fijar la fila exacta: `| RED-07 | Redes y comunicaciones | Segmentos de red y reglas de flujo | Jefatura del Departamento de Informática; supervisa: Encargado/a de Ciberseguridad | 3 | Crítica |`.

7. **La frase ancla «borrado criptográfico» ya existe hoy** (`6-inventario-activos/documento.md:307`). El test pasa aunque no se aplique la corrección de Opus a `:306-307`. El plan no permite tocar el test.
   - **Corrección:** fijar en el plan el texto exacto de las dos filas:
     - Niveles 1 y 2: «Borrado normal dentro de la Municipalidad; todo soporte que salga de su custodia recibe borrado seguro».
     - Nivel 3: «Borrado criptográfico o comando de borrado seguro del fabricante; la sobrescritura solo en discos magnéticos; si el soporte no admite borrado, destrucción física».
   - Agregar en la Tarea 6 una comprobación manual del arquitecto con `grep -F "comando de borrado seguro del fabricante"`.

8. **La tabla 7.3 del Inventario queda ambigua en la fila «Alta».** El plan pone «Horas (según el BIA del PCO)» en la fila nueva «Crítica». Pero no dice qué pasa con «Horas (por definir en el PCO [verificar])» de la fila Alta (`:197`), que es justo lo que corrige el hallazgo MENOR de Opus (`REVISION-OPUS.md:147`).
   - **Corrección:**
     - «Crítica | Su indisponibilidad compromete vida, seguridad o derechos de personas, o genera daño financiero o legal inmediato | Horas (según el BIA del PCO)».
     - «Alta | … | Hasta un día hábil (según el BIA del PCO)».
     - Eliminar el «[verificar]» de esa fila.

9. **Ubicación sin fijar para las cifras de referencia del Inventario** (`plan.md:279-280`). El constructor puede ponerlas en la tabla 7.4 o en el Resumen. Además, el Inventario es de «Uso interno» y se reparte más que los documentos reservados.
   - **Corrección:** «Va como viñeta nueva en "Observaciones al inventario inicial" (tras `:255`), con el texto literal indicado; en ningún otro lugar.»

10. **La verificación de la Tarea 2 no cubre T4 (quién declara la crisis mayor) ni T7.** No hay frase ancla para «Alcalde/sa o quien lo subrogue» ni para «sección 6.2». El paso puede cerrar sin hacerlos.
    - **Corrección:** agregar al comando de verificación de la Tarea 2, como negativa adicional y sin tocar el test:
      `&& grep -qF "quien lo subrogue" instrumentos/4-plan-recuperacion-desastres/documento.md && grep -qF "sección 6.2" instrumentos/3-plan-continuidad/documento.md && grep -qF "sección 6.2" instrumentos/5-gestion-riesgos/documento.md`.

CRITICA: OBJECIONES
