# Plan: compuerta de ingesta del traductor (E1, carril 6a)

Worktree `/home/cesar/ai-worktrees/hefesto-traductor-e1`, rama `feature/traductor-e1` (local, sin push).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` · `SLUG=traductor-ingesta` · `D=.superpowers/minimax/traductor-ingesta`

## Diagnóstico

La spec (`docs/superpowers/specs/2026-11-30-traductor-universal-design.md`, §6.1 y §8) exige que **antes de leer una
sola línea** del origen exista una autorización (`autorizacion-origen-v1`) y una licencia compatible; sin ambas el
estado es `bloqueado` y no se genera nada. Hoy solo existe el contrato:

- Esquema `schemas/traductor/autorizacion-origen-v1.schema.json` y `Contrato::AutorizacionDeOrigen`
  (`generador/Traductor/Contratos/Contrato.php:13`); `ValidadorDeContratos::erroresDeJson` comprueba además que
  `texto_sha256` sea el sha256 de `texto_aceptado` (`generador/Traductor/Contratos/ValidadorDeContratos.php:32`,
  `:98-101`).
- No hay código que compruebe el registro contra el origen, ni detector de licencias, ni comando `scaffold traducir`
  (`generador/Consola/Aplicacion.php:18-35` no lo registra; `docs/traductor/README.md:7`).
- `hefesto-data traducir-leer` (`data-py/src/hefesto_data/cli.py:247-264`) lee cualquier directorio sin compuerta.

Este carril construye la etapa `ingerir`: detector de licencias, lectura del commit del origen **sin ejecutar git**
(un repo ajeno puede traer `core.fsmonitor` o filtros en su `.git/config`: ejecutar git ahí es ejecución de código
ajeno), compuerta, y el subcomando `scaffold traducir ingerir`. No encadena todavía las demás etapas.

## Decisiones de diseño (cerradas)

Espacio de nombres `Generador\Traductor\Ingesta`, en `generador/Traductor/Ingesta/`. Nada de este código ejecuta
procesos ni abre red: solo lee archivos regulares (nunca enlaces simbólicos) dentro del directorio de origen.

### 1. `DetectorDeLicencia::detectar(string $directorio): LicenciaDetectada`

`LicenciaDetectada` (final, readonly): `string $clase` (`permisiva|copyleft|desconocida|ausente`), `?string $spdx`,
`array $hallazgos` (`list<array{fuente: string, valor: string, clase: string}>`), y `aArray(): array` con esas tres
claves en ese orden.

Fuentes, solo en la raíz del directorio, en este orden:

1. **Archivos de licencia**: nombres que cumplen `/\A(licen[sc]e|copying)([.-][A-Za-z0-9.-]+)?\z/i`, en orden
   alfabético (`strcmp`). Se leen como mucho 65 536 bytes. El texto se pasa a minúsculas y se colapsan los espacios
   en blanco; se clasifica por la primera frase que aparezca, en este orden:

   | Frase | Valor | Clase |
   |---|---|---|
   | `gnu affero general public license` | `AGPL` | copyleft |
   | `gnu lesser general public license` | `LGPL` | copyleft |
   | `gnu general public license` | `GPL` | copyleft |
   | `permission is hereby granted, free of charge` | `MIT` | permisiva |
   | `apache license` y además `version 2.0` | `Apache-2.0` | permisiva |
   | `permission to use, copy, modify, and/or distribute this software` | `ISC` | permisiva |
   | `redistribution and use in source and binary forms` y además `neither the name` | `BSD-3-Clause` | permisiva |
   | `redistribution and use in source and binary forms` | `BSD-2-Clause` | permisiva |
   | `this is free and unencumbered software released into the public domain` | `Unlicense` | permisiva |
   | ninguna | `texto no reconocido` | desconocida |

   `AGPL`, `LGPL` y `GPL` son la familia, sin versión: el detector no adivina la versión desde el texto.
2. **`package.json`**: clave `license`. Cadena → identificador. Otro tipo → hallazgo `forma no reconocida`,
   desconocida. Sin la clave → sin hallazgo. JSON ilegible → hallazgo `manifiesto ilegible`, desconocida.
3. **`composer.json`**: clave `license`, cadena o lista de cadenas (un hallazgo por elemento); lo demás como en 2.
4. **`pyproject.toml`**: cada línea que cumple `^\s*license\s*=`. `license = "X"` y `license = { text = "X" }` →
   identificador `X`; `license = { file = … }` → sin hallazgo; otra forma → `forma no reconocida`, desconocida.

Clasificación de un **identificador** (se le quitan los espacios de los extremos; vacío → sin hallazgo):

- Igual, sin distinguir mayúsculas, a uno de `MIT`, `Apache-2.0`, `BSD-2-Clause`, `BSD-3-Clause`, `ISC`, `0BSD`,
  `Unlicense` → permisiva; el valor es esa forma canónica.
- `UNLICENSED` o `proprietary` (sin distinguir mayúsculas) → clase `ausente` (no concede licencia alguna); el valor
  es el texto tal cual.
- Contiene `GPL` no precedido por una letra distinta de `A` o `L` que forme parte de la sigla (es decir, casa con
  `/(?<![A-Za-z])[AL]?GPL/i`), o contiene `GNU` → copyleft; valor, el texto tal cual. Esto incluye expresiones como
  `MIT OR GPL-2.0`.
- Cualquier otra cosa (incluidas expresiones `MIT OR Apache-2.0` y licencias como `MPL-2.0` o `SSPL-1.0`) →
  desconocida; valor, el texto tal cual.

Resultado global: sin hallazgos → `ausente`, spdx `null`. Si no, la clase más restrictiva de los hallazgos con el
orden `ausente < permisiva < desconocida < copyleft`. `spdx`:

- copyleft: el valor del **primer** hallazgo copyleft si cumple `/\A[A-Za-z0-9.+-]{1,64}\z/`, si no `null`.
- permisiva: si todos los hallazgos permisivos tienen el mismo valor, ese valor. Si hay dos permisivas distintas
  (p. ej. archivo MIT y manifiesto Apache-2.0) la clase global pasa a `desconocida` y spdx `null`.
- desconocida o ausente: `null`.

Límite declarado: no se inspeccionan subdirectorios ni dependencias. El traductor nunca copia código del origen.

### 2. `CommitDelOrigen::leer(string $directorio): string`

Lee el commit de `HEAD` leyendo archivos, **sin ejecutar git**. Lanza `ErrorDeIngesta` (final, extiende
`RuntimeException`, con `public readonly string $codigo`) con código `commit_no_legible` si algo no cumple:

- `<dir>/.git` es un directorio real (no enlace, no archivo: los worktrees no se admiten).
- `<dir>/.git/HEAD` es archivo regular, no enlace, de 256 bytes o menos. Sin espacios de los extremos es o bien 40
  hexadecimales en minúscula (HEAD suelto) o bien `ref: <ref>` donde `<ref>` cumple
  `/\Arefs\/[A-Za-z0-9._\/-]+\z/` y no contiene `..`.
- La referencia se resuelve con `<dir>/.git/<ref>` (archivo regular, no enlace, 40 hexadecimales) o, si no existe,
  con la línea `<40 hex> <ref>` de `<dir>/.git/packed-refs` (archivo regular, no enlace).

Límite declarado: no detecta cambios sin commitear en el origen; la trazabilidad fina la dan los `sha256` por
archivo del informe del lector.

### 3. `CompuertaDeIngesta`

`__construct(ValidadorDeContratos $validador)` y
`evaluar(string $directorio, ?string $jsonAutorizacion): ResultadoDeIngesta`.

`ResultadoDeIngesta` (final, readonly): `string $estado` (`listo|bloqueado|bloqueado_licencia`), `?string $motivo`,
`?string $commit`, `LicenciaDetectada $licencia`, `?string $autorizacionSha256` (sha256 de los bytes del JSON
recibido, `null` si no se recibió). Reglas, en este orden; la primera que aplica decide:

| # | Condición | Estado | Motivo |
|---|---|---|---|
| 1 | `CommitDelOrigen` lanza | bloqueado | `commit_no_legible` |
| 2 | sin autorización (`null`) | bloqueado | `sin_autorizacion` |
| 3 | el JSON no valida contra `autorizacion-origen-v1` (incluye JSON ilegible) | bloqueado | `autorizacion_invalida` |
| 4 | `origen.tipo` distinto de `directorio` | bloqueado | `origen_no_soportado` |
| 5 | `realpath(origen.ruta)` distinto de `realpath($directorio)` (o no existe) | bloqueado | `autorizacion_de_otro_origen` |
| 6 | `origen.commit` distinto del commit leído | bloqueado | `commit_distinto` |
| 7 | `licencia.estado` de la autorización es `bloqueado_licencia` | bloqueado_licencia | `licencia_bloqueada_en_la_autorizacion` |
| 8 | detectada copyleft y no hay decisión | bloqueado_licencia | `licencia_copyleft` |
| 9 | detectada desconocida y no hay decisión | bloqueado_licencia | `licencia_desconocida` |
| 10 | detectada ausente, y la autorización no es `ausente_con_titularidad` ni hay decisión | bloqueado | `falta_declaracion_de_titularidad` |
| 11 | detectada permisiva, y (ni `permitida` ni decisión) o `licencia.spdx` distinto del spdx detectado | bloqueado | `licencia_no_coincide` |
| 12 | en otro caso | listo | `null` |

«Hay decisión» = `licencia.estado` es `decision_registrada` **y** trae `decision` (el esquema ya exige que no sea
vacía). La licencia se detecta siempre, también cuando se bloquea antes (reglas 1 a 7), para que el informe la traiga.

### 4. Comando `scaffold traducir ingerir <origen> --slug=<s> [--autorizacion=<archivo>] [--json]`

- Clase `Generador\Consola\ComandoTraducir`, registrada en `Aplicacion` después de `ComandoImport`. Argumentos
  `etapa` y `origen`. Sigue el patrón de `generador/Consola/ComandoImport.php` (errores `ErrorDeUso` por stderr con
  `TextoDeTerminal`, código 1).
- `etapa` distinta de `ingerir` → `ErrorDeUso` «Etapa no disponible todavía: <etapa>. Solo existe "ingerir".».
- `origen` debe ser un directorio existente; una URL u otra cosa → `ErrorDeUso` «Origen no permitido todavía: solo
  un directorio local.». `--slug` obligatorio, `/^[a-z][a-z0-9_]{1,39}$/D`; si no, `ErrorDeUso`.
- `--autorizacion`: archivo regular de 65 536 bytes o menos; si se pasa y no se puede leer, `ErrorDeUso`.
- Raíz de salidas: variable de entorno `SCAFFOLD_TRADUCCIONES_DIR` si está y no es vacía; si no,
  `<raíz del scaffold>/traducciones` (mismo patrón que `SCAFFOLD_MODULOS_DIR` en el importador).
- Escribe **siempre** (también bloqueado) `<raíz>/<slug>/ingesta/salida/informe-ingesta.json` y, si no existe,
  `<raíz>/<slug>/ingesta/.gitignore` con el mismo contenido que `traducciones/pos/lector/.gitignore`.
- `informe-ingesta.json`, JSON con `JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE` y salto de
  línea final, claves en este orden, sin fecha (dos corridas iguales dan los mismos bytes):
  `formato` (`"informe-ingesta-v1"`), `slug`, `estado`, `motivo`, `origen` (`{tipo: "directorio", ruta: <realpath>,
  commit}`), `licencia` (`aArray()`), `autorizacion_sha256`. **Nunca** contiene el declarante ni el texto aceptado:
  el registro legal no entra a un informe.
- Salida: código 0 si `listo`, 1 si no. Con `--json`, en stdout
  `{ok, command: "traducir", etapa: "ingerir", slug, estado, motivo, informe: <ruta>}` (`ok` = estado `listo`). Sin
  `--json`, una línea legible con el estado y el motivo.

### 5. Seguridad

- Ningún archivo de `generador/Traductor/Ingesta/` ejecuta procesos ni abre red (test de arquitectura).
- Todo archivo del origen se lee solo si `is_file` y no `is_link`; el contenido del origen es dato: nunca se
  evalúa, incluye ni interpola en una orden.
- Los textos del origen que llegan a la salida de consola pasan por `TextoDeTerminal`.

## Reglas duras para el constructor

- TDD por tarea: test rojo (`--rojo`), código mínimo, verde, commit local con `git commit --only -m "<mensaje>" --
  <rutas>`. Mensajes en español, sin `Co-Authored-By` ni mención a IA. Sin push.
- Los tests se copian **tal cual**; solo se admiten retoques de forma que pidan Pint o PHPStan, sin cambiar
  aserciones ni datos. Si un test no puede pasar con las reglas de este plan, no se cambia el test: `$D/bloqueo.md`
  con la salida literal.
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <cmd>` y se registra con `bash $S/verificar.sh $SLUG <N>
  [--rojo] '<cmd>'`. Prohibido `CARGA_MAX_*` u otra variable `CARGA_*`. Un comando a la vez; los largos en segundo
  plano y esperar.
- `verificacion.txt` no se edita. Un comando que sale distinto de 0 se repite **letra por letra y con el mismo
  número de tarea** tras corregir la causa.
- Alcance: `generador/Traductor/Ingesta/**`, `generador/Consola/ComandoTraducir.php`,
  `generador/Consola/Aplicacion.php` (una línea), `tests/Generador/Traductor/Ingesta/**`, `docs/traductor/**`,
  `$D/reporte.md`, `$D/bloqueo.md`. No se toca `data-py/`, los esquemas, el importador ni la skill.
- No se lee `.env`. En los tests de PHP, procesos con `Symfony\Component\Process\Process`, nunca `exec()`.
- No se usa ningún sistema real como origen: los tests fabrican sus directorios en un temporal.
- Una invocación sigue con todas las tareas. `$D/reporte.md` al final.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón? **No.** Razón: son tres clases pequeñas con una tabla de reglas fija cada una.

- **Evaluado: Chain of Responsibility** (https://refactoring.guru/es/design-patterns/chain-of-responsibility),
  «permite pasar solicitudes a lo largo de una cadena de manejadores». Las doce reglas de la compuerta se evalúan
  en orden y la primera decide, pero son condiciones de una línea sobre los mismos tres datos; una clase por regla
  multiplicaría archivos sin aislar ninguna responsabilidad nueva. Se deja como una secuencia de `if` con retorno.
- **Evaluado: Strategy** (https://refactoring.guru/es/design-patterns/strategy), «permite definir una familia de
  algoritmos, colocar cada uno en una clase separada y hacer sus objetos intercambiables». Las cuatro fuentes de
  licencia podrían ser estrategias, pero no se intercambian ni se extienden desde fuera: son cuatro métodos
  privados. No se adopta.

## Tarea 1 — Detector de licencias y commit del origen

Apoyo `tests/Generador/Traductor/Ingesta/apoyo.php` (completo):

```php
<?php

declare(strict_types=1);

use Symfony\Component\Filesystem\Filesystem;

const ING_COMMIT = '1111111111111111111111111111111111111111';
const ING_OTRO_COMMIT = '2222222222222222222222222222222222222222';
const ING_MIT = "MIT License\n\nPermission is hereby granted, free of charge, to any person obtaining a copy\nof this software.\n";
const ING_TEXTO = 'Declaro que soy titular del sistema de origen y autorizo su traducción.';

/**
 * @param  array<string, string>  $archivos
 */
function ingOrigen(array $archivos = [], ?string $commit = ING_COMMIT): string
{
    $dir = sys_get_temp_dir().'/ingesta-'.bin2hex(random_bytes(6));
    mkdir($dir);
    if ($commit !== null) {
        mkdir($dir.'/.git/refs/heads', 0777, true);
        file_put_contents($dir.'/.git/HEAD', "ref: refs/heads/main\n");
        file_put_contents($dir.'/.git/refs/heads/main', $commit."\n");
    }
    foreach ($archivos as $ruta => $contenido) {
        file_put_contents($dir.'/'.$ruta, $contenido);
    }

    return $dir;
}

function ingBorrar(string ...$rutas): void
{
    (new Filesystem)->remove($rutas);
}

/**
 * @param  array<string, mixed>  $licencia
 * @param  array<string, mixed>  $cambios
 */
function ingAutorizacion(string $ruta, string $commit, array $licencia, array $cambios = []): string
{
    return json_encode(array_replace([
        'autorizacion_version' => '1',
        'declarante' => ['nombre' => 'Persona de Prueba', 'calidad' => 'titular'],
        'origen' => ['tipo' => 'directorio', 'ruta' => $ruta, 'commit' => $commit],
        'fecha' => '2026-12-01T12:00:00Z',
        'texto_aceptado' => ING_TEXTO,
        'texto_sha256' => hash('sha256', ING_TEXTO),
        'licencia' => $licencia,
    ], $cambios), JSON_THROW_ON_ERROR | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE);
}
```

Test `tests/Generador/Traductor/Ingesta/DetectorDeLicenciaTest.php` (completo):

```php
<?php

declare(strict_types=1);

use Generador\Traductor\Ingesta\DetectorDeLicencia;

require_once __DIR__.'/apoyo.php';

it('clasifica el origen por su archivo de licencia y sus manifiestos', function (array $archivos, string $clase, ?string $spdx): void {
    $dir = ingOrigen($archivos);
    try {
        $licencia = (new DetectorDeLicencia)->detectar($dir);
        expect([$licencia->clase, $licencia->spdx])->toBe([$clase, $spdx]);
    } finally {
        ingBorrar($dir);
    }
})->with([
    'sin nada' => [[], 'ausente', null],
    'archivo MIT' => [['LICENSE' => ING_MIT], 'permisiva', 'MIT'],
    'archivo AGPL' => [['LICENSE.md' => "GNU AFFERO GENERAL PUBLIC LICENSE\nVersion 3, 19 November 2007\n"], 'copyleft', 'AGPL'],
    'archivo GPL' => [['COPYING' => "GNU GENERAL PUBLIC LICENSE\n   Version 2, June 1991\n"], 'copyleft', 'GPL'],
    'archivo LGPL' => [['COPYING.LESSER' => "GNU LESSER GENERAL PUBLIC LICENSE\nVersion 3\n"], 'copyleft', 'LGPL'],
    'archivo Apache' => [['LICENSE.txt' => "Apache License\nVersion 2.0, January 2004\n"], 'permisiva', 'Apache-2.0'],
    'archivo BSD de tres cláusulas' => [['LICENCE' => "Redistribution and use in source and binary forms, with or without modification.\nNeither the name of the copyright holder may be used.\n"], 'permisiva', 'BSD-3-Clause'],
    'archivo BSD de dos cláusulas' => [['LICENSE' => "Redistribution and use in source and binary forms, with or without modification, are permitted.\n"], 'permisiva', 'BSD-2-Clause'],
    'archivo sin texto reconocible' => [['LICENSE' => "Todos los derechos reservados.\n"], 'desconocida', null],
    'archivo vacío' => [['LICENSE' => "  \n"], 'desconocida', null],
    'package MIT' => [['package.json' => '{"name":"x","license":"MIT"}'], 'permisiva', 'MIT'],
    'package mit en minúsculas' => [['package.json' => '{"license":" mit "}'], 'permisiva', 'MIT'],
    'package GPL' => [['package.json' => '{"license":"GPL-3.0-only"}'], 'copyleft', 'GPL-3.0-only'],
    'package AGPL gana al archivo MIT' => [['LICENSE' => ING_MIT, 'package.json' => '{"license":"AGPL-3.0-or-later"}'], 'copyleft', 'AGPL-3.0-or-later'],
    'package UNLICENSED' => [['package.json' => '{"license":"UNLICENSED"}'], 'ausente', null],
    'expresión con GPL' => [['package.json' => '{"license":"MIT OR GPL-2.0"}'], 'copyleft', null],
    'expresión permisiva' => [['package.json' => '{"license":"MIT OR Apache-2.0"}'], 'desconocida', null],
    'package ilegible' => [['package.json' => '{'], 'desconocida', null],
    'package sin licencia' => [['package.json' => '{"name":"x"}'], 'ausente', null],
    'package con licencia que no es texto' => [['package.json' => '{"license":{"type":"MIT"}}'], 'desconocida', null],
    'package con licencia vacía' => [['package.json' => '{"license":"  "}'], 'ausente', null],
    'composer con lista' => [['composer.json' => '{"license":["MIT","LGPL-2.1-only"]}'], 'copyleft', 'LGPL-2.1-only'],
    'composer proprietary' => [['composer.json' => '{"license":"proprietary"}'], 'ausente', null],
    'pyproject con cadena' => [['pyproject.toml' => "[project]\nname = \"x\"\nlicense = \"Apache-2.0\"\n"], 'permisiva', 'Apache-2.0'],
    'pyproject con texto' => [['pyproject.toml' => "[project]\nlicense = { text = \"GPL-3.0\" }\n"], 'copyleft', 'GPL-3.0'],
    'pyproject que apunta a un archivo' => [['pyproject.toml' => "[project]\nlicense = { file = \"LICENSE\" }\n"], 'ausente', null],
    'pyproject con otra forma' => [['pyproject.toml' => "[project]\nlicense = [\"MIT\"]\n"], 'desconocida', null],
    'dos permisivas distintas' => [['LICENSE' => ING_MIT, 'composer.json' => '{"license":"Apache-2.0"}'], 'desconocida', null],
    'la misma permisiva dos veces' => [['LICENSE' => ING_MIT, 'package.json' => '{"license":"MIT"}'], 'permisiva', 'MIT'],
    'licencia que no está en la lista' => [['package.json' => '{"license":"SSPL-1.0"}'], 'desconocida', null],
    'MPL no es permisiva' => [['package.json' => '{"license":"MPL-2.0"}'], 'desconocida', null],
    'GNU sin sigla' => [['composer.json' => '{"license":"GNU Free Documentation"}'], 'copyleft', null],
]);

it('enumera los hallazgos en el orden de las fuentes', function (): void {
    $dir = ingOrigen(['package.json' => '{"license":"GPL-3.0-only"}', 'LICENSE' => ING_MIT, 'COPYING' => "nada\n"]);
    try {
        expect((new DetectorDeLicencia)->detectar($dir)->aArray())->toBe([
            'clase' => 'copyleft',
            'spdx' => 'GPL-3.0-only',
            'hallazgos' => [
                ['fuente' => 'COPYING', 'valor' => 'texto no reconocido', 'clase' => 'desconocida'],
                ['fuente' => 'LICENSE', 'valor' => 'MIT', 'clase' => 'permisiva'],
                ['fuente' => 'package.json', 'valor' => 'GPL-3.0-only', 'clase' => 'copyleft'],
            ],
        ]);
    } finally {
        ingBorrar($dir);
    }
});

it('no sigue enlaces simbólicos ni mira subdirectorios', function (): void {
    $fuera = ingOrigen(['GPL.txt' => "GNU GENERAL PUBLIC LICENSE\n"], null);
    $dir = ingOrigen();
    mkdir($dir.'/sub');
    file_put_contents($dir.'/sub/LICENSE', "GNU GENERAL PUBLIC LICENSE\n");
    symlink($fuera.'/GPL.txt', $dir.'/LICENSE');
    symlink($fuera.'/GPL.txt', $dir.'/package.json');
    try {
        expect((new DetectorDeLicencia)->detectar($dir)->aArray())->toBe(['clase' => 'ausente', 'spdx' => null, 'hallazgos' => []]);
    } finally {
        ingBorrar($dir, $fuera);
    }
});

it('solo lee el principio de un archivo de licencia enorme', function (): void {
    $dir = ingOrigen(['LICENSE' => str_repeat('x', 70000)."\nGNU GENERAL PUBLIC LICENSE\n"]);
    try {
        expect((new DetectorDeLicencia)->detectar($dir)->clase)->toBe('desconocida');
    } finally {
        ingBorrar($dir);
    }
});
```

Test `tests/Generador/Traductor/Ingesta/CommitDelOrigenTest.php` (completo):

```php
<?php

declare(strict_types=1);

use Generador\Traductor\Ingesta\CommitDelOrigen;
use Generador\Traductor\Ingesta\ErrorDeIngesta;

require_once __DIR__.'/apoyo.php';

it('lee el commit de una rama, de un HEAD suelto y de packed-refs', function (): void {
    $rama = ingOrigen();
    $suelto = ingOrigen();
    file_put_contents($suelto.'/.git/HEAD', ING_OTRO_COMMIT."\n");
    $empacado = ingOrigen();
    unlink($empacado.'/.git/refs/heads/main');
    file_put_contents($empacado.'/.git/packed-refs', "# pack-refs with: peeled fully-peeled sorted\n".ING_COMMIT." refs/heads/otra\n".ING_OTRO_COMMIT." refs/heads/main\n");
    try {
        expect(CommitDelOrigen::leer($rama))->toBe(ING_COMMIT)
            ->and(CommitDelOrigen::leer($suelto))->toBe(ING_OTRO_COMMIT)
            ->and(CommitDelOrigen::leer($empacado))->toBe(ING_OTRO_COMMIT);
    } finally {
        ingBorrar($rama, $suelto, $empacado);
    }
});

function ingRomper(string $caso, string $dir, string $fuera): void
{
    match ($caso) {
        'sin .git' => ingBorrar($dir.'/.git'),
        '.git es un archivo (worktree)' => [ingBorrar($dir.'/.git'), file_put_contents($dir.'/.git', "gitdir: /otra/parte\n")],
        'HEAD con una referencia que sale del repositorio' => file_put_contents($dir.'/.git/HEAD', "ref: refs/../../commit\n"),
        'HEAD que no es una referencia' => file_put_contents($dir.'/.git/HEAD', "ref: heads/main\n"),
        'HEAD enorme' => file_put_contents($dir.'/.git/HEAD', str_repeat('a', 300)),
        'HEAD es un enlace' => [unlink($dir.'/.git/HEAD'), symlink($fuera.'/commit', $dir.'/.git/HEAD')],
        'la referencia es un enlace' => [unlink($dir.'/.git/refs/heads/main'), symlink($fuera.'/commit', $dir.'/.git/refs/heads/main')],
        'la referencia no trae un commit' => file_put_contents($dir.'/.git/refs/heads/main', "no-es-un-commit\n"),
        'la referencia no existe en ninguna parte' => unlink($dir.'/.git/refs/heads/main'),
        'commit en mayúsculas' => file_put_contents($dir.'/.git/HEAD', str_repeat('A', 40)."\n"),
    };
}

it('rechaza lo que no puede leer con seguridad', function (string $caso): void {
    $dir = ingOrigen();
    $fuera = ingOrigen(['commit' => ING_OTRO_COMMIT."\n"], null);
    ingRomper($caso, $dir, $fuera);
    try {
        expect(fn (): string => CommitDelOrigen::leer($dir))
            ->toThrow(function (ErrorDeIngesta $e): void {
                expect($e->codigo)->toBe('commit_no_legible');
            });
    } finally {
        ingBorrar($dir, $fuera);
    }
})->with([
    'sin .git',
    '.git es un archivo (worktree)',
    'HEAD con una referencia que sale del repositorio',
    'HEAD que no es una referencia',
    'HEAD enorme',
    'HEAD es un enlace',
    'la referencia es un enlace',
    'la referencia no trae un commit',
    'la referencia no existe en ninguna parte',
    'commit en mayúsculas',
]);
```

Comando (rojo antes de escribir el código, luego verde), con tarea 1:
`~/bin/carga-segura tr-ing-1 -- php vendor/bin/pest tests/Generador/Traductor/Ingesta/DetectorDeLicenciaTest.php tests/Generador/Traductor/Ingesta/CommitDelOrigenTest.php`

Commit: `feat(traductor): detector de licencias y commit del origen sin ejecutar git`.

## Tarea 2 — Compuerta de ingesta

Test `tests/Generador/Traductor/Ingesta/CompuertaDeIngestaTest.php` (completo):

```php
<?php

declare(strict_types=1);

use Generador\Traductor\Contratos\ValidadorDeContratos;
use Generador\Traductor\Ingesta\CompuertaDeIngesta;

require_once __DIR__.'/apoyo.php';

function ingCompuerta(): CompuertaDeIngesta
{
    return new CompuertaDeIngesta(ValidadorDeContratos::delScaffold(base_path()));
}

const ING_TITULAR = ['spdx' => null, 'estado' => 'ausente_con_titularidad'];
const ING_DECISION = ['spdx' => null, 'estado' => 'decision_registrada', 'decision' => 'El titular la relicencia para esta traducción.'];

it('decide el estado según la licencia detectada y la autorización', function (array $archivos, array $licencia, string $estado, ?string $motivo): void {
    $dir = ingOrigen($archivos);
    try {
        $r = ingCompuerta()->evaluar($dir, ingAutorizacion($dir, ING_COMMIT, $licencia));
        expect([$r->estado, $r->motivo, $r->commit])->toBe([$estado, $motivo, ING_COMMIT]);
    } finally {
        ingBorrar($dir);
    }
})->with([
    'sin licencia y con titularidad' => [[], ING_TITULAR, 'listo', null],
    'sin licencia y con decisión' => [[], ING_DECISION, 'listo', null],
    'sin licencia y declarada permitida' => [[], ['spdx' => 'MIT', 'estado' => 'permitida'], 'bloqueado', 'falta_declaracion_de_titularidad'],
    'MIT permitida' => [['LICENSE' => ING_MIT], ['spdx' => 'MIT', 'estado' => 'permitida'], 'listo', null],
    'MIT con decisión y el mismo spdx' => [['LICENSE' => ING_MIT], ['spdx' => 'MIT', 'estado' => 'decision_registrada', 'decision' => 'Revisada.'], 'listo', null],
    'MIT declarada como Apache' => [['LICENSE' => ING_MIT], ['spdx' => 'Apache-2.0', 'estado' => 'permitida'], 'bloqueado', 'licencia_no_coincide'],
    'MIT declarada sin spdx' => [['LICENSE' => ING_MIT], ['spdx' => null, 'estado' => 'permitida'], 'bloqueado', 'licencia_no_coincide'],
    'MIT con titularidad en vez de permitida' => [['LICENSE' => ING_MIT], ING_TITULAR, 'bloqueado', 'licencia_no_coincide'],
    'GPL sin decisión' => [['package.json' => '{"license":"GPL-3.0-only"}'], ['spdx' => 'GPL-3.0-only', 'estado' => 'permitida'], 'bloqueado_licencia', 'licencia_copyleft'],
    'GPL con titularidad pero sin decisión' => [['package.json' => '{"license":"GPL-3.0-only"}'], ING_TITULAR, 'bloqueado_licencia', 'licencia_copyleft'],
    'GPL con decisión' => [['package.json' => '{"license":"GPL-3.0-only"}'], ING_DECISION, 'listo', null],
    'decisión registrada sin el texto de la decisión' => [['package.json' => '{"license":"GPL-3.0-only"}'], ['spdx' => null, 'estado' => 'decision_registrada'], 'bloqueado_licencia', 'licencia_copyleft'],
    'desconocida sin decisión' => [['LICENSE' => "Todos los derechos reservados.\n"], ING_TITULAR, 'bloqueado_licencia', 'licencia_desconocida'],
    'desconocida con decisión' => [['LICENSE' => "Todos los derechos reservados.\n"], ING_DECISION, 'listo', null],
    'la autorización ya la da por bloqueada' => [[], ['spdx' => null, 'estado' => 'bloqueado_licencia'], 'bloqueado_licencia', 'licencia_bloqueada_en_la_autorizacion'],
]);

it('sin autorización no hay lectura', function (): void {
    $dir = ingOrigen(['LICENSE' => ING_MIT]);
    try {
        $r = ingCompuerta()->evaluar($dir, null);
        expect([$r->estado, $r->motivo, $r->commit, $r->autorizacionSha256, $r->licencia->spdx])
            ->toBe(['bloqueado', 'sin_autorizacion', ING_COMMIT, null, 'MIT']);
    } finally {
        ingBorrar($dir);
    }
});

function ingAutorizacionMala(string $caso, string $d, string $otro): string
{
    return match ($caso) {
        'no es JSON' => '{',
        'no cumple el contrato' => ingAutorizacion($d, ING_COMMIT, ING_TITULAR, ['declarante' => ['nombre' => 'X', 'calidad' => 'amigo']]),
        'el texto no corresponde a su sha256' => ingAutorizacion($d, ING_COMMIT, ING_TITULAR, ['texto_aceptado' => 'Otro texto.']),
        'es de un repositorio remoto' => ingAutorizacion('x', ING_COMMIT, ING_TITULAR, ['origen' => ['tipo' => 'repositorio', 'url' => 'https://github.com/alguien/algo', 'commit' => ING_COMMIT]]),
        'es de un dominio' => ingAutorizacion('x', ING_COMMIT, ING_TITULAR, ['origen' => ['tipo' => 'dominio', 'dominio' => 'ejemplo.cl']]),
        'es de otro directorio' => ingAutorizacion($otro, ING_COMMIT, ING_TITULAR),
        'es de un directorio que no existe' => ingAutorizacion($d.'-no-existe', ING_COMMIT, ING_TITULAR),
        'es de otro commit' => ingAutorizacion($d, ING_OTRO_COMMIT, ING_TITULAR),
    };
}

it('rechaza una autorización que no vale para este origen', function (string $caso, string $motivo): void {
    $dir = ingOrigen();
    $otro = ingOrigen();
    try {
        $json = ingAutorizacionMala($caso, $dir, $otro);
        $r = ingCompuerta()->evaluar($dir, $json);
        expect([$r->estado, $r->motivo, $r->autorizacionSha256])->toBe(['bloqueado', $motivo, hash('sha256', $json)]);
    } finally {
        ingBorrar($dir, $otro);
    }
})->with([
    ['no es JSON', 'autorizacion_invalida'],
    ['no cumple el contrato', 'autorizacion_invalida'],
    ['el texto no corresponde a su sha256', 'autorizacion_invalida'],
    ['es de un repositorio remoto', 'origen_no_soportado'],
    ['es de un dominio', 'origen_no_soportado'],
    ['es de otro directorio', 'autorizacion_de_otro_origen'],
    ['es de un directorio que no existe', 'autorizacion_de_otro_origen'],
    ['es de otro commit', 'commit_distinto'],
]);

it('acepta la ruta escrita de otra forma si es el mismo directorio', function (): void {
    $dir = ingOrigen();
    try {
        $r = ingCompuerta()->evaluar($dir.'/.', ingAutorizacion($dir.'/./', ING_COMMIT, ING_TITULAR));
        expect($r->estado)->toBe('listo');
    } finally {
        ingBorrar($dir);
    }
});

it('si no puede leer el commit bloquea antes de mirar la autorización', function (): void {
    $dir = ingOrigen(['LICENSE' => ING_MIT], null);
    try {
        $r = ingCompuerta()->evaluar($dir, ingAutorizacion($dir, ING_COMMIT, ['spdx' => 'MIT', 'estado' => 'permitida']));
        expect([$r->estado, $r->motivo, $r->commit, $r->licencia->clase])->toBe(['bloqueado', 'commit_no_legible', null, 'permisiva']);
    } finally {
        ingBorrar($dir);
    }
});
```

Comando, con tarea 2:
`~/bin/carga-segura tr-ing-2 -- php vendor/bin/pest tests/Generador/Traductor/Ingesta/CompuertaDeIngestaTest.php`

Commit: `feat(traductor): compuerta de ingesta con autorización de origen y licencia`.

## Tarea 3 — Comando `scaffold traducir ingerir`, arquitectura y documentación

Test `tests/Generador/Traductor/Ingesta/ComandoTraducirIngerirTest.php` (completo):

```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;

require_once __DIR__.'/apoyo.php';

function ingScaffold(string $salidas, string ...$args): Process
{
    $proceso = new Process([PHP_BINARY, base_path('bin/scaffold'), 'traducir', ...$args], base_path(), ['SCAFFOLD_TRADUCCIONES_DIR' => $salidas], null, 300);
    $proceso->run();

    return $proceso;
}

beforeEach(function (): void {
    $this->salidas = sys_get_temp_dir().'/traducciones-'.bin2hex(random_bytes(6));
    mkdir($this->salidas);
    $this->origen = ingOrigen(['LICENSE' => ING_MIT]);
    $this->autorizacion = $this->salidas.'/autorizacion.json';
    file_put_contents($this->autorizacion, ingAutorizacion($this->origen, ING_COMMIT, ['spdx' => 'MIT', 'estado' => 'permitida']));
    $this->informe = $this->salidas.'/tienda/ingesta/salida/informe-ingesta.json';
});

afterEach(function (): void {
    ingBorrar($this->salidas, $this->origen);
});

it('con autorización y licencia permitida deja el informe en listo y sale con 0', function (): void {
    $p = ingScaffold($this->salidas, 'ingerir', $this->origen, '--slug=tienda', '--autorizacion='.$this->autorizacion, '--json');

    expect($p->getExitCode())->toBe(0, $p->getErrorOutput().$p->getOutput())
        ->and(json_decode($p->getOutput(), true))->toBe([
            'ok' => true, 'command' => 'traducir', 'etapa' => 'ingerir', 'slug' => 'tienda',
            'estado' => 'listo', 'motivo' => null, 'informe' => $this->informe,
        ])
        ->and(json_decode((string) file_get_contents($this->informe), true))->toBe([
            'formato' => 'informe-ingesta-v1',
            'slug' => 'tienda',
            'estado' => 'listo',
            'motivo' => null,
            'origen' => ['tipo' => 'directorio', 'ruta' => realpath($this->origen), 'commit' => ING_COMMIT],
            'licencia' => ['clase' => 'permisiva', 'spdx' => 'MIT', 'hallazgos' => [['fuente' => 'LICENSE', 'valor' => 'MIT', 'clase' => 'permisiva']]],
            'autorizacion_sha256' => hash_file('sha256', $this->autorizacion),
        ])
        ->and(is_file($this->salidas.'/tienda/ingesta/.gitignore'))->toBeTrue()
        ->and(file_get_contents($this->salidas.'/tienda/ingesta/.gitignore'))->toBe(file_get_contents(base_path('traducciones/pos/lector/.gitignore')));
});

it('el informe no contiene el registro legal y es determinista', function (): void {
    ingScaffold($this->salidas, 'ingerir', $this->origen, '--slug=tienda', '--autorizacion='.$this->autorizacion);
    $primero = (string) file_get_contents($this->informe);
    ingScaffold($this->salidas, 'ingerir', $this->origen, '--slug=tienda', '--autorizacion='.$this->autorizacion);

    expect(file_get_contents($this->informe))->toBe($primero)
        ->and($primero)->not->toContain('Persona de Prueba')
        ->and($primero)->not->toContain('Declaro que soy titular')
        ->and($primero)->toEndWith("}\n");
});

it('sin autorización bloquea, escribe el informe y sale con 1', function (): void {
    $p = ingScaffold($this->salidas, 'ingerir', $this->origen, '--slug=tienda', '--json');
    $salida = json_decode($p->getOutput(), true);
    $informe = json_decode((string) file_get_contents($this->informe), true);

    expect($p->getExitCode())->toBe(1)
        ->and([$salida['ok'], $salida['estado'], $salida['motivo']])->toBe([false, 'bloqueado', 'sin_autorizacion'])
        ->and([$informe['estado'], $informe['motivo'], $informe['autorizacion_sha256']])->toBe(['bloqueado', 'sin_autorizacion', null]);
});

it('una licencia copyleft bloquea con su propio estado', function (): void {
    file_put_contents($this->origen.'/package.json', '{"license":"AGPL-3.0-only"}');
    $p = ingScaffold($this->salidas, 'ingerir', $this->origen, '--slug=tienda', '--autorizacion='.$this->autorizacion, '--json');
    $salida = json_decode($p->getOutput(), true);

    expect($p->getExitCode())->toBe(1)
        ->and([$salida['estado'], $salida['motivo']])->toBe(['bloqueado_licencia', 'licencia_copyleft']);
});

it('sin --json dice el estado y el motivo en una línea', function (): void {
    $p = ingScaffold($this->salidas, 'ingerir', $this->origen, '--slug=tienda');

    expect($p->getExitCode())->toBe(1)
        ->and($p->getOutput().$p->getErrorOutput())->toContain('bloqueado')->toContain('sin_autorizacion');
});

it('rechaza usos que no admite, sin escribir nada', function (array $args, string $mensaje): void {
    $args = array_map(fn (string $a): string => str_replace(['{origen}', '{salidas}'], [$this->origen, $this->salidas], $a), $args);
    $p = ingScaffold($this->salidas, ...$args);

    expect($p->getExitCode())->toBe(1)
        ->and($p->getErrorOutput().$p->getOutput())->toContain($mensaje)
        ->and(is_dir($this->salidas.'/tienda'))->toBeFalse();
})->with([
    'otra etapa' => [['extraer', '{origen}', '--slug=tienda'], 'Etapa no disponible todavía'],
    'una URL' => [['ingerir', 'https://github.com/alguien/algo', '--slug=tienda'], 'Origen no permitido todavía'],
    'un directorio que no existe' => [['ingerir', '{origen}-no', '--slug=tienda'], 'Origen no permitido todavía'],
    'sin slug' => [['ingerir', '{origen}'], '--slug'],
    'slug con ruta' => [['ingerir', '{origen}', '--slug=../tienda'], '--slug'],
    'autorización que no existe' => [['ingerir', '{origen}', '--slug=tienda', '--autorizacion={salidas}/no-hay.json'], '--autorizacion'],
]);
```

Test `tests/Generador/Traductor/Ingesta/IngestaNoEjecutaNiSaleALaRedTest.php` (completo):

```php
<?php

declare(strict_types=1);

use Symfony\Component\Finder\Finder;

it('la ingesta no ejecuta procesos ni abre red', function (): void {
    $prohibido = '/\b(exec|shell_exec|system|passthru|proc_open|popen|pcntl_exec|curl_init|curl_exec|fsockopen|stream_socket_client|eval|include|include_once|require|require_once)\s*\(|`|Symfony\\\\Component\\\\Process|GuzzleHttp|Illuminate\\\\Support\\\\Facades\\\\Http|https?:\/\//';
    $archivos = iterator_to_array(Finder::create()->files()->name('*.php')->in(base_path('generador/Traductor/Ingesta')), false);

    expect($archivos)->not->toBeEmpty();
    foreach ($archivos as $archivo) {
        expect(preg_match($prohibido, $archivo->getContents()))->toBe(0, $archivo->getRelativePathname());
    }
});

it('el comando traducir tampoco ejecuta procesos ni abre red', function (): void {
    $codigo = (string) file_get_contents(base_path('generador/Consola/ComandoTraducir.php'));

    expect(preg_match('/\b(exec|shell_exec|system|passthru|proc_open|popen|curl_init|fsockopen|eval)\s*\(|`|Symfony\\\\Component\\\\Process|GuzzleHttp/', $codigo))->toBe(0);
});
```

Nota para el constructor: por el primer test, los archivos de `generador/Traductor/Ingesta/` no pueden contener
acentos graves (ni en comentarios) ni URLs.

Documentación: `docs/traductor/ingesta.md` nuevo (qué comprueba cada regla de la compuerta, la tabla de licencias,
los límites declarados de los puntos 1 y 2, un ejemplo de `autorizacion.json` con datos ficticios y cómo calcular
`texto_sha256`), y en `docs/traductor/README.md` se corrige la línea 7 («El comando `scaffold traducir` aún no
existe») para decir que existe solo la etapa `ingerir`, con enlace a `ingesta.md`.

Comando, con tarea 3:
`~/bin/carga-segura tr-ing-3 -- php vendor/bin/pest tests/Generador/Traductor/Ingesta`

Commit: `feat(traductor): scaffold traducir ingerir bloquea sin autorización o con licencia incompatible`.

## Tarea 4 — Cierre

Con tarea 4, uno a la vez:

1. `~/bin/carga-segura tr-ing-4 -- php vendor/bin/pest --testsuite=Generador`
2. `~/bin/carga-segura tr-ing-4 -- ./vendor/bin/phpstan analyse --memory-limit=2G`
3. `~/bin/carga-segura tr-ing-4 -- ./vendor/bin/pint --test`
4. `~/bin/carga-segura tr-ing-4 -- red-team-fuzzer .`
5. `~/bin/carga-segura tr-ing-4 -- universal-pattern-detector --with-semgrep .`
6. `! grep -nE "CARGA_(MAX|MIN)_[A-Z_]*=[0-9]" .superpowers/minimax/traductor-ingesta/verificacion.txt`
7. `git log --format=%B "$(cat .superpowers/minimax/traductor-ingesta/base-carril.txt)"..HEAD | grep -ciE "co-authored|claude|generated with" | grep -qx 0 && echo sin-atribucion`
8. `git diff --name-only "$(cat .superpowers/minimax/traductor-ingesta/base-carril.txt)"..HEAD | grep -vE "^(generador/Traductor/Ingesta/|generador/Consola/ComandoTraducir\.php$|generador/Consola/Aplicacion\.php$|tests/Generador/Traductor/Ingesta/|docs/traductor/|\.superpowers/)" | grep -c . | grep -qx 0 && echo dentro-del-alcance`
9. `git status --porcelain -- generador tests docs data-py`

`$D/base-carril.txt` ya existe (lo dejó el arquitecto). Un hallazgo ALTO de los escáneres se corrige; si es un
falso positivo se explica en `$D/reporte.md` y se deja `$D/bloqueo.md`.

`$D/reporte.md`: qué quedó, commits, salida de cada comando del cierre, desviaciones y límites.

## Tarea 3 (ampliación, ronda 2) — Los cinco ítems de la revisión 1 (Codex), todos aceptados

1. **Enlaces en componentes intermedios (seguridad).** `CommitDelOrigen` solo comprobaba el archivo final. Nueva
   regla: `.git`, `.git/HEAD`, **cada componente** de `.git/<ref>` (p. ej. `.git/refs`, `.git/refs/heads`) y
   `.git/packed-refs` se rechazan si son enlaces simbólicos. En
   `tests/Generador/Traductor/Ingesta/CommitDelOrigenTest.php` se añaden estos brazos al `match` de `ingRomper` y
   sus cuatro nombres al final del dataset:
   ```php
        '.git es un enlace' => [rename($dir.'/.git', $fuera.'/git'), symlink($fuera.'/git', $dir.'/.git')],
        'refs es un enlace' => [rename($dir.'/.git/refs', $fuera.'/refs'), symlink($fuera.'/refs', $dir.'/.git/refs')],
        'refs/heads es un enlace' => [rename($dir.'/.git/refs/heads', $fuera.'/heads'), symlink($fuera.'/heads', $dir.'/.git/refs/heads')],
        'packed-refs es un enlace' => [unlink($dir.'/.git/refs/heads/main'), file_put_contents($fuera.'/packed', ING_COMMIT." refs/heads/main\n"), symlink($fuera.'/packed', $dir.'/.git/packed-refs')],
   ```
2. **`--autorizacion` es un archivo regular, no un enlace.** El plan lo decía y el constructor lo relajó: se
   rechaza con `ErrorDeUso` si `is_link`. Test nuevo al final de `ComandoTraducirIngerirTest.php`:
   ```php
   it('rechaza una autorización que es un enlace simbólico', function (): void {
       symlink($this->autorizacion, $this->salidas.'/enlace.json');
       $p = ingScaffold($this->salidas, 'ingerir', $this->origen, '--slug=tienda', '--autorizacion='.$this->salidas.'/enlace.json');

       expect($p->getExitCode())->toBe(1)
           ->and($p->getErrorOutput().$p->getOutput())->toContain('--autorizacion')
           ->and(is_dir($this->salidas.'/tienda'))->toBeFalse();
   });
   ```
3. **El test de arquitectura cubre también el comando y se prueba a sí mismo.**
   `tests/Generador/Traductor/Ingesta/IngestaNoEjecutaNiSaleALaRedTest.php` se **sustituye entero** por:
   ```php
   <?php

   declare(strict_types=1);

   use Symfony\Component\Finder\Finder;

   function ingProhibido(): string
   {
       return '/\b(exec|shell_exec|system|passthru|proc_open|popen|pcntl_exec|curl_[a-z_]+|fsockopen|pfsockopen|stream_socket_client|socket_create|eval|include|include_once|require|require_once)\s*\(|`|Symfony\\\\Component\\\\Process|Symfony\\\\Component\\\\HttpClient|GuzzleHttp|Illuminate\\\\Support\\\\Facades\\\\Http|Illuminate\\\\Http\\\\Client|https?:\/\/|ftp:\/\/|ssh2?:\/\/|php:\/\//';
   }

   it('la ingesta y su comando no ejecutan procesos ni abren red', function (): void {
       $archivos = iterator_to_array(Finder::create()->files()->name('*.php')->in(base_path('generador/Traductor/Ingesta')), false);
       expect($archivos)->not->toBeEmpty();
       $codigos = ['ComandoTraducir.php' => (string) file_get_contents(base_path('generador/Consola/ComandoTraducir.php'))];
       foreach ($archivos as $archivo) {
           $codigos[$archivo->getRelativePathname()] = $archivo->getContents();
       }

       foreach ($codigos as $nombre => $codigo) {
           expect(preg_match(ingProhibido(), $codigo))->toBe(0, $nombre);
       }
   });

   it('el patrón detecta cada forma prohibida', function (string $codigo): void {
       expect(preg_match(ingProhibido(), $codigo))->toBe(1);
   })->with([
       ["exec('ls');"],
       ['shell_exec($x);'],
       ['system ($x);'],
       ['passthru($x);'],
       ['proc_open($a, $b, $c);'],
       ['popen($a, "r");'],
       ['curl_init();'],
       ['curl_exec($c);'],
       ['curl_multi_exec($m, $n);'],
       ["fsockopen('h', 80);"],
       ["stream_socket_client('tcp://h:80');"],
       ["file_get_contents('https://ejemplo.cl');"],
       ["fopen('http://ejemplo.cl', 'r');"],
       ["fopen('php://input', 'r');"],
       ['new \GuzzleHttp\Client;'],
       ['use Symfony\Component\Process\Process;'],
       ['use Symfony\Component\HttpClient\HttpClient;'],
       ['use Illuminate\Support\Facades\Http;'],
       ['$x = `ls`;'],
       ['eval($x);'],
       ['include($x);'],
       ['require_once($x);'],
   ]);

   it('el patrón no marca el código normal de la ingesta', function (string $codigo): void {
       expect(preg_match(ingProhibido(), $codigo))->toBe(0);
   })->with([
       ['$r = $this->evaluar($directorio, $json);'],
       ['file_get_contents($ruta, false, null, 0, 65536);'],
       ['use Symfony\Component\Console\Command\Command;'],
       ['$sistema = is_file($ruta) && ! is_link($ruta);'],
   ]);
   ```
   Si el código actual de la ingesta o del comando casa con el patrón nuevo (por ejemplo `php://stderr`), se
   cambia el código, no el patrón.
4. **El informe se escribe también cuando no se puede leer el commit.** Test nuevo en
   `ComandoTraducirIngerirTest.php`:
   ```php
   it('si no puede leer el commit bloquea y aun así escribe el informe', function (): void {
       ingBorrar($this->origen.'/.git');
       $p = ingScaffold($this->salidas, 'ingerir', $this->origen, '--slug=tienda', '--autorizacion='.$this->autorizacion, '--json');
       $informe = json_decode((string) file_get_contents($this->informe), true);

       expect($p->getExitCode())->toBe(1)
           ->and([$informe['estado'], $informe['motivo'], $informe['origen']['commit'], $informe['licencia']['spdx']])
           ->toBe(['bloqueado', 'commit_no_legible', null, 'MIT']);
   });
   ```
5. **Serialización canónica y raíz predeterminada.** Tests nuevos en `ComandoTraducirIngerirTest.php`:
   ```php
   it('serializa el informe con las claves en orden, sangrado y un salto de línea final', function (): void {
       ingScaffold($this->salidas, 'ingerir', $this->origen, '--slug=tienda', '--autorizacion='.$this->autorizacion);

       expect(file_get_contents($this->informe))->toBe(json_encode([
           'formato' => 'informe-ingesta-v1',
           'slug' => 'tienda',
           'estado' => 'listo',
           'motivo' => null,
           'origen' => ['tipo' => 'directorio', 'ruta' => realpath($this->origen), 'commit' => ING_COMMIT],
           'licencia' => ['clase' => 'permisiva', 'spdx' => 'MIT', 'hallazgos' => [['fuente' => 'LICENSE', 'valor' => 'MIT', 'clase' => 'permisiva']]],
           'autorizacion_sha256' => hash_file('sha256', $this->autorizacion),
       ], JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_THROW_ON_ERROR)."\n");
   });

   it('sin la variable de entorno escribe bajo traducciones/ del scaffold', function (): void {
       $slug = 'zz_prueba_'.bin2hex(random_bytes(4));
       $destino = base_path('traducciones/'.$slug);
       $p = new Process([PHP_BINARY, base_path('bin/scaffold'), 'traducir', 'ingerir', $this->origen, '--slug='.$slug, '--autorizacion='.$this->autorizacion, '--json'], base_path(), ['SCAFFOLD_TRADUCCIONES_DIR' => false], null, 300);
       try {
           $p->run();
           $salida = json_decode($p->getOutput(), true);

           expect($p->getExitCode())->toBe(0, $p->getErrorOutput().$p->getOutput())
               ->and($salida['informe'])->toBe($destino.'/ingesta/salida/informe-ingesta.json')
               ->and(is_file($destino.'/ingesta/salida/informe-ingesta.json'))->toBeTrue();
       } finally {
           ingBorrar($destino);
       }
   });
   ```

Además: el `.env` que el constructor copió al worktree en la ronda 1 se borra (`rm .env`, sin leerlo) y no se vuelve
a crear; los avisos de Pest por su ausencia se toleran. `docs/traductor/ingesta.md` recoge las reglas 1 y 2.

Orden: rojo con tarea 3 (`~/bin/carga-segura tr-ing-3 -- php vendor/bin/pest tests/Generador/Traductor/Ingesta`,
tras copiar los tests y antes de tocar el código), verde con el mismo comando, y todo el cierre de la tarea 4 letra
por letra. Si un test nuevo no puede pasar sin cambiar otro test del plan: `$D/bloqueo.md`.

Commit: `fix(traductor): la ingesta rechaza enlaces simbólicos intermedios y prueba su prohibición de red`.
`verificacion.txt` no se edita. Prohibido `CARGA_MAX_*`. Sin push.

## Tarea 3 (ampliación, ronda 3) — Los datos del test de arquitectura no deben parecer llamadas

Defecto del plan (del arquitecto), señalado por el constructor en `bloqueo.md` (archivado como
`bloqueo-resuelto-ronda2.md`): las cadenas de ejemplo del dataset «el patrón detecta cada forma prohibida» hacen
que `red-team-fuzzer` marque 5 ALTO (`EXEC_VARIABLE`). Son datos, no llamadas, pero el escáner no distingue. Se
escriben partidas, con el mismo valor en tiempo de ejecución (sondeado: el escáner da 0 hallazgos con esta forma).

En `tests/Generador/Traductor/Ingesta/IngestaNoEjecutaNiSaleALaRedTest.php`, las entradas del dataset
«el patrón detecta cada forma prohibida» que son llamadas a función pasan a escribirse con el nombre separado del
paréntesis por una concatenación. Las catorce primeras y las tres últimas quedan así (las demás no cambian):

```php
    ['exec'."('ls');"],
    ['shell_exec'.'($x);'],
    ['system'.' ($x);'],
    ['passthru'.'($x);'],
    ['proc_open'.'($a, $b, $c);'],
    ['popen'.'($a, "r");'],
    ['curl_init'.'();'],
    ['curl_exec'.'($c);'],
    ['curl_multi_exec'.'($m, $n);'],
    ['fsockopen'."('h', 80);"],
    ['stream_socket_client'."('tcp://h:80');"],
    ['file_get_contents'."('https://ejemplo.cl');"],
    ['fopen'."('http://ejemplo.cl', 'r');"],
    ['fopen'."('php://input', 'r');"],
```

```php
    ['eval'.'($x);'],
    ['include'.'($x);'],
    ['require_once'.'($x);'],
```

Nada más cambia: ni el patrón, ni las aserciones, ni el número de casos (22). No se toca código de producción.

Con tarea 3: `~/bin/carga-segura tr-ing-3 -- php vendor/bin/pest tests/Generador/Traductor/Ingesta`. Con tarea 4,
letra por letra: `~/bin/carga-segura tr-ing-4 -- red-team-fuzzer .`, `~/bin/carga-segura tr-ing-4 -- ./vendor/bin/pint --test`
y los chequeos 6 a 9 del cierre. Si el escáner sigue marcando algún ALTO: `$D/bloqueo.md` con la salida literal.

Commit: `test(traductor): los ejemplos del test de arquitectura de la ingesta no parecen llamadas`.
`verificacion.txt` no se edita. Prohibido `CARGA_MAX_*`. Sin push.

## Tarea 3 (ampliación, ronda 4) — Ninguna ruta con esquema llega a una función de archivos (revisión 2, Codex)

La revisión 2 señala, con razón, que `ComandoTraducir` llama a `is_dir()`/`is_file()` sobre lo que escribe el
usuario antes de descartar `http://`, `ftp://`, `phar://`, `php://` o `data:`: en PHP esas funciones pasan por los
envoltorios de flujo, así que un «origen» puede abrir red o leer otra cosa. Se acepta.

Regla nueva. Clase `Generador\Traductor\Ingesta\RutaLocal` con `public static function es(string $ruta): bool`:
verdadero solo si la ruta no es vacía, no contiene el byte NUL y **no** casa con `/\A[A-Za-z][A-Za-z0-9+.-]+:/`
(un esquema de dos o más caracteres seguido de dos puntos). Límite declarado: un directorio local cuyo nombre
empiece así (`ab:c`) se rechaza; se puede pasar como `./ab:c`.

Dónde se aplica, siempre **antes** de cualquier función de archivos (`is_dir`, `is_file`, `is_link`, `realpath`,
`file_get_contents`, `scandir`, `filesize`…):

- `ComandoTraducir`: `origen` no local → el mismo `ErrorDeUso` «Origen no permitido todavía: solo un directorio
  local.»; `--autorizacion` no local → el `ErrorDeUso` de `--autorizacion`.
- `DetectorDeLicencia::detectar`, `CommitDelOrigen::leer` y `CompuertaDeIngesta::evaluar`: `$directorio` no local →
  lanzan `ErrorDeIngesta` con código `ruta_no_local` (en `evaluar` es anterior a la regla 1 y no devuelve resultado).
- `CompuertaDeIngesta`, regla 5: si `origen.ruta` de la autorización no es local, el motivo es
  `autorizacion_de_otro_origen` sin tocar el sistema de archivos.

Test nuevo `tests/Generador/Traductor/Ingesta/RutaLocalTest.php` (completo):

```php
<?php

declare(strict_types=1);

use Generador\Consola\Aplicacion;
use Generador\Consola\ComandoTraducir;
use Generador\Traductor\Contratos\ValidadorDeContratos;
use Generador\Traductor\Ingesta\CommitDelOrigen;
use Generador\Traductor\Ingesta\CompuertaDeIngesta;
use Generador\Traductor\Ingesta\DetectorDeLicencia;
use Generador\Traductor\Ingesta\ErrorDeIngesta;
use Generador\Traductor\Ingesta\RutaLocal;
use Symfony\Component\Console\Tester\CommandTester;

require_once __DIR__.'/apoyo.php';

/** Envoltorio de flujo que solo cuenta cuántas veces lo invocan. */
final class IngTrampa
{
    public static int $llamadas = 0;

    /** @var resource|null */
    public $context;

    /**
     * @return array<int|string, int>|false
     */
    public function url_stat(string $ruta, int $banderas): array|false
    {
        self::$llamadas++;

        return false;
    }

    public function stream_open(string $ruta, string $modo, int $opciones, ?string &$abierta): bool
    {
        self::$llamadas++;

        return false;
    }

    public function dir_opendir(string $ruta, int $opciones): bool
    {
        self::$llamadas++;

        return false;
    }
}

beforeEach(function (): void {
    if (! in_array('ingtrampa', stream_get_wrappers(), true)) {
        stream_wrapper_register('ingtrampa', IngTrampa::class);
    }
    IngTrampa::$llamadas = 0;
});

it('distingue una ruta local de una con esquema', function (string $ruta, bool $local): void {
    expect(RutaLocal::es($ruta))->toBe($local);
})->with([
    ['/tmp/origen', true],
    ['relativa/ruta', true],
    ['./ab:c', true],
    ['c:', true],
    ['/tmp/con espacios y ñ', true],
    ['', false],
    ["/tmp/a\0b", false],
    ['http://127.0.0.1/x', false],
    ['https://ejemplo.cl', false],
    ['ftp://ejemplo.cl/x', false],
    ['phar:///tmp/a.phar', false],
    ['php://stdin', false],
    ['data:text/plain,hola', false],
    ['file:///etc', false],
    ['FILE:///etc', false],
    ['glob://*', false],
    ['compress.zlib:///tmp/a', false],
    ['ingtrampa://x', false],
    ['ab:c', false],
]);

it('la trampa cuenta de verdad cuando alguien la toca', function (): void {
    expect(@is_dir('ingtrampa://x'))->toBeFalse()
        ->and(IngTrampa::$llamadas)->toBeGreaterThan(0);
});

it('la ingesta no invoca ningún envoltorio con un directorio que trae esquema', function (string $pieza): void {
    $llamar = match ($pieza) {
        'detector' => fn () => (new DetectorDeLicencia)->detectar('ingtrampa://x'),
        'commit' => fn () => CommitDelOrigen::leer('ingtrampa://x'),
        'compuerta' => fn () => (new CompuertaDeIngesta(ValidadorDeContratos::delScaffold(base_path())))->evaluar('ingtrampa://x', null),
    };

    expect($llamar)->toThrow(function (ErrorDeIngesta $e): void {
        expect($e->codigo)->toBe('ruta_no_local');
    });
    expect(IngTrampa::$llamadas)->toBe(0);
})->with(['detector', 'commit', 'compuerta']);

it('una autorización cuya ruta trae esquema es de otro origen, sin invocar el envoltorio', function (): void {
    $dir = ingOrigen();
    try {
        $r = (new CompuertaDeIngesta(ValidadorDeContratos::delScaffold(base_path())))
            ->evaluar($dir, ingAutorizacion('ingtrampa://x', ING_COMMIT, ['spdx' => null, 'estado' => 'ausente_con_titularidad']));

        expect([$r->estado, $r->motivo])->toBe(['bloqueado', 'autorizacion_de_otro_origen'])
            ->and(IngTrampa::$llamadas)->toBe(0);
    } finally {
        ingBorrar($dir);
    }
});

it('el comando rechaza un origen o una autorización con esquema sin invocar el envoltorio', function (array $entrada, string $mensaje): void {
    $dir = ingOrigen();
    $salidas = sys_get_temp_dir().'/traducciones-'.bin2hex(random_bytes(6));
    mkdir($salidas);
    putenv('SCAFFOLD_TRADUCCIONES_DIR='.$salidas);
    try {
        $entrada = array_map(fn (string $v): string => str_replace('{origen}', $dir, $v), $entrada);
        $probador = new CommandTester(new ComandoTraducir(new Aplicacion(base_path())));
        $codigo = $probador->execute(['etapa' => 'ingerir', '--slug' => 'tienda', ...$entrada], ['capture_stderr_separately' => false]);

        expect($codigo)->toBe(1)
            ->and($probador->getDisplay())->toContain($mensaje)
            ->and(IngTrampa::$llamadas)->toBe(0)
            ->and(is_dir($salidas.'/tienda'))->toBeFalse();
    } finally {
        putenv('SCAFFOLD_TRADUCCIONES_DIR');
        ingBorrar($dir, $salidas);
    }
})->with([
    'origen con el envoltorio de prueba' => [['origen' => 'ingtrampa://x'], 'Origen no permitido todavía'],
    'origen http' => [['origen' => 'http://127.0.0.1:9/x'], 'Origen no permitido todavía'],
    'origen phar' => [['origen' => 'phar:///tmp/no-existe.phar'], 'Origen no permitido todavía'],
    'origen php' => [['origen' => 'php://stdin'], 'Origen no permitido todavía'],
    'autorización con el envoltorio de prueba' => [['origen' => '{origen}', '--autorizacion' => 'ingtrampa://x'], '--autorizacion'],
    'autorización php' => [['origen' => '{origen}', '--autorizacion' => 'php://stdin'], '--autorizacion'],
    'autorización data' => [['origen' => '{origen}', '--autorizacion' => 'data:application/json,{}'], '--autorizacion'],
]);
```

Notas para el constructor:

- `RutaLocalTest.php` contiene cadenas con `://`, pero el test de arquitectura solo mira `generador/`: el código de
  `RutaLocal` no puede contener `://` ni URLs (se escribe la expresión regular de arriba, que no los lleva).
- Si `CommandTester` no muestra el error porque el comando escribe en la salida de errores de otra forma, se
  ajusta **solo** la manera de capturar la salida en el test (p. ej. `getErrorOutput()` con
  `capture_stderr_separately => true`), sin cambiar las aserciones.
- `docs/traductor/ingesta.md` recoge la regla y su límite.

Orden: rojo con tarea 3 (`~/bin/carga-segura tr-ing-3 -- php vendor/bin/pest tests/Generador/Traductor/Ingesta`,
tras copiar el test y antes de tocar el código), verde con el mismo comando, y **todo** el cierre de la tarea 4
letra por letra (los nueve comandos, PHPStan incluido).

Commit: `fix(traductor): la ingesta rechaza rutas con esquema antes de tocar el sistema de archivos`.
`verificacion.txt` no se edita. Prohibido `CARGA_MAX_*`. Sin push.

## Tarea 3 (ampliación, ronda 5) — La raíz de salidas también debe ser local (revisión 3, Codex)

La revisión 3 señala que `SCAFFOLD_TRADUCCIONES_DIR` llega a `is_dir()`/`mkdir()` sin pasar por `RutaLocal`. La
variable la pone el operador, pero la regla de la ronda 4 es «ninguna ruta con esquema llega a una función de
archivos»: se acepta. En `ComandoTraducir`, si la raíz de salidas (venga de la variable o de la raíz del scaffold)
no cumple `RutaLocal::es`, se lanza `ErrorDeUso` con un mensaje que nombra `SCAFFOLD_TRADUCCIONES_DIR`, antes de
cualquier función de archivos y antes de evaluar el origen.

Test nuevo al final de `tests/Generador/Traductor/Ingesta/RutaLocalTest.php` (misma forma de capturar la salida que
el test anterior del archivo, tal como quedó en la ronda 4):

```php
it('el comando rechaza una raíz de salidas con esquema sin invocar el envoltorio', function (): void {
    $dir = ingOrigen();
    putenv('SCAFFOLD_TRADUCCIONES_DIR=ingtrampa://salidas');
    try {
        $probador = new CommandTester(new ComandoTraducir(new Aplicacion(base_path())));
        $codigo = $probador->execute(['etapa' => 'ingerir', '--slug' => 'tienda', 'origen' => $dir], ['capture_stderr_separately' => false]);

        expect($codigo)->toBe(1)
            ->and($probador->getDisplay())->toContain('SCAFFOLD_TRADUCCIONES_DIR')
            ->and(IngTrampa::$llamadas)->toBe(0);
    } finally {
        putenv('SCAFFOLD_TRADUCCIONES_DIR');
        ingBorrar($dir);
    }
});
```

`docs/traductor/ingesta.md` añade una línea. Orden: rojo con tarea 3
(`~/bin/carga-segura tr-ing-3 -- php vendor/bin/pest tests/Generador/Traductor/Ingesta`), verde con el mismo
comando, y todo el cierre de la tarea 4 letra por letra (los nueve comandos).

Commit: `fix(traductor): la raíz de salidas de la ingesta también debe ser una ruta local`.
`verificacion.txt` no se edita. Prohibido `CARGA_MAX_*`. Sin push.

## Tarea 1 (ampliación, ronda 6) — `license = { file = … }` solo en su forma completa (revisión 4, Codex)

La revisión 4 señala que el detector da por «sin hallazgo» cualquier línea de `pyproject.toml` que empiece por
`license = { file =`, aunque traiga más campos o esté incompleta; así una forma rara podría esconder una licencia.
Se acepta. Regla: una línea `license =` de `pyproject.toml` no produce hallazgo **solo** si casa entera con
`^\s*license\s*=\s*\{\s*file\s*=\s*"[^"]*"\s*\}\s*$`. Las otras dos formas reconocidas siguen igual y también se
exigen enteras (`license = "X"` y `license = { text = "X" }`, sin nada más en la línea). Cualquier otra línea
`license =` (campos adicionales, forma incompleta, comentario al final) → hallazgo `forma no reconocida`,
desconocida. Límite declarado en `docs/traductor/ingesta.md`: una línea válida con comentario al final se toma
como desconocida (falla hacia el lado seguro).

En `tests/Generador/Traductor/Ingesta/DetectorDeLicenciaTest.php` se añaden al final del primer dataset:

```php
    'pyproject con archivo y texto' => [['pyproject.toml' => "[project]\nlicense = { file = \"LICENSE\", text = \"MIT\" }\n"], 'desconocida', null],
    'pyproject con archivo incompleto' => [['pyproject.toml' => "[project]\nlicense = { file = \n"], 'desconocida', null],
    'pyproject con texto y algo más' => [['pyproject.toml' => "[project]\nlicense = { text = \"MIT\", file = \"GPL.txt\" }\n"], 'desconocida', null],
    'pyproject con comentario al final' => [['pyproject.toml' => "[project]\nlicense = \"MIT\" # la de siempre\n"], 'desconocida', null],
```

Orden: rojo con tarea 1
(`~/bin/carga-segura tr-ing-1 -- php vendor/bin/pest tests/Generador/Traductor/Ingesta/DetectorDeLicenciaTest.php tests/Generador/Traductor/Ingesta/CommitDelOrigenTest.php`),
verde con el mismo comando, luego la tarea 3 (`~/bin/carga-segura tr-ing-3 -- php vendor/bin/pest tests/Generador/Traductor/Ingesta`)
y todo el cierre de la tarea 4 letra por letra (los nueve comandos). Si alguno de los cuatro casos ya pasa en el
rojo, se anota en `reporte.md`; basta con que falle al menos uno.

Commit: `fix(traductor): el detector solo ignora license = { file } en su forma completa`.
`verificacion.txt` no se edita. Prohibido `CARGA_MAX_*`. Sin push.

## Fuera de alcance

- Encadenar `ingerir` con `traducir-leer`, `traducir-observar` y los emisores; integrar los emisores en el
  manifiesto y en `module verify`; `informe-traduccion-v1`; modo por lotes. Otro carril.
- Orígenes remotos (clon endurecido de GitHub) y dominios (E5).
- El flujo para **crear** la autorización y el texto de la declaración de titularidad: lo confirma César.
- Que `hefesto-data traducir-leer` se niegue a leer sin un informe de ingesta en `listo`: lo hará el orquestador.
- Escribir nada en los repositorios de origen.

PLAN_LISTO
