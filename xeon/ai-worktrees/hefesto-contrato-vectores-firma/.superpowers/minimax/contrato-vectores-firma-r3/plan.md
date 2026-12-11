# Plan: contrato-vectores-firma-r3 (spec 2026-12-01 pruebas faltantes, §2.2.3 y carril 14)

Repo: `hefesto-scaffold`, worktree `~/ai-worktrees/hefesto-contrato-vectores-firma`, rama
`feature/contrato-vectores-firma` desde `origin/develop` (`a62d497a`). Entidad: Hefesto.

Objetivo: una sola fuente de vectores por firma, con vectores válidos, manipulados, casos borde y los
vectores oficiales del algoritmo (RFC 4231, HMAC-SHA-256), ejecutados por todas las implementaciones que
viven en este repo. Cambiar una salida comprobada (`out`) pone rojo a cada consumidor; el `--check` del generador
detecta cualquier cambio de entradas (`in`) frente a los JSON canónicos (los `id` y metadatos no se comprueban contra
el código).

## Reanudación r3 (dev-8c, 2-dic): evidencia registrada por el arquitecto

Los slugs `contrato-vectores-firma` y `contrato-vectores-firma-r2` quedaron con un `### VERIFICAR inicio tarea=3` sin
su `fin`: el Bash del constructor headless corta a los ~600 s y `carga-segura` (cola global de varias sesiones) tardaba
más en dar turno al Pest de la Tarea 3. Por regla, esos archivos no se tocan y la evidencia se rehace aquí, en
`.superpowers/minimax/contrato-vectores-firma-r3/verificacion.txt`. El contenido técnico es el mismo plan ya criticado
(Gemini, Opus y cinco rondas de Copilot, la última sin objeciones); solo cambian el slug y esta sección. Por eso se
sella con `ARQ_CRITICA_PLAN=0`, con HEAD separado en `be5651e7` (último commit del plan, antes de construir) para que
`revisar` vea el diff completo.

### Re-sellado del 11-dic (arquitecto): la base de revisión

El estado del slug se restauró el 11-dic con `base.txt` = `a9798931`, que es la propia punta del trabajo
construido: con esa base el diff que ve el revisor sale vacío («no hay cambios desde la base»). Por eso el
plan se re-sella **sin cambiar su contenido técnico** —la crítica ya está al final de este plan: Gemini/
Antigravity con 9 objeciones, Opus y Copilot ronda 5 sin objeciones—; lo único que se agrega es el marcador
`## Datos de cliente: no` que exigen los críticos externos.

La base de esta vuelta es `8479393b^2` (`672190e6`): el `develop` sobre el que se fusionó la rama. Con ella el
diff de revisión son 14 archivos y 2189 inserciones: exactamente lo que este carril construyó. La rama local se
resume con `git merge --ff-only` a `8479393b` (el head del PR #194, ya mergeado en `develop`): no se reescribe
historia, `a9798931` es ancestro de `8479393b` y los dos están en `origin/develop`.

Críticos externos el 11-dic: la cadena de la skill no respondió —Copilot (sin cuota/entidad), DeepSeek (su
freno de secretos salta con los valores públicos de los vectores) y Opus (no se llama desde una sesión
MiniMax)— y el turno de Antigravity (`agy2`) estaba tomado por otro carril. Por eso se sella con
`ARQ_CRITICA_PLAN=0`, con este porqué escrito (César lo autorizó para esta tarea el 10-dic).

Estado del código (todo commiteado, no se rehace):
- Tarea 1: `33c36a55`; corrección `a9798931` (el paso «Vectores canónicos al día» había quedado en medio del `run` del
  paso `nucleo` de `core-rs.yml`; lo detectó `CiDelNucleoTest.php:450` en el verde de la Tarea 3 de r2).
- Tarea 2: `4ea81f07`.
- Tarea 3: `f92d5b94`.

Evidencia: la registra el arquitecto con `verificar.sh` (paso 3 del encargo, en segundo plano y sin tope de tiempo),
con los comandos EXACTOS de cada tarea. Por el anexo de carga, el Pest completo del paquete y los dos PHPStan
completos no se corren en el Xeon: los cubre el CI del PR (`gh pr checks` con el comando literal del encargo). El rojo de
la Tarea 1 ya no se reproduce sin revertir código: queda el del slug original (`tarea=1 rojo=1` en su
`verificacion.txt`).

## Datos de cliente: no

## Diagnóstico

1. **Firma gateway→backend (Go), vectores escritos a mano.**
   - `gateway-go/internal/proxy/firma.go:31-69`: `UpstreamCanonical`, `UpstreamSignature`,
     `UpstreamCanonicalV2`, `UpstreamSignatureV2`. Canónica v1 = 7 líneas
     (`hefesto-gw/upstream/v1`, sello, nonce, MÉTODO en mayúsculas, URI, tenant, sha256 hex del cuerpo);
     v2 agrega la sesión antes del hash (`:56-63`). Firma = HMAC-SHA256 hex minúscula (`:65-69`).
   - `gateway-go/internal/proxy/firma_test.go:12-35` y `firma_v2_test.go:11-21`: los vectores son literales
     copiados de un `vectores.py` que ya no está en el repo. El backend (`calify-fit-api`,
     `PuertaDelGatewayConfiguracionTest.php:93-95`) tiene otra copia a mano. Nada ata las dos copias.
2. **Firma del webhook CMS (PHP), sin vectores.**
   - `app/Services/HeadlessApi/CmsWebhookSignature.php:21-28` `sign()`:
     `'sha256='.hash_hmac('sha256', "$timestamp.$eventId.$payload", $key)`; con secreto explícito NO recorta.
   - `:31-66` `verify()`: orden de comprobaciones y códigos: secreto (`trim`, cae a
     `getenv('HEFESTO_CMS_WEBHOOK_SECRET')`, `:11-19`) → `webhook_not_configured`; event_id recortado, vacío,
     `strlen > 128` o fuera de `/^[A-Za-z0-9._:-]+$/` → `invalid_event_id`; timestamp no `ctype_digit` →
     `invalid_timestamp`; `abs(now - (int)ts) > (int)(tolerance ?: 300)` → `expired_timestamp`; firma fuera de
     `/^sha256=([a-f0-9]{64})$/` → `invalid_signature_format`; `hash_equals` → `invalid_signature`.
   - Emisor: `app/Services/HeadlessApi/CloudflareGitRebuilder.php:196-213` (`signedHeaders` usa el mismo `sign`).
   - `tests/Feature/HeadlessRebuildWebhookTest.php:21-26` vuelve a escribir el algoritmo (`cmsSignature`) en vez
     de usar vectores.
3. **Fuente canónica de vectores.** `core-rs/vectores/v1/*.json` (formato `hefesto.vectores/v1`, README en
   `core-rs/vectores/README.md`), producidos por `core-rs/vectores/v1/generar.py` (Python estándar,
   implementación independiente; `SUITES` en `generar.py:811-817`, `armar()` `:820-835`) y vigilados por
   `core-rs/vectores/v1/test_generar.py` (`CATALOGO` `:21-27`, `MINIMOS` `:31`, `CODIGOS` `:32-38`,
   `test_no_hay_archivos_json_de_mas_ni_de_menos` `:115-116`, `test_esquema_de_cada_suite` `:148-173`, que solo
   deja viajar como número `rate_bps`, `key_version`, `kind` y `body` `:184-187`).
   - **Nadie corre `test_generar.py` en CI** (`grep -rn unittest .github/workflows` vacío): el `--check` del
     generador no lo vigila nadie.
4. **Consumidores que leen todo el directorio.**
   - `packages/hefesto-php/tests/Vectores.php:46-61` (`archivos()`/`suites()` hacen `glob('*.json')`) y
     `packages/hefesto-php/tests/EsqueletoTest.php:78-99` exigen que cada suite tenga ejecutor PHP o entrada en
     `Vectores::NO_PORTADAS` (`Vectores.php:23-30`) con un porqué de más de 40 caracteres.
   - `core-rs/npm/core-wasm/test/vectores.test.mjs:56` recorre solo `Object.keys(EJECUTORES)`: no le afecta.
   - Los crates Rust usan `include_str!` por archivo: no les afecta.
5. **Qué viaja al proyecto generado.** `generador/Operaciones/Exclusiones.php:109-125` excluye `/core-rs`,
   `/gateway-go`, `/packages` y `tests/Generador` (`:100`). El preset `go-gateway` copia `gateway-go/` SIN
   `core-rs/` (`tests/Generador/PresetsDelNucleoPoliglotaTest.php:112`). Por eso:
   - el test Go salta (con mensaje) solo si `core-rs/vectores/v1` no existe; en el scaffold existe siempre;
   - el test PHP de la app va en `tests/Generador/Contrato/` (no viaja; corre en el job Pest de `ci.yml`).
6. **Disparadores de CI.** `.github/workflows/gateway-go.yml:8-17` filtra por `gateway-go/**`: un cambio en el
   vector compartido no correría el test Go. `core-rs.yml` sí se dispara con `core-rs/**`.
7. **Vectores oficiales del algoritmo.** HMAC-SHA-256 tiene vectores oficiales en RFC 4231 §4.2-4.8. Se usan
   los casos 1, 2, 3, 4, 6 y 7 (el 5 es salida truncada a 128 bits, que nadie usa aquí). Comprobados con
   `hmac` de Python el 2026-12-01 (valores en la Tarea 1).

Observación (no se corrige en este carril, va al informe): la cadena del webhook CMS es
`ts.event_id.payload` y el event_id admite `.`, así que `(event_id "x", payload "a.b")` y
`(event_id "x.a", payload "b")` firman igual. `CmsWebhookSignature` firma el cuerpo crudo sin exigir que sea un
objeto, así que también colisionan escalares JSON (`("x", "1.2")` contra `("x.1", "2")`). Hoy no se procesa nada con
eso: tras la firma, el controlador exige `resource` y `action` y responde 422 a un escalar
(`app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php:33-43`), pero la firma colisionada sí pasa. Queda como
riesgo pendiente, con su propio carril (`cms-webhook-firma-inequivoca`); el vector `firma_cms_webhook-sign-0008/0009`
lo deja fijado y visible.

Por qué el salto del test Go usa `generador/` como señal: en el proyecto generado no existe, porque
`generador/Operaciones/Exclusiones.php:103` (`['excluir', '/generador']`) lo excluye junto a `/core-rs` y `/packages`.
Si el directorio está, es el repo del scaffold y la falta de vectores es un error (el test falla, no salta).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son datos de prueba (JSON) y tests que los leen; no se
  agrega ni cambia código de producción, así que no hay estructura que un patrón ordene.

## Restricciones del constructor (regla de dev-8a, 2026-12-01)

- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- **Prohibido `docker`** en cualquier forma (`docker run`, `exec`, `inspect`, `compose`, `logs`, `cp`), y
  prohibido inspeccionar contenedores o procesos ajenos (`ps e`, `/proc/<pid>/environ`, `/proc/<pid>/cmdline` de otros,
  `systemctl show-environment`, `pstree -a`).
- **Prohibido leer el entorno o las credenciales de otros**: `.env` de este u otro checkout, `.env.host`,
  `~/.config/*`, `~/.ssh`, archivos de secretos, tokens de `gh`, variables `*_PASSWORD`/`*_TOKEN`/`*_SECRET` ajenas.
- **Prohibido editar `verificacion.txt` a mano** (ni `echo >>`, ni `sed`, ni borrarlo): solo lo escribe `verificar.sh`.
- **El motor de pruebas queda fijo**: no se tocan `phpunit.xml`, `phpunit.xml.dist`, `tests/Pest.php`,
  `tests/bootstrap.php`, la configuración de Pest/PHPStan/Pint (`phpstan.neon*`, `pint.json`), `go.mod`/`go.sum`
  (salvo lo que el plan pida), ni el arnés `.superpowers/` ni `~/.claude/skills/`. Tampoco se cambian versiones de
  Pest, PHPUnit ni sus plugins.
- Antes de cada `revisar`, el arquitecto busca `docker`, `inspect` y `_PASSWORD` en el diff, los logs del
  constructor y `verificacion.txt`; cualquier uso por el constructor bloquea la revisión.

## Reglas para el constructor

- Lo pesado (composer install, Pest de la raíz, PHPStan) va por `~/bin/carga-segura <nombre> -- <comando>`.
  **Prohibido** exportar o fijar cualquier `CARGA_MAX_*` (ni `CARGA_*` que afloje frenos).
- Cada comando Bash empieza con `export PATH="$HOME/.local/bin:$HOME/bin:$PATH";`.
- Commits en español, sin atribución a IA, con `git -c core.fsmonitor=false commit --only -- <rutas>`. Nunca
  `git stash`. No leer `.env`. Nunca `HUMAN_OVERRIDE`.
- Registrar toda verificación con `bash $S/verificar.sh contrato-vectores-firma-r3 <N|final> [--rojo] '<cmd>'`
  (`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`), con el comando EXACTO de este plan. En cada
  invocación Bash, el preámbulo es `export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH";
  S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` (el entorno no se conserva entre comandos).
  **Todo bloque de comandos de este plan se ejecuta con ese preámbulo en la MISMA invocación Bash**, p. ej.
  `export PATH=…; S=…; bash "$S/verificar.sh" contrato-vectores-firma-r3 1 '…'`.
- No tocar código de producción (`app/`, `gateway-go/internal/proxy/firma.go`). Si un vector no cuadra con la
  implementación, NO se ajusta el vector a mano: se escribe `bloqueo.md` con el caso y las dos salidas.
- Dependencias de la raíz: `carga-segura cvf-composer -- composer install --no-interaction --no-progress` en la
  raíz y `composer install` en `packages/hefesto-php` (los dos `vendor/` están ignorados).

## Tarea 1: vectores únicos generados por `generar.py`, vigilados en CI

Archivos:
- `core-rs/vectores/v1/test_generar.py` (primero, rojo)
- `core-rs/vectores/v1/generar.py`
- `core-rs/vectores/v1/firma_upstream.json`, `firma_cms_webhook.json`, `hmac_sha256.json` (los escribe
  `python3 core-rs/vectores/v1/generar.py`, nunca a mano)
- `core-rs/vectores/README.md` (tabla «Qué hay» y frase de qué produce `generar.py`)
- `.github/workflows/core-rs.yml` (paso nuevo)
- `packages/hefesto-php/tests/Vectores.php` (`NO_PORTADAS`, sección 1.5): va en ESTA tarea porque
  `EsqueletoTest` y `ParidadCompletaTest` leen todos los `*.json` con `glob`; sin la declaración, el commit de
  la Tarea 1 dejaría roja la suite del paquete.

### 1.1 Test primero (`test_generar.py`)

Cambios exactos en las constantes:

```python
CATALOGO = {
    "rut": {"clean", "normalize", "format", "validate", "validate_strict", "compute_dv", "parse"},
    "iva": {"from_net", "from_gross"},
    "sale": {"breakdown_from_gross_lines", "allocate"},
    "dte": {"check_totals"},
    "blind_index": {"compute", "matches"},
    "firma_upstream": {"canonical_v1", "sign_v1", "verify_v1", "canonical_v2", "sign_v2", "verify_v2"},
    "firma_cms_webhook": {"sign", "verify"},
    "hmac_sha256": {"mac"},
}
MINIMOS = {
    "rut": 400, "iva": 70, "sale": 70, "dte": 90, "blind_index": 55,
    "firma_upstream": 50, "firma_cms_webhook": 40, "hmac_sha256": 6,
}
```

y en `CODIGOS` agregar `"firma_upstream": set(), "firma_cms_webhook": set(), "hmac_sha256": set(),`.

Clase nueva, al final del archivo (antes del `if __name__` si lo hay):

```python
HEX = re.compile(r"\A(?:[0-9a-f]{2})*\Z")
FIRMA_HEX = re.compile(r"\A[0-9a-f]{64}\Z")


class FirmasCompartidas(unittest.TestCase):
    """Una sola fuente por firma: gateway-go, la app y los backends leen estos archivos."""

    # Los literales que fijaban firma_test.go y firma_v2_test.go (y la copia de calify-fit-api).
    KAT_V1 = {
        "12dcd20fdd8e6fba1934c82620e96110378aea1ba362ae6c574a222a86cfa0cf",
        "ca7846d447e8ca22d5de77143542d940d7b8a099ecda356610e17c2605f1995e",
        "7fa1f0028151551a41f982fe008ea207786f33c8a176a3c01ec95d20c17aa20d",
        "26ba4c5552ab0a823c91d8f89099da6f886cf9ee14e47b2c510f68182fcc9688",
        "2febba7694a95c6bf0d3a96430424ae35cdac4dab485cbd90a624c867981a859",
        "10af695970f2a6d7ca9a53f2079fd24b19910d45e5c9675608cb61e5c137814a",
    }
    KAT_V2 = {
        "a09a814725742c39e5024f144c8553979b6f2e2004cfd299aa5a2f7062aa1975",
        "d9a58fc5c2b2c925431d443081264687570cdb5299c863454a878f209827dece",
        "0a0c6a7ff2c34aacb37b5f945670ae50df79394122b27eafac76d906e1309728",
        "9176b9faddec2dce6b28aec1f636f27a1b2153b9b09b3c924727baefafd71b72",
    }
    # RFC 4231 §4.2, 4.3, 4.4, 4.5, 4.7 y 4.8 (casos 1, 2, 3, 4, 6 y 7), HMAC-SHA-256.
    RFC_4231 = [
        "b0344c61d8db38535ca8afceaf0bf12b881dc200c9833da726e9376c2e32cff7",
        "5bdcc146bf60754e6a042426089575c75a003f089d2739839dec58b964ec3843",
        "773ea91e36800e46854db8ebd09181a72959098b3ef8c122d9635514ced565fe",
        "82558a389a443c0ea4cc819899f2083a85f0faa3e578f8077a2e3ff46729665b",
        "60e431591ee0b67f0d8a26aacbf5b77f8e0bc6213728c5140546040f0ee37f54",
        "9b09ffa71b942fcb27635fbcd5b0e944bfdc63644f0713938a7f51535c3a35e2",
    ]

    def casos(self, suite, funcion):
        return [c for c in cargar(suite)["cases"] if c["fn"] == funcion]

    # Conteos exactos: MINIMOS es un piso; esto impide perder un caso sin que nadie lo note.
    CONTEOS_EXACTOS = {
        ("firma_upstream", "canonical_v1"): 3, ("firma_upstream", "sign_v1"): 22,
        ("firma_upstream", "verify_v1"): 16, ("firma_upstream", "canonical_v2"): 2,
        ("firma_upstream", "sign_v2"): 6, ("firma_upstream", "verify_v2"): 6,
        ("firma_cms_webhook", "sign"): 10, ("firma_cms_webhook", "verify"): 41,
        ("hmac_sha256", "mac"): 6,
    }

    def test_conteo_exacto_por_funcion(self):
        for (suite, funcion), esperado in self.CONTEOS_EXACTOS.items():
            self.assertEqual(len(self.casos(suite, funcion)), esperado, f"{suite}/{funcion}")

    def test_firma_upstream_conserva_los_kat_del_gateway(self):
        self.assertLessEqual(self.KAT_V1, {c["out"] for c in self.casos("firma_upstream", "sign_v1")})
        self.assertLessEqual(self.KAT_V2, {c["out"] for c in self.casos("firma_upstream", "sign_v2")})

    def test_la_canonica_v1_de_firma_test_go(self):
        casos = self.casos("firma_upstream", "canonical_v1")
        self.assertIn(
            "hefesto-gw/upstream/v1\n1\nnonce\nGET\n/api/v1/me?a=1\n\n"
            "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
            [c["out"] for c in casos],
        )

    def test_cada_verify_de_upstream_trae_validos_y_manipulados(self):
        for funcion, minimo_falsos in (("verify_v1", 12), ("verify_v2", 5)):
            with self.subTest(funcion=funcion):
                salidas = [c["out"] for c in self.casos("firma_upstream", funcion)]
                self.assertTrue(all(isinstance(s, bool) for s in salidas))
                self.assertGreaterEqual(salidas.count(True), 1)
                self.assertGreaterEqual(salidas.count(False), minimo_falsos)

    def test_hmac_sha256_son_los_seis_casos_oficiales_del_rfc_4231(self):
        self.assertEqual([c["out"] for c in self.casos("hmac_sha256", "mac")], self.RFC_4231)

    def test_cms_conserva_la_firma_fijada_de_referencia(self):
        esperado = "sha256=fcbc85342ec760a1f2b803b513a1faab37cc3863521b1914c59e05940e5df087"
        self.assertIn(esperado, [c["out"] for c in self.casos("firma_cms_webhook", "sign")])

    def test_cms_verify_ancla_el_valido_y_la_precedencia_por_id(self):
        # Si alguien cambia la precedencia en cms_verificar y regenera, estos literales lo frenan.
        casos = {c["id"]: c["out"] for c in self.casos("firma_cms_webhook", "verify")}
        esperado = {
            "firma_cms_webhook-verify-0001": {"valid": True, "error": None, "event_id": "cms-event-001"},
            "firma_cms_webhook-verify-0038": {"valid": False, "error": "webhook_not_configured", "event_id": None},
            "firma_cms_webhook-verify-0039": {"valid": False, "error": "invalid_event_id", "event_id": None},
            "firma_cms_webhook-verify-0040": {"valid": False, "error": "invalid_timestamp", "event_id": "cms-event-001"},
            "firma_cms_webhook-verify-0041": {"valid": False, "error": "expired_timestamp", "event_id": "cms-event-001"},
        }
        for caso_id, salida in esperado.items():
            self.assertEqual(casos[caso_id], salida, caso_id)

    def test_cms_verify_cubre_todos_los_codigos_del_verificador(self):
        errores = {c["out"]["error"] for c in self.casos("firma_cms_webhook", "verify")}
        self.assertEqual(errores, {
            None, "webhook_not_configured", "invalid_event_id", "invalid_timestamp",
            "expired_timestamp", "invalid_signature_format", "invalid_signature",
        })
        for c in self.casos("firma_cms_webhook", "verify"):
            self.assertEqual(list(c["out"]), ["valid", "error", "event_id"], c["id"])

    def test_la_ambiguedad_del_punto_en_cms_queda_fijada(self):
        por_id = {c["id"]: c["out"] for c in self.casos("firma_cms_webhook", "sign")}
        self.assertEqual(
            por_id["firma_cms_webhook-sign-0008"], por_id["firma_cms_webhook-sign-0009"],
            "sign-0008 y sign-0009 deben firmar igual (ver plan)",
        )

    def test_bytes_y_firmas_en_hex_minuscula(self):
        for suite in ("firma_upstream", "hmac_sha256"):
            for c in cargar(suite)["cases"]:
                for campo in ("secret_hex", "body_hex", "key_hex", "data_hex"):
                    if campo in c["in"]:
                        self.assertRegex(c["in"][campo], HEX, c["id"])
                if c["fn"] in {"sign_v1", "sign_v2", "mac"}:
                    self.assertRegex(c["out"], FIRMA_HEX, c["id"])
        for c in self.casos("firma_cms_webhook", "sign"):
            self.assertRegex(c["out"], r"\Asha256=[0-9a-f]{64}\Z", c["id"])
```

Rojo (el generador aún no produce las suites):

```
bash $S/verificar.sh contrato-vectores-firma-r3 1 --rojo 'python3 -m unittest discover -s core-rs/vectores/v1 -p "test_*.py"'
```

Salida esperada del rojo: `FAILED` con `FileNotFoundError` sobre `firma_upstream.json`, `firma_cms_webhook.json` y
`hmac_sha256.json` (y `test_no_hay_archivos_json_de_mas_ni_de_menos` en falla). Un rojo por otra causa (sintaxis,
import) no vale: se corrige el test y se repite.

### 1.2 Generador (`generar.py`)

Agregar antes de `# ── Armado y escritura` (import nuevo: `import re`, junto a los demás; no se permite
`os`, `subprocess`, `ctypes`, `cargo` ni `wasm`, `test_el_generador_no_depende_del_crate`):

```python
# ── Firmas compartidas ───────────────────────────────────────────────────────
# Contrato entre el gateway (gateway-go/internal/proxy/firma.go), la app
# (App\Services\HeadlessApi\CmsWebhookSignature) y los backends. Implementación
# independiente: hmac/hashlib de la biblioteca estándar.

UP_SECRETO = b"prueba-gw-" * 4
UP_OTRO_SECRETO = b"otro-gw-x" * 4
UP_SELLO = "1763130000"
UP_NONCE = "n0nce-de-prueba-0001"
UP_TENANT = "c0ffee00-0000-4000-8000-000000000001"
UP_TENANT_2 = "c0ffee00-0000-4000-8000-000000000002"
UP_CUERPO = b'{"email":"ana@example.com"}'
UP_LOGIN = "/api/v1/auth/login"
UP_SESION = "S3s10n-de_prueba-0001"
UP_VENTAS = "/api/v1/ventas?b=2&a=1"
UP_CUERPO_VENTA = b'{"total":1190}'


def up_canonica(version: str, sello: str, nonce: str, metodo: str, uri: str, tenant: str, sesion: str, cuerpo: bytes) -> str:
    # Go usa strings.ToUpper y Python str.upper: coinciden solo en ASCII.
    if not metodo.isascii():
        raise ValueError(f"método no ASCII: {metodo!r}")
    lineas = [f"hefesto-gw/upstream/{version}", sello, nonce, metodo.upper(), uri, tenant]
    if version == "v2":
        lineas.append(sesion)
    lineas.append(hashlib.sha256(cuerpo).hexdigest())
    return "\n".join(lineas)


def up_firma(version: str, secreto: bytes, sello: str, nonce: str, metodo: str, uri: str, tenant: str, sesion: str, cuerpo: bytes) -> str:
    canonica = up_canonica(version, sello, nonce, metodo, uri, tenant, sesion, cuerpo)
    return hmac.new(secreto, canonica.encode("utf-8"), hashlib.sha256).hexdigest()


def up_entrada(secreto, sello, nonce, metodo, uri, tenant, cuerpo, sesion=None, firma=None) -> dict:
    entrada = {} if secreto is None else {"secret_hex": secreto.hex()}
    entrada.update({"timestamp": sello, "nonce": nonce, "method": metodo, "uri": uri, "tenant": tenant})
    if sesion is not None:
        entrada["session"] = sesion
    entrada["body_hex"] = cuerpo.hex()
    if firma is not None:
        entrada["signature"] = firma
    return entrada


# (secreto, sello, nonce, método, uri, tenant, cuerpo). Los 7 primeros son los de firma_test.go.
UP_FIRMAS_V1 = [
    (UP_SECRETO, UP_SELLO, UP_NONCE, "post", UP_LOGIN, UP_TENANT, UP_CUERPO),
    (UP_SECRETO, UP_SELLO, UP_NONCE, "POST", UP_LOGIN, UP_TENANT, UP_CUERPO),
    (UP_SECRETO, UP_SELLO, UP_NONCE, "post", UP_LOGIN + "?x=1", UP_TENANT, UP_CUERPO),
    (UP_SECRETO, UP_SELLO, UP_NONCE, "post", UP_LOGIN, UP_TENANT_2, UP_CUERPO),
    (UP_SECRETO, UP_SELLO, UP_NONCE, "post", UP_LOGIN, UP_TENANT, b""),
    (UP_SECRETO, UP_SELLO, UP_NONCE, "GET", "/webhooks/flow?token=abc", "", b""),
    (UP_SECRETO, UP_SELLO, UP_NONCE, "GET", "/api/v1/me?a=1&b=2", UP_TENANT, b""),
    (UP_OTRO_SECRETO, UP_SELLO, UP_NONCE, "POST", UP_LOGIN, UP_TENANT, UP_CUERPO),
    (b"", UP_SELLO, UP_NONCE, "POST", UP_LOGIN, UP_TENANT, UP_CUERPO),
    (b"k" * 64, UP_SELLO, UP_NONCE, "POST", UP_LOGIN, UP_TENANT, UP_CUERPO),
    (b"k" * 65, UP_SELLO, UP_NONCE, "POST", UP_LOGIN, UP_TENANT, UP_CUERPO),
    (UP_SECRETO, UP_SELLO, UP_NONCE, "POST", "/api/v1/archivos", UP_TENANT, b"\x00\xff\x10\n"),
    (UP_SECRETO, UP_SELLO, UP_NONCE, "POST", UP_LOGIN, UP_TENANT, UP_CUERPO + b"\n"),
    (UP_SECRETO, UP_SELLO, UP_NONCE, "GET", "/api/v1/búsqueda?q=ñ", UP_TENANT, b""),
    (UP_SECRETO, UP_SELLO, UP_NONCE, "GET", "/api/v1/a%2Fb", UP_TENANT, b""),
    (UP_SECRETO, UP_SELLO, UP_NONCE, "delete", "/api/v1/ventas/7", UP_TENANT, b""),
    (UP_SECRETO, UP_SELLO, "", "POST", UP_LOGIN, UP_TENANT, UP_CUERPO),
    (UP_SECRETO, "0", UP_NONCE, "POST", UP_LOGIN, UP_TENANT, UP_CUERPO),
    (UP_SECRETO, UP_SELLO, UP_NONCE, "POST", "/api/v1/notas", UP_TENANT, b"x" * 10000),
    (UP_SECRETO, UP_SELLO, UP_NONCE, "POST", UP_LOGIN, UP_TENANT.upper(), UP_CUERPO),
    (UP_SECRETO, UP_SELLO, UP_NONCE, "Patch", "/api/v1/me", UP_TENANT, b"{}"),
    (UP_SECRETO, UP_SELLO, UP_NONCE, "GET", "/api/v1/me?b=2&a=1", UP_TENANT, b""),
]
UP_KAT_V1 = {
    0: "12dcd20fdd8e6fba1934c82620e96110378aea1ba362ae6c574a222a86cfa0cf",
    1: "12dcd20fdd8e6fba1934c82620e96110378aea1ba362ae6c574a222a86cfa0cf",
    2: "ca7846d447e8ca22d5de77143542d940d7b8a099ecda356610e17c2605f1995e",
    3: "7fa1f0028151551a41f982fe008ea207786f33c8a176a3c01ec95d20c17aa20d",
    4: "26ba4c5552ab0a823c91d8f89099da6f886cf9ee14e47b2c510f68182fcc9688",
    5: "2febba7694a95c6bf0d3a96430424ae35cdac4dab485cbd90a624c867981a859",
    6: "10af695970f2a6d7ca9a53f2079fd24b19910d45e5c9675608cb61e5c137814a",
}

# (secreto, sello, nonce, método, uri, tenant, sesión, cuerpo). Los 4 primeros son los de firma_v2_test.go.
UP_FIRMAS_V2 = [
    (UP_SECRETO, UP_SELLO, UP_NONCE, "post", UP_LOGIN, UP_TENANT, "", UP_CUERPO),
    (UP_SECRETO, UP_SELLO, UP_NONCE, "POST", UP_VENTAS, UP_TENANT, UP_SESION, UP_CUERPO_VENTA),
    (UP_SECRETO, UP_SELLO, UP_NONCE, "POST", UP_VENTAS, UP_TENANT, "S3s10n-de_prueba-0002", UP_CUERPO_VENTA),
    (UP_SECRETO, UP_SELLO, UP_NONCE, "GET", "/webhooks/flow?token=abc", "", "", b""),
    (UP_SECRETO, UP_SELLO, UP_NONCE, "POST", "/api/v1/archivos", UP_TENANT, UP_SESION, b"\x00\xff\x10\n"),
    (UP_OTRO_SECRETO, UP_SELLO, UP_NONCE, "POST", UP_VENTAS, UP_TENANT, UP_SESION, UP_CUERPO_VENTA),
]
UP_KAT_V2 = {
    0: "a09a814725742c39e5024f144c8553979b6f2e2004cfd299aa5a2f7062aa1975",
    1: "d9a58fc5c2b2c925431d443081264687570cdb5299c863454a878f209827dece",
    2: "0a0c6a7ff2c34aacb37b5f945670ae50df79394122b27eafac76d906e1309728",
    3: "9176b9faddec2dce6b28aec1f636f27a1b2153b9b09b3c924727baefafd71b72",
}

# (sello, nonce, método, uri, tenant, cuerpo) y (…, sesión, cuerpo).
UP_CANONICAS_V1 = [
    ("1", "nonce", "get", "/api/v1/me?a=1", "", b""),
    (UP_SELLO, UP_NONCE, "post", UP_LOGIN, UP_TENANT, UP_CUERPO),
    (UP_SELLO, UP_NONCE, "GET", "/webhooks/flow?token=abc", "", b""),
]
UP_CANONICAS_V2 = [
    ("1", "nonce", "get", "/api/v1/me?a=1", "", "", b""),
    (UP_SELLO, UP_NONCE, "POST", UP_VENTAS, UP_TENANT, UP_SESION, UP_CUERPO_VENTA),
]

_UP_BASE_V1 = (UP_SECRETO, UP_SELLO, UP_NONCE, "POST", UP_LOGIN, UP_TENANT, UP_CUERPO)
_UP_FIRMA_V1 = up_firma("v1", UP_SECRETO, UP_SELLO, UP_NONCE, "POST", UP_LOGIN, UP_TENANT, "", UP_CUERPO)
_UP_FIRMA_V2_DE_LA_BASE_V1 = up_firma("v2", UP_SECRETO, UP_SELLO, UP_NONCE, "POST", UP_LOGIN, UP_TENANT, "", UP_CUERPO)


def _v1(**cambios) -> tuple:
    base = dict(zip(("secreto", "sello", "nonce", "metodo", "uri", "tenant", "cuerpo"), _UP_BASE_V1))
    base.update(cambios)
    return tuple(base.values())


# (campos v1, firma presentada). Los dos primeros son válidos (POST y post); el resto cambia UN dato.
UP_VERIFICACIONES_V1 = [
    (_v1(), _UP_FIRMA_V1),
    (_v1(metodo="post"), _UP_FIRMA_V1),
    (_v1(secreto=UP_OTRO_SECRETO), _UP_FIRMA_V1),
    (_v1(sello="1763130001"), _UP_FIRMA_V1),
    (_v1(nonce="n0nce-de-prueba-0002"), _UP_FIRMA_V1),
    (_v1(metodo="PUT"), _UP_FIRMA_V1),
    (_v1(uri=UP_LOGIN + "?x=1"), _UP_FIRMA_V1),
    (_v1(uri="/API/v1/auth/login"), _UP_FIRMA_V1),
    (_v1(tenant=UP_TENANT_2), _UP_FIRMA_V1),
    (_v1(tenant=""), _UP_FIRMA_V1),
    (_v1(cuerpo=b'{"email":"ana@example.con"}'), _UP_FIRMA_V1),
    (_v1(cuerpo=UP_CUERPO + b"\n"), _UP_FIRMA_V1),
    (_v1(), _UP_FIRMA_V1.upper()),
    (_v1(), _UP_FIRMA_V1[:-1]),
    (_v1(), ""),
    (_v1(), _UP_FIRMA_V2_DE_LA_BASE_V1),
]

_UP_BASE_V2 = (UP_SECRETO, UP_SELLO, UP_NONCE, "POST", UP_VENTAS, UP_TENANT, UP_SESION, UP_CUERPO_VENTA)
_UP_FIRMA_V2 = up_firma("v2", *_UP_BASE_V2)
_UP_FIRMA_V1_DE_LA_BASE_V2 = up_firma("v1", UP_SECRETO, UP_SELLO, UP_NONCE, "POST", UP_VENTAS, UP_TENANT, "", UP_CUERPO_VENTA)


def _v2(**cambios) -> tuple:
    base = dict(zip(("secreto", "sello", "nonce", "metodo", "uri", "tenant", "sesion", "cuerpo"), _UP_BASE_V2))
    base.update(cambios)
    return tuple(base.values())


UP_VERIFICACIONES_V2 = [
    (_v2(), _UP_FIRMA_V2),
    (_v2(sesion="S3s10n-de_prueba-0002"), _UP_FIRMA_V2),
    (_v2(sesion=""), _UP_FIRMA_V2),
    (_v2(), _UP_FIRMA_V1_DE_LA_BASE_V2),
    (_v2(uri="/api/v1/ventas?a=1&b=2"), _UP_FIRMA_V2),
    (_v2(cuerpo=b'{"total":1191}'), _UP_FIRMA_V2),
]


def _exigir(obtenido: str, esperado: str, nombre: str) -> None:
    if obtenido != esperado:
        raise RuntimeError(f"{nombre}: el generador da {obtenido} y el KAT fijado es {esperado}")


def suite_firma_upstream() -> list:
    for indice, esperado in UP_KAT_V1.items():
        s, t, n, m, u, te, c = UP_FIRMAS_V1[indice]
        _exigir(up_firma("v1", s, t, n, m, u, te, "", c), esperado, f"KAT v1 #{indice}")
    for indice, esperado in UP_KAT_V2.items():
        _exigir(up_firma("v2", *UP_FIRMAS_V2[indice]), esperado, f"KAT v2 #{indice}")

    return [
        ("canonical_v1", [
            (up_entrada(None, t, n, m, u, te, c), lambda t=t, n=n, m=m, u=u, te=te, c=c: up_canonica("v1", t, n, m, u, te, "", c))
            for t, n, m, u, te, c in UP_CANONICAS_V1
        ]),
        ("sign_v1", [
            (up_entrada(s, t, n, m, u, te, c), lambda s=s, t=t, n=n, m=m, u=u, te=te, c=c: up_firma("v1", s, t, n, m, u, te, "", c))
            for s, t, n, m, u, te, c in UP_FIRMAS_V1
        ]),
        ("verify_v1", [
            (up_entrada(s, t, n, m, u, te, c, firma=f),
             lambda s=s, t=t, n=n, m=m, u=u, te=te, c=c, f=f: hmac.compare_digest(up_firma("v1", s, t, n, m, u, te, "", c), f))
            for (s, t, n, m, u, te, c), f in UP_VERIFICACIONES_V1
        ]),
        ("canonical_v2", [
            (up_entrada(None, t, n, m, u, te, c, sesion=se), lambda t=t, n=n, m=m, u=u, te=te, se=se, c=c: up_canonica("v2", t, n, m, u, te, se, c))
            for t, n, m, u, te, se, c in UP_CANONICAS_V2
        ]),
        ("sign_v2", [
            (up_entrada(s, t, n, m, u, te, c, sesion=se), lambda s=s, t=t, n=n, m=m, u=u, te=te, se=se, c=c: up_firma("v2", s, t, n, m, u, te, se, c))
            for s, t, n, m, u, te, se, c in UP_FIRMAS_V2
        ]),
        ("verify_v2", [
            (up_entrada(s, t, n, m, u, te, c, sesion=se, firma=f),
             lambda s=s, t=t, n=n, m=m, u=u, te=te, se=se, c=c, f=f: hmac.compare_digest(up_firma("v2", s, t, n, m, u, te, se, c), f))
            for (s, t, n, m, u, te, se, c), f in UP_VERIFICACIONES_V2
        ]),
    ]


# Webhook CMS: réplica independiente de la semántica PHP de CmsWebhookSignature.
PHP_TRIM = " \t\n\r\0\x0b"
CMS_SECRETO = "secret-for-cms-webhook-32-bytes-long"
CMS_OTRO_SECRETO = "otro-secreto-del-webhook-cms-32-bytes"
CMS_AHORA = "1763130000"
CMS_EVENTO = "cms-event-001"
CMS_CUERPO = '{"resource":"onboarding-tours","action":"published","key":"tour-publico"}'
CMS_EVENTO_RE = re.compile(r"[A-Za-z0-9._:-]+")
CMS_FIRMA_RE = re.compile(r"sha256=([a-f0-9]{64})")


def cms_firmar(cuerpo: str, sello: str, evento: str, secreto: str) -> str:
    mensaje = f"{sello}.{evento}.{cuerpo}".encode("utf-8")
    return "sha256=" + hmac.new(secreto.encode("utf-8"), mensaje, hashlib.sha256).hexdigest()


def _solo_digitos_ascii(texto: str) -> bool:
    return texto != "" and all(c in ASCII_DIGITS for c in texto)


def cms_verificar(secreto: str, tolerancia: str, ahora: str, evento: str, sello: str, firma: str, cuerpo: str) -> dict:
    if not (tolerancia == "" or _solo_digitos_ascii(tolerancia)) or not _solo_digitos_ascii(ahora):
        raise ValueError("vector mal armado: tolerancia y ahora son enteros decimales")
    s, e, t, f = (v.strip(PHP_TRIM) for v in (secreto, evento, sello, firma))
    if s == "":
        return {"valid": False, "error": "webhook_not_configured", "event_id": None}
    if e == "" or len(e.encode("utf-8")) > 128 or not CMS_EVENTO_RE.fullmatch(e):
        return {"valid": False, "error": "invalid_event_id", "event_id": None}
    if not _solo_digitos_ascii(t):
        return {"valid": False, "error": "invalid_timestamp", "event_id": e}
    # PHP: (int) (config ?: 300); "" y "0" son falsos, "00" no.
    maximo = 300 if tolerancia in ("", "0") else min(int(tolerancia), I64_MAX)
    # PHP: (int) de una cadena de dígitos que no cabe en i64 satura en PHP_INT_MAX.
    if abs(int(ahora) - min(int(t), I64_MAX)) > maximo:
        return {"valid": False, "error": "expired_timestamp", "event_id": e}
    coincidencia = CMS_FIRMA_RE.fullmatch(f)
    if coincidencia is None:
        return {"valid": False, "error": "invalid_signature_format", "event_id": e}
    if hmac.compare_digest(cms_firmar(cuerpo, t, e, s), "sha256=" + coincidencia.group(1)):
        return {"valid": True, "error": None, "event_id": e}
    return {"valid": False, "error": "invalid_signature", "event_id": e}


# (secreto, sello, event_id, payload). sign-0008 y sign-0009 firman igual a propósito (ver plan).
CMS_FIRMAS = [
    (CMS_SECRETO, CMS_AHORA, CMS_EVENTO, CMS_CUERPO),
    (CMS_SECRETO, CMS_AHORA, CMS_EVENTO, ""),
    (CMS_SECRETO, CMS_AHORA, CMS_EVENTO, '{"titulo":"Señal única"}'),
    (CMS_SECRETO, CMS_AHORA, "cms:evento.v1_2-3", CMS_CUERPO),
    ("", CMS_AHORA, CMS_EVENTO, CMS_CUERPO),
    ("  clave  ", CMS_AHORA, CMS_EVENTO, CMS_CUERPO),
    (CMS_SECRETO, "0001763130000", CMS_EVENTO, CMS_CUERPO),
    (CMS_SECRETO, CMS_AHORA, "x", "a.b"),
    (CMS_SECRETO, CMS_AHORA, "x.a", "b"),
    (CMS_OTRO_SECRETO, CMS_AHORA, CMS_EVENTO, CMS_CUERPO),
]
_CMS_FIRMA = cms_firmar(CMS_CUERPO, CMS_AHORA, CMS_EVENTO, CMS_SECRETO)


def _cms(**cambios) -> tuple:
    base = {
        "secreto": CMS_SECRETO, "tolerancia": "300", "ahora": CMS_AHORA, "evento": CMS_EVENTO,
        "sello": CMS_AHORA, "firma": _CMS_FIRMA, "cuerpo": CMS_CUERPO,
    }
    base.update(cambios)
    return tuple(base.values())


def _firmado(**cambios) -> tuple:
    """Como _cms, pero firma de nuevo con el secreto, sello y event_id ya recortados."""
    base = dict(zip(("secreto", "tolerancia", "ahora", "evento", "sello", "firma", "cuerpo"), _cms(**cambios)))
    base["firma"] = cms_firmar(base["cuerpo"], base["sello"].strip(PHP_TRIM), base["evento"].strip(PHP_TRIM), base["secreto"].strip(PHP_TRIM))
    return tuple(base.values())


_ANTES_300 = str(int(CMS_AHORA) - 300)
_ANTES_301 = str(int(CMS_AHORA) - 301)
_DESPUES_300 = str(int(CMS_AHORA) + 300)
_DESPUES_301 = str(int(CMS_AHORA) + 301)
_HEX_CMS = _CMS_FIRMA.removeprefix("sha256=")

# (secreto, tolerancia, ahora, event_id, sello, firma, payload)
CMS_VERIFICACIONES = [
    _cms(),
    _cms(secreto=""),
    _cms(secreto="   "),
    _cms(secreto="  " + CMS_SECRETO + "  "),
    _cms(evento=""),
    _firmado(evento="a" * 128),
    _cms(evento="a" * 129),
    _cms(evento="evento con espacio"),
    _cms(evento="evénto"),
    _cms(evento="  " + CMS_EVENTO + "  "),
    _cms(sello=""),
    _cms(sello="-1763130000"),
    _cms(sello="1763130000.5"),
    _firmado(sello=_ANTES_300),
    _firmado(sello=_ANTES_301),
    _firmado(sello=_DESPUES_300),
    _firmado(sello=_DESPUES_301),
    _cms(sello="99999999999999999999"),  # vencido sea cual sea el (int) de PHP; no fija la saturación
    _firmado(tolerancia="0", sello=_ANTES_300),
    _firmado(tolerancia="0", sello=_ANTES_301),
    _firmado(tolerancia="00", sello=CMS_AHORA),
    _firmado(tolerancia="00", sello=str(int(CMS_AHORA) - 1)),
    _firmado(tolerancia="60", sello=str(int(CMS_AHORA) - 61)),
    _firmado(tolerancia="", sello=_ANTES_300),
    _cms(firma=""),
    _cms(firma="sha256=" + _HEX_CMS.upper()),
    _cms(firma=_HEX_CMS),
    _cms(firma="sha256=" + _HEX_CMS[:-1]),
    _cms(firma="sha1=" + _HEX_CMS),
    _cms(firma="  " + _CMS_FIRMA + "  "),
    _cms(cuerpo=CMS_CUERPO.replace("publico", "publicO")),
    _cms(sello="1763130001"),
    _cms(evento="cms-event-002"),
    _cms(secreto=CMS_OTRO_SECRETO),
    _cms(secreto="  clave  ", firma=cms_firmar(CMS_CUERPO, CMS_AHORA, CMS_EVENTO, "  clave  ")),
    _cms(secreto="  clave  ", firma=cms_firmar(CMS_CUERPO, CMS_AHORA, CMS_EVENTO, "clave")),
    _firmado(sello="0001763130000"),
    _cms(secreto="", evento="mal evento"),
    _cms(evento="mal evento", sello="no-es-numero"),
    _cms(sello="no-es-numero", firma="basura"),
    _cms(sello=_ANTES_301, firma="basura"),
]


def suite_firma_cms_webhook() -> list:
    _exigir(
        cms_firmar(CMS_CUERPO, CMS_AHORA, CMS_EVENTO, CMS_SECRETO),
        "sha256=fcbc85342ec760a1f2b803b513a1faab37cc3863521b1914c59e05940e5df087",
        "firma CMS fijada de referencia (la verifica de forma independiente el Pest de la Tarea 3)",
    )
    claves = ("secret", "tolerance", "now", "event_id", "timestamp", "signature", "payload")
    return [
        ("sign", [
            ({"secret": s, "timestamp": t, "event_id": e, "payload": p}, lambda s=s, t=t, e=e, p=p: cms_firmar(p, t, e, s))
            for s, t, e, p in CMS_FIRMAS
        ]),
        ("verify", [
            (dict(zip(claves, v)), lambda v=v: cms_verificar(*v))
            for v in CMS_VERIFICACIONES
        ]),
    ]


# RFC 4231 §4.2-4.8: (clave, datos, HMAC-SHA-256 oficial). El caso 5 (salida truncada) no aplica.
RFC_4231 = [
    (b"\x0b" * 20, b"Hi There",
     "b0344c61d8db38535ca8afceaf0bf12b881dc200c9833da726e9376c2e32cff7"),
    (b"Jefe", b"what do ya want for nothing?",
     "5bdcc146bf60754e6a042426089575c75a003f089d2739839dec58b964ec3843"),
    (b"\xaa" * 20, b"\xdd" * 50,
     "773ea91e36800e46854db8ebd09181a72959098b3ef8c122d9635514ced565fe"),
    (bytes(range(1, 26)), b"\xcd" * 50,
     "82558a389a443c0ea4cc819899f2083a85f0faa3e578f8077a2e3ff46729665b"),
    (b"\xaa" * 131, b"Test Using Larger Than Block-Size Key - Hash Key First",
     "60e431591ee0b67f0d8a26aacbf5b77f8e0bc6213728c5140546040f0ee37f54"),
    (b"\xaa" * 131,
     b"This is a test using a larger than block-size key and a larger than block-size data. "
     b"The key needs to be hashed before being used by the HMAC algorithm.",
     "9b09ffa71b942fcb27635fbcd5b0e944bfdc63644f0713938a7f51535c3a35e2"),
]


def suite_hmac_sha256() -> list:
    casos = []
    for numero, (clave, datos, oficial) in enumerate(RFC_4231, start=1):
        _exigir(hmac.new(clave, datos, hashlib.sha256).hexdigest(), oficial, f"RFC 4231 #{numero}")
        # La salida es el valor OFICIAL del RFC, no el calculado.
        casos.append(({"key_hex": clave.hex(), "data_hex": datos.hex()}, lambda oficial=oficial: oficial))
    return [("mac", casos)]
```

Y en `SUITES` agregar, después de `"blind_index"`:

```python
    "firma_upstream": suite_firma_upstream,
    "firma_cms_webhook": suite_firma_cms_webhook,
    "hmac_sha256": suite_hmac_sha256,
```

Luego `python3 core-rs/vectores/v1/generar.py` escribe los tres JSON. Conteos esperados: `firma_upstream`
3 + 22 + 16 + 2 + 6 + 6 = 55; `firma_cms_webhook` 10 + 41 = 51; `hmac_sha256` 6.

Si un `_exigir` falla, NO se cambia el KAT: se escribe `bloqueo.md` (un KAT del gateway o del RFC no
coincide con la implementación independiente, y eso es justo lo que el contrato debe detectar).

### 1.3 README de vectores

En `core-rs/vectores/README.md`, tabla «Qué hay», tres filas nuevas:

| `v1/firma_upstream.json` | `canonical_v1`, `sign_v1`, `verify_v1`, `canonical_v2`, `sign_v2`, `verify_v2` (firma gateway→backend `X-Hefesto-Upstream-*`) | — |
| `v1/firma_cms_webhook.json` | `sign`, `verify` (webhook CMS `X-Hefesto-Signature`; `verify` da `{valid, error, event_id}`) | en `out.error`: `webhook_not_configured`, `invalid_event_id`, `invalid_timestamp`, `expired_timestamp`, `invalid_signature_format`, `invalid_signature` |
| `v1/hmac_sha256.json` | `mac` (vectores oficiales RFC 4231, casos 1-4, 6 y 7) | — |

y un párrafo corto «Firmas compartidas» que diga quién ejecuta cada una: `gateway-go/internal/proxy/firma_vectores_test.go`
(`firma_upstream`, `hmac_sha256`), `tests/Generador/Contrato/FirmaVectoresTest.php` (`firma_cms_webhook`,
`hmac_sha256`) y, fuera de este repo, el backend (`calify-fit-api`) para `firma_upstream`. Las salidas de
`verify` son la especificación del verificador: traen casos válidos (incluidos la normalización del método, los
recortes de espacios y los bordes de la tolerancia) junto a casos manipulados o mal formados, cada uno con un
solo dato cambiado respecto del válido de su grupo, salvo los últimos casos de `firma_cms_webhook` `verify`, que
combinan a propósito dos entradas inválidas para fijar el orden de precedencia de los errores.

Agregar en el README: «`verify_v1`/`verify_v2` de `firma_upstream` son especificación para el backend que verifique la
firma; en Go solo prueban `UpstreamSignature` (el gateway no tiene verificador de upstream)».

En la tabla «Quién los ejecuta»: la fila `generar.py --check y test_generar.py` pasa de **No todavía** a
`Sí: core-rs.yml (paso «Vectores canónicos al día»)`; agregar las filas `gateway-go` (firma_upstream,
hmac_sha256 → `gateway-go/internal/proxy/firma_vectores_test.go`, `gateway-go.yml`) y app Laravel
(firma_cms_webhook, hmac_sha256 → `tests/Generador/Contrato/FirmaVectoresTest.php`, job Pest de `ci.yml`). En
«Pendiente para el plan de CI» se quita solo la viñeta del `core-rs.yml` (ya hecha) y se conserva la de
`paridad-nucleo` en `ci.yml`: `Documentacion.test_el_readme_dice_como_regenerar_que_falta_en_ci_y_que_no_se_fija`
exige las cadenas `ci.yml`, `paridad-nucleo`, `core-rs.yml`, `generar.py --check` y `test_generar.py`.

Ensayo del arquitecto (2026-12-01, copia en el scratchpad, sin tocar el repo): con este código y estas filas
del README, `test_generar.py` da 30 tests OK y `generar.py --check` `VECTORES_OK sin cambios`; el test Go de la
Tarea 2 pasa 55 subtests + RFC sin saltos; los 51 casos CMS cuadran con `CmsWebhookSignature` actual.

### 1.4 CI: el generador queda vigilado

En `.github/workflows/core-rs.yml`, job `rust`, inmediatamente después del paso `¿Hay núcleo Rust en este
checkout?` (id `nucleo`):

```yaml
      # Los JSON de core-rs/vectores/v1 los produce generar.py (Python estándar, sin el
      # crate). Sin este paso nadie comprobaba que siguieran siendo lo que el generador
      # escribe, ni el formato que vigila test_generar.py.
      - name: Vectores canónicos al día (test_generar.py)
        if: steps.nucleo.outputs.presente == 'true'
        run: python3 -m unittest discover -s core-rs/vectores/v1 -p 'test_*.py'
```

### 1.5 hefesto-php declara las suites que no ejecuta

`packages/hefesto-php/tests/Vectores.php`, en `NO_PORTADAS` (después de `'dte'`), con estos porqués
(EsqueletoTest exige más de 40 caracteres):

```php
        'firma_upstream' => [
            'canonical_v1' => 'La firma gateway→backend la ejecutan gateway-go (firma_vectores_test.go) y el backend: hefesto/php no firma peticiones.',
            'sign_v1' => 'La firma gateway→backend la ejecutan gateway-go (firma_vectores_test.go) y el backend: hefesto/php no firma peticiones.',
            'verify_v1' => 'La firma gateway→backend la ejecutan gateway-go (firma_vectores_test.go) y el backend: hefesto/php no firma peticiones.',
            'canonical_v2' => 'La firma gateway→backend la ejecutan gateway-go (firma_vectores_test.go) y el backend: hefesto/php no firma peticiones.',
            'sign_v2' => 'La firma gateway→backend la ejecutan gateway-go (firma_vectores_test.go) y el backend: hefesto/php no firma peticiones.',
            'verify_v2' => 'La firma gateway→backend la ejecutan gateway-go (firma_vectores_test.go) y el backend: hefesto/php no firma peticiones.',
        ],
        'firma_cms_webhook' => [
            'sign' => 'La firma del webhook CMS vive en la app (App\Services\HeadlessApi\CmsWebhookSignature); la ejecuta tests/Generador/Contrato/FirmaVectoresTest.php.',
            'verify' => 'La firma del webhook CMS vive en la app (App\Services\HeadlessApi\CmsWebhookSignature); la ejecuta tests/Generador/Contrato/FirmaVectoresTest.php.',
        ],
        'hmac_sha256' => [
            'mac' => 'Vectores oficiales del RFC 4231 de la primitiva HMAC-SHA-256; los ejecutan gateway-go y la app, no hay código propio que probar aquí.',
        ],
```

Verificación de la tarea (verde). Antes, una sola vez: `~/bin/carga-segura cvf-composer-paquete -- composer install
--no-interaction --no-progress -d packages/hefesto-php`.

```
bash $S/verificar.sh contrato-vectores-firma-r3 1 'python3 -m unittest discover -s core-rs/vectores/v1 -p "test_*.py"'
bash $S/verificar.sh contrato-vectores-firma-r3 1 'python3 core-rs/vectores/v1/generar.py --check'
bash $S/verificar.sh contrato-vectores-firma-r3 1 '~/bin/carga-segura cvf-pest-paquete -- bash -c "cd packages/hefesto-php && php -d memory_limit=1G vendor/bin/pest"'
bash $S/verificar.sh contrato-vectores-firma-r3 1 'gitleaks dir core-rs/vectores/v1 --no-banner --redact --config .gitleaks.toml'
```

Salida esperada: `OK` del unittest (30 tests o más); `VECTORES_OK sin cambios`; Pest del paquete con
`Tests: … passed` y 0 fallidos (incluye `EsqueletoTest` y `ParidadCompletaTest`); gitleaks `no leaks found`
(ensayado por el arquitecto sobre los JSON generados: sin hallazgos). Si gitleaks reporta algo, NO se toca
`.gitleaks.toml` sin escribirlo en `bloqueo.md`.

Criterios de aceptación: los tres JSON existen y los produce `generar.py`; los 6 KAT v1 distintos, los 4 v2 y
los 6 del RFC están en los archivos; `test_generar.py` entero en verde; `core-rs.yml` corre el unittest.

## Tarea 2: gateway-go consume los vectores compartidos

Archivos:
- `gateway-go/internal/proxy/firma_vectores_test.go` (nuevo, exactamente este contenido)
- `.github/workflows/gateway-go.yml` (filtro de rutas)

```go
package proxy

import (
	"bytes"
	"crypto/hmac"
	"crypto/sha256"
	"encoding/hex"
	"encoding/json"
	"errors"
	"io/fs"
	"os"
	"path/filepath"
	"testing"
)

// Vectores únicos de las firmas: core-rs/vectores/v1/{firma_upstream,hmac_sha256}.json.
// Los genera core-rs/vectores/v1/generar.py (Python, hmac/hashlib) y los ejecutan también
// el backend y la app: cambiar un byte de un lado sin el otro pone rojo este test.
const dirVectoresDelNucleo = "../../../core-rs/vectores/v1"

type casoDeVector struct {
	ID  string            `json:"id"`
	Fn  string            `json:"fn"`
	In  map[string]string `json:"in"`
	Out json.RawMessage   `json:"out"`
}

type documentoDeVectores struct {
	Schema      string         `json:"schema"`
	Suite       string         `json:"suite"`
	CoreVersion string         `json:"core_version"`
	Cases       []casoDeVector `json:"cases"`
}

func leerVectoresDelNucleo(t *testing.T, suite string) documentoDeVectores {
	t.Helper()
	if _, err := os.Stat(dirVectoresDelNucleo); errors.Is(err, fs.ErrNotExist) {
		// Solo se salta en un proyecto generado con go-gateway y sin rust-wasm: ahí no
		// viajan ni core-rs/ ni generador/. En el scaffold (generador/ existe) o con
		// core-rs/ presente, que falten los vectores es un error, no un salto.
		if existeDirectorio("../../../core-rs") || existeDirectorio("../../../generador") {
			t.Fatalf("faltan los vectores compartidos en %s", dirVectoresDelNucleo)
		}
		t.Skip("sin core-rs/: proyecto generado sin el preset rust-wasm")
	}
	crudo, err := os.ReadFile(filepath.Join(dirVectoresDelNucleo, suite+".json"))
	if err != nil {
		t.Fatalf("leer %s.json: %v", suite, err)
	}
	var doc documentoDeVectores
	dec := json.NewDecoder(bytes.NewReader(crudo))
	dec.DisallowUnknownFields()
	if err := dec.Decode(&doc); err != nil {
		t.Fatalf("decodificar %s.json: %v", suite, err)
	}
	if doc.Schema != "hefesto.vectores/v1" || doc.Suite != suite {
		t.Fatalf("%s.json: schema %q, suite %q", suite, doc.Schema, doc.Suite)
	}
	return doc
}

func existeDirectorio(ruta string) bool {
	info, err := os.Stat(ruta)
	return err == nil && info.IsDir()
}

func campoDeVector(t *testing.T, caso casoDeVector, campo string) string {
	t.Helper()
	valor, ok := caso.In[campo]
	if !ok {
		t.Fatalf("%s: falta in.%s", caso.ID, campo)
	}
	return valor
}

func bytesDeVector(t *testing.T, caso casoDeVector, campo string) []byte {
	t.Helper()
	crudo, err := hex.DecodeString(campoDeVector(t, caso, campo))
	if err != nil {
		t.Fatalf("%s: in.%s no es hexadecimal: %v", caso.ID, campo, err)
	}
	return crudo
}

func TestFirmaUpstreamCumpleLosVectoresCompartidos(t *testing.T) {
	doc := leerVectoresDelNucleo(t, "firma_upstream")
	vistas := map[string]int{}
	for _, caso := range doc.Cases {
		vistas[caso.Fn]++
		t.Run(caso.ID, func(t *testing.T) {
			ts, nonce, metodo := campoDeVector(t, caso, "timestamp"), campoDeVector(t, caso, "nonce"), campoDeVector(t, caso, "method")
			uri, tenant := campoDeVector(t, caso, "uri"), campoDeVector(t, caso, "tenant")
			cuerpo := bytesDeVector(t, caso, "body_hex")

			var obtenido any
			switch caso.Fn {
			case "canonical_v1":
				obtenido = UpstreamCanonical(ts, nonce, metodo, uri, tenant, cuerpo)
			case "canonical_v2":
				obtenido = UpstreamCanonicalV2(ts, nonce, metodo, uri, tenant, campoDeVector(t, caso, "session"), cuerpo)
			case "sign_v1":
				obtenido = UpstreamSignature(bytesDeVector(t, caso, "secret_hex"), ts, nonce, metodo, uri, tenant, cuerpo)
			case "sign_v2":
				obtenido = UpstreamSignatureV2(bytesDeVector(t, caso, "secret_hex"), ts, nonce, metodo, uri, tenant, campoDeVector(t, caso, "session"), cuerpo)
			case "verify_v1":
				firma := UpstreamSignature(bytesDeVector(t, caso, "secret_hex"), ts, nonce, metodo, uri, tenant, cuerpo)
				obtenido = hmac.Equal([]byte(firma), []byte(campoDeVector(t, caso, "signature")))
			case "verify_v2":
				firma := UpstreamSignatureV2(bytesDeVector(t, caso, "secret_hex"), ts, nonce, metodo, uri, tenant, campoDeVector(t, caso, "session"), cuerpo)
				obtenido = hmac.Equal([]byte(firma), []byte(campoDeVector(t, caso, "signature")))
			default:
				t.Fatalf("%s: la función %q no tiene ejecutor en Go", caso.ID, caso.Fn)
			}

			var esperado any
			if err := json.Unmarshal(caso.Out, &esperado); err != nil {
				t.Fatalf("%s: out ilegible: %v", caso.ID, err)
			}
			if obtenido != esperado {
				t.Fatalf("%s: obtuve %#v, quería %#v", caso.ID, obtenido, esperado)
			}
		})
	}

	for _, fn := range []string{"canonical_v1", "sign_v1", "verify_v1", "canonical_v2", "sign_v2", "verify_v2"} {
		if vistas[fn] == 0 {
			t.Errorf("firma_upstream.json no trae casos de %s", fn)
		}
	}
	if len(vistas) != 6 {
		t.Errorf("funciones inesperadas en firma_upstream.json: %v", vistas)
	}
	if len(doc.Cases) < 50 {
		t.Errorf("firma_upstream.json trae %d casos; se esperaban al menos 50", len(doc.Cases))
	}
}

func TestHmacSha256CumpleLosVectoresOficialesDelRFC4231(t *testing.T) {
	doc := leerVectoresDelNucleo(t, "hmac_sha256")
	if len(doc.Cases) != 6 {
		t.Fatalf("hmac_sha256.json trae %d casos; el RFC 4231 aporta 6", len(doc.Cases))
	}
	for _, caso := range doc.Cases {
		if caso.Fn != "mac" {
			t.Fatalf("%s: función inesperada %q", caso.ID, caso.Fn)
		}
		mac := hmac.New(sha256.New, bytesDeVector(t, caso, "key_hex"))
		_, _ = mac.Write(bytesDeVector(t, caso, "data_hex"))
		var esperado string
		if err := json.Unmarshal(caso.Out, &esperado); err != nil {
			t.Fatalf("%s: out ilegible: %v", caso.ID, err)
		}
		if obtenido := hex.EncodeToString(mac.Sum(nil)); obtenido != esperado {
			t.Errorf("%s: obtuve %s, quería %s", caso.ID, obtenido, esperado)
		}
	}
}
```

Los tests literales de `firma_test.go` y `firma_v2_test.go` **se conservan** (son el segundo candado: si alguien
regenera el JSON con otra fórmula, el literal sigue fallando).

`gateway-go.yml`: en `push.paths` y en `pull_request.paths` agregar, después de `'gateway-go/**'`:

```yaml
      # El test de firma lee los vectores compartidos del núcleo.
      - 'core-rs/vectores/v1/firma_upstream.json'
      - 'core-rs/vectores/v1/hmac_sha256.json'
```

Verificación (verde, luego rojo con un byte alterado en cada archivo que consume):

```
bash $S/verificar.sh contrato-vectores-firma-r3 2 'bash -c "cd gateway-go && test -z \"\$(gofmt -l .)\" && go vet ./... && go test -count=1 -race ./..."'
bash $S/verificar.sh contrato-vectores-firma-r3 2 'bash -c "set -o pipefail; cd gateway-go && test \"\$(go test -count=1 -v ./internal/proxy/ -run \"FirmaUpstreamCumple|RFC4231\" | grep -c -- \"--- PASS\")\" = 57"'
bash $S/verificar.sh contrato-vectores-firma-r3 2 --rojo 'bash .superpowers/minimax/contrato-vectores-firma/mutar-vector.sh core-rs/vectores/v1/firma_upstream.json -- bash -c "cd gateway-go && go test -count=1 ./internal/proxy/ -run FirmaUpstreamCumple"'
bash $S/verificar.sh contrato-vectores-firma-r3 2 --rojo 'bash .superpowers/minimax/contrato-vectores-firma/mutar-vector.sh --veredicto core-rs/vectores/v1/firma_upstream.json -- bash -c "cd gateway-go && go test -count=1 ./internal/proxy/ -run FirmaUpstreamCumple"'
bash $S/verificar.sh contrato-vectores-firma-r3 2 --rojo 'bash .superpowers/minimax/contrato-vectores-firma/mutar-vector.sh core-rs/vectores/v1/hmac_sha256.json -- bash -c "cd gateway-go && go test -count=1 ./internal/proxy/ -run RFC4231"'
```

Salidas esperadas: el primero `ok … gateway-go/internal/proxy`; el segundo cuenta `57` (55 subtests de
`firma_upstream` + los 2 tests padre; ensayado por el arquitecto, 0 `SKIP`); los rojos imprimen
`mutar-vector: … alterado firma_upstream-sign_v1-0001 (hex)` y `--- FAIL: …/firma_upstream-sign_v1-0001`,
`alterado firma_upstream-verify_v1-0001 (veredicto)` y `--- FAIL: …/firma_upstream-verify_v1-0001`, y
`alterado hmac_sha256-mac-0001 (hex)` con `hmac_sha256-mac-0001: obtuve …`. Un rojo que falle por otra causa
(compilación, archivo ausente) no vale.

Criterios: todos los casos de `firma_upstream.json` pasan contra `firma.go` sin tocarlo; alterar un byte de una
salida pone rojo el test; el workflow se dispara si cambia el vector.

## Tarea 3: la app (PHP) consume los vectores; hefesto-php los declara

Archivos:
- `tests/Generador/Contrato/FirmaVectoresTest.php` (nuevo, exactamente este contenido)
- `tests/Generador/CiDelNucleoTest.php` (dos candados nuevos de CI, al final)

Prerrequisitos (una sola vez, sin leer `.env`): `~/bin/carga-segura cvf-composer -- composer install
--no-interaction --no-progress` en la raíz y `test -f .env || { cp .env.example .env && php artisan key:generate; }`.
Estos tests no tocan la base de datos (no usan `RefreshDatabase`).

```php
<?php

declare(strict_types=1);

use App\Services\HeadlessApi\CmsWebhookSignature;
use Illuminate\Http\Request;
use Illuminate\Support\Carbon;

/*
 * Contrato de la firma del webhook CMS con vectores únicos: core-rs/vectores/v1/firma_cms_webhook.json
 * (y hmac_sha256.json, RFC 4231), producidos por core-rs/vectores/v1/generar.py con una implementación
 * independiente en Python. Vive en tests/Generador porque lee core-rs/, que no viaja al proyecto generado.
 */

/** @return list<array{id: string, fn: string, in: array<string, string>, out: mixed}> */
function casosDeFirmaDelNucleo(string $suite, string $funcion): array
{
    $ruta = base_path("core-rs/vectores/v1/{$suite}.json");
    expect(is_file($ruta))->toBeTrue("Falta {$ruta}");

    $documento = json_decode((string) file_get_contents($ruta), true, 512, JSON_THROW_ON_ERROR);
    expect($documento['schema'])->toBe('hefesto.vectores/v1')
        ->and($documento['suite'])->toBe($suite);

    return array_values(array_filter(
        $documento['cases'],
        static fn (array $caso): bool => $caso['fn'] === $funcion,
    ));
}

beforeEach(function (): void {
    // Con el secreto de config vacío, CmsWebhookSignature cae a getenv(): se aísla.
    $this->secretoDelEntorno = getenv('HEFESTO_CMS_WEBHOOK_SECRET');
    putenv('HEFESTO_CMS_WEBHOOK_SECRET');
});

afterEach(function (): void {
    if (is_string($this->secretoDelEntorno)) {
        putenv('HEFESTO_CMS_WEBHOOK_SECRET='.$this->secretoDelEntorno);
    }
});

it('sign reproduce cada vector de firma_cms_webhook.json', function (): void {
    $casos = casosDeFirmaDelNucleo('firma_cms_webhook', 'sign');
    expect(count($casos))->toBeGreaterThanOrEqual(10);

    foreach ($casos as $caso) {
        $e = $caso['in'];

        expect((new CmsWebhookSignature)->sign($e['payload'], $e['timestamp'], $e['event_id'], $e['secret']))
            ->toBe($caso['out'], $caso['id']);
    }
});

it('verify da el veredicto, el código y el event_id de cada vector de firma_cms_webhook.json', function (): void {
    $casos = casosDeFirmaDelNucleo('firma_cms_webhook', 'verify');
    expect(count($casos))->toBeGreaterThanOrEqual(40);

    foreach ($casos as $caso) {
        $e = $caso['in'];
        config()->set('headless.rebuild.webhook_secret', $e['secret']);
        config()->set('headless.rebuild.webhook_tolerance', $e['tolerance']);
        $this->travelTo(Carbon::createFromTimestamp((int) $e['now']));

        $peticion = Request::create('/api/v1/webhooks/cms', 'POST', server: [
            'HTTP_X_HEFESTO_EVENT_ID' => $e['event_id'],
            'HTTP_X_HEFESTO_TIMESTAMP' => $e['timestamp'],
            'HTTP_X_HEFESTO_SIGNATURE' => $e['signature'],
            'CONTENT_TYPE' => 'application/json',
        ], content: $e['payload']);

        expect((new CmsWebhookSignature)->verify($peticion))->toBe($caso['out'], $caso['id']);
    }
});

it('hash_hmac sha256 de PHP cumple los vectores oficiales del RFC 4231', function (): void {
    $casos = casosDeFirmaDelNucleo('hmac_sha256', 'mac');
    expect($casos)->toHaveCount(6);

    foreach ($casos as $caso) {
        $clave = hex2bin($caso['in']['key_hex']);
        $datos = hex2bin($caso['in']['data_hex']);
        expect($clave)->toBeString()->and($datos)->toBeString();

        expect(hash_hmac('sha256', (string) $datos, (string) $clave))->toBe($caso['out'], $caso['id']);
    }
});

it('los archivos de firma que lee la app solo traen las funciones que la app ejecuta', function (): void {
    foreach (['firma_cms_webhook' => ['sign', 'verify'], 'hmac_sha256' => ['mac']] as $suite => $funciones) {
        $documento = json_decode((string) file_get_contents(base_path("core-rs/vectores/v1/{$suite}.json")), true, 512, JSON_THROW_ON_ERROR);
        $vistas = array_values(array_unique(array_column($documento['cases'], 'fn')));
        sort($vistas);

        expect($vistas)->toBe($funciones, $suite);
    }
});
```

Al final de `tests/Generador/CiDelNucleoTest.php` (usa sus helpers `workflowDeCi`, `pasosDe`, `disparadoresDe`):

```php
it('core-rs vigila los vectores canónicos con test_generar.py', function (): void {
    $todos = pasosDe(workflowDeCi('core-rs'), 'rust');
    $pasos = array_filter(
        $todos,
        fn (array $paso): bool => str_contains((string) ($paso['run'] ?? ''), 'unittest discover -s core-rs/vectores/v1'),
    );
    $indice = array_key_first($pasos);
    $pasos = array_values($pasos);

    // Justo después del paso que define steps.nucleo; si quedara antes, su `if` lo saltaría siempre.
    expect($indice)->not->toBeNull()->toBeGreaterThan(0)
        ->and($todos[$indice - 1]['id'] ?? null)->toBe('nucleo')
        ->and($pasos[0])->not->toHaveKey('continue-on-error');

    expect($pasos)->toHaveCount(1)
        ->and(trim((string) $pasos[0]['run']))->toBe("python3 -m unittest discover -s core-rs/vectores/v1 -p 'test_*.py'")
        ->and($pasos[0]['if'] ?? null)->toBe("steps.nucleo.outputs.presente == 'true'")
        ->and($pasos[0])->not->toHaveKey('working-directory');
});

it('gateway-go se dispara con los vectores de firma que lee su test', function (): void {
    $on = disparadoresDe(workflowDeCi('gateway-go'));

    foreach (['pull_request', 'push'] as $evento) {
        expect($on[$evento]['paths'])->toContain(
            'gateway-go/**',
            'core-rs/vectores/v1/firma_upstream.json',
            'core-rs/vectores/v1/hmac_sha256.json',
            '.github/workflows/gateway-go.yml',
        );
    }
});
```


Verificación (verde; luego rojos con un dato alterado en cada archivo que lee la app):

```
bash $S/verificar.sh contrato-vectores-firma-r3 3 '~/bin/carga-segura cvf-pest-app -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Contrato/FirmaVectoresTest.php tests/Generador/CiDelNucleoTest.php tests/Generador/PresetsDelNucleoPoliglotaTest.php'
bash $S/verificar.sh contrato-vectores-firma-r3 3 --rojo '~/bin/carga-segura cvf-rojo-sign -- bash .superpowers/minimax/contrato-vectores-firma/mutar-vector.sh core-rs/vectores/v1/firma_cms_webhook.json -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Contrato/FirmaVectoresTest.php'
bash $S/verificar.sh contrato-vectores-firma-r3 3 --rojo '~/bin/carga-segura cvf-rojo-verify -- bash .superpowers/minimax/contrato-vectores-firma/mutar-vector.sh --veredicto core-rs/vectores/v1/firma_cms_webhook.json -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Contrato/FirmaVectoresTest.php'
bash $S/verificar.sh contrato-vectores-firma-r3 3 --rojo '~/bin/carga-segura cvf-rojo-hmac -- bash .superpowers/minimax/contrato-vectores-firma/mutar-vector.sh core-rs/vectores/v1/hmac_sha256.json -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Contrato/FirmaVectoresTest.php'
bash $S/verificar.sh contrato-vectores-firma-r3 3 '~/bin/carga-segura cvf-pint -- ./vendor/bin/pint --test tests/Generador/Contrato/FirmaVectoresTest.php tests/Generador/CiDelNucleoTest.php packages/hefesto-php/tests/Vectores.php'
bash $S/verificar.sh contrato-vectores-firma-r3 3 '~/bin/carga-segura cvf-pest-paquete -- bash -c "cd packages/hefesto-php && php -d memory_limit=1G vendor/bin/pest"'
bash $S/verificar.sh contrato-vectores-firma-r3 3 '~/bin/carga-segura cvf-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $S/verificar.sh contrato-vectores-firma-r3 3 '~/bin/carga-segura cvf-phpstan-paquete -- bash -c "cd packages/hefesto-php && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress"'
```

Salidas esperadas: el Pest de la app en verde con los 4 tests de `FirmaVectoresTest` y los 2 candados nuevos de
`CiDelNucleoTest`; los rojos imprimen `alterado firma_cms_webhook-sign-0001 (hex)`,
`alterado firma_cms_webhook-verify-0001 (veredicto)` y `alterado hmac_sha256-mac-0001 (hex)` y Pest falla con ese
id en el mensaje; Pint `PASS`; Pest del paquete verde; PHPStan `[OK] No errors` en los dos análisis. Ninguno de los
dos analiza `tests/` (`phpstan.neon:30-37` y `packages/hefesto-php/phpstan.neon`); no se agrega
`tests/Vectores.php` a PHPStan en este carril porque ya trae 2 errores de nivel 8 anteriores a este plan
(medido por el arquitecto el 2026-12-01): queda fuera de alcance. Un rojo
por otra causa (sin vendor, sin `.env`, error de sintaxis) no vale.

Criterios: los 51 casos CMS pasan contra `CmsWebhookSignature` sin tocarlo; alterar un byte pone rojo el test;
la suite completa de `hefesto-php` (incluidos `EsqueletoTest` y `ParidadCompletaTest`) queda verde; PHPStan 8
verde en la raíz y en el paquete.

## Verificación final

`red-team-fuzzer` y `universal-pattern-detector` son herramientas del entorno del Xeon (en `PATH`, versión la
instalada); éxito = código de salida 0; salida 1 = hallazgo alto, se corrige (regla del flujo).

```
bash $S/verificar.sh contrato-vectores-firma-r3 final 'python3 -m unittest discover -s core-rs/vectores/v1 -p "test_*.py"'
bash $S/verificar.sh contrato-vectores-firma-r3 final 'red-team-fuzzer .'
bash $S/verificar.sh contrato-vectores-firma-r3 final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada: unittest `OK`; los dos escáneres con salida 0 (sin hallazgos altos). Un hallazgo alto se corrige
antes de revisar.

## Fuera de alcance

- Cambiar código de producción (`firma.go`, `CmsWebhookSignature`, `CloudflareGitRebuilder`). Si un vector
  revela un defecto, va a `bloqueo.md`, no se arregla aquí.
- La ambigüedad del `.` en la cadena del webhook CMS: queda fijada por vector y reportada; cambiar el formato es
  un cambio de contrato con su propio carril.
- Consumidores fuera de este repo: `calify-fit-api` (`PuertaDelGatewayConfiguracionTest`), `hefesto-portal`
  (`SignerTest`) y `hefesto-bundle` (nodo n8n `zz-hmac`). El vector `n8n-hmac` de la spec se crea en el carril
  de esos repos, porque aquí no tendría ningún consumidor que lo ejecute.
- Reescribir `firma_test.go`/`firma_v2_test.go` o `HeadlessRebuildWebhookTest.php`: se conservan.
- Un consumidor Rust de las firmas (no hay firma en `core-rs/crates`).
- Corregir los 2 errores de PHPStan nivel 8 que ya tiene `packages/hefesto-php/tests/Vectores.php`.
- Correr `tests/Feature/HeadlessRebuildWebhookTest.php` (usa `RefreshDatabase` y MariaDB): no cambia en este carril.
- Exportar o fijar `CARGA_MAX_*` o cualquier `CARGA_*` que afloje `carga-segura`: prohibido.

Crítica de Gemini (agy, gemini-4-neon-high, 2026-12-01): 9 objeciones, todas incorporadas (comandos con
carga-segura y sin BD, candados de CI en CiDelNucleoTest, salto Go acotado, Pint, salidas esperadas y rojos de
verify/hmac, NO_PORTADAS en la Tarea 1, textos corregidos, índices por id, gitleaks). DeepSeek no se consultó: su
freno de secretos saltó con los secretos de prueba del plan (valores públicos de vectores, no credenciales).

Crítica de Copilot, ronda 5: CRITICA: SIN_OBJECIONES. Crítica cerrada.

Crítica de Copilot, ronda 4: CRITICA: OBJECIONES (1, de fondo), incorporada: el caso válido y los cuatro de
precedencia (`verify-0001`, `0038`-`0041`) quedan anclados por id con su salida completa
(`test_cms_verify_ancla_el_valido_y_la_precedencia_por_id`).

Crítica de Copilot, ronda 3: CRITICA: OBJECIONES (2), incorporadas: preámbulo obligatorio en la misma invocación
de cada comando; la promesa del rojo se limita a las salidas (`out`), y el `--check` cubre las entradas.

Crítica de Copilot, ronda 2: CRITICA: OBJECIONES (5). Incorporadas: conteos exactos por función
(`test_conteo_exacto_por_funcion`); la promesa del rojo se limita a los campos comprobados. Respondidas sin cambio:
(a) `ci.yml` no filtra por rutas (corre en todo PR a develop/main, `ci.yml:8-11`), así que los vectores PHP siempre
se prueban; (b) si un runner no tuviera `python3`, el paso falla con 127 a la vista, no se salta; (c)
`red-team-fuzzer` y `universal-pattern-detector` son la verificación obligatoria del flujo de César (salida 0 = sin
hallazgos altos) y analizan el diff, no imprimen secretos; (d) la prueba del controlador con cuerpo escalar y la
mitigación (firma inequívoca con prefijo de largo) son el carril `cms-webhook-firma-inequivoca`, ya planificado.

Crítica de Copilot (2026-12-01, regla de zona sensible de César), ronda 1: CRITICA: OBJECIONES (6). Incorporadas:
el salto Go se justifica con `Exclusiones.php:103`; el diagnóstico de la colisión CMS ya no la descarta (escalares
JSON colisionan; el controlador responde 422, riesgo pendiente con carril propio); el candado de `core-rs.yml` exige
que el paso vaya justo después de `id: nucleo` y sin `continue-on-error`; preámbulo `export PATH…; S=…` explícito;
el README nombra la excepción de los casos de precedencia; criterio de éxito de los escáneres finales (salida 0).

Crítica de un Opus de solo lectura (2026-12-01, regla de zona sensible de dev-8a, posterior al primer sellado):
sin bloqueantes. Incorporados: el conteo Go se compara con `= 57` bajo `pipefail` (antes un fallo quedaba verde);
la firma CMS fija se llama «de referencia» (no sale de `HeadlessRebuildWebhookTest`, que firma con `now()`); el
README aclara que `verify_*` de upstream es especificación; el comentario de la saturación ya no promete fijarla.
Anotados sin cambio: el rojo de `verify` altera un veredicto válido (la comparación con `toBe` del arreglo completo
ya detecta un código de error cambiado); el `.env` de prueba se copia de `.env.example` sin leerse; `mutar-vector.sh`
(en `.superpowers/minimax/contrato-vectores-firma/`) es arnés del arquitecto y el constructor no lo edita.

PLAN_LISTO
