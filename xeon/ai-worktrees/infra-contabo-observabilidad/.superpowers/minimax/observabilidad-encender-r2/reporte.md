# Reporte del constructor: observabilidad-encender-r2 (2026-12-03)

Rama `feature/observabilidad-encender`, solo commits locales: sin push, sin PR y sin merge.

| Tarea | Commit | Rojo | Verde |
|------|--------|------|-------|
| 1 (ya hecha; acreditada con el procedimiento r2) | 2c0f8b4 | exit=1 (implementación de la base `65f0bbe44b00`, tests de HEAD) | exit=0 (30/30) |
| 2 vigilante, prioridad baja y O7 | 4d3b150 | exit=1 | exit=0 (33/33) |
| 3 respaldos cada 6 h | 200be3d | exit=1 | exit=0 (98/98) |
| 4 compuerta `monitoreo-listo` (con H1) | 5abde96 | exit=1 | exit=0 (36/36) |
| 5 guarda de deriva solo-aviso (con H2) | 3b2800f | exit=1 | **exit=1**: solo el rojo de entorno de `visudo` (ver abajo) |
| 6 documento de continuidad | 6e95c77 | exit=1 | exit=0 (7/7). El primer verde dio exit=1 por un texto partido; se repitió con la misma cadena |
| 7 lint y suite del carril | sin commit (no hubo correcciones) | — | **exit=1**: shellcheck y yamllint en verde; en bats, 208/209 (el mismo rojo de `visudo`) |
| 8 el instalador no se llama a sí mismo | 9325496 | exit=1 (falta el fixture) | exit=0 (6/6) |
| final | — | — | alcance del diff exit=0, `red-team-fuzzer .` exit=0 (0 hallazgos), `universal-pattern-detector --with-semgrep .` exit=0 (1 BAJO en `scripts/hefesto-esquema.py:119`, archivo que esta rama no toca) |

## Rojo de entorno (Tareas 5 y 7)

`tests/tenants-host.bats` «sudoers: solo los scripts fijos con sus subcomandos, sin pty ni registro de entrada; visudo
lo acepta»: el `visudo` de este equipo responde `unknown setting: 'log_input'`. Ya fallaba en el bloque rojo de la
Tarea 5, antes de tocar el rol. Es uno de los rojos base conocidos de este equipo. Los pares (5, cmd) y (7, cmd)
quedan con exit=1 por esa única causa; lo tiene que confirmar el CI.

## Desvíos del texto del plan (con su causa)

1. **H1 del anexo prevalece sobre la Tarea 4**: Kuma **no** se enciende en el repo. `group_vars/contabo/vars.yml`
   lleva `monitoreo_activo: false`, y el test de contabo espera `False False False`, no `True False False`.
   `monitoreo_digest_verificado: false` va a los defaults del rol. `roles/monitoreo/tasks/validar.yml` exige
   «activo ⇒ digest verificado». El README pone como primer paso tras el encendido crear la cuenta de administrador
   de Kuma, con un test que lo comprueba. El helper `validar` de `tests/monitoreo.bats` pasa además
   `monitoreo_digest_verificado=true`.
   **Pendiente fuera de este carril**: `docs/plantillas/vigia/vars.yml.ejemplo` (plan vigia-externo, que no toqué)
   trae `monitoreo_activo: true` sin `monitoreo_digest_verificado: true`. Un `vigia-apply` con esa plantilla ahora
   falla en validar hasta que se agregue la clave.
2. **H2 del anexo**: la marca `/etc/hefesto/deriva.solo-aviso` se crea en el modo solo-aviso y se borra en el
   completo. `hefesto-deriva` la respeta aunque falte `deriva.conf`. Hay tests nuevos en `tests/deriva-solo-aviso.bats`.
   Además, el handler «Reiniciar la guarda de deriva» corre también en solo-aviso (`roles/tenants_host/handlers/main.yml`;
   antes solo corría con `tenants_host_activo`).
3. **H5 / merge de `feature/respaldos-encender`: NO se hizo.** El pedido dice «no hagas push ni merge» y los límites
   del constructor prohíben `git merge`. Para dejar registro: `respaldos-encender` está APROBADO (revision-3) en
   `5c55069`, pero la punta de la rama trae los commits de `respaldos-encender-ci`, con VEREDICTO: CAMBIOS (falta la
   evidencia del CI). La Tarea 3 se construyó sobre la base actual, como permite el plan. Quien integre tiene que
   resolver el conflicto en `cargar_backend` (`roles/respaldos/files/respaldo`) y uno en el `Makefile` (`.PHONY`).
4. **Tarea 3**: `tests/respaldos.bats` (techo de la Ley 21.719) rechaza cualquier opción de retención sin tope, así
   que no podía seguir verde con `--keep-last 4`. Se acotó `--keep-last` a ≤ 4 en ese test (no alarga la retención) y
   la declaración de `docs/dominio-hefesto-studio.md` §6.2 lo menciona, junto con el horario nuevo cada 6 h.
5. **Tarea 5**: `deriva.yml` deja `/var/lib/hefesto/tenants` en **0755**, no en 0700. `main.yml` lo crea con 0755, y
   un modo distinto lo cambiaría de ida y vuelta en cada apply completo, lo que contradice la idempotencia que pide el
   mismo plan. `/var/lib/hefesto/servicios` sí queda en 0700. Tres tests de `tests/tenants-host.bats` se reapuntaron:
   las tareas movidas a `deriva.yml`, el render de `deriva.conf` con `tenants_host_activo=true` y el bloque del
   despachador buscado por nombre, no por índice.
6. **Tarea 6**: el test «ningún texto promete…» excluye además `tests/recuperacion-llaves.bats` y `tests/vigia.bats`.
   Esos tests de planes hermanos, posteriores a la base, nombran la frase solo para prohibirla. Sin la exclusión, el
   test no podía pasar nunca.
7. **Tarea 4**: el awk del test del runbook busca `## Monitoreo con Uptime Kuma` (nivel 2, como está en el README).
   El rojo se repitió con la misma cadena tras corregirlo.
8. **Tarea 2**: `comandos()` del instalador pasa a `<<'TXT'` (heredoc con comillas). Así ningún texto se expande,
   que es la regla del incidente de la ronda 1.

## Falta

- **Final remoto** (`gh pr checks …`): no lo corrí porque está prohibido por el bloqueo de CI del 2-dic. Lo corre el
  arquitecto con el PR cuando vuelva GitHub Actions. Ahí se cubre la suite completa, yamllint, ansible-lint,
  shellcheck, gitleaks y el rojo de `visudo` de este equipo.
- Encender Kuma, el latido, Healthchecks, la guarda solo-aviso en Contabo e instalar el chequeo en el Xeon: todo
  queda para César (runbook en el README).
