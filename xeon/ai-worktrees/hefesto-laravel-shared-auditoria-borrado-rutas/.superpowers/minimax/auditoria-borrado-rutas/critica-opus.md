VEREDICTO: CAMBIOS

# Crítica del plan `auditoria-borrado-rutas` (hefesto-laravel-shared, base 9681df1)

Diagnóstico verificado: `Bitacora.php:194-197` (ARCHIVOS), `:285-313` (borra tabla por tabla), `:581-640`
(`suprimirArchivos` pasa la ruta cruda a `exists`/`delete`), `:667-687`; `Consentimientos.php:76,98,213-233`;
`Solicitudes.php:229-246`; `Supresiones.php:197-302` (orden propagar → acoger → purga → anonimizar → desvincular);
`AplicarRetencion.php:151-248`. `ArchivoNoSuprimido` es `RuntimeException` sin constructor propio, así que
`parent::__construct($msg, 0, $previous)` es válido. El mensaje y el log del diseño no llevan la ruta: solo motivo y
`tabla.columna`.

## BLOQUEANTE

### B1. La comprobación de enlaces simbólicos se desactiva en silencio en discos locales envueltos (driver `scoped`, clave `prefix` o `read-only`)
- Dónde: Diseño, `resolverEn()` (plan:123-126). Código: `vendor/laravel/framework/src/Illuminate/Filesystem/FilesystemManager.php:371-420`.
  `createFlysystem()` envuelve el adaptador en `PathPrefixedAdapter` cuando el disco tiene `prefix` (y el driver
  `scoped` siempre lo pone), y en `ReadOnlyFilesystemAdapter` con `read-only`.
- Qué falla: `$disco->getAdapter() instanceof LocalFilesystemAdapter` da `false` para esos discos, `resolverEn()`
  devuelve la ruta sin mirar el disco y el borrado sigue el enlace. La garantía «en disco local, nunca sale de la raíz»
  se cae en una configuración plausible: el propio plan recomienda confinar la evidencia a un directorio, y
  `'driver' => 'scoped', 'disk' => 'local', 'prefix' => 'privacidad'` es la forma idiomática de hacerlo en Laravel.
- Escenario: `privacidad.disco_evidencia` es un disco `scoped` sobre `local`, con `enlace → /fuera` dentro de la raíz.
  Una fila con `enlace/x` pasa forma y prefijo, y `delete()` borra `/fuera/x`.
- Corrección: decidir «local» de forma que falle cerrado. Por ejemplo, `resolverEn()` recibe también el nombre del disco
  y sigue `filesystems.disks.<n>.driver` (`scoped` → disco padre) hasta `local`. Si el adaptador no es local ni un
  remoto conocido (`AwsS3V3Adapter` y similares), se rechaza en vez de dejarlo pasar. Agregar al test de la Tarea 1 un
  caso con un disco `scoped` sobre un `local` temporal y el enlace de afuera.

### B2. En `Supresiones::aplicar()`, la ruta de respuesta solo se valida en su forma antes de propagar; el enlace simbólico se descubre después de destruir
- Dónde: Tarea 4, pasos 1 y 2 (plan:886-893). Código: `Supresiones.php:255-301`.
- Qué falla: `RutaDeEvidencia::opcional($respuestaPath)` aplica forma y prefijo. `exigirRutasValidas($titular)`, al
  principio del `try`, lee las rutas YA guardadas, y la de respuesta todavía no está en la base: la escribe `acoger()`
  dentro de la transacción. La resolución contra la raíz del disco de esa ruta ocurre recién en `desvincular()`, que es
  lo último de la transacción. Para entonces ya pasaron `propagar()` al maestro y `purgarDatosSensibles()` del
  adoptante, que borra archivos y no vuelve con el rollback.
- Escenario: el funcionario manda `respuestas/x.pdf`, donde `respuestas` es un enlace a otro directorio. Forma válida.
  El maestro suprime, la purga del adoptante borra sus archivos y `desvincular()` lanza `FUERA_DE_LA_RAIZ`. Resultado:
  rollback local con el titular «vivo» acá, suprimido en el maestro y con los archivos sensibles ya borrados. Es
  justamente el estado que la sección «Estado tras un rechazo» dice impedir.
- Corrección: antes de `propagar()`, resolver también `$respuestaPath` contra el disco con `resolverEn()`. Puede ser con
  un `exigirRutasValidas($titular, extra: [$respuestaPath])` o resolviendo el disco en `aplicar()` cuando la ruta no es
  null. Agregar al test de la Tarea 4 el caso de la ruta de respuesta bajo un enlace simbólico: maestro sin llamadas,
  solicitud en trámite y `supresion.fallida`.

## MENOR

- M1. Rojo esperado mal descrito en la Tarea 2 (plan:662-664). Con disco local, `exists('')` da `true`: Flysystem
  `has()` cubre directorios y `''` es la raíz. Después `delete('')` no puede borrar un directorio (con `throw => false`
  devuelve `false`), así que hoy el caso de ruta en blanco falla con `ArchivoNoSuprimido` y no con
  `archivosNoEncontrados = 1`. Sigue en rojo, pero corregir la expectativa para que el constructor no la «arregle» por
  otro lado. Corolario: una ruta válida que apunta a un directorio también termina en `ArchivoNoSuprimido`, que es
  fallo cerrado. Vale un comentario.
- M2. Verificación final, paso MariaDB (plan:1244-1246). «Dejar el error literal en `verificacion.txt` y seguir»
  contradice «`verificacion.txt` no se edita a mano», y el `CLAUDE.md` del repo exige MariaDB antes de publicar. Cambiar a:
  si falla el entorno, `bloqueo.md` con el error, y la entrega no se aprueba hasta ese verde.
- M3. SemVer. La base publicada es 0.2.0 y la entrada lista «Cambiado (puede romper)». En 0.x eso exige al menos menor
  (0.3.0). La versión depende de que el carril hermano se fusione antes. Si esta rama se publicara sola, nada en su
  CHANGELOG impide un 0.2.1. Que la Tarea 6 agregue una línea: «requiere versión menor (0.3.0 o superior)».
- M4. TOCTOU. El razonamiento para dejarlo fuera de alcance vale (exige escribir en el disco de evidencia), y el doble
  chequeo en `suprimirArchivos()` hace que un cambio de fila entre `exigirRutasValidas()` y el borrado falle cerrado.
  Falta decir que en `AplicarRetencion` la ventana incluye la llamada HTTP al maestro. Si la fila cambia en esa ventana,
  `desvincular()` aborta la corrida después de propagar, igual que hoy. Documentarlo en el docblock de
  `exigirRutasValidas()`.

## NOTA

- N1. Nombre de rama `fix/auditoria-borrado-rutas` frente a `CLAUDE.md` del repo (§4: `bugfix/<ia>-<desc>`). El
  worktree ya existe; decidirlo al abrir el PR.
- N2. `\p{C}` incluye `Cn` (sin asignar) y `Co` (uso privado): un nombre con un emoji más nuevo que las tablas Unicode de
  PCRE se rechazaría. Es aceptable, porque falla cerrado y lo reporta con su motivo.
- N3. Que `RutaDeEvidenciaInvalida` herede de `ArchivoNoSuprimido` («se reintenta cuando el entorno se arregla») hace
  que quien reintente en bucle lo haga para siempre con una fila mala. El CHANGELOG lo cubre («corregir la fila»).
- N4. `./vendor/bin/pint --test` va sin `carga-segura`. Es liviano y no lo considero problema.
- N5. Reglas del flujo: 6 tareas, rojo y verde por tarea, `## Fuera de alcance` y `PLAN_LISTO` presentes; no toca
  archivos del carril hermano salvo el CHANGELOG.
