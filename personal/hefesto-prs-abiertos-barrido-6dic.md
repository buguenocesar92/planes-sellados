# Barrido de PRs abiertos de Hefesto-spa con más de un día (6-dic-2026, ~16:30 UTC)

Fuente: `gh search prs --owner Hefesto-spa --state open` (≈100 PRs). Más de un día abierto = creado antes del 5-dic 15:40 UTC. Los PRs del 6-dic (apps, kits de integración, `calify-fit-api#65`) tienen menos de un día: no entran.

## Cerrados en este barrido
| Repo | PR | Resultado |
|---|---|---|
| hefesto-laravel-acceso | #18 → **#25** | rehecho sobre `develop` (job `test-pgsql`), merge `cc40eab6`, release #26 → `8bd19a14`; #18 cerrado como superado |
| hefesto-scaffold | **#141** | `develop` integrado y pin de `setup-uv` alineado; merge `672190e6`, release #246 → `ad09fbe5` |
| portafolio-backend | #14 → **#19** | Laravel 13.45 (CVE-2026-142610) regenerado sobre `develop`; merge `ea8cf546`, release #20 → `84519e22`; #14 cerrado como superado |
| hefesto-portal | #38 | cerrado como superado por el #60 (ya mergeado) |

## No tocados, con su causa
| Repo | PR | Causa |
|---|---|---|
| hefesto-arcop-open-gen-auditor | #6 (Dependabot) | repo **archivado** a propósito (decisión del 1-dic): es de solo lectura |
| hefesto-portal | #37 SignuDoc | en conflicto y CI en rojo desde el 27-nov: necesita su propio carril |
| infra-contabo | #87, #88 (→ `main`) | `Tests (bats)` en rojo. El #88 falla en el test 1121, «los secretos y los peers de Contabo son byte a byte los de antes», y el #87 en la misma familia de contratos de secretos (ver `hefesto-barrido-merges-5dic.md`). Es infraestructura de producción con secretos: no se fuerza |
| portafolio-backend | #16, #5, #9 | #16 «CI fuera del Xeon» en conflicto y rojo; #5 frankenphp con CI en rojo; #9 en conflicto. Sin tocar por tiempo |
| hefesto-scaffold | #159, #160, #166 | apilados sobre ramas cuyos PRs base son borradores: se integran con su pila |
| hefesto-scaffold | #209 | CI en rojo, sin investigar |
| todos | ≈50 borradores | PRs de carriles de plan (el orquestador los abre para la evidencia de rojo/verde); los informes de cierre los dejan sin tocar a propósito y varios esperan decisiones de César |

## Mi carril
- `hefesto-home-sentinel`: release #4 mergeada (`ffa4c039`), CI de `main` en verde. El despliegue no se puede verificar desde aquí (timer en el host de las cámaras). Test inestable en `agent` documentado.
- `hefesto-registro`: #6 (0020) **no mergeado**: depende de cambios en el portal y de una decisión de César. Fixture del bundle alineado (`8b69ea3`, sin cambios en `bin/` ni `migraciones/`).
- `hefesto-probanza`: #1 con base cambiada a `develop` y **abierto**: el repo no tiene CI.
- `hefesto-studio-docker`: sin PRs. El sitio vivo **no** sirve el `main` (sin CSP ni HSTS en las cabeceras); hay que publicar a mano o reconectar Pages.
