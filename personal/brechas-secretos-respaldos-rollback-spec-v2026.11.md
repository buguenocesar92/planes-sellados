# Brechas contra la Especificación Maestra v2026.11: secretos, respaldos y vuelta atrás

Fecha: 2026-11-14. Entidad: Hefesto / KraftDo SpA. Auditoría de solo lectura; no se tocó ningún repo ni servidor.
Alcance: principios 4, 5 y 6 y secciones 3.2, 4.2 y 4.3 de
`/home/cesar/Dev/reports/personal/motor-hefesto-especificacion-maestra-v2026.11.md`.

## 0. Conclusión

1. **Lo que más pesa no es código que falte, sino interruptores apagados.** El rol de respaldos está escrito y
   probado con stubs, pero en `origin/main` sigue apagado y su propio README dice que nunca corrió contra R2. El
   envío de alertas y el monitoreo también están apagados. Según el repo, hoy producción no tiene respaldo
   automático ni aviso de fallo. Encenderlos es decisión y trabajo del dueño, y vale más que cualquier pieza nueva.
2. **La Etapa A (sin piezas nuevas) cubre casi todo lo que la spec pide de verdad.** Ya existen: SOPS + age con una
   llave por servidor, depósito de secretos con llave pública (el servidor guarda y no lee), restic a R2 con una
   clave por repositorio, restauración de prueba con timer mensual, vuelta atrás automática en tres de los cuatro
   despliegues, y limpieza semanal de imágenes que conserva 3. Faltan remates concretos, listados en la tabla.
3. **Infisical: todavía no.** La rotación de secretos y los secretos dinámicos son de pago también en la edición
   autoalojada; la edición gratuita aporta almacén central y agente de plantillas, pero no rotación ni registro de
   lecturas. Suma PostgreSQL, Redis y una clave raíz que igual hay que custodiar fuera, es decir, en SOPS + age.
4. **La spec tiene cuatro puntos que no se pueden cumplir tal como están escritos** (sección 5): R2 no tiene
   versionado de objetos; un bucket bloqueado es incompatible con la poda de restic; rotar sola la clave de un
   índice ciego rompe las búsquedas; y hacer que n8n descifre con SOPS deshace un aislamiento que ya está construido.

Origen de las referencias: `infra-contabo` se leyó directo en `origin/main` @ `dafe306`. Los cuatro repos de
sistemas y los hechos de fuentes oficiales se leyeron por delegación; de eso comprobé yo solo el bloqueo de
versión de `suppression.py`. Lo demás de esos repos queda con el commit indicado y sin segunda lectura.

| Repo | Rama leída | Commit |
|---|---|---|
| infra-contabo | `origin/main` | `dafe306` |
| hefesto-portal | `origin/develop` (no existe `main` remoto) | `79059b0` |
| hefesto-lead-finder | `origin/bugfix/coolify-supabase-integracion` | `7682912` |
| hefesto-pos | `origin/main` | `81d6749` |
| hefesto-scaffold | `origin/develop` | `354c6ee` |
| ai-core | copia de trabajo en `~/Dev/ai-core` | sin commit anotado |

## 1. Tabla de brechas

Rutas relativas a cada repo. `IC` = infra-contabo. Los planes (columna final) están en la sección 4.

### 1.1 Secretos (principio 5, sección 3.2)

| Regla de la spec | Qué existe hoy | Brecha | Etapa | Plan |
|---|---|---|---|---|
| Archivos sensibles cifrados con SOPS + age; nada en claro en Git | Una regla y una llave age por servidor (`IC .sops.yaml:3-9`). Hook gitleaks obligatorio y escaneo de historial (`IC README.md:14-27`). Generación sin imprimir valores (`IC scripts/isla-secretos.sh:96-99`). Verificador de copias de la llave (`IC scripts/age-verificar.sh:21-27`) | **Un solo destinatario por regla** (`IC .sops.yaml:5`), aunque el diseño y el runbook piden dos: trabajo y respaldo offline (`IC docs/superpowers/specs/2026-09-30-secretos-design.md:129-132`, `IC docs/rotacion-secretos.md:99`). El registro de pruebas de descifrado es solo la plantilla, sin ninguna fila (`IC docs/secretos-pruebas.md:19-27`) | A | A7 |
| Secretos inyectados en memoria (tmpfs, 0400 para el UID del contenedor), sin variables | El host escribe un `.env` por isla desde SOPS, 0600 (`IC roles/islas/tasks/isla.yml:217-226,257`), y el contrato manda `env_file` en app, workers y scheduler (`IC README.md:1693,1701`; portal `docker-compose.prod.yml:49-50`; scaffold `docker-compose.prod.yml:45-46`). Secreto como archivo solo en n8n (`IC roles/n8n/templates/docker-compose.yml.j2:45-49,76-78`) y en el POS (`IC roles/hefesto-pos/templates/docker-compose.yml.j2:52-57,73-79`) | Los secretos de las apps son **variables de entorno** (visibles en `docker inspect` y en el entorno del proceso). Los dos roles que usan archivos no están en `IC playbooks/site.yml:22-50`. En Coolify todo va por `environment:` (lead-finder `deploy/coolify/docker-compose.yml:47-84`). Ningún montaje declara tmpfs ni 0400 | A | A5 |
| Infisical autoalojado en `net-private-admin` | No existe. Decisión cerrada del 2026-09-30: no desplegarlo, con cuatro disparadores para reevaluar (`IC docs/superpowers/specs/2026-09-30-secretos-design.md:101-125`) | Ninguna que convenga cerrar hoy (sección 2.1 y Etapa B) | B | B1 |
| Rotación automática sin caída: PostgreSQL/Redis, HMAC del gateway, túnel, S3/R2 | Rotación **manual** con tabla y comandos (`IC docs/rotacion-secretos.md:10-30`); todas las filas dicen «sin registro». Los secretos de isla «no se rotan solos» (`IC roles/islas/defaults/main.yml:31-32`). Doble clave ya existe en dos sitios: HMAC portal↔n8n (portal `README-despliegue.md:378-387`, `.env.example:265-268`) y lista de hashes del bearer del gateway (`IC roles/islas/defaults/main.yml:107-108`) | No hay rotación automática de nada. Las apps usan un solo usuario de base y `requirepass` en Redis, así que hoy rotar implica reinicio coordinado | C | C1, C2 |
| Doble clave «para firmas HMAC e índices ciegos» | Lead-finder bloquea el cambio de versión de la clave y guarda su huella (`backend/app/services/suppression.py:76-98`); sin doble clave ni re-indexación; `docs/configuration.md:35` dice que no se rota todavía | La spec trata el índice ciego como una firma. No lo es (riesgo 1) | C | C3 |

### 1.2 Vuelta atrás, salud e imágenes (principio 6, sección 4.2)

| Regla de la spec | Qué existe hoy | Brecha | Etapa | Plan |
|---|---|---|---|---|
| Todo servicio expone `/healthz` y `/readyz` | Portal: solo `/up` (`bootstrap/app.php:32`). Scaffold: `/up`, `/api/health/live` y `/api/health/ready` tras token (`routes/api.php:69-73`). Lead-finder: `/health` y `/ready` que comprueba base, Redis y formato de clave (`backend/app/api/health.py:34-53`). Gateway Go: `/healthz` (`gateway-go/internal/server/server.go:152-154`). POS: `/api/health` que «retorna 200 siempre» (`app/api/health/route.ts:2-7`) | Los nombres no coinciden con la spec, y eso es lo de menos. Lo que importa: **ningún despliegue consulta la disponibilidad real** (base y Redis); todos miran solo «vivo». El del POS no comprueba nada | A | A3, A6 |
| Verificación tras desplegar durante 60 a 120 s, con tasa de 5xx en Prometheus | `up -d --wait --wait-timeout 300` más una consulta a `/up` (portal `desplegar.yml:155-156`; scaffold `desplegar.yml:160-161`; lead-finder `desplegar.yml:148-149`). Rol del portal en infra: los cuatro pasos de humo llevan `failed_when: false` (`IC roles/hefesto-portal/tasks/smoke.yml:10,21,37,48`) y el chequeo también (`healthcheck.yml:13`): informan, nunca fallan | Una sola consulta, sin ventana de observación. No hay Prometheus, así que la tasa de 5xx no se puede medir hoy | A | A3 |
| Vuelta atrás automática a la etiqueta inmutable anterior y aviso por Telegram | Scaffold: guarda de seguridad, vuelve a la imagen anterior y **comprueba salud después** (`desplegar.yml:171-188`, `tools/backup/rollback-safe.sh:16-29`). Portal y lead-finder: vuelven atrás con `\|\| true` y **sin comprobar salud después** (portal `desplegar.yml:164-171`; lead-finder `desplegar.yml:158-165`). POS: el chequeo falla el play y nada más (`IC roles/hefesto-pos/tasks/main.yml:74-83`); vuelta atrás manual (`DEPLOY-CHECKLIST.md:214-219`). MVP en Coolify: ninguna | Portal y lead-finder pueden quedar caídos tras una vuelta atrás fallida sin que el job lo distinga. Lead-finder solo verifica la imagen del backend, no frontend ni listmonk-init. En scaffold, si la guarda falla el paso termina sin intentar volver. Ningún aviso sale del job (ni correo ni Telegram). La vuelta atrás no deshace migraciones (`docs/RESPALDOS-RECUPERACION.md:10-12`): correcto, pero hay que decirlo en el aviso | A | A3 |
| Etiquetas inmutables | Apps de isla: etiqueta = SHA del commit (portal `docker-compose.prod.yml:39`, `desplegar.yml:53`; scaffold `:31`, `:58`; lead-finder `:33-34`). Imágenes base firmadas por digest (scaffold `.github/workflows/base-images.yml:93-126`). n8n y Uptime Kuma por digest (`IC roles/n8n/templates/docker-compose.yml.j2:6`, `IC roles/monitoreo/defaults/main.yml:13-15`) | POS: `latest` en `IC group_vars/hefesto-pos/vars.yml:3` y en `docker/docker-compose.yml:19`, contra lo que exige su propio default (`IC roles/hefesto-pos/defaults/main.yml:4-7`, que promete un assert que no existe en `tasks/validar.yml`). Coolify: etiqueta fija `:coolify` (lead-finder `deploy/coolify/docker-compose.yml:38`). Terceros flotantes: `mariadb:11`, `redis:7-alpine`, `postgres:16-alpine` | A | A6 (POS), A3 (terceros) |
| Limpieza automática de imágenes, 3 a 5 versiones, local y en el registro | `isla-limpieza`: conserva las N más recientes por repositorio, poda colgantes y caché de build de más de 7 días (`IC roles/islas/files/isla-limpieza:14-26`); N = 3, domingos 04:45 (`IC roles/islas/defaults/main.yml:130-131`); timer habilitado por isla (`IC roles/islas/tasks/isla.yml:385-394`); con test (`IC tests/islas.bats:519-535`) | Ordena por fecha de creación: **no sabe cuál es la última versión buena** (`$ISLA_DATOS/.ultima-revision`). Tres construcciones fallidas seguidas pueden dejar fuera a la única imagen a la que se puede volver. Sin limpieza para el Docker de root (Coolify), para GHCR (POS) ni para el Xeon | A | A4 |
| Auto-reparación nivel 1 | `restart: unless-stopped`, healthchecks de compose, vigía de puertos y red cada 5 min (`IC roles/islas/files/islas-vigia:56-88`), alertas de contenedores, disco, puertos, SSH (`IC roles/alertas/defaults/main.yml:2-16`) | Las alertas van a un log y de ahí a correo por Resend, pero el envío está **apagado** en producción (`IC group_vars/contabo/vars.yml:32`) y el monitoreo también (`IC roles/monitoreo/defaults/main.yml:4`). No hay canal a Telegram en ningún rol | A | Activación (4.1) |

### 1.3 Respaldos (principio 4, sección 4.3)

| Regla de la spec | Qué existe hoy | Brecha | Etapa | Plan |
|---|---|---|---|---|
| Respaldo automático y cifrado de bases | restic a R2, un repositorio y una clave por destino; dumps por stdin sin tocar disco (`IC roles/respaldos/files/respaldo:148-181,189-240`); diario 01:30, poda dominical, `check` del 5 % los miércoles (`IC roles/respaldos/defaults/main.yml:84-88`); unidad endurecida (`IC roles/respaldos/templates/respaldo.service.j2:15-42`); bucket y token propios de Hefesto, validados distintos de los de la otra marca (`IC README.md:661-668`) | **Apagado**: `respaldos_activo: false` (`IC roles/respaldos/defaults/main.yml:4`), confirmado en producción (`IC group_vars/contabo/vars.yml:143-144`). «Nada de esto corrió contra R2 ni en el servidor» (`IC README.md:815`). POS: «no hay backups automáticos» (`docs/runbook-piloto.md:202`) | A | Activación (4.1) |
| Comprimido con zstd y cifrado con age (llave gestionada por Infisical) | restic cifra y comprime por su cuenta. El patrón zstd + age a llave pública ya existe, pero para exportaciones de tenants (`IC roles/tenants_host/files/acciones/export-tenant:255`) y para el depósito de secretos (`IC roles/tenants_host/files/hefesto-secret-escrow:83`) | restic cubre el requisito de cifrado; no cubre dos cosas que age sí (sección 2.4). «Llave gestionada por Infisical» es un error de diseño (sección 5) | A | A2 |
| Dos destinos en la nube (R2 y Contabo Object Storage) | Solo R2. Hetzner plantillado y apagado (`IC roles/respaldos/defaults/main.yml:98-104`), con Object Lock sin verificar (`IC README.md:808-809`) | No hay segundo destino. Contabo Object Storage como destino aporta poco: es el mismo proveedor que la producción | A | A2 |
| Copia verificada en el Xeon | Solo una propuesta sin ejecutar: el equipo del dueño **tira** desde R2 con un token de solo lectura (`IC README.md:786-800`) | No existe. Además el Xeon aloja trabajo de otra entidad (riesgo 3) | A | A2, decisión del dueño |
| Assets a bucket inmutable con versionado y ciclo de vida | restic respalda datos y volúmenes de cada isla una vez al día (`IC roles/respaldos/vars/main.yml:24-25`) | No es continuo. R2 no ofrece versionado (sección 2.3). El bucket de restic va sin bloqueo a propósito (`IC README.md:632-635`) | A | A2 |
| Restauración de prueba mensual en contenedor efímero, validando esquema y filas | `respaldo restaurar-prueba`: restaura el último snapshot de cada grupo con `--verify`, compara archivos y tamaños, deja manifiesto sha256 (`IC roles/respaldos/files/respaldo:414-458`); timer mensual opcional (`IC roles/respaldos/vars/main.yml:63-67`), apagado (`IC roles/respaldos/defaults/main.yml:94`). Fallo sale como alerta inmediata (`IC roles/alertas_envio/defaults/main.yml:24`) | Comprueba que el archivo del dump vuelve entero; **no lo carga en una base** ni cuenta filas. El «drill» del portal que sí lo intenta no está en `site.yml` y no puede correr: usa una variable sin definir (`IC roles/hefesto-portal/tasks/restaurar-drill.yml:21`), lee el dump y la contraseña en el equipo que lanza Ansible y no en el servidor (`:49,91`) y repite una tarea (`:115-123`). Corre en producción, no en el Xeon (ver riesgo 3: mejor así) | A | A1 |
| Verificador de respaldos en el Xeon | `ai-core/jobs/backup_verifier.py`: verifica el rsync local de `~/Dev` (`:126-147`), los dumps de la otra entidad, que omite si corre como `personal` (`:405-409`), y opcionalmente archivos `.age` locales (`:311-333`) | **No verifica ningún respaldo de Hefesto en R2.** Su comprobación de `.age` exige la llave privada en el Xeon (`:281-283,292`) y no usa `max_horas` (`:311-333`): un respaldo viejo pasa como bueno. `db_backup.py` no se leyó (no verificado) | A | A2 |
| Cómputo sin estado en disco | Las islas guardan MariaDB/Postgres y datos en su propio disco (`IC group_vars/contabo/vars.yml:81,123-126`) | No se cumple ni conviene forzarlo hoy: un nodo de base dedicado es otra máquina que operar. Lo que protege es el respaldo probado | fuera de A | ninguno |

## 2. Hechos verificados en fuentes oficiales

Consultado el 2026-11-14. Las marcas **[R]** indican que la cita se obtuvo a través de un resumen automático de la
página y su literalidad es menos segura. Lo no confirmado está en 2.5.

### 2.1 Infisical autoalojado

| Hecho | Fuente |
|---|---|
| Requiere PostgreSQL (probado con 16; recomiendan 14 o superior) y Redis 6.x/7.x como almacén **persistente** con política `noeviction` | https://infisical.com/docs/self-hosting/configuration/requirements |
| Mínimo con Docker Compose, todo junto: 2 núcleos, 4 GB de RAM, 20 GB de disco; recomendado 4 núcleos, 8 GB, 50 GB | https://infisical.com/docs/self-hosting/deployment-options/docker-compose |
| Variables mínimas: `ENCRYPTION_KEY`, `AUTH_SECRET`, `DB_CONNECTION_URI`, `REDIS_URL` | https://infisical.com/docs/self-hosting/configuration/envars |
| Licencia: núcleo MIT; todo lo que está bajo `ee/` exige licencia comercial para producción | https://raw.githubusercontent.com/Infisical/infisical/main/LICENSE y `backend/src/ee/LICENSE.md` |
| **Secretos dinámicos: de pago.** «available under Infisical's Advanced plan. If you're self-hosting Infisical, contact sales [...] to purchase an Advanced license» | https://infisical.com/docs/documentation/platform/dynamic-secrets/overview |
| **Rotación de secretos: no está en el plan gratuito.** La tarjeta Pro la lista y la columna Free la marca con «–» | https://infisical.com/pricing |
| Recuperación a un punto en el tiempo y registros de auditoría: de pago, también en autoalojado **[R]** | https://infisical.com/docs/documentation/platform/pit-recovery y `/audit-logs` |
| Precio: Pro 20 a 23 USD y Advanced 40 a 46 USD por identidad al mes. Una identidad es cualquier persona **o máquina**. El plan gratuito llega a 5 identidades | https://infisical.com/pricing |
| Sin Kubernetes: Infisical Agent, un demonio que se autentica con Universal Auth (client id y client secret **leídos de archivos**) y renderiza plantillas a archivos, con intervalo de sondeo (5 min por omisión) y un comando al detectar cambios **[R]** | https://infisical.com/docs/integrations/platforms/infisical-agent |
| La vía `infisical run` y la de Docker entregan **variables de entorno**, no archivos | https://infisical.com/docs/integrations/platforms/docker |
| K3s: el operador sincroniza a Secrets nativos con el CRD `InfisicalStaticSecret` (el antiguo `InfisicalSecret` está obsoleto) y reinicia despliegues con la anotación `secrets.infisical.com/auto-reload: "true"` | https://infisical.com/docs/integrations/platforms/kubernetes/infisical-static-secret-crd |
| Arranque: el client secret lo custodia quien despliega («store the Client ID and Client Secret in your deployment platform's secret store»). Por omisión no caduca (TTL 0) | https://infisical.com/docs/integrations/platforms/docker y `/identities/universal-auth` |
| Clave raíz: `ENCRYPTION_KEY` vive en el `.env` de la instancia. «Without this key, you cannot decrypt secrets even if you restore the database» | https://infisical.com/docs/self-hosting/deployment-options/docker-compose |
| HSM y cambio de estrategia de cifrado: solo Enterprise | https://infisical.com/docs/self-hosting/guides/hsm-integration |
| Rotación de PostgreSQL: dos usuarios designados que se alternan, una contraseña por ciclo. Infisical no crea ni borra usuarios en PostgreSQL | https://infisical.com/docs/documentation/platform/secret-rotation/postgres-credentials |
| Hay rotaciones para Redis (dos juegos de credenciales solapados) y para llaves de acceso de R2 | https://infisical.com/docs/documentation/platform/secret-rotation/redis-credentials |

Lectura para un solo ingeniero: la edición gratuita **no rota nada** y no registra quién leyó qué. Lo que sí da
(almacén central, agente que escribe archivos) no elimina ningún secreto del disco: el agente necesita su client
secret en un archivo del host, igual que hoy el host tiene su `.env`. Y la clave raíz de Infisical hay que
guardarla fuera de Infisical, o sea en SOPS + age y en la bóveda personal. Con licencia Pro, una persona más
cinco máquinas serían del orden de 120 USD al mes si el precio publicado aplica al autoalojado (no verificado).

### 2.2 Rotación sin caída

| Hecho | Fuente |
|---|---|
| PostgreSQL: `ALTER ROLE ... PASSWORD` y `VALID UNTIL`; la caducidad aplica solo a la contraseña, no al rol **[R]** | https://www.postgresql.org/docs/current/sql-alterrole.html y `sql-createrole.html` |
| Estrategia de usuarios alternos: dos usuarios en un secreto; cada rotación cambia la contraseña del que no está en uso; tras rotar, ambas credenciales valen. Con un solo usuario hay «low risk of the database denying calls» | https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotation-strategy.html |
| Redis ACL: «Every user can have any number of passwords»; `>clave` agrega y `<clave` quita | https://redis.io/docs/latest/operate/oss_and_stack/management/security/acl/ |
| `requirepass` sigue funcionando, pero solo fija la contraseña del usuario `default` | misma página |

Consecuencia: rotar PostgreSQL sin caída exige **dos roles de aplicación** con los mismos permisos (o un rol de
grupo dueño de los objetos y dos roles de acceso miembros de él). Redis lo permite con **un** usuario ACL y dos
contraseñas vigentes a la vez. Hoy las apps usan un usuario y `requirepass`: ninguna de las dos cosas está lista.

### 2.3 Cloudflare R2

| Hecho | Fuente |
|---|---|
| API S3: no implementa `PutBucketVersioning`/`GetBucketVersioning` ni `PutObjectLockConfiguration`/`GetObjectLockConfiguration`. Sí implementa las de ciclo de vida | https://developers.cloudflare.com/r2/api/s3/api/ |
| **Existen los «bucket locks»**: impiden borrar y sobrescribir por un plazo, hasta una fecha o indefinidamente; hasta 1.000 reglas por prefijo; ganan a las reglas de ciclo de vida | https://developers.cloudflare.com/r2/buckets/bucket-locks/ |
| No es inmutabilidad de cumplimiento: las reglas se quitan con un token que pueda editar la configuración del bucket | misma página |
| Ciclo de vida: borrar tras N días o pasar a Infrequent Access; hasta 1.000 reglas | https://developers.cloudflare.com/r2/buckets/object-lifecycles/ |
| Precio Standard: 0,015 USD por GB-mes; operaciones clase A 4,50 USD y clase B 0,36 USD por millón; **salida gratis**. Gratis al mes: 10 GB, 1 millón de clase A y 10 millones de clase B | https://developers.cloudflare.com/r2/pricing/ |
| Infrequent Access: 0,01 USD por GB-mes, mínimo 30 días, recuperación 0,01 USD por GB **[R]**, sin capa gratuita | misma página |
| Tokens: «Object Read & Write» y «Object Read only» se pueden acotar a buckets concretos. **No existe un permiso de escribir sin borrar.** Los permisos de objeto solo valen para la API S3, no para la API de configuración | https://developers.cloudflare.com/r2/api/tokens/ |

Consecuencia: un bucket con bloqueo protege contra un servidor comprometido (su token de objetos no puede editar
la configuración) pero no contra la pérdida de la cuenta de Cloudflare. El costo no decide nada: 50 GB son
unos 0,60 USD al mes, y como la salida es gratis, tirar copias al Xeon y restaurar de prueba cuesta solo operaciones.

### 2.4 restic frente a age + zstd + pg_dump

| Hecho | Fuente |
|---|---|
| restic cifra con AES-256-CTR y Poly1305, clave derivada con scrypt; deduplica por bloques de contenido; comprime con zstd desde el formato 2 (versión 0.14.0) **[R]** | https://restic.readthedocs.io/en/stable/100_references.html y `030_preparing_a_new_repo.html` |
| `restic check` no lee los datos salvo con `--read-data` o `--read-data-subset` **[R]** | https://restic.readthedocs.io/en/stable/045_working_with_repos.html |
| Solo-agregar: lo ofrece `rest-server`; «few other standard backends do». `forget` y `prune` necesitan leer, escribir y borrar | https://restic.readthedocs.io/en/stable/060_forget.html |
| Cifrado asimétrico: no lo tiene; la petición sigue abierta **[R]**. El diseño asume que el equipo que respalda es de confianza | https://github.com/restic/restic/issues/187 |
| age cifra a destinatarios públicos, varios a la vez; cifrar no usa la llave privada **[R]** | https://github.com/FiloSottile/age |
| `pg_dump -Fc` ya comprime (gzip por omisión); `--compress=zstd` desde PostgreSQL 16 **[R]** | https://www.postgresql.org/docs/current/app-pgdump.html |
| SOPS: reglas por `path_regex` evaluadas en orden, con destinatarios age distintos por ruta; grupos de llaves con umbral Shamir | https://github.com/getsops/docs (fuente de https://getsops.io/docs/) |

**¿restic cubre el requisito?** Para cifrado, compresión, deduplicación y verificación, sí, y mejor que un dump
suelto. No cubre dos cosas, y son las que justificarían pedir age:

1. **El servidor puede leer y borrar todo su historial.** restic es simétrico: quien tiene la clave del
   repositorio lee todos los snapshots, y el token de R2 que usa permite borrar. Un dump cifrado con `age -r`
   a una llave pública solo lo abre quien tiene la privada, que no está en el servidor.
2. **restic no convive con un bucket bloqueado**, porque podar reescribe y borra. Un dump diario es un objeto que
   se escribe una vez y nunca se toca: encaja con bloqueo por plazo y expiración por ciclo de vida.

Salida: mantener restic como respaldo principal y agregar **una** segunda copia de solo los dumps, con
`pg_dump | zstd | age -r <pública>`, a un bucket aparte con bloqueo (plan A2). No reemplazar restic.

### 2.5 No verificado

- Si el precio por identidad y el tope de 5 identidades aplican tal cual a una instancia autoalojada.
- «Public databases only» para la rotación en el plan Pro (apareció en un resumen, no en el texto de la página).
- Si el agente de Infisical documenta tmpfs o permisos de archivo: no aparece en su página.
- Si el permiso «Object Read & Write» de R2 incluye borrar (la página no lo dice; el README de `infra-contabo`
  lo da por hecho) y qué pasa con los objetos al quitar una regla de bloqueo.
- Rotación de tokens de Cloudflare Tunnel sin caída: no se consultó.
- Que `secrets:` de Docker Compose con origen `file:` monte en tmpfs y respete `mode`/`uid` fuera de Swarm: no
  se consultó. En rootless hay además un problema de mapeo de UID (plan A5, tarea 1).
- Todo lo que dependa del estado real del servidor: esta auditoría no se conectó a nada.

## 3. Tres riesgos de diseño y su salida

### 3.1 Rotar sola la clave de un índice ciego rompe las búsquedas

El índice de supresión de lead-finder es `v{n}:` + HMAC-SHA256(clave, contexto ‖ 0x00 ‖ SHA-256(correo
normalizado)) (`backend/app/core/crypto.py:36-37`, `backend/app/services/suppression.py:59-67`). El código ya se
defiende: si hay una huella de otra versión, aborta (`suppression.py:83-84`); si la clave no coincide con su
huella, aborta (`:86-89`). La migración repite el bloqueo (`migrations/versions/20261113_0013_suppression_hmac.py:125-128`).

El punto que la spec no ve: **la tabla guarda solo el resultado, no el correo ni su SHA-256**. No hay nada con
qué recalcular el índice bajo una clave nueva. Para este índice, «re-indexar» no existe; lo único posible es
convivir con varias versiones. Una «ventana de gracia» que se cierra dejaría sin efecto las bajas antiguas, y
eso reactiva contactos que pidieron no ser contactados (el propio repo lo trata como obligación legal:
`IC docs/dominio-hefesto-studio.md:416-430`).

Dos huecos del mecanismo actual, por si se toca: el arranque y `/ready` validan formato, no la huella contra la
base (`backend/app/main.py:57-65`, `health.py:30-31`); y mientras no exista fila de huella, un cambio de clave
no se detecta (`suppression.py:85-90`).

Clasificación propuesta:

| Clase | Secretos | Cómo se rota |
|---|---|---|
| **Rotable sin persona** (el valor no deja rastro persistente y admite dos válidos a la vez) | Contraseñas de aplicación de PostgreSQL y MariaDB; contraseña de Redis; firma HMAC del gateway y HMAC portal↔n8n; bearer del gateway (lista de hashes); llaves de acceso de R2/S3; token del túnel | Siempre en tres pasos: agregar el nuevo, cambiar el consumidor y verificar, retirar el viejo. Base: dos roles alternos. Redis: usuario ACL con dos contraseñas. HMAC: el verificador acepta actual y anterior. R2 y túnel: crear el nuevo, probar un respaldo o la conexión, revocar el viejo |
| **Rotable solo con procedimiento** (el valor queda incrustado en datos guardados) | Índices ciegos (`SUPPRESSION_HMAC_KEY`); `APP_KEY` de Laravel; `N8N_ENCRYPTION_KEY` (su rol prohíbe la rotación silenciosa: `IC roles/n8n/tasks/secretos.yml:7-8`); `SECRETS_KEY` de lead-finder; claves de repositorio restic; llaves age de SOPS; `ENCRYPTION_KEY` de Infisical si llegara a existir | Con ventana anunciada, respaldo previo y verificación posterior. Para el índice ciego: lectura con todas las versiones vigentes, escritura solo con la última, y la clave vieja se conserva en modo solo lectura mientras quede una fila de su versión. Nunca en un timer |
| **Irrotable desde el servidor** (el servidor no tiene la clave) | La clave con la que el usuario cifra su bóveda en `calify-fit` (se deriva de su contraseña en el navegador); las llaves privadas del depósito de secretos y de exportaciones (el servidor solo tiene la pública); la llave privada de los respaldos con age | Solo el titular: al cambiar su contraseña, su cliente vuelve a envolver su clave de datos. Lo ya cifrado con una llave pública vieja sigue cifrado con ella (`IC docs/rotacion-secretos.md:27`) |

Regla operativa: **un secreto entra a rotación automática solo si está en una lista de permitidos explícita.**
Todo secreto nuevo nace en la segunda clase hasta que alguien demuestre con un test que admite dos valores
válidos a la vez. Un acoplamiento a deshacer antes: la clave de supresión sirve también de raíz de respaldo para
los cubos de Redis si falta `SECRETS_KEY` (`crypto.py:105-123`).

### 3.2 Quién puede descifrar qué

Hoy: una sola llave age por servidor descifra **todo** el archivo de secretos de ese servidor (`IC .sops.yaml:4-5`),
y vive en el Xeon (`IC Makefile:21`). Quien la tenga tiene sudo, WireGuard, R2, claves restic, tokens y los
secretos de todas las islas.

La spec (sección 5.3) hace que n8n descifre estado y variables de Terraform con esa clase de llave. Eso
**deshace** algo ya construido y documentado: n8n no ve secretos, solo pide acciones de una lista blanca con
argumentos validados por regex y límite de ritmo (`IC README.md:884-907`); no tiene el token de Coolify
(`:1306-1308`); puede depositar secretos pero no leerlos (`IC roles/tenants_host/files/hefesto-secret-escrow:2-4`).
El modelo de amenazas del repo parte de que n8n puede estar comprometido (`IC README.md:1263-1265`).

Reparto mínimo propuesto:

| Llave age | Dónde vive la privada | Qué descifra | Quién la usa |
|---|---|---|---|
| Operador, por servidor (la actual) | Xeon y bóveda personal | Todo lo de ese servidor | El dueño, a mano, con Ansible |
| Respaldo offline (falta, plan A7) | Papel y pendrive cifrado, sin red | Lo mismo que la del operador | Nadie, salvo pérdida de la primera |
| Aprovisionamiento (nueva, solo cuando exista el autoescalado) | En el runner y en ningún otro sitio | **Un** archivo: credencial de la API del proveedor, plantilla de arranque, clave de un solo uso para unirse a la red | El runner de aprovisionamiento |
| Depósito, exportaciones y respaldos con age (existen las dos primeras) | Fuera del servidor | Lo que el servidor cifra y no puede leer | El dueño |

Y la forma de trabajar:

- `.sops.yaml` con una regla por ruta: el archivo de aprovisionamiento lleva dos destinatarios (runner y
  operador); el resto, solo operador y respaldo. La llave del runner no abre nada más.
- **n8n no descifra ni recibe salidas con secretos.** Pide «sumar un nodo», «quitar un nodo» o «estado» al
  runner por el mismo canal que ya usa con el despachador (certificado de cliente, lista blanca, ritmo).
- El tope de presupuesto y de cantidad de nodos lo aplica **el runner**, no n8n: un n8n comprometido no puede
  pedir más de lo que el runner tiene configurado.
- El estado de Terraform contiene secretos: queda en el runner, cifrado con su llave, y entra al respaldo.
- Límite que queda: quien tome el runner puede crear y destruir nodos hasta el tope y leer la clave de unión.
  Por eso esa clave debe ser de un solo uso y de vida corta.

Dicho sin rodeos: autoescalar VPS con Terraform no es necesario hoy para dos islas, y esta llave no hace falta
hasta que ese runner exista. Lo que sí toca ya es la llave de respaldo offline, que el diseño pide desde
septiembre y no está en `.sops.yaml`.

### 3.3 Respaldos en el servidor local compartido con otra entidad

El Xeon aloja también trabajo de otra entidad del dueño. Guardar ahí copias de Hefesto es aceptable solo con
estos controles, todos juntos:

1. **Solo texto cifrado, con llaves que el Xeon no tiene.** Los repositorios restic se copian tal cual (sus
   claves viven en SOPS y en la bóveda personal, no en el Xeon) y los dumps con age van a una llave pública cuya
   privada está offline. Corolario incómodo: **la restauración de prueba mensual no puede correr en el Xeon**,
   como pide la spec, porque necesitaría la clave. Debe correr en producción, en un contenedor efímero sin red
   (ya hay base para eso), y el Xeon se limita a comprobar presencia, tamaño y suma de los objetos.
2. **El Xeon tira; producción no empuja.** Producción no tiene credencial, ruta ni puerto hacia el Xeon para
   esto. El Xeon usa un token de R2 de **solo lectura** acotado al bucket de Hefesto. Es la propuesta que ya
   está escrita (`IC README.md:786-800`).
3. **Separación local.** Usuario de sistema propio, sin sudo ni shell; directorio 0700 con cuota; el token en
   un archivo 0600 de ese usuario. Fuera del rsync diario de `~/Dev`, que mezcla entidades
   (`ai-core/jobs/backup_verifier.py:9-12`), y fuera de cualquier respaldo de la otra entidad.
4. **Borrado.** `rclone copy --immutable` deja un superconjunto que nunca borra. Cuando un tenant se da de baja
   y se purgan sus respaldos (`IC README.md:770-784`), la copia del Xeon seguiría teniéndolos: hace falta un
   paso de purga también ahí, con registro, o la retención declarada en la política de privacidad no se cumple
   (`IC docs/lista-produccion-hefesto.md:88`).
5. **Aviso.** Alerta si la copia local tiene más de 48 horas, o si el Xeon estuvo apagado.

Lo que no se resuelve con controles: aunque el contenido sea ilegible, hay datos personales de clientes de
Hefesto, cifrados, en una máquina donde también se trabaja para un organismo público. Eso es una decisión de
gobierno de datos, no técnica. **Queda marcada como decisión del dueño** (sección 6, punto 2). La alternativa
sin Xeon es un segundo destino en otra nube; Hetzner ya está plantillado, con su bloqueo de objetos sin verificar.

## 4. Camino por etapas

Los planes son esquemas listos para sellar; ninguno está sellado ni ejecutado. Cada uno tiene 6 tareas o
menos. La verificación común de `infra-contabo` es `make test && make lint`.

### 4.1 Antes de la Etapa A: activaciones (sin código)

Pesan más que todo lo que sigue. Las hace el dueño; los pasos ya están escritos.

| Qué | Dónde está el procedimiento |
|---|---|
| Crear bucket y token de Hefesto, claves restic, `respaldos_activo: true`, primer respaldo y restauración probada de cada repositorio | `IC README.md:630-657`, `IC docs/lista-produccion-hefesto.md:76-84` |
| `respaldos_restaurar_activo: true` (timer mensual) | `IC README.md:677-679` |
| `alertas_envio_activo: true` y monitoreo con latido | `IC README.md:371`, `:516` |
| Probar las copias de la llave age y anotar el resultado | `IC README.md:29-43` |
| Crear la rama `main` del portal: los dos workflows la exigen y hoy no existe en el remoto | portal `.github/workflows/desplegar.yml:23,48` |

### 4.2 Etapa A: sin piezas nuevas (7 planes)

**A1 `respaldo-restauracion-con-carga` (infra-contabo, 4 tareas)**
1. `respaldo restaurar-prueba` carga cada dump en un contenedor efímero sin red (MariaDB o Postgres de la misma
   versión mayor) y falla si la carga falla. Test: stub de docker que devuelve error produce
   `RESTAURACION_FALLO motivo=carga`.
2. Umbral por dump: lista de tablas con mínimo de filas, declarada junto al dump. Test: conteo bajo el mínimo falla.
3. El contenedor y el directorio se destruyen siempre, también si el script se corta. Test con señal a mitad.
4. Retirar `restaurar-drill.yml` y los `failed_when: false` del rol `hefesto-portal`, o conectarlo a lo
   anterior. Test de estructura: ningún paso de verificación ignora su fallo.

**A2 `segunda-copia-inmutable` (infra-contabo, 5 tareas)**
1. Operación nueva `respaldo dump-age <repo>`: por cada dump, `pg_dump`/`mariadb-dump` → `zstd` → `age -r` con
   la pública instalada, a un bucket aparte, objeto con fecha. La privada nunca en el servidor. Test: el objeto
   no se abre sin la privada de prueba y sí con ella.
2. Variables del rol para ese bucket y su token propio; validación de que no sea el bucket ni el token de restic.
3. Documentar y probar en el servidor de ensayo: bloqueo de 30 días y expiración a 35. Criterio: borrar un
   objeto reciente devuelve 409.
4. Lado Xeon, **solo si el dueño lo aprueba**: script que tira con token de solo lectura, comprueba sumas y
   alerta por antigüedad; usuario y directorio propios; paso de purga por tenant.
5. Verificación de antigüedad del último objeto en el bucket bloqueado, con alerta inmediata.

**A3 `despliegue-verificado` (hefesto-scaffold y propagación a portal y lead-finder, 6 tareas)**
1. Extraer la verificación a un script único en el scaffold: espera a sano y sondea la ruta de disponibilidad
   real cada 5 s durante 90 s; un solo fallo aborta. Test con servidor falso que cae al segundo 30.
2. La vuelta atrás deja de usar `|| true`: tres salidas distintas (revertido y sano, revertido y enfermo, no
   se pudo revertir), cada una con su código. Test por rama.
3. Si la guarda falla, el job lo informa como «sin vuelta atrás posible» en vez de cortar en silencio.
4. Aviso al terminar con el resultado y, si hubo vuelta atrás, la frase «las migraciones no se deshacen».
   Solo nombres y estado, nunca salida de logs.
5. Fijar por digest las imágenes de terceros del compose de producción.
6. Propagar el script y el workflow al portal y a lead-finder (este debe comprobar las tres imágenes, no solo
   la del backend). Verificación: los tests del workflow de cada repo.

**A4 `limpieza-protege-ultima-buena` (infra-contabo, 3 tareas)**
1. `isla-limpieza` nunca borra la imagen anotada en `.ultima-revision` ni la que está en ejecución, aunque
   queden fuera de las N más recientes. Test: cuatro imágenes nuevas fallidas y la buena sobrevive.
2. El orden deja de depender del texto de la fecha: usa la marca de tiempo numérica.
3. Retención en GHCR para el POS (conservar 5 versiones) y limpieza equivalente en el Docker de root.

**A5 `secretos-como-archivos` (infra-contabo y hefesto-scaffold, 6 tareas)**
1. Ensayo en la VM, antes de escribir nada: comprobar desde dentro de un contenedor rootless, con el UID real
   de la app, que lee un secreto montado y que otro UID no. Resultado anotado. Sin esto el plan no sigue: el
   rol de n8n deja el archivo como `root:isla-<slug> 0640` y corre como `1000:1000`, y no consta que eso funcione.
2. El rol `islas` escribe un archivo por secreto (0400) además del `.env`, que pasa a llevar solo lo no secreto.
3. Contrato del scaffold: `secrets:` en el compose y lectura por `*_FILE`; la app falla al arrancar si un
   secreto llega por variable en producción.
4. Base y Redis leen su contraseña desde archivo (verificar el soporte en las imágenes fijadas).
5. Test: `docker inspect` de cada servicio no muestra ningún nombre de la lista de secretos.
6. Migrar el portal. Lead-finder en Coolify queda fuera: Coolify entrega variables y no archivos.

Sobre tmpfs: escribir los archivos en un tmpfs obliga a descifrar en cada arranque, o sea, a dejar una llave
age en el servidor junto al texto cifrado. La ganancia frente a un archivo 0400 en disco es pequeña y agrega un
modo de fallo al reiniciar. **No lo recomiendo hoy.** Archivo de solo lectura en disco, sin variable de
entorno, es el 90 % del beneficio.

**A6 `pos-despliegue-corregido` (infra-contabo y hefesto-pos, 5 tareas)**
1. Etiqueta inmutable obligatoria: quitar `latest` y agregar el assert que el default promete.
2. `DATABASE_URL`: hoy lleva `${POSTGRES_PASSWORD}` sin definir en la plantilla de infra
   (`IC roles/hefesto-pos/templates/docker-compose.yml.j2:42`) y un `$(cat ...)` literal en el repo
   (`docker/docker-compose.yml:29`). Componerla en el arranque leyendo el archivo.
3. `/api/health` comprueba la base; el despliegue vuelve a la etiqueta anterior si falla.
4. Las migraciones dejan de correr solas en cada arranque (`docker/entrypoint.sh:9-15`): paso aparte con
   respaldo previo verificado.
5. Sumar el POS al rol de respaldos y decidir si va a una isla rootless (hoy el rol usa el Docker de root).

**A7 `age-respaldo-y-registro` (infra-contabo, 3 tareas)**
1. Segundo destinatario (llave de respaldo offline) en cada regla de `.sops.yaml` y `sops updatekeys`. Test de
   estructura: toda regla tiene exactamente dos destinatarios. La llave la genera el dueño.
2. Alerta `ROTACION_VENCIDA` y `AGE_SIN_PROBAR`: un timer en el Xeon lee las fechas de las tablas y avisa. Sin
   esto la tabla de rotación es papel: hoy todas las filas dicen «sin registro».
3. Primera fila real en `docs/secretos-pruebas.md`.

**Disparador para pasar de A a B** (deben cumplirse las condiciones previas y al menos un disparador):

- Condiciones previas: tres restauraciones mensuales seguidas en verde; A5 aplicado en todas las islas; ninguna
  alerta `ROTACION_VENCIDA` abierta.
- Disparadores, cualquiera basta: (a) más de 5 clientes en Coolify o más de 8 islas, es decir, cuando aplicar
  secretos con Ansible sea el cuello de botella; (b) una segunda persona necesita leer secretos; (c) un cliente
  exige por contrato registro de lecturas; (d) existen nodos que arrancan sin operador y deben obtener
  secretos solos; (e) Coolify publica integración nativa. Los tres primeros y el último ya estaban escritos
  (`IC docs/superpowers/specs/2026-09-30-secretos-design.md:116-121`).

### 4.3 Etapa B: Infisical, todavía no (2 planes, condicionados)

Por qué no ahora: lo único que la spec le pide a Infisical y que hoy no existe es la rotación, y eso es de
pago. Lo gratuito no quita secretos del disco ni reduce llaves que custodiar; agrega tres servicios y una
clave raíz cuya pérdida deja ilegibles todos los secretos, en un único VPS sin respaldo activo todavía.

**B1 `infisical-piloto` (solo si se cumple un disparador, 5 tareas)**
1. Instancia en una isla propia, accesible solo por VPN, con su PostgreSQL y Redis; `ENCRYPTION_KEY` y
   `AUTH_SECRET` en SOPS y en la bóveda personal.
2. Respaldo de su base **y prueba de restauración con la clave** antes de cargar un solo secreto real.
3. Una isla piloto con el agente: plantillas a los mismos archivos de A5, de modo que la app no cambie.
4. Client secret del agente con usos limitados; medir qué pasa cuando Infisical está caído (las apps deben
   seguir arrancando con los últimos archivos).
5. Decisión escrita de seguir o retirar, con consumo medido de RAM y horas de operación.

**B2 `llaves-por-ambito-y-runner` (solo cuando exista el autoescalado, 4 tareas)**
1. Archivo y regla SOPS propios para el aprovisionamiento, con su llave.
2. Runner con lista blanca de tres acciones y tope de nodos y de gasto aplicado en el runner.
3. n8n llama al runner por el canal del despachador; test: n8n no puede obtener ninguna salida con secretos.
4. Estado de Terraform cifrado y respaldado.

**Disparador para pasar de B a C:** en realidad C no depende de B. C1 y C2 se pueden hacer sobre SOPS + age.
B solo abarata C si se compra la licencia. Dispara C cualquiera de estos: el primer tenant de pago con datos
personales en producción; una exposición de credenciales; un contrato que fije edad máxima de credenciales.
Condición previa: A3 en verde (una rotación mala debe poder volver atrás) y A1 en verde.

### 4.4 Etapa C: rotación (3 planes)

Primero rotación **guionada y probada** (`make rotar SECRETO=...`, la corre el dueño cuando la alerta vence).
Desatendida solo después de tres rotaciones guionadas sin incidente por tipo de secreto, y solo para la
primera clase de la tabla de 3.1.

**C1 `rotacion-credenciales-de-datos` (5 tareas)**
1. Dos roles alternos por aplicación en PostgreSQL y MariaDB, con un rol dueño de los objetos.
2. Redis con usuario ACL propio en vez de `requirepass`.
3. Guion de tres pasos (agregar, cambiar y verificar, retirar) con vuelta atrás si la verificación falla.
4. Las apps releen el archivo de A5 al reiniciar sus procesos de trabajo; test de que no se pierden peticiones.
5. Ensayo completo en la VM antes de producción.

**C2 `rotacion-firmas-y-tokens` (4 tareas)**
1. Firma HMAC del gateway con clave actual y anterior, con los vectores compartidos.
2. Unificar el patrón con el HMAC portal↔n8n que ya lo tiene.
3. Llaves de R2: crear, probar un respaldo, revocar. Con una persona delante: automatizarlo exige un token
   capaz de crear tokens en el servidor, que es peor que el problema.
4. Token del túnel: verificar primero en la documentación oficial si admite dos conectores durante el cambio.

**C3 `indice-ciego-multiversion` (hefesto-lead-finder, 4 tareas)**
1. Configuración con varias claves por versión; lectura con todas, escritura con la última.
2. `check_key` acepta el conjunto declarado de versiones y sigue abortando ante una no declarada.
3. Arranque y `/ready` comparan la huella contra la base, no solo el formato.
4. Procedimiento escrito: la clave vieja no se borra mientras exista una fila de su versión, y corregir
   `docs/security.md:276-280`, que aún describe SHA-256 plano.

Resumen: 7 planes en A, 2 en B (condicionados), 3 en C.

## 5. Dónde la spec pide más de lo necesario o algo imposible

| Punto de la spec | Problema | Qué hacer |
|---|---|---|
| 4.3: llave age de respaldos «gestionada por Infisical» | La llave que abre los respaldos viviría dentro del sistema que se respalda. Si se pierde el servidor, se pierden Infisical y la llave | Llave pública en el servidor, privada offline |
| 4.3: «bucket inmutable con versionado» en R2 | R2 no tiene versionado de objetos; tiene bloqueo por reglas, que un administrador puede quitar | Bloqueo por plazo en un bucket aparte para dumps; restic sin bloqueo |
| 4.3: restauración mensual en el Xeon | Exige la clave de descifrado en una máquina compartida con otra entidad | Restaurar en producción, en efímero sin red; el Xeon solo comprueba sumas |
| 4.3: destino adicional en Contabo Object Storage | Mismo proveedor que la producción: no protege de perder la cuenta | Omitirlo. Tres copias son producción, R2 y una tercera fuera de ambos |
| 3.2: doble clave con ventana de gracia para índices ciegos | No hay ventana posible si solo se guarda el resultado | Multiversión permanente (C3) |
| 3.2: tmpfs y 0400 para todos los secretos | Obliga a descifrar en cada arranque con una llave en el mismo disco | Archivo de solo lectura, sin variables (A5) |
| 4.2: tasa de 5xx en Prometheus durante la ventana | No hay Prometheus. Montar Prometheus, Loki, Grafana, OTel y Wazuh para dos islas es operar más monitoreo que producto | Ventana de sondeo de disponibilidad (A3). Prometheus cuando haya tráfico que medir |
| 5.3: n8n descifra con SOPS + age | Retrocede respecto del aislamiento actual | Runner acotado (3.2) |
| Principio 4: cómputo sin estado | Las islas tienen su base en disco y está bien así a esta escala | Dejarlo como objetivo, no como regla |
| 3.2: Infisical desde el día uno | La función que lo justifica es de pago | Etapa B con disparadores |

## 6. Decisiones que solo puede tomar el dueño

1. **Encender los respaldos y las alertas en producción**, y cuándo. Es lo primero; sin eso el resto es teoría.
2. **Si el Xeon guarda copias de Hefesto**, dado que aloja trabajo de otra entidad. Alternativas: aceptarlo con
   los cinco controles de 3.3; usar una segunda nube (Hetzner) como tercera copia; o quedarse con R2 más el
   bucket bloqueado y asumir el riesgo de perder la cuenta de Cloudflare.
3. **Dónde vive la llave privada de los respaldos con age** y la llave de respaldo de SOPS: papel, pendrive
   cifrado, bóveda personal, o las tres. Y generarlas.
4. **Si la restauración mensual corre en producción** (recomendado) o si prefiere una máquina efímera en el
   Xeon con la clave inyectada a mano cada vez.
5. **Infisical: mantener la decisión del 2026-09-30** y aceptar los disparadores de 4.2, o comprar licencia.
   Si alguna vez se compra, confirmar antes con el proveedor el precio para autoalojado.
6. **Rotación: guionada con alerta de vencimiento** (recomendado) o desatendida, y con qué frecuencias. La
   tabla actual dice anual para casi todo y nunca se ha cumplido.
7. **Plazo de retención del bucket bloqueado** (propuesta: 30 días) y su coherencia con la retención declarada
   en la política de privacidad; incluye aceptar que durante ese plazo un dato no se puede borrar aunque el
   titular lo pida. Conviene verlo con el abogado.
8. **El POS**: si pasa a una isla rootless y entra al rol de respaldos antes de su piloto, o sigue aparte.
9. **Canal de avisos**: correo (lo que existe) o además Telegram (lo que pide la spec). Nunca contenido de
   logs ni datos, solo estado y nombres.
10. **Autoescalado con Terraform**: si se construye ahora. De eso depende que la llave de aprovisionamiento y
    el runner (B2) tengan sentido.

## 7. Hallazgos colaterales

- `hefesto-pos` versiona en `origin/main` el archivo `.superpowers/minimax/flujo-smoke-02/invocacion.txt`,
  que según la búsqueda contiene listados de directorios de `~/Dev`. No se abrió. Conviene revisarlo y, si
  corresponde, sacarlo del historial.
- Documentación del POS con comandos que imprimen secretos: `docker exec ... cat /run/secrets/pos_bearer_token`
  (`DEPLOY-CHECKLIST.md:206`) y `sops --decrypt ... | head -10` (`:128`).
- El rol `hefesto-portal` afirma que corre después de `islas` y `respaldos` en `site.yml`
  (`IC roles/hefesto-portal/tasks/main.yml:3-4`), pero no figura ahí (`IC playbooks/site.yml:22-50`). Tampoco
  el rol `n8n`.
- Los dumps de Postgres entran a restic ya comprimidos con gzip (`pg_dump -Fc`, `IC roles/respaldos/files/respaldo:167,170`),
  lo que probablemente estropea la deduplicación entre días. Sin medir; se resolvería con `-Z0`.
