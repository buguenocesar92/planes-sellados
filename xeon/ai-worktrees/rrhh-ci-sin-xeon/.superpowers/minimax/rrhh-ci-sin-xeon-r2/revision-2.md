La implementación coincide con el plan sellado y no encontré nada que corregir. La revisión anterior no dejó ítems pendientes, así que no hay nada marcado [REPETIDO].

**Cambios en los workflows (punto por punto contra el plan):**
- **`runs-on`:** las siete líneas pasan a `runs-on: ubuntu-latest`, con la misma sangría. Son `ci.yml` en los jobs `tests`, `seguridad`, `e2e` e `imagen`; `cd.yml` en `vigencia` y `construir`; y `limpieza-ghcr.yml` en `limpiar`.
- **`secretos.yml`:** el job `secretos` queda en `ubuntu-latest` y el input `runner` desaparece. `workflow_dispatch:` queda sin inputs, y ningún otro paso usaba `inputs.runner`.
- **Comentarios:** los bloques de `ci.yml:31-36` y `cd.yml:51-56` se reemplazaron por la única línea exacta que pide el plan.
- **Despliegue intacto:** el job `desplegar` de `cd.yml` (`[self-hosted, municipal]`) no aparece en el diff. Además, la verificación de la tarea 1 confirma 0 líneas cambiadas con «municipal».
- **Fuera de alcance:** no hay cambios. El commit `1f92bf1` toca solo los cinco archivos del plan, con mensaje en español que explica el porqué y sin atribución a IA.

**Test (`tests/Unit/CiSinXeonTest.php`):** el contenido es idéntico al del plan, byte a byte. Prueba el comportamiento de verdad:
- Recorre todos los workflows y prohíbe cualquier mención de `RUNNER_CI` o del Xeon.
- Lee cada YAML y exige que todo job corra en `ubuntu-latest`, salvo `cd.yml:desplegar`.
- Sobre la base, los dos casos habrían fallado.

**Tests que podrían romperse:**
- Leí `LimpiezaGhcrTest` y `WorkflowDeDespliegueTest`: ninguno depende del runner ni de `RUNNER_CI`.
- `CdEsperaAlCiYVuelveAtrasTest` («dependabot no va al runner que publica») pasa.
- No pude buscar en el resto de `tests/Feature`: mi búsqueda falló por falta de herramienta de shell. Para esos me apoyo en lo que dice el plan: ningún test actual exige `RUNNER_CI` ni el Xeon.

**`verificacion.txt`** (es lo que reporta MiniMax; lo contrasté con el diff y es coherente):
- **Tarea 1:** salida 0. Pasan 46 tests con 379 aserciones, Pint pasa, `git grep` no encuentra menciones, `municipal` queda sin cambios y actionlint corre sin error.
- **Final:** salida 0 en la suite y en los dos escáneres. `red-team-fuzzer` reporta 0 hallazgos. `universal-pattern-detector` reporta solo 2 de nivel BAJO, en archivos ajenos a esta tarea (`OnboardingController.php` y `onboarding.js`).
- **Rojo de la tarea 1:** no hay bloque `--rojo` en la ronda 2. Es coherente con la sección «Por qué r2» del plan: la tarea ya estaba hecha en el commit `349a5d7` y su rojo quedó registrado en la ronda 1. El punto de partida acepta que el commit padre sea la base, que es justo ese caso.

**Seguridad:** sin inyección, IDOR, SSRF ni secretos. El cambio elimina la entrada que permitía elegir el runner desde fuera (por variable, por input o por el actor dependabot), así que reduce la superficie expuesta.

VEREDICTO: APROBADO
