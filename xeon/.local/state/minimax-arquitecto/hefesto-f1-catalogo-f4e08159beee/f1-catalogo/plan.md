# F1: catálogo de módulos v1 y esquema de `mvp.json` v1

Rama `feature/fabrica-f1-catalogo` (sobre `feature/fabrica-mvp-spec`), worktree
`/home/cesar/ai-worktrees/hefesto-f1-catalogo`. Spec aprobada por César el 28-nov:
`docs/superpowers/specs/2026-11-28-fabrica-mvp-design.md` §2 (`mvp.json`), §3 (catálogo) y decisiones del
arquitecto. Contrato compartido con `graduar` (dev-09, spec `feature/graduar-spec` §10) y `desplegar` (dev-96,
`infra-contabo` `feature/hefesto-desplegar-spec`). Solo esquemas, datos y tests: nada de comandos del CLI (eso es F3).

## Diagnóstico

- `schemas/` es el paquete npm `hefesto-esquemas-ui` (`schemas/package.json`: `ajv` 8.20.0, test `node --test
  test/*.test.mjs`). Patrón a seguir: `schemas/test/esquema.test.mjs` (Ajv2020 `strict`, dorados que cumplen y
  mutaciones que deben fallar).
- Convención de `$id`: `urn:hefesto:schema:statemachine:v1` (`schemas/statemachine/statemachine.schema.json:3`).
- `.github/workflows/esquemas-ui.yml:7-15` ya corre con `schemas/**`: no hay que tocar workflows.
- Estado real de los módulos (recon 28-nov): MFA y ARCOP en el núcleo (`routes/web.php:60-82`, `PanelArcopPlugin` en
  `app/Providers/Filament/AdminPanelProvider.php`); notificaciones parciales (`app/Notifications`, correo de
  laravel-shared); reportes parciales (`barryvdh/laravel-dompdf` en `composer.json`); SII solo como kit Docker de
  LibreDTE; pagos inexistente; requerimientos como `presets/modulos/requerimientos` (ramas `req-*`, sin integrar).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son dos JSON Schema, un archivo de datos y sus tests.

## Tarea 1: esquema y datos del catálogo

- `schemas/catalogo-modulos/v1.schema.json`: draft 2020-12, `$id` `urn:hefesto:schema:catalogo-modulos:v1`,
  `additionalProperties: false` en todos los objetos. Raíz: `{ "$schema", "formato": "hefesto.catalogo-modulos/v1",
  "modulos": [Modulo, …] }` (al menos 1). `Modulo`: `id` (`^[a-z][a-z0-9-]{1,40}$`), `version` (semver
  `^[0-9]+\.[0-9]+\.[0-9]+$`), `titulo` (1–80), `estado` ∈ `disponible|parcial|planificado`, `runtimes` con
  `produccion` y `mvp` (ambos obligatorios), `requiere` (arreglo de ids, único), `incompatible_con` (ídem),
  `datos_personales` (booleano), `env` (arreglo de nombres `^[A-Z][A-Z0-9_]*$`, único), `notas` (opcional, ≤300).
  `Runtime` es `oneOf` por `tipo`: `nucleo` (sin más campos), `preset` (`preset` obligatorio), `composer` (`paquete`
  `^[a-z0-9-]+/[a-z0-9-]+$` y `version` obligatorios), `modulo` (`slug` obligatorio), `ninguno` (solo para
  `planificado`).
- `schemas/catalogo-modulos/v1.json`: las 7 entradas de la spec §3 con estos valores: `login-mfa` disponible,
  `nucleo`/`nucleo`; `arcop` disponible, `nucleo`/`nucleo`, `requiere: ["login-mfa"]`, `datos_personales: true`;
  `notificaciones` parcial, `nucleo`/`nucleo`; `reportes` parcial, `composer` `barryvdh/laravel-dompdf` con la
  versión de `composer.json` raíz / igual en mvp; `sii` planificado, `ninguno`/`ninguno`; `pagos` planificado,
  `ninguno`/`ninguno`, `datos_personales: true`; `requerimientos` parcial (hasta que R2–R6 entren a develop),
  `modulo` `requerimientos`/igual, `requiere: ["login-mfa"]`, `datos_personales: true`, `env` con las variables
  `REQUERIMIENTOS_*` que documenta su README en la rama `feature/req-api` (si no puedes leer esa rama, deja `env: []`
  y anótalo en el reporte).

`schemas/test/catalogo-modulos.test.mjs`:

```js
import { test } from "node:test";
import assert from "node:assert/strict";
import { readFileSync } from "node:fs";
import { dirname, join } from "node:path";
import { fileURLToPath } from "node:url";
import Ajv2020 from "ajv/dist/2020.js";

const raiz = join(dirname(fileURLToPath(import.meta.url)), "..", "..");
const leer = (r) => JSON.parse(readFileSync(join(raiz, r), "utf8"));
const esquema = leer("schemas/catalogo-modulos/v1.schema.json");
const catalogo = () => leer("schemas/catalogo-modulos/v1.json");
const validar = new Ajv2020({ allErrors: true, strict: true }).compile(esquema);

test("el catálogo cumple su esquema", () => {
  assert.equal(validar(catalogo()), true, JSON.stringify(validar.errors));
});

test("el $schema del catálogo es el $id del esquema", () => {
  assert.equal(catalogo().$schema, esquema.$id);
});

test("los ids son únicos y las dependencias existen", () => {
  const c = catalogo();
  const ids = c.modulos.map((m) => m.id);
  assert.equal(new Set(ids).size, ids.length);
  for (const m of c.modulos) {
    for (const d of [...m.requiere, ...m.incompatible_con]) assert.ok(ids.includes(d), `${m.id} → ${d}`);
    assert.ok(!m.requiere.includes(m.id), `${m.id} se requiere a sí mismo`);
  }
});

test("requiere no tiene ciclos", () => {
  const porId = Object.fromEntries(catalogo().modulos.map((m) => [m.id, m]));
  const visitar = (id, camino) => {
    assert.ok(!camino.includes(id), `ciclo: ${[...camino, id].join(" → ")}`);
    for (const d of porId[id].requiere) visitar(d, [...camino, id]);
  };
  for (const id of Object.keys(porId)) visitar(id, []);
});

test("solo los planificados usan runtime ninguno, y siempre en ambos", () => {
  for (const m of catalogo().modulos) {
    const tipos = [m.runtimes.produccion.tipo, m.runtimes.mvp.tipo];
    if (m.estado === "planificado") assert.deepEqual(tipos, ["ninguno", "ninguno"], m.id);
    else assert.ok(!tipos.includes("ninguno"), m.id);
  }
});

test("el estado de hoy es el de la spec", () => {
  const e = Object.fromEntries(catalogo().modulos.map((m) => [m.id, m.estado]));
  assert.deepEqual(e, {
    "login-mfa": "disponible", arcop: "disponible", notificaciones: "parcial", reportes: "parcial",
    sii: "planificado", pagos: "planificado", requerimientos: "parcial",
  });
});

const mutaciones = {
  "id con mayúsculas": (c) => { c.modulos[0].id = "Login"; },
  "versión no semver": (c) => { c.modulos[0].version = "1.0"; },
  "estado desconocido": (c) => { c.modulos[0].estado = "beta"; },
  "sin runtime mvp": (c) => { delete c.modulos[0].runtimes.mvp; },
  "composer sin paquete": (c) => { c.modulos[0].runtimes.produccion = { tipo: "composer", version: "1.0.0" }; },
  "preset sin nombre": (c) => { c.modulos[0].runtimes.produccion = { tipo: "preset" }; },
  "clave extra en un módulo": (c) => { c.modulos[0].extra = 1; },
  "env en minúsculas": (c) => { c.modulos[0].env = ["app_key"]; },
  "formato equivocado": (c) => { c.formato = "otro/v1"; },
};
for (const [nombre, mutar] of Object.entries(mutaciones)) {
  test(`rechaza: ${nombre}`, () => {
    const c = catalogo();
    mutar(c);
    assert.equal(validar(c), false);
  });
}
```

Verificación: `cd schemas && npm ci && node --test test/catalogo-modulos.test.mjs`.

## Tarea 2: esquema de `mvp.json` y fixture

- `schemas/mvp/v1.schema.json`: draft 2020-12, `$id` `urn:hefesto:schema:mvp:v1`, `additionalProperties: false`.
  Campos (todos obligatorios salvo los marcados): `$schema`, `formato` (const `hefesto.mvp/v1`), `version` (const
  1), `entidad` (const `hefesto`), `cliente` y `slug` (ambos `^[a-z0-9][a-z0-9-]{1,62}$`), `subdominio` (hostname en
  minúsculas que termina en `.` + dominio, patrón `^[a-z0-9-]+(\.[a-z0-9-]+)+$`), `dominios_extra` (arreglo de
  hostnames, opcional), `requerimiento` (`codigo` `^REQ-[0-9]{4}-[0-9]{4}$`, `sha256` `^[0-9a-f]{64}$`, `kid`
  `^[A-Za-z0-9._-]{1,64}$`), `stack` (`meta` const `.scaffold-meta.json`, `frontend` ∈ `inertia-react|livewire`,
  `publico` ∈ `astro-react|ninguno`, `motor` const `postgres`), `imagen` (`^ghcr\.io/[a-z0-9-]+/[a-z0-9-]+$`, **sin**
  etiqueta), `puertos` (`publico`, `admin` enteros 1024–65535, `health` con `puerto` y `ruta` `^/`), `modulos`
  (arreglo de `{id, version}` con los mismos patrones que el catálogo, ids únicos), `base` (`motor` const `postgres`,
  `version_minima` entero ≥17, `proveedor_mvp` const `supabase-coolify`), `datos` const `ejemplo`,
  `datos_personales` (`tiene` booleano, `categorias` arreglo de cadenas `^[a-z_]+$`, vacío si `tiene` es false),
  `plan` ∈ `basico|intermedio|premium`, `canal` ∈ `estable|adelantado`, `responsable` (`^rol:[a-z0-9-]+$`, sin PII),
  `env_requeridas` (nombres `^[A-Z][A-Z0-9_]*$`, únicos), `e2e_aprobados` (arreglo de `{id, ruta, sha256}`, `ruta`
  `^e2e/(recorridos|api)/[a-z0-9-]+\.spec\.ts$`).
- **Ningún campo admite valores de secretos**: no hay claves libres y `env_requeridas` solo lleva nombres.
- `schemas/mvp/fixtures/mvp.ejemplo.json`: el ejemplo de la spec §2 completado para que valide (cliente
  `taller-perez`, módulos `login-mfa` y `arcop`, un e2e aprobado de ejemplo).

`schemas/test/mvp.test.mjs`:

```js
import { test } from "node:test";
import assert from "node:assert/strict";
import { readFileSync } from "node:fs";
import { dirname, join } from "node:path";
import { fileURLToPath } from "node:url";
import Ajv2020 from "ajv/dist/2020.js";

const raiz = join(dirname(fileURLToPath(import.meta.url)), "..", "..");
const leer = (r) => JSON.parse(readFileSync(join(raiz, r), "utf8"));
const esquema = leer("schemas/mvp/v1.schema.json");
const ejemplo = () => leer("schemas/mvp/fixtures/mvp.ejemplo.json");
const validar = new Ajv2020({ allErrors: true, strict: true }).compile(esquema);
const catalogo = leer("schemas/catalogo-modulos/v1.json");

test("el ejemplo cumple el esquema", () => {
  assert.equal(validar(ejemplo()), true, JSON.stringify(validar.errors));
});

test("los módulos del ejemplo existen en el catálogo con esa versión y no están planificados", () => {
  const porId = Object.fromEntries(catalogo.modulos.map((m) => [m.id, m]));
  for (const { id, version } of ejemplo().modulos) {
    assert.ok(porId[id], id);
    assert.equal(porId[id].version, version, id);
    assert.notEqual(porId[id].estado, "planificado", id);
  }
});

const mutaciones = {
  "otra entidad": (m) => { m.entidad = "muni"; },
  "imagen con etiqueta": (m) => { m.imagen = "ghcr.io/buguenocesar92/taller-perez:1.0"; },
  "datos reales": (m) => { m.datos = "reales"; },
  "responsable con correo": (m) => { m.responsable = "cesar@example.com"; },
  "valor de secreto en env": (m) => { m.env_requeridas = ["APP_KEY=base64:abc"]; },
  "clave extra (p. ej. secretos)": (m) => { m.secretos = { APP_KEY: "x" }; },
  "motor mariadb": (m) => { m.base.motor = "mariadb"; },
  "postgres 16": (m) => { m.base.version_minima = 16; },
  "sha256 corto": (m) => { m.requerimiento.sha256 = "abc"; },
  "código de requerimiento inválido": (m) => { m.requerimiento.codigo = "REQ-26-1"; },
  "e2e fuera de e2e/recorridos o e2e/api": (m) => { m.e2e_aprobados = [{ id: "x", ruta: "tests/x.spec.ts", sha256: "a".repeat(64) }]; },
  "plan desconocido": (m) => { m.plan = "gratis"; },
  "puerto privilegiado": (m) => { m.puertos.publico = 80; },
};
for (const [nombre, mutar] of Object.entries(mutaciones)) {
  test(`rechaza: ${nombre}`, () => {
    const m = ejemplo();
    mutar(m);
    assert.equal(validar(m), false);
  });
}
```

Verificación: `cd schemas && node --test test/mvp.test.mjs && npm test`.

## Tarea 3: documentación mínima

`schemas/catalogo-modulos/README.md` y `schemas/mvp/README.md`: qué es, quién lo lee (`scaffold mvp`, `graduar`,
`desplegar`), cómo se agrega un módulo o un campo (versión nueva del formato si el cambio no es compatible), y que
`mvp.json` nunca lleva valores de secretos.

Verificación final (con `verificar.sh … final`):
- `cd schemas && npm test`
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`

## Fuera de alcance

- `scaffold mvp` y cualquier código PHP (F3). Validar `mvp.json` desde PHP (F3).
- Workflows (ya cubren `schemas/**`). Cambios en `schemas/core`, `statemachine`, `typespec` o sus tests.
- Push o PR.

PLAN_LISTO
