# gitleaks-rango-pr-r4: PR #184 completo (Filament 5.12.4 de #178 + gitleaks limitado a HEAD)

## Por qué existe este r4 (léelo primero)

- r4 = r3 sin el comando de PHPStan sobre `tests/Feature/MfaProtegeAccionesTest.php`. Ese comando fue un error del plan r3: `phpstan.neon` solo analiza `app`, `tools`, `generador` y `presets`, no los tests, y los avisos que marca ese archivo ya estaban en develop con la misma forma. El constructor de r3 lo bloqueó, como pedía el plan, y el plan sellado no se edita: por eso r4.
- La Tarea 4 ya quedó hecha en r3 (commit `cc7c7b2a`): en r4 solo se verifica, no se repite el commit.
- La evidencia arranca de cero en `.superpowers/minimax/gitleaks-rango-pr-r4/`. No copies ni edites el `verificacion.txt` de r3.

## Contexto heredado de r3

- Reemplaza a `gitleaks-rango-pr` y `gitleaks-rango-pr-r2`, y **absorbe el PR #178** (`filament-5-12-2-seguridad`). Esos planes sellados se editaron en el estado después de sellar (enmiendas anexadas a mano), cosa que los invalida. Coordinación (dev-8a, 2-dic) decidió un r3 que cubra todo el diff de #184 contra develop, con evidencia desde cero. #178 se cerrará como integrado.
- Dependencia cruzada: el job «Pint + Pest» de develop falla en `composer audit` por los avisos de Filament (GHSA-qvqf-qc49-v7f8 y otros) que corrige #178, y #178 falla en «Secretos (gitleaks)» porque `gitleaks git .` con `fetch-depth: 0` recorre ramas remotas ajenas. Por eso la rama `fix/gitleaks-rango-pr` lleva fusionada `origin/feature/filament-5-12-2-seguridad` (merge `d1b89886`).
- **El código ya está implementado y commiteado.** El constructor solo cambia una cosa: la Tarea 4. Fuera de eso no edita código ni tests.
- Base del r3: el merge-base con `origin/develop` (`a62d497a`). El revisor ve el diff completo de #184.
- Commits que ya implementan las tareas: Filament `fa10eb5a`, `47bb7507`, `f677959d`; gitleaks `586b847b` (workflow + test) y `61c15ede` (`.gitleaksignore` + test); retiro del plan de gitleaks `43d9f41c`.

## Diagnóstico

- `composer.json:19` y `packages/hefesto-php/composer.json:21` piden `filament/filament: ^5.12.3`; `composer.lock` fija `v5.12.4` (Livewire `v4.4.10`), la serie que cierra los avisos. `public/js|css/filament/**` son los assets publicados por `php artisan filament:assets` para esa versión. `tests/Feature/MfaProtegeAccionesTest.php` fija `memo.route` en el snapshot reetiquetado por Livewire. `CLAUDE.md` y `packages/hefesto-php/README.md` documentan la versión.
- `.github/workflows/ci.yml`, job `secretos`, paso «Buscar credenciales en el historial»: `gitleaks git . --no-banner --redact --config .gitleaks.toml --log-opts=HEAD`. Escanea la historia completa alcanzable desde HEAD: el merge ref en un PR, la punta de develop/main en un push. El paso `gitleaks dir .` del árbol de trabajo no cambia.
- `.gitleaksignore` contiene exactamente las tres huellas `generic-api-key` del fixture falso del test del Sanitizador (`.superpowers/minimax/obsidian-*/ObsidianSyncTest.php.txt`), con un comentario que lo justifica; `tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php` fija esa lista cerrada.
- Defecto pendiente: `.superpowers/minimax/filament-5-12-2-seguridad/plan.md` entró versionado con la fusión (el commit `81f618ba` de #178 lo agregó). Es un artefacto de planificación fuera de alcance, igual que el de gitleaks, que ya se retiró en `43d9f41c`.

## Patrones de diseño (Refactoring Guru)

No aplica: son una actualización de dependencias, configuración de CI y tests de contrato.

## Reglas duras para el constructor

- Sin Docker, sin suite completa, sin PHPStan de todo el repo, sin E2E, sin `npm run build`, sin `composer update`. Nada se lanza envuelto en `carga-segura` salvo los comandos de verificación de abajo.
- Cada comando va con `bash $S/verificar.sh gitleaks-rango-pr-r4 <N> '<comando>'`, cuyo único efecto es anexar a `verificacion.txt`. **No copies ni edites** el `verificacion.txt` de los slugs anteriores.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Los tests que necesitan base de datos (por ejemplo `MfaProtegeAccionesTest`) no corren en local: la base de pruebas es MariaDB (las migraciones usan `REGEXP_REPLACE`, que SQLite no tiene) y Docker está prohibido. Los cubre el CI del PR #184.
- No hagas push, no abras PR, no hagas commits fuera de la Tarea 4. Si algo sale distinto de lo esperado, escribe `bloqueo.md` y para.

## Tarea 1: Filament 5.12.4 sin avisos de seguridad (ya implementada)

Verificación:

```bash
~/bin/carga-segura r3-audit -- composer audit --locked --no-interaction
~/bin/carga-segura r3-lint -- php -l tests/Feature/MfaProtegeAccionesTest.php
python3 -c "import json;v=[p['version'] for p in json.load(open('composer.lock'))['packages'] if p['name']=='filament/filament'][0];print(v);assert v=='v5.12.4'"
```

Criterios de aceptación:
- `composer audit --locked` sale con 0 y sin avisos de `filament/*`.
- `composer.lock` fija `filament/filament` en `v5.12.4`; `composer.json` y `packages/hefesto-php/composer.json` piden `^5.12.3`.
- La parte de BD de `MfaProtegeAccionesTest` la decide el CI del PR.

## Tarea 2: gitleaks del CI escanea solo desde HEAD (ya implementada)

Verificación:

```bash
~/bin/carga-segura r3-pest-gl -- ./vendor/bin/pest tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php
actionlint -ignore 'SC2016' .github/workflows/ci.yml
gitleaks git . --no-banner --redact --config .gitleaks.toml --log-opts=HEAD
```

Criterios de aceptación:
- El paso de historial de `secretos` contiene exactamente una vez `--log-opts=HEAD`, sin `--all`, conserva `fetch-depth: 0` y el paso `gitleaks dir .`.
- Los tres comandos salen con 0.
- Si el test de Pest necesita base de datos y no corre en SQLite, va a bloqueo.md (en las rondas anteriores corrió en local).

## Tarea 3: lista cerrada de huellas del fixture (ya implementada)

Verificación:

```bash
~/bin/carga-segura r3-pest-ig -- ./vendor/bin/pest tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php
test "$(grep -vcE '^\s*(#|$)' .gitleaksignore)" = 3
```

Criterios de aceptación:
- `.gitleaksignore` tiene exactamente las tres huellas (`b4687437…:289`, `73eee3eb…:289`, `6067e15b…:282`, todas `generic-api-key` en `ObsidianSyncTest.php.txt`) y su comentario de justificación.

## Tarea 4: retirar del diff el plan versionado de filament

Ya hecho en `cc7c7b2a`; si por algún motivo no estuviera, los pasos son:
1. `git rm --cached .superpowers/minimax/filament-5-12-2-seguridad/plan.md`. Se queda en disco: `.superpowers/` está en `.gitignore`.
2. `git commit --only -m "chore: retira del cambio el plan interno de filament" -- .superpowers/minimax/filament-5-12-2-seguridad/plan.md`

Verificación:

```bash
test -z "$(git ls-files -- .superpowers/minimax/filament-5-12-2-seguridad/plan.md .superpowers/minimax/gitleaks-rango-pr/plan.md .superpowers/minimax/gitleaks-rango-pr-r2/plan.md .superpowers/minimax/gitleaks-rango-pr-r3/plan.md .superpowers/minimax/gitleaks-rango-pr-r4/plan.md)"
diff <(git diff --name-only "$(git merge-base HEAD origin/develop)" HEAD | sort) <(sort .superpowers/minimax/gitleaks-rango-pr-r4/rutas-esperadas.txt)
```

Criterios de aceptación:
- Ningún `plan.md` de `.superpowers/minimax/` está versionado.
- El diff contra el merge-base con develop es exactamente la lista de `rutas-esperadas.txt` (35 rutas: las de la Tarea 1, `ci.yml`, `.gitleaksignore` y los dos tests de gitleaks). No hay ninguna ruta de más ni de menos.
- El árbol queda limpio fuera de `.superpowers/`.

## Evidencia final

La registra el carril, no el constructor. Empuja `fix/gitleaks-rango-pr` y anexa `verificar.sh gitleaks-rango-pr-r4 final` con el comando literal acordado:
`gh pr checks 184 -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view 184 -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 184 -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"`.
Exige todos los checks en pass/skipping, «Secretos (gitleaks)» y «Pint + Pest» incluidos, y `headRefOid` igual a HEAD.

Revisa Codex; confirma Opus en solo lectura (Copilot sin créditos). Crítica del plan omitida (ARQ_CRITICA_PLAN=0): reúne dos planes ya criticados y revisados, sin código nuevo salvo el retiro de un artefacto.

## Fuera de alcance

- Cualquier cambio de código, tests, workflows o dependencias fuera de la Tarea 4.
- Reescribir historia, rebase o push forzado.
- Tocar `verificacion.txt` de otros slugs o planes en el estado.

PLAN_LISTO
