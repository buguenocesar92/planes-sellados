## Crítica del plan `volcado-previo-cifrado` (r3)

Contrasté el plan con el código del worktree. Las citas de los workflows son correctas: `imagen-registro-accesos.yml:459-483` y `:515`, `imagen-escaneo-archivos.yml:463-485` y `:518`. También existen la clave de `lib-respaldo.sh:7`, `tam_minimo` en `:69-74`, las opciones de `restaurar-graneros.sh` y los `container_name` usados en `--detener`. El test bats nuevo es consistente con el bloque exigido. Quedan estas objeciones:

1. **Bloqueante: el plan deja en rojo la suite Pest de los dos servicios en el CI.**
   - `registro-accesos-graneros/tests/Unit/WorkflowDeDespliegueTest.php:66` y `escaneo-archivos-graneros/tests/Unit/WorkflowDeDespliegueTest.php:66` exigen `->and($g)->toContain('RESPALDOS="${HOME}/respaldos"')`.
   - El bloque nuevo elimina `RESPALDOS` y lo reemplaza por `PREVIO="${HOME}/respaldos/previo-despliegue"`.
   - Esos tests corren en GitHub: el job `servicios` de `.github/workflows/ci.yml:197-291` hace el checkout completo (`:246-248`) y ejecuta `pest`, así que no se omiten.
   - El diagnóstico solo menciona `vuelta-atras-imagen-local.bats`. Además, la regla «Tocar solo los archivos listados» impide que el constructor lo arregle, y la «Verificación final» no ejecuta Pest, así que el plan se daría por verde con el CI roto.

   **Corrección:**
   - Agregar los dos `tests/Unit/WorkflowDeDespliegueTest.php` a «Archivos que se tocan».
   - En la línea 66 de ambos, reemplazar `->and($g)->toContain('RESPALDOS="${HOME}/respaldos"')` por:
     ```php
     ->and($g)->toContain('PREVIO="${HOME}/respaldos/previo-despliegue"')
     ->and($g)->toContain('| age -r "$CLAVE_AGE" -o "$PARCIAL"')
     ->and($g)->not->toContain('-p"$MARIADB_ROOT_PASSWORD"')
     ```
   - Conservar las otras aserciones de ese `it`. Siguen valiendo: `mariadb-dump` aparece antes de `up -d --wait db redis`.
   - Sumar los dos archivos al `git commit --only`.
   - Añadir al criterio en GitHub que el job `servicios` quede en verde para `registro-accesos-graneros` y `escaneo-archivos-graneros`, que incluye Pint `--test` sobre los PHP modificados.
   - `WorkflowVuelveAtrasTest.php` (PHP) no cambia: su doble de `docker` no responde a `ps`, así que el respaldo se omite. Conviene dejarlo escrito en el diagnóstico.

2. **Los runbooks quedan desactualizados y mandan al operador a un archivo que ya no existe.**
   - `registro-accesos-graneros/README-despliegue.md:20` y `escaneo-archivos-graneros/README-despliegue.md:20` dicen «Respaldos | `/srv/app-*/respaldos/<servicio>-*.sql` (600, 37 días)».
   - `registro-accesos-graneros/README-despliegue.md:148-150` dice «restaurar con el respaldo de esa corrida» sin decir cómo.
   - El aviso del workflow remite a `docs/RESPALDOS.md`, pero el runbook del servicio es lo primero que se lee ante un incidente.

   **Corrección:**
   - Agregar los dos `README-despliegue.md` a la tarea.
   - Reemplazar la fila de la línea 20 por:
     `` | Respaldos previos a migrar | `/srv/app-<isla>/respaldos/previo-despliegue/<servicio>-AAAAMMDD-HHMMSS.sql.gz.age` (age, 640 en carpeta 700, 37 días) | ``
   - En `registro-accesos-graneros/README-despliegue.md:148-150`, agregar «ver `docs/RESPALDOS.md`, «Respaldo previo a migrar»».
   - Opcional: un `grep -qF 'previo-despliegue'` sobre ambos README en el test de documentación.

3. **El aviso de `volver_atras` da la carpeta, no el archivo de esa corrida.**
   - `DESTINO` vive dentro del subshell, así que el aviso solo puede imprimir `${PREVIO}`.
   - Con varios despliegues el mismo día, el operador tiene que adivinar cuál es el respaldo de esta corrida, justo cuando importa.

   **Corrección:**
   - Calcular `DESTINO="${PREVIO}/${SERVICIO}-$(date +%Y%m%d-%H%M%S).sql.gz.age"` fuera del subshell, junto a `PREVIO`. El subshell lo hereda y `PARCIAL="${DESTINO}.parcial"` sigue dentro.
   - En el aviso, usar `(${DESTINO:-${PREVIO}})` en vez de `(${PREVIO:-…})`.
   - Agregar `'DESTINO'` a la lista `esperado` del test del aviso. El test (c) no cambia.

4. **Menor: dos citas no coinciden con el archivo real.**
   - La marca de cierre se exige en `restaurar-graneros.sh:146-148`, no en `:144`, que es el descifrado.
   - La carga MariaDB está en `:232-234`, no en `:231-233`.

   **Corrección:** actualizar las dos citas en «Diagnóstico» y en «Objeciones descartadas».

CRITICA: OBJECIONES
