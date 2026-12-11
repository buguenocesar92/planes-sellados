# Plan: registro-fix — `registro:tratamiento` con el destino ocupado, y aclaración de bcbac3d

Rama `feature/registro-21719` (worktree `~/ai-worktrees/hefesto-registro-21719`), sobre f63a9f4. Entidad: Hefesto.
Carril de corrección sobre el comando ya aprobado; el contrato con el carril `graduar` (claves del JSON, nombres
de archivo, códigos de salida existentes) **no cambia**.

El test de aceptación es un **adjunto de copia literal**:
`.superpowers/minimax/registro-fix/adjuntos/tests/Feature/RegistroTratamientoSalidaOcupadaTest.php.txt`. Se copia
tal cual a `tests/Feature/RegistroTratamientoSalidaOcupadaTest.php` y no se edita: la verificación lo compara con
`cmp`. Si el test parece incorrecto, se escribe `bloqueo.md` con la razón; no se toca el test.

## Diagnóstico

- `app/Console/Commands/RegistroTratamiento.php:206`: `File::put($ruta, $contenido)` sin comprobar qué hay en
  `$ruta`. Si `$ruta` ya existe como **directorio** (`--salida=x.json` con `x.json` carpeta, o
  `<carpeta>/registro-tratamiento.json|.md` carpeta), `file_put_contents()` emite «Failed to open stream: Is a
  directory», Laravel lo convierte en `ErrorException` y el comando muere con traza
  (`vendor/laravel/framework/src/Illuminate/Filesystem/Filesystem.php:208`). Se llega desde `:138` (JSON) y `:151`
  (Markdown).
- `app/Console/Commands/RegistroTratamiento.php:125`: `File::ensureDirectoryExists($carpeta)` es la variante del
  mismo defecto: si la carpeta de salida (o un tramo de su camino) existe como **archivo regular**, `mkdir()`
  emite «File exists» / «Not a directory» y sale la misma `ErrorException` (`Filesystem.php:689`).
- `app/Console/Commands/RegistroTratamiento.php:135-156`: con `--formato=ambos` se escribe el JSON y después el
  Markdown; si el `.md` está ocupado, el JSON ya quedó escrito y el comando falla a medias.
- `app/Console/Commands/RegistroTratamiento.php:198-209` (`escribir`) ya resuelve el caso hermano del enlace
  simbólico con mensaje y `false` → `Command::INVALID` (`:69-71`): el arreglo sigue esa forma.
- Rojo confirmado por el arquitecto con el adjunto copiado a `tests/Feature/`: los casos de rechazo fallan con
  `ErrorException` (`file_put_contents(...): Failed to open stream: Is a directory`, `mkdir(): File exists`,
  `mkdir(): Not a directory`) y solo pasa «sigue escribiendo cuando el destino .json es un archivo que ya existe».

### Decisión: código de salida `Command::INVALID` (2)

`FAILURE` (1) ya significa, para la compuerta de `graduar`, «el registro se generó y está incompleto» (o «un campo
declarado dos veces»): es un veredicto sobre los **modelos**. Un destino ocupado es un problema del **pedido**
(`--salida` inutilizable), igual que la ruta absoluta, el `..`, el enlace simbólico y `--formato=md` con `.json`,
que ya salen `INVALID`. Mantener esa frontera evita que la compuerta lea un error de invocación como
incumplimiento de la Ley 21.719.

### Nota de historia: aclara bcbac3d

El commit bcbac3d dice «sacar del índice la evidencia de proceso (reporte y verificación)», pero su diff hace lo
contrario: **añade 231 líneas** a `.superpowers/minimax/registro-21719/verificacion.txt` (la evidencia de la
Tarea 3) y no saca nada del índice ni toca `reporte.md`. El retiro real del índice ocurrió después, en 85f3666
(`verificacion.txt`, 573 líneas) y f63a9f4 (`reporte.md`, 125 líneas). No se reescribe la historia: la
aclaración queda en esta nota y en el mensaje del commit de este plan. Estado final correcto: ninguno de los dos
archivos está en el índice.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de causa (una comprobación previa del destino
  antes de crear o escribir); no hay variantes ni acoplamiento que justifiquen un patrón.

## Tarea 1: destino ocupado → mensaje en español e `INVALID`, sin escribir nada

### Archivos

- Crear `tests/Feature/RegistroTratamientoSalidaOcupadaTest.php` copiando **literal** el adjunto (ya está en
  formato Pint).
- Modificar **solo** `app/Console/Commands/RegistroTratamiento.php`.
- No se tocan los otros tests `RegistroTratamiento*`, sus adjuntos, `phpstan.neon` ni `app/Privacidad/Registro/`.

### Contrato

1. **Antes** de crear carpetas o escribir cualquier archivo, `escribe()` comprueba todos los destinos de la
   corrida. Si alguno no sirve: un mensaje por `$this->error()`, `return false` (→ `Command::INVALID`), y el disco
   queda como estaba (ni carpetas nuevas, ni un formato escrito y el otro no).
2. Destino que ya existe como directorio (`is_dir`), sea el `.json` pedido o `registro-tratamiento.json` /
   `registro-tratamiento.md` dentro de la carpeta: el mensaje contiene
   `«<ruta relativa al proyecto>» ya existe como directorio`.
3. Carpeta de salida cuyo camino tiene un tramo que existe y no es carpeta (archivo regular): el mensaje contiene
   `«<ruta relativa de ese tramo>» ya existe y no es una carpeta`.
4. Las rutas de los mensajes nuevos son relativas a `base_path()` (como las escribió quien invocó); no se cambia
   ningún mensaje existente.
5. Nada más cambia: un `.json` que ya existe como **archivo** se sobrescribe como hoy; el rechazo de enlaces
   simbólicos, de rutas fuera del proyecto y de `--formato=md` con `.json` sigue igual y con el mismo código; el
   JSON y el Markdown son byte a byte los de hoy.
6. Sin `try/catch` genérico alrededor de la escritura y sin `@` para silenciar avisos: se pregunta antes. Sin
   `@phpstan-ignore` nuevos.

### Implementación de referencia (probada por el arquitecto: Pint limpio y los 5 tests `RegistroTratamiento*` en verde)

Es una guía; el constructor puede ajustar nombres y forma mientras cumpla el contrato y el test. Añadir
`use Illuminate\Support\Str;`. En `escribe()`, justo después de calcular `$carpeta` y antes de
`File::ensureDirectoryExists($carpeta)`:

```php
        $rutas = self::rutasDeDestino($formato, $destino, $carpeta, $esArchivo);
        $ocupado = self::destinoOcupado($carpeta, $rutas);

        if ($ocupado !== null) {
            $this->error('La salida «'.$salida.'» no sirve: '.$ocupado);

            return false;
        }
```

Los dos bloques de escritura pasan a usar `isset($rutas['json'])` / `$rutas['json']` y `isset($rutas['md'])` /
`$rutas['md']` en lugar de recalcular la ruta. Métodos nuevos:

```php
    /**
     * Los archivos que se van a escribir, por formato.
     *
     * @return array{json?: string, md?: string}
     */
    private static function rutasDeDestino(string $formato, string $destino, string $carpeta, bool $esArchivo): array
    {
        $rutas = [];

        if ($formato === 'json' || $formato === 'ambos') {
            $rutas['json'] = $esArchivo ? $destino : $carpeta.'/registro-tratamiento.json';
        }

        if (! $esArchivo && ($formato === 'md' || $formato === 'ambos')) {
            $rutas['md'] = $carpeta.'/registro-tratamiento.md';
        }

        return $rutas;
    }

    /**
     * Por qué no se puede escribir en el destino, o null si se puede.
     *
     * Se pregunta ANTES de crear o escribir nada: un destino que ya existe
     * como directorio, o una carpeta cuyo camino pasa por un archivo, hacen
     * fallar a `mkdir()` y a `file_put_contents()` con un aviso de PHP que
     * Laravel convierte en excepción, y con `ambos` dejarían un formato
     * escrito y el otro no.
     *
     * @param  array{json?: string, md?: string}  $rutas
     */
    private static function destinoOcupado(string $carpeta, array $rutas): ?string
    {
        for ($actual = $carpeta; ! is_dir($actual) && $actual !== dirname($actual); $actual = dirname($actual)) {
            if (file_exists($actual) || is_link($actual)) {
                return '«'.self::relativa($actual).'» ya existe y no es una carpeta.';
            }
        }

        foreach ($rutas as $ruta) {
            if (is_dir($ruta)) {
                return '«'.self::relativa($ruta).'» ya existe como directorio y el registro es un archivo.';
            }
        }

        return null;
    }

    /**
     * La ruta como se escribe desde la raíz del proyecto, para los mensajes.
     */
    private static function relativa(string $ruta): string
    {
        return Str::after($ruta, base_path().DIRECTORY_SEPARATOR);
    }
```

### Test (se copia primero)

```bash
cp .superpowers/minimax/registro-fix/adjuntos/tests/Feature/RegistroTratamientoSalidaOcupadaTest.php.txt tests/Feature/RegistroTratamientoSalidaOcupadaTest.php
```

Casos (7 tests, uno con dataset de 3 → 9 casos): `x.json` es directorio; lo mismo con `--estricto` y formato por
defecto (como llama la compuerta); `registro-tratamiento.json` es directorio; `registro-tratamiento.md` es
directorio; con `ambos` y el `.md` ocupado no queda el JSON escrito; el camino pasa por un archivo regular (la
carpeta misma, una subcarpeta, un `.json` debajo); y un `.json` que ya es archivo se sigue sobrescribiendo.

### Verificación

```bash
V=~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh
bash $V registro-fix 1 --rojo 'php -d memory_limit=1G ./vendor/bin/pest tests/Feature/RegistroTratamientoSalidaOcupadaTest.php'
# … implementar …
bash $V registro-fix 1 'php -d memory_limit=1G ./vendor/bin/pest tests/Feature/RegistroTratamientoSalidaOcupadaTest.php'
bash $V registro-fix 1 'php -d memory_limit=1G ./vendor/bin/pest tests/Feature/RegistroTratamientoTest.php tests/Feature/RegistroTratamientoDeFabricaTest.php tests/Feature/RegistroTratamientoSalidaTest.php tests/Feature/RegistroTratamientoSalidaSeguraTest.php'
bash $V registro-fix 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $V registro-fix 1 './vendor/bin/pint --test app/Console/Commands/RegistroTratamiento.php tests/Feature/RegistroTratamientoSalidaOcupadaTest.php'
bash $V registro-fix 1 'cmp .superpowers/minimax/registro-fix/adjuntos/tests/Feature/RegistroTratamientoSalidaOcupadaTest.php.txt tests/Feature/RegistroTratamientoSalidaOcupadaTest.php'
```

PHPStan se corre **completo** (sin rutas): acotado a archivos falla por un patrón de ignore no usado del preset
inertia-react, que no es de este carril. Es pesado: el constructor ya corre dentro de `~/bin/carga-segura` (no se vuelve a envolver); un
trabajo pesado a la vez. Si la
suite pidiera `APP_KEY`, exportar una clave efímera en el entorno; nunca escribirla en el repo ni leer `.env`.

Salida esperada: rojo ≠ 0 (hoy: `ErrorException` «Failed to open stream: Is a directory» / «mkdir(): File
exists»); después `Tests: 9 passed` en el test nuevo y los cuatro tests previos en verde sin editarse (31 casos);
PHPStan `[OK] No errors`; Pint `passed`; `cmp` sin salida y código 0.

### Criterios de aceptación

- El test nuevo es idéntico al adjunto y está en verde; los cuatro tests `RegistroTratamiento*` previos siguen en
  verde sin haberse tocado.
- Ningún camino de `--salida` ocupado deja escapar una excepción ni traza: mensaje en español e `INVALID`.
- Con un destino ocupado no se crea ni modifica nada en disco.
- PHPStan nivel 8 sin errores, sin `@phpstan-ignore` nuevos, `phpstan.neon` intacto; Pint limpio.
- Un commit local con `git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- app/Console/Commands/RegistroTratamiento.php tests/Feature/RegistroTratamientoSalidaOcupadaTest.php`,
  mensaje en español con el porqué, sin atribución a IA. `verificacion.txt` y `reporte.md` **no se commitean**.

## Verificación final

```bash
V=~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh
bash $V registro-fix final 'php -d memory_limit=1G ./vendor/bin/pest tests/Feature/RegistroTratamientoTest.php tests/Feature/RegistroTratamientoDeFabricaTest.php tests/Feature/RegistroTratamientoSalidaTest.php tests/Feature/RegistroTratamientoSalidaSeguraTest.php tests/Feature/RegistroTratamientoSalidaOcupadaTest.php'
bash $V registro-fix final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $V registro-fix final './vendor/bin/pint --test app tests/Feature/RegistroTratamientoSalidaOcupadaTest.php'
bash $V registro-fix final 'cmp .superpowers/minimax/registro-fix/adjuntos/tests/Feature/RegistroTratamientoSalidaOcupadaTest.php.txt tests/Feature/RegistroTratamientoSalidaOcupadaTest.php'
bash $V registro-fix final 'test ! -e graduacion && test ! -e docs/legal'
bash $V registro-fix final 'red-team-fuzzer .'
bash $V registro-fix final 'universal-pattern-detector --with-semgrep .'
```

Esperado: Pest `Tests: 40 passed`; PHPStan `[OK] No errors`; Pint limpio; `cmp` código 0; los tests no dejan
`graduacion/` ni `docs/legal/`; `red-team-fuzzer` y `universal-pattern-detector` con código 0 (un hallazgo alto
del diff se corrige; uno ajeno al diff se anota en `reporte.md` sin tocarlo).

## Fuera de alcance

- Reescribir historia (rebase, amend de commits previos): bcbac3d se aclara en este plan, no se edita.
- `CHANGELOG.md`, README, spec, `phpstan.neon`, `app/Privacidad/Registro/`, los tests y adjuntos ya sellados de
  `registro-21719`, el carril `graduar`, `generador/`, `.github/`.
- Errores de permisos o de disco lleno al escribir, y carreras entre la comprobación y la escritura: no se
  cubren acá.
- Cambiar mensajes o códigos de salida existentes; escritura atómica del par JSON/Markdown.
- Push, PR, merge, `gh auth switch`. Leer `.env`.

PLAN_LISTO
