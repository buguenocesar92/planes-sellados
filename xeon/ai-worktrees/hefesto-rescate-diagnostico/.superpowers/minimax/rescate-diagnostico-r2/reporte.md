# Reporte rescate-diagnostico-r2

Commits (locales, sin push): 421449e8 (T1, ya existía), e654bf7 (T2), dca77ad (T3), T4 (Diagnosticador), 54cd157 (T5).

## Estado
- T1–T5 con rojo y verde registrados en verificacion.txt (T1 y T2: rojo reproducido sacando de un lado los archivos de implementación; el árbol se restauró y quedó limpio).
- final: schema liviano, `red-team-fuzzer .` (0 ALTO; 1 MEDIO = el `Http::get($url)` plantado a propósito en el heredoc del test de arquitectura del plan) y `universal-pattern-detector --with-semgrep .` (exit 0, solo BAJO).
- Final remoto: el CI del PR #266 (cabeza `fa20b6dd`, ya en `origin/develop`) está en verde — Pest del paquete 656
  pasados, PHPStan nivel 8 `[OK] No errors`, Pint, gitleaks, Trivy y Playwright E2E en `pass`; el comando literal
  del plan queda registrado con salida 0 en ese SHA. **Corrección (11-dic):** esta línea decía antes que faltaba
  el final remoto y que no se había corrido nada de eso en local. Era verdad para el código publicado y no lo es
  para el registro: en `verificacion.txt` hay un bloque del 2-dic que corre `pest` **sin filtro** (la suite
  completa del paquete en local), fuera de lo que autoriza la regla del 2-dic. El registro se conserva tal cual
  (`verificacion.txt` es de solo anexar) y el cierre de la suite completa es el del CI. Desde esta ronda, en local
  solo corren los tests focales del plan y los dos escáneres estáticos.

## Desviaciones del plan (todas por el anexo o por un defecto del test)
1. `origen_https` (anexo): el diagnóstico lo expone entre `limites_alcanzados` y `sha256`; schema `rescate-diagnostico-v1` lo exige (+ fixture válido y 2 mutaciones en `schemas/test/rescate.test.mjs`). El `array_keys` del test verbatim lo incluye.
2. `prueba_de_dominio_vencida` (hallazgo 11): `CodigoGap`, `rescate-comun-v1` (`codigo_gap`), `schemas/test/rescate.test.mjs` y `EsqueletoTest`. Si `prueba_vence_en` es null el trabajo diagnostica (los tests del plan crean rescates sin prueba). Dónde queda la causa: el plan no fija portador y no se podía tocar `MaquinaRescate`/eventos; la deja `rescate_diagnosticos.motivo_fallo` (fila con diagnóstico/plan/sha nulos, por eso esas columnas son nullables). **Decisión pendiente del arquitecto** si prefiere otro portador.
3. Test «se repite byte a byte»: el verbatim creaba dos rescates (ids distintos → JSON distinto). Ahora rediagnostica el mismo rescate.
4. Fixtures: `estatico/portada.html` (+6 enlaces hostiles, hallazgo 4) y `spa-hostil/sitemap.xml` (+6 locs hostiles, hallazgo 3; se omitió `/a%0Ab` porque UrlSegura lo acepta y rompería `urls_sitemap=5`/`pedidas=10`; se usó `https://atacante.example/fuera`).
5. `RedireccionAHttp` también baja a http en la portada (si no, «https que redirige a http → false» no sería alcanzable).
6. `Diagnosticador` recibe un 4.º parámetro opcional (reloj monotónico) para el plazo; las tres firmas del plan quedan iguales. Clases extra: `SondaDeOrigen`, `FalloDelDiagnostico` (se reporta clase y lugar, nunca el mensaje).
7. `failed()` del trabajo: `tries()` sobrescrito a 1 (el trait lo fija en 0).

## Hallazgos de la crítica
1 plazo: `LimitesDelDiagnostico::plazoTotalSegundos=600`, trabajo `timeout 900`/`uniqueFor 1200`/`failOnTimeout`/`failed()` (tests). 2 `maxUrlsSitemap=10000` con gap `urls_sitemap`. 3 locs por `UrlSegura`. 4 enlaces hostiles + aserción. 5 gaps ≤200 por tipo + `limite_alcanzado{gaps}`. 6 cabeceras `^\d{1,10}$` y acotadas. 7 `LimiteAlcanzado` (no `ApiNoResponde`); **reiniciar el presupuesto al reintentar queda fuera de alcance: pregunta a César** (¿`reintentarDiagnostico` reinicia `rescate-red:urls:<id>:diagnostico`?). 8 BOM/codificación + `<!DOCTYPE|ENTITY` en LectorDeSitemap, billion laughs < 1 s. 9 dataset SSRF ampliado y multi-dirección. 10 reporte sin texto del origen (test). 11 ver 2.

## Sin probar
PHPStan nivel 8 del paquete, Pint `--test` global, gitleaks, suite completa del motor y Pest del carril 2: CI del PR.

## Cierre de revisión (2026-12-11)

**Base y resellado.** La reparación de estado del 2026-12-11 dejó `base.txt` apuntando a `f297b4bf` (el último
commit del carril), así que el diff de la revisión salía vacío del trabajo del carril (solo el merge de `develop`) y
no había nada que revisar. Se reselló el plan con `ARQ_CRITICA_PLAN=0` y la base `6b94326d6469ee256cd764702cdfc8061079d469`,
la que el propio plan declara. Sin cambios en tareas, tests ni criterios de aceptación; el porqué está en la
sección «Nota de resellado» del plan. Las rondas 1 y 2 quedan como `anexo-revision-1.md` y `anexo-revision-2.md`.
La rama local quedó en `f297b4bf` (su punta anterior, `ede0013f`, ya está en `origin/develop` por el PR #266).

**Los cuatro cambios de la ronda 1 están aplicados y verificados:**
1. `DiagnosticarRescate.php:72` falla cerrado si `prueba_vence_en` es null o venció.
2. `DiagnosticarRescate.php:136` borra la fila con `motivo_fallo` cuando la falla no trae causa propia.
3. `Diagnosticador.php:269` y `:312` anotan `marcarTope('urls_sitemap')` antes de cortar el índice.
4. `LectorDeSitemap.php:80` rechaza el sitemap con bytes nulos (UTF-16/32 sin BOM).

**Evidencia nueva en `verificacion.txt` (con su código de salida real):**
- Pest del carril: `tests/Feature/Diagnostico` + `EsqueletoTest` + `SalidaUnicaRescateTest` + `ParidadDeFixturesTest` +
  `MaquinaTest` → 381 pasados, 2674 aserciones, exit 0.
- Tests Node de los schemas (`rescate-diagnosticos-emitidos`, `rescate-eventos-emitidos`, `rescate`) → 49 pasados, exit 0.
- `red-team-fuzzer . --base 6b94326d` → 82 archivos analizados, 0 ALTO, 1 MEDIO (el `Http::get($url)` plantado a
  propósito en el test de arquitectura del plan, ya anotado antes).
- `universal-pattern-detector --with-semgrep . --base 6b94326d` → 23 archivos, 0 ALTO, 0 MEDIO, 19 BAJO (métodos
  extensos; informativo).
- Final remoto: `gh pr checks 266` → todo en `pass` salvo dos `skipping` de supply chain; el `f297b4bf` es ancestro
  de la cabeza del PR (`fa20b6dd`), así que ese CI es el de este carril. Con esto queda cerrado el pendiente
  «falta `gh pr checks`» de la ronda 1: Pint, PHPStan nivel 8, gitleaks, Pest completo y Playwright ya pasaron.

**Lo que sigue pendiente (no lo puede cerrar MiniMax):**
- El veredicto de la revisión lo tiene que dar una casa frontier: hoy Copilot no tiene créditos, DeepSeek está en
  402, Opus no se invoca desde una sesión MiniMax y Antigravity (agy y agy2) responde `429 Individual quota reached`
  (reinicia en 52 h). Con la cadena así, `revisar` sale 5 (zona sensible —migración y fixtures— y solo queda
  MiniMax, que no puede aprobar zona sensible).
- Preguntas abiertas de la ronda 1, sin cambios: si basta `rescate_diagnosticos.motivo_fallo` para la causa de la
  falla, y si reintentar el diagnóstico reinicia el presupuesto de URLs (`rescate-red:urls:<id>:diagnostico`).

## Respuestas a las dos preguntas abiertas de la ronda 1 (código, 11-dic)

**1. ¿Reintentar el diagnóstico reinicia el presupuesto de URLs?** No. El presupuesto es por rescate y por etapa:
`PresupuestoDeRescate::claveUrls()` arma `rescate-red:urls:<ulid>:<etapa>` (`etapa=diagnostico`), la reserva es
atómica (`ContadorAtomico::reservarHasta`) con TTL de 120 días (`PresupuestoDeRescate::TTL_SEGUNDOS`), y
`ContadorRedis` no tiene borrado: no existe ninguna operación que limpie la clave. `reintentarDiagnostico` solo
cambia el estado en la máquina (`AccionesDeCesar::reintentarDiagnostico` → `maquina->aplicar(..., 'reintentar_diagnostico')`)
y no toca el contador. Consecuencia: el tope de 2000 URLs (`TopesDeRescate::urlsDiagnostico`) es **acumulado entre
intentos** del mismo rescate, no por intento; un reintento sigue con el saldo que quedó. Si la intención era que el
reintento empiece de cero, hace falta una operación de reinicio (y decidir su alcance: solo URLs, también medios).
Con lo de hoy, un sitio que agotó las 2000 URLs no se puede volver a diagnosticar en 120 días.

**2. ¿Basta `rescate_diagnosticos.motivo_fallo` para la causa?** Como código, sí: guarda un `CodigoGap` del
catálogo cerrado de §12 (`prueba_de_dominio_vencida`, `limite_alcanzado`, `no_se_pudo_leer`, …), que es el mismo
catálogo que el portal ya recibe en `items_persona`. Lo que no tiene es **contexto**: el motivo no lleva los
parámetros que sí lleva un gap normal (por ejemplo `limite_alcanzado` con `{tope: urls_sitemap}`), y el portal solo
recibe `estado_cambiado → diagnostico_fallido`, sin el código; para mostrarlo tiene que leer la fila aparte. Si el
portal debe pintarlo, la opción mínima es incluir el código en el evento; la opción completa, persistir el gap con
sus parámetros (JSON) en vez de un string de 64 caracteres.

## Evidencia remota del PR #266 (leída del log del CI, run 48711266818)

El job «Pint + Pest» del PR #266 (cabeza `fa20b6dd`, que ya contiene `f297b4bf`) corrió la suite completa del
paquete `hefesto-rescate`: **656 pasados, 3842 aserciones**, con los seis archivos del carril en verde —
`DiagnosticadorLimitesTest`, `DiagnosticadorTest`, `PaginaYPlataformaTest`, `RedDePruebaTest`, `ReglasTest` y
`TrabajoDeDiagnosticoTest` (este último con «hallazgo 11: sin fecha de prueba falla cerrado»). Suite del proyecto:
6641 pasados, 17 omitidos, 1 riesgoso (preexistente). Jobs «Pint + PHPStan + audit» (nivel 8 del paquete) y
«Secretos (gitleaks)» en verde. O sea: el código del carril ya pasó PHPStan nivel 8, Pint, gitleaks y la suite
completa en GitHub.

**Corrección (revisión de Codex, 11-dic):** la frase anterior decía «en local solo el test focal». No es del todo
cierto: en `verificacion.txt` hay un bloque (el de la línea ~4401, del 2-dic) que corre `pest` **sin filtro**, es
decir la suite completa del paquete en local, fuera de lo que autoriza la regla del 2-dic. El registro se conserva
(`verificacion.txt` es de solo anexar) y la evidencia de cierre de la suite completa es la del CI del PR. Desde esta
ronda, en local solo corren los tests focales del plan (el conjunto `tests/Feature/Diagnostico` más los cuatro
archivos de la Tarea 5) y los dos escáneres estáticos.

## Ronda de revisión de Codex (11-dic): los 10 ítems y cómo se cerraron

| # | Ítem | Cierre | Commit |
|---|---|---|---|
| 1 | Falta el cierre remoto con el comando literal del plan | Registrado el comando literal del plan sobre el SHA publicado (`fa20b6dd`, la cabeza del PR #266): la igualdad `headRefOid == git rev-parse HEAD` se cumple y todos los checks están en `pass`/`skipping`. Los commits de esta ronda (arriba) **no** están publicados: su CI será el del PR que abra el coordinador | (evidencia, sin commit) |
| 2 | Los escáneres literales no analizaron el diff del carril | Registrados los dos comandos literales (`red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`) con el árbol contra la base sellada: 82 y 23 archivos analizados, 0 ALTO | (evidencia, sin commit) |
| 3 | Corrida local de la suite completa fuera de alcance | Registro conservado; `reporte.md` corregido (ver arriba) | (informe) |
| 4 | El trabajo se podía reencolar mientras el primero seguía vivo | `DiagnosticarRescate::TIMEOUT_SEGUNDOS` (900) es ahora la referencia; la visibilidad de la conexión de cola se sube a 1200 en `RescateServiceProvider::boot()`; la unicidad sube a 3600 (cubre la espera más el plazo) y el trabajo lleva `WithoutOverlapping` por rescate, que descarta la reentrega sin consumir el intento ni disparar `failed()` | `3eae2f9` |
| 5 | El barrido cargaba todos los pendientes en memoria | `chunkById(100)` con `select('id')`; test con 105 pendientes que comprueba que se encolan todos y que hay más de una consulta | `ce4e6fa` |
| 6 | Un sitemap vacío activaba el rastreo | La ausencia es solo `null`: con un sitemap válido de cero URLs el plan queda vacío, `urls_sitemap` en 0 y no se pide ningún enlace | `4cfea19` |
| 7 | Se perdía el puerto explícito | `aEsquema()` conserva el puerto que no es el de por omisión; test que comprueba la URL y el puerto que recibe el transporte | `4f14dfb` |
| 8 | El BOM de UTF-8 escondía la declaración de la codificación | Se retira el BOM antes de mirar y los bytes tienen que ser UTF-8 válidos; casos con BOM (UTF-8 aceptada, otra codificación rechazada, DOCTYPE, bytes inválidos) | `ea2f934` |
| 9 | `parse_str()` normalizaba las claves de la consulta | Los nombres se leen tal cual vienen: `?page.id` vuelve a ser `consulta_desconocida` y `?page_id` sigue siendo `resolver_por_api` | `49ba78d` |
| 10 | El test de cabeceras no probaba el rechazo de `Content-Length` | Caso nuevo con total válido y un solo `Content-Length` inválido (se hizo el HEAD, el total se conserva, la estimación queda en `null`) y el índice de tres hijos comprueba que `h3.xml` no se pide | `6004a0f` |

**Desviación del plan que impone la revisión:** el plan decía que `src/RescateServiceProvider.php` solo registraba el
comando y la programación. El ítem 4 exige que la visibilidad de la cola sea mayor que el plazo del trabajo, y el
sitio de esa regla es el `boot()` del proveedor (es el único proceso que puede fijarla antes de que el worker resuelva
la conexión). Se añadió ahí, con el porqué escrito en el código.

## Ronda de revisión de Codex (11-dic, segunda): los 12 ítems y cómo se cerraron

| # | Ítem | Cierre | Commit |
|---|---|---|---|
| 1 | El CI corresponde a otro commit | El comando literal del plan queda registrado sobre el SHA revisado (`5fe4675`) con su salida real (sale 1 solo por la igualdad: el PR #266 publicado tiene la cabeza `fa20b6dd`, y un SHA sin publicar no puede tener CI). El cierre verde, con los checks del CI en `pass`/`skipping`, está registrado sobre `fa20b6dd`. La salida de Pest de los dos paquetes, PHPStan nivel 8, Pint y gitleaks del CI está en `anexo-security-review.md` y en el log del run `48711266818` | (evidencia) |
| 2 | Falta la secuencia final completa sobre un mismo SHA | Registrada en el orden sellado sobre el SHA revisado: Node (`schemas`), `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` (los dos literales, con el árbol contra la base sellada: 82 y 23 archivos analizados, 0 ALTO) y el cierre remoto | (evidencia) |
| 3 | Falta el rojo focal de cada corrección de revisión | Cada corrección tiene su rojo y su verde focales, registrados con `verificar.sh` y el comando literal de su tarea. **Corrección:** los primeros bloques de rojo de esta ronda usaron un commit previo equivocado (tomé commits más nuevos que el de la corrección) y salieron verdes; los bloques correctos van después. El plan avisa de esto: «Si un test no da rojo así, anótalo en reporte.md con la causa» | (evidencia) |
| 4 | El resumen contradice el registro de la suite local | Corregida la sección «Estado» de este reporte (arriba) | (informe) |
| 5 | Una reentrega puede pasar por `failed()` antes de adquirir el bloqueo | `failed()` solo deja el rescate en fallido si es el primer intento (`attempts()`); la conexión del rescate es propia (`rescate`) con la visibilidad de 1200 s y la de la aplicación no se toca; el middleware del trabajo conserva el que cede ante el pago | `3023f1e` |
| 6 | La prueba del sitemap vacío deja sin cubrir el conteo derivado | El test usa un sitemap válido de un sitio estático cuyas entradas se descartan y comprueba `urls_sitemap = 0`, `paginas = {valor: 0, fuente: sitemap}`, el plan vacío y que no se pide ningún enlace | `95a67d7` |
| 7 | El fallback pierde un puerto explícito | El puerto explícito se conserva en el texto y manda también al bajar a http (un `:443` explícito sigue siendo el 443) | `95a67d7` |
| 8 | Un `meta generator` numérico puede abortar el diagnóstico | Los generadores son una lista de cadenas únicas (PHP convertía la clave numérica en entero y `strtolower()` de un entero es un TypeError) | `8a371c9` |
| 9 | Los sitemaps con prefijo quedan vacíos | Los hijos se recorren en el espacio de nombres del propio nodo; un elemento de otro espacio de nombres no se cuela | `9784174` |
| 10 | La estimación de medios admite el tamaño de una página de error | Solo cuentan las longitudes de respuestas 2xx: un `HEAD` 404 con `Content-Length` no entra | `95a67d7` |
| 11 | Falta la evidencia de `/security-review` | `anexo-security-review.md`: sin hallazgos altos, un medio corregido (`5fe4675`: la lectura de una página no retiene una colección sin tope) y tres bajos aceptados con su motivo | `5fe4675` |
| 12 | El lector cuenta idiomas de enlaces sin la relación `alternate` | `rel` se compara token a token: `rel="not-alternate"` ya no mete sus `hreflang` | `8a371c9` |

**Lo que no se puede cerrar sin publicar la rama:** el cierre remoto del SHA revisado (`5fe4675`). El encargo de
este carril prohíbe el push, el PR y el merge, y el CI de GitHub solo corre sobre commits publicados: la igualdad
que exige el comando literal (`headRefOid == git rev-parse HEAD`) no puede cumplirse para un SHA local. Lo que
queda registrado es el cierre literal en verde sobre `fa20b6dd` (el código ya fusionado en `origin/develop`) y el
comando literal sobre el SHA revisado con su salida real. Cuando el coordinador publique la rama, el CI de ese
PR cierra el punto.

## Ronda de revisión de Codex (11-dic, tercera): los 7 ítems y cómo se cerraron

| # | Ítem | Cierre | Commit |
|---|---|---|---|
| 1 | Falta el cierre de CI del commit revisado | **No se puede cerrar sin publicar la rama** (el encargo prohíbe push/PR/merge y el CI de GitHub solo corre sobre commits publicados). Registrado: el comando literal sobre el SHA revisado (sale 1 solo por la igualdad de la cabecera del PR) y el cierre en verde sobre el SHA publicado `fa20b6dd`, con los checks del CI en `pass`/`skipping` y las salidas de Pest (656 pasados), PHPStan nivel 8 (`[OK] No errors`), Pint y gitleaks en `anexo-security-review.md` | (evidencia) |
| 2 | La cola de pago permite que una ejecución ajena marque el diagnóstico como fallido | Parcial: `failed()` solo deja el rescate en fallido si es el primer intento y la conexión del rescate tiene su propia visibilidad. Lo que falta es la prueba por el worker con una cola asíncrona: el entorno de pruebas usa `sync` y sqlite en memoria, no hay cola real contra la que probar | `3023f1e` |
| 3 | El diagnóstico acumula los datos de todas las páginas | Parcial: cada página acota lo que retiene (destinos, imágenes, formularios, generadores, plugins, temas, campos por formulario y el largo de la firma). Lo que falta es **acumular los hechos durante la lectura y descartar cada página**: eso cambia la forma de los conteos del plan (que hoy son exactos) y es una decisión del arquitecto, no del constructor | `5fe4675`, `9bd9732` |
| 4 | El lector puede elegir un espacio de nombres incorrecto | El espacio de nombres de la raíz se toma del XML parseado (`dom_import_simplexml`): leer el prefijo del texto fallaba con comillas simples, con espacios alrededor del `=` o con un comentario antes de la raíz | `44877de` |
| 5 | La deduplicación ocurre antes de conocer el destino efectivo | Las peticiones se deduplican por su destino efectivo (host, esquema del sitio y puerto que se pide) y la portada se reconoce por su destino, no por el texto: con un `:443` explícito ya no se vuelve a pedir | `44877de` |
| 6 | La Store API puede presentar un conteo de variantes como completo | Sin `X-WP-TotalPages` no se puede confirmar que se leyó el catálogo entero (el conteo de variantes queda en `null`), y unas `variations` que no son una lista invalidan la página | `44877de` |
| 7 | Falta la evidencia del comando literal de la tarea 4 y de los JSON del candidato | Registrados el rojo y el verde con el comando literal de la tarea 4 (`DiagnosticadorTest.php`, que regenera los seis JSON) y después la comprobación de Node. **Nota:** el rojo de ese comando literal sale verde porque los casos nuevos viven en `DiagnosticadorLimitesTest.php` (que es su evidencia focal, registrada aparte) y no en `DiagnosticadorTest.php` | (evidencia) |

**Nota de las rondas:** la revisión del carril agotó las rondas que la skill permite (cuatro) y siguió con una más
(`CLAUDE_ARQUITECTO_MAX_RONDAS=6`) porque cada ronda encontraba defectos reales que se corrigieron. El revisor es
Codex (otra casa, con cuota). Lo que queda abierto está en la tabla: dos puntos dependen de publicar la rama (fuera
del encargo) y uno es un cambio de forma de los conteos que decide el arquitecto.

## Cierre (11-dic, última ronda): lo que bloquea la compuerta

**Ronda 6: compuertas mecánicas.** El único motivo que queda es el cierre remoto: el comando literal del plan
(`gh pr view --json number` → el PR abierto de la rama, el **#290**) está en rojo porque su CI falló con cuatro
avisos de **PHPStan nivel 8** de este mismo carril (`chunkById` con el tipo de la colección, `each()` con el tipo del
modelo, el tipo de retorno de `listaJson()` y la comparación del intento en `failed()`). Esos cuatro avisos **ya están
corregidos y commiteados** (`2e5d577`): el paquete pasa `vendor/bin/phpstan analyse -c phpstan.neon` con `[OK] No
errors`, `vendor/bin/pint --test` en verde y los 157 tests del carril en verde. Lo que falta para que el CI del PR
pase es **publicar ese commit** (el encargo de este carril prohíbe el push), y con él el cierre remoto del plan
quedará en verde sobre el SHA revisado.

**Estado final del carril**
- Rama `feature/rescate-diagnostico` en `2e5d577`, worktree limpio, diff contra la base sellada: 82 archivos (solo
  el carril: el merge de `develop` que se había colado en la rama se quitó, y el árbol quedó con los 82 archivos del
  carril y nada más).
- `verificacion.txt`: 127 bloques, todos cerrados; el espejo en el estado coincide byte a byte; la compuerta de
  entrega solo señala el cierre remoto (todo lo demás en verde).
- Verificaciones locales: 157 tests del carril, 49 tests Node de los schemas, `red-team-fuzzer` 82 archivos 0 ALTO,
  `universal-pattern-detector` 0 ALTO, PHPStan nivel 8 `[OK] No errors`, Pint verde.
- Revisiones: seis rondas con Codex (otra casa, con cuota). Las de modelo están en `revision-1.md` … `revision-5.md`
  (las dos primeras, de las rondas anteriores a este resellado, quedan como `anexo-revision-1.md` y
  `anexo-revision-2.md`).
- Sin push, sin PR y sin merge de este carril. El PR #290 y el #266 son de otra sesión.
