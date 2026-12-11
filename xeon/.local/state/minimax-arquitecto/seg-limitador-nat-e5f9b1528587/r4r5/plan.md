# Plan

Integración 11 (R4+R5) sobre `release/claude-integracion-11-20261125` (`f96bb995`, F1/F3/F2/F5): unir, en este orden y con un merge commit `--no-ff` cada uno, la integración 10 actual (`f38ae597`), F2 plazos editables (`f0b21863`), #333 botón de búsqueda (`315d10c3`), #336 destinatarios (`8945f6c4`), F4 mapa de calor (`1845cb6b`), geolocalizar panel (`25a40ee4`) y prueba de carga (`afa140f7`). Cada rama ya tiene APROBADO propio sobre ese mismo SHA; aquí se revisan las conciliaciones, no las funciones. Crítica de plan omitida (`ARQ_CRITICA_PLAN=0`: DeepSeek sin saldo, Antigravity sin cuota). **Versión 2 del plan (26-nov 02:40):** el coordinador pidió sumar `bugfix/claude-huella-geocerca-20261125` (`bc57bfb3`, sobre `f38ae597`, APROBADO por Claude opus): Tarea 9. Las Tareas 1 a 8 ya están cumplidas y verificadas en `4fdd88f3` (`verificacion.txt`): no se rehacen. La Tarea final se corre entera otra vez sobre el HEAD nuevo (la corrida anterior de Playwright se cortó a propósito).

**Versión 3 del plan (26-nov 04:50):** Tareas 1 a 9 cumplidas (HEAD `67259491`, suite por tandas verde sobre ese HEAD). Playwright sobre `67259491` dio rojo en specs que el arquitecto reprodujo IGUAL sobre `f38ae597`, `f96bb995` y `49fa8e0f` con un worktree aparte (`scratchpad/pw-int11-base/bis-*.log`): `despacho.spec.ts`, `panel-spa.spec.ts:137/485`, `panel-contraste.spec.ts:273`, `panel-vision-4-9.spec.ts:370`, `panel-modales.spec.ts:97`, `publico-accesibilidad.spec.ts:418`, `denuncia-ubicacion-rapida.spec.ts:143` y la intermitente `vecino-vincular.spec.ts:65`. Son previos a R4/R5 y la integración 10 los corrigió en `a7e573a5` (sus tareas 10 a 13): se une ese HEAD en la Tarea 10; **no se corrigen aquí**. Si alguno sigue rojo después de unir `a7e573a5`, se documenta en `reporte.md` con la spec y el log y se anota en `bloqueo.md` como «para el carril de la integración 10», sin tocar código. El único rojo propio es `presupuesto.spec.ts:237` en `/admin/mapa`: Tarea 11.

**Versión 4 del plan (26-nov 06:40):** Tareas 1 a 11 cumplidas (HEAD `a0795ef7`). Sobre ese HEAD: Pint, PHPStan, tsc, Vitest, npm audit, Playwright 1/2 y 2/2, red-team-fuzzer y universal-pattern-detector en verde; `composer audit` en rojo por 8 avisos de Symfony (causa externa). El parche llegó a develop (`c5bb7450`, solo `composer.lock`, symfony 8.1.12): Tarea 12. La suite por tandas se corre sobre el HEAD final; Playwright NO se repite (el único cambio después de `a0795ef7` es `composer.lock`, versión de parche de Symfony), y así se declara en `reporte.md`.

**Versión 5 del plan (26-nov):** Tareas 1 a 12 cumplidas y APROBADAS (Claude opus, ronda 1, HEAD `f10bf379`). El coordinador pide la Tarea 13: el aviso legal de `ingreso-con-huella` todavía dice «1.3.9 o posterior» y la guarda (`HuellaConGeocerca`, desde `bc57bfb3`) exige la 1.3.10. Solo la Tarea 13 y su verificación; la Tarea final NO se repite entera (ver Tarea 13).

**Versión 6 del plan (26-nov):** Tareas 1 a 13 cumplidas y APROBADAS (HEAD `6d1e670c`). R3 quedó final (`release/claude-r3-20261126` = `7541d10d`, PR #352; contiene develop `d63c8b25` = R2 en producción + Symfony). El coordinador pide absorberlo: Tareas 14 y 15, y la Tarea final se corre ENTERA otra vez (suite por tandas y Playwright incluidos) sobre el HEAD nuevo.

**Versión 7 del plan (26-nov, tras el reinicio del Xeon a las ~13:20).** El reinicio borró `/tmp/ai-worktrees` y el scratchpad: se perdieron el worktree, su `.superpowers/minimax/r4r5/` (con `verificacion.txt` y `reporte.md`) y los scripts del arnés. Las ramas están en git y en origin. Estado:
- Tareas 1 a 13: cumplidas y APROBADAS (Claude opus) antes del reinicio; sus encabezados pasan a `###` porque su registro de verificación se perdió y NO se rehacen (el HEAD aprobado era `6d1e670c`).
- Tarea 14: el merge YA ESTÁ HECHO (`760325ef`, en origin). Su verificación se perdió: se vuelve a correr (mismo comando) DESPUÉS de las Tareas 15 y 16. No se rehace el merge.
- Tarea 15: pendiente.
- Tarea 16 (nueva): develop avanzó a `c3b2658a` (merge de #352 = R3). Se une con `--no-ff` para que el PR a develop salga limpio.
- Tarea final: se corre ENTERA sobre el HEAD final.
Worktree nuevo en la MISMA ruta `/home/cesar/ai-worktrees/seguridad-integracion-11` (rama `release/claude-integracion-11-20261125`), con `composer install` y `npm ci` (raíz y `e2e/`) nuevos. `phpunit.xml` ya está con la base propia (`sistema_int11_test`) y skip-worktree: no se toca. No hay `.env` en el worktree: `env-int11.sh` exporta la base, Redis, `TMPDIR` y una `APP_KEY` efímera. Los scripts del arnés se recrearon en las mismas rutas del scratchpad (`env-int11.sh`, `int11r45/tandas.sh`, `pw-int11/correr.sh` + `dentro.sh` + `evaluar.mjs`). La base de la revisión se fija en `6d1e670c` (último HEAD aprobado, v5) tras sellar, declarado aquí.
**Solo construir y verificar lo del plan. Prohibido: revisar/confirmar/sellar, avisar-telegram, escribir informes en ~/Dev/reports, minimax-construye, push/PR, llamar a otras IA, editar verificacion.txt.** `reporte.md` (en `.superpowers/minimax/r4r5/`) se reescribe desde cero con lo de las Tareas 14 (re-verificación y resumen de `git show --remerge-diff 760325ef`), 15, 16 y final.

**Versión 8 del plan (26-nov tarde, tras el segundo reinicio del Xeon).** El segundo reinicio volvió a borrar `/tmp/ai-worktrees` y el scratchpad. Desde ahora el worktree vive en `/home/cesar/ai-worktrees/seguridad-integracion-11` (sobrevive a los reinicios) y el arnés en `/home/cesar/ai-worktrees/_planes/seg-int11/` (`env-int11.sh`, `tandas.sh`, `pw/correr.sh`); las rutas de este plan ya apuntan ahí (las menciones al scratchpad describen versiones anteriores). Estado al sellar: HEAD `f37ba10f`; las Tareas 14 (`760325ef`), 15 (`ed8c6ffa`) y 16 (`f37ba10f`) YA están construidas y commiteadas. El arquitecto comprobó a mano el acuerdo para absorber R3: `NoConviveCon`, `clavesQueNoConviven`, `tomarEnOrden` y `borrarLasNacidas` no existen en `app`/`tests` (`FilaDeInterruptor` conserva `tomar`/`valor`/`borrar`, que usan el panel y la consola); `GuardasDeEncendido` deja huella = IngresoConHuella + HuellaConGeocerca y geocerca = Geocerca + HuellaConGeocerca; `GeocercaYHuellaSimultaneasTest` prueba que quedan las dos encendidas con la 1.3.10; `CLAUDE.md:384` dice 22 entradas y `vite.config.js` declara 22; `phpunit.xml` commiteado = R3 (techo 1G, `sistema_test`), la base propia `sistema_int11_test` solo en disco con skip-worktree; `TokenTerrenoController` deja los 426 y «sin ubicación»/«imprecisa» antes del cupo de fallos y «fuera de comuna» después del cupo y de comprobar la clave, con `IngresoEnLaZona::reglas()`/`delPedido()`. Lo que se perdió es la verificación: Tarea 17 (re-verificar 14, 15 y 16) y la Tarea final entera. Si una verificación sale roja por código, se corrige en un commit aparte con su porqué (constructor con este mismo plan) y se vuelve a correr lo afectado. Base de la revisión: `6d1e670c` (último HEAD aprobado), así el revisor ve el diff de las conciliaciones de R3.


## Diagnóstico

Simulado con `git merge-tree --write-tree` en secuencia (scratchpad `int11r45/sim.sh`):

- Merge 1 (`f38ae597`), 3 archivos en conflicto:
  - `README.md:54`: la cuenta de pruebas (6320 contra 6364). Se deja cualquiera de las dos en el merge; la cuenta real se fija en la Tarea 8.
  - `app/Support/Interruptores/InterruptoresAdministrables.php:78`: f96bb995 suma `escalar-por-prioridad`, la integración 10 suma `ingreso-con-huella`. Unión, en este orden al final: `aviso-por-proximidad`, `geocerca-de-terreno`, `ingreso-con-huella`, `escalar-por-prioridad`. Cada definición completa, con todos sus campos (huella: `avisoLegal` y `consecuenciaAlApagar`; plazos: `consecuenciaAlApagar` y `consecuenciaAlEncender`).
  - `tests/Feature/CambiadorDeInterruptoresTest.php:35,59,80`: las dos constantes (`CLAVE_INGRESO_CON_HUELLA`, `CLAVE_PLAZOS_POR_PRIORIDAD`); la lista exacta con nueve claves en el orden de arriba; el nombre del test nombra las nueve; el `reject` con las nueve.
- Merges 2 (F2) y 3 (#333): limpios.
- Merge 4 (#336): `app/Filament/Pages/InterruptoresDelSistema.php:346`, los dos lados agregan métodos en el mismo punto. Unión: primero el bloque de F2 (`plazosDeLosPendientes`, `plazosPorPrioridadAction`, `plazosInicialesAction`, `campoDePlazo`, `reglaDelPlazo`, `campoDeMotivo`), después el de #336 (`reporteDiarioAJefatura`, `sesionFuerte`, `destinatariosDelReporteAction`). Ningún método queda dos veces (`describirCambio` existe una sola vez fuera del conflicto); las importaciones de los dos lados quedan. La vista `resources/views/filament/pages/interruptores-del-sistema.blade.php` se une sola: debe contener las dos secciones («Plazos de los pendientes sin patrulla» y «Reporte diario a jefatura»), cada una una vez. `.env.example`: unión, sin variables repetidas.
- Merge 8 (`bc57bfb3`, huella con geocerca), sobre `4fdd88f3`: solo `README.md` (cuenta). Retira `NoConviveCon` y su test de rechazo mutuo, y pone a geocerca y huella a exigir 1.3.10 (`HuellaConGeocerca`). Toca `resources/app-terreno/{api.js,api.d.ts,turno.ts}`.
- Merges 5, 6 y 7: limpios. La prueba de carga solo agrega `tools/carga/produccion/**`, su doc y `tests/js/prueba-carga-produccion.test.js`; depende de #305, que llega con la integración 10.
- Riesgos que un merge limpio esconde: el README (`DocumentacionAlDiaTest`) y las listas cerradas (entradas de Vite: geo suma `resources/js/punto-en-el-mapa.ts`; `EntradasDeViteTest`, permisos de Shield, rutas) que no conocen lo que trae otra rama.
- Con R3 (`release/claude-r3-20261126`, que el coordinador saca antes): simulado contra i10 + #328 `d9634f3d` + conductor `d89bc3e5` + demo `0d12f641`, el resultado de este plan choca solo en `README.md` (cuenta), `vite.config.js` y `app/Providers/Filament/AdminPanelProvider.php` (geo agrega `punto-en-el-mapa.ts`, #328 agrega `foco-en-error.js`: unión). Esa fusión NO se hace en este plan.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son siete merges, la unión de listas y la cuenta del README.

## Reglas comunes

- **Quien recibe este plan ES el constructor** (`ARQUITECTO_ESTRICTO=0`). Une, edita y commitea él mismo. No sella, no revisa, no lanza otro constructor ni carga la skill de arquitecto.
- Hooks activos; nada de `--no-verify` ni `core.hooksPath`. Si un hook bloquea, no se rodea: `bloqueo.md`. Sin push, PR, rebase, stash, reset ni cambio de rama. Mensajes en español y sin ninguna atribución a IA (ni Co-Authored-By ni Claude-Session).
- Solo este worktree y su base propia (`sistema_int11_test` en el contenedor `seg-int11r45-db`, 127.0.0.1:13411): antes de cada comando de PHP, `. /home/cesar/ai-worktrees/_planes/seg-int11/env-int11.sh`. `phpunit.xml` está con skip-worktree: no se edita ni se commitea. No se tocan worktrees, contenedores (en particular `pw-int10-*`), ramas ni bases ajenas. No se toca `release/claude-r3-20261126`.
- Todo test, PHPStan, tsc, vitest o build va con `flock -s /tmp/claude-1000/p95.lock flock /tmp/claude-1000/pesado-seg-int11.lock nice -n 10 <comando>`. Nunca `--parallel`. Comandos largos con el tiempo máximo del Bash en 600000, o en segundo plano esperando su término; nunca se termina dejando uno corriendo.
- Nada contra producción. La prueba de carga **no se ejecuta** (ni `orquestador`, ni `k6`, ni `freno.sh`, ni `pila-local.sh`): solo su test de Node. Prohibidos `carga:tiempo-real`, `incidentes:reconocer-calles` y `migrate:fresh` por cualquier vía.
- **Invariantes de terreno**: ninguna lectura nueva antes de `lockForUpdate` en rutas de terreno; `escalar-por-prioridad` no entra en `InterruptoresDelRastro::CLAVES`; todos los interruptores de `config/features.php` siguen en `false`.
- Ningún test se borra ni se relaja. Si una lista cerrada (rutas, permisos, props, entradas de Vite, claves) falla solo porque no conoce lo que trae otra rama, se suma el nombre nuevo y se explica en `reporte.md`. Si un presupuesto de consultas sube, NO se sube el número: se busca la causa y, si la corrección exige decidir comportamiento, `bloqueo.md`.
- Las correcciones de un conflicto van dentro de ese merge commit; las que salgan de los tests, en un commit aparte con el porqué.

### Tarea 1 (cumplida y aprobada; no se rehace)

`git merge --no-ff -m "integra la integración 10 (f38ae597) en la release de integración 11" f38ae597`, resolviendo como dice el diagnóstico.

```bash
flock -s /tmp/claude-1000/p95.lock flock /tmp/claude-1000/pesado-seg-int11.lock nice -n 10 bash -c 'set -e; . /home/cesar/ai-worktrees/_planes/seg-int11/env-int11.sh; ! git grep -nE "^(<<<<<<<|>>>>>>>)" -- app tests resources config; ./vendor/bin/pest --compact tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/Interruptores tests/Feature/InterruptoresDelSistemaPaginaTest.php tests/Feature/InterruptoresDeFeaturesTest.php tests/Feature/Integracion tests/Feature/Avisos tests/Feature/EscalamientoPorPrioridadTest.php tests/Feature/CierreGuiadoTest.php tests/Feature/Geocerca $(find tests/Feature -iname "*Huella*Test.php")'
```

Salida esperada: exit 0.

### Tarea 2 (cumplida y aprobada; no se rehace)

`git merge --no-ff -m "integra F2 plazos editables (f0b21863) en la release de integración 11" f0b21863`.

```bash
flock -s /tmp/claude-1000/p95.lock flock /tmp/claude-1000/pesado-seg-int11.lock nice -n 10 bash -c 'set -e; . /home/cesar/ai-worktrees/_planes/seg-int11/env-int11.sh; ./vendor/bin/pest --compact tests/Feature/Avisos tests/Feature/Consola/PlazoPorPrioridadEnLaSalaTest.php tests/Feature/PlazosPorPrioridadEnElPanelTest.php tests/Feature/InterruptoresDelSistemaPaginaTest.php tests/Feature/EscalamientoPorPrioridadTest.php tests/Unit/ConfigEnvVaciaTest.php'
```

Salida esperada: exit 0.

### Tarea 3 (cumplida y aprobada; no se rehace)

`git merge --no-ff -m "integra #333 botón de búsqueda (315d10c3) en la release de integración 11" 315d10c3`.

```bash
flock -s /tmp/claude-1000/p95.lock flock /tmp/claude-1000/pesado-seg-int11.lock nice -n 10 bash -c 'set -e; . /home/cesar/ai-worktrees/_planes/seg-int11/env-int11.sh; npx vitest run resources/js/consola/components/sala/BarraDeSala.buscar.test.tsx resources/js/consola/pages/Sala.buscador.test.tsx resources/js/consola/components/sala resources/js/consola/pages; ./vendor/bin/pest --compact $(find tests/Feature -iname "*Busqueda*Test.php" -o -iname "*Buscar*Test.php" | sort)'
```

Salida esperada: exit 0.

### Tarea 4 (cumplida y aprobada; no se rehace)

`git merge --no-ff -m "integra #336 destinatarios del reporte diario (8945f6c4) en la release de integración 11" 8945f6c4`, uniendo `InterruptoresDelSistema.php` y `.env.example` como dice el diagnóstico.

```bash
flock -s /tmp/claude-1000/p95.lock flock /tmp/claude-1000/pesado-seg-int11.lock nice -n 10 bash -c 'set -e; . /home/cesar/ai-worktrees/_planes/seg-int11/env-int11.sh; ! git grep -nE "^(<<<<<<<|>>>>>>>)" -- app tests resources config .env.example; test "$(grep -c "function describirCambio" app/Filament/Pages/InterruptoresDelSistema.php)" = 1; test -z "$(grep -E "^[A-Z_]+=" .env.example | cut -d= -f1 | sort | uniq -d)"; ./vendor/bin/pest --compact tests/Feature/Reportes tests/Feature/PlazosPorPrioridadEnElPanelTest.php tests/Feature/InterruptoresDelSistemaPaginaTest.php tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/Avisos'
```

Salida esperada: exit 0.

### Tarea 5 (cumplida y aprobada; no se rehace)

`git merge --no-ff -m "integra F4 mapa de calor (1845cb6b) en la release de integración 11" 1845cb6b`.

```bash
flock -s /tmp/claude-1000/p95.lock flock /tmp/claude-1000/pesado-seg-int11.lock nice -n 10 bash -c 'set -e; . /home/cesar/ai-worktrees/_planes/seg-int11/env-int11.sh; ./vendor/bin/pest --compact tests/Feature/Mapa tests/Feature/Consola/MapaDeLaSalaTest.php tests/Feature/MapaOperativoTest.php tests/Feature/Consola/SalaDataTest.php; npx vitest run resources/js/consola'
```

Salida esperada: exit 0.

### Tarea 6 (cumplida y aprobada; no se rehace)

`git merge --no-ff -m "integra la geolocalización del panel (25a40ee4) en la release de integración 11" 25a40ee4`.

```bash
flock -s /tmp/claude-1000/p95.lock flock /tmp/claude-1000/pesado-seg-int11.lock nice -n 10 bash -c 'set -e; . /home/cesar/ai-worktrees/_planes/seg-int11/env-int11.sh; ./vendor/bin/pest --compact tests/Feature/Ubicacion tests/Feature/EntradasDeViteTest.php tests/Feature/IncidenteResourceTest.php tests/Feature/ProcedimientoResourceTest.php; npx vitest run resources/js/geo'
```

Salida esperada: exit 0.

### Tarea 7 (cumplida y aprobada; no se rehace)

`git merge --no-ff -m "integra la prueba de carga contra producción (afa140f7) en la release de integración 11" afa140f7`. Solo se corre su test de Node; la herramienta no se ejecuta.

```bash
flock -s /tmp/claude-1000/p95.lock flock /tmp/claude-1000/pesado-seg-int11.lock nice -n 10 node --test tests/js/prueba-carga-produccion.test.js
```

El test usa `node:test`. Salida esperada: exit 0.

### Tarea 8 (cumplida y aprobada; no se rehace)

Coherencia de la unión:

- `README.md`: la cuenta de pruebas pasa a la real (`pruebasDeclaradas()` de `DocumentacionAlDiaTest`); si `CLAUDE.md` declara un número de entradas de Vite u otro número que el test revise, también. Commit aparte: `docs(readme): la cuenta de pruebas pasa a <N>, la real tras unir R4 y R5, porque DocumentacionAlDiaTest compara el número declarado con la suite`.
- Comprobar que ningún interruptor quedó encendido por defecto: en `config/features.php` todo `true` que no estaba ya en `f38ae597` es un error.

```bash
flock -s /tmp/claude-1000/p95.lock flock /tmp/claude-1000/pesado-seg-int11.lock nice -n 10 bash -c 'set -e; . /home/cesar/ai-worktrees/_planes/seg-int11/env-int11.sh; test -z "$(git diff f38ae597 -- config/features.php | grep -E "^\+.*=>\s*(true|env\([^)]*,\s*true\))")"; test -z "$(git diff --name-only f38ae597 -- database/migrations)"; ./vendor/bin/pest --compact tests/Feature/DocumentacionAlDiaTest.php tests/Feature/EntradasDeViteTest.php tests/Feature/ShieldConservaLaNomenclaturaV3Test.php tests/Feature/PoliciesCubrenTodoTest.php tests/Feature/FeaturesNoSeFiltranEntreTestsTest.php'
```

Salida esperada: exit 0.

### Tarea 9 (cumplida y aprobada; no se rehace)

`git merge --no-ff -m "integra huella con geocerca (bc57bfb3) en la release de integración 11" bc57bfb3`. `README.md`: la cuenta real (`pruebasDeclaradas()`), en el mismo merge. Comprobar que `NoConviveCon` no queda en `app` ni `tests` y que ningún interruptor nace encendido.

```bash
flock -s /tmp/claude-1000/p95.lock flock /tmp/claude-1000/pesado-seg-int11.lock nice -n 10 bash -c 'set -e; . /home/cesar/ai-worktrees/_planes/seg-int11/env-int11.sh; ! git grep -nE "^(<<<<<<<|>>>>>>>)" -- app tests resources config README.md; ! git grep -n NoConviveCon -- app tests; test -z "$(git diff f38ae597 -- config/features.php | grep -E "^\+.*=>\s*(true|env\([^)]*,\s*true\))")"; ./vendor/bin/pest --compact tests/Feature/Interruptores tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/Geocerca tests/Feature/DocumentacionAlDiaTest.php tests/Feature/InterruptoresDelSistemaPaginaTest.php $(find tests/Feature -iname "*Huella*Test.php" -not -path "*/Interruptores/*") $(find tests/Feature -iname "*Revocacion*Test.php"); npx vitest run resources/app-terreno'
```

Salida esperada: exit 0.

### Tarea 10 (cumplida y aprobada; no se rehace)

`git merge --no-ff -m "integra la integración 10 (a7e573a5, tareas 10 a 13) en la release de integración 11" a7e573a5`. Simulado limpio contra `67259491`; sin migraciones ni APK. `README.md`: si la cuenta real cambió, se corrige en el mismo merge (`pruebasDeclaradas()`).

```bash
flock -s /tmp/claude-1000/p95.lock flock /tmp/claude-1000/pesado-seg-int11.lock nice -n 10 bash -c 'set -e; . /home/cesar/ai-worktrees/_planes/seg-int11/env-int11.sh; export XDEBUG_MODE=off REVERB_APP_ID=x REVERB_APP_KEY=clave-ficticia REVERB_APP_SECRET=secreto-ficticio REVERB_HOST=localhost REVERB_PORT=8080 REVERB_SCHEME=http; git merge-base --is-ancestor a7e573a5 HEAD; ! git grep -nE "^(<<<<<<<|>>>>>>>)" -- app tests resources config README.md; ./vendor/bin/pest --compact tests/Feature/DocumentacionAlDiaTest.php tests/Feature/IncidenteResourceTest.php tests/Feature/Panel $(git diff --name-only f38ae597 a7e573a5 -- tests | grep "Test.php$" | sort -u)'
bash /home/cesar/ai-worktrees/_planes/seg-int11/pw/correr.sh tests/despacho.spec.ts tests/panel-spa.spec.ts tests/panel-contraste.spec.ts tests/panel-vision-4-9.spec.ts tests/panel-modales.spec.ts tests/publico-accesibilidad.spec.ts tests/denuncia-ubicacion-rapida.spec.ts
```

Salida esperada: exit 0 en ambas. Si la segunda sale en rojo, se sigue el párrafo de la v3 (documentar y `bloqueo.md` para la integración 10) y se continúa con la Tarea 11.

### Tarea 11 (cumplida y aprobada; no se rehace)

Diagnóstico: `resources/views/filament/pages/mapa-operativo.blade.php:368` (F4, `1845cb6b`) agrega una `<section>` («Zonas sugeridas para la próxima ronda») como último hijo directo del contenido de la página. `e2e/tests/presupuesto.spec.ts:250` y `:274` miden `.fi-page-content > div:last-child`, que pasa a no existir: `null.getBoundingClientRect()` y la prueba de desplazamiento ya no mide nada.

Corrección (solo marcado, sin cambiar comportamiento): envolver TODO el contenido de la vista (desde el primer elemento dentro de `<x-filament-panels::page>` hasta el cierre de la `<section>`) en un único `<div class="space-y-6">` (o el espaciado vertical que hoy separa esos bloques, para que nada se mueva), de modo que `.fi-page-content > div:last-child` vuelva a ser el comienzo del contenido de la página. La `<section>` sigue fuera del `wire:ignore`. No se toca el test de Playwright. Commit: `fix(mapa): el contenido de /admin/mapa vuelve a ir en un solo bloque, porque la sección de zonas sugeridas quedó como último hijo y la prueba de desplazamiento dejó de medir`.

```bash
flock -s /tmp/claude-1000/p95.lock flock /tmp/claude-1000/pesado-seg-int11.lock nice -n 10 bash -c 'set -e; . /home/cesar/ai-worktrees/_planes/seg-int11/env-int11.sh; export XDEBUG_MODE=off REVERB_APP_ID=x REVERB_APP_KEY=clave-ficticia REVERB_APP_SECRET=secreto-ficticio REVERB_HOST=localhost REVERB_PORT=8080 REVERB_SCHEME=http; ./vendor/bin/pest --compact tests/Feature/Mapa tests/Feature/MapaOperativoTest.php tests/Feature/Consola/MapaDeLaSalaTest.php'
bash /home/cesar/ai-worktrees/_planes/seg-int11/pw/correr.sh tests/presupuesto.spec.ts $(grep -l "admin/mapa" e2e/tests/*.spec.ts | sed "s#^e2e/##" | sort -u)
```

Salida esperada: exit 0 en ambas.

### Tarea 12 (cumplida y aprobada; no se rehace)

`git merge --no-ff -m "integra develop c5bb7450 (symfony 8.1.12, #350) en la release de integración 11" c5bb7450`. Simulado limpio; solo cambia `composer.lock`. Después `composer install --no-interaction --no-progress` (instala lo del lock; NUNCA `composer update`), y `git status --short` debe quedar vacío.

```bash
flock -s /tmp/claude-1000/p95.lock flock /tmp/claude-1000/pesado-seg-int11.lock nice -n 10 bash -c 'set -e; git merge-base --is-ancestor c5bb7450 HEAD; test -z "$(git diff --name-only a0795ef7 HEAD | grep -v "^composer.lock$")"; composer install --no-interaction --no-progress; test -z "$(git status --short)"; composer audit --locked'
```

Salida esperada: exit 0.

### Tarea 13 (cumplida y aprobada; no se rehace)

Diagnóstico: `app/Support/Interruptores/InterruptoresAdministrables.php:81`, `avisoLegal` de `ingreso-con-huella`: «Confirma que la app publicada es la 1.3.9 o posterior.». Con `bc57bfb3` la guarda de encendido exige `CapacidadDeLaApp::HuellaConGeocerca` (10310, `nombreDeVersion()` = «1.3.10»). Ningún test cubre ese texto.

Primero el test (rojo), archivo nuevo `tests/Feature/Interruptores/AvisoLegalDeLaHuellaTest.php`, tal cual (solo se ajustan importaciones y estilo Pint):

```php
<?php

declare(strict_types=1);

use App\Support\Interruptores\InterruptoresAdministrables;
use App\Support\Terreno\CapacidadDeLaApp;

it('el aviso legal del ingreso con huella nombra la versión que exige su guarda', function () {
    $aviso = InterruptoresAdministrables::exigir('ingreso-con-huella')->avisoLegal;

    expect($aviso)->toBeString()
        ->toContain('la '.CapacidadDeLaApp::HuellaConGeocerca->nombreDeVersion().' o posterior')
        ->not->toContain('1.3.9');
});
```

Registrar con `verificar.sh r4r5 13 --rojo` el comando de abajo ANTES de cambiar el texto (debe fallar). Después, cambiar en `InterruptoresAdministrables.php:81` solo «1.3.9» por «1.3.10» (el resto del texto igual) y correrlo en verde. Si `CambiadorDeInterruptoresTest` u otra prueba compara ese texto literal, se actualiza a 1.3.10 y se explica en `reporte.md`. Commit: `fix(interruptores): el aviso legal del ingreso con huella pide la app 1.3.10, porque desde la huella con geocerca la guarda exige esa versión y el aviso seguía en la 1.3.9`.

```bash
flock -s /tmp/claude-1000/p95.lock flock /tmp/claude-1000/pesado-seg-int11.lock nice -n 10 bash -c 'set -e; . /home/cesar/ai-worktrees/_planes/seg-int11/env-int11.sh; export XDEBUG_MODE=off REVERB_APP_ID=x REVERB_APP_KEY=clave-ficticia REVERB_APP_SECRET=secreto-ficticio REVERB_HOST=localhost REVERB_PORT=8080 REVERB_SCHEME=http; ./vendor/bin/pest --compact tests/Feature/Interruptores/AvisoLegalDeLaHuellaTest.php'
```

Y en verde, con `verificar.sh r4r5 13` (sin `--rojo`), además:

```bash
flock -s /tmp/claude-1000/p95.lock flock /tmp/claude-1000/pesado-seg-int11.lock nice -n 10 bash -c 'set -e; . /home/cesar/ai-worktrees/_planes/seg-int11/env-int11.sh; export XDEBUG_MODE=off REVERB_APP_ID=x REVERB_APP_KEY=clave-ficticia REVERB_APP_SECRET=secreto-ficticio REVERB_HOST=localhost REVERB_PORT=8080 REVERB_SCHEME=http; test -z "$(git diff --name-only f10bf379 HEAD | grep -vE "^(app/Support/Interruptores/InterruptoresAdministrables.php|tests/Feature/Interruptores/AvisoLegalDeLaHuellaTest.php|README.md|tests/Feature/CambiadorDeInterruptoresTest.php)$")"; ./vendor/bin/pest --compact tests/Feature/Interruptores tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/InterruptoresDelSistemaPaginaTest.php tests/Feature/DocumentacionAlDiaTest.php; ./vendor/bin/pint --test; ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

`README.md`: si `DocumentacionAlDiaTest` falla por la cuenta (una prueba más), se sube a la real en el mismo commit. Con `verificar.sh r4r5 final`, después: `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`. La suite por tandas, Vitest y Playwright no se repiten: el cambio es un texto de una definición y un test nuevo.

### Tarea 14 (construida en 760325ef; se re-verifica en la Tarea 17)

**v7:** el merge ya está en `760325ef`; NO se rehace. Solo se vuelve a correr el comando de verificación de abajo con `verificar.sh r4r5 14`, después de las Tareas 15 y 16 (así `GeocercaYHuellaSimultaneasTest` ya prueba la convivencia). Los pasos de `phpunit.xml` de abajo ya se cumplieron (`git diff 7541d10d HEAD -- phpunit.xml` vacío; la base propia está en el disco con skip-worktree).

Unir R3. Simulado contra `6d1e670c`: conflictos en `CHANGELOG.md`, `CLAUDE.md`, `README.md`, `app/Providers/Filament/AdminPanelProvider.php`, `vite.config.js`, `docs/DESPLIEGUE.md` y modificar/eliminar en `app/Support/Interruptores/NoConviveCon.php`.

**phpunit.xml (antes del merge).** Está con skip-worktree y en el disco tiene la base propia (`sistema_int11_test`); R3 lo cambia (`memory_limit` 1G, `CACHE_STORE` con `force`). Pasos exactos, sin stash:
1. `cp phpunit.xml /tmp/claude-1000/-home-cesar-Dev/cc395604-fca2-4949-9243-15ef5e9ef9d0/scratchpad/int11r45/phpunit.local.xml`
2. `git update-index --no-skip-worktree phpunit.xml && git checkout -- phpunit.xml` (vuelve a la versión commiteada; lo único que se pierde es la base propia, guardada en el paso 1).
3. El merge (abajo). `phpunit.xml` debe quedar EXACTAMENTE como en R3: `git diff 7541d10d -- phpunit.xml` vacío.
4. Después del commit del merge: `sed -i 's#<env name="DB_DATABASE" value="sistema_test" force="true"/>#<env name="DB_DATABASE" value="sistema_int11_test" force="true"/>#' phpunit.xml && git update-index --skip-worktree phpunit.xml`. La base propia NUNCA se commitea: `git show HEAD:phpunit.xml | grep -c sistema_int11_test` = 0.

`git merge --no-ff -m "integra R3 (7541d10d, #352: odómetro, conductor, demo-carga y #346) en la release de integración 11" 7541d10d`, resolviendo así:

- **`NoConviveCon` y su candado.** La huella ya revisa la geocerca (`bc57bfb3`) y las dos conviven. Se deshace TODO lo que R3 agregó solo para esa guarda en `41a1241e` (y lo previo de `8b3451a5` que siga):
  - `app/Support/Interruptores/NoConviveCon.php`: se borra (gana la eliminación).
  - `GuardasDeEncendido`: sin `NoConviveCon` en los brazos de huella y geocerca (quedan `VersionPublicadaDeLaApp(CapacidadDeLaApp::IngresoConHuella, …)` + `VersionPublicadaDeLaApp(CapacidadDeLaApp::HuellaConGeocerca, …)` para la huella y `Geocerca` + `HuellaConGeocerca` para la geocerca, tal como en `6d1e670c`), y sin `clavesQueNoConviven()`.
  - `CambiadorDeInterruptores` y `app/Console/Commands/FeatureCommand.php`: vuelven a tomar SOLO la fila propia, como antes de `41a1241e` (`git show 41a1241e -- <archivo>` dice qué se agregó). Se conserva todo lo que R3 trae de otros commits (auditoría del cambio real de `8d894164`/`944eaba8`, decidir con la fila bloqueada, primera activación). Si al quitar `...$otras` queda dentro de la transacción la reevaluación `exigirQueSePuedaEncender($clave)` con la fila propia tomada, se conserva (protege las guardas de versión igual).
  - `FilaDeInterruptor`: se conservan `tomar`/`borrar`/`valor` y lo que use otro código. `tomarEnOrden()` y `borrarLasNacidas()` se quitan SOLO si `grep -rn "tomarEnOrden\|borrarLasNacidas" app tests` queda vacío tras lo anterior; si algo más las usa, se quedan.
  - `grep -rn "NoConviveCon\|clavesQueNoConviven" app tests` vacío al terminar.
- **`docs/DESPLIEGUE.md:821`**: queda el texto de `6d1e670c` («pueden encenderse juntas…»). El resto de conflictos de ese archivo: unión de los dos lados, sin repetir secciones.
- **`vite.config.js` y `AdminPanelProvider.php`**: unión, las dos entradas (`resources/js/foco-en-error.js` de R3 y `resources/js/punto-en-el-mapa.ts` de geo), cada una una vez.
- **`CLAUDE.md`**: la cuenta de entradas de Vite pasa a la REAL, contada de `vite.config.js` (la que usa `EntradasDeViteTest`), nombrando `foco-en-error.js` y `punto-en-el-mapa.ts`.
- **`CHANGELOG.md`**: unión de los dos lados.
- **`README.md`**: la cuenta real (`pruebasDeclaradas()`), en el mismo merge.
- **`TokenTerrenoController` (auto-unido) frente a huella-geocerca**: revisar a mano que quede el orden de #346 (426 de geocerca y rechazos «sin ubicación»/«imprecisa» ANTES del cupo de fallos; «fuera de comuna» DESPUÉS del cupo y de comprobar la clave, con la misma respuesta con clave buena o mala) usando `IngresoEnLaZona::reglas()` y `IngresoEnLaZona::delPedido()` de huella-geocerca, sin duplicar la lectura de latitud/longitud. `HuellaIngresoController` sigue revisando la geocerca como en `6d1e670c`. Si las dos piezas no encajan sin decidir comportamiento, `bloqueo.md`.

```bash
flock -s /tmp/claude-1000/p95.lock flock /tmp/claude-1000/pesado-seg-int11.lock nice -n 10 bash -c 'set -e; . /home/cesar/ai-worktrees/_planes/seg-int11/env-int11.sh; export XDEBUG_MODE=off REVERB_APP_ID=x REVERB_APP_KEY=clave-ficticia REVERB_APP_SECRET=secreto-ficticio REVERB_HOST=localhost REVERB_PORT=8080 REVERB_SCHEME=http; git merge-base --is-ancestor 7541d10d HEAD; ! git grep -nE "^(<<<<<<<|>>>>>>>)" -- app tests resources config docs README.md CLAUDE.md CHANGELOG.md vite.config.js; ! git grep -n -E "NoConviveCon|clavesQueNoConviven" -- app tests; test -z "$(git diff 7541d10d HEAD -- phpunit.xml)"; test "$(git show HEAD:phpunit.xml | grep -c sistema_int11_test)" = 0; test "$(grep -c "foco-en-error.js" vite.config.js)" = 1; test "$(grep -c "punto-en-el-mapa.ts" vite.config.js)" = 1; test -z "$(git diff 6d1e670c -- config/features.php | grep -E "^\+.*=>\s*(true|env\([^)]*,\s*true\))")"; ./vendor/bin/pest --compact tests/Feature/Interruptores tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/InterruptoresDelSistemaPaginaTest.php tests/Feature/InterruptoresDeFeaturesTest.php tests/Feature/Geocerca tests/Feature/DocumentacionAlDiaTest.php tests/Feature/EntradasDeViteTest.php tests/Unit/MemoriaDeLaSuiteTest.php $(find tests/Feature -iname "*Huella*Test.php" -not -path "*/Interruptores/*") $(find tests/Feature -iname "*TokenTerreno*Test.php" -o -iname "*LimiteDeIntentos*Test.php" -o -iname "*IngresoEnDosPasos*Test.php" -o -iname "*Odometro*Test.php" | sort -u)'
```

Salida esperada: exit 0. (Si `GeocercaYHuellaSimultaneasTest` falla aquí porque todavía espera «una sola encendida», se deja para la Tarea 15 y se corre esta verificación sin ese archivo, anotándolo en `reporte.md`.)

### Tarea 15 (construida en ed8c6ffa; se re-verifica en la Tarea 17)

`tests/Feature/Interruptores/GeocercaYHuellaSimultaneasTest.php` (de R3) prueba que nunca quedan las dos encendidas. Ahora conviven: se REEMPLAZA (no se borra sin reemplazo) por la prueba de lo contrario, con el mismo arnés de procesos de verdad (`Process::pool`, mitad panel con `CambiadorDeInterruptores::cambiar()`, mitad consola con `feature … encendida`, `terreno_version_vigente` 10310 en el hijo):
- en CADA vuelta terminan las DOS filas encendidas (lectura directa de `features`, sin Pennant);
- todos los hijos salen con 0 (ninguno rechazado, ningún 1213/1205/1020);
- cada interruptor deja exactamente una auditoría de encendido por vuelta (canal `interruptores`), sin auditorías de cambios que no ocurrieron.
- La pausa que ensanchaba la ventana leyendo la fila del OTRO interruptor ya no tiene sentido (nadie la lee): se quita, o se conserva solo si sigue ensanchando una carrera real (la de la fila propia); se explica en el docblock.
- Nombre del test y docblock dicen lo que prueba ahora. Si `docs/DESPLIEGUE.md` o la spec nombran `GeocercaYHuellaSimultaneasTest` como prueba del rechazo, se actualiza la referencia.

Prueba de que detecta: con `NoConviveCon` restaurado un instante (`git show 7541d10d:app/Support/Interruptores/NoConviveCon.php > /tmp/... ` y los brazos de `GuardasDeEncendido` de R3) la prueba nueva falla (`verificar.sh r4r5 15 --rojo`); se restaura (`git diff HEAD` vacío) y pasa en verde. Commit: `test(interruptores): geocerca y huella pedidas a la vez quedan las dos encendidas con la 1.3.10, porque la huella ya revisa la geocerca y NoConviveCon se retiró`.

```bash
flock -s /tmp/claude-1000/p95.lock flock /tmp/claude-1000/pesado-seg-int11.lock nice -n 10 bash -c 'set -e; . /home/cesar/ai-worktrees/_planes/seg-int11/env-int11.sh; export XDEBUG_MODE=off REVERB_APP_ID=x REVERB_APP_KEY=clave-ficticia REVERB_APP_SECRET=secreto-ficticio REVERB_HOST=localhost REVERB_PORT=8080 REVERB_SCHEME=http; ./vendor/bin/pest --compact tests/Feature/Interruptores/GeocercaYHuellaSimultaneasTest.php tests/Feature/Interruptores tests/Feature/CambiadorDeInterruptoresTest.php'
```

Salida esperada: exit 0.

### Tarea 16 (construida en f37ba10f; se re-verifica en la Tarea 17)

Unir develop vigente: `git fetch origin develop` y comprobar que `origin/develop` es `c3b2658a` y que `git diff 7541d10d c3b2658a` está vacío (develop = R3 + el merge commit de #352). Si develop es OTRO SHA o ese diff no está vacío, NO se une: `bloqueo.md` con `git log --oneline 7541d10d..origin/develop` y `git diff --stat 7541d10d origin/develop`.
`git merge --no-ff -m "integra develop c3b2658a (#352, R3 en develop) en la release de integración 11, para que el PR a develop salga sin conflictos" c3b2658a`. No debe haber conflictos ni cambios de árbol.

```bash
bash -c 'set -e; cd /home/cesar/ai-worktrees/seguridad-integracion-11; git merge-base --is-ancestor c3b2658a HEAD; test -z "$(git diff HEAD^1 HEAD)"; git merge-base --is-ancestor 760325ef HEAD; test "$(git rev-list --count --merges HEAD^1..HEAD)" = 1'
```

Salida esperada: exit 0.

## Tarea 17

Re-verificar lo construido en las Tareas 14, 15 y 16, sin cambiar código. Con `verificar.sh r4r5 17`: el comando de verificación de la Tarea 14 tal cual (arriba), el de la Tarea 15 tal cual y el de la Tarea 16 con `f37ba10f` en lugar de `HEAD` (después de `f37ba10f` solo se commitean este plan, `reporte.md`, `verificacion.txt` y, si hiciera falta, correcciones aparte), cada uno por separado, más esta comprobación del acuerdo:

```bash
bash /home/cesar/ai-worktrees/_planes/seg-int11/acuerdo.sh
```

(`acuerdo.sh`: `NoConviveCon`, `clavesQueNoConviven`, `tomarEnOrden` y `borrarLasNacidas` ausentes de `app`; `NoConviveCon.php` no existe; la cuenta de `CLAUDE.md` («declara **N** entradas») igual a las entradas `resources/…` del `input` de `vite.config.js`; `HEAD:phpunit.xml` sin `sistema_int11_test` y con `memory_limit` 1G.)

Salida esperada: exit 0 en los cuatro.

## Tarea final

Con `verificar.sh r4r5 final`, cada una por separado (el TMPDIR propio de PHPStan viene en `env-int11.sh`):

```bash
flock -s /tmp/claude-1000/p95.lock flock /tmp/claude-1000/pesado-seg-int11.lock nice -n 10 ./vendor/bin/pint --test
flock -s /tmp/claude-1000/p95.lock flock /tmp/claude-1000/pesado-seg-int11.lock nice -n 10 bash -c '. /home/cesar/ai-worktrees/_planes/seg-int11/env-int11.sh; ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
flock -s /tmp/claude-1000/p95.lock flock /tmp/claude-1000/pesado-seg-int11.lock nice -n 10 npx tsc --noEmit
flock -s /tmp/claude-1000/p95.lock flock /tmp/claude-1000/pesado-seg-int11.lock nice -n 10 npx vitest run
composer audit --locked
npm audit --omit=dev --audit-level=high
bash /home/cesar/ai-worktrees/_planes/seg-int11/tandas.sh
bash /home/cesar/ai-worktrees/_planes/seg-int11/pw/correr.sh --shard=1/2
bash /home/cesar/ai-worktrees/_planes/seg-int11/pw/correr.sh --shard=2/2
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

v6: sobre el HEAD final (tras la Tarea 15) se corren TODAS las de arriba, suite por tandas y los dos shards de Playwright incluidos, una a la vez (los largos en segundo plano, esperando su término). `panel-spa.spec.ts:137` («Echo disconnected») es un límite conocido del arnés local (en el CI de #347 pasa): si sale rojo solo él, se documenta. Los escáneres se corren SIN envoltorio (`red-team-fuzzer .`, no `bash -c "…; echo …"`): el código de salida tiene que ser el suyo. `correr.sh` es largo: lanzarlos en segundo plano y esperar su término (nunca dos a la vez; `correr.sh` monta sus contenedores `pw-int11-*` y los borra al salir). Un Playwright en rojo que esté en la lista de previos de la v3 se documenta (spec, error, y que el arquitecto lo reprodujo en `f38ae597`), no se corrige; el shard sale igual en rojo y así se registra. Un rojo FUERA de esa lista se reproduce con `pw-int11-base/correr.sh <spec>` tras `git -C /tmp/ai-worktrees/seguridad-int11-base-pw checkout -q --detach f38ae597` (worktree del carril, solo para eso) antes de tocar código; si es nuevo de R4/R5, `bloqueo.md`. `composer audit` en rojo por avisos de Symfony: causa externa (lo corrige un PR a develop), se registra y no se toca. `red-team-fuzzer` o `universal-pattern-detector` en rojo por algo que ya estaba en `f38ae597`: se documenta en `reporte.md` con la salida, no se corrige.

**v7, Playwright:** `pw-int11/correr.sh --shard=N/2` replica el job `e2e` de `ci.yml` (build, app:build, app:build:espejo, migrate --seed, denuncia-en-react, typecheck de `e2e/`, `test:bundle` en el shard 1, Reverb, paso de accesibilidad y resto) DENTRO de `bwrap --unshare-net` (solo loopback; base y Redis propios `pw-int11-*` por socket unix, borrados al salir). Sale con 0 si no hubo rojos tras el reintento, o si los ÚNICOS rojos son los dos límites conocidos del arnés con la red bloqueada: `panel-spa.spec.ts:137` («Echo disconnected») y `consola-vista-de-demostracion.spec.ts:122`; en ese caso lo imprime como «ROJO CONOCIDO DEL ARNÉS LOCAL» y `reporte.md` lo documenta con el log (`pw-int11/shard-N/`). Cualquier otro rojo, o un paso previo en rojo, sale con 1. Nunca se usa `SOLO_SPEC` en la verificación (es solo para probar el arnés). Los dos shards, uno a la vez, en segundo plano esperando su término.

`reporte.md`: por merge, el SHA unido, los archivos en conflicto y `git show --remerge-diff <merge>` resumido con su porqué; commits aparte; listas cerradas ampliadas; resultados de cada verificación.

## Fuera de alcance

- Cambiar el comportamiento de cualquiera de las ocho ramas; R3 (#328, conductor, demo-carga) y `release/claude-r3-20261126`; #316; CHANGELOG salvo lo que traigan los merges; workflows, secretos, push, PR y despliegue.
- Ejecutar la prueba de carga o cualquier cosa contra producción.

PLAN_LISTO
