# Objetivo para arquitecto: tres MEDIUM de Strix en ferias-api-graneros

Fecha de investigación: 2026-10-26. Investigación de solo lectura; no se ha creado worktree ni modificado código.

## Evidencia y base

- Informe: `/home/cesar/Dev/reports/seguridad-octubre-2026/strix/ferias-api-pasada2-hallazgos.md`, run `ferias-api-graneros_b59f`, completed, tres MEDIUM (CWE-269, CWE-532, CWE-640).
- Repositorio: `/home/cesar/Dev/muni/ferias-api-graneros`.
- Referencia local `origin/develop`: `239ff938c79160349e492dfa5acb078aa4243a4c`; falta actualizarla mediante fetch autorizado antes de abrir un worktree exclusivo. No cambiar el checkout compartido, actualmente `feature/claude-api-inscripciones`.
- Los archivos de aplicación citados abajo son idénticos entre el checkout inspeccionado y ese `origin/develop`.
- Hay otro frente Redis independiente: worktree `.worktrees/redis-upload-progress`, rama `bugfix/claude-redis-upload-progress`, HEAD `2dfa568`. No mezclar su diff ni tocar sus planes.
- Aplicar `/home/cesar/.config-claude/skills/minimax-con-arquitecto-claude/SKILL.md`: plan sellado, MiniMax construye, revisión externa. Policies/auth son zona sensible: aprobación de respaldo provisional no habilita push.

## Coordinación de MiniMax y subagentes

El usuario pidió el máximo de subagentes. Usar subagentes MiniMax reales, sujetos a la capacidad y permisos existentes del pool; no llamar subagente a una tarea meramente escrita en una lista. Un único coordinador MiniMax conserva el plan sellado, asigna trabajo, registra los identificadores reales y logs de cada subagente, integra commits y presenta una sola revisión externa.

Al retomar, el host confirma tres workers activos: NO lanzar workers adicionales ni duplicar los frentes en curso. Encolar este frente hasta que haya capacidad; no cambiar límites de concurrencia, cuota ni seguridad para obtener más agentes. Cuando el coordinador tenga capacidad permitida, repartir los tres hallazgos por archivos disjuntos:

- Subagente autorización: `app/Policies/UserPolicy.php`, `app/Filament/Resources/UserResource.php`, sus páginas CreateUser/EditUser si hacen falta, `app/Support/GuardaDeRolAdministrador.php`, pivote de roles y únicamente los tests de escalada/policies/roles pertinentes.
- Subagente privacidad: `app/Listeners/RegistrarAcceso.php` y `tests/Feature/RegistroDeAccesosTest.php`.
- Subagente recuperación: `app/Providers/AppServiceProvider.php`, `bootstrap/app.php`, `app/Notifications/Auth/RestablecerContrasenaNotification.php` y los tests específicos de enlaces/Host/recuperación.

Si hacen falta cambios fuera de esas listas, el coordinador reasigna propiedad antes de editar. Ningún par de subagentes modifica el mismo archivo ni comparte una rama de tarea; el coordinador evita pruebas de BD simultáneas contra el mismo esquema. Los subagentes implementan tests y código conforme al plan sellado; no se autoaprueban. Usar el máximo de agentes que admita el pool al momento de ejecutar, sin exigir que todos estos tres trabajen simultáneamente cuando no haya slots.

Alcance de esta entrega: correcciones y validación locales, sin deploy, release, merge ni cambios de credenciales. El coordinador entrega evidencia y solicita revisión mediante la skill antes de cualquier publicación autorizada por el usuario.

## Diagnóstico 1: autorización de cuentas y asignación de roles

`app/Policies/UserPolicy.php:23-25` solo exige `create_user`; `:34-48` protege edición propia y cuentas con el rol literal `super_admin`, pero deja editar contraseña, correo y roles de cualquier otra cuenta, aunque tenga permisos que no tiene el actor. `delete()` (`:52-70`) comparte la limitación respecto al objetivo.

`app/Filament/Resources/UserResource.php:102-127` deshabilita solo la opción del superadministrador. Una cuenta delegada puede asignar un rol distinto con permisos superiores y tomar control de otra cuenta con privilegios superiores. El problema no se resuelve ocultando opciones.

`app/Support/GuardaDeRolAdministrador.php:40-58` y `app/Models/Pivots/AsignacionDeRol.php:24-39` ya interceptan escrituras de la relación `roles()`, incluido `sync()` usado por Filament, pero solo para el superadministrador. El nombre configurado del rol protegido se resuelve en `GuardaDeRolAdministrador::rolQueLoPuedeTodo()` (`:91-94`) y `UserResource::rolQueLoPuedeTodo()` (`:213-215`), mientras la policy tiene nombres literales.

`app/Filament/Resources/UserResource/Pages/CreateUser.php:13-21` y `EditUser.php:32-50` hoy solo auditan antes/después. Conservar esa auditoría y no registrar contraseñas.

### Contrato para especificar en el plan

No existe jerarquía de roles declarada. No inventar rangos por nombre: para un actor delegado, permitir administrar una cuenta y asignar un rol solo si los permisos efectivos del objetivo/rol están contenidos en sus permisos efectivos, además del permiso de la operación. Incluir permisos directos del objetivo, múltiples roles y guard. El superadministrador configurado mantiene su capacidad administrativa y la edición propia sigue denegada para delegados. Si el arquitecto elige una política más restrictiva debe documentar los flujos legítimos que afecta.

Mantener una validación de servidor que cubra `CreateUser`, `EditUser` y las escrituras de la relación existentes; el filtrado del Select es solo ayuda de interfaz. Validar antes de guardar contraseña/correo/roles y usar transacción donde la validación tardía pudiera dejar una cuenta creada o parcialmente editada. No ampliar el bypass sin usuario resuelto que ya usa consola/seeder.

### Regresión obligatoria

1. Actor con `create_user`/`update_user` y un objetivo NO superadministrador con un permiso que el actor no posee: `Gate` y el componente real `EditUser` deniegan; correo, hash de contraseña y roles del objetivo quedan iguales.
2. El mismo actor no puede crear una cuenta con ese rol ni asignárselo a otra mediante una petición Livewire manipulada; no queda cuenta huérfana ni escritura parcial.
3. El candado tampoco se omite mediante `assignRole()` o `roles()->sync()` con actor autenticado, como ya cubre el test del superadministrador.
4. Objetivo con varios roles y/o permiso directo superior queda protegido. Objetivo sin permisos o con permisos contenidos sigue editable; rol acotado sigue asignable. No bloquear toda gestión delegada para hacer pasar el caso negativo.
5. El superadministrador configurado sigue creando/editando y asignando roles; los casos de edición propia, último superadministrador y consola/seeder siguen pasando. Probar nombre configurado distinto de `super_admin`.
6. Si se modifica la autorización de borrado, cubrir también acción individual/masiva y evitar lotes parcialmente aplicados. No ampliar a un rediseño genérico del RBAC.

Tests existentes a conservar/ampliar: `tests/Feature/EscaladaDePrivilegiosTest.php`, `EscaladaDeRolesTest.php`, `CandadoDeRolAdministradorTest.php`, `UserResourceEliminacionTest.php`, `PoliciesDelPanelTest.php`.

## Diagnóstico 2: identificador suministrado en acceso fallido

`app/Listeners/RegistrarAcceso.php:39-47` persiste literalmente `Failed.credentials['email']` en `activity_log.properties.cuenta`, también para cuentas inexistentes y campos que contienen una contraseña tecleada por error. IP ya está resumida y no se debe degradar (`:63-74`).

El comportamiento inseguro está exigido por `tests/Feature/RegistroDeAccesosTest.php:27-35`: este test debe cambiar de forma explícita al nuevo contrato, no eliminarse. El test `:46-58` solo cubre la clave `password`, no una contraseña escrita dentro de `email`.

### Contrato para especificar en el plan

Seguir registrando un evento por acceso fallido con contexto mínimo. Sustituir el identificador literal por una huella estable con HMAC-SHA256 y clave derivada de `app.key`, normalizando correo válido con trim y minúsculas; no usar SHA256 sin clave ni truncar la dirección conservando dominio/localpart. Para dato ausente, no escalar ni registrar contenido arbitrario: hash nulo o campo omitido, según contrato explícito. No guardar otras credenciales ni inferir identidad a partir de una consulta a la base. Sin migración de datos ni borrado del historial existente en este frente.

### Regresión obligatoria

1. Correo válido de cuenta existente y de cuenta desconocida no aparece en claro en ninguna propiedad serializada; el evento sí existe.
2. `email` contiene un texto que parece contraseña: ni ese texto ni `password` aparecen en la actividad ni en logs auxiliares.
3. Intentos con mayúsculas/espacios normalizables producen la misma huella; correos distintos producen huellas distintas; cambiar clave de aplicación cambia la huella.
4. Credenciales sin email, null o un tipo malformado no producen excepción, ni vuelcan arrays completos; evento sigue registrándose.
5. Ingreso correcto/salida mantienen `causedBy`, `ip_hash` y clasificación mínima de dispositivo. No se agrega PII nueva.

## Diagnóstico 3: Host del enlace de recuperación

`app/Notifications/Auth/RestablecerContrasenaNotification.php:37-39` usa primero `$this->url`, que Filament rellena, y en el otro camino usa `Filament::getResetPasswordUrl()`. `app/Providers/AppServiceProvider.php:109-115` enlaza la notificación de Filament a la clase local. `:365-367` solo fuerza esquema HTTPS, no raíz/Host. `bootstrap/app.php:50-166` no activa TrustHosts.

`app/Support/Seguridad/ProxiesDeConfianza.php:52-55` ya rechaza el Host/Port de X-Forwarded-*; eso no valida el Host directo. No ampliar proxies de confianza.

### Contrato para especificar en el plan

En producción, construir el enlace firmado usando el origen canónico de `config('app.url')` ANTES de calcular la firma, tanto en la ruta Filament que rellena `$notification->url` como en la notificación directa de `User::sendPasswordResetNotification()`. No basta corregir el fallback de `toMail()` ni reemplazar el host después de firmar (invalidaría la firma). No hardcodear el dominio real. Si se introduce TrustHosts, indicar lista exacta y cómo siguen funcionando health checks, CLI, localhost y desarrollo; no confiar en todos los subdominios de forma accidental.

### Regresión obligatoria

1. Petición con Host ajeno genera rechazo antes de emitir correo O emite exclusivamente un enlace cuyo esquema, host y puerto coinciden con `APP_URL`. Nunca correo con destino al Host atacante.
2. Cubrir flujo real `Livewire::test(RequestPasswordReset::class)->call('request')` y flujo directo `sendPasswordResetNotification`; incluir caso `$notification->url` ya rellenado por Filament.
3. El enlace conserva el token, correo, expiración y firma válida; una petición GET real al enlace legítimo no responde 403 por firma inválida y permite el flujo de restablecimiento con un token de prueba válido.
4. Host legítimo y X-Forwarded-Host ajeno no cambian el destino. No confiar en más proxies para corregir el test.
5. Local/desarrollo siguen operativos; no leer ni copiar `.env` o secretos productivos a los tests.

Tests existentes: `tests/Feature/CorreoRestablecerContrasenaTest.php:39-76` comprueba ruta/firma como texto pero no el Host ni validez criptográfica; ampliar. Conservar `SecretosFueraDeLaColaTest.php` y suites de proxies, links firmados, producción, autenticación y MFA.

## Verificación que debe exigir el plan

- Test rojo antes del arreglo para los tres fallos; verde después. Salida real en `.superpowers/minimax/<slug>/verificacion.txt`.
- Solo DB aislada cuyo nombre termine en `_test`, sin configuración cacheada: `tests/bootstrap.php:11-26` aborta en caso contrario. `make test` usa `DB_DATABASE=sistema_test` (`Makefile:66-67`). No ejecutar RefreshDatabase contra la BD de desarrollo ni producción.
- Pest focalizado sobre las suites citadas; Pint y PHPStan según comandos del repo; ampliar suite si cambian contratos compartidos. Diferenciar fallos existentes del commit base con evidencia, sin declarar suite completa verde si no está.
- Ejecutar los escáneres requeridos por la skill antes de revisión, preservando privacidad de logs.
- Tres tareas separadas por hallazgo y commits locales; sin cambios de infraestructura, dependencias, credenciales, migraciones, despliegues o permisos de GitHub.
- No introducir patrón de diseño: son tres correcciones locales con contratos independientes, sin evidencia de que haga falta un framework nuevo.
- Entregar revisión externa y tratar policies/auth como zona sensible; no modificar planes sellados/revisiones para conseguir aprobación.
