# ai-core — `watcher-remoto-20261030` — APROBADO (2026-10-30)

Rama `feature/watcher-remoto-20261030` en `/home/cesar/Dev/ai-core/.worktrees/watcher-remoto-20261030`
(base `76c1abb`, rama de los daemons `feature/delta-cve-y-hunter-seguridad`). **Sin push ni merge**: a la espera de César.

## Qué cambia

1. **CVE Watcher por rama remota.** `cve_watcher.py` audita además `origin/HEAD` (o `origin/main|master|develop`)
   leyendo los lockfiles con `git cat-file blob` a un directorio temporal, sin fetch, sin tocar el checkout y con la
   configuración del repo neutralizada (`core.fsmonitor`, hooks, lazy-fetch). El informe distingue
   **Vulnerable en remoto (requiere acción)** → novedad/ALERT, de **SOLO_CHECKOUT** (en la rama de trabajo y no en el
   remoto) → informativo, sin ALERT ni fila VULNERABLE. Flag `--sin-remoto` restaura el comportamiento anterior.
2. **Vigilante de parche de kernel** (`kernel_patch.py` + `jobs/kernel_patch.py`, jobs `kernel_patch_personal` y
   `kernel_patch_muni`, `activo = false`). Por host y CVE: hechos del host por `ssh … sh -s` (os-release, uname,
   dpkg-query, `dnf updateinfo --cve` con rc), API de Ubuntu y API de Red Hat; estados SIN_PARCHE / PARCHE_DISPONIBLE /
   REINICIO_PENDIENTE / PARCHEADO / NO_AFECTA / DESCONOCIDO / ERROR. Avisa una vez por host/CVE/estado y solo cuando el
   runner confirma la entrega (`Resultado.al_cerrar`). Hosts fijados por entidad en `ALIAS_POR_ENTIDAD` (Xeon y contabo
   → personal; graneros → muni); un alias ajeno es error de configuración sin ssh.

## Evidencia

- `uv run pytest -q`: **423 passed**; `ruff check .`: limpio; `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`: `rc=0`.
- `claude-arquitecto.sh revisar`: ronda 1 CAMBIOS (6 ítems, corregidos), ronda 2 **APROBADO**, ronda 3 **APROBADO** (Claude, final; sin provisionales).
- Corrida real aislada (`--entidad personal --sin-infra --sin-notificar --sin-sheets`, reports/state/obsidian al scratchpad):
  28 repos en 59 s → 19 LIMPIO, 8 SOLO_CHECKOUT, 1 VULNERABLE (`portafolio`: 3 LOW presentes en `origin/main`). Foto git
  de los 112 checkouts personales (HEAD, rama, status, FETCH_HEAD, index) **idéntica** antes y después; sin temporales remanentes.
  Contraste manual: `hefesto-anonimizador` (rama `bugfix/*`) tiene 17 hallazgos pip que `origin/main` no tiene → SOLO_CHECKOUT correcto.
- Fixtures de tests = respuestas reales de las APIs (CVE-2026-98432, CVE-2024-1086) y salidas reales del script de hechos en los 3 hosts.

## Incidente durante la construcción (cerrado)

El fuzzer detectó la API key de **MiniMax** (variable `ANTHROPIC_AUTH_TOKEN` del constructor) volcada en `verificacion.txt` por un
traceback de pytest. Se corrigió en la raíz (`conftest.py` descarta los argumentos antes de fallar; el fake de tests guarda solo
`GIT_*`) y se purgó el log. Búsqueda por valor exacto: 0 coincidencias en árbol, objetos git, `~/.local/state/minimax-arquitecto`,
transcripts y logs. Solo la vio MiniMax (su propia llave). Recomendación: rotar la cuenta `principal` por higiene.

## Pendiente / límites conocidos

- Activar los jobs (`activo = true` + `instalar-schedules.sh`) y merge a la rama de los daemons: decisión de César.
- Sin fetch: el remoto es el snapshot local; si tiene más de 14 días se marca `(snapshot antiguo)`.
- Un checkout sin lockfile no audita el remoto; `trivy` solo ve los archivos materializados (`ARCHIVOS_REMOTOS`).
- Ubuntu no distingue "kernel nuevo instalado sin reiniciar" de "disponible" (ambos exigen acción).
- No probado en vivo: `kernel_patch` contra hosts reales desde el runner (sí sus hechos reales por fixture) y la corrida muni del watcher.
