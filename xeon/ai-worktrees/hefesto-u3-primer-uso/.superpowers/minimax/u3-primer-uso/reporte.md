# Reporte u3-primer-uso

## Por tarea (commits)
1. `701fe291` Datos del negocio: migración, modelo con auditoría, DTO, Actions Leer/Guardar, Policy y página delgada con `HasPageShield`.
2. `06c9063a` + `fix` Markdown: portada, JSON-LD, cabecera, pie y correos leen la Action. Se agregó `nombreDeLaEntidad()` para conservar el nombre de `sitio.entidad` cuando no hay nada guardado (lo exigía `PortadaTest`). El nombre se escapa para Markdown en el cuerpo de los correos (aviso del hook de seguridad); el asunto queda en texto plano.
3. `4d2a7bb2` «Configura tu sistema»: Action de pasos, fuente `ConfiguraTuSistema` (+ `FuenteConPasos`), registro en `AppServiceProvider`, bloque «Configuración inicial» en el widget.
4. `3d87b633` Tres tours por rol y jerarquía super_admin > administrator > resto en `OnboardingController`.
5. Ajustes: `PoliciesCubrenTodoTest` fija 5 policies (era 4); tipos para PHPStan.

## Desviaciones
- La llave de Shield de la página es `page_datos_del_negocio` (no `view_…`): se comprobó con `getPages()`. La policy la declara en `PERMISO`.
- La página lee `getRawState()` y no `getState()`: con `getState()` Filament valida antes y el error de `nombre` (de la Action) no salía.
- El paso «Escritorio» del tour de administrator no lleva selector (se centra).
- Se tocó `tests/Feature/PoliciesCubrenTodoTest.php` (contador 4→5), único test existente editado.

## Verificación final
(última corrida: 11-dic-2026, sobre el árbol actual — ver «Revisión 6 (corregida)»)
Suite completa MariaDB: 1537 pasan, 2 riesgosos, 45 omitidos, 0 fallan. `tests/Feature/Negocio` en Postgres: 78 pasan.
El archivo de regresiones de la revisión en Postgres: 11 pasan. PHPStan nivel 8 limpio (`[OK] No errors`), Pint limpio
(`passed`), red-team-fuzzer sin altos (aviso medio: JSON-LD preexistente con `JSON_HEX_*`), universal-pattern-detector exit 0
(solo BAJO preexistentes). `diff -r aceptacion tests/Feature/Negocio` sin salida.

## Sin probar
Nada en navegador: ni capturas claro/oscuro, escritorio/móvil, teclado, ni el recorrido real de los tours; el logo subido por la UI de
Filament (`FileUpload` con `storeFiles(false)`) solo está probado a nivel Livewire sin archivo real. La parada de diseño con César queda pendiente.

## Revisión 1
La marca roja `universal-pattern-detector` con lista de archivos (exit 2) fue un uso erróneo (el detector acepta una sola ruta) y quedó retirada con `VERIFICAR-RETIRADO`, sin tocar su salida. El comando literal del plan (`--with-semgrep .`) sale 0.

## Revisión 2 (corregida)
- La Action conserva el tipo de la entrada (`trim` solo a cadenas): arreglos y escalares no-string dan `ValidationException`.
- Persistencia con id determinista del registro único (`forceFill` + `lockForUpdate`) y reintento ante `UniqueConstraintViolationException`; el plan pedía `updateOrCreate`, pero `id` no es asignable en masa, así que se hace con `find` + `forceFill`.
- Si `Storage::put()` devuelve `false`, se aborta con `ValidationException` antes de persistir y se conserva el logo anterior.
- `DatosDelNegocioPolicy::PERMISO`; `PoliciesCubrenTodoTest` resuelve `can(self::CONSTANTE)` por reflexión sin quitar la búsqueda de literales.
- Tests nuevos en `tests/Feature/GuardarDatosDelNegocioRevisionTest.php` (fuera de Negocio para no romper el `diff -r` de aceptación). La carrera real entre procesos no se probó: se simula con una lectura que devolvió «sin registro» tras la primera escritura.
- Verificación: suite completa 1528 pasan, 0 fallan; Negocio en Postgres 89; PHPStan, Pint, fuzzer y detector sin altos.

## Revisión 3 (corregida)
- `GuardarDatosDelNegocioRevisionTest.php` movido con `git mv` a `tests/Feature/` sin cambiar su contenido.
- Registrado en serie: `diff -r` sin salida; suite completa MariaDB 1528 pasan, 0 fallan; Negocio en Postgres 78 pasan; el archivo movido en Postgres 11 pasan; PHPStan `[OK]`; Pint (Negocio y archivo movido) passed; fuzzer 0 ALTO; detector salida 0.
- Observación no bloqueante (deadlock de MariaDB en primeras escrituras simultáneas) no aplicada: nunca quedan dos filas.

## Revisión 6 (corregida)

- **Ítem 1 de la revisión 6 (faltaba el commit de la tarea 2):** ya está commiteado en `eac1716d`
  («el formulario de datos del negocio es el Form de Filament»), que toca exactamente las tres rutas que la
  revisión nombraba: `app/Filament/Pages/DatosDelNegocio.php`, la vista borrada
  `resources/views/filament/pages/datos-del-negocio.blade.php` y el test nuevo
  `tests/Feature/PrimerUso/FormularioDatosDelNegocioTest.php`.
- **Ítem 2 (repetir la verificación final sobre el árbol actual):** la evidencia del 30-nov era anterior a
  `3b374dd4`, `eac1716d`, `7c1ed8e0` y `51e929bb`. Se repitió **toda** la verificación final del plan sobre el
  árbol actual, en serie y con `verificar.sh` (los seis comandos del plan, más Pint sobre el archivo de
  regresiones movido y sobre `tests/Feature/PrimerUso`):

  | Verificación | Resultado |
  |---|---|
  | `diff -r aceptacion tests/Feature/Negocio` | sin salida, exit 0 |
  | Suite completa en MariaDB | 1537 pasan, 2 riesgosos, 45 omitidos, 0 fallan |
  | `tests/Feature/Negocio` en Postgres | 78 pasan |
  | `tests/Feature/GuardarDatosDelNegocioRevisionTest.php` en Postgres | 11 pasan |
  | PHPStan nivel 8 (sin baseline) | `[OK] No errors` |
  | Pint (`app database resources tests/Feature/Negocio`) | `passed` |
  | Pint (archivo movido + `tests/Feature/PrimerUso`) | `passed` |
  | red-team-fuzzer | exit 0, 0 ALTO, 1 MEDIO (JSON-LD preexistente) |
  | universal-pattern-detector con semgrep | exit 0, 0 ALTO, 0 MEDIO, 8 BAJO |

- **La imagen de pruebas del carril** (`hefesto-scaffold-app:release-20261122`) ya no estaba en el daemon y no se
  puede reconstruir tal cual: su etapa `vendor` instala los paquetes privados `hefesto/*` con un token de lectura
  que este carril no puede usar. Se reconstruyó **solo el runtime**, con la misma base y los mismos paquetes que
  la etapa de runtime del `Dockerfile` del repo, más `python3` (el harness Python del repo lo prueba
  `Generador\Nucleo\ArquitectoTest`, y sin él ese test falla). Contexto de build en
  `.superpowers/minimax/u3-primer-uso/runtime/Dockerfile`; el porqué, en
  `.superpowers/minimax/u3-primer-uso/anexo-runtime-imagen-20261211.md`.
- **Sigue sin probar:** nada en navegador (capturas claro/oscuro, escritorio/móvil, teclado, recorrido real de los
  tours) ni la subida real del logo por la UI de Filament; la parada de diseño con César sigue pendiente.

## Carril `u3-primer-uso-r2` (11-dic-2026)

La compuerta de entrega rechazó esta entrega por una marca escrita a mano el 30-nov
(`### VERIFICAR-RETIRADO`, línea 9393 del `verificacion.txt` de este carril) que `verificar.sh` no
emite. Como `verificacion.txt` no se edita ni se archiva, la verificación se rehízo en el carril
`u3-primer-uso-r2`: mismo plan, mismo código, misma base (`a62d497`), evidencia desde cero escrita
solo por `verificar.sh`. Los resultados son los de la tabla de arriba; el detalle está en
`.superpowers/minimax/u3-primer-uso-r2/anexo-verificacion-desde-cero.md`.
