# Plan: Seguridad — denuncia ciudadana: fotos desde el teléfono, callejero en producción, OSRM sin destinos y selector de tipo

Slug: `denuncia-fotos-y-callejero`. Base: `<<BASE>>` = la punta de `release/claude-integracion-3-20261117` (al escribir este plan, `b9b86651`). Se construye en una rama nueva que parte de ese commit. El diagnóstico se leyó en `/tmp/ai-worktrees/seguridad-integracion-3`: si al partir de `<<BASE>>` una línea citada se movió, manda el contenido citado, no el número.

Origen: prueba en terreno del 18-nov-2026, en producción. Cuatro problemas: (1) las fotos de la denuncia tomadas con la cámara de Android se rechazan; (2) el autocompletado de dirección no sugiere nada; (3) OSRM contesta 400 al sugerir patrullas; (4) el selector de «¿Qué está pasando?» es poco amigable en el teléfono (nota del dueño con captura a 360 px).

## Diagnóstico

### A. Fotos de la denuncia desde la cámara de Android

- `resources/js/publico/components/denuncia/FotosDelHecho.tsx:5` fija `TIPOS = ['image/jpeg', 'image/png', 'image/webp']`; `:98` los pone en `accept`; `:52` descarta toda foto cuyo `file.type` no esté en esa lista. Un `file.type` vacío (pasa con algunos selectores de Android y con archivos sin extensión conocida) se descarta con «no es una foto JPG, PNG o WEBP». No hay ninguna reducción en el cliente: viaja el original de la cámara. `:58` corta a `maximoMb` (8 MB).
- El servidor: `app/Http/Requests/RegistrarDenunciaRequest.php:147-148` (`max:` 3 fotos, `max:8192` KB por foto, y la regla `fotoValida()`), que llama a `FotoDeTerreno::prepararSubida()` (`:187`).
- `app/Services/Terreno/FotoDeTerreno.php:135`: `MAXIMO_PIXELES_PUBLICO = 12_000_000`. La comparación está en `:356` (`if ($maximoPixeles < $dimensiones[0] * $dimensiones[1])`): rechaza todo lo que pase de 12 000 000 exactos. Una foto de 4080×3072 (la cámara principal de muchos Android: 12 533 760 píxeles) se rechaza con «La foto es demasiado grande: sácala de nuevo con menos resolución.» (`:277`). El comentario de `:124-134` suponía 4000×3000.
- El panel y terreno ya decodifican hasta 16 MP en los mismos workers (`FotoDeTerreno::MAXIMO_PIXELES = 16_000_000`, `:121`): subir el tope público a 16 MP no abre una clase de costo nueva. La defensa contra bombas de descompresión no cambia: el tope se mira en la cabecera (`getimagesizefromstring()`, `:350`) antes de pedirle memoria a GD, y sigue el limitador `denuncia-con-fotos` por IP.
- HEIC: el servidor no lo acepta (`tipoReal()` sólo reconoce JPG, PNG y WEBP) y GD no lo decodifica. No se agrega: si el navegador puede leer la foto, la convierte a JPG al reducirla; si no puede, se le dice al vecino en texto.
- El formulario sin JavaScript (`resources/views/denuncia/partials/formulario-sin-javascript.blade.php:125`) no reduce nada: depende sólo del tope del servidor. `tests/Feature/Publico/FotosEnLaDenunciaTest.php:208` cobra su `accept` actual: **no se toca**.
- Tests que cobran el tope de 12 MP y hay que actualizar: `tests/Feature/Publico/FotosDeLaDenunciaSinDobleDecodificacionTest.php:30` (comentario) y `:96-106` (el caso «13 MP se rechaza», con un PNG que declara 4000×3250). Tests del componente que hoy son síncronos y pasan a esperar: `resources/js/publico/components/denuncia/FotosDelHecho.test.tsx` (entero) y `Formulario.test.tsx:250-257`.

### B. El autocompletado de dirección no sugiere nada

- La tabla `calles` de producción tiene 0 filas (confirmado por el dueño). Sólo se llena con `php artisan calles:importar <archivo>` (`app/Console/Commands/ImportarCalles.php:21`, argumento obligatorio), y el archivo lo genera `docker/teselas/preparar-teselas.sh:53-55` en `docker/teselas/data/calles.geojson`, que está ignorado por git (`.gitignore:137`) y no existe en el servidor. Ningún paso del despliegue llama a `calles:importar`: `.github/workflows/imagen.yml:821-824` sólo siembra `RolesSeeder`, `TiposIncidenteSeeder`, `ProcedimientosSeeder` y `OnboardingToursSeeder`; `docker/docker-entrypoint.prod.sh:59-92` tampoco.
- Ese GeoJSON además sale del recorte por caja de `docker/osrm/preparar-datos.sh` (`BBOX="-70.90,-34.20,-70.60,-33.95"`), que incluye calles de comunas vecinas, y pesa 6,2 MB (`docs/DESPLIEGUE.md:1750`).
- `database/` SÍ entra en la imagen (`Dockerfile:187` `COPY . .`; `.dockerignore` no excluye `database`). Un archivo versionado en `database/data/` llega a producción sin tocar la imagen.
- `calles:importar` ya es idempotente (`updateOrCreate` por `nombre_norm`, `ImportarCalles.php:75-87`) y `tests/Feature/CallejeroTest.php:39-45` lo cobra.
- El combobox público (`resources/js/publico/components/denuncia/Callejero.tsx:73-81`) queda mudo si el servidor contesta lista vacía, un error o no contesta: no dice nada y el vecino no sabe si debe seguir esperando.
- `app:preflight-despliegue` (`app/Console/Commands/PreflightDespliegue.php:79-91`) no mira la tabla `calles`. Tiene el mecanismo de AVISO que no bloquea (`avisar()`, `:306-311`). `tests/Feature/Console/PreflightDespliegueTest.php:199-236` afirma `'1 aviso'` y `not->toContain('aviso(s)')` con la tabla vacía: al agregar el aviso del callejero hay que sembrar una calle en su `beforeEach` (`:57-77`).
- Panel Filament: `app/Filament/Resources/Incidentes/Schemas/IncidenteForm.php:138-162`. «Dirección» es un `TextInput` con `->live(debounce: 400)` y `->datalist(...)`: cada pausa al teclear hace una ida y vuelta completa de Livewire que re-renderiza el formulario, y la lista nativa `<datalist>` en Chrome de Android se cierra o no aparece al re-renderizarse el campo. API verificada en el paquete instalado (`filament/forms` v5.11.3): `Select::searchable()` (`vendor/filament/forms/src/Components/Select.php:512`), `::getSearchResultsUsing()` (`:495`), `::getOptionLabelUsing()` (`:474`), `::getSearchResults(string $search): array` (`:718`), `searchDebounce()`, `searchPrompt()` y `noSearchResultsMessage()` (`vendor/filament/forms/src/Components/Concerns/CanBeSearchable.php:40-61`). Un `Select` sin `options()` ni `getOptionLabelUsing()` lanza `LogicException` al validar (`Select.php:1821-1823`), y si la etiqueta de la opción elegida vuelve vacía, la validación la rechaza (`:1833-1837`).
- Datos: la consulta Overpass de la Tarea 5 se ensayó el 18-nov-2026 desde la máquina de desarrollo: 566 tramos con nombre, 328 nombres distintos, todos dentro de la comuna (latitud −34,138 a −34,024; longitud −70,787 a −70,670); reducido a 5 decimales pesa ~144 KB. `overpass-api.de` responde 406 si la petición no lleva `User-Agent`.

### C. OSRM contesta 400

- El mensaje del log («OSRM no respondió; se degrada a distancia en línea recta») sale sólo de `app/Services/Despacho/ProximidadResiliente.php:36`, que envuelve a `app/Services/Despacho/OsrmProximidad.php`. El «código 400» es el estado HTTP que `->throw()` (`OsrmProximidad.php:57`) pone en la excepción.
- `OsrmProximidad::masCercanas()` descarta los turnos sin posición (`:41-44`) y arma la URL con el incidente primero (`:46-49`, orden `lng,lat`: correcto). **Si no queda ningún turno con posición, la URL lleva UNA sola coordenada**, y el servicio `table` de OSRM exige al menos dos: contesta 400. Es el caso del reporte: una patrulla recién abierta todavía no reporta posición (`Vehiculo::tienePosicion()`, `app/Models/Vehiculo.php:157-160`) o está «sin señal».
- Quién llama con la lista vacía: `app/Support/Despacho/OpcionesDeDespacho.php:59-62` (`paraElSelector()`), que pasa `self::conSenal($disponibles)` sin comprobar que quede alguien. Lo evalúan `IncidentesTable.php:689` y `:738`, `MapaOperativo.php:249` y `AccionesDeSalaController.php:104`: de ahí las tres líneas seguidas. `leyenda()` (`:131-133`) sí corta antes. Un incidente SIN coordenadas no llega a OSRM por este camino (`:59` lo corta): el 400 lo produjo un incidente con coordenadas mientras ninguna patrulla tenía posición utilizable. No se pudo leer el log de producción; esta es la única forma en que el código arma una petición inválida.
- Defensa adicional: nada impide que un origen o un móvil lleguen como `0,0` (un GPS sin fijar) o fuera de rango; hoy viajarían a OSRM.
- Tests existentes: `tests/Unit/OsrmProximidadTest.php` (4 casos, ninguno sin turnos) y `tests/Unit/ProximidadResilienteTest.php`. El ayudante `turnoEnPosicion(?float $lat, ?float $lng, string $codigo)` está en `tests/Pest.php:139-150`.

### D. Selector de «¿Qué está pasando?»

- React: `resources/js/publico/components/denuncia/Formulario.tsx:316-347`. Un `<select>` nativo con `<optgroup>` por grupo (`:333-344`) y, debajo, sólo la ayuda del tipo elegido (`:346`). En Android el `<select>` nativo dibuja los `<optgroup>` sin separación: los títulos de grupo se confunden con opciones.
- Blade sin JavaScript: `resources/views/denuncia/partials/formulario-sin-javascript.blade.php:31-47` (el mismo `<select>` con `<optgroup>`) y `:49-58`: una lista `<dl>` SIEMPRE visible con el nombre y la ayuda de todos los tipos. Esa es la lista larga de la captura.
- El catálogo sembrado trae 10 tipos en varios grupos (`database/seeders/TiposIncidenteSeeder.php`), todos con `ayuda`.
- El valor que viaja es `tipo_incidente_id` como cadena (`Formulario.tsx:324`, `evento.target.value`), y `Formulario.test.tsx:192` lo cobra (`toBe('2')`). No cambia.
- El foco del primer error usa `refs.current.tipo_incidente_id` (`Formulario.tsx:147-150`, `:214-221`).
- Qué depende del `<select>` y hay que actualizar: `Formulario.test.tsx:88-89` (`completarConDatosValidos()`), `:178-195` (el caso del catálogo); `tests/Feature/ParidadDeLosDosCaminosDeDenunciaTest.php:216-220` (lista de archivos donde busca los `name=`); `e2e/tests/publico-accesibilidad.spec.ts:660-664`, `:776-794` y `:863`. El guion de demostración `demo/guiones/c09b-todos-los-avisos.mjs:123-143` también usa `selectOption` sobre ese campo: queda fuera de este plan (ver «Fuera de alcance»).
- No hay `@testing-library/user-event` instalado (`package.json`): los tests de Vitest usan `fireEvent`. jsdom no emula que Espacio o las flechas activen un radio; eso lo hace el navegador con radios nativos del mismo `name`, y lo cobra el E2E.

### E. Decisiones de este plan

1. **Tope público de píxeles: 16 MP**, igual al de terreno y panel. Admite 4080×3072 y 4608×3456; una foto de 48–50 MP en modo «alta resolución» se sigue rechazando por la cabecera (en React no llega a ese punto: se reduce antes).
2. **La foto se reduce en el navegador** antes de subir: `createImageBitmap(foto, { imageOrientation: 'from-image' })` (respeta la orientación EXIF) → `<canvas>` con lado mayor 2000 px → JPEG calidad 0,85. No usa `blob:` ni miniaturas (la CSP no cambia). Si el navegador no puede (no existe `createImageBitmap`, falla el lienzo o no puede leer el archivo), se sube el original siempre que su CONTENIDO sea JPG, PNG o WEBP (los primeros bytes, no `file.type`). Una foto que ya mide 2000 px o menos y es JPG/PNG/WEBP no se toca.
3. **El selector acepta `image/*` y no lleva `capture`**: el vecino elige cámara o galería. El Blade sin JavaScript no cambia.
4. **Mientras se preparan las fotos, «Enviar aviso» queda deshabilitado** («Preparando las fotos…»): si no, un envío rápido saldría sin fotos y sin avisar.
5. **Callejero versionado**: `database/data/calles-graneros.geojson`, sólo `name`, `highway` y la geometría a 5 decimales de las calles con nombre de la comuna de Graneros (límite administrativo de OSM, no una caja), con atribución ODbL dentro del archivo. Lo descarga `docker/teselas/descargar-callejero.mjs` (Node, sin dependencias) desde Overpass.
6. **`calles:importar` sin argumento importa el archivo versionado**, y el despliegue lo llama después de los seeders (`imagen.yml`). Si falla, el despliegue NO se cae: deja un `::warning::`. No se pone en el arranque del contenedor: el arranque no escribe datos (misma regla que las migraciones, `docker-entrypoint.prod.sh:54-58`).
7. **Preflight**: tabla `calles` vacía = AVISO, no fallo.
8. **Panel**: un `Select` buscable «Buscar calle» (no se guarda: `dehydrated(false)`) alimentado por `Calle::sugerencias()`. Al elegir, pone coordenadas y procedencia, y escribe la dirección sólo si estaba vacía. «Dirección» sigue siendo texto libre, ahora con `live(onBlur: true)` y sin `datalist`.
9. **OSRM**: `OsrmProximidad` no llama si no hay al menos un móvil con posición utilizable o si el origen no es utilizable (no finito, fuera de rango o `0,0`); devuelve la colección vacía. Sin excepción no hay degradación ni línea en el log.
10. **Tipo de hecho en React**: radios nativos agrupados en categorías `<details>`; el encabezado de categoría es un `<summary>` (no seleccionable, con línea y tipografía propia). Con 8 tipos o menos las categorías nacen abiertas; con más, cerradas, y se abre la del tipo elegido. Cada radio muestra sólo el nombre; la descripción del elegido aparece bajo el control, en una región `aria-live`. En el Blade se conserva el `<select>` con `<optgroup>` y la lista de descripciones pasa a un `<details>` cerrado.

### Cómo se construye y se verifica (vale para todas las tareas)

- Una sola terminal, en la raíz del worktree de la rama nueva. Definir una vez:
  ```bash
  S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
  ```
- Los tests PHP se corren SIEMPRE con `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" <archivos>` (MariaDB y Redis efímeros). Nunca `php artisan test` directo. Los de React con `npx vitest run <archivo>`. El worktree necesita su `vendor/` y su `node_modules/` (los mismos `composer.lock` y `package-lock.json` de `<<BASE>>`).
- Cada verificación se registra con `bash "$S/verificar.sh" denuncia-fotos-y-callejero <N|final> [--rojo] '<comando>'`, uno por uno y en primer plano. El `--rojo` va ANTES de escribir el código de la tarea.
- Los tests de este plan se copian TAL CUAL. **No se ensayaron**: este plan se escribió sin levantar contenedores ni correr suites (sólo revisión de sintaxis de cada bloque). Si un test falla por un detalle del test que contradice el código real de `<<BASE>>` (una firma, un nombre), se escribe `.superpowers/minimax/denuncia-fotos-y-callejero/bloqueo.md` con el error literal; no se edita el test para que pase ni se le quita una afirmación.
- No se lee ni se modifica `.env`. No se toca nada bajo `vendor/` ni `node_modules/`, ni el arnés (la skill, `verificar.sh`, `seg-test.sh`). No se usa `git fetch`, `rebase`, `reset` ni `stash`. Nunca `->skip()`, `->todo()`, `it.skip` ni `it.todo`.
- Commits: uno por tarea, mensaje en español en Conventional Commits, sin atribución a ninguna IA (ni `Co-Authored-By` ni «Generated with»), con `git commit --only -- <rutas>`. Los archivos NUEVOS necesitan antes un `git add -- <esas rutas>` acotado.
- Las tareas son independientes entre sí salvo donde se dice. Si una se bloquea, se escribe `bloqueo.md` con el error literal, se detiene ESA tarea y se sigue con la siguiente.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Razón: son correcciones acotadas sobre piezas que ya existen —una constante, una función pura que reduce una imagen con un respaldo de un solo camino, una guarda antes de una petición HTTP, un argumento opcional en un comando, un campo de formulario y un componente de presentación—. No hay familias de algoritmos intercambiables ni objetos que coordinar: nombrar Strategy para «reducir o subir el original» sería vestir un `if`.

## Tarea 1: el tope público de píxeles admite la cámara de un teléfono (16 MP)

**Archivos:**

- Nuevo: `tests/Feature/Publico/TopeDePixelesDeLaDenunciaTest.php`
- Modificar: `app/Services/Terreno/FotoDeTerreno.php` (comentario y constante `MAXIMO_PIXELES_PUBLICO`, líneas 123-135)
- Modificar: `tests/Feature/Publico/FotosDeLaDenunciaSinDobleDecodificacionTest.php` (comentario de la línea 30 y el caso de las líneas 96-106)
- Modificar: `app/Http/Requests/RegistrarDenunciaRequest.php` (sólo el comentario de la línea 144), `app/Services/Incidentes/FotosRecibidasPorOtroCanal.php` (sólo el comentario de la línea 35), `app/Services/Terreno/FotoPreparada.php` (sólo el comentario de la línea 15), `CLAUDE.md` (línea 804)

**Paso 1 — el test, completo (crear `tests/Feature/Publico/TopeDePixelesDeLaDenunciaTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Http\Requests\RegistrarDenunciaRequest;
use App\Models\IncidenteFoto;
use App\Models\TipoIncidente;
use App\Services\Terreno\FotoDeTerreno;
use Database\Seeders\TiposIncidenteSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Support\Facades\Storage;

uses(RefreshDatabase::class);

/*
 * Prueba en terreno, 18-nov-2026: las fotos tomadas con la cámara de un
 * Android se rechazaban con «La foto es demasiado grande». El tope público
 * era de 12 000 000 píxeles exactos y la cámara principal de muchos teléfonos
 * saca 4080×3072 = 12 533 760.
 *
 * El tope público pasa a 16 MP, el mismo que ya decodifican el panel y
 * terreno en los mismos workers. La defensa no cambia: lo que pasa del tope
 * se rechaza por la CABECERA, antes de pedirle memoria a GD.
 */

beforeEach(function () {
    Storage::fake('privado');
    $this->seed(TiposIncidenteSeeder::class);
    RateLimiter::clear('denuncia-ciudadana');
});

/** Un JPEG REAL de ese tamaño (no sólo una cabecera): GD lo decodifica entero. */
function topeJpegReal(int $ancho, int $alto): string
{
    $imagen = imagecreatetruecolor($ancho, $alto);
    ob_start();
    imagejpeg($imagen, null, 20);
    $binario = (string) ob_get_clean();
    unset($imagen);

    return $binario;
}

/** Sólo la cabecera de un PNG que DECLARA ese tamaño: no trae píxeles. */
function topePngQueDeclara(int $ancho, int $alto): string
{
    $datos = pack('NN', $ancho, $alto).chr(8).chr(0).chr(0).chr(0).chr(0);

    return "\x89PNG\r\n\x1a\n".pack('N', strlen($datos)).'IHDR'.$datos.pack('N', crc32('IHDR'.$datos));
}

/** @return array<string, mixed> */
function topeDenunciaCon(UploadedFile $foto): array
{
    return [
        'tipo_incidente_id' => TipoIncidente::where('codigo', 'robo')->value('id'),
        'cuando' => 'ahora',
        'descripcion' => 'Sujetos forzando la reja de la casa del lado.',
        'rut' => '11.111.111-1',
        'telefono' => '+56912345678',
        'direccion' => 'Calle Falsa 123, Graneros',
        'pagina_web' => '',
        'formulario_emitido_en' => RegistrarDenunciaRequest::testigoDeTiempo(now()->subSeconds(5)),
        'fotos' => [$foto],
    ];
}

it('el tope público es de 16 MP y nunca mayor que el de terreno', function () {
    expect(FotoDeTerreno::MAXIMO_PIXELES_PUBLICO)->toBe(16_000_000)
        ->and(FotoDeTerreno::MAXIMO_PIXELES_PUBLICO)->toBeLessThanOrEqual(FotoDeTerreno::MAXIMO_PIXELES);
});

it('acepta una foto real de 4080×3072, la de la cámara de un Android', function () {
    $foto = FotoDeTerreno::prepararSubida(topeJpegReal(4080, 3072));

    $dimensiones = getimagesizefromstring($foto->binario);

    expect($dimensiones)->not->toBeFalse()
        ->and($dimensiones[0])->toBe(4080)
        ->and($dimensiones[1])->toBe(3072)
        ->and($foto->sha256)->toBe(hash('sha256', $foto->binario));
});

it('la denuncia con una foto de 4080×3072 se registra con su foto', function () {
    $this->post('/denuncia', topeDenunciaCon(UploadedFile::fake()->createWithContent('IMG_20261118_081400.jpg', topeJpegReal(4080, 3072))))
        ->assertRedirect()
        ->assertSessionHasNoErrors();

    expect(IncidenteFoto::count())->toBe(1);
});

it('justo en el tope pasa la cabecera: 4000×4000 sólo falla por venir truncada', function () {
    $antes = FotoDeTerreno::decodificacionesHechas();

    expect(fn () => FotoDeTerreno::prepararSubida(topePngQueDeclara(4000, 4000)))
        ->toThrow(InvalidArgumentException::class, 'La foto no se pudo leer.');

    // Pasó el tope de la cabecera y recién ahí se le pidió a GD.
    expect(FotoDeTerreno::decodificacionesHechas() - $antes)->toBe(1);
});

it('sobre el tope se rechaza por la cabecera, con el mensaje, sin pedirle nada a GD', function () {
    $antes = FotoDeTerreno::decodificacionesHechas();

    expect(fn () => FotoDeTerreno::prepararSubida(topePngQueDeclara(4001, 4000)))
        ->toThrow(InvalidArgumentException::class, 'La foto es demasiado grande: sácala de nuevo con menos resolución.');

    expect(FotoDeTerreno::decodificacionesHechas() - $antes)->toBe(0);
});

it('la denuncia con una foto sobre el tope se rechaza con el mensaje y no guarda nada', function () {
    $this->post('/denuncia', topeDenunciaCon(UploadedFile::fake()->createWithContent('enorme.png', topePngQueDeclara(8160, 6144))))
        ->assertSessionHasErrors(['fotos.0' => 'La foto es demasiado grande: sácala de nuevo con menos resolución.']);

    expect(IncidenteFoto::count())->toBe(0)
        ->and(Storage::disk('privado')->allFiles())->toBe([]);
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" denuncia-fotos-y-callejero 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Publico/TopeDePixelesDeLaDenunciaTest.php'
```

Esperado: fallan «el tope público es de 16 MP», «acepta una foto real de 4080×3072», «la denuncia con una foto de 4080×3072» y «justo en el tope».

**Paso 3 — `app/Services/Terreno/FotoDeTerreno.php`.** Reemplazar el bloque que hoy va de la línea 123 a la 135 (el docblock que empieza con `* Tope de píxeles de una foto PÚBLICA` y la línea `public const MAXIMO_PIXELES_PUBLICO = 12_000_000;`) por exactamente esto:

```php
    /**
     * Tope de píxeles de una foto PÚBLICA (la denuncia ciudadana): 16 MP, el
     * mismo que el de terreno y el panel.
     *
     * Fueron 12 MP (revisión previa al deploy, 2026-09-30), pensando en una
     * cámara de 4000×3000. En la prueba en terreno del 18-nov-2026 las fotos
     * de la cámara de Android se rechazaban: la principal de muchos teléfonos
     * saca 4080×3072 = 12 533 760 píxeles. 16 MP las admite y no abre un
     * costo nuevo: el panel y terreno ya decodifican hasta ese tamaño en los
     * mismos workers.
     *
     * `POST /denuncia` lo puede llamar cualquiera, sin cuenta: la defensa
     * sigue siendo la misma. Lo que pasa del tope se rechaza por la CABECERA
     * (`getimagesizefromstring()`), antes de pedirle nada a GD, y el envío con
     * fotos tiene su limitador por IP (`denuncia-con-fotos`). La pantalla
     * React además reduce la foto a 2000 px antes de subirla
     * (`resources/js/publico/components/denuncia/reducirFoto.ts`): este tope
     * lo ve sobre todo el formulario sin JavaScript.
     *
     * Nunca mayor que `MAXIMO_PIXELES`: `TopeDePixelesDeLaDenunciaTest` lo cobra.
     */
    public const MAXIMO_PIXELES_PUBLICO = 16_000_000;
```

No se toca nada más de ese archivo (ni `MAXIMO_PIXELES`, ni `comprobarDecodificable()`, ni los mensajes).

**Paso 4 — `tests/Feature/Publico/FotosDeLaDenunciaSinDobleDecodificacionTest.php`.** Dos cambios y nada más:

- Línea 30: reemplazar ` * - Un tope de píxeles público (12 MP) más bajo que el de terreno (16 MP).` por ` * - Un tope de píxeles público (16 MP, el mismo de terreno) que se mira en la cabecera.`
- Líneas 96-99: reemplazar el título `'la foto pública tiene un tope de 12 MP: 13 MP se rechaza por la cabecera, sin efecto'` por `'la foto pública tiene un tope de 16 MP: 16,25 MP se rechaza por la cabecera, sin efecto'`, y en la línea 99 `sinDoblePngQueDeclara(4000, 3250)` por `sinDoblePngQueDeclara(5000, 3250)`. El resto del caso (las afirmaciones) queda igual. El caso de la línea 108 (`terreno conserva su tope de 16 MP`) NO se toca.

**Paso 5 — comentarios y `CLAUDE.md`** (sólo texto; ninguna línea de código):

- `app/Http/Requests/RegistrarDenunciaRequest.php:144`: `PÚBLICO (12 MP)` → `PÚBLICO (16 MP)`.
- `app/Services/Incidentes/FotosRecibidasPorOtroCanal.php:35`: `la denuncia pública usa 12 MP` → `la denuncia pública usa el mismo tope desde el 18-nov-2026`.
- `app/Services/Terreno/FotoPreparada.php:15`: `de hasta 12 MP` → `de hasta 16 MP`.
- `CLAUDE.md:804`: `tope propio **12 MP**` → `tope propio **16 MP** (eran 12 hasta el 18-nov-2026: la cámara de Android saca 4080×3072)`.

**Paso 6 — verde y estilo:**

```bash
bash "$S/verificar.sh" denuncia-fotos-y-callejero 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Publico/TopeDePixelesDeLaDenunciaTest.php tests/Feature/Publico/FotosDeLaDenunciaSinDobleDecodificacionTest.php tests/Feature/Publico/FotosEnLaDenunciaTest.php tests/Feature/Auditoria/C20ClaudeMdConElTopeDeFotosTest.php tests/Feature/Auditoria/OCostoDeDecodificarFotosTest.php tests/Feature/Panel/AdjuntarFotosAlIncidenteTest.php'
bash "$S/verificar.sh" denuncia-fotos-y-callejero 1 './vendor/bin/pint --test app/Services/Terreno/FotoDeTerreno.php app/Http/Requests/RegistrarDenunciaRequest.php app/Services/Incidentes/FotosRecibidasPorOtroCanal.php app/Services/Terreno/FotoPreparada.php tests/Feature/Publico/TopeDePixelesDeLaDenunciaTest.php tests/Feature/Publico/FotosDeLaDenunciaSinDobleDecodificacionTest.php'
```

**Paso 7 — commit:**

```bash
git add -- tests/Feature/Publico/TopeDePixelesDeLaDenunciaTest.php
git commit --only -- tests/Feature/Publico/TopeDePixelesDeLaDenunciaTest.php tests/Feature/Publico/FotosDeLaDenunciaSinDobleDecodificacionTest.php app/Services/Terreno/FotoDeTerreno.php app/Http/Requests/RegistrarDenunciaRequest.php app/Services/Incidentes/FotosRecibidasPorOtroCanal.php app/Services/Terreno/FotoPreparada.php CLAUDE.md -m "fix(denuncia): el tope público de píxeles admite la foto de la cámara de un teléfono (16 MP)"
```

**Aceptación:** una foto real de 4080×3072 pasa por `prepararSubida()` y por `POST /denuncia`; 4001×4000 y 8160×6144 se rechazan con «La foto es demasiado grande: sácala de nuevo con menos resolución.» sin decodificar ni guardar nada.

## Tarea 2: la foto se reduce en el teléfono antes de subir, y el selector acepta cualquier imagen

**Archivos:**

- Nuevo: `resources/js/publico/components/denuncia/reducirFoto.ts`
- Nuevo: `resources/js/publico/components/denuncia/reducirFoto.test.ts`
- Reemplazar entero: `resources/js/publico/components/denuncia/FotosDelHecho.tsx`
- Reemplazar entero: `resources/js/publico/components/denuncia/FotosDelHecho.test.tsx`
- Modificar: `resources/js/publico/components/denuncia/Formulario.tsx` (estado `preparandoFotos`, prop `onPreparando`, botón de envío)
- Modificar: `resources/js/publico/components/denuncia/Formulario.test.tsx` (import de `waitFor` y el caso de las líneas 250-257)

**Contrato de `reducirFoto.ts`:**

- `LADO_MAYOR_PX = 2000`, `CALIDAD_JPEG = 0.85`.
- `tipoPorContenido(foto: Blob): Promise<'image/jpeg' | 'image/png' | 'image/webp' | null>` — mira los primeros 12 bytes; no usa `foto.type`.
- `prepararFoto(foto: File): Promise<File | null>` — la foto lista para subir, o `null` si no es una imagen que se pueda leer. Nunca lanza.

**Paso 1 — test de la reducción, completo (crear `resources/js/publico/components/denuncia/reducirFoto.test.ts`):**

```ts
/**
 * La reducción de la foto en el teléfono (prueba en terreno, 18-nov-2026).
 *
 * jsdom no decodifica imágenes ni pinta lienzos: `createImageBitmap` y el
 * `<canvas>` se sustituyen. Lo que se afirma es la DECISIÓN -a qué tamaño se
 * pide el lienzo, con qué formato y calidad, y qué se sube cuando el navegador
 * no puede-, no los píxeles.
 */
import { afterEach, describe, expect, it, vi } from 'vitest';
import { CALIDAD_JPEG, LADO_MAYOR_PX, prepararFoto, tipoPorContenido } from './reducirFoto';

const JPEG = [0xff, 0xd8, 0xff, 0xe0];
const PNG = [0x89, 0x50, 0x4e, 0x47, 0x0d, 0x0a, 0x1a, 0x0a];
const WEBP = [0x52, 0x49, 0x46, 0x46, 0x10, 0x00, 0x00, 0x00, 0x57, 0x45, 0x42, 0x50];
const HEIC = [0x00, 0x00, 0x00, 0x18, 0x66, 0x74, 0x79, 0x70, 0x68, 0x65, 0x69, 0x63];
const PDF = [0x25, 0x50, 0x44, 0x46, 0x2d, 0x31, 0x2e, 0x37];

function archivo(nombre: string, cabecera: number[], tipo: string, bytes = 64): File {
    const contenido = new Uint8Array(bytes);
    contenido.set(cabecera);

    return new File([contenido], nombre, { type: tipo });
}

type Pedido = { ancho: number; alto: number; tipo: string | undefined; calidad: unknown };

const originalGetContext = HTMLCanvasElement.prototype.getContext;
const originalToBlob = HTMLCanvasElement.prototype.toBlob;

/** Un navegador que SÍ puede: decodifica a `ancho`×`alto` y entrega un JPEG. */
function navegadorQuePuede(ancho: number, alto: number, entregaBlob = true) {
    const cerrar = vi.fn();
    const crear = vi.fn(async () => ({ width: ancho, height: alto, close: cerrar }));
    const dibujar = vi.fn();
    const pedidos: Pedido[] = [];

    vi.stubGlobal('createImageBitmap', crear);

    HTMLCanvasElement.prototype.getContext = (() => ({
        fillStyle: '',
        fillRect: vi.fn(),
        drawImage: dibujar,
    })) as unknown as HTMLCanvasElement['getContext'];

    HTMLCanvasElement.prototype.toBlob = function (this: HTMLCanvasElement, entregar: BlobCallback, tipo?: string, calidad?: unknown) {
        pedidos.push({ ancho: this.width, alto: this.height, tipo, calidad });
        entregar(entregaBlob ? new Blob([new Uint8Array([...JPEG, 1, 2, 3])], { type: tipo ?? 'image/png' }) : null);
    };

    return { crear, cerrar, dibujar, pedidos };
}

afterEach(() => {
    vi.unstubAllGlobals();
    HTMLCanvasElement.prototype.getContext = originalGetContext;
    HTMLCanvasElement.prototype.toBlob = originalToBlob;
});

describe('tipoPorContenido', () => {
    it('reconoce JPG, PNG y WEBP por sus primeros bytes, diga lo que diga el tipo declarado', async () => {
        expect(await tipoPorContenido(archivo('a', JPEG, ''))).toBe('image/jpeg');
        expect(await tipoPorContenido(archivo('b', PNG, 'application/octet-stream'))).toBe('image/png');
        expect(await tipoPorContenido(archivo('c', WEBP, ''))).toBe('image/webp');
    });

    it('no reconoce un PDF ni un HEIC aunque declaren ser una imagen', async () => {
        expect(await tipoPorContenido(archivo('d.jpg', PDF, 'image/jpeg'))).toBeNull();
        expect(await tipoPorContenido(archivo('e.heic', HEIC, 'image/heic'))).toBeNull();
        expect(await tipoPorContenido(new File([], 'vacio.jpg', { type: 'image/jpeg' }))).toBeNull();
    });
});

describe('prepararFoto', () => {
    it('una foto de 4080×3072 se reduce a 2000 px de lado mayor, en JPEG calidad 0,85', async () => {
        const { crear, cerrar, dibujar, pedidos } = navegadorQuePuede(4080, 3072);
        const original = archivo('IMG_20261118_081400.jpg', JPEG, 'image/jpeg', 4096);

        const lista = await prepararFoto(original);

        expect(LADO_MAYOR_PX).toBe(2000);
        expect(CALIDAD_JPEG).toBe(0.85);
        expect(crear).toHaveBeenCalledWith(original, { imageOrientation: 'from-image' });
        expect(pedidos).toEqual([{ ancho: 2000, alto: 1506, tipo: 'image/jpeg', calidad: 0.85 }]);
        expect(dibujar).toHaveBeenCalledWith(expect.anything(), 0, 0, 2000, 1506);
        expect(cerrar).toHaveBeenCalledTimes(1);

        expect(lista).not.toBeNull();
        expect(lista).not.toBe(original);
        expect(lista?.type).toBe('image/jpeg');
        expect(lista?.name).toBe('IMG_20261118_081400.jpg');
        expect(lista?.size).toBe(7);
    });

    it('una foto vertical conserva la proporción: el lado mayor es el alto', async () => {
        const { pedidos } = navegadorQuePuede(3072, 4080);

        await prepararFoto(archivo('vertical.jpg', JPEG, 'image/jpeg'));

        expect(pedidos).toEqual([{ ancho: 1506, alto: 2000, tipo: 'image/jpeg', calidad: 0.85 }]);
    });

    it('una foto que ya es chica y es JPG, PNG o WEBP se sube tal cual, sin recodificar', async () => {
        const { pedidos, cerrar } = navegadorQuePuede(1200, 900);
        const original = archivo('captura.png', PNG, 'image/png');

        expect(await prepararFoto(original)).toBe(original);
        expect(pedidos).toEqual([]);
        expect(cerrar).toHaveBeenCalledTimes(1);
    });

    it('un formato que el navegador sí lee pero el servidor no acepta se convierte a JPG aunque sea chico', async () => {
        const { pedidos } = navegadorQuePuede(1000, 800);

        const lista = await prepararFoto(archivo('foto.heic', HEIC, 'image/heic'));

        expect(pedidos).toEqual([{ ancho: 1000, alto: 800, tipo: 'image/jpeg', calidad: 0.85 }]);
        expect(lista?.type).toBe('image/jpeg');
        expect(lista?.name).toBe('foto.jpg');
    });

    it('sin createImageBitmap sube el original si su contenido es una imagen aceptada', async () => {
        const original = archivo('sin-tipo', JPEG, '');

        expect(await prepararFoto(original)).toBe(original);
    });

    it('si el navegador no puede decodificarla sube el original, y si no es una imagen aceptada devuelve null', async () => {
        vi.stubGlobal('createImageBitmap', vi.fn(async () => {
            throw new Error('InvalidStateError');
        }));

        const jpg = archivo('rota.jpg', JPEG, 'image/jpeg');

        expect(await prepararFoto(jpg)).toBe(jpg);
        expect(await prepararFoto(archivo('foto.heic', HEIC, 'image/heic'))).toBeNull();
        expect(await prepararFoto(archivo('denuncia.pdf', PDF, 'application/pdf'))).toBeNull();
    });

    it('si el lienzo no entrega nada sube el original', async () => {
        navegadorQuePuede(4080, 3072, false);
        const original = archivo('grande.jpg', JPEG, 'image/jpeg');

        expect(await prepararFoto(original)).toBe(original);
    });
});
```

**Paso 2 — test del componente, completo (REEMPLAZAR entero `resources/js/publico/components/denuncia/FotosDelHecho.test.tsx`):**

```tsx
/**
 * Fotos del hecho en la denuncia (spec 2026-09-30-fotos-denuncia-y-panel §2).
 *
 * El chequeo de acá es una AYUDA para el vecino (no esperar la ida y vuelta al
 * servidor para saber que eligió un PDF o cinco fotos): quien decide es
 * `RegistrarDenunciaRequest`, que mira el contenido de cada archivo.
 *
 * Desde el 18-nov-2026 cada foto se PREPARA antes de entrar a la lista (se
 * reduce si el navegador puede; ver `reducirFoto.test.ts`), así que elegir es
 * asíncrono: los casos esperan a que la lista cambie.
 */
import { fireEvent, render, screen, waitFor } from '@testing-library/react';
import { useState } from 'react';
import { afterEach, describe, expect, it, vi } from 'vitest';
import { FotosDelHecho } from './FotosDelHecho';

const AVISO = 'No subas fotos de otras personas reconocibles salvo que sea necesario para mostrar el hecho. Les quitamos los datos de ubicación del archivo.';

const JPEG = [0xff, 0xd8, 0xff, 0xe0];
const HEIC = [0x00, 0x00, 0x00, 0x18, 0x66, 0x74, 0x79, 0x70, 0x68, 0x65, 0x69, 0x63];
const PDF = [0x25, 0x50, 0x44, 0x46, 0x2d, 0x31, 0x2e, 0x37];

function archivo(nombre: string, tipo = 'image/jpeg', bytes = 1024, cabecera: number[] = JPEG): File {
    const contenido = new Uint8Array(bytes);
    contenido.set(cabecera);

    return new File([contenido], nombre, { type: tipo });
}

const recibidas: File[][] = [];
const avisosDePreparacion: boolean[] = [];

function Envoltorio({ errorDelServidor }: { errorDelServidor?: string }) {
    const [fotos, setFotos] = useState<File[]>([]);

    return (
        <>
            <FotosDelHecho
                id="fotos"
                fotos={fotos}
                onCambiar={(nuevas) => {
                    recibidas.push(nuevas);
                    setFotos(nuevas);
                }}
                maximo={3}
                maximoMb={8}
                aviso={AVISO}
                errorDelServidor={errorDelServidor}
                onPreparando={(preparando) => avisosDePreparacion.push(preparando)}
            />
            <output data-testid="cantidad">{fotos.length}</output>
        </>
    );
}

function elegir(...archivos: File[]) {
    fireEvent.change(screen.getByLabelText(/fotos del hecho/i), { target: { files: archivos } });
}

async function esperarCantidad(cantidad: number) {
    await waitFor(() => expect(screen.getByTestId('cantidad').textContent).toBe(String(cantidad)));
}

const originalGetContext = HTMLCanvasElement.prototype.getContext;
const originalToBlob = HTMLCanvasElement.prototype.toBlob;

afterEach(() => {
    recibidas.length = 0;
    avisosDePreparacion.length = 0;
    vi.unstubAllGlobals();
    HTMLCanvasElement.prototype.getContext = originalGetContext;
    HTMLCanvasElement.prototype.toBlob = originalToBlob;
});

describe('FotosDelHecho', () => {
    it('es un campo de archivo con nombre fotos[], que acepta cualquier imagen y no fuerza la cámara', () => {
        render(<Envoltorio />);

        const control = screen.getByLabelText(/fotos del hecho/i) as HTMLInputElement;
        expect(control.type).toBe('file');
        expect(control.multiple).toBe(true);
        expect(control.name).toBe('fotos[]');
        expect(control.accept).toBe('image/*');
        // Sin `capture`: el vecino elige entre la cámara y la galería.
        expect(control.hasAttribute('capture')).toBe(false);

        const aviso = screen.getByText(AVISO);
        expect(control.getAttribute('aria-describedby')?.split(' ')).toContain(aviso.id);
    });

    it('lista las elegidas y permite quitar cada una con un botón con nombre propio', async () => {
        render(<Envoltorio />);

        elegir(archivo('reja.jpg'), archivo('auto.png', 'image/png'));
        await esperarCantidad(2);

        expect(screen.getByText('reja.jpg')).toBeTruthy();

        fireEvent.click(screen.getByRole('button', { name: 'Quitar reja.jpg' }));

        expect(screen.getByTestId('cantidad').textContent).toBe('1');
        expect(screen.queryByText('reja.jpg')).toBeNull();
    });

    it('suma a las ya elegidas y no pasa del máximo, diciéndolo en texto', async () => {
        render(<Envoltorio />);

        elegir(archivo('a.jpg'), archivo('b.jpg'));
        await esperarCantidad(2);

        elegir(archivo('c.jpg'), archivo('d.jpg'));
        await esperarCantidad(3);

        expect(screen.getByRole('alert').textContent).toContain('Puedes adjuntar hasta 3 fotos.');
        expect(screen.queryByText('d.jpg')).toBeNull();
    });

    it('acepta una foto cuyo tipo viene vacío si su contenido es una imagen', async () => {
        render(<Envoltorio />);

        elegir(archivo('IMG_0001', ''));
        await esperarCantidad(1);

        expect(screen.queryByRole('alert')).toBeNull();
    });

    it('no agrega lo que no es una imagen, y dice cuál y qué hacer', async () => {
        render(<Envoltorio />);

        elegir(archivo('denuncia.pdf', 'application/pdf', 1024, PDF));

        const error = await screen.findByRole('alert');
        expect(error.textContent).toContain('denuncia.pdf no es una foto que podamos leer. Usa una foto JPG, PNG o WEBP, o envía una captura de pantalla.');
        expect(screen.getByTestId('cantidad').textContent).toBe('0');
    });

    it('una foto HEIC que el navegador no sabe leer se rechaza con el mismo mensaje claro', async () => {
        render(<Envoltorio />);

        elegir(archivo('IMG_4321.heic', 'image/heic', 1024, HEIC));

        const error = await screen.findByRole('alert');
        expect(error.textContent).toContain('IMG_4321.heic no es una foto que podamos leer.');
        expect(screen.getByTestId('cantidad').textContent).toBe('0');
    });

    it('no agrega una foto que sigue pesando más de 8 MB', async () => {
        render(<Envoltorio />);

        elegir(archivo('enorme.jpg', 'image/jpeg', 8 * 1024 * 1024 + 1));

        const error = await screen.findByRole('alert');
        expect(error.textContent).toContain('enorme.jpg pesa más de 8 MB.');
        expect(screen.getByTestId('cantidad').textContent).toBe('0');
    });

    it('cuando el navegador puede, lo que entra a la lista es la foto reducida en JPG', async () => {
        vi.stubGlobal('createImageBitmap', vi.fn(async () => ({ width: 4080, height: 3072, close: () => {} })));
        HTMLCanvasElement.prototype.getContext = (() => ({ fillStyle: '', fillRect: () => {}, drawImage: () => {} })) as unknown as HTMLCanvasElement['getContext'];
        HTMLCanvasElement.prototype.toBlob = function (entregar: BlobCallback, tipo?: string) {
            entregar(new Blob([new Uint8Array([...JPEG, 9])], { type: tipo ?? 'image/png' }));
        };

        render(<Envoltorio />);

        elegir(archivo('IMG_20261118_081400.jpg', 'image/jpeg', 7 * 1024 * 1024));
        await esperarCantidad(1);

        const subida = recibidas.at(-1)?.[0];
        expect(subida?.type).toBe('image/jpeg');
        expect(subida?.size).toBe(5);
        expect(screen.getByText('IMG_20261118_081400.jpg')).toBeTruthy();
    });

    it('avisa cuando empieza y cuando termina de preparar, y tiene una región de estado', async () => {
        render(<Envoltorio />);

        // Por id y no por rol: el `<output>` del envoltorio de esta prueba
        // también tiene rol «status».
        const estado = document.getElementById('fotos-estado') as HTMLElement;
        expect(estado.getAttribute('role')).toBe('status');
        expect(estado.getAttribute('aria-live')).toBe('polite');
        expect(estado.textContent).toBe('');
        expect(screen.getByLabelText(/fotos del hecho/i).getAttribute('aria-describedby')?.split(' ')).toContain(estado.id);

        elegir(archivo('reja.jpg'));
        await esperarCantidad(1);

        expect(avisosDePreparacion).toEqual([true, false]);
        expect(estado.textContent).toBe('');
    });

    it('pinta el error del servidor en texto, asociado al campo', () => {
        render(<Envoltorio errorDelServidor="El archivo no es una imagen." />);

        const control = screen.getByLabelText(/fotos del hecho/i);
        const error = screen.getByRole('alert');

        expect(error.textContent).toContain('El archivo no es una imagen.');
        expect(control.getAttribute('aria-invalid')).toBe('true');
        expect(control.getAttribute('aria-describedby')?.split(' ')).toContain(error.id);
    });
});
```

**Paso 3 — rojo:**

```bash
bash "$S/verificar.sh" denuncia-fotos-y-callejero 2 --rojo 'npx vitest run resources/js/publico/components/denuncia/reducirFoto.test.ts resources/js/publico/components/denuncia/FotosDelHecho.test.tsx'
```

Esperado: falla (no existe `reducirFoto.ts`; el componente es síncrono y su `accept` es otro).

**Paso 4 — crear `resources/js/publico/components/denuncia/reducirFoto.ts`, completo:**

```ts
/**
 * Reduce la foto en el teléfono ANTES de subirla (prueba en terreno, 18-nov-2026).
 *
 * La cámara de un Android entrega 4080×3072 y varios megas: el servidor la
 * rechazaba por resolución, y con mala señal la subida tardaba o se cortaba.
 * Acá se achica a 2000 px de lado mayor y se recodifica en JPEG: queda en
 * cientos de KB, y de paso pierde el EXIF (el servidor lo quita igual).
 *
 * Es una AYUDA, no un control: quien decide qué es una foto válida es el
 * servidor (`FotoDeTerreno::prepararSubida()`), que mira el contenido. Si el
 * navegador no puede reducir, se sube el original.
 *
 * Sin `blob:` ni `URL.createObjectURL`: `createImageBitmap` lee el archivo
 * directo y el lienzo entrega un Blob, así que la CSP de la denuncia no cambia.
 */

/** Lado mayor de la foto reducida, en píxeles. */
export const LADO_MAYOR_PX = 2000;

/** Calidad del JPEG reducido (0 a 1). */
export const CALIDAD_JPEG = 0.85;

export type TipoDeFoto = 'image/jpeg' | 'image/png' | 'image/webp';

function leerCabecera(foto: Blob): Promise<Uint8Array> {
    return new Promise((resolver) => {
        const lector = new FileReader();

        lector.onload = () => {
            const resultado = lector.result;

            resolver(resultado === null || typeof resultado === 'string' ? new Uint8Array(0) : new Uint8Array(resultado));
        };
        lector.onerror = () => resolver(new Uint8Array(0));
        lector.readAsArrayBuffer(foto.slice(0, 12));
    });
}

function empiezaCon(bytes: Uint8Array, firma: number[], desde = 0): boolean {
    return bytes.length >= desde + firma.length && firma.every((valor, i) => bytes[desde + i] === valor);
}

/**
 * El formato real, por los primeros bytes. No mira `foto.type`: en Android
 * llega vacío o equivocado con algunos selectores de archivos.
 */
export async function tipoPorContenido(foto: Blob): Promise<TipoDeFoto | null> {
    const bytes = await leerCabecera(foto);

    if (empiezaCon(bytes, [0xff, 0xd8, 0xff])) return 'image/jpeg';
    if (empiezaCon(bytes, [0x89, 0x50, 0x4e, 0x47, 0x0d, 0x0a, 0x1a, 0x0a])) return 'image/png';
    if (empiezaCon(bytes, [0x52, 0x49, 0x46, 0x46]) && empiezaCon(bytes, [0x57, 0x45, 0x42, 0x50], 8)) return 'image/webp';

    return null;
}

function nombreJpg(nombre: string): string {
    const base = nombre.replace(/\.[^.]*$/, '');

    return `${base === '' ? 'foto' : base}.jpg`;
}

/**
 * La foto reducida, el original si ya es chica y el servidor la acepta
 * (`aceptadaTalCual`), o `null` si el navegador no pudo.
 */
async function reducir(foto: File, aceptadaTalCual: boolean): Promise<File | null> {
    if (typeof createImageBitmap !== 'function') {
        return null;
    }

    let mapa: ImageBitmap;

    try {
        // `from-image`: respeta la orientación EXIF (una foto vertical no sale acostada).
        mapa = await createImageBitmap(foto, { imageOrientation: 'from-image' });
    } catch {
        return null;
    }

    try {
        const escala = Math.min(1, LADO_MAYOR_PX / Math.max(mapa.width, mapa.height));

        if (escala === 1 && aceptadaTalCual) {
            return foto;
        }

        const ancho = Math.max(1, Math.round(mapa.width * escala));
        const alto = Math.max(1, Math.round(mapa.height * escala));

        const lienzo = document.createElement('canvas');
        lienzo.width = ancho;
        lienzo.height = alto;

        const contexto = lienzo.getContext('2d');

        if (!contexto) {
            return null;
        }

        // Fondo blanco: un PNG con transparencia no puede quedar negro en JPEG.
        contexto.fillStyle = '#ffffff';
        contexto.fillRect(0, 0, ancho, alto);
        contexto.drawImage(mapa, 0, 0, ancho, alto);

        const reducida = await new Promise<Blob | null>((resolver) => lienzo.toBlob(resolver, 'image/jpeg', CALIDAD_JPEG));

        if (!reducida || reducida.type !== 'image/jpeg' || reducida.size === 0) {
            return null;
        }

        return new File([reducida], nombreJpg(foto.name), { type: 'image/jpeg', lastModified: foto.lastModified });
    } catch {
        return null;
    } finally {
        mapa.close();
    }
}

/**
 * La foto lista para subir: reducida si el navegador puede; si no, el original
 * cuando su contenido es JPG, PNG o WEBP. `null` si no es una imagen que el
 * servidor vaya a aceptar. Nunca lanza.
 */
export async function prepararFoto(foto: File): Promise<File | null> {
    const tipo = await tipoPorContenido(foto);
    const reducida = await reducir(foto, tipo !== null);

    if (reducida) {
        return reducida;
    }

    return tipo !== null ? foto : null;
}
```

**Paso 5 — REEMPLAZAR entero `resources/js/publico/components/denuncia/FotosDelHecho.tsx`:**

```tsx
import { useEffect, useRef, useState, type ChangeEvent } from 'react';
import { IconoAlerta } from './iconos';
import { prepararFoto } from './reducirFoto';

/**
 * Fotos del hecho (spec 2026-09-30-fotos-denuncia-y-panel §2).
 *
 * Opcional. El chequeo de formato, peso y cantidad es una AYUDA para no esperar
 * la ida y vuelta: quien decide es el servidor, que mira el contenido de cada
 * archivo (un `.jpg` con un HTML adentro lo rechaza él, no esto).
 *
 * Cada foto se PREPARA antes de entrar a la lista (prueba en terreno,
 * 18-nov-2026): se reduce a 2000 px en el propio teléfono, porque la cámara de
 * un Android entrega más resolución de la que el servidor aceptaba y varios
 * megas que con mala señal no suben. Ver `reducirFoto.ts`.
 *
 * `accept="image/*"` y SIN `capture`: el teléfono ofrece la cámara y la
 * galería, y el formato se decide por el contenido, no por el tipo declarado.
 *
 * El control nativo de archivos reemplaza la selección cada vez que se abre;
 * acá la lista es propia para que elegir en dos tandas SUME, y cada foto se
 * pueda quitar con un botón que dice cuál.
 *
 * Sin vista previa a propósito: una miniatura exige `blob:` en la CSP de la
 * superficie más expuesta del sistema, y el nombre del archivo alcanza para
 * saber qué se eligió.
 */
export function FotosDelHecho({
    id,
    fotos,
    onCambiar,
    maximo,
    maximoMb,
    aviso,
    errorDelServidor,
    onPreparando,
}: {
    id: string;
    fotos: File[];
    onCambiar: (fotos: File[]) => void;
    maximo: number;
    maximoMb: number;
    aviso: string;
    errorDelServidor?: string;
    /** Avisa al formulario mientras las fotos se preparan: no se envía a medias. */
    onPreparando?: (preparando: boolean) => void;
}) {
    const [errorLocal, setErrorLocal] = useState<string | null>(null);
    const [preparando, setPreparando] = useState(false);
    // La lista vigente al TERMINAR de preparar, no la del momento del clic: el
    // vecino puede quitar una foto mientras la tanda nueva se reduce.
    const fotosVigentes = useRef(fotos);
    const error = errorLocal ?? errorDelServidor ?? null;
    const idAviso = `${id}-aviso`;
    const idError = `${id}-error`;
    const idEstado = `${id}-estado`;

    useEffect(() => {
        fotosVigentes.current = fotos;
    }, [fotos]);

    async function elegir(evento: ChangeEvent<HTMLInputElement>) {
        const elegidas = Array.from(evento.target.files ?? []);
        // Se vacía el control: así elegir de nuevo la MISMA foto tras quitarla
        // vuelve a disparar `change`, y lo que viaja es la lista propia.
        evento.target.value = '';

        if (elegidas.length === 0) {
            return;
        }

        const cupo = Math.max(0, maximo - fotosVigentes.current.length);
        const problemas: string[] = [];
        const listas: File[] = [];

        setPreparando(true);
        onPreparando?.(true);

        try {
            for (const foto of elegidas.slice(0, cupo)) {
                const lista = await prepararFoto(foto);

                if (lista === null) {
                    problemas.push(`${foto.name} no es una foto que podamos leer. Usa una foto JPG, PNG o WEBP, o envía una captura de pantalla.`);

                    continue;
                }

                if (lista.size > maximoMb * 1024 * 1024) {
                    problemas.push(`${foto.name} pesa más de ${maximoMb} MB.`);

                    continue;
                }

                listas.push(lista);
            }
        } finally {
            setPreparando(false);
            onPreparando?.(false);
        }

        if (elegidas.length > cupo) {
            problemas.push(`Puedes adjuntar hasta ${maximo} fotos.`);
        }

        setErrorLocal(problemas.length > 0 ? problemas.join(' ') : null);
        onCambiar([...fotosVigentes.current, ...listas].slice(0, maximo));
    }

    function quitar(indice: number) {
        setErrorLocal(null);
        onCambiar(fotos.filter((_, i) => i !== indice));
    }

    return (
        <div>
            <label htmlFor={id} className="flex flex-wrap items-center gap-1.5 font-medium text-[var(--sp-tinta)]">
                <span>Fotos del hecho</span>
                <span className="text-sm font-normal text-[var(--sp-gris)]">
                    (opcional, hasta {maximo}, {maximoMb} MB cada una)
                </span>
            </label>
            <p id={idAviso} className="mt-1 text-sm text-[var(--sp-gris)]">
                {aviso}
            </p>
            <input
                id={id}
                name="fotos[]"
                type="file"
                multiple
                accept="image/*"
                onChange={(evento) => {
                    void elegir(evento);
                }}
                aria-invalid={error ? true : undefined}
                aria-describedby={[idAviso, idEstado, error ? idError : ''].filter(Boolean).join(' ')}
                className="mt-2 block min-h-11 w-full rounded-lg border border-[var(--sp-linea2)] bg-[var(--sp-sup)] p-2 text-sm text-[var(--sp-tinta)] file:mr-3 file:min-h-9 file:rounded-md file:border-0 file:bg-[var(--sp-bg)] file:px-3 file:font-medium file:text-[var(--sp-tinta)] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-acc)]"
            />
            {/* Región viva que existe ANTES de tener algo que decir: una que nace con su texto no se anuncia. */}
            <p id={idEstado} role="status" aria-live="polite" className="mt-1.5 text-sm text-[var(--sp-gris)]">
                {preparando ? 'Preparando las fotos…' : ''}
            </p>
            {fotos.length > 0 ? (
                <ul aria-label="Fotos elegidas" className="mt-2 flex flex-col gap-1.5">
                    {fotos.map((foto, indice) => (
                        // eslint-disable-next-line react/no-array-index-key
                        <li key={`${foto.name}-${indice}`} className="flex items-center justify-between gap-3 rounded-lg border border-[var(--sp-linea)] px-3 py-1 text-sm text-[var(--sp-tinta)]">
                            <span className="min-w-0 [overflow-wrap:anywhere]">{foto.name}</span>
                            <button
                                type="button"
                                onClick={() => quitar(indice)}
                                aria-label={`Quitar ${foto.name}`}
                                className="inline-flex min-h-11 shrink-0 items-center rounded-md px-2 font-medium text-[var(--sp-acc-d)] underline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-acc)]"
                            >
                                Quitar
                            </button>
                        </li>
                    ))}
                </ul>
            ) : null}
            {error ? (
                <p id={idError} role="alert" className="sp-anim-error mt-1.5 flex items-start gap-1.5 text-sm font-medium text-[var(--sp-err)]">
                    <span aria-hidden="true" className="mt-px shrink-0">
                        <IconoAlerta />
                    </span>
                    <span>{error}</span>
                </p>
            ) : null}
        </div>
    );
}
```

**Paso 6 — `resources/js/publico/components/denuncia/Formulario.tsx`.** Tres cambios y nada más:

1. Debajo de la línea `const [centroSugerido, setCentroSugerido] = useState<Pin | null>(null);` (hoy la 121) agregar:
   ```tsx
       // Mientras las fotos se reducen en el teléfono no se envía: saldría sin ellas.
       const [preparandoFotos, setPreparandoFotos] = useState(false);
   ```
2. En el uso de `<FotosDelHecho` (hoy líneas 469-477), después de la prop `errorDelServidor={...}` agregar la prop:
   ```tsx
                                   onPreparando={setPreparandoFotos}
   ```
3. En el botón de envío (hoy líneas 596-611): `disabled={processing}` pasa a `disabled={processing || preparandoFotos}`, y el contenido del botón (el bloque `{processing ? (...) : (<span>Enviar aviso</span>)}`) pasa a ser exactamente:
   ```tsx
                           {processing ? (
                               <>
                                   <Spinner />
                                   <span>Enviando aviso…</span>
                               </>
                           ) : preparandoFotos ? (
                               <span>Preparando las fotos…</span>
                           ) : (
                               <span>Enviar aviso</span>
                           )}
   ```
   `aria-busy`, `data-demo`, `type` y las clases del botón no se tocan.

**Paso 7 — `resources/js/publico/components/denuncia/Formulario.test.tsx`.** Dos cambios:

1. En la línea del import de `@testing-library/react` (hoy `import { fireEvent, render, screen, within } from '@testing-library/react';`) agregar `waitFor`: `import { fireEvent, render, screen, waitFor, within } from '@testing-library/react';`
2. Reemplazar el caso `it('envía las fotos elegidas en el objeto de useForm, que es lo que Inertia manda', ...)` (hoy líneas 250-257) por exactamente:
   ```tsx
   it('envía las fotos elegidas en el objeto de useForm, que es lo que Inertia manda', async () => {
       render(<Formulario formulario={propsDelFormulario('testigo-fotos')} />);
       completarConDatosValidos();
       // Cabecera de JPEG: la foto se acepta por su contenido. En jsdom no hay
       // `createImageBitmap`, así que viaja el original.
       const contenido = new Uint8Array(16);
       contenido.set([0xff, 0xd8, 0xff, 0xe0]);
       const foto = new File([contenido], 'reja.jpg', { type: 'image/jpeg' });
       fireEvent.change(screen.getByLabelText(/fotos del hecho/i), { target: { files: [foto] } });
       await waitFor(() => expect(screen.getByText('reja.jpg')).toBeTruthy());
       enviar();
       expect(enviosAlServidor.at(-1)?.fotos).toEqual([foto]);
   });
   ```

**Paso 8 — verde y tipos:**

```bash
bash "$S/verificar.sh" denuncia-fotos-y-callejero 2 'npx vitest run resources/js/publico/components/denuncia/reducirFoto.test.ts resources/js/publico/components/denuncia/FotosDelHecho.test.tsx resources/js/publico/components/denuncia/Formulario.test.tsx'
bash "$S/verificar.sh" denuncia-fotos-y-callejero 2 'npx tsc --noEmit'
bash "$S/verificar.sh" denuncia-fotos-y-callejero 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/ParidadDeLosDosCaminosDeDenunciaTest.php'
```

**Paso 9 — commit:**

```bash
git add -- resources/js/publico/components/denuncia/reducirFoto.ts resources/js/publico/components/denuncia/reducirFoto.test.ts
git commit --only -- resources/js/publico/components/denuncia/reducirFoto.ts resources/js/publico/components/denuncia/reducirFoto.test.ts resources/js/publico/components/denuncia/FotosDelHecho.tsx resources/js/publico/components/denuncia/FotosDelHecho.test.tsx resources/js/publico/components/denuncia/Formulario.tsx resources/js/publico/components/denuncia/Formulario.test.tsx -m "fix(denuncia): la foto se reduce en el teléfono antes de subir y el selector acepta cualquier imagen"
```

**Aceptación:** una foto de 4080×3072 entra a la lista como JPEG de 2000×1506; sin `createImageBitmap` viaja el original si es JPG/PNG/WEBP por contenido; un HEIC ilegible o un PDF se rechazan con texto en `role="alert"`; el campo es `accept="image/*"` sin `capture`; mientras se preparan, el botón dice «Preparando las fotos…» y está deshabilitado. El Blade sin JavaScript no cambió.

## Tarea 3: no se llama a OSRM sin coordenadas válidas

**Archivos:**

- Nuevo: `tests/Unit/OsrmProximidadSinDestinosTest.php`
- Modificar: `app/Services/Despacho/OsrmProximidad.php`

**Paso 1 — el test, completo (crear `tests/Unit/OsrmProximidadSinDestinosTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Services\Despacho\HaversineProximidad;
use App\Services\Despacho\OsrmProximidad;
use App\Services\Despacho\ProximidadResiliente;
use Illuminate\Database\Eloquent\Collection;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Log;
use Tests\TestCase;

// Igual que OsrmProximidadTest: necesita el contenedor (config y el facade Http).
uses(TestCase::class);

/*
 * Producción, 18-nov-2026, 08:14: tres «OSRM no respondió; se degrada a
 * distancia en línea recta» con código 400, con una patrulla recién abierta.
 *
 * El servicio `table` de OSRM exige al menos DOS coordenadas. Con una patrulla
 * que todavía no reporta posición, la petición salía sólo con la del incidente
 * y OSRM contestaba 400: no era una caída, era una petición mal armada. Sin a
 * quién medir no hay nada que preguntar.
 */

/** OSRM contestando lo que contesta de verdad a una petición inválida. */
function osrmQueRechaza(): void
{
    Http::fake(['*' => Http::response(['code' => 'InvalidQuery', 'message' => 'Number of coordinates needs to be at least two.'], 400)]);
}

it('sin ningún turno no llama a OSRM y devuelve la lista vacía', function () {
    osrmQueRechaza();

    expect((new OsrmProximidad)->masCercanas(-34.0641, -70.7391, new Collection))->toHaveCount(0);

    Http::assertNothingSent();
});

it('con turnos que todavía no reportan posición no llama a OSRM', function () {
    osrmQueRechaza();

    $turnos = new Collection([
        turnoEnPosicion(null, null, 'M-07'),
        turnoEnPosicion(null, null, 'M-08'),
    ]);

    expect((new OsrmProximidad)->masCercanas(-34.0641, -70.7391, $turnos))->toHaveCount(0);

    Http::assertNothingSent();
});

it('con un origen que no es una coordenada utilizable no llama a OSRM', function (float $lat, float $lng) {
    osrmQueRechaza();

    $turnos = new Collection([turnoEnPosicion(-34.0672, -70.7271, 'M-01')]);

    expect((new OsrmProximidad)->masCercanas($lat, $lng, $turnos))->toHaveCount(0);

    Http::assertNothingSent();
})->with([
    'cero, cero (un GPS sin fijar)' => [0.0, 0.0],
    'latitud fuera de rango (lat y lng cruzadas)' => [-170.7391, -34.0641],
    'longitud fuera de rango' => [-34.0641, 250.0],
    'no es un número' => [NAN, -70.7391],
]);

it('un móvil en 0,0 no entra a la petición, y el orden sigue siendo longitud,latitud', function () {
    Http::fake(['*' => Http::response(['code' => 'Ok', 'durations' => [[0.0, 180.0]], 'distances' => [[0.0, 1500.0]]])]);

    $turnos = new Collection([
        turnoEnPosicion(0.0, 0.0, 'M-09'),
        turnoEnPosicion(-34.0672, -70.7271, 'M-01'),
    ]);

    $resultado = (new OsrmProximidad)->masCercanas(-34.0641, -70.7391, $turnos);

    Http::assertSentCount(1);
    Http::assertSent(fn (Request $peticion): bool => str_contains(
        rawurldecode($peticion->url()),
        '/table/v1/car/-70.7391,-34.0641;-70.7271,-34.0672',
    ) && ! str_contains(rawurldecode($peticion->url()), ';0,0'));

    expect($resultado)->toHaveCount(1)
        ->and($resultado->first()->turno->vehiculoActual()->codigo)->toBe('M-01')
        ->and($resultado->first()->duracionS)->toBe(180.0)
        ->and($resultado->first()->distanciaM)->toBe(1500.0);
});

it('la central no registra una degradación cuando no hay a quién medir', function () {
    osrmQueRechaza();
    Log::spy();

    $resultado = (new ProximidadResiliente(new OsrmProximidad, new HaversineProximidad))
        ->masCercanas(-34.0641, -70.7391, new Collection([turnoEnPosicion(null, null, 'M-07')]));

    expect($resultado)->toHaveCount(0);

    Http::assertNothingSent();
    Log::shouldNotHaveReceived('warning');
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" denuncia-fotos-y-callejero 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/OsrmProximidadSinDestinosTest.php'
```

Esperado: falla (hoy se envía la petición con una sola coordenada y `->throw()` lanza con el 400).

**Paso 3 — `app/Services/Despacho/OsrmProximidad.php`.** Dos cambios dentro de la clase:

1. Reemplazar el bloque que hoy va de la línea 41 a la 44 (la asignación de `$conPosicion`) por exactamente esto, que conserva los comentarios de arriba y agrega la guarda:

```php
        $conPosicion = $turnos
            ->map(fn (Turno $turno): array => ['turno' => $turno, 'vehiculo' => $turno->vehiculoActual()])
            ->filter(function (array $par): bool {
                $vehiculo = $par['vehiculo'];

                return $vehiculo !== null
                    && $vehiculo->tienePosicion()
                    && self::coordenadaUtilizable((float) $vehiculo->ultima_lat, (float) $vehiculo->ultima_lng);
            })
            ->values();

        // El servicio `table` de OSRM exige al menos DOS coordenadas: con el
        // incidente solo contesta 400 (producción, 18-nov-2026, una patrulla
        // recién abierta que aún no reportaba posición). Eso no es una caída
        // de OSRM, así que no se le pregunta: sin a quién medir, o sin un
        // origen utilizable, la respuesta es «nadie», sin excepción y sin
        // degradar a línea recta contra un punto inventado.
        if ($conPosicion->isEmpty() || ! self::coordenadaUtilizable($lat, $lng)) {
            /** @var Collection<int, TurnoCercano> $nadie */
            $nadie = new Collection;

            return $nadie;
        }
```

2. Agregar al final de la clase (después del cierre de `masCercanas()`, antes de la llave final) el método:

```php

    /**
     * ¿Sirve como coordenada para rutear? Finita, dentro de rango y que no sea
     * (0, 0): eso es un GPS sin fijar, no un punto de Graneros.
     */
    private static function coordenadaUtilizable(float $lat, float $lng): bool
    {
        return is_finite($lat) && is_finite($lng)
            && abs($lat) <= 90.0 && abs($lng) <= 180.0
            && ! ($lat === 0.0 && $lng === 0.0);
    }
```

No se toca la construcción de la URL (`"{$lng},{$lat}"`: el orden longitud,latitud es el correcto), ni `ProximidadResiliente`, ni `HaversineProximidad`, ni `OpcionesDeDespacho`.

**Paso 4 — verde, estilo y tipos:**

```bash
bash "$S/verificar.sh" denuncia-fotos-y-callejero 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/OsrmProximidadSinDestinosTest.php tests/Unit/OsrmProximidadTest.php tests/Unit/ProximidadResilienteTest.php tests/Unit/HaversineProximidadTest.php tests/Feature/DenunciaSinCoordenadasEnElCadTest.php'
bash "$S/verificar.sh" denuncia-fotos-y-callejero 3 './vendor/bin/pint --test app/Services/Despacho/OsrmProximidad.php tests/Unit/OsrmProximidadSinDestinosTest.php'
bash "$S/verificar.sh" denuncia-fotos-y-callejero 3 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Services/Despacho/OsrmProximidad.php'
```

**Paso 5 — commit:**

```bash
git add -- tests/Unit/OsrmProximidadSinDestinosTest.php
git commit --only -- tests/Unit/OsrmProximidadSinDestinosTest.php app/Services/Despacho/OsrmProximidad.php -m "fix(despacho): no se consulta a OSRM sin al menos un móvil con posición y un origen válido"
```

**Aceptación:** sin móviles con posición utilizable, o con un origen `0,0`/fuera de rango/no numérico, no sale ninguna petición HTTP ni se escribe el aviso de degradación; con móviles válidos la petición es la misma de antes.

## Tarea 4: el despliegue carga el callejero y el preflight avisa si falta

**Archivos:**

- Nuevo: `tests/Feature/CallejeroEnElDespliegueTest.php`
- Modificar: `app/Console/Commands/ImportarCalles.php` (argumento opcional)
- Modificar: `.github/workflows/imagen.yml` (una llamada después de los seeders)
- Modificar: `app/Console/Commands/PreflightDespliegue.php` (una comprobación nueva)
- Modificar: `tests/Feature/Console/PreflightDespliegueTest.php` (una línea de preparación, un `use` y tres casos nuevos al final)

Esta tarea NO necesita el archivo de datos (lo trae la Tarea 5): sus tests usan un callejero de muestra.

**Paso 1 — el test, completo (crear `tests/Feature/CallejeroEnElDespliegueTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Console\Commands\ImportarCalles;
use App\Models\Calle;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\File;

uses(RefreshDatabase::class);

/*
 * Producción, 18-nov-2026: el autocompletado de dirección no sugería nada
 * porque la tabla `calles` tenía 0 filas. El callejero sólo se cargaba a mano,
 * desde un archivo que no está en git ni en el servidor, y ningún despliegue
 * lo hacía.
 *
 * Lo que fija este archivo: `calles:importar` SIN argumento importa el
 * callejero versionado (`database/data/calles-graneros.geojson`), y el
 * despliegue lo llama después de sembrar los catálogos, sin caerse si falla.
 */

/** Un callejero de muestra en una carpeta `database` de prueba; devuelve esa carpeta. */
function callejeroDeMuestraEnDatabase(): string
{
    $carpeta = storage_path('framework/testing/callejero-en-el-despliegue');

    File::ensureDirectoryExists($carpeta.'/data');
    File::put($carpeta.'/'.ImportarCalles::ARCHIVO_VERSIONADO, json_encode([
        'type' => 'FeatureCollection',
        'features' => [
            ['type' => 'Feature', 'properties' => ['highway' => 'primary', 'name' => 'Avenida Estación'], 'geometry' => ['type' => 'LineString', 'coordinates' => [[-70.7300, -34.0660], [-70.7260, -34.0670]]]],
            ['type' => 'Feature', 'properties' => ['highway' => 'residential', 'name' => 'Calle Larga'], 'geometry' => ['type' => 'LineString', 'coordinates' => [[-70.7200, -34.0700], [-70.7190, -34.0710]]]],
        ],
    ], JSON_THROW_ON_ERROR));

    return $carpeta;
}

afterEach(function () {
    File::deleteDirectory(storage_path('framework/testing/callejero-en-el-despliegue'));
});

it('el callejero versionado vive en database/data', function () {
    expect(ImportarCalles::ARCHIVO_VERSIONADO)->toBe('data/calles-graneros.geojson');
});

it('sin argumento importa el callejero versionado', function () {
    $this->app->useDatabasePath(callejeroDeMuestraEnDatabase());

    $this->artisan('calles:importar')->assertSuccessful();

    expect(Calle::count())->toBe(2)
        ->and(Calle::query()->where('nombre_norm', 'avenida estacion')->exists())->toBeTrue();
});

it('sin argumento es idempotente: el despliegue lo repite sin duplicar', function () {
    $this->app->useDatabasePath(callejeroDeMuestraEnDatabase());

    $this->artisan('calles:importar')->assertSuccessful();
    $this->artisan('calles:importar')->assertSuccessful();

    expect(Calle::count())->toBe(2);
});

it('sin argumento y sin el archivo versionado falla diciendo qué archivo falta', function () {
    $carpeta = storage_path('framework/testing/callejero-en-el-despliegue');
    File::ensureDirectoryExists($carpeta);
    $this->app->useDatabasePath($carpeta);

    $this->artisan('calles:importar')
        ->expectsOutputToContain('calles-graneros.geojson')
        ->assertFailed();

    expect(Calle::count())->toBe(0);
});

it('con un archivo explícito sigue importando ese archivo', function () {
    $carpeta = callejeroDeMuestraEnDatabase();

    $this->artisan('calles:importar', ['archivo' => $carpeta.'/'.ImportarCalles::ARCHIVO_VERSIONADO])->assertSuccessful();

    expect(Calle::count())->toBe(2);
});

it('el despliegue importa el callejero después de sembrar los catálogos, y un fallo no lo tumba', function () {
    $flujo = (string) file_get_contents(base_path('.github/workflows/imagen.yml'));

    $siembra = strpos($flujo, '$EJEC db:seed --class=OnboardingToursSeeder --force');
    $importa = strpos($flujo, '$EJEC calles:importar || echo "::warning::');

    expect($siembra)->not->toBeFalse('El despliegue dejó de sembrar los catálogos.')
        ->and($importa)->not->toBeFalse('El despliegue no importa el callejero, o un fallo del callejero lo tumbaría.')
        ->and($importa)->toBeGreaterThan($siembra);
});

it('la imagen lleva la carpeta database: el archivo versionado llega al servidor', function () {
    $ignorados = array_map('trim', (array) file(base_path('.dockerignore'), FILE_IGNORE_NEW_LINES));

    expect($ignorados)->not->toContain('database')
        ->and($ignorados)->not->toContain('database/')
        ->and($ignorados)->not->toContain('database/data')
        ->and($ignorados)->not->toContain('*.geojson');
});
```

**Paso 2 — `tests/Feature/Console/PreflightDespliegueTest.php`.** Tres cambios:

1. Agregar el import, en orden alfabético, antes de `use Illuminate\Foundation\Testing\RefreshDatabase;`:
   ```php
   use App\Models\Calle;
   ```
2. Dentro del `beforeEach`, justo después de la línea `config()->set('health.notifications.mail.to', 'alertas@example.test');`, agregar:
   ```php

       // El callejero cargado, que es lo que el preflight espera. Los casos del
       // final lo vacían a propósito.
       Calle::factory()->create();
   ```
3. Agregar AL FINAL del archivo:
   ```php

   /*
    * El callejero (producción, 18-nov-2026): con la tabla `calles` vacía el
    * autocompletado de dirección de la denuncia y del panel no sugiere nada, y
    * nada lo delataba. Es un AVISO: no impide despachar.
    */
   it('avisa, sin fallar, cuando la tabla de calles está vacía', function () {
       Calle::query()->delete();

       $codigo = Artisan::call('app:preflight-despliegue');
       $salida = Artisan::output();

       expect($codigo)->toBe(0)
           ->and($salida)->toContain('Callejero')
           ->toContain('calles:importar')
           ->toContain('1 aviso')
           ->toContain('Preflight OK');
   });

   it('con calles cargadas dice cuántas y no avisa', function () {
       $codigo = Artisan::call('app:preflight-despliegue');
       $salida = Artisan::output();

       expect($codigo)->toBe(0)
           ->and($salida)->toContain('Callejero: 1 calle')
           ->not->toContain('aviso(s)');
   });

   it('con --solo-infra no mira el callejero', function () {
       Calle::query()->delete();

       $codigo = Artisan::call('app:preflight-despliegue', ['--solo-infra' => true]);

       expect($codigo)->toBe(0)
           ->and(Artisan::output())->not->toContain('Callejero');
   });
   ```

**Paso 3 — rojo:**

```bash
bash "$S/verificar.sh" denuncia-fotos-y-callejero 4 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CallejeroEnElDespliegueTest.php tests/Feature/Console/PreflightDespliegueTest.php'
```

Esperado: falla (no existe `ImportarCalles::ARCHIVO_VERSIONADO`; el preflight no nombra el callejero).

**Paso 4 — `app/Console/Commands/ImportarCalles.php`.** Tres cambios:

1. Reemplazar la línea de la firma (hoy la 21) por:
   ```php
       protected $signature = 'calles:importar {archivo? : GeoJSON con los tramos w/highway; sin él, el callejero versionado en database/data}';
   ```
2. Debajo de la constante `TIPOS_DE_CALLE` (hoy la línea 25) agregar:
   ```php

       /**
        * El callejero versionado, relativo a `database/`: las calles con nombre
        * de la comuna (datos de OpenStreetMap, ODbL). Es lo que importa el
        * despliegue; lo genera `docker/teselas/descargar-callejero.mjs`.
        */
       public const ARCHIVO_VERSIONADO = 'data/calles-graneros.geojson';
   ```
3. Reemplazar la línea `$ruta = (string) $this->argument('archivo');` (hoy la 29) por:
   ```php
           $archivo = $this->argument('archivo');
           $ruta = is_string($archivo) && $archivo !== '' ? $archivo : database_path(self::ARCHIVO_VERSIONADO);
   ```
   y actualizar el docblock de la clase: la primera frase `Carga el callejero desde el GeoJSON que produce docker/teselas/preparar-teselas.sh.` pasa a `Carga el callejero desde un GeoJSON: sin argumento, el versionado en database/data/calles-graneros.geojson (lo que corre el despliegue); con argumento, el que produce docker/teselas/preparar-teselas.sh.`

El resto del comando (filtro de tipos, promedio de tramos, `updateOrCreate`) no se toca.

**Paso 5 — `.github/workflows/imagen.yml`.** Justo DESPUÉS de la línea `          $EJEC db:seed --class=OnboardingToursSeeder --force` (hoy la 824) y ANTES de `          $EJEC config:cache`, insertar, con la misma sangría de 10 espacios:

```yaml
          # El callejero del autocompletado de dirección (denuncia y panel).
          # Idempotente (updateOrCreate por nombre): se repite en cada
          # despliegue. Sin argumento importa el archivo versionado en
          # database/data, que viaja dentro de la imagen. Un fallo acá NO
          # tumba el despliegue: sin callejero la dirección se escribe a mano.
          $EJEC calles:importar || echo "::warning::El callejero no se pudo importar: el autocompletado de dirección queda sin sugerencias. Ver docs/DESPLIEGUE.md, «Teselas y callejero propios»."
```

No se toca ninguna otra línea del workflow.

**Paso 6 — `app/Console/Commands/PreflightDespliegue.php`.** Cuatro cambios:

1. Agregar el import, en orden alfabético, antes de `use App\Support\Salud\DestinatarioDeAlertas;`:
   ```php
   use App\Models\Calle;
   ```
2. En `handle()`, dentro del `if (! $this->option('solo-infra'))`, después de `$this->verificarDestinatarioDeAlertas();` agregar:
   ```php
               $this->verificarCallejero();
   ```
3. Cambiar la descripción (`$description`) a: `'Verifica base de datos, Redis, Reverb, almacenamiento, destinatario de alertas y callejero antes de reiniciar los contenedores.'`
4. Agregar el método, justo antes de `private function avisar(`:
   ```php
       /**
        * El callejero: que la tabla `calles` tenga filas.
        *
        * Vacía, el autocompletado de dirección de la denuncia y del panel no
        * sugiere nada y nada lo delata (producción, 18-nov-2026). Es un AVISO y
        * no un fallo: sin callejero la dirección se escribe a mano y se despacha
        * igual. Lo carga el despliegue con `calles:importar`.
        */
       private function verificarCallejero(): void
       {
           try {
               $calles = Calle::query()->count();
           } catch (Throwable $e) {
               $this->avisar('Callejero', 'no se pudo contar la tabla `calles`: '.$this->mensajeDe($e));

               return;
           }

           if ($calles === 0) {
               $this->avisar('Callejero', 'la tabla `calles` está vacía: el autocompletado de dirección no sugiere nada. Cárgala con `php artisan calles:importar`');

               return;
           }

           $this->pasar('Callejero', $calles.' calle(s) cargada(s)');
       }

   ```

**Paso 7 — verde, estilo y tipos:**

```bash
bash "$S/verificar.sh" denuncia-fotos-y-callejero 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CallejeroEnElDespliegueTest.php tests/Feature/Console/PreflightDespliegueTest.php tests/Feature/CallejeroTest.php tests/Unit/WorkflowDeDespliegueTest.php tests/Feature/DespliegueTrasElCiTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/MigracionesNoAutomaticasEnProduccionTest.php'
bash "$S/verificar.sh" denuncia-fotos-y-callejero 4 './vendor/bin/pint --test app/Console/Commands/ImportarCalles.php app/Console/Commands/PreflightDespliegue.php tests/Feature/CallejeroEnElDespliegueTest.php tests/Feature/Console/PreflightDespliegueTest.php'
bash "$S/verificar.sh" denuncia-fotos-y-callejero 4 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Console/Commands/ImportarCalles.php app/Console/Commands/PreflightDespliegue.php'
```

**Paso 8 — commit:**

```bash
git add -- tests/Feature/CallejeroEnElDespliegueTest.php
git commit --only -- tests/Feature/CallejeroEnElDespliegueTest.php tests/Feature/Console/PreflightDespliegueTest.php app/Console/Commands/ImportarCalles.php app/Console/Commands/PreflightDespliegue.php .github/workflows/imagen.yml -m "fix(callejero): el despliegue importa el callejero versionado y el preflight avisa si la tabla está vacía"
```

**Aceptación:** `calles:importar` sin argumento importa `database/data/calles-graneros.geojson` y falla nombrándolo si no existe; `imagen.yml` lo llama después de los seeders con `|| echo "::warning::…"`; el preflight avisa (sin fallar) con la tabla vacía y dice cuántas calles hay cuando las hay.

## Tarea 5: el callejero de Graneros, versionado (NECESITA RED)

**Archivos:**

- Nuevo: `docker/teselas/descargar-callejero.mjs`
- Nuevo: `database/data/calles-graneros.geojson` (lo ESCRIBE el script; nunca a mano)
- Nuevo: `tests/Feature/CallejeroVersionadoTest.php`

**Regla de esta tarea, sin excepciones:** el archivo de datos sólo puede salir de ejecutar el script contra Overpass. **Si no hay red, si Overpass no responde o si el script termina con error: NO se crea el archivo, NO se inventan calles, NO se copia el callejero de muestra de los tests.** Se escribe `.superpowers/minimax/denuncia-fotos-y-callejero/bloqueo.md` con la salida literal del script, se hace commit sólo del script y del test (Paso 6, variante «sin datos») y se sigue con la Tarea 6. El arquitecto genera el archivo después. Depende de la Tarea 4 (usa `ImportarCalles::ARCHIVO_VERSIONADO`).

**Paso 1 — el test, completo (crear `tests/Feature/CallejeroVersionadoTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Console\Commands\ImportarCalles;
use App\Models\Calle;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

/*
 * El callejero que viaja en la imagen: las calles con nombre de la comuna de
 * Graneros, de OpenStreetMap (ODbL), reducidas a nombre, tipo y geometría.
 *
 * Lo genera `docker/teselas/descargar-callejero.mjs`. Estos candados no
 * nombran ninguna calle: comprueban forma, tamaño, atribución y que TODO caiga
 * dentro de la zona, para que un archivo de otra comuna o inventado no pase.
 */

/** @return array<string, mixed> */
function callejeroVersionado(): array
{
    $ruta = database_path(ImportarCalles::ARCHIVO_VERSIONADO);

    expect(is_file($ruta))->toBeTrue("Falta {$ruta}: se genera con `node docker/teselas/descargar-callejero.mjs` (necesita red).");

    /** @var array<string, mixed> $datos */
    $datos = json_decode((string) file_get_contents($ruta), true, 512, JSON_THROW_ON_ERROR);

    return $datos;
}

it('es un FeatureCollection con la atribución de OpenStreetMap y su licencia', function () {
    $datos = callejeroVersionado();

    expect($datos['type'] ?? null)->toBe('FeatureCollection')
        ->and((string) ($datos['atribucion'] ?? ''))->toContain('OpenStreetMap')
        ->and((string) ($datos['atribucion'] ?? ''))->toContain('ODbL')
        ->and((string) ($datos['fuente'] ?? ''))->toContain('Graneros');
});

it('pesa poco: es un archivo reducido, no el extracto completo', function () {
    expect(filesize(database_path(ImportarCalles::ARCHIVO_VERSIONADO)))->toBeLessThan(600 * 1024);
});

it('cada tramo trae sólo nombre y tipo, y una línea con al menos dos puntos dentro de la zona de Graneros', function () {
    $tramos = callejeroVersionado()['features'] ?? [];

    expect($tramos)->toBeArray()
        ->and(count($tramos))->toBeGreaterThanOrEqual(400);

    foreach ($tramos as $tramo) {
        expect(array_keys($tramo['properties']))->toBe(['name', 'highway'])
            ->and(trim((string) $tramo['properties']['name']))->not->toBe('')
            ->and($tramo['geometry']['type'])->toBe('LineString')
            ->and(count($tramo['geometry']['coordinates']))->toBeGreaterThanOrEqual(2);

        foreach ($tramo['geometry']['coordinates'] as [$lng, $lat]) {
            // La caja del extracto de OSRM (docker/osrm/preparar-datos.sh): más
            // ancha que la comuna, pero deja fuera cualquier otra ciudad.
            expect($lng)->toBeGreaterThanOrEqual(-70.90)->toBeLessThanOrEqual(-70.60)
                ->and($lat)->toBeGreaterThanOrEqual(-34.20)->toBeLessThanOrEqual(-33.95);
        }
    }
});

it('importado sin argumento deja el callejero de la comuna en la tabla, sin duplicar al repetir', function () {
    $this->artisan('calles:importar')->assertSuccessful();

    $cargadas = Calle::count();

    expect($cargadas)->toBeGreaterThanOrEqual(250);

    $this->artisan('calles:importar')->assertSuccessful();

    expect(Calle::count())->toBe($cargadas);
});

it('una calle del archivo aparece al sugerir por sus primeras letras', function () {
    $this->artisan('calles:importar')->assertSuccessful();

    // Una calle cualquiera del propio archivo, con nombre de 6 letras o más.
    $nombre = collect(callejeroVersionado()['features'])
        ->map(fn (array $tramo): string => (string) $tramo['properties']['name'])
        ->first(fn (string $nombre): bool => mb_strlen(Calle::normalizar($nombre)) >= 6);

    expect($nombre)->not->toBeNull();

    $sugeridas = Calle::sugerencias(mb_substr(Calle::normalizar((string) $nombre), 0, 5));

    expect($sugeridas)->not->toBeEmpty();
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" denuncia-fotos-y-callejero 5 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CallejeroVersionadoTest.php'
```

Esperado: falla (no existe `database/data/calles-graneros.geojson`).

**Paso 3 — crear `docker/teselas/descargar-callejero.mjs`, completo:**

```js
#!/usr/bin/env node
/*
 * Descarga el callejero de la comuna de Graneros desde OpenStreetMap (Overpass)
 * y lo deja REDUCIDO en database/data/calles-graneros.geojson, que se versiona
 * y viaja dentro de la imagen. Lo importa `php artisan calles:importar`.
 *
 *   node docker/teselas/descargar-callejero.mjs
 *
 * Qué trae: sólo las vías con nombre de los tipos que sirven para despachar
 * (los mismos de ImportarCalles::TIPOS_DE_CALLE), dentro del LÍMITE
 * ADMINISTRATIVO de la comuna -no de una caja, que arrastra calles de las
 * comunas vecinas-. De cada una: nombre, tipo y la geometría a 5 decimales
 * (~1 m). Nada más.
 *
 * Datos © colaboradores de OpenStreetMap, bajo la Open Database License (ODbL)
 * 1.0. La atribución va dentro del archivo.
 *
 * Si algo falla NO escribe nada: un callejero a medias es peor que ninguno.
 * No se edita el archivo a mano ni se inventan calles: se vuelve a correr.
 */
import { mkdirSync, writeFileSync } from 'node:fs';
import { dirname, resolve } from 'node:path';
import { fileURLToPath } from 'node:url';

const RAIZ = resolve(dirname(fileURLToPath(import.meta.url)), '../..');
const SALIDA = resolve(RAIZ, 'database/data/calles-graneros.geojson');
const SERVIDOR = 'https://overpass-api.de/api/interpreter';

// Los mismos tipos que acepta ImportarCalles::TIPOS_DE_CALLE.
const TIPOS = ['primary', 'secondary', 'tertiary', 'residential', 'unclassified', 'living_street', 'trunk', 'primary_link', 'secondary_link', 'tertiary_link', 'pedestrian'];

const CONSULTA = [
    '[out:json][timeout:60];',
    'area["ISO3166-1"="CL"][admin_level=2]->.cl;',
    'rel(area.cl)["boundary"="administrative"]["admin_level"="8"]["name"="Graneros"];',
    'map_to_area->.comuna;',
    `way(area.comuna)["highway"~"^(${TIPOS.join('|')})$"]["name"];`,
    'out tags geom;',
].join('');

// Menos que esto no es el callejero de la comuna: es una respuesta a medias.
const MINIMO_DE_TRAMOS = 400;

const redondear = (numero) => Math.round(numero * 1e5) / 1e5;

function fallar(mensaje) {
    console.error(`ERROR: ${mensaje}`);
    console.error('No se escribió nada. Sin red, esta tarea queda bloqueada: no se inventan datos.');
    process.exit(1);
}

let respuesta;

try {
    respuesta = await fetch(SERVIDOR, {
        method: 'POST',
        // Overpass responde 406 a una petición sin User-Agent.
        headers: { 'Content-Type': 'application/x-www-form-urlencoded', 'User-Agent': 'callejero-municipal/1.0' },
        body: `data=${encodeURIComponent(CONSULTA)}`,
        signal: AbortSignal.timeout(120000),
    });
} catch (error) {
    fallar(`no se pudo conectar con Overpass (${error instanceof Error ? error.message : String(error)}).`);
}

if (!respuesta.ok) {
    fallar(`Overpass respondió ${respuesta.status}.`);
}

let datos;

try {
    datos = await respuesta.json();
} catch {
    fallar('la respuesta de Overpass no es JSON.');
}

const elementos = Array.isArray(datos?.elements) ? datos.elements : [];

const tramos = elementos
    .filter((e) => e.type === 'way'
        && typeof e.tags?.name === 'string' && e.tags.name.trim() !== ''
        && TIPOS.includes(e.tags?.highway)
        && Array.isArray(e.geometry) && e.geometry.length >= 2)
    .sort((a, b) => a.tags.name.localeCompare(b.tags.name, 'es') || a.id - b.id)
    .map((e) => ({
        type: 'Feature',
        properties: { name: e.tags.name.trim(), highway: e.tags.highway },
        geometry: { type: 'LineString', coordinates: e.geometry.map((p) => [redondear(p.lon), redondear(p.lat)]) },
    }));

if (tramos.length < MINIMO_DE_TRAMOS) {
    fallar(`Overpass devolvió ${tramos.length} tramos con nombre; se esperaban al menos ${MINIMO_DE_TRAMOS}.`);
}

const cabecera = {
    type: 'FeatureCollection',
    atribucion: '© colaboradores de OpenStreetMap. Datos bajo la Open Database License (ODbL) 1.0: https://www.openstreetmap.org/copyright',
    fuente: 'Overpass API: vías con nombre dentro del límite administrativo (admin_level=8) de la comuna de Graneros, Chile',
    datos_al: String(datos?.osm3s?.timestamp_osm_base ?? ''),
    features: [],
};

// Un tramo por línea: un cambio en OSM se lee en el diff de git.
const texto = `${JSON.stringify(cabecera).replace('"features":[]', `"features":[\n${tramos.map((t) => JSON.stringify(t)).join(',\n')}\n]`)}\n`;

mkdirSync(dirname(SALIDA), { recursive: true });
writeFileSync(SALIDA, texto);

const nombres = new Set(tramos.map((t) => t.properties.name));
console.log(`Listo: ${tramos.length} tramos, ${nombres.size} nombres, ${texto.length} bytes en ${SALIDA}`);
```

**Paso 4 — generar el archivo (necesita red):**

```bash
bash "$S/verificar.sh" denuncia-fotos-y-callejero 5 'node docker/teselas/descargar-callejero.mjs'
```

Esperado: `Listo: … tramos, … nombres, … bytes en …/database/data/calles-graneros.geojson` (el 18-nov-2026: 566 tramos, 328 nombres, ~144 KB). Si termina con `ERROR:` → aplicar la regla de arriba (bloqueo, sin archivo) y saltar al Paso 6, variante «sin datos».

**Paso 5 — verde y estilo:**

```bash
bash "$S/verificar.sh" denuncia-fotos-y-callejero 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CallejeroVersionadoTest.php tests/Feature/CallejeroEnElDespliegueTest.php tests/Feature/Publico/CallesPublicasTest.php'
bash "$S/verificar.sh" denuncia-fotos-y-callejero 5 './vendor/bin/pint --test tests/Feature/CallejeroVersionadoTest.php'
```

**Paso 6 — commit.** Con datos:

```bash
git add -- docker/teselas/descargar-callejero.mjs database/data/calles-graneros.geojson tests/Feature/CallejeroVersionadoTest.php
git commit --only -- docker/teselas/descargar-callejero.mjs database/data/calles-graneros.geojson tests/Feature/CallejeroVersionadoTest.php -m "feat(callejero): callejero de Graneros versionado (OpenStreetMap, ODbL) y el script que lo descarga"
```

Variante «sin datos» (sólo si el Paso 4 falló por red): NO se hace commit del test (quedaría rojo en la suite) ni del archivo; sólo del script:

```bash
git add -- docker/teselas/descargar-callejero.mjs
git commit --only -- docker/teselas/descargar-callejero.mjs -m "feat(callejero): script que descarga el callejero de Graneros desde OpenStreetMap"
```

y el test `tests/Feature/CallejeroVersionadoTest.php` se deja en el directorio de trabajo SIN versionar, anotado en `bloqueo.md` junto con la salida del script.

**Aceptación:** `database/data/calles-graneros.geojson` existe, lo escribió el script, pesa menos de 600 KB, lleva la atribución ODbL, todos sus puntos caen en la zona de Graneros y al importarlo quedan al menos 250 calles. O bien: `bloqueo.md` con el error de red y ningún dato inventado.

## Tarea 6: el buscador de calles dice cuando no tiene nada que sugerir

**Archivos:**

- Nuevo: `resources/js/publico/components/denuncia/Callejero.sinSugerencias.test.tsx`
- Modificar: `resources/js/publico/components/denuncia/Callejero.tsx`

**Paso 1 — el test, completo (crear `resources/js/publico/components/denuncia/Callejero.sinSugerencias.test.tsx`):**

```tsx
/**
 * El callejero no se queda mudo (prueba en terreno, 18-nov-2026).
 *
 * Con la tabla de calles vacía el servidor contestaba una lista vacía y el
 * campo no decía nada: el vecino esperaba una lista que no iba a llegar. Ahora
 * hay una región de estado que dice, en texto, que no hay sugerencias y qué
 * hacer -escribir la dirección abajo-.
 */
import { act, fireEvent, render, screen } from '@testing-library/react';
import { afterEach, describe, expect, it, vi } from 'vitest';
import { Callejero } from './Callejero';

const SIN_RESULTADOS = 'No encontramos esa calle en nuestra lista. Escribe la dirección completa en el campo de abajo.';
const SIN_SERVICIO = 'No pudimos buscar calles ahora. Escribe la dirección completa en el campo de abajo.';

async function teclear(texto: string) {
    fireEvent.change(screen.getByRole('combobox', { name: /calle/i }), { target: { value: texto } });
    await act(async () => {
        await new Promise((resolver) => setTimeout(resolver, 350));
    });
}

describe('Callejero sin sugerencias', () => {
    afterEach(() => {
        vi.unstubAllGlobals();
        vi.restoreAllMocks();
    });

    it('tiene una región de estado vacía antes de buscar, asociada al campo', () => {
        vi.stubGlobal('fetch', vi.fn());

        render(<Callejero url="/denuncia/calles" valor="" onCambiar={() => {}} onElegir={() => {}} />);

        const estado = screen.getByRole('status');
        expect(estado.textContent).toBe('');
        expect(screen.getByRole('combobox', { name: /calle/i }).getAttribute('aria-describedby')?.split(' ')).toContain(estado.id);
    });

    it('si el servidor no tiene esa calle lo dice en texto y deja la lista cerrada', async () => {
        vi.stubGlobal('fetch', vi.fn(async () => ({ ok: true, json: async () => ({ calles: [] }) })));

        render(<Callejero url="/denuncia/calles" valor="" onCambiar={() => {}} onElegir={() => {}} />);
        await teclear('zzzz');

        expect(screen.getByRole('status').textContent).toBe(SIN_RESULTADOS);
        expect(screen.getByRole('combobox', { name: /calle/i }).getAttribute('aria-expanded')).toBe('false');
    });

    it('si el servidor falla o no contesta lo dice en texto, sin culpar al vecino', async () => {
        vi.stubGlobal('fetch', vi.fn(async () => ({ ok: false, json: async () => ({}) })));

        render(<Callejero url="/denuncia/calles" valor="" onCambiar={() => {}} onElegir={() => {}} />);
        await teclear('esta');

        expect(screen.getByRole('status').textContent).toBe(SIN_SERVICIO);

        vi.stubGlobal('fetch', vi.fn(async () => {
            throw new TypeError('Failed to fetch');
        }));
        await teclear('estac');

        expect(screen.getByRole('status').textContent).toBe(SIN_SERVICIO);
    });

    it('el aviso se borra cuando llegan sugerencias y cuando el texto vuelve a tener menos de tres letras', async () => {
        vi.stubGlobal('fetch', vi.fn(async () => ({ ok: true, json: async () => ({ calles: [] }) })));

        render(<Callejero url="/denuncia/calles" valor="" onCambiar={() => {}} onElegir={() => {}} />);
        await teclear('zzzz');
        expect(screen.getByRole('status').textContent).toBe(SIN_RESULTADOS);

        vi.stubGlobal('fetch', vi.fn(async () => ({ ok: true, json: async () => ({ calles: [{ nombre: 'Avenida Estación', sector: null, lat: -34.0663, lng: -70.7281 }] }) })));
        await teclear('esta');
        expect(screen.getByRole('status').textContent).toBe('');
        expect(screen.getByRole('option', { name: /avenida estación/i })).toBeTruthy();

        vi.stubGlobal('fetch', vi.fn(async () => ({ ok: true, json: async () => ({ calles: [] }) })));
        await teclear('zzzz');
        expect(screen.getByRole('status').textContent).toBe(SIN_RESULTADOS);

        await teclear('zz');
        expect(screen.getByRole('status').textContent).toBe('');
    });
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" denuncia-fotos-y-callejero 6 --rojo 'npx vitest run resources/js/publico/components/denuncia/Callejero.sinSugerencias.test.tsx'
```

Esperado: falla (no existe la región `role="status"`).

**Paso 3 — `resources/js/publico/components/denuncia/Callejero.tsx`.** Cambios, en orden:

1. Después de la línea `export type CalleSugerida = { ... };` (línea 3) agregar:
   ```tsx

   type Aviso = 'ninguno' | 'sin-resultados' | 'sin-servicio';

   /** Lo que dice el campo cuando no hay lista que mostrar. En texto, no en color. */
   const TEXTO_DEL_AVISO: Record<Aviso, string> = {
       ninguno: '',
       'sin-resultados': 'No encontramos esa calle en nuestra lista. Escribe la dirección completa en el campo de abajo.',
       'sin-servicio': 'No pudimos buscar calles ahora. Escribe la dirección completa en el campo de abajo.',
   };
   ```
2. Junto a los otros ids (después de `const idAyuda = `${idBase}-ayuda`;`) agregar `const idEstado = `${idBase}-estado`;`, y junto a los otros estados (después de `const [abierta, setAbierta] = useState(false);`) agregar `const [aviso, setAviso] = useState<Aviso>('ninguno');`.
3. Reemplazar la función `buscar` entera (hoy líneas 52-83) por:
   ```tsx
       function buscar(texto: string) {
           if (temporizador.current) clearTimeout(temporizador.current);
           controlador.current?.abort();

           if (texto.trim().length < 3) {
               setSugerencias([]);
               setAbierta(false);
               setAviso('ninguno');

               return;
           }

           temporizador.current = setTimeout(async () => {
               const abortar = new AbortController();
               controlador.current = abortar;

               try {
                   const respuesta = await fetch(`${url}?q=${encodeURIComponent(texto.trim())}`, {
                       headers: { Accept: 'application/json' },
                       signal: abortar.signal,
                   });

                   if (!respuesta.ok) {
                       setSugerencias([]);
                       setAbierta(false);
                       setAviso('sin-servicio');

                       return;
                   }

                   const datos = (await respuesta.json()) as { calles?: CalleSugerida[] };
                   const calles = datos.calles ?? [];

                   setSugerencias(calles);
                   setActiva(-1);
                   setAbierta(calles.length > 0);
                   setAviso(calles.length > 0 ? 'ninguno' : 'sin-resultados');
               } catch {
                   // Una búsqueda cancelada por la siguiente tecla no es un fallo.
                   if (abortar.signal.aborted) return;

                   // Sin sugerencias el vecino sigue escribiendo, pero se le dice.
                   setSugerencias([]);
                   setAbierta(false);
                   setAviso('sin-servicio');
               }
           }, 300);
       }
   ```
4. En la función `elegir`, después de `setAbierta(false);` agregar `setAviso('ninguno');`.
5. En el `<input>`: `aria-describedby={idAyuda}` pasa a `aria-describedby={`${idAyuda} ${idEstado}`}`.
6. Justo DESPUÉS del cierre `</ul>` de la lista y ANTES de `{error ? (` agregar:
   ```tsx
               {/* Región viva que existe ANTES de tener algo que decir. */}
               <p id={idEstado} role="status" aria-live="polite" className="mt-1.5 text-sm text-[var(--sp-gris)]">
                   {TEXTO_DEL_AVISO[aviso]}
               </p>
   ```

**Paso 4 — verde y tipos:**

```bash
bash "$S/verificar.sh" denuncia-fotos-y-callejero 6 'npx vitest run resources/js/publico/components/denuncia/Callejero.sinSugerencias.test.tsx resources/js/publico/components/denuncia/Callejero.test.tsx resources/js/publico/components/denuncia/Formulario.test.tsx'
bash "$S/verificar.sh" denuncia-fotos-y-callejero 6 'npx tsc --noEmit'
```

**Paso 5 — commit:**

```bash
git add -- resources/js/publico/components/denuncia/Callejero.sinSugerencias.test.tsx
git commit --only -- resources/js/publico/components/denuncia/Callejero.sinSugerencias.test.tsx resources/js/publico/components/denuncia/Callejero.tsx -m "fix(denuncia): el buscador de calles dice en texto cuando no tiene sugerencias"
```

**Aceptación:** con lista vacía, error del servidor o fallo de red el campo muestra un texto en una región `role="status"` asociada al campo; con sugerencias o con menos de tres letras el texto desaparece.

## Tarea 7: panel — «Buscar calle» como selector buscable en vez de `datalist`

**Archivos:**

- Reemplazar entero: `tests/Feature/CallejeroEnElFormularioDelIncidenteTest.php`
- Modificar: `app/Filament/Resources/Incidentes/Schemas/IncidenteForm.php` (el campo `direccion` de la sección «Dónde», líneas 138-162)

**Paso 1 — el test, completo (REEMPLAZAR entero `tests/Feature/CallejeroEnElFormularioDelIncidenteTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Enums\ProcedenciaUbicacion;
use App\Filament\Resources\Incidentes\Pages\CreateIncidente;
use App\Models\Calle;
use App\Models\User;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Filament\Forms\Components\Select;
use Filament\Forms\Components\TextInput;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Log;
use Livewire\Livewire;
use Spatie\Activitylog\Models\Activity;

uses(RefreshDatabase::class);

/*
 * El callejero en el formulario del incidente (panel).
 *
 * Era un `datalist` sobre «Dirección» con `live(debounce)`: en Chrome de
 * Android cada pausa al teclear re-renderizaba el campo y la lista nativa se
 * cerraba o no aparecía (prueba en terreno, 18-nov-2026). Ahora hay un
 * selector buscable «Buscar calle» -la búsqueda no re-renderiza el
 * formulario- que NO se guarda: ayuda a escribir la dirección y a ubicar el
 * punto. «Dirección» sigue siendo texto libre.
 */

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();

    $operador = User::factory()->create();
    $operador->assignRole(Roles::OPERADOR);
    $this->actingAs($operador);

    Calle::factory()->create(['nombre' => 'Avenida Estación', 'nombre_norm' => 'avenida estacion', 'centro_lat' => -34.0670, 'centro_lng' => -70.7265]);
    Calle::factory()->create(['nombre' => 'Avenida Libertad', 'nombre_norm' => 'avenida libertad', 'centro_lat' => -34.0650, 'centro_lng' => -70.7350]);
});

/** @return array<string, string> */
function callesSugeridasEnElPanel(mixed $componente, string $texto): array
{
    $sugerencias = [];
    $componente->assertFormFieldExists('calle_sugerida', function (Select $campo) use (&$sugerencias, $texto): bool {
        $sugerencias = $campo->getSearchResults($texto);

        return true;
    });

    return $sugerencias;
}

it('el buscador sugiere calles de la tabla propia desde el tercer carácter', function () {
    $componente = Livewire::test(CreateIncidente::class);

    expect(callesSugeridasEnElPanel($componente, 'ave'))
        ->toBe(['Avenida Estación' => 'Avenida Estación', 'Avenida Libertad' => 'Avenida Libertad']);
});

it('el buscador no sugiere nada con menos de tres caracteres', function () {
    $componente = Livewire::test(CreateIncidente::class);

    expect(callesSugeridasEnElPanel($componente, 'av'))->toBe([]);
});

it('es un selector buscable, que no se guarda, y la dirección ya no usa datalist', function () {
    Livewire::test(CreateIncidente::class)
        ->assertFormFieldExists('calle_sugerida', fn (Select $campo): bool => $campo->isSearchable() && ! $campo->isDehydrated())
        ->assertFormFieldExists('direccion', fn (TextInput $campo): bool => $campo->getDatalistOptions() === null || $campo->getDatalistOptions() === []);
});

it('al elegir una calle con la dirección vacía escribe la dirección y precarga coordenadas y procedencia', function () {
    Livewire::test(CreateIncidente::class)
        ->set('data.calle_sugerida', 'Avenida Estación')
        ->assertSet('data.direccion', 'Avenida Estación')
        ->assertSet('data.latitud', -34.0670)
        ->assertSet('data.longitud', -70.7265)
        ->assertSet('data.origen_ubicacion', ProcedenciaUbicacion::Geocodificada->value);
});

it('al elegir una calle no pisa una dirección que ya estaba escrita, pero sí ubica el punto', function () {
    Livewire::test(CreateIncidente::class)
        ->set('data.direccion', 'Estación 450, casa azul del fondo')
        ->set('data.calle_sugerida', 'Avenida Estación')
        ->assertSet('data.direccion', 'Estación 450, casa azul del fondo')
        ->assertSet('data.latitud', -34.0670)
        ->assertSet('data.longitud', -70.7265);
});

it('un valor que no es una calle de la tabla no ubica nada y la validación lo rechaza sin reventar', function () {
    Livewire::test(CreateIncidente::class)
        ->set('data.calle_sugerida', 'Calle Que No Existe')
        ->assertSet('data.latitud', null)
        ->call('create')
        ->assertHasFormErrors(['calle_sugerida']);
});

it('una calle válida elegida no deja error en el buscador al validar el formulario', function () {
    Livewire::test(CreateIncidente::class)
        ->set('data.calle_sugerida', 'Avenida Estación')
        ->call('create')
        ->assertHasNoFormErrors(['calle_sugerida']);
});

it('deja escribir número y referencias libres en la dirección, sin limitarse al nombre de la calle', function () {
    Livewire::test(CreateIncidente::class)
        ->set('data.direccion', 'Avenida Estación 450, casa azul')
        ->assertSet('data.direccion', 'Avenida Estación 450, casa azul')
        ->assertSet('data.latitud', null);
});

it('escribir en la dirección el nombre exacto de una calle también precarga latitud, longitud y procedencia', function () {
    Livewire::test(CreateIncidente::class)
        ->set('data.direccion', 'Avenida Estación')
        ->assertSet('data.latitud', -34.0670)
        ->assertSet('data.longitud', -70.7265)
        ->assertSet('data.origen_ubicacion', ProcedenciaUbicacion::Geocodificada->value);
});

it('no registra lo que se teclea ni lo que se elige: ni bitácora ni log', function () {
    Log::spy();
    $antes = Activity::query()->count();

    $componente = Livewire::test(CreateIncidente::class)
        ->set('data.direccion', 'avenida est')
        ->set('data.calle_sugerida', 'Avenida Estación');

    callesSugeridasEnElPanel($componente, 'avenida est');

    expect(Activity::query()->count())->toBe($antes);
    Log::shouldNotHaveReceived('info');
    Log::shouldNotHaveReceived('debug');
    Log::shouldNotHaveReceived('notice');
});

it('mantiene Geocodificar como segunda opción', function () {
    Livewire::test(CreateIncidente::class)
        ->assertFormComponentActionExists('direccion', 'geocodificar');
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" denuncia-fotos-y-callejero 7 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CallejeroEnElFormularioDelIncidenteTest.php'
```

Esperado: falla (no existe el campo `calle_sugerida`).

**Paso 3 — `app/Filament/Resources/Incidentes/Schemas/IncidenteForm.php`.** Dentro de `Section::make('Dónde')`, en `->components([`, dos cambios. `Select`, `Get`, `Set`, `Calle` y `ProcedenciaUbicacion` ya están importados (líneas 9-25): no se agrega ningún `use`.

1. Insertar, como PRIMER elemento de la lista (antes de `TextInput::make('direccion')`), exactamente:

```php
                    // Callejero propio (F4-16), como selector buscable y no como
                    // datalist: en Chrome de Android el datalist con
                    // `live(debounce)` se cerraba al re-renderizarse el campo
                    // (prueba en terreno, 18-nov-2026). La búsqueda del Select
                    // no re-renderiza el formulario. Sin salir del servidor y
                    // sin registrar lo tecleado (Ley 21.719). No se guarda: es
                    // una ayuda para escribir «Dirección» y ubicar el punto.
                    Select::make('calle_sugerida')
                        ->label('Buscar calle')
                        ->placeholder('Escribe 3 letras de la calle')
                        ->helperText('Elige una calle de la lista: ubica el punto de inmediato. El número y las referencias se escriben en «Dirección».')
                        ->searchable()
                        ->searchDebounce(400)
                        ->searchPrompt('Escribe al menos 3 letras de la calle.')
                        ->searchingMessage('Buscando calles…')
                        ->noSearchResultsMessage('No encontramos esa calle. Escribe la dirección a mano en el campo de abajo.')
                        ->getSearchResultsUsing(fn (string $search): array => Calle::sugerencias($search)
                            ->pluck('nombre', 'nombre')
                            ->all())
                        // Obligatorio en un Select sin options(): Filament valida
                        // con esto que el valor sea una opción real.
                        ->getOptionLabelUsing(function (mixed $value): ?string {
                            if (! is_string($value) || $value === '') {
                                return null;
                            }

                            $nombre = Calle::query()->where('nombre', $value)->value('nombre');

                            return is_string($nombre) ? $nombre : null;
                        })
                        ->dehydrated(false)
                        ->live()
                        ->afterStateUpdated(function (mixed $state, Get $get, Set $set): void {
                            if (! is_string($state) || $state === '') {
                                return;
                            }

                            $calle = Calle::query()->where('nombre', $state)->first();

                            if ($calle === null) {
                                return;
                            }

                            // Nunca se pisa lo que ya estaba escrito: puede ser la
                            // dirección que dio el vecino, con número y referencias.
                            if (trim((string) $get('direccion')) === '') {
                                $set('direccion', $calle->nombre);
                            }

                            // El centro de la calle es aproximado (Geocodificada es
                            // la procedencia más cercana: «por dirección»; el
                            // operador confirma el punto).
                            $set('latitud', $calle->centro_lat);
                            $set('longitud', $calle->centro_lng);
                            $set('origen_ubicacion', ProcedenciaUbicacion::Geocodificada->value);
                        })
                        ->columnSpanFull(),
```

2. En `TextInput::make('direccion')`: reemplazar el bloque que hoy va desde `->helperText('Escribe desde 3 letras y elige …')` hasta el cierre de `->datalist(...)` (líneas 142-150) por exactamente:

```php
                        ->helperText('Texto libre: calle, número y referencias. Usa «Buscar calle» para ubicar el punto, o «Geocodificar» si la calle no está en la lista.')
                        // Sin datalist ni `live(debounce)` (ver «Buscar calle»). Al
                        // salir del campo, si el texto ES el nombre de una calle,
                        // se precarga su centro.
                        ->live(onBlur: true)
```

   El `->afterStateUpdated(...)` de `direccion` (líneas 151-162) y el `->suffixAction(...)` de «Geocodificar» quedan EXACTAMENTE como están.

**Paso 4 — verde, estilo y tipos:**

```bash
bash "$S/verificar.sh" denuncia-fotos-y-callejero 7 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CallejeroEnElFormularioDelIncidenteTest.php tests/Feature/DenunciaSinCoordenadasEnElCadTest.php tests/Feature/ErrorDelCampoEnlazadoAlCampoTest.php tests/Feature/TelefonoDelReportanteEnElPanelTest.php'
bash "$S/verificar.sh" denuncia-fotos-y-callejero 7 './vendor/bin/pint --test app/Filament/Resources/Incidentes/Schemas/IncidenteForm.php tests/Feature/CallejeroEnElFormularioDelIncidenteTest.php'
bash "$S/verificar.sh" denuncia-fotos-y-callejero 7 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Filament/Resources/Incidentes/Schemas/IncidenteForm.php'
```

**Paso 5 — commit:**

```bash
git commit --only -- tests/Feature/CallejeroEnElFormularioDelIncidenteTest.php app/Filament/Resources/Incidentes/Schemas/IncidenteForm.php -m "fix(panel): el callejero del incidente es un selector buscable en vez de datalist"
```

**Aceptación:** el formulario del incidente tiene «Buscar calle» (Select buscable, no se guarda) alimentado por `Calle::sugerencias()`; elegir una calle ubica el punto y escribe la dirección sólo si estaba vacía; «Dirección» ya no tiene `datalist` ni `live(debounce)`; «Geocodificar» sigue igual.

## Tarea 8: «¿Qué está pasando?» como opciones agrupadas, sin lista duplicada

**Archivos:**

- Nuevo: `resources/js/publico/components/denuncia/TipoDeHecho.tsx`
- Nuevo: `resources/js/publico/components/denuncia/TipoDeHecho.test.tsx`
- Nuevo: `tests/Feature/Publico/TiposDeHechoSinJavascriptTest.php`
- Modificar: `resources/js/publico/components/denuncia/Formulario.tsx` (import y el bloque del selector, líneas 316-347)
- Modificar: `resources/js/publico/components/denuncia/Formulario.test.tsx` (`completarConDatosValidos()` y el caso del catálogo)
- Modificar: `resources/views/denuncia/partials/formulario-sin-javascript.blade.php` (la lista `<dl>`, líneas 49-58)
- Modificar: `tests/Feature/ParidadDeLosDosCaminosDeDenunciaTest.php` (una línea: el archivo nuevo en la lista)
- Modificar: `e2e/tests/publico-accesibilidad.spec.ts` (tres puntos; NO se ejecuta en este plan)

**Contrato de `TipoDeHecho`:** `{ id, tipos, valor, onCambiar, error?, refDelGrupo? }`. `valor` y lo que entrega `onCambiar` son el id del tipo COMO CADENA (lo mismo que entregaba `evento.target.value` del `<select>`). El valor enviado y la validación no cambian.

**Paso 1 — test del componente, completo (crear `resources/js/publico/components/denuncia/TipoDeHecho.test.tsx`):**

```tsx
/**
 * «¿Qué está pasando?» como opciones agrupadas (nota del dueño, 18-nov-2026).
 *
 * En el teléfono, el `<select>` nativo dibujaba los títulos de grupo pegados a
 * las opciones y se confundían. Ahora cada tipo es un radio NATIVO dentro de
 * su categoría, la categoría es un encabezado que no se puede elegir, y bajo
 * el control se lee sólo la descripción del tipo elegido.
 *
 * jsdom no emula que Espacio o las flechas activen un radio: eso lo hace el
 * navegador con radios nativos del mismo `name`, y lo cobra el E2E
 * (`e2e/tests/publico-accesibilidad.spec.ts`). Acá se afirma lo que lo hace
 * posible -radios nativos, un solo `name`, enfocables- y lo que viaja.
 */
import { fireEvent, render, screen, within } from '@testing-library/react';
import { useState } from 'react';
import { describe, expect, it } from 'vitest';
import { TipoDeHecho, TIPOS_SIN_PLEGAR } from './TipoDeHecho';

type Tipo = App.Data.Publico.FormularioDeDenunciaData['tipos'][number];

const CORTO: Tipo[] = [
    { id: 1, nombre: 'Robo', grupo: 'Contra la propiedad', ayuda: 'Con violencia, intimidación o fuerza.', desvioA: null },
    { id: 2, nombre: 'Hurto', grupo: 'Contra la propiedad', ayuda: 'Se llevaron algo sin violencia.', desvioA: null },
    { id: 3, nombre: 'Violencia intrafamiliar', grupo: 'Personas', ayuda: 'Agresiones dentro de la familia.', desvioA: '149' },
];

const LARGO: Tipo[] = [
    ...CORTO,
    { id: 4, nombre: 'Delito sexual', grupo: 'Personas', ayuda: 'Abuso o agresión sexual.', desvioA: '1455' },
    { id: 5, nombre: 'Riña', grupo: 'Personas', ayuda: 'Pelea en la vía pública.', desvioA: null },
    { id: 6, nombre: 'Vehículo abandonado', grupo: 'Convivencia', ayuda: 'Un vehículo que lleva días sin moverse.', desvioA: null },
    { id: 7, nombre: 'Ruidos molestos', grupo: 'Convivencia', ayuda: 'Música o ruido fuera de horario.', desvioA: null },
    { id: 8, nombre: 'Consumo en vía pública', grupo: 'Convivencia', ayuda: 'Alcohol o drogas en la calle o la plaza.', desvioA: null },
    { id: 9, nombre: 'Comercio ambulante', grupo: 'Convivencia', ayuda: 'Venta en la vía pública sin permiso.', desvioA: null },
    { id: 10, nombre: 'Otro', grupo: 'Otros', ayuda: 'Cualquier otra situación: cuéntanos qué viste.', desvioA: null },
];

const elegidos: string[] = [];

function Envoltorio({ tipos, error, inicial = '' }: { tipos: Tipo[]; error?: string; inicial?: string }) {
    const [valor, setValor] = useState(inicial);

    return (
        <TipoDeHecho
            id="tipo"
            tipos={tipos}
            valor={valor}
            onCambiar={(id) => {
                elegidos.push(id);
                setValor(id);
            }}
            error={error}
        />
    );
}

function categoria(nombre: string): HTMLDetailsElement {
    return screen.getByText(nombre).closest('details') as HTMLDetailsElement;
}

describe('TipoDeHecho', () => {
    it('es un grupo de radios con su pregunta como nombre, obligatorio, y cada tipo es un radio nativo del mismo name', () => {
        render(<Envoltorio tipos={CORTO} />);

        const grupo = screen.getByRole('radiogroup', { name: /qué está pasando/i });
        expect(grupo.getAttribute('aria-required')).toBe('true');

        const radios = within(grupo).getAllByRole('radio') as HTMLInputElement[];
        expect(radios.map((radio) => radio.value)).toEqual(['1', '2', '3']);

        for (const radio of radios) {
            expect(radio.tagName).toBe('INPUT');
            expect(radio.type).toBe('radio');
            expect(radio.name).toBe('tipo_incidente_id');
            expect(radio.tabIndex).not.toBe(-1);
            expect(radio.disabled).toBe(false);
        }
    });

    it('los encabezados de categoría no son opciones: no hay radio ni opción con el nombre de un grupo', () => {
        render(<Envoltorio tipos={CORTO} />);

        for (const nombre of ['Contra la propiedad', 'Personas']) {
            const encabezado = screen.getByText(nombre);

            expect(encabezado.closest('summary')).not.toBeNull();
            expect(encabezado.closest('label')).toBeNull();
            expect(screen.queryByRole('radio', { name: nombre })).toBeNull();
            expect(screen.queryByRole('option', { name: nombre })).toBeNull();
        }

        // Tantas opciones como tipos: ninguna categoría se coló como opción.
        expect(screen.getAllByRole('radio')).toHaveLength(CORTO.length);
    });

    it('elegir con un clic entrega el id del tipo como cadena, el mismo valor que entregaba el select', () => {
        elegidos.length = 0;
        render(<Envoltorio tipos={CORTO} />);

        fireEvent.click(screen.getByRole('radio', { name: 'Violencia intrafamiliar' }));

        expect(elegidos).toEqual(['3']);
        expect((screen.getByRole('radio', { name: 'Violencia intrafamiliar' }) as HTMLInputElement).checked).toBe(true);
    });

    it('elegir desde el teclado entrega el mismo id: el radio recibe el foco y su activación es la nativa', () => {
        elegidos.length = 0;
        render(<Envoltorio tipos={CORTO} />);

        const radio = screen.getByRole('radio', { name: 'Hurto' }) as HTMLInputElement;
        radio.focus();
        expect(document.activeElement).toBe(radio);

        // Lo que el navegador despacha cuando se pulsa Espacio (o se llega con
        // las flechas) sobre un radio nativo enfocado.
        fireEvent.click(radio);

        expect(elegidos).toEqual(['2']);
        expect(radio.checked).toBe(true);
    });

    it('sólo se muestra la descripción del tipo elegido, asociada al grupo', () => {
        render(<Envoltorio tipos={CORTO} />);

        for (const tipo of CORTO) {
            expect(screen.queryByText(new RegExp(tipo.ayuda as string))).toBeNull();
        }

        fireEvent.click(screen.getByRole('radio', { name: 'Robo' }));

        const ayuda = screen.getByText(/Con violencia, intimidación o fuerza\./);
        expect(ayuda.textContent).toContain('Elegiste: Robo.');
        expect(screen.getByRole('radiogroup', { name: /qué está pasando/i }).getAttribute('aria-describedby')?.split(' ')).toContain(ayuda.id);
        expect(screen.queryByText(/Se llevaron algo sin violencia\./)).toBeNull();
        expect(screen.queryByText(/Agresiones dentro de la familia\./)).toBeNull();

        fireEvent.click(screen.getByRole('radio', { name: 'Hurto' }));

        expect(screen.getByText(/Se llevaron algo sin violencia\./)).toBeTruthy();
        expect(screen.queryByText(/Con violencia, intimidación o fuerza\./)).toBeNull();
    });

    it('con pocos tipos las categorías nacen abiertas', () => {
        expect(CORTO.length).toBeLessThanOrEqual(TIPOS_SIN_PLEGAR);

        render(<Envoltorio tipos={CORTO} />);

        expect(categoria('Contra la propiedad').open).toBe(true);
        expect(categoria('Personas').open).toBe(true);
    });

    it('con un catálogo largo nacen cerradas, y elegir un tipo deja abierta su categoría', () => {
        expect(LARGO.length).toBeGreaterThan(TIPOS_SIN_PLEGAR);

        render(<Envoltorio tipos={LARGO} />);

        for (const nombre of ['Contra la propiedad', 'Personas', 'Convivencia', 'Otros']) {
            expect(categoria(nombre).open).toBe(false);
        }

        fireEvent.click(screen.getByRole('radio', { name: 'Ruidos molestos', hidden: true }));

        expect(categoria('Convivencia').open).toBe(true);
        expect(categoria('Personas').open).toBe(false);
    });

    it('con un catálogo largo y un tipo ya elegido, su categoría nace abierta', () => {
        render(<Envoltorio tipos={LARGO} inicial="5" />);

        expect(categoria('Personas').open).toBe(true);
        expect(categoria('Convivencia').open).toBe(false);
        expect(screen.getByText(/Pelea en la vía pública\./)).toBeTruthy();
    });

    it('cada categoría dice cuántas opciones tiene, en texto', () => {
        render(<Envoltorio tipos={LARGO} />);

        expect(categoria('Otros').querySelector('summary')?.textContent).toContain('1 opción');
        expect(categoria('Convivencia').querySelector('summary')?.textContent).toContain('4 opciones');
    });

    it('el error de «elige un tipo» va en texto, en una alerta asociada al grupo', () => {
        render(<Envoltorio tipos={CORTO} error="Elige el tipo de hecho para poder registrar tu aviso." />);

        const grupo = screen.getByRole('radiogroup', { name: /qué está pasando/i });
        const error = screen.getByRole('alert');

        expect(error.textContent).toContain('Elige el tipo de hecho para poder registrar tu aviso.');
        expect(grupo.getAttribute('aria-invalid')).toBe('true');
        expect(grupo.getAttribute('aria-describedby')?.split(' ')).toContain(error.id);
    });

    it('el grupo puede recibir el foco por programa: ahí cae el foco del primer error', () => {
        render(<Envoltorio tipos={CORTO} />);

        const grupo = screen.getByRole('radiogroup', { name: /qué está pasando/i });
        grupo.focus();

        expect(document.activeElement).toBe(grupo);
    });

    it('cada opción tiene un área táctil de al menos 44 px de alto, y el encabezado también', () => {
        render(<Envoltorio tipos={CORTO} />);

        const etiqueta = screen.getByRole('radio', { name: 'Robo' }).closest('label') as HTMLLabelElement;
        const encabezado = screen.getByText('Personas').closest('summary') as HTMLElement;

        // `min-h-11` de Tailwind = 2.75rem = 44 px.
        expect(etiqueta.className).toContain('min-h-11');
        expect(encabezado.className).toContain('min-h-11');
    });
});
```

**Paso 2 — test del Blade, completo (crear `tests/Feature/Publico/TiposDeHechoSinJavascriptTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Models\TipoIncidente;
use Database\Seeders\TiposIncidenteSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

/*
 * El formulario sin JavaScript (nota del dueño, 18-nov-2026): bajo el selector
 * de tipo había una lista SIEMPRE visible con la descripción de todos los
 * tipos; en un teléfono de 360 px empujaba el resto del formulario varias
 * pantallas abajo. La lista sigue estando -sin JavaScript no se puede mostrar
 * sólo la del tipo elegido-, pero plegada.
 *
 * El control sigue siendo el `<select>` nativo con sus `<optgroup>`: es lo que
 * funciona sin JavaScript, y lo que se envía no cambia.
 */

beforeEach(function () {
    $this->seed(TiposIncidenteSeeder::class);
});

function htmlDeLaDenunciaSinJavascript(): string
{
    return (string) test()->get('/denuncia/sin-javascript')->assertOk()->getContent();
}

it('conserva el select nativo de tipo, obligatorio y con sus grupos', function () {
    $html = htmlDeLaDenunciaSinJavascript();

    expect($html)->toMatch('/<select(?=[^>]*\bid="tipo")(?=[^>]*\bname="tipo_incidente_id")(?=[^>]*\brequired\b)[^>]*>/')
        ->and($html)->toContain('<optgroup label="Personas">');

    $robo = TipoIncidente::where('codigo', 'robo')->firstOrFail();

    expect($html)->toMatch('/<option value="'.$robo->id.'"\s*>\s*'.preg_quote(e($robo->nombre), '/').'\s*<\/option>/');
});

it('la lista de descripciones va dentro de un details cerrado, con un resumen que dice qué es', function () {
    $html = htmlDeLaDenunciaSinJavascript();

    // Un <details> SIN el atributo `open`, cuyo contenido es la lista <dl>.
    expect($html)->toMatch('/<details(?![^>]*\bopen\b)[^>]*>\s*<summary[^>]*>\s*Ver qué significa cada tipo de hecho\s*<\/summary>\s*<dl\b/')
        ->and(substr_count($html, '<dl'))->toBe(1);

    // La lista no quedó suelta fuera del <details>.
    $sinElPlegable = (string) preg_replace('/<details\b.*?<\/details>/s', '', $html);

    expect($sinElPlegable)->not->toContain('<dt');
});

it('dentro del plegable siguen todas las descripciones', function () {
    $html = htmlDeLaDenunciaSinJavascript();

    preg_match('/<details\b.*?<\/details>/s', $html, $plegable);

    expect($plegable)->not->toBe([]);

    TipoIncidente::query()->where('codigo', 'robo')->orWhere('codigo', 'otro')->get()->each(function (TipoIncidente $tipo) use ($plegable): void {
        expect($plegable[0])->toContain(e((string) $tipo->ayuda));
    });
});

it('el resumen del plegable tiene un área táctil de 44 px y foco visible', function () {
    $html = htmlDeLaDenunciaSinJavascript();

    preg_match('/<summary[^>]*>\s*Ver qué significa cada tipo de hecho/', $html, $resumen);

    expect($resumen)->not->toBe([])
        ->and($resumen[0])->toContain('min-h-11')
        ->and($resumen[0])->toContain('focus-visible:outline');
});
```

**Paso 3 — rojo:**

```bash
bash "$S/verificar.sh" denuncia-fotos-y-callejero 8 --rojo 'npx vitest run resources/js/publico/components/denuncia/TipoDeHecho.test.tsx'
bash "$S/verificar.sh" denuncia-fotos-y-callejero 8 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Publico/TiposDeHechoSinJavascriptTest.php'
```

Esperado: fallan los dos (no existe `TipoDeHecho.tsx`; la lista `<dl>` no está dentro de un `<details>`).

**Paso 4 — crear `resources/js/publico/components/denuncia/TipoDeHecho.tsx`, completo:**

```tsx
import { useState } from 'react';
import { IconoAlerta } from './iconos';

type Tipo = App.Data.Publico.FormularioDeDenunciaData['tipos'][number];

/** Con más tipos que esto, las categorías nacen cerradas (salvo la del tipo elegido). */
export const TIPOS_SIN_PLEGAR = 8;

/** Los tipos por categoría, en el orden en que aparece cada categoría en el catálogo. */
function agrupar(tipos: Tipo[]): Array<[string, Tipo[]]> {
    const grupos = new Map<string, Tipo[]>();

    for (const tipo of tipos) {
        const delGrupo = grupos.get(tipo.grupo) ?? [];
        delGrupo.push(tipo);
        grupos.set(tipo.grupo, delGrupo);
    }

    return Array.from(grupos.entries());
}

/**
 * «¿Qué está pasando?»: el tipo de hecho, como opciones agrupadas (nota del
 * dueño, 18-nov-2026).
 *
 * Era un `<select>` nativo con `<optgroup>`: en el teléfono los títulos de
 * grupo salían pegados a las opciones y se confundían con ellas. Acá cada
 * categoría es un `<details>` cuyo `<summary>` es el encabezado -no se puede
 * elegir, va separado por una línea y con su propia tipografía- y cada tipo es
 * un radio NATIVO: flechas, Espacio y Tab los da el navegador.
 *
 * Bajo el control se lee sólo la descripción del tipo elegido, en una región
 * viva: no hay una segunda lista con todas las descripciones.
 *
 * Lo que viaja no cambió: `tipo_incidente_id` con el id del tipo como cadena.
 */
export function TipoDeHecho({
    id,
    tipos,
    valor,
    onCambiar,
    error,
    refDelGrupo,
}: {
    id: string;
    tipos: Tipo[];
    /** El id del tipo elegido, como cadena; '' si no hay ninguno. */
    valor: string;
    onCambiar: (id: string) => void;
    error?: string;
    /** El grupo, para llevarle el foco cuando el error es de este campo. */
    refDelGrupo?: (elemento: HTMLElement | null) => void;
}) {
    const grupos = agrupar(tipos);
    const elegido = tipos.find((tipo) => String(tipo.id) === valor);
    const idLeyenda = `${id}-leyenda`;
    const idAyuda = `${id}-ayuda`;
    const idError = `${id}-error`;

    const [abiertas, setAbiertas] = useState<string[]>(() => {
        if (tipos.length <= TIPOS_SIN_PLEGAR) {
            return grupos.map(([grupo]) => grupo);
        }

        return elegido ? [elegido.grupo] : [];
    });

    function alternar(grupo: string, abierta: boolean) {
        setAbiertas((antes) => {
            if (abierta) {
                return antes.includes(grupo) ? antes : [...antes, grupo];
            }

            return antes.filter((otro) => otro !== grupo);
        });
    }

    function elegir(tipo: Tipo) {
        alternar(tipo.grupo, true);
        onCambiar(String(tipo.id));
    }

    return (
        <div data-campo="tipo">
            <fieldset
                id={id}
                ref={refDelGrupo}
                tabIndex={-1}
                role="radiogroup"
                aria-labelledby={idLeyenda}
                aria-required="true"
                aria-invalid={error ? true : undefined}
                aria-describedby={[idAyuda, error ? idError : ''].filter(Boolean).join(' ')}
                className="m-0 min-w-0 rounded-lg border-0 p-0 focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-[var(--sp-acc)]"
            >
                <legend id={idLeyenda} className="flex items-center gap-1.5 p-0 font-medium text-[var(--sp-tinta)]">
                    <span>¿Qué está pasando?</span>
                    <span className="text-[var(--sp-err)]" aria-hidden="true">
                        *
                    </span>
                </legend>
                <p className="mt-0.5 text-sm text-[var(--sp-gris)]">Abre una categoría y elige la opción que más se parezca.</p>

                <div className={`mt-2 overflow-hidden rounded-lg border ${error ? 'border-2 border-[var(--sp-err)]' : 'border-[var(--sp-linea2)]'}`}>
                    {grupos.map(([grupo, delGrupo]) => (
                        <details
                            key={grupo}
                            open={abiertas.includes(grupo)}
                            onToggle={(evento) => alternar(grupo, evento.currentTarget.open)}
                            className="border-t-2 border-[var(--sp-linea2)] first:border-t-0"
                        >
                            {/* El encabezado de la categoría: un botón que abre y cierra, nunca una opción. */}
                            <summary className="flex min-h-11 cursor-pointer items-center justify-between gap-3 bg-[var(--sp-bg)] px-3.5 py-2.5 text-xs font-semibold uppercase tracking-[0.08em] text-[var(--sp-acc-d)] focus-visible:outline-2 focus-visible:-outline-offset-2 focus-visible:outline-[var(--sp-acc)]">
                                <span>{grupo}</span>
                                <span className="font-normal normal-case tracking-normal text-[var(--sp-gris)]">
                                    {delGrupo.length === 1 ? '1 opción' : `${delGrupo.length} opciones`}
                                </span>
                            </summary>
                            <ul className="m-0 list-none p-0">
                                {delGrupo.map((tipo) => (
                                    <li key={tipo.id} className="border-t border-[var(--sp-linea)]">
                                        <label className="flex min-h-11 cursor-pointer items-center gap-3 px-3.5 py-2.5 text-[var(--sp-tinta)] has-[:checked]:bg-[var(--sp-acc-l)] has-[:checked]:font-semibold has-[:focus-visible]:outline-2 has-[:focus-visible]:-outline-offset-2 has-[:focus-visible]:outline-[var(--sp-acc)]">
                                            <input
                                                type="radio"
                                                name="tipo_incidente_id"
                                                value={String(tipo.id)}
                                                checked={String(tipo.id) === valor}
                                                onChange={() => elegir(tipo)}
                                                className="size-5 shrink-0 accent-[var(--sp-acc)]"
                                            />
                                            <span>{tipo.nombre}</span>
                                        </label>
                                    </li>
                                ))}
                            </ul>
                        </details>
                    ))}
                </div>
            </fieldset>

            {/* Región viva que existe ANTES de elegir: sólo la descripción del tipo elegido. */}
            <p id={idAyuda} aria-live="polite" className="mt-2 text-sm text-[var(--sp-gris)]">
                {elegido ? (
                    <>
                        <span className="font-semibold text-[var(--sp-tinta)]">Elegiste: {elegido.nombre}.</span>
                        {elegido.ayuda ? ` ${elegido.ayuda}` : ''}
                    </>
                ) : (
                    ''
                )}
            </p>

            {error ? (
                <p id={idError} role="alert" className="sp-anim-error mt-1.5 flex items-start gap-1.5 text-sm font-medium text-[var(--sp-err)]">
                    <span aria-hidden="true" className="mt-px shrink-0">
                        <IconoAlerta />
                    </span>
                    <span>{error}</span>
                </p>
            ) : null}
        </div>
    );
}
```

**Paso 5 — `resources/js/publico/components/denuncia/Formulario.tsx`.** Dos cambios:

1. Agregar el import, después de `import { MapaConPin, type Pin } from './MapaConPin';`:
   ```tsx
   import { TipoDeHecho } from './TipoDeHecho';
   ```
   (Si el orden alfabético de los imports del archivo pide otro lugar, va antes de `import { Ubicacion` si existe; lo que importa es que quede una sola vez.)
2. Reemplazar el bloque que hoy va de la línea 309 a la 347 —desde el comentario `{/*` que empieza con `Etiqueta «¿Qué está pasando?» va acá, en el SELECT` hasta el cierre `</Campo>` de ese campo, ambos incluidos— por exactamente:
   ```tsx
                           {/*
                               «¿Qué está pasando?» es un grupo de radios agrupados por
                               categoría (TipoDeHecho), no un <select>: en el teléfono los
                               títulos de grupo del select nativo se confundían con las
                               opciones. T12 lo recorre con el teclado y el siguiente
                               campo de texto es «Cuéntanos qué viste».
                           */}
                           <TipoDeHecho
                               id={campoId('tipo')}
                               tipos={formulario.tipos}
                               valor={String(data.tipo_incidente_id ?? '')}
                               onCambiar={(tipo) => setData('tipo_incidente_id', tipo)}
                               error={errores.tipo_incidente_id}
                               refDelGrupo={(el) => {
                                   refs.current.tipo_incidente_id = el;
                               }}
                           />
   ```
   La línea siguiente (`<AvisoDeDesvio numero={tipoElegido?.desvioA ?? null} … />`) queda como está y debe seguir siendo el hermano INMEDIATO del componente. `tipoElegido`, `Campo` y `controlClase` se siguen usando en otros campos: no se quitan. Si `npx tsc --noEmit` dijera que alguno quedó sin usar, se quita SÓLO ese nombre del import.

**Paso 6 — `resources/js/publico/components/denuncia/Formulario.test.tsx`.** Dos cambios:

1. En `completarConDatosValidos()` (hoy líneas 88-89), reemplazar la línea
   `fireEvent.change(screen.getByLabelText(/qué está pasando/i), { target: { value: '1' } });`
   por
   `fireEvent.click(screen.getByRole('radio', { name: 'Robo', hidden: true }));`
   (`hidden: true` evita que la búsqueda recalcule la visibilidad de cada ancestro: es el mismo cuidado que ya tiene este archivo con los radios de «cuándo ocurrió».)
2. Reemplazar el caso `it('agrupa el catálogo, asocia la ayuda y avisa el desvío sin bloquear el envío', ...)` (hoy líneas 178-195) por exactamente:
   ```tsx
   it('agrupa el catálogo, asocia la ayuda y avisa el desvío sin bloquear el envío', () => {
       const formulario = propsDelFormulario('testigo-catalogo');
       formulario.tipos.push({ id: 2, nombre: 'Violencia intrafamiliar', grupo: 'Personas', ayuda: 'Agresiones dentro de la familia.', desvioA: '149' });
       render(<Formulario formulario={formulario} />);
       completarConDatosValidos();
       const selector = screen.getByRole('radiogroup', { name: /qué está pasando/i });
       // Los grupos del catálogo son encabezados de categoría, no opciones.
       expect(within(selector).getByText('Contra la propiedad').closest('summary')).not.toBeNull();
       expect(within(selector).getByText('Personas').closest('summary')).not.toBeNull();
       expect(within(selector).getAllByRole('radio')).toHaveLength(2);
       fireEvent.click(within(selector).getByRole('radio', { name: 'Violencia intrafamiliar' }));
       const ayuda = screen.getByText(/Agresiones dentro de la familia\./);
       expect(selector.getAttribute('aria-describedby')?.split(' ')).toContain(ayuda.id);
       expect(screen.getByRole('link', { name: /llamar al 149/i }).getAttribute('href')).toBe('tel:149');
       enviar();
       // El mismo valor que enviaba el <select>: el id del tipo, como cadena.
       expect(enviosAlServidor.at(-1)?.tipo_incidente_id).toBe('2');
       fireEvent.click(within(selector).getByRole('radio', { name: 'Robo' }));
       expect(screen.queryByRole('region', { name: /ayuda inmediata/i })).toBeNull();
   });
   ```

**Paso 7 — `resources/views/denuncia/partials/formulario-sin-javascript.blade.php`.** Reemplazar el bloque `<dl class="space-y-2 text-sm text-slate-700"> … </dl>` (hoy líneas 49-58) por exactamente:

```blade
    {{-- Las descripciones de los tipos, PLEGADAS (nota del dueño, 18-nov-2026):
         abiertas empujaban el formulario varias pantallas abajo en un teléfono.
         Sin JavaScript no se puede mostrar sólo la del tipo elegido, así que
         la lista completa queda a un toque. <details> es nativo: se abre con
         el teclado y no necesita script. --}}
    <details class="rounded-lg border border-slate-300 text-sm text-slate-700">
        <summary class="flex min-h-11 cursor-pointer items-center px-3 py-2 font-semibold text-slate-900 underline focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-slate-900">Ver qué significa cada tipo de hecho</summary>
        <dl class="space-y-2 border-t border-slate-300 px-3 py-3">
            @foreach ($formulario->tipos as $tipo)
                @if ($tipo->ayuda)
                    <div>
                        <dt class="font-semibold">{{ $tipo->nombre }}</dt>
                        <dd>{{ $tipo->ayuda }}</dd>
                    </div>
                @endif
            @endforeach
        </dl>
    </details>
```

El `<select>` de tipo (líneas 31-47) y todo lo demás del archivo no se tocan.

**Paso 8 — `tests/Feature/ParidadDeLosDosCaminosDeDenunciaTest.php`.** Un cambio: en la lista de archivos React (hoy líneas 216-220), cambiar el comentario `// CuandoOcurrio y FotosDelHecho contienen controles extraídos del formulario React.` por `// CuandoOcurrio, FotosDelHecho y TipoDeHecho contienen controles extraídos del formulario React.` y agregar, después de la línea de `FotosDelHecho.tsx`, la línea:

```php
        nombresDeCamposEnArchivo(resource_path('js/publico/components/denuncia/TipoDeHecho.tsx'), $campos),
```

**Paso 9 — `e2e/tests/publico-accesibilidad.spec.ts`** (el E2E no se corre en este plan: se deja editado y se anota en `reporte.md` que queda sin ejecutar). Tres puntos:

1. Hoy líneas 660-664. Reemplazar estas cuatro líneas:
   ```ts
       await page.getByLabel(/qué está pasando/i).focus();
       await page.keyboard.press('r'); // elegir Robo sin abrir el desvío de VIF

       await page.keyboard.press('Tab');
       await expect(page.getByLabel(/cuéntanos qué viste/i)).toBeFocused();
   ```
   por:
   ```ts
       // El tipo es un grupo de radios dentro de categorías plegables: se abre
       // la categoría de «Robo» con el teclado y se elige con Espacio (Robo no
       // abre el desvío de VIF).
       const radioDeRobo = page.getByRole('radio', { name: 'Robo', exact: true });
       const categoriaDeRobo = page.locator('details', { has: radioDeRobo });
       await categoriaDeRobo.locator('summary').focus();
       if (!(await categoriaDeRobo.evaluate((categoria) => (categoria as HTMLDetailsElement).open))) {
         await page.keyboard.press('Enter');
       }
       await radioDeRobo.focus();
       await page.keyboard.press('Space');
       await expect(radioDeRobo).toBeChecked();

       // Tras el radio elegido, Tab pasa por los encabezados de las categorías
       // que siguen (botones, no opciones) y llega al campo de texto.
       const queViste = page.getByLabel(/cuéntanos qué viste/i);
       for (let saltos = 0; saltos < 12; saltos++) {
         await page.keyboard.press('Tab');
         if (await queViste.evaluate((campo) => campo === document.activeElement)) {
           break;
         }
       }
       await expect(queViste).toBeFocused();
   ```
2. Hoy líneas 776-794. Reemplazar `const selectorDeTipo = page.getByLabel(/qué está pasando/i);` por `const selectorDeTipo = page.getByRole('radiogroup', { name: /qué está pasando/i });`; reemplazar el cuerpo del `evaluateHandle` (las líneas `const bloqueDelSelector = select.closest('div')?.parentElement;` y `return bloqueDelSelector?.nextElementSibling ?? null;`, con su parámetro `(select)`) por `(grupo) => grupo.closest('[data-campo="tipo"]')?.nextElementSibling ?? null`; y reemplazar `await selectorDeTipo.selectOption({ label: 'Violencia intrafamiliar' });` por:
   ```ts
       const radioDeVif = page.getByRole('radio', { name: 'Violencia intrafamiliar', exact: true });
       const categoriaDeVif = page.locator('details', { has: radioDeVif });
       if (!(await categoriaDeVif.evaluate((categoria) => (categoria as HTMLDetailsElement).open))) {
         await categoriaDeVif.locator('summary').click();
       }
       await radioDeVif.check();
   ```
   El comentario de encima («El contenedor vivo de `AvisoDeDesvio` es el hermano inmediato…») se actualiza para decir «del bloque `[data-campo="tipo"]` de TipoDeHecho».
3. Hoy línea 863 (ese caso puede caer en React o en el Blade sin JavaScript). Reemplazar `await page.getByLabel(/qué está pasando/i).selectOption({ index: 1 });` por:
   ```ts
       const grupoDeTipo = page.getByRole('radiogroup', { name: /qué está pasando/i });
       if ((await grupoDeTipo.count()) > 0) {
         // React: radios agrupados en categorías plegables.
         const primeraCategoria = grupoDeTipo.locator('details').first();
         if (!(await primeraCategoria.evaluate((categoria) => (categoria as HTMLDetailsElement).open))) {
           await primeraCategoria.locator('summary').click();
         }
         await primeraCategoria.getByRole('radio').first().check();
       } else {
         // Sin JavaScript: el <select> nativo.
         await page.getByLabel(/qué está pasando/i).selectOption({ index: 1 });
       }
   ```

**Paso 10 — verde y tipos:**

```bash
bash "$S/verificar.sh" denuncia-fotos-y-callejero 8 'npx vitest run resources/js/publico/components/denuncia/TipoDeHecho.test.tsx resources/js/publico/components/denuncia/Formulario.test.tsx resources/js/publico/pages/Denuncia.test.tsx resources/js/publico/components/denuncia/CuandoOcurrio.test.tsx'
bash "$S/verificar.sh" denuncia-fotos-y-callejero 8 'npx tsc --noEmit'
bash "$S/verificar.sh" denuncia-fotos-y-callejero 8 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Publico/TiposDeHechoSinJavascriptTest.php tests/Feature/ParidadDeLosDosCaminosDeDenunciaTest.php tests/Feature/AccesibilidadFormularioSinJavascriptTest.php tests/Feature/Publico/FotosEnLaDenunciaTest.php tests/Feature/Publico/CatalogoOrdenadoTest.php'
bash "$S/verificar.sh" denuncia-fotos-y-callejero 8 './vendor/bin/pint --test tests/Feature/Publico/TiposDeHechoSinJavascriptTest.php tests/Feature/ParidadDeLosDosCaminosDeDenunciaTest.php'
```

**Paso 11 — commit:**

```bash
git add -- resources/js/publico/components/denuncia/TipoDeHecho.tsx resources/js/publico/components/denuncia/TipoDeHecho.test.tsx tests/Feature/Publico/TiposDeHechoSinJavascriptTest.php
git commit --only -- resources/js/publico/components/denuncia/TipoDeHecho.tsx resources/js/publico/components/denuncia/TipoDeHecho.test.tsx tests/Feature/Publico/TiposDeHechoSinJavascriptTest.php resources/js/publico/components/denuncia/Formulario.tsx resources/js/publico/components/denuncia/Formulario.test.tsx resources/views/denuncia/partials/formulario-sin-javascript.blade.php tests/Feature/ParidadDeLosDosCaminosDeDenunciaTest.php e2e/tests/publico-accesibilidad.spec.ts -m "feat(denuncia): el tipo de hecho se elige entre opciones agrupadas y la lista de descripciones deja de estar siempre abierta"
```

**Aceptación:**

- React: un `role="radiogroup"` «¿Qué está pasando?» con un radio nativo por tipo (`name="tipo_incidente_id"`), agrupados en categorías `<details>` cuyo `<summary>` no es una opción; con más de 8 tipos nacen cerradas y se abre la del tipo elegido; bajo el control sólo la descripción del elegido; el error en texto con `role="alert"`; etiquetas y encabezados de 44 px de alto; foco visible. Se envía el mismo id, como cadena.
- Blade sin JavaScript: el mismo `<select>` con `<optgroup>`, y la lista de descripciones dentro de un `<details>` cerrado.
- Validación del servidor sin cambios (`RegistrarDenunciaRequest` no se toca).

## Tarea 9: registro de cambios, documentación y contador de pruebas

**Archivos:**

- Modificar: `CHANGELOG.md`
- Modificar: `docs/DESPLIEGUE.md` (sección «Teselas y callejero propios (Fase 4.3)», hoy línea 1744)
- Modificar: `README.md` (sólo si `tests/Feature/DocumentacionAlDiaTest.php` lo exige)

**Paso 1 — `CHANGELOG.md`.** En `## [Sin publicar]`, bajo `### Corregido` (hoy línea 42), agregar AL PRINCIPIO de esa lista (justo debajo del encabezado, dejando una línea en blanco) estas entradas. Si la Tarea 5 quedó bloqueada, en la segunda entrada se reemplaza la frase «El callejero de la comuna viaja ahora dentro del sistema» por «El archivo del callejero todavía NO está en el sistema (pendiente: generarlo con `node docker/teselas/descargar-callejero.mjs`)»:

```markdown
- **Las fotos de la denuncia tomadas con la cámara del teléfono ya no se rechazan.** La cámara de muchos Android saca 4080×3072 píxeles y el tope público era de 12 megapíxeles exactos: la foto volvía con «La foto es demasiado grande». Ahora el formulario reduce cada foto en el propio teléfono antes de enviarla (2000 píxeles de lado mayor, en JPG), respetando su orientación; si el navegador no puede, sube el original. El campo ofrece la cámara o la galería y acepta cualquier imagen: el formato se decide por el contenido. Una foto que no se puede leer (por ejemplo HEIC en un navegador que no lo soporta) se rechaza con un mensaje que dice qué hacer. Mientras se preparan las fotos, «Enviar aviso» espera. El tope público del servidor sube a 16 megapíxeles, el mismo del panel y de terreno; lo que lo supera se sigue rechazando por la cabecera, sin decodificar. El formulario sin JavaScript no cambia. Candados: `tests/Feature/Publico/TopeDePixelesDeLaDenunciaTest.php`, `resources/js/publico/components/denuncia/reducirFoto.test.ts`, `resources/js/publico/components/denuncia/FotosDelHecho.test.tsx`.

- **El autocompletado de dirección vuelve a sugerir calles.** En producción la tabla de calles estaba vacía: sólo se llenaba a mano, desde un archivo que no estaba en el servidor. El callejero de la comuna viaja ahora dentro del sistema (`database/data/calles-graneros.geojson`: calles con nombre de Graneros, datos de OpenStreetMap bajo licencia ODbL) y el despliegue lo carga solo, después de sembrar los catálogos. Si la carga falla, el despliegue sigue y deja una advertencia. `app:preflight-despliegue` avisa (sin bloquear) cuando la tabla está vacía. El buscador de calles de la denuncia dice en texto cuando no tiene sugerencias, en vez de quedarse mudo. **Al desplegar:** nada que hacer a mano; para cargarlo sin desplegar, `php artisan calles:importar`. Candados: `tests/Feature/CallejeroEnElDespliegueTest.php`, `tests/Feature/CallejeroVersionadoTest.php`, `resources/js/publico/components/denuncia/Callejero.sinSugerencias.test.tsx`.

- **En el panel, la calle del incidente se busca en un selector («Buscar calle») y no en una lista del navegador.** La lista anterior se cerraba sola al teclear en Chrome de Android. Elegir una calle ubica el punto y, si la dirección estaba vacía, la escribe; «Dirección» sigue siendo texto libre y «Geocodificar» no cambia. El buscador no se guarda ni registra lo que se teclea. Candado: `tests/Feature/CallejeroEnElFormularioDelIncidenteTest.php`.

- **La sugerencia de patrullas ya no consulta al ruteo cuando ninguna patrulla tiene posición.** Con una patrulla recién abierta que aún no reportaba, la consulta salía incompleta, el ruteo la rechazaba (400) y quedaba en el registro como si se hubiera caído. Ahora no se consulta sin al menos un móvil con posición utilizable ni con un origen inválido (por ejemplo 0,0). Candado: `tests/Unit/OsrmProximidadSinDestinosTest.php`.
```

Y bajo `### Cambiado` (hoy línea 26), agregar AL PRINCIPIO de esa lista:

```markdown
- **«¿Qué está pasando?» de la denuncia se elige entre opciones agrupadas.** En el teléfono, la lista desplegable mostraba los títulos de grupo pegados a las opciones. Ahora cada categoría es un encabezado que se abre y se cierra, cada tipo es una opción con un área táctil cómoda, y bajo el control se lee sólo la descripción del tipo elegido. Con teclado funciona igual que cualquier grupo de opciones. En el formulario sin JavaScript sigue la lista desplegable, y las descripciones de todos los tipos quedan plegadas bajo «Ver qué significa cada tipo de hecho». Lo que se envía no cambia. Candados: `resources/js/publico/components/denuncia/TipoDeHecho.test.tsx`, `tests/Feature/Publico/TiposDeHechoSinJavascriptTest.php`.
```

Si `CHANGELOG.md` trae marcas de conflicto (`<<<<<<<`) en `<<BASE>>`, no se arreglan acá: se anota en `reporte.md`.

**Paso 2 — `docs/DESPLIEGUE.md`.** En la sección `## Teselas y callejero propios (Fase 4.3)`, agregar al FINAL de la sección (después del párrafo que termina en «Regenerar cuando cambie el callejero (una vez al año basta).»), dejando una línea en blanco antes:

```markdown
**Callejero versionado (desde el 18-nov-2026).** El autocompletado de dirección ya no depende de
correr nada en el servidor: `database/data/calles-graneros.geojson` trae las calles con nombre de
la comuna (sólo nombre, tipo y geometría; ~150 KB) y viaja dentro de la imagen. El despliegue lo
carga con `php artisan calles:importar` (sin argumento importa ese archivo; es idempotente) después
de los seeders; si falla deja una advertencia y sigue. `app:preflight-despliegue` avisa si la tabla
`calles` está vacía. Para actualizarlo: `node docker/teselas/descargar-callejero.mjs` (necesita red;
consulta Overpass por el límite administrativo de la comuna), revisar el diff y versionarlo. El
archivo nunca se edita a mano. Datos © colaboradores de OpenStreetMap, bajo la Open Database
License (ODbL) 1.0; la atribución va dentro del archivo. `calles:importar <archivo>` sigue
aceptando el GeoJSON de `preparar-teselas.sh`.
```

**Paso 3 — contador de pruebas del README:**

```bash
bash "$S/verificar.sh" denuncia-fotos-y-callejero 9 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DocumentacionAlDiaTest.php'
```

- Si pasa: `README.md` no se toca.
- Si falla el caso «el README no declara una cantidad de pruebas ya vencida», el mensaje trae el número real (`la suite ya tiene N`). En `README.md` (hoy línea 54, `make test      # suite Pest (4750+ pruebas) …`) se reemplaza el número por N redondeado HACIA ABAJO a la decena (por ejemplo, 4873 → `4870+`), y se vuelve a correr el mismo comando hasta que pase. No se toca ninguna otra línea del README.
- Si falla otro caso de ese archivo por algo que no es de este plan, se anota en `reporte.md` y no se toca.

**Paso 4 — commit:**

```bash
git commit --only -- CHANGELOG.md docs/DESPLIEGUE.md README.md -m "docs: fotos desde el teléfono, callejero en el despliegue, ruteo sin destinos y selector de tipo de hecho"
```

(Si `README.md` no cambió, se quita de la lista de rutas del comando.)

**Aceptación:** `CHANGELOG.md` tiene las cinco entradas en «Sin publicar»; `docs/DESPLIEGUE.md` explica el callejero versionado con su atribución; `tests/Feature/DocumentacionAlDiaTest.php` pasa.

## Verificación final

Después del commit de la Tarea 9, uno por uno y en primer plano; cada uno debe terminar en `exit=0`:

```bash
bash "$S/verificar.sh" denuncia-fotos-y-callejero final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" denuncia-fotos-y-callejero final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" denuncia-fotos-y-callejero final 'npm run test:js'
bash "$S/verificar.sh" denuncia-fotos-y-callejero final 'npx tsc --noEmit'
bash "$S/verificar.sh" denuncia-fotos-y-callejero final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" denuncia-fotos-y-callejero final './vendor/bin/pint --test'
bash "$S/verificar.sh" denuncia-fotos-y-callejero final 'red-team-fuzzer --base <<BASE>> .'
bash "$S/verificar.sh" denuncia-fotos-y-callejero final 'universal-pattern-detector --with-semgrep --base <<BASE>> .'
bash "$S/verificar.sh" denuncia-fotos-y-callejero final 'test -z "$(git status --porcelain | grep -v -E "^\?\? (vendor/|public/build/|node_modules/)")"'
```

- Las dos primeras son la suite de Pest en dos mitades por orden alfabético (un solo proceso con toda la suite agota la memoria). `tests/Feature/CallejeroEnElDespliegueTest.php`, `CallejeroVersionadoTest.php` y `CallejeroEnElFormularioDelIncidenteTest.php` caen en la primera mitad; `tests/Feature/Publico/` en la segunda.
- Antes de correr, reemplazar `<<BASE>>` por el commit real del que partió la rama (el mismo de `base.txt`).
- Si la Tarea 5 quedó bloqueada por red, el último comando fallará por `tests/Feature/CallejeroVersionadoTest.php` sin versionar: es lo esperado; se anota en `reporte.md` junto a `bloqueo.md` y NO se borra el test ni se crea el archivo de datos para que pase.
- Si falla un test que no es de este cambio, se comprueba en un worktree limpio de `<<BASE>>` con el mismo comando; si allá también falla, se anota en `reporte.md` y no se toca.
- Si `pint --test` marca un archivo de este plan, se corrige con `./vendor/bin/pint <archivo>` y se deja en un commit `style(denuncia): ...` aparte, sólo de esos archivos.
- Un escáner con salida 1 es un hallazgo alto: se corrige en el código de este plan. Del detector de patrones sólo obliga un hallazgo con `conveniencia.conveniente == true`.
- En `.superpowers/minimax/denuncia-fotos-y-callejero/reporte.md`: `git log --oneline -10`, las últimas 30 líneas de `verificacion.txt`, y la lista de lo que quedó sin ejecutar (el E2E editado, el guion de demostración).
- UI: este plan no verifica las pantallas en un navegador. Queda para la revisión de rama (`revisor-a11y`), en un teléfono Android real o emulado a 360 px: elegir una foto con la cámara y otra de la galería y enviarlas; el selector de tipo en claro y oscuro, con teclado completo (Tab, Enter en el encabezado, flechas y Espacio en las opciones), contraste del encabezado de categoría y del foco, y que el foco no quede tapado por el encabezado fijo; el buscador de calles con y sin resultados; «Buscar calle» del panel en Chrome de Android.
- Después de construir, comprobar que la skill y el arnés no cambiaron (`git -C ~/.claude/skills/minimax-con-arquitecto-claude status --porcelain` vacío).

## Lo que nunca se afloja

- **El servidor decide qué es una foto.** La reducción en el teléfono es una ayuda: no se quita ni se relaja ninguna comprobación de `FotoDeTerreno` (tipo por contenido, tope de bytes, tope de píxeles por cabecera, una sola decodificación, recodificación sin EXIF) ni el limitador `denuncia-con-fotos`.
- **El tope público nunca supera el de terreno** (`MAXIMO_PIXELES`) y se sigue mirando en la cabecera, antes de GD.
- **Sin `blob:`, sin miniaturas, sin tocar la CSP** de la denuncia. Sin `capture` en el selector de fotos.
- **Ningún dato del callejero se inventa ni se edita a mano.** Sólo sale del script contra Overpass, con su atribución ODbL dentro. Sin red: bloqueo, no datos.
- **El callejero no registra lo que se teclea** (Ley 21.719): ni `activity()` ni `Log::` en `CallesPublicasController`, en `Calle::sugerencias()` ni en el campo del panel. `tests/Feature/Publico/CallesPublicasTest.php` y el test del panel lo cobran.
- **El arranque del contenedor no escribe datos.** `docker/docker-entrypoint.prod.sh` no se toca; el callejero lo carga el despliegue.
- **Un fallo del callejero no tumba el despliegue** (`|| echo "::warning::…"`), y el preflight lo trata como aviso.
- **El cliente no decide a qué servidor se conecta nadie:** el script de descarga lleva el servidor de Overpass fijo en el código y sólo corre en la máquina de desarrollo, nunca en producción.
- **OSRM:** no se cambia el orden `longitud,latitud`, ni `ProximidadResiliente`, ni la degradación a línea recta ante una caída real. Nunca se rellena una coordenada faltante con `0,0`.
- **Lo que envía la denuncia no cambia:** `tipo_incidente_id` (id como cadena) y `fotos[]`. `RegistrarDenunciaRequest::rules()` no se toca.
- **El formulario sin JavaScript sigue funcionando** con controles nativos: `<select>` para el tipo e `<input type="file">` para las fotos.
- **Accesibilidad (WCAG 2.2 AA, Decreto N°1/2015):** todo mensaje nuevo va en texto (nunca sólo color), los errores con `role="alert"`, los estados con `role="status"` en regiones que existen antes de tener contenido, áreas táctiles de 44 px y foco visible.
- **Los tests no se debilitan.** Los archivos nuevos se copian tal cual; de los existentes sólo cambia lo que cada tarea indica, línea por línea.

## Fuera de alcance

- Aceptar HEIC/HEIF en el servidor (necesitaría otra biblioteca de imágenes en la imagen de producción).
- Reducir las fotos en el formulario sin JavaScript, en el panel o en la app de terreno; vista previa de las fotos.
- Cambiar el `accept` del Blade sin JavaScript (`tests/Feature/Publico/FotosEnLaDenunciaTest.php:208` lo cobra tal como está).
- Subir el tope de 8 MB por foto o el de 3 fotos.
- El guion de demostración `demo/guiones/c09b-todos-los-avisos.mjs:123-143`, que elige el tipo con `selectOption` y espera `<optgroup>`: hay que adaptarlo a los radios y volver a grabar; se anota como pendiente en `reporte.md`.
- Ejecutar los E2E de Playwright (`e2e/`): quedan editados y sin correr.
- Una revisión de salud (Spatie Health) o una alerta técnica por la tabla `calles` vacía: sólo el aviso del preflight.
- El campo `sector` de las calles, la numeración y geocodificar direcciones sin salir del servidor.
- Regenerar las teselas o el grafo de OSRM, y cambiar `docker/teselas/preparar-teselas.sh` o `docker/osrm/preparar-datos.sh`.
- Cambiar `OpcionesDeDespacho`, los textos de su leyenda o el criterio de «sin señal».
- Rediseñar el resto del formulario de denuncia o el `<select>` de tipo del Blade.
- `git push`, PR, merge, despliegue y cualquier acción sobre producción (incluido cargar el callejero en el servidor).

PLAN_LISTO
