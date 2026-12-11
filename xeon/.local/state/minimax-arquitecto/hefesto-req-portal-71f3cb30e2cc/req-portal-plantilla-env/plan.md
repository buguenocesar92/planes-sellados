# Plan: req-portal-plantilla-env, la plantilla nombra las claves del módulo requerimientos

## Diagnóstico

Al traer develop (e6732e1f) a `feature/req-portal` (#197, merge f3eb1ef0), falla «Pint + Pest» en `tests/Generador/LosConfigDeLosPresetsEstanEnLaPlantillaTest.php:31`. Es un candado de develop (53d19375): toda clave que un config de preset lee con `env()` tiene que estar nombrada en `.env.example`, y basta un comentario.

`presets/modulos/requerimientos/config/requerimientos.php:12-37` lee 12 claves `REQUERIMIENTOS_*` que la plantilla no nombra. La CI lista las 12 en el job 144864299122.

El arreglo sigue el patrón de 53d19375: un bloque de solo comentarios en `.env.example`, a continuación del bloque de hashing (después de la línea `#   ARGON_THREADS`, línea 137). Su texto exacto está en `bloque.txt`, en esta carpeta. No lleva valores, solo nombres y para qué sirven.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Es documentación de la plantilla.

## Entorno

- Por regla de Brain (4-dic), lo ejecuta un script determinista sin modelo: `ejecutar.sh`, en esta carpeta.
- `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Pest pasa por `~/bin/carga-segura`.
- Sin docker, sin gh, sin push y sin red. No se leen ni se crean `.env`. `.env.example` es la plantilla versionada y no tiene secretos.

## Tarea 1: la plantilla nombra las 12 claves

1. Rojo, antes de tocar nada:
   `bash $S/verificar.sh req-portal-plantilla-env 1 --rojo '~/bin/carga-segura req-portal -- ./vendor/bin/pest tests/Generador/LosConfigDeLosPresetsEstanEnLaPlantillaTest.php'`. Se espera `rojo=1 exit=1`, y la causa debe aparecer con los colores quitados: `REQUERIMIENTOS_GITHUB_TOKEN (modulos/requerimientos/config/requerimientos.php)`.
2. Se inserta `bloque.txt` justo después de la única línea que empieza por `#   ARGON_THREADS `. Luego se comprueba:
   - el diff de `.env.example` solo agrega líneas (`git diff --numstat` da `N\t0`, con N igual a las líneas de `bloque.txt`);
   - toda línea agregada está vacía o empieza por `#`.
3. Verde: el mismo comando sin `--rojo`, más `tests/Feature/EnvExampleCompletoTest.php` → exit 0.
4. Commit: `git -c core.fsmonitor=false commit --only -m "fix(plantilla): nombra las claves que lee el módulo requerimientos" -- .env.example`. Sin atribución a IA.

## Verificación final

- `bash $S/verificar.sh req-portal-plantilla-env final 'test -z "$(git status --short --untracked-files=all)" && test "$(git diff --name-only HEAD~1 HEAD)" = .env.example'`
- `bash $S/verificar.sh req-portal-plantilla-env final 'red-team-fuzzer --base HEAD~1 .'`

## Solo arquitecto

Push sin `--force` a `feature/req-portal`, y el final estricto de #197: `final-estricto.sh 197 <HEAD>`, con los 9 obligatorios en pass y solo Cosign y Provenance en skipping.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
Sin docker. Prohibido subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO. verificacion.txt es solo de anexar.

## Fuera de alcance

- El config del módulo y el candado.
- Cualquier otra clave de la plantilla.

## Crítica

agy sin sesión, 4-dic. Codex no tiene cuota hasta las 05:48 (la crítica que se lanzó a las 03:46 devolvió «usage limit», ver `critica-codex-20261204T*.md`). dev-8e autorizó correr ya el script determinista, porque el carril es solo de comentarios y no es zona sensible. La crítica de Codex se hace post hoc a las 05:48, antes de `revisar`, y sus objeciones se corrigen en un rN. Se sella con `ARQ_CRITICA_PLAN=0`.

Base: `feature/req-portal` después de traer develop f3d90398 (#206), merge b2356ada.

## Datos de cliente: no

PLAN_LISTO
