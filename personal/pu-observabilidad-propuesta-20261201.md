# Plataforma unificada: operación y continuidad, brecha y propuesta (1-dic-2026)

**Alcance.** Solo lectura. Leí el spec `2026-11-30-plataforma-unificada-design.md` (§5.4–§5.6, §8, §9, §10, §12), el
anexo de contratos (§3, informe de estado del nodo), la auditoría `auditoria-hefesto-infra-contabo-20261201.md` (IC-01 a
IC-14) e `infra-contabo` `origin/main` @ 3f3bf55 (solo `git show` de defaults y cabeceras). No me conecté a ningún
servidor ni descifré nada. Las fuentes externas van en §6; lo que es de terceros o no confirmé en el sitio oficial va
marcado. **«Decisión de César»** = compromete plata o una promesa a clientes. El resto es propuesta técnica para quien
lleve D7 (infra-contabo) o Central.

---

## 0. Resumen

1. **Lo más barato es encender, no construir.** `infra-contabo` ya trae respaldos restic a R2 con chequeo semanal y
   restauración de prueba mensual, Uptime Kuma fijado por digest, latido, envío de alertas por correo, sondeo externo
   desde el Xeon, guardia de deriva y métricas del host. En Contabo todo está en `false` (IC-01, IC-08) o solo en
   ensayo. Encender lo que existe cierra la mitad de la brecha a costo casi cero.
2. **La «restauración probada» de hoy no prueba lo que promete §5.6.** `respaldo restaurar-prueba` restaura archivos en
   el mismo nodo y compara tamaños. No carga el volcado en un motor, no levanta la app y no corre en «un entorno
   aparte». Demuestra que los bytes vuelven, pero no que la isla vuelve a funcionar.
3. **El nodo no puede medir su propia caída.** El informe del anexo §3 lo emite el agente, y mientras Central viva en
   el mismo Contabo, la página de estado se cae con él. La disponibilidad se tiene que observar desde fuera de Contabo
   y de Central.
4. **D13 promete restauración a un punto en el tiempo, pero nada archiva el registro de transacciones.** El RPO real de
   cualquier plan sería de 24 h, y eso solo después de encender los respaldos.
5. **Punto único de fallo no declarado: la cuenta de Cloudflare.** Ahí viven el DNS, el WAF y los respaldos en R2. Si
   la suspenden, se pierden la operación y la copia a la vez; a Railway le pasó con Google Cloud en mayo de 2026.

---

## 1. Lo que ya existe y su estado en Contabo

| Pieza | Estado en Contabo | Nota |
|---|---|---|
| Respaldo restic → R2 (`roles/respaldos`), retención por plan, `check --read-data-subset 5%` semanal | `respaldos_activo: false` (IC-01) | Coolify y Supabase sin declarar |
| Restauración de prueba mensual (`respaldo restaurar-prueba`) | `respaldos_restaurar_activo: false` | Solo archivos, en el mismo host (B6) |
| Simulacro del portal (`restaurar-drill.yml`) | No funciona y nada lo llama (IC-12) | Borrar o rehacer |
| Copia en Hetzner Object Storage | Plantillada y apagada | El comentario dice «Object Lock NO VERIFICADO» |
| Uptime Kuma + latido push por minuto (`roles/monitoreo`) | Ambos `false` | Corre en el mismo VPS: no ve la caída total |
| Envío de alertas por Resend (`roles/alertas_envio`) | `false` (IC-08) | Ya tiene la lista de tipos inmediatos |
| `scripts/chequeo-externo.sh` (Xeon) | Existe | Mide `app.kraftdo.cl` y `nfc-api.kraftdo.cl`, no portal, Central ni islas |
| `hefesto-deriva`, acción `host-metrics` | Solo en ensayo | Deriva solo de contenedores Coolify; métricas sin proyección ni dato por isla |
| `alerta-disco.timer` | Log local que nadie lee | IC-08 |

---

## 2. Brechas

Formato de cada brecha: **Spec** · **Auditoría** · **Los mejores** · **Propuesta** · **Costo/Fase** · **Hecho cuando**.

### B1. Objetivos de servicio por plan (disponibilidad, RPO, RTO), declarados y medidos

- **Spec:** §5.6 y §8 dicen «se declaran por plan», pero sin cifras ni medición. §6.1 no habla de disponibilidad.
  El punto en el tiempo de D13 no tiene implementación.
- **Auditoría:** con IC-01, el RPO real hoy es infinito.
- **Los mejores:**
  - Google SRE separa indicador (SLI), objetivo (SLO) y contrato (SLA). El presupuesto de error es 100 % − SLO y, si
    se agota, se frenan los cambios. Con poco tráfico recomienda sondeo sintético.
  - Supabase da SLA del 99,9 % con créditos **solo en Enterprise**, excluye el mantenimiento avisado y declara el RPO
    por producto: respaldo diario «hasta 24 h», PITR de 2 minutos.
- **Propuesta:** publicar objetivos, no un SLA con créditos. Valores a decidir (**decisión de César**):
  - **Disponibilidad:** 99,5 % mensual (≈ 3,6 h) en todo plan de pago. Con un solo nodo, Premium se diferencia por RPO
    y RTO, no por disponibilidad.
  - **RPO:** Básico 24 h (D13). Intermedio y Premium 6 h, con volcado cada 6 h. Premium baja a 15 min cuando exista
    archivado continuo.
  - **RTO:** Básico 1 día hábil, Intermedio 8 h hábiles. Premium 4 h hábiles, sin publicar hasta tener cobertura (§9).

  Medición: la disponibilidad, con sondeo de 1 minuto desde fuera (B4), en 30 días y sin contar el mantenimiento
  avisado con 48 h; la calcula Central, nunca el nodo. El RPO es `ahora − ultimo_respaldo_en`. El RTO es la duración
  de la última restauración completa (B6). Se agregan al anexo §3 `ultima_restauracion_tipo` y
  `ultima_restauracion_duracion_s`. La isla que agota su presupuesto del mes sale de las oleadas que no son de
  seguridad (M5).
- **Costo/Fase:** declarar es chico; medir, mediano. Ambos en PU-3. Se muestran en PU-7 (R6/R10).
- **Hecho cuando:** §6.1 trae la tabla; Central calcula la disponibilidad a 30 días por isla con el sondeo externo; un
  test con un respaldo de hace 30 h marca el RPO incumplido y baja el producto a `a_pedido`.

### B2. Estado real por isla, visible para el cliente

- **Spec:** §5.6 nombra la tarjeta «Estado» y deja el diseño a R6. No dice qué hacer si el informe está atrasado, ni
  muestra incidentes o mantenimientos.
- **Auditoría:** sin latido ni alertas (IC-08), hoy no hay ningún dato real que mostrar.
- **Los mejores:** Fly.io separa la página pública de una página de estado **personalizada dentro del panel de cada
  organización**, con los eventos de host que afectan a sus apps. Le sumó los incidentes públicos para que no haya que
  mirar dos lugares.
- **Propuesta:** una tarjeta por producto con estado, versión y disponibilidad a 30 días contra el objetivo; último
  respaldo («hace 5 h»); última restauración probada (fecha, tipo, resultado, duración); incidentes y mantenimientos
  de esa isla. Si el informe tiene más de 1 h, dice «sin datos desde HH:MM», nunca el último estado bueno. Lleva filtro por
  organización y prueba de IDOR (§10).
- **Costo/Fase:** chico. Una versión de texto en PU-3 y el diseño en PU-7.
- **Hecho cuando:** pasa el test de IDOR; con un informe de hace 61 minutos la tarjeta dice «sin datos»; los valores
  coinciden con el informe guardado.

### B3. Página de estado pública e historial de incidentes

- **Spec:** R6 «cuando exista», sin promesa en Básico (§9). No dice dónde vive; si vive en Central, cae con Central y
  con el nodo.
- **Auditoría:** el Kuma de `roles/monitoreo` corre en el mismo VPS, y `chequeo-externo.sh` lo reconoce por escrito.
- **Los mejores:** Render y Fly.io tienen página pública por componente. Railway publica un informe por incidente (8
  entre septiembre de 2025 y octubre de 2026, incluido un ataque con variables de clientes expuestas). Fly.io lleva un
  «Infra Log» casi semanal. Atlassian recomienda la página de estado como canal principal, con plantillas listas antes.
- **Propuesta:** alojar la página **fuera de Contabo y de Central**. Dos caminos verificados (**decisión de César**):
  - **(a) Uptime Kuma en un VPS mínimo de otro proveedor.** Ofrece varias páginas de estado, dominio propio y avisos por
    Telegram, y su imagen ya está fijada en `roles/monitoreo`.
  - **(b) Upptime.** Corre en GitHub Actions cada 5 minutos, usa issues como incidentes, publica en GitHub Pages y es
    MIT. Cuesta cero, pero exige una excepción a «todo el CI al Xeon» y un repositorio público.

  Componentes públicos: Sitio, Panel e ingreso, Plataforma de islas (por nodo) y Respaldos. **Nunca islas por nombre**,
  porque revelaría la cartera de clientes. El historial lleva fecha, duración, componentes, resumen y posmortem (B13).
- **Costo/Fase:** chico. Va en PU-3, para que exista en la primera venta aunque no se prometa.
- **Hecho cuando:** en el S1 (B8), con Contabo apagado, la página responde y marca la caída en menos de 3 minutos, y
  hay un incidente de prueba publicado.

### B4. Sondeo externo e interno

- **Spec:** §5.6 pide latido; el anexo §3 trae `smoke_ok` y `latidos_atrasados`. No dice desde dónde se observa ni
  quién vigila al vigilante.
- **Auditoría:** IC-08 (latido apagado; el Xeon «solo mide disponibilidad HTTP»), IC-11 (los contenedores de las
  islas no se vigilan). Además, `chequeo-externo.sh` todavía apunta a nombres de KraftDo.
- **Los mejores:** sondeo sintético con ventana larga y corta (Google SRE). Kuma y Healthchecks hacen de «interruptor
  de hombre muerto». Healthchecks es libre (BSD) y su plan gratis alojado cubre 20 chequeos.
- **Propuesta:** tres capas.
  1. **Externa:** cada minuto, desde el punto de B3: `/up` de cada isla con palabra clave, `/up` de Central,
     descubrimiento OIDC y vencimiento de TLS a 14 días.
  2. **Push:** monitores para cada respaldo diario, la restauración mensual, el informe del agente (cada 5 min) y el
     latido de los timers de alertas (ya hecho, apagado).
  3. **Vigilante del vigilante:** el sondeo hace ping a Healthchecks alojado; si el sondeo muere, llega un correo.

  El Xeon queda como segunda vista, con los nombres reales. `alerta-contenedores` recorre también los dockerd rootless
  (arreglo de IC-11).
- **Costo/Fase:** chico. PU-3, como condición de venta (D7).
- **Hecho cuando:** el bats de `chequeo-externo` falla si faltan `portal` y Central; detener la isla de ensayo da **un**
  aviso en menos de 3 minutos y otro al volver; apagar el VPS del sondeo dispara el correo de Healthchecks.

### B5. Alertas que llegan a una persona (Telegram: solo estado y nombres)

- **Spec:** §5.6 dice «sin alertas no se vende nada con SLA». D7 pide Telegram solo con estados.
- **Auditoría:** IC-08. Todo acaba en `/var/log/alertas-seguridad.log` del mismo host, y root puede borrarlo.
- **Los mejores:** Google SRE avisa de inmediato solo lo que gasta el presupuesto en horas (2 % en 1 h, 5 % en 6 h). Lo
  lento queda como ticket para el día hábil siguiente.
- **Propuesta:**
  - **Telegram inmediato:** plataforma o Central caídos, isla caída tras 2 sondeos, respaldo de más de 26 h,
    restauración fallida, disco lleno en menos de 48 h, nodo sin informe por 1 h, y seguridad (AIDE, SSH desde una red
    desconocida, contenedor riesgoso, deriva).
  - **Resumen diario por correo** con lo demás. Resend ya está hecho.
  - **Formato cerrado:** `[hefesto] <componente|isla-slug> <ESTADO> desde HH:MM (código)`. Lo arma un único formateador
    con una lista de campos permitidos. Un bats rechaza IP, correo, RUT, URL con consulta y texto de log. En Kuma la
    plantilla de Telegram es propia, no la de fábrica, que incluye el error HTTP.
  - Solo se avisa al cambiar de estado, con umbral de 2 fallos.
  - Qué despierta de noche lo decide César (**decisión de César**). Propuesta: solo plataforma caída o riesgo de
    pérdida de datos.
- **Costo/Fase:** chico. Ahora, antes de PU-3.
- **Hecho cuando:** `alertas_envio_activo` y `monitoreo_latido_activo` en `true` en `group_vars/contabo` (pasa el test
  de IC-08); un fallo de respaldo inducido en ensayo llega a Telegram con el formato cerrado; pasa el bats del
  formateador.

### B6. Respaldo cifrado fuera del servidor, restauración probada y evidencia para el cliente

- **Spec:** §5.6 pide respaldo de menos de 26 h y restauración de menos de 35 días «en un entorno aparte y con evidencia
  guardada», con Central primero. No define qué cuenta como restauración.
- **Auditoría:** IC-01 (apagados con datos personales en producción); IC-12 (el simulacro no funciona y deja un
  volcado en `/tmp`). En el código, `restaurar-prueba` solo restaura archivos en el mismo nodo (`--verify` + tamaños).
- **Los mejores:** en GitLab 2017 ningún mecanismo de respaldo sirvió y reconstruyeron en ~18 h desde una copia de 6 h;
  de ahí su prueba automática de restauración. PlanetScale y Heroku restauran en una rama o base nueva, y PlanetScale
  protege respaldos contra el borrado. CISA pide copias cifradas y fuera de línea, probadas en un escenario de desastre.
  Cloudron cifra con contraseña y guarda fuera del servidor.
- **Propuesta:**
  1. **Encender ya** (IC-01), en este orden: Central (cuando exista), luego `portal` y `control`, y por último
     Coolify/Supabase con `pg_dumpall`. Antes, una restauración de archivos en ensayo.
  2. **Dos tipos de prueba.**
     - *De archivos:* la que ya existe.
     - *Completa:* importa el volcado en un motor efímero (MariaDB o Postgres) dentro de una isla desechable con uid
       propio, corre las migraciones con `--pretend`, la prueba de humo de la app y el conteo de filas contra el
       manifiesto. Semanal en el nodo y trimestral en un VPS efímero (= S1). Todo se borra en un bloque `always`.

     `restaurar-drill.yml` se rehace o se borra.
  3. **Evidencia en Central:** fecha, snapshot, tipo, resultado, duración, tablas y filas, y hash del manifiesto. El
     Dueño ve «Prueba de restauración del 7-dic: correcta, 14 min» y la descarga en R10, sin contenido.
  4. **Volcado cada 6 h** en Intermedio y Premium (B1).
  5. **Por confirmar:** las claves restic tienen «copia en Vaultwarden». Si Vaultwarden vive en Contabo, se pierden con
     el VPS. Tienen que quedar también bajo la llave fuera de línea (D12).
- **Costo/Fase:** encender es chico y va ahora (D7). La prueba completa y la evidencia son medianas y van en PU-3.
- **Hecho cuando:** pasan los tests de IC-01; el informe trae una restauración `completa` correcta de menos de 35 días
  por cada isla de pago; un volcado corrompido en ensayo hace fallar la prueba y alerta; un producto con la prueba
  vencida baja solo a `a_pedido`.

### B7. Respaldo inmutable contra el borrado

- **Spec:** §5.6 pide una «copia fuera del nodo que no se puede borrar desde el nodo», sin decir cómo.
- **Auditoría:** IC-05 (el token de R2 borra y el host corre `forget --prune`); IC-09 (n8n purga sin una persona y el
  filtro deja pasar ids sin configuración).
- **Los mejores:** los **bucket locks** de R2 retienen por antigüedad y por prefijo, por encima del ciclo de vida, pero un
  token con permiso de configuración del bucket puede quitar la regla. Hetzner tiene Object Lock COMPLIANCE, que «no se
  puede terminar antes». `rest-server --append-only` de restic impide borrar desde el host. El bloqueo choca con los
  `locks/` de restic; la comunidad los excluye de la regla (dato de foro: hay que probarlo).
- **Propuesta:**
  1. **Ya:** bloqueo por antigüedad (retención del plan + 7 días, mínimo 30) sobre `data/`, `index/`, `snapshots/` y
     `keys/`, **no** sobre `locks/`. Se prueba en ensayo con backup, forget, prune y restore. El token del host queda
     solo «Object Read & Write»; la configuración del bucket se toca solo desde la cuenta de César, con MFA.
  2. `forget --prune` sale del host y lo corre el operador. `cmd_purgar` falla cerrado (IC-09).
  3. **Segunda copia en otro proveedor y otra cuenta**, en modo COMPLIANCE (Hetzner ya está plantillado). Cubre una
     suspensión de la cuenta de Cloudflare. Desde la primera venta o desde el primer Premium (**decisión de César**).
- **Costo/Fase:** el bloqueo es chico y va antes de encender los respaldos. La segunda copia es mediana, antes de PU-3 o
  de Premium.
- **Hecho cuando:** en ensayo, `rclone purge` y `restic forget --keep-last 0 --prune` con el token del host fallan y los
  snapshots siguen ahí; pasan los tests de IC-05 e IC-09.

### B8. Simulacros de desastre: pérdida del VPS y pérdida de la llave

- **Spec:** §8 cubre la sucesión de la llave (D12, D19; «se prueba antes de la primera venta»). No hay simulacro de
  pérdida del nodo ni frecuencia para ninguno.
- **Auditoría:** IC-12: el único simulacro escrito no funciona. Nadie mide el RTO real.
- **Los mejores:** Google hace DiRT, un ejercicio de recuperación de toda la empresa, y aconseja empezar con pruebas
  pequeñas por servicio. Railway (19-may-2026) estuvo ~8 h caído porque el proveedor le suspendió por error la cuenta.
- **Propuesta:** cuatro simulacros, cada uno con guion, cronómetro y acta.
  - **S1, pérdida del VPS (semestral):** VPS efímero → `nuevo-servidor.sh` → `make apply` → restaurar Central y las
    islas desde R2 → cambiar el DNS. Mide el RTO de punta a punta.
  - **S2, llave (anual):** abrir `secretos.sops.yaml` y un repositorio restic solo con la copia fuera de línea (D12),
    sin abrir la de notaría (D19).
  - **S3, llave de firma de órdenes (anual):** revocar y rotar; el agente debe rechazar la vieja.
  - **S4, cuenta de Cloudflare caída (anual, en papel):** restaurar desde la segunda copia (B7) con el DNS en otro lado.
- **Costo/Fase:** mediano: horas de VPS y medio día de César por simulacro. **Decisión de César:** gasto y fechas fijas.
  S1 y S2 antes de PU-3; S3 con el esquema de firma; S4 antes de Premium.
- **Hecho cuando:** cada simulacro tiene acta en `~/Dev/reports/personal/` con el RTO medido y un issue por cada paso
  fallido, y el RTO de S1 entra en el objetivo de Básico.

### B9. Deriva de configuración

- **Spec:** no la trata. M5 revierte, pero no compara lo que corre con lo que se declaró.
- **Auditoría:** `hefesto-deriva` cubre solo contenedores de Coolify y solo en ensayo; IC-14 (AIDE no vigila
  `/opt/hefesto` ni las unidades de usuario de las islas); «Hermes en main sin secretos» (lo desplegado puede no ser
  `main`).
- **Los mejores:** correr Ansible en `--check --diff` de forma periódica. La documentación advierte que los módulos sin
  modo de prueba no informan nada, así que un resultado limpio no prueba que no haya deriva.
- **Propuesta:**
  1. El agente informa `imagen_digest` y `config_sha256` (ficha + compose); Central los compara con la última orden
     `aplicar`.
  2. `make check` semanal desde el equipo del operador, dentro de la revisión semanal. No en el Xeon sin una persona
     delante, porque descifra sops.
  3. Arreglo de IC-14.
- **Costo/Fase:** chico. El informe por isla en PU-3; lo demás, ahora.
- **Hecho cuando:** editar a mano el compose de la isla de ensayo dispara una alerta de deriva en el informe siguiente;
  pasa el test de IC-14; el acta semanal registra `make check`.

### B10. Capacidad: aviso antes de agotar disco o memoria

- **Spec:** los datos de §8 son del 17-oct. No hay medición por isla. El freno de ventas mira la cola, no los recursos,
  y el «umbral por RAM» de PU-8 no está definido.
- **Auditoría:** `alerta-disco` escribe en un log local (IC-08); `host-metrics` solo corre en ensayo.
- **Los mejores:** `predict_linear` sobre el espacio *disponible* más un umbral fijo, porque la proyección sola tarda en
  limpiarse (runbooks comunitarios de Prometheus). systemd contabiliza memoria e I/O por slice y limita con
  `MemoryHigh`/`MemoryMax`.
- **Propuesta:**
  - El informe suma `disco_disponible_pct`, `ram_disponible_mb` y `dias_hasta_lleno` por nodo (regresión de 7 días en el
    agente, sin Prometheus, como fija §5.6), y `ram_mb` y `disco_mb` por isla, leídos del slice de su uid.
  - Avisos: ticket a 14 días; inmediato a 48 h o al 90 %.
  - **Admisión:** no se acepta un alta que deje la RAM comprometida sobre el 80 %; el producto pasa a `a_pedido`.
  - `MemoryHigh` por isla según el plan.
  - La cuota de R2 (`RESPALDO_CUOTA`, 10 GB gratis) entra a la misma vista.
- **Costo/Fase:** chico. PU-3. De aquí sale el umbral de PU-8.
- **Hecho cuando:** llenar el disco de ensayo a ritmo constante avisa «48 h» antes de llegar al 95 %; un alta por sobre
  el 80 % queda en `a_pedido` (test); el informe trae `ram_mb` por isla.

### B11. Registro de auditoría del operador

- **Spec:** M8 registra lo que hacen el cliente y su equipo, pero no lo que hace **Hefesto** dentro de la isla:
  consola, `docker exec`, restauraciones, ingreso de emergencia, lecturas para soporte.
- **Auditoría:** auditd guarda todo en el mismo host. IC-10: un runner permanente ejecuta código en `portal`/`control`
  sin que el cliente lo vea.
- **Los mejores:** Google Cloud *Access Transparency* registra cuándo y por qué su personal accede al contenido de un
  cliente. Es de conocimiento general y no lo verifiqué hoy: confirmarlo antes de citarlo hacia afuera.
- **Propuesta:**
  - Todo acceso pasa por `isla-operar <slug> <verbo> --caso <id>` (M6).
  - Cada acceso queda en una bitácora encadenada por hash (reutiliza la HMAC del núcleo, C10) que viaja con el informe.
  - El Dueño ve, por ejemplo: «Hefesto accedió a tu sistema el 3-dic, 10:12–10:25, caso #41: restaurar respaldo».
  - Un acceso directo queda en auditd y dispara alerta (B5).
- **Costo/Fase:** mediano. PU-3.
- **Hecho cuando:** `isla-operar` sin `--caso` sale con error (bats); el acceso aparece en la bitácora de su Dueño y no
  en la de otro (IDOR); un `docker exec` directo como `isla-*` dispara alerta.

### B12. Comunicación de incidentes y notificación de brechas (Ley 21.719)

- **Spec:** §8 pide para PU-1 un procedimiento de incidentes validado por abogado. No trae plazos hacia el cliente,
  registro ni canal para cuando Central está caído.
- **Auditoría:** IC-02 (la PSK de Hefesto en el `/tmp` de un servidor de otra entidad) sirve de caso para ensayar.
- **La ley** (Diario Oficial del 13-dic-2024; vigente desde el 1-dic-2026 según su art. 1.º transitorio):
  - **Art. 14 sexies, aviso a la Agencia:** el **responsable** reporta «por los medios más expeditos posibles y sin
    dilaciones indebidas» las vulneraciones con «riesgo razonable».
  - **Art. 14 sexies, registro:** el responsable **registra** esas comunicaciones con naturaleza, efectos, categorías,
    número aproximado de titulares y medidas.
  - **Art. 14 sexies, aviso a titulares:** si hay datos sensibles, de menores de 14 años o de obligaciones económicas,
    financieras, bancarias o comerciales, también avisa a cada titular; si no puede, en un medio masivo nacional.
  - **Art. 15 bis:** el **encargado** «deberá reportar este hecho al responsable». Sin plazo.
- **Los mejores:** Atlassian arma un plan de canales, audiencias, plantillas por etapa y cadencia, y lo ensaya con
  incidentes simulados. Railway publica aunque el incidente lo deje mal parado.
- **Propuesta:**
  1. **Encargado** (datos de las islas): aviso al Dueño en un plazo contractual. Propuesta: «investigando» en 24 h e
     informe en 48 h (**decisión de César con abogado**). El Dueño decide si reporta a la Agencia.
  2. **Responsable** (cuentas, cobro, aceptaciones, Lead Finder): Hefesto reporta a la Agencia.
  3. **Registro de vulneraciones** en Central con los campos del art. 14 sexies, incluidas las evaluadas y no
     reportadas, con su porqué.
  4. **Matriz por producto** según el inciso 3. El POS y las boletas probablemente tienen datos comerciales: habría que
     avisar al titular final, que no es cliente de Hefesto. A confirmar con abogado.
  5. **Plantillas** para la página de estado, el Dueño, la Agencia y los titulares, con una actualización por hora
     mientras siga abierto.
  6. **Correo que no dependa de Central:** la lista de Dueños se exporta cada día, cifrada, al equipo del operador.
- **Costo/Fase:** chico, más el abogado. PU-1, que ya está en el spec. Ensayo de mesa antes de PU-3.
- **Hecho cuando:** el abogado validó el procedimiento; existe la tabla del registro; el ensayo de mesa con IC-02 deja
  un acta con los plazos medidos.

### B13. Posmortem sin culpables

- **Spec:** no lo trata.
- **Auditoría:** IC-02 e IC-12 se repetirían si nadie los analiza.
- **Los mejores:** Google SRE fija los disparadores antes del incidente: caída visible sobre un umbral, cualquier
  pérdida de datos, una reversión, una falla del monitoreo. El análisis es sin culpables y trae impacto, causas y
  acciones, y siempre se revisa: «un posmortem sin revisar es como si nunca hubiera existido». Railway publica los suyos.
- **Propuesta:** disparadores de SRE más todo aviso por B12 y todo simulacro fallido. Una página con cronología,
  impacto (islas, minutos, RPO real), qué lo permitió y qué vio o no vio el monitoreo; cada acción, un issue con fecha;
  plazo de 5 días hábiles. Lo revisa otra casa de IA, porque no hay un par humano. Versión pública en el historial de
  B3 (**decisión de César**).
- **Costo/Fase:** chico. Desde el primer incidente; formal en PU-3.
- **Hecho cuando:** la plantilla está en el repo de Central, y todo incidente con aviso al cliente tiene su posmortem
  revisado y enlazado dentro del plazo.

### B14. Costo por isla

- **Spec:** §8 estima ~€0,42 por GB al mes y «2 GB por isla *(inferido, a medir)*». Nadie lo mide.
- **Los mejores:** Supabase y PlanetScale cobran por uso, así que conocen el costo de cada cliente (en PlanetScale, los
  respaldos extra salen a US$0,023 por GB al mes). R2 cobra US$0,015 por GB al mes, con salida gratis y 10 GB gratis.
- **Propuesta:** Central calcula cada mes, por isla, RAM y disco medidos (B10) × costo del nodo, bytes en R2 (`restic
  stats`) × tarifa, consumos de Derechos (IA, WhatsApp) y minutos de César en sus casos (M6), y lo compara con el
  ingreso en UF. Margen negativo = alerta de staff.
- **Costo/Fase:** chico a mediano. Los datos en PU-3; la vista en PU-4.
- **Hecho cuando:** el informe mensual de staff trae costo y margen por isla, y la RAM sumada cuadra (±10 %) con la
  factura del nodo.

---

## 3. Decisiones de César

| # | Decisión | Recomendación |
|---|---|---|
| O1 | Objetivos por plan | 99,5 % en todo plan; RPO 24 h / 6 h / 6 h; RTO 1 día hábil / 8 h hábiles; las 4 h de Premium sin publicar |
| O2 | ¿SLA con créditos? | No al principio: solo objetivos, como Supabase fuera de Enterprise |
| O3 | Dónde viven el sondeo y la página pública | VPS mínimo de otro proveedor con Kuma (pago chico), o Upptime con excepción a la regla de CI |
| O4 | Segunda copia inmutable en otro proveedor y otra cuenta | Antes del primer Premium; mejor, antes de la primera venta |
| O5 | Gasto y calendario de simulacros | S1 semestral y S2 anual, con fechas fijas |
| O6 | Plazo contractual para avisar una brecha al Dueño | 24 h el aviso y 48 h el informe, con abogado |
| O7 | Qué alerta despierta de noche | Solo plataforma caída o riesgo de pérdida de datos |
| O8 | Publicar posmortems con impacto en clientes | Sí, sin datos de clientes |
| O9 | El punto en el tiempo de D13 | Sacarlo del texto hasta que exista; mientras, volcado cada 6 h |

---

## 4. Las 10 de mayor efecto, en orden

| # | Qué | Por qué | Costo | Cuándo |
|---|---|---|---|---|
| 1 | Encender respaldos (Central, portal, control; luego Coolify/Supabase) con la prueba mensual de archivos | Hay datos personales en producción sin copia (IC-01) | chico | ahora |
| 2 | Bucket lock sin `locks/`, token sin permiso de configuración, `purgar` que falla cerrado, prune fuera del host | Si no, root borra lo del punto 1 (IC-05, IC-09) | chico | junto al 1 |
| 3 | Alertas fuera del host: correo y latido encendidos, Telegram con formateador cerrado | Sin aviso, todo falla en silencio (IC-08) | chico | ahora |
| 4 | Sondeo fuera de Contabo, vigilante del vigilante, `chequeo-externo` con los nombres reales | El nodo no puede informar su propia caída | chico | PU-3 |
| 5 | Restauración **completa** (motor + humo) con evidencia en el informe y el catálogo | §5.6 la promete y hoy no se prueba | mediano | PU-3 |
| 6 | Objetivos por plan, declarados y medidos (O1, O9) | Sin ellos no hay qué cumplir ni qué mostrar | chico | PU-3 |
| 7 | Simulacros S1 y S2, y segunda copia en otro proveedor | Miden el RTO real y cubren una caída de Cloudflare | mediano | antes de vender |
| 8 | Procedimiento y registro de vulneraciones (arts. 14 sexies y 15 bis) | La ley está vigente y ya hay datos reales | chico + abogado | PU-1 |
| 9 | Proyección de capacidad, `MemoryHigh` por isla y admisión al 80 % | Que una isla o un alta no tumbe al resto | chico | PU-3 |
| 10 | Bitácora de operador visible para el Dueño (`isla-operar --caso`) | Un encargado demuestra que es confiable; cierra IC-10 e IC-11 | mediano | PU-3 |

---

## 5. Borrador para el spec: «§14 Operación y continuidad»

> ## 14. Operación y continuidad
>
> Origen: comparación con servicios gestionados multi-inquilino y prácticas SRE, más la auditoría de infra-contabo
> (1-dic; `pu-observabilidad-propuesta-20261201.md`). Afina §5.6 y §8 sin repetirlos. Lo marcado O1–O9 es una
> propuesta hasta que César decida.
>
> **14.1 Objetivos por plan.** Se publican objetivos, sin SLA con créditos (O2). Valores (O1): disponibilidad mensual
> del 99,5 % en todo plan de pago, sin contar el mantenimiento avisado con 48 h; RPO de 24 h en Básico y 6 h en
> Intermedio y Premium; RTO de 1 día hábil en Básico y 8 h hábiles en Intermedio; el de Premium no se publica hasta
> tener cobertura. El punto en el tiempo de D13 no se ofrece hasta que exista archivado continuo (O9). Medición: la disponibilidad, con
> sondeo de un minuto desde fuera del nodo; el RPO, como `ahora − ultimo_respaldo_en`; el RTO, como la duración de la
> última restauración completa. Una isla que agota su presupuesto de error del mes sale de las oleadas que no son de
> seguridad (M5).
>
> **14.2 Campos nuevos del informe de estado** (anexo §3; nunca contenido). Por unidad: `ultima_restauracion_tipo`
> (`archivos | completa`), `ultima_restauracion_resultado`, `ultima_restauracion_duracion_s`, `imagen_digest`,
> `config_sha256`, `ram_mb`, `disco_mb`. Por nodo: `disco_disponible_pct`, `ram_disponible_mb`, `dias_hasta_lleno`.
> La disponibilidad no viaja en el informe: la calcula Central con el sondeo externo.
>
> **14.3 Observación desde fuera.** La página pública y el sondeo viven fuera del nodo y de Central (O3); muestran
> componentes de la plataforma, nunca nombres de clientes. Hay monitores push para cada respaldo, cada restauración, el
> informe del agente y los timers de alertas, y un vigilante externo del propio sondeo. El estado por isla solo se ve
> en el panel del Dueño, y si el informe tiene más de una hora muestra «sin datos desde HH:MM».
>
> **14.4 Alertas.** Por Telegram, al instante (D7), solo lo que pone en riesgo el servicio o los datos en horas:
> plataforma o isla caída, respaldo de más de 26 h, restauración fallida, disco lleno en menos de 48 h, nodo sin
> informe, seguridad y deriva. El resto va en un resumen diario por correo. Un único formateador con campos permitidos
> (componente, slug, estado, hora, código), y un test que rechaza IP, correo, RUT, URL con consulta y texto de log. Se
> avisa solo al cambiar de estado. El horario lo define O7.
>
> **14.5 Respaldo y restauración.** Orden de encendido: Central, `portal`, `control`, Coolify/Supabase. Dos pruebas:
> de archivos, mensual (ya existe), y **completa**: el volcado se importa en un motor efímero dentro de una isla
> desechable, con prueba de humo de la app y conteo de filas, semanal en el nodo y trimestral en un VPS efímero. Solo la completa cuenta para el umbral de 35 días de §5.6. Cada prueba deja evidencia en Central (fecha, snapshot,
> resultado, duración, hash del manifiesto), que el Dueño ve y descarga en R10. Las claves restic quedan también bajo
> la llave fuera de línea (D12).
>
> **14.6 Inmutabilidad.** Bloqueo por antigüedad en el bucket (retención del plan más 7 días, nunca menos de 30) sobre
> todo el repositorio salvo `locks/`. El token del nodo no puede cambiar la configuración del bucket. La purga la
> ejecuta el operador y falla cerrada si el id no tiene configuración. Segunda copia en otro proveedor y otra cuenta,
> con bloqueo en modo de cumplimiento (O4).
>
> **14.7 Simulacros** (O5), con guion, cronómetro y acta: pérdida del VPS (semestral, mide el RTO); apertura de
> secretos y respaldos solo con la copia fuera de línea de la llave (anual, sin abrir la de notaría); revocación de la
> llave de firma de órdenes (anual); caída de la cuenta de Cloudflare (anual, en papel). Los dos primeros, antes de la
> primera venta.
>
> **14.8 Deriva y capacidad.** Central compara `imagen_digest` y `config_sha256` con la última orden `aplicar`; el host
> pasa `--check --diff` cada semana con una persona presente. Capacidad: aviso a 14 días, inmediato a 48 h o al 90 %;
> `MemoryHigh` por isla según el plan; no se acepta un alta que deje la RAM comprometida sobre el 80 % (el producto
> pasa a `a_pedido`).
>
> **14.9 Acceso del operador.** Todo acceso de Hefesto a una isla pasa por un comando del nodo con número de caso (M6) y
> queda en una bitácora encadenada que el Dueño ve junto a la suya (M8). Un acceso directo dispara una alerta.
>
> **14.10 Incidentes y brechas.** Como encargado, Hefesto avisa al Dueño (art. 15 bis) en el plazo del contrato (O6).
> Como responsable de cuentas, cobro, aceptaciones y prospección, reporta a la Agencia «sin dilaciones indebidas» y, en
> los casos del inciso 3 del art. 14 sexies, a los titulares. Central guarda el registro de vulneraciones con los campos
> de ese artículo, incluidas las no reportadas. Plantillas por etapa, una actualización por hora mientras el incidente
> siga abierto y un correo que no depende de Central. Ensayo de mesa antes de PU-3.
>
> **14.11 Posmortem.** Obligatorio ante una caída visible por sobre el objetivo, cualquier pérdida de datos, una
> reversión, una falla del monitoreo, un aviso por 14.10 o un simulacro fallido. Una página, sin culpables, dentro de 5 días hábiles, revisado por otra casa y con las acciones como issues con fecha.
> La versión pública va al historial (O8).
>
> **14.12 Costo por isla.** Cada mes, Central compara RAM y disco medidos, bytes de respaldo, consumos de Derechos y
> minutos de soporte con el ingreso del plan. Un margen negativo genera una alerta de staff. Los datos se recolectan
> en PU-3 y la vista llega en PU-4.
>
> **Condiciones de venta que se suman a §9 (PU-3):** 14.1 publicado; 14.3 y 14.4 funcionando; una restauración
> completa de menos de 35 días por cada isla de pago; el bloqueo de 14.6 probado; los simulacros de pérdida del VPS y
> de la llave, con acta; el registro y el procedimiento de 14.10 validados por un abogado.

---

## 6. Fuentes

**Ley y prácticas**
- Ley 21.719, Diario Oficial (arts. 14 sexies, 15 bis y 1.º transitorio, leídos del PDF):
  https://www.diariooficial.interior.gob.cl/publicaciones/2024/12/13/44023/01/2583630.pdf
- Google SRE: https://sre.google/sre-book/service-level-objectives/ · https://sre.google/workbook/implementing-slos/ ·
  https://sre.google/workbook/alerting-on-slos/ · https://sre.google/sre-book/postmortem-culture/
- DiRT: https://queue.acm.org/detail.cfm?id=2371516 ·
  https://cloud.google.com/blog/products/management-tools/sre-principles-in-practice-for-business-continuity
- CISA: https://www.cisa.gov/stopransomware/ransomware-guide · https://www.cisa.gov/back-business-data
- Atlassian: https://www.atlassian.com/blog/statuspage/incident-communication-best-practices ·
  https://www.atlassian.com/incident-management/incident-communication/templates
- GitLab 2017: https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/

**Proveedores**
- Supabase: https://supabase.com/docs/company/sla · https://supabase.com/docs/guides/platform/backups ·
  https://supabase.com/features/database-backups
- PlanetScale: https://planetscale.com/docs/postgres/backups · https://planetscale.com/docs/vitess/backups
- Heroku: https://devcenter.heroku.com/articles/heroku-postgres-data-safety-and-continuous-protection ·
  https://devcenter.heroku.com/articles/heroku-postgres-rollback
- Fly.io: https://fly.io/docs/support/ · https://community.fly.io/t/new-status-page/11398 · https://fly.io/infra-log/
- Render: https://status.render.com
- Railway: https://blog.railway.com/engineering · https://blog.railway.com/p/incident-report-may-19-2026-gcp-account-outage
- Cloudron: https://docs.cloudron.io/backups/

**Herramientas**
- R2: https://developers.cloudflare.com/r2/buckets/bucket-locks/ · https://developers.cloudflare.com/r2/pricing/
- Hetzner: https://docs.hetzner.com/de/storage/object-storage/howto-protect-objects/protect-object-lock-retention
- restic: https://github.com/restic/rest-server · foro, no oficial:
  https://forum.restic.net/t/anyone-using-restic-with-b2-backblaze-and-object-locks/4277
- Monitoreo: https://github.com/louislam/uptime-kuma · https://github.com/upptime/upptime ·
  https://github.com/healthchecks/healthchecks · https://healthchecks.io/pricing/
- Ansible: https://docs.ansible.com/projects/ansible-core/2.15/playbook_guide/playbooks_checkmode.html
- Disco: https://www.robustperception.io/reduce-noise-from-disk-space-alerts/
- systemd: https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html

**Sin verificar en esta sesión** (no se usaron para dar cifras):
- el SLA exacto de Render y el de Fly.io;
- si Healthchecks.io avisa por Telegram;
- Google Access Transparency (B11);
- si un token «Object Read & Write» de R2 puede editar los bucket locks; se prueba en ensayo (B7).
