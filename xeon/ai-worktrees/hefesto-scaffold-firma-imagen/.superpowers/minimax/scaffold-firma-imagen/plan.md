# Plan `scaffold-firma-imagen`: el CI del proyecto generado publica su imagen en GHCR, firmada por digest y con SBOM atestado

Repo: hefesto-scaffold · worktree `/home/cesar/ai-worktrees/hefesto-scaffold-firma-imagen` · rama
`feature/scaffold-firma-imagen` (desde `develop`, HEAD `a62d497`). Spec: §4.5 de
`/home/cesar/ai-worktrees/infra-contabo-desplegar/docs/superpowers/specs/2026-11-28-hefesto-desplegar-design.md`.

## Diagnóstico

Verificado en el worktree, archivo:línea:

- **Cómo llegan los workflows al proyecto generado.** El preset base copia el árbol entero del scaffold
  (`presets/completo/Preset.php:41`, `CopiarArbol` con `Exclusiones::delArbolBase()`), así que todo
  `.github/workflows/*.yml` de la raíz viaja salvo los excluidos en `generador/Operaciones/Exclusiones.php:117-153`
  (generador, core-rs, core-wasm, gateway-go, data-py, integracion-nucleo, contratos-node, base-images,
  gateway-imagen). Un workflow nuevo en la raíz viaja sin tocar `Exclusiones`.
- **Patrón de «solo en el proyecto generado».** `desplegar.yml:53` y `migrar.yml:43` llevan la guarda
  `github.repository == 'plantilla/sin-generar'` (nunca verdadera en el scaffold) y el preset la reemplaza por
  `{repoGithub}` en `presets/completo/Preset.php:83` (`ReemplazarTexto` con lista explícita de archivos). Ese
  `ReemplazarTexto` falla si un archivo de la lista no existe en el destino (`generador/Operaciones/ReemplazarTexto.php:91-96`)
  y `verificar()` falla si el marcador queda (`ReemplazarTexto.php:52-65`). El workflow nuevo usa la misma guarda y se
  suma a esa lista: así la identidad del certificado es la del repo del cliente y el scaffold nunca publica.
- **Qué firma hoy el CI.** `supply-chain.yml:92-136` firma con `cosign sign-blob` un tar.gz de `git archive`, solo en
  `main`; la atestación (`supply-chain.yml:68-90`, `actions/attest`) solo corre en repos públicos (`:71`). Ningún
  workflow que viaja construye ni publica la imagen de la app: `desplegar.yml:93-97` la construye dentro de la isla
  con `docker compose build`. Los únicos que publican y firman por digest son `base-images.yml:57-125` y
  `gateway-imagen.yml:47-118`, y ninguno viaja (`Exclusiones.php:145,153`). **`gateway-imagen.yml` es la plantilla a
  seguir** (buildx `--push --metadata-file`, digest validado con regex, `cosign sign` + `cosign verify` por digest,
  valores por `env`, nunca `${{ }}` en `run:`).
- **SBOM.** `supply-chain.yml:52-59` ya usa `anchore/sbom-action@66cbf4bc…` (v0.24.3). Comprobé el `action.yml` en
  ese SHA: acepta `image`, `registry-username`, `registry-password`, `format`, `output-file`, `upload-artifact`,
  `upload-release-assets`. Se reusa con `image:` = la referencia por digest recién publicada.
- **Atestación.** `ImagenesBaseTest.php:167-177` e `ImagenDelGatewayTest.php:142-145` prohíben `actions/attest`
  porque GitHub no la ofrece en repos privados de una cuenta de usuario. `cosign attest --type cyclonedx` no tiene ese
  límite: la atestación queda en GHCR junto a la imagen. Es la que pide la spec.
- **Token de composer en el build.** `Dockerfile:61-73` lee el secreto de BuildKit `composer_auth`
  (`required=false`), como token crudo o como `auth.json`. `ci.yml:120-126` toma `secrets.COMPOSER_GH_TOKEN`. En el
  workflow nuevo entra con `--secret "id=composer_auth,env=COMPOSER_GH_TOKEN"`: nunca en argv, ARG ni ENV.
- **Candados que ya existen y que hay que respetar.**
  - `tests/Generador/CiDelNucleoTest.php:13` (`WORKFLOWS_HOSPEDADOS`) y `:91-104`: un workflow de la raíz que no esté
    clasificado rompe la suite. Hay que sumar `'imagen'`, y su job debe usar exactamente `RUNS_ON_CONMUTABLE` (`:26`).
  - `tests/Generador/Nucleo/PresetsRealesTest.php:103-132` aplica el `ReemplazarTexto` real sobre un destino con
    solo `desplegar.yml` y `migrar.yml`. Al sumar `imagen.yml` a la lista, ese test falla con
    `No existe .github/workflows/imagen.yml en el destino.` (lo reproduje). Hay que copiar también `imagen.yml`.
  - `tests/Generador/LosTestsDelGeneradorNoViajanTest.php:130-146`: un test de `tests/Feature` solo puede nombrar
    workflows que viajan. `imagen.yml` viaja: su candado de forma va en `tests/Feature`; lo que necesita `presets/`,
    `generador/` o `base-images.yml` va en `tests/Generador`.
  - `tools/security/check-workflow-policy.sh:17-50`: permisos explícitos, acciones por SHA de 40, sin
    `pull_request_target`.
- **Acciones y SHA (todas ya fijadas en el repo, no se agrega ninguna nueva):** `actions/checkout@3d3c42e5…` (v7.0.1),
  `docker/setup-buildx-action@f87e5991…` (v4.4.1), `docker/login-action@8aa5831f…` (v4.8.0),
  `sigstore/cosign-installer@756fe2d2…` (v4.1.3, `cosign-release: v3.1.3`), `anchore/sbom-action@66cbf4bc…` (v0.24.3).
- **actionlint.** Instalado (1.7.7, `~/.local/bin/actionlint`), lee `.github/actionlint.yaml` (etiqueta `xeon-ci`).
  El repo no lo corre en CI y la línea base tiene avisos en `ci.yml`, así que se verifica solo `imagen.yml`. Mi primer
  borrador falló con SC2054 (`--secret id=…,env=…` sin comillas dentro de un arreglo de bash): el YAML de la Tarea 1
  ya trae la corrección y pasa `actionlint` con salida 0.
- **Ensayo hecho.** Probé el workflow y los tres tests en una copia del worktree en el scratchpad (no en el worktree).
  Rojo: los 11 tests de Feature fallan con `falta …/imagen.yml`. Verde: 103 pasan en
  `WorkflowDeImagenFirmadaTest`, `ImagenFirmadaDelProyectoTest`, `CiDelNucleoTest`, `PresetsRealesTest`,
  `WorkflowDeDespliegueTest` y `LosTestsDelGeneradorNoViajanTest`. Los «warnings» de Pest ya estaban en la línea base.
  También pasaron `actionlint`, `check-workflow-policy.sh`, `pint --test` y PHPStan sobre `presets/completo/Preset.php`.

Contradicciones con la spec, con su salida (no se arreglan en este carril):

1. **La isla todavía no baja la imagen de GHCR.** `docker-compose.endurecido.yml:42-43` y `docker-compose.prod.yml:31-32`
   declaran `image: ${ISLA_SLUG}-app:${APP_REVISION}` con `build:`, e `isla-desplegar` hace
   `pull --ignore-buildable` (`infra-contabo-desplegar-firma-canales/roles/islas/files/isla-desplegar:122`), así que
   salta la app. **Salida:** el carril `desplegar-firma-canales` (o `desplegar-comando`) baja
   `ghcr.io/<cuenta>/<repo>@<digest>` después del `cosign verify` y le pone la etiqueta local `${ISLA_SLUG}-app:<sha>`
   que el compose ya espera (`docker pull` + `docker tag`). Así no hay que tocar los compose del scaffold. Este carril
   solo publica y firma.
2. **«Adelantado con CI verde estricto».** `ci.yml:8-9` corre en push solo a `main`; en `develop` el CI verde viene
   de los checks del PR (`ci.yml:10-11`). Una imagen firmada de `develop` prueba el origen (repo y rama), no que el CI
   pasó. **Salida:** el merge gate de develop (protección de rama) es la garantía; si se quiere atarlo a la imagen,
   que el timer de canales consulte el estado del commit antes de abrir el PR. Queda fuera de este carril.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón? **No.** Es un workflow YAML declarativo, una entrada más en una lista existente del
preset y candados de test. No hay tres o más variantes de comportamiento que intercambiar ni jerarquía que abstraer.
Los dos workflows que ya publican y firman (`base-images.yml`, `gateway-imagen.yml`) se copiaron a propósito sin
reutilizable: aquí además está prohibido, porque la identidad del certificado tiene que ser la del repo del cliente.

## Tarea 1: workflow `imagen.yml` (publicar, SBOM, firmar, atestar, verificar) y su candado

**Archivos**
- Crear `/home/cesar/ai-worktrees/hefesto-scaffold-firma-imagen/.github/workflows/imagen.yml`.
- Crear `/home/cesar/ai-worktrees/hefesto-scaffold-firma-imagen/tests/Feature/WorkflowDeImagenFirmadaTest.php`.
- Modificar `/home/cesar/ai-worktrees/hefesto-scaffold-firma-imagen/tests/Generador/CiDelNucleoTest.php:13`:
  agregar `'imagen'` a `WORKFLOWS_HOSPEDADOS`, en orden alfabético (entre `'generador'` y `'integracion-nucleo'`):

```php
const WORKFLOWS_HOSPEDADOS = ['base-images', 'ci', 'contratos-node', 'core-rs', 'core-wasm', 'data-py', 'esquemas-ui', 'gateway-go', 'gateway-imagen', 'generador', 'imagen', 'integracion-nucleo', 'motor-declarativo', 'preview', 'supply-chain'];
```

**Contratos que expone a otros carriles** (los consume `desplegar-firma-canales`):
- Imagen: `ghcr.io/<cuenta>/<repo>` en minúsculas (`${GITHUB_REPOSITORY,,}`), plataforma `linux/amd64`.
- Etiquetas: `<sha de 40>` (inmutable, la que recibe `isla-desplegar <etiqueta>`) y la del canal, móvil:
  `estable` (push a `main`) o `adelantado` (push a `develop`). Nunca `latest`.
- Firma: `cosign sign` keyless sobre `<imagen>@sha256:<digest>`.
- Atestación: `cosign attest --type cyclonedx` con el SBOM CycloneDX JSON de la imagen publicada.
- Identidad del certificado: `https://github.com/<cuenta>/<repo>/.github/workflows/imagen.yml@refs/heads/main` o
  `…@refs/heads/develop`. Emisor: `https://token.actions.githubusercontent.com`. Regex para la isla:
  `^https://github\.com/<cuenta>/<repo>/\.github/workflows/imagen\.yml@refs/heads/(main|develop)$`.
- Firma y atestación en el formato de cosign 3.x (instalador `v3.1.3`): quien verifica usa cosign 3.x.
- Salidas del job `publicar`: `digest`, `referencia` (`<imagen>:<sha>@<digest>`) y `canal`.

**Test (rojo primero), completo:** `tests/Feature/WorkflowDeImagenFirmadaTest.php`

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/**
 * La imagen que despliega la isla (infra-contabo, `isla-desplegar`) sale de este
 * workflow: publicada en ghcr.io, firmada POR DIGEST con Cosign sin llaves y con
 * el SBOM CycloneDX adjunto como atestación. La isla verifica la identidad del
 * certificado (este archivo, en este repositorio, en main o develop) y sin firma
 * válida no despliega. Este candado viaja con el proyecto generado: falla si
 * alguien abre la publicación a un PR, amplía permisos, firma por etiqueta en vez
 * de digest, suelta la atestación o interpola expresiones en un `run:`.
 */
const IMAGEN_FIRMADA_WORKFLOW = '.github/workflows/imagen.yml';

/** @return array<mixed> */
function imagenFirmadaWorkflow(): array
{
    $ruta = base_path(IMAGEN_FIRMADA_WORKFLOW);
    expect(is_file($ruta))->toBeTrue("falta {$ruta}");
    $workflow = Yaml::parseFile($ruta);
    expect($workflow)->toBeArray()->toHaveKey('jobs');

    return $workflow;
}

/** @return list<array<mixed>> */
function imagenFirmadaPasos(): array
{
    $jobs = imagenFirmadaWorkflow()['jobs'];
    expect(array_keys($jobs))->toBe(['publicar']);

    return array_values($jobs['publicar']['steps'] ?? []);
}

/** @return array<mixed> el único paso cuyo nombre es $nombre */
function imagenFirmadaPaso(string $nombre): array
{
    $pasos = array_values(array_filter(imagenFirmadaPasos(), fn (array $p): bool => ($p['name'] ?? null) === $nombre));
    expect($pasos)->toHaveCount(1, "falta el paso «{$nombre}» (o está repetido)");

    return $pasos[0];
}

it('publica en push a main y a develop o a mano, nunca desde un PR ni por calendario', function (): void {
    $workflow = imagenFirmadaWorkflow();
    // Según el analizador, `on:` llega como la cadena «on» o como booleano true.
    $on = $workflow['on'] ?? $workflow[1] ?? $workflow[true] ?? null;

    expect($on)->toBeArray()
        ->and(array_keys($on))->toBe(['push', 'workflow_dispatch'])
        ->and($on['push']['branches'])->toBe(['main', 'develop']);
});

it('solo lee por defecto y el job pide exactamente lo que necesita para publicar y firmar', function (): void {
    $workflow = imagenFirmadaWorkflow();
    $publicar = $workflow['jobs']['publicar'];

    expect($workflow['permissions'] ?? null)->toBe(['contents' => 'read'])
        ->and($publicar['permissions'] ?? null)->toBe([
            'contents' => 'read',
            'packages' => 'write',
            'id-token' => 'write',
        ])
        ->and($publicar['timeout-minutes'] ?? null)->toBeInt()
        ->and($workflow['concurrency']['cancel-in-progress'] ?? null)->toBeFalse();
});

it('corre solo en el repositorio dueño y solo desde main o develop', function (): void {
    // En el scaffold el repositorio es el marcador `plantilla/sin-generar` (nunca
    // verdadero); el generador lo cambia por el `<cuenta>/<slug>` del proyecto.
    // Igualdad, nunca `!=`: «todos menos uno» deja publicar y firmar a cualquier fork.
    $condicion = (string) (imagenFirmadaWorkflow()['jobs']['publicar']['if'] ?? '');

    expect(preg_match("#^github\\.repository == '[A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+' && \\(github\\.ref == 'refs/heads/main' \\|\\| github\\.ref == 'refs/heads/develop'\\)$#", $condicion))
        ->toBe(1, "condición del job: {$condicion}");
});

it('publica con buildx, por SHA y por canal, nunca latest, y exige un digest sha256', function (): void {
    $paso = imagenFirmadaPaso('Publicar la imagen');
    $run = (string) $paso['run'];

    expect($paso['id'] ?? null)->toBe('publicar')
        ->and($run)->toContain('refs/heads/main) CANAL=estable ;;')
        ->and($run)->toContain('refs/heads/develop) CANAL=adelantado ;;')
        ->and($run)->toContain('NOMBRE="ghcr.io/${GITHUB_REPOSITORY,,}"')
        ->and($run)->toContain('docker buildx build --push --platform linux/amd64')
        ->and($run)->toContain('--tag "${NOMBRE}:${GITHUB_SHA}"')
        ->and($run)->toContain('--tag "${NOMBRE}:${CANAL}"')
        ->and($run)->toContain('--metadata-file "$RUNNER_TEMP/metadata.json"')
        ->and($run)->toContain('[[ "$DIGEST" =~ ^sha256:[a-f0-9]{64}$ ]]')
        ->and($run)->toContain('echo "referencia=${NOMBRE}:${GITHUB_SHA}@${DIGEST}"')
        ->and($run)->not->toContain(':latest');

    expect(imagenFirmadaWorkflow()['jobs']['publicar']['outputs'] ?? null)->toBe([
        'digest' => '${{ steps.publicar.outputs.digest }}',
        'referencia' => '${{ steps.publicar.outputs.referencia }}',
        'canal' => '${{ steps.publicar.outputs.canal }}',
    ]);
});

it('el token de composer entra como secreto de BuildKit desde el entorno, nunca en argv ni como build-arg', function (): void {
    $paso = imagenFirmadaPaso('Publicar la imagen');
    $run = (string) $paso['run'];

    expect($paso['env']['COMPOSER_GH_TOKEN'] ?? null)->toBe('${{ secrets.COMPOSER_GH_TOKEN }}')
        ->and($run)->toContain('--secret "id=composer_auth,env=COMPOSER_GH_TOKEN"')
        ->and(preg_match('/--build-arg[^\n]*(TOKEN|COMPOSER)/i', $run))->toBe(0, 'el token no va como build-arg: queda en el historial de la imagen')
        // La única mención del valor es la prueba de que no está vacío.
        ->and(substr_count($run, '$COMPOSER_GH_TOKEN'))->toBe(1);
});

it('genera el SBOM CycloneDX de la imagen publicada, por digest', function (): void {
    $paso = imagenFirmadaPaso('Generar el SBOM CycloneDX de la imagen publicada');

    expect((string) ($paso['uses'] ?? ''))->toStartWith('anchore/sbom-action@')
        ->and($paso['with'] ?? null)->toMatchArray([
            'image' => '${{ steps.publicar.outputs.nombre }}@${{ steps.publicar.outputs.digest }}',
            'format' => 'cyclonedx-json',
            'output-file' => '${{ runner.temp }}/sbom.cdx.json',
            'upload-artifact' => false,
            'upload-release-assets' => false,
        ]);
});

it('firma por digest, adjunta el SBOM como atestación cyclonedx y verifica las dos con la identidad de este workflow', function (): void {
    $porDigest = '${{ steps.publicar.outputs.nombre }}@${{ steps.publicar.outputs.digest }}';
    $firmar = imagenFirmadaPaso('Firmar por digest con Cosign sin llaves');
    $atestar = imagenFirmadaPaso('Adjuntar el SBOM como atestación');
    $verificar = imagenFirmadaPaso('Verificar la firma y la atestación recién creadas');

    foreach ([$firmar, $atestar, $verificar] as $paso) {
        expect($paso['env']['REFERENCIA'] ?? null)->toBe($porDigest, 'paso «'.$paso['name'].'»: la referencia tiene que ser por digest, no por etiqueta');
    }

    expect((string) $firmar['run'])->toContain('cosign sign --yes "$REFERENCIA"')
        ->and((string) $atestar['run'])->toContain('cosign attest --yes --type cyclonedx --predicate "$RUNNER_TEMP/sbom.cdx.json" "$REFERENCIA"');

    $verifica = (string) $verificar['run'];
    expect($verifica)->toContain('IDENTIDAD="${GITHUB_SERVER_URL}/${GITHUB_REPOSITORY}/.github/workflows/imagen.yml@${GITHUB_REF}"')
        ->and($verifica)->toContain('cosign verify "$REFERENCIA"')
        ->and($verifica)->toContain('cosign verify-attestation "$REFERENCIA" --type cyclonedx')
        ->and(substr_count($verifica, '--certificate-identity "$IDENTIDAD"'))->toBe(2)
        ->and(substr_count($verifica, '--certificate-oidc-issuer https://token.actions.githubusercontent.com'))->toBe(2);
});

it('los pasos van en orden: publicar, SBOM, firmar, atestar, verificar y resumir', function (): void {
    $nombres = array_map(fn (array $p): string => (string) ($p['name'] ?? ''), imagenFirmadaPasos());
    $orden = [
        'Publicar la imagen',
        'Generar el SBOM CycloneDX de la imagen publicada',
        'Firmar por digest con Cosign sin llaves',
        'Adjuntar el SBOM como atestación',
        'Verificar la firma y la atestación recién creadas',
        'Resumen con la referencia por digest',
    ];

    $posiciones = array_map(fn (string $n): int|false => array_search($n, $nombres, true), $orden);
    expect($posiciones)->not->toContain(false);
    $ordenadas = $posiciones;
    sort($ordenadas);
    expect($posiciones)->toBe($ordenadas);
});

it('no usa la atestación de GitHub: no existe en repos privados de una cuenta de usuario', function (): void {
    $texto = (string) file_get_contents(base_path(IMAGEN_FIRMADA_WORKFLOW));

    expect($texto)->not->toContain('actions/attest')
        ->and($texto)->not->toContain('attestations: write');
});

it('ningún run interpola expresiones y toda acción va fijada por SHA', function (): void {
    foreach (imagenFirmadaPasos() as $paso) {
        expect(str_contains((string) ($paso['run'] ?? ''), '${{'))
            ->toBeFalse('paso «'.($paso['name'] ?? '?').'»: ${{ }} dentro de run (los valores entran por env)');
        if (isset($paso['uses'])) {
            expect((string) $paso['uses'])->toMatch('/^[A-Za-z0-9_.-]+\/[A-Za-z0-9_.-]+@[0-9a-f]{40}$/', "acción sin SHA inmutable: {$paso['uses']}");
        }
    }
});

it('el checkout no deja credenciales en el árbol que se construye', function (): void {
    $checkout = array_values(array_filter(imagenFirmadaPasos(), fn (array $p): bool => str_starts_with((string) ($p['uses'] ?? ''), 'actions/checkout@')));

    expect($checkout)->toHaveCount(1)
        ->and($checkout[0]['with']['persist-credentials'] ?? null)->toBeFalse();
});
```

**Implementación, completa:** `.github/workflows/imagen.yml` (copiar tal cual; los comentarios no pueden contener
el texto `actions/attest` ni `attestations: write`, porque el test los busca en el archivo entero).

```yaml
name: Imagen firmada

# Publica la imagen de la app en ghcr.io, la firma POR DIGEST con Cosign sin
# llaves y le adjunta el SBOM CycloneDX como atestación (`cosign attest`). Vive
# en el repositorio del proyecto, no en un workflow reutilizable: la identidad
# del certificado es este archivo en ESTE repositorio y en su rama, que es lo
# que `isla-desplegar` (infra-contabo) verifica antes de bajar la imagen:
#   https://github.com/<cuenta>/<repo>/.github/workflows/imagen.yml@refs/heads/main     → canal estable
#   https://github.com/<cuenta>/<repo>/.github/workflows/imagen.yml@refs/heads/develop  → canal adelantado
# Etiquetas: el SHA del commit (inmutable, la que despliega la isla) y la del
# canal (`estable` o `adelantado`, móvil, la que mira el timer de canales).
# Nunca `latest`. La atestación vive en el registro, junto a la imagen: no es la
# atestación de GitHub, que no existe en repos privados de una cuenta de usuario.
#
# El scaffold no publica imagen: `plantilla/sin-generar` no es ningún
# repositorio, así que aquí la condición es siempre falsa. El generador la
# reemplaza por `<cuenta>/<slug>` del proyecto (preset completo).
on:
  push:
    branches: [main, develop]
    paths-ignore:
      - 'docs/**'
      - '**.md'
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: imagen-${{ github.ref }}
  # Una publicación nunca se corta a medias: quedaría una imagen sin firma.
  cancel-in-progress: false

jobs:
  publicar:
    name: Publicar, firmar y atestar la imagen
    if: github.repository == 'plantilla/sin-generar' && (github.ref == 'refs/heads/main' || github.ref == 'refs/heads/develop')
    # Sin la variable RUNNER_CI corre en GitHub. Con RUNNER_CI=xeon (cuota de GitHub agotada) va a
    # una VM efímera del Xeon, con internet y sin LAN. Las PR desde forks van SIEMPRE a GitHub.
    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
    timeout-minutes: 45
    permissions:
      contents: read
      packages: write
      id-token: write
    outputs:
      digest: ${{ steps.publicar.outputs.digest }}
      referencia: ${{ steps.publicar.outputs.referencia }}
      canal: ${{ steps.publicar.outputs.canal }}
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Preparar Buildx
        uses: docker/setup-buildx-action@f87e5991a6d7451dcb8d9637bfbc97413f497069 # v4.4.1

      - name: Iniciar sesión en ghcr.io
        uses: docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550 # v4.8.0
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Instalar Cosign
        uses: sigstore/cosign-installer@756fe2d284c7292c4e9b62c8a28f1e5629c59532 # v4.1.3
        with:
          cosign-release: v3.1.3

      # El token de los paquetes privados hefesto/* entra como secreto de
      # BuildKit leído del entorno (`env=`): nunca en argv, ARG ni ENV.
      - name: Publicar la imagen
        id: publicar
        env:
          COMPOSER_GH_TOKEN: ${{ secrets.COMPOSER_GH_TOKEN }}
        run: |
          set -euo pipefail
          case "$GITHUB_REF" in
            refs/heads/main) CANAL=estable ;;
            refs/heads/develop) CANAL=adelantado ;;
            *) echo "::error::$GITHUB_REF no publica imagen: solo main y develop."; exit 1 ;;
          esac
          NOMBRE="ghcr.io/${GITHUB_REPOSITORY,,}"
          secreto=()
          if [ -n "$COMPOSER_GH_TOKEN" ]; then
            secreto=(--secret "id=composer_auth,env=COMPOSER_GH_TOKEN")
          else
            echo "::notice::Sin COMPOSER_GH_TOKEN: se usarán paquetes públicos."
          fi
          docker buildx build --push --platform linux/amd64 \
            "${secreto[@]}" \
            --label "org.opencontainers.image.source=${GITHUB_SERVER_URL}/${GITHUB_REPOSITORY}" \
            --label "org.opencontainers.image.revision=${GITHUB_SHA}" \
            --tag "${NOMBRE}:${GITHUB_SHA}" \
            --tag "${NOMBRE}:${CANAL}" \
            --metadata-file "$RUNNER_TEMP/metadata.json" \
            .
          DIGEST="$(jq -r '."containerimage.digest"' "$RUNNER_TEMP/metadata.json")"
          [[ "$DIGEST" =~ ^sha256:[a-f0-9]{64}$ ]]
          {
            echo "nombre=$NOMBRE"
            echo "digest=$DIGEST"
            echo "canal=$CANAL"
            echo "referencia=${NOMBRE}:${GITHUB_SHA}@${DIGEST}"
          } >> "$GITHUB_OUTPUT"

      - name: Generar el SBOM CycloneDX de la imagen publicada
        uses: anchore/sbom-action@66cbf4bc1f1c0d2edc94016e65bc221b6bb0ad6c # v0.24.3
        with:
          image: ${{ steps.publicar.outputs.nombre }}@${{ steps.publicar.outputs.digest }}
          registry-username: ${{ github.actor }}
          registry-password: ${{ secrets.GITHUB_TOKEN }}
          format: cyclonedx-json
          output-file: ${{ runner.temp }}/sbom.cdx.json
          upload-artifact: false
          upload-release-assets: false

      - name: Firmar por digest con Cosign sin llaves
        env:
          REFERENCIA: ${{ steps.publicar.outputs.nombre }}@${{ steps.publicar.outputs.digest }}
        run: |
          set -euo pipefail
          cosign sign --yes "$REFERENCIA"

      - name: Adjuntar el SBOM como atestación
        env:
          REFERENCIA: ${{ steps.publicar.outputs.nombre }}@${{ steps.publicar.outputs.digest }}
        run: |
          set -euo pipefail
          cosign attest --yes --type cyclonedx --predicate "$RUNNER_TEMP/sbom.cdx.json" "$REFERENCIA"

      - name: Verificar la firma y la atestación recién creadas
        env:
          REFERENCIA: ${{ steps.publicar.outputs.nombre }}@${{ steps.publicar.outputs.digest }}
        run: |
          set -euo pipefail
          IDENTIDAD="${GITHUB_SERVER_URL}/${GITHUB_REPOSITORY}/.github/workflows/imagen.yml@${GITHUB_REF}"
          cosign verify "$REFERENCIA" \
            --certificate-identity "$IDENTIDAD" \
            --certificate-oidc-issuer https://token.actions.githubusercontent.com > /dev/null
          cosign verify-attestation "$REFERENCIA" --type cyclonedx \
            --certificate-identity "$IDENTIDAD" \
            --certificate-oidc-issuer https://token.actions.githubusercontent.com > /dev/null

      - name: Resumen con la referencia por digest
        env:
          REFERENCIA: ${{ steps.publicar.outputs.referencia }}
          CANAL: ${{ steps.publicar.outputs.canal }}
        run: |
          {
            echo "### Imagen firmada (canal ${CANAL})"
            echo
            echo '```'
            echo "$REFERENCIA"
            echo '```'
          } >> "$GITHUB_STEP_SUMMARY"
```

**Verificación**

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
# Rojo: test escrito, workflow todavía sin crear
bash $S/verificar.sh scaffold-firma-imagen 1 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Feature/WorkflowDeImagenFirmadaTest.php'
# Verde
bash $S/verificar.sh scaffold-firma-imagen 1 'php -d memory_limit=1G vendor/bin/pest tests/Feature/WorkflowDeImagenFirmadaTest.php tests/Generador/CiDelNucleoTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Generador/LosTestsDelGeneradorNoViajanTest.php'
bash $S/verificar.sh scaffold-firma-imagen 1 'actionlint .github/workflows/imagen.yml'
bash $S/verificar.sh scaffold-firma-imagen 1 'tools/security/check-workflow-policy.sh'
```

Salida esperada: el rojo falla con `falta /home/cesar/ai-worktrees/hefesto-scaffold-firma-imagen/.github/workflows/imagen.yml`
en los 11 tests. El verde da `Tests:` sin `failed` (los `warnings` ya estaban en la línea base). `actionlint` sale
0 sin salida. La política imprime `Política de workflows OK: …`.

**Criterios de aceptación**
- Los 11 tests de `WorkflowDeImagenFirmadaTest` en verde; `CiDelNucleoTest` en verde con `'imagen'` clasificado.
- `actionlint .github/workflows/imagen.yml` sale 0 (incluye shellcheck de los `run:`).
- Ninguna acción nueva: solo las cinco de arriba con los SHA citados.
- Commit: `git commit --only -- .github/workflows/imagen.yml tests/Feature/WorkflowDeImagenFirmadaTest.php tests/Generador/CiDelNucleoTest.php -m "ci: el proyecto generado publica su imagen en GHCR firmada por digest y con SBOM atestado"`.

## Tarea 2: el preset `completo` pone el repositorio del proyecto en la guarda de `imagen.yml`

**Archivos**
- Modificar `/home/cesar/ai-worktrees/hefesto-scaffold-firma-imagen/presets/completo/Preset.php:83` y su
  comentario (`:80-82`).
- Modificar `/home/cesar/ai-worktrees/hefesto-scaffold-firma-imagen/tests/Generador/Nucleo/PresetsRealesTest.php:123-124`.
- Crear `/home/cesar/ai-worktrees/hefesto-scaffold-firma-imagen/tests/Generador/ImagenFirmadaDelProyectoTest.php`.

**Contrato:** el proyecto generado `<cuenta>/<slug>` termina con
`if: github.repository == '<cuenta>/<slug>' && (github.ref == 'refs/heads/main' || github.ref == 'refs/heads/develop')`
en `imagen.yml`, sin el marcador `plantilla/sin-generar`. La cantidad y el orden de las operaciones del preset no
cambian (`PresetsRealesTest.php:71-87` sigue igual): solo crece la lista de archivos del `ReemplazarTexto` que ya existe.

**Test (rojo primero), completo:** `tests/Generador/ImagenFirmadaDelProyectoTest.php`

```php
<?php

declare(strict_types=1);

use Generador\Manifiesto\Entidad;
use Generador\Operaciones\Exclusiones;
use Generador\Operaciones\Proyecto;
use Generador\Operaciones\ReemplazarTexto;
use Generador\Registro\Registro;
use Symfony\Component\Filesystem\Filesystem;
use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

/**
 * Lado del GENERADOR del workflow `imagen.yml` (lo que no puede vivir en
 * tests/Feature porque necesita generador/, presets/ o workflows que no viajan):
 * que viaje al proyecto, que el preset `completo` le ponga el repositorio del
 * proyecto en la guarda, que use las mismas acciones fijadas que el resto del
 * scaffold y que pase actionlint.
 */
function imagenFirmadaProyecto(): Proyecto
{
    return new Proyecto(
        origen: base_path(),
        destino: sys_get_temp_dir().'/scaffold-imagen-firmada-'.bin2hex(random_bytes(4)),
        nombre: 'Prueba',
        slug: 'prueba',
        entidad: Entidad::Hefesto,
        puertoApp: 8901,
        puertoDb: 8902,
    );
}

it('imagen.yml viaja al proyecto generado', function (): void {
    expect(Exclusiones::delArbolBase()->dejaAfuera('.github/workflows/imagen.yml'))
        ->toBeFalse('sin este workflow el proyecto no publica la imagen firmada que la isla exige');
});

it('completo reemplaza la guarda del repositorio también en imagen.yml, y en el generado exige main o develop del propio repo', function (): void {
    $proyecto = imagenFirmadaProyecto();
    $operaciones = Registro::desdeDirectorio(base_path('presets'))->preset('completo')->operaciones($proyecto);
    $repos = array_values(array_filter(
        $operaciones,
        fn ($op) => $op instanceof ReemplazarTexto && str_contains($op->describir(), 'plantilla/sin-generar'),
    ));

    expect($repos)->toHaveCount(1)
        ->and($repos[0]->describir())->toContain('.github/workflows/imagen.yml');

    $guardaPlantilla = "github.repository == 'plantilla/sin-generar' && (github.ref == 'refs/heads/main' || github.ref == 'refs/heads/develop')";
    $guardaGenerada = "github.repository == 'buguenocesar92/prueba' && (github.ref == 'refs/heads/main' || github.ref == 'refs/heads/develop')";

    try {
        mkdir($proyecto->destino.'/.github/workflows', 0o755, true);
        foreach (['desplegar.yml', 'migrar.yml', 'imagen.yml'] as $archivo) {
            copy(base_path(".github/workflows/{$archivo}"), $proyecto->destino."/.github/workflows/{$archivo}");
        }
        expect(Yaml::parseFile($proyecto->destino.'/.github/workflows/imagen.yml')['jobs']['publicar']['if'] ?? null)->toBe($guardaPlantilla);

        $repos[0]->aplicar($proyecto);
        $repos[0]->verificar($proyecto);

        $generado = (string) file_get_contents($proyecto->destino.'/.github/workflows/imagen.yml');
        expect(Yaml::parse($generado)['jobs']['publicar']['if'] ?? null)->toBe($guardaGenerada)
            ->and(str_contains($generado, 'plantilla/sin-generar'))->toBeFalse('imagen.yml generado conserva el marcador');
    } finally {
        (new Filesystem)->remove($proyecto->destino);
    }
});

it('imagen.yml usa las mismas acciones y SHA que base-images.yml y supply-chain.yml', function (): void {
    $sha = [];
    foreach (['base-images.yml', 'supply-chain.yml'] as $referencia) {
        foreach (Yaml::parseFile(base_path(".github/workflows/{$referencia}"))['jobs'] as $definicion) {
            foreach ($definicion['steps'] ?? [] as $paso) {
                if (isset($paso['uses'])) {
                    [$accion, $ref] = explode('@', (string) $paso['uses'], 2);
                    $sha[$accion] = $ref;
                }
            }
        }
    }

    $usadas = [];
    foreach (Yaml::parseFile(base_path('.github/workflows/imagen.yml'))['jobs'] as $definicion) {
        foreach ($definicion['steps'] ?? [] as $paso) {
            if (! isset($paso['uses'])) {
                continue;
            }
            [$accion, $ref] = explode('@', (string) $paso['uses'], 2);
            expect(array_key_exists($accion, $sha))->toBeTrue("{$accion} no la usa base-images.yml ni supply-chain.yml: fíjala allí primero");
            expect($ref)->toBe($sha[$accion], "{$accion} con otro SHA que el resto del scaffold");
            $usadas[] = $accion;
        }
    }

    sort($usadas);
    expect($usadas)->toBe([
        'actions/checkout',
        'anchore/sbom-action',
        'docker/login-action',
        'docker/setup-buildx-action',
        'sigstore/cosign-installer',
    ]);
});

it('imagen.yml pasa actionlint (con shellcheck) usando la configuración del repo', function (): void {
    $proceso = new Process(['actionlint', '-config-file', '.github/actionlint.yaml', '.github/workflows/imagen.yml'], base_path());
    $proceso->setTimeout(120);
    $proceso->run();

    expect($proceso->getExitCode())->toBe(0, $proceso->getOutput().$proceso->getErrorOutput());
})->skip(fn (): bool => (new Process(['sh', '-c', 'command -v actionlint']))->run() !== 0, 'actionlint no está instalado en esta máquina');
```

**Implementación**

1. En `presets/completo/Preset.php`, reemplazar las líneas 80-83 por:

```php
            // La guarda de repositorio de los workflows que solo corren en el
            // proyecto: la plantilla trae `plantilla/sin-generar` (nunca verdadera
            // en el scaffold) y cada proyecto exige su propio `<cuenta>/<slug>`.
            // imagen.yml la necesita además para que la identidad de la firma
            // Cosign sea la del repositorio del cliente (spec desplegar, §4.5).
            new ReemplazarTexto(buscar: self::REPO_DE_LA_PLANTILLA, reemplazo: '{repoGithub}', archivos: ['.github/workflows/desplegar.yml', '.github/workflows/migrar.yml', '.github/workflows/imagen.yml']),
```

2. En `tests/Generador/Nucleo/PresetsRealesTest.php`, este test existente se rompe con el cambio
   (`No existe .github/workflows/imagen.yml en el destino.`). Reemplazar:

```php
        file_put_contents($proyecto->destino."/.github/workflows/{$archivo}", $origen);
    }
    $repos[0]->aplicar($proyecto);
```

por:

```php
        file_put_contents($proyecto->destino."/.github/workflows/{$archivo}", $origen);
    }
    // imagen.yml también lleva la guarda (con main o develop): su candado es tests/Generador/ImagenFirmadaDelProyectoTest.php.
    copy(base_path('.github/workflows/imagen.yml'), $proyecto->destino.'/.github/workflows/imagen.yml');
    $repos[0]->aplicar($proyecto);
```

**Verificación**

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
# Rojo: test escrito, preset todavía sin imagen.yml en la lista
bash $S/verificar.sh scaffold-firma-imagen 2 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ImagenFirmadaDelProyectoTest.php'
# Verde
bash $S/verificar.sh scaffold-firma-imagen 2 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ImagenFirmadaDelProyectoTest.php tests/Generador/Nucleo/PresetsRealesTest.php tests/Feature/WorkflowDeImagenFirmadaTest.php'
bash $S/verificar.sh scaffold-firma-imagen 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress presets/completo/Preset.php'
```

Salida esperada: el rojo falla solo en «completo reemplaza la guarda…», porque `describir()` no contiene
`.github/workflows/imagen.yml`. Los otros tres pasan, porque el workflow ya existe desde la Tarea 1. El verde da
`Tests:` sin `failed` y PHPStan da `[OK] No errors`.

**Criterios de aceptación**
- Los 4 tests nuevos y todo `PresetsRealesTest` en verde. En `PresetsRealesTest` se cambia solo lo indicado: el orden
  de operaciones y las demás aserciones quedan igual.
- `PHPStan` nivel 8 sin errores en el preset.
- Commit: `git commit --only -- presets/completo/Preset.php tests/Generador/Nucleo/PresetsRealesTest.php tests/Generador/ImagenFirmadaDelProyectoTest.php -m "generador: imagen.yml exige el repositorio del proyecto para que la firma lleve su identidad"`.

## Tarea 3: guía de verificación (contrato para la isla) y CHANGELOG

**Archivos**
- Modificar `/home/cesar/ai-worktrees/hefesto-scaffold-firma-imagen/docs/CI-CD-SUPPLY-CHAIN.md`: insertar la
  sección de abajo **inmediatamente antes** de la línea `## Verificación local` (hoy en la línea 63), dejando una
  línea en blanco antes y después.
- Modificar `/home/cesar/ai-worktrees/hefesto-scaffold-firma-imagen/CHANGELOG.md`: nueva entrada como primer
  `###` bajo `## Sin publicar` (línea 6).
- Modificar `/home/cesar/ai-worktrees/hefesto-scaffold-firma-imagen/tests/Generador/ImagenFirmadaDelProyectoTest.php`:
  agregar el test de abajo al final.

**Test (rojo primero), agregar al final de `tests/Generador/ImagenFirmadaDelProyectoTest.php`:**

```php

it('la guía de supply chain explica la imagen firmada, sus canales y cómo verificar firma y SBOM', function (): void {
    $guia = (string) file_get_contents(base_path('docs/CI-CD-SUPPLY-CHAIN.md'));
    $identidad = '^https://github\\.com/OWNER/REPO/\\.github/workflows/imagen\\.yml@refs/heads/(main|develop)$';

    expect($guia)->toContain('## Imagen firmada del proyecto (`imagen.yml`)')
        ->toContain('`estable` desde `main`')
        ->toContain('`adelantado` desde `develop`')
        ->toContain('cosign verify ghcr.io/OWNER/REPO@sha256:DIGEST')
        ->toContain('cosign verify-attestation ghcr.io/OWNER/REPO@sha256:DIGEST --type cyclonedx')
        ->toContain('COMPOSER_GH_TOKEN');
    expect(substr_count($guia, "--certificate-identity-regexp '{$identidad}'"))->toBe(2);
});
```

**Implementación: sección para `docs/CI-CD-SUPPLY-CHAIN.md` (literal)**

````markdown
## Imagen firmada del proyecto (`imagen.yml`)

Cada proyecto generado publica su imagen de la app en `ghcr.io/<cuenta>/<repo>` desde su **propio** workflow
`.github/workflows/imagen.yml` (no uno reutilizable), en cada push a `main` o `develop`:

- Etiquetas: el SHA del commit (inmutable, la que despliega la isla) y la del canal, móvil: `estable` desde `main`,
  `adelantado` desde `develop`. Nunca `latest`.
- La imagen se firma **por digest** con Cosign sin llaves (OIDC efímero de GitHub) y el SBOM CycloneDX de la imagen
  publicada queda adjunto como atestación (`cosign attest --type cyclonedx`) en el mismo registro. No usa la
  atestación de GitHub, que no existe en repos privados de una cuenta de usuario.
- La identidad del certificado es la del repositorio del cliente y su rama:
  `https://github.com/<cuenta>/<repo>/.github/workflows/imagen.yml@refs/heads/main` (o `develop`).
- En el scaffold no corre: la guarda trae el marcador `plantilla/sin-generar` y el generador la reemplaza por el
  `<cuenta>/<slug>` del proyecto.
- El token de los paquetes privados (`COMPOSER_GH_TOKEN`) entra como secreto de BuildKit leído del entorno, nunca en
  argv, `ARG` ni `ENV`.

Así se verifica antes de desplegar (lo hace `isla-desplegar` en infra-contabo; cosign 3.x):

```bash
cosign verify ghcr.io/OWNER/REPO@sha256:DIGEST \
  --certificate-identity-regexp '^https://github\.com/OWNER/REPO/\.github/workflows/imagen\.yml@refs/heads/(main|develop)$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com

cosign verify-attestation ghcr.io/OWNER/REPO@sha256:DIGEST --type cyclonedx \
  --certificate-identity-regexp '^https://github\.com/OWNER/REPO/\.github/workflows/imagen\.yml@refs/heads/(main|develop)$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

Para fijar un canal, se ancla la rama en la expresión: `refs/heads/main$` para `estable`, `refs/heads/develop$` para
`adelantado`. El digest de un canal sale de `docker buildx imagetools inspect ghcr.io/OWNER/REPO:estable`.
````

(El bloque exterior de cuatro acentos graves es solo para este plan: en el archivo van el encabezado, la lista y el
bloque ```` ```bash ```` tal cual.)

**Implementación: entrada de `CHANGELOG.md` (literal, primer `###` bajo `## Sin publicar`)**

```markdown
### Nuevo: el proyecto generado publica su imagen firmada en GHCR (`imagen.yml`)

- En cada push a `main` (canal `estable`) o `develop` (canal `adelantado`) el CI del propio repositorio construye la
  imagen, la publica en `ghcr.io/<cuenta>/<repo>` por SHA y por canal, la firma por digest con Cosign sin llaves y le
  adjunta el SBOM CycloneDX como atestación (`cosign attest --type cyclonedx`).
- La identidad del certificado es la del repositorio del cliente: el workflow no es reutilizable y el generador le
  pone `<cuenta>/<slug>` en la guarda. En el scaffold no corre.
- `isla-desplegar` (infra-contabo) verifica firma y atestación antes de desplegar; cómo, en `docs/CI-CD-SUPPLY-CHAIN.md`.
```

**Verificación**

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh scaffold-firma-imagen 3 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ImagenFirmadaDelProyectoTest.php --filter="la guía de supply chain"'
bash $S/verificar.sh scaffold-firma-imagen 3 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ImagenFirmadaDelProyectoTest.php'
```

Salida esperada: el rojo falla porque la guía no contiene `## Imagen firmada del proyecto (`imagen.yml`)`. El verde da
5 tests sin `failed`.

**Criterios de aceptación**
- La guía contiene la sección literal, con los dos comandos `cosign` y la regex exacta (dos veces).
- CHANGELOG con la entrada nueva arriba de las existentes.
- Commit: `git commit --only -- docs/CI-CD-SUPPLY-CHAIN.md CHANGELOG.md tests/Generador/ImagenFirmadaDelProyectoTest.php -m "docs: cómo verificar la imagen firmada y su SBOM antes de desplegar"`.

## Tarea 4: lint, análisis estático y escáneres

Sin código nuevo. Corre todo y corrige lo que salga en los archivos de este carril. Nada fuera de ellos.

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh scaffold-firma-imagen 4 'vendor/bin/pint --test tests/Feature/WorkflowDeImagenFirmadaTest.php tests/Generador/ImagenFirmadaDelProyectoTest.php tests/Generador/Nucleo/PresetsRealesTest.php tests/Generador/CiDelNucleoTest.php presets/completo/Preset.php'
bash $S/verificar.sh scaffold-firma-imagen 4 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $S/verificar.sh scaffold-firma-imagen 4 'php -d memory_limit=1G vendor/bin/pest tests/Feature/WorkflowDeImagenFirmadaTest.php tests/Generador/ImagenFirmadaDelProyectoTest.php tests/Generador/CiDelNucleoTest.php tests/Generador/Nucleo/PresetsRealesTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Generador/LosTestsDelGeneradorNoViajanTest.php tests/Generador/ImagenesBaseTest.php tests/Generador/ImagenDelGatewayTest.php'
bash $S/verificar.sh scaffold-firma-imagen 4 'actionlint .github/workflows/imagen.yml'
bash $S/verificar.sh scaffold-firma-imagen 4 'tools/security/check-workflow-policy.sh'
bash $S/verificar.sh scaffold-firma-imagen final 'gitleaks git --no-banner --log-opts="origin/develop..HEAD" .'
bash $S/verificar.sh scaffold-firma-imagen final 'red-team-fuzzer .'
bash $S/verificar.sh scaffold-firma-imagen final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada: Pint `{"tool":"pint","result":"passed"}`; PHPStan `[OK] No errors`; Pest sin `failed`; actionlint
0; política `OK`; gitleaks `no leaks found`; red-team-fuzzer `0 ALTO`; universal-pattern-detector `0 ALTO`. Línea
base de hoy en este worktree: los tres escáneres en 0.

**Criterios de aceptación**
- Todas las entradas con `exit=0` en `verificacion.txt`.
- Si Pint reformatea, se commitea solo ese formato:
  `git commit --only -- <rutas> -m "estilo: pint en los candados de la imagen firmada"`.

## Reglas para el constructor

- Trabaja solo en `/home/cesar/ai-worktrees/hefesto-scaffold-firma-imagen`, rama `feature/scaffold-firma-imagen`.
  Antes de empezar, corre `/home/cesar/Dev/scripts/sesion estado .` y `git status`. Commitea siempre con
  `git commit --only -- <rutas>`. Los mensajes van en español y **sin `Co-Authored-By` ni ninguna atribución a la IA**.
- TDD estricto por tarea: test rojo registrado con `--rojo`, después la implementación, verde registrado y commit.
- Copia el YAML y los tests **tal cual**. No cambies nombres de pasos, porque los tests los buscan por nombre. No
  agregues acciones ni cambies SHA: solo valen las cinco citadas. No pongas `${{ }}` dentro de un `run:`.
- No pongas `actions/attest` ni `attestations: write` en `imagen.yml`, ni siquiera en un comentario.
- Nada contra producción ni contra GitHub: no hagas push, PR, `gh workflow run` ni `docker push`, y no ejecutes
  `cosign` de verdad. El workflow se valida solo con tests, actionlint y la política.
- No toques `supply-chain.yml`, `desplegar.yml`, `migrar.yml`, los `docker-compose*.yml` ni el `Dockerfile`.
- Ningún secreto en el repo, en los tests ni en la salida: los tests leen YAML y nunca necesitan un token.
- No anides `~/bin/carga-segura` en los comandos: el constructor ya corre dentro.
- Si `vendor/` falta: `composer install --no-interaction -q` en la raíz del worktree.
- No edites la skill del arquitecto, `verificar.sh` ni `proveedores.sh`.

## Fuera de alcance

- Que la isla baje la imagen de GHCR y la verifique (`isla-desplegar`, `cosign verify`/`verify-attestation`, retag
  local a `${ISLA_SLUG}-app:<sha>`). Es del carril `desplegar-firma-canales`, con el contrato de la Tarea 1.
- El timer de canales que compara digests y abre PRs (`desplegar-firma-canales`).
- Cambiar `docker-compose.endurecido.yml`/`docker-compose.prod.yml` para que lean la imagen de GHCR (contradicción 1
  del Diagnóstico).
- Escanear la imagen con Trivy antes de publicarla, y comprobar dentro de la imagen publicada que no lleva `.env` ni
  `auth.json` (`desplegar.yml:101-109` lo hace en la isla). Se puede sumar en otro carril.
- Atar la publicación de `develop` al CI verde del commit (contradicción 2).
- Cambiar `supply-chain.yml` (la firma del blob del scaffold sigue igual) o migrar `desplegar.yml` a la imagen de GHCR.
- Push, PR, CI real y publicación en GHCR.

PLAN_LISTO
