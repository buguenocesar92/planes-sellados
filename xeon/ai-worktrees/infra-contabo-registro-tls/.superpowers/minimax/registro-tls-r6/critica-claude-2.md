# Crítica Codex 2 de registro-tls-r6 (2026-12-04 06:30, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)

El plan no tiene defectos reales. Revisé el plan, `construir-b.py` y el código que el plan cita.

- **HEAD:** la rama `feature/registro-tls` del worktree apunta a `debdf7091cb5…`. La comprobación del bloque 0 (`HEAD = debdf70`) y la del final se cumplen.
- **Comandos del guion y del cuerpo:** los seis comandos de `verificar.sh` del guion (líneas 68, 71, 73, 78, 81 y 84) son idénticos carácter por carácter a los del cuerpo (líneas 37, 39, 41, 45, 46 y 47).
- **Corte ante un fallo:** `verificar.sh` sale con el código real del comando y su última línea es `### VERIFICAR fin … exit=N`. Por eso, con `bash -e`, el bloque se corta igual al fallar, y la comprobación `tail -n 1 | grep exit=0` coincide con esa línea. El ejecutor exporta `$SLUG`.
- **Archivos y objetivos de Makefile:** los 12 `.bats`, los 4 YAML y los objetivos `hooks`, `purgas-pendientes`, `purga-aprobar`, `isla-operar` y los tres `registro-tls-*` existen. `islas/portal.yml` tiene `REGISTRY_PANEL_USERNAME`, `REGISTRY_SSLMODE` y `REGISTRY_SSLROOTCERT` dentro de `env`, y `secretos_archivos:` aparte, en el nivel superior.
- **`carga-segura`:** acepta `<nombre> -- env PATH=… cmd` porque consume el `--` y el primer argumento es `env`, no una asignación.
- **`sesion estado`:** sale con 0.
- **Docker:** solo lo usan `tests/islas.bats` y `tests/portal-tunel-compose.bats`, con `docker image inspect`, `docker run --rm --network none` y `docker compose config`. Saltan el test si falta la imagen y no la descargan, así que cumplen `## Docker permitido`.
- **Árbol limpio:** no hay bloques de código ni commits. El final comprueba el árbol limpio fuera de `.superpowers`, que es donde escriben el log y `verificacion.txt`.
- **Contacto remoto:** ningún bloque toca servidores reales. El final remoto queda fuera del guion.
- **Rojos:** no hay, y es correcto porque r6 no cambia código, solo rehace la evidencia.

VEREDICTO: APROBADO
