# Anexo del arquitecto (3-dic)

- Cada `verificar.sh` se lanza en **segundo plano** (`run_in_background`) y esperas su notificación. No lo cortes ni lo
  mates aunque `carga-segura` tarde más de 10 minutos: un bloque abierto obliga a un r3. Así se perdieron el r1 de este
  carril y el de GHCR.
- La prueba de que el test muerde (`no-api` → `false` en una copia) se revierte con `git checkout -- composer.json`
  antes de cualquier commit. `git diff --stat` tiene que mostrar solo el test.
