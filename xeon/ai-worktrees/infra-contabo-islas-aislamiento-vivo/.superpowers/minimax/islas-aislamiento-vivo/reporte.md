# Reporte islas-aislamiento-vivo
Commits: c68ba61 (T1 sonda), d1e2325 (T2 aviso), 206d07f (T3 plantilla/unidades/rol/verificador/Makefile), 119e34f (T4 prueba en contenedor).
Desviaciones del plan por el anexo (críticas H1-H5 de critica-opus.md):
- H2: sin sondas `red-*` en aislamiento.conf.j2 ni en sus tests; documentado que ISLAS-EGRESO no se prueba desde el host.
- H3: unidades endurecidas (aviso: ProtectSystem=strict, ReadWritePaths, ProtectHome, PrivateTmp, CapabilityBoundingSet=, RestrictAddressFamilies=AF_UNIX, SystemCallFilter; sonda: CapabilityBoundingSet=, RestrictAddressFamilies=AF_INET AF_UNIX, TimeoutStartSec=10min), con greps en el test.
- H4: conf 0640 root:isla-<slug> (test del rol ajustado).
- H5: setup_file con `docker images -q`.
- H1: aislamiento-docker.bats no se corre ni en T3 ni en final.
Pendiente para el CI del PR: suite bats completa, yamllint, ansible-lint, make shellcheck, make secretos y la prueba en contenedor de la Tarea 4 (aquí solo `bats --count`, sin Docker).
Pendiente del arquitecto: push, PR y `verificar.sh final` del CI. El timer queda apagado (islas_aislamiento_activo: false).
