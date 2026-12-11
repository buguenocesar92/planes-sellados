# Reporte — el lector emite el programa de cada operación y consulta (3c-2)

## Qué quedó
Tareas 1 a 7 construidas, cada una con su commit local (sin push). `lector/programas.py` (nuevo) transcribe cada
operación y consulta a un `programa`; `Extraccion.ids_de_sitio` y `datos_de()["estado_de_consultas"]` alimentan ids de
precondición y la posición del estado; `ensamblar.py` pone `programa` al final, añade `informe["programas"]` y la sexta
clase `programas` de `unidades`; `observar/nucleo.py` copia `programas`.

## Commits
- `9a65637` expresiones en modo programa (T1)
- `feat(traductor): el lector emite el programa…` (T2), `2df5a30` informe/observar (T3), `6a2f867` reales (T4),
  `65f8e68` medición PHP (T5), `921616c` docs (T6), `ccd0182` fix bandit (cierre).

## Resultados frente a lo esperado
- POS: 19 de 19 operaciones y 7 de 7 consultas con programa (esperado ≥ 17 + 7; el plan simulaba 19 + 7).
  `porcentaje_sin_ia` 86.9 (175 unidades: 141 por regla, 11 de oráculo, 23 para IA). Meta ≥ 84.6 cumplida.
- Medición PHP (`ProgramasLectorPosTest`): **190 de 190 en `coincide`** (170 de operación, 20 de consulta); ninguna otra
  clase. `sale` 37/37 y `return` 22/22 también coinciden. Los 26 programas compilan.
- Reservas: 0 de 14 operaciones con programa (`programa_no_traducible` ×16: flecha con cuerpo de sentencias,
  línea 17, más `clock`/`money`; `programa_sentencia` ×2), 4 de 8 consultas. `porcentaje_sin_ia` 72.6 (sin meta).
- Caja 48 unidades / 97.9; turnos 18 / 77.8 (sus tres operaciones por `unshift`).

## Verificación
pytest tests/traductor: 601 passed, 25 skipped, **1 failed** (ver bloqueo). ruff check/format, mypy, bandit, Pint:
verdes. red-team-fuzzer 0 ALTO / 0 MEDIO. universal-pattern-detector exit 0 (solo BAJO de complejidad; el plan decidió
que no amerita patrón). Sin atribución, dentro de alcance, `git status` de data-py/docs/generador/tests/schemas/
traducciones vacío; los orígenes no los toqué (el POS trae cambios ajenos sin commitear).

## Desviaciones y límites
1. **Defecto del plan (bloqueo.md):** `test_lector_ensamblado.py::test_operaciones_del_ir` fija las claves de
   `receive_order` sin `programa`; la decisión 1 exige `programa` al final. No está en la lista de tests que el plan
   autoriza a cambiar, así que no lo edité: es el único fallo de la suite. Corrección: añadir `"programa"` a esa lista.
2. Tarea 3: el literal de `MOTIVOS` lo partí en líneas de ≤ 100 columnas (el plan permite partir líneas).
3. `docs/traductor/programa.md`: además de la frase de la línea 106, cambié la de la línea 91 («El lector aún no emite
   estos programas»), que quedaba falsa.
4. Corrección posterior a la T2 (commit T4): el valor de retorno de un delegado se traduce con el contexto capturado
   al retornar; al desenrollar el retorno se perdían los locales del delegado.
5. Pruebas reales de Python (POS/reservas) corridas con las variables del plan; sin ellas se omiten.
6. `verificacion.txt` no se editó a mano. El bloque rojo de la T3 se obtuvo revirtiendo temporalmente `ensamblar.py` y
   `nucleo.py` (sin stash) y reaplicando el parche.

## Tabla de medición (POS)
Operaciones (dorados, todas `coincide`): cancel_purchase 2, cash 6, close 7, customer 3, hold 10, open 11, payment 9,
product 7, purchase 12, receive_purchase 6, remove_hold 2, return 22, sale 37, settings 2, stock 7, stocktake 6,
supplier 4, supplier_payment 7, void 10. Consultas: balance 3, expected 9, line_refund 2, net_sale 1, refunded 1,
supplier_balance 3, tenders 1.
