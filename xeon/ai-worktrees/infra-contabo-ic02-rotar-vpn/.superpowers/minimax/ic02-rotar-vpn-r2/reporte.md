# Reporte ic02-rotar-vpn-r2

## Tareas 1–3 (ya commiteadas): evidencia rehecha desde cero
Para cada una: archivos de implementación a la versión de la base `156127026df5`, rojo con `--rojo`, restauración a HEAD, verde con el mismo comando literal. `git status` limpio tras cada una.
- T1: rojo 3 de 5 (`rotar-vpn.sh` de la base); verde 5/5.
- T2: rojo (script y Makefile de la base: código 127); verde 13/13 + shellcheck.
- T3: rojo 4 de 5 (README y doc de la base); verde 5/5.
Todos los tests dieron rojo con ese procedimiento; no hay excepciones que anotar.

## Tarea 4 (anexo del coordinador + crítica Opus): reversión automática. Desvío respecto del plan de 3 tareas
El `plan.md` r2 solo describe las tareas 1–3; el anexo (`anexo-coordinador.md`, «Decisión del arquitecto» y «Crítica del plan») exige la reversión como Tarea 4 y reemplaza el diseño por el de la crítica. Se construyó con TDD (rojo → verde):
- Servidor (`roles/wireguard/files/`): `wg-armar-reversion` (copia `wg0.conf.anterior` 0600 y arma `wg-revertir.timer`; con timer activo conserva la copia previa; `--rearmar` corto), `wg-revertir` (restaura y `wg syncconf`, deja `WG_REVERTIDO`/`WG_REVERSION_FALLIDA` en el log), `wg-confirmar <clave>` (CONFIRMADO solo con handshake posterior al armado; HANDSHAKE_PENDIENTE sale 3; YA REVERTIDO / REVIRTIENDO / REVERSIÓN FALLIDA / NADA PENDIENTE; borra la copia al confirmar).
- Rol: scripts instalados, armado ANTES de «Escribir wg0.conf», rearmado tras `flush_handlers`, variable `wireguard_reversion_activa` (apagada, con `| bool`), ventanas 20/10 min.
- `scripts/wg-peer-rotar-psk.sh rotar`: valida interfaz y peer antes de tocar nada, guarda el `.psk.sops.yaml` previo en `$XDG_RUNTIME_DIR` (0600), apply con reversión, aplicar-local, verificar, bucle `wg-confirmar` + `ping 10.77.0.1` (20 intentos × 10 s); trap que restaura repo e interfaz local si no hubo CONFIRMADO (incluido rc 4). `aplicar-local` exige que el servidor sea peer de la interfaz.
- Makefile: `rotar-psk` es una sola llamada y exige `VIA=vpn`; target `wg-confirmar`; scripts del rol en `SCRIPTS_SH`.
- Runbook (README y docs): temporizador, qué hacer si la VPN no vuelve (esperar, nunca SSH público), se quitó la frase falsa «el servidor sigue con la PSK anterior».
- Tests nuevos: `tests/wg-reversion.bats`, `tests/wg-rotar-psk-rotar.bats`, `tests/registro-argv.bash`, stubs `rotar-psk-make` y `rotar-psk-ping`; ajustados `wg-rotar-psk.bats` (target de una llamada, `VIA=vpn`) y `rotar-psk-runbook.bats`.

## Tarea 5 (añadida por el hook de seguridad de la sesión)
Un apply que no sea rotación dentro de la ventana (p. ej. `make revocar`) lo deshacía la reversión al restaurar `wg0.conf.anterior`. El rol ahora falla con instrucciones si hay `wg-revertir.timer` activo y `wireguard_reversion_activa` es falso. Test en `wg-reversion.bats`; rojo y verde registrados con tarea 5.

## Verificación local (solo puntual, sin carga)
Tareas 1–5 y `final` registradas en `verificacion.txt` (bats puntuales por `carga-segura`; `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` sin hallazgos; este último no prueba nada sobre bash/yaml según la memoria del repo).

## Queda para el CI del PR o para la máquina destino
- `tests/wg-scripts.bats`, `separacion-entidades.bats`, `rotacion-doc.bats`, `estructura.bats`, `make shellcheck` completo, yamllint, ansible-lint, gitleaks: no corridos en local (regla de César). Solo se corrió `shellcheck` sobre los scripts tocados y `yamllint -s roles/wireguard`, ambos en verde.
- NO VERIFICADO contra servidor real: el comportamiento de `systemd-run`/`wg syncconf`/handshake y la rotación completa (los tests usan stubs). Pendiente que lo ensaye César con una ventana de mantenimiento.
- El diff contra `origin/main` incluye `.superpowers/minimax/ic02-rotar-vpn/plan.md` (commits de plan previos, no míos); el working tree conserva una modificación suya sin commitear que no toqué.
