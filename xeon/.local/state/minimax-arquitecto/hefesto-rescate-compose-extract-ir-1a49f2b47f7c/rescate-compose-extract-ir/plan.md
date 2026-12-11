# Plan rescate-compose-extract-ir (plantilla del compose endurecido con `extract-ir` y `worker-rescate` para el rescate)

## Datos de cliente: no

Sin datos reales: los fixtures, rutas (`/srv/islas/isla-prueba/…`), slugs y tokens de los tests son sintéticos.

Antes de cualquier comando de este plan: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todos
los comandos lo usan como `"$S"`. Ningún comando registrado con `verificar.sh … '<cmd>'` lleva comillas simples
adentro.

Estado: **zona sensible (infra). Sin sellar hasta pasar la crítica de otra casa.** La crítica de opus (3-dic, 8
objeciones) y la de Codex (4-dic, 11 objeciones) están resueltas en sus secciones de respuesta. Pasos del arquitecto
antes de sellar (no son del constructor):
(1) el arquitecto crea el worktree del carril (`/home/cesar/ai-worktrees/hefesto-rescate-compose-extract-ir`, rama
`feature/rescate-compose-extract-ir` desde `origin/develop` `c4830398`) **fuera de `/tmp`**, copia este plan ahí,
deja `vendor/` instalado (el constructor no tiene credenciales de Composer) y corre la línea base de la verificación
final; (2) comprueba que el 4B (`rescate-plan-mapeo`, Tarea 10) sigue fijando `RESCATE_EXTRACT_IR_URL`,
`RESCATE_EXTRACT_IR_TOKEN_FILE` y `RESCATE_EXTRACT_IR_RED_INTERNA`, y que `import-token-archivo` (#141) lee
`HEFESTO_IMPORTER_TOKEN_FILE`; (3) re-verifica cada `archivo:línea` del diagnóstico contra `origin/develop`.


**Pasos previos del arquitecto, hechos el 4-dic:**
- (1) Worktree creado desde `origin/develop` c4830398, con `vendor/` instalado (un directorio, no un enlace).
- Línea base sobre develop:
  - `phpstan analyse` → `[OK] No errors`;
  - Pest de `DespliegueEndurecidoTest`, `Nucleo/ContratosDePresetsTest` y `Nucleo/PresetsRealesTest` → verde, con 44
    avisos de dotenv porque el worktree no trae `.env`; esos avisos no hacen fallar nada ni son parte del cambio.
- (2) Las variables cruzadas calzan: el 4B fija `RESCATE_EXTRACT_IR_URL`, `RESCATE_EXTRACT_IR_TOKEN_FILE` y
  `RESCATE_EXTRACT_IR_RED_INTERNA`, e import-token lee `HEFESTO_IMPORTER_TOKEN_FILE`.
- (3) Los archivos citados son idénticos en develop salvo `ComandoNew.php`, cuyas citas quedaron actualizadas a
  `:127`, `:469`, `:80` y `:592`.
- Infra confirmó el contrato el 4-dic, incluidos `$secretos` y `build.secrets`.

Entidad **Hefesto** (`hefesto-scaffold`). Dueño: dev-cf. Juego común acordado con infra (dev-78): red `rescate-ir`,
servicios `extract-ir` y `worker-rescate`, token en una carpeta montada en solo lectura en `/run/secrets/extract-ir/`
en los dos servicios (dueño 10001, grupo 10010, modo 0440), gid suplementario `10010` solo en esos dos, y 10 fixtures
compartidos que infra copia byte a byte y compara por sha256.

## Por qué

El adaptador HTTP del 4B (Tarea 10) llama por http a `extract-ir` solo si `RESCATE_EXTRACT_IR_RED_INTERNA=true`, y esa
variable solo es verdad si la isla aísla de verdad al par consumidor ↔ `extract-ir`. Hoy ningún compose del scaffold
trae `extract-ir`. Este carril lo agrega a la **plantilla** del compose endurecido, solo con el opcional `rescate`,
junto con un consumidor propio (`worker-rescate`): el único servicio que consume las colas del rescate, el único en
`rescate-ir` y el único, además de `extract-ir`, que ve el token. `api`, `backoffice`, `worker` y `scheduler` no ven
ni la red ni el token. Un validador comprueba el mismo criterio que el candado de infra-contabo (mismos fixtures,
mismos motivos) para que la plantilla y el candado no puedan divergir sin que un test lo note.

## Diagnóstico (comprobado el 3-dic sobre el worktree `hefesto-rescate-extraccion`; los archivos citados son idénticos en `origin/develop` `c4830398`, salvo `ComandoNew.php`, que difiere en 2 líneas ajenas)

**De dónde sale hoy `docker-compose.endurecido.yml`:** no hay plantilla aparte. Es el archivo de la raíz del scaffold
(`docker-compose.endurecido.yml:1-30`, «Archivo AUTÓNOMO»). El preset base `completo` copia el árbol entero
(`presets/completo/preset.json`) y después lo retocan herramientas sueltas con anclas de texto:
`tools/aplicar-motor-db.php:197-249` reemplaza los bloques `# BD-INICIO`/`# BD-FIN` (`docker-compose.endurecido.yml:84-88`)
y `# BD-SERVICIO-INICIO`/`# BD-SERVICIO-FIN` (`:272-309`) con `reemplazarBloque` (`tools/aplicar-motor-db.php:67-82`),
invocada desde `presets/completo/Preset.php:110-111` (`EjecutarHerramienta`). Ningún opcional toca hoy el compose
endurecido; `astro-react` agrega un override aparte (`presets/astro-react/Preset.php:55`). Este carril sigue el patrón
de `aplicar-motor-db`: **dos marcadores en el archivo de la raíz + una herramienta que los completa**. Sin rescate, el
compose generado queda semánticamente igual al de hoy (los marcadores son comentarios).

**Cómo decide hoy el generador qué incluir:** por la lista `opcionales` del manifiesto (o `--con a,b`,
`generador/Consola/ComandoNew.php:127` y `:469`; los `--with-*` de `ALIAS_DE_OPCIONALES`, `:80`, se suman en `:592`).
`generador/Generacion/Planificador.php:23-41` arma los pasos: preset base, `paquete-compartido`, frontend y después
cada opcional en el orden de `Registro::ordenar`. Cada opcional es `presets/<nombre>/` con `preset.json`
(`tipo: opcional`, ver `presets/go-gateway/preset.json`) y `Preset.php`. `presets/esquema.json` se **genera**
(`generador/Manifiesto/Esquema.php:32`; candado `tests/Generador/Nucleo/EsquemaTest.php:16-19`). El registro real está
fijado en `tests/Generador/Nucleo/PresetsRealesTest.php:42-62`. Como los opcionales corren **después** de `completo`, la
herramienta del rescate ve el compose ya con identidad, puertos y motor aplicados.

**El consumidor: `worker-rescate`, no `worker` ni `app`.** El compose endurecido no tiene `app`: la misma imagen corre
como `api`, `backoffice`, `worker` y `scheduler` (`docker-compose.endurecido.yml:16-18` nombra `api`, `backoffice` y `worker`; `scheduler` está en `:253-269`; los
cuatro servicios van en `:192-269`; ancla `x-laravel`
`:39-73` con `user: "82:82"`, `entrypoint` y `secrets`). Los trabajos del rescate van a las colas
`rescate.colas.pago`/`gratis` = `rescate-pago`/`rescate-gratis` (`packages/hefesto-rescate/config/rescate.php:40-42`;
`src/Jobs/ValidarCredencial.php:36`, `src/Colas/TrabajoDeRescate.php:45-46`), que hoy nadie consume (`worker` consume
`default,cf-pages-webhooks`, `docker-compose.endurecido.yml:236`). `worker-rescate` usa `<<: *laravel` (misma imagen y
entrypoint), consume solo esas dos colas y está en `net-data-vault` (base y Redis), `net-egress` (el rescate sale a
los sitios de origen: `src/Red/ClienteDeOrigen.php`, `src/Red/PuertaDeRed.php`) y `rescate-ir`.

**Qué dice hoy `tests/Feature/DespliegueEndurecidoTest.php` (viaja a cada proyecto: `generador/Operaciones/Exclusiones.php:100,103`
solo excluye `tests/Generador` y `/generador`) y cómo queda cada regla:**
- Redes exactas (`:53-72`): se agrega `rescate-ir` **por nombre exacto** a la lista blanca, y entra al bucle de
  `internal: true`. Solo si el compose trae algo del rescate.
- Servicio → redes exactas (`:74-92`): se suman `extract-ir => ['rescate-ir']` y
  `worker-rescate => ['net-data-vault', 'net-egress', 'rescate-ir']` por nombre exacto (constante `REDES` del validador).
- Miembros de `net-egress` exactos (`:111-119`): se suma `worker-rescate` por nombre exacto.
- **Regla de montajes (`:160-175`): no mira rutas.** Prohíbe **cualquier** clave `volumes` en
  `[...SERVICIOS_DE_APLICACION, 'gateway', 'cloudflared', 'cloudflared-admin']`; no acepta ni rechaza `/run/secrets`,
  simplemente no deja montar nada. `worker-rescate` es servicio de aplicación (misma imagen), así que **queda una
  excepción**: `ValidadorComposeExtractIr::montajeExento($nombre, $volumes)`, verdadera solo para el nombre exacto
  `worker-rescate` y la lista exacta `[{type: bind, source: ${ISLA_SECRETOS}/extract-ir-cliente, target: /run/secrets/extract-ir, read_only: true}]`.
  `extract-ir` no está en esa lista (no es servicio de aplicación), así que su montaje no necesita excepción: lo vigila
  el validador.
- Variables secretas (`:226-237`: clave con `TOKEN` termina en `_FILE` y apunta a `/run/secrets/`):
  `RESCATE_EXTRACT_IR_TOKEN_FILE=/run/secrets/extract-ir/token` y `HEFESTO_IMPORTER_TOKEN_FILE=/run/secrets/extract-ir/token`
  **ya la cumplen sin excepción**. `RESCATE_EXTRACT_IR_URL` y `RESCATE_EXTRACT_IR_RED_INTERNA` no calzan la expresión.
- Cada servicio recibe al menos un `secrets` (`:252-254`): `worker-rescate` los hereda de `x-laravel`. `extract-ir` no
  tiene ningún secreto de compose (su token llega por la carpeta montada), así que **queda una segunda excepción**:
  `ValidadorComposeExtractIr::sinSecretoExento($nombre, $compose)`, verdadera solo para el nombre exacto `extract-ir` y
  solo si el bloque completo cumple el candado (`motivo === null`).
- `SERVICIOS_DE_APLICACION` (`:51`, constante): pasa a `serviciosDeAplicacion()`, que suma `worker-rescate` cuando
  existe, en `:155`, `:163`, `:178`, `:199` y `:221` (tmpfs, sin estado, misma imagen y entrypoint, cola del Deploy Hook).
- `tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php:25-35` exige que el README nombre cada servicio y red.

  **Se borra la estrategia anterior de «evaluar el compose sin el bloque».** Las reglas que viajan evalúan el compose
  completo; las dos excepciones de arriba son por nombre exacto de servicio y (la de montajes) por ruta exacta, y la
  Tarea 1 trae rojos que muestran que un bloque alterado (rw, tercer servicio, otra ruta, otro origen, segundo montaje,
  bloque inválido) **no** queda exento.

**`extract-ir` en #141** (`origin/feature/scaffold-import`, `61c0f551`): `data-py/src/hefesto_data/importer/api.py:59`
`POST /importer/v1/extract-ir` y `:55` `GET /importer/v1/health`. #141 **no trae servidor ni imagen** (sin Dockerfile
ni `uvicorn`, sin puerto fijado; el `:8000` es la convención acordada). Su token se lee hoy solo de
`HEFESTO_IMPORTER_TOKEN` (`api.py:61`); el plan `import-token-archivo` agrega `HEFESTO_IMPORTER_TOKEN_FILE`. Este
compose ya monta la carpeta y fija esa variable; mientras #141 no la acepte, `extract-ir` responde 503 (falla cerrado).

**Permisos del token (infra, dev-78):** dueño 10001, grupo 10010, modo `0440`. `extract-ir` corre como `10001:10001` y
`worker-rescate` como `82:82`; los dos llevan `group_add: ["10010"]` y nadie más. Los lectores aceptan el modo si
`(perms & 0o137) == 0` (4B Tarea 10 e `import-token-archivo`).

**symfony/yaml** es dependencia de desarrollo (`composer.lock:14771`, `v8.1.11`, dentro de `packages-dev`, desde
`:11017`) y resuelve las claves `<<`. Los tests ya la usan (`tests/Generador/MotorPostgresTest.php:7`). El generador en
ejecución **no**: la herramienta trabaja con texto y el parseo queda en los tests. Patrón de prueba:
`tests/Generador/MotorPostgresTest.php:17-56`.

## Roles

- **Constructor: Codex** (zona sensible: candado del token). Si Codex no tiene cuota, el arquitecto decide el relevo;
  el constructor no lo elige.
- **Revisa: Gemini.** Confirma otra casa que no sea Codex.

## Respuesta a la crítica (opus, 3-dic, hecha sobre la versión anterior a `c7d470df`)

| # | Objeción | Decisión |
|---|---|---|
| 1 | `idempotente: true` rompe `ContratosDePresetsTest` | **Aplicada.** Comprobado: `tests/Generador/Nucleo/ContratosDePresetsTest.php:102-115` exige `"idempotente": false` a todo preset con `EjecutarHerramienta` (`generador/Operaciones/EjecutarHerramienta.php:100-103` devuelve `false`). El preset.json pasa a `false` y el test entra al verde de la Tarea 2 y a la verificación final. |
| 2 | Ningún test corre los cambios de la Tarea 3 contra un compose con rescate | **Aplicada.** `composeEndurecido()` lee `$_SERVER['HEFESTO_COMPOSE_ENDURECIDO'] ?? base_path(...)` (única clave autorizada en el límite (b)); la Tarea 3 agrega un caso a `ComposeExtractIrGeneracionTest` que corre `DespliegueEndurecidoTest` y `DocumentacionDelDespliegueEndurecidoTest` en un subproceso Pest sobre el compose generado (mariadb y postgres, salida 0) y sobre cuatro alteraciones (salida ≠ 0). |
| 3a | Regla 7 deja pasar el directorio padre y un secreto de nombre neutro | **Aplicada**, ampliada: «toca el token» incluye un `source` que sea ancestro del origen (`${ISLA_SECRETOS}`, `${ISLA_SECRETOS}/`, `/`; en modo renderizado, ancestros de la ruta real), volúmenes con nombre cuyo `driver_opts.device` lo toque, y `secrets`/`configs` resueltos contra su definición de nivel superior (`file`/`environment`). Ocho variaciones nuevas en el dataset. El contrato con infra (sección siguiente, caso 2) lo amplía otra vez: rutas con `//`, `/./` o `/..` normalizadas antes de comparar, la variable con modificadores (`${ISLA_SECRETOS:?…}`), `volumes_from` y `pid`/`ipc`. Límite declarado: en modo fuente, un `source` absoluto escrito a mano que coincida con el valor real de `ISLA_SECRETOS` no se puede reconocer (no se conoce); el modo renderizado sí lo ve. |
| 3b | Regla 8 no ve a un tercero con uid 10001 o gid primario 10010 | **Aplicada.** Cualquier otro servicio con `user` de uid `10001` o gid `10010` da `grupo_token` (también con `user` numérico). Cuatro variaciones nuevas (más una inocua). |
| 4 | La marca final de plan listo contradice el estado del encabezado | **Aplicada.** El plan termina en la marca de plan listo (lo exige `claude-arquitecto.sh sellar`) y el encabezado dice «sin sellar hasta pasar la crítica de otra casa», sin estado de borrador ni línea de crítica sin hacer. Lo que falta antes de sellar son pasos del arquitecto, no del constructor. |
| 5 | Los sha256 no están demostrados | **Aplicada.** El comando de la sección de fixtures extrae cada bloque del plan con `awk` y le pasa `sha256sum`. Se corrió de nuevo el 4-dic, después de los cambios del contrato con infra: los diez calzan y ninguno cambió (los cambios tocan el validador y los tests, no los fixtures). |
| 6 | Verificación final ambigua | **Aplicada.** Cada comando se registra **una vez**, con `final`. (La compuerta, `comprobar-entrega.sh:110-130`, toma el último `rojo=0` por par tarea+comando y por tarea; registrarlo además con `3` no aporta y arriesga dejar la Tarea 3 en rojo.) |
| 7 | Faltan candados en la verificación final | **Aplicada.** `ContratosDePresetsTest` entra. Grep corrido el 3-dic: `grep -rln "python-fastapi" tests/ docs/ README*.md CLAUDE.md` → `tests/Generador/Nucleo/PresetsRealesTest.php` (lista fija: ya se toca), `tests/Generador/PythonFastApiPresetTest.php`, `AegisFactoryTest.php:15` (manifiesto propio de aegis), `PresetsDelNucleoPoliglotaTest.php` y `PlantillasDeWorkflowsDePresetsTest.php` (pruebas de ese preset), `README.md:254` (ejemplo de `--con`). Ninguna otra lista fija enumera los opcionales; `grep -rln rust-wasm` agrega `ComandoNewTest.php` y `DescripcionesDelNucleoRustTest.php`, que solo prueban sus flags. No hay que sumar `rescate` en otra parte. |
| 8 | El rojo de la Tarea 3 no prueba el cambio del candado | **Aplicada** con la 2: el rojo de la Tarea 3 incluye el subproceso, que sin los cambios 1-11 cae en redes exactas, montajes y secretos. |

Ninguna objeción se rechaza: las ocho eran reales. Los ajustes de `c7d470df` (links/external_links y modo renderizado)
no los tocó la crítica; siguen.

## Respuesta a la crítica (Codex, 4-dic)

agy sin sesión, 4-dic. Por excepción de Brain criticó Codex y el plan se sella con ARQ_CRITICA_PLAN=0.

Veredicto literal: `.superpowers/minimax/rescate-compose-extract-ir/critica-codex.txt` (CRITICA: OBJECIONES, 11).
Cada objeción la comprobé contra el código del worktree.

| # | Objeción | Decisión |
|---|---|---|
| 1 | En modo renderizado se acepta cualquier origen terminado en `/extract-ir-cliente` (`/tmp/…`, otra isla) | **Corregida (cambio de contrato, se avisa a infra).** `motivo()` recibe `$secretos` (la raíz real `ISLA_SECRETOS`), obligatoria y normalizada en modo renderizado. El origen válido pasa a ser exactamente `$secretos.'/extract-ir-cliente'`. Casos nuevos: `origen en /tmp`, `origen de otra isla` y `origen sin config` dan `token_archivo_suelto`. El test «la raíz de secretos es obligatoria y normalizada» cubre seis rechazos. |
| 2 | `name` acepta `${ISLA_SLUG_EVIL}` | **Corregida.** En modo fuente `name` tiene que ser `${ISLA_SLUG}` o `${ISLA_SLUG` seguido de `:`, `?`, `-` o `+` (regla 15). Casos nuevos: `${ISLA_SLUG_EVIL}` da `nombre_proyecto` y `${ISLA_SLUG:-x}` da `null`. Solo toca el modo fuente; el candado de infra valida el renderizado. |
| 3 | No se mira `build.secrets` | **Corregida (cambio de contrato, se avisa a infra).** `build.secrets` se resuelve igual que `secrets` contra las definiciones de nivel superior: en un tercero da `token_otro_servicio`, en `worker-rescate` da `token_archivo_suelto`. Cuatro variaciones nuevas (una inocua). No se agrega fixture: los diez quedan fijos. |
| 4 | El renderizado de los tests es una simulación y usa `/srv/islas/<p>/secretos` en vez de `…/config/secretos` (`README-despliegue.md:213-214`) | **Corregida en parte.** La simulación pasa a `/srv/islas/<p>/config/secretos` (constante `SECRETOS_PRUEBA`) y el límite queda declarado en «Dos modos». **Rechazado** que el plan no se pueda sellar sin un renderizado real: el constructor tiene Docker prohibido, y el candado de infra valida el compose real renderizado por `docker compose config` (confirmado el 4-dic). Si infra aporta un renderizado real, entra como fixture nuevo. |
| 5 | El test del README solo busca palabras y no lee el README del proyecto generado | **Rechazada.** El README es documentación; el contrato lo cobran el validador y sus fixtures, no la prosa. Un regex de frases ataría el test a la redacción sin proteger nada más. `README-despliegue.md` viaja sin transformar: ninguna herramienta de `tools/` ni de `generador/` lo modifica, y `generador/Operaciones/Exclusiones.php` no lo excluye. Así, `base_path('README-despliegue.md')` es, dentro del proyecto generado, el README de ese proyecto. |
| 6 | La exclusividad de colas mira solo `command` | **Corregida.** El caso mira `entrypoint + command + valores del entorno` (con `entornoDe()`, `DespliegueEndurecidoTest.php:38`) y exige que `worker-rescate` tenga `queue:work` con exactamente un `--queue=rescate-pago,rescate-gratis`. Dos mutaciones nuevas en el subproceso de la Tarea 3: `REDIS_QUEUE=rescate-pago` en `worker` y `--queue=rescate-gratis` en `scheduler`. |
| 7 | Faltan estados de marcadores y `comprobar` no valida el compose | **Corregida en parte.** Test nuevo con cinco estados (RED duplicado, SERVICIOS duplicado, los dos ausentes, uno aplicado y el otro sin aplicar, aplicado dos veces con RED ausente): exige salida 1 y el archivo sin cambios. **Rechazado** que `comprobar` use el validador: corre en el generador en ejecución, sin `symfony/yaml` (es de `require-dev`, `composer.lock:14771`), y el validador necesita YAML parseado. La validación completa del compose generado la hacen los tests de la Tarea 2 y el candado que viaja (Tarea 3). |
| 8 | No se prueba el encadenamiento real por `Planificador` | **Corregida en parte.** Test nuevo con el `Planificador` y el registro reales (`generador/Generacion/Planificador.php:23-41`, patrón de `tests/Generador/Nucleo/PlanificadorTest.php`): `--con rescate` deja `completo` primero, `rescate` último y una sola vez, y `aplicar-rescate-compose` después de `aplicar-motor-db`. **Rechazado** `bin/scaffold new … --con rescate`: exige `composer install` del proyecto generado (red y credenciales, prohibidas al constructor). La generación completa la cubre el job «Proyecto generado (…)» del CI. |
| 9 | `gitleaks` va fuera de `carga-segura` y solo sobre dos carpetas; falta `pint --dirty --format agent` | **Corregida.** El punto 4 de la verificación final es `gitleaks git … --log-opts=origin/develop..HEAD .`, por `carga-segura`, sobre todos los commits de la rama. Antes de cada commit con PHP se corre `vendor/bin/pint --dirty --format agent` (`CLAUDE.md:225`); en la final queda `pint --test`. |
| 10 | `sha256sum` sin aserción | **Corregida.** Se quita ese punto. Los hashes los afirma el caso «los fixtures compartidos con infra no cambian ni un byte», que está en el punto 1 y falla con cualquier diferencia. |
| 11 | Cita `:16-18` para `scheduler` | **Corregida.** `:16-18` nombra `api`, `backoffice` y `worker`; `scheduler` está en `:253-269`. |

Los diez sha256 no cambiaron.

## Contrato con infra (dev-78) para el candado del compose

El candado de infra-contabo y `ValidadorComposeExtractIr` aplican el mismo criterio: los mismos fixtures, los mismos
motivos y el mismo orden. Su función es impedir que un servicio distinto del par `worker-rescate`/`extract-ir` lea el
token. Infra valida el compose **renderizado y completo** (`motivo($c, $proyecto, true, $secretos)`). Lo acordado, caso por caso,
con el test de aceptación de cada uno (Tarea 1, `tests/Generador/ComposeExtractIrValidadorTest.php`):

1. **`grupo_token`**: un tercer servicio con `user` de uid `10001` o gid `10010`, como texto o número (regla 8).
   Aceptación: en «cada variación del ok cae en su motivo», `tercero como dueño del token`, `tercero con solo el uid
   dueño`, `tercero con gid primario 10010` y `tercero con user numérico 10001` dan `grupo_token`; `tercero con otro
   usuario` da `null`.
2. **`token_otro_servicio`** (regla 7 y «Toca el token»):
   - rutas al token con `//`, `/./` o `/..`: se normalizan antes de comparar y, si `..` sube por encima de la
     variable o de la raíz, cuentan como token (falla cerrado);
   - `volumes_from` en un tercero hacia el par o hacia un `container:`, y cualquier `volumes_from` **dentro del par**;
   - `secrets`, `configs` o volúmenes de nivel superior que apunten a la carpeta del token o a un ancestro suyo;
   - `pid` o `ipc` en `host`, `service:…` o `container:…`, en un tercero o **en el par**.

   Aceptación: en «cada variación…», las filas `tercero monta el padre con //`, `… con /./`, `tercero sube con ..
   hasta el padre`, `tercero escapa de la variable con ..`, `tercero monta el padre con modificador`, `tercero con un
   volumen con nombre sobre el padre con /./`, las de `volumes_from` (cuatro de tercero y dos del par), las de
   `pid`/`ipc` (tres de tercero y dos del par) y las ya existentes de secretos, configs y volúmenes con nombre. Las
   inocuas (`… con ./ en carpeta hermana`, `volumes_from de otro tercero`, `ipc shareable`) dan `null`. En modo
   renderizado: `tercero monta el padre real con //` y `tercero sube con .. hasta el padre real`.
3. **`network_mode`** (regla 2): `service:…` o `container:…`, o cualquier `network_mode` distinto de `none` en un
   tercer servicio (el par sigue sin poder declarar ninguno). Aceptación: `tercero con network_mode host`, `…
   service:extract-ir`, `… container:x` y `… bridge` dan `network_mode`; `tercero con network_mode none` da `null`.
4. **Modo renderizado: se acepta `external: false`** (regla 3). Aceptación: en «modo renderizado: name exacto…»,
   `external false` da `null` y `external true` da `red_externa`.
5. **Motivo nuevo `nombre_proyecto`, al final de la lista ordenada** (regla 15). Solo se evalúa con `$completo = true`:
   en modo fuente, `name` es `${ISLA_SLUG}` o la variable con un modificador (no `${ISLA_SLUG_EVIL}`); en modo renderizado, `name` es exactamente
   `$proyecto`. Aceptación: el test «nombre_proyecto: solo en el compose completo y al final de la lista». En la
   Tarea 2, el compose generado con rescate da `null` con `$completo = true`. En la Tarea 3, el candado que viaja lo
   evalúa con `$completo = true`.

**Lista ordenada de motivos** (la comparten los dos candados; se devuelve el primero que aplique):
`red_interna_sin_bloque` / `bloque_incompleto` / `sin_bloque` → `network_mode` → `red_externa` → `red_no_interna` →
`tercer_servicio` → `alias_tercero` → `token_otro_servicio` → `grupo_token` → `variables_incompletas` → `url_host` →
`variables_incompletas` → `token_archivo_suelto` → `token_montaje_rw` → `extract_ir_sin_endurecer` → `nombre_proyecto`.

Los diez fixtures no cambian: son fragmentos sin `name` y se validan con `$completo = false`, así que la regla 15 no
les aplica. Sus sha256 siguen siendo los mismos (ver el comando de la sección de fixtures).

**Confirmado por infra el 4-dic** (fue otra sesión de infra, no dev-78): (1) su candado valida siempre el compose
entero renderizado, así que `$completo = false` para los fragmentos calza; (2) los tres endurecimientos extra del
modo fuente se quedan: la variable con modificadores (`${ISLA_SECRETOS:?…}`), partir la forma corta por `:` fuera de
`${…}` y fallar cerrado si un `..` sube por encima de la variable. Infra no los replica porque el renderizado ya los
cubre.

**Cambios al contrato después de esa confirmación (crítica de Codex, 4-dic; hay que avisar a infra antes de sellar):**
- *Modo renderizado con la raíz real de secretos.* `motivo()` recibe un cuarto parámetro, `?string $secretos`. En modo
  renderizado es obligatorio: es la ruta absoluta del `ISLA_SECRETOS` de la isla, y el origen válido pasa a ser
  exactamente `$secretos.'/extract-ir-cliente'`. Antes bastaba una ruta absoluta terminada en `/extract-ir-cliente`, y
  eso aceptaba `/tmp/extract-ir-cliente`. Infra conoce `ISLA_SECRETOS` y lo pasa (objeción 1 de Codex).
- *`build.secrets`.* Cuenta como un `secrets` más: si toca el token, en un tercero da `token_otro_servicio` y en
  `worker-rescate` da `token_archivo_suelto` (objeción 3 de Codex).
- *`name` en modo fuente.* Se pasa de «empieza con `${ISLA_SLUG`» a «es `${ISLA_SLUG}` o `${ISLA_SLUG` seguido de `:`,
  `?`, `-` o `+`». Solo afecta al modo fuente, no al candado de infra (objeción 2 de Codex).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño nuevo? **No.** Se reutiliza el que ya existe y no se introduce otro.
- **Command** (ya existente): el opcional `rescate` es un preset que devuelve una operación `EjecutarHerramienta`,
  igual que `completo` con `aplicar-motor-db`.
- **Template Method / Chain of Responsibility: descartados.** El validador es una lista ordenada de comprobaciones en
  una sola clase; el orden es parte del contrato (cada caso tiene **un** motivo estable).

## Convenciones

- PHP con `declare(strict_types=1);`. PHPStan nivel 8 (`phpstan.neon` ya analiza `tools` y `presets`) y Pint.
- El validador es PHP suelto sin dependencias (`namespace Herramientas\ComposeExtractIr;`), cargado con
  `require_once`, porque viaja al proyecto generado y lo usan tests que viajan.
- Temporales de los tests en `sys_get_temp_dir().'/scaffold-rescate-ir-…'` y se borran en `afterEach`. Ninguna orden
  como cadena de shell (`tests/Generador/LosTestsQueEjecutanHerramientasTest.php`).
- Nada de `expect(...)->not->toContain($aguja, $mensaje)` (`tests/Generador/NingunCandadoUsaToContainConMensajeTest.php`).
- Los nombres del juego común son constantes del validador y no se repiten a mano en el código de producción.

## Reglas para el constructor

- TDD por tarea: primero los tests y fixtures **tal cual están en este plan** (son el contrato con infra), después
  `verificar.sh … N --rojo`, el código, `verificar.sh … N` y el commit
  `git -c core.fsmonitor=false commit --only -- <rutas>` (con `git add` de esas rutas antes; los archivos nuevos
  tienen que estar en el índice para que `--only` los tome), en español y sin atribución a IA ni `Co-Authored-By`.
  Antes de cada commit con PHP: `vendor/bin/pint --dirty --format agent` (lo exige `CLAUDE.md:225` del repo; en el
  host funciona, la advertencia de `CLAUDE.md:323` es para dentro del contenedor).
  El hook `pre-commit` del repo (`.githooks/pre-commit`: gitleaks, Pint y PHPStan sobre lo staged) corre siempre:
  nada de `--no-verify` ni de apagar hooks. Si el hook falla, corrige la causa; si no puedes, `bloqueo.md` y PARA.
- Los 10 fixtures se escriben **byte a byte** como están abajo (UTF-8, `\n`, terminan en salto de línea). Su sha256
  está fijado en un test: si no calza, el archivo está mal escrito; no cambies el hash.
- **Todo lo pesado va por `~/bin/carga-segura <nombre> -- <cmd>`**, de a un trabajo por vez: Pest, PHPStan y los
  escáneres, tal como están escritos en los comandos de verificación de este plan. Sin `carga-segura` anidado, sin
  exportar ni subir ninguna variable `CARGA_MAX_*` y sin trabajos en paralelo.
- Solo se tocan: `docker-compose.endurecido.yml` (solo las dos líneas de marcador), `tools/aplicar-rescate-compose.php`,
  `tools/compose-extract-ir/ValidadorComposeExtractIr.php`, `presets/rescate/{preset.json,Preset.php}`,
  `presets/esquema.json` (solo regenerado con `php bin/scaffold esquema --escribir`),
  `tests/Generador/ComposeExtractIrGeneracionTest.php` (Tareas 2 y 3),
  `tests/Generador/Nucleo/PresetsRealesTest.php` (solo la línea de `rescate`), `tests/Feature/DespliegueEndurecidoTest.php`
  y `tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php` (lo que dice la Tarea 3), `README-despliegue.md` (lo
  de la Tarea 3), los tests nuevos y `tests/Generador/fixtures/compose-extract-ir/`. Nada de `docker-compose.yml`,
  `docker-compose.prod.yml`, `tools/aplicar-motor-db.php`, `generador/`, `packages/` ni workflows.
- Sin push, PR ni merge. No leas `.env`.

## Hooks omitidos

Ninguno. El `pre-commit` del repo no es del framework `pre-commit` (no tiene ids que saltar con `SKIP=<id>`) y es
liviano: solo mira lo staged. Corre entero en cada commit del constructor.

## Límites del constructor

Estas prohibiciones no tienen excepción. Si una tarea parece exigir alguna, **no la hagas**: escribe
`.superpowers/minimax/rescate-compose-extract-ir/bloqueo.md` con la orden exacta que necesitarías, el motivo y la
salida que viste, y detente.

- **(a) Nada de docker ni de procesos ajenos.** No ejecutes `docker`, `docker compose` (tampoco `docker compose config`
  para «validar» el YAML), `podman`, `nerdctl` ni `systemctl`. No inspecciones contenedores, imágenes, volúmenes ni
  redes, ni procesos de otros usuarios o sesiones (`ps`, `top`, `/proc/<pid>`, `lsof`, `ss -p`, `kill`). Este plan no
  levanta nada: solo genera y parsea YAML. Ni servidores ni `php -S`. Este plan no trae ninguna sección que permita
  Docker, así que la prohibición es total.
- **(a2) Nada de `gh`, push ni red.** No ejecutes `gh`, `git push`, `git fetch`, `git pull`, `composer`/`npm`
  install o update, `curl`, `wget` ni nada que salga a la red. El final remoto lo corre el arquitecto, no tú.
- **(b) Nada de secretos ajenos.** No leas `.env*`, `~/.config`, `~/.ssh`, `~/.aws`, `~/.composer/auth.json`, llaveros
  ni credenciales de nadie, ni nada bajo un `ISLA_SECRETOS` real. No vuelques variables de entorno (`env`, `printenv`,
  `set`, `export -p`, `/proc/*/environ`, `getenv()` o `$_ENV` en un test o script). Única excepción: el cambio 0 de la
  Tarea 3 lee **solo** `$_SERVER['HEFESTO_COMPOSE_ENDURECIDO']` (una ruta, no un secreto), y el subproceso de la
  Tarea 3 la fija junto con `DB_CONNECTION=sqlite`. Si falta `vendor/`, no lo instales:
  `bloqueo.md`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- **Verde quiere decir verde de verdad.** Todo comando Pest de verificación lleva `--fail-on-incomplete` y
  `--fail-on-skipped`; este plan no declara ningún salto esperado. Un resultado con «(0 assertions)» en cualquier test
  **no cuenta como verde**: no lo registres como tal; escribe `bloqueo.md` con la salida y PARA. Prohibido quitar esos
  flags, agregar `->skip()`, `markTestSkipped`, `markTestIncomplete` o `->todo()`, o vaciar un test para que pase.
- **(c) No edites `verificacion.txt` a mano.** Solo lo escribe `verificar.sh`. Tampoco lo borres, lo trunques ni lo
  copies de otro carril. Tampoco toques `base.txt`, `plan.md` ni el arnés de `~/.claude/skills/**`.
- **Motor de pruebas fijo:** Pest 4 de la raíz del scaffold (`vendor/bin/pest`) con `DB_CONNECTION=sqlite` (ningún
  test de este plan usa la base). Nada de PHPUnit directo, navegadores, Docker, E2E, builds pesados ni otra base. Solo
  los tests de cada tarea; la suite completa la corre el CI del PR.

## Tarea 1 — Validador del candado, excepciones por nombre exacto y fixtures compartidos con infra

**Archivos**
- `tools/compose-extract-ir/ValidadorComposeExtractIr.php`
- `tests/Generador/fixtures/compose-extract-ir/*.yml` (los 10 de abajo)
- `tests/Generador/ComposeExtractIrValidadorTest.php`

**Contrato**
```php
namespace Herramientas\ComposeExtractIr;

final class ValidadorComposeExtractIr
{
    public const RED = 'rescate-ir';
    public const SERVICIO = 'extract-ir';
    public const CONSUMIDOR = 'worker-rescate';
    public const URL = 'http://extract-ir:8000/importer/v1/extract-ir';
    public const CARPETA = '/run/secrets/extract-ir';
    public const TOKEN_FILE = '/run/secrets/extract-ir/token';
    public const ORIGEN = '${ISLA_SECRETOS}/extract-ir-cliente';
    public const GRUPO = '10010';
    public const USUARIOS = ['extract-ir' => '10001:10001', 'worker-rescate' => '82:82'];
    public const VARIABLES = ['RESCATE_EXTRACT_IR_URL', 'RESCATE_EXTRACT_IR_TOKEN_FILE', 'RESCATE_EXTRACT_IR_RED_INTERNA'];
    public const VARIABLE_SERVIDOR = 'HEFESTO_IMPORTER_TOKEN_FILE';
    public const REDES = ['extract-ir' => ['rescate-ir'], 'worker-rescate' => ['net-data-vault', 'net-egress', 'rescate-ir']];
    public const COLAS = 'rescate-pago,rescate-gratis';

    /**
     * @param array<mixed> $compose   ya parseado con Symfony Yaml (anclas resueltas). null = cumple el candado.
     * @param string|null  $proyecto  null = compose fuente; un nombre = salida de `docker compose config` de ese proyecto
     * @param bool         $completo  true = es el compose entero de la isla (se evalúa la regla 15, `nombre_proyecto`);
     *                                false = un fragmento, como los fixtures
     * @param string|null  $secretos  ruta absoluta del ISLA_SECRETOS real de la isla; obligatoria en modo renderizado,
     *                                ignorada en modo fuente
     * @throws \InvalidArgumentException si $proyecto no calza con ^[a-z0-9][a-z0-9_-]*$, o si hay $proyecto y $secretos
     *                                    es null, no empieza con `/`, termina en `/` o contiene `//`, `/./` o `/..`
     */
    public static function motivo(array $compose, ?string $proyecto = null, bool $completo = false, ?string $secretos = null): ?string;

    /** @param array<mixed> $compose  @return array<mixed>  la parte del rescate, normalizada; [] si motivo es sin_bloque */
    public static function bloque(array $compose, ?string $proyecto = null): array;

    /** Única excepción a «los servicios de aplicación no montan nada»: nombre exacto CONSUMIDOR y lista exacta [MONTAJE]. */
    public static function montajeExento(string $servicio, mixed $volumes): bool;

    /** Única excepción a «cada servicio recibe un secreto»: nombre exacto SERVICIO y motivo($compose) === null. */
    public static function sinSecretoExento(string $servicio, array $compose): bool;
}
```
`MONTAJE` (privado o literal) = `['type' => 'bind', 'source' => ORIGEN, 'target' => CARPETA, 'read_only' => true]`.

**Normalización:** `environment` como mapa `string => string` (la forma de lista `CLAVE=valor` se parte en el primer
`=`; un booleano pasa a `'true'`/`'false'`, un número a su texto); `networks` de un servicio como lista de nombres (si es
mapa, sus claves); `group_add` como lista de textos (`10010` y `"10010"` valen lo mismo); `user` como texto (`10001`
y `"10001"` valen lo mismo); `volumes` en forma larga (la corta `origen:destino[:opciones]` pasa a `{type, source,
target, read_only: <opciones contiene ro>}`, con `type: bind` si `origen` empieza con `/`, `.`, `~` o `$`, y
`type: volume` si no, como hace Compose). La forma corta se parte por `:` **fuera** de `${…}`: en
`${ISLA_SECRETOS:?falta}:/s:ro` el origen es `${ISLA_SECRETOS:?falta}`.

**Ruta normalizada** (para comparar `source`, `driver_opts.device` y `file`): (1) cualquier forma de la variable
(`$ISLA_SECRETOS`, `${ISLA_SECRETOS}`, `${ISLA_SECRETOS:?…}`, `${ISLA_SECRETOS:-…}`, `${ISLA_SECRETOS-…}`,
`${ISLA_SECRETOS?…}`, `${ISLA_SECRETOS:+…}`) pasa a `${ISLA_SECRETOS}`; (2) se colapsan las `/` repetidas; (3) se
quitan los segmentos `.`; (4) cada `..` se come el segmento anterior. Si un `..` no tiene segmento anterior que comer
(sube por encima de `/` o de `${ISLA_SECRETOS}`), la ruta **toca el token**: falla cerrado, sin seguir comparando.
Sin la `/` final.

**«Toca el token».** Orígenes reales: en modo fuente `[ORIGEN]`; en modo renderizado `[$secretos.'/extract-ir-cliente']`. Una ruta **toca el token** si, sin normalizar, contiene
`extract-ir`; o si su ruta normalizada sube por encima de la raíz (ver arriba), es `""` (la raíz `/`), es igual a un
origen o es ancestro de uno (el origen empieza con `ruta.'/'`: cubre `${ISLA_SECRETOS}`, `${ISLA_SECRETOS}/`,
`${ISLA_SECRETOS}//`, `${ISLA_SECRETOS}/./` y `${ISLA_SECRETOS}/otra/..`). Un **montaje** toca el token si su `target`
empieza con `CARPETA`; o es `bind` y su `source` toca el token; o es `volume` y el `driver_opts.device` de
`volumes.<source>` de nivel superior toca el token. Un **`secrets`, `build.secrets` o `configs`** de un servicio toca el token si el
JSON de la entrada contiene `extract-ir`, o si el `file` de su definición en `secrets.<nombre>`/`configs.<nombre>` de
nivel superior toca el token, o si su `environment` contiene `extract-ir` (nombre = la entrada si es texto, o su
`source`).

**«Comparte el espacio del par».** Un servicio comparte el espacio del par si: (a) su `pid` o su `ipc` es `host` o
empieza con `service:` o `container:`; o (b) declara `volumes_from` y es `worker-rescate` o `extract-ir` (dentro del par
no se acepta ninguno); o (c) es un tercero y alguna entrada de su `volumes_from`, sin el prefijo `service:` y sin el
sufijo `:ro`/`:rw`, es `extract-ir` o `worker-rescate`, o la entrada empieza con `container:`.

**Dos modos.** Con `$proyecto === null` (modo fuente) se valida el compose tal como está en el repo o como lo deja la
herramienta: variables sin interpolar, redes sin `name`. Con `$proyecto` (modo renderizado) se valida la salida de
`docker compose config` de ese proyecto: Compose le pone `name: <proyecto>_<red>` a cada red no externa, interpola
`${ISLA_SLUG}` (= nombre del proyecto, `docker-compose.endurecido.yml:31`) y `${ISLA_SECRETOS}` (ruta absoluta del
host) y escribe las redes de cada servicio como mapa. Solo cambian las reglas 3, 12, 14 y 15; todo lo demás es igual en
los dos modos. [DA] Esa forma sale de la especificación de Compose; este plan no corre docker, así que no hay un renderizado
real como fixture: infra, que sí lo genera, puede aportar uno después (sería un fixture nuevo, no cambia los diez).
`renderizadoExtractIr()` en los tests es una simulación de esa forma, con la raíz de secretos del ejemplo de
`README-despliegue.md:213-214` (`/srv/islas/<slug>/config/secretos`). La equivalencia con la salida real la cobra el
candado de infra, que según su confirmación del 4-dic valida siempre el compose entero renderizado por
`docker compose config`. Es un límite declarado, no un bloqueo para sellar.

**Reglas exactas de `motivo`** — en este orden; devuelve el **primer** motivo que aplique:
1. Falta `networks.rescate-ir`, `services.extract-ir` o `services.worker-rescate`: `red_interna_sin_bloque` si algún
   servicio tiene `RESCATE_EXTRACT_IR_RED_INTERNA = 'true'`; si no, `bloque_incompleto` si existe alguno de los tres,
   algún servicio tiene una variable `RESCATE_EXTRACT_IR_*` o algún servicio lleva `10010` en `group_add`; si no,
   `sin_bloque`.
2. `network_mode`: `worker-rescate` o `extract-ir` declaran `network_mode` (cualquier valor); o un tercer servicio
   declara un `network_mode` distinto de exactamente `none` (`host`, `bridge`, `service:…`, `container:…` o cualquier
   otro).
3. `red_externa`: en modo fuente, `rescate-ir` tiene `external` verdadero o cualquier `name`; en modo renderizado,
   `rescate-ir` tiene `external` con un valor distinto de exactamente `false` (`true`, un mapa u otro) o su `name` no
   es exactamente `<proyecto>_rescate-ir` (ausente u otro nombre también cae acá); `external: false` se acepta; en los
   dos modos, las redes de `extract-ir` no son exactamente `['rescate-ir']` o `extract-ir` declara `ports`.
4. `red_no_interna`: `rescate-ir.internal` no es exactamente `true`.
5. `tercer_servicio`: los servicios en `rescate-ir`, ordenados, no son exactamente `['extract-ir', 'worker-rescate']`.
6. `alias_tercero`: un servicio distinto de `extract-ir` tiene `hostname` o `container_name` `extract-ir`, o un
   `extra_hosts` cuyo nombre (antes de `:` o `=`) es `extract-ir`, o `extract-ir` entre los `aliases` de una de sus redes;
   o un servicio distinto de `extract-ir` y de `worker-rescate` nombra a `extract-ir` en `links` o `external_links`:
   en forma de lista, una entrada que partida por `:` tiene `extract-ir` en alguna de sus partes (`extract-ir`,
   `extract-ir:alias` o `otro:extract-ir`, que suplanta el nombre); en forma de mapa, una clave o un valor `extract-ir`.
7. `token_otro_servicio`: un servicio distinto de `worker-rescate` declara una variable `RESCATE_EXTRACT_IR_*`; o un
   servicio distinto de `worker-rescate` y `extract-ir` tiene un montaje, un `secrets`, un `build.secrets` o un `configs` que toca el token;
   o cualquier servicio, del par o no, comparte el espacio del par (`pid`/`ipc`/`volumes_from`, ver arriba).
8. `grupo_token`: `extract-ir` o `worker-rescate` tienen `user` distinto de `USUARIOS[<nombre>]` o `group_add`
   (normalizado) distinto de `['10010']`; o cualquier otro servicio lleva `10010` en `group_add`, o tiene un `user`
   (normalizado a texto) cuyo uid (antes de `:`) es `10001` o cuyo gid (después de `:`) es `10010`.
9. `variables_incompletas`: a `worker-rescate` le falta alguna de `VARIABLES`.
10. `url_host`: `RESCATE_EXTRACT_IR_URL` de `worker-rescate` no es exactamente `URL`.
11. `variables_incompletas`: `RESCATE_EXTRACT_IR_RED_INTERNA` de `worker-rescate` no es `'true'`.
12. `token_archivo_suelto` («origen válido»: en modo fuente, `source === ORIGEN`; en modo renderizado, `source ===
    $secretos.'/extract-ir-cliente'` exacto): lado cliente —
    `RESCATE_EXTRACT_IR_TOKEN_FILE` no es `TOKEN_FILE`; o `worker-rescate` no tiene **exactamente un** montaje
    `type: bind` con origen válido y `target = CARPETA`; o tiene otro montaje que
    toca el token; o un `secrets`, `build.secrets` o `configs` que toca el token. Lado servidor — `HEFESTO_IMPORTER_TOKEN_FILE` de
    `extract-ir` no es `TOKEN_FILE`; o los `volumes` de `extract-ir` no son exactamente un montaje `type: bind` con
    origen válido y `target = CARPETA`.
13. `token_montaje_rw`: alguno de esos dos montajes no tiene `read_only: true`.
14. `extract_ir_sin_endurecer`: `extract-ir` no cumple todo esto: `image` empieza con `${ISLA_SLUG}-extract-ir:` (modo
    renderizado: con `<proyecto>-extract-ir:`);
    `user` calza con `^[1-9]\d*:[1-9]\d*$`; `read_only: true`; `cap_drop: ['ALL']`; `security_opt` contiene
    `no-new-privileges:true`; `restart: unless-stopped`; tiene `cpus`, `mem_limit`, `pids_limit` y `healthcheck.test`;
    no declara `secrets`, `env_file`, `privileged`, `cap_add`, `pid`, `ipc`, `userns_mode`, `devices` ni `extra_hosts`;
    cada `tmpfs` está en `/tmp` o bajo `/run` y lleva `noexec`, `nosuid` y `nodev`; ninguna variable de su
    `environment` empieza con `HEFESTO_IMPORTER_LLM` ni con `ANTHROPIC_`, ni empieza con `HEFESTO_IMPORTER_TOKEN` salvo
    `HEFESTO_IMPORTER_TOKEN_FILE`.
15. `nombre_proyecto` (solo si `$completo === true`; es el **último** motivo): en modo fuente, el `name` de nivel
    superior no es texto o no calza con `/^\$\{ISLA_SLUG(\}|[:?+-])/` (`${ISLA_SLUG}` o la variable con un
    modificador; `${ISLA_SLUG_EVIL}` cae acá); en modo renderizado, no es exactamente `$proyecto`. Sin
    `name` también cae acá.
16. Si nada aplica → `null`.

Motivos nuevos respecto del juego anterior: `token_otro_servicio`, `grupo_token` y `nombre_proyecto` (infra los suma a
su candado; no tienen fixture propio, los cubren las variaciones del test).

**`bloque`**: `[]` si `motivo` da `sin_bloque`. Si no, con las claves que existan:
`['networks' => ['rescate-ir' => <su definición>], 'services' => ['extract-ir' => <su definición completa>,
'worker-rescate' => ['environment' => <solo las RESCATE_EXTRACT_IR_*>, 'group_add' => <normalizado>, 'networks' =>
<solo 'rescate-ir' si está>, 'user' => <texto>, 'volumes' => <solo los montajes que tocan el token>]]]`, normalizado y
con **todas** las claves de mapas ordenadas (`ksort` recursivo; las listas conservan su orden).

**`montajeExento`**: `true` solo si `$servicio === CONSUMIDOR`, `$volumes` es arreglo y, normalizado (cada montaje en
forma larga y con sus claves ordenadas), es **igual** a `[MONTAJE]` con claves ordenadas. Cualquier otra cosa → `false`
(otro servicio, `rw`, sin `read_only`, otra ruta, otro origen, `type: volume`, un segundo montaje, claves de más).

**`sinSecretoExento`**: `$servicio === SERVICIO && self::motivo($compose) === null` (modo fuente y `$completo = false`:
es lo que leen los tests que viajan; el `name` del compose entero lo cobra aparte el caso 10 de la Tarea 3). `montajeExento` también es solo de modo fuente.

**Fixtures — `tests/Generador/fixtures/compose-extract-ir/`** (contenido exacto; el sha256 es el de cada archivo)

Comprobación reproducible (la corre el arquitecto antes de sellar). Extrae del plan el bloque exacto de cada fixture
(desde la línea siguiente a su encabezado numerado hasta el cierre del bloque, sin incluirlo), le pasa `sha256sum` y lo
compara con el hash del encabezado. Corrida el 4-dic sobre esta versión: diez «igual», ninguno cambió respecto del
3-dic.
~~~bash
P=/home/cesar/ai-worktrees/hefesto-rescate-extraccion/.superpowers/minimax/rescate-compose-extract-ir/plan.md
for f in extract-ir-ok extract-ir-tercer-servicio extract-ir-internal-false extract-ir-montaje-rw extract-ir-red-external extract-ir-network-mode extract-ir-alias-tercero extract-ir-url-otro-host extract-ir-token-archivo-suelto extract-ir-red-interna-sin-bloque; do h=$(awk -v f="$f.yml" 'index($0, "`" f "` — sha256") && /^[0-9]+\. / {getline; dentro=1; next} dentro && /^```$/ {exit} dentro {print}' "$P" | sha256sum | cut -c1-64); if grep -qF "\`$f.yml\` — sha256 \`$h\`" "$P"; then echo "igual $f $h"; else echo "DISTINTO $f $h"; fi; done
~~~
(Si el plan se copia al worktree del carril, `P` pasa a ser la ruta de esa copia.)

1. `extract-ir-ok.yml` — sha256 `b51a24cf5dbe2b1e5ad210e269c7c2517ce74fc567b7ee1ba2b37ec57f9c7c1e`
```yaml
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: acepta
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
networks:
  rescate-ir:
    driver: bridge
    internal: true
```

2. `extract-ir-tercer-servicio.yml` — sha256 `77d479f5ba601f2efc05ba37778f397f1466338e394a539345c1da53af2bf590`
```yaml
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: tercer_servicio
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
  curioso:
    image: ${ISLA_SLUG}-curioso:${APP_REVISION:-local}
    networks:
      - rescate-ir
networks:
  rescate-ir:
    driver: bridge
    internal: true
```

3. `extract-ir-internal-false.yml` — sha256 `56abb6218619740ef9c47225c1157c57c1c501b66707641d45f8155e92e1b05b`
```yaml
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: red_no_interna
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
networks:
  rescate-ir:
    driver: bridge
    internal: false
```

4. `extract-ir-montaje-rw.yml` — sha256 `faf0ec4ca4b48e74bda272eced856a057f754d5620928b96b986817acb46e121`
```yaml
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: token_montaje_rw
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: false
networks:
  rescate-ir:
    driver: bridge
    internal: true
```

5. `extract-ir-red-external.yml` — sha256 `35fef23049b51e7bbc1714fb6dde3d6334fdf36e0356519801a3a06261e1870a`
```yaml
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: red_externa
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
networks:
  rescate-ir:
    external: true
    name: compartida-rescate-ir
```

6. `extract-ir-network-mode.yml` — sha256 `a6d1efa5eaf27afe62fb1b9bc2e19da8b2c77a912b0fa0285201f3a5430fe28a`
```yaml
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: network_mode
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    network_mode: "service:worker-rescate"
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
networks:
  rescate-ir:
    driver: bridge
    internal: true
```

7. `extract-ir-alias-tercero.yml` — sha256 `b67475146b1eb68be451707b84e8824ca1c1c90855cca39bd01a406ad3e9e164`
```yaml
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: alias_tercero
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
      - net-otra
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
  senuelo:
    image: ${ISLA_SLUG}-senuelo:${APP_REVISION:-local}
    networks:
      net-otra:
        aliases:
          - extract-ir
networks:
  rescate-ir:
    driver: bridge
    internal: true
  net-otra:
    driver: bridge
    internal: true
```

8. `extract-ir-url-otro-host.yml` — sha256 `a52f1bed3c813d8d9aed957109c3799ef818d4c19fa3355b8686278606abd540`
```yaml
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: url_host
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://otro-host:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
networks:
  rescate-ir:
    driver: bridge
    internal: true
```

9. `extract-ir-token-archivo-suelto.yml` — sha256 `0d8296187f6a01eb6e2cf59e1281ec300a7315cb557dfdfe9624e389eea4aed4`
```yaml
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: token_archivo_suelto
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente/token
        target: /run/secrets/extract-ir/token
        read_only: true
networks:
  rescate-ir:
    driver: bridge
    internal: true
```

10. `extract-ir-red-interna-sin-bloque.yml` — sha256 `8e3700327f6f1fac772ac1ea3b58323b40337bed015a0ef15ebe8d16dd32bc26`
```yaml
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: red_interna_sin_bloque
services:
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
```

**Test (escribirlo primero) — `tests/Generador/ComposeExtractIrValidadorTest.php`**
```php
<?php

declare(strict_types=1);

use Herramientas\ComposeExtractIr\ValidadorComposeExtractIr as Validador;
use Symfony\Component\Yaml\Yaml;

require_once dirname(__DIR__, 2).'/tools/compose-extract-ir/ValidadorComposeExtractIr.php';

const FIXTURES_EXTRACT_IR = 'tests/Generador/fixtures/compose-extract-ir';

const SHA256_FIXTURES_EXTRACT_IR = [
    'extract-ir-ok.yml' => ['extract-ir-ok.yml', 'b51a24cf5dbe2b1e5ad210e269c7c2517ce74fc567b7ee1ba2b37ec57f9c7c1e'],
    'extract-ir-tercer-servicio.yml' => ['extract-ir-tercer-servicio.yml', '77d479f5ba601f2efc05ba37778f397f1466338e394a539345c1da53af2bf590'],
    'extract-ir-internal-false.yml' => ['extract-ir-internal-false.yml', '56abb6218619740ef9c47225c1157c57c1c501b66707641d45f8155e92e1b05b'],
    'extract-ir-montaje-rw.yml' => ['extract-ir-montaje-rw.yml', 'faf0ec4ca4b48e74bda272eced856a057f754d5620928b96b986817acb46e121'],
    'extract-ir-red-external.yml' => ['extract-ir-red-external.yml', '35fef23049b51e7bbc1714fb6dde3d6334fdf36e0356519801a3a06261e1870a'],
    'extract-ir-network-mode.yml' => ['extract-ir-network-mode.yml', 'a6d1efa5eaf27afe62fb1b9bc2e19da8b2c77a912b0fa0285201f3a5430fe28a'],
    'extract-ir-alias-tercero.yml' => ['extract-ir-alias-tercero.yml', 'b67475146b1eb68be451707b84e8824ca1c1c90855cca39bd01a406ad3e9e164'],
    'extract-ir-url-otro-host.yml' => ['extract-ir-url-otro-host.yml', 'a52f1bed3c813d8d9aed957109c3799ef818d4c19fa3355b8686278606abd540'],
    'extract-ir-token-archivo-suelto.yml' => ['extract-ir-token-archivo-suelto.yml', '0d8296187f6a01eb6e2cf59e1281ec300a7315cb557dfdfe9624e389eea4aed4'], // gitleaks:allow (sha256 del fixture, no es secreto)
    'extract-ir-red-interna-sin-bloque.yml' => ['extract-ir-red-interna-sin-bloque.yml', '8e3700327f6f1fac772ac1ea3b58323b40337bed015a0ef15ebe8d16dd32bc26'],
];

/** Raíz de secretos sintética de la isla de prueba (como el ejemplo de README-despliegue.md:213-214). */
const SECRETOS_PRUEBA = '/srv/islas/isla-prueba/config/secretos';

function fixtureExtractIr(string $archivo): array
{
    return Yaml::parseFile(base_path(FIXTURES_EXTRACT_IR.'/'.$archivo));
}

/** Simula la salida de `docker compose config` del proyecto (ver «Dos modos»). */
function renderizadoExtractIr(array $c, string $proyecto): array
{
    foreach ($c['networks'] ?? [] as $red => $definicion) {
        if (! ($definicion['external'] ?? false)) {
            $c['networks'][$red] = [...($definicion ?? []), 'name' => $proyecto.'_'.$red];
        }
    }
    foreach ($c['services'] ?? [] as $nombre => $servicio) {
        if (isset($servicio['image'])) {
            $c['services'][$nombre]['image'] = str_replace('${ISLA_SLUG}', $proyecto, (string) $servicio['image']);
        }
        foreach ($servicio['volumes'] ?? [] as $i => $montaje) {
            if (is_array($montaje)) {
                $c['services'][$nombre]['volumes'][$i]['source'] = str_replace('${ISLA_SECRETOS}', '/srv/islas/'.$proyecto.'/config/secretos', (string) $montaje['source']);
            }
        }
        if (isset($servicio['networks']) && array_is_list($servicio['networks'])) {
            $c['services'][$nombre]['networks'] = array_fill_keys($servicio['networks'], null);
        }
    }
    if (array_key_exists('name', $c)) {
        $c['name'] = $proyecto;
    }

    return $c;
}

it('los fixtures compartidos con infra no cambian ni un byte', function (string $archivo, string $sha256): void {
    expect(hash_file('sha256', base_path(FIXTURES_EXTRACT_IR.'/'.$archivo)))->toBe($sha256);
})->with(SHA256_FIXTURES_EXTRACT_IR);

it('acepta el ok y rechaza cada caso con su motivo estable', function (string $archivo, ?string $motivo): void {
    expect(Validador::motivo(fixtureExtractIr($archivo)))->toBe($motivo);
})->with([
    'ok' => ['extract-ir-ok.yml', null],
    'tercer servicio' => ['extract-ir-tercer-servicio.yml', 'tercer_servicio'],
    'internal false' => ['extract-ir-internal-false.yml', 'red_no_interna'],
    'montaje rw' => ['extract-ir-montaje-rw.yml', 'token_montaje_rw'],
    'red externa' => ['extract-ir-red-external.yml', 'red_externa'],
    'network_mode' => ['extract-ir-network-mode.yml', 'network_mode'],
    'alias de un tercero' => ['extract-ir-alias-tercero.yml', 'alias_tercero'],
    'url a otro host' => ['extract-ir-url-otro-host.yml', 'url_host'],
    'token por archivo suelto' => ['extract-ir-token-archivo-suelto.yml', 'token_archivo_suelto'],
    'red_interna sin bloque' => ['extract-ir-red-interna-sin-bloque.yml', 'red_interna_sin_bloque'],
]);

it('cada variación del ok cae en su motivo', function (string $caso, ?string $motivo): void {
    $c = fixtureExtractIr('extract-ir-ok.yml');
    $w = &$c['services']['worker-rescate'];
    $e = &$c['services']['extract-ir'];
    match ($caso) {
        'internal ausente' => $c['networks']['rescate-ir'] = ['driver' => 'bridge'],
        'network_mode en worker-rescate' => $w['network_mode'] = 'host',
        'extract-ir publica un puerto' => $e['ports'] = ['8000:8000'],
        'extract-ir en otra red' => $e['networks'][] = 'net-egress',
        'hostname de un tercero' => $c['services']['otro'] = ['image' => 'x', 'hostname' => 'extract-ir', 'networks' => ['net-x']],
        'extra_hosts en worker-rescate' => $w['extra_hosts'] = ['extract-ir:10.0.0.9'],
        'worker en rescate-ir' => $c['services']['worker'] = ['image' => 'x', 'networks' => ['net-workers', 'rescate-ir']],
        'worker con una variable del rescate' => $c['services']['worker'] = ['image' => 'x', 'networks' => ['net-workers'], 'environment' => ['RESCATE_EXTRACT_IR_URL' => Validador::URL]],
        'worker monta la carpeta' => $c['services']['worker'] = ['image' => 'x', 'networks' => ['net-workers'], 'volumes' => ['${ISLA_SECRETOS}/extract-ir-cliente:/run/secrets/extract-ir:ro']],
        'api con un secreto de extract-ir' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'secrets' => [['source' => 'extract_ir', 'target' => 'extract-ir/token']]],
        'extract-ir con una variable del cliente' => $e['environment']['RESCATE_EXTRACT_IR_URL'] = Validador::URL,
        'worker con el grupo del token' => $c['services']['worker'] = ['image' => 'x', 'networks' => ['net-workers'], 'group_add' => ['10010']],
        'extract-ir sin el grupo' => $e['group_add'] = [],
        'extract-ir con un grupo de más' => $e['group_add'] = ['10010', '0'],
        'extract-ir como root' => $e['user'] = '0:0',
        'worker-rescate con otro usuario' => $w['user'] = '1000:1000',
        'grupo como número' => $w['group_add'] = [10010],
        'sin red_interna' => $w['environment'] = array_diff_key($w['environment'], ['RESCATE_EXTRACT_IR_RED_INTERNA' => true]),
        'red_interna false' => $w['environment']['RESCATE_EXTRACT_IR_RED_INTERNA'] = 'false',
        'variable vieja TOKEN_ARCHIVO' => $w['environment'] = ['RESCATE_EXTRACT_IR_URL' => Validador::URL, 'RESCATE_EXTRACT_IR_TOKEN_ARCHIVO' => Validador::TOKEN_FILE, 'RESCATE_EXTRACT_IR_RED_INTERNA' => 'true'],
        'url con https' => $w['environment']['RESCATE_EXTRACT_IR_URL'] = 'https://extract-ir:8000/importer/v1/extract-ir',
        'url con otra ruta' => $w['environment']['RESCATE_EXTRACT_IR_URL'] = 'http://extract-ir:8000/otra',
        'token en otra ruta' => $w['environment']['RESCATE_EXTRACT_IR_TOKEN_FILE'] = '/run/secrets/token',
        'token como secreto' => $w['secrets'] = [['source' => 'extract_ir_token', 'target' => 'extract-ir-token']],
        'montaje corto ro' => $w['volumes'] = ['${ISLA_SECRETOS}/extract-ir-cliente:/run/secrets/extract-ir:ro'],
        'montaje corto rw' => $w['volumes'] = ['${ISLA_SECRETOS}/extract-ir-cliente:/run/secrets/extract-ir:rw'],
        'entorno en forma de lista' => $w['environment'] = array_map(fn (string $k): string => $k.'='.$w['environment'][$k], array_keys($w['environment'])),
        'servidor sin su variable' => $e['environment'] = ['PYTHONDONTWRITEBYTECODE' => '1'],
        'servidor con un segundo volumen' => $e['volumes'][] = '/srv/x:/datos:ro',
        'servidor con montaje rw' => $e['volumes'][0]['read_only'] = false,
        'servidor con el token plano' => $e['environment']['HEFESTO_IMPORTER_TOKEN'] = 'x',
        'extract-ir sin read_only' => $e['read_only'] = false,
        'extract-ir con LLM' => $e['environment']['HEFESTO_IMPORTER_LLM'] = '1',
        'extract-ir con clave de Anthropic' => $e['environment']['ANTHROPIC_API_KEY_FILE'] = '/run/secrets/x',
        'extract-ir con un secreto' => $e['secrets'] = ['app_app_key'],
        'extract-ir con imagen ajena' => $e['image'] = 'python:3.12',
        'sin worker-rescate' => $c['services'] = array_diff_key($c['services'], ['worker-rescate' => true]),
        'links de un tercero' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'links' => ['extract-ir']],
        'links de un tercero con alias' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'links' => ['extract-ir:ir']],
        'links que suplanta el nombre' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'links' => ['otro:extract-ir']],
        'links en mapa' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'links' => ['extract-ir' => 'ir']],
        'links en mapa sin alias' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'links' => ['extract-ir' => null]],
        'external_links de un tercero' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'external_links' => ['extract-ir']],
        'external_links con alias' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'external_links' => ['extract-ir:ir']],
        'external_links en mapa' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'external_links' => ['extract-ir' => 'ir']],
        'links de un tercero a otro servicio' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'links' => ['redis:cache']],
        'links desde worker-rescate' => $w['links'] = ['extract-ir'],
        'tercero monta el padre de los secretos' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'volumes' => ['${ISLA_SECRETOS}:/s:ro']],
        'tercero monta el padre con barra' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'volumes' => ['${ISLA_SECRETOS}/:/s:ro']],
        'tercero monta la raíz del host' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'volumes' => ['/:/host:ro']],
        'tercero monta una carpeta hermana' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'volumes' => ['${ISLA_SECRETOS}/otra:/s:ro']],
        'tercero con un secreto de nombre neutro' => [$c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'secrets' => ['foo']], $c['secrets'] = ['foo' => ['file' => '${ISLA_SECRETOS}/extract-ir-cliente/token']]],
        'tercero con secreto neutro en forma larga' => [$c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'secrets' => [['source' => 'foo', 'target' => 't']]], $c['secrets'] = ['foo' => ['file' => '${ISLA_SECRETOS}/extract-ir-cliente/token']]],
        'tercero con un secreto inocuo' => [$c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'secrets' => ['app_app_key']], $c['secrets'] = ['app_app_key' => ['file' => '${ISLA_SECRETOS}/app_key']]],
        'tercero con un volumen con nombre sobre el token' => [$c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'volumes' => [['type' => 'volume', 'source' => 'v', 'target' => '/s']]], $c['volumes'] = ['v' => ['driver' => 'local', 'driver_opts' => ['type' => 'none', 'o' => 'bind', 'device' => '${ISLA_SECRETOS}/extract-ir-cliente']]]],
        'tercero con un volumen con nombre sobre el padre' => [$c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'volumes' => ['v:/s']], $c['volumes'] = ['v' => ['driver_opts' => ['device' => '${ISLA_SECRETOS}']]]],
        'tercero con un config del token' => [$c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'configs' => ['cfg']], $c['configs'] = ['cfg' => ['file' => '${ISLA_SECRETOS}/extract-ir-cliente/token']]],
        'worker-rescate con un secreto de nombre neutro' => [$w['secrets'] = ['foo'], $c['secrets'] = ['foo' => ['file' => '${ISLA_SECRETOS}/extract-ir-cliente/token']]],
        'tercero como dueño del token' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'user' => '10001:10001'],
        'tercero con solo el uid dueño' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'user' => '10001'],
        'tercero con gid primario 10010' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'user' => '1000:10010'],
        'tercero con otro usuario' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'user' => '1000:1000'],
        // Contrato con infra (dev-78), casos 1 a 3.
        'tercero con user numérico 10001' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'user' => 10001],
        'tercero monta el padre con //' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'volumes' => ['${ISLA_SECRETOS}//:/s:ro']],
        'tercero monta el padre con /./' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'volumes' => ['${ISLA_SECRETOS}/./:/s:ro']],
        'tercero sube con .. hasta el padre' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'volumes' => ['${ISLA_SECRETOS}/otra/..:/s:ro']],
        'tercero escapa de la variable con ..' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'volumes' => ['${ISLA_SECRETOS}/../datos:/s:ro']],
        'tercero monta el padre con modificador' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'volumes' => ['${ISLA_SECRETOS:?falta}:/s:ro']],
        'tercero con ./ en carpeta hermana' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'volumes' => ['${ISLA_SECRETOS}/./otra:/s:ro']],
        'tercero con un volumen con nombre sobre el padre con /./' => [$c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'volumes' => ['v:/s']], $c['volumes'] = ['v' => ['driver_opts' => ['device' => '${ISLA_SECRETOS}/./']]]],
        'tercero con volumes_from de extract-ir' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'volumes_from' => ['extract-ir']],
        'tercero con volumes_from service: y ro' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'volumes_from' => ['service:worker-rescate:ro']],
        'tercero con volumes_from container:' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'volumes_from' => ['container:cualquiera']],
        'tercero con volumes_from de worker-rescate rw' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'volumes_from' => ['worker-rescate:rw']],
        'tercero con volumes_from de otro tercero' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'volumes_from' => ['redis']],
        'worker-rescate con volumes_from de extract-ir' => $w['volumes_from'] = ['extract-ir'],
        'extract-ir con volumes_from de worker-rescate' => $e['volumes_from'] = ['worker-rescate:ro'],
        'tercero con pid host' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'pid' => 'host'],
        'tercero con ipc service:extract-ir' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'ipc' => 'service:extract-ir'],
        'tercero con pid container:' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'pid' => 'container:cualquiera'],
        'tercero con ipc shareable' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'ipc' => 'shareable'],
        'worker-rescate con pid host' => $w['pid'] = 'host',
        'extract-ir con ipc service:worker-rescate' => $e['ipc'] = 'service:worker-rescate',
        'extract-ir con ipc private' => $e['ipc'] = 'private',
        'tercero con network_mode host' => $c['services']['api'] = ['image' => 'x', 'network_mode' => 'host'],
        'tercero con network_mode service:extract-ir' => $c['services']['api'] = ['image' => 'x', 'network_mode' => 'service:extract-ir'],
        'tercero con network_mode container:x' => $c['services']['api'] = ['image' => 'x', 'network_mode' => 'container:x'],
        'tercero con network_mode bridge' => $c['services']['api'] = ['image' => 'x', 'network_mode' => 'bridge'],
        'tercero con network_mode none' => $c['services']['api'] = ['image' => 'x', 'network_mode' => 'none'],
        // Crítica de Codex (4-dic), objeción 3: build.secrets.
        'tercero con build.secrets del token' => [$c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'build' => ['context' => '.', 'secrets' => ['foo']]], $c['secrets'] = ['foo' => ['file' => '${ISLA_SECRETOS}/extract-ir-cliente/token']]],
        'tercero con build.secrets del padre en forma larga' => [$c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'build' => ['context' => '.', 'secrets' => [['source' => 'foo', 'target' => 't']]]], $c['secrets'] = ['foo' => ['file' => '${ISLA_SECRETOS}']]],
        'tercero con build.secrets inocuo' => [$c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core'], 'build' => ['context' => '.', 'secrets' => ['foo']]], $c['secrets'] = ['foo' => ['file' => '${ISLA_SECRETOS}/app/app_key']]],
        'worker-rescate con build.secrets del token' => [$w['build'] = ['context' => '.', 'secrets' => ['foo']], $c['secrets'] = ['foo' => ['file' => '${ISLA_SECRETOS}/extract-ir-cliente/token']]],
    };
    unset($w, $e);

    expect(Validador::motivo($c))->toBe($motivo);
})->with([
    ['internal ausente', 'red_no_interna'],
    ['network_mode en worker-rescate', 'network_mode'],
    ['extract-ir publica un puerto', 'red_externa'],
    ['extract-ir en otra red', 'red_externa'],
    ['hostname de un tercero', 'alias_tercero'],
    ['extra_hosts en worker-rescate', 'alias_tercero'],
    ['worker en rescate-ir', 'tercer_servicio'],
    ['worker con una variable del rescate', 'token_otro_servicio'],
    ['worker monta la carpeta', 'token_otro_servicio'],
    ['api con un secreto de extract-ir', 'token_otro_servicio'],
    ['extract-ir con una variable del cliente', 'token_otro_servicio'],
    ['worker con el grupo del token', 'grupo_token'],
    ['extract-ir sin el grupo', 'grupo_token'],
    ['extract-ir con un grupo de más', 'grupo_token'],
    ['extract-ir como root', 'grupo_token'],
    ['worker-rescate con otro usuario', 'grupo_token'],
    ['grupo como número', null],
    ['sin red_interna', 'variables_incompletas'],
    ['red_interna false', 'variables_incompletas'],
    ['variable vieja TOKEN_ARCHIVO', 'variables_incompletas'],
    ['url con https', 'url_host'],
    ['url con otra ruta', 'url_host'],
    ['token en otra ruta', 'token_archivo_suelto'],
    ['token como secreto', 'token_archivo_suelto'],
    ['montaje corto ro', null],
    ['montaje corto rw', 'token_montaje_rw'],
    ['entorno en forma de lista', null],
    ['servidor sin su variable', 'token_archivo_suelto'],
    ['servidor con un segundo volumen', 'token_archivo_suelto'],
    ['servidor con montaje rw', 'token_montaje_rw'],
    ['servidor con el token plano', 'extract_ir_sin_endurecer'],
    ['extract-ir sin read_only', 'extract_ir_sin_endurecer'],
    ['extract-ir con LLM', 'extract_ir_sin_endurecer'],
    ['extract-ir con clave de Anthropic', 'extract_ir_sin_endurecer'],
    ['extract-ir con un secreto', 'extract_ir_sin_endurecer'],
    ['extract-ir con imagen ajena', 'extract_ir_sin_endurecer'],
    ['sin worker-rescate', 'bloque_incompleto'],
    ['links de un tercero', 'alias_tercero'],
    ['links de un tercero con alias', 'alias_tercero'],
    ['links que suplanta el nombre', 'alias_tercero'],
    ['links en mapa', 'alias_tercero'],
    ['links en mapa sin alias', 'alias_tercero'],
    ['external_links de un tercero', 'alias_tercero'],
    ['external_links con alias', 'alias_tercero'],
    ['external_links en mapa', 'alias_tercero'],
    ['links de un tercero a otro servicio', null],
    ['links desde worker-rescate', null],
    ['tercero monta el padre de los secretos', 'token_otro_servicio'],
    ['tercero monta el padre con barra', 'token_otro_servicio'],
    ['tercero monta la raíz del host', 'token_otro_servicio'],
    ['tercero monta una carpeta hermana', null],
    ['tercero con un secreto de nombre neutro', 'token_otro_servicio'],
    ['tercero con secreto neutro en forma larga', 'token_otro_servicio'],
    ['tercero con un secreto inocuo', null],
    ['tercero con un volumen con nombre sobre el token', 'token_otro_servicio'],
    ['tercero con un volumen con nombre sobre el padre', 'token_otro_servicio'],
    ['tercero con un config del token', 'token_otro_servicio'],
    ['worker-rescate con un secreto de nombre neutro', 'token_archivo_suelto'],
    ['tercero como dueño del token', 'grupo_token'],
    ['tercero con solo el uid dueño', 'grupo_token'],
    ['tercero con gid primario 10010', 'grupo_token'],
    ['tercero con otro usuario', null],
    ['tercero con user numérico 10001', 'grupo_token'],
    ['tercero monta el padre con //', 'token_otro_servicio'],
    ['tercero monta el padre con /./', 'token_otro_servicio'],
    ['tercero sube con .. hasta el padre', 'token_otro_servicio'],
    ['tercero escapa de la variable con ..', 'token_otro_servicio'],
    ['tercero monta el padre con modificador', 'token_otro_servicio'],
    ['tercero con ./ en carpeta hermana', null],
    ['tercero con un volumen con nombre sobre el padre con /./', 'token_otro_servicio'],
    ['tercero con volumes_from de extract-ir', 'token_otro_servicio'],
    ['tercero con volumes_from service: y ro', 'token_otro_servicio'],
    ['tercero con volumes_from container:', 'token_otro_servicio'],
    ['tercero con volumes_from de worker-rescate rw', 'token_otro_servicio'],
    ['tercero con volumes_from de otro tercero', null],
    ['worker-rescate con volumes_from de extract-ir', 'token_otro_servicio'],
    ['extract-ir con volumes_from de worker-rescate', 'token_otro_servicio'],
    ['tercero con pid host', 'token_otro_servicio'],
    ['tercero con ipc service:extract-ir', 'token_otro_servicio'],
    ['tercero con pid container:', 'token_otro_servicio'],
    ['tercero con ipc shareable', null],
    ['worker-rescate con pid host', 'token_otro_servicio'],
    ['extract-ir con ipc service:worker-rescate', 'token_otro_servicio'],
    ['extract-ir con ipc private', 'extract_ir_sin_endurecer'],
    ['tercero con network_mode host', 'network_mode'],
    ['tercero con network_mode service:extract-ir', 'network_mode'],
    ['tercero con network_mode container:x', 'network_mode'],
    ['tercero con network_mode bridge', 'network_mode'],
    ['tercero con network_mode none', null],
    ['tercero con build.secrets del token', 'token_otro_servicio'],
    ['tercero con build.secrets del padre en forma larga', 'token_otro_servicio'],
    ['tercero con build.secrets inocuo', null],
    ['worker-rescate con build.secrets del token', 'token_archivo_suelto'],
]);

it('en modo renderizado cada fixture cae en el mismo motivo que en modo fuente', function (string $archivo): void {
    $fuente = fixtureExtractIr($archivo);

    expect(Validador::motivo(renderizadoExtractIr($fuente, 'isla-prueba'), 'isla-prueba', false, SECRETOS_PRUEBA))->toBe(Validador::motivo($fuente));
})->with(array_keys(SHA256_FIXTURES_EXTRACT_IR));

it('modo renderizado: name exacto del proyecto, sin external, origen absoluto e imagen del proyecto', function (string $caso, ?string $motivo): void {
    $c = renderizadoExtractIr(fixtureExtractIr('extract-ir-ok.yml'), 'isla-prueba');
    $proyecto = 'isla-prueba';
    match ($caso) {
        'ok' => null,
        'ok leído en modo fuente' => $proyecto = null,
        'fuente leído en modo renderizado' => $c = fixtureExtractIr('extract-ir-ok.yml'),
        'name de otro proyecto' => $c['networks']['rescate-ir']['name'] = 'otra-isla_rescate-ir',
        'name sin prefijo' => $c['networks']['rescate-ir']['name'] = 'rescate-ir',
        'sin name' => $c['networks']['rescate-ir'] = ['driver' => 'bridge', 'internal' => true],
        'external false' => $c['networks']['rescate-ir']['external'] = false,
        'internal false' => $c['networks']['rescate-ir']['internal'] = false,
        'origen relativo' => $c['services']['worker-rescate']['volumes'][0]['source'] = 'secretos/extract-ir-cliente',
        'origen en otra carpeta' => $c['services']['extract-ir']['volumes'][0]['source'] = '/srv/islas/isla-prueba/config/secretos/otra',
        'origen con ..' => $c['services']['extract-ir']['volumes'][0]['source'] = '/srv/../etc/extract-ir-cliente',
        'imagen de otro proyecto' => $c['services']['extract-ir']['image'] = 'otra-isla-extract-ir:local',
        'tercero monta el padre real' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core' => null], 'volumes' => [['type' => 'bind', 'source' => '/srv/islas/isla-prueba/config/secretos', 'target' => '/s', 'read_only' => true]]],
        'tercero monta /srv' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core' => null], 'volumes' => [['type' => 'bind', 'source' => '/srv', 'target' => '/s']]],
        'tercero monta los datos de la isla' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core' => null], 'volumes' => [['type' => 'bind', 'source' => '/srv/islas/isla-prueba/datos', 'target' => '/s']]],
        // Contrato con infra (dev-78), casos 2 y 4.
        'external true' => $c['networks']['rescate-ir']['external'] = true,
        'tercero monta el padre real con //' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core' => null], 'volumes' => [['type' => 'bind', 'source' => '/srv/islas/isla-prueba/config//secretos', 'target' => '/s', 'read_only' => true]]],
        'tercero sube con .. hasta el padre real' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core' => null], 'volumes' => [['type' => 'bind', 'source' => '/srv/islas/isla-prueba/config/secretos/otra/..', 'target' => '/s', 'read_only' => true]]],
        'tercero con /./ en los datos de la isla' => $c['services']['api'] = ['image' => 'x', 'networks' => ['net-api-core' => null], 'volumes' => [['type' => 'bind', 'source' => '/srv/islas/isla-prueba/./datos', 'target' => '/s']]],
        // Crítica de Codex (4-dic), objeción 1: el origen tiene que ser exactamente el de la isla.
        'origen en /tmp' => [$c['services']['worker-rescate']['volumes'][0]['source'] = '/tmp/extract-ir-cliente', $c['services']['extract-ir']['volumes'][0]['source'] = '/tmp/extract-ir-cliente'],
        'origen de otra isla' => [$c['services']['worker-rescate']['volumes'][0]['source'] = '/srv/islas/otra-isla/config/secretos/extract-ir-cliente', $c['services']['extract-ir']['volumes'][0]['source'] = '/srv/islas/otra-isla/config/secretos/extract-ir-cliente'],
        'origen sin config' => $c['services']['extract-ir']['volumes'][0]['source'] = '/srv/islas/isla-prueba/secretos/extract-ir-cliente',
    };

    expect(Validador::motivo($c, $proyecto, false, SECRETOS_PRUEBA))->toBe($motivo);
})->with([
    ['ok', null],
    ['ok leído en modo fuente', 'red_externa'],
    ['fuente leído en modo renderizado', 'red_externa'],
    ['name de otro proyecto', 'red_externa'],
    ['name sin prefijo', 'red_externa'],
    ['sin name', 'red_externa'],
    ['external false', null],
    ['internal false', 'red_no_interna'],
    ['origen relativo', 'token_archivo_suelto'],
    ['origen en otra carpeta', 'token_archivo_suelto'],
    ['origen con ..', 'token_archivo_suelto'],
    ['imagen de otro proyecto', 'extract_ir_sin_endurecer'],
    ['tercero monta el padre real', 'token_otro_servicio'],
    ['tercero monta /srv', 'token_otro_servicio'],
    ['tercero monta los datos de la isla', null],
    ['external true', 'red_externa'],
    ['tercero monta el padre real con //', 'token_otro_servicio'],
    ['tercero sube con .. hasta el padre real', 'token_otro_servicio'],
    ['tercero con /./ en los datos de la isla', null],
    ['origen en /tmp', 'token_archivo_suelto'],
    ['origen de otra isla', 'token_archivo_suelto'],
    ['origen sin config', 'token_archivo_suelto'],
]);

it('nombre_proyecto: solo en el compose completo y al final de la lista', function (string $caso, ?string $motivo): void {
    // Contrato con infra (dev-78), caso 5. El ok es un fragmento: se le pone o quita `name` para simular el compose entero.
    $c = fixtureExtractIr('extract-ir-ok.yml');
    $proyecto = null;
    $completo = true;
    match ($caso) {
        'fragmento sin name' => $completo = false,
        'completo sin name' => null,
        'completo con el name del fuente' => $c['name'] = '${ISLA_SLUG:?ISLA_SLUG sin definir (¿falta --env-file "$ISLA_ENV_FILE"?)}',
        'completo con ${ISLA_SLUG}' => $c['name'] = '${ISLA_SLUG}',
        'completo con un name fijo' => $c['name'] = 'otra-isla',
        'completo con la variable en medio' => $c['name'] = 'x-${ISLA_SLUG}',
        'completo con name numérico' => $c['name'] = 123,
        'completo con una variable de nombre más largo' => $c['name'] = '${ISLA_SLUG_EVIL}',
        'completo con modificador :-' => $c['name'] = '${ISLA_SLUG:-x}',
        'renderizado con name igual al proyecto' => [$c['name'] = '${ISLA_SLUG}', $c = renderizadoExtractIr($c, 'isla-prueba'), $proyecto = 'isla-prueba'],
        'renderizado con otro name' => [$c = renderizadoExtractIr($c, 'isla-prueba'), $c['name'] = 'otra-isla', $proyecto = 'isla-prueba'],
        'renderizado sin name' => [$c = renderizadoExtractIr($c, 'isla-prueba'), $proyecto = 'isla-prueba'],
        'renderizado con el name sin interpolar' => [$c = renderizadoExtractIr($c, 'isla-prueba'), $c['name'] = '${ISLA_SLUG}', $proyecto = 'isla-prueba'],
        'otro motivo gana' => $c['services']['worker']['networks'] = ['rescate-ir'],
        'sin bloque gana' => $c = ['services' => ['worker' => ['image' => 'x', 'networks' => ['net-workers']]], 'networks' => ['net-workers' => ['internal' => true]]],
    };

    expect(Validador::motivo($c, $proyecto, $completo, SECRETOS_PRUEBA))->toBe($motivo);
})->with([
    ['fragmento sin name', null],
    ['completo sin name', 'nombre_proyecto'],
    ['completo con el name del fuente', null],
    ['completo con ${ISLA_SLUG}', null],
    ['completo con un name fijo', 'nombre_proyecto'],
    ['completo con la variable en medio', 'nombre_proyecto'],
    ['completo con name numérico', 'nombre_proyecto'],
    ['completo con una variable de nombre más largo', 'nombre_proyecto'],
    ['completo con modificador :-', null],
    ['renderizado con name igual al proyecto', null],
    ['renderizado con otro name', 'nombre_proyecto'],
    ['renderizado sin name', 'nombre_proyecto'],
    ['renderizado con el name sin interpolar', 'nombre_proyecto'],
    ['otro motivo gana', 'tercer_servicio'],
    ['sin bloque gana', 'sin_bloque'],
]);

it('un nombre de proyecto inválido se rechaza', function (): void {
    Validador::motivo(fixtureExtractIr('extract-ir-ok.yml'), 'Mi Proyecto', false, SECRETOS_PRUEBA);
})->throws(InvalidArgumentException::class);

it('en modo renderizado la raíz de secretos es obligatoria y normalizada', function (?string $secretos): void {
    Validador::motivo(renderizadoExtractIr(fixtureExtractIr('extract-ir-ok.yml'), 'isla-prueba'), 'isla-prueba', false, $secretos);
})->throws(InvalidArgumentException::class)->with([
    'ausente' => [null],
    'relativa' => ['srv/islas/isla-prueba/config/secretos'],
    'con / final' => [SECRETOS_PRUEBA.'/'],
    'con //' => ['/srv/islas//isla-prueba/config/secretos'],
    'con /./' => ['/srv/islas/./isla-prueba/config/secretos'],
    'con /..' => ['/srv/islas/isla-prueba/config/secretos/..'],
]);

it('sin nada del rescate el bloque es vacío; a medias es bloque_incompleto', function (): void {
    $sin = ['services' => ['worker' => ['image' => 'x', 'networks' => ['net-workers']]], 'networks' => ['net-workers' => ['internal' => true]]];
    $soloRed = $sin;
    $soloRed['networks']['rescate-ir'] = ['driver' => 'bridge', 'internal' => true];
    $soloGrupo = $sin;
    $soloGrupo['services']['worker']['group_add'] = ['10010'];

    expect(Validador::motivo($sin))->toBe('sin_bloque')
        ->and(Validador::bloque($sin))->toBe([])
        ->and(Validador::motivo($soloRed))->toBe('bloque_incompleto')
        ->and(Validador::motivo($soloGrupo))->toBe('bloque_incompleto');
});

it('el bloque del ok trae exactamente lo acordado con infra', function (): void {
    $b = Validador::bloque(fixtureExtractIr('extract-ir-ok.yml'));
    $montaje = [['read_only' => true, 'source' => '${ISLA_SECRETOS}/extract-ir-cliente', 'target' => '/run/secrets/extract-ir', 'type' => 'bind']];

    expect(array_keys($b))->toBe(['networks', 'services'])
        ->and($b['networks'])->toBe(['rescate-ir' => ['driver' => 'bridge', 'internal' => true]])
        ->and(array_keys($b['services']))->toBe(['extract-ir', 'worker-rescate'])
        ->and($b['services']['extract-ir']['environment'])->toBe(['HEFESTO_IMPORTER_TOKEN_FILE' => '/run/secrets/extract-ir/token', 'PYTHONDONTWRITEBYTECODE' => '1'])
        ->and($b['services']['extract-ir']['group_add'])->toBe(['10010'])
        ->and($b['services']['extract-ir']['user'])->toBe('10001:10001')
        ->and($b['services']['extract-ir']['volumes'])->toBe($montaje)
        ->and($b['services']['worker-rescate'])->toBe([
            'environment' => [
                'RESCATE_EXTRACT_IR_RED_INTERNA' => 'true',
                'RESCATE_EXTRACT_IR_TOKEN_FILE' => '/run/secrets/extract-ir/token',
                'RESCATE_EXTRACT_IR_URL' => 'http://extract-ir:8000/importer/v1/extract-ir',
            ],
            'group_add' => ['10010'],
            'networks' => ['rescate-ir'],
            'user' => '82:82',
            'volumes' => $montaje,
        ]);
});

it('la excepción de montajes vale solo para worker-rescate y su montaje exacto', function (string $servicio, mixed $volumes, bool $exento): void {
    expect(Validador::montajeExento($servicio, $volumes))->toBe($exento);
})->with([
    'exacto' => ['worker-rescate', [['type' => 'bind', 'source' => '${ISLA_SECRETOS}/extract-ir-cliente', 'target' => '/run/secrets/extract-ir', 'read_only' => true]], true],
    'forma corta ro' => ['worker-rescate', ['${ISLA_SECRETOS}/extract-ir-cliente:/run/secrets/extract-ir:ro'], true],
    'rw' => ['worker-rescate', [['type' => 'bind', 'source' => '${ISLA_SECRETOS}/extract-ir-cliente', 'target' => '/run/secrets/extract-ir', 'read_only' => false]], false],
    'forma corta sin ro' => ['worker-rescate', ['${ISLA_SECRETOS}/extract-ir-cliente:/run/secrets/extract-ir'], false],
    'sin read_only' => ['worker-rescate', [['type' => 'bind', 'source' => '${ISLA_SECRETOS}/extract-ir-cliente', 'target' => '/run/secrets/extract-ir']], false],
    'otra ruta' => ['worker-rescate', [['type' => 'bind', 'source' => '${ISLA_SECRETOS}/extract-ir-cliente', 'target' => '/run/secrets/otra', 'read_only' => true]], false],
    'otro origen' => ['worker-rescate', [['type' => 'bind', 'source' => '/srv/x', 'target' => '/run/secrets/extract-ir', 'read_only' => true]], false],
    'volumen con nombre' => ['worker-rescate', [['type' => 'volume', 'source' => '${ISLA_SECRETOS}/extract-ir-cliente', 'target' => '/run/secrets/extract-ir', 'read_only' => true]], false],
    'clave de más' => ['worker-rescate', [['type' => 'bind', 'source' => '${ISLA_SECRETOS}/extract-ir-cliente', 'target' => '/run/secrets/extract-ir', 'read_only' => true, 'bind' => ['propagation' => 'rshared']]], false],
    'segundo montaje' => ['worker-rescate', ['${ISLA_SECRETOS}/extract-ir-cliente:/run/secrets/extract-ir:ro', '/srv/x:/datos:ro'], false],
    'lista vacía' => ['worker-rescate', [], false],
    'sin volumes' => ['worker-rescate', null, false],
    'tercer servicio: worker' => ['worker', ['${ISLA_SECRETOS}/extract-ir-cliente:/run/secrets/extract-ir:ro'], false],
    'tercer servicio: api' => ['api', ['${ISLA_SECRETOS}/extract-ir-cliente:/run/secrets/extract-ir:ro'], false],
    'extract-ir no la necesita' => ['extract-ir', ['${ISLA_SECRETOS}/extract-ir-cliente:/run/secrets/extract-ir:ro'], false],
]);

it('la excepción de secretos vale solo para extract-ir y solo con el bloque válido', function (): void {
    $ok = fixtureExtractIr('extract-ir-ok.yml');
    $sinGrupo = $ok;
    $sinGrupo['services']['extract-ir']['group_add'] = [];

    expect(Validador::sinSecretoExento('extract-ir', $ok))->toBeTrue()
        ->and(Validador::sinSecretoExento('worker-rescate', $ok))->toBeFalse()
        ->and(Validador::sinSecretoExento('worker', $ok))->toBeFalse()
        ->and(Validador::sinSecretoExento('extract-ir', $sinGrupo))->toBeFalse()
        ->and(Validador::sinSecretoExento('extract-ir', fixtureExtractIr('extract-ir-tercer-servicio.yml')))->toBeFalse()
        ->and(Validador::sinSecretoExento('extract-ir', fixtureExtractIr('extract-ir-montaje-rw.yml')))->toBeFalse()
        ->and(Validador::sinSecretoExento('extract-ir', ['services' => ['extract-ir' => []]]))->toBeFalse();
});
```

**Verificación**
- Rojo: `bash "$S"/verificar.sh rescate-compose-extract-ir 1 --rojo '~/bin/carga-segura rescate-ir-t1-rojo -- env DB_CONNECTION=sqlite php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/ComposeExtractIrValidadorTest.php'`
- Verde: `bash "$S"/verificar.sh rescate-compose-extract-ir 1 '~/bin/carga-segura rescate-ir-t1 -- env DB_CONNECTION=sqlite php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/ComposeExtractIrValidadorTest.php && ~/bin/carga-segura rescate-ir-t1-stan -- vendor/bin/phpstan analyse --memory-limit=2G --no-progress tools/compose-extract-ir'` → 0 fallidos, 0 incompletos, 0 omitidos y `[OK] No errors`.

## Tarea 2 — Marcadores en la plantilla, herramienta `aplicar-rescate-compose` y opcional `rescate`

**Archivos**
- `docker-compose.endurecido.yml`: **solo** dos líneas de comentario nuevas (los marcadores); nada más cambia.
- `tools/aplicar-rescate-compose.php`
- `presets/rescate/preset.json`, `presets/rescate/Preset.php`
- `presets/esquema.json` (regenerado con `php bin/scaffold esquema --escribir`)
- `tests/Generador/Nucleo/PresetsRealesTest.php` (agrega `'rescate' => 'opcional',` entre `'python-fastapi'` y `'rust-wasm'`)
- `tests/Generador/ComposeExtractIrGeneracionTest.php`

**Marcadores** (texto exacto; `<M>` = `(tools/aplicar-rescate-compose.php lo completa solo con el opcional rescate)`):
1. Después de `    pids_limit: 128` de `redis` (`:342`), antes de la línea en blanco que precede a `networks:`:
   `  # RESCATE-IR-SERVICIOS <M>`
2. Después de `    driver: bridge` de `net-egress` (`:377`): `  # RESCATE-IR-RED <M>`

`worker` no se toca: no recibe ni red, ni variables, ni montaje, ni grupo.

**Reglas exactas de `tools/aplicar-rescate-compose.php <destino>`** (PHP suelto, sin dependencias, como
`tools/aplicar-motor-db.php`):
- Sin argumento, o sin `<destino>/docker-compose.endurecido.yml` → STDERR `Destino inválido…` y salida 1.
- Si los dos marcadores ya están aplicados (cada línea `  # RESCATE-IR-<N> aplicado por tools/aplicar-rescate-compose.php (opcional rescate)`
  aparece una vez) → `   rescate: ya aplicado` y salida 0, sin escribir (idempotente).
- Si no, cada marcador tiene que aparecer **exactamente una vez**; si no, STDERR con el nombre del marcador
  (p. ej. `RESCATE-IR-RED`) y salida 1, sin escribir nada. Cada línea de marcador se reemplaza por
  `  # RESCATE-IR-<N> aplicado por tools/aplicar-rescate-compose.php (opcional rescate)` seguida de su bloque:
  - SERVICIOS:
    ```yaml
      extract-ir:
        <<: *endurecido
        image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
        user: "10001:10001"
        group_add: ["10010"]
        environment:
          PYTHONDONTWRITEBYTECODE: "1"
          HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
        tmpfs:
          - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
        networks:
          - rescate-ir
        volumes:
          - type: bind
            source: ${ISLA_SECRETOS}/extract-ir-cliente
            target: /run/secrets/extract-ir
            read_only: true
        healthcheck:
          test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
          interval: 30s
          timeout: 5s
          retries: 3
          start_period: 30s
        cpus: 0.5
        mem_limit: 512m
        pids_limit: 128
      worker-rescate:
        <<: *laravel
        user: "82:82"
        group_add: ["10010"]
        environment:
          <<: *laravel-entorno
          RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
          RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
          RESCATE_EXTRACT_IR_RED_INTERNA: "true"
        command: ["php", "artisan", "queue:work", "redis", "--queue=rescate-pago,rescate-gratis", "--sleep=3", "--tries=3", "--max-time=3600"]
        networks:
          - net-data-vault
          - net-egress
          - rescate-ir
        volumes:
          - type: bind
            source: ${ISLA_SECRETOS}/extract-ir-cliente
            target: /run/secrets/extract-ir
            read_only: true
        healthcheck:
          test: ["CMD-SHELL", "pgrep -f 'queue:work' > /dev/null || exit 1"]
          interval: 30s
          timeout: 5s
          retries: 3
          start_period: 60s
        cpus: 0.5
        mem_limit: 512m
        pids_limit: 256
    ```
  - RED:
    ```yaml
      rescate-ir:
        driver: bridge
        internal: true
    ```
- Escribe una sola vez al final y termina con `   rescate: extract-ir y worker-rescate en rescate-ir (docker-compose.endurecido.yml)` y salida 0.
- [DA] `user: "10001:10001"` y el healthcheck con `python` dependen de la imagen de `extract-ir`, que aún no existe
  (Fuera de alcance); quien la construya fija ese uid o cambia este bloque y el fixture `ok` a la vez, con infra.
- [DA] Montar una carpeta en `/run/secrets/extract-ir` junto a los secretos de compose (archivos sueltos en
  `/run/secrets/`) es un montaje anidado que Docker admite; este plan no levanta contenedores para probarlo (prohibido
  docker): lo comprueba el humo del candado de infra.

**`presets/rescate/preset.json`**: `nombre: rescate`, `titulo: "Motor de rescate: worker-rescate y extract-ir en red interna"`,
`tipo: opcional`, `version: 1.0.0`, `requiere: []`, `incompatibleCon: []`, `idempotente: false` (envuelve una
`EjecutarHerramienta`: `tests/Generador/Nucleo/ContratosDePresetsTest.php:102-115`) y una `descripcion` de
más de 200 caracteres que diga: qué agrega (`extract-ir` y `worker-rescate` en `docker-compose.endurecido.yml`, red
`rescate-ir` `internal: true` exclusiva de esos dos, carpeta del token en solo lectura en `/run/secrets/extract-ir`,
gid 10010, las variables `RESCATE_EXTRACT_IR_*`), para quién (proyectos que usan el motor de rescate) y qué implica
(la imagen de `extract-ir` y el archivo del token los pone infra; el candado de infra-contabo verifica lo mismo que
`tools/compose-extract-ir/ValidadorComposeExtractIr.php`).

**`presets/rescate/Preset.php`**: una sola operación,
`new EjecutarHerramienta(script: 'tools/aplicar-rescate-compose.php', argumentos: ['{destino}'], comprobar: self::comprobar(...), descripcion: 'tools/aplicar-rescate-compose.php: agregar extract-ir, worker-rescate y la red interna rescate-ir al compose endurecido')`.
`comprobar` (texto, sin YAML) devuelve un mensaje si `docker-compose.endurecido.yml` no existe, si alguna de las dos
líneas `aplicado por` no aparece exactamente una vez o si no aparecen las líneas `  extract-ir:` y `  worker-rescate:`;
si no, `null`.

**Test (escribirlo primero) — `tests/Generador/ComposeExtractIrGeneracionTest.php`**
```php
<?php

declare(strict_types=1);

use Generador\Generacion\Paso;
use Generador\Generacion\Planificador;
use Generador\Manifiesto\Entidad;
use Generador\Manifiesto\Manifiesto;
use Generador\Operaciones\EjecutarHerramienta;
use Generador\Operaciones\Proyecto;
use Generador\Registro\Registro;
use Herramientas\ComposeExtractIr\ValidadorComposeExtractIr as Validador;
use Illuminate\Support\Facades\File;
use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

require_once dirname(__DIR__, 2).'/tools/compose-extract-ir/ValidadorComposeExtractIr.php';

const ARCHIVOS_PARA_EL_RESCATE = [
    'docker-compose.yml',
    'docker-compose.prod.yml',
    'docker-compose.endurecido.yml',
    '.github/workflows/ci.yml',
    'docker/mariadb-init/01-bd-de-pruebas.sql',
    'tools/dev/test-aislado.sh',
];

beforeEach(function (): void {
    // Igual que tests/Generador/MotorPostgresTest.php:28-49: copia de los archivos reales y herramientas reales en el
    // orden del preset completo (identidad, puertos, motor); después, si se pide, la del opcional rescate.
    $this->correr = function (string $herramienta, string $dir, string ...$argumentos): Process {
        $proceso = new Process([PHP_BINARY, base_path($herramienta), $dir, ...$argumentos]);
        $proceso->run();

        return $proceso;
    };
    $this->generar = function (string $motor, bool $rescate): string {
        $dir = sys_get_temp_dir().'/scaffold-rescate-ir-'.bin2hex(random_bytes(4));
        foreach (ARCHIVOS_PARA_EL_RESCATE as $archivo) {
            File::ensureDirectoryExists(dirname($dir.'/'.$archivo));
            copy(base_path($archivo), $dir.'/'.$archivo);
        }
        file_put_contents($dir.'/.env', "APP_NAME=\"Prueba\"\nDB_CONNECTION=mariadb\nDB_HOST=db\nDB_PORT=3306\n");
        $pasos = [['tools/parametrizar-identidad.php', 'rescate-de-prueba'], ['tools/parametrizar-puertos.php', '8901', '8902'], ['tools/aplicar-motor-db.php', $motor]];
        if ($rescate) {
            $pasos[] = ['tools/aplicar-rescate-compose.php'];
        }
        foreach ($pasos as $paso) {
            $herramienta = array_shift($paso);
            $proceso = ($this->correr)($herramienta, $dir, ...$paso);
            expect($proceso->isSuccessful())->toBeTrue($herramienta.': '.$proceso->getErrorOutput());
        }

        return $dir;
    };
});

afterEach(function (): void {
    foreach (glob(sys_get_temp_dir().'/scaffold-rescate-ir-*') ?: [] as $dir) {
        File::deleteDirectory($dir);
    }
});

it('con rescate el compose generado cumple el candado y su bloque es el del fixture ok', function (string $motor): void {
    $con = Yaml::parseFile(($this->generar)($motor, true).'/docker-compose.endurecido.yml');
    $ok = Yaml::parseFile(base_path('tests/Generador/fixtures/compose-extract-ir/extract-ir-ok.yml'));

    expect(Validador::motivo($con))->toBeNull()
        ->and(Validador::motivo($con, null, true))->toBeNull()
        ->and(Validador::bloque($con))->toBe(Validador::bloque($ok));
})->with(['mariadb', 'postgres']);

it('con rescate solo se agregan extract-ir, worker-rescate y rescate-ir: nada existente cambia', function (string $motor): void {
    $con = Yaml::parseFile(($this->generar)($motor, true).'/docker-compose.endurecido.yml');
    $sin = Yaml::parseFile(($this->generar)($motor, false).'/docker-compose.endurecido.yml');
    unset($con['services']['extract-ir'], $con['services']['worker-rescate'], $con['networks']['rescate-ir']);

    expect($con)->toEqual($sin);
})->with(['mariadb', 'postgres']);

it('worker-rescate es la misma app, consume solo las colas del rescate y es el único consumidor', function (): void {
    $s = Yaml::parseFile(($this->generar)('mariadb', true).'/docker-compose.endurecido.yml')['services'];

    expect($s['worker-rescate']['image'])->toBe($s['api']['image'])
        ->and($s['worker-rescate']['entrypoint'])->toBe($s['api']['entrypoint'])
        ->and($s['worker-rescate']['secrets'])->toBe($s['worker']['secrets'])
        ->and($s['worker-rescate']['command'])->toBe(['php', 'artisan', 'queue:work', 'redis', '--queue='.Validador::COLAS, '--sleep=3', '--tries=3', '--max-time=3600'])
        ->and(in_array('--queue=default,cf-pages-webhooks', $s['worker']['command'], true))->toBeTrue()
        ->and(array_key_exists('volumes', $s['worker']))->toBeFalse()
        ->and(array_key_exists('group_add', $s['worker']))->toBeFalse();
});

it('sin rescate no aparece nada de extract-ir', function (string $motor): void {
    $ruta = ($this->generar)($motor, false).'/docker-compose.endurecido.yml';
    $texto = (string) file_get_contents($ruta);
    $sin = Yaml::parseFile($ruta);

    expect(str_contains($texto, 'extract-ir'))->toBeFalse()
        ->and(str_contains($texto, 'worker-rescate'))->toBeFalse()
        ->and(str_contains($texto, 'RESCATE_EXTRACT_IR'))->toBeFalse()
        ->and(str_contains($texto, '10010'))->toBeFalse()
        ->and(str_contains($texto, 'rescate-ir'))->toBeFalse()
        ->and(Validador::motivo($sin))->toBe('sin_bloque')
        ->and(Validador::bloque($sin))->toBe([]);
})->with(['mariadb', 'postgres']);

it('los marcadores no cambian el compose de la raíz: siguen siendo solo comentarios', function (): void {
    $texto = (string) file_get_contents(base_path('docker-compose.endurecido.yml'));

    foreach (['SERVICIOS', 'RED'] as $marcador) {
        expect(substr_count($texto, '  # RESCATE-IR-'.$marcador.' (tools/aplicar-rescate-compose.php lo completa solo con el opcional rescate)'))->toBe(1);
    }
    expect(Validador::motivo(Yaml::parseFile(base_path('docker-compose.endurecido.yml'))))->toBe('sin_bloque');
});

it('rojos sobre el generado: tercer servicio, internal ausente o false, montaje rw, grupo en otro servicio', function (string $caso, string $motivo): void {
    $c = Yaml::parseFile(($this->generar)('mariadb', true).'/docker-compose.endurecido.yml');
    match ($caso) {
        'tercer servicio' => $c['services']['api']['networks'][] = 'rescate-ir',
        'internal ausente' => $c['networks']['rescate-ir'] = ['driver' => 'bridge'],
        'internal false' => $c['networks']['rescate-ir']['internal'] = false,
        'montaje rw' => $c['services']['worker-rescate']['volumes'][0]['read_only'] = false,
        'grupo en worker' => $c['services']['worker']['group_add'] = ['10010'],
        'worker monta el token' => $c['services']['worker']['volumes'] = $c['services']['worker-rescate']['volumes'],
    };

    expect(Validador::motivo($c))->toBe($motivo);
})->with([
    ['tercer servicio', 'tercer_servicio'],
    ['internal ausente', 'red_no_interna'],
    ['internal false', 'red_no_interna'],
    ['montaje rw', 'token_montaje_rw'],
    ['grupo en worker', 'grupo_token'],
    ['worker monta el token', 'token_otro_servicio'],
]);

it('sobre el generado las excepciones valen solo para su nombre exacto', function (): void {
    $c = Yaml::parseFile(($this->generar)('mariadb', true).'/docker-compose.endurecido.yml');
    $montaje = $c['services']['worker-rescate']['volumes'];
    $rw = $montaje;
    $rw[0]['read_only'] = false;
    $roto = $c;
    $roto['services']['scheduler']['networks'][] = 'rescate-ir';

    expect(Validador::montajeExento('worker-rescate', $montaje))->toBeTrue()
        ->and(Validador::montajeExento('worker-rescate', $rw))->toBeFalse()
        ->and(Validador::montajeExento('worker', $montaje))->toBeFalse()
        ->and(Validador::sinSecretoExento('extract-ir', $c))->toBeTrue()
        ->and(Validador::sinSecretoExento('extract-ir', $roto))->toBeFalse();
});

it('la herramienta es idempotente y falla cerrado si falta un marcador', function (): void {
    $dir = ($this->generar)('mariadb', true);
    $antes = (string) file_get_contents($dir.'/docker-compose.endurecido.yml');
    $otraVez = ($this->correr)('tools/aplicar-rescate-compose.php', $dir);

    expect($otraVez->isSuccessful())->toBeTrue()
        ->and((string) file_get_contents($dir.'/docker-compose.endurecido.yml'))->toBe($antes);

    $roto = ($this->generar)('mariadb', false);
    $ruta = $roto.'/docker-compose.endurecido.yml';
    $sinMarcador = (string) preg_replace('/^ *# RESCATE-IR-RED .*\n/m', '', (string) file_get_contents($ruta));
    file_put_contents($ruta, $sinMarcador);
    $proceso = ($this->correr)('tools/aplicar-rescate-compose.php', $roto);

    expect($proceso->isSuccessful())->toBeFalse()
        ->and($proceso->getErrorOutput())->toContain('RESCATE-IR-RED')
        ->and((string) file_get_contents($ruta))->toBe($sinMarcador)
        ->and(($this->correr)('tools/aplicar-rescate-compose.php', '/no/existe')->isSuccessful())->toBeFalse();
});

it('la herramienta falla cerrado y no escribe con marcadores duplicados, ausentes o a medio aplicar', function (string $caso): void {
    // Crítica de Codex (4-dic), objeción 7.
    $dir = ($this->generar)('mariadb', false);
    $ruta = $dir.'/docker-compose.endurecido.yml';
    $texto = (string) file_get_contents($ruta);
    $red = '  # RESCATE-IR-RED (tools/aplicar-rescate-compose.php lo completa solo con el opcional rescate)';
    $servicios = '  # RESCATE-IR-SERVICIOS (tools/aplicar-rescate-compose.php lo completa solo con el opcional rescate)';
    $aplicadoServicios = '  # RESCATE-IR-SERVICIOS aplicado por tools/aplicar-rescate-compose.php (opcional rescate)';
    $alterado = match ($caso) {
        'RED duplicado' => str_replace($red, $red."\n".$red, $texto),
        'SERVICIOS duplicado' => str_replace($servicios, $servicios."\n".$servicios, $texto),
        'los dos ausentes' => str_replace([$red."\n", $servicios."\n"], '', $texto),
        'SERVICIOS aplicado y RED sin aplicar' => str_replace($servicios, $aplicadoServicios, $texto),
        'SERVICIOS aplicado dos veces y RED ausente' => str_replace([$servicios, $red."\n"], [$aplicadoServicios."\n".$aplicadoServicios, ''], $texto),
    };
    expect($alterado)->not->toBe($texto);
    file_put_contents($ruta, $alterado);
    $proceso = ($this->correr)('tools/aplicar-rescate-compose.php', $dir);

    expect($proceso->getExitCode())->toBe(1)
        ->and((string) file_get_contents($ruta))->toBe($alterado);
})->with(['RED duplicado', 'SERVICIOS duplicado', 'los dos ausentes', 'SERVICIOS aplicado y RED sin aplicar', 'SERVICIOS aplicado dos veces y RED ausente']);

it('el Planificador real pone rescate después de completo y del motor de base de datos', function (): void {
    // Crítica de Codex (4-dic), objeción 8: el encadenamiento de --con rescate, sin ejecutar nada.
    $registro = Registro::desdeDirectorio(base_path('presets'));
    $manifiesto = Manifiesto::desdeArray(['esquema' => 1, 'nombre' => 'Prueba', 'entidad' => 'hefesto', 'opcionales' => ['rescate']]);
    $manifiesto->validarContra($registro);
    $proyecto = new Proyecto(base_path(), sys_get_temp_dir().'/scaffold-rescate-ir-nunca-se-crea', 'Prueba', 'prueba', Entidad::Hefesto, 8901, 8902);
    $pasos = (new Planificador($registro))->planificar($manifiesto, $proyecto);
    $presets = array_map(fn (Paso $p): string => $p->preset, $pasos);
    $scripts = array_map(fn (Paso $p): ?string => $p->operacion instanceof EjecutarHerramienta ? $p->operacion->script() : null, $pasos);
    $posMotor = array_search('tools/aplicar-motor-db.php', $scripts, true);
    $posRescate = array_search('tools/aplicar-rescate-compose.php', $scripts, true);

    expect($presets[0])->toBe('completo')
        ->and($presets[array_key_last($presets)])->toBe('rescate')
        ->and(array_keys($presets, 'rescate', true))->toHaveCount(1)
        ->and($posMotor)->toBeInt()
        ->and($posRescate)->toBe(array_key_last($scripts))
        ->and($posRescate > $posMotor)->toBeTrue();
});

it('el opcional rescate es una sola herramienta y figura en el esquema del manifiesto', function (): void {
    $registro = Registro::desdeDirectorio(base_path('presets'));
    $proyecto = new Proyecto(
        origen: base_path(),
        destino: sys_get_temp_dir().'/scaffold-rescate-ir-'.bin2hex(random_bytes(4)),
        nombre: 'Prueba',
        slug: 'prueba',
        entidad: Entidad::Hefesto,
        puertoApp: 8901,
        puertoDb: 8902,
    );
    $operaciones = $registro->preset('rescate')->operaciones($proyecto);
    $esquema = json_decode((string) file_get_contents(base_path('presets/esquema.json')), true, 512, JSON_THROW_ON_ERROR);

    expect($registro->ficha('rescate')->tipo)->toBe('opcional')
        ->and($operaciones)->toHaveCount(1)
        ->and($operaciones[0])->toBeInstanceOf(EjecutarHerramienta::class)
        ->and($operaciones[0]->script())->toBe('tools/aplicar-rescate-compose.php')
        ->and($operaciones[0]->argumentos())->toBe(['{destino}'])
        ->and($esquema['properties']['opcionales']['items']['enum'])->toContain('rescate');
});
```

**Verificación**
- Antes del verde, el constructor corre `php bin/scaffold esquema --escribir` (regenera `presets/esquema.json`).
- Rojo: `bash "$S"/verificar.sh rescate-compose-extract-ir 2 --rojo '~/bin/carga-segura rescate-ir-t2-rojo -- env DB_CONNECTION=sqlite php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/ComposeExtractIrGeneracionTest.php'`
- Verde: `bash "$S"/verificar.sh rescate-compose-extract-ir 2 '~/bin/carga-segura rescate-ir-t2 -- env DB_CONNECTION=sqlite php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/ComposeExtractIrGeneracionTest.php tests/Generador/ComposeExtractIrValidadorTest.php tests/Generador/MotorPostgresTest.php tests/Generador/Nucleo/PresetsRealesTest.php tests/Generador/Nucleo/EsquemaTest.php tests/Generador/Nucleo/ContratosDePresetsTest.php tests/Feature/DespliegueEndurecidoTest.php && ~/bin/carga-segura rescate-ir-t2-stan -- vendor/bin/phpstan analyse --memory-limit=2G --no-progress tools/aplicar-rescate-compose.php tools/compose-extract-ir presets/rescate'` → 0 fallidos, 0 incompletos, 0 omitidos y `[OK] No errors`.

## Tarea 3 — Los candados que viajan nombran el bloque por nombre exacto, y el README lo documenta

`DespliegueEndurecidoTest` y `DocumentacionDelDespliegueEndurecidoTest` viajan a cada proyecto y evalúan el compose
**completo** (nada de quitar el bloque). Sin rescate (el compose de la raíz) todo queda exactamente como hoy.

**Archivos**
- `tests/Feature/DespliegueEndurecidoTest.php`, exactamente estos cambios:
  0. `composeEndurecido()` (`:16-19`) y la lectura de texto de `:129` usan una función nueva:
     ```php
     function rutaDelComposeEndurecido(): string
     {
         // Solo la usa el subproceso de ComposeExtractIrGeneracionTest para correr estos candados sobre un compose generado.
         $ruta = $_SERVER['HEFESTO_COMPOSE_ENDURECIDO'] ?? null;

         return is_string($ruta) && $ruta !== '' ? $ruta : base_path('docker-compose.endurecido.yml');
     }
     ```
  1. Arriba: `use Herramientas\ComposeExtractIr\ValidadorComposeExtractIr;` y
     `require_once dirname(__DIR__, 2).'/tools/compose-extract-ir/ValidadorComposeExtractIr.php';`.
  2. Después de `const SERVICIOS_DE_APLICACION` (`:51`):
     ```php
     function hayRescate(): bool
     {
         return array_key_exists(ValidadorComposeExtractIr::CONSUMIDOR, serviciosEndurecidos())
             || array_key_exists(ValidadorComposeExtractIr::SERVICIO, serviciosEndurecidos())
             || array_key_exists(ValidadorComposeExtractIr::RED, composeEndurecido()['networks']);
     }

     /** @return list<string> */
     function serviciosDeAplicacion(): array
     {
         return hayRescate() ? [...SERVICIOS_DE_APLICACION, ValidadorComposeExtractIr::CONSUMIDOR] : SERVICIOS_DE_APLICACION;
     }
     ```
  3. `:53-72`: la lista esperada pasa a `[..., 'net-workers', ...(hayRescate() ? [ValidadorComposeExtractIr::RED] : [])]`
     ordenada con `sort` antes del `toBe`, y el bucle de internas recorre también `rescate-ir` cuando `hayRescate()`.
  4. `:74-92`: antes de los `ksort`, `if (hayRescate()) { $esperado += ValidadorComposeExtractIr::REDES; }`.
  5. `:111-119`: esperado `['cloudflared-admin', 'worker', ...(hayRescate() ? [ValidadorComposeExtractIr::CONSUMIDOR] : [])]`, ordenado.
  6. `:155`, `:178`, `:199` y `:221`: `SERVICIOS_DE_APLICACION` → `serviciosDeAplicacion()`.
  7. `:163-166`: el bucle recorre `[...serviciosDeAplicacion(), 'gateway', 'cloudflared', 'cloudflared-admin']` y, antes
     del `expect`, `if (ValidadorComposeExtractIr::montajeExento($nombre, serviciosEndurecidos()[$nombre]['volumes'] ?? null)) { continue; }`.
  8. `:208-209`: se suma `->and(array_key_exists('HEFESTO_ROL', entornoDe(serviciosEndurecidos()[ValidadorComposeExtractIr::CONSUMIDOR] ?? [])))->toBeFalse()`.
  9. `:252-254`: dentro del bucle, antes del `expect`, `if (ValidadorComposeExtractIr::sinSecretoExento($nombre, composeEndurecido())) { continue; }`.
  10. Dos casos nuevos al final:
      ```php
      it('si el proyecto trae el bloque del rescate, cumple el candado de extract-ir', function (): void {
          expect(ValidadorComposeExtractIr::motivo(composeEndurecido(), null, true))->toBeIn([null, 'sin_bloque']);
      });

      it('solo worker-rescate consume las colas del rescate', function (): void {
          foreach (serviciosEndurecidos() as $nombre => $servicio) {
              // entrypoint + command + valores del entorno: una cola también se elige por variable (REDIS_QUEUE, etc.).
              $texto = implode(' ', [
                  ...array_map('strval', (array) ($servicio['entrypoint'] ?? [])),
                  ...array_map('strval', (array) ($servicio['command'] ?? [])),
                  ...array_map('strval', array_values(entornoDe($servicio))),
              ]);
              if ($nombre === ValidadorComposeExtractIr::CONSUMIDOR) {
                  expect(preg_match_all('/--queue=(\S+)/', $texto, $colas))->toBe(1);
                  expect($colas[1][0] ?? '')->toBe(ValidadorComposeExtractIr::COLAS);
                  expect(str_contains($texto, 'queue:work'))->toBeTrue();

                  continue;
              }
              expect(preg_match('/\brescate-(pago|gratis)\b/', $texto))->toBe(0, "{$nombre} consume una cola del rescate");
          }
      });
      ```
  Nada más cambia en ese archivo.
- `tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php`: el caso nuevo de abajo, y las dos lecturas
  `Yaml::parseFile(base_path('docker-compose.endurecido.yml'))` (`:27` y `:39`) pasan a
  `Yaml::parseFile(composeDeLaDocumentacion())`, una función propia de ese archivo con el mismo cuerpo que
  `rutaDelComposeEndurecido()` (otro nombre: dos archivos de test no pueden declarar la misma función global, y cada
  uno tiene que correr también solo).
- `tests/Generador/ComposeExtractIrGeneracionTest.php`: el caso nuevo de abajo («los candados que viajan…»).
- `README-despliegue.md`: en «Despliegue endurecido» (`:169`), después de «Qué corre y en qué red» (`:178`), una
  subsección `### Opcional rescate: \`worker-rescate\` y \`extract-ir\` en la red \`rescate-ir\`` que diga: solo existe
  con el opcional `rescate`; `worker-rescate` (misma imagen, consume solo `rescate-pago,rescate-gratis`) y `extract-ir`
  son los **únicos** servicios de `rescate-ir` (`internal: true`, sin salida); `api`, `backoffice`, `worker` y
  `scheduler` no ven ni la red ni el token; `extract-ir` no publica puertos; el token vive en
  `ISLA_SECRETOS/extract-ir-cliente/token` (`extract-ir-cliente`), dueño 10001, grupo 10010, modo `0440`, y los dos
  servicios montan la **carpeta** en solo lectura en `/run/secrets/extract-ir` (un secreto de archivo deja ver el inode
  viejo); `10010` va en `group_add` solo de esos dos (`extract-ir` corre como 10001, `worker-rescate` como 82); infra lo
  rota con un temporal y `rename` atómico; los lectores aceptan el modo si `(perms & 0o137) == 0`; las variables
  `RESCATE_EXTRACT_IR_URL`, `RESCATE_EXTRACT_IR_TOKEN_FILE`, `RESCATE_EXTRACT_IR_RED_INTERNA` (esta última `true` solo
  con este bloque) y `HEFESTO_IMPORTER_TOKEN_FILE`; y que el candado de infra-contabo comprueba lo mismo que
  `tools/compose-extract-ir/ValidadorComposeExtractIr.php` con los fixtures de `tests/Generador/fixtures/compose-extract-ir/`.
  En la tabla de «Qué corre y en qué red» no se agregan filas (los dos servicios solo existen con el opcional). En
  «Tensiones con la especificación» (`:269`): `rescate-ir` no lleva el prefijo `net-*`, `worker-rescate` monta una
  carpeta y `extract-ir` no recibe secretos de compose; las tres cosas a propósito, por nombre exacto y vigiladas por el
  validador.

**Test (escribirlo primero) — se agrega a `tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php`**
```php
it('el README documenta el bloque opcional del rescate', function (): void {
    $seccion = seccionDelDespliegueEndurecido();

    foreach (['`worker-rescate`', '`extract-ir`', '`rescate-ir`', '`extract-ir-cliente`', '`/run/secrets/extract-ir`', '`RESCATE_EXTRACT_IR_URL`', '`RESCATE_EXTRACT_IR_TOKEN_FILE`', '`RESCATE_EXTRACT_IR_RED_INTERNA`', '`HEFESTO_IMPORTER_TOKEN_FILE`', '0440', '10010', '0o137', 'rename', 'ValidadorComposeExtractIr'] as $termino) {
        expect(str_contains($seccion, $termino))->toBeTrue("el README no menciona {$termino}");
    }
});
```

**Test (escribirlo primero) — se agrega a `tests/Generador/ComposeExtractIrGeneracionTest.php`** (usa `$this->generar`
de su `beforeEach`; corre los candados que viajan en un subproceso Pest, con la orden en arreglo)
```php
function correrCandadosQueViajan(string $compose): Process
{
    $proceso = new Process(
        [PHP_BINARY, '-d', 'memory_limit=1G', base_path('vendor/bin/pest'), '--fail-on-incomplete', '--fail-on-skipped', 'tests/Feature/DespliegueEndurecidoTest.php', 'tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php'],
        base_path(),
        ['HEFESTO_COMPOSE_ENDURECIDO' => $compose, 'DB_CONNECTION' => 'sqlite'],
        null,
        300,
    );
    $proceso->run();

    return $proceso;
}

/** @param callable(array<mixed>): array<mixed> $cambio */
function composeAlterado(string $ruta, callable $cambio): string
{
    $otra = dirname($ruta).'/alterado-'.bin2hex(random_bytes(4)).'.yml';
    file_put_contents($otra, Yaml::dump($cambio(Yaml::parseFile($ruta)), 12, 2));

    return $otra;
}

it('los candados que viajan pasan sobre el compose generado con rescate', function (string $motor): void {
    $proceso = correrCandadosQueViajan(($this->generar)($motor, true).'/docker-compose.endurecido.yml');

    expect($proceso->getExitCode())->toBe(0, $proceso->getOutput().$proceso->getErrorOutput());
})->with(['mariadb', 'postgres']);

it('los candados que viajan caen si el bloque del rescate se altera', function (): void {
    $ruta = ($this->generar)('mariadb', true).'/docker-compose.endurecido.yml';
    $control = correrCandadosQueViajan(composeAlterado($ruta, fn (array $c): array => $c));
    expect($control->getExitCode())->toBe(0, 'el compose re-escrito sin cambios tiene que pasar: '.$control->getOutput());

    foreach ([
        'montaje rw en worker-rescate' => function (array $c): array {
            $c['services']['worker-rescate']['volumes'][0]['read_only'] = false;

            return $c;
        },
        'tercer servicio en rescate-ir' => function (array $c): array {
            $c['services']['scheduler']['networks'][] = 'rescate-ir';

            return $c;
        },
        'segundo montaje en worker-rescate' => function (array $c): array {
            $c['services']['worker-rescate']['volumes'][] = '${ISLA_DATOS}/x:/x';

            return $c;
        },
        'token como variable plana' => function (array $c): array {
            $c['services']['worker-rescate']['environment']['RESCATE_EXTRACT_IR_TOKEN'] = 'plano';

            return $c;
        },
        'name fijo en vez de ISLA_SLUG' => function (array $c): array {
            $c['name'] = 'otra-isla';

            return $c;
        },
        'worker consume una cola del rescate por entorno' => function (array $c): array {
            $c['services']['worker']['environment']['REDIS_QUEUE'] = 'rescate-pago';

            return $c;
        },
        'scheduler consume una cola del rescate por command' => function (array $c): array {
            $c['services']['scheduler']['command'] = ['php', 'artisan', 'queue:work', 'redis', '--queue=rescate-gratis'];

            return $c;
        },
    ] as $caso => $cambio) {
        $proceso = correrCandadosQueViajan(composeAlterado($ruta, $cambio));
        expect($proceso->getExitCode() !== 0)->toBeTrue("{$caso}: los candados que viajan lo dejaron pasar");
    }
});
```

**Verificación**
- Rojo: `bash "$S"/verificar.sh rescate-compose-extract-ir 3 --rojo '~/bin/carga-segura rescate-ir-t3-rojo -- env DB_CONNECTION=sqlite php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Generador/ComposeExtractIrGeneracionTest.php'`
  (cae el test del README y «caen si el bloque se altera»: sin el cambio 0 el subproceso lee el compose de la raíz).
- Verde: `bash "$S"/verificar.sh rescate-compose-extract-ir 3 '~/bin/carga-segura rescate-ir-t3 -- env DB_CONNECTION=sqlite php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Generador/ComposeExtractIrGeneracionTest.php tests/Generador/ComposeExtractIrValidadorTest.php'` → 0 fallidos, 0 incompletos, 0 omitidos.

## Verificación final

Cada comando se registra **una vez** con `bash "$S"/verificar.sh rescate-compose-extract-ir final '<comando>'`, con el
texto exacto, en serie, en este orden y con el árbol limpio sobre el último commit de la Tarea 3. Los sha256 de los
diez fixtures los afirma el caso «los fixtures compartidos con infra no cambian ni un byte» del punto 1, que falla con
cualquier diferencia: no hay un `sha256sum` suelto, porque saldría 0 aunque los hashes no calzaran.
1. `~/bin/carga-segura rescate-ir-final-pest -- env DB_CONNECTION=sqlite php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/ComposeExtractIrValidadorTest.php tests/Generador/ComposeExtractIrGeneracionTest.php tests/Generador/MotorPostgresTest.php tests/Generador/Nucleo/PresetsRealesTest.php tests/Generador/Nucleo/EsquemaTest.php tests/Generador/Nucleo/ContratosDePresetsTest.php tests/Generador/NingunCandadoUsaToContainConMensajeTest.php tests/Generador/LosTestsQueEjecutanHerramientasTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php` → 0 fallidos, 0 incompletos, 0 omitidos.
2. `~/bin/carga-segura rescate-ir-final-stan -- vendor/bin/phpstan analyse --memory-limit=2G --no-progress` → `[OK] No errors` (PHPStan completo, con las rutas de `phpstan.neon`, que ya incluyen `tools` y `presets`).
3. `vendor/bin/pint --test tools/aplicar-rescate-compose.php tools/compose-extract-ir presets/rescate tests/Generador/ComposeExtractIrValidadorTest.php tests/Generador/ComposeExtractIrGeneracionTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Generador/Nucleo/PresetsRealesTest.php` → sin archivos a corregir.
4. `~/bin/carga-segura rescate-ir-final-gitleaks -- gitleaks git --no-banner --redact --log-opts=origin/develop..HEAD .` → `no leaks found` (todos los commits de la rama: compose, presets, README, tests y fixtures).
5. `~/bin/carga-segura rescate-ir-final-fuzzer -- red-team-fuzzer .` → salida 0.
6. `~/bin/carga-segura rescate-ir-final-patrones -- universal-pattern-detector --with-semgrep .` → salida 0.

## Final remoto (lo corre el arquitecto después del push; el constructor no)

PR de `feature/rescate-compose-extract-ir` hacia `develop` en `Hefesto-spa/hefesto-scaffold` (cuenta
`buguenocesar92`). `P` es el número del PR. Primero, que el PR esté sobre el commit revisado:
`test "$(gh pr view P -R Hefesto-spa/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)"`.
Después, con el código de salida (no con un `jq` propio):

```bash
gh pr checks P -R Hefesto-spa/hefesto-scaffold && for j in "Pint + Pest" "Trivy (vulnerabilidades)" "Playwright E2E" "Secretos (gitleaks)" "Proyecto generado (mariadb, stan + test)" "Proyecto generado (postgres, stan + test)" "Proyecto generado con los tres flags, de punta a punta" "Construir preview segura" "Política de workflows" "SBOM CycloneDX"; do test "$(gh pr checks P -R Hefesto-spa/hefesto-scaffold --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done
```

De dónde sale cada nombre (`name:` del job; todos corren en un PR hacia `develop` con los archivos que toca este plan):
- `ci.yml` (sin filtro de rutas): `Pint + Pest`, `Trivy (vulnerabilidades)`, `Playwright E2E`, `Secretos (gitleaks)`.
- `generador.yml` (sin filtro de rutas; matriz `db`): `Proyecto generado (mariadb, stan + test)` y
  `Proyecto generado (postgres, stan + test)`.
- `integracion-nucleo.yml` (filtro `presets/**`: lo disparan `presets/rescate/` y `presets/esquema.json`):
  `Proyecto generado con los tres flags, de punta a punta`.
- `preview.yml`: `Construir preview segura`.
- `supply-chain.yml`: `Política de workflows` y `SBOM CycloneDX`.

Saltos aceptados (los únicos): `Provenance y attestation SBOM` y `Firma Cosign keyless` (`supply-chain.yml`) quedan
en `skipping` porque su `if:` exige `push` a `main`. Cualquier otro job en `skipping`, `cancel` o `pending` es rojo.
No corren (sus filtros de rutas no tocan este plan): `base-images`, `contratos-node`, `core-rs`, `core-wasm`,
`data-py`, `esquemas-ui`, `gateway-go`, `gateway-imagen` y `motor-declarativo`. `desplegar` y `migrar` no corren en PR.

## Fuera de alcance

- **Imagen y servidor de `extract-ir`** (#141, `feature/scaffold-import`): no hay Dockerfile ni `uvicorn`, y nada fija
  el puerto `8000`. Quien construya la imagen fija `${ISLA_SLUG}-extract-ir`, el uid `10001` y el healthcheck con
  `python`, o cambia a la vez el bloque, el fixture `ok` y su sha256, coordinado con infra. Mientras tanto,
  `up --no-build` falla por imagen ausente: falla cerrado.
- **Lectura de `HEFESTO_IMPORTER_TOKEN_FILE` en el servidor**: carril `import-token-archivo` (#141). Hasta que llegue,
  `extract-ir` ignora la variable y responde 503 a todo salvo health: el rescate sigue sin IR (4B, Tarea 5).
- **El candado de infra-contabo** y el archivo del token (dueño 10001, grupo 10010, `0440`, rotación por `rename`):
  infra. Suma los motivos nuevos `token_otro_servicio`, `grupo_token` y `nombre_proyecto` (este último al final de la lista).
- **El resto del entorno del rescate en `worker-rescate`** (custodia: `HEFESTO_RESCATE_CUSTODIA_LLAVE`,
  `HEFESTO_RESCATE_DIR_LLAVES`, `HEFESTO_RESCATE_NONCE_STORE`, `packages/hefesto-rescate/config/rescate.php:17-37`): es
  del carril de la app host. Si necesita otro montaje, **no** cabe en la excepción de este plan (es por ruta exacta):
  habrá que ampliarla por nombre y ruta exactos, con sus rojos.
- **Ningún secreto de compose para `extract-ir`**: la excepción `sinSecretoExento` existe porque su token llega por la
  carpeta montada. Si infra prefiere un secreto de compose, la excepción desaparece, pero la rotación por `rename` deja
  de verse sin reiniciar el contenedor.
- **El nombre `app`**: no existe en el compose endurecido.
- **El manifiesto de la app host** (`packages/hefesto-rescate/host/scaffold.json`, rama del rescate): sumar
  `"opcionales": ["rescate"]` cuando esa rama llegue a `develop`.
- `docker-compose.yml` y `docker-compose.prod.yml` (desarrollo e isla clásica) no llevan `extract-ir`.
- Un flag `--with-rescate`: basta `--con rescate` o el manifiesto.

PLAN_LISTO
