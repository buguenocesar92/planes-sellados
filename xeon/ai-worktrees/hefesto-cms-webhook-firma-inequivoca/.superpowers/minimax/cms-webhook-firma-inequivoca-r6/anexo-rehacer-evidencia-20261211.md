# Anexo: evidencia desde cero

La revisión del slug `cms-webhook-firma-inequivoca` pidió rehacer la entrega
con un slug nuevo y evidencia desde cero. `r2`, `r3`, `r4` y `r5` ya tienen
registros de verificación; `r6` es el slug hermano usado para la evidencia
final limpia.

El árbol ya conserva la integración publicada y el plan sellado `r4` indica
que este carril solo re-verifica, sin código de producción ni commits. Se
mantienen los mismos criterios del plan y solo se sustituye el slug para que
`verificar.sh` cree un registro y un espejo nuevos.
