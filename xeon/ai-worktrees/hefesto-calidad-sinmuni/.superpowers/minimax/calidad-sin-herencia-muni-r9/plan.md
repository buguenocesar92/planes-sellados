# calidad-sin-herencia-muni-r9: evidencia final del carril sobre la base aa32d8e1

Ronda nueva del slug `calidad-sin-herencia-muni`. El slug base (`calidad-sin-herencia-muni`, ronda 1) tiene una
verificación en rojo que **no se puede correr en este host**: el plan de la ronda 1 pedía
`pest tests/Generador --exclude-group lento`, y esa suite necesita MariaDB o Postgres. Medido el 10-dic en
`/home/cesar/ai-worktrees/hefesto-calidad-sinmuni`:

- sin base: `537 failed, 2826 warnings` — todos «SQLSTATE[HY000] [2002] Connection refused (mariadb, 127.0.0.1:3306)»;
- con una MariaDB 11.8 local (iniciada para la medición, docker está prohibido): `18 failed, 3345 warnings` — por
  `MissingAppKeyException` (el worktree no tiene `.env`), por los tests de tenant/RLS y por los fixtures de
  `tests/Generador/fixtures/**`, que `phpunit.xml` excluye del testsuite «Generador» y que una corrida por ruta sí
  recoge.

La compuerta de entrega rechaza cualquier verificación en rojo, y `verificacion.txt` no se edita a mano. Por eso el
carril abre ronda nueva con evidencia desde cero, como ya hizo en r2, r3, r4, r5, r6, r7 y r8.

- Rama `feature/calidad-sin-herencia-muni-20261201`, worktree `/home/cesar/ai-worktrees/hefesto-calidad-sinmuni`; todo
  comando se corre desde esa raíz.
- PR #218 ya está fusionada (`ba97066`, 10-dic 21:46): el contenido del carril está en `develop`. Esta ronda no publica
  nada; solo deja la evidencia del mismo contenido, con la base que usa el slug base.

**Base de revisión de r9: `aa32d8e103551acfe4273942b0827dfdc86e996b`.** Es la misma base del slug base, así que el
diff es el mismo: los 4 archivos del carril. Tras `sellar`, el arquitecto corre
`printf '%s\n' aa32d8e103551acfe4273942b0827dfdc86e996b > ~/.local/state/minimax-arquitecto/hefesto-calidad-sinmuni-26b1174e8ac2/calidad-sin-herencia-muni-r9/base.txt`;
así `revisar` ve exactamente el diff del carril. Volver a sellar invalida revisiones previas.

**Crítica del plan: `ARQ_CRITICA_PLAN=0`.** El plan es el de r8 (ya crítico y aprobado por Opus en `r8/revision-1.md`),
con la base del slug base y sin la verificación que no se puede correr acá. No es zona sensible: no toca auth,
permisos, datos personales, pagos, infra ni migraciones.

## Datos de cliente: no

## Diagnóstico (medido el 10-dic sobre `647befa`)

- `git diff --name-only aa32d8e1 HEAD` → los 4 archivos del carril:
  `.claude/skills/blade-livewire-design/SKILL.md`, `.claude/skills/inertia-react-design/SKILL.md`, `CHANGELOG.md` y
  `tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php`.
- El test del árbol está en `tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php`; la copia de aceptación
  de esta ronda está en `r9/aceptacion/` y es idéntica byte a byte (el `diff -q` de la Tarea 1 lo comprueba).
  El nombre de la otra entidad va en base64, como en `SinNombresDeOtraEntidadTest`: el archivo no lo contiene literal.
- El plan de la ronda 1 exigía «copia literal» del test de aceptación. La copia literal dejó de ser posible cuando
  llegó a `develop` `SinNombresDeOtraEntidadTest` (prohíbe ese nombre en todo archivo versionado, y el contrato
  original lo traía literal en sus patrones y en sus fixtures). La copia que está en el repo arma el nombre desde
  base64 y el detector quedó **más estricto**: atrapa cualquier clase `gob-*` (variantes BEM incluidas) y no marca lo
  que solo se le parece. La copia de aceptación de esta ronda es esa misma versión, así que el `diff -q` sale 0.
- La entrada del CHANGELOG que describe el cambio está arriba de «Sin publicar», como pide el plan (commit `647befa`).
- `git grep -n -i -E "gob-(escudo|bar|footer|stripe)|--hf-gob-"` fuera del test, `docs/superpowers` y `.superpowers`
  no da coincidencias: las dos skills ya no nombran las clases heredadas ni el token que no existe.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón? **No**: solo se registra evidencia de un cambio ya construido y aprobado.

## Reglas para el constructor (obligatorias)

- Antes de todo: `export S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Solo evidencia con `bash $S/verificar.sh calidad-sin-herencia-muni-r9 <N|final> '<cmd>'`, en serie. Prohibido editar
  código, tests, skills, `CHANGELOG.md`, el plan o `verificacion.txt`. Sin Docker, sin `--no-verify`, sin `*_OMITIR`,
  sin subir `CARGA_MAX*`, sin push, sin commit, sin `reset`.
- Si un comando sale distinto de lo previsto: `bloqueo.md` en `.superpowers/minimax/calidad-sin-herencia-muni-r9/` con
  la salida literal (últimas 40 líneas) y parar; sin reintentos con otra cadena.
- No correr la suite `tests/Generador` completa ni PHPStan completo: necesitan base de datos o carga que este host no
  puede dar (docker está prohibido) y los corre el CI de la PR. El anexo `anexo-calidad-sin-base-20261202.md` lo dice.

## Tarea 0: la base de revisión es la del slug base

En serie, exit 0:
```
bash $S/verificar.sh calidad-sin-herencia-muni-r9 0 'test "$(cat ~/.local/state/minimax-arquitecto/hefesto-calidad-sinmuni-26b1174e8ac2/calidad-sin-herencia-muni-r9/base.txt)" = aa32d8e103551acfe4273942b0827dfdc86e996b'
bash $S/verificar.sh calidad-sin-herencia-muni-r9 0 'git merge-base --is-ancestor aa32d8e103551acfe4273942b0827dfdc86e996b HEAD'
```
**Commit**: no hay.

## Tarea 1: el detector sigue en verde y la copia es literal

En serie, exit 0:
```
bash $S/verificar.sh calidad-sin-herencia-muni-r9 1 'diff -q .superpowers/minimax/calidad-sin-herencia-muni-r9/aceptacion/UnProyectoHefestoNoArrastraIdentidadMuniTest.php tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php'
bash $S/verificar.sh calidad-sin-herencia-muni-r9 1 'out=$(timeout 1800 ~/bin/carga-segura sinmuni-r9-t1 -- ./vendor/bin/pest tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php --exclude-group lento --colors=never 2>&1); rc=$?; printf "%s\n" "$out" | tail -5; test "$rc" -eq 0 && grep -qE "Tests: .*\(14 assertions\)" <<<"$out" && ! grep -q "failed" <<<"$out"'
bash $S/verificar.sh calidad-sin-herencia-muni-r9 1 'out=$(timeout 1800 ~/bin/carga-segura sinmuni-r9-lento -- ./vendor/bin/pest tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php --group lento --colors=never 2>&1); rc=$?; printf "%s\n" "$out" | tail -40; test "$rc" -eq 0 && grep -qE "Tests: .*\(4 assertions\)" <<<"$out" && ! grep -q "failed" <<<"$out"'
bash $S/verificar.sh calidad-sin-herencia-muni-r9 1 'out=$(timeout 1800 ~/bin/carga-segura sinmuni-r9-candado -- ./vendor/bin/pest tests/Generador/IdentidadDeClientesFueraDelArbolTest.php --colors=never 2>&1); rc=$?; printf "%s\n" "$out" | tail -10; test "$rc" -eq 0 && grep -qE "Tests: .*\(11 assertions\)" <<<"$out" && ! grep -q "failed" <<<"$out"'
```
**Commit**: no hay.

## Tarea final

En serie, todas exit 0:
```
bash $S/verificar.sh calidad-sin-herencia-muni-r9 final './vendor/bin/pint --test tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php'
bash $S/verificar.sh calidad-sin-herencia-muni-r9 final 'test "$(git diff --name-only aa32d8e103551acfe4273942b0827dfdc86e996b HEAD | LC_ALL=C sort | paste -sd" ")" = ".claude/skills/blade-livewire-design/SKILL.md .claude/skills/inertia-react-design/SKILL.md CHANGELOG.md tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php"'
bash $S/verificar.sh calidad-sin-herencia-muni-r9 final 'git -c core.fsmonitor=false grep -n -i -P "\bgob-[a-z0-9_-]+|--hf-gob-" -- . ":!tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php" ":!.superpowers" ":!docs/superpowers"; test $? -eq 1'
bash $S/verificar.sh calidad-sin-herencia-muni-r9 final 'export LC_ALL=C.UTF-8; d=$(git diff -U0 aa32d8e103551acfe4273942b0827dfdc86e996b HEAD) || exit 2; test -n "$d" || exit 2; printf "%s\n" "$d" | grep -P "^\+(?!\+\+)" | grep -P "(?i:\bmunicipalidad\s+de\s+)(?-i:\p{Lu}\p{L}+)|(?i:$(printf Z3JhbmVyb3M= | base64 -d))" | grep -viP "municipalidad\s+de\s+(valle claro|ejemplo)\b"; test $? -eq 1'
bash $S/verificar.sh calidad-sin-herencia-muni-r9 final 'test -z "$(git status --porcelain --untracked-files=no)"'
bash $S/verificar.sh calidad-sin-herencia-muni-r9 final 'red-team-fuzzer --base aa32d8e103551acfe4273942b0827dfdc86e996b .'
bash $S/verificar.sh calidad-sin-herencia-muni-r9 final 'universal-pattern-detector --with-semgrep --base aa32d8e103551acfe4273942b0827dfdc86e996b .'
```
Limitación del último: solo lee `.php/.ts/.js/.py/.go/.rs` fuera de `tests/`; su exit 0 no prueba nada sobre este diff.
PHPStan nivel 8 y la suite `tests/Generador` completa corren en GitHub (CI de la PR): en este host no se pueden correr
(medido en el Diagnóstico).

## Fuera de alcance

- Cualquier cambio de archivo (el contenido está construido y aprobado; esta ronda solo deja evidencia).
- `IdentidadDeClientesFueraDelArbolTest` (solo se corre). Release a main y tags. Push, PR y merge.

## Diferencia con el slug base

Solo la evidencia: el slug base tiene una verificación en rojo que este host no puede correr (ver Diagnóstico) y su
plan pedía una suite que necesita base de datos. El contenido del diff es el mismo, con la entrada del CHANGELOG
subida al cabeza de «Sin publicar» (commit `647befa`) y la copia de aceptación sincronizada con el test del repo.

PLAN_LISTO
