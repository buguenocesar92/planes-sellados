# hefesto-taller-v2.1-supabase-odoo — transformación total a Hefesto (8-dic-2026)

```
Repo: Hefesto-spa/hefesto-taller-v2.1-supabase-odoo
Rama: feature/minimax-transformacion-grupo-b-taller-20261208 (5 commits locales) desde origin/main 3715f69
Worktree: /home/cesar/ai-worktrees/hefesto-taller-grupo-b-20261208
Estado inicial: main ya traía el Grupo A commiteado (catálogo, contraste WCAG 2.2 AA medido, CI de la organización,
  condición de repo ya correcta en Hefesto-spa). Faltaban los cuatro puntos vivos del encargo.
Qué hice: el módulo de privacidad con base legal por sistema y comoSeBusca() público, la CI que corre la suite real
  (bats + shellcheck), la marca Hefesto con los tokens del kit y el teclado cerrado, el despliegue con una sola fuente
  y el estado real, y las dos obligaciones que el contrato de búsqueda_shared le deja a quien implementa.
Sin push, PR ni merge (el encargo los excluye). Plan provisional: ninguna otra casa de la cadena tiene cuota.
`revisar`: SALIDA 5 — BLOQUEADO (zona sensible de CI; solo queda MiniMax). Las compuertas mecánicas pasaron.
```

## Qué cambió (5 commits, todos locales en la rama)

1. **`privacidad: declara la base legal por sistema y como se busca a una persona`** — `lib/privacidad.ts` declara los
   diez sistemas que el kit trata de verdad (clientes, proveedores, órdenes, agenda, equipo técnico, cobros y caja,
   garantías, datos del taller, bitácora, respaldo) con su base del art. 12 de la Ley 21.719 y sus categorías; el
   vocabulario es el de `hefesto/laravel-shared` (catálogos cerrados de base y de categoría). `comoSeBusca()` es una
   **función pública y sin interfaz** (el kit no depende de ningún paquete de panel y en el ecosistema no hay
   contrato `DescribeComoSeBusca`; la municipal 1.24 no tiene esa clase) y dice la verdad: se busca por el nombre del
   cliente y por el correo, y **no hay búsqueda por RUT**. `docs/PRIVACIDAD.md` deja la declaración escrita;
   `tests/privacidad.test.mjs` (9 pruebas) falla si aparece un campo personal nuevo en el modelo sin declarar.
2. **`ci: corre la suite real completa (bats y shellcheck) en cada push`** — la puerta de respaldo era un **verde
   falso**: `tests/backup_restore.bats` (6 pruebas) pasa en local, pero `npm test` solo ve los `.mjs`, así que ningún
   job lo ejecutaba; y ningún script de `scripts/` pasaba por shellcheck. La CI instala `bats@1.13.0` (versión fijada)
   y shellcheck 0.11.0 con su SHA256, y corre ambos; `permissions: contents: read` y las acciones por SHA se quedan.
3. **`interfaz: toma la marca Hefesto y cierra el teclado que faltaba`** — el caparazón (fondo, superficie, texto,
   bordes, campos, foco, acción principal y la placa de la marca) sale de los tokens `--hf-*` que publica
   `hefesto-laravel-ui` en su `ds-bundle`; el acento propio del taller se conserva. El contrato queda en
   `docs/marca-hefesto.json` y una prueba falla si la hoja se aparta de él. La fila de pagos abría la orden con
   `onClick` sin teclado: ahora recibe `tabIndex` y Enter con anillo de foco visible, el cajón y el formulario cierran
   con `Esc`, y los botones de texto y los de la caja de ayuda alcanzan los 24 px de WCAG 2.5.8.
4. **`despliegue: la condicion de repo sale de una sola fuente y el catalogo dice el estado real`** — la condición ya
   era `Hefesto-spa/hefesto-taller-v2.1-supabase-odoo` (verificada contra GitHub: `origin/main` = `main` = `3715f69`);
   lo que faltaba era que no pudiera quedarse atrás, y ahora una prueba la compara con `catalogo.yaml`. El catálogo
   registra el estado real, incluido el job `coolify` apagado.
5. **`privacidad: el buscador exige un minimo de caracteres y acota los resultados`** — el contrato `BuscaTitulares`
   de `hefesto/laravel-shared` le deja al que implementa dos obligaciones que el módulo no puede imponer por código:
   exigir un mínimo de caracteres y acotar los resultados, porque el buscador es la superficie por donde se puede
   enumerar el padrón. Ahora hay `busquedaActiva()` (tres caracteres) y `acota()` (veinte resultados), las tres
   pantallas de búsqueda los usan y el texto de ayuda lo dice. Además, el workflow de despliegue nombra las dos razones
   de la organización que dejan el job de Coolify apagado, el catálogo registra que los cinco paquetes `hefesto/*` no
   son instalables y una prueba impide que el kit declare dependencias de PHP.

## Los cinco puntos del encargo

| Punto | Estado | Evidencia |
|---|---|---|
| (a) Paquetes compartidos | **parcial por bloqueo** | Los cinco `hefesto/laravel-{acceso,mfa,shared,panel-base,ui}` dan **404** en Packagist (`repo.packagist.org/p2/hefesto/*.json`, comprobado hoy). Lo trasladable sí está: el vocabulario de privacidad (`lib/privacidad.ts`) y los tokens de marca (`docs/marca-hefesto.json`). `tests/catalogo.test.mjs` impide declarar esas dependencias o un `composer.json`. |
| (b) Privacidad | **verde** | `lib/privacidad.ts` con base legal por sistema, `comoSeBusca()` público y sin interfaz, sin búsqueda por RUT; la ayuda aparece en las dos pantallas de búsqueda y las diez bases en Configuración (verificado en vivo). |
| (c) CI de la organización | **verde** | Node 22, `permissions: contents: read`, acciones por SHA de 40, bats 1.13.0 y shellcheck 0.11.0 con checksum, y la suite real corre en cada push. |
| (d) Despliegue | **verde en la condición, apagado en Coolify** | La condición ya apuntaba a `Hefesto-spa/*` y no hubo que corregirla; ahora sale de una sola fuente con el catálogo. El job `coolify` sigue apagado (documentado). |
| (e) Interfaz Hefesto, WCAG 2.2 AA | **verde** | Tokens `--hf-*` del kit adoptados y blindados por prueba; contraste 1.4.3/1.4.11 sigue medido por `tests/contraste.test.mjs`; teclado, `Esc` y 24 px verificados en vivo. |

## Verificaciones (códigos de salida reales, `verificar.sh`)

```
tarea 1  rojo  exit=1   →  verde exit=0     node --test tests/privacidad.test.mjs
tarea 2  rojo  exit=1   →  verde exit=0     node --test tests/ci.test.mjs && npm run test:bats && npm run lint:shell
tarea 3  rojo  exit=1   →  verde exit=1  →  verde exit=0    marca + teclado + contraste
tarea 4  rojo  exit=1   →  verde exit=0     node --test tests/despliegue.test.mjs tests/catalogo.test.mjs
tarea 5  rojo  exit=1  →  rojo exit=1  →  verde exit=0     privacidad + catálogo + despliegue
final    suite completa  exit=0   npm test (79) + typecheck + lint + bats (6/6) + shellcheck + build:portable + check:coolify
final    red-team-fuzzer .            exit=0   0 ALTO, 0 MEDIO (17 archivos)
final    universal-pattern-detector  exit=0   0 ALTO, 0 MEDIO, 0 BAJO (con semgrep)
```

El `exit=1` en verde de la tarea 3 fue un error mío: mi test de marca buscaba el selector `input,select,textarea` y la
hoja usa `select,input,textarea`. Corregido, la misma línea de verificación volvió a salir en 0.

## Verificación en vivo (servidor portable + Playwright)

Marca aplicada (placa de la marca en `--hf-brand-dark`, acción principal en `--hf-accent`, acento naranja del taller
conservado en la sección activa); el texto de privacidad bajo el buscador y las diez bases legales en Configuración;
la fila con `Enter` abre la orden y `Esc` cierra el cajón; anillo de foco `#0f766e`; el mínimo de tres caracteres
verificado en vivo (2 caracteres no filtran, 3 sí). Capturas en `reports/personal/capturas/taller-*.png`.
Dos errores de consola **preexistentes** y ajenos al cambio: la hoja de Google Fonts bloqueada por la CSP del kit y el
favicon inexistente.

## Correcciones al diagnóstico del encargo (con evidencia)

- **La condición de repo no estaba mal**: ya era `Hefesto-spa/hefesto-taller-v2.1-supabase-odoo` en `desplegar.yml`
  (líneas 42 y 100), y el remoto del repo es `git@github.com:Hefesto-spa/...`. Comprobado contra GitHub: `origin/main`
  = `main` = `3715f69`. El encargo suponía que este repo había nacido en la cuenta personal; en este ya estaba en la
  organización, así que lo que hice fue blindarlo (una sola fuente con el catálogo), no corregirlo.
- **El kit no es Laravel**: es Next.js/React 19 con su servidor portable. Los paquetes `hefesto/laravel-*` no solo dan
  404: aunque existieran, no habría dónde instalarlos.
- **La puerta de respaldo era un verde falso**, igual que en el carril de arriendos: `npm test` (`node --test
  "tests/**/*.test.mjs"`) nunca ejecutó el `.bats` ni pasó por shellcheck los siete scripts de `scripts/`.
- **`comoSeBusca()` no es un método HTTP**: en el kit no hay buscador de personas en el servidor (la búsqueda es un
  filtro en el navegador del administrador autenticado), y el contrato `BuscaTitulares` de `hefesto/laravel-shared` es
  una interfaz PHP de panel. Se trasladó como **función pública sin interfaz**, que es lo que pedía el encargo.
- **El contrato `BuscaTitulares` impone dos obligaciones** que el encargo no mencionaba (mínimo de caracteres y cota de
  resultados, "el buscador es la superficie por donde se puede ENUMERAR el padrón"): implementadas en la tarea 5.

## Bloqueos (decisiones que no son mías)

- **Los cinco paquetes `hefesto/laravel-*` dan 404 en Packagist.** No son adoptables tal cual y este kit no es Laravel.
  De esa pila se trasladó lo que no depende del lenguaje: el **vocabulario de privacidad** (catálogos cerrados de base
  de licitud y de categoría de dato, el contrato `BuscaTitulares`) y los **tokens de marca** (`--hf-*` del `ds-bundle`).
  No se creó `composer.json` ni dependencia de PHP, y una prueba nueva impide que aparezca.
- **Autenticación contra Hefesto y MFA: sin implementarse, porque no hay servidor al que conectarse.**
  `hefesto/laravel-acceso` es un paquete de acceso para panel (sin OIDC) y `hefesto/laravel-mfa` no une sistemas. Hoy
  la app se protege con la contraseña de administrador del kit. `acceso_hefesto` queda **pendiente** en el catálogo,
  con el motivo. **Decisión pendiente**: qué proveedor de identidad central tiene Hefesto.
- **El job `coolify` sigue apagado** (documentado, no arreglado): la variable `vars.COOLIFY_DESPLIEGUE`, el runner con
  etiqueta `coolify` que llegue a `10.77.0.1:8000` (hoy ninguno), la GitHub App `hefesto-coolify` sin registrar
  (`app_id`, `installation_id`, `client_id` vacíos) y las deploy keys desactivadas por la política de la organización.
  **Variables que faltan**: `ADMIN_PASSWORD`, `PUBLIC_ORIGIN`, `SUPABASE_URL`, `SUPABASE_SECRET_KEY`; con defecto
  `COOKIE_SECURE=true` y `WORKSHOP_ID=main`.
- **Sin Docker en este entorno**: no se construyó la imagen de producción ni se arrancó el contenedor. El estado de
  despliegue que se reporta es el de la configuración (`desplegar.yml`, job `imagen`), no el de una imagen sana.
- **La revisión del arquitecto quedó bloqueada**: `revisar` salió 5 (zona sensible de CI: `.github/workflows/`), porque
  en esta sesión solo hay MiniMax; Codex respondió «sin cuota» y Gemini es `agy`, que el encargo prohíbe. El plan
  quedó **provisional** (sellado con `ARQ_CRITICA_PLAN=0`, con el porqué escrito en el propio plan). Compuertas
  mecánicas: **pasadas** (16 bloques de verificación con su código de salida, los dos escáneres en 0 y nada sin
  commitear).

## Pendientes menores (no bloquean)

- Trampa de foco completa dentro del cajón y del formulario (rotación de Tab) y devolución del foco al cerrar: pide E2E
  y el kit no declara `playwright` ni `axe-core` (`tests/ci.test.mjs` lo prohíbe explícitamente).
- Tema oscuro: el `ds-bundle` trae preset oscuro, pero el kit no lo tiene; copiarlo dejaría dos paletas mezcladas.
- La app pública de React/Inertia del stack nuevo no aplica aquí (este kit es Blade/Livewire-free: es Next.js con su
  servidor portable).
- El checkout principal sigue en su rama `plan/*` y no se tocó; el trabajo quedó en la rama y el worktree de arriba.
