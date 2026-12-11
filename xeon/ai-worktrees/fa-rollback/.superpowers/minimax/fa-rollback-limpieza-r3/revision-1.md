**Revisión de `fa-rollback-limpieza-r3`, ronda 1: sin cambios pedidos**

Revisé la rama completa contra la base del plan `0cf0fae`. Incluye las Tareas 1 y 2 de r2 (`365fd0b`, `aceac0f`) y el cierre de r3 (`fd147c5`).

**Cumplimiento del plan**
- **Alcance:** solo cambian los cuatro archivos previstos: `desplegar.yml`, `limpieza-ghcr.yml`, `LimpiezaGhcrTest.php` y `VueltaAtrasPullMissingTest.php`. Lo dice el diff y lo confirma el control de alcance (salida 0).
- **Tests de aceptación:** comparé `tests/Unit/LimpiezaGhcrTest.php:117-146` con los bloques del plan r2 (líneas 537-568). Coinciden carácter a carácter. El `use Tests\Support\ExpresionDeActions;` está en la línea 104, después de `Yaml`, como pide el plan r2 en las líneas 497-499.
- **`limpieza-ghcr.yml`:**
  - Se quitaron `schedule` y `cron`.
  - La cabecera tiene las 3 líneas literales y «nunca se borra ninguna» aparece una sola vez.
  - `SIMULAR` lleva `format('{0}', …) == 'false'`. Un input ausente o cualquier otro evento solo simula, y el test lo comprueba con el evaluador de expresiones.
  - El prefijo `/orgs` o `/users` se decide antes de listar. Si la consulta del tipo de dueño falla o devuelve un tipo inesperado, el job falla y no borra nada.
- **`desplegar.yml`:** `--pull missing` va solo dentro de `volver_atras()`. Un test comprueba que no aparece después de `trap volver_atras EXIT`.
- **Commit:** el mensaje es exactamente el del plan, `fix(ghcr): …`, en español y sin atribución a la IA.
- **`reporte.md`:**
  - Dice que nada local prueba que `--pull missing` gane sobre `pull_policy: always` y que el fallo original no se reprodujo con un daemon real.
  - Trae la frase literal sobre `--no-build`.
  - Tiene la sección «Prerrequisitos para César» y la evidencia de r2 con los tres `grep` pedidos.
  - Incluye la frase del control contradictorio y las tres frases literales.

**Contraste de `verificacion.txt` con el plan**
- **Punto de partida:** salida 0.
- **Rojo del control YAML contra la base:** salió 1, como se esperaba.
- **Control de claves YAML y cabecera:** los dos salieron 0.
- **Test de la tarea:** 7 de 7 en verde.
- **No regresión:** salida 0.
- **Formato (`pint --test`):** salida 0.
- **Controles posteriores al commit** (el `use`, el archivo en disco igual al commiteado, el alcance del commit y el árbol limpio): todos salieron 0.
- **Suite final:** 29 pasan y 70 terminan con aviso, 99 en total, igual al número del plan. `contar.sh` exige salida 0, sin fallidos ni omitidos. Los 70 avisos son los `file_get_contents` de los tests de Feature, que vienen de que en el sandbox no hay `.env`. Es el mismo patrón que ya estaba en la evidencia de r2 (70 avisos y 18 pasan), así que no es una regresión.
- **Nombres globales:** ninguno duplicado.
- **Escáneres:** `red-team-fuzzer` y `universal-pattern-detector` salieron 0, sin hallazgos.

**Seguridad:**
- El dueño sale de `GITHUB_REPOSITORY_OWNER`; el cliente no elige el host.
- No hay secretos en el código: el token entra por `env` desde `secrets`.
- El tipo de dueño se limpia antes de imprimirse.
- La limpieza solo borra si alguien la lanza a mano y desmarca «simular».

**Observación (no bloquea):** el comando final de alcance quedó registrado con `printf '%s\n'`, mientras el plan escribe `printf \"%s\n\"`. Hace lo mismo y salió 0, y la compuerta de entrega ya pasó. Lo dejo anotado solo para que haya trazabilidad.

VEREDICTO: APROBADO
