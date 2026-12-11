## Diagnóstico

- La subida de dependencias ya está implementada en el commit `fa10eb5a`: `composer.json:19` exige `filament/filament ^5.12.3`; el lock contiene Filament `v5.12.4` (`composer.lock:1852-1853`), Livewire `v4.4.10` (`composer.lock:4589-4590`) y `league/csv 9.30.1` (`composer.lock:3983-3984`). Los 25 assets regenerados de `public/js/filament/**` y `public/css/filament/**` están incluidos en ese commit.
- La base `origin/develop` tenía Filament `v5.11.0`, Livewire `v4.4.8`, `league/csv 9.29.1` y PHPStan `2.3.1`. La resolución implementada movió 36 paquetes, sin instalaciones ni bajas, mantuvo Symfony en 8.1, Laravel en `v13.42.0` y `filament-shield` en `4.2.0`.
- La adaptación de Livewire ya está implementada en `47bb7507`. El helper conserva la ruta resuelta y escribe `memo.route` en el orden exacto `uri`, `domain` (`tests/Feature/MfaProtegeAccionesTest.php:131-149`). Es necesario porque Livewire compara el contexto con `!==` y aborta con 404 si difiere (`vendor/livewire/livewire/src/Mechanisms/PersistentMiddleware/PersistentMiddleware.php:188-195,215-222`).
- El paquete interno y la documentación ya están alineados en `f677959d`: `packages/hefesto-php/composer.json:21,30`, `packages/hefesto-php/README.md:80-82` y `CLAUDE.md:417-427`.
- Los archivos de producto anteriores están limpios. La única modificación versionada observada está dentro del cuaderno `.superpowers/minimax/filament-5-12-2-seguridad/plan.md`; no forma parte del producto y no debe incluirse en ningún commit de implementación.
- La migración `database/migrations/2026_08_18_120000_create_personas_table.php:82-90` usa `REGEXP_REPLACE` para todo driver distinto de PostgreSQL. SQLite no proporciona esa función, por lo que cualquier Feature test que ejecute las migraciones falla antes de alcanzar las aserciones de MFA.
- `revision-2.md:1-3` repite tres defectos de trazabilidad:
  1. No se registró el `--dry-run` antes del update real.
  2. Se sustituyó SQLite por Docker/MariaDB de otra sesión.
  3. Se eliminó manualmente un bloque fallido de `verificacion.txt`.
- `reporte.md:79-101` reconoce la eliminación manual; `reporte.md:142-166` documenta el uso prohibido de Docker; `reporte.md:176-192` atribuye validez a esos resultados. Esas secciones deben corregirse.
- Actualmente no existe `.superpowers/minimax/filament-5-12-2-seguridad/verificacion.txt`. Esto permite regenerarlo desde cero. Si reaparece antes de implementar este plan, se archivará sin editarlo.
- El trabajo pendiente no agrega código de producto: reconstruye evidencia y corrige el reporte ignorado por Git. El diff de producto restante es 0 KB.

## Patrones de diseño (Refactoring Guru)

**No**: se conserva una actualización de dependencias y un helper de prueba ya implementados; no se introduce una estructura de clases ni variabilidad de comportamiento que justifique un patrón.

## Cambios al plan

- Se conserva sin cambios el criterio funcional de MFA, pero se elimina como requisito local imposible que Pest termine verde sobre SQLite. La evidencia local válida será el fallo exclusivo `no such function: REGEXP_REPLACE`; la ejecución funcional con MariaDB queda para el CI del PR, tal como permitía el fallback original. No se usará Docker local.
- La evidencia de la Tarea 1 se reconstruirá desde un snapshot temporal de `fa10eb5a^`, sin retroceder ni modificar la rama actual. El `--dry-run` y el update real se ejecutarán, en ese orden, dentro de ese snapshot.
- `verificacion.txt` será creado y anexado exclusivamente por `verificar.sh`. Un fallo de escritura o escapado se conserva; después se ejecuta el comando corregido como un bloque nuevo. Nunca se borra ni reescribe un bloque.

## Tarea 1: Conservar la subida y reconstruir el ensayo previo

Archivos:

- No modificar: `composer.json`, `composer.lock`, `public/js/filament/**`, `public/css/filament/**`.
- Crear exclusivamente mediante `verificar.sh`: `.superpowers/minimax/filament-5-12-2-seguridad/verificacion.txt`.
- Temporal no versionado: `/tmp/hefesto-filament-5122-evidencia-revision-2`.

### Preparación exacta

Desde la raíz del repo:

```bash
EVIDENCIA=.superpowers/minimax/filament-5-12-2-seguridad
ANTERIOR="$EVIDENCIA/verificacion-comprometida-revision-2.txt"

if [ -e "$EVIDENCIA/verificacion.txt" ]; then
    test ! -e "$ANTERIOR"
    mv -- "$EVIDENCIA/verificacion.txt" "$ANTERIOR"
fi

TEMPORAL=/tmp/hefesto-filament-5122-evidencia-revision-2
test ! -e "$TEMPORAL"
mkdir -m 700 "$TEMPORAL"
git archive fa10eb5a^ | tar -x -C "$TEMPORAL"
(
    cd "$TEMPORAL"
    composer require "filament/filament:^5.12.3" --no-update --no-interaction
)
```

No usar `git reset`, `git checkout`, `git restore` ni editar el lock de la rama actual.

### Rojo completo

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 1 --rojo 'cd /tmp/hefesto-filament-5122-evidencia-revision-2 && composer audit --locked --format=plain'
```

Salida esperada: código interno distinto de 0 y avisos para paquetes `filament/*`.

### Ensayo obligatorio, antes del update real

Ejecutar este bloque como una sola línea de verificación:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 1 'cd /tmp/hefesto-filament-5122-evidencia-revision-2 && set -o pipefail; OUT=/tmp/hefesto-filament-5122-evidencia-revision-2/dry-run.out; ~/bin/carga-segura hf5122-evidencia-dry -- composer update "filament/*" livewire/livewire league/csv --with-dependencies --with symfony/clock:~8.1.0 --with symfony/console:~8.1.0 --with symfony/css-selector:~8.1.0 --with symfony/error-handler:~8.1.0 --with symfony/event-dispatcher:~8.1.0 --with symfony/filesystem:~8.1.0 --with symfony/finder:~8.1.0 --with symfony/html-sanitizer:~8.1.0 --with symfony/http-foundation:~8.1.0 --with symfony/http-kernel:~8.1.0 --with symfony/mailer:~8.1.0 --with symfony/mime:~8.1.0 --with symfony/options-resolver:~8.1.0 --with symfony/process:~8.1.0 --with symfony/psr-http-message-bridge:~8.1.0 --with symfony/routing:~8.1.0 --with symfony/string:~8.1.0 --with symfony/translation:~8.1.0 --with symfony/uid:~8.1.0 --with symfony/var-dumper:~8.1.0 --with symfony/yaml:~8.1.0 --with "league/csv:^9.30.0" --no-interaction --no-scripts --dry-run 2>&1 | tee "$OUT"; RC=${PIPESTATUS[0]}; test "$RC" -eq 0; grep -Fq "Lock file operations: 0 installs, 36 updates, 0 removals" "$OUT"; ! grep -Eq "symfony/[^ ]+ .*=> v?8\.2\." "$OUT"; ! grep -Eq "Upgrading (laravel/framework|bezhansalleh/filament-shield)" "$OUT"; awk '"'"'/ - Upgrading / { old=$4; new=$6; gsub(/[^0-9.]/,"",old); gsub(/[^0-9.]/,"",new); split(old,a,"."); split(new,b,"."); if (a[1] != b[1]) bad=1 } END { exit bad }'"'"' "$OUT"'
```

Salida esperada:

```text
Lock file operations: 0 installs, 36 updates, 0 removals
```

El bloque debe terminar en 0. Si falla cualquier aserción, detenerse sin ejecutar el update real.

### Update real reconstruido

Solo después del bloque anterior:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 1 'cd /tmp/hefesto-filament-5122-evidencia-revision-2 && ~/bin/carga-segura hf5122-evidencia-update -- composer update "filament/*" livewire/livewire league/csv --with-dependencies --with symfony/clock:~8.1.0 --with symfony/console:~8.1.0 --with symfony/css-selector:~8.1.0 --with symfony/error-handler:~8.1.0 --with symfony/event-dispatcher:~8.1.0 --with symfony/filesystem:~8.1.0 --with symfony/finder:~8.1.0 --with symfony/html-sanitizer:~8.1.0 --with symfony/http-foundation:~8.1.0 --with symfony/http-kernel:~8.1.0 --with symfony/mailer:~8.1.0 --with symfony/mime:~8.1.0 --with symfony/options-resolver:~8.1.0 --with symfony/process:~8.1.0 --with symfony/psr-http-message-bridge:~8.1.0 --with symfony/routing:~8.1.0 --with symfony/string:~8.1.0 --with symfony/translation:~8.1.0 --with symfony/uid:~8.1.0 --with symfony/var-dumper:~8.1.0 --with symfony/yaml:~8.1.0 --with "league/csv:^9.30.0" --no-interaction --no-scripts'
```

Salida esperada: `0 installs, 36 updates, 0 removals`.

### Prueba completa del contrato del lock

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 1 'python3 -c "import json; l=json.load(open(\"composer.lock\")); v={p[\"name\"]:tuple(int(x) for x in p[\"version\"].lstrip(\"v\").split(\".\")[:3]) for p in l[\"packages\"]+l[\"packages-dev\"] if p[\"version\"].lstrip(\"v\")[:1].isdigit()}; f=[n for n in v if n.startswith(\"filament/\") and n != \"filament/upgrade\"]; assert f and all(v[n] >= (5,12,3) for n in f); assert v[\"livewire/livewire\"] >= (4,4,10); assert v[\"league/csv\"] >= (9,30,0); assert v[\"bezhansalleh/filament-shield\"][:2] == (4,2); s={n:x for n,x in v.items() if n.startswith(\"symfony/\") and x[0] == 8}; assert s and all(x[:2] == (8,1) for x in s.values()); print(\"versiones-ok\")"'
```

Después:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 1 'cmp /tmp/hefesto-filament-5122-evidencia-revision-2/composer.lock composer.lock && echo lock-reproducido'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 1 'composer audit --locked --format=plain'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 1 'composer audit --locked --no-dev --format=plain'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 1 'composer validate --no-check-publish'
```

Salidas esperadas: `versiones-ok`, `lock-reproducido`, dos veces `No security vulnerability advisories found` y validación exitosa.

### Criterios de aceptación

- El primer comando Composer que propone cambios contiene `--dry-run`.
- El bloque `hf5122-evidencia-dry` aparece antes que `hf5122-evidencia-update`.
- Se registran exactamente 0 instalaciones, 36 actualizaciones y 0 bajas.
- No aparece Symfony 8.2 ni un salto mayor.
- El lock reproducido coincide byte a byte con el lock versionado.
- La rama actual conserva `fa10eb5a`; no se crea otro commit de dependencias.

## Tarea 2: Conservar `memo.route` y registrar el límite de SQLite

Archivos:

- No modificar: `tests/Feature/MfaProtegeAccionesTest.php`.
- Anexar únicamente mediante `verificar.sh`: `verificacion.txt`.

Las firmas y fragmentos que deben permanecer exactamente son:

```php
function actualizacionLivewireDesde(array $snapshotBase, string $path): TestResponse
{
    try {
        $ruta = app('router')->getRoutes()->match(Request::create($path, 'GET'));
    } catch (NotFoundHttpException) {
        throw new RuntimeException(
            "«{$path}» no resuelve contra ninguna ruta de este proyecto. Livewire no "
            .'reaplicaría ningún middleware desde ahí y estas comprobaciones darían '
            .'verde sin probar nada: usa una ruta que exista (php artisan route:list).'
        );
    }

    $snapshot = $snapshotBase;
    $snapshot['memo']['path'] = ltrim($path, '/');
    $snapshot['memo']['method'] = 'GET';
    $snapshot['memo']['route'] = ['uri' => $ruta->uri(), 'domain' => $ruta->getDomain()];
    unset($snapshot['checksum']);
    $snapshot['checksum'] = Checksum::generate($snapshot);

    return test()->withHeaders(['X-Livewire' => 'true'])
        ->postJson(app(HandleRequests::class)->getUpdateUri(), [
            'components' => [[
                'snapshot' => json_encode($snapshot),
                'updates' => [],
                'calls' => [],
            ]],
        ]);
}
```

Pruebas TDD completas que deben conservarse:

```php
it('sin el segundo factor, una acción real del panel no llega a ejecutarse', function () {
    $snapshot = snapshotDeSesionSinVerificar();

    actualizacionLivewireDesde($snapshot, '/admin/usuarios')
        ->assertRedirect(route('mfa.verify'));
});

it('verificado el segundo factor, la acción real del panel sí pasa', function () {
    $snapshot = snapshotDeSesionSinVerificar();

    session()->put('auth.two_factor_verified', true);

    actualizacionLivewireDesde($snapshot, '/admin/usuarios')->assertOk();
});

it('la propia pantalla de verificación nunca queda bloqueada', function () {
    $snapshot = snapshotDeSesionSinVerificar();

    actualizacionLivewireDesde($snapshot, '/verificar-mfa')->assertOk();
});
```

### Verificación verde del contrato fuente

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 2 'python3 -c "from pathlib import Path; s=Path(\"tests/Feature/MfaProtegeAccionesTest.php\").read_text(); required=[\"\\$ruta = app(\\x27router\\x27)->getRoutes()->match(Request::create(\\$path, \\x27GET\\x27));\", \"\\$snapshot[\\x27memo\\x27][\\x27route\\x27] = [\\x27uri\\x27 => \\$ruta->uri(), \\x27domain\\x27 => \\$ruta->getDomain()];\", \"->assertRedirect(route(\\x27mfa.verify\\x27));\", \"->assertOk();\"]; assert all(x in s for x in required); print(\"memo-route-ok\")"'
```

Salida esperada: `memo-route-ok`.

### Ejecución local exacta, sin Docker

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 2 --rojo 'set -o pipefail; OUT=/tmp/hf5122-mfa-sqlite.out; ~/bin/carga-segura hf5122-pest-sqlite -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: php -d memory_limit=1G ./vendor/bin/pest tests/Feature/MfaProtegeAccionesTest.php 2>&1 | tee "$OUT"; RC=${PIPESTATUS[0]}; if [ "$RC" -ne 0 ] && grep -Fq "no such function: REGEXP_REPLACE" "$OUT"; then exit "$RC"; fi; exit 0'
```

Salida esperada: fallo de migración que contenga exclusivamente como causa raíz:

```text
no such function: REGEXP_REPLACE
```

`verificar.sh --rojo` debe terminar en 0. No ejecutar una alternativa MariaDB local.

### Criterios de aceptación

- `tests/Feature/MfaProtegeAccionesTest.php` permanece idéntico a `47bb7507`.
- El test usa `$this->postJson()` contra el endpoint real; no se reemplaza por `Livewire::test()`, porque este último deshabilita middleware.
- La ejecución SQLite queda registrada, incluido su código de salida real.
- No aparece ningún comando Docker ni una conexión MariaDB en el nuevo registro.
- La prueba funcional verde con MariaDB queda como compuerta del CI del PR.

## Tarea 3: Conservar paquete, documentación y verificaciones estáticas

Archivos:

- No modificar: `packages/hefesto-php/composer.json`, `packages/hefesto-php/README.md`, `CLAUDE.md`.
- Anexar mediante `verificar.sh`: `verificacion.txt`.

Contratos exactos:

- `packages/hefesto-php/composer.json`: constraint y texto `^5.12.3`.
- `packages/hefesto-php/README.md`: “probado con `^5.12.3`”.
- `CLAUDE.md`: Livewire `v4.4.10` y Filament `v5.12.4`.

### Prueba completa de alineación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 3 'python3 -c "import json; from pathlib import Path; p=json.loads(Path(\"packages/hefesto-php/composer.json\").read_text()); assert p[\"require-dev\"][\"filament/filament\"] == \"^5.12.3\"; assert \"probado con ^5.12.3\" in p[\"suggest\"][\"filament/filament\"]; assert \"`^5.12.3`\" in Path(\"packages/hefesto-php/README.md\").read_text(); c=Path(\"CLAUDE.md\").read_text(); assert \"| livewire/livewire | `v4.4.10` |\" in c; assert \"| filament/filament | `v5.12.4` |\" in c; print(\"paquete-ok\")"'
```

Salida esperada: `paquete-ok`.

### Verificaciones exactas

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 3 '~/bin/carga-segura hf5122-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 3 './vendor/bin/pint --format agent tests/Feature/MfaProtegeAccionesTest.php && git diff --exit-code -- tests/Feature/MfaProtegeAccionesTest.php'
```

Salidas esperadas: `[OK] No errors`, resultado Pint exitoso y ningún diff.

Registrar también la suite acotada exclusivamente en SQLite:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 3 --rojo 'set -o pipefail; OUT=/tmp/hf5122-panel-sqlite.out; ~/bin/carga-segura hf5122-panel-sqlite -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: php -d memory_limit=1G ./vendor/bin/pest tests/Feature/MfaProtegeAccionesTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php tests/Feature/LimiteDeIntentosDelPanelTest.php tests/Feature/ArquitecturaDelPanelTest.php tests/Feature/PanelComoUnaSolaAplicacionTest.php tests/Feature/SinCdnDeTercerosTest.php tests/Feature/ArcopListoTest.php 2>&1 | tee "$OUT"; RC=${PIPESTATUS[0]}; if [ "$RC" -ne 0 ] && grep -Fq "no such function: REGEXP_REPLACE" "$OUT"; then exit "$RC"; fi; exit 0'
```

Finalmente:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad final 'universal-pattern-detector --with-semgrep .'
```

Salidas esperadas:

- `red-team-fuzzer`: 0 hallazgos ALTOS y código 0.
- `universal-pattern-detector`: 0 ALTOS y código 0. Los MEDIOS/BAJOS de assets publicados por Filament se documentan, pero no se editan.

### Criterios de aceptación

- Los tres archivos permanecen idénticos a `f677959d`.
- PHPStan no informa errores.
- Pint no genera cambios.
- La suite SQLite falla únicamente por `REGEXP_REPLACE`.
- Ambos escáneres terminan en 0.
- No se crea un commit adicional de producto.

## Tarea 4: Corregir el reporte y sellar la integridad de la evidencia

Archivos:

- Modificar: `.superpowers/minimax/filament-5-12-2-seguridad/reporte.md`.
- Validar, pero nunca editar manualmente: `.superpowers/minimax/filament-5-12-2-seguridad/verificacion.txt`.
- Conservar si existe: `verificacion-comprometida-revision-2.txt`.

Cambios exactos en `reporte.md`:

1. Eliminar completa la sección “Una marca de verificación retirada de `verificacion.txt`”.
2. Eliminar toda afirmación de que Docker/MariaDB local validó Pest.
3. Sustituirla por estos hechos:
   - el registro anterior fue descartado como evidencia y, si existía, archivado sin editar;
   - el nuevo `verificacion.txt` fue creado exclusivamente por `verificar.sh`;
   - el `--dry-run` se ejecutó desde `fa10eb5a^` antes del update reproducido;
   - SQLite falla por `REGEXP_REPLACE`;
   - las pruebas funcionales MariaDB quedan para CI;
   - no se usó Docker.
4. No afirmar “46 passed” ni “7 passed” como resultado local de esta reconstrucción.
5. Conservar la tabla de los 36 paquetes y la lista de assets, porque corresponden al lock y a los commits actuales.

### Prueba completa de integridad

Ejecutar como última llamada a `verificar.sh`:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad final 'python3 -c "from pathlib import Path; import re; t=Path(\".superpowers/minimax/filament-5-12-2-seguridad/verificacion.txt\").read_text(); starts=len(re.findall(r\"^### VERIFICAR inicio\",t,re.M)); ends=len(re.findall(r\"^### VERIFICAR fin\",t,re.M)); assert starts == ends + 1; assert t.index(\"hf5122-evidencia-dry\") < t.index(\"hf5122-evidencia-update\"); assert \"Lock file operations: 0 installs, 36 updates, 0 removals\" in t; assert \"DB_CONNECTION=sqlite\" in t; assert \"memo-route-ok\" in t; forbidden=[\"do\"+\"cker\",\"DB_CONNECTION=ma\"+\"riadb\"]; assert all(x not in t for x in forbidden); print(\"evidencia-integra\")"'
```

Salida esperada: `evidencia-integra`. Tras finalizar la llamada, el número de marcas `inicio` y `fin` debe quedar igual.

Verificar el reporte:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad final 'python3 -c "from pathlib import Path; r=Path(\".superpowers/minimax/filament-5-12-2-seguridad/reporte.md\").read_text(); forbidden=[\"marca de verificación retirada\",\"u5-\"+\"mariadb\",\"46 passed\"]; assert all(x not in r for x in forbidden); assert \"REGEXP_REPLACE\" in r; assert \"CI\" in r; print(\"reporte-ok\")"'
```

Cierre:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad final 'composer audit --locked --format=plain'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad final 'test -z "$(git status --porcelain -- composer.json composer.lock app config public resources routes tests packages CLAUDE.md)" && echo producto-limpio'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad final 'git log --format=%B origin/develop..HEAD | grep -ciE "co-authored|generated with" | grep -qx 0 && echo sin-atribucion'
```

Salidas esperadas: auditoría sin avisos, `producto-limpio` y `sin-atribucion`.

Solo después de completar toda la evidencia temporal:

```bash
test "/tmp/hefesto-filament-5122-evidencia-revision-2" = "/tmp/hefesto-filament-5122-evidencia-revision-2"
rm -rf -- /tmp/hefesto-filament-5122-evidencia-revision-2
```

### Criterios de aceptación

- No se usa `>`, `>>`, `sed -i`, un editor ni `apply_patch` sobre `verificacion.txt`.
- Todos los bloques fallidos generados durante esta ejecución permanecen junto a sus repeticiones.
- El `--dry-run` aparece antes del update.
- No hay comandos Docker ni conexiones MariaDB locales en el registro nuevo.
- `reporte.md` ya no reivindica evidencia retirada o prohibida.
- Los commits `fa10eb5a`, `47bb7507` y `f677959d` permanecen intactos.

## Fuera de alcance

- Cambiar nuevamente `composer.json`, `composer.lock` o los assets publicados por Filament.
- Symfony 8.2, Laravel, Livewire 5 o `filament-shield` fuera de `~4.2.0`.
- Modificar la migración para hacerla compatible con SQLite.
- Crear funciones SQLite artificiales para eludir `REGEXP_REPLACE`.
- Docker, contenedores, bases o credenciales de otras sesiones.
- Editar los assets minificados para responder a hallazgos MEDIOS/BAJOS.
- Suite Feature completa con MariaDB, Playwright, navegador o E2E local.
- Push, PR, merge, tag y despliegue.
- Leer o mostrar `.env`, llaves, certificados, credenciales o variables secretas.
- Reescribir o aplastar los tres commits de producto ya cumplidos.

PLAN_LISTO
## Diagnóstico

- La subida de dependencias ya está implementada en el commit `fa10eb5a`: `composer.json:19` exige `filament/filament ^5.12.3`; el lock contiene Filament `v5.12.4` (`composer.lock:1852-1853`), Livewire `v4.4.10` (`composer.lock:4589-4590`) y `league/csv 9.30.1` (`composer.lock:3983-3984`). Los 25 assets regenerados de `public/js/filament/**` y `public/css/filament/**` están incluidos en ese commit.
- La base `origin/develop` tenía Filament `v5.11.0`, Livewire `v4.4.8`, `league/csv 9.29.1` y PHPStan `2.3.1`. La resolución implementada movió 36 paquetes, sin instalaciones ni bajas, mantuvo Symfony en 8.1, Laravel en `v13.42.0` y `filament-shield` en `4.2.0`.
- La adaptación de Livewire ya está implementada en `47bb7507`. El helper conserva la ruta resuelta y escribe `memo.route` en el orden exacto `uri`, `domain` (`tests/Feature/MfaProtegeAccionesTest.php:131-149`). Es necesario porque Livewire compara el contexto con `!==` y aborta con 404 si difiere (`vendor/livewire/livewire/src/Mechanisms/PersistentMiddleware/PersistentMiddleware.php:188-195,215-222`).
- El paquete interno y la documentación ya están alineados en `f677959d`: `packages/hefesto-php/composer.json:21,30`, `packages/hefesto-php/README.md:80-82` y `CLAUDE.md:417-427`.
- Los archivos de producto anteriores están limpios. La única modificación versionada observada está dentro del cuaderno `.superpowers/minimax/filament-5-12-2-seguridad/plan.md`; no forma parte del producto y no debe incluirse en ningún commit de implementación.
- La migración `database/migrations/2026_08_18_120000_create_personas_table.php:82-90` usa `REGEXP_REPLACE` para todo driver distinto de PostgreSQL. SQLite no proporciona esa función, por lo que cualquier Feature test que ejecute las migraciones falla antes de alcanzar las aserciones de MFA.
- `revision-2.md:1-3` repite tres defectos de trazabilidad:
  1. No se registró el `--dry-run` antes del update real.
  2. Se sustituyó SQLite por Docker/MariaDB de otra sesión.
  3. Se eliminó manualmente un bloque fallido de `verificacion.txt`.
- `reporte.md:79-101` reconoce la eliminación manual; `reporte.md:142-166` documenta el uso prohibido de Docker; `reporte.md:176-192` atribuye validez a esos resultados. Esas secciones deben corregirse.
- Actualmente no existe `.superpowers/minimax/filament-5-12-2-seguridad/verificacion.txt`. Esto permite regenerarlo desde cero. Si reaparece antes de implementar este plan, se archivará sin editarlo.
- El trabajo pendiente no agrega código de producto: reconstruye evidencia y corrige el reporte ignorado por Git. El diff de producto restante es 0 KB.

## Patrones de diseño (Refactoring Guru)

**No**: se conserva una actualización de dependencias y un helper de prueba ya implementados; no se introduce una estructura de clases ni variabilidad de comportamiento que justifique un patrón.

## Cambios al plan

- Se conserva sin cambios el criterio funcional de MFA, pero se elimina como requisito local imposible que Pest termine verde sobre SQLite. La evidencia local válida será el fallo exclusivo `no such function: REGEXP_REPLACE`; la ejecución funcional con MariaDB queda para el CI del PR, tal como permitía el fallback original. No se usará Docker local.
- La evidencia de la Tarea 1 se reconstruirá desde un snapshot temporal de `fa10eb5a^`, sin retroceder ni modificar la rama actual. El `--dry-run` y el update real se ejecutarán, en ese orden, dentro de ese snapshot.
- `verificacion.txt` será creado y anexado exclusivamente por `verificar.sh`. Un fallo de escritura o escapado se conserva; después se ejecuta el comando corregido como un bloque nuevo. Nunca se borra ni reescribe un bloque.

## Tarea 1: Conservar la subida y reconstruir el ensayo previo

Archivos:

- No modificar: `composer.json`, `composer.lock`, `public/js/filament/**`, `public/css/filament/**`.
- Crear exclusivamente mediante `verificar.sh`: `.superpowers/minimax/filament-5-12-2-seguridad/verificacion.txt`.
- Temporal no versionado: `/tmp/hefesto-filament-5122-evidencia-revision-2`.

### Preparación exacta

Desde la raíz del repo:

```bash
EVIDENCIA=.superpowers/minimax/filament-5-12-2-seguridad
ANTERIOR="$EVIDENCIA/verificacion-comprometida-revision-2.txt"

if [ -e "$EVIDENCIA/verificacion.txt" ]; then
    test ! -e "$ANTERIOR"
    mv -- "$EVIDENCIA/verificacion.txt" "$ANTERIOR"
fi

TEMPORAL=/tmp/hefesto-filament-5122-evidencia-revision-2
test ! -e "$TEMPORAL"
mkdir -m 700 "$TEMPORAL"
git archive fa10eb5a^ | tar -x -C "$TEMPORAL"
(
    cd "$TEMPORAL"
    composer require "filament/filament:^5.12.3" --no-update --no-interaction
)
```

No usar `git reset`, `git checkout`, `git restore` ni editar el lock de la rama actual.

### Rojo completo

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 1 --rojo 'cd /tmp/hefesto-filament-5122-evidencia-revision-2 && composer audit --locked --format=plain'
```

Salida esperada: código interno distinto de 0 y avisos para paquetes `filament/*`.

### Ensayo obligatorio, antes del update real

Ejecutar este bloque como una sola línea de verificación:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 1 'cd /tmp/hefesto-filament-5122-evidencia-revision-2 && set -o pipefail; OUT=/tmp/hefesto-filament-5122-evidencia-revision-2/dry-run.out; ~/bin/carga-segura hf5122-evidencia-dry -- composer update "filament/*" livewire/livewire league/csv --with-dependencies --with symfony/clock:~8.1.0 --with symfony/console:~8.1.0 --with symfony/css-selector:~8.1.0 --with symfony/error-handler:~8.1.0 --with symfony/event-dispatcher:~8.1.0 --with symfony/filesystem:~8.1.0 --with symfony/finder:~8.1.0 --with symfony/html-sanitizer:~8.1.0 --with symfony/http-foundation:~8.1.0 --with symfony/http-kernel:~8.1.0 --with symfony/mailer:~8.1.0 --with symfony/mime:~8.1.0 --with symfony/options-resolver:~8.1.0 --with symfony/process:~8.1.0 --with symfony/psr-http-message-bridge:~8.1.0 --with symfony/routing:~8.1.0 --with symfony/string:~8.1.0 --with symfony/translation:~8.1.0 --with symfony/uid:~8.1.0 --with symfony/var-dumper:~8.1.0 --with symfony/yaml:~8.1.0 --with "league/csv:^9.30.0" --no-interaction --no-scripts --dry-run 2>&1 | tee "$OUT"; RC=${PIPESTATUS[0]}; test "$RC" -eq 0; grep -Fq "Lock file operations: 0 installs, 36 updates, 0 removals" "$OUT"; ! grep -Eq "symfony/[^ ]+ .*=> v?8\.2\." "$OUT"; ! grep -Eq "Upgrading (laravel/framework|bezhansalleh/filament-shield)" "$OUT"; awk '"'"'/ - Upgrading / { old=$4; new=$6; gsub(/[^0-9.]/,"",old); gsub(/[^0-9.]/,"",new); split(old,a,"."); split(new,b,"."); if (a[1] != b[1]) bad=1 } END { exit bad }'"'"' "$OUT"'
```

Salida esperada:

```text
Lock file operations: 0 installs, 36 updates, 0 removals
```

El bloque debe terminar en 0. Si falla cualquier aserción, detenerse sin ejecutar el update real.

### Update real reconstruido

Solo después del bloque anterior:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 1 'cd /tmp/hefesto-filament-5122-evidencia-revision-2 && ~/bin/carga-segura hf5122-evidencia-update -- composer update "filament/*" livewire/livewire league/csv --with-dependencies --with symfony/clock:~8.1.0 --with symfony/console:~8.1.0 --with symfony/css-selector:~8.1.0 --with symfony/error-handler:~8.1.0 --with symfony/event-dispatcher:~8.1.0 --with symfony/filesystem:~8.1.0 --with symfony/finder:~8.1.0 --with symfony/html-sanitizer:~8.1.0 --with symfony/http-foundation:~8.1.0 --with symfony/http-kernel:~8.1.0 --with symfony/mailer:~8.1.0 --with symfony/mime:~8.1.0 --with symfony/options-resolver:~8.1.0 --with symfony/process:~8.1.0 --with symfony/psr-http-message-bridge:~8.1.0 --with symfony/routing:~8.1.0 --with symfony/string:~8.1.0 --with symfony/translation:~8.1.0 --with symfony/uid:~8.1.0 --with symfony/var-dumper:~8.1.0 --with symfony/yaml:~8.1.0 --with "league/csv:^9.30.0" --no-interaction --no-scripts'
```

Salida esperada: `0 installs, 36 updates, 0 removals`.

### Prueba completa del contrato del lock

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 1 'python3 -c "import json; l=json.load(open(\"composer.lock\")); v={p[\"name\"]:tuple(int(x) for x in p[\"version\"].lstrip(\"v\").split(\".\")[:3]) for p in l[\"packages\"]+l[\"packages-dev\"] if p[\"version\"].lstrip(\"v\")[:1].isdigit()}; f=[n for n in v if n.startswith(\"filament/\") and n != \"filament/upgrade\"]; assert f and all(v[n] >= (5,12,3) for n in f); assert v[\"livewire/livewire\"] >= (4,4,10); assert v[\"league/csv\"] >= (9,30,0); assert v[\"bezhansalleh/filament-shield\"][:2] == (4,2); s={n:x for n,x in v.items() if n.startswith(\"symfony/\") and x[0] == 8}; assert s and all(x[:2] == (8,1) for x in s.values()); print(\"versiones-ok\")"'
```

Después:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 1 'cmp /tmp/hefesto-filament-5122-evidencia-revision-2/composer.lock composer.lock && echo lock-reproducido'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 1 'composer audit --locked --format=plain'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 1 'composer audit --locked --no-dev --format=plain'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 1 'composer validate --no-check-publish'
```

Salidas esperadas: `versiones-ok`, `lock-reproducido`, dos veces `No security vulnerability advisories found` y validación exitosa.

### Criterios de aceptación

- El primer comando Composer que propone cambios contiene `--dry-run`.
- El bloque `hf5122-evidencia-dry` aparece antes que `hf5122-evidencia-update`.
- Se registran exactamente 0 instalaciones, 36 actualizaciones y 0 bajas.
- No aparece Symfony 8.2 ni un salto mayor.
- El lock reproducido coincide byte a byte con el lock versionado.
- La rama actual conserva `fa10eb5a`; no se crea otro commit de dependencias.

## Tarea 2: Conservar `memo.route` y registrar el límite de SQLite

Archivos:

- No modificar: `tests/Feature/MfaProtegeAccionesTest.php`.
- Anexar únicamente mediante `verificar.sh`: `verificacion.txt`.

Las firmas y fragmentos que deben permanecer exactamente son:

```php
function actualizacionLivewireDesde(array $snapshotBase, string $path): TestResponse
{
    try {
        $ruta = app('router')->getRoutes()->match(Request::create($path, 'GET'));
    } catch (NotFoundHttpException) {
        throw new RuntimeException(
            "«{$path}» no resuelve contra ninguna ruta de este proyecto. Livewire no "
            .'reaplicaría ningún middleware desde ahí y estas comprobaciones darían '
            .'verde sin probar nada: usa una ruta que exista (php artisan route:list).'
        );
    }

    $snapshot = $snapshotBase;
    $snapshot['memo']['path'] = ltrim($path, '/');
    $snapshot['memo']['method'] = 'GET';
    $snapshot['memo']['route'] = ['uri' => $ruta->uri(), 'domain' => $ruta->getDomain()];
    unset($snapshot['checksum']);
    $snapshot['checksum'] = Checksum::generate($snapshot);

    return test()->withHeaders(['X-Livewire' => 'true'])
        ->postJson(app(HandleRequests::class)->getUpdateUri(), [
            'components' => [[
                'snapshot' => json_encode($snapshot),
                'updates' => [],
                'calls' => [],
            ]],
        ]);
}
```

Pruebas TDD completas que deben conservarse:

```php
it('sin el segundo factor, una acción real del panel no llega a ejecutarse', function () {
    $snapshot = snapshotDeSesionSinVerificar();

    actualizacionLivewireDesde($snapshot, '/admin/usuarios')
        ->assertRedirect(route('mfa.verify'));
});

it('verificado el segundo factor, la acción real del panel sí pasa', function () {
    $snapshot = snapshotDeSesionSinVerificar();

    session()->put('auth.two_factor_verified', true);

    actualizacionLivewireDesde($snapshot, '/admin/usuarios')->assertOk();
});

it('la propia pantalla de verificación nunca queda bloqueada', function () {
    $snapshot = snapshotDeSesionSinVerificar();

    actualizacionLivewireDesde($snapshot, '/verificar-mfa')->assertOk();
});
```

### Verificación verde del contrato fuente

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 2 'python3 -c "from pathlib import Path; s=Path(\"tests/Feature/MfaProtegeAccionesTest.php\").read_text(); required=[\"\\$ruta = app(\\x27router\\x27)->getRoutes()->match(Request::create(\\$path, \\x27GET\\x27));\", \"\\$snapshot[\\x27memo\\x27][\\x27route\\x27] = [\\x27uri\\x27 => \\$ruta->uri(), \\x27domain\\x27 => \\$ruta->getDomain()];\", \"->assertRedirect(route(\\x27mfa.verify\\x27));\", \"->assertOk();\"]; assert all(x in s for x in required); print(\"memo-route-ok\")"'
```

Salida esperada: `memo-route-ok`.

### Ejecución local exacta, sin Docker

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 2 --rojo 'set -o pipefail; OUT=/tmp/hf5122-mfa-sqlite.out; ~/bin/carga-segura hf5122-pest-sqlite -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: php -d memory_limit=1G ./vendor/bin/pest tests/Feature/MfaProtegeAccionesTest.php 2>&1 | tee "$OUT"; RC=${PIPESTATUS[0]}; if [ "$RC" -ne 0 ] && grep -Fq "no such function: REGEXP_REPLACE" "$OUT"; then exit "$RC"; fi; exit 0'
```

Salida esperada: fallo de migración que contenga exclusivamente como causa raíz:

```text
no such function: REGEXP_REPLACE
```

`verificar.sh --rojo` debe terminar en 0. No ejecutar una alternativa MariaDB local.

### Criterios de aceptación

- `tests/Feature/MfaProtegeAccionesTest.php` permanece idéntico a `47bb7507`.
- El test usa `$this->postJson()` contra el endpoint real; no se reemplaza por `Livewire::test()`, porque este último deshabilita middleware.
- La ejecución SQLite queda registrada, incluido su código de salida real.
- No aparece ningún comando Docker ni una conexión MariaDB en el nuevo registro.
- La prueba funcional verde con MariaDB queda como compuerta del CI del PR.

## Tarea 3: Conservar paquete, documentación y verificaciones estáticas

Archivos:

- No modificar: `packages/hefesto-php/composer.json`, `packages/hefesto-php/README.md`, `CLAUDE.md`.
- Anexar mediante `verificar.sh`: `verificacion.txt`.

Contratos exactos:

- `packages/hefesto-php/composer.json`: constraint y texto `^5.12.3`.
- `packages/hefesto-php/README.md`: “probado con `^5.12.3`”.
- `CLAUDE.md`: Livewire `v4.4.10` y Filament `v5.12.4`.

### Prueba completa de alineación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 3 'python3 -c "import json; from pathlib import Path; p=json.loads(Path(\"packages/hefesto-php/composer.json\").read_text()); assert p[\"require-dev\"][\"filament/filament\"] == \"^5.12.3\"; assert \"probado con ^5.12.3\" in p[\"suggest\"][\"filament/filament\"]; assert \"`^5.12.3`\" in Path(\"packages/hefesto-php/README.md\").read_text(); c=Path(\"CLAUDE.md\").read_text(); assert \"| livewire/livewire | `v4.4.10` |\" in c; assert \"| filament/filament | `v5.12.4` |\" in c; print(\"paquete-ok\")"'
```

Salida esperada: `paquete-ok`.

### Verificaciones exactas

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 3 '~/bin/carga-segura hf5122-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 3 './vendor/bin/pint --format agent tests/Feature/MfaProtegeAccionesTest.php && git diff --exit-code -- tests/Feature/MfaProtegeAccionesTest.php'
```

Salidas esperadas: `[OK] No errors`, resultado Pint exitoso y ningún diff.

Registrar también la suite acotada exclusivamente en SQLite:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad 3 --rojo 'set -o pipefail; OUT=/tmp/hf5122-panel-sqlite.out; ~/bin/carga-segura hf5122-panel-sqlite -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: php -d memory_limit=1G ./vendor/bin/pest tests/Feature/MfaProtegeAccionesTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php tests/Feature/LimiteDeIntentosDelPanelTest.php tests/Feature/ArquitecturaDelPanelTest.php tests/Feature/PanelComoUnaSolaAplicacionTest.php tests/Feature/SinCdnDeTercerosTest.php tests/Feature/ArcopListoTest.php 2>&1 | tee "$OUT"; RC=${PIPESTATUS[0]}; if [ "$RC" -ne 0 ] && grep -Fq "no such function: REGEXP_REPLACE" "$OUT"; then exit "$RC"; fi; exit 0'
```

Finalmente:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad final 'universal-pattern-detector --with-semgrep .'
```

Salidas esperadas:

- `red-team-fuzzer`: 0 hallazgos ALTOS y código 0.
- `universal-pattern-detector`: 0 ALTOS y código 0. Los MEDIOS/BAJOS de assets publicados por Filament se documentan, pero no se editan.

### Criterios de aceptación

- Los tres archivos permanecen idénticos a `f677959d`.
- PHPStan no informa errores.
- Pint no genera cambios.
- La suite SQLite falla únicamente por `REGEXP_REPLACE`.
- Ambos escáneres terminan en 0.
- No se crea un commit adicional de producto.

## Tarea 4: Corregir el reporte y sellar la integridad de la evidencia

Archivos:

- Modificar: `.superpowers/minimax/filament-5-12-2-seguridad/reporte.md`.
- Validar, pero nunca editar manualmente: `.superpowers/minimax/filament-5-12-2-seguridad/verificacion.txt`.
- Conservar si existe: `verificacion-comprometida-revision-2.txt`.

Cambios exactos en `reporte.md`:

1. Eliminar completa la sección “Una marca de verificación retirada de `verificacion.txt`”.
2. Eliminar toda afirmación de que Docker/MariaDB local validó Pest.
3. Sustituirla por estos hechos:
   - el registro anterior fue descartado como evidencia y, si existía, archivado sin editar;
   - el nuevo `verificacion.txt` fue creado exclusivamente por `verificar.sh`;
   - el `--dry-run` se ejecutó desde `fa10eb5a^` antes del update reproducido;
   - SQLite falla por `REGEXP_REPLACE`;
   - las pruebas funcionales MariaDB quedan para CI;
   - no se usó Docker.
4. No afirmar “46 passed” ni “7 passed” como resultado local de esta reconstrucción.
5. Conservar la tabla de los 36 paquetes y la lista de assets, porque corresponden al lock y a los commits actuales.

### Prueba completa de integridad

Ejecutar como última llamada a `verificar.sh`:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad final 'python3 -c "from pathlib import Path; import re; t=Path(\".superpowers/minimax/filament-5-12-2-seguridad/verificacion.txt\").read_text(); starts=len(re.findall(r\"^### VERIFICAR inicio\",t,re.M)); ends=len(re.findall(r\"^### VERIFICAR fin\",t,re.M)); assert starts == ends + 1; assert t.index(\"hf5122-evidencia-dry\") < t.index(\"hf5122-evidencia-update\"); assert \"Lock file operations: 0 installs, 36 updates, 0 removals\" in t; assert \"DB_CONNECTION=sqlite\" in t; assert \"memo-route-ok\" in t; forbidden=[\"do\"+\"cker\",\"DB_CONNECTION=ma\"+\"riadb\"]; assert all(x not in t for x in forbidden); print(\"evidencia-integra\")"'
```

Salida esperada: `evidencia-integra`. Tras finalizar la llamada, el número de marcas `inicio` y `fin` debe quedar igual.

Verificar el reporte:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad final 'python3 -c "from pathlib import Path; r=Path(\".superpowers/minimax/filament-5-12-2-seguridad/reporte.md\").read_text(); forbidden=[\"marca de verificación retirada\",\"u5-\"+\"mariadb\",\"46 passed\"]; assert all(x not in r for x in forbidden); assert \"REGEXP_REPLACE\" in r; assert \"CI\" in r; print(\"reporte-ok\")"'
```

Cierre:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad final 'composer audit --locked --format=plain'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad final 'test -z "$(git status --porcelain -- composer.json composer.lock app config public resources routes tests packages CLAUDE.md)" && echo producto-limpio'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5-12-2-seguridad final 'git log --format=%B origin/develop..HEAD | grep -ciE "co-authored|generated with" | grep -qx 0 && echo sin-atribucion'
```

Salidas esperadas: auditoría sin avisos, `producto-limpio` y `sin-atribucion`.

Solo después de completar toda la evidencia temporal:

```bash
test "/tmp/hefesto-filament-5122-evidencia-revision-2" = "/tmp/hefesto-filament-5122-evidencia-revision-2"
rm -rf -- /tmp/hefesto-filament-5122-evidencia-revision-2
```

### Criterios de aceptación

- No se usa `>`, `>>`, `sed -i`, un editor ni `apply_patch` sobre `verificacion.txt`.
- Todos los bloques fallidos generados durante esta ejecución permanecen junto a sus repeticiones.
- El `--dry-run` aparece antes del update.
- No hay comandos Docker ni conexiones MariaDB locales en el registro nuevo.
- `reporte.md` ya no reivindica evidencia retirada o prohibida.
- Los commits `fa10eb5a`, `47bb7507` y `f677959d` permanecen intactos.

## Fuera de alcance

- Cambiar nuevamente `composer.json`, `composer.lock` o los assets publicados por Filament.
- Symfony 8.2, Laravel, Livewire 5 o `filament-shield` fuera de `~4.2.0`.
- Modificar la migración para hacerla compatible con SQLite.
- Crear funciones SQLite artificiales para eludir `REGEXP_REPLACE`.
- Docker, contenedores, bases o credenciales de otras sesiones.
- Editar los assets minificados para responder a hallazgos MEDIOS/BAJOS.
- Suite Feature completa con MariaDB, Playwright, navegador o E2E local.
- Push, PR, merge, tag y despliegue.
- Leer o mostrar `.env`, llaves, certificados, credenciales o variables secretas.
- Reescribir o aplastar los tres commits de producto ya cumplidos.

PLAN_LISTO

## Enmienda del arquitecto (1-dic noche, tras revision-1; restituida tras el re-plan automático) — prohibiciones explícitas

- **Base de tests:** SQLite obligatorio (`DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`). Si un test falla solo por `REGEXP_REPLACE` u otra función propia de MariaDB, se conserva esa evidencia en rojo y el test queda para el CI. No se busca una MariaDB local.
- **Prohibido:** `docker` (cualquier subcomando), inspeccionar contenedores o procesos de otras sesiones, y leer variables de entorno, `.env` o credenciales ajenas. Si algo parece exigirlo, se escribe `bloqueo.md` y se detiene.
- **`verificacion.txt` sale íntegro de `verificar.sh`.** La versión anterior está apartada y fuera del flujo. Se regenera completo desde la Tarea 1, con el `--dry-run` obligatorio primero (desde el lock de `origin/develop` en un directorio temporal propio, sin tocar el lock commiteado). Prohibido editarlo, recortarlo o borrar bloques: un rojo por error del propio comando se conserva y se repite el comando correcto.
- Si `verificacion.txt` contiene «docker» o «MARIADB_», la revisión es CAMBIOS automático.
