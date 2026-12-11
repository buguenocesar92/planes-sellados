# CI/CD y supply-chain

Este repositorio mantiene el código de CI/CD, seguridad y documentación del
scaffold sin ejecutar la aplicación PHP. Los workflows que viven en los presets
se auditan con la misma política que los workflows raíz.

## Controles incluidos

- Todos los workflows declaran `permissions` y usan el mínimo necesario por
  job. El job de attestation añade únicamente `id-token: write`,
  `attestations: write` y `actions: read` en `main`.
- Las acciones externas están fijadas a commits SHA inmutables. El script
  `tools/security/check-workflow-policy.sh` audita tanto `.github/workflows`
  como `presets/**/.github/workflows` y bloquea nuevas acciones por tag,
  permisos globales `read-all`/`write-all`, `pull_request_target` e instaladores
  remotos sin verificación.
- `supply-chain.yml` genera un archivo reproducible con `git archive`, un SBOM
  CycloneDX y su checksum. En `main` añade provenance SLSA y una attestation
  SBOM mediante OIDC. En repositorios públicos la attestation de GitHub está
  disponible; en repositorios privados requiere GitHub Enterprise Cloud.
- El mismo artefacto de `main` se firma y verifica con Cosign keyless usando el
  token OIDC efímero de GitHub. No se guarda una clave privada ni un token
  permanente en el repositorio.
- `preview.yml` genera un artefacto de preview en cada PR sin secretos.
- El workflow del preset Astro compila las PR con el snapshot local y publica
  el `dist/` como artefacto. No consulta el CMS, no usa credenciales de
  Cloudflare y no despliega previews de PR en Pages.
- Solo los eventos confiables (`push` a `main`, `repository_dispatch` o una
  ejecución manual) pueden compilar con credenciales del CMS y desplegar en
  Cloudflare Pages.

## Preview opcional de Cloudflare Pages

Para despliegues confiables de Cloudflare Pages, crear estas variables del
repositorio:

- `CLOUDFLARE_ACCOUNT_ID`
- `CLOUDFLARE_PAGES_PROJECT`

Y este secreto:

- `CLOUDFLARE_API_TOKEN`, limitado al proyecto Pages que publica el sitio.

Las PR no reciben `CLOUDFLARE_API_TOKEN`, `HEFESTO_API_TOKEN`,
`CF_ACCESS_CLIENT_ID` ni `CF_ACCESS_CLIENT_SECRET`, aunque provengan de una
rama interna. Su preview se descarga como artefacto de Actions. El despliegue
en Pages ocurre únicamente fuera de `pull_request` y requiere las credenciales
del entorno confiable.

## Composer en Pull Requests

Los jobs de CI y del generador tienen pasos separados: el paso de una PR nunca
declara ni recibe `COMPOSER_GH_TOKEN`; solo instala dependencias públicas. El
token se limita a `push`/ejecuciones manuales confiables para evitar que un
plugin o script de Composer controlado por una PR pueda leerlo.

## Trivy

El escaneo usa `--severity HIGH,CRITICAL` y `--exit-code 1`, sin
`continue-on-error` ni `--ignore-unfixed`. Un hallazgo HIGH o CRITICAL bloquea
el workflow y el merge.

## Verificación local

```bash
tools/security/check-workflow-policy.sh
tools/security/build-supply-chain-artifacts.sh "$(mktemp -d)"
```

Después de una ejecución de `main`, se puede verificar el bundle de Cosign con:

```bash
cosign verify-blob artefacto.tar.gz \
  --bundle artefacto.tar.gz.sigstore.json \
  --certificate-identity-regexp '^https://github.com/OWNER/REPO/.github/workflows/supply-chain.yml@refs/heads/main$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

La attestation de GitHub se verifica con `gh attestation verify` sobre el
artefacto descargado del workflow. La firma acredita procedencia e integridad;
no sustituye la revisión de dependencias, el análisis de vulnerabilidades ni
la protección de ramas.
