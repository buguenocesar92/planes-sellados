# Plan rescate-extraccion (carril 4, parte A: extracción reanudable)

Estado: **BORRADOR SIN SELLAR.** Se sella cuando el código del carril 3 (`rescate-diagnostico`) esté construido y
aprobado. Antes de sellar, el arquitecto rebasa esta rama sobre el commit aprobado del carril 3, comprueba contra
el código real cada firma del carril 3 que se cita aquí (marcadas **[c3]**) y corre la línea base de la
verificación final.

Spec: `docs/superpowers/specs/2026-11-29-rescatar-mi-sitio-motor-design.md`. Las §17 y §18 completas están en
`7dfaf04f` (`git show 7dfaf04f:docs/superpowers/specs/2026-11-29-rescatar-mi-sitio-motor-design.md`). Se usan §7.1
(T2, T3, T8), §7.4, §8, §9.1, §9.2, §9.4, §9.5, §9.6, §10.2, §12, §13 (fila 4), §16 (el gratis no extrae con
clave) y §18.1/§18.6. La spec manda en todo lo que este plan no fije. Las decisiones no se reabren.

Entidad **Hefesto**. Zona sensible (sale a sitios de terceros con la clave del cliente y guarda datos
personales): después de construir pasa por `/security-review`.

**Base:** rama `feature/rescate-extraccion-plan`, apilada sobre `feature/rescate-diagnostico` (carril 3) →
`feature/rescate-red-segura` (#166) → `feature/rescate-contrato` (#154). Worktree
`/home/cesar/ai-worktrees/hefesto-rescate-extraccion`. Dueño: dev-cf (traspaso de dev-3b, 1-dic).

**Parte B** (plan aparte, `rescate-plan-mapeo`): preguntas (`responder_pregunta`, tablas, panel), plan de mapeo y
reglas de destino definitivas, excedentes, `mapeo_completo`/`mapeo_con_excedentes`, puente a `extract-ir`, y las
tareas programadas de T2 (suspensión a 7 días con purga), borrado de clave a 30, cancelación a 90, vencimiento de
cotización a 30 y barrido de §9.2. Este plan deja el rescate en `mapeando` con todo lo extraído y sus gaps.

## Diagnóstico

### Lo que ya existe y este plan usa (firmas comprobadas en la base, 1-dic)

Paquete `packages/hefesto-rescate` (rutas relativas a él):
- Máquina (`src/Maquina/DefinicionDeLaMaquina.php`): `iniciar_extraccion` esperando_credencial → extrayendo (`:86`),
  `extraccion_completa` extrayendo → mapeando, `bloquear` (estados `BLOQUEABLES`, `:21`, exige `codigoBloqueo`),
  `reanudar__extrayendo` (suspendido → extrayendo con `datos_purgados=true`) y `reanudar__sin_insumos` (`:139`).
  `MaquinaRescate::aplicar(Rescate, string $accion, Detalle $detalle = new Detalle): void`
  (`src/Maquina/MaquinaRescate.php:45`) abre su transacción y escribe el outbox.
- Hoy solo `Jobs\ValidarCredencial::handle` (`src/Jobs/ValidarCredencial.php:39-77`) aplica `iniciar_extraccion`, y
  solo para Woo/WP/Odoo con clave. **Nadie** arranca la extracción de un sitio estático ni de Odoo Standard (T8), y
  **nadie** extrae: el rescate queda en `extrayendo` para siempre.
- `Comandos\Despachador` (`src/Comandos/Despachador.php`): `csv_entregado` está en `NO_DISPONIBLES` (`:41-44`) y cae
  en el `default` de `manejador()` (`:317`) con 501; ya devuelve 409 `credencial_no_admitida_en_gratis` en camino
  gratis (`:92-97`). `credencialEntregada()` (`:587-622`) es el patrón a calcar (abre el sobre con
  `Custodia::abrir`, `sodium_memzero`, 422 `sobre_sellado_invalido`). `ReglasDeDatos.php:179` no tiene reglas para
  `csv_entregado`. El schema `schemas/rescate/rescate-comando-v1.schema.json:270` (`datos_csv_entregado`) ya fija
  `sobre_sellado`, `kid`, `tipo` ∈ {`odoo_product_template`, `odoo_product_category`, `odoo_res_partner`,
  `odoo_sale_order`, `odoo_sale_order_line`, `odoo_stock_quant`, `hashes_wp`} y `sha256`.
- `Custodia\Custodia` (`src/Custodia/Custodia.php`): `abrir(string $sobre, string $kid): ?string` (`:46`) y
  `usar(Rescate, callable(CredencialDeOrigen): mixed): mixed` (`:102`), que borra la clave en `finally`. La clave no
  se borra al terminar la extracción: §8 la reutiliza para re-extraer tras una suspensión (se borra a los 30 días,
  parte B).
- `Red\ClienteDeOrigen` (`src/Red/ClienteDeOrigen.php`): `obtener(Rescate, EtapaDeRed, PeticionDeRed)` (`:56`),
  `odooAutenticar(Rescate, CredencialDeOrigen)` (`:84`) y `odooLlamar(Rescate, EtapaDeRed, CredencialDeOrigen, int
  $uid, string $modelo, string $metodo, array $args = [], array $kwargs = [])` (`:102`), con las listas cerradas
  `MODELOS_ODOO` (`:28`), `METODOS_ODOO` = `search_read`, `fields_get`, `read` (`:30`) y `KWARGS_ODOO` (`:32`). El
  POST JSON-RPC ya está resuelto por el carril 2 (`hefesto-red-segura/src/ClienteHttpSeguro.php:29-37,151`).
- `PeticionDeRed::get(string $url, TipoDeRecurso $tipo = Documento)` y
  `->conAutorizacionBasica(string $hostPermitido, string $usuario, string $clave)`
  (`hefesto-red-segura/src/PeticionDeRed.php:27,37`); `Red\PuertaDeRedSegura::leer` (`src/Red/PuertaDeRedSegura.php:47-53`)
  es el patrón para Woo/WP con clave.
- `EtapaDeRed::Extraccion` con tope `TopesDeRescate::urlsExtraccion = 20000` y `bytesMedios = 3 GiB`
  (`src/Red/TopesDeRescate.php`); al pasarlo, `PeticionRechazada(MotivoDeRechazo::LimiteAlcanzado)`.
- `Red\ReverificadorDeRescate::sigueVigente(Rescate): bool` (`src/Red/ReverificadorDeRescate.php:19`): su docblock
  pide llamarlo al empezar cada etapa con red.
- `CodigoGap` (`src/CodigoGap.php:13-30`) ya trae `no_se_pudo_leer`, `limite_alcanzado`, `api_no_responde`,
  `campos_propios`, `origen_sin_https`, `verificacion_vencida`, `datos_inconsistentes`.
- `Colas\TrabajoDeRescate` (trait: `$rescateId`, `tries()=0`, `colaPara()`, `CedeAnteElPago` si es gratis).
- `RegistroDeEventos::registrarHecho(Rescate, TipoEvento, array $datos)` (`src/Eventos/RegistroDeEventos.php:53`).
- Tests: `tests/Pest.php` (`rescate()`, `sobre()`, `comando()`), `tests/TestCase.php` (sqlite `:memory:`),
  `phpunit.xml` (`QUEUE_CONNECTION=sync`, `CACHE_STORE=array`), `tests/Feature/CustodiaTest.php:20-60` (cómo se
  arma la custodia de prueba y se sella un sobre: `sodium_crypto_box_seal`).
- `tests/Feature/Red/SalidaUnicaRescateTest.php`: prohíbe `DOMDocument`, `SplFileObject` (y sus hijas), clientes
  HTTP y `file_get_contents`/`fopen`/`curl_*` en `src/`. **Consecuencia:** el CSV se parsea desde un string con un
  lector propio (ni `fopen('php://memory')` ni `SplTempFileObject`), y el HTML con `Dom\HTMLDocument::createFromString`.

Del carril 3 **[c3]** (plan `.superpowers/minimax/rescate-diagnostico/plan.md`, aún sin código):
- `Diagnostico\TipoPlataforma` (`wordpress`, `woocommerce`, `odoo_api`, `odoo_standard`, `estatico`, `otro`;
  `esWordpress()`, `esOdoo()`), plan `:623-625`.
- `Diagnostico\PaginaLeida::desdeHtml(string $html, string $url)` con `enlaces`, `imagenes`, `formularios`, plan
  `:641-669`; `Diagnostico\LectorDeSitemap::leer(string $xml)`, `:855-862`; `Diagnostico\TextoDelOrigen::neutralizar`.
- Tabla `rescate_diagnosticos` (`diagnostico` json con `plataforma.tipo` y `gaps[]`, `plan_preliminar` json con filas
  `{url, tipo, ruta_nueva, estado, codigo_motivo, titulo}`) y modelo `Modelos\RescateDiagnostico`, plan `:1508-1513`.
- Sitios grabados en `tests/Fixtures/sitios/<id>/sitio.json` (`host`, `rutas` con clave `"<MÉTODO> <target>"`) y los
  soportes `SitiosDeFixture`, `TransporteDeFixtures` (con `public array $solicitudes`), `RedDeFixtures::instalar()`,
  plan `:173-470`.
- Ajustes del carril 3 tras su crítica (aviso de dev-78, 1-dic; firmas públicas sin cambio):
  - `plan_preliminar` trae a lo sumo 10 000 URLs, cada `loc` canonicalizada por `UrlSegura`. No es el sitemap
    completo: el rastreo siembra desde él y descubre el resto por enlaces, dentro de `max_paginas_rastreo`.
  - `diagnostico.gaps` se corta en 500, con un máximo de 200 de medios externos y 200 de redirección externa. Hay gaps
    nuevos: `limite_alcanzado` (`tope` ∈ `tiempo_diagnostico`, `urls_sitemap`, `gaps`) y `prueba_de_dominio_vencida`.
  - **`diagnostico.origen_https`** (bool obligatorio en `rescate-diagnostico-v1`): vale `true` solo si la portada
    final se sirvió por https y ninguna redirección bajó a http. Este plan decide el esquema **solo** con ese campo
    (`esquema = origen_https === true ? 'https' : 'http'`). Si falta o no es `true`, se usa `http` y no sale ninguna
    clave (falla cerrado). El gap `origen_sin_https` sirve solo para informar.

### Decisiones de este plan (resuelven las ambigüedades de la spec; [DA] = decisión del arquitecto, la más conservadora)

1. **Frontera de etapas.** `extrayendo` termina cuando no quedan unidades `pendiente` (las `fallida` quedan como gap
   `no_se_pudo_leer` y no bloquean): se aplica `extraccion_completa`. El plan de mapeo y los excedentes se calculan en
   `mapeando` (parte B).
2. **Arranque y reanudación** (calco del carril 3). El comando `rescate:extraer-pendientes`, cada minuto y sin
   solaparse: (a) pasa a `extrayendo` los rescates en `esperando_credencial` que no necesitan clave (plataforma
   `estatico` u `otro`) o que ya tienen los 5 CSV obligatorios (`odoo_standard`), con `insumos_completos = true`;
   (b) encola un `ExtraerRescate` único por cada rescate en `extrayendo`. Así un reinicio retoma las unidades
   `pendiente` (§8) y `reanudar__extrayendo` (parte B) funciona sin tocar nada más.
3. **Unidades (§8).** Tabla `rescate_unidades`: una unidad = una página de API, un CSV o una URL del rastreo. Clave
   única `(rescate_id, etapa, clave)`. 3 intentos con espera `espera_base × 4^(intento−1)` (30 s, 120 s); al tercer
   fallo, `fallida` con `motivo_fallo` (código, nunca texto del origen). Los resultados van a artefactos; la unidad
   guarda la ruta, el sha256, `contiene_pii` y sus `gaps`.
4. **Artefactos (§9.4).** Disco privado de Laravel `config('rescate.extraccion.disco')`. Lo que tiene datos personales
   (clientes y pedidos de Woo, `res.partner` y `sale.order` de Odoo, sus CSV y el archivo de hashes) se guarda bajo
   `rescates/<id>/pii/` **cifrado** con el encriptador de Laravel; el contenido público y el catálogo, en
   `rescates/<id>/publico/` en claro. La purga de la parte B borra solo `pii/`.
5. **Bitácora de datos personales (§9.4).** Tabla `rescate_bitacora_datos`, HMAC encadenado por rescate con clave
   `config('rescate.bitacora.clave')`: una línea por lectura de un recurso con datos personales, por insumo recibido y
   por uso de la clave. Solo códigos y conteos, **nunca valores**.
6. **Tope CSV.** 50 MiB por CSV entregado (`csv_entregado`, §10.2). El tope de 5 MiB de §9.1.5 es para lo que se
   descarga por red.
7. **Paginación.** WP `wp/v2` y Woo (`wc/store/v1` y `wc/v3`): `per_page=100&page=N`, el total sale de
   `X-WP-TotalPages` de la página 1 (entero 1..1000; otro valor = 1). Una página pedida más allá del total que
   responde 400 queda `hecha` vacía. Odoo: `search_read` con `limit=200`, `offset`, `order='id asc'`; si vuelven 200
   filas se siembra el siguiente `offset`.
8. **Clave y esquema.** La clave solo viaja por `https` y solo al `dominio` (`conAutorizacionBasica($rescate->dominio,
   …)`; el carril 2 la rechaza en otro host). Si `diagnostico.origen_https` no es `true` **[c3]**, lo público se extrae
   por `http` y **no** se siembra ninguna unidad con clave: queda el gap `origen_sin_https` en la extracción.
9. **Lo que necesita clave** (T8): `woo_rest` → `wc/v3` (`products`, `customers`, `orders`, `coupons`,
   `shipping_zones`, `taxes`); `odoo_api_key` → JSON-RPC. `wp_app_password` solo servía para borradores: los
   borradores quedan fuera de esta versión (no hay pregunta para pedirlos); WordPress extrae `wp/v2` público.
10. **Crawl-delay (§9.1.8).** Solo el rastreo lo respeta: espera `min(Crawl-delay, 10)` segundos entre URLs del
    rastreo de ese rescate (grupo `User-agent: *` o `HefestoRescate`). `Disallow` se ignora (§9.1.8). El ritmo de 2 req/s
    por host ya lo aplica el carril 2: se usa el más lento de los dos.
11. **Topes.** Al pasar el tope de URLs de extracción o de medios, el rescate pasa a `bloqueado` con
    `codigo_bloqueo = limite_alcanzado` (audiencia César, §12) y las unidades restantes quedan `pendiente` para cuando
    César resuelva (`resolver_bloqueo` vuelve a `extrayendo`).
12. **Verificación vencida.** Al empezar cada trabajo, si `ReverificadorDeRescate::sigueVigente()` da `false`, el
    rescate pasa a `bloqueado` con `verificacion_vencida` y no sale ninguna petición.
13. **IA: no** (§18.1, §18.6). Ninguna clase de `Hefesto\Rescate\Extraccion` usa `Hefesto\Rescate\Ia`; cada artefacto
    se marca `resuelto_por: lector`. Un test `arch` lo fija.
14. **Columnas propias de Odoo.** Los campos de `fields_get` que no están en el mapeo fijo (`CamposOdoo`) se anotan en
    un `resumen-estructural.json` (`resumen-estructural-v1`, solo nombres y tipos, sin valores) y la unidad lleva el
    gap `campos_propios`. La llamada a `extract-ir` es de la parte B.

## Crítica del plan (zona sensible)

- Ronda 1, Copilot (1-dic, regla de dev-8a para zona sensible): 9 objeciones, todas incorporadas.
  1. `Detalle` recibe `CodigoGap`.
  2. Sin `|| true` ni `skip`.
  3. Frontera SSRF del rastreo: `UrlDeRastreo`.
  4. Artefactos atados al rescate y reenvío de CSV transaccional.
  5. Clasificación de datos personales conservadora.
  6. Bitácora serializada con ancla en el log.
  7. Gaps de unidades fallidas en `gaps-extraccion.json`.
  8. Tope del CSV antes de abrir el sobre y coherente con el cuerpo de 1 MiB del portal.
  9. Verificación final y versión de PHP explícitas.
- Ronda 2, Copilot: 6 objeciones, todas incorporadas.
  1. El tope del CSV se prueba con un sobre que no abre.
  2. `taxes`, `shipping_zones` y `stock.quant` van cifrados.
  3. El tope del rastreo cuenta las semillas.
  4. Reanudación sin red tras el bloqueo por tope.
  5. Odoo autentica una vez por trabajo con una sola llamada a `Custodia::usar`, y la autenticación cuenta en el
     presupuesto.
  6. El fixture CSV de la fórmula va con comillas válidas.
- Ronda 3, Copilot: 2 objeciones, incorporadas.
  1. `stock.quant` sale de la lista pública.
  2. El tope de bytes no aplica porque el plan no descarga medios, y un test lo fija.
- Ronda 4, Copilot: `CRITICA: SIN_OBJECIONES` (1-dic). La crítica de zona sensible está cumplida, y el sellado usa
  `ARQ_CRITICA_PLAN=0` porque DeepSeek no tiene saldo y la crítica la hizo Copilot por regla de dev-8a.
- Decisión de César (1-dic, vía dev-8a): los CSV de más de 700 KB van por subida por partes, en el plan aparte
  `rescate-csv-por-partes`, apilado sobre este. El tope de 1 MiB del portal no se toca.
- (Histórico) Decisión abierta para César (vía coordinador): CSV de más de ~700 KB requieren subir el tope del portal o una subida
  por partes. Este plan no lo hace.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **Sí**: Strategy, para los extractores.
- Patrón: **Strategy** — https://refactoring.guru/es/design-patterns/strategy
- Regla de conveniencia (de `claude-arquitecto.sh patron strategy`): «Conveniente cuando un switch/match evalúa tipos
  o estados con 3 o más ramas, o hay un mapa de reglas de negocio con 3+ entradas. Con 2 ramas no conviene: un if
  basta.»
- Casos concretos: 5 extractores con la misma interfaz y el mismo ciclo de unidad (sembrar → ejecutar → resultado):
  `ExtractorWordpress`, `ExtractorWoocommerce`, `ExtractorOdoo`, `ExtractorCsv` y `ExtractorRastreo`. El trabajo elige
  por el `tipo` de la unidad.
- No se introduce ningún otro patrón.

## Convenciones (valen para todas las tareas)

- Código en `src/Extraccion/` (namespace `Hefesto\Rescate\Extraccion`), modelos en `src/Modelos/`, trabajo en
  `src/Jobs/`, comando en `src/Consola/` (créala si no existe; si el carril 3 ya la creó con otro nombre, usa ese).
  Tests en `tests/Feature/Extraccion/`. Fixtures nuevas en `tests/Fixtures/sitios/<id>/` (formato del carril 3) y
  `tests/Fixtures/odoo-rpc/`. Soportes nuevos en `tests/Soporte/`.
- Datos de prueba **sintéticos**: correos `@demo.invalid`, RUT `11.111.111-1` y `22.222.222-2`, nombres «Cliente
  Uno», hosts `*.example`. Ninguna respuesta real de un sitio de terceros entra al repo (Ley 17.336, §9.5).
- `declare(strict_types=1);` en todo PHP nuevo. PHPStan nivel 8 y `pint --test` en verde. Sin `@phpstan-ignore` en `src/`.
- Ningún log, excepción, evento, bitácora ni `motivo_fallo` lleva cuerpos, valores de clientes, la clave ni texto del
  origen sin neutralizar. Las URLs se guardan sin query string cuando un parámetro parece token (`key`, `token`,
  `consumer_*`, `pass*`).
- Configuración nueva en `config/rescate.php` (solo estas claves):
  ```php
  'extraccion' => [
      'disco' => env('RESCATE_DISCO_PRIVADO', 'rescate-privado'),
      'por_pagina' => 100,
      'odoo_limite' => 200,
      'max_intentos' => 3,
      'espera_base_segundos' => 30,
      'crawl_delay_max' => 10,
      'csv_max_bytes' => 700000,
      'max_paginas_rastreo' => 2000,
      'unidades_por_trabajo' => 200,
  ],
  'bitacora' => ['clave' => env('RESCATE_BITACORA_CLAVE')],
  ```
  En `tests/TestCase.php` **no** se toca nada; cada test fija lo que necesita con `config([...])` y
  `Storage::fake('rescate-privado')`.

## Tarea 1 — Tablas, artefactos cifrados y bitácora encadenada

**Archivos**
- `database/migrations/2026_12_02_000001_crear_tablas_de_extraccion.php`
- `src/Modelos/{RescateUnidad,RescateInsumo,RescateBitacoraDato}.php`
- `src/Extraccion/{AlmacenDeArtefactos,Bitacora}.php`
- `config/rescate.php` (las claves de arriba)
- `tests/Feature/Extraccion/{AlmacenDeArtefactosTest,BitacoraTest}.php`

**Esquema exacto**
- `rescate_unidades`: `ulid id` PK · `string rescate_id 26` FK a `rescates.id` `cascadeOnDelete` · `string etapa 16` ·
  `string clave 191` · `string tipo 32` · `json parametros` · `string estado 12` default `pendiente` ·
  `unsignedTinyInteger intentos` default 0 · `timestamp proximo_intento_en` nullable · `char sha256_resultado 64`
  nullable · `string artefacto 191` nullable · `boolean contiene_pii` default false · `json gaps` nullable ·
  `unsignedInteger registros` default 0 · `string motivo_fallo 64` nullable · timestamps ·
  `unique(['rescate_id','etapa','clave'])` · `index(['rescate_id','estado'])`.
- `rescate_insumos`: `ulid id` · `string rescate_id 26` FK `cascadeOnDelete` · `string tipo 40` · `char sha256 64` ·
  `unsignedBigInteger bytes` · `unsignedInteger filas` · `string artefacto 191` · `timestamp recibido_en` ·
  `unique(['rescate_id','tipo'])`.
- `rescate_bitacora_datos`: `id` bigIncrements · `string rescate_id 26` index (sin FK: la bitácora sobrevive) ·
  `string accion 32` · `string recurso 64` · `unsignedInteger conteo` · `timestamp ocurrido_en` ·
  `char hmac_anterior 64` · `char hmac 64`.

**Contratos**
```php
final class AlmacenDeArtefactos
{
    public function __construct(private readonly \Illuminate\Contracts\Filesystem\Filesystem $disco) {}
    public static function desdeConfig(): self;                 // Storage::disk(config('rescate.extraccion.disco'))
    /** @throws \InvalidArgumentException si $nombre no calza con ^[a-z0-9][a-z0-9._-]{0,120}$ */
    public function guardar(Rescate $r, string $nombre, string $contenido, bool $pii): string; // devuelve la ruta
    /** @throws \InvalidArgumentException si $ruta no es exactamente rescates/<$r->id>/(pii|publico)/<nombre válido> */
    public function leer(Rescate $r, string $ruta): string;     // descifra si la ruta está bajo /pii/
    public function esDe(Rescate $r, string $ruta, bool $pii): bool; // prefijo exacto del rescate y carpeta = $pii
    public function borrar(Rescate $r, string $ruta): void;     // misma validación que leer
    public function purgarPii(Rescate $r): int;                 // borra rescates/<id>/pii/*; devuelve cuántos
}
final class Bitacora
{
    public function registrar(Rescate $r, string $accion, string $recurso, int $conteo): void;
    /** @param array{lineas:int, hmac:string}|null $ancla  la última ancla emitida al canal de log */
    public function verificar(string $rescateId, ?array $ancla = null): bool;
}
```
- Rutas: `rescates/<id>/pii/<nombre>` (cifrado con `Crypt::encryptString`) y `rescates/<id>/publico/<nombre>` (claro).
  `leer`, `borrar` y `Unidades::hecha` rechazan (`\InvalidArgumentException`) una ruta de otro rescate, con `..`, `//`,
  o cuya carpeta no coincide con `pii` (artefacto personal bajo `publico/` o al revés).
- `Bitacora`: `accion` y `recurso` deben calzar con `^[a-z][a-z0-9_.]{1,63}$` (si no, `\InvalidArgumentException`).
  `hmac = hash_hmac('sha256', hmac_anterior.'|'.json_encode([rescate_id, accion, recurso, conteo, ocurrido_en], JSON_UNESCAPED_SLASHES|JSON_THROW_ON_ERROR), clave)`,
  con `ocurrido_en` en UTC con formato exacto `Y-m-d\TH:i:s.up` (`CarbonImmutable::now('UTC')`) y `hmac_anterior =
  str_repeat('0', 64)` en la primera línea del rescate. Clave vacía o de menos de 32 bytes → `MotorNoConfigurado`.
- **Concurrencia:** `registrar` abre su propia transacción (anidada si ya hay una), toma `lockForUpdate` sobre la fila
  del rescate (`Despachador::consultaDelRescate($id, $conexion)->first()`) y recién entonces lee el último `hmac`; dos
  trabajos nunca leen el mismo previo.
- **Ancla fuera de la base:** tras escribir, emite `Log::channel(config('rescate.bitacora.canal_ancla', 'stack'))->info('rescate.bitacora.ancla', ['rescate_id' => …, 'lineas' => n, 'hmac' => …])`
  (sin valores de clientes). `verificar($id, $ancla)` es `false` si la cadena se rompe **o** si el número de líneas y
  el último `hmac` no coinciden con el ancla: así detecta el truncamiento de las últimas líneas. Agrega
  `'canal_ancla' => env('RESCATE_BITACORA_CANAL', 'stack')` a la clave `bitacora` de la config.

**Test (escribirlo primero) — `AlmacenDeArtefactosTest.php`**
```php
<?php

declare(strict_types=1);

use Hefesto\Rescate\Extraccion\AlmacenDeArtefactos;
use Illuminate\Support\Facades\Storage;

beforeEach(function (): void {
    Storage::fake('rescate-privado');
    config(['rescate.extraccion.disco' => 'rescate-privado']);
});

it('cifra lo personal y deja en claro lo público', function (): void {
    $r = rescate('extrayendo');
    $almacen = AlmacenDeArtefactos::desdeConfig();
    $pii = $almacen->guardar($r, 'woo-customers-1.json', '[{"email":"uno@demo.invalid","name":"Cliente Uno"}]', true);
    $pub = $almacen->guardar($r, 'wp-pages-1.json', '[{"id":7,"title":"Contacto"}]', false);

    expect($pii)->toBe("rescates/{$r->id}/pii/woo-customers-1.json")
        ->and($pub)->toBe("rescates/{$r->id}/publico/wp-pages-1.json")
        ->and(Storage::disk('rescate-privado')->get($pii))->not->toContain('demo.invalid')->not->toContain('Cliente Uno')
        ->and(Storage::disk('rescate-privado')->get($pub))->toContain('Contacto')
        ->and($almacen->leer($r, $pii))->toContain('uno@demo.invalid')
        ->and($almacen->esDe($r, $pii, true))->toBeTrue()
        ->and($almacen->esDe($r, $pii, false))->toBeFalse();
});

it('no lee ni borra artefactos de otro rescate ni rutas manipuladas', function (string $sufijo): void {
    [$a, $b] = [rescate('extrayendo'), rescate('extrayendo', ['dominio' => 'otro.example'])];
    $almacen = AlmacenDeArtefactos::desdeConfig();
    $ajena = $almacen->guardar($b, 'odoo-res-partner-0.json', '[]', true);
    $ruta = $sufijo === 'ajena' ? $ajena : "rescates/{$a->id}/".$sufijo;

    expect(fn () => $almacen->leer($a, $ruta))->toThrow(InvalidArgumentException::class)
        ->and(fn () => $almacen->borrar($a, $ruta))->toThrow(InvalidArgumentException::class)
        ->and(Storage::disk('rescate-privado')->exists($ajena))->toBeTrue();
})->with(['ajena', 'pii/../publico/x.json', 'pii//x.json', 'otra/x.json', 'pii/']);

it('la purga borra solo lo personal del rescate indicado', function (): void {
    [$a, $b] = [rescate('extrayendo'), rescate('extrayendo', ['dominio' => 'otro.example'])];
    $almacen = AlmacenDeArtefactos::desdeConfig();
    $almacen->guardar($a, 'odoo-res-partner-0.json', '[]', true);
    $almacen->guardar($a, 'hashes-wp.json', '[]', true);
    $publico = $almacen->guardar($a, 'wp-pages-1.json', '[]', false);
    $ajeno = $almacen->guardar($b, 'odoo-res-partner-0.json', '[]', true);

    expect($almacen->purgarPii($a))->toBe(2)
        ->and(Storage::disk('rescate-privado')->exists($publico))->toBeTrue()
        ->and(Storage::disk('rescate-privado')->exists($ajeno))->toBeTrue()
        ->and(Storage::disk('rescate-privado')->files("rescates/{$a->id}/pii"))->toBe([]);
});

it('rechaza nombres que escapan del directorio', function (string $nombre): void {
    AlmacenDeArtefactos::desdeConfig()->guardar(rescate('extrayendo'), $nombre, 'x', false);
})->with(['../fuera.json', 'a/b.json', '', '.oculto', str_repeat('a', 130)])->throws(InvalidArgumentException::class);
```

**Test — `BitacoraTest.php`**
```php
<?php

declare(strict_types=1);

use Hefesto\Rescate\Extraccion\Bitacora;
use Hefesto\Rescate\Modelos\RescateBitacoraDato;
use Hefesto\Rescate\MotorNoConfigurado;
use Illuminate\Support\Facades\DB;

beforeEach(function (): void {
    config(['rescate.bitacora.clave' => str_repeat('b', 32)]);
});

it('encadena las líneas con HMAC y detecta una alteración', function (): void {
    $r = rescate('extrayendo');
    $bitacora = app(Bitacora::class);
    $bitacora->registrar($r, 'lectura', 'woo.customers', 12);
    $bitacora->registrar($r, 'uso_clave', 'woo_rest', 1);
    $bitacora->registrar($r, 'insumo_recibido', 'odoo_res_partner', 40);

    $lineas = RescateBitacoraDato::query()->where('rescate_id', $r->id)->orderBy('id')->get();
    expect($lineas)->toHaveCount(3)
        ->and($lineas[0]->hmac_anterior)->toBe(str_repeat('0', 64))
        ->and($lineas[1]->hmac_anterior)->toBe($lineas[0]->hmac)
        ->and($bitacora->verificar($r->id))->toBeTrue();

    DB::table('rescate_bitacora_datos')->where('id', $lineas[1]->id)->update(['conteo' => 13]);
    expect($bitacora->verificar($r->id))->toBeFalse();
});

it('detecta el borrado de las últimas líneas con el ancla emitida al log', function (): void {
    $handler = new Monolog\Handler\TestHandler;
    config(['logging.channels.ancla-prueba' => ['driver' => 'monolog', 'handler' => Monolog\Handler\NullHandler::class], 'rescate.bitacora.canal_ancla' => 'ancla-prueba']);
    Illuminate\Support\Facades\Log::channel('ancla-prueba')->getLogger()->pushHandler($handler);
    $r = rescate('extrayendo');
    $bitacora = app(Bitacora::class);
    $bitacora->registrar($r, 'lectura', 'woo.customers', 2);
    $bitacora->registrar($r, 'lectura', 'woo.orders', 1);

    $ultimo = collect($handler->getRecords())->last();
    $ancla = ['lineas' => $ultimo['context']['lineas'], 'hmac' => $ultimo['context']['hmac']];
    expect($ancla['lineas'])->toBe(2)->and($bitacora->verificar($r->id, $ancla))->toBeTrue();

    DB::table('rescate_bitacora_datos')->where('rescate_id', $r->id)->orderByDesc('id')->limit(1)->delete();
    expect($bitacora->verificar($r->id))->toBeTrue()          // sin ancla, la cadena truncada parece válida
        ->and($bitacora->verificar($r->id, $ancla))->toBeFalse();
});

it('solo admite códigos, nunca valores', function (string $recurso): void {
    app(Bitacora::class)->registrar(rescate('extrayendo'), 'lectura', $recurso, 1);
})->with(['uno@demo.invalid', 'Cliente Uno', '11.111.111-1', ''])->throws(InvalidArgumentException::class);

it('sin clave no registra', function (): void {
    config(['rescate.bitacora.clave' => 'corta']);
    app(Bitacora::class)->registrar(rescate('extrayendo'), 'lectura', 'woo.customers', 1);
})->throws(MotorNoConfigurado::class);
```

**Verificación**
- Rojo: `cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Extraccion/AlmacenDeArtefactosTest.php tests/Feature/Extraccion/BitacoraTest.php` (con `--rojo`).
- Verde: el mismo comando → 0 fallidos.

## Tarea 2 — Unidades reanudables (§8)

**Archivos**: `src/Extraccion/{UnidadNueva,Unidades}.php`, `tests/Feature/Extraccion/UnidadesTest.php`.

**Contratos**
```php
final readonly class UnidadNueva
{
    /** @param array<string, scalar|null> $parametros  sin datos personales ni la clave */
    public function __construct(public string $clave, public string $tipo, public array $parametros = []) {}
}
final class Unidades
{
    /** @param list<UnidadNueva> $nuevas  @return int creadas (las repetidas se ignoran) */
    public function sembrar(Rescate $r, string $etapa, array $nuevas): int;
    public function proxima(Rescate $r, string $etapa, \DateTimeImmutable $ahora): ?RescateUnidad; // pendiente, sin espera vencida; orden por id
    /** @param list<array{codigo:string, parametros:array<string,scalar|null>}> $gaps */
    public function hecha(RescateUnidad $u, ?string $artefacto, ?string $sha256, bool $pii, int $registros, array $gaps = []): void;
    public function fallo(RescateUnidad $u, string $motivo, \DateTimeImmutable $ahora): void;
    public function omitir(RescateUnidad $u, string $motivo): void;
    public function pendientes(Rescate $r, string $etapa): int;
    public function proximaEspera(Rescate $r, string $etapa, \DateTimeImmutable $ahora): ?int; // segundos hasta la próxima pendiente en espera
    public function reabrirConDatosPersonales(Rescate $r): int; // contiene_pii=true → pendiente, intentos 0, sin artefacto
}
```
- `clave`: `^[a-z0-9][a-z0-9:._/-]{0,190}$` (si no, `\InvalidArgumentException`). `motivo`: `^[a-z][a-z0-9_]{2,63}$`.
- `fallo`: `intentos++`; si `intentos >= max_intentos` → `estado='fallida'`, `motivo_fallo=$motivo`; si no,
  `proximo_intento_en = $ahora + espera_base × 4^(intentos−1)`.

**Test (escribirlo primero) — `UnidadesTest.php`**
```php
<?php

declare(strict_types=1);

use Hefesto\Rescate\Extraccion\UnidadNueva;
use Hefesto\Rescate\Extraccion\Unidades;
use Hefesto\Rescate\Modelos\RescateUnidad;

beforeEach(function (): void {
    config(['rescate.extraccion.max_intentos' => 3, 'rescate.extraccion.espera_base_segundos' => 30]);
    $this->r = rescate('extrayendo');
    $this->u = app(Unidades::class);
    $this->t0 = new DateTimeImmutable('2026-12-02T10:00:00Z');
});

it('sembrar es idempotente', function (): void {
    $nuevas = [new UnidadNueva('wp:pages:1', 'wp_rest', ['recurso' => 'pages', 'pagina' => 1]), new UnidadNueva('wp:posts:1', 'wp_rest')];
    expect($this->u->sembrar($this->r, 'extraccion', $nuevas))->toBe(2)
        ->and($this->u->sembrar($this->r, 'extraccion', $nuevas))->toBe(0)
        ->and($this->u->pendientes($this->r, 'extraccion'))->toBe(2);
});

it('reintenta con espera exponencial y falla al tercer intento', function (): void {
    $this->u->sembrar($this->r, 'extraccion', [new UnidadNueva('wp:pages:1', 'wp_rest')]);
    $unidad = $this->u->proxima($this->r, 'extraccion', $this->t0);

    $this->u->fallo($unidad, 'error_de_transporte', $this->t0);
    expect($this->u->proxima($this->r, 'extraccion', $this->t0->modify('+29 seconds')))->toBeNull()
        ->and($this->u->proximaEspera($this->r, 'extraccion', $this->t0))->toBe(30)
        ->and($this->u->proxima($this->r, 'extraccion', $this->t0->modify('+30 seconds'))?->id)->toBe($unidad->id);

    $this->u->fallo($unidad->refresh(), 'error_de_transporte', $this->t0);
    expect($unidad->refresh()->proximo_intento_en->getTimestamp())->toBe($this->t0->getTimestamp() + 120);

    $this->u->fallo($unidad->refresh(), 'respuesta_inesperada', $this->t0);
    expect($unidad->refresh()->estado)->toBe('fallida')
        ->and($unidad->motivo_fallo)->toBe('respuesta_inesperada')
        ->and($this->u->pendientes($this->r, 'extraccion'))->toBe(0);
});

it('marca hecha con su artefacto, conteo y gaps', function (): void {
    $this->u->sembrar($this->r, 'extraccion', [new UnidadNueva('odoo:fields:res.partner', 'odoo_rpc')]);
    $unidad = $this->u->proxima($this->r, 'extraccion', $this->t0);
    $this->u->hecha($unidad, "rescates/{$this->r->id}/publico/x.json", str_repeat('a', 64), false, 0, [['codigo' => 'campos_propios', 'parametros' => ['modelo' => 'res.partner', 'campos' => 2]]]);

    $u = $unidad->refresh();
    expect($u->estado)->toBe('hecha')->and($u->gaps[0]['codigo'])->toBe('campos_propios')->and($u->intentos)->toBe(0);
});

it('reabre solo las unidades con datos personales tras una purga', function (): void {
    $this->u->sembrar($this->r, 'extraccion', [new UnidadNueva('woo:v3:customers:1', 'woo_rest'), new UnidadNueva('wp:pages:1', 'wp_rest')]);
    foreach (RescateUnidad::query()->where('rescate_id', $this->r->id)->get() as $unidad) {
        $this->u->hecha($unidad, 'r', str_repeat('a', 64), $unidad->clave === 'woo:v3:customers:1', 3);
    }

    expect($this->u->reabrirConDatosPersonales($this->r))->toBe(1)
        ->and(RescateUnidad::query()->where('clave', 'woo:v3:customers:1')->value('estado'))->toBe('pendiente')
        ->and(RescateUnidad::query()->where('clave', 'wp:pages:1')->value('estado'))->toBe('hecha');
});

it('rechaza claves y motivos con texto libre', function (): void {
    expect(fn () => new UnidadNueva('URL con espacios', 'rastreo'))->not->toThrow(Throwable::class); // el VO no valida
    expect(fn () => $this->u->sembrar($this->r, 'extraccion', [new UnidadNueva('URL con espacios', 'rastreo')]))->toThrow(InvalidArgumentException::class);
});
```

**Verificación**: `cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Extraccion/UnidadesTest.php` → rojo antes; verde: 0 fallidos.

## Tarea 3 — Comando `csv_entregado` (Odoo Standard y hashes de WordPress) y arranque por T8

**Archivos**
- `src/Comandos/Despachador.php` (quitar `csv_entregado` de `NO_DISPONIBLES`, agregar el manejador `csvEntregado()`)
- `src/Comandos/ReglasDeDatos.php` (reglas de `csv_entregado`, calcadas de las de `credencial_entregada`)
- `src/Extraccion/{PlantillasCsv,LectorDeCsv,ArranqueDeExtraccion}.php`
- `tests/Feature/Extraccion/CsvEntregadoTest.php`, `tests/Feature/Extraccion/LectorDeCsvTest.php`

**Contratos**
- `PlantillasCsv::encabezado(string $tipo): list<string>` (encabezados exactos; otro tipo → `\InvalidArgumentException`):
  - `odoo_product_template`: `id,name,default_code,list_price,categ_id,type,description_sale,active`
  - `odoo_product_category`: `id,name,parent_id`
  - `odoo_res_partner`: `id,name,vat,email,phone,street,city,is_company,parent_id`
  - `odoo_sale_order`: `id,name,partner_id,date_order,amount_untaxed,amount_tax,amount_total,state`
  - `odoo_sale_order_line`: `id,order_id,product_id,name,product_uom_qty,price_unit,price_subtotal`
  - `odoo_stock_quant`: `id,product_id,location_id,quantity`
  - `hashes_wp`: `ID,user_email,user_pass`
- `PlantillasCsv::OBLIGATORIOS_ODOO` = los 5 primeros; `PlantillasCsv::conDatosPersonales(string $tipo): bool` →
  `true` para `odoo_res_partner`, `odoo_sale_order`, `odoo_sale_order_line` y `hashes_wp`.
- `LectorDeCsv::filas(string $contenido): list<list<string>>`: RFC 4180 desde un string (comillas dobles, `""`
  escapado, campos con saltos de línea, `\r\n` o `\n`), quita el BOM UTF-8 inicial; contenido que no es UTF-8 válido,
  comillas sin cerrar o una fila con distinto número de columnas que el encabezado → `\DomainException` con un código
  (`csv_no_utf8`, `csv_comillas_sin_cerrar`, `csv_columnas_desiguales`). Las celdas se devuelven **tal cual** (una
  celda que empieza con `=`, `+`, `-` o `@` es texto; nunca se evalúa). `LectorDeCsv::escaparParaReemitir(string): string`
  antepone `'` a esas celdas (lo usarán los carriles que reemitan).
- `Despachador::csvEntregado(Rescate, array $datos)`:
  1. Estado: los `odoo_*` solo en `esperando_credencial`; `hashes_wp` en `esperando_credencial`, `extrayendo`,
     `mapeando`, `esperando_respuesta` o `plan_listo` (§7.1 T8: «hasta `plan_listo`»). Otro → 409 `transicion_no_permitida`.
  2. `Custodia::abrir` → `null` = 422 `sobre_sellado_invalido`.
  0. **Antes de abrir el sobre:** `strlen($datos['sobre_sellado']) > intdiv(4 * (csv_max_bytes + 48), 3) + 4` → 422
     `csv_demasiado_grande`, sin llamar a `Custodia::abrir`. El middleware del portal ya corta todo cuerpo sobre
     `rescate.portal.max_cuerpo_bytes` (1 MiB, `src/Http/Middleware/VerificarFirmaPortal.php:32`), y este plan **no** lo
     cambia. Por eso `csv_max_bytes` queda en **700 000** (cabe en 1 MiB en base64 con el sobre). Subir ese tope para
     CSV grandes lo decide César en otro plan: subida por partes o un tope por comando.
  3. `strlen > csv_max_bytes` → 422 `csv_demasiado_grande`; `hash('sha256', $contenido) !== $datos['sha256']` → 422
     `sha256_no_coincide`; encabezado distinto de la plantilla o `LectorDeCsv` lanza → 422 `encabezado_invalido` /
     el código del lector. Siempre `sodium_memzero($contenido)` en `finally`.
  4. Guarda el artefacto con nombre versionado `csv-<tipo>-<primeros 12 del sha256>.csv` (`pii` según
     `conDatosPersonales`), hace *upsert* de `rescate_insumos` y `Bitacora::registrar($r, 'insumo_recibido', $tipo, $filas)`.
     En un reenvío el artefacto anterior se borra **solo después del commit** (`DB::afterCommit`). Si la transacción
     falla, se borra el artefacto nuevo (`try/catch` alrededor de la transacción, que relanza la excepción).
  5. `ArranqueDeExtraccion::siCorresponde($r)` en la misma transacción.
- `ArranqueDeExtraccion::siCorresponde(Rescate $r): bool`: si `estado === 'esperando_credencial'` y la plataforma del
  diagnóstico **[c3]** es `estatico` u `otro`, o es `odoo_standard` y están los 5 obligatorios en `rescate_insumos`:
  `insumos_completos = true` y `MaquinaRescate::aplicar($r, 'iniciar_extraccion')`. Devuelve si arrancó.

**Test (escribirlo primero) — `LectorDeCsvTest.php`**
```php
<?php

declare(strict_types=1);

use Hefesto\Rescate\Extraccion\LectorDeCsv;

it('lee RFC 4180 con comillas, saltos de línea y BOM', function (): void {
    $csv = "\xEF\xBB\xBFid,name,vat\r\n1,\"Cliente \"\"Uno\"\"\",11.111.111-1\n2,\"Línea\nDos\",22.222.222-2\n";
    expect(LectorDeCsv::filas($csv))->toBe([
        ['id', 'name', 'vat'],
        ['1', 'Cliente "Uno"', '11.111.111-1'],
        ['2', "Línea\nDos", '22.222.222-2'],
    ]);
});

it('deja las fórmulas como texto y sabe escaparlas', function (): void {
    $filas = LectorDeCsv::filas("id,name\n1,\"=HYPERLINK(\"\"http://x.example\"\")\"\n2,+56911111111\n");
    expect($filas[1][1])->toBe('=HYPERLINK("http://x.example")')
        ->and(LectorDeCsv::escaparParaReemitir($filas[1][1]))->toBe('\'=HYPERLINK("http://x.example")')
        ->and(LectorDeCsv::escaparParaReemitir('Cliente Uno'))->toBe('Cliente Uno');
});

it('falla cerrado ante CSV malformados', function (string $csv, string $codigo): void {
    expect(fn () => LectorDeCsv::filas($csv))->toThrow(DomainException::class, $codigo);
})->with([
    'comillas' => ["id,name\n1,\"sin cerrar\n", 'csv_comillas_sin_cerrar'],
    'columnas' => ["id,name\n1,a,b\n", 'csv_columnas_desiguales'],
    'utf8' => ["id,name\n1,\xC3\x28\n", 'csv_no_utf8'],
]);
```

**Test — `CsvEntregadoTest.php`** (usa la custodia de prueba de `CustodiaTest.php:20-48`: cópiala a un `beforeEach`
propio con `$this->publica`, y define aquí `sellarCsv()`):
```php
<?php

declare(strict_types=1);

use Hefesto\Rescate\Modelos\RescateBitacoraDato;
use Hefesto\Rescate\Modelos\RescateDiagnostico;
use Hefesto\Rescate\Modelos\RescateInsumo;
use Illuminate\Filesystem\Filesystem;
use Illuminate\Support\Facades\Storage;

beforeEach(function (): void {
    $this->dir = dirname(__DIR__, 3).'/build/llaves-'.bin2hex(random_bytes(6));
    mkdir($this->dir.'/datos', 0700, true);
    $par = sodium_crypto_box_keypair();
    $this->publica = sodium_crypto_box_publickey($par);
    file_put_contents($this->dir.'/privada.b64', base64_encode(sodium_crypto_box_secretkey($par)));
    config([
        'rescate.custodia' => ['kid' => 'x25519-prueba', 'llave_privada_ruta' => $this->dir.'/privada.b64', 'directorio_llaves' => $this->dir.'/datos'],
        'rescate.extraccion.disco' => 'rescate-privado', 'rescate.bitacora.clave' => str_repeat('b', 32),
    ]);
    Storage::fake('rescate-privado');
});

afterEach(function (): void {
    (new Filesystem)->deleteDirectory($this->dir);
});

function rescateOdooStandard(string $estado = 'esperando_credencial'): \Hefesto\Rescate\Modelos\Rescate
{
    $r = rescate($estado);
    RescateDiagnostico::query()->create([
        'rescate_id' => $r->id, 'diagnostico' => ['plataforma' => ['tipo' => 'odoo_standard'], 'gaps' => []],
        'plan_preliminar' => [], 'sha256' => str_repeat('c', 64), 'generado_en' => now(),
    ]);

    return $r;
}

/** @return array<string, string> */
function csvDe(string $tipo): array
{
    $cuerpos = [
        'odoo_product_template' => "id,name,default_code,list_price,categ_id,type,description_sale,active\n1,Producto Uno,P1,1590,1,consu,,True\n",
        'odoo_product_category' => "id,name,parent_id\n1,Todo,\n",
        'odoo_res_partner' => "id,name,vat,email,phone,street,city,is_company,parent_id\n1,Cliente Uno,11.111.111-1,uno@demo.invalid,+56911111111,Calle 1,Graneros,False,\n",
        'odoo_sale_order' => "id,name,partner_id,date_order,amount_untaxed,amount_tax,amount_total,state\n1,S001,1,2026-11-01 10:00:00,1336,254,1590,sale\n",
        'odoo_sale_order_line' => "id,order_id,product_id,name,product_uom_qty,price_unit,price_subtotal\n1,1,1,Producto Uno,1,1336,1336\n",
        'hashes_wp' => "ID,user_email,user_pass\n1,uno@demo.invalid,\$P\$Bdemodemodemodemodemodemodemo1\n",
    ];

    return ['tipo' => $tipo, 'contenido' => $cuerpos[$tipo]];
}

function entregarCsv(string $rescateId, string $tipo, ?string $contenido = null, ?string $sha = null): \Illuminate\Testing\TestResponse
{
    $contenido ??= csvDe($tipo)['contenido'];

    return comando(sobre('csv_entregado', $rescateId, [
        'sobre_sellado' => base64_encode(sodium_crypto_box_seal($contenido, test()->publica)),
        'kid' => 'x25519-prueba', 'tipo' => $tipo, 'sha256' => $sha ?? hash('sha256', $contenido),
    ]));
}

it('guarda el CSV cifrado si tiene datos personales y deja rastro sin valores', function (): void {
    $r = rescateOdooStandard();
    entregarCsv($r->id, 'odoo_res_partner')->assertStatus(202);

    $insumo = RescateInsumo::query()->where('rescate_id', $r->id)->sole();
    $bruto = Storage::disk('rescate-privado')->get($insumo->artefacto);
    expect($insumo->tipo)->toBe('odoo_res_partner')->and($insumo->filas)->toBe(1)
        ->and($insumo->artefacto)->toContain('/pii/')
        ->and($bruto)->not->toContain('demo.invalid')->not->toContain('11.111.111-1')
        ->and(RescateBitacoraDato::query()->where('rescate_id', $r->id)->value('recurso'))->toBe('odoo_res_partner')
        ->and(json_encode(RescateBitacoraDato::all()))->not->toContain('demo.invalid');
});

it('con los 5 obligatorios pasa sola a extrayendo (T8)', function (): void {
    $r = rescateOdooStandard();
    foreach (['odoo_product_template', 'odoo_product_category', 'odoo_res_partner', 'odoo_sale_order'] as $tipo) {
        entregarCsv($r->id, $tipo)->assertStatus(202);
        expect($r->refresh()->estado)->toBe('esperando_credencial');
    }
    entregarCsv($r->id, 'odoo_sale_order_line')->assertStatus(202);

    expect($r->refresh()->estado)->toBe('extrayendo')->and($r->insumos_completos)->toBeTrue();
});

it('rechaza sobre inválido, sha distinto, encabezado ajeno y tamaño excesivo sin guardar nada', function (): void {
    $r = rescateOdooStandard();
    comando(sobre('csv_entregado', $r->id, ['sobre_sellado' => base64_encode('basura'), 'kid' => 'x25519-prueba', 'tipo' => 'odoo_res_partner', 'sha256' => str_repeat('a', 64)]))
        ->assertStatus(422)->assertJsonPath('error.codigo', 'sobre_sellado_invalido');
    entregarCsv($r->id, 'odoo_res_partner', null, str_repeat('a', 64))->assertStatus(422)->assertJsonPath('error.codigo', 'sha256_no_coincide');
    entregarCsv($r->id, 'odoo_res_partner', "id,nombre\n1,x\n")->assertStatus(422)->assertJsonPath('error.codigo', 'encabezado_invalido');
    config(['rescate.extraccion.csv_max_bytes' => 10]);
    entregarCsv($r->id, 'odoo_res_partner')->assertStatus(422)->assertJsonPath('error.codigo', 'csv_demasiado_grande');

    expect(RescateInsumo::query()->count())->toBe(0)->and(Storage::disk('rescate-privado')->allFiles())->toBe([]);
});

it('los hashes de WordPress se aceptan hasta plan_listo, no después', function (): void {
    $r = rescateOdooStandard('plan_listo');
    entregarCsv($r->id, 'hashes_wp')->assertStatus(202);
    $tarde = rescateOdooStandard('transcribiendo');
    entregarCsv($tarde->id, 'hashes_wp')->assertStatus(409);
    $odooTarde = rescateOdooStandard('extrayendo');
    entregarCsv($odooTarde->id, 'odoo_res_partner')->assertStatus(409);
});

it('un reenvío del mismo tipo reemplaza al anterior', function (): void {
    $r = rescateOdooStandard();
    entregarCsv($r->id, 'odoo_product_category')->assertStatus(202);
    $antes = RescateInsumo::query()->where('rescate_id', $r->id)->value('artefacto');
    entregarCsv($r->id, 'odoo_product_category', "id,name,parent_id\n1,Todo,\n2,Hijo,1\n")->assertStatus(202);

    $despues = RescateInsumo::query()->where('rescate_id', $r->id)->value('artefacto');
    expect(RescateInsumo::query()->where('rescate_id', $r->id)->count())->toBe(1)
        ->and(RescateInsumo::query()->where('rescate_id', $r->id)->value('filas'))->toBe(2)
        ->and($despues)->not->toBe($antes)
        ->and(Storage::disk('rescate-privado')->exists($antes))->toBeFalse()
        ->and(Storage::disk('rescate-privado')->get($despues))->toContain('Hijo');
});

it('si la transacción falla no queda el artefacto nuevo y el anterior sigue', function (): void {
    $r = rescateOdooStandard();
    entregarCsv($r->id, 'odoo_product_category')->assertStatus(202);
    $antes = RescateInsumo::query()->where('rescate_id', $r->id)->value('artefacto');
    config(['rescate.bitacora.clave' => 'corta']);   // la bitácora lanza MotorNoConfigurado dentro de la transacción
    entregarCsv($r->id, 'odoo_product_category', "id,name,parent_id\n1,Todo,\n2,Hijo,1\n")->assertStatus(503);

    expect(Storage::disk('rescate-privado')->allFiles())->toBe([$antes])
        ->and(RescateInsumo::query()->where('rescate_id', $r->id)->value('artefacto'))->toBe($antes);
});

it('el tope del CSV corta antes de abrir el sobre, justo en el borde', function (): void {
    $r = rescateOdooStandard();
    config(['rescate.extraccion.csv_max_bytes' => 200]);
    $justo = "id,name,parent_id\n".str_repeat("1,a,\n", 36);           // 18 + 180 = 198 bytes
    entregarCsv($r->id, 'odoo_product_category', $justo)->assertStatus(202);
    entregarCsv($r->id, 'odoo_product_category', $justo."2,b,\n")->assertStatus(422)->assertJsonPath('error.codigo', 'csv_demasiado_grande');

    // Prueba de que el tope corre ANTES de abrir: un sobre de bytes al azar que no abre. Si se abriera primero, la
    // respuesta sería sobre_sellado_invalido; con el corte previo es csv_demasiado_grande.
    $basura = base64_encode(random_bytes(400));
    comando(sobre('csv_entregado', $r->id, ['sobre_sellado' => $basura, 'kid' => 'x25519-prueba', 'tipo' => 'odoo_product_category', 'sha256' => str_repeat('a', 64)]))
        ->assertStatus(422)->assertJsonPath('error.codigo', 'csv_demasiado_grande');
});

it('en camino gratis sigue respondiendo credencial_no_admitida_en_gratis', function (): void {
    $r = rescateOdooStandard('diagnostico_listo');
    $r->forceFill(['camino' => 'gratis'])->save();
    entregarCsv($r->id, 'odoo_res_partner')->assertStatus(409)->assertJsonPath('error.codigo', 'credencial_no_admitida_en_gratis');
});
```
(Si la respuesta de error del motor usa otra ruta JSON que `error.codigo`, ajusta **solo** esa ruta a la que usan los
tests existentes de `credencial_entregada` y anótalo en el commit.)

**Verificación**: `cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Extraccion/LectorDeCsvTest.php tests/Feature/Extraccion/CsvEntregadoTest.php` → rojo antes; verde: 0 fallidos. Además los tests existentes del despachador siguen verdes: `cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature` → 0 fallidos (el test que esperaba 501 para `csv_entregado`, si existe, se actualiza a 202 y se anota en el commit).

## Tarea 4 — Extractores HTTP: WordPress público y WooCommerce (Store API y `wc/v3` con clave)

**Archivos**
- `src/Extraccion/{Extractor,ResultadoDeUnidad,ContextoDeExtraccion,ExtractorWordpress,ExtractorWoocommerce}.php`
- `tests/Fixtures/sitios/woocommerce-clave/sitio.json` y sus cuerpos (sitio sintético nuevo, host
  `tienda-clave.example`, mismo formato del carril 3)
- `tests/Feature/Extraccion/ExtractoresHttpTest.php`

**Contratos**
```php
interface Extractor
{
    public function tipo(): string;   // 'wp_rest' | 'woo_store' | 'woo_rest' | 'odoo_rpc' | 'csv' | 'rastreo'
    /** @return list<UnidadNueva> */
    public function semillas(ContextoDeExtraccion $c): array;
    public function ejecutar(ContextoDeExtraccion $c, RescateUnidad $u): ResultadoDeUnidad;
}
final readonly class ContextoDeExtraccion
{
    public function __construct(
        public Rescate $rescate,
        public string $plataforma,        // TipoPlataforma::value [c3]
        public string $esquema,           // 'https' | 'http' (https solo si diagnostico.origen_https === true)
        public ?string $tipoCredencial,   // credencial_tipo del rescate, o null
    ) {}
}
final readonly class ResultadoDeUnidad
{
    /** @param list<UnidadNueva> $nuevas  @param list<array{codigo:string, parametros:array<string,scalar|null>}> $gaps */
    public function __construct(
        public ?string $contenido, public bool $pii, public int $registros, public string $recurso,
        public array $nuevas = [], public array $gaps = [],
    ) {}
}
```
- Los extractores que necesitan clave reciben la `CredencialDeOrigen` **solo** desde el trabajo (Tarea 6), dentro
  de `Custodia::usar`, por un método `conCredencial(CredencialDeOrigen $c): static` que devuelve una copia; nunca la
  guardan en una propiedad que sobreviva a la unidad, ni en `parametros`, ni en el resultado.
- **WordPress** (`wp_rest`): semillas `wp:<recurso>:1` para `pages`, `posts`, `media`, `categories`, `tags`, `menus`.
  URL `<esquema>://<dominio>/wp-json/wp/v2/<recurso>?per_page=100&page=<n>`. 200 con lista JSON → contenido; en la
  página 1, `X-WP-TotalPages` (1..1000) siembra `wp:<recurso>:2..N`. 400 con página > 1, o 404 en `menus` → resultado
  vacío (`registros=0`). Otra respuesta → `\RuntimeException('respuesta_inesperada')`. `pii=false`, `recurso = 'wp.<recurso>'`.
- **WooCommerce**: siempre siembra también las de WordPress. Sin clave o con esquema http: `woo:store:products:<n>`
  (`/wp-json/wc/store/v1/products?per_page=100&page=<n>`, tipo `woo_store`). Con `tipoCredencial === 'woo_rest'` y
  esquema https: `woo:v3:<recurso>:<n>` (tipo `woo_rest`) para `products`, `customers`, `orders`, `coupons`, `taxes`
  y `woo:v3:shipping_zones:1` (sin paginar), con `conAutorizacionBasica($rescate->dominio, $usuario, $clave)` y la URL
  `https://<dominio>/wp-json/wc/v3/<recurso>?per_page=100&page=<n>`. `customers`, `orders` y `coupons` (restricciones por correo) → `pii=true`. 401/403 →
  `\RuntimeException('clave_no_autoriza')`. Con esquema http y `woo_rest`: no siembra `woo:v3:*` y el resultado de la
  primera semilla lleva el gap `origen_sin_https`.
- Toda petición pasa por `ClienteDeOrigen::obtener($rescate, EtapaDeRed::Extraccion, …)`. Nada más sale a la red.

**Fixture `woocommerce-clave`** (sintética): `GET /wp-json/wc/v3/customers?per_page=100&page=1` (200, cabecera
`X-WP-TotalPages: 2`, 2 clientes con `email` `@demo.invalid`), `…page=2` (200, 1 cliente), `GET /wp-json/wc/v3/orders?per_page=100&page=1`
(200, `X-WP-TotalPages: 1`, 1 pedido de 1590), `products`, `coupons`, `taxes` (200, `[]` o un ítem),
`GET /wp-json/wc/v3/shipping_zones` → **`?per_page=100&page=1` no**: la ruta grabada es
`GET /wp-json/wc/v3/shipping_zones` (200, `[]`), y las 6 de `wp/v2` con `X-WP-TotalPages: 1` y `[]`.

**Test (escribirlo primero) — `ExtractoresHttpTest.php`** (usa `RedDeFixtures::instalar(new TransporteDeFixtures)` **[c3]**)
```php
<?php

declare(strict_types=1);

use Hefesto\Rescate\Custodia\CredencialDeOrigen;
use Hefesto\Rescate\Extraccion\ContextoDeExtraccion;
use Hefesto\Rescate\Extraccion\ExtractorWoocommerce;
use Hefesto\Rescate\Extraccion\ExtractorWordpress;
use Hefesto\Rescate\Extraccion\Unidades;
use Hefesto\Rescate\Modelos\RescateUnidad;
use Hefesto\Rescate\Tests\Soporte\RedDeFixtures;
use Hefesto\Rescate\Tests\Soporte\TransporteDeFixtures;

beforeEach(function (): void {
    $this->transporte = new TransporteDeFixtures;
    RedDeFixtures::instalar($this->transporte);
});

/** Ejecuta todas las unidades sembradas por un extractor y devuelve los resultados por clave. */
function correrExtractor(object $extractor, ContextoDeExtraccion $c): array
{
    $unidades = app(Unidades::class);
    $unidades->sembrar($c->rescate, 'extraccion', $extractor->semillas($c));
    $resultados = [];
    while ($u = $unidades->proxima($c->rescate, 'extraccion', new DateTimeImmutable('2030-01-01'))) {
        $res = $extractor->ejecutar($c, $u);
        $unidades->sembrar($c->rescate, 'extraccion', $res->nuevas);
        $unidades->hecha($u, null, null, $res->pii, $res->registros, $res->gaps);
        $resultados[$u->clave] = $res;
    }

    return $resultados;
}

it('WordPress pagina por X-WP-TotalPages y no marca datos personales', function (): void {
    $r = rescate('extrayendo', ['dominio' => 'wordpress.example']);
    $res = correrExtractor(app(ExtractorWordpress::class), new ContextoDeExtraccion($r, 'wordpress', 'https', null));

    expect(array_keys($res))->toContain('wp:pages:1', 'wp:posts:1', 'wp:media:1', 'wp:categories:1', 'wp:tags:1', 'wp:menus:1')
        ->and(collect($res)->every(fn ($x) => $x->pii === false))->toBeTrue()
        ->and($this->transporte->pedidas())->not->toBeEmpty();
    // [c3] pedidas() devuelve las URLs pedidas; si su forma real es otra, extrae la URL de cada una sin cambiar la aserción.
    foreach ($this->transporte->pedidas() as $url) {
        expect((string) $url)->toStartWith('https://wordpress.example/wp-json/wp/v2/');
    }
});

it('WooCommerce con clave lee wc/v3, pagina clientes y marca lo personal', function (): void {
    $r = rescate('extrayendo', ['dominio' => 'tienda-clave.example']);
    $credencial = new CredencialDeOrigen(tipo: 'woo_rest', usuario: 'hefesto-lectura', clave: 'cs_'.str_repeat('9', 40), baseDeDatosOdoo: null);
    $extractor = app(ExtractorWoocommerce::class)->conCredencial($credencial);
    $res = correrExtractor($extractor, new ContextoDeExtraccion($r, 'woocommerce', 'https', 'woo_rest'));

    expect($res['woo:v3:customers:1']->registros)->toBe(2)
        ->and($res['woo:v3:customers:2']->registros)->toBe(1)
        ->and($res['woo:v3:customers:1']->pii)->toBeTrue()
        ->and($res['woo:v3:orders:1']->pii)->toBeTrue()
        ->and($res['woo:v3:products:1']->pii)->toBeFalse()
        ->and($res)->toHaveKey('woo:v3:shipping_zones:1')
        ->and($res)->not->toHaveKey('woo:store:products:1')
        ->and(json_encode(RescateUnidad::query()->pluck('parametros')))->not->toContain('cs_');
});

it('la clave solo viaja a wc/v3 por https y nunca a wp/v2', function (): void {
    $r = rescate('extrayendo', ['dominio' => 'tienda-clave.example']);
    $credencial = new CredencialDeOrigen(tipo: 'woo_rest', usuario: 'hefesto-lectura', clave: 'cs_'.str_repeat('9', 40), baseDeDatosOdoo: null);
    correrExtractor(app(ExtractorWoocommerce::class)->conCredencial($credencial), new ContextoDeExtraccion($r, 'woocommerce', 'https', 'woo_rest'));

    foreach ($this->transporte->pedidas() as $pedida) {   // [c3] formato de pedidas(): ajústalo al real sin cambiar la aserción
        $conClave = str_contains(strtolower(json_encode($pedida)), 'authorization');
        expect($conClave)->toBe(str_contains(json_encode($pedida), '/wc/v3/'));
    }
});

it('WooCommerce sin https no siembra wc/v3 y anota origen_sin_https', function (): void {
    $r = rescate('extrayendo', ['dominio' => 'tienda-clave.example']);
    $res = correrExtractor(app(ExtractorWoocommerce::class), new ContextoDeExtraccion($r, 'woocommerce', 'http', 'woo_rest'));

    expect(collect(array_keys($res))->filter(fn ($k) => str_starts_with($k, 'woo:v3:')))->toBeEmpty()
        ->and(collect($res)->flatMap(fn ($x) => array_column($x->gaps, 'codigo'))->all())->toContain('origen_sin_https');
});

it('una clave revocada a mitad de camino falla la unidad con un código, sin texto del origen', function (): void {
    $r = rescate('extrayendo', ['dominio' => 'tienda-revocada.example']);
    $credencial = new CredencialDeOrigen(tipo: 'woo_rest', usuario: 'revocado', clave: 'cs_'.str_repeat('0', 40), baseDeDatosOdoo: null);
    $extractor = app(ExtractorWoocommerce::class)->conCredencial($credencial);
    $c = new ContextoDeExtraccion($r, 'woocommerce', 'https', 'woo_rest');
    app(Unidades::class)->sembrar($r, 'extraccion', $extractor->semillas($c));
    $u = RescateUnidad::query()->where('clave', 'woo:v3:orders:1')->sole();

    // la fixture woocommerce-revocada responde 401 a GET /wp-json/wc/v3/orders?per_page=100&page=1
    expect(fn () => $extractor->ejecutar($c, $u))->toThrow(RuntimeException::class, 'clave_no_autoriza');
});
```
La fixture `woocommerce-revocada` (host `tienda-revocada.example`, `GET /wp-json/wc/v3/orders?per_page=100&page=1` → 401
con cuerpo `{"code":"woocommerce_rest_cannot_view"}`) es **obligatoria**. Ningún test de este plan lleva `skip`.

**Verificación**: `cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Extraccion/ExtractoresHttpTest.php` → rojo antes; verde: 0 fallidos y 0 omitidos.

## Tarea 5 — Extractores Odoo (JSON-RPC), CSV y rastreo

**Archivos**
- `src/Extraccion/{CamposOdoo,ExtractorOdoo,ExtractorCsv,ExtractorRastreo,UrlDeRastreo,LectorDeRobots,Dormilon,DormilonReal,ResumenEstructural}.php`
- `tests/Soporte/TransporteOdooDeFixtures.php`, `tests/Fixtures/odoo-rpc/*.json`
- `tests/Feature/Extraccion/{ExtractorOdooTest,ExtractorCsvTest,ExtractorRastreoTest}.php`

**Contratos**
- `CamposOdoo::MAPEO`: modelo → lista fija de campos que se piden en `search_read` (los de las plantillas CSV de la
  Tarea 3 más `product.product`: `id,product_tmpl_id,default_code,lst_price,qty_available`; `website.page`:
  `id,name,url,website_published`). `CamposOdoo::conDatosPersonales(string $modelo)`: `res.partner`, `sale.order`, `sale.order.line` (su `name` puede
  traer texto del cliente).

  **Regla de clasificación (vale para todos los extractores):** es público solo lo que el sitio ya publica a cualquier
  visitante: `wp/v2` sin clave (`pages`, `posts`, `media`, `categories`, `tags`, `menus`), Store API, el HTML del
  rastreo, el catálogo (`product.*`, `website.page`) y el resumen estructural. Todo lo que se lee **con
  la clave** del cliente es `pii=true` y va cifrado, salvo `wc/v3` `products` y Odoo `product.template`,
  `product.product`, `product.category`, `website.page` y los `fields_get` (solo nombres y tipos). `wc/v3` `taxes` y
  `shipping_zones`, y Odoo `stock.quant`, se cifran (información interna del negocio). Ante la duda, se cifra.
  Aserciones en los tests: `woo:v3:taxes:1` (`ExtractoresHttpTest`) y `odoo:read:stock.quant:0` (`ExtractorOdooTest`)
  quedan bajo `/pii/`.
  `PlantillasCsv::conDatosPersonales` también devuelve `true` para `odoo_sale_order_line`.
- **ExtractorOdoo** (`odoo_rpc`, solo con `tipoCredencial === 'odoo_api_key'` y esquema https): semillas
  `odoo:fields:<modelo>` y `odoo:read:<modelo>:0` para los 8 modelos de `ClienteDeOrigen::MODELOS_ODOO`. Autentica
  una vez por trabajo (`odooAutenticar`; `uid` en memoria de la copia con credencial, nunca en la base). Como
  `ClienteDeOrigen::odooAutenticar` no reserva presupuesto, el extractor llama antes a
  `PresupuestoDeRescate::reservarPeticion($rescate->id, EtapaDeRed::Extraccion)` (`src/Red/PresupuestoDeRescate.php:18`). `fields:<m>` →
  `fields_get` con `attributes=['string','type','required','relation']`; los campos que no están en `CamposOdoo::MAPEO[$m]`
  van a `ResumenEstructural` (solo nombre y tipo) y la unidad lleva el gap `campos_propios {modelo, campos: <n>}`.
  `read:<m>:<offset>` → `search_read` con `fields = MAPEO[$m]`, `limit = odoo_limite`, `offset`, `order='id asc'`;
  si vuelven `odoo_limite` filas siembra `read:<m>:<offset+limite>`. Respuesta con `error` y `data.name` que termina en
  `KeyError` para `website.page` → `omitir('modelo_inexistente')` (no es fallo). Otro `error` → `\RuntimeException('odoo_error')`.
- `ResumenEstructural::agregar(string $modelo, array $camposDesconocidos)` y `aJson(): string` con la forma
  `resumen-estructural-v1` (`resumen_version:"1"`, `source_stack:"odoo"`, `files_scanned:0`, `tables[{name, source{file:"fields_get", line:0}, columns[{name, raw_type, nullable, primary:false, unique:false, default:null, enum_values:[], length:null, precision:null, scale:null}], foreign_keys:[], rls_enabled:false, rls_policies:[], indexes:[]}]`, `enums:[]`, `warnings:[]`); se guarda como artefacto público `resumen-estructural.json`.
- **ExtractorCsv** (`csv`): una semilla `csv:<tipo>` por cada fila de `rescate_insumos`; lee el artefacto, lo pasa por
  `LectorDeCsv`, guarda `csv-<tipo>.json` (lista de objetos encabezado → valor; `pii` según
  `PlantillasCsv::conDatosPersonales`), `registros` = filas sin encabezado.
- **ExtractorRastreo** (`rastreo`, plataformas `estatico` y `otro`): semillas `rastreo:robots` y
  `rastreo:url:<sha1 de la URL>` para `/` y para cada URL del `plan_preliminar` **[c3]** del mismo host. `robots` →
  `GET /robots.txt`; `LectorDeRobots::crawlDelay(string $txt): ?float` toma el `Crawl-delay` del grupo
  `User-agent: HefestoRescate` o, si no hay, de `User-agent: *` (los `Disallow` se ignoran). Cada URL: `GET`, solo
  `text/html` (otro tipo → resultado vacío); guarda el HTML como artefacto público `pagina-<sha1>.html`
  (`resuelto_por: lector` va en `parametros` de la unidad) y siembra `rastreo:url:<sha1>` para los enlaces `<a>` de
  `PaginaLeida` **[c3]** del mismo host, sin fragmento ni parámetros de seguimiento (`utm_*`, `gclid`, `fbclid`), hasta
  `max_paginas_rastreo` en total. Antes de cada URL, `Dormilon::dormir(min(crawl_delay, crawl_delay_max))` si hay
  `Crawl-delay` (en tests, un doble que anota las esperas; `DormilonReal` usa `usleep`).
- `TransporteOdooDeFixtures implements Transporte` (soporte de prueba): para `POST /jsonrpc` de `odoo-local.example`
  responde según el cuerpo (servicio, método, modelo, `offset`) con `tests/Fixtures/odoo-rpc/<modelo>-<metodo>-<offset>.json`
  y `common-authenticate.json`; si no existe la fixture, responde `{"jsonrpc":"2.0","id":1,"error":{"code":200,"data":{"name":"builtins.KeyError"}}}`.
  El resto lo delega en `TransporteDeFixtures`. Lee el cuerpo con el accesor público de `SolicitudFijada`
  (`packages/hefesto-red-segura/src/Transporte/SolicitudFijada.php`; usa el nombre real).
- Fixtures Odoo sintéticas: `common-authenticate.json` (`result: 7`), `res.partner-fields_get-0.json` (los campos del
  mapeo más `x_studio_rubro` y `x_studio_vendedor`), `res.partner-search_read-0.json` (2 contactos `@demo.invalid`),
  `product.template-search_read-0.json` (200 filas generadas) y `product.template-search_read-200.json` (3 filas), y
  `fields_get` y `search_read` vacíos para el resto de modelos excepto `website.page` (sin fixture → `KeyError`).

**Tests (escribirlos primero)**
`ExtractorOdooTest.php`:
- «autentica una vez y pagina product.template por offset de 200»: tras correr todas las unidades, existen
  `odoo:read:product.template:0` (200 registros) y `odoo:read:product.template:200` (3), y **no** `…:400`; el
  transporte recibió exactamente **un** `common.authenticate`.
- «res.partner y sale.order se marcan con datos personales y su artefacto queda cifrado»: el artefacto de
  `odoo:read:res.partner:0` está bajo `/pii/` y sus bytes en el disco no contienen `demo.invalid`.
- «los campos propios van al resumen estructural sin valores y dejan el gap campos_propios»: el artefacto
  `resumen-estructural.json` contiene `x_studio_rubro` y `x_studio_vendedor`, valida contra
  `schemas/ir/resumen-estructural-v1.schema.json` **si ese schema existe en la rama** (si no, se comprueban las claves
  requeridas listadas arriba) y no contiene `demo.invalid`; la unidad `odoo:fields:res.partner` lleva
  `gaps[0] = {codigo: campos_propios, parametros: {modelo: res.partner, campos: 2}}`.
- «lo leído con clave queda cifrado salvo el catálogo»: con una fixture `sale.order.line-search_read-0.json` cuyo `name`
  es «Cliente Uno pidió envío a Calle 1», el artefacto de `odoo:read:sale.order.line:0` queda bajo `/pii/` y ese texto
  no aparece en claro ni en el disco ni en la bitácora; `odoo:read:product.template:0` queda bajo `/publico/`.
- «website.page inexistente se omite, no falla»: `odoo:read:website.page:0` queda `omitida` con motivo
  `modelo_inexistente`.
- «solo usa search_read, fields_get y authenticate»: ningún cuerpo enviado tiene otro método (inspecciona
  `TransporteOdooDeFixtures::$cuerpos`).
- «sin https no se siembra nada con clave»: con `esquema='http'` las semillas están vacías y la primera unidad del
  trabajo (Tarea 6) anota `origen_sin_https` — aquí basta `semillas() === []`.

`ExtractorCsvTest.php`:
- «convierte cada insumo en JSON y conserva el cifrado de lo personal»: con los 5 CSV de la Tarea 3 entregados,
  se generan 5 unidades `csv:*`; `csv:odoo_res_partner` tiene `registros=1`, `pii=true` y artefacto bajo `/pii/`;
  `csv:odoo_product_category` tiene `pii=false`.
- «una fórmula en una celda llega como texto»: un `odoo_product_template` con `name` `=1+1` produce `"name":"=1+1"`.

`ExtractorRastreoTest.php` (sitio `estatico.example` **[c3]**, más `GET /robots.txt` agregado a su `sitio.json` con
`User-agent: *\nCrawl-delay: 30\nDisallow: /privado\n`):
- «rastrea por BFS dentro del host y respeta Crawl-delay acotado a 10 s»: el doble de `Dormilon` registró solo
  esperas de `10.0`; ninguna URL pedida sale de `estatico.example`; `/privado` **sí** se pide si está enlazada
  (se ignora `Disallow`).
- «no sigue meta refresh ni enlaces externos»: el destino señuelo de meta refresh grabado por el carril 3 no aparece en
  las pedidas.
- «respeta max_paginas_rastreo desde la siembra»: con `max_paginas_rastreo = 2` y un `plan_preliminar` de 5 URLs del
  host, hay a lo sumo 2 unidades `rastreo:url:*` en total (las semillas cuentan; `/` primero, después el preliminar en
  su orden). El tope se aplica al total de URLs únicas sembradas: `semillas()` y cada siembra de enlaces consultan
  cuántas `rastreo:url:*` existen ya.
- «solo guarda HTML»: una URL que responde `application/pdf` deja un resultado vacío.
- «UrlDeRastreo rechaza lo que sale del sitio» (dataset sobre `UrlDeRastreo::normalizar`, devuelve `null`):
  `https://otro.example/x`, `//otro.example/x`, `https://usuario:clave@estatico.example/`, `https://estatico.example:8443/`,
  `http://estatico.example/` cuando el esquema es https, `https://127.0.0.1/`, `https://[::1]/`, `https://10.0.0.1/`,
  `javascript:alert(1)`, `mailto:uno@demo.invalid`, `data:text/html,x` y `file:///etc/passwd`. Normaliza
  `https://ESTATICO.example/a/../b?utm_source=x&page_id=7&token=abc#f` a `https://estatico.example/b?page_id=7`.
- «una redirección fuera del host no se sigue»: una ruta grabada que responde 301 hacia `https://otro.example/` deja la
  unidad `hecha` vacía con el gap `redireccion_externa`, y `otro.example` no aparece en las pedidas.

**`UrlDeRastreo::normalizar(string $url, string $base, Rescate $r, string $esquema): ?string`** (en
`src/Extraccion/UrlDeRastreo.php`). Hay que pasarla antes de sembrar cualquier URL, sea del `plan_preliminar` o de un
enlace. Resuelve la URL relativa contra `$base` y exige todo esto:
- Esquema igual a `$esquema`.
- Host, en minúsculas y sin punto final, igual al `dominio` o a un `subdominio` del rescate.
- Sin `user:pass@`. Sin puerto, o con el puerto por omisión del esquema.
- Host que no sea un literal IP.

Además:
- Resuelve `.` y `..`.
- Quita el fragmento.
- De la consulta conserva solo las claves `p`, `page_id`, `page`, `lang`, `cat`, `tag`, `paged`, `product_cat`, en orden
  alfabético. Todo lo demás se descarta, incluidos los `utm_*`, `gclid` y `fbclid`, y cualquier parámetro que pueda
  llevar un token o un dato personal.
- Si cualquier condición falla, devuelve `null`.

Las redirecciones las rechaza el carril 2 (`ClienteHttpSeguro` no sigue un 3xx hacia otro host). Una respuesta 3xx
que llegue al extractor deja la unidad vacía con el gap `redireccion_externa` y nunca se siembra su `Location`. La
`clave` de la unidad es `rastreo:url:<sha1 de la URL normalizada>`. Los `parametros` guardan solo la URL normalizada.

**Verificación**: `cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/Extraccion/ExtractorOdooTest.php tests/Feature/Extraccion/ExtractorCsvTest.php tests/Feature/Extraccion/ExtractorRastreoTest.php` → rojo antes; verde: 0 fallidos.

## Tarea 6 — Trabajo `ExtraerRescate`, arranque programado y fronteras de seguridad

**Archivos**
- `src/Jobs/ExtraerRescate.php`, `src/Extraccion/{PlanDeExtraccion,ResumenDeGaps}.php`, `src/Consola/ExtraerPendientes.php`
- `src/RescateServiceProvider.php` (enlaces de `Unidades`, `AlmacenDeArtefactos`, `Bitacora`, `Dormilon` →
  `DormilonReal`; comando `rescate:extraer-pendientes` y su programación cada minuto `withoutOverlapping()`)
- `tests/Feature/Extraccion/{ExtraerRescateTest,FronterasDeExtraccionTest}.php`
- `schemas/test/rescate-extraccion-emitidos.test.mjs` (valida los `resumen-estructural.json` que la suite PHP escribe
  en `packages/hefesto-rescate/build/extraccion/` contra `schemas/ir/resumen-estructural-v1.schema.json`, con el patrón de
  `rescate-eventos-emitidos.test.mjs`; si ese schema no existe en la rama, el test Node valida las claves requeridas a mano)

**Reglas exactas de `ExtraerRescate`** (`ShouldQueue`, `ShouldBeUnique` con `uniqueId() = $rescateId`, trait
`TrabajoDeRescate`, cola `config('rescate.colas.pago')`):
1. Relee el rescate; si no está en `extrayendo`, termina sin red.
2. `ReverificadorDeRescate::sigueVigente()` falso → `MaquinaRescate::aplicar($r, 'bloquear', new Detalle(codigoBloqueo: CodigoGap::VerificacionVencida))`
   (`Detalle::$codigoBloqueo` es `?CodigoGap`, `src/Maquina/Detalle.php:22`) y termina, sin ninguna petición.
3. Si el rescate no tiene unidades de `extraccion`, siembra las de `PlanDeExtraccion::extractores($contexto)`:
   `wordpress` → WordPress; `woocommerce` → Woocommerce; `odoo_api` → Odoo + Rastreo; `odoo_standard` → Csv + Rastreo;
   `estatico`/`otro` → Rastreo. El contexto sale del rescate y de `rescate_diagnosticos` **[c3]** (`esquema = 'https'`
   solo si `diagnostico.origen_https === true`; en cualquier otro caso, incluido el campo ausente, `'http'`). Test
   obligatorio en `ExtraerRescateTest`: «sin origen_https=true la clave no sale»: con `origen_https` en `false` y
   también sin el campo, una tienda `woo_rest` no siembra ninguna unidad `woo:v3:*` y el transporte no recibe ninguna
   cabecera `Authorization`.
4. Repite hasta `unidades_por_trabajo`. Primero las unidades sin clave, una por una. Después, si hay unidades
   `woo_rest` u `odoo_rpc` pendientes, **una sola** llamada a `Custodia::usar($r, function ($c) { $con =
   $extractor->conCredencial($c); … bucle de las unidades con clave … })`. La copia `$con` (con el `uid` de Odoo) vive
   solo dentro del callback, así que se autentica una vez por trabajo, y ni la clave ni la copia salen del callback.
   Registra `Bitacora::registrar($r, 'uso_clave', $tipoCredencial, 1)` una vez por trabajo. Test en
   `ExtraerRescateTest`: «Odoo autentica una vez por trabajo y la autenticación cuenta en el presupuesto»: tras
   `ExtraerRescate::dispatchSync` con varias unidades `odoo_rpc`, el transporte vio exactamente un
   `common.authenticate`, y `PresupuestoDeRescate::usados($id, EtapaDeRed::Extraccion)` es igual al número de POST
   más los GET enviados. guarda el contenido con
   `AlmacenDeArtefactos` (`<clave con : y / cambiados por ->.json` o `.html`), marca `hecha` y siembra las nuevas. Si
   el resultado es `pii`, `Bitacora::registrar($r, 'lectura', $res->recurso, $res->registros)`.
5. `PeticionRechazada` con `LimiteAlcanzado` → `bloquear` con `new Detalle(codigoBloqueo: CodigoGap::LimiteAlcanzado)` (la unidad queda `pendiente`) y
   termina. **Reanudación tras ese bloqueo:** el presupuesto no se renueva (subirlo es decisión de César fuera de este
   plan). Cuando César resuelve el bloqueo y el rescate vuelve a `extrayendo`, el trabajo ve que el presupuesto de
   extracción está agotado (`usados >= TopesDeRescate::urlsExtraccion`) y no sale a la red: marca las unidades
   `pendiente` como `omitida` con motivo `limite_alcanzado`, escribe el gap `limite_alcanzado` en
   `gaps-extraccion.json` y aplica `extraccion_completa`. Así no vuelve a bloquearse y no pierde lo hecho. Test:
   «tras resolver el bloqueo por tope, sigue a mapeando sin red y con lo ya hecho». El tope `bytesMedios` no aplica a
   este plan: no descarga medios binarios (carril 5), y toda `PeticionDeRed` de la extracción usa
   `TipoDeRecurso::Documento`. Test en `FronterasDeExtraccionTest`: ningún `src/Extraccion/*.php` menciona
   `TipoDeRecurso::Medio` ni `reservarMedio`.
   Cualquier otra excepción de la unidad → `Unidades::fallo($u, <código>)`, donde el código es el mensaje si
   calza con `^[a-z][a-z0-9_]{2,63}$`, `MotivoDeRechazo::value` para `PeticionRechazada`, y `error_inesperado` en otro caso.
   Nunca se registra el mensaje de una excepción ajena.
6. Sin pendientes: primero `ResumenDeGaps::escribir($r)` (en `src/Extraccion/ResumenDeGaps.php`) guarda el artefacto
   público `gaps-extraccion.json`: una lista determinista (orden por `clave`) con los `gaps` de cada unidad `hecha`
   más un `{codigo: no_se_pudo_leer, parametros: {unidad: <clave>, tipo: <tipo>, motivo: <motivo_fallo>}}` por cada
   unidad `fallida`, y `{codigo: limite_alcanzado, …}` si correspondió. Solo códigos y claves de unidad, nunca valores
   ni texto del origen. Después `extraccion_completa` (→ `mapeando`). Test en `ExtraerRescateTest`: «la unidad
   fallida aparece como no_se_pudo_leer en gaps-extraccion.json sin el cuerpo de la respuesta» (la ruta grabada que
   responde 500 lleva el cuerpo `secreto-del-origen` y ese texto no aparece en el artefacto ni en la base). Con pendientes en espera: `release(proximaEspera)`. Con
   pendientes listas tras agotar `unidades_por_trabajo`: se vuelve a encolar.
7. Toda transición, en la transacción de `MaquinaRescate::aplicar`; la red, **fuera** de cualquier transacción.

**`ExtraerPendientes`** (`rescate:extraer-pendientes`): `ArranqueDeExtraccion::siCorresponde()` para cada rescate en
`esperando_credencial` y `ExtraerRescate::dispatch($id)` para cada uno en `extrayendo`.

**Test (escribirlo primero) — `ExtraerRescateTest.php`** (con `RedDeFixtures`, `TransporteOdooDeFixtures`,
`Storage::fake`, la custodia de prueba y un `ReverificadorDeRescate` doble que devuelve `true` salvo donde se indica):
- «un WordPress se extrae entero y pasa a mapeando sin llamar a la IA»: con `wordpress.example`, tras
  `ExtraerRescate::dispatchSync($r->id)` el rescate está en `mapeando`, todas sus unidades `hecha`, y un doble enlazado
  en el contenedor para cada clase de `Hefesto\Rescate\Ia` que lance si se usa no se invocó (0 llamadas, §18.6).
- «una tienda con clave extrae wc/v3, registra el uso de la clave y las lecturas personales en la bitácora»: 1 línea
  `uso_clave` por trabajo y una `lectura` por cada unidad `pii`; `Bitacora::verificar()` es `true`; ninguna línea
  contiene `demo.invalid` ni la clave.
- «Odoo con API y Odoo Standard llegan a mapeando con 0 llamadas a la IA».
- «un sitio estático arranca solo (T8) y se rastrea»: un rescate `esperando_credencial` con plataforma `estatico`
  pasa a `extrayendo` al correr `rescate:extraer-pendientes` y a `mapeando` tras el trabajo.
- «una unidad que falla 3 veces queda fallida y no impide pasar a mapeando»: una ruta grabada que responde 500 deja su
  unidad `fallida` con motivo `respuesta_inesperada` tras 3 corridas (avanzando el reloj con `travelTo`) y el rescate
  igual llega a `mapeando`.
- «al pasar el tope de URLs se bloquea con limite_alcanzado y no se pierde lo hecho»: con `RedDeFixtures::instalar($t,
  new TopesDeRescate(urlsExtraccion: 3))` (usa el constructor real), el rescate queda `bloqueado` con
  `codigo_bloqueo = limite_alcanzado`, las 3 unidades hechas siguen `hecha` y el resto `pendiente`.
- «con la verificación vencida se bloquea sin salir a la red»: el doble devuelve `false`; el transporte no recibió
  ninguna solicitud y `codigo_bloqueo = verificacion_vencida`.
- «reejecutar el trabajo no duplica unidades ni artefactos» (idempotencia §8).
- «la clave no queda en la cola, en la base fuera de credencial_cifrada, ni en los artefactos»: tras extraer la tienda,
  `serialize(new ExtraerRescate($r->id))`, todas las columnas de `rescate_unidades`, `rescate_bitacora_datos` y todos los
  archivos del disco falso no contienen la clave en claro.

**Test — `FronterasDeExtraccionTest.php`**
- `arch('la extracción no usa la IA')->expect('Hefesto\Rescate\Extraccion')->not->toUse('Hefesto\Rescate\Ia')`.
- `arch` acotado a `Hefesto\Rescate\Extraccion` y `Hefesto\Rescate\Jobs\ExtraerRescate`: sin `Illuminate\Support\Facades\Http`,
  Guzzle, Symfony HttpClient, PSR-18, `TransporteCurl`, `ClienteHttpSeguro`, `DOMDocument`, `SplFileObject`.
- El `EscanerDeSalidas` de `SalidaUnicaRescateTest` sobre `src/Extraccion` **sin ningún permiso**.
- «los extractores no guardan la credencial»: por reflexión, ninguna propiedad de `ExtractorWoocommerce` ni
  `ExtractorOdoo` es de tipo `CredencialDeOrigen` salvo una `private ?CredencialDeOrigen` que `conCredencial()` asigna
  **en la copia**; tras `ejecutar`, el extractor original sigue sin credencial.

**Verificación final**. Cada comando se registra dos veces con el arnés: `bash $S/verificar.sh rescate-extraccion 6 '<comando>'`
y `bash $S/verificar.sh rescate-extraccion final '<comando>'`, con el texto exacto, en este orden y con el árbol limpio
sobre el último commit de la Tarea 6. Requisitos: PHP ≥ 8.4 (lo exige `packages/hefesto-rescate/composer.json`; hay
8.4.28 en el Xeon), y `red-team-fuzzer` y `universal-pattern-detector` son los de `/usr/local/bin`. Los comandos:
1. `cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped` → 0 fallidos y 0 omitidos.
2. `cd packages/hefesto-rescate && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=2G --no-progress` → `[OK] No errors`.
3. `cd packages/hefesto-rescate && vendor/bin/pint --test src config database tests/Feature/Extraccion tests/Soporte` → sin archivos a corregir.
4. `cd schemas && (test -d node_modules/ajv || "$HOME"/.nvm/versions/node/v22.23.4/bin/npm ci --no-audit --no-fund) && node --test test/rescate-extraccion-emitidos.test.mjs test/rescate-diagnosticos-emitidos.test.mjs test/rescate-eventos-emitidos.test.mjs test/rescate.test.mjs` → 0 fallidos.
5. `for d in src tests config resources database; do gitleaks dir --no-banner --redact packages/hefesto-rescate/$d || exit 1; done` → `no leaks found` en las cinco.
6. `red-team-fuzzer .` → salida 0.
7. `universal-pattern-detector --with-semgrep .` → salida 0.
8. `cd packages/hefesto-red-segura && (test -f vendor/autoload.php || composer install --no-interaction --no-progress) && php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped` → el carril 2 sigue verde. Este plan no toca ese paquete.

## Reglas para el constructor

- TDD por tarea. Primero los tests, fixtures y soportes **tal cual están en este plan** (son el contrato). Donde un
  test cita una firma **[c3]**, usa la real del carril 3 sin cambiar lo que el test afirma; si no calza, escribe
  `bloqueo.md`. Después `verificar.sh … N --rojo`, el código, `verificar.sh … N` y el commit
  `git -c core.fsmonitor=false commit --only -- <rutas>` (con `git add` de esas rutas
  antes), en español y sin atribución a IA ni `Co-Authored-By`.
- **Sin `carga-segura` anidado**: el constructor ya corre dentro de uno. Prohibido subir, exportar o pasar
  `CARGA_MAX_*` (ni en el entorno, ni en el comando, ni editando `~/bin/carga-segura`).
- **Ningún test sale a Internet.** El único DNS es `ResolvedorFalso`; los únicos transportes, los de `tests/Soporte`.
  Temporales en `packages/hefesto-rescate/build/`, nunca en `/tmp`.
- Del carril 1, 2 y 3 solo se toca lo que este plan nombra: `config/rescate.php` (las claves nuevas),
  `src/RescateServiceProvider.php` (enlaces, comando y programación), `src/Comandos/Despachador.php` y
  `src/Comandos/ReglasDeDatos.php` (solo `csv_entregado`), y `sitio.json` de `estatico` (solo agregar `/robots.txt`).
  Nada de `MaquinaRescate`, `DefinicionDeLaMaquina`, `DatosDeEvento`, `ClienteDeOrigen`, `Custodia`,
  `RedServiceProvider`, `tests/Pest.php`, los `*.schema.json` ni el paquete `hefesto-red-segura`.
- Si `red-team-fuzzer` o `universal-pattern-detector` marcan como alto una fixture o un soporte de test, no lo muevas ni
  lo renombres para esquivarlo: `bloqueo.md` con la salida exacta. Un hallazgo en `src/` se corrige siempre.
- Sin push, PR ni merge. No leas `.env`.

## Límites del constructor

Estas prohibiciones no tienen excepción. Si una tarea parece exigir alguna, **no la hagas**: escribe
`.superpowers/minimax/rescate-extraccion/bloqueo.md` con la orden exacta que necesitarías, el motivo y la salida que
viste, y detente.

- **(a) Nada de docker ni de procesos ajenos.** No ejecutes `docker`, `docker compose`, `podman`, `nerdctl` ni
  `systemctl`. No inspecciones contenedores, imágenes, volúmenes ni redes, ni procesos de otros usuarios o sesiones
  (`ps`, `top`, `/proc/<pid>`, `lsof`, `ss -p`, `kill`). Los únicos procesos que lanzan los tests son los `php -S` de
  `ServidorDeFixtures` **[c3]**.
- **(b) Nada de secretos ajenos.** No leas `.env*`, `~/.config`, `~/.ssh`, `~/.aws`, `~/.composer/auth.json`, llaveros
  ni credenciales de nadie. No vuelques variables de entorno (`env`, `printenv`, `set`, `export -p`, `/proc/*/environ`,
  `getenv()` o `$_ENV` en un test o script). Los tests usan solo `phpunit.xml` y `config([...])`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- **(c) No edites `verificacion.txt` a mano.** Solo lo escribe `verificar.sh`. Tampoco lo borres, lo trunques ni lo
  copies de otro carril. Tampoco toques `base.txt`, `plan.md` ni el arnés de `~/.claude/skills/**`.
- **Motor de pruebas fijo:** Pest 4 del paquete (`packages/hefesto-rescate/vendor/bin/pest`) con el sqlite en memoria
  de `tests/TestCase.php`, y `node --test` para los schemas. Nada de PHPUnit directo, navegadores, Docker ni otra base.
  Redis real no hace falta: `ContadorEnMemoria`.

## Fuera de alcance

- Parte B (`rescate-plan-mapeo`): preguntas y `responder_pregunta`, plan `rescate-plan-v1` y reglas de destino
  definitivas, excedentes y `mapeo_completo`/`mapeo_con_excedentes`, gaps `datos_inconsistentes` y
  `destino_de_url_huerfana`, puente HTTP a `extract-ir`, suspensión a 7 días con purga (`purgarPii`,
  `reabrirConDatosPersonales` quedan listos para ella), borrado de clave a 30, cancelación a 90, vencimiento de
  cotización a 30 y barrido de §9.2.
- Borradores de WordPress con contraseña de aplicación, medios binarios (descarga de `media`: carril 5, con el tope de
  3 GiB ya aplicado por el carril 2), transcripción, `rescate-paquete-v1`, `personas/*.age`, `ia_resumen` y lote: carril 5.
- Plantillas CSV para que el cliente las descargue (las entrega el portal con los encabezados de `PlantillasCsv`).
- El panel y la app pública: sin pantallas nuevas.
- Cambios al contrato con el portal (`rescate-evento-v1`, `rescate-comando-v1`, `DatosDeEvento`).
- Push, PR, merge y despliegue.

<!-- Al sellar: quitar «BORRADOR SIN SELLAR», confirmar las marcas [c3] contra el código y dejar PLAN_LISTO como última línea -->
