# ci-xeon — poda-6h-r3 (10-dic)

- Plan sellado de forma forzada tras la ronda 5 (solo menores, aplicadas). Commit 8459d5f en `feature/poda-6h-dueno`.
- Valida cada registro de `docker inspect` (separador 0x1f, id primero, conteo, 6 separadores, id igual al pedido) antes de cualquier `docker stop`; topes a `PODA_HORAS` (1..99999) y a `PODA_LISTA_CONSERVAR` (64 KiB).
- Rojo 9/36 medido antes; verde 36/36 y shellcheck limpio; escáneres 0 hallazgos (universal-pattern-detector no analiza .sh).
- Revisión Opus: APROBADO (revision-1.md).
- PR #46 contra `main` (sin develop: el hook bloquea crearla), sin merge (CI del Xeon, zona sensible). El repo no tiene CI.
- Fuera de alcance: poda-6h-dueno, poda-ahora-tope, poda-alerta-fallo. Instalar en el host lo hace César.
