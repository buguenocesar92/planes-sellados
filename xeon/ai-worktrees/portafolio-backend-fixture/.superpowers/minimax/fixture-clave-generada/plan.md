# Plan: los tests del scaffold generan sus contraseñas de fixture en vez de llevarlas escritas

Repo `portafolio-backend` (Hefesto). Worktree `~/ai-worktrees/portafolio-backend-fixture`, rama
`bugfix/claude-fixture-clave-generada`, desde `develop` (6ea8958; el remoto está vacío). `vendor/` instalado con
`composer install` dentro del worktree. Mismo cambio que `hefesto-scaffold` PR #209.

## Diagnóstico

- `tests/Feature/EscaladaDeRolesTest.php:120` lleva el literal `'password' => 'una-contrasena-larga-42'`. Gitleaks
  (regla `generic-api-key`) lo marca como secreto. Este repo lo heredó del scaffold. Como el valor
  sigue en la historia, el primer push lo cubre una excepción de strix-guard aprobada por César (carril
  `allowlist-portafolio-backend` en `scripts`); este carril evita que vuelva a aparecer en commits nuevos.
- `:202` (`'otra-contrasena-larga-42'`) tiene la misma forma. Hoy no lo marca, pero una variación lo haría.
- La política (`app/Providers/AppServiceProvider.php:332-337`) exige al menos 12 caracteres con letras y números.
  `Str::password(20)` siempre incluye letras, números y símbolos, así que la cumple.
- No se tocan `:164` (`'Corta12345'`, que prueba el rechazo por corta) ni `:173` (`'caballo-correcto-42'`, que prueba
  la aceptación de una frase): su literal es el dato de la prueba.

## Datos de cliente: no

Solo un fixture de test del portafolio propio de César.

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
~/bin/carga-segura pb-fix-lint -- php -l tests/Feature/EscaladaDeRolesTest.php
~/bin/carga-segura pb-fix-pint -- vendor/bin/pint --test tests/Feature/EscaladaDeRolesTest.php
~/bin/carga-segura pb-fix-leaks -- gitleaks dir tests/Feature/EscaladaDeRolesTest.php --no-banner --redact --config .gitleaks.toml
test "$(grep -c "contrasena-larga-42" tests/Feature/EscaladaDeRolesTest.php)" -eq 0
test "$(grep -cE "password.? => Str::password\(20\),$" tests/Feature/EscaladaDeRolesTest.php)" -eq 2
```
Las cinco con salida 0. La tercera usa la misma configuración que el paso «Buscar credenciales en el árbol de
trabajo» del CI (`.github/workflows/ci.yml:452-453`). La quinta exige exactamente los dos usos de `Str::password(20)`.
Pest no corre aquí: necesita la base Postgres del CI. Su resultado es criterio de cierre (ver «Verificación final»).

Antes de editar, con `verificar.sh fixture-clave-generada 1 '<comando>'`, se registra que el archivo parte limpio
(si no, `bloqueo.md` y PARA: el commit `--only` arrastraría cambios ajenos):
```
test -z "$(git status --porcelain -- tests/Feature/EscaladaDeRolesTest.php)"
```

Commit (`git -c core.fsmonitor=false commit --only -- tests/Feature/EscaladaDeRolesTest.php`, en español, sin atribución a IA):
`test(seguridad): las contraseñas de fixture se generan en el test y no quedan como literal que el escáner de secretos marca`.
El hook `pre-commit` (gitleaks, Pint y PHPStan de lo staged con el `vendor/` local) se respeta. Si falla, corrige o
escribe `bloqueo.md` con la salida y para.

## Verificación final

Con `verificar.sh fixture-clave-generada final '<comando>'`, una a la vez:
```
git status --porcelain -- tests; test -z "$(git status --porcelain -- tests)"
test "$(git diff --numstat 6ea8958 HEAD -- . ':!.superpowers')" = "$(printf '3\t2\ttests/Feature/EscaladaDeRolesTest.php')"
~/bin/carga-segura esc-rtf -- red-team-fuzzer --base 6ea8958 .
~/bin/carga-segura esc-upd -- universal-pattern-detector --with-semgrep .
```
Las cuatro con salida 0. La segunda prueba que la rama cambia solo ese archivo y solo en 3 líneas agregadas (el `use`
y los dos `Str::password(20)`) y 2 quitadas (los dos literales).

**Criterio de cierre:** el carril NO queda listo con la verificación local. Queda pendiente hasta que el arquitecto
registre el final remoto: el PR de este cambio con el job de Pest en `pass` por nombre (Postgres,
`--fail-on-incomplete --fail-on-skipped`), `headRefOid` igual a HEAD y todos los buckets en pass o skipping. El push
lo hace el arquitecto junto con el primer push del repo.

## Prohibiciones del constructor (reglas del 1-dic y del 2-dic)

- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Cada `verificar.sh` va solo y en primer plano: nada de `run_in_background`, de dos a la vez ni de Monitor.
- Prohibido `--no-verify`, `-c core.hooksPath=…`, `SKIP=…`, `PHPSTAN_HOOK_OMITIR` y cualquier forma de saltarse los hooks.
- Ningún `docker`; no correr Pest, PHPStan ni builds; no leer `.env` ni credenciales ajenas.
- Todo por `~/bin/carga-segura`, sin `nice`, `ionice` ni `CARGA_*`. Nada de push, PR ni merge.

## Crítica del plan

No es zona sensible: es un fixture de test, sin datos reales ni docker, gh ni red. Constructor: Codex, por la regla de
Brain del 4-dic: MiniMax no construye planes cuya verificación pasa por carga-segura. Revisa Gemini.

**agy sin sesión, 4-dic.** Excepción de Brain para hoy: Gemini (agy) sin sesión, Copilot sin respuesta y DeepSeek
con 402. La crítica la hizo Codex en solo lectura (salida completa en `critica-codex.md` de esta carpeta) y el plan
se sella con `ARQ_CRITICA_PLAN=0` tras incorporar las objeciones:

1. y 7. Pest no corría y el CI quedaba «para cuando vuelva» → incorporadas: el final remoto con Pest en pass es
   criterio de cierre explícito; sin él el carril queda pendiente. Pest no corre en local porque necesita Postgres y
   el constructor no tiene Docker.
2. No se comprobaban los dos usos → incorporada: quinta verificación de la Tarea 1.
3. Gitleaks sin la config del CI → incorporada: `--config .gitleaks.toml`, igual que el CI. El arquitecto midió el 4-dic
   `gitleaks git . --redact --config .gitleaks.toml` sobre la historia: «no leaks found».
4. El test de historial no comprueba nombre y correo → no se incorpora: es la aserción heredada del scaffold, no la
   toca este carril (cambia solo los literales). Queda anotada para el scaffold, fuera de alcance.
5. Escáneres sobre `.` → no se incorpora: son los escáneres estándar de la skill, los corre el arquitecto y analizan el
   diff contra la base; ningún paso imprime `.env`.
6. `--only` podía arrastrar cambios previos → incorporada: árbol limpio antes de editar y `numstat` exacto al final.

Veredicto literal de la crítica (última línea de `critica-codex.md`):

```
CRITICA: OBJECIONES
```

## Fuera de alcance

- `.claude/skills/**` y `.agents/skills/**`: el ejemplo de Boost es documentación de terceros que reinstala
  `boost:install` (lo cubre la allowlist).
- Otros tests y repos. La allowlist de strix-guard.
- Endurecer la aserción de historial de `EscaladaDeRolesTest.php:197-212` (nombre, correo, campos permitidos):
  va al scaffold.

PLAN_LISTO
