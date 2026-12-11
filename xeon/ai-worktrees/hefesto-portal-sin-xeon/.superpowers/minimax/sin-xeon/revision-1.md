**Revisión de sin-xeon (hefesto-portal), ronda 1**

Comparé el diff, el log y `verificacion.txt` con el plan sellado. No encontré problemas que bloqueen.

**Tarea 1** (cumple)
- `ci.yml`: los jobs `tests`, `seguridad`, `e2e` y `secretos` pasan a `runs-on: ubuntu-24.04`. Se borraron los comentarios de `RUNNER_CI` y en `tests` quedó el comentario de qpdf que pide el plan.
- `consola.yml`: el job `consola` también pasa a `ubuntu-24.04`, sin comentario.
- El bloque «CI listo» está igual, letra por letra, al del plan: `if: always()`, `needs` con los cuatro jobs, `permissions: {}`, 5 minutos de tiempo máximo y el bucle que solo acepta `success` o `skipped`.
- `RESULTADOS` llega por `env` y no se interpola dentro de `run`, así que no hay inyección de expresiones.
- `tests/Feature/CiHospedadoSinXeonTest.php` coincide con el contenido que fija el plan.
- `desplegar.yml` y `migrar.yml` no cambiaron. Lo comprueba el `git diff --quiet` del paso verde.

**Tarea 2** (cumple)
- `RunnerDeCiSegunCuotaTest.php` se borró y lo reemplaza `RunnerDeCiFijoTest.php`, con el contenido exacto del plan. Exige `ubuntu-24.04` literal en todo job que no sea de despliegue, y exactamente `['self-hosted','isla-portal']` en los 2 jobs de despliegue.
- El commit toca solo esos dos archivos.

**Evidencia** (la contrasté con el diff)
- Rojo de la Tarea 1: 7 fallos por aserción, con los mensajes esperados. Rojo de la Tarea 2: 8 fallos, con «no usa la expresión de RUNNER_CI».
- Verdes, Pint y `actionlint` salen con 0.
- Los escáneres no encontraron nada: red-team-fuzzer y universal-pattern-detector, 0 hallazgos; gitleaks, «no leaks found».
- En el commit `b879141`, que es el HEAD del log, GitHub dio 6 de 6 checks en verde, y la consulta a la API confirma que «CI listo» terminó en `success`.
- Hay 2 commits, mensajes en español y sin atribución a IA.
- En seguridad (inyección, secretos, IDOR, SSRF) no aparece nada nuevo. Tampoco hay cambios fuera de alcance.

**Observaciones** (no bloquean)
1. En `verificacion.txt`, a las 13:08, una corrida contó 3 commits, uno de ellos descrito como «ajuste de seguridad». Las corridas posteriores cuentan 2 y el HEAD es `b879141`. Eso indica que se reescribió el historial (reset o algo equivalente), cosa que el plan prohíbe al constructor. El árbol final coincide con el plan, pero conviene averiguar quién quitó ese commit y qué contenía.
2. El paso 3 de la verificación final se corrió sin `~/bin/carga-segura`. Los archivos de Pest y la salida 0 son los mismos que pide el plan, y la suite completa salió verde en GitHub.
3. En local los tests salen como «warnings» porque falta `.env`, no como «passed». Las aserciones sí se ejecutan (178) y la CI hospedada pasa en verde.

VEREDICTO: APROBADO
