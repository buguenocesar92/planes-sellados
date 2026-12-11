# Plan: poder ARCOP sin rutas manipuladas y tope de credencial atómico (0.24.1, Seguridad)

Repo: `laravel-muni-ui`, worktree `/home/cesar/ai-worktrees/laravel-muni-ui-foco-primario`, rama
`bugfix/claude-foco-boton-primario-20261130` (PR #57, versión 0.24.1 sin publicar). Zona sensible: identidad,
archivos y datos personales (Ley 21.719). Sin push, PR, merge ni etiqueta.

**Base fija: `777ec4640864f10ca0af4fcb36ded09e1782355e`** (commit del arquitecto «test(arcop): rojos de ruta manipulada y tope no atómico», encima
de `0923713`). Los tests de aceptación ya están commiteados en la base; el constructor **no los toca**.

**Cómo se leen los bloques.** Cada bloque define `S` porque puede correr en un shell nuevo. Dentro de las comillas
simples de `verificar.sh` no se usan variables del shell: las rutas van literales. Todo lo pesado va por
`~/bin/carga-segura <nombre> -- <cmd>`.

**Salida por bloqueo.** Si algo de este plan es imposible, `bloqueo.md` con la salida literal y, si se tomó el
marcador, `/home/cesar/Dev/scripts/sesion soltar .`.

## Diagnóstico

Rutas y líneas sobre `0923713`; Filament `v5.12.2` (`vendor/filament/forms`), Laravel `v13.44.1`. Hallazgos de Codex
en `/home/cesar/ai-worktrees/dev26/codex-completa-arcop-enmascara-documento.md`.

### Hallazgo 1 (ALTA): ruta del poder controlada por el navegador (IDOR)

- `src/Filament/Privacidad/SolicitudResource.php:226-245`: `FileUpload::make('acreditacion_path')` (disco de
  evidencia, `directory('acreditaciones')`, privado, `downloadable()`) **sin** `preventFilePathTampering()`.
- Sin esa opción, el estado del campo es un arreglo que Livewire deja escribir desde el cliente
  (`data.acreditacion_path`). Un elemento **string** no pasa por las reglas de archivo
  (`vendor/filament/forms/src/Components/BaseFileUpload.php:775-776` filtra solo `TemporaryUploadedFile`) y se
  guarda tal cual. `CreateSolicitud.php:141-146` (`rutaDeAcreditacion`) lo pasa a `Solicitudes::registrar()`.
- `SolicitudResource.php:982-1000` (`acreditacion()`) sirve cualquier ruta bajo `acreditaciones/` sin `..`. Resultado:
  un funcionario con recepción y resolución fija la ruta de un poder de otro expediente (u otro sistema si comparten
  disco) y lo descarga. Preexistente desde `434c70e4`; se corrige aquí.
- **API real comprobada en el vendor** (`BaseFileUpload.php`):
  - `:489` `preventFilePathTampering(bool|Closure $condition = true, ?Closure $allowFilePathUsing = null)`;
  - `:749-770` con la opción activa agrega una regla: cada string debe estar en `getOriginalFilePaths()` (las rutas
    del registro, `:1083-1105`) o aprobarlo `allowFilePathUsing`; si no, falla con
    `filament-forms::validation.tampered_file_path`;
  - en el **alta no hay registro** (`getRecord()` nulo → `[]`), así que con la opción activa ninguna ruta string es
    válida y solo pasa un `TemporaryUploadedFile` subido en la petición. Es exactamente lo que se quiere: no se
    necesita `allowFilePathUsing`.
  - `:850-860` y `:937-948`: la misma comprobación protege `removeUploadedFile` y `getUploadedFiles` (no se
    generan URLs de rutas manipuladas).
- **Otros `FileUpload` en `src/`:** `grep -rn "FileUpload::make\|MediaLibraryFileUpload" src` da solo
  `SolicitudResource.php:226`. No hay más campos con el mismo hueco.
- Tests de hoy (`tests/PanelArcopTest.php:713`) cubren el recorrido de rutas en la descarga, no la sustitución por
  otra ruta válida.

### Hallazgo 2 (MEDIA): el tope de credenciales no es atómico

- `src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php:90` consulta `alcanzoElTope()`
  (`:180-189`, `RateLimiter::tooManyAttempts`), `:101` llama al verificador y recién `:107` → `contarIntento()`
  (`:197-212`) hace `RateLimiter::hit` en el fallo. N altas concurrentes ven todas el contador < 5 y llegan todas
  al verificador: más de 5 credenciales probadas por ventana.
- `RateLimiter::increment($key, $decay, $amount)` (`vendor/laravel/framework/src/Illuminate/Cache/RateLimiter.php:161`)
  es atómico sobre la caché (`cache->increment`) y **devuelve el conteo nuevo**; `decrement()` (`:192`) es
  `increment(-1)`. El temporizador de la ventana se crea con `add`, así que reservar no alarga la ventana.

### Rojo demostrado por el arquitecto sobre la base

Con los tests de aceptación y sin el arreglo (`vendor/bin/pest tests/PanelArcopTest.php
tests/IntentosDeCredencialDelAltaTest.php`, 2026-12-01): `Tests: 3 failed, 54 passed`. Los tres rojos, cada uno por
la razón correcta:

- `el campo del poder tiene activada la protección…` → `Failed asserting that false is true` (`PanelArcopTest.php:798`);
- `no acepta una ruta del disco escrita a mano…` → `Component has no errors` (la ruta ajena se aceptó);
- `cuando el verificador corre, el intento ya está contado…` → el verificador vio `[[0, 0], [1, 1]]` en vez de
  `[[1, 1], [2, 2]]`.

Los demás tests nuevos (control de subida real, 5 en vuelo, frenado sin gastar la otra llave) y los anteriores pasan.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son dos arreglos de causa en un solo punto cada uno (activar una
  opción de Filament y reordenar reserva/verificación en un método); no hay tres casos ni acoplamiento probado.

## Tarea 1: el poder solo se acepta si se subió en esta petición (TDD)

### Archivos

- Cambia: `src/Filament/Privacidad/SolicitudResource.php` (solo la cadena de `FileUpload::make('acreditacion_path')`).
- Tests de aceptación (ya en la base, **no se tocan**): `tests/PanelArcopTest.php`, sección
  «La ruta del poder no la decide el navegador»:
  - `el campo del poder tiene activada la protección contra rutas manipuladas` (rojo);
  - `no acepta una ruta del disco escrita a mano en lugar de un archivo subido` (rojo: hoy se registra la solicitud
    con la ruta ajena);
  - `un poder subido de verdad se sigue recibiendo y queda en su propia ruta` (control, verde antes y después).

### Cambio exacto

En la cadena del campo, inmediatamente después de `->visibility('private')` (y su comentario), agregar:

```php
                        // La ruta la pone Filament al guardar el archivo subido,
                        // nunca el navegador: sin esto, un string en el estado de
                        // Livewire pasaba sin validar y «Descargar el poder»
                        // entregaba el documento de otro expediente (IDOR). En el
                        // alta no hay ruta previa legítima, así que solo vale un
                        // archivo subido en esta misma petición.
                        ->preventFilePathTampering()
```

Sin `allowFilePathUsing`. No se cambia nada más del campo ni de `acreditacion()`.

### Pasos

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
/home/cesar/Dev/scripts/sesion estado .
bash $S/verificar.sh codex-idor-throttle 1 'test "$(git -c core.fsmonitor= rev-parse HEAD)" = 777ec4640864f10ca0af4fcb36ded09e1782355e'
bash $S/verificar.sh codex-idor-throttle 1 'test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=no)"'
/home/cesar/Dev/scripts/sesion tomar . "codex-idor-throttle: poder sin rutas manipuladas y tope atómico (0.24.1)"
bash $S/verificar.sh codex-idor-throttle 1 --rojo '~/bin/carga-segura idor-rojo -- vendor/bin/pest tests/PanelArcopTest.php --filter="rutas manipuladas|escrita a mano"'
```

Si HEAD no es la base o el árbol tiene cambios rastreados, `bloqueo.md` (sin tomar el marcador).

Aplicar el cambio exacto y luego:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh codex-idor-throttle 1 '~/bin/carga-segura idor-verde -- vendor/bin/pest tests/PanelArcopTest.php --fail-on-skipped'
bash $S/verificar.sh codex-idor-throttle 1 'php vendor/bin/pint --test src/Filament/Privacidad/SolicitudResource.php'
git -c core.fsmonitor= commit --only -m "fix(arcop): el poder del representante no acepta rutas puestas desde el navegador

Sin preventFilePathTampering, un string en data.acreditacion_path pasaba sin
validar y la descarga del poder entregaba el documento de otro expediente
(IDOR, hallazgo de Codex). En el alta solo vale un archivo subido." -- src/Filament/Privacidad/SolicitudResource.php
```

Salida esperada: el rojo sale 0 en `verificar.sh --rojo` (los 2 tests fallan); el verde, `Tests: … passed`, 0 failed.

### Criterios de aceptación

- Los tres tests de la sección pasan; el resto de `PanelArcopTest.php` sigue verde.
- `git diff 777ec4640864f10ca0af4fcb36ded09e1782355e HEAD -- src/Filament/Privacidad/SolicitudResource.php` solo agrega el comentario y
  `->preventFilePathTampering()`.

## Tarea 2: el intento de credencial se reserva antes de verificar (TDD)

### Archivos

- Cambia: `src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php`.
- Tests de aceptación (ya en la base, **no se tocan**): `tests/IntentosDeCredencialDelAltaTest.php`, sección
  «El intento se reserva antes de verificar»:
  - `cuando el verificador corre, el intento ya está contado en las dos llaves` (rojo: hoy ve `[0, 0]`; exige
    `[[1, 1], [2, 2]]` y que tras dos fallos el contador sea 2, no 4);
  - `con 5 intentos en vuelo, el sexto no llega al verificador` (guarda);
  - `un intento frenado por el tope no gasta intentos de la otra llave` (guarda contra reservar sin devolver).
  Los 10 tests anteriores del archivo (topes, ventana, acierto que limpia, bitácora) siguen valiendo sin cambio.

### Contrato exacto

Reemplazar `alcanzoElTope()` + `contarIntento()` por esta secuencia en `handleRecordCreation()`:

1. `$llaves = $this->llavesDeIntentos($titular);` (sin cambio: mismo formato de llaves).
2. **Reserva atómica, antes del verificador:**

```php
    /**
     * Cuenta el intento en las dos llaves ANTES de verificar, con el incremento
     * atómico de la caché. Si alguna queda por encima del tope, devuelve la
     * reserva en las dos (el intento no llegó al verificador) y avisa que no.
     *
     * @param  array{0: string, 1: string}  $llaves
     */
    private function reservarIntento(array $llaves): bool
    {
        $conteos = [];

        foreach ($llaves as $llave) {
            $conteos[] = RateLimiter::increment($llave, self::VENTANA_DE_FALLOS_EN_SEGUNDOS);
        }

        if (max($conteos) <= self::MAXIMO_FALLOS_DE_CREDENCIAL) {
            return true;
        }

        foreach ($llaves as $llave) {
            RateLimiter::decrement($llave, self::VENTANA_DE_FALLOS_EN_SEGUNDOS);
        }

        return false;
    }
```

3. Si `reservarIntento()` devuelve `false`: `registrar('identidad.verificacion_bloqueada', [], $titular)` y
   `rechazar(AVISO_DE_TOPE_TITULO, AVISO_DE_TOPE_CUERPO)` (igual que hoy).
4. Verificador (igual que hoy).
5. Acierto: `RateLimiter::clear()` en las dos llaves. Fallo: **no** se suma otro hit (la reserva es el fallo); solo
   `registrar('identidad.verificacion_fallida', ['metodo' => $verificacion->metodo], $titular)`. Nunca el valor
   tipeado ni su hash en `datos`.
6. Si el verificador lanza una excepción, la reserva queda contada (falla cerrado): sin `try/finally` que la
   devuelva. Dejarlo dicho en el docblock.

Se elimina `alcanzoElTope()`; `contarIntento()` queda solo con el acierto/fallo del paso 5 (o se renombra a
`cerrarIntento()`), sin `RateLimiter::hit`. Actualizar el comentario de `:87-89` para que diga «se reserva antes».
`grep -n "tooManyAttempts\|RateLimiter::hit" src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php`
debe quedar vacío.

### Pasos

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh codex-idor-throttle 2 --rojo '~/bin/carga-segura throttle-rojo -- vendor/bin/pest tests/IntentosDeCredencialDelAltaTest.php --filter="ya está contado"'
```

Aplicar el contrato y luego:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh codex-idor-throttle 2 '~/bin/carga-segura throttle-verde -- vendor/bin/pest tests/IntentosDeCredencialDelAltaTest.php --fail-on-skipped'
bash $S/verificar.sh codex-idor-throttle 2 '! grep -nE "tooManyAttempts|RateLimiter::hit" src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php'
bash $S/verificar.sh codex-idor-throttle 2 'php vendor/bin/pint --test src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php'
git -c core.fsmonitor= commit --only -m "fix(arcop): el intento de credencial se reserva antes de verificar

Se consultaba el tope, se verificaba y recién al final se sumaba el fallo:
altas concurrentes pasaban todas bajo el tope (hallazgo de Codex). Ahora
RateLimiter::increment reserva el intento de forma atómica en las dos llaves
y se devuelve si queda por encima del tope." -- src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php
```

### Criterios de aceptación

- Los 13 tests del archivo pasan (10 previos + 3 nuevos).
- Mismas llaves, mismo tope (5), misma ventana (900 s), mismo aviso, mismos eventos de bitácora sin lo tipeado.

## Tarea 3: CHANGELOG

En `CHANGELOG.md`, sección `## [Sin publicar]` → `### Seguridad`, agregar al final de la lista (después del ítem
«La credencial del alta se podía probar sin límite.»):

```markdown
- **El poder del representante aceptaba una ruta puesta desde el navegador** (IDOR, preexistente desde 0.22). El
  campo `acreditacion_path` del alta no activaba `preventFilePathTampering()`: un string en el estado de Livewire se
  guardaba sin validar y «Descargar el poder» entregaba el documento de otro expediente (o de otro sistema si
  comparten disco). Ahora solo se acepta un archivo subido en la misma petición. Además, el tope de credenciales
  reserva el intento de forma atómica (`RateLimiter::increment`) antes de llamar al verificador: altas enviadas a
  la vez ya no pasan juntas bajo el tope. Candados: `PanelArcopTest` e `IntentosDeCredencialDelAltaTest`.
```

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh codex-idor-throttle 3 'grep -q "preventFilePathTampering()" CHANGELOG.md && grep -q "RateLimiter::increment" CHANGELOG.md'
bash $S/verificar.sh codex-idor-throttle 3 'test "$(git -c core.fsmonitor= diff -U0 777ec4640864f10ca0af4fcb36ded09e1782355e -- CHANGELOG.md | grep -c "^+[^+]")" -le 7'
git -c core.fsmonitor= commit --only -m "docs(changelog): 0.24.1 corrige la ruta manipulada del poder y el tope no atómico" -- CHANGELOG.md
```

## Verificación final (ronda 2, 2-dic: reemplaza la suite local)

**Estado.** Las Tareas 1–3 ya están construidas y commiteadas sobre la base: `67fca4e` (Tarea 1), `5d4a197`
(Tarea 2), `7ea24ee` (Tarea 3). En la ronda 1 la suite local dio `1681 passed` y PHPStan `No errors`, pero la
revisión 1 fue un rechazo **mecánico**: tres bloques de `verificacion.txt` quedaron sin `fin` porque se lanzaron
verificaciones en paralelo. El arquitecto archivó esa evidencia en `verificacion.ronda1.txt` (ahí están los rojos de
las Tareas 1 y 2, además de «Rojo demostrado por el arquitecto») y `verificacion.txt` empieza vacío.

**Reglas de César (2-dic 02:30).** El CI/CD del Xeon está apagado. En el Xeon **no** se corren suites completas, E2E,
builds ni Docker: local solo los tests puntuales de cada tarea, por `~/bin/carga-segura`. La verificación pesada
(Pint + PHPStan + Pest completo, `.github/workflows/ci.yml`) la hace el CI del PR #57 en GitHub
(`Graneros-Municipalidad/laravel-muni-ui`, base `develop`).

**Cómo se trabaja en esta ronda.**

- No se rehace ningún commit, salvo que una verificación falle.
- Los rojos **no se repiten**: el código ya está arreglado, así que un `--rojo` saldría verde y no probaría nada.
- **Una verificación a la vez**: nunca dos `verificar.sh` en paralelo ni en segundo plano.
- `verificacion.txt` solo se anexa.

### Paso 1: verdes livianos por tarea y escáneres (uno por uno, en orden)

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh codex-idor-throttle 1 '~/bin/carga-segura idor-verde -- vendor/bin/pest tests/PanelArcopTest.php --fail-on-skipped'
bash $S/verificar.sh codex-idor-throttle 1 'php vendor/bin/pint --test src/Filament/Privacidad/SolicitudResource.php'
bash $S/verificar.sh codex-idor-throttle 2 '~/bin/carga-segura throttle-verde -- vendor/bin/pest tests/IntentosDeCredencialDelAltaTest.php --fail-on-skipped'
bash $S/verificar.sh codex-idor-throttle 2 '! grep -nE "tooManyAttempts|RateLimiter::hit" src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php'
bash $S/verificar.sh codex-idor-throttle 2 'php vendor/bin/pint --test src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php'
bash $S/verificar.sh codex-idor-throttle 3 'grep -q "preventFilePathTampering()" CHANGELOG.md && grep -q "RateLimiter::increment" CHANGELOG.md'
bash $S/verificar.sh codex-idor-throttle final 'test "$(git -c core.fsmonitor= diff --name-only 777ec4640864f10ca0af4fcb36ded09e1782355e HEAD | LC_ALL=C sort | tr "\n" " ")" = "CHANGELOG.md src/Filament/Privacidad/SolicitudResource.php src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php "'
bash $S/verificar.sh codex-idor-throttle final 'git -c core.fsmonitor= diff --quiet 777ec4640864f10ca0af4fcb36ded09e1782355e HEAD -- tests/'
bash $S/verificar.sh codex-idor-throttle final 'test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=no)"'
bash $S/verificar.sh codex-idor-throttle final 'red-team-fuzzer --base 777ec4640864f10ca0af4fcb36ded09e1782355e . > /dev/null'
bash $S/verificar.sh codex-idor-throttle final 'universal-pattern-detector --with-semgrep --base 777ec4640864f10ca0af4fcb36ded09e1782355e . > /dev/null'
```

Si alguno falla, se corrige en un commit nuevo (`git commit --only -- <rutas>`) y se repite ese comando. Si un
escáner sale 1, se corre a mano para ver el hallazgo y se corrige (no se silencia).

### Paso 2: empujar la rama y esperar el CI del PR #57

Solo esta rama, sin forzar, al remoto `origin` (ya apunta a `Graneros-Municipalidad`):

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
GIT_SSH_COMMAND="ssh -o ServerAliveInterval=15 -o ServerAliveCountMax=8" git -c core.fsmonitor= push origin bugfix/claude-foco-boton-primario-20261130
bash $S/verificar.sh codex-idor-throttle final 'test "$(GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr view 57 -R Graneros-Municipalidad/laravel-muni-ui --json headRefOid -q .headRefOid)" = "$(git -c core.fsmonitor= rev-parse HEAD)"'
bash $S/verificar.sh codex-idor-throttle final 'GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr checks 57 --watch --fail-fast -R Graneros-Municipalidad/laravel-muni-ui'
bash $S/verificar.sh codex-idor-throttle final 'GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr checks 57 -R Graneros-Municipalidad/laravel-muni-ui --json bucket | jq -e "length > 0 and all(.[]; .bucket == \"pass\" or .bucket == \"skipping\")"'
```

El primer `gh pr checks` espera a que terminen; el segundo exige que haya checks y que **todos** sean `pass` o
`skipping` (un `cancel` o un `fail` no cuentan como verde). Si el CI falla, se lee el log
(`gh run view <id> --log-failed -R Graneros-Municipalidad/laravel-muni-ui`, con el mismo `GH_TOKEN`), se corrige en un
commit, se empuja y se repiten los tres comandos. Si GitHub no arranca ningún check en 20 minutos después del push,
`bloqueo.md` con la salida literal. El token nunca se imprime.

Al terminar: `/home/cesar/Dev/scripts/sesion soltar .` si este carril tomó el marcador.

## Fuera de alcance

- No tocar `~/.claude`, el arnés de revisión, `verificar.sh`, `proveedores.sh`, ni ninguna variable `CARGA_MAX_*` o
  `CARGA_*` (no exportarlas ni cambiarlas).
- No tocar `tests/` (los tests de aceptación son del arquitecto y están en la base), ni `.env*`.
- No cambiar `acreditacion()` (la descarga), ni el formato de las llaves del limitador, ni el tope o la ventana.
- Sin PR nuevo, merge ni tag. El único push permitido es el de esta rama (paso «Empujar la rama» de la ronda 2),
  sin forzar.
- Sin Docker, sin suites completas, E2E ni builds locales; sin `composer update`/`require`; sin `git add -A`/`git add .`;
  sin `--no-verify`.
- Nada de `exec()`, `shell_exec()`, `system()`, `passthru()` ni backticks en PHP.

PLAN_LISTO
