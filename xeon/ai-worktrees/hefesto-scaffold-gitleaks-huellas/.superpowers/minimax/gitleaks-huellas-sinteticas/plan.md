# Plan gitleaks-huellas-sinteticas: silenciar en `.gitleaksignore` tres huellas de valores sintéticos de tests

Repo `Hefesto-spa/hefesto-scaffold` (Hefesto) · worktree `/home/cesar/ai-worktrees/hefesto-scaffold-gitleaks-huellas` ·
rama `fix/gitleaks-huellas-sinteticas` desde `origin/develop` `4939fe2a` (base fija `BASE=4939fe2a89a2cf4f93a60abfaa88b66748796ef7`; develop avanzó de
`f61ce626` a `4939fe2a` durante el sellado y el worktree se adelantó con `merge --ff-only` antes de construir; ese avance
no toca `.gitleaksignore`, el test ni ninguna de las tres ramas, medido con `git diff --stat f61ce626 4939fe2a`). **Zona sensible** (gate de secretos): se
construye, se revisa y la PR a `develop` queda abierta, SIN merge; César decide tras la confirmación de otra casa.
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Datos de cliente: no

Sin datos reales. Los tres valores son textos inventados de tests (citados abajo); no hay credenciales.

## Diagnóstico

Medido por el arquitecto el 10-dic con gitleaks 8.30.1, la config neutra del gate
(`~/Dev/scripts/strix-guard/lib/gitleaks-defaults.toml`, `[extend] useDefault = true`) y `--redact`, ejecutado desde
este worktree (cuyo `.gitleaksignore` es el de develop) sobre el rango `<base de develop>..<punta>` de cada rama:

| Rama (worktree) | Huella (Fingerprint de gitleaks) | Valor en el commit |
|---|---|---|
| `feature/r7-whatsapp-r3` (slug r7-whatsapp-r5) | `9efdd20c055cb2edebac9d4264114c3ef709cd22:tests/Feature/WhatsApp/BajaAtrasadaTest.php:generic-api-key:27` | `config()->set('whatsapp.app_secret', 'secreto-de-prueba-r7r2');` |
| `fix/import-stepup-mfa` y `fix/import-emisores-datos` | `d34ec432d207a3bc75d44086b28309af76048e98:tests/Generador/Importador/Emisores/CredencialesModeloTest.php:generic-api-key:154` | `'api_key' => 'clave-sintetica-123'` |
| `fix/import-stepup-mfa` (slug i141-fix-stepup-mfa-r4) | `1a811ee244fef7dcd98182e86152557c02c5e179:tests/Generador/Importador/Emisores/CredencialesModeloTest.php:generic-api-key:154` | `'api_key' => 'clave-sintetica-123'` |

- `1a811ee2` es la otra versión del mismo commit del carril credenciales-r2 (mismo mensaje que `d34ec432`); `c1d272ed`
  contiene la misma línea pero gitleaks no la reporta como hallazgo nuevo (solo reporta el commit que introduce la línea).
- Puntas medidas: `6255055b` = `feature/r7-whatsapp-r3`, `b95a9ab2` = `fix/import-stepup-mfa`, `53aaae04` =
  `fix/import-emisores-datos` (`git rev-parse <rama>` el 10-dic). Ninguna está fusionada en develop: los tres rangos
  `4939fe2a..<punta>` tienen commits (41, 27 y 19).
- `fix/import-emisores-datos` ya está en `origin` y su commit `53aaae04` agregó la huella `d34ec432` a su propio
  `.gitleaksignore`; no tiene otros hallazgos.
- Los tres valores son sintéticos (texto legible con «prueba»/«sintetica», sin entropía de clave real). Revisado por el arquitecto.
- `gitleaks` lee `.gitleaksignore` desde la raíz del árbol de trabajo escaneado (el gate pasa `--config` pero no
  `--gitleaks-ignore-path`; `strix-guard` `cmd_secreto`, `~/Dev/scripts/strix-guard/strix-guard:1148-1270`). Por eso,
  cuando cada rama fusione `develop`, su push deja de bloquearse. Las huellas atan commit+archivo+regla+línea: no
  silencian ningún valor nuevo.
- Config: desde un worktree el gate busca `allowlist/<basename del toplevel>.toml` (`strix-guard:1198,1215-1226`); el
  basename de los worktrees (`hefesto-r7-whatsapp-r3`, `hefesto-141-stepup`, `hefesto-141-emisores`) no tiene
  allowlist, así que usa `lib/gitleaks-defaults.toml`. Desde el checkout principal usaría
  `allowlist/hefesto-scaffold.toml`, que extiende los defaults y no cubre `9efdd20c`, `d34ec432` ni `1a811ee2`. Se elige
  `.gitleaksignore` (versionado, revisable en PR y fijado por test) y no la allowlist del operador (fuera de alcance).
- Los comentarios nuevos no repiten los valores literales (para no crear hallazgos nuevos en el commit de esta rama).
- `.gitleaksignore:1-13` (develop) tiene 3 huellas del fixture de obsidian-sync y exige justificación escrita.
  `tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php:9-23` fija la lista exacta (3 huellas) y que los
  comentarios contengan `obsidian-sync` y `fixture`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son datos de configuración y un test que los fija.

## Reglas para el constructor

- Cada comando Bash empieza con `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` (la shell no
  conserva variables entre llamadas).

- Solo este worktree, solo las dos rutas de la Tarea 1. No tocar los otros worktrees ni las otras ramas.
- Prohibido: `--no-verify`, `*_OMITIR`, Docker, `reset --hard`, force-push, `cd`, editar `verificacion.txt`.
- `vendor/` no existe: antes de la verificación, en UN solo comando Bash (el token se pide por nombre de cuenta y nunca
  se imprime):
  `export COMPOSER_AUTH="$(python3 -c 'import json,subprocess;print(json.dumps({"github-oauth":{"github.com":subprocess.check_output(["gh","auth","token","--user","buguenocesar92"],text=True).strip()}}))')"; env -C /home/cesar/ai-worktrees/hefesto-scaffold-gitleaks-huellas ~/bin/carga-segura composer install --no-interaction --no-progress`
  Prohibido `gh auth switch`, `echo`/`env`/`set -x` con esa variable y leer `auth.json`. Si `composer install` falla:
  `bloqueo.md` con la salida (sin variables de entorno ni tokens) y PARAR; no leer `.env` ni credenciales para arreglarlo.
- No hacer `git fetch` durante la construcción; todos los rangos usan la base fija `BASE`.
- Commit con `git commit --only -- .gitleaksignore tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php`,
  mensaje en español con el porqué, sin atribución a IA.

## Tarea 1: las tres huellas sintéticas entran a `.gitleaksignore` con su justificación, fijadas por el test

Paso 0 (entorno sano, antes de tocar nada, FUERA de `verificar.sh`): con `vendor/` instalado y el test SIN modificar,
`env -C /home/cesar/ai-worktrees/hefesto-scaffold-gitleaks-huellas vendor/bin/pest tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php`
debe salir 0. Si no (entorno: `.env`, base, vendor), `bloqueo.md` con la salida y PARAR; no se registra ningún rojo.

Rojo primero: modificar `tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php` (mismo nombre de archivo) para
que quede EXACTAMENTE así:

```php
<?php

declare(strict_types=1);

/**
 * .gitleaksignore silencia SOLO huellas de valores inventados de tests, cada una con su justificación: el fixture del
 * test de redacción de obsidian-sync (1-dic) y los valores sintéticos de BajaAtrasadaTest (commit 9efdd20c) y de
 * CredencialesModeloTest (commits d34ec432 y 1a811ee2) (10-dic). Cualquier huella nueva tiene que entrar con su
 * justificación, no a escondidas: este test fija la lista exacta.
 */
it('el .gitleaksignore solo contiene las huellas justificadas de valores sintéticos de tests', function () {
    $ruta = base_path('.gitleaksignore');
    expect(is_file($ruta))->toBeTrue('falta .gitleaksignore');

    $lineas = array_map('trim', file($ruta, FILE_IGNORE_NEW_LINES));
    $comentarios = array_values(array_filter($lineas, fn (string $l) => str_starts_with($l, '#')));
    $huellas = array_values(array_filter($lineas, fn (string $l) => $l !== '' && ! str_starts_with($l, '#')));

    expect(implode("\n", $comentarios))
        ->toContain('obsidian-sync')->toContain('fixture')
        ->toContain('d34ec432')->toContain('1a811ee2')->toContain('9efdd20c');
    expect($huellas)->toBe([
        'b468743705fcd81885405c7f167068d78ccb37d2:.superpowers/minimax/obsidian-fix-clasif/ObsidianSyncTest.php.txt:generic-api-key:289',
        '73eee3eb1c9511afd94477157d1b4b1c23324ac3:.superpowers/minimax/obsidian-sync/ObsidianSyncTest.php.txt:generic-api-key:289',
        '6067e15ba25e3f846a6ec3334ecb22e76bcecd21:.superpowers/minimax/obsidian-sync/ObsidianSyncTest.php.txt:generic-api-key:282',
        'd34ec432d207a3bc75d44086b28309af76048e98:tests/Generador/Importador/Emisores/CredencialesModeloTest.php:generic-api-key:154',
        '1a811ee244fef7dcd98182e86152557c02c5e179:tests/Generador/Importador/Emisores/CredencialesModeloTest.php:generic-api-key:154',
        '9efdd20c055cb2edebac9d4264114c3ef709cd22:tests/Feature/WhatsApp/BajaAtrasadaTest.php:generic-api-key:27',
    ]);
});
```

Verificación roja (debe salir distinto de 0 porque `.gitleaksignore` aún tiene 3 huellas):
`env -C /home/cesar/ai-worktrees/hefesto-scaffold-gitleaks-huellas bash $S/verificar.sh gitleaks-huellas-sinteticas 1 --rojo 'vendor/bin/pest tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php'`

Rojo del escaneo (con el `.gitleaksignore` de develop aún intacto, debe salir distinto de 0: prueba que los rangos no
están vacíos y que el comando detecta las huellas):
`env -C /home/cesar/ai-worktrees/hefesto-scaffold-gitleaks-huellas bash $S/verificar.sh gitleaks-huellas-sinteticas 1 --rojo 'bash .superpowers/minimax/gitleaks-huellas-sinteticas/escanear.sh rojo'`
(`escanear.sh` lo escribió el arquitecto; no se modifica. En modo `rojo` sale 1 solo si los tres rangos dan exactamente
rc=2 y escanean >0 commits; cualquier otra cosa sale 0 y el `--rojo` queda inválido → `bloqueo.md` y PARAR.)

Verde: agregar al FINAL de `.gitleaksignore` (sin tocar las 13 líneas existentes) exactamente el texto de abajo: una
línea en blanco antes de cada uno de los tres bloques (comentario + huella); las líneas de comentario de un mismo
bloque van seguidas, exactamente como aquí. El archivo termina con UN `\n` tras la línea `9efdd20c…:27` (sin línea
en blanco final); comprobarlo con `tail -c 1 .gitleaksignore | od -c`:

```

# Valor sintético del test de credenciales del importador (commit d34ec432, CredencialesModeloTest.php:154): un texto
# inventado que el test cifra y descifra, no una credencial. El valor del árbol ya es de baja entropía; esta huella
# cubre solo ese commit del historial, que la rama no reescribe. Revisado el 10-dic de 2026.
d34ec432d207a3bc75d44086b28309af76048e98:tests/Generador/Importador/Emisores/CredencialesModeloTest.php:generic-api-key:154

# El mismo valor sintético en el commit 1a811ee2, la otra versión de d34ec432 que lleva la rama
# fix/import-stepup-mfa. Texto inventado del test, no una credencial. Revisado el 10-dic de 2026.
1a811ee244fef7dcd98182e86152557c02c5e179:tests/Generador/Importador/Emisores/CredencialesModeloTest.php:generic-api-key:154

# Valor sintético de BajaAtrasadaTest (commit 9efdd20c, línea 27): el app_secret de WhatsApp que el test fija con el
# driver fake. Texto inventado, no una credencial de Meta. Revisado el 10-dic de 2026.
9efdd20c055cb2edebac9d4264114c3ef709cd22:tests/Feature/WhatsApp/BajaAtrasadaTest.php:generic-api-key:27
```

(El primer bloque es idéntico, carácter a carácter, al que agregó `53aaae04` en `fix/import-emisores-datos`.
`.gitleaksignore` debería fusionarse limpio o con un conflicto trivial; `GitleaksIgnoraSoloElFixtureDeObsidianTest.php`
va a conflicto en `fix/import-emisores-datos` y se resuelve tomando la versión de `develop`, que es un superconjunto.)

Verificación verde, las tres con salida 0:
1. `env -C /home/cesar/ai-worktrees/hefesto-scaffold-gitleaks-huellas bash $S/verificar.sh gitleaks-huellas-sinteticas 1 'vendor/bin/pest tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php'`
2. `env -C /home/cesar/ai-worktrees/hefesto-scaffold-gitleaks-huellas bash $S/verificar.sh gitleaks-huellas-sinteticas 1 'bash .superpowers/minimax/gitleaks-huellas-sinteticas/escanear.sh verde'`
   (con el `.gitleaksignore` nuevo en el árbol, los tres rangos de las ramas y `BASE..HEAD` de esta rama
   salen rc=0 y cada uno escaneó >0 commits; corre DESPUÉS del commit, para que `BASE..HEAD` no esté vacío).
3. `env -C /home/cesar/ai-worktrees/hefesto-scaffold-gitleaks-huellas bash $S/verificar.sh gitleaks-huellas-sinteticas 1 'test "$(git show 4939fe2a89a2cf4f93a60abfaa88b66748796ef7:.gitleaksignore | sha256sum)" = "$(head -n 13 .gitleaksignore | sha256sum)"'`
   (las 13 líneas existentes quedan idénticas).
4. `env -C /home/cesar/ai-worktrees/hefesto-scaffold-gitleaks-huellas bash $S/verificar.sh gitleaks-huellas-sinteticas 1 'test "$(git show 53aaae0428e74f74813c6c795f367478340d5318:.gitleaksignore | sha256sum)" = "$(head -n 18 .gitleaksignore | sha256sum)"'`
   (el primer bloque nuevo es idéntico al de `fix/import-emisores-datos`: su `.gitleaksignore` es prefijo exacto del nuevo;
   medido por el arquitecto: hoy ese archivo tiene 18 líneas).
5. `env -C /home/cesar/ai-worktrees/hefesto-scaffold-gitleaks-huellas bash $S/verificar.sh gitleaks-huellas-sinteticas 1 'test "$(sha256sum < .gitleaksignore | cut -d" " -f1)" = 73f77f98da9d794438c2c2a8937b3086985df922227dfa548c96227d5ff02f1c'`
   (el archivo entero es exactamente el esperado: hash calculado por el arquitecto sobre el `.gitleaksignore` de la base
   más el bloque literal de arriba).
6. `env -C /home/cesar/ai-worktrees/hefesto-scaffold-gitleaks-huellas bash $S/verificar.sh gitleaks-huellas-sinteticas 1 'vendor/bin/pint --test tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php'`. Si falla: `vendor/bin/pint`
   sobre ese archivo, commit nuevo y anotar en `reporte.md` la diferencia con el texto literal.
7. `env -C /home/cesar/ai-worktrees/hefesto-scaffold-gitleaks-huellas bash $S/verificar.sh gitleaks-huellas-sinteticas 1 'red-team-fuzzer .'`
8. `env -C /home/cesar/ai-worktrees/hefesto-scaffold-gitleaks-huellas bash $S/verificar.sh gitleaks-huellas-sinteticas 1 'universal-pattern-detector --with-semgrep .'`
   (el detector excluye `tests/` y no lee archivos que no son código: «0 archivos analizados» es lo esperado. Si
   `red-team-fuzzer` sale 1, se corrige; no se omite).

Si un verde falla: corregir, commit nuevo con `git commit --only` sobre las mismas dos rutas y repetir la MISMA cadena de
comando copiada del plan (no retipeada), en serie, nunca en paralelo.

Orden: paso 0 → test reescrito → rojo Pest → rojo escaneo → `.gitleaksignore` → verde 1 → commit → verdes 2 a 8, en serie.

## Tarea final

`env -C /home/cesar/ai-worktrees/hefesto-scaffold-gitleaks-huellas bash $S/verificar.sh gitleaks-huellas-sinteticas final 'vendor/bin/pest tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php && bash .superpowers/minimax/gitleaks-huellas-sinteticas/escanear.sh verde && test "$(git diff --name-only 4939fe2a89a2cf4f93a60abfaa88b66748796ef7..HEAD | sort | tr "\n" " ")" = ".gitleaksignore tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php "'`

## Fuera de alcance

- Cambiar los valores en los tests de las tres ramas (lo hace cada rama; no se reescribe historia).
- Tocar `strix-guard`, sus allowlists, `.githooks/` o la config de gitleaks.
- Push, PR y notas en los `bloqueo.md` de las otras ramas: los hace el arquitecto.
- Fusionar `develop` en las tres ramas. Nota para quien fusione: en `fix/import-emisores-datos` el test
  `GitleaksIgnoraSoloElFixtureDeObsidianTest.php` va a conflicto; se resuelve tomando la versión de `develop`
  (superconjunto), y lo mismo `.gitleaksignore` si choca.

## Sellado forzado (César, 10-dic)

Tras 5 rondas de crítica Opus, la 5.ª solo dejó dos objeciones menores (variable `S` en la shell del constructor y el
`\n` final del archivo), ambas corregidas arriba. Se sella con `ARQ_CRITICA_PLAN=0` según el brief de César del 10-dic.

PLAN_LISTO
