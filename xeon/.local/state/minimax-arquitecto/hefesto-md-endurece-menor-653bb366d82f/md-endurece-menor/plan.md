# Plan md-endurece-menor — proyección de campos protegidos para islas y workflows del motor sin credenciales ni scripts

Worktree `~/ai-worktrees/hefesto-md-endurece-menor` · rama `fix/md-endurece-menor` (desde `origin/develop` `5d5e82b`).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Diagnóstico (barrido de dev-41, bajos)

- **(a)** `packages/hefesto-astro-ui/src/HefestoDetail.tsx:17` oculta los campos `encrypt` solo al renderizar. Montado
  como isla (`client:*`), Astro serializa `record` completo en las props del HTML: el valor cifrado viaja en claro al
  navegador. `README.md:73` advierte esto para la tabla, no para el detalle. Falta una utilidad para proyectar el
  registro en el servidor antes de pasarlo a la isla.
- **(b)** `.github/workflows/esquemas-ui.yml:34` y `motor-declarativo.yml:52,96` hacen `actions/checkout` sin
  `persist-credentials: false`; `esquemas-ui.yml:42` (`npm ci --prefix schemas`) y `motor-declarativo.yml:73`
  (`npm ci`) corren scripts de instalación de terceros. `contratos-node.yml:43-55` ya hace las dos cosas bien.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es una función de proyección pura y dos ajustes de configuración; no hay variantes de comportamiento que desacoplar.

## Contrato

- Nueva función exportada desde `packages/hefesto-astro-ui/src/index.ts` (implementada en `src/project.ts`):
  `export function projectForClient(schema: LoadedManifest, record: Record<string, unknown>): Record<string, unknown>`
  — devuelve una copia con solo las claves que son campos del manifiesto y SIN los campos `security.encrypt`. No muta
  `record`. Claves fuera del manifiesto se descartan.
- `HefestoDetail` no cambia de comportamiento.
- README (sección «Seguridad y datos personales»): la línea de `<HefestoDetail />` dice que «Dato protegido» es solo
  visual y que, si se monta con `client:*`, hay que pasarle `projectForClient(schema, record)` (o proyectar en el
  servidor), igual que con la tabla.
- Workflows: cada `actions/checkout` de `esquemas-ui.yml` y `motor-declarativo.yml` lleva `with: persist-credentials: false`
  (si el step ya tiene `with:`, se agrega la clave). `npm ci --prefix schemas` pasa a
  `npm ci --prefix schemas --ignore-scripts --no-audit --no-fund` y el `npm ci` de `motor-declarativo.yml:73` a
  `npm ci --ignore-scripts --no-audit --no-fund`. No se toca ningún otro workflow ni otro step.

## Tarea 1 — projectForClient

Archivo nuevo `packages/hefesto-astro-ui/test/project.test.ts`:

```ts
import { describe, expect, it } from 'vitest';
import { projectForClient } from '../src';
import { golden } from './fixtures';

const record = { rut: '12.345.678-5', sku: 'ABC-1234', categoria: 'almacen', abre_en: '2026-11-26T11:00:00Z',
  cierra_en: '2026-11-26T23:00:00Z', despacho: true, radio_km: 5, contacto_nombre: 'Ana Pérez',
  es_admin: true, password_hash: 'x' };

describe('projectForClient', () => {
  it('quita los campos encrypt y las claves fuera del manifiesto', async () => {
    const schema = await golden('ficha_comercio');
    const out = projectForClient(schema, record);
    expect(out).not.toHaveProperty('contacto_nombre');
    expect(out).not.toHaveProperty('es_admin');
    expect(out).not.toHaveProperty('password_hash');
    expect(out.rut).toBe('12.345.678-5');
    expect(out.sku).toBe('ABC-1234');
    expect(JSON.stringify(out)).not.toContain('Ana Pérez');
  });

  it('no muta el registro original', async () => {
    const schema = await golden('ficha_comercio');
    const copia = { ...record };
    projectForClient(schema, record);
    expect(record).toEqual(copia);
  });

  it('cada campo encrypt del manifiesto queda fuera', async () => {
    const schema = await golden('ficha_comercio');
    const cifrados = schema.manifest.fields.filter((f) => f.security.encrypt).map((f) => f.name);
    expect(cifrados.length).toBeGreaterThan(0);
    const out = projectForClient(schema, record);
    for (const nombre of cifrados) {
      expect(out).not.toHaveProperty(nombre);
    }
  });
});
```

Si `golden` se exporta con otro nombre en `test/fixtures`, usar el real (es el que usa `test/HefestoDetail.test.tsx`).

Verificación:
- `bash $S/verificar.sh md-endurece-menor 1 --rojo 'cd packages/hefesto-astro-ui && npx vitest run test/project.test.ts'`
- `bash $S/verificar.sh md-endurece-menor 1 'cd packages/hefesto-astro-ui && npm test && npx tsc --noEmit'`

## Tarea 2 — README de astro-ui

Verificación: `bash $S/verificar.sh md-endurece-menor 2 'grep -n "projectForClient" packages/hefesto-astro-ui/README.md'`

## Tarea 3 — workflows sin credenciales persistidas ni scripts de npm

Verificación (los mismos `npm ci` del workflow, en local, con sus pruebas):
- `bash $S/verificar.sh md-endurece-menor 3 'test "$(grep -c "persist-credentials: false" .github/workflows/esquemas-ui.yml)" -ge 1 && test "$(grep -c "persist-credentials: false" .github/workflows/motor-declarativo.yml)" -ge 2 && ! grep -nE "npm ci( --prefix schemas)?$" .github/workflows/esquemas-ui.yml .github/workflows/motor-declarativo.yml'`
- `bash $S/verificar.sh md-endurece-menor 3 'npm ci --prefix schemas --ignore-scripts --no-audit --no-fund && node --test schemas/test/*.test.mjs && node tools/compilar-esquemas-ui.mjs --check --json'`
- `bash $S/verificar.sh md-endurece-menor 3 'cd packages/hefesto-astro-ui && npm ci --ignore-scripts --no-audit --no-fund && npm test && npx tsc --noEmit'`
- Igual para `packages/hefesto-mobile-ui` si existe en el árbol (la matriz de `motor-declarativo.yml` lo recorre).
  Si algún paquete necesita de verdad un script de instalación para pasar sus pruebas, NO quitarlo para ese paquete:
  documentar en `bloqueo.md` cuál y por qué.

## Tarea final

- `bash $S/verificar.sh md-endurece-menor final 'cd packages/hefesto-astro-ui && npm test && npx tsc --noEmit'`
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` registrados con `verificar.sh … final`.
- Commits locales por tarea, en español, sin atribución a IA. Sin push.

## Fuera de alcance

- Otros workflows, el despachador y la config del CI del Xeon, `HefestoDetail.tsx`, mobile-ui (salvo correr sus tests),
  `node_modules/` (copiados para probar; no se commitean).

PLAN_LISTO
