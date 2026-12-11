# hefesto-soporte-supabase-odoo — transformación total a Hefesto (Grupo B)

- **Slug:** `soporte-mvp` · **Rama:** `feature/minimax-transformacion-grupo-b-soporte-20261208` (desde `origin/main` = `5807566`)
- **HEAD:** `33f8be3` · **Plan:** `.superpowers/minimax/soporte-mvp/plan.md` (sellado a las 06:15, base `e3edf7f`, **provisional**; **no se ha re-sellado**)
- **Commits:** 23, todos en español, sin atribución a IA. **Sin push, sin PR, sin merge.** Árbol limpio (`git status --porcelain` vacío).
- **Revisión del arquitecto:** la hizo **MiniMax** (ronda 1) → `VEREDICTO: CAMBIOS`; **sus hallazgos están corregidos y verificados**. **La aprobación queda PENDIENTE POR CUOTA**: el diff toca `.github/workflows/ci.yml`, que es zona sensible, y MiniMax no puede aprobar zona sensible (`BLOQUEADO: zona sensible, MiniMax no puede aprobar`, rc=5); Codex, Gemini y Copilot no tienen cuota en esta sesión. **En esta sesión no se llamó a Claude ni a `claude-api`.**

## Los cinco puntos

### (a) Paquetes compartidos de Hefesto — no adoptables, y está dicho por escrito
Los cinco `hefesto/laravel-acceso`, `laravel-mfa`, `laravel-shared`, `laravel-panel-base` y
`laravel-ui` **dan 404 en Packagist**, comprobado hoy contra el registro público: los cinco
`curl -sS -o /dev/null -w '%{http_code}\n' https://repo.packagist.org/p2/hefesto/<paquete>.json`
devuelven `404` (la salida real está pegada en `docs/PRIVACIDAD.md` y en la evidencia). Y este kit
**no es Laravel**: es TypeScript sobre Next/Vinext, sin `composer.json` ni `artisan`, así que no
hay Composer donde instalarlos. **No se inventa ni un paquete ni un `composer.json`.**
Lo que sí se traslada: el **vocabulario** de `hefesto/laravel-shared` (los catálogos cerrados
`BaseLicitud` y `CategoriaDato`, reproducidos tal cual en `lib/privacidad.ts`) y los **tokens de
marca** `--hf-*` de `hefesto/laravel-ui`. Todo queda en `docs/PRIVACIDAD.md` y
`docs/marca-hefesto.json`, y `tests/paquetes.test.mjs` lo vigila.

### (b) Módulo de privacidad (Ley 21.719) con el inventario derivado del modelo entero
`lib/privacidad.ts` (nuevo): catálogos cerrados de bases y categorías, **ocho sistemas** con su
base legal (`clientes`, `tickets`, `responsables`, `contratos`, `configuracion`, `bitacora`,
`respaldo`, `articulos`), y `comoSeBusca()` **pública, como función exportada, sin estado** — sin
interfaz `Describe…` (el documento puede decir «una interfaz `Describe…`», pero la cadena literal
está prohibida y el test lo rechaza). **Sin búsqueda por RUT**: el kit ni siquiera registra RUT, y
el texto lo dice. Dos textos distintos: el de tickets (nombre, título, número) y el de clientes
(solo nombre), porque el buscador de clientes filtra solo por `c.name`.
`docs/PRIVACIDAD.md` declara la base legal por sistema **con su id, sus categorías y sus campos**,
la minimización, las salidas y por qué no se instalan los paquetes.
**El inventario de datos personales recorre el modelo entero** (commit `a62d8ea`, integrado del
carril paralelo `83459c8`): 9 colecciones, 94 rutas y **37 campos personales**, con regla de
**fallo cerrado** (lo que no es técnico, es dato personal), y declara las nueve rutas que faltaban
(`tickets.customerId`, `tickets.contractId`, `tickets.agentId`, `tickets.timeEntries.agentId`,
`tickets.timeEntries.voidReason`, `contracts.customerId`, `articles.title`, `articles.category`,
`articles.body`) con su base legal. El sistema `articulos` es nuevo (**Interés legítimo del
responsable**) y el `respaldo` pasó de 11 a 37 campos.

### (c) CI que corre la suite real
El defecto era real: `npm test` es `node --test "tests/**/*.test.mjs"`, o sea que
`tests/backup_restore.bats` **no lo ejecutaba ningún job** (puerta de respaldo con verde falso) y
ningún script pasaba por shellcheck. Ahora:
- `package.json` declara `test:bats` (bats) y `lint:shell` (shellcheck).
- La CI instala **bats 1.13.0** (con el `PATH` que garantiza que el binario ejecutado es el recién
  instalado, el chequeo de versión en el formato real que imprime el binario, `Bats 1.13.0`, y la
  **integridad del paquete de npm** comprobada contra el valor esperado) y **shellcheck 0.11.0** con
  **SHA256 fijado** y `sha256sum -c -`.
- `permissions: contents: read` y todas las acciones con SHA de 40 caracteres: intactos.
- `tests/ci.test.mjs` mira **pasos**, no texto plano (un paso comentado no hace pasar la prueba).

### (d) Despliegue: el estado real, por escrito
La condición de repositorio ya era la correcta (`Hefesto-spa/hefesto-soporte-supabase-odoo`) y
**`.github/workflows/desplegar.yml` no se tocó**. Lo que faltaba era decir la verdad: el README
prometía que «Coolify publica `compose.supabase.yaml`» y no era cierto. Ahora `docs/DESPLIEGUE.md`
(nuevo) y `catalogo.yaml` cuentan el estado: el job `imagen` **se ejecuta** en cada push a `main`
(construye la imagen, comprueba que no lleva credenciales y espera al healthcheck) y el job
`coolify` **queda apagado**, con **tres causas**. **No se arregla ni se enciende** (fuera de
alcance). El documento ya no afirma un verde que nadie ha visto desde esta rama.

### (e) Interfaz con la marca Hefesto, accesible WCAG 2.2 AA
`app/globals.css` recibe la **capa de tokens `--hf-*`** del kit (37 tokens, los del bloque claro de
`hefesto-laravel-ui/ds-bundle/.artifact/project/tokens.css`) y el caparazón deja de escribir 37
hexadecimales a mano: fondo, texto, superficies, campos, foco, acción principal, marca, avisos y
el texto secundario salen del token. `docs/marca-hefesto.json` es el contrato (37 tokens + el hash
real del bundle de origen) y `tests/marca.test.mjs` falla si la hoja se aparta de él.
Accesibilidad (todo medido en navegador real, ver más abajo): los dos buscadores de personas
muestran la ayuda de privacidad con `aria-describedby` y nombre accesible; **los tres buscadores**
tienen nombre accesible; la tabla de horas (que solo abría con el ratón) es enfocable y abre con
Enter y barra espaciadora; **la fila enfocada muestra su anillo de foco** (`tbody tr:focus-visible`);
**el drawer es un diálogo modal con nombre** (`role="dialog"`, `aria-modal`, `aria-label`) y el
fondo queda **`inert`** mientras hay un overlay abierto; **el overlay atrapa el foco** (con `Tab` no
se sale), **se cierra con `Esc`** y **devuelve el foco al elemento que lo abrió**; el contraste
sigue **medido** (el peor texto queda en **4,57:1**, bordes y foco ≥ 3:1).

## Revisión del arquitecto (ronda 1) y qué se corrigió
MiniMax revisó el carril (es la única casa con cuota: Codex, Gemini y Copilot están sin saldo) y
devolvió `VEREDICTO: CAMBIOS`: 4 criterios de aceptación incumplidos, 2 desviaciones de alcance y
varios menores. **Todo está corregido, commiteado y verificado**:

| Hallazgo de la revisión | Corrección | Commit |
|---|---|---|
| **[BLOQUEANTE]** Las filas no tenían anillo de foco: `button:focus-visible` no alcanza a un `<tr>` con `tabindex`, y **nada lo protegía** | Regla `tbody tr:focus-visible` con el token de la marca + prueba que la vigila | `2e24160` |
| **[BLOQUEANTE]** `tests/marca.test.mjs` arrastraba el recuento global de 46 usos, que el plan sellado prohibía | Recuento eliminado; el contrato queda derivado (`en_uso` = tokens que la hoja usa) | `3c491f8` |
| **[BLOQUEANTE]** El paso de bats no anteponía el directorio global de npm al `PATH` (Corrección C3 del plan) | `export PATH="$(npm prefix -g)/bin:$PATH"` + prueba que exige que vaya antes de usar bats | `4c9a4a3` |
| **[BLOQUEANTE]** `docs/INSTALACION.md` seguía con la cifra falsa de «Siete pruebas» | Cifra correcta + nota de que la revisión visual sí se hizo en navegador real | `a42362b` |
| **[ALCANCE]** El catálogo se había ampliado más allá del plan y la prueba afirmaba un «esquema del portal» no verificable | Referencia verificable: **cada clave de primer nivel tiene que declararla también un kit que el portal ya lee** (arriendos, baserow, dolibarr, memos, nextcloud); las dos excepciones quedan escritas | `a42362b`, `3db4876` |
| **[ALCANCE]** La trampa de foco no la pedía el plan y el test ataba nombres internos | Aceptada como enmienda (la regla global de César lo exige) y el test reescrito por **comportamiento**, no por nombres | `2e24160` |
| **[ALCANCE]** El drawer no era diálogo ni tenía nombre accesible, y el fondo seguía en el árbol | `role="dialog"` + `aria-modal` + `aria-label`, fondo `inert` y overlay fuera del contenedor inerte | `1f7f967` |
| **[MENOR]** La ayuda de privacidad prometía buscar por «número de ticket (TK-…)» pero la búsqueda solo encontraba el id desnudo | La búsqueda acepta las dos formas | `67dbe24` |
| **[MENOR]** La guarda del `.env` era más estrecha que la exclusión del `tar`: un `.envrc` se iba en claro sin detección | Exclusión y guardas cubren toda la familia `.env*` + caso nuevo | `c4e694c` |
| **[MENOR]** `docs/PRIVACIDAD.md` afirmaba un 404 sin evidencia | Salida real de los cinco `curl`, pegada | `a42362b` |
| **[MENOR]** `docs/DESPLIEGUE.md` afirmaba un verde que nadie había visto | Se dice qué hace el job, no que salga bien | `3db4876` |
| **[MENOR]** La tabla de privacidad no declaraba id, categorías y campos | La tabla los declara | `3db4876` |
| **[MENOR]** Versiones de `bats` y `shellcheck` sin registrar, y SHA256 de shellcheck sin comprobar | Versiones registradas; **SHA256 comprobado contra el release oficial** (calza) e integridad de `bats@1.13.0` fijada en la CI | `0a9d39e` |
| **[MENOR]** El YAML del catálogo nunca se había parseado con un parser real | Parseo real con PyYAML en la evidencia + prueba que no depende de PyYAML | `b2e6da3` |
| **[MENOR]** `aria-label` con literales distintos de los del plan; el buscador de procedimientos sin nombre accesible | Literales del plan + nombre accesible en el tercer buscador | `2e24160`, `1f7f967` |
| **[MENOR]** Errata en `docs/PRIVACIDAD.md` | Corregida | `a42362b` |
| **[MENOR]** Un `var(--hf-…)` mal escrito dejaba esa regla sin medir y la suite en verde | Prueba que exige que todo `var(--hf-…)` resuelva a un hexadecimal | `1f7f967` |

**Lo que queda pendiente de la revisión:** la **aprobación**. El diff toca
`.github/workflows/ci.yml`, que la skill marca como **zona sensible**, y MiniMax no puede
aprobar zona sensible: la salida del intento fue `BLOQUEADO: zona sensible, MiniMax no puede
aprobar: .github/workflows/ci.yml` (rc=5). Para cerrarla hace falta **Codex, Gemini o Copilot**,
que en esta sesión no tienen cuota. No se forzó con otra cadena ni se reintentó en bucle.
**Ninguna casa externa ha revisado este trabajo.**

## Evidencia
Verificaciones en `.superpowers/minimax/soporte-mvp/verificacion.txt` (solo la escribe
`verificar.sh`; cada bloque lleva su código de salida real):

| Fase | Comando | exit |
|---|---|---|
| Línea base | `npm test` (53 tests) · `npm run typecheck` · `npm run lint` | 0 · 0 · 0 |
| Tareas 1-6 | rojo y verde de cada tarea (foco, privacidad, CI, respaldo, interfaz, despliegue) | 0 (rojo) / 0 |
| **Revisión** | verdes de las tareas tocadas por la revisión (marca, CI, respaldo, interfaz, catálogo, privacidad) | 0 |
| **Final** | `npm test` (115) · `npm run typecheck` · `npm run lint` · `npm run test:bats` (17 casos) · `npm run lint:shell` · `shellcheck --version` · `bats --version` · `red-team-fuzzer .` · `universal-pattern-detector --with-semgrep .` · SHA256 de shellcheck · integridad de bats · parseo del YAML | **todo 0** |

- Suite completa: **115 tests, 0 fallos** (53 al inicio). `tsc --noEmit` limpio; ESLint 0 errores
  (3 warnings preexistentes). bats **1.13.0** y shellcheck **0.11.0** medidos en local.
- **SHA256 de shellcheck 0.11.0 comprobado hoy contra el release oficial**: el artefacto
  `shellcheck-v0.11.0.linux.x86_64.tar.xz` da `8c3be12b…227198`, el mismo valor que fija el
  workflow. Deja de ser un «NO VERIFICADO».
- `red-team-fuzzer`: 0 ALTO, 0 MEDIO. Alcance: diff contra la base (25 ficheros).
- `universal-pattern-detector --with-semgrep`: 0 ALTO, 0 MEDIO, **1 BAJO** — «Método Extenso» en
  `app/page.tsx:10` (el componente `Report`, **preexistente**: el plan deja el núcleo denso fuera
  de alcance; su medición sube de 72 a 99 líneas al crecer el fichero). Los dos escáneres **no
  prueban ausencia de vulnerabilidades** y su alcance real (cambiados frente a la base git) queda
  escrito aquí y en la evidencia.
- `npm run build:portable` en verde (compila la UI con los cambios).
- `npm run check:coolify` **no se ejecutó**: necesita el demonio de Docker, que este carril no
  puede usar. Lo corre la CI de GitHub.

## Verificación visual en vivo (navegador real)
Servidor portable local con datos de prueba (Node 22, SQLite sembrado con la semilla del kit) y
recorrido con navegador real. Capturas en `~/Dev/reports/personal/capturas/`:

| Captura | Qué muestra |
|---|---|
| `soporte-01-acceso-1440.png` | Pantalla de acceso (hoja propia del servidor portable) |
| `soporte-02-resumen-1440.png` | Resumen con la marca Hefesto: fondo `--hf-bg`, acción principal `--hf-accent` |
| `soporte-03-tickets-ayuda-1440.png` | Texto de ayuda de privacidad bajo el buscador de tickets |
| `soporte-04-foco-buscador-1440.png` | Foco visible en el buscador (anillo `--hf-focus`) |
| `soporte-05-drawer-teclado-1440.png` | Drawer abierto **desde el teclado** (barra espaciadora) |
| `soporte-06-clientes-ayuda-1440.png` | Ayuda del buscador de clientes |
| `soporte-07-tickets-ayuda-390.png` | Móvil 390×844: la tabla no se rompe y la ayuda se ve |
| `soporte-08-acceso-390.png` | Acceso en móvil |
| `soporte-09-anillo-fila-1440.png` | **Anillo de foco de la fila** (nuevo) |
| `soporte-10-drawer-foco-dentro-1440.png` | **El foco dentro del drawer al abrirlo** (nuevo) |
| `soporte-11-drawer-dialogo-1440.png` | **El drawer como diálogo con el fondo inerte** (nuevo) |

Medido en el navegador (no a ojo):
- `body`: fondo `rgb(245,246,248)` = `--hf-bg`, texto `rgb(26,29,36)` = `--hf-text` → **15,60:1**.
- Ayuda de privacidad: `rgb(90,96,112)` = `--hf-muted` → **5,81:1**.
- Borde del campo de búsqueda: `rgb(123,132,156)` = `--hf-field-border` → **3,73:1** (WCAG 1.4.11).
- Foco: `outline: rgb(15,118,110) solid 2px` = `--hf-focus`.
- **Fila enfocada por teclado**: `:focus-visible` casa y el anillo mide `rgb(15,118,110) solid 2px`
  con `outline-offset: -2px` (WCAG 2.4.7).
- **El overlay atrapa el foco**: al abrirlo, el foco entra (botón «Cerrar ticket»); **ocho
  pulsaciones de `Tab` seguidas no sacan el foco del drawer**; `Esc` lo cierra y **devuelve el
  foco a la `<tr>`** que lo abrió (`document.activeElement` = la fila).
- **El fondo queda inerte** con el overlay abierto (`inert` presente en `.app`) y **el drawer no**:
  por eso el overlay se movió fuera de `.app` (si cuelga de él, el atributo lo alcanza y el drawer
  se queda sin foco). Con el formulario abierto encima, **el drawer queda inerte** y, al cerrarlo
  con `Esc`, **el foco vuelve al drawer**.
- Teclado: la **barra espaciadora abre** el ticket desde la tabla de horas.
- **Modo oscuro: este kit no lo tiene** (0 reglas con `prefers-color-scheme` o `data-theme`): es
  un tema claro único. Se declara, no se simula.
- El buscador **no exige un mínimo de caracteres**: filtra por subcadena en el navegador desde el
  primer carácter (no hay `minlength`). Se documenta; no se cambió el comportamiento de filtrado
  porque está fuera del alcance del plan.

## Desviaciones del plan sellado (honestas)

1. **Base del plan y sellado.** El plan corregido se selló a las **06:15** con base `e3edf7f`. Las
   tareas 1 a 4 se commitearon **antes** del sellado (`be69f7e` 05:59, `1c4be9a` 06:02,
   `8798232` 06:06, `e3edf7f` 06:08), contra el borrador que el plan corrige. **El plan no se
   re-sella** (es intocable salvo re-plan del arquitecto) y **queda declarado aquí**.
2. **Commits fuera de la base del plan** (todo lo posterior al sellado, con su hora):
   `e9d81a7` 10:20, `b2e6da3` 10:45, `2e24160` 11:04, `4c9a4a3` 11:04, `3c491f8` 11:04,
   `a42362b` 11:04, `b26070a` 11:04, `0a9d39e` 11:15, `3db4876` 11:15, `fcf9fcf` 11:15,
   `ece4339` 16:55, `1f7f967` 17:03, `a62d8ea` 16:51 (hora del cherry-pick; el commit original es
   de las 16:51), `33f8be3` 17:29.
3. **`tests/privacidad.test.mjs`**: el estado de ejemplo del plan no resolvía el ticket, y
   `tickets.resolution` / `tickets.verification` **solo existen en el modelo después de
   resolver**: la prueba de «todo campo declarado existe en el modelo» medía un estado que el kit
   nunca produce. Se añadió el paso `resolve` (una línea) en vez de rebajar la exigencia.
4. **`tests/ci.test.mjs`**: el regex del plan para el chequeo de versión de bats pedía
   `\^Bats 1\.13\.0\$`, pero el comando de la CI es `grep -qE '^Bats 1\.13\.0$'`: el `\^`/`\$`
   escapados no casarían y, además, **romperían** el `grep` en la CI (verificado: `grep -qE
   '\^Bats 1\.13\.0\$'` no casa con `Bats 1.13.0`). Se corrigió **el regex de la prueba**, no el
   comando de la CI.
5. **Tarea 5 ampliada** con el cierre con `Esc`, la devolución del foco y la trampa de foco: la
   regla global de César («lo que se abre atrapa el foco y cierra con `Esc`») lo exige y el plan
   sellado no lo cubría. En el camino, `tsc` detectó dos fallos que el typecheck del plan no
   habría visto: una llave que faltaba en los dos `onKeyDown` y la colisión de nombre entre la
   variable del `map` y el parámetro del evento (se renombró a `entrada`).
6. **El plan，默认 `npm run build:portable` figuraba como “no ejecutar”**: se ejecutó porque no
   necesita Docker (solo `npm run build --prefix portable`) y es la prueba de que la UI
   modificada compila. Lo que sí necesita Docker (`check:coolify`) no se ejecutó.
7. **`catalogo.yaml`**: se amplió con las once claves del encargo (id, software con licencia y
   SPDX, digest del compose, receta, variables, despliegue, respaldo con alcance/prueba/frecuencia,
   secretos y datos personales) y con su test. La **licencia y el SPDX quedan en `null` con el
   hueco documentado**: el repositorio no declara licencia (no hay fichero `LICENSE`) y no se
   inventa un SPDX. **La ampliación queda atada a la suite**: si cambia `compose.supabase.yaml`, el
   digest y la lista de variables dejan de calzar y la prueba falla hasta que se copien. Es una
   guarda deliberada (el catálogo no puede mentir sobre lo que despliega), pero implica que cada
   cambio del compose toca el catálogo.
8. **La trampa de foco del overlay** (Tarea 5), **la familia `.env*` del respaldo** (Tarea 4), **el
   diálogo y el fondo inerte** (Tarea 5) y **el inventario de privacidad derivado del modelo
   entero** son añadidos que el plan no pedía: los encontraron la revisión y los carriles
   paralelos, y todos son exigidos por las reglas globales (WCAG 2.2 AA, «el `.env` nunca viaja en
   claro» y «la puerta no puede controlar solo lo que dice controlar»). Todos van con sus pruebas.

## Pendientes que quedan escritos

1. **La regla de «campo nuevo» del inventario es NOMINAL, no semántica.** Un campo de dato
   personal con un **nombre técnico mal elegido en el catálogo técnico** pasaría inadvertido: la
   puerta decide por el nombre, no por el tipo. Lo siguiente es **atar el inventario a los tipos
   del modelo** (y no a los nombres), para que la clasificación no dependa de cómo se llamó al
   campo. Queda declarado por el carril que hizo el inventario (`83459c8`, integrado en `a62d8ea`).
2. **La aprobación de la revisión** (ver arriba): pendiente por cuota de las casas de la sesión y
   por la zona sensible del workflow.
3. **`spdx` y `digest_compose`**: son las dos claves del catálogo que **ningún otro kit** declara;
   quedan como excepción escrita y necesitan el visto bueno de César (o del arquitecto) para
   quedarse, igual que el acoplamiento de la suite al `compose.supabase.yaml`.
4. **`pnpm-workspace.yaml`**: el instalador es dueño de las líneas `storeDir`, `cacheDir` y
   `packageImportMethod` (las escribe en cada instalación, según el alcance) y el plan obliga a
   commitearlas. La versión commiteada es la del **ámbito del proyecto** (`.sites-runtime/pnpm-store`,
   ruta relativa dentro del repo, sin rutas absolutas de ninguna máquina). En el ámbito
   «workspace» el instalador escribe la forma con `${SITES_PNPM_SHARED_STORE:-…}`; si César
   quiere que el repositorio lleve esa forma por defecto, hay que decidirlo y cambiar el
   instalador.
5. **Modo oscuro**: el kit no lo tiene (tema claro único). La capa de tokens del kit
   `hefesto-laravel-ui` sí define un tema oscuro, pero esta app no lo consume: quedaría para un
   trabajo aparte.
6. **La paginación del informe imprimible** sigue pendiente (no entra en el alcance de este
   carril).

## Bloqueos

1. **Los cinco `hefesto/laravel-*` dan 404 en Packagist** (comprobado hoy con `curl` contra
   `repo.packagist.org`, los cinco) y este kit no es Laravel ni tiene Composer: no son adoptables
   tal cual. Se traslada el vocabulario y los tokens; no se disfraza.
2. **El job `coolify` queda apagado** y no se arregla: la GitHub App `hefesto-coolify` no terminó
   su registro (sin `app_id` ni `installation_id`), la organización tiene **desactivadas las deploy
   keys** (sin una de las dos, Coolify no puede clonar el repositorio privado) y **Coolify solo
   escucha en la VPN** (`10.77.0.1:8000`), a la que ningún runner de GitHub llega. Encenderlo
   exige registrar la App o habilitar las deploy keys, un runner propio con la etiqueta `coolify`,
   `COOLIFY_URL`, `COOLIFY_APP_UUID`, el secreto `COOLIFY_TOKEN` y `COOLIFY_DESPLIEGUE=true`.
3. **La revisión final queda pendiente por cuota** (ver arriba). No es un fallo del trabajo: es
   que la única casa con cuota no puede aprobar zona sensible.
4. **El plan y la revisión son PROVISIONALES**: la crítica del plan fueron rondas del propio
   MiniMax y la revisión final sale del mismo panel. **Ninguna casa externa ha revisado este
   trabajo.**
5. **La CI de GitHub no se puede ejecutar desde aquí**: este carril no publica la rama. Los
   pasos nuevos de la CI (bats, shellcheck y la integridad del paquete) solo se han verificado en
   local, con las versiones fijadas y el SHA256 comprobado contra el release oficial.
6. **Checkout compartido**: en este checkout trabaja en paralelo otro carril (el del
   endurecimiento del respaldo, commit `ece4339`, ya integrado en esta rama). Los commits de este
   informe se hicieron con `git commit --only -- <rutas>` para no mezclar trabajo ajeno.
