# hefesto-signudoc — cierre 5-dic-2026

## Estado inicial
- Rama local `feature/puente-hefesto` (8 commits por delante de `origin/develop`), ya publicada pero **sin PR de trabajo** (solo el PR abierto de ImgBot).
- **GitHub Actions estaba deshabilitado a nivel de repositorio** (`enabled: false`): 0 runs históricos, la CI no podía correr nunca.
- Sin protección de rama en `main` ni en `develop`; sin tags en el remoto (los tags locales vienen del import de SignuDoc upstream).
- `origin/develop` = `origin/main` = `4719e6e` (Release 0.9.2).

## Qué hice
1. **Habilité Actions** en el repo (`PUT /repos/Hefesto-spa/hefesto-signudoc/actions/permissions`, `enabled=true`) y reabrí el PR #2 para disparar la primera ejecución.
2. **Leí los 8 commits** y además el trabajo de auditoría que estaba commiteado en un worktree (`fix/auditoria-puente`, 5 commits sobre la misma rama): SIG-01 (la rotación por API exige el secreto de rotación del tenant) y SIG-02 (la evidencia distingue el hash registrado al firmar del hash del archivo guardado). Lo integré en la rama.
3. **Completé el hueco del OTP** (TDD): `POST /api/v1/templates/{id}/envelopes` se saltaba la regla que sí exige `POST /envelopes`; una llave de tenant dejaba a los firmantes firmar con el solo enlace. Ahora la regla vive en la capa de la API (`createEnvelopeFromTemplateForApi`) y el test nuevo (`src/lib/api/tenant-templates.dbtest.ts`) falla si se revierte el arreglo (comprobado).
4. **Subí `typescript-eslint` a 8.74.0** (minimatch 11.0.9), que cierra los avisos moderados del lint; solo cambia el lock de desarrollo.
5. PR a `develop`, CI verde, merge `--merge`; luego PR `develop` → `main`, CI verde, merge con `AUTORIZAR_MAIN=1`.
6. Documenté la regla del OTP en `docs/hefesto/api-puente.md` y en el OpenAPI.

## Resultado
- **PR a develop**: #2 «Puente Hefesto: multi-tenant por API key, webhooks aislados, evidencia, S3, Docker y auditoría SIG-01/SIG-02» — https://github.com/Hefesto-spa/hefesto-signudoc/pull/2 — **MERGED**, merge `7a75ce8e1e352baf97b2dee97a0510445e8d2c6f`.
- **Release a main**: PR #3 «Release: puente Hefesto multi-tenant, auditoría SIG-01/SIG-02 y OTP en plantillas» — **MERGED**, merge `eb560350e65147872522b31afbb425b8e9cbf924`.
- **Tag**: **no**. El remoto no tiene ningún tag (solo los locales del import de SignuDoc upstream), así que el repo no usa tags; `release-artifacts.yml` queda sin gatillo (necesita una *release* de GitHub, decisión del dueño).

## CI (evidencia)
- PR #2, commit `90770dc`: «Typecheck, lint, unit tests, build» **pass (2m25s)** y «End-to-end test» **pass (7m59s)**. CodeQL y Dependency audit quedaron **skipped** por su propia guarda (`if: github.repository == 'NYLLON-SOFTWARE/SignuDoc'`).
- PR #3 (release): «Typecheck, lint, unit tests, build» **pass (2m39s)** y «End-to-end test» **pass (8m58s)**.
- Local: typecheck y lint sin errores (0 errores, 8 avisos preexistentes), **607** pruebas unitarias y **461** contra Postgres 17 efímero, build de producción sin errores.

## Producción
- **No despliega desde GitHub.** No hay workflow de despliegue en el repo (solo CI, CodeQL, auditoría de dependencias, Scorecard, artefactos de release y el que trae releases de SignuDoc). La propuesta de islas en Contabo queda escrita en `docs/hefesto/contabo.md`, **sin aplicar**: hay que crear la isla `firma` (app) y `firma-datos` (Postgres 17 + S3 compatible) en `infra-contabo`, con los secretos por sops.

## Qué quedó a medias
- **Rutas admin sin filtro de tenant**: `GET /api/admin/webhooks/{id}/deliveries` y `POST /api/admin/webhooks/deliveries/{id}/resend` no separan los endpoints de tenant de los de la instalación. Solo las ve un administrador, así que no es fuga entre tenants, pero es la vía por la que el operador de la instalación puede ver payloads de clientes. No lo toqué: el modelo de diseño elegido deja al administrador de la instalación como dueño de todos los tenants.
- **Test de integración del driver S3** (`src/lib/services/storage/s3.s3test.ts`, contra un S3 real): no corre en la CI porque la CI no levanta un S3; el driver está cubierto por pruebas unitarias con un `fetch` falso (`s3.test.ts`).
- **Nada desplegado** (ver arriba).

## Notas
- El trabajo publicado es el puente multi-tenant completo y el hueco del OTP quedó cerrado con TDD; lo que queda son los tres puntos de arriba, ninguno bloqueante para el uso del servicio.

## Revisión del 6-dic-2026 (carril que tomó el relevo)

La línea del encargo ya estaba publicada y fusionada el 5-dic (PR #2 → `develop`, `7a75ce8e`; PR #3 → `main`,
`eb560350`). Este carril verificó ese estado, cerró el único PR que quedaba abierto y comprobó el despliegue.

### Estado inicial verificado
- `origin/develop` = `7a75ce8e`, `origin/main` = `eb560350`, **mismo contenido** (`git diff origin/develop
  origin/main` vacío). Los 8 commits de `feature/puente-hefesto` ya estaban dentro: la rama quedó 1 commit detrás
  de `develop` (el propio merge) y **0 por delante**.
- **PRs abiertos: 1**, el #1 de ImgBot («Optimize images», 27-nov, sin CI porque Actions estaba deshabilitado
  ese día). Ramas remotas sin fusionar: `imgbot` y `chore/deps-20261128`.
- **CI**: verde en los dos merges (`CI | main | eb560350 | success`, `CI | develop | 7a75ce8e | success`).

### Qué hice
1. **Cerré el PR #1 del bot, pero no su contenido**: la rama `imgbot` nació sobre el `main` del 27-nov y quedó
   **5.254 líneas por detrás** de `develop`: no incluye el puente Hefesto, así que la CI que se dispararía al
   fusionarla validaría un árbol que no se publica. Rebaseé **el mismo commit del bot** (`3ed4bd2`, intacto) sobre
   `develop` en la rama `feature/optimiza-imagenes-imgbot` (`develop` no había tocado ninguna de esas 14 rutas
   desde el ancestro común: el cherry-pick entró limpio) y cerré el #1 con la explicación.
   - **PR a `develop`**: #4 «Optimiza las imágenes de la documentación (el mismo cambio del PR #1 del bot, sobre
     develop)» — https://github.com/Hefesto-spa/hefesto-signudoc/pull/4 — **MERGED**, merge
     `6233328d77d27375283f2dcd63255eeea41247ec`.
   - **Release a `main`**: PR #5 «Release: imágenes de la documentación optimizadas (10,55 % menos) sobre la línea
     del puente Hefesto» — **MERGED** con `AUTORIZAR_MAIN=1`, merge `581ccdb7bb5d92d6a9ee1afff2633ba5671592f3`.
   - `main` y `develop` quedan con **el mismo contenido** y **0 PRs abiertos**.
2. **Revisé `chore/deps-20261128` y no lo publiqué**: su commit de `typescript-eslint` a 8.74.0 **ya está en
   `develop`** (`package-lock.json` idéntico en ambos) y lo único que aporta de más es el plan del arquitecto
   (`.superpowers/minimax/deps-20261128/plan.md`), que por regla no se versiona. **No se borró la rama.**

### CI (evidencia)
- PR #4 (→ `develop`), run 47629428861: «Typecheck, lint, unit tests, build» **success** y «End-to-end test»
  **success** (24 pruebas de Playwright en 5m5s). CodeQL, «Dependency audit», «npm audit» y Scorecard quedan
  **skipped** por su propia guarda (solo corren en el upstream `NYLLON-SOFTWARE/SignuDoc`).
- PR #5 (release, → `main`), run 47630346452: **success** en los dos trabajos.
- Tras el merge, la CI de `main` (`581ccdb7`, disparada por el push) también quedó **success** en los dos trabajos.

### Producción
- **No despliega desde GitHub**, y sigue sin despliegue: los workflows del repo son CI, CodeQL, «Dependency
  audit», Scorecard, «Release artifacts» y «Update SignuDoc»; **no hay ninguno de despliegue**. La propuesta de
  islas en Contabo está escrita en `docs/hefesto/contabo.md` y **no aplicada** (el texto lo dice: «Propuesta, no
  aplicada»): falta crear las islas `firma` y `firma-datos` en `infra-contabo` con los secretos por sops, y elegir
  el S3 compatible (MinIO, SeaweedFS o Garage).

### Qué quedó a medias
- Lo del 5-dic que sigue vigente: las rutas admin sin filtro de tenant (decisión de diseño, no un hueco de
  trabajo), el test de integración del driver S3 (existe y corre contra un S3 real, pero **la CI no levanta un S3**,
  así que `npm run test:s3` no se ejecuta allí) y que nada está desplegado.
- **Lo que se puede cerrar y quedó anotado**: para que la CI ejercite el driver S3 basta un service container
  (SeaweedFS, como en las corridas locales) en el job «End-to-end test» y `npm run test:s3` con
  `S3_TEST_ENDPOINT`; no se hizo en este carril porque es un cambio de infraestructura de CI, no trabajo a medias.
