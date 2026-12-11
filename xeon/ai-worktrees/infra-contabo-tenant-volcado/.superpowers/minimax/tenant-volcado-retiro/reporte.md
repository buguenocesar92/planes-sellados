# Reporte: tenant-volcado-retiro (tareas 1–8 + crítica H1–H8 + anexos)

Commits locales (rama feature/tenant-volcado-retiro), sin push:
1 7564a03 biblioteca · 2 a2bd747 tenant-retire-dump · 3 a33a5a5 + 88de17b tenant-retire-verify · 4 b11edb6 tenant-dump-delete ·
5 5dc2ca9 ops-dispatch · 6 420cdb3 rol tenants_host · 7 21df2ba llavero (+ prueba-retiro, reenvolver, .gitignore, Makefile) ·
H1 0311d2f + 5f58976 (sin_volcado_retiro) · 8 6241d94 README + no-interferencia.

## Desviaciones del plan (todas por anexo/crítica o por inconsistencia del propio plan)
- Bucket propio `hefesto-retiro` (anexo): las pruebas usan ese nombre; el prefijo interno sigue siendo `retiro/<id>/<fecha>/`.
- `tests/retiro-ayudante.bash`: `llamadas` imprime JSON compacto (`separators=(",",":")`); el plan lo escribía con espacios y su
  propia aserción (`["cat","hefestoretiro:…"]`) no podía pasar. Además exporta `ALERTAS_LIB/LOG_ALERTAS/ESTADO_ALERTAS/LOGGER_BIN`
  hacia temporales (H6). Los stubs llevan el shebang en la primera línea.
- Tarea 6: verificada con `--filter '^(acciones|retiro|retiro-r2|retiro-age):'` (H5; el test de sudoers del archivo completo falla en
  el Xeon por visudo-rs, preexistente). Se agregó la tarea de Ansible que retira públicas de tenants que ya no están (H8).
- Tarea 8: se quitó del test de `hefesto-purga` la aserción `! grep retiro|RETIRO` (H1: IC-09 consultará el volcado).
  `RETIRO_PREFIJO=retiro` quedó en una línea sola (el plan lo valida con `grep -qx`).
- H1 se implementó en `hefesto-tenant-disco quitar` (root; ops-dispatch no lee `/var/lib/hefesto/retiro`), gobernado por
  `RETIRO_EXIGIR=1` de `acciones.conf` (rol: `tenants_host_retiro_exigir_volcado`, true por omisión) y NO por un argumento nuevo de
  ops-dispatch, porque `tests/ops-dispatch.bats:117` fija el argv exacto `quitar acme --confirmar=acme`. Salida del operador:
  `--sin-volcado-retiro=<id>`. La prueba de volcado debe ser posterior al nacimiento de la imagen (id reutilizado, aviso de
  security-guidance); si el FS no da `%W`, solo se exige que exista.
- Anexo del llavero: `retiro.destinatarios-prueba`, `make retiro-reenvolver` (subcomando `reenvolver`, sale 3 en un nodo), `.gitignore`
  (`*.age-identity`, `llavero-offline*`), `LLAVERO_IDENTIDAD_EN_REPO` (H3). El aviso `sin_destinatario_prueba` va al journal y a
  stderr solo si es una terminal (si no, rompería la igualdad exacta de salida de tests/retiro-llavero.bats).
  Pruebas adicionales en `tests/retiro-llavero-reglas.bats` y `tests/retiro-quitar.bats` (el archivo del plan queda literal).

## Pendiente / para el CI o la máquina destino
- No corrí en local: `bats` completo, `tests/tenants-host.bats` completo, `make shellcheck`, `make secretos`, ansible-lint, docker.
  Cubre el CI del PR. Corrió en local `yamllint -s roles/tenants_host` (verde) y shellcheck de cada archivo tocado.
- `tests/gitignore.bats` test 3 («ningún archivo rastreado calza con los patrones ignorados») falla por `.superpowers/…/plan.md`
  versionados a la fuerza en el commit del plan (preexistente, no por este carril).
- `tests/retiro-no-interferencia.bats` test de `hefesto-purga` queda en `skip` hasta integrar IC-09 (debe correr sin skip).
- `hefesto-tenant-disco` ahora usa `jq` (lo instala el rol alertas; no se agregó al paquete de tenants_host).
- Efecto operativo de H1: `make tenants-host-quitar` también se niega sin volcado (usar el tercer argumento a mano si hace falta).
- Alertas `VOLCADO_FALLIDO`/`VOLCADO_BORRADO`: falta clasificarlas en `roles/alertas_envio/vars/main.yml` al integrar con IC-08
  (ese rol no existe en esta rama).
- Lo que necesita César: crear bucket `hefesto-retiro`, token de escritura (nodo) y de solo lectura (prueba), regla de ciclo de vida
  a 75 días, `tenants/llavero.destinatarios`, `retiro.destinatarios-prueba`, `scripts/retiro-llavero.sh alta <id>` y `make apply`.
