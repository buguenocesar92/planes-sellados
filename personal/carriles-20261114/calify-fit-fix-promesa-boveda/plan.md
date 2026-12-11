# Plan sellado — Carril único `fix-promesa-boveda`: avisos de privacidad veraces, restauración de la copia cifrada y KDF a 600 000

- **Repo:** `calify-fit` (Hefesto / KraftDo SpA, cuenta `buguenocesar92`). Nada municipal. PWA Astro 7 + React 19 + TypeScript; guarda datos de salud (incluida salud mental y fotos corporales): **zona sensible, Ley 21.719**. La aprobación queda provisional hasta `confirmar`.
- **Worktree:** `/tmp/ai-worktrees/calify-fit-claude-fix-promesa-boveda` · **Rama:** `bugfix/claude-promesa-boveda` · **Base:** el `main` **local** (`5fa4c6d`), que va 19 commits por delante de `origin/main` (`3500ac3`). No se usa `origin/main`. El checkout principal (`~/Dev/personal/calify-fit`) tiene archivos sin commitear de otra sesión: **no se toca**.
- **Constructor:** Claude sin interfaz (Sonnet). **Revisión:** otra casa primero: `ARQUITECTO_CADENA=codex,claude`.
- **Slug:** `fix-promesa-boveda`. `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- **Sin Rust ni Wasm.** Todo es Web Crypto del navegador, que ya usa el repo. Ninguna dependencia nueva.

## Diagnóstico

Hechos verificados leyendo y ejecutando el código del worktree el 2026-11-14 (el informe `03-calify-fit.md` era del 13-nov; donde difiere, manda esto).

1. **El término «zero-knowledge» no está en este repo.** `grep -rniE "zero[- ]?knowledge|conocimiento cero|extremo a extremo|end[- ]to[- ]end|e2ee|ni nosotros"` sobre `src/`, `public/`, `README.md` y `docs/FUNCIONALIDADES.md` da **0 coincidencias**, y `git log -S"zero-knowledge" -i --all` tampoco encuentra nada en el historial. Las únicas coincidencias del worktree son de arquitectura de despliegue, no de cifrado: `docs/HANDOFF-MAESTRO-ECOSISTEMA.md:547,549` («de extremo a extremo», «Zero-Exposure») y `docs/ARQUITECTURA-CLOUDFLARE-COOLIFY.md:255` («End-to-End»). El término sí aparece en el otro repo, `calify-fit-api` (su `CLAUDE.md`, `docs/ARQUITECTURA-HEADLESS-ASTRO-CLI-ANYTHING.md` y dos tests), que está **fuera de alcance**.
2. **La promesa que sí existe es por omisión.** En modo `live` el cliente envía los registros en claro por HTTPS, pero la interfaz dice lo mismo que en demo:
   - `src/components/views/Mind.tsx:16` «Tu diario se guarda cifrado en este dispositivo.» — y `src/context/AppContext.tsx:114` llama `api.saveJournal(item)` con el registro completo (`src/services/api.ts:174-177`).
   - `src/components/views/Mind.tsx:20` «Este registro es solo tuyo» — y `AppContext.tsx:122` llama `api.triggerPanic(event.trigger,durationSeconds)` (`api.ts:155-161`).
   - `src/components/views/Nutrition.tsx:20` «Tu pauta se guarda cifrada en este dispositivo.» — y `AppContext.tsx:123` llama `api.saveNutritionPlan(p)` (`api.ts:184-187`).
   - `src/components/views/Today.tsx:23` «Fotografía o describe tu comida…» sin aviso — y `Today.tsx:15` llama `api.analyzeMeal(desc,photo…)`, que en live sube descripción **y foto** (`api.ts:147-153`).
   - `src/components/Onboarding.tsx:10` «Un lugar privado…» y «Modo demo local · Los datos aún no están sincronizados ni protegidos por un backend.», que se muestra también en modo live.
   - `src/components/views/Goals.tsx:36` «En modo demo los datos están solo en este dispositivo.» sin decir qué pasa en el otro modo, justo donde se elige el modo.
   - `src/components/LockScreen.tsx:27,31` («La clave nunca sale de aquí», «no se transmite») son ciertas —la clave no viaja—, pero en live los datos sí.
   - `src/components/views/Nutrition.tsx:24` «No se envían al servidor en el modo demo» sugiere que en live sí; el álbum no usa la red en ningún modo (`src/services/photoVault.ts` no tiene `fetch`).
   - También viajan en live: peso (`AppContext.tsx:111` → `api.ts:169-172`), hábitos (`AppContext.tsx:126` → `api.ts:192-195`), pasos y caminatas (`AppContext.tsx:108,110` → `api.ts:139-145`). **No viajan:** el perfil (no hay endpoint en `api.ts`) ni las fotos del álbum.
   - `docs/FUNCIONALIDADES.md:251-258` tiene una columna «Modo live (servidor)» que dice «Cifrado» sin aclarar que el servidor recibe el dato legible y lo cifra con su propia clave.
3. **KDF del espacio:** `src/services/secureStore.ts:5` `SECURE_ITERATIONS = 310_000`. Los parámetros **ya se guardan**: en IndexedDB (`KdfMeta`, `:37`, escrito en `:87`) y en la cabecera de la copia (`:160`); el desbloqueo usa los guardados (`:92`). Por eso subir la constante no rompe nada, pero tampoco mejora un espacio existente: solo `changePassphrase` (`:190,:199`) lo re-cifra. **Cifra de OWASP comprobada hoy** en la fuente oficial (`https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html`, sección PBKDF2): «PBKDF2-HMAC-SHA256: 600,000 iterations».
4. **KDF del álbum:** `src/services/photoVault.ts:18` usa `iterations:310000` **fijo en el código**, con la sal en `localStorage` (`:14-15`) y sin guardar el parámetro. Subir el número sin más dejaría todo álbum existente sin abrir. `eraseAll` (`:25`) solo borra la sal.
5. **La copia cifrada se exporta y no se puede restaurar.** `secureStore.ts:153-163` exporta `calify-fit-encrypted-v1` (cabecera KDF + registros `{key, iv, data}` en base64); `grep -rn importEncrypted src tests e2e` da 0. La usa `src/components/views/Goals.tsx:21` y el bloque de interfaz es `Goals.tsx:37`. El formato v1 no trae registro de verificación (no distingue contraseña incorrecta de archivo dañado) ni autentica el conjunto (se puede quitar un registro sin que se note).
6. Cada registro va ligado a su clave con `additionalData` (`secureStore.ts:112`, descifrado en `:226`); el registro de verificación usa el texto `calify-secure-v1` con AAD `check` (`:11`, `:232-236`). `writeAll` (`:289-305`) es una sola transacción.
7. `exportPlain` hace `data[record.key] = …` sobre un objeto literal (`secureStore.ts:172`): una clave `__proto__` importada cambiaría el prototipo de ese objeto. Las claves que se importan tienen que validarse.
8. **Tests y documentos que fijan el comportamiento viejo** (este plan autoriza cambiarlos, y solo esas líneas): `tests/secure-store.test.ts:22` (310 000), `:54` (formato v1), `:55` (310 000); `e2e/cifrado.e2e.ts:71` (formato v1), `:72` (310000); `README.md:45`; `docs/FUNCIONALIDADES.md:131,151,169,263-264,304`; `docs/HANDOFF.md:23`.
9. `src/styles/global.css:64` (`.password-form label{…flex-direction:column}`) pesa más que `.check-row`: una casilla dentro de `.password-form` quedaría apilada. Hace falta una regla propia (Tarea 4).
10. **Entorno, comprobado hoy en el worktree:**
    - El `node` del PATH es 22.23.2 y Astro 7 lo rechaza (`npm run check` → «Node.js v22.23.2 is not supported by Astro!», exit 1). Hay Node 24.22.0 en `~/.nvm/versions/node/v24.22.0/bin`: **todo comando de este plan antepone ese directorio al PATH**. El CI (`.github/workflows/ci.yml:12`) usa Node 24.
    - El worktree nace sin `node_modules` ni `.astro/`. `npm ci --no-audit --no-fund` instala 446 paquetes en ~10 s. **`npx tsc --noEmit` suelto falla** en un worktree recién creado (falta `.astro/types.d.ts`); `npm run check` lo genera: se usa siempre `npm run check`.
    - `package.json:6-15` no tiene script de lint: la verificación es `test`, `check`, `build` y `test:e2e`.
    - Base, con Node 24: `npm test` → **105 passed (16 archivos)**; `npm run check` → 0 errors, 0 warnings, 1 hint; `npm run build` → «Precaché preparado con 25 recursos»; `npm run test:e2e` → **27 passed (2,8 min)**; `red-team-fuzzer .` → exit 0, 0 ALTO; `universal-pattern-detector --with-semgrep .` → exit 0.
    - `git fetch origin --prune` falla («Repository not found», el remoto es HTTPS). No afecta: la base es el `main` local.
11. **Los tests de este plan se ejecutaron hoy** contra un prototipo fuera del repo (copia del worktree en el scratchpad, borrable): con todo el plan aplicado, `npm test` → **152 passed (21 archivos)**, `npm run check` → 0 errors, `npm run test:e2e` → **32 passed (3,2 min)** (incluye el recorrido de accesibilidad con el formulario nuevo). Con solo la Tarea 1 aplicada: 111 passed. Cada «rojo» se corrió contra la base y falla por el motivo que se indica en su tarea.
12. La copia v1 de `tests/secure-import.test.ts` es un respaldo **real** generado con el código de la base (310 000 iteraciones) por `.superpowers/minimax/fix-promesa-boveda/gen-fixture-v1.mjs`, que además la descifra con una implementación independiente (WebCrypto directo). No se calcula de memoria ni se edita.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son dos formatos de copia (v1 y v2) leídos por una función de validación con una rama, un método nuevo en una clase que ya existe y textos; no hay tres casos concretos ni una familia de algoritmos intercambiables. Un Strategy por versión de formato sería anticipación: una v3 será otra rama cuando exista.

## Decisiones de diseño

El dueño pidió avanzar sin preguntas; estas son las decisiones tomadas, la más conservadora en cada caso.

- **D1. El término no está, así que la Tarea 5 corrige la promesa por omisión.** Se agrega el test que impide que el término (y sus sinónimos) aparezca, y se reescriben las frases que en modo conectado no son ciertas, con un aviso que dice qué viaja y quién puede leerlo. No se afirma cómo guarda el servidor los datos: la PWA se conecta a la URL que la persona configure y no puede prometerlo; lo único cierto desde el cliente es que el servidor los recibe legibles.
- **D2. Sin lista blanca en el test.** Se revisan `src/`, `public/manifest.webmanifest`, `README.md` y `docs/FUNCIONALIDADES.md`. Quedan fuera, con el motivo escrito en el test, los dos documentos internos del hecho 1.
- **D3. Formato nuevo `calify-fit-encrypted-v2`, mismo nombre de archivo y misma extensión `.json`.** Agrega a la cabecera el registro de verificación (`check`) y un manifiesto cifrado (`integrity`) con la cantidad de registros, la fecha y un SHA-256 del conjunto. Así la importación distingue contraseña incorrecta de archivo alterado y detecta registros quitados, agregados, cambiados o un manifiesto de otra copia. Es composición de AES-GCM y SHA-256 de Web Crypto; no se implementa ninguna primitiva. El `.califyvault` con DEK/KEK y Merkle es otra etapa.
- **D4. Las copias v1 se siguen leyendo**, con dos límites que se dicen en pantalla: no se puede saber si les falta un registro (`integrityVerified: false`), y la contraseña se verifica abriendo los registros (si no abre ninguno es la contraseña; si abre solo algunos, el archivo está alterado).
- **D5. No sobrescribir es el comportamiento por defecto.** Sin la casilla marcada, la restauración agrega solo las claves que no existen y deja intactas las que ya están; con la casilla, reemplaza las que trae la copia. Nunca borra lo que la copia no trae. La unidad es el registro completo (`journal`, `weights`, `activity:AAAA-MM-DD`…): no se mezclan entradas dentro de un registro.
- **D6. Todo o nada.** Se valida la forma, se deriva la clave y se descifran **todos** los registros antes de escribir; la escritura es una sola transacción de IndexedDB. Un archivo rechazado no deja nada a medias.
- **D7. Límites:** 5 MiB por archivo (se mide antes de leerlo en la interfaz y antes de analizarlo en el servicio), 5 000 registros, iteraciones de la cabecera entre 100 000 y 2 000 000 (acota el tiempo de CPU que puede forzar un archivo hostil), sal de 16 bytes en hexadecimal, IV de 12 bytes, claves `^[A-Za-z][A-Za-z0-9:_.-]{0,63}$` sin `check` ni `kdf`, sin propiedades extra en ningún nivel.
- **D8. Los espacios existentes se re-cifran a 600 000 al desbloquear**, cuando la contraseña está disponible, con la misma rutina atómica del cambio de contraseña. Si el re-cifrado falla, el desbloqueo sigue con la clave anterior y nada cambia (se reintenta la próxima vez). Sin esto, subir la constante no protegería a nadie que ya use la app.
- **D9. El álbum de fotos guarda su parámetro y NO se migra.** Los álbumes nuevos derivan con 600 000 y guardan el número junto a la sal; los existentes (sin parámetro guardado) siguen con 310 000. No se re-cifran porque la sal vive en `localStorage` y las fotos en IndexedDB: no hay forma atómica de cambiar ambas, y un corte a mitad dejaría las fotos irrecuperables. Mover la sal a IndexedDB es trabajo de otra etapa.
- **D10. Sin Argon2:** no hay dependencia instalada y el encargo la excluye.
- **D11. Sin pantallas nuevas.** La restauración es un bloque más dentro del panel «Sincronización y privacidad» de Mis metas, con las clases que ya existen (`export-block`, `password-form`, `check-row`, `error-line`, `ok-line`, `btn btn-outline`) y siete reglas CSS nuevas para ese formulario.
- **D12. La restauración solo cambia el dispositivo.** En modo conectado no reenvía nada al servidor; se dice en el texto del bloque.

## Reglas para el constructor (valen para todas las tareas)

- **Preparación, una vez:** `cd /tmp/ai-worktrees/calify-fit-claude-fix-promesa-boveda`, `export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH`, `npm ci --no-audit --no-fund`. Comprueba `git branch --show-current` = `bugfix/claude-promesa-boveda`. No trabajes en `~/Dev/personal/calify-fit`.
- TDD: primero el test (rojo con `bash $S/verificar.sh fix-promesa-boveda <N> --rojo '<cmd>'`), después el código, después el verde con `bash $S/verificar.sh fix-promesa-boveda <N> '<cmd>'`. Usa los comandos tal como están escritos: ya traen el PATH de Node 24.
- **Ninguna tarea deja un test en rojo.** Cada tarea termina con toda la suite Vitest y `npm run check` en verde.
- Un commit local por tarea: `git add -- <rutas nuevas>` y `git commit --only -- <rutas>`. Mensaje en español, Conventional Commits como el historial (`fix(cifrado): …`, `feat(copias): …`), con el porqué. **Sin `Co-Authored-By` ni atribución a IA.** Nunca `--no-verify`, `--amend`, `rebase` ni `squash`.
- No tocar nada fuera de los archivos listados en cada tarea. No tocar `.superpowers/` (salvo `bloqueo.md` y `desviaciones.md`), `~/.claude`, `~/.config-claude`, el arnés de revisión, `.github/workflows/`, `package.json`, `package-lock.json`, `backend-kit/` ni el repo `calify-fit-api`. No `push`, PR ni merge. No instalar nada global ni agregar dependencias.
- Si falta un archivo que el plan no lista y el cambio es de una línea y obvio, hazlo, anótalo en `.superpowers/minimax/fix-promesa-boveda/desviaciones.md` (archivo, línea, motivo) y continúa; solo detente con `bloqueo.md` si exige una decisión de diseño.
- **Los tests de este plan son el contrato:** se copian tal cual. No se cambia, quita ni debilita ningún caso ni aserción. Si un test parece equivocado, se escribe `bloqueo.md` con la evidencia; no se edita el test. El respaldo `V1_BACKUP` no se regenera ni se toca.
- **Criptografía:** solo `crypto.subtle` y `crypto.getRandomValues`. Prohibido implementar a mano AES, GCM, PBKDF2 o SHA-2, y prohibido `Math.random` para sal, IV o claves. IV nuevo de 12 bytes por cada cifrado; las claves derivadas siguen siendo no extraíbles (`extractable=false`).
- **Datos:** ningún mensaje de error, `console.*` ni texto de la interfaz lleva contraseñas, contenido de registros, sal ni fragmentos del archivo importado. Nada de salud en `localStorage` (lo vigila `tests/no-plaintext-health.test.ts`). Sin `dangerouslySetInnerHTML`.
- **Interfaz:** se respetan los componentes y clases existentes; nada de pantallas, rutas ni componentes nuevos. Todo control nuevo lleva `<label>`, los errores van en texto con `role="alert"` y ligados con `aria-describedby`, el foco se ve y el área táctil mide al menos 24 × 24 px.
- Los archivos `.tsx` del repo están escritos en líneas muy largas: edita con reemplazos exactos sobre el tramo indicado; no reformatees el archivo ni le pases un formateador.
- Las implementaciones de referencia de este plan se ejecutaron contra estos tests. Puedes escribirlas de otra forma, pero el contrato (firmas, formato del archivo, textos, orden de las validaciones) es el que está escrito.
- Identificadores en inglés; comentarios, mensajes y textos en español.

## Tarea 1

**KDF del espacio cifrado a 600 000 iteraciones, con re-cifrado de los espacios existentes al desbloquear.**

Archivos:
- `tests/secure-kdf.test.ts` (nuevo).
- `src/services/secureStore.ts` (modificar).
- `tests/secure-store.test.ts` (modificar solo las líneas 22 y 55).
- `e2e/cifrado.e2e.ts` (modificar solo la línea 72).

Contrato:
- `export const SECURE_ITERATIONS = 600_000;` (con el comentario que cita la fuente y la fecha de consulta).
- `unlock(passphrase)`: después de verificar la contraseña con las iteraciones **guardadas**, si `kdf.iterations < SECURE_ITERATIONS` re-cifra todos los registros con sal nueva y `SECURE_ITERATIONS` en la misma transacción atómica que usa el cambio de contraseña (`writeAll`). Si ese re-cifrado lanza, `unlock` **no** falla: deja `this.key` con la clave ya verificada y los metadatos como estaban.
- Una contraseña incorrecta nunca dispara el re-cifrado ni toca los metadatos.
- `changePassphrase` y el re-cifrado comparten un método privado `rekey(currentKey: CryptoKey, passphrase: string): Promise<void>`; el cifrado de un registro sale a `private encryptRecord(secret: CryptoKey, key: string, plain: ArrayBuffer): Promise<StoredRecord>` (lo reutiliza la Tarea 3).
- La cabecera de la copia sigue llevando las iteraciones reales del espacio.

Implementación de referencia (`src/services/secureStore.ts`):

````diff
--- a/src/services/secureStore.ts
+++ b/src/services/secureStore.ts
@@ -2,7 +2,8 @@
  * La sal y el registro de verificación viven en IndexedDB, nunca en localStorage.
  * Sin la contraseña no hay recuperación: el diseño es explícito, no un olvido.
  */
-export const SECURE_ITERATIONS = 310_000;
+/** Mínimo vigente de OWASP para PBKDF2-HMAC-SHA256 (Password Storage Cheat Sheet, consultado el 2026-11-14). */
+export const SECURE_ITERATIONS = 600_000;
 
 const DB_VERSION = 1;
 const META_STORE = 'meta';
@@ -96,6 +97,11 @@
       throw new WrongPassphraseError();
     }
     this.key = key;
+    // Espacios creados con menos iteraciones: se re-cifran ahora, que la contraseña está disponible.
+    // Si falla, la transacción es atómica: todo sigue como estaba y se reintenta en el próximo desbloqueo.
+    if (kdf.iterations < SECURE_ITERATIONS) {
+      try { await this.rekey(key, passphrase); } catch { this.key = key; }
+    }
   }
 
   async get<T>(key: string, fallback: T): Promise<T> {
@@ -185,21 +191,30 @@
     try { await this.decryptBytes(currentKey, CHECK_NAME, check.iv, check.data); }
     catch { throw new WrongPassphraseError(); }
 
+    await this.rekey(currentKey, next);
+  }
+
+  /** Re-cifra todos los registros con sal nueva y las iteraciones vigentes, en una transacción atómica. */
+  private async rekey(currentKey: CryptoKey, passphrase: string): Promise<void> {
     const records = await this.readAllRecords();
     const salt = randomBytes(16);
-    const nextKey = await deriveKey(next, salt, SECURE_ITERATIONS);
+    const nextKey = await deriveKey(passphrase, salt, SECURE_ITERATIONS);
     const reencrypted: StoredRecord[] = [];
     for (const record of records) {
       const plain = await this.decryptBytes(currentKey, record.key, record.iv, record.data);
-      const iv = randomBytes(12);
-      const data = await crypto.subtle.encrypt({ name: 'AES-GCM', iv, additionalData: encoder.encode(record.key) }, nextKey, plain);
-      reencrypted.push({ key: record.key, iv: [...iv], data });
+      reencrypted.push(await this.encryptRecord(nextKey, record.key, plain));
     }
     const nextCheck = await this.encryptMeta(nextKey, CHECK_NAME, CHECK_TEXT);
     await this.writeAll(reencrypted, nextCheck, { id: 'kdf', salt: toHex(salt), iterations: SECURE_ITERATIONS });
     this.key = nextKey;
   }
 
+  private async encryptRecord(secret: CryptoKey, key: string, plain: ArrayBuffer): Promise<StoredRecord> {
+    const iv = randomBytes(12);
+    const data = await crypto.subtle.encrypt({ name: 'AES-GCM', iv, additionalData: encoder.encode(key) }, secret, plain);
+    return { key, iv: [...iv], data };
+  }
+
   /** Borra registros y metadatos: el espacio queda vacío y bloqueado. */
   async eraseAll(): Promise<void> {
     this.lock();
````

Cambios autorizados en tests existentes (fijaban 310 000):
- `tests/secure-store.test.ts:22`: `it('usa 310 000 iteraciones PBKDF2', () => { expect(SECURE_ITERATIONS).toBe(310_000); });` → `it('usa 600 000 iteraciones PBKDF2', () => { expect(SECURE_ITERATIONS).toBe(600_000); });`
- `tests/secure-store.test.ts:55`: `iterations: 310_000 });` → `iterations: 600_000 });`
- `e2e/cifrado.e2e.ts:72`: `iterations: 310000 });` → `iterations: 600000 });`

Test de aceptación, `tests/secure-kdf.test.ts` (completo):

````ts
import 'fake-indexeddb/auto';
import { describe, it, expect } from 'vitest';
import { SecureStore, WrongPassphraseError, TamperedRecordError, SECURE_ITERATIONS } from '../src/services/secureStore';

const PASS = 'contraseña-larga-1';
const LEGACY_ITERATIONS = 310_000;
const enc = new TextEncoder();
let n = 0;
const freshName = () => `test-kdf-${++n}-${Math.random()}`;
const toHex = (bytes: Uint8Array) => Array.from(bytes).map(v => v.toString(16).padStart(2, '0')).join('');

function openRaw(dbName: string): Promise<IDBDatabase> {
  return new Promise((resolve, reject) => {
    const req = indexedDB.open(dbName, 1);
    req.onupgradeneeded = () => {
      req.result.createObjectStore('meta', { keyPath: 'id' });
      req.result.createObjectStore('records', { keyPath: 'key' });
    };
    req.onsuccess = () => resolve(req.result);
    req.onerror = () => reject(req.error);
  });
}

/** Crea a mano, con WebCrypto directo, un espacio como los que dejaban las versiones de 310 000 iteraciones. */
async function legacySpace(dbName: string, records: Record<string, unknown>): Promise<string> {
  const salt = crypto.getRandomValues(new Uint8Array(16));
  const material = await crypto.subtle.importKey('raw', enc.encode(PASS), 'PBKDF2', false, ['deriveKey']);
  const key = await crypto.subtle.deriveKey({ name: 'PBKDF2', salt, iterations: LEGACY_ITERATIONS, hash: 'SHA-256' }, material, { name: 'AES-GCM', length: 256 }, false, ['encrypt']);
  const seal = async (aad: string, text: string) => {
    const iv = crypto.getRandomValues(new Uint8Array(12));
    const data = await crypto.subtle.encrypt({ name: 'AES-GCM', iv, additionalData: enc.encode(aad) }, key, enc.encode(text));
    return { iv: [...iv], data };
  };
  const check = { id: 'check', ...(await seal('check', 'calify-secure-v1')) };
  const rows = await Promise.all(Object.entries(records).map(async ([k, v]) => ({ key: k, ...(await seal(k, JSON.stringify(v))) })));
  const db = await openRaw(dbName);
  await new Promise<void>((resolve, reject) => {
    const txn = db.transaction(['meta', 'records'], 'readwrite');
    txn.objectStore('meta').put({ id: 'kdf', salt: toHex(salt), iterations: LEGACY_ITERATIONS });
    txn.objectStore('meta').put(check);
    for (const row of rows) txn.objectStore('records').put(row);
    txn.oncomplete = () => resolve();
    txn.onerror = () => reject(txn.error);
  });
  db.close();
  return toHex(salt);
}

async function readKdf(dbName: string): Promise<{ id: string; salt: string; iterations: number }> {
  const db = await openRaw(dbName);
  const kdf: { id: string; salt: string; iterations: number } = await new Promise((resolve, reject) => {
    const req = db.transaction('meta').objectStore('meta').get('kdf');
    req.onsuccess = () => resolve(req.result);
    req.onerror = () => reject(req.error);
  });
  db.close();
  return kdf;
}

/** Deja en `key` un registro cuyos bytes no descifran con ninguna clave. */
async function corruptRecord(dbName: string, key: string): Promise<void> {
  const db = await openRaw(dbName);
  await new Promise<void>((resolve, reject) => {
    const txn = db.transaction('records', 'readwrite');
    txn.objectStore('records').put({ key, iv: [...new Uint8Array(12)], data: new Uint8Array(32).buffer });
    txn.oncomplete = () => resolve();
    txn.onerror = () => reject(txn.error);
  });
  db.close();
}

describe('KDF del espacio cifrado', () => {
  it('usa el mínimo vigente de OWASP para PBKDF2-HMAC-SHA256: 600 000 iteraciones', () => {
    expect(SECURE_ITERATIONS).toBe(600_000);
  });

  it('un espacio nuevo guarda 600 000 en sus metadatos y en la cabecera de la copia', async () => {
    const dbName = freshName();
    const s = new SecureStore(dbName);
    await s.unlock(PASS);
    expect((await readKdf(dbName)).iterations).toBe(600_000);
    expect((await s.exportEncrypted()).kdf.iterations).toBe(600_000);
  });

  it('un espacio de 310 000 abre con su contraseña y queda re-cifrado a 600 000 con sal nueva', async () => {
    const dbName = freshName();
    const oldSalt = await legacySpace(dbName, { journal: [{ note: 'nota antigua' }], weights: [{ weightKg: 90 }], 'activity:2026-11-01': { steps: 10, walkMinutes: 5 } });
    const s = new SecureStore(dbName);
    await s.unlock(PASS);
    expect(s.isUnlocked()).toBe(true);
    expect(await s.get('journal', null)).toEqual([{ note: 'nota antigua' }]);
    expect(await s.get('weights', null)).toEqual([{ weightKg: 90 }]);
    expect(await s.keys()).toEqual(['activity:2026-11-01', 'journal', 'weights']);
    const kdf = await readKdf(dbName);
    expect(kdf.iterations).toBe(600_000);
    expect(kdf.salt).toMatch(/^[0-9a-f]{32}$/);
    expect(kdf.salt).not.toBe(oldSalt);

    s.lock();
    await expect(s.unlock('otra-contraseña-mala')).rejects.toBeInstanceOf(WrongPassphraseError);
    await s.unlock(PASS);
    expect(await s.get('activity:2026-11-01', null)).toEqual({ steps: 10, walkMinutes: 5 });
    expect((await readKdf(dbName)).salt).toBe(kdf.salt);
  });

  it('una contraseña incorrecta no migra ni altera el espacio antiguo', async () => {
    const dbName = freshName();
    const oldSalt = await legacySpace(dbName, { journal: [{ note: 'intacta' }] });
    const s = new SecureStore(dbName);
    await expect(s.unlock('otra-contraseña-mala')).rejects.toBeInstanceOf(WrongPassphraseError);
    expect(s.isUnlocked()).toBe(false);
    expect(await readKdf(dbName)).toEqual({ id: 'kdf', salt: oldSalt, iterations: 310_000 });
  });

  it('si el re-cifrado no puede completarse, el espacio antiguo sigue abriendo y no pierde nada', async () => {
    const dbName = freshName();
    const oldSalt = await legacySpace(dbName, { journal: [{ note: 'sigue aquí' }], weights: [{ weightKg: 80 }] });
    await corruptRecord(dbName, 'weights');
    const s = new SecureStore(dbName);
    await s.unlock(PASS);
    expect(s.isUnlocked()).toBe(true);
    expect(await s.get('journal', null)).toEqual([{ note: 'sigue aquí' }]);
    await expect(s.get('weights', null)).rejects.toBeInstanceOf(TamperedRecordError);
    expect(await readKdf(dbName)).toEqual({ id: 'kdf', salt: oldSalt, iterations: 310_000 });
  });

  it('cambiar la contraseña deja el espacio en 600 000', async () => {
    const dbName = freshName();
    await legacySpace(dbName, { journal: [{ note: 'x' }] });
    await corruptRecord(dbName, 'roto'); // impide la migración automática: el espacio sigue en 310 000
    const s = new SecureStore(dbName);
    await s.unlock(PASS);
    expect((await readKdf(dbName)).iterations).toBe(310_000);
    await s.remove('roto');
    await s.changePassphrase(PASS, 'nueva-contraseña-2');
    expect((await readKdf(dbName)).iterations).toBe(600_000);
    s.lock();
    await s.unlock('nueva-contraseña-2');
    expect(await s.get('journal', null)).toEqual([{ note: 'x' }]);
  });
});
````

Verificación:
- Rojo (con el test nuevo y sin tocar el código): `bash $S/verificar.sh fix-promesa-boveda 1 --rojo 'export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH; npx vitest run tests/secure-kdf.test.ts'`
  Esperado: 4 tests fallan con `expected 310000 to be 600000` (la constante, el espacio nuevo, la migración y el cambio de contraseña); los otros 2 pasan porque son invariantes que la base ya cumple.
- Verde: `bash $S/verificar.sh fix-promesa-boveda 1 'export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH; npx vitest run'` → al menos **111 passed**, 0 failed.
- `bash $S/verificar.sh fix-promesa-boveda 1 'export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH; npm run check'` → `0 errors`.
- `bash $S/verificar.sh fix-promesa-boveda 1 'export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH; npm run build && npx playwright test e2e/cifrado.e2e.ts'` → al menos **5 passed**.

Criterios de aceptación:
- Los 6 tests de `tests/secure-kdf.test.ts` pasan sin modificar el archivo.
- `grep -n "310" src/services/secureStore.ts` no devuelve nada.
- En `tests/secure-store.test.ts` y `e2e/cifrado.e2e.ts` solo cambian las tres líneas indicadas (`git diff --stat` lo muestra).

## Tarea 2

**KDF del álbum de fotos: 600 000 en álbumes nuevos, con el parámetro guardado; los existentes siguen abriendo.**

Archivos:
- `tests/photo-vault-kdf.test.ts` (nuevo).
- `src/services/photoVault.ts` (modificar).

Contrato:
- Clave nueva de `localStorage`: `calify:photos-kdf-iterations` (texto con el entero). Es un parámetro público, igual que la sal; no es un dato de salud.
- `unlock`: si **no** hay sal, crea sal, usa `SECURE_ITERATIONS` (importado de `./secureStore`) y guarda sal y parámetro. Si hay sal y **no** hay parámetro, usa 310 000 (álbum anterior) y no escribe nada. Si hay sal y parámetro, el parámetro tiene que cumplir `^[0-9]{6,7}$` y estar entre 310 000 y 2 000 000; si no, lanza `Error('Los parámetros del álbum están dañados. No se puede desbloquear.')` **antes de derivar** y el álbum queda bloqueado.
- `eraseAll` borra también `calify:photos-kdf-iterations`.
- No se re-cifran las fotos de un álbum existente (decisión D9). No cambia nada más del archivo (ni AAD, ni metadatos: fuera de alcance).

Reemplazos de referencia en `src/services/photoVault.ts` (aplicados a la base dan exactamente la versión probada):

1. Insertar después de la línea 4 (la que empieza con ` */`):

````text
import {SECURE_ITERATIONS} from './secureStore';
````

2. Insertar después de la línea 5 (la que empieza con `const DB='calify-private-v1'; const STORE='encrypted';`):

````text
const SALT_KEY='calify:photos-salt'; const ITERATIONS_KEY='calify:photos-kdf-iterations';
/** Los álbumes creados antes de guardar el parámetro usaban 310 000 iteraciones. */
const LEGACY_ITERATIONS=310_000; const MAX_ITERATIONS=2_000_000;
````

3. Línea 14 — buscar (aparece una sola vez en el archivo):

````text
    let salt=localStorage.getItem('calify:photos-salt');
    if(!salt){ const s=crypto.getRandomValues(new Uint8Array(16)); salt=Array.from(s).map(v=>v.toString(16).padStart(2,'0')).join(''); localStorage.setItem('calify:photos-salt',salt); }
````

   y dejar:

````text
    let salt=localStorage.getItem(SALT_KEY); let iterations=LEGACY_ITERATIONS;
    if(!salt){ const s=crypto.getRandomValues(new Uint8Array(16)); salt=Array.from(s).map(v=>v.toString(16).padStart(2,'0')).join(''); iterations=SECURE_ITERATIONS; localStorage.setItem(SALT_KEY,salt); localStorage.setItem(ITERATIONS_KEY,String(iterations)); }
    else { const stored=localStorage.getItem(ITERATIONS_KEY); if(stored!==null){ if(!/^[0-9]{6,7}$/.test(stored)||Number(stored)<LEGACY_ITERATIONS||Number(stored)>MAX_ITERATIONS) throw new Error('Los parámetros del álbum están dañados. No se puede desbloquear.'); iterations=Number(stored); } }
````

4. Línea 18 — buscar (aparece una sola vez en el archivo):

````text
DF2',salt:saltBytes,iterations:310000,hash:'SHA-256'},raw,{name:'AE
````

   y dejar:

````text
DF2',salt:saltBytes,iterations,hash:'SHA-256'},raw,{name:'AE
````

5. Línea 25 — buscar (aparece una sola vez en el archivo):

````text
.id));localStorage.removeItem('calify:photos-salt');}
````

   y dejar:

````text
.id));localStorage.removeItem(SALT_KEY);localStorage.removeItem(ITERATIONS_KEY);}
````

Test de aceptación, `tests/photo-vault-kdf.test.ts` (completo):

````ts
import 'fake-indexeddb/auto';
import { describe, it, expect, beforeEach } from 'vitest';
import { PhotoVault } from '../src/services/photoVault';

const PASS = 'clave-segura-1234';
const SALT_KEY = 'calify:photos-salt';
const ITERATIONS_KEY = 'calify:photos-kdf-iterations';
const DB = 'calify-private-v1';
const PNG = new Uint8Array([137, 80, 78, 71, 13, 10, 26, 10]);
const enc = new TextEncoder();

function setupLocalStorage(): void {
  const storage = new Map<string, string>();
  Object.defineProperty(globalThis, 'localStorage', {
    value: {
      getItem: (k: string) => storage.get(k) ?? null,
      setItem: (k: string, v: string) => { storage.set(k, String(v)); },
      removeItem: (k: string) => { storage.delete(k); },
      clear: () => { storage.clear(); },
    },
    configurable: true,
    writable: true,
  });
}

function resetAlbum(): Promise<void> {
  return new Promise((resolve, reject) => {
    const req = indexedDB.deleteDatabase(DB);
    req.onsuccess = () => resolve();
    req.onerror = () => reject(req.error);
  });
}

/** Crea a mano, con WebCrypto directo, un álbum como los de la versión de 310 000 iteraciones:
 * sal en localStorage, sin el parámetro de iteraciones, verificación y una foto cifradas sin AAD. */
async function legacyAlbum(): Promise<void> {
  const salt = crypto.getRandomValues(new Uint8Array(16));
  localStorage.setItem(SALT_KEY, Array.from(salt).map(v => v.toString(16).padStart(2, '0')).join(''));
  const material = await crypto.subtle.importKey('raw', enc.encode(PASS), 'PBKDF2', false, ['deriveKey']);
  const key = await crypto.subtle.deriveKey({ name: 'PBKDF2', salt, iterations: 310_000, hash: 'SHA-256' }, material, { name: 'AES-GCM', length: 256 }, false, ['encrypt']);
  const seal = async (bytes: Uint8Array<ArrayBuffer>) => {
    const iv = crypto.getRandomValues(new Uint8Array(12));
    return { iv: [...iv], bytes: await crypto.subtle.encrypt({ name: 'AES-GCM', iv }, key, bytes) };
  };
  const rows = [
    { id: '__check', ...(await seal(enc.encode('calify-vault-v1'))), timestamp: 1, mime: 'text/plain', label: 'check' },
    { id: 'foto-antigua', ...(await seal(PNG)), timestamp: 2, mime: 'image/png', label: 'Semana 0' },
  ];
  const db: IDBDatabase = await new Promise((resolve, reject) => {
    const req = indexedDB.open(DB, 1);
    req.onupgradeneeded = () => { req.result.createObjectStore('encrypted', { keyPath: 'id' }); };
    req.onsuccess = () => resolve(req.result);
    req.onerror = () => reject(req.error);
  });
  await new Promise<void>((resolve, reject) => {
    const txn = db.transaction('encrypted', 'readwrite');
    for (const row of rows) txn.objectStore('encrypted').put(row);
    txn.oncomplete = () => resolve();
    txn.onerror = () => reject(txn.error);
  });
  db.close();
}

describe('KDF del álbum de fotos', () => {
  beforeEach(async () => {
    setupLocalStorage();
    await resetAlbum();
  });

  it('un álbum nuevo deriva con 600 000 iteraciones y guarda el parámetro junto a la sal', async () => {
    const vault = new PhotoVault();
    await vault.unlock(PASS);
    expect(localStorage.getItem(SALT_KEY)).toMatch(/^[0-9a-f]{32}$/);
    expect(localStorage.getItem(ITERATIONS_KEY)).toBe('600000');
    const meta = await vault.add(new File([PNG], 'a.png', { type: 'image/png' }), 'Semana 1');
    vault.lock();
    await expect(vault.unlock('otra-clave-distinta')).rejects.toThrow(/Contraseña incorrecta/);
    await vault.unlock(PASS);
    const url = await vault.read(meta.id);
    expect(url).toMatch(/^blob:/);
    URL.revokeObjectURL(url);
  });

  it('un álbum de 310 000 sigue abriendo con su contraseña y conserva sus fotos', async () => {
    await legacyAlbum();
    const vault = new PhotoVault();
    await expect(vault.unlock('otra-clave-distinta')).rejects.toThrow(/Contraseña incorrecta/);
    await vault.unlock(PASS);
    expect(vault.isUnlocked()).toBe(true);
    expect((await vault.list()).map(p => p.id)).toEqual(['foto-antigua']);
    const url = await vault.read('foto-antigua');
    expect(url).toMatch(/^blob:/);
    URL.revokeObjectURL(url);
    // No se migra: la sal vive fuera de IndexedDB y no hay forma atómica de re-cifrar las fotos.
    expect(localStorage.getItem(ITERATIONS_KEY)).toBeNull();
  });

  it('un parámetro de iteraciones dañado se rechaza sin derivar ni desbloquear', async () => {
    for (const bad of ['abc', '7', '1.5', '999999999999', '']) {
      setupLocalStorage();
      localStorage.setItem(SALT_KEY, '00112233445566778899aabbccddeeff');
      localStorage.setItem(ITERATIONS_KEY, bad);
      const vault = new PhotoVault();
      await expect(vault.unlock(PASS), `valor «${bad}»`).rejects.toThrow(/parámetros del álbum/);
      expect(vault.isUnlocked()).toBe(false);
    }
  });

  it('borrar el álbum elimina la sal y el parámetro de iteraciones', async () => {
    const vault = new PhotoVault();
    await vault.unlock(PASS);
    await vault.eraseAll();
    expect(localStorage.getItem(SALT_KEY)).toBeNull();
    expect(localStorage.getItem(ITERATIONS_KEY)).toBeNull();
    expect(await vault.list()).toEqual([]);
  });
});
````

Verificación:
- Rojo: `bash $S/verificar.sh fix-promesa-boveda 2 --rojo 'export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH; npx vitest run tests/photo-vault-kdf.test.ts'`
  Esperado: fallan 2 («un álbum nuevo…» con `expected null to be '600000'` y «un parámetro de iteraciones dañado…» con `promise resolved "undefined" instead of rejecting`); los otros 2 pasan en la base.
- Verde: `bash $S/verificar.sh fix-promesa-boveda 2 'export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH; npx vitest run'` → al menos **115 passed**, 0 failed (incluye `tests/photo-vault.test.ts` y `tests/no-plaintext-health.test.ts` sin cambios).
- `bash $S/verificar.sh fix-promesa-boveda 2 'export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH; npm run check'` → `0 errors`.

Criterios de aceptación:
- Los 4 tests nuevos pasan sin modificar el archivo; `tests/photo-vault.test.ts` no se toca y sigue en verde.
- `grep -n "310000" src/services/photoVault.ts` no devuelve nada (el valor heredado queda como la constante `LEGACY_ITERATIONS=310_000`).

## Tarea 3

**Copia cifrada v2 (con verificación y manifiesto de integridad) e importación en el servicio.**

Archivos:
- `tests/secure-import.test.ts` (nuevo).
- `src/services/secureStore.ts` (modificar).
- `tests/secure-store.test.ts` (modificar solo la línea 54).
- `e2e/cifrado.e2e.ts` (modificar solo la línea 71).

Contrato (exportaciones nuevas o cambiadas de `src/services/secureStore.ts`):

````ts
export const MAX_IMPORT_BYTES = 5 * 1024 * 1024;
export const MAX_IMPORT_RECORDS = 5000;
export const MIN_IMPORT_ITERATIONS = 100_000;
export const MAX_IMPORT_ITERATIONS = 2_000_000;

export type BackupErrorReason = 'too-large' | 'not-json' | 'unknown-format' | 'invalid-structure' | 'tampered' | 'empty';
export class InvalidBackupError extends Error { readonly reason: BackupErrorReason; constructor(reason: BackupErrorReason); }

export interface EncryptedExport {
  format: 'calify-fit-encrypted-v2';
  exportedAt: string;
  kdf: { name: 'PBKDF2'; hash: 'SHA-256'; iterations: number; salt: string };
  check: { iv: string; data: string };       // el registro de verificación del espacio, en base64
  integrity: { iv: string; data: string };   // manifiesto cifrado con la clave del espacio
  records: { key: string; iv: string; data: string }[];
}
export interface ImportResult { imported: string[]; skipped: string[]; integrityVerified: boolean }

// en la clase SecureStore:
async exportEncrypted(): Promise<EncryptedExport>
async importEncrypted(text: string, passphrase: string, options?: { overwrite?: boolean }): Promise<ImportResult>
````

Mensajes de `InvalidBackupError` (texto exacto; los usa la interfaz y el e2e de la Tarea 4):

| `reason` | `message` |
|---|---|
| `too-large` | `La copia supera el tamaño máximo permitido (5 MB).` |
| `not-json` | `El archivo no es una copia cifrada válida de Calify & Fit.` |
| `invalid-structure` | `El archivo no es una copia cifrada válida de Calify & Fit.` |
| `unknown-format` | `Esta copia usa un formato que esta versión no reconoce.` |
| `tampered` | `La copia está incompleta o fue alterada. No se restauró nada.` |
| `empty` | `La copia no contiene registros.` |

Formato v2:
- `check`: el `CheckMeta` del espacio tal como está en IndexedDB, con `iv` y `data` en base64 (texto `calify-secure-v1`, AAD `check`).
- `integrity`: AES-GCM con la clave del espacio, IV nuevo de 12 bytes y AAD **`calify/export-manifest/v2`** (lleva `/` a propósito: ninguna clave de registro puede contenerla, así que ningún registro sirve de manifiesto). El texto cifrado es `JSON.stringify({ exportedAt, count, digest })`, donde `exportedAt` es el mismo de la cabecera, `count` es la cantidad de registros y `digest` es el SHA-256 en hexadecimal de `JSON.stringify(ordenados.map(r => [r.key, r.iv, r.data]))`, con los registros ordenados por `key` (comparación de cadenas con `<`), usando los `iv` y `data` en base64 tal como van en el archivo.

Orden obligatorio de `importEncrypted` (los tests lo comprueban):
1. `requireKey()` → `LockedError` si el espacio está bloqueado.
2. Si `text.length > MAX_IMPORT_BYTES` → `too-large`, **antes** de `JSON.parse`.
3. `JSON.parse`; si falla → `not-json`.
4. Si no es un objeto o `format` no es texto → `invalid-structure`. Si `format` no es `calify-fit-encrypted-v1` ni `calify-fit-encrypted-v2` → `unknown-format`.
5. Validación estricta (cualquier fallo → `invalid-structure`): propiedades **exactas** por versión (v2: `format, exportedAt, kdf, check, integrity, records`; v1: `format, exportedAt, kdf, records`); `exportedAt` texto de hasta 40 caracteres que `Date.parse` acepta; `kdf` con exactamente `name='PBKDF2'`, `hash='SHA-256'`, `iterations` entero entre `MIN_IMPORT_ITERATIONS` y `MAX_IMPORT_ITERATIONS`, `salt` que cumple `^[0-9a-f]{32}$`; `records` arreglo de hasta `MAX_IMPORT_RECORDS`; cada registro con exactamente `key, iv, data`; `key` que cumple `^[A-Za-z][A-Za-z0-9:_.-]{0,63}$`, distinta de `check` y `kdf`, sin repetir; `iv` de exactamente 16 caracteres base64; `data` base64 de al menos 24 caracteres; base64 = largo múltiplo de 4 y `^[A-Za-z0-9+/]+={0,2}$`; `check` e `integrity` con exactamente `iv` y `data` y las mismas reglas.
6. v1 sin registros → `empty`.
7. Contraseña vacía → `WrongPassphraseError` sin derivar.
8. Derivar la clave del archivo con la sal y las iteraciones **de la cabecera**.
9. Solo v2: descifrar `check` (AAD `check`); si falla → `WrongPassphraseError`; si el texto no es `calify-secure-v1` → `tampered`. Descifrar `integrity`; si falla, o `exportedAt`, `count` o `digest` no coinciden con el archivo → `tampered`.
10. Descifrar **todos** los registros (AAD = su `key`) y comprobar que cada texto es JSON. Si alguno falla: en v1, si fallaron todos → `WrongPassphraseError`; en cualquier otro caso → `tampered`.
11. Recién entonces escribir: cada registro se vuelve a cifrar con la clave **del espacio abierto** (IV nuevo, AAD = `key`). Sin `overwrite`, las claves que ya existen se omiten y van a `skipped`; con `overwrite: true` se reemplazan. Todo en **una** transacción (`putRecords`). Nunca se borra una clave que la copia no trae, ni se tocan los metadatos (`kdf`, `check`) del espacio.
12. Devuelve `imported` y `skipped` ordenadas alfabéticamente, e `integrityVerified: true` solo en v2.

Implementación de referencia (`src/services/secureStore.ts`, sobre el estado que deja la Tarea 1):

````diff
--- a/src/services/secureStore.ts
+++ b/src/services/secureStore.ts
@@ -4,12 +4,24 @@
  */
 /** Mínimo vigente de OWASP para PBKDF2-HMAC-SHA256 (Password Storage Cheat Sheet, consultado el 2026-11-14). */
 export const SECURE_ITERATIONS = 600_000;
+/** Límites de la importación: acotan memoria y tiempo de CPU ante un archivo hostil. */
+export const MAX_IMPORT_BYTES = 5 * 1024 * 1024;
+export const MAX_IMPORT_RECORDS = 5000;
+export const MIN_IMPORT_ITERATIONS = 100_000;
+export const MAX_IMPORT_ITERATIONS = 2_000_000;
 
 const DB_VERSION = 1;
 const META_STORE = 'meta';
 const RECORD_STORE = 'records';
 const CHECK_NAME = 'check';
 const CHECK_TEXT = 'calify-secure-v1';
+/** AAD del manifiesto de integridad. Lleva '/' a propósito: ninguna clave de registro puede contenerla. */
+const MANIFEST_AAD = 'calify/export-manifest/v2';
+const FORMAT_V1 = 'calify-fit-encrypted-v1';
+const FORMAT_V2 = 'calify-fit-encrypted-v2';
+const RESERVED_KEYS = ['check', 'kdf'];
+const KEY_PATTERN = /^[A-Za-z][A-Za-z0-9:_.-]{0,63}$/;
+const BASE64_PATTERN = /^[A-Za-z0-9+/]+={0,2}$/;
 const LEGACY_PREFIX = 'calify:v1:';
 const LEGACY_KEEP = ['settings', 'session'];
 
@@ -23,11 +35,38 @@
   constructor() { super('Registro alterado o corrupto.'); this.name = 'TamperedRecordError'; }
 }
 
+export type BackupErrorReason = 'too-large' | 'not-json' | 'unknown-format' | 'invalid-structure' | 'tampered' | 'empty';
+const BACKUP_MESSAGES: Record<BackupErrorReason, string> = {
+  'too-large': 'La copia supera el tamaño máximo permitido (5 MB).',
+  'not-json': 'El archivo no es una copia cifrada válida de Calify & Fit.',
+  'unknown-format': 'Esta copia usa un formato que esta versión no reconoce.',
+  'invalid-structure': 'El archivo no es una copia cifrada válida de Calify & Fit.',
+  'tampered': 'La copia está incompleta o fue alterada. No se restauró nada.',
+  'empty': 'La copia no contiene registros.',
+};
+export class InvalidBackupError extends Error {
+  readonly reason: BackupErrorReason;
+  constructor(reason: BackupErrorReason) { super(BACKUP_MESSAGES[reason]); this.name = 'InvalidBackupError'; this.reason = reason; }
+}
+
+interface EncryptedBlob { iv: string; data: string }
+interface ExportRecord { key: string; iv: string; data: string }
+interface ExportKdf { name: 'PBKDF2'; hash: 'SHA-256'; iterations: number; salt: string }
 export interface EncryptedExport {
-  format: 'calify-fit-encrypted-v1';
+  format: 'calify-fit-encrypted-v2';
   exportedAt: string;
-  kdf: { name: 'PBKDF2'; hash: 'SHA-256'; iterations: number; salt: string };
-  records: { key: string; iv: string; data: string }[];
+  kdf: ExportKdf;
+  check: EncryptedBlob;
+  integrity: EncryptedBlob;
+  records: ExportRecord[];
+}
+export interface ImportResult {
+  /** Claves escritas en este dispositivo. */
+  imported: string[];
+  /** Claves que ya existían y no se tocaron (solo sin `overwrite`). */
+  skipped: string[];
+  /** false en copias v1: no traen manifiesto, no se puede saber si falta un registro. */
+  integrityVerified: boolean;
 }
 export interface PlainExport {
   format: 'calify-fit-local-v1';
@@ -57,6 +96,65 @@
   for (let i = 0; i < bytes.length; i++) binary += String.fromCharCode(bytes[i]!);
   return btoa(binary);
 }
+function fromBase64(text: string): Uint8Array<ArrayBuffer> {
+  const binary = atob(text);
+  const bytes = new Uint8Array(binary.length);
+  for (let i = 0; i < binary.length; i++) bytes[i] = binary.charCodeAt(i);
+  return bytes;
+}
+function isPlainObject(value: unknown): value is Record<string, unknown> {
+  return typeof value === 'object' && value !== null && !Array.isArray(value);
+}
+function hasExactKeys(value: Record<string, unknown>, keys: string[]): boolean {
+  const own = Object.keys(value);
+  return own.length === keys.length && keys.every(k => Object.prototype.hasOwnProperty.call(value, k));
+}
+function isBase64(value: unknown, minLength: number, maxLength: number): value is string {
+  return typeof value === 'string' && value.length >= minLength && value.length <= maxLength && value.length % 4 === 0 && BASE64_PATTERN.test(value);
+}
+function isBlob(value: unknown): value is EncryptedBlob {
+  // iv: 12 bytes = 16 caracteres base64; data: al menos la etiqueta GCM de 16 bytes.
+  return isPlainObject(value) && hasExactKeys(value, ['iv', 'data']) && isBase64(value.iv, 16, 16) && isBase64(value.data, 24, MAX_IMPORT_BYTES);
+}
+/** Huella del conjunto de registros: orden por clave, sin depender del orden del archivo. */
+async function recordsDigest(records: ExportRecord[]): Promise<string> {
+  const sorted = [...records].sort((a, b) => (a.key < b.key ? -1 : a.key > b.key ? 1 : 0));
+  const canonical = JSON.stringify(sorted.map(r => [r.key, r.iv, r.data]));
+  return toHex(new Uint8Array(await crypto.subtle.digest('SHA-256', encoder.encode(canonical))));
+}
+interface ParsedBackup { version: 1 | 2; exportedAt: string; kdf: ExportKdf; check?: EncryptedBlob; integrity?: EncryptedBlob; records: ExportRecord[] }
+/** Valida la forma del archivo ANTES de derivar ninguna clave. No confía en ningún campo. */
+function parseBackup(text: string): ParsedBackup {
+  if (typeof text !== 'string' || text.length > MAX_IMPORT_BYTES) throw new InvalidBackupError('too-large');
+  let raw: unknown;
+  try { raw = JSON.parse(text); } catch { throw new InvalidBackupError('not-json'); }
+  if (!isPlainObject(raw) || typeof raw.format !== 'string') throw new InvalidBackupError('invalid-structure');
+  if (raw.format !== FORMAT_V1 && raw.format !== FORMAT_V2) throw new InvalidBackupError('unknown-format');
+  const version = raw.format === FORMAT_V2 ? 2 : 1;
+  const expected = version === 2 ? ['format', 'exportedAt', 'kdf', 'check', 'integrity', 'records'] : ['format', 'exportedAt', 'kdf', 'records'];
+  if (!hasExactKeys(raw, expected)) throw new InvalidBackupError('invalid-structure');
+  const { exportedAt, kdf, records } = raw;
+  if (typeof exportedAt !== 'string' || exportedAt.length > 40 || Number.isNaN(Date.parse(exportedAt))) throw new InvalidBackupError('invalid-structure');
+  if (!isPlainObject(kdf) || !hasExactKeys(kdf, ['name', 'hash', 'iterations', 'salt']) || kdf.name !== 'PBKDF2' || kdf.hash !== 'SHA-256'
+    || typeof kdf.iterations !== 'number' || !Number.isInteger(kdf.iterations) || kdf.iterations < MIN_IMPORT_ITERATIONS || kdf.iterations > MAX_IMPORT_ITERATIONS
+    || typeof kdf.salt !== 'string' || !/^[0-9a-f]{32}$/.test(kdf.salt)) throw new InvalidBackupError('invalid-structure');
+  if (!Array.isArray(records) || records.length > MAX_IMPORT_RECORDS) throw new InvalidBackupError('invalid-structure');
+  const seen = new Set<string>();
+  const clean: ExportRecord[] = [];
+  for (const item of records as unknown[]) {
+    if (!isPlainObject(item) || !hasExactKeys(item, ['key', 'iv', 'data']) || typeof item.key !== 'string' || !KEY_PATTERN.test(item.key)
+      || RESERVED_KEYS.includes(item.key) || seen.has(item.key) || !isBlob({ iv: item.iv, data: item.data })) throw new InvalidBackupError('invalid-structure');
+    seen.add(item.key);
+    clean.push({ key: item.key, iv: item.iv as string, data: item.data as string });
+  }
+  const parsedKdf: ExportKdf = { name: 'PBKDF2', hash: 'SHA-256', iterations: kdf.iterations, salt: kdf.salt };
+  if (version === 1) return { version, exportedAt, kdf: parsedKdf, records: clean };
+  if (!isBlob(raw.check) || !isBlob(raw.integrity)) throw new InvalidBackupError('invalid-structure');
+  return { version, exportedAt, kdf: parsedKdf, check: raw.check, integrity: raw.integrity, records: clean };
+}
+async function decryptBlob(secret: CryptoKey, aad: string, blob: EncryptedBlob): Promise<ArrayBuffer> {
+  return crypto.subtle.decrypt({ name: 'AES-GCM', iv: fromBase64(blob.iv), additionalData: encoder.encode(aad) }, secret, fromBase64(blob.data));
+}
 async function deriveKey(passphrase: string, salt: Uint8Array<ArrayBuffer>, iterations: number): Promise<CryptoKey> {
   const material = await crypto.subtle.importKey('raw', encoder.encode(passphrase), 'PBKDF2', false, ['deriveKey']);
   return crypto.subtle.deriveKey({ name: 'PBKDF2', salt, iterations, hash: 'SHA-256' }, material, { name: 'AES-GCM', length: 256 }, false, ['encrypt', 'decrypt']);
@@ -155,19 +253,80 @@
     return migrated;
   }
 
-  /** Copia cifrada: solo ciphertext, sal e IV. Sirve como respaldo portable. */
+  /** Copia cifrada: solo ciphertext, sal e IV, más el registro de verificación y un manifiesto
+   * cifrado con la huella del conjunto (detecta registros quitados, agregados o cambiados). */
   async exportEncrypted(): Promise<EncryptedExport> {
-    this.requireKey();
+    const secret = this.requireKey();
     const kdf = await this.readMeta<KdfMeta>('kdf');
-    const records = await this.readAllRecords();
+    const check = await this.readMeta<CheckMeta>(CHECK_NAME);
+    if (!kdf || !check) throw new LockedError();
+    const exportedAt = new Date().toISOString();
+    const records = (await this.readAllRecords()).map(r => ({ key: r.key, iv: toBase64(new Uint8Array(r.iv)), data: toBase64(r.data) }));
+    const manifest = JSON.stringify({ exportedAt, count: records.length, digest: await recordsDigest(records) });
+    const iv = randomBytes(12);
+    const sealed = await crypto.subtle.encrypt({ name: 'AES-GCM', iv, additionalData: encoder.encode(MANIFEST_AAD) }, secret, encoder.encode(manifest));
     return {
-      format: 'calify-fit-encrypted-v1',
-      exportedAt: new Date().toISOString(),
-      kdf: { name: 'PBKDF2', hash: 'SHA-256', iterations: kdf?.iterations ?? SECURE_ITERATIONS, salt: kdf?.salt ?? '' },
-      records: records.map(r => ({ key: r.key, iv: toBase64(new Uint8Array(r.iv)), data: toBase64(r.data) })),
+      format: FORMAT_V2,
+      exportedAt,
+      kdf: { name: 'PBKDF2', hash: 'SHA-256', iterations: kdf.iterations, salt: kdf.salt },
+      check: { iv: toBase64(new Uint8Array(check.iv)), data: toBase64(check.data) },
+      integrity: { iv: toBase64(iv), data: toBase64(sealed) },
+      records,
     };
   }
 
+  /** Restaura una copia cifrada (v2, o v1 de versiones anteriores) en el espacio ya desbloqueado.
+   * Valida y descifra TODO antes de escribir; escribe en una sola transacción. Sin `overwrite`
+   * no toca ninguna clave que ya exista en el dispositivo. */
+  async importEncrypted(text: string, passphrase: string, options: { overwrite?: boolean } = {}): Promise<ImportResult> {
+    const secret = this.requireKey();
+    const backup = parseBackup(text);
+    // v1 sin registros: no trae nada con qué verificar la contraseña.
+    if (backup.version === 1 && backup.records.length === 0) throw new InvalidBackupError('empty');
+    // Sin contraseña no se deriva nada (algunos navegadores rechazan una clave PBKDF2 vacía con otro error).
+    if (passphrase.length === 0) throw new WrongPassphraseError();
+    const fileKey = await deriveKey(passphrase, fromHex(backup.kdf.salt), backup.kdf.iterations);
+
+    if (backup.check && backup.integrity) {
+      let checkText: string;
+      try { checkText = decoder.decode(await decryptBlob(fileKey, CHECK_NAME, backup.check)); }
+      catch { throw new WrongPassphraseError(); }
+      if (checkText !== CHECK_TEXT) throw new InvalidBackupError('tampered');
+      let manifest: unknown;
+      try { manifest = JSON.parse(decoder.decode(await decryptBlob(fileKey, MANIFEST_AAD, backup.integrity))); }
+      catch { throw new InvalidBackupError('tampered'); }
+      if (!isPlainObject(manifest) || manifest.exportedAt !== backup.exportedAt || manifest.count !== backup.records.length
+        || manifest.digest !== await recordsDigest(backup.records)) throw new InvalidBackupError('tampered');
+    }
+
+    const plains: { key: string; plain: ArrayBuffer }[] = [];
+    let failed = 0;
+    for (const record of backup.records) {
+      try {
+        const plain = await decryptBlob(fileKey, record.key, record);
+        JSON.parse(decoder.decode(plain));
+        plains.push({ key: record.key, plain });
+      } catch { failed++; }
+    }
+    if (failed > 0) {
+      // v1 no trae registro de verificación: si no abre ninguno, es la contraseña.
+      if (backup.version === 1 && failed === backup.records.length) throw new WrongPassphraseError();
+      throw new InvalidBackupError('tampered');
+    }
+
+    const existing = new Set((await this.readAllRecords()).map(r => r.key));
+    const imported: string[] = [];
+    const skipped: string[] = [];
+    const toWrite: StoredRecord[] = [];
+    for (const { key, plain } of plains) {
+      if (existing.has(key) && !options.overwrite) { skipped.push(key); continue; }
+      toWrite.push(await this.encryptRecord(secret, key, plain));
+      imported.push(key);
+    }
+    if (toWrite.length > 0) await this.putRecords(toWrite);
+    return { imported: imported.sort(), skipped: skipped.sort(), integrityVerified: backup.version === 2 };
+  }
+
   /** Copia en claro: queda legible para cualquiera que abra el archivo. */
   async exportPlain(): Promise<PlainExport> {
     const secret = this.requireKey();
@@ -300,6 +459,21 @@
     return this.run<StoredRecord[]>(RECORD_STORE, 'readonly', txn => txn.objectStore(RECORD_STORE).getAll());
   }
 
+  /** Agrega o reemplaza registros en una sola transacción (atómica): o entran todos o ninguno. */
+  private async putRecords(records: StoredRecord[]): Promise<void> {
+    const db = await this.openDb();
+    try {
+      await new Promise<void>((resolve, reject) => {
+        const txn = db.transaction(RECORD_STORE, 'readwrite');
+        const store = txn.objectStore(RECORD_STORE);
+        for (const record of records) store.put(record);
+        txn.oncomplete = () => resolve();
+        txn.onerror = () => reject(txn.error);
+        txn.onabort = () => reject(txn.error ?? new Error('No se pudo restaurar la copia.'));
+      });
+    } finally { db.close(); }
+  }
+
   /** Reescribe registros, verificación y sal en una sola transacción (atómica). */
   private async writeAll(records: StoredRecord[], check: CheckMeta, kdf: KdfMeta): Promise<void> {
     const db = await this.openDb();
````

Cambios autorizados en tests existentes (fijaban el formato v1):
- `tests/secure-store.test.ts:54`: `expect(exp.format).toBe('calify-fit-encrypted-v1');` → `expect(exp.format).toBe('calify-fit-encrypted-v2');`
- `e2e/cifrado.e2e.ts:71`: `expect(parsed.format).toBe('calify-fit-encrypted-v1');` → `expect(parsed.format).toBe('calify-fit-encrypted-v2');`

Test de aceptación, `tests/secure-import.test.ts` (completo; `V1_BACKUP` va en una sola línea y no se edita):

````ts
import 'fake-indexeddb/auto';
import { describe, it, expect } from 'vitest';
import {
  SecureStore, WrongPassphraseError, LockedError, InvalidBackupError,
  MAX_IMPORT_BYTES, MAX_IMPORT_RECORDS,
} from '../src/services/secureStore';
import type { EncryptedExport } from '../src/services/secureStore';

const PASS = 'contraseña-larga-1';
const OTHER_PASS = 'otra-contraseña-larga-2';
let n = 0;
const fresh = () => new SecureStore(`test-import-${++n}-${Math.random()}`);

/** Respaldo REAL generado con el código anterior a este plan (310 000 iteraciones, formato v1) por
 * `.superpowers/minimax/fix-promesa-boveda/gen-fixture-v1.mjs` el 2026-11-14. No se edita a mano. */
const V1_PASS = 'frase-de-prueba-respaldo-1';
const V1_BACKUP = '{"format":"calify-fit-encrypted-v1","exportedAt":"2026-11-14T04:15:50.509Z","kdf":{"name":"PBKDF2","hash":"SHA-256","iterations":310000,"salt":"672702e8e1d07eef1e3ee593a55021fd"},"records":[{"key":"activity:2026-11-01","iv":"STcZ8zeNhDzSSTJW","data":"XrOzOSg3TDcCzBR/AAzbiZGIkIekBTOs5xe7swEAnTrtnKX8KoXdIZRaFsoyNLU="},{"key":"journal","iv":"0LMvN4lVOdkQhcQj","data":"G/uJ2qCTA9OK6UdnkCrm+q+/VkVtsAa4qI2qIDyBTU6Gp90reQDtMUqp4I0ia69dPkCdgda3xP1BwFNezNmtOIXcAi/LTiZROVVV5GtJ7S2O0DUqTGgg6+Gf3X90CDMKT9Ch0rTv6Te0mgwxyiYjYNnsIsu8dMYeg8RWK8PxeBvprbSMRZR4iDkslTVBqq+KUkyGRKZEQdsy"},{"key":"weights","iv":"g/zHI9j3P8AFbxWv","data":"YzgFfpVCJlmnFTfsR+QMnOVR//vPJiRVRvM8R0EoKjvOkMgVQwo1tpWhZSjy5r97NN7E/VpS9b95sZvRvsbW3pU="}]}';
const V1_JOURNAL = [{ id: 'j1', date: '2026-11-01', note: 'nota de la copia antigua', mood: 'Calma', stress: 2, sleep: 4, tags: [], energy: 3, cravings: 1 }];

/** Espacio de origen con tres registros y su copia cifrada. */
async function sourceBackup(): Promise<EncryptedExport> {
  const s = fresh();
  await s.unlock(PASS);
  await s.set('journal', [{ note: 'nota del respaldo' }]);
  await s.set('weights', [{ weightKg: 90 }]);
  await s.set('activity:2026-11-10', { steps: 1200, walkMinutes: 15 });
  return s.exportEncrypted();
}
/** Espacio de destino, con otra contraseña y otra sal. */
async function target(): Promise<SecureStore> {
  const t = fresh();
  await t.unlock(OTHER_PASS);
  return t;
}
const clone = <T>(value: T): T => JSON.parse(JSON.stringify(value)) as T;
/** Cambia el primer carácter base64 por otro válido: mismo largo, otro contenido. */
const flip = (b64: string): string => (b64[0] === 'A' ? 'B' : 'A') + b64.slice(1);

async function expectRejected(t: SecureStore, text: string, pass: string, reason: string): Promise<void> {
  const before = await t.keys();
  const error: unknown = await t.importEncrypted(text, pass, { overwrite: true }).then(() => null, e => e as unknown);
  expect(error, `debe rechazar (${reason})`).toBeInstanceOf(InvalidBackupError);
  expect((error as InvalidBackupError).reason).toBe(reason);
  expect(await t.keys(), 'un rechazo no escribe nada').toEqual(before);
}

describe('copia cifrada v2', () => {
  it('la copia trae cabecera KDF, verificación y manifiesto, y ningún texto en claro', async () => {
    const backup = await sourceBackup();
    expect(Object.keys(backup).sort()).toEqual(['check', 'exportedAt', 'format', 'integrity', 'kdf', 'records']);
    expect(backup.format).toBe('calify-fit-encrypted-v2');
    expect(backup.kdf).toEqual({ name: 'PBKDF2', hash: 'SHA-256', iterations: 600_000, salt: expect.stringMatching(/^[0-9a-f]{32}$/) });
    for (const blob of [backup.check, backup.integrity]) {
      expect(blob.iv).toMatch(/^[A-Za-z0-9+/]{16}$/);
      expect(blob.data).toMatch(/^[A-Za-z0-9+/]+={0,2}$/);
    }
    expect(backup.records.map(r => r.key)).toEqual(['activity:2026-11-10', 'journal', 'weights']);
    expect(JSON.stringify(backup)).not.toContain('nota del respaldo');
  });
});

describe('importEncrypted: ida y vuelta', () => {
  it('restaura en otro espacio, con otra contraseña, y deja los datos legibles tras bloquear', async () => {
    const backup = await sourceBackup();
    const t = await target();
    const result = await t.importEncrypted(JSON.stringify(backup, null, 2), PASS);
    expect(result).toEqual({ imported: ['activity:2026-11-10', 'journal', 'weights'], skipped: [], integrityVerified: true });
    expect(await t.get('journal', null)).toEqual([{ note: 'nota del respaldo' }]);
    expect(await t.get('weights', null)).toEqual([{ weightKg: 90 }]);
    expect(await t.get('activity:2026-11-10', null)).toEqual({ steps: 1200, walkMinutes: 15 });
    t.lock();
    await expect(t.unlock(PASS), 'la contraseña del destino no cambia').rejects.toBeInstanceOf(WrongPassphraseError);
    await t.unlock(OTHER_PASS);
    expect(await t.get('journal', null)).toEqual([{ note: 'nota del respaldo' }]);
  });

  it('restaura en el mismo espacio después de borrarlo todo', async () => {
    const s = fresh();
    await s.unlock(PASS);
    await s.set('food', [{ description: 'pollo' }]);
    const text = JSON.stringify(await s.exportEncrypted());
    await s.eraseAll();
    await s.unlock(PASS);
    expect(await s.keys()).toEqual([]);
    expect((await s.importEncrypted(text, PASS)).imported).toEqual(['food']);
    expect(await s.get('food', null)).toEqual([{ description: 'pollo' }]);
  });

  it('una copia sin registros es válida y no escribe nada', async () => {
    const s = fresh();
    await s.unlock(PASS);
    const text = JSON.stringify(await s.exportEncrypted());
    const t = await target();
    expect(await t.importEncrypted(text, PASS)).toEqual({ imported: [], skipped: [], integrityVerified: true });
    expect(await t.keys()).toEqual([]);
  });

  it('exige el espacio desbloqueado', async () => {
    const backup = await sourceBackup();
    const t = await target();
    t.lock();
    await expect(t.importEncrypted(JSON.stringify(backup), PASS)).rejects.toBeInstanceOf(LockedError);
  });
});

describe('importEncrypted: no sobrescribe sin confirmación', () => {
  it('sin overwrite conserva lo que ya existe y solo agrega lo que falta', async () => {
    const backup = await sourceBackup();
    const t = await target();
    await t.set('journal', [{ note: 'nota local' }]);
    await t.set('profile', { displayName: 'Ana' });
    const result = await t.importEncrypted(JSON.stringify(backup), PASS);
    expect(result).toEqual({ imported: ['activity:2026-11-10', 'weights'], skipped: ['journal'], integrityVerified: true });
    expect(await t.get('journal', null)).toEqual([{ note: 'nota local' }]);
    expect(await t.get('weights', null)).toEqual([{ weightKg: 90 }]);
    expect(await t.get('profile', null)).toEqual({ displayName: 'Ana' });
  });

  it('overwrite: false explícito se comporta igual que omitirlo', async () => {
    const backup = await sourceBackup();
    const t = await target();
    await t.set('weights', [{ weightKg: 70 }]);
    const result = await t.importEncrypted(JSON.stringify(backup), PASS, { overwrite: false });
    expect(result.skipped).toEqual(['weights']);
    expect(await t.get('weights', null)).toEqual([{ weightKg: 70 }]);
  });

  it('con overwrite reemplaza lo que está en la copia y no borra lo que la copia no trae', async () => {
    const backup = await sourceBackup();
    const t = await target();
    await t.set('journal', [{ note: 'nota local' }]);
    await t.set('profile', { displayName: 'Ana' });
    const result = await t.importEncrypted(JSON.stringify(backup), PASS, { overwrite: true });
    expect(result).toEqual({ imported: ['activity:2026-11-10', 'journal', 'weights'], skipped: [], integrityVerified: true });
    expect(await t.get('journal', null)).toEqual([{ note: 'nota del respaldo' }]);
    expect(await t.get('profile', null)).toEqual({ displayName: 'Ana' });
    expect(await t.keys()).toEqual(['activity:2026-11-10', 'journal', 'profile', 'weights']);
  });
});

describe('importEncrypted: contraseña incorrecta', () => {
  it('v2: lanza WrongPassphraseError y no escribe nada', async () => {
    const backup = await sourceBackup();
    const t = await target();
    await t.set('profile', { displayName: 'Ana' });
    await expect(t.importEncrypted(JSON.stringify(backup), 'no-es-la-contraseña', { overwrite: true })).rejects.toBeInstanceOf(WrongPassphraseError);
    await expect(t.importEncrypted(JSON.stringify(backup), '', { overwrite: true })).rejects.toBeInstanceOf(WrongPassphraseError);
    expect(await t.keys()).toEqual(['profile']);
  });

  it('v1: si no abre ningún registro es la contraseña', async () => {
    const t = await target();
    await expect(t.importEncrypted(V1_BACKUP, 'no-es-la-contraseña', { overwrite: true })).rejects.toBeInstanceOf(WrongPassphraseError);
    expect(await t.keys()).toEqual([]);
  });
});

describe('importEncrypted: copias antiguas (v1, 310 000 iteraciones)', () => {
  it('lee una copia real de la versión anterior y avisa que no pudo comprobar que esté completa', async () => {
    const t = await target();
    const result = await t.importEncrypted(V1_BACKUP, V1_PASS);
    expect(result).toEqual({ imported: ['activity:2026-11-01', 'journal', 'weights'], skipped: [], integrityVerified: false });
    expect(await t.get('journal', null)).toEqual(V1_JOURNAL);
    expect(await t.get('weights', null)).toEqual([{ id: 'w1', date: '2026-11-01', weightKg: 81.5 }]);
    expect(await t.get('activity:2026-11-01', null)).toEqual({ steps: 4200, walkMinutes: 35 });
  });

  it('v1 con un registro alterado o movido a otra clave se rechaza entera', async () => {
    const t = await target();
    const altered = JSON.parse(V1_BACKUP) as { records: { key: string; iv: string; data: string }[] };
    altered.records[1]!.data = flip(altered.records[1]!.data);
    await expectRejected(t, JSON.stringify(altered), V1_PASS, 'tampered');
    const moved = JSON.parse(V1_BACKUP) as { records: { key: string; iv: string; data: string }[] };
    moved.records[1]!.key = 'food';
    await expectRejected(t, JSON.stringify(moved), V1_PASS, 'tampered');
  });

  it('v1 sin registros se rechaza: no hay con qué verificar la contraseña', async () => {
    const t = await target();
    const empty = JSON.parse(V1_BACKUP) as { records: unknown[] };
    empty.records = [];
    await expectRejected(t, JSON.stringify(empty), V1_PASS, 'empty');
  });
});

describe('importEncrypted: integridad del conjunto (v2)', () => {
  it('rechaza una copia a la que le quitaron, agregaron o cambiaron registros', async () => {
    const backup = await sourceBackup();
    const t = await target();

    const removed = clone(backup);
    removed.records.pop();
    await expectRejected(t, JSON.stringify(removed), PASS, 'tampered');

    const duplicated = clone(backup);
    duplicated.records.push({ ...duplicated.records[0]!, key: 'copia' });
    await expectRejected(t, JSON.stringify(duplicated), PASS, 'tampered');

    const flipped = clone(backup);
    flipped.records[0]!.data = flip(flipped.records[0]!.data);
    await expectRejected(t, JSON.stringify(flipped), PASS, 'tampered');

    const swapped = clone(backup);
    [swapped.records[0]!.data, swapped.records[1]!.data] = [swapped.records[1]!.data, swapped.records[0]!.data];
    [swapped.records[0]!.iv, swapped.records[1]!.iv] = [swapped.records[1]!.iv, swapped.records[0]!.iv];
    await expectRejected(t, JSON.stringify(swapped), PASS, 'tampered');
  });

  it('rechaza un manifiesto alterado, uno de otra copia y una fecha de cabecera cambiada', async () => {
    const backup = await sourceBackup();
    const t = await target();

    const badManifest = clone(backup);
    badManifest.integrity.data = flip(badManifest.integrity.data);
    await expectRejected(t, JSON.stringify(badManifest), PASS, 'tampered');

    const redated = clone(backup);
    redated.exportedAt = '2020-01-01T00:00:00.000Z';
    await expectRejected(t, JSON.stringify(redated), PASS, 'tampered');

    // Manifiesto válido de una copia más vieja del mismo espacio, pegado sobre registros nuevos.
    const s = fresh();
    await s.unlock(PASS);
    await s.set('journal', [{ note: 'v1' }]);
    const older = await s.exportEncrypted();
    await s.set('journal', [{ note: 'v2' }]);
    const newer = await s.exportEncrypted();
    const mixed = clone(newer);
    mixed.integrity = older.integrity;
    mixed.exportedAt = older.exportedAt;
    await expectRejected(t, JSON.stringify(mixed), PASS, 'tampered');
  });

  it('el orden de los registros en el archivo no importa', async () => {
    const backup = await sourceBackup();
    const reordered = clone(backup);
    reordered.records.reverse();
    const t = await target();
    expect((await t.importEncrypted(JSON.stringify(reordered), PASS)).imported).toEqual(['activity:2026-11-10', 'journal', 'weights']);
  });
});

describe('importEncrypted: validación estricta del formato', () => {
  it('rechaza archivos truncados o que no son JSON', async () => {
    const text = JSON.stringify(await sourceBackup());
    const t = await target();
    for (const bad of [text.slice(0, text.length - 1), text.slice(0, Math.floor(text.length / 2)), '', 'no es json', '\u0000\u0001']) {
      await expectRejected(t, bad, PASS, 'not-json');
    }
  });

  it('rechaza una versión desconocida y la copia sin cifrar', async () => {
    const backup = await sourceBackup();
    const t = await target();
    await expectRejected(t, JSON.stringify({ ...backup, format: 'calify-fit-encrypted-v3' }), PASS, 'unknown-format');
    await expectRejected(t, JSON.stringify({ format: 'calify-fit-local-v1', exportedAt: backup.exportedAt, data: {} }), PASS, 'unknown-format');
  });

  it('rechaza JSON válido con otra forma', async () => {
    const backup = await sourceBackup();
    const t = await target();
    const mutate = (fn: (b: Record<string, any>) => void): string => { const b = clone(backup) as unknown as Record<string, any>; fn(b); return JSON.stringify(b); };
    const cases: [string, string][] = [
      ['null', 'null'],
      ['arreglo', '[]'],
      ['número', '42'],
      ['sin format', mutate(b => { delete b.format; })],
      ['format no texto', mutate(b => { b.format = 2; })],
      ['propiedad extra', mutate(b => { b.extra = 1; })],
      ['sin check', mutate(b => { delete b.check; })],
      ['sin integrity', mutate(b => { delete b.integrity; })],
      ['exportedAt no fecha', mutate(b => { b.exportedAt = 'ayer'; })],
      ['kdf ausente', mutate(b => { b.kdf = null; })],
      ['kdf con otro algoritmo', mutate(b => { b.kdf.name = 'scrypt'; })],
      ['kdf con otro hash', mutate(b => { b.kdf.hash = 'SHA-1'; })],
      ['kdf con propiedad extra', mutate(b => { b.kdf.memory = 1; })],
      ['iteraciones bajo el mínimo', mutate(b => { b.kdf.iterations = 99_999; })],
      ['iteraciones sobre el máximo', mutate(b => { b.kdf.iterations = 2_000_001; })],
      ['iteraciones decimales', mutate(b => { b.kdf.iterations = 600_000.5; })],
      ['iteraciones como texto', mutate(b => { b.kdf.iterations = '600000'; })],
      ['sal corta', mutate(b => { b.kdf.salt = 'abcd'; })],
      ['sal no hexadecimal', mutate(b => { b.kdf.salt = 'z'.repeat(32); })],
      ['records no es arreglo', mutate(b => { b.records = {}; })],
      ['registro no objeto', mutate(b => { b.records[0] = 'x'; })],
      ['registro con propiedad extra', mutate(b => { b.records[0].extra = 1; })],
      ['clave vacía', mutate(b => { b.records[0].key = ''; })],
      ['clave con caracteres fuera de lista', mutate(b => { b.records[0].key = 'a/b'; })],
      ['clave larga', mutate(b => { b.records[0].key = 'k'.repeat(65); })],
      ['clave reservada check', mutate(b => { b.records[0].key = 'check'; })],
      ['clave reservada kdf', mutate(b => { b.records[0].key = 'kdf'; })],
      ['clave __proto__', mutate(b => { b.records[0].key = '__proto__'; })],
      ['clave repetida', mutate(b => { b.records[1].key = b.records[0].key; })],
      ['iv de otro largo', mutate(b => { b.records[0].iv = 'AAAA'; })],
      ['iv no base64', mutate(b => { b.records[0].iv = '****************'; })],
      ['data no base64', mutate(b => { b.records[0].data = 'no es base64 !!'; })],
      ['data más corta que la etiqueta', mutate(b => { b.records[0].data = 'AAAA'; })],
      ['check sin iv', mutate(b => { delete b.check.iv; })],
      ['integrity no objeto', mutate(b => { b.integrity = 'x'; })],
    ];
    for (const [name, text] of cases) {
      const error: unknown = await t.importEncrypted(text, PASS, { overwrite: true }).then(() => null, e => e as unknown);
      expect(error, name).toBeInstanceOf(InvalidBackupError);
      expect((error as InvalidBackupError).reason, name).toBe('invalid-structure');
    }
    expect(await t.keys()).toEqual([]);
  });

  it('v1 no admite los campos de v2', async () => {
    const t = await target();
    const withCheck = { ...(JSON.parse(V1_BACKUP) as Record<string, unknown>), check: { iv: 'AAAAAAAAAAAAAAAA', data: 'A'.repeat(24) } };
    await expectRejected(t, JSON.stringify(withCheck), V1_PASS, 'invalid-structure');
  });

  it('rechaza por tamaño antes de analizar, y por cantidad de registros', async () => {
    const t = await target();
    expect(MAX_IMPORT_BYTES).toBe(5 * 1024 * 1024);
    expect(MAX_IMPORT_RECORDS).toBe(5000);
    // No es JSON: si se analizara antes de medir, el motivo sería 'not-json'.
    await expectRejected(t, 'x'.repeat(MAX_IMPORT_BYTES + 1), PASS, 'too-large');
    const backup = await sourceBackup();
    const many = clone(backup);
    many.records = Array.from({ length: MAX_IMPORT_RECORDS + 1 }, (_, i) => ({ ...backup.records[0]!, key: `k${i}` }));
    await expectRejected(t, JSON.stringify(many), PASS, 'invalid-structure');
  });

  it('los mensajes de error no llevan datos del archivo ni la contraseña', async () => {
    const backup = await sourceBackup();
    const t = await target();
    const flipped = clone(backup);
    flipped.records[0]!.data = flip(flipped.records[0]!.data);
    const errors: unknown[] = [];
    for (const [text, pass] of [[JSON.stringify(flipped), PASS], [JSON.stringify(backup), 'clave-secreta-equivocada'], ['{"format":"x-SECRETO"}', PASS]] as const) {
      errors.push(await t.importEncrypted(text, pass).then(() => null, e => e as unknown));
    }
    for (const error of errors) {
      expect(error).toBeInstanceOf(Error);
      const message = (error as Error).message;
      expect(message).not.toContain('clave-secreta-equivocada');
      expect(message).not.toContain('SECRETO');
      expect(message).not.toContain(backup.kdf.salt);
      expect(message).toMatch(/^[A-ZÁÉÍÓÚ]/);
    }
  });
});
````

Verificación:
- Rojo: `bash $S/verificar.sh fix-promesa-boveda 3 --rojo 'export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH; npx vitest run tests/secure-import.test.ts'`
  Esperado: fallan los 22 tests; el motivo dominante es `TypeError: t.importEncrypted is not a function`, más `expected [ 'exportedAt', 'format', 'kdf', … ] to deeply equal [ 'check', 'exportedAt', … ]` en el primero y `expected undefined to be 5242880` en el de tamaño.
- Verde: `bash $S/verificar.sh fix-promesa-boveda 3 'export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH; npx vitest run'` → al menos **137 passed**, 0 failed (este archivo tarda ~20 s: deriva muchas claves de 600 000 iteraciones).
- `bash $S/verificar.sh fix-promesa-boveda 3 'export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH; npm run check'` → `0 errors`.
- `bash $S/verificar.sh fix-promesa-boveda 3 'export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH; npm run build && npx playwright test e2e/cifrado.e2e.ts'` → al menos **5 passed**.

Criterios de aceptación:
- Los 22 tests de `tests/secure-import.test.ts` pasan sin modificar el archivo.
- `importEncrypted` no escribe nada cuando rechaza (lo comprueba `expectRejected` en cada caso).
- Los mensajes de error son exactamente los de la tabla y no incluyen datos del archivo ni la contraseña.
- No hay `console.` nuevo en `src/services/secureStore.ts`.

## Tarea 4

**Restaurar la copia cifrada desde Mis metas.**

Archivos:
- `tests/backup-ui.test.ts` (nuevo).
- `e2e/restaurar.e2e.ts` (nuevo).
- `src/lib/backup.ts` (nuevo).
- `src/context/AppContext.tsx` (modificar).
- `src/components/views/Goals.tsx` (modificar).
- `src/styles/global.css` (agregar al final).

Contrato:
- `src/lib/backup.ts`: `export function describeImport(result: ImportResult): string` — el resultado en texto, sin nombrar claves internas (los textos exactos están en el test).
- `AppContext`: nuevo miembro `importEncrypted:(text:string,passphrase:string,overwrite:boolean)=>Promise<ImportResult>`. Llama a `secureStore.importEncrypted(text,passphrase,{overwrite})`, **recarga el estado de salud desde el espacio** y devuelve el resultado. Para recargar, el cuerpo de lectura que hoy vive dentro de `unlock` (`AppContext.tsx:45-63`) se extrae a un `useCallback` llamado `cargar`, que usan `unlock` y `importEncrypted`. El comportamiento de `unlock` no cambia.
- `Goals.tsx`: bloque nuevo «Restaurar una copia cifrada», entre «Copias de tus datos» y «Cambiar contraseña», dentro del mismo panel. Mide `importFile.size` contra `MAX_IMPORT_BYTES` **antes** de `importFile.text()`. Al terminar bien: muestra `describeImport(result)` con `role="status"`, vacía la contraseña, desmarca la casilla y limpia el archivo. Al fallar: muestra `err.message` en `#import-error` (`role="alert"`), sin tocar los datos.
- Accesibilidad: cada control con su `<label>`; el archivo y la contraseña llevan `aria-describedby="import-error"` cuando hay error; el botón se deshabilita mientras trabaja y dice «Restaurando…»; todo alcanzable con Tab en orden archivo → contraseña → casilla → botón; foco visible; área táctil ≥ 24 × 24 px (los controles miden 44 px de alto).

`src/lib/backup.ts` (completo):

````ts
import type { ImportResult } from '../services/secureStore';

/** Resultado de una restauración, en texto para la persona: cuánto entró, qué no se tocó y con qué garantía. */
export function describeImport(result: ImportResult): string {
  const imported = result.imported.length;
  const skipped = result.skipped.length;
  const parts: string[] = [];
  if (imported === 0 && skipped === 0) parts.push('La copia no traía registros: no cambió nada.');
  else parts.push(`Copia restaurada: ${imported} ${imported === 1 ? 'registro' : 'registros'}.`);
  if (skipped > 0) parts.push(`${skipped} ya ${skipped === 1 ? 'existía' : 'existían'} en este dispositivo y no se ${skipped === 1 ? 'modificó' : 'modificaron'}: marca «Reemplazar los datos de este dispositivo» y restaura de nuevo si quieres reemplazarlos.`);
  if (!result.integrityVerified) parts.push('Esta copia es de un formato anterior: no se pudo comprobar que esté completa.');
  return parts.join(' ');
}
````

Reemplazos exactos en `src/context/AppContext.tsx` (aplicados a la base dan la versión probada):

1. Línea 6 — buscar (aparece una sola vez en el archivo):

````text
 {EncryptedExport, PlainExport} from '../services/secureStor
````

   y dejar:

````text
 {EncryptedExport, PlainExport, ImportResult} from '../services/secureStor
````

2. Línea 25 — buscar (aparece una sola vez en el archivo):

````text
lain:()=>Promise<PlainExport>;
````

   y dejar:

````text
lain:()=>Promise<PlainExport>;importEncrypted:(text:string,passphrase:string,overwrite:boolean)=>Promise<ImportResult>;
````

3. Línea 42 — buscar (aparece una sola vez en el archivo):

````text
 const unlock=useCallback(async(passphrase:string)=>{
  await secureStore.unlock(passphrase);
  if(typeof localStorage!=='undefined')await secureStore.migrateLegacy(localStorage);
````

   y dejar:

````text
 // Lee del espacio ya desbloqueado todo el estado de salud: lo usan el desbloqueo y la restauración de una copia.
 const cargar=useCallback(async()=>{
````

4. Insertar después de la línea 63 (la que empieza con `  setDashboard(d=>({...d,steps:actividad.steps,walkMinutes:a`):

````text
 },[setDashboard]);
 const unlock=useCallback(async(passphrase:string)=>{
  await secureStore.unlock(passphrase);
  if(typeof localStorage!=='undefined')await secureStore.migrateLegacy(localStorage);
  await cargar();
````

5. Línea 66 — buscar (aparece una sola vez en el archivo):

````text
 },[refresh,setDashboard]);
````

   y dejar:

````text
 },[cargar,refresh]);
 const importEncrypted=useCallback(async(text:string,passphrase:string,overwrite:boolean)=>{
  const result=await secureStore.importEncrypted(text,passphrase,{overwrite});
  await cargar();
  void refresh();
  return result;
 },[cargar,refresh]);
````

6. Línea 76 — buscar (aparece una sola vez en el archivo):

````text
se,exportEncrypted,exportPlain};
````

   y dejar:

````text
se,exportEncrypted,exportPlain,importEncrypted};
````

7. Línea 96 — buscar (aparece una sola vez en el archivo):

````text
se,exportEncrypted,exportPlain}=esp;
````

   y dejar:

````text
se,exportEncrypted,exportPlain,importEncrypted}=esp;
````

8. Línea 135 — buscar (aparece una sola vez en el archivo):

````text
se,exportEncrypted,exportPlain}}>{children}</Context.Provide
````

   y dejar:

````text
se,exportEncrypted,exportPlain,importEncrypted}}>{children}</Context.Provide
````

Así queda el tramo de `useEspacioSeguro` (las líneas largas que no cambian van abreviadas con «…»):

````tsx
 // Lee del espacio ya desbloqueado todo el estado de salud: lo usan el desbloqueo y la restauración de una copia.
 const cargar=useCallback(async()=>{
  const [perfilGuardado,diarioGuardado,comidas,pauta,habitos,peso,actividad,pausasGuardadas]=await Promise.all([
   secureStore.get<unknown>('profile',null),
   secureStore.get<unknown>('journal',[]),
   secureStore.get<FoodLog[]>('food',[]),
   secureStore.get<NutritionPlan>('nutritionPlan',mockPlan),
   secureStore.get<HabitEntry[]>('habits',[]),
   secureStore.get<WeightEntry[]>('weights',[]),
   secureStore.get<{steps:number;walkMinutes:number}>(`activity:${todayLocal()}`,{steps:0,walkMinutes:0}),
   secureStore.get<unknown>('panicEvents',null),
  ]);
  // Antes de este historial el demo solo guardaba la última pausa: se conserva como primer evento.
  const pausas=normalizePanicEvents(pausasGuardadas??[await secureStore.get<unknown>('lastPanic',null)]);
  const perfil=normalizeProfile(perfilGuardado);const diario=normalizeJournal(diarioGuardado);
  setProfile(perfil);setJournal(diario);setFood(comidas);setNutritionPlan(pauta);setHabits(habitos);setWeights(peso);setPanicEvents(pausas);
  // Minutos de caminata de cada día guardado (activity:<fecha>): la proyección de Mis metas los promedia.
  const caminatas:Record<string,number>={};
  for(const clave of (await secureStore.keys()).filter(k=>k.startsWith('activity:'))){const registro=await secureStore.get<{walkMinutes?:unknown}|null …(línea sin cambios)…
  setWalkMinutesByDate(caminatas);
  setDashboard(d=>({...d,steps:actividad.steps,walkMinutes:actividad.walkMinutes,stepGoal:perfil?.clinicianStepTarget??d.stepGoal}));
 },[setDashboard]);
 const unlock=useCallback(async(passphrase:string)=>{
  await secureStore.unlock(passphrase);
  if(typeof localStorage!=='undefined')await secureStore.migrateLegacy(localStorage);
  await cargar();
  setInitialized(true);setLocked(false);
  void refresh();
 },[cargar,refresh]);
 const importEncrypted=useCallback(async(text:string,passphrase:string,overwrite:boolean)=>{
  const result=await secureStore.importEncrypted(text,passphrase,{overwrite});
  await cargar();
  void refresh();
  return result;
 },[cargar,refresh]);
 const lockNow=useCallback(()=>{
  secureStore.lock();
  setProfile(null);setJournal([]);setFood([]);setNutritionPlan(mockPlan);setHabits([]);setWeights([]);setPanicEvents([]);setWalkMinutesByDate({});
  setDashboard(()=>defaultDashboard);
  setLocked(true);
 },[setDashboard]);
 const changePassphrase=useCallback(async(current:string,next:string)=>{await secureStore.changePassphrase(current,next);},[]);
 const exportEncrypted=useCallback(()=>secureStore.exportEncrypted(),[]);
 const exportPlain=useCallback(()=>secureStore.exportPlain(),[]);
 return {locked,setLocked,initialized,setInitialized,profile,setProfile,weights,setWeights,journal,setJournal,food,setFood,nutritionPlan,setNutritionP …(línea sin cambios)…
````

Reemplazos exactos en `src/components/views/Goals.tsx`:

1. Línea 1 — buscar (aparece una sola vez en el archivo):

````text
import React,{useState,useMemo} from 'react';
````

   y dejar:

````text
import React,{useState,useMemo,useRef} from 'react';
````

2. Línea 2 — buscar (aparece una sola vez en el archivo):

````text
,RefreshCw,Target,TrendingDown} from 'lucide-react';
````

   y dejar:

````text
,RefreshCw,Target,TrendingDown,Upload} from 'lucide-react';
````

3. Línea 9 — buscar (aparece una sola vez en el archivo):

````text
export function Goals({openAuth}:{openAuth?:()=>void}={}){const {profile,weights,addWeight,settings,saveSettings,eraseDemo,session,signOut,exportEncrypted,exportPlain,changePassphrase,walkMinutesByDate}=useApp();const [newWeight,setNewWeight]=useState('');const [url,setUrl]=useState(settings.apiUrl);const [mode,setMode]=useState(settings.mode);const [saved,setSaved]=useState(false);
````

   y dejar:

````text
import {InvalidBackupError,MAX_IMPORT_BYTES} from '../../services/secureStore';
import {describeImport} from '../../lib/backup';
export function Goals({openAuth}:{openAuth?:()=>void}={}){const {profile,weights,addWeight,settings,saveSettings,eraseDemo,session,signOut,exportEncrypted,exportPlain,importEncrypted,changePassphrase,walkMinutesByDate}=useApp();const [newWeight,setNewWeight]=useState('');const [url,setUrl]=useState(settings.apiUrl);const [mode,setMode]=useState(settings.mode);const [saved,setSaved]=useState(false);
````

4. Insertar después de la línea 12 (la que empieza con ` const [passError,setPassError]=useState('');const [passMsg,`):

````text
 const [importFile,setImportFile]=useState<File|null>(null);const [importPass,setImportPass]=useState('');const [importOverwrite,setImportOverwrite]=useState(false);
 const [importError,setImportError]=useState('');const [importMsg,setImportMsg]=useState('');const [importBusy,setImportBusy]=useState(false);const importFileRef=useRef<HTMLInputElement>(null);
````

5. Insertar después de la línea 28 (la que empieza con `  catch(err){setPassError(err instanceof Error?err.message:'`):

````text
 const restore=async(e:React.SyntheticEvent<HTMLFormElement>)=>{e.preventDefault();setImportError('');setImportMsg('');
  if(!importFile){setImportError('Elige el archivo de la copia cifrada.');return;}
  setImportBusy(true);
  try{if(importFile.size>MAX_IMPORT_BYTES)throw new InvalidBackupError('too-large');
   const result=await importEncrypted(await importFile.text(),importPass,importOverwrite);
   setImportMsg(describeImport(result));setImportPass('');setImportOverwrite(false);setImportFile(null);if(importFileRef.current)importFileRef.current.value='';}
  catch(err){setImportError(err instanceof Error?err.message:'No se pudo restaurar la copia.');}
  finally{setImportBusy(false);}};
````

6. Insertar después de la línea 37 (la que empieza con ` <div className="export-block"><h3>Copias de tus datos</h3><`):

````text
 <div className="export-block"><h3>Restaurar una copia cifrada</h3><p className="micro muted">Elige un archivo «calify-fit-cifrado-….json» y escribe la contraseña que tenía el espacio cuando se creó esa copia. La restauración solo cambia los datos de este dispositivo y, si no marcas la casilla, no reemplaza nada de lo que ya tienes.</p><form className="password-form restore-form" onSubmit={restore}><label>Archivo de la copia cifrada<input ref={importFileRef} type="file" accept="application/json,.json" required onChange={e=>setImportFile(e.target.files?.[0]??null)} aria-describedby={importError?'import-error':undefined}/></label><label>Contraseña de la copia<input type="password" autoComplete="off" required value={importPass} onChange={e=>setImportPass(e.target.value)} aria-describedby={importError?'import-error':undefined}/></label><label className="check-row"><input type="checkbox" checked={importOverwrite} onChange={e=>setImportOverwrite(e.target.checked)}/><span>Reemplazar los datos de este dispositivo que también estén en la copia</span></label><p id="import-error" role="alert" className={importError?'error-line':'lock-alert'}>{importError}</p><button type="submit" className="btn btn-outline" disabled={importBusy}><Upload size={15}/> {importBusy?'Restaurando…':'Restaurar copia'}</button></form>{importMsg&&<p className="ok-line" role="status">{importMsg}</p>}</div>
````

Agregar al final de `src/styles/global.css` (después de la línea 153; no se modifica ninguna regla existente):

````css
/* Restaurar una copia cifrada: reutiliza .password-form; la casilla va en fila y el error y el botón ocupan la fila completa */
.restore-form{align-items:start}
.restore-form .check-row{flex-direction:row;align-items:center;gap:10px;min-height:44px;margin-top:22px}
.restore-form input[type=file]{background:#131923;border:1px solid #35404d;color:#f2f8f8;border-radius:9px;padding:8px;width:100%;min-height:44px;font-size:.78rem}
.restore-form input[type=file]::file-selector-button{font:inherit;font-weight:800;font-size:.72rem;color:#dce6e8;background:rgba(24,30,39,.65);border:1px solid #353f4d;border-radius:8px;padding:6px 10px;margin-right:10px;cursor:pointer}
.restore-form .check-row input{width:20px;height:20px;margin:0;flex-shrink:0}
.restore-form [role=alert],.restore-form .btn{grid-column:1/-1}
@media(max-width:680px){.restore-form .check-row{margin-top:0}}
````

Test de aceptación 1, `tests/backup-ui.test.ts` (completo):

````ts
import { describe, it, expect } from 'vitest';
import { readFileSync } from 'node:fs';
import { describeImport } from '../src/lib/backup';

const read = (path: string) => readFileSync(path, 'utf8');

describe('describeImport: el resultado de la restauración, en texto', () => {
  it('cuenta lo restaurado en singular y plural', () => {
    expect(describeImport({ imported: ['journal'], skipped: [], integrityVerified: true })).toBe('Copia restaurada: 1 registro.');
    expect(describeImport({ imported: ['journal', 'weights'], skipped: [], integrityVerified: true })).toBe('Copia restaurada: 2 registros.');
  });

  it('dice cuántos registros ya existían y no se tocaron, y cómo reemplazarlos', () => {
    expect(describeImport({ imported: ['journal'], skipped: ['profile'], integrityVerified: true }))
      .toBe('Copia restaurada: 1 registro. 1 ya existía en este dispositivo y no se modificó: marca «Reemplazar los datos de este dispositivo» y restaura de nuevo si quieres reemplazarlos.');
    expect(describeImport({ imported: [], skipped: ['profile', 'journal'], integrityVerified: true }))
      .toBe('Copia restaurada: 0 registros. 2 ya existían en este dispositivo y no se modificaron: marca «Reemplazar los datos de este dispositivo» y restaura de nuevo si quieres reemplazarlos.');
  });

  it('avisa cuando la copia es de un formato anterior y no se pudo comprobar que esté completa', () => {
    expect(describeImport({ imported: ['journal'], skipped: [], integrityVerified: false }))
      .toBe('Copia restaurada: 1 registro. Esta copia es de un formato anterior: no se pudo comprobar que esté completa.');
  });

  it('una copia vacía se dice tal cual', () => {
    expect(describeImport({ imported: [], skipped: [], integrityVerified: true })).toBe('La copia no traía registros: no cambió nada.');
  });

  it('no nombra las claves internas de los registros', () => {
    const text = describeImport({ imported: ['activity:2026-11-10'], skipped: ['nutritionPlan'], integrityVerified: false });
    expect(text).not.toContain('activity');
    expect(text).not.toContain('nutritionPlan');
  });
});

describe('cableado de la restauración en Mis metas', () => {
  const goals = read('src/components/views/Goals.tsx');
  it('el formulario tiene etiquetas, error en texto con role="alert" y estado con role="status"', () => {
    expect(goals).toContain('Restaurar una copia cifrada');
    expect(goals).toContain('<label>Archivo de la copia cifrada<input');
    expect(goals).toContain('<label>Contraseña de la copia<input');
    expect(goals).toContain('Reemplazar los datos de este dispositivo que también estén en la copia');
    expect(goals).toContain('<p id="import-error" role="alert"');
    expect(goals).toContain("aria-describedby={importError?'import-error':undefined}");
    expect(goals).toContain('role="status">{importMsg}');
    expect(goals).toContain('describeImport(');
  });
  it('mide el archivo antes de leerlo y no usa innerHTML', () => {
    expect(goals).toContain('MAX_IMPORT_BYTES');
    expect(goals.indexOf('importFile.size>MAX_IMPORT_BYTES')).toBeGreaterThan(-1);
    expect(goals.indexOf('importFile.size>MAX_IMPORT_BYTES')).toBeLessThan(goals.indexOf('importFile.text()'));
    expect(goals).not.toContain('dangerouslySetInnerHTML');
  });
  it('el contexto recarga los datos después de restaurar', () => {
    const context = read('src/context/AppContext.tsx');
    expect(context).toContain('secureStore.importEncrypted(text,passphrase,{overwrite})');
    expect(context).toContain('importEncrypted:(text:string,passphrase:string,overwrite:boolean)=>Promise<ImportResult>');
  });
});
````

Test de aceptación 2, `e2e/restaurar.e2e.ts` (completo):

````ts
import { readFile } from 'node:fs/promises';
import AxeBuilder from '@axe-core/playwright';
import { test, expect, type Page } from '@playwright/test';
import { NAME, NOTE, PASS, completeOnboarding, createSpace, expectFocusRing, goTo, lockButton, openFresh, saveJournal, secureRecordKeys, tabTo, unlockSpace } from './support/app';

const OTHER_PASS = 'otra-clave-e2e-segura-2';
const OTHER_NAME = 'Renata';
const WCAG = ['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa', 'wcag22aa'];

const fileField = (page: Page) => page.getByLabel('Archivo de la copia cifrada');
const backupPass = (page: Page) => page.getByLabel('Contraseña de la copia');
const overwrite = (page: Page) => page.getByLabel('Reemplazar los datos de este dispositivo que también estén en la copia');
const restoreButton = (page: Page) => page.getByRole('button', { name: 'Restaurar copia' });
const restoreError = (page: Page) => page.locator('#import-error');
const restoreStatus = (page: Page) => page.getByRole('status').filter({ hasText: /Copia restaurada|no traía registros/ });
const profileName = (page: Page) => page.locator('.profile-summary div', { hasText: 'Nombre' }).locator('dd');

/** Crea un espacio con diario, exporta la copia cifrada y devuelve su contenido. */
async function exportBackup(page: Page): Promise<string> {
  await openFresh(page);
  await saveJournal(page, NOTE, 'Motivación');
  await goTo(page, 'Mis metas');
  const [download] = await Promise.all([page.waitForEvent('download'), page.getByRole('button', { name: 'Exportar copia cifrada' }).click()]);
  return readFile(await download.path(), 'utf8');
}

/** Borra todo lo local y deja un espacio nuevo, con otra contraseña y otro nombre, en Mis metas. */
async function startOver(page: Page): Promise<void> {
  page.once('dialog', dialog => { void dialog.accept(); });
  await page.getByRole('button', { name: 'Eliminar mis datos locales' }).click();
  await createSpace(page, OTHER_PASS);
  await completeOnboarding(page, OTHER_NAME);
  await goTo(page, 'Mis metas');
}

async function restore(page: Page, content: string, pass: string): Promise<void> {
  await fileField(page).setInputFiles({ name: 'calify-fit-cifrado-2026-11-14.json', mimeType: 'application/json', buffer: Buffer.from(content, 'utf8') });
  await backupPass(page).fill(pass);
  await restoreButton(page).click();
}

test.describe('restaurar una copia cifrada', () => {
  test('exportar → borrar → restaurar en un espacio nuevo, sin reemplazar nada sin confirmación', async ({ page }) => {
    test.setTimeout(180_000);
    const backup = await exportBackup(page);
    expect(backup).not.toContain(NOTE);
    await startOver(page);
    await expect(profileName(page)).toHaveText(OTHER_NAME);

    // Contraseña equivocada: se explica en texto y no cambia nada.
    await restore(page, backup, 'no-es-la-contraseña');
    await expect(restoreError(page)).toHaveText('Contraseña incorrecta.');
    await expect(backupPass(page)).toHaveAttribute('aria-describedby', 'import-error');
    expect(await secureRecordKeys(page)).not.toContain('journal');

    // Sin marcar la casilla: entra el diario, el perfil que ya existía queda intacto.
    await restore(page, backup, PASS);
    await expect(restoreStatus(page)).toContainText('Copia restaurada: 1 registro.');
    await expect(restoreStatus(page)).toContainText('1 ya existía en este dispositivo y no se modificó');
    await expect(restoreError(page)).toHaveText('');
    await expect(backupPass(page)).toHaveValue('');
    await expect(profileName(page)).toHaveText(OTHER_NAME);
    await goTo(page, 'Mente');
    const entry = page.locator('.history-item', { hasText: NOTE });
    await expect(entry).toBeVisible();
    await expect(entry).toContainText('Motivación');

    // Con la casilla marcada: ahora sí reemplaza el perfil por el de la copia.
    await goTo(page, 'Mis metas');
    await overwrite(page).check();
    await restore(page, backup, PASS);
    await expect(restoreStatus(page)).toHaveText('Copia restaurada: 2 registros.');
    await expect(overwrite(page)).not.toBeChecked();
    await expect(profileName(page)).toHaveText(NAME);

    // Lo restaurado queda cifrado con la contraseña del espacio nuevo y sobrevive a la recarga.
    await page.reload();
    await unlockSpace(page, OTHER_PASS);
    await goTo(page, 'Mente');
    await expect(page.locator('.history-item', { hasText: NOTE })).toBeVisible();
  });

  test('un archivo truncado, uno alterado, uno ajeno y uno demasiado grande se rechazan con un mensaje en texto', async ({ page }) => {
    test.setTimeout(180_000);
    const backup = await exportBackup(page);
    await startOver(page);

    await restore(page, backup.slice(0, Math.floor(backup.length / 2)), PASS);
    await expect(restoreError(page)).toHaveText('El archivo no es una copia cifrada válida de Calify & Fit.');

    const altered = JSON.parse(backup) as { records: { key: string; iv: string; data: string }[] };
    altered.records.pop();
    await restore(page, JSON.stringify(altered), PASS);
    await expect(restoreError(page)).toHaveText('La copia está incompleta o fue alterada. No se restauró nada.');

    await restore(page, JSON.stringify({ ...(JSON.parse(backup) as object), format: 'calify-fit-encrypted-v9' }), PASS);
    await expect(restoreError(page)).toHaveText('Esta copia usa un formato que esta versión no reconoce.');

    await restore(page, 'x'.repeat(5 * 1024 * 1024 + 1), PASS);
    await expect(restoreError(page)).toHaveText('La copia supera el tamaño máximo permitido (5 MB).');

    await expect(restoreStatus(page)).toHaveCount(0);
    expect(await secureRecordKeys(page)).not.toContain('journal');
    await expect(page.locator('.profile-summary div', { hasText: 'Nombre' }).locator('dd')).toHaveText(OTHER_NAME);
  });

  test('el formulario se usa solo con teclado y no tiene violaciones de accesibilidad, tampoco con el error visible', async ({ page }) => {
    test.setTimeout(180_000);
    await openFresh(page);
    await goTo(page, 'Mis metas');
    await expect(page.getByRole('heading', { name: 'Restaurar una copia cifrada' })).toBeVisible();

    await tabTo(page, fileField(page), 200);
    await expectFocusRing(fileField(page));
    await fileField(page).setInputFiles({ name: 'roto.json', mimeType: 'application/json', buffer: Buffer.from('{', 'utf8') });
    await page.keyboard.press('Tab');
    await expect(backupPass(page)).toBeFocused();
    await expectFocusRing(backupPass(page));
    await page.keyboard.type(PASS);
    await page.keyboard.press('Tab');
    await expect(overwrite(page)).toBeFocused();
    await expectFocusRing(overwrite(page));
    await page.keyboard.press('Space');
    await expect(overwrite(page)).toBeChecked();
    await page.keyboard.press('Tab');
    await expect(restoreButton(page)).toBeFocused();
    await expectFocusRing(restoreButton(page));
    await page.keyboard.press('Enter');
    await expect(restoreError(page)).toHaveText('El archivo no es una copia cifrada válida de Calify & Fit.');
    await expect(restoreError(page)).toHaveAttribute('role', 'alert');

    for (const colorScheme of ['dark', 'light'] as const) {
      await page.emulateMedia({ colorScheme });
      const { violations } = await new AxeBuilder({ page }).withTags(WCAG).include('.connect-panel').analyze();
      const serious = violations.filter(v => v.impact === 'serious' || v.impact === 'critical').map(v => `${colorScheme}: ${v.id} → ${v.nodes.map(n => String(n.target)).join(' | ')}`);
      expect(serious, serious.join('\n')).toEqual([]);
    }

    // Área táctil (WCAG 2.5.8): los controles nuevos miden al menos 24 × 24 px.
    for (const control of [fileField(page), backupPass(page), restoreButton(page), page.locator('label.check-row', { has: overwrite(page) })]) {
      const box = await control.boundingBox();
      expect(box?.width ?? 0).toBeGreaterThanOrEqual(24);
      expect(box?.height ?? 0).toBeGreaterThanOrEqual(24);
    }
    await lockButton(page).click();
  });
});
````

Verificación:
- Rojo: `bash $S/verificar.sh fix-promesa-boveda 4 --rojo 'export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH; npx vitest run tests/backup-ui.test.ts'`
  Esperado: el archivo no carga, `Cannot find module '../src/lib/backup'`.
- Verde: `bash $S/verificar.sh fix-promesa-boveda 4 'export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH; npx vitest run'` → al menos **145 passed**, 0 failed.
- `bash $S/verificar.sh fix-promesa-boveda 4 'export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH; npm run check'` → `0 errors`.
- `bash $S/verificar.sh fix-promesa-boveda 4 'export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH; npm run build && npx playwright test e2e/restaurar.e2e.ts e2e/cifrado.e2e.ts e2e/accesibilidad.e2e.ts'` → al menos **15 passed** (3 nuevos, 5 de cifrado y 7 de accesibilidad: el recorrido de axe pasa por Mis metas con el formulario nuevo, en claro y oscuro, a 1280, 390 y 320 px, sin desborde horizontal).

Criterios de aceptación:
- Los 8 tests de `tests/backup-ui.test.ts` y los 3 de `e2e/restaurar.e2e.ts` pasan sin modificar los archivos.
- No se crea ningún componente, ruta ni pantalla; `git diff --stat` de la tarea muestra solo los seis archivos listados.
- En `src/styles/global.css` solo hay líneas agregadas al final (`git diff` sin líneas borradas).

## Tarea 5

**Avisos de privacidad veraces, test que impide la promesa falsa y documentación de usuario al día.**

Archivos:
- `tests/privacy-claims.test.ts` (nuevo).
- `e2e/privacidad.e2e.ts` (nuevo).
- `src/lib/privacyCopy.ts` (nuevo).
- `src/components/views/Goals.tsx`, `src/components/views/Mind.tsx`, `src/components/views/Nutrition.tsx`, `src/components/views/Today.tsx`, `src/components/Onboarding.tsx`, `src/components/LockScreen.tsx` (modificar).
- `README.md`, `docs/FUNCIONALIDADES.md`, `docs/HANDOFF.md` (modificar).

Contrato:
- `src/lib/privacyCopy.ts` es la **fuente única** de los avisos. Cada frase es cierta para el código de hoy (hecho 2 del diagnóstico) y el test lo ata a `src/services/api.ts` y `src/services/photoVault.ts`: si mañana se agrega un endpoint de perfil o el álbum usa la red, el test falla y obliga a corregir el aviso.
- En demo se dice que nada sale del dispositivo. En modo conectado se dice **qué** viaja, **por dónde** (HTTPS), **quién puede leerlo** (quien administra el servidor) y **qué protege** la contraseña (solo la copia local). No se afirma nada sobre cómo guarda el servidor.
- En Mis metas el aviso sigue al **selector** de modo (`mode`), no al modo guardado: basta elegir «Laravel / API externa» para leer qué va a viajar antes de guardar.
- No se usa ninguna de las expresiones prohibidas del test, tampoco en comentarios de `src/`.

`src/lib/privacyCopy.ts` (completo):

````ts
/** Avisos de privacidad de la app: qué se cifra en el dispositivo y qué viaja al servidor.
 * Fuente única: cada frase tiene que seguir siendo cierta para el código (tests/privacy-claims.test.ts).
 * En modo conectado el cliente envía los registros en claro por HTTPS; el cifrado con la contraseña
 * del espacio protege solo la copia local. */
export type DataMode = 'mock' | 'live';

export const LOCAL_NOTICE = 'En modo demo tus datos se guardan cifrados con tu contraseña y no salen de este dispositivo.';
export const LIVE_NOTICE = 'En modo conectado, tu diario, peso, comidas (con su foto), pauta, hábitos, pasos, caminatas y pausas también se envían por HTTPS al servidor que configuraste. Quien administra ese servidor puede leerlos: el cifrado con tu contraseña protege solo la copia guardada en este dispositivo. Tu perfil y las fotos del álbum no se envían.';
export const LIVE_RECORD_NOTICE = 'En modo conectado este registro también se envía por HTTPS a tu servidor, y quien lo administra puede leerlo.';
export const LIVE_MEAL_NOTICE = 'En modo conectado la descripción y la foto de tu comida se envían por HTTPS a tu servidor, y quien lo administra puede verlas.';
export const ALBUM_NOTICE = 'Las fotos del álbum se cifran con la contraseña del álbum y no se envían a ningún servidor, en ningún modo. Su fecha y su etiqueta se guardan sin cifrar en este dispositivo. Borrar los datos del navegador las elimina definitivamente.';

/** Aviso general según el modo de datos vigente. */
export function privacyNotice(mode: DataMode): string { return mode === 'live' ? LIVE_NOTICE : LOCAL_NOTICE; }
/** Aviso junto a un registro que en modo conectado se envía al servidor; vacío en demo. */
export function recordNotice(mode: DataMode): string { return mode === 'live' ? LIVE_RECORD_NOTICE : ''; }
/** Aviso del registro de comida (en modo conectado también viaja la foto); vacío en demo. */
export function mealNotice(mode: DataMode): string { return mode === 'live' ? LIVE_MEAL_NOTICE : ''; }
````

Reemplazos exactos en `src/components/views/Mind.tsx`:

1. Insertar después de la línea 9 (la que empieza con `import {localDay,panicCountThisWeek,weeklyPanicCounts} from `):

````text
import {recordNotice} from '../../lib/privacyCopy';
````

2. Línea 11 — buscar (aparece una sola vez en el archivo):

````text
ks,playTrack,track,panicEvents}=useApp();const [stress,setSt
````

   y dejar:

````text
ks,playTrack,track,panicEvents,settings}=useApp();const [stress,setSt
````

3. Línea 16 — buscar (aparece una sola vez en el archivo):

````text
a cifrado en este dispositivo.</p></form></Panel>
````

   y dejar:

````text
a cifrado en este dispositivo. {recordNotice(settings.mode)}</p></form></Panel>
````

4. Línea 20 — buscar (aparece una sola vez en el archivo):

````text
sa es cuidarte. Este registro es solo tuyo; puedes mostrárselo a tu equipo si te ayuda.</p><p className="pause-week">
````

   y dejar:

````text
sa es cuidarte. Este registro se guarda cifrado en este dispositivo; puedes mostrárselo a tu equipo si te ayuda. {recordNotice(settings.mode)}</p><p className="pause-week">
````

Reemplazos exactos en `src/components/views/Nutrition.tsx`:

1. Línea 9 — buscar (aparece una sola vez en el archivo):

````text
export function Nutrition(){const {food,profile,habits,nutritionPlan,saveNutritionPlan}=useApp();const [editingPlan,setEditingPlan]=useState(false);const [planTitle,setPlanTitle]=useState(nutritionPlan.title);const [planNotes,setPlanNotes]=useState(nutritionPlan.notes);const [planAllowed,setPlanAllowed]=useState(nutritionPlan.allowed.join('\n'));const [planRestricted,setPlanRestricted]=useState(nutritionPlan.restricted.join('\n'));const [planPortions,setPlanPortions]=useState(nutritionPlan.portions);const [password,setPassword]=useState('');const [unlocked,setUnlocked]=useState(false);const [photos,setPhotos]=useState<PhotoMeta[]>([]);const [urls,setUrls]=useState<Record<string,string>>({});const [upload,setUpload]=useState<File|null>(null);const [label,setLabel]=useState('Registro personal');const [position,setPosition]=useState(50);const [error,setError]=useState('');const [busy,setBusy]=useState(false);const urlsRef=useRef<Record<string,string>>({});urlsRef.current=urls;
````

   y dejar:

````text
import {ALBUM_NOTICE,recordNotice} from '../../lib/privacyCopy';
export function Nutrition(){const {food,profile,habits,nutritionPlan,saveNutritionPlan,settings}=useApp();const [editingPlan,setEditingPlan]=useState(false);const [planTitle,setPlanTitle]=useState(nutritionPlan.title);const [planNotes,setPlanNotes]=useState(nutritionPlan.notes);const [planAllowed,setPlanAllowed]=useState(nutritionPlan.allowed.join('\n'));const [planRestricted,setPlanRestricted]=useState(nutritionPlan.restricted.join('\n'));const [planPortions,setPlanPortions]=useState(nutritionPlan.portions);const [password,setPassword]=useState('');const [unlocked,setUnlocked]=useState(false);const [photos,setPhotos]=useState<PhotoMeta[]>([]);const [urls,setUrls]=useState<Record<string,string>>({});const [upload,setUpload]=useState<File|null>(null);const [label,setLabel]=useState('Registro personal');const [position,setPosition]=useState(50);const [error,setError]=useState('');const [busy,setBusy]=useState(false);const urlsRef=useRef<Record<string,string>>({});urlsRef.current=urls;
````

2. Línea 20 — buscar (aparece una sola vez en el archivo):

````text
 cifrada en este dispositivo. No subas documentos clínicos i
````

   y dejar:

````text
 cifrada en este dispositivo. {recordNotice(settings.mode)} No subas documentos clínicos i
````

3. Línea 24 — buscar (aparece una sola vez en el archivo):

````text
mer"><ShieldCheck size={15}/> Datos cifrados en IndexedDB. No se envían al servidor en el modo demo; borrar los datos del navegador los elimina definitivamente.</div></Panel>
````

   y dejar:

````text
mer"><ShieldCheck size={15}/> {ALBUM_NOTICE}</div></Panel>
````

Reemplazos exactos en `src/components/views/Today.tsx`:

1. Insertar después de la línea 1 (la que empieza con `import React,{useState} from 'react';`):

````text
import {mealNotice} from '../../lib/privacyCopy';
````

2. Línea 23 — buscar (aparece una sola vez en el archivo):

````text
 compararse con tu pauta real.</p>{!showQuick?<button classN
````

   y dejar:

````text
 compararse con tu pauta real. {mealNotice(settings.mode)}</p>{!showQuick?<button classN
````

Reemplazos exactos en `src/components/Onboarding.tsx`:

1. Línea 6 — buscar (aparece una sola vez en el archivo):

````text
export function Onboarding(){const {saveProfile}=useApp();const [step,setStep]=useState(0);const [draft,setDraft]=useState<HealthProfile>(emptyProfile);
````

   y dejar:

````text
import {privacyNotice} from '../lib/privacyCopy';
export function Onboarding(){const {saveProfile,settings}=useApp();const [step,setStep]=useState(0);const [draft,setDraft]=useState<HealthProfile>(emptyProfile);
````

2. Línea 10 — buscar (aparece una sola vez en el archivo):

````text
em>Tu espacio.</em></h1><p>Un lugar privado para acompañar tu recuperación, registrar hábitos y cuidar tu mente con calma.</p><div className="onboard-art"><div className="pulse-circle one"/><div className="pulse-circle two"/><HeartPulse size={110} strokeWidth={0.65}/></div><div className="privacy-caption"><ShieldCheck size={16}/> Modo demo local · Los datos aún no están sincronizados ni protegidos por un backend.</div></div>
````

   y dejar:

````text
em>Tu espacio.</em></h1><p>Un espacio para acompañar tu recuperación, registrar hábitos y cuidar tu mente con calma.</p><div className="onboard-art"><div className="pulse-circle one"/><div className="pulse-circle two"/><HeartPulse size={110} strokeWidth={0.65}/></div><div className="privacy-caption"><ShieldCheck size={16}/> {privacyNotice(settings.mode)}</div></div>
````

Reemplazos exactos en `src/components/LockScreen.tsx`:

1. Insertar después de la línea 3 (la que empieza con `import {useApp} from '../context/AppContext';`):

````text
import {LIVE_NOTICE} from '../lib/privacyCopy';
````

2. Línea 8 — buscar (aparece una sola vez en el archivo):

````text
 const {initialized,unlock}=useApp();
````

   y dejar:

````text
 const {initialized,unlock,settings}=useApp();
````

3. Insertar después de la línea 27 (la que empieza con `  <p className="muted">{initialized?'Tus datos de salud está`):

````text
  {settings.mode==='live'&&<p className="micro muted">{LIVE_NOTICE}</p>}
````

Reemplazos exactos en `src/components/views/Goals.tsx` (sobre el estado que deja la Tarea 4):

1. Insertar después de la línea 10 (la que empieza con `import {describeImport} from '../../lib/backup';`):

````text
import {privacyNotice} from '../../lib/privacyCopy';
````

2. Línea 48 — buscar (aparece una sola vez en el archivo):

````text
ion.user.name}`:''}</strong><p>En modo demo los datos están solo en este dispositivo. No se comprueba un túnel VPN 
````

   y dejar:

````text
ion.user.name}`:''}</strong><p data-testid="privacy-notice">{privacyNotice(mode)} No se comprueba un túnel VPN 
````

Cambios exactos en `README.md` (diff sobre la base):

````diff
--- a/README.md
+++ b/README.md
@@ -32,22 +32,29 @@
 
 | Pantalla | Características | Persistencia demo |
 |---|---|---|
-| Onboarding | Perfil, preferencias médicas declarativas y metas **previamente autorizadas**; proyección aritmética opcional | `localStorage` |
-| HOY | Pasos y minutos de caminata de ingreso **manual**, botón de pausa, respiración de 60 s, registro de comida por foto/texto, registro de días sin pan/alcohol | `localStorage` |
-| NUTRICIÓN | Ejemplo de pauta y editor de transcripción personal, registro semanal, álbum con contraseña y comparación de imágenes | pauta en `localStorage`; **fotografías AES-GCM en IndexedDB** |
-| MENTE | Diario de estrés, sueño, ánimo y etiquetas; 3 audios originales de demo; reproductor flotante y sleep timer | `localStorage` |
-| METAS | Peso, media móvil de 3 registros, visualización abstracta de hábitos, exportación JSON y configuración de API | `localStorage` |
+| Onboarding | Perfil, preferencias médicas declarativas y metas **previamente autorizadas**; proyección aritmética opcional | espacio cifrado (IndexedDB) |
+| HOY | Pasos y minutos de caminata de ingreso **manual**, botón de pausa, respiración de 60 s, registro de comida por foto/texto, registro de días sin pan/alcohol | espacio cifrado (IndexedDB) |
+| NUTRICIÓN | Ejemplo de pauta y editor de transcripción personal, registro semanal, álbum con contraseña y comparación de imágenes | pauta en el espacio cifrado; **fotografías AES-GCM en IndexedDB** |
+| MENTE | Diario de estrés, sueño, ánimo y etiquetas; 3 audios originales de demo; reproductor flotante y sleep timer | espacio cifrado (IndexedDB) |
+| METAS | Peso, media móvil de 3 registros, visualización abstracta de hábitos, exportación JSON y configuración de API | espacio cifrado (IndexedDB) |
 
 El **botón de pausa** presenta una guía de respiración opcional y audio; **no sustituye atención de crisis**. El término "pánico" nombra una acción rápida de autocuidado, no un diagnóstico. Los sonidos binaurales son ambientales/experimentales; no se afirma que curen ni sustituyan tratamiento. La app evita generar automáticamente una cantidad de pasos o déficit calórico: solo muestra cálculos cuando la meta y el déficit fueron introducidos como autorizados por un profesional. La actividad de bajo impacto debe respetar en todo momento las restricciones individuales.
 
 ### Fotografías privadas
 
-- Cada imagen se cifra en el cliente con **AES-GCM-256**; la clave se deriva de una contraseña personal usando **PBKDF2-SHA-256, 310 000 iteraciones**, con sal aleatoria.
+- Cada imagen se cifra en el cliente con **AES-GCM-256**; la clave se deriva de una contraseña personal usando **PBKDF2-SHA-256, 600 000 iteraciones** en los álbumes nuevos (los creados antes siguen con 310 000), con sal aleatoria.
 - El cifrado cubre **los bytes de la foto**, pero **metadatos (etiqueta, fecha y tipo MIME) no están cifrados**; la contraseña y la sal viven en el navegador, y la clave descifrada permanece solo durante la sesión desbloqueada.
 - Al cambiar de pestaña se bloquea el álbum y se revocan URLs temporales. Se admiten JPEG, PNG y WEBP hasta 8 MB.
 - Si olvidas la contraseña o borras los datos del navegador, las fotos no se pueden recuperar. **No existe respaldo en nube.** La exportación JSON de METAS **no incluye las fotos**.
 - Esto no es almacenamiento privado homologado. Antes de utilizar fotografías clínicas reales, aplicar modelo de amenazas, almacenamiento seguro, políticas de retención y respaldos cifrados.
 
+### Privacidad: qué se cifra y qué viaja
+
+- **En el dispositivo:** diario, peso, comidas, pauta, hábitos, pasos, pausas y perfil se guardan en IndexedDB cifrados con AES-GCM-256; la clave se deriva de la contraseña del espacio con PBKDF2-SHA-256 (600 000 iteraciones) y vive solo en memoria. Los ajustes (modo, URL de la API, audio) quedan sin cifrar en `localStorage`.
+- **En modo demo** nada sale del dispositivo.
+- **En modo live** el cliente envía por HTTPS, en claro, diario, peso, comidas (con su foto), pauta, hábitos, pasos, caminatas y pausas: el servidor los recibe legibles y quien administra el servidor puede leerlos. El cifrado con la contraseña del espacio protege solo la copia local. El perfil y las fotos del álbum no se envían.
+- **Copias:** la copia cifrada se restaura desde Mis metas con la contraseña que tenía el espacio al exportarla; la copia sin cifrar queda legible para cualquiera que la abra.
+
 ## Arquitectura
 
 ```text
````

Cambios exactos en `docs/FUNCIONALIDADES.md` (diff sobre la base):

````diff
--- a/docs/FUNCIONALIDADES.md
+++ b/docs/FUNCIONALIDADES.md
@@ -128,7 +128,7 @@
 
 **Álbum privado — evolución visual** ✅
 
-- Cifrado en el propio dispositivo: **AES-GCM 256** con clave derivada por **PBKDF2-SHA-256 (310 000 iteraciones)** y sal aleatoria; fotos guardadas en **IndexedDB**.
+- Cifrado en el propio dispositivo: **AES-GCM 256** con clave derivada por **PBKDF2-SHA-256 (600 000 iteraciones en los álbumes nuevos; los anteriores siguen con 310 000)** y sal aleatoria; fotos guardadas en **IndexedDB**.
 - Contraseña de **mínimo 10 caracteres**, **sin recuperación** posible. La primera contraseña que se escribe crea el álbum; una incorrecta lo rechaza.
 - Subir foto PNG/JPEG/WebP de hasta 8 MB con etiqueta; se cifra antes de guardarse.
 - Tira de miniaturas con fecha y botón para borrar cada foto.
@@ -148,7 +148,8 @@
 | Proyección que considere las caminatas | ✅ | Panel **Proyección ilustrativa** con dos cifras: solo con el déficit autorizado, y sumando el gasto estimado de las caminatas registradas (promedio de los últimos 14 días × kcal netas por minuto de caminata suave, `(2,8 − 1) MET × 3,5 × kg / 200`). Muestra el supuesto y advierte que no es una indicación para caminar más. Sin déficit autorizado no proyecta |
 | Ilustración de "futuro" | ✅ | Arte abstracto a propósito; no muestra un cuerpo proyectado |
 | Cambiar modo demo / live y URL del backend | ✅ | Al cambiar, se cierra la sesión |
-| **Exportar copia cifrada** | ✅ | Descarga `calify-fit-cifrado-AAAA-MM-DD.json`: solo ciphertext, sal e IV. Se abre con la contraseña del espacio |
+| **Exportar copia cifrada** | ✅ | Descarga `calify-fit-cifrado-AAAA-MM-DD.json` (formato `calify-fit-encrypted-v2`): cabecera con los parámetros del KDF, registro de verificación, manifiesto de integridad y solo ciphertext. Se restaura con la contraseña que tenía el espacio al exportarla |
+| **Restaurar una copia cifrada** | ✅ | En Mis metas. Valida el formato, la contraseña y la integridad antes de escribir (máximo 5 MB); no reemplaza datos que ya existan salvo que se marque la casilla; lee también las copias `v1` anteriores y avisa que en ellas no puede comprobar que estén completas |
 | **Exportar sin cifrar** | ✅ | Descarga `calify-fit-plano-AAAA-MM-DD.json`; exige marcar «Entiendo que el archivo queda legible» |
 | **Cambiar contraseña** | ✅ | Verifica la actual y re-cifra todos los registros con sal nueva; la anterior deja de servir |
 | **Eliminar mis datos locales** | ✅ | Solo en demo, con confirmación; borra todo lo local, el álbum cifrado y el espacio cifrado |
@@ -166,7 +167,7 @@
 - **Un registro por día**: guardar de nuevo reemplaza el del día.
 - Historial con los últimos 6 registros (con energía y antojos cuando existen).
 - Los botones de ánimo y de etiqueta informan su estado a lectores de pantalla (`aria-pressed`).
-- 🔌 En live, etiquetas y nota se guardan **cifradas**; estrés, sueño y ánimo en claro.
+- 🔌 En live el registro completo se envía por HTTPS al servidor, que guarda etiquetas y nota cifradas con su propia clave (estrés, sueño y ánimo en claro): quien administra el servidor puede leerlo.
 - ✅ En demo **se guarda cifrado en el dispositivo** (AES-GCM 256 con clave derivada de tu contraseña).
 
 **Tus patrones** ✅
@@ -260,8 +261,10 @@
 | Ajustes (modo, URL de la API, audio) | En claro a propósito: son metadatos, no salud | — |
 | Exportación JSON | Copia cifrada por defecto; la copia en claro exige confirmación | — |
 
+**Qué significa «cifrado» en la columna live:** en modo live los registros viajan en claro por HTTPS y quien administra el servidor puede leerlos; el servidor los cifra en su base con una clave propia, no con la contraseña de la persona. El cifrado con la contraseña del espacio protege solo la copia del dispositivo: la app no ofrece hoy un cifrado en el que el servidor no pueda leer los datos.
+
 **El espacio cifrado:** todo dato de salud vive en IndexedDB cifrado con AES-GCM 256 (clave derivada con PBKDF2-SHA256 y
-310 000 iteraciones, viva solo en memoria; la sal y el registro de verificación también en IndexedDB). Cada registro va
+600 000 iteraciones —los espacios creados con 310 000 se re-cifran al desbloquearlos—, viva solo en memoria; la sal y el registro de verificación también en IndexedDB). Cada registro va
 ligado a su clave con `additionalData`: un ciphertext movido a otra clave no descifra. La app pide la contraseña al abrir
 («Crea la contraseña de tu espacio» la primera vez) y **se autobloquea a los 10 minutos** sin actividad o al volver de
 oculta la pestaña. Sin esa contraseña no hay recuperación: es el diseño, no un olvido.
@@ -301,7 +304,7 @@
 - `habits-date.test.ts` — cálculo de racha y fechas locales
 - `photo-vault.test.ts` — cifrado, contraseña incorrecta y borrado del álbum
 - `api-client.test.ts` — cliente HTTP, modo mock y login/registro
-- `secure-store.test.ts` — espacio cifrado: PBKDF2 310 000, bloqueo, `additionalData`, migración, cambio de contraseña y exportaciones
+- `secure-store.test.ts` — espacio cifrado: PBKDF2 600 000, bloqueo, `additionalData`, migración, cambio de contraseña y exportaciones
 - `no-plaintext-health.test.ts` — ningún dato de salud vuelve a `localStorage` en claro
 - `profile.test.ts` — normalización de perfiles antiguos y validación de rangos del perfil
 - `journal.test.ts` — migración tolerante del diario (energía y antojos) y estado emocional de Hoy
````

Cambios exactos en `docs/HANDOFF.md` (diff sobre la base):

````diff
--- a/docs/HANDOFF.md
+++ b/docs/HANDOFF.md
@@ -20,7 +20,7 @@
   1. **Onboarding (`Onboarding.tsx`):** 3 pasos (perfil opcional, restricciones médicas personalizables, meta y proyección aritmética + aceptación de descargo).
   2. **Autenticación (`AuthGate.tsx`):** conectada tanto en modo `mock` como `live` desde la barra superior y desde *Mis metas*. Incluye acceso rápido en 1 clic en modo demo, registro con persistencia local del nombre (`mockUsers`) y token Sanctum solo en memoria.
   3. **Hoy (`views/Today.tsx`):** anillo de pasos, registro rápido de caminata (+10 min / +500 pasos), botón de pausa/calma (`PanicOverlay.tsx`), racha voluntaria sin pan/alcohol (`habitStreak`) y registro rápido de comidas.
-  4. **Nutrición (`views/Nutrition.tsx`):** editor de pauta nutricional transcrita, barras semanales de registros y **Álbum Privado (`services/photoVault.ts`)** cifrado en el navegador con `PBKDF2` (310 000 iteraciones, SHA-256) + `AES-GCM` (256 bits) sobre `IndexedDB`, con deslizador antes/después.
+  4. **Nutrición (`views/Nutrition.tsx`):** editor de pauta nutricional transcrita, barras semanales de registros y **Álbum Privado (`services/photoVault.ts`)** cifrado en el navegador con `PBKDF2` (600 000 iteraciones en los álbumes nuevos, SHA-256) + `AES-GCM` (256 bits) sobre `IndexedDB`, con deslizador antes/después.
   5. **Mente (`views/Mind.tsx`) y Reproductor (`AudioPlayer.tsx`):** journaling de 1 minuto (estrés, sueño, ánimo, etiquetas, nota) y biblioteca de 3 pistas WAV originales (`public/audio/*.wav`) con `MediaSession` y sleep timer.
   6. **Mis metas (`views/Goals.tsx`):** gráfica de peso con media móvil de 3 registros (Recharts), exportación local a JSON, borrado total de datos locales + bóveda de fotos y selector de conexión `mock` / `live`.
 - **Kit Backend completo para Coolify + Cloudflare Tunnel + Tailscale (`backend-kit/`):**
````

Además, en `docs/FUNCIONALIDADES.md` §7 («Pruebas existentes», líneas 298-324 de la base) actualiza los conteos con los números reales que dé la verificación (`npm test` y `npm run test:e2e`) y agrega una viñeta por cada archivo de test nuevo: `secure-kdf.test.ts`, `photo-vault-kdf.test.ts`, `secure-import.test.ts`, `backup-ui.test.ts`, `privacy-claims.test.ts`, `restaurar.e2e.ts` y `privacidad.e2e.ts`, cada una con una línea que diga qué prueba. Ninguna de esas líneas puede contener `310 000 iteraciones`.

Test de aceptación 1, `tests/privacy-claims.test.ts` (completo):

````ts
import { describe, it, expect } from 'vitest';
import { readFileSync, readdirSync, statSync } from 'node:fs';
import { join } from 'node:path';
import { ALBUM_NOTICE, LIVE_MEAL_NOTICE, LIVE_NOTICE, LIVE_RECORD_NOTICE, LOCAL_NOTICE, mealNotice, privacyNotice, recordNotice } from '../src/lib/privacyCopy';

/** Promesas que el código NO cumple: en modo conectado los registros viajan en claro por HTTPS y el
 * operador del servidor puede leerlos. Ninguna de estas expresiones puede aparecer en lo que ve la
 * persona (app, metadatos, README y documento de funcionalidades). No hay lista blanca: si alguna
 * vez una de ellas pasa a ser cierta, se quita de aquí con el cambio que la hace cierta. */
const FORBIDDEN: [string, RegExp][] = [
  ['zero-knowledge', /zero[\s_-]*knowledge/i],
  ['conocimiento cero', /conocimiento[\s_-]+cero/i],
  ['cifrado de extremo a extremo', /extremo\s+a\s+extremo/i],
  ['end-to-end', /end[\s_-]*to[\s_-]*end/i],
  ['E2EE', /\be2ee\b/i],
  ['ni nosotros podemos leerlo', /ni\s+(siquiera\s+)?nosotros/i],
  ['nadie más puede leerlo', /nadie\s+(m[aá]s\s+)?(puede|podr[aá])\s+(leer|ver|acceder)/i],
  ['solo tú puedes leerlo', /s[oó]lo\s+t[uú]\s+(puedes|podr[aá]s)\s+(leer|ver|acceder)/i],
];
const forbiddenIn = (text: string): string[] => FORBIDDEN.filter(([, pattern]) => pattern.test(text)).map(([name]) => name);

function walk(dir: string): string[] {
  return readdirSync(dir).flatMap(f => { const p = join(dir, f); return statSync(p).isDirectory() ? walk(p) : [p]; });
}
/** Lo que ve la persona. Quedan fuera, a propósito, los documentos internos de arquitectura
 * (docs/HANDOFF-MAESTRO-ECOSISTEMA.md y docs/ARQUITECTURA-CLOUDFLARE-COOLIFY.md usan «de extremo a
 * extremo» y «End-to-End» para hablar del despliegue, no del cifrado de los datos). */
const SCANNED = [
  ...walk('src').filter(p => /\.(ts|tsx|astro|css)$/.test(p)),
  'public/manifest.webmanifest',
  'README.md',
  'docs/FUNCIONALIDADES.md',
];
const read = (path: string) => readFileSync(path, 'utf8');

describe('promesas de privacidad que el código no cumple', () => {
  it('el detector reconoce las variantes y no marca las frases veraces', () => {
    const samples: [string, string][] = [
      ['Arquitectura zero-knowledge', 'zero-knowledge'],
      ['Bóveda Zero Knowledge', 'zero-knowledge'],
      ['zeroKnowledge', 'zero-knowledge'],
      ['cifrado de conocimiento cero', 'conocimiento cero'],
      ['Cifrado de extremo a\nextremo', 'cifrado de extremo a extremo'],
      ['End-to-end encryption', 'end-to-end'],
      ['end to end', 'end-to-end'],
      ['Protegido con E2EE.', 'E2EE'],
      ['Ni nosotros podemos leer tus datos', 'ni nosotros podemos leerlo'],
      ['ni siquiera nosotros vemos tu diario', 'ni nosotros podemos leerlo'],
      ['Nadie más puede leer tu diario', 'nadie más puede leerlo'],
      ['nadie puede ver tus fotos', 'nadie más puede leerlo'],
      ['Solo tú puedes leer lo que escribes', 'solo tú puedes leerlo'],
      ['sólo tú podrás ver tus datos', 'solo tú puedes leerlo'],
    ];
    for (const [text, name] of samples) expect(forbiddenIn(text), text).toContain(name);
    for (const honest of ['No hay fotografías todavía. Solo tú decides qué guardar.', 'Fotos AES-GCM cifradas con una contraseña que solo tú conoces.', 'Tu diario se guarda cifrado en este dispositivo.', LOCAL_NOTICE, LIVE_NOTICE, LIVE_RECORD_NOTICE, LIVE_MEAL_NOTICE, ALBUM_NOTICE]) {
      expect(forbiddenIn(honest), honest).toEqual([]);
    }
  });

  it('ninguna aparece en la app, los metadatos, el README ni el documento de funcionalidades', () => {
    expect(SCANNED.length).toBeGreaterThan(30);
    const offenders = SCANNED.flatMap(path => forbiddenIn(read(path)).map(name => `${path}: ${name}`));
    expect(offenders).toEqual([]);
  });
});

describe('avisos de privacidad veraces', () => {
  it('en demo dice que nada sale del dispositivo; en modo conectado dice qué viaja y quién puede leerlo', () => {
    expect(privacyNotice('mock')).toBe(LOCAL_NOTICE);
    expect(LOCAL_NOTICE).toContain('no salen de este dispositivo');
    expect(privacyNotice('live')).toBe(LIVE_NOTICE);
    for (const word of ['diario', 'peso', 'comidas', 'foto', 'pauta', 'hábitos', 'pasos', 'caminatas', 'pausas', 'HTTPS', 'servidor']) expect(LIVE_NOTICE, word).toContain(word);
    expect(LIVE_NOTICE).toContain('Quien administra ese servidor puede leerlos');
    expect(LIVE_NOTICE).toContain('protege solo la copia guardada en este dispositivo');
    expect(LIVE_NOTICE).toContain('Tu perfil y las fotos del álbum no se envían');
    expect(recordNotice('mock')).toBe('');
    expect(recordNotice('live')).toBe(LIVE_RECORD_NOTICE);
    expect(LIVE_RECORD_NOTICE).toContain('quien lo administra puede leerlo');
    expect(mealNotice('mock')).toBe('');
    expect(mealNotice('live')).toBe(LIVE_MEAL_NOTICE);
    expect(LIVE_MEAL_NOTICE).toContain('la foto');
    expect(ALBUM_NOTICE).toContain('no se envían a ningún servidor');
    expect(ALBUM_NOTICE).toContain('etiqueta se guardan sin cifrar');
  });

  it('el aviso coincide con lo que el cliente envía de verdad', () => {
    const api = read('src/services/api.ts');
    for (const endpoint of ['/api/v1/journal', '/api/v1/weight', '/api/v1/meals/analyze', '/api/v1/nutrition/plan', '/api/v1/habits', '/api/v1/health/activity', '/api/v1/panic/trigger']) expect(api, endpoint).toContain(endpoint);
    expect(api).toContain("form.append('photo', file)");
    // «Tu perfil y las fotos del álbum no se envían»: no hay endpoint de perfil ni de álbum, y el álbum no usa la red.
    expect(api).not.toMatch(/\/api\/v1\/[a-z/]*(profile|perfil|album|vault)/i);
    const vault = read('src/services/photoVault.ts');
    expect(vault).not.toMatch(/fetch\(|XMLHttpRequest|sendBeacon|services\/api|from '\.\/api'/);
    // «Su fecha y su etiqueta se guardan sin cifrar».
    expect(vault).toContain('timestamp:Date.now(),iv:[...iv],bytes,mime:file.type,label');
  });

  it('las vistas muestran el aviso según el modo vigente', () => {
    expect(read('src/components/views/Goals.tsx')).toContain('{privacyNotice(mode)}');
    const mind = read('src/components/views/Mind.tsx');
    expect(mind.split('{recordNotice(settings.mode)}').length - 1).toBe(2);
    const nutrition = read('src/components/views/Nutrition.tsx');
    expect(nutrition).toContain('{recordNotice(settings.mode)}');
    expect(nutrition).toContain('{ALBUM_NOTICE}');
    expect(read('src/components/Onboarding.tsx')).toContain('{privacyNotice(settings.mode)}');
    expect(read('src/components/LockScreen.tsx')).toContain("{settings.mode==='live'&&<p className=\"micro muted\">{LIVE_NOTICE}</p>}");
    expect(read('src/components/views/Today.tsx')).toContain('{mealNotice(settings.mode)}');
  });

  it('desaparecen las frases que en modo conectado no eran ciertas', () => {
    expect(read('src/components/views/Mind.tsx')).not.toContain('Este registro es solo tuyo');
    expect(read('src/components/views/Nutrition.tsx')).not.toContain('No se envían al servidor en el modo demo');
    const onboarding = read('src/components/Onboarding.tsx');
    expect(onboarding).not.toContain('Un lugar privado');
    expect(onboarding).not.toContain('aún no están sincronizados ni protegidos por un backend');
    expect(read('src/components/views/Goals.tsx')).not.toContain('En modo demo los datos están solo en este dispositivo');
  });

  it('la documentación de usuario describe lo que ocurre hoy', () => {
    const doc = read('docs/FUNCIONALIDADES.md');
    expect(doc).toContain('quien administra el servidor puede leerlos');
    expect(doc).toContain('Restaurar una copia cifrada');
    expect(doc).toContain('600 000');
    expect(doc).not.toContain('310 000 iteraciones)');
    const readme = read('README.md');
    expect(readme).toContain('quien administra el servidor puede leerlos');
    expect(readme).toContain('600 000');
    expect(readme).not.toContain('310 000 iteraciones**');
    expect(readme).not.toContain('| `localStorage` |');
    expect(read('docs/HANDOFF.md')).not.toContain('310 000 iteraciones');
  });
});
````

Test de aceptación 2, `e2e/privacidad.e2e.ts` (completo):

````ts
import { test, expect } from '@playwright/test';
import { ALBUM_NOTICE, LIVE_MEAL_NOTICE, LIVE_NOTICE, LIVE_RECORD_NOTICE, LOCAL_NOTICE } from '../src/lib/privacyCopy';
import { completeOnboarding, createSpace, goTo } from './support/app';

test.describe('avisos de privacidad veraces', () => {
  test('en demo dice que nada sale del dispositivo y, al elegir el modo conectado, dice qué viaja y quién puede leerlo', async ({ page }) => {
    await page.goto('/');
    await createSpace(page);
    await expect(page.locator('.privacy-caption')).toContainText(LOCAL_NOTICE);
    await expect(page.getByText('Un lugar privado')).toHaveCount(0);
    await completeOnboarding(page);
    await expect(page.getByText(LIVE_MEAL_NOTICE)).toHaveCount(0);

    await goTo(page, 'Mente');
    await expect(page.getByText('Tu diario se guarda cifrado en este dispositivo.')).toBeVisible();
    await expect(page.getByText('Este registro se guarda cifrado en este dispositivo; puedes mostrárselo a tu equipo si te ayuda.')).toBeVisible();
    await expect(page.getByText('Este registro es solo tuyo')).toHaveCount(0);
    await expect(page.getByText(LIVE_RECORD_NOTICE)).toHaveCount(0);

    await goTo(page, 'Nutrición');
    await expect(page.locator('.vault-disclaimer')).toContainText(ALBUM_NOTICE);

    await goTo(page, 'Mis metas');
    const notice = page.getByTestId('privacy-notice');
    await expect(notice).toContainText(LOCAL_NOTICE);
    await expect(notice).not.toContainText('puede leerlos');

    // Basta elegir el modo conectado (sin guardarlo) para leer qué va a viajar antes de aceptar.
    await page.getByLabel('Modo de datos').selectOption('live');
    await expect(notice).toContainText(LIVE_NOTICE);
    await expect(notice).toContainText('Quien administra ese servidor puede leerlos');
    await expect(notice).not.toContainText(LOCAL_NOTICE);
    await page.getByLabel('Modo de datos').selectOption('mock');
    await expect(notice).toContainText(LOCAL_NOTICE);
  });

  test('la app no promete un cifrado que el servidor no pueda leer en ninguna vista', async ({ page }) => {
    const forbidden = /zero[\s_-]*knowledge|conocimiento[\s_-]+cero|extremo\s+a\s+extremo|end[\s_-]*to[\s_-]*end|\be2ee\b|ni\s+(siquiera\s+)?nosotros/i;
    await page.goto('/');
    expect(await page.locator('body').innerText()).not.toMatch(forbidden);
    expect(await page.locator('meta[name="description"]').getAttribute('content')).not.toMatch(forbidden);
    await createSpace(page);
    expect(await page.locator('body').innerText()).not.toMatch(forbidden);
    await completeOnboarding(page);
    for (const view of ['Hoy', 'Nutrición', 'Mente', 'Mis metas'] as const) {
      await goTo(page, view);
      expect(await page.locator('body').innerText(), view).not.toMatch(forbidden);
    }
  });
});
````

Verificación:
- Rojo: `bash $S/verificar.sh fix-promesa-boveda 5 --rojo 'export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH; npx vitest run tests/privacy-claims.test.ts'`
  Esperado: el archivo no carga, `Cannot find module '../src/lib/privacyCopy'`.
- Verde: `bash $S/verificar.sh fix-promesa-boveda 5 'export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH; npx vitest run'` → al menos **152 passed**, 0 failed.
- `bash $S/verificar.sh fix-promesa-boveda 5 'export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH; npm run check'` → `0 errors`.
- `bash $S/verificar.sh fix-promesa-boveda 5 'export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH; npm run build && npx playwright test e2e/privacidad.e2e.ts e2e/funciones.e2e.ts e2e/accesibilidad.e2e.ts'` → al menos **16 passed** (2 nuevos, 7 de funciones y 7 de accesibilidad).

Criterios de aceptación:
- Los 7 tests de `tests/privacy-claims.test.ts` y los 2 de `e2e/privacidad.e2e.ts` pasan sin modificar los archivos.
- El test de promesas prohibidas revisa más de 30 archivos y no tiene lista blanca.
- Los textos de `src/lib/privacyCopy.ts` son exactamente los de este plan (el e2e los importa y los busca en pantalla).
- `README.md`, `docs/FUNCIONALIDADES.md` y `docs/HANDOFF.md` quedan con los reemplazos indicados; no se tocan otros documentos.

## Verificación final (antes de `revisar`)

Con las cinco tareas commiteadas y el árbol limpio (`git status --short` solo muestra `?? .superpowers/`):

- `bash $S/verificar.sh fix-promesa-boveda final 'export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH; npm test'` → al menos **152 passed**, 0 failed.
- `bash $S/verificar.sh fix-promesa-boveda final 'export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH; npm run check'` → `0 errors`, `0 warnings`.
- `bash $S/verificar.sh fix-promesa-boveda final 'export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH; npm run build'` → termina con «Precaché preparado con N recursos», exit 0.
- `bash $S/verificar.sh fix-promesa-boveda final 'export PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH; npm run test:e2e'` → al menos **32 passed**, 0 failed (tarda unos 3-4 minutos; usa el puerto 4517).
- `bash $S/verificar.sh fix-promesa-boveda final 'red-team-fuzzer .'` → exit 0, 0 ALTO.
- `bash $S/verificar.sh fix-promesa-boveda final 'universal-pattern-detector --with-semgrep .'` → exit 0.
- `bash $S/verificar.sh fix-promesa-boveda final 'git diff --stat 5fa4c6d..HEAD -- . ":(exclude).superpowers"'` → solo aparecen los archivos listados en las tareas (y los de `desviaciones.md`, si los hay). `package.json`, `package-lock.json`, `.github/` y `backend-kit/` no aparecen.

No hay script de lint en el repo: no se inventa uno.

## Fuera de alcance

- Rust, Wasm, Argon2, jerarquía de claves DEK/KEK, frase de recuperación BIP-39, árbol de Merkle, formato `.califyvault`.
- Sincronizar blobs cifrados con el servidor, cola offline, resolución de conflictos, y cualquier cambio en `calify-fit-api` (donde sí aparece el término «zero-knowledge»: se informa al arquitecto, no se toca).
- Re-cifrar los álbumes de fotos existentes, mover su sal a IndexedDB, agregarles AAD o cifrar sus metadatos; unificar la contraseña del álbum con la del espacio.
- Fusionar entradas dentro de un registro al restaurar (la unidad es el registro completo), restaurar la copia sin cifrar, y restaurar las fotos (la copia cifrada nunca las incluyó).
- Ocultar los nombres de los registros (`activity:AAAA-MM-DD`) en IndexedDB y en la copia; protección contra restaurar una copia antigua pero íntegra (anti-rollback).
- El rótulo «ALIMENTACIÓN / IA ASISTIDA» de `src/components/views/Today.tsx:23` (no hay IA: es otra afirmación a revisar, pero no es de privacidad), `docs/VALIDACION-Y-PENDIENTES.md` y el resto de documentos desactualizados.
- `settings.apiUrl` editable desde `localStorage`, errores de sincronización silenciados, autobloqueo: sin cambios.
- Pantallas nuevas, cambios de diseño fuera del bloque de restauración, workflows de CI, dependencias, `push`, PR, merge y despliegue.

PLAN_LISTO
