# Anexo — estado del carril org-hefesto-spa (10-dic-2026)

## Qué pedía la revisión 1 y qué se hizo

1. **Verificación en rojo (tarea 1, exit 1)** — la orden `! git grep -n buguenocesar92 -- .github/workflows/desplegar.yml .github/workflows/migrar.yml tests/Feature/WorkflowDeDespliegueTest.php README-despliegue.md` **no puede salir con 0**: el plan (enmiendas del 4-dic) manda conservar `README-despliegue.md:134` (`ghcr.io/buguenocesar92/hefesto-gw@sha256:…`), porque los paquetes de GHCR no se trasladan con el repo. Las enmiendas reemplazan ese comando de verificación por el vigente, que excluye esa línea:
   `test -z "$(git grep -n buguenocesar92 -- .github/workflows/desplegar.yml .github/workflows/migrar.yml tests/Feature/WorkflowDeDespliegueTest.php README-despliegue.md | grep -v 'ghcr.io/buguenocesar92/hefesto-gw@sha256')"` → **exit 0**, re-corrido y registrado en `verificacion.txt`.
2. **Falta `red-team-fuzzer` con salida 0** → corrido y registrado: `red-team-fuzzer . --base 6cd6672294c9a164d1dcdf020420da0efbbacead` (4 archivos analizados, 0 hallazgos, exit 0).
3. **Falta `universal-pattern-detector` con salida 0** → corrido y registrado: `universal-pattern-detector --with-semgrep . --base 6cd6672…` (0 hallazgos, exit 0).

Extra: los cuatro comandos vigentes del plan se re-corrieron en verde y el test de aceptación
`tests/Feature/WorkflowDeDespliegueTest.php` se corrió **localmente** (Pest: 67 pruebas, 170
aserciones, exit 0; los 67 avisos son del `.env` ausente en el worktree, no fallos).

## Por qué este slug no puede pasar la compuerta de entrega

`comprobar-entrega.sh` (regla 3) exige que **el último bloque rojo=0 de cada par (tarea, cmd)**
haya salido con 0. El par heredado `tarea=1` + el comando revocado por las enmiendas queda en
rojo para siempre (su exit es 1 mientras el digest GHCR siga documentado en el README, y el
plan manda conservarlo). El propio motivo de la compuerta dice el remedio: **«rehaz con un slug
r2 y evidencia desde cero»**.

Además, `base.txt` de este slug apunta a `276c616` (el commit que ya contiene el trabajo), así
que el diff contra la base está vacío y la compuerta responde primero «No hay cambios desde la
base». Con la base previa al cambio (`6cd6672`) el único motivo restante es el comando revocado.

## Dónde está la aprobación de este trabajo

Slug hermano **`org-hefesto-spa-r2`** (evidencia desde cero): **APROBADO** en la ronda 1 (gemini)
y en la ronda 2 (claude), sobre el mismo commit `276c616` y los mismos 4 archivos.
