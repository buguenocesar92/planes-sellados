# Anexo 1 — el locale del CI y el locale de la suite bats

## Qué pedía la revisión 1

La revisión 1 (compuertas mecánicas) rechazó la entrega con cinco puntos: la verificación
interrumpida del lint, `make test` en rojo (exit 2) dos veces (con el locale del ambiente y con
`env LANG=C.UTF-8 LC_ALL=C.UTF-8`), y los dos escáneres sin correr.

Los cuatro primeros son el mismo problema: **`make test` no era reproducible fuera del CI**.

## Diagnóstico

El CI quedó verde (PR #10, run 46822499557) porque el paso de bats llevaba `LANG=C`/`LC_ALL=C` en el
propio `env:` del paso. Pero `make test` — el comando que documenta el README — no lleva ningún
locale, así que dependía del shell de quien lo llamaba.

**La causa no era el locale del CI: era `tests/lib/comun.bash`.** Ese archivo exportaba `LC_ALL=C`
al cargarse, y bats 1.13 codifica el nombre de cada test con `[[:alnum:]]`, que en un locale UTF-8
acepta las tildes y deja el nombre con bytes UTF-8. Entonces:

- el nombre se codificaba con el locale del ambiente (el del preprocess),
- la función se definía con el locale del archivo (C, el del sourced),
- y si los dos no coinciden, el nombre ya no es un identificador válido: bats deja el test fuera
  («unknown test name») y sale con error.

Medido en un shell con locale UTF-8: **378 de 685 tests** ejecutados, exit 1. El CI no lo veía
porque el paso de bats forzaba `LANG=C` y ahí los dos locales coinciden.

El otro extremo es shellcheck (Haskell): aborta con
`<stdout>: commitBuffer: invalid argument (cannot encode character '\8594')` cuando tiene que citar
una línea con `«→»` y el locale no es UTF-8. Los scripts del repo traen `→` en comentarios y en
mensajes (`scripts/ciclo/alta.sh`, `scripts/ciclo/eliminar.sh`).

## Cambio (dos commits)

1. **`79140bd` — `tests/lib/comun.bash`, `tests/estaticos/makefile.bats`.** El helper de tests ya
   no cambia el locale: el locale lo manda quien llama, y así el preprocess y el sourced ven el
   mismo. Es la causa, no el síntoma.
2. **`59e5952` — `.github/workflows/ci.yml`, `tests/estaticos/makefile.bats`.** El job `pruebas`
   queda con el `env:` de locale a nivel de job (`LANG: C.UTF-8`, `LC_ALL: C.UTF-8`), como pide el
   plan; el locale por paso que se había puesto de rodeo desaparece. El test del plan que valida
   `jobs.pruebas.env` queda restaurado.

El `Makefile` no se toca: con la causa arriba, `make test` corre los 687 tests con cualquier locale
(verificado con `LANG=es_ES.UTF-8` y con `LANG=C.UTF-8`).

## TDD

Un test nuevo en `tests/estaticos/makefile.bats` (usa un archivo real del repo, no un fixture
sintético): `la suite bats no deja fuera tests con nombre no ASCII` corre
`bats --tap tests/unit/planes.bats` con locale UTF-8 y exige que se ejecuten todos sus tests,
incluidos los de nombre acentuado.

Rojo antes del cambio (con el `export LC_ALL=C` todavía en `tests/lib/comun.bash`):

```
not ok 11 la suite bats no deja fuera tests con nombre no ASCII
# 1..23
# bats: unknown test name `$'test_los_planes_y_complementos_del_repo_son_v\303\241lidos''
# bats: unknown test name `$'test_solo_premium_requiere_servidor_dedicado_-28decisi\303\263n_11-2d1-29''
```

Verde después. El otro test que se restauró (el del plan, `CI: el job de pruebas corre con LANG y
LC_ALL en C.UTF-8`) también estuvo rojo hasta el commit 2.

## Resultado

- `make test`: **687 tests de bats planificados y ejecutados**, 0 `not ok`, y `node --test` con 27
  tests, 27 pass, 0 fail. Igual con el locale del ambiente (`es_ES.UTF-8`) y con `C.UTF-8` forzado.
- `make lint ESTRICTO=1`: salida 0.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`: salida 0.

## Nota sobre el alcance

Las Tareas 1 y 2 del plan sellado ya estaban implementadas antes de esta base (`9f7da11` para
SC2329 y `5eefe79`/`2dd3000`/`c914a8f` para el locale del CI); la base de esta ronda es `c914a8f`,
así que el diff que se revisa es el de estos dos commits.
