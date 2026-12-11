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
  (`BuscadorDePersonas.php:60`, `nro_documento` entero). Mismo vector que este plan cierra. Cada uno es un carril de su
  repo; el scaffold primero, para que los sistemas nuevos nazcan bien.
- **Vía 12, modal «Rectificar»** (`SolicitudResource.php:988-1003`, `valorActual()` `:1052-1065`): precarga el valor
  actual de cada campo que el adoptante declara en `camposRectificables()`. Si un adoptante declarara rectificable su
  columna de documento, saldría completo en el HTML del modal. Es necesario para rectificar, está detrás de
  `canResolver()` y de una rectificación abierta, y el comentario de `:980-984` dice que el RUT no es rectificable.
  Se deja anotado para el plan de shared (documentar en `TitularDeDatos::camposRectificables()` que el documento no va).
- **El `motivo` del verificador del adoptante** (`Solicitudes.php:76-78` interpola `$verificacion->evidencia['motivo']`
  en el aviso de identidad no verificada): lo escribe el `VerificadorIdentidad` de cada sistema. Si alguno pusiera el
  documento esperado en el motivo, saldría en el aviso. Revisar en los verificadores de los adoptantes.
- **Riesgo residual de la máscara.** `•••678-5` deja ver tres dígitos del cuerpo y el verificador. Eso reduce lo que
  hay que adivinar si el `VerificadorIdentidad` del adoptante no limita intentos. Requisito para los adoptantes: throttle
  o bitácora de intentos fallidos en el alta. Documentos de tres caracteres o menos se ocultan enteros; uno de 4 a 6
  caracteres deja ver 3 (mismo criterio que inventario). Si un adoptante usa padrones cortos, conviene endurecer la
  regla en el plan de shared.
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

PLAN_LISTO
