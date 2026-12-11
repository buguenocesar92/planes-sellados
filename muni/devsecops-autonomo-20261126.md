# DevSecOps autónomo — 26-nov-2026

Arquitecto Opus 5.5, constructores Claude sonnet/haiku headless, revisión Opus (`claude-arquitecto.sh revisar`).
Solo código y commits locales (orden de César 17:30): sin push, PR, merge, CI/CD ni despliegue.

| Carril | Repo / rama | Estado | Evidencia |
|---|---|---|---|
| pin-requirements | muni/informe-graneros `bugfix/pin-requirements` | APROBADO | pip-audit: No known vulnerabilities |
| cve-gc | ai-core `feature/cve-gc` | APROBADO | 584 passed |
| watcher-autoheal | ai-core `feature/watcher-autoheal` | APROBADO | 598 passed |
| cve-sla-ledger | ai-core `feature/cve-sla-ledger` | APROBADO | 620 passed |
| plane-scrum-bridge | ai-core `feature/plane-scrum-bridge` | APROBADO (2 rondas) | 645 passed |
| plane-graneros | muni/plane-graneros `develop` (repo nuevo, sin remoto) | APROBADO; despliegue postergado | compose OK, 46 pytest, 24 bats |
| cve-merge-gate (+ endurecer) | scripts `feature/cve-merge-gate` | APROBADO | 84 bats |

Pendiente por decisión de César: arrancar Plane (Tarea 5 del plan), reinstalar el cron con auto-heal, activar el
timer del merge gate, integrar las 4 ramas de ai-core (misma base 935ff86, tocan archivos comunes).

## 27-nov — mejoras (planificadores y constructores Fable 5.2, revisión Opus)

| Carril | Resultado |
|---|---|
| ai-core-mejoras | PR ai-core#4 FUSIONADO y en el cron: el sanador no reinicia lo que arranca (keycloak reiniciado en `starting` el 27-nov), breaker de 6 h + bitácora, ledger sin worktrees, puente tolera 404, ruff verde. 800 passed |
| plane-graneros-mejoras | develop local: loopback hasta confirmar el admin, `bin/preflight`, `space` apagado por defecto, `bin/restore-test`, runbook. 58 pytest + 80 bats |
| cve-merge-gate-mejoras | PR scripts#15 apilado sobre #14 (ambos abiertos): origen del lock = commit del tag, sin mirrors; `--informe`; alertas acotadas. 126 bats |
| cve-merge-gate-packagist (ronda 3) | scripts `feature/cve-merge-gate-packagist` local, apilada sobre #15, sin push (CI retenido): la entrada del lock debe coincidir con Packagist (salvo 12 claves descriptivas) y la de npm con `integrity`/`resolved` del registro; host fijo, topes, falla cerrado; `notification-url` solo vacía u oficial (hallazgo de la revisión 1). APROBADO Opus en ronda 2. 157 bats |

Modelo cambiado 27-nov 17:43 (Fable agotado hasta 4-dic): arquitecto Opus 5.5, constructores sonnet/haiku, revisa Antigravity → Opus (`modo=barato`).
Desde 27-nov tarde: constructor MiniMax si la sonda da cuota (`carril.sh`), si no haiku/sonnet; cada carril queda en `~/.local/share/arquitecto-carriles/constructores.log`. Carriles ya cerrados: todos con Fable (cve-merge-gate-packagist incluida).
| cve-autofix-identidad | ci-xeon `bugfix/cve-autofix-identidad-entidad` local, sobre `feature/claude-integrar-cve-autofix` (PR #30): commits del autofix con la identidad de la entidad del repo (`~/.config/ci-xeon/identidad-git-<entidad>.env`), falla cerrado si falta. Constructor Claude sonnet (MiniMax sin usar), revisor Antigravity: APROBADO ronda 1. 23 tests. Falta: César crea `identidad-git-muni.env` antes de fusionar (si no, el autofix deja de commitear); firma sin definir |
| cve-merge-gate-ref-fijada (ronda 4) | scripts `feature/cve-merge-gate-ref-fijada` local, apilada sobre la ronda 3: primera referencia vista por paquete+versión fijada en `referencias.jsonl` (cambio → revisión humana; archivo corrupto → falla cerrado) y entrada npm completa contra el registro (0 falsos positivos en 607 entradas de 18 locks muni). Constructor MiniMax (cuenta principal), revisor Antigravity: APROBADO ronda 1. 170 bats |

- 29-nov 07:00 — (b) matriz-paquetes: ronda 2 reconstruida por **MiniMax** (cuenta principal, rc=0); revision-2 y revision-3 **APROBADO**. Ambas las hizo claude (sonnet) porque Antigravity y Copilot no respondieron, así que falta la revisión de otra casa. Rama local `feature/matriz-paquetes`, sin push.
- 29-nov 07:10 — (c) parches-agrupados: plan sellado a las 06:46 (base f995664). La crítica de Copilot cerró SIN_OBJECIONES en la ronda 3. MiniMax salió con rc=6 y construyó **claude-sonnet** (rc=0); suites nuevas 26/26. El arnés (Claude) dio APROBADO. Antigravity no revisó (enfriamiento). Copilot, en directo, dejó 3 hallazgos MEDIO: 2 corregidos (586c5d0, b91974c); el tercero, la ventana entre la comprobación y `worktree add`, quedó abierto para que lo decida César. `revisar.sh` corregido: la segunda pasada después de un APROBADO de Claude era incremental con el diff vacío; ahora sale 8 («falta otra casa»). Pendiente ALTA: `cve-merge-gate:408-419` da verde aunque todos los checks estén en skipped.
- 29-nov 08:00 — merge-gate-todo-skipped (`bugfix/merge-gate-todo-skipped`, sobre parches-agrupados): MiniMax (cuenta principal, rc=0). Verde exige ahora al menos un check en success; si todo viene saltado, sale indeterminado. Test nuevo 12/12; la suite queda en 400/403, con los mismos 3 rojos de la línea base. Aprobó solo Claude Fable: falta otra casa. Pendiente: `gate-8a51.sh:80-93` tiene el mismo hueco. La detección «solo Claude» de revisar.sh leía stdout y la línea ARQUITECTO va por stderr; corregido y probado con stub (rc=8 / rc=0).
- 29-nov 08:40 — gate-8a51-todo-skipped (`bugfix/gate-8a51-todo-skipped` en scripts): MiniMax (cuenta principal, rc=0). Codex lo aprobó en las dos pasadas; Antigravity no tenía cuota y Copilot no contestó. También cierra la inyección de nombre `x|completed|success`. Test 11/11; suite 411/414 con los mismos 3 rojos. Pendiente: las copias en `scripts/ci-xeon/gate-8a51.sh` (repo ci-xeon, canónica del host) y `ci-xeon-personal/` siguen con el bug. `merge-4a.sh:20-24` y `produccion-2026-10-1{3,4}.sh` tienen el mismo hueco.
- 29-nov 10:20 — gates-todo-skipped en ci-xeon (`bugfix/gates-todo-skipped`, base `rescate/ci-xeon-vivo-20261128`, HEAD 7ef189c): arregla el `gate-8a51.sh` que corre (lo cargan paso-cve.sh, cved-merge-release.sh, merge-verdes.sh y fusionar-desde-develop.sh) y `merge-gated.sh:92-99`, que llegaba a correr `gh pr merge` con todo en skipped. Constructor MiniMax en 2 rondas; Codex pidió CAMBIOS (verificacion.txt versionado) y después aprobó; Antigravity y Copilot sin cuota. 21 tests nuevos; suite 95/136 con 41 rojos, todos dentro de los 42 de la base. `cve-merge-gate` no está instalado en ninguna parte. El arreglo en la raíz de scripts no tocó la copia viva. Pendiente el mismo hueco en: merge-verdes.sh:36, release-main.sh:36, fusionar-desde-develop.sh:55-70, ci-xeon-personal/, merge-4a.sh.
- 29-nov 11:10 — mergers-todo-skipped en ci-xeon (`bugfix/mergers-todo-skipped`, encima de gates-todo-skipped): `gate_pr_checks_verdes` compartido, más merge-verdes.sh, release-main.sh, fusionar-desde-develop.sh y tren.sh (este último también mergeaba con todo skipping o con un bucket desconocido). Constructor MiniMax (principal, rc=0, 1 ronda). Codex APROBADO en las 2 pasadas; Antigravity y Copilot sin cuota. 47 tests nuevos ok; suite 142/183, todos los rojos dentro de la base; tren-pruebas 32/32. Hay que desplegar el gate junto con los scripts: sin el gate nuevo, merge-verdes y release-main fallan cerrado. revisar.sh ahora sale 8 salvo que la pasada 1 la haga gemini y la 2 copilot (probado con stubs).
| 2026-11-30 01:05 | arnés (proveedores.sh:713-729) | Copilot rechaza los worktrees con «repo fuera de una entidad conocida»: `_copilot_cuenta` clasifica por `realpath` bajo ~/Dev/muni o ~/Dev/personal, así que ~/ai-worktrees/* y ~/Dev/scripts quedan fuera. revisar.sh sale 8 siempre en esos carriles | Sin editar el arnés: exportar `COPILOT_CUENTA=buguenocesar92` (override soportado, líneas 715-719) solo en repos personales (scripts, ci-xeon). En muni no aplica, porque Copilot no está disponible ahí |
| 2026-12-01 13:05 | revisar.sh | Roles 1-dic: una pasada Codex→Opus (claude-opus-5-5); sin Copilot en repos personales ni muni; sale 8 si aprobó otra casa | respaldo revisar.sh.bak-20261201 |
