# hefesto-scaffold · traductor-lector-patron (E1, carril 3) — aprobado 30-nov-2026

Rama `feature/traductor-e1` (local, sin push). Commits `c0f61db0..bcee71fd` sobre la base `8d72e94c`. Constructor:
Opus headless (Sonnet se quedó sin cuota en la tarea 1). Ronda 1 revisada por Fable 5.2 (CAMBIOS, 6 ítems); ronda 2
aprobada por Sonnet. Codex y Copilot sin cuota, Gemini sin autenticación: una sola casa revisó. Plan y ampliación
sellados sin crítica externa (DeepSeek sin saldo).

## Qué quedó
- Lector determinista `hefesto-data traducir-leer`: lee TypeScript con tree-sitter (0.26, gramática 0.23.2) sin
  ejecutarlo, sin red y con rutas confinadas y topes; emite `sistema-ir-v1` e `informe-traduccion-v1`.
- Detección del patrón de despacho por estructura; operaciones, entradas, precondiciones, forma de datos, efectos,
  transiciones y consultas.
- Lenguaje `expr-ir-v1` (`docs/traductor/expresiones.md`); toda expresión emitida pasa por `validar`.
- `nombre_original` opcional también en consultas y campos de entrada.

## Cifras (medidas por el constructor con los orígenes reales)
| Sistema | Sin IA | Precondiciones con expresión |
|---|---|---|
| POS | 84,6 % (meta ≥ 80 %) | 80/103 = 77,7 % (meta ≥ 75 %) |
| Reservas | 86,9 % | 37/47 |

POS: 19/19 operaciones, 7/7 consultas, 87/87 sitios del oráculo.

## Evidencia
`pytest` completo 1301 pasan, 15 omitidos; 11 tests con los orígenes reales; Pest Generador, PHPStan, Pint, ruff,
mypy y bandit limpios; escáneres 0 altos y 0 medios (147 bajos de complejidad). Registro: 92 marcas cerradas, sin
retiradas ni `CARGA_MAX`.

## Qué corrigió la revisión
- Dos precondiciones del POS salían con la negación sobre la colección (`algun(!estado.returns, …)`): ahora son hueco.
- Escrituras por alias anidado sin hueco; expresiones sin validar; entradas válidas que acababan en IR inválido;
  capturas de nombre dentro de lambdas; `const` homónimos en bloques hermanos.
- Defecto de mi plan: una aserción del carril del oráculo fijaba el extra `traductor` a una sola dependencia
  (ampliada en `7a588251`).

## Sin verificar / pendiente
- `expr-ir-v1` no recibió aprobación expresa del revisor: ninguna ronda la objetó, pero tampoco la validó como
  lenguaje. Conviene una revisión de otra casa antes del carril 4.
- La regla contra capturas en lambdas es amplia: puede dejar como hueco algún caso traducible.
- Los tests de regresión de los ítems 2 y 6 comprueban que aparece el hueco, no su contenido exacto.
- Homónimos dentro de la misma rama se sacan del análisis; huecos legítimos frecuentes del POS: duplicados con
  `Set`, totales dentro de `map`, objetos con `...spread`.
- El módulo preliminar clasifica todo como `internal` (normalizador de seguridad, carril 4).
- El origen de reservas tiene cambios sin commitear ajenos al carril. Quedó `/tmp/lr` (sonda del constructor).
