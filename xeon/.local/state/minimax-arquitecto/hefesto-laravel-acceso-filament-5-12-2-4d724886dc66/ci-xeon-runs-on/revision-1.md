Revisé el diff contra el plan sellado. No hace falta ningún cambio.

- **Criterio de la Tarea 1:** se cumple. `.github/workflows/ci.yml` es el único archivo modificado. Solo cambian las dos líneas `runs-on`, la del job `test` y la del job `test-mariadb`. Cada una lleva la expresión del Xeon idéntica a la del plan, con 4 espacios de sangría y el mismo comentario de dos líneas. No se agregó `persist-credentials` ni nada más del PR #10.
- **Verificaciones:** coinciden con lo esperado. Los tres comandos de la Tarea 1 están en `verificacion.txt` con salida 0, y el diff lo confirma: hay dos `fromJSON('["self-hosted","xeon-ci"]')`, ya no queda `ubuntu-latest` y el cambio solo toca líneas `runs-on` y comentarios.
- **Commit:** el mensaje está en español y es idéntico al del plan, sin atribución a ninguna IA.
- **Escáneres finales:** los dos salieron con código 0 y sin hallazgos ALTOS. El aviso MEDIO (`src/Candados/CandadosDeAcceso.php:319`, una contraseña de prueba en un fixture) y los cinco BAJOS (clase y métodos largos en ese mismo archivo) vienen de commits anteriores de la rama, no de este cambio.
- **Seguridad:** sin problemas. La expresión impide que los PR de forks corran en el Xeon, porque exige que `head.repo.full_name` coincida con el repo. No hay secretos ni otros cambios fuera de alcance.

Una observación, sin pedir cambios: si `RUNNER_CI` deja de valer `xeon`, los jobs pasan a `ubuntu-24.04`, que tiene el mismo problema del límite de gasto. Ese respaldo viene definido en el plan, así que no es un defecto de lo implementado.

VEREDICTO: APROBADO
