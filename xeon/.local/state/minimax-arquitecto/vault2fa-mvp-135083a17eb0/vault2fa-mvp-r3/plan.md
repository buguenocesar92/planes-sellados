# Plan de cierre de `vault2fa-mvp`

## Diagnóstico

- `HEAD` es `d9360a7`. Hay cambios locales actuales en `ops/preflight.sh` y `tests/tls_destino.bats`; no deben revertirse.
- La puerta ya procesa servicios individualmente y compara las listas TLS/DB: `ops/preflight.sh:45-153`; Compose declara ambas listas literalmente: `docker-compose.yml:98-105`.
- La corrección repetida del formato YAML entrecomillado ya está aplicada en `ops/preflight.sh:54-67`, con prueba en `tests/tls_destino.bats:168-193`. La suite dirigida pasa 14/14 y la suite Bats completa 20/20.
- El token admin ya usa archivo temporal 0600, `--env-file` y `trap`: `.github/workflows/desplegar.yml:78-86`. Está cubierto por `tests/test_despliegue.py:61-102`.
- `/v1/privacidad` ya está en `api/openapi.json:301-324`, `API.md:29` y `tests/test_documentacion.py:173-180`.
- No existe `verificar.sh` ni `verificacion.txt` en el repo. La verificación real está definida en `package.json:10-14` y `.github/workflows/ci.yml:64-95`.
- `universal-pattern-detector --with-semgrep . --base ba08721` devuelve `Alcance: diff contra ba087215445a · 0 archivos analizados`: el ejecutable solo admite ciertas extensiones y excluye `tests/`; los cambios del carril son configuración, shell, documentación y tests. `red-team-fuzzer`, en cambio, sí ve los 8 archivos modificados.

## Patrones de diseño (Refactoring Guru)

**No**. Son correcciones locales de parsing, manejo temporal de un archivo y verificación de contrato; no existe una estructura repetida ni un acoplamiento que justifique introducir un patrón.

## Cambios al plan

El criterio original que exigía que `universal-pattern-detector --base ba08721` reportara más de cero archivos es imposible con este diff sin agregar código productivo artificial o modificar una herramienta externa. Se reemplaza por dos comprobaciones honestas:

1. El detector raíz debe demostrar el alcance correcto contra `ba08721`, aunque indique cero archivos analizables.
2. Los dos archivos Python modificados se analizan explícitamente, saltando la exclusión automática de `tests/`.

No cambia ningún criterio funcional de seguridad, despliegue o contrato.

## Tarea 1: Sellar el parser de listas YAML entrecomilladas [REPETIDO]

**Estado:** la corrección ya está en el árbol local; conservarla y no reemplazarla por una implementación distinta.

**Archivos exactos:** `ops/preflight.sh`, `tests/tls_destino.bats`.

**Cambio requerido:** dentro de `declaraciones()`, mantener una rama que procese cualquier elemento de lista y solo emita las cinco claves permitidas:

```awk
/^[[:space:]]+-/ {
  par = $0
  sub(/^[[:space:]]*-[[:space:]]*/, "", par)
  gsub(/[\047"]/, "", par)
  igual = index(par, "=")
  if (igual > 0) {
    clave = substr(par, 1, igual - 1)
    valor = substr(par, igual + 1)
    if (clave == "PGHOST" || clave == "PGSSLMODE" || clave == "PGSSLROOTCERT" \
        || clave == "DB_DESTINO_SERVICIOS" || clave == "TLS_DESTINO_SERVICIOS") {
      print servicio "\t" clave "\t" valor
    }
  }
  next
}
```

Debe aceptar tanto:

```yaml
- PGHOST=destino.example.com
```

como:

```yaml
- "PGHOST=destino.example.com"
```

**Test TDD completo:**

```bash
@test "un destino declarado en forma de lista con comillas tampoco se escapa de la puerta" {
  [ -f "$PREFLIGHT" ]
  COMPOSE_LISTA_COMILLAS="$BATS_TEST_TMPDIR/compose-lista-comillas.yml"

  awk '
    /^      PGHOST: "rclone-mount"$/ {
      print "      - \"PGHOST=destino.example.com\"";
      print "      - \"PGSSLMODE=disable\"";
      saltar = 1; next;
    }
    saltar == 1 && /^      PGSSLMODE:/ { saltar = 2; next }
    saltar == 2 && /^      PGSSLROOTCERT:/ { saltar = 0; next }
    /^  storage-api:/ {
      print "  postgres:";
      print "    image: postgres:16";
      print "    environment:";
      print "      PGHOST: \"rclone-mount\"";
      print "      PGSSLMODE: \"disable\"";
    }
    { print }
  ' "$COMPOSE" > "$COMPOSE_LISTA_COMILLAS"

  run bash "$PREFLIGHT" "$COMPOSE_LISTA_COMILLAS"
  [ "$status" -ne 0 ]
  [[ "$output" == *"no admisible"* ]]
}
```

**Verificación exacta:**

```bash
bats tests/tls_destino.bats
shellcheck -S style -x ops/preflight.sh
```

Salida esperada: `1..14`, todos los casos `ok`, código 0 y ningún aviso de shellcheck.

**Criterios de aceptación:**

- El caso entrecomillado falla antes de la corrección y bloquea después.
- El caso no entrecomillado sigue bloqueando.
- Un servicio sombra anterior no puede ocultar el destino remoto.
- No se modifica `ops/tls_destino.sh`.

## Tarea 2: Mantener el token fuera del argv del proceso

**Estado:** cumplida en `HEAD`; no cambiar la implementación existente.

**Archivos exactos:** `.github/workflows/desplegar.yml`, `tests/test_despliegue.py`.

**Contrato obligatorio en el workflow:**

```bash
token="$(openssl rand -hex 32)"
env_token="$(mktemp)"
chmod 600 "$env_token"
trap 'rm -f "$env_token"' EXIT
printf 'STORAGE_API_ADMIN_TOKEN=%s\n' "$token" > "$env_token"
docker run -d --name api -p 127.0.0.1:8081:8081 \
  --env-file "$env_token" "$IMAGEN" >/dev/null
rm -f "$env_token"
```

No debe existir `-e STORAGE_API_ADMIN_TOKEN` ni `STORAGE_API_ADMIN_TOKEN="$token"`.

**Test TDD completo:**

```python
def test_el_token_admin_no_travela_en_el_argv_de_docker_run(self):
    self.assertNotIn('-e STORAGE_API_ADMIN_TOKEN', self.texto)
    self.assertNotIn('STORAGE_API_ADMIN_TOKEN="$token"', self.texto)
    self.assertIn('--env-file', self.texto)

def test_el_archivo_del_token_se_borra_aunque_el_contenedor_no_arranque(self):
    with tempfile.TemporaryDirectory() as temporal:
        registro = Path(temporal) / 'argv.txt'
        binario = Path(temporal) / 'bin'
        binario.mkdir()
        (binario / 'docker').write_text(
            '#!/bin/sh\nprev=""\nfor a in "$@"; do\n'
            '  if [ "$prev" = "--env-file" ]; then echo "$a" >> ' + str(registro) + '; fi\n'
            '  prev="$a"\ndone\nexit 1\n',
            encoding='utf-8')
        (binario / 'docker').chmod(0o755)
        entorno = dict(os.environ)
        entorno['PATH'] = f'{binario}:{entorno["PATH"]}'
        entorno['IMAGEN'] = 'imagen-de-prueba'
        entorno['GITHUB_STEP_SUMMARY'] = str(Path(temporal) / 'resumen.md')

        subprocess.run(
            ['bash', '-c', self._paso_del_contenedor()],
            env=entorno,
            stdout=subprocess.DEVNULL,
            stderr=subprocess.DEVNULL,
            check=False)

        rutas = registro.read_text(encoding='utf-8').strip().splitlines()
        for ruta in rutas:
            self.assertFalse(os.path.exists(ruta))
```

**Verificación exacta:**

```bash
python3 -m unittest tests.test_despliegue -v
```

Salida esperada: `Ran 8 tests`, `OK`.

**Criterios de aceptación:**

- El token nunca aparece como argumento de `docker run`.
- El archivo temporal se elimina también si `docker run` falla.
- Las comprobaciones 401/503 existentes permanecen intactas.

## Tarea 3: Mantener publicado `/v1/privacidad`

**Estado:** cumplida en `HEAD`; no modificar el comportamiento del endpoint.

**Archivos exactos:** `api/openapi.json`, `API.md`, `tests/test_documentacion.py`.

**Fragmento OpenAPI obligatorio:**

```json
"/v1/privacidad": {
  "get": {
    "summary": "Base legal del sistema y criterio de búsqueda del titular",
    "security": [
      {
        "bearerAuth": []
      }
    ],
    "responses": {
      "200": {
        "description": "Base legal del sistema, finalidad, categorías de datos y criterio de búsqueda del titular"
      },
      "401": { "description": "Token inválido" },
      "403": { "description": "Sin permisos" },
      "503": { "description": "Montaje no disponible" }
    }
  }
}
```

`API.md` debe conservar esta línea:

```markdown
| GET | `/v1/privacidad` | Base legal del sistema, finalidad, categorías de datos y criterio de búsqueda del titular |
```

**Test TDD completo:**

```python
def test_el_contrato_publicado_declara_el_endpoint_de_privacidad(self):
    contrato = json.loads(
        (RAIZ / 'api' / 'openapi.json').read_text(encoding='utf-8')
    )
    self.assertIn('/v1/privacidad', contrato['paths'])
    api_md = (RAIZ / 'API.md').read_text(encoding='utf-8')
    self.assertIn('/v1/privacidad', api_md)
```

**Verificación exacta:**

```bash
python3 -m unittest tests.test_documentacion -v
python3 -m json.tool api/openapi.json >/dev/null
```

Salida esperada: `Ran 15 tests`, `OK`, y código 0 para JSON.

**Criterios de aceptación:**

- La ruta existe en OpenAPI con `GET`, `bearerAuth` y respuestas 200/401/403/503.
- `API.md` la documenta.
- No se alteran las demás rutas.

## Tarea 4: Verificación final y alcance real de los escáneres [REPETIDO]

**Archivos:** ninguno.

**Test completo de alcance:**

```bash
#!/usr/bin/env bash
set -euo pipefail

BASE=ba08721
OUT_UNIVERSAL="$(mktemp)"
OUT_REDTEAM="$(mktemp)"
OUT_FILE1="$(mktemp)"
OUT_FILE2="$(mktemp)"

trap 'rm -f "$OUT_UNIVERSAL" "$OUT_REDTEAM" "$OUT_FILE1" "$OUT_FILE2"' EXIT

universal-pattern-detector --with-semgrep . --base "$BASE" \
  >"$OUT_UNIVERSAL" 2>&1

grep -Eq '^Alcance:  diff contra ba08721[0-9a-f]* · 0 archivos analizados · ' \
  "$OUT_UNIVERSAL"
grep -Eq '^Hallazgos: 0 ALTO, 0 MEDIO, 0 BAJO$' "$OUT_UNIVERSAL"

universal-pattern-detector --with-semgrep tests/test_despliegue.py \
  >"$OUT_FILE1" 2>&1
grep -Eq '^Alcance:  archivo · 1 archivos analizados · ' "$OUT_FILE1"
grep -Eq '^Hallazgos: 0 ALTO, 0 MEDIO, 0 BAJO$' "$OUT_FILE1"

universal-pattern-detector --with-semgrep tests/test_documentacion.py \
  >"$OUT_FILE2" 2>&1
grep -Eq '^Alcance:  archivo · 1 archivos analizados · ' "$OUT_FILE2"
grep -Eq '^Hallazgos: 0 ALTO, 0 MEDIO, 0 BAJO$' "$OUT_FILE2"

red-team-fuzzer . --base "$BASE" >"$OUT_REDTEAM" 2>&1
grep -Eq '^Alcance:  diff contra ba08721[0-9a-f]* · 8 archivos analizados$' \
  "$OUT_REDTEAM"
grep -Eq '^Hallazgos: 0 ALTO, 0 MEDIO$' "$OUT_REDTEAM"
```

**Verificación final exacta, después de integrar los cambios previstos:**

```bash
python3 -m unittest discover -s tests -p 'test_*.py' &&
bats tests &&
npm run --silent lint:shell &&
bash scripts/check-secrets.sh &&
gitleaks detect --source . --redact --no-banner &&
bash scripts/check-scanner-scope.sh &&
test -z "$(git status --porcelain -- . ':!.superpowers')"
```

Salida esperada:

- Python: `Ran 96 tests`, `OK`.
- Bats: `1..20`, todos `ok`.
- shellcheck y `check-secrets.sh`: código 0.
- gitleaks: `no leaks found`.
- Los dos escáneres: cero hallazgos altos/medios.
- `git status`: vacío.

**Criterios de aceptación:**

- Nunca se usa `--todo` para sustituir el alcance contra `ba08721`.
- La salida del detector no se falsifica: se conserva el `0 archivos` del escaneo raíz y se analizan explícitamente los dos Python modificados.
- No se imprimen valores de secretos; gitleaks debe ejecutarse siempre con `--redact`.
- El árbol queda limpio después de integrar los cambios intencionados.

## Fuera de alcance

- No leer, modificar ni restaurar `.env`, llaves, certificados, `auth.json`, archivos SOPS ni credenciales.
- No tocar `ops/tls_destino.sh`, la CA del destino ni el diseño TLS del stack.
- No reimplementar TOTP ni cambiar Authelia.
- No ampliar scopes de OneDrive ni modificar tokens existentes.
- No cambiar endpoints de almacenamiento ni el comportamiento de `api/server.py`.
- No modificar ni instalar `universal-pattern-detector` o `red-team-fuzzer`.
- No agregar código productivo artificial solo para aumentar el contador de archivos analizados.
- No crear `verificar.sh` ni `verificacion.txt`; no existen en este repo.
- No revertir los cambios locales actuales de `ops/preflight.sh` y `tests/tls_destino.bats`.

PLAN_LISTO
# Plan de cierre de `vault2fa-mvp`

## Diagnóstico

- `HEAD` es `d9360a7`. Hay cambios locales actuales en `ops/preflight.sh` y `tests/tls_destino.bats`; no deben revertirse.
- La puerta ya procesa servicios individualmente y compara las listas TLS/DB: `ops/preflight.sh:45-153`; Compose declara ambas listas literalmente: `docker-compose.yml:98-105`.
- La corrección repetida del formato YAML entrecomillado ya está aplicada en `ops/preflight.sh:54-67`, con prueba en `tests/tls_destino.bats:168-193`. La suite dirigida pasa 14/14 y la suite Bats completa 20/20.
- El token admin ya usa archivo temporal 0600, `--env-file` y `trap`: `.github/workflows/desplegar.yml:78-86`. Está cubierto por `tests/test_despliegue.py:61-102`.
- `/v1/privacidad` ya está en `api/openapi.json:301-324`, `API.md:29` y `tests/test_documentacion.py:173-180`.
- No existe `verificar.sh` ni `verificacion.txt` en el repo. La verificación real está definida en `package.json:10-14` y `.github/workflows/ci.yml:64-95`.
- `universal-pattern-detector --with-semgrep . --base ba08721` devuelve `Alcance: diff contra ba087215445a · 0 archivos analizados`: el ejecutable solo admite ciertas extensiones y excluye `tests/`; los cambios del carril son configuración, shell, documentación y tests. `red-team-fuzzer`, en cambio, sí ve los 8 archivos modificados.

## Patrones de diseño (Refactoring Guru)

**No**. Son correcciones locales de parsing, manejo temporal de un archivo y verificación de contrato; no existe una estructura repetida ni un acoplamiento que justifique introducir un patrón.

## Cambios al plan

El criterio original que exigía que `universal-pattern-detector --base ba08721` reportara más de cero archivos es imposible con este diff sin agregar código productivo artificial o modificar una herramienta externa. Se reemplaza por dos comprobaciones honestas:

1. El detector raíz debe demostrar el alcance correcto contra `ba08721`, aunque indique cero archivos analizables.
2. Los dos archivos Python modificados se analizan explícitamente, saltando la exclusión automática de `tests/`.

No cambia ningún criterio funcional de seguridad, despliegue o contrato.

## Tarea 1: Sellar el parser de listas YAML entrecomilladas [REPETIDO]

**Estado:** la corrección ya está en el árbol local; conservarla y no reemplazarla por una implementación distinta.

**Archivos exactos:** `ops/preflight.sh`, `tests/tls_destino.bats`.

**Cambio requerido:** dentro de `declaraciones()`, mantener una rama que procese cualquier elemento de lista y solo emita las cinco claves permitidas:

```awk
/^[[:space:]]+-/ {
  par = $0
  sub(/^[[:space:]]*-[[:space:]]*/, "", par)
  gsub(/[\047"]/, "", par)
  igual = index(par, "=")
  if (igual > 0) {
    clave = substr(par, 1, igual - 1)
    valor = substr(par, igual + 1)
    if (clave == "PGHOST" || clave == "PGSSLMODE" || clave == "PGSSLROOTCERT" \
        || clave == "DB_DESTINO_SERVICIOS" || clave == "TLS_DESTINO_SERVICIOS") {
      print servicio "\t" clave "\t" valor
    }
  }
  next
}
```

Debe aceptar tanto:

```yaml
- PGHOST=destino.example.com
```

como:

```yaml
- "PGHOST=destino.example.com"
```

**Test TDD completo:**

```bash
@test "un destino declarado en forma de lista con comillas tampoco se escapa de la puerta" {
  [ -f "$PREFLIGHT" ]
  COMPOSE_LISTA_COMILLAS="$BATS_TEST_TMPDIR/compose-lista-comillas.yml"

  awk '
    /^      PGHOST: "rclone-mount"$/ {
      print "      - \"PGHOST=destino.example.com\"";
      print "      - \"PGSSLMODE=disable\"";
      saltar = 1; next;
    }
    saltar == 1 && /^      PGSSLMODE:/ { saltar = 2; next }
    saltar == 2 && /^      PGSSLROOTCERT:/ { saltar = 0; next }
    /^  storage-api:/ {
      print "  postgres:";
      print "    image: postgres:16";
      print "    environment:";
      print "      PGHOST: \"rclone-mount\"";
      print "      PGSSLMODE: \"disable\"";
    }
    { print }
  ' "$COMPOSE" > "$COMPOSE_LISTA_COMILLAS"

  run bash "$PREFLIGHT" "$COMPOSE_LISTA_COMILLAS"
  [ "$status" -ne 0 ]
  [[ "$output" == *"no admisible"* ]]
}
```

**Verificación exacta:**

```bash
bats tests/tls_destino.bats
shellcheck -S style -x ops/preflight.sh
```

Salida esperada: `1..14`, todos los casos `ok`, código 0 y ningún aviso de shellcheck.

**Criterios de aceptación:**

- El caso entrecomillado falla antes de la corrección y bloquea después.
- El caso no entrecomillado sigue bloqueando.
- Un servicio sombra anterior no puede ocultar el destino remoto.
- No se modifica `ops/tls_destino.sh`.

## Tarea 2: Mantener el token fuera del argv del proceso

**Estado:** cumplida en `HEAD`; no cambiar la implementación existente.

**Archivos exactos:** `.github/workflows/desplegar.yml`, `tests/test_despliegue.py`.

**Contrato obligatorio en el workflow:**

```bash
token="$(openssl rand -hex 32)"
env_token="$(mktemp)"
chmod 600 "$env_token"
trap 'rm -f "$env_token"' EXIT
printf 'STORAGE_API_ADMIN_TOKEN=%s\n' "$token" > "$env_token"
docker run -d --name api -p 127.0.0.1:8081:8081 \
  --env-file "$env_token" "$IMAGEN" >/dev/null
rm -f "$env_token"
```

No debe existir `-e STORAGE_API_ADMIN_TOKEN` ni `STORAGE_API_ADMIN_TOKEN="$token"`.

**Test TDD completo:**

```python
def test_el_token_admin_no_travela_en_el_argv_de_docker_run(self):
    self.assertNotIn('-e STORAGE_API_ADMIN_TOKEN', self.texto)
    self.assertNotIn('STORAGE_API_ADMIN_TOKEN="$token"', self.texto)
    self.assertIn('--env-file', self.texto)

def test_el_archivo_del_token_se_borra_aunque_el_contenedor_no_arranque(self):
    with tempfile.TemporaryDirectory() as temporal:
        registro = Path(temporal) / 'argv.txt'
        binario = Path(temporal) / 'bin'
        binario.mkdir()
        (binario / 'docker').write_text(
            '#!/bin/sh\nprev=""\nfor a in "$@"; do\n'
            '  if [ "$prev" = "--env-file" ]; then echo "$a" >> ' + str(registro) + '; fi\n'
            '  prev="$a"\ndone\nexit 1\n',
            encoding='utf-8')
        (binario / 'docker').chmod(0o755)
        entorno = dict(os.environ)
        entorno['PATH'] = f'{binario}:{entorno["PATH"]}'
        entorno['IMAGEN'] = 'imagen-de-prueba'
        entorno['GITHUB_STEP_SUMMARY'] = str(Path(temporal) / 'resumen.md')

        subprocess.run(
            ['bash', '-c', self._paso_del_contenedor()],
            env=entorno,
            stdout=subprocess.DEVNULL,
            stderr=subprocess.DEVNULL,
            check=False)

        rutas = registro.read_text(encoding='utf-8').strip().splitlines()
        for ruta in rutas:
            self.assertFalse(os.path.exists(ruta))
```

**Verificación exacta:**

```bash
python3 -m unittest tests.test_despliegue -v
```

Salida esperada: `Ran 8 tests`, `OK`.

**Criterios de aceptación:**

- El token nunca aparece como argumento de `docker run`.
- El archivo temporal se elimina también si `docker run` falla.
- Las comprobaciones 401/503 existentes permanecen intactas.

## Tarea 3: Mantener publicado `/v1/privacidad`

**Estado:** cumplida en `HEAD`; no modificar el comportamiento del endpoint.

**Archivos exactos:** `api/openapi.json`, `API.md`, `tests/test_documentacion.py`.

**Fragmento OpenAPI obligatorio:**

```json
"/v1/privacidad": {
  "get": {
    "summary": "Base legal del sistema y criterio de búsqueda del titular",
    "security": [
      {
        "bearerAuth": []
      }
    ],
    "responses": {
      "200": {
        "description": "Base legal del sistema, finalidad, categorías de datos y criterio de búsqueda del titular"
      },
      "401": { "description": "Token inválido" },
      "403": { "description": "Sin permisos" },
      "503": { "description": "Montaje no disponible" }
    }
  }
}
```

`API.md` debe conservar esta línea:

```markdown
| GET | `/v1/privacidad` | Base legal del sistema, finalidad, categorías de datos y criterio de búsqueda del titular |
```

**Test TDD completo:**

```python
def test_el_contrato_publicado_declara_el_endpoint_de_privacidad(self):
    contrato = json.loads(
        (RAIZ / 'api' / 'openapi.json').read_text(encoding='utf-8')
    )
    self.assertIn('/v1/privacidad', contrato['paths'])
    api_md = (RAIZ / 'API.md').read_text(encoding='utf-8')
    self.assertIn('/v1/privacidad', api_md)
```

**Verificación exacta:**

```bash
python3 -m unittest tests.test_documentacion -v
python3 -m json.tool api/openapi.json >/dev/null
```

Salida esperada: `Ran 15 tests`, `OK`, y código 0 para JSON.

**Criterios de aceptación:**

- La ruta existe en OpenAPI con `GET`, `bearerAuth` y respuestas 200/401/403/503.
- `API.md` la documenta.
- No se alteran las demás rutas.

## Tarea 4: Verificación final y alcance real de los escáneres [REPETIDO]

**Archivos:** ninguno.

**Test completo de alcance:**

```bash
#!/usr/bin/env bash
set -euo pipefail

BASE=ba08721
OUT_UNIVERSAL="$(mktemp)"
OUT_REDTEAM="$(mktemp)"
OUT_FILE1="$(mktemp)"
OUT_FILE2="$(mktemp)"

trap 'rm -f "$OUT_UNIVERSAL" "$OUT_REDTEAM" "$OUT_FILE1" "$OUT_FILE2"' EXIT

universal-pattern-detector --with-semgrep . --base "$BASE" \
  >"$OUT_UNIVERSAL" 2>&1

grep -Eq '^Alcance:  diff contra ba08721[0-9a-f]* · 0 archivos analizados · ' \
  "$OUT_UNIVERSAL"
grep -Eq '^Hallazgos: 0 ALTO, 0 MEDIO, 0 BAJO$' "$OUT_UNIVERSAL"

universal-pattern-detector --with-semgrep tests/test_despliegue.py \
  >"$OUT_FILE1" 2>&1
grep -Eq '^Alcance:  archivo · 1 archivos analizados · ' "$OUT_FILE1"
grep -Eq '^Hallazgos: 0 ALTO, 0 MEDIO, 0 BAJO$' "$OUT_FILE1"

universal-pattern-detector --with-semgrep tests/test_documentacion.py \
  >"$OUT_FILE2" 2>&1
grep -Eq '^Alcance:  archivo · 1 archivos analizados · ' "$OUT_FILE2"
grep -Eq '^Hallazgos: 0 ALTO, 0 MEDIO, 0 BAJO$' "$OUT_FILE2"

red-team-fuzzer . --base "$BASE" >"$OUT_REDTEAM" 2>&1
grep -Eq '^Alcance:  diff contra ba08721[0-9a-f]* · 8 archivos analizados$' \
  "$OUT_REDTEAM"
grep -Eq '^Hallazgos: 0 ALTO, 0 MEDIO$' "$OUT_REDTEAM"
```

**Verificación final exacta, después de integrar los cambios previstos:**

```bash
python3 -m unittest discover -s tests -p 'test_*.py' &&
bats tests &&
npm run --silent lint:shell &&
bash scripts/check-secrets.sh &&
gitleaks detect --source . --redact --no-banner &&
bash scripts/check-scanner-scope.sh &&
test -z "$(git status --porcelain -- . ':!.superpowers')"
```

Salida esperada:

- Python: `Ran 96 tests`, `OK`.
- Bats: `1..20`, todos `ok`.
- shellcheck y `check-secrets.sh`: código 0.
- gitleaks: `no leaks found`.
- Los dos escáneres: cero hallazgos altos/medios.
- `git status`: vacío.

**Criterios de aceptación:**

- Nunca se usa `--todo` para sustituir el alcance contra `ba08721`.
- La salida del detector no se falsifica: se conserva el `0 archivos` del escaneo raíz y se analizan explícitamente los dos Python modificados.
- No se imprimen valores de secretos; gitleaks debe ejecutarse siempre con `--redact`.
- El árbol queda limpio después de integrar los cambios intencionados.

## Fuera de alcance

- No leer, modificar ni restaurar `.env`, llaves, certificados, `auth.json`, archivos SOPS ni credenciales.
- No tocar `ops/tls_destino.sh`, la CA del destino ni el diseño TLS del stack.
- No reimplementar TOTP ni cambiar Authelia.
- No ampliar scopes de OneDrive ni modificar tokens existentes.
- No cambiar endpoints de almacenamiento ni el comportamiento de `api/server.py`.
- No modificar ni instalar `universal-pattern-detector` o `red-team-fuzzer`.
- No agregar código productivo artificial solo para aumentar el contador de archivos analizados.
- No crear `verificar.sh` ni `verificacion.txt`; no existen en este repo.
- No revertir los cambios locales actuales de `ops/preflight.sh` y `tests/tls_destino.bats`.

PLAN_LISTO
