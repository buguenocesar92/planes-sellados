# Anexo del carril req-portal-defectos-r2 — diagnóstico de la base (11-dic-2026)

## Qué está listo

- Plan sellado: `$STATE/plan.md` idéntico byte a byte a `.superpowers/minimax/req-portal-defectos-r2/plan.md`
  (77103 B), termina en `PLAN_LISTO`, con `## Patrones de diseño` y `## Fuera de alcance`.
- Evidencia: `.superpowers/minimax/req-portal-defectos-r2/verificacion.txt` (40006 B) con 17 bloques
  `### VERIFICAR inicio/fin`, los 17 con `exit=0`, sin bloques rojos y sin `inicio` sin `fin`. El espejo
  `$STATE/verificacion.espejo` es idéntico byte a byte a la evidencia del repo.
- La compuerta de entrega (`comprobar-entrega.sh`) sale con **rc=0**: cada `## Tarea N` (1 a 7) tiene su bloque
  verde, los dos escáneres finales salieron con 0 y no hay cambios sin commitear.
- El código de las Tareas 1 a 7 está en el árbol (CifradoCast en `RequerimientoClarificacion`, comando
  `CifrarRespuestas`, lista blanca por tenant, ruta `sistemas`, selector, paginación con `meta`, `role="status"`
  en «Copiar huella» y sin `/login` fijo en `portal/src`). Los 17 comandos de la evidencia apuntan a archivos
  que existen.
- `HEAD` = `5bb5be72` (10-dic 16:36) y no cambió desde que se produjo la evidencia (11-dic 04:00), así que la
  evidencia refleja el árbol actual.

## Por qué las rondas 1 y 2 quedaron en «CAMBIOS»

Las dos rechazos son el mismo artefacto: `revisar` compara contra `base.txt`, y con `base.txt == HEAD` el
`git diff --name-only` sale vacío → «No hay cambios desde la base: nada que revisar». Un carril que **no toca
código** (esta ronda es solo re-verificación) nunca puede pasar esa compuerta con la base pegada a la punta.

## El problema que queda ahora: la base reparada quedó 50 commits atrás

`~/Dev/tmp/reparar-base.sh` (04:51) puso `base.txt = 3b6a34a1`, el commit del plan de esta ronda. Como ese
commit es de antes de 50 commits de otros carriles que entraron después en la misma rama, el diff de la revisión
son **1003 archivos y 13 MB** de trabajo ajeno (caja, importador, deps, CI, docs) más el borrado de los planes
del repo (`93332e7c`).

Consecuencia práctica: `archivos_sensibles` sobre esa lista encuentra `database/migrations/`, `.github/workflows/`,
`app/Policies/`, `Dockerfile`, `.env.example`, tokens, etc. → `ZONAS_TOCADAS` no vacío →

1. `revisar` **no puede** dejar que MiniMax apruebe (sale 5, «zona sensible»).
2. Aunque apruebe Codex o Gemini, la aprobación queda **provisional**, no final: nunca sale 0 con esa base.

Además hoy no hay otra casa con cuota: Codex recuperó (probe OK), pero las dos cuentas de Antigravity están en
`RESOURCE_EXHAUSTED (429)` «Individual quota reached. Resets in 52h» (hasta el 13-dic) para todos sus modelos
Gemini, y Copilot no tiene créditos.

## El arreglo (una línea, del coordinador: el estado no lo edita el constructor)

Con `base.txt = 1a427bf95d7940b5ae959d6c33c5f2c20e6b2a49` (el mismo base que llevan los carriles hermanos
`req-portal-defectos` y `req-portal-defectos-r3`):

- el diff queda en **un archivo** (`tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php`, el
  renombre de la ronda 8), 13 MB → 6 KB;
- `archivos_sensibles` **no encuentra ninguna coincidencia** → `ZONAS_TOCADAS` vacío → la aprobación de Codex es
  **final** y `revisar` sale 0;
- la compuerta de entrega sigue en **rc=0** (comprobado con esa lista de archivos: cada Tarea 1 a 7 verde, los dos
  escáneres con 0, nada sin commitear).

Comando (lo escribe el estado, no a mano):

```bash
printf '%s\n' 1a427bf95d7940b5ae959d6c33c5f2c20e6b2a49 \
  > "$HOME/.local/state/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/req-portal-defectos-r2/base.txt"
```

Después, `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh revisar req-portal-defectos-r2`
debe llegar a la compuerta de entrega (rc=0) y de ahí a la revisión con Codex (que hoy tiene cuota).

## Lo que NO se hizo aquí (por regla)

- No se editó `base.txt`, `plan.md` ni `revision-*.md` del estado: son del arquitecto.
- No se tocó el código: esta ronda no toca código ni tests, y las Tareas 1 a 7 ya están commiteadas.
- No se hizo push, PR ni merge.
