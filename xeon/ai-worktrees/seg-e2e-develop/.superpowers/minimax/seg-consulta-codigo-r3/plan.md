# seg-consulta-codigo-r3 — el canje se cierra ante valores raros, el código no queda en claro en la sesión y tres tests prueban lo que dicen

Worktree `/home/cesar/ai-worktrees/seg-consulta-codigo`, rama `feature/consulta-por-codigo`, base = HEAD actual. Sin push. Zona sensible. Hallazgos de la segunda casa (Opus, `~/ai-worktrees/_logs/opus2-consulta-codigo.md`).

## Diagnóstico

1. **[MEDIO] El canje queda abierto con valores no textuales.** En `app/Support/Publico/CanjeDeCodigo.php:50-52` y `:72-76`, junto con `config/consulta.php`, un `CONSULTA_CANJE_CORTE` igual a `false`, `true` o `null` (o cualquier valor que no sea string, una vez leído por config) deja el canje folio+RUT abierto sin corte ni vencimiento. Un valor inválido tiene que **cerrarlo**, no abrirlo.
2. **[MEDIO] El código en claro queda en la tabla `sessions` sin cifrar.**
   - `app/Http/Controllers/DenunciaCiudadanaController.php:158` y `app/Data/Publico/DenunciaRecibidaData.php:51` guardan el código de seguimiento en la sesión para el comprobante.
   - La tabla `sessions` no va cifrada salvo que `SESSION_ENCRYPT=true`.
   - El código es la credencial completa del aviso.
3. **[BAJO] Aserciones que no prueban lo que dicen:**
   - `tests/Feature/Publico/CanjeDeCodigoTest.php:91`;
   - `tests/Feature/ConsultaDeFolioTest.php:95`;
   - `tests/Feature/Publico/ConsultaSoloConCodigoTest.php:116`, que busca texto en el código fuente del limitador en vez de revisar las llaves reales en el caché.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: son ajustes de validación, de almacenamiento en sesión y de tests.

## Tarea 1 — El canje se cierra ante cualquier valor que no sea una fecha válida

1. **Tests primero (rojo)** en `tests/Feature/Publico/CanjeDeCodigoTest.php`:
   - con `config(['consulta.canje.corte' => false])`, después `true`, después `null`, después `''` y después `'basura'`:
     - `CanjeDeCodigo::activo()` es `false`;
     - `GET /consultar` responde 200, sin 500;
     - un POST de canje con folio y RUT válidos **no** entrega código;
   - con una fecha válida reciente, el canje funciona (control).

   Para el valor por omisión del despliegue, mantener lo documentado en `docs/DESPLIEGUE.md`: el canje sin corte definido solo se acepta si el plan anterior lo dejó así **a propósito**. Leer esa sección. Si sin valor quedaba abierto «por diseño», cambiarlo a **cerrado** y anotarlo en `reporte.md` y en el CHANGELOG: es más seguro y lo pidió la revisión.
2. **Implementación:** `activo()` solo devuelve `true` con un string no vacío que se parsee como fecha (con `try`/`catch`) y con «ahora» dentro de los 90 días desde el corte. Cualquier otra cosa → `false`.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo-r3 1 [--rojo] '~/bin/carga-segura seg-concod-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/Publico/CanjeDeCodigoTest.php'`. Primero el rojo y después el verde.

Commit: `fix(consulta): el canje se cierra ante un corte que no es una fecha válida`.

## Tarea 2 — El código no queda en claro en la sesión

1. **Test primero (rojo)** en el test del comprobante (`ComprobanteConCodigoTest` u otro equivalente): tras registrar una denuncia, el valor **crudo** guardado en el almacén de sesión **no** contiene el código en claro.
   - Leerlo de `Session::all()` y además, si el driver de test es `database`, de la fila en `sessions`.
   - El comprobante sigue mostrando el código (control).
2. **Implementación:** guardar en sesión el código **cifrado** con `Crypt::encryptString` y descifrarlo al armar el comprobante. Así no depende de `SESSION_ENCRYPT`.
   - Borrarlo de la sesión apenas se muestra, con `pull` en vez de `get`, si el flujo lo permite. Comprobar que recargar el comprobante no lo rompa de forma inesperada y documentar el comportamiento.
   - No se cambia `SESSION_ENCRYPT` global.

Verificación: `verificar.sh seg-consulta-codigo-r3 2 [--rojo] '<Pest del test del comprobante y tests/Feature/Publico>'`.

Commit: `fix(consulta): el código de seguimiento viaja cifrado en la sesión del comprobante`.

## Tarea 3 — Tres tests que prueban lo que dicen

- `tests/Feature/Publico/CanjeDeCodigoTest.php:91`, `tests/Feature/ConsultaDeFolioTest.php:95` y `tests/Feature/Publico/ConsultaSoloConCodigoTest.php:116`: leer qué declara cada uno y cambiar la aserción para que lo pruebe de verdad.
  - El limitador se prueba con las llaves reales que quedan en el caché: `RateLimiter::attempts(<llave por RedDeOrigen y por HMAC del código>)` tras N intentos, o con el 429 observable. No buscando texto en el código fuente.
- Si alguna aserción nueva falla con el código actual, es un defecto real: anotarlo en `reporte.md` y corregirlo **solo** si es mínimo y está dentro de este carril.

Verificación: `verificar.sh seg-consulta-codigo-r3 3 '<Pest de esos tres archivos>'`.

Commit: `test(consulta): las aserciones de canje, consulta y límite prueban lo que declaran`.

## Verificación final

- `verificar.sh seg-consulta-codigo-r3 final '<Pest de tests/Feature/Publico, tests/Feature/ConsultaDeFolioTest.php y el test del comprobante>'`
- `verificar.sh seg-consulta-codigo-r3 final '~/bin/carga-segura seg-concod-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-consulta-codigo-r3 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. Una corrida en rojo se registra **solo** con `--rojo`.

## Fuera de alcance

`SESSION_ENCRYPT` global, `MAIL_MAILER=log` de desarrollo, códigos de 10 ya emitidos, push, PR y merge.

## Crítica del plan

Ronda acotada por hallazgos de revisión; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
