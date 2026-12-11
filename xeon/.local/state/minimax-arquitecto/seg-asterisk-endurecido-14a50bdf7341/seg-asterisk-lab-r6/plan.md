# seg-asterisk-lab-r6 — avisos de Asterisk y pjproject verificados contra la fuente, y sin chan_unistim

Worktree `/home/cesar/ai-worktrees/seg-asterisk`, rama `feature/telefonia-1511-lab-asterisk`, base = HEAD actual. Sin push. Observaciones de la segunda casa (Opus, `~/ai-worktrees/_logs/opus2-asterisk-lab-r5.md`) sobre la sección «Versiones y avisos».

## Diagnóstico

Opus pide corregir y completar la lista de avisos en `infra/asterisk/README.md` (`:61-68`) y en `infra/asterisk/CUTOVER_GTD.md:3`:
- **CVE-2025-47779:** agregarlo. Según Opus es de severidad alta, afecta a MESSAGE y está corregido en 20.14.1.
- **Versiones corregidas:** completar la lista con 20.14.1 y 20.15.1.
- **Severidades de upstream:** poner las de CVE-2026-33069, 32942, 28799 y 25994. Aclarar que Alpine usa el `pjproject` **del sistema**, así que subir la versión de Asterisk no los corrige.
- **«Sin versión corregida»:** según Opus es falso. CVE-2025-65102 estaría corregido en pjproject 2.16 y GHSA-8cxh-7rcw-x2m7 en 2.18.
- **Cutover:** el requisito previo debe exigir también un `pjproject` corregido, no solo Asterisk ≥ 20.20.1.
- **`chan_unistim`:** agregar `noload => chan_unistim.so` y citar CVE-2026-57194 en lugar de «cargado sin configuración».

**Regla de esta ronda: no inventar.** Cada identificador (CVE o GHSA), su severidad y la versión que lo corrige se **verifican contra la fuente oficial** antes de escribirlos:
- `https://www.asterisk.org/downloads/security-advisories/`;
- los GitHub Security Advisories de `asterisk/asterisk` y `pjsip/pjproject` (`gh api /repos/<org>/<repo>/security-advisories/<GHSA>` o la página pública);
- NVD (`https://nvd.nist.gov/vuln/detail/<CVE>`).

Lo que no se pueda confirmar se escribe como «**sin verificar** (citado en revisión, no encontrado en la fuente al 30-nov)», no como hecho. Las versiones reales del contenedor se leen con `asterisk -V`, `apk info -v asterisk pjproject` o el nombre real del paquete en Alpine.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: documentación y una línea de configuración.

## Tarea 1 — Avisos verificados, cutover y `noload` de `chan_unistim`

1. **Investigar:** para cada identificador de la lista, consultar la fuente y anotar en `reporte.md`: identificador, fuente consultada (URL), severidad, componente, versión corregida y «verificado» o «sin verificar».
2. **README «Versiones y avisos»:**
   - reescribir la tabla solo con lo verificado y lo marcado como «sin verificar»;
   - indicar qué paquetes trae el contenedor (Asterisk y pjproject, con sus versiones) y si Alpine 3.22 ofrece versiones corregidas;
   - si las ofrece, fijarlas en el `Dockerfile` (`apk add asterisk=<ver> pjproject=<ver>` o los nombres reales);
   - si no las ofrece, documentar el riesgo y que la exposición es solo de la tailnet.
3. **`CUTOVER_GTD.md`:** el requisito previo exige Asterisk **y** pjproject con versiones corregidas, cuyos números salen de lo verificado.
4. **`templates/modules.conf.tpl`:** agregar `noload => chan_unistim.so`, más un test bats (**(u1)**) que lo afirme. Comprobar en el contenedor con `module show like unistim` que no está cargado.
5. Recrear el contenedor si cambió el `Dockerfile` o una plantilla (con `--build`) y correr la prueba de humo.

Verificación:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-asterisk-lab-r6 1 [--rojo] 'bats infra/asterisk/tests'`
- `verificar.sh seg-asterisk-lab-r6 1 '~/bin/carga-segura seg-asterisk-humo -- bash infra/asterisk/tests/humo.sh'`

Commit: `docs(telefonia): avisos de Asterisk y pjproject verificados contra la fuente; sin chan_unistim`.

## Verificación final

- `verificar.sh seg-asterisk-lab-r6 final 'bats infra/asterisk/tests'`
- `verificar.sh seg-asterisk-lab-r6 final '~/bin/carga-segura seg-asterisk-humo -- bash infra/asterisk/tests/humo.sh'`
- `verificar.sh seg-asterisk-lab-r6 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. Una corrida en rojo se registra **solo** con `--rojo`. Nunca `pkill`. El contenedor queda **arriba**.

## Fuera de alcance

Compilar Asterisk o pjproject desde fuente, cambiar de distribución base, F1, F2 y F3, push, PR y merge.

## Crítica del plan

Ronda de documentación verificada; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
