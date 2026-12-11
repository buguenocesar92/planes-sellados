# seg-telefono — el número de Seguridad Municipal es el configurable (1511), nunca un 1402 escrito a mano

Worktree `/home/cesar/ai-worktrees/seg-telefono`, rama `bugfix/telefono-1511-configurable` desde `origin/develop` @ `4186de02`. Sin push. Decisión de César (30-nov, vía dev-ec): «1511 es el número de seguridad; hay que corregirlo donde esté el otro». El 1402 es incorrecto.

## Diagnóstico

- La fuente del número es `App\Support\Publico\TelefonoDeEmergencia`, que se usa con `app(TelefonoDeEmergencia::class)->numero()`. Su orden es:
  - si existe la fila `ajustes.emergencia.telefono`, manda esa fila; si la fila está en `null`, no se muestra número;
  - si no hay fila, vale `config('denuncia.emergencia.telefono')` (env `EMERGENCIA_TELEFONO`, `1511` por defecto, `config/denuncia.php:58`).
  - Valida el valor al leer: solo dígitos con un `+` inicial opcional. La usan la app React de denuncia y el panel (`InterruptoresDelSistema.php:293-321`).
  - En producción no hay fila y la configuración da `1511` (leído el 30-nov, sin cambios).
- Las vistas Blade públicas escriben **1402 a mano**:
  - `resources/views/sitio/portada.blade.php:50`
  - `resources/views/sitio/preguntas-frecuentes.blade.php:7,52,56,90,140`
  - `resources/views/consulta/formulario.blade.php:59-63`
  - `resources/views/consulta/resultado.blade.php:148`
  - `resources/views/components/sitio/error.blade.php:21`
  - Además: `app/Http/Controllers/Sitio/PreguntasFrecuentesController.php:16` (docblock), docs, manual, `demo/guiones/c00-portada.mjs` y tests (`tests/Feature/Publico/DisenoDeLaConsultaTest.php`, `tests/Feature/Sitio/PortadaTest.php`, `tests/Feature/Sitio/PreguntasFrecuentesTest.php`).
  - Hay 42 líneas con `1402` como palabra fuera del CHANGELOG (`grep -rnw 1402 --exclude-dir={vendor,node_modules,.git,build} -I .`).
- Los otros números del sitio (133, 132, 131, 134) son de servicios nacionales y **no** se tocan.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: las vistas leen una fuente única que ya existe.

## Tarea 1 — Las vistas muestran el número configurable

1. **Tests primero (rojo).** Test nuevo: `tests/Feature/Sitio/TelefonoDeSeguridadEnLasVistasTest.php`. Para cada página:
   - la portada (`/`), preguntas frecuentes (su ruta: búscala en `routes/web.php`) y `/consultar` (GET);
   - el resultado de la consulta en el caso «máximo de datos agregados», que usa `resultado.blade.php:148` (reutiliza los helpers de los tests de `/consultar/dato` que ya existen);
   - una página de error que use `components/sitio/error.blade.php` (un 404 público del sitio).

   Probar:
   - **(t1)** Con un valor configurado distinto del por defecto, fijado como lo hacen los tests de `TelefonoDeEmergencia` (búscalos con `grep -rln TelefonoDeEmergencia tests`), por ejemplo `+56722471511` o `1511`: el HTML contiene el número y `href="tel:<el mismo número>"`, y **no** contiene `1402`.
   - **(t2)** Sin fila, vale la configuración: aparece `1511` y `tel:1511`.
   - **(t3)** Con la fila en `null` (el administrador lo dejó vacío), la frase del teléfono municipal **no** aparece, no hay un `tel:` vacío y la página no se rompe. Los números nacionales (133 y demás) siguen presentes.

   Actualizar las aserciones de 1402 en `DisenoDeLaConsultaTest.php`, `PortadaTest.php` y `PreguntasFrecuentesTest.php` al número configurado: el valor por defecto `1511` o, mejor, el de `TelefonoDeEmergencia`.

   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-telefono 1 --rojo '~/bin/carga-segura seg-telefono-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-telefono tests/Feature/Sitio/TelefonoDeSeguridadEnLasVistasTest.php tests/Feature/Sitio/PortadaTest.php tests/Feature/Sitio/PreguntasFrecuentesTest.php tests/Feature/Publico/DisenoDeLaConsultaTest.php'`

2. **Implementación.** En cada vista, obtener el número con `@inject('telefonoDeSeguridad', 'App\Support\Publico\TelefonoDeEmergencia')` y `$telefonoDeSeguridad->numero()`. Si una vista se renderiza varias veces por página, usar un view composer. En cada lugar donde hoy dice `1402`:
   - mostrar `{{ $numero }}` con `href="tel:{{ $numero }}"`;
   - envolver la frase en `@if ($numero)`. Si es `null`, omitir solo esa frase o ese elemento, sin dejar texto colgando. Revisa la gramática de cada frase.
   - Comentarios Blade (`{{-- … --}}`) y el docblock del controlador: decir «el teléfono configurable de Seguridad Municipal (`TelefonoDeEmergencia`, 1511 por defecto)», sin `1402`.
   - **No** cambiar estilos, clases, estructura ni el resto del texto.

Verificación (verde): el mismo Pest sin `--rojo`.

Commit: `fix(sitio): el teléfono de Seguridad Municipal sale del ajuste configurable (1511), no de un 1402 escrito a mano`.

## Tarea 2 — Docs, manual, demo: 1511

Reemplazar `1402` por `1511` en `docs/**` (manual, catálogo, mapa funcional `.md` y `.json`, `capturas.manifiesto.json`, `TRASPASO.md`, `PENDIENTE.md`, planes y specs) y en `demo/guiones/c00-portada.mjs`. Revisar cada ocurrencia: si en algún lugar `1402` **no** es el teléfono (por ejemplo, parte de un id o de una coordenada), dejarlo y anotarlo en `reporte.md`. En `PENDIENTE.md` o en `docs/manual/funcional/defectos-encontrados.md`, donde se cita el defecto «FAQ sin 1402», agregar la corrección «(el número correcto es 1511, decisión de César 30-nov)» en vez de reescribir la historia.

CHANGELOG, «Sin publicar → Corregido»: una línea con «el sitio público mostraba 1402; ahora muestra el teléfono configurable (1511)». Esta línea es la única ocurrencia de `1402` que se permite.

Verificación:
- `verificar.sh seg-telefono 2 'test "$(grep -rnw 1402 --exclude-dir={vendor,node_modules,.git,build,storage} -I . | grep -v "^./CHANGELOG.md:" | grep -v "defectos-encontrados.md\|PENDIENTE.md" | wc -l)" = 0'`. Las dos excepciones son solo las líneas históricas anotadas; si quedan otras, que sean las justificadas en `reporte.md`, y en ese caso ajustar el comando para excluirlas por archivo.
- `verificar.sh seg-telefono 2 '~/bin/carga-segura seg-telefono-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-telefono tests/Feature/DocumentacionAlDiaTest.php'`

Commit: `docs: el teléfono de Seguridad Municipal es el 1511`.

## Verificación final

- `verificar.sh seg-telefono final '<el Pest de la Tarea 1>'`
- `verificar.sh seg-telefono final '~/bin/carga-segura seg-telefono-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-telefono final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

Sin vendor: `~/bin/carga-segura seg-telefono-composer -- composer install --no-interaction --prefer-dist`. No subir `CARGA_MAX_TRABAJOS`. No correr la suite completa. Comandos en primer plano.

## Fuera de alcance

El valor en producción (no se toca), los números nacionales, `TelefonoDeEmergencia`, la app React, Android, estilos, push, PR y merge.

## Crítica del plan

Cambio acotado con decisión ya tomada; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
