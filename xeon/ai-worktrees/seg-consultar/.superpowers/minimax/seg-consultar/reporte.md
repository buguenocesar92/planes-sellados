# Reporte seg-consultar — detenido en la Tarea 1, paso 1

Rojo registrado con `verificar.sh seg-consultar 1 --rojo` sobre `tests/Feature/Publico/ConsultaConCredencialSucioTest.php` (sin commitear, tal como pide el plan).

Resultado: 2 fallan, 42 pasan.
- **Ningún valor del dataset reproduce «Escribe solo uno»**: los 10 valores del RUT (ausente, `''`, espacios, NBSP, U+200C, U+200D, U+2060, U+00AD, `U+200B U+2060`, `\t U+2060 espacio`) y los 10 del código, tanto en `/consultar` como en `/consultar/dato`, dan 200 sin errores. Los casos «ambos con contenido» y «ambos invisibles» ya se comportan como se espera.
- Fallan solo los 2 de «el código no se borra tras un error»: el `#codigo` no lleva `value="{{ old('codigo') }}"` (formulario.blade.php:47). Ese defecto sí está reproducido.

Según el plan («si ninguno lo reproduce, no inventes un arreglo»), NO implementé `normalizarCredencial` ni toqué la vista, el controlador ni el Request, y no hice commits. La causa de la captura del 30-nov (carácter invisible en el RUT) queda sin evidencia; la hipótesis de TrimStrings no se sostiene con estos caracteres (el framework instalado ya los trata como vacíos o `prohibits` no los cuenta). Falta identificar qué llegó realmente en el RUT (no es ninguno de estos 10 valores); revisar el log o reproducir con otro carácter (p. ej. U+FEFF, U+200E, U+180E, U+3164, caracteres de control).
Decisión pendiente del arquitecto: aprobar solo la mitad de la vista (`value="{{ old('codigo') }}"`, con los 2 tests ya en rojo) y reabrir la causa del RUT.
