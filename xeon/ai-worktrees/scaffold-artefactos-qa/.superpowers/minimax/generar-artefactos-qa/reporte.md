# Reporte: generar-artefactos-qa (Oleada 2 F, v1)

Constructor MiniMax, 7-dic-2026. Worktree `/home/cesar/ai-worktrees/scaffold-artefactos-qa`, rama
`feature/generar-artefactos-qa`, base `8b0321ca`. Sin push, sin PR, sin merge.

## Qué se hizo

Un generador determinista, sin LLM y sin dependencias npm, que lee los manifiestos compilados de
`schemas/modulos/*.ui.schema.json` y emite por módulo un spec de Playwright
(`tests/e2e/generated/<slug>.spec.ts`) y un guion de demo-engine (`docs/demos/<slug>.demo.mjs`).
La v1 cubre `remate_cierre`, `onboarding_hogar` y `ficha_comercio`.

- `tools/generar-artefactos-qa.mjs`: el generador (PRNG `mulberry32` sembrado con el SHA-256 de
  `<slug>:<campo>`, `literal()` para todo texto del manifiesto, RUT en el tramo de persona jurídica,
  EAN-13 con dígito GS1, tabla cerrada de reglas y widgets, fallo cerrado con el nombre del campo).
- `tools/test/generar-artefactos-qa.test.mjs`: el test de aceptación **copiado byte a byte** del plan
  (líneas 276-528 del bloque sellado; verificado con `diff` contra el plan: idéntico).
- `tests/e2e/generated/*.spec.ts` y `docs/demos/*.demo.mjs`: los 6 artefactos generados.
- `.github/workflows/esquemas-ui.yml`: `paths` (push y pull_request) y dos pasos nuevos (tests del
  generador + candado de deriva).
- `tests/Generador/CiDelNucleoTest.php`: dos líneas agregadas al `it` del workflow de esquemas UI
  (exactamente 2 agregadas, 0 borradas).

## Commits

- `553477c1` — `feat(qa): generador determinista de specs Playwright y guiones de demo-engine (v1)`
- `340cec45` — `ci(esquemas-ui): tests y candado de deriva del generador de artefactos QA`

## Verificaciones (con su código de salida real)

| Tarea | Verificación | Salida |
|---|---|---|
| 1 | `node --test tools/test/generar-artefactos-qa.test.mjs` (rojo, antes del generador) | 1 (rojo correcto: `ERR_MODULE_NOT_FOUND`) |
| 1 | `node --test tools/test/generar-artefactos-qa.test.mjs` (verde) | 0 — `# pass 13`, `# fail 0`, `# skipped 0` |
| 1 | `node --check` de los 6 artefactos | 0 |
| 1 | Cabecera, actor y firma del guion | 0 |
| 1 | El EAN-13 inválido del rechazo en vivo está en el spec | 0 |
| 1 | Sin template literals en lo generado | 0 |
| 1 | Raíz equivocada (`--raiz no-existe-qa` -> 2) | 0 |
| 2 | `python3 -c "import yaml"` (dependencia) | 0 |
| 2 | Comprobación del workflow (rojo, antes del cambio) | 1 (rojo correcto: `AssertionError`, no `ImportError`) |
| 2 | Comprobación del workflow (verde) | 0 |
| 2 | `php -l` + 2 líneas agregadas / 0 borradas + las dos órdenes presentes | 0 |
| final | `node tools/generar-artefactos-qa.mjs --verificar` | 0 |
| final | `red-team-fuzzer .` | 0 — 0 ALTO, 0 MEDIO (10 archivos del diff) |
| final | `universal-pattern-detector --with-semgrep tools/generar-artefactos-qa.mjs` | 0 — **0 archivos analizados** |

## Lo que NO está probado (importante)

- **Los specs generados no se ejecutaron contra una app.** En este repo no hay app: solo se verificó
  su **generación** (que el generador produce esos textos, que son deterministas, que tienen sintaxis
  válida y que no se desvían de los manifiestos). El comportamiento en el navegador —que
  `aria-invalid` se ponga en `true` con el valor inválido, que `getByLabel` encuentre el control,
  que el formulario acepte el valor válido— **no está comprobado por nadie todavía**.
- **Nada ejecuta ni compila todavía los specs.** `tests/e2e/generated/` está fuera de toda suite y
  fuera de `tsc`: `e2e/playwright.config.ts` usa `testDir: './tests'` (relativo a `e2e/`) y
  `e2e/tsconfig.json` solo incluye `*.ts`, `tests/**/*.ts` y `manual/**/*.ts` de `e2e/`; el
  `package.json` raíz no tiene `@playwright/test`. Integrarlos a una suite queda fuera de alcance.
- **Los guiones no se grabaron.** `config.baseURL` y el actor `operador` **no están validados contra
  demo-engine**: `config.baseURL` solo aparece como `baseURL?` en la opción `montar()` de
  `Hefesto-spa/demo-engine` (`docs/GUIONES.md:258`) y el actor `operador` depende de la
  `config.actores` del proyecto. El import `{ portada, cierre }` sí corresponde a las firmas de
  `docs/GUIONES.md:344-345` (commit `0b3143487619`).
- **El test de transiciones es deliberadamente superficial.** Solo filtra por `from`: no evalúa
  `guard`, `allowedRoles` ni `requiresStepUpMfa`, y compara el nombre **exacto y con mayúsculas**
  (`exact: true`, `publicar` en minúscula). Hay que ajustarlo antes de quitar el `fixme`.
- **Pest de `CiDelNucleoTest` no ejecutado localmente** (sin `vendor/` en el worktree). Solo se
  comprobó la sintaxis (`php -l`), el diff (2 líneas agregadas, 0 borradas) y la presencia de las dos
  órdenes. El verde real del Pest queda para el CI, después del push.
- **`universal-pattern-detector` no es una prueba aquí:** no analiza archivos `.mjs` y reportó
  **0 archivos analizados** en los dos modos (el `.mjs` puntual y el diff completo). No se cuenta como
  prueba de nada; el único escáner que sí miró el diff fue `red-team-fuzzer` (0 ALTO, 0 MEDIO).
- **`getByLabel` busca por subcadena:** dos etiquetas donde una contiene a la otra generan una
  violación del modo estricto de Playwright. En los tres módulos de la v1 no hay etiquetas que se
  contengan entre sí, pero un módulo nuevo sí podría: hay que revisarlo al agregarlo.
- **El RUT calculado (tramo 76.000.000-76.999.999) puede coincidir con el de una empresa real.**
  Se eligió ese tramo a propósito (el de personas naturales casi seguro pertenece a alguien real y
  quedaría versionado y en los videos: minimización, Ley 21.719), pero el aviso va aquí porque el
  riesgo no desaparece.
- La v1 no tiene factories, seeders ni Parquet, no se integra en `./scaffold schema:compile` y no
  excluye estos artefactos en `generador/Operaciones/Exclusiones.php`: en un proyecto generado, los
  `tests/e2e/generated/` viajan sin que nada los ejecute.
- Si un proyecto generado borra un módulo de ejemplo, el generador lo omite con aviso
  (`aviso: <slug> sin manifiesto, se omite`) y sus artefactos quedan huérfanos en disco: el aviso lo
  dice, pero **no los borra** (borrar archivos de un proyecto ajeno desde la CLI sería destructivo).

## Desviaciones del plan

Ninguna funcional. Dos de forma, que no cambian el comportamiento:

1. `literal()` está escrito con comillas dobles en las cadenas de reemplazo (el plan las mostraba con
   comillas simples). El escape es idéntico: barra invertida, comilla simple, `\n`, `\r` y los
   separadores U+2028/U+2029. El test congelado comprueba el escape de la comilla, la barra y el
   U+2028.
2. La cita `e2e/tsconfig.json:29` del plan: en este worktree la lista `include` está en la línea 29
   (la 28 es el cierre de `compilerOptions`), así que la objeción de forma de la ronda 13 no aplica
   tal como está escrita. No se cambió nada por eso.

## Revisión del arquitecto

`ARQUITECTO_CADENA=codex,minimax bash claude-arquitecto.sh revisar generar-artefactos-qa` → **salida 5
(BLOQUEADO: zona sensible, MiniMax no puede aprobar: `.github/workflows/esquemas-ui.yml`)**.

Diagnóstico (no es un defecto del código):

- La cadena pidió `codex,minimax`. Codex estaba **en enfriamiento** (`consultas.log`:
  `2026-12-07T10:01:28 revision codex enfriamiento`), así que cayó a `minimax`.
- `proveedores.sh:999-1003` no deja que MiniMax apruebe un diff que toca una zona sensible, y
  `zonas-sensibles.txt` marca `(^|/)\.github/workflows/`. La Tarea 2 del plan **obliga** a tocar
  `.github/workflows/esquemas-ui.yml`, así que el bloqueo es estructural de este plan, no un
  descuido del diff.
- Gemini/agy y Copilot no tienen cuota hasta el 1-ene (y no se los puede llamar), así que hoy no hay
  otra casa que pueda dejar la aprobación en cola.

Qué queda pendiente para el arquitecto: `confirmar` la aprobación con otra casa (nunca Codex, que
comparte proveedor GPT con Copilot) antes del push/merge, y el verde del `ci-github.sh` sobre el
commit publicado, que incluye el Pest de `CiDelNucleoTest` (el único que no se pudo correr local).
