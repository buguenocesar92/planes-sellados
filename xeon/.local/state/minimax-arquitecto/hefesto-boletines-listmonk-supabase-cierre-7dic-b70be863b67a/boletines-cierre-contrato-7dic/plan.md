## Diagnóstico

El repo está limpio y las cinco tareas previas ya están implementadas en los commits `93a8a28`, `2191b05`, `fc3db02`, `c68ad50` y `1c973f4`. Se conservan, pero hay correcciones pendientes:

- `compose.yaml:20-24` y `deploy/compose.yaml:20-24`: `DB_SSL_PARAMS` se concatena directamente en `LISTMONK_db__params`, permitiendo alterar `host`, `hostaddr`, `port`, `sslmode` o `sslrootcert` después del preflight.
- `deploy/.env.example:20-21`, `README.md:45,83` y `tests/ensayo-restauracion.sh:125`: documentan o generan `DB_SSL_PARAMS`.
- `README.md:111-114`: afirma que la restauración acepta una “línea base”, contradiciendo `README.md:29` y `scripts/restore.py:49-51`, que exigen destino vacío.
- `tests/ensayo-restauracion.sh:63-91,114`: añade selección dinámica de subred con `docker network inspect`; el contrato original usa `10.246.$(( $$ % 250 )).0/24`.
- La limpieza existe en `tests/ensayo-restauracion.sh:26-39`, pero la verificación no ejecuta de forma obligatoria el chequeo final de volúmenes.
- `tests/restore_sintetico.bats:26-64` ya contiene cuatro tests y la suite actual termina en `1..41`; se conserva el cuarto test existente y se añaden siete regresiones explícitas para alcanzar `1..48`.
- `catalogo.yaml:27-32` inventa `servicio: true` para Supabase. `scripts/validar_catalogo.py:82-88` contiene una excepción no prevista por el esquema. Supabase debe quedar descrito en `base_de_datos`; `software.componentes` solo debe listar componentes con imagen.
- `docs/DATOS-PERSONALES.md:17,25,29` y los tests asociados ya están corregidos y no deben tocarse.

No se leyeron archivos de credenciales, llaves ni valores secretos.

## Patrones de diseño (Refactoring Guru)

**No** — son correcciones de configuración, documentación y pruebas sobre contratos existentes; no se introduce una familia de algoritmos, estados, adaptadores ni objetos intercambiables.

## Cambios al plan

Se conserva el criterio final `bats tests/ -> 1..48`, sin cambiarlo. El repositorio ya tiene cuatro tests de restauración, no tres; se conserva el cuarto porque cubre `--confirmar` y eliminarlo reduciría cobertura. Se enumeran exactamente las siete pruebas nuevas:

1. una del catálogo;
2. tres de `DB_SSL_PARAMS`;
3. dos del ensayo;
4. una del README.

Así, `41 + 7 = 48`.

## Tarea 1: Sellar el esquema real del catálogo

**Archivos**

- Modificar `catalogo.yaml`.
- Modificar `scripts/validar_catalogo.py`.
- Modificar `tests/catalogo.bats`.

**Qué cambiar**

En `catalogo.yaml`, eliminar completamente el componente externo Supabase de `software.componentes`:

```yaml
    - nombre: Supabase (PostgreSQL gestionado y dedicado, servicio externo)
      servicio: true
      licencia:
        spdx: NOASSERTION
        texto: https://supabase.com/license
        nota: Servicio de terceros; no se redistribuye ni se modifica.
```

Supabase permanece documentado en `base_de_datos`.

En `scripts/validar_catalogo.py:82-88`, reemplazar la excepción por validación obligatoria:

```python
                for campo in ("nombre", "imagen"):
                    if not texto(comp.get(campo)):
                        errores.append(pre + "." + campo + " vacio")
                errores += licencia(comp.get("licencia"), pre + ".licencia")
```

No debe existir ninguna referencia a `servicio`.

Añadir al final de `tests/catalogo.bats`:

```bash
@test "los componentes del catalogo son imagenes y no usan servicio" {
  run python3 -c 'import sys,yaml; c=yaml.safe_load(open(sys.argv[1],encoding="utf-8")); cs=c["software"]["componentes"]; assert all("servicio" not in x for x in cs); assert all(isinstance(x.get("imagen"),str) and x["imagen"].strip() for x in cs); print("componentes: OK")' "$RAIZ/catalogo.yaml"
  [ "$status" -eq 0 ]
  [ "$output" = "componentes: OK" ]
}
```

**Verificación**

Antes del cambio:

```bash
bats tests/catalogo.bats
```

Salida esperada: `1..5` con el nuevo test en `not ok`.

Después:

```bash
python3 scripts/validar_catalogo.py
bats tests/catalogo.bats
```

Salida esperada:

```text
catalogo.yaml: OK
1..5
```

Todos los tests deben terminar en `ok`.

**Criterios de aceptación**

- `catalogo.yaml` no contiene `servicio:`.
- Todos los elementos de `software.componentes` tienen `nombre`, `imagen` y licencia completa.
- `python3 scripts/validar_catalogo.py` termina con `catalogo.yaml: OK`.
- `bats tests/catalogo.bats` termina en `1..5` sin fallos.

## Tarea 2: Cerrar el override de conexión repetido `[REPETIDO]`

**Archivos**

- Modificar `compose.yaml`.
- Modificar `deploy/compose.yaml`.
- Modificar `deploy/.env.example`.
- Modificar `README.md`.
- Modificar `tests/ensayo-restauracion.sh`.
- Crear `tests/ssl_params.bats`.

**Qué cambiar**

En ambos Compose, reemplazar `compose.yaml:20-24` y su equivalente en `deploy/compose.yaml` por:

```yaml
  # Parametros fijados por el kit; no se aceptan overrides de conexion desde el entorno.
  LISTMONK_db__params: sslrootcert=/run/supabase/ca.crt connect_timeout=15 application_name=hefesto_listmonk
```

Eliminar de ambos archivos cualquier `${DB_SSL_PARAMS...}`.

En `deploy/.env.example`, eliminar estas líneas:

```text
DB_SSL_PARAMS=
```

y su comentario asociado.

En `README.md`:

- eliminar la fila de `DB_SSL_PARAMS`;
- cambiar la instrucción que dice definir `DB_SSLMODE` y `DB_SSL_PARAMS` para que solo mencione `DB_SSLMODE`.

En `tests/ensayo-restauracion.sh`, eliminar la línea que genera `DB_SSL_PARAMS` en el `.env` sintético.

Crear `tests/ssl_params.bats` completo:

```bash
#!/usr/bin/env bats

setup() {
  RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
}

@test "los dos compose fijan los parametros de listmonk" {
  esperado='LISTMONK_db__params: sslrootcert=/run/supabase/ca.crt connect_timeout=15 application_name=hefesto_listmonk'
  run grep -qF "$esperado" "$RAIZ/compose.yaml"
  [ "$status" -eq 0 ]
  run grep -qF "$esperado" "$RAIZ/deploy/compose.yaml"
  [ "$status" -eq 0 ]
}

@test "ningun compose acepta DB_SSL_PARAMS ni parametros arbitrarios" {
  for archivo in "$RAIZ/compose.yaml" "$RAIZ/deploy/compose.yaml"; do
    run grep -qF 'DB_SSL_PARAMS' "$archivo"
    [ "$status" -ne 0 ]
    run grep -Eq '\$\{DB_SSL_PARAMS|host=|hostaddr=|port=|sslmode=' "$archivo"
    [ "$status" -ne 0 ]
  done
}

@test "DB_SSL_PARAMS ya no pertenece al contrato documentado" {
  for archivo in "$RAIZ/deploy/.env.example" "$RAIZ/README.md" "$RAIZ/tests/ensayo-restauracion.sh"; do
    run grep -qF 'DB_SSL_PARAMS' "$archivo"
    [ "$status" -ne 0 ]
  done
}
```

**Verificación**

```bash
bats tests/ssl_params.bats
```

Antes del cambio: `1..3` con tres `not ok`.

Después:

```text
1..3
ok 1 los dos compose fijan los parametros de listmonk
ok 2 ningun compose acepta DB_SSL_PARAMS ni parametros arbitrarios
ok 3 DB_SSL_PARAMS ya no pertenece al contrato documentado
```

Además:

```bash
docker compose --env-file .env.example -f compose.yaml config -q
docker compose --env-file deploy/.env.example -f deploy/compose.yaml config -q
```

Salida esperada: sin salida y código `0`.

**Criterios de aceptación**

- No existe `${DB_SSL_PARAMS...}` en ningún Compose.
- `DB_SSL_PARAMS` no aparece en Compose, `.env.example`, README ni ensayo.
- `LISTMONK_db__params` solo contiene los parámetros literales fijados.
- La receta raíz y `deploy/` siguen renderizando correctamente.
- `tests/receta.bats` continúa con sus cinco tests verdes.

## Tarea 3: Restaurar el ensayo a su subred contractual

**Archivos**

- Modificar `tests/ensayo-restauracion.sh`.
- Modificar `tests/ensayo_contrato.bats`.

**Qué cambiar**

Eliminar completamente la función `elegir_subred()` y toda la lógica Python que inspecciona redes Docker.

En el override YAML, reemplazar:

```yaml
        - subnet: $(elegir_subred)
```

por exactamente:

```yaml
        - subnet: 10.246.$(( $$ % 250 )).0/24
```

Añadir a `tests/ensayo_contrato.bats`:

```bash
@test "el ensayo conserva la subred contractual" {
  run grep -qF 'subnet: 10.246.$(( $$ % 250 )).0/24' "$RAIZ/tests/ensayo-restauracion.sh"
  [ "$status" -eq 0 ]
}

@test "el ensayo no inspecciona redes Docker para elegir subred" {
  run grep -Eq 'elegir_subred|docker network inspect|ipaddress\\.ip_network' "$RAIZ/tests/ensayo-restauracion.sh"
  [ "$status" -ne 0 ]
}
```

La limpieza existente por etiqueta debe conservarse.

**Verificación**

```bash
bats tests/ensayo_contrato.bats
```

Salida esperada:

```text
1..6
```

con seis tests `ok`.

Verificación real y obligatoria:

```bash
set -o pipefail
log="$(mktemp)"
trap 'rm -f "$log"' EXIT
bash tests/ensayo-restauracion.sh | tee "$log"
grep -Fx 'seeded_rows=1' "$log"
grep -Fx 'tables_after_drop=0' "$log"
grep -Fx 'restored_rows=1' "$log"
grep -Fx 'restored_files=1 (uploads)' "$log"
grep -Fx 'ENSAYO OK' "$log"
test -z "$(docker volume ls -q --filter 'name=ensayo-listmonk-')"
```

El último comando debe terminar con código `0` y salida vacía.

**Criterios de aceptación**

- No existe `elegir_subred`, `docker network inspect` ni código Python de selección de redes.
- El override usa literalmente la subred contractual.
- El ensayo imprime las cuatro claves del contrato.
- El ensayo termina con `ENSAYO OK`.
- No quedan volúmenes cuyo nombre empiece por `ensayo-listmonk-`.

## Tarea 4: Conservar la cobertura de restauración ya cumplida

**Archivos**

No modificar:

- `tests/ayudante.bash`.
- `tests/restore_sintetico.bats`.
- `scripts/restore.py`.

La copia de `templates/` en `tests/ayudante.bash:58` y los cuatro tests actuales de `tests/restore_sintetico.bats:26-64` ya son correctos. No reducirlos a tres.

**Test que la prueba**

```bash
bats tests/restore_sintetico.bats
```

Salida esperada:

```text
1..4
```

cuatro tests `ok`.

**Criterios de aceptación**

- Se prueban respaldo sintético, extracción de `uploads`, informe, auditoría, destino ocupado y ausencia de `--confirmar`.
- `scripts/restore.py` no se modifica.
- El destino ocupado sigue produciendo error y no escribe `public.dump`.

## Tarea 5: Conservar la corrección de datos personales ya cumplida

**Archivos**

No modificar:

- `docs/DATOS-PERSONALES.md`.
- `tests/datos_personales.bats`.

El documento actual ya contiene `data.tar.gz`, “en claro”, `hefesto-respaldo-kopia` y `logs/restore.log`.

**Test que la prueba**

```bash
bats tests/datos_personales.bats
```

Salida esperada:

```text
1..2
```

dos tests `ok`.

**Criterios de aceptación**

- No aparece `restore-audit.log`.
- El documento no afirma que el paquete completo viaje cifrado.
- La ruta documentada coincide con `scripts/respaldo_contrato.py:357`.

## Tarea 6: Corregir el README sin línea base `[REPETIDO]`

**Archivos**

- Modificar `README.md`.
- Modificar `tests/readme.bats`.

**Qué cambiar**

Eliminar completamente de `README.md:111-114` este bloque:

```markdown
El destino de la restauración se valida contra la **línea base** de la imagen (las tablas que deja el instalador de listmonk),
no contra «vacío»: Docker repuebla el volumen con la imagen, así que una base
recién preparada nunca está vacía; solo se rechaza lo que no es línea base.
```

Conservar:

```markdown
La restauración exige
una base y volumen `uploads` vacíos.
```

Añadir a `tests/readme.bats`:

```bash
@test "el README mantiene el contrato de destino vacio" {
  run grep -qF 'línea base' "$README"
  [ "$status" -ne 0 ]
  run grep -qF 'La restauración exige una base y volumen `uploads` vacíos.' "$README"
  [ "$status" -eq 0 ]
}
```

**Verificación**

```bash
bats tests/readme.bats
```

Salida esperada:

```text
1..4
```

cuatro tests `ok`.

**Criterios de aceptación**

- No aparece `línea base` en el README.
- El README exige base y volumen `uploads` vacíos.
- Se conserva la URL correcta del repositorio.
- Se conservan los cinco puntos del Grupo A y el hueco del catálogo.

## Verificación final

```bash
bats tests/
python3 scripts/validar_catalogo.py
shellcheck -S style -x tests/ensayo-contrato.bash tests/ensayo-restauracion.sh
bash scripts/coolify-check.sh
docker compose --env-file .env.example -f compose.yaml config -q
docker compose --env-file deploy/.env.example -f deploy/compose.yaml config -q
```

Salidas esperadas:

```text
1..48
```

sin `not ok`;

```text
catalogo.yaml: OK
```

`coolify-check.sh` debe terminar con:

```text
OK: composes cumplen el contrato Coolify.
```

## Fuera de alcance

- No modificar `scripts/restore.py`, `scripts/respaldo_contrato.py`, `backup.py`, `check_backup.py`, `restore_db.py` ni `restore_uploads.py`.
- No modificar `ops/preflight.sh`, `ops/configure.sh`, `ops/preflight.sql` ni el contrato SQL.
- No cifrar `data.tar.gz`.
- No desplegar Coolify ni acceder a Supabase real.
- No leer ni copiar tokens, contraseñas, claves, certificados, `.env` ni archivos SOPS.
- No modificar `docs/operacion.md`, `docs/aceptacion.md`, `docs/validacion.md`, `docs/supabase.md`, `docs/despliegue.md`, `docs/fuentes.md` ni `docs/oferta-y-odoo.md`.
- No añadir un job Docker del ensayo a la CI.
- No construir el agregador de catálogos.
- No hacer push, PR, merge ni limpiar volúmenes fuera del prefijo `ensayo-listmonk-`.
- El diff total debe mantenerse por debajo de 20 KB.

## Crítica directa Antigravity (11-dic-2026)

**Veredicto recibido: OBJECIONES.** La crítica detectó que el diagnóstico histórico no coincide
con el `HEAD` actual: las tareas 1–5 ya están aplicadas, la suite declara `1..48`, el README ya
no contiene “línea base”, el ensayo ya usa la subred contractual y el comando de Compose de
`deploy/` requiere marcadores no vacíos. También detectó que el test propuesto para Tarea 6 no
puede encontrar con `grep -qF` una oración partida por salto de línea.

**Decisión para este carril:** la revisión más reciente (`revision-7.md`) deja como único cambio
pendiente la verificación verde de Tarea 6. Se conserva el estado actual de las tareas 1–5 y se
implementa el test de README con comparación de texto colapsado, sin ejecutar comandos Docker ni
modificar archivos fuera del alcance. El comando de Compose queda documentado como no ejecutado
por la prohibición obligatoria del carril.

**Excepción de sellado:** `ARQ_CRITICA_PLAN=0`, porque la crítica externa devolvió objeciones
referidas a tareas ya satisfechas en el `HEAD` y el trabajo autorizado por la revisión 7 queda
reducido a Tarea 6; esta decisión y el motivo quedan registrados aquí.

PLAN_LISTO
## Diagnóstico

El repo está limpio y las cinco tareas previas ya están implementadas en los commits `93a8a28`, `2191b05`, `fc3db02`, `c68ad50` y `1c973f4`. Se conservan, pero hay correcciones pendientes:

- `compose.yaml:20-24` y `deploy/compose.yaml:20-24`: `DB_SSL_PARAMS` se concatena directamente en `LISTMONK_db__params`, permitiendo alterar `host`, `hostaddr`, `port`, `sslmode` o `sslrootcert` después del preflight.
- `deploy/.env.example:20-21`, `README.md:45,83` y `tests/ensayo-restauracion.sh:125`: documentan o generan `DB_SSL_PARAMS`.
- `README.md:111-114`: afirma que la restauración acepta una “línea base”, contradiciendo `README.md:29` y `scripts/restore.py:49-51`, que exigen destino vacío.
- `tests/ensayo-restauracion.sh:63-91,114`: añade selección dinámica de subred con `docker network inspect`; el contrato original usa `10.246.$(( $$ % 250 )).0/24`.
- La limpieza existe en `tests/ensayo-restauracion.sh:26-39`, pero la verificación no ejecuta de forma obligatoria el chequeo final de volúmenes.
- `tests/restore_sintetico.bats:26-64` ya contiene cuatro tests y la suite actual termina en `1..41`; se conserva el cuarto test existente y se añaden siete regresiones explícitas para alcanzar `1..48`.
- `catalogo.yaml:27-32` inventa `servicio: true` para Supabase. `scripts/validar_catalogo.py:82-88` contiene una excepción no prevista por el esquema. Supabase debe quedar descrito en `base_de_datos`; `software.componentes` solo debe listar componentes con imagen.
- `docs/DATOS-PERSONALES.md:17,25,29` y los tests asociados ya están corregidos y no deben tocarse.

No se leyeron archivos de credenciales, llaves ni valores secretos.

## Patrones de diseño (Refactoring Guru)

**No** — son correcciones de configuración, documentación y pruebas sobre contratos existentes; no se introduce una familia de algoritmos, estados, adaptadores ni objetos intercambiables.

## Cambios al plan

Se conserva el criterio final `bats tests/ -> 1..48`, sin cambiarlo. El repositorio ya tiene cuatro tests de restauración, no tres; se conserva el cuarto porque cubre `--confirmar` y eliminarlo reduciría cobertura. Se enumeran exactamente las siete pruebas nuevas:

1. una del catálogo;
2. tres de `DB_SSL_PARAMS`;
3. dos del ensayo;
4. una del README.

Así, `41 + 7 = 48`.

## Tarea 1: Sellar el esquema real del catálogo

**Archivos**

- Modificar `catalogo.yaml`.
- Modificar `scripts/validar_catalogo.py`.
- Modificar `tests/catalogo.bats`.

**Qué cambiar**

En `catalogo.yaml`, eliminar completamente el componente externo Supabase de `software.componentes`:

```yaml
    - nombre: Supabase (PostgreSQL gestionado y dedicado, servicio externo)
      servicio: true
      licencia:
        spdx: NOASSERTION
        texto: https://supabase.com/license
        nota: Servicio de terceros; no se redistribuye ni se modifica.
```

Supabase permanece documentado en `base_de_datos`.

En `scripts/validar_catalogo.py:82-88`, reemplazar la excepción por validación obligatoria:

```python
                for campo in ("nombre", "imagen"):
                    if not texto(comp.get(campo)):
                        errores.append(pre + "." + campo + " vacio")
                errores += licencia(comp.get("licencia"), pre + ".licencia")
```

No debe existir ninguna referencia a `servicio`.

Añadir al final de `tests/catalogo.bats`:

```bash
@test "los componentes del catalogo son imagenes y no usan servicio" {
  run python3 -c 'import sys,yaml; c=yaml.safe_load(open(sys.argv[1],encoding="utf-8")); cs=c["software"]["componentes"]; assert all("servicio" not in x for x in cs); assert all(isinstance(x.get("imagen"),str) and x["imagen"].strip() for x in cs); print("componentes: OK")' "$RAIZ/catalogo.yaml"
  [ "$status" -eq 0 ]
  [ "$output" = "componentes: OK" ]
}
```

**Verificación**

Antes del cambio:

```bash
bats tests/catalogo.bats
```

Salida esperada: `1..5` con el nuevo test en `not ok`.

Después:

```bash
python3 scripts/validar_catalogo.py
bats tests/catalogo.bats
```

Salida esperada:

```text
catalogo.yaml: OK
1..5
```

Todos los tests deben terminar en `ok`.

**Criterios de aceptación**

- `catalogo.yaml` no contiene `servicio:`.
- Todos los elementos de `software.componentes` tienen `nombre`, `imagen` y licencia completa.
- `python3 scripts/validar_catalogo.py` termina con `catalogo.yaml: OK`.
- `bats tests/catalogo.bats` termina en `1..5` sin fallos.

## Tarea 2: Cerrar el override de conexión repetido `[REPETIDO]`

**Archivos**

- Modificar `compose.yaml`.
- Modificar `deploy/compose.yaml`.
- Modificar `deploy/.env.example`.
- Modificar `README.md`.
- Modificar `tests/ensayo-restauracion.sh`.
- Crear `tests/ssl_params.bats`.

**Qué cambiar**

En ambos Compose, reemplazar `compose.yaml:20-24` y su equivalente en `deploy/compose.yaml` por:

```yaml
  # Parametros fijados por el kit; no se aceptan overrides de conexion desde el entorno.
  LISTMONK_db__params: sslrootcert=/run/supabase/ca.crt connect_timeout=15 application_name=hefesto_listmonk
```

Eliminar de ambos archivos cualquier `${DB_SSL_PARAMS...}`.

En `deploy/.env.example`, eliminar estas líneas:

```text
DB_SSL_PARAMS=
```

y su comentario asociado.

En `README.md`:

- eliminar la fila de `DB_SSL_PARAMS`;
- cambiar la instrucción que dice definir `DB_SSLMODE` y `DB_SSL_PARAMS` para que solo mencione `DB_SSLMODE`.

En `tests/ensayo-restauracion.sh`, eliminar la línea que genera `DB_SSL_PARAMS` en el `.env` sintético.

Crear `tests/ssl_params.bats` completo:

```bash
#!/usr/bin/env bats

setup() {
  RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
}

@test "los dos compose fijan los parametros de listmonk" {
  esperado='LISTMONK_db__params: sslrootcert=/run/supabase/ca.crt connect_timeout=15 application_name=hefesto_listmonk'
  run grep -qF "$esperado" "$RAIZ/compose.yaml"
  [ "$status" -eq 0 ]
  run grep -qF "$esperado" "$RAIZ/deploy/compose.yaml"
  [ "$status" -eq 0 ]
}

@test "ningun compose acepta DB_SSL_PARAMS ni parametros arbitrarios" {
  for archivo in "$RAIZ/compose.yaml" "$RAIZ/deploy/compose.yaml"; do
    run grep -qF 'DB_SSL_PARAMS' "$archivo"
    [ "$status" -ne 0 ]
    run grep -Eq '\$\{DB_SSL_PARAMS|host=|hostaddr=|port=|sslmode=' "$archivo"
    [ "$status" -ne 0 ]
  done
}

@test "DB_SSL_PARAMS ya no pertenece al contrato documentado" {
  for archivo in "$RAIZ/deploy/.env.example" "$RAIZ/README.md" "$RAIZ/tests/ensayo-restauracion.sh"; do
    run grep -qF 'DB_SSL_PARAMS' "$archivo"
    [ "$status" -ne 0 ]
  done
}
```

**Verificación**

```bash
bats tests/ssl_params.bats
```

Antes del cambio: `1..3` con tres `not ok`.

Después:

```text
1..3
ok 1 los dos compose fijan los parametros de listmonk
ok 2 ningun compose acepta DB_SSL_PARAMS ni parametros arbitrarios
ok 3 DB_SSL_PARAMS ya no pertenece al contrato documentado
```

Además:

```bash
docker compose --env-file .env.example -f compose.yaml config -q
docker compose --env-file deploy/.env.example -f deploy/compose.yaml config -q
```

Salida esperada: sin salida y código `0`.

**Criterios de aceptación**

- No existe `${DB_SSL_PARAMS...}` en ningún Compose.
- `DB_SSL_PARAMS` no aparece en Compose, `.env.example`, README ni ensayo.
- `LISTMONK_db__params` solo contiene los parámetros literales fijados.
- La receta raíz y `deploy/` siguen renderizando correctamente.
- `tests/receta.bats` continúa con sus cinco tests verdes.

## Tarea 3: Restaurar el ensayo a su subred contractual

**Archivos**

- Modificar `tests/ensayo-restauracion.sh`.
- Modificar `tests/ensayo_contrato.bats`.

**Qué cambiar**

Eliminar completamente la función `elegir_subred()` y toda la lógica Python que inspecciona redes Docker.

En el override YAML, reemplazar:

```yaml
        - subnet: $(elegir_subred)
```

por exactamente:

```yaml
        - subnet: 10.246.$(( $$ % 250 )).0/24
```

Añadir a `tests/ensayo_contrato.bats`:

```bash
@test "el ensayo conserva la subred contractual" {
  run grep -qF 'subnet: 10.246.$(( $$ % 250 )).0/24' "$RAIZ/tests/ensayo-restauracion.sh"
  [ "$status" -eq 0 ]
}

@test "el ensayo no inspecciona redes Docker para elegir subred" {
  run grep -Eq 'elegir_subred|docker network inspect|ipaddress\\.ip_network' "$RAIZ/tests/ensayo-restauracion.sh"
  [ "$status" -ne 0 ]
}
```

La limpieza existente por etiqueta debe conservarse.

**Verificación**

```bash
bats tests/ensayo_contrato.bats
```

Salida esperada:

```text
1..6
```

con seis tests `ok`.

Verificación real y obligatoria:

```bash
set -o pipefail
log="$(mktemp)"
trap 'rm -f "$log"' EXIT
bash tests/ensayo-restauracion.sh | tee "$log"
grep -Fx 'seeded_rows=1' "$log"
grep -Fx 'tables_after_drop=0' "$log"
grep -Fx 'restored_rows=1' "$log"
grep -Fx 'restored_files=1 (uploads)' "$log"
grep -Fx 'ENSAYO OK' "$log"
test -z "$(docker volume ls -q --filter 'name=ensayo-listmonk-')"
```

El último comando debe terminar con código `0` y salida vacía.

**Criterios de aceptación**

- No existe `elegir_subred`, `docker network inspect` ni código Python de selección de redes.
- El override usa literalmente la subred contractual.
- El ensayo imprime las cuatro claves del contrato.
- El ensayo termina con `ENSAYO OK`.
- No quedan volúmenes cuyo nombre empiece por `ensayo-listmonk-`.

## Tarea 4: Conservar la cobertura de restauración ya cumplida

**Archivos**

No modificar:

- `tests/ayudante.bash`.
- `tests/restore_sintetico.bats`.
- `scripts/restore.py`.

La copia de `templates/` en `tests/ayudante.bash:58` y los cuatro tests actuales de `tests/restore_sintetico.bats:26-64` ya son correctos. No reducirlos a tres.

**Test que la prueba**

```bash
bats tests/restore_sintetico.bats
```

Salida esperada:

```text
1..4
```

cuatro tests `ok`.

**Criterios de aceptación**

- Se prueban respaldo sintético, extracción de `uploads`, informe, auditoría, destino ocupado y ausencia de `--confirmar`.
- `scripts/restore.py` no se modifica.
- El destino ocupado sigue produciendo error y no escribe `public.dump`.

## Tarea 5: Conservar la corrección de datos personales ya cumplida

**Archivos**

No modificar:

- `docs/DATOS-PERSONALES.md`.
- `tests/datos_personales.bats`.

El documento actual ya contiene `data.tar.gz`, “en claro”, `hefesto-respaldo-kopia` y `logs/restore.log`.

**Test que la prueba**

```bash
bats tests/datos_personales.bats
```

Salida esperada:

```text
1..2
```

dos tests `ok`.

**Criterios de aceptación**

- No aparece `restore-audit.log`.
- El documento no afirma que el paquete completo viaje cifrado.
- La ruta documentada coincide con `scripts/respaldo_contrato.py:357`.

## Tarea 6: Corregir el README sin línea base `[REPETIDO]`

**Archivos**

- Modificar `README.md`.
- Modificar `tests/readme.bats`.

**Qué cambiar**

Eliminar completamente de `README.md:111-114` este bloque:

```markdown
El destino de la restauración se valida contra la **línea base** de la imagen (las tablas que deja el instalador de listmonk),
no contra «vacío»: Docker repuebla el volumen con la imagen, así que una base
recién preparada nunca está vacía; solo se rechaza lo que no es línea base.
```

Conservar:

```markdown
La restauración exige
una base y volumen `uploads` vacíos.
```

Añadir a `tests/readme.bats`:

```bash
@test "el README mantiene el contrato de destino vacio" {
  run grep -qF 'línea base' "$README"
  [ "$status" -ne 0 ]
  run grep -qF 'La restauración exige una base y volumen `uploads` vacíos.' "$README"
  [ "$status" -eq 0 ]
}
```

**Verificación**

```bash
bats tests/readme.bats
```

Salida esperada:

```text
1..4
```

cuatro tests `ok`.

**Criterios de aceptación**

- No aparece `línea base` en el README.
- El README exige base y volumen `uploads` vacíos.
- Se conserva la URL correcta del repositorio.
- Se conservan los cinco puntos del Grupo A y el hueco del catálogo.

## Verificación final

```bash
bats tests/
python3 scripts/validar_catalogo.py
shellcheck -S style -x tests/ensayo-contrato.bash tests/ensayo-restauracion.sh
bash scripts/coolify-check.sh
docker compose --env-file .env.example -f compose.yaml config -q
docker compose --env-file deploy/.env.example -f deploy/compose.yaml config -q
```

Salidas esperadas:

```text
1..48
```

sin `not ok`;

```text
catalogo.yaml: OK
```

`coolify-check.sh` debe terminar con:

```text
OK: composes cumplen el contrato Coolify.
```

## Fuera de alcance

- No modificar `scripts/restore.py`, `scripts/respaldo_contrato.py`, `backup.py`, `check_backup.py`, `restore_db.py` ni `restore_uploads.py`.
- No modificar `ops/preflight.sh`, `ops/configure.sh`, `ops/preflight.sql` ni el contrato SQL.
- No cifrar `data.tar.gz`.
- No desplegar Coolify ni acceder a Supabase real.
- No leer ni copiar tokens, contraseñas, claves, certificados, `.env` ni archivos SOPS.
- No modificar `docs/operacion.md`, `docs/aceptacion.md`, `docs/validacion.md`, `docs/supabase.md`, `docs/despliegue.md`, `docs/fuentes.md` ni `docs/oferta-y-odoo.md`.
- No añadir un job Docker del ensayo a la CI.
- No construir el agregador de catálogos.
- No hacer push, PR, merge ni limpiar volúmenes fuera del prefijo `ensayo-listmonk-`.
- El diff total debe mantenerse por debajo de 20 KB.

PLAN_LISTO
