# Crítica post hoc con Codex (solo lectura), 3-dic — triage del arquitecto (dev-6a)

Cuatro planes sellados con `ARQ_CRITICA_PLAN=0`. Por orden de dev-8e, la crítica de otra casa la hizo Codex en solo
lectura. Los cuatro salieron `CRITICA: OBJECIONES`. Texto completo en
`<wt>/.superpowers/minimax/<slug>-postcritica/critica-codex.txt`.
Dos objeciones son falsas en todos los planes por ser post hoc:
- «el plan parte de un HEAD anterior»: el carril ya se construyó, así que eso es lo esperable;
- «falta evidencia remota»: está declarada como pendiente por el bloqueo de facturación de Actions.

## sg-catalogo-r3 (hefesto-scaffold, PR #203)
| # | Objeción | Veredicto | Acción |
|---|---|---|---|
| 1 | HEAD ≠ 4b4f6734 | Falsa (post hoc) | — |
| 2 | La verificación de T1 no obliga a usar `HasFactory` | Real, menor | r4: grep de los tres literales en `ServicioCatalogo.php` |
| 3 | `CatalogoApiContratoTest` dice probar MFA y sin-caché pero solo busca `headless.token` | **Real** | r4: aserciones de `mfa` y `sin-cache` |
| 4 | T3 sin verificación local de conducta | Real; C3 (verde remoto) lo cubre | r4: el final remoto exige el job que corre `SincronizarServiciosTest` |
| 5 | `rojo-pr.sh` junta logs de todos los runs fallidos del SHA | **Real** | r4: un único `run_id` fijo por rojo (C1 = 46837699789); revalidar C1 |
| 6 | C4/C5 con marcadores `<PR_ROJO>`/`<SHA>` sin captura | **Real** | r4: capturar en variables y exigir que no estén vacías |
| 7 | C0/C2/C6 sin salida esperada | Real, menor | r4 |
| 8 | Falta la evidencia remota | Falsa (pendiente declarado) | — |

## e2e-cobranza-gha + e2e-borrador-cobranza (hefesto-bundle, PR #13/#14)
| Objeción | Veredicto | Acción |
|---|---|---|
| Plan desfasado / base vieja | Falsa (post hoc) | — |
| Aserción `pull_request` sin `types` | Ya resuelta por e2e-borrador (bats:32) | — |
| El test del secreto solo busca el texto `test -n` | **Real** | r2: ejecutar el bloque con la variable vacía y exigir salida ≠ 0 |
| `pipefail` no verificado | Falsa en GHA (`shell: bash` explícito = `-eo pipefail`) | r2: igual `set -o pipefail` explícito y test (barato) |
| Falta `actionlint` | Real, menor | r2 |
| **Secreto en un workflow `pull_request` editable por el PR**; acciones `@v7` mutables | **Real, seguridad** | Escalado a dev-8e: environment protegido con aprobación y fijar las acciones por SHA |
| Carrera al obtener `RUN_ID`; falta verificar el PR cerrado sin merge | **Real** | r2: sondeo hasta tener ID, `--exit-status`, `state==CLOSED && mergedAt==null` |
| Alcance del diff y árbol limpio sin comando | Real, menor | r2: lista exacta y `test -z "$(git status --short)"` |
| `^b:` = exactamente cobranza (3 tests de 82_cobranza_b.bats) | Real, menor | r2 |

## ci-locale-total (hefesto-bundle)
| Objeción | Veredicto | Acción |
|---|---|---|
| HEAD ≠ 08045b9 | Falsa (post hoc) | — |
| El test de locale solo inspecciona el YAML | Real, menor | r2: renombrarlo como test de configuración (reproducir el fallo UTF-8 es opcional) |
| `make lint` pasa sin yamllint | **Real** | r2: exigir `command -v yamllint` y correrlo directo |
| No replica el CI completo localmente | Parcial: el CI remoto lo cubre; la carga del Xeon está prohibida | Final remoto con verde-pr3 y los jobs exactos |
| El literal viejo de verde-pr pasa si falla el segundo `gh` | **Real** (ya conocido) | r2: verde-pr3, que falla cerrado |
| **El detector final reportó «0 archivos analizados»: evidencia vacía** | **Real** | r2: `--base 08045b9` y falla si analiza 0 archivos |
| Tarball de gitleaks con `sudo tar`, sin checksum; acciones `@v7` | **Real, seguridad (anterior al carril)** | Escalado a dev-8e: carril aparte con SHA-256 versionado y acciones fijadas por SHA |

## Patrón transversal
`universal-pattern-detector` con 0 archivos analizados devuelve 0. Hay que revisar si los escáneres de los demás
carriles (`escaneres.sh`) analizaron algo antes de darlos por verdes.

## Decisión del coordinador (dev-8e, 3-dic)
Ambos puntos de seguridad van como carriles sensibles aparte, construidos por sonnet:
- `e2e-n8n-secreto-protegido`: environment protegido con aprobación, acciones fijadas por SHA, fixture con sha256 si es viable.
- `ci-gitleaks-checksum`: SHA-256 versionado del tarball, verificado antes de `sudo tar`.
El detector «0 archivos analizados» quedó a cargo de dev-74. César rota el token gh y las claves MariaDB; el contenedor
falso de sg-catalogo existe y no se toca.
