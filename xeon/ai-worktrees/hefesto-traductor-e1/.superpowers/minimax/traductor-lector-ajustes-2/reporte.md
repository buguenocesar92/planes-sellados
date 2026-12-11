# Reporte — traductor-lector-ajustes-2 (carril 3c-0)

Base del carril: `85c3579c` (`base-carril.txt`). Commits: tarea 1 `7348c25a`, tarea 2 `524e685d`,
tarea 3 `3d6ac2dc`, tarea 4 (ver `git log`).

## Medición de precondiciones del POS (`traducciones/pos/observar/salida/medicion-precondiciones.json`)

| Clase | Antes | Después |
|---|---|---|
| coincide | 74 | 76 |
| parcial | 31 | 31 |
| indeterminada | 63 | 61 |
| idempotente | 2 | 2 |
| difiere | 0 | 0 |

- **Difieren:** ninguno.
- **Errores de tipo:** de 12 a 1. Desaparecen los de `hold/maximo_50_ventas_en_espera` (8, causa B),
  `cash/indica_un_motivo`, `void/indica_el_motivo` y `stock/indica_un_motivo` (1 cada uno, causa A). Queda
  `return/la_cantidad_supera_lo_pendiente_de_devolucion` (1): su expresión usa la línea `l` de la venta
  (`buscar(buscar(estado.sales, …).lines, v => v.product == x.product).qty`); en el original esa línea la valida
  antes `linea_invalida_o_duplicada`, que no tiene expresión, así que en el dorado donde la línea no existe el
  original lanza «Línea inválida o duplicada» y la expresión compilada evalúa `.qty` sobre `null`. Lo deduje del
  origen (`lib/advanced.ts`); no aislé el dorado concreto.
- Los 61 dorados indeterminados restantes, contados por precondición en `indeterminadas` (un dorado puede caer en
  varias): 537 `sin_expresion`, 15 `consulta` (payment y supplier_payment) y 1 `error_de_tipo` (el de arriba).

## Huecos de oráculo del POS tras observar

`informe-observar.json`: `huecos_por_destino.despues` = emisor 5, ia 23, **oráculo 1** (antes del carril: 2).
Queda `operaciones/hold` `tipo_de_entrada` (`lib/advanced.ts:19`). El hueco `transicion_dinamica` de
`receive_purchase` desapareció: la operación es de `Purchases` con `draft → received`.
`errores_de_despacho` = `["Operación desconocida"]` y `patron.lista_idempotencia` = `processed` en el informe.

## Medición de estado (`medicion-estado.json`)

63 estados, 63 ok, 0 fallidos, ningún campo sin original (igual que antes).

## Cifras del lector

| Origen | Unidades | Sin IA | Precondiciones con expresión | Para IA | Para oráculo |
|---|---|---|---|---|---|
| POS | 149 | 84,6 % | 80 / 103 | 23 | 11 (antes 12) |
| Reservas | 84 | 86,9 % | 37 / 47 | 11 | 23 |

Ninguna meta del lector bajó: `test_lector_reales.py` y `test_observar_reales.py` pasan con POS y reservas
exigidos (16 passed).

## Tests existentes cambiados

Autorizados por el plan:
- `data-py/tests/traductor/test_lector_expresiones.py:29-30` — salidas de `a.reason?.trim()` y `a.l?.includes(a.v)`.
- `data-py/tests/traductor/test_lector_operaciones.py:92-96` — `indica_el_motivo` de `void_ticket` (partido en
  varias líneas por el largo).
- `data-py/tests/traductor/test_lector_patron.py` — `PATRON_CAJA` gana `"lista_idempotencia": "processed"` y
  `PATRON_TURNOS` `"lista_idempotencia": None`.

Por la regla «falla solo porque fija una expresión antigua de B» (el fixture `lector_caja/lib/extra.ts:2`
normaliza `s.orders ??= []` y el delegado `extra` la llama con el estado):
- `data-py/tests/traductor/test_lector_operaciones.py:17` — `ORDER` pasa a
  `buscar((estado.orders ?? []), x => x.id == entrada.id)` (lo usan `receive_order` y `cancel_order`).
- `data-py/tests/traductor/test_lector_operaciones.py:65` — `pedido_inexistente` de `drop` pasa a
  `algun((estado.orders ?? []), x => x.id == entrada.id)`.

## Desviaciones y notas

- `test_lector_ajustes2.py`: la línea de `PEDIDOS` con `s.orders.push(…)` medía 106 caracteres y `ruff check`
  (E501, límite 100) la rechaza; se partió en dos literales adyacentes con el mismo valor. Además `ruff format`
  reformateó la aserción de `test_el_patron_publica_la_lista_de_idempotencia` (misma tupla, en varias líneas).
- A: la `X` de `(X == null ? null : F)` se escribe con la regla existente de `_posfijo` (paréntesis si la
  traducción del objeto no es un primario). En todos los casos del plan es idéntica a la traducción del objeto;
  evita que `(a.b || c)?.trim()` salga con la precedencia rota.
- B: la «raíz de estado» de la llamada a la normalizadora es cualquier nombre que el marco del despachador o del
  delegado tenga como `estado` (en el POS, `s = structuredClone(original)`, no el parámetro). Solo cuentan las
  llamadas que son sentencias directas del cuerpo.
- D: la «raíz de estado del despachador» para `lista_idempotencia` es su primer parámetro más los
  `const x = structuredClone(<raíz>)` del prólogo (el POS clona antes del `if(s.processed.includes(…))`).
- Rojo de la tarea 1: el primer intento murió esperando cupo de `carga-segura` (límite de 10 min del proceso en
  segundo plano) y dejó un `inicio` sin `fin`; ese marcador se retiró como `### VERIFICAR-RETIRADO` (salida
  intacta) y el comando se repitió en serie.
- Rojo de la tarea 4: como prevé el plan, escrito después de las tareas 1 a 3 salió en verde (registrado, exit 1
  del `--rojo`). Para tener además un rojo real se devolvió temporalmente `lector/` y `observar/` a la base del
  carril (`git checkout <base> -- …`), se repitió el mismo comando (4 fallan) y se restauró con
  `git checkout HEAD -- …`.
- Las corridas PHP muestran 2 *warnings* de `vlucas/phpdotenv` porque el worktree no tiene `.env`; no son fallos
  (exit 0, 6 aserciones).

## Pendiente: bloqueo en el cierre

El `pytest` completo de `data-py` del cierre sale con 1: `test_observar_reales.py:63` fija `antes == 38` huecos de
oráculo y ahora son 37 (desapareció el `transicion_dinamica` de `receive_purchase`, efecto buscado de la tarea 2).
No está entre los cambios de test autorizados; detalle y cambio propuesto en `bloqueo.md`. El resto del cierre
salió con 0.

## Ronda 2

- Se aplicó el único cambio que autoriza la ampliación: `data-py/tests/traductor/test_observar_reales.py:63`,
  `assert antes == 38` → `assert antes == 37`. Commit `1a82332a` («test(traductor): el POS deja 37 huecos de
  oráculo tras corregir la entidad de recibir una compra»).
- Repetidos letra por letra con tarea 4, en serie, todos con exit 0:
  - `pytest` completo de data-py: `1372 passed, 19 skipped` (antes `1 failed, 1371 passed`).
  - `ruff check .`: «All checks passed!»; `ruff format --check .`: «132 files already formatted».
  - grep de `CARGA_`: sin coincidencias; atribución: `sin-atribucion`; alcance: `dentro-del-alcance`.
  - Estado de los orígenes: POS limpio; reservas con los mismos cambios ajenos que antes del carril
    (` M .gitignore`, `?? middleware.js`, `?? tests/middleware.test.mjs`).
  - `git status --porcelain -- data-py docs generador tests traducciones`: sin salida.
- `verificacion.txt` no se editó en esta ronda. La marca `### VERIFICAR-RETIRADO` de la tarea 1 (línea 4) sigue
  ahí como la dejó la ronda 1; la retira el arquitecto.
- El bloqueo de la ronda 1 queda resuelto (archivo `bloqueo-resuelto-ronda1.md`); no hay `bloqueo.md` abierto.

## Ronda 3 — el corte opcional alcanza a toda la cadena

- **Cambio (decisión 1, nueva redacción).** La guarda `(X == null ? null : F)` ya no la pone `_metodo`/`_miembro`
  sobre el eslabón inmediato: la pone la cima de la cadena (`_con_corte` envuelve las reglas de `member_expression`
  y `call_expression` en `lector/expresiones.py`). Se recorre la cadena de derecha a izquierda; cada `X?.` cuyo
  resto contiene una llamada o un `length` aporta una guarda, y se anidan de izquierda (externa) a derecha
  (interna). `F` es la traducción de la cadena entera. Un `x!` no corta la cadena; los paréntesis sí. La raíz de
  una traducción (`traducir_nodo`, profundidad 0) siempre cuenta como cima.
- **Tests:** en `test_lector_ajustes2.py` los dos casos de `OPCIONAL` que pide el plan, los cuatro nuevos y
  `test_el_corte_opcional_no_deja_un_error_de_tipo_pendiente`. Rojo registrado con tarea 1 (6 fallan); verde
  26 passed; `pytest tests/traductor` 497 passed, 19 skipped. Commit `74cf76f1`.
- **POS:** ninguna expresión del POS cambió con esta regla (las tres guardas siguen siendo
  `(entrada.reason == null ? null : recortar(entrada.reason))` en `cash`, `void` y `stock`), así que ningún test
  existente tuvo que cambiar. La medición nueva es idéntica a la de la ronda 1:

  | Clase | Antes del carril | Ronda 1 | Ronda 3 |
  |---|---|---|---|
  | coincide | 74 | 76 | 76 |
  | parcial | 31 | 31 | 31 |
  | indeterminada | 63 | 61 | 61 |
  | idempotente | 2 | 2 | 2 |
  | difiere | 0 | 0 | 0 |

  Errores de tipo: 1 (el de `return`, misma causa que arriba). Huecos tras observar: emisor 5, ia 23, oráculo 1.
  Estado: 63/63 ok. Lector: POS 84,6 % sin IA, 80/103 precondiciones con expresión; reservas 86,9 %, 37/47.
- **Ítem 2 de la revisión (`reporte.md`):** el archivo cubre todo lo del paso 4 de la tarea 4 (tabla antes →
  después, difieren, errores de tipo con su causa, huecos de oráculo, medición de estado y cifras del lector). Su
  contenido se copia a `docs/traductor/medicion-pos.md` (versionado).
- **Docs:** `docs/traductor/expresiones.md`, fila del `?.` con llamada o `length` reescrita para toda la cadena, y
  en «Pérdidas conocidas» se quitó el caso `a.o?.name.trim()`.
- `verificacion.txt` no se editó. La marca `### VERIFICAR-RETIRADO` de la tarea 1 sigue donde la dejó la ronda 1.
- **Cierre de la ronda 3** (todo con tarea 4, en serie, exit 0): reales del POS 4 passed; reales POS + reservas
  16 passed; tres regeneraciones; PHP `PrecondicionesPosTest` + `EstadoPosTest` (6 aserciones, 2 warnings del
  dotenv por no haber `.env`); `pytest` completo 1377 passed, 19 skipped; ruff check y format; mypy; bandit;
  `pest --testsuite=Generador` (exit 0, 1 risky ya existente); red-team-fuzzer 0 ALTO / 0 MEDIO;
  universal-pattern-detector exit 0 (hallazgos BAJO de complejidad; el plan decidió que no amerita patrón);
  `CARGA_` sin coincidencias; `sin-atribucion`; `dentro-del-alcance`; orígenes como antes del carril; `git status`
  de data-py/docs/generador/tests/traducciones vacío. Commits de la ronda: `74cf76f1` (fix) y `4b5c17e4` (docs).
  `docs/traductor/medicion-pos.md` se copió antes de esta viñeta de cierre.

## Ronda 4 — el corte opcional se evalúa con el runtime

- **Hecho tal cual el plan:** fixture `tests/Generador/fixtures/traductor/expresiones/corte-opcional.json` (15
  casos), `tests/Generador/Traductor/Expresiones/CorteOpcionalTest.php` (sin retoques: Pint y PHPStan lo aceptan
  como está) y, en `data-py/tests/traductor/test_lector_ajustes2.py`, `import json` y
  `test_el_lector_emite_las_expresiones_que_php_evalua_en_el_corte_opcional` en lugar de
  `test_el_corte_opcional_no_deja_un_error_de_tipo_pendiente`. Sin cambios en código de producción.
- **Desviación de forma:** `ruff format` parte en tres líneas la asignación de `CORTE` (pasaba de 100 columnas,
  E501). Mismo valor.
- **Rojo** (tarea 1): `CorteOpcionalTest.php` antes de crear el fixture, 2 failed (`file_get_contents` del
  fixture inexistente). **Verde:** 18 casos pasan (15 del fixture, 2 de «sin el corte lanza `ErrorDeTipoJs`», 1
  de conteo); los 18 avisos son del dotenv por no haber `.env` en el worktree, igual que en `SemanticaTest`.
  `pytest tests/traductor/test_lector_ajustes2.py`: 26 passed. Ningún caso del fixture tuvo que cambiar.
- **Docs:** `docs/traductor/expresiones.md`, en «Pérdidas conocidas» (punto 2): el corte da `null` donde
  JavaScript da `undefined` y `CorteOpcionalTest.php` lo evalúa.
- **Cierre** (tarea 4, en serie): `pytest` completo 1377 passed, 19 skipped; ruff check y format; mypy; bandit;
  `pest --testsuite=Generador` exit 0 (9648 aserciones, +18 respecto de la ronda 3; el 1 risky ya existía);
  PHPStan `[OK] No errors`; `pint --test` passed; red-team-fuzzer 0 ALTO / 0 MEDIO; universal-pattern-detector
  exit 0 (0 ALTO, 0 MEDIO, 167 BAJO de complejidad, ya decididos); `CARGA_` sin coincidencias; `sin-atribucion`;
  orígenes como antes del carril; `git status` de data-py/docs/generador/tests/traducciones vacío.
- **Bloqueo:** el chequeo de alcance sale con 1 solo por los dos archivos que esta ronda autoriza bajo
  `tests/Generador/`. Defecto del plan; detalle en `bloqueo.md`. No se repitió con otro texto.
- Commit de la ronda: `d682e6fa` («test(traductor): el corte opcional se evalúa con el runtime de expresiones»),
  más un commit de docs con esta copia a `docs/traductor/medicion-pos.md`.
- `verificacion.txt` no se editó; la marca `### VERIFICAR-RETIRADO` de la tarea 1 sigue donde la dejó la ronda 1.
