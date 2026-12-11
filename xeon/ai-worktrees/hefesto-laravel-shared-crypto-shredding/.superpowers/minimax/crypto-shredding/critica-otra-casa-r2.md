cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T17:49:04-03:00 contexto: git archive HEAD c81c193 + .superpowers/minimax/crypto-shredding/plan.md
---
- **[FONDO] — ULID en mayúsculas vs. formato exigido (plan, líneas 124 y 488).** Se afirma que `(string) Str::ulid()` produce un ULID en minúsculas, pero la representación estándar de ULID es mayúscula; la regex y los tests exigen minúsculas. Seguir literalmente el plan rompe la escritura y las pruebas. **Corrección:** exigir explícitamente `strtolower((string) Str::ulid())` en ambas generaciones —producción y fixture— y comprobar el formato resultante.

- **[FONDO] — Compare-and-swap no necesariamente compara bytes (líneas 446–447; criterio T3.10, 881–884).** `WHERE col = ?` usa la colación de la columna; en MariaDB, una colación no binaria puede considerar iguales valores cifrados que difieren en mayúsculas o espacios finales. El test propuesto usa otro v1 distinto y podría pasar sin detectar que el comando pisa una escritura concurrente. **Corrección:** especificar comparación byte a byte, independiente de la colación, para cada motor y añadir un caso que cambie solo mayúsculas del valor leído y compruebe que el CAS no lo sobrescribe.

- **[FONDO] — La verificación de CI puede dar un falso verde sobre skips (líneas 1040–1045).** El comando solo busca al menos tres líneas `Tests:`; no valida el número de pruebas omitidas ni que los tests sensibles a motor se ejecutaran. Por tanto, no verifica la condición declarada de “base + 0” skips. **Corrección:** parsear el resumen de cada job y comparar sus skips con la base; además, comprobar explícitamente la ejecución de los criterios de MariaDB y PostgreSQL.

- **[FONDO] — Riesgo legal de Ley 21.719 sin evaluación explícita (líneas 985–1012 y 1068–1070).** El plan propone añadir un riesgo a la EIPD y menciona retenciones y ARCOP, pero no identifica ni evalúa la aplicabilidad de obligaciones de la Ley 21.719 al flujo de destrucción. La ley contempla una evaluación de impacto previa cuando el tratamiento pueda implicar alto riesgo (art. 15 ter). **Corrección:** añadir a la EIPD una evaluación explícita de aplicabilidad y documentar quién determina la base de retención o supresión, las excepciones legales y la evidencia del proceso; no presentar el comando por sí solo como cumplimiento. [Texto oficial](https://www.leychile.cl/leychile/Navegar?idNorma=1209272&idParte=1).

CRITICA: OBJECIONES
--- rc=0
