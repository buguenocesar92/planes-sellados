# Plan req-mejoras-raw: salida literal de architect y el único test sin aserciones

Rama `feature/req-mejoras` (HEAD 603d898, después de `req-mejoras`). Worktree `/home/cesar/ai-worktrees/hefesto-req-mejoras`.
Solo local: sin push, sin PR y sin lanzar CI.

## Diagnóstico

1. **`architect` pasa datos por el formateador de Symfony.** `generador/Consola/ComandoArquitecto.php` escribe con
   `writeln()` normal el JSON de `--esquema-preguntas` (línea 67), el de `--generar --json` (163) y el de `--json`
   (175), y en modo legible las líneas de recomendación (104), motivos (108), alertas (113), pendientes (118),
   Cloudflare (123), `Manifest:` (125) y «Manifiesto escrito en …» (127). El formateador interpreta y borra las
   etiquetas: reproducido con `./scaffold architect --nombre '<comment>demo</comment> & co' --tipo landing --json`,
   el JSON dice `"nombre": "demo & co"` (un agente recibe un dato alterado), y en modo legible
   `Manifest: {…"nombre":"demo & co"…}`. Los motivos, alertas y pendientes salen de textos fijos de
   `generador/Arquitectura/MotorDeRecomendacion.php` (líneas 230-287): por la CLI no se les puede meter una etiqueta,
   así que el test los vigila comparando cada línea legible con su texto del JSON (guarda de regresión, ya en verde).
   La línea 103 (`<info>Hefesto Architect …</info>`) es formato propio y se queda como está.
2. **Test «risky».** El único de `tests/Generador` (5586 aserciones, 1 risky) es
   `tests/Generador/CiDelNucleoTest.php:83` («cada excepción del conmutador nombra un job que existe»): recorre
   `JOBS_SOLO_EN_GITHUB`, que desde el 22-nov es `[]` (línea 33: todo el CI va al Xeon), así que no ejecuta ninguna
   aserción. Detectado con JUnit (`assertions="0"`); `sin-risky.sh` lo reproduce con salida 1.
3. **README y `.env` en worktrees (decisión del arquitecto: sin código).** `README.md:134-137` ya documenta que en un
   worktree o checkout nuevo sin archivo de entorno los tests emiten el warning de `file_get_contents(...)` y que se
   corrige con `cp .env.example .env && php artisan key:generate`. No hace falta otra línea: no se toca el README.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es pasar una bandera de salida en diez llamadas y agregar una
  aserción a un test; no hay variación de comportamiento que encapsular.

## Archivos de apoyo del plan (commiteados antes de sellar; no se editan)

- `.superpowers/minimax/req-mejoras-raw/tests/ArquitectoSalidaLiteralTest.php`: test de aceptación de la Tarea 1.
- `.superpowers/minimax/req-mejoras-raw/sin-risky.sh`: corre Pest con JUnit y sale 1 si algún test no omitido
  termina con `assertions="0"`.

## Tarea 1: architect escribe en crudo todo lo que no es formato propio

Archivos:
- `tests/Generador/Nucleo/ArquitectoSalidaLiteralTest.php`: **copia byte a byte** de
  `.superpowers/minimax/req-mejoras-raw/tests/ArquitectoSalidaLiteralTest.php` (primero, en rojo).
- `generador/Consola/ComandoArquitecto.php`.

Contrato: agregar `OutputInterface::OUTPUT_RAW` como segundo argumento de `writeln()` en las líneas 67, 104, 108,
113, 118, 123, 125, 127, 163 y 175 (las que imprimen JSON o texto con datos). La línea 103 (`<info>…</info>`) y el
bloque `catch` (que ya usa `OutputFormatter::escape`) no cambian. Ningún otro cambio de comportamiento.

Verificación:
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-mejoras-raw 1 --rojo './vendor/bin/pest tests/Generador/Nucleo/ArquitectoSalidaLiteralTest.php --filter="conserva tal cual|Manifest con las etiquetas"'` (antes del código: los 2 casos fallan).
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-mejoras-raw 1 './vendor/bin/pest tests/Generador/Nucleo/ArquitectoSalidaLiteralTest.php tests/Generador/Nucleo/ArquitectoTest.php tests/Generador/Nucleo/MensajesDeConsolaLegiblesTest.php'` → 0 fallos.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-mejoras-raw 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress -c .superpowers/minimax/req-mejoras/phpstan-carril.neon generador/Consola'` → `[OK] No errors`.

Criterios: el nombre `<comment>demo</comment> & co` sale idéntico en `--json` y en el `Manifest:` legible; el
encabezado `Hefesto Architect` sigue saliendo; los 4 casos del test nuevo y los existentes pasan.

## Tarea 2: el test del conmutador siempre aserta algo

Archivo: `tests/Generador/CiDelNucleoTest.php`.

Contrato: como primera línea del cuerpo del test de la línea 83, antes del `foreach`, agregar exactamente:

```php
    // Con la lista vacía (todo el CI en el Xeon desde el 22-nov) el foreach no aserta nada: el test quedaba «risky».
    expect(JOBS_SOLO_EN_GITHUB)->toBeArray();
```

No se toca nada más del archivo.

Verificación:
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-mejoras-raw 2 --rojo 'bash .superpowers/minimax/req-mejoras-raw/sin-risky.sh tests/Generador/CiDelNucleoTest.php'` (antes del cambio: sale 1).
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-mejoras-raw 2 'bash .superpowers/minimax/req-mejoras-raw/sin-risky.sh tests/Generador/CiDelNucleoTest.php'` → `0 sin aserciones`, salida 0.

## Verificación final

- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-mejoras-raw final 'bash .superpowers/minimax/req-mejoras-raw/sin-risky.sh tests/Generador --exclude-group=lento'` → salida 0 (ningún test sin aserciones en toda la suite).
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-mejoras-raw final './vendor/bin/pest tests/Generador --exclude-group=lento'` → sin fallos.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-mejoras-raw final './vendor/bin/pint --test generador/Consola tests/Generador/Nucleo/ArquitectoSalidaLiteralTest.php tests/Generador/CiDelNucleoTest.php'` → `"result":"passed"`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-mejoras-raw final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'` → salida 0.

Un commit local por tarea con `git commit --only -- <rutas>` (para el test nuevo, `git add -- <ruta>` antes, como en
req-mejoras), mensajes en español con Conventional Commits y sin atribución a la IA.

## Fuera de alcance

- Los warnings de Pest por falta de archivo de entorno en el worktree (decisión: sin código; ya documentado en el README).
- Otros comandos del scaffold que escriban datos sin `OUTPUT_RAW`.
- Push, PR y CI.

PLAN_LISTO
