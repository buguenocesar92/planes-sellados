# Cierre Hefesto — hefesto-activos-snipeit-mariadb (5-dic-2026, verificado el 6-dic)

Repo canónico: `Hefesto-spa/hefesto-activos-snipeit-mariadb` (privado en la organización).
Checkout de trabajo: `~/Dev/personal/mvp/hefesto-activos-snipeit-mariadb`; la publicación se hizo desde el worktree
`~/ai-worktrees/cierre-activos`, con la rama `feature/contrato-respaldo-activos`.

**Que hizo este carril (6-dic)**: **no faltaba ninguna release** (la release a `main` ya estaba
completa y con la CI en verde); se verifico que ninguna rama del remoto tuviera trabajo sin
integrar, se re-verifico la CI de `main` con evidencia de check-runs, se verifico Coolify y se
re-corrio la verificacion local (`docker compose config` y `bats tests/`) sobre el arbol publicado.
Queda **medido** (no tocado) un landmine de gitleaks, con la causa y el arreglo de una linea.

## Estado inicial

- Rama local con el trabajo pendiente: `coolify` (un commit: `chore: publica cambios locales pendientes`),
  forked de una base anterior de `develop` y **sin PR**: el gate local de ramas rechaza `coolify` y
  `plan/*`, solo admite `feature/*`, `bugfix/*`, `hotfix/*` y `release/*`.
- CI de esa rama: **en rojo** desde el 27-10-2026, en los seis kits, por la misma causa:
  la copia de `.github/workflows/ci.yml` que traia anclaba `trivy-action` en `v0.28.0`, que ya no
  resuelve en el runner (`Unable to resolve action \`aquasecurity/setup-trivy@v0.2.1\``).
  `develop` ya tenia esa correccion (`v0.36.0`) y las pasos condicionales: la rama lo regresaba.
- `develop` era 13-14 commits por delante de la rama pendiente; `main` estaba atras.

## Qué se hizo (carril anterior)

1. **Worktree aislado** desde `origin/develop` con la rama publica `feature/contrato-respaldo-activos`.
2. **Merge de la rama pendiente sobre `develop`**, resolviendo el conflicto de
   `.github/workflows/ci.yml` **a favor de `develop`** (el workflow ya corregido): la copia de la
   rama era anterior y rompia el paso de trivy.
3. **Verificacion local** antes de publicar:
   - `docker compose --env-file .env.example -f compose.yaml config --quiet` -> OK.
   - `bats tests/` -> 11 casos en verde.
   - `python3 -m py_compile scripts/*.py`, `shellcheck -S warning -x` y `bash -n` -> OK.
   - `gitleaks detect` con la version fijada en CI (v8.18.4) -> sin hallazgos.
   - gate de secretos del push (`strix-guard`) -> sin hallazgos en el rango empujado.
4. **Push por SSH** a `git@github.com:Hefesto-spa/hefesto-activos-snipeit-mariadb.git` y **PR a `develop`**, CI en verde.
5. **Merge a `develop`** con `--merge`.
6. **Release a `main`**: PR `develop` -> `main`, CI en verde, merge con
   `AUTORIZAR_MAIN=1 gh pr merge --merge` (lo exige el gate local `mavis-main-gate`).

## PR y merges

- PR a `develop`: **#6** — https://github.com/Hefesto-spa/hefesto-activos-snipeit-mariadb/pull/6
  (fusionado 2026-12-06T02:26:01Z, `6065d56f45b6a53674f74352190d80f74492e880`)
- PR de release a `main`: **#7** — https://github.com/Hefesto-spa/hefesto-activos-snipeit-mariadb/pull/7
  (fusionado 2026-12-06T02:29:06Z, `08b416ed633ef0a9713e2a161655c19ad845b75d`)

## CI

- PR a `develop`: `Compose, sintaxis, pruebas y secretos` **pass** y
  `Analisis de vulnerabilidades y secretos` **pass` (run `pull_request` y run `push`).
- PR de release a `main`: los mismos checks en **pass**.
- Locales: los mismos pasos ejecutados antes del push, en verde (ver arriba).
- **Verificado el 6-dic** (`GET /repos/Hefesto-spa/hefesto-activos-snipeit-mariadb/commits/main/check-runs`):
  - `Compose, sintaxis, pruebas y secretos` | completed | **success** | `08b416ed`
  - `Analisis de vulnerabilidades y secretos` | completed | **success** | `08b416ed`

## Verificación del 6-dic (segundo pase, este carril)

- **No faltaba ninguna release.** `compare/main...develop` -> `ahead_by: 0`, `behind_by: 1`: `main` es
  `develop` + el commit de merge de la release #7. Los checks de `main` estan todos en verde (arriba).
- **Ninguna rama del remoto tiene trabajo sin integrar**: para las 7 ramas remotas,
  `git rev-list --count origin/develop..<rama>` = **0**. Las ramas viejas quedan con su base
  anterior (por eso el diff las muestra distinto), pero no contienen commits que falten.
- **Checkout local limpio**: `git status -sb` -> `## coolify...origin/coolify`, sin cambios sin commitear.
- **Verificacion local del arbol publicado** (6-dic, sobre el `origin/develop` de este kit, no sobre el
  checkout viejo que esta en la rama `coolify`/`plan/*`):
  - `docker compose --env-file .env.example -f compose.yaml config --quiet` -> **OK**.
  - `bats tests/` -> **todo en verde** (11 casos).
- **Coolify** (API con el token de `~/.config/coolify/token` contra `http://10.77.0.1:8000`, por VPN):
  `applications` = **0**, `databases` = **0**, `services` = 1 -> `supabase` (`running:healthy`, la
  instancia compartida del plan de MVPs, no es de este kit), `projects` = 2 (`My first project`,
  `hefesto`) ambos con 0 recursos. **Este kit no esta desplegado.**
- **El repo no despliega desde GitHub**: en `.github/workflows/` solo existe `ci.yml` (mas el CodeQL
  que GitHub agrega); no hay `imagen.yml` ni workflow de despliegue. El alta en Coolify es manual
  segun el README (aplicacion desde el repo con Docker Compose, rama de despliegue, dominio al
  puerto interno y las variables del `.env.example` en Environment Variables).

## Qué quedó a medias

- **Nada del alcance de la rama pendiente**: el commit entra integro y con su suite de pruebas.
- **Sin despliegue en Coolify**: es el estado previo, no un efecto de este cierre (el kit se
  entrega como paquete; el alta en Coolify la hace una persona).
- **Este repo NO tiene el landmine de gitleaks**: su `.gitleaks.toml` declara solo la forma
  `[allowlist]`, que es la que leen 8.18.4 (la version fijada en la CI) y la que aceptan 8.19+.
  Medido el 6-dic con gitleaks 8.30.1: carga bien y no encuentra hallazgos.
  Es el modelo a seguir en los otros cinco kits del grupo.

