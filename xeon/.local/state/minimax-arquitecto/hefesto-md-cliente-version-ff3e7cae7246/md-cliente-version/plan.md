# Plan md-cliente-version — el cliente lleva la versión del servidor por registro

Rama `feature/md-cliente-version` (desde `feature/md-sync` 3bf22d1). Paquete: `packages/hefesto-mobile-ui`.
Spec §5: `docs/superpowers/specs/2026-11-26-motor-declarativo-design.md:146-147`.

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todos los comandos `verificar.sh` se corren desde la raíz
del repo (el worktree). Antes de la Tarea 1, una sola vez: `cd packages/hefesto-mobile-ui && npm ci`
(`node_modules/` está ignorado por `packages/hefesto-mobile-ui/.gitignore`; no crear enlaces simbólicos hacia fuera
del repo). Commits: uno por tarea, mensaje en español, `git commit --only -- <rutas de la tarea>`, sin atribución a
ninguna IA.

Los tests y los diffs de este plan se ejecutaron contra un prototipo antes de sellar: los conteos de «salida
esperada» son reales. Si un test falla por *timeout* de 5 s en un archivo que esta tarea no toca (la máquina estaba
cargada), se vuelve a correr una vez; no se cambian tiempos de espera.

## Diagnóstico

**El cliente fija `base_version` al encolar y nunca usa lo que el servidor le devuelve.**

- `packages/hefesto-mobile-ui/src/outbox/engine.ts:153` — `save(..., baseVersion = null)`: la versión la decide quien
  llama. `engine.ts:180` la copia a la mutación (`newEntry`), y `engine.ts:166-175` lee `previous.version` del
  registro local pero solo para reescribirlo en el registro, no para la mutación.
- `engine.ts:309-313` — `send()` manda `base_version: e.baseVersion`, el valor congelado al encolar. Un registro
  creado offline y editado antes del primer envío queda con `baseVersion: null` para siempre.
- `engine.ts:343-351` — con `applied` solo se actualiza `record.version` del registro local. Ese dato (a) no se usa
  para ninguna mutación, (b) desaparece cuando el registro se borra localmente (`engine.ts:190-191`, `remove`), así
  que un `delete` nunca puede llevar versión, y (c) en SQLite es la columna en claro `_version`
  (`src/storage/tauri-sql.ts:35-36`), fuera del sellado.
- `engine.ts:353-354` — `duplicate` descarta `server_version`. Si el servidor aplicó y la respuesta se perdió, el
  reintento vuelve `duplicate` con la versión nueva y el cliente la ignora: la edición siguiente sale atrasada.
- `engine.ts:228-244` (`eligibleBatch`) y `engine.ts:263-303` (`runFlush`) ya garantizan lo que hace falta: por
  registro sale solo la mutación más antigua, y los resultados de un lote se aplican antes de armar el siguiente.
  Resolver la versión **al enviar** basta; no hay que tocar el orden.
- `engine.ts:114` — `server_version` se acepta con `typeof === 'number'`: un `1.5` o un `-1` pasarían y después el
  servidor rechazaría la mutación con `invalid_base_version`.

**Servidor (leído, sin defecto; no se toca).**

- `packages/hefesto-php/src/Declarativo/Sync/SyncBatchProcessor.php:179-182` — con `server_wins` y registro
  existente, `base_version !== versión actual` (incluido `null`) responde `conflict` con la versión actual. Con
  `last_write_wins` no se mira `base_version`. `append_only` solo admite `create` (`:117`).
- `SyncBatchProcessor.php:191` y `:233-255` (`write`) — `server_version` de un `applied`: `create` → 1 (`0 + 1`),
  `update` → `actual + 1`, `delete` → `null`.
- `packages/hefesto-php/src/Declarativo/Sync/SyncLedger.php:36-38` — `duplicate` devuelve el `server_version` que
  quedó en el libro al aplicarse.
- `packages/hefesto-php/src/Declarativo/Sync/Mutation.php:45-48` — `base_version` es entero ≥ 0 o `null`.
- Cubierto por `packages/hefesto-php/tests/Declarativo/Sync/SyncBatchProcessorTest.php:170-198`.

Conclusión: el falso `conflict` es solo del cliente. El servidor ya entrega todo lo necesario.

**Almacenamiento.**

- `packages/hefesto-mobile-ui/src/storage/types.ts:26-48` — `StorageAdapter` no tiene dónde guardar una versión por
  `(entity, record_id)` que sobreviva al borrado del registro.
- `src/storage/indexeddb.ts:7` (`DB_VERSION = 2`), `:137-157` (`open`, crea los almacenes), `:209-225` (sellado con
  AAD por fila). `src/storage/schema-sync.ts:63-68` crea las tablas internas de SQLite.
- `tests/indexeddb.test.ts:58` fija la lista exacta de almacenes: hay que agregarle el nuevo.

**Diseño.**

1. `StorageAdapter` gana `getServerVersion(entity, recordId)` y `putServerVersion(entity, recordId, version)`.
   Cada adaptador guarda la versión **sellada** (AES-GCM, AAD `_hefesto_versions:<entity>:<id>`) en un almacén/tabla
   propio `_hefesto_versions`. Una fila que no abre (otra clave, sellado alterado o copiado a otra fila) o cuyo
   contenido no es un entero seguro ≥ 0 se lee como `null` (desconocida): falla cerrado, porque sin versión
   `server_wins` responde `conflict`. Cualquier otro error se propaga.
2. El engine, con `applied` o `duplicate`, guarda la versión **antes** de que la mutación salga del outbox; un
   `delete` la olvida; un `duplicate` nunca la hace retroceder. Sigue reflejándola en `record.version`.
3. El engine resuelve `base_version` **al enviar**: para `update`/`delete`, la mayor entre la que traía la mutación y
   la guardada; `create` viaja con la suya.
4. Un `conflict` **no** guarda la versión que trae: adoptarla dejaría que la siguiente edición local pisara datos
   del servidor que el cliente nunca leyó. Tras un conflicto real el registro sigue en conflicto hasta que un pull
   (fuera de alcance) lo relea y llame a `putServerVersion`.
5. El engine no trae registros del servidor (no hay pull), así que no hay «registros leídos» que sembrar. Quien ya
   tenga una versión leída del servidor la sigue pasando por el parámetro `baseVersion` de `save`/`remove`, que se
   conserva.

## Patrones de diseño (Refactoring Guru)

**No.** No se introduce ningún patrón nuevo: el cambio agrega dos métodos a la interfaz `StorageAdapter`, que ya es
el Adapter del paquete (`src/storage/types.ts:22-25`), y sus dos implementaciones. La regla de conveniencia de
Adapter dice que si la capa ya existe se reutiliza, y eso es lo que se hace; un Repository o un Decorator aparte para
dos métodos sería sobrediseño.

## Tarea 1: almacén sellado de versiones en `StorageAdapter` y sus dos adaptadores

**Archivos**

- Modificar: `packages/hefesto-mobile-ui/src/storage/types.ts`, `src/storage/indexeddb.ts`,
  `src/storage/schema-sync.ts`, `src/storage/tauri-sql.ts`.
- Modificar tests: `packages/hefesto-mobile-ui/tests/storage-contract.ts`, `tests/indexeddb.test.ts`,
  `tests/tauri-sql.test.ts`, `tests/schema-sync.test.ts`, `tests/exports.test.ts`.
- No tocar `src/outbox/engine.ts` en esta tarea.

**Firmas exactas** (en `src/storage/types.ts`)

```ts
// dentro de `interface StorageAdapter`, después de `writeWithOutbox`:
getServerVersion(entity: string, recordId: string): Promise<number | null>;
putServerVersion(entity: string, recordId: string, version: number | null): Promise<void>;

// exportadas, al final del archivo:
export function validServerVersion(value: unknown): number | null; // entero seguro ≥ 0, si no `null`
export function assertServerVersion(version: number): void;         // lanza RangeError si no lo es
```

`src/storage/schema-sync.ts` exporta además `VERSIONS_TABLE = '_hefesto_versions'`.

**Paso 1 — tests primero (rojo)**

a) `tests/storage-contract.ts`: dentro de `runStorageContract`, después del último `it` (`'writeWithOutbox no deja
el registro si la mutación está repetida'`) y antes del cierre `});` del `describe`, agregar exactamente:

```ts
    it('la versión del servidor parte desconocida', async () => {
      expect(await s.getServerVersion('RemateCierre', mid(0xaa))).toBeNull();
    });

    it('guarda, reemplaza y olvida la versión del servidor', async () => {
      await s.putServerVersion('RemateCierre', mid(0xaa), 1);
      expect(await s.getServerVersion('RemateCierre', mid(0xaa))).toBe(1);
      await s.putServerVersion('RemateCierre', mid(0xaa), 7);
      expect(await s.getServerVersion('RemateCierre', mid(0xaa))).toBe(7);
      await s.putServerVersion('RemateCierre', mid(0xaa), 0);
      expect(await s.getServerVersion('RemateCierre', mid(0xaa))).toBe(0);
      await s.putServerVersion('RemateCierre', mid(0xaa), null);
      expect(await s.getServerVersion('RemateCierre', mid(0xaa))).toBeNull();
      await expect(s.putServerVersion('RemateCierre', mid(0xaa), null)).resolves.toBeUndefined();
    });

    it('la versión del servidor se separa por entidad y por registro', async () => {
      await s.putServerVersion('RemateCierre', mid(1), 4);
      await s.putServerVersion('FichaComercio', mid(1), 9);
      await s.putServerVersion('RemateCierre', mid(2), 2);
      expect(await s.getServerVersion('RemateCierre', mid(1))).toBe(4);
      expect(await s.getServerVersion('FichaComercio', mid(1))).toBe(9);
      expect(await s.getServerVersion('RemateCierre', mid(2))).toBe(2);
      expect(await s.getServerVersion('FichaComercio', mid(2))).toBeNull();
      await s.putServerVersion('RemateCierre', mid(1), null);
      expect(await s.getServerVersion('RemateCierre', mid(1))).toBeNull();
      expect(await s.getServerVersion('FichaComercio', mid(1))).toBe(9);
    });

    it('la versión del servidor no depende del registro local ni lo toca', async () => {
      const r = remateRecord();
      await s.putRecord(remate, r);
      await s.putServerVersion('RemateCierre', r.id, 3);
      expect(await s.getRecord(remate, r.id)).toEqual(r);
      await s.deleteRecord(remate, r.id);
      expect(await s.getServerVersion('RemateCierre', r.id)).toBe(3);
    });

    it.each([1.5, -1, Number.NaN, Number.MAX_SAFE_INTEGER + 1])('rechaza una versión que no es un entero seguro ≥ 0: %s', async (mala) => {
      await expect(s.putServerVersion('RemateCierre', mid(0xaa), mala)).rejects.toBeInstanceOf(RangeError);
      expect(await s.getServerVersion('RemateCierre', mid(0xaa))).toBeNull();
    });
```

b) `tests/indexeddb.test.ts`:

- Línea 4: `import { CryptoIntegrityError, generateStorageKey, sealJson } from '../src/crypto';`
- Línea 58, la lista de almacenes pasa a ser:
  `expect(Object.keys(dump).sort()).toEqual(['_hefesto_outbox', '_hefesto_outbox_quarantine', '_hefesto_versions', 'records']);`
- Al final del archivo, agregar exactamente:

```ts
describe('IndexedDbAdapter: versión del servidor', () => {
  it('queda sellada: la fila solo expone entidad, id y el sellado', async () => {
    const idb = new IDBFactory();
    const a = new IndexedDbAdapter({ dbName: 'version-reposo', key: await generateStorageKey(), indexedDB: idb });
    await a.ensureSchema([await golden('remate_cierre')]);
    await a.putServerVersion('RemateCierre', mid(1), 41);
    const filas = (await rawDump(idb, 'version-reposo'))._hefesto_versions as Array<Record<string, unknown>>;
    expect(filas).toHaveLength(1);
    expect(Object.keys(filas[0]!).sort()).toEqual(['entity', 'id', 'sealed']);
    expect(filas[0]).toMatchObject({ entity: 'RemateCierre', id: mid(1) });
    expect(String(filas[0]!.sealed)).toMatch(/^v1\./);
  });

  it('un sellado de versión copiado bajo otro registro u otra entidad se lee como desconocido', async () => {
    const idb = new IDBFactory();
    const a = new IndexedDbAdapter({ dbName: 'version-mover', key: await generateStorageKey(), indexedDB: idb });
    await a.ensureSchema([await golden('remate_cierre')]);
    await a.putServerVersion('RemateCierre', mid(1), 5);
    const fila = (await rawDump(idb, 'version-mover'))._hefesto_versions?.[0] as { entity: string; id: string; sealed: string };
    await rawPut(idb, 'version-mover', '_hefesto_versions', { ...fila, id: mid(2) });
    await rawPut(idb, 'version-mover', '_hefesto_versions', { ...fila, entity: 'FichaComercio' });
    expect(await a.getServerVersion('RemateCierre', mid(2))).toBeNull();
    expect(await a.getServerVersion('FichaComercio', mid(1))).toBeNull();
    expect(await a.getServerVersion('RemateCierre', mid(1))).toBe(5);
  });

  it('un sellado alterado o de otra clave se lee como desconocido y se puede volver a escribir', async () => {
    const idb = new IDBFactory();
    const a = new IndexedDbAdapter({ dbName: 'version-clave', key: await generateStorageKey(), indexedDB: idb });
    await a.ensureSchema([await golden('remate_cierre')]);
    await a.putServerVersion('RemateCierre', mid(1), 5);
    const b = new IndexedDbAdapter({ dbName: 'version-clave', key: await generateStorageKey(), indexedDB: idb });
    expect(await b.getServerVersion('RemateCierre', mid(1))).toBeNull();
    await rawPut(idb, 'version-clave', '_hefesto_versions', { entity: 'RemateCierre', id: mid(1), sealed: 'v1.AAAAAAAAAAAAAAAA.AAAA' });
    expect(await a.getServerVersion('RemateCierre', mid(1))).toBeNull();
    await a.putServerVersion('RemateCierre', mid(1), 6);
    expect(await a.getServerVersion('RemateCierre', mid(1))).toBe(6);
  });

  it('un contenido sellado que no es una versión válida se lee como desconocido', async () => {
    const idb = new IDBFactory();
    const key = await generateStorageKey();
    const a = new IndexedDbAdapter({ dbName: 'version-forma', key, indexedDB: idb });
    await a.ensureSchema([await golden('remate_cierre')]);
    for (const contenido of [{ version: 1.5 }, { version: -1 }, { version: '3' }, {}, null, 7]) {
      const sealed = await sealJson(key, `_hefesto_versions:RemateCierre:${mid(1)}`, contenido);
      await rawPut(idb, 'version-forma', '_hefesto_versions', { entity: 'RemateCierre', id: mid(1), sealed });
      expect(await a.getServerVersion('RemateCierre', mid(1))).toBeNull();
    }
  });

  it('una base creada con la versión 2 del esquema gana el almacén de versiones sin perder datos', async () => {
    const idb = new IDBFactory();
    const key = await generateStorageKey();
    const remate = await golden('remate_cierre');
    await new Promise<void>((resolve, reject) => {
      const req = idb.open('version-migra', 2);
      req.onupgradeneeded = () => {
        req.result.createObjectStore('records', { keyPath: ['entity', 'id'] });
        req.result.createObjectStore('_hefesto_outbox', { keyPath: 'mutationId' });
        req.result.createObjectStore('_hefesto_outbox_quarantine', { keyPath: 'mutationId' });
      };
      req.onerror = () => reject(req.error);
      req.onsuccess = () => { req.result.close(); resolve(); };
    });
    const sealed = await sealJson(key, `records:RemateCierre:${mid(0xaa)}`, remateRecord());
    await rawPut(idb, 'version-migra', 'records', { entity: 'RemateCierre', id: mid(0xaa), sealed });
    const a = new IndexedDbAdapter({ dbName: 'version-migra', key, indexedDB: idb });
    await a.ensureSchema([remate]);
    expect(await a.getRecord(remate, mid(0xaa))).toEqual(remateRecord());
    expect(await a.getServerVersion('RemateCierre', mid(0xaa))).toBeNull();
    await a.putServerVersion('RemateCierre', mid(0xaa), 2);
    expect(await a.getServerVersion('RemateCierre', mid(0xaa))).toBe(2);
  });
});
```

c) `tests/tauri-sql.test.ts`: al final del archivo, agregar exactamente:

```ts
describe('TauriSqlAdapter: versión del servidor', () => {
  it('queda sellada en _hefesto_versions y nunca se concatena en el SQL', async () => {
    const { db, driver, log } = memoryDriver();
    const a = new TauriSqlAdapter({ driver, key: await generateStorageKey() });
    await a.ensureSchema([await golden('remate_cierre')]);
    await a.putServerVersion('RemateCierre', mid(1), 41);
    await a.putServerVersion('RemateCierre', mid(1), 42);
    const filas = db.prepare('SELECT * FROM "_hefesto_versions"').all() as Array<Record<string, unknown>>;
    expect(filas).toHaveLength(1);
    expect(Object.keys({ ...filas[0] }).sort()).toEqual(['entity', 'record_id', 'sealed']);
    expect(filas[0]).toMatchObject({ entity: 'RemateCierre', record_id: mid(1) });
    expect(String(filas[0]!.sealed)).toMatch(/^v1\./);
    expect(await a.getServerVersion('RemateCierre', mid(1))).toBe(42);
    await a.putServerVersion('RemateCierre', mid(1), null);
    expect(db.prepare('SELECT COUNT(*) AS n FROM "_hefesto_versions"').get()).toMatchObject({ n: 0 });
    for (const l of log.filter((x) => x.sql.includes('_hefesto_versions'))) {
      expect(l.sql).not.toContain('RemateCierre');
      expect(l.sql).not.toContain(mid(1));
    }
  });

  it('un sellado de versión copiado a otra fila, alterado o de otra clave se lee como desconocido', async () => {
    const { db, driver } = memoryDriver();
    const a = new TauriSqlAdapter({ driver, key: await generateStorageKey() });
    await a.ensureSchema([await golden('remate_cierre')]);
    await a.putServerVersion('RemateCierre', mid(1), 5);
    await a.putServerVersion('RemateCierre', mid(2), 1);
    db.prepare('UPDATE "_hefesto_versions" SET "sealed" = (SELECT "sealed" FROM "_hefesto_versions" WHERE "record_id" = ?) WHERE "record_id" = ?').run(mid(1), mid(2));
    expect(await a.getServerVersion('RemateCierre', mid(2))).toBeNull();
    expect(await a.getServerVersion('RemateCierre', mid(1))).toBe(5);
    const b = new TauriSqlAdapter({ driver, key: await generateStorageKey() }); // otra clave
    expect(await b.getServerVersion('RemateCierre', mid(1))).toBeNull();
    db.prepare('UPDATE "_hefesto_versions" SET "sealed" = ? WHERE "record_id" = ?').run('v1.AAAAAAAAAAAAAAAA.AAAA', mid(1));
    expect(await a.getServerVersion('RemateCierre', mid(1))).toBeNull();
    await a.putServerVersion('RemateCierre', mid(1), 6);
    expect(await a.getServerVersion('RemateCierre', mid(1))).toBe(6);
  });

  it('un error del driver que no es de integridad se propaga', async () => {
    const { driver } = memoryDriver();
    const a = new TauriSqlAdapter({ driver, key: await generateStorageKey() });
    await expect(a.getServerVersion('RemateCierre', mid(1))).rejects.toThrow(/_hefesto_versions/);
  });
});
```

d) `tests/schema-sync.test.ts`: al final del archivo, agregar exactamente:

```ts
describe('SqliteSchemaSync: versiones del servidor', () => {
  it('crea _hefesto_versions con clave (entity, record_id) y es idempotente', async () => {
    const { db, driver } = memoryDriver();
    const sync = new SqliteSchemaSync(driver);
    await sync.sync([await golden('remate_cierre')]);
    await sync.sync([await golden('remate_cierre')]);
    const c = cols(db, '_hefesto_versions');
    expect(c.map((x) => [x.name, x.type, x.pk])).toEqual([['entity', 'TEXT', 1], ['record_id', 'TEXT', 2], ['sealed', 'TEXT', 0]]);
  });
});
```

e) `tests/exports.test.ts`: en la lista de nombres, agregar `'validServerVersion'` (por ejemplo antes de
`'OfflineOutboxEngine'`).

Verificación en rojo:

```bash
bash $S/verificar.sh md-cliente-version 1 --rojo 'cd packages/hefesto-mobile-ui && npx vitest run tests/indexeddb.test.ts tests/tauri-sql.test.ts tests/schema-sync.test.ts tests/exports.test.ts'
```

Salida esperada: Vitest termina con código distinto de 0 (fallan los tests nuevos con
`getServerVersion is not a function` / `putServerVersion is not a function`, el de la lista de almacenes, el de
`_hefesto_versions` y el de exportaciones); `verificar.sh --rojo` sale 0.

**Paso 2 — implementación.** Aplicar estos diffs tal cual (son más cortos que describirlos):

```diff
--- a/packages/hefesto-mobile-ui/src/storage/types.ts
+++ b/packages/hefesto-mobile-ui/src/storage/types.ts
@@ -45,6 +45,25 @@
   updateOutbox(entry: OutboxEntry): Promise<void>;
   removeOutbox(mutationIds: readonly string[]): Promise<void>;
   writeWithOutbox(manifest: LoadedManifest, write: RecordWrite, entry: OutboxEntry): Promise<void>;
+  /**
+   * Última versión del servidor conocida para `(entity, recordId)`, o `null` si no se conoce. No depende de que el
+   * registro local exista. Una fila que no abre (otra clave, sellado alterado o movido) se lee como `null`.
+   */
+  getServerVersion(entity: string, recordId: string): Promise<number | null>;
+  /** Guarda la versión (entero seguro ≥ 0; otro valor lanza `RangeError`); `null` la olvida. */
+  putServerVersion(entity: string, recordId: string, version: number | null): Promise<void>;
+}
+
+/** Una versión del servidor utilizable (entero seguro ≥ 0), o `null` si el valor no lo es. */
+export function validServerVersion(value: unknown): number | null {
+  return typeof value === 'number' && Number.isSafeInteger(value) && value >= 0 ? value : null;
+}
+
+/** Lanza `RangeError` si `version` no es una versión del servidor utilizable. */
+export function assertServerVersion(version: number): void {
+  if (validServerVersion(version) === null) {
+    throw new RangeError(`Versión del servidor no permitida: ${JSON.stringify(version)}`);
+  }
 }
 
 /** Quita de `data` los campos vacíos (`null`/`undefined`). */
```

```diff
--- a/packages/hefesto-mobile-ui/src/storage/indexeddb.ts
+++ b/packages/hefesto-mobile-ui/src/storage/indexeddb.ts
@@ -1,19 +1,21 @@
 import { CryptoIntegrityError, openJson, sealJson } from '../crypto';
 import type { LoadedManifest } from '../types';
-import { DuplicateMutationError, withoutEmpty, type OutboxEntry, type QuarantinedEntry, type RecordWrite, type StorageAdapter, type StoredRecord } from './types';
+import { assertServerVersion, DuplicateMutationError, validServerVersion, withoutEmpty, type OutboxEntry, type QuarantinedEntry, type RecordWrite, type StorageAdapter, type StoredRecord } from './types';
 
 export interface IndexedDbAdapterOptions { dbName: string; key: CryptoKey; indexedDB?: IDBFactory }
 
-const DB_VERSION = 2;
+const DB_VERSION = 3;
 const RECORDS = 'records';
 const OUTBOX = '_hefesto_outbox';
 const QUARANTINE = '_hefesto_outbox_quarantine';
+const VERSIONS = '_hefesto_versions';
 
 interface RecordRow { entity: string; id: string; sealed: string }
 interface OutboxRow { mutationId: string; status: string; nextAttemptAt: number; sealed: string }
 
 const recordAad = (entity: string, id: string): string => `${RECORDS}:${entity}:${id}`;
 const outboxAad = (mutationId: string): string => `${OUTBOX}:${mutationId}`;
+const versionAad = (entity: string, id: string): string => `${VERSIONS}:${entity}:${id}`;
 
 /**
  * Almacenamiento en IndexedDB con cada fila sellada completa (AES-GCM): ni los registros ni las mutaciones quedan
@@ -134,6 +136,40 @@
     }, entry.mutationId);
   }
 
+  async getServerVersion(entity: string, recordId: string): Promise<number | null> {
+    let row: RecordRow | undefined;
+    await this.run([VERSIONS], 'readonly', (tx) => {
+      const req = tx.objectStore(VERSIONS).get([entity, recordId]);
+      req.onsuccess = () => { row = req.result as RecordRow | undefined; };
+    });
+    if (row === undefined) {
+      return null;
+    }
+    try {
+      const stored = await openJson<{ version?: unknown } | null>(this.key, versionAad(entity, recordId), row.sealed);
+      return validServerVersion(stored?.version);
+    } catch (error) {
+      if (!(error instanceof CryptoIntegrityError)) {
+        throw error;
+      }
+      return null;
+    }
+  }
+
+  async putServerVersion(entity: string, recordId: string, version: number | null): Promise<void> {
+    if (version === null) {
+      await this.run([VERSIONS], 'readwrite', (tx) => {
+        tx.objectStore(VERSIONS).delete([entity, recordId]);
+      });
+      return;
+    }
+    assertServerVersion(version);
+    const row: RecordRow = { entity, id: recordId, sealed: await sealJson(this.key, versionAad(entity, recordId), { version }) };
+    await this.run([VERSIONS], 'readwrite', (tx) => {
+      tx.objectStore(VERSIONS).put(row);
+    });
+  }
+
   private open(): Promise<IDBDatabase> {
     this.db ??= new Promise<IDBDatabase>((resolve, reject) => {
       const req = this.factory.open(this.dbName, DB_VERSION);
@@ -148,6 +184,9 @@
         if (!db.objectStoreNames.contains(QUARANTINE)) {
           db.createObjectStore(QUARANTINE, { keyPath: 'mutationId' });
         }
+        if (!db.objectStoreNames.contains(VERSIONS)) {
+          db.createObjectStore(VERSIONS, { keyPath: ['entity', 'id'] });
+        }
       };
       req.onerror = () => reject(req.error ?? new Error('No se pudo abrir IndexedDB'));
       req.onblocked = () => reject(new Error('IndexedDB está bloqueada por otra pestaña'));
```

```diff
--- a/packages/hefesto-mobile-ui/src/storage/schema-sync.ts
+++ b/packages/hefesto-mobile-ui/src/storage/schema-sync.ts
@@ -13,6 +13,7 @@
 
 export const OUTBOX_TABLE = '_hefesto_outbox';
 export const QUARANTINE_TABLE = '_hefesto_outbox_quarantine';
+export const VERSIONS_TABLE = '_hefesto_versions';
 
 type Manifestish = Pick<LoadedManifest, 'dbTable' | 'fields'>;
 
@@ -66,6 +67,9 @@
     await this.driver.execute(
       `CREATE TABLE IF NOT EXISTS "${QUARANTINE_TABLE}" ("mutation_id" TEXT PRIMARY KEY, "status" TEXT NOT NULL, "next_attempt_at" INTEGER NOT NULL, "sealed" TEXT NOT NULL)`,
     );
+    await this.driver.execute(
+      `CREATE TABLE IF NOT EXISTS "${VERSIONS_TABLE}" ("entity" TEXT NOT NULL, "record_id" TEXT NOT NULL, "sealed" TEXT NOT NULL, PRIMARY KEY ("entity", "record_id"))`,
+    );
 
     for (const manifest of manifests) {
       const columns: Array<[string, string]> = [
```

```diff
--- a/packages/hefesto-mobile-ui/src/storage/tauri-sql.ts
+++ b/packages/hefesto-mobile-ui/src/storage/tauri-sql.ts
@@ -1,8 +1,8 @@
 import { CryptoIntegrityError, openJson, sealJson } from '../crypto';
 import type { FieldSpec, LoadedManifest } from '../types';
-import { assertIdentifiers, OUTBOX_TABLE, QUARANTINE_TABLE, SqliteSchemaSync } from './schema-sync';
+import { assertIdentifiers, OUTBOX_TABLE, QUARANTINE_TABLE, SqliteSchemaSync, VERSIONS_TABLE } from './schema-sync';
 import type { SqlDriver } from './sql-driver';
-import { DuplicateMutationError, type OutboxEntry, type QuarantinedEntry, type RecordWrite, type StorageAdapter, type StoredRecord } from './types';
+import { assertServerVersion, DuplicateMutationError, validServerVersion, type OutboxEntry, type QuarantinedEntry, type RecordWrite, type StorageAdapter, type StoredRecord } from './types';
 
 export interface TauriSqlAdapterOptions { driver: SqlDriver; key: CryptoKey }
 
@@ -10,6 +10,7 @@
 
 const fieldAad = (entity: string, id: string, field: string): string => `field:${entity}:${id}:${field}`;
 const outboxAad = (mutationId: string): string => `${OUTBOX_TABLE}:${mutationId}`;
+const versionAad = (entity: string, id: string): string => `${VERSIONS_TABLE}:${entity}:${id}`;
 const placeholders = (count: number): string => Array.from({ length: count }, (_, i) => `$${i + 1}`).join(', ');
 
 /**
@@ -129,6 +130,40 @@
     }
   }
 
+  async getServerVersion(entity: string, recordId: string): Promise<number | null> {
+    const rows = await this.driver.select<Array<{ sealed: string }>>(
+      `SELECT "sealed" FROM "${VERSIONS_TABLE}" WHERE "entity" = $1 AND "record_id" = $2`,
+      [entity, recordId],
+    );
+    const row = rows[0];
+    if (row === undefined) {
+      return null;
+    }
+    try {
+      const stored = await openJson<{ version?: unknown } | null>(this.key, versionAad(entity, recordId), String(row.sealed));
+      return validServerVersion(stored?.version);
+    } catch (error) {
+      if (!(error instanceof CryptoIntegrityError)) {
+        throw error;
+      }
+      return null;
+    }
+  }
+
+  async putServerVersion(entity: string, recordId: string, version: number | null): Promise<void> {
+    if (version === null) {
+      await this.driver.execute(`DELETE FROM "${VERSIONS_TABLE}" WHERE "entity" = $1 AND "record_id" = $2`, [entity, recordId]);
+      return;
+    }
+    assertServerVersion(version);
+    const sealed = await sealJson(this.key, versionAad(entity, recordId), { version });
+    await this.driver.execute(
+      `INSERT INTO "${VERSIONS_TABLE}" ("entity", "record_id", "sealed") VALUES ($1, $2, $3) `
+        + 'ON CONFLICT("entity", "record_id") DO UPDATE SET "sealed" = excluded."sealed"',
+      [entity, recordId, sealed],
+    );
+  }
+
   private selectSql(manifest: LoadedManifest): string {
     assertIdentifiers(manifest);
     const columns = ['id', '_version', '_updated_at', ...manifest.fields.map((f) => f.name)].map((c) => `"${c}"`).join(', ');
```

Reglas que el diff ya cumple y que no se pueden romper:

- En SQLite, `entity`, `record_id` y `sealed` viajan **siempre** por parámetros (`$1`, `$2`, `$3`); el único
  identificador interpolado es la constante `VERSIONS_TABLE`.
- `SqliteSchemaSync.sync` no emite `DROP` ni `DELETE` (el `DELETE` de `putServerVersion(…, null)` vive en el
  adaptador, no en el sync).
- Solo `CryptoIntegrityError` se convierte en `null`; cualquier otro error se propaga.
- La fila de versión solo expone `entity`, `id`/`record_id` y `sealed`.

Verificación en verde:

```bash
bash $S/verificar.sh md-cliente-version 1 'cd packages/hefesto-mobile-ui && npx vitest run tests/indexeddb.test.ts tests/tauri-sql.test.ts tests/schema-sync.test.ts tests/exports.test.ts && npx tsc --noEmit'
```

Salida esperada: `Test Files  4 passed (4)`, `Tests  72 passed (72)`, `tsc` sin salida, código 0.

**Criterios de aceptación**

- Los dos adaptadores pasan el contrato nuevo (parte desconocida; guarda, reemplaza, acepta 0 y olvida; separa por
  entidad y por registro; no depende del registro local; rechaza con `RangeError` lo que no es entero seguro ≥ 0).
- Sellado copiado a otra fila, alterado o de otra clave → `getServerVersion` devuelve `null`, no lanza, y se puede
  volver a escribir.
- Una base IndexedDB creada con la versión 2 del esquema abre, conserva sus registros y gana `_hefesto_versions`.
- `npx tsc --noEmit` limpio.

Commit: `feat(mobile-ui): almacén sellado de la versión del servidor por registro`.

## Tarea 2: el engine guarda la versión devuelta y resuelve `base_version` al enviar

**Archivos**

- Modificar: `packages/hefesto-mobile-ui/src/outbox/engine.ts`.
- Crear: `packages/hefesto-mobile-ui/tests/outbox-version.test.ts`.
- No modificar `tests/outbox-engine.test.ts`: sus 33 tests tienen que seguir en verde sin tocarlos.

**Firmas exactas**

```ts
// pública: el tercer parámetro pasa a ser opcional
async remove(entity: string, recordId: string, baseVersion: number | null = null): Promise<SaveResult>
// privadas nuevas
private async baseVersionFor(entry: OutboxEntry): Promise<number | null>
private async learnVersion(entry: OutboxEntry, result: SyncResult): Promise<void>
```

`save` no cambia de firma ni de comportamiento al encolar: la mutación se guarda con la `baseVersion` que entregó
quien llama (por omisión `null`).

**Paso 1 — test primero (rojo).** Crear `tests/outbox-version.test.ts` con exactamente este contenido:

```ts
import { describe, it, expect } from 'vitest';
import { IDBFactory } from 'fake-indexeddb';
import { IndexedDbAdapter } from '../src/storage/indexeddb';
import { TauriSqlAdapter } from '../src/storage/tauri-sql';
import { generateStorageKey } from '../src/crypto';
import { OfflineOutboxEngine, type SyncRequest, type SyncResult } from '../src/outbox/engine';
import type { StorageAdapter } from '../src/storage/types';
import type { LoadedManifest } from '../src/types';
import { memoryDriver } from './sqlite-driver';
import { golden, recordingValidator } from './helpers';

const REMATE = {
  titulo: 'Panadería cierre 50% dcto', descuento_pct: 50, ticket_estimado_clp: 3500,
  coordenadas: { lat: -34.07, lng: -70.73 }, expira_en: '2026-11-26T23:00:00Z',
};

/**
 * Doble del servidor con la semántica de `SyncBatchProcessor::apply`: `create` deja la versión en 1, `update` en
 * `actual + 1`, `delete` devuelve `null`; con `server_wins` una `base_version` distinta de la actual es `conflict`
 * (con la versión actual) y con `last_write_wins` se ignora; un `mutation_id` ya aplicado responde `duplicate` con la
 * versión que quedó en el libro.
 */
function versionedServer() {
  const versions = new Map<string, number>();
  const ledger = new Map<string, number | null>();
  const requests: SyncRequest[] = [];
  const state = { online: true, loseResponses: 0, override: null as null | ((r: SyncResult) => SyncResult) };
  const rejected = (mutation_id: string, rule: string): SyncResult => ({ mutation_id, status: 'rejected', server_version: null, errors: [{ field: '', rule }] });
  const one = (m: SyncRequest['mutations'][number]): SyncResult => {
    if (ledger.has(m.mutation_id)) {
      return { mutation_id: m.mutation_id, status: 'duplicate', server_version: ledger.get(m.mutation_id) ?? null, errors: [] };
    }
    const current = versions.get(m.record_id);
    if (m.op === 'create' && current !== undefined) return rejected(m.mutation_id, 'record_exists');
    if (m.op !== 'create' && current === undefined) return rejected(m.mutation_id, 'record_not_found');
    if (current !== undefined && m.entity !== 'RemateLww' && m.base_version !== current) {
      return { mutation_id: m.mutation_id, status: 'conflict', server_version: current, errors: [] };
    }
    let next: number | null = null;
    if (m.op === 'delete') {
      versions.delete(m.record_id);
    } else {
      next = (current ?? 0) + 1;
      versions.set(m.record_id, next);
    }
    ledger.set(m.mutation_id, next);
    return { mutation_id: m.mutation_id, status: 'applied', server_version: next, errors: [] };
  };
  const fetchFn = (async (_input: RequestInfo | URL, init?: RequestInit) => {
    if (!state.online) throw new TypeError('Failed to fetch');
    const body = JSON.parse(String(init?.body)) as SyncRequest;
    requests.push(body);
    const results = body.mutations.map(one).map((r) => (state.override === null ? r : state.override(r)));
    if (state.loseResponses > 0) {
      state.loseResponses -= 1;
      throw new TypeError('Failed to fetch');
    }
    return new Response(JSON.stringify({ results }), { status: 200, headers: { 'content-type': 'application/json' } });
  }) as typeof fetch;
  /** `[op, base_version]` de todo lo enviado, en orden. */
  const sent = (): Array<[string, number | null]> => requests.flatMap((r) => r.mutations.map((m): [string, number | null] => [m.op, m.base_version]));
  return { fetchFn, requests, versions, state, sent };
}

async function manifests(): Promise<{ remate: LoadedManifest; all: LoadedManifest[] }> {
  const remate = await golden('remate_cierre');
  const lww: LoadedManifest = { ...remate, entity: 'RemateLww', dbTable: 'remate_lww', offline: { ...remate.offline, conflictStrategy: 'last_write_wins' } };
  return { remate, all: [remate, lww] };
}

let n = 0;
async function setup(storage?: StorageAdapter) {
  const { remate, all } = await manifests();
  const server = versionedServer();
  const store = storage ?? new IndexedDbAdapter({ dbName: `version-${++n}`, key: await generateStorageKey(), indexedDB: new IDBFactory() });
  let clock = 1_000_000;
  const open = async (s: StorageAdapter): Promise<OfflineOutboxEngine> => {
    const engine = new OfflineOutboxEngine({
      storage: s, manifests: all, validator: recordingValidator().validator,
      fetch: server.fetchFn, origin: 'https://app.hefesto.cl', now: () => clock, stepUp: async () => true,
    });
    await engine.init();
    return engine;
  };
  return { engine: await open(store), storage: store, remate, server, open, tick: (ms: number) => { clock += ms; } };
}

async function saved(engine: OfflineOutboxEngine, op: 'create' | 'update', recordId: string | null, payload: Record<string, unknown>, baseVersion?: number | null, entity = 'RemateCierre') {
  const r = baseVersion === undefined ? await engine.save(entity, op, recordId, payload) : await engine.save(entity, op, recordId, payload, baseVersion);
  if (!r.ok) throw new Error('save falló');
  return r;
}

describe('versión del servidor por registro (md-cliente-version)', () => {
  it('crear offline → applied 1 → editar: el update sale con base_version 1 y se aplica', async () => {
    const { engine, storage, remate, server } = await setup();
    server.state.online = false;
    const c = await saved(engine, 'create', null, REMATE);
    expect(await engine.flush()).toMatchObject({ sent: 1, applied: 0, failed: true });
    expect(await storage.getServerVersion('RemateCierre', c.recordId)).toBeNull();

    server.state.online = true;
    expect(await engine.flush()).toMatchObject({ sent: 0 }); // en backoff
    await storage.updateOutbox({ ...(await storage.listOutbox())[0]!, nextAttemptAt: 0 });
    expect(await engine.flush()).toMatchObject({ sent: 1, applied: 1, conflict: 0, failed: false });
    expect(await storage.getServerVersion('RemateCierre', c.recordId)).toBe(1);
    expect((await storage.getRecord(remate, c.recordId))?.version).toBe(1);

    await saved(engine, 'update', c.recordId, { descuento_pct: 20 });
    expect((await storage.listOutbox())[0]).toMatchObject({ op: 'update', baseVersion: null });
    expect(await engine.flush()).toEqual({ sent: 1, applied: 1, duplicate: 0, rejected: 0, conflict: 0, failed: false });
    expect(server.sent()).toEqual([['create', null], ['update', 1]]);
    expect(server.versions.get(c.recordId)).toBe(2);
    expect(await storage.getServerVersion('RemateCierre', c.recordId)).toBe(2);
    expect((await storage.getRecord(remate, c.recordId))?.version).toBe(2);
    expect(await storage.listOutbox()).toEqual([]);
  });

  it('dos ediciones encoladas sin conexión: la segunda sale con la versión que devolvió la primera', async () => {
    const { engine, storage, server } = await setup();
    const c = await saved(engine, 'create', null, REMATE);
    await engine.flush();

    server.state.online = false;
    await saved(engine, 'update', c.recordId, { descuento_pct: 20 });
    await saved(engine, 'update', c.recordId, { descuento_pct: 30 });
    // Encoladas sin versión: se resuelve al enviar, no al encolar.
    expect((await storage.listOutbox()).map((e) => [e.op, e.baseVersion])).toEqual([['update', null], ['update', null]]);

    server.state.online = true;
    expect(await engine.flush()).toEqual({ sent: 2, applied: 2, duplicate: 0, rejected: 0, conflict: 0, failed: false });
    expect(server.sent()).toEqual([['create', null], ['update', 1], ['update', 2]]);
    expect(server.versions.get(c.recordId)).toBe(3);
    expect(await storage.getServerVersion('RemateCierre', c.recordId)).toBe(3);
    expect(await storage.listOutbox()).toEqual([]);
  });

  it('crear y editar dos veces sin conexión: todo se aplica en un solo flush', async () => {
    const { engine, server } = await setup();
    server.state.online = false;
    const c = await saved(engine, 'create', null, REMATE);
    await saved(engine, 'update', c.recordId, { descuento_pct: 20 });
    await saved(engine, 'update', c.recordId, { descuento_pct: 30 });
    server.state.online = true;
    expect(await engine.flush()).toEqual({ sent: 3, applied: 3, duplicate: 0, rejected: 0, conflict: 0, failed: false });
    expect(server.sent()).toEqual([['create', null], ['update', 1], ['update', 2]]);
  });

  it('conflicto real: si otro cambió el registro en el servidor sigue siendo conflict y no se adopta su versión', async () => {
    const { engine, storage, server } = await setup();
    const c = await saved(engine, 'create', null, REMATE);
    await engine.flush();
    server.versions.set(c.recordId, 5); // otro cliente lo editó cuatro veces

    await saved(engine, 'update', c.recordId, { descuento_pct: 20 });
    expect(await engine.flush()).toEqual({ sent: 1, applied: 0, duplicate: 0, rejected: 0, conflict: 1, failed: false });
    expect(server.sent()).toEqual([['create', null], ['update', 1]]);
    expect(server.versions.get(c.recordId)).toBe(5);
    expect(await storage.listOutbox()).toEqual([]); // server_wins: la mutación local se retira
    expect(await storage.getServerVersion('RemateCierre', c.recordId)).toBe(1);

    // Sin haber leído el registro del servidor, la siguiente edición tampoco puede pisarlo.
    await saved(engine, 'update', c.recordId, { descuento_pct: 30 });
    expect(await engine.flush()).toMatchObject({ sent: 1, applied: 0, conflict: 1 });
    expect(server.sent()[2]).toEqual(['update', 1]);
    expect(server.versions.get(c.recordId)).toBe(5);
  });

  it('last_write_wins: se aplica aunque la versión esté atrasada y el cliente queda con la que devuelve el servidor', async () => {
    const { engine, storage, server } = await setup();
    const c = await saved(engine, 'create', null, REMATE, undefined, 'RemateLww');
    await engine.flush();
    server.versions.set(c.recordId, 5);
    await saved(engine, 'update', c.recordId, { descuento_pct: 20 }, undefined, 'RemateLww');
    expect(await engine.flush()).toMatchObject({ sent: 1, applied: 1, conflict: 0 });
    expect(server.sent()).toEqual([['create', null], ['update', 1]]);
    expect(await storage.getServerVersion('RemateLww', c.recordId)).toBe(6);
  });

  it('delete sale con la versión guardada aunque el registro local ya no exista, y al aplicarse la olvida', async () => {
    const { engine, storage, remate, server } = await setup();
    const c = await saved(engine, 'create', null, REMATE);
    await engine.flush();
    await saved(engine, 'update', c.recordId, { descuento_pct: 20 });
    expect((await engine.remove('RemateCierre', c.recordId)).ok).toBe(true);
    expect(await storage.getRecord(remate, c.recordId)).toBeNull();
    expect(await engine.flush()).toEqual({ sent: 2, applied: 2, duplicate: 0, rejected: 0, conflict: 0, failed: false });
    expect(server.sent()).toEqual([['create', null], ['update', 1], ['delete', 2]]);
    expect(server.versions.has(c.recordId)).toBe(false);
    expect(await storage.getServerVersion('RemateCierre', c.recordId)).toBeNull();
  });

  it('duplicate también enseña la versión: una respuesta perdida no vuelve conflicto la edición siguiente', async () => {
    const { engine, storage, server, tick } = await setup();
    const c = await saved(engine, 'create', null, REMATE);
    await engine.flush();

    await saved(engine, 'update', c.recordId, { descuento_pct: 20 });
    server.state.loseResponses = 1; // el servidor aplica (versión 2) pero la respuesta no llega
    expect(await engine.flush()).toMatchObject({ sent: 1, applied: 0, failed: true });
    expect(server.versions.get(c.recordId)).toBe(2);
    expect(await storage.getServerVersion('RemateCierre', c.recordId)).toBe(1);

    await saved(engine, 'update', c.recordId, { descuento_pct: 30 });
    tick(1000);
    expect(await engine.flush()).toEqual({ sent: 2, applied: 1, duplicate: 1, rejected: 0, conflict: 0, failed: false });
    expect(server.sent()).toEqual([['create', null], ['update', 1], ['update', 1], ['update', 2]]);
    expect(server.versions.get(c.recordId)).toBe(3);
    expect(await storage.getServerVersion('RemateCierre', c.recordId)).toBe(3);
  });

  it('un duplicate nunca hace retroceder la versión guardada', async () => {
    const { engine, storage, server } = await setup();
    const c = await saved(engine, 'create', null, REMATE);
    await engine.flush();
    await storage.putServerVersion('RemateCierre', c.recordId, 4);
    server.versions.set(c.recordId, 4);
    await saved(engine, 'update', c.recordId, { descuento_pct: 20 });
    server.state.override = (r) => ({ ...r, status: 'duplicate', server_version: 2 });
    expect(await engine.flush()).toMatchObject({ sent: 1, duplicate: 1 });
    expect(await storage.getServerVersion('RemateCierre', c.recordId)).toBe(4);
  });

  it('la versión se guarda antes de retirar la mutación: una caída entre ambas no la pierde', async () => {
    const base = new IndexedDbAdapter({ dbName: `version-caida-${++n}`, key: await generateStorageKey(), indexedDB: new IDBFactory() });
    let falla = true;
    const frágil = new Proxy(base, {
      get(target, prop) {
        if (prop === 'removeOutbox') {
          return async (ids: readonly string[]) => {
            if (falla) { falla = false; throw new Error('caída simulada'); }
            return target.removeOutbox(ids);
          };
        }
        const v = Reflect.get(target, prop, target) as unknown;
        return typeof v === 'function' ? (v as (...a: unknown[]) => unknown).bind(target) : v;
      },
    });
    const { engine, server } = await setup(frágil);
    const c = await saved(engine, 'create', null, REMATE);
    await expect(engine.flush()).rejects.toThrow('caída simulada');
    expect(await base.getServerVersion('RemateCierre', c.recordId)).toBe(1);
    expect(await base.listOutbox()).toHaveLength(1);

    await saved(engine, 'update', c.recordId, { descuento_pct: 20 });
    expect(await engine.flush()).toEqual({ sent: 2, applied: 1, duplicate: 1, rejected: 0, conflict: 0, failed: false });
    expect(server.sent()).toEqual([['create', null], ['create', null], ['update', 1]]);
  });

  it('la base_version explícita (registro leído del servidor) vale si es más nueva; si es más vieja gana la guardada', async () => {
    const { engine, storage, remate, server } = await setup();
    const id = '01900000-0000-7000-8000-0000000000aa';
    await storage.putRecord(remate, { id, entity: 'RemateCierre', version: 4, updatedAt: '2026-11-26T12:00:00.000Z', data: REMATE });
    server.versions.set(id, 4);

    await saved(engine, 'update', id, { descuento_pct: 20 }, 4);
    expect(await engine.flush()).toMatchObject({ sent: 1, applied: 1, conflict: 0 });
    expect(await storage.getServerVersion('RemateCierre', id)).toBe(5);

    await saved(engine, 'update', id, { descuento_pct: 30 }, 4); // la pantalla quedó con la versión vieja
    expect(await engine.flush()).toMatchObject({ sent: 1, applied: 1, conflict: 0 });

    server.versions.set(id, 9);
    await saved(engine, 'update', id, { descuento_pct: 40 }, 9); // releído del servidor: más nueva que la guardada (6)
    expect(await engine.flush()).toMatchObject({ sent: 1, applied: 1, conflict: 0 });
    expect(server.sent()).toEqual([['update', 4], ['update', 5], ['update', 9]]);
    expect(await storage.getServerVersion('RemateCierre', id)).toBe(10);
  });

  it.each([1.5, -1, '2', 2 ** 53])('un server_version que no es entero seguro ≥ 0 no se guarda: %s', async (mala) => {
    const { engine, storage, remate, server } = await setup();
    server.state.override = (r) => ({ ...r, server_version: mala as number });
    const c = await saved(engine, 'create', null, REMATE);
    expect(await engine.flush()).toMatchObject({ sent: 1, applied: 1 });
    expect(await storage.getServerVersion('RemateCierre', c.recordId)).toBeNull();
    expect((await storage.getRecord(remate, c.recordId))?.version).toBeNull();
  });

  it('persistencia en IndexedDB: tras recrear adaptador y engine con la misma clave, el update sale con la versión guardada', async () => {
    const idb = new IDBFactory();
    const key = await generateStorageKey();
    const first = await setup(new IndexedDbAdapter({ dbName: 'version-persistente', key, indexedDB: idb }));
    const c = await saved(first.engine, 'create', null, REMATE);
    await first.engine.flush();

    const storage = new IndexedDbAdapter({ dbName: 'version-persistente', key, indexedDB: idb });
    const engine = await first.open(storage);
    expect(await storage.getServerVersion('RemateCierre', c.recordId)).toBe(1);
    await saved(engine, 'update', c.recordId, { descuento_pct: 20 });
    expect(await engine.flush()).toEqual({ sent: 1, applied: 1, duplicate: 0, rejected: 0, conflict: 0, failed: false });
    expect(first.server.sent()).toEqual([['create', null], ['update', 1]]);
  });

  it('persistencia en SQLite: tras recrear adaptador y engine con la misma clave, el update sale con la versión guardada', async () => {
    const { driver } = memoryDriver();
    const key = await generateStorageKey();
    const first = await setup(new TauriSqlAdapter({ driver, key }));
    const c = await saved(first.engine, 'create', null, REMATE);
    await first.engine.flush();

    const storage = new TauriSqlAdapter({ driver, key });
    const engine = await first.open(storage);
    expect(await storage.getServerVersion('RemateCierre', c.recordId)).toBe(1);
    await saved(engine, 'update', c.recordId, { descuento_pct: 20 });
    expect(await engine.flush()).toEqual({ sent: 1, applied: 1, duplicate: 0, rejected: 0, conflict: 0, failed: false });
    expect(first.server.sent()).toEqual([['create', null], ['update', 1]]);
  });

  it('una versión guardada que no abre falla cerrado: viaja sin versión y server_wins responde conflict', async () => {
    const { db, driver } = memoryDriver();
    const { engine, storage, server } = await setup(new TauriSqlAdapter({ driver, key: await generateStorageKey() }));
    const c = await saved(engine, 'create', null, REMATE);
    await engine.flush();
    db.prepare('UPDATE "_hefesto_versions" SET "sealed" = ?').run('v1.AAAAAAAAAAAAAAAA.AAAA');
    expect(await storage.getServerVersion('RemateCierre', c.recordId)).toBeNull();
    await saved(engine, 'update', c.recordId, { descuento_pct: 20 });
    expect(await engine.flush()).toMatchObject({ sent: 1, applied: 0, conflict: 1 });
    expect(server.sent()).toEqual([['create', null], ['update', null]]);
    expect(server.versions.get(c.recordId)).toBe(1);
  });
});
```

Verificación en rojo:

```bash
bash $S/verificar.sh md-cliente-version 2 --rojo 'cd packages/hefesto-mobile-ui && npx vitest run tests/outbox-version.test.ts'
```

Salida esperada: `Tests  14 failed | 3 passed (17)` (pasan sin el cambio solo «un duplicate nunca hace
retroceder…», el caso `'2'` de `server_version` y «una versión guardada que no abre falla cerrado»); código de
Vitest distinto de 0; `verificar.sh --rojo` sale 0.

**Paso 2 — implementación.** Aplicar este diff tal cual:

```diff
--- a/packages/hefesto-mobile-ui/src/outbox/engine.ts
+++ b/packages/hefesto-mobile-ui/src/outbox/engine.ts
@@ -1,5 +1,5 @@
 import { resolveSameOrigin } from '../manifest';
-import type { OutboxEntry, StorageAdapter } from '../storage/types';
+import { validServerVersion, type OutboxEntry, type StorageAdapter } from '../storage/types';
 import type { LoadedManifest, ValidationError, Validator } from '../types';
 import { uuidv7 } from '../uuidv7';
 
@@ -111,7 +111,7 @@
   return {
     mutation_id: raw.mutation_id,
     status: raw.status as SyncResult['status'],
-    server_version: typeof raw.server_version === 'number' ? raw.server_version : null,
+    server_version: validServerVersion(raw.server_version),
     errors,
   };
 }
@@ -182,7 +182,7 @@
     return { ok: true, mutationId: entry.mutationId, recordId: id };
   }
 
-  async remove(entity: string, recordId: string, baseVersion: number | null): Promise<SaveResult> {
+  async remove(entity: string, recordId: string, baseVersion: number | null = null): Promise<SaveResult> {
     const manifest = this.writable(entity);
     if (!(await this.stepUpPasses(manifest, 'delete'))) {
       return STEP_UP_REQUIRED;
@@ -306,11 +306,12 @@
 
   /** Envía un lote. Devuelve `null` ante cualquier fallo transitorio: red, HTTP no 2xx o cuerpo que no es `{results: [...]}`. */
   private async send(entries: readonly OutboxEntry[]): Promise<unknown[] | null> {
-    const body: SyncRequest = {
-      mutations: entries.map((e) => ({
-        mutation_id: e.mutationId, entity: e.entity, op: e.op, record_id: e.recordId, payload: e.payload, base_version: e.baseVersion,
-      })),
-    };
+    const body: SyncRequest = { mutations: [] };
+    for (const e of entries) {
+      body.mutations.push({
+        mutation_id: e.mutationId, entity: e.entity, op: e.op, record_id: e.recordId, payload: e.payload, base_version: await this.baseVersionFor(e),
+      });
+    }
     // El host nunca lo decide el llamador: ruta fija resuelta contra el origen propio.
     const url = resolveSameOrigin(SYNC_PATH, this.origin);
     const doFetch = this.fetchFn;
@@ -337,20 +338,55 @@
     }
   }
 
+  /**
+   * `base_version` que viaja, resuelta AL ENVIAR: la mayor entre la que traía la mutación al encolarse y la última que
+   * el servidor devolvió para ese registro. Un `create` no tiene versión previa: viaja la suya tal cual.
+   */
+  private async baseVersionFor(entry: OutboxEntry): Promise<number | null> {
+    if (entry.op === 'create') {
+      return entry.baseVersion;
+    }
+    const known = await this.storage.getServerVersion(entry.entity, entry.recordId);
+    if (known === null || (entry.baseVersion !== null && entry.baseVersion >= known)) {
+      return entry.baseVersion;
+    }
+    return known;
+  }
+
+  /**
+   * Guarda lo que un `applied` o un `duplicate` dicen de la versión del registro, ANTES de que la mutación salga del
+   * outbox. Un `delete` la olvida. Un `duplicate` nunca la hace retroceder. Un `conflict` no pasa por aquí: adoptar la
+   * versión de un conflicto dejaría que la próxima edición local pisara datos del servidor que el cliente nunca vio.
+   */
+  private async learnVersion(entry: OutboxEntry, result: SyncResult): Promise<void> {
+    if (entry.op === 'delete') {
+      await this.storage.putServerVersion(entry.entity, entry.recordId, null);
+      return;
+    }
+    let version = result.server_version;
+    if (version === null) {
+      return;
+    }
+    if (result.status === 'duplicate') {
+      const known = await this.storage.getServerVersion(entry.entity, entry.recordId);
+      if (known !== null && known > version) {
+        version = known;
+      }
+    }
+    await this.storage.putServerVersion(entry.entity, entry.recordId, version);
+    const manifest = this.manifests.find((m) => m.entity === entry.entity);
+    const record = manifest === undefined ? null : await this.storage.getRecord(manifest, entry.recordId);
+    if (manifest !== undefined && record !== null && record.version !== version) {
+      await this.storage.putRecord(manifest, { ...record, version });
+    }
+  }
+
   /** Aplica un resultado. Devuelve `true` si la mutación se retira del outbox. */
   private async apply(entry: OutboxEntry, result: SyncResult): Promise<boolean> {
     switch (result.status) {
-      case 'applied': {
-        if (result.server_version !== null) {
-          const manifest = this.manifests.find((m) => m.entity === entry.entity);
-          const record = manifest === undefined ? null : await this.storage.getRecord(manifest, entry.recordId);
-          if (manifest !== undefined && record !== null) {
-            await this.storage.putRecord(manifest, { ...record, version: result.server_version });
-          }
-        }
-        return true;
-      }
+      case 'applied':
       case 'duplicate':
+        await this.learnVersion(entry, result);
         return true;
       case 'rejected':
         await this.storage.updateOutbox({ ...entry, status: 'rejected', lastErrors: result.errors });
```

Reglas que el diff ya cumple y que no se pueden romper:

- La versión se resuelve en `send()` (al enviar), nunca en `save()`/`remove()` (al encolar).
- `learnVersion` corre dentro de `apply()`, es decir **antes** del `removeOutbox` del final del lote
  (`runFlush`): una caída entre ambas deja la versión guardada y la mutación se reenvía como `duplicate`.
- `conflict` no llama a `putServerVersion` en ninguna estrategia. Las ramas `rejected` y `conflict` de `apply()`
  quedan exactamente como están.
- `create` viaja con `entry.baseVersion` sin consultar el almacén (el test existente de `last_write_wins` reintenta
  un `create` con `base_version = 9`).
- No se agrega ninguna llamada de red, cabecera ni ruta; `SYNC_PATH` y `resolveSameOrigin` no se tocan.

Verificación en verde:

```bash
bash $S/verificar.sh md-cliente-version 2 'cd packages/hefesto-mobile-ui && npx vitest run tests/outbox-version.test.ts tests/outbox-engine.test.ts && npx tsc --noEmit'
```

Salida esperada: `Test Files  2 passed (2)`, `Tests  50 passed (50)`, `tsc` sin salida, código 0.

**Criterios de aceptación**

- Crear offline → `applied` con `server_version` 1 → editar: el `update` sale con `base_version: 1` y se aplica.
- Dos ediciones encoladas sin conexión (ambas con `baseVersion: null` en el outbox): salen con 1 y 2.
- Conflicto real (el servidor está en 5, el cliente en 1): `conflict`, la mutación se retira (`server_wins`), la
  versión guardada sigue en 1 y la edición siguiente vuelve a ser `conflict`.
- `delete` sale con la versión guardada aunque el registro local ya no exista, y al aplicarse la olvida.
- `duplicate` enseña la versión y nunca la hace retroceder.
- Persistencia: tras recrear adaptador y engine con la misma clave (IndexedDB y SQLite), el `update` sale con la
  versión guardada.
- Un `server_version` que no es entero seguro ≥ 0 no se guarda ni se refleja en el registro.
- `tests/outbox-engine.test.ts` sin modificar y en verde.

Commit: `fix(outbox): base_version resuelta al enviar con la versión que devolvió el servidor`.

## Tarea 3: README del paquete y verificación final

**Archivos**

- Modificar: `packages/hefesto-mobile-ui/README.md`. Nada más.

**Cambios exactos**

1. En «Decisión de cifrado», al final del párrafo de **IndexedDB** (después de «…es aceptable.»), agregar la frase:
   `El almacén `_hefesto_versions` guarda `{entity, id, sealed}` con la última versión del servidor de cada registro.`
2. En el párrafo de **SQLite**, después de «La fila de `_hefesto_outbox` sí va sellada completa.», agregar:
   `La de `_hefesto_versions` (`entity`, `record_id`, `sealed`) también.`
3. En el párrafo de la AAD, la lista de AAD pasa a ser:
   `` `records:<entity>:<id>`, `_hefesto_outbox:<mutationId>`, `_hefesto_versions:<entity>:<id>` o `field:<entity>:<id>:<campo>` ``.
   Y al final de ese párrafo, agregar: `La excepción es la versión del servidor: si su fila no abre, se lee como desconocida (`null`), que es el valor que falla cerrado (con `server_wins` el servidor responde `conflict`).`
4. En la tabla «Resultado | Qué hace el motor», la primera fila pasa a ser:
   `| `applied` / `duplicate` | Guarda `server_version` como versión del registro (un `delete` la olvida; un `duplicate` nunca la hace retroceder), la refleja en la `version` del registro local y retira la mutación |`
5. En la fila `conflict`, agregar al final de la celda: `. Nunca adopta la versión que trae el conflicto`.
6. Después del párrafo «Una mutación se reenvía siempre con el mismo `mutation_id`…», agregar este párrafo:

```markdown
### Versión por registro (`base_version`)

El cliente guarda, por `(entity, record_id)`, la última versión que el servidor le devolvió, sellada en el mismo
almacenamiento del adaptador (`getServerVersion` / `putServerVersion`). `base_version` se resuelve **al enviar**, no
al encolar: un `update` o un `delete` viaja con la mayor entre la `baseVersion` que entregó quien llamó a
`save()`/`remove()` y la guardada. Así, un registro creado offline y editado varias veces antes de tener conexión
sale como `create` (sin versión), `update` con 1, `update` con 2…, y con `server_wins` ninguna de esas ediciones
propias es conflicto. Tras un `conflict` real el cliente no adopta la versión del servidor: las ediciones siguientes
de ese registro siguen en conflicto hasta que la app lo relea del servidor y llame a
`storage.putServerVersion(entity, id, version)` (o pase esa versión como `baseVersion`). La descarga de registros no
es parte de este paquete.
```

7. En «Comprobar», `# 11 archivos de test` pasa a `# 12 archivos de test`.

Verificación de la tarea:

```bash
bash $S/verificar.sh md-cliente-version 3 'cd packages/hefesto-mobile-ui && grep -q "_hefesto_versions:<entity>:<id>" README.md && grep -q "### Versión por registro" README.md && grep -q "12 archivos de test" README.md && git diff --quiet 3bf22d1 -- tests/outbox-engine.test.ts'
```

Salida esperada: sin salida y código 0 (el README trae los textos nuevos y `tests/outbox-engine.test.ts` es idéntico al de la base 3bf22d1).

**Verificación final** (cada comando por separado, todos con código 0):

```bash
bash $S/verificar.sh md-cliente-version final 'cd packages/hefesto-mobile-ui && npm test'
bash $S/verificar.sh md-cliente-version final 'cd packages/hefesto-mobile-ui && npx tsc --noEmit'
bash $S/verificar.sh md-cliente-version final 'red-team-fuzzer .'
bash $S/verificar.sh md-cliente-version final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada: `npm test` → `Test Files  12 passed (12)`, `Tests  165 passed (165)`; `tsc` sin salida; los dos
escáneres con código 0 (salida 1 = hallazgo alto: se corrige en el código, no se silencia). El código no usa
`proc_open(` ni `exec(` con argumento variable (este cambio no ejecuta procesos ni toca PHP).

**Criterios de aceptación**

- `git diff --stat <base>..HEAD` solo muestra archivos bajo `packages/hefesto-mobile-ui/` (`src/storage/*.ts`,
  `src/outbox/engine.ts`, `tests/*`, `README.md`). Ningún archivo de `packages/hefesto-php/`.
- `package.json` y `package-lock.json` sin cambios (no se agrega ninguna dependencia).
- Las cuatro verificaciones finales en verde.

Commit: `docs(mobile-ui): documentar la versión del servidor por registro`.

## Fuera de alcance

- El servidor: nada bajo `packages/hefesto-php/` (se leyó y no tiene defecto para este flujo).
- El pull de cambios del servidor (descarga de registros, refresco tras un `conflict`, `ttlSeconds`, `cacheLimit`).
- La app Tauri, sus plugins y la persistencia de la `CryptoKey` en Tauri.
- `HefestoMobileForm`, `HefestoMobileList` y su prop `baseVersion` (siguen igual).
- Cambiar la estrategia de conflicto, el orden por registro, el backoff, el tamaño de lote o el CSRF.
- Limpiar versiones de registros que ya no existen (poda del almacén `_hefesto_versions`).
- `CHANGELOG.md`, el workflow de CI, dependencias nuevas.
- Push, PR y CI.

PLAN_LISTO
