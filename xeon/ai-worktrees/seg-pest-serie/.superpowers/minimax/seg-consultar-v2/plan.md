# seg-consultar-v2 — con RUT y código a la vez, manda el código (el autocompletado ya no bloquea)

Worktree `/home/cesar/ai-worktrees/seg-consultar`, rama `bugfix/consultar-rut-vacio` (base = HEAD actual, `d802c71f` + este plan). Sin push. Reemplaza al plan `seg-consultar`, cuya ronda probó que la hipótesis del carácter invisible **no** se sostiene: los 10 valores invisibles ya cuentan como vacíos (ver `.superpowers/minimax/seg-consultar/reporte.md`).

## Diagnóstico (con evidencia)

- **`dontFlash`:** `bootstrap/app.php:494-506` le aplica `CamposPersonales::FUERA_DE_LA_SESION = ['rut', 'correo', 'comentario', 'codigo']` (`app/Support/Vecino/CamposPersonales.php:26`), así que **ni el RUT ni el código se repintan nunca** tras un error de validación. Es una decisión de privacidad documentada como «costo aceptado» y **no se cambia**.
- **Lo que vio César:** la captura muestra el RUT vacío después del error, y eso no prueba que estuviera vacío al enviar. Lo que sí prueba el error es que el servidor recibió **los dos** campos con contenido: `prohibits` solo falla así (`ValidatesAttributes::validateProhibits`). Lo compatible es que el navegador autocompletó el RUT (Chrome ignora `autocomplete="off"` en campos que reconoce). El vecino ve un RUT vacío y un mensaje que dice que escribió los dos. Es una trampa sin salida visible.
- **El código del aviso ya resuelve el caso:** `ConsultaDeFolioController::buscarAviso()` (`app/Http/Controllers/ConsultaDeFolioController.php:146-156`) **ya prefiere el código** cuando viene, con `BuscadorDeAviso::buscarConCodigo`: tiempo constante, señuelo, respuesta uniforme. El código es la credencial fuerte, porque no se adivina; un RUT de más no debilita nada.
- **Arreglo mínimo:** quitar `prohibits` de `AgregarDatoDelVecinoRequest::reglasDeCredencial()` (`app/Http/Requests/AgregarDatoDelVecinoRequest.php:58-59`) y sus mensajes (`:71-72`). Sigue exigiéndose al menos uno (`required_without`). Con los dos, manda el código. No cambia qué datos se piden, ni textos visibles, ni throttle.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: se quita una regla de validación y la precedencia ya existe.

## Tarea 1 — Los dos campos ya no se rechazan; manda el código

**Antes de nada:** borrar el test sin commitear `tests/Feature/Publico/ConsultaConCredencialSucioTest.php` de la ronda anterior. Sus aserciones de «solo uno» y de repintar el código contradicen este plan. Reescribirlo como abajo.

1. **Tests primero (rojo)**, en `tests/Feature/Publico/ConsultaConCredencialSucioTest.php` (nuevo). Para crear avisos, reutilizar las factories y helpers que usan los tests existentes de la consulta y del código (`grep -rln "buscarConCodigo\|consulta.folio\|CodigoDeConsulta" tests`).
   - **(c1) El caso de César:** folio de un aviso de emergencia + su código válido + `rut` = un RUT válido **de otra persona** (lo que pondría el autocompletado). POST a `route('consulta.folio')` → 200 con el resultado del aviso encontrado, sin errores de sesión.
   - **(c2)** Folio + código **inválido** + RUT **correcto** del titular de una denuncia → el mismo resultado uniforme de «no encontrado» que da hoy un código inválido. Manda el código; no hay caída al RUT, para que no aparezca un oráculo nuevo. La vista de «no encontrado» tiene que ser idéntica a la de un código inválido sin RUT; compararla con esa respuesta.
   - **(c3) Lo que no cambia:** solo RUT correcto → encuentra; solo código correcto → encuentra; ninguno de los dos (o los dos vacíos) → error «Escribe tu RUT o, si tu aviso fue una emergencia, tu código de consulta.».
   - **(c4) Invisibles como vacíos (regresión):** `rut` = `''`, `'   '`, `"\u{00A0}"` y `"\u{2060}"` con código válido → encuentra. Estos pasan desde antes; quedan como regresión.
   - **(c5) Lo mismo en `POST /consultar/dato`** (`agregarDato`), con un `dato` válido: c1 agrega el dato y c2 da la respuesta uniforme de fallo.
   - **(c6)** Ninguna respuesta de los casos anteriores contiene la cadena «Escribe solo uno».

   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consultar-v2 1 --rojo '~/bin/carga-segura seg-consultar-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consultar tests/Feature/Publico/ConsultaConCredencialSucioTest.php'`. Deben fallar c1, c5 (c1) y c6.

2. **Implementación:**
   - `AgregarDatoDelVecinoRequest.php:58-59`: quitar `'prohibits:codigo'` y `'prohibits:rut'`. `:71-72`: quitar los dos mensajes `*.prohibits`.
   - Actualizar el docblock de `buscarAviso()` (`ConsultaDeFolioController.php:136-145`, «nunca los dos ni ninguno»): con los dos, manda el código, y explicar por qué (el autocompletado del navegador y que el RUT no se repinta).
   - Nada más. **No** tocar `dontFlash` / `CamposPersonales`, la vista, `BuscadorDeAviso`, el throttle ni las rutas.

3. Si algún test **existente** afirma el rechazo «Escribe solo uno», buscarlo con `grep -rln "solo uno\|prohibits" tests`. Cambiar solo esa aserción al comportamiento nuevo y anotarlo en `reporte.md`.

Verificación (verde):
- El Pest de arriba sin `--rojo`, junto con los tests existentes de consulta y código: `… seg-test.sh /home/cesar/ai-worktrees/seg-consultar tests/Feature/Publico/ConsultaConCredencialSucioTest.php <archivos que devuelve grep -rln "consulta.folio\|buscarConCodigo\|consulta.dato" tests>`.
- `verificar.sh seg-consultar-v2 1 'git diff --exit-code d802c71f -- routes app/Support bootstrap resources/views'`

Commit: `fix(consulta): con RUT y código a la vez manda el código; el RUT autocompletado ya no deja al vecino sin salida`.

## Tarea 2 — Registro de cambios

`CHANGELOG.md`, «Sin publicar → Corregido»: «/consultar ya no rechaza con "Escribe solo uno" cuando el navegador autocompleta el RUT: si llegan el RUT y el código, se usa el código».

Verificación: `verificar.sh seg-consultar-v2 2 '~/bin/carga-segura seg-consultar-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consultar tests/Feature/DocumentacionAlDiaTest.php'`

Commit: `docs(changelog): /consultar con RUT autocompletado`.

## Verificación final

- `verificar.sh seg-consultar-v2 final '<el Pest de la Tarea 1>'`
- `verificar.sh seg-consultar-v2 final '~/bin/carga-segura seg-consultar-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-consultar-v2 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No subir `CARGA_MAX_TRABAJOS`. No correr la suite completa. Comandos en primer plano.

## Fuera de alcance

Repintar el código tras un error (decisión de privacidad vigente), `dontFlash`, el rediseño «solo código o enlace», textos, estilos, push, PR, merge y despliegue.

## Crítica del plan

Hotfix acotado con evidencia de la ronda anterior; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
