# Plan candados-cabeceras-csp-r4 — cabeceras de seguridad y CSP servidas de verdad (CAN-W07)

## Correcciones 11-dic

- El PR #19 ya está **fusionado** (2-dic): la verificación final ya no apunta a él. Rama nueva
  `feature/candados-cabeceras-csp-r4` desde el `origin/develop` actual (que avanzó con #22-#28), con los arreglos
  locales de `-rb` traídos por cherry-pick («Paso 0»). El PR nuevo lo abre quien publica; el comando final deduce su
  número con `gh pr list --head`.
- `composer audit` sale en rojo por avisos del 7 y el 9-dic (`laravel/framework` < 13.46.0, `guzzlehttp/guzzle`,
  `nesbot/carbon`): queda como **dependencia explícita** de la entrega, no como salvedad. La entrega espera al carril de
  CVEs del repo.
- Se registra el **rojo de `CasosBordeTest`** contra el candado previo al arreglo (`e31c430`), dentro del worktree y
  con restauración automática del archivo; antes nada demostraba que esos tests habrían fallado.
- Los pendientes de la crítica de Antigravity quedan con **slug futuro** en «Fuera de alcance»
  (`candados-cabeceras-csp-cableado`, `candados-cabeceras-csp-matriz`, `candados-cabeceras-csp-raiz-panel`).
- Este plan **reemplaza** a `candados-cabeceras-csp`, `candados-cabeceras-csp-r2` y `candados-cabeceras-csp-r3`: se
  retiran para que no haya dos entregas sobre la misma rama.
- Todos los comandos, el `bloqueo.md` y los nombres de `carga-segura` pasan al slug `candados-cabeceras-csp-r4`.
- Regla de César (paquete comunitario antes que propio): no aplica; ningún paquete mide dentro de Pest las cabeceras
  que sirve la app.

Repo: `hefesto-laravel-candados` (entidad Hefesto, cuenta `buguenocesar92`). Worktree
`~/ai-worktrees/hefesto-candados-candados-cabeceras-csp`, rama **`feature/candados-cabeceras-csp-r4`** desde el
`origin/develop` del momento de crearla (ver «Paso 0»; el hash queda en el reporte del constructor). Historia: el
carril nació en `feature/candados-cabeceras-csp-rb` desde `origin/develop` @ `641ef01`, base `5adde84`. Origen: `~/Dev/reports/personal/hefesto-paquetes-seguridad-brecha-20261201.md`, tabla
fila 13, carril 3, Anexo C «CAN-W07».

Versión objetivo: candados 0.3.0 (la sube el release). El candado nuevo **no entra en `Candados::todos()`**: varios
sistemas corren la CSP en Report-Only fuera de producción y con `'unsafe-eval'` para Alpine; entra cuando se mida.

## Datos de cliente: no

## Estado al re-sellar (r2, 2-dic)

Este plan es el de `candados-cabeceras-csp` (sellado sobre eb52580), re-sellado como `-r2` con la verificación final adaptada al régimen del 2-dic: el revisor (revision-2.md) aprobó el código y solo pidió la suite completa y PHPStan locales que el anexo prohíbe. No se reconstruye código. La Tarea 1 está construida en 581f66d y la Tarea 2 en bb2b082 (rama `feature/candados-cabeceras-csp`, PR #13). El rojo de ambas quedó registrado en `candados-cabeceras-csp/verificacion.txt` (tarea 1 rojo exit=2; tarea 2 rojo exit=1). En este slug se registran desde cero los verdes puntuales de cada tarea y la verificación final.

## Estado al re-sellar (r3, 2-dic)

Este plan es el de `candados-cabeceras-csp-r2` (sellado sobre 5adde84), re-sellado como `candados-cabeceras-csp-r3` con la verificación final adaptada al régimen del 2-dic. No se reconstruye código. Las tareas ya están construidas en estos commits de la rama `feature/candados-cabeceras-csp-rb` (PR #19):
- 3380bd8 security(candados): candado que mide las cabeceras de seguridad que llegan al navegador
- e31c430 security(candados): fachada, README y CHANGELOG del candado de cabeceras de seguridad
El rojo de cada tarea quedó registrado en `candados-cabeceras-csp-r2/verificacion.txt`. En este slug se registran desde cero los verdes puntuales de cada tarea y la verificación final.

## Estado al re-sellar (10-dic, estado purgado) y corrección de la revisión 1

El estado de este slug se purgó el 10-dic y se restauró a las 18:35 con `base.txt` apuntando a `e31c430` (la HEAD de
entonces), no a la base del carril: con esa base el diff quedaba vacío y la compuerta rechazaba la entrega con «no hay
cambios desde la base». La base correcta es `5adde84`, la que dicen el propio plan («sellado sobre 5adde84»), la
revisión 1 y el espejo de la evidencia («diff contra 5adde8415e3a»). Este plan es el mismo que estaba en el worktree
(idem md5 `645df465badc1567741fba5b57e9aaf6` que el restaurado); no se reconstruyó: se restauró y se volvió a sellar
con la base correcta.

La revisión 1 (Codex, 10-dic) pidió dos correcciones sobre el candado, ya aplicadas en el commit `0dc56cf`:

1. `maxAgeDe()` leía `max-age` con una expresión que aceptaba `not-max-age=31536000`, `max-age=31536000x` y
   comillas sin cerrar: el candado daba por bueno un HSTS que no lo es. Ahora solo cuenta una directiva `max-age`
   propia, con el número completo y las comillas opcionales bien balanceadas.
2. Las excepciones de `$excepcionesCsp` se comparaban respetando mayúsculas: una excepción declarada para
   `'unsafe-eval'` no cubría `'UNSAFE-EVAL'`, que es la misma palabra clave de la CSP. Ahora la comparación no
   distingue mayúsculas y el token original se conserva para el mensaje.

La crítica del plan (Antigravity directo, 11-dic) encontró cinco huecos más del candado, corregidos en el mismo carril:

3. RFC 6797 §6.1.2: si la directiva `max-age` está malformada o se repite, el navegador ignora la cabecera **entera**
   (y con ella el HSTS). `maxAgeDe()` devolvía el primer `max-age` y daba por bueno un HSTS que el navegador no
   aplica. Ahora una cabecera con `max-age` repetido, malformado o ausente vale como si no tuviera `max-age`.
4. CSP 3 §7.7.1: si la CSP de bloqueo trae `frame-ancestors`, esa directiva decide por sí sola y el
   `X-Frame-Options` queda sin efecto. El candado caía al `X-Frame-Options` cuando `frame-ancestors` era
   permisiva: `frame-ancestors *` con `X-Frame-Options: DENY` pasaba en verde siendo vulnerable a clickjacking. Ahora
   manda la CSP, y la directiva vale con **un único** token (`'none'` o `'self'`).
5. `Referrer-Policy` repetida: el navegador las combina con coma y aplica la última, y `headers->get()` solo
   devuelve la primera. Ahora se unen todas antes de leer el valor.
6. La gramática `base64-value` del CSP 3 (la misma para el nonce y para el hash) admite `-` y `_`: el candado
   rechazaba un hash base64url válido y daba un falso positivo.
7. `rutas: []` hacía que los tres métodos no comprobaran nada y dieran luz verde. Ahora una lista de rutas vacía es un
   fallo, no un verde (fail-closed).

El test de aceptación del plan (`tests/Candados/CabecerasDeSeguridadTest.php`) sigue **literal**, sin tocar. Los casos
regresivos van en un archivo nuevo, `tests/Candados/CabecerasDeSeguridadCasosBordeTest.php`: `max-age` malformado,
repetido o con comillas (que no debe contar), `max-age` entre comillas (que sí debe contar, RFC 6797), la palabra
clave de la CSP en mayúsculas (con y sin motivo en la excepción), `frame-ancestors` con `X-Frame-Options`, el
`frame-ancestors` con dos tokens, el `Referrer-Policy` repetido, el hash base64url y las rutas vacías.

Verificación de la corrección (rojo contra el candado previo y verde con el arreglo, en el «Paso 0»; el test de
aceptación y el de adopción se vuelven a correr también, porque el candado cambió):

```bash
bash $S/verificar.sh candados-cabeceras-csp-r4 1 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/CabecerasDeSeguridadCasosBordeTest.php'
```

## Estado al re-sellar (r4, 11-dic)

Este plan es el de `candados-cabeceras-csp-r3` (versión del worktree, con los anexos del 11-dic), re-sellado como
`candados-cabeceras-csp-r4` tras la crítica externa del 11-dic. Lo que cambia:

- El candado base (`3380bd8`, `e31c430`) ya entró a `develop` con el PR #19, fusionado el 2-dic. Los arreglos
  posteriores (`0dc56cf`, `2154377`, el de la normalización de rutas y el de la corrección del README) siguen **solo
  en local**, en `feature/candados-cabeceras-csp-rb`; en GitHub no hay PR con ellos.
- `develop` avanzó (#22-#28). La entrega va en una rama nueva sobre el `develop` actual y en un PR nuevo.
- **Reemplaza y retira** a `candados-cabeceras-csp`, `candados-cabeceras-csp-r2` y `candados-cabeceras-csp-r3`: el
  arquitecto los marca retirados al sellar este. No se entrega nada más desde `-rb`.

## Paso 0 — Rama nueva, arreglos traídos y rojo de los casos borde

Lo hace el constructor, dentro del worktree, antes de las verificaciones de las tareas. Sin `git stash`, sin
`git reset --hard`, sin `git push`.

1. Árbol limpio: `git status --porcelain` vacío. Si no lo está, `bloqueo.md` con la salida y PARA.
2. Rama nueva: `git fetch origin && git switch -c feature/candados-cabeceras-csp-r4 origin/develop`. Anotar en el
   reporte `git rev-parse origin/develop` (es la base del carril r4).
3. Traer los arreglos locales: `git cherry-pick e31c430..feature/candados-cabeceras-csp-rb` (todos los commits de
   `-rb` posteriores a la fachada: `0dc56cf`, `2154377`, la normalización de rutas y el README). Si hay conflicto
   **solo** en `src/Candados.php`, `README.md` o `CHANGELOG.md`, se resuelve conservando ambas partes (ver
   «Dependencias y choques») y `git cherry-pick --continue`. Cualquier otro conflicto: `git cherry-pick --abort`,
   `bloqueo.md` con `git status` y la salida literal, y PARA. Luego, `composer install` como en «Reglas para el
   constructor».
4. Rojo de los casos borde, con el candado **previo al arreglo** (el de `e31c430`, el que entró con el #19) y el test
   nuevo. El comando comprueba que el candado no tenga cambios sin commitear (si los tiene, sale 0 y el rojo no queda
   registrado: es un bloqueo), pone el archivo viejo y lo restaura al salir pase lo que pase:

   ```bash
   bash $S/verificar.sh candados-cabeceras-csp-r4 1 --rojo 'git diff --quiet HEAD -- src/Candados/CabecerasDeSeguridad.php || exit 0; trap "git checkout HEAD -- src/Candados/CabecerasDeSeguridad.php" EXIT; git show e31c430:src/Candados/CabecerasDeSeguridad.php > src/Candados/CabecerasDeSeguridad.php && XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/CabecerasDeSeguridadCasosBordeTest.php 2>&1 | tee /tmp/candados-cabeceras-csp-r4.log; ! grep -qE "[0-9]+ failed" /tmp/candados-cabeceras-csp-r4.log'
   ```

   Después: `git diff --quiet HEAD -- src/Candados/CabecerasDeSeguridad.php` debe salir 0 (archivo restaurado); si
   no, `bloqueo.md` y PARA. El constructor lista en su reporte **qué tests quedaron rojos y por qué** (aserción, no
   error de carga) y anota cuál de los siete defectos de «Estado al re-sellar (10-dic)» **no** tiene un test que haya
   fallado. Un defecto sin rojo no se corrige aquí: se anota.
5. Verde de los casos borde con el candado arreglado: el comando del bloque anterior a esta sección.

## Diagnóstico

- El único candado que lee la CSP es `src/Candados/SinCdnDeFuentesNiIconos.php:97-125`, y solo para buscar cuatro
  hosts de fuentes. Nadie mira `X-Content-Type-Options`, `Referrer-Policy`, `frame-ancestors`/`X-Frame-Options`,
  HSTS, ni `'unsafe-inline'`, `'unsafe-eval'` o `*` en la CSP (`grep -rn "nosniff\|Referrer-Policy\|frame-ancestors\|Strict-Transport" src/`
  sin resultados en `641ef01`).
- La app de prueba (`tests/TestCase.php:172-186` y el panel de `tests/Fixtures/App/Providers/PanelDePruebaProvider.php`)
  **no sirve ninguna cabecera de seguridad**: es el Laravel recién instalado, y por eso es el caso defectuoso real
  del test 1 (sin fixture inventada).
- Patrón técnico: igual que `SinCdnDeFuentesNiIconos`, se pide la ruta con el caso de prueba en curso
  (`Candado::caso()`, `src/Candado.php:78-87`; `CasoDePrueba::get()` y `withServerVariables()`,
  `src/CasoDePrueba.php:62-78`) y se lee lo que de verdad llega al navegador. Ninguna herramienta estática ve esto;
  solo un DAST (ZAP), que no forma parte de la suite.
- Esquema y HSTS: `Request::create()` de Symfony fija `HTTPS` según el esquema de la URL, por eso la comprobación de
  HSTS pide la ruta con la URL `url($ruta)` cambiando el esquema inicial `http://` por `https://` y conservando host
  y path (no se fija el host: así valen `APP_URL` y los paneles con dominio propio).
- CSP nivel 3: si `script-src` trae un `'nonce-…'` o un hash (`'sha256-…'`, `'sha384-…'`, `'sha512-…'`) válidos, el
  navegador **ignora** `'unsafe-inline'`; `'strict-dynamic'` solo cuenta junto a un nonce o hash (se deja por compatibilidad con navegadores viejos).
  En ese caso `'unsafe-inline'` no es un hallazgo. `'unsafe-eval'` nunca se ignora.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un candado nuevo con la forma de los existentes; el análisis
  de la CSP es una función privada de la clase, sin variantes intercambiables.

## Reglas para el constructor (obligatorias)

- Preparación (una vez): `~/bin/carga-segura candados-composer -- composer install --no-interaction --prefer-dist --no-progress`.
  Nunca `composer update` ni `require`. No commitear `composer.lock`.
- Los tests de aceptación se copian **literalmente**. Si uno parece incorrecto, escribir
  `.superpowers/minimax/candados-cabeceras-csp-r4/bloqueo.md` con el motivo y la salida literal; no editarlo.
- Orden por tarea: fixtures + test → `verificar.sh <slug> <N> --rojo '<comando>'` → código mínimo →
  `verificar.sh <slug> <N> '<comando>'` → commit `git -c core.fsmonitor=false commit --only -- <rutas>`.
- Commits en español, Conventional Commits (`security(candados): …`), **sin `Co-Authored-By` ni atribución a IA**.
- **Prohibido** exportar, definir o subir `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` o cualquier `CARGA_MAX_*`, y
  editar `~/bin/carga-segura`, `~/.config/carga-segura.max` o cualquier archivo fuera del worktree (incluida la skill
  `minimax-con-arquitecto-claude`).
- Nada de `git stash`, `git reset --hard`, `git push`, ni leer `.env`.
- PHPStan nivel 8 **sin baseline** y sin `@phpstan-ignore` nuevos en `src/`. `declare(strict_types=1);` en todo
  archivo nuevo.
- No tocar `tests/TestCase.php`, `tests/TestCaseNoCumple.php`, `tests/Pest.php`, `SinCdnDeFuentesNiIconos` ni su test.


- **Mensaje de los fallos (vale para todos los candados de este plan):** el tercer argumento de cada
  `Assert::assertSame([], $fallos, …)` es una frase de encabezado **seguida de `"\n".implode("\n", $fallos)`**, como
  en `src/Candados/SinCdnDeFuentesNiIconos.php:162-166`. Sin eso las líneas quedan en la `ComparisonFailure` y no en
  `getMessage()`, que es lo que miran `toThrow(…, $texto)` y `str_contains($falla->getMessage(), …)`. El encabezado y
  los consejos fijos no nombran ninguna ruta, cabecera, directiva, función, clase ni clave concreta: solo las líneas
  de hallazgo las nombran (si no, un test de ausencia o de presencia pasaría por el texto fijo). Única excepción: lo
  que una regla de este plan pide expresamente en el consejo (p. ej. `publicas:`, `shouldBeStrict`, `Model::unguard()`).

### Restricciones del constructor (regla de dev-8a, 2026-12-01)

- Prohibido `docker` en cualquier forma y la inspección de contenedores o procesos ajenos (`docker inspect`,
  `ps e`, `/proc/<pid>/environ`, etc.).
- Prohibido leer el entorno o las credenciales de otros procesos o contenedores.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- El motor de pruebas queda fijo: Pest (`./vendor/bin/pest` vía `~/bin/carga-segura`), con los comandos exactos de este
  plan. No se cambia por otro ni se agregan opciones que salten pruebas.

## Tarea 1 — Candado `CabecerasDeSeguridad`

Archivos:
- `src/Candados/CabecerasDeSeguridad.php` (nuevo)
- `tests/Candados/CabecerasDeSeguridadTest.php` (nuevo, literal)
- `tests/Candados/CabecerasDeSeguridadCasosBordeTest.php` (nuevo): los casos regresivos que el test de aceptación no
  cubre y que la revisión y la crítica del plan pedieron. Va aparte para que el test de aceptación del plan siga
  **literal**. Su contenido es el de los commits `0dc56cf` (los casos 1 y 2 de la revisión de Codex) y `2154377` (los
  casos 3 a 7 de la crítica del plan), más el commit de la normalización de rutas; en el repo está en
  `tests/Candados/CabecerasDeSeguridadCasosBordeTest.php`. Cubre: `max-age` malformado, repetido o con comillas sin cerrar (no cuentan), `max-age` entre comillas (cuenta),
  `frame-ancestors` permisivo con `X-Frame-Options: DENY` (no pasa: manda la CSP), `frame-ancestors` con dos tokens
  (no pasa), `Referrer-Policy` repetida (manda la última), hash CSP con base64url (cuenta), palabra clave de la CSP
  en mayúsculas (con y sin motivo en la excepción) y `rutas: []` (falla, no da luz verde).
- `tests/Fixtures/App/Http/Middleware/CabecerasSegurasDePrueba.php` (nuevo): middleware que, sobre la respuesta,
  pone exactamente:
  - `Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-prueba123'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'`
  - `X-Content-Type-Options: nosniff`
  - `Referrer-Policy: strict-origin-when-cross-origin`
  - `Strict-Transport-Security: max-age=31536000; includeSubDomains` **solo si** `$request->isSecure()`.
  Docblock: es lo que sirve un sistema que cumple (CSP con nonce, sin comodines, `style-src 'unsafe-inline'` que
  Filament necesita).
- `tests/Fixtures/App/Http/Middleware/CabecerasPermisivas.php` (nuevo): el patrón real a rechazar, con docblock que
  lo explique («se abrió `'unsafe-inline'` y `'unsafe-eval'` para que Alpine funcione y `https:` para no listar CDNs»):
  - `Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval' https:; style-src 'self' 'unsafe-inline'`
  - ninguna otra cabecera.

Contrato (`final class CabecerasDeSeguridad extends Candado`):

```php
/**
 * @param  list<string>|null  $rutas  por omisión `/` y la URL de acceso de cada panel de Filament registrado
 * @param  array<string, string>  $excepcionesCsp  fuente de script-src permitida (p. ej. "'unsafe-eval'") => motivo
 * @param  string|null  $motivoReportOnly  por qué se acepta una CSP solo en Report-Only; null = no se acepta
 * @param  string|null  $motivoHstsEnElProxy  por qué el HSTS lo pone el proxy y no la app; null = la app lo sirve
 */
public function __construct(
    private readonly ?array $rutas = null,
    private readonly array $excepcionesCsp = [],
    private readonly ?string $motivoReportOnly = null,
    private readonly ?string $motivoHstsEnElProxy = null,
) {}

public function registrar(): void; // tres it(), con estos títulos:
// 'las respuestas traen nosniff, Referrer-Policy y protección contra el enmarcado'
// 'sobre HTTPS las respuestas traen HSTS de al menos un año'
// 'la CSP no abre script-src con comodines ni con unsafe-inline o unsafe-eval'

public function cabecerasBasicas(): void;
public function hstsSobreHttps(): void;
public function cspSinComodinesNiInseguros(): void;
```

Reglas exactas (cada fallo es una línea que empieza con `«{ruta}»: `; un único `Assert::assertSame([], $fallos, …)`
por método; la ruta es la tal cual se pidió):
1. **Rutas por omisión:** `['/']` más `(string) $panel->getLoginUrl()` de cada `Filament::getPanels()` con
   `hasLogin()`, si `class_exists(Filament::class)`. Las rutas se normalizan siempre, sean las dadas o las de
   omisión: se recortan, se descartan las vacías y se deduplican. Si la lista de rutas queda vacía (por ejemplo
   `rutas: []` o `rutas: ['']`), el candado **falla**: sin rutas no comprueba nada y no puede dar luz verde
   (fail-closed). No se siguen redirecciones: las cabeceras valen también en un 302.
2. **cabecerasBasicas():**
   - `X-Content-Type-Options` igual a `nosniff` (sin distinguir mayúsculas). Si no: línea que contiene `X-Content-Type-Options`.
   - `Referrer-Policy` con un valor de `no-referrer`, `same-origin`, `strict-origin`, `strict-origin-when-cross-origin`
     (si trae una lista separada por comas, manda el último valor). Las cabeceras repetidas se unen con coma antes de
     leerlas, porque el navegador las combina y aplica la última (`headers->get()` solo devuelve la primera). Si no:
     línea que contiene `Referrer-Policy`.
   - Enmarcado: se lee **solo** la `Content-Security-Policy` de bloqueo (nunca la Report-Only, aunque haya
     `$motivoReportOnly`: una Report-Only no impide el enmarcado). Si la CSP de bloqueo trae `frame-ancestors`, manda
     ella y el `X-Frame-Options` queda sin efecto (CSP 3 §7.7.1): pasa solo si la directiva es **un único** token,
     `'none'` o `'self'` (`'none' 'self'` a la vez no cierra nada). Si la CSP de bloqueo no dice nada del enmarcado,
     decide el `X-Frame-Options`, que vale si es `DENY` o `SAMEORIGIN` (sin distinguir mayúsculas). Si no:
     línea que contiene `frame-ancestors`. Que no haya CSP, o que solo haya Report-Only, **no** genera ninguna otra
     línea en este método (eso lo informa `cspSinComodinesNiInseguros()`).
3. **hstsSobreHttps():** si `$motivoHstsEnElProxy` no es null y no está vacío tras `trim()`, no comprueba nada (es una
   decisión escrita y confiada, como dice el docblock). Si no, pide cada ruta con la URL `url($ruta)` (si `$ruta` ya
   es absoluta, `url()` la deja igual) cambiando el esquema inicial `http://` por `https://` y conservando host y path (no se fija el host: así
   valen `APP_URL` y los paneles con dominio propio) y exige `Strict-Transport-Security` con `max-age` ≥ 31536000.
   `max-age` se lee sin distinguir mayúsculas y aceptando comillas (`max-age="31536000"`, RFC 6797). La cabecera solo
   vale con **una** directiva `max-age` bien formada (RFC 6797 §6.1.2): si está malformada (`max-age=abc`,
   `max-age=31536000x`, comillas sin cerrar) o si se repite, el navegador ignora la cabecera entera, y el candado
   también: línea con `no dice max-age`. Un `not-max-age=31536000` no es una directiva `max-age`. Sin cabecera:
   línea con `Strict-Transport-Security`; con `max-age` menor: línea con `max-age={valor leído}` (p. ej. `max-age=300`).
4. **CSP efectiva (para `cspSinComodinesNiInseguros()`):** la primera `Content-Security-Policy`; si no hay y hay
   `Content-Security-Policy-Report-Only`: se usa esta **solo** si `$motivoReportOnly` no está vacío tras `trim()`; si
   no, la línea exacta `«{ruta}»: la CSP solo viene en Content-Security-Policy-Report-Only y no bloquea nada`. Si no
   hay ninguna: línea con `no trae ninguna Content-Security-Policy`.
5. **cspSinComodinesNiInseguros():** parsea directivas (`;`, nombre en minúsculas, fuentes separadas por espacios;
   palabras clave comparadas sin distinguir mayúsculas; si una directiva se repite, vale la primera, como en el
   navegador).
   - Fuentes de script = `script-src`, o `default-src` si no hay `script-src`. Si no hay ninguna de las dos: línea
     con `script-src`. Además, si existen, se evalúan con las mismas prohibiciones `script-src-elem` y
     `script-src-attr` (el navegador las usa en lugar de `script-src` para `<script>` y para los manejadores en línea).
   - Prohibidas en cada directiva de script evaluada: `'unsafe-eval'`, cualquier fuente que contenga `*` (el `*`
     suelto y los hosts con comodín como `https://*.ejemplo.com` o `*.ejemplo.com`), `http:`, `https:`, `data:` y
     `'unsafe-inline'`, con dos salvedades del CSP nivel 3, mirando **la misma directiva**:
     - si trae nonce o hash **válidos** (nonce: `/^'nonce-[A-Za-z0-9+\/_-]+={0,2}'$/i`; hash:
       `/^'sha(256|384|512)-[A-Za-z0-9+\/_-]+={0,2}'$/i` — la gramática `base64-value` del CSP 3 es la misma para el
       nonce y para el hash: admite `-` y `_`; un `'nonce-'` vacío o mal formado no cuenta), `'unsafe-inline'`
       no es hallazgo;
     - si trae `'strict-dynamic'` **y** nonce o hash, tampoco son hallazgo `'unsafe-inline'`, `*`, `http:`, `https:`
       ni `data:` (el navegador los ignora). `'unsafe-eval'` sigue prohibido siempre.
     Cada prohibida presente da una línea que contiene la fuente tal cual (con sus comillas simples) y el nombre de la
     directiva (`script-src`, `script-src-elem` o `script-src-attr`; si las fuentes salieron de `default-src`, la línea
     dice `script-src (vía default-src)`).
   - Una fuente listada en `$excepcionesCsp` con motivo no vacío tras `trim()` se acepta. La comparación de las claves
     **no distingue mayúsculas** (las palabras clave de la CSP tampoco las distinguen): una excepción declarada para
     `'unsafe-eval'` cubre `'UNSAFE-EVAL'`. En el mensaje, `{fuente}` es el token **tal como viene en la cabecera** (el
     original, no el normalizado). Con motivo vacío: línea
     `«{ruta}»: la excepción {fuente} no tiene motivo`.
   - `object-src` (o `default-src` si falta) tiene que ser exactamente `'none'`. Si no: línea con `object-src`.
   - `base-uri` tiene que existir y ser `'self'` o `'none'`. Si no: línea con `base-uri`.
6. Docblock en español: qué vector cubre cada cabecera (MIME sniffing, fuga del Referer con datos en la URL,
   clickjacking del panel, downgrade a HTTP, XSS que una CSP con `'unsafe-inline'` o `https:` deja pasar), y que la
   lista de hosts de fuentes la sigue mirando `SinCdnDeFuentesNiIconos`. Debe decir también que los motivos
   (`$excepcionesCsp`, `$motivoReportOnly`, `$motivoHstsEnElProxy`) son decisiones escritas y confiadas: el candado
   las deja visibles en el código, no verifica que sean ciertas.

Test de aceptación (`tests/Candados/CabecerasDeSeguridadTest.php`, literal):

```php
<?php

declare(strict_types=1);

use Hefesto\Candados\Candados\CabecerasDeSeguridad;
use Hefesto\Candados\Tests\Fixtures\App\Http\Middleware\CabecerasPermisivas;
use Hefesto\Candados\Tests\Fixtures\App\Http\Middleware\CabecerasSegurasDePrueba;
use Illuminate\Contracts\Http\Kernel;
use Illuminate\Foundation\Http\Kernel as KernelDeLaravel;
use Illuminate\Support\Facades\Route;
use PHPUnit\Framework\AssertionFailedError;

function conCabecerasSeguras(): void
{
    $kernel = app(Kernel::class);
    assert($kernel instanceof KernelDeLaravel);
    $kernel->pushMiddleware(CabecerasSegurasDePrueba::class);
}

function rutaConCabeceras(string $uri, array $cabeceras): void
{
    Route::get($uri, fn () => response('ok')->withHeaders($cabeceras));
}

// --- El caso real: la app de prueba es un Laravel recién instalado ---------

it('detecta que la portada y el acceso del panel no sirven ninguna cabecera de seguridad', function (): void {
    try {
        (new CabecerasDeSeguridad)->cabecerasBasicas();
        test()->fail('el candado no detectó las cabeceras ausentes');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();

        expect(str_contains($mensaje, '«/»: '))->toBeTrue($mensaje);
        expect(str_contains($mensaje, '/admin/login»: '))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'X-Content-Type-Options'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'Referrer-Policy'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'frame-ancestors'))->toBeTrue($mensaje);
    }
});

it('detecta que la app de prueba no sirve ninguna CSP', function (): void {
    expect(fn () => (new CabecerasDeSeguridad)->cspSinComodinesNiInseguros())
        ->toThrow(AssertionFailedError::class, 'no trae ninguna Content-Security-Policy');
});

it('pasa con las cabeceras seguras en la portada y el panel', function (): void {
    conCabecerasSeguras();

    $candado = new CabecerasDeSeguridad;

    $candado->cabecerasBasicas();
    $candado->hstsSobreHttps();
    $candado->cspSinComodinesNiInseguros();
});

// --- El patrón permisivo real ----------------------------------------------

it('detecta la CSP abierta para Alpine y para CDNs, fuente por fuente', function (): void {
    Route::get('/__prueba/permisiva', fn () => 'ok')->middleware(CabecerasPermisivas::class);

    try {
        (new CabecerasDeSeguridad(rutas: ['/__prueba/permisiva']))->cspSinComodinesNiInseguros();
        test()->fail('el candado no detectó la CSP permisiva');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();

        expect(str_contains($mensaje, "'unsafe-inline'"))->toBeTrue($mensaje);
        expect(str_contains($mensaje, "'unsafe-eval'"))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'https:'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'object-src'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'base-uri'))->toBeTrue($mensaje);
    }
});

it('no cuenta unsafe-inline cuando hay nonce, porque el navegador lo ignora', function (): void {
    rutaConCabeceras('/__prueba/nonce', [
        'Content-Security-Policy' => "script-src 'self' 'unsafe-inline' 'nonce-abc'; object-src 'none'; base-uri 'none'",
    ]);

    (new CabecerasDeSeguridad(rutas: ['/__prueba/nonce']))->cspSinComodinesNiInseguros();
});

it('acepta unsafe-eval con motivo y rechaza la excepción sin motivo', function (): void {
    rutaConCabeceras('/__prueba/eval', [
        'Content-Security-Policy' => "default-src 'self'; script-src 'self' 'unsafe-eval'; object-src 'none'; base-uri 'self'",
    ]);

    (new CabecerasDeSeguridad(
        rutas: ['/__prueba/eval'],
        excepcionesCsp: ["'unsafe-eval'" => 'Alpine sin build CSP hasta adoptar el modo CSP de Livewire'],
    ))->cspSinComodinesNiInseguros();

    expect(fn () => (new CabecerasDeSeguridad(
        rutas: ['/__prueba/eval'],
        excepcionesCsp: ["'unsafe-eval'" => ' '],
    ))->cspSinComodinesNiInseguros())
        ->toThrow(AssertionFailedError::class, "la excepción 'unsafe-eval' no tiene motivo");
});

it('usa default-src cuando no hay script-src y detecta el comodín', function (): void {
    rutaConCabeceras('/__prueba/comodin', [
        'Content-Security-Policy' => "default-src *; base-uri 'self'",
    ]);

    try {
        (new CabecerasDeSeguridad(rutas: ['/__prueba/comodin']))->cspSinComodinesNiInseguros();
        test()->fail('el candado no detectó el comodín en default-src');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();

        expect(str_contains($mensaje, '«/__prueba/comodin»: '))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'script-src'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'object-src'))->toBeTrue($mensaje);
    }
});

it('detecta un host con comodín en script-src y no acepta un nonce vacío', function (): void {
    rutaConCabeceras('/__prueba/comodin-host', [
        'Content-Security-Policy' => "script-src 'self' https://*.cdn-ejemplo.com 'nonce-' 'unsafe-inline'; object-src 'none'; base-uri 'self'",
    ]);

    try {
        (new CabecerasDeSeguridad(rutas: ['/__prueba/comodin-host']))->cspSinComodinesNiInseguros();
        test()->fail('el candado no detectó el comodín ni el nonce vacío');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();

        expect(str_contains($mensaje, 'https://*.cdn-ejemplo.com'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, "'unsafe-inline'"))->toBeTrue($mensaje);
    }
});

it('evalúa script-src-attr y hereda object-src de default-src', function (): void {
    rutaConCabeceras('/__prueba/attr', [
        'Content-Security-Policy' => "default-src 'self'; script-src 'self'; script-src-attr 'unsafe-inline'; base-uri 'self'",
    ]);

    try {
        (new CabecerasDeSeguridad(rutas: ['/__prueba/attr']))->cspSinComodinesNiInseguros();
        test()->fail('el candado no detectó script-src-attr ni object-src heredado');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();

        expect(str_contains($mensaje, 'script-src-attr'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'object-src'))->toBeTrue($mensaje);
    }
});

it('no acepta strict-dynamic sin nonce ni hash como excusa para unsafe-inline', function (): void {
    rutaConCabeceras('/__prueba/strict-sin-nonce', [
        'Content-Security-Policy' => "script-src 'strict-dynamic' 'unsafe-inline'; object-src 'none'; base-uri 'none'",
    ]);

    expect(fn () => (new CabecerasDeSeguridad(rutas: ['/__prueba/strict-sin-nonce']))->cspSinComodinesNiInseguros())
        ->toThrow(AssertionFailedError::class, "'unsafe-inline'");
});

it('acepta la CSP estricta con strict-dynamic, que deja https: y unsafe-inline solo para navegadores viejos', function (): void {
    rutaConCabeceras('/__prueba/estricta', [
        'Content-Security-Policy' => "script-src 'nonce-abc' 'strict-dynamic' https: 'unsafe-inline'; object-src 'none'; base-uri 'none'",
    ]);

    (new CabecerasDeSeguridad(rutas: ['/__prueba/estricta']))->cspSinComodinesNiInseguros();
});

it('evalúa script-src-elem, que el navegador usa en lugar de script-src para los <script>', function (): void {
    rutaConCabeceras('/__prueba/elem', [
        'Content-Security-Policy' => "script-src 'self'; script-src-elem 'self' 'unsafe-inline'; object-src 'none'; base-uri 'self'",
    ]);

    expect(fn () => (new CabecerasDeSeguridad(rutas: ['/__prueba/elem']))->cspSinComodinesNiInseguros())
        ->toThrow(AssertionFailedError::class, 'script-src-elem');
});

it('no acepta frame-ancestors desde una CSP Report-Only', function (): void {
    rutaConCabeceras('/__prueba/enmarcado-report-only', [
        'X-Content-Type-Options' => 'nosniff',
        'Referrer-Policy' => 'no-referrer',
        'Content-Security-Policy-Report-Only' => "frame-ancestors 'none'",
    ]);

    expect(fn () => (new CabecerasDeSeguridad(
        rutas: ['/__prueba/enmarcado-report-only'],
        motivoReportOnly: 'fuera de producción la CSP solo informa',
    ))->cabecerasBasicas())
        ->toThrow(AssertionFailedError::class, 'frame-ancestors');
});

// --- Report-Only ------------------------------------------------------------

it('rechaza una CSP solo en Report-Only salvo que se declare el motivo', function (): void {
    rutaConCabeceras('/__prueba/report-only', [
        'Content-Security-Policy-Report-Only' => "default-src 'self'; object-src 'none'; base-uri 'self'",
    ]);

    expect(fn () => (new CabecerasDeSeguridad(rutas: ['/__prueba/report-only']))->cspSinComodinesNiInseguros())
        ->toThrow(AssertionFailedError::class, 'Report-Only y no bloquea nada');

    (new CabecerasDeSeguridad(
        rutas: ['/__prueba/report-only'],
        motivoReportOnly: 'fuera de producción la CSP solo informa; en producción bloquea',
    ))->cspSinComodinesNiInseguros();
});

// --- Enmarcado ---------------------------------------------------------------

it('acepta X-Frame-Options como protección contra el enmarcado', function (): void {
    rutaConCabeceras('/__prueba/xfo', [
        'X-Content-Type-Options' => 'nosniff',
        'Referrer-Policy' => 'no-referrer',
        'X-Frame-Options' => 'DENY',
    ]);

    (new CabecerasDeSeguridad(rutas: ['/__prueba/xfo']))->cabecerasBasicas();
});

// --- HSTS --------------------------------------------------------------------

it('detecta HSTS ausente y HSTS corto sobre HTTPS', function (): void {
    rutaConCabeceras('/__prueba/sin-hsts', ['X-Content-Type-Options' => 'nosniff']);
    rutaConCabeceras('/__prueba/hsts-corto', ['Strict-Transport-Security' => 'max-age=300']);

    expect(fn () => (new CabecerasDeSeguridad(rutas: ['/__prueba/sin-hsts']))->hstsSobreHttps())
        ->toThrow(AssertionFailedError::class, 'Strict-Transport-Security');

    expect(fn () => (new CabecerasDeSeguridad(rutas: ['/__prueba/hsts-corto']))->hstsSobreHttps())
        ->toThrow(AssertionFailedError::class, 'max-age=300');
});

it('no exige HSTS a la app cuando lo pone el proxy y se declara el motivo', function (): void {
    rutaConCabeceras('/__prueba/sin-hsts', ['X-Content-Type-Options' => 'nosniff']);

    (new CabecerasDeSeguridad(
        rutas: ['/__prueba/sin-hsts'],
        motivoHstsEnElProxy: 'Caddy agrega HSTS a todas las respuestas del dominio',
    ))->hstsSobreHttps();
});
```

Verificación:
- Rojo: `bash $S/verificar.sh candados-cabeceras-csp-r4 1 --rojo 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/CabecerasDeSeguridadTest.php'`
- Verde: `bash $S/verificar.sh candados-cabeceras-csp-r4 1 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/CabecerasDeSeguridadTest.php'`
  → 17 passed.

Nota para el constructor: las funciones auxiliares `conCabecerasSeguras()` y `rutaConCabeceras()` del test son
globales; si PHPStan o Pint se quejan, no aplica (PHPStan solo analiza `src/`; Pint formatea, no cambia nombres).
Si dos archivos de test llegaran a declarar la misma función global, es un bloqueo, no se renombra.

## Tarea 2 — Fachada, README y CHANGELOG

Archivos: `src/Candados.php`, `README.md`, `CHANGELOG.md`.

```php
/**
 * @param  list<string>|null  $rutas
 * @param  array<string, string>  $excepcionesCsp
 */
public static function cabecerasDeSeguridad(
    ?array $rutas = null,
    array $excepcionesCsp = [],
    ?string $motivoReportOnly = null,
    ?string $motivoHstsEnElProxy = null,
): void {
    (new CabecerasDeSeguridad($rutas, $excepcionesCsp, $motivoReportOnly, $motivoHstsEnElProxy))->registrar();
}
```

- Fuera de `todos()`, con el párrafo «**No está en `todos()` todavía, a propósito.**» (Report-Only y `'unsafe-eval'`
  de Alpine en varios sistemas; se mueve cuando se mida).
- README: fila `cabecerasDeSeguridad` — nosniff, Referrer-Policy, anti-enmarcado, HSTS ≥ 1 año sobre HTTPS y CSP
  sin `*`, `https:`, `data:`, `'unsafe-eval'` ni `'unsafe-inline'` sin nonce en `script-src`, con `object-src 'none'`
  y `base-uri`. Fuera de `todos()`. Y las otras tres secciones del README que el candado nuevo deja desactualizadas:
  el bloque de los candados que hacen peticiones, el ejemplo de los candados que se registran a mano fuera de
  `todos()`, y la cuenta («ocho de los doce candados. Los cuatro restantes…»).
  - El bloque de los candados que hacen peticiones dice, exactamente: «tiene que ser `Feature`: cuatro candados hacen
    peticiones —dos en `todos()` y dos fuera— y uno usa la base de datos». Este texto **no** estaba en `e31c430`: lo
    detectó la revisión del 11-dic y queda en el commit de corrección del README.
- CHANGELOG `## [Sin publicar]` → `### Seguridad`: una viñeta.

Test de adopción (`tests/Adopcion/CabecerasDeSeguridadTest.php`, nuevo, literal): prueba la fachada sobre una app que
sirve las cabeceras correctas, con los tres `it()` del candado en verde. Lo que **no** prueba (y quedó dicho por la
crítica del plan del 11-dic): que un `it()` cableado al método equivocado o una firma de la fachada con los
parámetros en otro orden quede rojo. Eso es una prueba de cableado que queda fuera de este carril (ver «Fuera de
alcance»).

```php
<?php

declare(strict_types=1);

use Hefesto\Candados\Candados;
use Hefesto\Candados\Tests\Fixtures\App\Http\Middleware\CabecerasSegurasDePrueba;
use Illuminate\Contracts\Http\Kernel;
use Illuminate\Foundation\Http\Kernel as KernelDeLaravel;

/*
 * La adopción de un sistema que sirve sus cabeceras desde un middleware
 * global: sobre la app que CUMPLE más ese middleware, los tres tests que
 * registra el candado quedan verdes.
 */
beforeEach(function (): void {
    $kernel = app(Kernel::class);
    assert($kernel instanceof KernelDeLaravel);
    $kernel->pushMiddleware(CabecerasSegurasDePrueba::class);
});

Candados::cabecerasDeSeguridad();
```

Verificación: `bash $S/verificar.sh candados-cabeceras-csp-r4 2 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Adopcion'` → verde (3 tests más que antes).

## Verificación final

Régimen del 2-dic: en el Xeon no se corren suites completas («nada de carga en este xeon nunca más», César,
2-dic 02:30). PHPStan y Pest completos se verifican en el CI del PR (jobs «Pest + PHPStan + Pint + audit (8.4)» y
«Pest + PHPStan + Pint + audit (8.5)»); evidencia remota decidida por Brain/dev-1f y validada por dev-74. Esos jobs
corren `./vendor/bin/phpstan analyse` y `./vendor/bin/pest` completos. Esta sección reemplaza a los comandos de
verificación final de los planes anteriores (que apuntaban al PR #19, ya fusionado).

Local (livianos, los corre el constructor):
```bash
bash $S/verificar.sh candados-cabeceras-csp-r4 final './vendor/bin/pint --test'
bash $S/verificar.sh candados-cabeceras-csp-r4 final '~/bin/carga-segura candados-cabeceras-csp-r4-rtf -- red-team-fuzzer .'
bash $S/verificar.sh candados-cabeceras-csp-r4 final '~/bin/carga-segura candados-cabeceras-csp-r4-upd -- universal-pattern-detector --with-semgrep .'
```

Remoto (CI del PR **nuevo** de `feature/candados-cabeceras-csp-r4`, todo pass/skipping, `headRefOid` = `HEAD`). El
constructor no publica («Reglas para el constructor»: prohibido `git push`): publica la rama y abre el PR contra
`develop` el operador, y **este comando lo ejecuta quien publica**, con el PR ya abierto. El número del PR se deduce
de la rama; si no hay PR abierto, el comando falla:
```bash
bash $S/verificar.sh candados-cabeceras-csp-r4 final 'N=$(gh pr list -R buguenocesar92/hefesto-laravel-candados --head feature/candados-cabeceras-csp-r4 --state open --json number -q ".[0].number"); test -n "$N" && gh pr checks "$N" -R buguenocesar92/hefesto-laravel-candados --watch --interval 300 && test "$(gh pr view "$N" -R buguenocesar92/hefesto-laravel-candados --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks "$N" -R buguenocesar92/hefesto-laravel-candados --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

Dependencia explícita de la entrega (no salvedad):
```bash
bash $S/verificar.sh candados-cabeceras-csp-r4 final 'composer audit'
```
El 11-dic `composer audit` sale con exit 1 por nueve avisos de `laravel/framework` (< 13.46.0),
`guzzlehttp/guzzle` y `nesbot/carbon` publicados el 7 y el 9 de diciembre, después de sellarse el carril. Este plan
no toca `composer.*` (el anexo del arquitecto lo prohíbe salvo que el plan lo pida, y no lo pide): parchear esas
dependencias es el carril de CVEs del repo. **La entrega de r4 (merge del PR nuevo) espera a que ese carril entre a
`develop`**; después se rebasa `feature/candados-cabeceras-csp-r4` sobre `develop` (lo hace quien publica) y
`composer audit` debe salir 0, igual que el job «audit» del CI.
PENDIENTE DE CONFIRMAR: slug y PR del carril de CVEs de `hefesto-laravel-candados` (al 11-dic no hay plan de ese
carril en el repo de planes sellados).

Exit 0 obligatorio en los tests de cada tarea, en `pint --test`, en `red-team-fuzzer`, en
`universal-pattern-detector`, en el CI remoto del PR nuevo y en `composer audit` (este último, una vez entrado el
carril de CVEs). Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md
con la línea y PARA.

## Dependencias y choques con otros carriles

- Sin dependencia de código con `candados-h01-h03` ni `candados-h04-h08`. H-09 (CDN de fuentes, BAJA) no está en
  curso; este carril no toca `SinCdnDeFuentesNiIconos`.
- `tests/Fixtures/App/Http/Middleware/` recibe dos archivos nuevos; ningún otro carril escribe ahí hoy.
- Compartidos con todos los carriles: `src/Candados.php`, `README.md`, `CHANGELOG.md` (choques textuales; rebase
  conservando ambas partes).
- `acceso-eventos-csp-a11y` (ACC-W10, en `hefesto-laravel-acceso`) pondrá nonce en las vistas de acceso: este
  candado es el que lo comprobará en los sistemas; no hay dependencia de orden.
- **Carril de CVEs de `hefesto-laravel-candados`** (subir `laravel/framework` a ≥ 13.46.0 y parchear
  `guzzlehttp/guzzle` y `nesbot/carbon`): la entrega de r4 va **después**. Ver «Verificación final».
  PENDIENTE DE CONFIRMAR: slug y PR de ese carril.
- **Planes que este reemplaza**: `candados-cabeceras-csp`, `candados-cabeceras-csp-r2` y `candados-cabeceras-csp-r3`
  quedan retirados al sellar r4; la rama `feature/candados-cabeceras-csp-rb` no recibe otra entrega (sus commits
  posteriores al #19 entran por el cherry-pick del «Paso 0»).

## Crítica del plan (registro)

- 2026-12-01, Opus en subagente de solo lectura (Copilot aún no era el crítico designado; vale según dev-8a): 9
  objeciones, todas incorporadas en esta versión: mensaje con las líneas (`implode`), enmarcado solo con la CSP de
  bloqueo, `'strict-dynamic'` con nonce/hash, `script-src-elem`/`script-src-attr`, HSTS con `url()` sin host fijo,
  subcadenas más estrictas en los tests de Report-Only y `max-age`, test de adopción de la fachada, proxy y varias
  CSP en «Fuera de alcance», directiva repetida = la primera.
- 2026-12-01, Copilot (`copilot-worker`, cuenta buguenocesar92), ronda 1: 8 objeciones. Incorporadas: comodines en
  hosts (test), nonce/hash con sintaxis válida (test con `'nonce-'` vacío), directivas no-script declaradas fuera de
  alcance, HSTS con URL absoluta aclarado, tests de `script-src-attr` y `object-src` heredado. Rechazadas con motivo:
  restringir qué fuentes admiten excepción y exigir evidencia del proxy (son decisiones escritas del sistema y el
  candado las deja visibles; el docblock lo dice), y definir `$S` (lo define la skill).
- Ronda 2 de Copilot: 7 objeciones. Incorporadas: diagnóstico de `'strict-dynamic'` alineado con la regla (exige
  nonce o hash) y test donde `'strict-dynamic' 'unsafe-inline'` sin nonce falla. Rechazadas con motivo: quitar `-` y
  `_` del nonce (la gramática `base64-value` de CSP nivel 3 los admite); excepciones por directiva y más tests
  negativos de cabeceras básicas (la fixture `CabecerasPermisivas` ya las cubre en el test de la portada); probar el
  cableado de `registrar()` con fallos inducidos (el test de adopción ya cubre títulos y argumentos por omisión);
  `/admin/login` sale del `PanelDePruebaProvider` del paquete y `Filament::getPanels()`/`hasLogin()` existen en el
  vendor de Filament 5; `$S` (skill).
- Sellado con `ARQ_CRITICA_PLAN=0`: la crítica automática de la skill (DeepSeek) se omite porque la crítica de zona
  sensible ya la hicieron Opus y Copilot (dos rondas), registradas arriba, según la regla de dev-8a.
- 2026-12-11, **Antigravity directo** (cuenta 2, `gemini-4-neon-high`, `flock ~/.cache/agy1.turno agy2`): ocho
  objeciones. La cadena de críticos de la skill no tenía a nadie (Copilot en enfriamiento por cuota mensual,
  DeepSeek sin saldo, Opus no se llama desde una sesión MiniMax y el crítico de Gemini por el arnés está vetado), así
  que la crítica la dio Antigravity directo, como ordena el coordinador, y el plan se sella con `ARQ_CRITICA_PLAN=0` y
  este registro. La respuesta completa queda en `candados-cabeceras-csp-r3/anexo-critica-agy2-20261211.md`.
  - **Incorporadas** (con el código corregido y con test en `tests/Candados/CabecerasDeSeguridadCasosBordeTest.php`):
    el `frame-ancestors` de la CSP de bloqueo decide por sí solo y el `X-Frame-Options` no lo rescata (CSP 3 §7.7.1);
    el `frame-ancestors` vale con un único token; el `Referrer-Policy` repetido se une antes de leerlo; la cabecera
    con `max-age` repetido o malformado se ignora entera (RFC 6797 §6.1.2); el hash CSP admite la gramática
    `base64-value` completa (`-` y `_`); `rutas: []` falla en vez de dar luz verde; las citas `archivo:línea`
    desactualizadas, la rama, la base y la ruta del `bloqueo.md`; el «Diagnóstico» que contradecía a la Regla 3; las
    secciones del README que el candado nuevo dejaba desactualizadas; la afirmación (incorrecta) de que el test de
    adopción probaba el cableado de `registrar()`; y el archivo de casos regresivos, que ahora figura en la Tarea 1.
  - **Rechazadas con motivo** (a un carril propio, no a este): la matriz negativa completa de cabeceras y de CSP, la
    prueba de cableado de `registrar()` y la petición de la URL raíz de cada panel. Quedan escritas en «Fuera de
    alcance» con el motivo.
  - **Aceptada como salvedad, no como cambio**: la comprobación remota del PR #19 la ejecuta quien publica (el
    constructor no puede publicar) y `composer audit` depende del carril de CVEs. Queda escrito en «Verificación
    final» y en los anexos.
- 2026-12-11, **crítica externa** (subagente de lectura para César, archivo `criticas/candados-cabeceras-csp-r3.md`):
  cinco puntos, todos incorporados en r4. La verificación final apuntaba al PR #19, ya fusionado: ahora rama y PR
  nuevos sobre el `develop` actual («Paso 0» y «Verificación final»). `composer audit` pasa de salvedad a dependencia
  explícita del carril de CVEs. Se agrega el rojo registrado de `CasosBordeTest` contra el candado previo
  (`e31c430`). Los pendientes de la crítica de Antigravity reciben slug futuro. Los planes anteriores se retiran.
  Regla de César: no aplica (no hay paquete comunitario que mida dentro de Pest las cabeceras servidas).

## Fuera de alcance

- Cabeceras puestas solo por el proxy (Caddy/FrankenPHP) o solo en producción: el candado las da por ausentes, a
  propósito (mide lo que sirve la app); por eso no entra en `todos()`. Solo HSTS tiene salida con motivo.
- Varias cabeceras `Content-Security-Policy` en la misma respuesta: se evalúa la primera.
- Directivas que no son de script (`style-src`, `img-src`, `connect-src`, `form-action`): el candado no las juzga; el
  README y el docblock dicen que mira el núcleo anti-XSS de la CSP (script, `object-src`, `base-uri`, enmarcado), no
  que la CSP sea completa. La lista de hosts de fuentes la mira `SinCdnDeFuentesNiIconos`.

- `Permissions-Policy`, `Cross-Origin-Opener-Policy`, `Cross-Origin-Resource-Policy`: no los sirve ningún sistema hoy;
  se agregan cuando exista una base común.
- `style-src 'unsafe-inline'` (Filament y Livewire lo necesitan hoy).
- Generar o inyectar la CSP (es trabajo de cada sistema o de `laravel-shared`); el candado solo mide.
- Meter el candado en `todos()` (CAN-W19, decisión de César).
- El gemelo municipal `laravel-muni-candados`.
- Subir versión, tag y release.
- **Lo que la crítica del plan del 11-dic pidió y este carril no hace** (queda para un carril propio, con su plan y
  el slug indicado):
  - `candados-cabeceras-csp-matriz`: una matriz negativa completa de cabeceras básicas y de CSP (valores inválidos de `nosniff`, `Referrer-Policy` con
    coma, `X-Frame-Options` inválido, `base-uri *`, directiva CSP repetida, hash inválido, `http:`/`data:`,
    `motivoReportOnly`/`motivoHstsEnElProxy` en blanco). Este carril cubre los comportamientos que la revisión y la
    crítica señalaron como defecto del candado, en `tests/Candados/CabecerasDeSeguridadCasosBordeTest.php`.
  - `candados-cabeceras-csp-cableado`: una prueba que demuestre el **cableado** de `registrar()` (que un `it()` pegado al método equivocado o una firma
    de la fachada con los parámetros en otro orden quede rojo). El test de adopción de este carril prueba la fachada
    con la app que cumple, no el cableado; el plan lo decía de más y aquí se corrige.
  - `candados-cabeceras-csp-raiz-panel`: pedir la URL raíz de cada panel (`$panel->getUrl()`) y no solo su acceso: el informe de origen (CAN-W07) pedía
    «la portada, el login y el panel». Este carril mide el acceso de los paneles con login; la raíz del panel queda
    fuera hasta que se decida (un panel sin login propio tampoco tiene por qué servir la misma cabecera).
  - Parchear `laravel/framework`, `guzzlehttp/guzzle` y `nesbot/carbon`: es un carril de CVEs aparte (ver
    «Verificación final» y el anexo `candados-cabeceras-csp-r3/anexo-composer-audit-20261211.md`).

PLAN_LISTO
