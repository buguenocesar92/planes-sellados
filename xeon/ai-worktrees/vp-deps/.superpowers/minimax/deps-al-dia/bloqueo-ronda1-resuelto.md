# Bloqueo — Tarea 2 (jsdom 31.0.1)

El plan afirma que jsdom 31 rompe UN solo test (movimientoReducido). En realidad rompe otro:

- `app/tests/unit/formularioInscripcionCorreccion.test.js:316`, test «con «No, mi correo está bien escrito» el siguiente envío pasa tal cual».
  `expect(document.activeElement).toBe(nuevo())` falla: tras pulsar el botón, el foco queda en
  `#correoNuevo-sugerencia` (tabindex=-1) en vez de en `nuevo()` (el input).
- Determinista: falla 2/2 aislado (23 tests, 22 pasan), carga ~15. No es flake ni carga.
- Causa confirmada: con `npm install --no-save jsdom@30.1.3` el archivo pasa 23/23; con jsdom 31.0.1 falla. Restaurado jsdom 31 después (package.json/lockfile intactos, árbol limpio).
- Resultado de `npm run test:unit` de la Tarea 2: 1 failed | 6210 passed | 6 skipped (el único rojo es éste; movimientoReducido ya pasa). Por eso `&&` cortó antes de build/reglas/funciones; `verificacion.txt` marca `fin tarea=2 exit=1`.

Opciones para el arquitecto (no improviso: tocar este test o el componente está fuera del plan):
1. Aceptar jsdom 31 y autorizar un ajuste del componente/test de foco de corrección de correo
   (probablemente cambia el comportamiento de focus()/blur sobre elementos al hacer click en jsdom 31).
2. Dejar jsdom en 30.1.3 y cerrar solo firebase 13 + rules-unit-testing 6 (cerrar #92 aparte).

Commits hechos: 33b7813 (Tarea 1, verde), 3407f5e2 (Tarea 2, con jsdom 31; unit en rojo por este test).
Pendiente: build, test:reglas, test:funciones de la Tarea 2 y la verificación final.
