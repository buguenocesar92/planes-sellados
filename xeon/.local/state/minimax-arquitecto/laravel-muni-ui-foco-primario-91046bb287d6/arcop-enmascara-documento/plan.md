# Plan: el panel ARCOP no muestra el documento completo del titular (0.23.2, Seguridad)

Repo: `laravel-muni-ui`, worktree `/home/cesar/ai-worktrees/laravel-muni-ui-foco-primario`, rama
`bugfix/claude-foco-boton-primario-20261130` (la misma de la 0.23.2). Zona sensible: identidad y datos personales
(Ley 21.719). Sin push, PR, merge ni etiqueta.

**Base fija: `f9a15c785bad69df8f7c23b40de8d4d12a96e881`** («docs(changelog): 0.23.2 también corrige el ítem enfocado
de la barra lateral»). El carril `foco-barra-lateral` ya terminó en ese commit. Si al empezar HEAD no es ese commit,
no se construye (Tarea 1, paso 0).

**Cómo se leen los bloques de comandos.** Cada bloque empieza definiendo `S` y `D` porque puede correr en un shell
nuevo. Dentro de las comillas simples de `verificar.sh` **no** se usan `$S` ni `$D`: `verificar.sh` corre el comando
con `bash -c` en un proceso hijo y esas variables no se exportan. Ahí las rutas van literales.

**Salida por bloqueo.** Toda salida por `bloqueo.md`, en cualquier paso, termina con
`/home/cesar/Dev/scripts/sesion soltar .` si este carril tomó el marcador (paso 0b).

## Diagnóstico

Rutas y líneas sobre la base `f9a15c7` (leídas con `git show f9a15c7:<ruta>`), shared `v1.27.0`
(`/home/cesar/ai-worktrees/laravel-muni-shared-arcop` = `12d193b`, igual que `main`), Filament `v5.12.2`,
Livewire `v4.4.10` en el `vendor/` del worktree.

### La causa

- `src/Filament/Privacidad/SolicitudResource.php:406-408`: la columna «Titular» del listado es
  `TextColumn::make('titular')->getStateUsing(fn (Solicitud $record): string => self::etiquetaTitular($record))`.
- `SolicitudResource.php:1152-1155`: `etiquetaTitular()` devuelve `EtiquetaDeTitular::deLaSolicitud($solicitud)`.
- shared `src/Privacidad/Ciclo/EtiquetaDeTitular.php:43`:
  `$titular->titularNombre().' ('.$titular->titularDocumento().')'` → el documento **entero**.
- **Vector.** El alta verifica la identidad pidiendo la cédula en el mesón (`CreateSolicitud.php`, `VerificadorIdentidad`
  con el campo `credencial`). Quien tenga `view_any_solicitud` lee el RUN en el listado y lo tipea en «credencial» sin
  tener la cédula delante: la verificación presencial deja de verificar. Además expone el RUN a quien puede ver pero no
  recibir (`view_any_solicitud` sin `create_solicitud`). Medido en vivo por dev-68 en inventario-graneros
  (`~/Dev/reports/muni/inventario-graneros-sidebar-movil-20261130.md`, «Re-verificación ARCOP tras #8»: la celda dice
  «Titular Sintetico Deprueba (12.345.678-5)»).

### Todas las vías de salida del documento en este paquete

| # | Vía | Dónde | ¿Sale el documento? |
|---|---|---|---|
| 1 | Columna «Titular» del listado (texto de la celda, HTML de la respuesta Livewire) | `SolicitudResource.php:406-408` → `:1152` → shared `EtiquetaDeTitular.php:43` | **Sí, completo.** Rojo demostrado |
| 2 | Etiqueta del titular **elegido** en el alta | `SolicitudResource.php:201-203` (`getOptionLabelUsing` → `etiquetaDeTitular()`, `:357-360`) → shared `EtiquetaDeTitular.php:53` | **Sí, completo.** Filament la pinta en el HTML del selector (`vendor/filament/forms/src/Components/Select.php:2149`, `initialOptionLabel: Js::from(...resolveOptionLabel...)`) en cada render con `titular_id` puesto (p. ej. tras un error de validación), y la devuelve `refreshSelectedOptionLabel()` (`:1811`). El selector visible usa la etiqueta del buscador del adoptante, por eso dev-68 vio la enmascarada: la del panel viaja en la respuesta igual. Rojo demostrado |
| 3 | Opciones del buscador del alta | `SolicitudResource.php:343-345` → `BuscaTitulares::buscar()` del adoptante | **Lo decide el adoptante.** inventario ya enmascara (`origin/develop` `1038e26`, `BuscadorDePersonas::documentoEnmascarado()`); otros no (ver «Fuera de alcance») |
| 4 | Búsqueda global | `SolicitudResource` sin `$recordTitleAttribute` → `getGloballySearchableAttributes()` = `[]` (`vendor/filament/filament/src/Resources/Resource/Concerns/HasGlobalSearch.php:36-50`) | No. Se agrega una guarda |
| 5 | Vista o detalle | `getPages()` (`:1157-1163`): solo `index` y `create`. dev-68: `/2` y `/2/edit` → 404 | No existe |
| 6 | Exportación CSV/Excel de la tabla | `table()` (`:368-450`): sin `ExportAction`, `ExportBulkAction`, `toolbarActions` ni `bulkActions` | No existe |
| 7 | Tooltip, `title`, `description` de la columna | La columna solo tiene `label`, `getStateUsing`, `badge`, `color` | No |
| 8 | Modales «Tomar», «Resolver», «Suprimir» | `modalDescription` usa `advertenciaSeparacionDeFunciones()` y `PreviaDeSupresion::antesDeSuprimir()` | No. Verificado con `grep -rn 'titularDocumento\|$documento' src` en shared: el documento solo se lee en `ExportacionDeDatos:88`, `Supresiones:253,447`, `AplicarRetencion:187,374` y `EtiquetaDeTitular:43,53`; ninguno arma un mensaje |
| 9 | Avisos del alta (`CreateSolicitud::rechazar()`) | Títulos fijos + mensaje de la excepción del módulo. Revisados los `throw new` de `Solicitudes.php` (`:76,164,239,267,281,292`), `Supresiones.php` (`:200,211,217,236`) y `Rectificaciones.php` (`:42-101`): ninguno interpola el documento | No, salvo `Solicitudes.php:76-78`, que interpola `$verificacion->evidencia['motivo']`: ese texto lo escribe el `VerificadorIdentidad` **del adoptante** (ver «Fuera de alcance») |
| 10 | Bitácora y `activity_log` | dev-68 buscó el RUN en cinco formas y sus hashes: ausente | No |
| 11 | «Descargar el expediente» | `expediente()` (`:924-947`) → `ExportacionDeDatos::paraSolicitud()` (shared `:88`, `'documento' => titularDocumento()`) | **Sí, a propósito**: es la entrega de los datos al titular (acceso y portabilidad), detrás de `resolver_solicitud_arcop`. No se toca |
| 12 | Modal «Rectificar» | `modalDeRectificacion()` (`:988-1003`) precarga `valores.{campo}` con `valorActual()` (`:1052-1065`) para cada campo de `camposRectificables()` del adoptante | **Solo si el adoptante declara rectificable su columna de documento** (el comentario de `:980-984` dice que el RUT no lo es). Detrás de `canResolver()` y de una solicitud de rectificación abierta, y necesario para rectificar. Fuera de alcance |

### `titularDocumento()` tiene que seguir completo (confirmado con `grep` en shared)

- `src/Privacidad/ExportacionDeDatos.php:88` — el expediente que se entrega al titular.
- `src/Privacidad/Supresiones.php:253` — el documento que viaja a `PropagaSupresion` (maestro de personas).
- `src/Privacidad/AplicarRetencion.php:187` — idem en la retención.
- `Supresiones.php:447` y `AplicarRetencion.php:374` — `clave()` en memoria para titulares que no son `Model`.

Por eso la máscara va **en la capa de presentación**, nunca en el contrato.

### Otros consumidores de `EtiquetaDeTitular` (no hay `::para`: los métodos son `de()` y `deLaSolicitud()`)

- muni-ui: solo `SolicitudResource.php:359` (`de`) y `:1154` (`deLaSolicitud`). `:1143` usa `estaAnonimizada` (sin
  documento). En `tests/`, `demo/` y `workbench/` la única aserción sobre la etiqueta del panel es
  `PanelArcopTest.php:143` (`git grep` sobre la base); `:156` usa el `BuscadorDeVecinos` del fixture, que no pasa por
  el recurso.
- shared: solo sus tests (`tests/Privacidad/Ciclo/EtiquetaDeTitularTest.php:47,67`, `BuscaTitularesTest.php:24`).
- `~/Dev/muni/laravel-arcop-panel` (panel Blade, último commit `b243154` 2026-10-24): **misma fuga**.
  `resources/views/solicitudes/index.blade.php:80` y `show.blade.php:13` (`deLaSolicitud`), y
  `src/Http/Controllers/RecepcionController.php:116` (`de`).
- `~/Dev/muni/atencionvecino/app/Privacidad/BuscadorDeVecinos.php:59`: arma las opciones del buscador con
  `EtiquetaDeTitular::de($vecino)` → documento completo en el selector.
- Buscadores con el documento completo en el checkout local: `discapacidad-graneros/app/Privacidad/BuscadorDePersonas.php:51`,
  `seguridad-graneros/.../BuscadorDePersonas.php:64`, y `nro_documento` entero en `scaffold-laravel-filament-pwa`,
  `ferias-api-graneros` y `dispositivos-graneros` (`BuscadorDePersonas.php:60`).

### Decisión: muni-ui ahora, shared aparte

La corrección de raíz es de shared (`EtiquetaDeTitular` arma el texto para pantalla con el documento entero y la usan
tres superficies: este panel, `laravel-arcop-panel` y el buscador de atencionvecino). Pero el tag de shared lo pone
César y la 0.23.2 no debe esperarlo. Este plan enmascara **en muni-ui mismo**, sin depender de ninguna versión nueva
de shared ni agregar API de shared: shared es `require-dev` de este paquete (`composer.json:13`, `^1.27`) y el código
nuevo solo usa lo que ya usaba (`EtiquetaDeTitular::deLaSolicitud`, `TitularDeDatos`). El plan de shared queda
propuesto en «Fuera de alcance».

**Cambio visible para el adoptante.** `etiquetaDeTitular()` y `etiquetaTitular()` son `public static` y su docblock
prometía el documento «TAL COMO» venía. Al subir a 0.23.2 devuelven el enmascarado. Lo avisa el CHANGELOG en «Qué
hacer al subir» (Tarea 2), con `DocumentoEnmascarado::de()` para enmascarar el buscador propio.

### Formato de la máscara (el de inventario, `origin/develop` `1038e26`, `BuscadorDePersonas.php:70-96`)

Inventario decide «es RUN» por `tipo_documento`; muni-ui solo ve el texto de `titularDocumento()`, así que lo decide
por la forma: un RUN se reconoce **solo con su guion** (`/^(\d{1,2}(?:\.?\d{3}){2})-([\dkK])$/`, tras `trim`). Sin
guion no se sabe si el último carácter es el verificador y se trata como cualquier documento.

| Entrada | Salida |
|---|---|
| `12.345.678-5`, `12345678-5`, `  12.345.678-5 ` | `•••678-5` |
| `9.876.543-k` | `•••543-K` |
| `123456785` (sin guion), `P1234567`, `Padrón 54321`, `AB12` | `•••785`, `•••567`, `•••321`, `•••B12` |
| `X1`, `123` (≤ 3 caracteres) | `•••` |
| `''`, `'   '`, `null` | `sin documento` |

Anonimizado (`titular_id` nulo) y huérfano siguen saliendo como «Caso anonimizado» y «Titular no disponible»: esos
textos los sigue dando shared (`EtiquetaDeTitular::deLaSolicitud`), que no lleva documento en esas ramas.

### Rojo, verde y suite demostrados por el arquitecto (2026-11-30)

Primera pasada sobre `cc58f37` (`~/ai-worktrees/_tmp-arcop-mascara`) y segunda, tras la crítica, sobre la base
`f9a15c7` (`~/ai-worktrees/_tmp-arcop-mascara2`): `git worktree add --detach`, con `vendor/`, `node_modules/` y
`.venv-a11y/` copiados con `cp -a`. Los dos ya están quitados.

- **Rojo** (archivos de aceptación, sin el arreglo, sobre `f9a15c7`):
  `vendor/bin/pest tests/DocumentoDelTitularEnmascaradoTest.php --fail-on-skipped` → `Tests: 19 failed, 2 passed (15
  assertions)`. Fallan los 14 casos de la máscara (`DocumentoEnmascarado` no existe), las dos etiquetas
  (`'Rocío Paredes — 12.345.678-5'`), «sin documento» (`'Rocío Paredes ()'`) y las dos pruebas de lo que recibe el
  navegador (`not to contain '12.345.678'` en el listado y en el alta). Pasan la de anonimizado/huérfano y la de
  búsqueda global (son guardas).
- **Verde** con el arreglo de las Tareas 1 y 2 tal cual están escritas abajo:
  `vendor/bin/pest tests/DocumentoDelTitularEnmascaradoTest.php tests/PanelArcopTest.php
  tests/ArchivosDePruebaIndependientesTest.php --fail-on-skipped` → `Tests: 52 passed (156 assertions)`.
  `phpstan analyse --memory-limit=2G` → `[OK] No errors`. `pint --test` sobre los cinco PHP → `passed`.
  `red-team-fuzzer --base HEAD .` → 0 (`0 ALTO, 0 MEDIO`); `universal-pattern-detector --base HEAD --with-semgrep .` → 0.
- **Suite completa** con el arreglo y el CHANGELOG, sobre `f9a15c7`, con el mismo comando de la verificación final
  (`--exclude-filter="en Chromium y Firefox: salto" --fail-on-skipped --display-skipped --colors=never`, bajo
  `carga-segura`): `Tests: 1631 passed (7811 assertions)`, `Duration: 1129.02s` (~19 min), salida 0. Ningún
  fallo ni *skipped*: no hay otro consumidor de la etiqueta que se rompa.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una función pura de presentación (texto → texto enmascarado)
  usada en dos puntos del mismo recurso. No hay variantes de comportamiento que intercambiar ni tres casos que
  justifiquen un Strategy o un Decorator del contrato `TitularDeDatos`; un arreglo de causa no es un patrón.

## Tarea 1: el documento del titular sale enmascarado del panel ARCOP (TDD)

### Archivos

- Nuevo `tests/DocumentoDelTitularEnmascaradoTest.php` — copia exacta de
  `.superpowers/minimax/arcop-enmascara-documento/aceptacion/DocumentoDelTitularEnmascaradoTest.php`.
- Nuevo `tests/Fixtures/VecinoConRun.php` — copia exacta de `aceptacion/VecinoConRun.php`.
- Nuevo `src/Filament/Privacidad/DocumentoEnmascarado.php` — copia exacta de `aceptacion/DocumentoEnmascarado.php`.
- Modificar `src/Filament/Privacidad/SolicitudResource.php`: solo `etiquetaDeTitular()` (con su docblock) y
  `etiquetaTitular()`.
- Modificar `tests/PanelArcopTest.php:143`: la expectativa de la etiqueta pasa a la enmascarada.

**Los tres archivos copiados no se editan.** sha256 (forma estable de Pint, comprobada con `pint --test`):

```
914a2705017b470614d64e74ce8082a92c6f0cb4e393a6b8da61cfe9611b72c3  tests/DocumentoDelTitularEnmascaradoTest.php
398c18b6292a2045689cb2e65e06ce00020abffd6cdebbdb83948f2f4c36fa2f  tests/Fixtures/VecinoConRun.php
c27566ea107aca3cf0c7cf0890be94e83ce55cf031ce6f0552cf3ead2e04f9d0  src/Filament/Privacidad/DocumentoEnmascarado.php
```

Si un test de aceptación resulta imposible de cumplir, se escribe `bloqueo.md` con la salida literal y se
re-planifica; no se ajusta el test.

### El test (escrito primero)

Es `aceptacion/DocumentoDelTitularEnmascaradoTest.php`, completo. Qué prueba, por vía (los rótulos del test usan la
numeración de la tabla del diagnóstico):

- La máscara: un `dataset` de 14 casos con la tabla del diagnóstico (`DocumentoEnmascarado::de()`).
- **Vía 1, listado.** `SolicitudResource::etiquetaTitular()` = `'Rocío Paredes (•••678-5)'`. `livewire(ListSolicitudes)`:
  ni `html()` ni `json_encode(getData())` contienen `12.345.678`, `12345678`, `345.678` ni `345678`, y el HTML contiene
  `Rocío Paredes (•••678-5)`. Titular sin documento → `'Rocío Paredes (sin documento)'`. Anonimizado y huérfano no
  cambian y el listado no truena.
- **Vía 2, alta.** `etiquetaDeTitular()` = `'Rocío Paredes — •••678-5'` (y `null` → `null`). `livewire(CreateSolicitud)`
  con un buscador de prueba y `fillForm(['titular_id' => …])`: ni el HTML ni el estado contienen el cuerpo del RUN, y
  el HTML contiene `678-5` (el `•` viaja escapado como `•` por `Js::from()`).
- **Vía 4, búsqueda global.** `SolicitudResource::getGloballySearchableAttributes()` = `[]`.

El fixture `VecinoConRun` extiende `Vecino` (misma tabla, el RUN en la columna `padron`, nullable y sin unique) y
devuelve el RUN tal cual en `titularDocumento()`: no hacen falta migraciones nuevas. Los helpers del test tienen
nombres propios (`titularConRun`, `solicitudDeTitularConRun`, `buscadorDeTitularesConRun`, `loQueRecibeElNavegador`):
ninguno pisa ni llama funciones de `PanelArcopTest.php` (`ArchivosDePruebaIndependientesTest`).

### Paso 0a: precondiciones (solo mirar, sin tomar nada)

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
D=.superpowers/minimax/arcop-enmascara-documento
test -x /home/cesar/Dev/scripts/sesion || { echo "ABORTA: sesion no es ejecutable"; exit 1; }
/home/cesar/Dev/scripts/sesion estado .
bash $S/verificar.sh arcop-enmascara-documento 1 'test "$(git -c core.fsmonitor= rev-parse HEAD)" = f9a15c785bad69df8f7c23b40de8d4d12a96e881'
bash $S/verificar.sh arcop-enmascara-documento 1 'test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all)"'
bash $S/verificar.sh arcop-enmascara-documento 1 'test "$(git -c core.fsmonitor= branch --show-current)" = bugfix/claude-foco-boton-primario-20261130'
bash $S/verificar.sh arcop-enmascara-documento 1 'test "$(composer show filament/filament --format=json | jq -r ".versions[0]")" = v5.12.2 && test "$(composer show muni-graneros/laravel-muni-shared --format=json | jq -r ".versions[0]")" = v1.27.0'
bash $S/verificar.sh arcop-enmascara-documento 1 'test -d node_modules && test ! -L node_modules && test -f node_modules/alpinejs/dist/cdn.min.js && test -d .venv-a11y && test ! -L .venv-a11y && test -x .venv-a11y/bin/python && test -f vendor/filament/filament/dist/theme.css'
```

**Decisión, antes de tomar el marcador.** Se para aquí con `bloqueo.md` (sin `sesion tomar`, así que sin `soltar`) si:
`sesion estado` muestra un marcador ajeno; HEAD no es la base; el árbol no está limpio; Filament o shared no son esas
versiones (no se instala ni se actualiza nada); o faltan las dependencias de los bancos de navegador (la suite completa
corre bancos con `.venv-a11y/bin/python` y `node_modules/alpinejs`; no se crean enlaces ni se copian de otro worktree).

### Paso 0b: tomar el marcador y anotar la base

```bash
D=.superpowers/minimax/arcop-enmascara-documento
/home/cesar/Dev/scripts/sesion tomar . "arcop-enmascara-documento: documento del titular enmascarado en el panel ARCOP (0.23.2)"
git -c core.fsmonitor= status --short > $D/status-inicial.txt
git -c core.fsmonitor= rev-parse HEAD > $D/base-sha.txt
```

Desde aquí, toda salida por `bloqueo.md` termina con `/home/cesar/Dev/scripts/sesion soltar .`.

### Paso 1: rojo

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
D=.superpowers/minimax/arcop-enmascara-documento
cp $D/aceptacion/DocumentoDelTitularEnmascaradoTest.php tests/DocumentoDelTitularEnmascaradoTest.php
cp $D/aceptacion/VecinoConRun.php tests/Fixtures/VecinoConRun.php
bash $S/verificar.sh arcop-enmascara-documento 1 'printf "%s  %s\n" 914a2705017b470614d64e74ce8082a92c6f0cb4e393a6b8da61cfe9611b72c3 tests/DocumentoDelTitularEnmascaradoTest.php 398c18b6292a2045689cb2e65e06ce00020abffd6cdebbdb83948f2f4c36fa2f tests/Fixtures/VecinoConRun.php | sha256sum -c -'
bash $S/verificar.sh arcop-enmascara-documento 1 --rojo '~/bin/carga-segura arcop-mascara-rojo -- vendor/bin/pest tests/DocumentoDelTitularEnmascaradoTest.php --fail-on-skipped'
bash $S/verificar.sh arcop-enmascara-documento 1 '~/bin/carga-segura arcop-mascara-rojo2 -- vendor/bin/pest tests/DocumentoDelTitularEnmascaradoTest.php --fail-on-skipped --colors=never 2>&1 | grep -E "Tests: +19 failed, 2 passed"'
```

El segundo comando registra que el rojo falla; el tercero, que falla **por lo que debe**: exactamente
`19 failed, 2 passed` (medido por el arquitecto sobre la base). Si el tercero no sale 0 (un error de arranque, una
tabla inexistente, otro conteo), `bloqueo.md` con la salida completa del rojo y `sesion soltar .`.

### Paso 2: verde — el arreglo mínimo

1. `cp .superpowers/minimax/arcop-enmascara-documento/aceptacion/DocumentoEnmascarado.php src/Filament/Privacidad/DocumentoEnmascarado.php`
   (clase `final`, `public const SIN_DOCUMENTO`, `public static function de(?string $documento): string`).

2. En `src/Filament/Privacidad/SolicitudResource.php`, reemplazar **exactamente** este bloque (`:352-360` en la base):

```php
     * El documento se muestra TAL COMO lo devuelve `titularDocumento()` y no
     * reformateado: hay registros con pasaporte y hay sistemas que no
     * identifican por RUT, y darle formato de RUT a eso los vuelve
     * irreconocibles en el buscador.
     */
    public static function etiquetaDeTitular(?TitularDeDatos $titular): ?string
    {
        return EtiquetaDeTitular::de($titular);
    }
```

   por:

```php
     * El documento va ENMASCARADO ({@see DocumentoEnmascarado}): el alta
     * verifica la identidad con la cédula en el mesón, y un documento completo
     * en pantalla se copiaría al campo «credencial» sin tenerla delante. No se
     * le da formato de RUT a lo que no lo es: hay registros con pasaporte y hay
     * sistemas que no identifican por RUT.
     */
    public static function etiquetaDeTitular(?TitularDeDatos $titular): ?string
    {
        return $titular === null
            ? null
            : $titular->titularNombre().' — '.DocumentoEnmascarado::de($titular->titularDocumento());
    }
```

3. En el mismo archivo, reemplazar **exactamente** (`:1152-1155` en la base):

```php
    public static function etiquetaTitular(Solicitud $solicitud): string
    {
        return EtiquetaDeTitular::deLaSolicitud($solicitud);
    }
```

   por:

```php
    public static function etiquetaTitular(Solicitud $solicitud): string
    {
        $titular = self::estaAnonimizada($solicitud) ? null : $solicitud->titular;

        if ($titular instanceof TitularDeDatos) {
            return $titular->titularNombre().' ('.DocumentoEnmascarado::de($titular->titularDocumento()).')';
        }

        // Anonimizado, huérfano o un morph que no cumple el contrato: ninguno
        // lleva documento, y cómo se nombra lo sigue decidiendo el módulo.
        return EtiquetaDeTitular::deLaSolicitud($solicitud);
    }
```

   `DocumentoEnmascarado` está en el mismo namespace: no lleva `use`. Los `use` de `EtiquetaDeTitular` (`:27`) y
   `TitularDeDatos` (`:35`) se quedan. Nada más cambia en el archivo.

4. En `tests/PanelArcopTest.php:143`, reemplazar exactamente

```php
    expect(SolicitudResource::etiquetaTitular($solicitud))->toBe('Ana Reyes Soto (Padrón '.$solicitud->titular->padron.')');
```

   por

```php
    expect(SolicitudResource::etiquetaTitular($solicitud))->toBe('Ana Reyes Soto (•••'.substr((string) $solicitud->titular->padron, -3).')');
```

   (`Vecino::titularDocumento()` = `'Padrón '.$padron` con un padrón de 5 dígitos: la máscara deja sus últimos tres).
   Es el único cambio de un test existente, y es el cambio de comportamiento pedido. Ningún otro test se toca.

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh arcop-enmascara-documento 1 'printf "%s  %s\n" c27566ea107aca3cf0c7cf0890be94e83ce55cf031ce6f0552cf3ead2e04f9d0 src/Filament/Privacidad/DocumentoEnmascarado.php | sha256sum -c -'
bash $S/verificar.sh arcop-enmascara-documento 1 '~/bin/carga-segura arcop-mascara-verde -- vendor/bin/pest tests/DocumentoDelTitularEnmascaradoTest.php tests/PanelArcopTest.php tests/ArchivosDePruebaIndependientesTest.php --fail-on-skipped'
bash $S/verificar.sh arcop-enmascara-documento 1 '! grep -rn "EtiquetaDeTitular::de(" src'
bash $S/verificar.sh arcop-enmascara-documento 1 '! grep -rnE "etiquetaTitular|etiquetaDeTitular|EtiquetaDeTitular" tests demo workbench --include="*.php" | grep -v -e DocumentoDelTitularEnmascaradoTest -e "PanelArcopTest.php:143:"'
bash $S/verificar.sh arcop-enmascara-documento 1 '~/bin/carga-segura arcop-mascara-stan -- vendor/bin/phpstan analyse --no-progress --memory-limit=2G'
bash $S/verificar.sh arcop-enmascara-documento 1 'php vendor/bin/pint --test src/Filament/Privacidad/DocumentoEnmascarado.php src/Filament/Privacidad/SolicitudResource.php tests/DocumentoDelTitularEnmascaradoTest.php tests/Fixtures/VecinoConRun.php tests/PanelArcopTest.php'
```

Salida esperada: `sha256sum` `OK`; Pest `Tests: 52 passed` sin *skipped* (21 del test nuevo + 28 de `PanelArcopTest`
+ 3 del candado de archivos); ningún `EtiquetaDeTitular::de(` en `src/`; ningún otro consumidor de la etiqueta en
`tests/`, `demo/` ni `workbench/` (si apareciera uno, `bloqueo.md`); PHPStan `[OK] No errors`; Pint `passed`.

### Paso 3: commit

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh arcop-enmascara-documento 1 'test "$(git -c core.fsmonitor= status --porcelain | cut -c4- | LC_ALL=C sort | tr "\n" " ")" = "src/Filament/Privacidad/DocumentoEnmascarado.php src/Filament/Privacidad/SolicitudResource.php tests/DocumentoDelTitularEnmascaradoTest.php tests/Fixtures/VecinoConRun.php tests/PanelArcopTest.php "'
git -c core.fsmonitor= add -- src/Filament/Privacidad/DocumentoEnmascarado.php tests/DocumentoDelTitularEnmascaradoTest.php tests/Fixtures/VecinoConRun.php
git -c core.fsmonitor= commit --only -m "fix(arcop): el panel no muestra el documento completo del titular

El listado de solicitudes y la etiqueta del titular elegido en el alta
armaban el texto con titularDocumento() entero (EtiquetaDeTitular de
shared). El alta verifica la identidad con la cédula en el mesón: quien
viera el listado podía copiar el RUN a la credencial sin la cédula.
Ahora se muestra lo justo para distinguir (•••678-5, el formato de
inventario); titularDocumento() sigue completo para exportar, suprimir
y retener. Candado del HTML y del estado de Livewire de las dos vías." -- src/Filament/Privacidad/DocumentoEnmascarado.php src/Filament/Privacidad/SolicitudResource.php tests/DocumentoDelTitularEnmascaradoTest.php tests/Fixtures/VecinoConRun.php tests/PanelArcopTest.php
bash $S/verificar.sh arcop-enmascara-documento 1 'test "$(git show HEAD:tests/DocumentoDelTitularEnmascaradoTest.php | sha256sum | cut -d" " -f1)" = 914a2705017b470614d64e74ce8082a92c6f0cb4e393a6b8da61cfe9611b72c3 && test "$(git show HEAD:tests/Fixtures/VecinoConRun.php | sha256sum | cut -d" " -f1)" = 398c18b6292a2045689cb2e65e06ce00020abffd6cdebbdb83948f2f4c36fa2f && test "$(git show HEAD:src/Filament/Privacidad/DocumentoEnmascarado.php | sha256sum | cut -d" " -f1)" = c27566ea107aca3cf0c7cf0890be94e83ce55cf031ce6f0552cf3ead2e04f9d0'
bash $S/verificar.sh arcop-enmascara-documento 1 'test -z "$(git -c core.fsmonitor= status --porcelain)"'
```

Sin `Co-Authored-By` ni ninguna atribución a una IA. Sin `--no-verify`. El pre-commit del repo
(`.githooks/pre-commit`, `core.hooksPath=.githooks`) corre gitleaks y luego Pint sobre los `.php` staged y **los
vuelve a agregar** (`git add -- "$f"`, `:32`): si Pint cambiara algo, el commit no falla. Por eso, tras el commit, se
comprueba el sha256 de lo **commiteado** de los tres archivos copiados. Si no calza, `bloqueo.md` con
`git show HEAD --stat` y el diff de Pint, y `sesion soltar .`: no se acepta un archivo de aceptación reformateado.

### Criterios de aceptación

- Los 21 tests de `tests/DocumentoDelTitularEnmascaradoTest.php` pasan con `--fail-on-skipped`.
- Los tres archivos copiados tienen los sha256 de arriba, en el árbol y en el commit.
- `SolicitudResource.php` solo cambia en `etiquetaDeTitular()` (con su docblock) y `etiquetaTitular()`.
- `PanelArcopTest.php` solo cambia en la línea 143, y todo el archivo sigue en verde.
- `titularDocumento()`, el contrato `TitularDeDatos`, `expediente()` y shared no se tocan.

## Tarea 2: CHANGELOG 0.23.2, sección «Seguridad» y aviso al adoptante

### Archivo

- `CHANGELOG.md`, nada más. Solo el bloque `## [Sin publicar]` (la 0.23.2). No tocar `README.md` ni `docs/`.

### Cambio exacto

El bloque completo queda **igual** a `aceptacion/changelog-0.23.2.md` (sha256
`1ff797a64b0d322c796c9e7bbe3b947845f22cb2ed06827956989ee2e3beaa51`). El arquitecto lo armó a partir del bloque de
la base `f9a15c7`, que tiene la cabecera y las entradas de los carriles `foco-boton-primario` y `foco-barra-lateral`.
Respecto de la base solo cambia lo siguiente:

- **La cabecera:** «Solo cambia el tema del panel» pasa a «En el tema del panel», y «No toca PHP, Blade ni
  dependencias.» pasa a «Además enmascara el documento del titular en el panel ARCOP (PHP, ver «Seguridad»): eso no
  exige republicar nada. No toca Blade ni dependencias.», con los saltos de línea del archivo.
- **La sección `### Seguridad`:** es el contenido de `aceptacion/changelog-seguridad.md` y va justo antes de
  `### Qué hacer al subir`.
- **Una viñeta nueva al final de «Qué hacer al subir»:** avisa que `etiquetaDeTitular()` y `etiquetaTitular()` ahora
  devuelven el documento enmascarado, y ofrece `DocumentoEnmascarado::de()` para el buscador propio.

Se reemplaza desde la línea `## [Sin publicar]` (incluida) hasta la línea `## [0.23.1] - 2026-11-30` (excluida) por
el contenido del archivo. Las dos anclas aparecen una sola vez en la base. Si no, se escribe `bloqueo.md` con el
`grep -n` de lo encontrado, se corre `sesion soltar .` y no se improvisa otro texto.

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh arcop-enmascara-documento 2 'printf "%s  %s\n" 1ff797a64b0d322c796c9e7bbe3b947845f22cb2ed06827956989ee2e3beaa51 .superpowers/minimax/arcop-enmascara-documento/aceptacion/changelog-0.23.2.md | sha256sum -c -'
bash $S/verificar.sh arcop-enmascara-documento 2 'python3 -I -c "import sys; c=open(\"CHANGELOG.md\",encoding=\"utf-8\").read(); e=open(sys.argv[1],encoding=\"utf-8\").read(); i=c.index(\"## [Sin publicar]\n\"); f=c.index(\"## [0.23.1] - 2026-11-30\n\"); assert c[i:f]==e, \"el bloque 0.23.2 no es el esperado\"; assert c.count(\"## [Sin publicar]\")==1; print(\"ok\")" .superpowers/minimax/arcop-enmascara-documento/aceptacion/changelog-0.23.2.md'
bash $S/verificar.sh arcop-enmascara-documento 2 'test "$(git -c core.fsmonitor= diff f9a15c785bad69df8f7c23b40de8d4d12a96e881 -- CHANGELOG.md | grep -c "^-[^-]")" = 3'
bash $S/verificar.sh arcop-enmascara-documento 2 'test "$(git -c core.fsmonitor= status --porcelain | cut -c4-)" = "CHANGELOG.md"'
git -c core.fsmonitor= commit --only -m "docs(changelog): 0.23.2 enmascara el documento del titular en el panel ARCOP" -- CHANGELOG.md
bash $S/verificar.sh arcop-enmascara-documento 2 'test -z "$(git -c core.fsmonitor= status --porcelain)"'
```

Salida esperada: `OK`, `ok`, y los `test` en 0. El tercer comando comprueba que, respecto de la base, solo se borraron
las tres líneas de la cabecera vieja: ninguna entrada de los otros carriles se pierde.

## Verificación final

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh arcop-enmascara-documento final 'command -v red-team-fuzzer && command -v universal-pattern-detector'
bash $S/verificar.sh arcop-enmascara-documento final 'test "$(cat .superpowers/minimax/arcop-enmascara-documento/base-sha.txt)" = f9a15c785bad69df8f7c23b40de8d4d12a96e881'
bash $S/verificar.sh arcop-enmascara-documento final 'test "$(git -c core.fsmonitor= diff --name-only f9a15c785bad69df8f7c23b40de8d4d12a96e881 HEAD | LC_ALL=C sort | tr "\n" " ")" = "CHANGELOG.md src/Filament/Privacidad/DocumentoEnmascarado.php src/Filament/Privacidad/SolicitudResource.php tests/DocumentoDelTitularEnmascaradoTest.php tests/Fixtures/VecinoConRun.php tests/PanelArcopTest.php "'
bash $S/verificar.sh arcop-enmascara-documento final '~/bin/carga-segura arcop-mascara-stan-final -- vendor/bin/phpstan analyse --no-progress --memory-limit=2G'
bash $S/verificar.sh arcop-enmascara-documento final 'php vendor/bin/pint --test'
```

**La suite completa va desacoplada**, porque tarda más que el tope de los procesos en segundo plano del constructor:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
D=.superpowers/minimax/arcop-enmascara-documento
SUITE='~/bin/carga-segura arcop-mascara-pest -- vendor/bin/pest --exclude-filter="en Chromium y Firefox: salto" --fail-on-skipped --display-skipped --colors=never'
setsid nohup bash "$S/verificar.sh" arcop-enmascara-documento final "$SUITE" > $D/suite.log 2>&1 &
```

Se espera su fin mirando `suite.log` cada 2 minutos, sin lanzar otra copia, con un **tope de 40 minutos** desde el
lanzamiento. Si pasa el tope, o queda un `inicio` sin `fin` en `verificacion.txt`, se escribe `bloqueo.md` con la cola
de `suite.log` y se corre `sesion soltar .`.

Cuando termina, se registra el criterio por máquina:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh arcop-enmascara-documento final 'L=.superpowers/minimax/arcop-enmascara-documento/suite.log; R="$(grep -E "^ *Tests: " "$L" | tail -1)"; echo "$R"; ! echo "$R" | grep -qE "failed|skipped|incomplete|risky" && N="$(echo "$R" | grep -oE "[0-9]+ passed" | grep -oE "[0-9]+")" && test "$N" -ge 1631'
```

Línea base: la suite de `origin/develop` daba `1 failed, 1600 passed`. El fallo es el preexistente
(`PlantillaDePantallaTest` › «en Chromium y Firefox: salto», Shift+Tab en Firefox, banco `plantilla-pantalla`, que
este plan no toca y que se excluye). La rama en la base, con los dos carriles de foco, más los 21 tests nuevos de este
plan dan 1631 passed (medido por el arquitecto, «Rojo, verde y suite» arriba). Lo exigido es 0 failed, ningún *skipped* y `passed` ≥
1631. Si **otro** test falla, se diagnostica: no se excluye.

Después de que la suite termine en verde:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh arcop-enmascara-documento final 'git -c core.fsmonitor= status --short > .superpowers/minimax/arcop-enmascara-documento/status-final.txt; diff .superpowers/minimax/arcop-enmascara-documento/status-inicial.txt .superpowers/minimax/arcop-enmascara-documento/status-final.txt'
bash $S/verificar.sh arcop-enmascara-documento final 'test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all)"'
bash $S/verificar.sh arcop-enmascara-documento final 'red-team-fuzzer --base f9a15c785bad69df8f7c23b40de8d4d12a96e881 . > /dev/null'
bash $S/verificar.sh arcop-enmascara-documento final 'universal-pattern-detector --base f9a15c785bad69df8f7c23b40de8d4d12a96e881 --with-semgrep . > /dev/null'
/home/cesar/Dev/scripts/sesion soltar .
```

Los escáneres van con el árbol limpio y con `--base` igual a la base fija: analizan exactamente los seis archivos de
este plan. Si uno sale 1, se corre a mano para ver el hallazgo y se corrige (no se silencia).

### Reglas de los carriles anteriores (valen en todo el plan)

- Nada de `exec()`, `shell_exec()`, `system()`, `passthru()` ni backticks en PHP: si hiciera falta un proceso, va con
  `Symfony\Component\Process\Process` y los argumentos en arreglo. (Este plan no lanza procesos desde PHP.)
- Nada de `--no-verify` en ningún `git commit`.
- Los archivos de aceptación se comprueban con el sha256 de su forma Pint (los de arriba), también después del commit.
- Nada de `HEAD~1` ni `HEAD~1 HEAD` como rango: el rango es `f9a15c7…..HEAD`.
- Prohibido: comandos que nombren `.env`; `rm -rf` o `mv` sobre `vendor/`, `node_modules/` o `.venv-a11y/`;
  exportar o cambiar variables `CARGA_*`; `git add -A`/`git add .`; `--dirty` en Pint; enlaces simbólicos de
  `vendor`, `node_modules` o `.venv-a11y` hacia fuera del worktree; `composer update`/`require`; push, PR, merge o tag.

## Ronda 2: el buscador del adoptante y la credencial sin tope (revisión de Codex, 30-nov)

Las Tareas 1 y 2 ya están construidas y commiteadas: `f6b27d6` (fix) y `596c412` (CHANGELOG). Fable las aprobó.
Codex, la otra casa, pidió CAMBIOS con dos hallazgos
(`/home/cesar/ai-worktrees/dev26/codex-completa-arcop-enmascara-documento.md`). **Base de la ronda 2:
`596c4124633d…` (`git rev-parse 596c412`), HEAD de la rama hoy.** Nada de lo de arriba se rehace: la ronda 2 agrega
las Tareas 3 y 4 sobre esa base.

### Diagnóstico de la ronda 2 (sobre `596c412`)

**Hallazgo ALTO: las opciones del buscador pasan sin filtrar.**

- `SolicitudResource.php:200` (`getSearchResultsUsing(fn (string $search): array => self::buscarTitulares($search))`).
  Llega a `:343-345`, `return self::plugin()->buscador()->buscar($search);`: la etiqueta del adoptante va tal cual al
  navegador.
- El navegador la pide por `callSchemaComponentMethod('form.titular_id', 'getSearchResultsForJs', ['search' => …])`:
  - `vendor/filament/schemas/src/Concerns/InteractsWithSchemas.php:89-110` despacha solo a métodos `#[Exposed]`;
  - `vendor/filament/forms/src/Components/Select.php:756` → `getSearchResults()` `:732-748` evalúa el closure.
- El fixture real `tests/Fixtures/BuscadorDeVecinos.php:32` arma la etiqueta con `titularDocumento()` entero, y
  `PanelArcopTest.php:155-156` aserta `'Marta Pino — Padrón 54321'`: la prueba aprobaba la exposición. El test de
  la ronda 1 la esquivaba con un buscador cuyo `buscar()` devuelve `[]` (`DocumentoDelTitularEnmascaradoTest.php:62-66`).
- **Rojo demostrado** por la misma llamada que hace el navegador:
  `Expecting '[{"label":"Rocío Paredes — Pa…' not to contain '12.345.678'`.
- Los adoptantes reales hacen lo mismo (ver «Otros consumidores»): atencionvecino con `EtiquetaDeTitular::de()`,
  discapacidad, seguridad, scaffold, ferias y dispositivos con el documento entero.

**Los otros caminos por donde el panel entrega texto del adoptante.** Los recorrí todos (`#[Exposed]` de `Select`:
`getOptionLabel` `:586`, `getSearchResultsForJs` `:756`, `getOptionsForJs` `:766`, `getOptionLabelsForJs` `:776`):

| Camino | Origen del texto | Qué hace la ronda 2 |
|---|---|---|
| Resultados de búsqueda (`getSearchResultsForJs`) | `BuscaTitulares::buscar()` | Saneados (`buscarTitulares()`) |
| Etiqueta del elegido (`getOptionLabel`, `initialOptionLabel`) | `etiquetaDeTitular()` (ronda 1) | Documento enmascarado (ronda 1); el nombre pasa por el saneador |
| `getOptionsForJs` / `getOptionLabelsForJs` | El select no tiene `options()` ni es múltiple | Devuelven vacío: nada que sanear |
| Columna «Titular» del listado | `etiquetaTitular()` (ronda 1) | Igual que arriba |
| Aviso de identidad no verificada (`CreateSolicitud::rechazar()`) | `IdentidadNoVerificada` interpola `evidencia['motivo']` del **verificador del adoptante** (shared `Solicitudes.php:76-78`) | Saneado |
| Avisos de las acciones (`SolicitudResource::avisarNegativa()`, `:1095`) | Mensajes del módulo | Saneados (barato, por si un servicio del adoptante interpola algo) |
| Ayuda del selector (`comoSeBusca()`), etiqueta y ayuda de la credencial | Textos fijos del adoptante, sin datos de personas | Sin cambio |

**Hallazgo MEDIO: documentos cortos y credencial sin tope.**

- `DocumentoEnmascarado.php:47-52` (ronda 1) deja ver tres caracteres de cualquier documento de 4 o más. Con un padrón
  de 5 dígitos quedan 100 combinaciones. Además mide el texto entero: `'Padrón 54321'` tiene 12 caracteres y
  mostraba `•••321`.
- `CreateSolicitud.php:71-75` llama al verificador sin tope, sin bloqueo y sin bitácora de fallos. Un usuario con
  `create_solicitud` puede automatizar las peticiones Livewire hasta acertar.
- Cómo lo resuelve el ecosistema, en solo lectura:
  - inventario-graneros `origin/develop`, `app/Filament/Pages/Auth/Ingresar.php:110-128` y `:210-235`:
    `RateLimiter::tooManyAttempts` **antes** de intentar, `hit` solo en el fallo, `clear` en el acierto, dos llaves
    (cuenta y origen) y el mismo aviso para las dos;
  - `app/Privacidad/VerificacionPresencialCedula.php`: el verificador solo compara y devuelve un motivo, sin
    throttle. El tope es del panel, que es quien recibe los intentos.
  - shared no limita en ningún lado del ciclo ARCOP (`grep RateLimiter` solo da `Geocoder.php`).
- La bitácora es `RegistroDeEvidencia::registrar($evento, $datos, $titular)` (shared
  `Contratos/RegistroDeEvidencia.php:10`). La implementación por defecto, `BitacoraEnBaseDeDatos`, guarda `user_id`
  (el funcionario), `titular_type/id` y `datos`.

### Decisiones de la ronda 2

1. **Saneador en el paquete (`EtiquetaSaneada`), dos pasadas:**
   1. el documento del propio titular (`encontrar($clave)->titularDocumento()`, el texto exacto) se reemplaza por
      `DocumentoEnmascarado::de()`. Eso cubre un padrón o un pasaporte **si la etiqueta lo escribe igual que el
      contrato**;
   2. todo lo que tenga forma de RUN se enmascara con el mismo formato, venga de quien venga. La regex es
      `/(?<![\p{N}.])(?:\d{1,2}\.\d{3}\.\d{3}|\d{7,8})(?:-?[\dkK])?(?![\p{L}\p{N}])/u`: con o sin puntos, con o sin
      guion, verificador k o K. No toca un teléfono de diez dígitos ni números cortos.

   Costo: `buscarTitulares()` hace un `encontrar()` por opción. Son las 15-25 que devuelve un buscador, buscando por
   clave primaria. Se acepta.
2. **El límite**, documentado en el código y en el CHANGELOG: un documento extranjero sin forma de RUN que la etiqueta
   escriba distinto de `titularDocumento()` no se reconoce. Solo lo protege el buscador del adoptante.
3. **¿Exigirle al adoptante que entregue la etiqueta enmascarada?** No se puede exigir por código sin romper el contrato
   `BuscaTitulares`, que es de shared (`buscar(): array<int|string, string>`, sin forma de validar), y el saneador ya
   cubre el caso común. Se **exige por documentación**: «Qué hacer al subir» lo dice como obligación del sistema, con
   `DocumentoEnmascarado::de()` como herramienta. En el plan de shared (fuera de alcance) se propone que
   `BuscaTitulares` lo diga en su docblock.
4. **Documentos cortos.** Se mide el **último bloque** del documento, solo letras y dígitos: `'Padrón 54321'` → `54321`.
   - Con 6 caracteres o menos → `•••` entero.
   - Con 7 o más → `•••` y los últimos tres. Quedan al menos 4 ocultos: 10⁴ combinaciones en dígitos, y con el tope
     de 5 fallos cada 15 minutos son unas 500 horas por titular.

   El umbral 6 es el que pedía el coordinador. Medirlo sobre el bloque y no sobre el texto entero es lo que hace que
   valga para un padrón con su rótulo delante. Un RUN sigue saliendo `•••678-5`, aunque lleve rótulo
   (`'RUN 12.345.678-5'`).
5. **Tope de la credencial en el alta**, como el ingreso de inventario:
   - dos llaves `arcop-credencial:{sistema}:funcionario:{id}` y `…:titular:{morph}:{id}`;
   - `tooManyAttempts(…, 5)` antes de llamar al verificador: un intento por encima del tope no llega al verificador y
     no sirve de oráculo;
   - `hit(…, 900)` en cada fallo y `clear` en el acierto;
   - el mismo aviso fijo para los dos topes (`AVISO_DE_TOPE_TITULO`/`_CUERPO`), sin nombre ni documento;
   - bitácora `identidad.verificacion_fallida` con `['metodo' => …]` y `identidad.verificacion_bloqueada` con `[]`,
     nunca lo tipeado ni su hash;
   - constantes públicas `MAXIMO_FALLOS_DE_CREDENCIAL = 5` y `VENTANA_DE_FALLOS_EN_SEGUNDOS = 900`.

### Patrones de diseño en la ronda 2

**No.** `EtiquetaSaneada` es una función pura más, junto a `DocumentoEnmascarado`. El tope son tres métodos privados de
la página que siguen el patrón ya usado en el ecosistema (`RateLimiter` de Laravel). No hay variantes intercambiables
ni tres casos que pidan un Strategy, un Decorator del buscador o un Proxy. Se evaluó un Decorator de `BuscaTitulares`
que sanee al registrarse en el plugin, y se descartó: el saneo tiene que pasar en el borde donde el panel entrega texto
(`buscarTitulares()`), no en un objeto que el adoptante puede reemplazar.

### Rojo, verde y suite de la ronda 2, demostrados por el arquitecto (30-nov)

Worktree temporal `~/ai-worktrees/_tmp-arcop-ronda2` (`git worktree add --detach` sobre `596c412`; `vendor/`,
`node_modules/` y `.venv-a11y/` copiados con `cp -a`), ya quitado.

- **Rojo** (los tres tests de la ronda 2, sin el código):
  `vendor/bin/pest tests/EtiquetasDelAltaSaneadasTest.php tests/IntentosDeCredencialDelAltaTest.php
  tests/DocumentoDelTitularEnmascaradoTest.php --fail-on-skipped` → `Tests: 28 failed, 24 passed (119 assertions)`.
  Por qué falla cada uno:
  - 11 del saneador y 1 de `deTitular` (la clase no existe);
  - las opciones del buscador real con el RUN y con el padrón completos;
  - la llamada del navegador: `not to contain '12.345.678'`;
  - el buscador que escribe el RUN de otra forma;
  - el aviso con el motivo del verificador;
  - 4 casos nuevos de la máscara corta;
  - 8 del tope: constantes inexistentes, 1 solicitud registrada donde se esperaban 0, 0 fallos en la bitácora donde
    se esperaban 3 o 5.

  Pasan las guardas que valen igual sin el tope (4 fallos todavía registran, la ventana, el acierto que limpia) y
  los 17 de la ronda 1 que no cambian.
- **Verde**, con `aplicar-ronda2.py` y los archivos copiados, sobre los cinco archivos (los tres de la ronda 2 +
  `PanelArcopTest.php` + `ArchivosDePruebaIndependientesTest.php`) → `Tests: 83 passed (270 assertions)`.
  - PHPStan → `[OK] No errors`.
  - `pint --test` sobre los ocho PHP → `passed`.
  - `red-team-fuzzer --base HEAD .` → 0 (`0 ALTO, 0 MEDIO`, 8 archivos).
  - `universal-pattern-detector --base HEAD --with-semgrep .` → 0.
- **Suite completa** con el código y el CHANGELOG de la ronda 2, mismo comando que la verificación final:
  `Tests: 1662 passed (7925 assertions)`, `Duration: 1146.06s`, salida 0, sin fallos ni *skipped*. Son 1631 de la
  ronda 1 más 31 nuevos: 4 casos más de la máscara, 17 del saneador y 10 del tope. El umbral de la verificación
  final es 1662.

### Archivos de aceptación de la ronda 2 (`.superpowers/minimax/arcop-enmascara-documento/aceptacion/ronda2/`)

Se copian tal cual y no se editan. sha256, en la forma de Pint (comprobada con `pint --test`):

```
499cf2878260b6e9b0094b55fbc434fc53d1af0282776ebe68f390274efa370a  EtiquetasDelAltaSaneadasTest.php        → tests/
cf9710bd52e705864956aa717c411a8f890505c2017298d7dc8af1a6c5542bbe  IntentosDeCredencialDelAltaTest.php     → tests/
faf5bca9e886cf046b45b74060301275572ee4cde8d7c6713e934a6a1221d2fe  DocumentoDelTitularEnmascaradoTest.php  → tests/ (reemplaza la de la ronda 1)
5fb32eb9a10ceeef4b148dad5102dbae73d9ff305ef8b96607fd788631c572f7  DocumentoEnmascarado.php                → src/Filament/Privacidad/ (reemplaza)
253f9bd49e53fabe4437e0a0dfecfa0d00fe06ed7b7fd1dc4516c86df569f50e  EtiquetaSaneada.php                     → src/Filament/Privacidad/ (nuevo)
b9a6da62b7c83c970cabc5dc58d6d143d415c783b1671fc5affd36d0ca51cda4  aplicar-ronda2.py                       (se ejecuta, no se copia)
69a49aa77b1979dd9d613e67b3afae23962c67e48a637eeabd843e0848bed2a6  changelog-0.23.2.md                     (bloque 0.23.2 esperado)
```

`aplicar-ronda2.py` hace los reemplazos exactos en `SolicitudResource.php`, `CreateSolicitud.php` y `PanelArcopTest.php`.
Exige que cada ancla aparezca exactamente una vez y, si alguna falla, aborta sin escribir nada. Sus cambios son estos:

- `buscarTitulares()` sanea cada opción con `EtiquetaSaneada::deTitular($etiqueta, $buscador->encontrar($clave))`.
- `etiquetaDeTitular()` y `etiquetaTitular()` pasan el nombre por `EtiquetaSaneada::texto()`.
- `avisarNegativa()` y `CreateSolicitud::rechazar()` sanean el cuerpo del aviso.
- `CreateSolicitud`:
  - las constantes del tope y del aviso;
  - el chequeo `alcanzoElTope()` antes de verificar (con la bitácora `verificacion_bloqueada`);
  - `contarIntento()` después de verificar;
  - los `use` de `RateLimiter`, `RegistroDeEvidencia`, `TitularDeDatos` y `EtiquetaSaneada`.
- `PanelArcopTest.php:143` → `'Ana Reyes Soto (•••)'`, y `:156` → `'Marta Pino — •••'`. Son los dos únicos cambios de
  tests existentes, y los pide el cambio de comportamiento: un padrón de 5 dígitos ya no deja ver nada, y la opción
  del buscador se sanea.

`tests/Fixtures/BuscadorDeVecinos.php` **no se toca**. Es el adoptante descuidado contra el que el panel se defiende,
y los tests nuevos lo usan tal cual.

## Tarea 3: el panel sanea lo que entrega y limita la credencial del alta (TDD)

### Paso 0: precondiciones, marcador y registro

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
D=.superpowers/minimax/arcop-enmascara-documento
test -x /home/cesar/Dev/scripts/sesion || { echo "ABORTA: sesion no es ejecutable"; exit 1; }
/home/cesar/Dev/scripts/sesion estado .
test -f $D/verificacion.txt && mv $D/verificacion.txt $D/verificacion.ronda1.txt
bash $S/verificar.sh arcop-enmascara-documento 3 'test "$(git -c core.fsmonitor= rev-parse HEAD)" = "$(git -c core.fsmonitor= rev-parse 596c412)"'
bash $S/verificar.sh arcop-enmascara-documento 3 'test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all)"'
bash $S/verificar.sh arcop-enmascara-documento 3 'test "$(git -c core.fsmonitor= branch --show-current)" = bugfix/claude-foco-boton-primario-20261130'
bash $S/verificar.sh arcop-enmascara-documento 3 'test "$(composer show filament/filament --format=json | jq -r ".versions[0]")" = v5.12.2 && test "$(composer show muni-graneros/laravel-muni-shared --format=json | jq -r ".versions[0]")" = v1.27.0'
bash $S/verificar.sh arcop-enmascara-documento 3 'test -d node_modules && test ! -L node_modules && test -f node_modules/alpinejs/dist/cdn.min.js && test -d .venv-a11y && test ! -L .venv-a11y && test -x .venv-a11y/bin/python'
```

**Decisión antes de tomar el marcador.** Si `sesion estado` muestra un marcador ajeno vivo, o falla alguna de esas
verificaciones, se escribe `bloqueo.md` y se para, sin `sesion tomar`. Si todo pasa:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
D=.superpowers/minimax/arcop-enmascara-documento
/home/cesar/Dev/scripts/sesion tomar . "arcop-enmascara-documento ronda 2: buscador saneado y tope de la credencial"
git -c core.fsmonitor= status --short > $D/status-inicial.txt
git -c core.fsmonitor= rev-parse HEAD > $D/base-sha.txt
bash $S/verificar.sh arcop-enmascara-documento 1 'git -c core.fsmonitor= merge-base --is-ancestor f6b27d6 HEAD'
bash $S/verificar.sh arcop-enmascara-documento 2 'git -c core.fsmonitor= merge-base --is-ancestor 596c412 HEAD'
```

Las dos últimas líneas dejan constancia en el `verificacion.txt` nuevo de que las Tareas 1 y 2 están en la rama. Su
evidencia completa queda en `verificacion.ronda1.txt`. Desde aquí, toda salida por `bloqueo.md` termina con
`/home/cesar/Dev/scripts/sesion soltar .`.

### Paso 1: rojo

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
D=.superpowers/minimax/arcop-enmascara-documento
cp $D/aceptacion/ronda2/EtiquetasDelAltaSaneadasTest.php tests/EtiquetasDelAltaSaneadasTest.php
cp $D/aceptacion/ronda2/IntentosDeCredencialDelAltaTest.php tests/IntentosDeCredencialDelAltaTest.php
cp $D/aceptacion/ronda2/DocumentoDelTitularEnmascaradoTest.php tests/DocumentoDelTitularEnmascaradoTest.php
bash $S/verificar.sh arcop-enmascara-documento 3 'test "$(sha256sum tests/EtiquetasDelAltaSaneadasTest.php | cut -d" " -f1)" = 499cf2878260b6e9b0094b55fbc434fc53d1af0282776ebe68f390274efa370a && test "$(sha256sum tests/IntentosDeCredencialDelAltaTest.php | cut -d" " -f1)" = cf9710bd52e705864956aa717c411a8f890505c2017298d7dc8af1a6c5542bbe && test "$(sha256sum tests/DocumentoDelTitularEnmascaradoTest.php | cut -d" " -f1)" = faf5bca9e886cf046b45b74060301275572ee4cde8d7c6713e934a6a1221d2fe'
bash $S/verificar.sh arcop-enmascara-documento 3 --rojo '~/bin/carga-segura arcop-r2-rojo -- vendor/bin/pest tests/EtiquetasDelAltaSaneadasTest.php tests/IntentosDeCredencialDelAltaTest.php tests/DocumentoDelTitularEnmascaradoTest.php --fail-on-skipped'
bash $S/verificar.sh arcop-enmascara-documento 3 '~/bin/carga-segura arcop-r2-rojo2 -- vendor/bin/pest tests/EtiquetasDelAltaSaneadasTest.php tests/IntentosDeCredencialDelAltaTest.php tests/DocumentoDelTitularEnmascaradoTest.php --fail-on-skipped --colors=never 2>&1 | grep -E "Tests: +28 failed, 24 passed"'
```

Si el tercer comando no sale 0 (otro conteo, un error de arranque), se escribe `bloqueo.md` con la salida completa del
rojo y se corre `sesion soltar .`.

### Paso 2: verde

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
D=.superpowers/minimax/arcop-enmascara-documento
cp $D/aceptacion/ronda2/DocumentoEnmascarado.php src/Filament/Privacidad/DocumentoEnmascarado.php
cp $D/aceptacion/ronda2/EtiquetaSaneada.php src/Filament/Privacidad/EtiquetaSaneada.php
bash $S/verificar.sh arcop-enmascara-documento 3 'test "$(sha256sum .superpowers/minimax/arcop-enmascara-documento/aceptacion/ronda2/aplicar-ronda2.py | cut -d" " -f1)" = b9a6da62b7c83c970cabc5dc58d6d143d415c783b1671fc5affd36d0ca51cda4'
bash $S/verificar.sh arcop-enmascara-documento 3 'python3 -I .superpowers/minimax/arcop-enmascara-documento/aceptacion/ronda2/aplicar-ronda2.py .'
bash $S/verificar.sh arcop-enmascara-documento 3 'test "$(sha256sum src/Filament/Privacidad/DocumentoEnmascarado.php | cut -d" " -f1)" = 5fb32eb9a10ceeef4b148dad5102dbae73d9ff305ef8b96607fd788631c572f7 && test "$(sha256sum src/Filament/Privacidad/EtiquetaSaneada.php | cut -d" " -f1)" = 253f9bd49e53fabe4437e0a0dfecfa0d00fe06ed7b7fd1dc4516c86df569f50e'
bash $S/verificar.sh arcop-enmascara-documento 3 '~/bin/carga-segura arcop-r2-verde -- vendor/bin/pest tests/EtiquetasDelAltaSaneadasTest.php tests/IntentosDeCredencialDelAltaTest.php tests/DocumentoDelTitularEnmascaradoTest.php tests/PanelArcopTest.php tests/ArchivosDePruebaIndependientesTest.php --fail-on-skipped --colors=never 2>&1 | grep -E "Tests: +83 passed"'
bash $S/verificar.sh arcop-enmascara-documento 3 '~/bin/carga-segura arcop-r2-stan -- vendor/bin/phpstan analyse --no-progress --memory-limit=2G'
bash $S/verificar.sh arcop-enmascara-documento 3 'php vendor/bin/pint --test src/Filament/Privacidad/DocumentoEnmascarado.php src/Filament/Privacidad/EtiquetaSaneada.php src/Filament/Privacidad/SolicitudResource.php src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php tests/EtiquetasDelAltaSaneadasTest.php tests/IntentosDeCredencialDelAltaTest.php tests/DocumentoDelTitularEnmascaradoTest.php tests/PanelArcopTest.php'
bash $S/verificar.sh arcop-enmascara-documento 3 '! grep -rnE "\b(exec|shell_exec|system|passthru)\(" src/Filament/Privacidad'
```

Salida esperada:
- `aplicar-ronda2.py` imprime tres `ok …`.
- Los sha calzan.
- Pest da `Tests: 83 passed` sin *skipped*.
- PHPStan `[OK] No errors` y Pint `passed`.
- El `grep` no encuentra llamadas a procesos.

Si `aplicar-ronda2.py` aborta porque un ancla no aparece una vez, se escribe `bloqueo.md` con su salida y se corre
`sesion soltar .`. No se edita a mano.

### Paso 3: commit

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh arcop-enmascara-documento 3 'test "$(git -c core.fsmonitor= status --porcelain | cut -c4- | LC_ALL=C sort | tr "\n" " ")" = "src/Filament/Privacidad/DocumentoEnmascarado.php src/Filament/Privacidad/EtiquetaSaneada.php src/Filament/Privacidad/SolicitudResource.php src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php tests/DocumentoDelTitularEnmascaradoTest.php tests/EtiquetasDelAltaSaneadasTest.php tests/IntentosDeCredencialDelAltaTest.php tests/PanelArcopTest.php "'
git -c core.fsmonitor= add -- src/Filament/Privacidad/EtiquetaSaneada.php tests/EtiquetasDelAltaSaneadasTest.php tests/IntentosDeCredencialDelAltaTest.php
git -c core.fsmonitor= commit --only -m "fix(arcop): el alta sanea lo que entrega el adoptante y limita la credencial

Las opciones del buscador del alta pasaban tal cual las escribe el
adoptante, y uno que pone el documento entero lo exponía en el selector.
El panel ahora sanea cada opción y el aviso del verificador: reemplaza el
documento del titular por su máscara y enmascara todo lo que tenga forma
de RUN. Un documento de seis caracteres o menos ya no deja ver nada. La
credencial del alta tiene tope: 5 fallos en 15 minutos por funcionario o
por titular, con el mismo aviso para los dos y cada fallo en la bitácora
sin lo tipeado." -- src/Filament/Privacidad/DocumentoEnmascarado.php src/Filament/Privacidad/EtiquetaSaneada.php src/Filament/Privacidad/SolicitudResource.php src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php tests/DocumentoDelTitularEnmascaradoTest.php tests/EtiquetasDelAltaSaneadasTest.php tests/IntentosDeCredencialDelAltaTest.php tests/PanelArcopTest.php
bash $S/verificar.sh arcop-enmascara-documento 3 'test "$(git show HEAD:tests/EtiquetasDelAltaSaneadasTest.php | sha256sum | cut -d" " -f1)" = 499cf2878260b6e9b0094b55fbc434fc53d1af0282776ebe68f390274efa370a && test "$(git show HEAD:tests/IntentosDeCredencialDelAltaTest.php | sha256sum | cut -d" " -f1)" = cf9710bd52e705864956aa717c411a8f890505c2017298d7dc8af1a6c5542bbe && test "$(git show HEAD:tests/DocumentoDelTitularEnmascaradoTest.php | sha256sum | cut -d" " -f1)" = faf5bca9e886cf046b45b74060301275572ee4cde8d7c6713e934a6a1221d2fe && test "$(git show HEAD:src/Filament/Privacidad/DocumentoEnmascarado.php | sha256sum | cut -d" " -f1)" = 5fb32eb9a10ceeef4b148dad5102dbae73d9ff305ef8b96607fd788631c572f7 && test "$(git show HEAD:src/Filament/Privacidad/EtiquetaSaneada.php | sha256sum | cut -d" " -f1)" = 253f9bd49e53fabe4437e0a0dfecfa0d00fe06ed7b7fd1dc4516c86df569f50e'
bash $S/verificar.sh arcop-enmascara-documento 3 'test -z "$(git -c core.fsmonitor= status --porcelain)"'
```

El commit va sin `Co-Authored-By` y sin `--no-verify`. El pre-commit (`.githooks/pre-commit:32`) vuelve a agregar lo
que Pint reformatea, así que se comprueba el sha de lo commiteado. Si no calza, se escribe `bloqueo.md` con
`git show HEAD --stat` y se corre `sesion soltar .`.

### Criterios de aceptación

- Los tres archivos de test de la ronda 2 pasan con `--fail-on-skipped`, y `PanelArcopTest.php` sigue en verde con
  sus dos líneas nuevas.
- Ninguna opción del buscador, etiqueta, aviso del alta ni aviso de acción entrega un RUN completo. Tampoco el
  documento del titular escrito como lo devuelve `titularDocumento()`.
- Un documento de 6 caracteres significativos o menos sale `•••`.
- Con 5 fallos en 15 minutos por funcionario o por titular el alta no verifica, ni con la credencial correcta. El
  aviso es idéntico en los dos casos y no nombra al titular.
- La bitácora guarda cada fallo y cada intento bloqueado, sin lo tipeado ni su hash.
- `BuscadorDeVecinos`, `titularDocumento()`, `TitularDeDatos` y shared no se tocan.

## Tarea 4: CHANGELOG de la ronda 2 (mismo bloque 0.23.2)

El bloque `## [Sin publicar]` completo queda **igual** a `aceptacion/ronda2/changelog-0.23.2.md` (sha
`69a49aa7…`). El arquitecto lo armó desde el bloque de `596c412`. Respecto de esa base:

- **Seguridad, viñeta 1:** el texto de los documentos cortos («sus últimos tres caracteres solo si su último bloque
  tiene siete o más…»).
- **Seguridad, viñetas 2 y 3:** la viñeta que solo avisaba del buscador se reemplaza por dos, «Las opciones del
  buscador del alta pasaban sin filtrar» y «La credencial del alta se podía probar sin límite».
- **«Qué hacer al subir»:** dos viñetas nuevas al final. Una dice que el sistema **debe** entregar la etiqueta ya
  enmascarada. La otra explica el tope del alta y pide una caché compartida entre workers de Octane.

Se reemplaza desde `## [Sin publicar]` (incluida) hasta `## [0.23.1] - 2026-11-30` (excluida).

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh arcop-enmascara-documento 4 'test "$(sha256sum .superpowers/minimax/arcop-enmascara-documento/aceptacion/ronda2/changelog-0.23.2.md | cut -d" " -f1)" = 69a49aa77b1979dd9d613e67b3afae23962c67e48a637eeabd843e0848bed2a6'
bash $S/verificar.sh arcop-enmascara-documento 4 'python3 -I -c "import sys; c=open(\"CHANGELOG.md\",encoding=\"utf-8\").read(); e=open(sys.argv[1],encoding=\"utf-8\").read(); i=c.index(\"## [Sin publicar]\n\"); f=c.index(\"## [0.23.1] - 2026-11-30\n\"); assert c[i:f]==e, \"el bloque 0.23.2 no es el esperado\"; assert c.count(\"## [Sin publicar]\")==1; print(\"ok\")" .superpowers/minimax/arcop-enmascara-documento/aceptacion/ronda2/changelog-0.23.2.md'
bash $S/verificar.sh arcop-enmascara-documento 4 'test "$(git -c core.fsmonitor= diff HEAD -- CHANGELOG.md | grep -c "^-[^-]")" = 3'
bash $S/verificar.sh arcop-enmascara-documento 4 'test "$(git -c core.fsmonitor= status --porcelain | cut -c4-)" = "CHANGELOG.md"'
git -c core.fsmonitor= commit --only -m "docs(changelog): 0.23.2 sanea el buscador del alta y limita la credencial" -- CHANGELOG.md
bash $S/verificar.sh arcop-enmascara-documento 4 'test -z "$(git -c core.fsmonitor= status --porcelain)"'
```

El tercer comando comprueba que, respecto del commit de la Tarea 3 (que no toca el CHANGELOG), `git diff` cuenta
exactamente 3 líneas borradas: las del texto de los documentos cortos y la viñeta vieja del buscador. Ninguna entrada
de los otros carriles se pierde. Lo medí en el worktree temporal aplicando el bloque esperado sobre `596c412`: da 3.
Si no calza, se escribe `bloqueo.md` y se corre `sesion soltar .`.

## Verificación final de la ronda 2

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh arcop-enmascara-documento final 'command -v red-team-fuzzer && command -v universal-pattern-detector'
bash $S/verificar.sh arcop-enmascara-documento final 'test "$(cat .superpowers/minimax/arcop-enmascara-documento/base-sha.txt)" = "$(git -c core.fsmonitor= rev-parse 596c412)"'
bash $S/verificar.sh arcop-enmascara-documento final 'test "$(git -c core.fsmonitor= diff --name-only 596c412 HEAD | LC_ALL=C sort | tr "\n" " ")" = "CHANGELOG.md src/Filament/Privacidad/DocumentoEnmascarado.php src/Filament/Privacidad/EtiquetaSaneada.php src/Filament/Privacidad/SolicitudResource.php src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php tests/DocumentoDelTitularEnmascaradoTest.php tests/EtiquetasDelAltaSaneadasTest.php tests/IntentosDeCredencialDelAltaTest.php tests/PanelArcopTest.php "'
bash $S/verificar.sh arcop-enmascara-documento final '~/bin/carga-segura arcop-r2-stan-final -- vendor/bin/phpstan analyse --no-progress --memory-limit=2G'
bash $S/verificar.sh arcop-enmascara-documento final 'php vendor/bin/pint --test'
```

La suite completa va desacoplada, con un tope de espera de 40 minutos y `suite.log` revisado cada 2 minutos, sin
lanzar otra copia:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
D=.superpowers/minimax/arcop-enmascara-documento
SUITE='~/bin/carga-segura arcop-r2-pest -- vendor/bin/pest --exclude-filter="en Chromium y Firefox: salto" --fail-on-skipped --display-skipped --colors=never'
setsid nohup bash "$S/verificar.sh" arcop-enmascara-documento final "$SUITE" > $D/suite.log 2>&1 &
```

Al terminar:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh arcop-enmascara-documento final 'L=.superpowers/minimax/arcop-enmascara-documento/suite.log; R="$(grep -E "^ *Tests: " "$L" | tail -1)"; echo "$R"; ! echo "$R" | grep -qE "failed|skipped|incomplete|risky" && N="$(echo "$R" | grep -oE "[0-9]+ passed" | grep -oE "[0-9]+")" && test "$N" -ge 1662'
bash $S/verificar.sh arcop-enmascara-documento final 'git -c core.fsmonitor= status --short > .superpowers/minimax/arcop-enmascara-documento/status-final.txt; diff .superpowers/minimax/arcop-enmascara-documento/status-inicial.txt .superpowers/minimax/arcop-enmascara-documento/status-final.txt'
bash $S/verificar.sh arcop-enmascara-documento final 'test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all)"'
bash $S/verificar.sh arcop-enmascara-documento final 'red-team-fuzzer --base 596c412 . > /dev/null'
bash $S/verificar.sh arcop-enmascara-documento final 'universal-pattern-detector --base 596c412 --with-semgrep . > /dev/null'
/home/cesar/Dev/scripts/sesion soltar .
```

Pasado el tope de 40 minutos, o con un `inicio` sin `fin`, se escribe `bloqueo.md` con la cola de `suite.log` y se
corre `sesion soltar .`. Si otro test falla, se diagnostica: no se excluye. Las reglas de los carriles anteriores
siguen valiendo, y el rango es `596c412..HEAD`.

## Fuera de alcance

- **shared: la variante enmascarada de `EtiquetaDeTitular`** (plan aparte; el tag lo pone César). Propuesta:
  `EtiquetaDeTitular::paraMostrar(?TitularDeDatos)` y `::deLaSolicitudParaMostrar(Solicitud)` (o que `de()` y
  `deLaSolicitud()` enmascaren por defecto, que es lo seguro, con `DocumentoEnmascarado` movido a
  `Muni\Shared\Privacidad\Ciclo`), con los tests de `EtiquetaDeTitularTest.php:47,67` ajustados. Cuando salga, muni-ui
  delega en ella y borra su `DocumentoEnmascarado` (0.24). Arregla de una vez `laravel-arcop-panel`
  (`index.blade.php:80`, `show.blade.php:13`, `RecepcionController.php:116`) y el buscador de atencionvecino
  (`BuscadorDeVecinos.php:59`), que hoy muestran el documento completo.
- **Buscadores de los adoptantes que muestran el documento completo en el selector del alta** (checkout local):
  `discapacidad-graneros` `BuscadorDePersonas.php:51`, `seguridad-graneros` `:64`, `atencionvecino`
  `BuscadorDeVecinos.php:59`, y `scaffold-laravel-filament-pwa`, `ferias-api-graneros`, `dispositivos-graneros`
  (`BuscadorDePersonas.php:60`, `nro_documento` entero). Desde la ronda 2 el panel sanea sus opciones (RUN y el
  documento tal como lo devuelve `titularDocumento()`), pero un documento no RUN escrito de otra forma solo lo protege
  el buscador. Cada uno es un carril de su repo; el scaffold primero, para que los sistemas nuevos nazcan bien.
  Proponer en el plan de shared que el docblock de `BuscaTitulares::buscar()` exija la etiqueta enmascarada.
- **Vía 12, modal «Rectificar»** (`SolicitudResource.php:988-1003`, `valorActual()` `:1052-1065`): precarga el valor
  actual de cada campo que el adoptante declara en `camposRectificables()`. Si un adoptante declarara rectificable su
  columna de documento, saldría completo en el HTML del modal. Es necesario para rectificar, está detrás de
  `canResolver()` y de una rectificación abierta, y el comentario de `:980-984` dice que el RUT no es rectificable.
  Se deja anotado para el plan de shared (documentar en `TitularDeDatos::camposRectificables()` que el documento no va).
- **El `motivo` del verificador del adoptante** (`Solicitudes.php:76-78` interpola `$verificacion->evidencia['motivo']`
  en el aviso de identidad no verificada): lo escribe el `VerificadorIdentidad` de cada sistema. Si alguno pusiera el
  documento esperado en el motivo, saldría en el aviso. Revisar en los verificadores de los adoptantes.
- **Riesgo residual de la máscara.** `•••678-5` deja ver tres dígitos del cuerpo y el verificador: quedan 4-5
  dígitos ocultos. Desde la ronda 2 el alta limita los intentos (5 fallos en 15 minutos por funcionario y por
  titular) y los documentos de 6 caracteres significativos o menos se ocultan enteros. El tope vive en la caché de
  Laravel: con una caché por proceso (`array`) no vale entre workers de Octane. Lo avisa «Qué hacer al subir».
  Otras vías de verificación que el adoptante tenga fuera del panel no quedan cubiertas.
- **La vista del poder del representante** (`acreditacion_path`): el recurso solo tiene `index` y `create`
  (`SolicitudResource.php:1157-1163`), así que el documento que acredita la representación no se puede abrir desde el
  panel. Hay un worktree `laravel-muni-ui-arcop-acreditacion` en `feature/claude-arcop-ver-acreditacion` (`086519a`)
  para eso. Pendiente; no se toca aquí.
- **La transición de `comoSeBusca` hacia 0.24**: el camino sin la interfaz `DescribeComoSeBusca`
  (`SolicitudResource.php:298-325`, tests `PanelArcopTest.php:525-560`) se quita en 0.24, cuando todos los adoptantes
  estén en shared ≥ 1.27. Pendiente; no se toca.
- «Descargar el expediente» (`expediente()`): entrega el documento completo **a propósito** (derecho de acceso y
  portabilidad), detrás de `resolver_solicitud_arcop`.
- La observación de dev-68 sobre el disco `local` con `serve => true` en inventario: es del sistema, no del paquete.
- `README.md`, `docs/`, versión en `package.json`, etiqueta y republicación en los sistemas.

## Respuesta a la crítica

Crítica de Fable (claude-fable-5-2) del 2026-11-30 (`critica-plan.md`, `CRITICA: OBJECIONES`). Plan anterior respaldado
en `plan.v1-antes-de-critica.md`.

1. **`$D` dentro de las comillas simples (bloqueante).** Aplicada. La Tarea 2 y todas las verificaciones usan rutas
   literales; la regla está escrita al inicio del plan.
2. **`S`, `D` y `SESION` solo en el Paso 0.** Aplicada. Cada bloque define `S` (y `D` donde la usa fuera de las
   comillas); `sesion` va con su ruta literal.
3. **El marcador se tomaba antes de decidir.** Aplicada. Se separó en 0a (`estado` y precondiciones, sin tomar), la
   decisión y 0b (`tomar`). `sesion soltar .` está en toda salida por `bloqueo.md` posterior a 0b.
4. **Rojo sin verificar por máquina.** Aplicada. Se agregó `grep -E "Tests: +19 failed, 2 passed"` con
   `--colors=never`. El conteo lo verifiqué otra vez sobre `f9a15c7`: `19 failed, 2 passed (15 assertions)`.
5. **Cabecera del CHANGELOG ambigua.** Aplicada y endurecida. El bloque 0.23.2 completo es un archivo de aceptación con
   sha256 (`changelog-0.23.2.md`, construido desde la base `f9a15c7`). El chequeo exige igualdad exacta del bloque y que
   solo se borren las 3 líneas de la cabecera vieja.
6. **Suite sin criterio y `node_modules`.** Aplicada.
   - El Paso 0a exige `node_modules` y `.venv-a11y` reales, no enlaces, con `alpinejs` y `python`. Verifiqué que
     existen en el worktree como directorios. `node_modules/.bin/playwright` no existe: los bancos corren con
     `.venv-a11y/bin/python`.
   - Umbral numérico por máquina sobre `suite.log` y tope de 40 minutos.
7. **Verde solo sobre tres archivos.** Aplicada.
   - Agregué el `grep` de consumidores en `tests`, `demo` y `workbench` (este último sí existe: 7 archivos
     versionados). Sobre la base no hay otro consumidor; lo corrí en el worktree temporal con salida 0.
   - Corrí la suite completa con el arreglo sobre `f9a15c7`: `1631 passed (7811 assertions)`, 0 fallos; ese es el
     umbral de la verificación final.
8. **Falta el modal «Rectificar».** Aplicada. Va como vía 12 en la tabla y en «Fuera de alcance».
   - Verifiqué la afirmación de las vías 8 y 9 con `grep` en shared: ningún mensaje interpola el documento.
   - La excepción es el `motivo` del verificador del adoptante (`Solicitudes.php:76-78`), que quedó anotada.
9. **Cambio de API pública sin aviso.** Aplicada. «Qué hacer al subir» trae una viñeta nueva (dentro de
   `changelog-0.23.2.md`) que ofrece `DocumentoEnmascarado::de()`. El diagnóstico lo dice en «Cambio visible para el
   adoptante».
10. **El pre-commit reescribe sin fallar.** Verificada: `.githooks/pre-commit:32` hace `git add -- "$f"` tras Pint, así
    que la crítica tiene razón. Aplicada: se comprueba el sha256 de lo commiteado de los tres archivos copiados.
11. **Riesgo residual no declarado.** Aplicada. Quedó en «Fuera de alcance» como requisito de throttle o bitácora de
    intentos fallidos para los adoptantes.
12. **Menores.**
    - Comentario de la línea 190: corregido a `•`, que se había guardado como el carácter literal. El sha nuevo
      es `914a2705…`, y Pint pasa.
    - «Vía 3» en el test: renombrada a «Vía 4», como en la tabla.
    - `composer.json`: corregido a `require-dev` en «Decisión».

> Crítica del plan (29-nov): claude (claude-fable-5-2) con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

## Respuesta a la revisión de Codex

Revisión completa de Codex del 30-nov (`/home/cesar/ai-worktrees/dev26/codex-completa-arcop-enmascara-documento.md`,
`VEREDICTO: CAMBIOS`) sobre `f6b27d6` y `596c412`. Plan anterior respaldado en `plan.v2-antes-de-ronda2.md`.

1. **ALTA: las opciones del buscador pasaban sin filtrar.** Aplicada en la Tarea 3.
   - `buscarTitulares()` sanea cada opción con `EtiquetaSaneada`: el documento del titular y todo lo que tenga forma
     de RUN. También se sanean el aviso con el motivo del verificador y los avisos de las acciones.
   - Rojo demostrado con el fixture real `BuscadorDeVecinos`, sin tocarlo, y por la misma llamada del navegador
     (`getSearchResultsForJs`).
   - `PanelArcopTest.php:156` deja de aprobar la exposición.
   - El límite (documento extranjero escrito de otra forma) queda en el código y en el CHANGELOG, y «Qué hacer al
     subir» exige la etiqueta ya enmascarada.
2. **MEDIA: documentos cortos y credencial sin tope.** Aplicada en la Tarea 3.
   - (a) Con 6 caracteres significativos o menos, `•••`, medidos sobre el último bloque. Así un padrón con rótulo
     (`'Padrón 54321'`) también queda oculto, cosa que un umbral sobre el texto entero no lograba.
   - (b) `RateLimiter`, 5 fallos en 15 minutos por funcionario y por titular, verificado antes de llamar al
     verificador (no sirve de oráculo). El aviso es idéntico para los dos topes, y la bitácora registra
     `identidad.verificacion_fallida` y `identidad.verificacion_bloqueada` sin lo tipeado. Sigue el patrón del ingreso
     de inventario-graneros.
   - Rojo 28/24 y verde 83 demostrados. Suite completa: 1662 passed.

PLAN_LISTO
