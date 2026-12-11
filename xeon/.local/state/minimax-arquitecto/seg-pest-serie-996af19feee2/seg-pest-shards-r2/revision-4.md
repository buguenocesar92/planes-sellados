Reviso la ronda 4 de `seg-pest-shards-r2`: diff, tests y `verificacion.txt`. Mi veredicto es aprobar.

**La revisión anterior (ronda 3) no dejó pendientes.** Ya había aprobado, y la nota de `docs/CI-RUNNERS-XEON.md:192` sigue como una viñeta propia. Tiene los números del run `47188443018`, los cuatro fragmentos, los pasos que corren solo en el fragmento 1 y el test que lo cobra.

**Contra el plan, el diff completo desde `8326a6ec` cumple:**
- **`ci.yml`:**
  - El nombre del job es `Pint + Pest (${{ matrix.shard }}/4)` y `strategy` va justo después de `timeout-minutes`, con `fail-fast: false` y los fragmentos `[1,2,3,4]`.
  - `runs-on`, `needs`, `if`, `services` y `env` del job no cambian.
  - El paso «Pest» queda letra por letra como el bloque del plan, con `--shard` en las dos ramas (serie y paralelo).
  - Los 10 pasos únicos llevan `if: matrix.shard == 1` literal y los 9 comunes no llevan `if`.
  - `JOBS_PESADOS` lista los 4 fragmentos en orden y el comentario de arriba está actualizado.
- **Tests:**
  - `PestEnFragmentosTest` tiene los 4 casos pedidos: cuenta 19 pasos y obliga a clasificar todo paso nuevo.
  - `PestEnSerieSegunElRunnerTest` cubre las 7 filas más las 2 de propagación del código de salida, todas con salida exacta.
  - `ReleaseSinRepetirLaSuiteTest` agrega `->not->toContain('Pint + Pest')` y el caso `'el fragmento 3 de Pest falló'`, que espera `'false','false'`, lo mismo que el caso de Playwright.
- **Rojos:** los cinco están registrados y cada uno trae su comprobación con `razon-del-rojo.sh` (sale 0 en las cinco):
  - R1: 3 fallos, en la rama serie.
  - R5: 6 fallos, en la rama paralela y en «se propaga».
  - R2: 1 fallo, `fail-fast`.
  - R3: 1 fallo, `matrix.shard == 1`.
  - R4: 3 fallos, entre los dos archivos.

  Ninguno falló por un error de entorno. Los avisos `file_get_contents(/app/.env)` son el ruido conocido de un worktree sin `.env`.
- **Verificación final:**
  - Pest: 6 tests pasan y 55 salen con aviso, todos por ese mismo ruido; ningún fallo.
  - Fragmentos: son disjuntos y cubren los 9288 tests (2411, 2332, 2307 y 2238).
  - `pint --test`, `actionlint -ignore SC2012`, `red-team-fuzzer` y `universal-pattern-detector` salen 0, sin hallazgos.
- **Seguridad:** no hay inyección, IDOR, SSRF ni secretos. `PEST_FRAGMENTO` sale de la matriz, la define el propio workflow y no viene de ninguna entrada de usuario.
- **Alcance:** solo cambian los 5 archivos permitidos, más los de `.superpowers/` del plan.

**Dos observaciones que no bloquean:**
- La primera corrida del chequeo de alcance salió 1, pero solo porque `sort` ordenó distinto: el conjunto de archivos era el mismo. Las dos corridas siguientes, con el comando idéntico, salen 0. Puede que el orden cambie según el locale con que corre `verificar.sh`; en el próximo plan conviene fijar `LC_ALL=C` en ese comando.
- `needs.tests` solo lo usa `e2e-android` (`ci.yml:1155`) y lee únicamente `.result`, así que la matriz no lo rompe. No pude buscar `Pint + Pest` fuera de `ci.yml` (tests, tools, scripts, docs): esta sesión no tiene grep. Lo que sí está pendiente, y el plan lo asigna al arquitecto antes del merge del #412, es actualizar `seg-release-r2-checks-obligatorios.txt` y cerrar en el CI con los 4 jobs en verde.

VEREDICTO: APROBADO
