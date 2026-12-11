# hefesto-bundle · e2e-cobranza-r2 (4-dic-2026, dev-6a)

**Estado:** APROBADO (Gemini, ronda 3) y CONFIRMADO (Claude Opus, zona sensible). Rama local `feature/e2e-cobranza-r2`,
cabeza `e2a75ff`, base `develop` en `cc7dc859`. Sin push: el push y el PR los hace el coordinador.

## Qué cambia
- `e2e-n8n.yml`:
  - El job que lee `REGISTRO_READ_TOKEN` corre solo con `workflow_dispatch` y `push` a `main`, nunca en un PR.
  - Corre bajo `environment: e2e-n8n`.
  - Declara `set -o pipefail` explícito.
  - `actions/checkout` (v7.0.1) y `actions/upload-artifact` (v7.0.2) quedan fijadas por SHA completo.
  - El registro ahora es `Hefesto-spa/hefesto-registro`.
- `ci.yml`: el paso de bats usa extglob sin `ls | grep`, y actionlint queda limpio.
- `tests/estaticos/e2e-n8n-workflow.bats` pasa a 15 tests:
  - el paso del secret se ejecuta con el token vacío, ausente y ficticio;
  - un `make` falso que sale con 3 hace fallar el paso aunque no haya pipefail;
  - `bats --count --filter '^b:'` debe dar 3;
  - `aislamiento:` recorre todos los workflows;
  - un test exige las acciones fijadas por SHA.

## Cómo se llegó
- **Fusión de planes.** Absorbe el plan `e2e-n8n-secreto-protegido`, que pasó a ser la Tarea 2. Fue por la crítica de Codex con la excepción «agy sin sesión, 4-dic»: de sus 6 objeciones, 4 se resolvieron y 2 quedaron declaradas en el plan.
- **Constructor: Codex.**
  - Su sandbox no puede escribir `.git` en un worktree, ni siquiera con `--add-dir`. Los commits los hizo el coordinador con el mensaje literal del plan.
  - La enmienda 1 corrigió una sangría que introdujo Codex en el test.
  - Ronda 2: Gemini pidió corregir un comentario.
  - Ronda 2 de revisión: rechazo mecánico por un `reporte.md` suelto en la raíz; se movió al carril.

## Pendiente
- **Coordinador:**
  - push y PR a `develop`;
  - `verde-pr3.sh` con el job «Pruebas y lint»;
  - 0 runs de E2E sobre el SHA;
  - comprobación del environment y su secret, solo por nombre.
- **E2E real:** cuando `e2e-n8n.yml` llegue a `main` con un release, lanzar `gh workflow run --ref develop -f bats_filtro='^b:'`. Este APROBADO no cubre un E2E en verde.
- **Riesgo:** el token del environment es fine-grained y su dueño es `buguenocesar92`. Desde el paso a la org podría devolver 404 al clonar el registro.

## Cierre
Fusionado en `develop` como PR #15 (merge `060a4dd1`, 4-dic) por dev-8e: final estricto rc=0, «Pruebas y lint» pass,
0 runs de e2e-n8n sobre el SHA.
