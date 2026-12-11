# Plan: mover la prueba de humo del anonimizador fuera de `.superpowers/`

## Diagnóstico

- `.superpowers/minimax/req-datapy-chunk/humo.sh` entró a develop con #143 porque `data-py/tests/test_requerimientos_trozos.py:131` lo cita como la forma de correr la prueba de humo manual. Tiene dos problemas, señalados por el coordinador:
  - (a) vive en `.superpowers/`, que una limpieza de planes puede borrar;
  - (b) fija una ruta absoluta de la máquina en `UV_PROJECT_ENVIRONMENT`, en la línea de `export UV_PROJECT_ENVIRONMENT=`.
- El script calcula la raíz del repo con `W="$(cd "$(dirname "$0")/../../.." && pwd)"`, que da tres niveles hacia arriba desde `.superpowers/minimax/req-datapy-chunk/`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Es mover un script y ajustar una ruta.

## Tarea 1: mover el script, quitar la ruta absoluta y actualizar la cita

- `git mv .superpowers/minimax/req-datapy-chunk/humo.sh data-py/scripts/humo-anonimizador.sh`. Crea `data-py/scripts/` si no existe.
- En el script movido:
  - `W` pasa a `W="$(cd "$(dirname "$0")/../.." && pwd)"`, dos niveles desde `data-py/scripts/`.
  - Borra la línea `export UV_PROJECT_ENVIRONMENT=...`. uv usa su entorno por omisión o el que el usuario exporte antes de correr el script; el script no fuerza ninguno.
  - La línea `# Uso:` pasa a `# Uso: bash data-py/scripts/humo-anonimizador.sh` (desde la raíz del repo).
  - Nada más cambia: el token efímero, el contenedor endurecido y el puerto 127.0.0.1:18090 se quedan igual.
- En `data-py/tests/test_requerimientos_trozos.py:131`, el `reason` pasa a `"Sin anonimizador real: se corre con data-py/scripts/humo-anonimizador.sh"`.
- No ejecutes el script: levanta docker y está prohibido en este equipo.
- Verificaciones, cada una con `bash $S/verificar.sh mover-humo-datapy 1 '<cmd>'`:
  - Rojo: `bash $S/verificar.sh mover-humo-datapy 1 --rojo 'test -f data-py/scripts/humo-anonimizador.sh'` → exit 1, antes de mover.
  - `bash -n data-py/scripts/humo-anonimizador.sh && test -x data-py/scripts/humo-anonimizador.sh -o -f data-py/scripts/humo-anonimizador.sh` → exit 0.
  - `! grep -n "/home/" data-py/scripts/humo-anonimizador.sh` → exit 0.
  - `! grep -n "UV_PROJECT_ENVIRONMENT" data-py/scripts/humo-anonimizador.sh` → exit 0.
  - `grep -q "data-py/scripts/humo-anonimizador.sh" data-py/tests/test_requerimientos_trozos.py && ! grep -rn "req-datapy-chunk/humo.sh" data-py tests` → exit 0.
  - `test -z "$(git ls-files .superpowers)"` → exit 0. Después de este PR no queda nada versionado bajo `.superpowers/`.
  - `python3 -m py_compile data-py/tests/test_requerimientos_trozos.py` → exit 0.
- Un solo commit con `git commit --only -- <rutas>`, en español y sin atribución a IA. Este plan NO se commitea.

## Verificación final

- `bash $S/verificar.sh mover-humo-datapy final 'red-team-fuzzer .'`
- `bash $S/verificar.sh mover-humo-datapy final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh mover-humo-datapy final 'test -z "$(git status --short --untracked-files=no)"'`
- La evidencia remota (`gh pr checks` estricto) la registra el arquitecto.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
Sin docker. No subas CARGA_MAX_*. verificacion.txt es solo de anexar.

## Fuera de alcance

- Los otros `humo.sh` de la cadena de requerimientos (están en #197 y se tratan ahí).
- Cambiar la lógica del script o del test.

Crítica: sin zona sensible (un script manual de humo); se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
