# seguridad-graneros · asterisk-endurecido-r6 (10-dic)

- Estado: APROBADO (Opus). Commit aa4e1650 en ci/asterisk-endurecido-r2 (rama solo CI, nunca se fusiona).
- Causa del rojo de r5 (run 48635571031): `make install` de Asterisk crea vacíos cdr-csv/, cdr-custom/ y cel-custom/
  en /var/log/asterisk; el `ls` con varios argumentos imprimía sus cabeceras. No era el glob `*.db`.
- Corrección: se buscan registros (no directorios) con find recursivo; además falla si docker exec cae (antes daba ok).
  Listado de diagnóstico en el log. Tests t8/t9 en humo-tuberias.bats.
- CI GitHub: run 48643472558 success, HUMO OK; el listado confirmó la causa.
- Pendiente (otro slug): /var/log/asterisk/queue_log puede guardar el número del llamante (Ley 21.719); comprobaciones
  negadas humo.sh:119,122,137,141.
- Sin PR ni merge: rama solo de CI, zona sensible.
