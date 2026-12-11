# hefesto-scaffold · traductor-estado (E1, carril 4b) — aprobado 30-nov-2026

Rama `feature/traductor-e1` (local, sin push). Commits `df65b4b5`, `a6c53119`, `97a2e35b`, `8dfb6353`, `40e36183`.
Constructor: Opus headless. Revisó Fable 5.2 en la ronda 1, sin ítems. Una sola casa revisó; plan y ampliación
sellados sin crítica externa (DeepSeek sin saldo).

## Qué quedó
- Forma observada: `informe["vistos"]`, los tipos vistos por campo (incluye `null` y `ausente`).
- `generador/Traductor/Estado/FormaDeEstado`: del módulo, los mapas y la forma observada al «esquema de estado».
- `generador/Traductor/Estado/Runtime/`: `Cargador` (JSON → tablas, en transacción, nunca descarta un dato en
  silencio), `Proyector` (tablas → JSON con nombres y tipos del original), `Canon` (comparación), `ErrorDeEstado`.
- `generador/Traductor/Emisor/EstadoEmitter`: copia el runtime al módulo y emite `EsquemaDeEstado.php`. No está
  en `Compilador::EMISORES`.
- `docs/traductor/estado.md`.

## Cifras sobre el POS (medidas por el constructor, sqlite en memoria)
- 63 estados distintos en los 190 dorados: los 63 hacen la ida y vuelta con canon idéntico. Ningún campo sin
  nombre original.

## Evidencia
Pest `tests/Generador/Traductor` y suite `Generador` con salida 0; PHPStan y Pint limpios; `pytest` completo 1351
pasan; escáneres 0 altos y 0 medios. Registro con 41 marcas cerradas, sin retiradas.

## Error mío corregido aquí
- El plan del carril 3b (aprobado) dejó dos tests que mencionan `hefesto_data.importer` fuera de
  `data-py/tests/importer`, lo que hace fallar `ImportadorNoViajaAProyectosTest`. El 3b no corría la suite
  `Generador`, así que se aprobó con ese test en rojo. Corregido en `40e36183`.

## Pérdidas declaradas y pendiente
- El orden de las colecciones no se conserva: se ordena por clave. No se midió cuántos estados dependen del orden.
- Instantes con milisegundos se rechazan (`dateTime` no los guarda).
- Solo probado sobre sqlite en memoria; en MariaDB y PostgreSQL los decimales vuelven como texto y ningún test lo cubre.
- `Proyector` devuelve el valor del IR si un enumerado no está en el mapa; el carril 4c debería tratarlo como error.
- El emisor no está integrado en el manifiesto ni en `module verify` (carril 6).
- Defecto ajeno: el modelo Eloquent emitido por el importador no declara `$keyType` para claves de texto. Por eso
  el estado usa el constructor de consultas. Falta avisar a la sesión de #141.
- El revisor no tuvo shell: comparó los tests leyéndolos y recorrió el registro por tramos.
- Sigue sin identificar el test «risky» de la suite `Generador`.
