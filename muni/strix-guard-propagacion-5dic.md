# Propagación del arreglo del gate de secretos (strix-guard) — 5-dic-2026

**Estado: PREPARADO, NADA PUBLICADO.** Ni push, ni PR, ni commit en los repos
del ecosistema. Todo vive en worktrees y en un commit local del escáner.

---

## 1. Qué es el defecto y qué se arregló ya

El wrapper `.githooks/pre-push` (`STRIX_GUARD_HOOK_V2`) decide qué commits
entran al barrido de gitleaks. Armaba el rango con `--not --remotes=<remoto>`,
que se apoya en las referencias **locales** `refs/remotes/<remoto>/…`: las
controla quien tiene el clon, así que un `git update-ref` local sacaba del
barrido el commit con el secreto y el push lo colaba sin que el guard lo
revisara.

Arreglado y commiteado en `muni/seguridad-graneros`:

- rama `fix/strix-guard-verifica-remoto` @ `85193432` (worktree
  `~/ai-worktrees/seg-strix-guard`, base `origin/develop` 2ed06cd9)
- `.githooks/pre-push`: el rango sale de `git ls-remote --refs` (lo que el
  remoto REAL tiene publicado). Si el remoto no se puede consultar, el rango
  **no se acota**: escaneo completo (fail closed).
- `tests/Feature/HookPrePushStrixGuardTest.php`: 6 tests (rojo reproducido con
  el hook viejo, verde con el nuevo).

---

## 2. La plantilla del escáner (corregida) y su sha nuevo

`~/Dev/scripts/strix-guard/strix-guard` lleva el wrapper **embebido como
plantilla** (`push_tpl`, línea 1328). Esa plantilla estaba, además, **atrás**
respecto del hook ya instalado en los repos: no tenía la función
`verificar_pin` (la comprobación del pin justo antes de ejecutar, por TOCTOU) y
su rango era `--not --remotes` **sin remoto**.

Ahora la plantilla es **byte a byte idéntica** al hook arreglado de
seguridad-graneros (verificado con `diff`: sin diferencias).

| | sha256 |
|---|---|
| escáner **actual** (vivo, el que usan los 129 repos) | `da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c` |
| escáner **nuevo** (plantilla corregida) | `566dbe93c67c37365b15e479ee995710507cc305167baa0d7176f966395a1de6` |

- commit local: `~/Dev/scripts` rama `fix/strix-guard-plantilla-ls-remote` @
  `fdd5b68` (worktree `~/ai-worktrees/scripts-strix-guard`, base `5d9961e`)
- suites del escáner: **7/7 en verde, 0 fallos**
  (`gate-regression`, `hooks-regression`, `preflight-allowlist`,
  `pre-push-wrapseguro`, `salud-hooks`, `secreto-gate`, `strix-guard`)
- El escáner **no** se ha instalado en la ruta viva
  (`~/Dev/scripts/strix-guard/strix-guard`): cambiarlo sin actualizar los
  pines dejaría a los 129 repos con el pin viejo y, por tanto, **con todos los
  pushes bloqueados**. Se instala al final, con `--instalar-escaner`.

### Fixtures obsoletos que se arreglaron de paso (10 tests en rojo, preexistentes)

Los tests de NO-REGRESION («una clave con forma de token **SIGUE** bloqueando»)
pasaban **sin comprobar nada**: los fixtures usaban formas que gitleaks 8.30.1
ya no marca.

- regla `aws-access-token`: el cuerpo es `[A-Z2-7]{16}` — sin 0, 1, 8 ni 9.
  Los fixtures tenían 8 y 9.
- regla `github-pat`: exige el prefijo `ghp_` + 36 caracteres. El fixture usaba
  `github_pat_…`, un formato que ya no existe.
- el ejemplo `AKIAIOSFODNN7EXAMPLE` además está en la allowlist propia de
  gitleaks (`.+EXAMPLE$`): nunca se detectaría.

---

## 3. El mecanismo real del installer (archivo:línea)

`~/Dev/scripts/strix-guard/strix-guard`:

| línea | qué hace |
|---|---|
| `1291` | `cmd_instalar_hook()` — recorre los repos (`$REPOS_TXT` = `repos.txt`, o los que se le pasen) |
| `1305` | `dir_hooks="$(git_limpio -C "$repo" rev-parse --git-path hooks)"` — **respeta `core.hooksPath`**: si el repo lo tiene, el destino es `<repo>/.githooks` (versionado); si no, `.git/hooks` (NO versionado) |
| `1328` | `push_tpl="$(cat <<'HOOK' … HOOK)"` — **la plantilla embebida** (termina en `1554`) |
| `1556` | si el hook que hay **no** es el wrapper (`grep -qE 'STRIX_GUARD_HOOK_V[0-9]+'`): se preserva como `<hook>.xeon-strix-original` y se escribe la plantilla encima |
| `1563` | si **ya** es el wrapper pero difiere de la plantilla: se sobrescribe con la plantilla (`pre-push (actualizado)`) |
| `1573-1575` | **el pin**: `sha256sum "$DIR/strix-guard" \| cut -d' ' -f1 > "$dir_hooks/strix-guard.sha256"` — el pin es el sha256 del propio escáner, escrito en el directorio real de hooks |
| `1585` | los ficheros no versionados (`.xeon-strix-original`) se ocultan en `.git/info/exclude` |

**Respuesta a la pregunta**: el installer **copia la plantilla al repo**. No hay
que actualizar los 129 repos a mano; basta con corregir la plantilla (hecho) y
volver a instalar. Pero el installer **no actualiza el pin si el repo no usa
`core.hooksPath`**, porque en ese caso escribe en `.git/hooks`, que no se
versiona: el pin versionado del repo se queda viejo y el repo queda con todos
los pushes bloqueados. Por eso la propagación va con un script propio.

---

## 4. Inventario por entidad

Inventario generado por `propagar.sh --simular` (fichero completo en
`/tmp/inventario.tsv`; se regenera con `./propagar.sh --simular`).

| entidad | repos | con el wrapper | **VULNERABLES** | hook propio (se saltan) | sin hook |
|---|---|---|---|---|---|
| **muni** (Municipalidad de Graneros) | 38 | 32 | **32** | 0 | 6 |
| **personal** (Hefesto) | 108 | 97 | **97** | 0 | 11 |
| **muni-kit / Codelco** | 0 | 0 | 0 | 0 | 0 |
| **TOTAL** | **146** | **130** | **129** | **0** | **17** |

- **El encargo decía 49 repos; el número real es 129.** El conteo de 49 salió
  de un `find` con `maxdepth 4` que se perdía el subárbol
  `~/Dev/personal/mvp/*` (83 repos) y contaba directorios que no son repos.
- **muni-kit no tiene ningún repo local con este gate**: no existe
  `~/Dev/muni-kit`. No se mezcló ninguna entidad.
- Los 17 repos **sin hook** (6 muni + 11 personal) no tienen el gate: no son
  vulnerables al este defecto, pero **tampoco escanean secretos al empujar**.
- Los repos con el wrapper tienen **todos** el pin en el sha viejo
  (`da34f9b8…`), o sea: hoy el gate funciona, pero se puede saltar desde el
  propio clon.
- Ningún repo del inventario tiene un hook propio del gate (0 «propio»): el
  salto con aviso está implementado y probado igual, por si aparece uno.

Lista completa por repo (ruta | entidad | rama base | pin | vulnerable):
`/tmp/inventario.tsv` (129 filas con `SI`).

---

## 5. El script de propagación

`~/Dev/scripts/strix-guard/propagar.sh` (en el commit local `fdd5b68`).

Por repo, en orden:

1. **Inventario**: lee el hook efectivo (`git rev-parse --git-path hooks`) y
   clasifica: wrapper / hook propio / sin hook.
2. **Si el hook NO es el wrapper** (`STRIX_GUARD_HOOK_V` ausente): **no se toca**,
   se salta con AVISO. Un hook propio del repo no se pisa nunca.
3. Escribe el hook corregido y el **pin nuevo** (`566dbe93…`) en un **worktree
   propio** (`~/ai-worktrees/<repo>-strix-guard`, rama
   `fix/strix-guard-verifica-remoto`). El working tree del repo **no se toca**
   (hay sesiones en paralelo sobre los mismos repos).
4. **Verifica en local (E2E)**: monta un repo temporal, instala el hook
   preparado, crea un commit con un token sintético, **forja
   `refs/remotes/origin/<rama>`**, y exige dos cosas:
   - el push con el secreto **queda bloqueado**;
   - un push limpio **no** queda bloqueado (el gate no puede volverse
     inservible).
   Si el E2E falla, el repo queda **sin preparar** y se registra como
   `E2E-FALLO`.
5. **Deja el cambio preparado**: archivos staged + el mensaje de commit en un
   fichero. **No hace commit ni push.**

Garantías:

- **Idempotente**: si el hook y el pin ya están al día, no hace nada
  (`ya esta al dia`); con `--reanudar`, los repos ya preparados se saltan.
- **Reanudable**: el estado queda en `/tmp/strix-guard-propagacion.estado`
  (`repo<TAB>estado<TAB>worktree`). Un fallo en un repo **no** deja a los
  demás a medias: se registra y se sigue.
- **Fail-closed**: si el E2E falla, ese repo no se prepara.

Uso:

```bash
cd ~/ai-worktrees/scripts-strix-guard/strix-guard
./propagar.sh --simular                          # inventario + plan, sin escribir
./propagar.sh --entorno muni                     # prepara (municipales)
./propagar.sh --entorno personal                 # prepara (Hefesto)
./propagar.sh --reanudar                         # continua la pasada anterior
./propagar.sh --instalar-escaner                 # instala el escaner nuevo (AL FINAL)
```

### Salida de la simulación (3 repos de prueba)

```
== inventario (repo|entidad|rama_base|hook|pin|vulnerable) ==
/tmp/propagar-prueba2/repo-a-vulnerable|prueba|develop|wrapper|da34f9b8…|SI
/tmp/propagar-prueba2/repo-b-hook-propio|prueba|develop|propio||n/a
/tmp/propagar-prueba2/repo-c-sin-hook|prueba|develop|sin-hook||n/a

== resumen ==
  prueba     repos: 3    con el wrapper: 1    VULNERABLES: 1    hook propio (se salta): 1   sin hook: 1
  personal   repos: 108  con el wrapper: 97   VULNERABLES: 97   hook propio (se salta): 0   sin hook: 11
  muni       repos: 38   con el wrapper: 32   VULNERABLES: 32   hook propio (se salta): 0   sin hook: 6
  TOTAL      repos: 149  con el wrapper: 130  VULNERABLES: 130  hook propio (se salta): 1   sin hook: 18

== pasada ==
escaner: …/scripts-strix-guard/strix-guard/strix-guard
sha nuevo: 566dbe93c67c37365b15e479ee995710507cc305167baa0d7176f966395a1de6
sha en vivo: da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c
estado: /tmp/e1.estado

  …/repo-a-vulnerable · SIMULAR: se escribiria el hook corregido y el pin 566dbe93…
AVISO: …/repo-b-hook-propio: el hook efectivo NO es el wrapper del gate (hook propio del repo): NO se toca
  …/repo-c-sin-hook · sin hook: se salta

== fin ==
fallos: 0
```

Pasada real (los mismos 3 repos):

```
  …/repo-a-vulnerable · PREPARADO en /tmp/wt-prueba3/repo-a-vulnerable-strix-guard (rama fix/strix-guard-verifica-remoto, base develop) · mensaje en …mensaje
AVISO: …/repo-b-hook-propio: el hook efectivo NO es el wrapper del gate (hook propio del repo): NO se toca
  …/repo-c-sin-hook · sin hook: se salta
fallos: 0
```

Estado final del repo A: `A  .githooks/pre-push` y `A  .githooks/strix-guard.sha256`
staged, pin `566dbe93…`, el hook ya sin `--not --remotes=` en el código (la
mención que queda es del comentario que explica el defecto), y el mensaje de
commit escrito.

---

## 6. Los riesgos (los dos que pregunta el encargo)

### 6.1 Push con el pin desfasado → **BLOQUEA el push**

El wrapper, en su sección 5, compara el sha256 del escáner en disco con el pin
y, si no coinciden, **falla cerrado**:

```
strix-guard: el escaner no coincide con el pin (…): esperado <x>, real <y>; no se declara limpio
```
→ `exit 1` → **el push no se publica**. Verificado en las pruebas del escáner
(«un pin que no coincide con el escaner bloquea», «sin pin el push se
bloquea») y a mano en la reproducción.

Consecuencia práctica: **cambiar el escáner sin actualizar los pines bloquea
todos los pushes de los repos afectados**. Por eso la instalación del escáner
nuevo va al final (`--instalar-escaner`) y el pin de cada repo se escribe
antes.

### 6.2 Repo con un hook propio → **se detecta y se salta, no se pisa**

- El **installer** (línea 1556) preserva el hook propio como
  `<hook>.xeon-strix-original` y escribe el wrapper encima, que lo invoca: el
  hook del repo **sigue ejecutándose**.
- El **script de propagación** es más conservador: si el hook efectivo no es
  el wrapper, **no escribe nada** en ese repo y lo dice:
  `AVISO: … el hook efectivo NO es el wrapper del gate (hook propio del repo): NO se toca`.
  Hoy no hay ningún caso (0 «propio»), pero el camino está probado con un repo
  de prueba.

### 6.3 Ventana en la que los pushes quedan bloqueados

Mientras el escáner en vivo sea el viejo y los pines apunten al nuevo (o al
 revés), los repos afectados tienen los pushes bloqueados. La secuencia que
 minimise esa ventana:

1. `propagar.sh` escribe hook + pin nuevo en los 129 repos (E2E incluido).
2. `propagar.sh --instalar-escaner` copia el escáner nuevo a la ruta viva.
3. A partir de ahí, todos los pines coinciden y los pushes vuelven a pasar.

El paso 2 es un `mv` atómico; dura menos de un segundo. El paso 1 tarda
~1-2 min (129 repos, cada uno con su E2E). Durante el paso 1 los repos ya
preparados **no** tienen el escáner nuevo en disco → **sus pushes quedan
bloqueados** hasta el paso 2. Hay que hacerlo en una ventana en la que no se
empuje, o aceptar esa interrupción.

---

## 7. Lo que falta para el visto bueno de César

1. **Autorización para tocar 129 repos** (y no 49): la entidad muni (32) y la
   entidad Hefesto/personal (97) **por separado**, para no mezclarlas. Cada
   entidad necesita su propia pasada y su propio visto bueno.
2. **Decidir la ventana** del cambio del escáner (paso 2), porque bloquea los
   pushes de los repos preparados.
3. **Publicar el escáner** (`~/Dev/scripts` rama `fix/strix-guard-plantilla-ls-remote`
   @ `fdd5b68`): sin publicarlo, la plantilla corregida no llega a ningún repo
   y el sha nuevo no es el de la ruta viva.
4. **Decidir qué hacer con el checkout principal de seguridad-graneros**: su
   `.githooks/pre-push` sigue siendo el viejo hasta que se mergee `85193432`.
5. **Decidir sobre los 17 repos sin gate** (6 muni + 11 personal): hoy no
   escanean secretos al empujar. Instalárselo es una decisión aparte.
6. **Revisar el alcance de los 129 repos**: la lista está en
   `/tmp/inventario.tsv`; conviene confirmar que los repos `personal/mvp/*`
   (83 de los 97 de Hefesto) están en alcance — son MVPs y algunos pueden
   estar archivados.
