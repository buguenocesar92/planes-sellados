# Estado de dev-b6 en la PAUSA del 6-dic, para retomar el 10-dic

Todo detenido: no quedan procesos ni agentes míos corriendo. Ningún push pendiente.

## Hecho y fusionado
- **CI fuera del Xeon + «CI listo»:**
  - scaffold #231 y #236;
  - cotizador #27, portafolio #16, calify-fit-api #64, calify-fit #21;
  - portal #57, ui #29, sentinel #3, candados #23, mfa #15, bundle #16;
  - patron-oportuno #17 (2c47d165).
- panel-base y acceso ya tienen «CI listo» en su rama de integración.

## CI fuera del Xeon: planes sellados, SIN construir
Los tres constructores MiniMax salieron con rc=6 («ninguna cuenta con saldo»). La sonda manual dio la principal OK y cuenta2 con 402 «insufficient balance (1008)».

| Repo | Worktree | Rama | Base | PR a |
|---|---|---|---|---|
| infra-contabo | ~/ai-worktrees/infra-contabo-sin-xeon | bugfix/ci-sin-xeon | bec4ed05 | main |
| hefesto-laravel-arcop-panel | ~/ai-worktrees/hefesto-laravel-arcop-panel-sin-xeon | bugfix/ci-sin-xeon | 0a9187b2 | develop |
| ytm-curator-d (remoto `hefesto`) | ~/ai-worktrees/ytm-curator-d-sin-xeon | bugfix/ci-sin-xeon | d4196ee6 | develop |

- Slug `sin-xeon` en los tres.
- **Siguiente paso:** `bash <scratchpad>/carril.sh <repo> <base-PR> [remoto]` construye con MiniMax, publica y revisa con Opus.
  - Opus revisa porque la guarda de zonas marca `.github/workflows` como sensible. Decisión de dev-8e: una revisión de Opus por repo.
  - El script está en /tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/carril.sh y usa publicar.sh, en el mismo directorio. Si el scratchpad se borró, hay que rehacerlos: push, PR, remotos del plan y `revisar` con `ARQUITECTO_CADENA=claude`.
  - Los planes traen `ARQUITECTO_CADENA=minimax` escrito, pero no sirve porque la guarda lo bloquea.

## hefesto-arcop-open-gen-auditor: espera a Codex (10-dic), no bloquea producción
- develop está rojo porque composer.json pide `muni-graneros/laravel-muni-shared` ^1.16.
- El borrador #4 (`bugfix/claude-sin-muni`) lo cambia a hefesto/laravel-shared. Hay que corregir:
  - la URL del repositorio: apunta a `buguenocesar92/hefesto-laravel-shared` y debe ser `Hefesto-spa/hefesto-laravel-shared`;
  - `runs-on`: tiene el conmutador RUNNER_CI/xeon y debe quedar en `ubuntu-24.04`;
  - falta agregar «CI listo».
- Es sensible (panel ARCOP, Ley 21.719): construye Codex.
- #5 va apilado sobre #4. Dependabot #6 está encolado sin jobs; reintentarlo cuando develop esté verde.

## patron-oportuno #12: umbrales de Extract Method para Python (decisión de César: >40 líneas o CC >10)
- Worktree ~/ai-worktrees/patron-oportuno-umbrales-python, rama `feature/po-calibracion-lenguaje-r2`.
- Ya tiene integrado develop: commit f2b7761, merge limpio con #17.
- El plan no se escribió: el arquitecto se detuvo mientras leía reglas.py.
- **Siguiente paso:** el plan `po-umbrales-python` con:
  - tests de 40 y 41 líneas, CC 10 y 11;
  - PHP byte a byte igual y TS heredando de PHP;
  - sacar `.superpowers/` versionado del PR.
- Construye MiniMax y revisa MiniMax meticuloso, u Opus si la guarda lo bloquea.

## Oleada 3 J: abrir código
- Licencias aprobadas por César: Apache-2.0 para paquetes Laravel, MIT para utilidades chicas, AGPL con CLA solo puntual. El scaffold no se abre. Informe: `hefesto-licencias-open-source-20261206.md`.
- gitleaks sobre todo el historial de hefesto-laravel-mfa (118 commits): sin fugas.
  - El historial no se publica: tiene planes con Graneros, 2 commits con atribución a IA y el correo personal.
- **Sala limpia de mfa** (aprobada por César):
  - Repo nuevo **privado** `Hefesto-spa/hefesto-laravel-mfa-oss`, vacío en GitHub. Checkout local `~/Dev/personal/hefesto-laravel-mfa-oss`: `git init`, rama main, sin commits.
  - La spec no se alcanzó a escribir: solo existe el directorio vacío `docs/superpowers/specs/`.
  - **Siguiente paso:** un agente opus escribe
    - `docs/superpowers/specs/2026-12-06-mfa-sala-limpia.md`, en inglés: comportamiento y estándares (RFC 6238/4226, WebAuthn L3, NIST 800-63B, ASVS v5), API nueva con nombres propios, criterios Given/When/Then;
    - `CLEANROOM.md`, la constancia;
    - `tools/cleanroom/check-contamination.sh`, más su test bats.
  - Decisiones de comportamiento del original que la spec debe recoger con palabras propias:
    1. consumo atómico de un solo uso;
    2. recovery codes con Argon2id y OTP de correo con hash;
    3. sin Telegram ni WhatsApp;
    4. el tope diario cuenta solo los intentos comparados, y acertar no lo reinicia;
    5. el step-up falla explícito si falta un factor;
    6. auditoría obligatoria;
    7. AAL y reautenticación: están en la rama `feature/mfa-aal-reautenticacion`.
  - Sin dependencia de hefesto/laravel-ui ni de laravel-shared.
  - Construye Codex sin red y sin acceso a los repos originales; revisa Opus. Lo publica Brain con historial nuevo.
- El README en inglés y los ADR del repo viejo se cancelaron (reemplazados por la sala limpia).
  - Queda el worktree `~/ai-worktrees/hefesto-laravel-mfa-open-source-docs`, sin commits; se puede borrar.

## Limpieza opcional
- `~/ai-worktrees/portafolio-backend-pins-presentes`: commit fe81fbe sin push, ya innecesario.
- Ramas viejas que reintroducen RUNNER_CI: candados `origin/bugfix/ci-al-xeon` y `bugfix/ci-sin-dependabot-xeon`, y en patron-oportuno `fix/ci-sin-dependabot-xeon`.

## PAUSA 2 (6-dic noche, hasta el jueves): estado al detener

Todo detenido por PID; no queda ningún proceso de dev-b6. Cada slug abierto tiene `.superpowers/minimax/<slug>/ESTADO.md`.

- **CI fuera del Xeon:**
  - infra-contabo #94: construido. Hay un bloque abierto, así que hay que re-sellar como `sin-xeon-r2`.
  - arcop-panel #14: construido. Bloque abierto, re-sellar como `sin-xeon-r2`.
  - ytm: construido, sin PR.
- **patron-oportuno #12:** `po-umbrales-propuesta` con los umbrales de la propuesta original. Bloque abierto, así que va como r2. El slug 40/10 quedó obsoleto.
- **Auditor #4:** `auditor-sin-muni-r2` se cortó en la Tarea 1; se retoma como r3. dependabot-registries no está sellado y espera el merge de #4.
- **Política:** 6 planes sellados sin construir: cotizador, recordatorios, registro, portal, calify-fit y calify-fit-api. Los dos de calify van sin crítica, por la pausa.
- **composer-canonical:** 3 planes sellados sin construir: arcop-panel, mfa y acceso.
- **Ruleset de org 28886390** «CI listo obligatorio (org)», aplicado por Brain sobre 32 repos. Las altas se verifican con `~/Dev/reports/personal/rulesets/altas-ci-listo.sh` y van agrupadas a dev-8e.
- **Sala limpia de mfa:** la spec está escrita en ~/Dev/personal/hefesto-laravel-mfa-oss (98 criterios, CLEANROOM.md), sin commit. Las herramientas de contaminación están en ~/Dev/reports/personal/mfa-oss-cleanroom-tools/, porque el hook impidió escribirlas en el repo. La construye Codex o sonnet sin acceso a los originales.
- **Barrido de Política:** ~/Dev/reports/personal/politica-workflows-barrido-20261206.md.
- **Scripts del carril:** en el scratchpad de la sesión (construye-claude.sh, carril.sh, cerrar.sh, cerrar-ff.sh, revisar-copilot2.sh y las colas). Si el scratchpad se borró, se rehacen siguiendo los ESTADO.md.

## Ajuste de pausa (6-dic noche): planes
- Sellados: los 9 de la sección anterior y además `auditor-sin-muni-r3` (sin objeciones). Los 9 están en ~/Dev/reports/planes-para-minimax.md.
- Escritos y corregidos, **sin sellar**, a la espera de Codex el 10-dic como crítico de otra casa:
  - infra y arcop `sin-xeon-r2`;
  - `po-umbrales-propuesta-r2`;
  - `dependabot-registries-r2`;
  - `mfa-oss-fase1` (worktree ~/ai-worktrees/mfa-oss-fase1).

  Cada uno tiene en su `ESTADO.md` el comando exacto para sellarlo.
- Herramientas durables en ~/Dev/reports/personal/herramientas/: construye-claude.sh, revisar-copilot2.sh y critica-otra-casa.sh (HERR=copilot2|agy1).
- Copilot cuenta 2 no tiene cuota hasta el 1-ene.
