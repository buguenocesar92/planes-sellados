# hefesto-scaffold runner-ci

Rama `feature/claude-runner-ci`, base `ac6049a`, 2 commits (`ba61759`, `f2459a6`).
Plan sellado: `.superpowers/minimax/runner-ci/plan.md`. Veredicto del arquitecto: Codex APROBADO
(ronda 1, provisional porque `.github/workflows/**` es zona sensible), confirmado por Gemini
(ronda 2): APROBADO. Sin pendientes en la cola.

Sin push, PR ni merge: el plan los deja fuera de alcance. La rama queda local.

## Qué entró

- `tests/Feature/CiDelNucleoTest.php`: el candado del conmutador `RUNNER_CI`. Cada job hospedado
  debe usar la expresión del conmutador con respaldo en `ubuntu-24.04`, salvo las excepciones
  declaradas; toda excepción debe nombrar un job que exista; ningún workflow de la raíz puede
  quedar sin clasificar ni usar `ubuntu-latest`.
- 12 jobs convertidos al runner del Xeon (`xeon-ci`) en `ci.yml`, `generador.yml`,
  `supply-chain.yml`, `base-images.yml`, `gateway-imagen.yml`, `preview.yml`, `data-py.yml` y
  `gateway-go.yml`. En el diff sólo cambia `runs-on` más dos líneas de comentario por job.
- `.github/actionlint.yaml` declara las dos etiquetas propias: `isla-hefestoscaffold` y `xeon-ci`.

Se dejan en GitHub 8 jobs, con su razón anotada: los que firman o emiten attestations con el OIDC
de GitHub (`supply-chain/provenance`, `supply-chain/cosign`, `base-images/publicar`,
`gateway-imagen/publicar`) y los que necesitan `rustup` (`core-rs/rust`, `core-rs/auditoria`,
`core-wasm/wasm`, `integracion-nucleo/integracion`). `desplegar.yml` y `migrar.yml` no se tocan:
siguen en el runner de la isla.

## Verificación

| Comando | exit |
|---|---|
| Suite de regresión (los tres archivos de test) | 0 — `51 passed (335 assertions)` |
| `tools/security/check-workflow-policy.sh` | 0 |
| `actionlint -no-color` | 0 — sin hallazgos |
| Conteo y exclusiones (12 conversiones, 8 fijas, sin `ubuntu-latest`) | 0 |
| `red-team-fuzzer .` | 0 — 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | 0 — 0 ALTO, 0 MEDIO, 0 BAJO |

Evidencia: `.superpowers/minimax/runner-ci/verificacion.txt`; decisiones y hallazgos en `reporte.md`.

## Hallazgos

1. El plan original pedía 13 conversiones pero enumeraba 12: la lista manda, son 12.
2. `actionlint -color=never` no existe (`-color` es booleano; para apagar el color es `-no-color`).
   El plan corregido usa el flag válido.
3. `tests/Feature/CiDelNucleoTest.php` viaja al proyecto generado, donde el conjunto de workflows
   es otro: ese test ya estaba rojo allá y sigue siéndolo. Preexistente, fuera de alcance; requiere
   un plan aparte (cambiar la semántica del test o excluir el archivo de la copia).

## Riesgos que quedan vivos

- Si `hefesto-scaffold` fuera público, el despachador de ci-xeon lo ignora (`CI_REPOS`) y
  `RUNNER_CI=xeon` dejaría sus jobs en cola para siempre.
- Con 4 GB de RAM por VM, `ci/tests` (Pest + PHPStan + MariaDB + Postgres + Redis) puede quedarse
  corto; si falla por OOM, ese job pasa a la lista de excepciones en un plan aparte.
