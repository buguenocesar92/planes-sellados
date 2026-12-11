# Reporte — md-preset

Rama `feature/md-preset`, base `08c48fe`. Cinco commits locales, sin push.

| Commit | Tarea | Qué |
|---|---|---|
| `a57baa5` | 1 | El árbol base deja de llevar el motor; `rust-wasm` y `polars` llevan sus manifiestos compilados (1.1.0) |
| `22e138a` | 2 | `tools/sincronizar-lock-composer.php` y `Resumen` sólo cuenta secciones de dependencias |
| `3fd81d6` | 3 | Preset opcional `motor-declarativo` |
| `1cce827` | 4 | README y comentarios de los dos workflows |
| `554136c` | — | `presets/esquema.json` regenerado (**fuera de la lista de archivos del plan**, ver abajo) |

## Verificación (códigos reales en `verificacion.txt`)

- Tareas 1 a 4: rojo confirmado antes de implementar y verde después, en cada una.
- Tarea 3, punta a punta: el caso «con el motor» **corrió de verdad** (no se saltó): generó el proyecto con
  composer, node y npm reales, `composer validate` con el lock real, `npm ci --prefix schemas` y los tres
  manifiestos en `igual`.
- Final `vendor/bin/pest tests/Generador`: exit 0 (6586 aserciones, ningún caso saltado).
- Final PHPStan completo: exit 0, «No errors».
- Final `universal-pattern-detector --with-semgrep .`: exit 0 (1 MEDIO de semgrep sobre el mismo `proc_open`,
  2 BAJO de método extenso).
- Final `red-team-fuzzer .`: **exit 1**. Ver `bloqueo.md`: es la única verificación sin cumplir.

En `verificacion.txt` quedan además dos entradas rojas intermedias, ya superadas por una corrida verde posterior del
mismo comando: PHPStan de la Tarea 2 (tipo del descriptor `['redirect', 1]` de `proc_open`; se cambió a un
`tmpfile()` compartido por stdout y stderr) y la primera corrida de `pest tests/Generador` (el `esquema.json`).

## Desviaciones del plan

1. **`presets/esquema.json`** no está entre los archivos de ninguna tarea, pero es derivado del registro de presets
   y `EsquemaTest` lo exige al día: sin regenerarlo la verificación final de Pest no puede pasar. Se regeneró con
   `php bin/scaffold esquema --escribir` (una línea: suma `motor-declarativo` al enum) en un commit aparte.
2. `MotorDeclarativoPuntaAPuntaTest.php`: en la Tarea 1 Pint quitó el `use ExecutableFinder` (aún sin uso); se
   repuso en la Tarea 3, donde el caso nuevo lo usa. El archivo final coincide con el del plan.
3. Docblocks de `presets/rust-wasm/Preset.php` y `presets/polars/Preset.php`: se les sumó una frase que explica la
   copia nueva de `schemas/modulos`. El plan no la pedía.

## Dudas para el arquitecto

- **Secretos locales dentro de los árboles que copia el preset.** El hook de seguridad avisó que las exclusiones de
  `packages/hefesto-php` no cubren `auth.json` ni `.env*`, y que `.dockerignore` del proyecto, con
  `!packages/hefesto-php`, los dejaría entrar al contexto del build (sus reglas `auth.json` y `.env` sólo valen en
  la raíz). Hoy no existe ninguno de esos archivos en `packages/`, `schemas/` ni `tools/motor-declarativo/`
  (comprobado), así que no hay fuga actual; pero nada lo impide si alguien deja uno. No se tocó porque el plan fija
  las doce operaciones exactas. Recomendación: sumar esas exclusiones a los `CopiarArbol` del preset y a las líneas
  que se insertan en `.dockerignore`.
- `universal-pattern-detector` sólo analizó 6 archivos (no mira `tests/`): su exit 0 no dice nada de los tests.

## Entorno

- El worktree no tiene `.env` y crear uno desde `.env.example` fue denegado por permisos: todos los casos muestran el
  aviso `file_get_contents(.../.env)` como «warning». No son fallos ni vienen del cambio.
- `CiDelNucleoTest` trae un caso «risky» (sin aserciones: «cada excepción del conmutador nombra un job que existe»).
  Es anterior a esta rama; los cambios en los workflows son sólo comentarios.
- `composer install` creó `vendor/` (ignorado por git); `composer.lock` no cambió.

## Re-plan v2 (27-nov) — `proc_open` fuera de la herramienta

Las tareas 1, 3 y 4 ya estaban construidas y no cambian. Sólo se rehízo lo que el re-plan v2 mueve en la Tarea 2:

| Commit | Qué |
|---|---|
| `1f30bfa` | `tools/sincronizar-lock-composer.php` carga `dirname(__DIR__).'/vendor/autoload.php'` y lanza Composer con `Symfony\Component\Process\Process` (comando en arreglo, `cwd` = proyecto, entrada nula, sin límite de tiempo como antes, mismas banderas). El caso «no arma la orden como cadena de shell» pasa a ser el del plan. |
| `0473ce2` | El encabezado deja de nombrar el binario del generador: `ExclusionesTest` prohíbe que un archivo de `tools/` que viaja lo nombre. |

Verificación (códigos reales en `verificacion.txt`, corridas en serie):

- Tarea 2 rojo: exit 0 del verificador (falla sólo el caso nuevo: la fuente aún tenía `proc_open(`).
- Tarea 2 verde (Pest, 104 aserciones) y PHPStan completo: exit 0.
- Final `vendor/bin/pest tests/Generador`: **primera corrida exit 1** (`ExclusionesTest`: mi encabezado nombraba el
  binario del generador), corregido en `0473ce2`; **segunda corrida exit 0** (6587 aserciones, 0 fallos, 1 «risky»
  anterior a la rama en `CiDelNucleoTest`).
- Final PHPStan completo: exit 0, «No errors».
- Final `red-team-fuzzer .`: **exit 0**, 0 ALTO, 0 MEDIO (26 archivos). El bloqueo anterior queda resuelto.
- Final `universal-pattern-detector --with-semgrep .`: exit 0, 0 ALTO, 0 MEDIO, 2 BAJO (método extenso en
  `Exclusiones::delArbolBase` y en `operaciones()` del preset). Sólo analizó 6 archivos: no mira `tests/`.

Notas:

- Pint cambió en el test `"vendor/autoload.php"` por comillas simples; es la única diferencia con el texto del plan.
- «Mismo timeout» del re-plan: la versión anterior no tenía límite, así que `Process` va con timeout `null`.
- Si falta `vendor/autoload.php` la herramienta sale con 1 y el comando para repetir a mano (rama sin test: el plan
  no pide uno).
- En esta pasada no se re-corrió por separado el punta a punta «con el motor» de la Tarea 3; va dentro de la suite
  final, que no reportó ningún caso saltado por red.
- Sigue abierta la duda de arriba sobre `auth.json`/`.env*` dentro de `packages/hefesto-php`.
