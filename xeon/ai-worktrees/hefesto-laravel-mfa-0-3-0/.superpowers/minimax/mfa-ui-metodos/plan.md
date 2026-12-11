# Plan `mfa-ui-metodos`: pantallas de métodos y ajustes con el kit de Hefesto (0.3.0)

Spec: `docs/superpowers/specs/2026-12-01-mfa-todos-los-canales-design.md`. Es el slug 4 de 4 y va **después de
`mfa-canales-debiles` aprobado**. Mismo worktree y misma rama.

## Reglas para el constructor

**Restricciones del constructor (regla de dev-8a, 1-dic, tras un incidente con `docker inspect`):**
- **prohibido** usar `docker` y examinar contenedores o procesos ajenos (`docker inspect`, `ps e`,
  `/proc/<pid>/environ` y similares);
- **prohibido** leer el entorno o las credenciales de otros procesos o contenedores;
- **prohibido** editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`;
- el motor de pruebas es el que dice el plan (Pest con `./vendor/bin/pest`, por `~/bin/carga-segura`) y no se
  cambia.

- Rigen todas las reglas de `.superpowers/minimax/mfa-canales/plan.md`:
  - fuente muni **4bc09b0** solo lectura;
  - prefijos y marca;
  - **prohibido subir o exportar `CARGA_MAX_*`**;
  - `~/bin/carga-segura mfa-ui-metodos -- …`;
  - commits en español con `--only`, sin atribución a IA;
  - sin `stash`, sin `.env`.
  - Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
  - La suite completa, PHPStan completo y los pasos `final` no se corren en el Xeon: los cubre el CI del PR. Cada «suite completa» de una tarea se verifica localmente con los tests puntuales de esa tarea y los adaptados que nombra el plan.
  - MiniMax no construye este slug (zona MFA): solo Claude.
  - Todo comando Pest de verificación lleva `--fail-on-incomplete --fail-on-skipped` (dev-86, 3-dic). Este plan no declara saltos esperados. Un bloque verde con «(0 assertions)» no cuenta como verde.
- Solo componentes de `hefesto/laravel-ui` (`x-hefesto::*`). Nada de `x-muni::`, ni de Vue, ni de React, ni de
  Alpine instalado aparte (viene con Livewire).
- **Marca (decisión definitiva de César, 1-dic):** la **paleta** es la del sitio (https://hefesto-studio.cl/),
  la **estructura** es la del artifact (hefesto.css), y siempre a través de `var(--hf-*)`. La paleta del sitio
  tiene brechas de contraste AA pendientes en el kit (P1 a P5, pedidas a dev-2c): **no se arreglan en este
  paquete**. Si una medición de contraste falla por un token del kit, se anota en `verificacion.txt` como
  «pendiente del kit (P1-P5)» con el token y la razón medida; no se cambia el color en las vistas.
- **Línea original de Hefesto (orden de César, 1-dic).** Toda vista del paquete (`resources/views/**`) usa
  solo los componentes `x-hefesto::*` y los tokens de `hefesto.css` del kit. Fuentes de la línea: el artifact
  https://claude.ai/artifact/7WMVBiqsCNJy6M1TtHhZw8 (hefesto.css), https://hefesto-studio.cl/ y la captura
  `~/Dev/screencapture-hefesto-studio-cl-2026-12-01-19_58_51.png`. **Prohibido:** paleta propia, colores
  hexadecimales o `rgb()` en las vistas, utilidades de color arbitrarias (`bg-[…]`, `text-[#…]`), bloques
  `<style>` y componentes visuales propios. Si falta un componente o un token, **no** se inventa: se escribe
  `bloqueo.md` con lo que falta y el arquitecto se lo pide a dev-2c (dueño del kit).
- Navegador headless: cerrar siempre el navegador al terminar (`browser_close`), `prefers-reduced-motion` y
  ninguna carga de WebGL.

v2 (2026-12-01): incorpora la crítica de Opus (agy sin sesión): objeciones 9, 26 y 31. Este slug **solo
toca vistas**: la lógica de `MetodosDeVerificacion` llega completa de los slugs 1-3.

## Diagnóstico

1. **Vista mínima.** La lógica de `src/Livewire/MetodosDeVerificacion.php` ya está portada y probada (slugs
   1-3), pero su vista `resources/views/metodos-de-verificacion.blade.php` quedó con marcado mínimo en el slug
   1. Usan `x-muni::{button,input,checkbox,alert,otp-input}`
   (44 `button`, 5 `input`, 1 `checkbox`, 2 `alert` y 1 `otp-input` en las vistas de muni). Todos tienen su
   equivalente en `hefesto-laravel-ui` (`resources/views/components/{button,input,checkbox,alert,otp-input}.blade.php`).
2. **Textos de riesgo.** Muni no los tiene con la claridad que pide el requisito c: no dice que Telegram y
   WhatsApp son más débiles que passkey o TOTP, ni recomienda los fuertes
   (`resources/views/metodos-de-verificacion.blade.php:308-337`).
3. **QR por `data:`.** El QR de TOTP debe ir como SVG en línea generado en el servidor. Un `data:` lo bloquea
   la CSP `img-src` de los paneles.
4. **Layout.** El de Hefesto (`resources/views/layout.blade.php`) ya usa la marca configurable y el nonce de
   `Vite::cspNonce()`. Las vistas portadas lo usan; nada de escudo ni franja gob.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es portar vistas y textos sobre componentes existentes del
  kit. No hay variación de algoritmo ni acoplamiento que resolver.

## Tarea 1: `MetodosDeVerificacion` y `AjustesMfa` con el kit, más los textos de riesgo

**Archivos:** solo `resources/views/{metodos-de-verificacion,ajustes-mfa,verificar-mfa}.blade.php` y sus
parciales, con `x-hefesto::*`. **No** se toca `src/` salvo el método que renderiza el SVG del QR, si no existe
(ver abajo). Si el test exige otro cambio de servidor, escribe `bloqueo.md`.

**QR.** El de TOTP y, si se muestra, el del enlace de Telegram van como SVG en línea generado en el servidor,
dentro de un contenedor con `data-mfa-qr="totp"` o `data-mfa-qr="telegram"`. Según dev-2c (1-dic), mientras el
kit no traiga `qr-frame`, ese contenedor va dentro de `x-hefesto::card`, con **fondo claro fijo también en
tema oscuro** (el lector lo necesita) y una **zona de silencio** de al menos 4 módulos alrededor. El fondo se
pone con un token `var(--hf-*)` de superficie clara, nunca con un hexadecimal. Si el kit no tiene un token claro
que no cambie con el tema, escribe `bloqueo.md`.

**Componentes del kit (confirmados por dev-2c, 1-dic):** `auth-shell`, `app-shell`, `card`, `badge`, `alert`,
`button`, `input`, `checkbox`, `field`, `error-summary` y `otp-input`. Regla del kit: **nada de hexadecimales
ni de fuentes propias**; solo `var(--hf-*)` y `x-hefesto::*`. Nivel de seguridad con `x-hefesto::badge`, que
siempre lleva el texto: «Más segura» → `ok`, «Media» → `info`, «Menos segura» → `warn`. La paleta del kit
está en parada con César: puede cambiar sin tocar este paquete.

**Textos obligatorios** (literalmente):
- Encabezado de recomendación, visible siempre: «Recomendado: usa una passkey (huella, rostro o llave de
  seguridad) o una aplicación autenticadora. Son las opciones más seguras.»
- Junto a Telegram: «Menos seguro: si alguien toma tu cuenta de Telegram, puede recibir tus códigos. Úsalo
  solo como respaldo.»
- Junto a WhatsApp: «Menos seguro: si alguien se queda con tu número (por ejemplo, duplicando tu SIM), puede
  recibir tus códigos. Úsalo solo como respaldo.»
- Junto al correo: «Seguridad media: quien entre a tu correo puede recibir tus códigos.»
- Etiqueta visible de nivel en cada método: «Más segura» (passkey, TOTP), «Media» (correo) y «Menos segura»
  (Telegram, WhatsApp). El nivel **nunca** se comunica solo con color: va el texto.
- Consentimiento de Telegram y WhatsApp: el texto de `canales.*.consentimiento.texto`, con una casilla
  obligatoria (`x-hefesto::checkbox`) y error descrito en texto si no se marca.

**Test de aceptación** `tests/Feature/MetodosRiesgoHonestoTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Livewire\MetodosDeVerificacion;
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\Notification;

use function Pest\Livewire\livewire;

beforeEach(function (): void {
    Notification::fake();
    config()->set('hefesto-mfa.canales.telegram.enabled', true);
    config()->set('hefesto-mfa.canales.telegram.bot_username', 'bot_de_prueba');
    config()->set('hefesto-mfa.canales.telegram.bot_token', '123456:'.str_repeat('t', 35));
    config()->set('hefesto-mfa.canales.telegram.webhook_secret', secretoDelWebhookDePrueba());
    config()->set('hefesto-mfa.canales.whatsapp.enabled', true);
    config()->set('hefesto-mfa.canales.whatsapp.phone_number_id', '1234567890');
    config()->set('hefesto-mfa.canales.whatsapp.access_token', str_repeat('a', 40));
    config()->set('hefesto-mfa.canales.whatsapp.template_name', 'codigo_de_acceso');
    $this->actingAs(Usuario::factory()->create());
    MarcaDeVerificacion::marcar('email');
});

it('recomienda passkey o TOTP y advierte con texto que Telegram y WhatsApp son menos seguros', function (): void {
    livewire(MetodosDeVerificacion::class)
        ->assertSee('Recomendado: usa una passkey (huella, rostro o llave de seguridad) o una aplicación autenticadora.', false)
        ->assertSee('Menos seguro: si alguien toma tu cuenta de Telegram, puede recibir tus códigos.', false)
        ->assertSee('Menos seguro: si alguien se queda con tu número (por ejemplo, duplicando tu SIM), puede recibir tus códigos.', false)
        ->assertSee('Seguridad media: quien entre a tu correo puede recibir tus códigos.', false)
        ->assertSee('Más segura')
        ->assertSee('Menos segura');
});

it('sigue la línea original de Hefesto: sin paleta, estilos ni colores propios en las vistas', function (): void {
    $raiz = dirname(__DIR__, 2).'/resources/views';
    $vistas = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($raiz, FilesystemIterator::SKIP_DOTS));
    foreach ($vistas as $vista) {
        if (! str_ends_with($vista->getFilename(), '.blade.php')) {
            continue;
        }
        $fuente = (string) file_get_contents($vista->getPathname());
        expect(preg_match('/<style\b/i', $fuente))->toBe(0, $vista->getFilename().' tiene <style>')
            ->and(preg_match('/font-family|fonts\.googleapis|@font-face/i', $fuente))->toBe(0, $vista->getFilename().' trae una fuente propia')
            ->and(preg_match('/style="[^"]*(color|background|border|fill|stroke)/i', $fuente))->toBe(0, $vista->getFilename().' tiene colores en style=')
            ->and(preg_match('/(fill|stroke|color)="#[0-9a-fA-F]{3,8}"/', $fuente))->toBe(0, $vista->getFilename().' tiene un color hexadecimal')
            ->and(preg_match('/\b(bg|text|border|ring|fill|stroke)-\[/', $fuente))->toBe(0, $vista->getFilename().' tiene un color arbitrario')
            ->and(preg_match('/\brgba?\(/', $fuente))->toBe(0, $vista->getFilename().' tiene rgb()');
    }
});

it('usa solo el kit de Hefesto, sin componentes municipales', function (): void {
    $raiz = dirname(__DIR__, 2).'/resources/views';
    foreach (['metodos-de-verificacion.blade.php', 'ajustes-mfa.blade.php', 'verificar-mfa.blade.php', 'layout.blade.php'] as $vista) {
        $fuente = file_get_contents($raiz.'/'.$vista);
        expect($fuente)->not->toContain('x-muni::')->not->toContain('gob-escudo')->not->toContain('Municipalidad');
    }
});

it('el QR de TOTP va como SVG en línea dentro de su marcador, no como data: URI', function (): void {
    $html = livewire(MetodosDeVerificacion::class)->call('iniciarTotp')->html();

    expect(preg_match('/data-mfa-qr="totp"[^>]*>\s*<svg/s', $html))->toBe(1)
        ->and($html)->not->toContain('data:image');
});

it('el consentimiento de Telegram es obligatorio y su error se describe en texto junto a la casilla', function (): void {
    $html = livewire(MetodosDeVerificacion::class)
        ->set('aceptaTelegram', false)
        ->call('vincularTelegram')
        ->assertHasErrors('aceptaTelegram')
        ->html();

    // El texto del consentimiento (con el tercero extranjero) está a la vista junto a la casilla.
    expect($html)->toContain('Telegram FZ-LLC')->toContain('fuera de Chile');
});
```

**Accesibilidad del código de seis dígitos (hallazgo A4 del kit).** Decisión de dev-8a (2026-12-01): el
arreglo de `x-hefesto::otp-input` (grupo con nombre, error asociado, `aria-invalid`) lo hace **dev-77 en
`hefesto-laravel-ui`**. Este slug **no** parcha, no envuelve ni reemplaza el componente:
- si ya hay una versión del kit con el arreglo, sube la restricción de `hefesto/laravel-ui` a esa versión y
  pasa el error y la etiqueta con la API que el kit documente;
- si no la hay, deja el componente como está. El test de abajo se **omite solo** (detecta que el kit instalado
  no trae `aria-invalid`) y el pendiente se anota en `verificacion.txt`; el arquitecto lo lleva al PR.

`tests/Feature/CodigoAccesibleTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Livewire\VerificarMfa;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\Notification;

use function Pest\Livewire\livewire;

function caKitTraeA4(): bool
{
    $vista = dirname(__DIR__, 2).'/vendor/hefesto/laravel-ui/resources/views/components/otp-input.blade.php';

    return is_file($vista) && str_contains((string) file_get_contents($vista), 'aria-invalid');
}

it('el código tiene grupo con nombre, y su error queda asociado y marcado como inválido', function (): void {
    Notification::fake();
    config()->set('hefesto-mfa.enabled', true);
    $cuenta = Usuario::factory()->create();
    $cuenta->forceFill(['two_factor_code' => huellaDe($cuenta, '123456'), 'two_factor_expires_at' => now()->addMinutes(5)])->save();
    $this->actingAs($cuenta);

    $limpio = livewire(VerificarMfa::class)->html();
    $conFieldset = preg_match('/<fieldset[^>]*>.*<legend[^>]*>[^<]*Código de verificación de 6 dígitos/s', $limpio) === 1;
    $conGrupo = preg_match('/role="group"[^>]*aria-label(ledby)?="[^"]+"/', $limpio) === 1;
    expect($conFieldset || $conGrupo)->toBeTrue('el código no tiene un grupo con nombre accesible')
        ->and($limpio)->not->toContain('aria-invalid="true"');

    $conError = livewire(VerificarMfa::class)->set('code', '000000')->call('verificar')->html();
    expect(preg_match('/aria-describedby="([^"]+)"/', $conError, $m))->toBe(1)
        ->and($conError)->toContain('id="'.$m[1].'"')
        ->toContain('aria-invalid="true"');
})->skip(fn (): bool => ! caKitTraeA4(), 'pendiente A4 del kit hefesto-laravel-ui (dev-77)');
```

La vista rehecha **conserva** `@error('refuerzo')` con el texto de `RefuerzoDeSesion::AVISO_CAMBIO_DE_METODOS`
(anexo `mfa-valores-cesar`), junto al enlace al refuerzo.

La prop `aceptaTelegram` la crea el slug 3 (T1, corrección 6). Este slug solo la enlaza en la vista con
`wire:model`.

**Tests portados:** `MfaVistasAccesiblesTest`, `MfaFocoSinCambioDeContextoTest` y la parte de vista de
`MetodosDeVerificacion{Totp,Passkey,DesdeElRegistro}Test`. `CompatibilidadConMuniUiTest` se porta como
`CompatibilidadConHefestoUiTest` (contra el kit de Hefesto).

**Verificación:** `bash $S/verificar.sh mfa-ui-metodos 1 '~/bin/carga-segura mfa-ui-metodos -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/MetodosRiesgoHonestoTest.php tests/Feature/CodigoAccesibleTest.php'`,
y después la suite.

## Tarea 2: capturas para la parada con César (sin integrar)

- Levantar la app de Testbench (`./vendor/bin/testbench serve`, con la base SQLite de la fixture), entrar con una
  cuenta de prueba con Telegram y WhatsApp **encendidos solo en esa config local**, y recorrer `/mfa/verificar`,
  `/mfa/metodos` y `/mfa/ajustes`.
- Capturas en `~/Dev/reports/personal/hefesto-laravel-mfa-0.3.0-capturas/`, escritorio a 1280×800 y móvil a
  390×844. Nombres **exactos** (16):
  - `verificar-escritorio-claro.png`, `verificar-escritorio-oscuro.png`, `verificar-movil-claro.png`,
    `verificar-movil-oscuro.png`;
  - `metodos-escritorio-claro.png`, `metodos-escritorio-oscuro.png`, `metodos-movil-claro.png`,
    `metodos-movil-oscuro.png`;
  - `ajustes-escritorio-claro.png`, `ajustes-escritorio-oscuro.png`, `ajustes-movil-claro.png`,
    `ajustes-movil-oscuro.png`;
  - `verificar-error-escritorio-claro.png` (código errado: error en texto y `aria-invalid`);
  - `metodos-consentimiento-error-escritorio-claro.png`;
  - `metodos-foco-teclado-escritorio-claro.png` y `metodos-foco-teclado-escritorio-oscuro.png` (foco visible
    al recorrer con Tab).
- Comparar las capturas con la línea original (`~/Dev/screencapture-hefesto-studio-cl-2026-12-01-19_58_51.png`
  y https://hefesto-studio.cl/): tipografía, paleta, botones y espaciado del kit. Anotar en `verificacion.txt`
  cualquier diferencia y qué componente o token del kit la explica.
- Medir el contraste del texto de recomendación, los textos de riesgo y las etiquetas de nivel en los dos temas.
  En `verificacion.txt` va una línea por elemento y tema: `contraste <elemento> <tema> <primer plano> <fondo>
  <razón>`. Se exige texto ≥ 4.5:1 y bordes de casillas y foco ≥ 3:1; lo que no llegue por un token del kit
  va como «pendiente del kit (P1-P5)», sin parche en el paquete.
- **No** se abre el PR hasta que César vea las capturas: el arquitecto lo avisa.

**Verificación:** `bash $S/verificar.sh mfa-ui-metodos 2 'cd ~/Dev/reports/personal/hefesto-laravel-mfa-0.3.0-capturas && for f in verificar-escritorio-claro verificar-escritorio-oscuro verificar-movil-claro verificar-movil-oscuro metodos-escritorio-claro metodos-escritorio-oscuro metodos-movil-claro metodos-movil-oscuro ajustes-escritorio-claro ajustes-escritorio-oscuro ajustes-movil-claro ajustes-movil-oscuro verificar-error-escritorio-claro metodos-consentimiento-error-escritorio-claro metodos-foco-teclado-escritorio-claro metodos-foco-teclado-escritorio-oscuro; do test -s "$f.png" || { echo "falta $f.png"; exit 1; }; done; echo 16 capturas'`.
Salida esperada: `16 capturas`.

## Tarea 3: verificación final de la rama (los 4 slugs)

**Verificación final.** PHPStan y Pest completos en CI del PR por régimen del 2-dic (César); evidencia remota
decidida por Brain/dev-1f y validada por dev-74. Los corre el job `pruebas` del PR #14
(`.github/workflows/ci.yml:28-69`: PHPStan `:62`, nivel 8 sin baseline; Pest `:69`). El `final` lo registra el arquitecto.
- Remoto, con el comando nuevo de dev-86, que falla cerrado sin checks:
  `bash $S/verificar.sh mfa-ui-metodos final 'gh pr checks 14 -R buguenocesar92/hefesto-laravel-mfa --watch --interval 300 && test "$(gh pr view 14 -R buguenocesar92/hefesto-laravel-mfa --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 14 -R buguenocesar92/hefesto-laravel-mfa --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"'`
- Local, liviano: Pint `--test`, `composer audit`, `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`
  (salida distinta de 1), por `~/bin/carga-segura`.

Después, `CHANGELOG.md` `[0.3.0]` con fecha `Sin publicar` (la etiqueta la decide dev-8d).

## Fuera de alcance

- Fusionar, etiquetar o publicar.
- Encender canales en un sistema.
- Portar de vuelta a muni.
- Lo marcado 0.3.1.
- **Subir `CARGA_MAX_*`**: prohibido.

PLAN_LISTO
