He revisado el cambio contra el plan sellado `vig-sin-camara-r2` y no encontré problemas: cumple los criterios de las tareas 1 y 2. No ejecuté nada; la evidencia de `verificacion.txt` la contrasté con el diff y el commit `6f58a6b`.

**Tarea 1 (`tests/test_infra.py`):**
- **Función auxiliar:** `_entorno_minimo` (`tests/test_infra.py:21-28`) es idéntica a la del plan y está donde el plan indica, entre `REQUIRED_ENV` y `compose_config`.
- **Reemplazos:** los nueve coinciden uno a uno con el plan (`:33`, `:159`, `:187`, `:211`, `:253`, `:317`, `:384`, `:440`, `:487`). `_env_sin_bind_ip` conserva su nombre y sigue sin pasar `TAILSCALE_BIND_IP`, así que no cambia lo que prueba. `_fakes` no se tocó.
- **Tests nuevos:** los dos (`:112-156`) son literalmente los del plan, al final del archivo.
- **Rojo:**
  - El candado falló con exactamente los nueve usos de `os.environ` que señala el diagnóstico (22, 148, 177, 202, 244, 308, 375, 431, 478).
  - El segundo test falló por `NameError`, lo que prueba que se escribió antes de la función auxiliar.
  - Además consta `2 failed` en la comprobación aparte.
- **Verde:** `45 passed`, con Python 3.11.
- **Archivos tocados:** el grep de `dict(os.environ` y similares da limpio, y solo cambió `tests/test_infra.py` desde `cc1bb92`.
- **Aserciones:** ninguna de los 43 tests previos cambió; solo cambió cómo se arma `env`.
- **Commit:** el mensaje está en español, explica el porqué y no trae atribución a IA.

**Tarea 2 (CI local equivalente a la de GitHub):**
- **Comandos:** los nueve están registrados como `final` y todos salen con 0.
  - `python` y `shellcheck` salen del `.venv`, con Python 3.11 y `shellcheck-py==0.11.0.1`.
  - `scripts/ci.sh` dio 206 + 70 tests en verde y `shellcheck` también pasó.
  - El working tree está limpio.
  - La anotación de facturación de GitHub Actions está confirmada.
  - Los dos greps contra secretos en la evidencia salen limpios.
- **Escáneres:** `red-team-fuzzer` y `universal-pattern-detector` no dan hallazgos.

**Seguridad y alcance:**
- **Fuga de secretos:** el cambio cierra la fuga a la evidencia. El candado basado en AST cubre copias de `os.environ`, alias, `from subprocess` y llamadas a subprocesos sin `env=`.
- **Evidencia:** `verificacion.txt` no muestra valores de secretos.
- **Alcance:** no se tocó nada fuera de lo permitido.

**Queda para el informe de cierre:** César tiene pendiente rotar `ANTHROPIC_AUTH_TOKEN`, que el plan deja fuera de alcance. Los mismos `dict(os.environ, ...)` siguen en `tests/test_cicd.py` y `tests/test_cd_github.py`, previstos para otro slug.

VEREDICTO: APROBADO
