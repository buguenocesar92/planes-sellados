Revisión de la ronda 1: el carril cumple el plan en lo que cubren sus tests, pero la corrida real sobre el POS muestra dos precondiciones con la negación mal colocada, y hay cinco defectos más de la misma familia (salida incorrecta o incompleta sin hueco). No ejecuté nada: leí el código, el plan, `verificacion.txt` y las salidas en `traducciones/*/lector/salida/`.

**Lo que está conforme**
- **Verificación:** los 65 bloques de `verificacion.txt` cierran; los 8 rojos fallaron y cada comando que salió ≠ 0 se repitió literal con salida 0. Conteos finales: 23 / 14 / 62 / 10 / 28 / 22 passed, 11 passed con los orígenes reales, `pytest` completo 1289 passed.
- **Tests y fixtures:** idénticos al plan. Desviaciones declaradas en `reporte.md` y aceptables: `EsquemasTraductorTest.php:115` pasa de 51 a 53 y `test_lector_reales.py` pierde un `import Any` sin uso.
- **Alcance:** 39 archivos tocados, todos dentro del carril; oráculo y `generador/` intactos; commits sin atribución a IA.
- **Seguridad de la lectura:** `origen.py` confina rutas y enlaces, rechaza nombres prohibidos y aplica topes; el paquete no ejecuta, no sale a red y no importa el importador ni el oráculo. No hay casos cableados para las fixtures.

**Cambios requeridos**

1. `data-py/src/hefesto_data/traductor/lector/expresiones.py:527` (regla `non_null_expression`) — el lector emite una condición falsa como «extraída».
   - **Evidencia:** `traducciones/pos/lector/salida/sistema.ir.json:1721` (`void`) trae `algun(!estado.returns, r => …)`; `purchase/el_documento_ya_esta_registrado_para_este_proveedor` trae `algun(!estado.purchases, …)`. La negación quedó sobre la colección, no sobre el resultado.
   - **Causa probable** (no pude ver el origen): tree-sitter analiza `!s.x!.some(f)` como `((!s.x)!).some(f)` y la regla descarta el `!` posfijo.
   - **Corrección:** si el hijo de un `non_null_expression` es un `unary_expression`, lanzar `NoTraducible("no_traducible", "non_null_expression")`. Reasociar bien es regla nueva, fuera de alcance.
   - **Test:** archivo nuevo `data-py/tests/traductor/test_lector_regresiones.py` (no se tocan los tests del plan): `traducir("!s.orders!.some((x:any)=>x.id===a.id)", RAICES)` lanza ese `NoTraducible`. Los tests de los ítems 2 a 6 van en el mismo archivo.
   - **Después:** repetir literal los comandos de la Tarea 8 (real, `traducir-leer` sobre POS y reservas, `pytest`, ruff, mypy) y actualizar las cifras en `docs/traductor/README.md:63-65` y en `reporte.md`. Las metas no se tocan.

2. `datos.py:1246-1274` (`_escribe`) y `datos.py:188-210` (`Ambientes.de_marco`) — una escritura en el estado puede quedar como «no es efecto», sin hueco.
   - **Qué pasa:** solo cuenta como alias el `const x = <estado>.<k>.find(…)` directo fuera de funciones anidadas. Con `a.lines.forEach(l=>{const p=s.items.find(…);p.stock-=l.qty})`, o con un alias de alias (`const ln=o.lines.find(…);ln.done=true`), E3 no aplica y E11 devuelve `NINGUNO`. El plan pide `efecto_no_clasificado` para toda escritura sin regla.
   - **Corrección:** en `_escribe`, sumar a `nombres` los alias del marco (`ctx.ambiente.marco.alias`) y todo local declarado en la sentencia o el segmento, con `declaradores(…)` incluyendo anidadas, cuyo valor nazca en estado o en otro alias (`raiz_de_ruta`, a punto fijo). Así E11 deja de devolver `NINGUNO`.
   - **Test:** los dos ejemplos dan `("operaciones/<id>/efectos", "efecto_no_clasificado", "ia")`.

3. `operaciones.py:1139-1147` (`_resolver`) — falta la garantía de O5 «toda `expresion` emitida cumple `validar(...) is None`».
   - **Qué pasa:** nunca se llama a `validar`. Un campo `a.año` o una variable `$l` producen texto fuera de `expr-ir-v1`.
   - **Corrección:** tras componer, `if validar(texto) is not None: return None, "no_traducible", ""`.
   - **Test:** `check(a.año>2000,'x')` deja la precondición sin `expresion` y con hueco.

4. Entradas TypeScript válidas que hoy terminan en `lector_ir_invalido` en vez de leerse:
   - **a)** `datos.py:1424-1425`: el `nombre_original` de un parámetro de consulta se escribe sin comprobar el patrón. Usar `NOMBRE_ORIGINAL.fullmatch(parametro)`; si no casa, omitirlo y anotar `consultas/<id>` en `nombres_no_representables`. Lo mismo para los `elementos` en `operaciones.py:1755`, que omiten pero no anotan.
   - **b)** `operaciones.py:1539-1542` (`_ids_unicos`): un slug de 63 caracteres repetido da `…_2` de 65 y rompe `identifier`. Recortar la base: `f"{base[:63 - len(sufijo)]}{sufijo}"`.
   - **c)** `operaciones.py:1608-1611`: `check(ok,'')` da `mensaje_original` vacío (el esquema exige al menos 1) y uno de más de 500 caracteres también rompe. Vacío → `"(sin mensaje)"`; largo → cortar a 500.
   - **Test:** un caso por letra; `leer` no lanza y `contract_errors == []`.

5. `operaciones.py:353-391` y `:445-456` (cuantificación) y `:487-506` (sustituciones) — nombres que se confunden dentro de una lambda.
   - **a)** La variable de un `for…of` o de una flecha de bloque no se compara con `RAICES_DEL_IR`. `for(const actor of a.l){check(actor.ok,'m')}` emite `todos(entrada.l, actor => actor.ok)`. En `_resolver`, una cuantificación con variable en `RAICES_DEL_IR` → `no_traducible`.
   - **b)** Al sustituir un `const` dentro de una lambda cuyo parámetro se llama igual que un identificador libre del valor, este queda capturado. `for(const l of a.lines){const q=Number(l.qty);check(s.items.some(l=>l.stock>=q),'m')}` emite `… l => l.stock >= numero(l.qty)`. Los cierres `sustituir` ignoran el contexto del punto de uso: comparar sus `ligados` con los de la definición (y registrar en `Contexto` los nombres re-ligados) y lanzar `NoTraducible("no_traducible", "identifier")` si el valor nombra libre alguno.
   - **Test:** los dos ejemplos quedan sin `expresion`.

6. `operaciones.py:251-256` (`_clasificar_locales`, `if nombre in vistos: continue`) — deuda que el propio `reporte.md:50-51` declara.
   - **Qué pasa:** dos `const` homónimos en bloques hermanos de una rama se resuelven al primero, y la precondición que usa el segundo sale con la expresión del primero.
   - **Corrección:** ante una segunda declaración del mismo nombre, sacarlo de `consts`, `alias` y de la raíz `ahora`, y no volver a registrarlo. Sus usos dan `identificador_libre` y, con el ítem 2, sus escrituras `efecto_no_clasificado`.
   - **Test:** `if(a.k){const p=s.a.find(…);check(p,'A')}else{const p=s.b.find(…);check(p,'B')}` → ambas sin `expresion`.

Todo lo nuevo se registra con `verificar.sh` y su número de tarea. El ítem 1 está confirmado con la salida real; los ítems 2 a 6 salen de leer el código y no tienen caso en las corridas de POS ni reservas.

VEREDICTO: CAMBIOS

El barrido completo de las expresiones confirma el ítem 1 y no cambia la revisión: en el POS hay exactamente dos precondiciones con la negación mal colocada y en reservas ninguna.

- `traducciones/pos/lector/salida/sistema.ir.json:289` — `purchase/el_documento_ya_esta_registrado_para_este_proveedor`: `algun(!estado.purchases, …)`.
- `traducciones/pos/lector/salida/sistema.ir.json:1721` — `void/una_venta_con_devoluciones_no_se_puede_anular_devuelve_el_saldo`: `algun(!estado.returns, …)`.

Los demás `!` de ambos sistemas van delante de la llamada o de un paréntesis (`!algun(…)`, `!(…) || (…)`), que es la forma correcta. Los seis ítems de la lista anterior quedan como están.

VEREDICTO: CAMBIOS
