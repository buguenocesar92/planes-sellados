# Plan dte-d0-r4: el spike D0 sin literales que parezcan secretos (r2 + hook pre-commit)

- **Repo y rama:** `hefesto-scaffold`, rama local `spike/dte-d0-r2` en el worktree `~/ai-worktrees/hefesto-dte-d0-r2`, que parte de `origin/develop` `8eb0f18b`. Se publicará como `refs/heads/spike/dte-d0`, que es la única rama que admite el environment `dte-sandbox`.
- **Origen:** el slug `dte-d0` quedó aprobado por Opus en la ronda 3, con head `484a4b7e587b45c356b8655922c6439b899608d0`. Su plan (`~/ai-worktrees/hefesto-dte-d0/.superpowers/minimax/dte-d0/plan.md`) sigue mandando en todo lo que este plan no cambia.
- **Por qué hay replan:**
  - El pre-push (strix-guard, gitleaks 8.30.1 con las reglas por defecto) rechazó el push de `484a4b7e`.
  - Marcó `tools/dte-spike/tests/redactor_test.php:13` y `:14` como `generic-api-key`, y `:33` como `private-key`.
  - Son valores ficticios del test, pero no se rodea el hook ni se usa `gitleaks:allow` (decisión del coordinador dev-8e, 4-dic).
- **Por qué la base es `8eb0f18b` y no `484a4b7e`:**
  - El hook escanea todos los commits que todavía no están en el remoto.
  - Los commits `a412886a` y siguientes ya contienen esos literales, y ninguno se publicó nunca.
  - Agregar un commit encima no los saca del rango: hay que reconstruir la historia sin ellos.
  - Por eso el contenido aprobado de `484a4b7e` se trae como archivos y se corrige el test antes del primer commit.
- **Excepción vigente:** «Copilot 402 cuota mensual + Gemini sin cuota; excepción autorizada por César 4-dic; confirmación pendiente con Gemini al volver». Construye Codex y revisa Opus.
- **Crítica del plan:** se sella con `ARQ_CRITICA_PLAN=0`. Es un replan acotado de un plan que ya pasó dos rondas de crítica de Codex. agy no tiene sesión y DeepSeek no aplica a la zona sensible.

- **Por qué r3:** `dte-d0-r2` paró con `bloqueo.md`. El commit falló en `.githooks/pre-commit`, paso 3: `tools/` está en los `paths` de `phpstan.neon` y el worktree no tiene `vendor/` ni contenedor `app`. Este plan repite r2 y agrega la regla del hook. El índice ya trae staged lo que dejó r2 (los archivos de `tools/dte-spike` y el workflow): compruébalo contra los pasos 1 a 5 y complétalo; no partas de cero.

- **Por qué r4:** `dte-d0-r3` construyó el commit único `c1aba1a3`. Usó `PHPSTAN_HOOK_OMITIR=1` solo en ese commit (`construccion.log:1094`, autorizado). Después paró con `bloqueo.md` por un error del plan: `gitleaks dir` acepta un solo objetivo y, con dos, escanea el árbol completo. r4 corrige ese comando (un `gitleaks dir` por ruta) y nada más.
- **El código ya está:** HEAD es `c1aba1a3`. El constructor **no cambia código ni hace commits nuevos**. Solo corre, con `dte-d0-r4`, el rojo, los tres verdes y las cuatro finales del plan. Si algún verde falla por el código, escribe `bloqueo.md` y para. El commit de la Tarea 1 no se repite.

## Variables del hook (regla nueva, decisión de dev-8e, 4-dic)

- **Autorizado solo en el commit de la Tarea 1:** `PHPSTAN_HOOK_OMITIR=1`, delante de ese `git commit` y de ningún otro comando.
  - Motivo: en el Xeon no hay carga (sin `composer install` ni Docker), y el hook documenta esa salida con «el CI sí lo hará».
  - PHPStan nivel 8 lo corre el CI de GitHub (`ci.yml`, job «Pint + Pest», `phpstan analyse` con `phpstan.neon`, que incluye `tools/` y no excluye `tools/dte-spike`). Corre sobre un PR en borrador hacia `develop`, «NO FUSIONAR — solo CI del spike», que abre el arquitecto.
- **Prohibido:**
  - `PHPSTAN_HOOK_OMITIR` en cualquier otro comando;
  - cualquier otra variable `*_OMITIR`, y `SKIP_*`, `HUMAN_OVERRIDE`, `STRIX_GUARD_*`;
  - `--no-verify` y `-c core.hooksPath=…`.
- **Pint:** el CI corre `pint --test`, así que el código tiene que seguir el estilo de Pint (preset laravel: llaves, espacios y comillas simples) aunque aquí no se pueda correr.
- **La revisión** hace grep de `.superpowers/minimax/dte-d0-r4/construccion.log`, que es la salida completa del constructor. Toda aparición de `_OMITIR`, `--no-verify`, `SKIP_` o `hooksPath` que no sea el único commit autorizado es motivo de CAMBIOS.

## Diagnóstico

- `tools/dte-spike/tests/redactor_test.php` en `484a4b7e` tiene tres literales que parecen secretos:
  - `:13`: `$secreto = 'clave-de-prueba-…'`.
  - `:14`: `$secreto2 = 'otra-clave-fase-b-…'`.
  - `:33`: un `RSASK` con `-----BEGIN RSA PRIVATE KEY-----\nZZZ\n-----END …`.
  - `:40` tiene un PEM suelto con cuerpo `QQQ`. No lo marcaron, pero es igual de irreal.
- **Exigencia de dev-8e:** el test tiene que seguir probando formas realistas. Una vez armados en tiempo de ejecución:
  - la key tiene que tener la forma de una API key real (OpenFactura usa 32 caracteres hexadecimales);
  - el PEM tiene que tener BEGIN y END, cuerpo base64 de varias líneas de 64 caracteres y saltos de línea;
  - el test tiene que afirmar que el redactor los borra completos.
- El redactor (`tools/dte-spike/Redactor.php:42-43`) ya borra `<RSASK>…</RSASK>` y `-----BEGIN [^\r\n-]*PRIVATE KEY-----.*?-----END [^\r\n-]*PRIVATE KEY-----` con `/s`, así que un PEM de varias líneas debería quedar cubierto. Si el test nuevo falla en rojo, se corrige `Redactor.php`, no el test.

## Fuera de alcance

- Cambiar `spike.php`, `folio_test.php`, `spike_test.php` o el workflow respecto de `484a4b7e`. Se traen tal cual.
- Tocar la rama `spike/dte-d0` local, el worktree `hefesto-dte-d0` o su estado.
- Push. Lo hace el arquitecto después del APROBADO.
- `gitleaks:allow`, `.gitleaksignore`, cambiar la configuración de gitleaks o de strix-guard, y `--no-verify`.
- Docker y cambios en `CARGA_MAX`.
- Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Patrones de diseño (Refactoring Guru)

**No.** Solo cambia cómo se arman los datos de un test; no hay diseño nuevo.

## Tarea 1: traer el spike aprobado y armar los fixtures en tiempo de ejecución

1. Trae los archivos aprobados sin commits intermedios:

   `git checkout 484a4b7e587b45c356b8655922c6439b899608d0 -- tools/dte-spike .github/workflows/dte-spike-d0.yml`

   Los commits de `spike/dte-d0` no se mezclan en esta rama.
2. En `tools/dte-spike/tests/redactor_test.php` reemplaza **solo** las líneas 13 y 14:

```php
// Fixtures armados al correr el test: en el repo no queda ningún literal con forma de secreto.
$secreto = bin2hex(random_bytes(16));
$secreto2 = bin2hex(random_bytes(16));
ok(preg_match('/^[0-9a-f]{32}$/', $secreto) === 1 && $secreto !== $secreto2, 'las keys de prueba tienen forma de API key real');
$pemDe = static function (string $tipo): string {
    $guiones = str_repeat('-', 5);
    return $guiones . 'BEGIN ' . $tipo . ' KEY' . $guiones . "\n"
        . chunk_split(base64_encode(random_bytes(600)), 64, "\n")
        . $guiones . 'END ' . $tipo . ' KEY' . $guiones;
};
$pemRsa = $pemDe('RSA PRIVATE');
$pemPkcs8 = $pemDe('PRIVATE');
$cuerpoRsa = explode("\n", $pemRsa)[1];
ok(substr_count($pemRsa, "\n") >= 10 && strlen($cuerpoRsa) === 64 && preg_match('/^[A-Za-z0-9+\/]{64}$/', $cuerpoRsa) === 1, 'el PEM de prueba tiene BEGIN/END y cuerpo base64 de varias líneas');
```

3. En la línea 33 (dentro de `$xml`) cambia el contenido de `<RSASK>…</RSASK>` por `{$pemRsa}`. Las comillas dobles ya permiten la interpolación. El resto del `$xml` queda igual.
4. Reemplaza la línea 39 por:

```php
ok(str_contains($x, '<RSASK>[LLAVE]</RSASK>') && ! str_contains($x, $cuerpoRsa) && ! str_contains($x, 'PRIVATE KEY') && ! str_contains($x, '-----'), 'redacta la llave privada entera');
```

5. Reemplaza las líneas 40 y 41 por:

```php
$pem = $r->texto("a\n{$pemPkcs8}\nb");
ok($pem === "a\n[LLAVE]\nb", 'redacta un PEM suelto completo, con BEGIN/END y saltos de línea');
foreach (explode("\n", $pemPkcs8) as $lineaPem) {
    if ($lineaPem !== '' && ! str_starts_with($lineaPem, '-----')) {
        ok(! str_contains($pem, $lineaPem), 'no queda ninguna línea del cuerpo del PEM');
        break;
    }
}
$pemCrlf = str_replace("\n", "\r\n", $pemRsa);
ok($r->texto("x\r\n{$pemCrlf}\r\ny") === "x\r\n[LLAVE]\r\ny", 'redacta un PEM con saltos CRLF');
```

6. Si algún otro literal del archivo pasa a parecer un secreto para gitleaks, cámbialo de la misma forma, armándolo en tiempo de ejecución. No relajes ninguna aserción.

**Verificación:**

- Rojo, antes de corregir el redactor si hiciera falta (los pasos 1 a 5 ya aplicados): `bash $S/verificar.sh dte-d0-r4 1 --rojo 'php tools/dte-spike/tests/redactor_test.php && ! gitleaks git --no-banner --redact --log-opts="HEAD --not --remotes=origin" . >/dev/null 2>&1'`.
  - Antes del primer commit, `HEAD` es `8eb0f18b` y el rango está vacío, así que el `! gitleaks` falla y el rojo queda registrado.
  - Si el test del redactor ya pasa, igual sale distinto de 0 por esa segunda parte.
- Verde, **después** del commit:
  - `bash $S/verificar.sh dte-d0-r4 1 'php tools/dte-spike/tests/redactor_test.php && php tools/dte-spike/tests/spike_test.php && php tools/dte-spike/tests/folio_test.php && php -l tools/dte-spike/spike.php'`
  - `bash $S/verificar.sh dte-d0-r4 1 'gitleaks git --no-banner --redact --log-opts="HEAD --not --remotes=origin" . && gitleaks dir --no-banner --redact tools/dte-spike && gitleaks dir --no-banner --redact .github/workflows/dte-spike-d0.yml'`. Sale 0 sin hallazgos: es el mismo escaneo del pre-push, más el árbol de trabajo.
  - `bash $S/verificar.sh dte-d0-r4 1 'git diff --quiet 484a4b7e587b45c356b8655922c6439b899608d0 HEAD -- tools/dte-spike/spike.php tools/dte-spike/tests/spike_test.php tools/dte-spike/tests/folio_test.php .github/workflows/dte-spike-d0.yml && test "$(git rev-list --count 8eb0f18b..HEAD)" = 1'`. Los archivos que no cambian quedan idénticos a los aprobados y hay un solo commit.

**Commit:** uno solo, en español: `git add -- tools/dte-spike .github/workflows/dte-spike-d0.yml` y después `PHPSTAN_HOOK_OMITIR=1 git -c core.fsmonitor=false commit --only -m "Spike DTE D0 contra el sandbox de OpenFactura, con fixtures de prueba armados al correr" -- tools/dte-spike .github/workflows/dte-spike-d0.yml`. Sin atribución a IA y sin `--no-verify`. Es el único comando con `PHPSTAN_HOOK_OMITIR=1`.

## Verificación final

- `bash $S/verificar.sh dte-d0-r4 final 'php tools/dte-spike/tests/redactor_test.php && php tools/dte-spike/tests/spike_test.php && php tools/dte-spike/tests/folio_test.php && tools/security/check-workflow-policy.sh'`
- `bash $S/verificar.sh dte-d0-r4 final 'gitleaks git --no-banner --redact --log-opts="HEAD --not --remotes=origin" .'`
- `bash $S/verificar.sh dte-d0-r4 final '{ git diff --name-only --no-renames 8eb0f18b..HEAD; git status --porcelain --untracked-files=all --no-renames | cut -c4-; } | sort -u | grep -v -E "^(tools/dte-spike/|\.github/workflows/dte-spike-d0\.yml$|\.superpowers/)" | wc -l | grep -qx 0'`
- `bash $S/verificar.sh dte-d0-r4 final 'red-team-fuzzer . --base 8eb0f18b; universal-pattern-detector --with-semgrep . --base 8eb0f18b'`

PLAN_LISTO
