# Plane CE v1.5.1: almacenamiento S3 (pgsty/silo vs minio vs R2) — 2026-11-25

Auditoría de solo lectura. Entidad: personal Hefesto. No se tocó ningún repo, VPS ni contenedor existente.

## Recomendación

**Mantener un MinIO-compatible local (Silo), pero NO el digest del compose oficial: subir a `RELEASE.2026-11-12T00-00-00Z` fijado por digest.** Descartar R2 directo (rompe subidas) y `minio/minio` (sin imágenes ni parches).

Imagen recomendada: `docker.io/pgsty/silo:RELEASE.2026-11-12T00-00-00Z@sha256:c20d112390b9a9ce8c11b8af95ad35bcaa62f4759663c09c936cd8d2b511f329`
(índice multi-arch de Docker Hub; amd64 = `sha256:6f48a608...`). Variante sin shell: `...-distroless@sha256:a72e17773bdeb151999f9bf9d3bd842fb03850a577b730ab8c63343bb1f468fd` (0 CRITICAL, 1 HIGH; no probada funcionalmente).

## 1. Origen (verificado)
- Compose oficial v1.5.1 lo referencia: `deployments/cli/community/docker-compose.yml` línea 216, `image: docker.io/pgsty/silo:RELEASE.2026-09-16T00-00-00Z`, `command: server /export --console-address ":9090"`, volumen `uploads:/export`. https://raw.githubusercontent.com/makeplane/plane/v1.5.1/deployments/cli/community/docker-compose.yml
- Publica PGSTY (Pigsty, Vonng). Repo `github.com/pgsty/silo`: fork de `minio/minio` ("A MinIO fork maintained by PGSTY"), AGPL-3.0, creado 2025-10-25, último commit 2026-11-25 (hoy), ~4.8k estrellas, releases cada 1-3 semanas (2025-12-03 ... 2026-11-12). Docker Hub `pgsty/silo` registrado 2026-08-06, 5,5M pulls.
- Digest: el tag `RELEASE.2026-09-16T00-00-00Z` en Docker Hub (API v2) = `sha256:635197cb...bdae51a46`, coincide con el del plan. Índice con amd64 `39aab3c3...` y arm64 `1ff329e4...` + manifiestos de atestación BuildKit.
- Procedencia: la imagen lleva atestación SLSA provenance v1 (BuildKit, sin firmar) y los assets del release traen `*.sigstore.json` (checksums, provenance; builder `pgsty/silo/.github/workflows/release.yml@refs/tags/RELEASE...`) y SBOM por paquete. **No verificado criptográficamente**: no hay cosign instalado; no se comprobó la identidad de firma. Imagen base ubi9-micro (Red Hat) + curl estático + mcli verificado por SHA-256 fijado en el Dockerfile.
- Imagen de hace 10 semanas: el tag de Plane tiene 70 días; hay 4 releases posteriores (09-... 10-15, 10-18, 10-26, 11-09, 11-12).

## 2. Inspección (verificado; solo `docker create/export` y `docker run --network none --read-only --cap-drop ALL --security-opt no-new-privileges ... --version`)
- Versión: `silo RELEASE.2026-09-16T00-00-00Z (commit 2a4d514...)`, go1.27.1, "Modifications: Copyright 2025-2026 PGSTY".
- Usuario por defecto: **root** (`Config.User` vacío). En Docker rootless equivale a UID sin privilegios del host. No hay USER; el entrypoint admite `MINIO_USERNAME` (deprecated). Recomendable `user:` explícito en el compose + `cap_drop: ALL`, `no-new-privileges`, `read_only` con tmpfs `/tmp` (HOME=/tmp).
- Entrypoint `/usr/bin/docker-entrypoint.sh` (sh, 1303 B), CMD `silo`. Puerto expuesto 9000 (consola 9090 vía `--console-address`). Volumen declarado `/data` (el compose usa `/export`).
- Env: `MINIO_*_FILE`, `HOME=/tmp`, `MC_CONFIG_DIR=/tmp/.mc`. Sin secretos.
- Tamaño: 162,8 MB descomprimido (comprimido 56,5 MB amd64). 24 capas, la mayoría de ubi-micro (ago 2026).
- **Sin binarios setuid/setgid ni archivos world-writable** (escaneo del tar exportado).
- Binarios extra: `bash`, coreutils, `curl` 8.22.0 (estático, 8 MB), `mcli`/`mc` (31 MB), `silo` (98 MB). Más superficie que una imagen distroless; la variante `-distroless` (gcr.io static-debian12) la elimina.

## 3. Trivy
- Estado de seguridad: incidente de cadena de suministro marzo 2026 (TeamPCP): binario v0.69.4, imágenes Docker Hub 0.69.5 y 0.69.6 y tags de trivy-action/setup-trivy maliciosos; seguros 0.69.2-0.69.3. https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23 , https://www.aquasec.com/blog/trivy-supply-chain-attack-what-you-need-to-know
- Se usó `aquasec/trivy@sha256:8f6bb947dbc528902e11f2f5be52f7b519f6a39d5d148f41166f2040499768fb` = v0.76.2 (2026-11-05, 8 meses posterior; release de GitHub marcado `immutable: true`, con `.sigstore.json`; posterior a las GHSA de junio 2026). `trivy --version` = 0.76.2. Cabe la reserva: no se verificó la firma sigstore (sin cosign).
- Comando: `trivy image --image-src remote --scanners vuln --severity CRITICAL,HIGH <imagen@digest>` (sin socket de Docker; DB descargada en vivo).

| Imagen | CRITICAL | HIGH |
|---|---|---|
| silo 2026-09-16 (la del compose) | **0** | **20** filas (6 OS pcre2, 6 mcli, 8 silo) |
| silo 2026-11-12 (recomendada) | 0 | 1 (CVE-2026-39414, falso positivo, ver abajo) |
| silo 2026-11-12 distroless | 0 | 1 (el mismo) |

HIGH de la imagen del compose (todos tienen arreglo en la 2026-11-12, salvo uno):
- `pcre2`/`pcre2-syntax` 10.40-6.el9 -> 10.40-7.el9_8: CVE-2026-103111, CVE-2026-86145, CVE-2026-89161 (escritura fuera de límites por regex). **No alcanzable**: Silo es binario Go; pcre2 solo lo usan utilidades del SO que el servicio no invoca.
- Go `stdlib` v1.27.1 (arreglo 1.27.2/1.27.3) y `golang.org/x/net` v0.59.0 (0.60/0.62) en `silo` y `mcli`: CVE-2026-78669 (DoS HTTP/2), CVE-2026-78667 (DoS por cabecera Range de net/http), CVE-2026-97031 (DoS crypto/tls ECH), CVE-2026-111943 (crypto/x509 MITM), CVE-2026-78661 (x/net/html DoS). Alcance en este uso: Range y HTTP/2 son DoS de disponibilidad, solo para quien llega a la isla (VPN + Caddy de Plane; Silo habla HTTP plano en red interna, sin TLS propio), así que riesgo bajo. TLS/x509 solo aplica a conexiones salientes que Silo no hace en esta configuración. `mcli` no se ejecuta.
- `go-jose/v4` 4.1.4 -> 4.1.6, CVE-2026-116587 (DoS por RSA): solo con OpenID/STS configurados; no aplica.
- `github.com/minio/minio` CVE-2026-39414 (DoS memoria en S3 Select CSV): **sin versión corregida en la base de avisos** (GHSA-h749-fxx7-pwpg, `first_patched_version: null`), pero Silo declara el arreglo en commits `3252d5b7f` y `fd69c89d0` (https://silo.pgsty.com/about/security-advisories/). Requiere `s3:SelectObjectContent` autenticado; Plane no usa S3 Select. No accionable.
- Con la 2026-11-12 solo queda ese último.

## 4. Comparaciones
**(a) minio/minio oficial: descartado (verificado en parte).**
- `github.com/minio/minio` está **archivado** (pushed_at 2026-04-24), README: "THIS REPOSITORY IS NO LONGER MAINTAINED"; última release GitHub `RELEASE.2025-10-15T17-29-55Z`.
- Docker Hub: `https://hub.docker.com/v2/repositories/minio/minio/` responde **404** (repositorio retirado). `quay.io/minio/minio` exige autenticación (401; Trivy `UNAUTHORIZED`), no se pudo listar tags ni escanear. Una búsqueda web da fuentes contradictorias sobre fechas de retirada: no se verifica el último tag/digest. **No se escaneó** (no hay imagen oficial accesible); mirrors de terceros serían peor que Silo.
- Alternativa comercial: AIStor (no libre para este uso).

**(b) Cloudflare R2 directo: NO sirve con Plane v1.5.1 (verificado).**
- `apps/api/plane/settings/storage.py:75-109`: `generate_presigned_post` (`boto3.generate_presigned_post` con `Conditions` content-length-range, key, Content-Type). `apps/api/plane/app/views/asset/v2.py` líneas 244, 479 y 727 devuelven `upload_data` (POST de formulario) al navegador. Todas las subidas (avatar, adjuntos, imágenes de issues) dependen de eso.
- Doc R2: "`POST` (multipart form uploads via HTML forms) is not currently supported" para presigned URLs; solo GET, HEAD, PUT, DELETE. https://developers.cloudflare.com/r2/api/s3/presigned-urls/ . La tabla S3 de R2 no lista PostObject; ACLs y políticas de bucket no implementados (https://developers.cloudflare.com/r2/api/s3/api/). `common.py:366` fija `AWS_DEFAULT_ACL="public-read"` y `create_bucket.py` intenta crear el bucket: con R2 hay que crearlo antes y gestionar acceso público fuera de S3.
- Variables si funcionara: `USE_MINIO=0`, `AWS_S3_ENDPOINT_URL=https://<ACCOUNT_ID>.r2.cloudflarestorage.com`, `AWS_REGION=auto`, claves R2 S3, `AWS_S3_BUCKET_NAME`; CORS en el bucket para el origen de Plane (PUT/GET/POST, `Content-Type`). Sin `USE_MINIO` el endpoint presignado es el de R2 y el navegador sube a internet, no por la VPN; el proxy deja de enrutar `/uploads` (`Caddyfile.ce:20-21`).
- Seguridad si se forzara: datos de proyectos salen del VPS a un tercero (Ley 21.719 si hay datos personales), URLs presignadas expuestas en internet, credenciales S3 con permisos de escritura en una cuenta externa, el aislamiento "solo VPN" de la isla pierde sentido para archivos. Respaldo: R2 no entra en el respaldo restic actual (`respaldos_activo=false` aún); habría que sincronizar con rclone. Dependencias: cuenta Cloudflare (mismo proveedor del túnel).
- Para que R2 funcionara haría falta parchear Plane (cambiar POST por PUT en API y web): inviable sin fork.
- Otras opciones S3 mantenidas (sin evaluar a fondo): Garage, SeaweedFS (soportan POST policy según sus docs, no verificado aquí), Ceph RGW; todas con más operación que Silo.

## 5. Cambios exactos al compose/plan (si se acepta)
1. `plane-minio.image`: `docker.io/pgsty/silo:RELEASE.2026-11-12T00-00-00Z@sha256:c20d112390b9a9ce8c11b8af95ad35bcaa62f4759663c09c936cd8d2b511f329` (en lugar de `...09-16...@sha256:635197cb...`). Actualizar el test bats que fija el digest (plan, línea ~168) y el comentario de procedencia (línea ~33).
2. Endurecer el servicio (no es parte del compose oficial; probar): `user: "10001:10001"` (y que el volumen `uploads` pertenezca a ese UID), `cap_drop: [ALL]`, `security_opt: [no-new-privileges:true]`, `read_only: true`, `tmpfs: [/tmp]`. Mantener tope `plane-minio` 384 MB (Silo es Go; vigilar con datos reales).
3. Alternativa: usar el digest `-distroless` y las mismas opciones; sin shell ni curl (healthcheck propio no posible con curl; usar el de Compose con `silo healthcheck` solo si existe: no verificado).
4. El respaldo debe seguir copiando `uploads` (volumen `uploads:/export`); no cambia.
5. No exponer 9000/9090 en el host; solo el proxy de Plane (`/uploads/*`) tras la VPN.
6. Registrar en el runbook: actualizar Silo por digest cada ~mes (releases frecuentes; el fork es de un solo mantenedor, riesgo de continuidad).

## Verificado vs no verificado
Verificado: línea del compose, digest vs Docker Hub, metadatos GitHub/Hub, inspección de la imagen (usuario, entrypoint, capas, setuid, binarios, versión con red apagada), Trivy 0.76.2 por digest con `--image-src remote`, código de storage.py/views/create_bucket/common.py de v1.5.1, doc R2 (POST no soportado), minio/minio archivado y 404 en Docker Hub.
No verificado: firmas sigstore/SLSA (sin cosign), funcionamiento real de Silo con Plane en modo rootless y con usuario no root, la variante distroless en ejecución, `quay.io/minio/minio` (401), si Garage/SeaweedFS funcionan con Plane, estado de red de Trivy DB en el momento exacto (se descargó en vivo).

## Limpieza
- `aquasec/trivy@sha256:8f6bb947...` descargada por mí y eliminada con `docker rmi`.
- `pgsty/silo@sha256:635197cb...` ya estaba en el host antes de mi `docker pull` ("Image is up to date"): **no se eliminó**. El contenedor temporal `audit-silo-tmp` se borró. Resultados JSON de Trivy en `/tmp/claude-1000/-home-cesar-Dev/e2e3718e-3c55-4922-95f5-bd6b26df0c73/scratchpad/silo/out/`.
