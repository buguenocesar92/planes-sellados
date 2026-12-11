1. `roles/hermes-retiro/README.md:18-54`: el inventario omite `/usr/local/libexec`, creado por `roles/islas-hermes/tasks/contencion.yml:93-99`, y las dependencias instaladas por `herramientas.yml:10-14`. Añadirlas con evidencia y documentar cuáles se conservan por ser compartidas.

2. `roles/hermes-retiro/tasks/preflight.yml:122-158`: el preflight puede borrar `claude`, `gh` o `managed-settings.json` aunque un proceso invocado vía `PATH`, o una unidad ubicada en `/run/systemd/system`, `/usr/local/lib/systemd/system` o mediante symlink, los use. Inspeccionar el ejecutable real de cada PID y todas las rutas de unidades de systemd; conservar los artefactos ante cualquier duda. Añadir tests para esos casos.

3. `roles/hermes-retiro/tasks/detener.yml:15`: `failed_when: false` oculta fallos al detener o deshabilitar unidades. Puede continuar borrando archivos dejando servicios habilitados o symlinks residuales. Hacer fatal cualquier error salvo “unidad inexistente” y verificar explícitamente `stopped` y `disabled` antes de borrar.

4. `roles/hermes-retiro/vars/main.yml:5-10` y `roles/hermes-retiro/tasks/respaldar.yml:46-74`: el endpoint de restic se toma de variables sobrescribibles sin aplicar la validación estricta del rol `respaldos`; un valor como `http://127.0.0.1/...` permitiría SSRF o exfiltración durante el respaldo. Validar endpoint, bucket, región y prefijo con las mismas reglas de `roles/respaldos/tasks/validar.yml`, preferiblemente usando la configuración instalada en `/etc/respaldos`; añadir un test con endpoint no permitido.

5. [REPETIDO] `tests/hermes-retiro.bats:286-319`: solo se prueba que el playbook rechaza confirmación o inventario incorrectos; no se prueba que el caso correcto (`inventario/produccion.yml` + confirmación) atraviese la salvaguarda. Añadir una prueba positiva segura en `--check` que alcance el rol y confirme que `inventory_file` se compara correctamente.

VEREDICTO: CAMBIOS
1. `roles/hermes-retiro/README.md:18-54`: el inventario omite `/usr/local/libexec`, creado por `roles/islas-hermes/tasks/contencion.yml:93-99`, y las dependencias instaladas por `herramientas.yml:10-14`. Añadirlas con evidencia y documentar cuáles se conservan por ser compartidas.

2. `roles/hermes-retiro/tasks/preflight.yml:122-158`: el preflight puede borrar `claude`, `gh` o `managed-settings.json` aunque un proceso invocado vía `PATH`, o una unidad ubicada en `/run/systemd/system`, `/usr/local/lib/systemd/system` o mediante symlink, los use. Inspeccionar el ejecutable real de cada PID y todas las rutas de unidades de systemd; conservar los artefactos ante cualquier duda. Añadir tests para esos casos.

3. `roles/hermes-retiro/tasks/detener.yml:15`: `failed_when: false` oculta fallos al detener o deshabilitar unidades. Puede continuar borrando archivos dejando servicios habilitados o symlinks residuales. Hacer fatal cualquier error salvo “unidad inexistente” y verificar explícitamente `stopped` y `disabled` antes de borrar.

4. `roles/hermes-retiro/vars/main.yml:5-10` y `roles/hermes-retiro/tasks/respaldar.yml:46-74`: el endpoint de restic se toma de variables sobrescribibles sin aplicar la validación estricta del rol `respaldos`; un valor como `http://127.0.0.1/...` permitiría SSRF o exfiltración durante el respaldo. Validar endpoint, bucket, región y prefijo con las mismas reglas de `roles/respaldos/tasks/validar.yml`, preferiblemente usando la configuración instalada en `/etc/respaldos`; añadir un test con endpoint no permitido.

5. [REPETIDO] `tests/hermes-retiro.bats:286-319`: solo se prueba que el playbook rechaza confirmación o inventario incorrectos; no se prueba que el caso correcto (`inventario/produccion.yml` + confirmación) atraviese la salvaguarda. Añadir una prueba positiva segura en `--check` que alcance el rol y confirme que `inventory_file` se compara correctamente.

VEREDICTO: CAMBIOS
