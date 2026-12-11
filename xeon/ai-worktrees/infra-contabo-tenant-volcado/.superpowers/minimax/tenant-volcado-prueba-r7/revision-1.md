1. `roles/tenants_host/tasks/validar.yml:123-130` y `roles/tenants_host/files/acciones.sh:393-395`: se acepta cualquier bucket R2 válido, aunque el plan exige exclusivamente `hefesto-retiro`. Corrección: validar y rechazar cualquier valor distinto de `hefesto-retiro` tanto en Ansible como en tiempo de ejecución; agregar un test que lo demuestre.

2. `roles/tenants_host/files/acciones/tenant-retire-verify:50-54`: solo se compara el tamaño del volcado; `listado.txt.age` y `manifiesto.json` únicamente se comprueban por existencia, incumpliendo la verificación del tamaño de los tres objetos. Corrección: registrar los tamaños esperados al subirlos, compararlos todos durante `verify` y añadir tests de truncado para ambos objetos restantes.

VEREDICTO: CAMBIOS
1. `roles/tenants_host/tasks/validar.yml:123-130` y `roles/tenants_host/files/acciones.sh:393-395`: se acepta cualquier bucket R2 válido, aunque el plan exige exclusivamente `hefesto-retiro`. Corrección: validar y rechazar cualquier valor distinto de `hefesto-retiro` tanto en Ansible como en tiempo de ejecución; agregar un test que lo demuestre.

2. `roles/tenants_host/files/acciones/tenant-retire-verify:50-54`: solo se compara el tamaño del volcado; `listado.txt.age` y `manifiesto.json` únicamente se comprueban por existencia, incumpliendo la verificación del tamaño de los tres objetos. Corrección: registrar los tamaños esperados al subirlos, compararlos todos durante `verify` y añadir tests de truncado para ambos objetos restantes.

VEREDICTO: CAMBIOS
