# calidad-sin-herencia-muni: el árbol común del scaffold no arrastra identidad municipal

Decisión de César (1-dic, por el coordinador dev-8a): quitar del árbol vigente de hefesto-scaffold las clases heredadas
`gob-escudo` y `gob-bar`, y todo lo que se propague con ellas a los proyectos generados.

- Lugar de trabajo: worktree `~/ai-worktrees/hefesto-calidad-sinmuni`, rama `feature/calidad-sin-herencia-muni-20261201`,
  base `origin/develop` @ a62d497a.
- Va por PR normal a develop. No se toca la historia: nada de rebase ni de filter-repo.

**Crítica del plan: `ARQ_CRITICA_PLAN=0`.** No es zona sensible (no toca auth, permisos, datos personales, pagos, infra ni
migraciones). Cambia dos párrafos de documentación de skills y un dato de un test, y suma un test de regresión.

## Reglas para el constructor (obligatorias)

- **Prohibido** usar `docker`, `podman` o `docker compose`, e inspeccionar contenedores, procesos o servicios ajenos.
  **Prohibido** leer el entorno, los archivos de entorno o las credenciales de otros procesos, contenedores o repos.
- **Prohibido** editar `verificacion.txt` a mano. Solo escribe ahí `verificar.sh`.
- El motor de pruebas queda fijo: Pest, con `./vendor/bin/pest`. No se cambia ni se agrega otro. Si un comando no puede
  correr, se escribe `bloqueo.md` con la salida literal.
- **Prohibido** exportar, modificar o pasar `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` o cualquier `CARGA_MAX*`, y
  editar `~/bin/**`. La revisión busca `CARGA_MAX` en `verificacion.txt`.
- El constructor corre entero dentro de
  `/tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/pesado-8c.sh`, que lanza el
  arquitecto y tiene un candado flock. **Prohibido invocar `pesado-8c.sh` desde dentro**: se bloquearía. Lo pesado va
  por `~/bin/carga-segura`. Prohibido usar nice o ionice.
- Prohibido editar `aceptacion/` y `~/.claude/skills/**`. El test de aceptación se copia **literal** con `cp`.
- **No** tocar la rama `feature/a0-entidad-muni` (logo-graneros.png). No se fusiona ni se borra: lo decide César.
- No se tocan `.githooks`, `.github/`, `composer.*`, `package*.json`, `phpstan.neon`, `phpunit.xml`, `CHANGELOG.md`
  histórico (solo se agrega una entrada nueva arriba) ni `docs/superpowers/` (no viaja, `Exclusiones.php:97`).
- El `--rojo` y el verde de una tarea se registran con el comando literalmente idéntico.
- Commits en español, sin `Co-Authored-By` ni atribución a IA:
  1. `git -c core.fsmonitor=false add -- <archivos nuevos exactos>`, nunca `-A`;
  2. `git -c core.fsmonitor=false commit --only -- <rutas>`.

  Nunca `git stash` ni push.
- Cada verificación se registra con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-sin-herencia-muni <N|final> [--rojo] '<comando>'`.

## Diagnóstico (inventario de solo lectura sobre origin/develop @ a62d497a)

- **Ya no hay** `.gob-escudo` ni `.gob-bar` definidos ni usados en CSS, Blade, presets, stubs, `tools/` ni `packages/`.
  Tampoco hay imágenes de escudo.
- La entidad hoy es solo Hefesto: `generador/Manifiesto/Entidad.php:13-15` tiene un único `case Hefesto`. La capa muni
  existe en `feature/a0-entidad-muni` como `presets/paquete-compartido/archivos-muni/` y no tiene `gob-*`. No hay nada
  legítimo de la entidad muni en el núcleo que mover.
- Restos que **sí viajan** a todo proyecto generado (`.claude/skills/` viaja a propósito, `Exclusiones.php:155-157`):
  - `.claude/skills/inertia-react-design/SKILL.md:136`: fila «Shell y marca institucional (`gob-bar`, `gob-footer`,
    `gob-escudo`, `gob-stripe`, `app-shell`)».
  - `.claude/skills/blade-livewire-design/SKILL.md:164-168`: «franja de 7 colores (`--hf-gob-*`)». Ese token **no
    existe** en `vendor/hefesto/laravel-ui/resources/css/hefesto-ui.css`. Los tokens de marca reales son
    `--hf-brand-primary`, `--hf-brand-accent`, `--hf-brand-dark`, `--hf-brand-ember` y `--hf-brand-gold`.
- Resto que no viaja, en un test del generador: `tests/Generador/AegisFactoryTest.php:10` usa
  `'nombre' => 'Automatización Graneros'`.
- Falsos positivos que se quedan:
  - el «escudo» como placa del logo de Hefesto en `public/vendor/hefesto-ui/filament.css`, `--hf-logo-plate`;
  - los fixtures `tests/Fixtures/*SinEscudo.php` de `ArquitecturaDelPanelTest`;
  - las comunas de Chile en `comunas-cut.json` y `comunas_cut.json`, que son dato público.
- El detector del test de aceptación, corrido a mano por el arquitecto sobre el árbol de develop, encuentra exactamente
  las dos líneas de skills (698 archivos viajan). Así queda probado el rojo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón? **No**. Es una corrección de texto y un test de regresión.

## Tarea 1: el test de regresión y las skills sin identidad municipal

1. Copiar `aceptacion/UnProyectoHefestoNoArrastraIdentidadMuniTest.php` a
   `tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php`.
2. `.claude/skills/inertia-react-design/SKILL.md:136`: la fila pasa a
   `| Shell y marca de la entidad (barra superior, pie, logo, \`app-shell\`) | hefesto-ui | Portar a mano | No existe en ningún catálogo: es el grueso del trabajo propio. La identidad de cada entidad vive en su capa, nunca en el núcleo. |`
3. `.claude/skills/blade-livewire-design/SKILL.md:164-168`: el párrafo pasa a decir que la paleta vive como variables
   CSS en `hefesto/laravel-ui` (`resources/css/hefesto-ui.css`). Debe nombrar:
   - los tokens de marca `--hf-brand-primary`, `--hf-brand-accent`, `--hf-brand-dark`, `--hf-brand-ember` y
     `--hf-brand-gold`;
   - los de superficie, texto y borde, que ya estaban.

   Mantiene la frase «Si hace falta un tono nuevo, se agrega **en el paquete**». Sin `--hf-gob-*`.
4. `tests/Generador/AegisFactoryTest.php:10`: `'Automatización Graneros'` pasa a `'Automatización Demo'`.
5. `CHANGELOG.md`: una entrada arriba, en «Sin publicar». Las skills que viajan a cada proyecto ya no mencionan las
   clases `gob-*` ni el token inexistente `--hf-gob-*`, y un test impide que la identidad municipal vuelva al árbol común.

Verificación, primero en rojo (con el test copiado y antes de tocar las skills) y después en verde:
```bash
~/bin/carga-segura sinmuni-t1 -- ./vendor/bin/pest tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php --exclude-group lento
```
En rojo se espera que falle «el árbol del scaffold que viaja…», con las dos líneas de skills, y que el test del detector
ya pase. También en verde:
```bash
~/bin/carga-segura sinmuni-t1b -- ./vendor/bin/pest tests/Generador/AegisFactoryTest.php
```

## Tarea final: verificación completa

Registrar con `verificar.sh calidad-sin-herencia-muni final`:
1. `diff -q .superpowers/minimax/calidad-sin-herencia-muni/aceptacion/UnProyectoHefestoNoArrastraIdentidadMuniTest.php tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php` (exit 0).
2. `~/bin/carga-segura sinmuni-lento -- ./vendor/bin/pest tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php` (exit 0). Incluye el test lento, que genera un proyecto Hefesto real.
3. `~/bin/carga-segura sinmuni-gen -- php -d memory_limit=1G ./vendor/bin/pest tests/Generador --exclude-group lento` (exit 0).
4. `~/bin/carga-segura sinmuni-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` (exit 0).
5. `./vendor/bin/pint --test tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php tests/Generador/AegisFactoryTest.php` (exit 0).
6. `bash -c '! git -c core.fsmonitor=false grep -n -i -E "gob-(escudo|bar|footer|stripe)|--hf-gob-" -- . ":!docs/superpowers" ":!tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php" ":!.superpowers"'` (exit 0).
7. `bash -c 'test -z "$(git -c core.fsmonitor=false status --porcelain -- .claude tests CHANGELOG.md)"'` (exit 0).

## Fuera de alcance

- La rama `feature/a0-entidad-muni` y la capa `archivos-muni`: lo decide César.
- Renombrar «Escudo» por «Logo» en `ArquitecturaDelPanelTest` y sus fixtures. Ese escudo es la placa del logo de
  Hefesto; se propone a César aparte.
- Lo que llegue por dependencias de composer (`hefesto/laravel-ui`): hoy no define `gob-*` ni `--hf-gob-*`, según el
  grep del arquitecto en vendor.
- La historia de git. Push y PR (los hace el arquitecto).

PLAN_LISTO
