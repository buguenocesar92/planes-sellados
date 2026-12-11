# Plan: E2E «vista Año: arrastrar una cita de un mes a otro» que pase cualquier día del año

Repo: discapacidad-graneros (muni-graneros). Worktree: `~/ai-worktrees/discapacidad-e2e-calendario`,
rama `bugfix/claude-e2e-calendario-fin-de-anio-20261130`, base `origin/develop` @ c3fac55.
Test de aceptación ya commiteado por el arquitecto: bc8abcc.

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
   (`db:seed --class=CitasDemoSeeder`) y `E2E_SIN_DOCKER: '1'` (`ci-cd.yml:377` y `:470`) hace que el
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
  sea el día de la corrida (incluido el 31-dic a las 23:59): el par origen/destino deja de depender
  del mes en curso.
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
  `desplazarAlMesEnCurso` (`:130-142`) solo actúa al montar la vista; en el año siguiente no
  encuentra el mes en curso y no desplaza nada. FullCalendar pinta los meses en 2-3 columnas
  (mín. 350 px por mes, ~450 px reales según el comentario de `:367-371`): enero y febrero quedan en
  la misma fila.

**Rojo demostrado por el arquitecto (antes de cualquier cambio de código).**
- Pest, `tests/Feature/Seeders/CitasDemoSeederVistaAnioTest.php` (commit bc8abcc, ver Tarea 1):
  3 failed — 30-nov 09:41, 15-dic 12:00 y 10-mar-2027 con `Failed asserting that 0 is equal to 3 or
  is greater than 3.`; el 31-dic 23:30 pasa por casualidad (los `dias` 1..9 caen en enero) y el de
  idempotencia pasa. Las dos `!` son avisos de entorno (algún código intenta leer el archivo de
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
commiteado en bc8abcc; copia idéntica en
`.superpowers/minimax/e2e-calendario/aceptacion/CitasDemoSeederVistaAnioTest.php`.
sha256 (ya pasado por Pint, que da `passed` sin cambios):
`89c6ac597c2327ffff76d41ec0f0cfdfe0dd504f606165bd2fbf77cc1c37df4d`. Exige, con la fecha congelada
en America/Santiago el 30-nov-2026 09:41, el 15-dic-2026 12:00, el 31-dic-2026 23:30 y el
10-mar-2027 10:00, que tras `CitasDemoSeeder` haya **≥ 3 días de enero del año siguiente con una
sola cita, agendada o confirmada, posteriores a hoy**, y que resembrar no duplique.

**Scripts de apoyo (ya escritos, no se tocan; los dos sin archivos de entorno, todo por
variables):**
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
Esperado: sale 0 (el comando falla): `Tests: 3 failed` con `Failed asserting that 0 is equal to 3
or is greater than 3.`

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
- Se permite extraer el cuerpo del `firstOrCreate` a un método privado
  `sembrarCita(Persona $persona, string $fecha, int $i, EstadoCita $estado, string $motivo, array $tipos, User $profesional): void`
  (o similar) para no duplicarlo; no es obligatorio. Nada más cambia en el seeder.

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
     await page.locator('.fc-next-button').first().click();
     await expect(page.locator('.fc-toolbar-title').first()).toContainText(String(anio));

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
bash $S/verificar.sh e2e-calendario 1 'echo "89c6ac597c2327ffff76d41ec0f0cfdfe0dd504f606165bd2fbf77cc1c37df4d  tests/Feature/Seeders/CitasDemoSeederVistaAnioTest.php" | sha256sum -c -'
bash $S/verificar.sh e2e-calendario 1 '~/bin/carga-segura discap-e2ecal-pest -- bash .superpowers/minimax/e2e-calendario/pest-local.sh tests/Feature/Seeders'
bash $S/verificar.sh e2e-calendario 1 'cd e2e && ! npx tsc --noEmit 2>&1 | grep -E "calendario-reagendar\.spec\.ts"'
bash $S/verificar.sh e2e-calendario 1 '~/bin/carga-segura discap-e2ecal-e2e -- bash .superpowers/minimax/e2e-calendario/e2e-local.sh tests/calendario-reagendar.spec.ts --grep "arrastrar una cita de un mes a otro|anioSiguiente"'
```
Esperado: sha `OK`; Pest de `tests/Feature/Seeders` sin fallos (incluye el de aceptación con los 4
instantes y `DemoSeederTest`); `tsc` sin errores en `calendario-reagendar.spec.ts` (develop ya trae 1 error ajeno, `tests/a11y.spec.ts(14,34) TS7006`, fuera de alcance: por eso el filtro); E2E: `anioSiguiente` y los **dos** «la cita queda
guardada en el mes de destino» en verde **sin reintento** (en la salida no debe aparecer
`retry #1` para ellos).

Commit (sin `--no-verify`, sin atribución a la IA, mensaje en español con el porqué):
```bash
git -c core.fsmonitor= commit --only -m "<mensaje>" -- database/seeders/CitasDemoSeeder.php e2e/tests/calendario-reagendar.spec.ts
```
Si el pre-commit corre Pint y cambia el seeder, el commit lleva el archivo tal como lo deja Pint.

**Criterios de aceptación**
- El test de aceptación no cambió (sha idéntico) y pasa en sus 5 casos.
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
bash $S/verificar.sh e2e-calendario final '~/bin/carga-segura discap-e2ecal-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh e2e-calendario final 'php8.4 vendor/bin/pint --test database/seeders/CitasDemoSeeder.php tests/Feature/Seeders/CitasDemoSeederVistaAnioTest.php'
bash $S/verificar.sh e2e-calendario final 'red-team-fuzzer .'
bash $S/verificar.sh e2e-calendario final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh e2e-calendario final 'docker stop discap-e2ecal-mariadb-test discap-e2ecal-mariadb-e2e discap-e2ecal-redis-e2e'
```
Esperado: el spec del calendario **completo** en verde (30 tests + setup —los 29 de hoy más `anioSiguiente`—, 0 failed); PHPStan sin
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

- `.github/workflows/ci-cd.yml` (la siembra única en CI es correcta; el comentario de `:452-455`
  sigue siendo cierto).
- `ReagendarCitaAction`, los feeds de eventos y cualquier código de `app/` o `resources/`.
- Las demás pruebas del spec, incluidas `avanzarHastaUnDiaLibre`, `fechaDeUnaCitaMovible` y el
  test «la vista Año se abre mostrando el mes actual» (`:556-577`), que calcula el mes con la zona
  del navegador y no con America/Santiago: riesgo latente entre las 21:00 y las 24:00 del último
  día de cada mes si el runner está en UTC; se reporta aparte, no se arregla acá.
- Que la resiembra local (`beforeEach`, `:26-43`) acumule citas movidas corrida tras corrida.
- `page.clock` y cualquier cambio de zona horaria en `playwright.config.ts`.
- Push, PR y merge.

PLAN_LISTO
