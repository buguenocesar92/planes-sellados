Revisé el plan sellado, el diff completo desde `76e73e3`, el log, el estado del árbol y `verificacion.txt` (versión recortada). Lo apruebo: las tres tareas y la final están hechas según el plan y no hay cambios fuera de alcance.

**Tarea 1** (commit `e7e1b16`)
- El commit trae exactamente las 9 rutas del plan y el mensaje es el literal pedido.
- `.gitignore` solo añade `__pycache__/` y `*.pyc`, y no quita ninguna línea.
- `certs/respaldo-firma.pub` sigue siendo un marcador sin clave: tiene 30 líneas, ya no menciona `genpkey`, remite a `certs/README.md` y no contiene material privado. Las dos comprobaciones y el `wc -l` salieron con exit 0.
- El rojo de `CONTRATO-RESPALDO` quedó registrado antes de cambiar la referencia (exit 1, citaba `scripts/respaldo_firma.py:28` y `tests/firma_permisos.bats:4`). Después de la edición la búsqueda sale vacía (exit 0).
- En `tests/firma_permisos.bats:1479-1493`:
  - El caso 4 se registró en rojo antes de editar.
  - El caso 5 coincide literalmente con el fixture del plan. Su aserción sobre «clave publica fijada esta vacia» es la que separa este código 5 del que sale cuando falta el almacén. El control quedó registrado con exit 0 y muestra el mensaje del almacén, no el de la clave.
  - `bats` da 5 de 5 ok.
- `tests/contrato_respaldo.sh` termina con la línea `OK: respaldo cifrado con age…` (rc=0). Cubre los diez pasos: sin receptor (código 5), cabecera age, firma, restauración idéntica, artefacto alterado, respaldo sin firma, destino ocupado (código 5) y symlink.

**Tarea 2** (commit `ee3ce33`)
- `tests/catalogo.bats` se registró en rojo (exit 1) con 10 casos fallando: los 9 marcados ROJO y además «la clave publica pendiente», que da `not ok` como exige el plan. Luego pasó a verde 13 de 13.
- El archivo respeta la regla de escritura: no hay `! cmd` ni `a && b` dentro de los tests.
- `catalogo.yaml`:
  - Tiene `id`, `categoria`, `spdx: MIT`, `version: latest` y el bloque `firma`/`ensayo` literal.
  - `respaldo.que`, `recipe.orden` y `deploy/README.md` ya no mencionan SOPS.
  - En `pendientes` están los dos ítems nuevos, y `datos_personales` cita la Ley 21.719.
  - `coolify.verificado` solo lleva la fecha, el número de aplicaciones y el código, sin uuid, fqdn ni URLs.
  - `drive.scope`, `estado` y `url: null` no se tocaron.
- `deploy/README.md:203` contiene la frase literal sobre la variable de override. No nombra `RESPALDO_FIRMA_CLAVE_PUBLICA`, no copia `genpkey` y cita `certs/README.md`. `scope_y_secretos.bats` sigue 4 de 4.

**Tarea 3** (commit `4c83bbe`)
- El rojo quedó registrado antes de editar.
- `ci.yml:38` instala `age bats python3-yaml`, y `ci.yml:67-68` corre las cuatro suites con el nombre de paso pedido.
- Se mantienen `contents: read` y `persist-credentials: false`. No hay `pull_request_target` ni secretos.
- `actionlint` dio exit 0, y todos los tests que cita el CI existen.

**Tarea final**
- Los nueve comandos salieron con exit 0: `cmp`, las 4 suites `bats` (28 de 28), el contrato de respaldo, `py_compile`, `shellcheck` y `gitleaks` (sin fugas).
- Los dos escáneres no encontraron nada ALTO ni MEDIO: `red-team-fuzzer` reportó 0 hallazgos y `universal-pattern-detector` solo 3 BAJO, por métodos largos o complejos.
- El árbol quedó limpio, y `status.txt` lo confirma.

**Seguridad.** No hay inyección: los subprocesos se lanzan con listas de argumentos y sin shell. Tampoco hay SSRF ni secretos en el código, y el CI no tiene permisos de más.

**Observaciones que no bloquean** (quedan fuera del alcance de este plan, que solo pedía commitear el trabajo ya verificado; las dejo para una ronda posterior):
- **Carrera en `scripts/restore.py:1095-1108`.** Después de `check_backup()`, el script vuelve a leer `manifest.json` desde el directorio escribible y compara el artefacto contra esos digests, que no están firmados. Quien pueda escribir en el directorio de respaldo justo en ese intervalo podría cambiar el manifiesto y el artefacto a la vez. La corrección sería usar los digests de la envoltura firmada que devuelve `respaldo_firma.con_firma`, y no los del manifiesto releído.
- **Ayuda de un subcomando que no existe.** La docstring de `scripts/respaldo_firma.py:244-245` del archivo (líneas 874-875 del diff) remite a `python3 scripts/respaldo_firma.py firmar …`, pero el archivo no tiene `__main__`. Se suma a la deuda de la copia de flota, igual que la anulación de la clave pública (`respaldo_firma.py:81-83`), que el plan ya da por documentada.

VEREDICTO: APROBADO
