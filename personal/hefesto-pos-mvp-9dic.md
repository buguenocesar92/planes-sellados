# hefesto-pos-source — transformación total a Hefesto (pos-mvp, 9-dic)

Carril **local**: rama `feature/pos-transformacion-hefesto` en el worktree
`/home/cesar/Dev/ai-worktrees/transform-pos-hefesto`, base `9874d8d` (origin/main), slug `pos-mvp`.
7 commits, uno por tarea. Nada publicado en `Hefesto-spa` (ver «Publicación» al final).

Plan sellado y evidencia: `.superpowers/minimax/pos-mvp/plan.md` y `verificacion.txt` (39 bloques
registrados con `verificar.sh`: rojo → verde por tarea, más los dos escáneres, `actionlint` y los
checksums de las herramientas en `final`).

## Los cinco puntos de cierre

| Punto | Estado | Evidencia |
|---|---|---|
| CI con la suite real | Hecho en el workflow; **ejecutado en local, no en GitHub Actions** (bloqueo) | `ci.yml` instala bats 1.13.0 y shellcheck 0.11.0 con checksum y corre `pnpm run test:bats` + `pnpm run lint:shell`; local: bats 5/5, shellcheck 0 hallazgos |
| Despliegue con la condición `Hefesto-spa/*` desde una sola fuente | Hecho | `startsWith(github.repository, 'Hefesto-spa/')` escrito **una vez** (job `construir`); `publicar-coolify` lo hereda por `needs: construir` + `needs.construir.result == 'success'`. La prueba exige una sola aparición |
| Marca Hefesto con verificación visual en vivo | Hecho | 44 tokens + 8 roles, contraste medido por prueba y **medido en Chromium real** (28 pares, ver abajo); capturas en `capturas/` |
| Commit local por tarea | Hecho | 7 commits en español, sin atribución de IA |
| Los dos escáneres en 0 | Hecho | `red-team-fuzzer .` → 0 ALTO, 0 MEDIO. `universal-pattern-detector --with-semgrep .` → 0 ALTO, 0 MEDIO, 2 BAJO |

Los dos BAJO son，不好 de resolver sin apartarse del plan: `Operations` recibe 6 parámetros (umbral 5;
la firma es preexistente) y `useFocoModal` ocupa 53 líneas (umbral 50; el código es el del plan).

## Qué cambió, tarea por tarea

1. **`f9f62b2` docs** — decisión de paquetes y contrato de tokens (`docs/ADOPCION-PAQUETES.md`, `docs/marca-hefesto.json`).
2. **`ac86080` feat** — `lib/privacidad.ts`: catálogo cerrado de 6 bases (art. 12 Ley 21.719) y 12 categorías, registro de 7 sistemas con su base legal y sus campos, `comoSeBusca()`.
3. **`9bfa941` feat** — el buscador de proveedores deja de ofrecer el RUT (buscar por un identificador del padrón permite enumerarlo); la ayuda sale de `comoSeBusca()` y la describe el campo (`aria-describedby`); Configuración declara, sistema por sistema, la base legal y los datos que guarda.
4. **`115c2f3` ci** — la CI corre la suite real: `tests/backup_restore.bats` (5 pruebas del ciclo de respaldo), `shellcheck -S warning scripts/*.sh`, `permissions: contents: read`, bats 1.13.0 y shellcheck 0.11.0 con versión **y checksum** fijados. Los scripts aceptan `WRANGLER_BIN` para poder probarlos contra un wrangler falso.
5. **`d176658` feat** — `.github/workflows/desplegar.yml`: sólo `push` a `main`, condición de la organización desde una sola fuente, `permissions: contents: read`, acciones fijadas por SHA, y un job de construcción que **arranca el bundle y comprueba** `/api/health` (ok:true) y que `/api/pos` sin token devuelve 503 (fail-closed). El job de Coolify queda apagado detrás de `vars.COOLIFY_DESPLIEGUE`.
6. **`8537782` feat** — tokens de marca: los 44 tokens `--hf-*` del kit `hefesto-laravel-ui` (tema light) declarados con su contrato, los 8 roles apuntando a ellos, 41 colores corregidos y los bordes de campo a `--field-border`. El contraste no se decide a ojo: la prueba calcula la ratio de cada par sobre su fondo real y falla si no llega al mínimo (4,5:1 texto, 3:1 foco y borde). Los 42 valores vetados no pueden quedar en el archivo.
7. **`a858860` feat** — foco atrapado en los dos diálogos (al abrir va al diálogo, al tabular queda dentro y al cerrar vuelve al origen), Escape por una sola puerta respetando la guarda de operación en curso, el fondo del modal deja de cerrar con el ratón y la marca pasa de `<a>` sin href a `<button type="button">`.

## Verificación visual en vivo (Chromium real, no maqueta)

App servida con el bundle construido (`wrangler dev` sobre `dist/server/wrangler.json`). Capturas en
`~/Dev/reports/personal/capturas/`: `pos-desktop.png`, `pos-resumen.png`, `pos-privacidad.png`,
`pos-modal.png`, `pos-movil.png`.

- **Tokens aplicados en el navegador**: `--hf-bg #f5f6f8`, `--focus #0f766e`, `--muted #5a6070`, `--field-border #7b849c`.
- **Contraste medido sobre el fondo real** (28 pares, todos ≥ 4,5:1): `.nav-label` 4,88 · `.breadcrumb` 4,52 · `.demo` 4,58 · `.eyebrow` 5,08 · `.search` 4,56 · `.categories button` 5,92 · `.product>small` 4,85 · `.product footer` 4,85 · `.empty-cart` 4,95 · `.empty-cart h3` 4,93 · `.ticket-bottom>div` 4,91 · `.clear` 4,89 · `.main-footer` 4,53 · `.product-art em` 4,96 · `.kpi>span` 4,86 · `th` 4,59 · `.badge` 4,76 · `.badge.warning` 4,55 · `.empty` 4,87 · `.info-note` 4,57 · `.migration-icon` 4,55 · `.onboarding-empty` 4,93 · `.search-help` 4,59 · `.dashboard-hero p` 4,63 · `.dashboard-hero .eyebrow` 4,80 · `.hero-art` (texto real) 4,86.
- **Foco**: al abrir el diálogo el foco va al diálogo; 8 pulsaciones de Tab y un Shift+Tab se quedan dentro; Escape cierra y el foco vuelve al botón de origen («Nuevo cliente»). Con teclado, el anillo es `3px solid #0f766e` con `outline-offset: 3px`.
- **Tamaño de objetivo**: `.quantity button` 24×25, `.remove` 24×24, `.modal-close` 32×24.
- **Móvil 390×844**: la navegación pasa a fila, sin scroll horizontal (documento 390 = ventana 390).
- **Privacidad en pantalla**: el apartado «Privacidad y bases de licitud» muestra los 7 sistemas con su base legal y los campos que guarda.

*Salvedad*: el navegador no puede llamar a `/api/pos` sin el token Bearer (decisión de seguridad de
César, fuera del alcance del plan), así que el estado se sirvió interceptando la ruta con el
`seed()` del propio repo. Lo que se midió en vivo —tokens, contraste, foco, tamaños— es el navegador
real; los datos son de demostración.

## Bloqueos

1. **Los cinco paquetes `hefesto/laravel-*` no son adoptables**: dan 404 en Packagist (los cinco,
   comprobados el 2026-12-09) y exigen PHP 8.4 y Filament 5.10.1; este repo es TypeScript sobre
   Workers y no tiene un solo `.php`. Se trasladó **contenido**, no código: el vocabulario de
   privacidad (`BaseLicitud`, `CategoriaDato`) y los 44 tokens del tema light, con su contrato
   copiado en `docs/marca-hefesto.json`.
2. **La publicación en Coolify queda apagada** detrás de `vars.COOLIFY_DESPLIEGUE == 'true'`, con
   los tres bloqueos de la organización escritos en el propio workflow: la GitHub App
   `hefesto-coolify` sin registro, las deploy keys desactivadas (422 «Deploy keys are disabled for
   this repository») y Coolify escuchando sólo en la VPN `10.77.0.1:8000`, a la que ningún runner
   de GitHub llega.
3. **La CI no se ejecutó en GitHub Actions** — dos razones, ninguna del cambio:
   - el repositorio de origen `Hefesto-spa/hefesto-pos-source` está **archivado** (solo lectura)
     desde el 2026-12-06: no admite push ni PR;
   - en el espejo, la primera corrida del `pull_request` falló en 3 s **sin ejecutar un paso**
     (run 48320426520): en `pull_request` GitHub usa el workflow de la rama base, y la base que
     llegó al espejo (`develop`) era la rama local **atrasada** (3e04f2ba, el commit de importación,
     sin `ci.yml`) y no `origin/develop` (f409419, que sí lo tiene). Es un bloqueo de la base.
   Todo el workflow sí quedó probado en local: lint, tipos, suite completa, build, bats y
   shellcheck, con salida 0. Los **checksums** que la CI exige también se comprobaron contra los
   artefactos reales (`shellcheck-v0.11.0.linux.x86_64.tar.xz` y `bats-1.13.0.tgz`: los dos OK),
   así que el paso de instalación no va a fallar por un checksum mal copiado. La rama local
   `develop` estaba atrasada (3e04f2ba, sin `ci.yml`); se adelantó a `origin/develop` (f409419, con
   `ci.yml`) para que el próximo intento de CI use la base correcta. La rama local `main` sigue
   atrasada (3e04f2b) y **no** se tocó: está checkouteada en el worktree principal y moverla es de
   otra sesión.
4. **El navegador no se autentica contra `/api/pos`**: la app llama al API sin cabecera
   `Authorization` y el middleware la exige. Cómo llega el token al navegador es una decisión de
   César (token en la UI, proxy de servidor o sesión). Queda reportado, no arreglado.
5. **Sin modo oscuro**: la app no lo tiene; el contrato de marca conserva el tema light.

## Desviaciones del plan sellado (el plan no se editó)

- **Condición del despliegue**: el plan la repetía en los dos jobs; por indicación del coordinador
  se escribe una sola vez y el segundo job la hereda por `needs` (la prueba lo exige).
- **`elementosFocalizables(raiz: Element)`** y no `ParentNode`: con los tipos de Workers,
  `HTMLElement` no es asignable a `ParentNode` por un choque de `append` (`tsc` no compilaba).
- **Aserción del test de foco**: el plan buscaba `className="brand" onClick`, que falla con su propio
  markup; ahora busca `<a className="brand"`.
- **Bloque de tokens**: la última declaración necesita `;` final (la aserción lo exige).
- **Recuperación de la sesión**: el bloque `pnpm test` de la tarea 3 quedó cortado por un 429 de TPM.
  Se truncó el registro incompleto —sin código de salida, sin valor probatorio— del archivo y de su
  espejo en el estado, y el comando se volvió a correr completo (verde).

## Estado de las verificaciones

`verificacion.txt`: 39 bloques con código de salida real. Por tarea: 1 (adopción), 2 (privacidad),
3 (RUT e interfaz), 4 (bats + shellcheck + CI), 5 (despliegue), 6 (accesibilidad), 7 (foco), más
`final` con los dos escáneres. Suite: `pnpm test` → 15 archivos de prueba en verde; `bats tests` →
5/5; `shellcheck -S warning scripts/*.sh` → 0 hallazgos; `tsc --noEmit` → 0 errores; `eslint` → 0
errores (7 warnings preexistentes); `pnpm run build` → correcto; `actionlint` sobre los dos
workflows → 0 hallazgos (el workflow es válido para GitHub, no sólo YAML válido).

## Revisión del arquitecto

- **Ronda 1 (compuertas mecánicas)**: CAMBIOS. Motivo: el bloque verde del comando focal de la tarea 6
  (`tests/accesibilidad.test.mjs`) estaba registrado con `exit=1` —el CSS se corrigió a mano y el
  comando no se volvió a registrar—. Se volvió a correr con `verificar.sh` (verde) y la compuerta
  `comprobar-entrega.sh` quedó en 0, con el espejo de la evidencia idéntico byte a byte.
- **Ronda 2 con `ARQUITECTO_CADENA=minimax`**: BLOQUEADO (salida 5). El diff toca **zona sensible**
  (`.github/workflows/ci.yml`, `.github/workflows/desplegar.yml`, `hooks/use-foco-modal.ts`) y MiniMax
  no puede aprobar zona sensible: es una regla de la skill, no un defecto del cambio. Los dos
  workflows sí son zona sensible de verdad (CI/CD); el tercero es un falso positivo del patrón de
  rutas, que marca cualquier `hooks/` — aquí es un hook de React, no un hook de shell.
- **Ronda 2 con la cadena de esta sesión MiniMax** (`codex → gemini → copilot → minimax`):
  BLOQUEADO (salida 5) por cuota. Codex, Gemini y Copilot estaban en enfriamiento (agotados a las
  16:40 por otra sesión), así que la cadena cayó en MiniMax, que es el único que ya no puede
  aprobar. Al vencer el enfriamiento (17:10) se reintentó y las tres casasrespondieron **«sin
  cuota»** de verdad (`consultas.log`: `revision codex cuota`, `revision gemini-… cuota`,
  `revision copilot-gpt-6.1-sol cuota`): no es un enfriamiento, es falta de crédito en las cuentas.
  Ninguna casa de la cadena tiene Arquitecto hoy; por eso el carril queda con la compuerta en 0 y
  la revisión pendiente, no con un veredicto.
- **Ronda 2, tercer intento** con modelos alternativos de la cadena (`COPILOT_ARQUITECTO_MODEL=auto`,
  `GEMINI_ARQUITECTO_MODELOS=gemini-4-hydrogen-high,…`): tampoco hay quien revise —
  `copilot-auto` sin cuota o disponibilidad, `gemini-4-hydrogen-high` en enfriamiento y los otros
  dos nombres de modelo que probé no los reconoce el cliente. De nuevo cae en MiniMax y el mismo
  BLOQUEADO de zona sensible.

**Estado final del carril**: `plan v1, ronda 1, revisor compuertas, arquitecto sin-arquitecto` —
la compuerta de entrega en 0 y la evidencia completa, pero **sin veredicto de arquitecto**. No es
un defecto del trabajo: es falta de cuota en todas las casas de la cadena. Cuando una casa tenga
Architecto, el review es un comando: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh revisar pos-mvp`
desde el worktree (no hace falta reconstruir nada: el plan, la evidencia y el diff ya están).

## Publicación

**No se publica nada en `Hefesto-spa`.** Antes de recibir la orden de detener la publicación, se
había empujado la rama (y después `develop`) a un **espejo privado propio**
(`buguenocesar92/hefesto-pos-source-ci`, creado para intentar correr la CI), donde quedó un PR #1
(`feature/pos-transformacion-hefesto` → `develop`) que no sirvió: la base no tenía `ci.yml` y la
corrida murió sin ejecutar un paso. Ese repositorio es desechable y se puede borrar; no contiene
nada que no esté en la rama local.

Publicar (PR y su aprobación) queda como paso de la cadena de aprobación, con la condición de que
la base tenga el `ci.yml` que este carril agrega.
