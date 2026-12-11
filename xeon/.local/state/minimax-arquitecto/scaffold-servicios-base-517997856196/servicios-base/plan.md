# Plan: servicios-base

Genera, sin git, **una sola base** Laravel desde `hefesto-scaffold`, donde después van como módulos las cinco apps Next/vinext de servicios: arriendos, cotizaciones, reservas, soporte y taller-v2.1. El POS sigue archivado.
Es el paso 1 de `~/Dev/reports/personal/mvp-transformacion/catalogo-6-apps.md` §5.3.

**Depende de:** issue `Hefesto-spa/hefesto-scaffold#249` cerrado. Mientras esté abierto, no se generan apps desde `develop`.

**Zona sensible:** no. Copia el árbol base del scaffold sin tocar acceso, MFA ni datos.

**Quién ejecuta:** construye MiniMax en una sesión `claude-switch minimax` (pausa de Claude del 6-dic) y revisa la cadena de `claude-arquitecto.sh revisar` de esa sesión.

## Datos de cliente: no

Ningún dato de las apps origen entra a la base: la migración de datos es trabajo de cada vertical.

## Decisiones de César (aprobadas el 6-dic-2026)

Están en `~/ai-worktrees/scaffold-servicios-base/.superpowers/minimax/servicios-base/decisiones-aprobadas.md`, que transcribió el coordinador CEREBRO. El constructor solo arranca si ese archivo existe. Si César cambia alguna, el plan se rehace (`-r2`), no se improvisa.

1. **Una sola base con un módulo por app** («Una base, módulos»). Es la propuesta de `catalogo-6-apps.md` §5.3: 129 de 158 rutas son idénticas entre reservas y soporte.
2. **Nombre:** «Hefesto Servicios», slug `hefesto-servicios`, repo privado `Hefesto-spa/hefesto-servicios`.
3. **Excepción a la regla de tres capas, solo por ahora:** el trabajo del producto va en el panel Filament + Livewire (`--frontend=livewire`). La landing Blade y la app pública Inertia/React van en otro plan, con su parada de diseño.
   - El árbol base trae igual una portada pública genérica en `/` (`routes/web.php:44-45`, `routes/sitio.php`), con la paleta de Hefesto y `'tipo' => 'empresa'` (`tools/usar-paquete-compartido.php:355-358`).
   - Este plan la deja tal cual: plantilla del scaffold, sin contenido del negocio.

## Diagnóstico

- Las cinco apps no tienen modelo relacional (un documento JSON por instancia), usuarios ni roles: una sola `ADMIN_PASSWORD`. Ver `catalogo-6-apps.md` §1.1-1.2.
  - El árbol base del scaffold ya trae lo que el catálogo pide para el núcleo (§5.1):
    - Filament con Shield y los roles `super_admin`, `administrator` y `user` (`database/seeders/RolesSeeder.php`);
    - MFA propio (`bootstrap/app.php:139`);
    - ARCOP con `BuscadorDePersonas` y `Persona` como `TitularDeDatos` (`app/Providers/AppServiceProvider.php:70`).
  - `presets/modulos/comun` (dinero entero, historial de estados, idempotencia, outbox, tenancy) **no se instala con `module add`**: no trae `manifest.json` ni `modulo.ir.json` (`ComandoModule.php:197-200`, `VerificadorDeModulo`), vive en `src/` y `config/` (rutas que `add` rechaza, `:226-243`) y su README (`presets/modulos/comun/README.md:23-47`) describe una instalación manual. Va en el primer plan de vertical. `cotizaciones` y `soporte` de `presets/modulos/` se comparan con el catálogo en sus planes.
- Mecánica de `./scaffold new` (`mvp-transformacion/scaffold-generar.md` §1):
  - `--shared=hefesto` es obligatorio.
  - Con `--no-up --no-assets` no corren composer ni npm en la app. Sin `--no-git` hace `git init`, activa `core.hooksPath .githooks` e intenta un commit que el `pre-commit` bloquea (sin `vendor/` llama a `docker compose ps`), y el fallo no cambia el código de salida (`PostGeneracion.php:97-105`). Por eso se genera con `--no-git`: el repo, sus hooks y el primer commit los hace César al publicar.
  - `ComandoNew.php:253` sincroniza la bóveda si `OBSIDIAN_VAULT_PATH` está definida, y recorre raíces de varias entidades: se genera con `env -u OBSIDIAN_VAULT_PATH`.
  - El destino no debe existir.
  - `bin/scaffold` exige el `vendor/` del propio scaffold.
- **Por qué no se usa la copia local `~/Dev/personal/hefesto-scaffold`:** está en otra rama (`feature/headless-api-openapi-contract`), tiene cambios locales y su `composer.lock` difiere del de `origin/develop`. Su `vendor/` no sirve. Se genera desde un worktree limpio de `origin/develop`, con su propio `composer install`.

## Historial de crítica

- Ronda 3 (opus), aplicada el 6-dic sin re-criticar:
  - la decisión 3 reconoce la portada `/` del árbol base;
  - la generación corre una sola vez;
  - cualquier fallo estructural bloquea;
  - `base.sha` fijo contra la carrera de `fetch`;
  - guarda de `$A`;
  - «Después» renumerado;
  - `scaffold info` del proyecto;
  - aviso de `destino` en `scaffold.json`.
  - Desde la ronda 4 critica otra casa (Codex o Antigravity directo, desde el 10-dic).
- Ronda 2 (opus): red del `fetch`, guarda de `$G`, rutas de `bloqueo.md`/`generacion.md`, compuerta de decisiones de César, cierre con «CI pendiente», error de composer sin secretos, generación dentro de `verificar.sh`, verificación más estricta (`.env`, puerto, restos del generador, `--strict`), final que exige la app, `worktree prune` y aviso. Incorporado.
- Ronda 1 (opus): `module add comun` imposible (fuera de alcance), commit inicial bloqueado por el pre-commit (se genera con `--no-git`, sin `*_OMITIR`), bóveda sin sincronizar, CI de la app como criterio de cierre, `composer validate` permitido. Incorporado.

## Patrones de diseño (Refactoring Guru)

- **¿La solución amerita un patrón de diseño?** No. Es ejecutar el generador existente y comprobar su salida. Los patrones del núcleo (Pago polimórfico, exportador común) van en los planes de cada vertical.

## Reglas para el constructor

- **Sin carga en el Xeon.**
  - Prohibido: docker, `npm`, builds, `pest`/`phpunit` locales y `~/bin/carga-segura`. La suite de la app corre en GitHub después de publicar.
- **Red permitida solo para tres cosas:**
  - `gh issue view 249 -R Hefesto-spa/hefesto-scaffold --json state` (lectura);
  - `git -C ~/Dev/personal/hefesto-scaffold fetch origin develop` (solo refs);
  - `composer install --no-interaction --no-scripts --prefer-dist` dentro del worktree del scaffold. Necesita el token de lectura de GitHub ya configurado en composer. Si sale distinto de 0, escribe en `bloqueo.md` solo las últimas 20 líneas del error, sin las que contengan `token`, `oauth` o `Authorization`, y PARA. No leas `auth.json` ni `composer config --global`; nunca pegues un token en un comando.
- Exporta `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` antes de usar `$S`. Usa `G=$HOME/ai-worktrees/scaffold-generador` y `A=$HOME/Dev/personal/hefesto-servicios`.
- **Permitido sin red:** `jq`, `git` de lectura, `composer validate --no-check-publish --strict` en la app y `php "$G/bin/scaffold" info --proyecto="$A" --json`.
- **Secretos.** Nunca leas ni muestres un `.env`: solo se comprueba que existe.
- **Sin commits, push ni PR** en la app ni en el scaffold. Nunca `--no-verify`, `core.hooksPath=/dev/null`, `SKIP_PREPUSH_TESTS` ni `*_OMITIR`.
- **Verificaciones:** `bash $S/verificar.sh servicios-base <N|final> '<comando>'`, desde este worktree (`~/ai-worktrees/scaffold-servicios-base`). `verificacion.txt` solo se anexa.
- **Alcance:** no edites ningún archivo del scaffold ni de la app generada; todo lo de la app lo escribe `./scaffold new`. La única escritura permitida en el scaffold es `~/ai-worktrees/scaffold-servicios-base/.superpowers/minimax/servicios-base/` (`bloqueo.md`, `generacion.md` y lo que deja `verificar.sh`).
- Si `$G` ya existe, escribe `bloqueo.md` («$G ya existe») y PARA. No lo borres ni lo reutilices.

## Tarea 1: precondiciones y generador limpio

1. Decisiones aprobadas e issue cerrado:

```
bash $S/verificar.sh servicios-base 1 'test -s ~/ai-worktrees/scaffold-servicios-base/.superpowers/minimax/servicios-base/decisiones-aprobadas.md && test "$(gh issue view 249 -R Hefesto-spa/hefesto-scaffold --json state -q .state)" = CLOSED'
```

   Si sale distinto de 0, escribe `bloqueo.md` («faltan las decisiones de César» o «#249 sigue abierto») y PARA.

2. Prepara el generador y el destino:
   - `git -C ~/Dev/personal/hefesto-scaffold fetch origin develop`;
   - fija la base de inmediato: `git -C ~/Dev/personal/hefesto-scaffold rev-parse origin/develop > ~/ai-worktrees/scaffold-servicios-base/.superpowers/minimax/servicios-base/base.sha`;
   - `test ! -e "$G"` (si falla, `bloqueo.md` y PARA);
   - `git -C ~/Dev/personal/hefesto-scaffold worktree add --detach "$G" "$(cat ~/ai-worktrees/scaffold-servicios-base/.superpowers/minimax/servicios-base/base.sha)"`;
   - `env -C "$G" composer install --no-interaction --no-scripts --prefer-dist`;
   - el destino no debe existir: `test ! -e "$A"`. Si existe, escribe en `bloqueo.md` «$A ya existe» y PARA. No lo borres ni lo renombres.

3. Verificación:

```
bash $S/verificar.sh servicios-base 1 'G=$HOME/ai-worktrees/scaffold-generador; A=$HOME/Dev/personal/hefesto-servicios; test "$(git -C "$G" rev-parse HEAD)" = "$(cat ~/ai-worktrees/scaffold-servicios-base/.superpowers/minimax/servicios-base/base.sha)" && test -z "$(git -C "$G" status --porcelain)" && test -f "$G/vendor/autoload.php" && test ! -e "$A" && git -C "$G" rev-parse HEAD'
```

   El SHA impreso es la base de la generación: anótalo en `~/ai-worktrees/scaffold-servicios-base/.superpowers/minimax/servicios-base/generacion.md`.

## Tarea 2: generar la base

1. Genera dentro de `verificar.sh`, para que la salida y el código queden en la evidencia:

```
bash $S/verificar.sh servicios-base 2 'env -u OBSIDIAN_VAULT_PATH -C "$HOME/ai-worktrees/scaffold-generador" ./scaffold new "Hefesto Servicios" "$HOME/Dev/personal" --shared=hefesto --db=mariadb --frontend=livewire --no-up --no-assets --no-git'
```

   Si sale distinto de 0, escribe `bloqueo.md` con la salida y PARA. No borres el destino a mano.

   **Este comando se corre UNA sola vez.** Si ya hay una marca verde suya en `verificacion.txt`, no se repite por ningún motivo (reintento, revisión o reanudación). Si `$A` existe sin esa marca verde, escribe `bloqueo.md` y PARA.
2. Verificación (estructura de la app generada; no ejecuta la suite):

```
bash $S/verificar.sh servicios-base 2 'G=$HOME/ai-worktrees/scaffold-generador; A=$HOME/Dev/personal/hefesto-servicios; test -d "$A" && test ! -e "$A/.git" && jq -e ".entidad == \"hefesto\" and .frontend == \"livewire\" and .db == \"mariadb\"" "$A/scaffold.json" && test "$(jq -r .scaffold.commit "$A/.scaffold-meta.json")" = "$(git -C "$G" rev-parse HEAD)" && grep -qx ".env" "$A/.gitignore" && test -f "$A/.env" && jq -e ".puertos.app|type==\"number\"" "$A/scaffold.json" && test ! -e "$A/presets" && test ! -e "$A/bin/scaffold" && test ! -e "$A/tests/Generador" && test -f "$A/database/seeders/RolesSeeder.php" && test -f "$A/tests/Feature/ArcopListoTest.php" && grep -q "BuscadorDePersonas::class" "$A/app/Providers/AppServiceProvider.php" && test -z "$(git -C "$G" status --porcelain)" && composer validate --no-check-publish --strict --no-interaction --working-dir="$A" && php "$G/bin/scaffold" info --proyecto="$A" --json | jq -e ".slug == \"hefesto-servicios\""'
```

Si `.scaffold.commit` no existe en `.scaffold-meta.json` (claves de `generador/Generacion/Meta.php:38-55`) o `.gitignore` no lista `.env` en una línea propia, no cambies el comando: escribe `bloqueo.md` con `jq 'keys' "$A/.scaffold-meta.json"` y `grep -n env "$A/.gitignore"`, y PARA.

Si el comando sale distinto de 0 por cualquier otra causa, escribe en `bloqueo.md` las últimas 40 líneas de su salida y PARA. No edites la app, no cambies el comando y no regeneres.

## Verificación final

```
bash $S/verificar.sh servicios-base final 'A=$HOME/Dev/personal/hefesto-servicios; test -d "$A" && test -f "$A/.scaffold-meta.json" && test ! -e "$A/.git" && test -z "$(git -C "$HOME/ai-worktrees/scaffold-generador" status --porcelain)" && test -z "$(git status --porcelain -- . ":!.superpowers")"'
```

No corren `red-team-fuzzer` ni `universal-pattern-detector`: este worktree no tiene diff de código, y la app es la copia del árbol del scaffold, que ya pasa por sus propios escáneres y su CI. Los escáneres corren en el primer PR de cada vertical.

## Después (lo hace César o el coordinador, no el constructor)

1. En `$A`: `git init`, `git config core.hooksPath .githooks` y el primer commit **con el hook activo**. Si el `pre-commit` exige `vendor/` o el contenedor, se resuelve ahí (`composer install` en la app o `make up`), sin `*_OMITIR`. Ojo: `scaffold.json` lleva en `destino` la ruta local del equipo (`Meta.php:55`), y se versiona. Después, crear el repo privado `Hefesto-spa/hefesto-servicios` y empujar `main` y `develop` desde ese commit.
2. Esperar la CI de `Hefesto-spa/hefesto-servicios` sobre `develop`, la primera vez que se analiza la app (`ci-github.sh`, salida 0): Pest, PHPStan nivel 8, pint y `composer audit`. Si falla, el arreglo es un plan `servicios-base-r2`.
3. Quitar el worktree del generador: `git -C ~/Dev/personal/hefesto-scaffold worktree remove "$G"` y `git -C ~/Dev/personal/hefesto-scaffold worktree prune`.
4. **Cierre.** La salida 0 de `revisar` cubre solo la generación. El informe `~/Dev/reports/personal/hefesto-scaffold-servicios-base.md` se escribe con «CI pendiente» y se actualiza cuando `ci-github.sh` salga con 0; si sale distinto de 0, se abre `servicios-base-r2`. Aviso: `avisar-telegram "hefesto-scaffold: servicios-base aprobado"` (solo estado y nombre).
5. Siguiente plan: la vertical **reservas**, según §5.3.3 del catálogo. Lleva sus 19 tests en Pest, su IR v1 y los roles de operación (administrador, operador/técnico, solo lectura), que hoy no existen.

## Fuera de alcance

- Integrar `presets/modulos/comun` (instalación manual, `COMUN_INDICE_CLAVE_V1`): primer plan de vertical.
- Roles nuevos, el modelo Cliente/Pago/Ajustes del núcleo, exportadores y cualquier vertical: van en los planes siguientes.
- Paquetes `hefesto/laravel-acceso`/`laravel-mfa`: el árbol base trae su MFA propio (`scaffold-generar.md` §3).
- Migración de datos desde las apps Next y archivado de sus repos.
- Landing pública y app pública Inertia/React (otro plan, con parada de diseño); decidir si la portada genérica `/` se retira o se completa.

PLAN_LISTO
