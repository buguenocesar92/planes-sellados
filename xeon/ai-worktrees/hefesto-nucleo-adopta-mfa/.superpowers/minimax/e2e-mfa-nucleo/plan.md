# Plan: E2E del flujo MFA del núcleo sobre hefesto/laravel-mfa 0.3.0 (`e2e-mfa-nucleo`)

- Repo: `hefesto-scaffold`, worktree `~/ai-worktrees/hefesto-nucleo-adopta-mfa`, rama `feature/nucleo-adopta-mfa`
  (misma rama que `nucleo-adopta-mfa`: este carril prueba el núcleo **ya sobre el paquete**).
- Spec: `~/ai-worktrees/hefesto-spec-pruebas-faltantes/docs/superpowers/specs/2026-12-01-pruebas-faltantes-design.md`
  §3.2 (`e2e-mfa-nucleo`), §3.4 y §5 (carril 11). API del paquete:
  `~/ai-worktrees/hefesto-laravel-mfa-todos-los-canales/docs/superpowers/specs/2026-12-01-mfa-todos-los-canales-design.md`.
- Zona sensible (CI y auth). Revisión con `ARQ_REPLAN_AUTO=0`.

## Precondiciones

1. Tag `v0.3.0` de `hefesto-laravel-mfa` publicado (`git ls-remote --tags`), y `nucleo-adopta-mfa` **aprobado** en esta
   rama (`claude-arquitecto.sh estado nucleo-adopta-mfa` con APROBADO final). Si no, `bloqueo.md` y parar.
2. Las rutas reales de la 0.3.0 son `hefesto-mfa.verify` = `/mfa/verificar` y `hefesto-mfa.metodos` = `/mfa/metodos`
   (`php artisan route:list --name=hefesto-mfa`). Si difieren, `bloqueo.md` con la salida.
3. La 0.3.0 implementa la decisión de César «con TOTP o passkey, el correo deja de ser factor de ingreso» (la
   pantalla no ofrece correo a esa cuenta y el servidor rechaza pedirlo): Tarea 3 de
   `mfa-aal2-olvido-correo` del paquete (`SelectorDeMetodos::puedeUsarse`; `reenviar` y el envío del `mount` pasan
   por el selector). Se comprueba contra la API real del tag; si no coincide, `bloqueo.md` y se reporta, sin
   debilitar el aserto. Las cuentas de prueba tienen el correo verificado (`email_verified_at`, que la recuperación
   por correo exige junto con `MustVerifyEmail`). El arquitecto fija al sellar en `METODO_REENVIO` (pantalla.ts) el nombre real de la acción de
   `Livewire\VerificarMfa` que envía el código por correo.

## Diagnóstico

- `e2e/playwright.config.ts:17-41`: un solo proyecto `chromium` que depende de `setup` (`auth.setup.ts`, sesión
  guardada en `.auth/user.json`). El ingreso resuelve el código con `MFA_SHOW_CODE=true`: ningún E2E prueba el
  segundo factor de verdad (spec §1, fila 9).
- `e2e/playwright.config.ts:19`: `headless: true` ya está; no hay `reducedMotion` ni bloqueo de WebGL. La lección del
  29-nov (Chrome headless 44 min con `three` por software) exige las tres cosas en todo E2E nuevo.
- `.github/workflows/ci.yml:243-435`: el job de E2E por PR corre `accesibilidad` (`:419`) y `npm test` (`:427`,
  `continue-on-error`) con `MFA_SHOW_CODE=true`, `HEFESTO_ADMIN_VPN_ONLY=false` (`:287`) y Redis (`:267-273`). No hay
  workflow nocturno (`ls .github/workflows`: no existe `e2e-noche.yml`). Spec §5: el E2E de MFA va de noche en el Xeon,
  0 minutos de GitHub.
- `docker-compose.yml`: no hay Mailpit. El código por correo no tiene cómo leerse sin `show_code`.
- Lo que el paquete garantiza y el navegador tiene que ver (spec MFA): código por correo de 6 dígitos con TTL 5 min;
  `fallos_por_codigo` = 5 anula el código; `intentos_por_minuto` = 5; códigos de recuperación
  `IIIIII-SSSS-SSSS-SSSS-SSSS` (Base32 de Crockford, MFA-W01) de un solo uso que **no completan un step-up solos**; `panel:codigo-de-rescate <correo> --force` rota la contraseña e imprime
  «Contraseña temporal» y «Código del segundo factor»; step-up (`MFA_STEP_UP_ENABLED=true`) pide un segundo canal
  distinto cuando la cuenta tiene dos; `ExigirSegundoFactor` es persistente en Livewire.
- `POST /livewire/update`: en Livewire 4 la ruta lleva hash (la lee el navegador de `script[data-update-uri]`), y el
  snapshot va firmado con la `APP_KEY`, no atado a la sesión. Por eso el ataque realista es: una sesión con solo la
  contraseña reutiliza un snapshot legítimo de un formulario del panel. Debe volver 302 a `/mfa/verificar` (o 401/403)
  y no guardar nada; la misma petición desde la sesión verificada devuelve 200 y sí guarda (contraprueba: sin ella un
  419 o un payload mal armado daría verde falso).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un page object de pruebas (convención de Playwright, no un patrón
  del catálogo) para aislar los selectores de las pantallas del paquete, que aún pueden cambiar con `mfa-ui-metodos`.

## Crítica del plan (Copilot, zona sensible)

Ronda 1 (1-dic noche, `copilot-worker`, cuenta personal): **OBJECIONES**, 12 puntos. Resolución:
1. Tag `v0.3.0` como precondición: **rechazada**. Es la regla del coordinador: no se sella ni construye sin el tag.
2. `admin@example.com` sin garantía: **aceptada** (lo crea `RolesSeeder`; el runner lo comprueba y le registra TOTP).
3. Segunda pasada con `APP_ENV=testing`: **aceptada** (mismo `.env.e2emfa` completo).
4. `MAILPIT_URL` libre con `DELETE`: **aceptada** (solo `http` en loopback y sin credenciales).
5. `codigoPorCorreo` frágil: **aceptada** (`ok()`, destinatario exacto, el más reciente, un único código).
6. Alfabeto de recuperación: **aceptada** (Crockford sin I, L, O, U; códigos únicos). Se mantiene «≥ 8» porque la
   cantidad la fija el paquete.
7. `test.skip`: **aceptada** (falla explícita si falta el caso anterior; `test.skip` prohibido en criterios).
8. Persistencia del ataque Livewire: **aceptada** (se lee el nombre en la base antes y después). IDOR entre cuentas no
   administradoras: fuera de alcance (no es el segundo factor).
9. Desafío visible y destinatario: **aceptada** (campo del código visible; destinatario exacto en Mailpit).
10. Validar el workflow ejecutándolo: **rechazada en parte**. El YAML ya se parsea con Symfony Yaml y se afirman
    disparadores, permisos, `runs-on`, servicios y variables; ejecutarlo de verdad es la corrida nocturna, no un test.
11. `if: vars.RUNNER_CI == 'xeon'` que salta en verde: **rechazada**. Es la política del CI (todo al Xeon; sin Xeon el
    job no corre por diseño, igual que el resto de los workflows del repo).
12. Trazas con cookies y códigos en el artefacto: **aceptada** (trazas, capturas y video apagados en el proyecto `mfa`).
Además entran, por decisión de César: el caso del administrador existente que cae en el enrolamiento, el caso «con
TOTP el correo deja de ser factor», y las cuentas por rol (`operador_e2e` no obligado, `administrator` obligado). El
step-up por correo tras el TOTP sale: con la decisión de César el correo ya no es factor de ingreso para esa cuenta.
Ronda 2: **OBJECIONES**, 8 puntos. Resolución:
1. `admin@example.com` no se siembra en `e2emfa`: **aceptada** (el runner la crea).
2. `auth.setup.ts` sin TOTP: **rechazada**, el crítico no tenía el otro plan: la Tarea 6 de `nucleo-adopta-mfa` le
   agrega la rama TOTP con `E2E_ADMIN_TOTP`.
3. «7 passed»: **aceptada** (8, y el runner lo exige).
4. Unicidad tautológica: **aceptada** (`registrarTotp` devuelve la lista sin deduplicar).
5. `data-update-uri` a otro origen: **aceptada** (mismo origen o error).
6. Rechazo directo por texto: **aceptada** (snapshot parseado; nombres de propiedad y acción fijados al sellar,
   Precondición 3).
7. `workflow_dispatch` sobre otra rama en el Xeon: **aceptada** (solo `develop`, checkout sin `ref`).
8. Test del workflow laxo: **aceptada** (cron exacto, concurrencia, timeout, checkout, y sin skip/only/fixme en el spec).
Ronda 3: **OBJECIONES**, 3 puntos, todas **aceptadas**: el caso de recuperación exige que el código se acepte (sin
alerta y con aviso de segundo paso) antes de usar el TOTP; el test del workflow exige un único checkout sin `ref` y
`cancel-in-progress: false`; y afirma `trace`, `screenshot` y `video` en `'off'` en el proyecto `mfa`.
Ronda 4: **OBJECIONES**, 3 puntos, todas **aceptadas**: el cron se documenta en UTC con el corrimiento estacional;
`schedule` solo corre en la rama predeterminada (`main`), así que el `if` exige `main` y no `develop`; y las
aserciones de configuración efectiva leen `run`/`env` de los pasos, no el texto completo.
Ajuste posterior (coordinador, 1-dic noche): el «correo solo como recuperación» está en la Tarea 3 de
`mfa-aal2-olvido-correo` del paquete; la Precondición 3 apunta ahí y las cuentas de prueba llevan el correo verificado.

Ronda 5 (última por tope del coordinador): **OBJECIONES**, 2 puntos, **aceptadas**: los asertos se atan al paso que
corre Playwright (`--project=mfa`, `working-directory: e2e`, `MAILPIT_URL`) y al que prepara el entorno; toda acción
externa va fijada por SHA de 40 caracteres.
**Crítica cerrada** (tope del coordinador: cinco rondas).

## Reglas de ejecución vigentes (dev-8c, César 1-dic noche)

Fuente: `~/Dev/reports/personal/dev-8c-reglas-vigentes.md`. Mandan sobre cualquier otra mención de este plan.
- Un solo trabajo pesado a la vez en toda la sesión (constructor, Pest, PHPStan, Playwright, composer install), y nada
  nuevo con carga de 1 min ≥ 40. Todo lo pesado va envuelto en
  `/tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/pesado-8c.sh`, por fuera de
  `verificar.sh` (`pesado-8c.sh bash $S/verificar.sh <slug> <N> '<cmd>'`), sin quitar `~/bin/carga-segura` del comando
  interno. Prohibido nice/ionice.
- Constructor: **siempre** MiniMax con la cuenta principal, también en los dos lanzamientos:
  `pesado-8c.sh env MINIMAX_CUENTAS_DIR=/var/empty bash $S/minimax-construye.sh <slug> > <log> 2>&1`.
  Ante un 429 de ritmo puro se espera 5–10 min y se reintenta. Con «Token Plan usage limit reached» (código 2056)
  MiniMax cuenta como no disponible y el constructor pasa a sonnet o haiku headless
  (`pesado-8c.sh ~/bin/carga-segura <nombre> -- env ARQUITECTO_ESTRICTO=0 claude -p --model sonnet …`). Nunca fable.
  No se sondea MiniMax. Cualquier otro fallo: mensaje exacto al coordinador.
- Crítica antes de sellar (zona sensible: auth): Copilot (`copilot-worker` con `COPILOT_CUENTA=buguenocesar92`), su
  veredicto anotado abajo en «Crítica del plan».
- Revisión: `ARQ_REPLAN_AUTO=0 ARQUITECTO_CADENA=codex,gemini,copilot,claude
  GEMINI_ARQUITECTO_MODELOS=gemini-4-neon-high,gemini-4-carbon-high COPILOT_CUENTA=buguenocesar92
  COPILOT_ARQUITECTO_MODEL=auto`, precedida del grep `docker|inspect|_PASSWORD` sobre el material del constructor.
- PR a develop de a uno, sin tags, nunca `--delete-branch` ni `gh auth switch`; pantallas nuevas paran antes de main.

## Restricciones del constructor

- **`tools/dev/test-aislado.sh` hoy lee la clave de MariaDB del stack compartido** (`docker inspect`/`printenv`;
  lo corrige el carril `calidad-seguridad-arnes-aislado`). Hasta que ese arreglo esté en develop lo corre **solo el
  arquitecto**, y siempre con la salida recortada (`2>&1 | tail -n 40` bajo `pipefail`, como en los comandos de
  abajo), para no volcarla completa en `verificacion.txt` ni en logs. Toda entrada de `verificacion.txt` con
  `test-aislado.sh` o con el runner de `~/ai-worktrees/.runners/` es del arquitecto; el grep de `docker|inspect|_PASSWORD`
  previo a `revisar` se aplica solo a lo que tocó o ejecutó el constructor.
- **Prohibido `docker`** en cualquier forma y la inspección de contenedores o procesos ajenos.
- **Prohibido leer el entorno o las credenciales de otros procesos o contenedores.**
- **Prohibido editar `verificacion.txt` a mano.**
- **Motor de pruebas fijo**: Playwright (proyecto `mfa`) contra la base y el Mailpit desechables que levanta **el
  arquitecto** con su propio script fuera del repo, y Pest vía `tools/dev/test-aislado.sh`, también corrido por el
  arquitecto. El constructor solo corre en el host `tsc --noEmit`, `npx playwright test --list`, `php -l`, PHPStan y
  Pint. Construcción en dos lanzamientos: (1) tests y soporte; (2) workflow y ajustes del page object tras la
  primera corrida del arquitecto.

- **Fase activa del lanzamiento: antes de tocar nada, lee `.superpowers/minimax/e2e-mfa-nucleo/fase.md`.** El arquitecto la
  copia ahí desde `fase-1-tests.md` o `fase-2-implementacion.md` (anexos de este directorio) antes de cada
  lanzamiento. Su alcance manda: en la fase 1 no se escribe código de producción; en la fase 2 no se tocan los tests
  de aceptación ya commiteados. No edites `fase.md` ni sus anexos.

- Prohibido exportar o pasar `CARGA_MAX_*`. Todo lo pesado por `~/bin/carga-segura <nombre> -- <cmd>`.
- No leer ni editar `.env`. No usar el stack de desarrollo ni su base.
- Playwright: headless, `reducedMotion: 'reduce'`, Chromium con `--disable-webgl --disable-3d-apis`, `three` bloqueado
  por `page.route`, y todo contexto creado a mano se cierra en `finally`. Nunca dejar un navegador vivo.
- Los asertos de `mfa-nucleo.spec.ts` no se cambian. Si el marcado real de la 0.3.0 no coincide con un selector, se
  ajusta **solo** `e2e/tests/mfa/pantalla.ts`.
- Commits en español, sin atribución a IA, `git -c core.fsmonitor=false commit --only -- <rutas>`. Sin `git stash`, sin
  `HUMAN_OVERRIDE`, sin push.
- Antes de revisar: `bash $S/verificar.sh e2e-mfa-nucleo final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh e2e-mfa-nucleo final 'universal-pattern-detector --with-semgrep .'`.

## Tarea 1: proyecto `mfa` de Playwright, soporte y page object

**Archivos**: `e2e/playwright.config.ts`, `e2e/tests/mfa/soporte.ts`, `e2e/tests/mfa/pantalla.ts`.

**Contratos**
- `playwright.config.ts`: el proyecto `chromium` agrega `testIgnore: /mfa-nucleo\.spec\.ts/`. Proyecto nuevo, sin
  `dependencies` ni `storageState`:

```ts
{
  name: 'mfa',
  testMatch: /mfa-nucleo\.spec\.ts/,
  retries: 0, // serial y con cuentas ya usadas: un reintento no prueba nada
  use: {
    ...devices['Desktop Chrome'],
    headless: true,
    // `reducedMotion` no es opción de `use` (TS2353, ver e2e/tsconfig.json): va en contextOptions.
    contextOptions: { reducedMotion: 'reduce' },
    launchOptions: { args: ['--disable-webgl', '--disable-3d-apis'] },
    // Trazas, capturas y video guardarían cookies, cabeceras y códigos MFA: apagados en este proyecto.
    trace: 'off',
    screenshot: 'off',
    video: 'off',
  },
},
```

- `e2e/tests/mfa/soporte.ts` (exacto):

```ts
import { execFileSync } from 'node:child_process';
import { randomBytes } from 'node:crypto';
import type { APIRequestContext } from '@playwright/test';
import { totp } from '../support/totp';

export { totp };

/** Mailpit solo en loopback: vaciarBuzon() hace DELETE y no puede apuntar a otro host. */
function mailpitLocal(crudo: string): string {
  const u = new URL(crudo);
  if (u.protocol !== 'http:' || u.username || u.password || !['127.0.0.1', 'localhost', '[::1]'].includes(u.hostname)) {
    throw new Error(`MAILPIT_URL tiene que ser http en loopback y sin credenciales: ${u.protocol}//${u.hostname}`);
  }
  return u.origin;
}

const MAILPIT = mailpitLocal(process.env.MAILPIT_URL ?? 'http://127.0.0.1:8025');

/** artisan del proyecto, con el mismo entorno que el servidor (APP_ENV incluido). */
export function artisan(args: string[], env: Record<string, string> = {}): string {
  return execFileSync('php', ['../artisan', ...args], {
    encoding: 'utf8',
    env: { ...process.env, ...env },
    timeout: 60_000,
  });
}

export interface Cuenta {
  email: string;
  password: string;
  id: number;
  secretoTotp?: string;
}

/**
 * Roles: `operador_e2e` (acceso al panel por permiso, sin MFA obligatorio), `administrator` (obligado a TOTP o
 * passkey por la Tarea 6 de nucleo-adopta-mfa) y `super_admin`. Correo, rol y secreto viajan por variable de
 * entorno, nunca interpolados en el PHP.
 */
const CREAR_CUENTA =
  "$u = App\\Models\\User::factory()->create(['email' => getenv('E2E_EMAIL'), 'password' => 'password']);" +
  " $rol = getenv('E2E_ROL');" +
  " Spatie\\Permission\\Models\\Permission::findOrCreate('access_panel_admin', 'web');" +
  " $r = Spatie\\Permission\\Models\\Role::findOrCreate($rol, 'web');" +
  " if ($rol !== 'super_admin') { $r->givePermissionTo('access_panel_admin'); }" +
  " $u->assignRole($r);" +
  " $u->forceFill(['email_verified_at' => now()])->save();" +
  " if ((string) getenv('E2E_TOTP') !== '') { $u->saveAppAuthenticationSecret(getenv('E2E_TOTP')); }" +
  " app(Spatie\\Permission\\PermissionRegistrar::class)->forgetCachedPermissions();" +
  " echo 'E2E_ID='.$u->getKey();";

function secretoBase32(): string {
  const alfabeto = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ234567';
  return Array.from(randomBytes(32), (b) => alfabeto[b % 32]).join('');
}

export function crearCuenta(
  prefijo: string,
  opciones: { rol: 'operador_e2e' | 'administrator' | 'super_admin'; conTotp?: boolean },
): Cuenta {
  if ((process.env.APP_ENV ?? '') === 'production') {
    throw new Error('crearCuenta no corre con APP_ENV=production');
  }
  const email = `${prefijo}-${Date.now()}-${Math.floor(Math.random() * 1e6)}@example.test`;
  const secretoTotp = opciones.conTotp ? secretoBase32() : undefined;
  const salida = artisan(['tinker', `--execute=${CREAR_CUENTA}`], {
    E2E_EMAIL: email,
    E2E_ROL: opciones.rol,
    E2E_TOTP: secretoTotp ?? '',
  });
  const id = Number(/E2E_ID=(\d+)/.exec(salida)?.[1] ?? 0);
  if (!id) {
    throw new Error(`No se pudo crear la cuenta de prueba ${email}: ${salida.slice(-400)}`);
  }
  return { email, password: 'password', id, secretoTotp };
}

/** Nombre guardado en la base, para comprobar persistencia sin fiarse de la pantalla. */
export function nombreEnBase(id: number): string {
  const salida = artisan(['tinker', "--execute=echo 'E2E_NOMBRE='.App\\Models\\User::findOrFail((int) getenv('E2E_ID'))->name;"], {
    E2E_ID: String(id),
  });
  return /E2E_NOMBRE=(.*)/.exec(salida)?.[1]?.trim() ?? '';
}

export async function vaciarBuzon(request: APIRequestContext): Promise<void> {
  const r = await request.delete(`${MAILPIT}/api/v1/messages`);
  if (!r.ok()) throw new Error(`Mailpit no responde en ${MAILPIT} (HTTP ${r.status()})`);
}

interface Mensaje { ID: string; Created: string; To: { Address: string }[] }

/** Mensajes a `email` llegados después de `desde` (ms), del más nuevo al más viejo. */
export async function correosA(request: APIRequestContext, email: string, desde: number): Promise<Mensaje[]> {
  const lista = await request.get(`${MAILPIT}/api/v1/search`, { params: { query: `to:"${email}"` } });
  if (!lista.ok()) throw new Error(`Mailpit respondió HTTP ${lista.status()} a la búsqueda`);
  const { messages } = (await lista.json()) as { messages: Mensaje[] };
  return messages
    .filter((m) => Date.parse(m.Created) >= desde - 1_000)
    .filter((m) => m.To.some((t) => t.Address.toLowerCase() === email.toLowerCase()))
    .sort((a, b) => Date.parse(b.Created) - Date.parse(a.Created));
}

/** El código del correo MFA más reciente a `email` desde `desde`: exactamente un número de 6 dígitos en el texto. */
export async function codigoPorCorreo(request: APIRequestContext, email: string, desde: number): Promise<string> {
  for (let intento = 0; intento < 30; intento++) {
    const [nuevo] = await correosA(request, email, desde);
    if (nuevo) {
      const r = await request.get(`${MAILPIT}/api/v1/message/${nuevo.ID}`);
      if (!r.ok()) throw new Error(`Mailpit respondió HTTP ${r.status()} al leer el mensaje`);
      const { Text } = (await r.json()) as { Text: string };
      const codigos = [...new Set(Text.match(/(?<!\d)\d{6}(?!\d)/g) ?? [])];
      if (codigos.length !== 1) throw new Error(`El correo MFA no trae un único código de 6 dígitos (${codigos.length})`);
      return codigos[0];
    }
    await new Promise((res) => setTimeout(res, 1_000));
  }
  throw new Error(`No llegó un código a ${email} en 30 s (¿Mailpit en ${MAILPIT}? ¿QUEUE_CONNECTION=sync?)`);
}

/** Durante `ms`, ningún correo nuevo a `email`. */
export async function sinCorreosDurante(request: APIRequestContext, email: string, desde: number, ms = 5_000): Promise<number> {
  await new Promise((res) => setTimeout(res, ms));
  return (await correosA(request, email, desde)).length;
}

/** El anti-reuso de TOTP gasta el paso usado al registrar: hay que esperar el siguiente. */
export async function esperarVentanaNueva(): Promise<void> {
  await new Promise((r) => setTimeout(r, 30_000 - (Date.now() % 30_000) + 500));
}

export function rescate(email: string): { password: string; codigo: string } {
  const salida = artisan(['panel:codigo-de-rescate', email, '--force']);
  const password = /Contraseña temporal[^\n]*\n\s*\n\s*(\S+)/u.exec(salida)?.[1];
  const codigo = /Código del segundo factor:\s*\n\s*\n\s*(\d{6})/u.exec(salida)?.[1];
  if (!password || !codigo) throw new Error('El comando de rescate no imprimió contraseña y código');
  return { password, codigo };
}
```

- `e2e/tests/mfa/pantalla.ts`: page object. Firmas fijas (el cuerpo se ajusta al marcado real de la 0.3.0):

```ts
import { expect, type Locator, type Page } from '@playwright/test';

export const RUTA_VERIFICAR = /\/mfa\/verificar/;
export const RUTA_METODOS = /\/mfa\/metodos/;
/** Acción de Livewire\VerificarMfa que envía el código por correo (el arquitecto fija el nombre real al sellar). */
export const METODO_REENVIO = 'reenviar';

export function opcionDeCorreo(page: Page): Locator {
  return page.getByRole('radio', { name: /correo/i }).or(page.getByRole('button', { name: /correo|enviar.*código/i }));
}

/** Snapshot firmado del componente de verificación (nombre con «verificar»). */
export async function snapshotDeVerificacion(page: Page): Promise<string> {
  const snapshot = await page.evaluate(() => {
    for (const el of Array.from(document.querySelectorAll('[wire\\:snapshot]'))) {
      const crudo = el.getAttribute('wire:snapshot') ?? '';
      const nombre = (JSON.parse(crudo) as { memo?: { name?: string } }).memo?.name ?? '';
      if (/verificar/i.test(nombre)) return crudo;
    }
    return null;
  });
  if (!snapshot) throw new Error('No hay snapshot del componente de verificación');
  return snapshot;
}

export async function bloquearWebgl(page: Page): Promise<void> {
  await page.route(/three(\.module)?(\.min)?\.js|\/three\//, (r) => r.abort());
}

export async function ingresar(page: Page, email: string, password: string): Promise<void> {
  await page.goto('/admin/login');
  await page.locator('input[id="form.email"]').fill(email);
  await page.locator('input[id="form.password"]').fill(password);
  await page.locator('button[type="submit"]').click();
  await page.waitForURL((u) => !u.pathname.endsWith('/login'));
}

export async function elegirMetodo(page: Page, nombre: RegExp): Promise<void> {
  await page.getByRole('radio', { name: nombre }).check();
}

export async function escribirCodigo(page: Page, codigo: string): Promise<void> {
  const grupo = page.getByRole('group', { name: /código de verificación/i });
  if ((await grupo.count()) > 0) {
    const casillas = grupo.getByRole('textbox');
    for (let i = 0; i < (await casillas.count()); i++) await casillas.nth(i).fill('');
    await casillas.first().click();
    await page.keyboard.type(codigo);
  } else {
    await page.getByLabel(/código/i).first().fill(codigo);
  }
}

/** Envía y espera la respuesta de Livewire, para que el aserto siguiente no lea el estado anterior. */
export async function enviarYEsperar(page: Page): Promise<void> {
  const respuesta = page.waitForResponse((r) => r.request().method() === 'POST' && /\/livewire-[^/]+\/update|\/livewire\/update/.test(r.url()));
  await enviar(page);
  await respuesta;
}

export async function escribirRecuperacion(page: Page, codigo: string): Promise<void> {
  await page.getByLabel(/recuperación/i).fill(codigo);
}

export async function enviar(page: Page): Promise<void> {
  await page.getByRole('button', { name: /verificar|continuar|entrar/i }).click();
}

export function alertas(page: Page): Locator {
  return page.getByRole('alert');
}

export function avisoDeStepUp(page: Page): Locator {
  return page.getByRole('status').filter({ hasText: /otro método|segundo paso|dos pasos|paso/i });
}

export async function esperarPanel(page: Page): Promise<void> {
  await page.waitForURL((u) => u.pathname.startsWith('/admin') && !u.pathname.endsWith('/login'));
  await expect(page).not.toHaveURL(RUTA_VERIFICAR);
}

/** Registra la app autenticadora en /mfa/metodos: devuelve el secreto y los códigos de recuperación. */
export async function registrarTotp(page: Page, calcular: (s: string) => string): Promise<{ secreto: string; recuperacion: string[] }> {
  await page.goto('/mfa/metodos');
  await page.getByRole('button', { name: /autenticador/i }).first().click();
  const texto = await page.locator('body').innerText();
  const secreto = /\b([A-Z2-7]{16,})\b/.exec(texto)?.[1];
  if (!secreto) throw new Error('No se ve la clave del autenticador en texto');
  await page.getByLabel(/código/i).first().fill(calcular(secreto));
  await page.getByRole('button', { name: /confirmar|activar|guardar/i }).click();
  // IIIIII-SSSS-SSSS-SSSS-SSSS en Crockford Base32 (sin I, L, O, U), MFA-W01.
  const formato = /\b[0-9A-HJKMNP-TV-Z]{6}(?:-[0-9A-HJKMNP-TV-Z]{4}){4}\b/g;
  await expect(page.getByText(new RegExp(formato.source)).first()).toBeVisible();
  const recuperacion = (await page.locator('body').innerText()).match(formato) ?? [];
  return { secreto, recuperacion }; // sin deduplicar: el spec comprueba que no haya repetidos
}

export async function csrfDe(page: Page): Promise<string> {
  const meta = page.locator('meta[name="csrf-token"]');
  const script = page.locator('script[data-csrf]');
  const token =
    ((await meta.count()) > 0 ? await meta.first().getAttribute('content') : null) ??
    ((await script.count()) > 0 ? await script.first().getAttribute('data-csrf') : null);
  if (!token) throw new Error('La página no expone el token CSRF');
  return token;
}

export async function uriDeActualizacion(page: Page): Promise<string> {
  const uri = await page.locator('script[data-update-uri]').first().getAttribute('data-update-uri');
  if (!uri) throw new Error('La página no expone data-update-uri de Livewire');
  // El snapshot y el CSRF solo viajan al mismo origen que la página.
  const destino = new URL(uri, page.url());
  if (destino.origin !== new URL(page.url()).origin) {
    throw new Error(`data-update-uri apunta a otro origen: ${destino.origin}`);
  }
  return destino.toString();
}

/** El snapshot firmado del formulario de edición del panel (componente cuyo nombre contiene «edit»). */
export async function snapshotDeEdicion(page: Page): Promise<string> {
  const snapshot = await page.evaluate(() => {
    for (const el of Array.from(document.querySelectorAll('[wire\\:snapshot]'))) {
      const crudo = el.getAttribute('wire:snapshot') ?? '';
      const nombre = (JSON.parse(crudo) as { memo?: { name?: string } }).memo?.name ?? '';
      if (/edit/i.test(nombre)) return crudo;
    }
    return null;
  });
  if (!snapshot) throw new Error('No hay snapshot del formulario de edición en la página');
  return snapshot;
}
```

**Verificación**
- `bash $S/verificar.sh e2e-mfa-nucleo 1 'bash -c "cd e2e && npx tsc --noEmit -p tsconfig.json"'` → salida 0.

## Tarea 2: el spec del flujo MFA

**Archivo**: `e2e/tests/mfa-nucleo.spec.ts` (exacto):

```ts
import { test, expect } from '@playwright/test';
import {
  codigoPorCorreo, crearCuenta, esperarVentanaNueva, nombreEnBase, rescate, sinCorreosDurante, totp, vaciarBuzon,
  type Cuenta,
} from './mfa/soporte';
import {
  alertas, avisoDeStepUp, bloquearWebgl, csrfDe, elegirMetodo, enviar, enviarYEsperar, escribirCodigo, escribirRecuperacion,
  esperarPanel, ingresar, METODO_REENVIO, opcionDeCorreo, registrarTotp, RUTA_METODOS, RUTA_VERIFICAR,
  snapshotDeEdicion, snapshotDeVerificacion, uriDeActualizacion,
} from './mfa/pantalla';

// Necesita MFA_SHOW_CODE=false, MFA_STEP_UP_ENABLED=true, MFA_OFRECER_RESPALDO=false, QUEUE_CONNECTION=sync,
// HEFESTO_ADMIN_VPN_ONLY=false y Mailpit (MAILPIT_URL en loopback). Corre con cwd=e2e (artisan es ../artisan).
test.describe.configure({ mode: 'serial' });

let conTotp: Cuenta | undefined;
let secretoTotp = '';
let recuperacion: string[] = [];

test.beforeEach(async ({ page, request }) => {
  await bloquearWebgl(page);
  await vaciarBuzon(request);
});

test('una URL del panel sin el segundo factor manda a la verificación', async ({ page }) => {
  const cuenta = crearCuenta('sin-marca', { rol: 'operador_e2e' });
  await ingresar(page, cuenta.email, cuenta.password);
  await page.goto('/admin/usuarios');
  await expect(page).toHaveURL(RUTA_VERIFICAR);
});

test('desafío por correo: el código llega por Mailpit al destinatario, no está en la página y abre el panel', async ({ page, request }) => {
  const cuenta = crearCuenta('correo', { rol: 'operador_e2e' });
  const desde = Date.now();
  await ingresar(page, cuenta.email, cuenta.password);
  await expect(page).toHaveURL(RUTA_VERIFICAR);
  await expect(page.getByRole('group', { name: /código de verificación/i }).or(page.getByLabel(/código/i)).first()).toBeVisible();
  const codigo = await codigoPorCorreo(request, cuenta.email, desde);
  expect(await page.content()).not.toContain(codigo);
  await escribirCodigo(page, codigo);
  await enviar(page);
  await esperarPanel(page);
});

test('código erróneo hasta el tope: el freno se ve y el código queda anulado', async ({ page, request }) => {
  test.setTimeout(120_000);
  const cuenta = crearCuenta('tope', { rol: 'operador_e2e' });
  const desde = Date.now();
  await ingresar(page, cuenta.email, cuenta.password);
  const codigo = await codigoPorCorreo(request, cuenta.email, desde);
  const malo = codigo === '000000' ? '111111' : '000000';
  for (let i = 0; i < 6; i++) {
    await escribirCodigo(page, malo);
    await enviarYEsperar(page);
    await expect(alertas(page).first()).toBeVisible();
  }
  await expect(alertas(page).filter({ hasText: /demasiados intentos|espera|anul|pide otro/i }).first()).toBeVisible();
  // Pasado el freno por minuto, lo que tiene que rechazar el código correcto es la anulación tras 5 fallos.
  await page.waitForTimeout(61_000);
  await escribirCodigo(page, codigo);
  await enviar(page);
  await expect(page).toHaveURL(RUTA_VERIFICAR);
  await expect(alertas(page).filter({ hasText: /anul|pide otro/i }).first()).toBeVisible();
});

test('un administrador existente sin factor fuerte entra y cae en el enrolamiento hasta registrar TOTP', async ({ page, request }) => {
  test.setTimeout(120_000);
  const admin = crearCuenta('admin-existente', { rol: 'administrator' });
  const desde = Date.now();
  await ingresar(page, admin.email, admin.password);
  await expect(page).toHaveURL(RUTA_VERIFICAR);
  await escribirCodigo(page, await codigoPorCorreo(request, admin.email, desde));
  await enviar(page);

  // Obligado: no llega al panel, cae en /mfa/metodos, y volver al panel lo devuelve ahí.
  await expect(page).toHaveURL(RUTA_METODOS);
  await page.goto('/admin');
  await expect(page).toHaveURL(RUTA_METODOS);

  const alta = await registrarTotp(page, (s) => totp(s));
  recuperacion = alta.recuperacion;
  secretoTotp = alta.secreto;
  expect(recuperacion.length).toBeGreaterThanOrEqual(8);
  expect(new Set(recuperacion).size).toBe(recuperacion.length);

  await page.goto('/admin');
  await esperarPanel(page);
  conTotp = admin;
});

test('con TOTP el correo deja de ser factor: no se ofrece, el POST directo se rechaza y no llega ningún correo', async ({ page, request }) => {
  test.setTimeout(120_000);
  expect(conTotp, 'depende del caso anterior (enrolamiento obligatorio)').toBeTruthy();
  const cuenta = conTotp as Cuenta;
  await page.context().clearCookies();
  await vaciarBuzon(request);
  const desde = Date.now();
  await ingresar(page, cuenta.email, cuenta.password);
  await expect(page).toHaveURL(RUTA_VERIFICAR);

  await expect(opcionDeCorreo(page)).toHaveCount(0);
  expect(await sinCorreosDurante(request, cuenta.email, desde)).toBe(0);

  // Petición directa: pasar el método a correo y pedir el envío, saltándose la pantalla.
  const uri = await uriDeActualizacion(page);
  const token = await csrfDe(page);
  const directo = await page.request.post(uri, {
    headers: { 'X-Livewire': '1', 'X-CSRF-TOKEN': token, 'Content-Type': 'application/json' },
    data: {
      _token: token,
      components: [{
        snapshot: await snapshotDeVerificacion(page),
        updates: { metodo: 'email' },
        calls: [{ path: '', method: METODO_REENVIO, params: [] }],
      }],
    },
    maxRedirects: 0,
  });
  // Rechazo: un 4xx, o un 200 cuyo snapshot nuevo no quedó en correo. Lo que decide es que no salga ningún correo.
  if (directo.status() === 200) {
    const { components } = (await directo.json()) as { components: { snapshot: string }[] };
    const datos = (JSON.parse(components[0].snapshot) as { data: Record<string, unknown> }).data;
    expect(datos.metodo).not.toBe('email');
  } else {
    expect(directo.status()).toBeGreaterThanOrEqual(400);
  }
  expect(await sinCorreosDurante(request, cuenta.email, desde)).toBe(0);

  // Y con el TOTP entra.
  await page.reload();
  await elegirMetodo(page, /autenticador/i);
  await esperarVentanaNueva();
  await escribirCodigo(page, totp(secretoTotp));
  await enviar(page);
  await esperarPanel(page);
  expect(await sinCorreosDurante(request, cuenta.email, desde, 1_000)).toBe(0);
});

test('código de recuperación: sirve una sola vez y nunca abre la puerta al correo', async ({ page, request }) => {
  test.setTimeout(120_000);
  expect(conTotp && recuperacion.length > 0, 'depende del enrolamiento obligatorio').toBeTruthy();
  const cuenta = conTotp as Cuenta;
  await page.context().clearCookies();
  const desde = Date.now();
  await ingresar(page, cuenta.email, cuenta.password);
  await elegirMetodo(page, /recuperación/i);
  await escribirRecuperacion(page, recuperacion[0]);
  await enviarYEsperar(page);
  // Aceptado = llega al panel, o queda en verificación con el aviso de segundo paso y sin alerta de error.
  // Un rechazo (alerta) falla aquí: el TOTP de abajo no puede tapar un código de recuperación inválido.
  if (RUTA_VERIFICAR.test(new URL(page.url()).pathname)) {
    await expect(alertas(page)).toHaveCount(0);
    await expect(avisoDeStepUp(page).first()).toBeVisible();
    await elegirMetodo(page, /autenticador/i);
    await esperarVentanaNueva();
    await escribirCodigo(page, totp(secretoTotp));
    await enviar(page);
  }
  await esperarPanel(page);

  await page.context().clearCookies();
  await ingresar(page, cuenta.email, cuenta.password);
  await elegirMetodo(page, /recuperación/i);
  await escribirRecuperacion(page, recuperacion[0]);
  await enviar(page);
  await expect(alertas(page).first()).toBeVisible();
  await expect(page).toHaveURL(RUTA_VERIFICAR);
  expect(await sinCorreosDurante(request, cuenta.email, desde, 1_000)).toBe(0);
});

test('código de rescate por consola: rota la contraseña y entra una vez', async ({ page }) => {
  const cuenta = crearCuenta('rescate', { rol: 'operador_e2e' });
  const { password, codigo } = rescate(cuenta.email);

  await page.goto('/admin/login');
  await page.locator('input[id="form.email"]').fill(cuenta.email);
  await page.locator('input[id="form.password"]').fill(cuenta.password);
  await page.locator('button[type="submit"]').click();
  await expect(page).toHaveURL(/\/admin\/login/);

  await ingresar(page, cuenta.email, password);
  await escribirCodigo(page, codigo);
  await enviar(page);
  await esperarPanel(page);

  // Un solo uso: en una sesión nueva el mismo código de rescate ya no abre el panel.
  await page.context().clearCookies();
  await ingresar(page, cuenta.email, password);
  await escribirCodigo(page, codigo);
  await enviar(page);
  await expect(page).toHaveURL(RUTA_VERIFICAR);
});

test('POST a la actualización de Livewire sin la marca no ejecuta la acción', async ({ browser, baseURL }) => {
  test.setTimeout(120_000);
  const victima = crearCuenta('victima', { rol: 'operador_e2e' });
  // super_admin con TOTP: puede editar usuarios y no lo frena el enrolamiento obligatorio.
  const operador = crearCuenta('operador', { rol: 'super_admin', conTotp: true });
  const atacante = crearCuenta('atacante', { rol: 'operador_e2e' });
  const nombreOriginal = nombreEnBase(victima.id);

  // Un contexto creado a mano no hereda baseURL ni las opciones del proyecto.
  const verificado = await browser.newContext({ baseURL, reducedMotion: 'reduce' });
  const sinMarca = await browser.newContext({ baseURL, reducedMotion: 'reduce' });
  try {
    const a = await verificado.newPage();
    await bloquearWebgl(a);
    await ingresar(a, operador.email, operador.password);
    await elegirMetodo(a, /autenticador/i);
    await escribirCodigo(a, totp(operador.secretoTotp as string));
    await enviar(a);
    await esperarPanel(a);
    await a.goto(`/admin/usuarios/${victima.id}/edit`);
    const snapshot = await snapshotDeEdicion(a);
    const uri = await uriDeActualizacion(a);

    const b = await sinMarca.newPage();
    await bloquearWebgl(b);
    await ingresar(b, atacante.email, atacante.password);
    await expect(b).toHaveURL(RUTA_VERIFICAR);

    const cuerpo = (token: string) => ({
      _token: token,
      components: [{ snapshot, updates: { 'data.name': 'E2E-HACKEADO' }, calls: [{ path: '', method: 'save', params: [] }] }],
    });

    const tokenB = await csrfDe(b);
    const ataque = await b.request.post(uri, {
      headers: { 'X-Livewire': '1', 'X-CSRF-TOKEN': tokenB, 'Content-Type': 'application/json' },
      data: cuerpo(tokenB),
      maxRedirects: 0,
    });
    // Solo vale el 302 del segundo factor: un 403 de otro middleware sería un verde por el motivo equivocado.
    expect(ataque.status()).toBe(302);
    expect(ataque.headers()['location'] ?? '').toMatch(RUTA_VERIFICAR);
    expect(nombreEnBase(victima.id)).toBe(nombreOriginal);

    // Contraprueba: la misma petición desde la sesión verificada sí guarda (en la base, no solo en pantalla).
    const tokenA = await csrfDe(a);
    const legitima = await a.request.post(uri, {
      headers: { 'X-Livewire': '1', 'X-CSRF-TOKEN': tokenA, 'Content-Type': 'application/json' },
      data: cuerpo(tokenA),
      maxRedirects: 0,
    });
    expect(legitima.status()).toBe(200);
    expect(nombreEnBase(victima.id)).toBe('E2E-HACKEADO');
  } finally {
    await verificado.close();
    await sinMarca.close();
  }
});
```

**Verificación**
- `bash $S/verificar.sh e2e-mfa-nucleo 2 'bash -c "cd e2e && npx tsc --noEmit -p tsconfig.json"'` → salida 0.
- `bash $S/verificar.sh e2e-mfa-nucleo 2 'bash -c "cd e2e && npx playwright test --list --project=mfa | grep -c mfa-nucleo"'`
  → 8; y `--project=chromium` no los lista.
- El verde real lo da la Tarea 3 (necesita base y Mailpit).

**Criterios**: los 8 casos existen con estos asertos; ningún `test.only`, `test.fixme` ni `test.skip`; el único `waitForTimeout` es el de 61 s del
caso del tope (salir del freno por minuto).

## Tarea 3: corrida local del E2E (la hace el arquitecto)

**Archivo del constructor**: `.gitignore` agrega `.env.e2emfa` (hoy ignora `.env`, `.env.backup` y `.env.production`,
no `.env.*`). Nada más: el runner usa docker y por eso **no** vive en el repo ni lo corre el constructor.

**Runner del arquitecto** (fuera del repo, en `/home/cesar/ai-worktrees/.runners/`; `set -euo pipefail` y `trap` en `EXIT`):
- `docker run --rm -d` de MariaDB 11 y de `axllent/mailpit` (tag fijo que exista) en `127.0.0.1` y puertos libres;
  contraseña de la base generada en el script (`openssl rand -hex 24`), nunca impresa ni escrita en el repo.
- `.env.e2emfa` (modo 600, comprobado con `git check-ignore -q`) desde `.env.example` con `APP_KEY` nueva,
  `APP_URL=$BASE_URL`, `DB_*` de esa base, `MAIL_MAILER=smtp`, `MAIL_HOST=127.0.0.1`, `MAIL_PORT=<smtp de Mailpit>`,
  `QUEUE_CONNECTION=sync`, `CACHE_STORE=file`, `SESSION_DRIVER=file`, `HEFESTO_ADMIN_VPN_ONLY=false`,
  `SEGURIDAD_FILTRACIONES=apagado`, `SEGURIDAD_LIMITAR_INTENTOS=false`, `MFA_ENABLED=${E2E_MFA_ENABLED:-true}`,
  `MFA_SHOW_CODE=false`, `MFA_STEP_UP_ENABLED=true`, `MFA_OFRECER_RESPALDO=false`.
- Comprueba `vendor/`, `public/build/manifest.json` y `e2e/node_modules` antes de arrancar.
- `php artisan migrate --seed --force --env=e2emfa`; `cd e2e` y `APP_ENV=e2emfa BASE_URL=… MAILPIT_URL=… npx playwright
  test --project=mfa --reporter=line`; después una segunda pasada del proyecto `setup` con **el mismo**
  `.env.e2emfa` y `APP_ENV=e2emfa` (misma base, misma `APP_KEY`), para ejercitar el `auth.setup.ts` de
  `nucleo-adopta-mfa` (que con su Tarea 6 ya entra con TOTP vía `E2E_ADMIN_TOTP`): `RolesSeeder` solo siembra
  `admin@example.com` en `local`/`testing`, así que el runner la **crea** en la base desechable (`super_admin`,
  contraseña `password`, `email_verified_at` puesto) con `php artisan tinker --env=e2emfa`, genera `E2E_ADMIN_TOTP` (base32 al vuelo, nunca
  impreso), se lo registra con `saveAppAuthenticationSecret(getenv("E2E_ADMIN_TOTP"))` y comprueba que la cuenta
  existe antes de seguir.
- `trap`: detiene los contenedores y borra `.env.e2emfa` pase lo que pase.

**Verificación** (el arquitecto, con su runner en `/home/cesar/ai-worktrees/.runners/e2e-mfa-local.sh`, fuera de todo repo)
- `bash $S/verificar.sh e2e-mfa-nucleo 3 '~/bin/carga-segura e2e-mfa -- bash /home/cesar/ai-worktrees/.runners/e2e-mfa-local.sh'` →
  `8 passed` en `mfa` y `1 passed` en `setup` (el runner falla si el total de `mfa` no es 8).
- Rojo de control: `bash $S/verificar.sh e2e-mfa-nucleo 3 --rojo '~/bin/carga-segura e2e-mfa-rojo -- env E2E_MFA_ENABLED=false bash /home/cesar/ai-worktrees/.runners/e2e-mfa-local.sh'`.
- `bash $S/verificar.sh e2e-mfa-nucleo 3 'git check-ignore -q .env.e2emfa'` → salida 0.

## Tarea 4: workflow nocturno en el Xeon

**Archivos**: `.github/workflows/e2e-noche.yml`, `tests/Feature/Mfa/E2eMfaNocheTest.php`.

**Contrato del workflow**
- `concurrency: { group: e2e-mfa-noche, cancel-in-progress: false }`.
- `on`: `schedule` (`cron: '0 6 * * 1-5'`, 06:00 UTC: 03:00 de Chile en verano y 02:00 en invierno; se acepta el
  corrimiento) y `workflow_dispatch`. GitHub dispara `schedule` solo desde la rama predeterminada, que en
  `hefesto-scaffold` es `main` (`gh api repos/buguenocesar92/hefesto-scaffold --jq .default_branch`, 1-dic): el job
  corre solo ahí, `if: github.ref == 'refs/heads/main' && vars.RUNNER_CI == 'xeon'`, y el checkout no recibe otra
  `ref`. El E2E nocturno empieza a correr cuando el release lleve este workflow a `main`. **Sin** `pull_request` ni
  `pull_request_target`. `permissions: contents: read`. `concurrency` por workflow, sin cancelar en curso.
- Job `e2e-mfa` con `if: vars.RUNNER_CI == 'xeon'` y `runs-on: [self-hosted, xeon-ci]` (spec §5: 0 minutos de
  GitHub; sin Xeon no corre), `timeout-minutes: 30`. Servicios `mariadb` y `redis` copiados de `ci.yml` (con su bloque
  `env` de `ci.yml:266-284`) y `mailpit` (`axllent/mailpit:vX.Y.Z`, puertos 1025 y 8025).
- Pasos copiados de `ci.yml` (mismos SHA de acciones): checkout, setup-php, caché e instalación de Composer con
  `COMPOSER_GH_TOKEN` y el control de que el token no quede en `vendor`, `cp .env.example .env` y `sed` para
  `MFA_SHOW_CODE=false`, `MFA_STEP_UP_ENABLED=true`, `MFA_OFRECER_RESPALDO=false`, `MAIL_MAILER=smtp`,
  `MAIL_HOST=127.0.0.1`, `MAIL_PORT=1025`, `QUEUE_CONNECTION=sync`, `CACHE_STORE=file`, `HEFESTO_ADMIN_VPN_ONLY=false`,
  `APP_ENV=testing`, `APP_URL=http://localhost:8001`, `SEGURIDAD_FILTRACIONES=apagado`; `key:generate`, Node 24, `npm ci`, `npm run build`, `migrate --force --seed`,
  `npm ci` en `e2e/`, `npx playwright install --with-deps chromium`,
  `npx playwright test --project=mfa --reporter=line,html` con `working-directory: e2e` y
  `MAILPIT_URL=http://127.0.0.1:8025` (antes, `npm run typecheck` y el `rm` de las fuentes apt de Chrome como en
  `ci.yml:383-397`), y subir
  `e2e/playwright-report` solo si falla, con `retention-days: 3` (el proyecto `mfa` no graba trazas, capturas ni
  video: el reporte no lleva cookies ni códigos).

**Test de aceptación**: `tests/Feature/Mfa/E2eMfaNocheTest.php`

```php
<?php

use Symfony\Component\Yaml\Yaml;

it('el E2E de MFA corre de noche, nunca en un PR, con Mailpit y sin código en pantalla', function () {
    $ruta = base_path('.github/workflows/e2e-noche.yml');
    $flujo = Yaml::parseFile($ruta);
    $texto = (string) file_get_contents($ruta);
    $disparadores = $flujo['on'] ?? $flujo[true] ?? [];

    expect($disparadores)->toHaveKey('schedule')
        ->toHaveKey('workflow_dispatch')
        ->not->toHaveKey('pull_request')
        ->not->toHaveKey('pull_request_target')
        ->and($flujo['permissions'])->toBe(['contents' => 'read']);

    $trabajo = $flujo['jobs']['e2e-mfa'];

    expect($disparadores['schedule'][0]['cron'] ?? null)->toBe('0 6 * * 1-5')
        ->and($flujo['concurrency'] ?? null)->not->toBeNull()
        ->and($trabajo['timeout-minutes'] ?? null)->toBe(30)
        ->and($trabajo['if'] ?? '')->toContain("github.ref == 'refs/heads/main'");

    // Lo que de verdad ejecutan los pasos (run y env), no comentarios ni texto suelto.
    $ejecutado = collect($trabajo['steps'])
        ->map(fn (array $paso): string => (string) ($paso['run'] ?? '').' '.json_encode($paso['env'] ?? []))
        ->implode("\n");

    // El paso que corre Playwright: proyecto mfa, en e2e/ y con Mailpit local.
    $playwright = collect($trabajo['steps'])->filter(fn (array $p): bool => str_contains((string) ($p['run'] ?? ''), 'playwright test'))->values();
    expect($playwright)->toHaveCount(1)
        ->and((string) $playwright[0]['run'])->toContain('--project=mfa')
        ->and($playwright[0]['working-directory'] ?? null)->toBe('e2e')
        ->and((string) ($playwright[0]['env']['MAILPIT_URL'] ?? ''))->toBe('http://127.0.0.1:8025');

    // El paso que prepara el entorno fija los valores del MFA.
    $entorno = collect($trabajo['steps'])->filter(fn (array $p): bool => str_contains((string) ($p['run'] ?? ''), 'MFA_SHOW_CODE=false'))->values();
    expect($entorno)->toHaveCount(1)
        ->and((string) $entorno[0]['run'])->toContain('MFA_STEP_UP_ENABLED=true')->toContain('MFA_OFRECER_RESPALDO=false');

    // Acciones externas fijadas por SHA, como en ci.yml.
    foreach ($trabajo['steps'] as $paso) {
        if (isset($paso['uses']) && ! str_starts_with((string) $paso['uses'], './')) {
            expect((string) $paso['uses'])->toMatch('/@[0-9a-f]{40}$/');
        }
    }

    $checkouts = array_values(array_filter($trabajo['steps'], fn (array $paso): bool => str_starts_with((string) ($paso['uses'] ?? ''), 'actions/checkout')));
    expect($checkouts)->toHaveCount(1)
        ->and($checkouts[0]['with']['ref'] ?? null)->toBeNull()
        ->and($flujo['concurrency']['group'] ?? '')->not->toBe('')
        ->and($flujo['concurrency']['cancel-in-progress'] ?? null)->toBeFalse();

    // El proyecto `mfa` no graba nada que pueda llevar cookies o códigos.
    $config = (string) file_get_contents(base_path('e2e/playwright.config.ts'));
    $bloqueMfa = substr($config, (int) strpos($config, "name: 'mfa'"));
    foreach (['trace', 'screenshot', 'video'] as $opcion) {
        expect($bloqueMfa)->toMatch("/{$opcion}:\\s*'off'/");
    }

    $spec = (string) file_get_contents(base_path('e2e/tests/mfa-nucleo.spec.ts'));
    expect($spec)->not->toMatch('/\btest\.(skip|only|fixme)\b/');

    expect($trabajo['if'] ?? '')->toContain("vars.RUNNER_CI == 'xeon'")
        ->and($trabajo['runs-on'])->toBe(['self-hosted', 'xeon-ci'])
        ->and($ejecutado)->toContain('grep -rqF -- "$COMPOSER_GH_TOKEN" vendor')
        ->and($ejecutado)->toContain('HEFESTO_ADMIN_VPN_ONLY=false')
        ->and($ejecutado)->toContain('CACHE_STORE=file')
        ->and($texto)->toMatch('/retention-days:\s*[1-7]\b/')
        ->and(array_keys($trabajo['services']))->toContain('mailpit', 'mariadb', 'redis')
        ->and($trabajo['services']['mailpit']['image'])->toMatch('/^axllent\/mailpit:v\d+\.\d+(\.\d+)?$/')
        ->and($ejecutado)->toContain('MFA_SHOW_CODE=false')
        ->and($ejecutado)->toContain('MFA_STEP_UP_ENABLED=true')
        ->and($ejecutado)->toContain('MFA_OFRECER_RESPALDO=false')
        ->and($ejecutado)->toContain('--project=mfa')
        ->and($ejecutado)->not->toContain('--trace')
        ->and($texto)->not->toContain('MFA_SHOW_CODE=true');
});

it('el proyecto mfa de Playwright va headless, sin WebGL y con movimiento reducido', function () {
    $config = (string) file_get_contents(base_path('e2e/playwright.config.ts'));
    $spec = (string) file_get_contents(base_path('e2e/tests/mfa-nucleo.spec.ts'));
    $pantalla = (string) file_get_contents(base_path('e2e/tests/mfa/pantalla.ts'));

    expect($config)->toContain("name: 'mfa'")
        ->and($config)->toContain("contextOptions: { reducedMotion: 'reduce' }")
        ->and($config)->toContain('retries: 0')
        ->and($config)->toContain('--disable-webgl')
        ->and($config)->toContain('headless: true')
        ->and($pantalla)->toMatch('/page\.route\(.*three/')
        ->and($spec)->toContain('bloquearWebgl(page)')
        ->and($spec)->not->toMatch('/test\.(only|fixme)\(/');
});
```

**Verificación**
- `bash $S/verificar.sh e2e-mfa-nucleo 4 --rojo 'bash -o pipefail -c "~/bin/carga-segura e2e-mfa-t4 -- tools/dev/test-aislado.sh e2emfa tests/Feature/Mfa/E2eMfaNocheTest.php 2>&1 | tail -n 40"'`
- `bash $S/verificar.sh e2e-mfa-nucleo 4 'bash -o pipefail -c "~/bin/carga-segura e2e-mfa-t4 -- tools/dev/test-aislado.sh e2emfa tests/Feature/Mfa/E2eMfaNocheTest.php 2>&1 | tail -n 40"'` → `Tests: 2 passed`.
- `bash $S/verificar.sh e2e-mfa-nucleo 4 'actionlint .github/workflows/e2e-noche.yml'` → salida 0 (si `actionlint` no
  está instalado, registrar `command -v actionlint` en rojo y validar con `python3 -c "import yaml,sys; yaml.safe_load(open(sys.argv[1]))" .github/workflows/e2e-noche.yml`).

## Tarea final

Con `bash $S/verificar.sh e2e-mfa-nucleo final '<cmd>'`, todos salida 0:
- `bash -o pipefail -c "~/bin/carga-segura e2e-mfa-suite -- tools/dev/test-aislado.sh e2emfa 2>&1 | tail -n 40"` (del arquitecto)
- `~/bin/carga-segura e2e-mfa-stan -- php -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G`
- `bash -c "cd e2e && npx tsc --noEmit -p tsconfig.json"`
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`

## Antes de cada `revisar` (lo hace el arquitecto)

`grep -nE 'docker|inspect|_PASSWORD'` sobre el diff (sin `.superpowers/`), los logs del constructor y `verificacion.txt`. En lo que tocó el
constructor no puede aparecer ninguna (el runner con docker vive fuera del repo; el workflow usa `services`, no la CLI
de docker). Si aparece, no se revisa y se reporta al coordinador.

## Fuera de alcance

- Step-up en el ingreso con correo como segundo canal para una cuenta con TOTP (la decisión de César lo elimina). El
  step-up con dos factores fuertes (TOTP + passkey) necesita el autenticador virtual de passkey: queda para después.

- Passkey con autenticador virtual (CDP `WebAuthn.addVirtualAuthenticator`): necesita fijar `webauthn.rp_id` y
  orígenes para `localhost` en el E2E; va en una vuelta aparte cuando `mfa-ui-metodos` cierre las pantallas.
- Telegram y WhatsApp (apagados por omisión; sin cuentas de prueba).
- La ventana de antigüedad del step-up por acción (0.3.1) y `stepup-ventana-y-perfil`.
- Correr este E2E por PR o en GitHub hospedado; tocar `ci.yml`.
- Cambiar el paquete o las pantallas del paquete.
- Push, PR y activación del workflow (los hace el arquitecto).

PLAN_LISTO
