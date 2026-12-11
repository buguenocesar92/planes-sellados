# dev-8c: estado al cortarse Opus (límite semanal, vuelve el 6-dic 13:00)

Los carriles subagentes murieron por 429. Su trabajo quedó en disco: se retoman con SendMessage al mismo id cuando
vuelva la cuota, no con un agente nuevo. Actions de la cuenta personal sigue sin billing desde el 2-dic 05:17.

| Carril (id) | Estado | Qué falta |
|---|---|---|
| candados (a55d7513dbf1cb810) | #18 metacandado en ronda 2; #20 h04-h08 corregido, con develop; #21 h01-h03 con develop; shared #15 abierto; modelos construyendo y rutas en espera | finales remotos con Actions, revisión opus/opus y confirmación |
| mfa 0.3.0 (ab7f7cbe3851b892b) | PR #14. recuperación y totp-passkeys-r2 APROBADO y CONFIRMADO Opus; canales-r4 pendiente del final; dueno-polimorfico construyendo (sonnet) | final remoto; confirmación de canales; dueno; valores-cesar con la corrección del CHANGELOG de casts |
| calidad (a09a01f54f67a7e52) | #189: s4 construido; 746031fa empujado (solo tests) | s4-tras-actions.sh: rojo de PostgreSQL, arreglo, final; revisión y confirmación |
| correcciones (a0a97dc242b32b81d) | #183 r9 corregido, #195, #202 y #201 con develop | finales con Actions; r9 ronda 4 |
| tokens (ab74bd4bf66db27b9) | scaffold #190 APROBADO r4; docs cotizador #24 y calify #56 APROBADO | rerun de los 4 runs de #190 y finales; doc del scaffold tras #190 |
| shared-cifrado (a746412830694d686) | construido; revisar y confirmación Opus: LISTO | PR abierto(?) y final remoto con Actions; avisar a dev-86 con el modelo |
| acceso-readme (a919d806438953acd) | PR README tenancy | final remoto con Actions |

## 3-dic tarde: PR de calidad en borrador (dev-8c directo, sin subagentes)
- **PR en hefesto-scaffold:** #215 rend, #216 terreno, #217 onboarding (zona sensible) y #218 sinmuni. a11y quedó en
  #219.
- **terreno y onboarding:** se rebasaron sobre develop con `rebase --onto origin/develop 4ae6c3ef`. Respaldo en la
  rama local `respaldo/<rama>-pre-rebase`. Sus slugs sellados quedan inválidos: cuando haya arquitecto, van como rN con
  base en develop.
- **Pendiente:** el CI (Actions sin billing) y luego revisar (Codex o Gemini; onboarding con confirmación cruzada).

## Auditoría a–e de carriles MiniMax en zona sensible (3-dic, decisión de César vía dev-8e)
Script: `scratchpad/auditoria-minimax.sh` (salida `auditoria-minimax.out`). Solo lectura.
- a) push: ningún construye-*.log menciona push ni merge de PR. Las ramas remotas son las -rb/r2 empujadas por arquitecto/carril. El reflog no distingue quién empujó.
- b) Docker: r9 solo nombres de tests. **cobro-flow-contrato: el constructor corrió `tests/n8n` con Docker** (verificacion.txt:35, limpieza `hf-n8n-cfc-*`) el 1-dic 20:00–22:09 porque el plan lo prescribe (plan.md:389 `docker exec`), pero el plan NO tiene `## Docker permitido`. Quién construyó: sin construye-*.log en el worktree, no consta.
- c) evidencia: ningún verificacion.txt con hermanos ni menciones de CARGA_MAX/SKIP_PREPUSH/--no-verify en logs. Fechas de nacimiento coherentes con el arranque de cada constructor (mfa-canales 2-dic 02:42 tras arrancar 02:39). Conocidos: calidad-seguridad 53cd159d/ac6a8c51 con --no-verify y reset 15:22 a a62d497a; shared-reporte-errores-host regeneró verificacion.txt (ya en r2/r3).
- d) ramas: reflogs solo con la rama del carril, sus -r2/-rb y HEAD suelto del sellado. «reset: moving to HEAD» (desapilar) en todos; los dos reset reales son calidad-seguridad 15:22 y r9 29-nov 20:39/20:42 (38d88c25, cc990e99).
- e) arnés: guard-bash.sh cambió el 1-dic 20:26 (excepción de coordinador de César, no del constructor). Los 3 sin versionar de la skill son del 22-oct y 4-nov, anteriores a los carriles; dev-8e los leyó: benignos. Ningún constructor tocó el arnés (cerrado).

## Decisiones César vía Brain/dev-8e (3-dic tarde)
- Tags autorizados: hefesto-laravel-shared 0.3.0 y hefesto-laravel-acceso 0.2.1, SOLO sobre main tras release develop→main verificado (head CI = merge, buckets pass/skipping, jobs obligatorios por nombre), evidencia a dev-8e antes de cada tag. Pendiente de CI (Actions sin billing).
- obsidian: rama remota feature/obsidian-sync borrada por Brain. v2 ya fusionada (#200); IP municipal 0 en develop. Pendiente decisión: nombres reales de repos municipales en el fixture de test de obsidian:sync (ya en develop) → rN con nombres ficticios.
- EncryptedSeguro: modo estricto opcional, default false.

## PAUSA HEFESTO (orden de César vía dev-8e, 3-dic ~16:45). Retomar solo con aviso de Brain.
Cortados (por PGID, sin pkill): cola re-crítica Gemini todos4.sh; sellado programado cobro-flow-r3 (sellar-r4-unico.sh); cadena sellado+constructor de obsidian-fixture-ficticio (obsfix-sellar.sh); trae-tras-tubo de candados-metacandado-herramientas-r2; composer install en cola de obsfix y shared-cifrado-mayor. Subagentes detenidos: cobro-flow-r3, obsidian-fixture-ficticio, shared-cifrado-mayor, calidad. No había Codex ni MiniMax míos construyendo.
Estado por carril al pausar:
- cobro-flow-r3 (bundle #11, pagos): plan escrito en .superpowers/minimax/cobro-flow-r3/plan.md (fixture hefesto-registro con SHA256SUMS; a–d se corrigen, job obligatorio «n8n contrato Flow (contenedores)» + «Pruebas y lint (sin servicios externos)»; e) a workflow solo-dispatch no obligatorio). SIN SELLAR. Al retomar: sellar con ARQ_CRITICOS=copilot,deepseek (o gemini con flock), COPILOT_CUENTA=buguenocesar92 COPILOT_ARQUITECTO_MODEL=auto; constructor Codex; revisa Gemini.
- obsidian-fixture-ficticio (scaffold): worktree ~/ai-worktrees/hefesto-obsidian-fixture-ficticio, plan escrito, SIN SELLAR, vendor sin instalar. Constructor MiniMax (no sensible), Codex si sin saldo.
- shared-cifrado-mayor: worktree ~/ai-worktrees/hefesto-laravel-shared-cifrado-mayor, borrador de plan (sin opt-out global; opt-out por columna con aviso), crítica gemini,deepseek interrumpida, vendor sin instalar. Se sella tras merge de shared #16. Constructor Codex.
- Re-crítica Gemini de 22 planes =0: copias <slug>-critica/plan.md + registro.md (sha256, diff, revisión de datos sintéticos) ya creadas; 0 veredictos. u3-correcciones-r3 queda para Codex/Opus (correo de dominio posiblemente real). Al retomar: una sola cola con flock, orden sensibles → bloqueantes → resto, reintento ≥30 min.
- acceso #17: b015ee6, objeciones publicadas en el PR; espera Actions/CI y revisar.
- shared #16: APROBADO claude-opus; antes del merge: CI completo (push fue con SKIP_PREPUSH_TESTS=1) + confirmación de otra casa.
- Tags shared 0.3.0 / acceso 0.2.1: autorizados por César, esperan CI (2 slots Xeon cuando Brain avise) y evidencia a dev-8e.

## RETOMA HEFESTO (4-dic 00:3x, César vía Brain/dev-8e; prioridad 3)
- Origins ya en Hefesto-spa (sin reset ni checkout). CI pre-migración relanzado con `gh run rerun`: acceso #17 (run 47165977523) y shared #16 (run 46865758540).
- Planes sin sellar actualizados a `Hefesto-spa/hefesto-*` (final remoto y ORIGEN del fixture de r3): cobro-flow-r3 y obsidian-fixture-ficticio.
- Críticos en enfriamiento a las 00:3x (gemini ×3, copilot, deepseek). Sellado diferido 01:07 con `retoma-sellar.sh` (PGID 2693559), Gemini bajo flock; después: obsfix → MiniMax, r3 → Codex (base d5e5ced = origin/develop, sin cambios).
- Pendiente: re-crítica de los 22 planes =0 (cola única con flock, tras los sellados); shared-cifrado-mayor espera merge de #16.

## Estado 4-dic ~04:30
- cobro-flow (bundle #11): r3 (Codex) + r4 (token→HEFESTO_READ_TOKEN) + r5 (pagos: status nulo/flowOrder; TAP exacto; gitleaks checksum; fixture fuera de pull_request bajo e2e-n8n con REGISTRO_READ_TOKEN, por decisión dev-8e) + r6 (predicado de bats en makefile.bats; constructor SONNET declarado: Codex sin cuota hasta 05:48). r6: 10 finales locales en verde (HEAD 887501b). Evidencias de r3/r4 quedaron con bloque abierto (carga-segura sin cupo + tope 10 min del orquestador): las finales las corre el arquitecto en shell de fondo.
- Merge de origin/develop (060a4dd) choca en ci.yml (extglob vs ls|grep) y con e2e-n8n-workflow.bats (run exacto; REGISTRO_READ_TOKEN solo a mano o push a main). r7 en planificación (Opus), crítica Codex tras 05:50, constructor Codex. Sin push hasta r7.
- obsidian-fixture-ficticio: código listo (b80a4c88, 3d3fb7e8). Evidencia r2 inválida (MiniMax recreó verificacion.txt y usó update-ref). r3 = solo evidencia, crítica Codex 05:50, la corre el arquitecto. Plan de r1/r2 tenía controles defectuosos (PHPStan sobre tests/ excluidos; 0b insatisfacible).
