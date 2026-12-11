# Plan obsidian-fix-restos — restos del escritor de bóveda: notas enlazadas, lecturas con chequeo y nombres no UTF-8

Repo: hefesto-scaffold (Hefesto, cuenta personal). Worktree `/home/cesar/ai-worktrees/hefesto-obsidian-fix-restos`,
rama `feature/obsidian-fix-restos` (sale de `feature/obsidian-sync`).
Objetivo: cerrar tres restos del carril `obsidian-fix-esc`: (a) una nota individual (ficha o MOC) que es enlace
simbólico es conflicto y nunca se lee, escribe ni borra; (b) la auditoría y el validador de enlaces no auditan como
vacío un archivo ilegible: fallan nombrándolo; (c) un nombre de archivo no UTF-8 en la bóveda no rompe el `--json`.

Crítica de DeepSeek: `ARQ_CRITICA_PLAN=0` — DeepSeek sin saldo (aviso del orquestador del carril, 2026-11-28).

## Test de aceptación (copia literal exigida)

El arquitecto escribió y commiteó `tests/Generador/ObsidianSyncRestosTest.php` (12 tests, prefijos `T1`..`T3` =
Tarea N). Es copia literal de `.superpowers/minimax/obsidian-fix-restos/ObsidianSyncRestosTest.php.txt`.
**El constructor NO lo modifica**:
`cmp tests/Generador/ObsidianSyncRestosTest.php .superpowers/minimax/obsidian-fix-restos/ObsidianSyncRestosTest.php.txt`
debe salir 0.

El arquitecto también cambió UNA línea de `tests/Generador/ObsidianSyncEscritorTest.php` (test «T5 cualquier error
inesperado sale como {"ok":false} en --json»): antes provocaba el error con un nombre no UTF-8, que tras la Tarea 3
deja de ser un error; ahora lo provoca con una configuración que no es JSON (`file_put_contents($eco['config'], '{no es json');`).
Ese archivo tampoco lo toca el constructor.

Rojo verificado por el arquitecto contra la base (`11346e7`): 11 de 12 fallan por la razón esperada
(exit 0 en vez de 1 con un archivo ilegible; `null` en vez de excepción; `conflictos` vacío porque el enlace se lee
y se reemplaza; `rutaVisible` no existe; `JsonException` por nombre no UTF-8). El test
«T1 un archivo ilegible que se va a reemplazar o mover no se lee en la auditoría planificada» pasa hoy y es guarda de
regresión: `planificados` NO debe leer del disco lo que está en `$contenidos` ni lo que está en `$excluir`.
`ObsidianSyncEscritorTest.php` sigue en verde (17 pasan; los `!` son avisos que ya existían en la base).

## Diagnóstico

Verificado en el código de la base:

- `generador/Obsidian/EscritorDeBoveda.php:349-353` — `indice()` admite solo `is_file($archivo)`: un enlace a archivo
  entra (is_file sigue el enlace) y un enlace roto no entra.
  - Enlace a archivo: `planificar` (`:48-49`) llama a `fusionar` (`:193`), que lee el destino con `leer()` (`:224`,
    `file_get_contents` sigue el enlace), y `aplicar` → `escribirAtomico` (`:386` `rename`) reemplaza el enlace por un
    archivo normal. Si es el origen de un mover (`:123-127`), `unlink` borra el enlace.
  - Enlace roto donde va una ficha: no está en el índice → `CREAR` (`:43-44`) → `rename` reemplaza el enlace.
  - `dominioDeExistente` (`:100`) y `huerfanas` (`:176`) leen candidatas sin mirar si son enlaces.
- `generador/Obsidian/AuditoriaDeBoveda.php:15` (`hallazgos`) y `:43` (`planificados`): `(string) @file_get_contents(...)`
  → un archivo ilegible se audita como vacío sin aviso.
- `generador/Obsidian/ValidadorDeEnlaces.php:38` (`rotos`): igual, `(string) @file_get_contents(...)`.
- `generador/Obsidian/ValidadorDeEnlaces.php:75` (`archivos`): `isFile()` sigue enlaces, así que la auditoría y el
  validador leen el destino de un enlace (que puede estar fuera de la bóveda). `RecursiveDirectoryIterator` sin
  `FOLLOW_SYMLINKS` ya no baja a directorios enlazados: eso no cambia.
- Nombre no UTF-8: `ValidadorDeEnlaces::archivos` devuelve la ruta cruda; llega cruda a `enlaces_rotos[].archivo`
  (`ValidadorDeEnlaces.php:48`), a `hallazgos_sanitizacion[].archivo` (`AuditoriaDeBoveda.php:19` y `:54`) y a
  `huerfanas` (`EscritorDeBoveda.php:183`). `generador/Consola/ComandoObsidianSync.php:94` serializa con
  `JSON_THROW_ON_ERROR` → `JsonException` → `{"ok":false}`. Además, si el mensaje de una excepción lleva la ruta cruda,
  el `json_encode` del `catch` (`ComandoObsidianSync.php:47`) también revienta (y esa ya no la captura nadie).
- `SincronizadorDeBoveda.php:58-65` ya pasa toda operación `CONFLICTO` a `conflictos` del resultado: basta con que
  `planificar` devuelva `Operacion::CONFLICTO` con la ruta del enlace. No se toca `SincronizadorDeBoveda` ni `Resultado`.

Decisión para los nombres no UTF-8 (lo más simple que no esconde nada): **no se omiten**; se auditan y validan igual
que cualquier otro archivo, y toda ruta que sale hacia afuera (JSON, texto o mensaje de excepción) pasa por
`ValidadorDeEnlaces::rutaVisible()`: si la ruta es UTF-8 válido, queda tal cual; si no, **cada byte `>= 0x80`** se
reemplaza por `\xNN` (barra invertida, `x`, dos dígitos hexadecimales en mayúscula) y los bytes ASCII quedan igual.
Omitirlos dejaría un secreto sin auditar en un archivo con nombre raro. El escape es solo para mostrar: las rutas
internas (lectura, índice, comparación) siguen siendo las crudas.

Decisión para enlaces simbólicos en la auditoría y el validador: un enlace **no se lee** (su contenido no está en la
bóveda); se trata como texto vacío. Su nombre sigue contando como nota existente para resolver `[[enlaces]]`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son tres arreglos de causa (un chequeo `is_link`, un helper de
  lectura con chequeo y una función de escape) sobre tres clases existentes; no hay tres variantes ni un acoplamiento
  probado que pida un patrón.

## Tarea 1 — Lecturas con chequeo en la auditoría y el validador

Archivos: `generador/Obsidian/ValidadorDeEnlaces.php`, `generador/Obsidian/AuditoriaDeBoveda.php`.

Contrato:
- Nuevo `public static function leer(string $boveda, string $relativa): string` en `ValidadorDeEnlaces`:
  `$texto = @file_get_contents($boveda.'/'.$relativa)`; si es `false` →
  `throw new RuntimeException('No se pudo leer '.$relativa.' en la bóveda.')` (en la Tarea 3 el `$relativa` del
  mensaje pasa a `self::rutaVisible($relativa)`). El mensaje lleva la ruta **relativa**, nunca la absoluta.
- `ValidadorDeEnlaces::rotos` (`:38`), `AuditoriaDeBoveda::hallazgos` (`:15`) y `AuditoriaDeBoveda::planificados`
  (`:43`) usan `ValidadorDeEnlaces::leer`. Ningún `(string) @file_get_contents` queda en estos dos archivos.
- `planificados` sigue sin leer del disco lo que está en `$contenidos` o en `$excluir` (el `continue` va **antes** de leer).
- No se capturan las excepciones: `ComandoObsidianSync` ya las convierte en `{"ok":false,"error":…}`.

Test: los tres «T1 …» (se saltan solos si corren como root).

Verificación:
```
bash $S/verificar.sh obsidian-fix-restos 1 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncRestosTest.php --filter="T1 "'
```
Esperado: `Tests: 3 passed`.

## Tarea 2 — Notas individuales que son enlaces simbólicos

Archivos: `generador/Obsidian/EscritorDeBoveda.php`, `generador/Obsidian/ValidadorDeEnlaces.php`.

Contrato en `EscritorDeBoveda`:
- Helper privado `esEnlace(string $relativa): bool` → `is_link($this->boveda.'/'.$relativa)`.
- `indice()` (`:350-353`): una entrada `*.md` entra si `is_file($archivo) || is_link($archivo)` (así también entra un
  enlace roto o un enlace a directorio llamado `x.md`).
- `planificar()` (`:40-63`):
  - si `$nota->rutaRelativa` está entre las candidatas y `esEnlace($nota->rutaRelativa)` →
    `new Operacion(Operacion::CONFLICTO, $nota->rutaRelativa)` (sin leer);
  - si la candidata elegida por `candidataDelMismoDominio` es un enlace → `new Operacion(Operacion::CONFLICTO, $existente)`
    (sin leer, sin mover).
- `dominioDeExistente()` (`:93-106`): la comparación por carpeta queda igual; si no la resolvió la carpeta y la ruta es
  enlace → `return null` **sin leer**.
- `huerfanas()` (`:175-184`): una ruta que es enlace se salta (`continue`) sin leerla: no se lista.
- `aplicar()` (`:109-130`), defensa en profundidad para quien llame la API directo: **antes de escribir nada** (junto a
  `comprobarCarpetas`, después de esa comprobación y antes de crear carpetas o escribir), recorre todas las operaciones
  que se van a ejecutar (CREAR/ACTUALIZAR/MOVER con contenido) y, si `$op->ruta` es enlace, o si es MOVER y `$op->desde`
  es enlace, lanza `RuntimeException` cuyo mensaje nombra esa ruta relativa
  (p. ej. `"La nota 01-Hefesto-Studio/x.md de la bóveda es un enlace simbólico: no se escribe nada."`).
  Ninguna operación de la lista se aplica si alguna falla esa comprobación.

Contrato en `ValidadorDeEnlaces`:
- `leer()`: si `is_link($boveda.'/'.$relativa)` → `return ''` sin leer (su contenido no está en la bóveda).
- `archivos()` no cambia: un enlace a archivo sigue listado (su nombre cuenta para `[[enlaces]]`).

Test: los seis «T2 …».

Verificación:
```
bash $S/verificar.sh obsidian-fix-restos 2 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncRestosTest.php --filter="T2 "'
```
Esperado: `Tests: 6 passed`.

## Tarea 3 — Nombres de archivo que no son UTF-8

Archivos: `generador/Obsidian/ValidadorDeEnlaces.php`, `generador/Obsidian/AuditoriaDeBoveda.php`,
`generador/Obsidian/EscritorDeBoveda.php`.

Contrato:
- Nuevo `public static function rutaVisible(string $ruta): string` en `ValidadorDeEnlaces`:
  ```php
  if (mb_check_encoding($ruta, 'UTF-8')) {
      return $ruta;
  }

  return (string) preg_replace_callback('/[\x80-\xFF]/', static fn (array $m): string => sprintf('\\x%02X', ord($m[0])), $ruta);
  ```
  (patrón **sin** modificador `/u`: trabaja por bytes). Docblock con la regla: UTF-8 válido queda igual; si no, cada
  byte `>= 0x80` sale como `\xNN` en mayúscula.
- Pasan por `rutaVisible` todas las rutas que salen:
  - `ValidadorDeEnlaces::rotos`: `'archivo' => self::rutaVisible($relativa)`;
  - `AuditoriaDeBoveda::hallazgos` y `planificados`: `'archivo' => ValidadorDeEnlaces::rutaVisible($relativa)`
    (en `planificados` el orden final se calcula sobre la ruta ya escapada);
  - `EscritorDeBoveda::huerfanas`: `$huerfanas[] = ValidadorDeEnlaces::rutaVisible($ruta)` (el `sort` queda después);
  - todo mensaje de `RuntimeException` que nombre una ruta en `ValidadorDeEnlaces::leer` y en `EscritorDeBoveda`
    (`leer`, `aplicar`, `escribirAtomico`, la comprobación de enlaces de la Tarea 2) usa `rutaVisible`.
- La lectura, el índice y la comparación siguen usando la ruta cruda.

Test: los tres «T3 …».

Verificación:
```
bash $S/verificar.sh obsidian-fix-restos 3 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncRestosTest.php --filter="T3 "'
```
Esperado: `Tests: 3 passed`.

## Verificación final

Desde la raíz del worktree, cada una registrada con `bash $S/verificar.sh obsidian-fix-restos final '<cmd>'`:
```
php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncTest.php tests/Generador/ObsidianSyncAjustesTest.php tests/Generador/ObsidianSyncOcultosTest.php tests/Generador/ObsidianSyncEscritorTest.php tests/Generador/ObsidianSyncSeguridadTest.php tests/Generador/ObsidianSyncClasificadorTest.php tests/Generador/ObsidianSyncRestosTest.php tests/Generador/Nucleo/ProvisionTest.php
./vendor/bin/phpstan analyse --memory-limit=2G
vendor/bin/pint --test generador tests/Generador
cmp tests/Generador/ObsidianSyncRestosTest.php .superpowers/minimax/obsidian-fix-restos/ObsidianSyncRestosTest.php.txt
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```
Todas con salida 0. Commit local por tarea con `git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas>`
(mensaje en español, sin atribución a IA). `git diff --stat feature/obsidian-sync...HEAD` solo debe mostrar
`generador/Obsidian/EscritorDeBoveda.php`, `generador/Obsidian/AuditoriaDeBoveda.php`,
`generador/Obsidian/ValidadorDeEnlaces.php` (más los tests y `.superpowers/` que ya commiteó el arquitecto).

## Fuera de alcance

- `Inventario`, `FuenteGithubGh`, `SincronizadorDeBoveda`, `Resultado`, `SincronizacionAutomatica`,
  `ComandoObsidianSync`, `Sanitizador`, `Clasificador`: otro carril toca varios en paralelo. NO tocarlos.
- Contenido de nota con UTF-8 inválido (el `preg_match_all` con `/u` de `rotos` y los patrones del `Sanitizador`): queda
  para otro carril.
- Enlaces simbólicos a directorios dentro de carpetas no administradas (el iterador ya no los sigue).
- Concurrencia / `flock`, TOCTOU entre planificar y aplicar.
- Los tests: `tests/Generador/ObsidianSyncRestosTest.php` y `tests/Generador/ObsidianSyncEscritorTest.php` no se modifican.
- La skill `minimax-con-arquitecto-claude` y cualquier archivo bajo `~/.claude`.
- Push, PR, CI.

PLAN_LISTO
