# Plan R1 `req-contrato`: contrato TypeSpec del módulo requerimientos + `schema:compile` / `schema:verify`

Repo: hefesto-scaffold · Worktree: `/home/cesar/ai-worktrees/hefesto-req-contrato` · Rama `feature/req-contrato`
(base `feature/sm-contrato` 85a1d00 + spec 184e374). Spec: `docs/superpowers/specs/2026-11-26-modulo-requerimientos-design.md`
(secciones «Máquina de estados» y carril R1). Arquitecto: Opus 5.5. Constructor: sonnet headless.

## Diagnóstico

- La librería `@statemachine` ya existe: `schemas/typespec/statemachine/lib/main.tsp:29` (`extern dec statemachine`),
  emisor en `schemas/typespec/statemachine/src/index.js`, reglas puras en `schemas/typespec/statemachine/src/machine.js:9`
  (`normalizeMachine`) y `:34` (`validateMachine`). El emisor escribe `<Modelo>.machine.json` en `emitter-output-dir`
  (`schemas/typespec/test/remate-cierre.test.js:18-24` muestra la llamada exacta a `compile(NodeHost, …)`).
- Un contrato inválido produce diagnósticos del decorador con código `@hefesto/typespec-statemachine/<regla>`
  (comprobado: `initial` fuera de `states` → `@hefesto/typespec-statemachine/initial-not-in-states`) y no emite nada.
- JSON Schema del formato: `schemas/statemachine/statemachine.schema.json` (Ajv 2020, `strict: true`, como en
  `schemas/typespec/test/statemachine-schema.test.js:11`). `ajv` 8.20.0 y `@typespec/compiler` 1.18.0 ya están en
  `schemas/typespec/package.json:10-13`.
- Semántica de `validate_transition` (orden de errores, guardas): `docs/superpowers/specs/2026-11-26-cierres-aceleracion-design.md:58-83`.
- No existe `schemas/modulos/` ni ningún comando `schema:*`. Los comandos del CLI son clases Symfony Console en
  `generador/Consola/`, registradas en `generador/Consola/Aplicacion.php:18-31` con `addCommand`. Patrón con `--json`
  y `Aplicacion` inyectada: `generador/Consola/ComandoArquitecto.php:24-31,54,174-183`. Tests de comandos con
  `CommandTester` y `new Aplicacion(dirname(__DIR__, 3))`: `tests/Generador/Nucleo/ArquitectoTest.php:44`.
- Los tests que ejecutan herramientas usan `seOmitePorHerramientaAusente()` (`tests/Pest.php:58`): omite fuera de CI
  y **falla en CI** si falta la herramienta. Hoy CI no instala `schemas/typespec/node_modules`
  (`.github/workflows/ci.yml` no menciona typespec; el job de Pest ya tiene Node 26 en `ci.yml:97-100`).
- Procesos externos siempre con `Symfony\Component\Process\Process` y argumentos en arreglo, nunca cadena de shell
  (`tests/Generador/LosTestsQueEjecutanHerramientasTest.php:31-38`).
- PHPStan completo tarda más de 10 min en este equipo; se verifica acotado a `generador/Consola` con
  `.superpowers/minimax/req-contrato/phpstan-carril.neon` (incluye `phpstan.neon` y solo apaga
  `reportUnmatchedIgnoredErrors`, que salta al acotar rutas). Comprobado: `[OK] No errors` en 5 s.
- Tests de aceptación **ya commiteados por el arquitecto** antes de sellar (no se editan; si uno está mal, se pide
  re-plan): `schemas/typespec/test/requerimiento.test.js`, `schemas/typespec/test/modulos-cli.test.js`,
  `tests/Generador/Nucleo/ComandoSchemaTest.php` y el fixture `schemas/modulos/fixtures/requerimiento.conformance.json`
  (27 casos; el test los contrasta con un evaluador de referencia que a su vez reproduce los 21 casos oficiales).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son dos comandos que comparten una clase base abstracta con el
  preflight y la invocación del script (herencia simple, dos casos, menos de los 3 que exige la regla); el resto es
  un script Node lineal. Un patrón aquí sería ruido.

## Tarea 1: contrato `schemas/modulos/requerimiento.tsp` y su máquina dorada

Archivos: crear `schemas/modulos/requerimiento.tsp` y `schemas/modulos/requerimiento.machine.json`.

`schemas/modulos/requerimiento.tsp`, contenido **exacto**:

```tsp
// Contrato del módulo `requerimientos` (spec docs/superpowers/specs/2026-11-26-modulo-requerimientos-design.md).
// `./scaffold schema:compile` emite requerimiento.machine.json (hefesto.statemachine/v1) a su lado;
// `./scaffold schema:verify` falla si el .tsp y ese dorado difieren.
// El formato v1 no tiene plazos: `regularizacion_vencida` y `clarificaciones_pendientes` los calcula el
// dominio PHP antes de validar la transición. `op` va entre backticks porque es palabra reservada.
import "../typespec/statemachine";

using Hefesto.StateMachine;

namespace Hefesto.Modulos.Requerimientos;

@statemachine(#{
  field: "estado",
  initial: "borrador",
  states: #[
    "borrador",
    "en_clarificacion",
    "aprobado_solicitante",
    "en_construccion",
    "desplegado_auditado",
    "emergencia_fast_track",
    "regularizacion_vencida"
  ],
  final: #["desplegado_auditado"],
  transitions: #[
    #{
      name: "analizar",
      from: #["borrador"],
      to: "en_clarificacion",
      allowedRoles: #["solicitante", "jefatura"],
      emitEvent: "requerimiento.analizado",
    },
    #{
      name: "aprobar",
      from: #["en_clarificacion"],
      to: "aprobado_solicitante",
      guard: #[#{ field: "clarificaciones_pendientes", `op`: "eq", value: 0 }],
      allowedRoles: #["solicitante", "jefatura"],
      emitEvent: "requerimiento.aprobado",
    },
    #{
      name: "construir",
      from: #["aprobado_solicitante"],
      to: "en_construccion",
      allowedRoles: #["tech_lead", "devsecops"],
      emitEvent: "requerimiento.en_construccion",
    },
    #{
      name: "desplegar",
      from: #["en_construccion"],
      to: "desplegado_auditado",
      guard: #[#{ field: "pr_mergeado", `op`: "eq", value: true }],
      allowedRoles: #["sistema", "devsecops"],
      emitEvent: "requerimiento.desplegado",
    },
    #{
      name: "activar_emergencia",
      from: #["borrador", "en_clarificacion"],
      to: "emergencia_fast_track",
      allowedRoles: #["super_admin", "administrador", "devsecops"],
      requiresStepUpMfa: true,
      auditReasonRequired: true,
      emitEvent: "requerimiento.emergencia_activada",
    },
    #{
      name: "regularizar",
      from: #["emergencia_fast_track"],
      to: "aprobado_solicitante",
      guard: #[#{ field: "regularizacion_vencida", `op`: "eq", value: false }],
      allowedRoles: #["jefatura"],
      emitEvent: "requerimiento.regularizado",
    },
    #{
      name: "vencer",
      from: #["emergencia_fast_track"],
      to: "regularizacion_vencida",
      guard: #[#{ field: "regularizacion_vencida", `op`: "eq", value: true }],
      allowedRoles: #["sistema"],
      emitEvent: "requerimiento.regularizacion_vencida",
    },
    #{
      name: "regularizar_tardio",
      from: #["regularizacion_vencida"],
      to: "aprobado_solicitante",
      allowedRoles: #["jefatura", "administrador"],
      auditReasonRequired: true,
      emitEvent: "requerimiento.regularizado_tardio",
    }
  ],
})
model Requerimiento {
  estado: string;
  clarificaciones_pendientes: int32;
  pr_mergeado: boolean;
  regularizacion_vencida: boolean;
}
```

`schemas/modulos/requerimiento.machine.json`: la salida del emisor pasada por `normalizeMachine` y escrita como
`JSON.stringify(normalizada, null, 2) + "\n"` (en la Tarea 2 la escribe `schema:compile`; en esta tarea generarla con
un `node -e`/script temporal que no se commitea, usando `compile()` como en `remate-cierre.test.js`).

Test (ya commiteado): `schemas/typespec/test/requerimiento.test.js` (6 casos).

Verificación (rojo antes, verde después):
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-contrato 1 'node --test schemas/typespec/test/requerimiento.test.js'`
Salida esperada: `# pass 6` y `# fail 0`.

Criterios: el `.tsp` compila sin diagnósticos; el dorado está normalizado, cumple schema y `validateMachine`; los 27
casos y el evaluador de referencia pasan. No modificar el test ni el fixture.

## Tarea 2: motor `schemas/typespec/scripts/modulos.mjs`

Archivo nuevo: `schemas/typespec/scripts/modulos.mjs` (ESM, sin dependencias nuevas; importa `@typespec/compiler`,
`ajv/dist/2020.js` y `../statemachine/src/machine.js`). Agregar `schemas/.tmp-modulos-*/` a `.gitignore` raíz.

Contrato exacto:

- Uso: `node schemas/typespec/scripts/modulos.mjs <compile|verify> [--modulos <dir>]`. Acción ausente o desconocida,
  o argumento desconocido → stderr `uso: node scripts/modulos.mjs <compile|verify> [--modulos <dir>]` y salida **2**.
  `--modulos` que no es un directorio → stderr `--modulos <ruta>: no es un directorio` y salida **2**.
- Directorio por defecto: `schemas/modulos` (resuelto desde la ubicación del script, no desde `cwd`).
- Recorre los `*.tsp` del directorio (no recursivo), ordenados por nombre. `slug` = nombre sin `.tsp`.
  Si `slug` no cumple `^[a-z][a-z0-9_]*$` → no compila; `status: "error"`, `errors: [{code: "slug-invalido", message}]`.
- Compila cada uno con `compile(NodeHost, archivo, {emit: [<schemas/typespec/statemachine>], options:
  {"@hefesto/typespec-statemachine": {"emitter-output-dir": <tmp>}}})` en un temporal de `os.tmpdir()` que siempre se
  borra (`finally`).
  - Diagnósticos con `severity === "error"` → `status: "error"`, `errors: [{code: d.code, message: d.message}]`.
  - Debe emitirse exactamente un `*.machine.json`; si no → error `{code: "maquinas", message: "se esperaba 1 máquina, hubo N"}`.
  - La máquina emitida se normaliza (`normalizeMachine`), se valida con Ajv 2020 (`strict: true, allErrors: true`)
    contra `schemas/statemachine/statemachine.schema.json` (error `{code: "schema", message}` por cada error de Ajv)
    y con `validateMachine` (cada `{code, message}` tal cual). Cualquier error → `status: "error"` y no se escribe nada.
- `compile`: escribe `<dir>/<slug>.machine.json` = `JSON.stringify(normalizada, null, 2) + "\n"`.
  `status: "written"` si no existía o cambió; `"unchanged"` si el contenido era idéntico (no reescribe).
- `verify`: no escribe nunca. Sin dorado → `"missing"`. Con dorado: `assert.deepStrictEqual`-equivalente entre el JSON
  del dorado y la normalizada → `"ok"`, si no `"drift"`.
- stdout: **un solo** JSON (2 espacios) `{"ok": bool, "command": "schema:compile"|"schema:verify", "modulos": [...]}`,
  cada módulo `{"slug", "tsp": "<slug>.tsp", "dorado": "<slug>.machine.json", "machine": <nombre o null>, "status",
  "errors": []}` en ese orden de claves. `ok` = todos los status en `written|unchanged|ok`. Salida 0 si `ok`, 1 si no.
  Directorio sin `.tsp` → `{"ok": true, "command": …, "modulos": []}` y salida 0.
- Excepción inesperada → stdout `{"ok": false, "command": …, "error": "<mensaje>", "modulos": []}` y salida 1.

Test (ya commiteado): `schemas/typespec/test/modulos-cli.test.js` (8 casos).

Verificación:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-contrato 2 'node --test schemas/typespec/test/modulos-cli.test.js'`
→ `# pass 8`, `# fail 0`. Y la suite completa de contratos:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-contrato 2 'npm --prefix schemas/typespec run test:statemachine'`
→ `# fail 0` (30 casos previos + 14 nuevos = 44).

## Tarea 3: comandos `schema:compile` y `schema:verify`

Archivos nuevos: `generador/Consola/ComandoSchemaBase.php` (abstracta), `generador/Consola/ComandoSchemaCompile.php`,
`generador/Consola/ComandoSchemaVerify.php`. Modificar `generador/Consola/Aplicacion.php` (registrar ambos después
de `ComandoUpgrade`, pasando `$this`).

- `#[AsCommand(name: 'schema:compile', description: 'Compila los contratos TypeSpec de schemas/modulos y escribe sus máquinas doradas')]`
- `#[AsCommand(name: 'schema:verify', description: 'Falla si un contrato de schemas/modulos difiere de su máquina dorada')]`
- Cada hija implementa `protected function accion(): string` (`'compile'` / `'verify'`).
- Base: constructor `__construct(private readonly Aplicacion $aplicacion)`; opciones `--json` (VALUE_NONE, «Solo JSON
  en stdout») y `--modulos` (VALUE_REQUIRED, «Directorio de contratos (por defecto schemas/modulos)»).
- `execute`, en este orden:
  1. Si no existe `<raiz>/schemas/typespec/node_modules/@typespec/compiler` → error
     `Faltan las dependencias de TypeSpec: corre «npm --prefix schemas/typespec ci».`
  2. Si `(new ExecutableFinder)->find('node') === null` → error `Falta node en el PATH: schema:* compila TypeSpec con Node.`
  3. Error de preflight: con `--json` escribe en stdout `{"ok":false,"command":"<nombre>","error":"<mensaje>","modulos":[]}`;
     sin `--json`, `<error>✘ mensaje</error>` en stderr (`ConsoleOutputInterface::getErrorOutput()`, como
     `ComandoArquitecto.php:180`). Devuelve `Command::FAILURE`.
  4. `new Process(['node', <raiz>/schemas/typespec/scripts/modulos.mjs, accion(), …(['--modulos', $dir] si viene)], <raiz>, null, null, 300)`,
     `run()`. Decodifica stdout con `JSON_THROW_ON_ERROR`; si no es un objeto con `ok`, `command` y `modulos` →
     error de preflight `Salida inesperada de modulos.mjs: <stderr recortado a 500 caracteres>`.
     Código de salida 2 del script (uso) → mismo tratamiento de error con el stderr del script.
  5. `--json`: reimprime el objeto decodificado con `JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE`.
     Sin `--json` (todo a stdout): por módulo `✔ <slug>: <status>` si el status es `written|unchanged|ok`, si no
     `✘ <slug>: <status>` y debajo `    <code>: <message>` por error; sin módulos `No hay contratos en <dir>`; última
     línea `<N> módulo(s): todo en orden` si `ok`, o `<N> módulo(s): hay contratos con problemas`.
  6. Devuelve `Command::SUCCESS` si `ok` es `true` y el proceso salió 0; si no `Command::FAILURE`.
- Sin `exec`, `shell_exec`, `passthru` ni `system`. Tipos estrictos y PHPDoc de arrays para PHPStan nivel 8.

Test (ya commiteado): `tests/Generador/Nucleo/ComandoSchemaTest.php` (8 casos).

Verificación:
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-contrato 3 './vendor/bin/pest tests/Generador/Nucleo/ComandoSchemaTest.php'`
  → `Tests: 8 passed` (ninguno omitido: node y node_modules están en el worktree).
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-contrato 3 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress -c .superpowers/minimax/req-contrato/phpstan-carril.neon generador/Consola'` → `[OK] No errors`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-contrato 3 './vendor/bin/pint --test generador/Consola tests/Generador/Nucleo/ComandoSchemaTest.php'` → `"result":"passed"`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-contrato 3 './scaffold schema:verify --json'` → salida 0, `"ok": true`.

## Tarea 4: CI instala las dependencias de TypeSpec y corre sus tests

Archivo: `.github/workflows/ci.yml`, job que corre Pest (el que tiene «Setup Node (lo necesita ComandoNewTest.php…)»,
`ci.yml:97-100`). Agregar, **inmediatamente después** de ese paso, dos pasos:

```yaml
      # `schema:compile` / `schema:verify` (tests/Generador/Nucleo/ComandoSchemaTest.php) compilan TypeSpec con
      # Node: sin estas dependencias esos tests fallan en CI (seOmitePorHerramientaAusente no omite en CI).
      - name: Dependencias de los contratos TypeSpec
        run: npm --prefix schemas/typespec ci --no-audit --no-fund

      - name: Tests de los contratos TypeSpec (máquinas de estado y módulos)
        run: npm --prefix schemas/typespec run test:statemachine
```

Sin otros cambios al workflow (zona sensible: CI).

Verificación:
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-contrato 4 './vendor/bin/pest tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php'` → todos pasan.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-contrato 4 'python3 -c "import yaml,sys; yaml.safe_load(open(\".github/workflows/ci.yml\")); print(\"yaml-ok\")"'` → `yaml-ok`.

## Verificación final

- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-contrato final 'npm --prefix schemas/typespec run test:statemachine'` → `# fail 0`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-contrato final './vendor/bin/pest tests/Generador --exclude-group=lento'` → sin fallos (hoy: 0 fallos, 563 warnings preexistentes).
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-contrato final 'red-team-fuzzer .'` y
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-contrato final 'universal-pattern-detector --with-semgrep .'` → salida 0.
- Un commit local por tarea con `git commit --only -- <rutas>`, mensajes en español, **sin** líneas
  `Co-Authored-By` ni atribución a IA. Sin push ni PR. `git status` limpio al terminar (salvo `.superpowers/`).

## Fuera de alcance

- Decoradores `@modulo/@ui/@table/@flow/@validation/@security` (los publica el carril `md-contrato` de otra sesión;
  se agregarán al `.tsp` en una tarea de seguimiento).
- Validador PHP/Rust de transiciones (carriles `sm-php`, `sm-rust`); ejecutar los 27 casos en Rust/PHP.
- Migraciones, modelos y servicios del módulo (carril R2), MCP `hefesto_check_tsp`/`hefesto_schema_map`.
- Tocar `schemas/typespec/statemachine/**`, `schemas/statemachine/**`, `package.json`/`package-lock.json` de typespec,
  los tests de aceptación ya commiteados o el fixture de conformidad.
- Push, PR y merge.

PLAN_LISTO
