# Reporte — vp-fiscalizacion-muniui

Commits: 8a5dff2 (tarea 1, piel muni-ui) y a2589b9 (tarea 2, arnés de capturas). Sin push.

## Verificación (verificar.sh, todos exit 0)
- T1 rojo: 7 failed | 7 passed (14), igual al plan.
- T1 verde: 10 files, 392 passed. Control «solo clases»: sin salida, exit 0.
- T2: Playwright 9 passed, 8 PNG en ~/Dev/reports/muni/vp-fiscalizacion-muniui/.
- Final: vitest tests/unit 572 passed | 1 skipped (573), 6287 tests; control de rutas exit 0; escáneres exit 0 (solo hallazgos BAJO de métodos largos preexistentes en app/src/lib).

## Capturas revisadas a ojo
- claro-2-qr-valido: franja de 7 colores arriba, escudo, botones teal, tarjeta VÁLIDO verde muni, campos con borde slate-azulado, sin texto cortado.
- oscuro-4-sin-conexion: sigue clara (la app es solo clara); alerta roja muni, caja Pendientes ámbar muni, botones teal, legible.
- Las otras 6 no se miraron individualmente (pasaron la medición de 44 px en Chromium).

## Notas
- La «oscura» es la misma pantalla clara bajo prefers-color-scheme: dark.
- El zoom 0.8 del body deja ~20 % de margen derecho a 390 px (comportamiento previo).
- Quedan en slate algunos neutros fuera de la tabla del plan (neutro, estados role=status/alert grises).
