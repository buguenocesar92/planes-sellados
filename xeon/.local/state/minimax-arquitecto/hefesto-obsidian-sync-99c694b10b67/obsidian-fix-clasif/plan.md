# Plan: obsidian:sync excluye repos desconocidos y veta muni-kit/Codelco

Repo `hefesto-scaffold`, worktree `~/ai-worktrees/hefesto-obsidian-fix-clasif`, rama `feature/obsidian-fix-clasif`
(sale de `feature/obsidian-sync`). Decisión de César (27-nov): **excluir desconocidos**.

## Diagnóstico

- `generador/Obsidian/Clasificador.php:18-19` calcula `$dominioDelDueno` y, si el dueño del remoto no está en
  `Configuracion::$duenos` o no hay `origin` (`$repoGithub === null`), queda `null`. Entonces `Clasificador.php:31`
  devuelve `$dominioDeLaRaiz`: todo lo que cuelga de `hefesto=~/Dev` sale como Hefesto.
- Efecto medido sobre la bóveda real (raíces `hefesto=~/Dev/personal`, `muni=~/Dev/muni`, `oss=~/Dev/oss`,
  `hefesto=~/Dev`, sin la lista `excluir`): `skillspector` (dueño `NVIDIA`) y `cleanyourtv` (dueño `Gathin23`) salen
  como Hefesto; `campana-strix-muni-continuacion` (sin origin, en `~/Dev`) sale como Hefesto. César los tapó a mano en
  `~/.config/hefesto/obsidian-sync.json` → `excluir`. Un clon de muni-kit/Codelco (joint venture que nunca se mezcla
  con Hefesto ni Muni) tendría ficha Hefesto: la única defensa hoy es acordarse de agregarlo a `excluir`.
- `generador/Obsidian/Configuracion.php:20-26`: el constructor no tiene forma de declarar el dominio de un repo sin
  remoto; `desdeArchivo` (`:37-82`) ya valida mapas nombre → dominio con `self::mapa` + `Dominio::tryFrom` (patrón de
  `duenos`, `:68-79`), que se reutiliza para la nueva clave.
- `generador/Obsidian/Inventario.php:92` y `:140` ya llaman `Clasificador::dominio(...)` y descartan el repo cuando
  devuelve `null` (`:93-95`, `:141-143`). La firma `?Dominio` **no cambia**, así que **Inventario.php no se toca**
  (otro carril lo modifica en paralelo: git env y `primerParrafo`).
- `Inventario::repoGithub` (`Inventario.php:287-298`) devuelve `null` también para un origin que no es GitHub
  (p. ej. GitLab). Para el clasificador eso es lo mismo que "sin origin": un dueño que no se puede reconocer. Queda
  excluido salvo `incluir`. Se documenta, no se cambia.
- Tests existentes que dependían del comportamiento viejo (repos sin origin que generaban ficha):
  `tests/Generador/ObsidianSyncTest.php:114` (`experimento-viejo`) y `:116` (`ci-xeon`), y
  `tests/Generador/ObsidianSyncOcultosTest.php:26-28` (`visible`, con `Configuracion::desdeArchivo(null)`). Se ajustan
  lo mínimo (ver Tarea 1): a los dos primeros se les da un origin `buguenocesar92/...` (así ninguna cuenta ni ruta de
  la bóveda cambia); el de ocultos declara `visible` y `.wt-oculto` en `incluir`, para que siga probando que el oculto
  se salta por oculto y no por desconocido.

### Impacto real (medido antes de sellar, solo lectura)

Con la regla nueva y sin `excluir`, dejan de generarse estas fichas de la bóveda real:

| Repo | Motivo | Dominio que tenía | Ya estaba en `excluir` |
|---|---|---|---|
| skillspector | dueño `NVIDIA` | hefesto | sí |
| cleanyourtv | dueño `Gathin23` | hefesto | sí |
| campana-strix-muni-continuacion | sin origin | hefesto | sí |
| hefesto-verticales (`~/Dev/personal`) | sin origin | hefesto | **no** |
| ytm-curator-d (`~/Dev/personal`) | sin origin | hefesto | **no** |
| informe-graneros (`~/Dev/muni`) | sin origin | muni | **no** |
| plane-graneros (`~/Dev/muni`) | sin origin | muni | **no** |

Ningún repo actual coincide con el veto muni-kit/Codelco. Los cuatro últimos son de César y quedan fuera hasta que él
los declare en `incluir`. Este carril **no** toca la bóveda ni `~/.config/hefesto/obsidian-sync.json`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son dos guardas y una clave de configuración nueva dentro de un
  método de 20 líneas; no hay tres variantes de regla ni acoplamiento probado que justifique Chain of Responsibility
  o Strategy.

## Tarea 1 — Excluir desconocidos, `incluir` y veto fijo

Archivos (únicos que se tocan):
- `generador/Obsidian/Configuracion.php`
- `generador/Obsidian/Clasificador.php`
- `tests/Generador/ObsidianSyncClasificadorTest.php` — **copia literal** de
  `.superpowers/minimax/obsidian-fix-clasif/ObsidianSyncClasificadorTest.php.txt` (archivo nuevo).
- `tests/Generador/ObsidianSyncTest.php` — **copia literal** de
  `.superpowers/minimax/obsidian-fix-clasif/ObsidianSyncTest.php.txt` (solo cambian las líneas 114 y 116: se agrega
  el origin `git@github.com:buguenocesar92/<nombre>.git`).
- `tests/Generador/ObsidianSyncOcultosTest.php` — **copia literal** de
  `.superpowers/minimax/obsidian-fix-clasif/ObsidianSyncOcultosTest.php.txt` (solo cambia la configuración del test).

Prohibido editar los tests ni los adjuntos; prohibido tocar `Inventario.php` u otros archivos de `generador/`.

### Contrato de `Configuracion`

- Nueva propiedad pública, **último** parámetro del constructor con valor por defecto, para no romper a quien ya
  construye la clase:
  ```php
  /** @param array<string, Dominio> $incluir repos sin origin que sí llevan ficha, con su dominio */
  public array $incluir = [],
  ```
- `porDefecto()` → `incluir` vacío.
- `desdeArchivo()`: clave opcional `incluir` en el JSON, objeto `nombre → dominio`, por ejemplo
  `"incluir": {"hefesto-verticales": "hefesto", "informe-graneros": "muni"}`. Se lee con `self::mapa($datos, 'incluir', $ruta)`
  (que ya rechaza listas no vacías, escalares y valores no string con «incluir» en el mensaje) y cada valor con
  `Dominio::tryFrom`; si es `null`:
  `throw new ErrorDeUso("«incluir.{$nombre}» en {$ruta} no es un dominio válido.");` (mismo texto que `duenos`).
  Ausente → `[]`.

### Contrato de `Clasificador::dominio(string $nombre, Dominio $dominioDeLaRaiz, ?string $repoGithub): ?Dominio`

La firma no cambia. Orden exacto de las reglas:

1. `$nombre` en `config->excluir` → `null` (igual que hoy).
2. **Veto fijo muni-kit/Codelco**, que ninguna clave de configuración desactiva: constante privada
   `private const VETO = '/muni[-_]?kit|codelco/i';`. Se aplica con `preg_match` por separado a `$nombre` (directorio
   local) y, si no es `null`, a `$repoGithub` completo (`dueño/repo` de GitHub, cubre dueño y nombre remoto). Si
   coincide cualquiera → `null`. Criterio: contiene `muni-kit`, `munikit`, `muni_kit` o `codelco`, sin distinguir
   mayúsculas, en cualquier posición. No veta `muni-shared-kit` ni `kit-muni`.
3. **Sin GitHub reconocible** (`$repoGithub === null`: sin origin o origin no GitHub):
   - si `$nombre` no está en `config->incluir` → `null`;
   - si está: si `$dominioDeLaRaiz === Dominio::Muni` o el declarado es `Muni` → `Dominio::Muni` (Muni gana: la
     separación de entidades manda); en otro caso, el dominio declarado tal cual (ni la raíz ni el patrón `infra` lo
     pisan: es explícito).
4. **Con GitHub**: dueño = parte antes de la primera `/`. Si no está en `config->duenos` → `null` (`incluir` no
   rescata un repo con remoto de dueño desconocido: eso se corrige agregando el dueño a `duenos`).
5. Dueño conocido: exactamente la lógica actual (`Clasificador.php:21-31`): Muni gana si el dueño o la raíz son Muni;
   luego el patrón `infra`; luego un dueño con dominio distinto de Hefesto; si no, la raíz.

Actualizar el docblock de la clase para que diga que excluye desconocidos y veta muni-kit/Codelco.

### Test (escrito primero; el adjunto es la fuente)

Ver `.superpowers/minimax/obsidian-fix-clasif/ObsidianSyncClasificadorTest.php.txt` (15 casos: dueños conocidos,
dueño desconocido, sin origin con y sin `incluir`, Muni sobre `incluir`, `excluir` sobre `incluir`, veto por nombre,
dueño y repo remoto, veto no desactivable por `duenos`/`incluir`, falsos positivos, parseo y errores de
`incluir`, e integración con `Inventario::descubrir` sobre repos git reales). El arquitecto lo corrió contra el código
actual: **15 fallan** (rojo confirmado).

### Verificación

```
bash $S/verificar.sh obsidian-fix-clasif 1 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncClasificadorTest.php tests/Generador/ObsidianSyncTest.php tests/Generador/ObsidianSyncOcultosTest.php tests/Generador/ObsidianSyncAjustesTest.php tests/Generador/Nucleo/ProvisionTest.php'
bash $S/verificar.sh obsidian-fix-clasif 1 'cmp .superpowers/minimax/obsidian-fix-clasif/ObsidianSyncClasificadorTest.php.txt tests/Generador/ObsidianSyncClasificadorTest.php'
bash $S/verificar.sh obsidian-fix-clasif 1 'cmp .superpowers/minimax/obsidian-fix-clasif/ObsidianSyncTest.php.txt tests/Generador/ObsidianSyncTest.php'
bash $S/verificar.sh obsidian-fix-clasif 1 'cmp .superpowers/minimax/obsidian-fix-clasif/ObsidianSyncOcultosTest.php.txt tests/Generador/ObsidianSyncOcultosTest.php'
bash $S/verificar.sh obsidian-fix-clasif final './vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh obsidian-fix-clasif final './vendor/bin/pint --test generador tests/Generador/ObsidianSyncClasificadorTest.php'
bash $S/verificar.sh obsidian-fix-clasif final 'red-team-fuzzer .'
bash $S/verificar.sh obsidian-fix-clasif final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada: todos con código 0; Pest con todos los tests en verde.

### Criterios de aceptación

- Los tres tests quedan idénticos a sus adjuntos (`cmp` sin salida).
- `git diff feature/obsidian-sync --stat` solo muestra `Configuracion.php`, `Clasificador.php` y los tres tests.
- `Inventario.php` sin cambios.
- PHPStan nivel del repo sin errores nuevos; pint limpio.
- Commit local en español, sin atribución a IA: `git commit --only -- <rutas>`.

## Fuera de alcance

- `generador/Obsidian/Inventario.php` (carril paralelo), incluido `repoGithub` y los remotos no GitHub.
- Editar `~/.config/hefesto/obsidian-sync.json` o la bóveda real: César decide qué va a `incluir`
  (candidatos: hefesto-verticales, ytm-curator-d, informe-graneros, plane-graneros) y si limpia las entradas de
  `excluir` que la regla nueva ya cubre.
- Detectar muni-kit/Codelco por contenido (README, composer) o por la URL completa de remotos no GitHub.
- Push, PR o CI.

Crítica de DeepSeek: sin saldo (27-nov); se sella con `ARQ_CRITICA_PLAN=0` por esa razón.

PLAN_LISTO
