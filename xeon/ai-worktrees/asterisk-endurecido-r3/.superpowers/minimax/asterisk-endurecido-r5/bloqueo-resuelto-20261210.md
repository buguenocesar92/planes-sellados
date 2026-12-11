# bloqueo asterisk-endurecido-r5 (arquitecto, 10-dic)

ci-github.sh sobre 5be052969c8dc36f5c4f94b8908517cf2751d95a → exit=1 (verificacion.txt, tarea final).
Run 48635571031, job «Compilar y probar la imagen», paso «Prueba de humo»:

    FALLA hay archivos CDR/CEL en /var/log/asterisk
    omitido endpoint 999-cesar: sin local/pjsip_local.conf (CI)
    HUMO CON 1 FALLAS

Las dos FALLA de r4 (sub-procesar-1511 por SIGPIPE y 999-cesar) quedaron resueltas. La nueva FALLA es justo la que t8
destapó: antes la comprobación de humo.sh:157 daba verde siempre (ls salía 2 y pipefail tumbaba la tubería). Ahora
`ls` encuentra al menos un archivo que coincide con Master.csv, master.db, *.db, cdr-* o cel-* en /var/log/asterisk.
Al mismo tiempo pasan «ningún módulo cdr_/cel_ corriendo», «cero módulos cdr_/cel_ cargados» y «sin backends CDR
registrados». Hipótesis por confirmar en r6: el glob `*.db` (u otro) coincide con un archivo que no es CDR/CEL, o
quedó un archivo de la imagen base. El log no dice qué archivo: r6 debe imprimirlo (sin datos) antes de decidir.
Según el plan, esto no se corrige en r5: abrir asterisk-endurecido-r6.

Resuelto por asterisk-endurecido-r6 (aa4e1650): eran los directorios vacíos cdr-csv/, cdr-custom/ y cel-custom/ de make install; run 48643472558 HUMO OK; revisión Opus APROBADO.
