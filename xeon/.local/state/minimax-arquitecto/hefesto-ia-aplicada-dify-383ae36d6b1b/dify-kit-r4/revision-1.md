Revisé la ronda 1 de `dify-kit-r4` contra el plan sellado. El trabajo cumple el plan: no hay cambios pendientes.

**Diff contra `eb9e1d2`**
- **`scripts/respaldo_firma.py`**: son exactamente las 13 líneas añadidas y 1 quitada que el plan describe.
  - Las constantes están en `:51-52`.
  - Los cuatro `os.chmod(..., PERMISO_TEMPORAL)` están en `:132`, `:151`, `:153` y `:155`.
  - El argumento de modo de `os.open` pasa de `0o444` a `PERMISO_ENVOLTURA`, y se añadieron el comentario y el `os.fchmod` (`:226-230`).
  - No hay otras líneas ni cambio de modo del archivo.
- **`tests/firma_permisos.bats`**: es el archivo nuevo con los 4 tests. El test 4 (`:173-182`) es idéntico al del plan y prueba el comportamiento real: importa el módulo, guarda la envoltura con `umask 077` y comprueba `st_mode`. No se limita a buscar texto en el código.
- **`.github/workflows/ci.yml`**: el único cambio es `@0.28.0` → `@v0.36.0`, que llega por el merge de `origin/develop`. MiniMax no editó el archivo a mano.
- **Commits** (`e9f4ecb` y el merge `186ddf4`): llevan los mensajes literales del plan. El merge es `--no-ff` con padres `e9f4ecb` y `b150381`.
- El árbol de trabajo queda limpio y no hay nada fuera de alcance.

**Evidencia en `verificacion.txt`, contrastada con el diff**
- **Tarea 0**:
  - La base es la esperada y no quedaban restos del ensayo, ni antes ni después.
  - `SIN_SOLAPE`: la red del ensayo no choca con las rutas del host.
  - Los pasos 3 y 4 terminan con `ENSAYO_RC=0` y ambos imprimen la línea «clave de prueba». Según la regla del plan, se sigue sin `ensayo-previo.md`.
- **Tarea 1**:
  - `AJENO_ESPERADO` sale con numstat `13 1`, que coincide con el diff.
  - `grep -c` da 1.
  - El rojo es válido: `1..1`, la línea exacta `# la envoltura quedo en 0o400…` y `exit=1`.
  - El verde da `1..4` y `1..96`, y los únicos skips son 20, 48 y 51, los ya conocidos.
- **Tarea 2**: la precondición imprime `develop-esperado`. La verificación sale 0, con `@v0.36.0` presente y sin `@0.28.0`.
- **Tarea final**: bats, `py_compile`, red-team-fuzzer, el detector (solo 5 hallazgos BAJO en `respaldo_contrato.py`, que el plan no toca), gitleaks y el árbol limpio salen todos 0.
  - El ruff del plan (paso 3) salió 1 con 5 hallazgos (EXE001, BLE001 ×2, PLW1510 ×2). Los 5 caen en líneas que el diff no toca y el modo del archivo no cambió, así que confirmo que ya estaban en la base.
  - Ese fallo viene del propio comando del plan, que hereda reglas extra del ruff del host. Quedó resuelto por el arquitecto en `bloqueo-resuelto-20261210.md` y `compuerta-apagada-20261210.md`, con un sustituto registrado (`--isolated --select E4,E7,E9,F`) que sale 0.

**Seguridad**: no hay secretos, inyección, SSRF ni IDOR en lo cambiado. El ensayo usó un `HOME` temporal sin las variables `RESPALDO_FIRMA_LLAVE` ni `RESPALDO_FIRMA_CLAVE_PUBLICA`. Un riesgo ya anotado como fuera de alcance va al informe: en `scripts/respaldo_firma.py:224-236`, si `os.fchmod` falla, queda una envoltura vacía y el descriptor sin cerrar.

**Para el informe, sin bloquear**:
- Los 5 hallazgos de ruff que ya estaban en la base.
- La acción de Trivy sigue en una etiqueta mutable: antes del push hay que comprobar el SHA, como dice `## Publicación`.
- El test 48 (el ensayo real con PostgreSQL) sale en skip, así que cuenta como «no ejecutado», no como verde.

VEREDICTO: APROBADO
