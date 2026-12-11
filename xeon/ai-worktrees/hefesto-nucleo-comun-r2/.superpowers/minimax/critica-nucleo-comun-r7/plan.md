## Datos de cliente: no

# nucleo-comun-r7: re-verificación por el constructor de los pasos que el arquitecto corrió a mano en r5 y r6

## Por qué existe este r7 (léelo primero)

- En r5 y r6 el arquitecto (dev-a3) corrió a mano cuatro pasos:
  1. la Tarea 2 de r5;
  2. el rojo de control de r6;
  3. el commit del test de r6 (`31e5cb19`);
  4. los escáneres finales de r5 y r6.
  Están declarados en el cuerpo del PR #212.
- dev-8a (3-dic) pide que toda la evidencia que se revisa la produzca el constructor. Este r7 **no agrega código**: vuelve a correr y registra esa evidencia. El commit `31e5cb19` se queda tal cual.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Diagnóstico

- El worktree no tiene `.env`. `HistorialDeTransicionesTest` necesita una APP_KEY: sin ella falla con `MissingAppKeyException` (`presets/modulos/comun/src/Estados/RegistrarTransicion.php:33`).
- El rojo de una versión anterior del código se hace **en el sitio**, con restauración garantizada por `trap`. Nunca en un worktree temporal con `vendor` enlazado: el autoload carga el código del worktree principal (falló así en r3 y en r6).
- `tests/Generador/Modulos/Comun/Arranque.php` en `7299ded4` es la versión anterior a r5, sin `registrarFuncionesSqlite()`. Con ella, `EsquemaCompletoEnSqliteTest` se salta y `--fail-on-skipped` sale con 1.
- La UDF de r5 está en `Arranque.php:118`, `preg_replace(..., $reemplazo, $texto)`.

## Patrones de diseño (Refactoring Guru)

No aplica: solo re-verificación.

## Reglas duras para el constructor

- **Sin cambios de código y sin commits.** Al terminar, `git status --short` tiene que salir vacío. Si un comando deja `Arranque.php` modificado, restáuralo con `git checkout HEAD -- tests/Generador/Modulos/Comun/Arranque.php` y anótalo en bloqueo.md.
- Antes de cada `verificar.sh` con Pest, exporta una APP_KEY efímera **solo en el entorno del proceso**: `export APP_KEY="base64:$(head -c32 /dev/urandom | base64)"`. Genera una nueva en cada corrida. No la escribas en el comando, en un archivo ni en un log.
- No crees ni leas `.env`. Los warnings de phpdotenv son cosméticos: lo que vale es la salida con `--fail-on-skipped`.
- Sin Docker, sin suite completa del repo y sin PHPStan completo. Los comandos van por `~/bin/carga-segura`, sin subir `CARGA_MAX_*` y sin envolverte a ti mismo.
- `verificacion.txt` solo se anexa.
- Si un comando no da el resultado esperado: bloqueo.md con la salida y PARA. No ajustes comandos.

## Tarea 1: r5 re-verificado (rojo sobre el Arranque anterior y suite de comun completa)

```bash
bash $S/verificar.sh nucleo-comun-r7 1 --rojo 'bash -c '"'"'trap "git checkout HEAD -- tests/Generador/Modulos/Comun/Arranque.php" EXIT; git checkout 7299ded4 -- tests/Generador/Modulos/Comun/Arranque.php && DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc7-rojo1 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/EsquemaCompletoEnSqliteTest.php --fail-on-skipped --fail-on-incomplete'"'"''
bash $S/verificar.sh nucleo-comun-r7 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc7-suite -- ./vendor/bin/pest tests/Generador/Modulos/Comun/CantidadRangoTest.php tests/Generador/Modulos/Comun/DineroYCantidadTest.php tests/Generador/Modulos/Comun/EsquemaCompletoEnSqliteTest.php tests/Generador/Modulos/Comun/HistorialDeTransicionesTest.php tests/Generador/Modulos/Comun/IdempotenciaTest.php tests/Generador/Modulos/Comun/IndiceDeBusquedaTest.php tests/Generador/Modulos/Comun/OutboxTest.php tests/Generador/Modulos/Comun/ParidadRegexpReplaceTest.php tests/Generador/Modulos/Comun/TenantArquitecturaTest.php tests/Generador/Modulos/Comun/TenantTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-comun-r7 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc7-throws -- ./vendor/bin/pest tests/Generador/Modulos/Comun/ThrowsResuelveClasesDelModuloTest.php --fail-on-incomplete'
```

Salto esperado (declarado): en el tercer comando, el caso «reproduce el registro de Pest…» de `ThrowsResuelveClasesDelModuloTest` (r4, a propósito). Por eso ese comando no lleva `--fail-on-skipped`.

Criterios de aceptación:
- El rojo sale distinto de 0 porque los casos se saltan (la salida lo muestra), no por un error de arranque, y `Arranque.php` queda como en HEAD.
- La suite sale con 0: ningún caso saltado ni fallido, y aserciones mayores que 100 (r5 dio 125, más los 10 de paridad).
- `ThrowsResuelve…` sale con 0.

## Tarea 2: r6 re-verificado (rojo de control y verde de paridad)

```bash
bash $S/verificar.sh nucleo-comun-r7 2 --rojo 'bash -c '"'"'trap "git checkout HEAD -- tests/Generador/Modulos/Comun/Arranque.php" EXIT; sed -i "s/\$reemplazo, \$texto);/\$reemplazo, \$texto, 1);/" tests/Generador/Modulos/Comun/Arranque.php && grep -q "\$texto, 1)" tests/Generador/Modulos/Comun/Arranque.php && DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc7-rojo2 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/ParidadRegexpReplaceTest.php --fail-on-skipped --fail-on-incomplete'"'"''
bash $S/verificar.sh nucleo-comun-r7 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc7-verde2 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/ParidadRegexpReplaceTest.php --fail-on-skipped --fail-on-incomplete'
```

Criterios de aceptación:
- El rojo sale distinto de 0 por casos de la tabla. El arquitecto obtuvo 7 de 10 fallidos; si es otro número, distinto de 0, anótalo.
- `Arranque.php` queda como en HEAD.
- El verde sale con 0: 10 casos pasados, ninguno saltado.

## Verificación final

- `bash $S/verificar.sh nucleo-comun-r7 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh nucleo-comun-r7 final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh nucleo-comun-r7 final 'test -z "$(git status --short)"'`

## Revisión

Va junto con r2, r5 y r6, en zona sensible: queda PROVISIONAL hasta la confirmación de Opus del 6-dic, que tiene que mencionar los cuatro pasos manuales del arquitecto en r5 y r6 y esta re-verificación. Crítica del plan omitida (ARQ_CRITICA_PLAN=0): no hay código nuevo.

## Fuera de alcance

- Cualquier cambio en `tests/`, `presets/` o `database/`.
- Reescribir o borrar la evidencia de r5 y r6.

PLAN_LISTO
