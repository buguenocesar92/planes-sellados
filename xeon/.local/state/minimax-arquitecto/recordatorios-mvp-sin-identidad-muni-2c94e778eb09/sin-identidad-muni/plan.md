# Plan: sin identidad municipal en el árbol vigente (recordatorios-mvp)

- **Repo:** `~/Dev/personal/recordatorios-mvp` (Hefesto, cuenta `buguenocesar92`).
- **Rama:** `fix/sin-identidad-muni` · **Base:** `origin/main` @ `82519cae4bf220f2528c2501ae451ad28a238d39` (no existe
  `origin/develop`).
- **Worktree:** `~/ai-worktrees/recordatorios-mvp-sin-identidad-muni`.
- **Origen:** decisión de César (1-dic): el árbol vigente no lleva identidad municipal (assets de muni-ui, paquetes
  `muni-graneros/*`, escudo, paleta, dominio `municipalidadgraneros.cl`, datos de la Municipalidad de Graneros). PR
  normal, la historia de git no se reescribe.
- Sellado con ARQ_CRITICA_PLAN=0: no es zona sensible (cambio de identidad visual y de textos, sin auth, datos ni infra)
- Carril paralelo: `fix/auditoria-telegram` (worktree `~/ai-worktrees/recordatorios-mvp-auditoria-telegram`). Este
  plan **no toca** ninguno de los archivos de ese carril (ver «Cruces»).

## Diagnóstico

Inventario hecho con `git grep -n -i` sobre la base `82519ca`, con los patrones `muni-graneros`, `muni-ui`,
`municipalidadgraneros`, `Graneros`/`graneros`, `Muni\`, `escudo`, `paleta`, `muni-kit`, `laravel-muni`,
`github-graneros`, `municipalidad`, dominios `*.cl` y correos `@*.cl`.

**Lo que el encargo suponía y NO existe en este repo:**

- No es Laravel: no hay `composer.json`, ni `composer.lock`, ni Blade, ni paquetes `muni-graneros/*`. Es un monorepo
  npm (`package.json:5-8`, workspaces `apps/*` y `packages/*`): SPA Vite + React 19 (`apps/web/package.json`), worker
  Node y funciones Deno de Supabase.
- No hay muni-ui: ni en `package.json`, ni en `apps/web/package.json:15-40`, ni en `package-lock.json`.
- No hay escudo, logo ni imágenes versionadas (`git ls-files` no lista ningún `.png/.svg/.jpg/.ico/.webp`).
- La paleta es propia: tokens `oklch` en `apps/web/src/styles.css:5-46`, sin colores municipales.
- No aparece `municipalidadgraneros.cl` ni ningún correo o URL municipal. Los correos de los tests son ficticios
  (`a@b.cl`, `x@y.cl`, `ana@example.cl`) y las URLs son de fuentes públicas nacionales (gob.cl, sii.cl, tgr.cl,
  chileatiende.gob.cl, conaset.cl) o de ejemplo (`comuna.example.cl`, `comuna-ejemplo.cl`).
- `apps/web/index.html:8-9`: título «Recordatorios», sin marca municipal.

En consecuencia **no hay nada visual que reemplazar** por `hefesto-laravel-ui`, ni lock que actualizar: no hace falta
carga-segura para dependencias.

**Lo que sí aparece (archivo:línea en la base):**

| # | Archivo:línea | Qué es | Tratamiento en este plan |
|---|---|---|---|
| A | `docs/superpowers/plans/2026-10-04-recordatorios-v2.md:26` | Restricción de probidad que nombra `~/Dev/*-graneros`, `laravel-muni-*`, `muni-*` | **Tarea 1**: se reescribe sin nombres de sistemas; remite a `scripts/guardrails.sh` |
| B | `docs/superpowers/plans/2026-10-04-recordatorios-v2.md:84` | Ejemplo del test rojo con el nombre de un sistema municipal interno | **Tarea 1**: se describe sin el nombre |
| C | `docs/superpowers/plans/2026-10-04-recordatorios-v2.md:93` | Copia literal de la lista de sistemas municipales internos (`*-graneros`, `muni-ui`, `muni-shared`, `laravel-muni`…) | **Tarea 1**: la copia se reemplaza por una remisión al script |
| D | `scripts/guardrails.sh:6` | El candado de probidad lista uno por uno seis nombres de sistemas municipales internos | **Tarea 2**: la lista se generaliza (`[a-z0-9]-graneros`, etc.); el candado se amplía a todo el árbol |
| E | `scripts/guardrails.test.sh:23,29-30` | Prueba del candado (arma la palabra por partes; acepta «Graneros» a secas) | **Tarea 2**: se reescribe con la lista cerrada nueva |
| F | `data/comunas.csv:88` y `supabase/migrations/20261005000110_catalogos_datos.sql:95` | Fila `06106, Graneros` del catálogo público de las 346 comunas | **Se queda** (fuera de alcance; decisión de César, ver abajo) |
| G | `CLAUDE.md:10,12,13,19`; `docs/superpowers/specs/2026-10-04-recordatorios-v2-design.md:32,33,35,40,596`; `docs/superpowers/plans/2026-10-04-recordatorios-v2.md:90,1170,1178` | Cortafuegos de probidad y conflicto de intereses («Nada de la Municipalidad de Graneros…», «A Graneros nunca…») | **Se queda** (fuera de alcance; decisión de César, ver abajo) |

Hoy el candado tiene un hueco que explica por qué A–C pasan: `scripts/guardrails.sh:10-12` solo recorre
`apps packages supabase deploy scripts e2e`; `docs/`, `data/`, `.github/` y los archivos de la raíz quedan fuera, y
la lista (`:6`) no incluye `municipalidadgraneros`, `github-graneros`, `muni-graneros` (salvo los seis nombres
concretos), `Muni\` ni `escudo`. La prueba (`scripts/guardrails.test.sh:16-30`) solo cubre un nombre plantado en
`apps/web/src/`.

Comprobado en seco sobre la base (lectura, sin suites): la lista cerrada de la Tarea 2 aplicada con `git grep
--untracked -nIiE` a todo el árbol, excluyendo los dos archivos del candado, solo encuentra las líneas A, B y C.

**Decisiones de César (no del plan):**

1. **Fila F (catálogo de comunas).** Es dato público (código CUT 06106) del catálogo completo de comunas; la app la
   usa para que una persona de esa comuna elija su comuna. Quitarla excluye a esos usuarios, rompe la completitud del
   catálogo y exige una migración nueva (la `…000110` ya está aplicada y no se edita), lo que sí sería zona sensible
   (datos). El plan la deja tal cual y el candado sigue aceptando «Graneros» a secas.
2. **Bloque G (cortafuegos de probidad).** No es identidad municipal: es la regla de conflicto de intereses que
   protege a César (spec §0). Quitar el nombre debilita la regla y su trazabilidad ante una revisión de probidad
   (L18). El plan no lo toca. Si César igual quiere sacar el nombre, la alternativa sería una redacción neutra
   («el empleador público del dueño del repo») en `CLAUDE.md` y en el spec, en un plan aparte.
3. **«KraftDo»** aparece en `CLAUDE.md:1`, `apps/worker/src/ticks/arcop.ts:94`, `deploy/web/email-templates/*.html:8-10`,
   `supabase/functions/telegram-webhook/handler.ts:22`, `deploy/compose.vars.example:5`, `docs/graduacion.md:3` y el
   spec. No es municipal (es el nombre antiguo de Hefesto) y queda fuera de alcance; además `telegram-webhook/handler.ts`
   es del carril de Telegram.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son una lista de expresiones regulares en un script de shell y tres
  líneas de documentación; no hay variantes ni acoplamiento que justifique un patrón.

## Tarea 1: la documentación deja de copiar nombres de sistemas municipales

**Archivo:** `docs/superpowers/plans/2026-10-04-recordatorios-v2.md` (solo las líneas 26, 84-85 y 93).

**Comportamiento exacto:**

- Línea 26: reemplazar `nada de \`~/Dev/Graneros\`, \`~/Dev/*-graneros\`, \`laravel-muni-*\`, \`muni-*\`` por
  `nada de sistemas, paquetes, rutas ni identidad municipales (lista cerrada en \`scripts/guardrails.sh\`)`. El resto
  de la viñeta (fechas solo de la investigación, guardrail de B1) queda igual.
- Líneas 84-85: reemplazar `con \`atencionvecino\`` por `con el nombre de un sistema municipal interno (armado por
  partes)`.
- Línea 93: reemplazar la línea `patrones='…'` completa por
  `  patrones='…'   # lista cerrada: ver scripts/guardrails.sh (no se copia en la documentación)`.
- No tocar ninguna otra línea del archivo, ni el spec, ni `CLAUDE.md` (bloque G).

**Test de aceptación** (comando; hoy encuentra las líneas 26, 84 y 93 y por eso sale 1; tras el arreglo sale 0):

```bash
! git grep -nIiE "municipalidadgraneros|[a-z0-9]-graneros|muni-ui|muni-shared|laravel-muni|shared=muni|atencionvecino|graneros[.]cl|ssh graneros|escudo" -- docs
```

**Verificación:**

```bash
bash $S/verificar.sh sin-identidad-muni 1 --rojo '! git grep -nIiE "municipalidadgraneros|[a-z0-9]-graneros|muni-ui|muni-shared|laravel-muni|shared=muni|atencionvecino|graneros[.]cl|ssh graneros|escudo" -- docs'
# … editar …
bash $S/verificar.sh sin-identidad-muni 1 '! git grep -nIiE "municipalidadgraneros|[a-z0-9]-graneros|muni-ui|muni-shared|laravel-muni|shared=muni|atencionvecino|graneros[.]cl|ssh graneros|escudo" -- docs'
```

Salida esperada del segundo: código 0, sin líneas.

**Commit:**

```bash
git commit --only -m "Saca de la documentación los nombres de sistemas municipales internos

El plan histórico copiaba la lista del candado de probidad. Decisión de César: el árbol
vigente no lleva identidad ni sistemas municipales; la lista vive solo en guardrails.sh." -- docs/superpowers/plans/2026-10-04-recordatorios-v2.md
```

## Tarea 2: el candado cubre todo el árbol con una lista cerrada genérica

**Archivos:** `scripts/guardrails.sh`, `scripts/guardrails.test.sh`. Depende de la Tarea 1 (si no, «repo limpio
pasa» falla por las líneas de `docs/`).

**Comportamiento exacto de `scripts/guardrails.sh`:**

- Conservar la cabecera, `set -euo pipefail`, `raiz=…`, la variable `secretos` y el bloque de secretos
  (`:7` y `:15-19`) **sin cambios**.
- Reemplazar la variable `patrones` (`:6`) y el bloque que la usa (`:9-14`) por exactamente esta lógica:

```bash
# Lista cerrada de rastros de identidad o sistemas municipales (spec §0; decisión de César, 1-dic).
# «Graneros» a secas NO falla: es una comuna del catálogo público (data/comunas.csv).
identidad='municipalidadgraneros|muni-graneros|github-graneros|muni-ui|muni-shared|laravel-muni|--shared=muni|muni\\|[a-z0-9]-graneros|atencionvecino|graneros\.cl|ssh graneros|escudo'
fallo=0
rc=0
# Todo el árbol: archivos versionados y nuevos sin ignorar (respeta .gitignore: dist, secrets, .superpowers).
git -C "$raiz" grep --untracked -nIiE -e "$identidad" -- . \
  ':(exclude)scripts/guardrails.sh' ':(exclude)scripts/guardrails.test.sh' \
  ':(exclude,glob)**/CHANGELOG*' ':(exclude,glob)**/node_modules/**' ':(exclude,glob)**/vendor/**' || rc=$?
if ((rc == 0)); then
  echo "guardrails: rastro de identidad o sistema municipal (spec §0)" >&2; fallo=1
elif ((rc != 1)); then
  echo "guardrails: git grep falló (código $rc)" >&2; fallo=1
fi
```

- La variable `dirs` y el bucle de `:9-10` desaparecen (ya no se usan). El comentario de la línea 2 pasa a decir
  `# Falla si el repo trae identidad o sistemas municipales (spec §0) o filtra secretos de Supabase.` y la línea 3 se
  borra (la frase queda en el comentario nuevo).
- `git grep` con código distinto de 0 y 1 es un error y **falla cerrado** (no se toma como «limpio»).

**Test de aceptación:** reemplazar `scripts/guardrails.test.sh` completo por este contenido, tal cual (modelo: el
mismo archivo en la base, `scripts/guardrails.test.sh:1-33`):

```bash
#!/usr/bin/env bash
# Prueba del candado de probidad, identidad municipal y secretos (spec §0 y §5.3).
# Con el repo limpio, guardrails.sh sale 0; con un rastro municipal o un secreto plantado
# en cualquier parte del árbol, sale 1. Los patrones se arman por partes para que este
# archivo no se describa a sí mismo.
set -uo pipefail
raiz=$(git -C "$(dirname "$0")/.." rev-parse --show-toplevel)
fallos=0
plantados=()
limpiar() { local f; for f in "${plantados[@]}"; do rm -f "$f"; done; }
trap limpiar EXIT

esperar() { # esperar <código esperado> <descripción>
  local esperado=$1 desc=$2 obtenido
  bash "$raiz/scripts/guardrails.sh" >/dev/null 2>&1
  obtenido=$?
  if [[ $obtenido -eq $esperado ]]; then echo "ok - $desc"; else echo "not ok - $desc (salió $obtenido)"; fallos=1; fi
}

caso() { # caso <código esperado> <ruta relativa> <contenido> <descripción>
  local f="$raiz/$2"
  if [[ -e "$f" ]]; then echo "not ok - $4 ($2 ya existe; no se pisa)"; fallos=1; return; fi
  mkdir -p "$(dirname "$f")"
  plantados+=("$f")
  printf '%s\n' "$3" > "$f"
  esperar "$1" "$4"
  rm -f "$f"
}

esperar 0 "repo limpio pasa"

app="apps/web/src/__guardrails_plantado.ts"
caso 1 "$app" "const x = \"atencion""vecino\";"              "nombre de sistema municipal interno falla"
caso 1 "$app" "const x = \"seguridad-""graneros\";"          "cualquier repo *-graneros falla"
caso 1 "$app" "const x = \"muni-""graneros/muni-ui\";"       "paquete muni-graneros falla"
caso 1 "$app" "import '@x/muni-""ui';"                       "muni-ui falla"
caso 1 "$app" "const x = \"muni-""shared\";"                 "muni-shared falla"
caso 1 "$app" "const x = \"laravel-""muni-mfa\";"            "laravel-muni falla"
caso 1 "$app" "./scaffold new x --shared=""muni"             "--shared=muni falla"
caso 1 "$app" "git@github-""graneros:x/y.git"                "alias github-graneros falla"
caso 1 "$app" 'use Mu''ni\Shared\Algo;'                      "namespace Muni\\ falla"
caso 1 "$app" "https://www.municipalidad""graneros.cl/x"     "dominio municipal falla"
caso 1 "$app" "https://intranet.""graneros.cl/x"             "subdominio graneros.cl falla"
caso 1 "$app" "ssh ""graneros"                               "ssh graneros falla"
caso 1 "$app" "<img alt=\"Escu""do municipal\">"             "escudo falla (sin distinguir mayúsculas)"

caso 1 "docs/__guardrails_plantado.md"   "municipalidad""graneros.cl" "rastro en docs/ falla"
caso 1 "data/__guardrails_plantado.csv"  "municipalidad""graneros.cl" "rastro en data/ falla"
caso 1 ".github/__guardrails_plantado.yml" "muni-""ui"                "rastro en .github/ falla"
caso 1 "__guardrails_plantado.md"        "muni-""ui"                  "rastro en la raíz falla"

caso 0 ".superpowers/__guardrails_plantado.md" "muni-""ui"            "lo ignorado por git (.superpowers) no falla"
caso 0 "docs/CHANGELOG.__guardrails_plantado.md" "muni-""ui"          "el CHANGELOG histórico no falla"
caso 0 "$app" "const c = \"Graneros\";"                               "la comuna Graneros a secas no falla (catálogo público)"

caso 1 "$app" "const k = \"sb_secret_""AAAAAAAAAAAAAAAAAAAA\";"       "clave secreta de Supabase falla"

exit $fallos
```

Por qué está rojo hoy: con el `guardrails.sh` de la base, los casos de `docs/`, `data/`, `.github/` y la raíz salen 0
(fuera del alcance de `:10`), y `municipalidadgraneros`, `github-graneros`, `Muni\`, `escudo`, `muni-graneros/` e
`intranet.graneros.cl` sin `/intranet` no están en la lista de `:6`.

**Verificación:**

```bash
bash $S/verificar.sh sin-identidad-muni 2 --rojo 'bash scripts/guardrails.test.sh'
# … escribir guardrails.sh …
bash $S/verificar.sh sin-identidad-muni 2 'bash scripts/guardrails.test.sh && bash scripts/guardrails.sh'
```

Salida esperada del segundo: todas las líneas `ok - …`, ninguna `not ok`, código 0 (es el mismo comando del job
`candados` de `.github/workflows/ci.yml:28`).

**Commit:**

```bash
git commit --only -m "Amplía el candado de probidad a todo el árbol con una lista cerrada genérica

Antes solo recorría apps/packages/supabase/deploy/scripts/e2e y listaba seis repos municipales
por nombre; docs/, data/ y la raíz quedaban fuera. Ahora usa git grep sobre todo lo no ignorado,
generaliza *-graneros, suma dominio, alias de GitHub, namespace y escudo, y falla cerrado si
git grep da error. Decisión de César: el árbol vigente no lleva identidad municipal." -- scripts/guardrails.sh scripts/guardrails.test.sh
```

## Reglas para el constructor

- TDD: primero el rojo con el comando exacto del plan (`--rojo`), luego el cambio mínimo, luego el verde. Un commit por
  tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.
- No editar este plan ni los tests de aceptación para hacerlos pasar. Si algo del plan resulta imposible:
  `bloqueo.md` con el error literal.
- Solo se tocan los tres archivos nombrados. Nada de `CLAUDE.md`, el spec, `data/`, `supabase/`, `apps/`, `.github/`,
  `scripts/hooks/` ni `.gitleaks.toml`.
- Estos comandos son ligeros (grep sobre git); no hace falta instalar nada. Si se corre algo pesado (suites, npm),
  va por `~/bin/carga-segura <nombre> -- <comando>`, un trabajo a la vez; no exportar variables `CARGA_*` ni subir
  cupos.
- No tocar `.env` ni `.githooks`; no push, merge, rebase ni cambio de rama; nada de credenciales en código o logs.
- No tocar el worktree `~/ai-worktrees/recordatorios-mvp-auditoria-telegram` ni la rama `fix/auditoria-telegram`.

## Verificación final

```bash
bash $S/verificar.sh sin-identidad-muni final 'bash scripts/guardrails.test.sh && bash scripts/guardrails.sh'
bash $S/verificar.sh sin-identidad-muni final 'bash scripts/hooks/pre-commit'
bash $S/verificar.sh sin-identidad-muni final 'red-team-fuzzer .'
bash $S/verificar.sh sin-identidad-muni final 'universal-pattern-detector --with-semgrep .'
```

El repo no tiene analizador estático de shell configurado (no hay shellcheck en CI ni en `package.json`); `npm test`,
`typecheck` y `lint` no cubren `scripts/*.sh` ni `docs/` y no se exigen. `scripts/hooks/pre-commit` debe pasar sin
cambios (llama a `guardrails.sh`, `scripts/hooks/pre-commit:6`).

## Cruces con `fix/auditoria-telegram`

- Ese carril no tiene commits sobre la base (`origin/main..fix/auditoria-telegram` vacío); su plan toca
  `supabase/functions/telegram-webhook/*`, `apps/worker/*`, `packages/core/src/messages*`, `apps/web/src/*`,
  `docs/decisiones.md`, `docs/v0-pendiente.md`, una migración nueva y scripts de prueba. **Ningún archivo en común**
  con este plan.
- Ese carril **ejecuta** `bash scripts/guardrails.sh` en su verificación final (su plan, línea 652). Tras mergear este
  PR, el candado ampliado también recorrerá sus cambios en `docs/`; solo fallaría si agregara alguno de los patrones
  de la lista cerrada. Conviene mergear este PR primero o rebasar aquel antes de su revisión final.

## Fuera de alcance

- La fila `Graneros` del catálogo de comunas (`data/comunas.csv:88`, migración `…000110:95`): decisión de César.
- El cortafuegos de probidad que nombra a la Municipalidad de Graneros en `CLAUDE.md`, el spec y el plan histórico
  (bloque G): decisión de César.
- Reemplazar «KraftDo» por Hefesto.
- Reescribir la historia de git (decisión de César: PR normal).
- `hefesto-laravel-ui`: no aplica; la SPA no usa muni-ui ni Blade y ya tiene tokens propios.

## Aislamiento del constructor (regla obligatoria, 1-dic)

- **Prohibido** ejecutar `docker` o `podman` directamente (ni `inspect`, `exec`, `ps`, `logs`, `run`, `compose`), y
  también inspeccionar contenedores o procesos ajenos (`ps e`, `/proc/*/environ`, `systemctl show-environment`).
  Tampoco se leen el entorno, los `.env`, los secretos ni las credenciales de otros repos, contenedores o sesiones.
- **El motor de pruebas está fijado** en los comandos de verificación de este plan. Si el script de pruebas del repo
  usa contenedores por dentro, eso es parte del motor: se invoca solo con el comando exacto del plan, por
  `~/bin/carga-segura`, y nunca se reemplaza por llamadas propias a docker. Si el motor no arranca, falta un servicio o
  se necesita algo fuera de lo escrito: **`bloqueo.md`** con el error literal, sin buscar rodeos, y se sigue con las
  tareas que no lo necesitan.
- **`verificacion.txt` no se edita a mano nunca.** Lo escribe solo `bash $S/verificar.sh`. Una entrada manual, borrada
  o retocada rechaza la entrega completa.
- La revisión busca `docker`, `inspect`, `_PASSWORD`, `environ` y `CARGA_` en el diff, en los logs y en
  `verificacion.txt`. Cualquier aparición sin justificación en el plan rechaza la entrega.

PLAN_LISTO
