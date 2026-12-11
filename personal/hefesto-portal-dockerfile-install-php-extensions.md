# hefesto-portal — fix del build: `install-php-extensions: not found` (exit 127)

- **Fecha:** 2026-10-31
- **Repo:** `buguenocesar92/hefesto-portal` (cuenta personal — KraftDo/Hefesto)
- **Rama de trabajo:** `bugfix/claude-dockerfile-install-php-extensions` → PR #14 → `develop`
- **Worktree:** `/tmp/ai-worktrees/hefesto-portal-dockerfile` (base `origin/develop` = `48be6dd`)
- **Slug del arquitecto:** `dockerfile-install-php-extensions`

## El defecto

La etapa `vendor` del `Dockerfile` arrancaba con `FROM composer:2` y ejecutaba
`RUN install-php-extensions ...`. La imagen oficial `composer:2` **dejó de traer
ese binario**: el build pasaba sólo porque la cache de GHA tapaba el cambio y,
al evictarse, moría con `install-php-extensions: not found` (exit 127),
bloqueando el despliegue.

**No es un CVE**: es un cambio de la imagen base.

## El arreglo

Una línea en `Dockerfile`, inmediatamente después del `FROM` de la etapa
`vendor`:

```dockerfile
COPY --from=mlocati/php-extension-installer:2.13.1@sha256:35821db0661308f64aa18483bb3af56bedc3b40090ff441ed961327d1ccbceb8 /usr/bin/install-php-extensions /usr/local/bin/install-php-extensions
```

Digest verificado contra el registro antes de escribirlo
(`docker buildx imagetools inspect mlocati/php-extension-installer:2.13.1` →
`sha256:35821db0661308f64aa18483bb3af56bedc3b40090ff441ed961327d1ccbceb8`).
Es el mismo arreglo ya validado en `muni-graneros/ferias` (PR #13).

Más dos tests de regresión en `tests/Feature/ComposerEnElBuildTest.php`:
digest exacto + orden `COPY`→`RUN`, y adyacencia exacta `FROM`→`COPY`.

## Verificación (local, con salida real)

| Comprobación | Resultado |
|---|---|
| Build de la etapa `vendor` **antes** del cambio | `install-php-extensions: not found` → **exit 127** |
| Build de la etapa `vendor` **después** | **exit 0**, 0 ocurrencias de `not found` |
| Test de adyacencia `FROM`→`COPY` | 1 passed (1 assertion) |
| Test de digest y orden | 1 passed (5 assertions) |
| Archivo de tests completo | **7 passed** (16 assertions) |
| Pint | passed |
| PHPStan nivel 8 (sin baseline) | `[OK] No errors` |
| `git diff --exit-code -- composer.lock` | exit 0 (sin cambios) |
| Escáner de secretos (strix-guard, pre-push) | `no leaks found` |

## Architecto

Codex planificó, revisó y re-planificó (plan v2). Aprobó en la ronda 6
(`APROBADO`, provisional) y la **confirmación cruzada** la dio Gemini
(`gemini-3.8-flash-high`, `VEREDICTO: APROBADO`) → salida 0.

## Publicación

- Commits: `8cec602` → `f5b6f4f` → `e2580f0` (rama
  `bugfix/claude-dockerfile-install-php-extensions`).
- PR: https://github.com/buguenocesar92/hefesto-portal/pull/14 → **MERGED**.
- Merge commit en `develop`: `6e40132` (2026-10-31 20:18 UTC).
- Push a `develop` **no dispara CI**: `ci.yml` y `desplegar.yml` escuchan
  `push: branches: [main]`, y `main` no existe en el remoto. Sólo corrieron
  los runs de `pull_request`.

## Pendientes (con causa)

1. **CI de la cuenta `buguenocesar92` caído**: los jobs de `ubuntu-latest` no
   reciben runner y mueren en 2 s (`runner_name: null`). Es de la cuenta, no
   del PR: desde el 29-oct 23:00 fallan todos los repos de la cuenta
   (incluido el PR #10 de este repo, abierto y en rojo por lo mismo). Requiere
   subir el límite de gasto/minutos de Actions de la cuenta.
2. **El workflow `Despliegue` no está registrado en GitHub**: la API
   (`/actions/workflows`) devuelve `total_count: 2` (sólo `ci.yml` y
   `consola.yml`), aunque `desplegar.yml` y `migrar.yml` existen en `develop`
   (confirmado con `contents/.github/workflows?ref=develop`, que lista los
   cuatro; y los dos YAML parsean bien). Ni `GET /actions/workflows/desplegar.yml`
   ni `/migrar.yml` existen, y no hay ninguna corrida histórica de «Despliegue»
   ni «Migrar». Sin registro no hay workflow que disparar. **Causa exacta sin
   determinar**: hay que mirarlo en la pestaña Actions del repo (o pedir a GitHub
   que reindexe). Todo indica que el despliegue NUNCA corrió por este camino, lo
   que también explica que el bug del `install-php-extensions` fuera visible
   como «build roto» sin que ningún workflow lo delatara.
3. **Variable `DESPLIEGUE_ISLA = false`**: el job de `desplegar.yml` exige
   `vars.DESPLIEGUE_ISLA == 'true'`.
4. **No existe rama `main` en el remoto**: `desplegar.yml` y el environment
   `produccion` sólo aceptan `refs/heads/main`; el pre-push del repo bloquea
   el push directo a `main` (hay que hacerlo por PR `develop`→`main`).
5. **Isla `portal` a medio aprovisionar**: en `infra-contabo`
   (`group_vars/contabo/vars.yml`) la imagen del anonimizador
   (`hefesto-anonimizador:0.1.0`) está marcada como «se carga A MANO en el
   dockerd de la isla… hoy nadie la ha cargado en Contabo», y sin ella el
   compose de producción no arranca. El DNS del apex `hefesto-studio.cl` sigue
   sirviendo el sitio estático anterior (comprobado: `/up` devuelve 200 con el
   HTML viejo, no la página de salud de Laravel).

Por todo esto **no se disparó el despliegue**: con esos prerrequisitos, el
`docker compose build` de la isla y el `up` no podrían terminar bien. El fix
queda mergeado en `develop`, listo para cuando la isla esté lista.
