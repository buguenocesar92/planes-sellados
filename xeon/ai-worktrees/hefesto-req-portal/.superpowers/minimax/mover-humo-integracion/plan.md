# Plan: mover las dos pruebas de humo de integración fuera de `.superpowers/`

## Diagnóstico

- En la cadena de requerimientos (#197) quedan versionados dos scripts de humo manual bajo `.superpowers/`. Los citan los tests PHP en sus `markTestSkipped`:
  - `.superpowers/minimax/req-integracion-anon/humo.sh`, en `tests/Generador/Modulos/Requerimientos/AnonimizadorHumoTest.php:15`;
  - `.superpowers/minimax/req-integracion-chunk/humo.sh`, en `tests/Generador/Modulos/Requerimientos/AnonimizadorHumoTrozosTest.php:14`.
- El coordinador ya hizo sacar de `.superpowers/` el gemelo de data-py, porque una limpieza de planes puede borrarlo (#206 lo dejó en `data-py/scripts/humo-anonimizador.sh`). Estos dos no tienen rutas absolutas.
- Los dos calculan la raíz con `W="$(cd "$(dirname "$0")/../../.." && pwd)"` (línea 8) y documentan el uso en la línea 6 (`# Uso:`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Es mover dos scripts y actualizar dos citas.

## Tarea 1: mover los dos scripts y actualizar las citas

- `git mv .superpowers/minimax/req-integracion-anon/humo.sh presets/modulos/requerimientos/scripts/humo-anonimizador.sh`
- `git mv .superpowers/minimax/req-integracion-chunk/humo.sh presets/modulos/requerimientos/scripts/humo-anonimizador-trozos.sh`
- En cada script movido:
  - `W` pasa a `W="$(cd "$(dirname "$0")/../../../.." && pwd)"`, cuatro niveles desde `presets/modulos/requerimientos/scripts/`.
  - `# Uso:` pasa a `# Uso: bash presets/modulos/requerimientos/scripts/<nombre>.sh` (desde la raíz del repo).
  - Nada más cambia.
- En los dos tests, el texto de `markTestSkipped` cita la ruta nueva en vez de la vieja.
- No ejecutes los scripts: levantan docker y está prohibido en este equipo.
- Verificaciones, cada una con `bash $S/verificar.sh mover-humo-integracion 1 '<cmd>'`:
  - Rojo: `bash $S/verificar.sh mover-humo-integracion 1 --rojo 'test -f presets/modulos/requerimientos/scripts/humo-anonimizador.sh'` → exit 1, antes de mover.
  - `bash -n presets/modulos/requerimientos/scripts/humo-anonimizador.sh && bash -n presets/modulos/requerimientos/scripts/humo-anonimizador-trozos.sh` → exit 0.
  - `grep -q "/../../../.." presets/modulos/requerimientos/scripts/humo-anonimizador.sh && grep -q "/../../../.." presets/modulos/requerimientos/scripts/humo-anonimizador-trozos.sh` → exit 0.
  - `! grep -rn "humo.sh" tests/Generador/Modulos/Requerimientos && grep -q "scripts/humo-anonimizador.sh" tests/Generador/Modulos/Requerimientos/AnonimizadorHumoTest.php && grep -q "scripts/humo-anonimizador-trozos.sh" tests/Generador/Modulos/Requerimientos/AnonimizadorHumoTrozosTest.php` → exit 0.
  - `test -z "$(git diff --name-only origin/develop...HEAD | grep "^\.superpowers/")"` → exit 0. Después del commit, el PR no trae nada bajo `.superpowers/`.
  - `php -l tests/Generador/Modulos/Requerimientos/AnonimizadorHumoTest.php && php -l tests/Generador/Modulos/Requerimientos/AnonimizadorHumoTrozosTest.php` → exit 0.
- Un solo commit con `git commit --only -- <rutas>`, en español y sin atribución a IA. Este plan NO se commitea.

## Verificación final

- `bash $S/verificar.sh mover-humo-integracion final 'red-team-fuzzer .'`
- `bash $S/verificar.sh mover-humo-integracion final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh mover-humo-integracion final 'test -z "$(git status --short --untracked-files=no)"'`
- La evidencia remota la registra el arquitecto cuando vuelva el CI de GitHub.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
Sin docker. No subas CARGA_MAX_*. verificacion.txt es solo de anexar.

## Fuera de alcance

- La lógica de los scripts o de los tests.
- Cualquier otro archivo.

Crítica: sin zona sensible (scripts manuales de humo); se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
