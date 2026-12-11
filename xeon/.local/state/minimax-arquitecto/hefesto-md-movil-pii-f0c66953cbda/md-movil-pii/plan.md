# Plan md-movil-pii — los campos `pii` también van sellados en el SQLite del dispositivo

Worktree `~/ai-worktrees/hefesto-md-movil-pii` · rama `fix/md-movil-pii` (desde `feature/md-sync-pull`, `cc835d2`).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Diagnóstico

- Auditoría (27-nov): `TauriSqlAdapter.toColumn` (`packages/hefesto-mobile-ui/src/storage/tauri-sql.ts:208-221`) solo
  sella los campos `security.encrypt`; el comentario de `tauri-sql.ts:18-20` lo asume. `fromRow` (`:226-245`) hace lo
  mismo al leer. El dorado `schemas/modulos/ficha_comercio.ui.schema.json` tiene `offline.enabled` y `rut` es `pii`
  sin `encrypt`: el RUT queda en claro en el `.db` (equipo robado → `SELECT "rut"`). Ley 21.719: minimización y
  seguridad del dato personal.
- `columnType` (`src/storage/schema-sync.ts:33-49`) fuerza TEXT solo para `encrypt`; un campo `pii` numérico tendría
  columna INTEGER donde no cabe el sellado.
- El adaptador IndexedDB ya sella la fila completa (`src/storage/indexeddb.ts:288-305`): no cambia.
- `TauriSqlAdapter` no filtra ni ordena por campos del manifiesto en SQL (solo `id`, ver `tauri-sql.ts:51,57`), así
  que sellar más columnas no rompe consultas.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita patrón? **No.** Es un predicado único (`sealedAtRest`) usado en tres lugares.

## Contrato

- Nueva función exportada desde `src/storage/schema-sync.ts`:
  `export function sealedAtRest(field: FieldSpec): boolean` → `field.security.encrypt || field.security.pii`.
- `columnType`, `TauriSqlAdapter.toColumn` y `TauriSqlAdapter.fromRow` usan `sealedAtRest(field)` en vez de
  `field.security.encrypt`. El AAD de campo (`fieldAad`) no cambia. El comentario de `tauri-sql.ts:18-20` se reescribe:
  «Sella por campo los `encrypt` y los `pii`; el resto queda tipado».
- Nada más cambia: el motor (`engine.ts`) sigue tratando `encrypt` como hasta ahora (no pisar desde el servidor);
  `pii` sin `encrypt` sí se actualiza desde el servidor como cualquier campo.

## Tarea 1 — sellar `pii` en SQLite

Agregar a `packages/hefesto-mobile-ui/tests/tauri-sql.test.ts`, dentro de `describe('TauriSqlAdapter en reposo', …)`,
exactamente estos tests (imports nuevos: `sealedAtRest`, `columnType` desde `'../src/storage/schema-sync'`):

```ts
  it('los campos pii sin encrypt también van sellados en reposo', async () => {
    const { db, driver, log } = memoryDriver();
    const ficha = await golden('ficha_comercio');
    const rut = ficha.fields.find((f) => f.name === 'rut');
    expect(rut?.security.pii).toBe(true);
    expect(rut?.security.encrypt).toBe(false);
    const a = new TauriSqlAdapter({ driver, key: await generateStorageKey() });
    await a.ensureSchema([ficha]);
    const r = fichaRecord({ data: { ...fichaRecord().data, rut: '11.111.111-1' } });
    await a.putRecord(ficha, r);
    const fila = db.prepare('SELECT * FROM "ficha_comercio"').get() as Record<string, unknown>;
    expect(String(fila.rut)).toMatch(/^v1\./);
    expect(JSON.stringify(fila)).not.toContain('11.111.111-1');
    for (const l of log) {
      expect(JSON.stringify(l.params)).not.toContain('11.111.111-1');
    }
    expect(await a.getRecord(ficha, r.id)).toEqual(r);
    expect((await a.listRecords(ficha)).map((x) => x.data.rut)).toEqual(['11.111.111-1']);
  });

  it('un rut sellado copiado a otra fila falla cerrado', async () => {
    const { db, driver } = memoryDriver();
    const ficha = await golden('ficha_comercio');
    const a = new TauriSqlAdapter({ driver, key: await generateStorageKey() });
    await a.ensureSchema([ficha]);
    await a.putRecord(ficha, fichaRecord({ id: mid(1) }));
    await a.putRecord(ficha, fichaRecord({ id: mid(2) }));
    db.prepare('UPDATE "ficha_comercio" SET "rut" = (SELECT "rut" FROM "ficha_comercio" WHERE "id" = ?) WHERE "id" = ?').run(mid(1), mid(2));
    await expect(a.getRecord(ficha, mid(2))).rejects.toBeInstanceOf(CryptoIntegrityError);
  });

  it('sealedAtRest y columnType tratan pii como encrypt', async () => {
    const ficha = await golden('ficha_comercio');
    const rut = ficha.fields.find((f) => f.name === 'rut')!;
    expect(sealedAtRest(rut)).toBe(true);
    const piiEntero = { ...rut, dataType: 'int32', security: { pii: true, encrypt: false } } as typeof rut;
    expect(sealedAtRest(piiEntero)).toBe(true);
    expect(columnType(piiEntero)).toBe('TEXT');
    const normal = ficha.fields.find((f) => !f.security.pii && !f.security.encrypt)!;
    expect(sealedAtRest(normal)).toBe(false);
  });
```

Notas para el constructor:
- Si el método de listado del adaptador no se llama `listRecords`, usar el nombre real del `StorageAdapter`
  (`src/storage/types.ts`) y anotarlo en `reporte.md`; la aserción (devuelve el rut abierto) no cambia.
- Si `fichaRecord().data` no trae `rut`, igual se pasa en el test como arriba. Si `getRecord` de un registro alterado
  devuelve el error por otra vía (p. ej. `rejects.toThrow(CryptoIntegrityError)`), usar la forma que ya usa el test
  existente «un campo cifrado copiado a otra fila falla cerrado» del mismo archivo.
- El test existente «cifra solo los campos encrypt…» se renombra a «cifra los campos encrypt y pii…» sin tocar sus
  aserciones.

Rojo: antes del cambio fallan los tres tests nuevos (el tercero por import inexistente).

Verificación:
- `bash $S/verificar.sh md-movil-pii 1 --rojo 'cd packages/hefesto-mobile-ui && npx vitest run tests/tauri-sql.test.ts'`
- `bash $S/verificar.sh md-movil-pii 1 'cd packages/hefesto-mobile-ui && npm test && npx tsc --noEmit'`

## Tarea 2 — README del paquete

`packages/hefesto-mobile-ui/README.md`: donde describe el almacenamiento SQLite/cifrado en reposo, una frase: en SQLite
se sellan por campo los `encrypt` y los `pii`; los registros guardados por versiones anteriores con `pii` en claro se
leen mal y hay que vaciar la base local al actualizar (el paquete aún no tiene versión publicada en producción).

Verificación: `bash $S/verificar.sh md-movil-pii 2 'grep -n "pii" packages/hefesto-mobile-ui/README.md'`

## Tarea final

- `bash $S/verificar.sh md-movil-pii final 'cd packages/hefesto-mobile-ui && npm test && npx tsc --noEmit'`
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` registrados con `verificar.sh … final`.
- Commits locales por tarea, en español, sin atribución a IA. Sin push.

## Fuera de alcance

- Envolver la `CryptoKey` con Keystore/Keychain (hallazgo M-2 de la auditoría, requiere puente nativo Tauri).
- Migración de datos locales existentes, `indexeddb.ts`, `engine.ts`, presets y cualquier archivo fuera de
  `packages/hefesto-mobile-ui/src/storage/{schema-sync,tauri-sql}.ts`, `packages/hefesto-mobile-ui/tests/tauri-sql.test.ts`
  y `packages/hefesto-mobile-ui/README.md`.
- `node_modules/` (copiado para correr tests; no se commitea).

PLAN_LISTO
