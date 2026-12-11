# Plan: cms-webhook-firma-inequivoca (prioridad baja; aprobado por dev-8a el 2026-12-01)

Repo: `hefesto-scaffold`, worktree `~/ai-worktrees/hefesto-cms-webhook-firma-inequivoca`, rama
`feature/cms-webhook-firma-inequivoca`. **Depende de `contrato-vectores-firma`**: se creó desde
`feature/contrato-vectores-firma` (`b42aa4bc`, solo el plan) y, ANTES de construir, se rebasa sobre esa rama ya
construida y aprobada (`git rebase feature/contrato-vectores-firma`), porque usa su `generar.py`, su suite
`firma_cms_webhook` y su `tests/Generador/Contrato/FirmaVectoresTest.php`. Se sella recién entonces (y después de
la pausa de carga). Entidad: Hefesto.

**Rebase hecho (dev-8c, 2-dic):** rama rebasada sobre `feature/contrato-vectores-firma` construida (`a9798931`:
Tareas 1-3 de vectores más la corrección de `core-rs.yml`). Vectores sigue sin APROBADO definitivo solo por los dos jobs del CI
que fallan en todo el scaffold (composer audit y gitleaks de la historia); su evidencia local está completa (slug
`contrato-vectores-firma-r3`).

Objetivo: la firma del webhook CMS deja de ser ambigua. Una versión 2 con prefijo de largo y contexto propio,
emitida por el núcleo y aceptada por el verificador; la v1 sigue aceptándose durante una ventana configurable.

## Diagnóstico

1. **La ambigüedad.** `app/Services/HeadlessApi/CmsWebhookSignature.php:27` firma
   `"$timestamp.$eventId.$payload"`. El event_id admite `.` (`:42`, `/^[A-Za-z0-9._:-]+$/`), así que
   `(event_id "x", payload "a.b")` y `(event_id "x.a", payload "b")` producen el mismo mensaje y la misma firma.
   Lo fijan los vectores `firma_cms_webhook-sign-0008` y `-0009` del carril `contrato-vectores-firma`.
   - Impacto hoy: bajo. El controlador exige un cuerpo JSON (`app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php:33-43`),
     que empieza con `{`, y el event_id no admite `{`; correr el límite entre event_id y payload deja un JSON
     inválido. Pero el event_id es la llave de deduplicación (`:53`): la ambigüedad no debe depender de que el
     cuerpo sea JSON.
2. **Emisor.** `app/Services/HeadlessApi/CloudflareGitRebuilder.php:196-213` (`signedHeaders`) firma con `sign()`
   y manda `X-Hefesto-Signature` al dispatch de GitHub (`:113-120`) y al deploy hook (`:130-131`, cuerpo = payload).
3. **Verificador.** `CmsWebhookSignature::verify` (`:31-66`): secreto → event_id → timestamp → ventana → formato
   `/^sha256=([a-f0-9]{64})$/` → `hash_equals`. El controlador responde 401 con el código (`:29-31`).
4. **Contrato publicado.** `schemas/openapi/headless-v1.json:167` (`WebhookSignature`, patrón
   `^sha256=[a-f0-9]{64}$`) y su copia `presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json`
   (las alinea `tests/Generador/FrontendAstroReactTest.php:174-`). Documentación:
   `docs/HEADLESS-API-OPENAPI.md:20-22` y `docs/superpowers/arquitectura/nucleo-v6.md:465,552`.
5. **Configuración.** `config/headless.php:66-69` (`rebuild.webhook_secret`, `webhook_tolerance`) con
   `$leerEntorno = env(...)` (`:14`); `.env.example:168-169`; `tests/Feature/EnvExampleCompletoTest.php` exige que
   toda clave leída esté en `.env.example`.
6. **Go no implementa esta firma.** El gateway solo la deja pasar: `gateway-go/internal/auth/hmac.go:29-32` usa su
   propia cabecera, y `gateway-go/internal/server/server_test.go:454-570`
   (`TestServerConviveConLaFirmaDelWebhookDelCMS`) simula el formato de Laravel con
   `regexp.MustCompile(`^sha256=[a-f0-9]{64}$`)` (`:455`). Ese test debe aceptar la v2 y probar que viaja intacta.
   Con la cabecera heredada (`HEFESTO_GW_HMAC_HEADER=X-Hefesto-Signature`), `hmac.go:117` manda a `checkV2`
   todo valor que contenga `v2=`: un `v2=<hex>` del CMS se rechaza igual que hoy el `sha256=` (401 del gateway).

## Esquema elegido (v2)

```
mensaje_v2 = "hefesto-cms/v2." + str(len_bytes(event_id)) + ":" + event_id + "." + timestamp + "." + payload
cabecera   = "v2=" + hex_minúscula(HMAC-SHA256(secreto_recortado, mensaje_v2))
```

- **Prefijo de largo** del event_id (en bytes; hoy es ASCII por la regex): el límite entre event_id y lo que sigue
  queda fijado aunque el event_id lleve `.`; el timestamp son solo dígitos, así que el siguiente `.` separa
  timestamp y payload sin ambigüedad. Es el esquema que pidió dev-8a.
- **Contexto `hefesto-cms/v2.`**: separa dominios. Un mensaje v1 empieza con dígitos y uno v2 con `h`, así que una
  firma v1 nunca es una firma v2 válida del mismo secreto, y al revés.
- **Cabecera `v2=`** (pedida por dev-8a). Se ancla con `^…$`: el formato del gateway (`t=…,v1=…` o con `v2=`
  adentro) no la satisface.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son dos variantes de una misma función (`sign`/`signV2`) y una
  rama en `verify`; un Strategy por versión agregaría una jerarquía para dos casos fijos y una ventana temporal.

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
- **Lo que necesita contenedor lo corre el ARQUITECTO, no el constructor.** Los tests con base de datos
  (`tools/dev/test-aislado.sh`, que usa `docker run`) los lanza el arquitecto por `carga-segura` con `verificar.sh`
  cuando el constructor termina la tarea. El constructor escribe esos tests completos y corre solo los comandos sin
  contenedor de su tarea; los pasos marcados **[ARQUITECTO]** no los ejecuta.

## Reglas para el constructor

- Lo pesado (composer, Pest, PHPStan, la suite aislada) va por `~/bin/carga-segura <nombre> -- <comando>`.
  **Prohibido** exportar o fijar `CARGA_MAX_*` o cualquier `CARGA_*` que afloje los frenos.
- Cada comando Bash empieza con `export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH";`.
- Commits en español, sin atribución a IA, con `git -c core.fsmonitor=false commit --only -- <rutas>`. Nunca
  `git stash`. No leer `.env`. Nunca `HUMAN_OVERRIDE`.
- Toda verificación con `bash $S/verificar.sh cms-webhook-firma-inequivoca <N|final> [--rojo] '<cmd>'`.
- Los vectores los escribe `python3 core-rs/vectores/v1/generar.py`, nunca a mano. Los casos existentes de
  `firma_cms_webhook` (`sign`, `verify`) NO cambian: `generar.py --check` antes de agregar los nuevos debe dar
  `VECTORES_OK sin cambios`.

## Prerrequisito: dependencias (antes de la Tarea 1)

El worktree no tiene `vendor/` ni `packages/hefesto-php/vendor/` (están ignorados). Sin ellos, Pest, Pint y PHPStan de
las Tareas 1, 2 y 4 fallan por entorno. Primero:

```
~/bin/carga-segura cwfi-composer -- composer install --no-interaction --no-progress
~/bin/carga-segura cwfi-composer-paquete -- bash -c "cd packages/hefesto-php && composer install --no-interaction --no-progress"
```

Si `composer install` falla, se prueba `composer dump-autoload --no-scripts`. Si tampoco alcanza, se escribe
`bloqueo.md` y se para. Nunca `docker`.

## Tarea 1: vectores v2 (Python, independiente)

Archivos: `core-rs/vectores/v1/test_generar.py` (primero), `core-rs/vectores/v1/generar.py`,
`core-rs/vectores/v1/firma_cms_webhook.json` (regenerado), `core-rs/vectores/README.md`,
`packages/hefesto-php/tests/Vectores.php` (`NO_PORTADAS['firma_cms_webhook']`: agregar `canonical_v2`, `sign_v2` y
`verify_v2` con el mismo porqué que `sign`/`verify`).

### 1.1 Tests primero

En `test_generar.py`: `CATALOGO["firma_cms_webhook"] = {"sign", "verify", "canonical_v2", "sign_v2", "verify_v2"}`
y `MINIMOS["firma_cms_webhook"] = 95`. En la clase `FirmasCompartidas`, agregar (los conteos exactos van en un test
propio: no existe ningún `CONTEOS_EXACTOS` en `core-rs/`):

```python
    def test_cms_v2_conteos_exactos(self):
        self.assertEqual(len(self.casos("firma_cms_webhook", "canonical_v2")), 10)
        self.assertEqual(len(self.casos("firma_cms_webhook", "sign_v2")), 10)
        self.assertGreaterEqual(len(self.casos("firma_cms_webhook", "verify_v2")), 24)

    def test_cms_v2_separa_los_pares_que_v1_confunde(self):
        v1 = {c["id"]: c["out"] for c in self.casos("firma_cms_webhook", "sign")}
        v2 = {c["id"]: c["out"] for c in self.casos("firma_cms_webhook", "sign_v2")}
        self.assertEqual(v1["firma_cms_webhook-sign-0008"], v1["firma_cms_webhook-sign-0009"])
        self.assertNotEqual(v2["firma_cms_webhook-sign_v2-0008"], v2["firma_cms_webhook-sign_v2-0009"])

    def test_cms_canonica_v2_lleva_contexto_y_largo(self):
        salidas = [c["out"] for c in self.casos("firma_cms_webhook", "canonical_v2")]
        self.assertIn("hefesto-cms/v2.1:x.1763130000.a.b", salidas)
        self.assertIn("hefesto-cms/v2.3:x.a.1763130000.b", salidas)

    # Fijado de forma independiente por el arquitecto el 2026-12-01 con `openssl dgst -sha256 -hmac` sobre el
    # mensaje v2 del caso base (sign-0001): no sale de generar.py.
    KAT_CMS_V2 = "v2=f7563a995f065ab7aa87c62c3ff33be69b7d295bbe0c32abd1a127aaae45f2ff"

    def test_cms_v2_conserva_la_firma_fijada_de_forma_independiente(self):
        v2 = {c["id"]: c["out"] for c in self.casos("firma_cms_webhook", "sign_v2")}
        self.assertEqual(v2["firma_cms_webhook-sign_v2-0001"], self.KAT_CMS_V2)

    def test_cms_v2_tiene_formato_propio(self):
        for c in self.casos("firma_cms_webhook", "sign_v2"):
            self.assertRegex(c["out"], r"\Av2=[0-9a-f]{64}\Z", c["id"])

    def test_cms_verify_v2_escenarios_por_id(self):
        casos = {c["id"]: c for c in self.casos("firma_cms_webhook", "verify_v2")}
        esperado = {
            1: (True, None), 2: (False, None), 3: (True, None), 4: (False, "signature_version_rejected"),
            5: (True, "invalid_signature"), 6: (False, "invalid_signature"),
            7: (True, "invalid_signature"), 8: (False, "invalid_signature"),
            9: (True, "invalid_signature"), 10: (False, "signature_version_rejected"),
            11: (True, "invalid_signature"), 12: (False, "invalid_signature"),
            13: (True, None), 14: (False, "signature_version_rejected"),
        }
        for n, (acepta, error) in esperado.items():
            caso = casos[f"firma_cms_webhook-verify_v2-{n:04d}"]
            self.assertEqual(caso["in"]["accept_v1"], acepta, caso["id"])
            self.assertEqual(caso["out"]["error"], error, caso["id"])
            self.assertEqual(caso["out"]["valid"], error is None, caso["id"])
        for n in (1, 2, 5, 6, 7, 8, 11, 12):
            self.assertTrue(casos[f"firma_cms_webhook-verify_v2-{n:04d}"]["in"]["signature"].startswith("v2="))
        for n in (3, 4, 9, 10, 13, 14):
            self.assertTrue(casos[f"firma_cms_webhook-verify_v2-{n:04d}"]["in"]["signature"].startswith("sha256="))
        for n in (11, 12, 13, 14):
            self.assertEqual(
                (casos[f"firma_cms_webhook-verify_v2-{n:04d}"]["in"]["event_id"],
                 casos[f"firma_cms_webhook-verify_v2-{n:04d}"]["in"]["payload"]), ("x.a", "b"))

    def test_cms_verify_v2_cubre_la_ventana_de_transicion(self):
        casos = self.casos("firma_cms_webhook", "verify_v2")
        self.assertEqual({type(c["in"]["accept_v1"]) for c in casos}, {bool})
        errores = {(c["in"]["accept_v1"], c["out"]["error"]) for c in casos}
        for esperado in (
            (True, None), (False, None), (False, "signature_version_rejected"),
            (True, "invalid_signature"), (False, "invalid_signature"),
            (True, "invalid_signature_format"), (True, "expired_timestamp"),
        ):
            self.assertIn(esperado, errores)
        for c in casos:
            self.assertEqual(list(c["out"]), ["valid", "error", "event_id"], c["id"])
```

En la clase `Documentacion` (que ya lee `self.readme` en `setUp`), agregar:

```python
    def test_el_readme_documenta_la_firma_v2_del_cms(self):
        for texto in ("signature_version_rejected", "Firma v2 del webhook CMS", "hefesto-cms/v2."):
            self.assertIn(texto, self.readme)
```

`test_los_montos_viajan_como_cadena_decimal_y_no_hay_flotantes` ya acepta booleanos (`accept_v1`).

Rojo:

```
bash $S/verificar.sh cms-webhook-firma-inequivoca 1 --rojo 'python3 -m unittest discover -s core-rs/vectores/v1 -p "test_*.py"'
```

Salida esperada del rojo: `FAILED`. Fallan siete de los ocho tests nuevos (los siete de `FirmasCompartidas` menos
`test_cms_v2_tiene_formato_propio`, que pasa sin datos porque recorre una lista vacía, más
`test_el_readme_documenta_la_firma_v2_del_cms`) y `test_esquema_de_cada_suite` (faltan las funciones y no llega al
mínimo de 95). El formato propio lo cubren el esquema y los conteos.

Efecto esperado en la app: desde que `firma_cms_webhook.json` trae `canonical_v2`, `sign_v2` y `verify_v2`, el test
«los archivos de firma que lee la app solo traen las funciones que la app ejecuta» (`FirmaVectoresTest.php:89-97`)
queda en rojo hasta la Tarea 2.2. Es esperado: **no se toca en la Tarea 1**.

### 1.2 Generador

1. Refactor sin cambio de salida: extraer de `cms_verificar` las comprobaciones previas a la firma a
   `cms_previas(secreto, tolerancia, ahora, evento, sello) -> dict | tuple[str, str, str]` (devuelve el dict de
   error, o `(s, e, t)` recortados). `cms_verificar` queda como `cms_previas` + formato v1 + comparación.
   Comprobar: `python3 core-rs/vectores/v1/generar.py --check` → `VECTORES_OK sin cambios`.
2. Agregar (junto al resto del webhook CMS):

```python
CMS_FIRMA_V2_RE = re.compile(r"v2=([a-f0-9]{64})")


def cms_canonica_v2(cuerpo: str, sello: str, evento: str) -> str:
    return f"hefesto-cms/v2.{len(evento.encode('utf-8'))}:{evento}.{sello}.{cuerpo}"


def cms_firmar_v2(cuerpo: str, sello: str, evento: str, secreto: str) -> str:
    mensaje = cms_canonica_v2(cuerpo, sello, evento).encode("utf-8")
    return "v2=" + hmac.new(secreto.encode("utf-8"), mensaje, hashlib.sha256).hexdigest()


def cms_verificar_v2(acepta_v1: bool, secreto: str, tolerancia: str, ahora: str, evento: str, sello: str, firma: str, cuerpo: str) -> dict:
    previo = cms_previas(secreto, tolerancia, ahora, evento, sello)
    if isinstance(previo, dict):
        return previo
    s, e, t = previo
    f = firma.strip(PHP_TRIM)
    v2 = CMS_FIRMA_V2_RE.fullmatch(f)
    if v2 is not None:
        ok = hmac.compare_digest(cms_firmar_v2(cuerpo, t, e, s), "v2=" + v2.group(1))
    else:
        v1 = CMS_FIRMA_RE.fullmatch(f)
        if v1 is None:
            return {"valid": False, "error": "invalid_signature_format", "event_id": e}
        if not acepta_v1:
            return {"valid": False, "error": "signature_version_rejected", "event_id": e}
        ok = hmac.compare_digest(cms_firmar(cuerpo, t, e, s), "sha256=" + v1.group(1))
    if ok:
        return {"valid": True, "error": None, "event_id": e}
    return {"valid": False, "error": "invalid_signature", "event_id": e}
```

3. Casos (al final de la suite, después de `verify`, en este orden de funciones: `canonical_v2`, `sign_v2`,
   `verify_v2`):
   - `canonical_v2`, entrada `{"timestamp", "event_id", "payload"}`: los 10 pares de `CMS_FIRMAS` (sin el secreto),
     en el mismo orden. Así `canonical_v2-0008` es `hefesto-cms/v2.1:x.1763130000.a.b` y `-0009`
     `hefesto-cms/v2.3:x.a.1763130000.b`.
   - `sign_v2`, entrada `{"secret", "timestamp", "event_id", "payload"}`: los mismos 10 de `CMS_FIRMAS`, en el
     mismo orden (los índices 0008/0009 son el par de la colisión).
   - `verify_v2`, entrada `{"accept_v1", "secret", "tolerance", "now", "event_id", "timestamp", "signature",
     "payload"}` (`accept_v1` booleano JSON). Con la base de `_cms()` y `_V2 = cms_firmar_v2(CMS_CUERPO, CMS_AHORA,
     CMS_EVENTO, CMS_SECRETO)`, al menos estos, cada uno con `accept_v1` en `true` Y en `false` salvo que se diga.
     **IDs fijos:** los 14 primeros casos de `verify_v2` van en este orden exacto (los fija el test
     `test_cms_verify_v2_escenarios_por_id` de abajo): 0001/0002 escenario 1 (`true`/`false`), 0003/0004 escenario 2,
     0005/0006 escenario 3, 0007/0008 escenario 4, 0009/0010 escenario 5, 0011/0012 colisión v2 (`true`/`false`),
     0013/0014 colisión v1 (`true`/`false`); el resto (escenarios 7-10) después, en cualquier orden:
     1. firma v2 válida → válida (los dos valores);
     2. firma v1 válida (`_CMS_FIRMA`) → válida con `true`, `signature_version_rejected` con `false`;
     3. v2 con el payload cambiado en un byte → `invalid_signature`;
     4. v2 calculada como v1 (`"v2=" + _HEX_CMS`) → `invalid_signature` (dominios separados);
     5. v1 calculada como v2 (`"sha256=" + _V2[3:]`) → `invalid_signature` con `true`;
        `signature_version_rejected` con `false`;
     6. par de colisión: v2 firmada para `("x", "a.b")` presentada con `("x.a", "b")` → `invalid_signature`; la
        misma prueba con la firma v1 → **válida** con `true` (documenta por qué existe v2) y
        `signature_version_rejected` con `false`;
     7. `"v2=" + _V2[3:].upper()`, `"v2=" + _V2[3:-1]`, `"V2=" + _V2[3:]` → `invalid_signature_format`;
     8. `"  " + _V2 + "  "` → válida (recorte, igual que v1);
     9. v2 válida con sello vencido (`_ANTES_301`, firmado para ese sello) → `expired_timestamp` (el orden de las
        comprobaciones no cambia);
     10. secreto vacío con firma v2 → `webhook_not_configured`; event_id inválido con firma v2 → `invalid_event_id`.
   Mínimo total de la suite: 95 casos (51 existentes + 10 + 10 + ≥ 24). En `generar.py`, `_exigir(cms_firmar_v2(CMS_CUERPO,
   CMS_AHORA, CMS_EVENTO, CMS_SECRETO), "v2=f7563a995f065ab7aa87c62c3ff33be69b7d295bbe0c32abd1a127aaae45f2ff", "firma v2 fijada con openssl")`.

### 1.3 README

En la fila de `v1/firma_cms_webhook.json`: funciones `sign`, `verify`, `canonical_v2`, `sign_v2`, `verify_v2`, y el
código nuevo `signature_version_rejected`. Párrafo «Firma v2 del webhook CMS»: el mensaje, la cabecera, por qué
(los vectores 0008/0009) y la ventana de transición.

Verificación:

```
bash $S/verificar.sh cms-webhook-firma-inequivoca 1 'python3 -m unittest discover -s core-rs/vectores/v1 -p "test_*.py"'
bash $S/verificar.sh cms-webhook-firma-inequivoca 1 'python3 core-rs/vectores/v1/generar.py --check'
bash $S/verificar.sh cms-webhook-firma-inequivoca 1 '~/bin/carga-segura cwfi-pest-paquete -- bash -c "cd packages/hefesto-php && php -d memory_limit=1G vendor/bin/pest"'
bash $S/verificar.sh cms-webhook-firma-inequivoca 1 'gitleaks dir core-rs/vectores/v1 --no-banner --redact --config .gitleaks.toml'
```

Salida esperada: unittest `OK`; `VECTORES_OK sin cambios`; Pest del paquete verde; gitleaks `no leaks found`.

## Tarea 2: PHP — firma v2, ventana de transición y emisor v2

Archivos: `app/Services/HeadlessApi/CmsWebhookSignature.php`, `app/Services/HeadlessApi/CloudflareGitRebuilder.php`,
`config/headless.php`, `.env.example`, `tests/Generador/Contrato/FirmaVectoresTest.php`,
`tests/Feature/HeadlessRebuildWebhookTest.php`.

### 2.1 Tests primero

En `tests/Generador/Contrato/FirmaVectoresTest.php` (agregar `use Illuminate\Support\Facades\Log;` a los imports):
- El test «solo traen las funciones que la app ejecuta» pasa a esperar
  `['canonical_v2', 'sign', 'sign_v2', 'verify', 'verify_v2']` para `firma_cms_webhook`.
- Agregar:

```php
it('canonical_v2 y sign_v2 reproducen cada vector de firma_cms_webhook.json', function (): void {
    $canonicas = casosDeFirmaDelNucleo('firma_cms_webhook', 'canonical_v2');
    $firmas = casosDeFirmaDelNucleo('firma_cms_webhook', 'sign_v2');
    expect(count($canonicas))->toBe(10)
        ->and(count($firmas))->toBe(10)
        ->and((new CmsWebhookSignature)->signV2($firmas[0]['in']['payload'], $firmas[0]['in']['timestamp'], $firmas[0]['in']['event_id'], $firmas[0]['in']['secret']))
        ->toBe('v2=f7563a995f065ab7aa87c62c3ff33be69b7d295bbe0c32abd1a127aaae45f2ff');

    foreach ($canonicas as $caso) {
        $e = $caso['in'];
        expect(CmsWebhookSignature::canonicalV2($e['payload'], $e['timestamp'], $e['event_id']))
            ->toBe($caso['out'], $caso['id']);
    }

    foreach ($firmas as $caso) {
        $e = $caso['in'];
        expect((new CmsWebhookSignature)->signV2($e['payload'], $e['timestamp'], $e['event_id'], $e['secret']))
            ->toBe($caso['out'], $caso['id']);
    }
});

it('verify acepta v2 y, según la ventana, v1: cada vector verify_v2', function (): void {
    $casos = casosDeFirmaDelNucleo('firma_cms_webhook', 'verify_v2');
    expect(count($casos))->toBeGreaterThanOrEqual(24);

    foreach ($casos as $caso) {
        $e = $caso['in'];
        config()->set('headless.rebuild.webhook_secret', $e['secret']);
        config()->set('headless.rebuild.webhook_tolerance', $e['tolerance']);
        config()->set('headless.rebuild.webhook_accept_v1', $e['accept_v1']);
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

it('sin la clave de la ventana en la configuración, verify sigue aceptando v1', function (): void {
    $caso = casosDeFirmaDelNucleo('firma_cms_webhook', 'verify')[0];
    $e = $caso['in'];
    expect($caso['out']['valid'])->toBeTrue();
    $rebuild = config('headless.rebuild');
    unset($rebuild['webhook_accept_v1']);
    config()->set('headless.rebuild', $rebuild);
    config()->set('headless.rebuild.webhook_secret', $e['secret']);
    config()->set('headless.rebuild.webhook_tolerance', $e['tolerance']);
    $this->travelTo(Carbon::createFromTimestamp((int) $e['now']));

    $peticion = Request::create('/api/v1/webhooks/cms', 'POST', server: [
        'HTTP_X_HEFESTO_EVENT_ID' => $e['event_id'],
        'HTTP_X_HEFESTO_TIMESTAMP' => $e['timestamp'],
        'HTTP_X_HEFESTO_SIGNATURE' => $e['signature'],
        'CONTENT_TYPE' => 'application/json',
    ], content: $e['payload']);

    expect(config()->has('headless.rebuild.webhook_accept_v1'))->toBeFalse()
        ->and((new CmsWebhookSignature)->verify($peticion))->toBe($caso['out']);
});

it('config/headless.php lee HEFESTO_CMS_WEBHOOK_ACCEPT_V1 como booleano estricto; lo inválido queda en null', function (): void {
    $clave = 'HEFESTO_CMS_WEBHOOK_ACCEPT_V1';
    $antes = [getenv($clave), $_ENV[$clave] ?? null, $_SERVER[$clave] ?? null];
    // Laravel lee $_SERVER, $_ENV y getenv(): las tres fuentes se fijan o limpian juntas.
    $fijar = function (?string $valor) use ($clave): void {
        if ($valor === null) {
            putenv($clave);
            unset($_ENV[$clave], $_SERVER[$clave]);

            return;
        }
        putenv("{$clave}={$valor}");
        $_ENV[$clave] = $valor;
        $_SERVER[$clave] = $valor;
    };
    $leer = function (?string $valor) use ($fijar): mixed {
        $fijar($valor);
        $config = require config_path('headless.php');

        return $config['rebuild']['webhook_accept_v1'];
    };

    try {
        expect($leer(null))->toBeTrue()
            ->and($leer('true'))->toBeTrue()
            ->and($leer('false'))->toBeFalse()
            ->and($leer('off'))->toBeFalse()
            ->and($leer(''))->toBeNull()
            ->and($leer('no'))->toBeFalse()
            ->and($leer('0'))->toBeFalse()
            ->and($leer('quizas'))->toBeNull();
    } finally {
        [$g, $e, $s] = $antes;
        $g === false ? putenv($clave) : putenv("{$clave}={$g}");
        if ($e === null) { unset($_ENV[$clave]); } else { $_ENV[$clave] = $e; }
        if ($s === null) { unset($_SERVER[$clave]); } else { $_SERVER[$clave] = $s; }
    }
});

it('con la ventana mal configurada, una firma v1 falla cerrada y avisa; la v2 sigue valiendo', function (): void {
    Log::spy();
    $v1 = casosDeFirmaDelNucleo('firma_cms_webhook', 'verify')[0];
    $v2 = array_values(array_filter(
        casosDeFirmaDelNucleo('firma_cms_webhook', 'verify_v2'),
        fn (array $c): bool => $c['out']['valid'] === true && str_starts_with($c['in']['signature'], 'v2='),
    ))[0];
    expect($v1['out']['valid'])->toBeTrue();

    foreach ([[$v1, ['valid' => false, 'error' => 'webhook_not_configured', 'event_id' => $v1['in']['event_id']]], [$v2, $v2['out']]] as [$caso, $esperado]) {
        $e = $caso['in'];
        config()->set('headless.rebuild.webhook_secret', $e['secret']);
        config()->set('headless.rebuild.webhook_tolerance', $e['tolerance']);
        config()->set('headless.rebuild.webhook_accept_v1', null);
        $this->travelTo(Carbon::createFromTimestamp((int) $e['now']));
        $peticion = Request::create('/api/v1/webhooks/cms', 'POST', server: [
            'HTTP_X_HEFESTO_EVENT_ID' => $e['event_id'],
            'HTTP_X_HEFESTO_TIMESTAMP' => $e['timestamp'],
            'HTTP_X_HEFESTO_SIGNATURE' => $e['signature'],
            'CONTENT_TYPE' => 'application/json',
        ], content: $e['payload']);

        expect((new CmsWebhookSignature)->verify($peticion))->toBe($esperado, $caso['id']);
    }

    // Exactamente un aviso: el de la firma v1; la v2 no avisa.
    Log::shouldHaveReceived('warning')->once()->with('cms_webhook_ventana_v1_mal_configurada');
});

it('con la ventana mal configurada, una v1 con HMAC falso no deja aviso (sin inundar el log)', function (): void {
    Log::spy();
    $e = casosDeFirmaDelNucleo('firma_cms_webhook', 'verify')[0]['in'];
    config()->set('headless.rebuild.webhook_secret', $e['secret']);
    config()->set('headless.rebuild.webhook_tolerance', $e['tolerance']);
    config()->set('headless.rebuild.webhook_accept_v1', null);
    $this->travelTo(Carbon::createFromTimestamp((int) $e['now']));

    for ($i = 0; $i < 5; $i++) {
        $peticion = Request::create('/api/v1/webhooks/cms', 'POST', server: [
            'HTTP_X_HEFESTO_EVENT_ID' => $e['event_id'],
            'HTTP_X_HEFESTO_TIMESTAMP' => $e['timestamp'],
            'HTTP_X_HEFESTO_SIGNATURE' => 'sha256='.str_repeat('0', 64),
            'CONTENT_TYPE' => 'application/json',
        ], content: $e['payload']);

        expect((new CmsWebhookSignature)->verify($peticion)['error'])->toBe('invalid_signature');
    }

    Log::shouldNotHaveReceived('warning');
});
```

En `tests/Feature/HeadlessRebuildWebhookTest.php` (agregar `use Illuminate\Support\Facades\Log;` a los imports), al final:

```php
it('un cuerpo escalar con firma válida no se encola (la colisión v1 no llega a procesarse)', function (): void {
    $cuerpo = '1.2';
    $timestamp = (string) now()->timestamp;
    $firma = (new App\Services\HeadlessApi\CmsWebhookSignature)->sign($cuerpo, $timestamp, 'x', 'secret-for-cms-webhook-32-bytes-long');

    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.10'])
        ->call('POST', '/api/v1/webhooks/cms', server: [
            'HTTP_X_HEFESTO_EVENT_ID' => 'x',
            'HTTP_X_HEFESTO_TIMESTAMP' => $timestamp,
            'HTTP_X_HEFESTO_SIGNATURE' => $firma,
            'CONTENT_TYPE' => 'application/json',
            'HTTP_ACCEPT' => 'application/json',
        ], content: $cuerpo)->assertStatus(422);

    expect(HeadlessRebuildOutbox::query()->where('event_id', 'x')->exists())->toBeFalse();
});

it('la ruta acepta una firma v2 real y la encola', function (): void {
    Http::fake(['api.github.com/*' => Http::response([], 204)]);
    $payload = ['resource' => 'onboarding-tours', 'action' => 'updated', 'key' => 'tour-v2'];
    $cuerpo = json_encode($payload, JSON_THROW_ON_ERROR);
    $eventId = 'cms-event-v2-entrada';
    $timestamp = (string) now()->timestamp;
    $firma = (new App\Services\HeadlessApi\CmsWebhookSignature)->signV2($cuerpo, $timestamp, $eventId, 'secret-for-cms-webhook-32-bytes-long');
    expect($firma)->toStartWith('v2=');

    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.10'])
        ->call('POST', '/api/v1/webhooks/cms', server: [
            'HTTP_X_HEFESTO_EVENT_ID' => $eventId,
            'HTTP_X_HEFESTO_TIMESTAMP' => $timestamp,
            'HTTP_X_HEFESTO_SIGNATURE' => $firma,
            'CONTENT_TYPE' => 'application/json',
            'HTTP_ACCEPT' => 'application/json',
        ], content: $cuerpo)->assertAccepted();

    expect(HeadlessRebuildOutbox::query()->where('event_id', $eventId)->exists())->toBeTrue();
});

it('con HEFESTO_CMS_WEBHOOK_SIGN_VERSION=v1 el emisor sigue firmando v1 (fase 1 del despliegue)', function (): void {
    config()->set('headless.rebuild.webhook_sign_version', 'v1');
    config()->set('headless.rebuild.github_repo', null);
    config()->set('headless.rebuild.github_token', null);
    config()->set('headless.rebuild.cloudflare_deploy_hook', 'https://hooks.example.test/deploy');
    Http::fake(['hooks.example.test/*' => Http::response([], 200)]);
    $payload = ['resource' => 'onboarding-tours', 'action' => 'published', 'key' => 'tour-fase-1'];
    $timestamp = now()->timestamp;

    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.10'])
        ->postJson('/api/v1/webhooks/cms', $payload, [
            'X-Hefesto-Event-Id' => 'cms-event-fase-1',
            'X-Hefesto-Timestamp' => (string) $timestamp,
            'X-Hefesto-Signature' => cmsSignature($payload, 'cms-event-fase-1', 'secret-for-cms-webhook-32-bytes-long', $timestamp),
        ])->assertAccepted();

    Http::assertSent(function (Illuminate\Http\Client\Request $enviada): bool {
        $firma = $enviada->header('X-Hefesto-Signature')[0] ?? '';
        $esperada = 'sha256='.hash_hmac(
            'sha256',
            ($enviada->header('X-Hefesto-Timestamp')[0] ?? '').'.'.($enviada->header('X-Hefesto-Event-Id')[0] ?? '').'.'.$enviada->body(),
            'secret-for-cms-webhook-32-bytes-long',
        );

        return hash_equals($esperada, $firma);
    });
});

it('el emisor firma v2 lo que recibió con firma v1 (canonicalV2 sobre el cuerpo enviado)', function (): void {
    config()->set('headless.rebuild.github_repo', null);
    config()->set('headless.rebuild.github_token', null);
    config()->set('headless.rebuild.cloudflare_deploy_hook', 'https://hooks.example.test/deploy');
    Http::fake(['hooks.example.test/*' => Http::response([], 200)]);
    // Unicode y barra: la firma tiene que corresponder a los bytes que el cliente HTTP envía de verdad.
    $payload = ['resource' => 'onboarding-tours', 'action' => 'published', 'key' => 'tour/ñandú-público'];
    $eventId = 'cms-event-v2';
    $timestamp = now()->timestamp;

    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.10'])
        ->postJson('/api/v1/webhooks/cms', $payload, [
            'X-Hefesto-Event-Id' => $eventId,
            'X-Hefesto-Timestamp' => (string) $timestamp,
            'X-Hefesto-Signature' => cmsSignature($payload, $eventId, 'secret-for-cms-webhook-32-bytes-long', $timestamp),
        ])->assertAccepted();

    Http::assertSent(function (Illuminate\Http\Client\Request $enviada): bool {
        $firma = $enviada->header('X-Hefesto-Signature')[0] ?? '';
        $sello = $enviada->header('X-Hefesto-Timestamp')[0] ?? '';
        $evento = $enviada->header('X-Hefesto-Event-Id')[0] ?? '';
        $esperada = 'v2='.hash_hmac(
            'sha256',
            App\Services\HeadlessApi\CmsWebhookSignature::canonicalV2($enviada->body(), $sello, $evento),
            'secret-for-cms-webhook-32-bytes-long',
        );

        return $enviada->url() === 'https://hooks.example.test/deploy'
            && str_starts_with($firma, 'v2=')
            && hash_equals($esperada, $firma);
    });
});

it('con la ventana cerrada, una firma v1 se rechaza con su propio código', function (): void {
    config()->set('headless.rebuild.webhook_accept_v1', false);
    $payload = ['resource' => 'onboarding-tours', 'action' => 'updated', 'key' => 'tour'];
    $timestamp = now()->timestamp;

    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.10'])
        ->postJson('/api/v1/webhooks/cms', $payload, [
            'X-Hefesto-Event-Id' => 'cms-event-v1-cerrado',
            'X-Hefesto-Timestamp' => (string) $timestamp,
            'X-Hefesto-Signature' => cmsSignature($payload, 'cms-event-v1-cerrado', 'secret-for-cms-webhook-32-bytes-long', $timestamp),
        ])->assertUnauthorized()->assertExactJson(['error' => 'signature_version_rejected']);

    expect(HeadlessRebuildOutbox::query()->where('event_id', 'cms-event-v1-cerrado')->exists())->toBeFalse();
});

it('aceptar una firma v1 durante la ventana deja un aviso sin datos sensibles', function (): void {
    Http::fake(['api.github.com/*' => Http::response([], 204)]);
    Log::spy();
    $payload = ['resource' => 'onboarding-tours', 'action' => 'updated', 'key' => 'tour'];
    $timestamp = now()->timestamp;

    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.10'])
        ->postJson('/api/v1/webhooks/cms', $payload, [
            'X-Hefesto-Event-Id' => 'cms-event-v1-aviso',
            'X-Hefesto-Timestamp' => (string) $timestamp,
            'X-Hefesto-Signature' => cmsSignature($payload, 'cms-event-v1-aviso', 'secret-for-cms-webhook-32-bytes-long', $timestamp),
        ])->assertAccepted();

    Log::shouldHaveReceived('notice')->once()
        ->withArgs(fn (string $mensaje, array $contexto = []): bool => $mensaje === 'cms_webhook_firma_v1_aceptada' && $contexto === []);
});
```

Rojos (antes del código):

```
bash $S/verificar.sh cms-webhook-firma-inequivoca 2 --rojo '~/bin/carga-segura cwfi-rojo-vectores -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Contrato/FirmaVectoresTest.php'
```

Salida esperada: `Call to undefined method …signV2` / `…canonicalV2` y `webhook_accept_v1` nulo.

**[ARQUITECTO]** Antes de que el constructor escriba el código de 2.2 (el constructor commitea primero solo los
tests y se detiene a esperar), el arquitecto corre el rojo con base de datos:

```
bash $S/verificar.sh cms-webhook-firma-inequivoca 2 --rojo '~/bin/carga-segura cwfi-rojo-feature -- tools/dev/test-aislado.sh cwfi tests/Feature/HeadlessRebuildWebhookTest.php'
```

Salida esperada: la firma enviada empieza con `sha256=` y la v1 con ventana cerrada da 202. Si `test-aislado.sh`
no encuentra el stack, el arquitecto registra el impedimento real con `verificar.sh`; un rojo por entorno no vale.

### 2.2 Código (contratos exactos)

`CmsWebhookSignature`:

Agregar `use Illuminate\Support\Facades\Log;` a los imports de `CmsWebhookSignature.php` (lo usan el aviso y la
advertencia de abajo).

```php
public const string V2_CONTEXT = 'hefesto-cms/v2.';

public static function canonicalV2(string $payload, string $timestamp, string $eventId): string
{
    return self::V2_CONTEXT.strlen($eventId).':'.$eventId.'.'.$timestamp.'.'.$payload;
}

public function signV2(string $payload, string $timestamp, string $eventId, ?string $secret = null): string
{
    $key = $secret ?? $this->secret();

    return $key === null ? '' : 'v2='.hash_hmac('sha256', self::canonicalV2($payload, $timestamp, $eventId), $key);
}
```

- `sign()` no cambia (v1; docblock: «v1, ambigua si el event_id lleva punto; solo para la ventana de transición»).
- `verify()`: las comprobaciones hasta `expired_timestamp` no cambian. Después:
  `/^v2=([a-f0-9]{64})$/` → compara con `signV2(…, $secret)`; si no, `/^sha256=([a-f0-9]{64})$/` → se lee
  `$aceptaV1 = config('headless.rebuild.webhook_accept_v1', true)`: si no es `bool` (valor inválido en el entorno),
  primero compara la v1 con `sign()`: si NO coincide devuelve `invalid_signature` sin registrar nada (así un tercero
  sin el secreto no puede llenar el log); si coincide devuelve
  `['valid' => false, 'error' => 'webhook_not_configured', 'event_id' => $eventId]` y registra
  `Log::warning('cms_webhook_ventana_v1_mal_configurada')`; si es `false` devuelve
  `['valid' => false, 'error' => 'signature_version_rejected', 'event_id' => $eventId]`; si no compara con `sign()` y, cuando la v1 es válida, registra
  `Log::notice('cms_webhook_firma_v1_aceptada')` sin contexto (un hash sin clave de un event_id predecible se puede
  revertir probando candidatos; para medir el cierre basta contar el evento; sin firma, secreto, cuerpo ni event_id) para medir
  cuándo cerrar la ventana;
  si no, `invalid_signature_format`. Siempre `hash_equals`. La forma del arreglo de salida no cambia.
- `config/headless.php`: antes del arreglo, `$crudoV1 = $leerEntorno('HEFESTO_CMS_WEBHOOK_ACCEPT_V1', true);` y en `rebuild`:
  `'webhook_accept_v1' => $crudoV1 === '' ? null : filter_var($crudoV1, FILTER_VALIDATE_BOOLEAN, FILTER_NULL_ON_FAILURE),`
  (una variable vacía da `null`, falla cerrada y deja `cms_webhook_ventana_v1_mal_configurada`, igual que un valor inválido;
  `filter_var('')` daría `false` en silencio).
  (`(bool)` dejaría `off`/`no` como verdadero; un valor inválido queda en `null` y `verify` falla cerrado con aviso)
  con un comentario: ventana de transición; apagarla cuando todos los emisores firmen v2.
- `.env.example`, junto a `:168-169`: `# HEFESTO_CMS_WEBHOOK_ACCEPT_V1=true` con una línea que explique la ventana y los valores válidos (`true`/`false`).
- Emisión por fases: `config/headless.php`, en `rebuild`:
  `'webhook_sign_version' => $leerEntorno('HEFESTO_CMS_WEBHOOK_SIGN_VERSION', 'v2') === 'v1' ? 'v1' : 'v2',`
  (cualquier otro valor firma v2). `CloudflareGitRebuilder::signedHeaders` usa `signV2(...)` y, solo si
  `config('headless.rebuild.webhook_sign_version') === 'v1'`, `sign(...)`. `.env.example`:
  `# HEFESTO_CMS_WEBHOOK_SIGN_VERSION=v2` con una línea: «v1 solo mientras algún receptor no acepte v2».

Verificación (verde):

```
bash $S/verificar.sh cms-webhook-firma-inequivoca 2 '~/bin/carga-segura cwfi-pest-app -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Contrato/FirmaVectoresTest.php tests/Generador/CiDelNucleoTest.php'
bash $S/verificar.sh cms-webhook-firma-inequivoca 2 --rojo '~/bin/carga-segura cwfi-rojo-v2 -- bash .superpowers/minimax/cms-webhook-firma-inequivoca/mutar-vector.sh --veredicto --fn verify_v2 core-rs/vectores/v1/firma_cms_webhook.json -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Contrato/FirmaVectoresTest.php'
bash $S/verificar.sh cms-webhook-firma-inequivoca 2 '~/bin/carga-segura cwfi-pint -- ./vendor/bin/pint --test app/Services/HeadlessApi/CmsWebhookSignature.php app/Services/HeadlessApi/CloudflareGitRebuilder.php config/headless.php tests/Generador/Contrato/FirmaVectoresTest.php tests/Feature/HeadlessRebuildWebhookTest.php'
bash $S/verificar.sh cms-webhook-firma-inequivoca 2 '~/bin/carga-segura cwfi-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

Salida esperada: todo verde; los vectores `sign`/`verify` de la v1 siguen pasando sin cambios (ventana abierta por
omisión); PHPStan `[OK] No errors`; el rojo imprime `alterado firma_cms_webhook-verify_v2-0001 (veredicto)` y Pest falla en
«verify acepta v2…». `mutar-vector.sh` de este carril es una copia con `--fn` (la escribió el arquitecto; no se edita).

**[ARQUITECTO]** Al terminar el constructor la tarea, el arquitecto corre los tests con base de datos. Si fallan,
la tarea vuelve al constructor con el log de esa corrida; el constructor no toca los tests de Feature para
«arreglarlos» sin ese log:

```
bash $S/verificar.sh cms-webhook-firma-inequivoca 2 '~/bin/carga-segura cwfi-feature -- tools/dev/test-aislado.sh cwfi tests/Feature/HeadlessRebuildWebhookTest.php tests/Feature/HeadlessRebuildOutboxComandoTest.php tests/Feature/HeadlessRebuildOutboxRelevoTest.php tests/Feature/EnvExampleCompletoTest.php'
```

## Tarea 3: Go — el gateway deja pasar la v2 intacta

Archivo: `gateway-go/internal/server/server_test.go` (`TestServerConviveConLaFirmaDelWebhookDelCMS`).

- **Rojo primero:** agregar los dos subtests nuevos con la regex vieja; el primero debe fallar (el upstream
  simulado responde 401 `invalid_signature_format`):

```
bash $S/verificar.sh cms-webhook-firma-inequivoca 3 --rojo 'bash -c "cd gateway-go && go test -count=1 ./internal/server/ -run TestServerConviveConLaFirmaDelWebhookDelCMS"'
```

- Después, `formatoWebhook` (`:455`) pasa a `regexp.MustCompile(`^(sha256|v2)=[a-f0-9]{64}$`)` con el comentario «la misma
  comprobación de formato que CmsWebhookSignature::verify (v1 y v2)».
- Calcular `firmaWebhookV2`: `hmac.New(sha256.New, claveWebhook)` sobre
  `fmt.Sprintf("hefesto-cms/v2.%d:%s.%s.%s", len("evt-1"), "evt-1", ts, cuerpo)` (`fmt` ya está importado; no
  agregar `strconv`), con prefijo `"v2="`.
- Subtest nuevo «con la cabecera propia la firma v2 del webhook viaja intacta»: como el primero, pero con
  `req.Header.Set("X-Hefesto-Signature", firmaWebhookV2)`; espera 202, una llamada y `vista == firmaWebhookV2`.
- Subtest nuevo «con la cabecera heredada el gateway también rechaza la v2 del webhook»: como el tercero, con la
  firma v2; espera el mismo 401 `{"error":"unauthorized"}` y 0 llamadas.

Verificación:

```
bash $S/verificar.sh cms-webhook-firma-inequivoca 3 'bash -c "cd gateway-go && test -z \"\$(gofmt -l .)\" && go vet ./... && go test -count=1 -race ./..."'
bash $S/verificar.sh cms-webhook-firma-inequivoca 3 'bash -c "cd gateway-go && set -o pipefail && n=\$(go test -count=1 -v ./internal/server/ -run TestServerConviveConLaFirmaDelWebhookDelCMS | grep -c -- \"--- PASS\") && test \"\$n\" = 7"'
```

Salida esperada: `ok` en todos los paquetes; el conteo da `7` (6 subtests + el test padre).

## Tarea 4: documentación para los consumidores y contrato publicado

Archivos: `schemas/openapi/headless-v1.json`, `presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json`
(idéntico), `presets/astro-react/archivos/frontend-astro/src/lib/hefesto-api.generated.ts` (solo con el script), `docs/HEADLESS-API-OPENAPI.md`, `docs/superpowers/arquitectura/nucleo-v6.md` (filas `:465` y `:552`),
`CHANGELOG.md` (sección «Sin publicar»).

- OpenAPI: `WebhookSignature.schema.pattern` → `^(sha256|v2)=[a-f0-9]{64}$` y una `description` con el mensaje v2,
  la cabecera, la ventana y el código `signature_version_rejected`. Siempre se regenera el cliente Astro
  (`presets/astro-react/archivos/frontend-astro/src/lib/hefesto-api.generated.ts`) con su script, nunca a mano
  (`docs/HEADLESS-API-OPENAPI.md:48`). El generador no modela las cabeceras del webhook, así que el cliente no
  representa la firma: la regeneración solo garantiza que sigue alineado con el documento (lo que fija la firma es
  el patrón del OpenAPI y los tests). Comandos: `node scripts/generate-api-client.mjs` y luego `--check` en
  `presets/astro-react/archivos/frontend-astro` (solo módulos de Node, sin `npm install`).
- `HEADLESS-API-OPENAPI.md`: sección «Firma del webhook CMS» con el mensaje v1 y el v2, un ejemplo de cálculo
  (pseudocódigo), por qué cambia (colisión `("x","a.b")`/`("x.a","b")`), cómo migrar un emisor externo, la variable
  `HEFESTO_CMS_WEBHOOK_ACCEPT_V1` (valores `true`/`false`) y cuándo apagarla con un criterio
  verificable: **30 días seguidos sin el aviso `cms_webhook_firma_v1_aceptada` en el log de producción, y a más tardar
  90 días después de desplegar la v2**. Cómo comprobarlo: sobre la salida del contenedor o el agregador de logs, porque el
  canal por omisión es `stack` → `structured` → `php://stderr` (`config/logging.php:9,19,27`) y
  `docker-compose.endurecido.yml:118` fija `LOG_CHANNEL: stderr` (p. ej.
  `docker compose -f docker-compose.endurecido.yml logs --since 720h api | grep -c cms_webhook_firma_v1_aceptada`,
  porque `api` es el servicio que atiende `/api/v1/webhooks/cms`). Si la retención del log de la
  plataforma no cubre 30 días, el criterio de los 30 días no es demostrable y rige el tope de 90.
  `storage/logs` solo vale con `LOG_CHANNEL=stack` y `daily` en `LOG_STACK`. Cumplido el criterio, se fija
  `HEFESTO_CMS_WEBHOOK_ACCEPT_V1=false` (un valor inválido
  hace fallar cerrada la v1 y deja `cms_webhook_ventana_v1_mal_configurada`), el orden de despliegue en dos fases
  (1: desplegar con `HEFESTO_CMS_WEBHOOK_SIGN_VERSION=v1` donde algún receptor aún sea anterior; 2: cuando todos los
  receptores acepten v2, quitarla o fijar `v2`; un emisor v2 frente a un receptor anterior recibe 401
  `invalid_signature_format`), y que los vectores de referencia están en
  `core-rs/vectores/v1/firma_cms_webhook.json` (`sign_v2`, `verify_v2`).
- `CHANGELOG.md`: «Firma v2 del webhook CMS (inequívoca); el emisor firma v2; v1 aceptada mientras
  `HEFESTO_CMS_WEBHOOK_ACCEPT_V1=true`».

Verificación:

```
bash $S/verificar.sh cms-webhook-firma-inequivoca 4 'cmp schemas/openapi/headless-v1.json presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json'
bash $S/verificar.sh cms-webhook-firma-inequivoca 4 'bash -c "cd presets/astro-react/archivos/frontend-astro && node scripts/generate-api-client.mjs && node scripts/generate-api-client.mjs --check"'
bash $S/verificar.sh cms-webhook-firma-inequivoca 4 '~/bin/carga-segura cwfi-openapi -- php -d memory_limit=1G vendor/bin/pest tests/Generador/FrontendAstroReactTest.php'
bash $S/verificar.sh cms-webhook-firma-inequivoca 4 'python3 -c "import json,sys; p=json.load(open(\"schemas/openapi/headless-v1.json\"))[\"components\"][\"parameters\"][\"WebhookSignature\"]; sys.exit(0 if p[\"schema\"][\"pattern\"]==\"^(sha256|v2)=[a-f0-9]{64}\$\" and \"signature_version_rejected\" in p.get(\"description\",\"\") else 1)"'
bash $S/verificar.sh cms-webhook-firma-inequivoca 4 'grep -q HEFESTO_CMS_WEBHOOK_ACCEPT_V1 docs/HEADLESS-API-OPENAPI.md && grep -q "hefesto-cms/v2" docs/HEADLESS-API-OPENAPI.md'
```

Salida esperada: `cmp` sin salida (idénticos) y los tests verdes.

**[ARQUITECTO]**:

```
bash $S/verificar.sh cms-webhook-firma-inequivoca 4 '~/bin/carga-segura cwfi-openapi-app -- tools/dev/test-aislado.sh cwfi tests/Feature/HeadlessApiAutoEndpointsTest.php'
```

## Verificación final

```
bash $S/verificar.sh cms-webhook-firma-inequivoca final 'python3 -m unittest discover -s core-rs/vectores/v1 -p "test_*.py"'
bash $S/verificar.sh cms-webhook-firma-inequivoca final 'red-team-fuzzer .'
bash $S/verificar.sh cms-webhook-firma-inequivoca final 'universal-pattern-detector --with-semgrep .'
```

## Fuera de alcance

- Apagar la v1 (`HEFESTO_CMS_WEBHOOK_ACCEPT_V1=false` por omisión) o borrar `sign()`: es la salida de la ventana,
  con su propio cambio cuando todos los emisores firmen v2.
- Cambiar la firma del gateway (`X-Hefesto-Gateway-Signature`, `X-Hefesto-Upstream-*`) o su `checkV2`.
- Emisores externos fuera de este repo (un CMS de terceros): se les documenta el formato; no se tocan.
- Deduplicación por `event_id` sin comparar contenido (`firstOrCreate`): un `event_id` reutilizado con otro cuerpo se
  trata como duplicado. Es un riesgo aparte (va al informe como pendiente); este carril no cambia el outbox.
- Las respuestas declaradas del contrato OpenAPI que no cuadran con el controlador (`Unauthorized` con `message`, el
  403 de la política de red): preexistente, va al informe; aquí solo cambia
  `components.parameters.WebhookSignature.schema.pattern` y su `description`.
- La URL del deploy hook (`HEFESTO_CF_DEPLOY_HOOK_URL`) la fija solo el administrador por entorno; no la controla un
  usuario, así que no es SSRF desde la API. No se cambia aquí.
- Automatizar el cierre de la ventana o contar avisos en un panel: el criterio (30 días sin avisos, tope 90) queda
  documentado y se verifica en el log; el cambio de omisión a `false` es otro carril.
- Exportar o fijar `CARGA_MAX_*` o cualquier `CARGA_*` que afloje `carga-segura`: prohibido.

## Crítica antes de sellar

Crítica ronda 7 (Opus, solo lectura): confirma bien resueltas las 7 de la ronda 6 y sin objeciones nuevas de seguridad.
Dio CRITICA: OBJECIONES (5), incorporadas: (1) el rojo 1.1 contado sobre ocho tests nuevos; (2) el párrafo de la Tarea 4
partido en dos frases, con el servicio `api` de `docker-compose.endurecido.yml`; (3) el conteo de Go se verifica con
`pipefail` y `test "$n" = 7`; (4) prerrequisito de `composer install` (el worktree no tiene `vendor/`);
(5) `test_el_readme_documenta_la_firma_v2_del_cms`.

Crítica ronda 6 (dev-8c, 2-dic, tras el rebase): Copilot no disponible (`copilot-worker: gh copilot rc=1`), así que la
hizo Opus en solo lectura. Resultado: CRITICA: OBJECIONES (4 de fondo y 3 menores), todas incorporadas: (1) `CONTEOS_EXACTOS`
no existe → `test_cms_v2_conteos_exactos`; (2) `Http::fake` en los dos tests Feature que terminan en 202; (3) el criterio
para cerrar la ventana se mide sobre stderr/agregador (no hay `storage/logs` con `LOG_CHANNEL=stderr`); (4) verificación
del patrón OpenAPI y de la documentación; (5) una variable vacía da `null` (falla cerrada con aviso); (6) salida exacta del
rojo 1.1; (7) el test de funciones de `FirmaVectoresTest` queda rojo de la Tarea 1 a la 2.2, y es esperado.

Crítica de Copilot, ronda 5 (última, tope del coordinador): CRITICA: OBJECIONES (2), incorporadas y crítica
cerrada: el aviso de v1 aceptada ya no lleva hash del event_id (sin clave se revierte con candidatos); el test de la
configuración fija y restaura `putenv`, `$_ENV` y `$_SERVER`.

Crítica de Copilot, ronda 4: CRITICA: OBJECIONES (3). Dos de fondo, incorporadas: emisión por fases con
`HEFESTO_CMS_WEBHOOK_SIGN_VERSION` (v1 durante la fase 1, v2 por omisión) y su test; con la ventana mal configurada el
aviso solo sale tras un HMAC v1 válido (un tercero sin el secreto no inunda el log), con test de 5 peticiones sin
aviso. Una de forma: el cliente Astro no modela la firma; se aclara que regenerarlo solo mantiene la alineación.
Quinta y última ronda según el tope del coordinador.

Crítica de Copilot, ronda 3: CRITICA: OBJECIONES (4). Incorporadas: IDs fijos de los 14 primeros casos de
`verify_v2` con su salida por caso (`test_cms_verify_v2_escenarios_por_id`); `Log::spy()` exige el aviso de la
ventana mal configurada solo para la v1; cliente Astro generado en la lista de archivos y comandos desde su
directorio. Respondida sin cambio: `const string` tipado es válido, el proyecto exige `php: ^8.4`
(`composer.json:15`) y CI usa 8.5.

Crítica de Copilot, ronda 2: CRITICA: OBJECIONES (7). Incorporadas: `use Log` en el servicio; mínimo 95 y conteos
exactos de `canonical_v2`/`sign_v2`; firma v2 fijada de forma independiente con `openssl` (`v2=f7563a995f065ab7aa87c62c3ff33be69b7d295bbe0c32abd1a127aaae45f2ff`) en Python,
`generar.py` y PHP; payload con Unicode y barra en el test del emisor; criterio de cierre con consulta y retención de
logs explícitas; test del cuerpo escalar (422, sin encolar; pedido en la ronda 2 de `contrato-vectores-firma`).
Respondidas sin cambio (fuera de alcance, van al informe): deduplicación por `event_id` sin hash de contenido y las
respuestas del OpenAPI preexistentes; la URL del deploy hook la fija el administrador (no es SSRF desde la API).

Crítica de Copilot (2026-12-01, regla de zona sensible de César), ronda 1: CRITICA: OBJECIONES (5). Incorporadas:
test HTTP con firma v2 real (202 y outbox); la configuración se prueba cargando `config/headless.php` con `putenv`, y
un valor inválido queda en `null` y falla cerrado con aviso (`FILTER_NULL_ON_FAILURE`); regeneración y `--check`
obligatorios del cliente Astro; criterio de cierre de la ventana (30 días sin avisos, tope 90); el aviso registra un
hash corto del event_id, no el valor.

Zona sensible (firma/autenticación). Crítica de un Opus de solo lectura (2026-12-01): sin bloqueantes; 7 menores
incorporados (aviso de v1 aceptada, `filter_var`, orden de despliegue, rojo sobre `verify_v2` con `--fn`, rojo Go y
`fmt` en vez de `strconv`, vuelta al constructor si falla el verde del arquitecto, test de la ventana aislado de la
configuración). La crítica de agy (`GEMINI_ARQUITECTO_MODELOS=gemini-4-neon-high,gemini-4-carbon-high`) va al sellar.

Crítica ronda 8 (Opus, solo lectura): CRITICA: SIN_OBJECIONES (confirma las cinco correcciones de la ronda 7 contra el código).

Sellado (dev-8c, 2-dic): con `ARQ_CRITICA_PLAN=0` porque la crítica de zona sensible ya se cerró sin objeciones (cinco
rondas de Copilot y tres de Opus; Copilot no estaba disponible tras el rebase). La rama ya está rebasada sobre
`contrato-vectores-firma` construida (`a9798931`).

PLAN_LISTO
