# Plan: oraculo-429-r2 — el arreglo del oráculo 429 se apoya en el develop de hoy y cierra su evidencia

Worktree `/home/cesar/ai-worktrees/seg-oraculo-429`. Rama NUEVA `bugfix/oraculo-429-r2`, creada por el arquitecto desde
`origin/develop` (`46a15124`) antes de sellar: la base de este plan es ese commit. La rama vieja
`bugfix/oraculo-429-token-y-zona-20261201` (HEAD `ed9e39a9`) se conserva intacta. **Zona sensible** (autenticación y
límites de intentos): la PR queda abierta, sin merge, hasta la confirmación de otra casa.

## Datos de cliente: no

## Diagnóstico

Medido hoy (10-dic) en el worktree:

- `git log --oneline origin/develop..bugfix/oraculo-429-token-y-zona-20261201` → dos commits del plan `oraculo-429`
  (r1): `692b2423` «La mala precisión cobra el cupo de zona antes de mirar la clave» (Tarea 1) y `ed9e39a9` «Fuera de
  comuna usa el cupo de zona y no el de fallos» (Tarea 2). Su base era `8132d664`.
- `.superpowers/minimax/oraculo-429/verificacion.txt`: Tarea 1 rojo `exit=2` (líneas 1-210) y verde `exit=0`
  (211-284); Tarea 2 rojo `exit=1` (285-452) y verde `exit=0` (453-528). Ningún bloque abierto.
- `revisar oraculo-429` (10-dic, cadena claude) → `revision-1.md` CAMBIOS mecánico, sin gastar modelo:
  1. «Falta el escáner red-team-fuzzer con salida 0.»
  2. «Falta el escáner universal-pattern-detector con salida 0.»
  Además el slug no tiene espejo (`verificacion.espejo`): empezó antes de que existiera, así que no se le puede anexar
  evidencia nueva sin que la compuerta la rechace por no coincidir. Por eso esta ronda es un slug nuevo (r2).
  **Cómo se resuelve:** la Tarea final corre los dos escáneres con `verificar.sh` en este slug.
- `git rev-list --count bugfix/oraculo-429-token-y-zona-20261201..origin/develop` → **160**: la rama vieja quedó muy
  atrás. `git merge-tree --write-tree origin/develop ed9e39a9` → un solo conflicto, `CHANGELOG.md:119` (sección
  `## [Sin publicar]`, subsección `### Seguridad`: develop agregó como primer ítem la entrada del middleware de
  snapshots de Livewire (#402) en el mismo lugar donde `ed9e39a9` agrega, también como primer ítem, «El 429 del ingreso
  de terreno con la geocerca ya no confirma la contraseña»). `docs/DESPLIEGUE.md`, `docs/seguridad/limites-de-intentos.md`
  y `docs/superpowers/specs/2026-11-24-geocerca-de-graneros-design.md` se fusionan solos.
- `git diff --name-only 8132d664 ed9e39a9` → 11 archivos: los 4 de `app/`, los 3 de `tests/`, `CHANGELOG.md`,
  `docs/DESPLIEGUE.md`, `docs/seguridad/limites-de-intentos.md` y `docs/superpowers/specs/2026-11-24-geocerca-de-graneros-design.md`.
  En `ed9e39a9` existen tal cual (`git show ed9e39a9:<ruta> | grep -cF`): «Cupo de zona (ingreso de terreno con
  geocerca)» y «intentos:zona:» en `limites-de-intentos.md`, y «Ajuste del 1-dic (dev-8b)» en el spec de la geocerca.
- Escáneres medidos sobre `origin/develop` (`46a15124`, HEAD de la rama nueva antes de construir):
  `red-team-fuzzer .` → `0 ALTO, 0 MEDIO`, salida 0; `universal-pattern-detector --with-semgrep .` →
  `0 ALTO, 0 MEDIO, 0 BAJO`, salida 0. Un 1 en esta ronda viene del arreglo, no de develop.
- `command -v php` → `/usr/bin/php` (enlace a `php8.4`, `PHP 8.4.28`; `composer.json:15` pide `^8.4`). Después de
  correr los dos escáneres sobre `46a15124`, `git status --porcelain` queda vacío: no escriben en el árbol. Ninguno
  de los 4 documentos del arreglo tiene líneas que empiecen por `=======` (subrayado setext) en develop.
- `git diff --check 8132d664 ed9e39a9` → salida 0 (el r1 no trae espacios al final de línea).
- `git config core.hooksPath` → `.githooks`. `.githooks/pre-commit:35-54` pasa Pint sobre los `.php` en stage (y los
  vuelve a agregar si cambian) y `:85-122` corre PHPStan sobre los de `app/`, cancelando si hay errores. En el
  `cherry-pick --continue` del paso 3 quedan en stage **los `.php` de `ed9e39a9` que no chocaron** (todos los de `app/` y
  `tests/` que toca ese commit) junto al `CHANGELOG.md` resuelto, así que el hook **sí** corre sobre ellos (corrección de
  la ronda 5 de crítica). Evidencia de que no los altera: `vendor/` del worktree es del 30-nov
  (`vendor/composer/installed.json` y `vendor/bin/pint`, 12:02-12:03) y `692b2423`/`ed9e39a9` se commitearon el 1-dic en
  este mismo worktree con `core.hooksPath=.githooks` y ese mismo `vendor/` (las reglas prohíben `--no-verify`): Pint y
  PHPStan ya pasaron sobre exactamente esos archivos. El arquitecto no pudo volver a correr Pint/PHPStan hoy (el arnés de
  la tanda de sellado no le permite ejecutar `vendor/bin`). Si aun así el hook cambia algo o cancela, el paso 3 lleva al
  constructor a `bloqueo.md` con el detalle; nunca a reformatear.
- `.superpowers/` está en `.gitignore:45` (`git check-ignore` lo confirma): no aparece en `git status --porcelain`.
- `git diff --stat 8132d664 origin/develop -- app/Http/Controllers/Api/TokenTerrenoController.php
  app/Support/Seguridad/LimiteDeIntentos.php app/Support/Territorio/IngresoEnLaZona.php
  app/Support/Territorio/ConfiguracionDeGeocerca.php tests/Feature/Geocerca/IngresoEnLaZonaTest.php
  tests/Feature/Huella/IngresoConHuellaGeocercaTest.php routes/api.php bootstrap/app.php` → **vacío**: develop no tocó
  ningún archivo de código del arreglo. El código pasa tal cual; solo cambian el CHANGELOG y los dos docs.
- El arreglo en sí (cupo de zona `intentos:zona:<huella del correo>` cobrado ANTES de comparar la clave en los dos
  rechazos de zona, reserva de fallos devuelta siempre en esas ramas, mismo 429 con `Retry-After`) está descrito y
  justificado en `.superpowers/minimax/oraculo-429/plan.md` (secciones «Diagnóstico» y «Decisiones»). **Nunca tuvo
  revisión de modelo**: esta ronda la revisa entera. La especificación que se revisa está copiada abajo, en «Especificación del arreglo».
- `composer.lock` y `package-lock.json` de develop difieren del `vendor/` del worktree (236 y 83 líneas). Las suites
  completas (Pest, Vitest, PHPStan, E2E) corren en GitHub sobre el commit publicado (`ci-github.sh`), no en local.
- **La evidencia de comportamiento sobre `46a15124` es exclusivamente la CI de GitHub.** La prueba roja de la Tarea 1
  (`git diff`) demuestra que el código es idéntico al de `ed9e39a9`, no que se comporte bien; la evidencia de Pest del
  r1 es sobre la base vieja `8132d664`. La PR no se marca lista ni se pide `revisar` sin `ci-github.sh` en `exit=0`.
- **Orden del CHANGELOG (igual que el r1 §Tarea 2):** la entrada del arreglo queda PRIMERA en `### Seguridad` y la #402 de develop inmediatamente
  después. Las dos, íntegras.

## Especificación del arreglo (contenido que se revisa)

Copiado del plan r1 (`oraculo-429`), que el revisor no recibe. Es lo que el diff tiene que cumplir; la revisión de esta
ronda juzga el comportamiento del arreglo contra esto, no solo el traslado.

### El oráculo que se cierra

**Con la geocerca encendida SÍ hay oráculo, de CONTRASEÑA y no de existencia** (cuenta inexistente y existente con
clave mala se comportan igual). Cada 429 trae el mismo cuerpo y cabeceras; cambia **en qué petición aparece**:

1. **Mala precisión**, con `fallos_por_cuenta`=5 y `reintentos_por_precision`=R: clave buena → R veces 422 y desde la
   R+1 un 429 (la reserva de fallos se devuelve); clave mala o sin cuenta → 5 veces 422 y desde la 6.ª un 429 (cupo
   de fallos). Y en UNA petición: con el cupo de precisión agotado por la dueña (GPS malo bajo techo), la clave buena
   recibe 429 y la mala 422. Se confirma la contraseña sin token, sin desafío de segundo factor (a la dueña no le
   llega correo) y sin registrar el teléfono: lo que ALTA-1 (`TokenTerrenoController.php:119-124`; pruebas 2.6, 2.8e
   y 3.3 de `tests/Feature/Geocerca/IngresoEnLaZonaTest.php`) dice impedir.
2. **Fuera de comuna**: clave buena → 422 para siempre (la reserva se devuelve); clave mala o sin cuenta → 5 veces
   422 y desde la 6.ª un 429.

Ejemplo verificado a mano del cruce en dos fases con el código de HOY (R=3, 5 rechazos por precisión y luego 6
claves malas con buena posición): clave buena → `[422,422,422,429,429,422,422,422,422,422,429]`; clave mala o sin
cuenta → `[422,422,422,422,422,429,429,429,429,429,429]`. Distintas: oráculo.

Pruebas que hoy fijan el comportamiento con oráculo, en `IngresoEnLaZonaTest.php`: (3.1, variante «fuera de la
comuna»), (3.2), (3.4) y (3.7). Se reemplazan (pasan a exigir la igualdad, no se debilitan). (3.8) y (h6) de
`tests/Feature/Huella/IngresoConHuellaGeocercaTest.php` cambian sólo por la firma nueva.

### Decisiones

1. **Un solo cupo de ZONA**, `intentos:zona:<huella del correo>`, para los dos rechazos de zona que comparan la clave
   («fuera de comuna» y mala precisión). Tope `ConfiguracionDeGeocerca::reintentosPorPrecision()` (10, la misma
   variable `DESPACHO_GEOCERCA_REINTENTOS_POR_PRECISION`, sin renombrarla) y ventana `fallos_por_cuenta_minutos`
   (15), fija desde el primer cobro. **Por qué uno y no dos**: con dos cupos, quien ataca alterna los códigos y
   obtiene el doble de comparaciones de clave (bcrypt) por cuenta y ventana; con uno, el techo de comparaciones por la
   rama de zona es uno solo, y hay una sola llave que documentar y una sola respuesta frenada. Para el patrullero no
   hay diferencia práctica: los dos rechazos se corrigen igual (moverse o esperar señal).
2. **El cupo de zona se cobra ANTES de comparar la clave**, para toda petición cuya posición se rechaza con
   «fuera de comuna» o mala precisión, exista o no la cuenta, y nunca se devuelve. Frenado, responde
   `throw LimiteDeIntentos::excepcion($espera)` (el mismo 429 que el de fallos, vía `bootstrap/app.php`) sin comparar
   la clave ni escribir bitácora. Con la posición aceptada (o sin geocerca) el cupo de zona **no se consulta ni se
   cobra**: quien tiene buena posición dentro de la comuna entra aunque su cupo de zona esté agotado.
3. **En las dos ramas de rechazo de zona, la reserva de fallos se devuelve SIEMPRE** (clave buena, mala o cuenta
   inexistente). Se sigue reservando como hoy, para que una cuenta ya frenada responda el mismo 429 a todos. El cupo
   de fallos (y su tope diario opcional) sólo lo gastan las claves malas del camino normal, como hoy.
4. **Una sola huella del correo por petición**: `LimiteDeIntentos::llavesDelIngreso()` calcula
   `Ingresar::huellaOSinCorreo()` (que puede consultar la base, `Ingresar.php:305-323`) una vez y deriva las dos llaves.
5. **La huella del APK** cobra el mismo cupo de zona (llave por el correo de la cuenta de la firma), sólo por mala
   precisión y después de la firma válida, como hoy. La firma no se adivina: ahí no hay oráculo que cerrar.
6. La bitácora no cambia: con la buena, `login_fuera_de_comuna` / `login_ubicacion_imprecisa` con quién; con la mala
   o sin cuenta, «Credenciales rechazadas» en `seguridad`.

Tabla de verdad del ingreso con contraseña (geocerca encendida):

| Posición | Cupo de zona | Reserva de fallos |
|---|---|---|
| aceptada (o geocerca apagada) | no se mira | se devuelve con la clave buena; la mala la gasta (como hoy) |
| mala precisión | se cobra antes de la clave; agotado, 429 | se devuelve siempre |
| fuera de comuna | se cobra antes de la clave; agotado, 429 | se devuelve siempre |
| sin ubicación | no se mira (responde antes de todo cupo, como hoy) | no se toca |

### Criterio para el revisor

En los dos rechazos de zona («fuera de comuna» y mala precisión), con la geocerca encendida, **clave buena, clave mala y
cuenta inexistente tienen que producir la misma secuencia de códigos HTTP** para la misma secuencia de peticiones
(incluido el cruce en dos fases del ejemplo), con el mismo cuerpo y `Retry-After`. Sin geocerca, nada cambia. Los
tests (3.1 «fuera de la comuna», 3.2, 3.4, 3.7) pasan a exigir esa igualdad; (3.8) y (h6) cambian solo por la firma
nueva; `tests/Feature/Seguridad/CupoDelIngresoSinOraculoTest.php` es nuevo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es trasladar dos commits ya escritos sobre otra base y cerrar su
  evidencia; no se diseña código nuevo.

## Reglas para el constructor

- Trabajas en la rama `bugfix/oraculo-429-r2` (ya creada y activa). No cambies de rama, no hagas push, no abras PR, no
  hagas merge: lo hace el arquitecto.
- Sin Docker y sin `carga-segura`: ninguna verificación de este plan lo necesita. No subas `CARGA_MAX*`.
- Registra cada verificación SOLO con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh
  oraculo-429-r2 <N|final> '<comando>'`. Nunca edites ni trunques `verificacion.txt`. Si `verificar.sh` sale 65 o 75,
  escribe `bloqueo.md` en este directorio y para.
- Commits en español, con `git commit --only -- <rutas>` o, para el cherry-pick, `git cherry-pick --continue` con el
  mensaje que se indica. Sin `--no-verify`, sin `core.hooksPath=/dev/null`, sin variables `*_OMITIR`, sin
  `SKIP_PREPUSH`, sin `Co-Authored-By` ni atribución a una IA.
- No toques ningún archivo de código del arreglo: se trasladan byte a byte. Lo único que se resuelve a mano es el
  conflicto de `CHANGELOG.md`.
- Si un comando o un test de este plan resulta contradictorio con lo que ves, para y escribe `bloqueo.md` con el
  comando, la salida y el motivo. No adaptes el plan.
- No corras `claude-arquitecto.sh` (ni `revisar` ni `sellar`). No edites este plan.

## Tarea 1 — Los dos commits del arreglo, sobre develop

**Pasos**

1. `git cherry-pick 692b2423` — debe aplicar sin conflicto (no toca `CHANGELOG.md`). Si hay conflicto, para y escribe
   `bloqueo.md`.
2. `git cherry-pick ed9e39a9` — da conflicto en `CHANGELOG.md`. Resuélvelo dejando **las dos** entradas en
   `## [Sin publicar]` → `### Seguridad`: PRIMERO la del arreglo («**El 429 del ingreso de terreno con la geocerca ya
   no confirma la contraseña.** …», íntegra, tal como está en `ed9e39a9`) y a continuación la de develop («**El
   middleware de snapshots de Livewire acota la petición antes de decodificarla (#402):** …», íntegra, sin cambiar una
   letra). Ninguna línea de `<<<<<<<`, `|||||||`, `=======` ni `>>>>>>>` puede quedar. Si **cualquier archivo distinto
   de `CHANGELOG.md`** queda en conflicto, `git cherry-pick --abort`, escribe `bloqueo.md` y para.
3. `git add CHANGELOG.md && GIT_EDITOR=true git cherry-pick --continue` (sin editor: conserva el mensaje original
   «Fuera de comuna usa el cupo de zona y no el de fallos»; la verificación comprueba `git log -1 --format=%s`).
   Si un hook cancela el commit, o si después de `--continue` cualquiera de los 7 archivos de `app/` y `tests/` difiere
   de `ed9e39a9`, **antes** de cualquier `--abort` guarda en `bloqueo.md` la salida del hook, `git diff --stat` y
   `git diff --cached --stat` (así se sabe si fue formato de Pint o análisis de PHPStan); después `git cherry-pick --abort`
   (o, si ya se commiteó, no toques nada más) y para. Nunca reformatees ni uses `--no-verify`.

**Tests de aceptación** (los cuatro los corre la verificación verde de abajo):

- T1.a — el código del arreglo es idéntico al de la rama vieja: `git diff --quiet ed9e39a9 HEAD -- <los 7 archivos de
  app/ y tests/>` sale 0. Hoy (antes del paso 1) sale 1: es el rojo de la tarea.
- T1.b — `CHANGELOG.md` contiene las dos entradas, la del arreglo antes que la #402; ninguno de los 11 archivos tiene
  marcadores de conflicto (`^(<<<<<<<|\|\|\|\|\|\|\||>>>>>>>)( |$)` o la línea exacta `^=======$`) y
  `git diff --check 46a15124 HEAD` sale 0.
- T1.c — los archivos cambiados contra develop son exactamente los 11 que cambiaba el arreglo, los tres documentos
  llevan el texto del arreglo, hay 2 commits sobre develop y el último se llama «Fuera de comuna usa el cupo de zona y
  no el de fallos».
- T1.d — el CHANGELOG y los tres documentos llevan exactamente lo que agregaba y quitaba el r1: la rama no borra
  ninguna línea del CHANGELOG, sus líneas agregadas son las mismas que las de `ed9e39a9`, y las líneas `+`/`-` de
  `docs/DESPLIEGUE.md`, `docs/seguridad/limites-de-intentos.md` y el spec de la geocerca son las mismas que en el r1.
- El primer commit conserva su mensaje: «La mala precisión cobra el cupo de zona antes de mirar la clave».
- No se corre `php -l` (el host tiene PHP 8.4; la sintaxis la cubren la CI y PHPStan): `git diff --quiet` contra
  `ed9e39a9` ya garantiza que el código es el mismo.

**Criterio de aceptación que no depende del constructor:** la Tarea 1 no se da por aprobada sin
`ci-github.sh --repo Graneros-Municipalidad/seguridad-graneros --sha "$(git rev-parse HEAD)"` en `exit=0` (lo corre el
arquitecto tras el push, registrado con `verificar.sh oraculo-429-r2 final`). `git diff` prueba identidad con
`ed9e39a9`, no comportamiento: el comportamiento lo prueba la suite Pest completa de esa corrida.

**Verificación**

Rojo, antes del paso 1:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh oraculo-429-r2 1 --rojo 'git diff --quiet ed9e39a9 HEAD -- app/Http/Controllers/Api/TokenTerrenoController.php app/Support/Seguridad/LimiteDeIntentos.php app/Support/Territorio/IngresoEnLaZona.php app/Support/Territorio/ConfiguracionDeGeocerca.php tests/Feature/Geocerca/IngresoEnLaZonaTest.php tests/Feature/Huella/IngresoConHuellaGeocercaTest.php tests/Feature/Seguridad/CupoDelIngresoSinOraculoTest.php'
```

Verde, después del paso 3:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh oraculo-429-r2 1 'git diff --quiet ed9e39a9 HEAD -- app/Http/Controllers/Api/TokenTerrenoController.php app/Support/Seguridad/LimiteDeIntentos.php app/Support/Territorio/IngresoEnLaZona.php app/Support/Territorio/ConfiguracionDeGeocerca.php tests/Feature/Geocerca/IngresoEnLaZonaTest.php tests/Feature/Huella/IngresoConHuellaGeocercaTest.php tests/Feature/Seguridad/CupoDelIngresoSinOraculoTest.php && test "$(git diff --name-only 8132d664 ed9e39a9 | sort)" = "$(git diff --name-only 46a15124 HEAD | sort)" && a=$(grep -nF "El 429 del ingreso de terreno con la geocerca ya no confirma la contraseña." CHANGELOG.md | head -1 | cut -d: -f1) && b=$(grep -nF "El middleware de snapshots de Livewire acota la petición antes de decodificarla (#402)" CHANGELOG.md | head -1 | cut -d: -f1) && test -n "$a" && test -n "$b" && test "$a" -lt "$b" && ! grep -nE "^((<<<<<<<|\|\|\|\|\|\|\||>>>>>>>)( |$)|=======$)" $(git diff --name-only 8132d664 ed9e39a9) && git diff --check 46a15124 HEAD && grep -qF "Cupo de zona (ingreso de terreno con geocerca)" docs/seguridad/limites-de-intentos.md && grep -qF "intentos:zona:" docs/seguridad/limites-de-intentos.md && grep -qF "Ajuste del 1-dic (dev-8b)" docs/superpowers/specs/2026-11-24-geocerca-de-graneros-design.md && test "$(git rev-list --count 46a15124..HEAD)" = 2 && test "$(git log -1 --format=%s)" = "Fuera de comuna usa el cupo de zona y no el de fallos" && test -z "$(git diff 46a15124 HEAD -- CHANGELOG.md | grep -vE "^(\+\+\+|---) (a/|b/|/dev/null)" | grep -E "^-")" && diff <(git diff 8132d664 ed9e39a9 -- CHANGELOG.md | grep -vE "^(\+\+\+|---) (a/|b/|/dev/null)" | grep -E "^\+") <(git diff 46a15124 HEAD -- CHANGELOG.md | grep -vE "^(\+\+\+|---) (a/|b/|/dev/null)" | grep -E "^\+") && diff <(git diff 8132d664 ed9e39a9 -- docs/DESPLIEGUE.md docs/seguridad/limites-de-intentos.md docs/superpowers/specs/2026-11-24-geocerca-de-graneros-design.md | grep -vE "^(\+\+\+|---) (a/|b/|/dev/null)" | grep -E "^[-+]") <(git diff 46a15124 HEAD -- docs/DESPLIEGUE.md docs/seguridad/limites-de-intentos.md docs/superpowers/specs/2026-11-24-geocerca-de-graneros-design.md | grep -vE "^(\+\+\+|---) (a/|b/|/dev/null)" | grep -E "^[-+]") && test "$(git log -1 --skip=1 --format=%s)" = "La mala precisión cobra el cupo de zona antes de mirar la clave"'
```

Salida esperada: `exit=0`.

**Commit**: los dos del cherry-pick, con sus mensajes originales. Nada más.

## Tarea final — Escáneres y estado limpio

**Pasos**

1. Comprueba primero que no queda nada sin commitear (incluidos archivos sin seguimiento, p. ej. un `.orig`).
2. Después corre los dos escáneres con `verificar.sh` (cada uno, un bloque). No escriben en el árbol (medido).
3. Escribe `.superpowers/minimax/oraculo-429-r2/reporte.md` (commits, salidas, cualquier desvío). No lo commitees
   (`.superpowers/` está ignorado).

**Verificación**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh oraculo-429-r2 final 'test -z "$(git status --porcelain)"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh oraculo-429-r2 final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh oraculo-429-r2 final 'universal-pattern-detector --with-semgrep .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh oraculo-429-r2 final 'test -z "$(git status --porcelain --untracked-files=all)"'
```

Salida esperada: `exit=0` en los cuatro (el último repite el estado limpio **después** de los escáneres). Si cualquiera de los dos escáneres sale distinto de 0, sea cual sea el archivo,
escribe `bloqueo.md` con la salida literal y para. No lo vuelvas a correr con otro texto ni con otras opciones.

**Después del constructor (lo hace el arquitecto, no tú):** push de `bugfix/oraculo-429-r2`, PR a `develop` y
`env -C /home/cesar/ai-worktrees/seg-oraculo-429 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh oraculo-429-r2 final 'bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo
Graneros-Municipalidad/seguridad-graneros --sha "$(git rev-parse HEAD)"'` justo después del push (SHA de 40 caracteres;
`ci-github.sh:64-67` rechaza uno corto) con las suites completas (Pest, Vitest, PHPStan nivel 8, E2E) en GitHub.
**Plan B del arquitecto si `ci-github.sh` termina por cuota de Actions o por tiempo:** no hay aprobación ni merge; se
reintenta cuando haya cuota. Como evidencia **parcial** (no reemplaza a la CI), el arquitecto puede registrar con
`verificar.sh oraculo-429-r2 final` los tres tests focales del arreglo (`tests/Feature/Geocerca/IngresoEnLaZonaTest.php`,
`tests/Feature/Huella/IngresoConHuellaGeocercaTest.php`, `tests/Feature/Seguridad/CupoDelIngresoSinOraculoTest.php`)
en local, anotando que `vendor/` no coincide con el lock de develop. El constructor sigue sin correr Pest.

## Fuera de alcance

- Cambiar el comportamiento del arreglo, sus tests o sus nombres: se revisan tal cual están en `ed9e39a9`.
- Actualizar `vendor/` o `node_modules/` del worktree, y correr Pest en local (lo cubre la CI de GitHub).
- La rama vieja `bugfix/oraculo-429-token-y-zona-20261201`: no se borra ni se empuja.
- Merge a `develop` y cualquier cosa sobre `main`.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus (consultas.log 14:47-14:52 y la 5.ª de esta tanda). Las de la 4.ª ya estaban aplicadas
(cabeceras de diff por forma, regla del hook, especificación única, `diff --check` medido en 0, orden del CHANGELOG).
De la 5.ª:
- 1 (el hook sí corre sobre los `.php` en el `--continue`): **aplicada** la corrección del diagnóstico. Lo pendiente es
  **menor**: no se volvió a medir Pint/PHPStan hoy (el arnés no lo permitió), pero el mismo `vendor/` (30-nov) y el mismo
  hook ya aceptaron esos archivos al crear `692b2423`/`ed9e39a9` el 1-dic; y si fallara, el constructor para con
  `bloqueo.md` y el detalle (falla segura, nunca reformatea ni salta el hook). No se mete `composer install` en el alcance.
- 2 (plan B si no hay cuota de Actions): aplicada, como evidencia parcial del arquitecto y sin aprobación.
- 3 (`--sha` ambiguo): aplicada, `"$(git rev-parse HEAD)"`.
- 4 (qué guardar antes del `--abort`): aplicada.
- 5 (estado limpio después de los escáneres): aplicada, cuarto bloque con `--untracked-files=all`.
Ninguna objeción pendiente es de seguridad ni hace un test imposible o trivial.

PLAN_LISTO
