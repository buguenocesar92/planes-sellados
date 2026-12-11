# Plan: el botón «Ver detalle» de la bitácora de la consola lleva su texto visible en el nombre accesible

## Diagnóstico

**El código ya está hecho y conforme** (commit `342b91b`, revisión 2): blobs correctos, prueba Pest con las aserciones del plan, rojo y verde de la tarea 1 registrados, `pint` y los dos escáneres en 0. Lo que falla dos veces es solo la evidencia de la verificación final, por dos causas de entorno:

1. **Tres pruebas de `tests/Generador` fallan por la versión de las herramientas del host, no por el diff.**
   - `tests/Generador/ElProyectoGeneradoTraePwaYTiempoRealTest.php:158` y `tests/Generador/UsarPaqueteCompartidoNoDuplicaRepositoriosTest.php:116` buscan `composer` en el `PATH` con `ExecutableFinder` y corren `composer validate` (`:170-179` y `:137-140`). El Composer 2.8.9 del host calcula otro `content-hash` y responde «The lock file is not up to date» (`verificacion.txt:718-722` y `:773-777`).
   - `tests/Generador/Nucleo/ComandoNewTest.php:492-495` genera un proyecto con `--frontend=inertia-react`, que corre `npm install --package-lock-only`. El npm 10.9.9 del host revienta con «Cannot read properties of null (reading 'edgesOut')» (`verificacion.txt:739-740`).
   - Con Composer 2.11 y npm 11 delante en el `PATH`, esta suite dio 0 fallos el 2026-11-29 en otro worktree; en este todavía no se ha corrido así.
   - Ambos binarios ya están en disco: `/home/cesar/ai-worktrees/dev26/composer/composer.phar` y `/home/cesar/.nvm/versions/node/v24.22.0/bin/` (existen `node` y `lib/node_modules/npm`).
   - `~/bin/carga-segura` entrega al trabajo el `PATH` de quien llama (`carga-segura:16` y `:186`), así que basta exportarlo antes.
2. **Una marca huérfana que una re-corrida no borra.** `verificacion.txt:106` es un `### VERIFICAR inicio` sin `fin` (corrida cortada), seguido en `:107` por la misma línea, que sí terminó (`:795`). `comprobar-entrega.sh:79-80` emite «Verificación interrumpida» por cada `inicio` al que le sigue otro `inicio`, sin importar lo que venga después. La revisión 2 decía que se resolvía re-corriendo, y eso es incorrecto: hay que retirar esa línea vacía, con respaldo y nota.
3. **La compuerta empareja por (tarea, texto exacto del comando)** (`comprobar-entrega.sh:112-114`) y exige que el último bloque de cada par salga con 0 (`:124-130`). La re-corrida debe usar la misma cadena de comando, carácter por carácter; el entorno se cambia exportando variables antes, no dentro del comando.
4. **`vendor/` no existe en este worktree** (se quitó al cerrar la ronda anterior). El enlace simbólico que proponía el plan anterior no sirve: produce «Call to undefined method Illuminate\Container\Container::basePath()» (`verificacion.txt:8`). Tiene que ser una copia real.

Contexto del arreglo ya aplicado, sin cambios: `presets/inertia-react/archivos/resources/js/consola/pages/Eventos.tsx:72` tenía `aria-label` «Ver el detalle del evento del …» sobre un botón cuyo texto visible es «Ver detalle» (WCAG 2.5.3, `label-content-name-mismatch`). Se copiaron los dos archivos del commit `d14a79e` de inventario-graneros.

Reglas de entorno:
- Todo comando pesado va por `~/bin/carga-segura consola-a11y -- <cmd>`, uno a la vez.
- **Prohibido** definir o subir `CARGA_MAX_TRABAJOS` o `CARGA_MAX_HOLGADO`.
- No leer archivos de entorno reales. No tocar `.githooks`.
- Temporales nunca en `/tmp`.
- Nunca `git stash`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es corregir un texto de un atributo, agregar sus pruebas y registrar la verificación con las herramientas correctas; no hay estructura que diseñar.

## Tarea 1 — Prueba roja, y copiar el arreglo de inventario (CUMPLIDA: NO rehacer, NO tocar estos archivos)

Estado: hecha en el commit `342b91b` y aprobada en la revisión 2. Se conserva como contrato. No hay que modificar, reformatear ni volver a commitear ninguno de estos tres archivos:

- `tests/Generador/ElNombreAccesibleDeVerDetalleContieneSuTextoTest.php`
- `presets/inertia-react/archivos/resources/js/consola/pages/Eventos.tsx` — blob `ab501ad2f3105affab41239a40a3aa66e7e98904`
- `presets/inertia-react/archivos/resources/js/consola/pages/Eventos.test.tsx` — blob `97df6bfe255ad09516882db7ca8cc040a077be8d`

Origen de los dos archivos del preset: `git -C /home/cesar/Dev/muni/inventario-graneros show d14a79e:resources/js/consola/pages/<archivo>`.

Prueba, tal como quedó commiteada:

```php
<?php

/**
 * WCAG 2.5.3 (Etiqueta en el nombre) en la bitácora de la consola del preset
 * inertia-react.
 *
 * El botón de cada fila se ve «Ver detalle» y su `aria-label` agrega la fecha
 * para distinguirlo. Si el `aria-label` no CONTIENE el texto visible, axe lo
 * marca `label-content-name-mismatch` y quien maneja la página por voz no
 * puede decir lo que ve. El preset nacía con «Ver el detalle del evento del…»:
 * todo sistema generado heredaba el fallo. Los Vitest del preset no corren en
 * el CI del scaffold, así que esta prueba lee el archivo.
 */
function paginaDeEventosDelPreset(): string
{
    return (string) file_get_contents(
        base_path('presets/inertia-react/archivos/resources/js/consola/pages/Eventos.tsx')
    );
}

it('el nombre accesible del botón de detalle empieza por su texto visible', function () {
    $pagina = paginaDeEventosDelPreset();

    // El botón: su aria-label (plantilla) y, más abajo, su texto visible.
    $encontrado = preg_match(
        '/aria-label=\{`([^`]+)`\}\s+onClick=\{\(\) => setDetalle\(evento\)\}\s*>\s*([^<{]+?)\s*<\/Boton>/u',
        $pagina,
        $partes,
    );

    expect($encontrado)->toBe(1, 'no encuentro el botón de detalle de Eventos.tsx');

    [, $nombre, $visible] = $partes;

    expect($visible)->toBe('Ver detalle');
    expect(str_starts_with($nombre, $visible))->toBeTrue(
        "el nombre accesible «{$nombre}» no empieza por el texto visible «{$visible}»"
    );
    // Sigue distinguiendo una fila de otra.
    expect($nombre)->toContain('${evento.fecha}');
});

it('el preset trae la prueba de cliente que vigila el nombre accesible', function () {
    $ruta = base_path('presets/inertia-react/archivos/resources/js/consola/pages/Eventos.test.tsx');

    expect(file_exists($ruta))->toBeTrue('falta Eventos.test.tsx en el preset');

    $prueba = (string) file_get_contents($ruta);

    expect($prueba)
        ->toContain("getAllByRole('button', { name: /^Ver detalle/ })")
        ->toContain('toContain(visible)');
});
```

Verificación ya registrada en `verificacion.txt`, que no se vuelve a correr:
- Rojo: `:48-93`.
- Verde del Pest de la tarea 1: `:818-827`, exit 0.
- Blobs: `:104-105`, exit 0.
- `pint --test`: `:815-817`, exit 0.
- `red-team-fuzzer .`: `:799-806`, exit 0.
- `universal-pattern-detector --with-semgrep .`: `:807-814`, exit 0.

Criterios de aceptación de la tarea 1, sin cambios y ya cumplidos:
- Las dos pruebas existen y pasan.
- El rojo quedó registrado con `--rojo`.
- Los blobs son los de arriba.
- Hay un solo commit, en español y sin atribución a IA.

## Tarea 2 — Cerrar la verificación final con Composer 2.11 y npm 11, y retirar la marca huérfana

Archivos, y solo estos (ninguno versionado; todos bajo `.superpowers/minimax/consola-a11y-nombre/`):
- NUEVO `entorno.sh`
- NUEVO `notas.md`
- NUEVO `verificacion.antes-de-limpiar.txt` (respaldo)
- `verificacion.txt` (se le quita una sola línea)

**No se toca ningún archivo de código ni de prueba. No hay commit nuevo.**

Cada paso es UN comando de shell completo. Las variables no sobreviven de un comando al siguiente, por eso los pasos 4 a 8 empiezan con `source .superpowers/minimax/consola-a11y-nombre/entorno.sh &&`. Todo se corre desde la raíz del repo: `/home/cesar/ai-worktrees/consola-a11y/scaffold-laravel-filament-pwa`.

### Paso 1. Crear `.superpowers/minimax/consola-a11y-nombre/entorno.sh` con este contenido exacto

```bash
# Entorno de la verificación: Composer 2.11 y npm 11 delante del PATH, temporales fuera de /tmp.
export S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"
export HERRAMIENTAS="$HOME/.cache/consola-a11y/bin"
export TMPDIR="$HOME/.cache/consola-a11y/tmp"
mkdir -p "$HERRAMIENTAS" "$TMPDIR"
export PATH="$HERRAMIENTAS:$HOME/.nvm/versions/node/v24.22.0/bin:$PATH"
```

### Paso 2. Poner Composer 2.11 con el nombre `composer`

```bash
mkdir -p "$HOME/.cache/consola-a11y/bin" && cp /home/cesar/ai-worktrees/dev26/composer/composer.phar "$HOME/.cache/consola-a11y/bin/composer" && chmod +x "$HOME/.cache/consola-a11y/bin/composer"
```

Salida esperada: código 0, sin texto.

### Paso 3. Copia real de `vendor/` (NO enlace simbólico)

```bash
test -e vendor || ~/bin/carga-segura consola-a11y -- cp -a /home/cesar/ai-worktrees/arcop-buscador/scaffold-laravel-filament-pwa/vendor vendor
```

Comprobación: `test -d vendor && test ! -L vendor && php vendor/bin/pest --version` debe dar código 0 e imprimir la versión de Pest.

Si falla, borrar con `rm -rf vendor` e instalar:

```bash
source .superpowers/minimax/consola-a11y-nombre/entorno.sh && ~/bin/carga-segura consola-a11y -- composer install --no-interaction --no-progress
```

### Paso 4. Registrar que las herramientas son las correctas (verificación de la tarea 2)

```bash
source .superpowers/minimax/consola-a11y-nombre/entorno.sh && bash $S/verificar.sh consola-a11y-nombre 2 'composer --version | grep -Eq "version 2\.(1[1-9]|[2-9][0-9])\." && npm --version | grep -Eq "^1[1-9]\."'
```

Salida esperada: código 0.

Si sale distinto de 0, NO seguir: el `PATH` no quedó bien. Revisar el paso 2 y que exista `$HOME/.nvm/versions/node/v24.22.0/bin/npm`. Si no se arregla, escribir `.superpowers/minimax/consola-a11y-nombre/bloqueo.md` con la salida literal de `composer --version` y `npm --version`, y detenerse.

### Paso 5. Retirar la marca huérfana, con respaldo

```bash
D=.superpowers/minimax/consola-a11y-nombre && cp "$D/verificacion.txt" "$D/verificacion.antes-de-limpiar.txt" && awk '/^### VERIFICAR inicio / && $0 == previa { next } { print; previa = $0 }' "$D/verificacion.antes-de-limpiar.txt" > "$D/verificacion.txt"
```

Qué hace: borra una línea `### VERIFICAR inicio …` solo cuando es idéntica a la línea inmediatamente anterior (la huérfana duplicada de `:106`/`:107`). No toca ninguna otra línea.

Comprobación, que se corre a mano y **no** con `verificar.sh`:

```bash
D=.superpowers/minimax/consola-a11y-nombre && test "$(grep -c '^### VERIFICAR inicio ' "$D/verificacion.txt")" = "$(grep -c '^### VERIFICAR fin ' "$D/verificacion.txt")" && test "$(( $(wc -l < "$D/verificacion.antes-de-limpiar.txt") - $(wc -l < "$D/verificacion.txt") ))" = 1 && echo MARCAS_PAREJAS
```

Salida esperada: `MARCAS_PAREJAS`.

Si no la imprime, restaurar con `cp "$D/verificacion.antes-de-limpiar.txt" "$D/verificacion.txt"`, escribir `bloqueo.md` con los dos conteos y detenerse. No editar `verificacion.txt` a mano de ninguna otra forma.

### Paso 6. Re-correr la verificación final con el MISMO texto de comando

Copiar el comando tal cual. No agregar `PATH=…` ni nada dentro de las comillas simples.

```bash
source .superpowers/minimax/consola-a11y-nombre/entorno.sh && bash $S/verificar.sh consola-a11y-nombre final '~/bin/carga-segura consola-a11y -- ./vendor/bin/pest tests/Generador'
```

- Tarda unos 3 minutos, más la espera de cupo de `carga-segura`, que puede ser larga.
- Correrlo en **primer plano**, con el tiempo máximo que permita la herramienta (7200000 ms).
- **No cancelarlo ni lanzarlo en segundo plano**: un corte deja otra marca huérfana.
- No correr ningún otro Pest a la vez.

Salida esperada: última línea de resumen `Tests: … warnings` sin la palabra `failed`, y código 0. Los `warnings` son normales.

Si queda algún `failed`:
- No tocar ni relajar ninguna prueba y no borrar `Eventos.test.tsx`.
- Escribir `.superpowers/minimax/consola-a11y-nombre/bloqueo.md` con el nombre de cada prueba que falla, su mensaje literal y la salida de `composer --version` y `npm --version` (con `entorno.sh` cargado).
- Detenerse. No reintentar con otro texto de comando.

### Paso 7. Comprobar la compuerta sin gastar modelo

```bash
source .superpowers/minimax/consola-a11y-nombre/entorno.sh && D=.superpowers/minimax/consola-a11y-nombre && git diff --name-only f3e4408 > "$D/cambiados.txt" && git diff --name-only HEAD > "$D/sin-commit.txt" && bash $S/comprobar-entrega.sh "$D/plan.md" "$D/verificacion.txt" "$D/cambiados.txt" "$D/sin-commit.txt"; echo "compuerta=$?"
```

Salida esperada: `compuerta=0`, sin ninguna línea de motivos antes.

- Si `plan.md` no está en esa carpeta, usar `/home/cesar/.local/state/minimax-arquitecto/scaffold-laravel-filament-pwa-6027e0d72ee0/consola-a11y-nombre/plan.md`.
- Si imprime motivos, copiarlos literales a `bloqueo.md` y detenerse.

### Paso 8. Escribir `.superpowers/minimax/consola-a11y-nombre/notas.md` con este contenido

```markdown
# Notas de la ronda 3

- Los tres fallos de `tests/Generador` de la ronda 2 eran del entorno: Composer 2.8.9 del host
  («lock file is not up to date») y npm 10.9.9 («Cannot read properties of null (reading 'edgesOut')»).
  Con Composer 2.11 y npm 11 delante en el PATH (entorno.sh) la misma orden sale con código 0.
- Se retiró de verificacion.txt una línea `### VERIFICAR inicio` huérfana (corrida cortada en la ronda 1),
  idéntica a la línea siguiente, que sí terminó. El archivo original está en verificacion.antes-de-limpiar.txt.
- No se cambió ningún archivo versionado en esta ronda.
```

### Paso 9. Dejar el árbol limpio

```bash
test -d vendor && test ! -L vendor && rm -rf vendor; rm -rf "$HOME/.cache/consola-a11y/tmp"; git status --porcelain
```

Salida esperada: `git status --porcelain` no imprime nada.

### Criterios de aceptación de la tarea 2

- El último bloque `tarea=final … cmd=~/bin/carga-segura consola-a11y -- ./vendor/bin/pest tests/Generador` de `verificacion.txt` termina en `exit=0`.
- Hay un bloque `tarea=2` con `exit=0` (paso 4).
- `verificacion.txt` tiene tantas marcas `inicio` como `fin`, y existe `verificacion.antes-de-limpiar.txt` con exactamente una línea más.
- El paso 7 imprime `compuerta=0`.
- `git log --oneline -1` sigue siendo `342b91b`: ningún commit nuevo y ningún archivo versionado modificado.
- `git status --porcelain` está vacío y no existe `vendor`.
- No se hizo push ni se abrió PR.

## Cambios al plan

- **Se elimina la salida «anotar los fallos como previos y seguir».** Era imposible: `comprobar-entrega.sh:124-130` rechaza cualquier par cuyo último bloque no salga con 0, esté anotado o no. El criterio queda en lo que el plan ya pedía primero: código 0. Se alcanza corriendo con las versiones de Composer y npm con las que se generaron los locks.
- **Se elimina la comprobación con `git stash -u`.** `stash` a secas está prohibido en worktrees compartidos y ya no hace falta.
- **Se corrige la instrucción de `vendor`.** El enlace simbólico rompe `base_path()` (`verificacion.txt:8`); ahora es `cp -a`, y se borra al terminar.
- **Marca huérfana.** La revisión 2 decía que se resolvía re-corriendo; `comprobar-entrega.sh:79-80` muestra que no. Se retira la línea duplicada y vacía, con respaldo íntegro y nota. Es la única edición permitida sobre `verificacion.txt`.
- **Se agrega la tarea 2** con su propia verificación (`tarea=2`), porque la compuerta exige un bloque verde por cada `## Tarea N`.
- **La prueba de la tarea 1** se muestra con `'toContain(visible)'` en comillas simples, como quedó commiteada por exigencia de `pint`. La aserción es la misma.

## Fuera de alcance

- Cualquier archivo versionado: los tres del commit `342b91b` no se tocan, y tampoco ninguna prueba de `tests/Generador`, `composer.json`, `composer.lock`, `package.json` ni `package-lock.json`.
- Actualizar el Composer o el npm del host, o el `vendor/` de otro worktree (solo se lee el de `arcop-buscador`).
- Otros componentes de la consola (Marco, Modal, SelectorDeTema, Tabla).
- Hacer que el CI del scaffold corra los Vitest del preset.
- El repo inventario-graneros.
- Volver a correr `pint`, los escáneres o las verificaciones de la tarea 1: ya están en verde y no cambió código.
- Publicar, abrir PR o fusionar (lo hace el arquitecto).

PLAN_LISTO
