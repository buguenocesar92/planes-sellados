# hefesto-portal — cierre 5-dic-2026 (QUEDA ABIERTO)

```
Repo: hefesto-portal (Hefesto-spa/hefesto-portal, privado)
Estado final: PARCIAL. develop está coherente y con trabajo nuevo mergeado; falta el merge del PR #60,
  el release a main, la verificación de producción en isla-portal y el cierre de la PR #38.
Interrupción: el ejecutor Codex agotó su límite de uso ("try again at Dec 10th, 2026 9:37 AM") en
  pleno turno. Reintentar con thread nuevo falla en el primer turno. Por eso quedaron sin hacer el
  merge del PR #60, el release a main y el acceso a la isla.
```

## Diagnóstico del PR #38 (no estaba "medio mergeado")

El PR **no** estaba en un merge a medias: GitHub lo reporta `state=OPEN`, `mergeCommit=null`,
`mergedAt=null`, `closedAt=null` (rama `feature/docs-portal-al-dia-20261130` → `develop`). No hay
commit de merge ni en GitHub ni en el árbol local, así que `develop` nunca quedó corrupto por ese PR.

Lo que sí estaba mal era la rama en conflicto: al re-aplicar el trabajo sobre el `develop` actual el
único conflicto era `CHANGELOG.md` (conflictos `<<<<<<<`/`=======`/`>>>>>>>` confirmados por
`rg -n -C 12 '^(<<<<<<<|=======|>>>>>>>)' CHANGELOG.md`), y `git cherry-pick --continue` fallaba
con exit 1 incluso tras `git checkout --ours CHANGELOG.md` (el lado *ours* del cherry-pick no era el
`develop` actualizado).

El carril anterior además dejó el checkout de trabajo en `~/Dev/personal/hefesto-portal` sobre la rama
`plan/hefesto-portal-aislamiento` (nombre que el gate rechaza) con **el árbol sucio: 14 archivos
modificados sin commitear** (`README.md`, `app/Models/{AssistantQuery,BrandDraft,BrandPreference,
LogoGeneration,OutboundCommand,TenantMembership}.php`, `app/Registry/PgRegistryReader.php`,
`app/Support/Seguridad/ArranqueDeProduccion.php`, `composer.lock`, `config/database.php` y 3 tests).
Comparando ese árbol contra el `develop` actual, el resultado fue que **no contenía una mejora
funcional: lo relevante ya estaba en `develop`**. Es decir: el trabajo "pendiente" real era
documentación, no código.

## Qué se publicó (verificado en GitHub)

PR nuevo: **#60** — https://github.com/Hefesto-spa/hefesto-portal/pull/60
`docs: cerrar la documentación pendiente del portal` · base `develop` · head
`feature/portal-documentacion-20261206` · `mergeable=MERGEABLE` · `mergeStateStatus=CLEAN`
(CI verde en los 6 checks, verificado 2026-12-06T09:05:14Z). **Sigue ABIERTO, sin mergear.**

Commits en la rama (3): `e9f7576` "docs(pendientes): cerrar con evidencia lo resuelto y dejar lo que
queda con dueño" · `05c9315` "docs(despliegue): CI en el Xeon, variables e interruptores nuevos y
estado leído de GitHub" · `dc4418a` "docs(changelog): integra el historial de documentación pendiente".

Merges ya hechos a `develop` (merge commit de 2 padres, sin squash):

| PR | Título | Merge commit | Fecha |
|---|---|---|---|
| #57 | ci: CI fuera del Xeon, en GitHub hospedado, con el agregador «CI listo» | `f6e372dab05a23b7b3c81fdecaeb218111ca8cbf` | 2026-12-06T02:12:47Z |
{"| #59 | Integración del 4-dic (b)"}: #56, #54, #55, #51 y #31 | `a7574f35e539ae34f96f55c5894156d1b6a9fd10` | 2026-12-06T02:08:17Z |

`develop` remoto apunta a `f6e372dab05a23b7b3c81fdecaeb218111ca8cbf`.
El PR #58 quedó **CERRADO** (supersedido por el #59).

## CI del PR #60 (observado, no supuesto)

Workflow `CI` run `47629718431` y workflow `Consola` run `47629718378`, ambos iniciados 2026-12-06T08:47:49Z.

**Actualización 2026-12-06T09:05:14Z — CI del PR #60 COMPLETAMENTE VERDE.**
`mergeStateStatus=CLEAN`, los 6 checks en `SUCCESS`:

| Check | Job | Estado |
|---|---|---|
| Pint + Pest | 146019214728 | SUCCESS |
| TypeScript + Vitest + build (Consola) | 146019214337 | SUCCESS |
| Trivy (vulnerabilidades) | 146019214766 | SUCCESS |
| Secretos (gitleaks) | 146019214734 | SUCCESS |
| Playwright E2E | 146019214573 | SUCCESS (a las 09:05:14Z) |
| CI listo (agregador) | — | SUCCESS |

El E2E corrió en runner hospedado (`GitHub Actions 1000002704`, labels `ubuntu-24.04`) y terminó en
verde. **El PR #60 esta listo para mergear a `develop`.**

**Discrepancia local que queda abierta:** `make test` en el clon de trabajo **falló (exit 2)**. Codex
lo aisló en pruebas que inspeccionan la configuración de workflows del repo; el resto de la suite
siguió ejecutándose y mostrando `PASS`. Reprodujo el entorno (build de la imagen local
`hefesto-portal-app`, contenedor `hefesto-portal-app-frankenphp` levantado con
`docker compose up -d app` bajo `DOCKER_CONFIG=/tmp/hefesto-docker-config`, registro en
`HEFESTO_REGISTRO_DIR=/home/cesar/Dev/personal/hefesto-registro`) y determinó que es un fallo
reproducible de entorno, no de código del portal. Ojo: el check equivalente **remoto** pasó en verde,
pero son dos hechos distintos y la diferencia local no se resolvio.

## Release a main: NO HECHO (y `main` no existe en el remoto del portal)

`git ls-remote --heads origin main develop` en el portal devuelve **solo `develop`**. El portal tiene
exactamente el mismo residuo que el cotizador: **`main` nunca existió en el remoto**. No hay ningún PR
hacia `main` (`gh pr list --base main --state all` → `[]`).

Queda pendiente el mismo camino que ya funcionó en el cotizador: crear la referencia `main` por la
API de GitHub (`POST /git/refs`) apuntando a un ancestro ya publicado (crear la rama vacía de historia
no es publicar código), abrir el PR de release `develop` → `main`, esperar CI verde y cerrar con
`AUTORIZAR_MAIN=1 gh pr merge --merge`.

## Producción (isla-portal en Contabo): NO VERIFICADO

- El acceso SSH con `BatchMode=yes` contra el alias `isla-portal` **falló con exit 255**. Codex no
  alcanzó a determinar el motivo exacto (alias en `~/.ssh/config`, Tailscale/VPN, clave o permisos)
  porque la cuota se agotó justo despues de esa prueba. **No se puede afirmar nada sobre el estado
  real del contenedor en la isla**: no se verificó imagen, ni contenedor sano, ni versión desplegada.
- El workflow `Despliegue` **existe y está `active`** en el repo, pero **nunca corrió**:
  `gh run list --workflow=desplegar.yml` → `[]` (sin runs).
- La variable de repo `DESPLIEGUE_ISLA` está en **`false`** (ultima modificacion 2026-10-17T22:49:52Z).
  Es el mismo interruptor que en el cotizador dejó el despliegue en `skipped`.
- Conclusión: hoy el despliegue de producción del portal es **manual / no gatillado por CI**. No se
  hizo ningun despliegue en esta corrida.

Comando que se usaría para verificarlo (usuario `isla-portal`, sin sudo):

```
ssh -F /home/cesar/.ssh/config isla-portal 'docker compose ps && docker inspect --format="{{.State.Status}} {{.Config.Image}}" <contenedor>'
```

## Qué quedó a medias, en orden

1. **Merge del PR #60 a `develop`.** La CI ya está **verde en los 6 checks** (verificado 09:05:14Z,
   `mergeStateStatus=CLEAN`). Falta una sola orden:
   `gh pr merge 60 -R Hefesto-spa/hefesto-portal --merge` (sin squash, sin borrar la rama).
2. **Release a `main`.** Crear `main` en el remoto del portal (vía API, como se hizo en el cotizador) y
   abrir el PR `develop` → `main`; CI verde y `AUTORIZAR_MAIN=1 gh pr merge --merge`.
3. **Producción.** Diagnosticar por qué falla el SSH a `isla-portal` (exit 255) y verificar imagen,
   contenedor y versión en vivo. Decidir si se activa `DESPLIEGUE_ISLA=true` para que el workflow
   `Despliegue` corra (hoy nunca lo hizo): eso es decisión de infraestructura, no de código.
4. **PR #38 sigue abierta y en conflicto.** Su contenido ya está recolocado y reparado en el PR #60
   (sin reescribirlo). Falta decidir: cerrarla como superada, o repararla. Codex no la cerró.
5. **Checkout local `~/Dev/personal/hefesto-portal`**: sigue en `plan/hefesto-portal-aislamiento`
   (nombre rechazado por el gate) con 14 archivos modificados sin commitear. Su contenido ya está en
   `develop`, así que no se publicó, pero el checkout quedó sucio. El trabajo real de Codex quedó en el
   clon aparte `/home/cesar/Dev/reports/personal/.hefesto-cierre-work/hefesto-portal`
   (rama `feature/portal-documentacion-20261206`, 1 archivo modificado sin commitear:
   `resources/js/consola/types/typescript-transformer-manifest.json`).

## Otros datos

- Workflows del repo: `CI`, `Consola`, `Despliegue`, `Migrar` (todos `active`).
- La CI del portal corre en GitHub hospedado (`ubuntu-24.04`) desde el PR #57, no en el Xeon.
- Reporte complementario: `~/Dev/reports/personal/hefesto-cotizador-cierre-5dic.md` (ese repo si quedo cerrado).

---

## Barrido de PRs huérfanos, 6-dic-2026
- **#38 cerrado como superado** (rama `feature/docs-portal-al-dia-20261130` conservada): el #60, mergeado el 6-dic (`8ff07e3d`), toca los mismos seis archivos y recoloca este contenido; el #38 estaba en conflicto.
- **#37** «Cliente SignuDoc» (`CONFLICTING`, CI en rojo, abierto desde el 27-nov): sin tocar, hace falta un carril propio.
- **Dependencia con `hefesto-registro` #6 (0020)**: el registro va a filtrar las vistas por tenant y prospecto. Antes de que se migre 0020, el portal tiene que fijar `app.prospect_uuid` en `PgRegistryReader` (rama de prospecto de `oneTimeCharges` y `prospectPayments`) y sacar `tenantsParaPanel` de `portal_reader`. Ver `hefesto-registro-cierre-5dic.md`.

## Revisión 6-dic 14:05 (carril de PR sin dueño)

```
Repo: Hefesto-spa/hefesto-portal
Estado inicial: #37 (Cliente SignuDoc) y #49 (página de subencargados) ya MERGEADOS a develop a las 16:57Z por otro
  carril, con la CI en verde en los 6 checks. Release #61 «Release: cliente SignuDoc (#37) y página de subencargados (#49)»
  abierta a las 16:58Z por ese mismo carril.
Qué hice: verificar y nada más. No mergeé #61: tiene dueño y está en curso. A las 17:05Z: OPEN/UNSTABLE, con Pint + Pest,
  TS + Vitest, Trivy y gitleaks en verde y Playwright E2E todavía corriendo.
PR: #37, #49 (mergeados por otro carril)   Release: #61 (abierta, de otro carril)
Producción: sin verificar desde este carril. Le toca a quien mergee #61 (isla-portal).
Qué quedó a medias: el merge de #61 y la verificación en isla-portal. Ojo: la variable de repo HEFESTO_REGISTRO_REF
  (ver el informe de hefesto-registro) mantiene la CI del portal contra el registro anterior a 0020.
```
