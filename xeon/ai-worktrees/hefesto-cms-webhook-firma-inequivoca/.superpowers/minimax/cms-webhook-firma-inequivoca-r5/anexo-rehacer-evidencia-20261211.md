# Anexo: evidencia desde cero

La revisión más reciente del slug `cms-webhook-firma-inequivoca` pidió rehacer la
entrega con un slug nuevo y evidencia desde cero. Los slugs `r2`, `r3` y `r4`
ya tenían registros de `verificar.sh`, por lo que este carril usa el hermano
`cms-webhook-firma-inequivoca-r5` y conserva intactos esos registros.

El árbol de trabajo ya contiene la integración publicada del cambio y el plan
sellado `r4` indica que este carril solo re-verifica, sin escribir código de
producción ni crear commits. Las compuertas se ejecutan con el mismo contenido
y criterios del plan, sustituyendo únicamente el slug y la ruta del script de
mutación por el slug de evidencia nuevo cuando corresponde.
