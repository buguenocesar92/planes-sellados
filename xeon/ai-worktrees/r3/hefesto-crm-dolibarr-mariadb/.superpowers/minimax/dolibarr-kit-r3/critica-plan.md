# Crítica del plan `dolibarr-kit-r3`

Contrasté el plan con el código del worktree. Casi todo está bien anclado:

- **Tarea 1:** el diagnóstico del ensayo es exacto. Sin variables de firma, `almacen()` aborta con 5 (`scripts/respaldo_firma.py:196-203`) desde `ejecutar_check` → `con_firma` (`scripts/respaldo_contrato.py:369`). Además `preparar_kit` no copia `certs/` (`tests/ensayo_restauracion_real.sh:93-97`), así que exportar `RESPALDO_FIRMA_CLAVE_PUBLICA` es imprescindible, y el plan lo hace. El mensaje que busca el `grep` existe en `scripts/restore.py:156` y sale por stderr en `:233`.
- **Tarea 2:** son exactamente 4 coincidencias del patrón `respaldo_firma\.py (firmar|verificar)`: `docs/CONTRATO-RESPALDO.md:186`, `scripts/respaldo_firma.py:236` y `scripts/respaldo_firma_cli.py:90,92`. El patrón no atrapa `respaldo_firma_cli.py`.
- **Tarea 3:** `tests/backup_restore.bats` tiene hoy 26 casos, con los dos nuevos quedan 28. La equivalencia del aviso es correcta: `escribir_manifiesto` llama a `firmar_y_guardar` sin `ruta_llave` (`scripts/respaldo_contrato.py:285`). Las anclas de inserción coinciden: `deploy/README.md:98-102`, `README.md:56` y `docs/RESPALDO-TRASPASO.md:13-21`. `catalogo.yaml` no nombra hoy `certs/respaldo-firma.pub`, así que ese test empieza en rojo de verdad.
- **Tarea 4:** el rojo es real (`certs/respaldo-firma.pub:11-12`).
- **Tarea 5:** al compactar espacios sí se detecta la frase vieja partida entre `docs/CONTRATO-RESPALDO.md:108-109`. El texto nuevo de `.gitleaks.toml` no contiene «La lista se declara en forma de mapa».
- **Tarea 6:** `.superpowers/` está ignorado (`.gitignore:8`), así que la comprobación de `git status` vacío es viable. `tests/` solo tiene `.bats` y el `.sh` del ensayo.

## Objeciones

1. **(Seguridad, Tarea 3 pasos 1 y 2) El aviso y el texto nuevo empujan a poner la clave privada en el VPS.**
   - El aviso de `backup.py` dice «firmarlo ahora, antes de copiarlo fuera del VPS, con `python3 scripts/respaldo_firma_cli.py firmar <manifest.json>`». Quien lo lea en el VPS va a correr el CLI ahí.
   - Pero el CLI exige la clave privada (`RESPALDO_FIRMA_LLAVE` o `--llave`) y sin ella sale con 5 (`scripts/respaldo_firma_cli.py:65-68`). Para obedecer el aviso, el operador tiene que copiar la privada al servidor de respaldo.
   - Eso contradice el diseño: la privada va «nunca en el servidor de respaldo» (`certs/respaldo-firma.pub:9`) y vive «fuera del almacenamiento de respaldo» (`scripts/respaldo_firma.py:18-19`, `docs/CONTRATO-RESPALDO.md:157-160`).
   - El párrafo de las tres inserciones tiene el mismo problema: llama «offline» a la firma pero la sitúa «antes de copiarlo fuera del VPS». Tampoco dice que la envoltura firmada tiene que terminar en el `RESPALDO_FIRMA_DIR` del host que restaura.

   **Corrección exacta:**
   - Nuevo texto literal del aviso de `backup.py`:
     `AVISO: respaldo SIN FIRMA: no se restaura hasta firmarlo. Llevar solo manifest.json a la maquina offline del operador (la clave privada nunca va al VPS), firmar con python3 scripts/respaldo_firma_cli.py firmar <manifest.json> --salida <dir> y depositar la envoltura en el almacen RESPALDO_FIRMA_DIR`
   - Nueva frase de firma para el párrafo de `deploy/README.md` y `README.md` y para el paso 3 de `docs/RESPALDO-TRASPASO.md`:
     «La firma offline se hace en la máquina del operador, nunca en el VPS (la clave privada no sale de allí): al terminar el respaldo se lleva solo `manifest.json`, se firma con `python3 scripts/respaldo_firma_cli.py firmar <manifest.json> --salida <dir>` y la envoltura se deposita en el almacén `RESPALDO_FIRMA_DIR` del host que restaura; nunca al momento de restaurar.»
   - Con este texto los tests de aceptación ya escritos siguen valiendo, porque las cadenas que exigen se mantienen: `respaldo SIN FIRMA`, `respaldo_firma_cli.py firmar` y `nunca al momento de restaurar`.
   - Añadir en «Fuera de alcance» que `docs/CONTRATO-RESPALDO.md:179-182` («el servidor tiene la clave») contradice `certs/respaldo-firma.pub:9`. Queda para la campaña, pero con la contradicción declarada en vez de oculta.

CRITICA: OBJECIONES
