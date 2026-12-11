# seg-consultar — /consultar rechaza «Escribe solo uno» con el RUT vacío

Worktree `/home/cesar/ai-worktrees/seg-consultar`, rama `bugfix/consultar-rut-vacio` desde `origin/develop` @ `4186de02`. Sin push (lo hace el arquitecto). Bug de producción reportado por César el 30-nov a las 10:22, con captura `/home/cesar/Dev/screencapture-seguridad-municipalidadgraneros-cl-consultar-2026-11-30-10_22_05.png`.

## Diagnóstico

- **Lo que pasó:** en `/consultar`, folio `2026-000011` + código de consulta + RUT vacío respondió «Escribe solo uno: tu RUT o tu código de consulta». Ese mensaje sale en los dos campos, `rut.prohibits` y `codigo.prohibits`. Además, tras el error el código vuelve vacío.
- **La validación:** `ConsultaDeFolioController::consultar()` (`app/Http/Controllers/ConsultaDeFolioController.php:77-86`) valida con `AgregarDatoDelVecinoRequest::reglasDeCredencial()` (`app/Http/Requests/AgregarDatoDelVecinoRequest.php:55-61`). Las reglas son `rut: nullable|required_without:codigo|prohibits:codigo` y `codigo: nullable|required_without:rut|prohibits:rut`. `agregarDato()` usa las mismas reglas.
- **`prohibits` de Laravel** (`ValidatesAttributes::validateProhibits`) solo falla si **los dos** campos pasan `validateRequired`: no nulos, ni cadena vacía tras trim. `TrimStrings` + `ConvertEmptyStringsToNull` dejan `""` y `"  "` en `null`, así que con el RUT realmente vacío no debería fallar. Que falle implica que el RUT llegó con contenido. La página no tiene JS (`resources/views/consulta/formulario.blade.php` y `layout.blade.php` no cargan scripts), y la vista no tiene campos ocultos (solo `folio`, `rut`, `codigo`). La explicación compatible es un carácter que `TrimStrings` no quita: su regex solo cubre `\s`, `U+FEFF`, `U+200B` y `U+200E`, no `U+200C`, `U+200D`, `U+2060`, `U+00AD` ni otros de formato. Típicamente lo mete el autocompletado o el pegado.
- **El código borrado:** el `<input id="codigo">` (`formulario.blade.php:47-51`) no tiene `value="{{ old('codigo') }}"`, a diferencia de `folio` (`:25`) y `rut` (`:38`).
- **No se cambia** qué datos se piden: el rediseño a «solo código o enlace» es otra feature, aparte.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: se normaliza la entrada antes de validar, en un único punto compartido por las dos acciones.

## Tarea 1 — Reproducir y normalizar la credencial

Test nuevo: `tests/Feature/Publico/ConsultaConCredencialSucioTest.php`. Para crear un aviso ciudadano con folio, RUT y código de consulta válidos, usar los helpers y factories que ya usan los tests de la consulta: búscalos con `grep -rln "consulta.folio\|BuscadorDeAviso::buscarConCodigo\|/consultar" tests`.

1. **Tests primero (rojo).** POST a `route('consulta.folio')` con folio y código válidos de un aviso de emergencia, y `rut` igual a cada uno de estos valores (dataset):
   - el campo ausente;
   - `''`;
   - `'   '`;
   - `"\u{00A0}"` (NBSP);
   - `"\u{200C}"`;
   - `"\u{200D}"`;
   - `"\u{2060}"`;
   - `"\u{00AD}"`;
   - `"\u{200B}\u{2060}"`;
   - `"\t\u{2060} "`.

   En **todos**: respuesta 200 con la vista de resultado del aviso encontrado (la misma aserción que usa el test de consulta con código que ya existe), y **sin** errores de sesión en `rut` ni `codigo`.
   - **El espejo:** folio y RUT válidos de una denuncia, con `codigo` = cada valor del mismo dataset. Debe encontrar el aviso.
   - **Lo que sigue prohibido:** RUT y código **ambos con contenido real** siguen dando «Escribe solo uno». **Ambos vacíos o invisibles** siguen dando «Escribe tu RUT o…».
   - **El mismo dataset en `POST /consultar/dato`** (`agregarDato`), con un `dato` válido: debe agregar el dato.
   - **El código se conserva:** con RUT y código ambos con contenido (error), el HTML del formulario devuelto (seguir el redirect) trae `value="<código enviado>"` en `#codigo`. Con un código válido el valor se re-renderiza escapado; probar que `"><script>` no rompe el atributo.

   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consultar 1 --rojo '~/bin/carga-segura seg-consultar-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consultar tests/Feature/Publico/ConsultaConCredencialSucioTest.php'`

   Anota en `reporte.md` cuáles valores del dataset reproducen el error, que es la evidencia de la causa. Si **ninguno** lo reproduce, no inventes un arreglo: detente, escríbelo en `reporte.md` y deja los tests como están.

2. **Implementación.** En `AgregarDatoDelVecinoRequest` agregar `public static function normalizarCredencial(array $entrada): array`, que:
   - para `rut`: si es string, deja solo `[0-9kK]` y lo pasa a mayúscula; si queda vacío → `null`;
   - para `codigo`: si es string, deja solo `[A-Za-z0-9]` y lo pasa a mayúscula; si queda vacío → `null`. Antes de cambiar el formato que espera `BuscadorDeAviso::buscarConCodigo`, comprobar si conserva o no el guión: el placeholder es `ABCDE-FGH23`. Si el buscador necesita el guión, conservar `-` en el filtro.
   - no toca otras claves.

   Usarla en los dos caminos:
   - `prepareForValidation()` del Request: `$this->merge(self::normalizarCredencial($this->only(['rut','codigo'])))`;
   - `consultar()`: `$request->merge(AgregarDatoDelVecinoRequest::normalizarCredencial($request->only(['rut','codigo'])))` antes del `validate`.

   Las reglas y los mensajes **no** cambian.

3. **Vista:** en `formulario.blade.php:47`, agregar `value="{{ old('codigo') }}"` al `#codigo`, igual que `rut`. No cambiar textos, orden ni campos.

4. **No** tocar `BuscadorDeAviso`, el throttle de las rutas (`routes/web.php:504-523`) ni la respuesta uniforme de «no encontrado».

Verificación (verde):
- El mismo Pest sin `--rojo`, más los tests existentes de la consulta pública (`grep -rln "consulta.folio\|/consultar" tests`). Pásalos todos en un solo comando: `… seg-test.sh /home/cesar/ai-worktrees/seg-consultar tests/Feature/Publico/ConsultaConCredencialSucioTest.php <los demás>`.
- `verificar.sh seg-consultar 1 'git diff --exit-code 4186de02 -- routes app/Support app/Models'`

Commit: `fix(consulta): el RUT o el código con caracteres invisibles cuentan como vacíos; el código no se borra tras un error`.

## Tarea 2 — Registro de cambios

`CHANGELOG.md`, «Sin publicar → Corregido»: una línea sobre el falso «Escribe solo uno» en `/consultar` con el RUT vacío, y sobre que el código ya no se borra tras un error.

Verificación: `verificar.sh seg-consultar 2 '~/bin/carga-segura seg-consultar-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consultar tests/Feature/DocumentacionAlDiaTest.php'`

Commit: `docs(changelog): /consultar con el RUT vacío`.

## Verificación final

- `verificar.sh seg-consultar final '<el Pest de la Tarea 1>'`
- `verificar.sh seg-consultar final '~/bin/carga-segura seg-consultar-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-consultar final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

Sin vendor: `~/bin/carga-segura seg-consultar-composer -- composer install --no-interaction --prefer-dist`. No subir `CARGA_MAX_TRABAJOS`. No correr la suite completa. Comandos en primer plano.

## Fuera de alcance

El rediseño «solo código o enlace», cambiar qué datos se piden, textos, estilos, throttle, `BuscadorDeAviso`, push, PR, merge y despliegue.

## Crítica del plan

Hotfix de producción acotado; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
