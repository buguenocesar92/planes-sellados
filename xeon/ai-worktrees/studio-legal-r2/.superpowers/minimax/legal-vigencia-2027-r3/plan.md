# Plan r3: re-verificación del PR #12 ya fusionado (Ley 21.719 en vigencia el 15-oct-2027) — hefesto-studio-docker

## Por qué r3

r3 rehace desde cero la evidencia de `legal-vigencia-2027-r2`. Este r3 sigue al r2, que a su vez sigue al carril
original. Motivos:

- r2 registró por error un escaneo con una configuración de semgrep que no existe (`p/html`, HTTP 404), y la
  compuerta no permite anular un bloque registrado: `verificacion.txt` es de solo anexar.
- r2 se selló con la base en `a4ef8b0`, que es el propio merge revisado, así que la compuerta vio «No hay cambios
  desde la base» y la revisión nunca recibió el diff del #12. La base correcta es `f0e9596` (`a4ef8b0^1`): con ella
  el diff es exactamente el del PR #12 (7 archivos) y la revisión los ve.
- `universal-pattern-detector` no analiza `.html`, `.json` ni `.mjs` (`EXTENSIONES_SOPORTADAS` = .php .ts .js .jsx .tsx
  .py .go .rs), así que con `--base f0e9596` su alcance es de 0 archivos y su salida no verifica nada. Codex lo
  objetó dos veces en r2.

Por eso en r3 el escáner de olores corre con `--todo .` (alcance real, con archivos analizados) y los 7 archivos del
diff se cubren con semgrep directo, que sí los parsea, con las mismas reglas locales más `p/javascript` y
`p/secrets`. El `verificacion.txt` de r2 no se toca ni se copia.

Antecedente del r2: el carril `legal-vigencia-2027` (PR #12, merge `a4ef8b0`, en producción desde el 1-dic) se aprobó
sobre una evidencia que no vale. Su `verificacion.txt` se archivó como `verificacion-ronda1.txt` y se volvió a
registrar, lo que equivale a editarlo (regla de César del 1-dic). Esta ronda pide una revisión nueva del diff ya
fusionado (`f0e9596..a4ef8b0`). El worktree está desacoplado en `a4ef8b0` y la base sellada es `f0e9596`. Aquí no se
cambia código: si aparece un defecto, va por un bugfix normal a `main`, porque el sitio está en producción.

Revisa Codex.

## Datos de cliente: no

## Sello

Ningún crítico externo respondió el 11-dic-2026, y el plan se sella por eso con `ARQ_CRITICA_PLAN=0`, con el
motivo escrito aquí:

- **Copilot** (primer crítico de la cadena): sin cuota. La skill registró el enfriamiento a las 04:14.
- **DeepSeek**: 402, sin saldo.
- **Opus**: en una sesión MiniMax no se llama a Claude, y la propia skill lo veta para el rol de crítico.
- **Gemini por el arnés**: vetado (`gemini_critico_vetado`): el arnés rechaza `gemini`.
- **Antigravity directo**, cuenta 2 (`flock ~/.cache/agy1.turno agy2 gemini-4-neon-high`): 429
  RESOURCE_EXHAUSTED, "Individual quota reached", reinicio en ~57 h.
- **Antigravity directo**, cuenta 1 (`agy gemini-4-neon-high`): el mismo 429, mismo reinicio.

Queda el motivo, casa por casa, en `.superpowers/minimax/legal-vigencia-2027-r3/anexo-critica-no-disponible.md`.
El plan se sella igual con `ARQ_CRITICA_PLAN=0` porque lo autorizó César el 10-dic-2026 para esta tarea: "puedes
crear un plan tú o codex o antigravity o copilot; son 5 cuentas que pueden sellar planes". Codex tampoco puede actuar
como segunda casa: comparte proveedor con Copilot.

## Reglas de aislamiento (obligatorias)

- Prohibido: docker, leer `.env` o entornos ajenos, editar `verificacion.txt`, `CARGA_MAX*`/nice y push.
- Regla de César (2-dic): en el Xeon solo corre el test puntual. Nada de `npm test` completo, build, E2E ni docker.

## Diagnóstico

- El diff del #12 toca 7 archivos (90 inserciones, 8 eliminaciones):
  - `src/data/legal/privacidad.html` y `src/data/legal/proteccion-datos.html`
  - sus copias en `dist/legal/*/index.html`
  - `src/data/studio-fragments.json`
  - `dist/index.html`
  - la prueba guardiana `portable/tests/legal-vigencia.test.mjs` (18 casos)
- Defecto conocido del #12: `scripts/test-unified.cjs:6-7` queda en rojo en local. Se arregla en otro carril
  (`portal-seo-sin-historial`, PR #15) y aquí queda fuera de alcance.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No: es una re-verificación sin código.

## Tarea 1: la prueba guardiana falla sobre la base y pasa sobre el merge

- Rojo: sobre `f0e9596`, en un worktree temporal y con solo la prueba copiada:
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh legal-vigencia-2027-r3 1 --rojo 't=$(mktemp -d)/b && git worktree add -q --detach "$t" f0e9596 && mkdir -p "$t/portable/tests" && cp portable/tests/legal-vigencia.test.mjs "$t/portable/tests/" && (cd "$t" && node --test portable/tests/legal-vigencia.test.mjs); r=$?; git worktree remove --force "$t"; exit $r'` → ≠ 0 (la base dice que la ley «rige» desde la fecha antigua).
- Verde: sobre `a4ef8b0`, `... legal-vigencia-2027-r3 1 'node --test portable/tests/legal-vigencia.test.mjs'` → 0, con 18 de 18.

## Verificación final

- CI del commit fusionado, en GitHub (no hay PR abierto porque ya está fusionado):
  `verificar.sh legal-vigencia-2027-r3 final 'test "$(git rev-parse HEAD)" = "$(git rev-parse a4ef8b0)" && gh api repos/buguenocesar92/hefesto-studio-docker/commits/a4ef8b0/check-runs -q ".check_runs | length" | grep -qvx 0 && ! gh api repos/buguenocesar92/hefesto-studio-docker/commits/a4ef8b0/check-runs -q ".check_runs[] | .status + \":\" + (.conclusion // \"\")" | grep -vqxE "completed:(success|skipped|neutral)"'` → 0.
- `red-team-fuzzer --base f0e9596 .` → 0, con 7 archivos analizados. El fuzzer no filtra por extensión: lee los
  `.html`, `.json` y `.mjs` del diff.
- `universal-pattern-detector --todo .` → 0, con alcance real (archivos analizados) y 0 ALTO, 0 MEDIO. El alcance
  `--todo` es a propósito: con `--base f0e9596` su alcance sería de 0 archivos, porque los 7 del diff son `.html`,
  `.json` y `.mjs` y quedan fuera de su lista de extensiones. Los BAJO que reporta son de archivos ajenos al diff
  (bundles minificados de `dist/` y `modules/plantillas/dist/`, más `src/lib/hefesto-scaffolding.ts`,
  `src/components/react/SolutionConfigurator.tsx`, `scaffolding-kit/app/Services/CloudflarePagesRebuilder.php` y
  `scripts/build-product-visuals.py`), ninguno tocado por el #12.
- `git diff --name-only f0e9596 a4ef8b0 | xargs semgrep scan --metrics=off --error --scan-unknown-extensions --config ~/.config/universal-pattern-detector/semgrep-rules.yml --config p/javascript --config p/secrets` → 0, con «Targets scanned: 7» y 0 hallazgos. Estos son los 7 archivos del diff, los que el detector de olores no puede parsear.

## Fuera de alcance

- Cambiar código.
- Arreglar `test-unified.cjs` (va en el PR #15).
- Reescribir la historia de git.

PLAN_LISTO
