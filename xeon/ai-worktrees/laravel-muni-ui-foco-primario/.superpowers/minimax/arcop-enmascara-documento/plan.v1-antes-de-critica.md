# Plan: el panel ARCOP no muestra el documento completo del titular (0.23.2, Seguridad)

Repo: `laravel-muni-ui`, worktree `/home/cesar/ai-worktrees/laravel-muni-ui-foco-primario`, rama
`bugfix/claude-foco-boton-primario-20261130` (la misma de la 0.23.2). Zona sensible: identidad y datos personales
(Ley 21.719). Sin push, PR, merge ni etiqueta.

**Se construye después de que termine el carril `foco-barra-lateral`** (mismo worktree). Precondición dura en la
Tarea 1, paso 0.

## Diagnóstico

Rutas y líneas sobre `HEAD` = `f9a15c7` de la rama (leídas con `git show HEAD:<ruta>`), shared `v1.27.0`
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
| 8 | Modales de acción («Tomar», «Resolver», «Rectificar», «Suprimir») | `modalDescription` usa `advertenciaSeparacionDeFunciones()` y `PreviaDeSupresion::antesDeSuprimir()`; los mensajes de shared no interpolan el documento (`grep` sobre `Solicitudes.php`, `Supresiones.php`, `Ciclo/*.php`) | No |
| 9 | Avisos del alta (`CreateSolicitud::rechazar()`) | Títulos fijos + mensaje de la excepción del módulo; ninguna interpola el documento | No |
| 10 | Bitácora y `activity_log` | dev-68 buscó el RUN en cinco formas y sus hashes: ausente | No |
| 11 | «Descargar el expediente» | `expediente()` (`:924-947`) → `ExportacionDeDatos::paraSolicitud()` (shared `:88`, `'documento' => titularDocumento()`) | **Sí, a propósito**: es la entrega de los datos al titular (acceso y portabilidad), detrás de `resolver_solicitud_arcop`. No se toca |

### `titularDocumento()` tiene que seguir completo (confirmado con `grep` en shared)

- `src/Privacidad/ExportacionDeDatos.php:88` — el expediente que se entrega al titular.
- `src/Privacidad/Supresiones.php:253` — el documento que viaja a `PropagaSupresion` (maestro de personas).
- `src/Privacidad/AplicarRetencion.php:187` — idem en la retención.
- `Supresiones.php:447` y `AplicarRetencion.php:374` — `clave()` en memoria para titulares que no son `Model`.

Por eso la máscara va **en la capa de presentación**, nunca en el contrato.

### Otros consumidores de `EtiquetaDeTitular` (no hay `::para`: los métodos son `de()` y `deLaSolicitud()`)

- muni-ui: solo `SolicitudResource.php:359` (`de`) y `:1154` (`deLaSolicitud`). `:1143` usa `estaAnonimizada` (sin documento).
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
de shared (sirve con la `^1.27` que ya exige `composer.json`). El plan de shared queda propuesto en «Fuera de alcance».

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

### Rojo y verde demostrados por el arquitecto (2026-11-30)

Worktree temporal `~/ai-worktrees/_tmp-arcop-mascara` (`git worktree add --detach` sobre `cc58f37`, `vendor/` copiado
con `cp -a`), ya quitado:

- **Rojo** con los dos archivos de aceptación y sin el arreglo:
  `vendor/bin/pest tests/DocumentoDelTitularEnmascaradoTest.php` → `Tests: 19 failed, 2 passed`. Fallan los 14 casos de
  la máscara (`DocumentoEnmascarado` no existe), las dos etiquetas (`'Rocío Paredes — 12.345.678-5'`), «sin documento»
  (`'Rocío Paredes ()'`) y las dos pruebas de lo que recibe el navegador
  (`Expecting '<div wire:key=…' not to contain '12.345.678'` en el listado y `'<div wire:id=…' not to contain
  '12.345.678'` en el alta). Pasan la de anonimizado/huérfano y la de búsqueda global (son guardas).
- **Verde** con el arreglo de las Tareas 1 y 2 aplicado tal cual está escrito abajo:
  `vendor/bin/pest tests/DocumentoDelTitularEnmascaradoTest.php tests/PanelArcopTest.php
  tests/ArchivosDePruebaIndependientesTest.php --fail-on-skipped` → `Tests: 52 passed (156 assertions)`.
  `phpstan analyse --memory-limit=2G` → `[OK] No errors`. `pint --test` sobre los cinco PHP → `passed` (los archivos
  de aceptación ya están en la forma de Pint). `red-team-fuzzer --base HEAD .` → 0 (`0 ALTO, 0 MEDIO`, 5 archivos);
  `universal-pattern-detector --base HEAD --with-semgrep .` → 0.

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
14578d66fa8063ad5a0ef5809261d90236ce9e52496b2af149ac898c5e3c01b7  tests/DocumentoDelTitularEnmascaradoTest.php
398c18b6292a2045689cb2e65e06ce00020abffd6cdebbdb83948f2f4c36fa2f  tests/Fixtures/VecinoConRun.php
c27566ea107aca3cf0c7cf0890be94e83ce55cf031ce6f0552cf3ead2e04f9d0  src/Filament/Privacidad/DocumentoEnmascarado.php
```

Si un test de aceptación resulta imposible de cumplir, se escribe `bloqueo.md` con la salida literal y se
re-planifica; no se ajusta el test.

### El test (escrito primero)

Es `aceptacion/DocumentoDelTitularEnmascaradoTest.php`, completo. Qué prueba, por vía:

- La máscara: un `dataset` de 14 casos con la tabla del diagnóstico (`DocumentoEnmascarado::de()`).
- **Vía 1, listado.** `SolicitudResource::etiquetaTitular()` = `'Rocío Paredes (•••678-5)'`. `livewire(ListSolicitudes)`:
  ni `html()` ni `json_encode(getData())` contienen `12.345.678`, `12345678`, `345.678` ni `345678`, y el HTML contiene
  `Rocío Paredes (•••678-5)`. Titular sin documento → `'Rocío Paredes (sin documento)'`. Anonimizado y huérfano no
  cambian y el listado no truena.
- **Vía 2, alta.** `etiquetaDeTitular()` = `'Rocío Paredes — •••678-5'` (y `null` → `null`). `livewire(CreateSolicitud)`
  con un buscador de prueba y `fillForm(['titular_id' => …])`: ni el HTML ni el estado contienen el cuerpo del RUN, y
  el HTML contiene `678-5` (el `•` viaja escapado por `Js::from()`).
- **Vía 4, búsqueda global.** `SolicitudResource::getGloballySearchableAttributes()` = `[]`.

El fixture `VecinoConRun` extiende `Vecino` (misma tabla, el RUN en la columna `padron`) y devuelve el RUN tal cual en
`titularDocumento()`: no hacen falta migraciones nuevas. Los helpers del test tienen nombres propios
(`titularConRun`, `solicitudDeTitularConRun`, `buscadorDeTitularesConRun`, `loQueRecibeElNavegador`): ninguno pisa
ni llama funciones de `PanelArcopTest.php` (`ArchivosDePruebaIndependientesTest`).

### Paso 0: precondiciones

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
D=.superpowers/minimax/arcop-enmascara-documento
SESION=/home/cesar/Dev/scripts/sesion
test -x "$SESION" || { echo "ABORTA: $SESION no es ejecutable"; exit 1; }
"$SESION" estado .
"$SESION" tomar . "arcop-enmascara-documento: documento del titular enmascarado en el panel ARCOP (0.23.2)"
git -c core.fsmonitor= status --short > $D/status-inicial.txt
git -c core.fsmonitor= rev-parse HEAD > $D/base-sha.txt
bash $S/verificar.sh arcop-enmascara-documento 1 'test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all)"'
bash $S/verificar.sh arcop-enmascara-documento 1 'test "$(git -c core.fsmonitor= branch --show-current)" = bugfix/claude-foco-boton-primario-20261130'
bash $S/verificar.sh arcop-enmascara-documento 1 'test "$(composer show filament/filament --format=json | jq -r ".versions[0]")" = v5.12.2 && test "$(composer show muni-graneros/laravel-muni-shared --format=json | jq -r ".versions[0]")" = v1.27.0'
```

- Si `sesion estado` muestra un marcador ajeno vivo (el carril `foco-barra-lateral` u otro), o el árbol no está
  limpio, **no se empieza**: `bloqueo.md` con la salida. El otro carril tiene que haber terminado y commiteado.
- Si Filament o shared no son esas versiones, `bloqueo.md` con la versión encontrada (las líneas del vendor citadas
  son de 5.12.2). No se instala ni se actualiza nada.

### Paso 1: rojo

```bash
cp $D/aceptacion/DocumentoDelTitularEnmascaradoTest.php tests/DocumentoDelTitularEnmascaradoTest.php
cp $D/aceptacion/VecinoConRun.php tests/Fixtures/VecinoConRun.php
bash $S/verificar.sh arcop-enmascara-documento 1 'printf "%s  %s\n" 14578d66fa8063ad5a0ef5809261d90236ce9e52496b2af149ac898c5e3c01b7 tests/DocumentoDelTitularEnmascaradoTest.php 398c18b6292a2045689cb2e65e06ce00020abffd6cdebbdb83948f2f4c36fa2f tests/Fixtures/VecinoConRun.php | sha256sum -c -'
bash $S/verificar.sh arcop-enmascara-documento 1 --rojo '~/bin/carga-segura arcop-mascara-rojo -- vendor/bin/pest tests/DocumentoDelTitularEnmascaradoTest.php --fail-on-skipped'
```

Salida esperada del rojo: `Tests: 19 failed, 2 passed`, con los motivos del diagnóstico. Si el rojo no falla, o falla
por otra causa (un error de arranque, una tabla inexistente), se detiene la tarea con `bloqueo.md`.

### Paso 2: verde — el arreglo mínimo

1. `cp $D/aceptacion/DocumentoEnmascarado.php src/Filament/Privacidad/DocumentoEnmascarado.php`
   (clase `final`, `public const SIN_DOCUMENTO`, `public static function de(?string $documento): string`).

2. En `src/Filament/Privacidad/SolicitudResource.php`, reemplazar **exactamente** este bloque (`:352-360` hoy):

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

3. En el mismo archivo, reemplazar **exactamente** (`:1152-1155` hoy):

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
bash $S/verificar.sh arcop-enmascara-documento 1 'printf "%s  %s\n" c27566ea107aca3cf0c7cf0890be94e83ce55cf031ce6f0552cf3ead2e04f9d0 src/Filament/Privacidad/DocumentoEnmascarado.php | sha256sum -c -'
bash $S/verificar.sh arcop-enmascara-documento 1 '~/bin/carga-segura arcop-mascara-verde -- vendor/bin/pest tests/DocumentoDelTitularEnmascaradoTest.php tests/PanelArcopTest.php tests/ArchivosDePruebaIndependientesTest.php --fail-on-skipped'
bash $S/verificar.sh arcop-enmascara-documento 1 '! grep -rn "EtiquetaDeTitular::de(" src'
bash $S/verificar.sh arcop-enmascara-documento 1 '~/bin/carga-segura arcop-mascara-stan -- vendor/bin/phpstan analyse --no-progress --memory-limit=2G'
bash $S/verificar.sh arcop-enmascara-documento 1 'php vendor/bin/pint --test src/Filament/Privacidad/DocumentoEnmascarado.php src/Filament/Privacidad/SolicitudResource.php tests/DocumentoDelTitularEnmascaradoTest.php tests/Fixtures/VecinoConRun.php tests/PanelArcopTest.php'
```

Salida esperada: `sha256sum` `OK`; Pest `Tests: 52 passed` sin *skipped* (21 del test nuevo + los de `PanelArcopTest`
+ 3 del candado de archivos); ningún `EtiquetaDeTitular::de(` en `src/`; PHPStan `[OK] No errors`; Pint `passed`.

### Paso 3: commit

```bash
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
```

Sin `Co-Authored-By` ni ninguna atribución a una IA. Sin `--no-verify`: el pre-commit del repo corre Pint; si cambia
algún archivo, el commit falla, se vuelve a correr el paso 2 completo y se commitea de nuevo. Si Pint cambia uno de
los tres archivos copiados (su sha deja de calzar), **no** se acepta el cambio: `bloqueo.md` con el diff (el
arquitecto ya los dejó en la forma de Pint, así que no debería pasar).

### Criterios de aceptación

- Los 21 tests de `tests/DocumentoDelTitularEnmascaradoTest.php` pasan con `--fail-on-skipped`.
- Los tres archivos copiados tienen los sha256 de arriba.
- `SolicitudResource.php` solo cambia en `etiquetaDeTitular()` (con su docblock) y `etiquetaTitular()`.
- `PanelArcopTest.php` solo cambia en la línea 143, y todo el archivo sigue en verde.
- `titularDocumento()`, el contrato `TitularDeDatos`, `expediente()` y shared no se tocan.

## Tarea 2: CHANGELOG 0.23.2, sección «Seguridad»

### Archivo

- `CHANGELOG.md`, nada más. Solo dentro del bloque `## [Sin publicar]` (la 0.23.2). No tocar las entradas que ya
  escribieron los carriles `foco-boton-primario` y `foco-barra-lateral`, ni `README.md` ni `docs/`.

### Cambio exacto (por texto ancla, no por número de línea: otro carril ya movió las líneas)

1. En el párrafo de cabecera del bloque `## [Sin publicar]`, reemplazar la frase exacta
   `Solo cambia el tema del panel: **los sistemas` por `En el tema del panel, **los sistemas`.
2. En el mismo párrafo, reemplazar la frase exacta `No toca PHP, Blade ni dependencias.` por
   `Además enmascara el documento del titular en el panel ARCOP (PHP, ver «Seguridad»): eso no exige republicar
   nada. No toca Blade ni dependencias.` (mismo ajuste de línea a ~115 columnas que el resto del archivo).
3. Insertar **exactamente** el contenido de `$D/aceptacion/changelog-seguridad.md` (sha256
   `06682b14d1f9d931493f46ae347917c3e0c6d98091794bce2e1ef73aab34ab81`, termina en una línea en blanco)
   **inmediatamente antes** de la **primera** línea `### Qué hacer al subir` del archivo (la del bloque
   `## [Sin publicar]`).

Cada ancla tiene que aparecer **exactamente una vez** en el bloque `## [Sin publicar]`; si no, `bloqueo.md` con
`grep -n` de lo encontrado. Es lo que ocurre si otro carril reescribió el párrafo: no se improvisa otro texto.

```bash
bash $S/verificar.sh arcop-enmascara-documento 2 'printf "%s  %s\n" 06682b14d1f9d931493f46ae347917c3e0c6d98091794bce2e1ef73aab34ab81 $D/aceptacion/changelog-seguridad.md | sha256sum -c -'
bash $S/verificar.sh arcop-enmascara-documento 2 'python3 -I -c "import sys; c=open(\"CHANGELOG.md\",encoding=\"utf-8\").read(); s=open(sys.argv[1],encoding=\"utf-8\").read(); b=c.split(\"\n## [0.23.1]\")[0]; assert c.count(s)==1 and s in b, \"falta la sección\"; assert b.index(s) < b.index(\"### Qué hacer al subir\"), \"orden\"; assert \"No toca PHP\" not in b and \"Solo cambia el tema del panel\" not in b, \"cabecera\"; print(\"ok\")" $D/aceptacion/changelog-seguridad.md'
bash $S/verificar.sh arcop-enmascara-documento 2 'test "$(git -c core.fsmonitor= status --porcelain | cut -c4-)" = "CHANGELOG.md"'
git -c core.fsmonitor= commit --only -m "docs(changelog): 0.23.2 enmascara el documento del titular en el panel ARCOP" -- CHANGELOG.md
bash $S/verificar.sh arcop-enmascara-documento 2 'test -z "$(git -c core.fsmonitor= status --porcelain)"'
```

Salida esperada: `OK`, `ok` y los dos `test` en 0.

## Verificación final

```bash
bash $S/verificar.sh arcop-enmascara-documento final 'command -v red-team-fuzzer && command -v universal-pattern-detector'
bash $S/verificar.sh arcop-enmascara-documento final 'test "$(git -c core.fsmonitor= diff --name-only "$(cat .superpowers/minimax/arcop-enmascara-documento/base-sha.txt)" HEAD | LC_ALL=C sort | tr "\n" " ")" = "CHANGELOG.md src/Filament/Privacidad/DocumentoEnmascarado.php src/Filament/Privacidad/SolicitudResource.php tests/DocumentoDelTitularEnmascaradoTest.php tests/Fixtures/VecinoConRun.php tests/PanelArcopTest.php "'
bash $S/verificar.sh arcop-enmascara-documento final '~/bin/carga-segura arcop-mascara-stan-final -- vendor/bin/phpstan analyse --no-progress --memory-limit=2G'
bash $S/verificar.sh arcop-enmascara-documento final 'php vendor/bin/pint --test'
```

**La suite completa va desacoplada**, porque tarda más (~16 min) que el tope de los procesos en segundo plano del
constructor:

```bash
SUITE='~/bin/carga-segura arcop-mascara-pest -- vendor/bin/pest --exclude-filter="en Chromium y Firefox: salto" --fail-on-skipped --display-skipped'
setsid nohup bash "$S/verificar.sh" arcop-enmascara-documento final "$SUITE" > $D/suite.log 2>&1 &
```

Se espera su fin mirando `suite.log` cada 2 minutos, sin lanzar otra copia. Si queda un `inicio` sin `fin` en
`verificacion.txt`, `bloqueo.md` y se para.

Línea base: la suite de `origin/develop` daba `1 failed, 1600 passed`; con la 0.23.2 del foco del botón, `1606 passed`
excluyendo el preexistente (`PlantillaDePantallaTest` › «en Chromium y Firefox: salto», Shift+Tab en Firefox, banco
`plantilla-pantalla`, que este plan no toca). El carril `foco-barra-lateral` agregó sus tests; este plan agrega 21.
Lo exigido: **0 failed**, ningún *skipped*, y `passed` ≥ 1606 + 21. Si **otro** test falla, se diagnostica; no se
excluye.

Después de que la suite termine en verde:

```bash
bash $S/verificar.sh arcop-enmascara-documento final 'git -c core.fsmonitor= status --short > .superpowers/minimax/arcop-enmascara-documento/status-final.txt; diff .superpowers/minimax/arcop-enmascara-documento/status-inicial.txt .superpowers/minimax/arcop-enmascara-documento/status-final.txt'
bash $S/verificar.sh arcop-enmascara-documento final 'test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all)"'
bash $S/verificar.sh arcop-enmascara-documento final 'red-team-fuzzer --base "$(cat .superpowers/minimax/arcop-enmascara-documento/base-sha.txt)" . > /dev/null'
bash $S/verificar.sh arcop-enmascara-documento final 'universal-pattern-detector --base "$(cat .superpowers/minimax/arcop-enmascara-documento/base-sha.txt)" --with-semgrep . > /dev/null'
/home/cesar/Dev/scripts/sesion soltar .
```

Los escáneres van con el árbol limpio y con `--base` = el sha anotado al empezar: analizan exactamente los seis
archivos de este plan. Si uno sale 1, se corre a mano para ver el hallazgo y se corrige (no se silencia).

### Reglas de los carriles anteriores (valen en todo el plan)

- Nada de `exec()`, `shell_exec()`, `system()`, `passthru()` ni backticks en PHP: si hiciera falta un proceso, va con
  `Symfony\Component\Process\Process` y los argumentos en arreglo. (Este plan no lanza procesos desde PHP.)
- Nada de `--no-verify` en ningún `git commit`.
- Los archivos de aceptación se comprueban con el sha256 de su forma Pint (los de arriba).
- Nada de `HEAD~1` ni `HEAD~1 HEAD` como rango: el rango es `base-sha.txt..HEAD`.
- Prohibido: comandos que nombren `.env`; `rm -rf` o `mv` sobre `vendor/`; exportar o cambiar variables `CARGA_*`;
  `git add -A`/`git add .`; `--dirty` en Pint; enlaces simbólicos de `vendor` hacia fuera del worktree;
  `composer update`/`require`; push, PR, merge o tag.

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
- **La vista del poder del representante** (`acreditacion_path`): el recurso solo tiene `index` y `create`
  (`SolicitudResource.php:1157-1163`), así que el documento que acredita la representación no se puede abrir desde el
  panel. Hay un worktree `laravel-muni-ui-arcop-acreditacion` en `feature/claude-arcop-ver-acreditacion` (`086519a`)
  para eso. Pendiente; no se toca aquí.
- **La transición de `comoSeBusca` hacia 0.24**: el camino sin la interfaz `DescribeComoSeBusca`
  (`SolicitudResource.php:298-325`, tests `PanelArcopTest.php:525-560`) se quita en 0.24, cuando todos los adoptantes
  estén en shared ≥ 1.27. Pendiente; no se toca.
- «Descargar el expediente» (`expediente()`): entrega el documento completo **a propósito** (derecho de acceso y
  portabilidad), detrás de `resolver_solicitud_arcop`.
- Documentos de tres caracteres o menos se ocultan enteros; uno de 4 a 6 caracteres deja ver 3 (mismo criterio que
  inventario). Si un adoptante usa padrones cortos, conviene endurecer la regla en el plan de shared.
- La observación de dev-68 sobre el disco `local` con `serve => true` en inventario: es del sistema, no del paquete.
- `README.md`, `docs/`, versión en `package.json`, etiqueta y republicación en los sistemas.

PLAN_LISTO
