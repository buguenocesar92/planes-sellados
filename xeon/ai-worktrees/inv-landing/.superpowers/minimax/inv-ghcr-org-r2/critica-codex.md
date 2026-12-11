No edité nada. Objeciones:

1. **Referencias de líneas obsoletas.** El plan indica insertar texto después de `README-despliegue.md:274-278` (`plan.md:221-242`), pero tras Tarea 1 el bloque real está en `README-despliegue.md:313-323`; las líneas 274-278 pertenecen a Redis.  
   **Corrección:** anclar la instrucción al encabezado y al comando `docker network inspect`, no a números históricos.

2. **El test de GHCR no prueba el orden prometido.** El plan exige detectar el dueño antes del primer listado (`plan.md:122-134`), pero el test solo cuenta la llamada a `/users/...` y verifica rutas (`tests/Unit/LimpiezaGhcrTest.php:351-374`). Una regresión que liste primero y consulte después podría pasar.  
   **Corrección:** localizar los índices de la llamada de tipo y de la primera llamada con `packages/container`, y exigir que la primera sea anterior.

3. **La fusión real de Compose no queda cubierta automáticamente.** El test Pest solo inspecciona YAML separado (`tests/Feature/ComposeDeProduccionSinHerenciaTest.php:16-18`), mientras que el Bats que ejecuta `docker compose config` no está conectado a ningún workflow (`tests/scripts/compose-produccion.bats:1-9`). El plan incluso ordena no ejecutarlo (`plan.md:250-269`).  
   **Corrección:** añadir un job CI con Docker para ejecutar Bats, o declarar esa comprobación como gate manual externo y no como aceptación automatizada. También comprobaría las redes efectivas de cada servicio.

4. **El comando para borrar redes es demasiado amplio y destructivo.** `docker network rm $(docker network ls -q --filter name=...)` (`plan.md:236-242`) puede seleccionar redes huérfanas de otros proyectos que compartan el fragmento del nombre.  
   **Corrección:** obtener redes exactas mediante las etiquetas `com.docker.compose.project`/`network`, verificar que no tengan endpoints y borrar solo las pertenecientes a este proyecto.

5. **La comprobación de colisiones de CIDR es incompleta.** Solo cubre el daemon rootless de `app-inventario` y las rutas/interfaz del host (`plan.md:227-235`); no cubre un Docker rootful ni otros daemons rootless del servidor.  
   **Corrección:** inspeccionar todos los daemons relevantes o reservar los rangos desde un inventario de red del servidor antes de fijarlos.

6. **El test del permiso SSH puede dar verde aunque esté mal ubicado.** Tarea 4 solo exige que el README contenga `chmod 600 ~/.ssh/config` (`plan.md:303-309`); no verifica que ocurra después del `cat >>` de `README-despliegue.md:186-193`. Además, `cat >>` puede conservar un bloque `Host github-inventario` conflictivo.  
   **Corrección:** comprobar el orden dentro del bloque y usar una configuración dedicada o reemplazar de forma controlada el bloque del alias.

7. **Riesgo crítico del runner self-hosted queda documentado, no cubierto.** El propio README reconoce que cualquier workflow de cualquier rama puede ejecutar código con secretos en producción (`README-despliegue.md:139-148`), y el plan lo deja pendiente (`README-despliegue.md:160-162`).  
   **Corrección:** restringir el runner mediante runner group/política de workflows, protección de ramas y environment; si se mantiene fuera de alcance, debe figurar como riesgo residual explícito del gate de merge.

CRITICA: OBJECIONES
