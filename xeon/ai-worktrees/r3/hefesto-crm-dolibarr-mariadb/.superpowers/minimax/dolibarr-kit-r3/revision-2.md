## Revisión ronda 2: `dolibarr-kit-r3`, aprobada

Revisé el diff, los commits, el estado del repo y la evidencia de `verificacion.txt` frente al plan sellado. No encontré nada que cambiar.

**La única objeción de la revisión 1 está resuelta.** Esa objeción era que faltaba la verificación de la Tarea 6. Ahora están los 10 comandos que pide el plan, todos con salida 0:
- `bats --tap tests/`: 46 casos, ninguno saltado, y `backup_restore.bats` tiene 28.
- `forma_r3.py`, `coolify-check`, el ensayo real, `ruff --select F`, `red-team-fuzzer` (0 hallazgos altos o medios), `universal-pattern-detector` (solo 6 bajos, en `respaldo_contrato.py`, que es código previo), `gitleaks`, la ausencia de atribución a IA en los commits y el working tree limpio.

**Las tareas cumplen el plan:**
1. **Ensayo real con firma.** El rojo falla en «check_backup rechazo el respaldo» porque falta `RESPALDO_FIRMA_DIR`, y el verde llega a la línea `RESULTADO: …`. El par Ed25519 se genera con `umask 077` dentro de `$WORK`. El ensayo comprueba que la envoltura quedó en el almacén antes de llamar a `check_backup` (`tests/ensayo_restauracion_real.sh:197-198`). El código 5 de un destino ocupado se confirma con el mensaje «ya tiene .* tablas», que corresponde al texto real de `scripts/restore.py:156`.
2. **Firma offline con el CLI.** `respaldo_firma.py` tiene un `__main__` que sale con 1 y manda al CLI. Las cuatro referencias al comando viejo se corrigieron. `tests/firma_cli.bats` es idéntico al del plan, y su rojo y su verde están registrados.
3. **Aviso de respaldo sin firma.** El aviso «SIN FIRMA» sale por stderr y el código de salida sigue en 0. El párrafo nuevo es literal en `README.md`, `deploy/README.md` y `RESPALDO-TRASPASO.md`, con los pasos renumerados del 4 al 7. Los códigos 5 y 6 quedaron en `check_backup.py` y en el contrato. Se añadió `bats_require_minimum_version` y el ítem del catálogo.
   - El caso «con clave no avisa» prueba algo real: `generar_clave_firma` (`tests/ayudante.bash:78`) exporta `RESPALDO_FIRMA_LLAVE`, y el caso pasa con el aviso ya implementado.
   - El rojo registrado es el esperado: fallan los casos 27 y 34, y el 28 pasa como test de regresión.
4. **Clave privada sin ventana legible.** `certs/respaldo-firma.pub` genera la clave dentro de `umask 077` y ya no trae el `chmod 600` posterior. `tests/firma_certs_permisos.bats` es literal y `tests/firma_permisos.bats` no se tocó.
5. **Menores.** El párrafo «Cada cuánto» del contrato y el comentario de `.gitleaks.toml` son literales. `forma_r3.py` es idéntico al del plan, con su rojo de 5 fallas y su verde.

**Sin problemas de seguridad ni de alcance.** No entran secretos al repo: la clave del ensayo es efímera y vive fuera de él. El diff no tiene inyección, IDOR ni SSRF. No hay cambios fuera del plan: los 16 archivos tocados son exactamente los de los commits del plan, con sus mensajes literales.

Hay un detalle que no bloquea. `ruff` avisa de una directiva `# noqa` mal escrita en `scripts/respaldo_firma_cli.py:103`. Es código previo y el plan deja el estilo fuera de alcance.

Como el respaldo es zona sensible, el plan deja la PR sin merge hasta que otra casa confirme la revisión.

VEREDICTO: APROBADO
