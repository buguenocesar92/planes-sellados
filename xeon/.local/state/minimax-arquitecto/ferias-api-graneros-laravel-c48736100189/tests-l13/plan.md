# Plan: los 4 tests rojos del PR #133 (Filament 5.12.1 y Livewire 4.4.10) — ferias-api-graneros

Rama `bugfix/claude-laravel-13441-20261128`, worktree `/home/cesar/ai-worktrees/ferias-api-graneros-laravel`,
HEAD `9fc2ed5`. PR muni-graneros/ferias-api-graneros #133. **Zona sensible (segundo factor y candado de
exportaciones).** Solo local: commits locales, sin push ni PR (los publica el arquitecto).

Versión 2 del plan: corrige la versión 1 (`plan.v1-antes-de-critica.md`) según `critica-plan.md`. La respuesta,
objeción por objeción, está al final.

## Diagnóstico

El CI del PR (run 46305688136, job «Pint + Pest») termina con `4 failed, 18 skipped, 4788 passed`. PHPStan pasa.
Lo que cambió el `composer update` respecto de develop (`/home/cesar/Dev/muni/ferias-api-graneros/vendor`):

| Paquete | develop | rama |
|---|---|---|
| `filament/*` (incl. `filament/notifications`) | v5.10.3 | v5.12.1 |
| `livewire/livewire` | v4.4.8 | v4.4.10 |
| `laravel/framework` | v13.42.x | v13.44.1 |

Las dos roturas están **en el arnés de los tests**, no en `app/`: los tests reproducen a mano detalles internos de
Livewire/Filament que cambiaron de forma. Nada de `app/` se toca.

### Causa 1 — 3 tests de `tests/Feature/MfaProtegeAccionesTest.php`: Livewire 4.4.10 firma la ruta en el snapshot

- `actualizacionLivewireDesde()` (`tests/Feature/MfaProtegeAccionesTest.php:119-151`) toma un snapshot real de
  `App\Livewire\VerificarMfa` (montado con `livewire()`), le reescribe solo `memo.path` y `memo.method`
  (líneas 138-139), lo vuelve a firmar y lo manda al endpoint de actualización con `'calls' => []` (línea 148).
- Livewire 4.4.10 endureció `PersistentMiddleware`
  (`vendor/livewire/livewire/src/Mechanisms/PersistentMiddleware/PersistentMiddleware.php`): al deshidratar guarda
  `memo.origin` y `memo.route` (`['uri' => …, 'domain' => …]`, líneas 43-44, `getRouteContext()` 215-223) y al
  recibir responde **404** si falta alguno (líneas 98-104), si el origen no es el de la petición (línea 115) o si la
  ruta que resuelve `memo.path` no es la firmada en `memo.route` (línea 195: `routeContext !== getRouteContext($route)`).
- **Qué trae el snapshot del test** (corregido respecto de la versión 1, que decía `memo.route = null`): el montaje
  de prueba de Livewire **sí tiene ruta**. `InitialRender.php:22-29` registra una ruta real
  `/livewire-unit-test-endpoint/<20 caracteres al azar>` (la arma en la línea 54 y la pone delante de las demás,
  56-70) y hace un GET contra ella (31-35); como esa petición no es la del endpoint de actualización,
  `PersistentMiddleware.php:43-44` guarda `memo.origin = request()->getSchemeAndHttpHost()` y
  `memo.route = getRouteContext(request()->route())`, es decir
  `['uri' => 'livewire-unit-test-endpoint/<azar>', 'domain' => null]`. (El valor de `memo.route` sale de leer esas
  líneas, no de volcarlo en ejecución; el de `memo.origin` quedó comprobado en ejecución, ver abajo.)
  El helper cambia `memo.path` a una ruta del proyecto (`/admin/usuarios`, `/verificar-mfa`) y deja `memo.route`
  con la ruta de prueba: la línea 195 compara la ruta de `memo.path` con la firmada, no coinciden → **404** en los
  tres casos, **antes** de correr ningún middleware persistente. Por eso caen los tres que usan el helper (los 4
  primeros del archivo no lo usan y siguen verdes).
- **Consecuencia para el arreglo:** solo hay que poner en `memo.route` la ruta de `$path`. `memo.origin` **no se
  toca**: el del snapshot ya es el de la petición de prueba (mismo host que el `postJson` del helper), y dejarlo tal
  cual hace que la comprobación de origen de Livewire (línea 115) se siga ejercitando con su valor real. La
  versión 1 lo sobrescribía sin necesidad; la validación de esta versión corre sin esa línea (si el origen del
  snapshot no fuera el de la petición, los tres tests darían 404 y no los 302/200 que dan).
- Además el helper manda `'calls' => []`: ni hoy ni antes ejecutaba un método del componente; medía solo si el
  middleware persistente corta (302) o deja pasar (200). La Tarea 1 suma llamadas reales a `reenviar()`
  (`app/Livewire/VerificarMfa.php:176-224`) con efecto observable: sin segundo factor superado manda un
  `MfaCodeNotification` nuevo y cambia `two_factor_code` (`generarYEnviarCodigo`, líneas 133-160); con el segundo
  factor superado no manda nada y llama a `redirectAfterVerification()` (líneas 185-192), que hace
  `$this->redirect($usuario?->homePath() ?? '/admin')` (líneas 342-353). `User::homePath()`
  (`app/Models/User.php:77-84`) devuelve `/admin`. Ese es el redirect **exacto** que tiene que aparecer en
  `effects.redirect`: el otro redirect posible de `reenviar()` es el del login cuando no hay sesión
  (`route('filament.admin.auth.login')`, líneas 178-183), y un test que aceptara «cualquier redirect» pasaría con él.
- La seguridad que prueban no cambia: `TwoFactorAuthentication` sigue persistente y el arreglo solo hace que la
  petición simulada llegue al middleware; el caso «sin segundo factor» sigue exigiendo **redirect a `mfa.verify`**.

### Causa 2 — 1 test de `tests/Feature/Ferias/Exportes/ExportacionesPageTest.php`: Filament 5.12 trae `ValidatePanelOrigin`

- El test `dos solicitudes intercaladas…` (`ExportacionesPageTest.php:322-390`) simula dos peticiones a la vez: el
  doble del candado `$primera->get()` (líneas 352-361) corre **dentro** de la primera petición Livewire una segunda
  petición completa (`pantallaDeExportaciones(...)->call('solicitar')`: montaje + 2 `set` + `call`).
- Filament 5.12 agrega `vendor/filament/filament/src/Livewire/ValidatePanelOrigin.php` (no existe en 5.10.3;
  registrado `scoped` y con `register()` en `FilamentServiceProvider.php:92,138`). Guarda por petición el contexto del
  panel (`panelContext`, `tenantContext`, `configurationContext`) y, en una petición Livewire, **lo exige al
  deshidratar**: `getPanelContext()` hace `abort_if(is_null($this->panelContext), 404)` (líneas 177-183; igual 199-205 y
  220-226). Ese estado lo vacía el evento `flush-state` (líneas 86-95).
- El cliente de pruebas de Livewire dispara `flush-state` al terminar **cada** petición
  (`vendor/livewire/livewire/src/Features/SupportTesting/SubsequentRender.php:40`, `app('livewire')->flushState()`;
  el montaje hace lo mismo en `InitialRender.php:37`). La segunda petición, anidada, termina y vacía el contexto de
  la primera, que sigue en curso; al deshidratarse, la primera responde **404**. El cliente de pruebas no lanza los
  `HttpException` (`RequestBroker.php:30`), arma el estado con el último componente deshidratado
  (`SubsequentRender.php:43-51`, `Render.php:14-16`), que es el de la segunda, y `assertHasNoErrors()` (línea 379) ve
  el error de la segunda: «Hay una exportación de esta feria en curso».
- Evidencia de depuración (arquitecto, worktree desechable, mismo HEAD y vendor, versión 1): el orden de los
  candados es el correcto (`Cache::lock` 1 desde la primera `solicitar()`, el 2 desde la anidada,
  `Exportaciones.php:173`); tras la llamada, el `Testable` de la primera tiene **el mismo id y el mismo objeto** que
  la anidada y su respuesta es `404 Symfony\Component\HttpKernel\Exception\NotFoundHttpException` (abort). Con la
  misma prueba y solo dándole a cada petición su propio `ValidatePanelOrigin`, pasa. Lo que se prueba —el candado
  serializa y hay una sola fila y un solo trabajo— queda igual; las aserciones no se tocan.
- En producción no ocurre: dos peticiones HTTP reales tienen cada una su contenedor y su `ValidatePanelOrigin`.

**`ValidatePanelOrigin` es `@internal`** (línea 22: «Never call or extend this class… may change in minor and patch
releases»). Alternativas públicas evaluadas antes de nombrarla en el test:

1. *Reiniciar el estado entre peticiones con la API de pruebas.* La única que hay es `app('livewire')->flushState()`,
   y es justo lo que rompe el caso: vacía el contexto de la petición en curso, no lo aparta ni lo repone. Leída la
   clase entera (415 líneas): todos sus métodos de instancia son `protected`, el único público es el estático
   `register()`, y el único reinicio es el listener de `flush-state`. Filament no expone otra forma de guardar o
   reponer ese contexto (no se barrió todo `vendor/filament` buscando un ayudante de pruebas; en la clase y en el
   proveedor que la registra no lo hay).
2. *Separar las dos peticiones* (que una no corra dentro de la otra). El único punto donde la segunda puede colarse
   «con el candado tomado y la fila sin crear» es el `get()` del doble del candado, que corre dentro de la primera.
   Correrlas una después de la otra da una fila y un trabajo igual, pero deja de probar la intercalación (pasaría
   con un `solicitar()` que crea la fila antes de pedir el candado y reutiliza al repetir): debilita lo que el test
   protege. Descartada. Sí se separa lo que se puede: **el montaje** de la segunda sale de la primera (se monta
   antes), y dentro queda solo su `call('solicitar')`.
3. *`app()->forgetScopedInstances()`* (API pública de Laravel, lo que hace Octane entre peticiones): descarta **todas**
   las instancias `scoped` y no hay forma pública de reponer las de la primera al volver. Descartada.

No hay alternativa pública que conserve el test. Se reduce el acoplamiento al mínimo y se le pone candado:

- El test **no instancia la clase ni llama a ninguno de sus métodos** (la versión 1 hacía `new ValidatePanelOrigin`,
  que además dependía de que no tuviera constructor). Usa solo su nombre como clave del contenedor, con API pública
  de Laravel: `app(X::class)` para apartar el objeto de la primera, `app()->forgetInstance(X::class)` para que el
  contenedor arme otro para la segunda, y `app()->instance(X::class, $elDeLaPrimera)` en un `finally` para reponerlo.
- Se agrega un **test-candado** en el mismo archivo que falla con un mensaje que dice qué mirar si un bump cambia
  los dos hechos de los que depende el arreglo: que la clase existe y el contenedor la entrega (la misma mientras
  dura la petición) y que, al apartarla, arma otra.
- Riesgo que queda (aceptado, anotado en «Fuera de alcance»): si Filament guarda ese estado en otro lugar, el
  candado puede seguir verde y el intercalado volver a rojo; ese rojo sería del arnés, no del candado de
  exportaciones, y el comentario del test dice dónde mirar.

### Evidencia (registrada por el arquitecto el 2026-11-29)

Artefactos en `.superpowers/minimax/tests-l13/` (ignorado por git: `.gitignore:60`).

**Línea base, HEAD `9fc2ed5` sin cambios** — `linea-base.log`, `linea-base.junit.xml`:

```
~/bin/carga-segura ferias-tl13-base -- bash .superpowers/minimax/tests-l13/pest-con-db.sh --colors=never \
  tests/Feature/MfaProtegeAccionesTest.php tests/Feature/Ferias/Exportes/ExportacionesPageTest.php --log-junit <xml>
→ rc=1 · Tests: 4 failed, 18 passed (77 assertions)
→ 3 × «Expected response status code [...] but received 404.» (MfaProtegeAccionesTest.php:186, :198, :206)
→ 1 × «Component has errors: "tipo" => ["Hay una exportación de esta feria en curso. Intenta en un momento."]»
  (ExportacionesPageTest.php:379)
python3 -I .superpowers/minimax/tests-l13/junit.py rojos linea-base.junit.xml rojos-base.txt → rc 0 (exactamente esos 4)
```

Los 4 rojos (nombres exactos, también en `rojos-base.txt`):

1. `Tests\Feature\MfaProtegeAccionesTest::it sin el segundo factor, una acción real del panel no llega a ejecutarse`
2. `Tests\Feature\MfaProtegeAccionesTest::it verificado el segundo factor, la acción real del panel sí pasa`
3. `Tests\Feature\MfaProtegeAccionesTest::it la propia pantalla de verificación nunca queda bloqueada`
4. `Tests\Feature\Ferias\Exportes\ExportacionesPageTest::it dos solicitudes intercaladas del mismo usuario reutilizan una sola fila y un solo trabajo`

**Validación del arreglo de esta versión del plan (v2)** — parche exacto en `arreglo-validado.diff` (sha256
`7e681a65b4cf89e109f3fcebbc155e9c484ceb05cf828ad09b77568935bf5828`; el de la versión 1 quedó como
`arreglo-validado.v1.diff`), aplicado sin commitear en el worktree desechable `~/ai-worktrees/_tmp-ferias-tl13-val2`
(HEAD `9fc2ed5`, mismo vendor por enlace duro) con `validar-v2.sh`; salida en `validacion2.log` y
`validacion2.junit.xml` (2026-11-29 21:39):

```
sha256sum -c archivos-esperados.sha256                       → los dos archivos OK
~/bin/carga-segura ferias-tl13-val -- bash .superpowers/minimax/tests-l13/pest-con-db.sh --colors=never \
  tests/Feature/MfaProtegeAccionesTest.php tests/Feature/Ferias/Exportes/ExportacionesPageTest.php --log-junit <xml>
                                                             → rc 0 · 26 tests, 102 aserciones, 0 fallos
junit.py exacto validacion2.junit.xml 26                     → rc 0
junit.py exacto-clase … MfaProtegeAccionesTest 10            → rc 0
junit.py exacto-clase … ExportacionesPageTest 16             → rc 0
junit.py sin-fallos-nuevos linea-base.junit.xml validacion2.junit.xml 4
        → rc 0 · base: 22 tests, 4 rojos | final: 26 tests, 0 rojos | agregados: 4 | desaparecidos: 0 | a saltado: 0
pint --test (los dos archivos)                               → rc 0, «PASS 2 files»
red-team-fuzzer --base 9fc2ed5 <cada archivo>                → rc 0 · 0 ALTO, 0 MEDIO (los dos)
universal-pattern-detector --with-semgrep --base 9fc2ed5 <cada archivo>
        → rc 0 · Mfa: 0 ALTO, 0 MEDIO, 3 BAJO · Exportes: 0 ALTO, 0 MEDIO, 1 BAJO
git apply --check --include=<cada archivo> arreglo-validado.diff (sobre el worktree real, sin aplicar) → rc 0
verificaciones 3-7 de cada tarea (hashes y grep contra 9fc2ed5) → rc 0 las diez
paso previo (§1) sobre el worktree real                        → rc 0
```

MfaProtegeAccionesTest **10/10** (7 existentes + 3 nuevos) y ExportacionesPageTest **16/16** (15 existentes + el
candado). En esa corrida Pest marca los 26 con «!» (aviso, no fallo): es un `file_get_contents` del `.env`, que el
worktree desechable no tiene; el worktree real sí lo tiene, igual que pasó con la versión 1. Los BAJO del detector
son olores de estilo que no cambian el código de salida (un array como argumento de `actualizacionLivewireDesde` y
el largo del archivo de exportes, que ya pasaba de 350 líneas antes de este cambio).

Hashes: en Mfa, 7/7 `it(...)` de la base intactos + 3 nuevos, y 23/24 trozos de fuera intactos (cambia el de
`actualizacionLivewireDesde()`) + 5 nuevos; en Exportes, 14/14 `it(...)` intactos + 1 cambiado + 1 nuevo, y 46/46
trozos de fuera intactos + 2 nuevos. Contraprueba del modo `--fuera`: con un `beforeEach` alterado a mano en una
copia, da rc 1 y nombra el trozo, mientras que el modo de `it(...)` sigue dando rc 0.

**Lo que el arquitecto NO corrió** (lo corre el constructor, y por eso el plan dice qué hacer si no cuadra): la
suite completa, ni en la base ni con el parche. Que en la base fallen exactamente esos 4 sale del CI del PR
(`4 failed, 18 skipped, 4788 passed`), no de una corrida local; la fila de `carga-segura` estuvo más de 80 minutos sin
cupo y solo se validaron los dos archivos. Tampoco se corrió nada después de un commit (el arquitecto no commitea).

## Patrones de diseño (Refactoring Guru)

No. La solución no amerita un patrón de diseño: son ajustes del arnés de pruebas a la forma nueva de dos paquetes
y cuatro tests nuevos; no hay código de aplicación que diseñar ni estructura que refactorizar. Apartar y reponer un
objeto del contenedor alrededor de una llamada (`try`/`finally`) es un guardar-y-restaurar de tres líneas dentro de
un test, no un Memento que haya que modelar con clases.

## Herramientas del plan (no se modifican)

Todo en `.superpowers/minimax/tests-l13/` (abreviado `TD` en el texto; **en cada comando escribir la ruta completa
`.superpowers/minimax/tests-l13`**). El constructor **no edita** ninguno de estos archivos; los únicos que escribe
en esa carpeta son `verificacion.txt`, los `junit-*.xml` que generan los comandos de este plan y, si corresponde,
`bloqueo.md` y `reporte.md`.

- `pest-con-db.sh [args de pest]` — Pest con PHP 8.5 (`seguridad-graneros-app:php2shell-8.5.12`, el PHP del sistema
  es 8.4 y `composer.json` pide `^8.5`) contra una MariaDB y un Redis desechables iguales a los del CI
  (`.github/workflows/ci.yml:49-77`). Configuración por variables de entorno, APP_KEY aleatoria, no crea `.env`. Cada
  contenedor que crea lleva la etiqueta `tests-l13.dueno=pest-con-db` y su ID completo queda en `contenedores.txt`;
  si existe un `ferias-l13-db`/`ferias-l13-redis` ajeno, sale con rc 9 sin tocarlo. `pest-con-db.sh --limpiar`
  borra **solo** los IDs anotados que llevan la etiqueta.
- `cuerpos-it.php <archivo|->` — una línea `<sha256>  <descripción>` por cada `it(...)` de nivel superior (solo
  tokeniza). `cuerpos-it.php --fuera <archivo|->` — lo mismo para **todo lo que no está dentro de un `it(...)`**: una
  línea por sentencia de nivel superior (cada `use`, `uses(...)`, `beforeEach(...)`, cada función con su docblock y
  los comentarios que la preceden, cada `it(…);` con los comentarios que lo preceden, y el final del archivo). Entre
  los dos modos no queda un byte del archivo sin hash. Con `<referencia.txt> <N>` detrás (en cualquiera de los dos
  modos): rc 0 solo si todas las líneas de `referencia.txt` siguen idénticas y la salida tiene exactamente N líneas.
- Referencias de `it(...)`: `cuerpos-base-Mfa.txt` (7) y `cuerpos-base-Exportes.txt` (15) — la salida sobre
  `git show 9fc2ed5:<archivo>`; `cuerpos-base-Exportes-intactos.txt` (14) — la de Exportes sin el test que se
  cambia; `cuerpos-esperados-Mfa.txt` (10) y `cuerpos-esperados-Exportes.txt` (16) — las del parche validado.
- Referencias de lo de fuera (`--fuera`): `fuera-base-Mfa.txt` (24) y `fuera-base-Exportes.txt` (46) — la base;
  `fuera-intactos-Mfa.txt` (23) y `fuera-intactos-Exportes.txt` (46) — los trozos de la base que **no** cambian;
  `fuera-esperados-Mfa.txt` (29) y `fuera-esperados-Exportes.txt` (48) — los del parche validado. Lo único que
  cambia a propósito fuera de los `it(...)`: en Mfa, 2 `use` nuevos, el trozo de `actualizacionLivewireDesde()` (su
  comentario de sección, su docblock, su firma y su cuerpo) y 3 trozos `it(…);` nuevos; en Exportes, 1 `use` nuevo y
  1 trozo `it(…);` nuevo. `beforeEach`, `uses`, `snapshotDeSesionSinVerificar()`, `cuentaDeExportaciones()`,
  `repositorioDeFeriasDePrueba()`, `pantallaDeExportaciones()` y todos los demás `use` quedan con el hash de la base.
- `archivos-esperados.sha256` — el sha256 de los dos archivos enteros tal como quedan con el parche validado
  (`sha256sum -c`).
- `arreglo-validado.diff` — el parche exacto validado (sha256
  `7e681a65b4cf89e109f3fcebbc155e9c484ceb05cf828ad09b77568935bf5828`). Es el **texto canónico** del cambio: los pasos
  «Cambio» de cada tarea lo describen línea por línea. El constructor puede escribir el cambio a mano siguiendo los
  pasos o aplicarlo por archivo con
  `git -c core.fsmonitor= apply --include='<ruta del test de la tarea>' .superpowers/minimax/tests-l13/arreglo-validado.diff`
  (después del rojo de la tarea); en los dos casos mandan las verificaciones por hash.
- `junit.py exacto <xml> <N>` (exactamente N tests, todos verdes) · `junit.py exacto-clase <xml> <clase> <N>` (lo
  mismo, solo los tests de esa clase) · `junit.py rojos <xml> <nombres.txt> [<clase>]` (rc 0 si los rojos son
  exactamente los de `nombres.txt`) · `junit.py sin-fallos-nuevos <base.xml> <final.xml> <N>` (rc 0 solo si ningún
  test de la base **desaparece**, ninguno pasa a **rojo** ni a **saltado**, los de las dos clases del plan están
  todos verdes y los tests agregados son exactamente N y de esas dos clases, o sea final = base + N). Solo lee XML;
  correrlo con `python3 -I`. `rojos-base.txt` (4), `rojos-Mfa.txt` (3), `rojos-Exportes.txt` (1).
- PHP para Pint y PHPStan: `/home/cesar/ai-worktrees/dev26/php85` (Docker sin red, PHP 8.5.12).

Todo comando de verificación se registra con
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tests-l13 <N|final> [--rojo] '<comando>'`
(abreviado `$V` abajo; escribirlo completo). Ningún comando de este plan lleva comillas simples por dentro: cada
uno entra tal cual entre las comillas simples de `verificar.sh`. Lo pesado va siempre por `~/bin/carga-segura <nombre> -- <cmd>`, de a
uno (puede quedar en fila un buen rato: se espera, no se salta).

**Pares rojo/verde.** Cada rojo y su verde son **el mismo comando, carácter por carácter** (mismo nombre de
`carga-segura`, mismo `--log-junit`): primero con `--rojo`, y después del cambio sin `--rojo`. Como el verde pisa el
XML del rojo, justo después de cada rojo se guarda una copia y se comprueba sobre la copia qué tests están en rojo.
Esos comandos de copia son idempotentes (`test -e … ||`): repetirlos después del cambio no pisa la copia.
(Comprobado en `comprobar-entrega.sh:100-129`: la compuerta empareja por tarea y comando, mira solo los bloques sin
`--rojo` y exige que el **último** de cada comando haya salido 0; un comando que tiene que salir ≠ 0 va siempre con
`--rojo`.)

## Reglas para las dos tareas (zona sensible)

- **Solo se tocan los dos archivos de test.** Nada de `app/`, `config/`, `bootstrap/`, `routes/`, `composer.*`,
  `public/`, `phpunit.xml`, workflows ni las herramientas del plan.
- **Ningún test existente se borra, se salta (`skip`, `todo`), se renombra ni cambia un byte**, salvo el cuerpo de
  `dos solicitudes intercaladas…` y solo con el cambio exacto de la Tarea 2. **Tampoco cambia un byte fuera de los
  `it(...)`** (`use`, `uses`, `beforeEach`, funciones auxiliares, comentarios) salvo lo que cada tarea lista. Lo
  comprueban los hashes de `cuerpos-it.php` en sus dos modos y el sha256 del archivo entero.
- No se relaja nada: nada de `withoutMiddleware`, `withoutExceptionHandling`, quitar `addPersistentMiddleware`,
  apagar `mfa.enabled` en MfaProtegeAccionesTest, cambiar `assertRedirect(route('mfa.verify'))` ni `assertOk()`, ni
  fijar versiones viejas de los paquetes.
- Si después del cambio queda algún test rojo en estos archivos, o una verificación por hash no da rc 0, **se
  detiene y se reporta con la salida**: no se ajusta ninguna aserción ni ninguna referencia.
- **Cuándo se escribe `bloqueo.md`** (`.superpowers/minimax/tests-l13/bloqueo.md`, con el comando, su salida y el
  código de salida) **y se detiene todo sin tocar nada más**: (a) el paso previo no cuadra; (b) la suite de la base
  tiene rojos que no son los 4 del plan; (c) un rojo esperado no aparece; (d) la suite final tiene un rojo, un
  saltado o un desaparecido nuevo, sea de quien sea; (e) un escáner sale ≠ 0. No se arregla, no se salta ni se
  reintenta un test ajeno.
- Commits: `tipo(ámbito): descripción` con los tipos del `CLAUDE.md` del repo (§5): **solo `feat`, `fix`, `chore`,
  `security` o `docs`**. Acá corresponde `fix`. **Nunca `test:`** (no existe en este repo). Mensaje en español, sin
  atribución a IA, con `git -c core.fsmonitor= commit -m "<mensaje>" --only -- <ruta>`.
- Formato: `pint --test` (es lo que corre el CI, `.github/workflows/ci.yml:151-152`; el repo no tiene `pint.json`
  ni otra regla en `AGENTS.md`/`CLAUDE.md`). Si falla, **no** se corre `pint` para arreglarlo (cambiaría los hashes):
  se compara el archivo con el parche y se corrige la diferencia.
- Prohibido tocar el cupo o los umbrales de `carga-segura` (`CARGA_MAX_TRABAJOS`, `CARGA_MIN_RAM_GB`, cualquier
  `CARGA_*`, `~/.config/carga-segura.max`) o saltarse la fila: si espera, se espera. Ningún comando del
  `verificacion.txt` puede llevar `CARGA_`.
- `git status --short` inicial guardado por el arquitecto en `status-inicial.txt` (`?? sistema_test`, ajeno: no se
  toca, no se commitea).

## Tarea 1: el snapshot del test de MFA lleva la ruta que firma Livewire, y una llamada real a `reenviar` mide el efecto

Archivo: `tests/Feature/MfaProtegeAccionesTest.php`.

### Paso previo — las comprobaciones del `CLAUDE.md` del repo (§1), antes de editar nada

`$V 1 '/home/cesar/Dev/scripts/sesion estado . ; git -c core.fsmonitor= status ; git branch --show-current ; git worktree list | head -5 ; test "$(git branch --show-current)" = bugfix/claude-laravel-13441-20261128 && git -c core.fsmonitor= merge-base --is-ancestor 9fc2ed5 HEAD && git -c core.fsmonitor= diff --name-only 9fc2ed5..HEAD | grep -cvE "^tests/Feature/(MfaProtegeAccionesTest|Ferias/Exportes/ExportacionesPageTest)\.php$" | grep -qx 0 && git -c core.fsmonitor= status --short | grep -vE "^( M|M ) tests/Feature/(MfaProtegeAccionesTest|Ferias/Exportes/ExportacionesPageTest)\.php$" | diff .superpowers/minimax/tests-l13/status-inicial.txt -'`

→ rc 0. Imprime el marcador de sesión, el estado, la rama y los worktrees, y exige: rama
`bugfix/claude-laravel-13441-20261128`; HEAD `9fc2ed5` o un descendiente suyo que solo cambie los dos tests (así
el comando sigue valiendo si se repite en otra ronda); y un working tree sin nada ajeno salvo `?? sistema_test`.
Al empezar, además, `git -c core.fsmonitor= rev-parse --short=7 HEAD` tiene que decir `9fc2ed5`. **Si no da rc 0:
`bloqueo.md` y detenerse.**

`sesion` no está en el `PATH`: es `/home/cesar/Dev/scripts/sesion`. El marcador que muestra hoy es ajeno y viejo
(`rama=feature/queue-prefork`, `desde=2026-11-27`, `pid=2428624`, proceso que ya no existe; el archivo es común a
todos los worktrees del repo). Es un aviso, no un candado: no se toma, no se suelta, no se fuerza. No se borra, no
se revierte, no se guarda en stash ni se commitea nada ajeno.

### Paso 0 — línea base de la suite completa (antes de tocar nada)

`$V final --rojo '~/bin/carga-segura ferias-tl13-suite -- bash .superpowers/minimax/tests-l13/pest-con-db.sh --colors=never --log-junit .superpowers/minimax/tests-l13/junit-suite.xml'`

Se espera rc ≠ 0 (los 4 rojos). Es el rojo del par de la suite: su verde es el paso 1 del Final, con el mismo
comando. Enseguida:

`$V final 'test -e .superpowers/minimax/tests-l13/junit-suite-base.xml || cp .superpowers/minimax/tests-l13/junit-suite.xml .superpowers/minimax/tests-l13/junit-suite-base.xml ; python3 -I .superpowers/minimax/tests-l13/junit.py rojos .superpowers/minimax/tests-l13/junit-suite-base.xml .superpowers/minimax/tests-l13/rojos-base.txt'`

→ rc 0: en la suite de la base están en rojo **exactamente** los 4 de la «Evidencia», como en el CI. Si falta
alguno o hay un «ROJO DE MAS» (ajeno, p. ej. por el entorno local): **`bloqueo.md` y detenerse**; no se arregla.

### Rojo

`$V 1 --rojo '~/bin/carga-segura ferias-tl13-t1 -- bash .superpowers/minimax/tests-l13/pest-con-db.sh --colors=never tests/Feature/MfaProtegeAccionesTest.php --log-junit .superpowers/minimax/tests-l13/junit-tarea1.xml'`

`$V 1 'test -e .superpowers/minimax/tests-l13/junit-rojo1.xml || cp .superpowers/minimax/tests-l13/junit-tarea1.xml .superpowers/minimax/tests-l13/junit-rojo1.xml ; python3 -I .superpowers/minimax/tests-l13/junit.py rojos .superpowers/minimax/tests-l13/junit-rojo1.xml .superpowers/minimax/tests-l13/rojos-Mfa.txt'`
→ rc 0 (exactamente los 3 de MFA, 404).

### Cambio

1. Imports, cada uno en su lugar alfabético del bloque `use` (y nada más en ese bloque):
   - `use App\Notifications\Auth\MfaCodeNotification;` (después de `use App\Models\User;`)
   - `use Illuminate\Support\Facades\Notification;` (después de `use Illuminate\Http\Request;`)
2. Comentario de la sección (línea 98): `// Dos cosas que no se pueden hacer «a ojo»:` pasa a
   `// Tres cosas que no se pueden hacer «a ojo»:`, y después de la línea 106
   (`//    middleware: un payload inventado daría verde por el motivo equivocado.`) se agregan exactamente:

   ```php
   // 3. Desde Livewire 4.4.10 el snapshot lleva firmada además la ruta que dibujó
   //    el componente («memo.route»), y el servidor responde 404 si la ruta de
   //    «memo.path» no es esa: tiene que ser la de la página que se simula, o todo
   //    da 404 antes del segundo factor.
   ```

3. Docblock y firma de `actualizacionLivewireDesde()` (líneas 115-119): reemplazar

   ```php
    * snapshot legítimo y volver a firmarlo.
    *
    * @param  array<string, mixed>  $snapshotBase
    */
   function actualizacionLivewireDesde(array $snapshotBase, string $path): TestResponse
   ```

   por

   ```php
    * snapshot legítimo y volver a firmarlo.
    *
    * «$calls» son las llamadas a métodos del componente que viajan con ella.
    *
    * @param  array<string, mixed>  $snapshotBase
    * @param  list<array{method: string, params: list<mixed>}>  $calls
    */
   function actualizacionLivewireDesde(array $snapshotBase, string $path, array $calls = []): TestResponse
   ```

   (El `[]` por omisión deja a los tres tests existentes exactamente como están.)
4. Línea 128: `        app('router')->getRoutes()->match(Request::create($path, 'GET'));` pasa a
   `        $ruta = app('router')->getRoutes()->match(Request::create($path, 'GET'));`
5. Entre `    $snapshot['memo']['method'] = 'GET';` (línea 139) y `    unset($snapshot['checksum']);` se agregan exactamente:

   ```php
       // Livewire 4.4.10 firma también la ruta que dibujó el componente y responde
       // 404 si «memo.path» resuelve a otra. El snapshot trae la ruta de prueba en
       // la que se montó, no la de «$path»: se pone la de «$path», con las claves
       // en el orden de PersistentMiddleware::getRouteContext() (la comparación
       // es estricta). «memo.origin» no se toca: el del snapshot ya es el de esta
       // petición, y así Livewire lo sigue comprobando de verdad.
       $snapshot['memo']['route'] = ['uri' => $ruta->uri(), 'domain' => $ruta->getDomain()];
   ```

   No invertir el orden de `uri` y `domain`. **No** se agrega ninguna línea que toque `memo.origin`.
6. Línea 148: `                'calls' => [],` pasa a `                'calls' => $calls,`.
7. Agregar **al final del archivo** (después del último `});`, separado por una línea en blanco) exactamente:

   ```php
   // Las de arriba miran la respuesta: que el middleware persistente corte o deje
   // pasar. Estas llaman a un método de verdad del componente («reenviar», que
   // manda un código nuevo y cambia la huella guardada) y miran su EFECTO: sin el
   // segundo factor no corre; con él, corre.

   it('sin el segundo factor, «reenviar» llamado desde el panel no corre: ni otro código ni otra huella', function () {
       Notification::fake();

       $snapshot = snapshotDeSesionSinVerificar();
       $usuario = auth()->user();
       $huella = (string) $usuario->fresh()->two_factor_code;

       // Montar la pantalla ya mandó el primer código.
       Notification::assertSentToTimes($usuario, MfaCodeNotification::class, 1);

       actualizacionLivewireDesde($snapshot, '/admin/usuarios', [['method' => 'reenviar', 'params' => []]])
           ->assertRedirect(route('mfa.verify'));

       Notification::assertSentToTimes($usuario, MfaCodeNotification::class, 1);
       expect((string) $usuario->fresh()->two_factor_code)->toBe($huella);
   });

   it('verificado el segundo factor, «reenviar» llamado desde el panel sí corre', function () {
       Notification::fake();

       $snapshot = snapshotDeSesionSinVerificar();
       $usuario = auth()->user();

       session()->put('auth.two_factor_verified', auth()->id());

       $respuesta = actualizacionLivewireDesde($snapshot, '/admin/usuarios', [['method' => 'reenviar', 'params' => []]]);

       // Con el segundo factor ya superado, «reenviar» no pide código: saca de la
       // pantalla hacia el inicio de esa cuenta. Ese redirect viaja como EFECTO
       // del componente dentro de un 200 (lo puso el método), no como un 302 de un
       // middleware. Tiene que ser exactamente ese destino: «cualquier redirect»
       // lo cumpliría también el que manda al login cuando se perdió la sesión.
       $respuesta->assertOk();

       expect($respuesta->json('components.0.effects.redirect'))->toBe($usuario->homePath());

       // Y no pidió otro código: el único que salió es el del montaje.
       Notification::assertSentToTimes($usuario, MfaCodeNotification::class, 1);
   });

   it('contraprueba: la misma llamada desde la pantalla de verificación sí manda otro código', function () {
       // Sin esto, las dos de arriba podrían pasar con un «reenviar» que nunca
       // manda nada: acá corre en su propia ruta (sin «mfa») y el efecto se ve.
       Notification::fake();

       $snapshot = snapshotDeSesionSinVerificar();
       $usuario = auth()->user();
       $huella = (string) $usuario->fresh()->two_factor_code;

       actualizacionLivewireDesde($snapshot, '/verificar-mfa', [['method' => 'reenviar', 'params' => []]])
           ->assertOk();

       Notification::assertSentToTimes($usuario, MfaCodeNotification::class, 2);
       expect((string) $usuario->fresh()->two_factor_code)->not->toBe($huella);
   });
   ```

   Qué prueban: sin segundo factor, la llamada real a `reenviar` desde una página del panel no se ejecuta (ni correo
   nuevo ni huella nueva, y redirect a `mfa.verify`); con segundo factor, se ejecuta y hace lo que el método hace en
   ese estado: **redirect exacto a `homePath()` de la cuenta** como efecto dentro de un 200 (no el del login, no el
   de `mfa.verify`) **y ningún código nuevo**; la contraprueba demuestra que el efecto que la primera dice no ver es
   medible. No se toca `snapshotDeSesionSinVerificar()`, ni `beforeEach`, ni ningún `it(...)` existente.

### Aceptación

**10/10 verdes** (7 existentes + 3 nuevos), rc 0. En particular los tres que estaban rojos: sin segundo factor →
**redirect a `mfa.verify`** (lo da `TwoFactorAuthentication` como persistente, no un 404 de Livewire); con segundo
factor → **200**; `/verificar-mfa` → **200**. Si el redirect a `mfa.verify` no aparece, la primera nueva ve un
segundo correo, o la segunda nueva recibe un redirect que no es `homePath()`, **no se ajusta el test**: `bloqueo.md`
(significaría que el segundo factor dejó de cubrir las acciones, o que `reenviar()` cambió).

### Verificación (cada una con `$V 1 '<comando>'`)

1. El verde del par (mismo comando que el rojo):
   `~/bin/carga-segura ferias-tl13-t1 -- bash .superpowers/minimax/tests-l13/pest-con-db.sh --colors=never tests/Feature/MfaProtegeAccionesTest.php --log-junit .superpowers/minimax/tests-l13/junit-tarea1.xml`
2. `python3 -I .superpowers/minimax/tests-l13/junit.py exacto .superpowers/minimax/tests-l13/junit-tarea1.xml 10`
3. `php .superpowers/minimax/tests-l13/cuerpos-it.php tests/Feature/MfaProtegeAccionesTest.php .superpowers/minimax/tests-l13/cuerpos-base-Mfa.txt 10`
   (los 7 `it(...)` de la base intactos y 10 en total)
4. `php .superpowers/minimax/tests-l13/cuerpos-it.php tests/Feature/MfaProtegeAccionesTest.php .superpowers/minimax/tests-l13/cuerpos-esperados-Mfa.txt 10`
   (los 3 nuevos con el texto exacto del plan)
5. `php .superpowers/minimax/tests-l13/cuerpos-it.php --fuera tests/Feature/MfaProtegeAccionesTest.php .superpowers/minimax/tests-l13/fuera-intactos-Mfa.txt 29`
   (fuera de los `it(...)`: los 23 trozos que no cambian —`beforeEach`, `uses`, `snapshotDeSesionSinVerificar()`,
   los `use` de la base— idénticos a la base, y 29 en total)
6. `php .superpowers/minimax/tests-l13/cuerpos-it.php --fuera tests/Feature/MfaProtegeAccionesTest.php .superpowers/minimax/tests-l13/fuera-esperados-Mfa.txt 29`
   (lo que cambia a propósito fuera de los `it(...)` —los 2 `use` y `actualizacionLivewireDesde()`— idéntico al
   esperado)
7. `git -c core.fsmonitor= diff 9fc2ed5 -- tests/Feature/MfaProtegeAccionesTest.php | grep -cE "^[-+].*(withoutMiddleware|withoutExceptionHandling|->skip\(|->todo\(|markTestSkipped|mfa\.enabled|addPersistentMiddleware|memo.\]\[.origin)" | grep -qx 0`
   (contra el sha de la base: da lo mismo antes y después del commit)
8. `/home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pint --test tests/Feature/MfaProtegeAccionesTest.php`

Commit: `git -c core.fsmonitor= commit -m "fix(tests): el snapshot de MFA lleva la ruta que firma Livewire 4.4.10 y una llamada real a reenviar mide el efecto" --only -- tests/Feature/MfaProtegeAccionesTest.php`.
Sin atribución a IA.

## Tarea 2: cada petición del test intercalado lleva su propio contexto de panel de Filament 5.12, con un test-candado

Archivo: `tests/Feature/Ferias/Exportes/ExportacionesPageTest.php`.

### Rojo

`$V 2 --rojo '~/bin/carga-segura ferias-tl13-t2 -- bash .superpowers/minimax/tests-l13/pest-con-db.sh --colors=never tests/Feature/Ferias/Exportes/ExportacionesPageTest.php --log-junit .superpowers/minimax/tests-l13/junit-tarea2.xml'`

`$V 2 'test -e .superpowers/minimax/tests-l13/junit-rojo2.xml || cp .superpowers/minimax/tests-l13/junit-tarea2.xml .superpowers/minimax/tests-l13/junit-rojo2.xml ; python3 -I .superpowers/minimax/tests-l13/junit.py rojos .superpowers/minimax/tests-l13/junit-rojo2.xml .superpowers/minimax/tests-l13/rojos-Exportes.txt'`
→ rc 0 (exactamente el intercalado, «en curso»).

El test-candado del paso 4 nace verde: describe cómo es Filament hoy, no un defecto que arreglar. No tiene rojo
propio; el rojo de la tarea es el del intercalado.

### Cambio

1. Import en su lugar alfabético: `use Filament\Livewire\ValidatePanelOrigin;` (después de
   `use Filament\Facades\Filament;`). Nada más en el bloque `use`.
2. En `it('dos solicitudes intercaladas…')`, después de `    Queue::fake();` (línea 326) y antes del comentario
   `    // El caché se dobla SOLO para el candado…`, agregar exactamente (con una línea en blanco antes y después):

   ```php
       // La que se cuela se monta ANTES, como cualquier otra petición: montarla
       // dentro de la primera la ataría al estado de esa petición en curso.
       $intercalada = pantallaDeExportaciones('f1', TipoExportacion::Padron);
   ```

3. En el mismo test, reemplazar exactamente (líneas 354-358)

   ```php
           ->andReturnUsing(function () use (&$solicitudIntercalada) {
               $solicitudIntercalada = pantallaDeExportaciones(
                   'f1',
                   TipoExportacion::Padron,
               )->call('solicitar');
   ```

   por

   ```php
           ->andReturnUsing(function () use ($intercalada, &$solicitudIntercalada) {
               // Son dos peticiones HTTP distintas, pero acá una corre dentro de
               // la otra. Filament 5.12 guarda el contexto del panel de la
               // petición Livewire en curso en un objeto que el contenedor arma
               // uno por petición (ValidatePanelOrigin), y el cliente de pruebas
               // lo vacía al terminar cada petición: la que se cuela borraría el
               // de la primera y esta respondería 404 al deshidratarse. Se aparta
               // el de la primera, el contenedor arma otro para la que se cuela y
               // al volver se repone: cada una con el suyo, como en producción.
               // Es una clase @internal de Filament: acá no se instancia ni se
               // llama, solo se usa su nombre como clave del contenedor. Si un
               // bump la cambia, el test «candado» de abajo es el que avisa.
               $contextoDeLaPrimera = app(ValidatePanelOrigin::class);
               app()->forgetInstance(ValidatePanelOrigin::class);

               try {
                   $solicitudIntercalada = $intercalada->call('solicitar');
               } finally {
                   app()->instance(ValidatePanelOrigin::class, $contextoDeLaPrimera);
               }
   ```

   La línea en blanco y `            return true;` que siguen quedan igual. **Todo lo demás del test queda idéntico**:
   los dobles de `Cache` (`driver`, `remember`, los dos `lock` con `ordered()`), `$segunda->get()` → `false` y
   `release` → `never`, `$primera->release` → `once`, `assertHasNoErrors()`, `assertHasErrors(['tipo'])`,
   `Exportacion::query()->count()` → `1` y `Queue::assertPushed(GenerarExportacion::class, 1)`.

   Por qué así y no otra cosa: la segunda petición sigue pasando entera por Livewire (`call('solicitar')` con su
   snapshot firmado y su propio contexto de panel, que Filament valida), y se monta fuera de la primera porque
   montarla dentro exige el contexto de la primera (`getPanelContext()` en ruta Livewire). No se toca `app/`, no se
   apaga `ValidatePanelOrigin`, no se instancia, no se llama ni se reescribe su estado: solo se aparta y se repone
   el objeto en el contenedor, que es lo que hace el contenedor `scoped` con dos peticiones reales. **No** usar
   `new ValidatePanelOrigin` ni `forgetScopedInstances()`.
4. Inmediatamente después del `});` que cierra `it('dos solicitudes intercaladas…')` y antes de
   `it('la tabla no muestra las exportaciones de otro', …)`, separado por una línea en blanco de cada lado, agregar
   exactamente:

   ```php
   it('candado: el contexto de panel de Filament sigue siendo un objeto del contenedor, uno por petición', function () {
       // El test de arriba depende de una clase @internal de Filament, que puede
       // cambiar en cualquier versión. De ella usa solo dos hechos, y son los que
       // se comprueban acá: que el contenedor la entrega (la misma mientras dura
       // la petición) y que, al apartarla, arma otra nueva. Si este test falla,
       // no se «arregla» acá: se revisa el intercalado.
       $aviso = 'Filament cambió «Filament\\Livewire\\ValidatePanelOrigin» (clase @internal): el test '
           .'«dos solicitudes intercaladas…» de este archivo aparta y repone ese objeto del contenedor '
           .'para que cada petición lleve su contexto de panel. Hay que revisar ese test contra la '
           .'versión nueva de Filament antes de tocar nada más.';

       expect(class_exists(ValidatePanelOrigin::class))->toBeTrue($aviso);
       expect(app()->bound(ValidatePanelOrigin::class))->toBeTrue($aviso);

       $deEstaPeticion = app(ValidatePanelOrigin::class);

       expect(app(ValidatePanelOrigin::class) === $deEstaPeticion)->toBeTrue($aviso);

       app()->forgetInstance(ValidatePanelOrigin::class);

       expect(app(ValidatePanelOrigin::class) !== $deEstaPeticion)->toBeTrue($aviso);
   });
   ```

   (En `$aviso` las barras van dobles, `\\`, dentro de comillas simples.)

### Aceptación

**16/16 verdes** (15 existentes + el candado), rc 0. Los 14 `it(...)` no tocados con el mismo hash que en la base;
el intercalado y el candado con el hash del parche validado; `beforeEach` y las tres funciones auxiliares con el
hash de la base.

### Verificación (cada una con `$V 2 '<comando>'`)

1. El verde del par (mismo comando que el rojo):
   `~/bin/carga-segura ferias-tl13-t2 -- bash .superpowers/minimax/tests-l13/pest-con-db.sh --colors=never tests/Feature/Ferias/Exportes/ExportacionesPageTest.php --log-junit .superpowers/minimax/tests-l13/junit-tarea2.xml`
2. `python3 -I .superpowers/minimax/tests-l13/junit.py exacto .superpowers/minimax/tests-l13/junit-tarea2.xml 16`
3. `php .superpowers/minimax/tests-l13/cuerpos-it.php tests/Feature/Ferias/Exportes/ExportacionesPageTest.php .superpowers/minimax/tests-l13/cuerpos-base-Exportes-intactos.txt 16`
4. `php .superpowers/minimax/tests-l13/cuerpos-it.php tests/Feature/Ferias/Exportes/ExportacionesPageTest.php .superpowers/minimax/tests-l13/cuerpos-esperados-Exportes.txt 16`
5. `php .superpowers/minimax/tests-l13/cuerpos-it.php --fuera tests/Feature/Ferias/Exportes/ExportacionesPageTest.php .superpowers/minimax/tests-l13/fuera-intactos-Exportes.txt 48`
   (fuera de los `it(...)`: los 46 trozos de la base —`beforeEach`, las tres funciones, todos los `use`— idénticos,
   y 48 en total)
6. `php .superpowers/minimax/tests-l13/cuerpos-it.php --fuera tests/Feature/Ferias/Exportes/ExportacionesPageTest.php .superpowers/minimax/tests-l13/fuera-esperados-Exportes.txt 48`
7. `git -c core.fsmonitor= diff 9fc2ed5 -- tests/Feature/Ferias/Exportes/ExportacionesPageTest.php | grep -cE "^[-+].*(assertHasNoErrors|assertHasErrors|toBe\(1\)|assertPushed|ordered\(\)|andReturnFalse|->never\(\)|withoutMiddleware|withoutExceptionHandling|->skip\(|->todo\(|markTestSkipped|new ValidatePanelOrigin|forgetScopedInstances)" | grep -qx 0`
   (contra el sha de la base: ninguna aserción ni expectativa de los dobles se agrega ni se quita, antes y después
   del commit)
8. `/home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pint --test tests/Feature/Ferias/Exportes/ExportacionesPageTest.php`

Commit: `git -c core.fsmonitor= commit -m "fix(tests): cada petición del caso intercalado lleva su contexto de panel de Filament 5.12" --only -- tests/Feature/Ferias/Exportes/ExportacionesPageTest.php`.
Sin atribución a IA.

## Final

Registrar cada uno con `$V final '<comando>'`, en este orden:

1. Suite completa, el verde del par del Paso 0 (**mismo comando**): rc 0.
   `~/bin/carga-segura ferias-tl13-suite -- bash .superpowers/minimax/tests-l13/pest-con-db.sh --colors=never --log-junit .superpowers/minimax/tests-l13/junit-suite.xml`
2. `python3 -I .superpowers/minimax/tests-l13/junit.py sin-fallos-nuevos .superpowers/minimax/tests-l13/junit-suite-base.xml .superpowers/minimax/tests-l13/junit-suite.xml 4`
   → rc 0: ningún test de la base desapareció, ninguno pasó a rojo ni a saltado, los de los dos archivos están
   todos verdes, y los agregados son exactamente 4 (3 de MFA + el candado), o sea `final = base + 4`.
3. `python3 -I .superpowers/minimax/tests-l13/junit.py exacto-clase .superpowers/minimax/tests-l13/junit-suite.xml MfaProtegeAccionesTest 10`
4. `python3 -I .superpowers/minimax/tests-l13/junit.py exacto-clase .superpowers/minimax/tests-l13/junit-suite.xml ExportacionesPageTest 16`
   (los dos archivos del plan corrieron dentro de la suite, con todos sus tests y todos verdes)

   **Si 1-4 no dan rc 0** —un «NUEVO ROJO», un «PASO A SALTADO» o un «DESAPARECIDO», sea de los dos archivos o
   ajeno—: detenerse y escribir `.superpowers/minimax/tests-l13/bloqueo.md` con la salida completa del paso 2 y el
   nombre exacto de cada test. No se toca ningún test ajeno, no se repite la suite «a ver si pasa» y no se sigue con
   los pasos de abajo.
5. `~/bin/carga-segura ferias-tl13-phpstan -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
   Es un control de **no-regresión de `app/` y `tools/`**, no cobertura de este cambio: `phpstan.neon:19-27` analiza
   solo esas dos carpetas y excluye `tests/**`. Lo que cambia (dos tests) lo cubren Pest, Pint y los hashes.
6. `/home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pint --test tests/Feature/MfaProtegeAccionesTest.php tests/Feature/Ferias/Exportes/ExportacionesPageTest.php`
7. Solo cambiaron los dos tests, y ya están commiteados:
   `git -c core.fsmonitor= diff --name-only 9fc2ed5..HEAD | sort | tr "\n" " " | grep -qx "tests/Feature/Ferias/Exportes/ExportacionesPageTest.php tests/Feature/MfaProtegeAccionesTest.php "`
8. Los dos archivos quedaron **byte a byte** como el parche validado (cubre los `it(...)`, lo de fuera y los `use`):
   `sha256sum -c .superpowers/minimax/tests-l13/archivos-esperados.sha256`
9. Escáneres estáticos, uno por archivo y contra la base (nunca sobre `.`). Sintaxis comprobada por el arquitecto
   (`--base <ref> <archivo>`); los cuatro salen **rc 0** sobre el parche validado (ver «Evidencia»):
   - `red-team-fuzzer --base 9fc2ed5 tests/Feature/MfaProtegeAccionesTest.php`
   - `red-team-fuzzer --base 9fc2ed5 tests/Feature/Ferias/Exportes/ExportacionesPageTest.php`
   - `~/bin/carga-segura ferias-tl13-upd-mfa -- universal-pattern-detector --with-semgrep --base 9fc2ed5 tests/Feature/MfaProtegeAccionesTest.php`
   - `~/bin/carga-segura ferias-tl13-upd-exp -- universal-pattern-detector --with-semgrep --base 9fc2ed5 tests/Feature/Ferias/Exportes/ExportacionesPageTest.php`

   Salida 1 = hallazgo alto: no se cambia nada para callarlo. Salida 2 u otra = fallo del escáner o del entorno
   (p. ej. semgrep no disponible): se repite **una** vez. En los dos casos, si no queda en 0: `bloqueo.md` con la
   salida completa.
10. Estado del working tree igual al inicial (solo `?? sistema_test`, ajeno):
    `git -c core.fsmonitor= status --short | diff .superpowers/minimax/tests-l13/status-inicial.txt -`
11. Limpieza (no se registra como verificación):
    `bash .superpowers/minimax/tests-l13/pest-con-db.sh --limpiar` — borra solo los contenedores cuyo ID está en
    `contenedores.txt` y llevan la etiqueta `tests-l13.dueno=pest-con-db`. **Nunca** `docker rm` por nombre ni tocar
    `ferias-api-graneros-app-*` ni `pest-l13-db` (ajenos).

## Fuera de alcance

- Push, PR, CI y merge; `composer.json`, `composer.lock`, versiones de paquetes y assets de `public/`.
- Cualquier cambio en `app/` (incluidos `VerificarMfa`, `TwoFactorAuthentication`, `Exportaciones`, `User`),
  `config/`, `routes/`, `bootstrap/`, proveedores y `phpunit.xml`: el segundo factor, el candado, el tope y la
  reutilización de filas quedan exactamente como están.
- **Riesgo aceptado: el test intercalado nombra una clase `@internal` de Filament** (`ValidatePanelOrigin`). No hay
  alternativa pública que conserve la intercalación (ver «Causa 2»). El acoplamiento queda reducido a su nombre como
  clave del contenedor y vigilado por el test-candado; si un bump de Filament lo rompe, se replanifica el arnés, no
  se toca `app/`.
- Producción con Filament 5.12: `ValidatePanelOrigin` endurece el origen de las peticiones Livewire del panel y los
  avisos viajan por `NotificationMailbox` en la caché (`filament.cache_store`); comportamiento del paquete, se anota
  como riesgo para el arquitecto y no se configura acá.
- El archivo `sistema_test` sin seguimiento en la raíz (ajeno), el contenedor `pest-l13-db` (ajeno) y el marcador
  de sesión ajeno en `.git/claude-session.lock`.
- Los worktrees desechables del arquitecto: `~/ai-worktrees/_tmp-ferias-tl13-val` (ya borrado) y
  `~/ai-worktrees/_tmp-ferias-tl13-val2` (el de esta versión; **sigue en disco**, con el parche sin commitear y un
  enlace simbólico `.superpowers/minimax/tests-l13` que apunta a la carpeta real del plan: lo retira el arquitecto,
  quitando primero ese enlace). El constructor no los necesita ni los toca. `validar-v2.sh` es del arquitecto.
- Los contenedores `ferias-l13-db` (`c62e89def4ab…`) y `ferias-l13-redis` (`69ca85b34ecb…`) los creó el arquitecto
  con `pest-con-db.sh` y están anotados en `contenedores.txt`: el script los reutiliza y `--limpiar` los borra.
- Los 18 tests saltados del CI: siguen saltados (ninguno puede pasar a saltado ni dejar de estarlo por este cambio).
- `plan.v1-antes-de-critica.md`, `arreglo-validado.v1.diff` y la carpeta `v1/`: respaldos de la versión 1, no se usan.

## Respuesta a la crítica

Crítica: `critica-plan.md` (claude-fable-5-2, 2026-11-29 20:02), 12 objeciones. Todas válidas; ninguna rebatida.

1. **Tipo de commit prohibido — aceptada.** Leído el `CLAUDE.md` del repo, §5 (líneas 62-67): tipos `feat`, `fix`,
   `chore`, `security`, `docs`. Los dos commits pasan a `fix(tests): …`, escritos completos en cada tarea, y la
   regla «nunca `test:`» queda en «Reglas».
2. **`git diff HEAD` pasa en vacío tras el commit — aceptada.** Las dos verificaciones por diff (la 7 de cada tarea)
   usan `git diff 9fc2ed5 -- <archivo>`: comparan el working tree con el sha de la base, antes y después del commit.
   Las dos corridas por el arquitecto sobre el parche validado sin commitear: rc 0. Después del commit comparan lo
   mismo (working tree contra `9fc2ed5`); ese caso no se corrió, porque el arquitecto no commitea.
3. **Nada vigilaba el código fuera de los `it(...)` — aceptada, con un mecanismo más fuerte que el propuesto.**
   `cuerpos-it.php` tiene ahora el modo `--fuera`: un hash por cada sentencia de nivel superior que no es el cuerpo
   de un `it(...)` (`use`, `uses`, `beforeEach`, funciones con su docblock, comentarios, final del archivo). Lo que
   no cambia se compara con la base (`fuera-intactos-*.txt`, verificación 5 de cada tarea) y lo que el plan cambia
   a propósito con el esperado (`fuera-esperados-*.txt`, verificación 6). Además el Final (paso 8) compara el
   sha256 de los dos archivos enteros con el del parche validado. Eso reemplaza al `diff` contra
   `arreglo-validado.diff` que proponía la crítica (dependía del orden de archivos y de las líneas `index`); el
   grep de la Tarea 1 mira ahora `^[-+]`, no solo `^\+`.
4. **El test «sí corre» pasaba con el código mal — aceptada.** Leído `reenviar()` en
   `app/Livewire/VerificarMfa.php:176-192` y `redirectAfterVerification()` en 342-353: con el factor superado hace
   `$this->redirect($usuario?->homePath() ?? '/admin')`. El test exige ahora
   `->toBe($usuario->homePath())` (redirect exacto; el del login, líneas 178-183, ya no lo cumple), lleva
   `Notification::fake()` y comprueba `assertSentToTimes($usuario, MfaCodeNotification::class, 1)` (solo el del
   montaje: la guarda de la línea 188 no deja mandar otro). Revalidado; `cuerpos-esperados-Mfa.txt`,
   `arreglo-validado.diff` y su sha256 regenerados.
5. **`sin-fallos-nuevos` no veía tests desaparecidos ni saltados — aceptada, resuelta en la herramienta.** `junit.py
   sin-fallos-nuevos <base> <final> <N>` falla ahora también con DESAPARECIDO, PASO A SALTADO (incluye tests nuevos
   que nacen saltados) y si los agregados no son exactamente N de las dos clases del plan (`final = base + 4`). Se
   agregó `junit.py exacto-clase` y el Final exige 10 tests de `MfaProtegeAccionesTest` y 16 de
   `ExportacionesPageTest`, todos verdes, dentro de la suite (pasos 3 y 4). No hizo falta el `vacio.txt`. Probado
   con los XML de dos archivos que hay (`linea-base.junit.xml` contra `validacion.junit.xml` y al revés): marca los
   AGREGADOS de más, los DESAPARECIDOS y los propios no verdes, con rc 1. El caso PASO A SALTADO se probó con un XML
   sintético de 4 tests (uno que pasa a saltado y uno que desaparece: rc 1 con las dos marcas; el mismo XML contra
   sí mismo: rc 0), no con una suite real.
6. **El diagnóstico de `memo.route` era falso — aceptada.** Leído `InitialRender.php:22-29, 31-35, 54-70`: el montaje
   de prueba registra y usa una ruta real, así que el snapshot trae
   `memo.route = ['uri' => 'livewire-unit-test-endpoint/<azar>', 'domain' => null]` y un `memo.origin` legítimo, no
   `null`. La «Causa 1» está reescrita. Consecuencia aplicada: **se quitó la línea que sobrescribía `memo.origin`**
   (sobraba) y los comentarios del test dicen lo que pasa de verdad; revalidado sin esa línea, lo que además prueba
   en ejecución que el origen del snapshot es el de la petición. El valor de `memo.route` no se volcó en ejecución:
   sale de la lectura del código y así está dicho.
7. **Clase `@internal` — aceptada.** Se buscó alternativa pública (reiniciar el estado con la API de pruebas,
   separar las dos peticiones, `forgetScopedInstances()`): ninguna conserva la intercalación; el detalle y el porqué
   están en «Causa 2». Se hizo lo que sí se podía: el test ya **no instancia ni llama** a la clase (se fue el
   `new ValidatePanelOrigin`; ahora es `forgetInstance` + `instance` del contenedor, API pública de Laravel), el
   montaje de la segunda petición sale de la primera, hay un **test-candado** nuevo con un mensaje que dice qué
   revisar si la clase cambia, el comentario del intercalado lo señala y el riesgo queda en «Fuera de alcance».
   Revalidado: 16/16.
8. **Pares rojo/verde con comandos distintos — aceptada.** Leído `comprobar-entrega.sh:100-129`: empareja por
   (tarea, comando), mira solo los bloques sin `--rojo` y exige el último en 0. Aun así, cada par usa ahora **el
   mismo comando**: `ferias-tl13-t1`/`junit-tarea1.xml`, `ferias-tl13-t2`/`junit-tarea2.xml` y
   `ferias-tl13-suite`/`junit-suite.xml`; la línea base de la suite se registra con `final --rojo`, igual que su
   verde. El XML del rojo se guarda en una copia con un comando idempotente antes de que el verde lo pise.
9. **Faltaba qué hacer ante un rojo nuevo ajeno en el Final — aceptada, más estricta que lo propuesto.** Ante
   cualquier NUEVO ROJO, PASO A SALTADO o DESAPARECIDO en el Final: detenerse y escribir `bloqueo.md` con la salida;
   sin reintentos ni tocar el test ajeno (pasos 1-4 del Final y «Reglas»). También la base: si la suite de la base
   tiene un rojo que no es de los 4, `bloqueo.md` (antes «se anotaba y se seguía»).
10. **Faltaba la verificación previa del §1 — aceptada.** Nuevo «Paso previo» en la Tarea 1: `sesion estado .`,
    `git status`, `git branch --show-current`, `git worktree list`, y exige rama y HEAD `9fc2ed5`; si no cuadra,
    `bloqueo.md`. Deja dicho que `sesion` no está en el `PATH` y que el marcador que hay es ajeno y viejo.
11. **PHPStan no cubre lo que cambia — aceptada.** El paso 5 del Final lo dice: control de no-regresión de `app/` y
    `tools/` (`phpstan.neon:19-27` excluye `tests/**`), no cobertura de los tests.
12. **Sintaxis de los escáneres sin verificar — aceptada.** Comprobada con `--help` (`[--base BASE] [ruta]`, `ruta`
    admite archivo) y corridos los cuatro sobre el parche validado: `red-team-fuzzer` rc 0 en los dos archivos
    (0 ALTO, 0 MEDIO); `universal-pattern-detector --with-semgrep` rc 0 en los dos (0 ALTO, 0 MEDIO; 3 y 1 BAJO,
    que no cambian la salida). Se corrieron sobre el parche y no «sobre el HEAD actual» como pedía la crítica: sin
    cambios el diff contra la base es vacío y no prueba nada. El plan dice qué hacer con salida 1 y con
    salida 2 (paso 9 del Final).

De paso: la cita de `SubsequentRender.php` es la línea 40, no la 41 (corregida), y el encabezado de `cuerpos-it.php`
nombraba un sha viejo (corregido a `9fc2ed5`).

> Crítica del plan (29-nov): claude (claude-fable-5-2) con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

PLAN_LISTO
