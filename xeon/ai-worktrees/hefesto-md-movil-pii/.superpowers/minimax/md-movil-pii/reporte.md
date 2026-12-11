# Reporte md-movil-pii

Rama `fix/md-movil-pii` (worktree `~/ai-worktrees/hefesto-md-movil-pii`). Plan: `plan.md`. Sin push.

## Qué cambió

Los campos que el manifiesto marca `pii` también van sellados en reposo en el SQLite del dispositivo: antes solo
los `encrypt` se sellaban por campo y el RUT de `ficha_comercio` quedaba en claro en el archivo `.db`.

| Fichero | Cambio |
|---|---|
| `packages/hefesto-mobile-ui/src/storage/schema-sync.ts` | Nueva `sealedAtRest(field)` (`encrypt \|\| pii`); `columnType` la usa y devuelve `TEXT` para un campo sellado |
| `packages/hefesto-mobile-ui/src/storage/tauri-sql.ts` | `toColumn` y `fromRow` sellan y abren por `sealedAtRest(field)`; comentario del adaptador reescrito |
| `packages/hefesto-mobile-ui/tests/tauri-sql.test.ts` | Tres tests nuevos y renombrado el existente («cifra solo los campos encrypt…» → «cifra los campos encrypt y pii…») |
| `packages/hefesto-mobile-ui/README.md` | Documentado que en SQLite se sellan los `encrypt` y los `pii`, el salto de formato de las bases locales anteriores y el riesgo residual corregido |

El AAD de campo (`field:<entity>:<id>:<campo>`) no cambió: un sellado copiado a otra fila sigue fallando cerrado con
`CryptoIntegrityError`. `engine.ts` e `indexeddb.ts` quedaron intactos, como pide el plan.

## Decisiones dentro del alcance

- `listRecords` sí es el nombre real en `StorageAdapter` (`src/storage/types.ts:32`): no hizo falta anotar nada.
- `fichaRecord().data` ya trae `rut`, así que el test usa ese valor y lo sobreescribe.
- `getRecord` de una fila con el `rut` copiado rechaza con `CryptoIntegrityError`; se usó la misma forma que el
  test existente de campo cifrado copiado (`rejects.toBeInstanceOf`).
- El README describía los `pii` sin `encrypt` como texto plano en SQLite, lo que con el cambio quedó en falso: se
  corrigió esa sección además de agregar la frase de la migración.

## Evidencia

`verificacion.txt` con los códigos de salida reales.

| Verificación | Resultado |
|---|---|
| T1 rojo (`vitest run tests/tauri-sql.test.ts`) | exit=1 (fallan solo los tres tests nuevos) |
| T1 verde (`npm test && npx tsc --noEmit`) | exit=0 — 204 tests, 13 archivos |
| T2 (`grep -n "pii" README.md`) | exit=0 |
| Final (`npm test && npx tsc --noEmit`) | exit=0 — 204 tests, 13 archivos |
| `red-team-fuzzer .` | exit=0 — 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | exit=0 — 0 ALTO, 0 MEDIO, 10 BAJO |

Los 10 BAJO del detector de patrones son pre-existentes y están en `src/outbox/engine.ts` y
`hefesto-php/src/Declarativo/Sync/*`, archivos que este plan no toca.

## Commits

- `d2ff333` fix(mobile-ui): sellar en reposo los campos pii en SQLite
- `968ab9c` docs(mobile-ui): documentar que los pii van sellados en SQLite

Sin bloqueos: el plan se cumplió entero.
