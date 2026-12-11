# Plan: `scaffold obsidian:sync` — bóveda de Obsidian compilada, determinista e idempotente

Repo: `hefesto-scaffold`, worktree `~/ai-worktrees/hefesto-obsidian-sync`, rama `feature/obsidian-sync` desde `develop` (ef2634b).
Decisiones de César (2026-11-27): base `develop`; obsidian:sync **reemplaza** a `ecosistema-obsidian` (el retiro del timer
lo hace el arquitecto después, fuera de este plan); muni-kit **excluido** de la bóveda; nombre comercial «Hefesto», nunca «KraftDo».

## Diagnóstico

- El CLI es Symfony Console: `generador/Consola/Aplicacion.php:18-25` registra cada comando con `addCommand`. El patrón de un
  comando con `--json` está en `generador/Consola/ComandoInfo.php:16-45` y el contrato JSON de `new` en
  `generador/Consola/ComandoNew.php:237-261` (`ok`, `dry_run`, …, `JSON_PRETTY_PRINT|JSON_UNESCAPED_SLASHES|JSON_UNESCAPED_UNICODE|JSON_THROW_ON_ERROR`).
- Puntos de enganche del hook automático: `ComandoNew::generar` tras `PostGeneracion::correr` (`ComandoNew.php:228`, antes de
  imprimir el JSON de la línea 230) y `ComandoAdd::execute` tras `agregar()` exitoso (`ComandoAdd.php:42-51`).
- Errores de uso: `Generador\Consola\ErrorDeUso` (ya existe). Los tests del generador usan `CommandTester` sobre
  `new Aplicacion(base_path())` (`tests/Generador/Nucleo/ProvisionTest.php:16-22`); `tests/Pest.php:16-18` aplica `Tests\TestCase` a `Generador`.
- PHPStan nivel 8 ya analiza `generador` (`phpstan.neon:30-37`). `generador/` no viaja a los proyectos generados.
- En `develop` NO existen `import`, `module`, `lint` ni `schema:compile` (están en ramas locales sin push): el hook se engancha
  solo a `new` y `add`, y la verificación es PHPStan + Pest, no `scaffold lint`.
- Estado real de la bóveda (Fase 0 ya hecha por el arquitecto): `Generado/` lo reescribe a diario otro generador y cubre 24 de
  166 repos; no hay notas de Hefesto. Este plan solo construye el emisor; correrlo sobre la bóveda real es trabajo del arquitecto.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un pipeline lineal (inventario → render → escritura) con una sola fuente de
  red inyectable para los tests (`FuenteGithub`); una interfaz para aislar la red de los tests no es un patrón, y no hay 3 casos
  concretos de variación que lo justifiquen.

## Contrato común (vale para todas las tareas)

Todo bajo `generador/Obsidian/`, namespace `Generador\Obsidian`, `declare(strict_types=1)`, clases `final`, PHPStan nivel 8 sin
`ignoreErrors` nuevos. Sin dependencias nuevas en `composer.json`.

### Tipos

```php
enum Dominio: string { case Hefesto = 'hefesto'; case Muni = 'muni'; case Oss = 'oss'; case Infra = 'infra';
    public function carpeta(): string; // 01-Hefesto-Studio | 02-Muni-Graneros | 04-Open-Source-y-Marca | 03-Infraestructura-y-Agentes
    public function moc(): string;     // MOC-HEFESTO-STUDIO | MOC-MUNI-GRANEROS | MOC-MASTER-ECOSISTEMA (oss) | MOC-INFRA-Y-AGENTES
}
enum Estado: string { case Produccion = 'produccion'; case DesarrolloActivo = 'desarrollo_activo'; case Piloto = 'piloto';
    case Planificado = 'planificado'; case Archivado = 'archivado'; }

final readonly class FichaDeProyecto {
    /** @param list<string> $stack @param list<string> $paquetes @param list<string> $requiere
        @param list<string> $servicios @param list<string> $reglas @param list<string> $docs */
    public function __construct(
        public string $nombre, public Dominio $dominio, public Estado $estado, public array $stack,
        public ?string $repoLocal, public ?string $repoGithub, public string $proposito,
        public ?string $ultimoCommitFecha, public ?string $ultimoCommitAsunto, public array $paquetes,
        public array $requiere, public array $servicios, public array $reglas, public array $docs) {}
}

final readonly class Nota {
    /** @param array<string, string|null|list<string>> $frontmatter claves en el orden de salida */
    public function __construct(public string $rutaRelativa, public array $frontmatter, public string $cuerpoAuto) {}
    public function nombre(): string;  // basename sin .md
    public function texto(): string;   // nota NUEVA completa: frontmatter + INICIO + cuerpo + FIN + zona humana por defecto
}

interface FuenteGithub {
    /** @return list<array{nombre: string, dueno: string, descripcion: ?string, archivado: bool, ultimo_push: string, lenguaje: ?string}> */
    public function repos(): array;
}
```

### Formato de una nota (byte a byte)

```
---\n
<clave>: <valor>\n            (una por línea, en el orden del arreglo frontmatter; luego las claves humanas preservadas)
---\n
<!-- HEFESTO:AUTO-START -->\n
<cuerpoAuto, terminado en \n>
<!-- HEFESTO:AUTO-END -->\n
\n
## Notas Manuales y Bitácora\n
\n
<!-- Decisiones, próximo paso accionable y bitácora. obsidian:sync no toca nada fuera del bloque HEFESTO:AUTO. -->\n
```

- Valores YAML: `tipo`, `dominio`, `estado` y `ultima_sync` sin comillas; `null` literal para nulos; strings con `json_encode`
  (`JSON_UNESCAPED_SLASHES|JSON_UNESCAPED_UNICODE`); listas en flujo: `["a", "b"]` (items con `json_encode`, separador `", "`), vacía `[]`.
- Frontmatter de ficha, en este orden: `tipo: proyecto`, `dominio`, `estado`, `stack`, `repo_local`, `repo_github`,
  `dependencias_internas` (lista de `"[[nombre]]"`), `ultima_sync` (Y-m-d), `tags` = `["proyecto", <dominio>, <estado>]`.
- Frontmatter de MOC: `tipo: moc`, `dominio` (`ecosistema` para el maestro), `ultima_sync`, `tags: ["moc"]`.
- `EscritorDeBoveda::INICIO = '<!-- HEFESTO:AUTO-START -->'`, `EscritorDeBoveda::FIN = '<!-- HEFESTO:AUTO-END -->'`.

## Tarea 1 — Sanitizador, Configuración y Clasificador

Archivos: `generador/Obsidian/{Dominio,Estado,Sanitizador,Configuracion,Clasificador}.php`.

- `Sanitizador::limpiar(string $texto): string` aplica, **en este orden**, reemplazando la coincidencia completa por `[REDACTADO:<tipo>]`:
  1. `llave_privada`: `/-----BEGIN [A-Z ]*PRIVATE KEY-----(?:.*?-----END [A-Z ]*PRIVATE KEY-----)?/s`
  2. `token`: `/\b(?:sk-[A-Za-z0-9_-]{20,}|gh[pousr]_[A-Za-z0-9]{20,}|github_pat_[A-Za-z0-9_]{20,}|AKIA[0-9A-Z]{16}|xox[baprs]-[A-Za-z0-9-]{10,})/`
  3. `dsn`: `/\b[a-z][a-z0-9+.-]*:\/\/[^\s\/:@]+:[^\s\/@]+@/i`
  4. `credencial`: `/\b[\w.-]*(?:api[_-]?key|secret|token|passw(?:or)?d|contrase(?:ñ|n)a|clave)[\w.-]*\s*[:=]\s*["']?[^\s"']{8,}["']?/iu`
  5. `correo`: `/[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}/` salvo si la coincidencia contiene `noreply` o su dominio es `example.(com|org|net|cl)`
  6. `ip_privada`: `/\b(?:10(?:\.\d{1,3}){3}|192\.168(?:\.\d{1,3}){2}|172\.(?:1[6-9]|2\d|3[01])(?:\.\d{1,3}){2}|100\.(?:6[4-9]|[7-9]\d|1[01]\d|12[0-7])(?:\.\d{1,3}){2})\b/`
  7. `rut`: `/\b\d{1,2}\.?\d{3}\.?\d{3}-[\dkK]\b/`
  8. `telefono`: `/(?<!\d)\+?56\s?9\s?\d{4}\s?\d{4}(?!\d)/`
  Debe ser idempotente: `limpiar(limpiar($x)) === limpiar($x)`.
- `Sanitizador::hallazgos(string $texto): list<array{tipo: string, linea: int}>`: por línea (1-based) y por tipo, en orden de línea y
  luego del orden de arriba, una entrada por (línea, tipo). Nunca devuelve el valor.
- `Configuracion::desdeArchivo(?string $ruta): self` lee JSON (archivo ausente o `null` → valores por defecto; JSON inválido o tipos
  incorrectos → `ErrorDeUso`). Claves y defaults:
  - `infra` (string, regex PCRE sin delimitadores, se compila con `#…#u`): `^(ci-xeon|infra-contabo|ai-core|scripts|configsync|adguard-home|vigilancia-ia|ai-quota-monitor|xeon-.+|plane-.+)$`
  - `excluir` (list<string>, default `[]`), `archivar` (list<string>, `[]`), `estados` (array<string,string> nombre → valor de `Estado`, `[]`)
  - `duenos` (array<string,string> dueño GitHub → dominio): `{"buguenocesar92": "hefesto", "muni-graneros": "muni"}`
  Propiedades públicas readonly con esos nombres (`duenos` como `array<string, Dominio>`, `estados` como `array<string, Estado>`).
- `Clasificador::__construct(Configuracion $config)`; `dominio(string $nombre, Dominio $dominioDeLaRaiz, ?string $repoGithub): ?Dominio`.
  Precedencia: en `excluir` → `null`; dueño de `$repoGithub` mapeado a Muni, o raíz Muni → `Muni`; coincide `infra` → `Infra`;
  dueño mapeado a otro dominio no-Hefesto → ese; si no, `$dominioDeLaRaiz`. (Muni gana a Infra: la separación de entidades manda.)

Tests: los de `ObsidianSyncTest` «Sanitizador redacta por tipo…» (y los demás los cubren de forma integrada).
Verificación: `bash $S/verificar.sh obsidian-sync 1 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncTest.php --filter=Sanitizador'` → salida 0.

## Tarea 2 — Inventario (solo metadatos, git neutralizado)

Archivo: `generador/Obsidian/Inventario.php`, `FichaDeProyecto.php`.

- `Inventario::__construct(Clasificador $clasificador, Configuracion $config, string $hoy, string $home)`.
- `descubrir(list<string> $raices): list<FichaDeProyecto>` — cada raíz es `"<dominio>=<ruta>"` (dominio inválido → `ErrorDeUso`;
  ruta inexistente → se omite). Hijos directos de cada raíz que tengan `.git` (dir o archivo). Deduplicar por `realpath` (gana la
  primera raíz). Nombre = basename; colisión de nombre con otra ruta → sufijo `-<dominio>`. Excluidos (`null` del clasificador) no aparecen.
  Orden final: por nombre (`strcmp`).
- **Lee únicamente**: `README.md`, `CLAUDE.md`, `AGENTS.md`, `composer.json`, `package.json`, `Cargo.toml`, `pyproject.toml`, `go.mod`,
  `docker-compose.yml`, existencia de `docker-compose.prod.yml` y nombres de `.github/workflows/*`, `.scaffold-meta.json`
  (`entidad`, `preset`, `frontend` si existen). Nada más del árbol. Cada archivo se lee con tope de 64 KiB.
- **Git**: solo `Symfony\Component\Process\Process` con argv
  `['git','-c','core.fsmonitor=false','-c','core.hooksPath=/dev/null','-C',$dir, …]`, timeout 10 s, entorno `GIT_TERMINAL_PROMPT=0`,
  `GIT_OPTIONAL_LOCKS=0`. Solo dos llamadas: `log -1 --format=%cs%x09%s` y `remote get-url origin`. Nunca `status`, `diff` ni nada que
  lea el índice. Fallo → campos `null`.
- `repoGithub`: `owner/repo` parseado del origin (`git@<host>:owner/repo(.git)`, `ssh://…/owner/repo`, `https://…/owner/repo`), solo
  si el host contiene `github`; si no, `null`.
- `repoLocal`: ruta del repo con el prefijo `$home.'/'` reemplazado por `~/` (si `$home` es `''` o `/`, no se reemplaza).
- `proposito` (sanitizado, una línea, máx 300 caracteres con `mb_substr`): primer párrafo del README (bloque de líneas no vacías que no
  empiecen por `#`, `![`, `[!`, `<`, `` ``` ``, `>`, `|`, `---`), si no `description` de composer → package → pyproject → Cargo; si no
  `'Sin descripción en los manifiestos.'`.
- `stack` (orden `sort` SORT_STRING, únicos): `composer.json` → `php`; `laravel/framework` → `laravel-<mayor>`; `filament/filament` →
  `filament-<mayor>`; `livewire/livewire` → `livewire-<mayor>`; `package.json` → `node`; deps `react` → `react-<mayor>`, `astro` →
  `astro-<mayor>`, `@inertiajs/react` → `inertia-<mayor>`; `Cargo.toml` → `rust`; `go.mod` → `go`; `pyproject.toml` → `python`;
  `docker-compose.yml` → `docker` y cada `image: (mariadb|postgres|mysql|redis)(:<tag>)?` → `<motor>-<mayor del tag>` o `<motor>`.
  `<mayor>` = primera secuencia de dígitos de la restricción (`^13.0` → 13, `~4.2.0` → 4); sin dígitos → solo el nombre.
- `paquetes`: `name` de composer.json y de package.json. `requiere`: claves de `require` + `require-dev` (composer) y
  `dependencies` + `devDependencies` (package.json).
- `servicios`: claves de primer nivel bajo `services:` de `docker-compose.yml` (líneas `^  ([A-Za-z0-9_.-]+):\s*$`), máx 12.
- `reglas`: títulos `#`/`##` de `CLAUDE.md` y luego `AGENTS.md`, sin los `#`, sanitizados, únicos, máx 8, cada uno máx 100 caracteres.
- `docs`: `README`, `CLAUDE`, `AGENTS` según existan, en ese orden.
- `estado` (primera regla que aplique): `estados[nombre]` de la config → en `archivar` → último commit hace > 180 días → existe
  `docker-compose.prod.yml` o un workflow cuyo nombre case `/(deploy|despliegue|release)/i` → `Produccion` → commit ≤ 30 días →
  `DesarrolloActivo` → con commit → `Piloto` → sin commits → `Planificado`. Días = diferencia de fechas calendario contra `$hoy`.
- `ultimoCommitAsunto` sanitizado.
- `agregarRemotos(list<FichaDeProyecto> $fichas, FuenteGithub $fuente): list<FichaDeProyecto>`: por cada repo remoto cuyo dueño esté en
  `duenos` y cuyo nombre no exista ya (ni como ficha local): dominio vía clasificador (`dominio(nombre, duenos[dueno], "dueno/nombre")`),
  `repoLocal` null, `stack` = `[strtolower(lenguaje)]` o `[]`, `proposito` = descripción sanitizada o el texto por defecto,
  `ultimoCommitFecha` = `substr(ultimo_push, 0, 10)`, asunto null, estado: `estados`/`archivar` de config → `archivado` del remoto o
  push > 180 días → `Archivado`; si no → `Planificado`. Resultado reordenado por nombre.
- `FuenteGithubGh implements FuenteGithub` (`generador/Obsidian/FuenteGithubGh.php`): por cada dueño de `duenos`, token con
  `Process(['gh','auth','token','--user',$dueno])` y lista con `Process(['gh','repo','list',$dueno,'-L','500','--json','name,owner,description,isArchived,pushedAt,primaryLanguage'], env: ['GH_TOKEN' => $token])`.
  El token solo vive en el entorno de ese proceso: nunca en argv, salida, JSON ni excepción. Un dueño que falla se omite. **Nunca**
  `gh auth switch`. No tiene test (red); lo usa solo `--github`.

Tests: todos los de `ObsidianSyncTest` que pasan por el inventario (dominios, frontmatter, estado, GitHub, git neutralizado).
Verificación: `bash $S/verificar.sh obsidian-sync 2 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncTest.php --filter="frontmatter|GitHub|fsmonitor"'` → 0.

## Tarea 3 — Render de fichas y compilación de los 4 MOCs

Archivos: `generador/Obsidian/{Nota,RenderizadorDeFicha,CompiladorDeMocs}.php`.

- `RenderizadorDeFicha::renderizar(FichaDeProyecto $ficha, list<FichaDeProyecto> $todas, string $fecha): Nota`.
  - Ruta: `99-Archivo/<nombre>.md` si `Archivado`, si no `<dominio->carpeta()>/<nombre>.md`.
  - `dependencias_internas`: fichas **del mismo dominio** (distintas de sí misma) cuyo `paquetes` intersecta `requiere` de esta;
    `"[[nombre]]"` ordenadas. Nunca cruzan dominio.
  - `cuerpoAuto` (cada sección siempre presente; texto ya sanitizado):
    ```
    # <nombre>

    ## Propósito
    <proposito>

    ## Arquitectura y piezas clave
    - Stack: <stack unido por ", " o "no detectado">
    - Servicios: <servicios unidos por ", ">          (solo si hay)
    - Scaffold: entidad <x> · preset <y> · frontend <z> (solo si hay .scaffold-meta.json)
    - Documentación del repo: <docs unidos por ", " o "ninguna">
    - Repo local: `<repoLocal>` · GitHub: `<repoGithub>` (cada parte solo si existe; si no hay ninguna: "Sin repo local ni remoto")

    ## Reglas y candados
    - Leer `CLAUDE.md` del repo antes de tocar código.   (solo si docs incluye CLAUDE)
    - <cada regla>
    - No mezclar con otros dominios; sin secretos ni datos personales en esta nota.

    ## Estado actual
    - Estado: <estado>
    - Último commit: <fecha> — <asunto>   (o "Último push: <fecha>" sin asunto; o "Sin commits")

    ## Enlaces relacionados
    - [[<dep>]]   (una por dependencia, máx 20)
    - [[<dominio->moc()>]]
    ```
  - El bloque generado (frontmatter + cuerpo + marcadores) no pasa de 60 líneas; una ficha nueva completa ≤ 130.
- `CompiladorDeMocs::compilar(list<FichaDeProyecto> $fichas, string $fecha): list<Nota>` → exactamente 4 notas en `00-MOCs/`, en este orden:
  `MOC-MASTER-ECOSISTEMA.md`, `MOC-HEFESTO-STUDIO.md`, `MOC-MUNI-GRANEROS.md`, `MOC-INFRA-Y-AGENTES.md`.
  - `public const MAX_TOKENS = 1500;` `public static function tokensEstimados(string $texto): int` = `(int) ceil(mb_strlen($texto) / 4)`.
  - Maestro: tabla `| Dominio | Proyectos | Activos | Archivados | Carpeta |` con los 4 dominios; sección `## Reglas de navegación para
    agentes` (máx 7 viñetas fijas: empezar acá; abrir el MOC del dominio; luego la ficha; luego `CLAUDE.md` del repo; no cruzar dominios;
    nada de secretos ni PII; ADRs en `05-ADRs-y-Patrones/`, archivo en `99-Archivo/`); enlaces `[[MOC-HEFESTO-STUDIO]]`,
    `[[MOC-MUNI-GRANEROS]]`, `[[MOC-INFRA-Y-AGENTES]]`; los OSS se listan acá (misma tabla de filas que abajo) porque no tienen MOC propio.
  - MOC de dominio: línea de conteo por estado; tabla `| Proyecto | Estado | Stack | Último commit |` (Proyecto = `[[nombre]]`, Stack =
    primeros 3 items), solo fichas no archivadas de ese dominio, ordenadas por `ultimoCommitFecha` desc y luego nombre; se agregan filas
    mientras `tokensEstimados(nota->texto())` < `MAX_TOKENS`; si quedan fuera N, última línea
    `… y N más en \`<carpeta>/\`.` (literal `más en \`<carpeta>/\``), y la nota completa sigue < 1500. Línea final `Archivados: N → \`99-Archivo/\``.
  - MOC infra: además, sección fija `## Flujo de agentes` (≤ 4 viñetas: arquitecto planifica y sella; ejecutor construye con TDD;
    revisor de otra casa audita; nada de push sin aprobado). Sin IPs, hosts ni rutas de credenciales.
  - Sin fechas relativas («hace N días») en ningún MOC: el contenido solo cambia si cambian los datos.

Tests: «la ficha trae las secciones fijas…», «los 4 MOCs pesan…», «con 300 proyectos…».
Verificación: `bash $S/verificar.sh obsidian-sync 3 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncTest.php --filter="secciones|MOCs|300"'` → 0.

## Tarea 4 — Escritor idempotente, enlaces y auditoría de la bóveda

Archivos: `generador/Obsidian/{EscritorDeBoveda,Operacion,ValidadorDeEnlaces,AuditoriaDeBoveda}.php`.

- Carpetas administradas: `00-MOCs`, `01-Hefesto-Studio`, `02-Muni-Graneros`, `03-Infraestructura-y-Agentes`, `04-Open-Source-y-Marca`,
  `05-ADRs-y-Patrones`, `99-Archivo`. En `--apply` se crean todas (aunque queden vacías). Fuera de ellas no se escribe nada.
- `Operacion` (readonly): `tipo` (`crear|actualizar|mover|sin_cambios|conflicto`), `ruta` (relativa), `desde` (?string), `contenido` (?string).
- `EscritorDeBoveda::planificar(list<Nota> $notas, string $fecha): list<Operacion>`; para cada nota busca `<nombre>.md` en las carpetas
  administradas:
  - no existe → `crear` con `nota->texto()` (con `ultima_sync` = `$fecha`).
  - existe **sin** ambos marcadores → `conflicto`, no se escribe.
  - existe con marcadores → fusión: frontmatter generado + **claves humanas** (líneas del frontmatter viejo cuya clave no está en el
    generado, con sus líneas de continuación indentadas o `- `, en su orden original) tras las generadas; luego, **intactos byte a byte**,
    el texto entre el cierre `---\n` y `INICIO`, el bloque nuevo entre marcadores, y todo desde `FIN` hasta el final del archivo.
    `ultima_sync`: se arma primero con el valor viejo; si el resultado es idéntico al archivo → `sin_cambios`; si difiere, se rearma con
    `$fecha`. Si la ruta encontrada ≠ la ruta de la nota → `mover` (escribe en la nueva, borra la vieja: es el único borrado permitido);
    si no → `actualizar`.
- `aplicar(list<Operacion> $ops): void`: escritura atómica (archivo temporal en el mismo directorio + `rename`), permisos del directorio.
  Nunca borra otra cosa que el origen de un `mover`.
- `huerfanas(list<Nota> $notas): list<string>`: notas `.md` en carpetas administradas **con** ambos marcadores cuyo nombre no está en
  `$notas`; rutas relativas ordenadas. Solo se informan, nunca se borran.
- `ValidadorDeEnlaces::rotos(string $boveda, list<string> $nombresExtra): list<array{archivo: string, enlace: string}>`: recorre todo
  `.md` de la bóveda (excepto `.obsidian`), extrae `[[destino(#…)?(|…)?]]`, compara el basename del destino con los nombres (sin y con
  extensión) de todos los archivos de la bóveda más `$nombresExtra`. Orden por archivo y aparición; sin duplicados por (archivo, enlace).
- `AuditoriaDeBoveda::hallazgos(string $boveda): list<array{archivo: string, linea: int, tipo: string}>` con `Sanitizador::hallazgos`
  sobre todo `.md` (excepto `.obsidian`); orden por archivo y línea. Claves en ese orden exacto.

Tests: «dos corridas seguidas…», «preserva al 100 %…», «conflicto…», «al archivar…», «wikilinks rotos…», «--estricto…».
Verificación: `bash $S/verificar.sh obsidian-sync 4 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncTest.php --filter="corridas|preserva|conflicto|archivar|wikilinks|estricto"'` → 0.

## Tarea 5 — Comando `obsidian:sync`, detección de bóveda y hook en `new`/`add`

Archivos: `generador/Obsidian/{DetectorDeBoveda,SincronizadorDeBoveda,Resultado,SincronizacionAutomatica}.php`,
`generador/Consola/ComandoObsidianSync.php`, `generador/Consola/Aplicacion.php` (registro), `generador/Consola/ComandoNew.php`,
`generador/Consola/ComandoAdd.php`, `phpunit.xml`, `tests/Generador/ObsidianSyncTest.php` (copia **literal** del adjunto).

- `DetectorDeBoveda::detectar(?string $opcion, string $variableDeEntorno, string $home): string`. Orden: `$opcion` → `$variableDeEntorno`
  (no vacía) → `$home/.config/obsidian/obsidian.json` (`vaults.*.path`: la primera con `open: true`; si ninguna abierta y hay exactamente
  una válida, esa) → búsqueda: `$home/Obsidian` y los hijos directos de `$home`, `$home/Documents` y `$home/Dev` que contengan `.obsidian/`,
  deduplicados por `realpath`. Exactamente uno → ese; varios → `ErrorDeUso` que nombra todas las rutas y sugiere `--vault` u
  `OBSIDIAN_VAULT_PATH`; ninguno → `ErrorDeUso`. Una ruta elegida por opción o variable que no sea directorio con `.obsidian/` →
  `ErrorDeUso`. Devuelve la ruta sin `/` final y sin normalizar.
- `SincronizadorDeBoveda::__construct(string $boveda, Configuracion $config, string $fecha, string $home, ?FuenteGithub $github = null)`;
  `sincronizar(list<string> $raices, ?Dominio $filtro, bool $aplicar): Resultado`. Pipeline: inventario (+ remotos si hay fuente) →
  render de fichas (si hay `$filtro`, solo las de ese dominio) + los 4 MOCs (siempre, con todas las fichas) → planificar → aplicar si
  `$aplicar` → enlaces rotos (con los nombres planificados como extra) y auditoría **después** de aplicar (en dry-run, sobre el disco actual).
- `Resultado::aArreglo(bool $dryRun): array` con claves **en este orden**: `ok` (true), `dry_run`, `boveda`, `dominios`
  (`hefesto`,`muni`,`oss`,`infra` → conteo de fichas inventariadas, incluidas archivadas, sin filtro), `operaciones`
  (`crear`,`actualizar`,`mover`,`sin_cambios`,`conflicto`), `archivadas` (fichas en estado archivado), `huerfanas`, `enlaces_rotos`,
  `mocs` (lista de `{archivo, bytes, tokens_estimados}` del texto final de cada MOC), `hallazgos_sanitizacion`, `excede_presupuesto`
  (rutas de fichas cuyo archivo final pasa de 130 líneas: solo se informan).
- `ComandoObsidianSync` (`#[AsCommand(name: 'obsidian:sync')]`), opciones: `--vault=`, `--dominio=all|hefesto|muni|oss|infra`
  (default `all`), `--dry-run`, `--apply`, `--json`, `--github`, `--estricto`, `--raiz=` (VALUE_IS_ARRAY, `dominio=ruta`),
  `--config=` (default `$HOME/.config/hefesto/obsidian-sync.json`), `--fecha=` (oculta, `Y-m-d`, default hoy). Sin `--apply` es
  dry-run. `--dry-run` + `--apply` → error. Raíces por defecto: `hefesto=$HOME/Dev/personal`, `muni=$HOME/Dev/muni`,
  `oss=$HOME/Dev/oss`, `hefesto=$HOME/Dev`. Error de uso o de entrada → salida 1 y, con `--json`, `{"ok": false, "error": "<mensaje>"}`
  en stdout (sin `--json`, a stderr). Con `--estricto` y `hallazgos_sanitizacion` no vacío → salida 1 (el JSON se imprime igual).
  Sin `--json`: resumen humano de pocas líneas. La salida nunca contiene valores redactados.
- `SincronizacionAutomatica::trasGenerar(OutputInterface $salida, ?array $raices = null, ?string $config = null, ?string $fecha = null): void`:
  si `getenv('OBSIDIAN_VAULT_PATH')` está vacía o no definida → no hace nada ni escribe nada. Si no, corre `sincronizar(..., null, true)`
  sobre esa bóveda y escribe una línea `obsidian:sync: <crear> nuevas, <actualizar> actualizadas, <mover> movidas`. Cualquier `Throwable`
  → escribe `aviso: obsidian:sync no corrió (<mensaje>)` y **no relanza**.
- Hook: en `ComandoNew::generar` después de `PostGeneracion::correr` (línea 228) y en `ComandoAdd::execute` tras `agregar()` exitoso,
  llamar `SincronizacionAutomatica::trasGenerar(<salida de error>)` (stderr, para no romper el JSON de stdout). Nunca cambia el código de
  salida. No corre en `--dry-run`.
- `phpunit.xml`: `<env name="OBSIDIAN_VAULT_PATH" value="" force="true"/>` para que ninguna suite escriba en la bóveda real.
- `tests/Generador/ObsidianSyncTest.php` = copia exacta de `.superpowers/minimax/obsidian-sync/ObsidianSyncTest.php.txt`
  (`cp`, sin editar; el arquitecto compara el hash).

Verificación: `bash $S/verificar.sh obsidian-sync 5 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncTest.php'` → 0 con todos los tests en verde.

## Verificación final

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh obsidian-sync final 'cmp tests/Generador/ObsidianSyncTest.php .superpowers/minimax/obsidian-sync/ObsidianSyncTest.php.txt'
bash $S/verificar.sh obsidian-sync final 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncTest.php tests/Generador/Nucleo/ProvisionTest.php tests/Generador/Nucleo/ArquitectoTest.php'
bash $S/verificar.sh obsidian-sync final './vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh obsidian-sync final 'vendor/bin/pint --test generador tests/Generador/ObsidianSyncTest.php'
bash $S/verificar.sh obsidian-sync final 'php bin/scaffold obsidian:sync --vault=/nonexistent --json; test $? -eq 1'
bash $S/verificar.sh obsidian-sync final 'red-team-fuzzer .'
bash $S/verificar.sh obsidian-sync final 'universal-pattern-detector --with-semgrep .'
```

Si el worktree no tiene `vendor/`: `composer install --no-interaction` (no `composer update`). Commit local por tarea con
`git commit --only -- <rutas>`, mensaje en español, sin `Co-Authored-By`.

## Re-plan v2 (2026-11-27, por bloqueo.md del constructor)

- El bloqueo era un error del test del arquitecto: `obsSync()` hacía `[base] + $extra` y la `--fecha` base ganaba. Corregido a
  `$extra + [base]` en el adjunto (y el test «otro día» ahora sí corre con 2026-11-28). El adjunto también arma los tokens falsos por
  partes (`obsTokenFalso()`) para que `red-team-fuzzer` no los marque, y quedó formateado con pint.
- `tools/dev/test-aislado.sh` no corre en este entorno (no hay contenedor frankenphp): las verificaciones usan `vendor/bin/pest` en el host.
- `tests/Generador/Nucleo/ComandoNewTest.php` falla en el host por npm/arborist (`edgesOut`), ajeno a este cambio: la verificación final
  corre `ObsidianSyncTest` más los tests de comandos que no dependen de npm. Las 14–20 «warnings» de Pest también salen en `develop`.
- El constructor debe: re-copiar el adjunto a `tests/Generador/ObsidianSyncTest.php` (ya está copiado; `cmp` debe dar 0), borrar
  `bloqueo.md`, volver a registrar las verificaciones de las tareas 2, 4, 5 y final, y no cambiar nada más.

## Fuera de alcance

- Correr `obsidian:sync` sobre la bóveda real, mover `Proyectos/`, redactar los documentos CAS, retirar `ecosistema-obsidian.timer` y
  actualizar el hook `contexto-ecosistema.sh`: lo hace el arquitecto después del APROBADO.
- Hooks en `import`, `module add` y `schema:compile` (no existen en `develop`).
- Leer `schemas/modulos/*.tsp`, `*.ui.schema.json` o `modulo.ir.json` (hoy no hay ninguno en el ecosistema).
- Push, PR, merge. Cualquier cambio fuera de `generador/`, `phpunit.xml` y `tests/Generador/ObsidianSyncTest.php`.
- Rellenar fichas para llegar a 80 líneas: el presupuesto es un techo (130), no un piso; rellenar gastaría tokens sin informar nada.

PLAN_LISTO
