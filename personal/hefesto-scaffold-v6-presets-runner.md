# hefesto-scaffold v6-presets-runner

Rama `bugfix/minimax-v6-presets-runner` (worktree `/tmp/ai-worktrees/hefesto-scaffold-minimax-v6-presets-runner`), base `24a620c` (`origin/develop`). Commit `2793a87`. Revisión Codex, salida 0 (APROBADO). Sin push, PR ni merge: el plan los excluye.

## Qué se arregló

Los cuatro workflows **plantilla** que el generador copia a los proyectos nuevos (`presets/<preset>/archivos/**/.github/workflows/*.yml`) corrían en `ubuntu-latest`. Esa etiqueta ya no es la LTS: pasó a Ubuntu 26.04 y rompió el CI de otros repos del ecosistema. Cada sistema generado con estos presets nacía con ese riesgo, sin aviso y sin que nadie lo decidiera.

Se fijan a `ubuntu-24.04` (LTS, la misma decisión del carril `v6-ci-nucleo`): `consola.yml` (inertia-react), `terreno-cloudflare-pages.yml` (terreno), `astro-cloudflare-pages.yml` (astro-react) y `python-fastapi.yml` (python-fastapi). Una línea por archivo; ni acciones, ni `permissions:`, ni `timeout-minutes`, ni `container:` se tocaron.

Con el cambio llega el candado: `tests/Feature/PlantillasDeWorkflowsDePresetsTest.php` (15 casos). **Descubre las plantillas por sí solo** (Finder sobre `presets/**/.github/workflows/*.yml`), así que un preset nuevo con workflow queda cubierto sin tocar la prueba, y un caso exige que las cuatro conocidas sigan apareciendo para que el candado no pase en vacío si el descubrimiento se rompe. El candado exige, además del runner: `permissions:` explícito sin `read-all`/`write-all`, toda acción `uses:` fijada por SHA de 40 caracteres, nada de `curl … | sh` ni `sh <(curl …)`, nada de `pull_request_target`. Un segundo descubrimiento falla si aparece una línea `runs-on:` (clave YAML) fuera de `presets/` — si el generador empieza a emitir workflows desde un heredoc o un stub, la prueba obliga a declararlos.

La lista `PLANTILLAS_CON_RUNNER_PROPIO` queda **vacía hoy** (ninguna plantilla de preset usa runner propio), pero existe con su motivo por entrada: una entrada sobrante, que ya no usa runner propio o que ya no existe, hace fallar la prueba en vez de pudrirse en silencio.

## Verificación

TDD con el rojo registrado: `4 failed, 11 passed` antes del cambio (los cuatro fallos son exactamente los `runs-on`). Verde después: **15 passed**. Suites vecinas: **59 passed** (línea base idéntica). Cierre: **74 passed**. `actionlint` sobre las cuatro, sin salida; `tools/security/check-workflow-policy.sh` en verde; Pint `passed`; PHPStan nivel 8 `[OK] No errors`. Escáneres estáticos sobre el diff: `red-team-fuzzer` 0 ALTO / 0 MEDIO; `universal-pattern-detector --with-semgrep` 0 ALTO / 0 MEDIO / 0 BAJO.

La evidencia completa está en `.superpowers/minimax/v6-presets-runner/verificacion.txt`.

## Fuera de alcance (intacto)

Los workflows de `.github/workflows/` raíz —incluidos los que viajan al proyecto generado y los que copian los presets del núcleo políglota—: los fija el carril `v6-ci-nucleo`, con su propio candado en `tests/Feature/CiDelNucleoTest.php`. `generador/Operaciones/Exclusiones.php` y `presets/rust-wasm/preset.json`: carril `v6-coherencia`. `tools/security/check-workflow-policy.sh`: el carril `v6-ci-nucleo` lo reescribe, y las reglas que le faltan ya las cubre la prueba Pest. Añadir `timeout-minutes` a `consola.yml` (las otras tres lo traen) y fijar por digest la imagen `container: python:3.12.9-slim` de `python-fastapi.yml`: mejoras reales, pero de otro encargo.

## Nota

La prueba replica en Pest las reglas del script de política y agrega las que el script no tiene (`runs-on`, `sh <(curl …)`, `permissions:` por job). El duplicado es deliberado y mínimo: la imagen de PHP de este equipo no trae `bash`, así que Pest no puede ejecutar el script.
