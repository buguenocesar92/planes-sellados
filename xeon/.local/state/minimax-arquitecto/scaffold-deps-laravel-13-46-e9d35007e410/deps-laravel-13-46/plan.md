# Plan — laravel/framework 13.46 y guzzle 8.6.4 cierran los avisos de composer audit (hefesto-scaffold)

Repo/worktree: `/home/cesar/ai-worktrees/scaffold-deps-laravel-13-46`, rama `fix/deps-laravel-13-46`
desde `origin/develop` @ `8b0321ca655caa2be13d2ec341715f1e7d660e09` (medido el 10-dic). Flujo
gitflow: la PR va a `develop`. Remoto `origin` = `Hefesto-spa/hefesto-scaffold`. Slug:
`deps-laravel-13-46`.

## Datos de cliente: no

## Diagnóstico (medido el 10-dic)

- La PR #260 falla en el job «Pint + PHPStan + audit», paso «Auditoría de dependencias (composer
  audit)» (`.github/workflows/ci.yml:104-105`, `composer audit --no-dev --format=plain`; run
  48609571690, job 149377882301). Cualquier PR a develop cae igual: no depende del diff.
- Medido por el arquitecto sobre el lock de la base, sin `vendor/`:
  `composer audit --locked --no-dev --format=plain` → salida 1 con:
  - `laravel/framework` `v13.45.0`: 6 avisos, rango `<12.76.0|>=13.0.0,<13.46.0` (5) y
    `>=13.0.0,<13.46.0|<12.77.0` (1), entre ellos GHSA-584h-q53v-xhgf, GHSA-ghf7-h74p-xxrm y
    GHSA-fm9p-5jp3-v552 (9-dic).
  - `guzzlehttp/guzzle` `8.6.2`: 1 aviso `low` («Response header lines misread…»), rango `>=8.0.0,<8.6.4`.
  `composer audit --locked --format=plain` (con dev) agrega `laravel/mcp` `v0.9.4` (3 avisos; el
  arreglo exige `>=1.2.1`, cambio de versión mayor): **fuera de alcance**, se anota como pendiente.
- `composer.json:22` pide `^13.45`. `v13.46.0` está publicada (`composer show laravel/framework --all`).
- Antecedente con el mismo patrón: `origin/fix/deps-laravel-13-45` (`af14ec7a`, 4-dic).
- `CLAUDE.md` del repo cita `v13.42.0`: desactualizado, fuera de alcance (va al reporte).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es una actualización de dependencias que
  cierra avisos; no hay código propio que cambiar.

## Reglas para el constructor

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. No uses `cd` (un hook lo bloquea):
  `env -C <worktree>` y `git -C <worktree>`.
- Varios comandos llevan comillas simples: nunca envolverlos en `'…'` a mano. Cada comprobación se
  pasa así, con el comando literal del plan, sin reescribirlo:
  ```
  cmd=$(cat <<'EOF'
  <comando literal del plan>
  EOF
  )
  env -C <worktree> bash $S/verificar.sh deps-laravel-13-46 <1|final> [--rojo] "$cmd"
  ```
- Cada verificación con `verificar.sh`, UN comando por llamada; el verde de un rojo usa la MISMA
  cadena exacta que el rojo.
- No hace falta `vendor/`: todas las comprobaciones leen `composer.lock` (`--locked`). No correr
  `composer install`.
- Un solo commit, al final y solo con todo en verde:
  `git -C <worktree> commit --only -m "<asunto literal>" -m "<cuerpo literal>" -- composer.json composer.lock`
  (dos `-m`: asunto y cuerpo, ver «Commit» abajo).
  Sin `Co-Authored-By` ni atribución a IA, sin `--no-verify`, sin `*_OMITIR`, sin Docker, sin push.
  Si el hook de commit falla por entorno (no por el diff), parar y escribir `bloqueo.md` con la salida.
- Si cualquier comprobación previa al commit falla (en particular la 4: cambio de versión mayor,
  paquetes que aparecen o desaparecen, o filament/livewire movidos), `git -C <worktree> checkout -- composer.json composer.lock`,
  escribir `bloqueo.md` y NO commitear. `bloqueo.md` incluye la lista `bad` que imprime la 4.4 y
  la salida de `composer update` (copiada de la consola), para que el arquitecto decida sin re-correr.
- Prohibido `--ignore-platform-req*`, `--ignore-platform-reqs` y variables `COMPOSER_*` que alteren la
  plataforma. Si `composer require` o `composer update` sale distinto de 0 por un motivo que no sea
  de resolución (plataforma, red, VCS), `git -C <worktree> checkout -- composer.json composer.lock`,
  escribir `bloqueo.md` con la salida y no commitear.
- Si la 4.1 sale distinto de 0, sin excepción: `git -C <worktree> checkout -- composer.json composer.lock`,
  `bloqueo.md` con la salida completa de `composer audit` y la versión resultante de `laravel/framework`
  y `guzzlehttp/guzzle`, y no commitear.
- Si Composer no puede leer los repos VCS privados de `Hefesto-spa` (`composer.json:99-111`),
  parar y escribir `bloqueo.md`. Nunca crear `auth.json` en el repo ni pasar tokens por argumento
  o variable en los comandos registrados.
- No crear `.env`; no correr PHPStan, Pest ni Playwright en local: las suites las verifica el
  arquitecto en GitHub con `ci-github.sh` sobre el commit publicado.
- Si un test es contradictorio, parar y reportar.

## Tarea 1 — Subir laravel/framework a ^13.46 y guzzle a >=8.6.4

**Pasos**
1. Base exacta:
   `git -C <worktree> fetch origin develop`, luego
   `test "$(git -C <worktree> rev-parse origin/develop)" = 8b0321ca655caa2be13d2ec341715f1e7d660e09`
   y `test "$(git -C <worktree> rev-parse HEAD)" = 8b0321ca655caa2be13d2ec341715f1e7d660e09`.
   Si alguno falla, parar y reportar (el arquitecto rehace la rama).
2. Rojo: `env -C <worktree> bash $S/verificar.sh deps-laravel-13-46 1 --rojo 'composer audit --locked --no-dev --format=plain'`
   (hoy sale 1).
   Línea base: `env -C <worktree> bash $S/verificar.sh deps-laravel-13-46 1 'composer validate --no-check-publish'`
   (medida por el arquitecto: sale 0). Si sale distinto de 0, parar y escribir `bloqueo.md` sin tocar nada.
3. `env -C <worktree> composer require "laravel/framework:^13.46" --no-update --no-interaction --no-scripts --no-plugins`
   y después `composer update` en este orden, avanzando al siguiente solo si el anterior sale distinto
   de 0 con «Your requirements could not be resolved» (cualquier otro error: regla de bloqueo):
   (a) `env -C <worktree> composer update laravel/framework guzzlehttp/guzzle --with guzzlehttp/guzzle:^8.6.4 --no-interaction --no-scripts --no-plugins --no-install`
   (b) el mismo con `-w`; (c) el mismo con `-W`. Antes de (b) y de (c), `git -C <worktree> diff --quiet -- composer.lock`;
   si sale distinto de 0, regla de deshacer y `bloqueo.md`. Anotar en `reporte.md` cuál funcionó. Con (c), si cambian más de 15 paquetes, `bloqueo.md` en vez de commit. Si con `-W`
   se mueve filament o livewire, aplicar la regla de deshacer.
4. Comprobaciones antes del commit (cada una con `env -C <worktree> bash $S/verificar.sh deps-laravel-13-46 1 '<cmd>'`):
   1. `composer audit --locked --no-dev --format=plain` → 0 (era rojo).
   2. `composer validate --no-check-publish` → 0.
   3. `python3 -c "import json,sys;d={p['name']:p['version'].lstrip('v') for p in json.load(open('composer.lock'))['packages']};t=lambda s:tuple(int(x) for x in s.split('.')[:3]);sys.exit(0 if t(d['laravel/framework'])>=(13,46,0) and t(d['guzzlehttp/guzzle'])>=(8,6,4) else 1)"` → 0.
   4. Sin cambios de versión mayor (ni de menor si la mayor es 0), sin paquetes nuevos ni quitados,
      filament y livewire intactos, comparando con el lock de HEAD (todavía sin commit):
      `python3 -c "import json,subprocess,sys;o=json.loads(subprocess.check_output(['git','show','HEAD:composer.lock']));n=json.load(open('composer.lock'));v=lambda d:{p['name']:p['version'].lstrip('v') for k in('packages','packages-dev') for p in d.get(k,[])};a,b=v(o),v(n);mayor=lambda s:'.'.join(s.split('.')[:2]) if s.split('.')[0]=='0' else s.split('.')[0];bad=sorted(set(a)^set(b));bad+=[k for k in a if k in b and mayor(a[k])!=mayor(b[k])];bad+=[k for k in('filament/filament','livewire/livewire') if a.get(k)!=b.get(k)];print(bad);sys.exit(1 if bad else 0)"` → 0.
   5. `test "$(git status --porcelain -- . ':!.superpowers' | awk '{print $2}' | sort | tr '\n' ' ')" = 'composer.json composer.lock '` → 0.
   6. `test "$(git diff -U0 composer.json | grep -c '^[-+] ')" = 2 && git diff -U0 composer.json | grep -qx '+        "laravel/framework": "^13.46",'` → 0.
   7. `composer check-platform-reqs --lock --no-dev` → 0 (línea base medida por el arquitecto: 0; Composer 2.11.4 acepta `--lock`).
   8. Los paquetes privados `hefesto/*` quedan idénticos en el lock (lo exige `tests/Generador/ElLockDeLosPaquetesHefestoTraeDistTest.php:49-70`):
      `python3 -c "import json,subprocess,sys;o=json.loads(subprocess.check_output(['git','show','HEAD:composer.lock']));n=json.load(open('composer.lock'));m=lambda d:{p['name']:p for k in('packages','packages-dev') for p in d.get(k,[])};a,b=m(o),m(n);bad=[k for k in a if k.startswith('hefesto/') and a[k]!=b.get(k)];print(bad);sys.exit(1 if bad else 0)"` → 0.
5. Commit (mensaje abajo) solo si las ocho salieron 0.

**Commit:** asunto (primer `-m`) `fix(deps): laravel/framework 13.46 y guzzle 8.6.4 cierran los avisos de composer audit`
y cuerpo (segundo `-m`; si funcionó (b) o (c), agregar al final ` Arrastra: <n> paquetes (ver reporte).`):
`develop fijaba laravel/framework 13.45.0 (6 avisos, entre ellos GHSA-584h-q53v-xhgf, GHSA-ghf7-h74p-xxrm y GHSA-fm9p-5jp3-v552) y guzzle 8.6.2 (<8.6.4); composer audit --no-dev rompia todos los PR a develop. laravel/mcp (dev) queda pendiente: su arreglo es un cambio mayor.`

## Tarea final

Cada uno con `env -C <worktree> bash $S/verificar.sh deps-laravel-13-46 final '<comando>'`:
1. `test -z "$(git status --porcelain -- . ':!.superpowers')"`
2. `git diff --name-only HEAD~1 HEAD | sort | tr '\n' ' ' | grep -qx 'composer.json composer.lock '`
3. `composer audit --locked --no-dev --format=plain`
4. `red-team-fuzzer .`
5. `universal-pattern-detector --with-semgrep .`
(4 y 5: línea base medida por el arquitecto sobre `8b0321ca`: ambos salen 0; el criterio es la misma salida que la base. `universal-pattern-detector` sale 0 aunque reporte algo, y sobre un diff sin código no prueba nada. Salida 1 = hallazgo alto; el diff solo toca `composer.json`/`composer.lock`, así que un
hallazgo en código que este diff no toca se anota en `reporte.md` como preexistente y no se corrige.)
Luego `reporte.md` corto en el directorio del slug: lista completa de paquetes cuya versión cambió
(nombre, antes, después; sacada fuera de `verificar.sh` con la comparación de la 4.4 imprimiendo
`[(k,a[k],b[k]) for k in a if k in b and a[k]!=b[k]]`, pero con `git show HEAD~1:composer.lock` como base; debe
incluir `laravel/framework` y `guzzlehttp/guzzle` o el reporte es inválido), cuál de (a)/(b)/(c) funcionó,
pendientes (`laravel/mcp`, tabla de `CLAUDE.md`).

## Fuera de alcance

- `laravel/mcp` (dev; su arreglo `>=1.2.1` es un cambio mayor desde 0.9): PR aparte.
- Código, workflows, paquetes npm, `CLAUDE.md`.
- Otras ramas o PRs (#259, #260, #261 traerán develop después del merge).
- PHPStan y suites en local (van en GitHub). Aceptación final (arquitecto, tras el push): job
  «Pint + PHPStan + audit» y la suite en verde sobre el commit publicado; si `composer audit` en CI
  difiere del local, se reabre. El constructor no declara cumplido el objetivo de CI.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica con Opus; todas las objeciones de la 5.ª (comillas vía heredoc, base
`HEAD~1` del reporte, regla única de la 4.1, `diff --quiet` antes de reintentar, tope de 15 paquetes
con `-W`, aceptación en CI) quedaron incorporadas arriba. Se sella con `ARQ_CRITICA_PLAN=0` según el
brief de César del 10-dic (tope de 5 rondas).

PLAN_LISTO
