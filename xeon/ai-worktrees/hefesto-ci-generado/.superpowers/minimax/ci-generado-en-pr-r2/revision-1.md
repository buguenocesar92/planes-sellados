La revisión de la ronda 1 de `ci-generado-en-pr-r2` no encontró nada que exija cambios. Comparé el diff (`3f7caa75..HEAD`), los commits, el reporte y `verificacion.txt` con el plan; no ejecuté comandos.

**Tareas del plan**
- **Tarea 0:** la base de revisión se comprobó y salió con código 0.
- **Tarea 1 (`a75aa1f6`):** el plan versionado quedó fuera del commit y del índice, y el archivo sigue en disco. No se tocó ningún otro `.superpowers/`.
- **Tarea 2 (`3b27df39`):** el código coincide con el plan.
  - El test «el núcleo no activa repos locales si nadie los pide» (`tests/Generador/GeneradoEnPullRequestTest.php:475-519`) ahora comprueba directamente que la lista sale vacía. Además confirma que el preset de paquete compartido sigue en el plan, para que la lista no salga vacía solo porque el preset desapareció.
  - El caso nuevo (`:521-554`) cuenta antes de leer la operación, y comprueba tanto los argumentos como la descripción con la ruta.
  - Las dos pruebas fallan con la protección de `Preset.php:38` invertida, en las líneas 243 y 202, con los mensajes que el plan anticipaba. Con la protección restaurada pasan, igual que la regresión (16 casos, 527 aserciones).
  - `presets/` quedó sin cambios.
- **Tarea final:**
  - `red-team-fuzzer` contra `3f7caa75` analizó 3 archivos y no encontró hallazgos.
  - `universal-pattern-detector` analizó 0 archivos, como el plan anticipaba, y `reporte.md` copia esa línea y lo explica.
  - `actionlint` sale con código 0.

**El workflow (`b982a576`)**
- En un PR ningún paso recibe un secreto: los dos `COMPOSER_GH_TOKEN` nuevos usan la expresión que da `''` en `pull_request`, y no aparece `pull_request_target`.
- Las copias de `hefesto/*` se hacen con `cp -R` y el paso se detiene si falta un paquete.
- Las opciones extra se pasan como lista (`"${EXTRA[@]}"`).
- El paso nuevo «En push el proyecto no usa repositorios path» impide que un push pruebe las copias locales en vez de la resolución real contra GitHub.
- No hay inyección de expresiones: solo se interpola `matrix.db` en `env`.
- El riesgo de exponer código privado en PR desde forks ya está evaluado y aceptado en el diagnóstico del plan.

**Desviaciones y avisos**
- El comando de commit del plan ponía `-m` después de `--`, y git lo tomaba como ruta. El constructor lo reordenó con el mismo mensaje y la misma ruta, y lo dejó anotado. Es correcto.
- Las corridas de Pest muestran avisos («warnings»). El reporte de MiniMax los atribuye a que el worktree no tiene `.env`; no pude confirmarlo porque los mensajes salen cortados en `verificacion.txt`. Lo que sí se ve: también aparecen en `WorkflowGeneraUnProyectoTest`, que este cambio no toca, y todos los comandos salen con código 0 y con sus aserciones contadas. No es motivo de cambios.

**Fuera de alcance:** solo cambiaron el test, el workflow, `CHANGELOG.md` y el plan sacado del índice, todo dentro de lo previsto.

VEREDICTO: APROBADO
