# seg-run-hash — la acreditación presencial deja de guardar un hash reversible del RUN

Worktree `/home/cesar/ai-worktrees/seg-run-hash`, rama `bugfix/evidencia-cedula-sin-hash` desde `origin/develop` @ `4186de02` (ya incluye #390). Sin push (lo hace el arquitecto). Zona sensible: datos personales (Ley 21.719).

## Diagnóstico

- `app/Privacidad/VerificacionPresencialCedula.php:48-51` devuelve como evidencia `run_hash = hash('sha256', RutHelper::normalize($run))` y `funcionario_id`. Hay unos 30 millones de RUN posibles, así que un sha256 sin sal se revierte por fuerza bruta en minutos: es el RUN, pseudonimizado de forma inútil. Lo encontró inventario-graneros (dev-28) en el mismo verificador.
- **Dónde queda:** `Muni\Shared\Privacidad\Solicitudes::registrar()` (`vendor/muni-graneros/laravel-muni-shared/src/Privacidad/Solicitudes.php:95-107`) escribe `verificacion_identidad = ['metodo' => …, 'evidencia' => $verificacion->evidencia]` en **`privacidad_solicitudes`**. **No** va a `privacidad_bitacora`, que solo recibe `solicitud_id` y `tipo` (`:115-118`).
- **Cómo se guarda:** `verificacion_identidad` va cifrada en reposo (`Modelos/Solicitud.php:68`, `CifradoCast::class.':array'`). Los `update()` masivos no pasan por el cast (`:62-64`), así que la limpieza va por Eloquent, fila por fila.
- **Inmutabilidad:** `privacidad_solicitudes` **no** está entre las tablas que protegen los triggers (`InmutabilidadEnBaseDeDatos::MENSAJES`: solo `privacidad_textos` y `privacidad_bitacora`). La limpieza **no** desprotege nada. La bitácora es append-only y solo recibe una entrada **nueva** con el motivo.
- **La regla de inventario:** guarda una evidencia mínima, `coincide_con_documento_registrado` + funcionario. El RUN se deduce del titular, así que no hace falta guardarlo.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: cambia el contenido de la evidencia de un Strategy que ya existe (`VerificadorIdentidad`) y agrega una migración de datos.

## Tarea 1 — Evidencia mínima desde ahora

Archivos: `app/Privacidad/VerificacionPresencialCedula.php`. Test nuevo: `tests/Feature/Privacidad/VerificacionPresencialCedulaTest.php`.

1. **Tests primero (rojo):**
   - **(v1)** Con una `Persona` (factory) con `nro_documento` RUN válido y `credencial` = ese RUN (con o sin puntos y guión), `verificar()` da `verificado = true`, `metodo = 'cedula_presencial'` y evidencia **exactamente** `['coincide_con_documento_registrado' => true, 'funcionario_id' => <id del contexto>]`, sin otras claves.
   - **(v2)** Ninguna clave ni valor de la evidencia contiene el RUN, su forma normalizada, ni `hash('sha256', normalizado)`, ni ningún hex de 64 caracteres. Se recorre `json_encode($evidencia)`.
   - **(v3)** Los tres rechazos de hoy siguen iguales: sin titular o RUN, RUN inválido, RUN de otra persona. Mismo `metodo` y mismo motivo.
   - **(v4) Extremo a extremo:** registrar una solicitud con `app(Solicitudes::class)->registrar($persona, TipoDeSolicitud::Acceso, 'x', $resultado)`, con `$resultado` de `verificar()`, como hace `tests/Feature/CeseDeTratamientoTest.php:84-92`. Al releer la `Solicitud` (`fresh()`), `verificacion_identidad['evidencia']` es la evidencia mínima, y ni la fila cruda de `privacidad_solicitudes` ni ninguna fila de `privacidad_bitacora` contiene el hash del RUN.

   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-run-hash 1 --rojo '~/bin/carga-segura seg-runhash-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-run-hash tests/Feature/Privacidad/VerificacionPresencialCedulaTest.php'`

2. **Implementación mínima:** en `:46-51`, reemplazar el comentario y la evidencia por `['coincide_con_documento_registrado' => true, 'funcionario_id' => $contexto['funcionario_id'] ?? null]`. El comentario nuevo explica por qué no hay hash: espacio de RUN pequeño y el titular ya lo identifica. La comparación y los rechazos no cambian.

Verificación (verde): el mismo Pest sin `--rojo`, más `tests/Feature/CeseDeTratamientoTest.php`. Para cualquier otro test que hoy afirme `run_hash`, búscalo con `grep -rln run_hash tests`: ajusta **solo** esa aserción a la evidencia mínima y anótalo en `reporte.md`.

Commit: `fix(privacidad): la acreditación presencial guarda solo que el RUN coincide, no un hash reversible`.

## Tarea 2 — Migración que limpia lo ya guardado

Archivo nuevo: `database/migrations/2026_11_30_120000_minimizar_evidencia_de_cedula_presencial.php`. Test nuevo: `tests/Feature/Privacidad/MinimizarEvidenciaDeCedulaTest.php`. Cargar la migración con `require database_path('migrations/…')`, como `tests/Feature/IndicesDeRutasAvisosYBitacoraTest.php:39`.

1. **Tests primero (rojo, la migración aún no existe):**
   - **(m1)** Crear dos solicitudes:
     - (a) una con `metodo = 'cedula_presencial'` y evidencia vieja `['run_hash' => <64 hex>, 'funcionario_id' => 7]`;
     - (b) una con `metodo = 'presencial'` y evidencia `['documento' => 'cédula a la vista']`.

     Las dos se crean por `Solicitudes::registrar()` con un `ResultadoVerificacion` armado a mano. Tras `up()`:
     - (a) queda en `['coincide_con_documento_registrado' => true, 'funcionario_id' => 7]`;
     - (b) no cambia, byte por byte en la columna cruda;
     - el `metodo` de las dos no cambia.
   - **(m2)** Una solicitud ya anonimizada (evidencia `[]`) o sin `run_hash` no cambia.
   - **(m3) Idempotente:** un segundo `up()` no cambia nada y no agrega otra entrada a la bitácora.
   - **(m4) Bitácora:** `up()` agrega exactamente **una** fila nueva a `privacidad_bitacora`, con `evento = 'privacidad.evidencia_minimizada'` y en `datos` solo esto: `solicitudes` = cantidad de solicitudes limpiadas (entero), `motivo` = «minimización (Ley 21.719): el hash del RUN es reversible por fuerza bruta», `autorizado_por` = «César, 30-nov-2026». Sin RUN, ids de titular ni hashes. Usar `app(RegistroDeEvidencia::class)->registrar(...)`, como `app/Filament/Pages/AcreditarEdadArcop.php:162`, sin titular si la firma lo permite. Si exige titular, detenerse y anotarlo en `reporte.md`. Sin solicitudes que limpiar, no se agrega fila.
   - **(m5) La protección sigue activa:** después de `up()`, un `DB::table('privacidad_bitacora')->where('id', <la fila nueva>)->update(['evento' => 'x'])` lanza la excepción del trigger. En MariaDB, que es lo que corre `seg-test.sh`, el test debe fallar si no lanza. La migración no llama a `InmutabilidadEnBaseDeDatos::desproteger/proteger`; comprobarlo con `expect(file_get_contents(<migración>))->not->toContain('desproteger')`.
   - **(m6) Rollback seguro:** `down()` no lanza y no restaura el hash; la fila (a) sigue mínima. La migración lleva un docblock que dice que es **irreversible a propósito**: el hash no se puede ni se debe reconstruir, y `down()` es un no-op para no bloquear un rollback de despliegue.

   Rojo: `verificar.sh seg-run-hash 2 --rojo '~/bin/carga-segura seg-runhash-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-run-hash tests/Feature/Privacidad/MinimizarEvidenciaDeCedulaTest.php'`

2. **Implementación:** la migración recorre `Muni\Shared\Privacidad\Modelos\Solicitud::query()->chunkById(200, …)` dentro de `DB::transaction()`. Por cada fila, lee `verificacion_identidad` (descifrada por el cast) y actúa solo si `metodo === 'cedula_presencial'` y la evidencia tiene la clave `run_hash`. En ese caso reemplaza la evidencia por la mínima, conserva `funcionario_id` y guarda con `save()`, para que el cast vuelva a cifrar. Al final, si limpió más de cero, registra la entrada de bitácora (m4).
   - Si `Solicitud` tiene un guardia `updating` u otro bloqueo que impida guardar, **no** saltarlo con el query builder: detenerse y anotarlo en `reporte.md`.
   - No tocar `vendor/`, `privacidad_bitacora` (salvo la fila nueva), los triggers ni otras columnas.

Verificación (verde):
- El Pest de las dos tareas sin `--rojo`, más `tests/Feature/CeseDeTratamientoTest.php`.
- `verificar.sh seg-run-hash 2 'git diff --exit-code 4186de02 -- vendor composer.json composer.lock app/Filament config routes'`

Commit: `fix(privacidad): migración que quita el hash del RUN de las solicitudes ya registradas (irreversible a propósito)`.

## Tarea 3 — Registro de cambios

`CHANGELOG.md`, «Sin publicar → Seguridad»: una línea que dice que la acreditación presencial ya no guarda un hash reversible del RUN, y que la migración limpia las solicitudes existentes y deja constancia en la bitácora.

Verificación: `verificar.sh seg-run-hash 3 'grep -q "hash" CHANGELOG.md && ~/bin/carga-segura seg-runhash-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-run-hash tests/Feature/DocumentacionAlDiaTest.php'`

Commit: `docs(changelog): evidencia mínima de la acreditación presencial`.

## Verificación final

- `verificar.sh seg-run-hash final '~/bin/carga-segura seg-runhash-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-run-hash tests/Feature/Privacidad tests/Feature/CeseDeTratamientoTest.php tests/Feature/DocumentacionAlDiaTest.php'`
- `verificar.sh seg-run-hash final '~/bin/carga-segura seg-runhash-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-run-hash final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

Sin vendor: `~/bin/carga-segura seg-runhash-composer -- composer install --no-interaction --prefer-dist` (no copiar vendor de otro worktree). No subir `CARGA_MAX_TRABAJOS`. No correr la suite completa (la corre el CI). Comandos en primer plano.

## Fuera de alcance

El paquete `laravel-muni-shared` (el helper «redactar evidencia» queda como propuesta aparte), los triggers de inmutabilidad, otros verificadores, discapacidad u otros sistemas, push, PR y merge.

## Crítica del plan

Carril de datos personales con decisión ya tomada por César (vía dev-ec, 30-nov); se sella con ARQ_CRITICA_PLAN=0 y la revisión de código pasa por dos casas.

PLAN_LISTO
