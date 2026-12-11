<!-- crítica: claude (claude-fable-5-2), 2026-11-30T10:09:42-03:00 -->
**Crítica del plan `e2e-calendario`** (contrastado con el código del worktree; nada editado)

El diagnóstico y la opción elegida se sostienen contra el código. Verifiqué que ninguno de los dos calendarios restringe la navegación al año siguiente ni el arrastre (sin `validRange`/`eventAllow` en `calendario-global.blade.php:234-313` ni en `layouts/discapacidad.blade.php:232-280`), y que ambos feeds devuelven todas las citas sin rango. Los días 12/14/19/21 no chocan con los `dias` 0..9 ni el 31-dic. Las objeciones son de verificación y de un caso de borde que el plan afirma cubrir y no cubre.

1. **Un E2E que pasa al reintento da salida 0.** `e2e/playwright.config.ts:16` tiene `retries: 1` y `e2e-local.sh:70` no lo anula. El plan exige «sin reintento» (plan:243-244, :257) pero solo como inspección visual de `retry #1`; `verificar.sh` guardaría verde.
   - Corrección: en el cuarto comando del Paso 4 agregar `--retries=0` al final (`e2e-local.sh` reenvía `"$@"`). Dejar la corrida `final` con el `retries` del config.

2. **«Incluido el 31-dic a las 23:59» (plan:63-64) es falso con runner en UTC.** `anioSiguiente()` usa America/Santiago, pero el año que muestra FullCalendar sale del reloj del navegador (el config no fija `timezoneId`). El 31-dic entre las 21:00 y las 24:00 de Santiago el navegador UTC ya abre el año nuevo, `›` salta dos años y falla el `toContainText(String(anio))`.
   - Corrección: en `irAVistaAnioSiguiente`, pulsar `›` solo si hace falta: `const titulo = page.locator('.fc-toolbar-title').first(); if (!(await titulo.innerText()).includes(String(anio))) { await page.locator('.fc-next-button').first().click(); }` y después el `expect`.
   - Corregir también la frase del diagnóstico.

3. **El test de aceptación no verifica el contrato que el Paso 2 impone.** `CitasDemoSeederVistaAnioTest.php:63` solo pide `>= 3` días de enero con una cita agendada o confirmada. Pasaría con otros días, otra cantidad, o con `now()->addYear()` en la zona de la app.
   - La zona explícita no la discrimina nadie: el caso «31-dic 23:30» pasa ya hoy por casualidad (plan:86), y `pest-local.sh:27` fija `APP_TIMEZONE=America/Santiago`.
   - Los criterios «exactamente 4, agendadas, 12/14/19/21» y «los 14 originales iguales» (plan:254-255) quedan sin comprobación ejecutable.
   - Corrección (el arquitecto, antes de sellar; cambia el sha de plan:113 y :236): agregar un caso que, con `config(['app.timezone' => 'UTC'])` y `date_default_timezone_set('UTC')` y el instante `2026-12-31 23:30` de Santiago, exija que las citas con el motivo `'Control anual de la credencial (demostración de la vista Año).'` sean exactamente `['2027-01-12','2027-01-14','2027-01-19','2027-01-21']`, todas `agendada`.
   - Para los 14 originales, agregar al Paso 4: `bash $S/verificar.sh e2e-calendario 1 '! git -c core.fsmonitor= diff -U0 bc8abcc -- database/seeders/CitasDemoSeeder.php | grep -E "^-[^-]"'` (ninguna línea borrada). Si se permite extraer `sembrarCita` esto fallará: quitar ese permiso (plan:165-167) o acotar el grep a `"^-.*'dias' =>"`.

4. **El chequeo de `tsc` (plan:238) da verde si `tsc` no corre.** `! npx tsc --noEmit 2>&1 | grep -E "calendario-reagendar…"` pasa igual si `npx` no encuentra TypeScript o falla antes de analizar.
   - Corrección: `cd e2e && npx tsc --noEmit --listFiles > /tmp/tsc-e2ecal.txt 2>&1; grep -q "tests/calendario-reagendar.spec.ts" /tmp/tsc-e2ecal.txt && ! grep -E "calendario-reagendar\.spec\.ts\([0-9]+,[0-9]+\): error" /tmp/tsc-e2ecal.txt`.

5. **El conteo esperado en la verificación final (plan:272) es ambiguo.** El spec tiene hoy 28 tests, más el setup = 29, coherente con «28 passed, 1 failed» (plan:38). «30 tests + setup» se lee como 31.
   - Corrección: «`30 passed` (29 del spec, incluido `anioSiguiente`, + 1 de setup), 0 failed, 0 flaky».

6. **Citas de línea erróneas en el diagnóstico.** `E2E_SIN_DOCKER` está en `ci-cd.yml:377` y `:486`, no en `:470`. El comentario de la siembra es `:451-455`. `desplazarAlMesEnCurso` es `calendario-comun.js:132-144`.

7. **PHP inconsistente entre comandos.** La verificación final usa `php8.4 vendor/bin/pint` (plan:267) y `vendor/` se instaló con 8.4 (plan:127). Los scripts usan `php` a secas (`pest-local.sh:36-40`, `e2e-local.sh:51-54`) y el CI corre 8.5 (`ci-cd.yml:122`, `:388`).
   - Corrección: usar el mismo binario en todo y declararlo; si en el Xeon `php` no es 8.5, decirlo como limitación.
   - No verifiqué qué versión resuelve `php` en el Xeon ni el `require.php` de `composer.json`.

8. **Riesgo latente no declarado en «Fuera de alcance».** Los días fijos 12/14/19/21 caen en domingo algunos años (14 y 21 de enero de 2029, que se siembran durante 2028). Hoy nada lo rechaza (`ReagendarCitaAction.php:55-71` no mira el día de la semana; `spec:367-371` documenta el recorte de domingo ya corregido).
   - Corrección: anotarlo, o elegir los días en el seeder saltando sábado y domingo. Si se hace lo segundo, el test del punto 3 debe calcular los días igual.

**Sin objeción de seguridad:** el cambio no agrega endpoints, entrada de usuario ni secretos; las citas nuevas reutilizan personas ya sembradas. `CitasDemoSeeder` no tiene guarda de entorno (`CitasDemoSeeder.php:25-36`), pero es preexistente y solo corre por `--class` explícito.

**No verificado:** `config/app.php:68`, el sha256 de plan:113, que `verificar.sh` acumule varias corridas con el mismo `N`, y la geometría real de enero/febrero a 1280×720 (solo la prueba el E2E del Paso 4).

CRITICA: OBJECIONES
