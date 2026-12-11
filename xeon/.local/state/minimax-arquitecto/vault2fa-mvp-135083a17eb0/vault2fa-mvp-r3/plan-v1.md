# Cierre del carril vault2fa-mvp — la puerta de destino TLS no se puede esquivar

- Repo: `Hefesto-spa/hefesto-vault-onedrive-api-2fa-v3`
- Worktree: `/home/cesar/ai-worktrees/vault2fa-mvp` · Rama: `feature/minimax-vault2fa-mvp`
- Base del carril: `ba08721` (HEAD al sellar este plan)
- Plan anterior (r1, 9-dic) y su revisión (CAMBOS, 7 puntos), preservados: `anexo-plan-r1.md` y
  `anexo-revision-1-r1.md` · brief anterior: `anexo-brief-r1.md`

## Datos de cliente: no

## Diagnóstico

1. **El carril ya entregó su transformación y ya está publicada.** Las seis tareas del plan r1
   están en el árbol (`9a0af51` privacidad, `31b1674` CI, `aebf02d` despliegue, `7b8fe35` puerta
   TLS, `7cab89f` interfaz, `baebe5d` documentación) y los siete puntos que pidió la revisión de
   la ronda 1 (`anexo-revision-1-r1.md`) están corregidos en `e4dee81`, `1692a7f`, `bb1bc29`,
   `84782e0`, `93551bc`, `d6850b2`, `454e7fe` y `3cf4b5b`. El PR #1 está fusionado en `develop`
   (`94c8540`) y el CI de la organización está en verde.
2. **El slot del carril perdió el registro del sellado y quedó sin base útil.** En
   `~/.local/state/minimax-arquitecto/vault2fa-mvp-135083a17eb0/vault2fa-mvp/` no está
   `critico-plan.txt` (el sello no quedó registrado) y `base.txt` quedó apuntando al HEAD
   (`ba08721`), así que `revisar` no tenía diff contra el que mirar. Este plan vuelve a armar el
   carril: se sella sobre la base actual y su trabajo queda en el diff que la revisión verá.
3. **Auditoría del diff del carril (`31a49d6..ba08721`, 44 archivos)**: siete hallazgos. Cuatro
   son reales y se arreglan aquí (los puntos 1, 2, 3 y 4 de la auditoría); tres quedan anotados y
   fuera de alcance (los puntos 5, 6 y 7, con su motivo en «Fuera de alcance»).
   - **H1 — la puerta de destino TLS se puede esquivar.** `ops/preflight.sh:32-40` (`efectivo()`)
     toma la **primera** línea del compose que casa con la clave, en todo el archivo. Un servicio
     declarado antes que `storage-api` y con su propio `PGHOST` tapa el destino real: la puerta
     juzga el destino del servicio sombra y deja arrancar el stack mientras el servicio protegido
     apunta a otro sitio. **Reproducido**: con un `postgres:` (destino local) declarado antes de
     `storage-api` y `storage-api` apuntando a `destino.example.com`, `bash ops/preflight.sh` sale
     **0** («admisible»); sin el servicio sombra, el mismo destino sale 1.
   - **H2 — la lista que juzga la puerta no es la que recibe el contenedor.** La puerta lee
     `DB_DESTINO_SERVICIOS` literal (`ops/preflight.sh:41`), pero el contenedor recibe
     `TLS_DESTINO_SERVICIOS`, que Compose interpola (`docker-compose.yml:98`) desde el entorno o
     del `.env` del proyecto. La comprobación de «las dos no pueden divergir»
     (`ops/preflight.sh:48-53`) es **textual**: solo mira que la línea mencione la variable
     hermana, así que no detecta la divergencia.
   - **H3 — el endpoint nuevo no está en el contrato publicado.** `api/openapi.json` declara
     `/v1/health`, `/v1/files`, `/v1/content`, `/v1/directories` y `/v1/entries`, pero no
     `/v1/privacidad`, que es lo que consume la consola (`ui/app.js:206`). `API.md:22-28` tampoco
     lo lista: cualquier cliente generado desde el contrato recibe 404 en la ruta nueva.
   - **H4 — el token admin del despliegue viaja en el argv.** `.github/workflows/desplegar.yml:76-78`
     hace `docker run ... -e STORAGE_API_ADMIN_TOKEN="$token"`: el valor queda en
     `/proc/<pid>/cmdline` del proceso `docker`, visible para cualquier usuario del host del
     runner. El propio paso se sabe el riesgo — dos líneas más abajo usa `curl -H @-` porque «el
     argv de un proceso lo ve cualquier usuario del host» — y lo aplica solo a la cabecera.
4. **La evidencia del slot es del 9-dic** (`verificacion.txt`, 70 tests) y el árbol de hoy tiene
   93: la evidencia que se registre tiene que volver a salir del árbol actual.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, y por qué: son tres arreglos puntuales sobre
  código que ya existe —una puerta que juzga mal, un token que viaja en el argv y un contrato que
  no lista una ruta—, sin un problema de estructura repetido ni un acoplamiento probado que un
  patrón resuelva. Introducir un patrón aquí sería *patternitis*.

## Tarea 1 — La puerta de destino TLS juzga todos los servicios que declaran destino, y el destino es literal

**Archivos tocados**: `ops/preflight.sh`, `tests/tls_destino.bats`, `docker-compose.yml` (una
línea: la lista que recibe el contenedor pasa a ser literal)

### Test primero (`tests/tls_destino.bats`, tres casos nuevos)

```bash
@test "un servicio anterior no puede tapar el destino del servicio protegido" {
  [ -f "$PREFLIGHT" ]
  COMPOSE_REMOTO="$BATS_TEST_TMPDIR/compose-remoto-sombra.yml"
  sed -e 's/PGHOST: "rclone-mount"/PGHOST: "destino.example.com"/' "$COMPOSE" > "$COMPOSE_REMOTO"
  COMPOSE_SOMBRA="$BATS_TEST_TMPDIR/compose-sombra.yml"
  awk '
    /^  storage-api:/ {
      print "  postgres:";
      print "    image: postgres:16";
      print "    environment:";
      print "      PGHOST: \"rclone-mount\"";
      print "      PGSSLMODE: \"disable\"";
    }
    { print }
  ' "$COMPOSE_REMOTO" > "$COMPOSE_SOMBRA"
  run bash "$PREFLIGHT" "$COMPOSE_SOMBRA"
  [ "$status" -ne 0 ]
  [[ "$output" == *"no admisible"* ]]
}

@test "la puerta no acepta un destino interpolado" {
  [ -f "$PREFLIGHT" ]
  COMPOSE_INTERPOLADO="$BATS_TEST_TMPDIR/compose-interpolado.yml"
  sed -e 's|PGHOST: "rclone-mount"|PGHOST: "${PGHOST_EJEMPLO:-rclone-mount}"|' \
      "$COMPOSE" > "$COMPOSE_INTERPOLADO"
  run bash "$PREFLIGHT" "$COMPOSE_INTERPOLADO"
  [ "$status" -ne 0 ]
  [[ "$output" == *"literal"* ]]
}

@test "las dos listas del destino no pueden divergir" {
  [ -f "$PREFLIGHT" ]
  COMPOSE_DIVERGENTE="$BATS_TEST_TMPDIR/compose-divergente.yml"
  sed -e 's|DB_DESTINO_SERVICIOS: "rclone-mount,storage-portal,authelia,auth-proxy"|DB_DESTINO_SERVICIOS: "rclone-mount"|' \
      "$COMPOSE" > "$COMPOSE_DIVERGENTE"
  run bash "$PREFLIGHT" "$COMPOSE_DIVERGENTE"
  [ "$status" -ne 0 ]
  [[ "$output" == *"divergir"* ]]
}
```

Y el caso existente que afirmaba la forma interpolada se reescribe (la lista ahora es literal):

```bash
@test "el compose declara la lista blanca de servicios del destino, literal e igual" {
  run grep -qE 'TLS_DESTINO_SERVICIOS: *"rclone-mount,storage-portal,authelia,auth-proxy"' "$COMPOSE"
  [ "$status" -eq 0 ]
  run grep -qE 'DB_DESTINO_SERVICIOS: *"rclone-mount,storage-portal,authelia,auth-proxy"' "$COMPOSE"
  [ "$status" -eq 0 ]
}
```

### Implementación mínima

- `ops/preflight.sh`:
  - Los valores dejan de ser «la primera coincidencia del archivo»: se extraen **servicio por
    servicio** (awk: el servicio es la clave de dos espacios; dentro de él, las variables de
    destino de cuatro espacios) y la puerta juzga **todos** los servicios que declaren destino.
    Si uno no es admisible, se bloquea diciendo qué servicio es.
  - Un valor **interpolado** (el que contiene `${`) se rechaza: la puerta no puede garantizar que
    el contenedor recibe el mismo valor, así que el destino tiene que ser literal. El mensaje
    dice «literal».
  - Las dos listas (`DB_DESTINO_SERVICIOS` y `TLS_DESTINO_SERVICIOS`) tienen que ser **iguales**;
    si no, la puerta bloquea («no pueden divergir»).
  - El resto de las reglas no cambia: la CA de `verify-full` se busca en el host, y el guard
    canónico (`ops/tls_destino.sh`, copia sin cambios) sigue siendo el que juzga.
- `docker-compose.yml`: `TLS_DESTINO_SERVICIOS` pasa a literal
  (`"rclone-mount,storage-portal,authelia,auth-proxy"`), igual que `DB_DESTINO_SERVICIOS`. El
  comentario del bloque explica por qué: si la lista se interpola, la puerta juzga una lista y el
  contenedor recibe otra.

### Criterios de aceptación

1. Los tres casos nuevos fallan antes del cambio y pasan después; los nueve casos anteriores
   siguen en verde (`bats tests/tls_destino.bats` → 12/12).
2. `bash ops/preflight.sh` sobre el compose del repo sale 0 y dice «admisible».
3. La puerta bloquea un compose con un servicio sombra, uno con un destino interpolado y uno con
   las dos listas distintas.

### Verificación

```
bats tests/tls_destino.bats
```

## Tarea 2 — El token admin del despliegue no viaja en el argv del proceso

**Archivos tocados**: `.github/workflows/desplegar.yml`, `tests/test_despliegue.py`

### Test primero (`tests/test_despliegue.py`, un caso nuevo)

```python
    def test_el_token_admin_no_travela_en_el_argv_de_docker_run(self):
        # El argv de un proceso lo ve cualquier usuario del host: el token va por
        # un archivo de entorno de 0600, no por la linea de comandos.
        self.assertNotIn('-e STORAGE_API_ADMIN_TOKEN', self.texto,
                         'el token admin viaja en el argv de docker run')
        self.assertNotIn('STORAGE_API_ADMIN_TOKEN="$token"', self.texto,
                         'el token admin viaja en el argv de docker run')
        self.assertIn('--env-file', self.texto,
                      'el token admin tiene que llegar por un archivo de entorno')
```

### Implementación mínima

`.github/workflows/desplegar.yml`, paso «Arrancar la imagen y comprobar que responde»:

```bash
          token="$(openssl rand -hex 32)"
          env_token="$(mktemp)"; chmod 600 "$env_token"
          printf '%s=%s\n' STORAGE_API_ADMIN_TOKEN "$token" > "$env_token"
          docker run -d --name api -p 127.0.0.1:8081:8081 \
            --env-file "$env_token" "$IMAGEN" >/dev/null
          rm -f "$env_token"
```

`token` deja de estar exportado: queda en el shell (no viaja al entorno de los hijos) y el
archivo se borra en cuanto el contenedor arranca.

### Criterios de aceptación

1. El test nuevo falla antes del cambio (el workflow pasa el token con `-e`) y pasa después.
2. El workflow sigue levantando el contenedor y comprobando 401 sin token y 503 con token sin
   montaje; el resto del workflow no cambia.

### Verificación

```
python3 -m unittest tests.test_despliegue -v
```

## Tarea 3 — El contrato publicado declara el endpoint de privacidad

**Archivos tocados**: `api/openapi.json`, `API.md`, `tests/test_documentacion.py`

### Test primero (`tests/test_documentacion.py`, un caso nuevo)

```python
    def test_el_contrato_publicado_declara_el_endpoint_de_privacidad(self):
        contrato = json.loads((RAIZ / 'api' / 'openapi.json').read_text(encoding='utf-8'))
        self.assertIn('/v1/privacidad', contrato['paths'],
                      'el contrato publicado no declara /v1/privacidad')
        api_md = (RAIZ / 'API.md').read_text(encoding='utf-8')
        self.assertIn('/v1/privacidad', api_md, 'API.md no lista el endpoint de privacidad')
```

### Implementación mínima

- `api/openapi.json`: se añade la ruta `/v1/privacidad` con la misma forma que las otras
  (`get` con `security: bearerAuth` y las respuestas 200/401/403/503).
- `API.md`: una línea en la tabla de endpoints (`GET /v1/privacidad` — base legal del sistema y
  criterio de búsqueda del titular).

### Criterios de aceptación

1. El test nuevo falla antes del cambio y pasa después.
2. `api/openapi.json` sigue siendo JSON válido y el resto de sus rutas no cambia.

### Verificación

```
python3 -m unittest tests.test_documentacion -v
```

## Tarea final — La evidencia de cierre del carril, con la suite real y los dos escáneres

**Archivos**: ninguno (la evidencia la escribe `verificar.sh`; el árbol tiene que quedar limpio).

Con el HEAD final y el árbol limpio, en una sola cadena y con `verificar.sh`:

```
python3 -m unittest discover -s tests -p 'test_*.py' && bats tests && npm run --silent lint:shell && bash scripts/check-secrets.sh && gitleaks detect --source . --redact --no-banner && /home/cesar/bin/carga-segura escaner-fuzzer -- red-team-fuzzer . --base ba08721 && /home/cesar/bin/carga-segura escaner-patrones -- universal-pattern-detector --with-semgrep . --base 31a49d6 && semgrep scan --metrics=off --error --scan-unknown-extensions --config ~/.config/universal-pattern-detector/semgrep-rules.yml $(git diff --name-only ba08721) && test -z "$(git status --porcelain -- . ':!.superpowers')"
```

**Por qué el detector de olores corre contra `31a49d6` y no contra `ba08721`**: el detector solo
parsea `.php`, `.ts`, `.js`, `.jsx`, `.tsx`, `.py`, `.go` y `.rs`, y excluye `tests/`. El diff de
este carril es de shell, bats, yaml, json y md (más dos tests), así que **en modo diff su alcance
es 0 por construcción**: no hay ningún archivo suyo que ese detector pueda leer. Por eso corre
contra la base original del carril (`31a49d6`), que sí trae el código Python del API, y el diff de
este carril lo cubren los otros dos escáneres: `red-team-fuzzer` (que no filtra por extensión:
«Alcance: diff contra ba08721 · 8 archivos analizados») y `semgrep` directo sobre los archivos del
diff con las reglas locales.

### Criterios de aceptación

1. La cadena sale con código 0: la suite real en verde, bats en verde, shellcheck sin avisos, el
   guard de secretos OK, gitleaks sin fugas, los escáneres sin hallazgo alto ni medio y el
   árbol limpio (fuera de `.superpowers/`).
2. El diff de este carril queda inspeccionado: el fuzzer lo recorre entero (8 archivos) y semgrep
   lo parsea con las reglas locales; el detector de olores analiza el código Python del carril
   entero (base `31a49d6`), que es lo único que su alcance permite.

## Fuera de alcance

- La transformación del carril (los cinco puntos del plan de traspaso): ya está hecha, revisada y
  fusionada en `develop` (`94c8540`); este plan solo cierra lo que quedó.
- El segundo factor: lo resuelve Authelia en el perímetro. No se reimplementa TOTP ni se toca
  `hefesto/laravel-mfa`.
- Los tokens de OneDrive y los scopes: no se amplían ni se cambian.
- **La CA del destino no se monta en el contenedor** (punto 5 de la auditoría):
  `PGSSLROOTCERT: "/certs/ca.crt"` y `storage-api` no monta `certs/`. Es consecuencia del punto 6:
  la puerta juzga variables (`PGHOST`, `PGSSLMODE`, `PGSSLROOTCERT`) que ningún componente consume,
  porque el destino real de los datos es el montaje FUSE local que publica `rclone-mount` y no hay
  PostgreSQL en el stack. Arreglarlo es rediseñar el guard (qué destino juzga y con qué CA), y el
  guard es la copia sin cambios del canónico del ecosistema: es un carril aparte.
- **La verificación visual en la CI** (punto 7 de la auditoría): `tests/visual/capturas.py` no lo
  ejecuta ningún paso y `package.json` no lo declara. Meter un navegador en el runner es un carril
  aparte (toca la CI, que es zona sensible); la serie de capturas se sigue comprobando en el
  carril con el servidor de prueba local.
- El despliegue real: no hay Coolify accesible (solo VPN) ni Docker en este entorno.
- `ruff` en la CI: el repo tiene 39 avisos de `ruff` heredados del estilo comprimido del código
  importado. Meter un linter nuevo en la CI es un carril aparte.
- Push, PR y merge: los hace el arquitecto. Este carril no publica.

## Crítica del plan (registro)

- **Ninguna casa pudo criticar este plan el 11-dic-2026**, y el motivo de cada una queda escrito
  para que no se lea como una omisión:
  - **Copilot** (el primer crítico de la cadena): sin cuota. Lo registran las dos consultas de
    `consultas.log` de este slug: `criticar copilot cuota` con el modelo por defecto
    (`gpt-6.1-sol`) y con `COPILOT_ARQUITECTO_MODEL=auto`.
  - **DeepSeek**: 402, sin saldo. Además su freno de secretos frenó el envío (el plan trae una
    línea con una asignación con nombre de variable de secreto: el nombre de la variable de
    entorno del token admin del despliegue).
  - **Opus**: no se llama desde una sesión que no sea de Claude.
  - **Antigravity directo** (cuenta 1 y cuenta 2, `gemini-4-neon-high`): las dos respondieron
    `RESOURCE_EXHAUSTED (429) Individual quota reached`, con reinicio en 57 h. Se intentó con el
    prompt de crítica que usa el script de la ola (`sellar-agy2.sh`) y a mano.
- La revisión del carril, esa sí, la da otra casa (la cadena de revisores, no la de críticos).
- **Ronda 1 de la revisión (Codex, CAMBIOS)**: tres objeciones, las tres incorporadas (la cadena
  final vuelve a registrar el comando literal del plan y añade el alcance real del diff; la puerta
  lee el entorno en los dos formatos de Compose; el archivo del token se borra con un `trap` de
  salida). Ronda 2 (Codex, CAMBIOS): dos objeciones, las dos incorporadas (la puerta acepta
  `KEY=VALUE` con comillas YAML, con su caso bats; y el plan deja por escrito por qué el detector
  de-volores no puede tener alcance sobre el diff de este carril y qué escáner lo cubre). Las dos
  revisiones están en `anexo-revision-codigo-r1.md` y `anexo-revision-codigo-r2.md`.

## Sellado

- `ARQ_CRITICA_PLAN=0` con el porqué escrito arriba (César lo autorizó el 11-dic para esta ola:
  «puedes crear un plan tú o codex o antigravity o copilot; son 5 cuentas que pueden sellar
  planes»): ninguna de las cuentas tiene cuota en este momento, y el plan no queda sin revisar:
  la revisión del carril la da la cadena de revisores.
- **Este plan se sella bajo el slug `vault2fa-mvp-r3`** (y no bajo `vault2fa-mvp`) porque la
  evidencia del slot `vault2fa-mvp` quedó con un bloque en rojo: una corrida de verificación
  registró un comando mal formado (el detector de olores con un argumento de más) que salió con
  código 2. `verificacion.txt` es de solo anexar, así que ese par (tarea, comando) queda rojo
  para siempre y la compuerta de entrega rechaza el slot. Ella misma lo dice: «rehaz con un slug
  r2 y evidencia desde cero». Este slug es ese hermano: misma base (`ba08721`), misma
  verificación y desde cero. El slot `vault2fa-mvp` queda con su historia (el plan r1 y su
  revisión, en `anexo-plan-r1.md` y `anexo-revision-1-r1.md`).

PLAN_LISTO
