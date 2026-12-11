# Plan

La app de terreno le cede el envío del rastro del GPS al lado nativo (plugin `RastroNativo`) cuando el servidor lo enciende y el lado nativo confirma que recibe lecturas; un solo camino envía a la vez y el web queda de respaldo. Nace detrás del interruptor `rastro-nativo-de-terreno`, apagado, que además es la vuelta atrás sin repartir un APK.

## Diagnóstico

Segunda de tres etapas (`rastro-nativo-subida` → `rastro-nativo-traspaso` → `rastro-nativo-captura`). **Va DESPUÉS de `posiciones-por-lote` y de `rastro-nativo-subida`, y los asume fusionados.** Antes de empezar, comprobar en la rama de trabajo:

```
grep -q 'export function enviarRastroYa' resources/app-terreno/terreno-nativo.js && grep -q 'export function alAccionEntregada' resources/app-terreno/api.js && test -f android/app/src/main/java/cl/graneros/seguridad/terreno/RastroNativoPlugin.java && echo PRECONDICION_OK
```

Sin `PRECONDICION_OK`, detenerse y reportarlo: la Tarea 2 edita funciones de `posiciones-por-lote` y llama al plugin de `rastro-nativo-subida`. (La Tarea 1, el interruptor del servidor, no depende de ninguno de los dos.)

Diseño completo, alternativas y riesgos: `/tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/diseno-rastro-nativo.md`.

**Código de referencia, ya probado fuera del repo** (carpeta `REF` = `/home/cesar/Dev/reports/muni/seguridad-planes-20261117/referencia-rastro-nativo/`):
- `REF/web.patch`: las 15 rutas de `resources/app-terreno/` de este plan, **calculado sobre el estado que deja `posiciones-por-lote`**. Con él, en la corrida completa de `resources/app-terreno/` dentro del prototipo pasaron 1.520 tests y fallaron 7, los que leen archivos de la raíz del repo (fallan sólo por la ubicación de la copia); los archivos tocados tipan. Los tests nuevos se comprobaron además en rojo contra el árbol sin la implementación.
- `REF/InterruptorDeRastroNativoTest.php`.

Cada tarea toma de `REF` SÓLO sus archivos (lista en la tarea). Si `REF` no está, los fragmentos y los tests de cada tarea alcanzan para escribirlo.

**Lo que deja `rastro-nativo-subida`.** El plugin `RastroNativo` (`android/app/src/main/java/cl/graneros/seguridad/terreno/RastroNativoPlugin.java`): escucha dentro del proceso la emisión local con que el plugin del GPS reparte cada lectura, la guarda en una cola cifrada y la sube por lotes cada 5 s con HTTP nativo. Sus métodos: `iniciar({ servidor, version, ambito })` (rechaza con `servidor_no_permitido`, `sin_ambito` o `sin_token`; el token NO viaja: lo lee del almacén de la app), `detener({ borrar })`, `estado()`, `enviarYa()` y el evento `cambio`. Todos devuelven el informe `{ estado: 'activo'|'detenido'|'sesion_vencida'|'sin_turno', pendientes, recibidos, entregados, rechazados, descartados, ultimoEnvioEn }`. Hasta este plan nadie lo inicia.

**Cómo se envía hoy (tras `posiciones-por-lote`).** El oyente del GPS de `terreno-nativo.js` llama a `reportarUbicacion()` y de ahí a `pedir()`: lotes cada 12 s y `CapacitorHttp`, pero dependiendo de que el JavaScript se ejecute con la app en segundo plano. En el piloto, 469 de 517 puntos llegaron con más de 2 minutos de atraso.

**Contrato del servidor (no se toca).** `routes/api.php:152-158`; `PatrulleroController.php:66` (100 puntos por lote), `:69,711` (65.536 bytes → 413), `:709-781` (un punto inválido no tumba el lote: `200 {"aceptados":n,"rechazados":m}`); `SelloDeCaptura.php:52-55` (`capturado_en` exactamente `Y-m-d\TH:i:s.v\Z` o `Y-m-d\TH:i:sP`); `AppServiceProvider.php:584-590` (30 lotes por minuto por usuario, 429 con `Retry-After`). 401: token inválido. 403: sin la habilidad `terreno` o sin turno abierto (`SoloPatrulleroConTurno.php`). 426: versión bajo el mínimo (`X-Terreno-Version`). **409 no existe en las rutas del rastro.** Idempotencia: clave única `turno_id, vehiculo_id, registrado_en, latitud, longitud` (`PosicionVehiculo.php:39`) con `upsert` (`Vehiculo.php:436`); comprobado ejecutando el último test de la Tarea 1 contra el código actual: la misma lectura enviada suelta y dentro de un lote queda en una fila.

**Patrón del repo que se sigue.** Interruptor que llega al teléfono en `GET turno`: `grabacion_habilitada` (`PatrulleroController.php:1281`, `tests/Feature/InterruptorDeGrabacionTest.php`); al cambiarlo, `InterruptorCambio` hace que los teléfonos con turno abierto relean el turno (`turno.ts:869`).

**Qué falta.** (1) El interruptor del servidor. (2) Que la web ceda el envío sólo cuando el lado nativo confirme que recibe, y lo recupere si no. (3) Que la pantalla cuente los puntos que guarda el lado nativo, y la documentación de la prueba en terreno.

**No comprobado:** nada se ejecutó en un emulador ni en un teléfono; el comportamiento con la pantalla apagada se valida en la prueba de terreno que deja documentada la Tarea 3, antes de encender el interruptor.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un envoltorio de un plugin con dos banderas de módulo (iniciado, confirmado) y un argumento más en funciones que ya existen; una sola implementación y ninguna jerarquía.

## Tarea 1

**El interruptor del servidor: `rastro-nativo-de-terreno`, apagado, y `patrulla.rastro_nativo` en el turno.**

Archivos: `config/features.php`, `app/Http/Controllers/Api/PatrulleroController.php`, `resources/app-terreno/tipos.ts`, `tests/Feature/InterruptorDeRastroNativoTest.php` (nuevo).

Sin migración. No se agrega a `App\Support\Interruptores\InterruptoresAdministrables` (la lista del panel tiene su candado en `CambiadorDeInterruptoresTest`): se cambia con `php artisan feature rastro-nativo-de-terreno encendida|apagada`, que ya avisa a los teléfonos con turno abierto (`InterruptorCambio`).

Reglas:
1. `config/features.php`, al final de la lista:
   ```php
       // La subida NATIVA del rastro del GPS en la app de terreno (APK). Nace
       // APAGADA: apagada, las posiciones las envía la capa web de la app, como
       // siempre. Encendida, y sólo en un APK que traiga el plugin `RastroNativo`,
       // las guarda y las sube el lado nativo, que no depende del WebView con la
       // pantalla apagada. Es la vuelta atrás sin repartir un APK: se apaga con
       // `php artisan feature rastro-nativo-de-terreno apagada` y los teléfonos
       // vuelven al camino web en la relectura siguiente del turno. No se enciende
       // sin la prueba en terreno de docs/DESPLIEGUE.md («Rastro nativo»).
       'rastro-nativo-de-terreno' => false,
   ```
2. `PatrulleroController::turnoComoArray()`, después de `'grabacion_habilitada' => …`:
   ```php
               // Quién sube el rastro del GPS en el teléfono. Con esto en true y un
               // APK que traiga el plugin `RastroNativo`, lo sube el lado nativo sin
               // pasar por el WebView; en false, la capa web, como siempre. El
               // servidor acepta el rastro igual en los dos casos: acá no hay
               // segundo candado que poner.
               'rastro_nativo' => Feature::active('rastro-nativo-de-terreno'),
   ```
3. `resources/app-terreno/tipos.ts`, interfaz `Patrulla`, después de `grabacion_habilitada` (lo exige `ContratoDeTiposDeTerrenoTest`, que compara las claves de la respuesta con las de la interfaz). Es el trozo de `tipos.ts` de `REF/web.patch`:
   ```ts
       /**
        * Si el lado nativo del APK sube el rastro del GPS sin pasar por el WebView
        * (interruptor `rastro-nativo-de-terreno`). Con `true` y un APK que traiga
        * el plugin `RastroNativo`, la web deja de enviar posiciones; si pasa a
        * `false` con turno abierto, vuelve a enviarlas la web. Opcional: un
        * servidor anterior no la manda.
        */
       rastro_nativo?: boolean;
   ```
   Opcional a propósito: así no cambian `instantanea.ts` (lista blanca) ni los `Patrulla` de las pruebas.

Tests de aceptación — `tests/Feature/InterruptorDeRastroNativoTest.php` (archivo completo). Ejecutado contra el código actual: los cuatro primeros fallan (rojo) y los dos últimos ya pasan (fijan lo que el plan necesita del servidor de hoy):

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Models\PosicionVehiculo;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Interruptores\InterruptoresAdministrables;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Pennant\Feature;
use Laravel\Sanctum\Sanctum;

uses(RefreshDatabase::class);

/*
 * El interruptor `rastro-nativo-de-terreno`: quién sube el rastro del GPS en el
 * teléfono. Apagado (como nace), la capa web de la app, como siempre. Encendido,
 * el lado nativo del APK (`RastroNativoPlugin`), que no depende del WebView con
 * la pantalla apagada.
 *
 * Es la vuelta atrás sin repartir un APK: si la subida nativa falla en la calle,
 * `php artisan feature rastro-nativo-de-terreno apagada` devuelve el envío a la
 * capa web en la relectura siguiente del turno. El servidor no cambia nada más:
 * los dos caminos usan `POST ubicacion` y `POST ubicacion/lote` tal como están.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);

    $this->patrullero = User::factory()->create();
    $this->patrullero->assignRole(Roles::PATRULLERO);

    $this->turno = Turno::abrir([[$this->patrullero, RolOcupante::Conductor]], Vehiculo::factory()->create(), $this->operador);
    $this->turno->update(['iniciado_en' => now()->subHours(4)]);

    Sanctum::actingAs($this->patrullero, ['terreno']);
});

it('rastro-nativo-de-terreno nace apagado', function () {
    expect(config('features'))->toHaveKey('rastro-nativo-de-terreno')
        ->and(config('features.rastro-nativo-de-terreno'))->toBeFalse()
        ->and(Feature::active('rastro-nativo-de-terreno'))->toBeFalse();
});

it('apagado, el turno le dice al teléfono que el rastro lo sube la capa web', function () {
    $this->getJson('/api/patrullero/turno')
        ->assertOk()
        ->assertJsonPath('patrulla.rastro_nativo', false);
});

it('encendido, el turno le dice al teléfono que el rastro lo sube el lado nativo', function () {
    Feature::activate('rastro-nativo-de-terreno');

    $this->getJson('/api/patrullero/turno')
        ->assertOk()
        ->assertJsonPath('patrulla.rastro_nativo', true);
});

it('se enciende y se apaga por comando, y el turno lo refleja en la petición siguiente', function () {
    $this->artisan('feature', ['nombre' => 'rastro-nativo-de-terreno', 'estado' => 'encendida'])->assertSuccessful();
    $this->getJson('/api/patrullero/turno')->assertJsonPath('patrulla.rastro_nativo', true);

    $this->artisan('feature', ['nombre' => 'rastro-nativo-de-terreno', 'estado' => 'apagada'])->assertSuccessful();
    $this->getJson('/api/patrullero/turno')->assertJsonPath('patrulla.rastro_nativo', false);
});

/*
 * No va en «Interruptores del sistema» del panel: es una decisión técnica de
 * despliegue, no una que tome la administración (y la allowlist del panel tiene
 * su propio candado en CambiadorDeInterruptoresTest).
 */
it('no se administra desde el panel', function () {
    expect(InterruptoresAdministrables::buscar('rastro-nativo-de-terreno'))->toBeNull();
});

/*
 * De esto depende que no haya puntos duplicados cuando cambia el dueño del envío:
 * mientras el lado nativo confirma que recibe, la capa web sigue mandando, y la
 * MISMA lectura puede llegar suelta (web) y dentro de un lote (nativo). Las dos
 * la sellan con el formato exacto `Y-m-d\TH:i:s.v\Z`.
 */
it('la misma lectura por los dos caminos queda guardada una sola vez', function () {
    Feature::activate('rastro-nativo-de-terreno');

    $punto = [
        'latitud' => -34.0672345,
        'longitud' => -70.7271987,
        'capturado_en' => now()->subMinutes(5)->utc()->format('Y-m-d\TH:i:s.v\Z'),
    ];

    $this->postJson('/api/patrullero/ubicacion', $punto)->assertOk();

    $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [$punto + ['bateria' => 57]]])
        ->assertOk()
        ->assertExactJson(['aceptados' => 1, 'rechazados' => 0]);

    // Y el reintento del mismo lote (el teléfono no supo si llegó) tampoco duplica.
    $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [$punto + ['bateria' => 57]]])->assertOk();

    expect(PosicionVehiculo::query()->count())->toBe(1);
});
```

Verificación:
```
bash "$S/verificar.sh" rastro-nativo-traspaso 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/InterruptorDeRastroNativoTest.php'
bash "$S/verificar.sh" rastro-nativo-traspaso 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/InterruptorDeRastroNativoTest.php tests/Feature/ContratoDeTiposDeTerrenoTest.php tests/Feature/InterruptoresDeFeaturesTest.php tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/InterruptorDeGrabacionTest.php'
bash "$S/verificar.sh" rastro-nativo-traspaso 1 'npx tsc --noEmit'
bash "$S/verificar.sh" rastro-nativo-traspaso 1 './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" rastro-nativo-traspaso 1 './vendor/bin/pint --test'
```

Commit: `feat(terreno): interruptor rastro-nativo-de-terreno, apagado, que le dice al teléfono quién sube el rastro`

## Tarea 2

**La capa web cede el envío al lado nativo sólo cuando confirma que recibe; un solo dueño a la vez.**

Archivos: nuevos `resources/app-terreno/rastro-nativo.js`, `resources/app-terreno/rastro-nativo.d.ts`, `resources/app-terreno/rastro-nativo.test.ts`, `resources/app-terreno/terreno-nativo-rastro-nativo.test.ts`; modificados `resources/app-terreno/terreno-nativo.js`, `resources/app-terreno/terreno-nativo.d.ts`, `resources/app-terreno/arranque-nativo.ts`, `resources/app-terreno/turno.ts`, `resources/app-terreno/turno-usado.fixture.ts`, `resources/app-terreno/arranque-nativo-gps.test.ts`.

Implementación de referencia: esas rutas en `REF/web.patch` (todo menos `tipos.ts`, que ya entró en la Tarea 1, y `ui/`, que es la Tarea 3).

Por qué así (restricciones comprobadas en el prototipo):
- El módulo nuevo es `.js` con su `.d.ts`, como `api.js`: `node --test tests/js/*.test.js` importa módulos de esta carpeta con Node, que no carga `.ts`.
- `arranque-nativo.ts` NO importa nada nuevo de `./terreno-nativo.js` (sólo un `import type`): decenas de archivos de prueba reemplazan ese módulo entero con una lista cerrada de funciones (`vi.mock('./terreno-nativo.js', …)`), y un símbolo nuevo los rompe. Lo que el arranque necesita saber viaja por el callback que ya existe (`alReportar`) y por un segundo argumento de `iniciarGpsDeFondo`.
- `turno.ts` tampoco importa nada nuevo: sólo le pasa un argumento a `arrancarGpsDelTurno`.

Reglas:
1. `rastro-nativo.js` (archivo completo):

```js
import { registerPlugin } from '@capacitor/core';

/**
 * El contrato con el plugin propio `RastroNativo` (`RastroNativoPlugin.java`).
 *
 * El plugin del GPS entrega cada lectura al JavaScript, pero con la pantalla
 * apagada el WebView no la envía a tiempo. `RastroNativo` recibe la MISMA
 * lectura dentro del lado nativo, la guarda cifrada y la sube por lotes sin
 * pasar por acá. Este archivo decide QUIÉN es el dueño del envío:
 *
 * - Apagado en el servidor, o sin el plugin (APK anterior, navegador): la web,
 *   como siempre.
 * - Encendido: la web sigue enviando hasta que el lado nativo CONFIRMA que
 *   recibe lecturas; desde ahí la web se calla. El punto que salga por los dos
 *   caminos en ese traslape no se duplica: el servidor guarda una fila por
 *   lectura (`PosicionVehiculo::LECTURA_UNICA`).
 * - Si el lado nativo no confirma tras `LECTURAS_PARA_CONFIRMAR` lecturas (el
 *   plugin del GPS cambió por dentro), se desiste y la web sigue de dueña.
 *
 * Ninguna función de acá lanza: un fallo del puente nunca le cuesta el rastro
 * a la patrulla. Y por acá no cruza ninguna coordenada, sólo contadores.
 */
const RastroNativo = registerPlugin('RastroNativo');

/** Cuántas lecturas ve pasar la web sin que el lado nativo confirme, antes de desistir. */
export const LECTURAS_PARA_CONFIRMAR = 10;

const ESTADOS = ['activo', 'detenido', 'sesion_vencida', 'sin_turno'];

/** El lado nativo aceptó `iniciar()` en este turno. */
let iniciado = false;

/** El lado nativo confirmó que recibe lecturas: la web ya no envía. */
let confirmado = false;

let lecturasSinConfirmar = 0;
let escucha = null;
let avisoDeCambio = null;

/**
 * Lo que el plugin dice de sí mismo, ya comprobado, o `null` si no se entiende.
 *
 * @param {unknown} valor
 * @returns {import('./rastro-nativo.js').InformeDelRastroNativo|null}
 */
export function interpretarInforme(valor) {
    if (typeof valor !== 'object' || valor === null) {
        return null;
    }

    const crudo = /** @type {Record<string, unknown>} */ (valor);

    if (! ESTADOS.includes(/** @type {string} */ (crudo.estado))) {
        return null;
    }

    const entero = (campo) => (Number.isInteger(crudo[campo]) && /** @type {number} */ (crudo[campo]) >= 0 ? crudo[campo] : 0);

    return {
        estado: crudo.estado,
        pendientes: entero('pendientes'),
        recibidos: entero('recibidos'),
        entregados: entero('entregados'),
        rechazados: entero('rechazados'),
        descartados: entero('descartados'),
        ultimoEnvioEn: entero('ultimoEnvioEn'),
    };
}

/**
 * Le pide al lado nativo que suba el rastro de este turno.
 *
 * El token no viaja por acá: el plugin lo lee del almacén de la app en cada
 * envío. Devuelve si el lado nativo aceptó; `false` deja a la web de dueña.
 *
 * @param {{ servidor: string, version: string, turno: number, alCambiar?: (informe: import('./rastro-nativo.js').InformeDelRastroNativo) => void }} opciones
 * @returns {Promise<boolean>}
 */
export async function iniciarRastroNativo({ servidor, version, turno, alCambiar }) {
    iniciado = false;
    confirmado = false;
    lecturasSinConfirmar = 0;
    avisoDeCambio = alCambiar ?? null;

    try {
        const informe = interpretarInforme(await RastroNativo.iniciar({ servidor, version, ambito: String(turno) }));

        if (informe?.estado !== 'activo') {
            return false;
        }

        if (escucha === null) {
            escucha = await RastroNativo.addListener('cambio', (crudo) => {
                const cambio = interpretarInforme(crudo);

                if (cambio !== null) {
                    avisoDeCambio?.(cambio);
                }
            });
        }

        iniciado = true;

        return true;
    } catch {
        // Sin el plugin (un APK anterior), sin token o con una dirección que el
        // lado nativo no acepta: la web sigue enviando como siempre.
        return false;
    }
}

/**
 * Si el lado nativo se hace cargo de esta lectura (y la web NO debe enviarla).
 *
 * Lo llama el oyente del GPS en cada punto. Mientras no haya confirmación la
 * respuesta es `false`: la web envía igual, y el servidor absorbe el duplicado.
 *
 * @returns {Promise<{ seHaceCargo: boolean, pendientes: number|undefined }>}
 */
export async function consultarRastroNativo() {
    if (! iniciado) {
        return { seHaceCargo: false, pendientes: undefined };
    }

    const informe = await informeDelRastroNativo();

    if (confirmado) {
        return { seHaceCargo: true, pendientes: informe?.pendientes };
    }

    if (informe?.estado === 'activo' && informe.recibidos > 0) {
        confirmado = true;

        return { seHaceCargo: true, pendientes: informe.pendientes };
    }

    lecturasSinConfirmar++;

    if (lecturasSinConfirmar >= LECTURAS_PARA_CONFIRMAR) {
        // El lado nativo no ve las lecturas: se desiste por este turno. Sin
        // coordenadas en el aviso (Ley 21.719).
        console.error('El rastro nativo no recibe lecturas del GPS: sigue enviando la capa web.');
        await detenerRastroNativo(false);
    }

    return { seHaceCargo: false, pendientes: undefined };
}

/** Si la web debe callarse porque el lado nativo ya confirmó que envía. */
export function rastroNativoConfirmado() {
    return iniciado && confirmado;
}

/**
 * Detiene la subida nativa. Con `borrar` (cierre de sesión) destruye la cola y
 * su clave; sin él (interruptor apagado en caliente) primero intenta sacar lo
 * pendiente.
 *
 * @param {boolean} borrar
 */
export async function detenerRastroNativo(borrar) {
    const estabaIniciado = iniciado;

    iniciado = false;
    confirmado = false;
    lecturasSinConfirmar = 0;

    try {
        if (! borrar && estabaIniciado) {
            await RastroNativo.enviarYa();
        }
    } catch {
        // Lo que no salió queda cifrado en el teléfono hasta el cierre de sesión.
    }

    try {
        await RastroNativo.detener({ borrar });
    } catch {
        // Sin el plugin no hay nada que detener.
    }
}

/** @returns {Promise<import('./rastro-nativo.js').InformeDelRastroNativo|null>} */
export async function informeDelRastroNativo() {
    try {
        return interpretarInforme(await RastroNativo.estado());
    } catch {
        return null;
    }
}

/** Adelanta el envío nativo (pánico, cambio de estado). No espera ni lanza. */
export function adelantarRastroNativo() {
    if (! iniciado) {
        return;
    }

    try {
        Promise.resolve(RastroNativo.enviarYa()).catch(() => {});
    } catch {
        // Sin el plugin no hay nada que adelantar.
    }
}
```

2. `rastro-nativo.d.ts` (archivo completo):

```ts
/** Tipos de `rastro-nativo.js`: el contrato con el plugin propio `RastroNativo`. */

export type EstadoDelRastroNativo = 'activo' | 'detenido' | 'sesion_vencida' | 'sin_turno';

/** Lo que el plugin informa: sólo el estado y contadores, nunca coordenadas. */
export interface InformeDelRastroNativo {
    estado: EstadoDelRastroNativo;
    /** Puntos guardados en el teléfono que todavía no llegan a la central. */
    pendientes: number;
    recibidos: number;
    entregados: number;
    rechazados: number;
    descartados: number;
    /** Cuándo llegó a la central el último lote (ms), o 0. */
    ultimoEnvioEn: number;
}

export declare const LECTURAS_PARA_CONFIRMAR: number;

export declare function interpretarInforme(valor: unknown): InformeDelRastroNativo | null;

export declare function iniciarRastroNativo(opciones: {
    servidor: string;
    version: string;
    turno: number;
    alCambiar?: (informe: InformeDelRastroNativo) => void;
}): Promise<boolean>;

export declare function consultarRastroNativo(): Promise<{ seHaceCargo: boolean; pendientes: number | undefined }>;

export declare function rastroNativoConfirmado(): boolean;

export declare function detenerRastroNativo(borrar: boolean): Promise<void>;

export declare function informeDelRastroNativo(): Promise<InformeDelRastroNativo | null>;

export declare function adelantarRastroNativo(): void;
```

3. `terreno-nativo.js` y `terreno-nativo.d.ts` (sobre el estado que deja `posiciones-por-lote`):

```diff
diff --git a/resources/app-terreno/terreno-nativo.js b/resources/app-terreno/terreno-nativo.js
--- a/resources/app-terreno/terreno-nativo.js
+++ b/resources/app-terreno/terreno-nativo.js
@@ -4,7 +4,8 @@
 import { Haptics, ImpactStyle, NotificationType } from '@capacitor/haptics';
 import { Camera, CameraResultType, CameraSource } from '@capacitor/camera';
 import { App } from '@capacitor/app';
-import { alAccionEntregada, encolar, esperaDelServidorMs, generacionDeSesion, pedir, rastroAtascado, sePuedeReintentar, vaciarCola } from './api.js';
+import { alAccionEntregada, cabecerasDeVersion, encolar, esperaDelServidorMs, generacionDeSesion, pedir, rastroAtascado, sePuedeReintentar, servidor, vaciarCola } from './api.js';
+import { adelantarRastroNativo, consultarRastroNativo, detenerRastroNativo, iniciarRastroNativo } from './rastro-nativo.js';
 
 /**
  * Lo que la app hace y la PWA no puede: seguir reportando con la pantalla
@@ -87,8 +88,14 @@
  * horas. Android exige una notificación permanente para permitirlo, y eso está
  * bien: la persona tiene que ver que su posición se está enviando.
  */
-export async function iniciarGpsDeFondo(alReportar) {
-    if (! esNativo() || vigilancia !== null) {
+export async function iniciarGpsDeFondo(alReportar, opciones = {}) {
+    if (! esNativo()) {
+        return;
+    }
+
+    await ajustarRastroNativo(opciones, alReportar);
+
+    if (vigilancia !== null) {
         return;
     }
 
@@ -113,8 +120,19 @@
                 return;
             }
 
-            await reportarUbicacion(posicion.latitude, posicion.longitude, posicion.time);
-            alReportar?.({ latitud: posicion.latitude, longitud: posicion.longitude });
+            // UN SOLO DUEÑO DEL ENVÍO: si el lado nativo ya confirmó que sube el
+            // rastro, la web no lo manda ni lo encola (`rastro-nativo.js`).
+            const nativo = await consultarRastroNativo();
+
+            if (! nativo.seHaceCargo) {
+                await reportarUbicacion(posicion.latitude, posicion.longitude, posicion.time);
+            }
+
+            alReportar?.({
+                latitud: posicion.latitude,
+                longitud: posicion.longitude,
+                ...(nativo.pendientes === undefined ? {} : { rastroPendiente: nativo.pendientes }),
+            });
         },
     );
 
@@ -180,8 +198,59 @@
     await BackgroundGeolocation.openSettings();
 }
 
+/**
+ * A qué turno le sube el rastro el lado nativo, o `null` si el dueño es la web.
+ * `undefined`: todavía no se decidió en esta vida del módulo.
+ */
+let turnoDelRastroNativo;
+
+/**
+ * Enciende, cambia de turno o apaga la subida nativa del rastro según lo que
+ * dijo el servidor (`patrulla.rastro_nativo`). Idempotente: `cargarTurno()` lo
+ * pide en cada relectura.
+ */
+async function ajustarRastroNativo(opciones, alReportar) {
+    const turno = opciones?.rastroNativo === true && Number.isInteger(opciones.turno) ? opciones.turno : null;
+
+    if (turno === turnoDelRastroNativo) {
+        return;
+    }
+
+    const anterior = turnoDelRastroNativo;
+    turnoDelRastroNativo = turno;
+
+    if (turno === null) {
+        // Apagado desde el servidor (o nunca encendido): vuelve el camino web.
+        if (anterior !== undefined && anterior !== null) {
+            await detenerRastroNativo(false);
+        }
+
+        return;
+    }
+
+    const version = cabecerasDeVersion()['X-Terreno-Version'] ?? '';
+
+    await iniciarRastroNativo({
+        servidor: await servidor(),
+        version,
+        turno,
+        // El lado nativo dejó de enviar por algo que la web tiene que ver (token
+        // revocado, turno cerrado): quien escucha relee el turno.
+        alCambiar: (informe) => {
+            if (informe.estado !== 'activo') {
+                alReportar?.({ rastroDetenido: informe.estado });
+            }
+        },
+    });
+}
+
 export async function detenerGpsDeFondo() {
     detenciones++;
+
+    // Cierre de sesión: la cola nativa y su clave se destruyen SIEMPRE, haya o no
+    // vigilante en esta vida del módulo (pudo quedar de un proceso anterior).
+    turnoDelRastroNativo = undefined;
+    await detenerRastroNativo(true);
 
     // El turno siguiente arranca con la ventana abierta: su primer punto sale directo.
     ultimoEnvioDelRastro = 0;
@@ -332,6 +401,7 @@
 /** Adelanta el envío del rastro acumulado: tras un pánico o una acción que la sala deba ver ya. */
 export function enviarRastroYa() {
     pedirVaciado?.(true);
+    adelantarRastroNativo();
 }
 
 /**
diff --git a/resources/app-terreno/terreno-nativo.d.ts b/resources/app-terreno/terreno-nativo.d.ts
--- a/resources/app-terreno/terreno-nativo.d.ts
+++ b/resources/app-terreno/terreno-nativo.d.ts
@@ -17,6 +17,16 @@
     latitud?: number;
     longitud?: number;
     error?: 'sin-permiso' | 'error';
+    /** Puntos que el lado nativo guarda sin enviar; sólo con el rastro nativo activo. */
+    rastroPendiente?: number;
+    /** El lado nativo dejó de enviar (token revocado o turno cerrado): hay que releer el turno. */
+    rastroDetenido?: 'detenido' | 'sesion_vencida' | 'sin_turno';
+}
+
+/** Lo que el servidor dijo del rastro en `GET turno` (`patrulla.rastro_nativo`) y de qué turno. */
+export interface OpcionesDelGps {
+    rastroNativo?: boolean;
+    turno?: number;
 }
 
 /** Lo mínimo del incidente que el aviso nativo necesita. */
@@ -44,6 +54,7 @@
 
 export declare function iniciarGpsDeFondo(
     alReportar?: (estado: ReporteDeUbicacion) => void | Promise<void>,
+    opciones?: OpcionesDelGps,
 ): Promise<void>;
 
 export declare function permisoDeUbicacionDeFondo(): Promise<PermisoDeUbicacion>;
```

   En resumen: `iniciarGpsDeFondo(alReportar, opciones = {})` ajusta el rastro nativo ANTES de la guarda del vigilante (así una relectura del turno puede encenderlo, cambiarlo de turno o apagarlo con el GPS ya andando); el oyente del GPS pregunta `consultarRastroNativo()` y sólo llama a `reportarUbicacion()` si el lado nativo no se hace cargo; `detenerGpsDeFondo()` (que sólo llama `salir()`) destruye SIEMPRE la cola nativa; `enviarRastroYa()` adelanta también el envío nativo.

4. `arranque-nativo.ts`:

```diff
diff --git a/resources/app-terreno/arranque-nativo.ts b/resources/app-terreno/arranque-nativo.ts
--- a/resources/app-terreno/arranque-nativo.ts
+++ b/resources/app-terreno/arranque-nativo.ts
@@ -36,6 +36,7 @@
 import { alCambiarEnVivo, estadoEnVivo } from './estado-en-vivo.js';
 import { alReconectar } from './tiempo-real.js';
 import { accionesDelTurno, leerEstado } from './turno.js';
+import type { OpcionesDelGps } from './terreno-nativo.js';
 
 /**
  * Cada cuánto se revalida que la central conteste (sondeo adaptativo).
@@ -54,6 +55,9 @@
 let arrancado = false;
 let esperaProgramada: number | null = null;
 let gpsArrancado = false;
+
+/** Con qué se arrancó el GPS: quién sube el rastro y, si es el lado nativo, de qué turno. */
+let firmaDelGps = '';
 let reloj: ReturnType<typeof setTimeout> | null = null;
 let enPrimerPlano = true;
 
@@ -210,14 +214,36 @@
  * y otra vez. (`iniciarGpsDeFondo()` también se protege por dentro; la guarda de
  * acá no se apoya en la de allá.)
  */
-export async function arrancarGpsDelTurno(): Promise<void> {
-    if (gpsArrancado) {
+export async function arrancarGpsDelTurno(opciones: OpcionesDelGps = {}): Promise<void> {
+    // Con el rastro nativo, el turno forma parte de la firma: otro turno es otra
+    // cola en el teléfono. Con el camino web la firma no cambia nunca, igual que antes.
+    const firma = opciones.rastroNativo === true ? `nativo:${opciones.turno ?? 0}` : 'web';
+
+    if (gpsArrancado && firma === firmaDelGps) {
         return;
     }
 
     gpsArrancado = true;
+    firmaDelGps = firma;
+
+    if (opciones.rastroNativo !== true) {
+        accionesDelTurno.anotarRastroNativo(0);
+    }
 
     await iniciarGpsDeFondo(async (reporte) => {
+        // El lado nativo dejó de enviar (token revocado o turno cerrado): se
+        // relee el turno, que es el camino que ya sabe cerrar la sesión o
+        // mostrar «sin turno».
+        if (reporte.rastroDetenido !== undefined) {
+            void accionesDelTurno.cargarTurno();
+
+            return;
+        }
+
+        if (reporte.rastroPendiente !== undefined) {
+            accionesDelTurno.anotarRastroNativo(reporte.rastroPendiente);
+        }
+
         // `reportarUbicacion()` ya mandó el punto al servidor cuando llega acá: la
         // ruta al incidente se calcula desde esa posición, así que es el momento
         // de decidir si hay que repedirla.
@@ -231,7 +257,7 @@
             permisoDeFondo: await permisoDeUbicacionDeFondo(),
             errorDelGps: reporte.error ?? null,
         });
-    });
+    }, opciones);
 
     accionesDelTurno.anotarPermisos({
         permisoDeFondo: await permisoDeUbicacionDeFondo(),
@@ -251,6 +277,7 @@
  */
 export function marcarGpsDetenido(): void {
     gpsArrancado = false;
+    firmaDelGps = '';
 }
 
 /** Sólo para las pruebas: permite volver a arrancar desde cero. */
```

5. `turno.ts` (campo del store, su valor inicial, su vaciado en `salir()`, la acción y el argumento de `arrancarGpsDelTurno`) y `turno-usado.fixture.ts` (lo exige `turno-salir-candado.test.ts`: todo campo de `estadoInicial` tiene que venir «usado» en esa muestra):

```diff
diff --git a/resources/app-terreno/turno.ts b/resources/app-terreno/turno.ts
--- a/resources/app-terreno/turno.ts
+++ b/resources/app-terreno/turno.ts
@@ -192,6 +192,8 @@
      * ruta y mismo cuerpo— la hace `yaEstaEncolada()` releyendo la cola.
      */
     rutasEncoladas: string[];
+    /** Puntos del rastro que el lado nativo guarda sin enviar (`RastroNativo`). Sólo un número. */
+    rastroNativoPendiente: number;
     permisoDeFondo: PermisoDeUbicacion;
     permisoDeAvisos: PermisoDeAvisos;
     errorDelGps: string | null;
@@ -490,6 +492,7 @@
     conexion: { clave: 'en-linea', texto: 'En línea', color: 'verde' },
     pendientes: 0,
     rutasEncoladas: [],
+    rastroNativoPendiente: 0,
     permisoDeFondo: 'desconocido',
     permisoDeAvisos: 'desconocido',
     errorDelGps: null,
@@ -2397,7 +2400,7 @@
             // Encender el GPS o suscribirse al canal de quien ya salió es
             // reportar la posición de un aparato sin sesión.
             if (datos.patrulla !== null && !salioDesde(generacion)) {
-                await arrancarGpsDelTurno();
+                await arrancarGpsDelTurno({ rastroNativo: datos.patrulla.rastro_nativo === true, turno: datos.patrulla.id });
 
                 if (salioDesde(generacion)) {
                     return;
@@ -3547,6 +3550,7 @@
             // la tarjeta del incidente, acciones «esperando señal» de otro.
             pendientes: 0,
             rutasEncoladas: [],
+            rastroNativoPendiente: 0,
             grabacionHabilitada: false,
             soporteDeGrabacion: 'desconocido',
             permisoDeMicrofono: 'desconocido',
@@ -4187,6 +4191,13 @@
     /** Lo que el arranque nativo revalidó: los permisos se cambian fuera de la app. */
     anotarPermisos(cambios: Partial<Pick<EstadoDeTerreno, 'permisoDeFondo' | 'permisoDeAvisos' | 'errorDelGps'>>): void {
         escribir(cambios);
+    },
+
+    /** Cuántos puntos guarda el lado nativo sin enviar: lo anota el arranque nativo con cada reporte del GPS. */
+    anotarRastroNativo(pendientes: number): void {
+        if (estado.rastroNativoPendiente !== pendientes) {
+            escribir({ rastroNativoPendiente: pendientes });
+        }
     },
 
     /**
diff --git a/resources/app-terreno/turno-usado.fixture.ts b/resources/app-terreno/turno-usado.fixture.ts
--- a/resources/app-terreno/turno-usado.fixture.ts
+++ b/resources/app-terreno/turno-usado.fixture.ts
@@ -41,6 +41,7 @@
     turnoEscuchado: 5,
     pendientes: 3,
     rutasEncoladas: ['incidentes/1/aceptar', 'rondas/cerrar', 'ubicacion'],
+    rastroNativoPendiente: 12,
     permisoDeFondo: 'concedido',
     permisoDeAvisos: 'denegado',
     errorDelGps: 'El GPS no responde',
```

6. Nada de coordenadas en `console.*`. La cola de ACCIONES (pánico, cierres, fotos) y lo que ya hubiera de rastro en la cola web los sigue vaciando la web: sólo deja de enviar y de encolar los puntos NUEVOS.

Tests de aceptación.

`resources/app-terreno/rastro-nativo.test.ts` (archivo completo; 14 tests):

```ts
/**
 * @vitest-environment node
 *
 * EL CONTRATO CON EL PLUGIN `RastroNativo` Y QUIÉN ES EL DUEÑO DEL ENVÍO.
 *
 * El lado nativo sube el rastro sin pasar por el WebView. La web sigue
 * enviando hasta que el lado nativo CONFIRMA que recibe lecturas; desde ahí se
 * calla. Si el plugin no existe (APK anterior), rechaza o nunca confirma, la web
 * sigue de dueña. Ninguna función lanza.
 */
import { beforeEach, describe, expect, it, vi } from 'vitest';

const nativo = vi.hoisted(() => ({
    iniciar: vi.fn(),
    detener: vi.fn(),
    estado: vi.fn(),
    enviarYa: vi.fn(),
    addListener: vi.fn(),
    alCambio: null as null | ((informe: unknown) => void),
}));

vi.mock('@capacitor/core', () => ({
    registerPlugin: (nombre: string) => (nombre === 'RastroNativo' ? nativo : {}),
}));

const {
    LECTURAS_PARA_CONFIRMAR,
    adelantarRastroNativo,
    consultarRastroNativo,
    detenerRastroNativo,
    informeDelRastroNativo,
    iniciarRastroNativo,
    interpretarInforme,
    rastroNativoConfirmado,
} = await import('./rastro-nativo.js');

const informe = (cambios: Record<string, unknown> = {}) => ({
    estado: 'activo',
    pendientes: 0,
    recibidos: 0,
    entregados: 0,
    rechazados: 0,
    descartados: 0,
    ultimoEnvioEn: 0,
    ...cambios,
});

const OPCIONES = { servidor: 'https://seguridad.municipalidadgraneros.cl', version: '10305', turno: 42 };

beforeEach(async () => {
    for (const doble of [nativo.iniciar, nativo.detener, nativo.estado, nativo.enviarYa, nativo.addListener]) {
        doble.mockReset();
    }

    nativo.iniciar.mockResolvedValue(informe());
    nativo.detener.mockResolvedValue(informe({ estado: 'detenido' }));
    nativo.estado.mockResolvedValue(informe());
    nativo.enviarYa.mockResolvedValue(informe());
    nativo.addListener.mockImplementation(async (_evento: string, oyente: (informe: unknown) => void) => {
        nativo.alCambio = oyente;

        return { remove: async () => {} };
    });

    await detenerRastroNativo(true);
    nativo.detener.mockClear();
});

describe('iniciar el rastro nativo', () => {
    it('manda el servidor, la versión y el turno, y NUNCA el token', async () => {
        expect(await iniciarRastroNativo(OPCIONES)).toBe(true);

        expect(nativo.iniciar).toHaveBeenCalledTimes(1);
        expect(nativo.iniciar).toHaveBeenCalledWith({
            servidor: 'https://seguridad.municipalidadgraneros.cl',
            version: '10305',
            ambito: '42',
        });
        expect(JSON.stringify(nativo.iniciar.mock.calls[0])).not.toMatch(/token|bearer/i);
    });

    it('sin el plugin (un APK anterior) la web sigue de dueña y nada lanza', async () => {
        nativo.iniciar.mockRejectedValue(new Error('"RastroNativo" plugin is not implemented on android'));

        expect(await iniciarRastroNativo(OPCIONES)).toBe(false);
        expect((await consultarRastroNativo()).seHaceCargo).toBe(false);
        expect(rastroNativoConfirmado()).toBe(false);
    });

    it('si el lado nativo rechaza el servidor o no tiene token, la web sigue de dueña', async () => {
        nativo.iniciar.mockRejectedValue(Object.assign(new Error('No hay sesión con la que enviar el rastro.'), { code: 'sin_token' }));

        expect(await iniciarRastroNativo(OPCIONES)).toBe(false);
        expect((await consultarRastroNativo()).seHaceCargo).toBe(false);
    });

    it('una respuesta que no se entiende no deja al lado nativo de dueño', async () => {
        nativo.iniciar.mockResolvedValue({ estado: 'quien-sabe' });

        expect(await iniciarRastroNativo(OPCIONES)).toBe(false);
    });
});

describe('quién envía cada lectura', () => {
    it('hasta que el lado nativo confirma que recibe, la web sigue enviando', async () => {
        await iniciarRastroNativo(OPCIONES);

        nativo.estado.mockResolvedValue(informe({ recibidos: 0 }));
        expect(await consultarRastroNativo()).toEqual({ seHaceCargo: false, pendientes: undefined });
        expect(rastroNativoConfirmado()).toBe(false);

        nativo.estado.mockResolvedValue(informe({ recibidos: 2, pendientes: 1 }));
        expect(await consultarRastroNativo()).toEqual({ seHaceCargo: true, pendientes: 1 });
        expect(rastroNativoConfirmado()).toBe(true);

        // Ya confirmado, la web se calla aunque el plugin tarde en contestar.
        nativo.estado.mockRejectedValue(new Error('puente ocupado'));
        expect(await consultarRastroNativo()).toEqual({ seHaceCargo: true, pendientes: undefined });
    });

    it('si el lado nativo nunca confirma, se desiste: se detiene SIN borrar y la web queda de dueña', async () => {
        const consola = vi.spyOn(console, 'error').mockImplementation(() => {});

        await iniciarRastroNativo(OPCIONES);

        for (let n = 0; n < LECTURAS_PARA_CONFIRMAR; n++) {
            expect((await consultarRastroNativo()).seHaceCargo).toBe(false);
        }

        expect(nativo.detener).toHaveBeenCalledWith({ borrar: false });
        expect(rastroNativoConfirmado()).toBe(false);

        // Y deja de preguntarle al plugin en cada punto.
        nativo.estado.mockClear();
        expect((await consultarRastroNativo()).seHaceCargo).toBe(false);
        expect(nativo.estado).not.toHaveBeenCalled();

        // El aviso no lleva coordenadas (Ley 21.719).
        expect(JSON.stringify(consola.mock.calls)).not.toMatch(/-?\d{2}\.\d{3,}/);
        consola.mockRestore();
    });

    it('sin haber iniciado no se le pregunta nada al plugin', async () => {
        expect(await consultarRastroNativo()).toEqual({ seHaceCargo: false, pendientes: undefined });
        expect(nativo.estado).not.toHaveBeenCalled();
    });
});

describe('detener y adelantar', () => {
    it('al cerrar sesión borra la cola nativa, también si nunca se inició en esta vida de la app', async () => {
        await detenerRastroNativo(true);

        expect(nativo.detener).toHaveBeenCalledWith({ borrar: true });
        expect(nativo.enviarYa).not.toHaveBeenCalled();
    });

    it('al apagarse el interruptor primero intenta sacar lo pendiente y no borra', async () => {
        await iniciarRastroNativo(OPCIONES);
        await detenerRastroNativo(false);

        expect(nativo.enviarYa).toHaveBeenCalledTimes(1);
        expect(nativo.detener).toHaveBeenCalledWith({ borrar: false });
        expect(nativo.enviarYa.mock.invocationCallOrder[0]).toBeLessThan(nativo.detener.mock.invocationCallOrder[0] as number);
        expect((await consultarRastroNativo()).seHaceCargo).toBe(false);
    });

    it('detener nunca lanza, aunque el plugin no exista', async () => {
        nativo.detener.mockRejectedValue(new Error('not implemented'));
        nativo.enviarYa.mockRejectedValue(new Error('not implemented'));

        await expect(detenerRastroNativo(true)).resolves.toBeUndefined();
        await expect(detenerRastroNativo(false)).resolves.toBeUndefined();
    });

    it('adelantar el envío sólo le habla al plugin si está iniciado, y nunca lanza', async () => {
        adelantarRastroNativo();
        expect(nativo.enviarYa).not.toHaveBeenCalled();

        await iniciarRastroNativo(OPCIONES);
        nativo.enviarYa.mockRejectedValue(new Error('sin red'));

        expect(() => adelantarRastroNativo()).not.toThrow();
        expect(nativo.enviarYa).toHaveBeenCalledTimes(1);
    });
});

describe('lo que el plugin informa', () => {
    it('el cambio de estado llega a quien escucha, ya comprobado', async () => {
        const cambios: unknown[] = [];

        await iniciarRastroNativo({ ...OPCIONES, alCambiar: (cambio) => cambios.push(cambio) });

        nativo.alCambio?.(informe({ estado: 'sesion_vencida', pendientes: 7 }));
        nativo.alCambio?.({ estado: 'otra-cosa' });
        nativo.alCambio?.(null);

        expect(cambios).toEqual([informe({ estado: 'sesion_vencida', pendientes: 7 })]);
    });

    it('interpretarInforme sólo deja pasar estados conocidos y contadores enteros no negativos', () => {
        expect(interpretarInforme(informe({ pendientes: 12 }))?.pendientes).toBe(12);
        expect(interpretarInforme(informe({ pendientes: -3, recibidos: 'muchos', entregados: 1.5 }))).toEqual(informe());
        expect(interpretarInforme({ estado: 'activo', latitud: -34.06, longitud: -70.72 })).toEqual(informe());
        expect(interpretarInforme({ estado: 'encendido' })).toBeNull();
        expect(interpretarInforme('activo')).toBeNull();
        expect(interpretarInforme(undefined)).toBeNull();
    });

    it('informeDelRastroNativo devuelve null si el puente falla', async () => {
        nativo.estado.mockRejectedValue(new Error('not implemented'));

        expect(await informeDelRastroNativo()).toBeNull();
    });
});
```

`resources/app-terreno/terreno-nativo-rastro-nativo.test.ts` (archivo completo; 10 tests):

```ts
/**
 * @vitest-environment node
 *
 * UN SOLO DUEÑO DEL ENVÍO DEL RASTRO.
 *
 * Con `patrulla.rastro_nativo` encendido y el plugin `RastroNativo` en el APK,
 * el lado nativo sube el rastro y la web NO manda ni encola posiciones: si lo
 * hiciera, cada punto saldría dos veces. Apagado, o sin el plugin, todo sigue
 * como antes. Mismo arnés que `terreno-nativo-por-lote.test.ts`.
 */
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';

const nativo = vi.hoisted(() => ({
    alPosicion: null as null | ((posicion: unknown, error?: unknown) => Promise<void>),
    alCambio: null as null | ((informe: unknown) => void),
    recibidos: 0,
    pendientes: 0,
    iniciar: [] as unknown[],
    detener: [] as unknown[],
    enviarYa: 0,
    tieneElPlugin: true,
}));

vi.mock('@capacitor/core', () => {
    const informe = (estado = 'activo') => ({
        estado,
        pendientes: nativo.pendientes,
        recibidos: nativo.recibidos,
        entregados: 0,
        rechazados: 0,
        descartados: 0,
        ultimoEnvioEn: 0,
    });

    const sinPlugin = (): never => {
        throw new Error('"RastroNativo" plugin is not implemented on android');
    };

    return {
        registerPlugin: (nombre: string) => {
            if (nombre === 'BackgroundGeolocation') {
                return {
                    addWatcher: async (_opciones: unknown, alPosicion: (posicion: unknown, error?: unknown) => Promise<void>) => {
                        nativo.alPosicion = alPosicion;

                        return 'vigilante-1';
                    },
                    removeWatcher: async () => {},
                    openSettings: async () => {},
                };
            }

            if (nombre === 'RastroNativo') {
                return {
                    iniciar: async (opciones: unknown) => {
                        if (! nativo.tieneElPlugin) {
                            sinPlugin();
                        }

                        nativo.iniciar.push(opciones);

                        return informe();
                    },
                    detener: async (opciones: unknown) => {
                        if (! nativo.tieneElPlugin) {
                            sinPlugin();
                        }

                        nativo.detener.push(opciones);

                        return informe('detenido');
                    },
                    estado: async () => (nativo.tieneElPlugin ? informe() : sinPlugin()),
                    enviarYa: async () => {
                        if (! nativo.tieneElPlugin) {
                            sinPlugin();
                        }

                        nativo.enviarYa += 1;

                        return informe();
                    },
                    addListener: async (_evento: string, oyente: (informe: unknown) => void) => {
                        nativo.alCambio = oyente;

                        return { remove: async () => {} };
                    },
                };
            }

            return {};
        },
    };
});
vi.mock('@capacitor/local-notifications', () => ({ LocalNotifications: {} }));
vi.mock('@capacitor/network', () => ({
    Network: { addListener: async () => ({ remove: async () => {} }), getStatus: async () => ({ connected: true }) },
}));
vi.mock('@capacitor/haptics', () => ({ Haptics: {}, ImpactStyle: {}, NotificationType: {} }));
vi.mock('@capacitor/camera', () => ({ Camera: {}, CameraResultType: {}, CameraSource: {} }));
vi.mock('@capacitor/app', () => ({ App: { addListener: async () => ({ remove: async () => {} }) } }));

class AlmacenDePrueba {
    #datos = new Map<string, string>();

    getItem(clave: string): string | null {
        return this.#datos.has(clave) ? (this.#datos.get(clave) as string) : null;
    }

    setItem(clave: string, valor: string): void {
        this.#datos.set(clave, String(valor));
    }

    removeItem(clave: string): void {
        this.#datos.delete(clave);
    }
}

function ventanaNueva(): void {
    (globalThis as Record<string, unknown>).window = {
        localStorage: new AlmacenDePrueba(),
        Capacitor: { isNativePlatform: () => true },
        addEventListener(): void {},
        removeEventListener(): void {},
    };
}

ventanaNueva();

if (globalThis.navigator === undefined) {
    Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
}

const { guardarServidor, guardarToken, leerCola, olvidarCola, olvidarEsperas } = await import('./api.js');
const { detenerGpsDeFondo, enviarRastroYa, iniciarGpsDeFondo } = await import('./terreno-nativo.js');

const pedidos: string[] = [];

function servidorFalso(): void {
    pedidos.length = 0;

    (globalThis as Record<string, unknown>).fetch = async (url: string) => {
        pedidos.push(String(url).replace(/^.*\/api\/patrullero\//, ''));

        return { ok: true, status: 200, headers: { get: () => null }, json: async () => ({}) };
    };
}

const INICIO = Date.parse('2026-11-18T12:00:00.000Z');

type Reporte = { latitud?: number; longitud?: number; rastroPendiente?: number; rastroDetenido?: string };

/** Entrega al oyente del GPS el punto número `n`. */
function llegaPosicion(n: number): Promise<void> {
    return (nativo.alPosicion as (posicion: unknown) => Promise<void>)({
        latitude: -34.06 - n / 100000,
        longitude: -70.72,
        time: Date.now(),
    });
}

beforeEach(async () => {
    vi.useFakeTimers({ now: INICIO });
    ventanaNueva();
    servidorFalso();

    nativo.tieneElPlugin = true;
    nativo.recibidos = 0;
    nativo.pendientes = 0;

    await detenerGpsDeFondo();
    await olvidarCola();
    olvidarEsperas();

    nativo.iniciar.length = 0;
    nativo.detener.length = 0;
    nativo.enviarYa = 0;

    await guardarServidor('https://seguridad.municipalidadgraneros.cl');
    await guardarToken('token-del-turno');
});

afterEach(() => {
    vi.useRealTimers();
});

describe('con el rastro nativo encendido por el servidor', () => {
    it('le pide al lado nativo que suba el rastro de ESTE turno, sin entregarle el token', async () => {
        await iniciarGpsDeFondo(undefined, { rastroNativo: true, turno: 42 });

        expect(nativo.iniciar).toEqual([{ servidor: 'https://seguridad.municipalidadgraneros.cl', version: '', ambito: '42' }]);
        expect(JSON.stringify(nativo.iniciar)).not.toContain('token-del-turno');
    });

    it('la web envía hasta que el lado nativo confirma que recibe; después no manda ni encola nada', async () => {
        const reportes: Reporte[] = [];

        await iniciarGpsDeFondo((reporte: Reporte) => void reportes.push(reporte), { rastroNativo: true, turno: 42 });

        // Todavía sin confirmación: el primer punto sale por la web, como siempre.
        await llegaPosicion(1);
        expect(pedidos).toEqual(['ubicacion']);

        // El lado nativo ya recibe: de acá en adelante la web se calla.
        nativo.recibidos = 2;
        nativo.pendientes = 1;

        for (let n = 2; n <= 6; n++) {
            await llegaPosicion(n);
            await vi.advanceTimersByTimeAsync(15_000);
        }

        expect(pedidos).toEqual(['ubicacion']);
        expect(await leerCola()).toEqual([]);

        // La pantalla sigue enterándose de cada punto y de cuánto hay sin enviar.
        expect(reportes).toHaveLength(6);
        expect(reportes[5]).toEqual({ latitud: -34.06 - 6 / 100000, longitud: -70.72, rastroPendiente: 1 });
        expect(reportes[0]).not.toHaveProperty('rastroPendiente');
    });

    it('pedirlo de nuevo con el mismo turno no reinicia nada; con otro turno, sí', async () => {
        await iniciarGpsDeFondo(undefined, { rastroNativo: true, turno: 42 });
        await iniciarGpsDeFondo(undefined, { rastroNativo: true, turno: 42 });

        expect(nativo.iniciar).toHaveLength(1);

        await iniciarGpsDeFondo(undefined, { rastroNativo: true, turno: 43 });

        expect(nativo.iniciar).toHaveLength(2);
        expect(nativo.iniciar[1]).toMatchObject({ ambito: '43' });
    });

    it('si el servidor lo apaga con el turno abierto, el lado nativo se detiene sin borrar y la web vuelve a enviar', async () => {
        await iniciarGpsDeFondo(undefined, { rastroNativo: true, turno: 42 });
        nativo.recibidos = 3;
        await llegaPosicion(1);
        expect(pedidos).toEqual([]);

        await iniciarGpsDeFondo(undefined, { rastroNativo: false, turno: 42 });

        expect(nativo.enviarYa).toBe(1);
        expect(nativo.detener).toEqual([{ borrar: false }]);

        await llegaPosicion(2);
        expect(pedidos).toEqual(['ubicacion']);
    });

    it('al cerrar sesión se destruye la cola nativa', async () => {
        await iniciarGpsDeFondo(undefined, { rastroNativo: true, turno: 42 });
        await detenerGpsDeFondo();

        expect(nativo.detener).toEqual([{ borrar: true }]);
    });

    it('enviarRastroYa() adelanta también el envío nativo', async () => {
        await iniciarGpsDeFondo(undefined, { rastroNativo: true, turno: 42 });

        enviarRastroYa();

        expect(nativo.enviarYa).toBe(1);
    });

    it('si el lado nativo deja de enviar (token revocado), quien escucha se entera para releer el turno', async () => {
        const reportes: Reporte[] = [];

        await iniciarGpsDeFondo((reporte: Reporte) => void reportes.push(reporte), { rastroNativo: true, turno: 42 });

        nativo.alCambio?.({ estado: 'sesion_vencida', pendientes: 4, recibidos: 9, entregados: 5, rechazados: 0, descartados: 0, ultimoEnvioEn: 0 });
        nativo.alCambio?.({ estado: 'activo', pendientes: 0, recibidos: 9, entregados: 9, rechazados: 0, descartados: 0, ultimoEnvioEn: 0 });

        expect(reportes).toEqual([{ rastroDetenido: 'sesion_vencida' }]);
    });
});

describe('sin el rastro nativo', () => {
    it('con el interruptor apagado no se toca el plugin y cada punto sale por la web', async () => {
        await iniciarGpsDeFondo(undefined, { rastroNativo: false, turno: 42 });
        await llegaPosicion(1);

        expect(nativo.iniciar).toEqual([]);
        expect(pedidos).toEqual(['ubicacion']);
    });

    it('sin opciones (como llaman las pruebas y el código de antes) todo sigue igual', async () => {
        await iniciarGpsDeFondo();
        await llegaPosicion(1);

        expect(nativo.iniciar).toEqual([]);
        expect(pedidos).toEqual(['ubicacion']);
    });

    it('con un APK que no trae el plugin, la web sigue de dueña aunque el servidor lo encienda', async () => {
        nativo.tieneElPlugin = false;

        await iniciarGpsDeFondo(undefined, { rastroNativo: true, turno: 42 });
        await llegaPosicion(1);

        expect(pedidos).toEqual(['ubicacion']);
    });
});
```

`resources/app-terreno/arranque-nativo-gps.test.ts` — el doble de `iniciarGpsDeFondo` pasa a guardar lo que recibe y se suman seis casos:

```diff
diff --git a/resources/app-terreno/arranque-nativo-gps.test.ts b/resources/app-terreno/arranque-nativo-gps.test.ts
--- a/resources/app-terreno/arranque-nativo-gps.test.ts
+++ b/resources/app-terreno/arranque-nativo-gps.test.ts
@@ -12,12 +12,19 @@
  */
 import { beforeEach, describe, expect, it, vi } from 'vitest';
 
-const cuenta = vi.hoisted(() => ({ iniciar: 0, detener: 0 }));
+const cuenta = vi.hoisted(() => ({
+    iniciar: 0,
+    detener: 0,
+    opciones: [] as unknown[],
+    alReportar: null as null | ((reporte: Record<string, unknown>) => Promise<void>),
+}));
 
 vi.mock('./terreno-nativo.js', () => ({
     esNativo: () => false,
-    iniciarGpsDeFondo: async (): Promise<void> => {
+    iniciarGpsDeFondo: async (alReportar: (reporte: Record<string, unknown>) => Promise<void>, opciones: unknown): Promise<void> => {
         cuenta.iniciar += 1;
+        cuenta.opciones.push(opciones);
+        cuenta.alReportar = alReportar;
     },
     detenerGpsDeFondo: async (): Promise<void> => {
         cuenta.detener += 1;
@@ -83,12 +90,14 @@
 }
 
 const { arrancarGpsDelTurno, reiniciarParaPruebas } = await import('./arranque-nativo.js');
-const { accionesDelTurno, restablecerParaPruebas } = await import('./turno.js');
+const { accionesDelTurno, leerEstado, restablecerParaPruebas } = await import('./turno.js');
 
 describe('el GPS del turno', () => {
     beforeEach(() => {
         cuenta.iniciar = 0;
         cuenta.detener = 0;
+        cuenta.opciones.length = 0;
+        cuenta.alReportar = null;
         reiniciarParaPruebas();
         restablecerParaPruebas();
     });
@@ -108,4 +117,61 @@
         expect(cuenta.detener).toBe(1);
         expect(cuenta.iniciar, 'tras salir() el GPS del patrullero siguiente nunca arrancó').toBe(2);
     });
+
+    it('le pasa al puente nativo lo que el servidor dijo del rastro y de qué turno', async () => {
+        await arrancarGpsDelTurno({ rastroNativo: true, turno: 42 });
+
+        expect(cuenta.opciones).toEqual([{ rastroNativo: true, turno: 42 }]);
+    });
+
+    it('con el rastro nativo, el mismo turno no vuelve a arrancar y otro turno sí', async () => {
+        await arrancarGpsDelTurno({ rastroNativo: true, turno: 42 });
+        await arrancarGpsDelTurno({ rastroNativo: true, turno: 42 });
+
+        expect(cuenta.iniciar).toBe(1);
+
+        await arrancarGpsDelTurno({ rastroNativo: true, turno: 43 });
+
+        expect(cuenta.iniciar).toBe(2);
+    });
+
+    it('si el servidor apaga el rastro nativo con el turno abierto, el puente se entera y el contador vuelve a cero', async () => {
+        await arrancarGpsDelTurno({ rastroNativo: true, turno: 42 });
+        await cuenta.alReportar?.({ latitud: -34.06, longitud: -70.72, rastroPendiente: 7 });
+
+        expect(leerEstado().rastroNativoPendiente).toBe(7);
+
+        await arrancarGpsDelTurno({ rastroNativo: false, turno: 42 });
+
+        expect(cuenta.iniciar).toBe(2);
+        expect(cuenta.opciones[1]).toEqual({ rastroNativo: false, turno: 42 });
+        expect(leerEstado().rastroNativoPendiente).toBe(0);
+    });
+
+    it('con el camino web el número de turno no cambia nada: una sola vez', async () => {
+        await arrancarGpsDelTurno({ rastroNativo: false, turno: 42 });
+        await arrancarGpsDelTurno({ rastroNativo: false, turno: 43 });
+        await arrancarGpsDelTurno();
+
+        expect(cuenta.iniciar).toBe(1);
+    });
+
+    it('si el lado nativo dejó de enviar, relee el turno: es el camino que sabe cerrar la sesión', async () => {
+        const releer = vi.spyOn(accionesDelTurno, 'cargarTurno').mockResolvedValue(undefined);
+
+        await arrancarGpsDelTurno({ rastroNativo: true, turno: 42 });
+        await cuenta.alReportar?.({ rastroDetenido: 'sesion_vencida' });
+
+        expect(releer).toHaveBeenCalledTimes(1);
+
+        releer.mockRestore();
+    });
+
+    it('salir() deja en cero los puntos que guardaba el lado nativo', async () => {
+        await arrancarGpsDelTurno({ rastroNativo: true, turno: 42 });
+        await cuenta.alReportar?.({ latitud: -34.06, longitud: -70.72, rastroPendiente: 12 });
+        await accionesDelTurno.salir();
+
+        expect(leerEstado().rastroNativoPendiente).toBe(0);
+    });
 });
```

Verificación:
```
bash "$S/verificar.sh" rastro-nativo-traspaso 2 --rojo 'npx vitest run resources/app-terreno/rastro-nativo.test.ts resources/app-terreno/terreno-nativo-rastro-nativo.test.ts resources/app-terreno/arranque-nativo-gps.test.ts'
bash "$S/verificar.sh" rastro-nativo-traspaso 2 'npx vitest run resources/app-terreno'
bash "$S/verificar.sh" rastro-nativo-traspaso 2 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" rastro-nativo-traspaso 2 'npx tsc --noEmit'
bash "$S/verificar.sh" rastro-nativo-traspaso 2 'npm run app:build'
```

Commit: `feat(terreno): la web cede el envío del rastro al lado nativo cuando confirma que recibe, y lo recupera si falla`

## Tarea 3

**La pantalla cuenta los puntos que guarda el lado nativo, y la documentación para encender, medir y volver atrás.**

Archivos: `resources/app-terreno/ui/ColaPendiente.tsx`, `resources/app-terreno/ui/PantallaDeTurno.tsx`, `resources/app-terreno/ui/ConfirmarSalida.tsx`, `resources/app-terreno/ui/ColaPendiente.test.tsx`, `CHANGELOG.md`, `docs/DESPLIEGUE.md`.

Implementación de referencia: las rutas `ui/` de `REF/web.patch`.

Reglas:
1. Sin componente ni texto nuevo: se reutiliza la tarjeta `ColaPendiente` («Enviando recorrido pendiente — Quedan N puntos por enviar. Se envían solos: puedes seguir trabajando.»), que ya es una región `role="status"` con su contraste y su área táctil revisados. Sólo cambia de dónde sale el número.

```diff
diff --git a/resources/app-terreno/ui/ColaPendiente.tsx b/resources/app-terreno/ui/ColaPendiente.tsx
--- a/resources/app-terreno/ui/ColaPendiente.tsx
+++ b/resources/app-terreno/ui/ColaPendiente.tsx
@@ -37,6 +37,25 @@
     return {
         titulo: pendientes === 1 ? 'Enviando 1 acción pendiente' : `Enviando ${pendientes} acciones pendientes`,
         detalle: 'Se envían solas a la central: no necesitas repetirlas.',
+    };
+}
+
+/**
+ * Lo que la pantalla cuenta como pendiente: la cola del teléfono más los puntos
+ * del recorrido que guarda el lado nativo (`RastroNativo`). `?? 0`: un store de
+ * un APK anterior no trae `rastroNativoPendiente`.
+ */
+export function pendientesDeLaCola(estado: {
+    pendientes: number;
+    rutasEncoladas: string[];
+    rastroNativoPendiente?: number;
+}): { pendientes: number; soloRecorrido: boolean } {
+    const delRastroNativo = estado.rastroNativoPendiente ?? 0;
+    const soloPuntosEnLaCola = estado.rutasEncoladas.every((ruta) => ruta === 'ubicacion');
+
+    return {
+        pendientes: estado.pendientes + delRastroNativo,
+        soloRecorrido: soloPuntosEnLaCola && (estado.rutasEncoladas.length > 0 || delRastroNativo > 0),
     };
 }
 
diff --git a/resources/app-terreno/ui/PantallaDeTurno.tsx b/resources/app-terreno/ui/PantallaDeTurno.tsx
--- a/resources/app-terreno/ui/PantallaDeTurno.tsx
+++ b/resources/app-terreno/ui/PantallaDeTurno.tsx
@@ -44,7 +44,7 @@
 import { Ayuda } from './Ayuda';
 import { ChecklistDeSalida } from './ChecklistDeSalida';
 import { CierreDeTurno } from './CierreDeTurno';
-import { ColaPendiente } from './ColaPendiente';
+import { ColaPendiente, pendientesDeLaCola } from './ColaPendiente';
 import { ConfirmarSalida, sinEnviarAlSalir } from './ConfirmarSalida';
 import { Dotacion } from './Dotacion';
 import { EstadoDeAvisos } from './EstadoDeAvisos';
@@ -218,13 +218,8 @@
     const estadoDelGps = <EstadoDelGps gps={gps} alArreglar={alArreglarGps} />;
     const estadoDeAvisos = <EstadoDeAvisos avisos={avisos} alArreglar={alArreglarAvisos} />;
     const conSenal = estadoDeConexion({ sistemaConectado: estado.red, ultimaPeticion: estado.ultimaPeticion }).clave === 'en-linea';
-    const cola = (
-        <ColaPendiente
-            pendientes={estado.pendientes}
-            conSenal={conSenal}
-            soloRecorrido={estado.rutasEncoladas.length > 0 && estado.rutasEncoladas.every((ruta) => ruta === 'ubicacion')}
-        />
-    );
+    const enCola = pendientesDeLaCola(estado);
+    const cola = <ColaPendiente pendientes={enCola.pendientes} conSenal={conSenal} soloRecorrido={enCola.soloRecorrido} />;
 
     // Lo que está al día se pliega en «Todo en orden» (Ola 3); lo que no, se
     // queda a la vista en su lugar de siempre. `?? null`: un store de un APK
@@ -233,7 +228,7 @@
         checklist: (estado.patrulla.checklist_salida ?? null) !== null,
         gps: gps.ok,
         avisos: avisos.ok,
-        cola: estado.pendientes === 0,
+        cola: enCola.pendientes === 0,
     };
     const plegados: AlDia[] = [
         ...(alDia.checklist ? [{ clave: 'checklist', nombre: 'checklist', contenido: checklist }] : []),
diff --git a/resources/app-terreno/ui/ConfirmarSalida.tsx b/resources/app-terreno/ui/ConfirmarSalida.tsx
--- a/resources/app-terreno/ui/ConfirmarSalida.tsx
+++ b/resources/app-terreno/ui/ConfirmarSalida.tsx
@@ -15,12 +15,15 @@
  */
 export function sinEnviarAlSalir(estado: {
     pendientes: number;
+    rastroNativoPendiente?: number;
     foto: string | null;
     fotoPorEnviar?: unknown;
     fotoOdometro: string | null;
 }): number {
     return (
         estado.pendientes +
+        // Los puntos del recorrido que guarda el lado nativo: `salir()` también los borra.
+        (estado.rastroNativoPendiente ?? 0) +
         (estado.foto !== null ? 1 : 0) +
         ((estado.fotoPorEnviar ?? null) !== null ? 1 : 0) +
         (estado.fotoOdometro !== null ? 1 : 0)
```

2. `CHANGELOG.md` → «Agregado» de «[Sin publicar]», una entrada (sin coordenadas ni nombres de personas) que diga: subida nativa del rastro en la app de terreno (APK siguiente), detrás del interruptor `rastro-nativo-de-terreno`, **apagado**; qué hace encendido (cola cifrada en el teléfono, lotes cada 5 s por HTTP nativo, un solo dueño del envío, vuelta al camino web por comando sin repartir APK); que el servidor no cambia (sin migraciones ni variables nuevas; usa `ubicacion/lote`); «**Al desplegar:** nada que configurar; el interruptor queda apagado. **No encender** sin la prueba en terreno de `docs/DESPLIEGUE.md` → «Rastro nativo»»; y los candados: `android/app/src/test/java/cl/graneros/seguridad/terreno/ColaDeRastroTest.java`, `SubidaDeRastroTest.java`, `ReglasDeSubidaTest.java`, `TransporteHttpDelRastroTest.java`, `resources/app-terreno/rastro-nativo.test.ts`, `resources/app-terreno/terreno-nativo-rastro-nativo.test.ts`, `resources/app-terreno/rastro-nativo-candado.test.ts`, `tests/Feature/InterruptorDeRastroNativoTest.php`.
3. `docs/DESPLIEGUE.md`, dentro de «## La app de terreno (APK)»:
   - En el párrafo que dice «Vuelta atrás = reinstalar el APK anterior de su release (no hay interruptor: el código va dentro del teléfono)», agregar la excepción: la subida nativa del rastro sí tiene interruptor de servidor (ver «Rastro nativo»).
   - Una subsección nueva «### Rastro nativo (`rastro-nativo-de-terreno`): encender, medir y volver atrás» con, en este orden: (a) qué es, en tres líneas, y que nace apagado; (b) requisitos: APK que traiga el plugin, «Preparar este teléfono» en verde (ubicación «todo el tiempo», sin optimización de batería), turno abierto; (c) encender y apagar: `php artisan feature rastro-nativo-de-terreno encendida` / `apagada`, y que los teléfonos lo toman en la relectura siguiente del turno; (d) la prueba en terreno: una vuelta de control de 15 minutos con el interruptor apagado y otra de 15 a 30 minutos encendido, las dos con la pantalla apagada y en movimiento, con una detención de 2 minutos; (e) las dos consultas de sólo lectura que siguen, tal cual; (f) el criterio de aceptación: 95 % o más de los puntos con 30 s o menos de atraso en los tramos con señal, ninguno sobre 2 minutos fuera del tramo sin cobertura, ningún hueco de más de 60 s en movimiento y una caída de batería por hora que no supere en más de 2 puntos a la vuelta de control; (g) si no se cumple: apagar el interruptor (los teléfonos vuelven solos al camino web); (h) límites: si la app se cierra o el sistema la mata, la captura se detiene igual que antes; apagar el interruptor con las patrullas con señal, porque lo que el lado nativo tenga guardado sin red no sale después y se borra al cerrar sesión; (i) los tests instrumentados (`CifradoConKeystoreTest`) se corren a mano con `./gradlew :app:connectedDebugAndroidTest` en un emulador o teléfono antes de repartir el APK.

   ```sql
   SELECT COUNT(*)                                                                    AS puntos,
          SUM(TIMESTAMPDIFF(SECOND, registrado_en, created_at) <= 30)                 AS hasta_30_s,
          ROUND(100 * SUM(TIMESTAMPDIFF(SECOND, registrado_en, created_at) <= 30) / COUNT(*), 1) AS pct_hasta_30_s,
          SUM(TIMESTAMPDIFF(SECOND, registrado_en, created_at) > 120)                 AS mas_de_2_min,
          MAX(TIMESTAMPDIFF(SECOND, registrado_en, created_at))                       AS peor_atraso_s,
          MIN(bateria) AS bateria_min, MAX(bateria) AS bateria_max
   FROM posiciones_vehiculo
   WHERE turno_id = :turno
     AND registrado_en BETWEEN :desde AND :hasta;
   ```

   ```sql
   SELECT registrado_en,
          TIMESTAMPDIFF(SECOND, LAG(registrado_en) OVER (ORDER BY registrado_en), registrado_en) AS segundos_desde_el_anterior
   FROM posiciones_vehiculo
   WHERE turno_id = :turno AND registrado_en BETWEEN :desde AND :hasta
   ORDER BY segundos_desde_el_anterior DESC
   LIMIT 10;
   ```

   Sin coordenadas, nombres ni direcciones en el texto de la documentación.

Tests de aceptación — en `resources/app-terreno/ui/ColaPendiente.test.tsx`, los imports cambian y se agregan dos `describe` al final:

```diff
diff --git a/resources/app-terreno/ui/ColaPendiente.test.tsx b/resources/app-terreno/ui/ColaPendiente.test.tsx
--- a/resources/app-terreno/ui/ColaPendiente.test.tsx
+++ b/resources/app-terreno/ui/ColaPendiente.test.tsx
@@ -1,6 +1,7 @@
 import { cleanup, render, screen } from '@testing-library/react';
 import { afterEach, describe, expect, it } from 'vitest';
-import { ColaPendiente, textosDeLaCola } from './ColaPendiente';
+import { ColaPendiente, pendientesDeLaCola, textosDeLaCola } from './ColaPendiente';
+import { sinEnviarAlSalir } from './ConfirmarSalida';
 
 afterEach(cleanup);
 
@@ -91,3 +92,47 @@
         expect(textosDeLaCola(2, false, true).titulo).toBe('2 acciones esperando señal');
     });
 });
+
+describe('pendientesDeLaCola: la cola del teléfono más el recorrido que guarda el lado nativo', () => {
+    it('sin rastro nativo cuenta lo de siempre', () => {
+        expect(pendientesDeLaCola({ pendientes: 0, rutasEncoladas: [] })).toEqual({ pendientes: 0, soloRecorrido: false });
+        expect(pendientesDeLaCola({ pendientes: 2, rutasEncoladas: ['ubicacion', 'ubicacion'] })).toEqual({ pendientes: 2, soloRecorrido: true });
+        expect(pendientesDeLaCola({ pendientes: 2, rutasEncoladas: ['ubicacion', 'panico'], rastroNativoPendiente: 0 })).toEqual({
+            pendientes: 2,
+            soloRecorrido: false,
+        });
+    });
+
+    it('los puntos que guarda el lado nativo se suman y son «recorrido pendiente»', () => {
+        expect(pendientesDeLaCola({ pendientes: 0, rutasEncoladas: [], rastroNativoPendiente: 37 })).toEqual({ pendientes: 37, soloRecorrido: true });
+        expect(pendientesDeLaCola({ pendientes: 1, rutasEncoladas: ['ubicacion'], rastroNativoPendiente: 4 })).toEqual({ pendientes: 5, soloRecorrido: true });
+    });
+
+    it('con una acción de verdad en la cola ya no es sólo recorrido', () => {
+        expect(pendientesDeLaCola({ pendientes: 1, rutasEncoladas: ['incidentes/9/resolver'], rastroNativoPendiente: 4 })).toEqual({
+            pendientes: 5,
+            soloRecorrido: false,
+        });
+    });
+
+    it('con señal, 37 puntos del lado nativo se anuncian como recorrido que se envía solo', () => {
+        const enCola = pendientesDeLaCola({ pendientes: 0, rutasEncoladas: [], rastroNativoPendiente: 37 });
+
+        render(<ColaPendiente pendientes={enCola.pendientes} conSenal soloRecorrido={enCola.soloRecorrido} />);
+
+        expect(screen.getByText('Enviando recorrido pendiente')).toBeTruthy();
+        expect(screen.getByText('Quedan 37 puntos por enviar. Se envían solos: puedes seguir trabajando.')).toBeTruthy();
+        expect(screen.getByRole('status')).toBeTruthy();
+    });
+});
+
+describe('al salir, los puntos del lado nativo cuentan como «sin enviar»', () => {
+    it('se suman a la cola y a las fotos: salir() también los borra', () => {
+        expect(sinEnviarAlSalir({ pendientes: 1, rastroNativoPendiente: 4, foto: null, fotoOdometro: null })).toBe(5);
+        expect(sinEnviarAlSalir({ pendientes: 0, rastroNativoPendiente: 0, foto: 'data:image/jpeg;base64,FOTO', fotoOdometro: null })).toBe(1);
+    });
+
+    it('un store de un APK anterior, sin ese campo, cuenta lo de siempre', () => {
+        expect(sinEnviarAlSalir({ pendientes: 2, foto: null, fotoOdometro: null })).toBe(2);
+    });
+});
```

Verificación:
```
bash "$S/verificar.sh" rastro-nativo-traspaso 3 --rojo 'npx vitest run resources/app-terreno/ui/ColaPendiente.test.tsx'
bash "$S/verificar.sh" rastro-nativo-traspaso 3 'npx vitest run resources/app-terreno'
bash "$S/verificar.sh" rastro-nativo-traspaso 3 'npx tsc --noEmit'
bash "$S/verificar.sh" rastro-nativo-traspaso 3 'npm run app:build'
bash "$S/verificar.sh" rastro-nativo-traspaso 3 'grep -q "rastro-nativo-de-terreno" CHANGELOG.md && grep -q "### Rastro nativo" docs/DESPLIEGUE.md && grep -q "pct_hasta_30_s" docs/DESPLIEGUE.md'
```

Commit: `feat(terreno): la pantalla cuenta los puntos que guarda el lado nativo; cómo encender, medir y volver atrás`

## Tarea final

```
bash "$S/verificar.sh" rastro-nativo-traspaso final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" rastro-nativo-traspaso final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" rastro-nativo-traspaso final 'npm run test:js'
bash "$S/verificar.sh" rastro-nativo-traspaso final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" rastro-nativo-traspaso final 'npx tsc --noEmit'
bash "$S/verificar.sh" rastro-nativo-traspaso final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" rastro-nativo-traspaso final './vendor/bin/pint --test'
bash "$S/verificar.sh" rastro-nativo-traspaso final 'red-team-fuzzer .'
bash "$S/verificar.sh" rastro-nativo-traspaso final 'universal-pattern-detector --with-semgrep .'
bash "$S/verificar.sh" rastro-nativo-traspaso final 'npm run app:build && npx cap sync android && ANDROID_HOME="$HOME/Android/Sdk" android/gradlew -p android --offline --no-daemon :app:testDebugUnitTest :app:assembleDebug :app:compileDebugAndroidTestJavaWithJavac'
```

Este plan no toca UI pública ni de consola: no lleva specs de Playwright. La única pantalla que cambia es la tarjeta de la cola de la app de terreno, que conserva su componente y sus textos.

Después de construir, comprobar que no quedaron archivos generados en el commit: `git status --short` no debe listar `capacitor-www/`, `android/capacitor-cordova-android-plugins/`, `android/app/build/` ni `android/.kotlin/`.

## Fuera de alcance

- **`android/`**: el plugin, la cola y la subida son de `rastro-nativo-subida` y acá no se tocan.
- **Encender el interruptor en producción.** Nace apagado; encenderlo es una decisión posterior a la prueba en terreno.
- **Capturar el GPS con un servicio propio** que sobreviva a la destrucción de la actividad, y **el latido con el vehículo detenido**: plan `rastro-nativo-captura`.
- **Telemetría del rastro nativo hacia el servidor** (contadores por teléfono). Requiere endpoint y posiblemente una tabla. Decisión de César.
- **Un spec del camino nativo en el E2E del emulador** (`e2e/android/`).
- **Agregar el interruptor al panel «Interruptores del sistema».** Se administra por comando.
- **Que un solo teléfono por turno reporte posición** y **`android.useLegacyBridge`**: heredados de `posiciones-por-lote`, siguen pendientes de decisión.
- **Servidor**: ningún endpoint, validación, límite ni migración cambia. Sólo se agrega la clave `rastro_nativo` a `GET turno`.
- **Acciones, fotos y audio**: siguen por la capa web, con su cola.
- **Subir la versión del APK, compilarlo firmado y publicarlo.**

PLAN_LISTO
