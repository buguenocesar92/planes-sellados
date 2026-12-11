Revisé el plan contra `tools/ci/cambios-por-ruta.sh`, `tools/ci/ci-listo.sh`, `.github/workflows/ci.yml` (sin commit), `tests/Feature/JobsLivianosEnGitHubTest.php`, `tests/Unit/FiltrosPorRutaDelCiTest.php`, `critica-plan-r1.md` y `~/.local/share/arquitecto-carriles/lint-workflows.sh`. Lo central se sostiene:

- Los `if` literales están en `ci.yml:283`, `586`, `926` y `963`.
- El `e2e-android` de `ci.yml:1185` exige que `tests` venga en `success`, o saltado solo si `probado=true`. El análisis del acoplamiento es correcto: ningún prefijo exento calza con la regex de `cambios-terreno` en `ci.yml:1169`.
- `ya-probado` solo se puede saltar en el PR develop→main y en el push a main (`ci.yml:165-170`). Por eso `probado=true` y el filtro nunca se combinan.

Quedan estas objeciones:

1. **Uno de los casos de control del candado de deriva no lo detecta ninguna de las reglas que el plan especifica.**
   - El plan (líneas 216-220) exige detectar `$x = base_path('vision').'/app';`.
   - La regex `/['"](vision|transcriptor)['"]\s*\.\s*['"]\/?(app|tests)/` necesita un `.` justo después de la comilla de cierre. En ese caso viene `)`: en `'vision').'/app'` no calza.
   - La regla combinada tampoco lo atrapa, porque la línea no tiene `glob(`, `scandir(` ni nada parecido. El literal `vision/app` tampoco aparece en la línea.
   - El constructor «al pie de la letra» tiene un test de control que no puede pasar, o inventará una regex propia.
   - **Corrección:** cambiar la regex a `/['"](vision|transcriptor)['"]\s*\)?\s*\.\s*['"]\/?(app|tests)/`, y añadir de control `'vision'.'/app'` (sin paréntesis).

2. **La regla «`dirname(__DIR__, N)` sin subcarpeta» es ambigua y puede fallar sobre código existente sin que el plan lo haya medido.**
   - No se define qué es «sin subcarpeta». Por ejemplo, ¿`dirname(__DIR__)` desde `tests/Feature` cuenta? Ese recorrido es `tests/`, que es inofensivo.
   - Tampoco se define cómo tratar `dirname(__DIR__, 2).'/resources'`.
   - Lo único medido (líneas 230-231) es `ls-files`, no los iteradores con `dirname(__DIR__…)` o `base_path()`.
   - **Corrección:** definir el hallazgo como el argumento exacto `base_path()`, `base_path('')` o `dirname(__DIR__, N)` seguido inmediatamente de `)`, con cualquier N. Registrar en el plan el resultado de ese barrido sobre `tests/**` antes de sellar, o aceptar explícitamente que un hallazgo ahí va a `bloqueo.md`.

3. **«Ninguna ruta de `FAKE_CAMBIOS` en la salida» se rompe con las líneas vacías.**
   - En los casos d (`FAKE_CAMBIOS = ''`) y g2 (líneas vacías), partir por `\n` produce `''`.
   - `expect($log)->not->toContain('')` falla siempre.
   - **Corrección:** escribir en el plan «las rutas no vacías de `FAKE_CAMBIOS` (`array_filter(explode("\n", …))`)».

4. **Al comando de verificación le falta comprobar `actionlint`.**
   - `lint-workflows.sh:21` llama a `actionlint`. Si no está instalado, sale como hallazgo `actionlint|ERROR` y el comando falla con un código distinto de 3.
   - El constructor lo trataría como un defecto del código y no como una herramienta faltante.
   - **Corrección:** agregar `command -v actionlint >/dev/null` (y `python3`, que el script también usa) dentro del bloque `{ …; } || { echo "falta herramienta"; exit 3; }`.

5. **No está claro dónde va `env.NECESIDADES`.**
   - La línea 130 lo describe como el `env` del paso que corre `ci-listo.sh`.
   - El código actual lo tiene a nivel de job (`ci.yml:1768-1769`).
   - La aserción de la línea 206 («`ci-listo` tiene `env.NECESIDADES`») admite las dos lecturas.
   - **Corrección:** fijar una sola: `jobs.ci-listo.env.NECESIDADES` (job), como ya está, y que el test lea esa clave.

6. **Hay ambigüedad entre «un único `printf`» (línea 65) y la regla 0.**
   - Hoy hay dos `printf`: el de `escribir_decision` (`cambios-por-ruta.sh:25`) y el del trap (`:12`).
   - Un implementador literal podría desarmar el trap para dejar un solo `printf`. Eso rompería la aserción de estructura de la línea 197, que exige que el cuerpo del trap contenga `pest=true`…
   - **Corrección:** redactar «cada camino de salida escribe las cuatro claves con un único `printf`; el trap tiene el suyo».

7. **La redacción de los rechazos sin job es indefinida.** Las líneas 96-99 exigen `::error::<job> <result>` también para `NECESIDADES` vacío o inválido, y para «falta la clave X», donde no hay `<job>` ni `<result>`.
   - **Corrección:** fijar los textos exactos: `::error::NECESIDADES inválidas` y `::error::<clave> missing`, que son los actuales (`ci-listo.sh:11` y `:17`). Que los casos los exijan con `toContain`.

8. **Los números de línea de `ci.yml` del diagnóstico son de develop, no del árbol de trabajo.**
   - Por ejemplo, `:256/559/899/936`, `:1154`, `:1158`, `:1142`, `:513` hoy son `:283/586/926/963`, `:1181`, `:1185`, `:1169`, `:540`.
   - El constructor parte del árbol sin commit y va a buscar en la línea equivocada.
   - **Corrección:** citar los números del árbol de trabajo, o indicar «(números de develop)» junto a cada cita.

CRITICA: OBJECIONES
