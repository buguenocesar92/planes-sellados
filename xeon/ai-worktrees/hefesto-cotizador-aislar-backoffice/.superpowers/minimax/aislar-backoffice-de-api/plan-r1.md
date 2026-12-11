# aislar-backoffice-de-api (hefesto-cotizador): la api y el backoffice no comparten ninguna red y el backoffice solo confía en net-private-admin

Base: `origin/develop` CON la r3 fusionada. **Depende de: isla-ghcr-sin-runner-r3 fusionado; al empezar, HEAD debe
contenerlo** (guard en la Tarea 0). Worktree creado el 6-dic desde `a311244` (develop sin la r3); la Tarea 0 lo avanza
con `--ff-only`. Rama `bugfix/aislar-backoffice-de-api`, PR contra `develop` (ruleset 28886390: «CI listo» en verde y
rama al día con develop). Worktree `/home/cesar/ai-worktrees/hefesto-cotizador-aislar-backoffice`.
**Zona sensible: sí** (red de producción, proxies de confianza, frontera VPN del panel).

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todo desde la raíz del worktree.

## Datos de cliente: no

## Diagnóstico

- Lo deja la r3 (`/home/cesar/ai-worktrees/hefesto-cotizador-isla-ghcr/.superpowers/minimax/isla-ghcr-sin-runner-r3/plan.md`,
  Decisiones 1, 2 y 8, y «Fuera de alcance», «Aislar el backoffice de la api»): `api` en net-api-core, net-data-vault y
  net-observability; `backoffice` en net-private-admin (SIN `internal`, publica `${ISLA_BIND_IP}:${ISLA_PUERTO_ADMIN}`),
  net-data-vault y net-observability; `x-laravel-entorno` con `TRUSTED_PROXIES: ${TRUSTED_PROXIES:?…}` (= `ISLA_SUBRED`)
  para todos. En `origin/develop` (`a311244`) son `docker-compose.endurecido.yml:79` (TRUSTED_PROXIES), `:197-200`
  (api) y `:217-220` (backoffice): comparten **dos** redes, `net-data-vault` y `net-observability`.
- `app/Http/Middleware/EnsureVpnOrTunnelAccess.php:44-49` decide con `$request->ip()`: una api comprometida llega a
  `backoffice:8000` con `X-Forwarded-For` de la VPN y el backoffice la cree. Solo queda el 2FA.
- `net-observability` (`:362-368` en develop) no tiene colector en este compose: «Prometheus, Loki y Grafana NO se
  despliegan desde este archivo: se unirán a esta red». Hoy solo une api con backoffice. Pasa a una red interna por
  servicio (`net-obs-api`, `net-obs-admin`); el colector futuro se une a las dos. Sin `enable_icc=false` (cortaría
  también backoffice → colector en la misma red).
- **Decisión de subredes (con evidencia).** El compose del cotizador NO fija ninguna subred. El dockerd rootless de la
  isla reparte de `default-address-pools: [{base: 10.210.11.0/25, size: 28}]`
  (`infra-contabo/roles/islas/templates/daemon-isla.json.j2:5`, isla `subred: 10.210.11.0/24`): **ocho /28 como mucho**.
  Tras la r3 hay siete redes automáticas (public-edge, api-core, private-admin, data-vault, workers, observability,
  egress); este cambio suma tres y quita una: nueve, y el grupo se agota (`could not find an available, non-overlapping
  IPv4 address pool`). Fijar solo `net-private-admin` DENTRO del grupo (p. ej. 10.210.11.48/28) no sirve: Compose no
  puede derivarla de `ISLA_SUBRED` (la interpolación no corta cadenas; una variable nueva es trabajo de infra-contabo,
  fuera de alcance) y, si una red automática ya ocupa ese /28 cuando se crea, `up` falla. Por eso se fijan las cuatro
  redes que este carril crea o cambia con literales FUERA del grupo, como hace calify con 172.30.77.0/28 y .16/28 en
  producción: `net-private-admin` 172.30.77.64/28, `net-data-admin` .80/28, `net-obs-api` .96/28, `net-obs-admin`
  .112/28. No chocan con ninguna automática (Docker solo asigna del grupo) ni con otras islas (cada una tiene su dockerd).
  Quedan cinco automáticas de ocho. La isla del cotizador aún no se desplegó: no hay redes viejas que recrear.
- En rootless, el puerto publicado entra al backoffice desde la puerta de enlace de su red con salida
  (`net-private-admin`, la única no interna del backoffice): confiar en 172.30.77.64/28 basta. Si no, el panel da 403
  (falla cerrado), y lo detecta el criterio post-despliegue.
- `x-laravel-entorno` conserva `TRUSTED_PROXIES: ${TRUSTED_PROXIES:?…}` para api, worker y scheduler (lo fijan tests de
  la r3 y `HigieneDeDespliegueTest`); el backoffice lo sobreescribe en su `environment` (Compose y el parser Symfony
  dan precedencia a la clave explícita sobre `<<`; verificado en seco).
- Prueba en seco (6-dic, worktree desechable `_prueba-cotizador-aislar` desde `a311244`, con la topología de la r3
  simulada: `net-private-admin` sin `internal` y sin el servicio `cloudflared-admin`): con solo el test nuevo, 6/6 rojos;
  con el script de la Tarea 1 (parte del compose), 6/6 verdes; `pint --test` del test nuevo: passed. La parte del
  README se probó sobre la frase literal de la r3 partida en dos líneas: reemplaza una vez. Los tests de la r3 no
  existen todavía: su ajuste (Tarea 1, paso 5) se verifica al construir.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**. Es configuración de redes de Compose y sus tests de contrato.

## Tarea 0: preparación y guard de dependencia (sin commit)

- `/home/cesar/Dev/scripts/sesion estado .` y `git log --oneline -1`.
- `test -z "$(git status --short -- . ':!.superpowers')"`.
- `git fetch origin develop && git merge --ff-only origin/develop` (la rama no tiene commits propios).
- **Guard (la r3 está en HEAD)**; si algo falla, `bloqueo.md` «falta isla-ghcr-sin-runner-r3 en develop» y PARA:
  `test -f .github/workflows/imagen.yml && test ! -e .github/workflows/desplegar.yml && ! grep -q 'cloudflared-admin' docker-compose.endurecido.yml && grep -q 'ISLA_PUERTO_ADMIN' docker-compose.endurecido.yml && test -f docker/postgres-rol-app/10-rol-de-aplicacion.sh && grep -q 'aislar el backoffice de la api' README-despliegue.md`
- Anotar la base: `git rev-parse HEAD > .superpowers/minimax/aislar-backoffice-de-api/base.txt` (se usa como `$B` abajo:
  `B=$(cat .superpowers/minimax/aislar-backoffice-de-api/base.txt)`).
- vendor sin instalar paquetes, de un worktree con el mismo `composer.lock`:
  `for d in /home/cesar/ai-worktrees/hefesto-cotizador*/ /home/cesar/ai-worktrees/cotizador*/; do if cmp -s composer.lock "$d/composer.lock" && test -d "$d/vendor"; then cp -a --reflink=auto "$d/vendor" vendor; break; fi; done; test -d vendor`
  (si ninguno coincide, `bloqueo.md` y PARA). NUNCA `ln -s`. Sin `.env`: los tests corren con `APP_ENV`/`APP_KEY` por
  entorno, como la r3.

Suite focal (los seis archivos de la r3 más el nuevo), comando literal:
`env APP_ENV=testing APP_KEY="base64:$(openssl rand -base64 32)" ~/bin/carga-segura aislar-backoffice-de-api-t1 -- ./vendor/bin/pest --colors=never tests/Feature/BackofficeAisladoDeLaApiTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/RolDeAplicacionPostgresTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Feature/CiSinXeonTest.php`

Ninguno necesita Docker; solo el caso (b) de `RolDeAplicacionPostgresTest` puede saltarse sin base (como en la r3).

## Tarea 1: el backoffice sin redes en común con la api y con TRUSTED_PROXIES propio

1. `tests/Feature/BackofficeAisladoDeLaApiTest.php` (nuevo), literal. Cubre (a) ninguna red compartida, (b) fuera de
   net-data-vault, (c) TRUSTED_PROXIES = la /28 de la ipam de net-private-admin y no `ISLA_SUBRED`, (d) net-data-admin
   interna, (e) db y redis en net-data-admin, (f) observabilidad: una red por servicio, ninguna compartida.

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/**
 * El backoffice no comparte NINGUNA red con la api (plan aislar-backoffice-de-api, 2026-12-06).
 * Antes los dos estaban en net-data-vault y net-observability y el backoffice confiaba en
 * TRUSTED_PROXIES=ISLA_SUBRED (la /24 de la isla, que incluye a la api): una api comprometida
 * llegaba a backoffice:8000 con un X-Forwarded-For de la VPN y EnsureVpnOrTunnelAccess, que
 * decide con $request->ip(), la dejaba pasar. Ahora el backoffice llega a los datos por
 * net-data-admin, cada uno tiene su red de observabilidad, y el backoffice solo confía en la
 * subred fija de net-private-admin, donde no hay ningún otro contenedor.
 */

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

it('la api y el backoffice no comparten ninguna red', function (): void {
    expect(array_values(array_intersect(aisladoRedesDe('api'), aisladoRedesDe('backoffice'))))->toBe([])
        ->and(aisladoRedesDe('backoffice'))->toBe(['net-data-admin', 'net-obs-admin', 'net-private-admin']);
});

it('el backoffice no está en net-data-vault', function (): void {
    expect(aisladoRedesDe('backoffice'))->not->toContain('net-data-vault');
});

it('TRUSTED_PROXIES del backoffice es solo la /28 fija de net-private-admin, nunca ISLA_SUBRED', function (): void {
    $compose = aisladoCompose();
    $confiables = (string) ($compose['services']['backoffice']['environment']['TRUSTED_PROXIES'] ?? '');
    $ipam = $compose['networks']['net-private-admin']['ipam']['config'] ?? [];

    expect($confiables)->not->toContain('$')
        ->and($confiables)->not->toContain('ISLA_SUBRED')
        ->and($confiables)->toMatch('/^\d{1,3}(\.\d{1,3}){3}\/28$/')
        ->and($ipam)->toHaveCount(1)
        ->and($ipam[0]['subnet'] ?? null)->toBe($confiables)
        ->and(aisladoMiembrosDe('net-private-admin'))->toBe(['backoffice']);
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

it('las subredes fijas no se pisan y quedan fuera del grupo del dockerd de la isla', function (): void {
    $subredes = [];
    foreach (aisladoCompose()['networks'] as $nombre => $red) {
        foreach ($red['ipam']['config'] ?? [] as $config) {
            $subredes[(string) $nombre] = (string) $config['subnet'];
        }
    }

    expect($subredes)->toBe([
        'net-private-admin' => '172.30.77.64/28',
        'net-data-admin' => '172.30.77.80/28',
        'net-obs-api' => '172.30.77.96/28',
        'net-obs-admin' => '172.30.77.112/28',
    ]);
});
```

2. `git add -- tests/Feature/BackofficeAisladoDeLaApiTest.php`.

3. Rojo:
   `bash $S/verificar.sh aislar-backoffice-de-api 1 --rojo 'env APP_ENV=testing APP_KEY="base64:$(openssl rand -base64 32)" ~/bin/carga-segura aislar-backoffice-de-api-t1 -- ./vendor/bin/pest --colors=never tests/Feature/BackofficeAisladoDeLaApiTest.php'`
   → `rojo=1 exit=1` (6 rojos). Si alguno pasa, `bloqueo.md` y PARA.

4. Cambio del compose y del README: este script, corrido como `python3 - . <<'PY' … PY` desde la raíz. Edita por
   estructura (sangría), no por texto exacto, porque los comentarios los dejó la r3; cada búsqueda exige UNA
   coincidencia (`assert`). Si un `assert` falla, `bloqueo.md` con la salida y PARA (no improvisar otro anclaje).

```python
# Cambios por estructura (indentación), no por texto exacto: el compose lo deja la r3 y sus comentarios pueden variar.
import sys
p = f"{sys.argv[1]}/docker-compose.endurecido.yml"
L = open(p, encoding="utf-8").read().split("\n")

def ind(l):
    return len(l) - len(l.lstrip(" "))

def fin_de_bloque(i, sangria):
    # Primera línea no vacía y no comentario con sangría <= sangria, después de i.
    j = i + 1
    while j < len(L):
        l = L[j]
        if l.strip() and not l.lstrip().startswith("#") and ind(l) <= sangria:
            break
        j += 1
    # Los comentarios pegados al final pertenecen al bloque siguiente.
    while j - 1 > i and (not L[j - 1].strip() or L[j - 1].lstrip().startswith("#")):
        j -= 1
    return j

def unica(linea, desde=0, hasta=None):
    hasta = len(L) if hasta is None else hasta
    idx = [k for k in range(desde, hasta) if L[k] == linea]
    assert len(idx) == 1, (linea, idx)
    return idx[0]

def servicio(nombre):
    s = unica("services:")
    i = unica(f"  {nombre}:", s)
    return i, fin_de_bloque(i, 2)

def lista_de_redes(nombre):
    i, f = servicio(nombre)
    n = unica("    networks:", i, f)
    return n, fin_de_bloque(n, 4)

# 1. backoffice: redes nuevas y TRUSTED_PROXIES propio.
n, f = lista_de_redes("backoffice")
L[n:f] = ["    # Ninguna red en común con la api (tests/Feature/BackofficeAisladoDeLaApiTest.php).",
          "    networks:",
          "      - net-private-admin",
          "      - net-data-admin",
          "      - net-obs-admin"]
i, f = servicio("backoffice")
r = unica("      HEFESTO_ROL: backoffice", i, f)
L[r + 1:r + 1] = [
    "      # SOLO la subred fija de net-private-admin, donde no hay otro contenedor:",
    "      # el par que ve el backoffice es la puerta de enlace de esa red (por ahí",
    "      # entra el puerto publicado) y el cliente real llega en X-Forwarded-For",
    "      # (vps-ingress). Nunca ISLA_SUBRED: incluye las redes de la api, que",
    "      # podría falsear una IP de la VPN.",
    "      TRUSTED_PROXIES: 172.30.77.64/28"]
# 2. api: su propia red de observabilidad.
n, f = lista_de_redes("api")
k = unica("      - net-observability", n, f)
L[k] = "      - net-obs-api"
# 3. db y redis: también en net-data-admin.
for nombre in ("db", "redis"):
    n, f = lista_de_redes(nombre)
    k = unica("      - net-data-vault", n, f)
    L[k:k] = ["      - net-data-admin"]
# 4. Redes de nivel superior.
t = unica("networks:")
def red(nombre):
    i = unica(f"  {nombre}:", t)
    # incluir los comentarios que la preceden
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
    "    ipam:",
    "      config:",
    "        - subnet: 172.30.77.96/28",
    "  net-obs-admin:",
    "    driver: bridge",
    "    internal: true",
    "    ipam:",
    "      config:",
    "        - subnet: 172.30.77.112/28"]
a, i, f = red("net-private-admin")
assert not any(l.strip() in ("internal: true", "ipam:") for l in L[i:f]), L[i:f]
L[f:f] = [
    "    # Subred fija: es la ÚNICA que el backoffice declara en TRUSTED_PROXIES.",
    "    # Las fijas van fuera del grupo del dockerd de la isla (ISLA_SUBRED .0/25",
    "    # en /28: ocho redes como mucho), así que no chocan con las automáticas.",
    "    ipam:",
    "      config:",
    "        - subnet: 172.30.77.64/28"]
a, i, f = red("net-data-vault")
L[f:f] = [
    "  # Base y Redis ↔ backoffice: sus datos sin compartir red con la api.",
    "  net-data-admin:",
    "    driver: bridge",
    "    internal: true",
    "    ipam:",
    "      config:",
    "        - subnet: 172.30.77.80/28"]
s = "\n".join(L)
assert "net-observability" not in s.split("\nnetworks:\n")[1].split("\nsecrets:\n")[0]
open(p, "w", encoding="utf-8").write(s)

# 5. README-despliegue.md: la frase de riesgo que dejó la r3 (plan isla-ghcr-sin-runner-r3, «Contrato consolidado»,
#    (d)/(e), `### Tensiones`) pasa a decir que el riesgo está cerrado. Conserva la subcadena
#    «aislar el backoffice de la api» que afirma el caso R5 de DocumentacionDelDespliegueEndurecidoTest.
import re
r = f"{sys.argv[1]}/README-despliegue.md"
t = open(r, encoding="utf-8").read()
vieja = ("Una API comprometida llega a `backoffice:8000` por `net-data-vault`, y como `TRUSTED_PROXIES` confía en "
         "`ISLA_SUBRED`, puede falsear `X-Forwarded-For`: frente a ella solo queda la sesión con segundo factor "
         "(riesgo residual; lo cierra el carril «aislar el backoffice de la api»).")
patron = re.compile(r"\s+".join(re.escape(w) for w in vieja.split(" ")))
assert len(patron.findall(t)) == 1, len(patron.findall(t))
nueva = ("La api y el backoffice no comparten ninguna red (carril «aislar el backoffice de la api»): una API "
         "comprometida no alcanza `backoffice:8000`, y el backoffice solo confía en la subred fija de "
         "`net-private-admin` (`172.30.77.64/28`), nunca en `ISLA_SUBRED`.")
t = patron.sub(lambda m: nueva, t)
open(r, "w", encoding="utf-8").write(t)
```

5. Tests de la r3 que fijan la topología vieja (`tests/Feature/DespliegueEndurecidoTest.php` y, si nombra redes,
   `tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php`): sus valores esperados pasan a ser EXACTAMENTE estos,
   sin aflojar ninguna otra aserción ni borrar casos:
   - redes de nivel superior (ordenadas): `net-api-core`, `net-data-admin`, `net-data-vault`, `net-egress`,
     `net-obs-admin`, `net-obs-api`, `net-private-admin`, `net-public-edge`, `net-workers`;
   - internas: `net-api-core`, `net-data-admin`, `net-data-vault`, `net-workers`, `net-obs-api`, `net-obs-admin`; sin
     `internal`: `net-public-edge`, `net-private-admin`, `net-egress` (igual que dejó la r3 para las que ya existían);
   - por servicio (ordenadas): `api` → `net-api-core`, `net-data-vault`, `net-obs-api`; `backoffice` → `net-data-admin`,
     `net-obs-admin`, `net-private-admin`; `db` y `redis` → `net-data-admin`, `net-data-vault`; `cloudflared`, `worker`
     y `scheduler` sin cambios respecto de la r3;
   - todo caso que afirme algo de `net-observability` pasa a afirmarlo de `net-obs-api` (api) y `net-obs-admin`
     (backoffice). Si un caso de la r3 afirma que el backoffice confía en `ISLA_SUBRED`, pasa a afirmar `172.30.77.64/28`.
   Si la tabla «Qué corre y en qué red» del README nombra redes del backoffice o de la api, se actualiza a este mapa.

6. Verde:
   - `bash $S/verificar.sh aislar-backoffice-de-api 1 'env APP_ENV=testing APP_KEY="base64:$(openssl rand -base64 32)" ~/bin/carga-segura aislar-backoffice-de-api-t1 -- ./vendor/bin/pest --colors=never tests/Feature/BackofficeAisladoDeLaApiTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/RolDeAplicacionPostgresTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Feature/CiSinXeonTest.php'` → exit 0.
   - `bash $S/verificar.sh aislar-backoffice-de-api 1 'vendor/bin/pint --test tests/Feature/BackofficeAisladoDeLaApiTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php'` → 0.
   - `bash $S/verificar.sh aislar-backoffice-de-api 1 'B=$(cat .superpowers/minimax/aislar-backoffice-de-api/base.txt) && test -z "$(git diff --name-only "$B" | grep -vxE "docker-compose\.endurecido\.yml|README-despliegue\.md|tests/Feature/(BackofficeAisladoDeLaApi|DespliegueEndurecido|DocumentacionDelDespliegueEndurecido)Test\.php")" && git diff --name-only "$B" | grep -qx docker-compose.endurecido.yml && git diff --name-only "$B" | grep -qx tests/Feature/BackofficeAisladoDeLaApiTest.php'` → 0.

Commit: `git -c core.fsmonitor=false commit --only -m "compose: el backoffice deja de compartir redes con la api (net-data-admin y una red de observabilidad por servicio) y solo confía en la subred fija de net-private-admin, porque una api comprometida podía llegar a backoffice:8000 y falsear X-Forwarded-For con una IP de la VPN" -- docker-compose.endurecido.yml README-despliegue.md tests/Feature/BackofficeAisladoDeLaApiTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php`
(quitar de la lista los archivos que no cambiaron; `git commit --only` rechaza rutas sin cambios).

## Verificación final (local)

- `bash $S/verificar.sh aislar-backoffice-de-api final 'B=$(cat .superpowers/minimax/aislar-backoffice-de-api/base.txt) && test -z "$(git status --short -- . ":!.superpowers" ":!vendor")" && test "$(git rev-list --count "$B"..HEAD)" = 1 && test "$(git rev-list --count --merges "$B"..HEAD)" = 0'`
- `bash $S/verificar.sh aislar-backoffice-de-api final 'red-team-fuzzer .'`
- `bash $S/verificar.sh aislar-backoffice-de-api final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh aislar-backoffice-de-api final 'env APP_ENV=testing APP_KEY="base64:$(openssl rand -base64 32)" ~/bin/carga-segura aislar-backoffice-de-api-final -- ./vendor/bin/pest --colors=never tests/Feature/BackofficeAisladoDeLaApiTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/RolDeAplicacionPostgresTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Feature/CiSinXeonTest.php'` → 0.

PHPStan nivel 8 y la suite completa van en la CI del PR.

## Final remoto (solo el arquitecto)

Tras empujar `bugfix/aislar-backoffice-de-api` y abrir el PR contra `develop` en `Hefesto-spa/hefesto-cotizador`:
`bash $S/ci-github.sh …` sobre el commit publicado (skill, «Suites en GitHub»): `gh pr checks <PR> -R Hefesto-spa/hefesto-cotizador --watch`,
`headRefOid` = `git rev-parse HEAD`, buckets `pass|skipping`, «CI listo» en verde, rama al día con develop, y en el log
de Pest los 6 casos de `BackofficeAisladoDeLaApiTest` como `✓` (sin skip).

### Criterio de aceptación post-despliegue (arquitecto, no el constructor)

En la isla hefestocotizador, como `isla-hefestocotizador`, desde `~/repo`:
1. `docker network inspect hefestocotizador_net-private-admin --format '{{(index .IPAM.Config 0).Subnet}}'` → `172.30.77.64/28`.
2. `APP_REVISION=<sha> docker compose --env-file ~/config/app.env -f docker-compose.endurecido.yml exec api curl -s -o /dev/null -w '%{http_code}' -m 5 -H 'X-Forwarded-For: 10.77.0.14' http://backoffice:8000/admin` → `000`.
3. Desde la VPN: `curl -s -o /dev/null -w '%{http_code}' https://admin-cotizador.hefesto-studio.cl/admin` → `200` o `302`
   (un 403 es la frontera fallando cerrado: revisar que el par del backoffice sea .65, puerta de net-private-admin).

## Fuera de alcance

- Despliegue en Contabo, infra-contabo (el app.env sigue con `TRUSTED_PROXIES=ISLA_SUBRED` para api/worker/scheduler),
  el scaffold (carril de dev-da), calify (plan propio) y el colector de observabilidad.
- Riesgo residual que NO se cierra (avisar a César): api y backoffice comparten credenciales de base y Redis y `APP_KEY`;
  una api comprometida aún toca datos y sesiones. Se cierra el camino HTTP a `backoffice:8000` con XFF falso. Otros
  procesos del host que abran el puerto publicado siguen entrando por la puerta de enlace de net-private-admin (lo acota
  el cortafuegos del host).
- Docker no. Push, PR y final remoto: los hace el arquitecto. `CARGA_MAX` no se toca.

PLAN_LISTO
