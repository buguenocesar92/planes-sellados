# PU contratos: brecha de pruebas y propuesta (1-dic-2026)

Solo lectura. Fuentes leídas:
- anexo `hefesto-plataforma-unificada/docs/superpowers/specs/2026-11-30-plataforma-unificada-contratos-design.md`;
- plan sellado `hefesto-pu-contratos/.superpowers/minimax/pu-contratos/plan.md`;
- esquemas y tests ya escritos (sin commitear) en `hefesto-pu-contratos/schemas/` para las tareas 1–5;
- `.github/workflows/esquemas-ui.yml`.

No corrí ningún test. Las brechas marcadas «por lectura» son predicciones: el carril A las confirma con la herramienta.
Las versiones de librerías se consultaron hoy en el registro de npm y en Packagist.

## 1. Lo que el plan ya trae (bien resuelto)

- Un ejemplo válido por pieza y entre 18 y 50 **mutaciones negativas escritas a mano** por esquema (`plan.md:259-311`,
  `:406-432`, `:552-580`, `:695-724`, `:863-917`, `:1369-1426`). Cubre bien los casos de seguridad que el anexo nombra:
  no hay texto libre, URL ni comando en `parametros`; `ejecutor` e `imagen` no vienen de Central; no hay IP en claro, nombre
  ni correo; `archivada` no la informa el nodo.
- Ajv 8.20.0 con `strict` (se cae al compilar si el esquema es ambiguo) y la regla de no bajarlo nunca (`plan.md:113-117`).
- La sección «Qué exige el esquema y qué exige el consumidor» en cada README separa el esquema de la lógica de quien lo
  consume.
- La función `estadoEfectivo` con casos de tabla, la propiedad «nunca mejora el declarado» (`plan.md:1506-1513`) y la
  detección de ciclos.
- La prueba de que `Entitlements` no se enlaza solo en el contenedor (`plan.md:1105-1107`).
- En CI, `esquemas-ui.yml:45` ya corre `node --test schemas/test/*.test.mjs`: cualquier test nuevo bajo `schemas/test/`
  entra al CI sin tocar el workflow.

## 2. Lo que falta

Todas las pruebas del plan responden a la misma pregunta: este documento, ¿pasa o no pasa en Ajv? Hay cinco preguntas que
nadie está respondiendo:

1. **¿Los tests detectarían que una regla se aflojó?** Las mutaciones cambian los datos, nunca el esquema.
2. **¿Otro validador, o el código PHP de una isla, llega a la misma conclusión?** Hoy solo valida JS.
3. **¿Qué pasa con v1 cuando aparezca v2?** No hay corpus congelado ni regla que lo impida.
4. **¿Aguanta entradas hostiles por tamaño?** No hay ni un `maxItems` en los cinco esquemas.
5. **Lo que el README le deja al consumidor (firma, vencimiento, época, idempotencia), ¿tiene vectores de prueba?** No;
   quien escriba el agente o Central va a inventarlos.

Hay un precedente propio que conviene copiar: `schemas/statemachine/fixtures/conformance.json` es **un solo corpus con
`expect` por caso**, que leen PHP (`packages/hefesto-php/tests/StateMachine/Fixtures/Contrato.php:28`) y Rust
(`core-rs/crates/hefesto-statemachine/tests/conformance.rs:15-20`, que además fija el número de casos: 24). Para los
contratos de la plataforma se hace lo mismo.

## 3. Mejoras, una por una

Formato: riesgo concreto en estos contratos · costo · test que lo demuestra.

### M1. Mutación de los esquemas (comprobar que los tests detectan una regla aflojada)

**Riesgo.** Si alguien borra una restricción de un esquema y ningún test falla, la regla no está protegida. Por lectura,
estas restricciones no tienen hoy ninguna mutación negativa que las cubra, así que quitarlas no rompería nada:
- `orden`: `parametros.maxProperties: 20` (`orden/v1.schema.json:66`; no hay ningún caso con 21 parámetros), el patrón
  de `producto.id`, `additionalProperties:false` en `catalogo` y el `maxLength: 4096` de `firma` (`:188`).
- `orden-resultado`: las restricciones de los ítems de `pendientes` (`:52`; solo se mutan `evidencias`) y un `$schema`
  equivocado.
- `estado-nodo`: el patrón de `producto_id` y el formato de `ultima_restauracion_probada_en` (solo se prueba su ausencia).
- `aceptacion`: el patrón de `documentos[].version`, `contexto.producto_id` inválido y el `maxLength: 200` de `finalidad`.
- `derechos`: `clave_derecho.maxLength: 64` (`derechos/v1.schema.json:65`), un `$schema` equivocado,
  `additionalProperties` en `consumo`, el patrón de `medidor` en `pedido_tramo` y la fecha de `vence_en` del tramo.

Ninguna de estas es grave sola, pero el plan no tiene forma de enterarse, y el día que se relaje `propertyNames` de
`parametros`, que es la defensa contra «comando/imagen/url», tampoco se enterará.

**Herramienta.** Stryker (`@stryker-mutator/core` 10.1.1) muta código JS/TS, no JSON, así que no sirve para los
esquemas. Hace falta un script propio de unas 150 líneas, `schemas/test/mutar-esquemas.mjs`:
1. recorre cada `v1.schema.json` y genera un mutante por restricción: borra una entrada de `required`, cambia
   `additionalProperties:false` por `true`, borra `pattern`, `maxLength`, `maxItems`, `maxProperties`,
   `minimum`/`exclusiveMinimum` o `propertyNames`, agrega un valor a un `enum`, quita un `const`, saca un `if/then` de un
   `allOf` o cambia un `not` por `{}`;
2. compila cada mutante con Ajv `strict` (un mutante que no compila no cuenta);
3. lo corre contra el corpus de inválidos (M2);
4. si el mutante acepta todos los inválidos, **sobrevive**.

Para `estado-efectivo.mjs`, que sí es JS, Stryker se puede usar tal cual con su ejecutor `command` (`npm test`).
El archivo es chico, así que es opcional.

**Costo:** mediano (el script, más agregar a mano los inválidos que falten).

**Test de ejemplo:**
```js
test("ningún mutante de los esquemas sobrevive al corpus de inválidos", () => {
  const vivos = [];
  for (const pieza of PIEZAS) for (const m of mutantes(pieza)) {
    const v = compilarOSaltar(m.esquema); if (!v) continue;
    if (inválidos(pieza).every((doc) => v(doc) === true || !debeRechazarse(doc, m))) vivos.push(`${pieza}: ${m.ruta}`);
  }
  assert.deepEqual(vivos, [], `reglas sin test que las proteja:\n${vivos.join("\n")}`);
});
```
(La versión simple: un mutante sobrevive si **ningún** inválido que antes se rechazaba pasa a aceptarse.)

### M2. Corpus dorado en archivos, congelado por versión

**Riesgo.** Hoy los inválidos son funciones dentro de cada `.test.mjs` (`plan.md:259`). Eso tiene tres problemas: PHP,
Rust o Go no pueden reutilizarlos; nadie puede congelarlos para v1; y una edición del test puede «arreglar» un caso sin
que se note. El anexo §0 pide «ejemplos válidos e inválidos» por pieza.

**Forma propuesta.** Es la de la JSON-Schema-Test-Suite oficial
(<https://github.com/json-schema-org/JSON-Schema-Test-Suite>) y la de `conformance.json`:
`schemas/<pieza>/corpus/v1.json` = `[{ "caso": "...", "doc": {...}, "valido": false, "regla": "retirar exige firma_staff" }]`.
- Los casos se generan **una vez** a partir de las mutaciones actuales, materializadas en archivo.
- Desde entonces el archivo manda y el `.test.mjs` solo lo recorre.
- El test fija el número de casos, como `conformance.rs:20`, para que nadie pueda borrar uno en silencio.

**Costo:** chico (es mecánico).

**Test:**
```js
const corpus = leer("schemas/orden/corpus/v1.json");
test("el corpus de orden v1 tiene 51 casos", () => assert.equal(corpus.length, 51));
for (const c of corpus) test(`${c.valido ? "acepta" : "rechaza"}: ${c.caso}`, () =>
  assert.equal(validar(c.doc), c.valido, JSON.stringify(validar.errors)));
```

### M3. Regla que impide cambiar un `v1` publicado

**Riesgo.** El anexo dice «ningún contrato se congela hasta que su dueño lo acepte» (§ cabecera, líneas 4-6). Pero una
vez aceptado, nada impide editar `orden/v1.schema.json` en una PR cualquiera. Todos los objetos son **cerrados**
(`additionalProperties:false`). Según las reglas de compatibilidad de Confluent para JSON Schema, con un modelo cerrado
agregar un campo es compatible hacia atrás para el lector nuevo, pero un lector **viejo** rechaza el documento nuevo
(<https://docs.confluent.io/platform/current/schema-registry/fundamentals/serdes-develop/serdes-json.html>, «JSON Schema
compatibility rules»). En concreto: si Central agrega un campo opcional a `hefesto.orden/v1`, cada agente que todavía
no se actualizó **rechaza todas las órdenes**. Con contratos cerrados, todo campo nuevo es un `v2`.

**Cómo lo resuelven otros.** Buf hace que el CI falle ante cambios que rompen compatibilidad en protobuf
(<https://buf.build/docs/breaking/overview/>). Para JSON Schema, `json-schema-diff` (npm 1.0.0, Atlassian) calcula
qué valores se agregaron o se quitaron, pero su README pide esquemas **draft-07**. Estos esquemas son 2020-12, con
`$defs` e `if/then`, así que no lo recomiendo sin probarlo antes. La alternativa barata es un sello, que el repo ya
usa: `verificarSello` en `schemas/test/dorados.test.mjs`.

**Propuesta.**
- `schemas/publicados.json` = `{ "hefesto.orden/v1": { "esquema_sha256": "...", "corpus_sha256": "..." } }`. Solo
  entran las piezas que su dueño ya aceptó.
- Un test recalcula los hashes. El hash del esquema se toma **sin `description` ni `title`**, para permitir
  correcciones de redacción.
- El corpus solo puede **crecer**: casos nuevos sí, casos cambiados o borrados no. Se comprueba guardando el hash de los
  casos existentes, en orden.
- Para que no baste con editar el sello en la misma PR hace falta un paso de CI que compare `publicados.json` contra
  `origin/develop`: entradas nuevas sí, cambiadas no. Ese paso toca `.github/` (el plan actual lo prohíbe,
  `plan.md:1595`), así que va en un carril aparte con visto bueno de César. Sumarle CODEOWNERS sobre `schemas/*/v1*`
  sería lo ideal.

**Costo:** chico (test) + chico (paso de CI).

**Test:**
```js
for (const [formato, sello] of Object.entries(leer("schemas/publicados.json"))) test(`${formato} no cambió`, () => {
  const pieza = formato.split(/[./]/)[1];
  assert.equal(sha256(sinTextos(leer(`schemas/${pieza}/v1.schema.json`))), sello.esquema_sha256,
    "un v1 publicado no se edita: publicá v2");
});
```

### M4. Compatibilidad entre versiones (para cuando exista v2)

**Riesgo.** Mientras dura una oleada (anexo §2, `revertir`), conviven agentes con v1 y con v2, y Central no sabe qué
formato acepta cada nodo. El `estado-nodo` no dice qué formatos entiende el nodo (anexo §3).

**Propuesta.** No es un test que hoy sirva escribir; es una regla de diseño que conviene fijar antes de PU-3:
- todo lector que acepta `vN` debe aceptar también el corpus válido de `vN-1`;
- el emisor solo emite `vN` cuando el destinatario declara que lo acepta (por ejemplo, un campo `formatos_aceptados[]`
  en un futuro `estado-nodo/v2`).

El test, cuando exista v2, carga `corpus/v1.json` en el lector v2 y exige el mismo resultado. Hasta entonces basta con
dejar escrita la regla en el README de `schemas/`.

**Costo:** chico hoy (es texto). El costo real aparece con el primer v2.

### M5. Validación cruzada PHP ↔ JS con el mismo corpus

**Riesgo.** Las islas son PHP y van a leer `hefesto.derechos/v1` (anexo §5). El plan deja fuera validar desde PHP
(`plan.md:1646`). Si el validador PHP y Ajv no están de acuerdo, una isla acepta lo que Central rechaza, o al revés.
Diferencias concretas que el corpus debería probar en ambos lados:
- **`$` en las expresiones regulares.** En PCRE, `$` también calza **antes de un salto de línea final**, salvo con el
  modificador `D`. En JS (Ajv usa `RegExp` con `u`), no. `slug: "panaderialucia\n"` podría pasar en PHP y no en JS.
  Afecta a `slug` y `accion` (que van hacia el ejecutor), a `ulid`, `sha256` y `fecha_utc`.
- **Enteros grandes.** `cantidad` de un tramo (`derechos/v1.schema.json:85,97`), `cupos` (`:41`) y los enteros de
  `parametros` (`orden/v1.schema.json:90`) no tienen `maximum`. `9007199254740993` llega a Ajv redondeado y pasa como
  entero. En PHP, por encima de `PHP_INT_MAX`, `json_decode` da un `float`. Resultado: tramos con cantidades distintas
  según quién lea. Arreglo de esquema: `maximum` explícito, como mucho 2^53−1.
- **`1.0` como entero.** JSON Schema 2020-12 lo considera entero. Hay que comprobar que ambos validadores coinciden.
- **`maxLength` con emojis y combinaciones** (`finalidad`, `mensaje`): los dos lados deben contar puntos de código.

**Herramienta PHP.** `opis/json-schema` 2.6.3 (Packagist, 24-nov-2026) declara soporte de draft 2020-12.
`justinrainbow/json-schema` 6.16.0 **no** lo declara (su README llega a 2019-09): descartado. Para comparar
implementaciones existe Bowtie (<https://bowtie.report/>), que corre la suite oficial contra muchos validadores; sirve
para elegir, no hace falta en CI.

**Costo:** mediano (dependencia de desarrollo en `packages/hefesto-php` y un test Pest que recorre los `corpus/v1.json`).

**Test (Pest):**
```php
it('opis y Ajv coinciden en cada caso del corpus', function (string $pieza, array $caso) {
    $r = (new Opis\JsonSchema\Validator)->validate(Corpus::doc($caso), Corpus::esquema($pieza));
    expect($r->isValid())->toBe($caso['valido'], "{$pieza}: {$caso['caso']}");
})->with(Corpus::todos());
```
y en el corpus: `{"caso": "slug con salto de línea final", "doc": {..."slug": "panaderialucia\n"}, "valido": false}`.

### M6. Entradas hostiles: tamaño, profundidad y costo

**Riesgo.** Ningún arreglo tiene `maxItems`: `unidades` (`estado-nodo/v1.schema.json:18`), `documentos`
(`aceptacion/v1.schema.json:31`), `capacidades` (`derechos/v1.schema.json:33`, que además usa `uniqueItems`),
`evidencias` y `pendientes` (`orden-resultado/v1.schema.json:47,52`). `cupos` no tiene `maxProperties` (`:38`) y
`fecha_utc` no tiene `maxLength` (admite infinitos decimales). La documentación de seguridad de Ajv recomienda
justamente `maxItems` y `maxLength` frente a datos no confiables, y advierte contra `allErrors: true` en producción
(<https://ajv.js.org/security.html>). Los tests del plan usan `allErrors: true` (`orden.test.mjs:12`), lo que está bien
en un test pero no debe copiarse al agente ni a Central. El cuerpo HTTP y la profundidad se cortan **antes** de
`JSON.parse`/`json_decode`, porque el esquema actúa recién después. Eso le corresponde a PU-3, pero el contrato puede
fijar el tope en el README y dar el vector de prueba.

**Propuesta de esquema.** Topes en todos los arreglos y mapas, y `maxLength` en `fecha_utc` (por ejemplo 35). Los
números concretos (unidades por nodo, documentos por aceptación) los fija el dueño; **no los invento acá**.

**Costo:** chico.

**Test:**
```js
test("un informe con 100 000 unidades se rechaza por tamaño y rápido", () => {
  const e = ejemplo(); e.unidades = Array.from({ length: 100_000 }, () => e.unidades[0]);
  const t = performance.now();
  assert.equal(validar(e), false);
  assert.ok(validar.errors.some((x) => x.keyword === "maxItems"));
  assert.ok(performance.now() - t < 500);
});
test("los consumidores compilan sin allErrors", () => assert.equal(opcionesProduccion.allErrors, false));
```
Los patrones actuales son lineales (sin grupos anidados con cuantificadores), así que hoy no veo riesgo de ReDoS. Un
test que recorra los `pattern` con una lista de patrones peligrosos evitaría que entre uno después; es barato.

### M7. Pruebas basadas en propiedades y generación desde el esquema

**Riesgo.** Las reglas condicionales (`if/then` de `retirar`, `configurar`, `revertir`, de precio y de `paquete`)
pueden contradecirse y dejar una rama **imposible de satisfacer**: por ejemplo, que nunca exista una orden `configurar`
válida. Los tests de casos sueltos solo prueban los casos que alguien pensó. Además, `propertyNames` y el patrón de
valores de `parametros` (`orden/v1.schema.json:66-90`) son la defensa contra texto libre, URL y correo: conviene
someterlos a cadenas generadas, no solo a las seis que trae el plan.

**Herramientas (verificadas hoy):**
- `fast-check` 4.11.0, para propiedades;
- `json-schema-faker` 0.6.4 (8-nov-2026), cuyo README declara soporte de 2020-12, `if/then/else` y semilla
  determinista, para generar documentos desde el esquema.

**Dónde no conviene.** `estadoEfectivo` tiene 4 estados de producto y 3 de módulo: enumerar todo hasta largo 3 es más
barato y exhaustivo que fast-check. Ahí basta con ampliar el bucle de `plan.md:1506` a todas las combinaciones de
módulos y agregar «el orden de los módulos no cambia el resultado».

**Costo:** chico a mediano (dos dependencias de desarrollo en `schemas/package.json`, que el plan actual prohíbe tocar).

**Tests:**
```js
test("todo valor de parámetro con un carácter fuera de [a-z0-9_.-] se rechaza", () => fc.assert(fc.property(
  fc.string({ minLength: 1, maxLength: 60 }).filter((s) => /[^a-z0-9_.-]/.test(s)),
  (s) => { const o = ejemplo(); o.parametros.x = s; return validar(o) === false; })));
test("para cada operación existe al menos una orden válida (ninguna rama es imposible)", () => {
  for (const op of OPERACIONES) assert.ok(generarCon({ operacion: op }, 200).some(validar), op);
});
```

### M8. Contratos dirigidos por el consumidor (Central, agente, isla)

**Riesgo.** Cada contrato tiene un productor y uno o más consumidores:

| Contrato | Productor | Consumidor |
|---|---|---|
| `orden` | Central | agente |
| `orden-resultado` y `estado-nodo` | agente | Central |
| `derechos` | Central | isla |

Hoy el esquema lo escribe un tercero (este plan) y ningún consumidor declara qué campos usa de verdad. Si mañana el
agente pasa a depender de algo que el esquema permite pero que Central no garantiza, por ejemplo que `vence_en` sea
como mucho 24 h después de `emitida_en` (anexo §2, ejemplo), nadie se entera hasta producción.

**Cómo lo hacen otros.** Pact (<https://docs.pact.io/>) es la referencia: el consumidor escribe sus expectativas, el
productor las verifica en su CI y un broker cruza versiones. Versiones verificadas:
- `@pact-foundation/pact` 17.1.4;
- `pact-foundation/pact-php` 10.3.0 estable (11.0.0 está en alfa). Funciona sobre la biblioteca FFI de Pact, así que
  necesita la extensión FFI de PHP.

Hoy no tiene sentido: los endpoints no existen (anexo §8, `plan.md:1634`) y montar un broker es caro.

**Propuesta ahora.** La versión liviana, sin broker. Cada consumidor deja sus casos en
`schemas/<pieza>/consumidores/<consumidor>.json`, con el formato del corpus de M2 más `expect` (como
`conformance.json`), y el CI del productor los corre. Ejemplos:
- `orden/consumidores/agente.json`: «retirar sin firma_staff → `rechazada`», «vencida → `rechazada`», «misma
  `orden_id`+`operacion` dos veces → `sin_cambios`»;
- `derechos/consumidores/isla.json`: «época 6 después de 7 → se descarta», «`seats` ausente → inválida».

Pact se reevalúa en PU-3, cuando existan `tomar`, `resultado` y `/derechos/v1`.

**Costo:** chico ahora; grande si se adopta Pact con broker.

**Test:** el mismo recorrido de M2. Cuando exista el agente, su propio test carga `consumidores/agente.json` y compara
`expect` con lo que responde.

### M9. Firma, forma canónica y repetición

**Riesgo.** Todo esto está fuera de alcance del plan (`plan.md:1637`, D12 abierta), pero ya hay decisiones del anexo
que dependen de que cada lenguaje calcule lo mismo:
- **`catalogo.sha256` de la orden** (anexo §2). Si Central (PHP) re-serializa el catálogo y el agente lo recalcula en
  otro lenguaje, `json_encode` y `JSON.stringify` difieren en números (`1.5` UF del ejemplo, `1e21`), en escapes y en el
  orden de las claves: el hash no calza y **toda orden se rechaza**. Lo más simple es definir el hash como el de los
  **bytes del archivo en ese `commit`**, sin re-serializar. Esto va al README de `orden` como regla del consumidor.
- **La firma de la orden y la de derechos** se calculan sobre la «forma canónica» (anexo §2, §4). El estándar es JCS,
  RFC 8785 (<https://www.rfc-editor.org/rfc/rfc8785>), con vectores de prueba en su apéndice. En npm existe
  `canonicalize` 5.1.0. No verifiqué una implementación PHP de JCS que pueda recomendar: queda para D12.
- **Repetición:** la orden se idempotiza por `orden_id`+`operacion` y vence con `vence_en`; los derechos usan la
  `epoca`, que no puede retroceder; el informe de estado lleva `emitido_en`, y un informe viejo reenviado podría mostrar
  sano un nodo caído. Nada de esto tiene vectores de prueba.
- **Fechas imposibles:** `fecha_utc` acepta `2026-13-45T25:61:61Z` (`orden/v1.schema.json:167`). JS da `Invalid Date`
  y PHP puede desbordar a otra fecha válida, así que la comprobación de vencimiento difiere según el lenguaje.
- **ULID que se desborda:** el patrón (`:162`) acepta un primer carácter mayor que `7`, lo que excede los 128 bits que
  fija la especificación de ULID. Hay bibliotecas que los rechazan: un id válido para el esquema puede no serlo para
  quien lo guarda.

**Propuesta ahora (sin criptografía):**
- vectores de consumidor en `orden/consumidores/agente.json`: vencida, `vence_en ≤ emitida_en`, fecha imposible,
  repetida;
- en `derechos/consumidores/isla.json`: época que retrocede;
- arreglos de esquema: primer carácter del ULID `[0-7]` y mes/día/hora acotados en el patrón de fecha.

Las firmas reales y los vectores JCS van a PU-3, cuando D12 fije algoritmo y formato.

**Costo:** chico ahora; mediano en PU-3.

**Test:**
```js
test("ULID con primer carácter > 7 se rechaza", () => { const o = ejemplo(); o.orden_id = "8" + o.orden_id.slice(1);
  assert.equal(validar(o), false); });
test("fecha imposible se rechaza", () => { const o = ejemplo(); o.emitida_en = "2026-13-45T25:61:61Z";
  assert.equal(validar(o), false); });
```

### M10. Suite de conformidad de la interfaz `Entitlements`

**Riesgo.** La regla más importante del anexo §5 («ante `Unavailable` se **niega** todo lo que amplía privilegios o
inicia un consumo»; `report` idempotente por tramo) vive en un docblock. Los tests del plan solo prueban
`LocalEntitlements`, que nunca responde `Unavailable` (`plan.md:1047-1062`). La implementación por red de PU-4 y los
adaptadores `SeatLimit` y `Capacidades` llegarán sin una prueba común que los obligue.

**Propuesta.** Una función de conformidad que toda implementación debe pasar (`tests/Core/ConformidadEntitlements.php`)
más un doble de prueba `CentralCaida`. Exige:
- que `lease` nunca devuelva `granted` cuando la implementación está en `Unavailable`;
- que `report` repetido con el mismo tramo no cambie el saldo;
- que `limit` nunca devuelva `unlimited` salvo en la implementación local, que se elige de forma explícita.

**Costo:** chico.

**Test:**
```php
dataset('implementaciones', [fn () => new LocalEntitlements, fn () => new CentralCaidaEntitlements]);
it('sin Central no concede tramos nuevos', function (Closure $f) {
    $r = $f()->lease('ia', 1);
    expect($r->isGranted() && $r->isUnavailable())->toBeFalse();
})->with('implementaciones');
```

## 4. Resumen

| # | Mejora | Riesgo principal que cubre | Costo |
|---|---|---|---|
| M1 | Mutación de esquemas | Reglas aflojadas sin que falle un test (ya hay ≥12 candidatas por lectura) | mediano |
| M2 | Corpus en archivos | Inválidos no reutilizables ni congelables | chico |
| M3 | Sello de v1 publicado | Editar v1 hace que agentes viejos rechacen todo | chico + CI |
| M4 | Compatibilidad entre versiones | Oleadas con v1 y v2 conviviendo | chico hoy |
| M5 | Cruce PHP↔JS | `$` de PCRE, enteros > 2^53, `1.0` | mediano |
| M6 | Entradas hostiles | Sin `maxItems` en ningún arreglo; `allErrors` en producción | chico |
| M7 | Propiedades y generación | Ramas `if/then` imposibles; fuga de texto libre en `parametros` | chico–mediano |
| M8 | Contratos del consumidor (sin broker) | Supuestos del agente o la isla que el productor no garantiza | chico |
| M9 | Vectores de firma, fecha y repetición | Hash del catálogo, fechas imposibles, ULID desbordado, réplica | chico ahora |
| M10 | Conformidad de `Entitlements` | La regla de `Unavailable` queda sin prueba | chico |

## 5. Orden recomendado: tres carriles

Los tres van **después** de que termine `pu-contratos`: no tocan su plan ni sus tests de aceptación, y parten de su
rama ya aprobada. Los arreglos de esquema que salgan de acá (topes, ULID, fechas, `maximum`) se hacen **antes de
publicar v1**. Una vez publicado, cada uno sería un v2.

### Carril A: `pu-contratos-endurecer` (primero; solo `schemas/`, sin dependencias nuevas)

**Alcance:**
- M2: materializar las mutaciones de cada `.test.mjs` en `schemas/<pieza>/corpus/v1.json`. Los tests recorren el corpus
  y fijan cuántos casos hay.
- M1: `schemas/test/mutar-esquemas.mjs` (solo Ajv, ya instalado). Agregar al corpus los inválidos de cada mutante
  sobreviviente.
- M6: `maxItems`, `maxProperties` y `maxLength` en todos los arreglos, mapas y fechas, con topes que confirme César o el
  dueño de cada pieza; `maximum` 2^53−1 en todos los enteros.
- M9 (parte de esquema): ULID `^[0-7][0-9A-HJKMNP-TV-Z]{25}$` y fecha con mes, día, hora, minuto y segundo acotados.
- Los casos de M5 que ya se pueden escribir: `\n` final, entero 2^53+1, `1.0`, emoji en `maxLength`.

**Criterio de aceptación:**
- `cd schemas && npm test` sale 0;
- `mutar-esquemas` informa **0 mutantes vivos** en las cinco piezas (o siete, si ya está #155);
- todo arreglo de los esquemas `hefesto.*/v1` tiene `maxItems` (lo comprueba un test que recorre el esquema);
- un informe de 100 000 unidades se rechaza por `maxItems` en menos de 500 ms;
- ningún esquema de F1, `mvp` ni `graduacion` cambia.

**Costo:** mediano.

### Carril B: `pu-contratos-cruce` (segundo; PHP y consumidores)

**Alcance:**
- M5: `opis/json-schema` 2.6.3 como dependencia de desarrollo de `packages/hefesto-php`. Un test Pest recorre todos los
  `schemas/*/corpus/v1.json` y exige el mismo veredicto que Ajv. Si hay una discrepancia, se documenta y se corrige el
  esquema, no el corpus.
- M8: `schemas/<pieza>/consumidores/{agente,isla,central}.json` con `expect`, como `conformance.json`.
- M9 (parte de consumidor): vectores de vencida, repetida, época que retrocede e informe viejo, y la regla «`sha256` del
  catálogo = bytes del archivo en `commit`» escrita en el README de `orden`.
- M10: suite de conformidad de `Entitlements` con `LocalEntitlements` y `CentralCaidaEntitlements`.

**Criterio de aceptación:**
- Pest corre el corpus completo sin discrepancias entre opis y Ajv;
- PHPStan nivel 8 sin errores;
- la suite de conformidad pasa con las dos implementaciones;
- existe al menos un archivo de consumidor por contrato con productor y consumidor distintos (`orden`,
  `orden-resultado`, `estado-nodo`, `derechos`).

**Costo:** mediano.

### Carril C: `pu-contratos-candado` (tercero; necesita visto bueno de César porque toca `.github/` y dependencias)

**Alcance:**
- M3: `schemas/publicados.json` con los sellos de las piezas **ya aceptadas por su dueño** (hoy ninguna: el anexo
  sigue en borrador), un test de sello sin `description`/`title` y un corpus que solo puede crecer.
- Un paso en `esquemas-ui.yml` que compare `publicados.json` contra `origin/develop`: entradas nuevas sí, cambiadas no.
  Requiere `fetch-depth: 0` o un `git fetch` de la rama base.
- CODEOWNERS sobre `schemas/*/v1.schema.json` y `schemas/*/corpus/`.
- M7: `fast-check` 4.11.0 y `json-schema-faker` 0.6.4 como dependencias de desarrollo de `schemas/`, con dos
  propiedades: valores de `parametros` y «cada operación tiene al menos una orden válida».
- M4: la regla de compatibilidad escrita en `schemas/README.md`.

**Criterio de aceptación:**
- una PR de prueba que edita una restricción de un v1 sellado hace fallar el CI con el mensaje «un v1 publicado no se
  edita: publicá v2»;
- una PR que agrega un caso al corpus pasa;
- las dos propiedades de fast-check corren con semilla fija, 1000 casos, en verde.

**Costo:** chico a mediano.

**Queda para PU-3, no ahora:**
- Pact con broker (M8 completo);
- vectores JCS de RFC 8785 y verificación de firmas reales (M9 completo, después de D12);
- el test de compatibilidad v1→v2 (M4), cuando exista el primer v2.

## Fuentes

- JSON Schema Test Suite: <https://github.com/json-schema-org/JSON-Schema-Test-Suite>
- Compatibilidad de JSON Schema en Confluent: <https://docs.confluent.io/platform/current/schema-registry/fundamentals/serdes-develop/serdes-json.html>
- Seguridad de Ajv (ReDoS, `maxItems`, `allErrors`): <https://ajv.js.org/security.html>
- Buf, detección de cambios que rompen compatibilidad: <https://buf.build/docs/breaking/overview/>
- Bowtie, comparación de validadores: <https://bowtie.report/>
- Pact: <https://docs.pact.io/>
- RFC 8785 (JCS): <https://www.rfc-editor.org/rfc/rfc8785>
- Versiones consultadas el 1-dic-2026 en registry.npmjs.org y repo.packagist.org: ajv 8.20.0, fast-check 4.11.0,
  json-schema-faker 0.6.4, @stryker-mutator/core 10.1.1, json-schema-diff 1.0.0 (README: draft-07),
  @pact-foundation/pact 17.1.4, canonicalize 5.1.0, opis/json-schema 2.6.3 (README: draft 2020-12),
  justinrainbow/json-schema 6.16.0 (README: hasta 2019-09), pact-foundation/pact-php 10.3.0 estable / 11.0.0-alpha3.
