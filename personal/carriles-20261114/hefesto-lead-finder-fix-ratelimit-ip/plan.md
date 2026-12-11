# Plan sellado — Carril único `fix-ratelimit-ip`: el límite de peticiones deja de guardar IP, cookie y token en claro en Redis

- **Repo:** `hefesto-lead-finder` (Hefesto / KraftDo SpA, cuenta `buguenocesar92`). Nada municipal.
- **Worktree:** `/tmp/ai-worktrees/hefesto-lead-finder-codex-fix-ratelimit-ip` · **Rama:** `bugfix/codex-ratelimit-ip` · **Base:** `origin/bugfix/coolify-supabase-integracion` (`a7aa46e`, ya con los PR #14 supresión HMAC, #15 frontend y #16 cubos de login HMAC).
- **Constructor:** Codex. **Revisión:** otra casa que el constructor: `ARQUITECTO_CADENA=claude,claude-api` (nunca Codex ni Copilot). Toca claves de Redis efímeras y el camino de todas las peticiones `/api/*`: no es zona sensible de datos almacenados, pero sí el control anti-abuso; la aprobación de Claude vale.
- **Vectores:** no hay literales hexadecimales. Los tests calculan lo esperado en tiempo de ejecución con un HMAC-SHA256 **escrito a mano** (RFC 2104 sobre `hashlib.sha256`), independiente de `hmac` que usa el código. Así no hay `generic-api-key` para gitleaks y no hace falta tocar `.gitleaksignore` (comprobado el 2026-11-14: `gitleaks dir` sobre los dos archivos de tests nuevos y sobre `backend/app/core`: «no leaks found»).

## Diagnóstico

Leído en el worktree (`a7aa46e`).

1. **El hallazgo se confirma.** `backend/app/core/ratelimit.py:60` arma la clave `ratelimit:{key}:{ventana}` con la `key` que le pasa el middleware, y `_buckets` (`:144-170`) mete la IP del cliente **en claro** en tres de ellas: `pub:{ip}` (`:155`, rutas públicas), `api:ip:{ip}` (`:160`) y `api:anon:{ip}` (`:169`). Un volcado de Redis o un listado de claves (`KEYS`/`SCAN`, métricas de Redis, un log de un cliente Redis) expone la IP de cada cliente de los últimos 65 s. Una IP es dato personal (Ley 21.719); el mismo defecto se corrigió en el login con el PR #16.
2. **SHA-256 planos en el mismo archivo.** `_digest` (`:99-100`) = `sha256(value)[:32]`, usado para la cookie de sesión (`:165`, `api:session:`) y el cabecera `X-API-Token` (`:167`, `api:token:`). Dos matices que cambian la decisión: (a) la cookie y la cabecera las **controla el cliente**, así que lo que se hashea no es solo un token aleatorio emitido por el servidor sino cualquier cadena; (b) `X-API-Token` se compara con `settings.api_token` (`api/auth.py:98-100`), un secreto **estático elegido por el operador** (no generado con `secrets`): un SHA-256 plano de un secreto elegido por una persona es atacable por diccionario desde un volcado de Redis. La cookie de sesión sí es `secrets.token_urlsafe(32)` (`services/auth/sessions.py:56`), de alta entropía, pero el cubo de sesión comparte código con el de token.
3. **`core/crypto.py`** (PR #16): `derived_key(settings, purpose)` (`:88-93`), `suppression_key` (`:50-59`), `login_bucket_key` (`:104-121`, con la etiqueta `leadfinder:login-attempts:suppression-root:v1` cuando falta `SECRETS_KEY`) y `bucket_id(key, value)` = `hex(HMAC-SHA256(key, value))[:40]` (`:124-127`). Lectura de cómo resolvió #16 la falta de claves: `SECRETS_KEY` es opcional (`config.py`: `secrets_key: str = ""`); `SUPPRESSION_HMAC_KEY` es obligatoria fuera de desarrollo (`main.py:57-65`). Sin `SECRETS_KEY` se usa una **subclave de `SUPPRESSION_HMAC_KEY`** con etiqueta propia; sin ninguna de las dos, `CryptoUnavailable` → el login responde 503 **antes de contar nada**. Nunca cae al valor en claro ni desactiva el límite. Este plan repite exactamente esa política.
4. **Dónde se cablea el middleware.** `main.py:215` crea `RateLimiter` y `main.py:220` agrega `RateLimitMiddleware(settings=settings, limiter=limiter)`; el middleware guarda `self.settings` (no relee el entorno), así que la clave se deriva de esos `settings`. `_buckets` corre en `__call__` (`:183`) solo para `/api/*` no exentos (`:174-181`); `/health`, `/ready`, `OPTIONS` y todo lo que no empieza por `/api/` quedan fuera y no necesitan clave.
5. **Consecuencia del fallo cerrado, dicha sin adornos:** en desarrollo (`APP_ENV=development`) sin `SECRETS_KEY` **ni** `SUPPRESSION_HMAC_KEY` (`main.py:61` solo registra el error y arranca), todo `/api/*` con límite activo respondería 503. En producción no ocurre (la API no arranca sin `SUPPRESSION_HMAC_KEY`). Con `RATE_LIMIT_PER_MINUTE=0` (apagado explícito del operador, `:156-157`) no se necesita clave y no hay 503. `.env.example:35` ya trae `SUPPRESSION_HMAC_KEY=` y `tests/conftest.py:9` fija una de prueba, así que la suite no se ve afectada.
6. **Inventario del backend (`grep` por claves de Redis, `log.event`/`logger`, métricas y `f"…{ip|email|rut|phone}"`, hecho el 2026-11-14).** Entran en este plan las que son el mismo cambio; las demás quedan fuera con su porqué:

   | Ubicación | Qué lleva | Decisión |
   |---|---|---|
   | `core/ratelimit.py:155` `pub:{ip}` | IP en claro | **ENTRA** |
   | `core/ratelimit.py:160` `api:ip:{ip}` | IP en claro | **ENTRA** |
   | `core/ratelimit.py:169` `api:anon:{ip}` | IP en claro | **ENTRA** |
   | `core/ratelimit.py:165,167` `api:session:`/`api:token:` con SHA-256 | digest plano de lo que manda el cliente; `X-API-Token` = secreto estático del operador | **ENTRA** (ver Decisiones) |
   | `core/ratelimit.py:139` log `client_ip_unreliable` con `proxy_ip=ip` | IP del **proxy** de confianza (infraestructura, no un cliente) | FUERA: no identifica a una persona y sirve para diagnosticar `TRUSTED_PROXIES` (`docs/PENDIENTE-NUBE-2026-10-10.md:34`) |
   | `api/authn.py` `login:*` | ya HMAC (PR #16) | ya hecho |
   | `services/audit.py:91` `ip_hash` | ya HMAC con subclave (`crypto.ip_hash`) | ya hecho |
   | `services/auth/sessions.py:29-34` `session:{sha256(token)}`, `services/auth/devices.py:27-28,60` `device:{digest}` | digest del token que **emite el servidor** con `secrets.token_urlsafe` (256 bits) | FUERA: un hash plano de un valor aleatorio de alta entropía no se revierte; hay un candado AST que los lista |
   | `services/meta/oauth.py` `_nonce_hash` | nonce aleatorio | FUERA, mismo motivo |
   | `services/auth/totp.py:47` `totp_last:{user_id}:{sha256(secret)[:8]}` | 32 bits de un secreto TOTP aleatorio | FUERA: truncado, sin IP/correo |
   | `api/authn.py`/`cli.py:927`/`sessions.py`/`devices.py`: `login:totp:{id}`, `reauth_fail:{id}`, `session_gen:{id}`, `device_gen:{id}`, `devices:user:{id}`, `core/ratelimit.py:116` `api:user:{id}` | id entero interno de usuario | FUERA: pseudónimo interno, no es correo ni IP |
   | `services/cache.py:32-41` `places:/search:/overpass:` | texto de búsqueda de negocios | FUERA: no es dato personal de un usuario |
   | `services/pipeline/stages/discovery.py:60,68` `t:{phone}` | teléfono **público de un negocio**, en memoria del job (no Redis) | FUERA |
   | `cli.py:900,938` mensajes con el email | salida a la terminal del operador que ejecuta el comando | FUERA: no persiste ni viaja |
   | `main.py:96-128` log `request` | método, ruta, estado, duración; sin IP, cabeceras ni query | sin cambio |
   | Métricas / nombres de métricas | no hay ninguna con IP, correo, RUT o teléfono | nada que hacer |
   | RUT | ningún `{rut}` en claves ni logs del backend | nada que hacer |

7. **Tests que fijan hoy el comportamiento.** `tests/test_ratelimit.py` usa un `FakeRedis` en memoria y solo comprueba subcadenas de claves que **siguen valiendo** tras el cambio: `":ip:" in k` (`:240,297`: la clave `ratelimit:api:ip:<id>:<ventana>` conserva `:ip:`), `"public:unreliable" in k` (`:306`; ese cubo no lleva identificador y no cambia) y `not k.startswith("ratelimit:pub:10.")` (`:307`, sigue verdadero). Ningún test existente cambia. `tests/test_no_plain_email_sha256.py:19` trae `("backend/app/core/ratelimit.py", "_digest")` en `ALLOWED`; el propio test exige `ALLOWED <= set(found)` (`:59`), así que **hay que quitar la entrada** en cuanto `_digest` desaparezca.
8. **Comprobado el 2026-11-14** en este worktree (`uv venv --python 3.12 .venv` + `uv pip install --python .venv/bin/python -e '.[dev]'`, `mkdir -p data`): `tests/test_ratelimit.py tests/test_login_bucket_keys.py tests/test_login_bucket_integration.py tests/test_no_plain_email_sha256.py tests/test_auth_routes.py tests/test_auth_fixes_r1.py tests/test_auth_fixes_r2.py tests/test_auth_fixes_r3.py` → **105 passed** en 27 s sobre la base limpia. Los dos archivos de tests de este plan, ejecutados contra la base sin cambios, fallan (rojo): 8 fallos por `AttributeError: module 'app.core.crypto' has no attribute 'ratelimit_bucket_key'` en los unitarios y 5 fallos por claves con IP en claro / sin 503 en los de integración (los tests que ya pasan en la base son guardas de no regresión). Con la implementación del plan aplicada en una **copia desechable** (fuera del worktree, luego descartada) esos mismos archivos más los ocho anteriores dieron **121 passed** en 38 s; `ruff check` y `ruff format --check` solo pidieron partir una línea larga (`buckets.append(...)` de la sesión, ya partida en el código de abajo). Suite completa con el comando de la «Verificación final» sobre la base limpia: **1873 passed, 17 skipped, 116 deselected en 396 s** (`-o addopts=""` para ver el resumen); con la implementación en la copia: **1889 passed, 17 skipped, 116 deselected en 392 s** (1873 + 16 tests nuevos, ningún test existente cambió). El comando y las rutas funcionan en este equipo.
9. **Trampa del entorno.** `uv pip install -e` sin `--python` instala en el entorno activo de la sesión, no en `.venv`; usa siempre `--python .venv/bin/python`. La instalación editable reescribe el archivo versionado `backend/public_lead_finder.egg-info/SOURCES.txt`: **restáuralo** con `git checkout -- backend/public_lead_finder.egg-info/SOURCES.txt` antes de cada commit (no va en ningún commit).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es una función privada que ya existe (`bucket_id`) llamada en cuatro sitios y un `try/except` en el middleware; no hay familias de algoritmos ni acoplamiento que un patrón desate (un único caso de «clave de cubo»: dos propósitos con la misma función parametrizada por una etiqueta).

## Decisiones de diseño

- **Primitiva:** la misma del PR #16, `bucket_id(key, value)` = `hex(HMAC-SHA256(key, value))[:40]`. **Subclave propia** para el límite general: propósito `api-ratelimit`, distinto de `login-attempts`; una filtración o rotación de una no toca la otra y los identificadores de login y de límite nunca coinciden. Con `SECRETS_KEY`: `derived_key(settings, "api-ratelimit")` = `HMAC(SECRETS_KEY, "leadfinder:api-ratelimit:v1")`. Sin ella: `HMAC(clave_supresión, "leadfinder:api-ratelimit:suppression-root:v1")` (etiqueta propia; nunca la clave de supresión tal cual). Se factoriza en `_bucket_key(settings, purpose)` y `login_bucket_key` pasa a delegar **sin cambiar un solo byte** de su resultado (un test lo fija).
- **Fallo cerrado, igual que el login:** sin ninguna clave válida, `_ident` lanza `CryptoUnavailable` y el middleware responde **503** `{"detail": ...}` (con `X-Request-ID` y cabeceras de seguridad porque `RequestContextMiddleware` envuelve), **sin contar nada en Redis** y registrando `ratelimit_bucket_key_missing` (nivel 40, sin valores). No hay caída a la IP en claro ni a SHA-256 plano, y el límite no se desactiva. Se descartó «clave aleatoria por proceso» por la misma razón que en #16: cada worker numeraría los cubos distinto y el límite se multiplicaría por el número de workers.
- **Qué exige clave y qué no:** solo los cubos que llevan identificador (`pub:`, `api:ip:`, `api:session:`, `api:token:`, `api:anon:`). `public:unreliable` (sin IP fiable) no lleva identificador y no exige clave. Con `RATE_LIMIT_PER_MINUTE=0` no se llega a calcular ningún cubo y no hay 503: es un apagado explícito del operador. `/health`, `/ready`, `OPTIONS` y no-`/api/` siguen exentos.
- **Sesión y token también pasan a HMAC (y `_digest` desaparece), aunque la cookie sea aleatoria:** (a) `X-API-Token` es el secreto estático que elige el operador, y su SHA-256 plano en una clave de Redis es atacable por diccionario desde un volcado; (b) lo que llega en la cookie/cabecera lo controla el cliente, no es siempre un token emitido por el servidor; (c) ya hay una clave derivada a mano, el costo es una llamada a `bucket_id`; (d) así `ratelimit.py` queda sin `hashlib` y se quita una excepción del candado AST en vez de justificarla. Los demás SHA-256 del candado (`sessions._digest`, `devices.digest`, `_nonce_hash`, `totp.verify_code`, `suppression._legacy_sha256`) **no** se tocan: hashean valores aleatorios emitidos por el servidor o son insumo del formato de supresión.
- **Largo:** los identificadores pasan de 32 a 40 hex para `session`/`token` (los de IP no tenían digest). Las claves viven 65 s (`window + 5`): sin migración ni limpieza; durante el minuto siguiente al despliegue los contadores arrancan en cero (a lo sumo un atacante en plena ráfaga gana una ventana de 60 s una vez). Se acepta y se dice.
- **Rendimiento:** `_ident` deriva la clave en cada llamada (dos HMAC de 32 bytes, microsegundos), a lo más dos veces por petición; no hay caché de la clave (evita claves viejas tras cambiar `settings` y no hay estado compartido nuevo).
- **Mensaje de `CryptoUnavailable`:** deja de decir «contadores de login» y pasa a «contadores de intentos y límites» (sirve a los dos usos). Los tests existentes solo exigen que contenga `SECRETS_KEY`.

## Preparación del worktree (ya hecha por el redactor; el constructor no instala nada)

`git rev-parse --show-toplevel` debe imprimir `/tmp/ai-worktrees/hefesto-lead-finder-codex-fix-ratelimit-ip`. `.venv/` ya existe y está en `.gitignore`; `data/` existe (vacío). Si falta `.venv`, el constructor escribe `bloqueo.md`.

## Reglas para el constructor (valen para todas las tareas)

- Trabajar solo en `/tmp/ai-worktrees/hefesto-lead-finder-codex-fix-ratelimit-ip`. Nunca en `~/Dev/personal/hefesto-lead-finder`. Git siempre como `git -c core.fsmonitor=false -c core.hooksPath=/dev/null`.
- **Prohibido** tocar o consultar contenedores, redes o volúmenes de Docker, abrir `.env`, `*.env`, `deploy/prueba.env` o cualquier archivo de entorno o credenciales, y conectarse a cualquier Postgres o Redis. Los tests corren solo con SQLite en `tmp_path` y fakeredis.
- Comando de tests (todas las tareas), desde la raíz del worktree:
  `env -i HOME="$HOME" PATH=/usr/bin:/bin REDIS_URL=redis://127.0.0.1:1/0 .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore <archivos>`
- TDD: primero el test (rojo con `bash $S/verificar.sh fix-ratelimit-ip <N> --rojo '<cmd>'`), después el código mínimo, después el verde con `bash $S/verificar.sh fix-ratelimit-ip <N> '<cmd>'`.
- Un commit local por tarea: `git commit --only -- <rutas>`. Mensaje en español con el porqué. **Sin `Co-Authored-By` ni atribución a IA.** Nunca `--no-verify`, `--amend`, `rebase` ni `squash`. Antes de cada commit: `git checkout -- backend/public_lead_finder.egg-info/SOURCES.txt` si aparece modificado (Diagnóstico 9).
- No tocar nada fuera de los archivos listados en cada tarea. No tocar `.superpowers/` (salvo `bloqueo.md` y `desviaciones.md`), `~/.claude`, `~/.config-claude` ni el arnés de revisión. No `push`, PR, merge ni instalar nada.
- Si falta un archivo que el plan no lista y el cambio es de una línea y obvio, hazlo, anótalo en `.superpowers/minimax/fix-ratelimit-ip/desviaciones.md` (archivo, línea, motivo) y continúa; solo detente con `bloqueo.md` si exige una decisión de diseño.
- Solo biblioteca estándar para la criptografía (`hmac`, `hashlib`) y solo en `crypto.py`. Ninguna dependencia nueva. Ninguna IP, correo, clave, cookie ni token en mensajes de error, excepciones ni logs.
- Los tests de este plan son el contrato: se pueden formatear y ajustar lo mínimo que pida el linter, pero **no** se pueden cambiar, quitar ni debilitar casos ni aserciones. No se edita `tests/conftest.py`. **No se escribe ningún literal hexadecimal de 64 caracteres** (ni vector de prueba): lo esperado se calcula en el test.
- Ruff: `line-length = 100`, `select = E,F,I,UP,B`; el código nuevo pasa `ruff check` y `ruff format --check` (`.venv/bin/python -m ruff ...`); si `ruff format` reescribe una línea, acepta su formato.

## Tarea 1

**`core/crypto.py`: `_bucket_key(settings, purpose)` y `ratelimit_bucket_key` (todavía sin usarla); `login_bucket_key` delega sin cambiar su resultado.**

Archivos: `backend/app/core/crypto.py`, `tests/test_ratelimit_bucket_keys.py` (nuevo). Nada más.

Contrato: reemplazar en `crypto.py` el cuerpo actual de `login_bucket_key` (`:104-121`) y dejar `bucket_id` (`:124-127`) intacto, de modo que el tramo entre `ip_hash` y `bucket_id` quede así:

```python
def _bucket_key(settings: Settings, purpose: str) -> bytes:
    """Clave HMAC de un propósito de cubos de Redis efímeros.

    ``derived_key(settings, purpose)`` si hay SECRETS_KEY; si no, una subclave de
    SUPPRESSION_HMAC_KEY (obligatoria en producción) con la etiqueta del propósito. Sin ninguna
    válida lanza CryptoUnavailable: nunca cae al valor en claro ni al SHA-256 plano, ni desactiva
    el límite. El mensaje no lleva valores."""
    key = derived_key(settings, purpose)
    if key is not None:
        return key
    try:
        _, root = suppression_key(settings)
    except CryptoUnavailable:
        raise CryptoUnavailable(
            "ni SECRETS_KEY ni SUPPRESSION_HMAC_KEY son válidas: no hay clave para los "
            "contadores de intentos y límites"
        ) from None
    label = f"leadfinder:{purpose}:suppression-root:v1".encode()
    return hmac.new(root, label, hashlib.sha256).digest()


def login_bucket_key(settings: Settings) -> bytes:
    """Clave de los cubos de intentos de login (claves de Redis efímeras, 15 min)."""
    return _bucket_key(settings, "login-attempts")


def ratelimit_bucket_key(settings: Settings) -> bytes:
    """Clave de los cubos del límite general de peticiones (IP, sesión, token; 65 s)."""
    return _bucket_key(settings, "api-ratelimit")
```

Además, en el docstring del módulo (`:9`) reemplaza la viñeta de `login_bucket_key` / `bucket_id` por:
`- ``login_bucket_key`` / ``ratelimit_bucket_key`` / ``bucket_id``: cubos de Redis (intentos de` + salto + `  login y límite de peticiones) sin IP, correo ni token en claro.`

Test de aceptación (archivo completo, listo para pegar):

```python
"""Clave de los cubos del límite general: subclave propia, distinta de la del login."""

import hashlib

import pytest
from app.core import crypto
from app.core.config import Settings

SECRETS = "clave-de-prueba-obviamente-falsa"
SUPPRESSION_ROOT = bytes(range(32))
SUPPRESSION_HEX = SUPPRESSION_ROOT.hex()


def _hmac_sha256(key: bytes, msg: bytes) -> bytes:
    """HMAC-SHA256 a mano (RFC 2104), independiente de la biblioteca ``hmac`` que usa crypto.py."""
    if len(key) > 64:
        key = hashlib.sha256(key).digest()
    key = key.ljust(64, b"\x00")
    inner = hashlib.sha256(bytes(b ^ 0x36 for b in key) + msg).digest()
    return hashlib.sha256(bytes(b ^ 0x5C for b in key) + inner).digest()


def test_la_clave_primaria_deriva_de_secrets_key_con_etiqueta_propia():
    settings = Settings(secrets_key=SECRETS, suppression_hmac_key=SUPPRESSION_HEX)
    expected = _hmac_sha256(SECRETS.encode(), b"leadfinder:api-ratelimit:v1")
    assert crypto.ratelimit_bucket_key(settings) == expected
    assert crypto.ratelimit_bucket_key(settings) == crypto.derived_key(settings, "api-ratelimit")


def test_sin_secrets_key_usa_una_subclave_de_la_clave_de_supresion():
    settings = Settings(secrets_key="", suppression_hmac_key=SUPPRESSION_HEX)
    expected = _hmac_sha256(SUPPRESSION_ROOT, b"leadfinder:api-ratelimit:suppression-root:v1")
    key = crypto.ratelimit_bucket_key(settings)
    assert key == expected
    assert key != SUPPRESSION_ROOT  # nunca la clave de supresión tal cual


@pytest.mark.parametrize("secrets_key", [SECRETS, ""])
def test_la_clave_del_limite_difiere_de_la_del_login(secrets_key):
    settings = Settings(secrets_key=secrets_key, suppression_hmac_key=SUPPRESSION_HEX)
    assert crypto.ratelimit_bucket_key(settings) != crypto.login_bucket_key(settings)


def test_la_clave_del_login_no_cambio_con_el_refactor():
    primary = Settings(secrets_key=SECRETS, suppression_hmac_key=SUPPRESSION_HEX)
    assert crypto.login_bucket_key(primary) == _hmac_sha256(
        SECRETS.encode(), b"leadfinder:login-attempts:v1"
    )
    fallback = Settings(secrets_key="", suppression_hmac_key=SUPPRESSION_HEX)
    assert crypto.login_bucket_key(fallback) == _hmac_sha256(
        SUPPRESSION_ROOT, b"leadfinder:login-attempts:suppression-root:v1"
    )


@pytest.mark.parametrize("bad", ["", "   ", "zz" * 32, SUPPRESSION_HEX[:62]])
def test_sin_ninguna_clave_valida_falla_cerrado_sin_filtrar_valores(bad):
    with pytest.raises(crypto.CryptoUnavailable) as exc:
        crypto.ratelimit_bucket_key(Settings(secrets_key="", suppression_hmac_key=bad))
    assert "SECRETS_KEY" in str(exc.value)
    if len(bad.strip()) >= 4:
        assert bad.strip() not in str(exc.value)
```

Verificación:
- Rojo: `bash $S/verificar.sh fix-ratelimit-ip 1 --rojo 'env -i HOME="$HOME" PATH=/usr/bin:/bin REDIS_URL=redis://127.0.0.1:1/0 .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_ratelimit_bucket_keys.py'` (8 fallos por `AttributeError: module 'app.core.crypto' has no attribute 'ratelimit_bucket_key'`; `test_la_clave_del_login_no_cambio_con_el_refactor` ya pasa: es la guarda de no regresión).
- Verde: `bash $S/verificar.sh fix-ratelimit-ip 1 'env -i HOME="$HOME" PATH=/usr/bin:/bin REDIS_URL=redis://127.0.0.1:1/0 .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_ratelimit_bucket_keys.py tests/test_login_bucket_keys.py tests/test_login_bucket_integration.py tests/test_suppression_key.py tests/test_no_plain_email_sha256.py'`
- Salida esperada: sin fallos; `test_ratelimit_bucket_keys.py` con al menos 9 passed (los parametrizados cuentan aparte).

Criterios de aceptación: los tests de login de #16 siguen verdes sin tocarlos (prueba de que `login_bucket_key` no cambió); `crypto.py` no gana ninguna llamada `hashlib.sha256(...)` fuera de lo ya existente (solo se usa como argumento de `hmac.new`); ningún mensaje de error contiene un valor de clave.

Commit: `git commit --only -- backend/app/core/crypto.py tests/test_ratelimit_bucket_keys.py`

## Tarea 2

**`core/ratelimit.py`: cubos con HMAC (IP, sesión, token), fallo cerrado con 503, `_digest` y `hashlib` fuera; el candado deja de listar a `ratelimit.py`.**

Archivos: `backend/app/core/ratelimit.py`, `tests/test_no_plain_email_sha256.py` (solo quitar la entrada), `docs/security.md`, `CHANGELOG.md`, `tests/test_ratelimit_ip_privacy.py` (nuevo). Nada más.

Cambios exactos en `ratelimit.py`:
- Quitar `import hashlib` (`:13`) y la función `_digest` (`:99-100`). Agregar `from app.core import crypto` en el bloque de imports de `app.*` (orden alfabético de ruff: antes de `from app.core.clientip import client_ip_info`).
- Docstring del módulo: agregar una viñeta «Las claves de Redis llevan `HMAC-SHA256` de la IP, la cookie o el token (`core.crypto.ratelimit_bucket_key`), nunca el valor en claro; sin clave el middleware responde 503 (falla cerrado).» Y en la viñeta de «Redis caído: falla abierto» aclarar que eso es solo Redis caído, no la falta de clave.
- Método nuevo en `RateLimitMiddleware`, antes de `_is_public`:
  ```python
      def _ident(self, value: str) -> str:
          """Identificador opaco (HMAC) de una IP, cookie o token para la clave de Redis.
          ``CryptoUnavailable`` si no hay clave: el middleware responde 503 (falla cerrado)."""
          return crypto.bucket_id(crypto.ratelimit_bucket_key(self.settings), value)
  ```
- `_buckets`: `return [(f"pub:{self._ident(ip)}", public)]`; el cubo por IP pasa a
  ```python
          buckets = (
              [(f"api:ip:{self._ident(ip)}", self.settings.rate_limit_ip_per_minute)]
              if info.reliable
              else []
          )
  ```
  y las tres últimas ramas:
  ```python
          if session:
              buckets.append(
                  (f"api:session:{self._ident(session)}", self.settings.rate_limit_per_minute)
              )
          elif token:
              buckets.append((f"api:token:{self._ident(token)}", self.settings.rate_limit_per_minute))
          elif info.reliable:
              buckets.append((f"api:anon:{self._ident(ip)}", self.settings.rate_limit_per_minute))
  ```
  `("public:unreliable", public * 10)` queda igual (sin identificador).
- Método estático nuevo, antes de `__call__`:
  ```python
      @staticmethod
      async def _unavailable(send) -> None:
          body = b'{"detail":"Servicio no disponible: falta la clave de los limites de peticiones"}'
          await send(
              {
                  "type": "http.response.start",
                  "status": 503,
                  "headers": [
                      (b"content-type", b"application/json"),
                      (b"content-length", str(len(body)).encode()),
                  ],
              }
          )
          await send({"type": "http.response.body", "body": body})
  ```
- En `__call__`, reemplazar `for key, limit in self._buckets(request, path):` por:
  ```python
          try:
              buckets = self._buckets(request, path)
          except crypto.CryptoUnavailable:
              log.event("ratelimit_bucket_key_missing", level=40)
              await self._unavailable(send)
              return
          for key, limit in buckets:
  ```
  (el cuerpo del `for` no cambia). La derivación ocurre en `_buckets`, **antes** de cobrar ningún cubo: con 503 no se toca Redis.

`tests/test_no_plain_email_sha256.py`: borrar de `ALLOWED` la línea `("backend/app/core/ratelimit.py", "_digest"),` (`:19`). Es el único cambio permitido en ese archivo: `test_sin_sha256_fuera_de_la_lista_blanca` exige `ALLOWED <= set(found)`.

`docs/security.md`: justo después del párrafo del «Control» del bloqueo de login (el que contiene «Rotarla solo reinicia los contadores», `:97-…`), agregar un punto aparte: «**Límite general de peticiones.** Las claves `ratelimit:*` de Redis (IP, cookie de sesión, `X-API-Token`) llevan `HMAC-SHA256(clave, valor)` truncado a 40 hex, con una subclave distinta de la del login (`api-ratelimit`); el volcado de Redis no expone IPs ni permite adivinar el `API_TOKEN` por diccionario. La clave sale de `SECRETS_KEY` (o, si falta, de `SUPPRESSION_HMAC_KEY`). Sin ninguna de las dos, `/api/*` responde 503 en vez de contar con valores en claro o de dejar de limitar; con `RATE_LIMIT_PER_MINUTE=0` no hace falta clave. Los cubos viven 65 s: tras desplegar, los contadores arrancan en cero.»

`CHANGELOG.md`: nueva sección encima de la primera `## [Sin publicar]`: `## [Sin publicar] — \`fix-ratelimit-ip\` (2026-11-14)` con una viñeta: «El límite de peticiones identifica IP, sesión y token con HMAC-SHA256 (subclave `api-ratelimit`) en vez de IP en claro o SHA-256 plano en las claves de Redis; sin clave responde 503 (falla cerrado).»

Test de aceptación (archivo completo, listo para pegar):

```python
"""Límite de peticiones: Redis no ve la IP, la cookie ni el token (ni su SHA-256 plano)."""

import hashlib

import fakeredis
import pytest
from app import main as main_module
from app.core import crypto
from app.core.config import Settings
from app.core.database import get_db
from fastapi.testclient import TestClient

IP = "203.0.113.7"
OTHER_IP = "203.0.113.8"
SESSION = "valor-de-cookie-obviamente-falso"
TOKEN = "valor-de-token-obviamente-falso"
WINDOW = 1020 // 60  # el reloj del limitador va fijo en 1020 s
URL = "/api/businesses"


def _plain(value: str) -> list[str]:
    """Los digests viejos (SHA-256 plano, completo y truncado) que ya no pueden aparecer."""
    full = hashlib.sha256(value.encode()).hexdigest()
    return [full, full[:32], full[:40]]


def _app(db, redis, **overrides):
    settings = Settings(app_env="development", **overrides)
    app = main_module.create_app(settings, redis_client=redis)
    app.state.rate_limiter.clock = lambda: 1020.0
    app.dependency_overrides[get_db] = lambda: db
    return app, settings


def _ident(settings, value):
    return crypto.bucket_id(crypto.ratelimit_bucket_key(settings), value)


def _dump(redis) -> str:
    return " ".join(redis.keys("*"))


def test_las_claves_ip_y_anonimo_llevan_hmac_y_no_la_ip(db):
    redis = fakeredis.FakeRedis(decode_responses=True)
    app, settings = _app(db, redis, rate_limit_per_minute=100)
    with TestClient(app, client=(IP, 5000)) as c:
        c.get(URL)
    ident = _ident(settings, IP)
    assert sorted(redis.keys("ratelimit:*")) == sorted(
        [f"ratelimit:api:ip:{ident}:{WINDOW}", f"ratelimit:api:anon:{ident}:{WINDOW}"]
    )
    blob = _dump(redis)
    assert IP not in blob
    assert not any(p in blob for p in _plain(IP))


def test_la_ruta_publica_cuenta_por_hmac_de_la_ip(db):
    redis = fakeredis.FakeRedis(decode_responses=True)
    app, settings = _app(db, redis, rate_limit_public_per_minute=5)
    with TestClient(app, client=(IP, 5000)) as c:
        c.get("/api/auth/login")
    assert redis.keys("ratelimit:*") == [f"ratelimit:pub:{_ident(settings, IP)}:{WINDOW}"]
    blob = _dump(redis)
    assert IP not in blob
    assert not any(p in blob for p in _plain(IP))


@pytest.mark.parametrize(
    ("headers", "prefix", "value"),
    [
        ({"Cookie": f"lf_session={SESSION}"}, "api:session", SESSION),
        ({"X-API-Token": TOKEN}, "api:token", TOKEN),
    ],
)
def test_sesion_y_token_se_cuentan_por_hmac_no_por_sha256_plano(db, headers, prefix, value):
    redis = fakeredis.FakeRedis(decode_responses=True)
    app, settings = _app(db, redis, rate_limit_per_minute=100)
    with TestClient(app, client=(IP, 5000)) as c:
        c.get(URL, headers=headers)
    assert f"ratelimit:{prefix}:{_ident(settings, value)}:{WINDOW}" in redis.keys("ratelimit:*")
    blob = _dump(redis)
    assert value not in blob
    assert IP not in blob
    assert not any(p in blob for p in _plain(value) + _plain(IP))


def test_el_limite_por_ip_sigue_separando_a_cada_cliente(db):
    redis = fakeredis.FakeRedis(decode_responses=True)
    app, _ = _app(db, redis, rate_limit_per_minute=100, rate_limit_ip_per_minute=2)
    with TestClient(app, client=(IP, 5000)) as one, TestClient(app, client=(OTHER_IP, 5000)) as two:
        codes = [one.get(URL).status_code for _ in range(3)]
        other = two.get(URL).status_code
    assert codes[2] == 429
    assert 429 not in codes[:2]
    assert other != 429


def test_sin_ninguna_clave_falla_cerrado_con_503_y_no_cuenta_nada(db):
    redis = fakeredis.FakeRedis(decode_responses=True)
    app, _ = _app(db, redis, secrets_key="", suppression_hmac_key="", rate_limit_per_minute=100)
    with TestClient(app, client=(IP, 5000)) as c:
        res = c.get(URL)
        public = c.get("/api/auth/login")
        health = c.get("/health")
    assert res.status_code == 503
    assert public.status_code == 503
    assert res.headers["x-request-id"]
    assert IP not in res.text
    assert redis.keys("*") == []
    assert health.status_code == 200  # /health no cuenta: sigue exento


def test_con_el_limite_apagado_no_hace_falta_clave(db):
    redis = fakeredis.FakeRedis(decode_responses=True)
    app, _ = _app(db, redis, secrets_key="", suppression_hmac_key="", rate_limit_per_minute=0)
    with TestClient(app, client=(IP, 5000)) as c:
        assert c.get(URL).status_code != 503
    assert redis.keys("*") == []
```

Verificación:
- Rojo: `bash $S/verificar.sh fix-ratelimit-ip 2 --rojo 'env -i HOME="$HOME" PATH=/usr/bin:/bin REDIS_URL=redis://127.0.0.1:1/0 .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_ratelimit_ip_privacy.py'` (con la Tarea 1 ya aplicada: 5 fallos, las claves llevan la IP en claro y sin clave no hay 503; los otros 2 tests son guardas que ya pasan).
- Verde: `bash $S/verificar.sh fix-ratelimit-ip 2 'env -i HOME="$HOME" PATH=/usr/bin:/bin REDIS_URL=redis://127.0.0.1:1/0 .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_ratelimit_ip_privacy.py tests/test_ratelimit_bucket_keys.py tests/test_ratelimit.py tests/test_no_plain_email_sha256.py tests/test_login_bucket_integration.py tests/test_auth_routes.py tests/test_auth_fixes_r1.py tests/test_auth_fixes_r2.py tests/test_auth_fixes_r3.py'`
- Salida esperada: sin fallos; `test_ratelimit_ip_privacy.py` con al menos 7 passed.

Criterios de aceptación: `ratelimit.py` no contiene `hashlib` ni `_digest` (comprobado el 2026-11-14: hoy esas palabras aparecen solo en el `import` y en la definición/uso del código a retirar, no en comentarios, así que `grep -nE "hashlib|_digest" backend/app/core/ratelimit.py` debe salir vacío); ninguna clave `ratelimit:*` lleva la IP, la cookie, el token ni su SHA-256; `test_ratelimit.py` pasa **sin cambios**; `test_no_plain_email_sha256.py` pasa con `ALLOWED` sin `ratelimit.py`; sin claves, `/api/*` con límite activo da 503 sin tocar Redis, y con `RATE_LIMIT_PER_MINUTE=0` no.

Commit: `git commit --only -- backend/app/core/ratelimit.py tests/test_no_plain_email_sha256.py docs/security.md CHANGELOG.md tests/test_ratelimit_ip_privacy.py`

## Verificación final (antes de `revisar`)

```bash
bash $S/verificar.sh fix-ratelimit-ip final 'env -i HOME="$HOME" PATH=/usr/bin:/bin REDIS_URL=redis://127.0.0.1:1/0 .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore -m "not e2e and not perf and not docker"'
bash $S/verificar.sh fix-ratelimit-ip final '.venv/bin/python -m ruff check backend tests scripts && .venv/bin/python -m ruff format --check backend tests scripts'
bash $S/verificar.sh fix-ratelimit-ip final 'red-team-fuzzer .'
bash $S/verificar.sh fix-ratelimit-ip final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh fix-ratelimit-ip final 'gitleaks dir --no-banner --redact tests/test_ratelimit_ip_privacy.py && gitleaks dir --no-banner --redact tests/test_ratelimit_bucket_keys.py'
```

Todos tienen que salir 0 (la suite completa tarda unos 5-7 minutos). `git status --short` limpio salvo `.venv/` y `data/` ignorados (y `SOURCES.txt` restaurado). `git log --oneline origin/bugfix/coolify-supabase-integracion..HEAD` muestra un commit por tarea más correcciones, sin atribución a IA.

## Fuera de alcance

- Todo lo marcado «FUERA» en el inventario del Diagnóstico 6 (digests de tokens aleatorios, ids de usuario, caché de búsquedas, teléfonos públicos de negocios en memoria, log del proxy).
- Rotación de `SECRETS_KEY` o `SUPPRESSION_HMAC_KEY`; migrar o limpiar claves `ratelimit:*` viejas (caducan en 65 s).
- Cambiar `FakeRedis` de `tests/test_ratelimit.py`, `tests/conftest.py`, variables de entorno nuevas, `docs/configuration.md`, el frontend, los workflows.
- `push`, PR, merge, despliegue.

PLAN_LISTO
