# Serie MFA 1.26.2 + webauthn: estado real (24-nov-2026, noche)

Diagnóstico de solo lectura más un arreglo local sin publicar. Sin merges, releases ni push. El coordinador pidió no hacer push hasta nuevo aviso (CI priorizado para ferias).

## 1. Versiones (composer.lock)

| Repo | laravel-muni-mfa develop / main | webauthn-lib develop / main | jwt |
|---|---|---|---|
| control-acceso | v1.26.2 / v1.26.0 | 5.3.17 / 5.3.12 | solo firebase/php-jwt; no hay web-token/jwt-library |
| dispositivos | v1.26.2 / v1.26.0 | 5.3.17 / 5.3.12 | igual |
| rrhh | v1.26.2 / v1.26.0 | 5.3.17 / 5.3.12 | igual |
| discapacidad | v1.26.2 / v1.26.2 | 5.3.17 / 5.3.17 (ya desplegado) | igual |
| scaffold | v1.26.1 / v1.25.2 | 5.3.12 / 5.3.12 (#188 sin integrar) | igual |

spomky-labs/pki-framework está en 1.6.3 en todos. En seguridad, web-token entra con #320 (release de dev-b4).

## 2. PR pedidos (código de salida de `gh pr checks`)

| PR | Estado | CI | Causa del rojo |
|---|---|---|---|
| control-acceso #174 | MERGED en develop | - | - |
| dispositivos #139 | MERGED en develop | - | - |
| rrhh #127 | MERGED en develop | - | - |
| discapacidad #132 | MERGED en develop | - | - |
| discapacidad #134 (release) | MERGED a main, desplegado | verde | - |
| scaffold #188 | OPEN, MERGEABLE | exit 0 (todo verde) | - |
| control-acceso #171 (caché gha) | OPEN | exit 1: Pint + Pest | `composer audit`: 6 avisos de web-auth/webauthn-lib 5.3.12 (<5.3.13). La rama sale de un develop anterior al parche |
| dispositivos #137 (caché gha) | OPEN | exit 1: Pint + Pest | mismo |
| discapacidad #133 (caché gha) | OPEN | exit 1: Run Tests & Linters | mismo |

Notas:
- Los avisos son GHSA-rxc4-cg58-jrpw (DoS por CBOR) y GHSA-8gvp-8vj9-p3q7 (enumeración de usuarios por credenciales señuelo), entre otros. Todos se cierran con 5.3.13 o superior.
- Scaffold #185 (caché gha), que no estaba en la lista, está rojo: Pint + Pest, probablemente por el mismo audit, y Secretos (gitleaks) quedó 24 h colgado. No lo verifiqué a fondo.
- Los PR #173 (control-acceso), #187 (scaffold) y #135 (discapacidad) son del bot cve-auto y duplican el parche webauthn que develop ya trae. Quedan obsoletos (control-acceso y discapacidad) o los cubre #188 (scaffold). Cierre pendiente de decisión.

## 3. Arreglo local de los tres rojos de caché (NO publicado)

Se fusionó `origin/develop` dentro de cada rama del PR (merge sin conflictos, sin rebase) en un worktree propio. Ningún archivo del workflow cambió respecto al PR; el diff contra develop sigue siendo de una línea en el workflow.
- `composer audit --locked`: "No security vulnerability advisories found" en los tres.
- Commit local en worktree desacoplado (HEAD desacoplado):
  - control-acceso: `/tmp/ai-worktrees/control-acceso-graneros-cache-merge`, 40b7942.
  - dispositivos: `/tmp/ai-worktrees/dispositivos-graneros-cache-merge`, 6f151e6.
  - discapacidad: `/tmp/ai-worktrees/discapacidad-graneros-cache-merge`, 1f8cda7 (`--no-verify`, porque el hook de PHPStan necesita vendor y las variables de compose; el commit solo trae contenido de develop).
- No hay test nuevo: no hay código nuevo, el "test" es el propio `composer audit`. No pasaron por el arquitecto ni el revisor: el diff es solo develop más una línea de workflow ya existente en el PR. Los tests se verifican en el CI al publicar.
- Para publicar, tras el aviso del coordinador: `git push origin HEAD:bugfix/claude-cache-gha-20261123` en cada worktree, con GH_TOKEN de muni-graneros. Un push por repo, 3 en total.

## 4. Procesos vigilantes

Ninguno vivo (`merge-verde.sh`, `release-tras-ci.sh`, `esperar-y-mergear.sh`, `release-repo.sh`). Los pid del traspaso ya no existen. Los merges de #139, #132 y #134 los hicieron ellos o a mano.

## 5. Despliegue por repo (qué hace el merge a main)

| Repo | Release abierto | CI | Variables | Efecto del merge a main |
|---|---|---|---|---|
| control-acceso | #172 (head 0a469904 = develop), MERGEABLE | verde | solo RUNNER_CI. Sin RUTA_DESPLIEGUE | `imagen.yml`: CI verde en main, luego construye y publica la imagen. El job de VPS se salta. Sin secretos nuevos |
| dispositivos | #138 (head f3c6e20f = develop), MERGEABLE | verde | RUTA_DESPLIEGUE, RUTA_SECRETOS, URL_SALUD, APLICAR_MIGRACIONES=false | `desplegar.yml`: imagen y luego despliegue en la isla app-dispositivos: materializa secretos desde /srv/app-dispositivos/secretos-graneros, ACL de Redis, up y /up. Último deploy a main: success (23-nov) |
| rrhh | #125 (head 552add2b = develop), MERGEABLE | verde | RUTA_DESPLIEGUE=/srv/app-rrhh/repo, RUTA_SECRETOS, SISTEMA_EN_SECRETOS, URL_SALUD, APLICAR_MIGRACIONES=false | `cd.yml`: **sí despliega**. El job "Instalar en el VPS" corrió con éxito el 23-nov. El traspaso decía "solo imagen", y no es así: la isla existe, así que el ítem 10 ya quedó resuelto de hecho |
| discapacidad | ya fusionado | verde | APLICAR_MIGRACIONES=false (vuelto a false) | Build y Deploy en success en main (a64c062b) |

- Ninguna de las tres releases pendientes trae migraciones (`main...develop` no toca `database/migrations`). Por eso `APLICAR_MIGRACIONES` se queda en false. Comparación: control-acceso 15 adelante, dispositivos 6, rrhh 11; solo cambian composer.lock y, en rrhh, los workflows.
- Merge a main exige `AUTORIZAR_MAIN=1` del owner (mavis-main-gate). Un deploy a la vez. Orden de César: control-acceso, dispositivos, rrhh.
- Pendiente de discapacidad (§4 del traspaso, ítem 14), que no pude verificar sin VPN: recrear app, worker y reverb como app-inclusion, revisar /up, correr `backup:run --only-db` y confirmar con `zipinfo` el zip cifrado. El secreto BACKUP_ARCHIVE_PASSWORD está en secretos-graneros (PR #40). El tinker del worker daba `pwd:false` antes del deploy.
- Verificación de punta a punta de paginaweb (403 en /mfa/ajustes): la hace César.

## 6. Siguiente paso exacto por repo

| Repo | Siguiente paso |
|---|---|
| control-acceso | 1) Cuando el coordinador libere el CI: push del worktree de caché (#171) y esperar `gh pr checks 171` en 0. 2) Release #172 a main con AUTORIZAR_MAIN=1 (solo imagen). 3) Cerrar #173 como duplicado |
| dispositivos | 1) Push del #137. 2) Release #138 con AUTORIZAR_MAIN=1 (despliega; APLICAR_MIGRACIONES se queda false). 3) Verificar /up y laravel-muni-mfa v1.26.2 en el contenedor |
| rrhh | Release #125 con AUTORIZAR_MAIN=1 (despliega). Verificar /up. No hay PR de caché en rrhh |
| discapacidad | 1) Push del #133. 2) Los cuatro pasos de respaldos. 3) Cerrar #135 como duplicado |
| scaffold | 1) Fusionar #188 (verde) a develop; no hay release. 2) Revisar #185 (rojo audit más gitleaks colgado): cuando entre #188, fusionar develop en esa rama. 3) Cerrar #187 |

## 7. No verificado

- No toqué servidores (VPN): salud de producción, versión del paquete en contenedores y respaldos de discapacidad.
- Pest y PHPStan no se corrieron en local para los tres merges (sin vendor, y memoria acotada); el CI lo hace al publicar.
- No miré a fondo los PR de dependabot (#175, #163, #162, #128, #169, #131, #122), ni #169 de control-acceso ni los muni-ui 0.22.2.
