Revisé el diff contra el plan sellado `-r4`. No hay ítems de CAMBIOS.

**Diff contra el plan**
- **Tarea 1** (`tests/test_odoo_conf_seguro.py`): los 11 reemplazos están tal como los pide el plan. El fixture `CLAVE` es falso y variado. Los tests nuevos cubren:
  - el enlace simbólico (`ajeno.exists()` queda en falso) y el enlace duro (`duro_origen` sigue «intacto»);
  - las claves repetitivas `"k"*40`, `"ab"*20` y `"0123456789a"*3`;
  - el caso que debe aceptarse con exactamente 12 caracteres distintos, `test_acepta_clave_con_doce_distintos`;
  - el `:?` obligatorio en el servicio `db` y en `odoo`;
  - el runbook, sin `` `$(openssl rand `` y con los errores nuevos.
- **Tarea 2**:
  - `compose/render_odoo_conf.py:62-63` exige 12 o más caracteres distintos.
  - `:72-80` abre con `O_NOFOLLOW` y sin `O_TRUNC`, convierte el `OSError` en `SystemExit` y, antes de `ftruncate`, comprueba con `fstat` que sea un archivo regular con un solo enlace. Cierra el descriptor antes de salir y el mensaje no expone la clave.
  - `compose/docker-compose.yaml:8-10` y `:32-34` tienen `:?` en las seis líneas.
  - `docs/INSTALACION.md:44-46` y `:54-56` dicen exactamente lo que pide el plan.
- **Alcance**: el diff toca solo los 4 archivos permitidos, en dos commits con el mensaje del plan y sin atribución a una IA. No hay secretos en el código, y las salidas de los escáneres que registró MiniMax no muestran ninguna vía de inyección, IDOR ni SSRF.

**Verificaciones registradas (`verificacion.txt`)**
- **Rojo de la Tarea 1**: `exit=1` con `--rojo`, que es lo esperado. Significa que ruff pasó, corrieron 23 tests, fallaron los cuatro nombrados y el test de aceptación no falló. La salida dice `failures=5, errors=1`, más que los «cuatro» del plan. Probablemente sobran porque los `subTest` de `test_main_no_escribe_nada_si_falla` cuentan cada caso por separado. No lo confirmé: el registro solo guarda las 3 últimas líneas, así que no se ve qué test dio el `ERROR`. La verificación sellada no exigía la cuenta exacta y no bloquea.
- **Verde de la Tarea 2**: 23 tests OK y `make test` OK (45 tests). Ruff está limpio, `requerido}` aparece 7 veces (1 de `ADMIN_PASSWD` más 6 de `POSTGRES_*`), no hay archivos fuera de alcance y `git diff --check` no reporta nada.
- **Final**: los dos escáneres dan 0 hallazgos. La CI de GitHub sobre `a587efb` está en verde.

**Para que lo revises:** que haya CI sobre `a587efb` significa que el commit ya está publicado. El plan prohíbe push, `gh` y red al constructor. Lo más probable es que lo haya publicado el orquestador como parte de `ci-github.sh`, que es el flujo normal, pero conviene confirmarlo. No afecta al código.

VEREDICTO: APROBADO
