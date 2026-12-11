# hefesto-cotizador — cierre 5-dic-2026

```
Repo: hefesto-cotizador (Hefesto-spa/hefesto-cotizador, privado)
Estado inicial: rama local `main` (4f91620) sin equivalente en el remoto; `origin/develop` (02fa919) con
  114 commits de trabajo; 7 PR abiertas; `main` inexistente en el remoto.
Qué hice: fusioné a `develop` las 6 PR verdes (con `merge-gated.sh`, merge commit de 2 padres, rama conservada),
  creé la rama `main` que faltaba en el remoto, abrí el release `develop` → `main` (#28), esperé CI verde y
  fusioné a `main` con `AUTORIZAR_MAIN=1`. No hay despliegue: el repo no tiene isla configurada.
PR: #28 https://github.com/Hefesto-spa/hefesto-cotizador/pull/28
Merge develop: 7064fa54cbcd2e89d9e671a3a2c4fa2c558c0c33
Release main:  901378a48ac7eef247bb17045f16f728885c3614
CI: verde en el PR #28 (Pint + Pest, Política de workflows, Playwright E2E, Trivy, SBOM, gitleaks) y verde
  también en `main` después del merge (run 47595725672, conclusion=success, incluye el agregador «CI listo»).
Producción: no despliega. El workflow «Despliegue» se ejecutó y quedó `skipped` (falta `vars.DESPLIEGUE_ISLA=true`
  y no hay runner self-hosted `isla-hefestocotizador` en el repo). El build de Astro en `main` salió verde, pero el
  paso «Publicar directorio estático en Cloudflare Pages» quedó `skipped`: no están los secretos
  `CLOUDFLARE_API_TOKEN` / `CLOUDFLARE_ACCOUNT_ID`.
Qué quedó a medias: la PR #16 sigue abierta y bloqueada (ver abajo).
```

## Por qué `main` no existía en el remoto

El repo nació con `develop` como rama por defecto (`defaultBranchRef = develop`) y **nunca se liberó**: el remoto
tiene 30+ ramas y ni una `main`. La `main` local (4f91620, «Merge fix/cve-2026-126714-php-session») era el snapshot
del scaffold + el fix de CVE, y es **ancestro de `origin/develop`**: no había trabajo sin publicar en la `main`
local, sino una rama que nunca salió de la máquina.

Para poder hacer el release sin saltarme la regla «nada de push a `main` sin PR», se creó la referencia `main` en
el remoto **por la API de GitHub** (`POST /git/refs`) apuntando a ese mismo ancestro 4f91620 —crear la rama vacía de
historia no es publicar código— y a continuación se abrió el PR de release `develop` → `main` (#28), que es lo que
lleva el código a producción.

Efecto colateral de crear la rama: GitHub disparó la CI sobre el commit antiguo 4f91620 y salió en rojo
(`composer audit` y `Trivy`, porque ese snapshot aún tenía las dependencias vulnerables). Es ruido histórico
esperado: justo lo que arregla la release. La CI de `main` después del merge está **verde**.

## PR fusionadas a `develop` (todas con CI verde, merge commit de 2 padres)

| PR | Rama | Qué entra |
|---|---|---|
| #5 | `fix/docblock-lecturas` | el comentario del candado de `.env` ya no cuenta como lectura |
| #14 | `bugfix/phpstan-database` | PHPStan analiza `database/` y corrige 5 errores de tipos |
| #24 | `docs/permiso-tokens-headless` | rol propio `manage_headless_api_token` y por qué no `administrator` |
| #22 | `feature/githooks-regla-tags` | el pre-push rechaza tags salvo `HUMAN_OVERRIDE=1` |
| #9 | `feature/cotizacion-hardware-servicios` | **cotización con hardware y servicios**: API pública, migraciones, panel Filament, poda y formulario Astro/React (estaba en *draft*, se marcó *ready* y se fusionó) |
| #27 | `ci/sin-xeon` | CI fuera del Xeon, en `ubuntu-24.04` hospedado, con el agregador «CI listo» |

## Lo que quedó a medias: PR #16 (abierta, en *draft*)

`feature/adopcion-shared-1` — «Adoptar hefesto/laravel-shared 1.0 y hefesto/laravel-ui 1.0».

**Causa exacta del bloqueo:** la PR exige `hefesto/laravel-shared: ^1.0` y `hefesto/laravel-ui: ^1.0`, y **ninguno de
los dos paquetes tiene publicada una versión 1.0**. Los tags reales son `hefesto/laravel-shared` → v0.1.0, v0.2.0 y
`hefesto/laravel-ui` → v0.1.0, v0.2.0, v0.2.1. `composer install` no puede resolver `^1.0`, así que la CI de la PR
está en rojo (última ejecución del 23-nov) y además la rama quedó en conflicto con `develop` (el único conflicto es
`composer.json`).

Lo que **sí** se comprobó: el código que trae la PR (`app/Privacidad/VerificadorPorDocumento.php`, que implementa
`Hefesto\Shared\Privacidad\Contratos\VerificadorIdentidad` y usa `Privacidad\ResultadoVerificacion` y
`Contratos\TitularDeDatos`) **existe igual en `hefesto/laravel-shared` v0.2.0**, así que la functionality no depende
de la 1.0.

**Decisión que falta (de producto, no de código) — dos caminos:**
1. Publicar `hefesto/laravel-shared` v1.0.0 y `hefesto/laravel-ui` v1.0.0 en sus repos y rebasar la PR sobre
   `develop`; o
2. Bajar la restricción a `^0.2` (lo que hay publicado), rehacer `composer.lock` y revisar que los tres assets
   re-publicados de `public/vendor/hefesto-ui/` correspondan a la 0.2.1.

Mientras no se decida, la PR se deja abierta y sin tocar. El merge en `develop` está hecho con un solo conflicto
resoluble (`composer.json`: `filament ^5.12.2` + `laravel/framework ^13.45` de `develop` contra las versiones de
los paquetes), pero **no se resolvió** para no fixar por cuenta propia la versión de un paquete compartido por todo
el ecosistema.

## Otras notas

- **No se creó tag.** El repo no usa tags (no hay ninguno en el remoto) y su `CHANGELOG.md` es el historial del
  *scaffold*, no del cotizador. El `VERSION` sigue en `0.1.0`.
- **La CI corre en GitHub hospedado** desde el PR #27 (antes pedía el runner del Xeon). Secretos: `COMPOSER_GH_TOKEN`
  llega a la CI aunque no figure entre los secretos del repo (es un secreto de organización; la cuenta personal no
  puede listarlos, `403 admin:org`).
- Quedan 20+ worktrees viejos en `~/ai-worktrees/` de este repo (de carriles ya cerrados). No se tocaron: no
 entraban en el alcance y el protocolo prohibe borrar ramas.

---

## Cierre de PRs en borrador, 6-dic-2026 (tarde)

- **#16 «Adoptar hefesto/laravel-shared 1.0 y hefesto/laravel-ui 1.0» → (d), queda en borrador.** Bloqueos:
  1. **Dependencia**: pide `^1.0` de ambos paquetes, pero `hefesto-laravel-shared` solo tiene `v0.1.0` y `v0.2.0` (su PR #7 de la 1.0 está abierto) y `hefesto-laravel-ui` solo `v0.2.0`, `v0.2.1` y `v0.3.0`. Por eso la CI cae en Pint + Pest y Playwright: composer no resuelve `^1.0`.
  2. **Decisión de César** (lo dice el propio PR): riesgos de desplegar sobre una base con datos 0.x. Las columnas 0.x NOT NULL que la 1.0 no llena, `detalle` y `fundamento_resolucion` cifrados con otro formato, y triggers de la 1.0 que no se crean sobre tablas 0.x.
  3. Está `CONFLICTING` con `develop`. No vale la pena resolverlo antes de que existan los tags.

## Revisión 6-dic 14:05: PR #16 (carril de PR sin dueño)

```
Repo: Hefesto-spa/hefesto-cotizador
Estado inicial: #16 «Adoptar hefesto/laravel-shared 1.0 y hefesto/laravel-ui 1.0» en borrador desde el 23-nov,
  CONFLICTING con develop, CI en rojo (Pint + Pest, Política de workflows, Playwright E2E).
Clasificación: (d), falta un requisito externo y una decisión. Queda en BORRADOR.
Evidencia: git ls-remote --tags → Hefesto-spa/hefesto-laravel-shared: v0.1.0, v0.2.0; hefesto-laravel-ui: v0.1.0…v0.3.0.
  No existe 1.0.0 en ninguno: con ^1.0, Composer no resuelve, y de ahí el rojo.
Qué hice: un comentario en el PR con los bloqueos y los pasos para reanudarlo
  (https://github.com/Hefesto-spa/hefesto-cotizador/pull/16#issuecomment-7461290112). No toqué código.
Bloqueos:
  1. Tagear shared y ui 1.0.0 en Hefesto-spa (carril de los paquetes, que tiene otro dueño).
  2. Decisión de César sobre las bases con datos 0.x: columnas NOT NULL de 0.x que 1.0 no llena, detalle/fundamento_resolucion
     cifrados con otro formato y triggers de 1.0 que no se crean sobre tablas 0.x.
  3. Después: merge de develop en la rama (sin force-push) y composer.lock regenerado contra los tags.
Observación aparte: develop todavía declara en composer.json los repositorios https://github.com/buguenocesar92/hefesto-laravel-{shared,ui}.git
  (los paquetes ya viven en Hefesto-spa, la misma corrección que entró en el scaffold con el #245). No lo cambié: quedaba
  fuera del alcance de este PR.
```
