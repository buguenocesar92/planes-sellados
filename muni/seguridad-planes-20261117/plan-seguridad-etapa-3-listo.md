# Plan: Seguridad verifica el segundo factor del paquete en el navegador (etapa 3)

> **Nota para quien sella.** `<<BASE_ETAPA3>>` es un marcador. Antes de `sellar`:
> 1. Sustituirlo en TODO el archivo por el SHA completo (40 caracteres) de la punta de la rama
>    `feature/claude-mfa-tres-metodos-20261116` cuando la etapa 2 (`mfa-etapa-2`) quede aprobada:
>    `sed -i "s/<<BASE_ETAPA3>>/$(git -C /tmp/ai-worktrees/seguridad-mfa-tres-metodos rev-parse HEAD)/g" <este plan>`
>    y comprobar que `grep -c '<<BASE_ETAPA3>>' <este plan>` da 0.
> 2. Dejar la receta probada como archivo fijo, copia LITERAL (sin editarla):
>    `install -D -m 755 /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh /home/cesar/.local/share/seg-mfa/seg-e2e.sh`
>    y comprobar `cmp` entre las dos y `bash -n /home/cesar/.local/share/seg-mfa/seg-e2e.sh`.
> 3. Sobre esa punta, con el mismo directorio de estado que usan los comandos del plan, correr una vez
>    `SEG_E2E_ESTADO=/home/cesar/.local/share/seg-mfa/e2e-estado /home/cesar/.local/share/seg-mfa/seg-e2e.sh /tmp/ai-worktrees/seguridad-mfa-tres-metodos preparar`
>    (genera el `.env` de prueba con marca, construye los assets con Node 24 DENTRO de la imagen, instala
>    `e2e/node_modules` y Chromium) y después `… probar consola-sala-pwa --retries=0` y `… bajar`. Con la
>    etapa 2 adentro, `auth.setup` y `consola-sala-pwa` tienen que pasar: es la línea base de esta etapa.
>    `preparar` se corre DESPUÉS de la etapa 2 porque esa etapa cambia `resources/js` (Tarea 4,
>    `Marco.tsx`) y `config/ziggy.php`; esta etapa no toca nada que entre al bundle.
> 4. Si `preparar` aborta con «Ya hay un .env que no es de seg-e2e», NO se borra ni se edita ese `.env`:
>    se avisa y no se sella (la receta se niega a pisar un `.env` ajeno a propósito).
>
> Las referencias archivo:línea de este plan se comprobaron contra `171bd473` (punta de la 1b) más el
> plan sellable de la etapa 2; las de `vendor/muni-graneros/laravel-muni-mfa/` son de la v1.25.2 instalada.

## Diagnóstico

Base de esta etapa: el commit `<<BASE_ETAPA3>>`, punta de la etapa 2 (passkey, autenticador, códigos
de recuperación, `/mfa/respaldo` y el ítem «Métodos de verificación» del menú de la cuenta) en la rama
`feature/claude-mfa-tres-metodos-20261116`; en los comandos va escrito entero porque NO existe ninguna
ref con nombre para esa punta. Paquete `muni-graneros/laravel-muni-mfa` v1.25.2 (`composer.lock`),
Livewire 4.4.8, Filament 5.11.3, `pragmarx/google2fa` 9.1.0, `@playwright/test` 1.61.0 y
`@axe-core/playwright` 4.11.3 (`e2e/package-lock.json`).

**Qué pasa hoy por `/verificar-mfa`.** Doce archivos de `e2e/tests/`, el spec del manual y dos
guiones de `tools/demo/` entran por la pantalla del paquete con las casillas `input.muni-otp` y
`sembrarCodigoMfa` (adaptados en la etapa 1, commit `e925d964`). Todos la tratan como un trámite y
ninguno la prueba: el patrón es `if (page.url().includes('/verificar-mfa')) { …sembrar y teclear… }`.

- `e2e/tests/auth.setup.ts:33-45` es ese `if`: si la pantalla del paquete no aparece, el setup sigue
  igual y termina en `waitForURL(admin|dashboard|consola)` (`:48`). El setup NO prueba el segundo
  factor. Esta etapa no lo toca (lo usan los 65 specs); la afirmación explícita va en los specs
  nuevos (`ingresarHastaElSegundoFactor` exige la URL, el título del paquete, su formulario de salida
  y, en el correo, las seis casillas `input.muni-otp`) y en `consola-sala-pwa.spec.ts`, que pasa a
  exigir el recorrido `/login → /verificar-mfa → /consola/sala` con la misma cuenta que usa el setup.
- `e2e/tests/consola-sala-pwa.spec.ts:56-73` (paso condicional) y `:76`
  (`expect(process.env.MFA_ENABLED === 'false' || …)`): con el segundo factor apagado la sala
  «instalable tras el segundo factor» pasa sin haberlo visto.

**La pantalla de respaldo y la cuenta del setup.** Con la columna `users.mfa_respaldo_ofrecido_en`
(etapa 2), `VerificarMfa::redirectAfterVerification()`
(`vendor/muni-graneros/laravel-muni-mfa/src/Livewire/VerificarMfa.php:636-654`) manda UNA vez a
`/mfa/respaldo` a la cuenta con la columna nula. La cuenta del setup es `supervisor@seguridad.test`
(`auth.setup.ts:8`), que sale de `App\Support\CuentasDemo::cuentas()` (`app/Support/CuentasDemo.php:68`)
y la siembra `RolesSeeder::sembrarUsuariosDemo()` (`database/seeders/RolesSeeder.php:309-326`), que
`DatabaseSeeder` llama primero (`database/seeders/DatabaseSeeder.php:14`) y que corre con el
`migrate --force --seed` del stack. El plan de la etapa 2 sella esa columna en `RolesSeeder` (entre
`$usuario->password = $hash;` y `$usuario->save();`) y en `DemoContextoSeeder::persona()`: los dos
van en su Tarea 2, **Paso 5** (el Paso 6 solo prohíbe tocar cuatro tests PHP). La cuenta del setup,
por lo tanto, NO pasa por `/mfa/respaldo` y no hace falta pulsar «Ahora no, continuar» en el setup.
Si la etapa 2 no la sellara, el setup fallaría en su `waitForURL` de la línea 48 y el primer caso de
`consola-sala-pwa` (Tarea 3) fallaría en su afirmación de rutas, que es justo lo que se quiere ver.

**Restos de la pantalla vieja (solo texto, ningún selector roto).**
- `e2e/tests/auth-anillo-de-foco.spec.ts:8-14`: el comentario dice que `/login` y `/verificar-mfa`
  comparten `resources/views/auth/layout.blade.php`. Ya no: la pantalla del código usa
  `muni-mfa::layout`.
- `tools/demo/capturas-manifiesto.mjs:75`: «deja un código vigente y lo escribe en #code». El
  código real (`capturas-del-manual.mjs:353`) ya escribe en `input.muni-otp`.

**Lo que no cubre ninguna prueba de navegador.**
1. La pantalla del código en sí (`vendor/muni-graneros/laravel-muni-mfa/resources/views/verificar-mfa.blade.php`):
   envío automático al sexto dígito (`:200-203`), código incorrecto con `role="alert"` (`:260-262`) y
   casillas `aria-invalid` + `aria-describedby="mfa-error-code"` (`:229-239`), «Enviar otro código»
   (`:280-292`) con su tope (3 cada 5 min, `config/muni-mfa.php:102`, aviso «Ya pediste varios
   códigos. Espera N minutos antes de pedir otro.», `VerificarMfa.php:267-268`), el bloqueo por
   intentos (5 por minuto, `config/muni-mfa.php:92`; «Demasiados intentos. Espera N segundos antes de
   volver a probar.», `VerificarMfa.php:351-363`) y «¿No eres tú? Cerrar sesión» (`:319-322`), que en
   Seguridad apunta a `salir` (`config/muni-mfa.php:182`, `POST /logout`, `routes/web.php:193-211`,
   redirige a `/login`).
2. axe WCAG 2.2 AA y el recorrido por teclado de `/verificar-mfa`, `/mfa/respaldo` y `/mfa/metodos`,
   en claro y en oscuro. El tema sale de `localStorage.theme` o del sistema y queda en
   `html[data-muni-theme]` (`vendor/…/resources/views/layout.blade.php:31-43`).
3. Todo lo de la etapa 2 en un navegador: registrar e ingresar con autenticador (clave en
   `code[aria-labelledby="mfa-clave-etiqueta"]`, campo `#mfa-codigo-totp` «Código de la aplicación»,
   error `#mfa-error-codigo` «El código no coincide…», `metodos-de-verificacion.blade.php:96-137` y
   `MetodosDeVerificacion.php:232`), passkey (`#mfa-passkey-nombre`, «Agregar passkey», `:226-252`),
   códigos de recuperación de un solo uso (formato `XXXX-XXXX` en mayúsculas,
   `src/Support/CodigosDeRecuperacion.php:19`; error «La credencial ingresada es incorrecta.»,
   `VerificarMfa.php:489`), el selector `fieldset.mfa-metodos` con leyenda «Elige cómo verificarte»
   (`verificar-mfa.blade.php:65-80`; etiquetas «Passkey», «Aplicación autenticadora (TOTP)», «Código
   por correo», «Código de recuperación», `src/Metodos/*.php`) y `/mfa/respaldo` con «Ahora no,
   continuar» / «Continuar» (`metodos-de-verificacion.blade.php:16-29`).
4. Que el paso por el segundo factor (y por `/mfa/respaldo`) no saque a la sala del `scope` del
   manifiesto.
5. Capturas. `docs/capturas/mfa-unificado/` NO existe en esta rama ni en `develop`; ningún test PHP
   las exige (`tests/Feature/CapturasDelManualTest.php` mira `e2e/manual/capturas.spec.ts` y
   `docs/manual/img/`).

**Hechos verificados que el constructor debe respetar.**
- CI: el job `e2e` arma el `.env` con `cp .env.example .env` (`.github/workflows/ci.yml:607`) y no
  define ninguna variable MFA: valen `.env.example:189-190` (`MFA_ENABLED=true`, `MFA_SHOW_CODE=false`).
  Construye con Node 24 (`ci.yml:637`), corre `npm run build`, `npm run app:build` y
  `npm run app:build:espejo` (`ci.yml:650-665`) y la aplicación la levanta el `webServer` de
  `e2e/playwright.config.ts:38-42` (`php artisan serve`), NO Octane. Dos pasos: «Accesibilidad»
  (`ci.yml:767`, archivos cuyo nombre contiene `accesibilidad`, `contraste` o `a11y`; BLOQUEA los PR)
  y el resto (`ci.yml:787`). `tests/Feature/CiEnParaleloTest.php:91` exige que cada
  `e2e/tests/*.spec.ts` caiga en exactamente uno de los dos. Por eso los nombres:
  `mfa-accesibilidad.spec.ts` (bloquea), `mfa-correo.spec.ts` y `mfa-metodos.spec.ts` (resto). `mfa.ts`
  no es spec.
- `e2e/playwright.config.ts:14-16`: sin paralelismo, un worker, un reintento (los comandos del plan
  pasan `--retries=0`). Cada caso nuevo crea su propia cuenta (correo único).
- `e2e/tests/tinker.ts:17-31`: `enLaAplicacion()` entra con `docker exec -i -w /app $E2E_CONTENEDOR php
  artisan tinker` cuando `CI` no está y `E2E_CONTENEDOR` sí (la receta exporta las dos cosas así).
  `sembrarCodigoMfa()` (`tinker.ts:49-51`) escribe la huella y limpia `claveDeFallos`, NO el contador
  por minuto.
- Topes que condicionan los specs: `throttle:credenciales` deja 5 ingresos por minuto POR CUENTA
  (`app/Providers/AppServiceProvider.php:497-506`): ningún caso ingresa más de tres veces con la misma
  cuenta. En `/verificar-mfa` el tope por minuto (5) se mira ANTES que el de fallos por código (5,
  `config/muni-mfa.php:100`), así que el sexto intento del minuto dice «Demasiados intentos» y no
  «Ese código se anuló». Acertar limpia el contador por minuto (`DesafioMfa.php`, `VerificarMfa.php`).
  El alta de TOTP y regenerar códigos comparten `mfa-registro:{id}` (5 por minuto,
  `MetodosDeVerificacion.php:512-524`).
- TOTP: SHA-1, seis dígitos, 30 s, ventana de 8 pasos
  (`vendor/filament/filament/src/Auth/MultiFactor/App/AppAuthentication.php:52`). Al INGRESAR
  (`Metodos/Totp.php:46-50`, `shouldPreventCodeReuse: true`) rechaza el paso ya aceptado y los
  anteriores (`AppAuthentication.php:182-215`); el ALTA (`Totp.php:62`) no registra el paso. `e2e/`
  no trae librería TOTP: se implementa con `node:crypto` (RFC 6238) en `e2e/tests/mfa.ts`.
- Passkey: `residentKey=required`, `userVerification=required` y desafío con `allowCredentials: []`:
  el autenticador virtual es `ctap2` con llave residente y verificación de usuario. Los códigos que
  nacen con la passkey los deja el controlador en la sesión y la página los muestra al refrescarse
  (`MetodosDeVerificacion.php:145-148`, `:559-578`).
- `/mfa/metodos` y `/mfa/respaldo` llevan `mfa.verificado` (`vendor/…/routes/web.php:41-50`), que
  responde **403** con la contraseña sola (`src/Http/Middleware/ExigirMfaVerificado.php`).
- CSP: las pantallas del paquete llevan `PoliticaDelPanel` (`config/muni-mfa.php`, clave
  `'middleware'`), que conserva `'unsafe-inline'` sin nonce-source en `script-src`
  (`app/Support/Csp/PoliticaDelPanel.php:23-37`): axe se inyecta sin `bypassCSP`, igual que
  `panel-a11y-fase4.spec.ts:276`. NO se agrega `bypassCSP`.
- Destinos: `User::homePath()` (`app/Models/User.php:120-137`) manda a operador y supervisor a
  `/consola/sala`, a jefatura a `/admin` y al patrullero a `/`.

**Entorno: el stack de navegador (receta probada).** La receta es
`/home/cesar/.local/share/seg-mfa/seg-e2e.sh` (copia literal de la que se ensayó el 2026-11-17: con
ella pasaron `auth.setup` 1/1 y `consola-sala-pwa.spec.ts` 3/3 sobre la rama sin etapa 2). Uso:
`seg-e2e.sh <árbol> preparar|subir|probar <args de playwright>|estado|bajar`, SIEMPRE con
`SEG_E2E_ESTADO=/home/cesar/.local/share/seg-mfa/e2e-estado` (las claves sintéticas de la base, de
Reverb y de las cuentas demo viven ahí, fuera del árbol, en un subdirectorio por árbol). Lo que hace y
por qué, para que el constructor no lo «arregle»:
- Red propia `seg-e2e-red` en `10.250.78.0/24` (la `10.250.77.0/24` es de `seg-mfa-test`, que corre los
  tests PHP), contenedores `seg-e2e-db` (MariaDB 11 en `tmpfs`), `seg-e2e-redis` y `seg-e2e-app`.
- La app arranca SIN el entrypoint de la imagen y como el CI: `migrate --force --seed`,
  `feature denuncia-en-react encendida`, Reverb en segundo plano y `php artisan serve --no-reload`
  (no Octane). Publica la app en `127.0.0.1:8097` y Reverb en `127.0.0.1:8098`: el 8080 del equipo está
  ocupado por otro proceso, y el bundle se construye con `REVERB_PORT=8098`, el mismo publicado.
- `preparar` construye los assets con `npm ci && npm run build` DENTRO de la imagen
  `seguridad-graneros-app` (Node 24, como `ci.yml:637`), no con el Node del equipo.
- `.env`: lo GENERA desde `.env.example` con la marca `# seg-e2e: generado para pruebas locales, sin
  secretos reales` en la primera línea y se NIEGA a pisar un `.env` sin esa marca (sale 2). Fija
  `APP_ENV=testing`, `MFA_ENABLED=true`, `MFA_SHOW_CODE=false`, `MAIL_MAILER=array` (el código no
  queda en `storage/logs`) y `DEMO_USER_PASSWORD` sintética; `.env` está en `.gitignore`.
- `XDG_CONFIG_HOME=/tmp/.config` y `XDG_DATA_HOME=/tmp/.data` en el contenedor son REQUISITO de la
  siembra por tinker (`docker exec` hereda el entorno del contenedor): en el ensayo, sin ellos
  `enLaAplicacion()`/`sembrarCodigoMfa()` fallaban. Si un spec falla al sembrar, lo primero es
  `docker exec seg-e2e-app printenv XDG_CONFIG_HOME XDG_DATA_HOME`.
- Exporta `BASE_URL=http://localhost:8097` (con `localhost`, no `127.0.0.1`: el `rp_id` de WebAuthn
  sale del host de `APP_URL` y no acepta una IP), `E2E_CONTENEDOR=seg-e2e-app` y `DEMO_USER_PASSWORD`,
  y hace `unset CI` (así `enLaAplicacion()` entra al contenedor y `reuseExistingServer` del
  `webServer` reutiliza la app que ya responde).
- Aborta (sale 75) si el equipo tiene menos de 8 GB disponibles (`SEG_E2E_MIN_GB`).
- `probar` sube el stack si hace falta y corre `npx playwright test <args>` en `e2e/`; el proyecto
  `chromium` depende de `setup`, así que `auth.setup` corre siempre.
- `bajar` borra los cuatro contenedores `seg-e2e-*` y la red. **Cada tarea baja el stack al terminar,
  pase o falle**: por eso los comandos de prueba de este plan son `probar …; r=$?; … bajar; exit $r`.
  La tarea siguiente arranca con base nueva (y `auth.setup` nuevo).
- No construye `app:build` ni `app:build:espejo` (sí el CI): solo los usan specs ajenos al segundo
  factor (`terreno-*`, `consola-vista-de-demostracion`, `demo-guiada-completa`). Esos specs NO se
  corren en esta etapa (Fuera de alcance).
- La receta NO se edita, NO se versiona y NO se copia al repo. Si algo del entorno falla (puerto
  ocupado, memoria, imagen), se escribe `bloqueo.md` con la salida y se detiene la tarea.

En todos los comandos, `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` y `$PWD` es la raíz
del worktree (`verificar.sh` corre cada comando con `bash -c` en la raíz del repo).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son pruebas de navegador y capturas; no hay estructura de código que diseñar.

## Tarea 1

El código por correo en la pantalla del paquete: el flujo, la accesibilidad y el teclado.

**Archivos:** `e2e/tests/mfa.ts` (nuevo, helper compartido por las cuatro tareas),
`e2e/tests/mfa-correo.spec.ts` (nuevo), `e2e/tests/mfa-accesibilidad.spec.ts` (nuevo),
`e2e/tests/auth-anillo-de-foco.spec.ts` (solo el comentario), `tools/demo/capturas-manifiesto.mjs`
(solo el comentario de la línea 75).

Estos specs prueban comportamiento que ya existe (etapas 1 y 2): no hay paso en rojo. Si un caso
falla, es un hallazgo del sistema o del paquete, no algo que se acomode en el spec (ver «Lo que
nunca se afloja»).

**Paso 1.** Crear `e2e/tests/mfa.ts`:

```ts
import { createHmac } from 'node:crypto';

import { expect, type CDPSession, type Page } from '@playwright/test';

import { claveDeLasCuentasDemo, claveDeLasCuentasDemoEnPhp } from './credenciales';
import { enLaAplicacion } from './tinker';

/**
 * Lo que comparten las pruebas de navegador del segundo factor (laravel-muni-mfa).
 *
 * Tres reglas que este archivo sostiene y ningún spec puede saltarse:
 * - el segundo factor va ENCENDIDO y el código nunca se lee de la pantalla
 *   (el código a la vista va apagado): el del correo se siembra con `sembrarCodigoMfa`, el del
 *   autenticador se calcula acá con el secreto que la página muestra, y la
 *   passkey la firma un autenticador virtual del navegador;
 * - cada caso crea su propia cuenta, con correo único: el ingreso admite cinco
 *   intentos por minuto POR CUENTA (`throttle:credenciales`) y un reintento de
 *   Playwright no puede heredar topes ni métodos de la corrida anterior;
 * - las cuentas nacen «ya ofrecidas» (no pasan por `/mfa/respaldo`) salvo que el
 *   caso pida una cuenta nueva.
 */
export type Rol = 'administrador' | 'operador' | 'supervisor' | 'jefatura' | 'patrullero';

export type Tema = 'claro' | 'oscuro';

/** Dominio reservado de las cuentas que crean estas pruebas: así se pueden borrar sin tocar otras. */
const DOMINIO_DE_PRUEBA = 'e2e-mfa.test';

/** WCAG 2.2 hasta AA, las mismas normas que `consola-accesibilidad.spec.ts`. */
export const NORMAS = ['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa', 'wcag22aa'];

function marcador(salida: string, nombre: string): string {
  const valor = salida.match(new RegExp(`${nombre}=(\\S+)`))?.[1];

  if (!valor) {
    throw new Error(`La aplicación no devolvió ${nombre}. Salida: ${salida.slice(0, 400)}`);
  }

  return valor;
}

/**
 * Crea una cuenta con el rol pedido y la credencial de las cuentas de demostración.
 * `nueva`: la deja sin ofrecer, para que al verificar pase UNA vez por `/mfa/respaldo`.
 */
export function crearCuenta(rol: Rol, opciones: { nueva?: boolean } = {}): string {
  const sufijo = `${Date.now().toString(36)}${Math.random().toString(36).slice(2, 6)}`;
  const correo = `e2e-mfa-${rol}-${sufijo}@${DOMINIO_DE_PRUEBA}`;
  const ofrecido = opciones.nueva ? 'null' : 'now()';

  const salida = enLaAplicacion(
    '$u = new App\\Models\\User;' +
      ` $u->forceFill(["name" => "Cuenta de prueba del segundo factor", "email" => "${correo}",` +
      ` "password" => ${claveDeLasCuentasDemoEnPhp()}, "email_verified_at" => now(),` +
      ` "mfa_respaldo_ofrecido_en" => ${ofrecido}])->save();` +
      ` $u->assignRole("${rol}");` +
      ' echo "CUENTA=" . $u->id . "\\n";',
  );

  marcador(salida, 'CUENTA');

  return correo;
}

/**
 * Una cuenta que ya tiene aplicación autenticadora y sus ocho códigos de
 * recuperación, registrados por la API del paquete. Para los casos que prueban
 * el INGRESO; el registro por la pantalla tiene su propio caso.
 */
export function crearCuentaConAutenticador(rol: Rol): { correo: string; secreto: string; codigos: string[] } {
  const correo = crearCuenta(rol);

  const salida = enLaAplicacion(
    `$u = App\\Models\\User::where("email", "${correo}")->firstOrFail();` +
      ' $s = app(Muni\\Mfa\\Metodos\\Totp::class)->nuevoSecreto();' +
      ' $u->saveAppAuthenticationSecret($s);' +
      ' $c = app(Muni\\Mfa\\Support\\CodigosDeRecuperacion::class)->generar($u);' +
      ' echo "SECRETO=" . $s . "\\n";' +
      ' echo "CODIGOS=" . implode(",", $c) . "\\n";',
  );

  return { correo, secreto: marcador(salida, 'SECRETO'), codigos: marcador(salida, 'CODIGOS').split(',') };
}

/** Borra las cuentas que crearon estas pruebas (y con ellas sus passkeys y sus códigos). */
export function borrarCuentasDePrueba(): void {
  enLaAplicacion(
    `foreach (App\\Models\\User::where("email", "like", "e2e-mfa-%@${DOMINIO_DE_PRUEBA}")->get() as $u) {` +
      ' try { $u->delete(); } catch (\\Throwable $e) { echo "NO_BORRADA=" . $u->id . "\\n"; } }' +
      ' echo "ok";',
  );
}

/** Contraseña en `/login`. Termina donde el sistema mande: el código, la portada… */
export async function ingresar(page: Page, correo: string): Promise<void> {
  await page.goto('/login');
  await page.locator('#email').fill(correo);
  await page.locator('#password').fill(claveDeLasCuentasDemo());
  await page.getByRole('button', { name: 'Entrar' }).click();
  await page.waitForURL((url) => !url.pathname.endsWith('/login'), { timeout: 15_000 });
}

/**
 * Contraseña y, OBLIGATORIO, la pantalla del código DEL PAQUETE: si no aparece, el caso falla.
 * (`auth.setup.ts` la resuelve con un `if` y no la prueba: la afirmación vive acá.)
 * Lo que la identifica: la URL, el título del layout de laravel-muni-mfa, su `<h1>` y su
 * formulario de salida. Las seis casillas `input.muni-otp` solo están con correo o autenticador
 * (con passkey hay un botón): cada caso las afirma cuando corresponden.
 */
export async function ingresarHastaElSegundoFactor(page: Page, correo: string): Promise<void> {
  await ingresar(page, correo);
  await expect(page).toHaveURL(/\/verificar-mfa$/);
  await expect(page).toHaveTitle(/^Verificación en dos pasos · /);
  await expect(page.getByRole('heading', { level: 1, name: 'Verificación en dos pasos' })).toBeVisible();
  await expect(page.locator('form.mfa-salida')).toHaveCount(1);
}

/** La pantalla del paquete con el código por correo: seis casillas `input.muni-otp`, la primera con el foco. */
export async function esperarCasillasDelPaquete(page: Page): Promise<void> {
  const casillas = page.locator('input.muni-otp');
  await expect(casillas).toHaveCount(6);
  await expect(casillas.first()).toBeFocused();
}

/** Lo mismo que hace una persona al cerrar el navegador: la sesión se va, el dispositivo queda. */
export async function olvidarLaSesion(page: Page): Promise<void> {
  await page.context().clearCookies();
}

/** La respuesta de la próxima acción de Livewire (el punto final lleva un hash: `/livewire-xxxx/update`). */
export function proximaRespuestaDeLivewire(page: Page) {
  return page.waitForResponse(
    (respuesta) =>
      respuesta.request().method() === 'POST' && /\/livewire[^/]*\/update$/.test(new URL(respuesta.url()).pathname),
    { timeout: 20_000 },
  );
}

/**
 * Escribe seis dígitos en las casillas. No hay clic: al completarse, la pantalla
 * se envía sola, y acá se espera a que el servidor conteste.
 */
export async function escribirCodigo(page: Page, codigo: string): Promise<void> {
  const casillas = page.locator('input.muni-otp');
  await expect(casillas).toHaveCount(6);

  const respuesta = proximaRespuestaDeLivewire(page);

  for (let i = 0; i < 6; i++) {
    await casillas.nth(i).fill(codigo.charAt(i));
  }

  await respuesta;
}

/** Un intento con un código que el servidor rechaza: mensaje a la vista, casillas vacías, foco en la primera. */
export async function intentoRechazado(page: Page, codigo: string): Promise<void> {
  await escribirCodigo(page, codigo);

  const casillas = page.locator('input.muni-otp');
  await expect(page.locator('#mfa-error-code')).toBeVisible();
  await expect(casillas.nth(5)).toHaveValue('');
  await expect(casillas.first()).toBeFocused();
}

/** Tema ANTES de cargar: la pantalla del paquete lo decide en el `<head>` (`localStorage.theme` o el sistema). */
export async function prepararTema(page: Page, tema: Tema): Promise<void> {
  const esquema = tema === 'oscuro' ? 'dark' : 'light';

  await page.emulateMedia({ colorScheme: esquema, reducedMotion: 'reduce' });
  await page.addInitScript((valor) => {
    localStorage.setItem('theme', valor);
    localStorage.setItem('admin_tour_seen', 'true');
  }, esquema);
}

/** La pantalla del paquete está de verdad en el tema pedido (si no, se mediría un modo con los colores del otro). */
export async function esperarTema(page: Page, tema: Tema): Promise<void> {
  await expect(page.locator('html')).toHaveAttribute('data-muni-theme', tema === 'oscuro' ? 'dark' : 'light');
}

const BASE32 = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ234567';

function deBase32(texto: string): Buffer {
  let bits = '';

  for (const letra of texto.replace(/[\s=-]/g, '').toUpperCase()) {
    const valor = BASE32.indexOf(letra);

    if (valor < 0) {
      // Sin el secreto en el mensaje: los errores terminan en el informe de la corrida.
      throw new Error('El secreto del autenticador no viene en base32.');
    }

    bits += valor.toString(2).padStart(5, '0');
  }

  const bytes: number[] = [];

  for (let i = 0; i + 8 <= bits.length; i += 8) {
    bytes.push(Number.parseInt(bits.slice(i, i + 8), 2));
  }

  return Buffer.from(bytes);
}

/** El paso de 30 segundos en que estamos (RFC 6238). */
export function pasoTotp(): number {
  return Math.floor(Date.now() / 30_000);
}

/**
 * El código que mostraría una aplicación autenticadora para ese secreto en ese
 * paso: HMAC-SHA1, seis dígitos, 30 segundos (lo que usa Filament por omisión).
 */
export function codigoTotp(secreto: string, paso: number = pasoTotp()): string {
  const contador = Buffer.alloc(8);
  contador.writeBigUInt64BE(BigInt(paso));

  const firma = createHmac('sha1', deBase32(secreto)).update(contador).digest();
  const desde = firma.readUInt8(firma.length - 1) & 0x0f;
  const numero = (firma.readUInt32BE(desde) & 0x7fffffff) % 1_000_000;

  return numero.toString().padStart(6, '0');
}

/** Seis dígitos que NO valen en ningún paso de la ventana que acepta el servidor (ocho hacia cada lado). */
export function codigoTotpQueNoVale(secreto: string): string {
  const ahora = pasoTotp();
  const validos = new Set<string>();

  for (let desfase = -10; desfase <= 10; desfase++) {
    validos.add(codigoTotp(secreto, ahora + desfase));
  }

  for (let candidato = 0; candidato < 1_000_000; candidato++) {
    const codigo = candidato.toString().padStart(6, '0');

    if (!validos.has(codigo)) {
      return codigo;
    }
  }

  throw new Error('No quedó ningún código inválido (imposible con 21 válidos sobre un millón).');
}

export type AutenticadorVirtual = { cdp: CDPSession; id: string };

/**
 * Un autenticador de plataforma virtual (CDP), como la huella de un notebook:
 * CTAP2, con llave residente y verificación de usuario, que es lo que el paquete
 * exige al registrar y al desafiar. Vive mientras viva la página: por eso el
 * caso de la passkey usa UNA sola página y «cierra sesión» borrando cookies.
 */
export async function agregarAutenticadorVirtual(page: Page): Promise<AutenticadorVirtual> {
  const cdp = await page.context().newCDPSession(page);

  await cdp.send('WebAuthn.enable');

  const { authenticatorId } = await cdp.send('WebAuthn.addVirtualAuthenticator', {
    options: {
      protocol: 'ctap2',
      transport: 'internal',
      hasResidentKey: true,
      hasUserVerification: true,
      isUserVerified: true,
      automaticPresenceSimulation: true,
    },
  });

  return { cdp, id: authenticatorId };
}

/** Las credenciales que guarda el autenticador virtual. */
export async function credencialesDe(autenticador: AutenticadorVirtual) {
  const { credentials } = await autenticador.cdp.send('WebAuthn.getCredentials', { authenticatorId: autenticador.id });

  return credentials;
}
```

**Paso 2.** Crear `e2e/tests/mfa-correo.spec.ts`:

```ts
import { expect, test } from '@playwright/test';

import {
  borrarCuentasDePrueba,
  crearCuenta,
  escribirCodigo,
  esperarCasillasDelPaquete,
  ingresar,
  ingresarHastaElSegundoFactor,
  intentoRechazado,
  proximaRespuestaDeLivewire,
} from './mfa';
import { sembrarCodigoMfa } from './tinker';

/**
 * El código por correo en la pantalla de laravel-muni-mfa (`/verificar-mfa`),
 * en un navegador de verdad y con el segundo factor ENCENDIDO.
 *
 * Los otros specs pasan por esta pantalla como un trámite («si aparece, tecleo
 * el código»). Acá la pantalla ES la prueba: seis casillas que se envían solas,
 * el error dicho en texto y atado a las casillas, el reenvío con su tope, el
 * bloqueo por intentos y la salida para quien no entra al panel.
 *
 * El código nunca se lee de la pantalla: se siembra con `sembrarCodigoMfa`
 * DESPUÉS de cargarla (el montaje ya generó el suyo, que nadie conoce).
 */
test.use({ storageState: { cookies: [], origins: [] } });

test.afterAll(() => {
  borrarCuentasDePrueba();
});

const CODIGO = '246810';
const OTRO_CODIGO = '135791';

test('la pantalla es la del paquete: seis casillas, sin código a la vista, y se envía sola al sexto dígito', async ({ page }) => {
  const correo = crearCuenta('operador');

  await ingresarHastaElSegundoFactor(page, correo);
  await esperarCasillasDelPaquete(page);
  await expect(page).toHaveTitle(/Verificación en dos pasos/);

  const casillas = page.locator('input.muni-otp');
  await expect(page.getByRole('group', { name: 'Código de verificación de seis dígitos' })).toBeVisible();
  await expect(casillas).toHaveCount(6);
  await expect(casillas.first()).toHaveAttribute('aria-label', 'Dígito 1');
  await expect(casillas.nth(5)).toHaveAttribute('aria-label', 'Dígito 6');
  await expect(casillas.first()).toHaveAttribute('inputmode', 'numeric');
  await expect(casillas.first()).toBeFocused();

  // El segundo factor sirve de algo: el código NO está en la pantalla.
  await expect(page.locator('[data-codigo-de-prueba]')).toHaveCount(0);
  await expect(page.locator('.mfa-simulador')).toHaveCount(0);

  // Dice a dónde lo mandó y cuánto dura, sin mostrar el correo entero.
  const bajada = page.locator('.mfa-bajada');
  await expect(bajada).toHaveAttribute('role', 'status');
  await expect(bajada).toContainText('Enviamos un código de seis dígitos a');
  await expect(bajada).toContainText('Vence en');
  await expect(page.locator('body')).not.toContainText(correo);

  // Con un solo método no hay nada que elegir.
  await expect(page.locator('fieldset.mfa-metodos')).toHaveCount(0);

  // Mientras no se pase el código, la sala rebota acá (y el código enviado sigue valiendo).
  await page.goto('/consola/sala');
  await expect(page).toHaveURL(/\/verificar-mfa$/);
  await expect(page.locator('.mfa-bajada')).toContainText('sigue siendo válido');
  await expect(casillas).toHaveCount(6);

  sembrarCodigoMfa(correo, CODIGO);
  await escribirCodigo(page, CODIGO);

  // Sin tocar «Verificar e ingresar»: el operador aterriza en la sala.
  await page.waitForURL((url) => url.pathname === '/consola/sala', { timeout: 20_000 });

  // Ya verificado, la pantalla del código no se vuelve a mostrar.
  await page.goto('/verificar-mfa');
  await expect(page).toHaveURL(/\/consola\/sala$/);
});

test('un código incorrecto se dice en texto, queda atado a las casillas y no deja pasar; el correcto entra', async ({ page }) => {
  const correo = crearCuenta('jefatura');

  await ingresarHastaElSegundoFactor(page, correo);
  await esperarCasillasDelPaquete(page);
  sembrarCodigoMfa(correo, CODIGO);

  await intentoRechazado(page, OTRO_CODIGO);

  const error = page.locator('#mfa-error-code');
  await expect(error).toHaveAttribute('role', 'alert');
  await expect(error).toHaveText('El código ingresado es incorrecto o ha expirado.');
  await expect(page).toHaveURL(/\/verificar-mfa$/);

  // WCAG 3.3.1: el error no es solo el borde rojo.
  const casillas = page.locator('input.muni-otp');
  await expect(page.locator('.mfa-casillas')).toHaveClass(/mfa-casillas--error/);

  for (let i = 0; i < 6; i++) {
    await expect(casillas.nth(i)).toHaveAttribute('aria-invalid', 'true');
    await expect(casillas.nth(i)).toHaveAttribute('aria-describedby', 'mfa-error-code');
  }

  // Al volver a escribir, la marca de error se va.
  await casillas.first().fill(CODIGO.charAt(0));
  await expect(casillas.nth(1)).not.toHaveAttribute('aria-invalid', 'true');
  await expect(page.locator('.mfa-casillas')).not.toHaveClass(/mfa-casillas--error/);

  // El panel sigue cerrado tras el fallo.
  await page.goto('/admin');
  await expect(page).toHaveURL(/\/verificar-mfa$/);

  sembrarCodigoMfa(correo, CODIGO);
  await escribirCodigo(page, CODIGO);
  await page.waitForURL((url) => url.pathname.startsWith('/admin'), { timeout: 20_000 });
});

test('«Enviar otro código» invalida el anterior, devuelve el foco a la primera casilla y tiene tope', async ({ page }) => {
  const correo = crearCuenta('supervisor');

  await ingresarHastaElSegundoFactor(page, correo);
  await esperarCasillasDelPaquete(page);
  sembrarCodigoMfa(correo, CODIGO);

  const reenviar = page.getByRole('button', { name: 'Enviar otro código' });
  const casillas = page.locator('input.muni-otp');

  let respuesta = proximaRespuestaDeLivewire(page);
  await reenviar.click();
  await respuesta;

  await expect(page.locator('.mfa-bajada')).toContainText('Te enviamos un código nuevo');
  await expect(casillas.first()).toBeFocused();
  await expect(page.locator('#mfa-error-code')).toHaveCount(0);

  // El código anterior dejó de servir en el acto.
  await intentoRechazado(page, CODIGO);
  await expect(page.locator('#mfa-error-code')).toHaveText('El código ingresado es incorrecto o ha expirado.');

  // Tope: tres reenvíos cada cinco minutos. Van uno, entran dos más…
  for (let i = 0; i < 2; i++) {
    respuesta = proximaRespuestaDeLivewire(page);
    await reenviar.click();
    await respuesta;
    await expect(casillas.first()).toBeFocused();
  }

  // …y el cuarto se rechaza con un aviso en texto, sin perder el foco en el cuerpo de la página.
  respuesta = proximaRespuestaDeLivewire(page);
  await reenviar.click();
  await respuesta;

  await expect(page.getByRole('alert').filter({ hasText: 'Ya pediste varios códigos' })).toHaveText(
    /Ya pediste varios códigos\. Espera \d+ minutos? antes de pedir otro\./,
  );
  expect(await page.evaluate(() => document.activeElement !== null && document.activeElement !== document.body)).toBe(true);

  // El código vigente sigue sirviendo.
  sembrarCodigoMfa(correo, OTRO_CODIGO);
  await escribirCodigo(page, OTRO_CODIGO);
  await page.waitForURL((url) => url.pathname === '/consola/sala', { timeout: 20_000 });
});

test('al sexto intento del minuto la pantalla se bloquea, y ni el código correcto pasa', async ({ page }) => {
  const correo = crearCuenta('operador');

  await ingresarHastaElSegundoFactor(page, correo);
  await esperarCasillasDelPaquete(page);
  sembrarCodigoMfa(correo, CODIGO);

  const error = page.locator('#mfa-error-code');

  // Cinco intentos por minuto: los cinco primeros se comparan (y fallan)…
  for (let intento = 1; intento <= 5; intento++) {
    await intentoRechazado(page, OTRO_CODIGO);
    await expect(error, `intento ${intento}`).toHaveText('El código ingresado es incorrecto o ha expirado.');
  }

  // …el sexto ya no se compara.
  await intentoRechazado(page, OTRO_CODIGO);
  await expect(error).toHaveAttribute('role', 'alert');
  await expect(error).toHaveText(/Demasiados intentos\. Espera .+ antes de volver a probar\./);

  // Bloqueado es bloqueado: con el código correcto tampoco se entra.
  sembrarCodigoMfa(correo, CODIGO);
  await intentoRechazado(page, CODIGO);
  await expect(error).toHaveText(/Demasiados intentos\. Espera .+ antes de volver a probar\./);
  await expect(page).toHaveURL(/\/verificar-mfa$/);

  await page.goto('/consola/sala');
  await expect(page).toHaveURL(/\/verificar-mfa$/);
});

test('una cuenta sin acceso al panel no queda atrapada: «Cerrar sesión» la devuelve al ingreso', async ({ page }) => {
  const correo = crearCuenta('patrullero');

  // El patrullero no entra al panel: tras la contraseña va a la portada.
  await ingresar(page, correo);
  await page.goto('/verificar-mfa');
  await expect(page.getByRole('heading', { level: 1, name: 'Verificación en dos pasos' })).toBeVisible();

  const salir = page.getByRole('button', { name: '¿No eres tú? Cerrar sesión' });
  await expect(salir).toBeVisible();

  // La salida es la del sistema (`salir`, POST /logout), no la de Filament, que le daría 403.
  await expect(page.locator('form.mfa-salida')).toHaveAttribute('action', /\/logout$/);

  const respuesta = page.waitForResponse(
    (r) => r.request().method() === 'POST' && new URL(r.url()).pathname === '/logout',
  );
  await salir.click();
  expect((await respuesta).status()).toBeLessThan(400);

  await expect(page).toHaveURL(/\/login$/);

  // La sesión se cerró de verdad: la pantalla del código ya no se abre.
  await page.goto('/verificar-mfa');
  await expect(page).toHaveURL(/\/login$/);
});
```

**Paso 3.** Crear `e2e/tests/mfa-accesibilidad.spec.ts`:

```ts
import AxeBuilder from '@axe-core/playwright';
import { expect, test, type Page } from '@playwright/test';

import {
  NORMAS,
  borrarCuentasDePrueba,
  crearCuenta,
  crearCuentaConAutenticador,
  escribirCodigo,
  esperarCasillasDelPaquete,
  esperarTema,
  ingresarHastaElSegundoFactor,
  intentoRechazado,
  prepararTema,
  proximaRespuestaDeLivewire,
  type Tema,
} from './mfa';
import { sembrarCodigoMfa } from './tinker';

/**
 * Accesibilidad de las pantallas del segundo factor (laravel-muni-mfa):
 * `/verificar-mfa`, `/mfa/respaldo` y `/mfa/metodos`, con axe en WCAG 2.2 AA,
 * en claro y en oscuro, y el recorrido completo por teclado.
 *
 * El nombre del archivo lleva «accesibilidad» a propósito: así lo corre el paso
 * del CI que BLOQUEA los PR (Decreto N.º 1/2015), no el resto.
 *
 * axe corre con TODAS sus reglas, incluido `color-contrast`: estas pantallas no
 * tienen mapa ni degradados que lo confundan. Tampoco se salta la CSP en el
 * navegador de pruebas: su política es la del panel, que deja inyectar axe.
 */
test.use({ storageState: { cookies: [], origins: [] } });

test.afterAll(() => {
  borrarCuentasDePrueba();
});

const CODIGO = '246810';
const OTRO_CODIGO = '135791';
const TEMAS: Tema[] = ['claro', 'oscuro'];

async function sinViolaciones(page: Page, donde: string): Promise<void> {
  const resultado = await new AxeBuilder({ page }).withTags(NORMAS).analyze();
  const violaciones = resultado.violations.map(
    (violacion) => `${violacion.id} (${violacion.nodes.length}): ${violacion.help} → ${violacion.nodes.map((nodo) => nodo.target.join(' ')).join(' | ')}`,
  );

  expect(violaciones, `${donde}: violaciones de WCAG 2.2 AA`).toEqual([]);
}

type Foco = { nombre: string; conAnillo: boolean };

/** Qué control tiene el foco y si lo muestra (contorno o sombra). */
async function foco(page: Page): Promise<Foco> {
  return page.evaluate(() => {
    const elemento = document.activeElement as HTMLElement | null;

    if (elemento === null || elemento === document.body) {
      return { nombre: '(cuerpo de la página)', conAnillo: false };
    }

    const estilo = getComputedStyle(elemento);
    const conContorno = estilo.outlineStyle !== 'none' && Number.parseFloat(estilo.outlineWidth) > 0;
    const conSombra = estilo.boxShadow !== 'none' && estilo.boxShadow !== '';
    const esRadio = elemento instanceof HTMLInputElement && elemento.type === 'radio';
    const texto = esRadio ? (elemento.closest('label')?.innerText ?? '') : (elemento.getAttribute('aria-label') ?? elemento.innerText);

    return { nombre: texto.trim(), conAnillo: conContorno || conSombra };
  });
}

for (const tema of TEMAS) {
  test.describe(`segundo factor en ${tema}`, () => {
    test(`el código por correo, su error y la página de métodos no tienen violaciones (${tema})`, async ({ page }) => {
      test.setTimeout(120_000);
      const correo = crearCuenta('jefatura');

      await prepararTema(page, tema);
      await ingresarHastaElSegundoFactor(page, correo);
      await esperarCasillasDelPaquete(page);
      await esperarTema(page, tema);
      await sinViolaciones(page, `/verificar-mfa inicial, ${tema}`);

      sembrarCodigoMfa(correo, CODIGO);
      await intentoRechazado(page, OTRO_CODIGO);
      await sinViolaciones(page, `/verificar-mfa con error, ${tema}`);

      const respuesta = proximaRespuestaDeLivewire(page);
      await page.getByRole('button', { name: 'Enviar otro código' }).click();
      await respuesta;
      await expect(page.locator('.mfa-bajada')).toContainText('Te enviamos un código nuevo');
      await sinViolaciones(page, `/verificar-mfa tras reenviar, ${tema}`);

      sembrarCodigoMfa(correo, CODIGO);
      await escribirCodigo(page, CODIGO);
      await page.waitForURL((url) => url.pathname.startsWith('/admin'), { timeout: 20_000 });

      await page.goto('/mfa/metodos');
      await expect(page.getByRole('heading', { level: 1, name: 'Métodos de verificación' })).toBeVisible();
      await esperarTema(page, tema);
      await sinViolaciones(page, `/mfa/metodos, ${tema}`);

      // Con el alta del autenticador abierta: el QR lleva texto alternativo y la clave va en texto.
      await page.getByRole('button', { name: 'Configurar aplicación autenticadora' }).click();
      await expect(page.locator('#mfa-codigo-totp')).toBeFocused();
      await expect(page.locator('img.mfa-qr')).toHaveAttribute('alt', /Código QR/);
      await sinViolaciones(page, `/mfa/metodos con el alta del autenticador, ${tema}`);
    });

    test(`la oferta de respaldo de la cuenta nueva no tiene violaciones (${tema})`, async ({ page }) => {
      const correo = crearCuenta('operador', { nueva: true });

      await prepararTema(page, tema);
      await ingresarHastaElSegundoFactor(page, correo);
      await esperarCasillasDelPaquete(page);
      sembrarCodigoMfa(correo, CODIGO);
      await escribirCodigo(page, CODIGO);

      await page.waitForURL((url) => url.pathname === '/mfa/respaldo', { timeout: 20_000 });
      await expect(page.getByRole('heading', { level: 1, name: 'Agrega un método de respaldo' })).toBeFocused();
      await esperarTema(page, tema);
      await sinViolaciones(page, `/mfa/respaldo, ${tema}`);
    });

    test(`el selector de métodos y el código de recuperación no tienen violaciones (${tema})`, async ({ page }) => {
      const { correo } = crearCuentaConAutenticador('supervisor');

      await prepararTema(page, tema);
      await ingresarHastaElSegundoFactor(page, correo);
      await esperarTema(page, tema);

      await expect(page.getByRole('group', { name: 'Elige cómo verificarte' })).toBeVisible();
      await expect(page.getByRole('radio', { name: 'Aplicación autenticadora (TOTP)' })).toBeChecked();
      await sinViolaciones(page, `/verificar-mfa con selector (autenticador), ${tema}`);

      await page.getByRole('radio', { name: 'Código de recuperación' }).check();
      await expect(page.locator('#mfa-codigo-recuperacion')).toBeVisible();
      await sinViolaciones(page, `/verificar-mfa con selector (recuperación), ${tema}`);
    });
  });
}

test('el código por correo se opera entero por teclado, en orden y con el foco a la vista', async ({ page }) => {
  const correo = crearCuenta('operador');

  await prepararTema(page, 'claro');
  await ingresarHastaElSegundoFactor(page, correo);
  await esperarCasillasDelPaquete(page);

  // La página abre con el foco en la primera casilla: no hay que buscarla.
  await expect(page.locator('input.muni-otp').first()).toBeFocused();

  const orden = [
    'Dígito 2',
    'Dígito 3',
    'Dígito 4',
    'Dígito 5',
    'Dígito 6',
    'Verificar e ingresar',
    'Enviar otro código',
    '¿No eres tú? Cerrar sesión',
  ];

  for (const esperado of orden) {
    await page.keyboard.press('Tab');
    const actual = await foco(page);

    expect(actual.nombre, 'orden del foco').toBe(esperado);
    expect(actual.conAnillo, `«${esperado}» no muestra el foco`).toBe(true);
  }

  // De vuelta a la primera casilla, sin trampas.
  for (let i = 0; i < orden.length; i++) {
    await page.keyboard.press('Shift+Tab');
  }

  expect((await foco(page)).nombre).toBe('Dígito 1');

  // Tecleando los seis dígitos el foco avanza solo y la pantalla se envía sola.
  sembrarCodigoMfa(correo, CODIGO);
  await page.keyboard.type(CODIGO);
  await page.waitForURL((url) => url.pathname === '/consola/sala', { timeout: 20_000 });
});

test('el selector de métodos es un solo grupo: flechas para elegir, sin que el foco salte, y se entra con Enter', async ({ page }) => {
  const { correo, codigos } = crearCuentaConAutenticador('supervisor');

  await prepararTema(page, 'claro');
  await ingresarHastaElSegundoFactor(page, correo);

  // Abre en el método más fuerte, con el foco en la primera casilla.
  await expect(page.getByRole('radio', { name: 'Aplicación autenticadora (TOTP)' })).toBeChecked();
  await expect(page.locator('input.muni-otp').first()).toBeFocused();

  // Shift+Tab: el grupo de radios es UNA parada, en la opción elegida.
  await page.keyboard.press('Shift+Tab');
  let actual = await foco(page);
  expect(actual.nombre).toBe('Aplicación autenticadora (TOTP)');
  expect(actual.conAnillo, 'el radio no muestra el foco').toBe(true);

  // Flecha abajo: «Código por correo». La pantalla cambia y el foco se queda en el selector (WCAG 3.2.2).
  let respuesta = proximaRespuestaDeLivewire(page);
  await page.keyboard.press('ArrowDown');
  await respuesta;
  await expect(page.getByRole('radio', { name: 'Código por correo' })).toBeChecked();
  await expect(page.getByRole('button', { name: 'Enviar otro código' })).toBeVisible();
  expect((await foco(page)).nombre).toBe('Código por correo');

  // Otra flecha: «Código de recuperación», el último (es la salida de emergencia).
  respuesta = proximaRespuestaDeLivewire(page);
  await page.keyboard.press('ArrowDown');
  await respuesta;
  await expect(page.getByRole('radio', { name: 'Código de recuperación' })).toBeChecked();
  await expect(page.locator('#mfa-codigo-recuperacion')).toBeVisible();
  expect((await foco(page)).nombre).toBe('Código de recuperación');

  // Tab: el campo del código, con etiqueta. Se escribe y se entra con Enter.
  await page.keyboard.press('Tab');
  await expect(page.locator('#mfa-codigo-recuperacion')).toBeFocused();
  await expect(page.locator('label[for="mfa-codigo-recuperacion"]')).toHaveText('Código de recuperación');

  await page.keyboard.type(codigos[0] ?? '');
  await page.keyboard.press('Enter');
  await page.waitForURL((url) => url.pathname === '/consola/sala', { timeout: 20_000 });
});
```

**Paso 4.** Comentarios que quedaron de la pantalla vieja (sin tocar código):

- `e2e/tests/auth-anillo-de-foco.spec.ts`, el primer párrafo del comentario de cabecera (líneas
  8-14, desde «Las dos pantallas comparten» hasta «lo dé por visible.») queda:

```ts
 * `/login` usa `resources/views/auth/layout.blade.php`; `/verificar-mfa` es la
 * pantalla de laravel-muni-mfa (`muni-mfa::layout`), con las casillas
 * `input.muni-otp` de laravel-muni-ui. Son dos hojas de estilo distintas y las
 * dos tienen que pintar un anillo que llegue a 3:1 sobre la tarjeta
 * (WCAG 2.2, 1.4.11 / 2.4.13). El recorrido completo de la pantalla del código
 * (orden del foco, axe, claro y oscuro) vive en `mfa-accesibilidad.spec.ts`.
```

- `tools/demo/capturas-manifiesto.mjs:75`, la línea queda:

```js
    'codigo-mfa', // { correo } — deja un código vigente y lo escribe en las casillas `input.muni-otp`
```

**Paso 5.** Commit (con `git add` previo de los tres archivos nuevos):
`git commit --only -- e2e/tests/mfa.ts e2e/tests/mfa-correo.spec.ts e2e/tests/mfa-accesibilidad.spec.ts e2e/tests/auth-anillo-de-foco.spec.ts tools/demo/capturas-manifiesto.mjs`.
Mensaje: `test(mfa): prueba en el navegador el código por correo, su accesibilidad y el teclado`.

**Verificación:**

```bash
bash "$S/verificar.sh" mfa-etapa-3 1 'npm --prefix e2e run typecheck'
bash "$S/verificar.sh" mfa-etapa-3 1 'export SEG_E2E_ESTADO=/home/cesar/.local/share/seg-mfa/e2e-estado; /home/cesar/.local/share/seg-mfa/seg-e2e.sh "$PWD" probar mfa-correo mfa-accesibilidad auth-anillo-de-foco --retries=0; r=$?; /home/cesar/.local/share/seg-mfa/seg-e2e.sh "$PWD" bajar; exit $r'
bash "$S/verificar.sh" mfa-etapa-3 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CiEnParaleloTest.php'
```

(El filtro posicional de Playwright es por subcadena de la ruta; `auth.setup` corre solo porque el
proyecto `chromium` depende de él. El comando de prueba baja el stack al terminar, pase o falle, y
devuelve el código de Playwright: no se corre `bajar` aparte ni se deja el stack arriba entre tareas.)

## Tarea 2

Autenticador, passkey, códigos de recuperación y la oferta de respaldo, de punta a punta.

**Archivos:** `e2e/tests/mfa-metodos.spec.ts` (nuevo). Usa `e2e/tests/mfa.ts` de la Tarea 1.

**Paso 1.** Crear `e2e/tests/mfa-metodos.spec.ts`:

```ts
import { expect, test } from '@playwright/test';

import {
  agregarAutenticadorVirtual,
  borrarCuentasDePrueba,
  codigoTotp,
  codigoTotpQueNoVale,
  crearCuenta,
  crearCuentaConAutenticador,
  credencialesDe,
  escribirCodigo,
  esperarCasillasDelPaquete,
  ingresarHastaElSegundoFactor,
  intentoRechazado,
  olvidarLaSesion,
  pasoTotp,
  proximaRespuestaDeLivewire,
} from './mfa';
import { enLaAplicacion, sembrarCodigoMfa } from './tinker';

/**
 * Los tres métodos de laravel-muni-mfa de punta a punta en un navegador:
 * registrar e ingresar con aplicación autenticadora, con passkey (autenticador
 * virtual de CDP) y con códigos de recuperación, más la pantalla que le ofrece
 * un respaldo a la cuenta nueva.
 *
 * Nada se lee de un atajo: el código del autenticador se calcula con el secreto
 * que la página le muestra a la persona (RFC 6238, `codigoTotp`), y la passkey
 * la crea y la firma el navegador.
 */
test.use({ storageState: { cookies: [], origins: [] } });

test.afterAll(() => {
  borrarCuentasDePrueba();
});

const CODIGO = '246810';
const CREDENCIAL_INCORRECTA = 'La credencial ingresada es incorrecta.';

test('cuenta nueva: registra la aplicación autenticadora desde la oferta de respaldo e ingresa con ella; el código no se puede repetir', async ({ page }) => {
  test.setTimeout(150_000);
  const correo = crearCuenta('operador', { nueva: true });

  // Primer ingreso, con el correo: la cuenta nueva pasa una vez por la oferta.
  await ingresarHastaElSegundoFactor(page, correo);
  await esperarCasillasDelPaquete(page);
  sembrarCodigoMfa(correo, CODIGO);
  await escribirCodigo(page, CODIGO);
  await page.waitForURL((url) => url.pathname === '/mfa/respaldo', { timeout: 20_000 });

  await expect(page.getByRole('heading', { level: 1, name: 'Agrega un método de respaldo' })).toBeFocused();
  await expect(page.getByRole('button', { name: 'Ahora no, continuar' })).toBeVisible();
  await expect(page.getByRole('link', { name: 'Volver al sistema' })).toHaveCount(0);

  // Alta del autenticador: QR con texto alternativo y la clave en texto.
  await page.getByRole('button', { name: 'Configurar aplicación autenticadora' }).click();

  const campo = page.locator('#mfa-codigo-totp');
  await expect(campo).toBeFocused();
  await expect(page.locator('label[for="mfa-codigo-totp"]')).toHaveText('Código de la aplicación');
  await expect(page.locator('img.mfa-qr')).toHaveAttribute('src', /^data:image\//);
  await expect(page.locator('img.mfa-qr')).toHaveAttribute('alt', /Código QR/);

  const secreto = ((await page.locator('code[aria-labelledby="mfa-clave-etiqueta"]').textContent()) ?? '').replace(/\s/g, '');
  expect(secreto).toMatch(/^[A-Z2-7]{16,}$/);

  // Un código que no vale: el error va en texto y atado al campo; nada queda registrado.
  let respuesta = proximaRespuestaDeLivewire(page);
  await campo.fill(codigoTotpQueNoVale(secreto));
  await page.getByRole('button', { name: 'Confirmar' }).click();
  await respuesta;

  const errorDelAlta = page.locator('#mfa-error-codigo');
  await expect(errorDelAlta).toHaveAttribute('role', 'alert');
  await expect(errorDelAlta).toContainText('El código no coincide');
  await expect(campo).toHaveAttribute('aria-invalid', 'true');
  await expect(campo).toHaveAttribute('aria-describedby', /mfa-error-codigo/);

  // El código de la «aplicación»: calculado acá con el secreto mostrado.
  respuesta = proximaRespuestaDeLivewire(page);
  await campo.fill(codigoTotp(secreto));
  await page.getByRole('button', { name: 'Confirmar' }).click();
  await respuesta;

  // Con el primer método fuerte nacen ocho códigos de recuperación, y el foco va a su título.
  await expect(page.getByRole('heading', { level: 2, name: 'Guarda tus códigos de recuperación' })).toBeFocused();
  const codigos = (await page.locator('.mfa-codigos__lista li').allTextContents()).map((texto) => texto.trim());
  expect(codigos).toHaveLength(8);
  expect(new Set(codigos).size).toBe(8);

  // `CodigosDeRecuperacion::generar()`: `Str::upper(Str::random(4).'-'.Str::random(4))`.
  for (const codigo of codigos) {
    expect(codigo).toMatch(/^[A-Z0-9]{4}-[A-Z0-9]{4}$/);
  }

  await expect(page.locator('section[aria-labelledby="mfa-totp-titulo"]')).toContainText('Registrada.');

  // «Ya los guardé»: no se vuelven a mostrar.
  respuesta = proximaRespuestaDeLivewire(page);
  await page.getByRole('button', { name: 'Ya los guardé' }).click();
  await respuesta;
  await expect(page.locator('.mfa-codigos__lista')).toHaveCount(0);
  await page.reload();
  await expect(page.locator('.mfa-codigos__lista')).toHaveCount(0);
  await expect(page.locator('section[aria-labelledby="mfa-recuperacion-titulo"]')).toContainText('Te quedan 8 códigos sin usar.');

  // En la base no queda nada en claro: ni el secreto ni los códigos.
  const guardado = enLaAplicacion(
    `$u = App\\Models\\User::where("email", "${correo}")->firstOrFail();` +
      ' $crudo = (string) Illuminate\\Support\\Facades\\DB::table("users")->where("id", $u->id)->value("app_authentication_secret");' +
      ' $hashes = Illuminate\\Support\\Facades\\DB::table("mfa_recovery_codes")->where("user_id", $u->id)->pluck("code_hash")->all();' +
      ` echo "SECRETO_EN_CLARO=" . (($crudo === "" || str_contains($crudo, "${secreto}")) ? "si" : "no") . "\\n";` +
      ` echo "CODIGO_EN_CLARO=" . (in_array("${codigos[0] ?? ''}", $hashes, true) ? "si" : "no") . "\\n";` +
      ' echo "HASHES=" . count($hashes) . "\\n";',
  );
  expect(guardado).toContain('SECRETO_EN_CLARO=no');
  expect(guardado).toContain('CODIGO_EN_CLARO=no');
  expect(guardado).toContain('HASHES=8');

  // Con un método fuerte el botón ya no dice «Ahora no», y el destino de siempre no se perdió.
  await expect(page.getByRole('button', { name: 'Ahora no, continuar' })).toHaveCount(0);
  await page.getByRole('button', { name: 'Continuar', exact: true }).click();
  await page.waitForURL((url) => url.pathname === '/consola/sala', { timeout: 20_000 });

  // La misma página, por su dirección de siempre, ya no es una bienvenida.
  await page.goto('/mfa/metodos');
  await expect(page.getByRole('heading', { level: 1, name: 'Métodos de verificación' })).toBeVisible();
  await expect(page.getByRole('link', { name: 'Volver al sistema' })).toBeVisible();

  // Segundo ingreso: la pantalla abre en el autenticador y no manda ningún correo.
  await olvidarLaSesion(page);
  await ingresarHastaElSegundoFactor(page, correo);
  await esperarCasillasDelPaquete(page);

  await expect(page.getByRole('group', { name: 'Elige cómo verificarte' })).toBeVisible();
  await expect(page.getByRole('radio', { name: 'Aplicación autenticadora (TOTP)' })).toBeChecked();
  await expect(page.locator('.mfa-bajada')).toContainText('aplicación autenticadora');
  await expect(page.getByRole('button', { name: 'Enviar otro código' })).toHaveCount(0);

  const pasoUsado = pasoTotp();
  const codigoUsado = codigoTotp(secreto, pasoUsado);
  await escribirCodigo(page, codigoUsado);
  await page.waitForURL((url) => url.pathname === '/consola/sala', { timeout: 20_000 });

  // Tercer ingreso: el MISMO código ya no sirve (RFC 6238: un código aceptado no se repite)…
  await olvidarLaSesion(page);
  await ingresarHastaElSegundoFactor(page, correo);
  await intentoRechazado(page, codigoUsado);
  await expect(page.locator('#mfa-error-code')).toHaveText(CREDENCIAL_INCORRECTA);
  await expect(page).toHaveURL(/\/verificar-mfa$/);

  // …y el del paso siguiente sí.
  await escribirCodigo(page, codigoTotp(secreto, pasoUsado + 1));
  await page.waitForURL((url) => url.pathname === '/consola/sala', { timeout: 20_000 });
});

test('cuenta nueva: «Ahora no, continuar» lleva a su destino, la oferta aparece una sola vez y no se abre sin el segundo factor', async ({ page }) => {
  const correo = crearCuenta('jefatura', { nueva: true });

  await ingresarHastaElSegundoFactor(page, correo);

  // Con la contraseña sola, las páginas de métodos no se abren.
  for (const ruta of ['/mfa/respaldo', '/mfa/metodos']) {
    const respuesta = await page.goto(ruta);
    expect(respuesta?.status(), `${ruta} sin segundo factor`).toBe(403);
  }

  await page.goto('/verificar-mfa');
  await expect(page.locator('input.muni-otp')).toHaveCount(6);
  sembrarCodigoMfa(correo, CODIGO);
  await escribirCodigo(page, CODIGO);
  await page.waitForURL((url) => url.pathname === '/mfa/respaldo', { timeout: 20_000 });

  await expect(page.getByRole('heading', { level: 1, name: 'Agrega un método de respaldo' })).toBeVisible();
  await expect(page.locator('.mfa-bajada')).toContainText('Es opcional.');

  await page.getByRole('button', { name: 'Ahora no, continuar' }).click();
  await page.waitForURL((url) => url.pathname.startsWith('/admin'), { timeout: 20_000 });

  // La segunda vez va directo: la oferta es una sola.
  await olvidarLaSesion(page);
  await ingresarHastaElSegundoFactor(page, correo);
  sembrarCodigoMfa(correo, CODIGO);
  await escribirCodigo(page, CODIGO);
  await page.waitForURL((url) => url.pathname.startsWith('/admin'), { timeout: 20_000 });
});

test('los códigos de recuperación sirven una sola vez, y al generar nuevos los anteriores dejan de servir', async ({ page }) => {
  test.setTimeout(150_000);
  const { correo, codigos } = crearCuentaConAutenticador('supervisor');
  const [primero = '', segundo = '', tercero = ''] = codigos;
  expect(codigos).toHaveLength(8);

  const elegirRecuperacion = async (): Promise<void> => {
    await page.getByRole('radio', { name: 'Código de recuperación' }).check();
    await expect(page.locator('#mfa-codigo-recuperacion')).toBeVisible();
    await expect(page.locator('.mfa-bajada')).toContainText('Cada código sirve una sola vez.');
  };

  const enviar = async (codigo: string): Promise<void> => {
    const respuesta = proximaRespuestaDeLivewire(page);
    await page.locator('#mfa-codigo-recuperacion').fill(codigo);
    await page.getByRole('button', { name: 'Verificar e ingresar' }).click();
    await respuesta;
  };

  // Entra con un código de recuperación.
  await ingresarHastaElSegundoFactor(page, correo);
  await elegirRecuperacion();
  await enviar(primero);
  await page.waitForURL((url) => url.pathname === '/consola/sala', { timeout: 20_000 });

  // El mismo código, otra vez: rechazado, con el error atado al campo y el foco de vuelta en él.
  await olvidarLaSesion(page);
  await ingresarHastaElSegundoFactor(page, correo);
  await elegirRecuperacion();
  await enviar(primero);

  const campo = page.locator('#mfa-codigo-recuperacion');
  await expect(page.locator('#mfa-error-code')).toHaveAttribute('role', 'alert');
  await expect(page.locator('#mfa-error-code')).toHaveText(CREDENCIAL_INCORRECTA);
  await expect(campo).toHaveAttribute('aria-invalid', 'true');
  await expect(campo).toHaveAttribute('aria-describedby', /mfa-error-code/);
  await expect(campo).toBeFocused();
  await expect(page).toHaveURL(/\/verificar-mfa$/);

  // Otro código, sin usar, sí entra.
  await enviar(segundo);
  await page.waitForURL((url) => url.pathname === '/consola/sala', { timeout: 20_000 });

  // Quedan seis; al generar nuevos (con confirmación), se muestran ocho distintos.
  await page.goto('/mfa/metodos');
  const seccion = page.locator('section[aria-labelledby="mfa-recuperacion-titulo"]');
  await expect(seccion).toContainText('Te quedan 6 códigos sin usar.');

  page.once('dialog', (dialogo) => void dialogo.accept());
  let respuesta = proximaRespuestaDeLivewire(page);
  await page.getByRole('button', { name: 'Generar códigos nuevos' }).click();
  await respuesta;

  await expect(page.getByRole('heading', { level: 2, name: 'Guarda tus códigos de recuperación' })).toBeVisible();
  const nuevos = (await page.locator('.mfa-codigos__lista li').allTextContents()).map((texto) => texto.trim());
  expect(nuevos).toHaveLength(8);
  expect(nuevos.filter((codigo) => codigos.includes(codigo))).toEqual([]);

  respuesta = proximaRespuestaDeLivewire(page);
  await page.getByRole('button', { name: 'Ya los guardé' }).click();
  await respuesta;
  await expect(seccion).toContainText('Te quedan 8 códigos sin usar.');

  // Un código de la tanda anterior, aunque nunca se usó, ya no sirve; uno de la nueva sí.
  await olvidarLaSesion(page);
  await ingresarHastaElSegundoFactor(page, correo);
  await elegirRecuperacion();
  await enviar(tercero);
  await expect(page.locator('#mfa-error-code')).toHaveText(CREDENCIAL_INCORRECTA);

  await enviar(nuevos[0] ?? '');
  await page.waitForURL((url) => url.pathname === '/consola/sala', { timeout: 20_000 });
});

test('passkey: se registra desde el menú del panel con un autenticador virtual y después se ingresa con ella', async ({ page }) => {
  test.setTimeout(150_000);
  const correo = crearCuenta('jefatura');

  await page.addInitScript(() => localStorage.setItem('admin_tour_seen', 'true'));
  const autenticador = await agregarAutenticadorVirtual(page);

  await ingresarHastaElSegundoFactor(page, correo);
  sembrarCodigoMfa(correo, CODIGO);
  await escribirCodigo(page, CODIGO);
  await page.waitForURL((url) => url.pathname.startsWith('/admin'), { timeout: 20_000 });

  // Se llega por el menú de la cuenta, como una persona: carga completa, fuera del SPA del panel.
  await page.locator('.fi-user-menu-trigger').first().click();
  await page.getByRole('link', { name: 'Métodos de verificación' }).click();
  await page.waitForURL((url) => url.pathname === '/mfa/metodos', { timeout: 20_000 });
  await expect(page.getByRole('heading', { level: 1, name: 'Métodos de verificación' })).toBeVisible();

  const seccion = page.locator('section[aria-labelledby="mfa-passkey-titulo"]');
  await expect(seccion).not.toContainText('Este navegador no admite passkeys');
  expect(await credencialesDe(autenticador)).toHaveLength(0);

  // Alta: la ceremonia WebAuthn la resuelve el autenticador virtual (presencia y verificación automáticas).
  await page.locator('#mfa-passkey-nombre').fill('Llave virtual de la prueba');
  await page.getByRole('button', { name: 'Agregar passkey' }).click();

  await expect(seccion.locator('.mfa-passkeys li')).toHaveCount(1, { timeout: 20_000 });
  await expect(seccion.locator('.mfa-passkeys li strong')).toHaveText('Llave virtual de la prueba');
  await expect(seccion.getByRole('button', { name: 'Quitar la passkey Llave virtual de la prueba' })).toBeVisible();

  const registradas = await credencialesDe(autenticador);
  expect(registradas).toHaveLength(1);
  expect(registradas[0]?.rpId).toBe(new URL(page.url()).hostname);
  expect(registradas[0]?.isResidentCredential).toBe(true);

  // Es el primer método fuerte: nacen los códigos de recuperación.
  await expect(page.getByRole('heading', { level: 2, name: 'Guarda tus códigos de recuperación' })).toBeVisible();
  await expect(page.locator('.mfa-codigos__lista li')).toHaveCount(8);
  const respuesta = proximaRespuestaDeLivewire(page);
  await page.getByRole('button', { name: 'Ya los guardé' }).click();
  await respuesta;

  // Segundo ingreso: abre en la passkey (el método más fuerte), sin casillas ni correo.
  await olvidarLaSesion(page);
  await ingresarHastaElSegundoFactor(page, correo);

  await expect(page.getByRole('radio', { name: 'Passkey', exact: true })).toBeChecked();
  await expect(page.locator('.mfa-bajada')).toContainText('Confirma que eres tú con la passkey');
  await expect(page.locator('input.muni-otp')).toHaveCount(0);
  await expect(page.getByRole('button', { name: 'Enviar otro código' })).toHaveCount(0);

  await page.getByRole('button', { name: 'Usar passkey' }).click();
  await page.waitForURL((url) => url.pathname.startsWith('/admin'), { timeout: 20_000 });

  // El autenticador firmó de verdad: su contador avanzó.
  const usadas = await credencialesDe(autenticador);
  expect(usadas[0]?.signCount ?? 0).toBeGreaterThan(registradas[0]?.signCount ?? 0);

  // Tercer ingreso: quien no tiene su dispositivo a mano puede elegir el correo.
  await olvidarLaSesion(page);
  await ingresarHastaElSegundoFactor(page, correo);
  await page.getByRole('radio', { name: 'Código por correo' }).check();
  await expect(page.getByRole('button', { name: 'Enviar otro código' })).toBeVisible();
  await expect(page.locator('input.muni-otp')).toHaveCount(6);

  // Al elegir el correo la pantalla generó su código: el conocido se siembra DESPUÉS.
  sembrarCodigoMfa(correo, CODIGO);
  await escribirCodigo(page, CODIGO);
  await page.waitForURL((url) => url.pathname.startsWith('/admin'), { timeout: 20_000 });
});
```

**Paso 2.** Commit (con `git add` previo): `git commit --only -- e2e/tests/mfa-metodos.spec.ts`.
Mensaje: `test(mfa): prueba en el navegador el autenticador, la passkey y los códigos de recuperación`.

**Verificación:**

```bash
bash "$S/verificar.sh" mfa-etapa-3 2 'npm --prefix e2e run typecheck'
bash "$S/verificar.sh" mfa-etapa-3 2 'export SEG_E2E_ESTADO=/home/cesar/.local/share/seg-mfa/e2e-estado; /home/cesar/.local/share/seg-mfa/seg-e2e.sh "$PWD" probar mfa-metodos --retries=0; r=$?; /home/cesar/.local/share/seg-mfa/seg-e2e.sh "$PWD" bajar; exit $r'
bash "$S/verificar.sh" mfa-etapa-3 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CiEnParaleloTest.php'
```

## Tarea 3

La sala sigue siendo instalable después del segundo factor, y el camino no sale del `scope`.

**Archivos:** `e2e/tests/consola-sala-pwa.spec.ts` (se reemplaza entero). Usa `e2e/tests/mfa.ts`.

Qué cambia respecto del archivo actual: el paso por `/verificar-mfa` deja de ser condicional
(`:56-73`) y se quita la cláusula `process.env.MFA_ENABLED === 'false' || …` (`:76`); se registra cada
navegación de la página y se exige que todas queden dentro del `scope` del manifiesto; se agrega el
caso de la cuenta nueva, que además pasa por `/mfa/respaldo`. El caso del manifiesto sin cookie
queda igual.

**Paso 1.** Reemplazar `e2e/tests/consola-sala-pwa.spec.ts` por:

```ts
import { chromium, expect, test, type BrowserContext, type Page } from '@playwright/test';
import fs from 'node:fs';
import os from 'node:os';
import path from 'node:path';

import { claveDeLasCuentasDemo } from './credenciales';
import { borrarCuentasDePrueba, crearCuenta, escribirCodigo } from './mfa';
import { enLaAplicacion, sembrarCodigoMfa } from './tinker';

/**
 * La sala de monitoreo instalable como PWA (plan consola-sala-pwa), medida en
 * un Chromium de verdad. El recorrido es el de una pantalla de la sala con la
 * sesión vencida: abrir /consola/sala sin sesión, ingresar, pasar el segundo
 * factor y volver a la sala.
 *
 * El segundo factor es el de laravel-muni-mfa y acá es OBLIGATORIO: si el
 * recorrido no pasa por `/verificar-mfa`, el caso falla (antes era un paso
 * condicional y la prueba pasaba con el segundo factor apagado). Sus pantallas
 * NO enlazan el manifiesto de la sala; lo que mantiene a la aplicación instalada
 * dentro de su ventana es el `scope` «/» del manifiesto. Por eso se registra
 * cada navegación: una sola fuera del `scope` y la sala instalada abriría la
 * barra del navegador en medio del ingreso.
 *
 * Contexto PERSISTENTE (perfil temporal) y `channel: 'chromium'`: un contexto
 * normal de Playwright es efímero y Chrome contesta `in-incognito` a
 * `Page.getInstallabilityErrors`; el headless-shell no es el navegador que se
 * instala. Sin service worker: Chrome y Edge no lo exigen para instalar.
 */
const USUARIO = 'supervisor@seguridad.test';
const CODIGO_MFA = '135790';
const MANIFIESTO = '/consola/manifest.webmanifest';

test.afterAll(() => {
  borrarCuentasDePrueba();
});

/** Mismo vaciado que publico-denuncia-pwa.spec.ts: manifiesto e ingreso comparten `lectura-publica`. */
function restablecerLecturaPublica(): void {
  enLaAplicacion(
    '$ips = ["127.0.0.1", "::1"];' +
      ' foreach (@file("/proc/net/route") ?: [] as $linea) { $c = preg_split("/\\s+/", trim($linea));' +
      ' if (($c[1] ?? "") === "00000000" && isset($c[2])) { $ips[] = long2ip(hexdec(implode("", array_reverse(str_split($c[2], 2))))); } }' +
      ' foreach (array_unique($ips) as $ip) { Illuminate\\Support\\Facades\\RateLimiter::clear(md5("lectura-publica" . $ip)); }' +
      ' echo "ok";',
  );
}

/** Las direcciones por las que pasa la página (solo el marco principal), en orden. */
function registrarRecorrido(page: Page): string[] {
  const visitadas: string[] = [];

  page.on('framenavigated', (marco) => {
    if (marco === page.mainFrame() && marco.url().startsWith('http')) {
      visitadas.push(marco.url());
    }
  });

  return visitadas;
}

/** Las rutas del recorrido, sin repetir la misma dos veces seguidas (la sala cambia su propia dirección sin recargar). */
function rutasDe(visitadas: string[]): string[] {
  return visitadas
    .map((url) => new URL(url).pathname)
    .filter((ruta, indice, rutas) => indice === 0 || ruta !== rutas[indice - 1]);
}

async function abrirPerfil(baseURL: string | undefined): Promise<{ contexto: BrowserContext; perfil: string; page: Page }> {
  const perfil = fs.mkdtempSync(path.join(os.tmpdir(), 'sala-pwa-'));
  const contexto = await chromium.launchPersistentContext(perfil, { channel: 'chromium', headless: true, baseURL, locale: 'es-CL' });
  const page = contexto.pages()[0] ?? (await contexto.newPage());

  return { contexto, perfil, page };
}

/** Sin sesión: la sala manda al ingreso (que sí enlaza el manifiesto) y, con la contraseña, al segundo factor. */
async function deLaSalaAlSegundoFactor(page: Page, correo: string): Promise<void> {
  await page.goto('/consola/sala');
  await expect(page).toHaveURL(/\/login$/);
  await expect(page.locator('link[rel="manifest"]')).toHaveAttribute('href', MANIFIESTO);

  await page.locator('#email').fill(correo);
  await page.locator('#password').fill(claveDeLasCuentasDemo());
  await page.locator('button[type="submit"]').click();

  // Sin condicional: el segundo factor está encendido y la pantalla del código TIENE que aparecer.
  // En el primer caso es la cuenta de `auth.setup.ts` (sembrada y sellada por `RolesSeeder`): acá
  // queda afirmado lo que el setup no afirma, que la pantalla es la del paquete, con sus seis casillas.
  await page.waitForURL((url) => url.pathname === '/verificar-mfa', { timeout: 15_000 });
  await expect(page).toHaveTitle(/^Verificación en dos pasos · /);
  await expect(page.locator('input.muni-otp')).toHaveCount(6);

  // El montaje de esta página ya generó y guardó (hasheado) su propio
  // código: se sobrescribe ACÁ, después de esa carga, con uno conocido.
  sembrarCodigoMfa(correo, CODIGO_MFA);
  await escribirCodigo(page, CODIGO_MFA);
}

/** La sala es instalable y todo el recorrido quedó dentro del `scope` de su manifiesto. */
async function comprobarSalaInstalable(contexto: BrowserContext, page: Page, visitadas: string[]): Promise<void> {
  await expect(page.locator('link[rel="manifest"]')).toHaveAttribute('href', MANIFIESTO);

  const cdp = await contexto.newCDPSession(page);

  // Chrome evalúa la instalabilidad en segundo plano (descarga los íconos): se sondea.
  await expect
    .poll(async () => (await cdp.send('Page.getInstallabilityErrors')).installabilityErrors, { timeout: 20_000 })
    .toEqual([]);

  const manifiesto = await cdp.send('Page.getAppManifest');
  expect(manifiesto.errors).toEqual([]);
  expect(new URL(manifiesto.url).pathname).toBe(MANIFIESTO);

  const datos = JSON.parse(manifiesto.data ?? '{}') as Record<string, unknown>;
  expect(datos.start_url).toBe('/consola/sala');
  expect(datos.scope).toBe('/');
  expect(datos.id).toBe('/consola/sala');
  expect(datos.display).toBe('standalone');

  // El `scope` se resuelve contra la dirección del manifiesto, como hace el navegador.
  const alcance = new URL(String(datos.scope), manifiesto.url).href;

  expect(visitadas.length).toBeGreaterThan(0);

  for (const url of visitadas) {
    expect(url.startsWith(alcance), `«${url}» queda fuera del scope «${alcance}» de la sala instalada`).toBe(true);
  }
}

test('sin sesión: /consola/sala → ingreso → segundo factor → sala instalable, sin salir del scope', async ({ baseURL }) => {
  test.setTimeout(90_000);
  restablecerLecturaPublica();

  const { contexto, perfil, page } = await abrirPerfil(baseURL);

  try {
    const visitadas = registrarRecorrido(page);

    await deLaSalaAlSegundoFactor(page, USUARIO);
    await page.waitForURL((url) => url.pathname === '/consola/sala', { timeout: 20_000 });

    expect(rutasDe(visitadas).slice(0, 3)).toEqual(['/login', '/verificar-mfa', '/consola/sala']);
    await comprobarSalaInstalable(contexto, page, visitadas);
  } finally {
    await contexto.close();
    fs.rmSync(perfil, { recursive: true, force: true });
  }
});

test('cuenta nueva: el desvío por «Agrega un método de respaldo» tampoco saca a la sala del scope', async ({ baseURL }) => {
  test.setTimeout(90_000);
  restablecerLecturaPublica();

  const correo = crearCuenta('operador', { nueva: true });
  const { contexto, perfil, page } = await abrirPerfil(baseURL);

  try {
    const visitadas = registrarRecorrido(page);

    await deLaSalaAlSegundoFactor(page, correo);
    await page.waitForURL((url) => url.pathname === '/mfa/respaldo', { timeout: 20_000 });
    await expect(page.getByRole('heading', { level: 1, name: 'Agrega un método de respaldo' })).toBeVisible();

    // «Ahora no, continuar» devuelve a la sala, que es de donde venía.
    await page.getByRole('button', { name: 'Ahora no, continuar' }).click();
    await page.waitForURL((url) => url.pathname === '/consola/sala', { timeout: 20_000 });

    expect(rutasDe(visitadas).slice(0, 4)).toEqual(['/login', '/verificar-mfa', '/mfa/respaldo', '/consola/sala']);
    await comprobarSalaInstalable(contexto, page, visitadas);
  } finally {
    await contexto.close();
    fs.rmSync(perfil, { recursive: true, force: true });
  }
});

test('el manifiesto se sirve sin cookie y como application/manifest+json', async ({ request }) => {
  restablecerLecturaPublica();
  const respuesta = await request.get(MANIFIESTO);

  expect(respuesta.status()).toBe(200);
  expect(respuesta.headers()['content-type']).toContain('application/manifest+json');
  expect(respuesta.headers()['set-cookie']).toBeUndefined();
});
```

**Paso 2.** Commit: `git commit --only -- e2e/tests/consola-sala-pwa.spec.ts`.
Mensaje: `test(consola): la sala instalable exige pasar por el segundo factor y no salir del scope`.

**Verificación:**

```bash
bash "$S/verificar.sh" mfa-etapa-3 3 'npm --prefix e2e run typecheck'
bash "$S/verificar.sh" mfa-etapa-3 3 'export SEG_E2E_ESTADO=/home/cesar/.local/share/seg-mfa/e2e-estado; /home/cesar/.local/share/seg-mfa/seg-e2e.sh "$PWD" probar consola-sala-pwa --retries=0; r=$?; /home/cesar/.local/share/seg-mfa/seg-e2e.sh "$PWD" bajar; exit $r'
bash "$S/verificar.sh" mfa-etapa-3 3 '! grep -n "MFA_ENABLED" e2e/tests/consola-sala-pwa.spec.ts'
```

## Tarea 4

Las capturas del segundo factor y el test que las exige.

**Archivos:** `e2e/manual/capturas-mfa.spec.ts` (nuevo),
`tests/Feature/CapturasDelSegundoFactorTest.php` (nuevo),
`docs/capturas/mfa-unificado/*.png` (16 imágenes nuevas, generadas por el spec).

No existe hoy ningún test PHP que exija estas capturas (ver Diagnóstico): se crea uno, corto, del
mismo estilo que `tests/Feature/CapturasDelManualTest.php` (mira archivos, no corre Playwright).
Las ocho capturas de la rama `feature/mfa-unificado` no se recuperan: son de la pantalla de octubre,
sin selector de métodos. `enlace-profundo.png` no se rehace (el regreso al enlace lo cubren
`tests/Feature/Consola/RegresoALaSalaTrasIngresarTest.php` y los specs de la Tarea 3).

Nombres: `<estado>-<dispositivo>-<tema>.png`. Escritorio 1366×900, móvil 390×844, página completa,
`deviceScaleFactor: 1` (las del manual van a 2; acá importa que pesen poco). Las dieciséis:

| Estado | Variantes |
| --- | --- |
| `inicial` | escritorio-claro, escritorio-oscuro, movil-claro, movil-oscuro |
| `error`, `reenvio`, `bloqueo`, `selector-de-metodos`, `respaldo`, `metodos` | escritorio-claro, movil-oscuro |

Ninguna captura muestra un secreto, un QR ni un código de recuperación: `metodos` y `respaldo` se
toman en su estado inicial, y `selector-de-metodos` es la pantalla de ingreso.

**Paso 1 (test primero).** Crear `tests/Feature/CapturasDelSegundoFactorTest.php`:

```php
<?php

declare(strict_types=1);

/**
 * Las capturas del segundo factor (laravel-muni-mfa) en Seguridad: la evidencia
 * de cómo se ve la pantalla del paquete con la piel de este sistema, en
 * escritorio y en móvil, en claro y en oscuro, y en cada estado que una persona
 * puede encontrarse. Las toma `e2e/manual/capturas-mfa.spec.ts` contra un
 * navegador de verdad; Playwright no corre en esta suite, así que esto mira los
 * archivos.
 *
 * Lo que cobra: que estén todas, que sean PNG del ancho pedido, que no haya
 * imágenes sueltas que nadie regenera, y que el spec no consiga el código por
 * un atajo (el código a la vista o el segundo factor apagado).
 */
dataset('capturas del segundo factor', [
    'inicial, escritorio claro' => ['inicial-escritorio-claro', 1366],
    'inicial, escritorio oscuro' => ['inicial-escritorio-oscuro', 1366],
    'inicial, móvil claro' => ['inicial-movil-claro', 390],
    'inicial, móvil oscuro' => ['inicial-movil-oscuro', 390],
    'error, escritorio claro' => ['error-escritorio-claro', 1366],
    'error, móvil oscuro' => ['error-movil-oscuro', 390],
    'reenvío, escritorio claro' => ['reenvio-escritorio-claro', 1366],
    'reenvío, móvil oscuro' => ['reenvio-movil-oscuro', 390],
    'bloqueo, escritorio claro' => ['bloqueo-escritorio-claro', 1366],
    'bloqueo, móvil oscuro' => ['bloqueo-movil-oscuro', 390],
    'selector de métodos, escritorio claro' => ['selector-de-metodos-escritorio-claro', 1366],
    'selector de métodos, móvil oscuro' => ['selector-de-metodos-movil-oscuro', 390],
    'respaldo, escritorio claro' => ['respaldo-escritorio-claro', 1366],
    'respaldo, móvil oscuro' => ['respaldo-movil-oscuro', 390],
    'métodos, escritorio claro' => ['metodos-escritorio-claro', 1366],
    'métodos, móvil oscuro' => ['metodos-movil-oscuro', 390],
]);

it('la captura existe, es un PNG y tiene el ancho de su dispositivo', function (string $nombre, int $ancho) {
    $ruta = base_path("docs/capturas/mfa-unificado/{$nombre}.png");

    expect($ruta)->toBeFile("Falta docs/capturas/mfa-unificado/{$nombre}.png");

    $medidas = getimagesize($ruta);

    expect($medidas)->not->toBeFalse()
        ->and($medidas['mime'] ?? null)->toBe('image/png')
        ->and($medidas[0] ?? null)->toBe($ancho)
        ->and($medidas[1] ?? 0)->toBeGreaterThan(400);
})->with('capturas del segundo factor');

it('en la carpeta están esas dieciséis capturas y ninguna más', function () {
    $archivos = array_map(
        fn (string $ruta): string => basename($ruta),
        glob(base_path('docs/capturas/mfa-unificado/*')) ?: [],
    );

    expect($archivos)->toHaveCount(16);

    foreach ($archivos as $archivo) {
        expect($archivo)->toMatch('/^(inicial|error|reenvio|bloqueo|selector-de-metodos|respaldo|metodos)-(escritorio|movil)-(claro|oscuro)\.png$/');
    }
});

it('el spec que las toma no lee el código de la pantalla ni apaga el segundo factor', function () {
    $spec = (string) file_get_contents(base_path('e2e/manual/capturas-mfa.spec.ts'));

    expect($spec)->toMatch('/import\s*\{[^}]*\bsembrarCodigoMfa\b[^}]*\}\s*from\s*[\'"]\.\.\/tests\/tinker[\'"]/s')
        ->and($spec)->toContain('ingresarHastaElSegundoFactor')
        ->and($spec)->not->toContain('MFA_SHOW_CODE')
        ->and($spec)->not->toContain('MFA_ENABLED')
        ->and($spec)->not->toContain('data-codigo-de-prueba');
});
```

**Paso 2 (rojo).** Correr la verificación en rojo (abajo): fallan los tres tests (no hay carpeta ni
spec).

**Paso 3.** Crear `e2e/manual/capturas-mfa.spec.ts`:

```ts
import { expect, test, type Browser, type BrowserContext, type Page } from '@playwright/test';
import fs from 'node:fs';

import {
  borrarCuentasDePrueba,
  crearCuenta,
  crearCuentaConAutenticador,
  escribirCodigo,
  esperarTema,
  ingresarHastaElSegundoFactor,
  intentoRechazado,
  prepararTema,
  proximaRespuestaDeLivewire,
  type Tema,
} from '../tests/mfa';
import { sembrarCodigoMfa } from '../tests/tinker';

/**
 * Capturas del segundo factor (laravel-muni-mfa) con la piel de Seguridad, para
 * `docs/capturas/mfa-unificado/`. Las exige
 * `tests/Feature/CapturasDelSegundoFactorTest.php`.
 *
 * Corre solo si se pide (`CAPTURAS_MFA=1`): `npm run manual:capturas` recorre
 * toda esta carpeta para el manual, y rehacer estas imágenes en cada pasada
 * llenaría el historial de binarios que no cambiaron.
 *
 * El segundo factor va encendido y el código se siembra, como en las pruebas.
 * Ninguna imagen muestra un secreto, un QR ni un código de recuperación.
 */
test.skip(!process.env.CAPTURAS_MFA, 'Capturas del segundo factor: se toman con CAPTURAS_MFA=1.');

const DIRECTORIO = '../docs/capturas/mfa-unificado';
const CODIGO = '246810';
const OTRO_CODIGO = '135791';

type Vista = { dispositivo: 'escritorio' | 'movil'; tema: Tema; todosLosEstados: boolean };

const VISTAS: Vista[] = [
  { dispositivo: 'escritorio', tema: 'claro', todosLosEstados: true },
  { dispositivo: 'escritorio', tema: 'oscuro', todosLosEstados: false },
  { dispositivo: 'movil', tema: 'claro', todosLosEstados: false },
  { dispositivo: 'movil', tema: 'oscuro', todosLosEstados: true },
];

const TAMANOS = {
  escritorio: { width: 1366, height: 900 },
  movil: { width: 390, height: 844 },
};

test.beforeAll(() => {
  fs.mkdirSync(DIRECTORIO, { recursive: true });
});

test.afterAll(() => {
  borrarCuentasDePrueba();
});

async function abrir(browser: Browser, baseURL: string | undefined, vista: Vista): Promise<{ contexto: BrowserContext; page: Page }> {
  const contexto = await browser.newContext({
    baseURL,
    locale: 'es-CL',
    viewport: TAMANOS[vista.dispositivo],
    deviceScaleFactor: 1,
    storageState: { cookies: [], origins: [] },
  });
  const page = await contexto.newPage();

  await prepararTema(page, vista.tema);

  return { contexto, page };
}

async function capturar(page: Page, vista: Vista, estado: string): Promise<void> {
  await esperarTema(page, vista.tema);
  await page.evaluate(async () => {
    await document.fonts.ready;
  });
  await page.screenshot({ path: `${DIRECTORIO}/${estado}-${vista.dispositivo}-${vista.tema}.png`, fullPage: true });
}

for (const vista of VISTAS) {
  const etiqueta = `${vista.dispositivo}, ${vista.tema}`;

  test(`código por correo: inicial${vista.todosLosEstados ? ', error, reenvío y bloqueo' : ''} (${etiqueta})`, async ({ browser, baseURL }) => {
    test.setTimeout(120_000);
    const correo = crearCuenta('operador');
    const { contexto, page } = await abrir(browser, baseURL, vista);

    try {
      await ingresarHastaElSegundoFactor(page, correo);
      await capturar(page, vista, 'inicial');

      if (!vista.todosLosEstados) {
        return;
      }

      // Error: un código que no es.
      sembrarCodigoMfa(correo, CODIGO);
      await intentoRechazado(page, OTRO_CODIGO);
      await expect(page.locator('#mfa-error-code')).toHaveText('El código ingresado es incorrecto o ha expirado.');
      await capturar(page, vista, 'error');

      // Reenvío: «Te enviamos un código nuevo».
      const respuesta = proximaRespuestaDeLivewire(page);
      await page.getByRole('button', { name: 'Enviar otro código' }).click();
      await respuesta;
      await expect(page.locator('.mfa-bajada')).toContainText('Te enviamos un código nuevo');
      await capturar(page, vista, 'reenvio');

      // Bloqueo: el sexto intento del minuto (ya va uno).
      for (let intento = 0; intento < 5; intento++) {
        await intentoRechazado(page, OTRO_CODIGO);
      }

      await expect(page.locator('#mfa-error-code')).toHaveText(/Demasiados intentos\. Espera .+ antes de volver a probar\./);
      await capturar(page, vista, 'bloqueo');
    } finally {
      await contexto.close();
    }
  });

  if (!vista.todosLosEstados) {
    continue;
  }

  test(`selector de métodos (${etiqueta})`, async ({ browser, baseURL }) => {
    const { correo } = crearCuentaConAutenticador('supervisor');
    const { contexto, page } = await abrir(browser, baseURL, vista);

    try {
      await ingresarHastaElSegundoFactor(page, correo);
      await expect(page.getByRole('group', { name: 'Elige cómo verificarte' })).toBeVisible();
      await expect(page.getByRole('radio', { name: 'Aplicación autenticadora (TOTP)' })).toBeChecked();
      await capturar(page, vista, 'selector-de-metodos');
    } finally {
      await contexto.close();
    }
  });

  test(`oferta de respaldo de la cuenta nueva (${etiqueta})`, async ({ browser, baseURL }) => {
    const correo = crearCuenta('operador', { nueva: true });
    const { contexto, page } = await abrir(browser, baseURL, vista);

    try {
      await ingresarHastaElSegundoFactor(page, correo);
      sembrarCodigoMfa(correo, CODIGO);
      await escribirCodigo(page, CODIGO);
      await page.waitForURL((url) => url.pathname === '/mfa/respaldo', { timeout: 20_000 });
      await expect(page.getByRole('button', { name: 'Ahora no, continuar' })).toBeVisible();
      await capturar(page, vista, 'respaldo');
    } finally {
      await contexto.close();
    }
  });

  test(`página «Métodos de verificación» (${etiqueta})`, async ({ browser, baseURL }) => {
    const correo = crearCuenta('jefatura');
    const { contexto, page } = await abrir(browser, baseURL, vista);

    try {
      await ingresarHastaElSegundoFactor(page, correo);
      sembrarCodigoMfa(correo, CODIGO);
      await escribirCodigo(page, CODIGO);
      await page.waitForURL((url) => url.pathname.startsWith('/admin'), { timeout: 20_000 });

      await page.goto('/mfa/metodos');
      await expect(page.getByRole('heading', { level: 1, name: 'Métodos de verificación' })).toBeVisible();
      await expect(page.getByRole('button', { name: 'Configurar aplicación autenticadora' })).toBeVisible();
      await capturar(page, vista, 'metodos');
    } finally {
      await contexto.close();
    }
  });
}
```

**Paso 4.** Tomar las capturas (comando de verificación de abajo) y MIRARLAS una por una con `Read`
antes de commitear: el escudo y la franja de gobierno arriba, la tarjeta centrada, el modo oscuro de
verdad oscuro (no los colores de un modo sobre el fondo del otro), el mensaje de cada estado a la
vista, nada cortado a 390 px. Si una captura muestra un defecto, es un hallazgo: va a `reporte.md`
con el nombre del archivo y NO se retoca la imagen.

**Paso 5.** Commit (con `git add` previo de todo lo nuevo):
`git commit --only -- e2e/manual/capturas-mfa.spec.ts tests/Feature/CapturasDelSegundoFactorTest.php docs/capturas/mfa-unificado`.
Mensaje: `docs(mfa): capturas del segundo factor del paquete y el test que las exige`.

**Verificación:**

```bash
# Antes del paso 3 (debe fallar):
bash "$S/verificar.sh" mfa-etapa-3 4 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CapturasDelSegundoFactorTest.php'
# Después del paso 3:
bash "$S/verificar.sh" mfa-etapa-3 4 'npm --prefix e2e run typecheck'
bash "$S/verificar.sh" mfa-etapa-3 4 'export SEG_E2E_ESTADO=/home/cesar/.local/share/seg-mfa/e2e-estado; CAPTURAS_MFA=1 /home/cesar/.local/share/seg-mfa/seg-e2e.sh "$PWD" probar --config manual.config.ts capturas-mfa --retries=0; r=$?; /home/cesar/.local/share/seg-mfa/seg-e2e.sh "$PWD" bajar; exit $r'
bash "$S/verificar.sh" mfa-etapa-3 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CapturasDelSegundoFactorTest.php tests/Feature/CapturasDelManualTest.php tests/Feature/CiEnParaleloTest.php'
bash "$S/verificar.sh" mfa-etapa-3 4 './vendor/bin/pint --test tests/Feature/CapturasDelSegundoFactorTest.php'
```

### Verificación final (toda la etapa)

```bash
bash "$S/verificar.sh" mfa-etapa-3 final 'npm --prefix e2e run typecheck'
bash "$S/verificar.sh" mfa-etapa-3 final 'export SEG_E2E_ESTADO=/home/cesar/.local/share/seg-mfa/e2e-estado; /home/cesar/.local/share/seg-mfa/seg-e2e.sh "$PWD" probar mfa-correo mfa-accesibilidad mfa-metodos consola-sala-pwa auth-anillo-de-foco --retries=0; r=$?; c="$(docker exec -w /app seg-e2e-app php artisan tinker --execute "echo json_encode([config(\"muni-mfa.enabled\"), config(\"muni-mfa.show_code\")]);" 2>&1)"; /home/cesar/.local/share/seg-mfa/seg-e2e.sh "$PWD" bajar; echo "config MFA del stack: $c"; test "$r" = 0 && printf "%s\n" "$c" | grep -qxF "[true,false]"'
bash "$S/verificar.sh" mfa-etapa-3 final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CapturasDelSegundoFactorTest.php tests/Feature/CapturasDelManualTest.php tests/Feature/CiEnParaleloTest.php tests/Feature/PuertaDeLasE2eDelBundleTest.php'
bash "$S/verificar.sh" mfa-etapa-3 final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" mfa-etapa-3 final './vendor/bin/pint --test'
bash "$S/verificar.sh" mfa-etapa-3 final '! grep -rnE "MFA_SHOW_CODE|MFA_ENABLED|bypassCSP|disableRules" e2e/tests/mfa.ts e2e/tests/mfa-correo.spec.ts e2e/tests/mfa-accesibilidad.spec.ts e2e/tests/mfa-metodos.spec.ts e2e/tests/consola-sala-pwa.spec.ts e2e/manual/capturas-mfa.spec.ts'
# El código de prueba a la vista solo se nombra para afirmar que NO está:
bash "$S/verificar.sh" mfa-etapa-3 final 'test "$(grep -rn "data-codigo-de-prueba" e2e/tests/mfa.ts e2e/tests/mfa-correo.spec.ts e2e/tests/mfa-accesibilidad.spec.ts e2e/tests/mfa-metodos.spec.ts e2e/tests/consola-sala-pwa.spec.ts e2e/manual/capturas-mfa.spec.ts | grep -v "toHaveCount(0)" | wc -l)" = 0'
bash "$S/verificar.sh" mfa-etapa-3 final 'test ! -e resources/views/vendor/muni-mfa && git diff --quiet <<BASE_ETAPA3>> -- app config routes resources database composer.json composer.lock package.json package-lock.json e2e/package.json e2e/package-lock.json e2e/playwright.config.ts e2e/manual.config.ts e2e/tests/tinker.ts e2e/tests/auth.setup.ts .github'
bash "$S/verificar.sh" mfa-etapa-3 final 'test -z "$(git status --porcelain | grep -v -E "^\?\? (vendor/|public/build/|node_modules/|e2e/node_modules/|e2e/test-results/|e2e/playwright-report/|e2e/\.auth/)")"'
bash "$S/verificar.sh" mfa-etapa-3 final 'red-team-fuzzer --base <<BASE_ETAPA3>> .'
bash "$S/verificar.sh" mfa-etapa-3 final 'universal-pattern-detector --with-semgrep --base <<BASE_ETAPA3>> .'
```

`reporte.md` y `bloqueo.md` van en `.superpowers/minimax/mfa-etapa-3/` (carpeta ignorada por git).
Todos los comandos de prueba ya bajan el stack. Si una corrida se corta a mano (Ctrl+C, máquina sin
memoria), antes de seguir: `SEG_E2E_ESTADO=/home/cesar/.local/share/seg-mfa/e2e-estado /home/cesar/.local/share/seg-mfa/seg-e2e.sh "$PWD" bajar`
y `/home/cesar/.local/share/seg-mfa/seg-e2e.sh "$PWD" estado` (no debe listar nada).

El `.env` que generó la receta (ignorado por git, con la marca en la primera línea) lo deja el
constructor: lo necesita una ronda de revisión que vuelva a correr las pruebas. Lo borra quien cierra
la etapa (salida 0), y SOLO si la primera línea es la marca:
`head -1 .env | grep -qxF '# seg-e2e: generado para pruebas locales, sin secretos reales' && rm -f .env`.

### Criterios de aceptación (toda la etapa)

- Existen `e2e/tests/mfa.ts`, `mfa-correo.spec.ts`, `mfa-accesibilidad.spec.ts`, `mfa-metodos.spec.ts`,
  `e2e/manual/capturas-mfa.spec.ts`, `tests/Feature/CapturasDelSegundoFactorTest.php` y las 16
  imágenes de `docs/capturas/mfa-unificado/`.
- Todos los casos pasan con `--retries=0` contra el stack del worktree, con
  `config('muni-mfa.enabled') === true` y `config('muni-mfa.show_code') === false` en la app del stack
  (lo comprueba la verificación final por tinker, antes de bajar).
- `auth.setup` pasa con la cuenta `supervisor@seguridad.test` sin desvío por `/mfa/respaldo`, y el
  primer caso de `consola-sala-pwa` afirma ese recorrido (`/login → /verificar-mfa → /consola/sala`).
- `e2e/tests/consola-sala-pwa.spec.ts` ya no menciona `MFA_ENABLED` ni tiene el paso condicional.
- No cambia nada fuera de `e2e/`, `tools/demo/capturas-manifiesto.mjs`, `docs/capturas/` y el test PHP
  nuevo. No existe `resources/views/vendor/muni-mfa/`.
- Mensajes de commit en español, Conventional Commits, sin atribución a ninguna IA (ni
  `Co-Authored-By`, ni líneas de sesión).


## Lo que nunca se afloja

Lista cerrada. Si un caso falla porque el sistema o el paquete 1.25.2 no cumplen lo que el caso
afirma, NO se debilita la afirmación, NO se usa `test.skip`, `test.fixme` ni `test.fail` (la única
excepción es la compuerta `CAPTURAS_MFA` del spec de capturas, que no es una prueba), NO se sube
`retries` y NO se toca `vendor/`: se escribe `.superpowers/minimax/mfa-etapa-3/bloqueo.md` con el
caso, la salida y la traza (`e2e/test-results/`), y se detiene esa tarea. Las demás siguen.

1. **Los specs no apagan el segundo factor.** Ninguno lee, define ni condiciona nada a `MFA_ENABLED`;
   el stack corre con el segundo factor encendido (`.env` generado por la receta, `MFA_ENABLED=true`);
   el paso por `/verificar-mfa` es obligatorio (`ingresarHastaElSegundoFactor`), nunca «si aparece».
2. **El código se siembra con `sembrarCodigoMfa`, nunca con `MFA_SHOW_CODE`.** Nada de
   `MFA_SHOW_CODE`, `[data-codigo-de-prueba]` ni `.mfa-simulador` como fuente del código (solo se
   nombran para afirmar `toHaveCount(0)`). El del autenticador se calcula con el secreto que la página
   muestra; la passkey la firma el autenticador virtual. El stack corre con `MFA_SHOW_CODE=false`.
3. **axe sin reglas deshabilitadas salvo las que el repo ya excluye.** Las cinco etiquetas de `NORMAS`
   (WCAG 2.2 AA), sin `exclude` ni `bypassCSP`. La única regla que el repo excluye hoy es
   `color-contrast` (`panel-a11y-fase4.spec.ts:276`, `panel-vision-4-9.spec.ts:172`,
   `terreno-a11y-fase4.spec.ts:219`, `vecino.ts:143`), en vistas con mapa o degradados donde el
   contraste se mide aparte por píxel; las pantallas del paquete no tienen nada de eso, así que estos
   specs corren SIN `disableRules`, y la verificación final lo exige (`! grep … disableRules`).
4. **Una violación de axe es un bloqueo.** Se reporta en `bloqueo.md` con el id de la regla, los nodos
   y la pantalla/tema; no se excluye el nodo, no se cambia la etiqueta, no se publica la vista del
   paquete para arreglarla (`vendor:publish --tag=muni-mfa-views`).
5. Los topes se prueban como son: cinco intentos por minuto, tres reenvíos cada cinco minutos. No se
   limpia ningún contador desde el spec para que un caso pase (`sembrarCodigoMfa` solo limpia los fallos
   del código, como ya hace), ni se tocan los topes de `config/muni-mfa.php`.
6. Bloqueado es bloqueado: con el tope alcanzado, el código correcto tampoco entra.
7. Un código de autenticador aceptado no se puede repetir, y un código de recuperación sirve una
   sola vez; los de una tanda anterior dejan de servir al generar otra.
8. `/mfa/respaldo` y `/mfa/metodos` responden 403 con la contraseña sola.
9. La sala es instalable (`Page.getInstallabilityErrors` vacío) después del segundo factor, y ninguna
   navegación del recorrido queda fuera del `scope` del manifiesto.
10. Ninguna captura ni mensaje de error muestra un secreto TOTP, un QR o un código de recuperación.
11. La receta `/home/cesar/.local/share/seg-mfa/seg-e2e.sh` no se edita, y ningún comando del plan
    cambia `SEG_E2E_ESTADO`, los puertos (`SEG_E2E_PUERTO`, `SEG_E2E_PUERTO_WS`) ni `SEG_E2E_MIN_GB`.

Lo único que se puede ajustar sin bloqueo, y cada ajuste va a `reporte.md` con el antes y el después:
- el selector con que se abre el menú de la cuenta de Filament (`.fi-user-menu-trigger`) y el rol
  con que Playwright encuentra el ítem «Métodos de verificación» (`link` o `menuitem`), si el DOM real
  difiere;
- la forma de esperar la respuesta de Livewire (`proximaRespuestaDeLivewire`), si el punto final no
  termina en `/update`;
- un tiempo de espera (`timeout`) que quede corto en el equipo, nunca la afirmación que espera;
- el orden exacto de las rutas en `rutasDe()` si el sistema agrega un paso intermedio DENTRO del
  `scope` (la afirmación del `scope` no se toca);
- el texto exacto de una etiqueta (`label[for=…]`) si `x-muni::input` le agrega algo (asterisco,
  «obligatorio»): se cambia `toHaveText` por `toContainText` con el mismo texto, nunca se quita.

## Fuera de alcance

- Cambios a la aplicación (`app/`, `config/`, `routes/`, `resources/`, `database/`), a la CSP, a
  `config/muni-mfa.php`, al paquete `laravel-muni-mfa` y a los demás repos; publicar vistas del
  paquete; `composer update` o cualquier cambio de dependencias (PHP o Node). No se agrega ninguna
  librería a `e2e/package.json`: el TOTP va con `node:crypto`.
- `.github/workflows/ci.yml`, `e2e/playwright.config.ts`, `e2e/manual.config.ts`,
  `e2e/tests/tinker.ts` y `e2e/tests/auth.setup.ts` (su `if` sigue igual: la afirmación del segundo
  factor vive en los specs nuevos y en `consola-sala-pwa`). Los specs nuevos entran al CI por su nombre.
- Los builds `npm run app:build` y `npm run app:build:espejo` que hace el CI (`ci.yml:655-665`): la
  receta no los hace porque solo los necesitan specs ajenos al segundo factor (`terreno-*`,
  `consola-vista-de-demostracion`, `demo-guiada-completa`), que esta etapa no corre. Correr la suite
  E2E completa en local tampoco es parte de esta etapa: la corre el CI.
- Los demás specs que pasan por `/verificar-mfa` de forma condicional: siguen igual (su objeto
  es otra pantalla). Unificarlos sobre `e2e/tests/mfa.ts` es una limpieza aparte.
- `e2e/manual/capturas-sala.spec.ts:7` (ruta absoluta a un worktree que ya no existe), el manual
  (`docs/manual/`), los guiones y videos de la demo (`tools/demo/`, salvo el comentario de la
  Tarea 1) y recuperar las capturas de la rama `feature/mfa-unificado`.
- La passkey en producción (`APP_URL=http://127.0.0.1:8050`, `docs/DESPLIEGUE.md:105`): ahí no se
  puede registrar y no es algo que una prueba de navegador arregle.
- El enlace a «Métodos de verificación» dentro de la consola React (`Marco.tsx`): lo cubre
  `Marco.test.tsx` de la etapa 2; acá se entra por el menú del panel.
- El APK y el emulador Android (`e2e/android/`), que usan token y no pasan por el segundo factor.
- Editar, versionar o copiar al repo la receta `seg-e2e.sh`, y tocar `seg-test.sh`, la red
  `seg-mfa-test` (`10.250.77.0/24`) o sus contenedores.
- Octane: ni la receta ni el CI lo usan para el E2E.
- `git push`, PR, merge, despliegue y cualquier acción sobre producción o sobre la demo.

PLAN_LISTO
