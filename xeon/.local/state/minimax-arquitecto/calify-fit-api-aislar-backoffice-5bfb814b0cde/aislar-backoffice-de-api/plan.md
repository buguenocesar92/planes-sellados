# aislar-backoffice-de-api (calify-fit-api): la api y el backoffice no comparten ninguna red y el backoffice solo confía en net-private-admin

Base: `6ea5f7e` (punta de `origin/develop`, merge de #70). El repo usa gitflow (`develop` → `main`): `origin/develop` y
`origin/main` tienen hoy el mismo `docker-compose.endurecido.yml` y los mismos tests; se sale de `develop`. Rama
`bugfix/aislar-backoffice-de-api`, PR contra `develop`. Worktree `/home/cesar/ai-worktrees/calify-fit-api-aislar-backoffice`.
**Zona sensible: sí** (red de producción, proxies de confianza, frontera VPN del panel).

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todo desde la raíz del worktree.

## Datos de cliente: no

## Diagnóstico

- Verificado en producción (6-dic, `docker inspect`): `api-1` en net-api-core/net-data-vault/net-egress-proxy;
  `backoffice-1` en net-data-vault (10.210.10.5) y net-private-admin (10.210.10.48/28, no interna).
- `docker-compose.endurecido.yml:333-335` (api) y `:359-362` (backoffice): comparten **dos** redes, `net-data-vault` y
  `net-egress-proxy` (el backoffice la usa para el correo: alias `smtp.resend.com` de `egress-proxy`, `:441-446`).
- `docker-compose.endurecido.yml:352-355`: el backoffice toma `TRUSTED_PROXIES=${TRUSTED_PROXIES}`, que infra-contabo
  escribe como `ISLA_SUBRED` (`infra-contabo/roles/islas/templates/app.env.j2:28`), la /24 que incluye a la api.
- `app/Http/Middleware/EnsureVpnOrTunnelAccess.php:44-49` decide con `$request->ip()`: una api comprometida llega a
  `backoffice:8000` y manda `X-Forwarded-For: 10.77.0.14`; el backoffice la cree VPN. Solo queda el 2FA.
- **Cómo nacen las subredes** (decisión con evidencia): el compose NO arma subredes desde `ISLA_SUBRED`; solo fija
  `net-public-edge` 172.30.77.0/28 y `net-api-core` 172.30.77.16/28 (`:537-555`). Las demás las reparte el dockerd
  rootless de la isla desde `default-address-pools: [{base: 10.210.N.0/25, size: 28}]`
  (`infra-contabo/roles/islas/templates/daemon-isla.json.j2:5`): **ocho /28 como mucho**, y calify ya usa siete
  (.0 data-vault, .16 workers, .32 gateway-state, .48 private-admin, .64 egress-proxy, .80 tunnel-egress, .96
  payments-egress). Dos redes nuevas automáticas agotarían el grupo. La interpolación de Compose no puede derivar una
  /28 de `ISLA_SUBRED` (no hay subcadenas) y una variable nueva exigiría cambiar infra-contabo (fuera de alcance). Por
  eso `net-private-admin`, `net-data-admin` y `net-egress-admin` se fijan con literales `172.30.77.x`, como las dos
  fijas que ya existen: fuera del grupo, no chocan con ninguna automática, y cada isla tiene su propio dockerd (ninguna
  otra isla las ve). Se desvía de la propuesta «net-data-admin = 10.210.N.112/28» por esa razón.
- Las elegidas (.64, .144, .160) no chocan en la prueba punta a punta: `tools/dev/punta-a-punta/lib.sh:8-24` remapea
  todo `172.30.77.` a `10.249.N.` y la capa `tools/dev/punta-a-punta/compose.prueba.yml:62-93` usa .32-.143 para las
  redes sin subred; `net-private-admin` sale de la capa (`:76-79`, ya trae subred) y conserva su .64. El test
  `tests/Feature/PruebaPuntaAPuntaComposeTest.php:76-90` exige justamente que las redes con ipam no estén en la capa.
- En rootless, el puerto publicado entra al backoffice desde la puerta de enlace de su red con salida
  (`net-private-admin`, la única no interna tras el cambio): confiar en 172.30.77.64/28 basta. Si no fuera así, el panel
  respondería 403 (falla cerrado), y lo detecta el criterio post-despliegue.
- Tests que fijan la topología vieja y cambian: `tests/Feature/DespliegueEndurecidoTest.php:57-62,80,83-85`,
  `tests/Feature/EgresoDeCorreoTest.php:115-129`, `tests/Feature/EgresoDePagosEnElComposeTest.php:59-60`.
  `README-despliegue.md:335-341` (redes) y `:419-420` (alias del correo) se actualizan.
- Fallos que YA existen en la base y no son de este carril (necesitan BD/entorno): `FronteraDeRolTest` (1),
  `SondasDeOrquestacionTest` (2), `tests/Dev/SinSecretosHardcodedEnComposeTest.php` (3). No están en la suite focal.
- Prueba en seco (6-dic, worktree desechable `_prueba-calify-aislar` desde `6ea5f7e`, vendor copiado de un worktree con
  el mismo `composer.lock`): con solo el test nuevo, 6/6 rojos (`exit=1`); con el script de la Tarea 1, la suite focal
  de 14 archivos da 132 verdes y 0 rojos (los 6 rojos de arriba se comprobaron idénticos sobre la base con `git stash`);
  `pint --test` de los cuatro tests tocados: passed.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**. Es configuración de redes de Compose y sus tests de contrato.

## Tarea 0: preparación (sin commit)

Desde la raíz del worktree:
- `/home/cesar/Dev/scripts/sesion estado .` y `git log --oneline -1`.
- `test "$(git rev-parse HEAD)" = "$(git rev-parse 6ea5f7e)"` (si `develop` avanzó, `bloqueo.md` y PARA).
- `test -z "$(git status --short -- . ':!.superpowers')"`.
- vendor sin instalar paquetes: copiar el de un worktree con el mismo `composer.lock`:
  `for d in /home/cesar/ai-worktrees/calify-hc-api /home/cesar/ai-worktrees/calify-foto-ia-api /home/cesar/ai-worktrees/calify-legal; do if cmp -s composer.lock "$d/composer.lock" && test -d "$d/vendor"; then cp -a --reflink=auto "$d/vendor" vendor; break; fi; done; test -d vendor`
  (si ninguno coincide, `bloqueo.md` y PARA). NUNCA `ln -s`: el autoload resolvería las clases del otro worktree.
- `.env` de pruebas como la CI (`.github/workflows/ci.yml:139-140`): `cp .env.example .env && php artisan key:generate -q`
  (no leer ni imprimir el `.env`; está en `.gitignore`).

Suite focal (SF), la que se usa abajo:
`~/bin/carga-segura aislar-backoffice-de-api-t1 -- php -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/BackofficeAisladoDeLaApiTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Feature/EgresoDeCorreoTest.php tests/Feature/EgresoDePagosEnElComposeTest.php tests/Feature/PruebaPuntaAPuntaComposeTest.php tests/Unit/PuntaAPuntaLibTest.php tests/Feature/DocumentacionDelEgresoDePagosTest.php tests/Feature/CorreoEnElComposeTest.php tests/Feature/GatewayDeCalifyEnElComposeTest.php tests/Feature/Calify/RolDeAplicacionEnComposeTest.php tests/Feature/ContratoV2EnElDespliegueTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Feature/Calify/DeploymentArtifactTest.php`

Ningún test de esta suite necesita Docker ni base: parsean YAML y texto.

## Tarea 1: el backoffice sin redes en común con la api y con TRUSTED_PROXIES propio

1. `tests/Feature/BackofficeAisladoDeLaApiTest.php` (nuevo), literal. Cubre (a) ninguna red compartida, (b) fuera de
   net-data-vault, (c) TRUSTED_PROXIES = la /28 de la ipam de net-private-admin y no `ISLA_SUBRED`, (d) net-data-admin
   interna, (e) db y redis en net-data-admin. (f) no aplica: calify no tiene red de observabilidad (si la tuviera, (a)
   ya la cubre). Suma net-egress-admin y las subredes fijas exactas.

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/**
 * El backoffice no comparte NINGUNA red con la api (plan aislar-backoffice-de-api, 2026-12-06).
 * Antes los dos estaban en net-data-vault y net-egress-proxy y el backoffice confiaba en
 * TRUSTED_PROXIES=ISLA_SUBRED (la /24 de la isla, que incluye a la api): una api comprometida
 * llegaba a backoffice:8000 con un X-Forwarded-For de la VPN y EnsureVpnOrTunnelAccess, que
 * decide con $request->ip(), la dejaba pasar. Ahora el backoffice llega a los datos por
 * net-data-admin y al correo por net-egress-admin, y solo confía en la subred fija de
 * net-private-admin, donde no hay ningún otro contenedor.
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
        ->and(aisladoRedesDe('backoffice'))->toBe(['net-data-admin', 'net-egress-admin', 'net-private-admin']);
});

it('el backoffice no está en net-data-vault ni en net-egress-proxy', function (): void {
    expect(aisladoRedesDe('backoffice'))->not->toContain('net-data-vault')
        ->and(aisladoRedesDe('backoffice'))->not->toContain('net-egress-proxy');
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
    $redes = aisladoCompose()['networks'];

    expect($redes['net-data-admin']['internal'] ?? false)->toBeTrue()
        ->and(aisladoRedesDe('db'))->toContain('net-data-admin')
        ->and(aisladoRedesDe('redis'))->toContain('net-data-admin')
        ->and(aisladoMiembrosDe('net-data-admin'))->toBe(['backoffice', 'db', 'redis']);
});

it('net-egress-admin es interna y solo une al backoffice con el proxy de egreso, con el alias del correo', function (): void {
    $compose = aisladoCompose();

    expect($compose['networks']['net-egress-admin']['internal'] ?? false)->toBeTrue()
        ->and(aisladoMiembrosDe('net-egress-admin'))->toBe(['backoffice', 'egress-proxy'])
        ->and($compose['services']['egress-proxy']['networks']['net-egress-admin']['aliases'] ?? [])->toBe(['smtp.resend.com']);
});

it('las subredes fijas no se pisan y quedan fuera del grupo del dockerd de la isla', function (): void {
    $subredes = [];
    foreach (aisladoCompose()['networks'] as $nombre => $red) {
        foreach ($red['ipam']['config'] ?? [] as $config) {
            $subredes[(string) $nombre] = (string) $config['subnet'];
        }
    }

    expect($subredes)->toBe([
        'net-public-edge' => '172.30.77.0/28',
        'net-api-core' => '172.30.77.16/28',
        'net-private-admin' => '172.30.77.64/28',
        'net-data-admin' => '172.30.77.144/28',
        'net-egress-admin' => '172.30.77.160/28',
    ]);
});
```

2. `git add -- tests/Feature/BackofficeAisladoDeLaApiTest.php` (archivo nuevo: sin esto `git commit --only` lo rechaza).

3. Rojo: `bash $S/verificar.sh aislar-backoffice-de-api 1 --rojo '~/bin/carga-segura aislar-backoffice-de-api-t1 -- php -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/BackofficeAisladoDeLaApiTest.php'`
   → `rojo=1 exit=1` (6 rojos). Si alguno pasa, `bloqueo.md` y PARA.

4. Cambio: este script (reemplazos exactos, `assert count == 1`), corrido como `python3 - . <<'PY' … PY` desde la raíz.
   Toca `docker-compose.endurecido.yml`, los tres tests que fijan la topología vieja, la capa de la prueba punta a
   punta y `README-despliegue.md`. No afloja ninguna otra aserción.

```python
import sys
raiz = sys.argv[1]

def reemplazar(ruta, viejo, nuevo):
    p = f"{raiz}/{ruta}"
    t = open(p, encoding="utf-8").read()
    assert t.count(viejo) == 1, (ruta, viejo[:60], t.count(viejo))
    open(p, "w", encoding="utf-8").write(t.replace(viejo, nuevo))

C = "docker-compose.endurecido.yml"
# 1. backoffice: TRUSTED_PROXIES propio y redes sin nada en común con la api.
reemplazar(C,
"""      # La subred de la isla: el par que ve el contenedor es la puerta de
      # enlace de su red, y el cliente real llega en X-Forwarded-For (Caddy).
      TRUSTED_PROXIES: ${TRUSTED_PROXIES:?TRUSTED_PROXIES sin definir}
""",
"""      # SOLO la subred fija de net-private-admin, donde no hay otro contenedor:
      # el par que ve el backoffice es la puerta de enlace de esa red (por ahí
      # entra el puerto publicado) y el cliente real llega en X-Forwarded-For
      # (Caddy del borde). Nunca ISLA_SUBRED: incluye las redes de la api, que
      # podría falsear una IP de la VPN.
      TRUSTED_PROXIES: 172.30.77.64/28
""")
reemplazar(C,
"""    networks:
      - net-data-vault
      - net-egress-proxy
      - net-private-admin
""",
"""    # Ninguna red en común con la api (tests/Feature/BackofficeAisladoDeLaApiTest.php).
    networks:
      - net-data-admin
      - net-egress-admin
      - net-private-admin
""")
# 2. egress-proxy: el correo del backoffice por su propia red interna.
reemplazar(C,
"""  # api, backoffice, worker y scheduler lo alcanzan por net-egress-proxy
  # (interna): Webpay con CALIFY_WEBPAY_PROXY, el correo por el alias.
""",
"""  # api, worker y scheduler lo alcanzan por net-egress-proxy y el backoffice
  # por net-egress-admin (internas): Webpay con CALIFY_WEBPAY_PROXY, el correo
  # por el alias.
""")
reemplazar(C,
"""        aliases:
          - smtp.resend.com
      net-payments-egress:
""",
"""        aliases:
          - smtp.resend.com
      # El correo del backoffice, por su propia red interna (sin compartirla
      # con la api). Mismo alias, misma regla.
      net-egress-admin:
        aliases:
          - smtp.resend.com
      net-payments-egress:
""")
# 3. db y redis también en net-data-admin.
reemplazar(C,
"""    networks:
      - net-data-vault
    healthcheck:
      test: ["CMD-SHELL", "pg_isready""",
"""    networks:
      - net-data-admin
      - net-data-vault
    healthcheck:
      test: ["CMD-SHELL", "pg_isready""")
reemplazar(C,
"""    networks:
      - net-data-vault
    healthcheck:
      test: ["CMD-SHELL", "REDISCLI_AUTH""",
"""    networks:
      - net-data-admin
      - net-data-vault
    healthcheck:
      test: ["CMD-SHELL", "REDISCLI_AUTH""")
# 4. Redes: subred fija de net-private-admin y las dos nuevas.
reemplazar(C,
"""  net-private-admin:
    driver: bridge
  # Base y Redis ↔ api, backoffice, worker y scheduler.
  net-data-vault:
    driver: bridge
    internal: true
""",
"""  net-private-admin:
    driver: bridge
    # Subred fija: es la ÚNICA que el backoffice declara en TRUSTED_PROXIES.
    # Las fijas van fuera del grupo del dockerd de la isla (ISLA_SUBRED .0/25
    # en /28: ocho redes como mucho), así que no chocan con las automáticas.
    ipam:
      config:
        - subnet: 172.30.77.64/28
  # Base y Redis ↔ api, worker y scheduler. El backoffice NO está acá.
  net-data-vault:
    driver: bridge
    internal: true
  # Base y Redis ↔ backoffice: sus datos sin compartir red con la api.
  net-data-admin:
    driver: bridge
    internal: true
    ipam:
      config:
        - subnet: 172.30.77.144/28
""")
reemplazar(C,
"""  net-egress-proxy:
    driver: bridge
    internal: true
""",
"""  net-egress-proxy:
    driver: bridge
    internal: true
  # backoffice ↔ egress-proxy, solo para el correo (smtp.resend.com). Interna.
  net-egress-admin:
    driver: bridge
    internal: true
    ipam:
      config:
        - subnet: 172.30.77.160/28
""")

# 5. Tests existentes que fijan la topología vieja.
D = "tests/Feature/DespliegueEndurecidoTest.php"
reemplazar(D,
"""        'net-api-core', 'net-data-vault', 'net-egress-proxy', 'net-gateway-state',
        'net-payments-egress', 'net-private-admin', 'net-public-edge', 'net-tunnel-egress',
        'net-workers',
""",
"""        'net-api-core', 'net-data-admin', 'net-data-vault', 'net-egress-admin', 'net-egress-proxy',
        'net-gateway-state', 'net-payments-egress', 'net-private-admin', 'net-public-edge',
        'net-tunnel-egress', 'net-workers',
""")
reemplazar(D,
"""    foreach (['net-public-edge', 'net-api-core', 'net-gateway-state', 'net-data-vault', 'net-workers', 'net-egress-proxy'] as $interna) {""",
"""    foreach (['net-public-edge', 'net-api-core', 'net-gateway-state', 'net-data-vault', 'net-data-admin', 'net-workers', 'net-egress-proxy', 'net-egress-admin'] as $interna) {""")
reemplazar(D,
"""        'backoffice' => ['net-data-vault', 'net-egress-proxy', 'net-private-admin'],""",
"""        'backoffice' => ['net-data-admin', 'net-egress-admin', 'net-private-admin'],""")
reemplazar(D,
"""        'egress-proxy' => ['net-egress-proxy', 'net-payments-egress'],
        'db' => ['net-data-vault'],
        'redis' => ['net-data-vault'],
""",
"""        'egress-proxy' => ['net-egress-admin', 'net-egress-proxy', 'net-payments-egress'],
        'db' => ['net-data-admin', 'net-data-vault'],
        'redis' => ['net-data-admin', 'net-data-vault'],
""")
E = "tests/Feature/EgresoDeCorreoTest.php"
reemplazar(E,
"""it('el alias smtp.resend.com existe solo en la red interna del proxy', function (): void {
    $redes = composeDelEgresoDeCorreo()['services']['egress-proxy']['networks'];

    expect($redes['net-egress-proxy']['aliases'])->toBe(['smtp.resend.com'])
""",
"""it('el alias smtp.resend.com existe solo en las redes internas del proxy', function (): void {
    $redes = composeDelEgresoDeCorreo()['services']['egress-proxy']['networks'];

    expect($redes['net-egress-proxy']['aliases'])->toBe(['smtp.resend.com'])
        ->and($redes['net-egress-admin']['aliases'])->toBe(['smtp.resend.com'])
""")
reemplazar(E,
"""    foreach (['backoffice', 'worker', 'api', 'scheduler'] as $servicio) {
        expect(in_array('net-egress-proxy', redesDelServicioDeCorreo($servicio), true))->toBeTrue($servicio);
    }
""",
"""    foreach (['worker', 'api', 'scheduler'] as $servicio) {
        expect(in_array('net-egress-proxy', redesDelServicioDeCorreo($servicio), true))->toBeTrue($servicio);
    }

    // El backoffice, por su propia red interna: no comparte ninguna con la api.
    expect(in_array('net-egress-admin', redesDelServicioDeCorreo('backoffice'), true))->toBeTrue('backoffice')
        ->and(in_array('net-egress-proxy', redesDelServicioDeCorreo('backoffice'), true))->toBeFalse('backoffice');
""")
P = "tests/Feature/EgresoDePagosEnElComposeTest.php"
reemplazar(P,
"""        ->and(miembrosDeLaRedConEgreso('net-egress-proxy'))->toBe(['api', 'backoffice', 'egress-proxy', 'scheduler', 'worker'])
        ->and(redesDelServicioConEgreso('egress-proxy'))->toBe(['net-egress-proxy', 'net-payments-egress']);
""",
"""        ->and(miembrosDeLaRedConEgreso('net-egress-proxy'))->toBe(['api', 'egress-proxy', 'scheduler', 'worker'])
        ->and(miembrosDeLaRedConEgreso('net-egress-admin'))->toBe(['backoffice', 'egress-proxy'])
        ->and(redesDelServicioConEgreso('egress-proxy'))->toBe(['net-egress-admin', 'net-egress-proxy', 'net-payments-egress']);
""")
# 6. Capa de la prueba punta a punta: net-private-admin ya trae subred (se remapea con las otras).
reemplazar("tools/dev/punta-a-punta/compose.prueba.yml",
"""  net-private-admin:
    ipam:
      config:
        - subnet: "${PUNTA_RED_BASE:?}.64/28"
""", "")
# 7. README-despliegue.md: redes y alias del correo.
R = "README-despliegue.md"
reemplazar(R,
"""  `net-egress-proxy` (api y scheduler ↔ el proxy de egreso, interna), `net-payments-egress`""",
"""  `net-egress-proxy` (api, worker y scheduler ↔ el proxy de egreso, interna), `net-egress-admin`
  (backoffice ↔ el mismo proxy, solo para el correo, interna, `172.30.77.160/28`), `net-payments-egress`""")
reemplazar(R,
"""  `net-gateway-state` (gateway ↔ su Redis dedicado), `net-private-admin` (solo el
  backoffice; no es interna porque Docker no publica puertos desde una red interna),
  `net-data-vault` y `net-workers` (internas).
""",
"""  `net-gateway-state` (gateway ↔ su Redis dedicado), `net-private-admin` (solo el
  backoffice; no es interna porque Docker no publica puertos desde una red interna; subred
  fija `172.30.77.64/28`, la ÚNICA que el backoffice declara en `TRUSTED_PROXIES`),
  `net-data-admin` (backoffice ↔ db y redis, interna, `172.30.77.144/28`), `net-data-vault`
  (api, worker y scheduler ↔ db y redis) y `net-workers` (internas). **La api y el backoffice
  no comparten ninguna red**: una api comprometida no resuelve ni alcanza `backoffice:8000`, y
  su `X-Forwarded-For` no valdría, porque el backoffice solo confía en la puerta de enlace de
  `net-private-admin`. Las subredes fijas van fuera del grupo del dockerd de la isla
  (`ISLA_SUBRED`: /28 de una /25, ocho redes como mucho).
""")
reemplazar(R,
"""Para eso `egress-proxy` lleva el alias de red `smtp.resend.com` **solo** en
`net-egress-proxy`: la aplicación resuelve ese nombre hacia Envoy.""",
"""Para eso `egress-proxy` lleva el alias de red `smtp.resend.com` **solo** en
`net-egress-proxy` y `net-egress-admin` (sus redes internas): la aplicación resuelve ese
nombre hacia Envoy.""")
```

5. Verde:
   - `bash $S/verificar.sh aislar-backoffice-de-api 1 '~/bin/carga-segura aislar-backoffice-de-api-t1 -- php -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/BackofficeAisladoDeLaApiTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Feature/EgresoDeCorreoTest.php tests/Feature/EgresoDePagosEnElComposeTest.php tests/Feature/PruebaPuntaAPuntaComposeTest.php tests/Unit/PuntaAPuntaLibTest.php tests/Feature/DocumentacionDelEgresoDePagosTest.php tests/Feature/CorreoEnElComposeTest.php tests/Feature/GatewayDeCalifyEnElComposeTest.php tests/Feature/Calify/RolDeAplicacionEnComposeTest.php tests/Feature/ContratoV2EnElDespliegueTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Feature/Calify/DeploymentArtifactTest.php'` → exit 0.
   - `bash $S/verificar.sh aislar-backoffice-de-api 1 'vendor/bin/pint --test tests/Feature/BackofficeAisladoDeLaApiTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Feature/EgresoDeCorreoTest.php tests/Feature/EgresoDePagosEnElComposeTest.php'` → 0.
   - `bash $S/verificar.sh aislar-backoffice-de-api 1 'php -r "require \"vendor/autoload.php\"; Symfony\Component\Yaml\Yaml::parseFile(\"docker-compose.endurecido.yml\"); Symfony\Component\Yaml\Yaml::parseFile(\"tools/dev/punta-a-punta/compose.prueba.yml\", Symfony\Component\Yaml\Yaml::PARSE_CUSTOM_TAGS);"'` → 0.
   - `bash $S/verificar.sh aislar-backoffice-de-api 1 'test "$(git diff --name-only 6ea5f7e | LC_ALL=C sort | tr "\n" " ")" = "README-despliegue.md docker-compose.endurecido.yml tests/Feature/BackofficeAisladoDeLaApiTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Feature/EgresoDeCorreoTest.php tests/Feature/EgresoDePagosEnElComposeTest.php tools/dev/punta-a-punta/compose.prueba.yml "'` → 0.

Commit: `git -c core.fsmonitor=false commit --only -m "compose: el backoffice deja de compartir redes con la api (net-data-admin y net-egress-admin) y solo confía en la subred fija de net-private-admin, porque una api comprometida podía llegar a backoffice:8000 y falsear X-Forwarded-For con una IP de la VPN" -- README-despliegue.md docker-compose.endurecido.yml tests/Feature/BackofficeAisladoDeLaApiTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Feature/EgresoDeCorreoTest.php tests/Feature/EgresoDePagosEnElComposeTest.php tools/dev/punta-a-punta/compose.prueba.yml`

## Verificación final (local)

- `bash $S/verificar.sh aislar-backoffice-de-api final 'test -z "$(git status --short -- . ":!.superpowers" ":!vendor" ":!.env")" && test "$(git rev-list --count 6ea5f7e..HEAD)" = 1 && test "$(git rev-list --count --merges 6ea5f7e..HEAD)" = 0'`
- `bash $S/verificar.sh aislar-backoffice-de-api final 'red-team-fuzzer .'`
- `bash $S/verificar.sh aislar-backoffice-de-api final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh aislar-backoffice-de-api final '~/bin/carga-segura aislar-backoffice-de-api-final -- php -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/BackofficeAisladoDeLaApiTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Feature/EgresoDeCorreoTest.php tests/Feature/EgresoDePagosEnElComposeTest.php tests/Feature/PruebaPuntaAPuntaComposeTest.php tests/Unit/PuntaAPuntaLibTest.php tests/Feature/DocumentacionDelEgresoDePagosTest.php tests/Feature/CorreoEnElComposeTest.php tests/Feature/GatewayDeCalifyEnElComposeTest.php tests/Feature/Calify/RolDeAplicacionEnComposeTest.php tests/Feature/ContratoV2EnElDespliegueTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Feature/Calify/DeploymentArtifactTest.php'` → 0.

PHPStan nivel 8 y la suite completa van en la CI del PR (no hay código de `app/` nuevo).

## Final remoto (solo el arquitecto)

Tras empujar `bugfix/aislar-backoffice-de-api` y abrir el PR contra `develop` en `Hefesto-spa/calify-fit-api`:

- `bash $S/ci-github.sh …` sobre el commit publicado (skill, «Suites en GitHub»), con la evidencia en `verificacion.txt`:
  `gh pr checks <PR> -R Hefesto-spa/calify-fit-api --watch`, `headRefOid` = `git rev-parse HEAD`, todos los buckets
  `pass|skipping`, y en el log del job Pest los 6 casos de `BackofficeAisladoDeLaApiTest` como `✓` (sin skip).

### Criterio de aceptación post-despliegue (arquitecto, no el constructor)

Tras desplegar en la isla calify (como `isla-calify`, desde `~/repo`, con el compose de la isla):
1. `docker network inspect calify_net-private-admin --format '{{(index .IPAM.Config 0).Subnet}}'` → `172.30.77.64/28`
   (si Compose no recreó la red por el cambio de ipam, hace falta `docker compose … down` sin `-v` y volver a desplegar:
   corte breve, avisar antes).
2. Desde la api: `docker compose --env-file ~/config/app.env -f docker-compose.endurecido.yml exec api curl -s -o /dev/null -w '%{http_code}' -m 5 -H 'X-Forwarded-For: 10.77.0.14' http://backoffice:8000/admin` → `000` (no resuelve ni conecta).
3. Desde la VPN: `curl -s -o /dev/null -w '%{http_code}' https://admin-calify.hefesto-studio.cl/admin` → `200` o `302`.
   Un 403 aquí es la frontera fallando cerrado (revisar que el par del backoffice sea .65, puerta de net-private-admin).
4. El correo del backoffice (p. ej. restablecer contraseña) sale por `net-egress-admin`.

## Fuera de alcance

- Despliegue en Contabo e infra-contabo (`TRUSTED_PROXIES`/`ISLA_SUBRED` del app.env siguen; el compose ya no los usa
  para el backoffice). El scaffold (carril de dev-da). El cotizador (plan propio).
- Riesgo residual que este carril NO cierra (avisar a César): api y backoffice comparten credenciales de base y Redis y
  `APP_KEY`; una api comprometida aún puede tocar datos o sesiones en Redis. Lo que se cierra es el camino HTTP a
  `backoffice:8000` con `X-Forwarded-For` falso. Otros procesos del host que abran el puerto publicado siguen llegando
  por la puerta de enlace de net-private-admin (lo acota el cortafuegos del host, como hoy).
- Docker no. Push, PR y final remoto: los hace el arquitecto. `CARGA_MAX` no se toca.

## Sellado
Sellado con crítica externa: /home/cesar/ai-worktrees/calify-fit-api-aislar-backoffice/.superpowers/minimax/aislar-backoffice-de-api/critica-otra-casa.md
(agy cuenta 1 directo, 2026-12-06, sobre esta versión del plan: SIN OBJECIONES DE FONDO; las de forma no son
bloqueantes y el constructor NO las aplica por su cuenta). Regla temporal de César vía dev-8e (6-dic).

PLAN_LISTO
