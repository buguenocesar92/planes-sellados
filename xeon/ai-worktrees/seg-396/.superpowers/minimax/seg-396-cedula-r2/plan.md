# Plan: #396Privacy — el dato de cédula no queda en ningún destino, y el carril es fail-closed de verdad

## Datos de cliente: no

## Objetivo
Este carril nació con un plan que se perdió (`anexo-plan-recuperado-r2.md` lo conserva íntegro, byte a byte, tal como estaba en el commit `8cf11cb1`). La ronda 2 de ese plan se construyó y se fusionó (PR #396, `c6e183d0`), pero su evidencia quedó envenenada y el carril nunca se cerró.

Al reconstruirlo aparecen dos cosas: la ronda 4 (código en `830a50ce`/`99434268`, ya en esta rama) tapó los dos defectos que Opus encontró, y el crítico de plan (Antigravity directo, `anexo-critica-antigravity.md`) encontró nueve objeciones más: cuatro son las que ya arregla la ronda 4, y las otras cinco son fall-open reales que este plan cierra.

Es zona sensible: privacidad y Ley 21.719. Nada de este plan publica: el push, el PR y el merge los hace el arquitecto.

## Diagnóstico (archivo:línea, en `830a50ce`)
1. **Sin sistema configurado, todo sale en verde sin limpiar nada.** `privacidad.sistema` viene de `env('PRIVACIDAD_SISTEMA')` y no tiene valor por defecto (`vendor/muni-graneros/laravel-muni-shared/config/privacidad.php:20`). Con la variable vacía, `(string) config('privacidad.sistema')` es `''`: el filtro `where('sistema', '')` (`app/Privacidad/ComprobacionDeEvidenciaDeCedula.php:41`, `app/Privacidad/MinimizadorDeEvidenciaDeCedula.php:29`, `app/Console/Commands/ComprobarEvidenciaDeCedula.php:44`) no encuentra ninguna fila, la migración irreversible se marca aplicada sin limpiar y `previa`/`posterior`/`historicas` salen con código 0. Un runbook que dice "verde" cuando no miró nada.
2. **La evidencia malformada se salta en silencio.** `app/Privacidad/ComprobacionDeEvidenciaDeCedula.php:67-70` solo cuenta `malformadas` cuando el JSON entero es inválido o no es arreglo. Si el JSON es válido pero `evidencia` es un escalar (`{"metodo":"presencial","evidencia":"12.345.678-5"}`), la fila no se cuenta como malformada y `:78-83` la omite: un RUN en claro pasa desapercibido. Y ni `medir()` ni `minimizar()` miran el arreglo completo: un `run` o un `rut` en la RAÍZ del JSON (fuera de `evidencia`) queda vivo. `minimizar()` reescribe solo `$verificacion['evidencia']` (`:40-43`), así que las claves de la raíz sobreviven.
3. **El detector se le escapan formas de dato de cédula.** `app/Privacidad/ContieneDatoDeCedula.php:34` compara las claves con `in_array(..., true)`: es sensible a mayúsculas (`'RUN'`, `'Rut'`, `'Run_Hash'` pasan) y no conoce `nro_documento` ni `nro_documento_norm`, que son los nombres reales de columna en `app/Models/Persona.php:35-36`. Y `:42` solo revisa `is_string($valor)`: un RUN guardado como número JSON (entero) no se ve.
4. **El mensaje de reversión esconde el motivo.** `app/Privacidad/MinimizadorDeEvidenciaDeCedula.php:85-86` aborta por `runHashOtrosMetodos > 0` o `malformadas > 0`, pero imprime `resumen()`, que no incluye ninguno de los dos contadores (solo están en `resumenCompleto()`, `app/Privacidad/MedicionDeEvidenciaDeCedula.php:38-41`). El que lee el log ve todos los contadores en cero.
5. **`historicas()` es fail-open y su firma está desactualizada.** `app/Console/Commands/ComprobarEvidenciaDeCedula.php:24` declara `{fase : previa|posterior|limpiar}` y el `handle()` (`:30-36`) acepta también `historicas`. Y `historicas()` (`:49-54`) decodifica `datos` sin mirar `json_last_error()` (un JSON roto se ignora en silencio) y solo cuenta lo que `ContieneDatoDeCedula` reconoce: el texto libre de antes guardaba números de pasaporte y de otros documentos, que no son RUN y quedaban fuera del conteo.

## Patrones de diseño (Refactoring Guru)
No amerita un patrón GoF: son guardas fail-closed y un detector más exacto, en código existente. `ContieneDatoDeCedula` sigue siendo el Extract Class de la ronda 2 (una sola fuente de verdad de "esto es un dato de cédula"); lo que cambia es que se le agregan las formas que faltaban. La lista de tipos de documento es un enum de PHP, que es un tipo y no un patrón.

## Tarea 1 — La medición ve todo dato de cédula y la evidencia no inventa una verificación
**Ya está en el carril** (esta es la ronda 4, cherry-picked a esta rama): `99434268` (tests) y `830a50ce` (implementación).
- `ComprobacionDeEvidenciaDeCedula::medir()` cuenta cualquier forma de dato de cédula, no solo la clave `run_hash` en primer nivel.
- `MinimizadorDeEvidenciaDeCedula::minimizar()` conserva el `coincide_con_documento_registrado` original si es booleano; `null` si no existe o no es booleano; `true` solo para `cedula_presencial`.

Verificación: `APP_KEY="base64:$(openssl rand -base64 32)" vendor/bin/pest tests/Feature/Privacidad/ComprobacionDeEvidenciaDeCedulaTest.php tests/Feature/Privacidad/MinimizarEvidenciaDeCedulaTest.php`

## Tarea 2 — Sin sistema configurado, la medición, la migración y el conteo histórico abortan antes de tocar nada
1. Nueva guarda fail-closed, con UN solo mensaje (sin datos): `Minimización de cédula abortada: privacidad.sistema no está configurado.`
   - `ComprobacionDeEvidenciaDeCedula::medir()`: al principio, antes de cualquier consulta.
   - `MinimizadorDeEvidenciaDeCedula::minimizar()`: al principio, antes de cualquier escritura.
   - `ComprobarEvidenciaDeCedula::historicas()`: `self::FAILURE` con el mismo mensaje, sin contar nada.
2. La guarda mira `trim((string) config('privacidad.sistema')) === ''`, no el valor crudo: un espacio es un valor sin configurar.
3. Tests en `tests/Feature/Privacidad/ComprobacionDeEvidenciaDeCedulaTest.php`:
   - «c8: sin sistema configurado, la medición aborta y no cuenta nada»: se crea primero la fila (con `sistema` ya escrito), después `config(['privacidad.sistema' => ''])`, y `medir()` lanza `MinimizacionDeCedulaAbortada` con el mensaje exacto.
   - «c8b: sin sistema configurado, la migración aborta sin escribir»: `rhcMigracion()->up()` lanza y la fila queda byte a byte igual (`rhcCruda()` antes y después) y `rhcBitacora()` es 0.
   - «k8: sin sistema configurado, el conteo histórico falla con código 1» y no imprime una cantidad.

Verificación: `APP_KEY="base64:$(openssl rand -base64 32)" vendor/bin/pest tests/Feature/Privacidad/ComprobacionDeEvidenciaDeCedulaTest.php`

## Tarea 3 — La evidencia malformada cuenta, y la raíz del JSON también se limpia
1. `medir()`: cuenta `malformadas` también cuando el JSON descifra a un arreglo con `evidencia` presente y `evidencia` NO es arreglo ni `null` (un RUN en un escalar es evidencia malformada, no evidencia sana).
2. `medir()` y `minimizar()`: la condición de "tiene dato de cédula" pasa a mirar el arreglo COMPLETO (`ContieneDatoDeCedula::en($verificacion)`), no solo `$verificacion['evidencia']`. Así un `run`, un `rut` o un `run_hash` en la raíz también cuenta y también se limpia.
3. `minimizar()`: al reescribir, la fila queda con la forma exacta que escribe el módulo (`Muni\Shared\Privacidad\Solicitudes::registrar`, `vendor/muni-graneros/laravel-muni-shared/src/Privacidad/Solicitudes.php:104-107`): `['metodo' => ..., 'evidencia' => [...]]`. Nada más sobrevive en la raíz.
4. Tests en `tests/Feature/Privacidad/ComprobacionDeEvidenciaDeCedulaTest.php` y `tests/Feature/Privacidad/MinimizarEvidenciaDeCedulaTest.php`:
   - «c9: evidencia con un escalar cuenta como malformada y aborta la migración».
   - «c10: un dato de cédula en la raíz de la verificación también cuenta» (medir antes y después de la migración).
   - «m1h: la limpieza deja la fila con la forma metodo + evidencia y borra la clave de la raíz».

Verificación: `APP_KEY="base64:$(openssl rand -base64 32)" vendor/bin/pest tests/Feature/Privacidad/ComprobacionDeEvidenciaDeCedulaTest.php tests/Feature/Privacidad/MinimizarEvidenciaDeCedulaTest.php`

## Tarea 4 — El detector no se le escapa un dato de cédula
1. `app/Privacidad/ContieneDatoDeCedula.php`: las claves se comparan en minúsculas (`mb_strtolower`), así que `'RUN'`, `'Rut'`, `'Run_Hash'` y `'Documento'` cuentan igual que sus versiones en minúscula.
2. Se agregan `nro_documento` y `nro_documento_norm` a las claves sensibles: son los nombres reales de columna en `app/Models/Persona.php:35-36`.
3. Los valores que no son string también se miran: un entero o un float se comparan como texto (un RUN guardado como número JSON se ve). Un hash SHA-256 (64 hex) en cualquier valor cuenta como dato de cédula.
4. Tests en `tests/Unit/Privacidad/ContieneDatoDeCedulaTest.php` (positivos y negativos): `'RUN'`, `'Rut'`, `'nro_documento'`, `'nro_documento_norm'`, un entero con un RUN, y un hex de 64 caracteres. Los negativos que ya existen (fecha y teléfono) siguen negativos.

Verificación: `APP_KEY="base64:$(openssl rand -base64 32)" vendor/bin/pest tests/Unit/Privacidad/ContieneDatoDeCedulaTest.php`

## Tarea 5 — El mensaje de reversión muestra el motivo
`app/Privacidad/MinimizadorDeEvidenciaDeCedula.php:86` imprime `$despues->resumen()`: pasa a `resumenCompleto()`, que incluye `run_hash_otros_metodos` y `malformadas`. Test en `tests/Feature/Privacidad/ComprobacionDeEvidenciaDeCedulaTest.php`: el guardián `exigirResultado` con `runHashOtrosMetodos > 0` y con `malformadas > 0` muestra esos dos contadores en el mensaje.

Verificación: `APP_KEY="base64:$(openssl rand -base64 32)" vendor/bin/pest tests/Feature/Privacidad/ComprobacionDeEvidenciaDeCedulaTest.php`

## Tarea 6 — `historicas()`: la firma, el JSON roto y los documentos que no son RUN
1. `app/Console/Commands/ComprobarEvidenciaDeCedula.php:24`: la firma declara las cuatro fases, `previa|posterior|limpiar|historicas`, y la descripción las nombra.
2. `historicas()`: si una entrada tiene `datos` que no es JSON válido, no se ignora en silencio: se cuenta como malformada y el comando sale con código 1, diciendo solo el conteo.
3. `historicas()`: además de lo que ya cuenta, cuenta las entradas `persona.edad_acreditada` cuyo `documento` (la clave que usaba el formulario antes de esta ronda) contiene dígitos: el texto libre guardaba números de pasaporte y de otros documentos, que no son RUN y quedaban fuera del conteo.
4. Tests en `tests/Feature/Privacidad/ComprobacionDeEvidenciaDeCedulaTest.php`:
   - «k7b: el conteo histórico también cuenta un documento que no es un RUN» (pasaporte con dígitos).
   - «k9: una entrada con datos rotos hace fallar el conteo histórico y no imprime la entrada».
   - La firma acepta `historicas`: el comando `historicas` ya se usa; ahora además `k4` cubre que una fase inválida siga dando INVALID.

Verificación: `APP_KEY="base64:$(openssl rand -base64 32)" vendor/bin/pest tests/Feature/Privacidad/ComprobacionDeEvidenciaDeCedulaTest.php`

## Tarea 7 — Los tests que prueban de verdad
1. `m1d` (`tests/Feature/Privacidad/MinimizarEvidenciaDeCedulaTest.php`): hoy mete `run`, `rut`, `documento` y el RUN anidado en UNA sola solicitud, así que pasaría aunque solo funcionara `run`. Separar cada forma en su propia solicitud y comprobar que cada una se limpia.
2. `c5` (`tests/Feature/Privacidad/ComprobacionDeEvidenciaDeCedulaTest.php`): afirma `runHashOtrosMetodos === 1` ANTES de `rhcMigracion()->up()` y 0 después, más `rhcBitacora() === 1` y la evidencia minimizada en la fila.
3. `k6`: comprueba que la salida NO contiene el JSON inválido ni el ciphertext, y no solo el id.
4. `m1e`: se parametriza con el caso que falta: un JSON válido que descifra a un escalar que no es arreglo ni `null`.
5. `m4`: además del hash, comprueba que la entrada de bitácora no contiene ninguna forma de dato de cédula (`ContieneDatoDeCedula::en($datos)` es falso).

Verificación: `APP_KEY="base64:$(openssl rand -base64 32)" vendor/bin/pest tests/Feature/Privacidad/ tests/Unit/Privacidad/ tests/Feature/AcreditarEdadArcopTest.php`

## Tarea final — La entrega entera
1. `php -l` sobre todos los PHP tocados por el carril: `for f in $(git diff --name-only 8cf11cb1..HEAD -- app tests database | grep "\.php$"); do php -l "$f" || exit 1; done`
2. Los dos escáneres, sobre el diff completo del carril (base `8cf11cb1`): `red-team-fuzzer . --base 8cf11cb1` y `universal-pattern-detector --with-semgrep . --base 8cf11cb1`.
3. La suite Pest del carril (los tres archivos de arriba).
4. El CI de GitHub del PR #396 en el HEAD de la rama, sin sha fijo: `H=$(git rev-parse HEAD); test "$(GH_TOKEN=$(gh auth token --user muni-graneros) gh pr view 396 -R Graneros-Municipalidad/seguridad-graneros --json headRefOid -q .headRefOid)" = "$H" && GH_TOKEN=$(gh auth token --user muni-graneros) bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Graneros-Municipalidad/seguridad-graneros --sha "$H"`

## Fuera de alcance
- **El regex del RUN no se endurece.** `ContieneDatoDeCedula::PATRON_RUN` (`app/Privacidad/ContieneDatoDeCedula.php:26`) es deliberadamente laxo: `/\b\d{1,2}\.?\d{3}\.?\d{3}-?[\dkK]\b/` también casa con un teléfono de 9 dígitos sin espacios (`912345678`) y con una fecha compacta (`20261204`). El crítico propuso_VALIDarlo con `Muni\Shared\RutHelper::validate()`, pero eso DEJA DE DETECTAR un RUN con el dígito verificador mal tipeado y sin guión, que es exactamente el peor caso (PII en claro). El patrón laxo no causa una fuga: causa minimización de más, que es la dirección segura de la Ley 21.719. La decisión la confirma César; queda anotada en el informe final.
- Las entradas históricas de la bitácora con números de documento: no se borran ni se reescriben (la bitácora es append-only). Qué hacer con ellas lo decide César.
- Los cambios de `e2e/android` de la ronda 2: van en su propio PR, después de #417.
- Publicar: push, PR y merge los hace el arquitecto, no el constructor.

## Reglas para el constructor
- Sin Docker, sin red, sin `CARGA_MAX_TRABAJOS`. No editar `verificacion.txt` a mano, ni el plan, ni la skill. No leer `.env`.
- Commit por tarea con `git -c core.fsmonitor=false commit --only -m "…" -- <rutas>`, en español, con el porqué, y sin atribución a IA. Sin push.
- Dos commits por tarea: primero solo los tests, después la implementación.
- No relajar ni borrar aserciones existentes salvo las que este plan nombra.
- `APP_KEY` es una clave de aplicación EFÍMERA de prueba (32 bytes al azar, la misma forma que genera `php artisan key:generate`): no es la credencial de ningún servicio y no se escribe en ningún archivo.

## Sellado
La cadena de críticos por defecto (`copilot → deepseek → opus`) no puede responder en este repo: `copilot` está vetado por procedencia (es un repo municipal y Copilot entra con la cuenta de la entidad), `deepseek` está vetado en repos municipales y además no tiene saldo, y `opus` no se llama desde una sesión MiniMax. `sellar` salió con **PLAN SIN CRÍTICA (rc=6)**, y quedó registrado en `$STATE/consultas.log`. El crítico que sí respondió fue **Antigravity directo** (`agy2`, `gemini-4-neon-high`, en sandbox de solo lectura con el repo real y su `.env` invisibles), y su veredicto está en `anexo-critica-antigravity.md`: nueve objeciones, de las cuales este plan cierra las cinco que son fall-open reales y deja las cuatro de la ronda 4 ya resueltas en la Tarea 1. Por eso se sella con `ARQ_CRITICA_PLAN=0`, con el porqué escrito acá.

PLAN_LISTO
