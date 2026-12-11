# hefesto-taller-v2.1-supabase-odoo — transformación al stack de Hefesto (6-dic-2026)

```
Repo: Hefesto-spa/hefesto-taller-v2.1-supabase-odoo
Estado inicial: develop y main sin CI ni scripts test/typecheck; la CI (y los scripts) solo vivían en
  plan/w3-kits-odoo-a-hefesto-taller-v2.1-supabase-odoo, con run 1 en failure («Analisis estatico»: TS2688 @cloudflare/workers-types y node).
  Worktree previo abandonado (/home/cesar/Dev/ai-worktrees/transform-taller-5dic, último cambio 07:08) con el contenido
  de plan/* rebasado sobre develop; lo reutilicé. no había PR de consolidación documental en este repo.
Qué hice: CI real, bugfix de la imagen, workflow de despliegue, contraste WCAG 2.2 AA medido, catálogo; dos PR a
  develop, release a main, despliegue verificado hasta «imagen sana».
PR: #2 https://github.com/Hefesto-spa/hefesto-taller-v2.1-supabase-odoo/pull/2 (merge develop eb10971) y #3 https://github.com/Hefesto-spa/hefesto-taller-v2.1-supabase-odoo/pull/3 (merge develop bbb33a0)
Release main: #4 https://github.com/Hefesto-spa/hefesto-taller-v2.1-supabase-odoo/pull/4 -> 3715f69
CI: verde en los tres PR (suite, tipos, lint y contrato de despliegue; buscar secretos; CodeQL en la release).
Producción: Despliegue run 47664432952 en main: imagen hefesto-taller-v2.1-supabase-odoo:3715f69 (sha256:84e1f1e78453) construida, sin .env,
  contenedor healthy, /health {"status":"ok"}, /api/workshop sin sesión = 401. Coolify: SIN ALTA (0 aplicaciones), ver bloqueos.
Qué quedó a medias: alta en Coolify, autenticación contra Hefesto + MFA, privacidad por HTTP, a11y fuera del contraste.
```

## Qué cambió (commits en `main`)

1. **CI** (`.github/workflows/ci.yml`): `npm run install:ci` (el instalador del kit) antes del análisis; acciones por SHA
   de 40 verificadas contra GitHub (`actions/checkout` v7.0.1 `3d3c42e5…`, `actions/setup-node` v7.2.0 `8fccf151…`);
   gitleaks 8.30.1 como binario con checksum (la action exige licencia en privados y venía sin SHA);
   `permissions: contents: read`; Node 22. `tests/ci.test.mjs` custodia todo eso y que la CI **solo llame a scripts que
   `package.json` declara** (se vio fallar contra el workflow viejo).
2. **`.openai/hosting.json` versionado**: lo importa `vite.config.ts` y nunca estuvo en Git → en un clon limpio el
   typecheck muere con `TS2307`. Solo nombres de bindings (`d1: "DB"`, `r2: null`), sin secretos.
3. **Lint en verde**: ESLint recorría `.sites-runtime/` (almacén de pnpm) y se caía por memoria; `no-explicit-any`
   acotado a `app/` y `lib/`; carga inicial en efecto justificada en línea.
4. **Bugfix de la imagen de producción**: `portable/Dockerfile` instalaba en `/app/portable` y `/app/app/page.tsx` no
   resolvía `react` → **la imagen que usa Coolify no construía**. Regresión del commit heredado de `plan/*`.
   `tests/imagen.test.mjs` fija la regla.
5. **`desplegar.yml`** con `github.repository == 'Hefesto-spa/hefesto-taller-v2.1-supabase-odoo'`: job `imagen` (build, sin credenciales,
   healthy, 401 sin sesión) y job `coolify` (API de deploy + espera) apagado tras `vars.COOLIFY_DESPLIEGUE`.
   `tests/despliegue.test.mjs` rechaza la condición vieja `buguenocesar92/*` y, en CI, compara con `GITHUB_REPOSITORY`.
6. **Contraste WCAG 2.2 AA medido** en `app/globals.css` y en la pantalla de acceso (`portable/server.mjs`): colores
   oscurecidos conservando tono y saturación, bordes de campo a `#7b849c` (kit `hefesto-laravel-ui`), foco ≥ 3:1.
   `tests/contraste.test.mjs` (1.4.3 y 1.4.11) se vio en rojo antes.
7. **`catalogo.yaml`** en la raíz del kit (formato de los demás kits): estado real, sin URL, variables exactas de
   `compose.supabase.yaml`. `tests/catalogo.test.mjs` impide que mienta.

Suite local final: 48 tests en verde; typecheck, lint, build portable, check:coolify y gitleaks en verde.

## Correcciones al diagnóstico del encargo (con evidencia)

- **No había «4 PRs abiertos»**: los PR #2 de consolidación de arriendos, cotizaciones y soporte ya estaban
  **mergeados** a develop; reservas y taller no tenían ninguno.
- **«Solo reservas y taller declaran test/typecheck/…»: no es así.** En `develop`/`main` no lo declara **ninguna**; en
  las ramas `plan/*` lo declaran **las cinco**. Por eso la CI de las cinco corre los cinco scripts y el candado de
  `ci.test.mjs` lo verifica.
- **Defecto 3 del encargo (`portable.test.mjs` y `respaldo.test.mjs` fallando) no se reproduce**: 4/4 en verde en el worktree, en el checkout principal sin `node_modules` y sin `portable/dist`; el run 1 de CI ya decía `fail 0`. La línea «el respaldo no es restaurable: status=failed» es la salida esperada de un test negativo. No se tocó.
- Dos defectos no diagnosticados que también rompían: `hosting.json` sin versionar y la imagen que no construía.

## Bloqueos (decisiones que no son mías)

- **Coolify, sin alta** (sigue con 0 aplicaciones; no dejé ninguna a medias):
  - La GitHub App `hefesto-coolify` no terminó su registro: `app_id`, `installation_id` y `client_id` vacíos; listar sus
    repos y crear la aplicación devuelven `{"message":"Server Error"}`.
  - La alternativa, deploy key de solo lectura, la rechaza GitHub: `Deploy keys are disabled for this repository` (HTTP 422,
    política de la organización).
  - **Decisión para César**: completar e instalar la GitHub App en `Hefesto-spa`, o permitir deploy keys. Después, crear
    la aplicación (docker compose, `/compose.supabase.yaml`, rama `main`, servicio `taller`, puerto 3000).
  - **Variables que faltan** (no inventé valores): `ADMIN_PASSWORD`, `PUBLIC_ORIGIN`, `SUPABASE_URL`,
    `SUPABASE_SECRET_KEY`. Con valor por defecto del compose: `COOKIE_SECURE=true`, `WORKSHOP_ID=main`. Antes hace falta
    el proyecto Supabase y aplicar `supabase/migrations/202610130001_hefesto_taller.sql`.
  - Para encender el job `coolify`: runner con etiqueta `coolify` que llegue a `10.77.0.1:8000` (hoy ninguno: los de GitHub
    no ven la VPN y `infra-contabo` prohíbe ese egreso a los runners de isla), `vars.COOLIFY_URL`,
    `vars.COOLIFY_APP_UUID`, `secrets.COOLIFY_TOKEN` y `vars.COOLIFY_DESPLIEGUE=true`.
- Quedó en Coolify una clave sin uso, `gh-hefesto-taller-v2.1-supabase-odoo` (uuid `itn1yih0phmilsnairm4heus`): la creé para la deploy key antes de que GitHub respondiera que las deploy keys están desactivadas. No está autorizada en ningún repo; **conviene borrarla** desde el panel (no la borré yo).
- **Autenticación contra Hefesto + MFA: no implementada, porque no hay servidor al que conectarse.**
  `hefesto/laravel-acceso` es un paquete de formulario de acceso para Filament (limitadores, sesión acotada, MFA por
  correo): no publica `/.well-known/openid-configuration`, `/authorize`, `/token` ni `/userinfo`; su README trata el SSO
  como un **proveedor externo** (`Exenciones\SesionSso`). `hefesto/laravel-mfa` dice textual: «No une los sistemas ni es
  un ingreso único». No hay Keycloak/Authentik/Zitadel en la infraestructura. Construir un cliente OIDC contra un
  servidor que no existe sería inventar alcance. **Decisión pendiente**: qué proveedor de identidad central tiene Hefesto.
  Hoy la app se protege con contraseña de administrador (scrypt, ≥16 caracteres, 10 intentos/15 min, cookie HttpOnly
  SameSite=Strict, CSP con nonce).
- **Privacidad / `comoSeBusca()`: no aplica tal como se planteó.** `comoSeBusca()` es un método PHP en proceso de
  `Hefesto\Shared\Privacidad\Contratos\BuscaTitulares` (el panel Filament lo usa como `helperText`); no existe un
  contrato HTTP. Además, el servidor de la app no tiene buscador de personas: sus únicas rutas son `/health`, `/login`,
  `/api/login`, `/api/logout` y `/api/workshop` (estado completo para el administrador autenticado), y la búsqueda de
  clientes es un `.filter(...includes(query))` en el navegador. Si el portal necesita buscar titulares en estos kits, hay
  que definir primero ese contrato HTTP.

## Pendientes menores (no bloquean)

- Accesibilidad fuera de lo medido: estilos en línea del TSX, teclado, tamaño de objetivo (2.5.8), lector de pantalla.
- `/health` informa `version: 0.0.0`: la imagen final no copia `portable/package.json`.
- Dependabot marca 109 vulnerabilidades en la rama por defecto (9 críticas, 28 altas): fuera de este carril.
- El checkout principal sigue en su rama `plan/*` y las ramas `plan/*` siguen en el remoto: no las toqué ni las borré.
