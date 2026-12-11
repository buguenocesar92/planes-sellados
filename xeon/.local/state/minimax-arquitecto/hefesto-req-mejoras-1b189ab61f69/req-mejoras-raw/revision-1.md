No hay cambios que pedir. Revisé el diff y `verificacion.txt` contra el plan sellado.

**Tarea 1: `architect` escribe en crudo los datos (`generador/Consola/ComandoArquitecto.php`)**
- Las diez llamadas del contrato llevan `OutputInterface::OUTPUT_RAW`: los tres JSON (`--esquema-preguntas`, `--generar --json` y `--json`) y las siete líneas legibles con datos (Frontend, motivos, alertas, pendientes, Cloudflare, `Manifest:` y «Manifiesto escrito en …»).
- El encabezado `<info>Hefesto Architect …</info>` y el bloque `catch` siguen igual. El plan numera esas líneas una menos que el archivo real (el encabezado está en la 104, no en la 103), pero las diez llamadas son las del contrato.
- `tests/Generador/Nucleo/ArquitectoSalidaLiteralTest.php` es idéntico al archivo de apoyo del plan.
- `verificacion.txt` coincide con lo que pide el plan:
  - en rojo, los 2 casos fallan con `demo & co`, que es el bug que el plan describe;
  - en verde, 0 fallos en los 15 tests;
  - PHPStan da `[OK] No errors`.

**Tarea 2: el test del conmutador siempre aserta (`tests/Generador/CiDelNucleoTest.php`)**
- Se agregaron exactamente el comentario y `expect(JOBS_SOLO_EN_GITHUB)->toBeArray();` antes del `foreach`. No se tocó nada más.
- `sin-risky.sh` sale con 1 antes del cambio (1 test sin aserciones) y con 0 después (`0 sin aserciones`).

**Verificación final**
- `sin-risky` sobre `tests/Generador`: 579 tests y 0 sin aserciones.
- Pest: sin fallos, 5600 aserciones, que son las 5586 previas más las 14 nuevas.
- Pint con `--test`: `"result":"passed"`.
- `red-team-fuzzer`: 0 ALTO y 0 MEDIO, salida 0.
- `universal-pattern-detector`: salida 0, con solo 3 avisos BAJO de métodos largos que ya existían.
- Los warnings de Pest por `file_get_contents` vienen de que el worktree no tiene archivo de entorno. El plan los deja fuera de alcance.

**Alcance y seguridad**
- El diff toca solo los 3 archivos del plan, sin secretos y sin cambios ajenos. `archivos.txt` es la lista completa del repo, no la del diff.
- `OUTPUT_RAW` hace que el formateador de Symfony deje de interpretar etiquetas en los datos. La salida no se vuelve más peligrosa por eso.
- Commits: uno por tarea, en español, sin atribución a la IA.

VEREDICTO: APROBADO
