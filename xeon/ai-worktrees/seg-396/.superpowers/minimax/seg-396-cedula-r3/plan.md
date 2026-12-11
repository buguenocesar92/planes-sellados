# Plan: #396 ronda 3 (misma especificación que la ronda 2): la cédula no queda en ningún destino, aislamiento por sistema y limpieza fail-closed

## Datos de cliente: no

## Objetivo
La revisión de Codex del PR #396 (bugfix/evidencia-cedula-sin-hash, puesto al día con develop en dd8ea0b5) dio CAMBIOS con 4 hallazgos altos. Este plan los cierra. Es zona sensible: privacidad, Ley 21.719. Construye Codex y revisa Opus, porque agy está vetado y Copilot es de la misma casa que Codex.

## Diagnóstico (archivo:línea, en dd8ea0b5)
1. **Aislamiento entre sistemas.** `privacidad_solicitudes` la comparten todos los sistemas del ecosistema (`app/Filament/Widgets/SolicitudesArcopPorVencerWidget.php:17-21`). Sin embargo, `ComprobacionDeEvidenciaDeCedula::medir` (`app/Privacidad/ComprobacionDeEvidenciaDeCedula.php:36-45`) y `MinimizadorDeEvidenciaDeCedula::minimizar` (`app/Privacidad/MinimizadorDeEvidenciaDeCedula.php:25-44`) recorren todas las filas, sin filtrar por `sistema`. La migración `database/migrations/2026_11_30_120000_minimizar_evidencia_de_cedula_presencial.php` podría reescribir solicitudes de otro sistema y registrarlas bajo el actual.
2. **El número de cédula queda en la bitácora.** `app/Filament/Pages/AcreditarEdadArcop.php:114-120` pide el texto libre «Documento con que se acreditó» (placeholder «Cédula de identidad N.º …»). `:162-165` lo guarda entero en `privacidad_bitacora`, que es append-only, se conserva años y no se puede corregir. `tests/Feature/AcreditarEdadArcopTest.php:66-86` manda un RUN y solo comprueba que la fecha no se guarde.
3. **Limpieza incompleta y fail-open.**
   - `MinimizadorDeEvidenciaDeCedula.php:29-32` solo limpia `run_hash` cuando `metodo === 'cedula_presencial'`, y `tests/Feature/Privacidad/ComprobacionDeEvidenciaDeCedulaTest.php:193-203` acepta hashes en otros métodos.
   - Un JSON inválido en `verificacion_identidad`, o una evidencia con claves `run`, `rut`, `documento` o `numero_documento`, no aborta (`ComprobacionDeEvidenciaDeCedula.php:59-70`).
4. **Cobertura.** Los tests buscan sobre todo el SHA-256 y no el RUN en claro en cada destino. Tampoco cubren el filtro por sistema, la evidencia malformada, las claves alternativas ni la bitácora de `AcreditarEdadArcop`.
5. **Alcance colado.** El PR trae 4 commits de `e2e/android` (b8d91324, 3d6cf1bf, b17627fe, dbe04fac) que no son de privacidad y chocan con #417. Están respaldados en la rama `bugfix/claude-e2e-android-de-396-20261204` (copia de la rama original) y salen de este PR.

## Patrones de diseño (Refactoring Guru)
No amerita un patrón GoF. Se agrega un detector puro de datos de cédula en un arreglo, `ContieneDatoDeCedula::en(array): bool`, que se reusa en la medición, la minimización y los tests: es Extract Method/Class. La lista de tipos de documento es un enum de PHP, que es un tipo y no un patrón.

## Tarea 1 — Sacar del PR lo que no es privacidad
`git checkout origin/develop -- e2e/android` y commit «#396: los cambios de e2e/android salen de este PR (respaldados en bugfix/claude-e2e-android-de-396-20261204)».
Verificación: `bash -c 'test -z "$(git diff --name-only origin/develop -- e2e/android)"'`

## Tarea 2 — Aislamiento por sistema y limpieza fail-closed
1. `ComprobacionDeEvidenciaDeCedula::medir` y `MinimizadorDeEvidenciaDeCedula::minimizar` filtran por el sistema actual, con la misma columna y el mismo valor que usa `SolicitudResource::getEloquentQuery()` de laravel-muni-ui. Léelo en `vendor/` y cítalo en un comentario. Las filas de otros sistemas no se cuentan, no se descifran y no se escriben.
2. Nueva clase pura `app/Privacidad/ContieneDatoDeCedula.php`, con `en(array $evidencia): bool`. Devuelve true si alguna clave, a cualquier profundidad, es `run_hash`, `run`, `rut`, `documento`, `numero_documento` o `cedula`, o si algún valor string tiene forma de RUN (`/\b\d{1,2}\.?\d{3}\.?\d{3}-?[\dkK]\b/`).
3. La minimización limpia cualquier evidencia que cumpla `ContieneDatoDeCedula::en`, sin importar el `metodo`. Conserva solo `coincide_con_documento_registrado` y `funcionario_id`, como hoy.
4. La medición pasa a ser fail-closed. `verificacion_identidad` con JSON inválido, o que tras descifrar no sea arreglo ni null, cuenta como `malformadas`, un campo nuevo de `MedicionDeEvidenciaDeCedula`. La migración y el comando abortan con `MinimizacionDeCedulaAbortada` si `malformadas > 0`, con un mensaje que da SOLO el conteo, nunca ids ni contenido.

Tests, en `tests/Feature/Privacidad/`:
- Dos solicitudes con `run_hash`, una del sistema actual y otra de `'otro-sistema'`: la minimización limpia solo la propia, y la de otro sistema queda byte a byte igual.
- Una evidencia con `metodo = 'clave_unica'` y `run_hash`: se limpia.
- Las claves `run`, `rut`, `documento` y un RUN en un valor anidado: se limpian.
- Un JSON inválido cifrado: la medición cuenta `malformadas = 1` y la migración aborta, sin escribir nada.
- Cambiar `ComprobacionDeEvidenciaDeCedulaTest.php:193-203` para que exija 0 hashes en cualquier método. Es la única aserción que se cambia.
- Tests unitarios de `ContieneDatoDeCedula`, positivos y negativos: «12.345.678-5», «12345678-5», «123456785», una fecha, un teléfono.

Verificación local (literal): `bash -c 'for f in $(git diff --name-only HEAD~1 -- app tests database | grep "\.php$"); do php -l "$f" || exit 1; done'`. Pest corre en GitHub: ver «Cómo verificar».

## Tarea 3 — La acreditación no guarda el número de documento
1. En `AcreditarEdadArcop`, cambiar el `TextInput` `documento_acreditacion` por un `Select` `tipo_documento_acreditacion`. Las opciones salen de un enum nuevo, `App\Privacidad\TipoDeDocumentoDeAcreditacion`: `cedula_identidad` (Cédula de identidad), `pasaporte` (Pasaporte), `certificado_nacimiento` (Certificado de nacimiento) y `otro` (Otro documento oficial). Es obligatorio y nativo, siguiendo `FechasDelPanelSonNativasTest` si aplica a los selects. El helperText dice: «Se registra qué tipo de documento se tuvo a la vista, nunca su número.».
2. La bitácora registra `['tipo_documento' => <valor del enum>, 'corrige_una_acreditada' => $corrige]`. Comentario con el porqué: la bitácora es append-only y se conserva años, y un número de documento ahí es un dato personal que no se puede borrar.
3. Tests en `tests/Feature/AcreditarEdadArcopTest.php`:
   - La entrada `persona.edad_acreditada` trae `tipo_documento` y NO contiene, en todo su `contexto` serializado, el RUN de la persona ni ningún string que cumpla `ContieneDatoDeCedula`.
   - Un valor fuera del enum da un error de validación.
   - Ajustar SOLO las aserciones que hoy leen `documento`.
4. Entradas históricas: la bitácora no se puede reescribir (trigger de inmutabilidad). Agregar al comando `ComprobarEvidenciaDeCedula` un conteo de entradas `persona.edad_acreditada` cuyo `documento` cumple `ContieneDatoDeCedula`, que imprima SOLO el número. Qué hacer con ellas lo decide César; queda en el informe.

Verificación local (literal): `bash -c 'for f in $(git diff --name-only HEAD~1 -- app tests database | grep "\.php$"); do php -l "$f" || exit 1; done'`. Pest corre en GitHub: ver «Cómo verificar».

## Cómo verificar
El constructor no tiene `vendor/` ni Docker. Los comandos locales son:
- `php -l` sobre cada archivo tocado;
- `bash -c 'test -z "$(git diff --name-only origin/develop -- e2e/android)"'`.

Pest corre en GitHub, en el CI del PR #396, después de que el arquitecto publique la rama.
- El constructor hace dos commits por tarea:
  - primero solo los tests;
  - después la implementación.
- El arquitecto puede comprobar el rojo empujando el commit de los tests a una rama aparte. Esa comprobación no es del constructor.

## Fuera de alcance
- Borrar o reescribir las entradas históricas de la bitácora con números de documento (las decide César).
- Los cambios de `e2e/android` respaldados, que van en su propio PR después de #417.

## Reglas para el constructor
- Sin Docker y sin `CARGA_MAX_TRABAJOS`. No editar `verificacion.txt` a mano ni la skill. No leer `.env`.
- Commit por tarea con `git -c core.fsmonitor=false commit --only -m "…" -- <rutas>`, en español y sin atribución a IA. Sin push (lo hace el arquitecto).
- No relajar ni borrar ninguna aserción salvo las dos que este plan nombra.

## Sellado sin nueva crítica
Este plan responde a una revisión adversarial ya hecha (Codex, 4 hallazgos altos). Se sella con `ARQ_CRITICA_PLAN=0`, porque el ahorro de Opus lo pidió César el 4-dic. La revisión de la construcción la hace Opus, que es otra casa distinta de Codex.

## Por qué hay ronda 3
La especificación es la misma de la ronda 2. Está construida en `bugfix/claude-396-al-dia-20261204`, hasta c6e183d0:
- Tareas 1 a 3;
- el ajuste de `is_array` que pidió PHPStan;
- la expectativa de m4, que pasa a 3 porque la limpieza fail-closed cubre cualquier método.
La evidencia de la ronda 2 quedó envenenada: un comando `ci-github.sh … --sha dd89ef51…` con el sha fijo quedó en rojo para siempre (aviso de jwt-library, ya corregido en #420). Esa ronda no se puede volver verde, porque `verificacion.txt` solo admite anexar. Esta ronda no agrega código: registra la evidencia con un comando que no depende del sha, y pide la revisión completa del diff desde la base de la ronda 2.

Verificación final, literal:
- `bash -c 'H=$(git rev-parse HEAD); test "$(GH_TOKEN=$(gh auth token --user muni-graneros) gh pr view 396 -R Graneros-Municipalidad/seguridad-graneros --json headRefOid -q .headRefOid)" = "$H" && GH_TOKEN=$(gh auth token --user muni-graneros) bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Graneros-Municipalidad/seguridad-graneros --sha "$H"'`
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`

PLAN_LISTO
