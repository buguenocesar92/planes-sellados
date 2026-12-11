<!-- crítica: claude (claude-fable-5-2), 2026-11-30T16:33:06-03:00 -->
**Crítica del plan `filament-5122`** — veredicto: con objeciones. Las rutas, las líneas citadas y los ayudantes existen y hacen lo que el plan dice; lo que falla es un hueco en el barrido del delta, tres pasos ambiguos y dos verificaciones que pueden pasar en vacío.

Esta sesión no tuvo Bash ni Grep (solo Read/Glob), así que lo que dependía de ejecutar o buscar va marcado NO VERIFICADO.

**Verificado contra el código**
- `composer.json:20` y `:35` (`^5.10`), `:65-68` (`post-autoload-dump` con `filament:upgrade`), `:91-92` (platform 8.5): coinciden.
- Todas las citas de `ci.yml` coinciden: `:46-261`, `:50-57`, `:59-64`, `:94-102`, `:158-165`, `:173-175`, `:180`, `:182-183`, `:188-189`, `:220-221`, `:231-252`, `:254-255`.
- `.gitignore:8` es `/public/storage`; `tests/Unit/PinDeFilamentShieldTest.php:208-215` recalcula el `content-hash`.
- Existen los 11 archivos de la verificación 8, los 5 de la 6 y `tests/Feature/AssetsDelPanelPublicadosTest.php`.
- Leí `suite.sh`, `comparar.sh`, `comparar-completa.sh`, `solo-filament.py`, `filament-todos.py`, `lock.py`, `series.py`, `audit-cero.sh`, `alcance.sh`, `composer-privado.sh`, `php85-test`, `barrido-string.py`, `normalizar-fallos.sh` y `verificar.sh`: la lógica corresponde a lo que el plan les atribuye.
- `.githooks/pre-commit:35-36` sale en 0 si no hay `.php` preparados, así que en este carril solo actúa gitleaks.
- `red-team-fuzzer:145-150` y `:200-204` aceptan `--base` y comparan la base contra el árbol de trabajo más los archivos sin seguir.

**Objeciones**

1. **El barrido no evalúa el único cambio de 5.12.2 que llega al usuario.** El Diagnóstico (línea 155) despacha `select.js` con «solo navegador; ningún test PHP lo toca», pero el cambio es que los Select descartan opciones sin etiqueta. Si algún `Select`/`SelectColumn` arma opciones desde una columna que admite nulo o vacío, esas opciones desaparecen en producción sin que nada lo detecte. El job E2E no bloquea en PR (`ci.yml:310`, `continue-on-error` en `pull_request`).
   - Corrección: antes de sellar, el arquitecto barre `Select::make`, `SelectColumn::make`, `->options(` y `->relationship(` en `app/Filament/**` y anota en el Diagnóstico, con archivo:línea, de dónde sale cada etiqueta y si puede ser nula o vacía.
   - Si alguna puede: Tarea 3 con test en rojo. Si ninguna: decirlo con la evidencia.
   - Añadir en «Final» un pendiente explícito para el arquitecto: mirar el resultado del E2E del PR y hacer un humo manual de un Select del panel.

2. **La verificación 8 de la Tarea 1 puede pasar sin probar nada.** `comparar.sh:12-14` solo detecta fallos nuevos por nombre. Si alguno de los 11 archivos ya falla en BASE por el arnés, el fallo queda enmascarado y sale 0.
   - Corrección: tras `comparar.sh`, exigir cero fallos en el subconjunto, con `&& test -z "$(bash /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh pest < …/pw5122-fill.log)"`.
   - Si hay fallos previos en esos archivos: `bloqueo.md`, porque la tarea no tiene con qué verificar el cambio de `fillForm`.

3. **`comparar.sh` no comprueba que su normalizador exista ni funcione.** No lleva `set -e` ni `pipefail` (`comparar.sh:4-14`); si `normalizar-fallos.sh` falla, `comm` recibe vacío y sale «sin fallos nuevos». Hoy el archivo existe (lo leí), pero el plan prohíbe tocar los ayudantes.
   - Corrección: en Paso 0.4 añadir `test -s /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh && test -x /home/cesar/bin/carga-segura && test -s /home/cesar/ai-worktrees/dev26/composer/composer.phar`.

4. **El humo de assets de la Tarea 2 (línea 298) contradice la regla del prefijo.** Las líneas 32-33 exigen `env SUITE_PRE="storage:link;migrate --force"` en toda corrida de `suite.sh`, y este comando no lo lleva; un ejecutor literal no sabe cuál manda.
   - Corrección: añadir el prefijo al comando.
   - Además, ese test solo mira URLs con `/vendor/` (`AssetsDelPanelPublicadosTest.php:21`) y no cubre `public/js/filament/`: pasaría igual sin republicar. Decirlo en el plan para que no cuente como evidencia de la republicación (esa la dan los `cmp` y la idempotencia).

5. **El paso posterior al commit de la Tarea 1 (líneas 259-261) es ambiguo.** «Las verificaciones que comparan `--numstat` o `sha256` contra BASE y la de alcance» no dice cuáles; la 9 usa `sha256`, pero no contra BASE.
   - Corrección: escribir «volver a registrar, con el mismo literal, las verificaciones 4 y 5 (y solo esas)».

6. **Paso 0.4 no comprueba lo que dice esperar.** Anuncia «PHP del host 8.4.x … si cambia la serie: `bloqueo.md`», pero `php -v` solo imprime.
   - Corrección: sustituirlo por `php -r "exit(PHP_VERSION_ID>=80400&&PHP_VERSION_ID<80500?0:1);"`.

7. **Los escáneres del Final son un bloqueo probable que nadie midió.** El propio plan (líneas 97-102) admite que no excluyen `public/js/filament/`, y `red-team-fuzzer:200-203` escaneará los dos `select.js` minificados. El constructor haría todo el trabajo para detenerse en Final 6/7.
   - Corrección: el arquitecto corre ahora ambos escáneres sobre los dos `select.js` de 5.12.2 (los tiene en `laravel-muni-ui-foco-primario/vendor`) y sobre `composer.lock`, y escribe el resultado en el Diagnóstico.
   - Si salen 1, decidir el tratamiento antes de sellar, no después.
   - NO VERIFICADO: las líneas `:45,491` y `:935-936,1596` que el plan cita para las exclusiones.

8. **Riesgo no nombrado: gitleaks sobre JS minificado en el commit de la Tarea 2.** `.githooks/pre-commit:18-29` escanea lo preparado. El plan lo cubre con `bloqueo.md`, pero no lo anticipa.
   - Corrección: nota en la Tarea 2: «si gitleaks marca un `select.js`, es bloqueo; no se edita `.gitleaks.toml`».
   - NO VERIFICADO: que `.gitleaks.toml` no tenga allowlist para `public/js/filament/`.

9. **El segundo rojo de la Tarea 2 (línea 283) no tiene verde con el mismo literal.** La idempotencia (línea 289) antepone `filament:upgrade`, así que no es el mismo comando, y las líneas 82-84 solo prometen «su verde nombrado en su tarea».
   - Corrección: registrar tras el commit, tal cual, `git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"`, o declarar que el verde es la verificación 2.

10. **La verificación 1a de la Tarea 2 depende del formato de `composer show`.** Si el formato difiere, o `show` consulta los repos `vcs` privados sin credencial, sale ≠ 0 y bloquea en falso. NO VERIFICADO: ese formato en Composer 2.11.3.
    - Corrección: leer `vendor/composer/installed.json` con `python3 -I` y exigir `v5.12.2` en `filament/filament`, `filament/support`, `filament/forms` y `filament/tables`.

11. **Paso redundante sin explicar (Tarea 1, pasos 3-4).** El `update` va sin `--no-install`, así que ya instala; el `install` del paso 4 no hace nada.
    - Corrección: añadir `--no-install` al update (como en la prueba en seco), o anotar que el paso 4 debe decir «Nothing to install» y que otra salida es bloqueo.

12. **Hechos del Diagnóstico que hay que re-medir antes de sellar (NO VERIFICADOS):**
    - Los literales de versión del lock de BASE (tabla de las líneas 59-70).
    - Los sha256 de los `select.js` y el mapeo `vendor/filament/filament/dist/index.js` → `public/js/filament/filament/app.js` (no hay `vendor/` en el worktree).
    - Las líneas de `fillForm` citadas y la cuenta de 76 llamadas.
    - Que ningún test afirme el literal `^5.10` o `v5.12.1`. Por nombre de archivo no aparece ninguno, pero corresponde un `grep -rnE '5\.12|\^5\.10' tests/ .github/` con la salida pegada en el Diagnóstico.
    - Que `.superpowers/` esté ignorado; si no lo está, los escáneres lo recorren como archivo sin seguir (`red-team-fuzzer:203`).
    - Que `carga-segura` no vuelque el entorno del proceso a un log (lleva `COMPOSER_AUTH`, `composer-privado.sh:10`).

Aparte del plan: el subagente de búsqueda reportó, sin que yo lo comprobara, que una regex de allowlist en `.gitleaks.toml:148-154` contendría un fragmento de un secreto histórico. Conviene revisarlo por separado.

CRITICA: OBJECIONES
