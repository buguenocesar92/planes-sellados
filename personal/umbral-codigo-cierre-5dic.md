# Cierre Hefesto — umbral-codigo (6-dic-2026)

```
Repo: umbral-codigo (Hefesto-spa/umbral-codigo, privado)
Estado inicial: repo recien creado, `main` y `develop` publicados, sin CI (ningun workflow en
  .github/workflows). Rama local `main` con 1 commit ya publicado (585af90 "Publica el proyecto
  como repositorio"). Working tree limpio, sin `node_modules`.
Que hice: agregue CI con dos jobs (Node 22 + pnpm: install --frozen-lockfile, lint, test y build;
  y gitleaks), y ajusto `eslint.config.mjs` para que `public/vendor/**` no se lintée con las
  reglas del proyecto. Publique.
  PR #1 a develop -> CI verde -> merge --merge. Release PR #2 develop -> main -> CI verde ->
  merge con AUTORIZAR_MAIN=1.
PR: #1 https://github.com/Hefesto-spa/umbral-codigo/pull/1   Merge develop: b1ee83072485a3fb3f7fc880ceb0f561be36c400   Release main: 855c1c3eed23927b042b1f1a97cbce36de3b2611
CI: verde en los cuatro runs.
  - PR #1, run 47602227758 (primer push) y 47602471232 (con el build agregado): job "Node 22
    (pnpm: lint y pruebas)" -> success, job "Escaneo de secretos (gitleaks)" -> success. Pasos del
    job Node: Descargar el codigo, Preparar Node 22, Activar pnpm (corepack), Instalar
    dependencias (pnpm install --frozen-lockfile), Lint (eslint), Pruebas (node --test), Compilar
    (vinext build) -> todos success.
  - Release PR #2 (develop -> main): checks SUCCESS.
  - Push a main, run 47603104959: completed/success (855c1c3).
  Evidencia local: `pnpm install --frozen-lockfile` -> exit 0 (36,5 s); `pnpm run lint` -> exit 0,
  0 errores y 17 avisos; `pnpm run test` -> exit 0, 25 pruebas, 0 fallos; `pnpm run build` ->
  exit 0; `gitleaks dir .` y `gitleaks git .` (v8.30.1, sha256 verificado) -> "no leaks found";
  workflow validado con yamllint y actionlint.
Produccion: no despliega desde GitHub. El repo no tiene workflow de despliegue ni secretos
  (`gh secret list` vacio). Es un sitio Next/vinext para Cloudflare: el despliegue es manual
  (wrangler / Cloudflare Pages) y no hay nada que verificar desde el CI.
Que quedo a medias:
  - `pnpm run db:generate` no se corre en CI: `drizzle-kit generate` escribe archivos de migracion
    en `drizzle/`, asi que no es una comprobacion (sale con codigo 0 aunque genere una migracion
    nueva).
  - Quedan 17 avisos de eslint (variables sin usar en `public/game.js`, `public/world.js`,
    `public/audio.js`, `public/guide-data.js`, `scripts/build-expedition-assets.mjs`,
    `services/realtime/server.mjs` y `tests/island.mjs`). No se tocan: no rompen nada y son del
    codigo del sitio, no de la CI. El lint no falla con avisos porque el script del repo no lleva
    `--max-warnings`.
  - No se creo etiqueta: el repo no usa tags (`gh api repos/.../tags` -> 0).
```

## Que se publico

| Archivo | Que hace |
|---|---|
| `.github/workflows/ci.yml` | Job `node` (Node 22, corepack, `pnpm install --frozen-lockfile`, `pnpm run lint`, `pnpm run test`, `pnpm run build`) y job `secretos` (`gitleaks` sobre arbol e historial). |
| `eslint.config.mjs` | `public/vendor/**` pasa a `globalIgnores`. |

Commits: `3ce0b19` (Agrega CI que corre lint y pruebas con pnpm) y `aa46ea9` (Agrega el build del
sitio al job de Node) sobre `feature/ci-node-pnpm-lint-test`, desde `origin/develop`.

## El problema del lint y como se resolvio

`pnpm run lint` (que es `eslint . --ignore-pattern dist --ignore-pattern .next`) salia con **exit 1
y 6560 problemas: 221 errores y 6339 avisos**. Al agruparlos por archivo:

```
112  public/vendor/expedition-vendor.js
 39  public/vendor/realtime-vendor.js
 36  public/vendor/three.module.js
 32  public/vendor/phaser.min.js
  2  public/vendor/tween.esm.js
```

**Los 221 errores estaban todos en `public/vendor/`**: bundles de terceros empaquetados tal cual
(three.js, phaser, colyseus, tween), con `alias de this` y `expresiones sin efecto` en el
codigo minificado. El codigo propio no tenia **ningun** error: solo 17 avisos de variables sin
usar.

La correccion no es relajar el lint: es que `public/vendor/**` no es codigo del proyecto, igual
que `.next/**`, `out/**` y `build/**`, que el mismo config ya ignoraba. Con eso, `pnpm run lint`
sale con exit 0, 0 errores y 17 avisos, y el lint sigue mirando todo el codigo propio.

## Por que `corepack` y `--frozen-lockfile`

- `pnpm` no viene en el runner de GitHub. `corepack enable` + `corepack prepare pnpm@11.25.0
  --activate` activan exactamente la version que fija `package.json` (`packageManager:
  pnpm@11.25.0`), sin depender de la que venga por defecto en la imagen. Con
  `COREPACK_ENABLE_DOWNLOAD_PROMPT=0` para que no quede esperando confirmacion.
- `--frozen-lockfile` hace que la instalacion salga del `pnpm-lock.yaml` versionado y no resuelva
  versiones nuevas por su cuenta: si el lockfile y el `package.json` no coinciden, el job se cae.

## Por que el build si entra

`pnpm run build` (vinext para Cloudflare) **no necesita servicios externos**: no pide D1, ni
wrangler en linea, ni credenciales. Verificado en local -> exit 0 y arbol de trabajo limpio. Como
detecta que el codigo deja de compilar, queda en el gate.

## Patron de la organizacion seguido

`Hefesto-spa/hefesto-bundle`: Node 22, `permissions: contents: read`, acciones clavadas al commit
(no al tag), gitleaks como job aparte con la descarga verificada contra el sha256 publicado,
`concurrency` para cancelar runs viejos de PR.
