# Barrido RLS y FK cruzables: repos Hefesto-spa/hefesto-app-* (2026-12-06)

Alcance: 27 repos `hefesto-app-*`, rama `develop` (todos la tienen). Solo lectura: sparse clone de `database/migrations` (en cualquier profundidad, la mayoría está en `api/database/migrations/`). Clones en `/tmp/claude-1000/-home-cesar-Dev/e8ad77c9-2765-4144-b224-84efc68539cb/scratchpad/barrido-rls/<repo>/`. Ningún clone falló.

Criterios:
- **app_tenant_id**: `RAISE` = la función lanza excepción sin contexto. `NULL` = devuelve NULL sin error (RLS deniega en silencio las lecturas; los inserts fallan por WITH CHECK).
- **RLS**: presencia de `ENABLE`, `FORCE` y `CREATE POLICY` en alguna migración. Los 27 repos tienen los tres.
- **FK simples cruzables**: líneas `constrained(...)` o `->references(...)` sobre una columna distinta de `tenant_id`, en migraciones que mencionan `tenant_id`, excluyendo FK a la tabla de tenants. Es un conteo de líneas, no de tablas; no verifica si la tabla referenciada tiene `tenant_id`.
- **FK compuestas** `(tenant_id, x_id)`: ninguna en los 27 repos.
- **¿Necesita propagación?**: sí si la función devuelve NULL sin error, o si hay al menos una FK simple cruzable en migraciones con `tenant_id`.

Ruta base de los archivos: `<repo>/api/database/migrations/`.

| repo | app_tenant_id (archivo:línea de la definición) | RLS (ENABLE / FORCE / POLICY) | FK simples cruzables (n, ejemplo) | ¿necesita propagación? |
|---|---|---|---|---|
| hefesto-app-vina | RAISE (`2026_10_18_000006_activar_row_level_security.php:69`) | sí / sí / sí | 10; `2026_10_18_000005_crear_ventas_pagos_y_despachos.php:30` foreignUuid vendedor_id → usuarios | sí |
| hefesto-app-panaderia | RAISE (`2026_10_18_000009_activar_row_level_security.php:78`) | sí / sí / sí | 35; `2026_10_18_000008_crear_pedidos_torta_y_despachos.php:43` articulo_id → articulos | sí |
| hefesto-app-ferreteria | RAISE (`2026_10_18_000014_activar_row_level_security.php:87`) | sí / sí / sí | 38; `2026_10_18_000013_crear_alertas_de_stock.php:40` variante_id → variantes | sí |
| hefesto-app-parqueadero | RAISE (`2026_10_17_000014_activar_row_level_security.php:65`) | sí / sí / sí | 14; `2026_10_17_000012_crear_tabla_reclamos.php:50` → parqueaderos | sí |
| hefesto-app-panel-operacion-cliente | **NULL** (`NULLIF(current_setting(...))`, `2026_02_01_000008_habilitar_rls_por_tenant.php:45`) | sí / sí / sí | 0 | **sí** (por NULL) |
| hefesto-app-notaria | RAISE (`2026_10_17_000021_activar_row_level_security.php:82`) | sí / sí / sí | 28; `2026_10_17_000017_crear_tabla_bitacora_accesos.php:29` usuario_id → usuarios | sí |
| hefesto-app-estudio-abogados | RAISE (`2026_10_17_000021_activar_row_level_security.php:82`) | sí / sí / sí | 21; `2026_10_17_000016_crear_tabla_bitacora_accesos.php:34` usuario_id → usuarios | sí |
| hefesto-app-optica | RAISE (`2026_10_18_000015_activar_row_level_security.php:78`) | sí / sí / sí | 16; `2026_10_18_000014_crear_tabla_sesiones.php:36` optica_id → opticas | sí |
| hefesto-app-restaurante | RAISE (`2026_10_17_000013_activar_row_level_security.php:80`) | sí / sí / sí | 31; `2026_10_17_000012_crear_tabla_cuentas.php:37` comanda_id → comandas | sí |
| hefesto-app-almacen | RAISE (`2026_10_17_000012_activar_row_level_security.php:73`) | sí / sí / sí | 37; `2026_10_17_000011_crear_tablas_oleadas.php:38` zona_id → zonas | sí |
| hefesto-app-agencia-viajes | RAISE (`2026_02_10_000017_activar_row_level_security.php:112`) | sí / sí / sí | 21; `2026_02_10_000016_crear_tabla_bitacora_accesos.php:66` usuario_id → usuarios | sí |
| hefesto-app-colegio | RAISE (`2026_10_17_000018_activar_row_level_security.php:85`) | sí / sí / sí | 35; `2026_10_17_000016_crear_tabla_bitacora_accesos.php:41` usuario_id → usuarios | sí |
| hefesto-app-fotografia | RAISE (`2026_10_18_000012_activar_row_level_security.php:108`) | sí / sí / sí | 24; `2026_10_18_000010_crear_conservaciones.php:80` conservacion_id → conservaciones | sí |
| hefesto-app-escuela-musica | RAISE (`2026_10_18_000019_activar_row_level_security.php:82`) | sí / sí / sí | 25; `2026_10_18_000018_crear_tabla_bitacora_accesos.php:32` usuario_id → usuarios | sí |
| hefesto-app-portal-onboarding | No hay `app_tenant_id`. Equivalente `app_empresa_id()` (bigint, `app.empresa_id`): RAISE (`2026_10_17_000007_activar_row_level_security.php:106`) | sí / sí / sí | 0 | no |
| hefesto-app-inmobiliaria | RAISE (`2026_02_10_000013_activar_row_level_security.php:102`) | sí / sí / sí | 0 | no |
| hefesto-app-imprenta | RAISE (`2026_10_18_000014_activar_row_level_security.php:66`; `NULLIF` + `EXCEPTION WHEN others`) | sí / sí / sí | 29; `2026_10_18_000013_crear_tabla_movimientos_libreria.php:48` FK a `references('id')` | sí |
| hefesto-app-control-obras | RAISE (`2026_10_17_000014_activar_row_level_security.php:75`) | sí / sí / sí | 21; `2026_10_17_000012_crear_tabla_sessions.php:30` user_id → usuarios | sí |
| hefesto-app-psicologia | **NULL** (`tenant_actual()`, `2026_10_18_000030_activar_row_level_security.php:76`) | sí / sí / sí | 26; `2026_10_18_000025_crear_tabla_accesos.php:50` usuario_id → usuarios | sí |
| hefesto-app-portal-autoservicio | RAISE (`2026_01_05_000009_activar_row_level_security.php:62`) | sí / sí / sí | 8; `2026_01_05_000008_crear_tabla_bitacora_accesos.php:30` usuario_id → usuarios | sí |
| hefesto-app-flota-vehiculos | RAISE (`2026_03_01_000014_activar_row_level_security.php:82`) | sí / sí / sí | 36; `2026_03_01_000013_crear_tabla_alertas_documento.php:57` documento_id → documentos | sí |
| hefesto-app-guarderia | **NULL** (`guarderia_actual()`, `2026_10_18_000030_activar_row_level_security.php:116`) | sí / sí / sí | 25; `2026_10_18_000010_crear_tabla_incidencias_y_accesos.php:40` nino_id → ninos | sí |
| hefesto-app-gimnasio | RAISE (`2026_01_20_000015_activar_row_level_security.php:67`) | sí / sí / sí | 22; `2026_01_20_000014_crear_tabla_avisos_abandono.php:32` socio_id → socios | sí |
| hefesto-app-clinica-dental | RAISE (`2026_02_10_000020_activar_row_level_security.php:109`) | sí / sí / sí | 35; `2026_02_10_000018_crear_tabla_accesos_odontograma.php:47` usuario_id → usuarios | sí |
| hefesto-app-peluqueria | RAISE (`2026_10_18_000020_activar_row_level_security.php:98`) | sí / sí / sí | 25; `2026_10_18_000018_crear_tabla_accesos_salud.php:51` clienta_id → clientas | sí |
| hefesto-app-clinica-salud | No hay `app_tenant_id`. Equivalente `app_clinica_id()`: RAISE (`2026_01_20_000016_activar_row_level_security.php:93`) | sí / sí / sí | 20; `2026_01_20_000013_crear_tabla_recetas.php:39` paciente_id → pacientes | sí |
| hefesto-app-veterinaria | No hay `app_tenant_id`. Equivalente `app_clinica_id()`: RAISE (`2026_10_17_000018_activar_row_level_security.php:126`) | sí / sí / sí | 26; `2026_10_17_000017_crear_tabla_sesiones.php:68` usuario_id → usuarios | sí |

Nota: en los repos con RAISE, la excepción sale dentro de `IF valor IS NULL OR valor = ''`. En `imprenta` el RAISE está en el bloque `EXCEPTION WHEN others`, que atrapa el caso NULL por el cast y vuelve a lanzar. No se leyó el cuerpo completo de cada función, solo la ventana de 40 líneas desde la definición.

## Repos que necesitan propagación (25 de 27)

Por NULL sin error (3): `hefesto-app-panel-operacion-cliente`, `hefesto-app-psicologia`, `hefesto-app-guarderia`.

Por RAISE con FK simples cruzables (22): `hefesto-app-vina`, `hefesto-app-panaderia`, `hefesto-app-ferreteria`, `hefesto-app-parqueadero`, `hefesto-app-notaria`, `hefesto-app-estudio-abogados`, `hefesto-app-optica`, `hefesto-app-restaurante`, `hefesto-app-almacen`, `hefesto-app-agencia-viajes`, `hefesto-app-colegio`, `hefesto-app-fotografia`, `hefesto-app-escuela-musica`, `hefesto-app-imprenta`, `hefesto-app-control-obras`, `hefesto-app-portal-autoservicio`, `hefesto-app-flota-vehiculos`, `hefesto-app-gimnasio`, `hefesto-app-clinica-dental`, `hefesto-app-peluqueria`, `hefesto-app-clinica-salud`, `hefesto-app-veterinaria`.

Sin propagación según los criterios (2): `hefesto-app-portal-onboarding` y `hefesto-app-inmobiliaria` (RAISE y 0 FK cruzables detectadas).

Ojo con `portal-onboarding`: su función usa `empresa_id` (bigint), no `tenant_id`; el criterio de FK se aplicó igual, pero conviene revisarlo a mano antes de dar el repo por cerrado.

## Clones fallidos

Ninguno. Los 27 clonaron y tienen la rama `develop`.

## Observaciones

- Ningún repo tiene FK compuesta `(tenant_id, x_id)`. Todas las FK entre tablas son simples.
- Las FK a `usuarios` en tablas de bitácora de accesos aparecen en casi todos los repos. Es el caso típico de referencia cruzada entre tenants si `usuarios` tiene `tenant_id`; no verificado tabla por tabla.
- `portal-onboarding`, `clinica-salud`, `veterinaria` y `psicologia` usan funciones con nombres distintos a `app_tenant_id` (`app_empresa_id`, `app_clinica_id`, `tenant_actual`). Se incluyeron como equivalentes.
- `guarderia` tiene `guarderia_fallar_sin_contexto()` además de `guarderia_actual()`, así que podría haber un camino que sí lanza error; no revisado.

## Corrección del arquitecto (dev-da, 6-dic)

La columna `app_tenant_id` de arriba confunde dos cosas:
- un `RAISE` en `EXCEPTION WHEN others`, que solo salta si el valor del contexto está corrupto;
- un `RAISE` cuando no hay contexto, que es lo que hace fallar cerrado.

Imprenta lo demuestra: `000014:66-75` devuelve `NULLIF(current_setting('app.tenant_id', true), '')::uuid`, es decir NULL sin contexto, que es el hallazgo de dev-c9.

Reclasifiqué buscando un `IF … IS NULL THEN RAISE`. Es una heurística: hay que confirmarlo app por app en la propagación.

**Devuelven NULL sin contexto (no fallan cerrado):**
- imprenta
- panel-operacion-cliente
- psicologia

**Con FK simples sobre tablas con tenant (22, aprox.):**
- vina, panaderia, ferreteria, parqueadero, notaria, estudio-abogados, optica, restaurante, almacen
- agencia-viajes, colegio, fotografia, escuela-musica, imprenta, control-obras, psicologia, portal-autoservicio
- flota-vehiculos, guarderia, gimnasio, clinica-dental, peluqueria, clinica-salud, veterinaria

El conteo de FK no comprueba que la tabla padre tenga `tenant_id`: muchas FK apuntan a `usuarios`. En la propagación hay que filtrar las FK cuyo padre tiene `tenant_id`.

**Sin hallazgo:** inmobiliaria y portal-onboarding (este usa `empresa_id` bigint; revisarlo a mano). panel-operacion-cliente solo tiene el problema del NULL.
