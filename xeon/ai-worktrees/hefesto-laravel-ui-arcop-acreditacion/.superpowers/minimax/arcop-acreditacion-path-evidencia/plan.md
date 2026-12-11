# arcop-acreditacion-path-evidencia — revisión de Claude sobre todo el PR #21 (S3), solo evidencia

Hallazgo **S3** (auditoría 1-dic). Repo `hefesto-laravel-ui`, rama `bugfix/claude-arcop-acreditacion-path`, PR #21.
**Base: `cc62eed`** (r2 construido). **Cabeza revisada: `1935fef`**. Es zona sensible: subida de archivos y evidencia
de la Ley 21.719.

## Por qué existe este slug (decisión de dev-8e, 4-dic)

Los slugs que construyeron el PR no dejan revisar el diff completo con otra casa:

- `arcop-acreditacion-path-r3` (base `cc62eed`) construyó la Tarea 1 en `e088ade`. Su Tarea 2 paró por dos defectos del
  plan: el doble estricto de `Supresiones` y el conteo con `--list-tests`.
- `arcop-acreditacion-path-r4` (base `e088ade`) construyó la Tarea 2 en `1935fef`. Su `revisar` solo ve el diff desde
  `e088ade`, así que el código de seguridad de la Tarea 1 (`CreateSolicitud.php`) no lo vio ningún revisor. Además,
  Codex construyó y Codex revisó: es la misma casa.

Este slug **no construye nada ni cambia ningún archivo**. Su base es `cc62eed` y su diff es el PR completo
(`cc62eed..1935fef`). Lo revisa **Claude**, en solo lectura, con `ARQUITECTO_CADENA=claude,claude-api`: Copilot, agy y
DeepSeek no están disponibles. Por ser zona sensible, la aprobación queda **provisional** hasta que la confirme Brain.
No rebate al revisor de r4: es otro slug, con otra base y con el porqué escrito.

**Sellado sin crítica (`ARQ_CRITICA_PLAN=0`), con autorización de dev-8e del 4-dic:** slug solo de evidencia, sin
construcción; Codex sin cuota hasta 05:48, agy/Copilot/DeepSeek no disponibles, 4-dic. El intento de crítica de Codex
salió con «You've hit your usage limit» (`critica-codex.txt`). Para que la base sea `cc62eed`, el
arquitecto sella con el worktree desprendido en `cc62eed` (árbol limpio) y vuelve a la rama justo después. No se edita
`base.txt`.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Datos de cliente: no

Solo hay datos sintéticos (`tests/Fixtures`, `Storage::fake('evidencia')`, textos inventados).

## Diagnóstico (lo que el revisor tiene que juzgar)

1. **Tarea 1 (`e088ade`), seguridad.** `src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php:89-91`:
   si quien pide es el titular (`! SolicitudResource::exigeAcreditacion(...)`), la recepción descarta toda ruta de
   acreditación que traiga el estado del formulario y pasa `null` al módulo. Antes, una ruta inyectada con forma válida y
   archivo existente llegaba a la fila del titular, y una supresión posterior podía borrarla. Test:
   «si actúa el titular, una ruta en el estado no llega a la fila…» en `tests/PanelArcopTest.php`, más una entrada en
   el `CHANGELOG.md`.
2. **Tarea 2 (`1935fef`), solo pruebas.** En `tests/PanelArcopTest.php`:
   - el corte: `supresionesQueNoAplican()`, un doble parcial de `Supresiones` construido con las dependencias reales
     que prohíbe `aplicar()`, en los tres tests «suprimir se detiene si…»;
   - el avance: un maestro que cuenta `llamadas === 1`, `estaResuelta()` y el documento borrado;
   - las cuatro columnas de `yaLaUsaOtraFila()`, en un dataset;
   - el `delete() === false`: log sin la ruta, aviso correcto, estado limpio.
3. **Fuera de este repo:** la retención y la bitácora de `hefesto/laravel-shared` ante una ruta contaminada tienen su
   propio plan. Es compuerta de merge de #21 (decisión de dev-8e).

## Patrones de diseño (Refactoring Guru)

No aplica: este slug no agrega código. En la Tarea 2, el doble parcial es un test double de Mockery, no un patrón de
Refactoring Guru.

## Tarea 1 — Verde de no regresión: si actúa el titular, ninguna ruta del estado llega al módulo (`e088ade`)

Evidencia ya registrada en el r3 (`.superpowers/minimax/arcop-acreditacion-path-r3/verificacion.txt`):

- rojo antes del código: `Failed asserting that 'acreditaciones/huerfano.pdf' is null.` → `1 failed (1 assertions)`, exit 1;
- verde: `Tests: 6 passed (34 assertions)`, exit 0;
- PHPStan sobre `CreateSolicitud.php`: `[OK] No errors`, exit 0.

Verde de no regresión sobre la cabeza `1935fef` (lo corre el arquitecto, sin constructor):

`bash $S/verificar.sh arcop-acreditacion-path-evidencia 1 'vendor/bin/pest tests/PanelArcopTest.php --filter="si actúa el titular, una ruta en el estado no llega a la fila|un rechazo del módulo no borra un archivo|el paso al módulo rechaza una ruta que no sirve|tampoco acepta una ruta inyectada dentro del directorio" --fail-on-incomplete --fail-on-skipped'`
→ `Tests: 6 passed`, exit 0.

## Tarea 2 — Verde de no regresión: el corte, el avance, las cuatro columnas y el borrado fallido (`1935fef`)

Evidencia ya registrada en el r4 (`.superpowers/minimax/arcop-acreditacion-path-r4/verificacion.txt`):

- rojo por mutación (`if ($sospechosas !== []) {` → `if (false) {`, restaurado con `trap`): `3 failed (17 assertions)`,
  exit 2, sin `but no expectations were specified`;
- verdes: `Tests: 9 passed (67 assertions)` en el filtro y `Tests: 59 passed (220 assertions)` en el archivo.

Verde de no regresión sobre la cabeza:

`bash $S/verificar.sh arcop-acreditacion-path-evidencia 2 'vendor/bin/pest tests/PanelArcopTest.php --fail-on-incomplete --fail-on-skipped'`
→ todo verde, sin `(0 assertions)`.

## Verificación final

- `bash $S/verificar.sh arcop-acreditacion-path-evidencia final 'vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` → `[OK] No errors`.
- `bash $S/verificar.sh arcop-acreditacion-path-evidencia final 'vendor/bin/pint --test src/Filament/Privacidad tests/PanelArcopTest.php'` → 0.
- `bash $S/verificar.sh arcop-acreditacion-path-evidencia final 'git diff --quiet HEAD && test "$(git rev-parse --short=7 HEAD)" = 1935fef'` → 0: el árbol está limpio y la cabeza es la revisada.

**Después de la revisión** (lo hace el arquitecto, por orden de dev-8e): el merge de `develop`, resolviendo
`CHANGELOG.md` con los dos lados, y el push. Después, el final estricto sobre la cabeza nueva:
`gh pr checks 21`, con «Pint + PHPStan + Pest» y «Bancos de navegador» en `pass` por nombre, `headRefOid = HEAD` e
`isCrossRepository = false`. El merge de #21 sigue esperando el plan de shared y los workflows con
`--fail-on-incomplete`.

## Criterios de aceptación

- `revisar` con Claude: APROBADO, provisional por zona sensible. Lo confirma Brain.
- Las verificaciones de este slug salen 0 y ningún bloque dice `(0 assertions)`.

## Fuera de alcance

- Cualquier cambio de código o de tests: este slug no construye.
- `.github/` (lo lleva el carril del workflow) y `hefesto-laravel-shared` (su propio plan).

PLAN_LISTO
