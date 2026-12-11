# ESTADO i141-fix-stepup-mfa-r2 (8-dic): BASE COMPUESTA, construida (sin push ni PR)

## Base compuesta (las tres dependencias NO están fusionadas en `develop`)

Rama: `fix/import-stepup-mfa` · worktree `~/ai-worktrees/hefesto-141-stepup` · entidad Hefesto (`Hefesto-spa/hefesto-scaffold`).

Orden aplicado (merge `--no-ff`, sin reescribir ningún commit ajeno):

1. `8b0321ca` = `origin/develop` (base declarada por el plan).
2. `697814a5` = merge de `fix/rls-falla-cerrado-fk-tenant` (RLS r5, dev-da) → `244f6788`
   (commits: `86f6a587` test → `244f6788` fix).
3. `9c4e63da` = merge de `fix/import-credenciales` (credenciales-r2) → `2758c72a`
   (commits: `bf488bb5` → `6edfc2e1` → `147e1e4f` → `1a811ee2` → `152621c4` → `2758c72a`).
4. `709a39d6` = merge de `fix/import-emisores-datos` (emisores-datos) → `af9b1f7f`
   (commits: `556f45ca`/`c641b673` son las copias del RLS r5; `b7d783a3`…`6c4f763f` las de
   credenciales-r2; `c1d272ed` → `f52e5e11` → `af9b1f7f` las propias de emisores-datos).

El árbol compuesto quedó **byte a byte idéntico** al de `af9b1f7f` (`git diff af9b1f7f` vacío):
las tres ramas son compatibles y las copias que el carril emisores hizo del RLS y de credenciales
son idénticas a las originales.

### Conflictos resueltos (3, todos «ours = RLS+credenciales» vs «theirs = emisores-datos»)

- `generador/Importador/Emisor/ModeloEloquentEmitter.php` → **theirs**: agrega `ocultos()` (todo
  campo cifrado, no solo los hash) y `destinosDeTenant()`/`PivoteDeTenant`; es superconjunto del
  cálculo en línea de credenciales-r2.
- `tests/Generador/Importador/Emisores/CredencialesModeloTest.php` (add/add) → **theirs**: espera la
  lista `hidden` más estricta (`tutor_rut`, `tutor_telefono` incluidos).
- `tests/Generador/fixtures/modulos/veterinaria/manifest.json` → **theirs**: hashes del árbol compuesto.

## Commits del slug (2, como pide el plan)

- `93f18e45` — Tarea 1 (test del step-up completado: `toBeNull()`, estado persistido y `guardado`).
- `f425e822` — Tarea 2 (normalización del gate `step-up-mfa` + dorados + manifiesto).

## Verificaciones (todas en `verificacion.txt`, sólo anexar)

- Tarea 1: 3 verdes con `1`, exit 0 (suite del archivo, `pint --test`, alcance del commit).
- Tarea 2, rojo: el bloque `--rojo` del filtro «se completa con true o con una Response» sale
  **exit 1** con «Tests: 2 failed, 1 warning» — fallan **exactamente** los dos casos `Response::allow()`
  y `Response::allow() con mensaje»; el caso `true` pasa.
- Tarea 2, verdes: 1–8 y 12–14 con exit 0 (suite del archivo; suite de emisores + `module verify` +
  `ImportadorUniversalTest` = 755 tests, 0 fallos; PHPStan nivel 8; `pint --test`; alcance del
  commit; sin `Gate::allows`; manifiesto «1 1»; `diff -r` de la regeneración; y los tres filtros
  **sin** el grep del plan: «15 warnings (46 assertions)», «3 warnings (9 assertions)»,
  «1 warning (3 assertions)», 0 fallos). 9–11 con exit 1: son los `grep` del plan que piden
  «N passed» (ver la nota de entorno más abajo).
- `final`: 3, 4, 5, 6, 7, 8, 9, 10, 11 y 12 con exit 0 (los dos escáneres sobre la base compuesta y
  sobre la base del plan: 0 ALTO / 0 MEDIO; `module verify veterinaria` = `ok: true`; `pint --test`
  del fixture = estable; los mismos dos checks del plan **sobre la base del plan** `709a39d6`:
  2 commits y exactamente los 5 archivos). 1 y 2 con exit 1: cuentan commits sobre
  `git merge-base HEAD origin/develop`, que en una base compuesta son 23 y no 2 (ver «Rebase futuro»).
- Tarea 0: se registró un verde con la sonda **corregida** (la ruta de `esCredencial` es
  `generador/Importador/Emisor/ReglasUi.php`, no `Datos/Esquema.php`); exit 0.

## Revisión del arquitecto (`ARQUITECTO_CADENA=minimax … revisar`)

Salida **2 (CAMBIOS)**, dos rondas, y en las dos el veredicto es de **compuertas mecánicas**: el
modelo no llegó a revisar. Quedan 6 hallazgos, todos de entorno o de base, ninguno de código:

1-4. Los tres `grep` del plan que piden «Tests: N passed» (el 4º es el mismo filtro antes del
arreglo). En este worktree sin `.env` el resumen de Pest es «N warnings»; los mismísimos filtros
**sin** el grep salen 0 y con 0 fallos. El plan prohíbe crear `.env`, y el plan también reconoce
esos avisos como del entorno.
5-6. Los dos checks de `final` que cuentan commits contra `origin/develop`: con la base compuesta
no pueden dar 2 hasta que las tres dependencias entren en `develop` (rebase).

La ronda 2 ya no reporta «Tarea 0 sin verificación en verde» (se resolvió con la sonda corregida).


## Tarea 0 (compuerta de dependencias)

- El comando **literal** del plan sale **1** (`BLOQUEO: falta credenciales-r2, emisores-datos o el RLS
  de dev-da en HEAD`). Causa: su segunda sonda apunta a
  `generador/Importador/Emisor/Datos/Esquema.php`, donde **`esCredencial` no existe**; la función es
  `ReglasUi::esCredencial()`, en `generador/Importador/Emisor/ReglasUi.php:73` (credenciales-r2,
  plan línea 1352). Las otras tres sondas pasan (`"health", "credential"]` en el esquema del IR,
  `final class PivoteDeTenant` en `generador/Importador/Emisor/AlcanceDeTenantEmitter.php:240`,
  `hefesto_tenant_actual` en `generador/Importador/Emisor/MigracionPortableEmitter.php:23`
  (`FUNCION_DE_TENANT`)). **Las tres dependencias están presentes**: no es un bloqueo real, es una
  ruta equivocada en la sonda. No se editó el plan; queda anotado para el arquitecto (re-sellar la sonda).
- Los seis bloques «Antes» (1.1, 2.1–2.5) aparecen **literal una sola vez** en el HEAD compuesto.

## Desviación forzosa del plan (semántica idéntica): el FQCN de la `Response`

El plan (Edición 2.5) pide `instanceof \Illuminate\Auth\Access\Response` (FQCN) «para no tocar el
bloque de `use` del recurso». Eso **no es estable en este repo**: el hook `pre-commit`
(`.githooks/pre-commit`) corre Pint sobre **todo** `.php` staged, fixtures incluidos, y el fixer
`fully_qualified_strict_types` acorta ese FQCN y agrega el import. Con el texto literal del plan:

- el fixture `modulos/veterinaria/.../PacienteResource.php` quedaba con `Response` + import y su
  sha256 no coincidía con el manifiesto → `module verify veterinaria` salía **1**
  («el sha256 no coincide con el manifiesto») y el `diff -r` de la regeneración daba distinto de 0.

Comprobado con tres variantes sobre el archivo emitido (`vendor/bin/pint --test`): FQCN sin import →
**cambia**; import + FQCN → **cambia** (`fully_qualified_strict_types`); import + nombre corto →
**pasa**. Por eso el emisor emite ahora `instanceof Response` y agrega
`Illuminate\Auth\Access\Response` al bloque de `use` (solo cuando hay máquina de estados), que es la
única forma cuyo byte a byte sobrevive al hook. Comportamiento idéntico: `true` exacto o
`Response` con `allowed() === true`; todo lo demás deniega.

## Nota de entorno: los `grep` de «N passed» no pueden dar verde aquí

Este worktree no tiene `.env` (el plan prohíbe crearlo), y phpdotenv avisa
(`file_get_contents(<worktree>/.env)`) → Pest marca cada test como **warning**, no como passed: el
resumen sale «Tests: 15 warnings (46 assertions)», no «15 passed». Los tres greps literales del plan
(`Tests: +15 passed`, `+3 passed`, `+1 passed`) salen **1**; los mismos filtros **sin** el grep salen
**0** y con 0 fallos (queda registrado en `verificacion.txt` como bloque propio). En CI, con `.env`,
el resumen es «passed» y los greps del plan dan verde.

## Rebase futuro (pendiente)

Cuando RLS r5, credenciales-r2 y emisores-datos entren en `develop`, esta rama hay que **REBASAR**
sobre `develop` (los tres merges de la base compuesta se vuelven redundantes) y **repetir la
verificación final**. Hasta entonces los verdes de `final` que cuentan commits sobre
`git merge-base HEAD origin/develop` no pueden dar 2 (cuentan la base compuesta: 23 commits).

Ojo: el carril emisores-datos **siguió avanzando** después de que se sellara este plan. Su rama
`fix/import-emisores-datos` está hoy en `1c9ad3a5` y tiene **3 commits que NO están en esta base**
(`791c57eb`, `49cd2e17`, `1c9ad3a5`): la guarda del pivote pasa a tener columna de tenant propia,
un `PivoteDeTenantBuilder` que cierra la actualización en masa y FK compuestas con RLS del tenant.
No se fusionaron acá a propósito: esos commits cambian lo que emite `AlcanceDeTenantEmitter` y sus
dorados aún no están regenerados en su carril, así que meterlos ahora rompería
`module verify veterinaria` y la suite de emisores de este slug. Van de la mano con el rebase.

## Guarda del pivote (cita, para el arquitecto)

- `generador/Importador/Emisor/AlcanceDeTenantEmitter.php:240` — `final class PivoteDeTenant extends Pivot`.
  En esta base (af9b1f7f) la guarda son **eventos de modelo**: `creating` (siempre) y `updating`
  (solo si cambió un extremo). El propio docblock avisa: «Solo cubre lo que pasa por Eloquent: un
  insert directo con el query builder no dispara el hook». De ahí el hallazgo: la guarda tiene que
  cubrir **crear y modificar** y no depender sólo de los eventos de modelo — de eso tratan los 3
  commits nuevos del carril emisores (arriba).
- `generador/Importador/Emisor/MigracionPortableEmitter.php:23` — `private const FUNCION_DE_TENANT`
  (la función `hefesto_tenant_actual()`: `RAISE EXCEPTION … USING ERRCODE = '42501'` si
  `app.tenant_id` no está fijado; falla cerrada).

