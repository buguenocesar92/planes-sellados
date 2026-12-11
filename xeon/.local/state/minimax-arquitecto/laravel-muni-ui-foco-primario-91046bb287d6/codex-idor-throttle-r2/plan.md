# Plan r2: poder ARCOP sin rutas manipuladas y tope de credencial atómico (0.24.1, Seguridad) — evidencia desde cero

Repo: `laravel-muni-ui`, worktree `/home/cesar/ai-worktrees/laravel-muni-ui-foco-primario`, rama
`bugfix/claude-foco-boton-primario-20261130` (PR #57 en `Graneros-Municipalidad/laravel-muni-ui`, base `develop`,
versión 0.24.1 sin publicar). Zona sensible: identidad, archivos y datos personales (Ley 21.719).

**Por qué existe este slug.** El slug anterior `codex-idor-throttle` tiene la evidencia cortada (bloques de
`verificacion.txt` sin `fin` por verificaciones en paralelo). Por decisión del coordinador (2-dic) se rehace con slug
nuevo y **evidencia generada desde cero**. El slug viejo no se toca.

**Base de revisión: `777ec4640864f10ca0af4fcb36ded09e1782355e`** («test(arcop): rojos de ruta manipulada y tope no
atómico»: los tests de aceptación, escritos y commiteados por el arquitecto). **Commits de código que este plan declara
y reutiliza** (ya están en la rama, encima de la base; no se rehacen salvo que una verificación falle):

| Commit | Tarea | Qué hace |
|---|---|---|
| `67fca4e` | 1 | `->preventFilePathTampering()` en `FileUpload::make('acreditacion_path')` |
| `5d4a197` | 2 | `reservarIntento()` con `RateLimiter::increment` antes del verificador; `cerrarIntento()` sin `hit` |
| `7ea24ee` | 3 | Ítem de «Seguridad» en `CHANGELOG.md` (Sin publicar, 0.24.1) |

HEAD al sellar: `7ea24ee8e19f87d35ba87858e6b8747998f503b2`.

**Reglas del entorno (César, 2-dic 02:30).** El CI/CD del Xeon está apagado. En el Xeon no se corren suites completas,
E2E, builds ni Docker: local, solo el test puntual de cada tarea por `~/bin/carga-segura`. La verificación pesada
(Pint + PHPStan + Pest completo, `.github/workflows/ci.yml`) la hace el CI del PR #57 en GitHub.

**Cómo se trabaja.**

- **Una verificación a la vez**: nunca dos `verificar.sh` en paralelo ni en segundo plano; cada uno termina antes de
  lanzar el siguiente. `verificacion.txt` solo se anexa: nunca se edita, renombra ni borra.
- Cada comando de este plan se registra con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh
  codex-idor-throttle-r2 <N|final> [--rojo] '<comando literal>'`, **con el texto exacto** de este plan.
- Sin Docker. Sin subir ni exportar `CARGA_*`. Nunca `pkill -f`.

## Diagnóstico

Rutas y líneas sobre `0923713` (padre de la base); Filament `v5.12.2`, Laravel `v13.44.1` en el `vendor/` del worktree.
Hallazgos de Codex en `/home/cesar/ai-worktrees/dev26/codex-completa-arcop-enmascara-documento.md`.

### Hallazgo 1 (ALTA): ruta del poder controlada por el navegador (IDOR)

- `src/Filament/Privacidad/SolicitudResource.php:226-245`: `FileUpload::make('acreditacion_path')` sin
  `preventFilePathTampering()`. Un string en `data.acreditacion_path` (escribible por Livewire) no pasa por las reglas
  de archivo (`vendor/filament/forms/src/Components/BaseFileUpload.php:775-776` filtra solo `TemporaryUploadedFile`),
  llega a `CreateSolicitud.php:141-146` y se guarda; `SolicitudResource.php:982-1000` (`acreditacion()`) lo sirve.
- API real (`BaseFileUpload.php`): `:489` `preventFilePathTampering(bool|Closure $condition = true, ?Closure
  $allowFilePathUsing = null)`; `:749-770` agrega la regla que exige que cada string esté en `getOriginalFilePaths()`
  (`:1083-1105`, vacío en el alta porque no hay registro) o lo apruebe `allowFilePathUsing`; si no, falla con
  `filament-forms::validation.tampered_file_path`. En el alta solo pasa un `TemporaryUploadedFile` subido en la
  petición. `:850-860` y `:937-948` protegen además `removeUploadedFile` y `getUploadedFiles`.
- Otros `FileUpload` en `src/`: `grep -rn "FileUpload::make\|MediaLibraryFileUpload" src` → solo
  `SolicitudResource.php:226`.

### Hallazgo 2 (MEDIA): el tope de credenciales no es atómico

- `CreateSolicitud.php:90` consultaba `alcanzoElTope()` (`tooManyAttempts`), `:101` verificaba y `:107` →
  `contarIntento()` hacía `RateLimiter::hit` recién en el fallo: altas concurrentes pasaban todas bajo el tope.
- `RateLimiter::increment()` (`vendor/laravel/framework/src/Illuminate/Cache/RateLimiter.php:161`) es atómico y
  devuelve el conteo nuevo; `decrement()` (`:192`) es `increment(-1)`; el temporizador se crea con `add`.

### Tests de aceptación (en la base, no se tocan)

- `tests/PanelArcopTest.php`, sección «La ruta del poder no la decide el navegador»: protección activada (rojo), ruta
  escrita a mano rechazada (rojo), subida real aceptada (control).
- `tests/IntentosDeCredencialDelAltaTest.php`, sección «El intento se reserva antes de verificar»: intento ya contado
  al verificar (rojo), 5 en vuelo frenan al sexto, frenado sin gastar la otra llave.
- Medido por el arquitecto sobre el código de la base (2026-12-01): `3 failed, 54 passed` en los dos archivos, cada
  rojo por la razón correcta (`false is true`; `Component has no errors`; el verificador vio `[[0, 0], [1, 1]]`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son dos arreglos de causa en un punto cada uno (activar una opción
  de Filament y reordenar reserva/verificación en un método); no hay tres casos ni acoplamiento probado.

## Tarea 1: el poder solo se acepta si se subió en esta petición

Código: commit `67fca4e` (`src/Filament/Privacidad/SolicitudResource.php`, solo agrega el comentario y
`->preventFilePathTampering()` tras `->visibility('private')`, sin `allowFilePathUsing`).

**Rojo sobre el código de la base.** El comando pone temporalmente el archivo de la base, corre los dos tests y
restaura el de HEAD al salir (`trap`), en un solo `verificar.sh`. Usa `git show`, no `checkout`: no toca el índice.
El arquitecto no puede ensayarlo (su sesión tiene vedado escribir en `src/`); si el comando no corre tal cual, `bloqueo.md` con la salida literal:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh codex-idor-throttle-r2 1 --rojo 'F=src/Filament/Privacidad/SolicitudResource.php; trap "git -c core.fsmonitor= show HEAD:$F > $F" EXIT; git -c core.fsmonitor= show 777ec4640864f10ca0af4fcb36ded09e1782355e:$F > $F && ~/bin/carga-segura r2-idor-rojo -- vendor/bin/pest tests/PanelArcopTest.php --filter="rutas manipuladas|escrita a mano"'
bash $S/verificar.sh codex-idor-throttle-r2 1 'git -c core.fsmonitor= diff --quiet HEAD -- src/ && git -c core.fsmonitor= diff --cached --quiet HEAD -- src/'
bash $S/verificar.sh codex-idor-throttle-r2 1 '~/bin/carga-segura r2-idor-verde -- vendor/bin/pest tests/PanelArcopTest.php --fail-on-skipped'
bash $S/verificar.sh codex-idor-throttle-r2 1 'php vendor/bin/pint --test src/Filament/Privacidad/SolicitudResource.php'
```

Esperado: el rojo falla con `2 failed`; el árbol y el índice vuelven a HEAD; `PanelArcopTest.php` pasa entero.

## Tarea 2: el intento de credencial se reserva antes de verificar

Código: commit `5d4a197` (`src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php`): `reservarIntento()`
incrementa las dos llaves con `RateLimiter::increment($llave, VENTANA_DE_FALLOS_EN_SEGUNDOS)` antes del verificador;
si `max($conteos) > MAXIMO_FALLOS_DE_CREDENCIAL`, `decrement` en las dos, bitácora `identidad.verificacion_bloqueada`
y aviso de tope. Acierto: `clear` en las dos. Fallo: sin otro `hit`, solo bitácora `identidad.verificacion_fallida`
con el método. Una excepción del verificador deja la reserva contada. Mismas llaves, tope 5, ventana 900 s.

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh codex-idor-throttle-r2 2 --rojo 'F=src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php; trap "git -c core.fsmonitor= show HEAD:$F > $F" EXIT; git -c core.fsmonitor= show 777ec4640864f10ca0af4fcb36ded09e1782355e:$F > $F && ~/bin/carga-segura r2-throttle-rojo -- vendor/bin/pest tests/IntentosDeCredencialDelAltaTest.php --filter="ya está contado"'
bash $S/verificar.sh codex-idor-throttle-r2 2 'git -c core.fsmonitor= diff --quiet HEAD -- src/ && git -c core.fsmonitor= diff --cached --quiet HEAD -- src/'
bash $S/verificar.sh codex-idor-throttle-r2 2 '~/bin/carga-segura r2-throttle-verde -- vendor/bin/pest tests/IntentosDeCredencialDelAltaTest.php --fail-on-skipped'
bash $S/verificar.sh codex-idor-throttle-r2 2 '! grep -nE "tooManyAttempts|RateLimiter::hit" src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php'
bash $S/verificar.sh codex-idor-throttle-r2 2 'php vendor/bin/pint --test src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php'
```

Esperado: el rojo falla con `1 failed`; árbol e índice vuelven a HEAD; los 13 tests del archivo pasan.

## Tarea 3: CHANGELOG

Código: commit `7ea24ee` (ítem en `## [Sin publicar]` → `### Seguridad`).

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh codex-idor-throttle-r2 3 'grep -q "preventFilePathTampering()" CHANGELOG.md && grep -q "RateLimiter::increment" CHANGELOG.md'
bash $S/verificar.sh codex-idor-throttle-r2 3 'test "$(git -c core.fsmonitor= diff -U0 777ec4640864f10ca0af4fcb36ded09e1782355e -- CHANGELOG.md | grep -c "^+[^+]")" -le 7'
```

## Verificación final

### Paso 1: alcance y escáneres (uno por uno)

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh codex-idor-throttle-r2 final 'test "$(git -c core.fsmonitor= diff --name-only 777ec4640864f10ca0af4fcb36ded09e1782355e HEAD | LC_ALL=C sort | tr "\n" " ")" = "CHANGELOG.md src/Filament/Privacidad/SolicitudResource.php src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php "'
bash $S/verificar.sh codex-idor-throttle-r2 final 'git -c core.fsmonitor= diff --quiet 777ec4640864f10ca0af4fcb36ded09e1782355e HEAD -- tests/'
bash $S/verificar.sh codex-idor-throttle-r2 final 'test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=no)"'
bash $S/verificar.sh codex-idor-throttle-r2 final 'red-team-fuzzer --base 777ec4640864f10ca0af4fcb36ded09e1782355e . > /dev/null'
bash $S/verificar.sh codex-idor-throttle-r2 final 'universal-pattern-detector --with-semgrep --base 777ec4640864f10ca0af4fcb36ded09e1782355e . > /dev/null'
```

### Paso 2: rama empujada y CI del PR #57 en verde

La rama ya está en `origin` con `7ea24ee`. Si hubo commits nuevos en esta ronda, se empuja solo esta rama, sin forzar:
`GIT_SSH_COMMAND="ssh -o ServerAliveInterval=15 -o ServerAliveCountMax=8" git -c core.fsmonitor= push origin
bugfix/claude-foco-boton-primario-20261130`. Después:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh codex-idor-throttle-r2 final 'test "$(GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr view 57 -R Graneros-Municipalidad/laravel-muni-ui --json headRefOid -q .headRefOid)" = "$(git -c core.fsmonitor= rev-parse HEAD)"'
bash $S/verificar.sh codex-idor-throttle-r2 final 'GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr checks 57 --watch --fail-fast -R Graneros-Municipalidad/laravel-muni-ui'
bash $S/verificar.sh codex-idor-throttle-r2 final 'GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr checks 57 -R Graneros-Municipalidad/laravel-muni-ui --json bucket | jq -e "length > 0 and all(.[]; .bucket == \"pass\" or .bucket == \"skipping\")"'
```

El segundo `gh pr checks` exige que haya checks y que todos sean `pass` o `skipping`. **Si GitHub no reporta ningún
check** (a 2-dic el workflow `CI` del repo figura `disabled_manually` en la organización nueva), **no** se habilita
nada desde aquí: se escribe `bloqueo.md` con la salida literal de `gh workflow list --all -R
Graneros-Municipalidad/laravel-muni-ui` y se termina. Si el CI corre y falla, se lee el log (`gh run view <id>
--log-failed`), se corrige en un commit, se empuja y se repiten los tres comandos. El token nunca se imprime.

## Fuera de alcance

- No tocar el slug viejo `codex-idor-throttle` (ni su `verificacion.txt` ni sus `.ronda1`), `~/.claude`, el arnés,
  `verificar.sh`, `proveedores.sh`, ni variables `CARGA_*`.
- No tocar `tests/` ni `.env*`. No cambiar `acreditacion()`, el formato de las llaves, el tope ni la ventana.
- No habilitar workflows ni cambiar ajustes del repo u organización en GitHub.
- Sin PR nuevo, merge ni tag; el único push permitido es el de esta rama, sin forzar. Sin Docker, suites completas,
  E2E ni builds locales; sin `composer update`/`require`; sin `git add -A`/`git add .`; sin `--no-verify`.
- Nada de `exec()`, `shell_exec()`, `system()`, `passthru()` ni backticks en PHP.

PLAN_LISTO
