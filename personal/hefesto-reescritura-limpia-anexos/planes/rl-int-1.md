# Plan rl-int-1: últimos ajustes antes de integrar el paquete

## Diagnóstico

- `tests/Privacidad/Consentimiento/ConsentimientosTest.php:133` usa `'otorgado_por' => 'vecino'` como ejemplo de otorgante
  inválido. La palabra no pertenece al vocabulario de Hefesto y el control de palabras del arquitecto la marca.
- `.github/workflows/ci.yml:23` y `:72` usan `actions/checkout@v4` sin `persist-credentials: false`. Así el token del
  checkout queda guardado en `.git/config` y lo puede leer cualquier paso posterior, incluido el código que trae un PR,
  y el CI corre en hardware propio (Xeon).

## Patrones de diseño (Refactoring Guru)

**No.** Son dos ajustes puntuales.

## Tarea 1: Otorgante inválido neutro y checkout sin credenciales persistidas

Archivos: `tests/Privacidad/Consentimiento/ConsentimientosTest.php`, `.github/workflows/ci.yml`.

1. En `ConsentimientosTest.php:133` cambia el valor `'vecino'` por `'desconocido'`. Nada más en ese archivo.
2. En `ci.yml`, a cada paso `- uses: actions/checkout@v4` agrégale
   ```yaml
        with:
          persist-credentials: false
   ```
   con la indentación correcta para ese paso (si el paso ya tiene `with:`, agrega solo la clave). No cambies nada más
   del workflow.

Verificación (rojo): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-int-1 1 --rojo "test \$(grep -c 'persist-credentials: false' .github/workflows/ci.yml) -eq 2"`

Verificación (verde): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-int-1 1 "test \$(grep -c 'persist-credentials: false' .github/workflows/ci.yml) -eq 2 && test \$(grep -c 'actions/checkout@v4' .github/workflows/ci.yml) -eq 2 && ! git grep -n -i -E '(^|[^[:alpha:]])(muni|vecino)|graneros|kraftdo' && python3 -c \"import yaml,sys; yaml.safe_load(open('.github/workflows/ci.yml'))\" && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest"`

(si `python3` no tiene `yaml`, reemplaza ese tramo por `php -r 'exit(0);'` y valida la indentación a ojo; dilo en el commit).

Criterios: dos checkouts con `persist-credentials: false`; ninguna aparición de las palabras vetadas en el repo; suite
en verde.

Commit: `git commit --only -- tests/Privacidad/Consentimiento/ConsentimientosTest.php .github/workflows/ci.yml`, en
español, sin atribución a IA.

## Verificación final

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-int-1 final 'vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest && red-team-fuzzer --todo . && universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

Todo lo demás.

PLAN_LISTO
