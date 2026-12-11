# Factibilidad: K3s + autoescalado en Contabo (spec Motor Hefesto v2026.11, quinta versión)

**Fecha:** 2026-11-14 · **Alcance:** investigación y diseño. No se tocó ningún repo, nube ni API.
**Punto de partida leído:** spec maestra (quinta versión: Cloudflare Pages + Tunnels, Infisical, auto-rollback, limpieza de imágenes y respaldos a R2/S3; estas cuatro últimas piezas las audita otro informe y aquí solo se suman al costo y al camino por etapas, secciones 3 a 5) e `infra-contabo` en `origin/main` (`dafe306`): un VPS, Ansible + SOPS, Docker de root para Coolify, islas con dockerd rootless, WireGuard propio, Caddy de borde, despachador `ops-dispatch` con TLS mutuo para n8n, Uptime Kuma, restic a R2, auditd/AIDE/rkhunter/fail2ban.

**Método y su límite.** Todos los datos se consultaron el 2026-11-14 en fuentes primarias, pero a través de una herramienta que resume cada página con un modelo intermedio: las citas son fragmentos. Antes de tomar una decisión de dinero sobre un dato (sobre todo H1–H9), abrir la URL y leerla. Nada de esta tabla viene de memoria; lo que no se pudo confirmar está en la tabla 2.

## Conclusión en siete líneas

1. **El autoescalado de nodos no ahorra en Contabo.** Se factura por meses prepagados, sin prorrateo documentado; `terraform destroy` solo pide la cancelación. Crear un nodo por un pico cuesta más que tener un nodo fijo todo el mes.
2. **El agente «K3s rootless» que se une al clúster no existe hoy.** Rootless es experimental y la documentación dice que multinodo no está soportado. Un clúster K3s de varios nodos es con root, endurecido a nivel de pod.
3. **Wazuh solo pide un VPS entero** (8 GiB, 4 vCPU, 50 GB), que es justo el tamaño del plan más chico. El stack de observabilidad de la spec no cabe junto a la producción.
4. **Las réplicas de `cloudflared` no son un balanceador.** Dan disponibilidad; Cloudflare dice que no reparten carga y desaconseja autoescalarlas. La spec pide lo contrario (HPA sobre `cloudflared`).
5. **«Reconstruir Astro al instante con un Deploy Hook» tiene techo:** 500 builds al mes en el plan gratuito, uno a la vez. Los datos que cambian seguido deben leerse de la API en ejecución.
6. **Lo que ya existe en `infra-contabo` es más maduro que lo que la spec propone reemplazar.** El camino sensato conserva casi todo y llega a K3s solo cuando un segundo nodo de cómputo sea necesario.
7. **Infisical autoalojado suma otros 16 GB según su propia guía**, y sus funciones de rotación y secretos dinámicos son de planes de pago. Respaldos a R2, limpieza de imágenes y SOPS + age ya existen en el repo: esa parte de la quinta versión está casi hecha.

---

## 1. Hechos verificados (fecha de consulta de todos: 2026-11-14)

### Contabo: proveedor Terraform, API y facturación

| # | Dato | Fuente |
|---|---|---|
| H1 | El proveedor `contabo/contabo` existe en el Registry, **tier `community`** (no «official» ni «partner»), publicado por el namespace del propio hosting. Última versión **0.1.44, 2026-07-16**; sigue en 0.1.x desde 2022. | https://registry.terraform.io/v1/providers/contabo/contabo |
| H2 | Cadencia irregular: unos 10 meses sin release entre 0.1.32 (2025-05) y 0.1.40 (2026-03); nada desde julio. Repo no archivado, 21 issues/PR abiertos, PR externos de oct–nov 2026 sin respuesta, issues abiertos desde 2024. | https://api.github.com/repos/contabo/terraform-provider-contabo · `/commits` · `/issues?state=open` |
| H3 | Recursos: `contabo_instance`, `_instance_snapshot`, `_image`, `_secret`, `_private_network`, `_object_storage`, `_object_storage_bucket`, `_firewall`, `_tag`, `_tag_assignment`. `contabo_instance` acepta `user_data` (cloud-init) y `period` en meses. | https://raw.githubusercontent.com/contabo/terraform-provider-contabo/main/docs/resources/instance.md |
| H4 | **`terraform destroy` llama a `CancelInstance` y borra el ID del estado sin esperar.** No destruye la máquina en ese momento. | https://raw.githubusercontent.com/contabo/terraform-provider-contabo/main/contabo/resource_instance.go |
| H5 | La creación hace polling **sin tope de tiempo** mientras el estado sea `PROVISIONING`/`INSTALLING`: un pedido retenido cuelga el `apply`. Issues abiertos: destroy con 422 en instancias adoptadas (#38), cambio de `product_id` que no hace nada (#56), `user_data` que se pierde (#49). | mismo archivo · https://github.com/contabo/terraform-provider-contabo/issues/38 |
| H6 | La API permite crear (`POST /v1/compute/instances`, `period` obligatorio, `userData`) y cancelar (`POST …/{id}/cancel`, «at any time», con `cancelDate`). No dice que la cancelación sea inmediata ni que devuelva dinero. | https://api.contabo.com/ |
| H7 | **Contrato por meses (1, 3, 6 o 12), renovación automática por el mismo periodo, pago por adelantado.** Mínimo 1 mes. | https://contabo.com/en/legal/terms-and-conditions/ · https://contabo.com/en/vps/ |
| H8 | **Cargo de instalación de €2,00** en Cloud VPS 4 con contrato de 1 mes («Monthly €5.50, One-Time €2.00, Due Today €7.50»). Sin cargo a 3 meses o más. | https://contabo.com/en-us/vps/cloud-vps-4c/ |
| H9 | Reembolso solo en dos ventanas: 14 días desde el **inicio del contrato** y 72 horas tras una renovación automática, **pidiéndolo a soporte**; puede aplicar un cargo administrativo. Ninguna es prorrateada ni automatizable. | https://contabo.com/blog/kb/103000285149-can-i-get-a-refund/ · https://contabo.com/blog/kb/103000327506-my-service-was-automatically-renewed-can-i-cancel-it/ |
| H10 | Precios (tarifa efectiva a 24 meses): Cloud VPS 4 (4 vCPU, 8 GB, 100 GB) €4,40; VPS 6 (6 vCPU, 12 GB) €6,00; VPS 8 (8 vCPU, 24 GB) €11,20; VPS 12 (12 vCPU, 48 GB) €20,00. VPS 4 a 1–6 meses: €5,50; a 12 meses: €4,68. | https://contabo.com/en-us/pricing/ |
| H11 | Aprovisionamiento: «a few minutes after payment clears», **sin plazo garantizado**; existe verificación manual de identidad que puede retener un pedido. | https://contabo.com/en-us/vps/ · https://contabo.com/blog/kb/103000348466-why-do-i-need-to-verify-my-purchase/ |
| H12 | Las credenciales de API son cuatro (client id/secret de **cuenta**, usuario y contraseña de API). Se pueden limitar con roles (`apiPermission`, `resourcePermission` por tags). Hay límite de tasa (429) sin cifra publicada. | https://api.contabo.com/ · https://docs.contabo.com/docs/account-management/user-management/ |
| H13 | Red privada: add-on **de pago por instancia** (€2,29–2,73/mes por VPS), una región por red; activarla exige reinicio y, en hosts no compatibles, **reinstalación con pérdida de datos y cambio de IP**. | https://contabo.com/en-us/private-networking/ · https://docs.contabo.com/docs/network-services/private-networking/ |

### Contabo Object Storage

| # | Dato | Fuente |
|---|---|---|
| H14 | Basado en Ceph; «not fully compatible with AWS S3 API» (sin access logging). Soporta multipart, versioning, lifecycle, Object Lock, bucket policies y URLs prefirmadas. | https://contabo.com/blog/kb/103000275459-is-contabo-object-storage-compatible-with-s3-storage/ · https://docs.contabo.com/docs/storage/object-storage/index.md |
| H15 | **Límites por cliente: 3 millones de objetos** (ampliable a pedido), 100 buckets, **250 peticiones/s**, **10 MB/s de ancho de banda por defecto**, objetos de hasta 5 TB. | https://contabo.com/en-us/object-storage/ · https://help.contabo.com/en/support/solutions/articles/103000411100-object-storage-limits-and-how-to-expand-your-capacity |
| H16 | Desde €2,49/mes, en tramos de 250 GB, tráfico incluido. **Sin downgrade**, uno por ubicación, se cancela «at the next possible date». Triple réplica, sin cifra de durabilidad. | https://contabo.com/en-us/object-storage/ · https://api.contabo.com/ |
| H17 | Un objeto público que vuelve a privado puede seguir accesible hasta una hora por caché. | artículo de límites de H15 |

### K3s

| # | Dato | Fuente |
|---|---|---|
| H18 | Rootless sigue **experimental**: «Running Rootless Servers (Experimental)»; el flag `--rootless` también en `k3s agent`. Estable actual: v1.37.2+k3s1 (2026-11-03). | https://docs.k3s.io/advanced · https://docs.k3s.io/cli/agent · https://github.com/k3s-io/k3s/releases |
| H19 | **«Multi-node rootless clusters, or multiple rootless k3s processes on the same node, are not currently supported.»** La sección rootless solo documenta servidores. Mantenedores (2023–2024): haría falta desarrollo en K3s y flannel; la IP del nodo no es alcanzable desde otros nodos. | https://docs.k3s.io/advanced · https://github.com/k3s-io/k3s/discussions/9869 · https://github.com/k3s-io/k3s/discussions/7615 |
| H20 | Requisitos rootless: cgroup v2 puro, delegación obligatoria (`Delegate=cpu cpuset io memory pids`), unidad `systemd --user`, `newuidmap`/subuid, perfil AppArmor en Ubuntu. Red por slirp4netns («slirp is slow»); puertos bajo 1024 se desplazan +10000; el driver de puertos por defecto oculta la IP de origen. | https://docs.k3s.io/advanced · https://rootlesscontaine.rs/getting-started/common/cgroup2/ · https://rootlesscontaine.rs/caveats/ |
| H21 | Almacenamiento por defecto: local-path, que **ata el pod al nodo** donde está el volumen. | https://docs.k3s.io/add-ons/storage |
| H22 | Clúster repartido por WireGuard: documentado (`--flannel-backend=wireguard-native`, `--node-external-ip`), con root. Advertencias: la latencia puede afectar la salud del clúster y **«Embedded etcd is not supported in this type of deployment.»** | https://docs.k3s.io/networking/distributed-multicloud |
| H23 | metrics-server viene incluido. HPA no actúa si los contenedores no declaran `resources.requests`; métricas propias (latencia) exigen un adaptador aparte. | https://docs.k3s.io/installation/packaged-components · https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/ |
| H24 | NetworkPolicy: K3s trae un controlador embebido (kube-router netpol); funciona con el CNI por defecto. | https://docs.k3s.io/networking/networking-services |
| H25 | Datastore: SQLite por defecto y solo con un servidor. Alta disponibilidad: 3 o más servidores con etcd embebido (número impar) o 2+ con base externa. Mínimos: servidor 2 núcleos/2 GB, agente 1 núcleo/512 MB. | https://docs.k3s.io/datastore · https://docs.k3s.io/datastore/ha-embedded · https://docs.k3s.io/installation/requirements |
| H26 | Sin plano de control no se puede crear, actualizar ni reprogramar pods; los que ya corren siguen. Un nodo sin contacto se marca no sano a los 50 s y sus pods se desalojan a los 5 min; si **todos** los nodos pierden contacto, el controlador no desaloja. | https://kubernetes.io/docs/tasks/debug/debug-cluster/ · https://kubernetes.io/docs/concepts/architecture/nodes/ |
| H27 | No existe proveedor de cluster-autoscaler para este hosting. Sus valores por defecto sirven de referencia: 10 min tras agregar antes de quitar, 10 min de nodo ocioso, umbral 0,5, tope `max-nodes-total`. | https://github.com/kubernetes/autoscaler/tree/master/cluster-autoscaler/cloudprovider · `…/cluster-autoscaler/FAQ.md` |

### Cloudflare: Tunnel, Access, Load Balancing y Pages

| # | Dato | Fuente |
|---|---|---|
| H28 | Réplicas de `cloudflared`: «for availability and failover». **«Replicas do not support traffic steering (such as round-robin or hash-based routing).»** La petición va a la réplica geográficamente más cercana; si falla, se reintenta con otra sin garantía de cuál. | https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/configure-tunnels/tunnel-availability/ |
| H29 | Máximo 25 réplicas activas por túnel, 1.000 túneles por cuenta. Cada réplica abre 4 conexiones. Apagado con SIGTERM: espera peticiones en curso hasta 30 s (`--grace-period`). | https://developers.cloudflare.com/cloudflare-one/account-limits/ · `…/cloudflared-parameters/run-parameters/` |
| H30 | **«We do not recommend using `cloudflared` in autoscaling setups»**: reducir réplicas corta las conexiones de usuarios. En Kubernetes: un Deployment de `cloudflared` (2 réplicas) apuntando a un Service interno. | https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/deployment-guides/kubernetes/ |
| H31 | No hay chequeo de salud del servicio detrás de cada réplica: con `cloudflared` vivo y origen caído la respuesta es 502. | `…/cloudflare-tunnel/troubleshoot-tunnels/common-errors/` |
| H32 | Balanceo real exige el add-on Load Balancing («starting at $5/mo») con **un túnel distinto por nodo**; réplicas del mismo túnel cuentan como un solo endpoint, y el monitor no comprueba el servicio de atrás. | `…/cloudflare-tunnel/routing-to-tunnel/public-load-balancers/` · https://www.cloudflare.com/plans/network-cdn/ |
| H33 | Límites del proxy: cuerpo de petición 100 MB (Free/Pro), 200 MB (Business); **timeout de lectura 125 s** (error 524), solo ampliable en Enterprise; SSE necesita `Content-Type: text/event-stream`; gRPC no va por hostname público. | https://developers.cloudflare.com/fundamentals/reference/connection-limits/ · `…/error-413/` · https://developers.cloudflare.com/tunnel/troubleshooting/ |
| H34 | Un mismo túnel sirve hostnames públicos y red privada. Con Access, **el origen debe validar el JWT** (o `cloudflared` con «Protect with Access»). Zero Trust gratuito: 50 usuarios. | `…/cloudflare-tunnel/use-cases/smb/` · `…/http-apps/self-hosted-public-app/` · https://www.cloudflare.com/plans/sase-zero-trust/ |
| H35 | «Anyone with access to the token will be able to run the tunnel.» Rotación sin corte con 2 o más réplicas. | `…/configure-tunnels/remote-tunnel-permissions/` |
| H36 | **Pages, builds por mes: Free 500 · Pro 5.000 · Business 20.000. Concurrentes (por cuenta): 1 · 5 · 20. Timeout 20 min.** Archivos por sitio: 20.000 (Free), 100.000 (pago); 25 MiB por archivo; 100 proyectos por cuenta. Planes: Pro $20–25/mes, Business $200–250/mes. | https://developers.cloudflare.com/pages/platform/limits/ · https://www.cloudflare.com/plans/network-cdn/ |
| H37 | Deploy Hook: «Every time a request is sent to your Deploy Hook, a new build will be triggered», sin autenticación adicional. La documentación no describe cola, deduplicación ni cancelación. | https://developers.cloudflare.com/pages/configuration/deploy-hooks/ |
| H38 | Cloudflare recomienda Workers para proyectos nuevos («Start new projects with Workers»). **El adaptador de Cloudflare de Astro ya no soporta Pages**: server islands y render bajo demanda implican Workers. Un Astro 100 % estático sigue funcionando en Pages. | https://developers.cloudflare.com/pages/ · https://docs.astro.build/en/guides/integrations-guide/cloudflare/ |
| H39 | Astro: en sitio estático el `fetch` corre una vez, en el build; para datos que cambian, componente de cliente o `server:defer`. | https://docs.astro.build/en/guides/data-fetching/ · https://docs.astro.build/en/guides/server-islands/ |

### Observabilidad y automatización

| # | Dato | Fuente |
|---|---|---|
| H40 | **Wazuh todo-en-uno, 1–25 agentes: 4 vCPU, 8 GiB, 50 GB.** Por componente (mínimo): manager 2 GB, indexer 4 GB, dashboard 4 GB. Docker: 8 GB en el host y `vm.max_map_count=262144`. | https://documentation.wazuh.com/current/quickstart.html · `…/deployment-options/docker/wazuh-container.html` |
| H41 | Grafana: mínimo 512 MB y 1 núcleo. Loki monolítico: hasta ~20 GB/día. Alloy (logs): 1 núcleo y 120 MiB por MiB/s. Prometheus, Loki, Alloy y OTel Collector **no publican mínimo de RAM**. | https://grafana.com/docs/grafana/latest/setup-grafana/installation/ · https://grafana.com/docs/loki/latest/get-started/deployment-modes/ · https://grafana.com/docs/alloy/latest/introduction/estimate-resource-usage/ |
| H42 | **Promtail llegó a fin de vida el 2026-03-02**: «you must migrate to Alloy or another supported client». | https://grafana.com/docs/loki/latest/send-data/promtail/ |
| H43 | n8n: referencia 320 MB–2 GB; modo cola exige Redis y Postgres. Execute Command viene deshabilitado desde 2.0. Aprobación humana por Telegram con lista de aprobadores; **exige que n8n sea alcanzable desde internet por HTTPS**. | https://docs.n8n.io/hosting/scaling/queue-mode/ · `…/n8n-nodes-base.executecommand/` · `…/n8n-nodes-base.telegram/message-operations` |
| H44 | n8n acumula fallos críticos de ejecución de código: CVE-2026-21858 (10.0, sin autenticar), CVE-2025-68613 (9.9), CVE-2026-21877 (9.9), CVE-2025-68668 (9.9), y avisos «High» del 28-oct y 13-nov-2026. | https://github.com/advisories/GHSA-v4pr-fm98-w9pg · https://github.com/n8n-io/n8n/security/advisories |
| H45 | El estado de Terraform y los planes guardados contienen secretos en texto plano. El bloqueo en backend S3 es opcional (`use_lockfile`, por defecto `false`) y en S3 no-AWS es «best effort», sin garantías. `prevent_destroy` no protege si se borra la configuración. Auto-approve «only with non-critical infrastructure». OpenTofu cifra estado y plan de forma nativa. | https://developer.hashicorp.com/terraform/language/state/sensitive-data · `…/language/backend/s3` · `…/tutorials/automation/automate-terraform` · https://opentofu.org/docs/language/state/encryption/ |
| H47 | **Infisical autoalojado, despliegue pequeño:** aplicación 2 núcleos y 4 GB por contenedor (recomienda 2 o más contenedores); PostgreSQL «2 vCPU / 8 GB RAM / 100 GB Disk»; Redis «2 vCPU, 4 GB RAM, and 30GB SSD». Son recomendaciones, no mínimos duros. | https://infisical.com/docs/self-hosting/configuration/requirements |
| H48 | Infisical: el núcleo es MIT y gratis de autoalojar, pero **la rotación de secretos empieza en el plan Pro ($20–23 por identidad al mes) y los secretos dinámicos en Advanced ($40–46)**. Detalle en el informe del otro subagente. | https://infisical.com/pricing |
| H49 | Cloudflare R2: $0,015 por GB-mes, sin cobro de salida, 10 GB gratis. Detalle en el informe del otro subagente. | https://developers.cloudflare.com/r2/pricing/ |
| H46 | `kubectl drain` respeta PodDisruptionBudgets y un PDB mal puesto lo cuelga para siempre; se drena un nodo a la vez. | https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/ · `…/configure-pdb/` |

## 2. No verificado

| Punto | Por qué importa | Cómo cerrarlo |
|---|---|---|
| Si cancelar una instancia por API la apaga de inmediato o al fin del periodo pagado | No cambia el costo (ya está pagado), sí el diseño del scale-in | Leer el artículo de ayuda de cancelación (pedía login) o preguntar a soporte |
| Reembolso prorrateado al cancelar antes | No aparece en ninguna fuente; tampoco una negación literal | Pregunta escrita a soporte |
| Si la ventana de 14 días permite usar nodos «de prueba» repetidos | Sería el único resquicio para picos cortos; depende de soporte y de un cargo administrativo | No diseñar sobre esto |
| Tiempo real de creación de un VPS por API en la cuenta del dueño | La spec promete nodo sirviendo en menos de 3 min | Medirlo una vez con un nodo real; no hay garantía publicada |
| Si la verificación manual aplica a pedidos posteriores por API | Podría colgar un `apply` (H5) | Soporte |
| Tamaño (vCPU/RAM) del VPS actual | Define cuánto margen queda antes de la Etapa 2 | `nproc` y `free -h` en el servidor |
| Precio a 1 mes de Cloud VPS 6 en adelante; si los precios incluyen impuestos | Cálculo fino | Configurador web |
| Id del add-on de red privada al crear por API | Solo si se usa red privada en vez de WireGuard | Prueba |
| Soporte de `If-None-Match` (bloqueo de estado) en el Object Storage de Contabo | Estado de Terraform seguro | Prueba: la segunda escritura del lock debe dar 412 |
| CORS y SSE-C en Contabo Object Storage; si 250 req/s es por cuenta o por bucket | Subida directa desde el navegador | Prueba |
| NetworkPolicy en K3s rootless | Irrelevante si se descarta rootless multinodo | — |
| Latencia máxima tolerada entre servidor y agentes K3s | K3s no publica cifra | Medir el enlace Xeon–Contabo |
| Si un Deploy Hook consume cuota y si Pages encola o cancela builds seguidos | Dimensionar el debounce | Probar en un proyecto de ensayo |
| Si Direct Upload (`wrangler pages deploy`) descuenta de la cuota de builds | Alternativa de construir en CI propio | Solo hay una respuesta de foro antigua que dice que no |
| Desglose de precios de Load Balancing (orígenes incluidos, consultas) | Costo si se llega a necesitar | Panel de Cloudflare |
| Tiempo de detección de un conector `cloudflared` muerto de golpe | Corte visible al perder un nodo | Prueba de apagado en ensayo |
| Wazuh manager sin indexer ni dashboard | Versión liviana | La documentación no lo afirma ni lo niega |
| Consumo real de Infisical en una instalación de una persona | La guía solo da tallas recomendadas (H47); el uso real será menor | Medirlo en la VM de ensayo antes de reservarle un nodo |
| Si las funciones de pago de Infisical (H48) aplican igual a la instancia autoalojada sin licencia | Decide si la «rotación automática» de la spec es gratis | Lo cierra el informe del otro subagente |
| Que `kubectl rollout undo` no se dispara solo ante un despliegue fallido | La spec lo da como automático | Documentación de Deployments (no consultada aquí) |
| Timeout de 125 s del proxy | La herramienta leyó 125 s; el valor histórico era 100 s | Releer la página |

---

## 3. Veredicto por pieza

| Pieza de la spec | Veredicto | Por qué |
|---|---|---|
| Proveedor Terraform `contabo/contabo` | **Viable con condiciones** (solo operado a mano) | Funciona y cubre lo necesario, pero es `community`, versión 0.1.x, sin respuesta a PR, con polling sin tope y un destroy que solo cancela. La spec lo llama «oficial»: no lo es en el Registry. |
| Autoescalado de nodos (`Prometheus → n8n → terraform apply/destroy`) | **No recomendable hoy** | La facturación mensual prepagada anula el ahorro (ver 3.1). El tiempo de alta no está garantizado. Es la pieza más cara de construir y la que menos devuelve. |
| K3s rootless multinodo (agente rootless por cloud-init) | **No recomendable hoy** | Experimental y explícitamente no soportado en multinodo (H18–H19). |
| K3s con root, pods endurecidos | **Viable con condiciones** | Cumple `runAsNonRoot`, raíz de solo lectura, `drop ALL` y NetworkPolicy a nivel de pod. Se pierde el «demonio sin root» de la spec §3.1; es una decisión del dueño. |
| HPA | **Viable** dentro de K3s | metrics-server viene incluido. Exige `requests` en todos los pods; escalar por latencia pide un adaptador más. Con un solo nodo no agrega capacidad, solo reparte la que hay. |
| NetworkPolicy para las «islas de red» | **Viable** | Controlador embebido en K3s. |
| Plano de control en el Xeon | **No recomendable** | Depende de un enlace doméstico; K3s advierte sobre latencia y no soporta etcd embebido en ese esquema. Si cae, no hay despliegues, HPA ni reprogramación. Además el Xeon ya carga CI de otras entidades. Mejor: servidor K3s en un VPS, Xeon como respaldo y CI. |
| Alta disponibilidad del plano de control | **No recomendable hoy** | Pide 3 servidores. Con un servidor y SQLite respaldado, la caída del plano de control no bota lo que ya corre. |
| Cloudflare Tunnel para las APIs | **Viable** | Gratis en todos los planes, sin puertos abiertos, encaja con lo que ya hay. Condiciones: límite de 100 MB y 125 s por petición, y el token es una credencial sensible. |
| «Load Balancer = réplicas de `cloudflared`» | **Viable con condiciones** | Da disponibilidad, no balanceo (H28). En K3s el reparto lo hace el Service interno. **No poner HPA sobre `cloudflared`** (H30): 2 réplicas fijas. |
| Cloudflare Load Balancing | **No hace falta hoy** | Solo si se quiere balanceo real entre nodos sin K3s. |
| Tunnel + Access para el backoffice | **Viable con condiciones** | El origen debe validar el JWT; 50 usuarios gratis. La spec pone VPN y Access a la vez: elegir uno por servicio. |
| Frontend en Cloudflare Pages | **Viable con condiciones** | Bien para Astro estático. Para render en servidor el adaptador de Astro ya exige Workers, que es además lo que Cloudflare recomienda para proyectos nuevos. |
| Deploy Hook por cada cambio de dato | **Viable con condiciones** | Solo para contenido estructural, con debounce y tope diario (ver 3.2). «Al instante» no existe: un build tarda minutos. |
| Contabo Object Storage | **Viable con condiciones** | Sirve para archivos estáticos y respaldos. Para blobs pequeños y frecuentes de muchos clientes, el tope de 3 millones de objetos por cuenta y los 250 req/s son el límite real. Sin downgrade. |
| Prometheus + Grafana + Loki + Alloy | **Viable con condiciones** | En nodo aparte o con retención corta. Usar Alloy; Promtail está muerto (H42). |
| OpenTelemetry Collector (trazas) | **No recomendable hoy** | Sin backend de trazas definido en la spec y sin usuarios que lo justifiquen. |
| Wazuh | **No recomendable hoy** | 8 GiB y 4 vCPU para duplicar lo que ya hacen auditd, AIDE, rkhunter y fail2ban en el repo. |
| Infisical autoalojado con rotación automática | **No recomendable hoy** | 16 GB recomendados (H47) para reemplazar SOPS + age, que ya funciona; la rotación y los secretos dinámicos son de pago (H48). Además pasa a ser un punto único de falla: sin Infisical no arranca ningún servicio. |
| Auto-rollback tras desplegar | **Viable con condiciones** | En compose: script de despliegue que espera `/readyz` y vuelve a la etiqueta anterior (las islas ya guardan 3 imágenes para eso). No cubre migraciones de base de datos: el rollback de código con esquema ya migrado es el caso que rompe. |
| Limpieza de imágenes (3 a 5 versiones) | **Viable** | Ya existe en las islas (timer semanal, 3 por repositorio). Falta extenderla al registro privado y al Xeon. |
| Respaldos cifrados a R2 y S3 con copia local | **Viable** | El rol `respaldos` (restic a R2, prueba de restauración, segunda copia local) ya está escrito y apagado. Un segundo destino S3 es configuración. |
| n8n como orquestador con poder sobre infraestructura | **Viable con condiciones** | Solo a través del despachador con lista blanca que ya existe, nunca con Terraform ni credenciales del proveedor dentro de n8n (ver sección 6). |

### 3.1 La cuenta del autoescalado

- Nodo fijo Cloud VPS 4 a 12 meses: **€4,68/mes**.
- Nodo creado por el bucle (contrato de 1 mes, el único que tiene sentido para algo «temporal»): **€7,50 al crearlo** (H8) y queda pagado el mes completo, se use 3 horas o 30 días.
- `terraform destroy` no devuelve nada: evita la renovación (H4, H9).

Un solo pico al mes ya cuesta 60 % más que tener ese nodo siempre encendido. Dos picos, más del triple. El «ahorro notificado por Telegram» de la spec sería falso. Lo que sí tiene sentido en este proveedor: **comprar capacidad por meses con una decisión humana** y cancelarla antes de la renovación si sobró.

Escalar hacia arriba es además más barato que hacia los lados: pasar de VPS 4 a VPS 8 triplica la RAM (8 → 24 GB) por €6,80 más al mes, sin clúster.

### 3.2 La cuenta de los Deploy Hooks

| Plan | Builds/mes | Promedio sostenible | Intervalo mínimo entre builds |
|---|---|---|---|
| Free | 500 | ~16 al día | uno cada ~90 min |
| Pro ($20–25/mes) | 5.000 | ~166 al día | uno cada ~9 min |

Los builds concurrentes se cuentan por cuenta (uno en Free): con varios sitios de clientes, los builds hacen fila. Un comerciante que edita 30 precios seguidos no puede disparar 30 builds. Consecuencias de diseño:

- **Debounce obligatorio** (la spec ya lo menciona): ventana de agrupación de varios minutos, un build en curso como máximo por proyecto, y un contador diario que corte antes de agotar la cuota.
- **Precios, stock, horarios y disponibilidad: leerlos de la API en ejecución** desde una isla React (`client:load`), con caché corta en el Gateway. No pasan por un build.
- **Build solo para lo estructural**: página nueva, vertical nueva, cambio de plantilla.
- Si un cliente necesita HTML fresco del servidor (SEO de catálogo), eso es Astro en Workers con `server:defer`, no Pages (H38).

---

## 4. Costo operativo para una sola persona

| Pieza | Qué hay que saber | Qué hay que mantener | Qué se rompe a las 3 a. m. |
|---|---|---|---|
| Lo actual (compose, islas, Ansible) | Ya se sabe | Parches del host, imágenes fijadas por digest, respaldos | Un contenedor caído, disco lleno. Diagnóstico con `docker ps` y `journalctl`. |
| `cloudflared` | Túneles, rutas, tokens | Rotar el token, actualizar el binario | Token vencido o revocado: todo el sitio da 1033. Origen caído con conector vivo: 502. |
| Pages + Deploy Hooks | Cuotas, debounce | El contador de builds, el token de despliegue | Cuota agotada a mitad de mes: el contenido deja de actualizarse sin error visible para el cliente. Un build roto deja la versión anterior. |
| Segundo nodo fijo | Replicación o separación de datos, WireGuard entre nodos | Dos hosts que parchar, deriva entre ambos | Enlace entre nodos caído; la base en un nodo y la app en otro sin verse. |
| K3s (un servidor, con root) | Kubernetes de verdad: manifiestos, probes, requests/limits, PDB, RBAC, ingress, CoreDNS, certificados internos | Una versión menor nueva cada ~4 meses, respaldo del datastore, traducir cada compose a manifiestos | Pods en `Pending` o `CrashLoopBackOff`, DNS interno, certificado vencido, disco del datastore. El diagnóstico tiene tres capas más que hoy. |
| K3s rootless | Todo lo anterior más userns, slirp4netns, cgroups delegados | Una configuración que casi nadie corre | Fallos que no tienen respuesta publicada, porque es experimental. |
| Plano de control en el Xeon | Lo anterior más enrutamiento por un enlace doméstico | Luz, internet y hardware de la casa como parte de producción | Corte del proveedor de internet de casa: producción sigue sirviendo pero no se puede desplegar, escalar ni recuperar un pod. |
| HPA | Requests bien medidos | Ajuste de umbrales | Oscilación de réplicas; sin capacidad en el nodo, pods `Pending`. |
| Bucle de Terraform | Terraform, estado remoto, cloud-init, API del proveedor, drenado | Proveedor 0.1.x, credenciales, imagen base, estado | Un `apply` colgado (H5), un nodo pagado que nunca se unió, un nodo cancelado con datos, estado bloqueado o corrupto, un cargo no esperado. |
| Prometheus + Grafana + Loki + Alloy | PromQL, LogQL, reglas de alerta | Retención, disco, cuatro servicios que actualizar | Disco lleno por logs; el monitoreo caído sin que nadie avise (por eso el chequeo externo que ya existe debe quedarse). |
| Wazuh | Reglas, decoders, afinado de falsos positivos | Indexer tipo OpenSearch, 50 GB, agentes en cada nodo | Indexer sin memoria; una avalancha de alertas a Telegram. |
| n8n | Workflows, credenciales | **Parchar en días, no en semanas** (H44) | Un workflow que se queda esperando; una vulnerabilidad nueva con n8n expuesto por el webhook de Telegram. |

| Infisical + su Postgres + su Redis | Modelo de proyectos, identidades de máquina, agente u operador | Tres servicios más, su clave raíz (que no puede vivir dentro de Infisical), sus respaldos | Infisical o su base caídos: ningún contenedor que reinicie obtiene sus secretos. Una rotación a medias deja la app con la clave vieja y la base con la nueva. |
| Auto-rollback | Qué cambios son reversibles | El script y sus pruebas | Rollback en bucle; código anterior contra un esquema ya migrado. |
| Limpieza de imágenes | Nada nuevo | Un timer | Borra la imagen a la que había que volver, si la retención cuenta etiquetas y no versiones que funcionaron. |
| Respaldos R2 + S3 + local | restic, claves, restauración | Dos destinos, tres copias, la prueba mensual | El respaldo falla en silencio durante semanas; por eso la alerta de «último respaldo correcto» importa más que el respaldo. |

**Dependencia circular a evitar (spec §4.3):** si la llave `age` de los respaldos la «gestiona Infisical» y el respaldo de Infisical se cifra con esa misma llave, perder Infisical es perder todos los respaldos. La llave de respaldos y la clave raíz de Infisical deben vivir fuera de Infisical (SOPS y copia fuera de línea, como hoy).

**Suma de RAM del stack de observabilidad de la spec, con cifras oficiales:** Wazuh 8 GiB + Grafana 0,5 GB + n8n 0,3–2 GB ≈ 9–10,5 GB, **antes** de Prometheus, Loki, Alloy y OTel Collector (sin mínimo publicado; estimación propia, no verificada: 1,5–3 GB más entre los cuatro en carga pequeña). Con K3s servidor (2 GB) son 12–15 GB. No cabe en un Cloud VPS 4 ni comparte bien un VPS con la producción: **exige nodo aparte**. Sin Wazuh ni OTel, el resto (Prometheus + Grafana + Loki + Alloy + n8n) es del orden de 3–5 GB (estimación) y sí puede convivir en un VPS de 12–24 GB.

**Con Infisical (quinta versión).** Su guía recomienda para un despliegue pequeño 4 GB (aplicación, un contenedor) + 8 GB (PostgreSQL) + 4 GB (Redis) = **16 GB, 6 vCPU y ~130 GB de disco**; 20 GB si se siguen los dos contenedores recomendados (H47). Sumado:

| Bloque | RAM | Origen |
|---|---|---|
| Wazuh + Grafana + n8n | 9–10,5 GB | oficial |
| Prometheus + Loki + Alloy + OTel Collector | 1,5–3 GB | estimación propia |
| Infisical + PostgreSQL + Redis | 16–20 GB | oficial (recomendado, no mínimo) |
| K3s servidor | 2 GB | oficial |
| **Total de plataforma, sin una sola aplicación de cliente** | **28–36 GB y 13 o más vCPU** | |

Eso es un Cloud VPS 12 (48 GB, €20/mes) dedicado solo a herramientas, o dos VPS 8. En la práctica Infisical con un usuario consumirá mucho menos que su talla recomendada (no verificado: medirlo), pero aun a la cuarta parte son 4–5 GB más y tres servicios más que operar. La versión mínima que este informe recomienda (Prometheus + Grafana + Loki + Alloy + n8n, secretos con SOPS + age) queda en 3–5 GB.

---

## 5. Camino por etapas

Regla: no se pasa de etapa por calendario, sino por el disparador. Cada etapa deja el sistema en un estado operable por una persona.

### Etapa 0 — Lo que hay (hoy)
- **Qué es:** un VPS, Ansible + SOPS, islas rootless, Coolify para tenants, WireGuard, Caddy de borde, despachador con lista blanca, Uptime Kuma, restic a R2, auditoría e integridad. Varias piezas con interruptor apagado.
- **Qué se construye:** nada nuevo. Activar lo que ya está escrito: monitoreo, **respaldos restic a R2 con prueba de restauración y segunda copia local** (cubre casi todo el §4.3 de la spec), y la limpieza de imágenes de las islas. Secretos: SOPS + age, como hoy.
- **Qué NO:** nada de K3s, Terraform ni stack de observabilidad.
- **Disparador para pasar:** primer servicio de la spec listo para recibir tráfico real.

### Etapa 1 — Endurecer y observar lo mínimo
- **Qué se construye:**
  - `cloudflared` como servicio del host o de una isla (2 procesos), y cierre de 80/443 hacia internet cuando todo pase por el túnel.
  - Frontend Astro estático en Pages; datos cambiantes por islas que leen la API; Deploy Hook con debounce y tope diario.
  - Backoffice por VPN (ya existe) o por Access con validación de JWT; elegir uno.
  - `/healthz` y `/readyz` en cada servicio, logs JSON.
  - Observabilidad mínima: Prometheus + Grafana + Loki + **Alloy** con retención corta (7–15 días), alertas a Telegram por el canal que ya existe. Chequeo externo desde el Xeon, que ya está.
  - **Auto-rollback en compose:** el despliegue espera `/readyz` y, si falla, vuelve a la etiqueta anterior y avisa por Telegram. Las migraciones de base de datos se escriben compatibles hacia atrás o el rollback no se ofrece para ese despliegue.
  - Segundo destino de respaldo (S3) y alerta de «último respaldo correcto». Limpieza de imágenes también en el registro y en el Xeon.
  - Medir: CPU, RAM, disco y latencia p95 por servicio. Sin estos números las etapas siguientes son a ciegas.
- **Qué NO:** Wazuh, OTel Collector, Infisical, K3s, segundo nodo, Terraform.
- **Se conserva:** todo. Solo cambia el borde (Caddy pasa a ser interno detrás del túnel).
- **Alternativa al crecer:** subir de plan el mismo VPS (hasta 12 vCPU / 48 GB por €20/mes) antes de pensar en un segundo nodo.
- **Disparador para pasar:** primer cliente pagando **y** una de estas dos: el VPS sobre 70 % de CPU o RAM sostenido una semana en el plan más grande que se quiera pagar, o un compromiso de disponibilidad con un cliente que un solo servidor no puede cumplir.

### Etapa 2 — Dos nodos fijos, a mano
- **Qué se construye:**
  - Segundo VPS dado de alta con el mismo playbook (el repo ya soporta varios servidores).
  - Separación por función antes que réplica: **nodo de datos** (Postgres, Redis, respaldos) y **nodo de cómputo** (APIs, gateway, workers). Es lo que la spec ya llama «nodo dedicado» de base de datos.
  - WireGuard entre ambos (ya existe el rol). Evita el add-on de red privada y su riesgo de reinstalación (H13).
  - Blobs en almacenamiento de objetos, para que el cómputo quede sin estado de verdad.
  - Observabilidad se muda al nodo con más holgura o a un tercero pequeño.
- **Qué NO:** K3s, HPA, Terraform automático. El alta de un nodo es un `make bootstrap` con una persona mirando.
- **Se conserva:** todo el Ansible, las islas, los respaldos, el despachador.
- **Disparador para pasar:** se necesita un **segundo nodo de cómputo** (no de datos), o los despliegues sin corte y el reparto entre nodos se están resolviendo con scripts propios que ya duelen.

### Etapa 3 — K3s
- **Qué se construye:**
  - Servidor K3s **en un VPS de Contabo**, con root, SQLite y respaldo del datastore al Xeon. Agentes en los nodos de cómputo, unidos por WireGuard.
  - Cargas sin estado como Deployments con `runAsNonRoot`, raíz de solo lectura, `drop ALL`, `requests`/`limits`, probes y PDB. NetworkPolicy replicando las islas de red de la spec.
  - `cloudflared` como Deployment de 2 réplicas fijas hacia el Service del Gateway.
  - HPA por CPU en Gateway y APIs.
  - Auto-rollback pasa a ser el del clúster (probes + deshacer el rollout desde el pipeline). Secretos de SOPS a Secrets de Kubernetes al desplegar.
  - **Infisical solo si se cumple su propio disparador** (no el de la etapa): una segunda persona necesita acceso a secretos, o la rotación manual de credenciales por cliente ya no es manejable. Va en un nodo de plataforma, con su clave raíz y la llave de respaldos fuera de él.
  - **Postgres, Redis y Odoo se quedan fuera del clúster**, en el nodo de datos con compose, como hoy.
- **Qué NO:** rootless, plano de control en casa, alta disponibilidad del plano de control, Terraform automático.
- **Se conserva:** endurecimiento del host, WireGuard, firewall, respaldos, auditoría, el despachador, el nodo de datos completo. **Se reescribe:** el despliegue de las aplicaciones sin estado (de compose a manifiestos) y el borde. Las islas rootless siguen para lo que no entre al clúster (n8n, runners).
- **Disparador para pasar:** la cantidad de nodos cambia más de una vez por trimestre, o dar de alta un nodo a mano toma más tiempo del que cuesta automatizarlo.

### Etapa 4 — Alta de nodos asistida (lo que queda del «autoescalado»)
- **Qué se construye:**
  - Terraform u OpenTofu para describir los nodos, con estado cifrado y bloqueado, ejecutado desde el Xeon.
  - Prometheus detecta saturación sostenida → n8n envía a Telegram una **propuesta** con el costo → una persona aprueba → el despachador ejecuta un verbo fijo (`nodo-agregar`) que aplica un plan ya revisado.
  - Baja de nodo: manual, antes de la fecha de renovación, con recordatorio automático.
- **Qué NO:** destrucción automática, bucle cerrado sin humano. Solo tendría sentido en un proveedor con cobro por hora, y eso es otra decisión.
- **Se conserva:** todo lo de la Etapa 3.

---

## 6. Seguridad del bucle automático

| Riesgo | Por qué es real aquí | Control estándar |
|---|---|---|
| n8n comprometido con poder de crear y destruir | Cuatro fallos críticos de ejecución de código en un año (H44); el webhook de aprobación lo expone a internet (H43) | n8n nunca tiene Terraform ni credenciales del proveedor. Solo puede pedir verbos fijos al despachador (el patrón ya existe en el repo). Execute Command queda bloqueado. |
| Secretos en el estado y en los planes | Texto plano (H45); el cloud-init lleva token de K3s, llave WireGuard y token de túnel | Estado remoto cifrado, fuera de n8n; tokens de unión de un solo uso o de vida corta; rotar el token de túnel tras cada alta. |
| Estado sin bloqueo | El bloqueo en S3 no-AWS no está garantizado (H45) | Probarlo antes; si falla, un solo ejecutor con candado local. |
| Credenciales de la API del proveedor | Son de cuenta y pueden comprar | Usuario de API con rol restringido (H12), guardado solo en el ejecutor. |
| Destruir un nodo con datos | `destroy` cancela sin preguntar; local-path ata datos al nodo (H21) | Datos fuera de los nodos de cómputo; `prevent_destroy` en el nodo de datos; la baja nunca es automática. |
| Bucle de escalado y costo desbocado | Cada alta es un mes prepagado; un umbral mal puesto compra nodos | Tope duro de nodos, enfriamiento de 10 min o más tras cada alta (H27), máximo un alta por día, aprobación humana con el monto a la vista. |
| `apply` colgado | Polling sin tope (H5) | Timeout externo y alerta; nunca reintentar a ciegas, porque cada intento puede ser otro pedido. |
| Drenado que no termina | PDB mal configurado (H46) | `--timeout` en el drenado y revisión humana. |

---

## 7. Dónde la spec es más de lo necesario hoy

| La spec pide | Lo que da el mismo resultado práctico |
|---|---|
| Bucle Terraform que crea y destruye nodos | Subir de plan el VPS (un clic, €6,80 más al mes por triplicar la RAM) o agregar un nodo fijo a mano con el playbook actual. En este proveedor el bucle cuesta más de lo que ahorra. |
| K3s desde el primer día | Compose en islas, que ya está endurecido y ensayado. K3s recién aporta con dos o más nodos de cómputo. |
| Agente K3s rootless | No existe en multinodo. K3s con root y pods sin privilegios. |
| Plano de control en el Xeon | Servidor K3s en un VPS de €4–6 al mes. El Xeon queda para respaldos y CI, sin ser punto de falla de producción. |
| HPA sobre `cloudflared` | Dos réplicas fijas. Cloudflare lo desaconseja de forma explícita. |
| Cloudflare Load Balancer | Túnel con dos conectores; el reparto lo hace el proxy interno. |
| Wazuh Manager | auditd + AIDE + rkhunter + fail2ban + alertas a Telegram, que ya están en el repo, sin 8 GiB adicionales. |
| OpenTelemetry Collector y trazas | Logs JSON con un id de petición propagado por el Gateway. Trazas cuando haya un problema de latencia que los logs no expliquen. |
| Loki + «Alloy/Promtail» | Solo Alloy. |
| Build de Pages por cada cambio de dato | Islas que leen la API; build solo para cambios estructurales. |
| Contabo Object Storage para blobs de bóveda pequeños y frecuentes | Mientras sean pocos, una tabla en Postgres o el almacenamiento de objetos que ya se usa para respaldos. Revisar cuando el volumen lo pida, mirando el tope de 3 millones de objetos. |
| Infisical autoalojado con su Postgres y Redis | SOPS + age (ya en uso) y archivos `0400` en `tmpfs`. La rotación se hace con un procedimiento escrito y un recordatorio; lo «automático» de Infisical es además de pago (H48). |
| n8n descifrando el estado de Terraform con SOPS + age (§5) | Le da a n8n la llave `age`, que abre todos los secretos del repositorio. n8n no debe tenerla; solo pide verbos al despachador. |
| Respaldo a R2 **y** a Contabo S3 **y** al Xeon desde el día uno | R2 + copia local ya cumplen 3-2-1 y están escritos. El segundo bucket cuando haya datos de clientes que lo justifiquen. |
| «Nodo sirviendo en menos de 3 minutos» | No hay dato que lo respalde. No prometerlo en ningún contrato. |
| VPN **y** Cloudflare Access para el backoffice | Uno por servicio. Dos perímetros son dos cosas que fallan y que hay que mantener. |

---

## 8. Decisiones que solo puede tomar el dueño

1. **Rootless o Kubernetes multinodo.** No se pueden tener ambos hoy. ¿Se acepta K3s con root y pods sin privilegios, o el demonio sin root es innegociable y entonces no hay K3s multinodo?
2. **Quedarse en Contabo sabiendo que no hay elasticidad por hora**, o abrir la puerta a un proveedor con cobro por hora para el cómputo elástico. Con Contabo, «autoescalar» pasa a ser «comprar por meses con aprobación».
3. **Dónde vive el plano de control**: un VPS (recomendado) o el Xeon. Incluye decidir si la producción de la empresa puede depender de una máquina que también corre trabajo de otras entidades.
4. **Tope de gasto mensual en infraestructura** y cuántos nodos como máximo. Sin esa cifra no se puede diseñar ningún límite.
5. **Qué disponibilidad se va a prometer a clientes.** Es lo único que justifica el segundo nodo antes de que la carga lo pida.
6. **Wazuh sí o no.** Si hay una exigencia de cliente o de norma que pida un SIEM, cambia el veredicto y hay que presupuestar un nodo para él.
7. **Pages o Workers para el frontend.** Si se va a necesitar render en servidor, empezar en Workers evita una migración.
8. **Plan de Cloudflare** (Free o Pro): fija la cuota de builds y por lo tanto la frecuencia de publicación que se puede ofrecer.
9. **Backoffice por VPN o por Access**, servicio por servicio; y si n8n puede quedar expuesto por un webhook para las aprobaciones de Telegram.
10. **Dónde van los blobs de clientes**: Contabo Object Storage, el almacenamiento que ya se usa para respaldos, o Postgres mientras sean pocos. Implica jurisdicción de los datos (Ley 21.719) y debe quedar escrito.
11. **Infisical sí o no, y cuándo.** Si entra, aceptar que es un punto único de falla nuevo y decidir si se paga el plan que trae la rotación.
12. **Dónde vive la llave de los respaldos.** Recomendado: fuera de Infisical.
13. **Si la spec se corrige** en los puntos que no resisten los hechos: «proveedor oficial», «K3s rootless» en el agente, «menos de 3 minutos», HPA sobre `cloudflared`, Promtail, el ahorro por `terraform destroy`, n8n con la llave `age`, y la llave de respaldos dentro de Infisical.
