# Plan: E2E «vista Año: arrastrar una cita de un mes a otro» que pase cualquier día del año

Repo: discapacidad-graneros (muni-graneros). Worktree: `~/ai-worktrees/discapacidad-e2e-calendario`,
rama `bugfix/claude-e2e-calendario-fin-de-anio-20261130`, base `origin/develop` @ c3fac55.
Tests de aceptación ya commiteados por el arquitecto: bc8abcc y d39abaa (fechas exactas y zona,
añadido tras la crítica). Plan v1 respaldado en `plan.v1-antes-de-critica.md`.

```bash
S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"
```

## Diagnóstico

**Síntoma.** Desde el 30-nov, en develop y en todo PR, falla
`e2e/tests/calendario-reagendar.spec.ts:383` › «vista Año: arrastrar una cita de un mes a otro ›
Calendario global: la cita queda guardada en el mes de destino» con
`Error: El seeder no dejó una cita visible con un día libre de otro mes` (`:208`), también en el
reintento. Run 46392423331 (PR #143): el test 19 («Mi calendario», mismo describe) pasa a las
12:42:18Z y el 20/21 («Calendario global») falla.

**Causa (confirmada, no hipótesis).**

1. El CI siembra las citas **una sola vez**: `.github/workflows/ci-cd.yml:456`
   (`db:seed --class=CitasDemoSeeder`) y `E2E_SIN_DOCKER: '1'` (`ci-cd.yml:377` y `:486`) hace que el
   `beforeEach` de resiembra del spec (`calendario-reagendar.spec.ts:26-43`) retorne sin sembrar.
   Lo que una prueba mueve, la siguiente ya no lo tiene.
2. `CitasDemoSeeder` (`database/seeders/CitasDemoSeeder.php:40-59`) siembra citas en
   `now()->addDays(dias)` con `dias` ∈ {0..9} hacia adelante. El 30-nov eso es **una** cita el 30-nov
   (i=4, 13:00, confirmada) y nueve entre el 1 y el 9-dic.
3. El test (`:383-405`) abre la vista «Año» **del año en curso** (`irAVistaAnio`, `:325-335`, con
   `mesDesplazado` recortado a diciembre, `:294-308`) y `citaYDestinoEnOtroMes` (`:162-214`) exige
   una cita futura sola en su día **y** un día libre futuro de **otro mes del mismo año**
   (`:188`, `:192-197`). Las citas de diciembre no tienen mes posterior en la vista: solo la del
   30-nov sirve como origen.
4. «Mi calendario» corre primero y arrastra justo esa cita a diciembre. Para «Calendario global»
   no queda ningún origen posible → `null` → `:208`. El reintento ve la misma base → mismo error.

**Evidencia local** (misma montura que el CI, `.superpowers/minimax/e2e-calendario/e2e-local.sh`,
30-nov 09:54 America/Santiago): 28 passed, 1 failed, el mismo test y el mismo mensaje en corrida y
reintento. Tras la corrida, en la base: la cita id 5 (la del 30-nov, 13:00) quedó en `2026-12-21`,
`updated_at 09:55:05`, primera actualización de citas del registro de actividad = el arrastre de
«Mi calendario». No queda ninguna cita con `fecha` en noviembre.

**Hipótesis descartada.** «El global tiene más de una cita por día y el filtro `length === 1` la
excluye»: falso. Los dos calendarios muestran el mismo conjunto para admin (el feed de
`CalendarioGlobal::eventos`, `app/Filament/Discapacidad/Pages/CalendarioGlobal.php:69-93`, y
`GestionaCalendario::eventosCalendario`, `app/Livewire/Discapacidad/Concerns/GestionaCalendario.php:40-47`,
devuelven todas las citas sin rango de fechas) y el 30-nov tenía una sola cita. Se la llevó la
prueba anterior.

**El defecto es de calendario, no de hoy.** Con el test actual falla **todo diciembre** aunque se
resiembre antes de cada prueba (en local sí se resiembra): en diciembre ninguna cita futura tiene un
día libre futuro en otro mes del mismo año. Y a fines de cada mes depende de cuántas citas caigan
antes del cambio de mes. El propio comentario `:159-160` lo admitía como «fallo», lo que dejó el CI
rojo en vez de probar.

**Por qué no `page.clock`.** El servidor decide con su propio reloj: `ReagendarCitaAction`
(`app/Actions/Discapacidad/ReagendarCitaAction.php:55` y `:65`) rechaza fechas anteriores a
`Carbon::today()` y el seeder siembra con `now()`. Congelar solo el navegador descuadra «hoy» entre
cliente y servidor; además FullCalendar arrastra con temporizadores y `page.clock.install` los
intervendría. Rechazado.

**Opción elegida: el test usa la vista «Año» del AÑO SIGUIENTE y el seeder deja citas para eso.**
- En la vista del año siguiente (America/Santiago) enero y febrero son siempre futuros, cualquiera
  sea el día de la corrida: el par origen/destino deja de depender del mes en curso. Borde del
  31-dic entre las 21:00 y las 24:00 de Santiago: el navegador no fija `timezoneId`, y con un runner
  en UTC FullCalendar ya abre la vista en el año nuevo. Por eso `irAVistaAnioSiguiente` pulsa ›
  **solo si** el título todavía no muestra el año calculado en Santiago (Paso 3.2); sin eso, ›
  saltaría dos años.
- El seeder siembra **cuatro** citas agendadas los días 12, 14, 19 y 21 de enero del año siguiente
  (America/Santiago), cada una sola en su día. Hacen falta ≥ 3: en CI la base se siembra una vez,
  «Mi calendario» y «Calendario global» mueven una cada uno, y el reintento de Playwright puede
  mover otra. Cuatro deja margen.
- No debilita lo que el test protege: sigue arrastrando una cita entre dos meses distintos de la
  vista de 12 meses, con origen y destino a la vista y sin desplazar la página durante el arrastre
  (`arrastrar`, `:92-107`), y sigue comprobando tras recargar que quedó guardada. Lo que deja de
  cubrir —«la vista Año del año en curso se abre en el mes actual» y «todos los días son
  alcanzables»— ya lo cubren `:556-577` y `:365-379`, que no se tocan.
- El feed no filtra por rango (ver arriba), así que `fechasDeLasCitas` (`:221-234`) ve la cita del
  año siguiente tras recargar, igual que hoy ve las de diciembre desde la vista de noviembre.
- En la vista multiMonth, ‹ › saltan de año (`resources/js/calendario-comun.js:49-54`) y
  `desplazarAlMesEnCurso` (`:132-144`) solo actúa al montar la vista; en el año siguiente no
  encuentra el mes en curso y no desplaza nada.
- **Geometría medida, no supuesta** (test de exploración con el E2E local, no commiteado; Desktop
  Chrome a 1280×720; título de la vista `2026` → `2027` tras ›; enero centrado con
  `scrollIntoView({ block: 'center' })`):
  - «Mi calendario»: enero en top 138 / left 266 y febrero en top 138 / left 750 (484×444 cada uno,
    2 columnas); header fijo hasta y=56. Las 31 celdas de enero y las 28 de febrero quedan enteras
    en pantalla, bajo el header. Marzo empieza en y=582 (0 celdas a la vista).
  - «Calendario global»: enero 202 / 361 y febrero 202 / 800 (439×396, 2 columnas); header hasta
    y=64. Las 31 + 28 celdas quedan a la vista.

**Rojo demostrado por el arquitecto (antes de cualquier cambio de código).**
- Pest, `tests/Feature/Seeders/CitasDemoSeederVistaAnioTest.php` (commits bc8abcc y d39abaa, ver
  Tarea 1): `Tests: 4 failed`. Tres son los instantes 30-nov 09:41, 15-dic 12:00 y 10-mar-2027, con
  `Failed asserting that 0 is equal to 3 or is greater than 3.`. El cuarto es el de fechas exactas con
  la app en UTC: `Failed asserting that two arrays are identical.`. El instante 31-dic 23:30 del
  dataset pasa por casualidad (los `dias` 1..9 caen en enero), y el caso de fechas exactas es el que
  sí lo discrimina. El de idempotencia pasa. Las dos `!` son avisos de entorno (algún código intenta leer el archivo de
  entorno inexistente en el worktree), no fallos.
- E2E local con `e2e-local.sh`: el fallo de CI reproducido tal cual (ver Evidencia).

**Configuración de Playwright relevante** (`e2e/playwright.config.ts`): `workers: 1`,
`fullyParallel: false` (orden fijo: «Mi calendario» siempre antes que «Calendario global»),
`retries: 1`, `webServer` con `php ../artisan serve --no-reload` y `reuseExistingServer: !CI`,
`BASE_URL` configurable, `locale: 'es-CL'`, sin `timezoneId` (el navegador usa la zona del host; por
eso el spec calcula «hoy» con `Intl` en America/Santiago).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de datos de prueba y de la
  navegación de un test (cuatro citas más en un seeder y un helper de Playwright); no hay tres
  casos ni un acoplamiento probado que justifiquen introducir uno.

## Tarea 1: el arrastre entre meses de la vista «Año» se prueba en el año siguiente

**Archivos que se tocan (solo estos):**
- `database/seeders/CitasDemoSeeder.php`
- `e2e/tests/calendario-reagendar.spec.ts`

**Archivo de aceptación (NO se toca):** `tests/Feature/Seeders/CitasDemoSeederVistaAnioTest.php`,
commiteado en bc8abcc y d39abaa; copia idéntica en
`.superpowers/minimax/e2e-calendario/aceptacion/CitasDemoSeederVistaAnioTest.php`.
sha256 (ya pasado por Pint, que da `passed` sin cambios):
`bbddefa7152bead8f68c86b0520b8de1dcef7fdab8c36c25b8981d0d86cb1542`. Tiene 6 casos:
- Dataset de 4 instantes congelados en America/Santiago (30-nov-2026 09:41, 15-dic-2026 12:00,
  31-dic-2026 23:30 y 10-mar-2027 10:00): tras `CitasDemoSeeder` tiene que haber **≥ 3 días de enero
  del año siguiente con una sola cita, agendada o confirmada, posteriores a hoy**.
- Con `config(['app.timezone' => 'UTC'])`, `date_default_timezone_set('UTC')` y el instante
  31-dic-2026 23:30 de Santiago, las citas con el motivo
  `'Control anual de la credencial (demostración de la vista Año).'` son **exactamente**
  `2027-01-12`, `2027-01-14`, `2027-01-19` y `2027-01-21`, todas `agendada`.
- Resembrar no duplica.

**Scripts de apoyo (ya escritos, no se tocan; los dos sin archivos de entorno, todo por
variables).** Los dos usan `PHP_BIN` (por defecto `php8.4`) para artisan y Pest.
`e2e-local.sh` aborta si el `php` del PATH, que es el que usa el `webServer` de Playwright, no es
el mismo binario. En el Xeon, `php` → `/usr/bin/php8.4` (8.4.28). `php8.5` existe pero no trae
`dom`, `xml`, `intl` ni `zip`, y `composer install` falla con él. El CI corre 8.5
(`ci-cd.yml:122`, `:388`; `composer.json` pide `^8.4` con `platform.php` 8.5), así que
**verificar con 8.4 en local es una limitación declarada**: el CI del PR corre en 8.5.
- `.superpowers/minimax/e2e-calendario/pest-local.sh [rutas]`: MariaDB efímera
  `discap-e2ecal-mariadb-test`, `migrate:fresh` + `shield:generate` + `db:seed`, y Pest.
- `.superpowers/minimax/e2e-calendario/e2e-local.sh [spec] [args de playwright]`: monta el job `e2e`
  del CI (MariaDB `discap-e2ecal-mariadb-e2e`, Redis `discap-e2ecal-redis-e2e`, siembra una vez con
  `CitasDemoSeeder`, `E2E_SIN_DOCKER=1`, `CI=1`, `BASE_URL=http://localhost:8765`), compila Vite si
  falta `public/build/manifest.json` y corre Playwright con `--project=chromium`. Sin argumentos,
  el spec del calendario completo.
- `vendor/` ya está instalado en el worktree (composer install con php8.4); `e2e/node_modules`,
  `node_modules` y `public/build` también quedaron del rojo del arquitecto.

### Paso 1 — rojo (antes de tocar código)

```bash
cd ~/ai-worktrees/discapacidad-e2e-calendario
bash $S/verificar.sh e2e-calendario 1 --rojo '~/bin/carga-segura discap-e2ecal-pest -- bash .superpowers/minimax/e2e-calendario/pest-local.sh tests/Feature/Seeders/CitasDemoSeederVistaAnioTest.php'
```
Esperado: sale 0 (el comando falla): `Tests: 4 failed`; tres con `Failed asserting that 0 is equal
to 3 or is greater than 3.` y uno con `Failed asserting that two arrays are identical.`

```bash
bash $S/verificar.sh e2e-calendario 1 --rojo '~/bin/carga-segura discap-e2ecal-e2e -- bash .superpowers/minimax/e2e-calendario/e2e-local.sh tests/calendario-reagendar.spec.ts --grep "arrastrar una cita de un mes a otro"'
```
Esperado (válido mientras la fecha sea del 30-nov al 31-dic-2026): sale 0; «Mi calendario» pasa y
«Calendario global» falla con `El seeder no dejó una cita visible con un día libre de otro mes`.
Si corre en enero de 2027 o después y el E2E viejo pasa, registrar ese hecho en `verificacion.txt`
con la fecha y seguir: el rojo independiente de la fecha es el de Pest.

### Paso 2 — corrección en `database/seeders/CitasDemoSeeder.php`

- Los 14 registros actuales de `$plan` (`:40-55`) quedan **idénticos y en el mismo orden** (el índice
  decide persona y hora; el comentario de `:39` lo exige).
- Después del bucle actual, sembrar 4 citas más con este contrato exacto:
  - `$eneroSiguiente = Carbon::now('America/Santiago')->addYearNoOverflow()->startOfYear();`
    (`Illuminate\Support\Carbon`). La zona va **explícita**: debe coincidir con la que usa el spec
    (`Intl.DateTimeFormat(..., { timeZone: 'America/Santiago' })`), aunque `config('app.timezone')`
    quedara en UTC por defecto (`config/app.php:68`).
  - Días de enero: `[12, 14, 19, 21]`, en ese orden; índice `$i = count($plan) + $j` (14..17).
  - Misma clave de `firstOrCreate` que hoy (`persona_id`, `fecha` = `$eneroSiguiente->copy()->setDay($dia)->toDateString()`,
    `hora` = `sprintf('%02d:00', 9 + ($i % 6))`), persona `$personas[$i % count($personas)]`,
    `tipo_atencion_id` `$tipos[$i % count($tipos)]`, `user_id` y `profesional_user_id` = `$profesional->id`,
    `estado` = `EstadoCita::Agendada->value`, `motivo` =
    `'Control anual de la credencial (demostración de la vista Año).'`.
  - Comentario de 2-4 líneas que diga para qué existen (el E2E «vista Año: arrastrar una cita de un
    mes a otro» usa el año siguiente; hacen falta ≥ 3 porque en CI se siembra una vez y lo corren
    dos calendarios más el reintento).
- **Solo se agregan líneas**: ninguna línea existente del seeder se borra ni se modifica. Eso
  incluye no extraer el `firstOrCreate` a un método; se acepta duplicarlo en el bloque nuevo. El
  `use Illuminate\Support\Carbon;` es una línea agregada. Lo comprueba el Paso 4 con `git diff`
  contra c3fac55.

### Paso 3 — corrección en `e2e/tests/calendario-reagendar.spec.ts`

1. Junto a `mesDesplazado` (`:287-308`), agregar:
   ```ts
   /**
    * Año (America/Santiago) que sigue al de `ahora`. La vista «Año» de ese año tiene
    * enero y febrero siempre en el futuro, sea cual sea el día de la corrida.
    */
   function anioSiguiente(ahora: Date = new Date()): number {
     const anio = Number(new Intl.DateTimeFormat('en-CA', {
       timeZone: 'America/Santiago',
       year: 'numeric',
     }).format(ahora));

     return anio + 1;
   }

   test('anioSiguiente cruza el año en America/Santiago', () => {
     expect(anioSiguiente(new Date('2026-11-30T12:41:00.000Z'))).toBe(2027);
     // 31-dic 23:30 en Santiago es ya 1-ene en UTC: manda la zona de Santiago.
     expect(anioSiguiente(new Date('2027-01-01T02:30:00.000Z'))).toBe(2027);
     expect(anioSiguiente(new Date('2027-03-10T13:00:00.000Z'))).toBe(2028);
   });
   ```
2. Junto a `irAVistaAnio` (`:321-335`, que **no se toca**: la usa `:374`), agregar:
   ```ts
   /**
    * Pasa a la vista de los 12 meses del AÑO SIGUIENTE y deja enero a la vista. En la
    * vista multiMonth › salta de año. El año en curso no sirve: en diciembre no tiene
    * mes posterior y a fin de mes puede no quedar ninguna cita movible antes del cambio.
    */
   async function irAVistaAnioSiguiente(page: Page): Promise<number> {
     const anio = anioSiguiente();

     await page.locator('.fc-multiMonthYear-button').click();
     await page.locator('.fc-multimonth-month').first().waitFor({ timeout: 20_000 });
     // El navegador usa la zona del host: el 31-dic entre las 21:00 y las 24:00 de Santiago,
     // un runner en UTC ya abre la vista en el año nuevo. Solo se avanza si hace falta.
     const titulo = page.locator('.fc-toolbar-title').first();
     if (!(await titulo.innerText()).includes(String(anio))) {
       await page.locator('.fc-next-button').first().click();
     }
     await expect(titulo).toContainText(String(anio));

     const enero = page.locator(`td[data-date^="${anio}-01"]`).first();
     await enero.waitFor({ timeout: 20_000 });
     await enero.evaluate((td) => td.closest('.fc-multimonth-month')!.scrollIntoView({ block: 'center' }));
     await page.waitForTimeout(600);
     await page.locator(`td[data-date^="${anio}-01"] .fc-event`).first().waitFor({ timeout: 20_000 });

     return anio;
   }
   ```
3. En el test de `:383-405`: reemplazar `await irAVistaAnio(page, 2);` por
   `const anio = await irAVistaAnioSiguiente(page);` (y ajustar el comentario de `:386-387`), y
   justo después de obtener `par` agregar:
   ```ts
   expect(par.origen.startsWith(`${anio}-`), 'la cita de origen tiene que ser del año siguiente').toBe(true);
   expect(par.destino.startsWith(`${anio}-`), 'el día de destino tiene que ser del año siguiente').toBe(true);
   ```
   El resto del test (arrastre sin desplazar, recarga y comprobación por id) queda igual.
4. Corregir el comentario de `citaYDestinoEnOtroMes` (`:154-161`): ya no dice «por ejemplo en
   diciembre»; dice que el test la usa sobre la vista del año siguiente, que siempre tiene par si el
   seeder dejó las citas de enero, y que un dato ausente sigue siendo un fallo. La lógica de la
   función **no cambia** (sigue exigiendo cita única en su día, destino libre, futuro, de otro mes y
   todo a la vista).
5. No tocar ninguna otra prueba ni helper del archivo.

### Paso 4 — verde

```bash
cd ~/ai-worktrees/discapacidad-e2e-calendario
bash $S/verificar.sh e2e-calendario 1 'echo "bbddefa7152bead8f68c86b0520b8de1dcef7fdab8c36c25b8981d0d86cb1542  tests/Feature/Seeders/CitasDemoSeederVistaAnioTest.php" | sha256sum -c -'
bash $S/verificar.sh e2e-calendario 1 '! git -c core.fsmonitor= diff -U0 c3fac55 -- database/seeders/CitasDemoSeeder.php | grep -E "^-[^-]"'
bash $S/verificar.sh e2e-calendario 1 '~/bin/carga-segura discap-e2ecal-pest -- bash .superpowers/minimax/e2e-calendario/pest-local.sh tests/Feature/Seeders'
bash $S/verificar.sh e2e-calendario 1 'cd e2e && npx tsc --noEmit --listFiles > ../.superpowers/minimax/e2e-calendario/tsc.txt 2>&1; grep -q "tests/calendario-reagendar.spec.ts" ../.superpowers/minimax/e2e-calendario/tsc.txt && ! grep -E "calendario-reagendar\.spec\.ts\([0-9]+,[0-9]+\): error" ../.superpowers/minimax/e2e-calendario/tsc.txt'
bash $S/verificar.sh e2e-calendario 1 '~/bin/carga-segura discap-e2ecal-e2e -- bash .superpowers/minimax/e2e-calendario/e2e-local.sh tests/calendario-reagendar.spec.ts --grep "arrastrar una cita de un mes a otro|anioSiguiente" --retries=0'
```
Esperado: sha `OK`; el `git diff` contra c3fac55 sin líneas borradas del seeder (el comando sale
0); Pest de `tests/Feature/Seeders` sin fallos (incluye los 6 casos de aceptación y
`DemoSeederTest`); `tsc` sin errores en `calendario-reagendar.spec.ts` (develop ya trae 1 error ajeno, `tests/a11y.spec.ts(14,34) TS7006`, fuera de alcance: por eso el filtro); E2E: `anioSiguiente` y los **dos** «la cita queda
guardada en el mes de destino» en verde con `--retries=0`: un verde que solo llega al reintento sale
distinto de 0 y queda en rojo en `verificacion.txt`.

Commit (sin `--no-verify`, sin atribución a la IA, mensaje en español con el porqué):
```bash
git -c core.fsmonitor= commit --only -m "<mensaje>" -- database/seeders/CitasDemoSeeder.php e2e/tests/calendario-reagendar.spec.ts
```
Si el pre-commit corre Pint y cambia el seeder, el commit lleva el archivo tal como lo deja Pint.

**Criterios de aceptación**
- El test de aceptación no cambió (sha idéntico) y pasa en sus 6 casos.
- Los 14 registros originales del seeder siguen iguales y en su orden; hay exactamente 4 citas
  nuevas, agendadas, del 12, 14, 19 y 21 de enero del año siguiente en America/Santiago.
- El E2E del arrastre en vista «Año» usa el año siguiente, pasa en los dos calendarios con la base
  sembrada una sola vez (`E2E_SIN_DOCKER=1`), sin reintento, y comprueba que origen y destino son
  del año siguiente y de meses distintos.
- `citaYDestinoEnOtroMes`, `arrastrar`, `irAVistaAnio` y `mesDesplazado` conservan su lógica.

## Verificación final

```bash
cd ~/ai-worktrees/discapacidad-e2e-calendario
bash $S/verificar.sh e2e-calendario final '~/bin/carga-segura discap-e2ecal-e2e -- bash .superpowers/minimax/e2e-calendario/e2e-local.sh'
bash $S/verificar.sh e2e-calendario final '~/bin/carga-segura discap-e2ecal-phpstan -- php8.4 ./vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh e2e-calendario final 'php8.4 vendor/bin/pint --test database/seeders/CitasDemoSeeder.php tests/Feature/Seeders/CitasDemoSeederVistaAnioTest.php'
bash $S/verificar.sh e2e-calendario final 'red-team-fuzzer .'
bash $S/verificar.sh e2e-calendario final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh e2e-calendario final 'docker stop discap-e2ecal-mariadb-test discap-e2ecal-mariadb-e2e discap-e2ecal-redis-e2e'
```
Esperado: el spec del calendario **completo** en verde, con el `retries` del config: `30 passed` (29
del spec, incluido `anioSiguiente`, más 1 de setup), 0 failed, 0 flaky. PHPStan sin
errores (analiza `app/`; el seeder no entra, se corre igual por regla); Pint `passed`; los dos
escáneres con salida 0; contenedores detenidos (no borrados). `git status --short` vacío al final.

## Reglas para el constructor

- git siempre con `-c core.fsmonitor=`; commits con `--only`; sin `--no-verify`; sin `HEAD~1`; sin
  push ni PR.
- Ningún comando nombra el archivo de entorno de Laravel; los scripts de apoyo ya pasan todo por
  variables.
- Todo lo pesado (Pest, E2E, PHPStan, builds) va por `~/bin/carga-segura`. Prohibido exportar,
  fijar o tocar cualquier variable `CARGA_*`.
- Nada de `rm -rf` ni `mv` sobre `vendor/` o `node_modules/`.
- No emular `prefers-reduced-motion` en el E2E: con reducción de movimiento la auto-navegación se
  desactiva a propósito (`resources/js/calendario-comun.js:56-61`) y la prueba de `:411` dejaría de
  medir lo que mide. Si se usa el MCP de Playwright para mirar algo a mano, ahí sí: emular
  `prefers-reduced-motion: reduce` y cerrar el navegador al terminar.
- No editar el plan, el test de aceptación ni los scripts de `.superpowers/minimax/e2e-calendario/`.

## Fuera de alcance

- `.github/workflows/ci-cd.yml` (la siembra única en CI es correcta; el comentario de `:451-455`
  sigue siendo cierto).
- `ReagendarCitaAction`, los feeds de eventos y cualquier código de `app/` o `resources/`.
- Las demás pruebas del spec, incluidas `avanzarHastaUnDiaLibre`, `fechaDeUnaCitaMovible` y el
  test «la vista Año se abre mostrando el mes actual» (`:556-577`), que calcula el mes con la zona
  del navegador y no con America/Santiago: riesgo latente entre las 21:00 y las 24:00 del último
  día de cada mes si el runner está en UTC; se reporta aparte, no se arregla acá.
- Que la resiembra local (`beforeEach`, `:26-43`) acumule citas movidas corrida tras corrida.
- `page.clock` y cualquier cambio de zona horaria en `playwright.config.ts`.
- Días de enero que caen en fin de semana. Con 12/14/19/21 fijos, algunos años caen en domingo:
  14 y 21 de enero de 2029, sembrados durante 2028; 12 y 19 de 2031. Nada lo rechaza:
  `ReagendarCitaAction.php:55-71` no mira el día de la semana. El recorte del domingo en la vista
  «Año» lo vigila aparte la prueba de `:365-379` (comentario `:367-371`). Si algún día se agrega
  una regla de días hábiles, habrá que sembrar saltando sábado y domingo y ajustar el caso de
  fechas exactas.
- Push, PR y merge.

## Respuesta a la crítica

1. Verde que solo llega al reintento: **aceptada**. El Paso 4 corre el E2E acotado con `--retries=0`; la corrida `final` conserva el `retries: 1` del config.
2. 31-dic con el navegador en UTC: **aceptada**. `irAVistaAnioSiguiente` pulsa › solo si el título no muestra ya el año calculado en Santiago, y la frase del diagnóstico se corrigió.
3. El contrato del seeder no era ejecutable: **aceptada**. Nuevo caso de aceptación con la app en UTC y fechas exactas `2027-01-12/14/19/21`, todas agendadas (commit d39abaa, sha `bbddefa7…`). Rojo verificado: `4 failed`. Además, ya no se permite extraer `sembrarCita`, y el Paso 4 exige con `git diff -U0 c3fac55` que no se borre ninguna línea del seeder.
4. `tsc` daba verde sin correr: **aceptada**. El chequeo usa `--listFiles` y exige ver el spec en la lista. Lo probé contra develop: el spec aparece, la salida es 0 y el único error es el ajeno de `a11y.spec.ts`. El archivo de salida queda en `.superpowers/` (ignorado), no en `/tmp`.
5. Conteo ambiguo: **aceptada**. Ahora dice «`30 passed` (29 del spec, incluido `anioSiguiente`, más 1 de setup), 0 failed, 0 flaky». Es coherente con el rojo de hoy: 28 passed y 1 failed, sobre 28 del spec más el setup.
6. Citas de línea: **aceptada**. `E2E_SIN_DOCKER` está en `ci-cd.yml:377`/`:486`, el comentario de la siembra en `:451-455` y `desplazarAlMesEnCurso` en `calendario-comun.js:132-144`. Lo verifiqué con grep.
7. PHP inconsistente: **aceptada**. Los scripts usan `PHP_BIN=php8.4` y `e2e-local.sh` aborta si el `php` del `webServer` es otro binario. Verificado: `php` → `/usr/bin/php8.4` (8.4.28), y `php8.5` no tiene `dom/xml/intl/zip`. PHPStan y Pint usan `php8.4`. Correr 8.4 en local frente a 8.5 en CI queda declarado como limitación.
8. Domingos en algunos años: **anotada en Fuera de alcance**, con los años concretos verificados con `date`. No se cambia la regla, porque ningún código rechaza domingos (`ReagendarCitaAction.php:55-71`).
- «No verificado» de la crítica, ahora comprobado:
  - `config/app.php:68` es `'timezone' => env('APP_TIMEZONE', 'UTC')` (grep).
  - El sha es el nuevo (`sha256sum` de las dos copias, idénticas).
  - `verificar.sh` agrega cada corrida con `>>` y sus marcas inicio/fin, así que varias corridas con el mismo `N` se acumulan.
  - La geometría de enero/febrero se midió con el E2E local (ver Diagnóstico): misma fila y todas las celdas a la vista, en los dos calendarios.

> Crítica del plan (29-nov): claude (claude-fable-5-2) con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

PLAN_LISTO
