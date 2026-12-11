# ai-quota-monitor — CI/CD en el Xeon y endurecimiento (22-nov-2026)

**Estado:** en producción `d2bb67d` (main = develop), desplegado por el CD nuevo. Repo privado
`buguenocesar92/ai-quota-monitor`.

**CI:** `.github/workflows/ci.yml` corre en las VMs efímeras del Xeon (instancia personal del despachador,
`RUNNER_CI=xeon`): suite de app (180), tests_correccion (63), bats del CD (42). Verde en develop y main.
**CD:** timer `ai-quota-monitor-cd` cada 5 min; solo avanza con CI verde de un push a main, fast-forward, build,
salud estable 3 veces, reversión automática con aviso, no reintenta un SHA que falló, avisos con tope por hora.

**Carriles:** aqm-pulido/2/3 (alertas que no se pierden, sync sin doble conteo ni bloqueo, streaming sin fugas,
TrustedHost con IPv6, topes de cuerpo globales, repr sin secretos, aviso de datos viejos) y aqm-cicd/2/3.
**Revisión:** Codex sin cuota hasta el 27-nov y Antigravity sin cuota casi todo el día: aprobaron Claude (Opus/Sonnet),
con verificadores independientes (subagentes) y crítica de DeepSeek; objeciones rechazadas documentadas en
`critica-deepseek-decision.md`. La revisión adversarial encontró 2 fallos graves en el CD que la primera aprobación
dejó pasar (corregidos en aqm-cicd2).
**Incidencias:** MiniMax sin saldo la mayor parte del día (constructor Sonnet de relevo); otra sesión sacó el repo de
CI_REPOS de personal.env (reagregado y priorizado); dos comandos de verificación inválidos anotados con NOTA-ARQUITECTO.

## 22-nov tarde — tarjeta de Claude con el bloqueo real (aqm-claude-real + aqm-claude-real2)
Desplegado `58fe394` por la cadena develop → CI Xeon → main → CI Xeon → CD. Claude pasó de 586 % a 99 % con
`over_estimate` (estimación cruda 383 %); bloqueos reales de `quotaLimits` (solo timestamp + quotaLimits) dan 100 %
con «Dato real» y un aviso por bloqueo. Sync en el Xeon con `--codex-limits --claude-limits`. DeepSeek criticó el plan
(7 objeciones incorporadas); aprobó Claude (Antigravity sin cuota, Codex hasta el 27-nov); verificador independiente
sin fugas de contenido. Cuello de botella: la instancia personal del CI tiene un solo slot (el 6).

## Estado al 23-nov (sesión de arquitecto)

- Producción en `main` 58fe394, desplegada por el CD del host (timer activo), `/health` 200.
- CI 100 % en el Xeon: `RUNNER_CI=xeon`, repo en CI_REPOS de la instancia personal, último job en `xeon-ci-6`.
  `ubuntu-latest` queda solo como destino de PR desde forks (no se ejecuta código ajeno en el Xeon).
- Sin carriles abiertos. Pendiente de César: instalar el sync en el ThinkPad
  (`scp cesar@100.88.136.51:ai-quota-monitor/scripts/{sync_cli_usage.py,install_sync.sh} ~/aqm/ && bash ~/aqm/install_sync.sh --codex-limits --claude-limits`),
  opcional `MINIMAX_INITIAL_BALANCE_USD`/`ANTHROPIC_INITIAL_BALANCE_USD` en `.env`, y recargar DeepSeek (−0,40 USD).
