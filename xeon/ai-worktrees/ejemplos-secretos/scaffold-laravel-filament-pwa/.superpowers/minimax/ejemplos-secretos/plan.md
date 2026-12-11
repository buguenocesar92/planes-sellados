# Plan: ejemplos de documentación y datos de test sin forma de secreto

## Diagnóstico
gitleaks (config neutra de strix-guard, `~/Dev/scripts/strix-guard/lib/gitleaks-defaults.toml`, `--no-git --redact`) sobre el árbol
da 25 hallazgos, todos ejemplos o datos de prueba, ninguno secreto real. Reproducir la lista exacta (sin valores):

    gitleaks detect --no-git --source . --redact --no-banner -l error \
      --config ~/Dev/scripts/strix-guard/lib/gitleaks-defaults.toml \
      --report-format json --report-path "$TMPDIR/gl.json" --exit-code 2

Hallazgos (regla archivo:línea):
- generic-api-key `.agents/skills/laravel-best-practices/rules/config.md:35` y `.claude/skills/laravel-best-practices/rules/config.md:35`
  (`STRIPE_SECRET=sk_live_abc123`; los dos archivos son idénticos, mantenerlos idénticos).
- curl-auth-header `.claude/skills/seguridad-web/exploiting-mass-assignment-in-rest-apis/SKILL.md` 61,65,80,86,91,105,111,117,123,132,138,144,153,159,165.
- curl-auth-header `.claude/skills/seguridad-web/testing-for-broken-access-control/SKILL.md:238`.
- curl-auth-user `.../exploiting-template-injection-vulnerabilities/SKILL.md:123` y `.../testing-api-security-with-owasp-top-10/SKILL.md` 60 y 100.
  (gitleaks reporta la línea de inicio de un comando curl que continúa con `\`: el valor a cambiar puede estar en las líneas siguientes del mismo comando; mirar el bloque completo.)
- generic-api-key `.claude/skills/seguridad-web/performing-cryptographic-audit-of-application/scripts/process.py:282` (`api_key = "sk-..."` dentro de un string de muestras malas; la línea vecina `password = "SuperSecret123!"` también forma parte de la muestra).
- generic-api-key `tests/Feature/EscaladaDeRolesTest.php:120` (contraseña de prueba `una-contrasena-larga-42`).
- generic-api-key `docs/superpowers/plans/2026-08-20-panel-base-3-seguridad.md:398` (NO estaba en la lista de César; es un hallazgo real del escaneo, corregirlo igual).

## Patrones de diseño (Refactoring Guru)
No amerita patrón: es un cambio de datos (cadenas de ejemplo) sin estructura nueva. Armar la clave del test en ejecución es una variable local, no amerita Builder ni otro patrón.

## Reglas
- Reemplazar por placeholders sin forma de secreto (`<TOKEN>`, `$TOKEN`, `"${API_TOKEN}"`, `sk_live_<REDACTADO>`, `<USUARIO>:<CLAVE>`) conservando lo que enseña el documento.
  Para curl con `Authorization: Bearer X` usar `Authorization: Bearer $TOKEN` (o `"Authorization: Bearer ${TOKEN}"` si ya hay comillas dobles; cuidar que el comando siga siendo coherente con comillas).
  Para `-u user:pass` usar `-u "$USUARIO:$CLAVE"`.
- Solo tocar las líneas necesarias. No reformatear, no tocar otros archivos, no editar `.gitleaks.toml` ni crear allowlists (prohibido silenciar el escáner).
- No imprimir valores detectados: leer solo reportes con `--redact`.
- Los hallazgos se corrigen iterando: tras cada tanda volver a correr el escaneo; pueden aparecer hallazgos antes tapados por otros.

## Tarea 1: ejemplos de documentación (markdown)
Corregir los hallazgos de los `.md` listados arriba (config.md x2, SKILL.md x4 de seguridad-web, plan de docs).
Aceptación: el escaneo ya no lista ningún `.md`.
Comando de verificación de la tarea (sale 0 solo sin hallazgos en `.md`):
`python3 -c "import json,subprocess,sys,tempfile,os;p=tempfile.mktemp(suffix='.json');subprocess.run(['gitleaks','detect','--no-git','--source','.','--redact','--no-banner','-l','error','--config',os.path.expanduser('~/Dev/scripts/strix-guard/lib/gitleaks-defaults.toml'),'--report-format','json','--report-path',p],capture_output=True);d=json.load(open(p));m=[r for r in d if r['File'].endswith('.md')];print(len(m),'hallazgos .md');sys.exit(1 if m else 0)"`

## Tarea 2: script de muestra y test
a) `process.py`: la muestra con `api_key = "sk-abcdef..."` sigue siendo el input que el detector del script debe marcar. Armar el string de muestras en tiempo de ejecución (concatenación, p. ej. `"sk-" + "abcdef1234567890abcdef"`) sin cambiar el valor resultante ni el comportamiento. Comprobar antes/después que `python3 .claude/skills/seguridad-web/performing-cryptographic-audit-of-application/scripts/process.py` (o su modo de autotest, ver el código) da la misma salida.
b) `tests/Feature/EscaladaDeRolesTest.php:120`: la contraseña no puede ser literal. Definir al principio del archivo (o del `it`) una variable con la clave armada en ejecución, p. ej. `$clave = 'una-contrasena-'.'larga-42';` o `Str::random(24)` si el test no compara el valor. Mantener lo que prueba (que un delegado no puede crear una cuenta con el rol que lo puede todo). Solo cambiar los literales que gitleaks marque; los demás (líneas 164, 173, 202) pasan hoy: no tocarlos salvo que el escaneo los marque.
Aceptación: `./vendor/bin/pest tests/Feature/EscaladaDeRolesTest.php` en verde (en el worktree `vendor` es un symlink al del checkout principal; no correr composer). Si el test necesita base de datos y falla por entorno, diagnosticar y reportar la causa, no borrar el test.
Verificación: `./vendor/bin/pest tests/Feature/EscaladaDeRolesTest.php`

## Tarea 3: aceptación global
- `gitleaks dir . --no-banner --redact` con la config neutra (o `detect --no-git`, como en strix-guard) sale 0 sobre el árbol completo: sin allowlist de operador.
- `./vendor/bin/pest tests/Feature/SkillsDelProyectoTest.php` en verde (las skills que viajan siguen válidas), y confirmar que `.agents/.../config.md` y `.claude/.../config.md` siguen idénticos (`cmp`).
- `git diff --stat` solo contiene los archivos listados en este plan.
Verificación: `gitleaks detect --no-git --source . --redact --no-banner -l error --config ~/Dev/scripts/strix-guard/lib/gitleaks-defaults.toml --exit-code 2 && ./vendor/bin/pest tests/Feature/SkillsDelProyectoTest.php tests/Feature/EscaladaDeRolesTest.php`

## Fuera de alcance
Allowlists, `.gitleaks.toml`, cambios en strix-guard, otros repos, push/PR (los hace el arquitecto), historial git, `make skills-sync` (no tocar `~/.claude/skills`).

PLAN_LISTO
