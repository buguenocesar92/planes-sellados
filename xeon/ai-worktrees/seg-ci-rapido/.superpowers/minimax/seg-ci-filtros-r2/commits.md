# Registro de la Tarea 1 — Ronda 2

## Rutas tocadas

- `.github/workflows/ci.yml`
- `tests/Unit/FiltrosPorRutaDelCiTest.php`
- `tools/ci/ci-listo.sh`

## Mensaje de commit

`Ajustar filtros del CI y blindar el veredicto de CI listo`

## Checklist del plan sellado

- [x] El test de aceptación se endureció primero y quedó rojo contra la implementación anterior.
- [x] El comentario `#[` se trata como atributo PHP y no como comentario.
- [x] R2 exige delimitador y usa la regex exacta de ruta armada.
- [x] R3 queda limitado a `tests/**` y archivos Vitest, incluyendo `base_path('')` y `dirname(__DIR__)`.
- [x] El recorrido aplica exclusiones y la tabla cerrada de extensiones del plan.
- [x] El candado de deriva valida exactamente los controles positivos y los 2 negativos, incluido el fixture `.sh`.
- [x] El candado comprueba que `EXENTOS_DE_PEST` no calza con la regex de `cambios-terreno`.
- [x] `PARES_DE_SALTO` se extrae de una sola declaración, se decodifica como JSON y se compara como objeto.
- [x] Comentario de `ci.yml` con la subcadena literal `El push a develop corre el CI completo`.
- [x] Comentario de `ci.yml` con la subcadena literal `Un PR filtrado también deja la constancia`.
- [x] Comentario de `ci.yml` con la subcadena literal `«CI listo» es el check que resume ci.yml`.
- [x] Comentario de `ci.yml` con la subcadena literal `Si falla «¿Qué cambió en este PR?», se relanza la corrida`.
- [x] `ci-listo` cubre outputs ausentes, objetos vacíos, valores inválidos, saltos con `probado=true`, matriz por par, dos pasadas acumulativas, conteos de líneas y sanitización de `result`.
- [x] `cambios-por-ruta.sh` cubre `b2`, rutas no vacías ausentes de la salida y variables `FAKE_FALLA`/`FAKE_CAMBIOS` explícitas.
- [x] ShellCheck, Pest de aceptación, Pint y el comando literal completo de la Tarea 1 pasan con código 0.

