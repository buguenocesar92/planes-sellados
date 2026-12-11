# Reporte req-nucleo — ronda 2

Commits (rama feature/req-nucleo, sin push):
- 7d1bf70 Tarea 1 · 577097f Tarea 2 · f848280 Tarea 3 · ae854d1 Tarea 4 · cd932fb fix T4
- 6c2aaaf Tarea 5 · 6c01c01 Tarea 6 · 075b5d0 fix T6

Verificación (verificacion.txt, todas con exit=0):
- T1 4 · T2 8 · T3 5 + fixtures-identicos · T4 8 · T5 8 · T6 3 + PHPStan [OK] + Pint --test passed.
- final: módulo 36 (174 aserciones); MigracionesPortables + LosTestsDelGeneradorNoViajan verdes;
  red-team-fuzzer 0/0; universal-pattern-detector 0 ALTO, 0 MEDIO, 5 BAJO (olores de tamaño; el plan
  prohíbe introducir Builder/Command).
- Los «warnings» de Pest son solo de dotenv: el worktree no tiene archivo de entorno y no se creó.

Desvíos respecto del plan (todos más estrictos, ningún test cambiado):
1. RequerimientoClarificacion: el candado mira también el requerimiento_id ORIGINAL (si no, mover una
   clarificación de un sellado a otro sin sellar la sacaba del snapshot).
2. RequerimientoPolicy::update exige view() (si no, update_requerimiento editaba requerimientos ajenos
   del tenant que el usuario no puede ver: IDOR).
3. Un update rechazado por RequerimientoSellado descarta los campos sellados sucios (el test de T4
   reutiliza el modelo tras el rechazo).
4. Requerimiento y RequerimientoVersion guardan JSON con JSON_PRESERVE_ZERO_FRACTION (un 1.0 que
   volviera como 1 cambiaría la huella del sello). Requerimiento castea solicitante_id a integer.
5. TransicionRechazada además expone `accion` (readonly) para armar el mensaje del plan.
6. Pint pasó el FQCN de ValidadorTransicionesTest a un `use` (requisito de `pint --test` del plan).

Hallazgo sobre test existente (fuera de alcance, no tocado):
- tests/Feature/MigracionesPortablesTest.php:71 `tablasDe()` usa getTableListing() sin esquema: en
  MariaDB lista todas las bases visibles. Si `sistema_test` tiene tablas (las deja Arranque::preparar
  de la suite del módulo, o cualquier corrida previa), el caso MariaDB falla con «migrate:reset dejó
  tablas del proyecto». Es el mismo defecto que se corrigió en el test del módulo en la ronda 1.
  Para registrar el paso 2 de la final se recreó la base desechable sistema_test (contenedor
  req-nucleo-mariadb-test) y se repitió: verde. El rojo previo queda en verificacion.txt.

Deuda señalada:
- viewAny acepta create_requerimiento (lo fija el plan y su test): la LISTA de un solicitante debe
  filtrarse por solicitante_id en la capa Filament (R5) o quedará expuesta la de todo el tenant.

## Ronda 2 (revision-1.md)

1. Warnings de Pest: la causa era el `.env` ausente en el worktree (phpdotenv avisaba en cada test). El arnés ya
   monta un archivo de entorno vacío; no se creó `.env` ni se tocó `pest.sh`. Repetidas con `verificar.sh` las
   tareas 1 a 6 y la final: todas dicen literalmente `Tests: N passed`, sin warnings.
   Conteos actuales: T1 4, T2 8, T3 5, T4 8, **T5 9** (8 del plan + 1 de la ronda), **T6 4** (3 + 1), **final 38**
   (36 + 2). La diferencia con el plan son exactamente los dos tests nuevos que pidió la revisión.
2. MigracionesPortablesTest: reproducido dos veces en serie (módulo → portables): falla las dos. Control: con
   `sistema_test` vaciada, un test existente ajeno al módulo (`tests/Feature/EscritorioTest.php`) seguido de
   portables falla igual; portables solo, con `sistema_test` vacía, pasa. Las tablas que reporta (`users`,
   `personas`, `headless_rebuild_outbox`…) están en `sistema_test`, no en `sistema_portabilidad_test` (consultado
   en information_schema). Causa: `tablasDe()` (tests/Feature/MigracionesPortablesTest.php:71) usa
   `getTableListing()` sin esquema y en MariaDB lista todas las bases visibles. No es del módulo; queda para otro
   carril. La final 2 se registró vaciando `sistema_test` dentro del mismo comando, como indica el anexo.
3. Policy: test nuevo «editar exige poder ver» en PolicyTest.php (rojo con la línea revertida a
   `mismoTenant()`, verde con `view()`). Commit 132bd6a.
4. VencerEmergencias: `lazyById(config('requerimientos.vencer_lote', 200))` en vez de `orderBy('id')->each()`;
   clave `vencer_lote` en el config del módulo. Rojo registrado con el lote ya leído de config pero aún paginando
   por OFFSET (`->each($fn, $lote)`): «Vencidas: 2» de 3, el salto exacto que describía la revisión. Con
   `lazyById`, verde. Commit 4d0730e.
