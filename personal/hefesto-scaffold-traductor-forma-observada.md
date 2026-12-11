# hefesto-scaffold · traductor-forma-observada (E1, carril 3b) — aprobado 30-nov-2026

Rama `feature/traductor-e1` (local, sin push). Commits `aae375d8`, `a9ed7f99`, `f05dc3a5`, `070d989a`.
Constructor: Opus headless. Revisó Fable 5.2 en la ronda 1, sin ítems. Una sola casa revisó; plan sellado sin
crítica externa (DeepSeek sin saldo).

## Qué quedó
- `hefesto-data traducir-observar --lectura … --dorados … --salida …`: cruza la salida del lector con los dorados
  del oráculo y emite `sistema.ir.json` y `modulo.ir.json` refinados más `informe-observar.json`. Sin IA.
- Refina tipos de campo, anulabilidad, campos que solo aparecen tras una acción, valores de enumerado, tipos de
  entrada (solo con casos aceptados), entrada y salida de consultas, y la transición no literal.
- `informe["campos"]`: mapa campo del IR → nombre original (`request_id` → `requestId`), que necesita el
  proyector del carril 4b.
- Lectura segura: archivos regulares sin enlaces, tope de 64 MiB y 20000 líneas, solo dorados sintéticos.

## Cifras sobre el POS (190 dorados; medidas por el constructor)
- Huecos con destino «oráculo»: 38 → 2. 36 resueltos, 35 cambios, ningún campo nuevo, ninguna contradicción.
- Quedan: la entrada `customer` de `hold` (nunca aparece con valor en los casos aceptados) y la transición de
  `receive_purchase`.

## Evidencia
Fixture sintética «tienda» (17 huecos, 9 dorados): 42 tests; 5 más sobre el POS real. Suite completa de Python
1348 pasan; ruff, mypy, bandit y los dos escáneres limpios. Registro con 30 marcas cerradas, sin retiradas.

## Hallazgo para el lector (carril 3c)
- `receive_purchase` tiene `entidad: Movements` en el IR, pero el estado que cambia vive en `Purchases`. Por eso
  la transición no se pudo observar. La entidad de una operación debería ser la del registro cuyo estado cambia.

## Sin verificar / pendiente
- El revisor no ejecutó nada; las cifras son las del registro.
- Decide solo con lo que los dorados ejercitaron: un campo visto siempre entero puede ser decimal en un caso no
  grabado.
- Un informe de entrada mal formado da error interno en vez de `observar_entrada_invalida`.
- `escribir` sigue un enlace simbólico preexistente dentro del directorio de salida.
- Una clave hostil de un dorado se convierte en campo con nombre saneado y su texto original queda en el informe:
  el carril de cuerpos con IA debe tratarlo como dato.
- La expresión regular de instante acepta un salto de línea final.
- `nucleo.py` quedó grande (510 líneas en una clase).
- Reservas no tiene dorados: no se observó.
