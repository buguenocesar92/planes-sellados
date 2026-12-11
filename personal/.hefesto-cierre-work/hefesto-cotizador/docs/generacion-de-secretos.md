# Generación de secretos (MariaDB)

> Reglas operativas para los secretos que exige el `docker-compose.yml` de este scaffold y de cada sistema que se genere desde él.

## Antes de este fix (2026-10-19)

El scaffold publicaba `sistema_pass` y `root_pass` como defaults literales en `docker-compose.yml`, tanto en el servicio `db` (`MARIADB_PASSWORD`, `MARIADB_ROOT_PASSWORD`) como en `app` y `worker` (`DB_PASSWORD`). Cada `bin/scaffold new` heredaba esos literales. Sistemas generados antes de este commit pueden seguir con el literal; **verificá antes de desplegar**.

```bash
grep -nE '\b(sistema_pass|root_pass)\b' ruta/al/proyecto/docker-compose.yml
```

Si devuelve líneas: el sistema no fue regenerado después del fix y necesita:

```bash
# 1) Aplicar el cambio del scaffold (sentinels ${VAR:?...}).
#    El commit está en hefesto-scaffold/, repo donde vive la fuente del scaffold.
# 2) Generar los secretos con los comandos de abajo.
# 3) Cargar las variables en .env o en el secret manager del despliegue.
```

## Generación de secretos

Cada secreto es una contraseña de base de datos independiente. **Ninguna debe coincidir con otra** dentro del mismo sistema, y **ninguna debe quedar en texto claro versionado**.

```bash
# MARIADB_PASSWORD — para la cuenta 'sistema' que usa la app.
openssl rand -base64 48 | tr -d '\n=' | head -c 48; echo

# MARIADB_ROOT_PASSWORD — para la cuenta root de MariaDB, distinto del anterior.
openssl rand -base64 48 | tr -d '\n=' | head -c 48; echo

# DB_PASSWORD — opcional, una tercera contraseña dedicada si separás app y worker
# de la cuenta 'sistema'. Si app y worker usan la misma, alcanza con que sea igual
# a MARIADB_PASSWORD.
openssl rand -base64 48 | tr -d '\n=' | head -c 48; echo
```

Cada contraseña debe tener **≥ 32 caracteres** y entropía alta (los comandos de arriba producen ~48 chars de base64 con bits aleatorios).

## Carga de secretos en el entorno

### Desarrollo local (`docker compose up`)

```bash
# Opción 1: .env en la raíz (con permisos 0600, ignorado por git)
cat > .env <<'EOF'
MARIADB_PASSWORD=$(openssl rand -base64 48 | tr -d '\n=' | head -c 48)
MARIADB_ROOT_PASSWORD=$(openssl rand -base64 48 | tr -d '\n=' | head -c 48)
DB_PASSWORD=$(openssl rand -base64 48 | tr -d '\n=' | head -c 48)
EOF

# Opción 2: variables inline para esa corrida
MARIADB_PASSWORD=$(openssl rand -base64 48 | tr -d '\n=' | head -c 48) \
MARIADB_ROOT_PASSWORD=$(openssl rand -base64 48 | tr -d '\n=' | head -c 48) \
DB_PASSWORD=$(openssl rand -base64 48 | tr -d '\n=' | head -c 48) \
  docker compose up -d
```

### Producción (Coolify o Contabo isla)

Pegar los secretos en el secret manager del host antes de hacer deploy. **Nunca** copiar `.env` desde dev a producción.

Si el sistema usa `docker-compose.prod.yml` (como `recordatorios/`), ese archivo overridea `DB_PASSWORD` y las contraseñas de MariaDB desde variables; mantener el patrón en producción.

## Comportamiento esperado al primer arranque

Si alguna variable no está seteada, `docker compose up` falla con un mensaje **legible** que apunta a este doc:

```
Error: MARIADB_PASSWORD: Define MARIADB_PASSWORD (≥32 chars). Ver docs/generacion-de-secretos.md
```

Esto es el sentinel `${VAR:?mensaje}`: en vez de arrancar con un default silencioso, Docker Compose aborta y obliga al operador a fijar el secreto.

## Compatibilidad

- Docker Compose 2.x y superior (la sintaxis `${VAR:?mensaje}` es estándar).
- El `.env.example` que vino con cada sistema puede seguir publicando `null` o vacío en campos opcionales; este fix no toca ese archivo, solo el `docker-compose.yml`.

## Auditoría rápida

Antes de declarar cerrado cualquier deploy:

```bash
# 0) Ningún literal en el compose.
grep -nE '\b(sistema_pass|root_pass|admin|changeme|password)\b' ruta/al/proyecto/docker-compose.yml

# 1) Todas las contraseñas detrás de ${VAR:?...}.
grep -nE '_(PASSWORD|ROOT_PASSWORD):\s*\$\{[A-Z0-9_]+' ruta/al/proyecto/docker-compose.yml

# 2) El test pest correspondiente pasa:
make test FILTRO=SinSecretosHardcodedEnCompose
```

Si los tres devuelven lo esperado, el fix está bien propagado.

## Referencias cruzadas

- `tests/Dev/SinSecretosHardcodedEnComposeTest.php` (test candado en este repo).
- `docker-compose.yml` líneas 39-46 (app), 82-89 (worker), 105-109 (db) después del fix.
- Los 4 incidentes HIGH que motivaron este doc (todos del barrido 2026-10-19): `recordatorios/docker-compose.yml:46,89,108,109` y `scaffold-laravel-filament-pwa/docker-compose.yml` (municipal, fuera del scope de Hefesto).

## Flujo agy ejecutado (2026-10-19)

Esta sección documenta la corrida del flujo agy (Claude + Codex + MiniMax meticuloso) que revisó los commits merge-ready `a3f8d76` + `3c09a57` antes de mergearlos a `develop`. Vive acá (y no en `.superpowers/`) porque `.superpowers/` está gitignored y el flujo necesita un diff versionado para que su compuerta mecánica de `revisar` no aborte con `HEAD == base`.

- **Rama de verificación**: `verify/scaffold-creds-hardcoded` (HEAD al cierre de esta nota: ver `git log -1`).
- **Commits merge-ready cherry-pickeados**: `a4fa195` (= `a3f8d76` del develop: fix compose sentinels) y `7b0c50e` (= `3c09a57`: endurecer tests) sobre base `5224f82`.
- **Plan sellado**: `minimax-meticuloso`, 3 rondas de crítica→refinado. Objeciones incorporadas (test hermano endurecido, exclusividad Tarea 4B vs 6A, asimetría hook pre-commit vs CI gitleaks).
- **Cadena configurada**: `ARQUITECTO_CADENA=claude,codex,minimax`, `CLAUDE_ARQUITECTO_MODEL=claude-opus-5-5`, `CLAUDE_REVISOR_MODEL=claude-opus-5-5`, `CODEX_ARQUITECTO_MODEL=astra`, `CODEX_SIN_AISLAR=1`.
- **Modelos intentados en esta sesión**:
  1. CLI Claude Code `claude-opus-5-5`: responde con la suscripción; cae cuando se agota.
  2. Codex CLI `astra`: **no compatible con cuenta ChatGPT** (`error 400: "The 'astra' model is not supported when using Codex with a ChatGPT account"`). No se puede usar como arquitecto sin API key de OpenAI separada.
  3. MiniMax meticuloso (CLI Claude Code con prompt estricto): **el que efectivamente escribió el plan** y corre cuando los dos anteriores fallan.
- **Resultado de la primera revisión**: compuerta mecánica del script detectó `HEAD == base` (stamp pre-existente) → `VEREDICTO: CAMBIOS` sin invocar al crítico. Este commit es el workaround para que `HEAD != base` y la compuerta no aborte.
- **Próximo paso**: `bash claude-arquitecto.sh revisar scaffold-creds-hardcoded` con la cadena documentada. Resultado esperado por zona sensible (Docker compose): `4` (PROVISIONAL), seguido de `confirmar scaffold-creds-hardcoded` para APROBADO final con Opus 5.5.
- **Push y merge**: solo cuando César lo pida. El hook `arquitecto-guard-push` bloquea push con APROBADO-PROVISIONAL sin `confirmar`.

Nota de transparencia sobre los secretos: este doc solo nombra variables (`${DB_PASSWORD:?…}`) y comandos; nunca transcribe valores de credenciales.
