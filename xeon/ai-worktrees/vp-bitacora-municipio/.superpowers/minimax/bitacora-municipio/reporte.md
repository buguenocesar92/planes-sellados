# Reporte del constructor — bitacora-municipio

## Commits (locales, sin push)
- b43c2e55 — T1: regla de lectura de `historial` solo para devs.
- 4166f6fd — T2: `src/lib/resumenBitacora.js`.
- 1c31033f — T3: /historial sin lecturas directas.

## Verificación (bloques en verificacion.txt)
- Rojos: T1 con 2 fallan y 2 pasan; T2 «Cannot find module»; T3 con 5 de 5 fallando.
- Verdes: T1 73/73 (reglas); T2 7/7; T3 145/145.
- Final: unitarios 6135 pasan y 6 omitidos (550 archivos y 1 omitido); copiarCompartido, build, reglas 107/107,
  red-team-fuzzer (0 ALTO, 0 MEDIO) y universal-pattern-detector, todos con exit 0. En el detector, la parte
  visible de la salida solo muestra hallazgos BAJO; no se comparó contra una línea base.
- Las suites de reglas corrieron con el reloj real (no había libfaketime), fuera de la ventana 03:00-04:00 UTC.

## Desvío respecto del plan
- `tests/unit/historialTipos.test.js`: `it("la pantalla no se cae al renderizar un tipo desconocido")` también
  usaba `renderHistorial` y el plan no lo nombraba. Sin la lista antigua no podía pasar. Se le aplicó el mismo
  patrón que a su test vecino (`renderTarjeta`); las expectativas no cambian. Ahora prueba la tarjeta y
  `configTipo`, ya no la pantalla entera.

## No hecho o pendiente
- No se verificó la pantalla en un navegador (el plan no lo pide). Tampoco se corrió el E2E (fuera de alcance).
- No se corrieron `test:funciones` ni PHPStan (no se tocaron funciones; el repo no es PHP).
- El comentario de cabecera de `TarjetaRegistroBitacora.jsx` aún menciona «la lista de los últimos 500»
  (el archivo no está en el plan). Las notas 6, 13 y 15 de la cabecera de `Historial.jsx` tampoco se tocaron y
  conservan referencias a la pantalla anterior.
- Con la bandera encendida, cada apertura de /historial hace hasta 5 llamadas a `bitacoraConsultar` para el
  resumen, además de la búsqueda. Es lo que pide el plan; falta medir su costo y latencia.
