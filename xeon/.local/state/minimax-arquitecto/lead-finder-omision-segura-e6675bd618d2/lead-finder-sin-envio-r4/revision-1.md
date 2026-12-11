La ronda 1 del r4 queda aprobada: lo construido cumple el plan sellado y la evidencia coincide con lo que hay en el repo.

**Tarea 7 (lo único nuevo del r4):**
- **Los cuatro tests coinciden con el plan.** `layoutOverflow.test.ts` (7a) fija el conjunto exacto de vistas y la ausencia de las de campañas. `noCampaigns.test.ts` (7b) trae la excepción del R4b, que permite solo la lista literal de las tres vistas borradas. `test_infra_sin_listmonk.py` (7c) comprueba el 410 con el enrutado simulado de `test_caddy.route`. `test_docs_sin_envio.py` (7d) es igual al del plan en todas sus aserciones.
- **Rojos:** los cuatro salen con `exit=1` donde el plan los ensayó.
  - 7a: falla solo «las vistas son exactamente las esperadas» (1 falla, 42 pasan) por el `Tmp.tsx` temporal.
  - 7b: fallan los 4 casos en `a231d78`.
  - 7c: en `ef02262` fallan los 3 casos de la ruta al 410, junto con los demás.
  - 7d: fallan los 2 casos en `ed4f5ba`.
- **Verdes:**
  - El primer verde de 7f falló (`layoutOverflow.test.ts` aparecía como infractor, el bloqueo que corrigió el R4b). Tras aplicar el 7b nuevo pasó con 46 tests y `exit=0`. Así lo pide el R4b.
  - El primer 7r falló por formato; se corrigió con `ruff format`, que el R4b permite, y luego pasó.
  - El 7p pasó con `exit=0`.

**Tarea 8:**
- **El primer `ruff check` falló**, y el defecto era del plan: el docstring y tres comentarios copiados literalmente pasaban de 100 columnas (E501). El commit `3b39118` solo parte esas líneas. Las expresiones regulares y las aserciones no cambian, como se ve en `tests/test_docs_sin_envio.py:1-25` y `tests/test_infra_sin_listmonk.py:129-130`.
- **Después, todo volvió a correr y salió con `exit=0`:** la suite (`-m "not e2e and not perf and not docker"`), `ruff check`, `ruff format`, `gen_env_example --check`, el frontend (59 archivos y 525 tests), la búsqueda de `CARGA_*`, la de atribución en commits y `git status` vacío.
- **Escáneres:** `red-team-fuzzer` da 0 hallazgos altos y 5 medios, que son claves ficticias en tests del frontend. `universal-pattern-detector` da 0 altos y 1 medio, de semgrep en `BaseDialog.test.tsx`.

**Tareas 1 a 6:** los rojos se corrieron en worktrees desechables y los verdes salieron con `exit=0`. No hay commits nuevos de código de producción; el r4 solo agrega tests.

**Seguridad y alcance:** los cinco commits del r4 tocan solo tests. No aparecen secretos, Docker, push, ni cambios en workflows, `conftest`, `pyproject` o migraciones. `dnc.run_sweep` (`backend/app/services/dnc.py:284-300`) corre solo en local y no sale a la red.

**Una desviación menor, que no bloquea:** el plan decía que el r4 agrega solo cuatro commits, y hay un quinto (`3b39118`, solo estilo). Hacía falta porque el texto literal del plan no pasaba `ruff check` del CI. No cambia ninguna aserción.

**Queda para ti antes del merge:** correr `make test-caddy` con Docker, porque los tests vivos de Caddy no se pueden correr en este carril.

VEREDICTO: APROBADO
