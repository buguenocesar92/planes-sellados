# Lecciones del carril 1 que todo plan nuevo debe respetar

Salieron de errores reales del plan del botón. Un plan que las ignore vuelve a fallar en revisión.

1. **`Blade::render()` reinicia `@once`**: cada render en un test trae el `<style>` completo del componente. Una
   aserción negativa (`not->toContain`) sobre el HTML completo choca con las cadenas del CSS. Quitar el `<style>` antes
   de comparar.
2. **Una prop nueva no puede llamarse como un atributo HTML** (`target`, `type`, `name`, `title`, `value`, `label`…
   salvo que ya sea prop): Blade se lo traga y el atributo deja de llegar al elemento, sin error.
3. **Los consumidores internos existen.** Antes de cambiar un componente, buscar quién lo usa dentro del paquete
   (`grep -rn '<x-hefesto::NOMBRE' resources/views src`) y qué tests leen su FUENTE con expresiones regulares (por
   ejemplo `tests/AjustesDeCuentaTest.php` lee el `$base` de `button.blade.php`). Citar esos archivos en el plan.
4. **`aria-disabled` lo usan los consumidores** como estado propio (enfocable, con sus colores). Ninguna regla genérica
   del kit puede repintar `[aria-disabled]`.
5. **Nunca `disabled` sobre un control enfocado** (ni vía `wire:loading.attr="disabled"`): el foco cae al `<body>`.
   El kit usa `aria-disabled` + bloqueo del clic.
6. **Nada automático sobre `type="submit"` ni sin objetivo**: en Livewire 4 un `wire:loading` sin `wire:target`
   reacciona a cualquier petición del componente (un `wire:poll` lo dispara).
7. **`style` en línea gana a las clases.** Muchos componentes escriben propiedades en el atributo `style`; una regla
   del `@once` solo les gana con `!important`. Decir en el plan cuál de las dos cosas se hace.
8. **Evidencia:** cada comando de verificación va con `bash $S/verificar.sh <slug> <N|final> [--rojo] '<comando>'`.
   La verificación final incluye siempre: suite completa `vendor/bin/pest --compact` (por `~/bin/carga-segura <nombre>
   --`), `./vendor/bin/phpstan analyse --memory-limit=2G`, `vendor/bin/pint --test`, `red-team-fuzzer .` y
   `universal-pattern-detector --with-semgrep .`.
9. **Navegador:** banco estático en `build/` + script Playwright (`.venv-a11y/bin/python`), patrón de
   `tests/navegador/boton-estados.py` y `tests/BotonEstadosNavegadorTest.php`: dos hojas × dos temas, escritorio
   (1440) y teléfono (390), teclado, `reduced_motion`, capturas, cada navegador cerrado en `finally`, y un
   `TimeoutError` cuenta como fallo. Si hay Livewire de por medio, banco con Livewire real como
   `tests/navegador/boton-estados-livewire.{php,py}`. Si algo no funciona en el banco, el constructor escribe
   `bloqueo.md`; no improvisa otra técnica.
10. **Un banco sin ventana no es un navegador con ventana**: no tabular fuera del documento y esperar volver con
    Shift+Tab (Firefox 159 no vuelve). Poner el foco explícito.
11. **Contrato de diseño (`DESIGN.md`)**: §1 ningún color literal, solo `var(--hf-*)`; §7 el CSS viaja en el `@once`
    del componente con `<style{!! \Hefesto\Ui\Support\Nonce::attr() !!}>`; §10 solo directivas que existan en
    Livewire 3 y 4. Ningún componente emite `<script>`: la interactividad es Alpine (el que trae Livewire).
12. **Texto de interfaz en español, simple, de pyme**; código, props y clases en inglés salvo donde el kit ya usa
    español. WCAG 2.2 AA: contraste 4,5:1 texto y 3:1 UI, foco visible, 44 px táctil, color nunca solo, movimiento
    reducido.
13. **Fuera de alcance explícito** y sin push/PR/merge (los hace el arquitecto). `.githooks/` no se toca.
14. **Prohibiciones del entorno (1-dic, por un incidente en otra sesión):** todo plan lleva la sección «Prohibiciones
    del entorno»: motor de pruebas fijo (Pest + Testbench + SQLite en memoria), nada de `docker`/`podman` ni
    inspeccionar contenedores o procesos ajenos, no leer entorno ni credenciales de otros, nunca editar
    `verificacion.txt` a mano; si algo lo exige, `bloqueo.md`. Antes de `revisar`, el arquitecto busca
    `docker`, `inspect` y `_PASSWORD` en el diff, los logs del constructor y `verificacion.txt`.
15. **Crítica del plan (1-dic noche):** mientras no exista el envoltorio seguro de crítica con Gemini (lo hace dev-86
    con bwrap) y DeepSeek siga sin saldo, se sella con `ARQ_CRITICA_PLAN=0` y el plan lleva, al final del contexto, la
    línea: «Sellado sin crítica externa: DeepSeek sin saldo y la crítica con Gemini aún no está cableada en el
    arnés (encargada a dev-86). Revisó solo el arquitecto.»
16. **Evidencia remota (2-dic, coordinador general + tooling; no es decisión de César).** El verde y el final que
    dependen del CI de GitHub usan este comando literal (P = número de PR), hasta que exista `scripts/verificar-pr.sh`:
    `gh pr checks P -R buguenocesar92/hefesto-laravel-ui --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/hefesto-laravel-ui --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks P -R buguenocesar92/hefesto-laravel-ui --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"`
    HEAD empujado antes; esperar a que aparezcan los checks tras el push; un rojo remoto solo con checks terminados;
    nunca `gh pr checks` a secas como verde (sale 0 con cancelados y con sha viejo).
17. **Bloques interrumpidos (2-dic, coordinador).** En todo plan, en «Prohibiciones del entorno»: «Si verificacion.txt
    tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.» Cortar un
    constructor solo sin `verificar.sh` vivo; antes de relanzar, contar inicios = fines; si no, r2 sin relanzar.
18. **Scripts de evidencia por carril, nunca copiados con sed (2-dic).** Copié `final-foco-r2.sh` a S3 y a bancos con
    un `sed '/verificar.sh.* 1 /d'` que no borró nada (las líneas usan `"$V"`): anexó pruebas del foco como tareas 1 y 2
    y dejó dos slugs bloqueados para siempre (r2 en ambos). Cada script de evidencia se escribe para su carril, y antes
    de lanzarlo se lee con `grep verificar` que cada comando sea literal de ESE plan.
19. **Contar motores en las aserciones PHP (2-dic).** Acotar los navegadores en CI sin escalar los conteos «× 2
    navegadores» de los tests PHP rompe 16 de 18 bancos. Un plan que cambie motores lista también las aserciones que
    los cuentan.
20. **Lanzadores `claude -p` con tiempo de Bash largo (2-dic, tooling).** Todo constructor headless exporta
    `BASH_DEFAULT_TIMEOUT_MS=3600000` y `BASH_MAX_TIMEOUT_MS=3600000`: la Bash del constructor corta a los 10 min y
    `verificar.sh` esperando cupo en carga-segura dejaba un «inicio» sin «fin». Un script de backoff ya en marcha no se
    edita (bash lo lee a medida que avanza): se aplica al próximo lanzamiento.
21. **Nada de marcadores en comandos de verificación (2-dic).** Un plan con `gh run view R …` o `gh pr checks P …` es una
    trampa: quien lo corra literal deja un rojo eterno. Los planes llevan el número real o dicen «el arquitecto lo
    agrega al re-sellar», nunca un marcador dentro de un comando `verificar.sh`. Y antes de registrar evidencia remota
    de una corrida, esperar a que termine y mirar su conclusión fuera de verificar.sh.
22. **Una guarda de CI tiene que exigir al menos un check (2-dic).** `! … | grep -vqxE "pass|skipping"` da verde con la
    lista vacía («no checks reported», por ejemplo con Actions bloqueado), y mi script registró un final que salió 1. La
    guarda vale si `b=$(gh pr checks … --json bucket …)` no está vacía y todas sus líneas son pass o skipping.
23. **Final remoto nuevo (dev-8a/dev-b6, 2-dic), solo en planes nuevos.** El viejo daba verde con buckets vacíos o con
    403. En los planes va dentro de `verificar.sh '…'`, así que las comillas internas son dobles:
    `… && b="$(gh pr checks P -R buguenocesar92/hefesto-laravel-ui --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"`.
    `P` es solo para el borrador: el arquitecto pone el número real antes de sellar (lección 21). En los sellados, al
    pedir el merge confirmar que el log del final muestra la lista de checks.

24. (3-dic, regla de dev-8a por un verde falso de dev-da) Todo comando Pest de verificación lleva
    `--fail-on-incomplete` y `--fail-on-skipped`, salvo que el plan declare cada salto esperado con el nombre del test
    y el motivo. En el kit los saltos esperados en local son los bancos de navegador sin `.venv-a11y`
    (`markTestSkipped('Sin .venv-a11y …')`), que CI mide con `--group=bancos --fail-on-skipped`. Al sellar cada
    borrador: o se declaran esos saltos por nombre, o el comando local excluye el grupo (`--exclude-group=bancos`)
    y lleva `--fail-on-skipped`; cuidar que el filtro no deje «No tests found» (lección de la Tarea 5 de bancos).
    Antes de pedir merge: ningún bloque verde con «(0 assertions)» (patrón exacto con paréntesis; «0 assertions» a
    secas casa dentro de «1710 assertions»). Script: scratchpad/cero-aserciones.py.

25. (3-dic) `vendor/` de un worktree nunca como enlace simbólico a otro worktree: Pest resuelve la raíz y
    `tests/Pest.php` desde el `vendor` real, así que corre contra el otro árbol («A facade root has not been set»,
    o peor, un verde ajeno). Siempre `cp -a` (por carga-segura). Antes de sellar: `test -L vendor` debe fallar.

26. (3-dic, regla de dev-8e) ARQ_CRITICA_PLAN=0 solo se usa en cambios exclusivamente de documentación, declarándolo en
    el PR. Una objeción real se corrige (rN si ya hay algo construido); una falsa se responde en el plan y se pide
    crítica a OTRA casa. Tres planes sellados sin crítica (foco r3, linea-original, densidad) tuvieron objeciones de
    fondo en la crítica retroactiva.
27. (3-dic) El final remoto debe exigir que el job de bancos esté en `pass`, no `skipping`: `pass|skipping` en todos
    los checks deja pasar un PR donde el banco nunca corrió. Agregar
    `test "$(gh pr checks P … --json name,bucket -q ".[] | select(.name == \"<job>\") | .bucket")" = pass`.
