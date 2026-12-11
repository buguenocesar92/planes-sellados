## Diagnóstico

- Las siete tareas originales están implementadas en los 11 commits entre `3b25cf94` y `81d511f6`. La base de esta corrección es `5bb5be72a7cc9f33a106ca17c13431db7621253d`. Incluye integraciones posteriores que la rama del PR necesita, pero que pertenecen a otros trabajos. Las revisiones 1 y 2 compararon contra bases sin cambios que revisar. La revisión 3 identificó el diff mezclado y la ausencia del cierre de CI.
- El modelo ya aplica `CifradoCast` a `respuesta`. El comando de recifrado lee lotes de `id` y `respuesta`, pero en ambos modos escribe solo por `id`. Así puede reemplazar una respuesta que se guardó después de la lectura. `--revertir` ya usa una transacción global y valida el cifrado durante la simulación. El caso de cifrado inválido solo prueba la reversión real. [RequerimientoClarificacion.php:41](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/src/Models/RequerimientoClarificacion.php:41) · [CifrarRespuestas.php:47](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/src/Consola/CifrarRespuestas.php:47) · [CifrarRespuestas.php:78](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/src/Consola/CifrarRespuestas.php:78) · [CifrarRespuestasTest.php:93](/home/cesar/ai-worktrees/hefesto-req-portal/tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php:93)
- El cliente HTTP ya convierte 401 y 419 en `SesionExpirada`. Al abrir un requerimiento nuevo sin `codigo`, el asistente monta `PasoDescribir`. Ese paso trata el rechazo de `sistemas()` como un fallo genérico y ofrece recargar. El asistente ya tiene el manejador que muestra el enlace configurable cuando recibe `SesionExpirada`. [api.ts:147](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/portal/src/lib/api.ts:147) · [PasoDescribir.tsx:40](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/portal/src/components/pasos/PasoDescribir.tsx:40) · [Asistente.tsx:31](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/portal/src/components/Asistente.tsx:31) · [Asistente.tsx:129](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/portal/src/components/Asistente.tsx:129)
- La evidencia anterior registra menos casos que los archivos actuales. Faltan los casos de concurrencia del puente y el contrato de los cuerpos de vista previa y comprobante. Los últimos escáneres compararon contra el propio `HEAD` y registraron cero archivos. La pasada anterior contabilizó archivos de un diff amplio sin identificar cuáles correspondían a las siete tareas. [GitHubBridgeTest.php:195](/home/cesar/ai-worktrees/hefesto-req-portal/tests/Generador/Modulos/Requerimientos/GitHubBridgeTest.php:195) · [ContratoOpenApiTest.php:183](/home/cesar/ai-worktrees/hefesto-req-portal/tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php:183) · [verificacion.txt:582](/home/cesar/ai-worktrees/hefesto-req-portal/.superpowers/minimax/req-portal-defectos-r2/verificacion.txt:582)
- `composer show --direct` devuelve Laravel `13.42.0` y Pest `4.7.8` en el `vendor` de este worktree. El lock fija Laravel `13.46.0`. El portal instalado tiene React `19.3.1` y Vitest `5.1.2`. La API de `Query\Builder::update()` y el punto de prueba `Connection::beforeExecuting()` existen en el código instalado. El `origin` local apunta a `Hefesto-spa/hefesto-scaffold`, mientras el plan histórico usa el propietario anterior. Esta sesión carece de acceso confirmado al PR #197, por lo que su estado y sus checks quedan por verificar. [Builder.php:4368](/home/cesar/ai-worktrees/hefesto-req-portal/vendor/laravel/framework/src/Illuminate/Database/Query/Builder.php:4368) · [Connection.php:1117](/home/cesar/ai-worktrees/hefesto-req-portal/vendor/laravel/framework/src/Illuminate/Database/Connection.php:1117)

## Patrones de diseño (Refactoring Guru)

**No**. La escritura condicional y el manejador de sesión existente resuelven los dos defectos sin introducir una estructura de diseño nueva.

## Cambios al plan

- Se conservan las siete tareas, sus contratos, sus pruebas existentes y los textos literales de sus comandos verdes. En las tareas ya cumplidas, el archivo de prueba indicado es la prueba completa y se ejecuta tal como está en el árbol entregado. Los bloques TDD nuevos están completos en las tareas 2 y 7.
- La restricción histórica de «ronda sin código» se sustituye por cuatro archivos modificables. La revisión 3 exige dos correcciones de comportamiento y sus regresiones. El aviso de recarga de la tarea 5 se conserva para fallos distintos de una sesión expirada. Para 401 y 419, el asistente muestra el flujo de ingreso de la tarea 7.
- La evidencia se genera con un slug nuevo porque el anterior ya contiene bloques que acreditan otro árbol. Se conserva el criterio de ambos escáneres en verde y se añade una comprobación explícita de cobertura. El PR #197 conserva el criterio de salida 0 y checks `pass` o `skipping` para el SHA entregado.
- La matriz de revisión queda cubierta así. Revisiones 1 y 2 y punto 6 de la revisión 3 en la tarea 8, mediante dos diffs con bases comprobadas. Punto 1 en las verificaciones literales de las tareas 1 a 7. Punto 2 en el inventario y los escáneres de la tarea 8. Puntos 3 a 5 en las tareas 7 y 2. Punto 7 en el cierre de CI de la tarea 8.

### Preparación

En las listas de archivos, `M/` significa `presets/modulos/requerimientos/`, `P/` significa `presets/modulos/requerimientos/portal/` y `T/` significa `tests/Generador/Modulos/Requerimientos/`. Ejecutar desde la raíz del repo. Usar Bash.

```bash
S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"
SLUG=req-portal-defectos-r2-revision4
export ARQ_BASE=5bb5be72a7cc9f33a106ca17c13431db7621253d
test "$(git rev-parse HEAD)" = "$ARQ_BASE"
test -z "$(git status --short)"
test -f "$S/verificar.sh"
test ! -e ".superpowers/minimax/$SLUG/verificacion.txt"
test ! -e "${XDG_STATE_HOME:-$HOME/.local/state}/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/$SLUG/verificacion.espejo"
```

Implementar únicamente los cambios de las tareas 2 y 7. Ejecutar sus rojos antes de corregir producción y sus pruebas focalizadas después. Ejecutar `vendor/bin/pint --dirty --format agent` antes del commit PHP. Hacer un commit por corrección, con las rutas explícitas y un mensaje en español. Una vez hechos ambos commits y con el árbol limpio, fijar el SHA de entrega y recién entonces ejecutar los verdes registrados de las tareas 1 a 7, en orden. Registrar el SHA antes del primer verde y comprobarlo de nuevo al cerrar.

```bash
export ARQ_ENTREGA="$(git rev-parse HEAD)"
bash "$S/verificar.sh" "$SLUG" final 'test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA" && test -z "$(git status --short)" && git rev-parse HEAD && composer show laravel/framework --format=json | jq -r ".versions[]"'
```

Salida esperada del bloque inicial: SHA completo y versión Laravel realmente usada, con salida 0. Registrar la versión instalada de forma explícita mientras difiera del lock. La validación con las dependencias fijadas sigue correspondiendo al CI. Conservar los argumentos internos de los comandos verdes literalmente, incluido el prefijo SQLite. Ejecutarlos en serie para que cada bloque del registro quede completo.

## Tarea 1: cifrar `respuesta` de las clarificaciones con `CifradoCast`

**Conservar.** Archivos existentes `M/src/Models/RequerimientoClarificacion.php`, `T/Arranque.php` y `T/Portal/ClarificacionCifradaTest.php`. Sin archivos para modificar. El modelo mantiene `'respuesta' => CifradoCast::class` y el arnés sigue utilizando las migraciones y la configuración de cifrado de prueba existentes.

**Pruebas completas existentes.** `T/Portal/ClarificacionCifradaTest.php`, `T/Portal/PortalAnalisisTest.php` y `T/Portal/PortalListadoTest.php`.

```bash
bash "$S/verificar.sh" "$SLUG" 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/ClarificacionCifradaTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalAnalisisTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php'
```

**Salida y aceptación.** Salida 0, cero fallos. La columna guarda un cifrado distinto del texto y `Crypt::decryptString()` recupera el original. API, vista previa y cálculo de huella conservan la semántica del texto en claro. Un cifrado inválido produce `DecryptException`. El texto heredado sigue siendo legible y los pendientes conservan su conteo.

## Tarea 2: evitar que el comando de recifrado sobrescriba una edición

**Modificar exactamente** `M/src/Consola/CifrarRespuestas.php` y `T/Portal/CifrarRespuestasTest.php`. El registro en `M/src/RequerimientosServiceProvider.php` y la documentación en `M/README.md` ya están cumplidos.

**Implementación.**

1. Mantener la firma `requerimientos:cifrar-respuestas {--dry-run : Cuenta sin escribir} {--revertir : Descifra lo cifrado, para poder quitar el cast}`. Mantener `DB::table`, `select(['id', 'respuesta'])`, orden por `id` y `chunkById(500, ...)`.
2. Agregar este método privado. Los dos modos reales deben escribir exclusivamente por este método. La comparación hexadecimal hace que el predicado compare los bytes de la respuesta, incluso si la columna usa una collation que ignora mayúsculas. Mantener los valores en bindings.

   ```php
   private function actualizarSiSigueIgual(int $id, string $esperada, string $nueva): bool
   {
       return DB::table('req_clarificaciones')
           ->where('id', $id)
           ->whereRaw('HEX(respuesta) = HEX(?)', [$esperada])
           ->update(['respuesta' => $nueva]) === 1;
   }
   ```

3. En `cifrar()`, mantener el filtro de `null`, cadena vacía y valores ya cifrados. En simulación, contar las filas elegibles sin actualizar. En modo real, pasar `(int) $fila->id`, `$valor` y `CifradoCast::cifrar($valor)` al método. Incrementar `$total` solo después de una escritura exitosa. Si devuelve `false`, guardar el ID en una variable `?int $conflicto = null`, retornar `false` desde el callback del lote para detener `chunkById` y, después del recorrido, emitir `La respuesta id <id> cambió durante el recifrado.` y devolver `self::FAILURE` antes del resumen de éxito. Cambiar a `bool` el retorno del callback y devolver `true` al completar un lote. Una nueva corrida puede continuar con las restantes filas.
4. En `revertir()`, declarar `/** @var list<int> $conflictos */ $conflictos = [];` y pasarlo por referencia a los cierres de la transacción y del lote. Mantener `CifradoCast::descifrar($valor)` antes de comprobar `$simulacion`. En modo real, pasar `(int) $fila->id`, `$valor` y `$claro` al método. Si devuelve `false`, agregar el ID a `$conflictos` y continuar. Contar únicamente las filas que se validarían en simulación o que se actualizaron en modo real. Ampliar las tres condiciones que hoy consultan `$fallidos` para que el rollback, la captura de `DomainException` y la salida de error tengan en cuenta ambas listas. Emitir el mensaje de conflicto por cada ID de `$conflictos`, conservar el mensaje por cada ID de `$fallidos`, emitir `No se escribió ninguna fila.` una sola vez y salir con código 1. Lanzar la excepción que fuerza el rollback **dentro** del `DB::transaction()` existente.
5. Conservar la captura actual de `QueryException` y su mensaje fijo. En los cuatro modos, la salida puede contener cantidades y los identificadores previstos por el contrato. El contenido claro, el cifrado, los bindings y los detalles de excepciones deben quedar fuera de la salida y de los logs. La actualización del comando solo modifica `respuesta`.

**TDD.** En `CifrarRespuestasTest.php`, reemplazar el caso que empieza con `si un cifrado no valida` por este bloque. Añadir los dos casos del segundo bloque, utilizando el `beforeEach` y las importaciones existentes.

```php
it('si un cifrado no valida, informa el id sin escribir en la reversión ni en su simulación', function (bool $simulacion) {
    $valido = Crypt::encryptString(EN_CLARO);
    $invalido = base64_encode((string) json_encode([
        'iv' => base64_encode(str_repeat('a', 16)),
        'value' => 'xx',
        'mac' => str_repeat('0', 64),
        'tag' => '',
    ]));

    DB::table('req_clarificaciones')->where('id', $this->ids['claro'])->update(['respuesta' => $valido]);
    DB::table('req_clarificaciones')->where('id', $this->ids['cifrada'])->update(['respuesta' => $invalido]);
    $antes = ($this->todas)();
    $opciones = $simulacion
        ? ['--revertir' => true, '--dry-run' => true]
        : ['--revertir' => true];

    $this->artisan('requerimientos:cifrar-respuestas', $opciones)
        ->expectsOutputToContain('No se pudo descifrar la respuesta id '.$this->ids['cifrada'])
        ->expectsOutputToContain('No se escribió ninguna fila.')
        ->doesntExpectOutputToContain(EN_CLARO)
        ->doesntExpectOutputToContain('ya cifrada')
        ->doesntExpectOutputToContain($valido)
        ->doesntExpectOutputToContain($invalido)
        ->assertExitCode(1);

    expect(($this->todas)())->toBe($antes);
})->with([
    'reversión real' => [false],
    'simulación de reversión' => [true],
]);
```

```php
it('conserva una edición intercalada al cifrar', function () {
    $id = $this->ids['claro'];
    $edicion = strtolower(EN_CLARO);
    $fecha = '2026-11-20 10:30:00';
    $pendiente = true;

    DB::beforeExecuting(function (string $sql, array $bindings) use ($id, $edicion, $fecha, &$pendiente): void {
        if (! $pendiente || ! str_starts_with(strtolower(ltrim($sql)), 'update')
            || ! str_contains($sql, 'req_clarificaciones') || (int) ($bindings[1] ?? 0) !== $id) {
            return;
        }

        $pendiente = false;
        DB::table('req_clarificaciones')->where('id', $id)->update([
            'respuesta' => $edicion,
            'respondido_en' => $fecha,
        ]);
    });

    try {
        $this->artisan('requerimientos:cifrar-respuestas')
            ->expectsOutputToContain("La respuesta id {$id} cambió durante el recifrado.")
            ->doesntExpectOutputToContain(EN_CLARO)
            ->doesntExpectOutputToContain($edicion)
            ->doesntExpectOutputToContain($this->cifradaCruda)
            ->assertExitCode(1);

        expect($pendiente)->toBeFalse();
    } finally {
        $pendiente = false;
    }

    $fila = DB::table('req_clarificaciones')->where('id', $id)->first();
    expect($fila->respuesta)->toBe($edicion)
        ->and($fila->respondido_en)->toBe($fecha);
});

it('revierte todo ante una edición intercalada al descifrar', function () {
    $this->artisan('requerimientos:cifrar-respuestas')->assertExitCode(0);
    $primera = $this->ids['claro'];
    $segunda = $this->ids['cifrada'];
    $edicion = Crypt::encryptString('edición concurrente de prueba');
    $antes = ($this->todas)();
    $pendiente = true;
    $primeraDuranteLaTransaccion = null;

    DB::beforeExecuting(function (string $sql, array $bindings) use (
        $primera, $segunda, $edicion, &$pendiente, &$primeraDuranteLaTransaccion
    ): void {
        if (! $pendiente || ! str_starts_with(strtolower(ltrim($sql)), 'update')
            || ! str_contains($sql, 'req_clarificaciones') || (int) ($bindings[1] ?? 0) !== $segunda) {
            return;
        }

        $pendiente = false;
        $primeraDuranteLaTransaccion = DB::table('req_clarificaciones')->where('id', $primera)->value('respuesta');
        DB::table('req_clarificaciones')->where('id', $segunda)->update(['respuesta' => $edicion]);
    });

    try {
        $this->artisan('requerimientos:cifrar-respuestas', ['--revertir' => true])
            ->expectsOutputToContain("La respuesta id {$segunda} cambió durante el recifrado.")
            ->expectsOutputToContain('No se escribió ninguna fila.')
            ->doesntExpectOutputToContain(EN_CLARO)
            ->doesntExpectOutputToContain('edición concurrente de prueba')
            ->doesntExpectOutputToContain($edicion)
            ->assertExitCode(1);

        expect($pendiente)->toBeFalse();
    } finally {
        $pendiente = false;
    }

    expect($primeraDuranteLaTransaccion)->toBe(EN_CLARO)
        ->and(($this->todas)())->toBe($antes);
});
```

El segundo caso inyecta la edición mediante la conexión de prueba dentro de la transacción. El rollback deshace también esa inyección. La prueba comprueba que la primera fila llegó a descifrarse antes del conflicto y se restauró. El primer caso comprueba directamente la conservación de la edición y de su metadato.

```bash
DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php --filter='una edición intercalada'
```

Antes de modificar producción se esperan dos fallos por la escritura incondicional. Después se esperan dos casos aprobados. Registrar el verde completo sobre el SHA entregado.

```bash
bash "$S/verificar.sh" "$SLUG" 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php tests/Generador/Modulos/Requerimientos/Portal/ClarificacionCifradaTest.php'
```

**Salida y aceptación.** Salida 0, cero fallos, nueve casos de `CifrarRespuestasTest` incluidos los dos datasets de cifrado inválido y las dos regresiones de intercalación. El cifrado sigue siendo idempotente, las simulaciones dejan intactas todas las filas y una reversión con conflicto o cifrado inválido revierte todos sus cambios. Los fallos muestran el ID aplicable y omiten el contenido.

## Tarea 3: conservar la lista blanca por tenant y `nuevo_modulo` reservado

**Conservar.** `M/src/GitHub/ReposPermitidos.php`, `M/src/GitHub/GitHubBridgeService.php`, `M/config/requerimientos.php`, `M/README.md`, `T/Soporte/EscenarioGitHub.php`, `T/GitHubClienteTest.php`, `T/ReposPorTenantTest.php` y `T/SincronizarTrazasTest.php`. Sin archivos para modificar.

`REQUERIMIENTOS_GITHUB_REPOS` conserva el contrato `tenant:sistema=owner/repo`. El tenant se valida con `/^[A-Za-z0-9][A-Za-z0-9._-]{0,63}\z/` y el sistema con `/^[a-z0-9][a-z0-9_-]{0,63}\z/`. Gana la primera entrada válida para cada par. Se excluyen el formato viejo, los destinos inválidos y `nuevo_modulo`. `para(?string $tenant, string $sistemaDestino): ?RepoGitHub` y `sistemasDe(?string $tenant): array` quedan acotados al tenant. El puente pasa `$r->tenant_id`. `contiene(string $fullName): ?RepoGitHub` conserva su alcance para el webhook y el sincronizador.

**Pruebas completas existentes.** Ejecutar los diez archivos de este comando, incluyendo los casos actuales de contención, liberación y reintento del puente.

```bash
bash "$S/verificar.sh" "$SLUG" 3 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/ReposPorTenantTest.php tests/Generador/Modulos/Requerimientos/GitHubClienteTest.php tests/Generador/Modulos/Requerimientos/GitHubBridgeTest.php tests/Generador/Modulos/Requerimientos/SincronizarTrazasTest.php tests/Generador/Modulos/Requerimientos/WebhookGitHubTest.php tests/Generador/Modulos/Requerimientos/RamaOcupadaJobTest.php tests/Generador/Modulos/Requerimientos/AnonimizacionGitHubTest.php tests/Generador/Modulos/Requerimientos/PuenteEspecificacionLargaTest.php tests/Generador/Modulos/Requerimientos/SincronizarBaseTest.php tests/Generador/Modulos/Requerimientos/SincronizarLoteTest.php'
```

**Salida y aceptación.** Salida 0, cero fallos. La evidencia incluye los casos de rama tomada por otro tenant, bloqueo 423 y liberación del candado cuando GitHub falla. Ningún tenant lista ni resuelve destinos ajenos y el puente usa el tenant del requerimiento.

## Tarea 4: conservar `/sistemas` y la validación de `sistema_destino` por tenant

**Conservar.** `M/src/Http/Portal/SistemasController.php`, `M/src/Http/Portal/RequerimientosController.php`, `M/routes/portal.php`, `M/resources/openapi/requerimientos-v1.json`, `P/src/lib/api.generated.ts`, `M/README.md`, `T/Portal/ArranquePortal.php`, `T/Portal/PortalSistemasTest.php`, `T/Portal/PortalRequerimientosTest.php` y `T/Portal/ContratoOpenApiTest.php`. Sin archivos para modificar.

`SistemasController::__invoke(ResolutorDeTenant $tenants): JsonResponse` conserva `Gate::authorize('create', Requerimiento::class)` y la ruta `Route::name('sistemas')->get('sistemas', SistemasController::class);` dentro del grupo existente. Devuelve `data` con `slug` y `etiqueta`, más `nuevo_modulo` para el tenant habilitado. La lista de `Rule::in($permitidos)` en `store` sale del mismo tenant. El contrato mantiene `listarSistemas`, `meta.last_page` y `^[a-z0-9][a-z0-9_-]{0,63}$` para `sistema_destino`.

**Pruebas completas existentes.** Usar los archivos de ambos comandos. En Pest debe aparecer el caso de los cuerpos reales de vista previa y comprobante de `ContratoOpenApiTest.php`.

```bash
bash "$S/verificar.sh" "$SLUG" 4 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/PortalSistemasTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalRequerimientosTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalAnalisisTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalCsrfTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php'
bash "$S/verificar.sh" "$SLUG" 4 'cd presets/modulos/requerimientos/portal && npm run api:check && node --test tests/drift.test.mjs'
```

**Salida y aceptación.** Ambos comandos salen 0. Pest y Node reportan cero fallos y `api:check` confirma que los tipos generados corresponden al contrato. El cliente solo lista y elige destinos propios, puede elegir `nuevo_modulo` si tiene tenant autorizado, y la respuesta omite owner, repo y tenant.

## Tarea 5: conservar el selector y el aviso de datos personales

**Conservar.** `P/src/lib/api.ts`, `P/src/components/pasos/PasoDescribir.tsx`, `P/tests/paso-describir.test.tsx` y `P/tests/asistente.test.tsx`. El único cambio a `PasoDescribir.tsx` pertenece a la tarea 7.

El contrato sigue siendo `sistemas(): Promise<SistemaDestino[]>`, que pide `GET /sistemas`. El selector presenta las etiquetas del servidor y envía sus slugs. Mantener la opción vacía, el selector deshabilitado durante la carga, el foco al primer error, el aviso de privacidad y, para fallos distintos de una sesión expirada, el aviso de recarga y el bloqueo del envío.

**Pruebas completas existentes.** `P/tests/paso-describir.test.tsx`, `P/tests/asistente.test.tsx` y `P/tests/api.test.ts`. Mantener el caso de `ApiError(500)` en el primer archivo.

```bash
bash "$S/verificar.sh" "$SLUG" 5 'cd presets/modulos/requerimientos/portal && npx vitest run tests/paso-describir.test.tsx tests/asistente.test.tsx tests/api.test.ts && npm run check'
bash "$S/verificar.sh" "$SLUG" 5 '! grep -rniE "vecino|municipal" presets/modulos/requerimientos/portal/src'
```

**Salida y aceptación.** Tres archivos y 20 pruebas aprobadas, TypeScript sin errores y el segundo comando sale 0 sin coincidencias. El fallo 500 sigue mostrando «No se pudo cargar la lista de sistemas. Recarga la página para intentarlo de nuevo.» y el formulario no envía.

## Tarea 6: conservar la paginación de «Mis requerimientos»

**Conservar.** `P/src/lib/api.ts`, `P/src/components/MisRequerimientos.tsx`, `P/tests/mis-requerimientos.test.tsx`, `P/tests/api-paginacion.test.ts`, `P/tests/seguimiento.test.tsx`, `T/Portal/PortalListadoTest.php` y `T/Portal/PortalPaginacionTest.php`. Sin archivos para modificar.

`listar(pagina = 1): Promise<PaginaDeRequerimientos>` conserva los campos `requerimientos`, `pagina`, `ultimaPagina` y `total`. Valida `pagina >= 1` antes de pedir `GET /requerimientos?page=<pagina>` y exige los tres campos de `meta`, con los límites actuales. La navegación aparece si `ultimaPagina > 1`, deshabilita los extremos, anuncia «Página X de Y (N requerimientos)» y enfoca el `caption` al cambiar de página. Mantener los estados vacío, de carga y de error.

**Pruebas completas existentes.** Los archivos de los dos comandos, incluido `ContratoOpenApiTest.php` con el caso de vista previa y comprobante.

```bash
bash "$S/verificar.sh" "$SLUG" 6 'cd presets/modulos/requerimientos/portal && npx vitest run tests/mis-requerimientos.test.tsx tests/api-paginacion.test.ts tests/api.test.ts && npm run check'
bash "$S/verificar.sh" "$SLUG" 6 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/PortalPaginacionTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php'
```

**Salida y aceptación.** Tres archivos Vitest y 16 pruebas aprobadas, TypeScript sin errores y Pest sale 0. El caso de paginación prueba las dos páginas, la totalidad de los registros propios y la exclusión de los ajenos del conjunto y del conteo.

## Tarea 7: mostrar el ingreso al vencer la sesión en el formulario nuevo

**Modificar exactamente** `P/src/components/pasos/PasoDescribir.tsx`, `P/src/components/Asistente.tsx` y `P/tests/sesion.test.tsx`.

**Conservar** `P/src/components/pasos/PasoAprobar.tsx`, `P/src/lib/sesion.ts`, `P/src/layouts/PortalLayout.astro`, `P/tests/paso-aprobar-copia.test.tsx` y `M/README.md`. El resultado del portapapeles sigue en un `role="status"` con `aria-live="polite"`, incluido el aviso de copia manual ante fallo o API ausente. La única validación de la ruta sigue en `sesion.ts`, con `/^\/(?![\/\\])[A-Za-z0-9\-._~\/]*$/`. `loginDeBuild` conserva el default `/login` para ausencia o valor vacío y lanza ante un valor no válido. El layout publica `<meta name="hefesto-login" content={login} />`.

**Implementación.**

1. En `PasoDescribir.tsx`, sumar `SesionExpirada` al import desde `../../lib/api`, agregar `alVencerSesion?: (fallo: SesionExpirada) => void;` a `Props` y desestructurarlo junto a `alEnviar` y `enviando`.
2. Reemplazar el `.catch()` del efecto de sistemas por el siguiente y cambiar las dependencias del efecto de `[]` a `[alVencerSesion]`. Mantener las guardas de vigencia en `.then()`, `.finally()` y el cleanup existente.

   ```tsx
   .catch((fallo: unknown) => {
       if (!vigente) {
           return;
       }
       if (fallo instanceof SesionExpirada && alVencerSesion !== undefined) {
           alVencerSesion(fallo);
           return;
       }
       setFalloLaLista(true);
   })
   ```

3. En la rama `paso === 'describir'` de `Asistente.tsx`, renderizar `<PasoDescribir alEnviar={enviar} enviando={enviando} alVencerSesion={fallar} />`. Utilizar el `fallar` estable de `useCallback` y la alerta de sesión existente. El enlace sigue usando `href={urlDeInicioDeSesion()}`.

**TDD.** Agregar este caso dentro de `describe('ruta de inicio de sesión', ...)` de `P/tests/sesion.test.tsx`, usando las importaciones y el helper `meta` existentes. La implementación real de `sistemas()` convierte la respuesta HTTP del doble de `fetch` en `SesionExpirada`.

```tsx
it('ofrece el ingreso configurado si GET sistemas responde 401 al abrir un requerimiento nuevo', async () => {
    meta('/cliente/ingresar');
    window.history.replaceState({}, '', '/requerimientos/nuevo/');
    const real = await vi.importActual<typeof import('../src/lib/api')>('../src/lib/api');
    vi.mocked(api.sistemas).mockImplementationOnce(real.sistemas);
    const fetchSimulado = vi.spyOn(globalThis, 'fetch').mockResolvedValueOnce(
        new Response(null, { status: 401 }),
    );

    try {
        render(<Asistente />);

        const enlace = await screen.findByRole('link', { name: 'Volver a iniciar sesión' });
        expect(enlace).toHaveAttribute('href', '/cliente/ingresar');
        expect(screen.getByRole('heading', { name: 'Tu sesión terminó' })).toBeInTheDocument();
        expect(screen.queryByText(/Recarga la página/)).not.toBeInTheDocument();
        expect(api.detalle).not.toHaveBeenCalled();
        expect(fetchSimulado).toHaveBeenCalledTimes(1);
        expect(fetchSimulado).toHaveBeenCalledWith(
            '/api/requerimientos/v1/sistemas',
            expect.objectContaining({ method: 'GET' }),
        );
    } finally {
        fetchSimulado.mockRestore();
    }
});
```

```bash
cd presets/modulos/requerimientos/portal
npx vitest run tests/sesion.test.tsx -t 'ofrece el ingreso configurado si GET sistemas responde 401'
```

Antes de modificar producción, el caso debe fallar porque el enlace no aparece. Después, el caso debe pasar. Volver a la raíz del repo para los verdes registrados.

```bash
bash "$S/verificar.sh" "$SLUG" 7 'cd presets/modulos/requerimientos/portal && npx vitest run tests/paso-aprobar-copia.test.tsx tests/sesion.test.tsx tests/asistente.test.tsx && npm run check'
bash "$S/verificar.sh" "$SLUG" 7 '! grep -rn "\"/login\"\|href=\"/login\"" presets/modulos/requerimientos/portal/src/components'
```

**Salida y aceptación.** Tres archivos Vitest y 32 pruebas aprobadas, TypeScript sin errores y el segundo comando sale 0 sin coincidencias. En una apertura sin `codigo`, un 401 de sistemas muestra el enlace configurado. El error genérico sigue pasando en la tarea 5. Los casos existentes de copia, ruta inválida y cableado del layout pasan. La prueba del layout y de `loginDeBuild` se conserva, sin agregar un build local.

## Tarea 8: acreditar el alcance de los escáneres, el diff y el CI del mismo SHA

**Archivos.** Sin cambios versionados. Crear únicamente la evidencia de esta ronda con `verificar.sh` en `.superpowers/minimax/req-portal-defectos-r2-revision4/verificacion.txt` y su espejo automático. Los parches para revisión y la copia para escáneres van en un directorio temporal externo al worktree.

### 8.1. Entregar dos comparaciones

El primer parche conserva el contenido de las siete tareas al momento en que quedaron implementadas. El segundo solo contiene las dos correcciones de esta ronda sobre la base que ya trae las integraciones del PR. Usar los dos parches juntos en la revisión. Usar `ARQ_BASE..ARQ_ENTREGA` para revisar el delta nuevo y para la compuerta que exige cambios en esta ronda.

```bash
export ARQ_TMP="$(mktemp -d /tmp/req-portal-revision4.XXXXXX)"
bash "$S/verificar.sh" "$SLUG" 8 '
set -euo pipefail
test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"
test "$ARQ_BASE" != "$ARQ_ENTREGA"
git merge-base --is-ancestor "$ARQ_BASE" "$ARQ_ENTREGA"
git diff --no-renames --name-only 3b25cf94 81d511f6 > "$ARQ_TMP/alcance.txt"
test "$(wc -l < "$ARQ_TMP/alcance.txt")" -eq 39
git diff --no-renames --name-only "$ARQ_BASE" "$ARQ_ENTREGA" > "$ARQ_TMP/ronda.txt"
diff -u <(printf "%s\n" \
  presets/modulos/requerimientos/portal/src/components/Asistente.tsx \
  presets/modulos/requerimientos/portal/src/components/pasos/PasoDescribir.tsx \
  presets/modulos/requerimientos/portal/tests/sesion.test.tsx \
  presets/modulos/requerimientos/src/Consola/CifrarRespuestas.php \
  tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php | LC_ALL=C sort) \
  <(LC_ALL=C sort "$ARQ_TMP/ronda.txt")
git diff --binary 3b25cf94 81d511f6 > "$ARQ_TMP/01-siete-tareas.patch"
git diff --binary "$ARQ_BASE" "$ARQ_ENTREGA" > "$ARQ_TMP/02-correcciones.patch"
test "$(wc -c < "$ARQ_TMP/02-correcciones.patch")" -lt 20000
git diff --check "$ARQ_BASE" "$ARQ_ENTREGA"
git log --reverse --format="%h %s" 3b25cf94..81d511f6
git log --reverse --format="%h %s" "$ARQ_BASE..$ARQ_ENTREGA"
git show -s --format="%h %s" e99d48e8 daf21e07 7542f95e 8bd7a905 453f8310 5da703f5 be73243a 0b4d9cd7 5bb5be72
printf "%s\n" "$ARQ_TMP/01-siete-tareas.patch" "$ARQ_TMP/02-correcciones.patch"
'
```

**Corrección de alcance para las tareas 2 y 7.** La lista exacta de este bloque es la lista total autorizada para la ronda. Son **cinco archivos**: dos de la tarea 2 y tres de la tarea 7. La salida esperada es 0, con 11 commits históricos, dos commits nuevos, el inventario de trabajos independientes y las rutas a ambos parches. Los commits de hooks `e99d48e8` y `daf21e07`, las carreras de GitHub `7542f95e` vía `8bd7a905` y la edición de clarificaciones `453f8310` y `5da703f5` se identifican en el registro y quedan fuera de ambos parches.

### 8.2. [REPETIDO] Escanear los archivos del plan extraídos del SHA entregado

No pasar `.` ni una base a los escáneres. Extraer los archivos históricos y los de la ronda desde el propio commit entregado. Los dos archivos de recifrado y los tres del portal ya pertenecen al inventario histórico, por lo que la unión sigue teniendo 39 rutas. En el bloque siguiente, comprobar también que cada ruta corresponde al archivo regular extraído del commit.

```bash
bash "$S/verificar.sh" "$SLUG" final '
set -euo pipefail
test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"
test -z "$(git status --short)"
LC_ALL=C sort -u "$ARQ_TMP/alcance.txt" "$ARQ_TMP/ronda.txt" > "$ARQ_TMP/escaneo.txt"
mapfile -t archivos < "$ARQ_TMP/escaneo.txt"
test "${#archivos[@]}" -eq 39
for archivo in "${archivos[@]}"; do
    case "$archivo" in
        presets/modulos/requerimientos/*|tests/Generador/Modulos/Requerimientos/*) ;;
        *) exit 1 ;;
    esac
    case "$archivo" in
        *.php|*.ts|*.tsx|*.astro|*/README.md|*/resources/openapi/requerimientos-v1.json) ;;
        *) exit 1 ;;
    esac
done
mkdir "$ARQ_TMP/arbol"
git archive "$ARQ_ENTREGA" -- "${archivos[@]}" | tar -xf - -C "$ARQ_TMP/arbol"
for archivo in "${archivos[@]}"; do
    test -f "$ARQ_TMP/arbol/$archivo"
    test ! -L "$ARQ_TMP/arbol/$archivo"
done
grep -E "\.(php|ts|js|jsx|tsx|py|go|rs)$" "$ARQ_TMP/escaneo.txt" \
    | grep -vE "(^|/)(tests/|database/migrations/)" > "$ARQ_TMP/patrones.txt"
test "$(wc -l < "$ARQ_TMP/patrones.txt")" -eq 16
printf "SHA %s\n" "$ARQ_ENTREGA"
printf "Seguridad: 39 rutas\n"
cat "$ARQ_TMP/escaneo.txt"
printf "Patrones con Semgrep: 16 rutas de producción compatibles\n"
cat "$ARQ_TMP/patrones.txt"
'
```

Ejecutar los dos escáneres sobre esa copia. Registrar los contadores y el código real con `pipefail`. Los filtros publican metadatos y conteos, sin muestras de hallazgos. Los archivos de configuración y log que Semgrep crea durante la ejecución quedan en el directorio temporal.

```bash
bash "$S/verificar.sh" "$SLUG" final 'set -euo pipefail; test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"; red-team-fuzzer --todo --json "$ARQ_TMP/arbol" 2>"$ARQ_TMP/red.stderr" | jq -e "if .archivos_analizados == 39 and .altos == 0 then {alcance,archivos_analizados,altos,medios} else error(\"alcance incompleto o hallazgos altos\") end"'
bash "$S/verificar.sh" "$SLUG" final 'set -euo pipefail; test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"; SEMGREP_SETTINGS_FILE="$ARQ_TMP/semgrep-settings.yml" SEMGREP_LOG_FILE="$ARQ_TMP/semgrep.log" universal-pattern-detector --with-semgrep --todo --json "$ARQ_TMP/arbol" 2>"$ARQ_TMP/patrones.stderr" | jq -e "if .archivos_analizados == 16 and .semgrep != null and (.no_analizados | length) == 0 and .por_severidad.ALTO == 0 then {alcance,archivos_analizados,semgrep,por_severidad,no_analizados} else error(\"alcance incompleto o hallazgos altos\") end"'
bash "$S/verificar.sh" "$SLUG" final 'test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA" && test -z "$(git status --short)" && git rev-parse HEAD'
```

**Salida y aceptación.** Inventario con SHA y 39 rutas, incluidas las de cada una de las siete tareas. Seguridad con 39 archivos, cero altos y salida 0. Patrones con 16 archivos de producción en extensiones soportadas, Semgrep activo, `no_analizados: []`, cero altos y salida 0. Astro, JSON, Markdown y tests quedan en el inventario de seguridad. Sus contratos ejecutables se verifican en las tareas 1 a 7. La prueba del alcance ya dio esos conteos sobre la base actual. En la entrega, cualquier conteo distinto o fallo de Semgrep hace fallar el bloque, incluido un resultado con cero archivos. El bloque siguiente a los escáneres certifica el árbol limpio y el mismo SHA.

### 8.3. Registrar el CI del PR #197

Responsable: el arquitecto. Confirmar primero que el remoto canónico devuelve el PR #197 para `feature/req-portal`. El nombre a usar en el comando es `Hefesto-spa/hefesto-scaffold`, según el `origin` actual. Ejecutar en una sesión que ya tenga acceso al PR, con `ARQ_ENTREGA` igual al SHA aprobado localmente. Si el PR aún no apunta a ese SHA, este paso queda pendiente hasta que el responsable autorizado publique el commit. El constructor no publica ramas.

```bash
bash "$S/verificar.sh" "$SLUG" final '
set -euo pipefail
repo=Hefesto-spa/hefesto-scaffold
test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"
test "$(gh pr view 197 -R "$repo" --json headRefName --jq .headRefName)" = feature/req-portal
test "$(gh pr view 197 -R "$repo" --json headRefOid --jq .headRefOid)" = "$ARQ_ENTREGA"
printf "PR #197 SHA %s\n" "$ARQ_ENTREGA"
gh pr checks 197 --watch --fail-fast -R "$repo"
checks="$(gh pr checks 197 -R "$repo" --json name,bucket)"
printf "%s\n" "$checks" | jq -e "length > 0 and all(.[]; .bucket == \"pass\" or .bucket == \"skipping\")"
printf "%s\n" "$checks" | jq -r ".[] | [.name,.bucket] | @tsv"
test "$(gh pr view 197 -R "$repo" --json headRefOid --jq .headRefOid)" = "$ARQ_ENTREGA"
test -z "$(git status --short)"
'
```

**Salida y aceptación.** Salida 0, PR #197 identificado con el SHA completo, lista no vacía de checks, todos en `pass` o `skipping`, y árbol limpio. Un cancelado, una consulta sin acceso o un SHA remoto distinto deja el cierre pendiente. Ante un fallo, conservar el bloque emitido por `verificar.sh` e indicar el comando y el impedimento concreto. La entrega requiere evidencia nueva sobre el SHA definitivo.

## Fuera de alcance

- Reimplementar las tareas cumplidas, editar sus pruebas existentes salvo el caso indicado de `CifrarRespuestasTest.php` y la adición indicada en `sesion.test.tsx`, o mover commits de otros trabajos.
- Hooks, carreras del puente GitHub, cambios de edición de clarificaciones, migraciones, dependencias, workflows del PR, ARCOP completo, nuevo guard de cliente, migración a Inertia o automatización del recifrado.
- Tocar `.env`, credenciales, llaves, los scripts del arquitecto, `base.txt` o la evidencia de rondas anteriores. Editar a mano la evidencia nueva o su espejo.
- Docker, aumento de `CARGA_MAX_*`, anidar `carga-segura`, suites completas locales, PHPStan completo, `npm run build` local o un job nuevo de portal.
- Push, apertura de otro PR, merge o tag por el constructor. La intervención remota de esta ronda corresponde al arquitecto en el PR existente y queda sujeta a su acceso y autorización.

## Crítica

Crítica: la cadena de críticos no tiene cuota hoy — Copilot sin créditos, DeepSeek con 402 y Opus no se llama
desde una sesión que no es de Claude; Antigravity responde `RESOURCE_EXHAUSTED` (429) en sus dos cuentas
hasta el 13 de diciembre para los modelos Gemini. Se sella con `ARQ_CRITICA_PLAN=0` y este porqué. El contenido
del plan es el del arquitecto (v2 de la ronda 3 de Codex), sin cambios.

PLAN_LISTO
## Diagnóstico

- Las siete tareas originales están implementadas en los 11 commits entre `3b25cf94` y `81d511f6`. La base de esta corrección es `5bb5be72a7cc9f33a106ca17c13431db7621253d`. Incluye integraciones posteriores que la rama del PR necesita, pero que pertenecen a otros trabajos. Las revisiones 1 y 2 compararon contra bases sin cambios que revisar. La revisión 3 identificó el diff mezclado y la ausencia del cierre de CI.
- El modelo ya aplica `CifradoCast` a `respuesta`. El comando de recifrado lee lotes de `id` y `respuesta`, pero en ambos modos escribe solo por `id`. Así puede reemplazar una respuesta que se guardó después de la lectura. `--revertir` ya usa una transacción global y valida el cifrado durante la simulación. El caso de cifrado inválido solo prueba la reversión real. [RequerimientoClarificacion.php:41](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/src/Models/RequerimientoClarificacion.php:41) · [CifrarRespuestas.php:47](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/src/Consola/CifrarRespuestas.php:47) · [CifrarRespuestas.php:78](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/src/Consola/CifrarRespuestas.php:78) · [CifrarRespuestasTest.php:93](/home/cesar/ai-worktrees/hefesto-req-portal/tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php:93)
- El cliente HTTP ya convierte 401 y 419 en `SesionExpirada`. Al abrir un requerimiento nuevo sin `codigo`, el asistente monta `PasoDescribir`. Ese paso trata el rechazo de `sistemas()` como un fallo genérico y ofrece recargar. El asistente ya tiene el manejador que muestra el enlace configurable cuando recibe `SesionExpirada`. [api.ts:147](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/portal/src/lib/api.ts:147) · [PasoDescribir.tsx:40](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/portal/src/components/pasos/PasoDescribir.tsx:40) · [Asistente.tsx:31](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/portal/src/components/Asistente.tsx:31) · [Asistente.tsx:129](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/portal/src/components/Asistente.tsx:129)
- La evidencia anterior registra menos casos que los archivos actuales. Faltan los casos de concurrencia del puente y el contrato de los cuerpos de vista previa y comprobante. Los últimos escáneres compararon contra el propio `HEAD` y registraron cero archivos. La pasada anterior contabilizó archivos de un diff amplio sin identificar cuáles correspondían a las siete tareas. [GitHubBridgeTest.php:195](/home/cesar/ai-worktrees/hefesto-req-portal/tests/Generador/Modulos/Requerimientos/GitHubBridgeTest.php:195) · [ContratoOpenApiTest.php:183](/home/cesar/ai-worktrees/hefesto-req-portal/tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php:183) · [verificacion.txt:582](/home/cesar/ai-worktrees/hefesto-req-portal/.superpowers/minimax/req-portal-defectos-r2/verificacion.txt:582)
- `composer show --direct` devuelve Laravel `13.42.0` y Pest `4.7.8` en el `vendor` de este worktree. El lock fija Laravel `13.46.0`. El portal instalado tiene React `19.3.1` y Vitest `5.1.2`. La API de `Query\Builder::update()` y el punto de prueba `Connection::beforeExecuting()` existen en el código instalado. El `origin` local apunta a `Hefesto-spa/hefesto-scaffold`, mientras el plan histórico usa el propietario anterior. Esta sesión carece de acceso confirmado al PR #197, por lo que su estado y sus checks quedan por verificar. [Builder.php:4368](/home/cesar/ai-worktrees/hefesto-req-portal/vendor/laravel/framework/src/Illuminate/Database/Query/Builder.php:4368) · [Connection.php:1117](/home/cesar/ai-worktrees/hefesto-req-portal/vendor/laravel/framework/src/Illuminate/Database/Connection.php:1117)

## Patrones de diseño (Refactoring Guru)

**No**. La escritura condicional y el manejador de sesión existente resuelven los dos defectos sin introducir una estructura de diseño nueva.

## Cambios al plan

- Se conservan las siete tareas, sus contratos, sus pruebas existentes y los textos literales de sus comandos verdes. En las tareas ya cumplidas, el archivo de prueba indicado es la prueba completa y se ejecuta tal como está en el árbol entregado. Los bloques TDD nuevos están completos en las tareas 2 y 7.
- La restricción histórica de «ronda sin código» se sustituye por cuatro archivos modificables. La revisión 3 exige dos correcciones de comportamiento y sus regresiones. El aviso de recarga de la tarea 5 se conserva para fallos distintos de una sesión expirada. Para 401 y 419, el asistente muestra el flujo de ingreso de la tarea 7.
- La evidencia se genera con un slug nuevo porque el anterior ya contiene bloques que acreditan otro árbol. Se conserva el criterio de ambos escáneres en verde y se añade una comprobación explícita de cobertura. El PR #197 conserva el criterio de salida 0 y checks `pass` o `skipping` para el SHA entregado.
- La matriz de revisión queda cubierta así. Revisiones 1 y 2 y punto 6 de la revisión 3 en la tarea 8, mediante dos diffs con bases comprobadas. Punto 1 en las verificaciones literales de las tareas 1 a 7. Punto 2 en el inventario y los escáneres de la tarea 8. Puntos 3 a 5 en las tareas 7 y 2. Punto 7 en el cierre de CI de la tarea 8.

### Preparación

En las listas de archivos, `M/` significa `presets/modulos/requerimientos/`, `P/` significa `presets/modulos/requerimientos/portal/` y `T/` significa `tests/Generador/Modulos/Requerimientos/`. Ejecutar desde la raíz del repo. Usar Bash.

```bash
S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"
SLUG=req-portal-defectos-r2-revision4
export ARQ_BASE=5bb5be72a7cc9f33a106ca17c13431db7621253d
test "$(git rev-parse HEAD)" = "$ARQ_BASE"
test -z "$(git status --short)"
test -f "$S/verificar.sh"
test ! -e ".superpowers/minimax/$SLUG/verificacion.txt"
test ! -e "${XDG_STATE_HOME:-$HOME/.local/state}/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/$SLUG/verificacion.espejo"
```

Implementar únicamente los cambios de las tareas 2 y 7. Ejecutar sus rojos antes de corregir producción y sus pruebas focalizadas después. Ejecutar `vendor/bin/pint --dirty --format agent` antes del commit PHP. Hacer un commit por corrección, con las rutas explícitas y un mensaje en español. Una vez hechos ambos commits y con el árbol limpio, fijar el SHA de entrega y recién entonces ejecutar los verdes registrados de las tareas 1 a 7, en orden. Registrar el SHA antes del primer verde y comprobarlo de nuevo al cerrar.

```bash
export ARQ_ENTREGA="$(git rev-parse HEAD)"
bash "$S/verificar.sh" "$SLUG" final 'test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA" && test -z "$(git status --short)" && git rev-parse HEAD && composer show laravel/framework --format=json | jq -r ".versions[]"'
```

Salida esperada del bloque inicial: SHA completo y versión Laravel realmente usada, con salida 0. Registrar la versión instalada de forma explícita mientras difiera del lock. La validación con las dependencias fijadas sigue correspondiendo al CI. Conservar los argumentos internos de los comandos verdes literalmente, incluido el prefijo SQLite. Ejecutarlos en serie para que cada bloque del registro quede completo.

## Tarea 1: cifrar `respuesta` de las clarificaciones con `CifradoCast`

**Conservar.** Archivos existentes `M/src/Models/RequerimientoClarificacion.php`, `T/Arranque.php` y `T/Portal/ClarificacionCifradaTest.php`. Sin archivos para modificar. El modelo mantiene `'respuesta' => CifradoCast::class` y el arnés sigue utilizando las migraciones y la configuración de cifrado de prueba existentes.

**Pruebas completas existentes.** `T/Portal/ClarificacionCifradaTest.php`, `T/Portal/PortalAnalisisTest.php` y `T/Portal/PortalListadoTest.php`.

```bash
bash "$S/verificar.sh" "$SLUG" 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/ClarificacionCifradaTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalAnalisisTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php'
```

**Salida y aceptación.** Salida 0, cero fallos. La columna guarda un cifrado distinto del texto y `Crypt::decryptString()` recupera el original. API, vista previa y cálculo de huella conservan la semántica del texto en claro. Un cifrado inválido produce `DecryptException`. El texto heredado sigue siendo legible y los pendientes conservan su conteo.

## Tarea 2: evitar que el comando de recifrado sobrescriba una edición

**Modificar exactamente** `M/src/Consola/CifrarRespuestas.php` y `T/Portal/CifrarRespuestasTest.php`. El registro en `M/src/RequerimientosServiceProvider.php` y la documentación en `M/README.md` ya están cumplidos.

**Implementación.**

1. Mantener la firma `requerimientos:cifrar-respuestas {--dry-run : Cuenta sin escribir} {--revertir : Descifra lo cifrado, para poder quitar el cast}`. Mantener `DB::table`, `select(['id', 'respuesta'])`, orden por `id` y `chunkById(500, ...)`.
2. Agregar este método privado. Los dos modos reales deben escribir exclusivamente por este método. La comparación hexadecimal hace que el predicado compare los bytes de la respuesta, incluso si la columna usa una collation que ignora mayúsculas. Mantener los valores en bindings.

   ```php
   private function actualizarSiSigueIgual(int $id, string $esperada, string $nueva): bool
   {
       return DB::table('req_clarificaciones')
           ->where('id', $id)
           ->whereRaw('HEX(respuesta) = HEX(?)', [$esperada])
           ->update(['respuesta' => $nueva]) === 1;
   }
   ```

3. En `cifrar()`, mantener el filtro de `null`, cadena vacía y valores ya cifrados. En simulación, contar las filas elegibles sin actualizar. En modo real, pasar `(int) $fila->id`, `$valor` y `CifradoCast::cifrar($valor)` al método. Incrementar `$total` solo después de una escritura exitosa. Si devuelve `false`, guardar el ID en una variable `?int $conflicto = null`, retornar `false` desde el callback del lote para detener `chunkById` y, después del recorrido, emitir `La respuesta id <id> cambió durante el recifrado.` y devolver `self::FAILURE` antes del resumen de éxito. Cambiar a `bool` el retorno del callback y devolver `true` al completar un lote. Una nueva corrida puede continuar con las restantes filas.
4. En `revertir()`, declarar `/** @var list<int> $conflictos */ $conflictos = [];` y pasarlo por referencia a los cierres de la transacción y del lote. Mantener `CifradoCast::descifrar($valor)` antes de comprobar `$simulacion`. En modo real, pasar `(int) $fila->id`, `$valor` y `$claro` al método. Si devuelve `false`, agregar el ID a `$conflictos` y continuar. Contar únicamente las filas que se validarían en simulación o que se actualizaron en modo real. Ampliar las tres condiciones que hoy consultan `$fallidos` para que el rollback, la captura de `DomainException` y la salida de error tengan en cuenta ambas listas. Emitir el mensaje de conflicto por cada ID de `$conflictos`, conservar el mensaje por cada ID de `$fallidos`, emitir `No se escribió ninguna fila.` una sola vez y salir con código 1. Lanzar la excepción que fuerza el rollback **dentro** del `DB::transaction()` existente.
5. Conservar la captura actual de `QueryException` y su mensaje fijo. En los cuatro modos, la salida puede contener cantidades y los identificadores previstos por el contrato. El contenido claro, el cifrado, los bindings y los detalles de excepciones deben quedar fuera de la salida y de los logs. La actualización del comando solo modifica `respuesta`.

**TDD.** En `CifrarRespuestasTest.php`, reemplazar el caso que empieza con `si un cifrado no valida` por este bloque. Añadir los dos casos del segundo bloque, utilizando el `beforeEach` y las importaciones existentes.

```php
it('si un cifrado no valida, informa el id sin escribir en la reversión ni en su simulación', function (bool $simulacion) {
    $valido = Crypt::encryptString(EN_CLARO);
    $invalido = base64_encode((string) json_encode([
        'iv' => base64_encode(str_repeat('a', 16)),
        'value' => 'xx',
        'mac' => str_repeat('0', 64),
        'tag' => '',
    ]));

    DB::table('req_clarificaciones')->where('id', $this->ids['claro'])->update(['respuesta' => $valido]);
    DB::table('req_clarificaciones')->where('id', $this->ids['cifrada'])->update(['respuesta' => $invalido]);
    $antes = ($this->todas)();
    $opciones = $simulacion
        ? ['--revertir' => true, '--dry-run' => true]
        : ['--revertir' => true];

    $this->artisan('requerimientos:cifrar-respuestas', $opciones)
        ->expectsOutputToContain('No se pudo descifrar la respuesta id '.$this->ids['cifrada'])
        ->expectsOutputToContain('No se escribió ninguna fila.')
        ->doesntExpectOutputToContain(EN_CLARO)
        ->doesntExpectOutputToContain('ya cifrada')
        ->doesntExpectOutputToContain($valido)
        ->doesntExpectOutputToContain($invalido)
        ->assertExitCode(1);

    expect(($this->todas)())->toBe($antes);
})->with([
    'reversión real' => [false],
    'simulación de reversión' => [true],
]);
```

```php
it('conserva una edición intercalada al cifrar', function () {
    $id = $this->ids['claro'];
    $edicion = strtolower(EN_CLARO);
    $fecha = '2026-11-20 10:30:00';
    $pendiente = true;

    DB::beforeExecuting(function (string $sql, array $bindings) use ($id, $edicion, $fecha, &$pendiente): void {
        if (! $pendiente || ! str_starts_with(strtolower(ltrim($sql)), 'update')
            || ! str_contains($sql, 'req_clarificaciones') || (int) ($bindings[1] ?? 0) !== $id) {
            return;
        }

        $pendiente = false;
        DB::table('req_clarificaciones')->where('id', $id)->update([
            'respuesta' => $edicion,
            'respondido_en' => $fecha,
        ]);
    });

    try {
        $this->artisan('requerimientos:cifrar-respuestas')
            ->expectsOutputToContain("La respuesta id {$id} cambió durante el recifrado.")
            ->doesntExpectOutputToContain(EN_CLARO)
            ->doesntExpectOutputToContain($edicion)
            ->doesntExpectOutputToContain($this->cifradaCruda)
            ->assertExitCode(1);

        expect($pendiente)->toBeFalse();
    } finally {
        $pendiente = false;
    }

    $fila = DB::table('req_clarificaciones')->where('id', $id)->first();
    expect($fila->respuesta)->toBe($edicion)
        ->and($fila->respondido_en)->toBe($fecha);
});

it('revierte todo ante una edición intercalada al descifrar', function () {
    $this->artisan('requerimientos:cifrar-respuestas')->assertExitCode(0);
    $primera = $this->ids['claro'];
    $segunda = $this->ids['cifrada'];
    $edicion = Crypt::encryptString('edición concurrente de prueba');
    $antes = ($this->todas)();
    $pendiente = true;
    $primeraDuranteLaTransaccion = null;

    DB::beforeExecuting(function (string $sql, array $bindings) use (
        $primera, $segunda, $edicion, &$pendiente, &$primeraDuranteLaTransaccion
    ): void {
        if (! $pendiente || ! str_starts_with(strtolower(ltrim($sql)), 'update')
            || ! str_contains($sql, 'req_clarificaciones') || (int) ($bindings[1] ?? 0) !== $segunda) {
            return;
        }

        $pendiente = false;
        $primeraDuranteLaTransaccion = DB::table('req_clarificaciones')->where('id', $primera)->value('respuesta');
        DB::table('req_clarificaciones')->where('id', $segunda)->update(['respuesta' => $edicion]);
    });

    try {
        $this->artisan('requerimientos:cifrar-respuestas', ['--revertir' => true])
            ->expectsOutputToContain("La respuesta id {$segunda} cambió durante el recifrado.")
            ->expectsOutputToContain('No se escribió ninguna fila.')
            ->doesntExpectOutputToContain(EN_CLARO)
            ->doesntExpectOutputToContain('edición concurrente de prueba')
            ->doesntExpectOutputToContain($edicion)
            ->assertExitCode(1);

        expect($pendiente)->toBeFalse();
    } finally {
        $pendiente = false;
    }

    expect($primeraDuranteLaTransaccion)->toBe(EN_CLARO)
        ->and(($this->todas)())->toBe($antes);
});
```

El segundo caso inyecta la edición mediante la conexión de prueba dentro de la transacción. El rollback deshace también esa inyección. La prueba comprueba que la primera fila llegó a descifrarse antes del conflicto y se restauró. El primer caso comprueba directamente la conservación de la edición y de su metadato.

```bash
DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php --filter='una edición intercalada'
```

Antes de modificar producción se esperan dos fallos por la escritura incondicional. Después se esperan dos casos aprobados. Registrar el verde completo sobre el SHA entregado.

```bash
bash "$S/verificar.sh" "$SLUG" 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php tests/Generador/Modulos/Requerimientos/Portal/ClarificacionCifradaTest.php'
```

**Salida y aceptación.** Salida 0, cero fallos, nueve casos de `CifrarRespuestasTest` incluidos los dos datasets de cifrado inválido y las dos regresiones de intercalación. El cifrado sigue siendo idempotente, las simulaciones dejan intactas todas las filas y una reversión con conflicto o cifrado inválido revierte todos sus cambios. Los fallos muestran el ID aplicable y omiten el contenido.

## Tarea 3: conservar la lista blanca por tenant y `nuevo_modulo` reservado

**Conservar.** `M/src/GitHub/ReposPermitidos.php`, `M/src/GitHub/GitHubBridgeService.php`, `M/config/requerimientos.php`, `M/README.md`, `T/Soporte/EscenarioGitHub.php`, `T/GitHubClienteTest.php`, `T/ReposPorTenantTest.php` y `T/SincronizarTrazasTest.php`. Sin archivos para modificar.

`REQUERIMIENTOS_GITHUB_REPOS` conserva el contrato `tenant:sistema=owner/repo`. El tenant se valida con `/^[A-Za-z0-9][A-Za-z0-9._-]{0,63}\z/` y el sistema con `/^[a-z0-9][a-z0-9_-]{0,63}\z/`. Gana la primera entrada válida para cada par. Se excluyen el formato viejo, los destinos inválidos y `nuevo_modulo`. `para(?string $tenant, string $sistemaDestino): ?RepoGitHub` y `sistemasDe(?string $tenant): array` quedan acotados al tenant. El puente pasa `$r->tenant_id`. `contiene(string $fullName): ?RepoGitHub` conserva su alcance para el webhook y el sincronizador.

**Pruebas completas existentes.** Ejecutar los diez archivos de este comando, incluyendo los casos actuales de contención, liberación y reintento del puente.

```bash
bash "$S/verificar.sh" "$SLUG" 3 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/ReposPorTenantTest.php tests/Generador/Modulos/Requerimientos/GitHubClienteTest.php tests/Generador/Modulos/Requerimientos/GitHubBridgeTest.php tests/Generador/Modulos/Requerimientos/SincronizarTrazasTest.php tests/Generador/Modulos/Requerimientos/WebhookGitHubTest.php tests/Generador/Modulos/Requerimientos/RamaOcupadaJobTest.php tests/Generador/Modulos/Requerimientos/AnonimizacionGitHubTest.php tests/Generador/Modulos/Requerimientos/PuenteEspecificacionLargaTest.php tests/Generador/Modulos/Requerimientos/SincronizarBaseTest.php tests/Generador/Modulos/Requerimientos/SincronizarLoteTest.php'
```

**Salida y aceptación.** Salida 0, cero fallos. La evidencia incluye los casos de rama tomada por otro tenant, bloqueo 423 y liberación del candado cuando GitHub falla. Ningún tenant lista ni resuelve destinos ajenos y el puente usa el tenant del requerimiento.

## Tarea 4: conservar `/sistemas` y la validación de `sistema_destino` por tenant

**Conservar.** `M/src/Http/Portal/SistemasController.php`, `M/src/Http/Portal/RequerimientosController.php`, `M/routes/portal.php`, `M/resources/openapi/requerimientos-v1.json`, `P/src/lib/api.generated.ts`, `M/README.md`, `T/Portal/ArranquePortal.php`, `T/Portal/PortalSistemasTest.php`, `T/Portal/PortalRequerimientosTest.php` y `T/Portal/ContratoOpenApiTest.php`. Sin archivos para modificar.

`SistemasController::__invoke(ResolutorDeTenant $tenants): JsonResponse` conserva `Gate::authorize('create', Requerimiento::class)` y la ruta `Route::name('sistemas')->get('sistemas', SistemasController::class);` dentro del grupo existente. Devuelve `data` con `slug` y `etiqueta`, más `nuevo_modulo` para el tenant habilitado. La lista de `Rule::in($permitidos)` en `store` sale del mismo tenant. El contrato mantiene `listarSistemas`, `meta.last_page` y `^[a-z0-9][a-z0-9_-]{0,63}$` para `sistema_destino`.

**Pruebas completas existentes.** Usar los archivos de ambos comandos. En Pest debe aparecer el caso de los cuerpos reales de vista previa y comprobante de `ContratoOpenApiTest.php`.

```bash
bash "$S/verificar.sh" "$SLUG" 4 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/PortalSistemasTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalRequerimientosTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalAnalisisTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalCsrfTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php'
bash "$S/verificar.sh" "$SLUG" 4 'cd presets/modulos/requerimientos/portal && npm run api:check && node --test tests/drift.test.mjs'
```

**Salida y aceptación.** Ambos comandos salen 0. Pest y Node reportan cero fallos y `api:check` confirma que los tipos generados corresponden al contrato. El cliente solo lista y elige destinos propios, puede elegir `nuevo_modulo` si tiene tenant autorizado, y la respuesta omite owner, repo y tenant.

## Tarea 5: conservar el selector y el aviso de datos personales

**Conservar.** `P/src/lib/api.ts`, `P/src/components/pasos/PasoDescribir.tsx`, `P/tests/paso-describir.test.tsx` y `P/tests/asistente.test.tsx`. El único cambio a `PasoDescribir.tsx` pertenece a la tarea 7.

El contrato sigue siendo `sistemas(): Promise<SistemaDestino[]>`, que pide `GET /sistemas`. El selector presenta las etiquetas del servidor y envía sus slugs. Mantener la opción vacía, el selector deshabilitado durante la carga, el foco al primer error, el aviso de privacidad y, para fallos distintos de una sesión expirada, el aviso de recarga y el bloqueo del envío.

**Pruebas completas existentes.** `P/tests/paso-describir.test.tsx`, `P/tests/asistente.test.tsx` y `P/tests/api.test.ts`. Mantener el caso de `ApiError(500)` en el primer archivo.

```bash
bash "$S/verificar.sh" "$SLUG" 5 'cd presets/modulos/requerimientos/portal && npx vitest run tests/paso-describir.test.tsx tests/asistente.test.tsx tests/api.test.ts && npm run check'
bash "$S/verificar.sh" "$SLUG" 5 '! grep -rniE "vecino|municipal" presets/modulos/requerimientos/portal/src'
```

**Salida y aceptación.** Tres archivos y 20 pruebas aprobadas, TypeScript sin errores y el segundo comando sale 0 sin coincidencias. El fallo 500 sigue mostrando «No se pudo cargar la lista de sistemas. Recarga la página para intentarlo de nuevo.» y el formulario no envía.

## Tarea 6: conservar la paginación de «Mis requerimientos»

**Conservar.** `P/src/lib/api.ts`, `P/src/components/MisRequerimientos.tsx`, `P/tests/mis-requerimientos.test.tsx`, `P/tests/api-paginacion.test.ts`, `P/tests/seguimiento.test.tsx`, `T/Portal/PortalListadoTest.php` y `T/Portal/PortalPaginacionTest.php`. Sin archivos para modificar.

`listar(pagina = 1): Promise<PaginaDeRequerimientos>` conserva los campos `requerimientos`, `pagina`, `ultimaPagina` y `total`. Valida `pagina >= 1` antes de pedir `GET /requerimientos?page=<pagina>` y exige los tres campos de `meta`, con los límites actuales. La navegación aparece si `ultimaPagina > 1`, deshabilita los extremos, anuncia «Página X de Y (N requerimientos)» y enfoca el `caption` al cambiar de página. Mantener los estados vacío, de carga y de error.

**Pruebas completas existentes.** Los archivos de los dos comandos, incluido `ContratoOpenApiTest.php` con el caso de vista previa y comprobante.

```bash
bash "$S/verificar.sh" "$SLUG" 6 'cd presets/modulos/requerimientos/portal && npx vitest run tests/mis-requerimientos.test.tsx tests/api-paginacion.test.ts tests/api.test.ts && npm run check'
bash "$S/verificar.sh" "$SLUG" 6 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/PortalPaginacionTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php'
```

**Salida y aceptación.** Tres archivos Vitest y 16 pruebas aprobadas, TypeScript sin errores y Pest sale 0. El caso de paginación prueba las dos páginas, la totalidad de los registros propios y la exclusión de los ajenos del conjunto y del conteo.

## Tarea 7: mostrar el ingreso al vencer la sesión en el formulario nuevo

**Modificar exactamente** `P/src/components/pasos/PasoDescribir.tsx`, `P/src/components/Asistente.tsx` y `P/tests/sesion.test.tsx`.

**Conservar** `P/src/components/pasos/PasoAprobar.tsx`, `P/src/lib/sesion.ts`, `P/src/layouts/PortalLayout.astro`, `P/tests/paso-aprobar-copia.test.tsx` y `M/README.md`. El resultado del portapapeles sigue en un `role="status"` con `aria-live="polite"`, incluido el aviso de copia manual ante fallo o API ausente. La única validación de la ruta sigue en `sesion.ts`, con `/^\/(?![\/\\])[A-Za-z0-9\-._~\/]*$/`. `loginDeBuild` conserva el default `/login` para ausencia o valor vacío y lanza ante un valor no válido. El layout publica `<meta name="hefesto-login" content={login} />`.

**Implementación.**

1. En `PasoDescribir.tsx`, sumar `SesionExpirada` al import desde `../../lib/api`, agregar `alVencerSesion?: (fallo: SesionExpirada) => void;` a `Props` y desestructurarlo junto a `alEnviar` y `enviando`.
2. Reemplazar el `.catch()` del efecto de sistemas por el siguiente y cambiar las dependencias del efecto de `[]` a `[alVencerSesion]`. Mantener las guardas de vigencia en `.then()`, `.finally()` y el cleanup existente.

   ```tsx
   .catch((fallo: unknown) => {
       if (!vigente) {
           return;
       }
       if (fallo instanceof SesionExpirada && alVencerSesion !== undefined) {
           alVencerSesion(fallo);
           return;
       }
       setFalloLaLista(true);
   })
   ```

3. En la rama `paso === 'describir'` de `Asistente.tsx`, renderizar `<PasoDescribir alEnviar={enviar} enviando={enviando} alVencerSesion={fallar} />`. Utilizar el `fallar` estable de `useCallback` y la alerta de sesión existente. El enlace sigue usando `href={urlDeInicioDeSesion()}`.

**TDD.** Agregar este caso dentro de `describe('ruta de inicio de sesión', ...)` de `P/tests/sesion.test.tsx`, usando las importaciones y el helper `meta` existentes. La implementación real de `sistemas()` convierte la respuesta HTTP del doble de `fetch` en `SesionExpirada`.

```tsx
it('ofrece el ingreso configurado si GET sistemas responde 401 al abrir un requerimiento nuevo', async () => {
    meta('/cliente/ingresar');
    window.history.replaceState({}, '', '/requerimientos/nuevo/');
    const real = await vi.importActual<typeof import('../src/lib/api')>('../src/lib/api');
    vi.mocked(api.sistemas).mockImplementationOnce(real.sistemas);
    const fetchSimulado = vi.spyOn(globalThis, 'fetch').mockResolvedValueOnce(
        new Response(null, { status: 401 }),
    );

    try {
        render(<Asistente />);

        const enlace = await screen.findByRole('link', { name: 'Volver a iniciar sesión' });
        expect(enlace).toHaveAttribute('href', '/cliente/ingresar');
        expect(screen.getByRole('heading', { name: 'Tu sesión terminó' })).toBeInTheDocument();
        expect(screen.queryByText(/Recarga la página/)).not.toBeInTheDocument();
        expect(api.detalle).not.toHaveBeenCalled();
        expect(fetchSimulado).toHaveBeenCalledTimes(1);
        expect(fetchSimulado).toHaveBeenCalledWith(
            '/api/requerimientos/v1/sistemas',
            expect.objectContaining({ method: 'GET' }),
        );
    } finally {
        fetchSimulado.mockRestore();
    }
});
```

```bash
cd presets/modulos/requerimientos/portal
npx vitest run tests/sesion.test.tsx -t 'ofrece el ingreso configurado si GET sistemas responde 401'
```

Antes de modificar producción, el caso debe fallar porque el enlace no aparece. Después, el caso debe pasar. Volver a la raíz del repo para los verdes registrados.

```bash
bash "$S/verificar.sh" "$SLUG" 7 'cd presets/modulos/requerimientos/portal && npx vitest run tests/paso-aprobar-copia.test.tsx tests/sesion.test.tsx tests/asistente.test.tsx && npm run check'
bash "$S/verificar.sh" "$SLUG" 7 '! grep -rn "\"/login\"\|href=\"/login\"" presets/modulos/requerimientos/portal/src/components'
```

**Salida y aceptación.** Tres archivos Vitest y 32 pruebas aprobadas, TypeScript sin errores y el segundo comando sale 0 sin coincidencias. En una apertura sin `codigo`, un 401 de sistemas muestra el enlace configurado. El error genérico sigue pasando en la tarea 5. Los casos existentes de copia, ruta inválida y cableado del layout pasan. La prueba del layout y de `loginDeBuild` se conserva, sin agregar un build local.

## Tarea 8: acreditar el alcance de los escáneres, el diff y el CI del mismo SHA

**Archivos.** Sin cambios versionados. Crear únicamente la evidencia de esta ronda con `verificar.sh` en `.superpowers/minimax/req-portal-defectos-r2-revision4/verificacion.txt` y su espejo automático. Los parches para revisión y la copia para escáneres van en un directorio temporal externo al worktree.

### 8.1. Entregar dos comparaciones

El primer parche conserva el contenido de las siete tareas al momento en que quedaron implementadas. El segundo solo contiene las dos correcciones de esta ronda sobre la base que ya trae las integraciones del PR. Usar los dos parches juntos en la revisión. Usar `ARQ_BASE..ARQ_ENTREGA` para revisar el delta nuevo y para la compuerta que exige cambios en esta ronda.

```bash
export ARQ_TMP="$(mktemp -d /tmp/req-portal-revision4.XXXXXX)"
bash "$S/verificar.sh" "$SLUG" 8 '
set -euo pipefail
test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"
test "$ARQ_BASE" != "$ARQ_ENTREGA"
git merge-base --is-ancestor "$ARQ_BASE" "$ARQ_ENTREGA"
git diff --no-renames --name-only 3b25cf94 81d511f6 > "$ARQ_TMP/alcance.txt"
test "$(wc -l < "$ARQ_TMP/alcance.txt")" -eq 39
git diff --no-renames --name-only "$ARQ_BASE" "$ARQ_ENTREGA" > "$ARQ_TMP/ronda.txt"
diff -u <(printf "%s\n" \
  presets/modulos/requerimientos/portal/src/components/Asistente.tsx \
  presets/modulos/requerimientos/portal/src/components/pasos/PasoDescribir.tsx \
  presets/modulos/requerimientos/portal/tests/sesion.test.tsx \
  presets/modulos/requerimientos/src/Consola/CifrarRespuestas.php \
  tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php | LC_ALL=C sort) \
  <(LC_ALL=C sort "$ARQ_TMP/ronda.txt")
git diff --binary 3b25cf94 81d511f6 > "$ARQ_TMP/01-siete-tareas.patch"
git diff --binary "$ARQ_BASE" "$ARQ_ENTREGA" > "$ARQ_TMP/02-correcciones.patch"
test "$(wc -c < "$ARQ_TMP/02-correcciones.patch")" -lt 20000
git diff --check "$ARQ_BASE" "$ARQ_ENTREGA"
git log --reverse --format="%h %s" 3b25cf94..81d511f6
git log --reverse --format="%h %s" "$ARQ_BASE..$ARQ_ENTREGA"
git show -s --format="%h %s" e99d48e8 daf21e07 7542f95e 8bd7a905 453f8310 5da703f5 be73243a 0b4d9cd7 5bb5be72
printf "%s\n" "$ARQ_TMP/01-siete-tareas.patch" "$ARQ_TMP/02-correcciones.patch"
'
```

**Corrección de alcance para las tareas 2 y 7.** La lista exacta de este bloque es la lista total autorizada para la ronda. Son **cinco archivos**: dos de la tarea 2 y tres de la tarea 7. La salida esperada es 0, con 11 commits históricos, dos commits nuevos, el inventario de trabajos independientes y las rutas a ambos parches. Los commits de hooks `e99d48e8` y `daf21e07`, las carreras de GitHub `7542f95e` vía `8bd7a905` y la edición de clarificaciones `453f8310` y `5da703f5` se identifican en el registro y quedan fuera de ambos parches.

### 8.2. [REPETIDO] Escanear los archivos del plan extraídos del SHA entregado

No pasar `.` ni una base a los escáneres. Extraer los archivos históricos y los de la ronda desde el propio commit entregado. Los dos archivos de recifrado y los tres del portal ya pertenecen al inventario histórico, por lo que la unión sigue teniendo 39 rutas. En el bloque siguiente, comprobar también que cada ruta corresponde al archivo regular extraído del commit.

```bash
bash "$S/verificar.sh" "$SLUG" final '
set -euo pipefail
test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"
test -z "$(git status --short)"
LC_ALL=C sort -u "$ARQ_TMP/alcance.txt" "$ARQ_TMP/ronda.txt" > "$ARQ_TMP/escaneo.txt"
mapfile -t archivos < "$ARQ_TMP/escaneo.txt"
test "${#archivos[@]}" -eq 39
for archivo in "${archivos[@]}"; do
    case "$archivo" in
        presets/modulos/requerimientos/*|tests/Generador/Modulos/Requerimientos/*) ;;
        *) exit 1 ;;
    esac
    case "$archivo" in
        *.php|*.ts|*.tsx|*.astro|*/README.md|*/resources/openapi/requerimientos-v1.json) ;;
        *) exit 1 ;;
    esac
done
mkdir "$ARQ_TMP/arbol"
git archive "$ARQ_ENTREGA" -- "${archivos[@]}" | tar -xf - -C "$ARQ_TMP/arbol"
for archivo in "${archivos[@]}"; do
    test -f "$ARQ_TMP/arbol/$archivo"
    test ! -L "$ARQ_TMP/arbol/$archivo"
done
grep -E "\.(php|ts|js|jsx|tsx|py|go|rs)$" "$ARQ_TMP/escaneo.txt" \
    | grep -vE "(^|/)(tests/|database/migrations/)" > "$ARQ_TMP/patrones.txt"
test "$(wc -l < "$ARQ_TMP/patrones.txt")" -eq 16
printf "SHA %s\n" "$ARQ_ENTREGA"
printf "Seguridad: 39 rutas\n"
cat "$ARQ_TMP/escaneo.txt"
printf "Patrones con Semgrep: 16 rutas de producción compatibles\n"
cat "$ARQ_TMP/patrones.txt"
'
```

Ejecutar los dos escáneres sobre esa copia. Registrar los contadores y el código real con `pipefail`. Los filtros publican metadatos y conteos, sin muestras de hallazgos. Los archivos de configuración y log que Semgrep crea durante la ejecución quedan en el directorio temporal.

```bash
bash "$S/verificar.sh" "$SLUG" final 'set -euo pipefail; test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"; red-team-fuzzer --todo --json "$ARQ_TMP/arbol" 2>"$ARQ_TMP/red.stderr" | jq -e "if .archivos_analizados == 39 and .altos == 0 then {alcance,archivos_analizados,altos,medios} else error(\"alcance incompleto o hallazgos altos\") end"'
bash "$S/verificar.sh" "$SLUG" final 'set -euo pipefail; test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"; SEMGREP_SETTINGS_FILE="$ARQ_TMP/semgrep-settings.yml" SEMGREP_LOG_FILE="$ARQ_TMP/semgrep.log" universal-pattern-detector --with-semgrep --todo --json "$ARQ_TMP/arbol" 2>"$ARQ_TMP/patrones.stderr" | jq -e "if .archivos_analizados == 16 and .semgrep != null and (.no_analizados | length) == 0 and .por_severidad.ALTO == 0 then {alcance,archivos_analizados,semgrep,por_severidad,no_analizados} else error(\"alcance incompleto o hallazgos altos\") end"'
bash "$S/verificar.sh" "$SLUG" final 'test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA" && test -z "$(git status --short)" && git rev-parse HEAD'
```

**Salida y aceptación.** Inventario con SHA y 39 rutas, incluidas las de cada una de las siete tareas. Seguridad con 39 archivos, cero altos y salida 0. Patrones con 16 archivos de producción en extensiones soportadas, Semgrep activo, `no_analizados: []`, cero altos y salida 0. Astro, JSON, Markdown y tests quedan en el inventario de seguridad. Sus contratos ejecutables se verifican en las tareas 1 a 7. La prueba del alcance ya dio esos conteos sobre la base actual. En la entrega, cualquier conteo distinto o fallo de Semgrep hace fallar el bloque, incluido un resultado con cero archivos. El bloque siguiente a los escáneres certifica el árbol limpio y el mismo SHA.

### 8.3. Registrar el CI del PR #197

Responsable: el arquitecto. Confirmar primero que el remoto canónico devuelve el PR #197 para `feature/req-portal`. El nombre a usar en el comando es `Hefesto-spa/hefesto-scaffold`, según el `origin` actual. Ejecutar en una sesión que ya tenga acceso al PR, con `ARQ_ENTREGA` igual al SHA aprobado localmente. Si el PR aún no apunta a ese SHA, este paso queda pendiente hasta que el responsable autorizado publique el commit. El constructor no publica ramas.

```bash
bash "$S/verificar.sh" "$SLUG" final '
set -euo pipefail
repo=Hefesto-spa/hefesto-scaffold
test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"
test "$(gh pr view 197 -R "$repo" --json headRefName --jq .headRefName)" = feature/req-portal
test "$(gh pr view 197 -R "$repo" --json headRefOid --jq .headRefOid)" = "$ARQ_ENTREGA"
printf "PR #197 SHA %s\n" "$ARQ_ENTREGA"
gh pr checks 197 --watch --fail-fast -R "$repo"
checks="$(gh pr checks 197 -R "$repo" --json name,bucket)"
printf "%s\n" "$checks" | jq -e "length > 0 and all(.[]; .bucket == \"pass\" or .bucket == \"skipping\")"
printf "%s\n" "$checks" | jq -r ".[] | [.name,.bucket] | @tsv"
test "$(gh pr view 197 -R "$repo" --json headRefOid --jq .headRefOid)" = "$ARQ_ENTREGA"
test -z "$(git status --short)"
'
```

**Salida y aceptación.** Salida 0, PR #197 identificado con el SHA completo, lista no vacía de checks, todos en `pass` o `skipping`, y árbol limpio. Un cancelado, una consulta sin acceso o un SHA remoto distinto deja el cierre pendiente. Ante un fallo, conservar el bloque emitido por `verificar.sh` e indicar el comando y el impedimento concreto. La entrega requiere evidencia nueva sobre el SHA definitivo.

## Fuera de alcance

- Reimplementar las tareas cumplidas, editar sus pruebas existentes salvo el caso indicado de `CifrarRespuestasTest.php` y la adición indicada en `sesion.test.tsx`, o mover commits de otros trabajos.
- Hooks, carreras del puente GitHub, cambios de edición de clarificaciones, migraciones, dependencias, workflows del PR, ARCOP completo, nuevo guard de cliente, migración a Inertia o automatización del recifrado.
- Tocar `.env`, credenciales, llaves, los scripts del arquitecto, `base.txt` o la evidencia de rondas anteriores. Editar a mano la evidencia nueva o su espejo.
- Docker, aumento de `CARGA_MAX_*`, anidar `carga-segura`, suites completas locales, PHPStan completo, `npm run build` local o un job nuevo de portal.
- Push, apertura de otro PR, merge o tag por el constructor. La intervención remota de esta ronda corresponde al arquitecto en el PR existente y queda sujeta a su acceso y autorización.

PLAN_LISTO
