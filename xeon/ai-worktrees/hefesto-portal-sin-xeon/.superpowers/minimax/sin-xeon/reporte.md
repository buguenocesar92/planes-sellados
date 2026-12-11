# Reporte — sin-xeon (constructor)

Repo `Hefesto-spa/hefesto-portal`, rama `ci/sin-xeon`, worktree `hefesto-portal-sin-xeon`.
Base de sellado `058e5d26e092261d092e9d06933c92c70fd4ae0a`. Constructor: MiniMax (esta sesión).

## Qué se hizo (plan completo, 2 tareas)

| Tarea | Commit | Estado |
|---|---|---|
| 1 — workflows a `ubuntu-24.04` + job «CI listo» | `a6e2333` | verde |
| 2 — política de runners: «runner fijo» | `b879141` | verde |
| ajuste de seguridad — «CI listo» no da por bueno un job que no corrió | `9778b7f` | verde |

- `tests/Feature/CiHospedadoSinXeonTest.php` (nuevo): ningún workflow de CI nombra `RUNNER_CI`,
  `xeon-ci` ni `self-hosted`; todo job de CI en `ubuntu-24.04`; los de despliegue siguen en
  `[self-hosted, isla-portal]`; «CI listo» corre con `if: always()`, espera a **todos** los demás
  jobs de `ci.yml` y solo pasa si cada uno terminó en `success` o `skipped`.
- `.github/workflows/ci.yml`: los 4 jobs de CI a `ubuntu-24.04` fijo (se fue el conmutador
  `RUNNER_CI` y sus comentarios) y se suma el job agregador `ci-listo`.
- `.github/workflows/consola.yml`: el job `consola` a `ubuntu-24.04` (no entra en «CI listo»: lo
  decide Brain).
- `tests/Feature/RunnerDeCiSegunCuotaTest.php` → `tests/Feature/RunnerDeCiFijoTest.php`: la
  política vieja («según cuota») se reemplaza, no se borra: ningún `runs-on` depende de una
  expresión, todo job hospedado va en `ubuntu-24.04` y los dos `self-hosted` son los de la isla.

Fuera de alcance respectedo: `desplegar.yml`, `migrar.yml`, `continue-on-error` del job `seguridad`,
el resto de jobs y pasos, docs, `.githooks/`, `consola.yml` más allá de su `runs-on`.

## Evidencia

Todo con `verificar.sh sin-xeon <tarea|final>` en `.superpowers/minimax/sin-xeon/verificacion.txt`:
rojo de la Tarea 1 (7 de 8 casos en rojo), verde de la Tarea 1, rojo de la Tarea 2 (8 casos en
rojo), verde de la Tarea 2, y los bloques de alcance tras cada commit. Final: precondición +
`actionlint` (0 hallazgos), la suite de workflows (42 warnings por el `.env` ausente del worktree,
**0 fallos**), `red-team-fuzzer .` (0 ALTO, 0 MEDIO), `universal-pattern-detector --with-semgrep .`
(0 hallazgos), `gitleaks` sobre el rango (sin filtraciones) y el estado del repo (**3 commits**, sin
cambios sin commitear, sin atribución a IA).

`comprobar-entrega.sh` sobre el plan y la evidencia: **0 motivos**.

## Desviaciones del plan (dos, y con motivo)

**1. Endurecimiento de «CI listo» (commit `9778b7f`).** La revisión de seguridad marcó como MEDIUM que el
paso del job `ci-listo` aceptara `skipped` como éxito: como el ruleset de la organización exige **un solo**
check, un «CI listo» verde es la puerta del merge, y un job que nunca arrancó (corrida cancelada) lo
dejaba verde sin que el escaneo de seguridad hubiera corrido. Se implementó el endurecimiento (solo
`success` pasa) y se actualizó el test: el caso `success y skipped` ahora espera salida 1.

Comprobé, en el historial real de corridas del repo, que **no rompe los re-runs parciales**: los jobs que
no se re-ejecutan conservan su conclusión anterior (`success`, no `skipped`; timestamps idénticos entre
intentos en el run `46686348677`), y el job con `continue-on-error` de Trivy sigue reportando `success`
(política Report-Only intacta). El detalle está en `bloqueo.md`, con las tres líneas del plan que hay que
ajustar.

**2. `carga-segura` no se usó** para la suite de workflows: las «Restricciones del constructor» del plan lo
prohíben y esa verificación está asignada al arquitecto (el plan dice que la verificación final «la corre
el ARQUITECTO principal, no el constructor»). El trabajo es liviano (2 s, 6 archivos de test, sin base de
datos), así que se corrió directo en el host. El resto de los comandos de la verificación final se corrieron
tal cual.

## Lo que falta (no es del constructor)

Push de `ci/sin-xeon`, PR a `develop` y la verificación remota (`ci-github.sh` + el check «CI listo»
en `success` en el HEAD empujado) son del arquitecto: el plan los reserva para esa casa y el
constructor tiene prohibidos la red, el push y el PR. La rama está lista y limpia.
