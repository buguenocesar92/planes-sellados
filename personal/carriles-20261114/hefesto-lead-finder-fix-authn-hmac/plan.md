# Plan sellado — Carril único `fix-authn-hmac`: cubos de intentos de login con HMAC-SHA256 y subclave propia

- **Repo:** `hefesto-lead-finder` (Hefesto / KraftDo SpA, cuenta `buguenocesar92`). Nada municipal.
- **Worktree:** `/tmp/ai-worktrees/hefesto-lead-finder-antigravity-fix-authn-hmac` · **Rama:** `bugfix/antigravity-authn-hmac` · **Base:** `origin/bugfix/coolify-supabase-integracion` (`3373dfb`, ya con los PR #14 y #15).
- **Constructor:** Antigravity (Gemini). **Revisión:** otra casa que el constructor: `ARQUITECTO_CADENA=codex,claude` (nunca Gemini). No es zona sensible de datos (claves efímeras de Redis), pero toca autenticación: la aprobación de Codex vale, y si Codex no tiene cuota la da Claude.
- **Vectores:** calculados el 2026-11-14 con `vectores.py` (junto a este plan; `python3 -I vectores.py`, solo biblioteca estándar). Implementa HMAC-SHA256 dos veces (`hmac` de la stdlib y RFC 2104 a mano sobre `hashlib.sha256`), comprueba que coinciden y que el resultado difiere del SHA-256 plano.

## Diagnóstico

Leído en el worktree (`3373dfb`).

1. **El hallazgo se confirma.** `backend/app/api/authn.py:122-123`: `_h(value)` = `hashlib.sha256(value.encode()).hexdigest()[:40]`, sin clave. Se usa en `_login_keys` (`:126-136`) para tres claves de Redis: `login:e:{_h(email)}` (`:130`), `login:ei:{_h(email)}:{_h(ip)}` (`:134`) y `login:ip:{_h(ip)}` (`:135`), y en `login_counter_patterns` (`:158-160`: `login:e:{_h(email)}` y `login:ei:{_h(email)}:*`). Un volcado de Redis o un log de claves permite recuperar por diccionario **tanto el correo como la IP** (un SHA-256 plano de una IPv4 se prueba entero en minutos): el hallazgo original menciona solo el correo, pero `_h(ip)` es el mismo defecto y se corrige con el mismo cambio. Las claves caducan a los 15 min (`FAILURE_WINDOW`, `:43`), por eso la exposición es menor.
2. **Quién llama.** `login` (`:207-237`) llama `_login_keys` en `:220`, **fuera** del `try` que traduce errores de Redis a 503 (`:232-237`). `login_counter_patterns` lo usa solo `backend/app/cli.py:912,920` (`user-unlock`), que recibe `normalize_email` y recorre Redis con `scan_iter`. Otros usos de `_h`: `tests/test_auth_fixes_r3.py:73` (`authn._h('ana@example.cl')` para localizar la clave del cubo). Nada más en `backend/` ni `docs/` menciona `_h` ni las claves `login:`.
3. **`core/crypto.py`** ya trae `derived_key(settings, purpose)` = `HMAC-SHA256(SECRETS_KEY, "leadfinder:{purpose}:v1")` o `None` sin `SECRETS_KEY` (`:87-92`) y `suppression_key(settings)` (`:49-58`, `CryptoUnavailable` si falta o es inválida). `import hashlib, hmac` ya están (`:11-12`).
4. **Cómo trata hoy el repo la falta de `SECRETS_KEY`.** Es **opcional**: `config.py:113` (`secrets_key: str = ""`, «vacía = OAuth deshabilitado»). `ip_hash` degrada a `None` (no guarda nada, `crypto.py:95-100`), TOTP `setup` da 503 (`docs/security.md:91-92`), la integración Meta queda deshabilitada. **El login funciona sin ella** y los tests la dejan vacía (`tests/conftest.py:1-9` no la define). En cambio `SUPPRESSION_HMAC_KEY` sí es obligatoria: `main.py:52-65` impide arrancar fuera de `APP_ENV=development` sin ella (y `conftest.py:8-10` fija una de prueba).
5. **Por qué no sirven las dos salidas obvias sin `SECRETS_KEY`:** (a) *fallar cerrado siempre* dejaría **sin login** a cualquier despliegue que hoy no tenga `SECRETS_KEY` (es opcional) y rompería la mayoría de la suite; (b) *clave aleatoria por proceso* haría que cada worker de uvicorn tuviera su propia numeración de cubos (el límite de 5 intentos se multiplicaría por el número de workers: un rate limit de facto desactivado) y que `leadfinder user-unlock` (otro proceso) no encontrara nunca los cubos que debe borrar.
6. **Tests que fijan hoy el comportamiento** (se comprobó el 2026-11-14 con la suite base): `tests/test_auth_fixes_r1.py:170-192` (`user-unlock` borra los cubos y el login vuelve a 200: sigue verde sin cambios porque `login_counter_patterns` y el login usan la misma clave), `tests/test_auth_fixes_r3.py:73` (usa `authn._h`: **hay que cambiarlo**), `tests/test_ratelimit.py:348-361` (claves literales `login:e:x`/`login:e:old`, solo prueban `_count_attempt`/`incr_with_ttl`: no cambian). `tests/test_no_plain_email_sha256.py:13-23` trae `("backend/app/api/authn.py", "_h")` en `ALLOWED` con un comentario que dice «Pendiente fuera de este plan»: hay que quitarlo (el propio test exige `ALLOWED <= set(found)`, `:62`, así que dejarlo rompe la suite apenas desaparezca el SHA-256).
7. **Candado y `hashlib`.** El candado AST (`tests/test_no_plain_email_sha256.py:26-47`) solo marca llamadas `hashlib.sha256(...)`/`hashlib.new(...)` e `from hashlib import sha256`; `hmac.new(k, m, hashlib.sha256)` (el `sha256` es un argumento, no una llamada) **no** se marca (`:79` lo comprueba). `authn.py` usa `hashlib` solo en `_h` (`:16`, `:123`): el import desaparece.
8. **Fuera de este hallazgo, mismo patrón menor** (se reporta, no se toca): `core/ratelimit.py:160` guarda la IP **en claro** en `api:ip:{ip}` (y `_digest` de `:99-100` es un SHA-256 de tokens de sesión/API, que son aleatorios).
9. **Entorno de pruebas.** `tests/conftest.py:1-10` fija el entorno antes de importar la app (`APP_ENV=development`, `SUPPRESSION_HMAC_KEY` de prueba = bytes 0..31, sin `SECRETS_KEY`); el fixture `auth_redis` (`:69-76`) es un fakeredis. `tests/test_auth_fixes_r2.py:19-31` define `env` (fija `SECRETS_KEY` a una clave Fernet aleatoria, limpia `get_settings` y permite sobrescribir otras variables) y `tests/test_auth_routes.py:282-296` `rotating_ip` (fija o rota la IP «fiable»).
10. **Comprobado el 2026-11-14** en este worktree (`uv venv --python 3.12 .venv` + `uv pip install -e '.[dev]'`, `mkdir -p data`): `el comando de la «Verificación final» sobre la base limpia sale 0 con **1862 passed, 17 skipped, 116 deselected en 406 s** (con `-o addopts=""` para ver el resumen; `REDIS_URL` a un puerto cerrado garantiza que nada llegue a un Redis real). Los dos archivos de tests de este plan se ejecutaron contra la base sin cambios: fallan (rojo) por `AttributeError: module 'app.core.crypto' has no attribute 'login_bucket_key'` los unitarios y por claves con SHA-256 plano / `user-unlock` que sale 0 sin claves los de integración. Con la implementación del plan aplicada de forma provisional (luego retirada del worktree: el redactor no deja código de producción) los dos archivos nuevos, `test_no_plain_email_sha256.py`, `test_auth_routes.py`, `test_auth_fixes_r1.py`, `r2`, `r3` y `test_ratelimit.py` dieron **105 passed**, la suite completa dio **1873 passed, 17 skipped, 116 deselected en 358 s** (1862 + 11 nuevos) y `ruff check` y `ruff format --check` salieron limpios. Ningún test necesita contenedores ni bases reales.`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son dos funciones puras de 3 líneas en `core/crypto.py` y un cambio de llamada en `authn.py`; no hay familias de algoritmos ni acoplamiento que un patrón desate.

## Decisiones de diseño

- **Primitiva:** `bucket_id(key, value)` = `hex(HMAC-SHA256(key, value))[:40]`. Mismo largo (40 hex) y mismo formato de clave de Redis que antes (`login:e:<id>`, `login:ei:<id>:<id>`, `login:ip:<id>`): el comportamiento observable del rate limit no cambia (comparación, TTL, ventana, patrón de `user-unlock`). Correo e IP usan la misma clave y el mismo `bucket_id`; el prefijo de la clave de Redis (`e`, `ei`, `ip`) ya las separa y un correo (lleva `@`) no puede coincidir con una IP.
- **Clave: `login_bucket_key(settings)`.**
  1. Si hay `SECRETS_KEY`: `derived_key(settings, "login-attempts")` = `HMAC(SECRETS_KEY, "leadfinder:login-attempts:v1")`. Es lo que pidió el dueño: la clave es efímera, así que si `SECRETS_KEY` rota solo se reinician los contadores (las ventanas son de 15 min; el peor caso es que un atacante en plena ráfaga gane un ciclo de intentos de una vez por rotación).
  2. Si **no** hay `SECRETS_KEY` (es opcional, ver Diagnóstico 4): una subclave de `SUPPRESSION_HMAC_KEY`, que es obligatoria en producción: `HMAC(clave_supresión, "leadfinder:login-attempts:suppression-root:v1")`. Etiqueta distinta a la del caso 1 y nunca la clave de supresión tal cual (el MAC de login no revela nada de ella). Es estable entre workers y entre el servidor y la CLI, así que el límite de intentos y `user-unlock` funcionan igual que hoy. Rotar `SUPPRESSION_HMAC_KEY` ya está prohibido hasta que exista un plan de rotación; si ocurriera, solo se reinician contadores.
  3. Si no hay ninguna de las dos (solo posible en desarrollo, porque en producción la API no arranca sin la de supresión): **falla cerrado**: `CryptoUnavailable` y el login responde **503** («Servicio de sesiones no disponible…», el mismo de Redis caído) **antes de contar nada**; `user-unlock` sale con código 1. **Nunca** cae al SHA-256 plano ni desactiva el límite. El mensaje de error nombra las variables, nunca valores.
- **`login_counter_patterns(email, settings)`** recibe `settings` (la CLI pasa `get_settings()`); es el único cambio de firma pública y su único llamador está en este plan.
- **Sin migración ni runbook:** las claves viejas (`login:*:<sha256>`) caducan solas en 15 min tras el despliegue (la ventana). Durante esos minutos los contadores arrancan en cero: un atacante en plena ráfaga gana, a lo sumo, una ventana de intentos una vez. Se acepta y se dice. `user-unlock` ejecutado inmediatamente después de desplegar no borra cubos viejos (caducan igual).

## Preparación del worktree (ya hecha por el redactor; el constructor no instala nada)

`git rev-parse --show-toplevel` debe imprimir `/tmp/ai-worktrees/hefesto-lead-finder-antigravity-fix-authn-hmac`. `.venv/` y `data/` ya existen y están en `.gitignore`. Si falta `.venv`, el constructor escribe `bloqueo.md`.

## Reglas para el constructor (valen para todas las tareas)

- Trabajar solo en `/tmp/ai-worktrees/hefesto-lead-finder-antigravity-fix-authn-hmac`. Nunca en `~/Dev/personal/hefesto-lead-finder` (tiene trabajo ajeno sin commitear). Git siempre como `git -c core.fsmonitor=false -c core.hooksPath=/dev/null`.
- **Prohibido** tocar o consultar contenedores, redes o volúmenes de Docker, abrir `.env`, `*.env`, `deploy/prueba.env` o cualquier archivo de entorno o credenciales, y conectarse a cualquier Postgres o Redis. Los tests corren solo con SQLite en `tmp_path` y fakeredis.
- Comando de tests (todas las tareas), desde la raíz del worktree:
  `env -i HOME="$HOME" PATH=/usr/bin:/bin REDIS_URL=redis://127.0.0.1:1/0 .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore <archivos>`
- TDD: primero el test (rojo con `bash $S/verificar.sh fix-authn-hmac <N> --rojo '<cmd>'`), después el código mínimo, después el verde con `bash $S/verificar.sh fix-authn-hmac <N> '<cmd>'`.
- Un commit local por tarea: `git commit --only -- <rutas>`. Mensaje en español con el porqué. **Sin `Co-Authored-By` ni atribución a IA.** Nunca `--no-verify`, `--amend`, `rebase` ni `squash`.
- No tocar nada fuera de los archivos listados en cada tarea. No tocar `.superpowers/` (salvo `bloqueo.md` y `desviaciones.md`), `~/.claude`, `~/.config-claude` ni el arnés de revisión. No `push`, PR, merge ni instalar nada.
- Si falta un archivo que el plan no lista y el cambio es de una línea y obvio, hazlo, anótalo en `.superpowers/minimax/fix-authn-hmac/desviaciones.md` (archivo, línea, motivo) y continúa; solo detente con `bloqueo.md` si exige una decisión de diseño.
- Solo biblioteca estándar para la criptografía (`hmac`, `hashlib`). Ninguna dependencia nueva. Ningún correo, IP, clave ni digest en mensajes de error, excepciones ni logs.
- Los tests de este plan son el contrato: se pueden formatear y ajustar lo mínimo que pida el linter, pero **no** se pueden cambiar, quitar ni debilitar casos, vectores ni aserciones. Si un vector parece equivocado, `bloqueo.md` con la evidencia; no se edita el vector. No se edita `tests/conftest.py`.
- Ruff: `line-length = 100`, `select = E,F,I,UP,B`; el código nuevo pasa `ruff check` y `ruff format --check` (`.venv/bin/python -m ruff ...`).

## Tarea 1

**Clave de los cubos de login y primitiva `bucket_id` en `core/crypto.py` (todavía sin usarlas).**

Archivos: `backend/app/core/crypto.py`, `tests/test_login_bucket_keys.py` (nuevo). Nada más.

Contrato (agregar al final de `crypto.py`, sin tocar lo existente):

```python
def login_bucket_key(settings: Settings) -> bytes:
    """Clave HMAC de los cubos de intentos de login (claves de Redis efímeras, 15 min).

    ``derived_key(settings, "login-attempts")`` si hay SECRETS_KEY; si no, una subclave de
    SUPPRESSION_HMAC_KEY (obligatoria en producción) con etiqueta propia. Sin ninguna válida lanza
    CryptoUnavailable: nunca cae al SHA-256 plano ni desactiva el límite. El mensaje no lleva
    valores."""
    key = derived_key(settings, "login-attempts")
    if key is not None:
        return key
    try:
        _, root = suppression_key(settings)
    except CryptoUnavailable:
        raise CryptoUnavailable(
            "ni SECRETS_KEY ni SUPPRESSION_HMAC_KEY son válidas: no hay clave para los "
            "contadores de login"
        ) from None
    return hmac.new(root, b"leadfinder:login-attempts:suppression-root:v1", hashlib.sha256).digest()


def bucket_id(key: bytes, value: str) -> str:
    """Identificador de cubo: hex(HMAC-SHA256(key, value))[:40] (mismo largo que el SHA-256
    truncado anterior). Un volcado de Redis no permite recuperar el correo ni la IP."""
    return hmac.new(key, value.encode(), hashlib.sha256).hexdigest()[:40]
```

Actualizar también el docstring del módulo (`:1-9`) con una viñeta: «`login_bucket_key` / `bucket_id`: cubos de intentos de login».

Test de aceptación (archivo completo, listo para pegar; los vectores salen de `vectores.py`):

```python
"""Clave y primitiva de los cubos de intentos de login: HMAC-SHA256 con subclave propia."""

import hashlib

import pytest
from app.core import crypto
from app.core.config import Settings

SECRETS = "clave-de-prueba-obviamente-falsa"
SUPPRESSION_HEX = bytes(range(32)).hex()
PRIMARY_KEY = "64b4fce7439861e1a628982b3adc37e63fea982ce2d9f9f310bd6a01842d9a6a"
FALLBACK_KEY = "ffcbb746ac35610a6bc0b47a21edf5121f136700ef954f07842ad88d3eb75486"
ANA_PRIMARY = "7daef4b21b786f0e0d7f7dec49200bd1b1be2b47"
IP_PRIMARY = "732bf976a437eb21adda0944a43c34c3c4e04b10"
ANA_FALLBACK = "dd4cf6c40dcdbb12df423d29e14dabb0155c852f"
IP_FALLBACK = "570e90a5ed0145b573f7205744af489144617d40"


def _plain(value: str) -> str:
    """El digest viejo (SHA-256 plano truncado) que ya no puede aparecer en Redis."""
    return hashlib.sha256(value.encode()).hexdigest()[:40]


# --- clave y primitiva (unitarios) ---------------------------------------------------------------


def test_la_clave_primaria_deriva_de_secrets_key():
    settings = Settings(secrets_key=SECRETS, suppression_hmac_key=SUPPRESSION_HEX)
    assert crypto.login_bucket_key(settings).hex() == PRIMARY_KEY
    assert crypto.login_bucket_key(settings) == crypto.derived_key(settings, "login-attempts")


def test_sin_secrets_key_usa_una_subclave_de_la_clave_de_supresion():
    settings = Settings(secrets_key="", suppression_hmac_key=SUPPRESSION_HEX)
    key = crypto.login_bucket_key(settings)
    assert key.hex() == FALLBACK_KEY
    assert key != bytes.fromhex(SUPPRESSION_HEX)  # nunca la clave de supresión tal cual


@pytest.mark.parametrize("bad", ["", "   ", "zz" * 32, SUPPRESSION_HEX[:62]])
def test_sin_ninguna_clave_valida_falla_cerrado_sin_filtrar_valores(bad):
    with pytest.raises(crypto.CryptoUnavailable) as exc:
        crypto.login_bucket_key(Settings(secrets_key="", suppression_hmac_key=bad))
    assert "SECRETS_KEY" in str(exc.value)
    if len(bad.strip()) >= 4:
        assert bad.strip() not in str(exc.value)


def test_bucket_id_vectores_y_formato():
    primary = bytes.fromhex(PRIMARY_KEY)
    fallback = bytes.fromhex(FALLBACK_KEY)
    assert crypto.bucket_id(primary, "ana@example.cl") == ANA_PRIMARY
    assert crypto.bucket_id(primary, "203.0.113.7") == IP_PRIMARY
    assert crypto.bucket_id(fallback, "ana@example.cl") == ANA_FALLBACK
    assert crypto.bucket_id(fallback, "203.0.113.7") == IP_FALLBACK
    assert len(ANA_PRIMARY) == 40
    assert crypto.bucket_id(primary, "ana@example.cl") != _plain("ana@example.cl")
    assert crypto.bucket_id(primary, "a@x.cl") == crypto.bucket_id(primary, "a@x.cl")
    assert crypto.bucket_id(primary, "a@x.cl") != crypto.bucket_id(primary, "b@x.cl")
```

Verificación:
- Rojo: `bash $S/verificar.sh fix-authn-hmac 1 --rojo 'env -i HOME="$HOME" PATH=/usr/bin:/bin REDIS_URL=redis://127.0.0.1:1/0 .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_login_bucket_keys.py'` (falla por `AttributeError: module 'app.core.crypto' has no attribute 'login_bucket_key'`).
- Verde: `bash $S/verificar.sh fix-authn-hmac 1 'env -i HOME="$HOME" PATH=/usr/bin:/bin REDIS_URL=redis://127.0.0.1:1/0 .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_login_bucket_keys.py tests/test_auth_totp.py tests/test_audit.py tests/test_suppression_key.py tests/test_no_plain_email_sha256.py'`
- Salida esperada: sin fallos; `test_login_bucket_keys.py` con al menos 7 passed (los parametrizados cuentan aparte).

Criterios de aceptación: vectores intactos; ningún mensaje de error contiene un valor de clave; `crypto.py` no gana ninguna llamada `hashlib.sha256(...)` (solo se usa como argumento de `hmac.new`).

Commit: `git commit --only -- backend/app/core/crypto.py tests/test_login_bucket_keys.py`

## Tarea 2

**`api/authn.py` y `user-unlock` usan los cubos HMAC; el candado deja de tener a `authn.py` en la lista blanca.**

Archivos: `backend/app/api/authn.py`, `backend/app/cli.py`, `tests/test_no_plain_email_sha256.py`, `tests/test_auth_fixes_r3.py` (solo `:73`), `docs/security.md`, `tests/test_login_bucket_integration.py` (nuevo).

Cambios exactos en `authn.py`:
- Quitar `import hashlib` (`:16`) y la función `_h` (`:122-123`).
- `_login_keys` (`:126-136`) pasa a:
  ```python
  def _login_keys(request: Request, settings: Settings, email: str) -> dict[str, str]:
      """(docstring actual sin cambios)"""
      key = crypto.login_bucket_key(settings)  # CryptoUnavailable si no hay clave: 503 en login

      def h(value: str) -> str:
          return crypto.bucket_id(key, value)

      keys = {"email": f"login:e:{h(email)}"}
      ip, reliable = client_ip_info(request, settings)
      if reliable:
          # Prefijo por email: ``user-unlock`` puede borrar los cubos email+IP de una cuenta.
          keys["email_ip"] = f"login:ei:{h(email)}:{h(ip)}"
          keys["ip"] = f"login:ip:{h(ip)}"
      return keys
  ```
- `login_counter_patterns(email: str, settings: Settings) -> list[str]`: `key = crypto.login_bucket_key(settings)` y `mail = crypto.bucket_id(key, email)`; devuelve `[f"login:e:{mail}", f"login:ei:{mail}:*"]`. Docstring: añade «CryptoUnavailable sin clave».
- En `login` (`:220`), reemplazar `keys = _login_keys(request, settings, email)` por:
  ```python
  try:
      keys = _login_keys(request, settings, email)
  except crypto.CryptoUnavailable:
      log.event("login_bucket_key_missing", level=40)
      raise _unavailable() from None
  ```
  (antes de contar ningún intento: falla cerrado).
- Docstring del módulo (`:1-14`): agregar a la frase de los intentos «(los cubos se nombran con HMAC-SHA256 del email/IP, `core.crypto.login_bucket_key`)».

`backend/app/cli.py` (`:912,920`): `login_counter_patterns(email, get_settings())` (en `user_unlock`; `get_settings` ya está importado y usado en `:915`). No capturar `CryptoUnavailable`: `guarded` la convierte en `Error: CryptoUnavailable: ...` y código 1 (lo fija el test).

`tests/test_no_plain_email_sha256.py`: borrar de `ALLOWED` la entrada `("backend/app/api/authn.py", "_h")` **y las dos líneas de comentario** que la preceden (`:20-21`); en el docstring (`:3-5`) cambiar «o claves efímeras de Redis» por nada (los demás son tokens o nonces aleatorios). Es el único cambio permitido en ese archivo y su razón de ser: `test_sin_sha256_fuera_de_la_lista_blanca` exige `ALLOWED <= set(found)`.

`tests/test_auth_fixes_r3.py:73`: reemplazar
`key = f"login:e:{authn._h('ana@example.cl')}"` por
`key = f"login:e:{crypto.bucket_id(crypto.login_bucket_key(get_settings()), 'ana@example.cl')}"`
(`crypto` y `get_settings` ya están importados en ese archivo, `:11-12`; `authn` sigue usándose en `:183,189`: el import se queda).

`docs/security.md` (sección «Bloqueo de login…», tras la frase que enumera los tres cubos): añadir «Las claves de Redis de los cubos llevan `HMAC-SHA256(clave, email|IP)` truncado a 40 hex, no el correo ni su SHA-256: un volcado de Redis no permite recuperar correos ni IPs por diccionario. La clave se deriva de `SECRETS_KEY` (o, si falta, de `SUPPRESSION_HMAC_KEY`); sin ninguna de las dos el login responde 503 y `user-unlock` falla. Rotarla solo reinicia los contadores.»

Test de aceptación (archivo completo, listo para pegar):

```python
# ruff: noqa: F811 - los fixtures importados se reciben como argumentos
"""Login y ``user-unlock`` con cubos HMAC: Redis no ve el correo, la IP ni su SHA-256 plano."""

import hashlib

from app import cli
from app.core import crypto
from app.core.config import get_settings
from app.services.pipeline import state
from sqlalchemy.orm import sessionmaker
from test_auth_fixes_r2 import env  # noqa: F401
from test_auth_routes import login, make, rotating_ip  # noqa: F401
from typer.testing import CliRunner

FALLBACK_KEY = "ffcbb746ac35610a6bc0b47a21edf5121f136700ef954f07842ad88d3eb75486"
ANA_FALLBACK = "dd4cf6c40dcdbb12df423d29e14dabb0155c852f"
IP_FALLBACK = "570e90a5ed0145b573f7205744af489144617d40"


def _plain(value: str) -> str:
    """El digest viejo (SHA-256 plano truncado) que ya no puede aparecer en Redis."""
    return hashlib.sha256(value.encode()).hexdigest()[:40]


def test_las_claves_de_redis_no_llevan_sha256_plano_ni_el_correo(
    client, db, env, auth_redis, rotating_ip
):
    rotating_ip["fixed"] = "203.0.113.7"
    make(db, "ana@example.cl")
    assert login(client, password="clave-equivocada-1").status_code == 401
    key = crypto.login_bucket_key(get_settings())
    mail = crypto.bucket_id(key, "ana@example.cl")
    ip = crypto.bucket_id(key, "203.0.113.7")
    assert sorted(auth_redis.keys("login:*")) == sorted(
        [f"login:e:{mail}", f"login:ei:{mail}:{ip}", f"login:ip:{ip}"]
    )
    blob = " ".join(auth_redis.keys("*"))
    for secret in (
        _plain("ana@example.cl"),
        _plain("203.0.113.7"),
        "ana@example.cl",
        "203.0.113.7",
    ):
        assert secret not in blob


def test_el_limite_de_intentos_sigue_igual_con_la_clave_de_respaldo(
    client, db, env, auth_redis, rotating_ip
):
    env(SECRETS_KEY="", LOGIN_PAIR_LIMIT="2", LOGIN_EMAIL_LIMIT="100", LOGIN_IP_LIMIT="100")
    rotating_ip["fixed"] = "203.0.113.7"
    make(db, "ana@example.cl")
    codes = [login(client, password="clave-equivocada-1").status_code for _ in range(3)]
    assert codes == [401, 401, 429]
    assert crypto.login_bucket_key(get_settings()).hex() == FALLBACK_KEY
    assert f"login:e:{ANA_FALLBACK}" in auth_redis.keys("login:*")
    assert f"login:ip:{IP_FALLBACK}" in auth_redis.keys("login:*")


def test_sin_ninguna_clave_el_login_falla_cerrado_y_no_cuenta_nada(
    client, db, env, auth_redis, rotating_ip
):
    env(SECRETS_KEY="", SUPPRESSION_HMAC_KEY="")
    rotating_ip["fixed"] = "203.0.113.7"
    make(db, "ana@example.cl")
    res = login(client)  # incluso con la clave correcta
    assert res.status_code == 503
    assert "ana@example.cl" not in res.text
    assert auth_redis.keys("login:*") == []


def test_user_unlock_sin_ninguna_clave_falla_sin_borrar_nada(db, env, auth_redis, monkeypatch):
    env(SECRETS_KEY="", SUPPRESSION_HMAC_KEY="")
    monkeypatch.setattr(cli, "SessionLocal", sessionmaker(db.get_bind(), expire_on_commit=False))
    monkeypatch.setattr(state, "_redis_client", auth_redis)
    auth_redis.set("login:e:conservar", 3)
    res = CliRunner().invoke(cli.app, ["user-unlock", "--email", "ana@example.cl"])
    assert res.exit_code == 1
    assert "ana@example.cl" not in res.output
    assert auth_redis.get("login:e:conservar") == "3"
```

Verificación:
- Rojo: `bash $S/verificar.sh fix-authn-hmac 2 --rojo 'env -i HOME="$HOME" PATH=/usr/bin:/bin REDIS_URL=redis://127.0.0.1:1/0 .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_login_bucket_integration.py'` (los tests de Redis fallan por claves con SHA-256 plano y `user-unlock` sin claves no falla).
- Verde: `bash $S/verificar.sh fix-authn-hmac 2 'env -i HOME="$HOME" PATH=/usr/bin:/bin REDIS_URL=redis://127.0.0.1:1/0 .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_login_bucket_integration.py tests/test_login_bucket_keys.py tests/test_no_plain_email_sha256.py tests/test_auth_routes.py tests/test_auth_fixes_r1.py tests/test_auth_fixes_r2.py tests/test_auth_fixes_r3.py tests/test_ratelimit.py'`
- Salida esperada: sin fallos; `test_login_bucket_integration.py` con al menos 4 passed.

Criterios de aceptación: `grep -n "hashlib" backend/app/api/authn.py` sin resultados; ninguna clave de Redis `login:*` lleva el correo ni su SHA-256; el límite de intentos y `user-unlock` se comportan igual que antes; sin claves el login da 503 sin tocar Redis y `user-unlock` sale 1 sin borrar nada; `ALLOWED` ya no nombra `authn.py`.

Commit: `git commit --only -- backend/app/api/authn.py backend/app/cli.py tests/test_no_plain_email_sha256.py tests/test_auth_fixes_r3.py docs/security.md tests/test_login_bucket_integration.py`

## Verificación final (antes de `revisar`)

```bash
bash $S/verificar.sh fix-authn-hmac final 'env -i HOME="$HOME" PATH=/usr/bin:/bin REDIS_URL=redis://127.0.0.1:1/0 .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore -m "not e2e and not perf and not docker"'
bash $S/verificar.sh fix-authn-hmac final '.venv/bin/python -m ruff check backend tests scripts && .venv/bin/python -m ruff format --check backend tests scripts'
bash $S/verificar.sh fix-authn-hmac final 'red-team-fuzzer .'
bash $S/verificar.sh fix-authn-hmac final 'universal-pattern-detector --with-semgrep .'
```

Todos tienen que salir 0 (la suite completa tarda unos 5 minutos). `git status --short` limpio (salvo `.venv/` y `data/` ignorados). `git log --oneline origin/bugfix/coolify-supabase-integracion..HEAD` muestra un commit por tarea más correcciones, sin atribución a IA.

## Fuera de alcance

- `core/ratelimit.py:160`: `api:ip:{ip}` guarda la IP en claro en Redis (clave efímera). Mismo género de exposición, patrón distinto; se reporta para un plan aparte.
- Rotación de `SECRETS_KEY` o `SUPPRESSION_HMAC_KEY`; los demás SHA-256 de la lista blanca del candado (tokens y nonces aleatorios, huella TOTP).
- Migrar o limpiar las claves `login:*` viejas de Redis (caducan solas en 15 min).
- Cualquier cambio en la lista de supresión, el frontend, los workflows, `tests/conftest.py` o variables de entorno nuevas.
- `push`, PR, merge, despliegue.

PLAN_LISTO
