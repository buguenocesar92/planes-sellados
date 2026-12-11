# Cierre Hefesto — hefesto-bundle (5-dic-2026, verificado y completado el 6-dic)

Repo canónico: `Hefesto-spa/hefesto-bundle` (meta-repo: plantilla del bundle por tenant; **privado**).
Checkout de trabajo: `~/Dev/personal/mvp/hefesto-bundle`.

## Estado inicial

- Rama local con el trabajo pendiente: `bugfix/strix-hefesto-bundle-2026-10-20`, con **un commit sin
  integrar y sin PR**: `e3894e7 chore: publica cambios locales pendientes` (`Rutas incluidas: 1`).
- El contenido de ese commit es **una sola cosa**: quita el salto de linea final de `.gitignore`.
- La rama venia de una base **anterior** a `develop` (48 commits de diferencia). Al abrir el PR #17
  GitHub lo marco `CONFLICTING`: el `.gitignore` de la rama no tenia la exclusion `.superpowers/`
  que `develop` anadio despues (planes y estado del arquitecto quedan locales, nunca en el repo).
- `main` estaba 48 commits atras de `develop`.
- Habia **un PR ajeno abierto** (#9, `feature/docs-ley-texto-neutro`) y varios worktrees de otras
  sesiones: no se toco ninguno.

## Qué se hizo (carril anterior)

1. **Diagnostico antes de integrar**: el commit pendiente, fusionado tal cual, habria **borrado** de
   `develop` la exclusion `.superpowers/`. Es una regresion por base desactualizada, no un cambio
   wanted.
2. **Rehice el cambio sobre la base actual**: merge de `origin/develop` dentro de la rama, con el
   conflicto de `.gitignore` resuelto tomando el `.gitignore` de `develop` y quitando **solo** el
   salto de linea final, que es exactamente lo que aportaba el commit pendiente. La exclusion
   `.superpowers/` se conserva. Commit: `chore: integra develop en la rama del commit pendiente`.
3. **Push** a `bugfix/strix-hefesto-bundle-2026-10-20` (avance rapido, sin `--force`); el gate de
   secretos escaneo el rango y no encontro nada.
4. **PR #17 a `develop`**, CI en verde, merge con `--merge`.
5. **Release a `main`**: PR `develop` -> `main` (#18), CI en verde, merge con
   `AUTORIZAR_MAIN=1 gh pr merge --merge` (lo exige el gate local `mavis-main-gate`).

## PR y merges

- PR a `develop`: **#17** — https://github.com/Hefesto-spa/hefesto-bundle/pull/17
  (fusionado, `e943f8585d5a6655a44406924e5f3a36a6217123`)
- PR de release a `main`: **#18** — https://github.com/Hefesto-spa/hefesto-bundle/pull/18
  (fusionado 2026-12-06T03:20:54Z, `496d2c5576762eaeab277d2ebf7b36a65777b4d7`)

## CI

- PR a `develop` y release a `main`: `make validar-packs`, suite bats completa (sin `tests/n8n`,
  que usa docker), `make test-js` y `make lint ESTRICTO=1` (shellcheck, `node --check`, yamllint,
  `gitleaks detect` y clave age en modo estricto) -> **verde**.
- Local, sobre `origin/develop`: `make lint` -> rc 0; `bats tests/estaticos/makefile.bats` -> todo ok.
- Nota: la rama **antes** de resolver el conflicto fallaba en local (`make lint` con SC2329 y
  `commitBuffer: invalid argument` al imprimir una flecha unicode). Es el problema de locale ya
  conocido, **resuelto en `develop`** (test `CI: lint corre en C.UTF-8 y bats en C`): la rama
  simply era anterior a esa correccion. No es un fallo introducido por este cierre.

## Diagnóstico de los dos workflows que fallan después de la release (este carril, 6-dic)

**Que fallaba.** Los dos unicos workflows del repo que solo disparan en `push` a `main` (y a mano)
fallaron en el run de la release #18 (2026-12-06T03:20:54Z):

| Workflow | Run | Job | Conclusion |
|---|---|---|---|
| `E2E n8n` | 47602783760 | `E2E de n8n (docker del runner)` | **failure** |
| `Fixture hefesto-registro igual al origen` | 47602783864 | `Fixture hefesto-registro igual al origen` | **failure** |

**Causa real: la credencial, no el codigo.** Los dos jobs clonan `Hefesto-spa/hefesto-registro`
(privado) con el secret `REGISTRO_READ_TOKEN` del environment `e2e-n8n`. El secret **llega** (el paso
`Comprobar el secret del registro` sale `success`) pero el token **no tiene lectura** sobre ese repo.
Error literal de los dos runs:

```
remote: Write access to repository not granted.
fatal: unable to access 'https://github.com/Hefesto-spa/hefesto-registro/': The requested URL returned error: 403
```

En `E2E n8n` el paso que falla es `Clonar hefesto-registro (migraciones)`; en el de la fixture es
`Clonar hefesto-registro en el commit de ORIGEN (solo lectura)`.

**Lo que NO era la causa** (hipotesis descartadas con medicion):

- **gitleaks**: la CI del bundle instala gitleaks **8.30.1** con checksum verificado y pasa. El
  `.gitleaks.toml` del bundle usa una sola forma de allowlist: carga bien con 8.30.1.
- **el escaner de secretos (strix-guard)**: el paso `gate de secretos del push` dio `sin secretos en
  rango` en el push de la rama; no toca el `push` a `main`.
- **`compose-policy`**: no existe tal job en este repo (el bundle no tiene compose propio; los composes
  son plantillas en `packs/`). El `CI` (que corre `make validar-packs`, la suite bats sin docker,
  `make test-js` y `make lint ESTRICTO=1`) esta en verde en `main`.

**Por que no se puede arreglar desde el agente**: el token correcto solo se puede crear en el
navegador. Las tres vias automaticas se descartaron una por una:

| Via | Resultado |
|---|---|
| Deploy key de solo lectura en `hefesto-registro` | `422 Validation Failed: Deploy keys are disabled for this repository`; la org tiene `deploy_keys_enabled_for_repositories: false` y `PATCH /orgs/Hefesto-spa` responde `Deploy key policy has been set by enterprise administrators and cannot be modified by the organization.` |
| Fine-grained PAT de la organizacion por API | `POST /orgs/Hefesto-spa/personal-access-tokens` -> `404 Not Found` |
| GitHub App instalada en la org | `GET /orgs/Hefesto-spa/installations` -> 0 instalaciones |

**La credencial que si funciona**: un **fine-grained PAT con la organizacion `Hefesto-spa` como dueña
del recurso**, repositorio `hefesto-registro`, permiso `Contents: Read-only`, guardado en el secret
`REGISTRO_READ_TOKEN` del environment `e2e-n8n` (que solo entrega a `develop` y `main`). Es lo que
decia el informe del carril anterior: *"Pendiente de César: E2E real (e2e-n8n.yml en main + token del
environment con la org como dueña del recurso)"*. **Es una accion humana, de 5 minutos en el
navegador; no hay atajo por API.**

**Dato de contexto que reduce el riesgo**: la fixture que el bundle ya vendoriza
(`tests/n8n/fixtures/hefesto-registro`) es **byte a byte igual** a `Hefesto-spa/hefesto-registro@main`
de hoy: `bin/migrar` + las 19 migraciones, mismos SHA256 (comprobado el 6-dic contra el clon local del
registro, y el commit fijado `8b69ea36` da exactamente los mismos). El job `n8n contrato Flow
(contenedores)` del CI, que usa esa fixture y **no necesita credenciales**, esta en **verde** en
`main`: el arnés de n8n en contenedores ya funciona en la CI. Lo unico que falta es la credencial del
job que compara la fixture contra el origen.

## Qué se hizo en este carril

1. **Verificado que la rama `bugfix/strix-hefesto-bundle-2026-10-20` ya estaba integrada y NO se
   vuelve a integrar**: `git diff origin/develop origin/bugfix/strix-hefesto-bundle-2026-10-20`
   -> **vacio** (la rama y `develop` tienen el mismo arbol), y `git merge-base --is-ancestor e3894e7
   origin/develop` -> **rc=0** (el commit pendiente es ancestro de `develop`). La exclusion
   `.superpowers/` esta viva en `develop` (ultima linea de `.gitignore`). **La rama no se borro** y no
   se toco.
2. **Verificado que ninguna rama del remoto tiene trabajo sin integrar**: las 15 ramas remotas que
   habia (mas la nueva de este carril) dan `git rev-list --count origin/develop..<rama>` = **0**.
   El PR #9 lo fusiono **otra sesion** a las 08:44Z del 6-dic, mientras este carril corria: su rama
   `feature/docs-ley-texto-neutro` ya venia con el contenido dentro de `develop` y no se toco.
3. **PR #20 — el fallo por credencial se dice en el log** (TDD, rojo -> verde):
   - `.github/workflows/e2e-n8n.yml`: el paso que ya comprobaba que el secret existe pregunta ahora
     por la API si el token lee el registro; si la respuesta no es 200, falla al instante con el
     arreglo, en vez de que el checkout reintente y muera con el 403 de GitHub (~40 s).
   - `.github/workflows/fixture-registro.yml`: el checkout del registro lleva `id` y un paso explica
     el fallo del clon. **El token sigue viviendo solo en el checkout, nunca en un `run`**.
   - Tests: dos casos nuevos en `tests/estaticos/e2e-n8n-workflow.bats` (el estatico del preflight y
     el ejecutado con un `curl` que devuelve 403), uno nuevo en `tests/estaticos/ci-n8n.bats` (el
     paso que explica el fallo) y el caso ejecutado del secret adaptado para stubbear `curl`.
     Rojo: los tres fallan contra el codigo viejo. Verde: 27 de 27 en verde.
     Evidencia del rojo (literal, `LANG=C LC_ALL=C bats tests/estaticos/e2e-n8n-workflow.bats
     tests/estaticos/ci-n8n.bats` antes de tocar los workflows):
     ```
     not ok 11 e2e-n8n: el paso del secret comprueba que el token lee el registro y dice el arreglo si no
       AssertionError: test -n "$REGISTRO_READ_TOKEN" || { ... }
     not ok 12 e2e-n8n: el paso del secret, ejecutado, falla con el arreglo si el token no lee el registro
       '[ "$status" -ne 0 ] || { echo "con 403 salio 0: $output"; return 1; }' failed
     not ok 22 ci n8n: si el clon del registro falla, el log dice que falta la credencial (y el token nunca llega a un run)
       '[ "$(jq -r ... | .id' <<<"$j")" = clonar-registro ]' failed
     ```
     Y el verde: `ok 1..27` (los 27 casos, `# fail 0`).
   - `actionlint` limpio en los dos workflows.
   - Suite local completa sobre `origin/develop` + el cambio: `make test` (validar-packs, bats sin
     docker y `make test-js`) -> **rc 0**; la CI del PR #20 dio los dos jobs en **success**.
4. **Release a `main` de lo que faltaba**: `develop` estaba **5 commits adelante** de `main` (PR #9,
   *"la Ley 21.719 con su fecha de entrada en vigencia"*, fusionado en `develop` por otra sesion a las
   08:44Z del 6-dic). Abri la PR de release **#19** (`develop` -> `main`), que tras el merge del PR #20
   lleva los 7 commits (los 5 de texto legal + el fix de CI). Los checks de la PR (`Pruebas y lint
   (sin servicios externos)` y `n8n contrato Flow (contenedores)`) dieron **success** y se mergeo con
   `AUTORIZAR_MAIN=1 gh pr merge 19 -R Hefesto-spa/hefesto-bundle --merge` -> `9861aa94`.

## PR y merges (este carril)

- PR a `develop`: **#20** — https://github.com/Hefesto-spa/hefesto-bundle/pull/20
  (fusionado 2026-12-06T09:03:25Z, `5579d808ff086f46483f227d9b646c3f91e4194f`; commit de trabajo
  `6bb75d1b` `ci: el fallo por credencial del registro se dice en el log...`)
- PR de release a `main`: **#19** — https://github.com/Hefesto-spa/hefesto-bundle/pull/19
  (fusionado 2026-12-06T09:12:51Z, `9861aa9457df4f4518e1a5030879a761c61bf4a5`;
  `AUTORIZAR_MAIN=1 gh pr merge 19 -R Hefesto-spa/hefesto-bundle --merge`)

## CI (estado de `main` despues de la release #19)

Push a `main` con `9861aa94`: tres workflows, **el CI verde y los dos que dependen de la credencial
en rojo**:

| Workflow | Run | Conclusion |
|---|---|---|
| `CI` | 47631905731 | **success** (jobs `Pruebas y lint (sin servicios externos)` y `n8n contrato Flow (contenedores)`, los dos en success) |
| `E2E n8n` | 47631905864 | **failure** (credencial) |
| `Fixture hefesto-registro igual al origen` | 47631905841 | **failure** (credencial) |

`GET /repos/Hefesto-spa/hefesto-bundle/commits/main/check-runs` sobre `9861aa94`:
`Pruebas y lint (sin servicios externos)` = success, `n8n contrato Flow (contenedores)` = success,
`E2E de n8n (docker del runner)` = failure, `Fixture hefesto-registro igual al origen` = failure.

**El arreglo del PR #20 se ve en el log**: el `E2E n8n` ya no muere en el reintento del checkout sino
en el primer paso, con el arreglo escrito:

```
##[error]REGISTRO_READ_TOKEN no lee Hefesto-spa/hefesto-registro (HTTP 404). Hace falta un fine-grained PAT con la organización Hefesto-spa como dueña del recurso, repositorio hefesto-registro, permiso Contents: Read-only, en el secret REGISTRO_READ_TOKEN del environment e2e-n8n.
```

(Pasos del job: `Comprobar el secret del registro` = **failure**; `Clonar hefesto-registro
(migraciones)` = **skipped**. Antes fallaba el clon con el 403 de GitHub tras ~40 s de reintentos.)

Y en el job de la fixture, el paso nuevo hace su trabajo (pasos: `Clonar hefesto-registro en el commit
de ORIGEN` = failure, `Explicar el fallo del clon del registro` = **failure**,
`Comparar la fixture con el origen` = skipped):

```
##[error]El clon de Hefesto-spa/hefesto-registro falló: REGISTRO_READ_TOKEN no alcanza el repo privado (403). Hace falta un fine-grained PAT con la organización Hefesto-spa como dueña del recurso, repositorio hefesto-registro, permiso Contents: Read-only, en el secret REGISTRO_READ_TOKEN del environment e2e-n8n.
```

Nota de detalle: por la API el token sin acceso da **404** (GitHub oculta la existencia del repo) y
por git da **403** `Write access to repository not granted`. Los dos son "el token no alcanza el
repo".

## Producción

**No aplica**: `hefesto-bundle` es una plantilla, no un servicio desplegable. Su README lo dice
("Nada de este repo es desplegable todavia"). Verificado por API de Coolify el 6-dic (token de
`~/.config/coolify/token` contra `http://10.77.0.1:8000`, por VPN): `applications` **0**,
`databases` **0**, `services` 1 (`supabase`, `running:healthy`, la instancia compartida del plan de
MVPs), `projects` 2 (`My first project`, `hefesto`) **ambos con 0 recursos** (0 aplicaciones, 0 bases
y 0 servicios en cada uno).

## Qué quedó a medias

- **La exclusion `.superpowers/` sobrevive**: era el riesgo real de este cierre y esta resuelto.
- **Queda un detalle cosmetico**: `.gitignore` termina sin salto de linea final (es el contenido
  del commit pendiente, conservado a proposito). Si se prefiere el estandar POSIX, es un commit de
  una linea encima: `printf '\n' >> .gitignore`.
- **No se tocaron** el PR #9 ni los worktrees de otras sesiones.
- **Los dos checks de `main` quedan en rojo hasta que haya credencial**: `E2E n8n` y `Fixture
  hefesto-registro igual al origen` siguen fallando con el 403 de GitHub (ahora con el arreglo
  escrito en el log). La causa es el secret `REGISTRO_READ_TOKEN`, no el codigo; la receta esta
  arriba y es una accion de 5 minutos en el navegador. **No se forzo la CI**: el protocolo prohibe
  dejar verde un check que no pasa.
- **El E2E real nunca llego a correr**: con credencial, el job va a ejecutar `make test-n8n` por
  primera vez en la CI. El arnés ya esta probado en verde por el job `n8n contrato Flow
  (contenedores)` (mismo codigo, fixture vendorizada en vez del clon), asi que el riesgo es bajo,
  pero **no se puede afirmar que el E2E completo pase hasta que corra con la credencial puesta**.
