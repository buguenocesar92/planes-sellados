# Bloqueo: falta `isla-ghcr-sin-runner-r3` en `origin/develop`

Fecha: 2026-12-07. Constructor MiniMax, slug `aislar-backoffice-de-api`.
Worktree: `/home/cesar/ai-worktrees/hefesto-cotizador-aislar-backoffice`, rama `bugfix/aislar-backoffice-de-api`.

## Motivo

El **guard de dependencia de la Tarea 0** del plan sellado
(`/home/cesar/ai-worktrees/hefesto-cotizador-aislar-backoffice/.superpowers/minimax/aislar-backoffice-de-api/plan.md`,
líneas 67-68) exige que la r3 (`isla-ghcr-sin-runner-r3`) ya esté en HEAD. **No está**: `origin/develop`
está en `a3112445c94b0feabd0fc82375fec20d30ddf001`, que es exactamente la base desde la que se creó el
worktree ("Worktree creado el 6-dic desde `a311244` (develop sin la r3)"), y `git merge --ff-only origin/develop`
responde "Ya está actualizado".

## Error literal

Guard de la Tarea 0 (comando exacto del plan), ejecutado desde la raíz del worktree:

```
GUARD_EXIT=1
```

Condición por condición (las seis fallan):

```
FALLA : test -f .github/workflows/imagen.yml
FALLA : test ! -e .github/workflows/desplegar.yml
FALLA : ! grep -q cloudflared-admin docker-compose.endurecido.yml
FALLA : grep -q ISLA_PUERTO_ADMIN docker-compose.endurecido.yml
FALLA : test -f docker/postgres-rol-app/10-rol-de-aplicacion.sh
FALLA : grep -q 'aislar el backoffice de la api' README-despliegue.md
```

El plan dice literalmente: «si algo falla, `bloqueo.md` «falta isla-ghcr-sin-runner-r3 en develop» y PARA».

## Estado real de la r3 (leído, no tocado)

- Rama `ci/isla-ghcr-sin-runner` en `/home/cesar/ai-worktrees/hefesto-cotizador-isla-ghcr`: **cero commits
  propios** sobre `origin/develop` (`git log --oneline -1 origin/develop..HEAD` sale vacío). Su trabajo está
  **sin commitear** en el working tree de ese worktree (`git status --short` muestra `?? .github/workflows/imagen.yml`,
  `D .github/workflows/desplegar.yml`, `D .github/workflows/migrar.yml`, `A docker/postgres-init/10-rol-de-aplicacion.sh`,
  `?? tests/Feature/RolDeAplicacionPostgresTest.php` y seis tests modificados).
- El `ESTADO.md` de la r3 dice: «PAUSA hasta el jueves por orden de César (vía dev-8e, 2026-12-06). Solo se iteran
  planes y críticas; nada de construir, revisar código ni CI» y «Árbol r2 sin commitear... Sin constructor en curso».
- No hay PR de la r3: `gh pr list -R Hefesto-spa/hefesto-cotizador` no muestra ninguno con `imagen.yml`,
  `ISLA_PUERTO_ADMIN` o `isla-ghcr`; el más reciente es el #30 (release).
- `git rev-list --all -- .github/workflows/imagen.yml`, `-- docker/postgres-rol-app/10-rol-de-aplicacion.sh` y
  `-- tests/Feature/RolDeAplicacionPostgresTest.php` salen **vacíos**: ningún ref del repo contiene esos artefactos.
- Los seis artefactos del guard son todos productos de la r3 (apariciones en su plan:
  `imagen.yml` 25, `ISLA_PUERTO_ADMIN` 7, `postgres-rol-app` 12, `aislar el backoffice de la api` 3,
  `Una API comprometida` 1, `cloudflared-admin` 11).

## Por qué no se puede construir igual sobre esta base

El script de la Tarea 1 (plan, líneas 248-391) se ejecutó sobre una **copia desechable fuera del repo**
(`/home/cesar/ai-worktrees/_scratch-aislar-r2/`, sin tocar el worktree) para obtener el error literal:

```
Traceback (most recent call last):
  File "/home/cesar/ai-worktrees/_scratch-aislar-r2/plan_script.py", line 138, in <module>
    assert len(patron.findall(t)) == 1, len(patron.findall(t))
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: 0
```

Es el paso 7 del script (README): la frase que debe reemplazar
(«Una API comprometida llega a `backoffice:8000` por `net-data-vault`...») **la escribió la r3** y en esta base no
existe (`grep -c 'Una API comprometida' README-despliegue.md` → 0; `grep -c 'aislar el backoffice de la api'` → 0).

Los pasos 1-6 (compose) sí corrieron sobre esa copia, y el compose resultante muestra por qué **no** se puede
seguir sin la r3: el plan exige que `net-private-admin` tenga **solo** al backoffice, pero en esta base
`cloudflared-admin` sigue en ella y **la r3 es quien lo borra** (guard: `! grep -q 'cloudflared-admin'`):

```
miembros de net-private-admin = ['backoffice', 'cloudflared-admin']   <-- el test del plan exige ['backoffice']
```

Además el guard espera `net-private-admin` **sin** `internal` («sin `internal`: `net-public-edge`,
`net-private-admin`, `net-egress` (como dejó la r3 las que ya existían)», plan línea 400), y en esta base tiene
`internal: true`. `ISLA_PUERTO_ADMIN` (el puerto publicado del panel, que el plan usa como par del backoffice) tampoco
existe todavía: lo introduce la r3.

Es decir: la Tarea 1 **es** la r3 aplicada encima. Sin la r3 en HEAD, sus aserciones no pueden quedar en verde
(`cloudflared-admin` en `net-private-admin`, `net-private-admin` interna, `ISLA_PUERTO_ADMIN` ausente), y el README
que hay que reescribir no tiene la frase de origen.

## Lo que sí se pudo dejar preparado (sin commit; el árbol quedó limpio)

- **Test de la Tarea 1 escrito y verificado rojo**: `tests/Feature/BackofficeAisladoDeLaApiTest.php`, literal del
  plan (8 casos), hoy en
  `.superpowers/minimax/aislar-backoffice-de-api/BackofficeAisladoDeLaApiTest.php.pendiente` (fuera de `tests/`
  a propósito: `tests/Feature/BackofficeAisladoDeLaApiTest.php` es donde lo quiere el plan, pero commitear un test
  rojo sin su implementación deja el PR en rojo; al reintentar con la r3 en HEAD, se copia a `tests/Feature/`).
  Rojo: `bash $S/verificar.sh aislar-backoffice-de-api 1 --rojo '<pest BackofficeAisladoDeLaApiTest>'` →
  **exit 0** (el comando falló: `Tests: 8 failed (9 assertions)`), que es lo que el plan exige («8 rojos»).
- **Diff del compose que produce el script del plan, guardado como evidencia**:
  `.superpowers/minimax/aislar-backoffice-de-api/compose-r2-sin-r3.diff` (145 líneas). Aplicado sobre una base sin la
  r3 deja **7 de los 8 casos en verde**; el único rojo es
  «el backoffice confía solo en net-private-admin y la api solo en net-api-core», porque `cloudflared-admin` sigue
  en `net-private-admin` (`['backoffice', 'cloudflared-admin']` frente a `['backoffice']` que exige el test).
  Ese cambio de pertenencia **lo hace la r3** (que borra `cloudflared-admin`), no este slug.
- Con ese mismo diff, la suite focal existente se rompe en **3 casos** (los que la Tarea 1, punto 5, tiene que
  actualizar: `DespliegueEndurecidoTest` ×2 y `DocumentacionDelDespliegueEndurecidoTest` ×1), porque sus valores
  esperados son los **de la r3** (seis islas, `net-observability`, `cloudflared-admin` en el sitio).
  Al final se restauró el compose a la base (`git checkout -- docker-compose.endurecido.yml`), así que **no** queda
  ningún cambio a medio hacer en el worktree: `git status --short` sale vacío.

## Qué sí quedó hecho (Tarea 0, sin commit)

- `git fetch origin develop` + `git merge --ff-only origin/develop`: «Ya está actualizado» (HEAD = `a3112445`).
- `git status --short -- . ':!.superpowers'` vacío (árbol limpio).
- `git rev-parse HEAD > .superpowers/minimax/aislar-backoffice-de-api/base.txt` → `a3112445c94b0feabd0fc82375fec20d30ddf001`.
- `vendor` copiado con `cp -a --reflink=auto` desde `/home/cesar/ai-worktrees/hefesto-cotizador-politica/vendor`
  (mismo `composer.lock`, verificado con `cmp -s`); nunca `ln -s`.
- Línea base de la suite focal (los siete archivos que existen en esta base; los dos de la r3 no existen todavía):
  `bash $S/verificar.sh aislar-backoffice-de-api 0 '<pest>'` → **exit 0**, 113 warnings por `file_get_contents`
  del archivo de entorno local ausente (esperados, el plan dice que no se silencian), 1075 aserciones.
  Con los dos archivos de la r3 incluidos, pest falla con `INFO Test file "tests/Feature/BackofficeAisladoDeLaApiTest.php" not found.`
  (exit 2), como es lógico: ese archivo es el test nuevo de la Tarea 1 y `RolDeAplicacionPostgresTest.php` es de la r3.

## Verificaciones que corrieron (códigos de salida reales)

| Verificación | Salida |
|---|---|
| Guard de la Tarea 0 (6 condiciones) | **1** (las 6 fallan) |
| Suite focal en la base (7 archivos que existen) | **0** (113 warnings por el `.env` local ausente, 1075 aserciones) |
| Suite focal del plan (con los 2 archivos de la r3) | **2** (`Test file "tests/Feature/BackofficeAisladoDeLaApiTest.php" not found.`) |
| Rojo del test nuevo (Tarea 1, punto 3) | **0** (`--rojo`: el comando falló con 8 rojos, como pide el plan) |
| Con el compose del plan aplicado, el test nuevo | **1** (1 rojo de 8: `cloudflared-admin` en `net-private-admin`) |
| Con ese compose, la suite focal existente | **1** (3 rojos: los 3 tests que la Tarea 1 debe actualizar) |
| `red-team-fuzzer .` | **0** (0 ALTO, 0 MEDIO) |
| `universal-pattern-detector --with-semgrep .` | **0** (0 ALTO, 0 MEDIO, 0 BAJO) |
| Compuerta final del plan (árbol limpio + 1 commit, sin merges) | **1** (no hay commit: la Tarea 1 está bloqueada) |
| `revisar` con `ARQUITECTO_CADENA=minimax` | **1** — `BLOQUEO: MiniMax no pudo cumplir el plan (…/bloqueo.md). Corrige el plan y vuelve a sellar (o planificar).` |

Sobre `revisar`: el código 1 es el de la guarda de `bloqueo.md` (`claude-arquitecto.sh:1131-1135`), que corta **antes**
de la compuerta de zonas sensibles y **sin gastar modelo**. No es el 5 de zona sensible; es el corte por bloqueo
explícito, que es lo correcto aquí: el slug no se puede aprobar porque la dependencia no está. La zona sensible
(no se toca en este intento) se resolvería en la ronda que sí llegue a esa guarda.

## Qué falta y por quién

Que `isla-ghcr-sin-runner-r3` se construya, comite y fusione en `origin/develop`. La r3 está en PAUSA por orden de
César hasta el jueves (2026-12-10) según su `ESTADO.md`, y su árbol está sin commitear. Cuando la r3 entre en
`develop`, este slug puede arrancar: `git fetch origin develop && git merge --ff-only origin/develop` y reintentar
la Tarea 0 (el guard y la suite focal, ahora con los ocho archivos).

Alternativa si César decide que la r3 no se construye: replanificar este slug sobre la base actual, lo que exige
decidir explícitamente qué se hace con `cloudflared-admin` (el plan asume que la r3 lo borra y que el par del
backoffice pasa a ser la puerta de enlace de `net-private-admin` con `ISLA_PUERTO_ADMIN`) y con la frase del
README que hoy no existe.
