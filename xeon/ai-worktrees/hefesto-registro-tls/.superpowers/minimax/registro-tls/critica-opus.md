VEREDICTO: CAMBIOS

# Crítica de `registro-tls`, solo lectura, base `8b69ea3`

Verifiqué el plan contra `8b69ea3` (compose, `pg_hba.conf`, `haproxy.cfg`, `tests/isla/*`, `control-init.sh`), contra el plan de
infra con su anexo y contra los planes hermanos. El pg_hba propuesto (líneas 214-226) es exactamente el del anexo final. El
pg_hba viejo solo aparece en el Diagnóstico como descripción de la base, no como propuesta.

## BLOQUEANTES

### B1. El primer despliegue tiene que hacer `docker compose down` (sin `-v`) antes del `up` (Tarea 5, líneas 859-861; Riesgos, 938-939)
- **Qué falla:** según la sesión de infra, el cambio de subred de `datos` OBLIGA a bajar la isla antes del `up`. El plan lo
  presenta como condicional: «si `up` se niega a reutilizar la red existente…» y «Compose puede exigir recrear la red». Un
  operador que siga el README hará `up`, verá el error a mitad del despliegue y quedará con `db` o `pgproxy` a medio recrear.
- **Corrección:** en la Tarea 5, convertirlo en un paso obligatorio y numerado del orden de despliegue: (1) infra entrega los
  certificados; (2) `docker compose … down` **sin `-v`**; (3) `up`; (4) portal con `verify-full`. Declarar el corte de n8n y del
  registro. Agregar a la verificación de la Tarea 5 un `grep` que lo exija (por ejemplo, la frase literal del `down` sin `-v`).
  Corregir también la línea 938.

## MENORES

- **M1. El riesgo de las subredes (líneas 928-930) quedó viejo.** Infra saca `10.210.2.96/27` del pool automático del dockerd de la
  isla control. Ya no existe el riesgo de «7 redes automáticas». Hay que describir la exclusión del pool como parte del contrato de
  infra, y que en desarrollo sigue el riesgo de «Pool overlaps» si alguien levanta el compose de producción.
- **M2. «Dueño uid 70» en un despliegue rootless.** Producción es rootless (commit `8b69ea3`). El plan de infra (`:779`) precisa
  «uid 70 dentro del contenedor». Los comentarios del compose (Tarea 2.c) y del ejemplo de variables (2.d) deberían decir lo mismo,
  para que nadie haga `chown 70` en el host: en rootless eso aparece como `nobody` dentro del contenedor y Postgres no arranca. La
  prueba ya lo hace bien, con un `chown` desde un contenedor efímero.
- **M3. La sección «Dependencias con ramas hermanas» queda desfasada** si `panel-reader` corrige su B1 (sacar del test de la
  Tarea 3 la entrada por la red `datos`). En ese caso, la adaptación que propone para ese test sobra: alcanza con quitar el `skip`
  del caso `portal_panel_reader` de esta rama cuando llegue la 0022.

## NOTAS (verificado)

- **Nadie más que los lectores del portal entra por el proxy.** HAProxy llega a `db` desde su IP de `pgtls` (solo `db` y
  `pgproxy` están en esa red, según el test de 2.a). Las conexiones caen así:
  - Solo `portal_reader` y `portal_panel_reader` pasan, con `hostssl`, a `hefesto_registry`.
  - Cualquier otro rol o base cae en `host all all 10.210.2.112/28 reject`, con y sin TLS, antes de las líneas de n8n.
  - La replicación no coincide con ninguna línea y queda rechazada.
  - IPv6 cae en el `host all all all reject` final.
  - Los lectores quedan rechazados en `local` y en cualquier otra red.
- **`local all all scram-sha-256`:** el socket solo lo montan `db` e `init` (lo comprueba el test). `init` y `bin/migrar` siguen
  entrando con `peer` como `postgres`, que es el uid 70 del contenedor.
- **`host all all 127.0.0.1/32`:** queda limitado a quien ya tiene `docker exec` en `db`. Ningún tráfico del proxy llega como
  loopback.
- **Tests:** los mensajes esperados de libpq coinciden con libpq 17: `no encryption`, `certificate verify failed`, `does not match
  host name` y `protocol version`. El override con `!override` y la fusión de volúmenes por destino están comprobados en el
  `setup_file`. La regla de no usar `! comando` en medio de un test se respeta.
- **`ops_reader` y `registry_seeder`:** en la base ya no entraban por el proxy (`local all all reject`). Ahora entran por
  `127.0.0.1` dentro de `db`. No se rompe ningún consumidor que haya encontrado; el tag Ansible `tenants_host` lee
  `v_ops_tenants_host`, y conviene confirmar con infra por qué camino lo hace.
- **Compatibilidad entre los tres planes:**
  - Con la 0021 y la 0022 no hay solapamiento de archivos de migración.
  - El relleno de la 0021 debe documentarse por `docker exec … -h 127.0.0.1` (M4 de la crítica de `mora-calendario`).
  - El cambio de la 0021 en `Makefile` choca de forma trivial con el comentario que agrega la Tarea 4.c.
- **Reglas del flujo:** se cumplen. 5 tareas, `carga-segura` para el arranque, sin docker directo del constructor,
  `## Fuera de alcance` y `PLAN_LISTO`. La Tarea 4 no tiene rojo y lo justifica como integración.
