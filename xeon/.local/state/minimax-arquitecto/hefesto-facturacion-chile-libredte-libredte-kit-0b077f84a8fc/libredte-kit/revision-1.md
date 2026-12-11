Hay problemas. Ninguno es una vulnerabilidad grave, pero tres tests pasan aunque el comportamiento esté roto y falta evidencia que el plan exige.

**Lo que está bien:**
- **Tarea 1:** CRLF→LF, `.gitattributes`, `FORWARDED_ALLOW_IPS` en loopback y el commit fijado del Core API.
- **Tarea 2:** `deploy/` con `cmp`, `.env.example` solo con nombres, `DB_SSLMODE`/`PGSSLMODE` declarados y el preflight con `PGHOSTADDR` por encima de `PGHOST`.
- **Tarea 3:** no hay respaldo sin receptor age; la firma se verifica antes de escribir; la extracción usa `O_EXCL|O_NOFOLLOW` con `dir_fd`; un destino ocupado sale con 5.
- **Tarea 5:** el ensayo real terminó en `[ensayo] OK`.
- Ni `red-team-fuzzer` ni semgrep dan hallazgos altos o medios.

**CAMBIOS**

1. **`tests/Dev/backup_restore.bats:96-101` — el test del RUT pasa siempre.** Ningún paso del test escribe `logs/restore-audit.log` ni `restore-report.json`. `grep` sobre archivos que no existen sale con 2, y `[ "$status" -ne 0 ]` lo da por bueno.
   - **Corrección:** en un sandbox (`HEFESTO_KIT_ROOT="$TMP/kit"`), generar los dos archivos llamando a `respaldo_contrato.auditar(...)` y `escribir_informe(...)` con los mismos campos que usa `restore.py:336-340`, y con un respaldo de origen que contenga el RUT de prueba en sus datos.
   - Después: `[ -f "$TMP/kit/logs/restore-audit.log" ]`, `[ -f "$TMP/kit/restore-report.json" ]` y `run grep -rF '19666666' ...; [ "$status" -eq 1 ]`.

2. **`tests/ensayo-restauracion.sh:276` — el mismo defecto en el ensayo real.** `grep -qF ... 2>/dev/null` con los archivos ausentes no entra al `if`, y el paso 9 se da por cumplido.
   - **Corrección:** antes del `grep`, `[ -f "$RAIZ/logs/restore-audit.log" ] || die "falta el log de auditoria"` y lo mismo para `restore-report.json`.

3. **`tests/ensayo-restauracion.sh:268-273` — el paso 7 del plan pide "código 5 y nada sobrescrito".** Solo se comprueba el código.
   - **Corrección:** después de `RC=5`, repetir la consulta de la línea 253 y la lectura de media de las líneas 258-260, y hacer `die` si el RUT o el fichero ya no están.

4. **`tests/ensayo-restauracion.sh:206-213` — el plan (Tarea 5, paso 2) pide meter "un contribuyente con RUT y un DTE".** No se inserta ningún DTE.
   - **Corrección:** insertar un DTE sintético asociado al contribuyente y comprobar en el paso 7 que vuelve (contar sus filas en el destino).

5. **`tests/Dev/coolify-check.bats:18-45` — los dos tests no prueban que el checker llame al verificador.**
   - `[ "$status" -ne 0 ]` también pasa si el checker cae antes: el render de `docker compose` en un tmp sin `ops/` ni repo git, o si falta `jq`.
   - El criterio de aceptación 4 de la Tarea 2 pide además que el código de salida se propague.
   - **Corrección en el verificador simulado:** que escriba una marca (`printf '#!/bin/sh\ntouch "$MARCA"\nexit 3\n'`).
   - **Corrección en el test:** comprobar `[ -f "$MARCA" ]` y el código exacto. Con el `exit 1` actual de `scripts/coolify-check.sh:194-196` sería `[ "$status" -eq 1 ]`; si se cumple el criterio literal, propagar `rc` y esperar 3.

6. **Faltan evidencias en `verificacion.txt` — Tarea 3.** El comando del plan incluye `python3 -m py_compile scripts/backup.py scripts/restore.py scripts/check_backup.py scripts/respaldo_contrato.py scripts/respaldo_firma.py scripts/kit_entorno.py`, y no aparece en ninguna corrida.
   - **Corrección:** correr el comando completo de la Tarea 3 con `verificar.sh <slug> 3`.

7. **Faltan evidencias en `verificacion.txt` — Tarea 5, criterio 2.** `catalogo.yaml:66-82` afirma "el panel responde 0 aplicaciones", pero en `verificacion.txt` no hay ninguna ejecución de `scripts/estado-coolify.sh`.
   - **Corrección:** registrar la consulta de solo lectura con `verificar.sh <slug> 5 'bash scripts/estado-coolify.sh ...'`, sin token en argv ni en la salida.

8. **Faltan evidencias en `verificacion.txt` — Tarea 1, criterio 2.** El log de `setup` con `==> Listo: LibreDTE Slim` y código 0 no está.
   - **Corrección:** registrarlo con un proyecto `libredte-ensayo-*`.

9. **Las guardas no coinciden con el plan.** El plan sella estos sha256:
   - `tls_destino.sh`: `07a15f5c…`
   - `verificar_base_de_datos.sh`: `c6ce7048…`
   - `estado-coolify.sh`: `aef98d29…`

   El commit `0a660f9` los cambia a `c075b94c…`, `64e11e5d…` y `46dbfa08…`, y `tests/Dev/deploy.bats:80-87` fija los nuevos. No puedo comprobar que esos sean los canónicos vigentes de los kits hermanos: están fuera de mi alcance de lectura.
   - **Corrección:** registrar en `verificacion.txt` el `sha256sum` de los tres archivos fuente que nombra el plan (`hefesto-boveda-vaultwarden-sqlite/scripts/tls_destino.sh`, `…/verificar_base_de_datos.sh`, `hefesto-traducciones-libretranslate/scripts/estado-coolify.sh`) y comprobar que coinciden con los nuevos hashes.
   - Si no coinciden, volver a copiarlos byte a byte desde esas rutas.

VEREDICTO: CAMBIOS
