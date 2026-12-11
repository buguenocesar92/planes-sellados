# Plan: endurecimiento del lector de instantáneas

Resultado del barrido de seguridad del 30-nov sobre `feature/contenido-instantanea` (822a6ee). Misma rama. Corrige
un hallazgo alto, tres medios y cuatro bajos antes de abrir el PR. Modelo de amenaza: (a) alguien que puede escribir
en el origen de la instantánea sin tener la clave privada; (b) contenido firmado pero malicioso o malformado.

## Diagnóstico

- **A-1 (alta) XSS por JSON-LD.** `src/components/SEO.astro:82` hace `set:html={JSON.stringify(jsonLd)}` y
  `jsonLd.headline`/`description` (`:36-37`) vienen de `title`/`summary` del caso (`src/components/CasePage.astro:14-15`).
  `JSON.stringify` no escapa `<`: un título `</script><script>…` cierra el bloque y ejecuta.
- **M-1 TOCTOU.** `comprobarArchivos` lee y verifica `contenido.json` (`src/lib/contenido/verificar.ts:154`) y
  `cargarInstantanea` lo vuelve a leer del disco (`src/lib/contenido/instantanea.ts:24`).
- **M-2 fallo abierto.** `src/lib/contenido/index.ts:108` solo exige con `CONTENIDO_EXIGIR === '1'` exacto: `true`,
  `yes` o `" 1"` caen al respaldo local con el build en verde.
- **M-3 reposición.** `cargarInstantanea` descarta el manifiesto (`instantanea.ts:18`): nadie puede comparar
  `generado_en`, ni se cruza con `contenido.generado_en` ni con `conteo.casos`.
- **B-1** slugs duplicados o dos casos con la misma ruta (`src/lib/contenido/esquema.ts:61`, `casos.ts:41-44`).
- **B-2** nombres de archivo con saltos de línea llegan al log (`verificar.ts:170`, `index.ts:102`).
- **B-3** lecturas sin tope antes de verificar la firma (`verificar.ts:79`, `:154`) y esquema sin máximos.
- **B-4** `verify(null, …, pem, …)` (`verificar.ts:95`) no fija el tipo de clave y acepta una clave privada como
  «pública».

## Patrones de diseño (Refactoring Guru)

No. No amerita ningún patrón: son validaciones puntuales en funciones puras que ya existen; no aparece una segunda
variante de comportamiento que justifique una abstracción (https://refactoring.guru/es/design-patterns/catalog).

## Tarea 1 — JSON-LD que no puede cerrar su bloque

**Archivos:** `src/lib/seo/jsonld.ts` (nuevo), `src/components/SEO.astro`, `tests/seo/jsonld.test.ts`.

- `serializarJsonLd(valor: unknown): string`: `JSON.stringify` y después reemplaza `<`, `>`, `&`, U+2028 y U+2029
  por sus escapes `\uXXXX`. `SEO.astro:82` la usa en lugar de `JSON.stringify`. Ningún otro cambio en `SEO.astro`.

Test de aceptación (`tests/seo/jsonld.test.ts`, tal cual):

```ts
import { describe, expect, it } from 'vitest';
import { serializarJsonLd } from '../../src/lib/seo/jsonld';

describe('serializarJsonLd', () => {
  const malicioso = {
    headline: '</script><script>alert(1)</script>',
    description: 'a & b <!-- c -->     ]]>',
  };

  it('no deja ningún carácter capaz de cerrar o abrir marcado', () => {
    const salida = serializarJsonLd(malicioso);
    expect(salida).not.toMatch(/[<>&  ]/);
    expect(salida.toLowerCase()).not.toContain('</script');
  });

  it('sigue siendo el mismo JSON al parsearlo', () => {
    expect(JSON.parse(serializarJsonLd(malicioso))).toEqual(malicioso);
  });

  it('SEO.astro ya no serializa JSON-LD con JSON.stringify a secas', async () => {
    const { readFile } = await import('node:fs/promises');
    const fuente = await readFile('src/components/SEO.astro', 'utf8');
    expect(fuente).toContain('serializarJsonLd(jsonLd)');
    expect(fuente).not.toContain('set:html={JSON.stringify(');
  });
});
```

Verificación: `npx vitest run tests/seo/jsonld.test.ts` → 3 pasan (rojo antes).

## Tarea 2 — Clave, topes y mensajes en la verificación

**Archivos:** `src/lib/contenido/verificar.ts`, `tests/contenido/endurecimiento-verificar.test.ts`.

- Clave: se construye con `createPublicKey`; si el PEM contiene `PRIVATE KEY`, no se puede leer o su
  `asymmetricKeyType` no es `ed25519` → `firma_invalida`.
- Topes, comprobados con `stat`/`lstat` **antes** de leer: `manifiesto.json` ≤ 65 536 bytes, `manifiesto.sig` ≤ 1 024,
  cada archivo declarado ≤ 8 388 608, y como máximo 2 000 entradas en el directorio. Exportar las constantes
  `MAX_BYTES_MANIFIESTO`, `MAX_BYTES_FIRMA`, `MAX_BYTES_ARCHIVO`, `MAX_ENTRADAS`. Exceder un tope del manifiesto o la
  firma → `manifiesto_invalido` / `firma_invalida` sin parsear ni verificar; de un archivo → `hash_no_coincide`; de
  entradas → `archivo_no_declarado`.
- Mensajes: toda ruta o nombre que entre en un mensaje de `ErrorDeInstantanea` va con `JSON.stringify` y recortado a
  200 caracteres; ningún mensaje contiene `\r` ni `\n`.
- Nueva función exportada `verificarInstantaneaConBytes(dir, clavePublicaPem): Promise<{ manifiesto: Manifiesto;
  archivos: Map<string, Buffer> }>` que devuelve los bytes **ya verificados** de cada archivo declarado.
  `verificarInstantanea` se conserva con su firma actual y delega en ella.

Test de aceptación (`tests/contenido/endurecimiento-verificar.test.ts`, tal cual):

```ts
import { generateKeyPairSync, sign } from 'node:crypto';
import { writeFileSync } from 'node:fs';
import { join } from 'node:path';
import { describe, expect, it } from 'vitest';
import {
  ErrorDeInstantanea,
  MAX_BYTES_ARCHIVO,
  MAX_BYTES_MANIFIESTO,
  verificarInstantanea,
  verificarInstantaneaConBytes,
} from '../../src/lib/contenido/verificar';
import { claves, contenidoDemo, escribirInstantanea } from './ayuda';

async function codigoDe(promesa: Promise<unknown>): Promise<string> {
  try {
    await promesa;
  } catch (e) {
    expect(e).toBeInstanceOf(ErrorDeInstantanea);
    return (e as ErrorDeInstantanea).codigo;
  }
  throw new Error('se esperaba un ErrorDeInstantanea');
}

describe('clave pública', () => {
  it('rechaza una clave privada Ed25519 usada como pública', async () => {
    const { privada } = claves();
    const dir = escribirInstantanea({ 'contenido.json': contenidoDemo() }, privada);
    const pemPrivado = privada.export({ type: 'pkcs8', format: 'pem' }).toString();
    expect(await codigoDe(verificarInstantanea(dir, pemPrivado))).toBe('firma_invalida');
  });

  it('rechaza una firma RSA válida aunque la clave RSA sea la configurada', async () => {
    const { privada } = claves();
    const dir = escribirInstantanea({ 'contenido.json': contenidoDemo() }, privada);
    const rsa = generateKeyPairSync('rsa', { modulusLength: 2048 });
    const { readFileSync } = await import('node:fs');
    const manifiesto = readFileSync(join(dir, 'manifiesto.json'));
    writeFileSync(join(dir, 'manifiesto.sig'), sign('sha256', manifiesto, rsa.privateKey).toString('base64'));
    const pemRsa = rsa.publicKey.export({ type: 'spki', format: 'pem' }).toString();
    expect(await codigoDe(verificarInstantanea(dir, pemRsa))).toBe('firma_invalida');
  });
});

describe('topes', () => {
  it('rechaza un manifiesto demasiado grande sin verificarlo', async () => {
    const { publica, privada } = claves();
    const dir = escribirInstantanea({ 'contenido.json': contenidoDemo() }, privada);
    writeFileSync(join(dir, 'manifiesto.json'), Buffer.alloc(MAX_BYTES_MANIFIESTO + 1, 0x20));
    expect(await codigoDe(verificarInstantanea(dir, publica))).toBe('manifiesto_invalido');
  });

  it('rechaza una firma demasiado grande', async () => {
    const { publica, privada } = claves();
    const dir = escribirInstantanea({ 'contenido.json': contenidoDemo() }, privada);
    writeFileSync(join(dir, 'manifiesto.sig'), 'A'.repeat(2000));
    expect(await codigoDe(verificarInstantanea(dir, publica))).toBe('firma_invalida');
  });

  it('rechaza un archivo declarado que supera el tope', async () => {
    const { publica, privada } = claves();
    const dir = escribirInstantanea(
      { 'contenido.json': contenidoDemo(), 'medios/enorme.bin': Buffer.alloc(MAX_BYTES_ARCHIVO + 1) },
      privada,
    );
    expect(await codigoDe(verificarInstantanea(dir, publica))).toBe('hash_no_coincide');
  });
});

describe('mensajes', () => {
  it('un nombre de archivo con salto de línea no parte el mensaje de error', async () => {
    const { publica, privada } = claves();
    const dir = escribirInstantanea({ 'contenido.json': contenidoDemo() }, privada);
    writeFileSync(join(dir, 'x\n::error::falso'), 'colado');
    try {
      await verificarInstantanea(dir, publica);
      throw new Error('debió fallar');
    } catch (e) {
      expect((e as ErrorDeInstantanea).codigo).toBe('archivo_no_declarado');
      expect((e as Error).message).not.toMatch(/[\r\n]/);
      expect((e as Error).message.length).toBeLessThan(400);
    }
  });
});

describe('verificarInstantaneaConBytes', () => {
  it('devuelve los bytes verificados de cada archivo declarado', async () => {
    const { publica, privada } = claves();
    const texto = contenidoDemo();
    const dir = escribirInstantanea({ 'contenido.json': texto }, privada);
    const { manifiesto, archivos } = await verificarInstantaneaConBytes(dir, publica);
    expect(manifiesto.esquema).toBe(1);
    expect([...archivos.keys()]).toEqual(['contenido.json']);
    expect(archivos.get('contenido.json')!.toString('utf8')).toBe(texto);
  });
});
```

Verificación: `npx vitest run tests/contenido/endurecimiento-verificar.test.ts` → 7 pasan (rojo antes).

## Tarea 3 — Una sola lectura, coherencia con el manifiesto y esquema acotado

**Archivos:** `src/lib/contenido/instantanea.ts`, `src/lib/contenido/esquema.ts`, `src/lib/contenido/verificar.ts`
(solo el nuevo código de error), `tests/contenido/ayuda.ts`, `tests/contenido/endurecimiento-instantanea.test.ts`,
`tests/contenido/endurecimiento-lectura-unica.test.ts`.

- `cargarInstantaneaVerificada(dir, pem, opciones?: { noAnteriorA?: string }): Promise<{ contenido: Contenido;
  manifiesto: Manifiesto }>`: parsea los bytes que devolvió `verificarInstantaneaConBytes` (no vuelve a leer el
  disco) y además exige: `manifiesto.generado_en === contenido.generado_en`, `manifiesto.conteo.casos ===
  contenido.casos.length` (si no → `contenido_invalido`), y, si viene `noAnteriorA`, que
  `Date.parse(manifiesto.generado_en) >= Date.parse(noAnteriorA)` (si no, o si `noAnteriorA` no es una fecha válida →
  código nuevo `instantanea_antigua`). `cargarInstantanea` conserva su firma y delega.
- Esquema: slugs únicos dentro de `casos` (`superRefine`); máximos: 500 casos, 30 elementos en `stack` de hasta 40
  caracteres, `titulo` 200, `resumen` 600, `categoria` 60, `cuerpo` 200 000 caracteres por idioma; `titulo`,
  `resumen`, `categoria` y cada elemento de `stack` rechazan caracteres de control (U+0000–U+001F, U+007F, U+2028,
  U+2029); `cuerpo` admite `\n` y `\t` pero no el resto de los de control. `archivos` del manifiesto: máximo 2 000
  entradas.
- `casosDesdeContenido` no puede producir dos casos con el mismo `href`: si ocurriera lanza `ErrorDeInstantanea`
  (`contenido_invalido`).
- `tests/contenido/ayuda.ts`: `escribirInstantanea` deriva `conteo.casos` de `contenido.json` cuando es JSON con un
  arreglo `casos` (si no, 1), y `Opciones` gana `generadoEn?: string` y `conteoCasos?: number` para forzarlos. Es el
  único archivo de pruebas existente que se toca; los tests existentes no cambian.

Test de aceptación (`tests/contenido/endurecimiento-instantanea.test.ts`, tal cual):

```ts
import { describe, expect, it } from 'vitest';
import { casosDesdeContenido } from '../../src/lib/contenido/casos';
import { EsquemaContenido } from '../../src/lib/contenido/esquema';
import { cargarInstantanea, cargarInstantaneaVerificada } from '../../src/lib/contenido/instantanea';
import { ErrorDeInstantanea } from '../../src/lib/contenido/verificar';
import { casoDemo, claves, contenidoDemo, escribirInstantanea } from './ayuda';

const base = { esquema: 1, generado_en: '2026-11-29T12:00:00Z' };

async function codigoDe(promesa: Promise<unknown>): Promise<string> {
  try {
    await promesa;
  } catch (e) {
    expect(e).toBeInstanceOf(ErrorDeInstantanea);
    return (e as ErrorDeInstantanea).codigo;
  }
  throw new Error('se esperaba un ErrorDeInstantanea');
}

describe('cargarInstantaneaVerificada', () => {
  it('expone el manifiesto junto al contenido', async () => {
    const { publica, privada } = claves();
    const dir = escribirInstantanea({ 'contenido.json': contenidoDemo() }, privada);
    const r = await cargarInstantaneaVerificada(dir, publica);
    expect(r.manifiesto.generado_en).toBe('2026-11-29T12:00:00Z');
    expect(r.contenido.casos).toHaveLength(1);
    expect((await cargarInstantanea(dir, publica)).casos).toHaveLength(1);
  });

  it('rechaza un manifiesto cuya fecha no es la del contenido', async () => {
    const { publica, privada } = claves();
    const dir = escribirInstantanea({ 'contenido.json': contenidoDemo() }, privada, { generadoEn: '2026-11-30T00:00:00Z' });
    expect(await codigoDe(cargarInstantaneaVerificada(dir, publica))).toBe('contenido_invalido');
  });

  it('rechaza un conteo que no coincide con los casos', async () => {
    const { publica, privada } = claves();
    const dir = escribirInstantanea({ 'contenido.json': contenidoDemo() }, privada, { conteoCasos: 7 });
    expect(await codigoDe(cargarInstantaneaVerificada(dir, publica))).toBe('contenido_invalido');
  });

  it('rechaza una instantánea anterior al umbral y acepta una igual o posterior', async () => {
    const { publica, privada } = claves();
    const dir = escribirInstantanea({ 'contenido.json': contenidoDemo() }, privada);
    expect(await codigoDe(cargarInstantaneaVerificada(dir, publica, { noAnteriorA: '2026-11-29T12:00:01Z' }))).toBe(
      'instantanea_antigua',
    );
    await expect(
      cargarInstantaneaVerificada(dir, publica, { noAnteriorA: '2026-11-29T12:00:00Z' }),
    ).resolves.toBeTruthy();
  });

  it('un umbral que no es fecha falla cerrado', async () => {
    const { publica, privada } = claves();
    const dir = escribirInstantanea({ 'contenido.json': contenidoDemo() }, privada);
    expect(await codigoDe(cargarInstantaneaVerificada(dir, publica, { noAnteriorA: 'ayer' }))).toBe(
      'instantanea_antigua',
    );
  });
});

describe('esquema acotado', () => {
  const valido = (caso: Record<string, unknown>) =>
    EsquemaContenido.safeParse({ ...base, casos: [{ ...casoDemo, ...caso }] }).success;

  it('rechaza slugs duplicados', () => {
    expect(EsquemaContenido.safeParse({ ...base, casos: [casoDemo, casoDemo] }).success).toBe(false);
  });

  it('rechaza caracteres de control en los campos de una línea', () => {
    expect(valido({ titulo: { es: 'a\nb', en: null } })).toBe(false);
    expect(valido({ resumen: { es: 'a b', en: null } })).toBe(false);
    expect(valido({ categoria: 'a\u0000b' })).toBe(false);
    expect(valido({ stack: ['ok', 'mal\r'] })).toBe(false);
  });

  it('el cuerpo admite saltos de línea y tabulaciones, no otros controles', () => {
    expect(valido({ cuerpo: { es: 'a\n\tb', en: null } })).toBe(true);
    expect(valido({ cuerpo: { es: 'a\u0007b', en: null } })).toBe(false);
  });

  it('aplica los máximos', () => {
    expect(valido({ titulo: { es: 'x'.repeat(201), en: null } })).toBe(false);
    expect(valido({ resumen: { es: 'x'.repeat(601), en: null } })).toBe(false);
    expect(valido({ categoria: 'x'.repeat(61) })).toBe(false);
    expect(valido({ stack: Array.from({ length: 31 }, (_, i) => `t${i}`) })).toBe(false);
    expect(valido({ cuerpo: { es: 'x'.repeat(200_001), en: null } })).toBe(false);
    const muchos = Array.from({ length: 501 }, (_, i) => ({ ...casoDemo, slug: `caso-${i}` }));
    expect(EsquemaContenido.safeParse({ ...base, casos: muchos }).success).toBe(false);
  });

  it('el caso de demostración sigue siendo válido', () => {
    expect(valido({})).toBe(true);
  });
});

describe('rutas únicas', () => {
  it('ningún par de casos comparte href', () => {
    const contenido = EsquemaContenido.parse({
      ...base,
      casos: [
        casoDemo,
        { ...casoDemo, slug: 'solo-ingles', titulo: { es: null, en: 'Only' }, cuerpo: { es: null, en: 'Body' } },
      ],
    });
    const hrefs = casosDesdeContenido(contenido).map((c) => c.href);
    expect(new Set(hrefs).size).toBe(hrefs.length);
  });
});
```

Test de aceptación (`tests/contenido/endurecimiento-lectura-unica.test.ts`, tal cual):

```ts
import { describe, expect, it, vi } from 'vitest';

const lecturas: string[] = [];

vi.mock('node:fs/promises', async (importOriginal) => {
  const real = await importOriginal<typeof import('node:fs/promises')>();
  const readFile = ((ruta: unknown, ...resto: unknown[]) => {
    lecturas.push(String(ruta));
    return (real.readFile as (...a: unknown[]) => unknown)(ruta, ...resto);
  }) as typeof real.readFile;
  return { ...real, readFile, default: { ...real, readFile } };
});

describe('lectura única', () => {
  it('contenido.json se lee una sola vez: lo que se verifica es lo que se usa', async () => {
    const { claves, contenidoDemo, escribirInstantanea } = await import('./ayuda');
    const { cargarInstantaneaVerificada } = await import('../../src/lib/contenido/instantanea');
    const { publica, privada } = claves();
    const dir = escribirInstantanea({ 'contenido.json': contenidoDemo() }, privada);

    lecturas.length = 0;
    await cargarInstantaneaVerificada(dir, publica);

    expect(lecturas.filter((r) => r.endsWith('contenido.json'))).toHaveLength(1);
  });
});
```

Si la implementación lee por descriptor (`open` + `read`) en vez de `readFile`, este test se adapta contando las
aperturas de `contenido.json` (una sola) y se anota en el reporte; la aserción «una sola lectura» no se relaja.

Verificación: `npx vitest run tests/contenido` → todos pasan, incluidos los 45 que ya existían.

## Tarea 4 — `CONTENIDO_EXIGIR` estricto y umbral de fecha por entorno

**Archivos:** `src/lib/contenido/entorno.ts` (nuevo), `src/lib/contenido/index.ts`, `.env.example`, `README.md`
(solo la sección «Contenido del sitio»), `tests/contenido/entorno.test.ts`.

- `debeExigir(valor: string | undefined): boolean`: recorta espacios; `1`, `true`, `yes` (sin distinguir
  mayúsculas) → `true`; `0`, `false`, `no`, vacío o indefinido → `false`; cualquier otro valor lanza `Error` cuyo
  mensaje nombra la variable y **no** repite el valor recibido.
- `index.ts` usa `debeExigir(process.env.CONTENIDO_EXIGIR)`, llama a `cargarInstantaneaVerificada` y le pasa
  `noAnteriorA` desde `CONTENIDO_NO_ANTERIOR_A` (si está definida). El mensaje de error de `index.ts:102` ya no
  incluye el valor de `CONTENIDO_DIR`.
- Documentar `CONTENIDO_NO_ANTERIOR_A` y los valores aceptados de `CONTENIDO_EXIGIR` en `.env.example` y en la
  sección del README.

Test de aceptación (`tests/contenido/entorno.test.ts`, tal cual):

```ts
import { describe, expect, it } from 'vitest';
import { debeExigir } from '../../src/lib/contenido/entorno';

describe('debeExigir', () => {
  it.each(['1', 'true', 'TRUE', 'yes', ' 1 ', 'True'])('%j exige', (v) => {
    expect(debeExigir(v)).toBe(true);
  });

  it.each([undefined, '', '   ', '0', 'false', 'no', 'FALSE'])('%j no exige', (v) => {
    expect(debeExigir(v)).toBe(false);
  });

  it.each(['01', 'si', 'on', 'verdadero', '2'])('%j es un valor desconocido y aborta', (v) => {
    expect(() => debeExigir(v)).toThrow(/CONTENIDO_EXIGIR/);
  });

  it('el error no repite el valor recibido', () => {
    try {
      debeExigir('valor-raro-123');
      throw new Error('debió fallar');
    } catch (e) {
      expect((e as Error).message).not.toContain('valor-raro-123');
    }
  });

  it('index.ts usa debeExigir y no compara con la cadena exacta', async () => {
    const { readFile } = await import('node:fs/promises');
    const fuente = await readFile('src/lib/contenido/index.ts', 'utf8');
    expect(fuente).toContain('debeExigir(');
    expect(fuente).not.toContain("=== '1'");
    expect(fuente).toContain('CONTENIDO_NO_ANTERIOR_A');
  });
});
```

Verificación: `npx vitest run tests/contenido/entorno.test.ts` → 20 pasan (rojo antes).

## Tarea final — Verificación completa

Registrar cada una con `verificar.sh contenido-endurecimiento final '<comando>'`:

1. `npx vitest run` → toda la suite en verde.
2. `npx astro check` (o el `tsc`/chequeo que ya usa `quality.yml`) → sin errores.
3. `~/bin/carga-segura pci-build -- npm run build` → build en verde sin `CONTENIDO_DIR` (respaldo local).
4. Build con una instantánea de demostración y exigencia:
   `D=$(mktemp -d) && node scripts/instantanea-demo.mjs "$D" && CONTENIDO_DIR="$D/instantanea" CONTENIDO_CLAVE_PUBLICA="$D/clave-publica.pem" CONTENIDO_EXIGIR=true ~/bin/carga-segura pci-build2 -- npm run build`
   (ajustar las rutas a lo que imprime el script) → build en verde; si el script de demo necesita cambios para
   cumplir las reglas nuevas (conteo, fecha), se actualiza y se anota.
5. `CONTENIDO_EXIGIR=quizas npm run build; test $? -ne 0` → el build aborta.
6. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → sin hallazgos altos.

## Reglas para el constructor

- Un commit por tarea, en español, sin atribución a IA: `git commit --only -m "…" -- <rutas>`. Sin push ni PR.
- No añadir dependencias. No modificar los tests existentes (salvo `tests/contenido/ayuda.ts` como indica la Tarea 3).
- Lo pesado por `~/bin/carga-segura`, sin variables `CARGA_*`. No usar `$TMPDIR` (no existe): `mktemp -d`.
- No tocar `.github/workflows/`, el plan ni la skill.
- Lo que no se pueda cumplir va a `.superpowers/minimax/contenido-endurecimiento/reporte.md` con evidencia.

## Fuera de alcance

- Cabecera CSP del sitio y `public/_headers` (plan de calidad del sitio, con axe).
- Copia de `medios[]` al build y endurecimiento de su regex (cuando se implemente la copia).
- Campo `destino` firmado en el manifiesto (cambia el contrato: versión 2, junto con el backend).
- Descarga desde R2 y workflow de despliegue.

PLAN_LISTO
