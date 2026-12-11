# Ficha de traspaso: `generar-artefactos-qa` (no se puede aprobar hoy)

| | |
|---|---|
| **Slug** | `generar-artefactos-qa` (Oleada 2 F, v1) |
| **Repo** | `Hefesto-spa/hefesto-scaffold` (personal, `buguenocesar92`) |
| **Worktree** | `/home/cesar/ai-worktrees/scaffold-artefactos-qa` |
| **Rama** | `feature/generar-artefactos-qa` (upstream configurado: `origin/develop`) |
| **Base** | `8b0321ca` (= punta actual de `origin/develop`, verificado: `BASE_ANCESTOR_OK`) |
| **HEAD** | `340cec45` (2 commits, 10 archivos, +1348, **0 borrados**) |
| **Plan sellado** | `.superpowers/minimax/generar-artefactos-qa/plan.md` (50.1K, ronda 13, `ARQ_CRITICA_PLAN=0`) |
| **Reporte del constructor** | `.superpowers/minimax/generar-artefactos-qa/reporte.md` |
| **Evidencia cruda** | `.superpowers/minimax/generar-artefactos-qa/verificacion.txt` (10.1K) |
| **Motivo del bloqueo** | El diff toca `.github/workflows/esquemas-ui.yml`; `zonas-sensibles.txt:11` marca `(^\|/)\.github/workflows/`, y `proveedores.sh:1001-1005` impide que MiniMax apruebe un diff que toca zona sensible. |

**Estado de la aprobación hoy (23:17 del 7-dic), verificado:**

```
$ bash $S/claude-arquitecto.sh estado generar-artefactos-qa
cadena: codex,gemini,copilot,minimax
… codex: enfriamiento vencido … copilot-auto: enfriamiento vencido …
sin pendientes
slug generar-artefactos-qa: plan v1, ronda 0, revisor (sin revisión), arquitecto sin-arquitecto
```

**No hay ninguna aprobación en el historial**: la última revisión (7-dic 16:50) murió con salida 5 y
`consultas.log` registra `revision codex enfriamiento` siete veces ese día. `pendientes` sale «sin pendientes».
Por eso `confirmar` **hoy no serviría**: `claude-arquitecto.sh:1444-1446` muere con
«no hay APROBADO-PROVISIONAL pendiente para 'generar-artefactos-qa': nada que confirmar». El orden correcto es
**primero una revisión que deje aprobación provisional, después `confirmar`**.

---

## 1. Qué hace el cambio (5 líneas)

1. `tools/generar-artefactos-qa.mjs` (781 líneas, nuevo): generador **determinista, sin LLM y sin dependencias npm**
   que lee los manifiestos compilados `schemas/modulos/*.ui.schema.json` y emite, por módulo, un spec de Playwright
   y un guion de demo-engine.
2. La v1 cubre 3 módulos de ejemplo (`tools/generar-artefactos-qa.mjs:21`: `remate_cierre`, `onboarding_hogar`,
   `ficha_comercio`) → **6 artefactos**: 3 specs en `tests/e2e/generated/` y 3 guiones en `docs/demos/`
   (rutas en `tools/generar-artefactos-qa.mjs:697-700`).
3. Valores sintéticos: PRNG `mulberry32` sembrado con el SHA-256 de `<slug>:<campo>`
   (`tools/generar-artefactos-qa.mjs:58-67`); **todo** texto del manifiesto pasa por `literal()`
   (`:113-116`); RUT en el tramo de persona jurídica (`:89-93`); EAN-13 con dígito GS1 (`:96-107`); tabla cerrada de
   widgets y reglas con fallo cerrado nombrando el campo (`:146-148`).
4. `.github/workflows/esquemas-ui.yml`: 4 `paths` nuevos en `push` (`:10-13`) y en `pull_request` (`:20-23`), más
   2 pasos nuevos — «Tests del generador de artefactos QA» (`:59-60`) y «Candado de deriva de los artefactos QA»
   (`:64-65`).
5. `tests/Generador/CiDelNucleoTest.php:377-378`: **2 líneas** que anclan las dos órdenes del workflow
   (2 agregadas, 0 borradas; verificado por `git diff --numstat`).

---

## 2. Evidencia

### 2.1 Commits

| Commit | Alcance | Diff |
|---|---|---|
| `553477c1` | `feat(qa): generador determinista de specs Playwright y guiones de demo-engine (v1)` | 8 archivos, **+1330**, 0 borrados: generador, test de aceptación, 3 specs, 3 guiones |
| `340cec45` | `ci(esquemas-ui): tests y candado de deriva del generador de artefactos QA` | 2 archivos, **+18**: `.github/workflows/esquemas-ui.yml` (16) y `tests/Generador/CiDelNucleoTest.php` (2) |

Contra la base `8b0321ca`: **10 archivos, +1348, 0 borrados** (`git diff --numstat`). Árbol de trabajo limpio,
sin archivos sin rastrear (`status.txt`: «0 archivos sin rastrear»).

### 2.2 Verificaciones realmente corridas (códigos de salida leídos de `verificacion.txt`)

| Tarea | Comando | Salida | Nota |
|---|---|---|---|
| 1 | `node --test tools/test/generar-artefactos-qa.test.mjs` (rojo) | **1** | rojo correcto: `ERR_MODULE_NOT_FOUND` |
| 1 | `node --test tools/test/generar-artefactos-qa.test.mjs` (verde) | **0** | `# pass 13`, `# fail 0`, `# skipped 0` |
| 1 | `node --check` de los 6 artefactos | **0** | solo sintaxis |
| 1 | cabecera, actor y firma del guion | **0** | |
| 1 | el EAN-13 inválido del rechazo está en el spec | **0** | |
| 1 | sin template literals en lo generado | **0** | cierra la objeción 1 de `critica-plan.md` |
| 1 | raíz equivocada (`--raiz no-existe-qa` → 2) | **0** | error de uso correcto |
| 2 | `python3 -c "import yaml"` | **0** | dependencia |
| 2 | comprobación del workflow (rojo) | **1** | rojo correcto: `AssertionError`, **no** `ImportError` |
| 2 | comprobación del workflow (verde) | **0** | `paths` + las 2 órdenes |
| 2 | `php -l` + 2 agregadas/0 borradas + las 2 órdenes presentes | **0** | |
| final | `node tools/generar-artefactos-qa.mjs --verificar` | **0** | sin deriva |
| final | `red-team-fuzzer .` | **0** | 10 archivos del diff, 0 ALTO, 0 MEDIO |
| final | `universal-pattern-detector --with-semgrep tools/generar-artefactos-qa.mjs` | **0** | ⚠ **0 archivos analizados** (ver §5) |
| final | `universal-pattern-detector --with-semgrep .` | **0** | ⚠ **0 archivos analizados** (ver §5) |

**Lo único que NO corrió:** el Pest de `tests/Generador/CiDelNucleoTest.php` (no hay `vendor/` en el worktree) y
toda la suite en GitHub (el commit no está publicado).

### 2.3 Desviaciones del plan

Ninguna funcional. Dos de forma (comillas dobles en `literal()`, y la cita `e2e/tsconfig.json` que en este worktree
está en la línea **29**, no 28 como decía el plan).

---

## 3. Lo que NO está probado — ordenado por riesgo

> Todo lo de esta sección está confirmado en `reporte.md` **y** reverificado en el código. Cada punto cita su
> `archivo:línea`.

### R1 — Los specs nunca se ejecutaron NI compilaron. (mayor riesgo: el entregable puede no funcionar en absoluto)

`tests/e2e/generated/` está **fuera de toda suite y fuera de `tsc`**:
- `e2e/playwright.config.ts:10` → `testDir: './tests'` (relativo a `e2e/`, no a la raíz del repo).
- `e2e/tsconfig.json:29` → `"include": ["*.ts", "tests/**/*.ts", "manual/**/*.ts"]` (solo de `e2e/`).
- `package.json` (raíz) → **no tiene `@playwright/test`** en `devDependencies` (solo `concurrently`).

Consecuencia: nadie ha visto que estos archivos compilen, y nadie ha comprobado su comportamiento en el navegador.
Lo que sigue **sin comprobar por nadie**: que `aria-invalid` pase a `'true'` con el valor inválido
(`tests/e2e/generated/remate_cierre.spec.ts:17`), que `getByLabel('Título del remate')` encuentre el control
(`:15`), ni que el formulario acepte el valor válido (`tests/e2e/generated/ficha_comercio.spec.ts:26-40`).
Los tres specs viajan a cada proyecto generado **sin que nada los ejecute**
(`generador/Operaciones/Exclusiones.php` excluye `tests/Generador` en `:100` pero **no** `tests/e2e/generated`
ni `docs/demos`).

### R2 — El RUT versionado puede coincidir con el de una empresa real. (riesgo legal, permanente al mergear)

`tests/e2e/generated/ficha_comercio.spec.ts:28` deja versionado `76219003-6`. El generador lo calcula en el tramo de
persona jurídica `76_000_000 + rand(1_000_000)` (`tools/generar-artefactos-qa.mjs:89-93`), y el valor es
**determinista por semilla**: o coincide con una empresa real, o no, pero una vez mergeado es definitivo.
El motivo del tramo (evitar el RUT de una persona natural, que "casi seguro pertenece a alguien real") está en el
código y en la `critica-plan.md` objeción 2; el riesgo **no desaparece** y viaja a los videos del demo-engine
(Ley 21.719, minimización). **Decisión pendiente de registrar**, no de resolver en código: aceptar y dejarlo escrito,
o mover el rango.

### R3 — Los guiones nunca se grabaron: `config.baseURL` y el actor `operador` no están validados contra demo-engine.

- `config.baseURL` **sí** es una propiedad real de la config de demo-engine (`src/grabador.mjs:49`,
  `src/contexto.mjs:57`, `src/cli.mjs:84`) y `config` llega al paso del guion (`src/grabador.mjs:204`), así que el uso
  en `docs/demos/remate_cierre.demo.mjs:20` es plausible. Lo que **no** está probado es que una ejecución real lo
  resuelva.
- El actor `operador` (`docs/demos/remate_cierre.demo.mjs:13`, y en los otros dos guiones) **debe existir en
  `config.actores` del proyecto** (`docs/GUIONES.md:37`); no está validado contra ningún proyecto.
- El import `{ portada, cierre }` sí corresponde a las firmas reales (`docs/GUIONES.md:357-358`).
- Ojo con la cita del `reporte.md`: `baseURL?` aparece como **opción de `montar()`** en `docs/GUIONES.md:271`
  (no en `:258`, que es un texto sobre login).

### R4 — El test de transiciones ignora guardas, roles y MFA, y compara el nombre exacto con mayúsculas.

`tools/generar-artefactos-qa.mjs:465-478` (`transicionesPorVisibilidad`) **solo mira `from`**: no evalúa `guard`,
`allowedRoles` ni `requiresStepUpMfa` (lo dice el propio comentario generado en `:498`).
Y las aserciones usan `exact: true` (`:543` y `:546`) con el nombre **en minúscula**
(`tests/e2e/generated/remate_cierre.spec.ts:46-49`: `'publicar'`, `'cancelar'`, `'agotar'`, `'vencer'`).
Consecuencias: (a) el test da una confianza que no tiene sobre qué transiciones son legales de verdad;
(b) con `exact: true` un botón que la UI renderice como «Publicar» **no** coincide → falso rojo el día que se ejecute.
El plan dice que hay que ajustarlo **antes de quitar el `fixme`**; hoy está en `test.fixme` (`:37`) porque el módulo
tiene `gps_pin` obligatorio. `ficha_comercio` y `onboarding_hogar` no tienen máquina de estados, así que no generan
este test.

### R5 — `getByLabel` busca por subcadena.

Playwright hace coincidencia **parcial** salvo `exact: true`, y el generador no lo usa
(`tools/generar-artefactos-qa.mjs:370-374`). Dos etiquetas donde una contiene a la otra → violación del modo estricto
de Playwright. En los 3 módulos de la v1 no hay etiquetas que se contengan entre sí, **pero un módulo nuevo sí podría**:
hay que revisarlo al agregarlo.

### R6 — El Pest de `CiDelNucleoTest` no corrió localmente.

No hay `vendor/` en el worktree. Solo se comprobó `php -l`, el numstat (2/0) y la presencia de las dos órdenes
(`tests/Generador/CiDelNucleoTest.php:377-378`). El verde real depende del CI, después del push.
(Riesgo bajo: `ordenesDe` devuelve un string y `toContain` busca subcadena — `critica-plan.md` lo verificó.)

### R7 — Los artefactos huérfanos no se borran.

Si un proyecto generado borra un módulo de ejemplo, el generador lo omite con aviso
(`tools/generar-artefactos-qa.mjs:718-723`: `aviso: <slug> sin manifiesto, se omite … quedan artefactos huérfanos`)
pero **no borra** los archivos (borrar desde la CLI sería destructivo). Quedan specs/guiones de un módulo que ya no
existe.

### R8 — Nada de esto está integrado al CLI del scaffold.

La v1 no se engancha a `./scaffold schema:compile`, no tiene flag `--sin-qa`, y `Exclusiones.php` no excluye estos
artefactos: en un proyecto generado viajan sin que nada los ejecute (ya contado en R1).

---

## 4. Qué falta para cerrarlo — pasos literales

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` · repo `Hefesto-spa/hefesto-scaffold` · cuenta
`buguenocesar92`.

### Paso 1 — Revisión de zona sensible (produce la aprobación provisional)

```bash
cd /home/cesar/ai-worktrees/scaffold-artefactos-qa
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/claude-arquitecto.sh revisar generar-artefactos-qa
```

Qué puede salir, y qué hacer:

| Situación | Efecto | Acción |
|---|---|---|
| Codex revisa | su aprobación en zona sensible queda **provisional** (`SKILL.md:240`) | seguir al paso 2 |
| Gemini revisa | ídem, provisional | seguir al paso 2 |
| Copilot revisa | provisional (`SKILL.md:442`) | seguir al paso 2 |
| **Solo MiniMax** | **salida 5: BLOQUEADO, zona sensible** (`proveedores.sh:1001-1005`) | es el estado de hoy: **no hay revisión posible desde aquí** |

**Lo que el revisor de zona sensible tiene que mirar de verdad** (no basta con leer el diff):
- El workflow corre código del PR en el runner: `pull_request` (no `pull_request_target`), `permissions: contents: read`
  (`.github/workflows/esquemas-ui.yml:27`) → sin secretos expuestos; el patrón ya existía (`node --test schemas/test/*.test.mjs`,
  `:51`). Los 2 pasos nuevos (`:59-65`) solo leen y ejecutan Node del repo.
- Todo `uses:` con SHA fijado: el propio Pest lo exige (`tests/Generador/CiDelNucleoTest.php:382-385`).
- Los `paths` nuevos (`:10-13`, `:20-23`) no abren una vía para ejecutar código arbitrario con permisos distintos.

### Paso 2 — Segunda opinión (`confirmar`)

```bash
bash $S/claude-arquitecto.sh confirmar generar-artefactos-qa
```

- **Requiere** que ya exista un APROBADO-PROVISIONAL: si no, muere en `claude-arquitecto.sh:1444-1446`.
- En la sesión MiniMax recorre la cadena **menos MiniMax** (quien construyó) **menos quien ya aprobó** (nadie se
  autoaprueba): `claude-arquitecto.sh:1103-1113`. Si `ARQ_CONFIRMAR_CADENA` está vacío y no queda nadie, muere.
- **Nunca Codex** si aprobó Copilot (comparten proveedor GPT). Si aprobó Codex, Copilot puede confirmar.
- Si aprobó Copilot → la segunda opinión tiene que salir de Gemini/agy o de Claude/claude-api.

### Paso 3 — Push

```bash
cd /home/cesar/ai-worktrees/scaffold-artefactos-qa
git push -u origin feature/generar-artefactos-qa
```

- El hook `hooks/arquitecto-guard-push.sh:43-50` **niega** `git push`, `git merge`, `gh pr create` y `gh pr merge`
  mientras haya un APROBADO-PROVISIONAL sin confirmar en el repo. Después del `confirmar` debería dejar pasar.
- Si aun así bloquea (p. ej. cola de otro slug del mismo repo): `ARQ_PERMITIR_PROVISIONAL=1 git push …`, **solo** con un
  `confirmar` real detrás.
- `sesion estado .` antes de tocar (regla de `~/Dev/CLAUDE.md`): no hay marcador ajeno ahora mismo.
- La rama **no tiene upstream propio**: `git rev-parse @{u}` devuelve `origin/develop` (heredado de la creación);
  `--set-upstream` explícito evita surprises.

### Paso 4 — PR a `develop`

```bash
gh pr create --base develop --head feature/generar-artefactos-qa \
  --title "feat(qa): generador determinista de specs Playwright y guiones de demo-engine (v1)" \
  --body "…"
```
Repo `Hefesto-spa/hefesto-scaffold`, cuenta personal `buguenocesar92` (no hace falta `GH_TOKEN` de `muni-graneros`).
Si el hook bloquea `gh pr create` por provisional sin confirmar, es que falta el paso 2.

### Paso 5 — CI en GitHub (compuerta de cierre)

```bash
cd /home/cesar/ai-worktrees/scaffold-artefactos-qa
bash $S/verificar.sh generar-artefactos-qa final \
  'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --sha 340cec45 --intervalo 120'
```

Códigos (`ci-github.sh`): **0** todo verde · 1 checks no verdes · 2 API no disponible · 3 commit no publicado o sin
acceso · 4 sin checks · 64 argumentos inválidos · 124 timeout con checks pendientes.
**Este es el verde que falta**: el Pest de `CiDelNucleoTest` (el único test que no se pudo correr local) y el workflow
`esquemas-ui.yml` con sus 2 pasos nuevos (`:59-65`).

### Paso 6 — Cierre (solo con salida 0)

- Merge a `develop` (sin squash; rama al día con la base: `origin/develop` == `8b0321ca`).
- Informe en `~/Dev/reports/personal/hefesto-scaffold-generar-artefactos-qa.md` (nunca en la bóveda, que es derivada).
- `avisar-telegram "hefesto-scaffold: generar-artefactos-qa aprobado"` (solo estado y nombres).
- **Dejar escrito en el informe** el punto R2 (el RUT `76219003-6` puede coincidir con una empresa real) y los puntos
  R1/R3 (nada se ejecutó ni se grabó): son límites del alcance, no defectos del código, pero deben quedar por escrito.

---

## 5. Aviso: `universal-pattern-detector` no es evidencia aquí

Corrió sobre **0 archivos**, en los dos modos, y ambos salieron con código 0:

```
Alcance:  archivo · 0 archivos analizados · semgrep: …
Hallazgos: 0 ALTO, 0 MEDIO, 0 BAJO
…
Alcance:  diff contra 8b0321ca · 0 archivos analizados · semgrep: …
Hallazgos: 0 ALTO, 0 MEDIO, 0 BAJO
```

La causa: **no soporta `.mjs`**, y los 2 archivos que más lo necesitan lo son —
`tools/generar-artefactos-qa.mjs` (781 líneas) y `tools/test/generar-artefactos-qa.test.mjs` (253 líneas).
Su salida 0 **no es evidencia de nada**. El plan lo anticipaba (`plan.md:594`: «si ese escáner no analiza archivos
`.mjs` (0 archivos analizados), `reporte.md` lo dice tal cual: no se cuenta como prueba»).

El único escáner que **sí** leyó el diff fue `red-team-fuzzer .`: 10 archivos, **0 ALTO, 0 MEDIO** — y el propio
escáner advierte que «esto no prueba ausencia de vulnerabilidades». Los `.mjs` no han pasado por ningún analizador
estático ni por un type checker.

---

## 6. Estado

**¿Puede cerrarse hoy? no —** no hay ninguna aprobación en el historial (la última revisión del 7-dic 16:50 murió con
salida 5 por zona sensible y `pendientes` sale vacío), `confirmar` sin aprobación previa muere en
`claude-arquitecto.sh:1444`, y el verde que cierra el slug (Pest de `CiDelNucleoTest` + los 2 pasos nuevos de
`esquemas-ui.yml`) solo existe **después** del push, en GitHub.

**¿Puede cerrarse el 10-dic? sí, si:** Codex revisa (aprobación provisional por zona sensible) → otra casa que no sea
Codex da el `confirmar` → push + PR a `develop` → `ci-github.sh` en 0. Sin revisar nada más: el código no tiene
defectos conocidos; lo que falta es **aprobación y verde**, no trabajo.

**Riesgo que queda abierto y que hay que decidir explícitamente (no se arregla, se registra):** el RUT `76219003-6`
versionado (R2). Y los tres límites que la revisión tiene que dejar por escrito en el informe de cierre: los specs
nunca se ejecutaron ni compilaron (R1), los guiones nunca se grabaron (R3) y el test de transiciones no evalúa guardas,
roles ni MFA (R4).
