# Pendiente: recordatorios — 2026-12-09

**Repo:** `~/Dev/personal/recordatorios` · **Rama:** `plan/recordatorios-fase-0-verdad` (sin cambios)

## Qué estaba a medias

Quince ficheros sin commitear, un trabajo grande y coherente a medio cerrar:

- El **README afirmaba algo falso**: «Repositorio solo local: no tiene remoto y no se publica»,
  cuando el código **está publicado** en `github.com/buguenocesar92/recordatorios`. Quien leyera el
  README decidía si el código de un producto que trata datos personales podía salir de la máquina,
  con información equivocada.
- Faltaba el **registro de actividades de tratamiento** que pide la Ley 21.719 y el documento de
  pendientes para el dueño.
- El entorno declarado no era el real: Filament `^5.0` (la familia corre `^5.10.1`),
  `spatie/laravel-permission` **implícito** (lo arrastra `filament-shield`, y `User` ya usa
  `HasRoles`), y sin `pint.json`.
- `phpstan.neon` analizaba `tools/` (los aplicadores del generador, que aquí no hacen nada) y
  arrastraba una excepción (`isset.offset`) que sólo existía por uno de ellos.
- `.gitignore` no ignoraba los artefactos que publica Filament en `public/`.
- `.githooks/strix-guard.sha256` (el pin del escáner) sin versionar: el hook `pre-push` compara el
  SHA256 del escáner con ese pin y, sin él, **todo push quedaba bloqueado**.
- `.worktrees/` sin ignorar.

## Qué completé

- **README**: dónde está el proyecto (fase 0 hecha; 0.8 despliegue y 0.9 validación **detenidas**),
  qué tiene resuelto que no se pierda (correo cifrado, seudónimo `email_hash`, baja firmada sobre
  el ULID, IP que no se guarda), y la decisión pendiente sobre la visibilidad del repositorio.
- `docs/TRATAMIENTO-DE-DATOS.md`: el registro de actividades de tratamiento (qué dato, con qué
  propósito, base, retención y cómo se borra).
- `docs/PENDIENTES-PARA-CESAR.md`: lo que quedó esperando una decisión o una acción, con lo que
  el README no puede resolver solo.
- Entorno: `filament/filament` a `^5.10.1`, `spatie/laravel-permission` declarado,
  `pint.json` nuevo, `composer.lock` al día.
- `phpstan.neon`: `tools/` fuera del análisis y sin excepción a su nombre;
  `reportUnmatchedIgnoredErrors: true` para que una excepción huérfana se note.
- `.gitignore`: artefactos de Filament y worktrees locales.
- `.githooks/strix-guard.sha256`: pin vigente (`da34f9b8…`, el mismo que pinan el resto de los
  repos del ecosistema).
- Renumeré la lista de pendientes del README (el punto nuevo había quedado con «11.» delante del
  «10.»).

## Evidencia

- `pint --test` → `{"tool":"pint","result":"passed"}`.
- `phpstan analyse --memory-limit=1G` (nivel 8, sin baseline) → **[OK] No errors**.
- `composer install --dry-run` → *Nothing to install*: el lock satisface el `composer.json`.
- `pest` (suite completa, con `DB_HOST=127.0.0.1` contra el MariaDB local) → **780 passed**,
  9 rojos, 3 saltados.
- Los 5 ficheros de prueba nuevos (12 tests) → **verde**.
- Los 9 rojos son **preexistentes**: `HookPreCommitConPhpExcluidoTest` y `HookPrePushTest` montan
  un repo temporal sobre la rama `main` y el hook `pre-commit` de este repo la rechaza con
  `[BLOQUEO XEON]`. Comprobado **revirtiendo**: en un worktree en HEAD (sin estos cambios) fallan
  **11** tests, no 9 — el pin nuevo del escáner hace pasar dos de ellos.

## Commits

- `e22eaf9` — `docs(legal): el README dice la verdad y se registra el tratamiento de datos`
- `4ab2fef` — `chore(entorno): declara el entorno real y saca los restos del generador del análisis`
- `9a7f9f0` — `chore(seguridad): fija el pin vigente del escáner strix-guard`
- `b6c6b1a` — `chore(repo): ignora los worktrees locales`

## Qué quedó fuera

- **No se borró `tools/`**: los ejecutores no borran y el plan original lo pedía; queda anotado en
  `docs/PENDIENTES-PARA-CESAR.md` para su dueño. Lo que sí se hizo fue sacarlo del análisis.
- Los 9 rojos de los hooks **no** se tocaron: son de la política de ramas del hook y ajenos a este
  cambio.
- `WAITLIST_PURGE_AFTER` y las demás variables que faltan en `.env.example` siguen pendientes
  (`EnvExampleCompletoTest` queda en rojo por eso, y así lo dice el README).
- Sin push, PR, merge, release ni despliegue.
