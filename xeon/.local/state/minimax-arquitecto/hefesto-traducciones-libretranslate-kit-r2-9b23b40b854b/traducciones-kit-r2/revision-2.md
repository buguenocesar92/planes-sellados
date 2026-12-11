# Revisión 2 — compuertas mecánicas
1. Verificación en rojo (tarea final, exit 1): GH_TOKEN="$(gh auth token --user buguenocesar92)" gh api repos/Hefesto-spa/hefesto-traducciones-libretranslate/actions/jobs/149490171107 --jq ".steps[]|\"\(.name)\t\(.conclusion)\"" | tee /dev/stderr | grep -vE "\tsuccess$" | grep . && exit 1 || exit 0
VEREDICTO: CAMBIOS
