**Revisión de `import-emisores-datos`, ronda 2: el código de las dos correcciones está bien, pero falta registrar su verificación.**

**Estado de los ítems de la ronda anterior:**
- **Ítem 1 (cero inicial, octal): corregido.** `generador/Importador/Emisor/Datos/Esquema.php:26` usa exactamente el grupo `num` pedido, `(?:0|[1-9]\d*)(?:\.\d+)?`.
  - `010` se parte en `0` y `10`, y `08` en `0` y `8`. El compilador los rechaza como tokens sobrantes (`CompiladorDeRegla.php:42-43`).
  - `0.5` se sigue leyendo como un solo número.
  - En `ModeloEloquentEmitterTest.php` están los tres casos pedidos: `'a * 010'` y `'a * 08'` en el dataset de rechazo, y `['a * 0.5', …]` en el canónico.
- **Ítem 2 (menos unarios seguidos): corregido.** `CompiladorDeRegla.php:101-106` aplica la corrección pedida.
  - Revisé a mano el resultado: `--a` da `-(-(float) …)`, `a - --b` da `… - -(-(float) …)` y `---a` da `-(-(-(float) …))`. Los tres son PHP válido.
  - El test nuevo `los menos unarios seguidos emiten PHP que compila` cubre `--a`, `a - --b` y `---a` con `emisoresSintaxisValida`. El caso canónico `--a` coincide con el esperado.
- **Alcance:** los commits `a57778b` y `00f7e6d` tocan solo `Esquema.php`, `CompiladorDeRegla.php` y el test. No hay cambios fuera del plan.
- **Seguridad:** no aparecen vectores nuevos. La salida sigue armándose token a token, sin copiar texto del IR.

**Lo que falta:**

1. **`.superpowers/minimax/import-emisores-datos/verificacion.txt:8274`: no hay ninguna corrida posterior a los commits `a57778b` y `00f7e6d`.**
   - El archivo termina en el mismo bloque `tarea=final` (`universal-pattern-detector`) que ya revisé en la ronda 1. La última corrida de Pest, PHPStan y Pint (líneas 7026-7938) es anterior a las correcciones.
   - La revisión anterior lo exigía explícitamente: cada corrección con su verificación registrada con `verificar.sh`.
   - Hoy nada demuestra que el test nuevo pase, ni que el dataset ampliado y el resto de `tests/Generador/Importador` sigan en verde.
   - **Corrección:** correr en serie, con `bash $S/verificar.sh import-emisores-datos final '<comando>'`:
     - `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador`
     - `./vendor/bin/phpstan analyse --memory-limit=2G`
     - `./vendor/bin/phpstan analyse -c tests/Generador/fixtures/emisores/phpstan.neon --memory-limit=2G` (los golden de modelos no cambian, pero el plan la exige)
     - `./vendor/bin/pint --test generador/Importador tests/Generador/Importador`
   - Las cuatro tienen que terminar con `exit=0` en `verificacion.txt`.

VEREDICTO: CAMBIOS
