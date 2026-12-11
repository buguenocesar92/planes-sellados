# Plan obsidian-fix-esc — escritor de bóveda robusto (frontmatter, dominios, symlinks, I/O, --estricto)

Repo: hefesto-scaffold (Hefesto, cuenta personal). Rama `feature/obsidian-fix-esc` (sale de `feature/obsidian-sync`).
Objetivo: que `obsidian:sync` nunca pierda texto humano del frontmatter, nunca mueva una nota entre dominios,
nunca escriba fuera de la bóveda, no se calle errores de I/O y que `--estricto` sea una compuerta real
(conflictos, enlaces rotos y auditoría de secretos/PII sobre lo planificado ANTES de escribir).

## Test de aceptación (copia literal exigida)

El arquitecto escribió y commiteó `tests/Generador/ObsidianSyncEscritorTest.php` (16 tests, prefijos `T1`..`T5` =
Tarea N). Es copia literal de `.superpowers/minimax/obsidian-fix-esc/ObsidianSyncEscritorTest.php.txt`.
**El constructor NO lo modifica**: `cmp tests/Generador/ObsidianSyncEscritorTest.php .superpowers/minimax/obsidian-fix-esc/ObsidianSyncEscritorTest.php.txt`
debe salir 0. El arquitecto también actualizó `tests/Generador/ObsidianSyncTest.php:179` (contrato de claves JSON
con `conflictos`); tampoco se toca.

Rojo verificado por el arquitecto contra el código actual (base): 15 de 16 fallan por la razón esperada
(claves humanas perdidas, frontmatter CRLF duplicado `2 is identical to 1`, `mover => 1` en vez de `conflicto => 1`,
symlink sin excepción, `ErrorException` de `file_get_contents`/`tempnam` sin capturar, exit 0 en vez de 1,
falta clave `conflictos`, `JsonException` sin capturar, huérfanas de otros dominios). El test
«T5 la auditoría es sobre el contenido planificado…» pasa hoy y es guarda de regresión: la auditoría previa NO
debe hacerse sobre el disco actual sino sobre el estado planificado.

## Diagnóstico

Verificado sobre el código de `feature/obsidian-sync` (commit 3671648):

1. **Frontmatter humano** — `generador/Obsidian/EscritorDeBoveda.php:153-168` (`lineasHumanas`): la regex
   `:159` `'/^([A-Za-z0-9_][A-Za-z0-9_.-]*)\s*:/'` no reconoce `descripción:`, `año:`, `"clave": x`, `'clave': x`
   ni comentarios `# ...`; esas líneas heredan `$conservar` de la última clave reconocida, así que tras una clave
   generada (`tipo`, `estado`, `tags`…) se descartan. Cualquier línea no-clave hereda el contexto equivocado.
2. **CRLF** — `EscritorDeBoveda.php:136-141` (`partir`): solo reconoce `"---\n"` y `"\n---\n"`; con `\r\n` el
   frontmatter queda `''`, el viejo frontmatter pasa a `$previo` y `fusionar` (`:112-113`) antepone otro: la nota
   queda con dos frontmatter.
3. **Movimiento entre dominios (H4)** — `EscritorDeBoveda.php:42-49`: si la ruta propia no existe toma
   `$candidatas[0]` en cualquier carpeta administrada; `:115-116` emite `MOVER`, y `aplicar` `:68-71` escribe en el
   destino y borra el origen. Una nota homónima de `02-Muni-Graneros/` (o archivada en `99-Archivo/` con
   `dominio: muni`) se mueve con su bitácora a `01-Hefesto-Studio/`, y al revés.
4. **Symlinks (H5)** — `EscritorDeBoveda.php:58-63`: `is_dir` sigue enlaces; si `01-Hefesto-Studio` es un symlink a
   otro directorio, `escribirAtomico` (`:185-199`) escribe fuera de la bóveda.
5. **I/O sin chequeo** — `EscritorDeBoveda.php:70` `@unlink` del origen de un MOVER sin mirar el retorno (la nota
   queda duplicada en silencio); `:88` `(string) @file_get_contents` en `huerfanas` (una ilegible desaparece del
   informe); `:101` `(string) file_get_contents` en `fusionar` (un archivo ilegible se informa como CONFLICTO, y bajo
   el manejador de Laravel lanza `ErrorException`); `:188` `tempnam` sin `@` cae al directorio temporal del sistema
   con un E_NOTICE si la carpeta no admite escritura; `:189` si `file_put_contents` falla el temporal queda
   tirado; `:193` `chmod` sin chequeo.
6. **Resultado y salida** — `generador/Obsidian/Resultado.php:32-47` no lista las rutas en conflicto.
   `generador/Obsidian/SincronizadorDeBoveda.php:49-52` aplica y recién en `:90` audita
   (`AuditoriaDeBoveda::hallazgos($this->boveda)`, sobre el disco ya escrito): `--apply --estricto` escribe secretos
   antes de fallar. `:87` `huerfanas($todas)` recibe solo las notas del dominio filtrado, así que con `--dominio`
   todas las fichas de los otros dominios salen como huérfanas. `generador/Consola/ComandoObsidianSync.php:44`
   captura solo `ErrorDeUso|RuntimeException` (un `JsonException`, `ErrorException` o `TypeError` rompe el contrato
   `--json`); `:104` `--estricto` solo mira hallazgos. `generador/Obsidian/SincronizacionAutomatica.php:30-31` no
   menciona conflictos.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son arreglos de causa (regex, parseo, chequeos de retorno y orden del pipeline) en clases pequeñas ya existentes; no hay 3 variantes de comportamiento ni acoplamiento probado que justifique un patrón.

## Tarea 1 — Frontmatter: claves unicode/entre comillas, comentarios y CRLF

Archivos: `generador/Obsidian/EscritorDeBoveda.php` (solo `partir`, `lineasHumanas` y lo que necesiten).

Contrato de `lineasHumanas(string $frontmatter, list<string> $clavesGeneradas): string` — por línea (cada una con su
terminador original, `\n` o `\r\n`, intacto byte a byte):
- **Continuación** (`/^(?:[ \t]|- )/`): se conserva si y solo si la última **clave** vista es humana (no está en
  `$clavesGeneradas`). Antes de ver ninguna clave: se conserva.
- **Clave**: reconocida con `/u` por
  `'/^(?:"((?:[^"\\\\]|\\\\.)*)"|\'((?:[^\']|\'\')*)\'|([\p{L}\p{N}_][\p{L}\p{N}_.\-]*))[ \t]*:(?=[ \t]|\r?\n|$)/u'`
  (nombre = el grupo que coincidió, sin comillas). Se conserva si el nombre no está en `$clavesGeneradas`, y fija el
  contexto para las continuaciones siguientes.
- **Cualquier otra línea** (comentario `# ...`, línea vacía, texto suelto, o línea que `preg_match` no pueda evaluar
  por UTF-8 inválido): se conserva **siempre** y **no** cambia el contexto.
- El orden relativo de las líneas conservadas se mantiene; van después de las líneas generadas (como hoy).

Contrato de `partir` — apertura `/\A---\r?\n/`; cierre: primera aparición de `/(\r?\n)---\r?\n/` buscando desde el
salto de línea de la apertura (para admitir frontmatter vacío `---\n---\n`). El frontmatter devuelto incluye el
terminador de su última línea (`$c[1]`) y excluye la línea `---` de cierre; `$previo` empieza justo después del
cierre. Sin cierre: frontmatter `''` y resto = texto completo (como hoy). La lectura de `ultima_sync` (`:110`) debe
seguir funcionando con `\r\n`.

Test (en `tests/Generador/ObsidianSyncEscritorTest.php`, ya escrito): «T1 conserva claves unicode, entre comillas,
comentarios y bloques humanos…» y «T1 reconoce un frontmatter con CRLF…».

Verificación:
```
bash $S/verificar.sh obsidian-fix-esc 1 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncEscritorTest.php --filter="T1 "'
```
Esperado: `Tests: 2 passed`.

Criterios: las líneas humanas quedan byte a byte (incluido `\r\n`), ningún frontmatter duplicado, segunda corrida
`sin_cambios` (idempotente).

## Tarea 2 — Nunca mover entre dominios

Archivos: `generador/Obsidian/EscritorDeBoveda.php` (`planificar`, `fusionar`, helper privado nuevo).

Contrato:
- Helper privado `dominioDeExistente(string $ruta): ?string`: si la carpeta de `$ruta` es la `carpeta()` de algún
  `Dominio`, devuelve ese `->value`; si no (`99-Archivo`, `00-MOCs`, `05-ADRs-y-Patrones`), lee la nota (lectura con
  chequeo, ver Tarea 4) y devuelve el valor de la clave `dominio:` de su frontmatter (sin comillas), o `null` si no
  la tiene.
- `planificar`: si `$nota->rutaRelativa` está entre las candidatas → `fusionar` sobre ella (como hoy). Si no, se usa
  la **primera candidata cuyo `dominioDeExistente` sea igual a `$nota->frontmatter['dominio']`** → `fusionar`
  (que emite MOVER). Si ninguna coincide (o la nota no trae `dominio`) → `new Operacion(Operacion::CONFLICTO, $candidatas[0])`
  y no se lee ni toca nada más de esa nota.
- Efecto: un MOVER solo ocurre dentro del mismo dominio (carpeta del dominio ↔ `99-Archivo` con `dominio:` igual).
  La bitácora de Hefesto nunca acaba en `02-Muni-Graneros` ni al revés; tampoco vía `99-Archivo`.

Test: «T2 una nota homónima en la carpeta de otro dominio es conflicto…» y «T2 una nota archivada de otro dominio en
99-Archivo es conflicto; la del mismo dominio se reactiva con su bitácora» (necesitan también la clave `conflictos`
de la Tarea 5: correr T2 completo al cerrar la Tarea 5 si hace falta, pero el conteo de operaciones debe quedar bien
ya en esta tarea).

Verificación:
```
bash $S/verificar.sh obsidian-fix-esc 2 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncEscritorTest.php --filter="T2 "'
```
Esperado: `Tests: 2 passed` (si se registra antes de la Tarea 5, volver a registrarla en verde tras la Tarea 5).

## Tarea 3 — Carpetas enlazadas o fuera de la bóveda

Archivos: `generador/Obsidian/EscritorDeBoveda.php` (`aplicar`).

Contrato: al inicio de `aplicar`, **antes de crear ninguna carpeta ni escribir nada**:
- `$raiz = realpath($this->boveda)`; si es `false` → `RuntimeException`.
- Para cada `self::CARPETAS`: si `is_link($dir)` → `RuntimeException("La carpeta {$carpeta}/ de la bóveda es un enlace simbólico: no se escribe nada.")`;
  si existe y (`realpath($dir)` es `false`, no empieza por `$raiz.'/'`, o no es directorio) → `RuntimeException` que
  nombre `{$carpeta}`.
- Solo si todas pasan, se crean las que falten (bucle actual `:58-63`) y se aplican las operaciones.
El comando ya convierte `RuntimeException` en `{"ok":false,"error":...}` con exit 1.

Test: «T3 si una carpeta administrada es un enlace simbólico, --apply falla sin escribir nada» y
«T3 EscritorDeBoveda::aplicar lanza RuntimeException…».

Verificación:
```
bash $S/verificar.sh obsidian-fix-esc 3 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncEscritorTest.php --filter="T3 "'
```
Esperado: `Tests: 2 passed`.

## Tarea 4 — I/O con chequeo

Archivos: `generador/Obsidian/EscritorDeBoveda.php`.

Contrato (todos los mensajes llevan la **ruta relativa a la bóveda**, p. ej. `01-Hefesto-Studio/hefesto-pos.md`):
- Helper privado `leer(string $relativa): string`: `$texto = @file_get_contents($this->boveda.'/'.$relativa)`; si es
  `false` → `RuntimeException("No se pudo leer {$relativa} en la bóveda.")`. Lo usan `fusionar` (`:101`),
  `huerfanas` (`:88`) y `dominioDeExistente`. Nada de `(string)` sobre un retorno que puede ser `false`.
- `aplicar`, origen de un MOVER (`:69-71`): si el origen existe y `@unlink` devuelve `false` →
  `RuntimeException("No se pudo borrar el origen {$op->desde} tras moverlo a {$op->ruta}.")`.
- `escribirAtomico` (`:185-199`): `@tempnam($dir, '.obsidian-sync-')`; si es `false` **o** `realpath(dirname($temporal)) !== realpath($dir)`
  (tempnam cayó al temporal del sistema) → borrar ese temporal si existe y lanzar `RuntimeException('No se pudo escribir '.<ruta relativa>.' en la bóveda.')`.
  Si `file_put_contents` devuelve `false`, si `@chmod` devuelve `false` o si `rename` falla → `@unlink($temporal)`
  y `RuntimeException` con la ruta relativa. Nunca queda un `.obsidian-sync-*` fuera de la carpeta destino.
- Sin `@` sueltos que oculten un fallo sin mirar el retorno.

Test: los cuatro «T4 …» (se saltan solos si corren como root).

Verificación:
```
bash $S/verificar.sh obsidian-fix-esc 4 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncEscritorTest.php --filter="T4 "'
```
Esperado: `Tests: 4 passed`.

## Tarea 5 — Resultado, --estricto, auditoría previa, huérfanas por dominio y avisos

Archivos: `generador/Obsidian/Resultado.php`, `generador/Obsidian/SincronizadorDeBoveda.php`,
`generador/Obsidian/AuditoriaDeBoveda.php`, `generador/Obsidian/EscritorDeBoveda.php` (`huerfanas`),
`generador/Consola/ComandoObsidianSync.php`, `generador/Obsidian/SincronizacionAutomatica.php`.

Contratos:
- **Resultado**: dos propiedades nuevas al final del constructor, con default para no romper llamadas existentes:
  `public array $conflictos = []` (`list<string>`, rutas relativas, ordenadas `SORT_STRING`) y
  `public bool $escrito = false`. `aArreglo(bool $dryRun)` conserva su firma y emite `'conflictos'` justo después de
  `'operaciones'`. Orden de claves exacto:
  `ok, dry_run, boveda, dominios, operaciones, conflictos, archivadas, huerfanas, enlaces_rotos, mocs, hallazgos_sanitizacion, excede_presupuesto`.
- **AuditoriaDeBoveda**: método estático nuevo
  `planificados(string $boveda, array $contenidos, array $excluir): array` — `$contenidos` = `array<string,string>`
  ruta relativa ⇒ texto final planificado; `$excluir` = `list<string>` rutas que dejarán de existir (orígenes de
  MOVER). Audita con `Sanitizador::hallazgos` el estado de la bóveda **tal como quedaría**: cada `.md` del disco
  (`ValidadorDeEnlaces::archivos($boveda, 'md')`) salvo los excluidos y los que reemplaza `$contenidos`, más cada
  entrada de `$contenidos`; salida ordenada por archivo (`SORT_STRING`) y línea, mismo formato que `hallazgos()`.
  `Sanitizador.php` NO se modifica (otro carril lo toca).
- **SincronizadorDeBoveda::sincronizar(array $raices, ?Dominio $filtro, bool $aplicar, bool $estricto = false)** —
  orden del pipeline:
  1. inventario y conteos (igual);
  2. render de las notas filtradas (igual) y lista de nombres de **todas** las fichas del inventario + MOCs;
  3. `planificar`;
  4. hallazgos = `AuditoriaDeBoveda::planificados(...)` con el contenido de cada operación con `contenido !== null`
     y excluyendo los `desde` de MOVER (siempre, también en dry-run);
  5. huérfanas (antes de escribir) = `$escritor->huerfanas($nombresDeTodas, $filtro)`;
  6. `$escrito = $aplicar && ! ($estricto && $hallazgos !== [])`; si `$escrito` → `aplicar`;
  7. enlaces rotos (después, como hoy); conflictos = rutas de las operaciones `CONFLICTO`.
- **EscritorDeBoveda::huerfanas(list<string> $nombres, ?Dominio $filtro = null): array** — `$nombres` son nombres de
  nota (no `Nota`). Una huérfana es una nota de las carpetas administradas cuyo nombre no está en `$nombres` y que
  tiene ambos marcadores (como hoy). Con `$filtro`, solo se listan las que cumplen `dominioDeExistente($ruta) === $filtro->value`.
- **ComandoObsidianSync**: `execute` captura `Throwable` (no solo `ErrorDeUso|RuntimeException`) con la misma salida
  `{"ok":false,"error":...}` / `✘` y exit 1. Pasa `$estricto` al sincronizador. `dry_run` en el JSON = `! $resultado->escrito`.
  Código de salida: con `--estricto`, `FAILURE` si hay hallazgos **o** conflictos **o** enlaces rotos; si no, `SUCCESS`.
  En texto, si se pidió `--apply` y no se escribió, decir «Nada escrito: la auditoría encontró N hallazgos.» y listar
  los conflictos por ruta. No cambiar las opciones de `json_encode` (no añadir `JSON_INVALID_UTF8_*`: el test de
  `Throwable` usa justamente un nombre de archivo no UTF-8).
- **SincronizacionAutomatica::trasGenerar**: si `$resultado->conflictos !== []`, escribir
  `aviso: obsidian:sync dejó N conflicto(s) sin tocar: ruta1, ruta2` en `$salida->getErrorOutput()` si `$salida` es
  `ConsoleOutputInterface`, si no en `$salida`. Sigue sin lanzar nunca.
- El texto de `--estricto` en `configure()` pasa a: «Salir 1 si hay secretos/PII, conflictos o enlaces rotos; con --apply no escribe si hay hallazgos».

Test: los siete «T5 …», más toda la suite obsidian existente.

Verificación:
```
bash $S/verificar.sh obsidian-fix-esc 5 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncEscritorTest.php --filter="T5 "'
```
Esperado: `Tests: 7 passed`.

## Verificación final

Desde la raíz del worktree, cada una registrada con `bash $S/verificar.sh obsidian-fix-esc final '<cmd>'`:
```
php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncTest.php tests/Generador/ObsidianSyncAjustesTest.php tests/Generador/ObsidianSyncOcultosTest.php tests/Generador/ObsidianSyncEscritorTest.php tests/Generador/Nucleo/ProvisionTest.php
./vendor/bin/phpstan analyse --memory-limit=2G
vendor/bin/pint --test generador tests/Generador/ObsidianSyncEscritorTest.php
cmp tests/Generador/ObsidianSyncEscritorTest.php .superpowers/minimax/obsidian-fix-esc/ObsidianSyncEscritorTest.php.txt
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```
Todas con salida 0. Commit local por tarea con `git commit --only -- <rutas>` (mensaje en español, sin atribución a IA).
`git diff --stat feature/obsidian-sync...HEAD` solo debe mostrar los archivos de producción listados arriba (más los
tests y `.superpowers/` que ya commiteó el arquitecto).

## Fuera de alcance

- `generador/Obsidian/Sanitizador.php` e `generador/Obsidian/Inventario.php`: otro carril los toca en paralelo. NO tocarlos.
- Clasificador, `FuenteGithubGh`, advertencias del inventario, `flock`/concurrencia, contenido de `tags`.
- Tolerar nombres de archivo no UTF-8 en el JSON (el test de `Throwable` depende de que fallen).
- Notas individuales que sean symlink (solo se exigen las carpetas administradas).
- Los tests: `tests/Generador/ObsidianSyncEscritorTest.php` y `tests/Generador/ObsidianSyncTest.php` no se modifican.
- La skill `minimax-con-arquitecto-claude` y cualquier archivo bajo `~/.claude`.
- Push, PR, CI.

PLAN_LISTO
