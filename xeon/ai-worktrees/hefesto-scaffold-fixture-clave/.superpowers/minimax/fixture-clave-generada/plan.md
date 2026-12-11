# Plan: los tests del scaffold generan sus contraseñas de fixture en vez de llevarlas escritas

Repo `hefesto-scaffold` (Hefesto). Worktree `~/ai-worktrees/hefesto-scaffold-fixture-clave`, rama
`bugfix/claude-fixture-clave-generada`, desde `origin/develop` (9716b670).

## Diagnóstico

- `tests/Feature/EscaladaDeRolesTest.php:120` lleva el literal `'password' => 'una-contrasena-larga-42'`. Gitleaks
  (regla `generic-api-key`) lo marca como secreto. El archivo viaja a cada proyecto generado, y en
  `portafolio-backend` bloquea el primer push por el preflight de strix-guard. Es el único hallazgo de
  `gitleaks dir tests` en el scaffold.
- `:202` (`'otra-contrasena-larga-42'`) tiene la misma forma. Hoy no lo marca, pero una variación lo haría.
- La política (`app/Providers/AppServiceProvider.php:332-337`) exige al menos 12 caracteres con letras y números.
  `Str::password(20)` siempre incluye letras, números y símbolos, así que la cumple.
- No se tocan `:164` (`'Corta12345'`, que prueba el rechazo por corta) ni `:173` (`'caballo-correcto-42'`, que prueba
  la aceptación de una frase): su literal es el dato de la prueba.

## Patrones de diseño (Refactoring Guru)

No. No amerita ningún patrón: es reemplazar dos literales.

## Tarea 1 — Contraseñas generadas en EscaladaDeRolesTest

1. Agrega `use Illuminate\Support\Str;` en el bloque de `use` (orden alfabético; queda después de
   `use Illuminate\Support\Facades\Gate;`).
2. `:120`: `'password' => Str::password(20),`
3. `:202`: `'password' => Str::password(20),`

Nada más cambia en el archivo.

Verificación, con `verificar.sh fixture-clave-generada 1 '<comando>'`, una a la vez, cada una sola y en primer plano:
```
~/bin/carga-segura sc-fix-lint -- php -l tests/Feature/EscaladaDeRolesTest.php
~/bin/carga-segura sc-fix-pint -- /home/cesar/Dev/personal/hefesto-scaffold/vendor/bin/pint --test tests/Feature/EscaladaDeRolesTest.php
~/bin/carga-segura sc-fix-leaks -- gitleaks dir --redact --no-banner tests/Feature/EscaladaDeRolesTest.php
test "$(grep -c "contrasena-larga-42" tests/Feature/EscaladaDeRolesTest.php)" -eq 0
```
Las cuatro con salida 0. (El worktree no tiene `vendor/`: Pint se toma del checkout principal, con la configuración de
este worktree.) Las pruebas las corre el CI del PR en GitHub.

Commit (`git commit --only -- tests/Feature/EscaladaDeRolesTest.php`, en español, sin atribución a IA):
`test(seguridad): las contraseñas de fixture se generan en el test y no quedan como literal que el escáner de secretos marca`.
Si el hook `pre-commit` falla porque no encuentra `vendor/`, eso no es motivo para saltárselo: escribe `bloqueo.md`
con la salida y para.

## Verificación final

Con `verificar.sh fixture-clave-generada final '<comando>'`, una a la vez:
```
git status --porcelain -- tests; test -z "$(git status --porcelain -- tests)"
~/bin/carga-segura esc-rtf -- red-team-fuzzer --base 9716b670 .
~/bin/carga-segura esc-upd -- universal-pattern-detector --with-semgrep .
```
Las tres con salida 0. Después, el arquitecto empuja la rama, abre el PR contra `develop` y registra la entrada `final`
con `gh pr checks` (comando literal del coordinador).

## Prohibiciones del constructor (reglas del 1-dic y del 2-dic)

- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Cada `verificar.sh` va solo y en primer plano: nada de `run_in_background`, de dos a la vez ni de Monitor.
- Prohibido `--no-verify` y cualquier forma de saltarse los hooks.
- Ningún `docker`; no correr Pest, PHPStan ni builds; no leer `.env` ni credenciales ajenas.
- Todo por `~/bin/carga-segura`, sin `nice`, `ionice` ni `CARGA_*`. Nada de push, PR ni merge.

## Crítica del plan

No es zona sensible: es un fixture de test, sin datos reales. DeepSeek sin saldo: se sella con el aviso.

## Fuera de alcance

- `.claude/skills/**` y `.agents/skills/**`: el ejemplo de Boost es documentación de terceros que reinstala
  `boost:install`.
- Otros tests y repos. La allowlist de strix-guard.

PLAN_LISTO
