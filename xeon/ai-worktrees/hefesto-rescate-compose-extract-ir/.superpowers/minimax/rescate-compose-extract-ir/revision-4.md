Apruebo la ronda 4. No encontré nada que bloquee el merge: el diff completo desde `0d95156d` cumple el plan sellado, y las dos correcciones de la revisión 3 siguen en su lugar.

**Revisión anterior**
- `ValidadorComposeExtractIr.php:336`: en modo fuente, `external` con un valor que no sea exactamente `false` (incluido un mapa) da `red_externa`. Lo cubren los casos «red external en mapa» y «red external false en fuente».
- `ValidadorComposeExtractIr.php:1061-1099`: `tmpfs` en forma de texto se convierte en lista y se le exigen `noexec`, `nosuid` y `nodev`. Lo cubren dos casos nuevos.

**Contra el plan**
- **Validador:** el orden de los motivos, la normalización de rutas, «toca el token», «comparte el espacio del par», los dos modos y las dos excepciones (`montajeExento` y `sinSecretoExento`) siguen las reglas 1 a 15. El modo renderizado exige `$secretos` y rechaza cualquier origen que no sea exactamente `$secretos.'/extract-ir-cliente'`.
- **Herramienta y preset:** los bloques se pegan tal como los da el plan. Si los marcadores están duplicados, ausentes o a medio aplicar, la herramienta sale con 1 sin escribir nada, y una segunda pasada no cambia el archivo. `preset.json` lleva `idempotente: false` y `comprobar` revisa solo el texto.
- **Tests que viajan:** los cambios 0 a 10 de `DespliegueEndurecidoTest` están, y las dos excepciones van por nombre exacto. El subproceso de `ComposeExtractIrGeneracionTest` corre los dos candados sobre el compose generado (mariadb y postgres) y sobre las siete alteraciones del plan, que deben fallar.
- **Seguridad:** no hay secretos en el código, nada sale a la red ni hay inyección (las órdenes van como arreglo). Los fixtures son sintéticos y el sha256 de cada uno lo vigila un test.
- **Alcance:** solo se tocan los archivos autorizados. `generador/`, `packages/`, los workflows y los otros compose quedan intactos.

**Evidencia en `verificacion.txt`, contrastada con el diff**
- Hay un rojo real por tarea: la Tarea 1 sale con 1 porque aún no existe el validador, la Tarea 2 con 21 fallidos y la Tarea 3 con 4.
- La verificación final se corrió de nuevo después del commit de la ronda 2:
  - Pest: 1649 aserciones, sin fallidos, omitidos ni incompletos.
  - PHPStan completo: `[OK] No errors`.
  - Pint: pasa.
  - gitleaks: revisó 6 commits, `no leaks found`.
  - fuzzer: 0 ALTO, 0 MEDIO.
  - detector de patrones: 0 ALTO, 0 MEDIO y 4 BAJO, que son tamaño de la clase y de los métodos.
- Todos los tests salen marcados como aviso (`!`), no como verdes. El texto que se alcanza a leer es un `file_get_contents(` cortado, lo que calza con los avisos de dotenv que el plan ya anotó porque el worktree no trae `.env`. No lo confirmé línea por línea. Como esos runs no usan `--fail-on-warning`, los avisos no cambian el código de salida.

**Observaciones menores (no piden cambios)**
- `tests/Generador/ComposeExtractIrGeneracionTest.php:600`: el test del Planificador pasa `'postgres'` como octavo argumento de `Proyecto`, cosa que el plan no traía. La desviación es necesaria: `presets/completo/Preset.php:108` solo agrega `aplicar-motor-db` con postgres, así que el test tal como venía en el plan fallaría siempre. La intención del test no cambia.
- `tests/Feature/DespliegueEndurecidoTest.php:164`: la nueva `rutaDelComposeEndurecido()` quedó entre el docblock del archivo y `composeEndurecido()`, de modo que ese docblock ahora se pega a la función nueva. Es solo cosmético.
- `ValidadorComposeExtractIr::bloque()` con `$proyecto` siempre lanza una excepción, porque llama a `motivo()` sin `$secretos`. Es un hueco del contrato del plan y hoy nadie lo usa así.

VEREDICTO: APROBADO
