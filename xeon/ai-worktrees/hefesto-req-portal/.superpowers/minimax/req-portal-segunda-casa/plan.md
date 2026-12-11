# Plan: arreglos del portal que encontró la segunda revisión de req-portal (#197)

## Diagnóstico

La segunda casa (Codex) revisó el carril req-portal (`dc676b92..ef0db99a`, construido por MiniMax y revisado por Gemini) y dio CAMBIOS: `~/ai-worktrees/hefesto-197-segunda/.superpowers/minimax/x197-req-portal/revision-1.md`. Comprobé cada hallazgo contra la head actual de #197 (e4326739). Rutas relativas a `presets/modulos/requerimientos/portal/`.

| # | Hallazgo | Estado en e4326739 |
|---|---|---|
| 1 | `src/components/pasos/PasoClarificar.tsx:28,32,168`: «Cambiar» agrega el id a `editando` y nada lo quita. Tras guardar, el formulario sigue abierto en vez de mostrar la respuesta. `alResponder` es `(id, respuesta) => void` (`:15`), y `responder` en `src/components/Asistente.tsx:92-108` ya es async y atrapa el fallo. | **Abierto** |
| 2 | `listar()` descarta `meta`. | Ya corregido (`src/lib/api.ts:176-189`, `tests/api-paginacion.test.ts`) |
| 3 | Errores de validación sin `aria-invalid`/`aria-describedby`: en `PasoClarificar.tsx`, el radiogroup (`:93`) y el textarea (`:127`) junto a `<p id="error-${id}">` (`:145`); en `src/components/pasos/PasoAprobar.tsx`, el checkbox `#confirmacion` (`:160-167`) junto a `<p id="error-aprobar">` (`:178`), con el error que fija `:55`. | **Abierto** |
| 4 | Falta `pattern` en `sistema`. | Obsoleto: ahora `sistema` es un `<select>` (`PasoDescribir.tsx:150`) |
| 5 | Enlaces armados con `codigo` sin validar ni codificar: `src/components/MisRequerimientos.tsx:152`, `src/components/Seguimiento.tsx:257` y `src/components/pasos/PasoFinal.tsx:45`. `CODIGO_RE` existe en `src/lib/api.ts:15` y `urlComprobantePdf` ya valida (`:252-256`). | **Abierto** |
| 6 | Subrayado de enlaces. | Ya corregido (`src/styles/portal.css:126-128`, d19684a4) |

Zona: auth del lado cliente del portal (dev-8e, 4-dic). Según la regla de Brain del 4-dic para carriles sensibles nuevos de Hefesto, **construye Codex, revisa Opus y confirma Copilot**. El constructor y el confirmador son ambos GPT, y así queda escrito en el informe.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Son tres ajustes locales y una función pura de URL.

## Comportamiento exigido

1. **Edición de una respuesta:**
   - `alResponder` pasa a `(id: number, respuesta: string) => Promise<boolean>`. `responder` en `Asistente.tsx` devuelve `true` si `api.responder` y `api.detalle` terminan bien, y `false` en el `catch`, que sigue llamando a `fallar`.
   - `guardar` en `PasoClarificar` es async. Con `true`, quita el id de `editando` y borra `respuestas[id]`. Con `false`, deja todo como estaba.
   - Al pulsar «Cambiar», `respuestas[id]` se inicializa con `clarificacion.respuesta`, así el campo arranca con la respuesta guardada. Hoy `valor` es `respuestas[id] ?? ''` (`PasoClarificar.tsx:79`) y la edición arranca vacía (ronda 2, punto 1).
2. **Errores accesibles:**
   - En `PasoClarificar`, con `errores[id]` definido: el radiogroup lleva `aria-invalid="true"` y el textarea lleva `aria-invalid={true}`, y los dos llevan `aria-describedby="error-${id}"`. Sin error, `aria-invalid` no está o es `false`, y `aria-describedby` no apunta al error.
   - En `PasoAprobar`, con `error !== null`: el checkbox `#confirmacion` lleva `aria-invalid={true}` y `aria-describedby="error-aprobar"`.
3. **URLs con código:**
   - En `src/lib/api.ts` se agregan `urlDeSeguimiento(codigo: string): string | null` (`/requerimientos/ver/?codigo=<encodeURIComponent(codigo)>`) y `urlDeContinuar(codigo: string): string | null` (`/requerimientos/nuevo/?codigo=…`). Si `!CODIGO_RE.test(codigo)` devuelven `null`.
   - Los tres sitios del hallazgo 5 usan esas funciones. Si dan `null`, se muestra el código como texto, sin `<a>`, y en `PasoFinal` y `Seguimiento` no se muestra el enlace.
   - `encodeURIComponent` es defensa en profundidad: con `CODIGO_RE` no cambia nada observable, así que no tiene test propio (crítica 5).
   - `Seguimiento.tsx:250` llama a `urlComprobantePdf`, que lanza con un código inválido (`api.ts:252-256`). Ahí se comprueba antes `api.codigoValido(codigo)` (o el nombre que tenga la función de `api.ts:69`, que se exporta si hace falta). Si no es válido, no se muestra el enlace del PDF y el render no lanza (crítica 6).

## Tarea 1: tests (rojo primero)

Siguen el estilo de `tests/mis-requerimientos.test.tsx` (vitest, Testing Library, `vi.mock` de `../src/lib/api`):

- `tests/paso-clarificar.test.tsx` (nuevo):
  - **a)** Con una clarificación ya respondida: clic en «Cambiar», escribir otra respuesta y «Guardar», con un `alResponder` que resuelve `true`. El textarea desaparece y vuelve a aparecer «Cambiar».
  - **b)** Lo mismo con `alResponder` que resuelve `false`: el textarea sigue visible. Es una guardia de no regresión, no un rojo. El rojo lo aporta a) (crítica 1).
  - **a0)** Con una clarificación de texto ya respondida («respuesta vieja»), al hacer clic en «Cambiar» el textarea muestra «respuesta vieja» (ronda 2, punto 1).
  - **b2)** Después de a), se vuelve a renderizar con props cuya respuesta es la nueva. Un nuevo clic en «Cambiar» muestra en el textarea esa respuesta nueva, no un texto local anterior: `respuestas[id]` se borró (crítica 3).
  - **c)** Enviar vacío: el textarea tiene `aria-invalid="true"` y su `aria-describedby` apunta a un elemento cuyo texto es «Responde la pregunta.».
  - **c2)** Texto de más de `MAX_RESPUESTA` caracteres: el textarea tiene `aria-invalid="true"` y su `aria-describedby` apunta al mensaje de longitud (ronda 2, punto 4).
  - **d)** El mismo caso c) con una clarificación de tipo `opcion` y el radiogroup. El error de «opción inválida» no se puede provocar desde la UI, porque los radios solo ofrecen opciones válidas. El `aria-invalid` depende de `errores[id]` y no del texto del mensaje, así que c, c2 y d cubren esa regla.
- `tests/paso-aprobar-copia.test.tsx` (existe; se agrega un `it`): aprobar sin marcar el checkbox deja `#confirmacion` con `aria-invalid="true"` y `aria-describedby="error-aprobar"`, y el texto «Confirma que esta descripción es lo que necesitas.».
- `tests/asistente.test.tsx` (existe; se agregan dos `it` de integración con `api` mockeado, crítica 2):
  - Con `api.responder` y `api.detalle` que resuelven: editar una respuesta respondida y «Guardar» llama a `api.detalle` y cierra el formulario.
  - Con `api.responder` que rechaza: aparece el mensaje de error de `fallar` y el formulario sigue abierto.
- `tests/seguimiento.test.tsx` (existe; se agregan dos `it`, críticas 4 y 6, y ronda 2 punto 2):
  - con un `codigo` válido y un estado que muestra «continuar», el enlace apunta a `/requerimientos/nuevo/?codigo=REQ-2026-0001`;
  - con un `codigo` inválido en ese mismo estado, el componente renderiza sin lanzar, sin enlace de continuar y sin enlace al PDF.
- `tests/paso-final.test.tsx` (nuevo, crítica 4): con un código válido, el enlace «Ver el seguimiento» apunta a `/requerimientos/ver/?codigo=REQ-2026-0001`. Con uno inválido, no hay enlace.
- `tests/urls-codigo.test.ts` (nuevo):
  - `urlDeSeguimiento('REQ-2026-0001')` devuelve `'/requerimientos/ver/?codigo=REQ-2026-0001'`.
  - Para `'REQ-2026-0001&x=1'`, `'"><script>'`, `''` y `'req-2026-0001'` devuelve `null`.
  - Lo mismo con `urlDeContinuar`.
- `tests/mis-requerimientos.test.tsx` (se agrega un `it`): una fila con `codigo: 'REQ-2026-0001"><b>x'` no genera ningún `<a>` con ese texto, y el código aparece como texto.

Verificaciones, cada una con `bash $S/verificar.sh req-portal-segunda-casa 1 '<comando>'`, con `C=presets/modulos/requerimientos/portal`:

- rojo, antes de tocar `src/`: `--rojo 'cd presets/modulos/requerimientos/portal && ~/bin/carga-segura req-portal -- npx vitest run tests/paso-clarificar.test.tsx tests/urls-codigo.test.ts tests/paso-aprobar-copia.test.tsx tests/mis-requerimientos.test.tsx tests/asistente.test.tsx tests/seguimiento.test.tsx tests/paso-final.test.tsx'`. El último fin tiene que ser `rojo=1 exit=1`.
- verde, el mismo comando sin `--rojo` → exit 0.
- `cd presets/modulos/requerimientos/portal && ~/bin/carga-segura req-portal -- npm run check` → exit 0.
- `cd presets/modulos/requerimientos/portal && ~/bin/carga-segura req-portal -- npm test` → exit 0 (toda la suite vitest).
- `cd presets/modulos/requerimientos/portal && ~/bin/carga-segura req-portal -- npm audit --omit=dev` → exit 0. Necesita red: lo corre el arquitecto si el constructor no la tiene (crítica 7).

Commit: `git -c core.fsmonitor=false commit --only -m "fix(requerimientos): el portal cierra la edición al guardar, asocia los errores y valida el código de los enlaces" -- <src y tests tocados>`. Sin atribución a IA. Rutas permitidas: solo `presets/modulos/requerimientos/portal/src/**` y `presets/modulos/requerimientos/portal/tests/**`.

## Verificación final

- `bash $S/verificar.sh req-portal-segunda-casa final 'out="$(red-team-fuzzer --base e4326739 . 2>&1)"; rc=$?; echo "$out"; test "$rc" = 0 && printf "%s\n" "$out" | grep -qE "Hallazgos: 0 ALTO, 0 MEDIO"'` → exit 0 (crítica 7).
- `bash $S/verificar.sh req-portal-segunda-casa final 'out="$(universal-pattern-detector --with-semgrep --base e4326739 . 2>&1)"; rc=$?; echo "$out"; test "$rc" = 0 && printf "%s\n" "$out" | grep -qE "Hallazgos: 0 ALTO, 0 MEDIO"'` → exit 0.
- `bash $S/verificar.sh req-portal-segunda-casa final 'test -z "$(git status --short --untracked-files=all)" && test -z "$(git diff --name-only e4326739 HEAD | grep -vE "^presets/modulos/requerimientos/portal/(src|tests)/")"'` → exit 0.

## Entorno y prohibiciones

- `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. El worktree es `~/ai-worktrees/hefesto-req-portal`, rama `feature/req-portal`, HEAD e4326739.
- Paso 0 (lo hace el arquitecto antes de construir): `npm ci` en el portal bajo carga-segura. El constructor no corre `npm install` ni `npm ci`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Sin docker. Prohibido subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO. verificacion.txt es solo de anexar. No toques `.env`, `.githooks`, los workflows, `package.json` ni `package-lock.json`.
- Si un resultado difiere del plan, no cambies el esperado: escribe bloqueo.md con la salida y PARA.

## Crítica previa al sellado

agy sin sesión, 4-dic. Critica Codex y se sella con `ARQ_CRITICA_PLAN=0`. El veredicto literal está en `critica-codex-20261204T063156.md`: «CRITICA: OBJECIONES», con 7 puntos.

- Incorporados: 2 (tests de integración de Asistente), 3 (b2), 4 (paso-final y seguimiento), 6 (PDF con código inválido) y 7 (carga-segura y conteo de hallazgos).
- 1: b) queda declarado como guardia de no regresión.
- 5: `encodeURIComponent` queda declarado como defensa en profundidad no observable.


Ronda 2 (`critica-codex-20261204T063703.md`, «CRITICA: OBJECIONES», 4 puntos):
- Incorporados: 1 (precarga al editar, a0), 2 (continuar positivo en Seguimiento) y 4 (c2, longitud máxima).
- El 3 (la e2e del portal no corre en ninguna parte y su fixture está obsoleto) queda fuera de alcance, declarado y avisado.

Se sella tras la ronda 2.

## Solo arquitecto

Push a `feature/req-portal`, final estricto de #197 y la revisión de Opus. Después, la confirmación de Copilot. #197 sigue en draft hasta que Gemini confirme api, api-cierre y github.

## Fuera de alcance

- Los hallazgos 2, 4 y 6, que ya están resueltos u obsoletos.
- El backend (`src/Http`, Gatekeeper) y la paginación.
- **La suite e2e del portal (`tests/e2e/portal.spec.ts`)** (ronda 2, punto 3). Ningún workflow la corre: el job «Playwright E2E» ejecuta `npx playwright test accesibilidad` sobre `e2e/` de la raíz (`ci.yml:396-419`). Su fixture de paginación (`meta: {}`, `:135-137`) ya no calza con `listar()`, y no mockea `/sistemas`. Arreglarla y sumarla al CI va en otro carril, y queda avisado a dev-8e. Este carril se verifica con vitest.

## Datos de cliente: no

PLAN_LISTO
