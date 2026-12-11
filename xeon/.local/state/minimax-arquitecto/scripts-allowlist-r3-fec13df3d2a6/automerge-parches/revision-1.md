Ya revisé todo. Comparé el plan sellado (las 4 tareas y la verificación final) con el código y los tests del diff, y contrasté verificacion.txt con lo que el plan espera. No encontré nada que haya que cambiar.

**Verificaciones**
- Las cuatro tareas registraron primero sus tests en rojo, con la cantidad de fallos que pide el plan: 4 de 5, 7 de 7, 5 de 5 y 8 de 8. En la tarea 1, el único test que pasa en rojo es la guarda «el parche sigue fusionándose», como el plan anticipaba.
- Después la suite completa queda en verde en cada tarea: 175, 182, 187 y 196 ok, todas con `exit=0`.
- La verificación final da `1..196`, con shellcheck limpio y los dos escáneres en 0 ALTO y 0 MEDIO.
- Los números coinciden con los tests del diff: los cuatro archivos nuevos son idénticos a los del plan y el agregado a `test-instalar-cve-merge-gate.bats` también.

**Código contra la referencia del plan**
Lo transcrito coincide con el código de referencia del plan:
- **Tarea 1:** el corte a solo parches en `cmg_pr_elegible`, la nueva `cmg_estado_ci` que también mira los estados de commit, el filtro por `status` en `stubs-cmg/gh` y el helper `fx_status`.
- **Tarea 2:** los cambios en `CMG_JQ_MANIFIESTO`, `CMG_JQ_LOCK_COMPOSER` y `CMG_JQ_LOCK_NPM`, el argumento opcional de `cmg_json_acotado` y la nueva `cmg_cambios_lock` con sus dos programas jq.
- **Tarea 3:**
  - Funciones nuevas: `cmg_commits_de`, `cmg_cambio_acotado`, `cmg_rutas_pr` y `cmg_pr_elegible_dependabot`.
  - Las constantes `CMG_DEPENDABOT_*` están fijas en el archivo.
  - `cmg_contenido_acotado_en` procesa los lockfiles antes que los manifiestos y comprueba `cmg_manifiestos_con_lock` al principio.
- **Tarea 4:** la segunda búsqueda en `cmg_candidatos`, la validación de `CMG_AVISOS_DIA` y `CMG_DEPENDABOT`, la nueva `cmg_avisar_revision` conectada solo en el caso rc 3 de `cmg_corrida`, y la línea `Description=` del instalador.

**Seguridad**
- Las identidades de dependabot no salen del entorno ni del PR.
- La firma tiene que estar verificada (`verification.verified == true`).
- La rama tiene que ser `dependabot/composer` o `dependabot/npm_and_yarn`, el PR va hacia `develop` y se rechazan los forks.
- El título y el cuerpo del PR no deciden nada: los paquetes salen del lockfile.
- Cada paquete se contrasta con su tag, con Packagist o npm y con la referencia fijada, y cualquier otro cambio del lock o del manifiesto se rechaza.
- Los hosts no cambian. No vi nada nuevo de inyección, IDOR, SSRF ni secretos en el código.

**Alcance**
Solo cambian `ci-xeon/cve-merge-gate`, la línea 56 de `ci-xeon/instalar-cve-merge-gate.sh`, `ci-xeon/tests/**` y los archivos de `.superpowers/`. `despachador.sh`, `merge-gated.sh` y `deploy-lock.sh` quedan intactos. No hay `Co-Authored-By` ni atribución a IA, ni push ni cambios de timers o systemd.

**Detalle menor, sin bloqueo**
El mensaje del commit `009f178` dice «los estados de commit now paraban la fusión»; debería decir «no paraban». Es solo el texto del commit y el código está bien. Arreglarlo implicaría reescribir el historial, así que lo dejo a tu criterio.

VEREDICTO: APROBADO
