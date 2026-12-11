# aislar-backoffice-de-api r2 (hefesto-cotizador): la api y el backoffice no comparten ninguna red, las nueve redes fijan su /28 bajo ISLA_REDES_PREFIJO y cada servicio HTTP confía solo en su red de entrada

Base: `origin/develop` CON la r3 fusionada. **Depende de: isla-ghcr-sin-runner-r3 fusionado; al empezar, HEAD debe
contenerlo** (guard en la Tarea 0). Worktree creado el 6-dic desde `a311244` (develop sin la r3); la Tarea 0 lo avanza
con `--ff-only`. Rama `bugfix/aislar-backoffice-de-api`, PR contra `develop` (ruleset 28886390: «CI listo» en verde y
rama al día con develop). Worktree `/home/cesar/ai-worktrees/hefesto-cotizador-aislar-backoffice`.
**Zona sensible: sí** (red de producción, proxies de confianza, frontera VPN del panel).

Por qué r2: alinear con el plan sellado del scaffold de dev-da
(`/home/cesar/ai-worktrees/hefesto-compose-redes/.superpowers/minimax/scaffold-compose-redes-aisladas/plan.md`, base
`8b0321ca`, Decisiones 1-4): `ISLA_REDES_PREFIJO` (por omisión `172.30.77`) y LAS NUEVE redes con la misma tabla;
`TRUSTED_PROXIES` por servicio (api `.16/28`, backoffice `.32/28`) y fuera del ancla común. Reemplaza la decisión de la
r1 de fijar solo cuatro redes en `.64`-`.112` (orden del coordinador dev-8e, 6-dic). La r1 queda en `plan-r1.md`.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todo desde la raíz del worktree.

## Datos de cliente: no

## Diagnóstico

- Lo deja la r3 (`/home/cesar/ai-worktrees/hefesto-cotizador-isla-ghcr/.superpowers/minimax/isla-ghcr-sin-runner-r3/plan.md`,
  Decisiones 1, 2 y 8, y «Fuera de alcance», «Aislar el backoffice de la api»): `api` en net-api-core, net-data-vault y
  net-observability; `backoffice` en net-private-admin (SIN `internal`, publica `${ISLA_BIND_IP}:${ISLA_PUERTO_ADMIN}`),
  net-data-vault y net-observability; `cloudflared` en net-public-edge y net-api-core; `x-laravel-entorno` con
  `TRUSTED_PROXIES: ${TRUSTED_PROXIES:?…}` (= `ISLA_SUBRED`) para todos. En `origin/develop` (`a311244`):
  `docker-compose.endurecido.yml:79` (TRUSTED_PROXIES en el ancla), `:197-200` (api), `:217-220` (backoffice),
  `:342-375` (redes, ninguna con subred fija). api y backoffice comparten **dos** redes: `net-data-vault` y
  `net-observability`.
- `app/Http/Middleware/EnsureVpnOrTunnelAccess.php:44-49` decide con `$request->ip()`: una api comprometida llega a
  `backoffice:8000` con `X-Forwarded-For` de la VPN y el backoffice la cree. Solo queda el 2FA.
- `net-observability` no tiene colector en este compose (Prometheus, Loki y Grafana se unirán después): hoy solo une api
  con backoffice. Pasa a `net-obs-api` y `net-obs-admin`, internas; el colector se une a las dos. Sin `enable_icc=false`.
- **Subredes** (igual que el scaffold, Diagnóstico 3 y Decisiones 2-3): el dockerd rootless de la isla reparte de
  `10.210.11.0/25` en `/28` (`infra-contabo/roles/islas/templates/daemon-isla.json.j2:5`): ocho redes como mucho, y este
  diseño usa nueve. Compose no puede derivar subredes de `ISLA_SUBRED`. Se fijan LAS NUEVE con
  `${ISLA_REDES_PREFIJO:-172.30.77}`, fuera del pool (cada isla tiene su dockerd: el mismo prefijo sirve en todas):
  `net-public-edge` `.0`, `net-api-core` `.16`, `net-private-admin` `.32`, `net-data-vault` `.48`, `net-data-admin`
  `.64`, `net-workers` `.80`, `net-obs-api` `.96`, `net-obs-admin` `.112`, `net-egress` `.128`. Solo `subnet` (sin
  `gateway` ni `ip_range`). La isla del cotizador no se desplegó aún: no hay redes viejas que recrear.
- **`TRUSTED_PROXIES` por servicio** (scaffold, Decisión 4): sale de `x-laravel-entorno`; `api` =
  `${ISLA_REDES_PREFIJO:-172.30.77}.16/28` (cloudflared le habla por `net-api-core`), `backoffice` = `….32/28`
  (`net-private-admin`, donde solo está él: el puerto publicado entra por su puerta de enlace). `worker` y `scheduler`
  no sirven HTTP y quedan sin lista (falla cerrado). El compose ya no lee `TRUSTED_PROXIES` del app.env de la isla;
  la plantilla de entorno y `config/proxies.php:36` no cambian (los usan los demás caminos).
  `ProxiesDeConfianza::comprobar()` (`app/Support/Seguridad/ProxiesDeConfianza.php:74-113`) acepta una `/28` en
  producción y no arranca con un prefijo mal escrito (falla cerrado).
- Tests que hoy (develop) tocan `TRUSTED_PROXIES` o redes y siguen verdes con el cambio: `ProxiesDeConfianzaTest`,
  `HigieneDeDespliegueTest:200`, `EnvExampleCompletoTest` (verificado en seco). Los de la r3 que fijan redes o
  `TRUSTED_PROXIES` en el ancla (su Tarea 1: «`HEFESTO_VPN_CIDRS` con `:?` y `TRUSTED_PROXIES` en
  `x-laravel-entorno`», redes por servicio) se ajustan en el paso 5.
- Prueba en seco r2 (6-dic, desechable `_prueba-cotizador-aislar-r2` desde `a311244`, con la r3 simulada:
  `net-private-admin` sin `internal`, sin `cloudflared-admin`, y la frase de riesgo de la r3 agregada al README partida
  en dos líneas): test nuevo solo, 8/8 rojos; con el script de la Tarea 1, 8/8 verdes (31 aserciones); `pint --test`:
  passed; README: la frase se reemplaza una vez y conserva «aislar el backoffice de la api»; `ProxiesDeConfianzaTest`,
  `HigieneDeDespliegueTest` y `EnvExampleCompletoTest` sin rojos. Los tests de la r3 no existen todavía: el paso 5 se
  verifica al construir.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**. Es configuración declarativa de redes de Compose y sus tests de contrato (como el scaffold).

## Tarea 0: preparación y guard de dependencia (sin commit)

- `/home/cesar/Dev/scripts/sesion estado .` y `git log --oneline -1`.
- `test -z "$(git status --short -- . ':!.superpowers')"`.
- `git fetch origin develop && git merge --ff-only origin/develop` (la rama no tiene commits propios).
- **Guard (la r3 está en HEAD)**; si algo falla, `bloqueo.md` «falta isla-ghcr-sin-runner-r3 en develop» y PARA:
  `test -f .github/workflows/imagen.yml && test ! -e .github/workflows/desplegar.yml && ! grep -q 'cloudflared-admin' docker-compose.endurecido.yml && grep -q 'ISLA_PUERTO_ADMIN' docker-compose.endurecido.yml && test -f docker/postgres-rol-app/10-rol-de-aplicacion.sh && grep -q 'aislar el backoffice de la api' README-despliegue.md`
- Anotar la base: `git rev-parse HEAD > .superpowers/minimax/aislar-backoffice-de-api/base.txt`.
- vendor sin instalar paquetes, de un worktree con el mismo `composer.lock`:
  `for d in /home/cesar/ai-worktrees/hefesto-cotizador*/ /home/cesar/ai-worktrees/cotizador*/; do if cmp -s composer.lock "$d/composer.lock" && test -d "$d/vendor"; then cp -a --reflink=auto "$d/vendor" vendor; break; fi; done; test -d vendor`
  (si ninguno coincide, `bloqueo.md` y PARA). NUNCA `ln -s`. Sin archivo de entorno local (como la r3 y el scaffold):
  los avisos de `file_get_contents` sobre él son esperados y no se silencian.

Suite focal (los seis archivos de la r3, el nuevo, `ProxiesDeConfianzaTest` y `EnvExampleCompletoTest`), literal:
`env APP_ENV=testing APP_KEY="base64:$(openssl rand -base64 32)" ~/bin/carga-segura aislar-backoffice-de-api-t1 -- ./vendor/bin/pest --colors=never tests/Feature/BackofficeAisladoDeLaApiTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/RolDeAplicacionPostgresTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Feature/CiSinXeonTest.php tests/Feature/ProxiesDeConfianzaTest.php tests/Feature/EnvExampleCompletoTest.php`

Ninguno necesita Docker; solo el caso (b) de `RolDeAplicacionPostgresTest` puede saltarse sin base (como en la r3).
Si `EnvExampleCompletoTest` ya falla en la base (la r3 lo anota en su Paso 0), se compara contra esa línea base: ningún
caso que pasaba puede fallar.

## Tarea 1: redes aisladas, subredes fijas y TRUSTED_PROXIES por servicio

1. `tests/Feature/BackofficeAisladoDeLaApiTest.php` (nuevo), literal. Cubre (a) ninguna red compartida, (b) fuera de
   net-data-vault, (c) TRUSTED_PROXIES del backoffice = la /28 de net-private-admin (y la api = la de net-api-core),
   nunca `ISLA_SUBRED` ni el global, (d) net-data-admin interna, (e) db y redis en net-data-admin, (f) una red de
   observabilidad por servicio; más la tabla de las nueve subredes y el arranque de producción con el prefijo por omisión.

```php
<?php

declare(strict_types=1);

use App\Support\Seguridad\ProxiesDeConfianza;
use Symfony\Component\Yaml\Yaml;

/**
 * El backoffice no comparte NINGUNA red con la api (plan aislar-backoffice-de-api r2, 2026-12-06, alineado con
 * hefesto-scaffold «scaffold-compose-redes-aisladas»). Antes los dos estaban en net-data-vault y net-observability
 * y todos confiaban en TRUSTED_PROXIES=ISLA_SUBRED (la /24 de la isla, que incluye a la api): una api comprometida
 * llegaba a backoffice:8000 con un X-Forwarded-For de la VPN y EnsureVpnOrTunnelAccess, que decide con
 * $request->ip(), la dejaba pasar. Ahora las nueve redes fijan su /28 bajo ISLA_REDES_PREFIJO (fuera del pool del
 * dockerd de la isla) y cada servicio HTTP confía solo en la subred de su red de entrada.
 */
const AISLADO_PREFIJO = '${ISLA_REDES_PREFIJO:-172.30.77}';

/** @return array<string, mixed> */
function aisladoCompose(): array
{
    return Yaml::parseFile(base_path('docker-compose.endurecido.yml'));
}

/** @return list<string> */
function aisladoRedesDe(string $servicio): array
{
    $redes = aisladoCompose()['services'][$servicio]['networks'] ?? [];
    $nombres = array_map('strval', array_is_list($redes) ? $redes : array_keys($redes));
    sort($nombres);

    return $nombres;
}

/** @return list<string> */
function aisladoMiembrosDe(string $red): array
{
    $miembros = [];
    foreach (array_keys(aisladoCompose()['services']) as $servicio) {
        if (in_array($red, aisladoRedesDe((string) $servicio), true)) {
            $miembros[] = (string) $servicio;
        }
    }
    sort($miembros);

    return $miembros;
}

function aisladoSubredDe(string $red): ?string
{
    $config = aisladoCompose()['networks'][$red]['ipam']['config'] ?? [];

    return is_array($config) && count($config) === 1 && is_string($config[0]['subnet'] ?? null) ? $config[0]['subnet'] : null;
}

/** @return array<string, string> */
function aisladoEntornoDe(string $servicio): array
{
    $entorno = [];
    foreach (aisladoCompose()['services'][$servicio]['environment'] ?? [] as $clave => $valor) {
        $entorno[(string) $clave] = (string) $valor;
    }

    return $entorno;
}

it('la api y el backoffice no comparten ninguna red', function (): void {
    expect(array_values(array_intersect(aisladoRedesDe('api'), aisladoRedesDe('backoffice'))))->toBe([])
        ->and(aisladoRedesDe('backoffice'))->toBe(['net-data-admin', 'net-obs-admin', 'net-private-admin']);
});

it('el backoffice no está en net-data-vault', function (): void {
    expect(aisladoRedesDe('backoffice'))->not->toContain('net-data-vault');
});

it('las nueve redes fijan su /28 bajo ISLA_REDES_PREFIJO, con la tabla del scaffold', function (): void {
    $subredes = [];
    foreach (array_keys(aisladoCompose()['networks']) as $red) {
        $subredes[(string) $red] = aisladoSubredDe((string) $red);
    }
    ksort($subredes);

    expect($subredes)->toBe([
        'net-api-core' => AISLADO_PREFIJO.'.16/28',
        'net-data-admin' => AISLADO_PREFIJO.'.64/28',
        'net-data-vault' => AISLADO_PREFIJO.'.48/28',
        'net-egress' => AISLADO_PREFIJO.'.128/28',
        'net-obs-admin' => AISLADO_PREFIJO.'.112/28',
        'net-obs-api' => AISLADO_PREFIJO.'.96/28',
        'net-private-admin' => AISLADO_PREFIJO.'.32/28',
        'net-public-edge' => AISLADO_PREFIJO.'.0/28',
        'net-workers' => AISLADO_PREFIJO.'.80/28',
    ]);

    $texto = (string) file_get_contents(base_path('docker-compose.endurecido.yml'));
    expect(substr_count($texto, '${ISLA_REDES_PREFIJO'))->toBe(substr_count($texto, AISLADO_PREFIJO));
});

it('el backoffice confía solo en net-private-admin y la api solo en net-api-core', function (): void {
    $backoffice = aisladoEntornoDe('backoffice')['TRUSTED_PROXIES'] ?? '';
    $api = aisladoEntornoDe('api')['TRUSTED_PROXIES'] ?? '';

    expect($backoffice)->toBe(aisladoSubredDe('net-private-admin'))
        ->and($api)->toBe(aisladoSubredDe('net-api-core'))
        ->and(aisladoMiembrosDe('net-private-admin'))->toBe(['backoffice']);

    foreach (['api' => $api, 'backoffice' => $backoffice] as $nombre => $valor) {
        expect(str_contains($valor, 'TRUSTED_PROXIES'))->toBeFalse("{$nombre} sigue leyendo el TRUSTED_PROXIES global")
            ->and(str_contains($valor, 'ISLA_SUBRED'))->toBeFalse("{$nombre} confía en toda la isla")
            ->and(str_contains($valor, ','))->toBeFalse("{$nombre} confía en más de una subred");
    }
});

it('TRUSTED_PROXIES no es global: el ancla común no lo trae y worker y scheduler no confían en nadie', function (): void {
    expect(array_key_exists('TRUSTED_PROXIES', aisladoCompose()['x-laravel-entorno']))->toBeFalse()
        ->and(str_contains((string) file_get_contents(base_path('docker-compose.endurecido.yml')), '${TRUSTED_PROXIES'))->toBeFalse()
        ->and(array_key_exists('TRUSTED_PROXIES', aisladoEntornoDe('worker')))->toBeFalse()
        ->and(array_key_exists('TRUSTED_PROXIES', aisladoEntornoDe('scheduler')))->toBeFalse();
});

it('net-data-admin es interna y solo une al backoffice con db y redis', function (): void {
    expect(aisladoCompose()['networks']['net-data-admin']['internal'] ?? false)->toBeTrue()
        ->and(aisladoRedesDe('db'))->toContain('net-data-admin')
        ->and(aisladoRedesDe('redis'))->toContain('net-data-admin')
        ->and(aisladoMiembrosDe('net-data-admin'))->toBe(['backoffice', 'db', 'redis']);
});

it('la observabilidad va por una red interna por servicio y ninguna se comparte entre api y backoffice', function (): void {
    $redes = aisladoCompose()['networks'];

    expect($redes)->not->toHaveKey('net-observability')
        ->and($redes['net-obs-api']['internal'] ?? false)->toBeTrue()
        ->and($redes['net-obs-admin']['internal'] ?? false)->toBeTrue()
        ->and(aisladoMiembrosDe('net-obs-api'))->toBe(['api'])
        ->and(aisladoMiembrosDe('net-obs-admin'))->toBe(['backoffice']);
});

it('con el prefijo por omisión, el arranque de producción acepta el TRUSTED_PROXIES de api y backoffice', function (): void {
    $this->app->detectEnvironment(fn (): string => 'production');

    foreach (['api', 'backoffice'] as $nombre) {
        $valor = str_replace(AISLADO_PREFIJO, '172.30.77', aisladoEntornoDe($nombre)['TRUSTED_PROXIES'] ?? '');
        config(['proxies.confiables' => ProxiesDeConfianza::desde($valor)]);

        expect(config('proxies.confiables'))->toHaveCount(1)
            ->and(fn () => ProxiesDeConfianza::comprobar())->not->toThrow(RuntimeException::class);
    }
});
```

2. `git add -- tests/Feature/BackofficeAisladoDeLaApiTest.php`.

3. Rojo: `bash $S/verificar.sh aislar-backoffice-de-api 1 --rojo 'env APP_ENV=testing APP_KEY="base64:$(openssl rand -base64 32)" ~/bin/carga-segura aislar-backoffice-de-api-t1 -- ./vendor/bin/pest --colors=never tests/Feature/BackofficeAisladoDeLaApiTest.php'`
   → `rojo=1 exit=1` (8 rojos). Si alguno pasa, `bloqueo.md` y PARA.

4. Cambio del compose y del README: este script, corrido como `python3 - . <<'PY' … PY` desde la raíz. Edita por
   estructura (sangría), no por texto exacto, porque los comentarios los dejó la r3; cada búsqueda exige UNA
   coincidencia (`assert`). Si un `assert` falla, `bloqueo.md` con la salida y PARA (no improvisar otro anclaje).

```python
# Cambios por estructura (sangría), no por texto exacto: el compose lo deja la r3 y sus comentarios pueden variar.
import re
import sys

p = f"{sys.argv[1]}/docker-compose.endurecido.yml"
L = open(p, encoding="utf-8").read().split("\n")
PREFIJO = "${ISLA_REDES_PREFIJO:-172.30.77}"
TABLA = {"net-public-edge": 0, "net-api-core": 16, "net-private-admin": 32, "net-data-vault": 48,
         "net-data-admin": 64, "net-workers": 80, "net-obs-api": 96, "net-obs-admin": 112, "net-egress": 128}


def ind(linea):
    return len(linea) - len(linea.lstrip(" "))


def fin_de_bloque(i, sangria):
    j = i + 1
    while j < len(L):
        linea = L[j]
        if linea.strip() and not linea.lstrip().startswith("#") and ind(linea) <= sangria:
            break
        j += 1
    while j - 1 > i and (not L[j - 1].strip() or L[j - 1].lstrip().startswith("#")):
        j -= 1
    return j


def unica(linea, desde=0, hasta=None):
    hasta = len(L) if hasta is None else hasta
    idx = [k for k in range(desde, hasta) if L[k] == linea]
    assert len(idx) == 1, (linea, idx)
    return idx[0]


def servicio(nombre):
    i = unica(f"  {nombre}:", unica("services:"))
    return i, fin_de_bloque(i, 2)


def lista_de_redes(nombre):
    i, f = servicio(nombre)
    n = unica("    networks:", i, f)
    return n, fin_de_bloque(n, 4)


# 1. TRUSTED_PROXIES sale del ancla común (worker y scheduler no sirven HTTP: sin lista, falla cerrado).
a = unica("x-laravel-entorno: &laravel-entorno")
f = fin_de_bloque(a, 0)
k = [j for j in range(a, f) if L[j].startswith("  TRUSTED_PROXIES:")]
assert len(k) == 1, k
del L[k[0]]
# 2. backoffice: redes nuevas y su TRUSTED_PROXIES.
n, f = lista_de_redes("backoffice")
L[n:f] = ["    # Ninguna red en común con la api (tests/Feature/BackofficeAisladoDeLaApiTest.php).",
          "    networks:",
          "      - net-private-admin",
          "      - net-data-admin",
          "      - net-obs-admin"]
i, f = servicio("backoffice")
r = unica("      HEFESTO_ROL: backoffice", i, f)
L[r + 1:r + 1] = [
    "      # SOLO net-private-admin, donde no hay otro contenedor: el par que ve el",
    "      # backoffice es la puerta de enlace de esa red (por ahí entra el puerto",
    "      # publicado) y el cliente real llega en X-Forwarded-For (vps-ingress).",
    "      # Nunca ISLA_SUBRED: incluye las redes de la api.",
    f"      TRUSTED_PROXIES: {PREFIJO}.32/28"]
# 3. api: su red de observabilidad y su TRUSTED_PROXIES (cloudflared le habla por net-api-core).
n, f = lista_de_redes("api")
L[unica("      - net-observability", n, f)] = "      - net-obs-api"
i, f = servicio("api")
r = unica("      HEFESTO_ROL: api", i, f)
L[r + 1:r + 1] = [
    "      # SOLO net-api-core: el túnel (cloudflared) le habla por ahí.",
    f"      TRUSTED_PROXIES: {PREFIJO}.16/28"]
# 4. db y redis: también en net-data-admin.
for nombre in ("db", "redis"):
    n, f = lista_de_redes(nombre)
    k = unica("      - net-data-vault", n, f)
    L[k:k] = ["      - net-data-admin"]
# 5. Redes de nivel superior: net-observability → net-obs-api y net-obs-admin; net-data-admin nueva.
t = unica("networks:")


def red(nombre):
    i = unica(f"  {nombre}:", t)
    a = i
    while L[a - 1].lstrip().startswith("#") and ind(L[a - 1]) == 2:
        a -= 1
    return a, i, fin_de_bloque(i, 2)


a, i, f = red("net-observability")
L[a:f] = [
    "  # Observabilidad: una red interna POR servicio, para que api y backoffice no",
    "  # compartan ninguna. Prometheus, Loki y Grafana NO se despliegan desde este",
    "  # archivo: el colector se unirá a las dos. No usar enable_icc=false: cortaría",
    "  # también backoffice → colector dentro de la misma red.",
    "  net-obs-api:",
    "    driver: bridge",
    "    internal: true",
    "  net-obs-admin:",
    "    driver: bridge",
    "    internal: true"]
a, i, f = red("net-data-vault")
L[f:f] = [
    "  # Base y Redis ↔ backoffice: sus datos sin compartir red con la api.",
    "  net-data-admin:",
    "    driver: bridge",
    "    internal: true"]
# 6. Las nueve redes fijan su /28 (tabla del scaffold). Fuera del pool del dockerd de la isla
#    (10.210.N.0/25 en /28: ocho redes como mucho); un prefijo por isla no hace falta (dockerd propio).
a, i, f = red("net-public-edge")
L[a:a] = [
    "  # Subredes fijas, todas bajo ISLA_REDES_PREFIJO (por omisión 172.30.77, fuera",
    "  # de ISLA_SUBRED y del pool del dockerd de la isla, que da ocho /28 como mucho):",
    "  # edge .0, api-core .16, private-admin .32, data-vault .48, data-admin .64,",
    "  # workers .80, obs-api .96, obs-admin .112, egress .128. api y backoffice",
    "  # confían SOLO en la /28 de su red de entrada (TRUSTED_PROXIES)."]
for nombre, octeto in TABLA.items():
    a, i, f = red(nombre)
    assert not any(x.strip() == "ipam:" for x in L[i:f]), (nombre, L[i:f])
    L[f:f] = ["    ipam:", "      config:", f"        - subnet: {PREFIJO}.{octeto}/28"]
s = "\n".join(L)
seccion = s.split("\nnetworks:\n")[1].split("\nsecrets:\n")[0]
assert "net-observability" not in seccion
assert sorted(re.findall(r"^  (net-[a-z-]+):$", seccion, re.M)) == sorted(TABLA), re.findall(r"^  (net-[a-z-]+):$", seccion, re.M)
assert "${TRUSTED_PROXIES" not in s
open(p, "w", encoding="utf-8").write(s)

# 7. README-despliegue.md: la frase de riesgo que dejó la r3 (plan isla-ghcr-sin-runner-r3, «Contrato consolidado»,
#    `### Tensiones`) pasa a decir que está cerrado. Conserva «aislar el backoffice de la api» (caso R5 de la r3).
r = f"{sys.argv[1]}/README-despliegue.md"
t = open(r, encoding="utf-8").read()
vieja = ("Una API comprometida llega a `backoffice:8000` por `net-data-vault`, y como `TRUSTED_PROXIES` confía en "
         "`ISLA_SUBRED`, puede falsear `X-Forwarded-For`: frente a ella solo queda la sesión con segundo factor "
         "(riesgo residual; lo cierra el carril «aislar el backoffice de la api»).")
patron = re.compile(r"\s+".join(re.escape(w) for w in vieja.split(" ")))
assert len(patron.findall(t)) == 1, len(patron.findall(t))
nueva = ("La api y el backoffice no comparten ninguna red (carril «aislar el backoffice de la api»): una API "
         "comprometida no alcanza `backoffice:8000`, y el backoffice solo confía en `net-private-admin` "
         "(`${ISLA_REDES_PREFIJO:-172.30.77}.32/28`), nunca en `ISLA_SUBRED`.")
t = patron.sub(lambda m: nueva, t)
open(r, "w", encoding="utf-8").write(t)
```

5. Tests y README de la r3 que fijan la topología o el `TRUSTED_PROXIES` viejos (`tests/Feature/DespliegueEndurecidoTest.php`,
   `tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php`, `tests/Feature/HigieneDeDespliegueTest.php` si los
   nombra): sus valores esperados pasan a ser EXACTAMENTE estos, sin aflojar ninguna otra aserción ni borrar casos:
   - redes de nivel superior (ordenadas): `net-api-core`, `net-data-admin`, `net-data-vault`, `net-egress`,
     `net-obs-admin`, `net-obs-api`, `net-private-admin`, `net-public-edge`, `net-workers`;
   - internas: `net-api-core`, `net-data-admin`, `net-data-vault`, `net-workers`, `net-obs-api`, `net-obs-admin`; sin
     `internal`: `net-public-edge`, `net-private-admin`, `net-egress` (como dejó la r3 las que ya existían);
   - por servicio (ordenadas): `api` → `net-api-core`, `net-data-vault`, `net-obs-api`; `backoffice` → `net-data-admin`,
     `net-obs-admin`, `net-private-admin`; `db` y `redis` → `net-data-admin`, `net-data-vault`; `cloudflared`, `worker`
     y `scheduler` sin cambios respecto de la r3;
   - lo que afirmaba `net-observability` pasa a `net-obs-api` (api) y `net-obs-admin` (backoffice);
   - la aserción «`TRUSTED_PROXIES` en `x-laravel-entorno`» pasa a: NO está en el ancla, `api` =
     `${ISLA_REDES_PREFIJO:-172.30.77}.16/28` y `backoffice` = `${ISLA_REDES_PREFIJO:-172.30.77}.32/28`;
   - README (frases (c).7 y (c).10 de la r3 y «Variables nuevas del app.env»): donde diga que el compose usa
     `TRUSTED_PROXIES` del app.env (= `ISLA_SUBRED`), pasa a decir que el compose fija `TRUSTED_PROXIES` por servicio
     con `ISLA_REDES_PREFIJO` (opcional, por omisión `172.30.77`) y ya no lee el del app.env; donde diga que la app
     «confía en `ISLA_SUBRED`», pasa a «confía en la puerta de enlace de `net-private-admin`». Se conservan las
     subcadenas que afirma la r3 (`segunda capa salvo origen local`, `remote_ip`, `net-private-admin`, `internal`,
     `aislar el backoffice de la api`). La tabla «Qué corre y en qué red» se actualiza al mapa de arriba.

6. Verde:
   - `bash $S/verificar.sh aislar-backoffice-de-api 1 'env APP_ENV=testing APP_KEY="base64:$(openssl rand -base64 32)" ~/bin/carga-segura aislar-backoffice-de-api-t1 -- ./vendor/bin/pest --colors=never tests/Feature/BackofficeAisladoDeLaApiTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/RolDeAplicacionPostgresTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Feature/CiSinXeonTest.php tests/Feature/ProxiesDeConfianzaTest.php tests/Feature/EnvExampleCompletoTest.php'` → exit 0.
   - `bash $S/verificar.sh aislar-backoffice-de-api 1 'vendor/bin/pint --test tests/Feature/BackofficeAisladoDeLaApiTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Feature/HigieneDeDespliegueTest.php'` → 0.
   - `bash $S/verificar.sh aislar-backoffice-de-api 1 'B=$(cat .superpowers/minimax/aislar-backoffice-de-api/base.txt) && test -z "$(git diff --name-only "$B" | grep -vxE "docker-compose\.endurecido\.yml|README-despliegue\.md|tests/Feature/(BackofficeAisladoDeLaApi|DespliegueEndurecido|DocumentacionDelDespliegueEndurecido|HigieneDeDespliegue)Test\.php")" && git diff --name-only "$B" | grep -qx docker-compose.endurecido.yml && git diff --name-only "$B" | grep -qx tests/Feature/BackofficeAisladoDeLaApiTest.php'` → 0.
   - `bash $S/verificar.sh aislar-backoffice-de-api 1 '! grep -n "\${TRUSTED_PROXIES" docker-compose.endurecido.yml'` → 0.

Commit: `git -c core.fsmonitor=false commit --only -m "compose: el backoffice deja de compartir redes con la api, las nueve redes fijan su /28 bajo ISLA_REDES_PREFIJO y api y backoffice confían solo en su red de entrada, porque una api comprometida podía llegar a backoffice:8000 y falsear X-Forwarded-For con una IP de la VPN (alineado con el scaffold)" -- docker-compose.endurecido.yml README-despliegue.md tests/Feature/BackofficeAisladoDeLaApiTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Feature/HigieneDeDespliegueTest.php`
(quitar de la lista los archivos que no cambiaron; `git commit --only` rechaza rutas sin cambios).

## Verificación final (local)

- `bash $S/verificar.sh aislar-backoffice-de-api final 'B=$(cat .superpowers/minimax/aislar-backoffice-de-api/base.txt) && test -z "$(git status --short -- . ":!.superpowers" ":!vendor")" && test "$(git rev-list --count "$B"..HEAD)" = 1 && test "$(git rev-list --count --merges "$B"..HEAD)" = 0'`
- `bash $S/verificar.sh aislar-backoffice-de-api final 'red-team-fuzzer .'`
- `bash $S/verificar.sh aislar-backoffice-de-api final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh aislar-backoffice-de-api final 'env APP_ENV=testing APP_KEY="base64:$(openssl rand -base64 32)" ~/bin/carga-segura aislar-backoffice-de-api-final -- ./vendor/bin/pest --colors=never tests/Feature/BackofficeAisladoDeLaApiTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/RolDeAplicacionPostgresTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Feature/CiSinXeonTest.php tests/Feature/ProxiesDeConfianzaTest.php tests/Feature/EnvExampleCompletoTest.php'` → 0.

PHPStan nivel 8 y la suite completa van en la CI del PR.

## Final remoto (solo el arquitecto)

Tras empujar `bugfix/aislar-backoffice-de-api` y abrir el PR contra `develop` en `Hefesto-spa/hefesto-cotizador`:
`bash $S/ci-github.sh …` sobre el commit publicado (skill, «Suites en GitHub»): `gh pr checks <PR> -R Hefesto-spa/hefesto-cotizador --watch`,
`headRefOid` = `git rev-parse HEAD`, buckets `pass|skipping`, «CI listo» en verde, rama al día con develop, y en el log
de Pest los 8 casos de `BackofficeAisladoDeLaApiTest` como `✓` (sin skip). El arquitecto corre además
`docker compose -f docker-compose.endurecido.yml config` (con un env de prueba) y comprueba `subnet: 172.30.77.N/28` en
las nueve redes y `TRUSTED_PROXIES` solo en api (`.16/28`) y backoffice (`.32/28`), como hizo dev-da en el scaffold.

### Criterio de aceptación post-despliegue (arquitecto, no el constructor)

En la isla hefestocotizador, como `isla-hefestocotizador`, desde `~/repo`:
1. `docker network inspect hefestocotizador_net-private-admin --format '{{(index .IPAM.Config 0).Subnet}}'` → `172.30.77.32/28`.
2. `APP_REVISION=<sha> docker compose --env-file ~/config/app.env -f docker-compose.endurecido.yml exec api curl -s -o /dev/null -w '%{http_code}' -m 5 -H 'X-Forwarded-For: 10.77.0.14' http://backoffice:8000/admin` → `000`.
3. Desde la VPN: `curl -s -o /dev/null -w '%{http_code}' https://admin-cotizador.hefesto-studio.cl/admin` → `200` o `302`
   (un 403 es la frontera fallando cerrado: revisar que el par del backoffice sea `.33`, puerta de net-private-admin).

## Fuera de alcance

- Despliegue en Contabo e infra-contabo (`ISLA_REDES_PREFIJO` es opcional: el app.env no necesita cambio; su
  `TRUSTED_PROXIES` deja de usarse en este compose). El scaffold (carril de dev-da, ya sellado), calify (plan propio,
  sin cambios) y el colector de observabilidad. `HEFESTO_GW_TRUSTED_PROXIES`: no hay gateway tras la r3.
- Riesgo residual que NO se cierra (avisar a César): api y backoffice comparten credenciales de base y Redis y `APP_KEY`;
  una api comprometida aún toca datos y sesiones. Se cierra el camino HTTP a `backoffice:8000` con XFF falso. Otros
  procesos del host que abran el puerto publicado siguen entrando por la puerta de enlace de net-private-admin (lo acota
  el cortafuegos del host).
- Docker no (lo usa solo el arquitecto en el final remoto). Push, PR y final remoto: los hace el arquitecto.
  `CARGA_MAX` no se toca.

## Sellado
Sellado con crítica externa: /home/cesar/ai-worktrees/hefesto-cotizador-aislar-backoffice/.superpowers/minimax/aislar-backoffice-de-api/critica-otra-casa.md
(agy cuenta 1 directo, 2026-12-06, sobre esta versión del plan: SIN OBJECIONES DE FONDO; las de forma no son
bloqueantes y el constructor NO las aplica por su cuenta). Regla temporal de César vía dev-8e (6-dic).

PLAN_LISTO
