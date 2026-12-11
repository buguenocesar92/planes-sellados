# Plan: subir Filament a ^5.12.2 por avisos de seguridad (calify-fit-api)

Rama `feature/filament-5-12-2-seguridad`, worktree `/home/cesar/ai-worktrees/calify-filament-5122`, base `origin/develop`.
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Diagnóstico

- `composer.json:19` exige `"filament/filament": "^5.10.1"` y `composer.lock` fija todos los paquetes `filament/*` en
  `v5.11.0` (`filament/upgrade` en `v5.10.1`, `composer.json:37` `^5.0`).
- Desde el 28-nov-2026 hay avisos de seguridad contra Filament `< 5.12.1` (bypass de autorización en acciones
  montadas, XSS de RichEditor, enumeración de correos en el login, tenancy). El CI corre
  `composer audit --no-dev --format=plain` (`.github/workflows/ci.yml:144`) y fallará mientras el lock siga en 5.11.0.
- `bezhansalleh/filament-shield` está en `~4.2.0` (`composer.json:18`) y `livewire/livewire` llega transitivo
  (lock `v4.4.8`): la subida puede moverlos solo si Filament 5.12.2 lo exige.
- Los paquetes `hefesto/*` vienen de repos privados por VCS (`composer.json:101-115`): la resolución necesita la
  credencial de GitHub ya configurada en el host para Composer. No se imprime ni se escribe ningún token.

## Reglas duras para el constructor

- Solo se tocan `composer.json` y `composer.lock`, más lo que `php artisan filament:upgrade` regenere de forma
  automática (assets publicados versionados) y los arreglos mínimos de código que exija un test o PHPStan roto por la
  subida. Nada más: ni refactors ni otras dependencias.
- Prohibido `composer update` sin lista de paquetes. Solo el comando de la Tarea 1.
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <cmd>` y se registra con `verificar.sh`. Prohibido exportar o
  pasar `CARGA_MAX_*` u otra variable `CARGA_*`.
- `verificacion.txt` no se edita nunca. Si un comando sale distinto de 0, se corrige la causa y se repite el mismo
  comando, letra por letra, con el mismo número de tarea.
- Los comandos largos se lanzan de modo que no los mate el límite de tiempo de la herramienta (segundo plano y
  esperar).
- No se lee ni se imprime `.env` ni ningún secreto. No se hace push ni PR: eso lo hace el arquitecto.
- Commits en español, `git commit --only -- <rutas>`, sin `Co-Authored-By` ni mención a IA.
- Si la resolución de Composer exige subir un paquete mayor (p. ej. `filament-shield` 4.2 → 5, Livewire 4 → 5,
  Laravel) o falla por conflicto, NO se fuerza: se escribe `bloqueo.md` con la salida literal de Composer y se para.
- Una invocación sigue con las dos tareas.

## Patrones de diseño (Refactoring Guru)

No aplica: es una subida de versión de una dependencia, sin diseño nuevo ni estructura de código que elegir.

## Tarea 1 — Subir Filament y dejar `composer audit` limpio

Test de aceptación (es el propio candado; no se escribe test nuevo porque no cambia comportamiento propio):

1. Rojo, antes de tocar nada (debe salir distinto de 0 y nombrar a `filament/*`):
   `bash $S/verificar.sh filament-5-12-2-seguridad 1 --rojo '~/bin/carga-segura cal-f5122 -- composer audit --locked --no-dev --format=plain'`
   Si sale 0 (los avisos no están en la base de Packagist), se anota en `reporte.md` y se sigue igual: la subida vale.
2. Cambio:
   - En `composer.json`, `"filament/filament": "^5.12.2"`.
   - `~/bin/carga-segura cal-f5122 -- composer update "filament/*" --with-dependencies --no-interaction --no-scripts`
     (registrarlo con `verificar.sh … 1`). Si Composer no logra resolver con `--with-dependencies`, parar con
     `bloqueo.md` (no usar `--with-all-dependencies` sin anotarlo antes en `reporte.md` con la lista de lo que movería,
     obtenida con `--dry-run`).
   - `~/bin/carga-segura cal-f5122 -- composer install --no-interaction` para dejar `vendor/` igual al lock (corre los
     scripts `post-autoload-dump`, incluido `filament:upgrade`). Si los scripts fallan por falta de `.env`, repetir con
     `--no-scripts` y anotarlo.
3. Verde:
   - `bash $S/verificar.sh filament-5-12-2-seguridad 1 '~/bin/carga-segura cal-f5122 -- composer audit --locked --no-dev --format=plain'`
     → salida 0, «No security vulnerability advisories found».
   - `bash $S/verificar.sh filament-5-12-2-seguridad 1 'composer show --locked "filament/*" --format=json | python3 -c "import json,sys; v=[p[\"version\"] for p in json.load(sys.stdin)[\"locked\"] if p[\"name\"]!=\"filament/upgrade\"]; assert v and all(tuple(int(x) for x in s.lstrip(\"v\").split(\".\")[:3])>=(5,12,2) for s in v), v; print(\"filament>=5.12.2\", sorted(set(v)))"'`
     → imprime `filament>=5.12.2`.
   - `bash $S/verificar.sh filament-5-12-2-seguridad 1 'composer validate --no-check-publish --strict'` → salida 0
     (si el `--strict` ya fallaba en la base por un aviso ajeno, repetir sin `--strict` y anotarlo).
   - `bash $S/verificar.sh filament-5-12-2-seguridad 1 '~/bin/carga-segura cal-f5122 -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
     → `[OK] No errors`.
   - `bash $S/verificar.sh filament-5-12-2-seguridad 1 '~/bin/carga-segura cal-f5122 -- ./vendor/bin/pint --test'` → salida 0.
4. En `reporte.md`: la lista exacta de paquetes que cambiaron de versión (`git diff origin/develop -- composer.lock`
   resumido como `paquete viejo → nuevo`), señalando cualquiera que no sea `filament/*`.
5. Commit: `git commit --only -m "fix(seguridad): sube Filament a 5.12.2 por los avisos contra versiones anteriores a 5.12.1" -- composer.json composer.lock`
   (más los assets regenerados o arreglos mínimos, si los hubo, en el mismo commit y enumerados en `reporte.md`).

## Tarea 1 (ampliación, ronda 2) — Cerrar los avisos restantes sin versiones mayores ni Symfony 8.2

Diagnóstico de la ronda 1 (`bloqueo-resuelto-ronda1.md`): con Filament en 5.12.2 quedan 4 avisos en `symfony/mailer`
y `symfony/routing` (llegan por `laravel/framework`). Otra sesión confirmó en un repo hermano que los avisos de
Symfony (http-kernel, routing, mailer, html-sanitizer) se cierran en la serie **8.1.12 / 8.1.13** y los de
`league/csv` en 9.30.0, sin pasar a 8.2. El alcance se amplía a eso y nada más.

- Se conserva todo lo hecho en la ronda 1 (no se revierte nada).
- Actualizar solo los paquetes que `composer audit` nombre, manteniéndolos en su serie menor actual. Para Symfony,
  usar restricciones temporales para que ninguno salga de 8.1, por ejemplo:
  `~/bin/carga-segura cal-f5122 -- composer update symfony/mailer symfony/routing --with "symfony/mailer:~8.1.12" --with "symfony/routing:~8.1.12" --with-dependencies --no-interaction`
  (añadir del mismo modo `symfony/http-kernel`, `symfony/html-sanitizer` o `league/csv` solo si el audit los nombra).
  Primero con `--dry-run`: si Composer propone llevar cualquier `symfony/*` a 8.2 o cualquier paquete a una versión
  mayor, no se ejecuta: se ajustan las restricciones `--with`, y si no hay forma, `bloqueo.md` con la salida literal.
- No se cambia `composer.json` por esta ampliación salvo que sea imprescindible para fijar la serie (anotarlo).
- Repetir, con el mismo comando letra por letra y tarea 1, el verde de `composer audit` (debe salir 0), el de
  versiones de Filament, `composer validate`, PHPStan y Pint.
- Nueva comprobación:
  `bash $S/verificar.sh filament-5-12-2-seguridad 1 'composer show --locked "symfony/*" --format=json | python3 -c "import json,sys; m=[(p[\"name\"],p[\"version\"]) for p in json.load(sys.stdin)[\"locked\"] if p[\"version\"].lstrip(\"v\").startswith(\"8.2\")]; assert not m, m; print(\"sin-symfony-8.2\")"'`
  → imprime `sin-symfony-8.2`. (Si en `origin/develop` ya había algún `symfony/*` en 8.2, se anota cuál y se excluye
  de la aserción explicándolo en `reporte.md`; no se baja de versión.)
- Livewire subió a 4.4.10: esa versión responde 404 cuando `memo.route` del snapshot no coincide con `memo.path`.
  Si en la Tarea 2 fallan tests que arman snapshots de Livewire a mano (helpers tipo `actualizacionLivewireDesde()`),
  el arreglo permitido es fijar `memo.route` (uri y domain) en ese helper de test; se enumera en `reporte.md`.
- El commit de la Tarea 1 pasa a llamarse:
  `fix(seguridad): sube Filament a 5.12.2 y parchea Symfony 8.1 por los avisos de composer audit`.

## Tarea 2 — Suite y cierre

- Suite completa, aislada (base propia; no usar `make test`):
  `bash $S/verificar.sh filament-5-12-2-seguridad 2 '~/bin/carga-segura cal-f5122-pest -- tools/dev/test-aislado.sh f5122'`
  → sin `failed`. Si el stack de Docker del proyecto no está levantado y el script no puede correr, NO se levanta
  nada: se registra la salida real, se anota en `reporte.md` como «suite no corrida en local; queda al CI del PR» y
  se sustituye por
  `bash $S/verificar.sh filament-5-12-2-seguridad 2 'php artisan --version && php artisan route:list --except-vendor > /dev/null && echo arranca'`
  (si tampoco arranca sin `.env`, anotarlo; no crear `.env`).
- Escáneres:
  `bash $S/verificar.sh filament-5-12-2-seguridad 2 '~/bin/carga-segura cal-f5122 -- red-team-fuzzer .'` → salida 0.
  `bash $S/verificar.sh filament-5-12-2-seguridad 2 '~/bin/carga-segura cal-f5122 -- universal-pattern-detector --with-semgrep .'` → salida 0.
- `bash $S/verificar.sh filament-5-12-2-seguridad 2 'git log --format=%B origin/develop..HEAD | grep -ciE "co-authored|claude|generated with" | grep -qx 0 && echo sin-atribucion'`
- `bash $S/verificar.sh filament-5-12-2-seguridad 2 'git status --porcelain -- composer.json composer.lock app config resources routes tests'`
  → sin salida.

## Fuera de alcance

- Subir dependencias que `composer audit` no nombre, Symfony 8.2, Laravel, Livewire mayor o `filament-shield` mayor.
- Push, PR, merge y despliegue (los hace el arquitecto tras la revisión).
- E2E de Playwright en local (los corre el CI del PR).

PLAN_LISTO
