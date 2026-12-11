Revisé el plan contra el código real: `tests/ensayo-restauracion.sh`, `scripts/{backup,restore,respaldo_contrato,kit_entorno}.py`, `scripts/setup.sh`, `ops/preflight.sh`, `compose.yaml`, `tests/compose.ensayo.yaml`, el `Caddyfile`, `verificar.sh` y el `reporte.md` y `bloqueo.md` de r2. Encontré cuatro objeciones.

**Lo que se sostiene:**
- **Esquema y SQL:** coinciden con lo medido en r2 (`reporte.md:83-323`). Todas las columnas NOT NULL tienen valor y los largos de cadena caben.
- **DV del receptor:** el `K` es el dígito verificador correcto de 19777777.
- **Mensajes que el plan busca con `grep`:** `==> Listo: LibreDTE Slim` existe (`setup.sh:90`).
- **Auditoría:** `"operacion": "restore"` coincide con `json.dumps` en `respaldo_contrato.py:359`. Además `backup.py:241` escribe `"backup"` en el mismo log, así que esa comprobación sí distingue la restauración del respaldo.
- **Paso 6:** `setup` corre como root (`compose.yaml:188`), así que puede escribir la marca encima del logo después del `chown` de `restore.py:250-252`.
- **Seguridad:** el `cat` del log del setup no expone secretos (`preflight.sh:30` y `setup.sh:63` solo imprimen nombres).

## Objeciones

1. **Los números de línea dejan de valer en cuanto se aplica el paso 1, y el paso 1b borraría la línea equivocada.** El paso 1 mete tres líneas después de `:38` (comentario, `RUT_RECEPTOR=19777777`, `DV_RECEPTOR=K`). Con eso, la línea 40 pasa a ser `RUT_RECEPTOR=19777777`, y el 1b dice «borrar la línea 40». Además, la comprobación previa del 1b («`grep -n FALLO` solo da las líneas 40 y 43») daría 43 y 46, y el constructor pararía con un `bloqueo.md` falso. Lo mismo pasa con `:137`, `:192`, `:197`, `:202`, `:208-213`, `:223-224`, `:268-279`.
   **Corrección:** añadir en «Reglas para el constructor»: «Los números de línea son los del HEAD `f39c668` antes de editar. Cada cambio se ubica por su contenido citado, no por número.» Y cambiar la comprobación del 1b por: «`grep -n FALLO tests/ensayo-restauracion.sh` da exactamente dos líneas, `FALLO=0` y la de `die(){ … FALLO=1; exit 1; }`».

2. **El setup puede arrancar antes que sus dependencias, y ahora eso tumba el ensayo real.** La línea `:200` hace `up -d db valkey libredte-lib-core-api` sin `--wait`. Con `--no-deps` (`:202`), compose no espera las condiciones `service_healthy` de `compose.yaml:190-196`. Entonces `migrate`, o sobre todo `manage.py seed`, que llama al core API (healthcheck con `start_period 10s` en `compose.yaml:170-175`), puede correr con la base o la API todavía sin estar listas. Pasó en r2 por suerte de tiempos. Ahora la comprobación de `Listo` del paso 2 lo vuelve una caída dura, y como el constructor no puede improvisar, terminaría en `bloqueo.md`.
   **Corrección:** en el paso 2, cambiar también `:200-201` por `compose "$PROY_ORIGEN" up -d --wait db valkey libredte-lib-core-api >/dev/null 2>&1 \` (el `|| die …` queda igual).

3. **El paso 1 afirma algo falso: `limpiar` no borra «solo lo de esta corrida».** `limpiar` hace `rm -r "$RAIZ/logs"` (`:185`), que borra el directorio entero. La guarda del 1c solo mira `logs/restore-audit.log`. Si `logs/` existe con otros archivos (está en `.gitignore:22`, así que un operador puede usarlo), con el `trap` puesto antes se borran en cuanto falle cualquier paso, incluso `preparar_red`.
   **Corrección:** en el paso 1c, cambiar la condición por `if [ -e "$RAIZ/logs" ] || [ -e "$RAIZ/restore-report.json" ]; then die "quedan logs/ o restore-report.json de otra corrida: borrarlos y volver a lanzarlo"; fi`. La prueba de la guarda (verificación, línea 223) sigue sirviendo tal cual, porque crea `logs/`.

4. **En la Tarea 2, el `rm -f` en `~/.cache` puede chocar con el hook igual que en r2.** En r2 el arnés rechazó `rm -rf ~/.cache/hefesto-libredte-ensayos/ensayo` (`libredte-kit-r2/bloqueo.md:36-40`). La regla general de «si un hook bloquea, parar y escribir `bloqueo.md`» dejaría la Tarea 2 y la final sin correr por un borrado que no importa.
   **Corrección:** en la Tarea 2, paso 1, añadir: «Si el arnés rechaza el `rm -f` de los tres scripts, no es un bloqueo: se anota en `.superpowers/minimax/libredte-kit-r3/reporte.md` (rutas y salida) y se sigue con la tarea final.»

Fuera del alcance de r3, sin objeción: el `DV_SINTETICO=6` de `:38` no es el dígito verificador de 19666666 (sería 4). La base no lo valida y el plan no lo toca.

CRITICA: OBJECIONES
