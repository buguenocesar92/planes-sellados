<!-- crítica: claude (claude-opus-5-5), 2026-11-29T18:39:19-03:00 -->
Un paso no se puede ejecutar tal como está escrito: el primer commit falla porque intenta commitear archivos nuevos que git todavía no conoce. Además, dos comprobaciones dan verde aunque el cambio esté mal o incompleto. El enfoque de fondo está bien: una interfaz opcional aparte, sin tocar `BuscaTitulares`, una versión menor 1.27.0 y un test de reflexión que protege la compatibilidad. Las firmas que copia el test son las reales (`src/Privacidad/Contratos/BuscaTitulares.php:37,47`), `pint.json` usa el preset `laravel`, `phpstan.neon:5` es nivel 5, y `.superpowers/` está en `.gitignore:2`, así que la comparación del estado inicial con el final funciona.

## Objeciones

1. **El commit de la Tarea 1 falla (bloqueante).** `git commit --only -- <rutas>` solo acepta archivos que git ya sigue. `src/Privacidad/Contratos/DescribeComoSeBusca.php` y `tests/Privacidad/Ciclo/DescribeComoSeBuscaTest.php` son nuevos, así que git corta con `pathspec ... did not match any file(s) known to git`. Es un comportamiento conocido de git; no lo ejecuté.
   **Corrección:** justo antes del commit de la Tarea 1, agregar `git add -- src/Privacidad/Contratos/DescribeComoSeBusca.php tests/Privacidad/Ciclo/DescribeComoSeBuscaTest.php` y dejar el `commit --only` igual.

2. **La prueba del motivo del rojo (1.2) pasaría por cualquier fallo.** `grep -F "DescribeComoSeBusca"` siempre encuentra algo, porque la salida de Pest incluye el nombre del archivo de test, `DescribeComoSeBuscaTest.php`. Daría 0 con un error de sintaxis, con un `use` mal escrito o incluso con todo en verde.
   **Corrección:** buscar el mensaje exacto y contarlo:
   `... 2>&1 | grep -cF 'Interface "Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca" not found'`, y exigir además `grep -F 'Class "Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca" does not exist'`. También conviene comprobar en la misma salida que el resumen dice `2 failed, 1 passed`.

3. **La verificación de la Tarea 2 da verde con un solo archivo editado.** `grep -F X CHANGELOG.md docs/privacidad/modulo.md` sale con 0 si cualquiera de los dos contiene el texto, así que `modulo.md` podría quedar sin tocar. Además, la tarea no tiene rojo.
   **Corrección:** cambiarla por `grep -qF "DescribeComoSeBusca" CHANGELOG.md && grep -qF "DescribeComoSeBusca" docs/privacidad/modulo.md && sed -n '/## \[Sin publicar\]/,/## \[1.26.0\]/p' CHANGELOG.md | grep -qF "1.27.0"`. Antes de editar, correrla con `verificar.sh ... 2 --rojo` para que falle.

4. **El CHANGELOG dice «nada que hacer al subir», y para algunos adoptantes no es cierto.** El alias deprecado de muni-ui es una interfaz vacía (`laravel-muni-ui-arcop/src/Filament/Privacidad/Contratos/BuscaTitulares.php:15`). Pero la interfaz original sí exigía `comoSeBusca()` (commit `1e8d45d`, según el propio diagnóstico; NO VERIFICADO por mí). Los buscadores escritos contra esa versión ya tienen ese método, aunque no implementan `DescribeComoSeBusca`. Cuando el plan hermano cambie a `instanceof`, su texto de ayuda se reemplazará sin aviso por el texto por defecto.
   **Corrección:** cambiar la frase del CHANGELOG por algo como: «Si el buscador de tu sistema ya define `comoSeBusca()`, agrega `implements DescribeComoSeBusca`; si no, desde la próxima muni-ui el alta mostrará el texto por defecto». Poner la misma advertencia en `docs/privacidad/modulo.md`. Avisar al plan hermano que decida si usa también `method_exists` como respaldo durante una versión.

5. **Cita falsa sobre el estilo de commits.** El plan dice que «`CLAUDE.md` §5 exige Conventional Commits», pero el `CLAUDE.md` del repo no tiene §5 ni esa regla. El historial usa frases en español sin prefijo (`9094868 versión 1.26.0: …`, `d4a14de documenta el filtro …`).
   **Corrección:** borrar esa línea del diagnóstico y usar mensajes como los del historial, por ejemplo `contrato opcional DescribeComoSeBusca para el texto de ayuda del buscador`. Sin ninguna atribución a la IA.

6. **Cita equivocada para «push y tag los hace César».** `README.md:297-301` habla del `.env.example`, no de publicar (lo leí: líneas 295-300). La fuente real es la sección «Cómo se publica» (punto 3) y «Qué NO hacer aquí» del `CLAUDE.md` del repo.
   **Corrección:** cambiar la cita en el diagnóstico y en «Fuera de alcance».

7. **Opciones de los escáneres sin verificar.** `red-team-fuzzer --base <sha>` y `universal-pattern-detector --with-semgrep --base <sha>` no aparecen en `~/bin` ni en `~/.local/bin`, y la regla global los documenta sin `--base` (NO VERIFICADO). Si `--base` no existe, el implementador recibe una salida distinta de 0 y no sabrá qué hacer.
   **Corrección:** agregar un paso previo `command -v red-team-fuzzer && red-team-fuzzer --help | grep -q -- --base`, igual para el otro escáner. Si no existe, usar la forma documentada `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`.

8. **Falta un plan B si Pint marca el test.** El test usa `ReflectionMethod` y `ReflectionClass` sin `use`, igual que otros tests. No sé si el preset `laravel` exige importarlas (NO VERIFICADO), y el implementador no tiene criterio para resolverlo.
   **Corrección:** después del verde, indicar: «si `pint --test` falla, correr `vendor/bin/pint <los 3 archivos>`, volver a correr el test y Pint, y commitear lo formateado». Así no improvisa.

9. **Menor: número de adoptantes inconsistente.** El plan dice 11 sistemas adoptantes; el `CLAUDE.md` del repo lista 12 consumidores (el CHANGELOG, en su línea 3, dice 11).
   **Corrección:** decir «los consumidores listados en CLAUDE.md (12)» o quitar la cifra.

CRITICA: OBJECIONES
