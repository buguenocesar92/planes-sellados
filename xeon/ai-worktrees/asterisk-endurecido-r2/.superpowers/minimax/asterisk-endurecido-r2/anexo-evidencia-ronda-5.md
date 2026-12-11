# Anexo: corrección de la revisión 4 (asterisk-endurecido-r2, ronda 5)

La revisión 4 (codex)approved con dos observaciones. Las dos se corrigieron con TDD.

## 1. El `.gitignore` de la raíz (fuera del alcance del plan)

El plan permite tocar `infra/asterisk/` y `.github/workflows/asterisk-imagen.yml`, y nada más.
El commit que copió `infra/asterisk` había añadido además ocho líneas al `.gitignore` de la raíz
para excluir el `.env` con las claves del anexo y la configuración local con la IP del equipo.

Corrección: esas reglas se mudaron a `infra/asterisk/.gitignore` (un `.gitignore` vale para su
propio subárbol, así que protege exactamente lo mismo) y el `.gitignore` de la raíz volvió a su
estado de `origin/develop`. Comprobado con `git check-ignore`: `infra/asterisk/.env` y
`infra/asterisk/local/*` siguen ignorados, y `pjsip_local.conf.example` sigue versionado.

Test nuevo `p-gitignore` en `infra/asterisk/tests/publicacion.bats`: falla si el `.gitignore` de
la raíz vuelve a mentionar `infra/asterisk`, o si las reglas no viven dentro de
`infra/asterisk/.gitignore`.

## 2. Los tests del workflow permitían falsos verdes

Los tests de `ci-imagen.bats` vigilaban el workflow con grep: veían las cadenas prohibidas, pero
no veían la estructura. La revisión lo demonstrated con tres casos:

| Mutación del workflow | Antes | Ahora |
|---|---|---|
| `permissions:` con `issues: read` además de `contents: read` | verde | rojo (c10) |
| `push` con `branches: [ci/asterisk-endurecido-r2, main]` | verde | rojo (c11) |
| `ASTERISK_TAILNET` en el `env` del paso de humo | verde | rojo (c12) |

Corrección: `infra/asterisk/tests/ci-imagen-estructura.py` (solo biblioteca estándar; si hay
PyYAML, además exige que el archivo sea YAML válido) mira la forma del workflow y exige
exactamente los permisos, los disparadores y las variables que pide el plan. Los tests `c10`,
`c11` y `c12` lo llaman.

## Evidencia de TDD

- Rojo de `tarea=2`: con el workflow mutado (los tres casos a la vez), `bats
  infra/asterisk/tests/ci-imagen.bats` falla y fallan solo `c10`, `c11` y `c12`: los tests
  viejos pasaban en verde con el workflow roto.
- Rojo de `tarea=1`: sin `infra/asterisk/.gitignore`, `bats -f "p-gitignore"
  infra/asterisk/tests/publicacion.bats` falla.
- Verde: con el workflow restaurado y las reglas mudadas, ambos suites pasan; el bloque `final`
  completo vuelve a correr en verde (bats de los nueve archivos, los dos `git grep`, actionlint,
  shellcheck y los dos escáneres: 0 ALTO, 0 MEDIO, 4 BAJO).

## Commit

`git commit --only -- .gitignore infra/asterisk/.gitignore infra/asterisk/tests/ci-imagen.bats
infra/asterisk/tests/publicacion.bats infra/asterisk/tests/ci-imagen-estructura.py`

Sin push, sin PR y sin merge.
