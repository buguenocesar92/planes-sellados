# Anexo de reinicio

La revisión del carril original pidió rehacer la evidencia con un slug hermano
porque `verificacion.txt` no coincidía con el registro de `verificar.sh`.

El slug indicado (`cotizaciones-tenant-update-r2`) ya contiene evidencia de una
corrida anterior, por lo que no se reutiliza ni se modifica. Esta corrida usa
`cotizaciones-tenant-update-r3` para registrar evidencia nueva desde cero en el
mismo worktree. El código del carril ya está aplicado en
`tests/Generador/Modulos/Cotizaciones/TenantInmutableTest.php` y el núcleo
corregido ya está presente.
