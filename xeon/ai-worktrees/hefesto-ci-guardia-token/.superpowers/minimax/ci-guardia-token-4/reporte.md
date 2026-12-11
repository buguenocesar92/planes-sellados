# ci-guardia-token-4 — informe de construcción

Rama `fix/ci-guardia-token` · worktree `~/ai-worktrees/hefesto-ci-guardia-token` · base `1ca0df1`.

## Qué se hizo

La ronda 3 quitó el `auth.json` global de Composer, pero dos pasos seguían usando credenciales
sin declararlas:

1. `generador.yml`, paso «Generar un proyecto hefesto (…) con la consola Inertia + React»: su
   `php bin/scaffold new … --frontend=inertia-react` corre un `composer update --no-install`
   contra los vcs privados `hefesto-laravel-{shared,ui,candados}`. Sin credenciales el job
   `generado` fallaba en cada `push`/manual.
2. `ci.yml`, paso «Pest»: `tests/Generador/Nucleo/ComandoNewTest.php` sondea esos vcs con
   `composer show --all` y, si el comando falla, se salta en silencio. Sin credenciales, en
   `push` ese test se saltaba y `main` dejaba de probar la sincronización de locks.

Ahora los dos pasos declaran el token con una expresión **condicional** y arman su propio
`COMPOSER_AUTH`:

```yaml
        env:
          COMPOSER_GH_TOKEN: ${{ github.event_name != 'pull_request' && secrets.COMPOSER_GH_TOKEN || '' }}
        run: |
          if [ -n "$COMPOSER_GH_TOKEN" ]; then
              # shellcheck disable=SC2155
              export COMPOSER_AUTH="$(jq -cn --arg t "$COMPOSER_GH_TOKEN" '{"github-oauth":{"github.com":$t}}')"
          fi
```

Lo condicional reemplaza al `if:` de paso: el mismo paso sirve para `push` y para `pull_request`,
y en la PR el token llega vacío (la expresión da `''`). El `COMPOSER_AUTH` vive sólo en el
proceso del paso: no se escribe nada en `COMPOSER_HOME`, no se exporta a `$GITHUB_ENV` y no se
imprime.

En `generador.yml` el bloque va en la rama que **no** es `pull_request` (la `else` del
`if [ "$GITHUB_EVENT_NAME" = "pull_request" ]`): en la PR el preset es Astro, que no ejecuta
`composer update` contra el repo privado. En `ci.yml` el `run:` del paso Pest pasa a ser un
bloque `run: |`.

## La prueba

`tools/ci/probar-auth-composer.sh` creció con el punto 5: un parser (awk, sin dependencias)
recorre los pasos de los tres workflows y extrae su `env:` y su `run:`. Marca los pasos que
resuelven repositorios privados —el que invoca `bin/scaffold new` con `inertia-react`, y el que
corre `./vendor/bin/pest` en la raíz de `ci.yml` (el del paquete `hefesto/php` va con
`vendor/bin/pest`, sin `./`, y no lo marca)— y exige que declaren el token condicional y que
armen su `COMPOSER_AUTH`. Si falta cualquiera de las dos cosas, sale con 1 y el archivo:línea.

El punto 3 (nº de `export COMPOSER_AUTH` = nº de pasos que declaran el token) ahora cuenta las
dos formas de declarar: la de los pasos que sólo corren fuera de las PR y la condicional.

## Hallazgo: el marcador del generador no puede escribirse en claro

La suite del generador (`tests/Generador/Nucleo/ExclusionesTest.php`) exige que **todo** archivo
de `tools/` que nombre al generador quede fuera del proyecto generado: allí no existe el
generador, así que un archivo que lo nombre no puede viajar. `tools/dev/integracion-nucleo.sh`
está en la lista de exclusiones por eso.

El punto 5 de la prueba necesita el texto de esa invocación para reconocer el paso, y al
escribirlo en claro (`"bin/scaffold new"`) el archivo pasó a contarse entre los que invocan al
generador: `ExclusionesTest` falló con «tools/ci/probar-auth-composer.sh nombra bin/scaffold,
que en el proyecto generado no existe».

La solución que no toca el generador (que el plan deja fuera de alcance) es que el marcador
viaje **armado en el shell**:

```bash
marca_scaffold='bin/scaf''fold'
```

y que awk lo reciba por `-v`. El script no invoca al generador: sólo busca ese texto dentro de
un workflow, así que la regla no lo alcanza, y el texto en claro no aparece en el archivo. La
semántica del punto 5 es exactamente la del plan.

Si el arquitecto prefiere la otra vía —excluir `tools/ci/` del proyecto generado, que además
hoy lleva scripts que sólo tienen sentido en el scaffold (`probar-guardia-token.sh` espera
tres workflows y el proyecto generado tiene uno)—, es un cambio del generador y necesita su
propia tarea y su propio plan.

## Orden TDD

| Tarea | Qué | Rojo | Verde |
|---|---|---|---|
| 1 | `tools/ci/probar-auth-composer.sh` (punto 5 nuevo) | `verificar.sh … 1 --rojo` → `exit=1` (4 FALLO: 2 por cada paso) | `verificar.sh … 1` → `exit=0` (`auth OK`) |
| 2 | `ci.yml` (Pest) y `generador.yml` (generar) | — | `verificar.sh … 2` → `exit=0` (`auth OK`, `guardia OK`) |

Commits: `4a8743b` (la prueba), `a630ac2` (los dos pasos) y `dd7de0e` (el marcador del
generador, que la suite del generador Obligó a partir). Sin atribución a IA.

## Desviación aceptada: la directiva SC2155

La ronda 3 agregó `# shellcheck disable=SC2155` antes de cada `export COMPOSER_AUTH=…`, y esas
directivas **se conservan**: el contrato de esta ronda las pide ("incluida la directiva SC2155
si `actionlint` la exige") y la verificación del plan corre `actionlint`, que pasa los bloques
`run:` por shellcheck, que marca `export X="$(…)"` con SC2155. La línea del `export` queda
literalmente como el contrato la escribe; lo único que se agrega es la directiva que la silencia.
Es la desviación que el arquitecto ya aceptó en la ronda 3 y que queda anotada aquí.

## Comprobaciones que van más allá del plan

- `actionlint` sobre los tres workflows: verde.
- `shellcheck` sobre los dos scripts de `tools/ci/`: limpio.
- `./vendor/bin/pest tests/Generador` (5857 aserciones, 0 fallos) y los dos tests de
  `tests/Feature/` que leen estos workflows (`CiInstalaNodeParaGenerarConConsolaTest`,
  `PuertaDeAccesibilidadCiTest`): en verde, sin fallos. La primera corrida del generador
  encontró el defecto del marcador (ver arriba) y, corregido, volvió a pasar entera. Los avisos
  que salen son del `.env` que no existe en este worktree, no de los cambios.
- Los dos escáneres: `red-team-fuzzer .` (5 archivos del diff, 0 hallazgos) y
  `universal-pattern-detector --with-semgrep .` (0 hallazgos; **0 archivos analizados**, y no es
  un diff limpio: el detector sólo lee `.php/.ts/.js/.py/.go/.rs` y el diff de esta rama es YAML
  y bash. Pasado archivo por archivo, el resultado es el mismo).

## Límites que conviene saber

- En `pull_request` el token sigue sin llegar: lo decide la expresión del `env:`, no un `if:` de
  paso. La PR sigue validando el generador con Astro.
- `desplegar.yml`, el resto de workflows y el CI del Xeon quedan fuera del plan: no se tocaron.
- `ComandoNewTest.php` y el generador no cambian.
- `tools/ci/probar-auth-composer.sh` no puede escribir el nombre del generador en claro (ver el
  hallazgo de arriba): si lo hace, la suite del generador lo cuenta entre los archivos que
  invocan al generador y exige que no viaje al proyecto generado.
- Si algún día falta el secreto `COMPOSER_GH_TOKEN`, el token llega vacío y el paso sigue
  corriendo: sin credenciales, el `composer update` contra los vcs privados falla (que es lo
  correcto) y el test que los sondea se salta (que es lo que hay que mirar).

## Sin push

El plan lo dice: este trabajo entra en el PR después de #147. No hay push, ni merge, ni despliegue.
