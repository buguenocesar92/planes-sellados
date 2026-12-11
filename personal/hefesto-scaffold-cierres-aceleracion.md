# hefesto-scaffold — cierres de aceleración (2026-11-26)

Rama integrada local: `feature/cierres-aceleracion` (worktree `~/ai-worktrees/hefesto-cierres-integracion`), desde
`origin/develop` 83a43b8. **Sin push, PR ni CI** (orden de César 26-nov 17:30).

## Carriles (Opus planifica y revisa; constructores Claude headless)
| Carril | Constructor | Revisión Opus | Verificado por el arquitecto |
|---|---|---|---|
| sm-contrato — `@statemachine` TypeSpec + emisor `hefesto.statemachine/v1` + JSON Schema + `remate_cierre.tsp` | sonnet | APROBADO r1 | 30/30 node --test |
| sm-rust — crate `hefesto-statemachine` + `validateTransition` Wasm (feature) | sonnet | APROBADO r1 | 15 tests, 21 casos de conformidad |
| sm-php — `Machine`, `TransitionValidator`, trait `HasDeclarativeStateMachine`, evento `StateTransitioned` | sonnet | APROBADO r2 (r1: evidencia en rojo perdida por reinicio) | 917 Pest, PHPStan 8, Pint |
| faker-php — `ChileProvider` (RUT, EAN-13 780, +569, CUT, CLP) | haiku | APROBADO r1 | 901 Pest |
| faker-py — `hefesto_data.synthetic` + `hefesto-data synth` a Parquet | haiku | APROBADO r1 | pytest + ruff |
| mcp-contexto — `tools/mcp-hefesto-context` (schema_map, catalog, check_tsp, diagnostics) en `.mcp.json` | sonnet | APROBADO r1 | 35/35 node --test |

Integrado: 940 Pest del paquete, PHPStan OK, Pint OK, 30 TypeSpec, cargo fmt/clippy/test OK, pytest+ruff OK, 35 MCP,
569 tests raíz de Generador/Herramientas sin fallos. Suite raíz con base de datos: **no corrida** (la red docker del
stack `hefesto-scaffold-app` ya no existe; 479 fallos por `Connection refused`, entorno, no código).

## Decisiones del arquitecto
- Fuera: CRUD FastAPI (regla Python solo visión/ML), Tauri, `demo-engine` (Graneros), Astro ActionBar y botones
  Filament (flujo v0), `schema:compile`, E2E generados. Sin promesa de «−70 % tokens».
- Contrato único con fixtures compartidos (21 casos + 11 máquinas inválidas) que Rust y PHP pasan igual.
- Comunas: SUBDERE `CUT_2018_v04.xls` (346 comunas), hash fijado por test.

## Reviews de cierre y correcciones (26-nov tarde)
Tres reviews Opus (correctitud, seguridad, simplificación). Hallazgos principales: carrera y columnas `$hidden` en el
trait Eloquent, divergencias Rust/PHP con `null`/`{}`/reglas extra, MCP sin cupo de concurrencia ni muerte del grupo de
procesos, entorno heredado en diagnostics. Enmienda 1 del spec + fixtures (25 inválidas, 24 casos, 6 contextos).
Cuatro carriles `fix/cierres-{faker,rust-ts,php,mcp}` aprobados por Opus y fusionados.

Verificación final de `feature/cierres-aceleracion` (952c8f3): Pest paquete 964, PHPStan 8 y Pint OK, TypeSpec 41,
cargo 220 (fmt/clippy OK), data-py pytest+ruff+format OK, MCP 51, **suite raíz con MariaDB propio
(`cierres-acel-mariadb`, red `cierres-acel-net`) 1401 passed / 43 skipped / 0 failed**, escáneres 0.

## 27-nov: CI, CVE y mejoras
- PR #144 abierto (rama publicada en 656b8ac, con el carril `fix/cierres-ci`: contratos-node.yml, features Rust,
  Pest/PHPStan del paquete en ci.yml). Su CI corrió parcial: «Pint + Pest» falla por `composer audit` (avisos
  Symfony del 25-nov, ajenos a la rama).
- PR #146 `fix/symfony-cve-20261125` → develop: symfony/* 8.1.12 + league/csv 9.30.0, solo composer.lock, aprobado.
  En cola de CI (slots cedidos a seguridad-graneros por orden de César).
- Mejoras (planificador Fable, constructor fable, revisor Opus), fusionadas SOLO en local en
  `feature/cierres-aceleracion` (sin push para no encolar CI): `feature/faker-app` (registro de ChileProvider desde
  NucleoServiceProvider, `fake()->rut()`), `feature/mcp-gemini` (`validateMachine` ya no lanza; herramienta
  `hefesto_statemachine_check`; hefesto-context en `.gemini/config.json`), `feature/sm-filament`
  (`Hefesto\StateMachine\Filament\StateMachineActions`, Filament en suggest). Verificación local: paquete 996,
  PHPStan/Pint OK, TypeSpec 47, MCP 66, cargo 220, data-py OK, escáneres 0.
- Orden al liberar slots: CI verde de #146 → merge a develop → actualizar #144 desde develop + push de las mejoras →
  CI verde → merge → release → main.

## Estado al 27-nov tarde (esperando CI)
- #144 empujado en `03c7199`: develop integrado (motor declarativo), mejoras y `ci-paquete` (suite de hefesto/php con
  su propio vendor). Todo aprobado por Opus y verde local. #146 cerrado por duplicado (develop ya trae symfony 8.1.12).
- Espera CI: orden seguridad-graneros → resto de Graneros → Hefesto (dev-49 avisa). No relanzar jobs ni publicar más.
- Al quedar verde estricto: merge #144 a develop sin `--delete-branch` → release → main (el scaffold no despliega).
- Decisión de César pendiente: si `tools/mcp-hefesto-context` viaja a proyectos generados; hallazgo de seguridad en
  `data-py/src/hefesto_crud/factory.py` (lecturas sin auth, IDOR, campos encrypt en detalle), de la sesión del motor
  declarativo, avisado a dev-49.

## Pendiente (actualizado)
- Push/PR/CI: esperan la orden de César.
- CI no corre los tests Node ni la feature `statemachine` de Rust; `.gemini/config.json` sin el MCP; decidir si el MCP
  viaja a proyectos generados (`Exclusiones.php`).
- Coordinar con la rama del motor declarativo (`md-*`) al llevar ambas a develop.
- Contenedores `cierres-acel-mariadb`/`cierres-acel-redis` y la red `cierres-acel-net` siguen arriba (tmpfs).

## Pendiente (versión anterior)
- Suite raíz completa con MariaDB (levantar stack o `tools/dev/test-aislado.sh`).
- `/code-review high`, `/simplify`, `/security-review` (MCP ejecuta procesos) antes de llevar a develop.
- CI no corre los tests nuevos de Node ni la feature `statemachine` de Rust; `.gemini/config.json` sin el MCP;
  decidir si `tools/mcp-hefesto-context` viaja a proyectos generados (`Exclusiones.php`).
- MCP implementa protocolo 2025-11-25 (`initialize`); responde -32601 a `server/discover`.
- CHANGELOG sin actualizar (para no chocar entre ramas).

## Cambio de modelo (27-nov 17:43)
Fable se agotó (vuelve el 4-dic). Desde ahora: Opus 5.5 arquitecto; construyen haiku/sonnet/MiniMax según la tarea;
revisa Antigravity (`ARQUITECTO_CADENA=gemini,claude`) y Opus si no responde. `carril3.sh` ya usa esa cadena por
defecto; constancia en `cierres-aceleracion/cambios-de-modelo.log`. No había carriles activos: el cambio no afectó
trabajo en curso. #144 sigue OPEN/CLEAN en 03c7199, esperando el aviso de dev-49.

- 27-nov: el hallazgo de `hefesto_crud/factory.py` lo corrige `fix/md-crud-lecturas` (2dafdcd, otra sesión, aprobado por Opus); entra a develop como primer PR del motor declarativo. Sin carril propio. La decisión del MCP la lleva dev-1e a César.
- 27-nov: dev-49 liberó el CI; #144 **fusionado a develop** (5d5e82b, sin borrar ramas). Luego César devolvió todos los
  slots a Graneros: el CI de develop de 5d5e82b queda en cola hasta que dev-49 reactive ci-xeon-despachador-personal.
  Pendiente: CI verde de develop → `release/2026-11-27` → main (no despliega).
- 27-nov (orden nueva de César): constructor **MiniMax si tiene cuota** (sondeado antes de cada ronda), si no
  haiku/sonnet; revisa Antigravity, Opus de respaldo. `carril3.sh` lo aplica y anota el constructor de cada ronda en
  `cambios-de-modelo.log`. Carriles anteriores: constructores sonnet/haiku (ver tabla) y fable (mejoras); ninguno activo ahora.
- Listo para publicar (sin push): worktree `~/ai-worktrees/hefesto-release-20261127`, rama local `release/2026-11-27`
  @ 5d5e82b; cuerpo del PR en `cierres-aceleracion/release-20261127-body.md`. **No abrir el release antes de que #147
  entre a develop**: develop trae #142 con el hallazgo de `hefesto_crud/factory.py` y main es la base de los generados.

## Barrido de seguridad de release/2026-11-27 (27-nov, 6 auditores en paralelo, solo lectura)
Reportes en `cierres-aceleracion/barrido-seguridad/1..6`. Sin críticos. Motor declarativo (de dev-01): ALTA publicWritable
abre PATCH/DELETE (lo cubre md-crud-publico), MEDIA batch-ingest parseado antes de auth (carril md-crud-lote), MEDIA
Filament sin Validator y BAJA claves extra (carril md-php-validador), BAJA HefestoDetail y workflows (avisados).
Lo mío → carril local `cierres-endurecimiento` (worktree `~/ai-worktrees/hefesto-cierres-endurecimiento`, desde develop
5d5e82b): guard releído bajo lockForUpdate (MEDIA, reproducido), evento con modelType/modelKey, autorización por registro
en StateMachineActions, MCP sin symlinks, profundidad 127 en Rust/JS/PHP. Constructor: MiniMax si tiene cuota, si no
sonnet (ver `cambios-de-modelo.log`); revisa Antigravity → Opus.
Tras el release: fusionar main → develop (falta el ini del hotfix CVE-2026-126714 en develop).
- `cierres-endurecimiento` **APROBADO** (ronda 2, Antigravity gemini-4-argon-high). Constructor: **MiniMax** en las dos
  rondas (ronda 1 cortada por max turns). Mi verificación propia (verif-endurecimiento/): Pest paquete 1063, PHPStan y
  Pint OK, TypeSpec SM OK, cargo workspace --all-features OK, MCP 71/71, tests/Generador 590, escáneres 0. Mi plan traía
  `node --test test/` (falla en este Node); el constructor lo cambió a `test/*.test.mjs`, correcto.
  Commits 077a25c..36d7655 sobre develop 5d5e82b. Listo para publicar como PR → develop cuando haya CI de Hefesto.
- dev-01 cerró en local todos los hallazgos del motor declarativo: H-1/H-2 en fix/md-crud-lecturas (740c03f, 8e932fe,
  50d4df5), M-1/B-1 PHP en fix/md-php-validador (4051f15..caf11e1), bajos en fix/md-endurece-menor; extra
  fix/ci-guardia-token y feature/md-sync-pull. Sus PR salen de a uno detrás de #147 (espera caché de Composer).
  **Release a main** cuando estén en develop: #147 (con md-crud-publico y md-crud-lote), md-php-validador,
  md-endurece-menor y mi cierres-endurecimiento.
- 28-nov: CI de develop @5d5e82b (merge de #144) **VERDE estricto** (8 workflows success; 3 jobs de CI cancelados
  por capacidad con 0 pasos, relanzados). develop ya avanzó a 502f227 (#148). #147 sigue abierto. Mi PR
  cierres-endurecimiento sale detrás de los de dev-01; release a main después.
