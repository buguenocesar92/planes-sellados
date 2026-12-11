# Plan `album-drive` — copia opcional del álbum cifrado en Google Drive del usuario (Calify & Fit)

Spec: `docs/superpowers/specs/2026-11-11-calify-cierre-design.md`. Repo: `personal/calify-fit` (Astro 7 + React 19 +
TS 6, Vitest 5). Entidad: KraftDo/Hefesto. **Nada de `~/Dev/muni` se lee, copia ni toca.** No se modifica
`calify-fit-api`: las fotos no pasan por el backend.

**Entorno:** el Node del sistema es 22.23.2 y Astro 7 exige >= 22.23.4. Todos los comandos se corren con Node 24:
`npx -y node@24 ./node_modules/.bin/<bin>`. En los comandos, `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`.
Los commits van en español, con `git commit --only -- <rutas>` (hay otra sesión trabajando en este checkout), **sin**
`Co-Authored-By` ni atribución a IA. Antes de tocar HTML/CSS/JS: skill `modern-web-guidance`. Ningún test llama a
Google: `fetch` se inyecta y se sustituye por un Drive de mentira en memoria.

**Tests literales.** Se escriben primero y exactamente como están. Si un helper de Vitest no existe con esa firma se
ajusta solo esa línea, sin debilitar la aserción, y se anota en `verificacion.txt`.

## Diagnóstico

- `src/services/photoVault.ts:5` — cada foto es `{id, iv:number[12], bytes:ArrayBuffer (AES-GCM), timestamp, mime,
  label}` en IndexedDB (`calify-private-v1`/`encrypted`). `bytes` ya está cifrado; **`label`, `mime` y `timestamp`
  están en claro**.
- `photoVault.ts:12-14` — la sal de PBKDF2 vive en `localStorage['calify:photos-salt']` y el registro `__check`
  en IndexedDB. Sin la sal, los blobs no se pueden descifrar en otro dispositivo aunque se sepa la contraseña: una
  copia que no lleve sal y `__check` **no sirve para restaurar**.
- `photoVault.ts:27-29` — `list()` y `read()` son la única API; no hay forma de obtener los registros cifrados ni
  de importarlos. `read()` descifra: la sincronización no debe usarla.
- `src/components/views/Nutrition.tsx:21-23` — el álbum; al final dice «No se envían al servidor». No hay copia
  fuera del navegador: borrar los datos del sitio destruye el álbum (`docs/FUNCIONALIDADES.md` §3.5).
- `public/_headers:7` — CSP actual: `script-src 'self' 'unsafe-inline'` (bloquea el script de Google) y
  `connect-src 'self' https:` (amplio a propósito: la URL de la API la configura el usuario). No hay `frame-src`.
  No hay cabecera `Cross-Origin-Opener-Policy` (el popup de Google funciona sin tocarla; **no** añadir
  `same-origin`).
- `public/sw.js:33` — el service worker ignora todo lo que no sea del mismo origen o lleve `Authorization`: las
  llamadas a Drive no se cachean.
- `.github/workflows/pages.yml:32-36` — las variables `PUBLIC_*` del build; no existe `PUBLIC_GOOGLE_CLIENT_ID`.
- `tests/photo-vault.test.ts:1-20` — patrón de pruebas del álbum: `fake-indexeddb/auto` más un `localStorage` de
  mentira en `globalThis`.
- Google (documentación oficial, leída el 2026-11-11):
  - Identity Services, modelo de token: script `https://accounts.google.com/gsi/client`;
    `google.accounts.oauth2.initTokenClient({ client_id, scope, callback })`; `client.requestAccessToken()` debe
    dispararse con un gesto del usuario; la respuesta trae `access_token`; `google.accounts.oauth2.revoke(token, cb)`.
  - CSP que pide Google: `script-src https://accounts.google.com/gsi/client`, `frame-src
    https://accounts.google.com/gsi/`, `connect-src https://accounts.google.com/gsi/`.
  - Drive v3: subida multiparte `POST https://www.googleapis.com/upload/drive/v3/files?uploadType=multipart`,
    `Content-Type: multipart/related; boundary=…`, primera parte metadatos `application/json; charset=UTF-8`,
    segunda parte el contenido; **solo para archivos de 5 MB o menos**. Búsqueda:
    `appProperties has { key='…' and value='…' }`, `trashed = false`, `mimeType =
    'application/vnd.google-apps.folder'`, `spaces=drive`, paginación con `nextPageToken`/`pageToken`.
  - Con el scope `drive.file` la app solo ve y modifica los archivos que ella misma creó.
- El álbum admite fotos de hasta 8 MB (`photoVault.ts:22`): un blob cifrado puede superar los 5 MB del multiparte →
  hace falta la subida reanudable para los grandes.

### Decisiones

1. **Opcional y apagada por omisión.** Sin `PUBLIC_GOOGLE_CLIENT_ID` válido la sección no se dibuja y no se carga
   nada de Google. Con él, el script de Google se carga **solo** cuando el usuario pulsa «Conectar».
2. **Solo sube texto cifrado.** `driveSync` recibe los registros cifrados tal como están en IndexedDB; no importa
   `read()` ni la clave. Antes de cada subida comprueba la forma del registro y rechaza cualquier contenido que
   empiece con la firma de JPEG, PNG, GIF o WebP.
3. **La etiqueta no se sube** (está en claro en el dispositivo). En Drive viajan: el blob cifrado, el id, la fecha y
   el tipo MIME. Al restaurar, la etiqueta queda como «Restaurada desde Drive».
4. **Manifiesto:** un archivo con la sal y el registro `__check` (ninguno es secreto: sin la contraseña no abren
   nada). Si el manifiesto de Drive tiene otra sal, la sincronización se detiene: no se mezclan dos álbumes.
5. **Idempotencia por id:** cada archivo lleva `appProperties.califyPhotoId`. Antes de subir se lista lo que ya
   existe y solo se sube lo que falta. Repetir la sincronización no duplica.
6. **Token solo en memoria**, scope único `https://www.googleapis.com/auth/drive.file`, nunca en `localStorage`,
   `sessionStorage`, IndexedDB ni en una URL.
7. **Restaurar** solo sobre un álbum vacío (dispositivo nuevo o datos borrados): baja manifiesto y blobs y los
   importa cifrados. La contraseña sigue siendo la de siempre y no viaja a ninguna parte.
8. **No se propagan borrados** (borrar una foto local no la borra de Drive) en este plan.

### Formato en Drive

- Carpeta `Calify & Fit (álbum cifrado)` con `appProperties: { califyKind: 'folder' }`.
- Foto: nombre `calify-album-<id>.bin`, `Content-Type: application/octet-stream`, contenido = `'CFAV1'` (5 bytes
  ASCII) + IV (12 bytes) + texto cifrado; `appProperties: { califyKind: 'photo', califyPhotoId: <id>, califyTs:
  <timestamp>, califyMime: <mime> }`; `parents: [<carpeta>]`.
- Manifiesto: nombre `calify-album-manifest.json`, `appProperties: { califyKind: 'manifest' }`, contenido
  `VaultManifest` en JSON.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Hay un solo destino (Google Drive) y un solo flujo. Un *Strategy*
  de «proveedores de nube» tendría una implementación; un *Adapter* formal sobre `fetch` es lo que ya hace la
  inyección de dependencias por constructor (`{ fetch, getToken }`), que es la costura que necesitan las pruebas.
  Clases simples: `DriveSync` (lógica), `GoogleAuth` (token en memoria) y cuatro métodos nuevos en `PhotoVault`.

## Tarea 1 — `PhotoVault`: exportar e importar los registros cifrados

**Archivos:** `src/services/photoVault.ts`, `tests/photo-vault-export.test.ts` (nuevo, exacto).

**Contrato exacto (añadir; lo existente no cambia de comportamiento):**

```ts
export interface EncryptedPhotoRecord { id: string; iv: number[]; bytes: ArrayBuffer; timestamp: number; mime: string; label: string }
export interface VaultManifest { format: 'calify-album-v1'; salt: string; check: { iv: number[]; data: string } } // salt hex (32), data base64

export class PhotoVault {
  // …lo existente…
  listEncrypted(): Promise<EncryptedPhotoRecord[]>;   // sin __check, mismo orden que list(); no requiere desbloqueo; NO descifra
  manifest(): Promise<VaultManifest | null>;          // null si el álbum nunca se creó (sin sal o sin __check)
  isEmpty(): Promise<boolean>;                        // true si no hay sal, ni __check, ni fotos
  restore(manifest: VaultManifest, records: EncryptedPhotoRecord[]): Promise<number>; // devuelve cuántas importó
}
```

**Reglas de implementación:**

- `restore` exige `isEmpty()`; si no → `Error('El álbum de este dispositivo ya tiene contenido.')`. Valida
  `manifest.format === 'calify-album-v1'`, `salt` de 32 hex, `check.iv` de 12 enteros 0–255, y de cada registro: `id`
  UUID, `iv` de 12 enteros 0–255, `bytes.byteLength >= 17`, `mime` en `image/png|image/jpeg|image/webp`; lo que no
  cumpla → `Error('La copia de Drive está dañada o no es de Calify & Fit.')` **sin escribir nada** (se valida todo
  antes de la primera escritura). Escribe la sal en `localStorage['calify:photos-salt']`, el `__check` y los
  registros. Tras restaurar, el álbum queda **bloqueado**.
- `listEncrypted` y `manifest` no llaman a `crypto.subtle.decrypt` ni requieren clave.

**Test de aceptación (escribir primero, exactamente así):** `tests/photo-vault-export.test.ts`

```ts
import 'fake-indexeddb/auto';
import { describe, it, expect, beforeEach } from 'vitest';
import { readFileSync } from 'node:fs';
import { PhotoVault, type EncryptedPhotoRecord, type VaultManifest } from '../src/services/photoVault';

const PASS = 'contraseña-del-álbum-1';
const MARK = 'FOTO-EN-CLARO-XYZ';

function installLocalStorage() {
  const m = new Map<string, string>();
  Object.defineProperty(globalThis, 'localStorage', {
    value: { getItem: (k: string) => m.get(k) ?? null, setItem: (k: string, v: string) => { m.set(k, String(v)); }, removeItem: (k: string) => { m.delete(k); }, clear: () => m.clear() },
    configurable: true, writable: true,
  });
}

const photo = (name: string, body = MARK) => new File([new TextEncoder().encode(body.repeat(4))], name, { type: 'image/png' });
const text = (buf: ArrayBuffer) => new TextDecoder('latin1').decode(new Uint8Array(buf));

async function freshVault(): Promise<PhotoVault> {
  installLocalStorage();
  const v = new PhotoVault();
  await v.eraseAll();
  return v;
}

describe('PhotoVault: exportar e importar cifrado', () => {
  let vault: PhotoVault;
  beforeEach(async () => { vault = await freshVault(); });

  it('un álbum nuevo está vacío y no tiene manifiesto', async () => {
    expect(await vault.isEmpty()).toBe(true);
    expect(await vault.manifest()).toBeNull();
    expect(await vault.listEncrypted()).toEqual([]);
  });

  it('exporta los registros cifrados sin desbloquear y sin texto plano', async () => {
    await vault.unlock(PASS);
    const a = await vault.add(photo('a.png'), 'Frente');
    const b = await vault.add(photo('b.png'), 'Perfil');
    vault.lock();

    const records = await vault.listEncrypted();
    const manifest = await vault.manifest();

    expect(records.map(r => r.id).sort()).toEqual([a.id, b.id].sort());
    expect(records.every(r => r.iv.length === 12 && r.bytes.byteLength >= 17 && r.mime === 'image/png')).toBe(true);
    expect(records.some(r => text(r.bytes).includes(MARK))).toBe(false);
    expect(records.map(r => r.id)).not.toContain('__check');
    expect(manifest?.format).toBe('calify-album-v1');
    expect(manifest?.salt).toMatch(/^[0-9a-f]{32}$/);
    expect(manifest?.check.iv).toHaveLength(12);
    expect(await vault.isEmpty()).toBe(false);
  });

  it('restaura en un dispositivo vacío y se abre con la contraseña original', async () => {
    await vault.unlock(PASS);
    const a = await vault.add(photo('a.png'), 'Frente');
    const records = await vault.listEncrypted();
    const manifest = (await vault.manifest()) as VaultManifest;

    await vault.eraseAll();
    expect(await vault.isEmpty()).toBe(true);

    const restored = records.map(r => ({ ...r, label: 'Restaurada desde Drive' }));
    expect(await vault.restore(manifest, restored)).toBe(1);
    expect(vault.isUnlocked()).toBe(false);
    await expect(vault.unlock('otra-contraseña-mala')).rejects.toThrow(/incorrecta/);
    await vault.unlock(PASS);
    expect(await vault.list()).toEqual([{ id: a.id, timestamp: records[0]!.timestamp, label: 'Restaurada desde Drive' }]);
    expect(typeof (await vault.read(a.id))).toBe('string');
  });

  it('no restaura encima de un álbum con contenido', async () => {
    await vault.unlock(PASS);
    await vault.add(photo('a.png'), 'Frente');
    const records = await vault.listEncrypted();
    const manifest = (await vault.manifest()) as VaultManifest;

    await expect(vault.restore(manifest, records)).rejects.toThrow('ya tiene contenido');
  });

  it('rechaza una copia dañada sin escribir nada', async () => {
    await vault.unlock(PASS);
    await vault.add(photo('a.png'), 'Frente');
    const good = (await vault.listEncrypted())[0] as EncryptedPhotoRecord;
    const manifest = (await vault.manifest()) as VaultManifest;
    await vault.eraseAll();

    const bad: EncryptedPhotoRecord[][] = [
      [{ ...good, iv: [1, 2, 3] }],
      [{ ...good, id: "x' or name contains '" }],
      [{ ...good, bytes: new ArrayBuffer(4) }],
      [{ ...good, mime: 'text/html' }],
      [good, { ...good, id: 'no-uuid' }],
    ];
    for (const records of bad) {
      await expect(vault.restore(manifest, records)).rejects.toThrow('dañada');
      expect(await vault.isEmpty()).toBe(true);
    }
    await expect(vault.restore({ ...manifest, salt: 'zz' }, [good])).rejects.toThrow('dañada');
    await expect(vault.restore({ ...manifest, format: 'otro' } as unknown as VaultManifest, [good])).rejects.toThrow('dañada');
    expect(await vault.isEmpty()).toBe(true);
  });

  it('exportar no descifra', () => {
    const code = readFileSync('src/services/photoVault.ts', 'utf8');
    const body = (name: string) => code.slice(code.indexOf(`async ${name}(`), code.indexOf('}', code.indexOf(`async ${name}(`)) + 1);
    expect(body('listEncrypted')).not.toContain('decrypt');
    expect(body('manifest')).not.toContain('decrypt');
  });
});
```

**Verificación:**
- `bash $S/verificar.sh album-drive 1 --rojo 'npx -y node@24 ./node_modules/.bin/vitest run tests/photo-vault-export.test.ts'` (antes del código)
- `bash $S/verificar.sh album-drive 1 'npx -y node@24 ./node_modules/.bin/vitest run tests/photo-vault-export.test.ts tests/photo-vault.test.ts'` → los 6 tests nuevos y los existentes pasan.

## Tarea 2 — `DriveSync`: subida idempotente por id, nunca sin cifrar, y restauración

**Archivos:** `src/services/driveSync.ts` (nuevo), `tests/helpers/fakeDrive.ts` (nuevo, exacto), `tests/drive-sync.test.ts`
(nuevo, exacto).

**Contrato exacto:**

```ts
import type { EncryptedPhotoRecord, VaultManifest } from './photoVault';

export const DRIVE_SCOPE = 'https://www.googleapis.com/auth/drive.file';
export const DRIVE_FOLDER_NAME = 'Calify & Fit (álbum cifrado)';
export const MULTIPART_LIMIT = 5 * 1024 * 1024;
export const RESTORED_LABEL = 'Restaurada desde Drive';

export class PlaintextUploadError extends Error {}   // message: 'Se bloqueó una subida sin cifrar.'
export class DriveAuthError extends Error {}         // message: 'Vuelve a conectar Google Drive.'
export class DriveError extends Error { constructor(message: string, public status: number) }
export class AlbumMismatchError extends Error {}     // message: 'El álbum de Drive pertenece a otra contraseña o dispositivo. No se mezclan.'

export interface SyncResult { uploaded: string[]; skipped: string[]; failed: { id: string; message: string }[] }

export function assertEncrypted(record: EncryptedPhotoRecord): void;       // lanza PlaintextUploadError
export function packRecord(record: EncryptedPhotoRecord): Uint8Array;      // 'CFAV1' + iv + bytes (llama a assertEncrypted)
export function unpackRecord(packed: Uint8Array): { iv: number[]; bytes: ArrayBuffer }; // lanza DriveError('…', 0) si no empieza con 'CFAV1'

export class DriveSync {
  constructor(deps: { fetch: typeof fetch; getToken: () => Promise<string> });
  sync(records: EncryptedPhotoRecord[], manifest: VaultManifest): Promise<SyncResult>;
  restore(): Promise<{ manifest: VaultManifest; records: EncryptedPhotoRecord[] } | null>; // null si Drive no tiene manifiesto
}
```

**Reglas de implementación:**

- `assertEncrypted`: `id` UUID (`/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i`), `iv` de 12
  enteros 0–255, `bytes instanceof ArrayBuffer` con `byteLength >= 17`, y los primeros bytes **no** son `FF D8 FF`
  (JPEG), `89 50 4E 47` (PNG), `47 49 46 38` (GIF) ni `52 49 46 46` (RIFF/WebP). Cualquier incumplimiento →
  `PlaintextUploadError`.
- Todas las peticiones van a `https://www.googleapis.com/…` con `Authorization: Bearer <token>`; el token nunca va en
  la URL. `getToken()` se llama una vez por operación (`sync` o `restore`). Un 401 o 403 → `DriveAuthError`
  (la operación entera se rechaza). Otro estado no 2xx en listados, carpeta o manifiesto → `DriveError`.
- Los valores que se interpolan en `q` son solo literales del código o ids ya validados como UUID.
- `sync`, en este orden:
  1. Carpeta: `GET /drive/v3/files?q=appProperties has { key='califyKind' and value='folder' } and mimeType =
     'application/vnd.google-apps.folder' and trashed = false&spaces=drive&fields=files(id)`; si no hay, `POST
     /drive/v3/files` con JSON `{ name, mimeType, appProperties }`.
  2. Manifiesto: listar `califyKind='manifest'`. Si existe, `GET /drive/v3/files/<id>?alt=media` y comparar `salt`:
     distinta → `AlbumMismatchError`. Si no existe, subirlo (multiparte, `application/json`).
  3. Listar fotos: `q=appProperties has { key='califyKind' and value='photo' } and trashed = false`,
     `fields=nextPageToken,files(id,appProperties)`, `pageSize=1000`, siguiendo `nextPageToken`.
  4. Por cada registro, en orden: si su id ya está → `skipped`. Si no: `packRecord` (un `PlaintextUploadError` va a
     `failed` con su mensaje y **no** genera ninguna petición); subir; éxito → `uploaded`; fallo que no sea de
     autenticación → `failed` y sigue con el siguiente.
- Subida multiparte (empaquetado ≤ `MULTIPART_LIMIT`): cuerpo **exacto**

  ```text
  --<B>\r\nContent-Type: application/json; charset=UTF-8\r\n\r\n<metadatos JSON>\r\n--<B>\r\nContent-Type: <tipo>\r\n\r\n<bytes>\r\n--<B>--
  ```

  con cabecera `Content-Type: multipart/related; boundary=<B>` y `<B>` aleatorio (`crypto.randomUUID()`).
- Subida reanudable (empaquetado > `MULTIPART_LIMIT`): `POST /upload/drive/v3/files?uploadType=resumable` con
  `Content-Type: application/json; charset=UTF-8`, `X-Upload-Content-Type: application/octet-stream` y los metadatos;
  la respuesta trae la cabecera `Location`; después `PUT <Location>` con los bytes. Si `Location` no es legible
  (CORS), el registro va a `failed` con el mensaje «Foto demasiado grande para subirla desde este navegador.».
- `restore`: lista el manifiesto (sin él → `null`), lo baja, lista las fotos (paginado), baja cada una con
  `?alt=media`, `unpackRecord`, y arma `EncryptedPhotoRecord` con `id = califyPhotoId`, `timestamp =
  Number(califyTs)`, `mime = califyMime`, `label = RESTORED_LABEL`. Orden por `timestamp`.
- El módulo no importa `photoVault` (solo sus tipos), no usa `localStorage`/`sessionStorage`/`indexedDB` y no llama a
  `decrypt`.

**Ayudante de pruebas (exacto):** `tests/helpers/fakeDrive.ts`

```ts
/** Google Drive de mentira, en memoria, con lo justo de la API v3 que usa driveSync. */
export interface FakeFile { id: string; name: string; mimeType?: string; parents?: string[]; appProperties: Record<string, string>; content: Uint8Array; via: 'metadata' | 'multipart' | 'resumable' }
export interface FakeCall { method: string; url: string; authorization: string | null }

function indexOf(h: Uint8Array, n: Uint8Array, from = 0): number {
  outer: for (let i = from; i <= h.length - n.length; i++) {
    for (let j = 0; j < n.length; j++) if (h[i + j] !== n[j]) continue outer;
    return i;
  }
  return -1;
}

async function bodyBytes(body: BodyInit | null | undefined): Promise<Uint8Array> {
  if (body == null) return new Uint8Array();
  return new Uint8Array(await new Response(body).arrayBuffer());
}

function parseMultipart(body: Uint8Array, boundary: string): { metadata: Record<string, unknown>; media: Uint8Array } {
  const enc = new TextEncoder();
  const sep = enc.encode('\r\n\r\n');
  const metaStart = indexOf(body, sep) + 4;
  const metaEnd = indexOf(body, enc.encode(`\r\n--${boundary}`), metaStart);
  const mediaStart = indexOf(body, sep, metaEnd) + 4;
  const mediaEnd = body.length - enc.encode(`\r\n--${boundary}--`).length;
  return { metadata: JSON.parse(new TextDecoder().decode(body.slice(metaStart, metaEnd))), media: body.slice(mediaStart, mediaEnd) };
}

export function createFakeDrive(options: { pageSize?: number; status?: number; failUploadFor?: string } = {}) {
  const files: FakeFile[] = [];
  const calls: FakeCall[] = [];
  const sessions = new Map<string, Record<string, unknown>>();
  let seq = 0;
  const json = (data: unknown, status = 200, headers: Record<string, string> = {}) =>
    new Response(JSON.stringify(data), { status, headers: { 'Content-Type': 'application/json', ...headers } });

  function store(metadata: Record<string, unknown>, content: Uint8Array, via: FakeFile['via']): FakeFile {
    const file: FakeFile = {
      id: `file-${++seq}`, name: String(metadata.name ?? ''), mimeType: metadata.mimeType as string | undefined,
      parents: metadata.parents as string[] | undefined, appProperties: (metadata.appProperties ?? {}) as Record<string, string>, content, via,
    };
    files.push(file);
    return file;
  }

  const fetchImpl = (async (input: RequestInfo | URL, init: RequestInit = {}) => {
    const url = new URL(String(input));
    const method = (init.method ?? 'GET').toUpperCase();
    const headers = new Headers(init.headers);
    calls.push({ method, url: url.toString(), authorization: headers.get('Authorization') });

    if (options.status) return json({ error: { code: options.status } }, options.status);
    if (url.origin !== 'https://www.googleapis.com') return json({ error: 'host inesperado' }, 599);

    if (url.pathname.startsWith('/upload/session/') && method === 'PUT') {
      const metadata = sessions.get(url.pathname);
      if (!metadata) return json({}, 404);
      return json({ id: store(metadata, await bodyBytes(init.body), 'resumable').id });
    }

    if (url.pathname === '/upload/drive/v3/files' && method === 'POST') {
      const type = url.searchParams.get('uploadType');
      if (type === 'resumable') {
        const metadata = JSON.parse(new TextDecoder().decode(await bodyBytes(init.body))) as Record<string, unknown>;
        const path = `/upload/session/${++seq}`;
        sessions.set(path, metadata);
        return new Response(null, { status: 200, headers: { Location: `https://www.googleapis.com${path}` } });
      }
      if (type !== 'multipart') return json({}, 400);
      const boundary = /boundary=([^;]+)/.exec(headers.get('Content-Type') ?? '')?.[1];
      if (!boundary) return json({}, 400);
      const { metadata, media } = parseMultipart(await bodyBytes(init.body), boundary);
      const appProperties = (metadata.appProperties ?? {}) as Record<string, string>;
      if (options.failUploadFor && appProperties.califyPhotoId === options.failUploadFor) return json({}, 500);
      return json({ id: store(metadata, media, 'multipart').id });
    }

    if (url.pathname === '/drive/v3/files' && method === 'POST') {
      const metadata = JSON.parse(new TextDecoder().decode(await bodyBytes(init.body))) as Record<string, unknown>;
      return json({ id: store(metadata, new Uint8Array(), 'metadata').id });
    }

    if (url.pathname === '/drive/v3/files' && method === 'GET') {
      const q = url.searchParams.get('q') ?? '';
      const kind = /key='califyKind' and value='([a-z]+)'/.exec(q)?.[1];
      if (!kind || !q.includes('trashed = false') || url.searchParams.get('spaces') !== 'drive') return json({}, 400);
      const all = files.filter(f => f.appProperties.califyKind === kind);
      const size = options.pageSize ?? 1000;
      const start = Number(url.searchParams.get('pageToken') ?? 0);
      const page = all.slice(start, start + size).map(f => ({ id: f.id, name: f.name, appProperties: f.appProperties }));
      return json({ files: page, ...(start + size < all.length ? { nextPageToken: String(start + size) } : {}) });
    }

    const single = /^\/drive\/v3\/files\/([^/]+)$/.exec(url.pathname);
    if (single && method === 'GET' && url.searchParams.get('alt') === 'media') {
      const file = files.find(f => f.id === single[1]);
      return file ? new Response(file.content, { status: 200 }) : json({}, 404);
    }

    return json({ error: 'ruta no soportada por el Drive de prueba' }, 501);
  }) as typeof fetch;

  return {
    fetch: fetchImpl,
    files,
    calls,
    uploads: () => files.filter(f => f.appProperties.califyKind === 'photo'),
    uploadCalls: () => calls.filter(c => c.url.includes('/upload/')).length,
  };
}
```

**Test de aceptación (escribir primero, exactamente así):** `tests/drive-sync.test.ts`

```ts
import 'fake-indexeddb/auto';
import { describe, it, expect, beforeEach } from 'vitest';
import { readFileSync } from 'node:fs';
import { PhotoVault, type EncryptedPhotoRecord, type VaultManifest } from '../src/services/photoVault';
import { AlbumMismatchError, DriveAuthError, DriveSync, DRIVE_FOLDER_NAME, DRIVE_SCOPE, MULTIPART_LIMIT, PlaintextUploadError, RESTORED_LABEL, assertEncrypted, packRecord, unpackRecord } from '../src/services/driveSync';
import { createFakeDrive } from './helpers/fakeDrive';

const PASS = 'contraseña-del-álbum-1';
const MARK = 'FOTO-EN-CLARO-XYZ';
const TOKEN = 'token-de-prueba';

function installLocalStorage() {
  const m = new Map<string, string>();
  Object.defineProperty(globalThis, 'localStorage', {
    value: { getItem: (k: string) => m.get(k) ?? null, setItem: (k: string, v: string) => { m.set(k, String(v)); }, removeItem: (k: string) => { m.delete(k); }, clear: () => m.clear() },
    configurable: true, writable: true,
  });
}

const photo = (name: string) => new File([new TextEncoder().encode(MARK.repeat(8))], name, { type: 'image/png' });
const latin1 = (bytes: Uint8Array) => new TextDecoder('latin1').decode(bytes);
const sync = (drive: ReturnType<typeof createFakeDrive>) => new DriveSync({ fetch: drive.fetch, getToken: async () => TOKEN });
const uuid = (n: number) => `00000000-0000-4000-8000-${String(n).padStart(12, '0')}`;
const fakeRecord = (n: number, size = 64): EncryptedPhotoRecord => {
  const bytes = new Uint8Array(size).fill(7);
  bytes[0] = 0x10;
  return { id: uuid(n), iv: Array.from({ length: 12 }, (_, i) => i + n), bytes: bytes.buffer, timestamp: 1000 + n, mime: 'image/jpeg', label: 'Etiqueta privada' };
};
const MANIFEST: VaultManifest = { format: 'calify-album-v1', salt: 'ab'.repeat(16), check: { iv: Array.from({ length: 12 }, () => 1), data: 'AAAA' } };

describe('DriveSync', () => {
  let vault: PhotoVault;
  let records: EncryptedPhotoRecord[];
  let manifest: VaultManifest;

  beforeEach(async () => {
    installLocalStorage();
    vault = new PhotoVault();
    await vault.eraseAll();
    await vault.unlock(PASS);
    await vault.add(photo('a.png'), 'Frente');
    await vault.add(photo('b.png'), 'Perfil');
    vault.lock();
    records = await vault.listEncrypted();
    manifest = (await vault.manifest()) as VaultManifest;
  });

  it('sube los blobs cifrados, el manifiesto y la carpeta, sin texto plano ni etiquetas', async () => {
    const drive = createFakeDrive();
    const result = await sync(drive).sync(records, manifest);

    expect(result).toEqual({ uploaded: records.map(r => r.id), skipped: [], failed: [] });
    expect(drive.uploads()).toHaveLength(2);
    expect(drive.files.filter(f => f.appProperties.califyKind === 'folder').map(f => f.name)).toEqual([DRIVE_FOLDER_NAME]);
    expect(drive.files.filter(f => f.appProperties.califyKind === 'manifest')).toHaveLength(1);

    const folderId = drive.files.find(f => f.appProperties.califyKind === 'folder')!.id;
    for (const [i, file] of drive.uploads().entries()) {
      expect(file.name).toBe(`calify-album-${records[i]!.id}.bin`);
      expect(file.parents).toEqual([folderId]);
      expect(file.appProperties).toEqual({ califyKind: 'photo', califyPhotoId: records[i]!.id, califyTs: String(records[i]!.timestamp), califyMime: 'image/png' });
      expect(latin1(file.content.slice(0, 5))).toBe('CFAV1');
      expect(file.content).toEqual(packRecord(records[i]!));
    }
    const everything = drive.files.map(f => latin1(f.content) + JSON.stringify(f.appProperties) + f.name).join('|');
    expect(everything).not.toContain(MARK);
    expect(everything).not.toContain('Frente');
    expect(everything).not.toContain('Perfil');
    expect(everything).not.toContain(PASS);
  });

  it('es idempotente por id: repetir no duplica y solo sube lo nuevo', async () => {
    const drive = createFakeDrive();
    await sync(drive).sync(records, manifest);
    const before = drive.uploadCalls();

    const again = await sync(drive).sync(records, manifest);
    expect(again).toEqual({ uploaded: [], skipped: records.map(r => r.id), failed: [] });
    expect(drive.uploadCalls()).toBe(before);
    expect(drive.uploads()).toHaveLength(2);
    expect(drive.files.filter(f => f.appProperties.califyKind === 'folder')).toHaveLength(1);
    expect(drive.files.filter(f => f.appProperties.califyKind === 'manifest')).toHaveLength(1);

    const extra = fakeRecord(3);
    const third = await sync(drive).sync([...records, extra], manifest);
    expect(third.uploaded).toEqual([extra.id]);
    expect(third.skipped).toEqual(records.map(r => r.id));
    expect(drive.uploads()).toHaveLength(3);
  });

  it('la idempotencia sigue la paginación del listado', async () => {
    const drive = createFakeDrive({ pageSize: 2 });
    const many = [1, 2, 3, 4, 5].map(n => fakeRecord(n));
    await sync(drive).sync(many, MANIFEST);

    const again = await sync(drive).sync(many, MANIFEST);
    expect(again.uploaded).toEqual([]);
    expect(again.skipped).toHaveLength(5);
    expect(drive.uploads()).toHaveLength(5);
  });

  it('nunca sube algo sin cifrar', async () => {
    const drive = createFakeDrive();
    const jpeg = new Uint8Array(64); jpeg.set([0xff, 0xd8, 0xff, 0xe0]);
    const png = new Uint8Array(64); png.set([0x89, 0x50, 0x4e, 0x47]);
    const webp = new Uint8Array(64); webp.set([0x52, 0x49, 0x46, 0x46]);
    const good = fakeRecord(1);
    const bad: EncryptedPhotoRecord[] = [
      { ...fakeRecord(2), bytes: jpeg.buffer },
      { ...fakeRecord(3), bytes: png.buffer },
      { ...fakeRecord(4), bytes: webp.buffer },
      { ...fakeRecord(5), iv: [1, 2, 3] },
      { ...fakeRecord(6), bytes: new ArrayBuffer(8) },
      { ...fakeRecord(7), id: "x' or name contains '" },
    ];
    for (const record of bad) expect(() => assertEncrypted(record)).toThrow(PlaintextUploadError);
    expect(() => assertEncrypted(good)).not.toThrow();
    expect(() => packRecord(bad[0]!)).toThrow(PlaintextUploadError);

    const result = await sync(drive).sync([good, ...bad], MANIFEST);
    expect(result.uploaded).toEqual([good.id]);
    expect(result.failed.map(f => f.id)).toEqual(bad.map(r => r.id));
    expect(result.failed.every(f => f.message === 'Se bloqueó una subida sin cifrar.')).toBe(true);
    expect(drive.uploads()).toHaveLength(1);
    expect(drive.calls.some(c => c.url.includes("or name contains"))).toBe(false);
  });

  it('todas las peticiones van a googleapis con el token en la cabecera y nunca en la URL', async () => {
    const drive = createFakeDrive();
    await sync(drive).sync(records, manifest);
    await sync(drive).restore();

    expect(drive.calls.length).toBeGreaterThan(5);
    expect(drive.calls.every(c => c.url.startsWith('https://www.googleapis.com/'))).toBe(true);
    expect(drive.calls.every(c => c.authorization === `Bearer ${TOKEN}`)).toBe(true);
    expect(drive.calls.some(c => c.url.includes(TOKEN))).toBe(false);
  });

  it('un 401 o 403 pide reconectar', async () => {
    for (const status of [401, 403]) {
      const drive = createFakeDrive({ status });
      await expect(sync(drive).sync(records, manifest)).rejects.toBeInstanceOf(DriveAuthError);
      await expect(sync(drive).restore()).rejects.toBeInstanceOf(DriveAuthError);
    }
  });

  it('un fallo en una foto no detiene las demás', async () => {
    const drive = createFakeDrive({ failUploadFor: records[0]!.id });
    const result = await sync(drive).sync(records, manifest);

    expect(result.uploaded).toEqual([records[1]!.id]);
    expect(result.failed.map(f => f.id)).toEqual([records[0]!.id]);
  });

  it('usa la subida reanudable por encima de 5 MB', async () => {
    const drive = createFakeDrive();
    const big = fakeRecord(9, MULTIPART_LIMIT + 1);
    const small = fakeRecord(8);
    const result = await sync(drive).sync([small, big], MANIFEST);

    expect(result.failed).toEqual([]);
    const byId = (id: string) => drive.uploads().find(f => f.appProperties.califyPhotoId === id)!;
    expect(byId(small.id).via).toBe('multipart');
    expect(byId(big.id).via).toBe('resumable');
    expect(byId(big.id).content).toEqual(packRecord(big));
  });

  it('no mezcla álbumes con otra sal', async () => {
    const drive = createFakeDrive();
    await sync(drive).sync([fakeRecord(1)], MANIFEST);

    await expect(sync(drive).sync([fakeRecord(2)], { ...MANIFEST, salt: 'cd'.repeat(16) })).rejects.toBeInstanceOf(AlbumMismatchError);
    expect(drive.uploads()).toHaveLength(1);
  });

  it('empaqueta y desempaqueta sin pérdida', () => {
    const record = fakeRecord(1);
    const packed = packRecord(record);
    const unpacked = unpackRecord(packed);

    expect(packed.length).toBe(5 + 12 + record.bytes.byteLength);
    expect(unpacked.iv).toEqual(record.iv);
    expect(new Uint8Array(unpacked.bytes)).toEqual(new Uint8Array(record.bytes));
    expect(() => unpackRecord(new Uint8Array([1, 2, 3, 4, 5, 6]))).toThrow();
  });

  it('restaura desde Drive en un dispositivo vacío y abre con la contraseña original', async () => {
    const drive = createFakeDrive();
    await sync(drive).sync(records, manifest);
    await vault.eraseAll();

    expect(await sync(createFakeDrive()).restore()).toBeNull();

    const copy = await sync(drive).restore();
    expect(copy?.manifest).toEqual(manifest);
    expect(copy?.records.map(r => r.id)).toEqual(records.map(r => r.id));
    expect(copy?.records.every(r => r.label === RESTORED_LABEL)).toBe(true);

    expect(await vault.restore(copy!.manifest, copy!.records)).toBe(2);
    await vault.unlock(PASS);
    expect((await vault.list()).map(p => p.id).sort()).toEqual(records.map(r => r.id).sort());
    expect(typeof (await vault.read(records[0]!.id))).toBe('string');
  });

  it('el módulo no descifra, no persiste nada y pide un único scope', () => {
    const code = readFileSync('src/services/driveSync.ts', 'utf8');

    expect(DRIVE_SCOPE).toBe('https://www.googleapis.com/auth/drive.file');
    expect(new Set([...code.matchAll(/googleapis\.com\/auth\/[a-z.]+/g)].map(m => m[0]))).toEqual(new Set(['googleapis.com/auth/drive.file']));
    expect(code).not.toMatch(/decrypt|localStorage|sessionStorage|indexedDB|photoVault\.read|\.read\(/);
    expect(code).not.toMatch(/import\s+\{[^}]*\}\s+from\s+'\.\/photoVault'/);
    expect(code).toMatch(/import\s+type\s+\{[^}]*\}\s+from\s+'\.\/photoVault'/);
    expect(code).not.toMatch(/access_token=|[?&]key=/);
  });
});
```

**Verificación:**
- `bash $S/verificar.sh album-drive 2 --rojo 'npx -y node@24 ./node_modules/.bin/vitest run tests/drive-sync.test.ts'` (antes del código)
- `bash $S/verificar.sh album-drive 2 'npx -y node@24 ./node_modules/.bin/vitest run tests/drive-sync.test.ts'` → 12 tests pasan.
- `bash $S/verificar.sh album-drive 2 'npx -y node@24 ./node_modules/.bin/tsc --noEmit'` → 0 errores.

## Tarea 3 — Autorización con Google Identity Services, interruptor por variable y CSP

**Archivos:** `src/services/googleAuth.ts` (nuevo), `public/_headers`, `.github/workflows/pages.yml`, `Dockerfile`
(`ARG PUBLIC_GOOGLE_CLIENT_ID=`), `tests/google-auth.test.ts` (nuevo, exacto).

**Contrato exacto:**

```ts
export const GIS_SCRIPT_URL = 'https://accounts.google.com/gsi/client';
export function parseClientId(raw: string | undefined | null): string | null; // trim; válido solo si calza /^[0-9]+-[a-z0-9]+\.apps\.googleusercontent\.com$/
export function driveSyncEnabled(): boolean;                                   // parseClientId(import.meta.env.PUBLIC_GOOGLE_CLIENT_ID) !== null

export interface TokenClient { requestAccessToken(): void }
export interface GoogleOAuth2 {
  initTokenClient(config: { client_id: string; scope: string; callback: (r: { access_token?: string; expires_in?: number | string; error?: string }) => void; error_callback?: (e: { type?: string }) => void }): TokenClient;
  revoke(token: string, done?: () => void): void;
}

export class GoogleAuth {
  constructor(clientId: string, loadOAuth2?: () => Promise<GoogleOAuth2>, now?: () => number); // now en milisegundos (por omisión Date.now)
  getToken(): Promise<string>;   // reutiliza el token en memoria hasta 60 s antes de caducar
  hasToken(): boolean;
  disconnect(): Promise<void>;   // revoca en Google y olvida el token
}
export function loadGoogleOAuth2(doc?: Document): Promise<GoogleOAuth2>;  // inserta <script src=GIS_SCRIPT_URL async> una sola vez
```

**Reglas de implementación:**

- `getToken()`: sin token vigente llama a `initTokenClient({ client_id, scope: DRIVE_SCOPE, callback, error_callback })`
  y a `requestAccessToken()`. `access_token` presente → se guarda con su caducidad (`expires_in` segundos; si falta,
  3000). `error` o `error_callback` → rechaza con `Error('No se autorizó el acceso a Google Drive.')`. Comprobar en
  la referencia de la biblioteca (`developers.google.com/identity/oauth2/web/reference/js-reference`) los nombres
  `error_callback` y `expires_in` antes de darlos por buenos; si difieren, se ajusta el tipo y se anota.
- El token vive en un campo privado de la instancia. Nada de `localStorage`, `sessionStorage`, cookies ni IndexedDB.
- `loadGoogleOAuth2` es el **único** lugar del proyecto que nombra `accounts.google.com`; no hay ninguna etiqueta
  `<script>` de Google en `.astro` ni en `index.html`. Se invoca solo desde `getToken()` (gesto del usuario).
- `public/_headers`, misma línea de CSP, cambios exactos:
  - `script-src 'self' 'unsafe-inline' https://accounts.google.com/gsi/client`
  - `connect-src 'self' https: https://www.googleapis.com https://accounts.google.com/gsi/` (el `https:` genérico ya
    existía por la URL configurable de la API y se conserva; los dos orígenes de Google quedan explícitos)
  - añadir `frame-src https://accounts.google.com/gsi/`
  - el resto de la política y de las cabeceras no cambia. **No** se añade `Cross-Origin-Opener-Policy`.
- `pages.yml`: `PUBLIC_GOOGLE_CLIENT_ID: ${{ vars.PUBLIC_GOOGLE_CLIENT_ID || '' }}` junto a las demás `PUBLIC_*`.
  El client id de OAuth **no es un secreto** (queda en el bundle); el *client secret* no se usa ni se guarda.

**Test de aceptación (escribir primero, exactamente así):** `tests/google-auth.test.ts`

```ts
import { describe, it, expect } from 'vitest';
import { readFileSync, readdirSync, statSync } from 'node:fs';
import { join } from 'node:path';
import { GIS_SCRIPT_URL, GoogleAuth, parseClientId, type GoogleOAuth2 } from '../src/services/googleAuth';
import { DRIVE_SCOPE } from '../src/services/driveSync';

const CLIENT = '123456789012-abcdefghijklmnop.apps.googleusercontent.com';

function fakeOAuth2(reply: { access_token?: string; expires_in?: number; error?: string }) {
  const seen: { client_id: string; scope: string }[] = [];
  const revoked: string[] = [];
  let n = 0;
  const api: GoogleOAuth2 = {
    initTokenClient(config) {
      seen.push({ client_id: config.client_id, scope: config.scope });
      return { requestAccessToken: () => { n++; queueMicrotask(() => config.callback(reply.access_token ? { ...reply, access_token: `${reply.access_token}-${n}` } : reply)); } };
    },
    revoke(token, done) { revoked.push(token); done?.(); },
  };
  return { api, seen, revoked, requests: () => n };
}

function files(dir: string): string[] {
  return readdirSync(dir).flatMap(f => { const p = join(dir, f); return statSync(p).isDirectory() ? files(p) : [p]; });
}

describe('interruptor por PUBLIC_GOOGLE_CLIENT_ID', () => {
  it('solo acepta un client id de Google con la forma correcta', () => {
    expect(parseClientId(CLIENT)).toBe(CLIENT);
    expect(parseClientId(`  ${CLIENT}  `)).toBe(CLIENT);
    for (const bad of [undefined, null, '', '   ', 'abc', 'https://evil.example/x.apps.googleusercontent.com', `${CLIENT}.evil.example`, 'GOCSPX-secreto']) {
      expect(parseClientId(bad)).toBeNull();
    }
  });
});

describe('GoogleAuth', () => {
  it('pide un token con el scope drive.file y lo reutiliza en memoria', async () => {
    const g = fakeOAuth2({ access_token: 'tok', expires_in: 3600 });
    let now = 1_000_000;
    const auth = new GoogleAuth(CLIENT, async () => g.api, () => now);

    expect(auth.hasToken()).toBe(false);
    expect(await auth.getToken()).toBe('tok-1');
    expect(await auth.getToken()).toBe('tok-1');
    expect(g.requests()).toBe(1);
    expect(g.seen).toEqual([{ client_id: CLIENT, scope: DRIVE_SCOPE }]);

    now += 3_550_000;
    expect(await auth.getToken()).toBe('tok-2');
    expect(g.requests()).toBe(2);
  });

  it('si el usuario no autoriza, falla con un mensaje claro y no guarda nada', async () => {
    const g = fakeOAuth2({ error: 'access_denied' });
    const auth = new GoogleAuth(CLIENT, async () => g.api);

    await expect(auth.getToken()).rejects.toThrow('No se autorizó el acceso a Google Drive.');
    expect(auth.hasToken()).toBe(false);
  });

  it('desconectar revoca el token y lo olvida', async () => {
    const g = fakeOAuth2({ access_token: 'tok', expires_in: 3600 });
    const auth = new GoogleAuth(CLIENT, async () => g.api);
    await auth.getToken();

    await auth.disconnect();
    expect(g.revoked).toEqual(['tok-1']);
    expect(auth.hasToken()).toBe(false);
  });

  it('el token no se persiste y el script de Google solo se nombra en googleAuth.ts', () => {
    const code = readFileSync('src/services/googleAuth.ts', 'utf8');
    expect(GIS_SCRIPT_URL).toBe('https://accounts.google.com/gsi/client');
    expect(code).not.toMatch(/localStorage|sessionStorage|indexedDB|document\.cookie/);
    expect(code).not.toMatch(/client_secret|GOCSPX/);

    const others = files('src').filter(p => /\.(ts|tsx|astro|html)$/.test(p) && !p.endsWith('googleAuth.ts'));
    expect(others.filter(p => readFileSync(p, 'utf8').includes('accounts.google.com'))).toEqual([]);
  });
});

describe('CSP y build', () => {
  const headers = readFileSync('public/_headers', 'utf8');
  const csp = headers.split('\n').find(l => l.trim().startsWith('Content-Security-Policy:')) ?? '';
  const directive = (name: string) => csp.split(';').map(d => d.trim().replace(/^Content-Security-Policy:\s*/, '')).find(d => d.startsWith(`${name} `)) ?? '';

  it('permite el script de Google Identity Services y nada más de terceros', () => {
    expect(directive('script-src').split(' ').slice(1)).toEqual(["'self'", "'unsafe-inline'", 'https://accounts.google.com/gsi/client']);
    expect(directive('script-src')).not.toContain('*');
    expect(directive('script-src')).not.toContain("'unsafe-eval'");
  });

  it('permite conectar con googleapis y con el endpoint de Google Identity', () => {
    const connect = directive('connect-src').split(' ');
    expect(connect).toContain('https://www.googleapis.com');
    expect(connect).toContain('https://accounts.google.com/gsi/');
    expect(connect).toContain("'self'");
    expect(directive('frame-src')).toBe('frame-src https://accounts.google.com/gsi/');
  });

  it('conserva el resto del endurecimiento', () => {
    expect(directive('default-src')).toBe("default-src 'self'");
    expect(directive('frame-ancestors')).toBe("frame-ancestors 'none'");
    expect(directive('base-uri')).toBe("base-uri 'self'");
    expect(directive('form-action')).toBe("form-action 'self'");
    expect(headers).toContain('X-Frame-Options: DENY');
    expect(headers).toContain('Strict-Transport-Security: max-age=63072000');
    expect(headers).not.toMatch(/Cross-Origin-Opener-Policy:\s*same-origin\s*$/m);
  });

  it('el build recibe PUBLIC_GOOGLE_CLIENT_ID y ningún secreto de OAuth', () => {
    const workflow = readFileSync('.github/workflows/pages.yml', 'utf8');
    expect(workflow).toContain("PUBLIC_GOOGLE_CLIENT_ID: ${{ vars.PUBLIC_GOOGLE_CLIENT_ID || '' }}");
    expect(workflow).not.toMatch(/GOOGLE_CLIENT_SECRET|GOCSPX/);
  });
});
```

**Verificación:**
- `bash $S/verificar.sh album-drive 3 --rojo 'npx -y node@24 ./node_modules/.bin/vitest run tests/google-auth.test.ts'` (antes del código)
- `bash $S/verificar.sh album-drive 3 'npx -y node@24 ./node_modules/.bin/vitest run tests/google-auth.test.ts'` → 9 tests pasan.
- `bash $S/verificar.sh album-drive 3 'npx -y node@24 ./node_modules/.bin/vitest run'` → todos los archivos de test en verde (incluido `tests/no-plaintext-health.test.ts`).

## Tarea 4 — Sección «Copia en Google Drive» en el álbum, documentación y cierre

**Archivos:** `src/components/views/Nutrition.tsx`, `src/styles/global.css` (solo si hace falta), `docs/FUNCIONALIDADES.md`
(§3.5 y §5), `README.md` (variable nueva), `tests/album-drive-ui.test.ts` (nuevo, exacto).

**Reglas de implementación:**

- La sección se dibuja **solo** si `driveSyncEnabled()` y el álbum está desbloqueado. Sin client id no hay rastro de
  ella en el DOM.
- Contenido, dentro del panel del álbum:
  - Título «Copia en Google Drive (opcional)» y este texto literal: «Solo se suben los archivos ya cifrados. Google no
    puede ver tus fotos y, sin la contraseña del álbum, nadie puede abrirlas. Las etiquetas no se suben.».
  - Botón «Conectar y sincronizar» → `GoogleAuth.getToken()` (dentro del manejador del clic) →
    `DriveSync.sync(await photoVault.listEncrypted(), manifest)`. Resultado en una región `role="status"`
    `aria-live="polite"`: «Copia al día: N subidas, M ya estaban.» y, si hay fallos, «K no se pudieron subir.» en
    texto (no solo color).
  - Botón «Restaurar desde Drive», visible solo si el álbum no tiene fotos: baja la copia. Si el dispositivo ya tiene
    un álbum creado (sal presente) se muestra «Este dispositivo ya tiene un álbum. Para restaurar, borra los datos
    locales primero.»; si está vacío, restaura, bloquea y pide la contraseña original.
  - Botón «Desconectar Google» cuando hay token (`GoogleAuth.disconnect()`).
  - Errores en `role="alert"` con el mensaje de la excepción (`DriveAuthError`, `AlbumMismatchError`, etc.).
- Mientras trabaja: botones con `disabled` y `aria-busy`, texto «Sincronizando…». Sin spinner como único indicador.
- Accesibilidad WCAG 2.2 AA: botones reales con texto, foco visible, área táctil ≥ 44×44, contraste 4.5:1 en claro y
  oscuro con los tokens existentes, orden de tabulación natural, nada depende solo del color.
- Se corrige el texto final del álbum: «Datos cifrados en IndexedDB. No se envían al servidor de Calify; la copia en
  Google Drive es opcional y solo lleva archivos cifrados.».
- `docs/FUNCIONALIDADES.md` §3.5: fila nueva «Copia cifrada en Google Drive (opcional)» con sus límites (no propaga
  borrados, no sube etiquetas, requiere `PUBLIC_GOOGLE_CLIENT_ID`); §5: qué viaja a Google y qué no.
- `README.md`: `PUBLIC_GOOGLE_CLIENT_ID` (vacío = función oculta) y los orígenes de JavaScript autorizados que debe
  tener el OAuth client (`https://calify.hefesto-studio.cl`, y `http://localhost:4321` para desarrollo).

**Test de aceptación (escribir primero, exactamente así):** `tests/album-drive-ui.test.ts`

```ts
import { describe, it, expect } from 'vitest';
import { readFileSync } from 'node:fs';

const view = readFileSync('src/components/views/Nutrition.tsx', 'utf8');

describe('sección de Google Drive en el álbum', () => {
  it('queda detrás del interruptor y del desbloqueo', () => {
    expect(view).toContain('driveSyncEnabled()');
    expect(view).toMatch(/driveSyncEnabled\(\)\s*&&/);
    expect(view).toContain('Copia en Google Drive (opcional)');
  });

  it('explica qué se sube con el texto acordado', () => {
    expect(view).toContain('Solo se suben los archivos ya cifrados. Google no puede ver tus fotos y, sin la contraseña del álbum, nadie puede abrirlas. Las etiquetas no se suben.');
  });

  it('sincroniza con los registros cifrados, nunca con las fotos descifradas', () => {
    expect(view).toContain('photoVault.listEncrypted()');
    expect(view).not.toMatch(/\.sync\([^)]*urls/);
    expect(view).not.toMatch(/\.sync\([^)]*photoVault\.read/);
  });

  it('anuncia el resultado y los errores de forma accesible', () => {
    expect(view).toMatch(/role="status"[^>]*aria-live="polite"|aria-live="polite"[^>]*role="status"/);
    expect(view).toContain('aria-busy');
    expect(view).toContain('Conectar y sincronizar');
    expect(view).toContain('Restaurar desde Drive');
    expect(view).toContain('Desconectar Google');
  });

  it('la documentación describe la copia y sus límites', () => {
    const docs = readFileSync('docs/FUNCIONALIDADES.md', 'utf8');
    const readme = readFileSync('README.md', 'utf8');
    expect(docs).toContain('Copia cifrada en Google Drive');
    expect(docs).toContain('drive.file');
    expect(readme).toContain('PUBLIC_GOOGLE_CLIENT_ID');
  });
});
```

**Verificación (final):**
- `--rojo` del test nuevo antes del código.
- `bash $S/verificar.sh album-drive final 'npx -y node@24 ./node_modules/.bin/astro check && npx -y node@24 ./node_modules/.bin/tsc --noEmit'` → 0 errores.
- `bash $S/verificar.sh album-drive final 'npx -y node@24 ./node_modules/.bin/vitest run'` → todo verde.
- `bash $S/verificar.sh album-drive final 'npx -y node@24 ./node_modules/.bin/astro build && node scripts/write-precache.mjs'` → build OK.
- `bash $S/verificar.sh album-drive final 'PUBLIC_GOOGLE_CLIENT_ID= npx -y node@24 ./node_modules/.bin/astro build'` → el build sin client id termina bien (la función queda oculta en tiempo de ejecución; se comprueba en el navegador, abajo).
- `bash $S/verificar.sh album-drive final 'red-team-fuzzer .'` y `bash $S/verificar.sh album-drive final 'universal-pattern-detector --with-semgrep .'` → salida 0.
- Verificación en navegador (`astro preview` + chrome-devtools o Playwright MCP), registrada en `verificacion.txt` con
  capturas en escritorio y móvil, claro y oscuro:
  1. Sin `PUBLIC_GOOGLE_CLIENT_ID`: el álbum desbloqueado no muestra la sección y la pestaña de red no tiene ninguna
     petición a `google.com` ni `googleapis.com`.
  2. Con un client id de forma válida (aunque sea de prueba): la sección aparece; **antes** del clic no hay
     peticiones a Google; tras el clic se pide `https://accounts.google.com/gsi/client` y la consola no muestra
     violaciones de CSP.
  3. Recorrido completo por teclado de la sección; foco visible en los tres botones.
  La autorización real y una subida real quedan para César (necesita su OAuth client): ver «Fuera de alcance».

**Criterios de aceptación:** los cuatro archivos de test nuevos en verde, ningún test previo eliminado ni relajado,
build y check limpios, sin dependencias nuevas en `package.json`, un commit local por tarea.

## Fuera de alcance

- Crear el OAuth client de tipo «Aplicación web» en Google Cloud, publicar la pantalla de consentimiento y cargar la
  variable `PUBLIC_GOOGLE_CLIENT_ID` en GitHub: solo César.
- Prueba con una cuenta real de Google (autorizar, subir, restaurar en otro navegador) y confirmar en vivo que la
  cabecera `Location` de la subida reanudable es legible desde el navegador: la hace el coordinador con César cuando
  exista el client id. Si no fuera legible, las fotos de más de 5 MB quedan como «no se pudieron subir» (ya previsto).
- Propagar borrados a Drive, sincronización automática o en segundo plano, resolución de conflictos entre dos
  dispositivos con álbumes distintos, y cifrar la etiqueta para poder subirla.
- Copia en Drive del espacio cifrado (`secureStore`: diario, peso, pauta): hoy se exporta a archivo desde «Mis metas».
- CSP en `nginx.conf` (la imagen Docker local no define CSP) y estrechar el `connect-src https:` genérico.
- Cambios en `calify-fit-api`. Push y despliegue: los hace el arquitecto tras la revisión.

PLAN_LISTO
