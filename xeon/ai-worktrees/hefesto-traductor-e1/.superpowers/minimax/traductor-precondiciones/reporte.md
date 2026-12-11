# Reporte: traductor-precondiciones (carril 4c-0)

Base del carril: `a4e1cf87` (`base-carril.txt`). Commits:

- `5fda2d17` feat(traductor): precondiciones compiladas dentro del módulo y su evaluador (tarea 1)
- `d8033777` feat(traductor): medidor de precondiciones contra los dorados (tarea 2)
- `306d01d1` feat(traductor): medición de las precondiciones del POS contra sus dorados y documentación (tarea 3)

## Bloqueo abierto (ver `bloqueo.md`)

Un caso del dataset de `casa` (`['${a} y ${b.c}', "uno\ny dos", true]`) contradice la decisión 1 («el resto,
literal»): la cadena no contiene `" y "`. No se editó ni el test ni la regla; `casa` sigue la regla escrita (la
misma del lector). Ese único caso queda en rojo y arrastra a 1 la salida de `PrecondicionesTest.php`,
`tests/Generador/Traductor/Operaciones`, `tests/Generador/Traductor` y `--testsuite=Generador`. Todo lo demás de
esas corridas pasa.

## Desviaciones del plan

1. **`errores_de_despacho` se lee del informe del lector**, `traducciones/pos/lector/salida/informe-lector.json`.
   El plan dice `informe["errores_de_despacho"]` y nombra `informe-observar.json`, pero ese informe no trae la
   clave (sus claves: `formato, slug, patron, forma, pendientes, …, huecos_por_destino`); sí la trae el del lector
   (`["Operación desconocida"]`). `campo_idempotencia` se toma de `informe-observar.json` como dice el plan (está
   en los dos con el mismo valor, `requestId`). Por eso `PrecondicionesPosTest` exige también `informe-lector.json`
   para no omitirse.
2. **Rojo de la tarea 1**: la corrida `--rojo` quedó en cola de `carga-segura` mientras ya había escrito la
   implementación; para que el rojo fuera real aparté los archivos nuevos fuera del repo hasta que la corrida
   terminó (exit 2, 22 fallos) y los devolví. Sin `git stash`.
3. Los warnings de Pest (`file_get_contents`) son del entorno del worktree (sin `.env`): aparecen igual en
   `EstadoTest.php`, ajeno a este carril.

## Medición del POS

`PrecondicionesPosTest` con `TRADUCTOR_EXIGIR_POS=1`, 30-nov-2026. Análisis del emisor: 80 `compilada`,
23 `sin_expresion`, 0 con error de compilación.

### `por_clase` (170 dorados de operación)

| coincide | parcial | difiere | indeterminada | idempotente | despacho | error_no_de_dominio | sin_operacion |
|---|---|---|---|---|---|---|---|
| 74 | 31 | 0 | 63 | 2 | 0 | 0 | 0 |

De los 108 rechazos, 45 coinciden y 63 quedan indeterminados; de los 62 aceptados, 29 coinciden, 31 son parciales
y 2 idempotentes. Las 190 observaciones traen `error_nombre` `Error` (108) o nulo (82), así que no hay errores
ajenos al dominio; ningún dorado rechaza con un error de despacho.

### `por_operacion`

| Operación | coincide | parcial | indeterminada | idempotente |
|---|---|---|---|---|
| cancel_purchase | 2 | | | |
| cash | 5 | | 1 | |
| close | 7 | | | |
| customer | 3 | | | |
| hold | 3 | 3 | 4 | |
| open | 11 | | | |
| payment | 3 | 4 | 2 | |
| product | | 1 | 6 | |
| purchase | 2 | 3 | 7 | |
| receive_purchase | 6 | | | |
| remove_hold | 2 | | | |
| return | 5 | 6 | 11 | |
| sale | 4 | 10 | 21 | 2 |
| settings | 2 | | | |
| stock | 6 | | 1 | |
| stocktake | 6 | | | |
| supplier | 4 | | | |
| supplier_payment | 2 | 2 | 3 | |
| void | 1 | 2 | 7 | |

### `difieren`

Ninguno (0). Ninguna precondición compilada rechaza un caso que el original aceptó, y ningún rechazo del original
se explica con un mensaje distinto.

### `indeterminadas` por motivo

**`error_de_tipo`** (la expresión lanza `TypeError` de JavaScript sobre el estado inicial del dorado):

| Nodo | Veces | Expresión | Hipótesis |
|---|---|---|---|
| `cash/indica_un_motivo` | 1 | `recortar(entrada.reason)` | Lector: el original admite `reason` ausente (coerción u `?.` que no pasó al IR); `recortar` de un no-texto lanza |
| `stock/indica_un_motivo` | 1 | `recortar(entrada.reason)` | Lector, misma causa |
| `void/indica_el_motivo` | 1 | `recortar(entrada.reason)` | Lector, misma causa |
| `hold/maximo_50_ventas_en_espera` | 8 | `largo(estado.held) < 50` | Lector o medición: el estado inicial no trae `held` y el original lo inicializa antes (`?? []` o efecto previo) |
| `return/la_cantidad_supera_lo_pendiente_de_devolucion` | 1 | `todos(entrada.lines, x => … buscar(estado.sales, …).lines …)` | Medición: el original corta antes en otra comprobación (venta inexistente) y aquí `buscar(…)` indefinido se lee como `.lines` |

**`consulta`** (consulta del IR no implementada en este carril):

| Nodo | Veces | Expresión |
|---|---|---|
| `payment/el_abono_supera_la_deuda` | 9 | `numero(entrada.amount) <= consulta.balance(estado, entrada.customer)` |
| `supplier_payment/el_pago_debe_ser_mayor_a_cero_y_no_superar_el_saldo` | 6 | `numero(entrada.amount) > 0 && numero(entrada.amount) <= consulta.supplier_balance(estado, entrada.supplier)` |

**`sin_expresion`** (el lector no escribió la expresión; huecos para IA u oráculo):

| Nodo | Veces |
|---|---|
| `hold/producto_invalido_o_duplicado` | 10 |
| `product/importe_invalido_utiliza_pesos_enteros` | 7 |
| `product/importe_invalido_utiliza_pesos_enteros_2` | 7 |
| `product/importe_invalido_utiliza_pesos_enteros_3` | 7 |
| `product/nombre_y_sku_obligatorios` | 7 |
| `product/sku_o_codigo_de_barras_duplicado` | 7 |
| `purchase/el_documento_ya_esta_registrado_para_este_proveedor` | 12 |
| `purchase/producto_invalido_o_duplicado` | 12 |
| `return/el_cliente_ya_abono_parte_del_credito_requiere_conciliacion_ant` | 22 |
| `return/el_reembolso_supera_lo_pagado_por_ese_medio_divide_la_devolucio` | 22 |
| `return/la_devolucion_debe_tener_un_valor_positivo` | 22 |
| `return/linea_invalida_o_duplicada` | 22 |
| `sale/el_descuento_supera_el_subtotal` | 37 |
| `sale/el_total_debe_ser_mayor_a_cero` | 37 |
| `sale/importe_invalido_utiliza_pesos_enteros_2` | 37 |
| `sale/importe_invalido_utiliza_pesos_enteros_3` | 37 |
| `sale/los_pagos_deben_sumar_el_total_exacto` | 37 |
| `sale/medio_combinado_invalido` | 37 |
| `sale/medios_de_pago_duplicados_o_vacios` | 37 |
| `sale/pago_insuficiente` | 37 |
| `sale/producto_duplicado` | 37 |
| `sale/se_excede_el_limite_de_credito` | 37 |
| `void/una_venta_con_devoluciones_no_se_puede_anular_devuelve_el_saldo` | 10 |

Ninguna causa se corrigió en este carril (lector, compilador y runtime `Js` fuera de alcance).

## Verificación (registrada en `verificacion.txt`)

| Comando | Salida |
|---|---|
| T1 `PrecondicionesTest.php` (rojo) | 2 (22 fallos) |
| T1 `PrecondicionesTest.php` | 1: solo el caso de `bloqueo.md` |
| T2 `MedidorTest.php` (rojo / verde) | 1 / 0 |
| T2 `tests/Generador/Traductor/Operaciones` | 1: solo el caso de `bloqueo.md` |
| T3 `PrecondicionesPosTest.php` con `TRADUCTOR_EXIGIR_POS=1` (rojo / verde) | 2 (archivo inexistente) / 0 |
| T3 `tests/Generador/Traductor` | 1: solo el caso de `bloqueo.md` (1 fallo, 1870 aserciones) |
| T3 `--testsuite=Generador` | 1: solo el caso de `bloqueo.md` (1 fallo, 9629 aserciones) |
| PHPStan completo, `pint --test`, `red-team-fuzzer` | 0 |
| `universal-pattern-detector --with-semgrep .` | 0; sobre los archivos del carril, uno a uno: solo BAJO (`recorrer` con 6 parámetros, fijado por el plan; `Medidor::clasificar` con 7 parámetros y 61 líneas). El plan decidió que no amerita patrón |
| Sin `CARGA_*`, sin atribución, dentro del alcance, `git status` limpio | 0 |

## Pendientes

- El lector debería guardar en su informe el nombre de la lista de idempotencia (`processed`).
- Decidir si `errores_de_despacho` debe viajar también al informe de observar.
- Arreglar el caso del dataset de `casa` (ver `bloqueo.md`).

## Ronda 2

El bloqueo de la ronda 1 se resolvió con la ampliación de la tarea 1 del plan (`bloqueo.md` quedó como
`bloqueo-resuelto-ronda1.md`). Commit `388ec5ae` test(traductor): un tramo de plantilla puede abarcar un salto de
línea. Único cambio: en `PrecondicionesTest.php`, el caso `['${a} y ${b.c}', "uno\ny dos", true]` pasa a
`"uno\ndos y tres", true` y se añade debajo `"uno\ny dos", false`. No se tocó la implementación.

Repetidos con el mismo texto y el mismo número de tarea, todos con salida 0 en `verificacion.txt`:

| Comando | Salida |
|---|---|
| T1 `PrecondicionesTest.php` | 0 (84 aserciones) |
| T2 `tests/Generador/Traductor/Operaciones` | 0 (105 aserciones) |
| T3 `tests/Generador/Traductor` | 0 (1871 aserciones) |
| T3 `--testsuite=Generador` | 0 (9630 aserciones, 1 risky ajeno al carril) |
| T3 PHPStan completo, `pint --test`, `red-team-fuzzer`, `universal-pattern-detector` | 0 |
| T3 grep de `CARGA_`, sin atribución, dentro del alcance, `git status` limpio | 0 |

Los «Pendientes» de la ronda 1 siguen abiertos, salvo el caso de `casa`, que ya quedó resuelto.
