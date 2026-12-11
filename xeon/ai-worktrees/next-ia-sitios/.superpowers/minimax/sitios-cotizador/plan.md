# Plan sitios-cotizador: motor de precios determinista, cotización con token, aceptación con constancia e islas /cotizar/ y /cotizacion/

## Datos de cliente: no

## Contexto fijo (vale para todo el plan)

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` en todos los comandos.
- Estado sellado del plan: `$ST=/home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/<slug>`;
  la base real es `$(cat $ST/base.txt)`. Toda comprobación «no se tocó astro-front» usa esa base, nunca `HEAD~N`.
- Repo `next-ia`, worktree `~/ai-worktrees/next-ia-sitios`, rama `feature/next-ia-sitios`. Todas las rutas de
  este plan son relativas a la raíz del worktree. Los comandos de verificación corren desde esa raíz.
- Spec: `docs/superpowers/specs/2026-12-10-next-ia-sitios-design.md`. Catálogo fuente:
  `docs/superpowers/specs/2026-12-10-next-ia-sitios-catalogo.json`. Diseño aprobable (referencia visual, no
  código): https://claude.ai/artifact/EtCyHV33UNkXdedxQHTtUE
- Base acordada con César: `68fa4b71492a2600443559a1321a1284f63df146` más los commits de documentación de la
  spec. El estado sellado guarda la base real en `base.txt`.
- **El repo no tiene remoto ni CI de GitHub.** Toda la verificación es local con `verificar.sh`. No hay
  `ci-github.sh` para este plan. Prohibido `git push`, PR y merge.
- **Prohibido editar cualquier archivo bajo `astro-front/`.** La verificación final lo comprueba con
  `B=$(cat $ST/base.txt) && test -n "$B" && test -z "$(git diff --name-only "$B"..HEAD -- astro-front)"`.
- Marca: «Powered by Hefesto» (en el logo de Next-IA) y «Una plataforma de Hefesto» en el pie son las únicas
  menciones de Hefesto; no se agregan otras en el texto visible.
- Los tests TypeScript compilan con `noUncheckedIndexedAccess` (heredado de `astro-front/tsconfig.json`): usar
  guardas o `!` en accesos indexados.
- Commits: uno por tarea, `git commit --only -- <rutas>`, Conventional Commits en español, sin atribución a IA.
- Versiones reales (no asumir otras): Laravel `^13.17`, Filament `^5.12.2`, Pest `^4.7`, PHP `^8.4`, Astro
  `^7.4.14`, React `^19.3.1`, Tailwind `^4.3.5`, Vitest `^5.1.2`, TypeScript `^5.9.3`.

## Límites del constructor

- Sin Docker ni Podman; no inspecciones contenedores ajenos.
- No leas `.env` ni archivos de credenciales; los valores secretos viven en `.env` y en este plan solo aparecen
  como nombres de variable. Ningún secreto en código, tests, commits ni logs.
- `verificacion.txt` lo escribe solo `verificar.sh`; nunca lo edites a mano. Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- El motor de pruebas queda fijo: Pest para PHP (`filament-admin`, SQLite `:memory:` de `phpunit.xml`), Vitest
  para TypeScript (`astro-sitios`). No cambies `phpunit.xml` ni la configuración de Vitest salvo que la tarea lo
  diga.
- Comandos pesados (instalación de dependencias, build, suites) por `~/bin/carga-segura <nombre> -- <cmd>`.
- Dependencias: `~/bin/carga-segura composer -- composer install --no-interaction --working-dir=filament-admin`
  y `~/bin/carga-segura npm -- npm ci --prefix astro-sitios` (después de que exista su `package-lock.json`).
  No agregues paquetes que el plan no nombre.
- Si algo del plan resulta imposible o contradice el código real, escribe `bloqueo.md` con el motivo exacto y
  continúa con las tareas independientes.
- Un `verificar.sh <slug> N` por cada `## Tarea N`, más `verificar.sh <slug> final` con los escáneres.

## Hefesto UI: qué reutilizar y qué no inventar

- **Tokens:** solo las variables `--hf-*` de `astro-sitios/src/styles/global.css` (copiadas de Next-IA en
  `sitios-astro-scaffold`). Paleta Hefesto UI naranja/cian de Next-IA: acción `--hf-accent` (#f97316) con texto
  `--hf-on-accent`, información `--hf-ia`/`--hf-ia-strong`, estados `--hf-success|warning|danger`. Prohibido
  escribir un color hexadecimal nuevo en un componente o página: si falta un tono, `bloqueo.md`.
- **Primitivas React** (islas): `astro-sitios/src/components/ui/{button,input,label,select,textarea,accordion,dialog}.tsx`
  y `src/lib/utils.ts`, copiadas tal cual de `astro-front` en el commit base. No se crean primitivas nuevas ni se
  editan estas salvo para importar rutas.
- **Patrones visuales de Hefesto UI** (en `.astro`): tarjeta = `--hf-surface` + borde `--hf-border` + radio
  `--hf-radius-lg`; fila de estado = franja izquierda de 3 px con el color del estado **más** el texto del estado
  (el color nunca va solo); cifras y códigos en `--hf-font-mono` con `font-variant-numeric: tabular-nums`; foco
  `outline: 3px solid var(--hf-focus); outline-offset: 2px`.
- **Panel Filament:** recursos nuevos bajo el panel existente, con `hefesto/laravel-ui` ya instalado
  (`config/hefesto-ui.php`); no se cambia la marca ni el tema del panel.
- **No inventar:** precios, plazos, textos legales, datos de contacto, testimonios, cifras de clientes, logos o
  fotos. El copy sale del catálogo; lo que falte queda como `[PENDIENTE CÉSAR: …]` visible en el texto.


> **ESTADO: BLOQUEADO (ronda 6, 10-dic).** La ronda 6 (opus) dejó objeciones mayores (PII a Telegram, enumeración
> de correos por la demo, Turnstile que no se dibuja, renuncia al retracto sobre texto marcador). Se aplicaron en
> `## Correcciones de la ronda 6`, que PREVALECE sobre cualquier texto anterior del plan. No hay ronda 7: no se
> sella ni se construye hasta que César decida (en particular la obj. 2, que revierte la decisión del coordinador
> sobre el `201` indistinguible de la demo). Crítica: `objeciones-ronda6.md`.

## Diagnóstico

- **Depende de `sitios-astro-scaffold`, `sitios-catalogo-y-paginas` y `sitios-contacto-seguro` construidos.**
  Antes de la Tarea 1, comprobar que existen `filament-admin/config/sitios.php`,
  `filament-admin/app/Sitios/Catalogo/Catalogo.php` (con `aprobado()`, `servicio()`, `version()`),
  `filament-admin/app/Antibots/TurnstileVerifier.php`, `filament-admin/tests/Fakes/FakeTurnstileVerifier.php`,
  `filament-admin/app/Http/Middleware/OrigenSitios.php`, `filament-admin/app/Sitios/Contacto/{Huellas,IpCliente,ClavesFaltantes}.php`, `filament-admin/app/Avisos/Telegram.php`,
  `astro-sitios/src/lib/{catalogo,formularioContacto}.ts`, `astro-sitios/src/components/CanalesDirectos.astro`,
  `astro-sitios/scripts/csp.mjs`, `astro-sitios/vitest.dist.config.ts`,
  `astro-sitios/src/pages/plantillas/ficha/[id].astro` y `astro-sitios/tests/galeria.test.ts` (de
  `sitios-plantillas`). Si falta uno, `bloqueo.md` con la
  lista y parar. El coordinador re-sella este plan con la base que ya incluye esos slugs.
- APIs que este plan usa tal como las dejan esos planes: `Huellas` es inyectable con métodos de **instancia**
  `ip(string $clave)` y `correo(string $email)` y lanza `App\Sitios\Contacto\ClavesFaltantes`;
  `IpCliente::real($request)` (IP del visitante detrás de `cloudflared`, para Turnstile) e
  `IpCliente::clave($request)` (IPv6 agrupada por /64, para hashes y limitadores); `$request->ip()` **no** se usa
  (detrás del túnel sería la de `cloudflared` para todos). Los limitadores llevan una clave distinta por límite
  (`ThrottleRequests` suma un intento por cada `Limit` con la misma clave). `Catalogo::aprobado()` = JSON **y**
  `config('sitios.precios_aprobados')`. En `astro-sitios`: `precioAprobado()`, `aprobadoEnCatalogo()`,
  `marcaPrecio()`, `precioTexto()`, `plazoTexto()`, `clp()`, `servicioPorSlug()` (de `catalogo.ts`),
  `formularioDisponible()` y `MENSAJES` (de `formularioContacto.ts`), `<CanalesDirectos />`; `Base.astro` acepta
  `indexable?: boolean` (falso → `<meta name="robots" content="noindex">` y sin canónica), y `seo.dist.ts` exige
  que toda página indexable esté en `rutasPublicas()`: por eso `/cotizar/` y `/cotizacion/` salen con
  `indexable={false}` (no son contenido para buscadores; `robots.txt` ya excluye `/cotizacion`). Los tests que
  leen `dist/` se llaman `*.dist.ts` y corren con `npm run test:dist`. La CSP se genera en `dist/_headers` con
  `scripts/csp.mjs` (no hay `public/_headers`).
- `filament-admin` corre Larastan nivel 8 (`phpstan.neon`): `config()` devuelve `mixed`, así que todo acceso usa
  `config()->string(…)`, `config()->integer(…)` o `config()->array(…)`; prohibidos `@phpstan-ignore` e
  `ignoreErrors`.
- Hoy la API pública de `filament-admin` es `filament-admin/routes/api.php:17-25` (waitlist y FAQ), sin sesión
  ni CSRF; el único limitador es `waitlist` (`filament-admin/app/Providers/AppServiceProvider.php:41-48`, clave =
  hash de la IP). La API responde JSON en error porque `filament-admin/bootstrap/app.php` fuerza
  `shouldRenderJsonWhen(api/*)`. No hay `config/cors.php`: rigen los valores por omisión del framework
  (`paths: ['api/*']`, orígenes y cabeceras `*`, sin credenciales), así que la preflight de la cabecera
  `X-Cotizacion-Token` se contesta sola; la defensa CSRF es `OrigenSitios`.
- `filament-admin/tests/Pest.php:20-22` aplica `TestCase` y `RefreshDatabase` a `tests/Feature`; `phpunit.xml`
  usa SQLite `:memory:`, `QUEUE_CONNECTION=sync`, `MAIL_MAILER=array` y `CACHE_STORE=array`. **Pest carga todos
  los archivos en el mismo proceso: dos funciones globales con el mismo nombre rompen la suite**
  (`sitios-catalogo-y-paginas` define `catalogoTemporal()`; `sitios-contacto-seguro` define
  `datosContactoSitios()`, `enviarContactoSitios()` y `peticionSitios()`). Este plan usa nombres prefijados y
  distintos por archivo.
- Reglas del motor: spec §6.2 (reglas 1–8, código `NS-AAMM-XXXXXX`), §6.3 (aceptación y retracto), §7 (modelo),
  §9 (vectores: manipulación de precio, IDOR, fuerza bruta), §10 (portafolio, Ley 19.496 art. 3 bis), §13 (copy).
  Catálogo: `docs/superpowers/specs/2026-12-10-next-ia-sitios-catalogo.json` (`aprobado_por_cesar: false`,
  `validez_dias: 15`, `terminos_version: "sitios-v1"`; opciones `cantidad|si_no|lista`; `revision_si` mezcla
  expresiones `"<code> > <max>"` con banderas declarables como `"courier"`).
- Números de control (calculados con `round(total / 1.19)`, verificados contra la tabla de la spec §8.1):
  ticket de ejemplo Landing + 2 secciones adicionales + redacción = 79.990 + 29.980 + 19.990 = **129.960** =
  neto **109.210** + IVA **20.750**; MVP 490.000 en modo `mitad` → anticipo **245.000**.
- **Divergencias con la spec, decididas aquí:**
  - Nombres de tabla: el encargo pide `sitios_cotizaciones` y `sitios_cotizacion_eventos` (la spec §7 decía
    `sitios_quotes`/`sitios_quote_events`). Las columnas siguen la spec §7.
  - La demo (spec §6.7) es una cotización del servicio `demo` y la construye **este** plan (así lo deja
    `sitios-contacto-seguro`, cuyo formulario ya no acepta `tipo=demo`): `sin_pago`, sin precio ni anticipo, sin
    exigir portafolio ni aprobación de precios (no muestra montos), con la plantilla elegida y tope de 1 por
    correo (índice ciego) cada 30 días.
  - La URL pública del sitio para el enlace del correo es la constante `config('sitios.sitio_url')` =
    `https://sitios.next-ia.cl` (spec, encabezado), sin variable de entorno nueva: el `ConfiguracionTest` del
    scaffold cuenta las variables `SITIOS_*` y una URL pública no es un secreto ni cambia por entorno.
  - El texto legal de la exclusión del retracto es `[PENDIENTE CÉSAR: …]`; el servidor registra la constancia
    (casilla obligatoria, fecha y versión), no redacta texto legal.
  - El cobro (`/pagar`) y el estado `pago_pendiente` son de `sitios-pago-flow`. El recurso Filament para la
    revisión manual es un slug futuro: mientras tanto César recibe el aviso por Telegram.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Razón: el cotizador es una función pura sobre los datos del
  catálogo; las dos variantes de cálculo (`pagos_online` y `dominio`) son dos ramas explícitas y probadas, y un
  Strategy por servicio repartiría en 11 clases reglas que hoy caben en una y se leen juntas. La persistencia
  usa modelos Eloquent y trabajos en cola corrientes.

## Tarea 1: motor determinista `Cotizador` (sin LLM, sin red, sin base de datos)

**Archivos (nuevos salvo `Catalogo.php`):**

- `filament-admin/app/Sitios/Catalogo/Catalogo.php` (de `sitios-catalogo-y-paginas`): **agregar** dos métodos de
  lectura, sin cambiar nada más: `public function validezDias(): int` (el `validez_dias` del JSON) y
  `public function terminosVersion(): string` (el `terminos_version` del JSON). Las Tareas 3 y 4 los usan en vez
  de literales.
- `filament-admin/app/Sitios/Cotizador/Montos.php`:

```php
final class Montos
{
    /** @return array{neto: int, iva: int} */
    public static function netoIva(int $total): array;   // neto = (int) round($total / 1.19); iva = $total - neto
    public static function anticipo(int $total): int;     // (int) ceil($total / 2)
    public static function clp(int $monto): string;       // '$'.number_format($monto, 0, ',', '.')  → "$129.960"
}
```

- `filament-admin/app/Sitios/Cotizador/EntradaInvalida.php`: `final class EntradaInvalida extends \InvalidArgumentException`
  con `public function __construct(public readonly string $campo, string $mensaje)`.
- `filament-admin/app/Sitios/Cotizador/PreciosEnRevision.php`: `final class PreciosEnRevision extends \RuntimeException`.
- `filament-admin/app/Sitios/Cotizador/ResultadoCotizacion.php`:

```php
final readonly class ResultadoCotizacion
{
    /**
     * @param array<string, int|bool|string|list<string>> $opciones  lo validado, con los valores por omisión
     * @param list<array{concepto: string, cantidad: int, unitario: int, subtotal: int}> $lineas  vacío en revisión
     */
    public function __construct(
        public string $servicio, public string $nombreServicio, public string $estado, // 'emitida' | 'revision'
        public ?string $motivo, public array $opciones, public array $lineas,
        public ?int $total, public ?int $neto, public ?int $iva, public ?int $cobroAhora,
        public string $modoPago, public int $plazoMin, public int $plazoMax, public string $versionCatalogo,
    ) {}
}
```

- `filament-admin/app/Sitios/Cotizador/Cotizador.php`:

```php
final class Cotizador
{
    public function __construct(private readonly Catalogo $catalogo) {}

    /**
     * @param array<string, mixed> $opciones  lo que mandó el cliente; nunca trae precios que se usen
     * @param list<mixed> $banderas           casillas de revisión que el cliente marcó
     * @throws EntradaInvalida   (422)  @throws PreciosEnRevision (409)
     */
    public function calcular(string $servicio, array $opciones, array $banderas, bool $autorizaPortafolio): ResultadoCotizacion;
}
```

**Reglas exactas (en este orden):**

1. `servicio` no existe en el catálogo → `EntradaInvalida('servicio', 'Ese servicio no existe.')`.
   Servicio con `pago.modo = sin_pago` (la demo): si `$opciones !== []` → 422 en `opciones`; si
   `$banderas !== []` → 422 en `revision`; si no, devuelve de inmediato `estado = 'emitida'`, `lineas = []`, `total = neto = iva = 0`,
   `cobroAhora = null`, `modoPago = 'sin_pago'`, sin mirar la aprobación de precios ni el portafolio.
2. `! $this->catalogo->aprobado()` → `PreciosEnRevision`.
3. Cada clave de `$opciones` debe existir en `servicio.opciones[].code`; si no → `EntradaInvalida("opciones.<clave>", 'Opción desconocida.')`.
4. Por opción del catálogo, en el orden del catálogo (el campo del error es `opciones.<code>`). El arreglo
   `opciones` del resultado se arma en el orden de `servicio.opciones` (no en el del cliente: entra en el
   `snapshot_hash`):
   - `cantidad`: ausente = `min`. Debe ser `is_int` (no string, no float) y `>= min`; si no, 422. Si `> max`, se
     anota el motivo de revisión `"<code> > <max>"` (el valor queda guardado tal cual).
   - `si_no`: ausente = `false`. Debe ser `is_bool`; si no, 422.
   - `lista` con `multiple: false`: **obligatoria**; string que sea clave de `valores`; si no, 422.
   - `lista` con `multiple: true`: **obligatoria**; `array_is_list`, 1 a `max` elementos, strings, sin repetidos,
     todos claves de `valores`; si no, 422.
5. Cada bandera debe ser un string que esté en `servicio.revision_si` **y no contenga `>`** (las expresiones con `>`
   no se declaran: las calcula el motor) **ni sea un motivo que calcula el motor** (`tld_sin_costo_configurado`,
   constante `Cotizador::MOTIVOS_CALCULADOS = ['tld_sin_costo_configurado']`). Si no →
   `EntradaInvalida('revision', 'Motivo de revisión desconocido.')`.
   Toda validación (pasos 3–5) termina antes de decidir la revisión: una entrada inválida da 422 aunque haya bandera.
6. Motivo de revisión, el primero que aplique: (a) la primera bandera declarada, según el orden de `revision_si`;
   (b) la primera cantidad sobre su máximo, en el orden de las opciones; (c) `dominio` con
   `config()->integer('sitios.dominios.costos.'.$tld) <= 0` (la clave existe para los 4 TLD y el TLD ya se validó) → `tld_sin_costo_configurado`; (d) `! $autorizaPortafolio`
   → `sin_autorizacion_portafolio` (spec §10: el precio de lanzamiento exige la autorización). Con motivo:
   `estado = 'revision'`, `lineas = []`, `total = neto = iva = cobroAhora = null`.
7. Líneas y total (estado `emitida`), en el orden del catálogo:
   - general: primera línea `[concepto => nombre del servicio, cantidad => 1, unitario => precio.monto, subtotal => precio.monto]`;
     `cantidad` > 0 → `[etiqueta, n, monto_unitario, n × monto_unitario]`; `si_no` verdadero → `[etiqueta, 1, monto, monto]`;
     `lista` → una línea por valor elegido, en el orden de `valores` del catálogo (no en el del cliente), `["<etiqueta>: <valores[v]>", 1, monto_por_valor ?? 0, monto_por_valor ?? 0]`
     (también con monto 0: el cliente ve qué eligió).
   - `pagos_online`: **sin** línea base; solo las líneas de cada pasarela (`"Pasarela: Flow"`, 89.990 c/u).
   - `dominio`: `["Dominio: gestión", 1, precio.monto, precio.monto]` y `["Dominio .<tld>: registro", 1, costo, costo]`.
   - `total = Σ subtotal`; `[neto, iva] = Montos::netoIva(total)`; `cobroAhora = total` si `pago.modo = total`,
     `Montos::anticipo(total)` si `mitad`.
8. `plazoMin/plazoMax` = `plazo_dias_habiles` del servicio; `versionCatalogo` = `version` del catálogo.

**Test (primero):** `filament-admin/tests/Feature/Sitios/CotizadorTest.php`

```php
<?php

namespace Tests\Feature\Sitios\CotizadorTest;

use App\Sitios\Catalogo\Catalogo;
use App\Sitios\Cotizador\Cotizador;
use App\Sitios\Cotizador\EntradaInvalida;
use App\Sitios\Cotizador\Montos;
use App\Sitios\Cotizador\PreciosEnRevision;

function motorConCatalogo(bool $jsonAprobado = true, bool $configAprobada = true): Cotizador
{
    $datos = json_decode(file_get_contents(resource_path('catalog/sitios.json')), true, flags: JSON_THROW_ON_ERROR);
    $datos['aprobado_por_cesar'] = $jsonAprobado;
    $ruta = tempnam(sys_get_temp_dir(), 'cot');
    file_put_contents($ruta, json_encode($datos));
    config(['sitios.precios_aprobados' => $configAprobada]);
    $catalogo = Catalogo::desdeArchivo($ruta);
    @unlink($ruta);

    return new Cotizador($catalogo);
}

it('calcula el ticket de ejemplo: landing + 2 secciones + redacción', function (): void {
    $r = motorConCatalogo()->calcular('landing', ['seccion_extra' => 2, 'redaccion' => true], [], true);
    expect($r->estado)->toBe('emitida')
        ->and($r->motivo)->toBeNull()
        ->and($r->total)->toBe(129960)
        ->and($r->neto)->toBe(109210)
        ->and($r->iva)->toBe(20750)
        ->and($r->cobroAhora)->toBe(129960)
        ->and($r->modoPago)->toBe('total')
        ->and([$r->plazoMin, $r->plazoMax])->toBe([3, 5])
        ->and($r->lineas)->toBe([
            ['concepto' => 'Landing', 'cantidad' => 1, 'unitario' => 79990, 'subtotal' => 79990],
            ['concepto' => 'Sección adicional', 'cantidad' => 2, 'unitario' => 14990, 'subtotal' => 29980],
            ['concepto' => 'Redacción de textos', 'cantidad' => 1, 'unitario' => 19990, 'subtotal' => 19990],
        ]);
});

it('cobra la mitad como anticipo en el MVP', function (): void {
    $r = motorConCatalogo()->calcular('mvp', [], [], true);
    expect($r->total)->toBe(490000)
        ->and($r->cobroAhora)->toBe(245000)
        ->and($r->modoPago)->toBe('mitad')
        ->and([$r->neto, $r->iva])->toBe([411765, 78235]);
});

it('redondea el anticipo hacia arriba y formatea pesos', function (): void {
    expect(Montos::anticipo(129961))->toBe(64981)
        ->and(Montos::anticipo(490000))->toBe(245000)
        ->and(Montos::clp(129960))->toBe('$129.960')
        ->and(Montos::clp(0))->toBe('$0');
});

it('desglosa neto e IVA como la tabla de la spec', function (int $total, int $neto, int $iva): void {
    expect(Montos::netoIva($total))->toBe(['neto' => $neto, 'iva' => $iva]);
})->with([
    [129960, 109210, 20750], [79990, 67218, 12772], [199990, 168059, 31931], [349990, 294109, 55881],
    [490000, 411765, 78235], [89990, 75622, 14368], [29990, 25202, 4788], [49990, 42008, 7982],
    [9990, 8395, 1595], [39990, 33605, 6385], [590000, 495798, 94202],
]);

it('cobra pagos online por pasarela sin sumar el monto base', function (): void {
    $r = motorConCatalogo()->calcular('pagos_online', ['pasarela' => ['flow', 'webpay']], [], true);
    expect($r->total)->toBe(179980)
        ->and($r->lineas)->toBe([
            ['concepto' => 'Pasarela: Flow', 'cantidad' => 1, 'unitario' => 89990, 'subtotal' => 89990],
            ['concepto' => 'Pasarela: Webpay (Transbank)', 'cantidad' => 1, 'unitario' => 89990, 'subtotal' => 89990],
        ]);
});

it('cotiza un dominio con el costo configurado del TLD', function (): void {
    config(['sitios.dominios.costos.cl' => 12000]);
    $r = motorConCatalogo()->calcular('dominio', ['tld' => 'cl'], [], true);
    expect($r->total)->toBe(21990)
        ->and($r->lineas)->toBe([
            ['concepto' => 'Dominio: gestión', 'cantidad' => 1, 'unitario' => 9990, 'subtotal' => 9990],
            ['concepto' => 'Dominio .cl: registro', 'cantidad' => 1, 'unitario' => 12000, 'subtotal' => 12000],
        ]);
});

it('muestra la elección de una lista aunque no cueste', function (): void {
    $r = motorConCatalogo()->calcular('correo_profesional', ['proveedor' => 'google', 'casillas_5' => 1], [], true);
    expect($r->total)->toBe(39980)
        ->and($r->lineas)->toBe([
            ['concepto' => 'Correo profesional', 'cantidad' => 1, 'unitario' => 29990, 'subtotal' => 29990],
            ['concepto' => 'Proveedor: Google Workspace', 'cantidad' => 1, 'unitario' => 0, 'subtotal' => 0],
            ['concepto' => 'Bloque de 5 casillas más', 'cantidad' => 1, 'unitario' => 9990, 'subtotal' => 9990],
        ]);
});

it('deja en revisión un dominio sin costo configurado', function (): void {
    config(['sitios.dominios.costos.com' => 0]);
    $r = motorConCatalogo()->calcular('dominio', ['tld' => 'com'], [], true);
    expect($r->estado)->toBe('revision')->and($r->motivo)->toBe('tld_sin_costo_configurado')
        ->and($r->total)->toBeNull()->and($r->cobroAhora)->toBeNull()->and($r->lineas)->toBe([]);
});

it('deja en revisión una cantidad sobre el máximo con la regla del catálogo', function (): void {
    $r = motorConCatalogo()->calcular('landing', ['seccion_extra' => 4], [], true);
    expect($r->estado)->toBe('revision')->and($r->motivo)->toBe('seccion_extra > 3')->and($r->total)->toBeNull();
});

it('deja en revisión una bandera declarada', function (): void {
    $r = motorConCatalogo()->calcular('tienda_online', [], ['courier'], true);
    expect($r->estado)->toBe('revision')->and($r->motivo)->toBe('courier');
});

it('sin autorización de portafolio va a revisión', function (): void {
    $r = motorConCatalogo()->calcular('landing', [], [], false);
    expect($r->estado)->toBe('revision')->and($r->motivo)->toBe('sin_autorizacion_portafolio');
});

it('rechaza entradas inválidas sin ignorarlas', function (string $servicio, array $opciones, array $banderas, string $campo): void {
    $motor = motorConCatalogo();
    try {
        $motor->calcular($servicio, $opciones, $banderas, true);
        $this->fail('debió rechazar la entrada');
    } catch (EntradaInvalida $e) {
        expect($e->campo)->toBe($campo);
    }
})->with([
    'opción desconocida' => ['landing', ['hackeo' => 1], [], 'opciones.hackeo'],
    'cantidad como texto' => ['landing', ['seccion_extra' => '2'], [], 'opciones.seccion_extra'],
    'cantidad decimal' => ['landing', ['seccion_extra' => 1.5], [], 'opciones.seccion_extra'],
    'cantidad bajo el mínimo' => ['landing', ['seccion_extra' => -1], [], 'opciones.seccion_extra'],
    'si_no como texto' => ['landing', ['redaccion' => 'true'], [], 'opciones.redaccion'],
    'lista con repetidos' => ['pagos_online', ['pasarela' => ['flow', 'flow']], [], 'opciones.pasarela'],
    'lista con valor ajeno' => ['pagos_online', ['pasarela' => ['paypal']], [], 'opciones.pasarela'],
    'lista múltiple vacía' => ['pagos_online', ['pasarela' => []], [], 'opciones.pasarela'],
    'lista obligatoria ausente' => ['pagos_online', [], [], 'opciones.pasarela'],
    'tld fuera de la lista' => ['dominio', ['tld' => 'io'], [], 'opciones.tld'],
    'lista simple con arreglo' => ['correo_profesional', ['proveedor' => ['google']], [], 'opciones.proveedor'],
    'bandera de otro servicio' => ['landing', [], ['courier'], 'revision'],
    'expresión no declarable' => ['landing', [], ['seccion_extra > 3'], 'revision'],
    'servicio inexistente' => ['hackeo', [], [], 'servicio'],
    'la demo no lleva opciones' => ['demo', ['seccion_extra' => 1], [], 'opciones'],
    'la demo no lleva banderas' => ['demo', [], ['x'], 'revision'],
    'motivo calculado no declarable' => ['dominio', ['tld' => 'cl'], ['tld_sin_costo_configurado'], 'revision'],
]);

it('expone la validez y la versión de términos del catálogo', function (): void {
    $c = Catalogo::desdeArchivo();
    expect([$c->validezDias(), $c->terminosVersion()])->toBe([15, 'sitios-v1']);
});

it('emite la demo sin precio, sin anticipo y aunque los precios no estén aprobados', function (): void {
    $r = motorConCatalogo(false, false)->calcular('demo', [], [], false);
    expect($r->estado)->toBe('emitida')->and($r->modoPago)->toBe('sin_pago')
        ->and([$r->total, $r->neto, $r->iva, $r->cobroAhora])->toBe([0, 0, 0, null])
        ->and($r->lineas)->toBe([])->and([$r->plazoMin, $r->plazoMax])->toBe([2, 2]);
});

it('responde precios en revisión mientras César no apruebe', function (bool $json, bool $config): void {
    motorConCatalogo($json, $config)->calcular('landing', [], [], true);
})->with([[false, true], [true, false], [false, false]])->throws(PreciosEnRevision::class);

it('es determinista y ordena como el catálogo', function (): void {
    $motor = motorConCatalogo();
    $a = $motor->calcular('landing', ['seccion_extra' => 2, 'redaccion' => true], [], true);
    $b = $motor->calcular('landing', ['redaccion' => true, 'seccion_extra' => 2], [], true);
    expect($a->opciones)->toBe($b->opciones)->and($a)->toEqual($b)
        ->and(array_keys($a->opciones))->toBe(['seccion_extra', 'redaccion', 'idioma_extra']);
    expect($motor->calcular('pagos_online', ['pasarela' => ['webpay', 'flow']], [], true)->lineas[0]['concepto'])->toBe('Pasarela: Flow');
});
```

Cuenta: 3 + 11 (dataset) + 7 + 17 (dataset) + 1 + 1 + 3 (dataset) + 1 = **44 casos**.

**Verificación:**

```
bash $S/verificar.sh sitios-cotizador 1 --rojo '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/CotizadorTest.php"'
bash $S/verificar.sh sitios-cotizador 1 '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/CotizadorTest.php"'
```

Rojo: falla porque `App\Sitios\Cotizador\Cotizador` no existe. Verde: `44 passed`.

PHPStan de la tarea (nivel 8, antes del commit):
`bash $S/verificar.sh sitios-cotizador 1 '~/bin/carga-segura stan -- composer --working-dir=filament-admin stan'` → sin errores.

**Commit:** `git add -- filament-admin/app/Sitios/Cotizador filament-admin/tests/Feature/Sitios/CotizadorTest.php` y
`git commit --only -m "feat(sitios): motor de cotización determinista sobre el catálogo" -- filament-admin/app/Sitios/Catalogo/Catalogo.php filament-admin/app/Sitios/Cotizador filament-admin/tests/Feature/Sitios/CotizadorTest.php`
(`--only` falla con archivos que git aún no conoce: por eso el `add` acotado primero; igual en cada tarea).

## Tarea 2: tablas, modelos, código `NS-AAMM-XXXXXX` y token

**Archivos (nuevos):**

- `filament-admin/database/migrations/2026_12_11_000101_create_sitios_cotizaciones_table.php`: `id`; `uuid` único;
  `code` char(14) único; `token_hash` char(64); `service_code` string(40); `template_id` string(60) nullable
  (plantilla de la demo); `catalog_version` string(20);
  `options` json; `lines` json; `total`, `net`, `vat`, `charge_now` unsignedInteger nullable; `payment_mode`
  string(10); `status` string(20) indexado; `review_reason` string(60) nullable; `valid_until` date;
  `plazo_min`, `plazo_max` unsignedTinyInteger; `contact_name`, `contact_email`, `contact_phone`, `business_name`
  text nullable; `email_index` char(64) nullable indexado; `privacy_version`, `terms_version` string(20);
  `portfolio_consent` boolean; `portfolio_consent_at` timestamp nullable; `ip_hash` char(64); `accepted_at`
  timestamp nullable; `accepted_ip_hash`, `accepted_ua_hash`, `snapshot_hash` char(64) nullable;
  `accepted_terms_version` string(20) nullable; `retracto_excluido_at` timestamp nullable; `purge_after` date
  nullable indexado; timestamps.
- `filament-admin/database/migrations/2026_12_11_000102_create_sitios_cotizacion_eventos_table.php`: `id`;
  `cotizacion_id` `foreignId()->constrained('sitios_cotizaciones')->restrictOnDelete()`; `type` string(30);
  `data` json; `created_at` timestamp `useCurrent()`. Sin `updated_at`.
- `filament-admin/app/Models/SitiosCotizacion.php`: `$table = 'sitios_cotizaciones'`; `$fillable` explícito (todas
  las columnas salvo `id` y timestamps); casts: `options`/`lines` → `array`, `contact_name`, `contact_email`,
  `contact_phone`, `business_name` → `encrypted`, `valid_until`/`purge_after` → `date`, `accepted_at`,
  `portfolio_consent_at`, `retracto_excluido_at` → `datetime`, `portfolio_consent` → `boolean`, montos → `integer`.
  `eventos(): HasMany`. En `booted()`: `static::updating` lanza `\LogicException('Montos congelados.')` si el
  estado **original** no es `emitida` ni `revision` y cambia alguno de `lines`, `total`, `net`, `vat`,
  `charge_now`, `options`, `service_code`, `snapshot_hash`, `token_hash`, `code`, `payment_mode`,
  `catalog_version`, `terms_version`, `plazo_min`, `plazo_max`, `valid_until`, `accepted_at`,
  `accepted_ip_hash`, `accepted_ua_hash`, `accepted_terms_version`, `retracto_excluido_at` (la constancia queda
  congelada junto con los montos; cambiar `purge_after` y los datos de contacto sí se permite). Además, si el estado
  original ∉ {`emitida`, `revision`} y el nuevo ∈ {`emitida`, `revision`} → `\LogicException('Montos congelados.')`
  (una aceptada no vuelve atrás para editarla).
- `filament-admin/app/Models/SitiosCotizacionEvento.php`: `$table = 'sitios_cotizacion_eventos'`,
  `public $timestamps = false`, `$fillable = ['cotizacion_id', 'type', 'data']`, cast `data` → `array`,
  `created_at` → `datetime`; en `booted()`: `creating` pone `created_at = now()`; `updating` y `deleting` lanzan
  `\LogicException('Los eventos de cotización son de solo inserción.')`.
- `filament-admin/app/Sitios/Cotizador/CodigoDeCotizacion.php`:

```php
final class CodigoDeCotizacion
{
    public const ALFABETO = '0123456789ABCDEFGHJKMNPQRSTVWXYZ'; // Crockford sin I, L, O ni U (32 símbolos)
    /** @param (\Closure(): string)|null $sufijo  solo para tests; por omisión 6 × random_int(0, 31) */
    public function __construct(private readonly ?\Closure $sufijo = null) {}
    public function nuevo(\DateTimeInterface $cuando): string; // 'NS-'.$cuando->format('ym').'-'.<6>; hasta 5 intentos
                                                              // si el código ya existe en sitios_cotizaciones; luego \RuntimeException
}
```

- `filament-admin/app/Sitios/Cotizador/TokenDeAcceso.php`:
  `public static function nuevo(): array{token: string, hash: string}` (`bin2hex(random_bytes(32))` y su
  `hash('sha256', …)`) y `public static function coincide(?string $hashGuardado, string $token): bool` que hace
  **siempre** un `hash_equals` (contra `str_repeat('0', 64)` si no hay hash) y exige además
  `preg_match('/^[0-9a-f]{64}$/', $token)`.

**Test (primero):** `filament-admin/tests/Feature/Sitios/CotizacionModeloTest.php`

```php
<?php

namespace Tests\Feature\Sitios\CotizacionModeloTest;

use App\Models\SitiosCotizacion;
use App\Models\SitiosCotizacionEvento;
use App\Sitios\Cotizador\CodigoDeCotizacion;
use App\Sitios\Cotizador\TokenDeAcceso;
use Carbon\CarbonImmutable;
use Illuminate\Support\Facades\Crypt;
use Illuminate\Support\Facades\DB;

function filaCotizacionModelo(array $cambios = []): SitiosCotizacion
{
    return SitiosCotizacion::create(array_merge([
        'uuid' => (string) str()->uuid(), 'code' => 'NS-2612-AAAAAA', 'token_hash' => hash('sha256', 'x'),
        'service_code' => 'landing', 'catalog_version' => '2026-12-10.1', 'options' => [], 'payment_mode' => 'total',
        'lines' => [['concepto' => 'Landing', 'cantidad' => 1, 'unitario' => 79990, 'subtotal' => 79990]],
        'total' => 79990, 'net' => 67218, 'vat' => 12772, 'charge_now' => 79990, 'status' => 'emitida',
        'valid_until' => '2026-12-25', 'plazo_min' => 3, 'plazo_max' => 5, 'contact_name' => 'Ana Demo',
        'contact_email' => 'ana.demo@example.test', 'email_index' => str_repeat('c', 64), 'privacy_version' => 'sitios-v1',
        'terms_version' => 'sitios-v1', 'portfolio_consent' => true, 'ip_hash' => str_repeat('b', 64),
        'purge_after' => '2027-03-10',
    ], $cambios));
}

it('genera códigos NS-AAMM-XXXXXX sin I, L, O ni U', function (): void {
    $gen = new CodigoDeCotizacion();
    foreach (range(1, 200) as $_) {
        expect($gen->nuevo(CarbonImmutable::parse('2026-12-10')))->toMatch('/^NS-2612-[0-9A-HJKMNP-TV-Z]{6}$/');
    }
});

it('reintenta si el código ya existe y se rinde a los 5 choques', function (): void {
    filaCotizacionModelo(['code' => 'NS-2612-AAAAAA']);
    $seq = ['AAAAAA', 'BBBBBB'];
    $gen = new CodigoDeCotizacion(function () use (&$seq): string { return array_shift($seq); });
    expect($gen->nuevo(CarbonImmutable::parse('2026-12-10')))->toBe('NS-2612-BBBBBB');
    $n = 0;
    $siempre = new CodigoDeCotizacion(function () use (&$n): string {
        $n++;

        return 'AAAAAA';
    });
    expect(fn () => $siempre->nuevo(CarbonImmutable::parse('2026-12-10')))->toThrow(\RuntimeException::class);
    expect($n)->toBe(5);
});

it('crea tokens de 256 bits y compara en tiempo constante', function (): void {
    $a = TokenDeAcceso::nuevo();
    $b = TokenDeAcceso::nuevo();
    expect($a['token'])->toMatch('/^[0-9a-f]{64}$/')
        ->and($a['hash'])->toBe(hash('sha256', $a['token']))
        ->and($a['token'])->not->toBe($b['token'])
        ->and(TokenDeAcceso::coincide($a['hash'], $a['token']))->toBeTrue()
        ->and(TokenDeAcceso::coincide($a['hash'], $b['token']))->toBeFalse()
        ->and(TokenDeAcceso::coincide(null, $a['token']))->toBeFalse()
        ->and(TokenDeAcceso::coincide($a['hash'], strtoupper($a['token'])))->toBeFalse();
});

it('guarda el contacto cifrado', function (): void {
    filaCotizacionModelo();
    $fila = DB::table('sitios_cotizaciones')->first();
    expect($fila->contact_email)->not->toContain('ana.demo')
        ->and(Crypt::decryptString($fila->contact_name))->toBe('Ana Demo')
        ->and(SitiosCotizacion::first()->contact_email)->toBe('ana.demo@example.test');
});

it('los eventos son de solo inserción', function (): void {
    $c = filaCotizacionModelo();
    $e = SitiosCotizacionEvento::create(['cotizacion_id' => $c->id, 'type' => 'emitida', 'data' => ['estado' => 'emitida']]);
    expect($e->created_at)->not->toBeNull();
    expect(fn () => $e->update(['type' => 'otra']))->toThrow(\LogicException::class);
    expect(fn () => $e->delete())->toThrow(\LogicException::class);
    expect(SitiosCotizacionEvento::count())->toBe(1);
});

it('congela los montos después de aceptar', function (): void {
    $c = filaCotizacionModelo(['status' => 'aceptada']);
    expect(fn () => $c->update(['total' => 1]))->toThrow(\LogicException::class);
    $c->refresh();
    $c->update(['status' => 'pago_pendiente']); // cambiar el estado sí se puede
    expect($c->fresh()->total)->toBe(79990);
    $emitida = filaCotizacionModelo(['code' => 'NS-2612-CCCCCC']);
    $emitida->update(['total' => 80000]); // antes de aceptar, el panel puede corregir
    expect($emitida->fresh()->total)->toBe(80000);
});

it('congela la constancia después de aceptar', function (string $campo, mixed $valor): void {
    $c = filaCotizacionModelo(['status' => 'aceptada', 'accepted_at' => now(), 'retracto_excluido_at' => now()]);
    expect(fn () => $c->update([$campo => $valor]))->toThrow(\LogicException::class);
})->with([
    'accepted_at' => ['accepted_at', '2030-01-01 00:00:00'],
    'retracto_excluido_at' => ['retracto_excluido_at', null],
    'plazo_max' => ['plazo_max', 9],
    'valid_until' => ['valid_until', '2027-01-01'],
    'volver a emitida' => ['status', 'emitida'],
]);
```

**Verificación:** rojo y verde de `tests/Feature/Sitios/CotizacionModeloTest.php` con
`bash $S/verificar.sh sitios-cotizador 2 [--rojo] '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/CotizacionModeloTest.php"'`
→ verde `11 passed`.

PHPStan de la tarea (nivel 8, antes del commit):
`bash $S/verificar.sh sitios-cotizador 2 '~/bin/carga-segura stan -- composer --working-dir=filament-admin stan'` → sin errores.

**Commit:** `git add` acotado de los nuevos y
`git commit --only -m "feat(sitios): tablas de cotizaciones y eventos, código y token" -- filament-admin/database/migrations/2026_12_11_000101_create_sitios_cotizaciones_table.php filament-admin/database/migrations/2026_12_11_000102_create_sitios_cotizacion_eventos_table.php filament-admin/app/Models/SitiosCotizacion.php filament-admin/app/Models/SitiosCotizacionEvento.php filament-admin/app/Sitios/Cotizador/CodigoDeCotizacion.php filament-admin/app/Sitios/Cotizador/TokenDeAcceso.php filament-admin/tests/Feature/Sitios/CotizacionModeloTest.php`.

## Tarea 3: `POST /api/sitios/cotizaciones` (Turnstile, origen, throttle, demo, correo y aviso en cola)

**Archivos:**

- `filament-admin/config/sitios.php`: agregar **una** clave al final del arreglo, constante y sin variable de
  entorno: `'sitio_url' => 'https://sitios.next-ia.cl',`.
- `filament-admin/app/Http/Requests/Sitios/CotizacionRequest.php`: `authorize()` → `true`; `servicio`
  `required|string|max:40`; `opciones` `nullable|array`; `revision` `nullable|array|max:10`; `revision.*`
  `string|max:60`; `plantilla` `required_if:servicio,demo|nullable|string|regex:/^[a-z0-9-]{1,60}$/` (mensaje de `required_if`: «Elige una plantilla para tu demo.») más un cierre que falla («Esa
  plantilla no existe.») si el valor no está entre los `plantillas[].id` de `filament-admin/resources/catalog/plantillas.json` (solo se
  guarda si el servicio es `demo`); `nombre` `required|string|max:120`; `email` `required|email:rfc|max:190`; `telefono`
  `nullable|string|max:30|regex:/^[0-9 +()-]+$/`; `negocio` `nullable|string|max:120`; `acepta_privacidad`
  `accepted`; `acepta_portafolio` `boolean`; `sitio_web` (trampa) `nullable|string|max:500`;
  `cf-turnstile-response` `required|string|max:2048`. `messages()` con el copy de la spec §13 («Escribe tu
  nombre.», «Ese correo no parece válido: revisa que tenga @ y un dominio.», «Marca la casilla de privacidad
  para continuar.»). Cualquier otra clave del cuerpo (`total`, `lineas`, `precio`…) se ignora: el controlador usa
  solo `$request->validated()`.
- `filament-admin/resources/catalog/plantillas.json` (nuevo): copia **byte a byte** de
  `docs/superpowers/specs/assets-sitios/plantillas.json` (la misma fuente que copia `sitios-plantillas` al sitio);
  el servidor solo lee los `id`.
- `filament-admin/app/Jobs/Sitios/AvisarCotizacion.php`: `final class … implements ShouldQueue` (`Dispatchable,
  InteractsWithQueue, Queueable`); constructor `(public readonly string $codigo, public readonly string $servicio, public readonly string $evento, public readonly ?int $total, public readonly ?string $motivo)`;
  `handle(\App\Avisos\Telegram $t)` (cliente único de `sitios-contacto-seguro`) envía exactamente una de estas plantillas (spec §6.5), sin datos personales:
  - `emitida`: `Nueva cotización {codigo}: {servicio} (emitida, {Montos::clp(total)})`
  - `revision`: `Revisión pedida {codigo}: {servicio} (motivo: {motivo})`
  - `aceptada`: `Cotización aceptada {codigo}: {servicio}`
  - `demo`: `Demo pedida {codigo}: plantilla {plantilla}` (el `template_id` no es dato personal; dice qué
    construir). El constructor gana un sexto parámetro opcional `public readonly ?string $plantilla = null`; la
    demo despacha `AvisarCotizacion($code, $res->nombreServicio, 'demo', null, null, $templateId)` (el segundo
    argumento es SIEMPRE el nombre del servicio, nunca el campo `nombre` de la persona: no va PII a Telegram).
- `filament-admin/app/Mail/Sitios/CotizacionEmitida.php`: `Mailable` con
  `public function __construct(public string $codigo, public string $servicio, public string $enlace)`; `envelope()`
  con asunto `Tu cotización {codigo} de Next-IA Sitios`; `content()` con la vista de texto
  `filament-admin/resources/views/mail/sitios/cotizacion.blade.php` (el enlace y la línea «Guarda este enlace: es
  la llave de tu cotización.»); `attachments()` → `[]`.
- `filament-admin/app/Jobs/Sitios/EnviarCotizacionPorCorreo.php`: `implements ShouldQueue, ShouldBeEncrypted` (el
  token viaja cifrado en la cola); `use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;`; constructor
  `(public readonly int $cotizacionId, public readonly string $token)`; `handle()`:
  `$c = SitiosCotizacion::find($this->cotizacionId)`; si es `null` o `contact_email === null` → `return`;
  `$s = app(Catalogo::class)->servicio($c->service_code); $nombre = is_string($s['nombre'] ?? null) ? $s['nombre'] : $c->service_code;`
  y `Mail::to($c->contact_email)->send(new CotizacionEmitida($c->code, $nombre, config()->string('sitios.sitio_url').'/cotizacion/#'.$c->code.'.'.$this->token))`.
- `filament-admin/app/Http/Controllers/Api/Sitios/CotizacionController.php`, método
  `store(CotizacionRequest $r, TurnstileVerifier $turnstile, Huellas $huellas, Cotizador $cotizador, Catalogo $catalogo)`:
  1. `sitio_web` lleno → `202 {"data":{"recibido":true}}` sin guardar ni despachar.
  2. `$ipHash = $huellas->ip(IpCliente::clave($r))`, `$emailIndex = $huellas->correo($email)`; `ClavesFaltantes` →
     `503 {"message":"El cotizador no está disponible."}`.
  3. `$turnstile->verificar($token, IpCliente::real($r), 'cotizar')` falso → `422` en `cf-turnstile-response` con
     «No pudimos comprobar que no eres un robot. Recarga la página e inténtalo otra vez.»
  3b. Límite global **después** de Turnstile (como `sitios-contacto-seguro`: en el middleware, cualquiera con
     `curl` lo agotaría con basura): si `RateLimiter::tooManyAttempts('sitios-cotizar:global', 200)` →
     `429 {"message":"Too Many Attempts."}` sin guardar; si no, `RateLimiter::hit('sitios-cotizar:global', 3600)`.
  4. `$res = $cotizador->calcular(servicio, opciones ?? [], revision ?? [], (bool) acepta_portafolio)`;
     `PreciosEnRevision` → `409 {"message":"Precios en revisión."}`; `EntradaInvalida` →
     `ValidationException::withMessages([$e->campo => $e->getMessage()])` (422).
  4b. Tope por correo (que nadie use el formulario para inundar un buzón ajeno), **después** de `calcular` (los 409
     y 422 no gastan cupo) y solo en servicios que no son la demo (la demo tiene su propio control, paso 5):
     `$correoPermitido = ! RateLimiter::tooManyAttempts('sitios-cotizar:correo:'.$emailIndex, 3)`; si es `true`,
     `RateLimiter::hit('sitios-cotizar:correo:'.$emailIndex, 3600)`. Con el tope superado la cotización **se guarda
     y se responde normal** (la URL vuelve a quien envía, no hay nada que ocultar); lo único que cambia es que no se
     despacha `EnviarCotizacionPorCorreo` (paso 7). El aviso a Telegram sí se despacha.
  5. Demo (`modoPago = sin_pago`): si existe una cotización del mismo `service_code` con el mismo `email_index` y
     `created_at >= now()->subDays(30)`, responde **igual que un pedido nuevo** (spec §6.7: la respuesta no debe
     revelar que ese correo ya pidió una): genera `$codigo` y token igual que en el paso 6 y devuelve el mismo
     `201` del paso 8, pero **no** guarda nada, **no** manda correo y **no** avisa (ese enlace dará el 404
     uniforme). El tope no revela nada y el dueño real del correo ya tiene su enlace. La comprobación y la
     inserción de la demo (pasos 5 a 7) van dentro de
     `Cache::lock('sitios-demo:'.$emailIndex, 10)->block(3, fn () => …)`; si el lock no se obtiene
     (`LockTimeoutException`), se responde el mismo `201` indistinguible sin guardar (dos POST simultáneos no
     crean dos demos).
  6. En una transacción: `$codigo = app(CodigoDeCotizacion::class)->nuevo(now())`, `TokenDeAcceso::nuevo()` y la
     cotización con **exactamente** este mapeo de columnas:

     | columna | valor | columna | valor |
     |---|---|---|---|
     | `uuid` | `(string) Str::uuid()` | `code` / `token_hash` | `$codigo` / `hash` del token |
     | `service_code` | `$res->servicio` | `catalog_version` | `$res->versionCatalogo` |
     | `template_id` | `plantilla` solo si `modoPago = sin_pago`; si no `null` | `options` | `$res->opciones` |
     | `lines` | `$res->lineas` | `total` / `net` / `vat` | `$res->total` / `$res->neto` / `$res->iva` |
     | `charge_now` | `$res->cobroAhora` | `payment_mode` | `$res->modoPago` |
     | `status` | `$res->estado` | `review_reason` | `$res->motivo` |
     | `plazo_min` / `plazo_max` | `$res->plazoMin` / `$res->plazoMax` | `valid_until` | `today()->addDays($catalogo->validezDias())` |
     | `contact_name` | `nombre` | `contact_email` | `mb_strtolower(trim(email))` |
     | `contact_phone` | `telefono` | `business_name` | `negocio` |
     | `email_index` | `$emailIndex` | `ip_hash` | `$ipHash` |
     | `privacy_version` / `terms_version` | `$catalogo->terminosVersion()` | `portfolio_consent` | `(bool) acepta_portafolio` |
     | `portfolio_consent_at` | `now()` si autorizó; si no `null` | `purge_after` | `today()->addDays(90)` |

     y el evento `emitida` o `revision` con `data = ['estado' => …, 'motivo' => …, 'total' => …]`.
  7. Despacha `EnviarCotizacionPorCorreo($id, $token)` **solo si `$correoPermitido`** (en la demo, siempre) y `AvisarCotizacion($code, $nombreServicio, $estado, $total, $motivo)`
     (en la demo, el evento `demo` con la plantilla).
  8. `201 {"data":{"codigo":…, "estado":"emitida|revision", "motivo":…|null, "url":"/cotizacion/#<codigo>.<token>"}}`.
- `filament-admin/app/Providers/AppServiceProvider.php`: método privado `limitarCotizacionesSitios()` llamado desde
  `boot()` (solo límites por IP; el global va en el controlador, paso 3b):

```php
RateLimiter::for('sitios-cotizar', function (Request $request): array {
    $h = hash_hmac('sha256', IpCliente::clave($request), config()->string('app.key'));

    return [
        Limit::perMinute(5)->by('sitios-cotizar:min:'.$h),
        Limit::perHour(20)->by('sitios-cotizar:hora:'.$h),
    ];
});
RateLimiter::for('sitios-cotizacion', function (Request $request): Limit {
    return Limit::perMinute(30)->by('sitios-cotizacion:min:'.hash_hmac('sha256', IpCliente::clave($request), config()->string('app.key')));
});
```

- `filament-admin/routes/api.php`: **agregar al final** (sin tocar los bloques existentes):

```php
Route::prefix('sitios/cotizaciones')->middleware(\App\Http\Middleware\OrigenSitios::class)->group(function (): void {
    Route::post('/', [\App\Http\Controllers\Api\Sitios\CotizacionController::class, 'store'])
        ->middleware('throttle:sitios-cotizar')->name('api.sitios.cotizaciones.store');
    Route::get('/{codigo}', [\App\Http\Controllers\Api\Sitios\CotizacionController::class, 'show'])
        ->middleware('throttle:sitios-cotizacion')->name('api.sitios.cotizaciones.show');
    Route::post('/{codigo}/aceptar', [\App\Http\Controllers\Api\Sitios\CotizacionController::class, 'aceptar'])
        ->middleware('throttle:sitios-cotizacion')->name('api.sitios.cotizaciones.aceptar');
});
```

  (`show` y `aceptar` se implementan en la Tarea 4; en esta tarea responden 404.)
- `docs/CONTRATO-SITIOS.md`: agregar la sección `POST /api/sitios/cotizaciones` (cuerpo, `201`, `202`, `403`,
  `409`, `422`, `429`, `503`) con la nota de que el token solo viaja en el fragmento de la URL.

**Test (primero):** `filament-admin/tests/Feature/Sitios/CrearCotizacionTest.php`

```php
<?php

namespace Tests\Feature\Sitios\CrearCotizacionTest;

use App\Antibots\TurnstileVerifier;
use App\Jobs\Sitios\AvisarCotizacion;
use App\Jobs\Sitios\EnviarCotizacionPorCorreo;
use App\Mail\Sitios\CotizacionEmitida;
use App\Models\SitiosCotizacion;
use App\Models\SitiosCotizacionEvento;
use App\Sitios\Catalogo\Catalogo;
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Contracts\Queue\ShouldBeEncrypted;
use Illuminate\Http\Client\Request as PeticionHttp;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Mail;
use Illuminate\Support\Facades\Queue;
use Illuminate\Support\Facades\RateLimiter;

function catalogoParaCrearCotizacion(bool $aprobado): void
{
    $datos = json_decode((string) file_get_contents(resource_path('catalog/sitios.json')), true, flags: JSON_THROW_ON_ERROR);
    $datos['aprobado_por_cesar'] = $aprobado;
    $ruta = (string) tempnam(sys_get_temp_dir(), 'cot');
    file_put_contents($ruta, json_encode($datos));
    config(['sitios.precios_aprobados' => $aprobado]);
    app()->instance(Catalogo::class, Catalogo::desdeArchivo($ruta));
    @unlink($ruta);
}

/** @param array<string, mixed> $cambios @return array<string, mixed> */
function pedidoDeCotizacion(array $cambios = []): array
{
    return array_merge([
        'servicio' => 'landing', 'opciones' => ['seccion_extra' => 2, 'redaccion' => true],
        'nombre' => 'Ana Demo', 'email' => 'ana.demo@example.test', 'telefono' => '+56 9 0000 0000',
        'acepta_privacidad' => true, 'acepta_portafolio' => true, 'cf-turnstile-response' => 'token-valido',
    ], $cambios);
}

/** @param array<string, mixed> $datos */
function postCotizacion(array $datos, string $origen = 'https://sitios.next-ia.cl'): \Illuminate\Testing\TestResponse
{
    return test()->postJson('/api/sitios/cotizaciones', $datos, ['Origin' => $origen]);
}

beforeEach(function (): void {
    config([
        'sitios.api.origenes' => ['https://sitios.next-ia.cl'],
        'sitios.api.proxies_confiables' => [],
        'sitios.privacidad.ip_hash_key' => 'clave-ip-prueba',
        'sitios.privacidad.blind_index_key' => 'clave-indice-prueba',
    ]);
    $this->espia = new class implements TurnstileVerifier {
        /** @var list<array{0: ?string, 1: ?string}> */
        public array $llamadas = [];

        public function verificar(string $token, ?string $ip, ?string $accion = null): bool
        {
            $this->llamadas[] = [$accion, $ip];

            return $token === 'token-valido';
        }
    };
    app()->instance(TurnstileVerifier::class, $this->espia);
    catalogoParaCrearCotizacion(true);
    Queue::fake();
});

it('emite la cotización del ticket de ejemplo con código y token en el fragmento', function (): void {
    $r = postCotizacion(pedidoDeCotizacion())->assertStatus(201)->assertJsonPath('data.estado', 'emitida');
    $codigo = (string) $r->json('data.codigo');
    expect($codigo)->toMatch('/^NS-\d{4}-[0-9A-HJKMNP-TV-Z]{6}$/');
    expect($r->json('data.url'))->toMatch('/^\/cotizacion\/#NS-\d{4}-[0-9A-HJKMNP-TV-Z]{6}\.[0-9a-f]{64}$/');
    $token = substr((string) $r->json('data.url'), strlen("/cotizacion/#{$codigo}."));
    $c = SitiosCotizacion::where('code', $codigo)->firstOrFail();
    expect($c->token_hash)->toBe(hash('sha256', $token))
        ->and([$c->total, $c->net, $c->vat, $c->charge_now])->toBe([129960, 109210, 20750, 129960])
        ->and($c->valid_until->toDateString())->toBe(today()->addDays(15)->toDateString())
        ->and($c->purge_after->toDateString())->toBe(today()->addDays(90)->toDateString())
        ->and($c->ip_hash)->toBe(hash_hmac('sha256', '127.0.0.1', 'clave-ip-prueba'))
        ->and($c->email_index)->toBe(hash_hmac('sha256', 'ana.demo@example.test', 'clave-indice-prueba'));
    $crudo = (string) json_encode(DB::table('sitios_cotizaciones')->get());
    expect($crudo)->not->toContain($token)->not->toContain('ana.demo')->not->toContain('127.0.0.1');
    expect(SitiosCotizacionEvento::where('cotizacion_id', $c->id)->pluck('type')->all())->toBe(['emitida']);
    expect($this->espia->llamadas)->toBe([['cotizar', '127.0.0.1']]);
    Queue::assertPushed(EnviarCotizacionPorCorreo::class, fn ($j): bool => $j instanceof ShouldBeEncrypted);
    Queue::assertPushed(AvisarCotizacion::class, fn (AvisarCotizacion $j): bool => $j->evento === 'emitida' && $j->total === 129960);
});

it('ignora los precios que mande el cliente', function (): void {
    postCotizacion(pedidoDeCotizacion(['total' => 1, 'precio' => 1, 'lineas' => [['concepto' => 'x', 'subtotal' => 1]]]))
        ->assertStatus(201);
    expect(SitiosCotizacion::firstOrFail()->total)->toBe(129960);
});

it('deja en revisión sin precio y lo dice', function (): void {
    postCotizacion(pedidoDeCotizacion(['servicio' => 'tienda_online', 'opciones' => [], 'revision' => ['courier']]))
        ->assertStatus(201)->assertJsonPath('data.estado', 'revision')->assertJsonPath('data.motivo', 'courier');
    expect(SitiosCotizacion::firstOrFail()->total)->toBeNull()
        ->and(SitiosCotizacion::firstOrFail()->review_reason)->toBe('courier');
});

it('responde 409 mientras los precios no estén aprobados', function (): void {
    catalogoParaCrearCotizacion(false);
    postCotizacion(pedidoDeCotizacion())->assertStatus(409)->assertExactJson(['message' => 'Precios en revisión.']);
    expect(SitiosCotizacion::count())->toBe(0);
});

it('responde 422 ante una opción desconocida', function (): void {
    postCotizacion(pedidoDeCotizacion(['opciones' => ['hackeo' => 1]]))->assertStatus(422)->assertJsonValidationErrors('opciones.hackeo');
    expect(SitiosCotizacion::count())->toBe(0);
});

it('exige Turnstile, privacidad y origen', function (): void {
    postCotizacion(pedidoDeCotizacion(['cf-turnstile-response' => 'otro']))->assertStatus(422)->assertJsonValidationErrors('cf-turnstile-response');
    postCotizacion(pedidoDeCotizacion(['acepta_privacidad' => false]))->assertStatus(422)
        ->assertJsonValidationErrors(['acepta_privacidad' => 'Marca la casilla de privacidad para continuar.']);
    postCotizacion(pedidoDeCotizacion(), 'https://malicioso.test')->assertStatus(403);
    expect(SitiosCotizacion::count())->toBe(0);
    Queue::assertNothingPushed();
});

it('descarta en silencio lo que llena la trampa', function (): void {
    postCotizacion(pedidoDeCotizacion(['sitio_web' => 'http://spam.test']))->assertStatus(202)->assertExactJson(['data' => ['recibido' => true]]);
    expect(SitiosCotizacion::count())->toBe(0);
    Queue::assertNothingPushed();
});

it('no abre el cotizador sin claves de privacidad', function (): void {
    config(['sitios.privacidad.ip_hash_key' => '']);
    postCotizacion(pedidoDeCotizacion())->assertStatus(503)->assertExactJson(['message' => 'El cotizador no está disponible.']);
    expect(SitiosCotizacion::count())->toBe(0);
});

it('limita a 5 cotizaciones por minuto por dirección', function (): void {
    foreach (range(1, 5) as $i) {
        postCotizacion(pedidoDeCotizacion(['email' => "p{$i}@example.test"]))->assertStatus(201);
    }
    postCotizacion(pedidoDeCotizacion(['email' => 'p6@example.test']))->assertStatus(429);
});

it('define los límites por dirección con claves distintas', function (): void {
    $limiter = RateLimiter::limiter('sitios-cotizar');
    expect($limiter)->not->toBeNull();
    $peticion = Request::create('/api/sitios/cotizaciones', 'POST', [], [], [], ['REMOTE_ADDR' => '203.0.113.5']);
    $h = hash_hmac('sha256', '203.0.113.5', config()->string('app.key'));
    /** @var list<Limit> $limites */
    $limites = $limiter($peticion);
    expect(array_map(fn (Limit $l): array => [$l->key, $l->maxAttempts, $l->decaySeconds], $limites))->toBe([
        ['sitios-cotizar:min:'.$h, 5, 60], ['sitios-cotizar:hora:'.$h, 20, 3600],
    ]);
    $lectura = RateLimiter::limiter('sitios-cotizacion');
    expect($lectura)->not->toBeNull();
    $l = $lectura($peticion);
    expect([$l->key, $l->maxAttempts, $l->decaySeconds])->toBe(['sitios-cotizacion:min:'.$h, 30, 60]);
});

it('manda como máximo 3 correos de cotización por hora al mismo correo, pero guarda todas', function (): void {
    foreach (range(1, 4) as $_) {
        postCotizacion(pedidoDeCotizacion())->assertStatus(201)->assertJsonPath('data.estado', 'emitida');
    }
    expect(SitiosCotizacion::count())->toBe(4);
    Queue::assertPushed(EnviarCotizacionPorCorreo::class, 3);
    Queue::assertPushed(AvisarCotizacion::class, 4);
});

it('los pedidos rechazados por el motor no gastan el cupo de correos', function (): void {
    foreach (range(1, 3) as $_) {
        postCotizacion(pedidoDeCotizacion(['opciones' => ['hackeo' => 1]]))->assertStatus(422);
    }
    postCotizacion(pedidoDeCotizacion())->assertStatus(201);
    Queue::assertPushed(EnviarCotizacionPorCorreo::class, 1);
});

it('una demo sin plantilla responde 422 en plantilla', function (): void {
    catalogoParaCrearCotizacion(false);
    postCotizacion(pedidoDeCotizacion(['servicio' => 'demo', 'opciones' => [], 'acepta_portafolio' => false]))
        ->assertStatus(422)->assertJsonValidationErrors(['plantilla' => 'Elige una plantilla para tu demo.']);
    expect(SitiosCotizacion::count())->toBe(0);
});

it('las peticiones con Turnstile inválido no cuentan para el límite global', function (): void {
    foreach (range(1, 3) as $i) {
        postCotizacion(pedidoDeCotizacion(['cf-turnstile-response' => 'otro', 'email' => "x{$i}@example.test"]))->assertStatus(422);
    }
    expect(RateLimiter::attempts('sitios-cotizar:global'))->toBe(0);
    postCotizacion(pedidoDeCotizacion())->assertStatus(201);
    expect(RateLimiter::attempts('sitios-cotizar:global'))->toBe(1);
});

it('con el contador global lleno responde 429 a una petición válida', function (): void {
    foreach (range(1, 200) as $_) {
        RateLimiter::hit('sitios-cotizar:global', 3600);
    }
    postCotizacion(pedidoDeCotizacion())->assertStatus(429);
    expect(SitiosCotizacion::count())->toBe(0);
});

it('emite la demo con su plantilla y acepta una sola por correo cada 30 días', function (): void {
    catalogoParaCrearCotizacion(false); // la demo no depende de la aprobación de precios
    $demo = ['servicio' => 'demo', 'opciones' => [], 'acepta_portafolio' => false, 'plantilla' => 'cafeteria'];
    $primera = postCotizacion(pedidoDeCotizacion($demo))->assertStatus(201)->assertJsonPath('data.estado', 'emitida');
    $c = SitiosCotizacion::firstOrFail();
    expect([$c->total, $c->charge_now, $c->payment_mode, $c->template_id])->toBe([0, null, 'sin_pago', 'cafeteria']);
    Queue::fake();
    $repetida = postCotizacion(pedidoDeCotizacion($demo + ['email' => 'ANA.Demo@Example.test']))->assertStatus(201);
    expect(array_keys((array) $repetida->json('data')))->toBe(array_keys((array) $primera->json('data')))
        ->and($repetida->json('data.estado'))->toBe('emitida')
        ->and($repetida->json('data.url'))->toMatch('/^\/cotizacion\/#NS-\d{4}-[0-9A-HJKMNP-TV-Z]{6}\.[0-9a-f]{64}$/')
        ->and(SitiosCotizacion::count())->toBe(1);
    Queue::assertNothingPushed();
    expect(file_get_contents(resource_path('catalog/plantillas.json')))
        ->toBe(file_get_contents(base_path('../docs/superpowers/specs/assets-sitios/plantillas.json')));
    postCotizacion(pedidoDeCotizacion(['plantilla' => 'no-existe', 'email' => 'otra@example.test'] + $demo))
        ->assertStatus(422)->assertJsonValidationErrors('plantilla');
    $this->travel(31)->days();
    postCotizacion(pedidoDeCotizacion($demo))->assertStatus(201);
    expect(SitiosCotizacion::where('service_code', 'demo')->count())->toBe(2);
});

it('manda el enlace con el token solo por correo', function (): void {
    $r = postCotizacion(pedidoDeCotizacion())->assertStatus(201);
    $codigo = (string) $r->json('data.codigo');
    $token = substr((string) $r->json('data.url'), strlen("/cotizacion/#{$codigo}."));
    Mail::fake();
    (new EnviarCotizacionPorCorreo(SitiosCotizacion::firstOrFail()->id, $token))->handle();
    Mail::assertSent(CotizacionEmitida::class, function (CotizacionEmitida $m) use ($codigo, $token): bool {
        $m->assertSeeInText("https://sitios.next-ia.cl/cotizacion/#{$codigo}.{$token}");
        $m->assertSeeInText('Guarda este enlace: es la llave de tu cotización.');

        return $m->hasTo('ana.demo@example.test') && $m->attachments() === [];
    });
});

it('avisa a César con las plantillas, sin datos personales', function (): void {
    config(['sitios.avisos.telegram_bot_token' => 'TOKEN-PRUEBA', 'sitios.avisos.telegram_chat_id' => '42']);
    Http::fake(['api.telegram.org/*' => Http::response(['ok' => true])]);
    app()->call([new AvisarCotizacion('NS-2612-7KQ4PZ', 'Landing', 'emitida', 129960, null), 'handle']);
    app()->call([new AvisarCotizacion('NS-2612-7KQ4PZ', 'Tienda online', 'revision', null, 'courier'), 'handle']);
    app()->call([new AvisarCotizacion('NS-2612-7KQ4PZ', 'Landing', 'aceptada', null, null), 'handle']);
    Http::assertSent(fn (PeticionHttp $p): bool => $p['text'] === 'Nueva cotización NS-2612-7KQ4PZ: Landing (emitida, $129.960)');
    Http::assertSent(fn (PeticionHttp $p): bool => $p['text'] === 'Revisión pedida NS-2612-7KQ4PZ: Tienda online (motivo: courier)');
    app()->call([new AvisarCotizacion('NS-2612-7KQ4PZ', 'Demo gratis', 'demo', null, null, 'cafeteria'), 'handle']);
    Http::assertSent(fn (PeticionHttp $p): bool => $p['text'] === 'Cotización aceptada NS-2612-7KQ4PZ: Landing');
    Http::assertSent(fn (PeticionHttp $p): bool => $p['text'] === 'Demo pedida NS-2612-7KQ4PZ: plantilla cafeteria');
    Http::assertSentCount(4);
});

```

**Verificación:**

```
bash $S/verificar.sh sitios-cotizador 3 --rojo '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/CrearCotizacionTest.php"'
bash $S/verificar.sh sitios-cotizador 3 '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/CrearCotizacionTest.php tests/Feature/Sitios/ConfiguracionTest.php"'
```

Rojo: la ruta no existe. Verde: `18 passed` más todos los de `ConfiguracionTest` sin fallos (este plan
no agrega variables `SITIOS_*`).

PHPStan de la tarea (nivel 8, antes del commit):
`bash $S/verificar.sh sitios-cotizador 3 '~/bin/carga-segura stan -- composer --working-dir=filament-admin stan'` → sin errores.

**Commit:** `git add` acotado de los nuevos y
`git commit --only -m "feat(sitios): emitir cotizaciones con token, demo, correo y aviso" -- filament-admin/config/sitios.php filament-admin/resources/catalog/plantillas.json filament-admin/app/Http/Requests/Sitios/CotizacionRequest.php filament-admin/app/Http/Controllers/Api/Sitios/CotizacionController.php filament-admin/app/Jobs/Sitios/AvisarCotizacion.php filament-admin/app/Jobs/Sitios/EnviarCotizacionPorCorreo.php filament-admin/app/Mail/Sitios filament-admin/resources/views/mail/sitios filament-admin/app/Providers/AppServiceProvider.php filament-admin/routes/api.php docs/CONTRATO-SITIOS.md filament-admin/tests/Feature/Sitios/CrearCotizacionTest.php`.

## Tarea 4: ver y aceptar con token (404 uniforme, constancia y exclusión del retracto)

**Archivos:**

- `filament-admin/app/Sitios/Cotizador/Snapshot.php`: `public static function json(SitiosCotizacion $c): string` =
  `json_encode(['codigo' => code, 'servicio' => service_code, 'opciones' => options, 'lineas' => lines, 'neto' => net, 'iva' => vat, 'total' => total, 'cobro_ahora' => charge_now, 'modo_pago' => payment_mode, 'plazo' => ['min' => plazo_min, 'max' => plazo_max], 'valida_hasta' => valid_until->toDateString(), 'catalogo_version' => catalog_version, 'terminos_version' => terms_version], JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_THROW_ON_ERROR)`
  (claves en ese orden fijo) y `hash(SitiosCotizacion $c): string` = `hash('sha256', self::json($c))`.
- `filament-admin/app/Sitios/Contacto/Huellas.php`: **agregar** el método de instancia
  `public function agente(string $ua): string` = `hash_hmac('sha256', $ua, <ip_hash_key>)` (misma clave y misma
  `ClavesFaltantes` que `ip()`). No se cambia nada más.
- `filament-admin/app/Http/Requests/Sitios/AceptarCotizacionRequest.php`: `authorize()` → `true`; `acepta_terminos`
  `accepted`; `terminos_version` `['required', 'string', Rule::in([app(Catalogo::class)->terminosVersion()])]` (nunca concatenado en un string de reglas);
  `acepta_exclusion_retracto` `accepted` (mensaje: «Para aceptar debes marcar la renuncia al derecho a
  retracto.»); `cf-turnstile-response` `required|string|max:2048`.
- `CotizacionController::show(Request $r, string $codigo)` y
  `aceptar(AceptarCotizacionRequest $r, string $codigo, TurnstileVerifier $turnstile, Huellas $huellas, Catalogo $catalogo)`:
  - Localizar: `$c = preg_match('/^NS-\d{4}-[0-9A-HJKMNP-TV-Z]{6}$/', $codigo) === 1 ? SitiosCotizacion::where('code', $codigo)->first() : null;`
    `$ok = TokenDeAcceso::coincide($c?->token_hash, (string) $r->header('X-Cotizacion-Token'))` (la comparación
    se ejecuta siempre); si `! $ok || $c === null` → `404 {"message":"Cotización no encontrada."}`. Mismo cuerpo y
    mismo código para token ausente, token malo, código inexistente y código mal formado.
  - `show` → `200 {"data": <presentación>}` con **exactamente** estas claves y en este orden: `codigo`, `estado`
    (`vencida` si `status = emitida` y `valid_until < today()`), `servicio` (`{code, nombre}`), `lineas`, `neto`,
    `iva`, `total`, `cobro_ahora`, `modo_pago`, `plazo` (`{min, max}`), `valida_hasta` (`Y-m-d`),
    `motivo_revision`, `terminos_version`, `aceptada_en` (ISO 8601 o null). Nunca nombre, correo, teléfono,
    negocio ni hashes.
  - `aceptar`, después de localizar: Turnstile con `IpCliente::real($r)` y acción `aceptar` (422 como en la
    Tarea 3); `payment_mode === 'sin_pago'` (la demo no se acepta ni lleva renuncia al retracto) →
    `409 {"message":"La cotización no se puede aceptar en su estado actual."}`; `! $catalogo->aprobado()` → 409
    «Precios en revisión.»; huellas
    `$huellas->ip(IpCliente::clave($r))` y `$huellas->agente((string) $r->userAgent())` **antes** de la
    transacción (`ClavesFaltantes` → `503 {"message":"El cotizador no está disponible."}`); en transacción, con
    `$fila = SitiosCotizacion::whereKey($c->id)->lockForUpdate()->firstOrFail()`: si `$fila->status !== 'emitida'`
    → `409 {"message":"La cotización no se puede aceptar en su estado actual."}`; si `$fila->valid_until < today()`
    → `409 {"message":"La cotización venció."}`; si no, actualiza `$fila`: `status = 'aceptada'`,
    `accepted_at = now()`, `accepted_ip_hash`, `accepted_ua_hash`, `accepted_terms_version`,
    `retracto_excluido_at = now()`, `snapshot_hash = Snapshot::hash($fila)` y `purge_after = null` (la constancia
    de una firma electrónica simple no se purga a los 90 días; la retención la fija `sitios-pago-flow`); crea el
    evento `aceptada` con `data = ['terminos_version' => $catalogo->terminosVersion(), 'snapshot_hash' => …, 'retracto_excluido' => true]`;
    tras el commit despacha `AvisarCotizacion($code, $nombreServicio, 'aceptada', null, null)`, con
    `$nombreServicio = $catalogo->servicio($fila->service_code)['nombre']` si es `string`, si no `$fila->service_code`
    (nunca el nombre de la persona); `accepted_terms_version = $catalogo->terminosVersion()`; responde
    `200 {"data": <presentación>}`.

- `docs/CONTRATO-SITIOS.md`: agregar `GET /api/sitios/cotizaciones/{codigo}` y
  `POST /api/sitios/cotizaciones/{codigo}/aceptar`: cabecera `X-Cotizacion-Token` (nunca en la URL), cuerpo del
  aceptar, `200` con las claves de la presentación, el `404` uniforme, los tres `409`, `422`, `429` y `503`.

**Test (primero):** `filament-admin/tests/Feature/Sitios/AccesoACotizacionTest.php`

```php
<?php

namespace Tests\Feature\Sitios\AccesoACotizacionTest;

use App\Antibots\TurnstileVerifier;
use App\Jobs\Sitios\AvisarCotizacion;
use App\Models\SitiosCotizacion;
use App\Models\SitiosCotizacionEvento;
use App\Sitios\Catalogo\Catalogo;
use Illuminate\Support\Facades\Queue;

/** @param array<string, mixed> $cambios @return array{0: string, 1: string} [codigo, token] */
function emitirParaAcceso(array $cambios = []): array
{
    $r = test()->postJson('/api/sitios/cotizaciones', array_merge([
        'servicio' => 'landing', 'opciones' => ['seccion_extra' => 2, 'redaccion' => true], 'nombre' => 'Ana Demo',
        'email' => 'ana.demo@example.test', 'acepta_privacidad' => true, 'acepta_portafolio' => true,
        'cf-turnstile-response' => 'token-valido',
    ], $cambios), ['Origin' => 'https://sitios.next-ia.cl'])->assertStatus(201);
    $codigo = (string) $r->json('data.codigo');

    return [$codigo, substr((string) $r->json('data.url'), strlen("/cotizacion/#{$codigo}."))];
}

function verCotizacionHttp(string $codigo, ?string $token): \Illuminate\Testing\TestResponse
{
    $h = ['Origin' => 'https://sitios.next-ia.cl'];
    if ($token !== null) {
        $h['X-Cotizacion-Token'] = $token;
    }

    return test()->getJson('/api/sitios/cotizaciones/'.rawurlencode($codigo), $h);
}

/** @param array<string, mixed> $cambios */
function aceptarCotizacionHttp(string $codigo, string $token, array $cambios = []): \Illuminate\Testing\TestResponse
{
    return test()->postJson("/api/sitios/cotizaciones/{$codigo}/aceptar", array_merge([
        'acepta_terminos' => true, 'terminos_version' => 'sitios-v1', 'acepta_exclusion_retracto' => true,
        'cf-turnstile-response' => 'token-valido',
    ], $cambios), ['Origin' => 'https://sitios.next-ia.cl', 'X-Cotizacion-Token' => $token, 'User-Agent' => 'Navegador/1.0']);
}

beforeEach(function (): void {
    config([
        'sitios.api.origenes' => ['https://sitios.next-ia.cl'],
        'sitios.api.proxies_confiables' => [],
        'sitios.privacidad.ip_hash_key' => 'clave-ip-prueba',
        'sitios.privacidad.blind_index_key' => 'clave-indice-prueba',
        'sitios.precios_aprobados' => true,
    ]);
    $datos = json_decode((string) file_get_contents(resource_path('catalog/sitios.json')), true, flags: JSON_THROW_ON_ERROR);
    $datos['aprobado_por_cesar'] = true;
    $ruta = (string) tempnam(sys_get_temp_dir(), 'cot');
    file_put_contents($ruta, json_encode($datos));
    app()->instance(Catalogo::class, Catalogo::desdeArchivo($ruta));
    @unlink($ruta);
    $this->espia = new class implements TurnstileVerifier {
        /** @var list<?string> */
        public array $acciones = [];

        public function verificar(string $token, ?string $ip, ?string $accion = null): bool
        {
            $this->acciones[] = $accion;

            return $token === 'token-valido';
        }
    };
    app()->instance(TurnstileVerifier::class, $this->espia);
    Queue::fake();
});

it('muestra la cotización con su token, solo con los campos públicos', function (): void {
    [$codigo, $token] = emitirParaAcceso();
    $r = verCotizacionHttp($codigo, $token)->assertOk()
        ->assertJsonPath('data.codigo', $codigo)->assertJsonPath('data.estado', 'emitida')
        ->assertJsonPath('data.total', 129960)->assertJsonPath('data.neto', 109210)->assertJsonPath('data.iva', 20750)
        ->assertJsonPath('data.cobro_ahora', 129960)->assertJsonPath('data.modo_pago', 'total')
        ->assertJsonPath('data.plazo', ['min' => 3, 'max' => 5])->assertJsonPath('data.terminos_version', 'sitios-v1')
        ->assertJsonPath('data.valida_hasta', today()->addDays(15)->toDateString())
        ->assertJsonPath('data.servicio', ['code' => 'landing', 'nombre' => 'Landing'])
        ->assertJsonCount(3, 'data.lineas');
    expect(array_keys((array) $r->json('data')))->toBe(['codigo', 'estado', 'servicio', 'lineas', 'neto', 'iva', 'total',
        'cobro_ahora', 'modo_pago', 'plazo', 'valida_hasta', 'motivo_revision', 'terminos_version', 'aceptada_en']);
    expect((string) $r->getContent())->not->toContain('ana.demo')->not->toContain('Ana Demo')->not->toContain($token)
        ->not->toContain(hash('sha256', $token));
});

it('responde el mismo 404 sin revelar si el código existe', function (): void {
    [$codigo, $token] = emitirParaAcceso();
    $otro = str_repeat('a', 64);
    $respuestas = [
        verCotizacionHttp($codigo, $otro), verCotizacionHttp($codigo, null), verCotizacionHttp('NS-2612-ZZZZZZ', $token),
        verCotizacionHttp("x' OR '1'='1", $token), verCotizacionHttp('NS-2612-IIIIII', $token),
        verCotizacionHttp($codigo, strtoupper($token)), aceptarCotizacionHttp($codigo, $otro),
    ];
    foreach ($respuestas as $r) {
        $r->assertStatus(404)->assertExactJson(['message' => 'Cotización no encontrada.']);
    }
    expect(SitiosCotizacion::firstOrFail()->status)->toBe('emitida');
});

it('limita las lecturas a 30 por minuto por dirección', function (): void {
    [$codigo, $token] = emitirParaAcceso();
    foreach (range(1, 30) as $_) {
        verCotizacionHttp($codigo, str_repeat('b', 64))->assertStatus(404);
    }
    verCotizacionHttp($codigo, $token)->assertStatus(429);
});

it('acepta con constancia de términos, huella y exclusión del retracto', function (): void {
    [$codigo, $token] = emitirParaAcceso();
    aceptarCotizacionHttp($codigo, $token)->assertOk()->assertJsonPath('data.estado', 'aceptada');
    $c = SitiosCotizacion::where('code', $codigo)->firstOrFail();
    $esperado = hash('sha256', (string) json_encode([
        'codigo' => $codigo, 'servicio' => 'landing', 'opciones' => $c->options, 'lineas' => $c->lines, 'neto' => 109210,
        'iva' => 20750, 'total' => 129960, 'cobro_ahora' => 129960, 'modo_pago' => 'total', 'plazo' => ['min' => 3, 'max' => 5],
        'valida_hasta' => today()->addDays(15)->toDateString(), 'catalogo_version' => $c->catalog_version,
        'terminos_version' => 'sitios-v1',
    ], JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES));
    expect($c->accepted_at)->not->toBeNull()
        ->and($c->retracto_excluido_at)->not->toBeNull()
        ->and($c->purge_after)->toBeNull()
        ->and($c->accepted_terms_version)->toBe('sitios-v1')
        ->and($c->accepted_ip_hash)->toBe(hash_hmac('sha256', '127.0.0.1', 'clave-ip-prueba'))
        ->and($c->accepted_ua_hash)->toBe(hash_hmac('sha256', 'Navegador/1.0', 'clave-ip-prueba'))
        ->and($c->snapshot_hash)->toBe($esperado);
    $evento = SitiosCotizacionEvento::where('cotizacion_id', $c->id)->where('type', 'aceptada')->firstOrFail();
    expect($evento->data)->toBe(['terminos_version' => 'sitios-v1', 'snapshot_hash' => $esperado, 'retracto_excluido' => true]);
    expect($this->espia->acciones)->toBe(['cotizar', 'aceptar']);
    Queue::assertPushed(AvisarCotizacion::class, fn (AvisarCotizacion $j): bool => $j->evento === 'aceptada');
});

it('exige aceptar los términos vigentes y la exclusión del retracto', function (): void {
    [$codigo, $token] = emitirParaAcceso();
    aceptarCotizacionHttp($codigo, $token, ['acepta_exclusion_retracto' => false])->assertStatus(422)->assertJsonValidationErrors('acepta_exclusion_retracto');
    aceptarCotizacionHttp($codigo, $token, ['terminos_version' => 'sitios-v0'])->assertStatus(422)->assertJsonValidationErrors('terminos_version');
    aceptarCotizacionHttp($codigo, $token, ['acepta_terminos' => false])->assertStatus(422)->assertJsonValidationErrors('acepta_terminos');
    aceptarCotizacionHttp($codigo, $token, ['cf-turnstile-response' => 'otro'])->assertStatus(422)->assertJsonValidationErrors('cf-turnstile-response');
    expect(SitiosCotizacion::firstOrFail()->status)->toBe('emitida');
});

it('no acepta dos veces ni una cotización en revisión', function (): void {
    [$codigo, $token] = emitirParaAcceso();
    aceptarCotizacionHttp($codigo, $token)->assertOk();
    aceptarCotizacionHttp($codigo, $token)->assertStatus(409);
    [$codigoR, $tokenR] = emitirParaAcceso(['servicio' => 'tienda_online', 'opciones' => [], 'revision' => ['courier']]);
    aceptarCotizacionHttp($codigoR, $tokenR)->assertStatus(409);
    expect(SitiosCotizacionEvento::where('type', 'aceptada')->count())->toBe(1);
});

it('muestra el motivo de una cotización en revisión', function (): void {
    [$codigo, $token] = emitirParaAcceso(['servicio' => 'tienda_online', 'opciones' => [], 'revision' => ['courier']]);
    verCotizacionHttp($codigo, $token)->assertOk()->assertJsonPath('data.estado', 'revision')
        ->assertJsonPath('data.motivo_revision', 'courier')->assertJsonPath('data.total', null);
});

it('la demo no se acepta ni registra renuncia al retracto', function (): void {
    [$codigo, $token] = emitirParaAcceso(['servicio' => 'demo', 'opciones' => [], 'acepta_portafolio' => false, 'plantilla' => 'cafeteria']);
    aceptarCotizacionHttp($codigo, $token)->assertStatus(409)
        ->assertExactJson(['message' => 'La cotización no se puede aceptar en su estado actual.']);
    $c = SitiosCotizacion::where('code', $codigo)->firstOrFail();
    expect($c->status)->toBe('emitida')->and($c->retracto_excluido_at)->toBeNull();
});

it('una cotización vencida se ve vencida y no se acepta', function (): void {
    [$codigo, $token] = emitirParaAcceso();
    $this->travel(16)->days();
    verCotizacionHttp($codigo, $token)->assertOk()->assertJsonPath('data.estado', 'vencida');
    aceptarCotizacionHttp($codigo, $token)->assertStatus(409)->assertExactJson(['message' => 'La cotización venció.']);
});

it('sin claves de privacidad no acepta y responde 503', function (): void {
    [$codigo, $token] = emitirParaAcceso();
    config(['sitios.privacidad.ip_hash_key' => '']);
    aceptarCotizacionHttp($codigo, $token)->assertStatus(503)->assertExactJson(['message' => 'El cotizador no está disponible.']);
    expect(SitiosCotizacion::firstOrFail()->status)->toBe('emitida');
});

it('contesta la preflight de la cabecera del token', function (): void {
    $this->call('OPTIONS', '/api/sitios/cotizaciones/NS-2612-AAAAAA', [], [], [], [
        'HTTP_ORIGIN' => 'https://sitios.next-ia.cl',
        'HTTP_ACCESS_CONTROL_REQUEST_METHOD' => 'GET',
        'HTTP_ACCESS_CONTROL_REQUEST_HEADERS' => 'x-cotizacion-token',
    ])->assertSuccessful()->assertHeader('Access-Control-Allow-Origin');
});
```

**Verificación:** rojo y verde de `tests/Feature/Sitios/AccesoACotizacionTest.php` con
`bash $S/verificar.sh sitios-cotizador 4 [--rojo] '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/AccesoACotizacionTest.php"'`
→ verde `11 passed`. Si la preflight falla con la configuración CORS por omisión, se aplica lo que dejó resuelto
`sitios-contacto-seguro` (su test de preflight es el mismo); si ese plan publicó `config/cors.php`, no se toca.

PHPStan de la tarea (nivel 8, antes del commit):
`bash $S/verificar.sh sitios-cotizador 4 '~/bin/carga-segura stan -- composer --working-dir=filament-admin stan'` → sin errores.

**Commit:** `git add` acotado de los nuevos y
`git commit --only -m "feat(sitios): ver y aceptar cotizaciones con token y constancia" -- filament-admin/app/Sitios/Cotizador/Snapshot.php filament-admin/app/Sitios/Contacto/Huellas.php filament-admin/app/Http/Requests/Sitios/AceptarCotizacionRequest.php filament-admin/app/Http/Controllers/Api/Sitios/CotizacionController.php docs/CONTRATO-SITIOS.md filament-admin/tests/Feature/Sitios/AccesoACotizacionTest.php`.

## Tarea 5: purga de datos personales de las cotizaciones no aceptadas (Ley 21.719, minimización)

**Archivos:**

- `filament-admin/app/Console/Commands/Sitios/PurgarCotizaciones.php`: firma `sitios:purgar-cotizaciones`. Solo
  cotizaciones con `status IN ('emitida', 'revision', 'anulada')` y `->whereDate('purge_after', '<', today()->toDateString())` (no `where`: con la fecha guardada como texto en SQLite y MariaDB se compararía contra `Y-m-d 00:00:00`; mismo criterio que `PurgarLeads`) (spec §7: «no
  aceptadas»; `vencida` es un estado calculado de una `emitida`): pone en `null` `contact_name`, `contact_email`,
  `contact_phone`, `business_name`, `email_index` y `purge_after`, y crea el evento `datos_purgados` con
  `data = []`. Imprime `Cotizaciones purgadas: N`. No borra filas (los montos y la constancia quedan).
- `filament-admin/routes/console.php`: agregar al final `Schedule::command('sitios:purgar-cotizaciones')->dailyAt('03:40');`
  (el `use Illuminate\Support\Facades\Schedule;` ya lo agrega `sitios-contacto-seguro`; si no está, agregarlo).

**Test (primero):** `filament-admin/tests/Feature/Sitios/PurgaCotizacionesTest.php`

```php
<?php

namespace Tests\Feature\Sitios\PurgaCotizacionesTest;

use App\Models\SitiosCotizacion;
use App\Models\SitiosCotizacionEvento;

function cotizacionParaPurga(string $codigo, string $estado, string $purgar): SitiosCotizacion
{
    return SitiosCotizacion::create([
        'uuid' => (string) str()->uuid(), 'code' => $codigo, 'token_hash' => hash('sha256', $codigo),
        'service_code' => 'landing', 'catalog_version' => '2026-12-10.1', 'options' => [], 'lines' => [],
        'payment_mode' => 'total', 'status' => $estado, 'valid_until' => '2026-12-25', 'plazo_min' => 3, 'plazo_max' => 5,
        'contact_name' => 'Ana Demo', 'contact_email' => 'ana.demo@example.test', 'email_index' => str_repeat('c', 64),
        'contact_phone' => '+56 9 0000 0000', 'business_name' => 'Café Demo',
        'privacy_version' => 'sitios-v1', 'terms_version' => 'sitios-v1', 'portfolio_consent' => true,
        'ip_hash' => str_repeat('b', 64), 'purge_after' => $purgar,
    ]);
}

it('borra los datos personales de las no aceptadas vencidas y conserva el resto', function (): void {
    $ayer = now()->subDay()->toDateString();
    $vencida = cotizacionParaPurga('NS-2612-AAAAAA', 'emitida', $ayer);
    $revision = cotizacionParaPurga('NS-2612-DDDDDD', 'revision', $ayer);
    $anulada = cotizacionParaPurga('NS-2612-FFFFFF', 'anulada', $ayer);
    $aceptada = cotizacionParaPurga('NS-2612-EEEEEE', 'aceptada', $ayer);
    $pagada = cotizacionParaPurga('NS-2612-BBBBBB', 'pagada', $ayer);
    $vigente = cotizacionParaPurga('NS-2612-CCCCCC', 'emitida', now()->addDay()->toDateString());
    $hoy = cotizacionParaPurga('NS-2612-GGGGGG', 'emitida', today()->toDateString());
    $this->artisan('sitios:purgar-cotizaciones')->expectsOutput('Cotizaciones purgadas: 3')->assertSuccessful();
    expect($vencida->fresh()?->contact_email)->toBeNull()
        ->and($vencida->fresh()?->contact_name)->toBeNull()
        ->and($vencida->fresh()?->email_index)->toBeNull()
        ->and($vencida->fresh()?->contact_phone)->toBeNull()
        ->and($vencida->fresh()?->business_name)->toBeNull()
        ->and($anulada->fresh()?->contact_email)->toBeNull()
        ->and($vencida->fresh()?->code)->toBe('NS-2612-AAAAAA')
        ->and($revision->fresh()?->contact_email)->toBeNull()
        ->and($aceptada->fresh()?->contact_email)->toBe('ana.demo@example.test')
        ->and($pagada->fresh()?->contact_email)->toBe('ana.demo@example.test')
        ->and($vigente->fresh()?->contact_email)->toBe('ana.demo@example.test')
        ->and($hoy->fresh()?->contact_email)->toBe('ana.demo@example.test')
        ->and(SitiosCotizacionEvento::where('type', 'datos_purgados')->count())->toBe(3);
});

it('está programada a diario', function (): void {
    $this->artisan('schedule:list')->expectsOutputToContain('sitios:purgar-cotizaciones')->assertSuccessful();
});
```

**Verificación:** rojo y verde con `bash $S/verificar.sh sitios-cotizador 5 [--rojo] '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/PurgaCotizacionesTest.php"'`
→ verde `2 passed`.

PHPStan de la tarea (nivel 8, antes del commit):
`bash $S/verificar.sh sitios-cotizador 5 '~/bin/carga-segura stan -- composer --working-dir=filament-admin stan'` → sin errores.

**Commit:** `git add` acotado y
`git commit --only -m "feat(sitios): purga a 90 días de cotizaciones no aceptadas" -- filament-admin/app/Console/Commands/Sitios/PurgarCotizaciones.php filament-admin/routes/console.php filament-admin/tests/Feature/Sitios/PurgaCotizacionesTest.php`.

## Tarea 6: islas `/cotizar/` y `/cotizacion/` en `astro-sitios`

**Archivos:**

- `astro-sitios/src/lib/cotizacion.ts` (nuevo, funciones puras: no lee `import.meta.env`), firmas exactas:

```ts
import type { Servicio } from "./catalogo";
export type Linea = { concepto: string; cantidad: number; unitario: number; subtotal: number };
export type EstadoCotizacion = "emitida" | "revision" | "aceptada" | "pago_pendiente" | "anticipo_pagado" | "pagada" | "vencida" | "anulada";
export type Cotizacion = { codigo: string; estado: EstadoCotizacion; servicio: { code: string; nombre: string };
  lineas: Linea[]; neto: number | null; iva: number | null; total: number | null; cobro_ahora: number | null;
  modo_pago: "total" | "mitad" | "sin_pago"; plazo: { min: number; max: number }; valida_hasta: string;
  motivo_revision: string | null; terminos_version: string; aceptada_en: string | null };
export type OpcionCotizable =
  | { code: string; etiqueta: string; tipo: "cantidad"; min: number; max: number }
  | { code: string; etiqueta: string; tipo: "si_no" }
  | { code: string; etiqueta: string; tipo: "lista"; valores: Record<string, string>; multiple: boolean; max?: number };
export type Resultado<T> = { ok: true; datos: T }
  | { ok: false; tipo: "validacion"; errores: Record<string, string[]> }
  | { ok: false; tipo: "conflicto"; mensaje: string }
  | { ok: false; tipo: "no_encontrada" | "limite" | "origen" | "servicio" | "red" };
export const TEXTO_RETRACTO = "[PENDIENTE CÉSAR: texto de exclusión del derecho a retracto revisado por abogado]";
export const TEXTO_SIN_PORTAFOLIO = "Si no la marcas, tu cotización queda para revisión manual (sin precio de lanzamiento).";
export function leerFragmento(hash: string): { codigo: string; token: string } | null; // ^#(NS-\d{4}-[0-9A-HJKMNP-TV-Z]{6})\.([0-9a-f]{64})$
export function urlDeCotizacionValida(url: string): boolean; // empieza con "/cotizacion/#" y leerFragmento(url.slice(12)) !== null
export function servicioInicial(search: string): string | null; // ?servicio=<slug> → code con servicioPorSlug; si no existe, null
export function opcionesDe(s: Servicio): OpcionCotizable[];      // valida la forma de cada opción; descarta lo que no calza
export function banderasDe(s: Servicio): string[];               // revision_si sin las expresiones con ">" ni "tld_sin_costo_configurado"
export function estadoTexto(c: Cotizacion): string;
export function armarPedido(opciones: OpcionCotizable[], valores: Record<string, string | boolean | string[]>):
  Record<string, number | boolean | string | string[]>; // cantidad → Number.parseInt (NaN o vacío: se omite), si_no → boolean (ausente = false), lista simple → string, lista múltiple → string[]; claves ajenas a `opciones` se descartan
export function filasDePie(c: Cotizacion): { etiqueta: string; monto: number }[]; // Neto, IVA (19 %), Total y, en "mitad", «A pagar ahora (anticipo 50 %)» y «Saldo a la entrega»; [] si total es null
export function primerErrorCotizador(errores: Record<string, string[]>, opciones: OpcionCotizable[]): string | null;
  // orden fijo: servicio, opciones.<code en el orden de `opciones`>, revision, plantilla, nombre, email, telefono,
  // negocio, acepta_privacidad, acepta_portafolio, cf-turnstile-response; null si ninguna clave de errores está ahí
export function plazoCotizacion(c: Cotizacion): string; // «{min} días hábiles» si min === max; si no «{min} a {max} días hábiles»
export function alcanceDe(code: string): { incluye: string[]; noIncluye: string[] } | null; // desde servicios() de catalogo.ts (incluye / no_incluye); null si el code no existe
export function etiquetaBandera(code: string): string; // code con "_" → " " + " [PENDIENTE CÉSAR: texto de la casilla]"
export async function interpretarRespuesta<T>(r: Response): Promise<Resultado<T>>;
export async function crearCotizacion(datos: Record<string, unknown>, base: string, f?: typeof fetch): Promise<Resultado<{ codigo: string; estado: string; motivo: string | null; url: string }>>;
export async function obtenerCotizacion(codigo: string, token: string, base: string, f?: typeof fetch): Promise<Resultado<Cotizacion>>;
export async function aceptarCotizacion(codigo: string, token: string, datos: Record<string, unknown>, base: string, f?: typeof fetch): Promise<Resultado<Cotizacion>>;
```

  `opcionesDe` y `banderasDe` leen `opciones` y `revision_si` con guardas de tipo sobre `unknown` (sin tocar
  `catalogo.ts`). `interpretarRespuesta`: 200/201 → `ok` con `data`; 422 → `validacion` (`errors`, objeto vacío si
  no viene); 409 → `conflicto` (`message`); 404 → `no_encontrada`; 429 → `limite`; 403 → `origen`; cualquier otro
  código (incluidos 202 de la trampa y 503) → `servicio`. Las tres llamadas usan `credentials: "omit"`,
  `Accept: application/json` y, si llevan cuerpo, `Content-Type: application/json` con `JSON.stringify(datos)`;
  una excepción de red → `red`. El token va **solo** en la cabecera `X-Cotizacion-Token`, nunca en la URL; el
  código pasa por `encodeURIComponent`. `estadoTexto`: `emitida` → `Emitida · válida hasta el DD-MM-AAAA` (de
  `valida_hasta.split("-")` → `${d}-${m}-${a}`, **sin `Date`**: un `new Date("2026-12-25")` es UTC y en Chile
  mostraría el día anterior), `revision` → `En revisión`, `aceptada` → `Aceptada`, `pago_pendiente` → `Pago pendiente`,
  `anticipo_pagado` → `Anticipo pagado`, `pagada` → `Pagada`, `vencida` → `Vencida`, `anulada` → `Anulada`.
- `astro-sitios/src/components/WidgetTurnstile.tsx` (nuevo; `sitios-contacto-seguro` no deja uno reutilizable):
  props `{ siteKey: string; accion: string; alResolver: (token: string) => void; reinicio: number }`; contenedor
  `<div>` propio; en `useEffect` inserta una sola vez
  `https://challenges.cloudflare.com/turnstile/v0/api.js?render=explicit` (`<script async defer>`) y llama
  `window.turnstile?.render(el, { sitekey: siteKey, action: accion, callback: alResolver, "expired-callback": () => { alResolver(""); window.turnstile?.reset(widgetId); } })`,
  guardando el `widgetId`; cuando `reinicio` cambia, `window.turnstile?.reset(widgetId)` (el token es de un solo
  uso). Los tipos de `window.turnstile` son los de `astro-sitios/src/lib/turnstile.d.ts` (de
  `sitios-contacto-seguro`); **no** se declara otro `interface Window` (dos declaraciones distintas de la misma
  propiedad no compilan).
- `astro-sitios/src/components/Cotizador.tsx` (isla): `const apiUrl = import.meta.env.PUBLIC_SITIOS_API_URL ?? ""`,
  `const siteKey = import.meta.env.PUBLIC_SITIOS_TURNSTILE_SITE_KEY ?? ""`; si
  `!formularioDisponible(siteKey, apiUrl)` dibuja solo `<p>{MENSAJES.noDisponible}</p>` (los canales los pone la
  página). Si no, **un solo formulario** con tres `<fieldset>` y su `<legend>` (no es un asistente por pasos: así
  el HTML pre-renderizado trae todos los campos): «¿Qué necesitas?» (`ui/select` con todos los servicios,
  incluida la demo; estado inicial `servicio = "landing"` (el primero del catálogo, que es lo que pre-renderiza el build); en `useEffect`, `servicioInicial(location.search)` lo reemplaza solo si no es `null`), «Ajusta el alcance» (cada
  `OpcionCotizable`: `cantidad` con `ui/input type=number` (`min`/`max` del catálogo), `si_no` con casilla nativa,
  lista simple con `ui/select` **preseleccionada en su primer valor** (es obligatoria), lista `multiple` como
  `<fieldset>` con su `<legend>` y una casilla nativa por valor (nunca `ui/select`); las `banderasDe` como casillas
  nativas con `etiquetaBandera(code)`; en la demo, el campo oculto `plantilla` con `?plantilla=` si viene, y su
  nombre visible en `<p id="campo-plantilla" tabIndex={-1}>` «Plantilla: <id>»; si el servicio es `demo` y no
  viene `?plantilla=`, ese `<p>` dice «Elige una plantilla para tu demo» con un enlace a la galería de
  `sitios-plantillas` (`/plantillas/`) y el botón de envío queda deshabilitado). Destinos de foco y error que no
  son un control simple: el `<fieldset>` de las banderas lleva `id="campo-revision" tabIndex={-1}`; el
  `<fieldset>` de cada lista `multiple` lleva `id="campo-opciones.<code>" tabIndex={-1}`; `campo-plantilla` es el
  `<p>` de arriba; cada uno tiene su `<p id={idError(clave)}>` y `aria-describedby` apuntando a él). El cuerpo del POST sale de `armarPedido(opcionesDe(s), valores)`: el motor
  exige enteros y booleanos, nunca texto. «¿A quién le mandamos la cotización?»
  (`ui/label` + `ui/input`: «Nombre», «Correo», «Teléfono (opcional, para WhatsApp)», «Nombre de tu negocio
  (opcional)»; casillas nativas `acepta_privacidad` «Acepto la política de privacidad (versión sitios-v1)» con
  enlace a `/legal/privacidad/`, obligatoria, y `acepta_portafolio` con `TEXTO_PORTAFOLIO` de
  `formularioContacto.ts`, **desmarcada** por omisión, y a su lado `TEXTO_SIN_PORTAFOLIO`); trampa `sitio_web`
  igual que `FormularioContacto.tsx`, escrita textualmente en JSX (atributos en este orden, del que depende el test
  de `dist/`): `<div aria-hidden="true" style={{ position: "absolute", left: "-10000px" }}><input name="sitio_web" tabIndex={-1} autoComplete="off" /></div>`;
  las casillas de consentimiento con `name` explícito: `<input type="checkbox" name="acepta_privacidad" id="campo-acepta_privacidad" …>`
  y `<input type="checkbox" name="acepta_portafolio" id="campo-acepta_portafolio" …>`; `WidgetTurnstile accion="cotizar"`; botón «Ver mi
  cotización» (`ui/button`). **No calcula precios**: el total sale solo del servidor. Resultado: `ok` →
  `urlDeCotizacionValida(url) ? location.assign(url) : <error servicio>`; `conflicto` → el `mensaje` y, si es
  «Precios en revisión.», el texto «Los precios están en revisión. Escríbenos por WhatsApp o Telegram y te
  cotizamos a mano.»; `validacion` → errores en texto junto al campo con `atributosError`, `idError` y foco a
  foco al control `campo-<clave>` de `primerErrorCotizador(errores, opcionesDe(s))`; si hay errores con claves
  fuera de esa lista (por ejemplo `opciones` en la demo), `MENSAJES.validacionGeneral` en un `<p role="alert">`.
  El cuerpo exacto del POST:
  `{ servicio, opciones: armarPedido(opcionesDe(s), valores), revision: banderasMarcadas, plantilla: servicio === "demo" ? (plantilla || null) : null, nombre, email, telefono: telefono || null, negocio: negocio || null, acepta_privacidad, acepta_portafolio, sitio_web, "cf-turnstile-response": token }`
  (`banderasMarcadas` = códigos de las casillas de revisión marcadas, en el orden de `banderasDe`; la demo manda
  `opciones: {}` y `revision: []`);
  `limite` → `MENSAJES.limite`; `origen`/`servicio`/`red` → su `MENSAJES`. Tras todo resultado que no sea `ok`,
  incrementa `reinicio`. Estado de envío en `<p role="status">`.
  Mismo patrón que `FormularioContacto.tsx`: `<form method="post" noValidate onSubmit={…}>` (con
  `preventDefault`) y el `<button type="submit">` renderizado con `disabled` hasta que
  `useEffect(() => setHidratado(true), [])` corre (antes de hidratar, un envío nunca pone datos personales en la
  URL). Cada control lleva `id={`campo-${clave}`}` y su `<Label htmlFor>` (`campo-servicio` en el
  `SelectTrigger`, `campo-opciones.<code>` en cada opción, `campo-nombre`, `campo-email`, `campo-telefono`,
  `campo-negocio`, `campo-acepta_privacidad`, `campo-acepta_portafolio`), y Turnstile vive en
  `<div id="campo-cf-turnstile-response" tabIndex={-1}>`.
- `astro-sitios/src/components/VerCotizacion.tsx` (isla; su título «Cotización <código>» es `<h2>`: el `<h1>`
  estático lo pone la página): mismo `apiUrl`/`siteKey`/`formularioDisponible`. Estado
  inicial «Cargando tu cotización…» (es lo que pre-renderiza el build). En `useEffect`: `leerFragmento(location.hash)`;
  sin fragmento válido muestra «No encontramos esta cotización. Revisa el enlace del correo.»; si no,
  `obtenerCotizacion` y muestra: `<h2>` «Cotización <código>»; el estado con `estadoTexto` en una fila de estado
  (franja de 3 px **y** texto); la tabla Concepto · Cantidad · Precio · Subtotal con las filas de
  `filasDePie(c)` al pie (cifras en `--hf-font-mono`, `tabular-nums`, `clp()`), así en el MVP se ve «A pagar ahora
  (anticipo 50 %)» antes de aceptar; en servicios que no son la demo y **antes** de las casillas de aceptación,
  «Plazo: `plazoCotizacion(c)`» y las listas «Incluye» / «No incluye» de `alcanceDe(c.servicio.code)` (si es `null`,
  no se muestran); «Condiciones» («El plazo corre desde el pago
  confirmado y la entrega de tu material.», «Validez: 15 días.», `TEXTO_RETRACTO`, «Los precios incluyen IVA.»);
  si `modo_pago === "sin_pago"` (demo): sin tabla, sin condiciones de pago ni aceptación, solo «Demo sin costo.
  Plazo: {plazo.min} días hábiles. Te escribimos al correo cuando esté lista.»;
  si `estado === "emitida"` y no es demo, las casillas nativas «Leí y acepto los términos y condiciones ({c.terminos_version}, interpolado) y el
  alcance de esta cotización» (enlace a `/legal/terminos/`) y «Acepto la renuncia al derecho a retracto descrita
  arriba», y el botón «Aceptar cotización»; `WidgetTurnstile accion="aceptar"` se monta **solo cuando las dos
  casillas están marcadas** (el script de Cloudflare no se carga en la página que trae el token en el fragmento
  mientras el visitante solo mira); al aceptar, «Aceptada el
  DD-MM-AAAA a las HH:MM. Guardamos la fecha y la versión de los términos.» en `role="status"`. En `revision`:
  «Tu solicitud quedó para revisión: <motivo con `_` cambiados por espacios>. Te escribimos dentro de 1 día hábil
  con una cotización hecha a mano.» En `vencida`: «Esta cotización venció el <fecha>. Pide una nueva: el precio
  puede haber cambiado.»; si además `modo_pago === "sin_pago"` (demo vencida): «Este enlace de demo venció el
  <fecha>. Pide una nueva demo.» Todo texto del servidor va como texto de React (nada de `dangerouslySetInnerHTML`).
- `astro-sitios/src/pages/cotizar.astro`: `Base` con `indexable={false}`, título «Arma tu cotización · Next-IA
  Sitios», h1 «Arma tu cotización» y la bajada de la spec §13; `<Cotizador client:load />`; `<CanalesDirectos />`;
  dentro de `<noscript>`, la tabla de servicios (nombre, `precioTexto`, `marcaPrecio(s, aprobado)` si no es null,
  `plazoTexto`) con `const aprobado = precioAprobado(aprobadoEnCatalogo(), import.meta.env.PUBLIC_PRECIOS_APROBADOS)`.
- `astro-sitios/src/pages/[servicio].astro` (de `sitios-catalogo-y-paginas`): el enlace de la sección `cta` de
  `demo` pasa de `/#contacto` a `/cotizar/?servicio=demo` (como el resto de los servicios). Nada más cambia.
- `astro-sitios/tests/paginas.dist.ts` (de `sitios-catalogo-y-paginas`): en el caso «la demo dice que no tiene
  opciones…», `expect(demo).not.toContain('href="/cotizar/?servicio=demo"')` pasa a
  `expect(demo.slice(demo.indexOf('id="cta"'))).toContain('href="/cotizar/?servicio=demo"')` y
  `expect(demo.slice(demo.indexOf('id="cta"'))).toContain('href="/#contacto"')` pasa a
  `expect(demo.slice(demo.indexOf('id="cta"'))).not.toContain('href="/#contacto"')`; el nombre del caso cambia
  «no manda al cotizador» por «manda al cotizador». Ninguna otra aserción cambia.
- `astro-sitios/src/pages/plantillas/ficha/[id].astro` (de `sitios-plantillas`): la acción «Pedir demo con esta
  plantilla» pasa de `/demo/?plantilla=<id>` a `/cotizar/?servicio=demo&plantilla=<id>` (la isla lee los dos
  parámetros). «Cotizar» y todo lo demás no cambian.
- `astro-sitios/tests/galeria.test.ts` (de `sitios-plantillas`): solo la aserción
  ``expect(m, p.id).toContain(`href="/demo/?plantilla=${p.id}"`)`` pasa a
  ``expect(m, p.id).toMatch(new RegExp(`href="/cotizar/\\?servicio=demo&(?:amp;)?plantilla=${p.id}"`))`` (Astro
  puede escribir el `&` del atributo como `&amp;`; el navegador lo lee igual).
- `astro-sitios/src/lib/asistente.ts` (de `sitios-contacto-seguro`): `enlaceCotizar("demo")` pasa de
  `"/#contacto"` a `"/cotizar/?servicio=demo"`; nada más cambia. En `astro-sitios/tests/libContacto.test.ts`,
  solo la línea `expect(enlaceCotizar("demo")).toBe("/#contacto")` pasa a
  `expect(enlaceCotizar("demo")).toBe("/cotizar/?servicio=demo")` y el caso se llama «arma el enlace de cotizar y
  manda la demo al cotizador».
- `docs/CONTRATO-SITIOS.md`: sección «Prerrequisitos de despliegue»: «No publicar `/cotizar/` hasta tener el
  recurso Filament de cotizaciones (slug futuro): sin él no hay forma operativa de leer el contacto de una
  revisión o una demo.» `docs/ESTADO.md`: una viñeta «`astro-sitios`/`filament-admin`: cotizador listo
  (motor, token, aceptación, demo); **no publicar** `/cotizar/` hasta el recurso Filament de cotizaciones.»
  Ambos archivos agregan además: «No publicar `/cotizar/` ni `/cotizacion/` mientras `TEXTO_RETRACTO`,
  `/legal/terminos/` o `/legal/privacidad/` contengan `[PENDIENTE CÉSAR`» (ronda 6, obj. 5).
- `astro-sitios/src/pages/cotizacion.astro`: `Base` con `indexable={false}`; `<h1>Tu cotización</h1>` estático
  fuera de la isla (el test de `paginas.dist.ts` exige un solo `h1` por página); `<VerCotizacion client:load />`;
  `<noscript>` «Para ver tu cotización necesitas JavaScript. Escríbenos con tu código y te la mandamos.» y
  `<CanalesDirectos />`.

**Test (primero):** `astro-sitios/tests/cotizacion.test.ts` (unitario, corre con `npm test`)

```ts
import { describe, expect, it, vi } from "vitest";
import { readFileSync } from "node:fs";
import { join } from "node:path";
import { servicioPorSlug } from "../src/lib/catalogo";
import {
  aceptarCotizacion, alcanceDe, armarPedido, banderasDe, crearCotizacion, estadoTexto, etiquetaBandera, filasDePie, leerFragmento,
  obtenerCotizacion, opcionesDe, plazoCotizacion, primerErrorCotizador, servicioInicial, TEXTO_RETRACTO, urlDeCotizacionValida, type Cotizacion,
} from "../src/lib/cotizacion";

const raiz = new URL("..", import.meta.url).pathname;
const TOKEN = "a".repeat(64);
const respuesta = (status: number, cuerpo: unknown = {}) =>
  vi.fn(async () => new Response(JSON.stringify(cuerpo), { status, headers: { "Content-Type": "application/json" } }));
const comoFetch = (f: unknown) => f as typeof fetch;
function llamada(f: ReturnType<typeof vi.fn>): [string, RequestInit] {
  const c = f.mock.calls[0] as unknown as [string, RequestInit] | undefined;
  if (!c) throw new Error("no hubo llamada");
  return c;
}
const base: Cotizacion = {
  codigo: "NS-2612-7KQ4PZ", estado: "emitida", servicio: { code: "landing", nombre: "Landing" }, lineas: [],
  neto: 109210, iva: 20750, total: 129960, cobro_ahora: 129960, modo_pago: "total", plazo: { min: 3, max: 5 },
  valida_hasta: "2026-12-25", motivo_revision: null, terminos_version: "sitios-v1", aceptada_en: null,
};

describe("fragmento y URL de la cotización", () => {
  it("lee código y token solo con el formato exacto", () => {
    expect(leerFragmento(`#NS-2612-7KQ4PZ.${TOKEN}`)).toEqual({ codigo: "NS-2612-7KQ4PZ", token: TOKEN });
    expect(leerFragmento(`#NS-2612-7KQ4PI.${TOKEN}`)).toBeNull();
    expect(leerFragmento(`#NS-2612-7KQ4PZ.${TOKEN.toUpperCase()}`)).toBeNull();
    expect(leerFragmento("#NS-2612-7KQ4PZ")).toBeNull();
    expect(leerFragmento("")).toBeNull();
  });
  it("solo navega a una URL de cotización bien formada", () => {
    expect(urlDeCotizacionValida(`/cotizacion/#NS-2612-7KQ4PZ.${TOKEN}`)).toBe(true);
    expect(urlDeCotizacionValida(`https://evil.test/cotizacion/#NS-2612-7KQ4PZ.${TOKEN}`)).toBe(false);
    expect(urlDeCotizacionValida(`//evil.test/#NS-2612-7KQ4PZ.${TOKEN}`)).toBe(false);
    expect(urlDeCotizacionValida("/cotizacion/#x")).toBe(false);
  });
  it("traduce el slug de ?servicio= al código del catálogo", () => {
    expect(servicioInicial("?servicio=tienda-online")).toBe("tienda_online");
    expect(servicioInicial("?servicio=demo&plantilla=x")).toBe("demo");
    expect(servicioInicial("?servicio=hackeo")).toBeNull();
    expect(servicioInicial("")).toBeNull();
  });
});

describe("cliente de la API de cotizaciones", () => {
  it("crea con POST JSON, sin credenciales, y entiende 201", async () => {
    const f = respuesta(201, { data: { codigo: "NS-2612-7KQ4PZ", estado: "emitida", motivo: null, url: `/cotizacion/#NS-2612-7KQ4PZ.${TOKEN}` } });
    const r = await crearCotizacion({ servicio: "landing" }, "https://api.test", comoFetch(f));
    expect(r.ok && r.datos.codigo).toBe("NS-2612-7KQ4PZ");
    const [url, init] = llamada(f);
    expect(url).toBe("https://api.test/api/sitios/cotizaciones");
    expect(init.method).toBe("POST");
    expect(init.credentials).toBe("omit");
    expect((init.headers as Record<string, string>)["Content-Type"]).toBe("application/json");
    expect((init.headers as Record<string, string>)["Accept"]).toBe("application/json");
    expect(JSON.parse(init.body as string)).toEqual({ servicio: "landing" });
  });
  it("traduce cada error", async () => {
    expect(await crearCotizacion({}, "https://api.test", comoFetch(respuesta(409, { message: "Precios en revisión." }))))
      .toEqual({ ok: false, tipo: "conflicto", mensaje: "Precios en revisión." });
    expect(await crearCotizacion({}, "https://api.test", comoFetch(respuesta(422, { errors: { "opciones.x": ["mal"] } }))))
      .toEqual({ ok: false, tipo: "validacion", errores: { "opciones.x": ["mal"] } });
    expect(await crearCotizacion({}, "https://api.test", comoFetch(respuesta(429)))).toEqual({ ok: false, tipo: "limite" });
    expect(await crearCotizacion({}, "https://api.test", comoFetch(respuesta(403)))).toEqual({ ok: false, tipo: "origen" });
    expect(await crearCotizacion({}, "https://api.test", comoFetch(respuesta(202, { data: { recibido: true } })))).toEqual({ ok: false, tipo: "servicio" });
    const caida = vi.fn(async () => { throw new TypeError("red"); });
    expect(await crearCotizacion({}, "https://api.test", comoFetch(caida))).toEqual({ ok: false, tipo: "red" });
  });
  it("manda el token solo en la cabecera al leer", async () => {
    const f = respuesta(200, { data: base });
    expect(await obtenerCotizacion("NS-2612-7KQ4PZ", TOKEN, "https://api.test", comoFetch(f))).toEqual({ ok: true, datos: base });
    const [url, init] = llamada(f);
    expect(url).toBe("https://api.test/api/sitios/cotizaciones/NS-2612-7KQ4PZ");
    expect(url).not.toContain(TOKEN);
    expect(init.credentials).toBe("omit");
    expect((init.headers as Record<string, string>)["X-Cotizacion-Token"]).toBe(TOKEN);
    expect(await obtenerCotizacion("NS-2612-7KQ4PZ", TOKEN, "https://api.test", comoFetch(respuesta(404)))).toEqual({ ok: false, tipo: "no_encontrada" });
  });
  it("acepta con POST a /aceptar y el token en la cabecera", async () => {
    const f = respuesta(200, { data: { ...base, estado: "aceptada" } });
    await aceptarCotizacion("NS-2612-7KQ4PZ", TOKEN, { acepta_terminos: true }, "https://api.test", comoFetch(f));
    const [url, init] = llamada(f);
    expect(url).toBe("https://api.test/api/sitios/cotizaciones/NS-2612-7KQ4PZ/aceptar");
    expect(url).not.toContain(TOKEN);
    expect(init.method).toBe("POST");
    expect((init.headers as Record<string, string>)["X-Cotizacion-Token"]).toBe(TOKEN);
    expect(JSON.parse(init.body as string)).toEqual({ acepta_terminos: true });
  });
});

describe("textos y opciones", () => {
  it("dice el estado con texto, no solo con color", () => {
    expect(estadoTexto(base)).toBe("Emitida · válida hasta el 25-12-2026");
    expect(estadoTexto({ ...base, valida_hasta: "2027-01-01" })).toBe("Emitida · válida hasta el 01-01-2027");
    expect(estadoTexto({ ...base, estado: "revision" })).toBe("En revisión");
    expect(estadoTexto({ ...base, estado: "vencida" })).toBe("Vencida");
  });
  it("lee las opciones y banderas del catálogo", () => {
    const landing = servicioPorSlug("landing");
    const tienda = servicioPorSlug("tienda-online");
    if (!landing || !tienda) throw new Error("faltan servicios en el catálogo");
    expect(opcionesDe(landing).map((o) => `${o.code}:${o.tipo}`)).toEqual(["seccion_extra:cantidad", "redaccion:si_no", "idioma_extra:si_no"]);
    expect(banderasDe(tienda)).toEqual(["courier", "boleta_sii", "plataforma_shopify", "plataforma_bagisto"]);
    expect(banderasDe(servicioPorSlug("dominio") ?? tienda)).toEqual(["dominio_premium"]);
  });
  it("arma el pedido con enteros, booleanos y listas", () => {
    const landing = servicioPorSlug("landing");
    const pagos = servicioPorSlug("pagos-online");
    if (!landing || !pagos) throw new Error("faltan servicios en el catálogo");
    expect(armarPedido(opcionesDe(landing), { seccion_extra: "2", redaccion: true, hackeo: "x" }))
      .toEqual({ seccion_extra: 2, redaccion: true, idioma_extra: false });
    expect(armarPedido(opcionesDe(pagos), { pasarela: ["flow", "webpay"] })).toEqual({ pasarela: ["flow", "webpay"] });
  });
  it("muestra el anticipo y el saldo en modo mitad", () => {
    expect(filasDePie(base)).toEqual([
      { etiqueta: "Neto", monto: 109210 }, { etiqueta: "IVA (19 %)", monto: 20750 }, { etiqueta: "Total", monto: 129960 },
    ]);
    expect(filasDePie({ ...base, modo_pago: "mitad", total: 490000, neto: 411765, iva: 78235, cobro_ahora: 245000 }).slice(3)).toEqual([
      { etiqueta: "A pagar ahora (anticipo 50 %)", monto: 245000 }, { etiqueta: "Saldo a la entrega", monto: 245000 },
    ]);
    expect(filasDePie({ ...base, total: null, neto: null, iva: null, cobro_ahora: null })).toEqual([]);
  });
  it("lleva el foco al primer error en el orden del formulario", () => {
    const landing = servicioPorSlug("landing");
    if (!landing) throw new Error("falta landing");
    expect(primerErrorCotizador({ email: ["x"], "opciones.seccion_extra": ["y"] }, opcionesDe(landing))).toBe("opciones.seccion_extra");
    expect(primerErrorCotizador({ opciones: ["z"] }, opcionesDe(landing))).toBeNull();
  });
  it("no inventa el texto de las casillas de revisión", () => {
    expect(etiquetaBandera("boleta_sii")).toBe("boleta sii [PENDIENTE CÉSAR: texto de la casilla]");
  });
  it("muestra el plazo de la cotización", () => {
    const c = { plazo: { min: 3, max: 5 } } as Cotizacion;
    expect(plazoCotizacion(c)).toBe("3 a 5 días hábiles");
    expect(plazoCotizacion({ plazo: { min: 2, max: 2 } } as Cotizacion)).toBe("2 días hábiles");
  });
  it("muestra lo que incluye y no incluye el servicio", () => {
    expect(alcanceDe("landing")?.incluye.length).toBe(7);
    expect(alcanceDe("landing")?.noIncluye.length).toBe(4);
    expect(alcanceDe("hackeo")).toBeNull();
  });
  it("no redacta texto legal", () => {
    expect(TEXTO_RETRACTO).toContain("[PENDIENTE CÉSAR");
    expect(readFileSync(join(raiz, "src/components/VerCotizacion.tsx"), "utf8")).toContain("TEXTO_RETRACTO");
  });
});
```

**Test (primero):** `astro-sitios/tests/cotizacion.dist.ts` (lee `dist/`, corre con `npm run test:dist`)

```ts
import { describe, expect, it } from "vitest";
import { readFileSync } from "node:fs";
import { join } from "node:path";

const dist = new URL("../dist/", import.meta.url).pathname;
const html = (ruta: string) => readFileSync(join(dist, ruta), "utf8");

describe("páginas del cotizador publicadas", () => {
  it("/cotizar/ pre-renderiza el formulario completo y accesible", () => {
    const h = html("cotizar/index.html");
    expect(h).toContain("Arma tu cotización");
    expect(h).toMatch(/<astro-island[^>]*component-url="[^"]*Cotizador/);
    for (const etiqueta of ["Nombre", "Correo", "Teléfono (opcional, para WhatsApp)", "Nombre de tu negocio (opcional)"]) {
      expect(h).toContain(`>${etiqueta}<`);
    }
    expect(h).toMatch(/<div aria-hidden="true"[^>]*>\s*<input[^>]*name="sitio_web"[^>]*tabindex="-1"/);
    const portafolio = h.match(/<input[^>]*name="acepta_portafolio"[^>]*>/)?.[0] ?? "";
    expect(portafolio).toContain('type="checkbox"');
    expect(portafolio).not.toMatch(/\bchecked\b/);
    expect(h).toContain("Si no la marcas, tu cotización queda para revisión manual (sin precio de lanzamiento).");
    expect(h).toContain('href="/legal/privacidad/"');
    expect(h).toMatch(/<form[^>]*method="post"/);
    expect(h.match(/<button[^>]*type="submit"[^>]*>/)?.[0] ?? "").toMatch(/\bdisabled\b/);
    for (const c of ["nombre", "email", "telefono", "negocio", "acepta_privacidad", "acepta_portafolio"]) {
      expect(h, c).toMatch(new RegExp(`<label[^>]*for="campo-${c}"`));
      expect(h, c).toMatch(new RegExp(`id="campo-${c}"`));
    }
  });
  it("/cotizar/ sin JS muestra los precios marcados como por confirmar", () => {
    expect(html("cotizar/index.html")).toMatch(/<noscript>[\s\S]*Desde \$79\.990[\s\S]*Precio de lanzamiento por confirmar[\s\S]*<\/noscript>/);
  });
  it("las dos páginas no se indexan ni llevan canónica", () => {
    for (const r of ["cotizar/index.html", "cotizacion/index.html"]) {
      expect(html(r), r).toContain('<meta name="robots" content="noindex">');
      expect(html(r), r).not.toContain('rel="canonical"');
    }
  });
  it("la CSP publicada deja funcionar Turnstile y la API en las islas", () => {
    const cabeceras = readFileSync(join(dist, "_headers"), "utf8");
    const csp = cabeceras.match(/Content-Security-Policy: ([^\n]+)/)?.[1] ?? "";
    expect(csp.match(/script-src ([^;]+)/)?.[1] ?? "").toContain("https://challenges.cloudflare.com");
    expect(csp.match(/frame-src ([^;]+)/)?.[1] ?? "").toContain("https://challenges.cloudflare.com");
    expect(csp.match(/connect-src ([^;]+)/)?.[1] ?? "").toContain("https://api.sitios.next-ia.cl");
  });
  it("/cotizacion/ pre-renderiza el estado de carga, no un error", () => {
    const h = html("cotizacion/index.html");
    expect(h).toMatch(/<astro-island[^>]*component-url="[^"]*VerCotizacion/);
    expect(h).toContain("Cargando tu cotización…");
    for (const r of ["cotizar/index.html", "cotizacion/index.html"]) {
      expect((html(r).match(/<h1[\s>]/g) ?? []).length, r).toBe(1);
    }
  });
});
```

**Revisión en vivo (UI, después del verde):** con el build de la verificación, levantar
`~/bin/carga-segura astro-preview -- npm --prefix astro-sitios run preview -- --port 4329` y capturar `/cotizar/` y
`/cotizacion/#NS-2612-7KQ4PZ.<64 ceros>` en 1280×800 y 390×844 con la herramienta de navegador del entorno
(Playwright o chrome-devtools), guardando las capturas en `.superpowers/minimax/sitios-cotizador/capturas/`
(no se commitean). Recorrer el formulario solo con teclado (Tab, Shift+Tab, Espacio en casillas, Enter en el
botón) y anotar en `capturas/notas.md` el orden de foco y cualquier foco invisible o tapado. El sitio solo tiene
modo oscuro (`<html class="dark">`, scaffold): no hay modo claro que capturar. Si el entorno no tiene navegador,
escribirlo en `bloqueo.md` y seguir (no bloquea el commit).

**Verificación:**

```
bash $S/verificar.sh sitios-cotizador 6 --rojo '~/bin/carga-segura vitest -- npm --prefix astro-sitios test -- cotizacion'
bash $S/verificar.sh sitios-cotizador 6 'test -z "$(find astro-sitios -maxdepth 1 -name ".env*" ! -name ".env.example")" && rm -rf astro-sitios/dist && ~/bin/carga-segura astro -- env -u PUBLIC_SITE_URL -u PUBLIC_WHATSAPP_NUMERO -u PUBLIC_TELEGRAM_USUARIO -u PUBLIC_PRECIOS_APROBADOS PUBLIC_SITIOS_TURNSTILE_SITE_KEY=1x00000000000000000000AA PUBLIC_SITIOS_API_URL=https://api.sitios.next-ia.cl npm --prefix astro-sitios run build'
bash $S/verificar.sh sitios-cotizador 6 '~/bin/carga-segura vitest -- npm --prefix astro-sitios test'
bash $S/verificar.sh sitios-cotizador 6 '~/bin/carga-segura vitest -- npm --prefix astro-sitios run test:dist'
bash $S/verificar.sh sitios-cotizador 6 '~/bin/carga-segura tsc -- npm --prefix astro-sitios run typecheck'
```

Rojo: `src/lib/cotizacion.ts` no existe. Verde: build en 0; toda la suite de Vitest en verde
(`cotizacion.test.ts` aporta 16 casos; `libContacto.test.ts` con el destino de la demo cambiado; `cspScript.test.ts` y `politicaRed.test.ts` siguen verdes); `test:dist` en verde (`cotizacion.dist.ts` aporta 5 casos; `paginas.dist.ts` y `galeria.test.ts` (corre con `npm test` y lee `dist/`) con su aserción de la demo
cambiada; `publicadoContacto.dist.ts`, `seo.dist.ts` y
`redPublicada.dist.ts` siguen verdes); typecheck sin errores. La CSP de
`dist/_headers` la recalcula `scripts/csp.mjs` con los hashes de las islas nuevas (no se toca).

**Commit:** `git add` acotado de los nuevos y
`git commit --only -m "feat(sitios): islas para cotizar y ver la cotización" -- astro-sitios/src/lib/cotizacion.ts astro-sitios/src/components/WidgetTurnstile.tsx astro-sitios/src/components/Cotizador.tsx astro-sitios/src/components/VerCotizacion.tsx astro-sitios/src/pages/cotizar.astro astro-sitios/src/pages/cotizacion.astro "astro-sitios/src/pages/[servicio].astro" "astro-sitios/src/pages/plantillas/ficha/[id].astro" astro-sitios/src/lib/asistente.ts astro-sitios/tests/libContacto.test.ts astro-sitios/tests/paginas.dist.ts astro-sitios/tests/galeria.test.ts astro-sitios/tests/cotizacion.test.ts astro-sitios/tests/cotizacion.dist.ts docs/CONTRATO-SITIOS.md docs/ESTADO.md`.

## Verificación final

```
bash $S/verificar.sh sitios-cotizador final '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest"'
bash $S/verificar.sh sitios-cotizador final '~/bin/carga-segura phpstan -- bash -c "cd filament-admin && vendor/bin/phpstan analyse --memory-limit=1G --no-progress"'
bash $S/verificar.sh sitios-cotizador final '~/bin/carga-segura pint -- bash -c "cd filament-admin && vendor/bin/pint --test app/Sitios app/Models/SitiosCotizacion.php app/Models/SitiosCotizacionEvento.php app/Http/Requests/Sitios app/Http/Controllers/Api/Sitios app/Jobs/Sitios app/Mail/Sitios app/Console/Commands/Sitios app/Providers/AppServiceProvider.php config/sitios.php routes/api.php routes/console.php database/migrations/2026_12_11_000101_create_sitios_cotizaciones_table.php database/migrations/2026_12_11_000102_create_sitios_cotizacion_eventos_table.php tests/Feature/Sitios/CotizadorTest.php tests/Feature/Sitios/CotizacionModeloTest.php tests/Feature/Sitios/CrearCotizacionTest.php tests/Feature/Sitios/AccesoACotizacionTest.php tests/Feature/Sitios/PurgaCotizacionesTest.php"'
bash $S/verificar.sh sitios-cotizador final 'test -z "$(find astro-sitios -maxdepth 1 -name ".env*" ! -name ".env.example")" && rm -rf astro-sitios/dist && ~/bin/carga-segura astro -- env -u PUBLIC_SITE_URL -u PUBLIC_WHATSAPP_NUMERO -u PUBLIC_TELEGRAM_USUARIO -u PUBLIC_PRECIOS_APROBADOS PUBLIC_SITIOS_TURNSTILE_SITE_KEY=1x00000000000000000000AA PUBLIC_SITIOS_API_URL=https://api.sitios.next-ia.cl npm --prefix astro-sitios run build'
bash $S/verificar.sh sitios-cotizador final '~/bin/carga-segura vitest -- npm --prefix astro-sitios test'
bash $S/verificar.sh sitios-cotizador final '~/bin/carga-segura vitest -- npm --prefix astro-sitios run test:dist'
bash $S/verificar.sh sitios-cotizador final '~/bin/carga-segura tsc -- npm --prefix astro-sitios run typecheck'
bash $S/verificar.sh sitios-cotizador final 'B=$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-cotizador/base.txt) && test -n "$B" && test -z "$(git diff --name-only "$B"..HEAD -- astro-front)"'
bash $S/verificar.sh sitios-cotizador final 'red-team-fuzzer --base "$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-cotizador/base.txt)" .'
bash $S/verificar.sh sitios-cotizador final 'universal-pattern-detector --with-semgrep --base "$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-cotizador/base.txt)" .'
```

## Respuesta a la crítica

Ronda 1 (opus, 19 objeciones). Se aceptaron todas. Notas:

- **Obj. 1 (demo):** la demo entra en este plan (motor: `sin_pago` sin precio; controlador: tope de 1 por correo
  cada 30 días). Por decisión del coordinador (spec §6.7), el pedido repetido recibe un `201` indistinguible del
  de un pedido nuevo, sin guardar, sin correo y sin aviso. La plantilla se valida contra
  `resources/catalog/plantillas.json` (copia de la fuente que usa `sitios-plantillas`).
- **Obj. 5 (build):** se usa el build canónico que `sitios-contacto-seguro` deja en `docs/ESTADO.md`, más
  `-u PUBLIC_PRECIOS_APROBADOS` (`sitios-catalogo-y-paginas`, precisión 3) para que el test de `dist/` afirme
  siempre «Precio de lanzamiento por confirmar».
- **Obj. 14 (config):** en vez de correr `ConfiguracionTest` contra una variable nueva, `sitio_url` es una
  constante de `config/sitios.php` (URL pública fija de la spec): no se agrega ninguna variable `SITIOS_*`.
  `ConfiguracionTest` igual corre en la Tarea 3.
- **Obj. 18 (UI en vivo):** el sitio solo tiene modo oscuro (scaffold), así que las capturas son escritorio y
  móvil en ese modo; la revisión por teclado queda anotada en `capturas/notas.md`.
- **`/cotizar/` no indexable:** el `seo.dist.ts` de `sitios-catalogo-y-paginas` exige que toda página indexable
  esté en `rutasPublicas()`; un formulario de cotización no aporta a buscadores, así que va `indexable={false}`
  en vez de tocar `rutas.ts` y el test exacto del sitemap.

Ronda 2 (opus, 14 objeciones). Se aceptaron todas:

- 1: el global sale del middleware y se cuenta en `store` después de Turnstile, con dos tests.
- 2: `Catalogo::validezDias()` y `terminosVersion()` en la Tarea 1.
- 3, 7 y 8: `armarPedido`, `filasDePie` y `etiquetaBandera` puras y probadas. La lista múltiple va en `<fieldset>`.
- 4: tabla de mapeo de columnas y aserciones de `review_reason` y `motivo_revision`.
- 5: la demo no se acepta (409) y la isla no muestra aceptación.
- 6: el snapshot incluye opciones, plazo, validez y versión del catálogo, y la constancia queda congelada.
- 9 a 13: se aplicaron tal como se pidieron.
- 14: queda en Fuera de alcance con el slug `sitios-turnstile-unico`.
- Riesgo del token en el fragmento con un script de terceros: Turnstile se monta en `/cotizacion/` solo cuando el
  visitante marca las dos casillas para aceptar.
- Coordinador (10-dic): el pedido de demo repetido recibe un 201 indistinguible y no se guarda. La plantilla se
  valida contra la copia de `plantillas.json`.
- Otra corrección propia: `WidgetTurnstile` usa los tipos de `src/lib/turnstile.d.ts`, sin una segunda
  declaración de `Window`.

Ronda 3 (opus, 10 objeciones). Se aceptaron todas:

- 1: se usa el cliente único `App\Avisos\Telegram` y se borra `TelegramSitios`.
- 2: HMAC con `app.key` en los limitadores.
- 3: el CTA de `/demo/` va al cotizador, con `paginas.dist.ts` invertido.
- 4: una cotización aceptada no vuelve a `emitida` ni a `revision`.
- 5: las opciones y las líneas siguen el orden del catálogo.
- 6: `EnviarCotizacionPorCorreo` queda completo.
- 7: `Cache::lock` sobre la demo.
- 8: `whereDate`, con el caso del día de hoy.
- 9: build canónico con `rm -rf dist` y `-u PUBLIC_SITE_URL`.
- 10: test de la CSP publicada y cuerpo del POST fijado.
- Coordinador (10-dic): la acción de demo de la ficha de plantilla también va a
  `/cotizar/?servicio=demo&plantilla=<id>`.

Ronda 4 (opus, 12 objeciones). Se aceptaron todas:

- 1: `h1` estático en `/cotizacion/`, con test de un solo `h1`.
- 2 y 3: `method="post"`, botón deshabilitado hasta hidratar e `id` y `for` en cada control, con tests.
- 4: `primerErrorCotizador`.
- 5: `estadoTexto` sin `Date`.
- 6: `enlaceCotizar("demo")` apunta al cotizador.
- 7: los motivos calculados no se pueden declarar.
- 8: tope de 3 correos por hora por dirección, con un 201 indistinguible.
- 9: PHPStan en cada tarea.
- 10: prerrequisito de despliegue en `CONTRATO-SITIOS.md` y `ESTADO.md`; el aviso de la demo lleva la plantilla.
- 11: `namespace` por archivo de test.
- 12: `Crypt::decryptString`.

### Ronda 5 (opus)

Las 8 objeciones se aplicaron tal como las prescribió el crítico:
- 1: el tope por correo va después de `calcular` (paso 4b), guarda y responde normal y solo omite
  `EnviarCotizacionPorCorreo`; test cambiado (4 guardadas, 3 correos) y test nuevo de 422 que no gastan cupo.
- 2: `plantilla` `required_if:servicio,demo` con «Elige una plantilla para tu demo.», test PHP de 422, isla con el
  aviso y el enlace a `/plantillas/`, y el test de la Tarea 4 manda `cafeteria`. Tarea 3 sube a `18 passed`.
- 3: `plazoCotizacion` y `alcanceDe` con 2 casos nuevos (`cotizacion.test.ts` sube a 16) y su lugar en `VerCotizacion`.
- 4: destinos de foco `campo-revision`, `campo-plantilla` y `campo-opciones.<code>` con `tabIndex={-1}`.
- 5: estado inicial `landing`.
- 6: trampa y casillas escritas en JSX textual con `name`.
- 7: texto propio de la demo vencida.
- 8: `Rule::in([...])`.

### Ronda 6 (opus, 6 objeciones): ver `## Correcciones de la ronda 6`.

## Correcciones de la ronda 6 (prevalecen sobre el resto del plan)

1. **Sin PII en el aviso a Telegram.** Ya corregido en Tarea 3 (demo) y Tarea 4 (`aceptar`): segundo argumento
   de `AvisarCotizacion` = nombre del servicio. Aserciones nuevas: en `CrearCotizacionTest` (caso de l. 740 del
   cuerpo) `&& $j->servicio === 'Landing'`; en el test de la demo, antes del segundo `Queue::fake()`,
   `Queue::assertPushed(AvisarCotizacion::class, fn ($j) => $j->evento === 'demo' && $j->servicio === 'Demo gratis' && $j->plantilla === 'cafeteria')`;
   en `AccesoACotizacionTest` (caso de l. 1098) `&& $j->servicio === 'Landing'`.
2. **Demo sin enumeración de correos [DECISIÓN DE CÉSAR: revierte la del coordinador sobre el `201`].** Para
   `servicio = demo` la API responde siempre `202 {"data":{"recibido":true}}`, sin `codigo` ni `url`, en el pedido
   nuevo y en el repetido; el enlace viaja solo por correo. El test de la demo repetida afirma
   `assertExactJson(['data' => ['recibido' => true]])` en ambos POST. En la Tarea 4, `emitirParaAcceso` de la demo
   toma el token del `EnviarCotizacionPorCorreo` en cola
   (`Queue::assertPushed(EnviarCotizacionPorCorreo::class, function ($j) use (&$tok) { $tok = $j->token; return true; })`).
   En `Cotizador.tsx`, con `servicio === "demo"` y `ok`, `role="status"` «Te mandamos el enlace de tu demo a tu
   correo.» y sin `location.assign`. `crearCotizacion` acepta 202 solo si se pidió la demo, con un test unitario.
3. **`WidgetTurnstile` que sí se dibuja.** Función pura `cargarTurnstile(win, doc, alListo)` en
   `src/lib/cotizacion.ts`: si `win.turnstile` existe llama `alListo()` de inmediato; si no, busca el `<script>` por
   `src` (lo crea si falta) y llama `alListo` en su `load`. El widget hace `render` dentro de `alListo`; en la
   limpieza del efecto `window.turnstile?.remove?.(widgetId)`. Se agrega `remove?(id: string): void` a
   `src/lib/turnstile.d.ts` (mismo archivo). Dos tests en `cotizacion.test.ts` (presente: inmediato; ausente:
   espera `load`); el conteo de `cotizacion.test.ts` sube en 2 más el test de 202 de la obj. 2.
4. **Aceptación especificada.** (a) Cuerpo del POST:
   `{ acepta_terminos: true, terminos_version: c.terminos_version, acepta_exclusion_retracto: true, "cf-turnstile-response": token }`.
   (b) `obtenerCotizacion`: `no_encontrada` muestra el texto de «sin fragmento válido»; `limite` y `red` su
   `MENSAJES`. `aceptarCotizacion`: `conflicto` → `mensaje` en `role="alert"`; `validacion` → texto junto a la
   casilla con `atributosError`; `limite`, `servicio`, `red` → su `MENSAJES`. Todo resultado distinto de `ok`
   incrementa `reinicio`. (c) La etiqueta interpola `c.terminos_version` (ya corregido). (d)
   `accepted_terms_version = $catalogo->terminosVersion()` (ya corregido).
5. **Retracto: compuerta legal.** Prerrequisito agregado a `CONTRATO-SITIOS.md` y `ESTADO.md` (ya corregido). En
   `AccesoACotizacionTest`, un `it` que lee `base_path('../docs/CONTRATO-SITIOS.md')` y exige
   `POST /api/sitios/cotizaciones`, `GET /api/sitios/cotizaciones/{codigo}`, `X-Cotizacion-Token`, `/cotizar/`,
   `TEXTO_RETRACTO` y `[PENDIENTE CÉSAR`. `AccesoACotizacionTest` sube a 12 casos (`12 passed`).
6. **Criterios literales.** `filasDePie`: «Saldo a la entrega» = `total - cobro_ahora`.
   `CotizacionRequest::messages()` con las claves `nombre.required`, `email.required`, `email.email`,
   `acepta_privacidad.accepted` y `plantilla.required_if`. En la Tarea 3, `show` y `aceptar` son stubs que devuelven
   `response()->json(['message' => 'Cotización no encontrada.'], 404)`.

## Fuera de alcance

- El cobro (`POST …/pagar`, Flow, `pago_pendiente`, `pagada`, `anticipo_pagado`) y la retención de las
  cotizaciones aceptadas o pagadas (6 años para las pagadas; las aceptadas que nunca se pagan quedan con
  `purge_after = null` hasta que `sitios-pago-flow` fije su plazo: `[PENDIENTE CÉSAR: retención de aceptadas no
  pagadas]`): plan `sitios-pago-flow`.
- El recurso Filament «Cotizaciones» y la emisión manual de una cotización en revisión (slug futuro); el PDF de
  la cotización (`sitios-cotizacion-pdf`).
- Textos legales definitivos de términos, privacidad y exclusión del retracto (César y abogado); aprobación de
  precios (`aprobado_por_cesar` y `SITIOS_PRECIOS_APROBADOS` los cambia César).
- Migrar `FormularioContacto.tsx` (de `sitios-contacto-seguro`) a `WidgetTurnstile` para tener un solo cargador
  de Turnstile: slug futuro `sitios-turnstile-unico`. Hasta entonces conviven dos cargadores de `api.js`, cada
  uno en páginas distintas.
- Cualquier archivo de `astro-front/`; push, PR y merge.

PLAN_LISTO
