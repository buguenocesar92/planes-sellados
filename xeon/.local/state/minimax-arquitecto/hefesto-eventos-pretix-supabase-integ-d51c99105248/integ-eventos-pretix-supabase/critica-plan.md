Ya terminé de contrastar el plan con el código. Aquí van las objeciones.

## Crítica del plan `integ-eventos-pretix-supabase`

El plan está pensado para un kit que aún no tiene integración. Este kit ya la tiene: el commit 27b69bd, «Integra el kit en el catalogo: receta de despliegue, prueba real del respaldo y catalogo», está en HEAD por el merge del PR #8. El diagnóstico enumera `tests/deploy.bats` y `tests/e2e/respaldo_real.sh` pero no los usa. Si un implementador sin criterio propio lo sigue al pie de la letra, duplica tests, puede romper la receta de Coolify y tiene un paso que falla siempre.

1. **Tarea 1: el test de forma (A) choca con la forma real del kit.** `deploy/compose.yaml` es una copia exacta, byte a byte, de `compose.yaml`, con `./ops` y `./certs` relativos a la raíz. Lo dicen `deploy/README.md:3-8` y `tests/deploy.bats:53-60` (`cmp`). El bloque de test que el plan copia entero (`plan.md:116-119`) exige `include: - ../compose.yaml` con dos líneas útiles. Fallaría, y el implementador podría «arreglarlo» cambiando la receta a `include`, que Coolify no soporta (`tests/deploy.bats:54-58`). La alternativa (B) del plan (`plan.md:110`, `sed` de `./` a `../`) tampoco encaja: el kit no reescribe las rutas.
   **Corrección:** declarar que el kit usa la forma «copia exacta, `--project-directory` en la raíz». No crear el test de forma; ese invariante ya lo cubre `tests/deploy.bats:59`.

2. **Tarea 1: `tests/receta.bats` duplica `tests/deploy.bats`.** Las comprobaciones «solo nombres» (`deploy.bats:22-25`), «cubre las variables del compose» (`:27-33`), el render (`:62-70`) y las claves del catálogo (`:41-45`) ya existen.
   **Corrección:** no crear `tests/receta.bats`. Si se quiere el nombre por coherencia entre kits, que sea un alias documentado y no un segundo juego de reglas divergentes. Tampoco hace falta tocar la CI, porque `bats tests/` ya corre `deploy.bats` (`ci.yml:98`).

3. **Tarea 1: el comando de verificación falla siempre o comprueba otra cosa.**
   - Hace el render con `deploy/.env.example` y los vacíos sustituidos por `__PLACEHOLDER__`. Ese archivo declara `COMPOSE_PROJECT_NAME=` (`deploy/.env.example:4`), así que el nombre de proyecto queda en `__PLACEHOLDER__`. Compose lo rechaza porque solo admite minúsculas, dígitos, `-` y `_`. `deploy.bats:67` evita el problema usando el `.env.example` de la raíz.
   - No pasa `--project-directory .`, de modo que los bind mounts se resuelven contra `deploy/ops` y `deploy/certs`, que no existen. `config -q` pasa igual, pero valida otra cosa.
   - `TMP_ENV` no se define dentro del comando que recibe `verificar.sh`, así que el paso es ambiguo.

   **Corrección:** `bash $S/verificar.sh integ-eventos-pretix-supabase 1 'bats tests/deploy.bats'`, que ya hace el render correcto en `:62-70`.

4. **Tarea 2: el ensayo nuevo duplica una prueba real que ya existe y funciona.** `tests/e2e/respaldo_real.sh` ya hace el ciclo completo con Docker real: base efímera, rol `pretix_app` creado con el SQL real del kit, clave age desechable, `backup.py`, `check_backup.py`, borrado de tabla y volúmenes, `restore.py` y comprobación de fila y adjunto (`:121-149`). El plan pide crear `tests/ensayo-restauracion.sh` desde cero, contra su propio principio de «lo que existe y funciona se conserva» (`plan.md:81-82`).
   **Corrección:** conservar `respaldo_real.sh` y hacer solo el mínimo:
   - ajustar las líneas que imprime al formato común: `filas_antes` pasa a `seeded_rows=1` y `tablas_tras_borrado` a `tables_after_drop=0`; añadir `restored_files=1 (files)`.
   - si el catálogo común exige la ruta `tests/ensayo-restauracion.sh`, crearla como un envoltorio de una línea que haga `exec` del e2e.

   Los comandos de verificación de `plan.md:160-162` deben apuntar a esa ruta. El `grep -c "scripts/(backup|check_backup|restore)\.py" >= 3` también lo cumple `respaldo_real.sh` (`:128,130,141`).

5. **Tarea 2: el requisito de TLS no es aplicable y puede romper el ensayo.** El plan pide CA y certificado con `openssl` «si el kit exige verify-full» (`plan.md:149-151`). `DB_SSLMODE` no aparece en `scripts/*.py`; solo es el valor por defecto del compose. El e2e real usa `DB_SSLMODE=disable` sin problema (`respaldo_real.sh:80`).
   **Corrección:** declarar explícitamente que el ensayo de este kit no usa TLS, y por qué.

6. **Tarea 2: el ensayo nuevo no siembra el volumen `redis_data`.** El plan pide «1 archivo por volumen respaldado». `restore.py` exige `/files` y `/redis-data` vacíos (líneas 46-56). Redis reescribe su volumen al detenerse (`respaldo_real.sh:134-138`), así que un archivo sembrado en `redis_data` no vuelve tal cual y el criterio `restored_files=<n>` falla o se vuelve frágil.
   **Corrección:** fijar `restored_files=1 (files)` y documentar en la cabecera que `redis_data` se respalda pero no se compara archivo a archivo.

7. **Tarea 3: el catálogo ya tiene esas claves con otros nombres, y lo pedido crea duplicados.**
   - `despliegue.estado`, `url`, `verificado_el` y `evidencia` ya existen (`catalogo.yaml:60-69`). Añadir `verificado:` duplica la información.
   - `respaldo.prueba_real` y `ultima_prueba` (`:77-78`) son el equivalente de `ensayo` y `ensayo_resultado`.
   - Las licencias del software y sus componentes ya están (`:12-17`).
   - El test añadido usa `grep -qE 'licencia'`, `'estado:'` y `'url:'`, que ya pasan antes de cambiar nada, así que no hay fase roja. Solo `ensayo_resultado:` aportaría algo.

   **Corrección:** como mucho, añadir `ensayo:` y `ensayo_resultado:` bajo `respaldo` con las líneas reales del punto 4 y actualizar `ultima_prueba`. No tocar `despliegue`. Cualquier ruta nueva que cite el catálogo debe existir, porque `deploy.bats:47-51` lo comprueba.

8. **Tarea 4: no hay nada que hacer.** `ci.yml` ya tiene:
   - `permissions: contents: read` (`:8-9`);
   - gitleaks 8.18.4 (`:29,101`);
   - `bats tests/` (`:98`), que incluye el render de `deploy/compose.yaml` vía `deploy.bats:62-70`.

   Lo único que falta es shellcheck y `bash -n` sobre `tests/*.sh`, y `tests/e2e/*.sh`. El paso actual solo recorre `scripts/` (`:83-85`).
   **Corrección:** limitar la tarea a extender ese `find` a `tests -name '*.sh'`, o declararla vacía.

9. **`VALIDACION.txt` queda indefinido.** No existe. El plan dice «si existe, actualizar» (`plan.md:142-143`), pero el resumen del contexto lo da como objetivo.
   **Corrección:** decidir y decirlo: crearlo con fecha, comando y salida real del ensayo, o sacarlo del alcance.

10. **Diagnóstico y base inexactos.** Dice «Base de la rama: `hefesto/develop`», pero el worktree está en `feature/integracion-ensayo-6dic` sobre el merge del PR #8. El diagnóstico omite que `deploy.bats`, `respaldo_real.sh` y la entrada de catálogo ya cumplen casi todo el criterio de cierre (`plan.md:80`).
    **Corrección:** rehacer el diagnóstico sobre el HEAD real con archivo:línea, y replantear el plan como «verificar y ajustar», no «crear».

11. **Seguridad: correcto, con un matiz.** El plan no introduce riesgos de inyección, SSRF ni secretos. El ensayo genera claves con `openssl rand` y no las imprime (`respaldo_real.sh:70-90`).
    **Corrección:** exigir que cualquier ensayo adaptado mantenga `umask 077` y `unset` de las claves, como hace el actual (`:71,119`), y que la ruta de respaldos temporal se borre en el `trap`.

No pude ejecutar `git` ni comprobar que `red-team-fuzzer`, `universal-pattern-detector`, `gitleaks`, `shellcheck`, `bats` y `age-keygen` estén en el PATH; el plan da por hecho que lo están. `carga-segura` y la plantilla `_integracion-5dic/ensayo_restauracion.sh` sí existen.

CRITICA: OBJECIONES
