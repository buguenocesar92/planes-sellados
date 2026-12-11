# Plan maestro — Etapa 3: ferias de Graneros de Firebase a Supabase autoalojado

Fecha: 2026-11-06 · Autor: arquitecto (solo planificación) · Estado: **propuesta para César**

Decisiones de César que este plan cumple:

- 7-nov: el destino es **Supabase autoalojado en Docker**, instancia propia municipal. No es el Supabase
  compartido de los MVPs de Hefesto (otra entidad: nada se comparte, ni cuenta, ni host, ni claves).
- Ajuste posterior: se construye **ya, en ramas paralelas, como plan B** por si no se paga Blaze y como camino
  futuro. **No se mergea a `develop`/`main` hasta que César lo decida.**
  - `muni-graneros/venta-puestos`: rama `feature/claude-supabase-migracion` (desde
    `feature/claude-venta-servidor-20261106`), worktree `/home/cesar/Dev/muni/.worktrees/vp-supabase`.
  - `muni-graneros/ferias-api-graneros`: rama `feature/claude-supabase-migracion` (desde
    `feature/claude-api-formulario-sin-feria-20261106`), worktree `/home/cesar/Dev/muni/.worktrees/api-supabase`.
  - Ambas ramas y worktrees existen (verificado 6-nov: `vp-supabase` en `794592b`, `api-supabase` en `e039252`).
- En esta fase Supabase corre **local en Docker en el Xeon**, con puertos propios y candado propio. **Nunca en el
  VPS municipal** hasta que César autorice la fase de producción (slug `sb-infra-vps`, al final).
- Sin Blaze, **la venta transaccional y la MFA se resuelven en Supabase**: RPC con `FOR UPDATE` y MFA TOTP de
  GoTrue. Nada depende de Cloud Functions ni de SMS.
- Meta agresiva: semana 1 = construcción en paralelo + ensayo de migración; semana 2 = comparación y correcciones;
  corte en **una noche**, con rollback ensayado, cuando César lo autorice.

---

## 0. Lo que este plan reemplaza y lo que hereda

- **ADR-001 queda superada para esta rama.** Mientras siga activa la rama Firebase, rige ADR-001. En la rama
  Supabase se propone la **ADR-002**: «toda escritura de negocio o de administración pasa por una RPC
  `SECURITY DEFINER` (núcleo transaccional en SQL) o por una Edge Function que valida con el mismo núcleo puro JS y
  después llama a la RPC». La redacción final de la ADR-002 la hace el slug 0.
- Se hereda tal cual el **núcleo puro** de `app/functions/src/venta/nucleo.js` y los módulos `compartido/`. Son JS sin
  dependencias de la plataforma (solo `node:crypto`), así que corren en Deno (Edge Runtime). **No se reescribe el
  resolver de precios** ni en SQL ni en PHP. Esa paridad era el bloqueo n.º 2 del handoff (§7).
- Se heredan los contratos de la API (`RepositorioFerias`, `DirectorioUsuarios`; `docs/CONTRATO-FIREBASE-API-SUPABASE.md`)
  y el contrato canónico de venta (`docs/CONTRATO-CANONICO-FERIA-VENTA-LARAVEL-2026-11-06.md`).
- Hallazgo de contexto: **Blaze no está activo** (ADR-001, verificado el 6-nov). Por eso ni `registrarVenta` ni las
  callables de la etapa 2 corrieron nunca en producción. En producción la venta sigue siendo la escritura directa del
  cliente protegida por las Rules (`useFirestore.js:1892`, `registrarVentasConCupo`). La migración no porta funciones
  en uso: **construye el escritor de servidor que hoy no existe en producción**.

## 1. Arquitectura destino

### 1.1 Versión fijada (documentación oficial, consultada el 6-nov-2026)

- Paquete oficial: `supabase/supabase`, directorio `docker/`, tag **`self-hosted/v0.8.4`** (5-nov-2026; el anterior
  es v0.8.3 del 16-oct). Guía: <https://supabase.com/docs/guides/self-hosting/docker>.
- Imágenes de ese tag, leídas de su `docker-compose.yml`: `supabase/postgres:17.6.1.136`, `supabase/gotrue:v2.197.0`,
  `postgrest/postgrest:v14.18`, `supabase/realtime:v2.148.3`, `supabase/edge-runtime:v1.77.9`,
  `envoyproxy/envoy:v1.39.6` (el gateway por defecto ya es Envoy; Kong pasa a ser override opcional),
  `supabase/studio:2026.11.02-sha-a05e7ec`, `supabase/postgres-meta:v0.100.0`, `supabase/storage-api:v1.89.12`,
  `darthsim/imgproxy:v4.0.21`, `supabase/supavisor:2.9.13`.
- Requisitos oficiales: 4 GB de RAM mínimo (8 GB recomendado), 2 núcleos (4 recomendado), disco SSD de 40 GB
  (80 GB recomendado). Esa cifra es para el stack completo. El nuestro va recortado.
- Actualizaciones: el tag queda fijado y las imágenes también. Para subir de versión: `update.sh` (merge a tres vías
  de un `self-hosted/v*` nuevo) en una rama, más la prueba de restauración, más las suites. La doc advierte que cambiar
  imágenes sueltas «no garantiza compatibilidad». Nunca `latest`.

### 1.2 Servicios: qué va y qué no

| Servicio | ¿Va? | Motivo |
|---|---|---|
| `db` (Postgres 17) | Sí | Fuente de verdad. |
| `auth` (GoTrue v2.197.0) | Sí | Login de operadores, MFA TOTP, importación con hash `$fbscrypt$` (§4). |
| `rest` (PostgREST) | Sí | Lecturas con RLS desde supabase-js y llamadas a RPC. |
| `realtime` | Sí | Reemplaza a `onSnapshot` (§5). |
| `api-gw` (Envoy) | Sí | Única entrada HTTP: `/auth/v1`, `/rest/v1`, `/realtime/v1`, `/functions/v1`. |
| `functions` (Edge Runtime) | Sí | Una Edge Function `venta` que reutiliza el núcleo puro JS y llama a la RPC (§3). |
| `studio` + `meta` | Solo bajo demanda | Perfil `studio`, apagados por defecto. Con VPN o túnel SSH, nunca públicos. |
| `storage`, `imgproxy` | No | La app no usa Firebase Storage (verificado: ningún `firebase/storage` en `app/src`). |
| `supavisor` | No | Pocas conexiones: la API Laravel y PostgREST. La API se conecta directo a `db`. |
| Logflare/Vector | No | Son opcionales (`run.sh config add logs`). Basta con los logs de Docker. |

### 1.3 Recursos y capacidad (medido el 6-nov, no supuesto)

- **Xeon (`xeon-x99`)**: 72 hilos y 62 GiB de RAM, con **3 GiB disponibles** al medir. El stack recortado lleva
  `mem_limit` explícitos que suman **≤ 2,4 GiB** (db 1 GiB, realtime 384 MiB, functions 256 MiB, auth/rest/gw
  128 MiB cada uno, studio+meta 640 MiB solo con el perfil). El script `sb.sh` se niega a arrancar si
  `MemAvailable` < 3.000 MiB (umbral configurable). **Hay una sola instancia compartida para todos los slugs**: cada
  test usa IDs con un prefijo aleatorio, así que los ciclos paralelos no chocan ni levantan un stack cada uno.
- **VPS AncondaWeb** (por `ssh graneros`): 12 vCPU y 15 GiB de RAM, con **7 GiB disponibles**, y 115 GB libres en
  disco. Cabe el stack recortado, de ~2,4 GiB, pero **el margen de RAM es el riesgo principal del VPS**. Antes de
  instalar hay que medir con `docker stats` las 10 islas en hora punta. Con menos de 4 GiB libres tras el
  despliegue, el slug `sb-infra-vps` se detiene.

### 1.4 Red, borde y secretos

- **Fase actual (Xeon):** todo en `127.0.0.1`: gateway `56321` y Postgres `56322` (puertos libres verificados; se
  evitan 8380, 87xx y 97xx). El candado propio es `/tmp/claude-1000/supabase-ferias.lock`, el proyecto Compose se
  llama `ferias-sb` y los contenedores, `ferias-sb-*`, para no chocar con ningún otro Supabase.
- **Fase VPS (futura):** isla `app-ferias` (uid 1013, la misma entidad y el mismo sistema que la API), con un proyecto
  Compose aparte `ferias-sb`, rootless y con puertos solo en loopback. El Caddy nativo del host publica **solo** un
  subdominio propio (pendiente de decisión D4) con las rutas `/auth/v1/*`, `/rest/v1/*`, `/realtime/v1/*` y
  `/functions/v1/*`. Bloquea `/pg/*` (meta), `/storage/*` y la raíz (Studio). Studio y la clave de servicio (`service_role`,
  `SUPABASE_SECRET_KEY`) solo se usan por VPN o túnel SSH.
- Secretos: `POSTGRES_PASSWORD`, `JWT_SECRET`, `ANON_KEY`, `SERVICE_ROLE_KEY`, `SUPABASE_PUBLISHABLE_KEY`,
  `SUPABASE_SECRET_KEY`, `JWT_KEYS` (par EC P-256, firma ES256), `JWT_JWKS`, `SECRET_KEY_BASE`,
  `REALTIME_DB_ENC_KEY`, `VAULT_ENC_KEY`, `PG_META_CRYPTO_KEY` y `DASHBOARD_PASSWORD`. Se generan con las utilidades
  oficiales `utils/generate-keys.sh` y `utils/add-new-auth-keys.sh`
  (<https://supabase.com/docs/guides/self-hosting/self-hosted-auth-keys>).
  - En el Xeon quedan en `supabase/.env.local` (0600, ignorado por git).
  - En el VPS, en `secretos-graneros/ferias-supabase/produccion.enc.env` (SOPS + age), creado con
    `bin/nuevo-proyecto.sh` y materializado por `bin/materializar.sh`. **Hoy no existe ninguna carpeta `ferias*` en
    `secretos-graneros`** (verificado). Crearla es un prerrequisito del slug VPS.
- Llaves: se usan las asimétricas (ES256). La API Laravel verifica con el JWKS público
  `/auth/v1/.well-known/jwks.json`, que no expone la clave simétrica ni la privada.

### 1.5 Respaldo y restauración (fase VPS; ensayado antes en el Xeon)

- Un `pg_dump -Fc` de la base completa (incluye los esquemas `auth` y `public`) cada día, y **cada hora en los días
  de feria**. Se cifra con `age -r <pública>` antes de tocar el disco y se copia fuera con el
  `backup-offsite.sh` existente. Retención: 30 diarios y 12 mensuales.
- La guía oficial **no documenta respaldos** del autoalojado (y `reset.sh` borra todo). Por eso el procedimiento es
  propio y se demuestra: se restaura en un contenedor desechable con **la misma imagen**
  `supabase/postgres:17.6.1.136`, y se comparan conteos y sumas por feria contra producción. Eso corre en el slug VPS,
  la noche anterior al corte y una vez al mes.
- RPO: 24 h, o 1 h en día de feria. RTO: menos de 1 h (restaurar más recrear los contenedores).

## 2. Modelo de datos (Postgres, esquema `public`; las utilidades en `privado`, no expuesto)

Reglas generales:

- **Se conservan los IDs originales como `text`.** Eso cubre los IDs de feria e inscripción (20 caracteres),
  `puestoId` (`molino_7`), `ventaId` (ID automático de Firestore, `useFirestore.js:1903`) y `cupoFecha`.
- Las marcas de tiempo son `timestamptz` en UTC, con `default now()` del servidor. Las fechas de calendario son `date`.
- Los montos son `integer` con `CHECK > 0`. «No aplica» nunca se guarda como 0.
- El UID de Firebase (28 caracteres) no cabe en `auth.users.id` (`uuid`). Se usa **UUID v5 determinista** con un
  espacio de nombres fijo y la entrada `firebase_uid`, y el original se conserva en `usuarios.firebase_uid`. Las
  columnas históricas (`vendedor_id`, `usuario_id` del historial, `autorizador_id`) llevan ese UUID **sin FK**: hay
  ventas de cuentas borradas.
- Tenant: `municipio_id text not null`. **Las 25 ferias sin `municipioId` reciben `'graneros'` al importar**
  (decisión D1). Así desaparece el caso «feria legacy visible para cualquier tenant» de `mismoMunicipio()`
  (`firestore.rules:70-84`).

| Colección Firestore | Tabla(s) Postgres | Claves, constraints e índices |
|---|---|---|
| `usuarios/{uid}` | `usuarios` (id uuid PK = `auth.users.id`, `firebase_uid` text unique, email, nombre, rol `CHECK in (devs,admin,vendedor,alcalde)`, activo, permisos `text[]`, `puede_autorizar`, municipio_id) + `usuario_ferias(usuario_id, feria_id)` | El hash de contraseña nunca vive aquí. Índice `(usuario_id, feria_id)` para RLS. |
| `ferias/{id}` | `ferias` (id text PK, municipio_id, nombre, descripcion, fecha_inicio/fin `date`, ubicacion, limite_diario `>=0`, activa, venta_servidor, tarifa_version `>=0`, fecha_llegada, sectores/precios/precios_rubros/rubros/tipos_procedencia/agenda_pagos/normas_comprobante `jsonb` con `CHECK jsonb_typeof`, created_at/updated_at) | La matriz y la agenda siguen en `jsonb` porque el resolver JS las consume con esa forma. La valida la Edge Function o la RPC con el validador compartido. |
| `ferias/{f}/tarifas/{v}` | `tarifas_versiones(feria_id, version, antes, despues, por, en)` PK `(feria_id, version)` | Inmutable: un trigger rechaza UPDATE y DELETE (RF-04). |
| `ferias/{f}/puestos`, `puestos_extra` | `puestos(feria_id, coleccion CHECK in ('puestos','puestos_extra'), id, numero, sector, fila, columna, es_extra, estado CHECK in (disponible,vendido,anulado), venta_vigente_id)` PK `(feria_id, coleccion, id)` | `CHECK` de que `id` termina en `_numero` en los puestos normales (`idDeGrilla`, `firestore.rules:324`). Índice `(feria_id, sector)`. |
| `puesto.venta` (mapa) | `ventas(pk bigint identity, feria_id, venta_id text, coleccion, puesto_id, nombre_persona, rut_parcial, usuario_venta, fecha_venta, giro, sector_venta, tipo_procedencia, monto_venta, pagado, fecha_pago, cupo_fecha date, vendedor_id uuid, bloque_pago_id, fecha_pago_programada date, informe_social, precio_modificado, justificacion, venta_retirada, justificacion_retiro, fecha_retiro, estado)` unique `(feria_id, venta_id)` | Las 29 claves cerradas de `clavesDeVenta()` se vuelven columnas, sin `jsonb` libre. Índices `(feria_id, cupo_fecha)` y `(feria_id, vendedor_id)`. |
| `compradores/{col}_{puesto}` | `compradores(venta_pk PK→ventas, rut, rut_id, telefono, email, direccion, comuna_origen, edad CHECK 1..120, genero)` | **PII.** No tiene SELECT directo, se lee por la RPC `leer_comprador` con auditoría. `CHECK` de que `rut` y `rut_id` van juntos. |
| `ventas_anuladas/{id}` | `ventas_anuladas(id text, feria_id, coleccion, puesto_id, numero, sector, venta jsonb, autorizacion_id, autorizador_id, anulada_por, anulada_en)` | Inmutable (trigger). El jsonb guarda la venta tal como estaba al anularla. |
| `reservas/{puesto}` | `reservas(feria_id, puesto_id, usuario_id, nombre, expira)` PK `(feria_id, puesto_id)` | `CHECK expira <= now()+10 min` se aplica en la RPC (un CHECK no admite `now()`). |
| `cupos_diarios/{fecha}` | `cupos_diarios(feria_id, fecha, legado, vendidos, actualizado)` + `cupo_ventas(feria_id, fecha, puesto_id, venta_id)` PK triple | Se conserva la invariante `vendidos = legado + count(cupo_ventas)`. El mapa `puestos` pasa a ser filas. |
| `operaciones_venta`, `operaciones_admin` | `operaciones_idempotentes(ambito, clave, usuario_id, hash_cuerpo, resultado jsonb, creado_en)` PK `(ambito, clave)` | La idempotencia queda en la misma transacción. |
| `ferias/{f}/personas/{rutId}` | `personas_feria(feria_id, rut_id, nombre_persona, rut, telefono, email, origen jsonb, actualizado, actualizado_por)` | PII, se lee por RPC. |
| `personas/{rutId}` (raíz) | `personas_raiz` | Solo devs. Hay que decidir si se migra o se purga (D7). |
| `inscripciones_publicas/{f}` | `inscripciones_publicas(feria_id PK, nombre, ubicacion, fechas, rubros, tipos_procedencia, abierta, activa, municipio_id, actualizado)` | `CHECK (activa OR NOT abierta)`. El público lee **una** fila con la RPC `espejo_publico(id)`, no con un listado. |
| `ferias/{f}/inscripciones` (+ `privado`) | `inscripciones(feria_id, id text, estado CHECK, puestos_asignados, asignado_por, asignado_en, notas, creado_en, consentimiento_en, confirmacion…, avisos…)` + `inscripciones_contacto(…)` | Ningún rol del panel tiene acceso a `inscripciones_contacto`, solo el rol `api_ferias`. |
| `formularios/{id}` (etapa 2) | `formularios(id text PK, feria_id null, configuracion jsonb, abierta, programacion…)` | Lo usa la API de formularios. |
| `historial/{id}` | `historial(id text PK, tipo FK→tipos_historial, descripcion ≤500, usuario_id, usuario_email, timestamp default now(), detalles jsonb)` | Solo agregar: `REVOKE UPDATE, DELETE`. El catálogo de tipos se vuelve tabla. |
| `user_sessions` | **Ninguna tabla**: se usa Realtime Presence | Desaparecen las escrituras y la limpieza de sesiones vencidas. |
| `codigos_autorizacion/{codigo}` | `codigos_autorizacion(codigo char(6) PK, autorizador_id, …, expira, usado_por, usado_en, feria_id, recurso, accion, operacion_id)` | La RPC `generar_codigo` borra los vencidos con el mismo código. Hay `CHECK expira <= creado + 90 s`. |
| `config/dia` | `jornadas(municipio_id PK, fecha, desde, hasta)` | Hoy es global. Pasa a ir por tenant. |
| `configuracion/{autorizacion,tarifas,minimizacion,funciones,textos,plantillas}` | `configuracion(municipio_id, clave, valor jsonb, actualizado)` PK `(municipio_id, clave)` | Hay un `CHECK` por clave con funciones validadoras. |
| `puestos`, `puestos_extra` (raíz, legacy) | `legado_puestos(jsonb)` de solo lectura, o nada | Se decide en D7. |
| Matriz, agenda, sectores (etapa 2) | En `ferias` + `sectores_versiones(feria_id, version, …)` | Etapa 2 diferida: ver la tabla de recortes, §9.6. |

## 3. Seguridad: RLS y quién escribe

**Recomendación: el navegador no escribe en ninguna tabla de negocio.** Hoy `escrituraPuesto()` (`firestore.rules:921`) supera el
límite de 1.000 expresiones (handoff §8). En Postgres esa lógica pasa a funciones
transaccionales probadas con pgTAP, no a políticas.

- **Lecturas directas con supabase-js, con RLS.**
  - Funciones auxiliares `privado.*` con `SECURITY DEFINER STABLE`: `usuario_actual()`, `es_rol(text[])`,
    `lee_feria(id)`, `opera_feria(id)`, `tiene_permiso(text)` y `mismo_municipio(id)`. Son la traducción literal de
    `leeFeria`/`operaFeria`/`mismoMunicipio` (`firestore.rules:129-147`). Se envuelven en `(select …)` para que el
    plan las evalúe una vez por consulta (guía de buenas prácticas de Supabase).
  - Sobre todas las tablas del panel va una **política `AS RESTRICTIVE` `aal2`**:
    `using ((select auth.jwt()->>'aal') = 'aal2')`, el patrón oficial de
    <https://supabase.com/docs/guides/auth/auth-mfa>. Sin el segundo factor no se lee nada.
  - Al rol `anon` se le revoca todo, salvo la RPC `espejo_publico`.
- **Escrituras de los operadores con RPC `SECURITY DEFINER`** (`search_path` fijo y `REVOKE EXECUTE … FROM public`):
  `reservar_puestos` y `liberar_reservas`, `pagar_venta`, `generar_codigo`, `modificar_con_codigo`,
  `anular_con_codigo` (escribe en `ventas_anuladas` en la misma transacción), `abrir_jornada`, `leer_comprador`
  (registra la lectura en `historial`) y las RPC de administración (`guardar_feria`, que versiona la tarifa,
  `asignar_ferias`, `guardar_configuracion`). Todas releen `usuarios`: activo, rol, permisos, tenant y feria asignada.
- **Venta con Edge Function `venta` más RPC `privado.registrar_venta`.**
  - La Edge Function verifica el JWT y que `aal` sea `aal2`. Después **ejecuta el núcleo puro**
    (`nucleo.js` + `compartido/`, copia verificada por sha256 como hoy): ficha, RUT, precio por la matriz, agenda y
    jornada. Llama a la RPC con el `tarifa_version` que usó.
  - La RPC solo la ejecuta `service_role`. En **una transacción**:
    1. `SELECT … FOR UPDATE` de la feria, que comprueba `activa` y `tarifa_version`; si cambió, responde
       `configuracion_desactualizada`.
    2. `FOR UPDATE` del puesto: tiene que estar disponible.
    3. `FOR UPDATE` de la reserva: tiene que ser propia o estar vencida.
    4. `INSERT … ON CONFLICT` del cupo más `FOR UPDATE`: respeta el límite diario.
    5. Idempotencia por `(ambito, clave)` con hash del cuerpo.
    6. `INSERT` de la venta y del comprador, `DELETE` de la reserva e `INSERT` en `historial`.
  - Los códigos de error son los del contrato (`puesto_ocupado`, `cupo_agotado`, `idempotencia_conflicto`, …).
  - Así no hay paridad de precios que mantener en SQL ni en PHP.
  - Alternativa descartada: calcular el precio en PL/pgSQL. Duplicaría `precioDinamicoFeria.js`, con sus 25 claves de
    regla, sin pruebas de paridad.
- **API Laravel (se queda donde está):**
  - Inscripción pública (honeypot, tiempo mínimo, límite por IP y Turnstile en lugar de App Check).
  - Confirmación por correo, correo institucional, voucher, notificar asignación, exportaciones y formularios.
  - Se conecta a Postgres con el rol **`api_ferias`**: `LOGIN`, sin `BYPASSRLS`, con `GRANT` por tabla y
    políticas `to api_ferias`. **No usa la `service_role`.**
- **Webpay** (`feria-graneros`, MariaDB propia): fuera de alcance, ver los recortes (§9.6).
- Realtime y PII: la publicación `supabase_realtime` lleva solo `puestos`, `ventas` (sin PII: la PII vive en
  `compradores`), `reservas` y `cupos_diarios`. **`compradores`, `personas_*` e `inscripciones_contacto` nunca entran
  a la publicación.** Las vistas no generan eventos DELETE (RLS no filtra DELETE: lo dice la doc de Postgres
  Changes); liberar un puesto es un `UPDATE estado='disponible'`.

## 4. Autenticación

- **Contraseñas: hay una vía soportada en el código de GoTrue, sin restablecimiento masivo.**
  - El PR `supabase/auth#1768` (fusionado el 26-sep-2024, publicado en GoTrue **2.162.0**) agrega la verificación del
    scrypt modificado de Firebase con el formato
    `$fbscrypt$v=1,n=<N>,r=<r>,p=<p>[,ss=<salt_separator>][,sk=<signer_key>]$<salt>$<hash>`. Su objetivo declarado es
    «moverse desde Firebase sin obligar a restablecer la contraseña de todos los usuarios».
    Ver <https://github.com/supabase/auth/pull/1768>.
  - El tag v0.8.4 trae GoTrue v2.197.0, así que lo incluye.
  - Matiz: **la documentación oficial de migración no lo menciona**
    (<https://supabase.com/docs/guides/platform/migrating-to-supabase/firebase-auth>), y el script comunitario
    `firebase-to-supabase/auth/import_users.js` **inserta `encrypted_password` vacío y copia el usuario de Firebase
    completo (hash y salt incluidos) en `raw_user_meta_data`**. Ese campo lo ve el propio usuario y viaja en el JWT
    como `user_metadata`. **No se usa ese script.**
  - Importador propio:
    1. Parte de `firebase auth:export --format=json` (hash y salt) y de los parámetros del proyecto
       (`base64_signer_key`, `base64_salt_separator`, `rounds`, `mem_cost`) que se ven en la consola.
    2. Hace `INSERT` en `auth.users` con `id` = UUID v5, `encrypted_password` = la cadena `$fbscrypt$…` y `raw_user_meta_data = '{}'`.
       **Ojo: en GoTrue `n` es el exponente `mem_cost` (14), no `N = 2^14`**: el código hace `memory = 1 << n`
       (`internal/crypto/password.go`, v2.197.0). Además `r = rounds` y `p = 1`. Es el mismo formato que usa su
       test: `$fbscrypt$v=1,n=14,r=8,p=1,ss=Bw==,sk=…$<salt>$<hash>`.
  - El algoritmo de Firebase ya se reprodujo en Node (`scryptSync` con N=2^14, r=8, p=1 y 64 bytes, más AES-256-CTR
    con IV cero sobre la signer key) y da exactamente el hash esperado del README de `firebase/scrypt`
    (`lSrfV15c…uid5lQ==`).
  - **Esto se prueba en el slug 1, en vivo**: usuario con ese hash y login por
    `/auth/v1/token?grant_type=password`.
  - Si falla, decide D2: restablecimiento guiado. Correo de recuperación de GoTrue por el SMTP institucional, y
    César y el equipo acompañan a cada operador el día siguiente al corte.
- **MFA:** TOTP de GoTrue (`GOTRUE_MFA_TOTP_ENROLL_ENABLED` y `GOTRUE_MFA_TOTP_VERIFY_ENABLED` en `true`, el teléfono
  apagado). Es obligatoria para operadores por la política RLS `aal2` (§3) y en la API.
  - **No hay vía documentada para exportar los secretos TOTP desde Firebase.** Hay que asumir que **todos los
    operadores vuelven a enrolarse** el primer día. Es trabajo humano: va en §9.5.
  - La UI de enrolamiento (QR + código) reemplaza a `app/src/lib/mfa.js`.
- **Altas:** se apaga el registro abierto (`DISABLE_SIGNUP=true`). Las cuentas las crea devs con la RPC o el
  importador. El perfil de `usuarios` se crea en la misma transacción.
- **Puente con la API, recomendado: se mantiene el intercambio Sanctum y se cambia solo el verificador.**
  - `POST /api/v1/auth/exchange` pasa a aceptar `{ supabaseAccessToken }`.
  - Un nuevo `VerificadorJwtSupabase` (implementa `VerificadorIdTokenConClaims`) valida ES256 contra el JWKS interno
    `/auth/v1/.well-known/jwks.json`, más `iss`, `aud=authenticated`, `exp`, `aal=aal2` y la recencia del `amr` TOTP.
  - `firebase_identities` se generaliza a `identidades_operador(proveedor, sujeto)`.
  - Los controladores y abilities no cambian.
  - Alternativa: un guard que acepte el JWT de Supabase directo en cada petición. Quita un paso, pero toca todas las
    rutas protegidas: se descarta para esta fase.
- **App Check desaparece.**
  - Formulario público: **Turnstile** verificado en la API. Reemplaza al reCAPTCHA Enterprise, con la misma exposición
    a un tercero que ya está aceptada.
  - Login de operadores: sin captcha de terceros. Bastan los límites de GoTrue, MFA obligatoria y pocas cuentas.
    Opcional: `GOTRUE_SECURITY_CAPTCHA_*` (<https://supabase.com/docs/guides/auth/auth-captcha>). Decisión D5.

## 5. Tiempo real

- El código medido tiene **23 usos de `onSnapshot`** en `useFirestore.js`, `Dashboard.jsx`, `Inscritos.jsx` y
  `AuthGuard.jsx`. El encargo decía 26: el número exacto lo fija el inventario del slug 0.
- Todas pasan por un único `suscribir({ tabla, filtro, alCambiar, alReleer })` en `app/src/datos/tiempoReal.js`:
  1. Abre el canal `postgres_changes` filtrado por `feria_id=eq.<id>` (los filtros se evalúan en el servidor).
  2. Cuando llega `SUBSCRIBED`, **relee completo** con PostgREST. Los eventos que lleguen durante la relectura se
     aplican después si su `version` (columna `bigint` incrementada por trigger) es mayor.
  3. Ante `CHANNEL_ERROR`, `TIMED_OUT` o `CLOSED`, y en los eventos `online` y `visibilitychange`, reconecta con
     backoff y vuelve a releer.
  4. Un indicador «Sin conexión en vivo» reemplaza el estado actual.
- Presencia (`useCollaborativeSession`, `user_sessions`): Realtime **Presence** en el canal `feria:<id>` con
  `{uid, username, selectedPuestos, color}`. Desaparece la tabla.
- Escala: la doc recomienda Broadcast a partir de unos 3.000 suscriptores. Aquí hay menos de 50 operadores, así que
  alcanza con `postgres_changes`.

## 6. Front: reemplazo de `useFirestore.js` (2.029 líneas en la rama base)

- **Slug 0 (`sb-contrato`) congela la interfaz.**
  - `useFirestore.js` queda como **fachada** que reexporta, con la misma firma, las 39 exportaciones
    de hoy (`useFirestore.js:134-2018`), desde `app/src/datos/<dominio>/index.js`.
  - Cada dominio tiene `firebase.js` (el código actual, movido sin cambios) y `supabase.js`.
  - El adaptador se elige en el build con `PUBLIC_BACKEND_DATOS=firebase|supabase` (por defecto `firebase`).
  - Una **suite de contrato** por dominio (vitest) corre contra los dos adaptadores: Firebase en el emulador y
    Supabase en la instancia local del Xeon.
- Los otros 13 archivos que importan `firebase/*` (`AuthGuard`, `Dashboard`, `FormularioInscripcion`,
  `GestionFerias`, `GestionPuestos`, `GestionUsuarios`, `Inscritos`, `PresentacionGrid`, `useAuth`, `firebase.js`,
  `mfa.js` y `ventaServidorCliente.js`) pasan a importar desde `app/src/datos/`. Ningún componente vuelve a importar
  un SDK.
- `ventaServidorCliente.js` se generaliza: con `supabase`, llama a `/functions/v1/venta`.
- Cliente supabase-js: versión exacta con `npm view @supabase/supabase-js version` en el slug 0, sin persistencia
  offline (la app no la usa hoy).

## 7. API Laravel (`api-supabase`)

- `RepositorioFerias` y `DirectorioUsuarios` se implementan con una conexión `pgsql_ferias` (`api_ferias`).
  - El binding se elige con `FERIAS_FUENTE=firestore|supabase`; los controladores no cambian.
  - Las operaciones condicionales del contrato (`confirmarInscripcion`, `reservarAvisosDePuesto`,
    `borrarInscripcionesSiNoCambiaron`) usan `UPDATE … WHERE <condición> RETURNING`, nunca leer y después escribir.
  - El cursor del catálogo sigue siendo opaco: se codifica `(fecha_inicio, id)`.
- **Una sola suite de contrato** corre contra `FirestoreRest` (emulador) y contra el adaptador Postgres. Eso pedía
  `CONTRATO-FIREBASE-API-SUPABASE.md`.
- Las tablas propias de la API (MariaDB: Sanctum, vouchers, exportaciones, recordatorios) **se quedan en MariaDB**.
  La API tiene dos conexiones. Mover MariaDB a Postgres queda fuera de alcance.

## 8. Migración de datos, comparación, corte y rollback

1. **Exportación** (`scripts/migracion/exportar.mjs`, Admin SDK, solo lectura): una pasada por colección y
   subcolección a NDJSON, con un manifiesto de conteos y sha256 por archivo. Se ejecuta por VPN y la salida queda
   cifrada con age.
2. **Normalización:**
   - Timestamps a ISO UTC; `municipioId` vacío a `'graneros'` (D1).
   - La PII legacy que siga dentro de `venta` (`rut`, `telefono`, `email`, …) **se mueve a `compradores`**. En
     `ventas` solo queda `rut_parcial`.
   - Los UID pasan a UUID v5.
   - Cada documento que no cumpla los `CHECK` va a un **informe de rechazos** (sin PII: solo ruta y campo). Ningún
     dato se descarta en silencio.
3. **Carga** idempotente (`INSERT … ON CONFLICT DO UPDATE` por ID original), en una transacción por feria.
4. **Conciliación** por feria:
   - Conteo de puestos por estado, de ventas y de compradores.
   - Suma de `monto_venta` y de pagados.
   - `vendidos` por día, con su invariante.
   - Inscripciones por estado, usuarios por rol y versiones de tarifa.
   - Un hash de la proyección canónica de cada venta, sin PII.
   - Con **cero diferencias** pasa. Cualquier diferencia bloquea.
5. **Modo comparación (semana 2), sin doble escritura.**
   - Firebase sigue siendo la fuente oficial. Cada noche: exportación, carga en limpio y conciliación.
   - Un **front de pruebas** compilado con `PUBLIC_BACKEND_DATOS=supabase` y `PUBLIC_SOLO_LECTURA=true` apunta a la
     copia. La municipalidad compara pantallas (grilla, reportes, inscritos) con producción.
   - Las escrituras se prueban en una segunda copia desechable.
6. **Corte en una noche** (después de la feria del 8-dic; D9 fija la fecha con César). La duración prevista es de
   3–4 h:
   1. Aviso a los operadores y despliegue de Rules en **solo lectura**. Es el punto de congelamiento: ya no se
      escribe en Firebase.
   2. Exportación final, carga y conciliación (debe dar cero diferencias).
   3. Importación de Auth y prueba de login de 2 cuentas testigo.
   4. Build del front con `supabase` en Firebase Hosting (recorte R2) y `FERIAS_FUENTE=supabase` en la API.
   5. Humo: venta de prueba en una feria testigo, anulación, reporte e inscripción pública.
   6. Apertura.
7. **Rollback:**
   - **Antes de la primera escritura real en Supabase:** se vuelve a desplegar el build de Firebase y las Rules
     normales, y se revierte `FERIAS_FUENTE`. Tarda 15 min y no pierde nada.
   - **Después** (punto de no retorno, decisión D8): el script `exportar-delta-a-firestore.mjs` devuelve a Firestore
     las ventas, anulaciones e inscripciones creadas en Supabase después de `T_corte`. Se ensaya dos veces en la
     semana 2.
   - Firebase queda en solo lectura 90 días y después se purga (Ley 21.719, retención).

## 9. Slugs, cronograma paralelizado y recortes

### 9.1 Slugs (≤ 6 tareas cada uno)

Repos: **VP** = `vp-supabase`, **API** = `api-supabase`. «Sensible» se juzga por
`zonas-sensibles.txt` (migraciones, compose, Auth, tokens o permisos). En zona sensible la aprobación de Copilot es
provisional y la **confirma Claude**. En el resto la revisa Copilot, con Codex de respaldo. Las horas son de
construcción más verificación, sin contar las rondas.

| Slug | Repo | Depende de | Contenido | Constructor | Sensible | Construcción | Rondas previstas | Total con rondas |
|---|---|---|---|---|---|---|---|---|
| `sb-infra-local` (slug 1) | VP | — | Compose oficial vendorizado, override, secretos locales, `sb.sh`, humo, MFA y spike de `$fbscrypt$` | Claude **sonnet** (necesita red: Codex no tiene) | Sí | 4 h | 2–3 | 8–12 h |
| `sb-esquema` | VP | — | DDL completo (§2), CHECKs, índices, triggers de inmutabilidad y `version`, `privado.*`, roles `api_ferias`, pgTAP de constraints | Claude **opus** | Sí | 6 h | 3–5 | 14–20 h |
| `sb-contrato` (slug 0) | VP | — | Fachada `useFirestore.js`, `app/src/datos/*`, selector de backend, suites de contrato, `tiempoReal.js`, inventario de `onSnapshot`, ADR-002 | Claude **sonnet** | No | 5 h | 2–3 | 9–12 h |
| `sb-importador` | VP | esquema (para la carga) | Exportar, normalizar, cargar y conciliar, informe de rechazos y comparación nocturna | **Codex** | Sí (PII) | 6 h | 2–4 | 12–18 h |
| `sb-rls` | VP | esquema | Políticas por tabla, `aal2` restrictiva, matriz pgTAP rol × tenant × feria asignada × tabla (equivalente a `tests/reglas`) | Claude **opus** | Sí | 6 h | 4–6 | 16–24 h |
| `sb-venta` | VP | esquema | RPC `registrar_venta` (FOR UPDATE, idempotencia, cupo, reserva, historial), Edge Function `venta` con el núcleo puro, pruebas de concurrencia (20 ventas simultáneas al mismo puesto ⇒ 1 éxito) | Claude **opus** (Codex como segundo) | Sí | 8 h | 4–6 | 20–28 h |
| `sb-api-repo` | API | esquema | Adaptadores Postgres de `RepositorioFerias` y `DirectorioUsuarios`, suite de contrato doble, operaciones condicionales | **Codex** | Sí (migraciones) | 6 h | 2–4 | 12–18 h |
| `sb-auth` | VP | infra (spike), esquema | Importador de usuarios `$fbscrypt$` + UUID v5, perfil `usuarios`, `useAuth`/`AuthGuard` con Supabase, UI de enrolamiento TOTP, `aal2` | Claude **opus** | Sí | 6 h | 3–5 | 15–22 h |
| `sb-front-ferias` | VP | contrato, rls | Ferias, configuración, matriz, agenda, tarifas, jornada y RPC de administración | Claude **sonnet** | No | 4 h | 2–3 | 8–11 h |
| `sb-front-inscritos` | VP | contrato, rls | Inscritos, espejo público (RPC), formularios (lectura) y Turnstile en el formulario | **Gemini Flash** o haiku | No | 3 h | 1–2 | 5–7 h |
| `sb-front-historial` | VP | contrato, rls | Historial, estadísticas, ventas por fecha y por usuario, reportes | Claude **haiku** | No | 3 h | 1–2 | 5–7 h |
| `sb-front-usuarios` | VP | contrato, auth | Gestión de usuarios (RPC), Presence en lugar de `user_sessions` | Claude **sonnet** | Sí (Auth/Permission) | 4 h | 2–4 | 9–13 h |
| `sb-front-venta` | VP | contrato, venta, rls | Grilla, reservas, venta por `/functions/v1/venta`, pago, códigos, anulación/modificación, `leer_comprador` | Claude **opus** | Sí | 6 h | 3–5 | 15–22 h |
| `sb-api-auth` | API | auth, api-repo | `VerificadorJwtSupabase` (JWKS ES256, `aal2`), `identidades_operador`, Turnstile en la inscripción | Claude **opus** | Sí | 4 h | 3–5 | 12–18 h |
| `sb-corte` | VP | importador y todos | Runbook ejecutable (congelar, exportar, cargar, conciliar, conmutar, humo), `exportar-delta-a-firestore.mjs`, ensayo automatizado de corte y rollback sobre una copia | Claude **sonnet** | Sí | 5 h | 2–3 | 10–14 h |
| `sb-infra-vps` (solo con autorización de César) | API (infra) + `secretos-graneros` | todo verde | Proyecto `ferias-sb` en la isla `app-ferias`, Caddy (solo rutas públicas), secretos SOPS, respaldo cifrado por timer con restauración probada, medición de RAM | Claude **sonnet** | Sí | 5 h | 2–3 | 10–14 h |

Total: construcción ≈ **80 h-ciclo**; con rondas, ≈ **190–260 h-ciclo**. Con 4 ciclos simultáneos son unas
**50–65 h de reloj**, que se reparten entre los días 1 y 7.

### 9.2 Dependencias y ruta crítica

```mermaid
graph LR
  infra[sb-infra-local] --> auth[sb-auth]
  esquema[sb-esquema] --> rls[sb-rls]
  esquema --> venta[sb-venta]
  esquema --> imp[sb-importador]
  esquema --> apirepo[sb-api-repo]
  esquema --> auth
  contrato[sb-contrato] --> fF[sb-front-ferias]
  contrato --> fI[sb-front-inscritos]
  contrato --> fH[sb-front-historial]
  contrato --> fU[sb-front-usuarios]
  contrato --> fV[sb-front-venta]
  rls --> fF & fI & fH & fV
  auth --> fU
  auth --> apiauth[sb-api-auth]
  apirepo --> apiauth
  venta --> fV
  imp --> corte[sb-corte]
  fV --> corte
  fU --> corte
  apiauth --> corte
  corte --> ensayo((ensayo con copia real))
  ensayo --> comp((comparación semana 2))
  comp --> vps[sb-infra-vps]
  vps --> noche((corte de una noche))
```

**Ruta crítica:** `sb-esquema` → `sb-venta` → `sb-front-venta` → `sb-corte` → ensayo → comparación → corte. Son
unas 70 h de reloj en el peor caso de rondas. `sb-venta` y `sb-rls` son las piezas con más rondas: el 6-nov las piezas
delicadas necesitaron entre 2 y 6 rondas de 1 a 3 h cada una. Si `sb-venta` pasa de 5 rondas, el ensayo se corre un día.

### 9.3 Olas (máximo 4 ciclos de construcción a la vez; Xeon de 62 GiB, ya se cortó una vez)

Las rondas de revisión (Copilot/Codex remoto) no ocupan memoria del Xeon. Lo que cuenta para el límite son las
construcciones y las verificaciones (`sb.sh` arriba y suites). La instancia Supabase local es **una y compartida**.
Día 1 = lunes 9-nov.

| Día | Ola (≤ 4 construcciones) | En revisión ese día | Hito |
|---|---|---|---|
| 1 | `sb-infra-local`, `sb-esquema`, `sb-contrato`, `sb-importador` (solo exportar y normalizar) | — | Stack local arriba; spike de `$fbscrypt$` resuelto (D2) |
| 2 | `sb-rls`, `sb-venta`, `sb-api-repo`, `sb-importador` (carga y conciliación) | infra, esquema, contrato | Esquema y contrato aprobados (condición para la ola 3) |
| 3 | `sb-auth`, `sb-front-ferias`, `sb-front-inscritos`, `sb-front-historial` | rls, venta, api-repo, importador | Primera carga completa de la copia en el Xeon |
| 4 | `sb-front-venta`, `sb-front-usuarios`, `sb-api-auth`, `sb-corte` | auth, front ferias, inscritos e historial | Venta extremo a extremo en local |
| 5 | Correcciones de rondas (máximo 4) | front venta, usuarios, api-auth, corte | **Ensayo de migración** con la copia (§9.5) |
| 6–8 | Correcciones de la comparación (máximo 4 a la vez) | lo que salga | Comparación nocturna en cero diferencias; validación municipal |
| 9 | `sb-infra-vps` (**solo si César lo autoriza**) | — | Isla lista y restauración probada |
| 10 | — | — | Rollback ensayado 2 veces; go/no-go (D8) |
| Noche N | Corte (3–4 h) | — | Elige César; recomendado después del 8-dic |

### 9.4 Puntos de decisión previsibles del arquitecto y de César

| ID | Decisión | Cuándo | Recomendación |
|---|---|---|---|
| D1 | `municipio_id='graneros'` para las 25 ferias sin tenant | día 1 (esquema) | Sí. Elimina el caso de la feria legacy visible para cualquier tenant |
| D2 | Contraseñas: `$fbscrypt$` o restablecimiento guiado | día 1 (spike) | `$fbscrypt$` si el login en vivo pasa |
| D3 | Venta: Edge Function + RPC, frente a RPC pura o Laravel | día 1 | Edge Function + RPC (núcleo puro reutilizado) |
| D4 | Subdominio público del API de Supabase | antes del día 9 | Uno propio, distinto del de la API Laravel |
| D5 | Captcha: Turnstile en el formulario; login sin captcha | día 3 | Sí |
| D6 | Columnas publicadas en Realtime | día 2 (rls) | Ninguna tabla con PII |
| D7 | `personas` raíz y `puestos` raíz legacy: migrar, archivar o purgar | día 3 | Archivar en solo lectura 90 días |
| D8 | Umbrales del go/no-go y punto de no retorno | día 10 | Cero diferencias tres noches seguidas |
| D9 | Fecha del corte | César | Después de la feria del 8-dic; nunca entre el 1 y el 8-dic |

### 9.5 Lo que la IA no acelera (calendario humano)

| Actividad | Duración | Quién |
|---|---|---|
| Exportación real por VPN, con los parámetros de hash de la consola de Firebase | 0,5 día | César |
| **Ensayo de migración con copia real** en el Xeon. La PII se seudonimiza de forma determinista antes de salir del VPS (RUT, teléfono, correo y nombre); estructura, volúmenes y matrices son reales. Las cuentas de Auth son 2 testigos creados en Firebase para esto, no hashes de operadores | 1 día | César + arquitecto |
| Validación municipal en el front de pruebas (grilla, reportes, inscritos, flujo de venta) | 3–5 días hábiles | Encargado de ferias |
| Ensayo de rollback (×2) | 0,5 día | César |
| Enrolamiento TOTP de todos los operadores, más el restablecimiento si D2 falla | 1–2 días tras el corte | César + operadores |
| Ventana posterior al 8-dic y aviso a los operadores | Fija | Municipalidad |
| Autorización de la fase VPS y del corte | — | César |

Calendario realista: **unas 2 semanas** hasta tener todo listo para cortar (días 1 a 10). El corte va en la noche
que se autorice después del 8-dic. **No se puede «terminar en la semana 1» la validación municipal**: es la variable
que más se sale de control.

### 9.6 Recortes que hacen posible la meta, con su riesgo

| Recorte | Ahorro | Riesgo |
|---|---|---|
| **R1. La etapa 2 se construye después, sobre Supabase** (permisos granulares, catálogo de sectores, plantillas, equivalencias, bitácora consultable, reportes y exportación, panel de formularios) | ~40–60 h-ciclo | Los 11 planes de la etapa 2 están escritos para callables de Firebase y hay que replanificarlos como RPC/Edge. Si César paga Blaze y sigue en Firebase, ese trabajo no se pierde, pero se duplica la planificación. Los permisos granulares quedan como hoy (rol más `feriasAsignadas`) |
| **R2. El front estático sigue en Firebase Hosting** durante el corte | ~1 día de infra y CSP | Se mantiene la dependencia del proyecto Firebase (plan Spark, sin datos). La CSP `connect-src` debe permitir el subdominio de Supabase. Más adelante hay que migrar el hosting a Caddy |
| **R3. Webpay (`feria-graneros`) fuera** | ~2 días | No hay pagos en línea hoy, así que el impacto es nulo. Integrar Webpay después exigirá su adaptador `PaymentAttemptRepository` a Postgres (`docs/migracion-supabase-2027.md`) |
| **R4. Las tablas de la API en MariaDB no se mueven** | ~1 día | Hay dos motores, y las tablas de Sanctum y voucher viven separadas de las ferias: no hay FK entre ellas |
| **R5. Presence en lugar de `user_sessions`** | ~0,5 día | La semántica de «sesión vencida a los 10 min» cambia a desconexión inmediata. Hay que avisar a los operadores |
| **R6. Sin Storage, Supavisor ni Logflare** | RAM | Sin Log Explorer: se diagnostica con `docker logs` |
| **R7. La comparación es por scripts y por un front de solo lectura, no por lectura dual dentro de la app** | ~1 día | Los bugs de escritura de la UI aparecen recién en la copia desechable. Se mitiga con la suite de contrato y el ensayo |
| **R8. Si D2 falla, restablecimiento guiado** | — | Fricción para los operadores el día después del corte |
| No recortar: RLS con pgTAP, concurrencia de la venta, conciliación en cero diferencias y rollback ensayado | — | Es el núcleo de seguridad y de integridad: recortarlo es aceptar ventas duplicadas o fuga de PII |

## 10. Riesgos y Ley 21.719

| Riesgo | Mitigación |
|---|---|
| RAM del Xeon: 3 GiB libres al medir | Una sola instancia, límites de 2,4 GiB, umbral en `sb.sh`, máximo 4 ciclos |
| RAM del VPS: 7 GiB libres para 10 islas | Medición previa; Studio apagado; detenerse si quedan menos de 4 GiB |
| GoTrue no verifica `$fbscrypt$` como dice el PR | Spike en vivo el día 1; si falla, D2 |
| Pérdida de eventos de Realtime al reconectar | Relectura completa más la columna `version` |
| Doble venta | `FOR UPDATE` más idempotencia; prueba de 20 ventas concurrentes al mismo puesto |
| RLS más permisiva que las Rules | Matriz pgTAP portada desde `tests/reglas`; `aal2` restrictiva; `anon` sin acceso |
| Copia real en el Xeon | Seudonimización determinista antes de salir del VPS; borrado verificado al terminar el ensayo; registro de quién, cuándo y qué |
| Regresión en la rama Firebase | Fachada con el adaptador `firebase` por defecto, suites actuales en verde en cada slug, sin merge a develop/main |

**Ley 21.719**

- **Base de licitud:** la misma de hoy (función pública de administración de ferias). No se agregan datos nuevos.
- **Minimización:** la PII legacy sale de `venta` y va a `compradores`.
- **Pseudonimización:** el ensayo usa datos seudonimizados.
- **Retención:** Firebase queda en solo lectura 90 días y después se purga, con acta.
- **Trazabilidad:** toda lectura de PII pasa por la RPC `leer_comprador` y queda en `historial`, sin PII.
- **Sin PII en logs ni en errores** (el núcleo puro ya lo cumple).
- Respaldos cifrados con age y sin PII en Realtime.
- **Transferencias:** los datos quedan en el VPS municipal. Turnstile (Cloudflare) recibe la IP del vecino como hoy
  la recibe Google: hay que mencionarlo en el aviso de privacidad (`AvisoPrivacidad.php`).

## 11. Fuentes

- Autoalojamiento con Docker: <https://supabase.com/docs/guides/self-hosting/docker>
- Llaves del autoalojado (ES256, JWKS, publishable/secret): <https://supabase.com/docs/guides/self-hosting/self-hosted-auth-keys>
- Tags `self-hosted/v*`: <https://github.com/supabase/supabase/tags>; compose de v0.8.4:
  <https://github.com/supabase/supabase/blob/self-hosted/v0.8.4/docker/docker-compose.yml>
- Migración de Firebase Auth: <https://supabase.com/docs/guides/platform/migrating-to-supabase/firebase-auth>
- GoTrue `$fbscrypt$`: <https://github.com/supabase/auth/pull/1768>
- Importador comunitario (no usar tal cual): <https://github.com/supabase-community/firebase-to-supabase/tree/main/auth>
- MFA y `aal2` en RLS: <https://supabase.com/docs/guides/auth/auth-mfa>
- Postgres Changes (RLS, DELETE, filtros, escala): <https://supabase.com/docs/guides/realtime/postgres-changes>
- Captcha en Auth: <https://supabase.com/docs/guides/auth/auth-captcha>
- Scrypt de Firebase (vector de prueba): <https://github.com/firebase/scrypt>
