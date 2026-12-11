Revisé todo el diff desde `1d5b5db` (ronda 2) contra el plan sellado. La revisión 1 no tenía ítems pendientes.

- **Criterio 1, `runs-on`:** las 7 expresiones con `RUNNER_CI` o Xeon ahora son `runs-on: ubuntu-latest` con la misma sangría:
  - en `ci-cd.yml`: `test`, `seguridad`, `redis-reinicio`, `e2e` y `build-and-push`;
  - `limpieza-ghcr.yml:limpiar`;
  - `secretos.yml:secretos`.
- **Criterio 2, input `runner`:** no hay ninguno en la base. Si hubiera alguno, el `git grep` que corrió MiniMax lo habría detectado, y no encontró nada.
- **Criterio 3, comentarios:**
  - El bloque de cabecera de `jobs` quedó en la línea exacta que pide el plan (`ci-cd.yml:45`).
  - Las menciones sueltas se reescribieron sin la palabra Xeon y conservan el sentido (`ci-cd.yml:142`, `ci-cd.yml:262-266` y `ci-cd.yml:282-283`).
  - El comentario de `redis-reinicio` sobre el aislamiento sigue siendo correcto con runners de GitHub, porque la máquina se destruye al terminar.
- **Criterio 4, pasos propios del runner Xeon:** no hay. El paso de clientes de MariaDB y Redis instala solo lo que falta, así que sigue siendo válido.
- **Criterio 5, despliegue:** el diff no toca `ci-cd.yml:deploy` (`[self-hosted, vps]`).
- **Criterio 6, alcance:** el diff solo toca `.github/workflows/*` y `tests/Unit/CiSinXeonTest.php`. No toca `dependabot.yml`, `.githooks`, docs ni otros tests.
- **Test:** `tests/Unit/CiSinXeonTest.php` es idéntico, carácter por carácter, al contenido exacto del plan. Comprueba lo que debe:
  - que ningún workflow mencione `RUNNER_CI` ni el Xeon;
  - que todo job use `ubuntu-latest` salvo el despliegue;
  - que el único runner propio sea `ci-cd.yml:deploy`.

  La evidencia lo muestra en verde sobre el estado actual y en rojo sobre la base.
- **`verificacion.txt`:** sigue el orden del plan. Primero el rojo único (exit 1, `SIN_XEON_FALLA`), con hallazgos que coinciden con el diagnóstico. Después la verificación de la tarea 1 (exit 0), la final (exit 0) y los dos escáneres (0 ALTO, exit 0). Las salidas cuadran con el diff y con el contenido de los archivos.
- **Seguridad:** no hay secretos, inyección en expresiones ni cambios de permisos o de triggers. Quitar la rama self-hosted reduce la superficie de ataque.
- **Commit:** un solo commit, en español, explica el porqué y no atribuye nada a la IA.

No hay hallazgos.

VEREDICTO: APROBADO
